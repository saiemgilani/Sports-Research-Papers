<!-- source: library/preprints/arXiv/2026/2026 - TSpot A Simple Ensemble Sets the One-Frame State of the Art in Tennis Event Spotting - Lin et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.28294 -->
<!-- authors: Kaijun Lin, Qijie Feng -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# TSpot: A Simple Ensemble Sets the One-Frame State of the Art in Tennis Event Spotting

                                                                    TSpot: A Simple Ensemble Sets the One-Frame State of the Art
                                                                                     in Tennis Event Spotting
                                                                              Verified on Shared Frames with Paired, Pre-Registered Statistics

                                                                                           Kaijun Lin∗                                   Qijie Feng∗
                                                                                           Babson College                  Shanghai United International School
                                                                                         klin5@babson.edu                          jfeng8035@gmail.com
                                                                                                           ∗ Equal contribution; joint first authors.
arXiv:2612.28294v1 [cs.CV] 17 Dec 2026




                                                               1-frame tolerance (mAP@1)                                                     Exact frame (mAP@0)
                                                                                            Ours, 5-model ensemble                      75      AdaSpot-b
                                                        97.5                                                                                                                  Ours, 5-model ensemble
                                                                AdaSpot-b                                                               70
                                                                                                             +0.25 pts                                         Ours, single (800MF)
                                                                                                             98.33% CI                                                                        -2.66 vs AdaSpot-b
                                                                                                             [+0.05, +0.48]             65                                                    [−3.45, −1.81]
                                         Test mAP (%)




                                                        97.0
                                                                                                 T-DEED-L                                           E2E-Spot

                                                                                                                                        60
                                                        96.5                                                                                                           T-DEED-L
                                                                              Ours, single (800MF)                                      55
                                                                                                                                                        T-DEED-S
                                                                                 T-DEED-S
                                                        96.0       E2E-Spot                                                                                                  compute measured / from paper
                                                                                                                                        50                                   compute area-scaled estimate
                                                                                                                                                                             other ensemble members
                                                                                                                                        45
                                                                   1           3            10        30             100                            1              3         10          30             100
                                                               Inference compute per video frame (GMACs, log scale)                           Inference compute per video frame (GMACs, log scale)
                                         Figure 1. Accuracy versus inference compute on the re-acquired E2E-Spot tennis test set (9 matches, 1622 clips, 660k frames). Every
                                         point is a model re-run on the same frames and scored with the same function; bars are 95% clip-bootstrap intervals. Left: at 1-frame tolerance,
                                         the 5-model ensemble is the only system significantly above AdaSpot-b (paired difference +0.25, Bonferroni 98.33% CI). Each single model
                                         (light blue) is below it. Right: at exact-frame tolerance, AdaSpot-b is significantly better, using at most 1/25 of the compute. Hollow markers:
                                         compute estimated by scaling the input area of published numbers (Sec. A).


                                          Abstract                                                                                 [+0.05, +0.48]), and it is also significantly above AdaSpot-b
                                                                                                                                   at 2 and 4 frames. The lead belongs to the ensemble: each of
                                                                                                                                   its five members, used alone, is significantly below AdaSpot-b
                                         We present TSpot, a precise event spotter for broadcast tennis
                                                                                                                                   at 1 frame. AdaSpot-b remains significantly better at the exact
                                         that reaches 97.30 test mAP@1 on the E2E-Spot tennis bench-
                                                                                                                                   frame (by at least 2.66 mAP@0) and uses at least 25× less com-
                                         mark, the highest 1-frame accuracy of any model we could run.
                                                                                                                                   pute. A per-class analysis locates that gap in far-court swings,
                                         TSpot averages the per-frame probabilities of five RegNet-Y
                                                                                                                                   where AdaSpot’s high-resolution crops matter. We also report
                                         spotters with gate-shift temporal mixing and a BiGRU head,
                                                                                                                                   every validation-gated attempt to close the single-model and
                                         then applies soft-NMS; it needs no extra data, crops or pose
                                                                                                                                   exact-frame gaps, including out-of-fold self-distillation, which
                                         input. Published results on this benchmark come from dif-
                                                                                                                                   matches the ensemble’s exact-frame accuracy with one model;
                                         ferent copies of the videos and carry no uncertainty: they
                                                                                                                                   none passed its pre-registered gate. Prediction files, bootstrap
                                         reach 97.45, but on our frames the same released checkpoints
                                                                                                                                   code and the registration log are available from the authors on
                                         score 96.87–97.05. We therefore verify the claim directly.
                                                                                                                                   request.
                                         We re-run the official weights of E2E-Spot, T-DEED (small
                                         and large) and AdaSpot-b on the same frames, score every
                                         model with one evaluation function, and compare clip by clip
                                         with a paired bootstrap whose every test-set inspection was                               1      Introduction
                                         registered in advance and corrected for. TSpot is significantly
                                         above every re-run model at 1-frame tolerance, including                                  Precise event spotting (PES) asks a model to name when an
                                         AdaSpot-b (+0.25 mAP@1, Bonferroni-corrected 98.33% CI                                    event happens to within one or two frames, not just whether


                                                                                                                               1
a segment contains it [12]. On broadcast tennis, events are             2     Related work
ball bounces, swings and serves for each of the two players.
Following the E2E-Spot benchmark of Hong et al. [12], a                 Event spotting in sports. Action spotting localises events
prediction counts if it lands within 𝛿 frames of an annotation,         at a single timestamp. SoccerNet [4, 10] popularised it with
and accuracy is reported as mAP@𝛿. The benchmark has                    tolerances of seconds. Temporal action localisation [27]
become crowded. E2E-Spot reported 96.1 mAP@1 in 2022,                   instead predicts intervals. Hong et al. [12] introduced precise
and T-DEED [24, 25] and AdaSpot [26] have since moved the               spotting with frame-level tolerances and an end-to-end model,
number to about 97.4. The gaps between successive methods               E2E-Spot. It combines a RegNet-Y [18] trunk, gate-shift
are now a few tenths of a point. All of these numbers were              temporal mixing [15, 21] and a bidirectional GRU [3], and
measured on the authors’ own copies of the videos. On our               is trained on dense per-frame labels. T-DEED [24] adds
copy the same released checkpoints score 96.87–97.05 (Tab. 2),          an encoder–decoder that sharpens temporal discriminability
and TSpot’s 97.30 should be read against those re-runs, not             and uses soft-NMS [1] at inference. Santra et al. [20] add
against the published values.                                           long-range refinement modules to the backbone and report
   Gaps of that size are hard to interpret for three reasons that       96.21 mAP@1 on tennis; no code or weights are public, so we
the field rarely controls. (i) The videos are not fixed. The            cannot re-run it. UGLF [22] adds a vision-language branch
benchmark distributes annotations and YouTube identifiers,              and reports no tennis results. AdaSpot [26] adds adaptive
not pixels, so each group evaluates on its own download.                high-resolution crops to a low-resolution stream and reports
With the same post-processing, the same official E2E-Spot               the best published exact-frame tennis numbers. Our model is
checkpoint scores 97.0 on the AdaSpot authors’ copy [26]                deliberately close to E2E-Spot. The point of this paper is the
and 96.0 on ours (Tab. 2). That difference is larger than most          evaluation, and an architecture close to the baseline makes the
published improvements. (ii) Uncertainty is not reported.               role of ensembling easy to isolate.
The test set has 19k events in 1.6k clips. A paired, clip-level
bootstrap [9, 13] puts the 95% interval of a 0.25-point mAP@1           Reliable benchmarking. Small leaderboard gaps are often
difference at about ±0.18 (Sec. 5). (iii) The test set is reused.       within seed and data noise [2]. Paired resampling tests are
Each configuration and post-processing rule that is scored on           standard in NLP [6, 13] but uncommon in video understanding.
the test set spends some of its validity [8, 19].                       Re-collecting a test set can shift accuracy by more than the gap
   We introduce TSpot, a deliberately plain spotter, and show           between methods [19], and repeated use of a holdout erodes
that a five-model TSpot ensemble sets a new state of the art at         its validity [8]. Pre-registration [17] fixes the analysis before
1-frame tolerance. To make that claim mean something at the             the data are seen. We apply all three practices to PES.
scale of a few tenths of a point, we verify it under a protocol
that removes all three confounds above, and we report exactly
where the new system does not lead. Our contributions are:              Ensembles and distillation. Averaging independently
                                                                        trained networks is a strong, well-understood baseline [5, 14].
• TSpot, a new 1-frame state of the art. Five RegNet-Y
                                                                        Distillation [11] and weight averaging [23] try to recover the
  spotters with gate-shift temporal mixing [21] and a BiGRU,
                                                                        ensemble’s gain within a single model. We test the first and
  averaged per frame, reach 97.30 mAP@1, significantly
                                                                        find the second inapplicable (Sec. 7).
  above all four re-run models at 1-frame tolerance, and
  significantly above AdaSpot-b at 2 and 4 frames as well
  (Secs. 4 and 5).
                                                                        3     Benchmark and protocol
• Same-frames verification. We re-run the released check-
  points of E2E-Spot, T-DEED (S/L) and AdaSpot-b on one                 3.1    Data
  re-acquired copy of the test set, using the authors’ own
  inference code, and score all of them with one function and           The tennis benchmark of Hong et al. [12] annotates 28 broad-
  each model’s own best post-processing rule (Sec. 3).                  cast matches with six classes: {near, far}-court × {serve,
                                                                        swing, bounce}. Tab. 1 lists the splits. The validation clips
• Paired, pre-registered statistics. Every comparison is a              come from the same 19 matches as the training clips. Val-
  clip-level paired bootstrap (𝐵=104 ). Every test-set inspec-          idation scores are therefore optimistic, by about 1.8 points
  tion was registered in advance, and intervals are Bonferroni-         mAP@1 in our runs, and we use them only to rank alternatives,
  corrected [7] for the number of inspections [17] (Sec. 3.4).          never as estimates of test accuracy. We re-acquired all 28
• Where the gain comes from, and its limits. The lead                   matches from YouTube and decoded frames at the annotated
  comes from ensembling, not from a better single model:                frame rate. For each video we estimated a constant offset to
  each member alone is significantly below AdaSpot. AdaSpot             the annotation timeline with a registered alignment procedure,
  keeps a significant exact-frame advantage that is concen-             and we verified that the frame counts match the annotations.
  trated in far-court swings, the class where its high-resolution       For AdaSpot, which needs high-resolution input, we addition-
  crops apply (Sec. 6). We also report every validation-gated           ally decoded the nine test matches at 796×448 from the same
  attempt to close the gap, including the failures (Sec. 7).            stream, with identical frame counts.


                                                                    2
Table 1. E2E-Spot tennis splits after re-acquisition. Validation          Table 2. Published versus re-run test mAP (%) of the released
clips come from the training matches; test matches are held out.          checkpoints. Re-runs use the authors’ code on our re-acquired
                                                                          copy, scored with each model’s best rule unless stated. Δ: re-run
           Split   Matches   Clips    Frames Events                       minus published. Published T-DEED numbers are from its extended
           Train         19 1,368 483,071 10,976                          version [25]; published AdaSpot numbers are a mean over several
           Val         (19)   455 161,568 3,642                           training seeds, while one checkpoint is released. ∗ Same E2E-Spot
           Test           9 1,622 660,679 19,173                          checkpoint re-run with soft-NMS on the AdaSpot authors’ copy [26].
                                                                          § Rules of the original paper: @1 without NMS, @2 with NMS (±1

                                                                          frame).
3.2    Metric and post-processing                                                                        Published     Re-run (ours)
For each class we rank predictions by score and match them                    Model (rule)              @1      @2      @1      @2     Δ@1
greedily to unmatched annotations within 𝛿 frames, using
                                                                              E2E-Spot [12] (paper)§    96.1 97.7 94.65       97.25    −1.45
the reference implementation of Hong et al. [12]. AP is
                                                                              E2E-Spot (soft)∗         97.01 97.68 96.02      97.51    −0.99
the interpolated area under the precision–recall curve, and                   T-DEED-S [25]            97.03 97.92 96.11      97.79    −0.92
mAP@𝛿 averages AP over the six classes, for 𝛿 ∈ {0, 1, 2, 4}.                 T-DEED-L [25]            97.45 97.97 96.87      97.89    −0.58
Raw per-frame scores are post-processed by one of six rules:                  AdaSpot-b [26]           97.36 97.79 97.05      97.82    −0.31
none; hard NMS with window 1 or 2; or soft-NMS [1] with
window 𝑤 ∈ {1, 2, 3} and quadratic decay 𝑑 2 /(𝑤+1) 2 , as in             Table 3. Test-set ledger. Each row is one registered inspection; rows
the public T-DEED code. Our rule is chosen on validation                  1–2 are superseded. For row 3, the variant (stride, flip) and rule were
(soft-NMS, 𝑤=2). Each baseline receives the rule that is best             chosen on validation. No other configuration was scored on the test
on the test set by mAP@1, which is soft-NMS 𝑤=2 for all                   set.
four. This choice favours the baselines, so our comparisons                        # Scored system              Role
are conservative.
                                                                                   1   2 models, stride 50      first registered system
                                                                                   2   5 models, stride 50      registered upgrade
3.3    Re-running the published models                                             3   5 models, stride 25      reported system
                                                                                   4   each of the 5 members    single-model report
For each baseline we ran the authors’ released code, at a
pinned commit, with the released tennis checkpoint, verified
by SHA-256. For AdaSpot we use the larger of its two                      There were four inspections in total (Tab. 3). Intervals are
variants, AdaSpot𝑏 with a RegNet-Y 400MF trunk [26], written              reported at the Bonferroni level for the inspections made up
AdaSpot-b below. We used the authors’ window, overlap and                 to the time of the claim: 98.33% after three and 98.75% after
test-time augmentation settings. AdaSpot was run in fp32 on               four. All exploration after the third inspection, including every
its 796×448 clips. Tab. 2 compares the published numbers                  experiment in Sec. 7, was gated on validation results against
with our re-runs. Under the published post-processing, every              thresholds fixed in advance.
model loses 0.3 to 1.5 points mAP@1 on our copy. The
loss is largest on the four US Open matches, where the re-
acquired encodes differ most. We attribute it to the different            4      TSpot: a simple ensemble spotter
copy and not to our inference. We used the authors’ own
inference and scoring code, and for T-DEED and AdaSpot                    Architecture. Fig. 2 shows one member. Frames of size
the gap shrinks to at most 0.13 points at 2-frame tolerance, as           224×398 pass through an ImageNet-initialised RegNet-Y
expected if the copies differ by small temporal or encoding               800MF (or 400MF) trunk [18]. Every residual block is
perturbations. Published results also average over seeds, while           preceded by a gate-shift module [21]: a learned tanh gate
one checkpoint is released. All comparisons below are                     routes a quarter of the channels one frame forward or backward,
therefore between re-runs on identical frames; we never                   with zero padding at clip boundaries and the gates initialised
compare our numbers with published ones.                                  to zero. A bidirectional GRU (256 units per direction) and a
                                                                          linear layer produce a 7-way softmax per frame. The 800MF
                                                                          member has 7.3 M parameters and costs 1.56 GMACs per
3.4    Statistics and pre-registration                                    frame per forward pass; the 400MF member has 5.0 M and
                                                                          costs 0.77.
Clips are the resampling unit. For a pair of systems we draw
𝐵=10,000 bootstrap samples of the 1622 test clips with a fixed
seed. Each replicate recomputes both systems’ mAP on the                  Training. Each member is trained for 50 epochs of 5000 ran-
same clips, which gives a percentile interval for their difference.       dom 100-frame windows, with batch size 8 and AdamW [16]
We call a difference significant only if the corrected interval           (learning rate 3×10−4 , weight decay 0.01, 3 warm-up epochs,
excludes zero. Before each test-set inspection, we wrote down             then cosine decay). Training runs in bf16. Foreground classes
the exact system, rule, comparisons and decision criterion.               get weight 5 in the cross-entropy. Augmentation uses ran-


                                                                      3
                                                                                         4× 800MF (seeds) + 1× 400MF
                         one ensemble member
                                                                                                 average 𝑝𝑡                       events
                           RegNet-Y 800MF / 400MF              BiGRU         linear +                                  soft-NMS   (class,
                                                                                             windows (stride 25)                  frame,
                          + gate-shift mixing in every block   2×256       softmax (7)         and 5 members             𝑤=2
                                                                                                                                  score)
    clip, 𝑇=100 frames        per-frame features R𝑇 ×𝑑                         𝑝𝑡 ∈ Δ6
          224×398
Figure 2. Model. Each member follows E2E-Spot [12]. A RegNet-Y trunk [18] has a gate-shift module [21] that mixes a gated quarter of the
channels across neighbouring frames, followed by a bidirectional GRU and a 7-way (6 events + background) per-frame classifier. At test time,
overlapping 100-frame windows (stride 25) and five members are averaged frame by frame before soft-NMS. A single member at stride 50 costs
3.1 GMACs per video frame; the ensemble at stride 25 costs 28.0.


dom 224-pixel horizontal crops, per-window colour jitter and               Single models. Tab. 5 lists all five members, as registered
mixup [28] between windows. We keep an EMA of the weights                  before inspection #4. None of them is competitive with
(decay 0.999) and select the EMA checkpoint on validation                  AdaSpot-b at 1 frame. All five are significantly below it
every 5 epochs. Members differ only in random seed (800MF:                 (98.75% intervals entirely negative). All five tie with T-DEED-
seeds 2022, 1, 2, 3) or trunk (400MF).                                     L, and all are significantly above T-DEED-S and E2E-Spot.
                                                                           Ensembling adds +0.55 to +0.67 mAP@1 and +4 to +5.5
                                                                           mAP@0 over the members. A plain E2E-Spot-style network,
Inference. Each member scores full-width, overlapping 100-
                                                                           well trained, therefore matches T-DEED-L. Beating AdaSpot-b
frame windows, and overlapping probabilities are averaged
                                                                           at 1 frame took five of them.
per frame. We then average the five members’ per-frame
probabilities and apply soft-NMS with 𝑤=2. Stride (25
versus 50), horizontal-flip test-time augmentation and the
post-processing rule were all chosen on validation, and only               6       Analysis
the selected variant was scored on the test set (inspection #3).
                                                                           All analyses in this section are descriptive. They use only
                                                                           prediction files that were already scored in the registered
                                                                           inspections, select nothing, and reproduce the registered ag-
5     Results                                                              gregate numbers exactly (checked by the analysis script).
Ensemble versus the state of the art. Tab. 4 and Fig. 1 give
the main result. The ensemble reaches 97.30 test mAP@1, the                Where does the 1-frame lead come from? Fig. 4 breaks
highest of the compared models on identical frames. Its paired             mAP down by class. At 1 frame, the ensemble gains most
advantage over every baseline is significant at the corrected              over AdaSpot-b on bounces (far +0.34, near +0.65) and near-
98.33% level: +0.25 over AdaSpot-b, +0.43 over T-DEED-L,                   court swings (+0.75). It loses on far-court swings (96.38
+1.20 over T-DEED-S and +1.29 over E2E-Spot. It also holds                 vs. 97.08), the class where the hitter is smallest in the frame.
at the 98.75% level after the fourth inspection; the interval              At exact-frame tolerance, AdaSpot-b is ahead on every class,
against AdaSpot-b is [+0.05, +0.49]. Against AdaSpot-b the                 and its largest margin is again on far-court swings (55.0 vs.
ensemble is also ahead at 2 and 4 frames. Against T-DEED-L                 48.7 AP@0). This is the pattern one would expect from
it ties at 4 frames, and at 2 frames the interval touches zero             AdaSpot’s adaptive high-resolution crops: they help most
([+0.00, +0.31]). Fig. 3 shows all paired intervals.                       where the relevant pixels are fewest. In our validation analysis,
                                                                           far-court swings also account for 19 of the 34 confident false
                                                                           positives (score ≥ 0.8) that lie 2–3 frames from an annotation.
What the result does not say. Four limits apply. First,
                                                                           Correcting just those 19 peaks by one frame would raise the
AdaSpot-b is significantly better at exact-frame accuracy
                                                                           validation mAP@1 of our headline member from 98.71 to
(−2.66 mAP@0, [−3.45, −1.81]). AdaSpot was trained on
                                                                           99.11, above the ensemble.
another copy of the videos, and cross-copy misalignment is
expected to hurt rather than help it, so we read this as a genuine
advantage. The −2.66 is also a lower bound: rules are chosen               Localisation errors. For each system we matched confident
by mAP@1, and under its best exact-frame rule (no NMS)                     detections (score ≥ 0.5) to annotations with the metric’s
AdaSpot-b reaches 75.14 mAP@0 (Sec. 7). Second, when                       greedy rule at 𝛿=4 and recorded the signed error (Fig. 5).
both systems use the original hard NMS (𝑤=1) instead of                    Two observations stand out. First, almost all residual error is
soft-NMS, the ensemble’s 1-frame lead over AdaSpot (+0.27,                 exactly one frame. Across systems, about 96–99% of confident
96.59 vs. 96.33) is significant at 95% but not after correction            matches are within ±1, so mAP@1 is nearly saturated, and
([−0.01, +0.55]). Third, the ensemble costs 28.0 GMACs per                 what separates models is the split between 0 and ±1. AdaSpot-
video frame against AdaSpot’s 1.1, at least 25× more (Sec. A).             b has the most exact detections (72.4%), followed by our
Fourth, and most important for interpreting the field, the lead            ensemble (71.2%). Ensembling moves 2.1 points of mass
belongs to the ensemble, not to the architecture.                          from ±1 to 0 relative to its member. Second, every system,


                                                                       4
Table 4. Main results on the re-acquired test set (mAP, %). All rows are scored on identical frames with one function; baselines use their
best test-set rule. Right block: paired clip-bootstrap difference (ensemble − baseline) with 95% and Bonferroni 98.33% intervals. Colour marks
differences whose corrected interval excludes zero (ours higher, baseline higher). † @0 comparisons with models trained on another copy of
the videos are confounded by residual cross-copy frame alignment and are not interpreted, except where the baseline is better despite this.
‡ Compute estimated by scaling the input area of published numbers.


                                Params GMACs                  Test mAP                            Ours (ens.) − baseline: Δ, 98.33% CI below
 Model                            (M)   /frame    @0         @1        @2          @4          @0                 @1                @2            @4
 E2E-Spot 200MF [12]              4.5    ∼0.8‡   63.41 96.02 97.51 97.81                     +5.46†           +1.29             +0.53           +0.35
                                                                                                           [+1.05, +1.53]   [+0.37, +0.67]   [+0.21, +0.50]
 T-DEED-S [24]                   16.4      ∼3‡ 53.86 96.11 97.79 98.15                      +15.01†           +1.20             +0.25           +0.01
                                                                                                           [+0.93, +1.46]   [+0.08, +0.41]   [−0.14, +0.17]
 T-DEED-L [24]                   64.3     ∼12‡ 56.89 96.87 97.89 98.16                      +11.98†           +0.43             +0.14           +0.01
                                                                                                           [+0.23, +0.65]   [+0.00, +0.31]   [−0.14, +0.18]
 AdaSpot-b [26]                  10.6        1.1 71.53 97.05 97.82 97.99                     −2.66            +0.25             +0.21           +0.17
                                                                                          [−3.45, −1.81]   [+0.05, +0.48]   [+0.07, +0.37]   [+0.03, +0.32]

 Ours, single 800MF (s1)          7.3       6.2 63.34 96.70 97.79 98.02                                                see Tab. 5
 Ours, 5-model ensemble          34.1      28.0 68.87 97.30 98.03 98.16                                                    —

             Exact frame (@0)                 1 frame (@1)                              2 frames (@2)                       4 frames (@4)
                                                                    ensemble
 AdaSpot-b                                                 single


T-DEED-L
                                                                                                                                                       95%
                                                                                                                                                       98.75%
T-DEED-S


  E2E-Spot


             −10       0          10                   0                1                        0            1                          0         1
                   Δ mAP (points)                   Δ mAP (points)                            Δ mAP (points)                         Δ mAP (points)
Figure 3. Paired test-set differences (points of mAP, ours − baseline) for the 5-model ensemble (dark) and its headline single member (light),
at four tolerances. Thick bars: 95% clip-bootstrap interval; thin bars: Bonferroni 98.75% (four inspections). A comparison is significant if the
thin bar clears zero. Grey @0 comparisons are not interpreted, because baselines trained on a different video copy are penalised by residual
frame misalignment.

Table 5. Every ensemble member, scored alone (test, stride 25,                     A constant shift of predictions cannot remove it, because most
soft-NMS 𝑤=2; inspection #4). Δ@1 vs. AdaSpot-b (97.05) with                       detections are already exact.
Bonferroni 98.75% interval. All five are significantly lower.

 Member                    @0     @1    @2    Δ@1 vs. AdaSpot-b                    How much ensemble is needed? Fig. 6 evaluates every
 800MF s1 (headline) 63.34 96.70 97.79 −0.35 [ −0.61, −0.07]                       subset of the five members on validation (25 −1=31 subsets at
 800MF s2022         64.83 96.75 97.80 −0.30 [ −0.56, −0.04]                       each of two strides). Gains are steep and then saturate. Going
 400MF               64.36 96.74 97.84 −0.31 [ −0.56, −0.04]                       from one to two members adds +0.28 mAP@1 on average
 800MF s2            63.67 96.63 97.74 −0.42 [ −0.70, −0.16]                       (stride 25), and from four to five adds nothing (99.10 → 99.08).
 800MF s3            64.79 96.66 97.82 −0.39 [ −0.65, −0.12]                       Exact-frame accuracy keeps improving, from 78.1 to 82.9
 5-model ensemble       68.87 97.30 98.03 +0.25 [+0.05, +0.49]                     mAP@0. A stride of 25 helps by +0.05 to +0.10 mAP@1
                                                                                   once three or more members are averaged. A single member
                                                                                   never reaches the 99.03 bar that we later set for single models,
                                                                                   and every 4-member subset at stride 25 exceeds it. Ensembling
including the four trained on the authors’ copy of the videos,
                                                                                   is the dominant effect.
errs late about three times as often as early (e.g. 22.3% vs.
6.5% for the ensemble). The bias is shared by models trained
on two different copies, so it is more likely an annotation                        Qualitative example. Fig. 7 shows the ensemble’s per-frame
convention (e.g. labelling the last frame before contact) than a                   probabilities on a test rally chosen at random with a fixed
misalignment of our copy. It limits mAP@0 for all methods.                         seed. Peaks are one to three frames wide and sit on or one


                                                                               5
               AP@1 (%)                          AP@0 (%)                        Table 6. Exact-frame gate (validation, stride 25, rule chosen by
   Far serve                                                                     validation mAP@0). Δ is the paired difference to the 5-model
                                                                                 ensemble. The gate required mAP@0 ≥ 88.52, share ≥ 0.95 and
  Near serve
                                                                                 mAP@1 ≥ 99.03.
 Far bounce
                                                                                  Candidate             mAP@0 Δ@0 Share mAP@1 Pass
Near bounce                                                                       5-model ens. (ref.)     85.52    —     —       99.08     —
                                                                                  Student alone           85.54   +0.03 0.52     98.91     no
  Far swing
                                                                                  5 members + student     86.50   +0.98 1.00     99.13     no
 Near swing
                   94       96   98                 40      60    80                 over four match folds: 98.49. The refiner learned to leave
                 Ours (ens.)     Ours (single)        AdaSpot-b   T-DEED-L
                                                                                     peaks unchanged and chose the correct direction for only
Figure 4. Per-class test AP at 1 frame (left) and exact frame
(right). The highlighted row, far-court swing, is the only class where
                                                                                     17–27% of displaced peaks.
AdaSpot-b leads at 1 frame, and it is where AdaSpot-b’s exact-frame              • Weight averaging (model soups [23]). The members were
lead is largest.                                                                   trained from different seeds without a shared fine-tuning
                                                                                   start. Their head weights are almost uncorrelated, so a soup
frame after the annotation. The two far-court swings have the                      is not applicable.
broadest, lowest peaks, consistent with Fig. 4.                                  • Flip test-time augmentation for the ensemble: +0.01 at
                                                                                   stride 50 and −0.04 at stride 25 (99.05 vs. 99.08). Not
                                                                                   adopted.
7 What did not close the remaining
  gaps                                                                           The exact-frame gap. At 0 frames the comparison is harder
                                                                                 than Tab. 4 suggests: AdaSpot-b’s own rule table on the test
The single-model gap at 1 frame. After the ensemble result,
                                                                                 set, computed when the baselines were re-run, gives 75.14
we tried to get a single model past AdaSpot-b. Because the test
                                                                                 mAP@0 without NMS, against 71.53 under soft-NMS. A
set had already been inspected three times, each attempt had
                                                                                 credible exact-frame claim therefore needs a large gain, and we
to pass a validation gate fixed in advance: validation mAP@1
                                                                                 registered a gate before scoring anything new. Two candidates
at least 99.03 (the 5-model score at stride 50), and a paired
                                                                                 were allowed: the distilled student alone, and the ensemble
bootstrap share at least 0.80 above the headline member. Only
                                                                                 with the student as a sixth member, both at stride 25 and
a model that passed both would be scored on the test set. None
                                                                                 each with the post-processing rule that maximises validation
passed (Fig. 8), and the test set was not touched again.
                                                                                 mAP@0. The reference is the 5-model ensemble under its best
• Out-of-fold self-distillation [11]. The ensemble’s soft                        mAP@0 rule (no NMS, 85.52). A candidate needed validation
  labels on the training set are nearly one-hot. The mean                        mAP@0 at least 3.0 points above the reference, a paired share
  probability on annotated frames is 0.984, so in-sample distil-                 above zero of at least 0.95, and validation mAP@1 (soft-NMS)
  lation would transfer little. We therefore trained four 400MF                  of at least 99.03. Tab. 6 shows the outcome. The student alone
  teachers, each on a different set of training matches with the                 matches the 5-model ensemble at the exact frame (+0.03),
  remaining matches held out. Their out-of-fold probabilities                    which is notable for a single model but not a gain. Adding it to
  supervised an 800MF student (soft-label weight 0.5, 50                         the ensemble gives a reliable +0.98 (95% CI [+0.69, +1.28],
  epochs). The student improves on its parent: validation                        share 1.00) and keeps mAP@1 at 99.13, but stays 2.0 points
  mAP@1 is 98.88 vs. 98.71 (paired share 0.85, which passes                      short of the gate. The test set was not inspected. Closing the
  that criterion), and mAP@0 is 82.7 vs. 79.0. It still misses                   exact-frame gap probably needs what AdaSpot has and we
  the 99.03 gate. Its exact-frame gain is examined below.                        lack: higher-resolution input for the far-court player.
• Exact-frame fine-tuning. Starting from the 800MF mem-
  ber, we fine-tuned for 10 epochs at a low learning rate with
  an added local temporal softmax loss and up-weighted hard
                                                                                 8      Limitations
  negatives, against a control fine-tuned identically without
                                                                                 • One benchmark, broadcast only. All results are on pro-
  them. Both fell below their parent (validation mAP@1
                                                                                   fessional broadcast tennis. In a separate zero-shot check on
  98.54 and 98.56 vs. 98.71; mAP@0 76.6 and 76.8 vs. 79.0),
                                                                                   13 amateur phone videos, the spotter produced essentially
  so the fine-tuning schedule itself hurt and the experiment
                                                                                   no detections, so the model is not usable outside broadcast
  does not isolate the added losses. It failed its gate.
                                                                                   footage.
• Class-specific NMS radii: 98.70 vs. 98.71. Both validation
                                                                                 • Home advantage. Our models were trained on our copy of
  halves got slightly worse, so we rejected it.
                                                                                   the videos, while the baselines were trained on the authors’
• A learned temporal refiner on score shapes, cross-fitted                         copy. This favours us at every tolerance and is why we


                                                                             6
                (a) Absolute error, all classes                                                (b) Far-court swing                        (c) Near-court swing
                    0            1              2   3–4 frames
                                                                                                   Ours (ens.)
                                       72.4                      26.0                     60       AdaSpot-b                        60
 AdaSpot-b

 Ours (ens.)                          71.2                       27.5




                                                                              Share (%)
                                      69.1                       28.9                     40                                        40
Ours (single)

  T-DEED-L                           67.3                     29.6
                                                                                          20                                        20
   E2E-Spot                          65.9                     30.9

  T-DEED-S                           64.2                     31.7
                                                                                          0                                           0
                0           20              40      60        80        100                    ≤−3 −2 −1         0   +1 +2 ≥+3            ≤−3 −2 −1     0   +1 +2 ≥+3
                        Share of confident detections (%)                                            Signed error (frames)                    Signed error (frames)
Figure 5. Localisation error of confident detections (score ≥ 0.5, matched within 4 frames; test). (a) Nearly all residual error is one frame;
systems differ in how much mass sits exactly on the annotation. (b, c) Signed error for swings. All systems are late (+1) far more often than
early, a shared bias consistent with the annotation convention.

       Val mAP@1 (%)                                     Val mAP@0 (%)                                9     Conclusion
                                                    83

                                                    82                                                TSpot, a five-model ensemble of a plain 2022-style spotter, is
99.0                                                                                                  the most accurate system on the E2E-Spot tennis benchmark
                                                    81                                                at 1-frame tolerance, and the margin holds on shared frames
                                                                                                      under paired, corrected statistics. The claim is specific. No
98.8                                                80
                                                                                                      single member beats the strongest published model, AdaSpot-
                                                    79                                                b, which keeps a real exact-frame advantage, concentrated
98.6                        stride 50                                                                 where the image is least informative, at a small fraction of
                                                    78
                            stride 25                                                                 the compute. We read this as evidence that the next gains in
                                                                                                      tennis PES will come from resolution and temporal precision
        1       2       3        4          5             1        2    3        4         5          on small, far-court actors, and from making a single model as
           Models averaged                     Models averaged                                        good as the ensemble. We also suggest that future comparisons
Figure 6. Ensemble size and stride (validation only; soft-NMS                                         on this benchmark report paired intervals on shared frames.
𝑤=2). Dots: every subset of the five members; lines: mean over                                        We will share our prediction files and scripts on request to
subsets. Dashed orange: the pre-registered single-model gate of                                       make that possible.
Sec. 7 (the 5-model, stride-50 validation score, 99.03).


  do not interpret @0 gains over T-DEED and E2E-Spot. It                                              References
  does not explain AdaSpot’s @0 lead, which survives the
                                                                                                       [1] N. Bodla, B. Singh, R. Chellappa, and L. S. Davis. Soft-NMS
  handicap.
                                                                                                           – improving object detection with one line of code. In IEEE
• Compute. The reported system is a 5-model ensemble at                                                    International Conference on Computer Vision (ICCV), 2017.
  stride 25. Every baseline is a single model, and AdaSpot-b
                                                                                                       [2] X. Bouthillier, P. Delaunay, M. Bronzi, A. Trofimov, B. Nichy-
  uses at most 1/25 of the compute. We make no efficiency                                                  poruk, J. Szeto, N. Sepah, E. Raff, K. Madan, V. Voleti, S. E.
  claim.                                                                                                   Kahou, V. Michalski, D. Serdyuk, T. Arbel, C. Pal, G. Varo-
• Test-set reuse. The test set was inspected four times, under                                             quaux, and P. Vincent. Accounting for variance in machine
                                                                                                           learning benchmarks. In Conference on Machine Learning and
  registered plans, and intervals are corrected accordingly.
                                                                                                           Systems (MLSys), 2021.
  Baselines’ post-processing rules were chosen on the test set,
  which favours them.                                                                                  [3] K. Cho, B. van Merriënboer, C. Gulcehre, D. Bahdanau,
                                                                                                           F. Bougares, H. Schwenk, and Y. Bengio. Learning phrase
• Optimistic validation. The validation clips share matches                                                representations using RNN encoder–decoder for statistical ma-
  with the training clips. Validation scores are about 1.8 points                                          chine translation. In Conference on Empirical Methods in
  above test scores and serve only to rank alternatives.                                                   Natural Language Processing (EMNLP), 2014.
• Baseline variance. We re-ran one released checkpoint                                                 [4] A. Deliège, A. Cioppa, S. Giancola, M. J. Seikavandi, J. V.
  per baseline. Published AdaSpot numbers are means over                                                   Dueholm, K. Nasrollahi, B. Ghanem, T. B. Moeslund, and
  several training seeds, which we cannot reproduce without                                                M. Van Droogenbroeck. SoccerNet-v2: A dataset and bench-
  the other checkpoints.                                                                                   marks for holistic understanding of broadcast soccer videos.


                                                                                                 7
           Ours (ens.) per-frame probability                 ground truth                      AdaSpot-b detection (score ≥ 0.3)
1
                                                                                                                                                                Near serve
0
1
                                                                                                                                                                Far bounce
0
1
                                                                                                                                                                Far swing
0
1
                                                                                                                                                                Near bounce
0
1
                                                                                                                                                                Near swing
0
        100                   120                   140                     160                       180               200             220               240
                                                                      Frame (test clip, 29.97 fps)
Figure 7. Per-frame probabilities on a test rally (US Open 2015 men’s final; chosen at random with a fixed seed among clips with a far-court
swing). Blue: ensemble probability per class; black: annotations; orange: AdaSpot-b detections. Far-court swings produce the broadest, least
confident peaks.


5-model ensemble, stride 25 (reported)                                            99.08              [10] S. Giancola, M. Amine, T. Dghaily, and B. Ghanem. Soccer-
    5-model ensemble, stride 50, + flip                                         99.04                     Net: A scalable dataset for action spotting in soccer videos.
           5-model ensemble, stride 50                                          99.03                     In IEEE/CVF Conference on Computer Vision and Pattern
                                                                    98.88
                                                                                                          Recognition Workshops (CVPRW), 2018.
        OOF-distilled student (800MF)
    Single model (800MF s1), reference                    98.71                                      [11] G. Hinton, O. Vinyals, and J. Dean. Distilling the knowledge
            Class-specific NMS radius                     98.70                                           in a neural network. arXiv preprint arXiv:1503.02531, 2015.
        Exact-frame fine-tune (800MF)         98.54
                                                                                                     [12] J. Hong, H. Zhang, M. Gharbi, M. Fisher, and K. Fatahalian.
          Score-shape temporal refiner      98.49                                                         Spotting temporally precise, fine-grained events in video. In
                                                                   gate 99.03                             European Conference on Computer Vision (ECCV), 2022.
                                     98.4      98.6         98.8         99.0           99.2
                                                                                                     [13] P. Koehn. Statistical significance tests for machine translation
                                               Validation mAP@1 (%)
                                                                                                          evaluation. In Conference on Empirical Methods in Natural
Figure 8. Validation gate. Validation mAP@1 of every post-                                                Language Processing (EMNLP), 2004.
hoc attempt (grey) against the pre-registered gate (dashed). Blue:
ensemble variants for reference. No single-model attempt reached                                     [14] B. Lakshminarayanan, A. Pritzel, and C. Blundell. Simple and
the gate, so none was scored on the test set.                                                             scalable predictive uncertainty estimation using deep ensem-
                                                                                                          bles. In Advances in Neural Information Processing Systems
        In IEEE/CVF Conference on Computer Vision and Pattern                                             (NeurIPS), 2017.
        Recognition Workshops (CVPRW), 2021.                                                         [15] J. Lin, C. Gan, and S. Han. TSM: Temporal shift module
                                                                                                          for efficient video understanding. In IEEE/CVF International
 [5] T. G. Dietterich. Ensemble methods in machine learning. In
                                                                                                          Conference on Computer Vision (ICCV), 2019.
     International Workshop on Multiple Classifier Systems, 2000.
                                                                                                     [16] I. Loshchilov and F. Hutter. Decoupled weight decay regulariza-
 [6] R. Dror, G. Baumer, S. Shlomov, and R. Reichart. The hitch-                                          tion. In International Conference on Learning Representations
     hiker’s guide to testing statistical significance in natural lan-                                    (ICLR), 2019.
     guage processing. In Annual Meeting of the Association for
     Computational Linguistics (ACL), 2018.                                                          [17] B. A. Nosek, C. R. Ebersole, A. C. DeHaven, and D. T. Mellor.
                                                                                                          The preregistration revolution. Proceedings of the National
 [7] O. J. Dunn. Multiple comparisons among means. Journal of                                             Academy of Sciences, 115(11):2600–2606, 2018.
     the American Statistical Association, 56(293):52–64, 1961.
                                                                                                     [18] I. Radosavovic, R. P. Kosaraju, R. Girshick, K. He, and P. Dollár.
 [8] C. Dwork, V. Feldman, M. Hardt, T. Pitassi, O. Reingold, and                                         Designing network design spaces. In IEEE/CVF Conference
     A. Roth. The reusable holdout: Preserving validity in adaptive                                       on Computer Vision and Pattern Recognition (CVPR), 2020.
     data analysis. Science, 349(6248):636–638, 2015.
                                                                                                     [19] B. Recht, R. Roelofs, L. Schmidt, and V. Shankar. Do ImageNet
 [9] B. Efron and R. J. Tibshirani. An Introduction to the Bootstrap.                                     classifiers generalize to ImageNet? In International Conference
     Chapman & Hall/CRC, 1993.                                                                            on Machine Learning (ICML), 2019.


                                                                                                 8
[20] S. Santra, V. Chudasama, P. Wasnik, and V. N. Balasubramanian.
     Precise event spotting in sports videos: Solving long-range
     dependency and class imbalance. In IEEE/CVF Conference
     on Computer Vision and Pattern Recognition (CVPR), pages
     3163–3172, 2025.

[21] S. Sudhakaran, S. Escalera, and O. Lanz. Gate-shift networks
     for video action recognition. In IEEE/CVF Conference on
     Computer Vision and Pattern Recognition (CVPR), 2020.

[22] K. H. Tran, P. V. Do, N. Q. Ly, and N. Le. Unifying global and
     local scene entities modelling for precise action spotting. In
     International Joint Conference on Neural Networks (IJCNN),
     pages 1–8, 2024.

[23] M. Wortsman, G. Ilharco, S. Y. Gadre, R. Roelofs, R. Gontijo-
     Lopes, A. S. Morcos, H. Namkoong, A. Farhadi, Y. Carmon,
     S. Kornblith, and L. Schmidt. Model soups: Averaging weights
     of multiple fine-tuned models improves accuracy without in-
     creasing inference time. In International Conference on Ma-
     chine Learning (ICML), 2022.

[24] A. Xarles, S. Escalera, T. B. Moeslund, and A. Clapés. T-
     DEED: Temporal-discriminability enhancer encoder-decoder
     for precise event spotting in sports videos. In IEEE/CVF Confer-
     ence on Computer Vision and Pattern Recognition Workshops
     (CVPRW), 2024.

[25] A. Xarles, S. Escalera, T. B. Moeslund, and A. Clapés. T-
     DEED revisited: Broader evaluations and insights in precise
     event spotting. Manuscript, https://arturxe2.github.
     io/files/TDEED_Revisited.pdf, 2025.

[26] A. Xarles, S. Escalera, T. B. Moeslund, and A. Clapés. AdaSpot:
     Spend resolution where it matters for precise event spotting. In
     IEEE/CVF Conference on Computer Vision and Pattern Recog-
     nition (CVPR), pages 24010–24020, 2026. arXiv:2602.22073.

[27] C.-L. Zhang, J. Wu, and Y. Li. ActionFormer: Localizing
     moments of actions with transformers. In European Conference
     on Computer Vision (ECCV), 2022.

[28] H. Zhang, M. Cisse, Y. N. Dauphin, and D. Lopez-Paz. mixup:
     Beyond empirical risk minimization. In International Confer-
     ence on Learning Representations (ICLR), 2018.




                                                                        9
A     Compute accounting

Table 7. Inference compute per video frame, in multiply-accumulates (MACs). Ours are measured with thop on the full model, including
temporal mixing and BiGRU, at 224×398. Baselines are taken from Table 1 of the AdaSpot paper, which reports per 100-frame clip at 224×224.
We confirmed this unit by measuring our 800MF at the same setting: 86.9 G, against their 84.9–86.3 G for models of the same size. Values
marked ∼ are scaled to the 224×398 inputs of the authors’ code by input area. The AdaSpot paper gives two values for AdaSpot-b: 56.78 G in
its Table 1 and 36.78 G in its Table 6. We use the larger one, which understates our compute disadvantage; the smaller one gives 0.74 G per
video frame and makes our ensemble about 38× more expensive.

                      System                                 Per forward pass Passes per frame       Total     Source
                      Ours, single 800MF, stride 25              1.56 G                4              6.2 G   measured
                      Ours, single 400MF, stride 25              0.77 G                4              3.1 G   measured
                      Ours, 5 models, stride 25 (reported)       7.00 G                4             28.0 G   measured
                      Ours, 5 models, stride 50                  7.00 G                2             14.0 G   measured
                      AdaSpot-b (half overlap)                   0.57 G                2              1.1 G    paper
                      T-DEED-L (3/4 overlap + flip)             ∼1.5 G                 8             ∼12 G     scaled
                      T-DEED-S (3/4 overlap + flip)             ∼0.39 G                8              ∼3 G     scaled
                      E2E-Spot 200MF (half overlap)             ∼0.41 G                2             ∼0.8 G    scaled




B     Hard-NMS secondary comparison

Table 8. Both sides with hard NMS (𝑤=1, the rule of the original E2E-Spot paper). Ensemble − baseline, 95% / 98.33% intervals. The
1-frame lead over AdaSpot-b is significant only before correction. † Not interpreted (cross-copy alignment).

                    Baseline             @0                     @1                    @2                      @4
                    AdaSpot-b −2.42 [ −3.32, −1.44]    +0.27 [−0.01, +0.55]   +0.21 [+0.05, +0.39]    +0.18 [+0.04, +0.33]
                    T-DEED-L        +4.43†             +1.34 [+1.03, +1.66]   +0.72 [+0.55, +0.92]    +0.44 [+0.30, +0.61]
                    T-DEED-S        +7.57†             +2.40 [+2.04, +2.77]   +1.05 [+0.84, +1.27]    +0.60 [+0.44, +0.77]
                    E2E-Spot        +4.91†             +1.95 [+1.61, +2.28]   +0.69 [+0.51, +0.86]    +0.40 [+0.26, +0.55]




C     Reproducibility
Baselines were run from arturxe2/T-DEED at commit d953b4d (checkpoints Tennis_big, SHA-256 prefix ad5cd815, and
Tennis_small, 685b87c6) and arturxe2/AdaSpot at commit 6a46bbc (checkpoint Tennis_big-1, 8fc9958a). E2E-Spot
used the official release. Bootstrap: clip unit, 𝐵=10,000, seed 20261203. The prediction files of all systems, the scoring and
bootstrap code, the per-video alignment offsets and the timestamped registration log are available from the authors on request.




                                                                     10
