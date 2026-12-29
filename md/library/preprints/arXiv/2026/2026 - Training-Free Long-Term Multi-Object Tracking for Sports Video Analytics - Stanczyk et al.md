<!-- source: library/preprints/arXiv/2026/2026 - Training-Free Long-Term Multi-Object Tracking for Sports Video Analytics - Stanczyk et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.15688 -->
<!-- authors: Tomasz Stanczyk, Seongro Yoon, Francois Bremond -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Training-Free Long-Term Multi-Object Tracking for Sports Video Analytics

                                            Training-Free Long-Term Multi-Object Tracking for Sports Video Analytics

                                                              Tomasz Stanczyk1,2              Seongro Yoon1,2        Francois Bremond1,2
                                                                     1                         2
                                                                       Inria, France             Université Côte d’Azur, France
                                                            Corresponding author:           Tomasz Stanczyk, tomasz.stanczyk@inria.fr



                                                                 Abstract                                proaches have demonstrated strong performance on curated
                                                                                                         benchmarks, they introduce several limitations in sports set-
                                         Long-term multi-object tracking in sports remains challeng-     tings. First, they require large amounts of annotated training
                                         ing due to frequent occlusions, rapid camera motion, and        data, which is costly and often unavailable across different
                                         repeated player reappearances. We introduce McByte++,           sports and leagues. Second, their performance is typically
                                         a training-free tracking-by-detection framework that inte-      sensitive to dataset bias and domain shift, limiting their
arXiv:2608.15688v1 [cs.CV] 16 Aug 2026




                                         grates lightweight mask propagation, conditional camera         generalization across sports, camera setups, and broadcast
                                         motion compensation, and online re-identification within a      styles. Finally, their computational complexity often lim-
                                         unified pipeline. Compared to its predecessor, McByte++         its their practical deployment for live or large-scale sports
                                         substantially improves runtime efficiency while enhanc-         analytics, where computational efficiency is an important
                                         ing identity preservation. On SoccerNet-tracking and            requirement.
                                         SportsMOT benchmarks, McByte++ achieves up to +3.0                  An alternative and widely adopted paradigm is tracking-
                                         HOTA and +6.1 IDF1 improvements over the original               by-detection, where objects are detected independently in
                                         McByte in the online setting, with further gains when com-      each frame and associated over time using motion and geo-
                                         bined with offline global association. Replacing heavy          metric cues [9–14]. Methods in this category are attractive
                                         segmentation components and optimizing motion modeling          for sports analytics due to their modularity, interpretabil-
                                         yields up to an order-of-magnitude speed increase. All re-      ity, and reliance on off-the-shelf detectors. However, classi-
                                         sults are obtained without detector retraining or dataset-      cal tracking-by-detection methods primarily focus on short-
                                         specific tuning. Code will be made available at https:          term association, often terminating identities once an object
                                         //github.com/tstanczyk95/McBytePlusPlus.                        disappears for a limited number of frames. In sports scenar-
                                                                                                         ios, where players may be occluded for extended periods
                                                                                                         or temporarily exit the camera view, this behavior leads to
                                                                                                         fragmented trajectories and a loss of long-term identity con-
                                         1. Introduction                                                 sistency.
                                         Multi-object tracking (MOT) is a core component of mod-             Long-term tracking, defined here as the ability to re-
                                         ern sports video analytics, enabling the extraction of player   connect tracked entities after extended absences, remains
                                         trajectories, tactical patterns, and performance statistics     underexplored in sports MOT [15, 16]. Existing solu-
                                         across a wide range of sports. Unlike generic pedestrian        tions typically address this problem via offline [17] and
                                         tracking, sports MOT operates under particularly challeng-      post-processing [18], rather than through online, integrated
                                         ing conditions: fast and abrupt motion, frequent occlusions,    mechanisms. Moreover, long-term identity association is
                                         rapid camera movements, motion blur, and highly dynamic         often introduced at the cost of increased computational
                                         scene layouts [1–3]. These challenges are further amplified     overhead or additional training requirements [13, 19], lim-
                                         by broadcast-style footage, where players regularly leave       iting its practicality in real-world deployments.
                                         and re-enter the field of view due to camera framing, sub-          In prior work, we introduced McByte [20], a training-
                                         stitutions, or changes in play. As a result, sports tracking    free tracking-by-detection framework that integrates tem-
                                         systems must be not only accurate, but also robust, effi-       porally propagated segmentation masks [21, 22] as an asso-
                                         cient, and capable of maintaining identity consistency over     ciation cue. By leveraging mask propagation models pre-
                                         extended temporal gaps.                                         trained on large-scale data, McByte improves robustness
                                             Most contemporary MOT systems rely on training-heavy        to occlusions and motion blur without requiring any task-
                                         paradigms, including end-to-end transformer-based trackers      specific training or per-sequence parameter tuning. While
                                         or deeply learned association models [4–8]. While such ap-      effective in short-term tracking, the original McByte for-

mulation did not explicitly address long-term identity re-       • We demonstrate through extensive experiments on
connection when objects leave and re-enter the scene.              SportsMOT and SoccerNet (2022 and 2023) benchmarks
    In this work, we present McByte++, a substantial exten-        that McByte++ consistently improves identity preserva-
sion of McByte that advances training-free sports MOT to-          tion and long-term tracking performance without detector
ward long-term identity tracking, while simultaneously im-         retraining, dataset-specific tuning, or additional supervi-
proving efficiency and runtime performance. McByte++               sion.
introduces an optional, lightweight re-identification (re-
ID) [23, 24] mechanism that operates online, allowing            2. Related Work
newly created tracklets to be connected to previously ob-
                                                                 Multi-object tracking in sports. Multi-object tracking
served entities when they reappear after extended tempo-
                                                                 (MOT) is a key enabler for sports video analytics, support-
ral gaps. Crucially, this long-term association is performed
                                                                 ing player localization, trajectory analysis, and tactical un-
without additional training and can be enabled either during
                                                                 derstanding. Sports datasets such as SportsMOT [1] and
runtime or as a post-processing refinement step. This de-
                                                                 SoccerNet-Tracking [2] highlight challenges that are less
sign enables McByte++ to handle realistic sports scenarios
                                                                 pronounced in generic pedestrian tracking, including fast
involving substitutions, camera cuts, and prolonged occlu-
                                                                 and abrupt motion, severe occlusions, camera panning and
sions - cases that are central to sports analytics but poorly
                                                                 zooming, and frequent entry and exit of tracked subjects.
supported by most existing trackers.
                                                                 These properties place strong demands on robustness, effi-
    Beyond long-term tracking, McByte++ introduces sev-
                                                                 ciency, and identity consistency in tracking systems.
eral system-level improvements that make it suitable for
                                                                 Tracking-by-detection approaches.               Tracking-by-
practical deployment. We improve camera motion compen-
                                                                 detection remains a dominant paradigm for MOT due to
sation to better handle broadcast footage with abrupt view-
                                                                 its modularity and deployability. In this setting, objects
point changes, and we replace heavy segmentation compo-
                                                                 are detected independently in each frame and associated
nents with a lightweight mask propagation module, signifi-
                                                                 over time using motion and geometric cues, typically
cantly reducing computational cost. As a result, McByte++
                                                                 within a Kalman-filter-based framework [25] and bipartite
achieves substantial gains in both accuracy and computa-
                                                                 matching [26]. ByteTrack [11] and its extensions (e.g.,
tional efficiency, significantly increasing processing speed
                                                                 OC-SORT [12], Deep OC-SORT [27], StrongSORT [13],
while consistently improving identity preservation metrics
                                                                 HybridSORT [14]) demonstrate that carefully designed
such as IDF1 and HOTA across multiple sports datasets.
                                                                 association strategies can achieve strong performance with-
    The resulting system retains the core philosophy of          out end-to-end training. However, many such methods rely
McByte: no training, no tuning, and strong generalization        on dataset- or sequence-specific hyper-parameter tuning
across sports. McByte++ relies exclusively on existing pre-      and primarily address short-term association, limiting their
trained detectors, mask propagation models, and re-ID fea-       robustness in sports scenarios with extended occlusions and
ture extractors, and uses the same detections as competing       re-entries.
tracking-by-detection methods to ensure fair comparison.         Recent learning-based MOT frameworks. Recent MOT
By design, it avoids dataset-specific optimization, making       research has increasingly explored learned temporal rep-
it applicable across different sports, camera setups, and lev-   resentations, spatial reasoning, and adaptive association
els of play.                                                     strategies. Representative directions include synchronized
    In summary, this paper makes the following contribu-         sequence modeling [28], transformer-based temporal fea-
tions:                                                           ture fusion [29], hypergraph-based spatial-temporal reason-
• We extend the original McByte framework from short-            ing [30], and test-time adaptation [31]. These works illus-
  term mask-guided association toward efficient long-term        trate the growing diversity of learned temporal and spatial
  multi-object tracking by introducing a unified training-       reasoning strategies for robust multi-object tracking. How-
  free framework that selectively combines complementary         ever, they are generally evaluated under different detec-
  tracking cues.                                                 tor configurations, adaptation mechanisms, training proce-
• We propose an online long-term identity association            dures, or experimental settings from the training-free frame-
  mechanism that invokes re-identification only when new         work considered in this work, making direct quantitative
  tracklets are initialized, enabling reconnection with pre-     comparison less straightforward. In contrast, McByte++
  viously terminated identities while avoiding continuous        adopts a fundamentally different design philosophy based
  appearance matching during short-term association.             on training-free tracking-by-detection, where robust long-
• We redesign the tracking pipeline through lightweight          term association is achieved through the selective integra-
  mask propagation and conditional camera motion com-            tion of complementary tracking cues rather than learned as-
  pensation, substantially improving computational effi-         sociation models.
  ciency while preserving robust association performance.        Mask temporal propagation and mask-based tracking.

               Tracklet boxes at frame t-1                        Predicted tracklet boxes at frame t
                         (state)                                       (generated candidates)
                                                                                                                                             t-3     t-2    t-1    t

                                                 Kalman filter
                                                                                                                                             t-3     t-2    t-1    t




                                                Camera motion
                                                compensation
                                                                                                                   IoU-based matching
                        Frame t                                      Detection boxes at frame t                    (tracklet : detection)
                                                                                                                                            Updated tracklets at frame t
                                                                           (observation)
                                                                                                        Hungarian matching
                                                                                                           assignment
                                                Object detector




                                                                          Masks at frame t
                  Masks at frame t-1                                       (observation)                           Mask-enahnced matching
                                                                                                                      (mask : detection)


                                                Mask temporal
                                                 propagator




                                                                                     (a)
               Frame t and updated tracklets                                                                                                  t-3     t-2    t-1       t




                                               Re-ID feature          Feature                Joining
                                                 extractor            memory                 decision      Tracklet re-ID features
                                                                                                                                               t+k   t+k+1 t+k+2
                                                                                                              cosine similarity




                                                                                     (b)
Figure 1. Overview of the proposed McByte++ online tracking pipeline. (a) Short-term tracking. Top: Tracklet bounding boxes from
the previous frame t − 1 are treated as the tracker state and propagated to frame t using a Kalman filter to generate candidate tracklet
positions. Middle: Global camera motion is estimated and used to conditionally compensate the predicted tracklet positions, while the
current frame t is processed by the object detector. An initial association cost matrix is computed based on the IoU between compensated
tracklet candidates and detection bounding boxes. Bottom: A mask temporal propagation module produces object masks at frame t,
which are used as an auxiliary observation to enrich the association cost matrix under regulated conditions. The final cost matrix is solved
using the Hungarian matching algorithm, yielding updated tracklets at frame t. (b) Long-term tracking. During short-term tracking,
appearance-based re-identification features are extracted from tracked subjects using crops of their bounding boxes and stored in a feature
memory. When a new tracklet is initialized at a later time t + k, its appearance representation is compared against those of previously
terminated tracklets. Based on feature similarity, the new tracklet can be reconnected to and extend a corresponding long-term identity.


Temporal mask propagation models developed for video                                         these approaches often lack robust tracklet management and
object segmentation (VOS) provide strong priors on ob-                                       struggle with missed detections, long occlusions, and fre-
ject shape and temporal continuity. XMem [21] introduced                                     quent identity interruptions - conditions [20] common in
a memory-based framework for long-term mask propaga-                                         broadcast sports footage.
tion, while Cutie [22] further improved object–background                                    Re-identification in multi-object tracking. Appearance-
separation through enhanced memory usage. Image seg-                                         based re-identification (re-ID) [23, 24] has long been used
mentation models such as SAM [32] generate high-quality                                      to reduce identity switches and improve robustness under
single-frame masks but do not directly address temporal                                      occlusion. Classical systems such as DeepSORT [10] in-
consistency. Several tracking systems attempt to build upon                                  tegrate deep appearance embeddings into SORT-style [9]
these components: DEVA [33] combines mask propaga-                                           tracking, while more recent methods, including BoT-
tion with box tracking, Grounded SAM2 [34, 35] inte-                                         SORT [37], StrongSORT [13], and Deep OC-SORT [27],
grates grounding-based detection with SAM-style masks,                                       combine motion cues with learned appearance features and,
and MASA [36] uses SAM-derived features for detection                                        in some cases, camera motion compensation [13, 38]. In
matching. Despite their strong segmentation capabilities,                                    most of these approaches, re-ID features are used at every

association step to refine frame-level matching.                   absences. This design enables long-term identity reconnec-
    However, re-ID in MOT is not universally beneficial.           tion without relying on offline post-processing or dataset-
Appearance embeddings extracted from partially occluded,           specific training. McByte++ uses a lightweight, pretrained
motion-blurred, or low-resolution subjects can be unreli-          OSNet [23] re-ID backbone, preserving efficiency and de-
able, and aggressive use of re-ID may amplify association          ployability while improving identity consistency in realistic
errors in crowded scenes. This issue is particularly relevant      sports scenarios.
in sports, where players frequently overlap and visual con-           Several concepts employed in McByte++, includ-
ditions degrade rapidly. Recent analysis [39] systematically       ing long-term memory, appearance representation,
studies these effects and shows that re-ID often provides          deformation-aware tracking, multi-scale processing, and
limited gains or even degrades performance when applied            motion modeling, have also been investigated in the
indiscriminately during short-term association.                    single-object tracking literature [41–45]. While our work
Trajectory forecasting for long-term tracking. Trajec-             focuses on training-free online multi-object tracking in
tory forecasting has emerged as a complementary direction          sports, these studies provide complementary perspectives
for improving long-term multi-object tracking by exploit-          on robust long-term visual tracking.
ing motion histories to predict plausible future object lo-
cations under occlusion or temporary absence. Methods              3. Proposed method
such as Quo Vadis [16] leverage motion prediction to sup-
port long-term identity continuity, while sports-oriented ap-      3.1. Preliminaries
proaches including SportMamba [40] explicitly model non-           Tracking-by-detection methods [11–14, 27, 46] associate
linear player motion. These methods are complementary              detection bounding boxes of the same objects across frames
to McByte++. Whereas they primarily improve associa-               to form tracklets. At each time step, detections in the cur-
tion through learned motion prediction, our work focuses           rent frame are matched to existing tracklets from previous
on training-free online identity reconnection through the se-      frames using association cues such as spatial proximity, mo-
lective integration of masks, re-identification, and camera        tion consistency, and geometric overlap. These cues are
motion compensation.                                               combined to build a cost matrix that reflects the likelihood
Long-term identity association and post-processing. To             of each tracklet-detection pairing. The association problem
improve long-term identity consistency, several works ad-          is then formulated as a bipartite matching task and solved
dress tracking beyond short-term association by performing         using the Hungarian algorithm [26], with matches exceed-
global or post-processing tracklet linking. Graph-based ap-        ing a predefined cost threshold being rejected. Matched de-
proaches such as SUSHI [17] formulate tracking as a hier-          tections extend existing tracklets, while unmatched detec-
archical association problem over extended temporal win-           tions may initialize new tracklets and tracklets unmatched
dows, but rely on offline optimization and introduce sub-          for an extended period are terminated.
stantial computational overhead, making them challeng-                 Similarly as McByte [20], McByte++ builds upon Byte-
ing or even infeasible to apply to long, crowded, or high-         Track [11] as its baseline tracking-by-detection frame-
resolution sports videos. Post-processing methods such as          work. ByteTrack separates detections into high- and low-
Global Tracklet Association [18] refine tracker outputs by         confidence sets and handles them in successive association
first splitting tracklets to mitigate possible identity switches   stages. Association relies primarily on the intersection-
and subsequently linking them to recover long-term identi-         over-union (IoU) metric between predicted tracklet bound-
ties. While effective at improving identity continuity, these      ing boxes and observed detections. Tracklet states are
approaches operate as separate refinement stages rather than       propagated using a linear motion model implemented via
integrated online trackers, adding complexity and limiting         a Kalman filter [25], and the IoU-based cost matrix is con-
their suitability for efficient online sports analytics.           structed as 1 − IoU. The reader is referred to the original
Positioning of McByte++. McByte++ builds upon the                  ByteTrack work for full implementation details.
training-free tracking-by-detection framework introduced               The goal of McByte++ is to develop a robust and effi-
in McByte [20], extending it from short-term mask-guided           cient tracking system for sports videos that operates with-
association toward efficient long-term identity preservation       out any training or dataset-specific tuning. To this end,
through the selective integration of complementary track-          McByte++ augments the baseline tracking-by-detection
ing cues. In contrast to prior approaches that incorpo-            pipeline with additional cues and mechanisms that improve
rate re-identification during every frame-level association        robustness under challenging sports conditions, while main-
stage, McByte++ decouples short-term association from              taining reasonable runtime.
long-term identity recovery by invoking re-identification              Rather than continuously applying all available associa-
only when new tracklets are initialized, allowing them to be       tion cues throughout tracking, McByte++ adopts a selective
connected to previously terminated identities after extended       integration strategy in which each cue is used only when it

is expected to provide complementary information. Tem-
porally propagated masks assist short-term association in
ambiguous or isolated situations, camera motion compen-
sation is applied only when reliable global motion can be
estimated, and re-identification is reserved for reconnecting
newly initialized tracklets with previously terminated long-                  mc < 1.0      mc = 1.0                mc < 1.0         mc = 1.0
                                                                              mf < 1.0      mf << 1.0               mf = 1.0         mf ~ 1.0
term identities. This design preserves the efficiency of the
underlying tracking-by-detection framework while extend-                                                     (a)
ing its capability toward robust long-term tracking.
   The individual components of McByte++ are described                                       Ambiguity handling
in the following subsections. We first present the mask-                                   det1 det2 det3 det4                       det1 det2 det3 det4

guided association inherited from McByte [20], followed                              tr1                                       tr1
                                                                                     tr2         0.35 0.32                     tr2          0.12 0.28
by the proposed long-term re-identification mechanism                                tr3                                       tr3
(Sec. 3.4) and the improved conditional camera motion                                tr4                                       tr4

compensation strategy (Sec. 3.5).
   An overview of the complete McByte++ tracking                                              Isolation handling
pipeline, including mask-based association, long-term re-                                  det1 det2 det3 det4                        det1 det2 det3 det4

                                                                                     tr1         1.0                           tr1          1.0
identification, and camera motion compensation, is shown                             tr2   1.0   0.8   1.0    1.0              tr2    1.0   0.2   1.0   1.0
in Fig. 1.                                                                           tr3         1.0                           tr3          1.0
                                                                                     tr4         1.0                           tr4          1.0

3.2. Mask creation and handling
                                                                                                             (b)
To enrich the association process beyond bounding box ge-
ometry, McByte++ leverages temporally propagated seg-            Figure 2. (a) Examples illustrating how the bounding box cov-
mentation masks as an additional cue. Each active tracklet       erage (mc) and mask fill ratio (mf ) vary depending on the rel-
is associated with a corresponding object mask that is prop-     ative position of a temporally propagated mask (blue) and a de-
agated across frames and updated online. In contrast to the      tection bounding box. The most favorable case for mask-based
original McByte, which relied on a heavier mask propaga-         guidance occurs when both mc and mf are close to 1. (b) Illus-
tion model, McByte++ adopts EdgeTAM [47] as its mask             tration of ambiguity and isolation cases in the association process,
                                                                 where temporally propagated masks can provide additional guid-
propagation module.
                                                                 ance. Ambiguity arises when IoU-based costs are similarly low
    EdgeTAM is a lightweight mask propagation model de-          for multiple entries in a row or column of the cost matrix, while
signed for efficient temporal mask tracking. Its use signifi-    isolation occurs when relevant IoU-based costs are too high to al-
cantly reduces computational overhead compared to earlier        low association despite the absence of ambiguity.
propagation approaches, making it better suited for sports
analytics. In McByte++, EdgeTAM is applied in an end-
to-end manner: once a tracklet is initialized, its associ-       practicality of the overall system.
ated mask is propagated forward in time and updated syn-
chronously with the tracklet state.                              3.3. Regulated use of the mask
    The propagated masks are maintained in alignment with        Although temporally propagated masks provide valuable
the lifespan of tracklets and are updated at each frame as       spatial information, they can occasionally be inaccurate due
part of the tracking loop. These masks are not used as           to drift, partial occlusions, or rapid motion. Therefore,
standalone tracking outputs; instead, they serve as an auxil-    McByte++ integrates mask information into the association
iary signal to support data association, particularly in chal-   process in a regulated manner, ensuring that mask cues in-
lenging scenarios involving close interactions, partial occlu-   fluence matching decisions only when they are likely to be
sions, or abrupt motion. By combining lightweight mask           reliable.
propagation with a regulated integration strategy described          During data association, mask-based guidance is applied
in Sec. 3.3, McByte++ is able to exploit spatial object extent   only in two specific situations: ambiguity and isolation.
information while preserving efficiency.                         Ambiguity occurs when a detection can plausibly match
    Overall, replacing the heavier mask propagation compo-       multiple tracklets, or vice versa, typically due to strong
nent used in the original McByte with EdgeTAM substan-           overlap between bounding boxes leading to similar IoU
tially reduces runtime cost. When combined with a con-           scores. Isolation refers to cases where a tracklet and a detec-
trolled use of mask information in the association process,      tion are spatially distant and their IoU-based cost exceeds
this design allows McByte++ to retain the benefits of mask-      the matching threshold, despite potentially corresponding
based cues while contributing to the improved speed and          to the same object. Such situations commonly arise under

motion blur or abrupt camera movement, where short-term            with a propagated mask and is therefore used to influence
geometric cues alone are insufficient.                             the association cost.
    For each candidate tracklet-detection pair in these cases,        By regulating when and how mask information is in-
McByte++ applies a set of gating conditions before incor-          corporated, McByte++ avoids over-reliance on potentially
porating mask information. Specifically, the following con-        noisy mask predictions. When propagated masks become
ditions must hold:                                                 inaccurate due to drift, severe occlusions, or rapid motion,
1. The temporally propagated mask associated with the              the proposed gating strategy prevents unreliable mask cues
    tracklet is visible in the current frame.                      from influencing the association process. Temporally prop-
2. The mask sufficiently overlaps the detection bounding           agated masks are integrated as an auxiliary association cue
    box, as measured by the mask fill ratio.                       only under controlled conditions, guiding the Hungarian
3. The detection bounding box sufficiently covers the prop-        matching process in ambiguous or isolated cases without
    agated mask, as measured by the bounding box cover-            altering the underlying matching formulation. This design
    age.                                                           allows lightweight mask propagation to effectively assist as-
    To formalize these checks, we define two ratios based on       sociation in challenging scenarios, while preserving robust-
pixel counts. Let mask(trackleti ) denote the propagated           ness, efficiency, and the core structure of the baseline track-
mask associated with tracklet i, and let bboxj denote detec-       ing pipeline.
tion j. The bounding box coverage of the mask is defined
                                                                   3.4. Online Re-Identification for Long-Term Track-
as:
                       |mask(trackleti ) ∩ bboxj |                       ing
            mci,j =                                ,       (1)
                            |mask(trackleti )|                     Sports video analytics frequently requires maintaining iden-
and the mask fill ratio of the bounding box is defined as:         tity consistency over extended temporal gaps caused by oc-
                                                                   clusions, camera motion, or subjects leaving and re-entering
                      |mask(trackleti ) ∩ bboxj |                  the field of view. While short-term association in tracking-
           mf i,j =                               ,         (2)
                              |bboxj |                             by-detection pipelines can be handled reliably using mo-
where | · | denotes set cardinality and both mci,j and mf i,j      tion, geometry, and mask-based cues, these signals alone
take values in [0, 1]. In Fig. 2(a), we illustrate how mc and      are insufficient for long-term identity recovery. McByte++
mf vary depending on the relative position of the tempo-           addresses this challenge through a selective, online re-
rally propagated mask and the detection bounding box. In           identification (re-ID) mechanism designed specifically for
all experiments, the minimum mask fill ratio threshold is set      long-term tracking in sports.
to mf = 0.05, while the minimum mask coverage thresh-              Design principle. A key design choice in McByte++ is
old is set to mc = 0.90. These values are kept fixed across        to decouple re-identification from short-term association.
all datasets and experiments without dataset-specific adjust-      Appearance-based cues are not used during frame-to-frame
ment. Their consistent use across multiple sports bench-           matching or integrated into the primary assignment cost.
marks, camera viewpoints, and scene conditions demon-              Instead, re-ID is invoked selectively to reconnect newly
strates that the proposed operating points generalize well in      initialized tracklets with previously terminated long-term
practice while remaining consistent with the training-free         identities. This avoids known failure modes of re-ID un-
philosophy of McByte++.                                            der partial occlusion, motion blur, and crowded interactions,
    Only when all conditions above are satisfied is the IoU-       while preserving the robustness of motion- and mask-based
based association cost updated using the mask cue:                 short-term tracking.
                                                                   Appearance representation. Appearance descriptors are
                costsi,j         i,j
             (
                     IoU − mf , if cond. (1)-(3) satisfied,
                                                                   extracted using a pretrained OSNet re-identification back-
       i,j
costs =                                                            bone [23], which provides a lightweight and efficient rep-
                costsi,j
                     IoU ,            otherwise.                   resentation suitable for online use. The pretrained model
                                                            (3)    is adopted directly without any fine-tuning on the target
Here, costsi,jIoU denotes  the original IoU-based cost between     datasets, following common practice in tracking systems
tracklet i and detection j, and costsi,j denotes the final as-     that employ off-the-shelf re-ID models [18].
sociation cost. Fig. 2(b) shows how the temporally propa-              For each reliable detection associated with a tracklet, an
gated mask influences the cost matrix and guides the asso-         appearance feature vector ft ∈ Rd is extracted from the
ciation toward the correct tracklet-detection match.               corresponding bounding box and ℓ2 -normalized:
    In this formulation, mci,j is used strictly as a gating cri-
                                                                                                      ft
terion rather than as a cost modifier, since multiple masks                                 f̃t =          .                  (4)
may fully lie within the same bounding box and yield identi-                                        ∥ft ∥2
cal coverage values. In contrast, mf i,j provides a more dis-      Temporal aggregation of appearance features. Single-
criminative measure of how well a detection spatially aligns       frame appearance descriptors are often noisy in sports

videos due to fast motion and partial occlusions. To im-               time, McByte++ leverages re-ID where it is most reliable
prove robustness, McByte++ aggregates appearance infor-                while avoiding its pitfalls in short-term association. Unlike
mation over time at the tracklet level. For a given track-             approaches that rely on appearance cues throughout frame-
let with a set of normalized descriptors {f̃1 , . . . , f̃N }, a       to-frame association, McByte++ uses re-identification only
tracklet-level representation is computed as:                          for reconnecting newly initialized tracklets with previously
                                                                       terminated long-term identities. This selective strategy sub-
                                       N
                                   1 X                                 stantially reduces the influence of occasional appearance
                        favg =           f̃i                    (5)
                                   N i=1                               ambiguities between visually similar players while preserv-
                                                                       ing the benefits of appearance-based long-term identity re-
                                     favg                              covery. Nevertheless, very similar teammates may still oc-
                         f̃avg =                                (6)    casionally remain challenging, particularly under signifi-
                                   ∥favg ∥2
                                                                       cant appearance changes or limited visual evidence. This
This aggregation stabilizes the appearance representation              design enables online long-term tracking without additional
and mitigates the influence of unreliable individual obser-            training, offline processing, or heavy computational over-
vations.                                                               head.
Long-term identity memory. When a tracklet is termi-
nated (e.g., due to extended occlusion or exiting the scene),          3.5. Conditional Camera Motion Compensation
its aggregated descriptor f̃avg is stored in a long-term iden-
tity memory. Each entry in this memory represents a previ-             Sports broadcast videos frequently exhibit strong global
ously observed long-term identity and contains only min-               camera motion due to panning, zooming, and viewpoint
imal information required for future reconnection. The                 changes. If not accounted for, such motion can signifi-
memory is maintained online and updated dynamically dur-               cantly degrade prediction accuracy and association qual-
ing tracking.                                                          ity in tracking-by-detection pipelines. As in the original
Online re-identification and similarity computation. For               McByte framework, McByte++ incorporates camera mo-
each newly initialized tracklet, McByte++ attempts to re-              tion compensation to align track predictions with global
connect it to a stored long-term identity using appearance             frame-to-frame motion. However, McByte++ revises the
similarity. Given the aggregated descriptor of a provisional           way camera motion compensation is applied, addressing
tracklet f̃ (p) and a stored identity descriptor f̃ (m) , similarity   key robustness and efficiency limitations observed in the
is computed using cosine similarity:                                   original formulation.
                                                                     Motivation and limitations of unconditional compensa-
                  sim f̃ (p) , f̃ (m) = f̃ (p) · f̃ (m)          (7)   tion. In the original McByte, camera motion compensation
                                                                       was applied unconditionally whenever enabled. While ef-
Since both descriptors are ℓ2 -normalized, this corresponds            fective under favorable conditions, this strategy could be
to the cosine of the angle between the feature vectors.                harmful when motion estimation was unreliable, for in-
    A long-term identity is transferred (i.e. a reconnec-              stance in scenes with weak texture, heavy motion blur, or
tion is accepted) only if the correspondence satisfies a mu-           largely homogeneous backgrounds. In such cases, inac-
tual best-match criterion. Specifically, a newly initialized           curate motion estimates could lead to distorted bounding
tracklet must identify a terminated long-term identity as its          boxes, unstable Kalman predictions, and severe degradation
most similar candidate, while that terminated identity must            of tracking performance. This observation motivates a more
also identify the same new tracklet as its highest-similarity          controlled use of camera motion compensation.
match among all candidate tracklets. Identity transfer is per-         Conditional application of camera motion compensa-
formed only when both conditions are satisfied and the sim-            tion. McByte++ replaces unconditional camera motion
ilarity exceeds the predefined threshold.                              correction with a conditional application strategy. Cam-
Identity assignment and finalization. If a valid match is              era motion compensation is applied only when the esti-
found, the provisional tracklet inherits the corresponding             mated global motion satisfies a set of reliability criteria de-
long-term identity, and the identity is considered finalized.          signed to prevent degenerate transformations. These crite-
The associated memory entry is then removed to prevent                 ria ensure that the estimated affine transform is physically
duplicate assignments. If no reconnection occurs within a              plausible and does not induce excessive scaling or transla-
short temporal window, the tracklet is confirmed as a new              tion that could collapse or explode bounding boxes. When
long-term identity. This delayed finalization avoids prema-            the estimated motion does not meet these conditions, the
ture identity assignment and reduces the risk of later con-            tracker proceeds without applying camera motion correc-
flicts.                                                                tion, thereby avoiding harmful updates.
    By activating re-identification only for long-term iden-               This reliability-aware design preserves the benefits of
tity recovery and aggregating appearance information over              camera motion compensation when informative motion

cues are present, while preventing failure cases when mo-        fixed confidence threshold of 0.6 across all datasets and se-
tion estimation is unreliable.                                   quences, maintaining a training-free and tuning-free config-
Motion estimation with spatial downscaling. In both              uration.
McByte [20] and McByte++, global camera motion be-                   For mask propagation, McByte++ uses EdgeTAM [47]
tween consecutive frames is modeled as an affine transfor-       as described in Sec. 3.2. In contrast to the original
mation on tracked object positions (their bounding boxes)        McByte [20], which relied on a heavier propagation model,
and estimated using ORB-based feature matching [38]. To          EdgeTAM provides a lightweight alternative with sub-
improve robustness and efficiency in McByte++, frames are        stantially lower computational overhead while maintaining
spatially downscaled prior to feature extraction and match-      sufficient mask quality for association guidance. Mask-
ing. Downscaling reduces sensitivity to noise and motion         based association follows the regulated strategy defined in
blur, stabilizes feature correspondences, and significantly      Sec. 3.3.
lowers the computational cost of motion estimation.                  Camera motion compensation (CMC) is modeled as
    While the original McByte used a fixed downscaling fac-      an affine transformation estimated via ORB-based feature
tor of 2, McByte++ explores larger downscaling factors and       matching (Sec. 3.5). We evaluate both unconditional (orig-
adopts a factor of 4 as a more effective trade-off between       inal, as in McByte) and conditional CMC variants, and ex-
accuracy and efficiency. This choice improves the stability      plore spatial downscaling factors ds ∈ {2, 4, 6} for motion
of motion estimation in challenging sports scenes and con-       estimation. Unless stated otherwise, the selected default
tributes to the overall runtime speed-up of McByte++. A          configuration uses conditional CMC with ds = 4, as mo-
detailed analysis of this trade-off is provided in the experi-   tivated by the ablation study.
mental evaluation and discussion.                                    For the re-identification component (Sec. 3.4), we em-
Temporal consistency and robustness. To further stabilize        ploy a pretrained OSNet backbone. Appearance features are
camera motion compensation over time, McByte++ main-             extracted online from bounding box crops, ℓ2 -normalized,
tains the most recent reliable motion estimate. If a newly       temporally aggregated, and compared using cosine simi-
computed estimate is deemed unreliable, the system avoids        larity. We evaluate similarity thresholds {0.6, 0.7, 0.8, 0.9}
updating the motion correction, preventing abrupt frame-         and select 0.8 as the default configuration based on ablation
to-frame inconsistencies. This temporal consistency mech-        results. No re-ID model training or dataset-specific tuning
anism improves robustness in sequences with intermittent         is performed.
feature degradation or rapid camera changes.                         All experiments are conducted in a training-free manner.
Integration and efficiency considerations. Camera mo-            The same parameter settings are used across all sequences
tion compensation is applied after Kalman filter predic-         and datasets, demonstrating the generality and practical ap-
tion and before data association, ensuring that predicted        plicability of McByte++ for sports tracking.
track states are aligned with global camera motion prior
to matching. Importantly, conditional application and            4.2. Datasets and metrics
increased downscaling reduce unnecessary computation,            We evaluate McByte++ on sports-oriented multi-
making camera motion compensation both safer and more            object tracking benchmarks, including SportsMOT [1],
efficient. Alongside other system-level improvements,            SoccerNet-tracking 2022 [2], and SoccerNet-tracking
this contributes to the improved runtime performance of          Challenge 2023. All datasets operate at 25 FPS.
McByte++ compared to the original McByte, while main-               SportsMOT [1] contains basketball, volleyball, and soc-
taining or improving tracking accuracy.                          cer sequences captured from diverse indoor and outdoor
                                                                 court views. The dataset features rapid player motion, fre-
4. Experiments and discussion                                    quent occlusions, and strong camera movement. We use
                                                                 YOLOX detections pre-trained on SportsMOT following
4.1. Implementation details                                      community standards for fair comparison.
McByte++ is built upon the ByteTrack [11] tracking-by-              SoccerNet-tracking 2022 [2] consists of soccer match
detection framework. For object detections, we follow the        videos with visually similar players within teams and con-
baseline setup and use YOLOX [48] detectors pre-trained          tinuous camera motion. For the test split, oracle detections
on the respective datasets, unless stated otherwise. We do       are provided, allowing evaluation of pure tracking perfor-
not train or fine-tune detectors within this work. To ensure     mance.
fair comparison, we use the same detections as the baseline         SoccerNet-tracking Challenge 2023 extends the bench-
and other compared tracking methods whenever possible.           mark by new sequences, yet without provided detections.
   Detections are divided into high- and low-confidence          For this split, we use YOLOX trained on SportsMOT to gen-
groups following ByteTrack. Unlike some approaches that          erate detections. Due to the unexpected unavailability of the
tune confidence thresholds per sequence, we employ a             evaluation server during the preparation of this work, com-

  Method                       HOTA↑      IDF1↑     MOTA↑    FPS↑       Method                       HOTA↑      IDF1↑     MOTA↑    FPS↑
       Unconditional camera motion compensation – no re-ID                   Unconditional camera motion compensation – no re-ID
  McByte [20]                 85.0      79.9       96.8      1.04       McByte [20]                 76.9      77.5       97.2      3.60
  McByte++, ds=2 †            84.6      79.5       97.0      6.49       McByte++, ds=2 †            75.9      76.3       96.9      11.88
  McByte++, ds=4              84.1      78.9       97.1      10.51      McByte++, ds=4              75.9      76.3       96.9      18.65
  McByte++, ds=6              83.4      78.0       97.0      10.33      McByte++, ds=6              72.2      71.3       96.2      13.68
        Conditional camera motion compensation – no re-ID                     Conditional camera motion compensation – no re-ID
  McByte++, ds=2               84.6     79.5       97.0       6.58      McByte++, ds=2               75.9     76.2       96.9      12.07
  McByte++, ds=4               84.1     78.9       97.1      10.71      McByte++, ds=4               75.8     76.0       96.9      19.08
  McByte++, ds=6               83.1     77.7       97.0      10.45      McByte++, ds=6               73.8     73.3       96.6      16.78
                    With re-ID, online processing                                         With re-ID, online processing
  McByte++ re-ID sim th=0.6      85.7      82.9      97.1    8.70       McByte++ re-ID sim th=0.6      78.9      83.2      96.9    14.54
  McByte++ re-ID sim th=0.7      86.9      84.4      97.1    8.69       McByte++ re-ID sim th=0.7      79.5      83.7      96.9    14.53
  McByte++ re-ID sim th=0.8      87.5      84.5      97.1    8.69       McByte++ re-ID sim th=0.8      79.9      83.6      96.9    14.57
  McByte++ re-ID sim th=0.9      85.0      80.3      97.1    8.67       McByte++ re-ID sim th=0.9      76.8      77.6      96.9    14.57
                 With re-ID, offline post-processing                                   With re-ID, offline post-processing
  McByte++ with GTA               88.6      87.2     97.1    7.46       McByte++ with GTA               81.5      86.0     96.8    12.49

Table 1. Ablation study on SoccerNet-tracking 2022 (test split)       Table 2. Ablation study on SportsMOT (test split) under identi-
evaluating the impact of mask replacement, camera motion com-         cal detection settings. The table evaluates unconditional and con-
pensation (CMC) strategy, spatial downscaling factor (ds), and        ditional CMC, spatial downscaling factors (ds), and online re-
online re-identification. Results are reported using identical or-    identification thresholds. Runtime improvements resulting from
acle detections. Runtime (FPS) improvements resulting from            lightweight mask propagation and optimized CMC are explicitly
lightweight mask propagation and optimized CMC are explicitly         reported. Color highlights follow the same convention as in Ta-
reported. The original McByte is highlighted in yellow. The se-       ble 1.
lected default McByte++ configuration (conditional CMC with
ds = 4) is highlighted in green. The best online re-ID configu-
ration and the offline re-ID configuration are highlighted in blue.   of McByte++, including camera motion compensation
                                                                      (CMC), spatial downscaling, and re-identification. All vari-
                                                                      ants use EdgeTAM for mask propagation.
parisons on this split are limited to McByte and McByte++
variants.
                                                                      Impact of mask replacement and CMC downscal-
   Across all datasets, we use identical detections for
                                                                      ing (unconditional CMC). We first evaluate McByte++
McByte++ and other tracking methods whenever possible
                                                                      without re-identification, using the same unconditional
to ensure fair comparison. No detector retraining is per-
                                                                      CMC strategy as in the original McByte and varying the
formed.
                                                                      spatial downscaling factor ds ∈ {2, 4, 6}. The original
   We report three standard MOT metrics: HOTA [49],
                                                                      McByte results are shown for reference (highlighted in yel-
IDF1 [50], and MOTA [51]. HOTA jointly evaluates de-
                                                                      low in Tables 1 and 2). The variant with † denotes a
tection, localization, and association quality, while IDF1
                                                                      configuration where only the mask propagation model is
measures identity preservation and long-term consistency.
                                                                      changed (from Cutie [22] in McByte to EdgeTAM [47] in
MOTA primarily reflects detection accuracy and is included
                                                                      McByte++), showing its impact, while all the other settings
for completeness. Since McByte++ focuses on improving
                                                                      remain the same between the two tracking algorithms.
identity consistency and long-term tracking, we emphasize
                                                                         On SoccerNet-tracking, replacing the original mask
HOTA and IDF1 in the analysis, while interpreting MOTA
                                                                      propagation module with EdgeTAM while keeping ds = 2
cautiously when oracle detections are provided.
                                                                      yields comparable tracking performance (HOTA 84.6 vs.
Data Availability. The datasets analysed during the                   85.0, IDF1 79.5 vs. 79.9), but dramatically improves run-
current study are available in the following repositories:            time from 1.04 FPS to 6.49 FPS, representing more than
SoccerNet-tracking [2, 3] at https://github.com/                      a sixfold speed increase. Increasing ds to 4 further boosts
SoccerNet / sn - tracking and SportsMOT [1] at                        runtime to 10.51 FPS with only minor performance degra-
https://github.com/MCG-NJU/SportsMOT.                                 dation (HOTA 84.1, IDF1 78.9). On SportsMOT, where
                                                                      runtime increases from 3.60 FPS (McByte) to 18.65 FPS
4.3. Ablation study
                                                                      (McByte++, ds = 4), HOTA and IDF1 values drop by
We perform extensive ablation studies on SoccerNet-                   around 1%.
tracking 2022 (test split) and SportsMOT (test split)                    These results demonstrate that replacing the heavy mask
to evaluate the contribution of individual components                 propagation module with EdgeTAM substantially reduces

computational cost while preserving similar tracking accu-        Method                   HOTA↑     IDF1↑      MOTA↑     FPS↑
racy.                                                                                    Online processing
                                                                  McByte [20]                64.1      76.5      81.8      1.46
                                                                  McByte++, no re-ID         62.4      74.1      81.7     15.05
                                                                  McByte++, with re-ID       64.3      78.6      81.8     11.13
Conditional camera motion compensation. We next
evaluate the conditional CMC strategy described in Sec. 3.5.                     Offline, with postprocessing
                                                                  McByte++ with GTA        65.7      80.7        81.7     10.06
Compared to unconditional CMC, conditional compensa-
tion maintains similar HOTA and IDF1 values but fur-
                                                               Table 3. Results on SoccerNet-tracking Challenge 2023 split
ther stabilizes performance and slightly improves runtime.
                                                               using YOLOX detections trained on SportsMOT. Due to unex-
On SoccerNet-tracking with ds = 4, conditional CMC             pected unavailability of the official evaluation server during prepa-
achieves 10.71 FPS compared to 10.51 FPS with uncondi-         ration of this work, comparisons are limited to McByte vari-
tional CMC, while maintaining identical HOTA (84.1). On        ants. McByte++ demonstrates improved identity preservation and
SportsMOT, conditional CMC with ds = 4 reaches 19.08           substantially higher runtime efficiency compared to the original
FPS.                                                           McByte.
   Across both datasets, ds = 4 consistently provides the
best trade-off between accuracy and efficiency. Therefore,
we adopt conditional CMC with ds = 4 (highlighted in           Offline post-processing with GTA-link. For complete-
green) as the default configuration for subsequent experi-     ness, we also evaluate offline post-processing using GTA-
ments.                                                         link [18], applied to the conditional CMC configuration
                                                               (ds = 4). On SoccerNet-tracking, GTA-link further im-
                                                               proves HOTA to 88.6 and IDF1 to 87.2, achieving gains of
Online re-identification. We then integrate the online         +4.5 HOTA and +8.3 IDF1 over the green no-re-ID variant.
re-identification mechanism described in Sec. 3.4. On          On SportsMOT, GTA-link achieves HOTA 81.5 and IDF1
SoccerNet-tracking, adding re-ID significantly improves        86.0. Runtime increases (FPS decreases) compared to pure
identity-related metrics. With similarity threshold 0.8,       online processing due to the additional offline step.
HOTA increases from 84.1 to 87.5 (+3.4), and IDF1                 These results confirm that global post-processing can
increases from 78.9 to 84.5 (+5.6), while runtime re-          further enhance identity consistency. However, unlike our
mains at 8.69 FPS. Similar improvements are observed           online re-ID mechanism, GTA-link operates offline and re-
on SportsMOT, where HOTA improves from 75.8 to 79.9            quires a complete tracker output as input.
(+4.1) and IDF1 from 76.0 to 83.6 (+7.6). MOTA remains
largely unchanged, confirming that improvements stem pri-      SoccerNet-tracking Challenge 2023 split. We addition-
marily from enhanced identity preservation rather than de-     ally report results on the SoccerNet-tracking Challenge
tection differences.                                           2023 split (Table 3), where detections are not provided. We
    The similarity threshold study shows that overly low       use YOLOX [48] trained on SportsMOT [1]. Due to the
thresholds (e.g., 0.6) introduce incorrect long-term asso-     unexpected unavailability of the official evaluation server,
ciations by allowing visually similar yet distinct players     comparisons are limited to McByte variants.
to be merged into the same identity. Conversely, overly           Even under these constraints, McByte++ with online re-
high thresholds (0.9) become too restrictive and may pre-      ID improves IDF1 from 74.1 to 78.6 and maintains competi-
vent correct reconnection of the same player after appear-     tive HOTA compared to the original McByte, while achiev-
ance changes caused by pose variation, viewpoint changes,      ing more than a sevenfold speed increase (15.05 FPS vs.
or illumination differences. A threshold of 0.8 consistently   1.46 FPS for the no-re-ID variant). These results further val-
provides the best overall balance between these two effects,   idate the robustness and practical efficiency of McByte++.
achieving the highest HOTA and IDF1 across the evaluated
datasets, while MOTA and runtime remain largely unaf-          4.4. State-of-the-art comparison
fected. Consequently, 0.8 is selected as a robust operating    We compare McByte++ against representative recent multi-
point and used in all subsequent experiments (highlighted      object tracking methods on SoccerNet-tracking 2022 and
in blue).                                                      SportsMOT. Whenever possible, quantitative comparisons
    Qualitative examples of long-term identity preservation    are performed under identical detection and evaluation set-
are shown in Fig. 3, where players temporarily leave the       tings to ensure a fair assessment of the association algo-
field of view and are correctly re-associated upon reappear-   rithm itself. For benchmarks where results under different
ance without identity switches. This illustrates the effec-    detector configurations are available, we explicitly distin-
tiveness of the online re-ID mechanism in maintaining long-    guish methods evaluated with their own detections from
term identities in sports scenarios.                           those evaluated using identical detections, since detector

                    Visualizations without masks                                      Visualizations with masks




                                           Frame 98 - players with IDs 1 and 2 present.




                                           Frame 246 - players with IDs 1 and 2 absent.




                                    Frame 305 - player with ID 2 reappears and is recognized.




                                    Frame 574 - player with ID 1 reappears and is recognized.

Figure 3. Qualitative example of long-term identity preservation on SoccerNet-tracking. Players temporarily leave the field of view
and reappear after several frames. McByte++ successfully reconnects the tracklets using online re-identification, preserving the original
identity without introducing an ID switch. Bounding boxes are shown for clarity, while masks predicted by EdgeTAM are visualized only
to illustrate spatial alignment and how they are used by McByte++. This example highlights the effectiveness of the online long-term
identity association mechanism in realistic sports scenarios with frequent occlusions and camera motion.

  Method                        Train   HOTA↑      IDF1↑    MOTA↑       dicative of tracking performance differences. For this rea-
  The same detections                                                   son, we focus our analysis on HOTA and IDF1.
  ByteTrack [11]                  ✕       72.1      75.3      94.5          Among methods evaluated under identical detection
  OC-SORT [12]                    ✕       82.0      76.3      98.3      settings, McByte++ with online re-identification achieves
  McByte [20]                     ✕       85.0      79.9      96.8
  McByte++, online                ✕       87.5      84.5      97.1
                                                                        HOTA 87.5 and IDF1 84.5, outperforming ByteTrack (72.1
  McByte++, offline with GTA      ✕       88.6      87.2      97.1      / 75.3) as well as the original McByte (85.0 / 79.9). The of-
                                                                        fline variant with GTA-link further increases performance
Table 4. Comparison with state-of-the-art tracking methods on           to HOTA 88.6 and IDF1 87.2, achieving the highest iden-
SoccerNet-tracking 2022 (test split). Oracle detections are used        tity preservation among compared methods.
when provided. McByte++ operates without any detector retrain-              Compared to the original McByte, McByte++ improves
ing or dataset-specific tuning. HOTA and IDF1 are emphasized            HOTnA by +2.5 and IDF1 by +4.6 in the online setting,
as primary identity and association metrics. The best results per       and by +3.6 and +7.3 respectively when combined with of-
metrics are in bold and second-best are underlined.                     fline post-processing. MOTA remains comparable across
                                                                        variants because all compared methods use the same de-
  Method                        Train   HOTA↑      IDF1↑    MOTA↑       tector outputs. Consequently, the proposed improvements
  Detections on their own                                               primarily affect the association stage, leading to enhanced
  GTR [52]                        ✓       54.5      55.8      67.9      long-term identity consistency reflected by higher HOTA
  CenterTrack [53]                ✓       62.7      60.0      90.8
                                                                        and IDF1 rather than changes in detection accuracy.
  MeMOTR [5]                      ✓       70.0      71.4      91.5
  MOTIP [7]                       ✓       71.9      75.0      92.9
  MotionTrack [54]                ✓       74.0      74.0      96.6
  Deep-EIoU [55]                  ✓       77.2      79.8      96.3      SportsMOT. Table 5 reports results on SportsMOT. This
  SportMamba [40]                 ✓       77.3      77.7      96.9      benchmark includes diverse sports scenes with strong cam-
  The same detections                                                   era motion and frequent occlusions. Under identical detec-
  MixSORT [1]                     ✓       74.1      74.4      96.5      tion settings, McByte++ (online) achieves HOTA 79.9 and
  DiffMOT [56]                    ✓       76.2      76.1      97.1
  ByteTrack [11]                  ✕       62.1      69.1      93.4
                                                                        IDF1 83.6, surpassing ByteTrack (62.1 / 69.1) and the orig-
  OC-SORT [12]                    ✕       68.1      68.0      93.4      inal McByte (76.9 / 77.5). The offline variant with GTA-
  McByte [20]                     ✕       76.9      77.5      97.2      link further improves performance to HOTA 81.5 and IDF1
  McByte++, online                ✕       79.9      83.6      96.9      86.0.
  McByte++, offline with GTA      ✕       81.5      86.0      96.8
                                                                           Compared to McByte, McByte++ improves HOTA by
                                                                        +3.0 and IDF1 by +6.1 in the online setting, and by +4.6
Table 5. Comparison with state-of-the-art tracking methods on
                                                                        and +8.5 respectively with offline post-processing. MOTA
SportsMOT (test split). Results are reported under identical de-
tection settings when possible. McByte++ achieves the highest
                                                                        differences remain small because the detector outputs are
HOTA and IDF1 among multi-object tracking approaches while              identical across the compared tracking variants. Since
maintaining a fully training-free pipeline. The best results per met-   McByte++ improves tracklet association rather than object
rics are in bold and second-best are underlined.                        detection, its gains are naturally reflected in identity-aware
                                                                        metrics such as HOTA and IDF1.
                                                                           Notably, McByte++ achieves the highest HOTA and
training, tracker supervision, adaptation procedures, and               IDF1 among the listed tracking-by-detection approaches
evaluation protocols can substantially influence the reported           under the same detection regime. Training-based methods
performance. Furthermore, recent publications do not al-                evaluated with their own detections are included for refer-
ways report evaluations against a common set of existing                ence; however, direct comparison is influenced by differ-
methods or benchmark baselines, making exhaustive cross-                ences in detector training and supervision.
paper comparison inherently difficult. We therefore prior-
itize comparisons that can be interpreted under compara-
ble evaluation settings. We additionally distinguish between            SoccerNet-tracking Challenge 2023. On the SoccerNet-
training-based and training-free tracking approaches when-              tracking Challenge 2023 split (Table 3), detections are not
ever appropriate. McByte++ operates without detector re-                provided and we use YOLOX trained on SportsMOT. Due
training, dataset-specific tuning, or model fine-tuning.                to the unexpected unavailability of the official evaluation
                                                                        server during the preparation of this work, comparisons are
SoccerNet-tracking 2022. Table 4 presents results on the                limited to McByte variants. Even under these conditions,
SoccerNet-tracking 2022 test set. Since oracle detections               McByte++ consistently improves IDF1 and HOTA com-
are provided for this benchmark, MOTA values are primar-                pared to the original McByte while maintaining substan-
ily influenced by detection quality and are therefore less in-          tially higher runtime efficiency.

  Method                              HOTA↑     IDF1↑    MOTA↑             Mask-based tracking systems, while effective for single-
  DEVA, original settings              39.3      37.3     -109.6       object or short-term segmentation tasks, face challenges
  DEVA, with YOLOX                     42.4      42.1      -57.0       in the multi-object tracking setting. DEVA lacks an ex-
  Grounded SAM 2, original settings    45.9      44.7      -13.9       plicit tracklet management mechanism, which can lead to
  Grounded SAM 2, with YOLOX           66.1      70.2      91.4        fragmented identities and unstable MOTA when identity
  MASA, original settings              39.4      35.7      -27.2       switches accumulate. Grounded SAM 2 relies on segment-
  MASA, with YOLOX                     73.6      71.2      97.0        level tracking, but merging segments into coherent tracklets
  McByte                               83.9      83.6      98.9        can be inconsistent in crowded sports scenes. MASA shows
  McByte++, online                     85.5      87.6      98.7        limitations under longer occlusions and rapid re-entries, oc-
  McByte++, offline with GTA           87.2      90.4      98.6        casionally failing to maintain identity continuity.
                                                                           In contrast, McByte++ incorporates a lightweight seg-
Table 6. Comparison with segmentation-based tracking sys-              mentation module (EdgeTAM [47]) as an auxiliary cue
tems on SportsMOT validation set. Results are reported using           within a structured tracking-by-detection framework. As
both original method settings and YOLOX detections trained on          demonstrated both in the original McByte [20] and in this
SportsMOT. McByte++ integrates lightweight mask propagation            work, segmentation masks alone are insufficient for robust
within a structured tracking-by-detection framework and achieves
                                                                       multi-object tracking in sports. However, when integrated
superior identity preservation compared to pure mask-based ap-
                                                                       in a regulated manner together with bounding box associ-
proaches. The original McByte is also listed for reference. The
best results per metrics are in bold and second-best are underlined.   ation, camera motion compensation, and re-identification,
                                                                       mask information significantly enhances association robust-
                                                                       ness.
Summary. Across benchmarks, McByte++ consistently
                                                                           Overall, these results highlight that while pure mask-
improves identity preservation and long-term tracking per-
                                                                       based tracking systems struggle in dense sports scenarios,
formance compared to the original McByte and other
                                                                       the structured integration of lightweight mask propagation
training-free baselines, while maintaining a fully training-
                                                                       within McByte++ yields superior multi-object tracking per-
free pipeline. When combined with offline post-processing,
                                                                       formance, with McByte++ achieving the strongest identity
McByte++ achieves the strongest identity metrics among
                                                                       preservation among all compared approaches.
compared approaches. These results demonstrate that ro-
                                                                       A note on SAM3.            It is worth noting that recent
bust long-term tracking in sports can be achieved without
                                                                       segmentation-based trackers such as SAM3 [57] repre-
dataset-specific training or parameter tuning.
                                                                       sent powerful advances in video object tracking. How-
4.5. Comparison with mask-based methods                                ever, we were unable to evaluate SAM3 within our exper-
                                                                       imental setup due to its substantial memory requirements,
To further evaluate the role of segmentation-based ap-
                                                                       which exceeded the available GPU resources for processing
proaches in sports multi-object tracking, we compare
                                                                       long multi-object sports sequences. In practice, the high
McByte++ with representative mask-based tracking sys-
                                                                       VRAM consumption of such models poses challenges for
tems, including DEVA [33], Grounded SAM 2 [34, 35], and
                                                                       dense sports tracking scenarios with dozens of simultane-
MASA [36]. Experiments are conducted on the SportsMOT
                                                                       ously visible subjects and extended video durations typical
validation set using both the original settings of each
                                                                       of MOT benchmarks. These practical constraints further
method and YOLOX [48] detections trained on SportsMOT
                                                                       motivate lightweight and structured tracking-by-detection
for fair comparison. We also list the original McByte [20]
                                                                       frameworks, such as McByte++, which integrate segmen-
for reference.
                                                                       tation cues efficiently while remaining scalable and deploy-
    As shown in Table 6, McByte++ (both online and of-                 able on standard hardware.
fline variants) outperforms all compared mask-based meth-
ods across HOTA and IDF1, while maintaining competi-
                                                                       5. Conclusion
tive MOTA. Compared to the original McByte, McByte++
further improves identity-related metrics, demonstrating the           We presented McByte++, a training-free framework for ef-
benefit of conditional camera motion compensation and                  ficient and long-term multi-object tracking in sports. By in-
long-term re-identification.                                           tegrating lightweight mask propagation, conditional camera
    The particularly large improvement observed for MASA               motion compensation, and online re-identification within
when replacing the original detections with YOLOX de-                  a structured tracking-by-detection pipeline, McByte++ im-
tections suggests a stronger dependence on detection qual-             proves identity preservation while substantially increasing
ity than in the compared tracking-by-detection methods.                runtime efficiency compared to the original McByte.
Cleaner detections reduce false tracklet initialization and                Across SportsMOT and SoccerNet benchmarks,
provide more reliable mask initialization, resulting in sub-           McByte++ consistently enhances HOTA and IDF1, demon-
stantially improved tracking performance.                              strating effective long-term identity association when

players leave and re-enter the field of view. At the same            [8] Meinhardt, T., Kirillov, A., Leal-Taixe, L. & Feichtenhofer,
time, replacing heavy segmentation components with                       C. Trackformer: Multi-object tracking with transformers.
a lightweight alternative and regulating camera motion                   In The IEEE Conference on Computer Vision and Pattern
compensation enables significant computational gains                     Recognition (CVPR) (2022). 1
without compromising accuracy.                                       [9] Bewley, A., Ge, Z., Ott, L., Ramos, F. & Upcroft, B. Simple
   These results demonstrate that efficient long-term track-             online and realtime tracking. In 2016 IEEE International
                                                                         Conference on Image Processing (ICIP), 3464–3468 (2016).
ing does not require increasingly complex end-to-end ar-
                                                                         1, 3
chitectures. Instead, McByte++ shows that selectively in-
                                                                    [10] Wojke, N., Bewley, A. & Paulus, D. Simple online and
tegrating complementary motion, spatial, and appearance
                                                                         realtime tracking with a deep association metric. In 2017
cues within a structured tracking-by-detection framework                 IEEE International Conference on Image Processing (ICIP),
can substantially improve long-term identity preservation                3645–3649 (IEEE, 2017). 3
while maintaining computational efficiency.                         [11] Zhang, Y. et al. Bytetrack: Multi-object tracking by associ-
   McByte++ provides a practical foundation for real-world               ating every detection box (2022). 2, 4, 8, 12
sports analytics systems and illustrates the continued rel-         [12] Cao, J., Pang, J., Weng, X., Khirodkar, R. & Kitani, K.
evance of efficient, structured tracking frameworks in dy-               Observation-centric sort: Rethinking sort for robust multi-
namic multi-object environments.                                         object tracking. In Proceedings of the IEEE/CVF Confer-
                                                                         ence on Computer Vision and Pattern Recognition (CVPR),
Acknowledgement                                                          9686–9696 (2023). 2, 12
                                                                    [13] Du, Y. et al. Strongsort: Make deepsort great again. IEEE
This work has been supported by the French government,                   Transactions on Multimedia (2023). 1, 2, 3
through the 3IA Cote d’Azur Investments in the project              [14] Yang, M. et al. Hybrid-sort: Weak cues matter for online
managed by the National Research Agency (ANR) with the                   multi-object tracking. In Proceedings of the AAAI Confer-
reference number ANR-23-IACL-0001. The funder played                     ence on Artificial Intelligence, vol. 38, 6504–6512 (2024). 1,
no role in study design, data collection, analysis and inter-            2, 4
pretation of data, or the writing of this manuscript.               [15] Bergmann, P., Meinhardt, T. & Leal-Taixé, L. Tracking with-
   This work was granted access to the HPC resources of                  out bells and whistles. In The IEEE International Conference
IDRIS under the allocation 2025-AD011014370 made by                      on Computer Vision (ICCV) (2019). 1
GENCI.                                                              [16] Dendorfer, P., Yugay, V., Ošep, A. & Leal-Taixé, L. Quo
                                                                         vadis: Is trajectory forecasting the key towards long-term
References                                                               multi-object tracking? In Conference on Neural Informa-
                                                                         tion Processing Systems (2022). 1, 4
 [1] Cui, Y. et al. Sportsmot: A large multi-object track-          [17] Cetintas, O., Brasó, G. & Leal-Taixé, L. Unifying short and
     ing dataset in multiple sports scenes. Proceedings of the           long-term tracking with graph hierarchies. In Proceedings of
     IEEE/CVF International Conference on Computer Vision                the IEEE/CVF Conference on Computer Vision and Pattern
     (ICCV) (2023). 1, 2, 8, 9, 10, 12                                   Recognition (CVPR), 22877–22887 (2023). 1, 4
 [2] Cioppa, A. et al. Soccernet-tracking: Multiple object track-   [18] Sun, J., Huang, H.-W., Yang, C.-Y. & Hwang, J.-N.
     ing dataset and benchmark in soccer videos. In Proceedings          Gta: Global tracklet association for multi-object tracking in
     of the IEEE/CVF Conference on Computer Vision and Pat-              sports. In Proceedings of the Asian Conference on Computer
     tern Recognition, 3491–3502 (2022). 2, 8, 9                         Vision, 421–434 (Springer, 2024). 1, 4, 6, 10
 [3] Cioppa, A. et al. SoccerNet 2023 challenges results (2023).    [19] Wang, Q., Zheng, Y., Pan, P. & Xu, Y. Multiple ob-
     URL https://hal.science/hal-04462235. Soc-                          ject tracking with correlation learning. In Proceedings of
     cerNet 2023 Challenges Results. 1, 9                                the IEEE/CVF Conference on Computer Vision and Pattern
 [4] Zeng, F. et al. Motr: End-to-end multiple-object tracking           Recognition (CVPR), 3876–3886 (2021). 1
     with transformer. In European Conference on Computer Vi-       [20] Stanczyk, T., Yoon, S. & Bremond, F. No train yet gain:
     sion (ECCV) (2022). 1                                               Towards generic multi-object tracking in sports and beyond.
 [5] Gao, R. & Wang, L. MeMOTR: Long-term memory-                        In Proceedings of the Computer Vision and Pattern Recog-
     augmented transformer for multi-object tracking. In Pro-            nition Conference (CVPR) Workshops – the CVsports Work-
     ceedings of the IEEE/CVF International Conference on                shop, 6039–6048 (2025). 1, 3, 4, 5, 8, 9, 10, 12, 13
     Computer Vision (ICCV), 9901–9910 (2023). 12                   [21] Cheng, H. K. & Schwing, A. G. XMem: Long-term
 [6] Zhang, Y., Wang, T. & Zhang, X. Motrv2: Bootstrapping               video object segmentation with an atkinson-shiffrin memory
     end-to-end multi-object tracking by pretrained object detec-        model. In Proceedings of the European Conference on Com-
     tors. In Proceedings of the IEEE/CVF Conference on Com-             puter Vision (ECCV) (2022). 1, 3
     puter Vision and Pattern Recognition (CVPR), 22056–22065       [22] Cheng, H. K., Oh, S. W., Price, B., Lee, J.-Y. & Schwing,
     (2023).                                                             A. Putting the object back into video object segmentation.
 [7] Gao, R., Zhang, Y. & Wang, L. Multiple object tracking as           In Proceedings of the IEEE/CVF Conference on Computer
     id prediction (2024). 2403.16848. 12                                Vision and Pattern Recognition (CVPR) (2024). 1, 3, 9

[23] Zhou, K., Yang, Y., Cavallaro, A. & Xiang, T. Omni-scale         [38] Rublee, E., Rabaud, V., Konolige, K. & Bradski, G. Orb: an
     feature learning for person re-identification. In ICCV (2019).        efficient alternative to sift or surf. 2564–2571 (2011). 3, 8
     2, 3, 4, 6                                                       [39] Stanczyk, T. & Bremond, F. Does Re-ID Really Help in
[24] Zheng, L. et al. Scalable person re-identification: A bench-          Multi-Object Tracking? In SCCAI 2025 - South Cauca-
     mark. In Proceedings of the IEEE International Conference             sus Conference on Artificial Intelligence (Tbilisi, Georgia,
     on Computer Vision (ICCV) (2015). 2, 3                                2025). URL https://inria.hal.science/hal-
[25] Kalman, R. E. A New Approach to Linear Filtering and                  05462063. 4
     Prediction Problems. Journal of Basic Engineering 82,            [40] Khanna, D., Bright, J., Chen, Y. & Zelek, J. Sportmamba:
     35–45 (1960). URL https://doi.org/10.1115/                            Adaptive non-linear multi-object tracking with state space
     1.3662552. https://asmedigitalcollection.                             models for team sports. In Proceedings of the IEEE/CVF
     asme.org/fluidsengineering/article- pdf/                              Conference on Computer Vision and Pattern Recognition
     82/1/35/5518977/35_1.pdf. 2, 4                                        (CVPR) Workshops, 6189–6199 (2025). 4, 12
[26] Kuhn, H. W. The hungarian method for the assignment prob-
                                                                      [41] Zhang, Y., Pan, H., Wang, J. & Sun, W. Facing com-
     lem. Naval Research Logistics Quarterly 2, 83–97 (1955).
                                                                           pletely occluded short-term tracking based on correlation fil-
     URL https://onlinelibrary.wiley.com/doi/
                                                                           ters. IEEE Transactions on Instrumentation and Measure-
     abs / 10 . 1002 / nav . 3800020109.                https : / /
                                                                           ment 72, 1–15 (2023). 4
     onlinelibrary.wiley.com/doi/pdf/10.1002/
     nav.3800020109. 2, 4                                             [42] Zhang, Y. & Sun, H. Optimizing intrinsic representa-
                                                                           tion for tracking. Knowledge-Based Systems 297, 111955
[27] Maggiolino, G., Ahmad, A., Cao, J. & Kitani, K. Deep oc-
                                                                           (2024). URL https://www.sciencedirect.com/
     sort: Multi-pedestrian tracking by adaptive re-identification.
                                                                           science/article/pii/S0950705124005896.
     arXiv preprint arXiv:2302.11813 (2023). 2, 3, 4
[28] Segu, M. et al. Samba: Synchronized set-of-sequences             [43] Zhang, Y., Pan, H. & Wang, J. Enabling deformation
     modeling for multiple object tracking.           In The Thir-         slack in tracking with temporally even correlation filters.
     teenth International Conference on Learning Representa-               Neural Networks 181, 106839 (2025). URL https :
     tions (2025). URL https : / / openreview . net /                      //www.sciencedirect.com/science/article/
     forum?id=OeBY9XqiTz. 2                                                pii/S0893608024007639.
[29] Kim, J. & Yoon, K.-J. Gated temporal fusion transform-           [44] Zhang, Y. & Sun, H. Decoding split-frequency representa-
     ers for robust multi-object tracking. In Proceedings of the           tion for cross-scale tracking. Neural Networks 189, 107587
     IEEE/CVF Winter Conference on Applications of Computer                (2025). URL https://www.sciencedirect.com/
     Vision (WACV), 4525–4534 (2026). 2                                    science/article/pii/S0893608025004678.
[30] Song, Z., Yu, J., Chen, Y.-P. P., Yang, W. & Wang, X.            [45] Sun, H., Zhang, Y., Zhang, H., Qiu, X. & Rudas, I. J. Learn-
     Hypergraph-state collaborative reasoning for multi-object             ing distance constrained transformation for video tracking in
     tracking. In Proceedings of the IEEE/CVF Conference on                car-following. IEEE Transactions on Cybernetics 55, 3747–
     Computer Vision and Pattern Recognition (CVPR), 28123–                3759 (2025). 4
     28133 (2026). 2                                                  [46] Yang, F., Odashima, S., Masui, S. & Jiang, S. Hard to
[31] Guo, W., Zhao, P., Wang, Z., Hu, Y. & Gao, J. Dual-level              track objects with irregular motions and similar appear-
     adaptation for multi-object tracking: Building test-time cal-         ances? make it easier by buffering the matching space. In
     ibration from experience and intuition. In Proceedings of             Proceedings of the IEEE/CVF Winter Conference on Appli-
     the IEEE/CVF Conference on Computer Vision and Pattern                cations of Computer Vision (WACV), 4799–4808 (2023). 4
     Recognition (CVPR), 28190–28200 (2026). 2                        [47] Zhou, C. et al. Edgetam: On-device track anything model.
[32] Kirillov, A. et al. Segment anything. Proceedings of the              arXiv preprint arXiv:2501.07256 (2025). 5, 8, 9, 13
     IEEE/CVF International Conference on Computer Vision
                                                                      [48] Ge, Z., Liu, S., Wang, F., Li, Z. & Sun, J. Yolox: Exceed-
     (ICCV) (2023). 3
                                                                           ing yolo series in 2021. arXiv preprint arXiv:2107.08430
[33] Cheng, H. K., Oh, S. W., Price, B., Schwing, A. & Lee, J.-
                                                                           (2021). 8, 10, 13
     Y. Tracking anything with decoupled video segmentation. In
     Proceedings of the IEEE/CVF International Conference on          [49] Luiten, J. et al. Hota: A higher order metric for evaluating
     Computer Vision (ICCV) (2023). 3, 13                                  multi-object tracking. International Journal of Computer Vi-
                                                                           sion 1–31 (2020). 9
[34] Ravi, N. et al. Sam 2: Segment anything in images and
     videos. arXiv preprint arXiv:2408.00714 (2024). URL              [50] Ristani, E., Solera, F., Zou, R., Cucchiara, R. & Tomasi, C.
     https://arxiv.org/abs/2408.00714. 3, 13                               Performance measures and a data set for multi-target, multi-
[35] Liu, S. et al. Grounding dino: Marrying dino with grounded            camera tracking. In Hua, G. & Jégou, H. (eds.) Computer
     pre-training for open-set object detection. arXiv preprint            Vision – ECCV 2016 Workshops, 17–35 (Springer Interna-
     arXiv:2303.05499 (2023). 3, 13                                        tional Publishing, Cham, 2016). 9
[36] Li, S. et al. Matching anything by segmenting anything.          [51] Bernardin, K. & Stiefelhagen, R. Evaluating multiple ob-
     CVPR (2024). 3, 13                                                    ject tracking performance: The clear mot metrics. EURASIP
[37] Aharon, N., Orfaig, R. & Bobrovsky, B.-Z. Bot-sort: Ro-               Journal on Image and Video Processing 2008 (2008). 9
     bust associations multi-pedestrian tracking. arXiv preprint      [52] Zhou, X., Yin, T., Koltun, V. & Krähenbühl, P. Global track-
     arXiv:2206.14651 (2022). 3                                            ing transformers. In CVPR (2022). 12

[53] Zhou, X., Koltun, V. & Krähenbühl, P. Tracking objects as
     points. Proceedings of the European Conference on Com-
     puter Vision (ECCV) (2020). 12
[54] Qin, Z., Zhou, S., Wang, L., Duan, J. & Tang, W. Motion-
     track: Learning robust short-term and long-term motions for
     multi-object tracking. 17939–17948 (2023). 12
[55] Huang, H.-W. et al. Iterative scale-up expansioniou and deep
     features association for multi-object tracking in sports. In
     Proceedings of the IEEE/CVF Winter Conference on Appli-
     cations of Computer Vision, 163–172 (2024). 12
[56] Lv, W. et al. Diffmot: A real-time diffusion-based multiple
     object tracker with non-linear prediction. In Proceedings of
     the IEEE/CVF Conference on Computer Vision and Pattern
     Recognition, 19321–19330 (2024). 12
[57] Carion, N. et al. Sam 3: Segment anything with con-
     cepts (2025). URL https://arxiv.org/abs/2511.
     16719. 2511.16719. 13

