<!-- source: library/preprints/arXiv/2026/2026 - ARC-SORT Adaptive, Robust, Compensated Multi-Object Tracking with Interacting Multiple Models - Adari.pdf -->
<!-- item: https://arxiv.org/abs/2610.22306 -->
<!-- authors: Girish Kumar Adari -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# ARC-SORT: Adaptive, Robust, Compensated Multi-Object Tracking with Interacting Multiple Models

                                                  ARC-SORT: Adaptive, Robust, Compensated Multi-Object Tracking
                                                               with Interacting Multiple Models

                                                                                            Girish Kumar Adari
                                                                                                Athlitix Inc.
                                                                                           girish@athlitix.com
arXiv:2610.22306v1 [cs.CV] 15 Oct 2026




                                                                 Abstract                                    1. Introduction
                                                                                                             Tracking-by-detection splits multi-object tracking (MOT)
                                                                                                             into two steps: a detector finds object boxes in every frame,
                                                                                                             and an association step links those boxes across frames into
                                         Multi-object tracking in sports broadcasts is hard for              tracks that keep their identities. The SORT family [7] per-
                                         two reasons: athletes move fast and change direction                forms the second step with a Kalman filter, which predicts
                                         abruptly, and the camera pans and zooms at the same time.           where each track will be, and a matching cost, usually the
                                         We present ARC-SORT (Adaptive, Robust, Compensated                  intersection over union (IoU) between predicted and de-
                                         SORT), a tracking-by-detection tracker that trains nothing          tected boxes, solved as a linear assignment. This paper is
                                         and runs in real time. Its design rule: the tracker measures        about the association step only: ARC-SORT takes the out-
                                         its own uncertainty, and that measurement decides how it            put of a fixed detector and trains nothing.
                                         acts. An Interacting Multiple Model (IMM) Kalman filter                 Sports broadcasts concentrate the two failure modes of
                                         gives every track a predictive covariance, and we turn it           the SORT paradigm into one domain: athletes sprint, cut,
                                         into a per-track search region: the less reliable the mo-           and collide, violating the Kalman filter’s constant-velocity
                                         tion prediction, the larger the region in which a detection         assumption, while the broadcast camera pans and zooms on
                                         may match (uncertainty-adaptive Expansion IoU, EIoU).               top. The dominant response is to make association more
                                         On identical inputs, this continuous coupling is what mat-          tolerant, enlarging boxes by a fixed margin [43], sched-
                                         ters: the same covariance used as a hard Mahalanobis                ule [20], or velocity heuristic [40], or else to learn motion
                                         gate hurts at every threshold we swept, and richer covari-          per domain [3, 22, 27]. Meanwhile, two quantities that re-
                                         ance summaries add nothing measurable. When two tracks              port how much the tracker should trust itself are computed
                                         cross, the assignment cost itself reports whether the deci-         every frame and discarded: the filter’s predictive covari-
                                         sion was close. ARC-SORT keeps such pairs under review              ance says how far the motion prediction can be trusted, yet
                                         and applies at most one corrective identity swap once post-         overlap-cost pipelines either ignore it at association time or
                                         crossing appearance evidence shows the first decision was           consume it as a hard Mahalanobis veto [42] (ground-plane
                                         wrong; this adds +1.0 HOTA (higher order tracking accu-             costs [45] abandon overlap entirely); and the assignment’s
                                         racy) on both the SportsMOT and DanceTrack test sets at             own cost margin says how nearly it preferred the swapped
                                         under a millisecond per frame. For players who leave the            pairing, yet nothing in the tracker’s state distinguishes a
                                         frame for seconds, motion extrapolation carries no informa-         confident match from a coin flip.
                                         tion, so our offline re-identification drops the usual motion           This paper is built on a single principle: a tracker
                                         gate and links tracklets by appearance alone. ARC-SORT              should let its own uncertainty govern its own decisions.
                                         reaches 81.82 HOTA on the SportsMOT test set with the               We instantiate it twice, as search breadth and commitment
                                         fewest identity switches of the 69 leaderboard entries as of        firmness, and follow it to its limit. At short horizons the mo-
                                         August 2026 and tied-third multi-object tracking accuracy           tion covariance acts as tolerance, not veto: our uncertainty-
                                         (MOTA, 97.09), and 62.1 HOTA on DanceTrack test with                adaptive Expansion IoU dilates each track’s matching re-
                                         the same association settings. On Deep-EIoU’s public de-            gion by a continuous function of its predictive standard de-
                                         tections and embeddings it reaches 80.31 HOTA, +3.1 over            viation, supplied by an Interacting Multiple Model (IMM)
                                         Deep-EIoU. It runs at about 50 frames per second on a lap-          filter [6, 8]. At crossings, the assignment margin governs
                                         top RTX 3060 GPU. Code will be released.                            identity commitment: a pair whose swap would cost the
                                                                                                             assignment almost nothing was decided at the moment of


                                                                                                         1
worst evidence, so ARC-SORT marks it entangled, snap-                   2. Related Work
shots pre-crossing appearance, accumulates a permutation
likelihood, and repairs the decision with at most one cor-              Tracking-by-detection. SORT [7] established the
rective swap per episode [32]. Past a multi-second out-of-              predict–associate loop; successive work strengthened
view gap (football’s dominant failure; median camera exit               every stage: appearance and post-hoc refinement [12, 42],
111 frames) the covariance has diverged and a search re-                low-confidence recovery [47], observation-centric drift
gion wider than the frame is no gate at all, so the offline re-         correction [9], camera compensation [4], ground-plane
identification stage drops the motion gate and lets appear-             modeling [45], adaptive appearance fusion [28], weak
ance alone link tracklets.                                              cues [44], and track-centric assignment [34]. Across this
                                                                        family, the filter’s predictive covariance is either ignored
   Each part is established by measurement. A controlled
                                                                        at association time or, in practice, consumed solely as a
mechanism ladder on identical cached inputs shows hard
                                                                        hard Mahalanobis gate [42]; the association cost itself is
Mahalanobis gating on the same covariance degrades as-
                                                                        uncertainty-blind, and the assignment is commitment-blind:
sociation at every threshold we swept, while richer uses
                                                                        every match is final the frame it is made.
add nothing measurable: the scalar relative positional un-
certainty is, empirically, a sufficient statistic for association
tolerance. Deferred commitment is worth +1.0 HOTA on                    Expanded and buffered matching. Closest to ARC-
both test servers over the identical system without it, and             SORT are methods that enlarge boxes before computing
removing the merge’s motion veto is worth +4.9 HOTA on                  overlap: by a fixed proportional margin [43], a fixed iter-
SportsMOT val and transfers to DanceTrack under a differ-               ative schedule [20] (discarding the Kalman filter), with a
ent embedding model.                                                    harmonic cost mean [16], or switched by a binary velocity
   A tracker evaluated on a leaderboard is evaluated jointly            threshold atop a trained long short-term memory (LSTM)
with its detector, so we anchor our comparison in a detector-           gated filter [40]. In every case the factor is fixed or dis-
deconfounded protocol: on the exact public detections and               cretely switched; none derives it from the filter’s own pre-
embeddings of Deep-EIoU [20], ARC-SORT scores 80.31                     dictive covariance. Ours is a continuous function of that
HOTA (higher order tracking accuracy [26]) versus their                 covariance, wide exactly when the prediction is unreliable,
published 77.20, a +3.1 margin produced entirely by as-                 and requires no training.
sociation, the decisive share from removing the merge’s
motion gate (Sec. 4.2). With our own detector stack ARC-                Uncertainty as a signal. In detection, probabilistic-IoU
SORT reaches 81.82 on the SportsMOT test set (rank 6 of                 box models [24, 25, 41] score overlap between distributions
69 as of August 2026), with the fewest identity switches                rather than boxes; UTrack [35] propagates detector uncer-
of any entry (1,414) at tied-third MOTA (97.09) and, de-                tainty into association, complementary to the motion-model
spite the 30th-best detection accuracy (DetA), the 4th-best             uncertainty we exploit. IMM filtering [6, 8, 29] has long
identity F1 (IDF1): association, not detection, produces the            supplied calibrated predictive covariances in radar tracking,
result.                                                                 where the probabilistic and joint probabilistic data associa-
   Our contributions are:                                               tion filters (PDAF/JPDAF) [5, 13] spend them continuously
1. Uncertainty-adaptive Expansion IoU: to our knowl-                    inside a soft filter update. Visual MOT’s hard-assignment,
   edge the first IoU-family association tolerance set con-             overlap-cost pipelines use the covariance only as a Maha-
   tinuously by the filter’s own predictive covariance;                 lanobis veto [42]; covariance as a continuous overlap tol-
   training-free, one scalar per track per frame (Sec. 3.4).            erance under one-to-one assignment is, to our knowledge,
2. A sufficient-statistic characterization: a controlled                new.
   ladder showing the scalar max(σx /w, σy /h) captures
   everything the covariance offers for association, and that           Deferred data association. Multiple hypothesis track-
   veto-style uses of the same signal hurt (Secs. 3.7, 4.4).            ing (MHT) [32] answers ambiguity by not deciding;
3. Deferred identity commitment: the assignment’s per-                  PDAF/JPDAF (above) soften the assignment itself. Vi-
   mutation margin as an online ambiguity signal, con-                  sion revisited both, in pruned MHT with appearance [23],
   verted by a two-hypothesis corrective swap into +1.0                 m-best JPDA [33], and near-online revision [10], but the
   test HOTA on two benchmarks at sub-millisecond cost                  SORT lineage dropped deferral: it commits every identity
   (Secs. 3.6, 4.6).                                                    at the crossing instant, precisely when occlusion makes ev-
4. The long-horizon corollary: at multi-second out-of-                  idence worst, and revision survives only as offline refine-
   view gaps the motion prior is the binding constraint;                ment [12, 38]. Our mechanism (Sec. 3.6) is a bounded re-
   removing it from the offline merge is benchmark- and                 vival inside the causal stream: the assignment’s own per-
   embedding-general, with every comparison anchored                    mutation margin selects the rare entangled pairs, two hy-
   input-identical (Secs. 3.8, 4.5, 4.2).                               potheses each, at most one corrective swap per episode;

                                                                    2
to our knowledge no SORT-family tracker on these bench-            camera transforms after loss, Sec. 3.3); unmatched high-
marks revises a committed identity within the causal stream        confidence detections spawn tracks (≥ 0.7); tracks lost over
at SORT cost.                                                      30 frames are removed. After lifecycle management, an
                                                                   arbitration pass reads the frame’s assignment margins and
Learned motion and association. The alternative is to              manages entanglement episodes (Sec. 3.6); it can relabel
learn: motion networks [19, 21, 22, 27, 31], deep Kalman           two tracks but never touches a filter state.
replacements [2, 3], learned association [1, 36], graph-
                                                                   3.2. IMM motion model
based online/offline tracking [30], and end-to-end trans-
formers [14, 46], all trained per domain, inheriting their         Models. All models operate on measurements z =
training distribution; ARC-SORT adapts online through the          [cx , cy , w, h]⊤ . A constant-velocity (CV) model tracks all
filter, training-free and detector-independent.                    four box coordinates and their velocities (R8 ); a constant-
                                                                   acceleration (CA) model adds acceleration for the center
Offline tracklet association. Closest to our long-horizon          only (R10 ); a coordinated-turn (CT) model adds a turn rate
stage, GTA [38] refines Deep-EIoU offline, globally re-            ω (R9 ) with the standard non-linear center transition [6],
linking tracklets under appearance plus spatio-temporal            handled by an extended Kalman filter (EKF) with an ana-
constraints (81.0 on SportsMOT). Our merge differs in what         lytic Jacobian; |ω| < 10−6 reduces to CV.
it removes: it drops the motion constraint at long gaps, the
binding factor per our ablation (Sec. 4.5), and links on ap-       Cycle. The IMM cycle [8] runs mixing, per-model pre-
pearance alone.                                                    diction, log-space probability update, and combination
                                                                   (Πii = 0.98, initial [0.7, 0.15, 0.15]; a ∼50-frame adap-
Foundation-model tracking and benchmarks. At a                     tation constant). Mixing operates on the common 8-
different compute tier, selective mask propagation [18]            dimensional subspace; model-specific states pass through
dispatches a SAM 3 video segmenter only where an                   unmixed with cross-covariances reset, a reduced-state ap-
assignment-uncertainty signal fires (87.2 on SportsMOT,            proximation  of textbook IMM. The combined     covariance
                                                                                          ⊤                    ⊤
                                                                          P
with global association): our premise, uncertainty de-             P̂ =     j µj Gj Pj Gj + (Gj xj − x̂)(·)        includes the
cides where effort is spent, at a fraction of the cost.            between-model spread: disagreement among motion hy-
SportsMOT [11] combines fast, non-linear athlete motion            potheses is uncertainty, and it widens the expansion below.
with panning broadcast cameras; DanceTrack [39] isolates
non-linear motion under a largely static camera, so the pair       Noise. Process and measurement noise are diagonal and
is a controlled test of motion and camera components.              size-dependent, following BoT-SORT [4]: position stds
                                                                   w/20, h/20, velocity stds w/160, h/160, recomputed each
3. Method                                                          step (Q deliberately diagonal, not the discretized white-
                                                                   noise form).
ARC-SORT applies one rule three times (Fig. 1). Online,
frame by frame: each track’s matching region is dilated            3.3. Camera motion compensation (CMC) and re-
in proportion to its own predictive covariance (Sec. 3.4),               update
and near-ambiguous match pairs, identified by the assign-
ment’s own margin, are held in a deferred two-hypothesis           A four-degree-of-freedom (4-DOF) similarity transform is
state and corrected by a single identity swap when later ev-       estimated per frame pair by sparse optical flow (1,000 cor-
idence rules the first decision wrong (Sec. 3.6). Offline,         ners, pyramidal Lucas–Kanade, 2× downscale, RANSAC,
per sequence: tracklet fragments separated by multi-second         identity fallback).
                                                                                 p     With rotation-scale block R, translation
gaps, where motion information has run out, are linked by          t, and s = | det R|, every sub-model’s state is warped
appearance alone, with the customary motion veto removed           (position by R(·) + t, velocities by R, sizes by s), and co-
(Sec. 3.8).                                                        variances by P ← T P T ⊤ .

3.1. Online tracker overview                                       CMC-corrected re-update. OC-SORT’s observation-
At each frame, detections split by confidence at                   centric re-update (ORU) [9] repairs filter drift after a re-
τH =0.6/τL =0.1 [47]; each track’s IMM filter predicts             found track by replaying interpolated virtual observations
(Sec. 3.2); a camera-motion estimate warps all predicted           across the gap. But under a moving camera, pixel-space in-
states into the current frame (Sec. 3.3); the warped covari-       terpolation traces the camera’s path, not the object’s. We
ance sets each track’s expansion (Sec. 3.4); three associa-        store per-frame transforms At ; on re-match after gap g, the
tion stages match detections to tracks (Sec. 3.5). Matched         new measurement is mapped to the frozen frame, interpo-
tracks receive a filter update (replayed through stored            lated there, and each virtual observation mapped forward


                                                               3
                                                                 short horizon: covariance as tolerance

                     BYTE split   IMM predict         CMC warp              S = P̂xy +R                 Stage 1             BYTE 2              OCR               Update            Defer/swap
     Detections Dt                                                                     σ
                      DH , D L    CV ∥ CA ∥ CT        (similarity)         e = clip(α size )        EIoUe +OCM+app           IoU             IoU (+app)           ORUCMC            margin → ℓ


                                    Frame It                                                   OSNet embeddings (cached)

                                                 DL (low confidence)
                                                                                                          Interpolate     Prototype         Merge: cos ≥ 0.85, gap ≤ 300
                                                               offline, per sequence:   Tracklets                                                                                        Final tracks
                                                                                                          gaps ≤ 10     f¯ (mean, ℓ2 )         motion gate removed
                                                                                                                                long horizon: appearance only; extrapolation is information-free



Figure 1. ARC-SORT: one principle, twice instantiated, once taken to its limit. Online (top): the IMM predictive covariance, warped
by camera-motion compensation, sets a per-track expansion ei dilating the matching region exactly when the prediction is unreliable; near-
ambiguous match pairs (low permutation margin) enter a deferred two-hypothesis state, settled by at most one corrective identity swap per
episode (labels only, filter states untouched; orange). Offline (bottom): across multi-second gaps tracklets link by appearance prototypes
alone, motion veto removed (orange). OCM, OCR, ORU: observation-centric momentum, recovery, and re-update (Secs. 3.3, 3.5).


before a predict–warp–update replay:                                                                 solved as a linear assignment. The observation-centric
       Q                                                                                          momentum (OCM) term socm [9] is a signed alignment
                    ◦ (1− gs ) zlast + gs zfrozen
                                                  
 z̃s =     i≤s A i                         new     ,
                                               s = 1..g.                                             bonus (±0.1, ∆t=3 observation history); Ê is the co-
                                                      (1)                                            sine between the detection embedding and the track’s
The corrected replay activates only when some gap-frame                                              confidence-trust exponential-moving-average (EMA) em-
translation reaches 1 px; static-camera gaps use standard                                            bedding (αema =0.95+0.05(1−trust); 512-d sports-domain
ORU.                                                                                                 OSNet [20]), masked to zero wherever the spatial term
                                                                                                     is zero (appearance refines spatially plausible matches but
3.4. Uncertainty-adaptive Expansion IoU                                                              never creates one), at fixed weight 1.25. Matches require
This is the paper’s core mechanism. After prediction                                                 the spatial term to reach 0.25.
and CMC, each track exposes its innovation covariance
in measurement space, S = P̂[1:4,1:4] + R, where P̂ is                                               Stage 2 (BYTE second pass). Still-unmatched recently
the IMM combined covariance (including between-model                                                 tracked targets are matched to low-confidence detections by
spread) and R the size-dependent measurement noise. From                                             plain IoU (≥ 0.5) [47]: no expansion, momentum, or ap-
its positional diagonal we form the relative positional un-                                          pearance.
certainty and map it to an expansion factor:
                          σ σ                     
       ei = clip α · max
                               x
                                 ,
                                    y
                                        , emin , emax , (2)                                          Stage 3 (observation-centric recovery, OCR). Remain-
                              w h                                                                    ing high-confidence detections are compared against un-
             √            √                                                                          matched tracks’ last observed boxes [9]; pairs must still
with σx = S11 , σy = S22 , predicted box size (w, h),
and α=2, emin =0.2, emax =1.2 throughout: the matching                                               reach IoU ≥ 0.25, the appearance term (unweighted here)
region covers two predicted-center standard deviations in                                            only re-ranking spatially valid recoveries.
units of box size. Both boxes of a pair grow symmetri-
                                                                                                     3.6. Deferred identity commitment
cally before computing IoU, each side by ei times that box’s
own extent [20]; ei =0 reduces exactly to IoU. Unlike Deep-                                          Crossings force an identity decision at the moment of worst
EIoU’s global schedule, ei is per track, per frame: a track                                          evidence, and the assignment matrix already knows it. For
mid-maneuver casts a wide net; a confidently tracked one                                             matches a = (di , tj ) and b = (dk , tl ) accepted by the Stage-
keeps a tight gate. The mechanism is training-free and costs                                         1 assignment of Eq. (3), we read off the permutation margin
one covariance read per track.                                                                       from that stage’s score matrix,
    Fig. 3 in the appendix traces ei live on a val sequence:                                                                                                 
it hugs emin under confident tracking, widens at maneuver                                               ∆ab = scoreij + scorekl − scoreil + scorekj , (4)
onsets and across missed detections, and snaps back on re-
capture.                                                                                             the total score the assignment would lose if the two iden-
                                                                                                     tities were exchanged, nonnegative by optimality and com-
3.5. Association pipeline                                                                            puted for pairs whose cross-assignments both have spatial
Stage 1. High-confidence detections are assigned to pre-                                             support. A pair with ∆ab < τm = 0.2 is entangled: the
dicted tracks by maximizing                                                                          assignment’s score separates the chosen labeling from its
                                                                                                     swap by less than τm . Measured with the mechanism dis-
  scorenm = EIoUem (dn , pm ) + socm
                                 nm + 1.25 · Ênm , (3)                                              abled (logging only; outputs byte-identical), entanglement


                                                                                               4
is rare and brief (Sec. 4.6), which is precisely what makes             Our offline stage runs on the online output after linear
deferral affordable: positions remain unambiguous, only             interpolation of gaps ≤10 frames. Each tracklet carries an
the labels are in doubt, and clean evidence surrounds a typ-        appearance prototype (re-normalized mean of its per-frame
ically one-frame ambiguity.                                         embeddings); ordered pairs with temporal gap ≤ 300 link
    On first entanglement, ARC-SORT opens an episode:               greedily in descending prototype cosine order (threshold
writing a, b for the pair’s tracks, it snapshots their EMA          0.85), under a union-find with each tail and head usable
appearance prototypes ϕa , ϕb before any post-crossing up-          once.
date can contaminate them. On each later frame where both               The customary ingredient we remove is the motion gate,
match detections with (unit-norm) embeddings fa , fb , the          which extrapolates a tracklet’s terminal velocity (a five-
evidence over the set E of such frames is                           frame tail estimate) across the gap and vetoes candidates
        X                                                           landing more than τv =2 box diagonals from the next track-
  ℓ =        fa , ϕa + fb , ϕb − fa , ϕb − fb , ϕa ; (5)
                                                                    let’s start. Over a hundred-frame gap under a panning cam-
       t∈E
                                                                    era that extrapolation carries no information, so the veto
under a von Mises–Fisher observation model with shared              must go and appearance must carry the decision alone; em-
concentration, each term is (up to the concentration con-           pirically the gate, not the threshold or gap cap, was the bind-
stant, absorbed into the threshold) the per-frame log-              ing constraint (Sec. 4.5).
likelihood ratio against the swapped hypothesis. Persis-
tently negative evidence says each track now follows the            4. Experiments
other identity. The episode closes W =30 frames after its
last entanglement (re-entanglement extends the window and           4.1. Setup
ℓ is never reset), or when a member dies, which forfeits the        Datasets. SportsMOT [11]: 45 val sequences (15 each
swap. At closure, if ℓ ≤ −τℓ = −0.5 with |E| ≥ 4, the               basketball, football, volleyball) for all tuning and ablations;
two live tracks exchange IDs: at most one corrective swap           150 test sequences evaluated exclusively through the offi-
per episode, so a wrong crossing decision costs at most the         cial evaluation server. DanceTrack [39] val (25 sequences)
episode plus W frames of mislabeling, not the remainder             serves as a transfer benchmark: non-linear motion under
of both tracks. Everything is arithmetic on embeddings the          a largely static camera. We report HOTA [26] with its de-
tracker already computes (≈0.6 ms/frame). The swap also             tection (DetA) and association (AssA) components, identity
purifies the offline prototypes, so deferral and the merge of       F1 (IDF1), multi-object tracking accuracy (MOTA), and the
Sec. 3.8 compound (Sec. 4.6).                                       number of identity switches (IDs).
3.7. The alternatives: same signal, other couplings
To show that Eq. (2) is the right use of S, we implement            Implementation. Nothing in the system is trained. The
the alternatives inside the same pipeline, each consuming           detector is YOLOX-X [15] with the public SportsMOT
the same per-track (ẑ, S), and measure them on identical           weights from the MixSort model zoo [11]. Two releases
inputs (Sec. 4.4): a veto that rejects a pair whose Ma-             exist, and we keep them separate: every validation-set ex-
halanobis distance under S exceeds τM (the DeepSORT                 periment and ablation in this paper uses the checkpoint
use [42]; swept τM ∈{9.49, . . . , 100}, alone and stacked          trained on the train split only, so no validation frame
on the adaptive expansion); a fixed factor e ≡ 0.7 for ev-          was seen by the detector; the test-set submissions use the
ery track (Deep-EIoU’s initial value [20]); a MeMoSORT-             train+val checkpoint, the release intended for test sub-
style binary switch between two fixed factors on normalized         missions. Validation-set DetA is therefore not inflated
speed [40]; an anisotropic variant with separate ex , ey from       by detector exposure; appearance embeddings come from
σx /w and σy /h; and a σ-DIoU that replaces the dilated             the sports-domain OSNet released with Deep-EIoU [20]
overlap by a 5-point unscented estimate of E[DIoU] under            (DanceTrack rows use FastReID SBS-S50 [17]). Associ-
N (ẑxy , Sxy ), optionally blended with Eq. (2) by β. Each         ation hyperparameters are given in Secs. 3.4–3.8; the input-
mode is tuned at its own matching threshold, a protocol             identical runs change only detector-calibration thresholds
frozen before the runs; full definitions are in Appendix B.         (τH 0.6→0.5, spawn 0.7→0.6, match 0.25→0.2). All ex-
                                                                    periments run on a single RTX 3060 laptop GPU (6 GB).
3.8. Long horizon: appearance-only tracklet merge                   Detections, embeddings, and camera transforms are cached
Sports broadcasts remove players from view for seconds:             once, so every ablation shares byte-identical inputs; an
on SportsMOT-val football, 64% of identity switches follow          md5-verified regression anchor guarantees the baseline con-
gaps over 20 frames, 97% of those full camera exits (median         figuration reproduces exactly across the campaign.
111 frames), with players well-detected at both gap edges:
an out-of-view identity failure, unreachable by in-view as-         Runtime. With every mechanism active, association
sociation geometry.                                                 alone runs at 204.8 frames per second (FPS); with live OS-


                                                                5
                                               (a) Relaxing the veto is monotone (g = 300, τ = 0.70)                                                         (b) Gate-on flatline vs. gate-off plateau
                                                                                                                        84.03                                                  selected
                              84                                                                                                   84
                 HOTA (val)                                                                   82.50                                                                                τ = 0.90
                                                                                                                                          historical sweep varied g and τ,
                              82                                  81.48                                                            82              never the gate
                                                                                                                                                                                                   gate on (τ = 0.60, 0.70)
                              80    79.19                                                                                          80                                                              gate off, τ = 0.80
                                      online tracker 77.97                                                                                 online tracker 77.97                                    gate off, τ = 0.85
                              78                                                                                                   78

                                       2                           6                           15                        off              100             200                300                450                     600
                                   (default)                                                                                                                         merge gap cap g (frames)
                                                      motion-gate tolerance τv (box diagonals)


Figure 2. The motion gate is the binding constraint (SportsMOT val, pooled HOTA). (a) At g=300, relaxing the gate tolerance is
monotone: default 79.19 → removed 84.03. (b) Gate on, sweeping gap cap and threshold is a flatline at ≈79.2; gate off, a plateau (83.9–
84.2), a robust optimum rather than a spike. Star: selected configuration (best worst-sport HOTA).


Table 1. Comparison on the SportsMOT test set. Competitor                                                                           Table 2. Reported throughput in frames per second (FPS). Com-
rows are from each paper’s own results table (“–”: not reported);                                                                   petitor numbers are each paper’s own claim on its own hardware
ARC-SORT rows from the evaluation server. “Tr.”: trains an asso-                                                                    and benchmark, so the column is indicative, not a controlled com-
ciation, motion, or appearance component. “Off.”: offline tracklet-                                                                 parison; “assoc.” excludes detection and embedding extraction,
level (re-)association.                                                                                                             “full” includes them. ARC-SORT is measured on a 6 GB laptop
                                                                                                                                    GPU.
 Method                                              Tr.   Off.    HOTA↑      DetA↑   AssA↑    MOTA↑    IDF1↑   IDs↓
 DiffMOT [27]                                        ✓       –         76.2   89.3    65.1       97.1   76.1     –
 McByte [37]                                         –       –         76.9    –       –         97.2   77.5      –                     Method                      FPS                        Scope    Hardware / benchmark (as reported)
 Deep-EIoU [20]                                      –       –         77.2   88.2    67.7       96.3   79.8    2659                    McByte [37]                 3–5                        full     A100
 SportMamba [22]                                     ✓       –         77.3   89.5    66.8       96.9   77.7     –
 DeepMoveSORT [2]                                    ✓       –         78.7   88.1    70.3       96.5   81.7     –
                                                                                                                                        TDLP [1]                    2.0 (11.4 assoc.)          full     consumer GPU, SportsMOT
 Deep HM-SORT [16]                                   –       –         80.1   88.3    72.7       96.6   85.2    1703                    NOOUGAT (online) [30]       12                         assoc.   V100, DanceTrack val
 CAMELTrack [36]                                     ✓       –         80.4   88.8    72.8       96.3   84.8     –                      CAMELTrack [36]             13                         full     MOT17
 NOOUGAT [30]¶                                       ✓       –         81.0    –      74.3       96.0   85.3      –                     Deep HM-SORT [16]           ≈13                        full     L40 (16 GB VM)
 GTA (Deep-EIoU) [38]∗                               –       ✓         81.0   88.2    74.5       96.3   86.5    2737                    Deep-EIoU [20]              ≈14.6                      full     RTX 4080
 TDLP [1]                                            ✓       –         81.9   88.0    76.3       95.8   87.5     –
                                                                                                                                        DiffMOT [27]                22.7                       full     RTX 3090, DanceTrack
 MeMoSORT [40]                                       ✓       –         82.1   89.3    75.6       97.0   86.4     –
                                                                                                                                        MeMoSORT [40]               28.8                       full     unstated, DanceTrack val
 SAM 3-Deep-EIoU [18]§                               –       ✓         87.2     –     84.2       98.1   93.6      –                     SportMamba [22]             ≈30                        full     RTX 4090
 ARC-SORT (online + gated merge, input-id.)†         –       ✓      75.67     87.10   65.78     96.61   78.79   1833
 ARC-SORT (+ gate removed, input-id.)†               –       ✓      80.31     87.04   74.14       –     86.92   1320                    ARC-SORT                    50.7 (64.8 excl. decode)   full     RTX 3060 Laptop, SportsMOT val
 ARC-SORT (full, ours)                               –       ✓      81.82     87.84   76.24     97.09   88.47   1414‡                   ARC-SORT                    204.8                      assoc.   same

† Input-identical: Deep-EIoU’s public detections and embeddings, without

    deferred commitment; row 1 keeps the merge’s default motion gate
  (nearly inert), row 2 removes it (Sec. 3.8); its MOTA was not recorded.                                                           server, and +3.1 over Deep-EIoU on identical inputs before
‡ Fewest identity switches on the 69-entry leaderboard at tied-third MOTA

                (97.09); rank 6 in HOTA as of August 2026.
                                                                                                                                    deferred commitment is enabled. The headline row (81.82)
   ∗ Offline global tracklet association on Deep-EIoU. ¶ Online mode;                                                               is the full tracker on our own stack, rank 6 of 69 entries as of
  offline variant 85.6 HOTA / 83.0 AssA / 92.3 IDF1. § Foundation tier:                                                             August 2026. The closest comparison is GTA [38] (81.0),
           SAM 3 mask propagation with global track association.                                                                    the other training-free entry with offline re-association, built
                                                                                                                                    on Deep-EIoU’s stack and keeping the spatio-temporal con-
                                                                                                                                    straints our merge removes: on matched inputs we trail it
Net extraction the tracker sustains ∼65 FPS, and ∼50 FPS
                                                                                                                                    by 0.7; on our own stack we pass it. Among the SORT
including JPEG decode, on the same 6 GB laptop GPU
                                                                                                                                    family of Table 1, the two entries above ARC-SORT both
(breakdown in Appendix F). Table 2 sets these numbers
                                                                                                                                    train their machinery, MeMoSORT (82.1, an LSTM-gated
against the throughput each competitor reports for itself;
                                                                                                                                    Kalman filter) [40] and TDLP (81.9, learned link predic-
hardware differs per row, so it bounds rather than ranks, but
                                                                                                                                    tion) [1], and the foundation-model tier (87.2) sits at a dif-
every trained SORT-family entry reports under 30 FPS end
                                                                                                                                    ferent compute class. ARC-SORT trains nothing. Read
to end and the mask-propagation entry under 5.
                                                                                                                                    column-wise, the table says where the result comes from:
4.2. Comparison on SportsMOT test                                                                                                   our DetA (87.84) is the lowest of every row that reports it,
                                                                                                                                    our AssA (76.24) is second only to trained TDLP (76.3),
Table 1 places ARC-SORT on the SportsMOT test set. Two                                                                              our IDF1 (88.47) is the highest below the foundation tier,
of our rows decompose the offline stage on the exact pub-                                                                           and our MOTA (97.09) trails only McByte (97.2) and Diff-
lic detections and embeddings of Deep-EIoU [20]; the third                                                                          MOT (97.1).
is the full tracker on our own stack. With the merge still
motion-gated (nearly inert), the tracker scores 75.67, below
their published 77.20: no in-view machinery reaches a fail-                                                                         Identity stability. ARC-SORT commits 1,414 identity
ure that is out of view. Removing the gate yields 80.31                                                                             switches, the fewest of any entry on the 69-entry leader-
(+4.64): the binding-constraint claim proven on the test                                                                            board as of August 2026 (foundation-model leader in-


                                                                                                                               6
Table 3. Comparison on the DanceTrack test set. Competitor                                     Table 4. Association-mechanism ladder on SportsMOT val (45
rows from each paper’s own table (“–”: not reported); “Tr.”/“Off.”                             sequences, shared cached detections and embeddings): the same
as in Table 1. † : public DanceTrack YOLOX-X detections (Byte-                                 per-track covariance offered to every mechanism. The veto col-
Track release), the same as ours; ∗ : own detector with extra data.                            lapses association, fixed and switched expansion under-use the sig-
ARC-SORT uses those detections and Deep OC-SORT’s SBS-S50                                      nal, continuous adaptivity recovers the full gap.
embeddings.
                                                                                                Mechanism                      HOTA↑     AssA↑    IDF1↑    IDSW↓
 Method                               Tr.   Off.   HOTA↑   DetA↑   AssA↑   MOTA↑   IDF1↑
 SORT [7]†                            –     –       47.9   72.0    31.2     91.8   50.8
                                                                                                Mahalanobis veto (best τM )¶    76.53     67.34    79.88     547
 DeepSORT [42]†                       –     –       45.6   71.0    29.7     87.8   47.9         Fixed EIoU (e=0.7)              77.04     68.20    80.52     512
 ByteTrack [47]†                      –     –       47.3   71.6    31.4     89.5   52.5         Velocity switch (best of 3)∗    77.24     68.54    80.73     506
 OC-SORT [9]†                         –     ✓       55.1   80.4    40.4     92.2   54.9
 Deep OC-SORT [28]†                   –     –       61.3   82.2    45.8     92.3   61.5         Pure σ-DIoU (β=0, best τ )§     77.46     68.84    80.70     530
 DiffMOT [27]†                        ✓     –       62.3   82.5    47.2     92.8   63.0         Covariance-adaptive (ours)      77.97     69.78    81.48     514
 DeepMoveSORT [2]†                    ✓     –       63.0   82.0    48.6     92.6   65.0
 NOOUGAT (online) [30]                ✓     –       65.9    –      54.9     88.9   70.6         Anisotropic per-axis (s=2)      77.97     69.78    81.49     513
 TrackTrack [34]∗                     –     ✓       66.5    –      52.9     93.6   67.8         σ-blend (β=0.3, τ =0.15)‡       78.03     69.89    81.48     516
 McByte [37]                          –     –       67.1    –       –       92.9   68.1
 MeMoSORT [40]∗                       ✓     –       67.9   85.0    54.3     93.4   68.0              ¶ Hard gate over fixed e=0.7 (covariance as veto only); best of
 CAMELTrack [36]†                     ✓     –       69.3   81.8    58.9     91.4   74.9
 MOTRv2 [48]†                         ✓     –       69.9   83.0    59.0     91.9   71.7        τM ∈ {9.49..100} shown (τM =100; monotone down to 71.26); stacked
 TDLP [1]†                            ✓     –       70.1   82.6    59.6     91.8   75.8
                                                                                                                           on adaptive: 70.82.
 ARC-SORT (no deferred commitment)†   –     ✓       61.1   80.6    46.5     92.5   65.1         ∗ MeMoSORT-style two-level expansion; best of three variants shown
 ARC-SORT (full, ours)†               –     ✓       62.1   80.3    48.2     92.4   66.5
                                                                                                         (MeMoSORT-default thresholds; others: 77.08, 76.86).
                                                                                                   § Best β=0 threshold: expectation over the predictive distribution

                                                                                                               penalizes uncertainty (concentration bias).
                                                                                                 ‡ Paired per-sequence vs. covariance-adaptive: mean ∆HOTA −0.18
cluded), at tied-third MOTA (97.09), which rules out the                                           [95% confidence interval (CI) −0.91, +0.57], sign-test p=0.61;
trivial route to few switches, tracking less; the count in-                                                          statistically indistinguishable.
cludes deferred commitment’s own swaps. With the 30th-
best DetA on the board, ARC-SORT ranks 6th in HOTA
and 4th in IDF1.                                                                               4.4. Mechanism ladder: how to spend S
                                                                                               Table 4 is the paper’s central experiment: the same per-track
                                                                                               (ẑ, S) offered to every mechanism of Sec. 3.7 on identical
                                                                                               inputs, per-mode threshold tuning. Ordering: veto ≪ fixed
Shared-detection study. On val, seven SORT-family
                                                                                               < switched < σ-pure < continuous ≈ aniso ≈ σ-blend.
trackers run on identical cached detections (raw outputs):
ARC-SORT 77.71 leads BoT-SORT (76.49) and five others                                              Veto fails: the Mahalanobis gate collapses associa-
(75.01–71.75), best in AssA, IDF1, and IDs (Table 11 in the                                    tion (71.26 at χ24 (0.95)=9.49, switches doubled), recovers
appendix).                                                                                     monotonically but never fully (−0.5 at τM =100 vs. gate-
                                                                                               free 77.04), and stacked on the adaptive expansion is the
                                                                                               worst rung (70.82): a gate can only remove matches, and
4.3. Comparison on DanceTrack test                                                             it removes the ones the widened tolerance exists to keep.
                                                                                               Switching recovers a fifth: the binary velocity switch peaks
Table 3 reports the same association configuration on                                          at 77.24, recovering about a fifth of the 0.93 fixed→adaptive
DanceTrack test with every metric and against published                                        gap, its best variant the most conservative (aggressive vari-
baselines. Among trackers that train nothing and run on                                        ants: 77.08, 76.86). Enrichment adds nothing: anisotropic
the public detections, ARC-SORT is the strongest: +0.8                                         expansion is byte-identical to the scalar on 41/45 sequences,
HOTA, +2.4 AssA, and +5.0 IDF1 over Deep OC-SORT,                                              the sigma-point blend is statistically indistinguishable, and
which uses the same detections and the same embedding                                          pure expected overlap (β=0) loses ≈0.5 even after retuning,
model, so the difference is association alone; it matches                                      since an expectation penalizes uncertainty where expansion
the trained motion models DiffMOT and DeepMoveSORT                                             rewards it.
within one HOTA point. The trained association and end-
                                                                                                   Together: the scalar max(σx /w, σy /h) is empirically a
to-end systems (MOTRv2, CAMELTrack, TDLP) sit +7 to
                                                                                               sufficient statistic for association tolerance, and the covari-
+8 HOTA above, and their advantage is entirely AssA (59–
                                                                                               ance must be spent as tolerance, not veto.
60 vs. 48.2); DetA is detector-bound and in line with the
public-detector tier. DanceTrack has a static camera and
no camera exits, so camera compensation is neutral and                                         Scope. The adaptive gain over fixed expansion (+1.03
the merge is worth +1.9 rather than +6; deferred commit-                                       mean per-sequence delta, 95% confidence interval (CI)
ment (+1.0 test) is the mechanism it exercises. We do not                                      [+0.08, +2.13]; pooled +0.93) concentrates in basketball
claim DanceTrack state of the art: the configuration trans-                                    (+2.71); the identity-switch improvement is broad-based
fers without retuning, and the remaining gap is association,                                   (22W/7L, p=0.008). Football is insensitive to every ex-
not detection.                                                                                 pansion mode, which motivated the long-horizon analysis


                                                                                           7
Table 5. Deferred identity commitment, identical thresholds on        (25.6 vs. 3.0 per sequence), median duration one frame. Ta-
both benchmarks. “Online”: tracker with interpolation; “chain”:       ble 5 then reports the intervention under identical thresholds
+ appearance-only merge; test rows from the evaluation servers.       everywhere.
                                                                         On DanceTrack val the online tracker gains +1.50
                  SportsMOT                DanceTrack
                                                                      HOTA (56.86 → 58.36), growing to +1.89 through the
  HOTA      online   chain    test    online   chain    test          chain (58.73 → 60.62): corrective swaps purify tracklet
  without   77.97    84.12    80.82   56.86    58.73    61.1          prototypes, so the merge links better. On SportsMOT val
  with      78.80    84.96    81.82   58.36    60.62    62.1          the online gain is +0.83 pooled (77.97 → 78.80; mean per-
  ∆         +0.83    +0.84    +1.00   +1.50    +1.89    +1.00         sequence delta +0.69, 95% CI [+0.15, +1.32], paired boot-
                                                                      strap) and passes through the chain undiminished (84.12 →
                                                                      84.96). Both test servers agree: +1.00 on SportsMOT
below. In the online build-up (68.98 → 77.97), camera                 (80.82 → 81.82, 95 swaps across 56 of 150 sequences) and
compensation (+3.23) and the IMM filter (+3.06) domi-                 +1.00 on DanceTrack (61.1 → 62.1), each against the byte-
nate.                                                                 identical system without the mechanism.
                                                                         Three finer-grained checks (numbers in Appendix A):
4.5. Long horizon: the merge and its gate                             the gain lives where crossings do (basketball +1.68; foot-
Fig. 2 quantifies the long-horizon claim on SportsMOT val.            ball, whose failures are camera exits, +0.18); a per-
The online tracker scores 77.97 HOTA (AssA 69.78, IDSW                swap ground-truth (GT) audit on SportsMOT val finds 11
514); the merge with its customary motion gate (g=100,                verified-correct swaps and none verified-incorrect; and on
τ =0.70) reaches 79.20 (AssA 72.11, IDSW 436); the same               Deep-EIoU’s embeddings the same val experiment mea-
merge with the gate removed (g=300, τ =0.85) reaches                  sures +1.06, so the margin fires whatever the embedding
84.12 (AssA 81.37, IDF1 91.72, IDSW 273). With the veto               stack (val gains transfer at 53–120% across our two test
active the merge plateaus at ≈79.2 regardless of gap cap              runs).
or threshold (Fig. 2b); relaxing it is monotone (Fig. 2a),               Identity switches rise under the mechanism (1,238 →
and with it removed the surface is a flat plateau, a ro-              1,414 on test) because each swap relabels both tracks (95
bust optimum rather than a spike. Fig. 4 in the appendix              swaps, +176 switches). The trade is deliberate: a bounded
shows one instance, an 11.7-second camera exit that only              mislabeling buys the remainder of both tracks, the associa-
the appearance-only merge survives (the gated variant splits          tion metrics price it correctly (AssA +1.86, IDF1 +1.30),
the identity 3 → 36), and Table 7 the full grid. We select            and the count remains the lowest on the leaderboard as of
by best worst-sport HOTA on that plateau, not the pooled              August 2026.
argmax. Football gains +7.6 over the online tracker; ap-
pearance at cosine ≥ 0.85 carries the decision even between           5. Conclusion
same-jersey teammates.
    The test set arbitrates: the online and merged input-             We presented ARC-SORT, a training-free tracker in which
identical rows of Table 1 differ only in this stage, +4.64            the tracker’s own uncertainty governs its decisions: the
on test against the +4.92 that removing the gate deliv-               IMM covariance sets a continuous per-track association tol-
ered on val (pooled, gate-on to gate-off), a generalization           erance, the assignment’s permutation margin defers near-
tax of ≈0.3. The identical merge configuration also trans-            ambiguous commitments until evidence settles them, and
fers to DanceTrack val under a different embedding model              where motion information has run out an appearance-only
(FastReID SBS-S50): +1.87 HOTA at the same threshold                  merge replaces the motion-gated one.
optimum, harvesting occlusion fragmentation rather than
camera exits; and where fixed expansion hurts DanceTrack              Limitations. Deferred commitment is pairwise and
(56.53 vs. 56.72), covariance-adaptive helps (56.86), since           single-swap, and its gain tracks the embedding stack (53–
it reduces to plain IoU where motion is confident (merge              120% of the validation delta). The long-horizon stage
transfer: Table 9 in the appendix).                                   is offline. Public model-zoo detection caps HOTA. On
                                                                      DanceTrack, 62.1 is well below trained specialists; on
4.6. Deferred commitment: measure first, then in-                     SportsMOT, trained and foundation-model systems [18]
      tervene                                                         keep a 0.1–5.4 HOTA edge.
The mechanism of Sec. 3.6 was built measurement-first:
with intervention disabled, the margin read of Eq. (4) is             Acknowledgments. Built on top of OC-SORT [9].
logging-only (outputs remain byte-identical) and counts the           Reference   implementations consulted:  Byte-
ambiguity each benchmark actually holds: 640 entangled                Track [47], BoT-SORT [4], Deep OC-SORT [28].
episodes on DanceTrack val against 135 on SportsMOT val


                                                                  8
References                                                                [15] Zheng Ge, Songtao Liu, Feng Wang, Zeming Li, and Jian
                                                                               Sun. YOLOX: Exceeding YOLO series in 2021. arXiv
 [1] Momir Adžemović.          Learning association via track-                preprint arXiv:2107.08430, 2021. 5
     detection matching for multi-object tracking. arXiv preprint         [16] Matias Gran-Henriksen, Hans Andreas Lindgaard, Gabriel
     arXiv:2512.22105, 2025. 3, 6, 7                                           Kiss, and Frank Lindseth. Deep HM-SORT: Enhanc-
 [2] Momir Adžemović, Predrag Tadić, Andrija Petrović, and                  ing multi-object tracking in sports with deep features,
     Mladen Nikolić. Engineering an efficient object tracker for              harmonic mean, and expansion IOU.             arXiv preprint
     non-linear motion. arXiv preprint arXiv:2407.00738, 2024.                 arXiv:2406.12081, 2024. 2, 6
     3, 6, 7                                                              [17] Lingxiao He, Xingyu Liao, Wu Liu, Xinchen Liu, Peng
 [3] Momir Adžemović, Predrag Tadić, Andrija Petrović, and                  Cheng, and Tao Mei. FastReID: A pytorch toolbox for gen-
     Mladen Nikolić. Beyond Kalman filters: Deep learning-                    eral instance re-identification. In Proceedings of the 31st
     based filters for improved object tracking. Machine Vision                ACM International Conference on Multimedia, pages 9664–
     and Applications, 36(1):20, 2025. 1, 3                                    9667, 2023. 5
 [4] Nir Aharon, Roy Orfaig, and Ben-Zion Bobrovsky. BoT-                 [18] Alexander Holmberg. Selective mask propagation for multi-
     SORT: Robust associations multi-pedestrian tracking. arXiv                object tracking. arXiv preprint arXiv:2606.13033, 2026. 3,
     preprint arXiv:2206.14651, 2022. 2, 3, 8, 13                              6, 8
 [5] Yaakov Bar-Shalom and Edison Tse. Tracking in a cluttered            [19] Bin Hu, Run Luo, Zelin Liu, Cheng Wang, and Wenyu Liu.
     environment with probabilistic data association. Automatica,              TrackSSM: A general motion predictor using a state space
     11(5):451–460, 1975. 2                                                    model. Science China Information Sciences, 69(5):152105,
 [6] Yaakov Bar-Shalom, X. Rong Li, and Thiagalingam                           2026. 3
     Kirubarajan. Estimation with Applications to Tracking and            [20] Hsiang-Wei Huang, Cheng-Yen Yang, Jiacheng Sun, Pyong-
     Navigation: Theory Algorithms and Software. John Wiley &                  Kun Kim, Kwang-Ju Kim, Kyoungoh Lee, Chung-I Huang,
     Sons, 2001. 1, 2, 3                                                       and Jenq-Neng Hwang. Iterative scale-up ExpansionIoU and
 [7] Alex Bewley, Zongyuan Ge, Lionel Ott, Fabio Ramos, and                    deep features association for multi-object tracking in sports.
     Ben Upcroft. Simple online and realtime tracking. In 2016                 In Proceedings of the IEEE/CVF Winter Conference on Ap-
     IEEE International Conference on Image Processing (ICIP),                 plications of Computer Vision (WACV) Workshops, pages
     pages 3464–3468, 2016. 1, 2, 7, 13                                        163–172, 2024. 1, 2, 4, 5, 6, 11
 [8] Henk A. P. Blom and Yaakov Bar-Shalom. The interact-                 [21] Hsiang-Wei Huang, Cheng-Yen Yang, Wenhao Chai,
     ing multiple model algorithm for systems with Markovian                   Zhongyu Jiang, and Jenq-Neng Hwang. MambaMOT: State-
     switching coefficients. IEEE Transactions on Automatic                    space model as motion predictor for multi-object tracking. In
     Control, 33(8):780–783, 1988. 1, 2, 3                                     Proceedings of the IEEE International Conference on Acous-
 [9] Jinkun Cao, Jiangmiao Pang, Xinshuo Weng, Rawal Khirod-                   tics, Speech and Signal Processing (ICASSP), pages 1–5,
     kar, and Kris Kitani. Observation-centric SORT: Rethinking                2025. 3
     SORT for robust multi-object tracking. In Proceedings of             [22] Dheeraj Khanna, Jerrin Bright, Yuhao Chen, and John S.
     the IEEE/CVF Conference on Computer Vision and Pattern                    Zelek. SportMamba: Adaptive non-linear multi-object track-
     Recognition (CVPR), pages 9686–9696, 2023. 2, 3, 4, 7, 8,                 ing with state space models for team sports. In Proceed-
     12, 13                                                                    ings of the IEEE/CVF Conference on Computer Vision and
[10] Wongun Choi. Near-online multi-target tracking with ag-                   Pattern Recognition (CVPR) Workshops, pages 6133–6143,
     gregated local flow descriptor. In Proceedings of the IEEE                2025. 1, 3, 6
     International Conference on Computer Vision (ICCV), pages            [23] Chanho Kim, Fuxin Li, Arridhana Ciptadi, and James M.
     3029–3037, 2015. 2                                                        Rehg. Multiple hypothesis tracking revisited. In Proceedings
[11] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,                        of the IEEE International Conference on Computer Vision
     Gangshan Wu, and Limin Wang. SportsMOT: A large multi-                    (ICCV), pages 4696–4704, 2015. 2
     object tracking dataset in multiple sports scenes. In Proceed-       [24] Lucas N. Kirsten and Cláudio R. Jung. Cell tracking-by-
     ings of the IEEE/CVF International Conference on Com-                     detection using elliptical bounding boxes. Journal of Visual
     puter Vision (ICCV), pages 9887–9897, 2023. 3, 5, 12                      Communication and Image Representation, 108:104425,
[12] Yunhao Du, Zhicheng Zhao, Yang Song, Yanyun Zhao, Fei                     2025. 2
     Su, Tao Gong, and Hongying Meng. StrongSORT: Make                    [25] Jeffri M. Llerena, Luis Felipe Zeni, Lucas N. Kristen, and
     DeepSORT great again. IEEE Transactions on Multimedia,                    Claudio Jung. Gaussian bounding boxes and probabilistic
     25:8725–8737, 2023. 2, 13                                                 intersection-over-union for object detection. arXiv preprint
[13] Thomas Fortmann, Yaakov Bar-Shalom, and Molly Scheffe.                    arXiv:2106.06072, 2021. 2
     Sonar tracking of multiple targets using joint probabilistic         [26] Jonathon Luiten, Aljoša Ošep, Patrick Dendorfer, Philip
     data association. IEEE Journal of Oceanic Engineering, 8                  H. S. Torr, Andreas Geiger, Laura Leal-Taixé, and Bastian
     (3):173–184, 1983. 2                                                      Leibe. HOTA: A higher order metric for evaluating multi-
[14] Ruopeng Gao, Ji Qi, and Limin Wang. Multiple object                       object tracking. International Journal of Computer Vision,
     tracking as ID prediction. In Proceedings of the IEEE/CVF                 129(2):548–578, 2021. 2, 5
     Conference on Computer Vision and Pattern Recognition                [27] Weiyi Lv, Yuhang Huang, Ning Zhang, Ruei-Sung Lin, Mei
     (CVPR), pages 27883–27893, 2025. 3                                        Han, and Dan Zeng. DiffMOT: A real-time diffusion-based


                                                                      9
     multiple object tracker with non-linear prediction. In Pro-               ing in uniform appearance and diverse motion. In Proceed-
     ceedings of the IEEE/CVF Conference on Computer Vision                    ings of the IEEE/CVF Conference on Computer Vision and
     and Pattern Recognition (CVPR), pages 19321–19330, 2024.                  Pattern Recognition (CVPR), pages 20993–21002, 2022. 3,
     1, 3, 6, 7                                                                5
[28] Gerard Maggiolino, Adnan Ahmad, Jinkun Cao, and Kris                 [40] Yingjie Wang, Zhixing Wang, Le Zheng, Tianxiao Liu, Rou-
     Kitani. Deep OC-SORT: Multi-pedestrian tracking by adap-                  jing Li, and Xueyao Hu. MeMoSORT: Memory-assisted
     tive re-identification. In 2023 IEEE International Confer-                filtering and motion-adaptive association metric for multi-
     ence on Image Processing (ICIP), pages 3025–3029, 2023.                   person tracking. arXiv preprint arXiv:2508.09796, 2025. 1,
     2, 7, 8, 13                                                               2, 5, 6, 7, 11
[29] E. Mazor, A. Averbuch, Y. Bar-Shalom, and J. Dayan. Inter-           [41] Zining Wang, Di Feng, Yiyang Zhou, Lars Rosenbaum,
     acting multiple model methods in target tracking: A survey.               Fabian Timm, Klaus Dietmayer, Masayoshi Tomizuka, and
     IEEE Transactions on Aerospace and Electronic Systems, 34                 Wei Zhan. Inferring spatial uncertainty in object detection.
     (1):103–123, 1998. 2                                                      In Proceedings of the IEEE/RSJ International Conference
[30] Benjamin Missaoui, Orcun Cetintas, Guillem Brasó, Tim                     on Intelligent Robots and Systems (IROS), pages 5792–5799,
     Meinhardt, and Laura Leal-Taixé. NOOUGAT: Towards uni-                    2020. 2
     fied online and offline multi-object tracking. arXiv preprint        [42] Nicolai Wojke, Alex Bewley, and Dietrich Paulus. Simple
     arXiv:2509.02111, 2025. 3, 6, 7                                           online and realtime tracking with a deep association metric.
[31] Zheng Qin, Sanping Zhou, Le Wang, Jinghai Duan, Gang                      In 2017 IEEE International Conference on Image Processing
     Hua, and Wei Tang. MotionTrack: Learning robust short-                    (ICIP), pages 3645–3649, 2017. 1, 2, 5, 7, 11
     term and long-term motions for multi-object tracking. In             [43] Fan Yang, Shigeyuki Odashima, Shoichi Masui, and Shan
     Proceedings of the IEEE/CVF Conference on Computer Vi-                    Jiang. Hard to track objects with irregular motions and sim-
     sion and Pattern Recognition (CVPR), pages 17939–17948,                   ilar appearances? make it easier by buffering the matching
     2023. 3                                                                   space. In Proceedings of the IEEE/CVF Winter Conference
[32] Donald B. Reid. An algorithm for tracking multiple targets.               on Applications of Computer Vision (WACV), pages 4788–
     IEEE Transactions on Automatic Control, 24(6):843–854,                    4797, 2023. 1, 2
     1979. 2                                                              [44] Mingzhan Yang, Guangxin Han, Bin Yan, Wenhua Zhang,
[33] Seyed Hamid Rezatofighi, Anton Milan, Zhen Zhang, Qin-                    Jinqing Qi, Huchuan Lu, and Dong Wang. Hybrid-SORT:
     feng Shi, Anthony Dick, and Ian Reid. Joint probabilistic                 Weak cues matter for online multi-object tracking. In Pro-
     data association revisited. In Proceedings of the IEEE In-                ceedings of the AAAI Conference on Artificial Intelligence,
     ternational Conference on Computer Vision (ICCV), pages                   pages 6504–6512, 2024. 2
     3047–3055, 2015. 2                                                   [45] Kefu Yi, Kai Luo, Xiaolei Luo, Jiangui Huang, Hao Wu,
[34] Kyujin Shim, Kangwook Ko, Yujin Yang, and Changick                        Rongdong Hu, and Wei Hao. UCMCTrack: Multi-object
     Kim. Focusing on tracks for online multi-object tracking. In              tracking with uniform camera motion compensation. In Pro-
     Proceedings of the IEEE/CVF Conference on Computer Vi-                    ceedings of the AAAI Conference on Artificial Intelligence,
     sion and Pattern Recognition (CVPR), pages 11687–11696,                   pages 6702–6710, 2024. 1, 2
     2025. 2, 7                                                           [46] Fangao Zeng, Bin Dong, Yuang Zhang, Tiancai Wang, Xi-
[35] Edgardo Solano-Carrillo, Felix Sattler, Antje Alex, Alexan-               angyu Zhang, and Yichen Wei. MOTR: End-to-end multiple-
     der Klein, Bruno Pereira Costa, Angel Bueno Rodriguez, and                object tracking with transformer. In Computer Vision –
     Jannis Stoppe. UTrack: Multi-object tracking with uncertain               ECCV 2022, pages 659–675. Springer, 2022. 3
     detections. In Computer Vision – ECCV 2024 Workshops,
                                                                          [47] Yifu Zhang, Peize Sun, Yi Jiang, Dongdong Yu, Fucheng
     pages 219–236. Springer, 2025. 2
                                                                               Weng, Zehuan Yuan, Ping Luo, Wenyu Liu, and Xinggang
[36] Vladimir Somers, Baptiste Standaert, Victor Joos, Alexan-
                                                                               Wang. ByteTrack: Multi-object tracking by associating ev-
     dre Alahi, and Christophe De Vleeschouwer. CAMELTrack:
                                                                               ery detection box. In European Conference on Computer
     Context-aware multi-cue ExpLoitation for online multi-
                                                                               Vision (ECCV), pages 1–21, 2022. 2, 3, 4, 7, 8, 12, 13
     object tracking. arXiv preprint arXiv:2505.01257, 2025. 3,
                                                                          [48] Yuang Zhang, Tiancai Wang, and Xiangyu Zhang. MOTRv2:
     6, 7
                                                                               Bootstrapping end-to-end multi-object tracking by pre-
[37] Tomasz Stanczyk, Seongro Yoon, and Francois Bremond.
                                                                               trained object detectors. In Proceedings of the IEEE/CVF
     No train yet gain: Towards generic multi-object tracking in
                                                                               Conference on Computer Vision and Pattern Recognition
     sports and beyond. In Proceedings of the IEEE/CVF Confer-
                                                                               (CVPR), pages 22056–22065, 2023. 7
     ence on Computer Vision and Pattern Recognition (CVPR)
     Workshops, 2025. 6, 7
[38] Jiacheng Sun, Hsiang-Wei Huang, Cheng-Yen Yang,
     Zhongyu Jiang, and Jenq-Neng Hwang. GTA: Global track-
     let association for multi-object tracking in sports. In Asian
     Conference on Computer Vision (ACCV) Workshops, 2024.
     2, 3, 6
[39] Peize Sun, Jinkun Cao, Yi Jiang, Zehuan Yuan, Song Bai,
     Kris Kitani, and Ping Luo. DanceTrack: Multi-object track-


                                                                     10
A. Deferred commitment: fine-grained checks                                                 emax             undetected:




                                                                      expansion ei
    (full numbers)                                                                    1.0                 covariance grows,
                                                                                                             net widens                  re-found:
                                                                                                                                        snaps tight
Per-sport arbitration delta on SportsMOT val (interp): bas-                           0.6

ketball +1.68, volleyball +0.21, football +0.18; correc-                              0.2
                                                                                            emin
tive swaps 12/11/2 respectively: football’s failures are cam-
era exits, and deferral correctly leaves them alone. Per-                             1.0




                                                                     model prob. μj
                                                                                                   burst: CA takes over
swap GT audit (episode-anchored windows): SportsMOT
11 verified-correct / 0 verified-incorrect / 14 occlusion-                            0.5
undecidable of 25 swaps; DanceTrack 11 / 24 / 53 of
                                                                                                   CV        CA           CT
88, where crossing density defeats pre/post attribution and                           0.0
the sequence-level paired deltas (+1.50 online, +1.00 test)                                         560           580          600      620           640   660
carry the verdict. Embedding dependence: on Deep-                                                                               frame
EIoU’s embeddings the same val experiment measures
+1.06 pooled (144 entangled episodes, 18 swaps).                     Figure 3. The mechanism live (SportsMOT val basketball, one
                                                                     track; recorder byte-identical to the ablation anchor). Top: ei
B. The alternatives: full definitions                                (Eq. (2)) hugs emin under confident tracking, bumps at maneu-
                                                                     ver onsets, grows toward emax across a 12-frame miss (gray),
The claim that Eq. (2) is the right use of S is defended by          and snaps tight on re-capture. Bottom: IMM model probabili-
implementing the alternatives inside the same pipeline and           ties; constant-acceleration takes over during the frame-590 burst:
measuring them under identical inputs (Sec. 4.4). Each con-          disagreement widens S, and the net widens exactly then.
sumes exactly the same per-track (ẑ, S):
Veto (Mahalanobis gate). Reject pair (n, m) if its
Mahalanobis distance under Sm exceeds τM , the clas-                 Exemplar selection protocol. The episode was selected
sical DeepSORT-style use [42], swept over τM ∈                       programmatically, not by hand: over all football val se-
{9.49, 16, 30, 60, 100} with fixed e=0.7 (covariance con-            quences we enumerated merged tracks whose largest intra-
sumed only as veto), plus a variant stacked on the adaptive          track gap exceeds 60 frames, required the motion-gated out-
expansion.                                                           put to assign different identities to the two gap edges (box
Fixed expansion. ei ≡ 0.7 for every track, Deep-EIoU’s               IoU > 0.7 against the merged track on both sides), and veri-
initial factor [20].                                                 fied against ground truth that both edges belong to the same
Binary velocity switch. MeMoSORT-style [40]: normal-                 GT identity (IoU 0.88 / 0.93 here). The selected episode is
ized speed thresholded at a percentile selects between two           the longest GT-verified such gap (293 frames).
fixed factors; we evaluate their default calibration and two
more aggressive variants.                                            D. Full mechanism-ladder measurements
Anisotropic expansion. Per-axis factors from σx /w and
σy /h separately; does directional shape help?                       Table 6 lists every rung of the three mechanism campaigns
Sigma-point expected overlap (σ-DIoU). The full distri-              behind Table 4, including all Mahalanobis-gate thresholds
butional treatment: an unscented 5-point approximation of            (monotone recovery from 71.26 at χ24 (0.95) to 76.53 at
the expected DIoU under N (ẑxy , Sxy ) (this variant does           τM =100, never reaching the gate-free 77.04), all velocity-
see Σxy ), optionally blended with Eq. (2) by a factor β.            switch calibrations, and the full σ-DIoU β × τ sweep.
Each mode is tuned at its own matching threshold, a proto-           The veto rungs were re-measured in the final-configuration
col frozen before the runs.                                          harness (ablation_mahal_final); its rung 00 repro-
                                                                     duces the 77.97 anchor exactly, so all rows are same-harness
C. Video                                                             comparable. Historical Phase-A gate numbers (measured
                                                                     against an earlier 76.7-HOTA configuration) are retained in
The ancillary video file camera_exit.mp4 (listed under               the repository but are deliberately not tabulated here, as they
“Ancillary files” on the arXiv abstract page) shows the qual-        are not comparable to the ladder anchor.
itative episode of Fig. 4 in motion: SportsMOT val foot-
ball sequence v_ITo3sCnpw_k_c012, rendered stacked                   E. Full merge grid
with the appearance-only merge (top, ours: the target keeps
identity 3 across the 11.7-second camera exit) and with the          Table 7 lists every cell of the offline-merge grid summa-
customary motion-extrapolation veto active (bottom: the              rized in Fig. 2: the gate-on flatline (79.14–79.20 across ev-
identity splits 3 → 36 at re-entry). Both runs share iden-           ery gap cap and threshold), the monotone tolerance dose-
tical detections, embeddings, and camera transforms; the             response (tol 2 → 6 → 15 → off), and the gate-off
only difference is the merge gate.                                   plateau, including the pooled argmax (g450/off/0.80, 84.19)


                                                                11
          ours: 3                    ours: 3                                                                ours: 3                             ours: 3
          gate on: 3                 gate on: 3                                                             gate on: 36                         gate on: 36

                                                                         target out of view
                                                                        293 frames (11.7 s)




                  t = 160 tracked          t = 230 exits right              t = 375 out of view                    t = 523 re-enters                    t = 620 tracked



Figure 4. A camera exit, survived (SportsMOT val football). The target (solid blue) leaves the frame at t=230 and re-enters 293 frames
(11.7 s) later. The appearance-only merge holds one identity across the gap (GT-verified); with the motion veto active (dashed), the
terminal-velocity extrapolation lands nowhere near the re-entry and the identity splits 3 → 36 (amber → purple).


Table 6. Every measured rung of the mechanism campaigns on                                Table 7. The full offline merge grid on SportsMOT val (pooled).
SportsMOT val (shared cached inputs; each campaign’s rung 00                              “tol”: motion-gate tolerance in box diagonals (2.0 = customary de-
reproduces the 77.97 anchor exactly). Velocity-switch calibra-                            fault; off = removed). The pooled argmax is g450/off/0.80 (84.19);
tion: MeMoSORT defaults θ=0.1172, p=0.5/0.6; “strong fast”                                we select g300/off/0.85 by best worst-sport HOTA.
pfast =1.0; “low thresh” θ=0.05, pfast =1.0.
                                                                                            Run                                                tol     HOTA↑      AssA↑     IDF1↑      IDSW↓
 Rung                               HOTA↑         AssA↑     IDF1↑    IDSW↓                  merge_g100_t06                                     2.0     79.16       72.04     83.60         434
                                                                                            merge_g100_t07                                     2.0     79.20       72.11     83.65         436
 Mode ladder (ablation_eiou_modes)                                                          merge_g200_mtoff_t08                               off     83.93       80.96     91.49         258
 00_repro_adaptive_s2          77.97              69.78      81.48    514                   merge_g200_t06                                     2.0     79.14       72.00     83.59         434
 01_fixed_e07                  77.04              68.20      80.52    512                   merge_g200_t07                                     2.0     79.19       72.09     83.64         436
 02_vswitch_memo_defaults      77.24              68.54      80.73    506                   merge_g300_mt1000000_t07                           106     84.03       81.23     91.83         248
                                                                                            merge_g300_mt1000000_t08                           106     84.11       81.35     91.84         260
 03_vswitch_strong_fast        77.08              68.28      80.51    515
                                                                                            merge_g300_mt15_t07                                15      82.50       78.27     89.51         287
 04_vswitch_low_thresh         76.86              67.95      80.35    529                   merge_g300_mt15_t08                                15      82.52       78.26     89.31         302
 05_aniso_s2                   77.97              69.78      81.49    513                   merge_g300_mt6_t07                                  6      81.48       76.32     87.41         357
 06_aniso_s3                   77.71              69.39      81.20    510                   merge_g300_mt6_t08                                  6      81.49       76.30     87.26         369
 07_aniso_s2_cap15             77.98              69.78      81.49    511                   merge_g300_mtoff_t085                              off     84.12       81.37     91.72         273
                                                                                            merge_g300_mtoff_t08_nosplit                       off     84.11       81.35     91.84         260
 σ-DIoU sweep (ablation_sigma_iou)                                                          merge_g300_mtoff_t09                               off     83.17       79.42     90.00         348
 10_sigma_b0_t25               77.29              68.46      80.12    600                   merge_g300_t06                                     2.0     79.14       72.00     83.59         434
 11_sigma_b0_t15               77.40              68.67      80.45    561                   merge_g300_t07                                     2.0     79.19       72.09     83.64         436
 12_sigma_b0_t05               77.46              68.84      80.70    530                   merge_g400_t06                                     2.0     79.14       72.00     83.59         434
 13_sigma_b3_t25               77.90              69.60      81.06    566                   merge_g400_t07                                     2.0     79.19       72.09     83.64         436
                                                                                            merge_g450_mtoff_t08                               off     84.19       81.51     91.96         256
 14_sigma_b3_t15               78.03              69.89      81.48    516
                                                                                            merge_g450_mtoff_t085                              off     84.10       81.33     91.66         272
 15_sigma_b3_t05               77.93              69.73      81.41    509                   merge_g600_mtoff_t085                              off     84.11       81.34     91.67         273
 16_sigma_b5_t25               77.83              69.54      81.26    547
 17_sigma_b5_t15               77.86              69.64      81.38    514
 18_sigma_b7_t15               77.49              69.02      80.97    515                 Table 8. Offline tracklet merge, per-sport breakdown on
 Mahalanobis veto (ablation_mahal_final)                                                  SportsMOT val (pooled TrackEval columns as in Sec. 4.5; per-
 00_repro_adaptive_s2            77.97   69.78               81.48   514                  sport HOTA is the unweighted sequence mean). Bold: selected
 01_veto_t949_fixed              71.26   59.02               72.31   1127
 02_veto_t16_fixed               72.58   60.94               74.40   845
                                                                                          configuration (best worst-sport HOTA).
 03_veto_t30_fixed               74.99   64.77               77.52   658
 04_veto_t60_fixed               76.01   66.49               79.06   579                                                                       Overall (pooled)               HOTA by sport

 05_veto_t100_fixed              76.53   67.34               79.88   547                    Configuration                              HOTA↑   AssA↑    IDF1↑     IDSW↓    Bask.   Foot.    Voll.

 06_veto_t949_adaptive           70.82   58.27               71.81   1150                   No merge (online tracker)                  77.97   69.78     81.48     514     79.28   75.41    81.59
                                                                                            Merge, motion gate on (g=100, τ =0.70)     79.20   72.11     83.65     436     80.55   76.67    82.38
                                                                                            Merge, gate off (g=300, τ =0.85)           84.12   81.37     91.72     273     85.57   83.03    83.86




that we deliberately do not select; the selected configuration
(g300/off/0.85) maximizes worst-sport HOTA instead.                                       G. Historical baselines omitted from the
   Table 8 gives the three merge configurations discussed in                                 SportsMOT test comparison
Sec. 4.5 with their per-sport breakdown.                                                  For completeness, three older SportsMOT test rows omit-
                                                                                          ted from Table 1 for space, as reported in the SportsMOT
F. Transfer and runtime tables                                                            paper [11] (Table 3, train+val detector, linear interpolation
                                                                                          with maximum gap 20): ByteTrack [47] HOTA 64.1 / DetA
Table 9 gives the merge-transfer comparison referenced in                                 78.5 / AssA 52.3 / MOTA 95.9 / IDF1 71.4 / IDs 3089; OC-
Sec. 4.5 (pooled TrackEval scores on both benchmarks, dif-                                SORT [9] 73.7 / 88.5 / 61.5 / 96.5 / 74.0 / 2728; MixSort-
ferent embedding models), and Table 10 the runtime break-                                 OC [11] 74.1 / 88.5 / 62.0 / 96.5 / 74.4 / 2781. None is cited
down referenced in Sec. 4.1.                                                              by number in the main text.


                                                                                   12
Table 9. Merge transfer across benchmarks. The same offline
merge (τ =0.85, g=300, motion gate off) applied to each bench-
mark’s online val output, with different embedding models (sports
OSNet vs. FastReID SBS-S50): appearance-only re-identification
with the motion veto disabled is benchmark-general. All cells are
pooled TrackEval scores, matching the merge table in the main pa-
per.

                            HOTA↑                                AssA↑
 Benchmark (val)   online   +merge          ∆        online   +merge          ∆
 SportsMOT          77.97       84.12      +6.15     69.78       81.37      +11.59
 DanceTrack         56.86       58.73      +1.87     41.65       44.70      +3.04


Table 10. Runtime on a single RTX 3060 Laptop GPU
(SportsMOT val), all mechanisms active. Deferred commitment
costs ≈0.6 ms/frame, visible only in the network-free microbench-
mark (base configuration 234.1 FPS); with any per-frame network
the cost disappears into noise. Every stage exceeds the 25 FPS
broadcast rate.

 Pipeline stage                                                              FPS↑
 Association only (cached detections + CMC, no ReID)                         204.8
 Tracker + live OSNet re-identification (ReID), excl. image decode           64.8
 Full pipeline (incl. JPEG decode)                                            50.7


Table 11. Shared-detection study on SportsMOT val: seven
SORT-family trackers run on identical cached YOLOX-X detec-
tions (raw tracker outputs, no interpolation; pooled TrackEval).
With the detector held fixed, the spread is association alone.

 Tracker               HOTA↑       DetA↑     AssA↑     MOTA↑        IDF1↑     IDs↓
 ARC-SORT (ours)        77.71      86.94     69.50       95.39      81.35      552
 BoT-SORT [4]           76.49      88.54     66.12       95.68      77.43      731
 ByteTrack [47]         75.01      87.73     64.17       95.04      75.76      812
 Deep OC-SORT [28]      74.99      88.05     63.91       95.07      75.99      787
 StrongSORT [12]        73.43      87.28     61.82       94.17      73.80     1854
 OC-SORT [9]            72.51      86.77     60.63       93.64      73.26     1208
 SORT [7]               71.75      87.30     59.02       94.14      70.87     1191



H. Shared-detection study
Table 11 lists the seven-tracker comparison summarized in
Sec. 4.2: every tracker consumes the same cached YOLOX-
X detections on SportsMOT val, outputs are scored raw (no
interpolation), so the differences are attributable to associa-
tion alone. ARC-SORT is best in HOTA, AssA, IDF1, and
identity switches while having the lowest DetA of the seven.

I. Per-sequence results
Table 12 reports per-sequence HOTA/AssA/IDF1 of the se-
lected configuration on all 45 SportsMOT val sequences.




                                                                                     13
Table 12. Per-sequence results of the selected configuration (online + interpolation + merge, τ =0.85, g=300, gate off) on SportsMOT
val.

   Sequence                   Sport        HOTA    AssA    IDF1         Sequence               Sport        HOTA    AssA    IDF1
   v_00HRwkvvjtQ_c001         basketball   86.95   84.66   94.79        v_9MHDmAMxO5I_c006     volleyball   83.72   82.31   93.36
   v_00HRwkvvjtQ_c003         basketball   91.60   91.72   99.03        v_9MHDmAMxO5I_c009     volleyball   81.92   77.01   89.73
   v_00HRwkvvjtQ_c005         basketball   89.01   89.12   98.88        v_BgwzTUxJaeU_c008     basketball   83.78   78.84   93.04
   v_00HRwkvvjtQ_c007         basketball   83.48   79.89   94.80        v_BgwzTUxJaeU_c012     basketball   81.58   76.65   91.76
   v_00HRwkvvjtQ_c008         basketball   89.81   90.10   99.32        v_BgwzTUxJaeU_c014     basketball   84.48   79.28   92.70
   v_00HRwkvvjtQ_c011         basketball   86.75   84.68   94.76        v_G-vNjfx1GGc_c004     football     83.35   79.93   89.52
   v_0kUtTtmLaJA_c004         volleyball   80.29   73.33   87.78        v_G-vNjfx1GGc_c008     football     83.67   83.83   90.55
   v_0kUtTtmLaJA_c005         volleyball   83.31   80.08   91.30        v_G-vNjfx1GGc_c600     football     82.11   84.62   94.76
   v_0kUtTtmLaJA_c006         volleyball   78.64   75.05   85.25        v_G-vNjfx1GGc_c601     football     81.35   80.70   90.67
   v_0kUtTtmLaJA_c007         volleyball   88.03   88.83   98.38        v_ITo3sCnpw_k_c007     football     78.83   75.82   85.68
   v_0kUtTtmLaJA_c008         volleyball   88.77   88.69   97.82        v_ITo3sCnpw_k_c010     football     85.19   82.09   92.66
   v_0kUtTtmLaJA_c010         volleyball   83.87   82.66   92.95        v_ITo3sCnpw_k_c011     football     82.77   81.38   89.64
   v_2QhNRucNC7E_c017         football     88.44   87.50   94.66        v_ITo3sCnpw_k_c012     football     79.38   72.82   84.02
   v_4-EmEtrturE_c009         volleyball   93.95   94.11   99.84        v_cC2mHWqMcjk_c007     volleyball   88.04   86.57   95.75
   v_4r8QL_wglzQ_c001         basketball   90.66   89.91   98.40        v_cC2mHWqMcjk_c008     volleyball   86.99   85.27   94.21
   v_5ekaksddqrc_c001         basketball   82.17   77.10   92.27        v_cC2mHWqMcjk_c009     volleyball   79.35   69.44   83.18
   v_5ekaksddqrc_c002         basketball   87.41   84.40   96.34        v_dw7LOz17Omg_c053     football     89.47   88.97   98.26
   v_5ekaksddqrc_c003         basketball   80.54   72.93   88.37        v_dw7LOz17Omg_c067     football     91.49   92.40   98.77
   v_5ekaksddqrc_c004         basketball   83.73   77.74   91.44        v_i2_L4qquVg0_c006     football     78.37   76.68   84.94
   v_5ekaksddqrc_c005         basketball   81.56   74.43   87.26        v_i2_L4qquVg0_c007     football     83.37   83.11   90.83
   v_9MHDmAMxO5I_c002         volleyball   78.91   73.22   86.64        v_i2_L4qquVg0_c009     football     81.22   77.05   88.46
   v_9MHDmAMxO5I_c003         volleyball   84.74   80.88   91.65        v_i2_L4qquVg0_c010     football     76.36   71.45   81.99
   v_9MHDmAMxO5I_c004         volleyball   77.33   80.17   83.65




                                                                   14
