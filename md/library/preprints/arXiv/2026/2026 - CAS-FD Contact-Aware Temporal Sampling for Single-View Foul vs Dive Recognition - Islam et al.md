<!-- source: library/preprints/arXiv/2026/2026 - CAS-FD Contact-Aware Temporal Sampling for Single-View Foul vs Dive Recognition - Islam et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.17060 -->
<!-- authors: Md. Jahidul Islam; Mahfujul Alam; Md. Nazmul Islam Seyam; Md. Tamim Hossain -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# CAS-FD: Contact-Aware Temporal Sampling for Single-View Foul vs Dive Recognition

                                         CAS-FD: Contact-Aware Temporal Sampling for Single-View Foul
                                                            vs. Dive Recognition
                                                                      Md. Jahidul Islam                                                     Mahfujul Alam
                                                                  jahid.prog@gmail.com                                               mahfujsakib133@gmail.com
                                                                    Premier University                                                   Premier University
                                                              Department of Computer Science                                       Department of Computer Science
                                                                 Chattogram, Bangladesh                                               Chattogram, Bangladesh

                                                                   Md. Nazmul Islam Seyam                                              Md. Tamim Hossain∗
                                                               nazmulseyam6393@gmail.com                                             tamim.hossain@puc.ac.bd
arXiv:2608.17060v1 [cs.CV] 17 Aug 2026




                                                                    Premier University                                                  Premier University
                                                              Department of Computer Science                                      Department of Computer Science
                                                                  Chattogram, Bangladesh                                              Chattogram, Bangladesh

                                         Abstract                                                                     blur, partial occlusion, and fast-panning cameras [21]. Automating,
                                         Distinguishing a genuine foul from a simulated dive in football              or at least assisting, this judgement is therefore a worthwhile target
                                         remains one of the sport’s most contested fine-grained recognition           for computer-vision research.
                                         problems, especially when such decisions have to be from a single                A clip of a foul or a dive is a short, fast, fine-grained action:
                                         broadcast view without multi-view camera angle. Current sports               the discriminative information is dense in a fraction of a second
                                         video benchmarks do not address this setting, and to the best of our         around the moment when contact is made (or not) [48]. A standard
                                         knowledge there is no publicly documented single-view dataset                uniform-sampling approach wastes capacity on frames in which
                                         exists for the task. We introduce a balanced 600-clip single-view            little of interest occurs — the run-up, the aftermath, the celebration
                                         Foul/Dive dataset and show that contact-aware sampling concen-               — and sometimes misses the contact moment altogether.
                                         trating the model’s attention around the moment of physical contact              Recent work has shown that several synchronised camera views
                                         rather than treating all frames equally yields substantially improved        enable fine-grained recognition of fouls, such as the SoccerNet-
                                         recognition of this contact-specific problem. The proposed approach          MVFouls benchmark [20] and the VARS [22] system. Multi-view
                                         achieves 86.0% accuracy and macro-F1 0.860 on the held-out test              aggregation, however, requires the broadcast-production infrastruc-
                                         split, a 12 percentage-point gain over contact-unaware alternatives          ture of a top-tier match (live, replay, and tactical cameras), and that
                                         that grows further on unseen data. We also evaluate each pipeline            infrastructure is precisely what is not available at the moment a
                                         component against human annotations, establishing where and                  referee, a lower-league official, a broadcaster without multi-camera
                                         why the system succeeds and fails. The result is a documented                production, or a viewer on a mobile device actually has to make
                                         dataset, a reproducible single-view pipeline, and a grounded eval-           a judgement. The realistic deployment surface is a single-view
                                         uation framework for fine-grained contact-event recognition in               broadcast video. Existing work in this regime has focused on action
                                         broadcast football footage. The dataset and code are available at            spotting (locating events in long matches [10, 13, 18]) or on the
                                         https://github.com/hossain-tamim/contact-aware-dive.                         full multi-class action vocabulary, not on the binary foul-vs-dive
                                                                                                                      distinction at the deep-learning scale. Earlier single-view work by
                                         CCS Concepts                                                                 Al-Theiabat and Aljarrah [1] addresses the dive-vs-foul question
                                                                                                                      on 25 manually pre-selected tackle clips with a classical pipeline
                                         • Computing methodologies → Computer vision; Activity
                                                                                                                      (manual player localisation, optical-flow tracking, NBTree classi-
                                         recognition and understanding.
                                                                                                                      fier on hand-engineered velocity features), reporting 84% accuracy
                                         Keywords                                                                     under 10-fold cross-validation but with all four mis-classifications
                                                                                                                      being fouls predicted as dives. Their dataset is not publicly released
                                         video action recognition, fine-tuning, VideoMAE, temporal sam-               and the pipeline requires per-clip human intervention, so a deep-
                                         pling, contact detection, single-view broadcast, sports video analy-         learning, automated, larger-scale single-view Foul/Dive corpus and
                                         sis, foul-vs-dive recognition, intersection-over-union                       pipeline does not yet exist [3, 35, 37].
                                         1    Introduction
                                                                                                                         Scope and intent. This paper is an engineering contribution rather
                                         Whether a player has been fouled or has dived is one of the most con-
                                                                                                                      than an architectural one. We do not propose a new backbone, loss,
                                         troversial elements of association football, and it regularly captures
                                                                                                                      or trainable component; the components of our pipeline (YOLO
                                         the attention of broadcasters, governing bodies, and fans. Even with
                                                                                                                      detection, signal smoothing, max-of-combined-score, priority cen-
                                         the introduction of the Video Assistant Referee (VAR), the decision
                                                                                                                      troid) are individually standard. What we add is (i) a documented
                                         remains subjective, since the visual evidence available to the referee
                                                                                                                      dataset of a size and form not previously released for the single-
                                         is limited to a few seconds of footage that often contains motion
                                                                                                                      view Foul/Dive task, (ii) a particular composition of those standard
                                         ∗ Corresponding author.                                                      components for that task, with no manual per-clip intervention,
                                                                                                                  1

and (iii) a qualitative evaluation that compares the front-end blocks       2.2    Temporal Sampling
against human-annotated ground truth. The contributions are:                Uniform sampling, used as the default in TSN [47] and SlowFast [17],
     • A small-scale (600-clip), balanced single-view Foul/Dive             is simple and deterministic but is known to under-sample short
       dataset complementing the multi-view SoccerNet-MVFouls               fine-grained actions. Adaptive samplers such as SCSampler [31]
       benchmark in the deployment regime where replay angles               and AdaFrame [49] use a lightweight network to score frames
       are unavailable, and approximately 24× larger than the only          or to early-exit, and the family extends to per-frame resolution
       previous single-view Foul/Dive corpus [1], which is not              selection [34] and efficient two-stage schemes such as ECO [51]; all
       publicly released. We do not claim our dataset is large; we          of these are trained jointly with the action classifier and require a
       claim it is the first such corpus to be publicly documented          non-trivial annotation budget. Our contact-aware sampler is closer
       at this scale.                                                       in spirit to the content-based heuristics used in event-spotting [18]
     • A YOLO-driven contact-aware temporal sampler and priority-           and event-anchored sampling for contact-sport recognition [25],
       weighted spatial crop, fully specified (Sec. 3) and ablated          where domain-specific signals direct the temporal window without
       against three content-blind baselines on both validation             requiring extra labels.
       and held-out test splits, with a three-seed reproducibility
       check on the head of the leaderboard. Unlike the optical-            2.3    Multi-View Foul Recognition
       flow approach of Al-Theiabat and Aljarrah [1], the pipeline
       operates end-to-end on raw broadcast clips with no manual            Held et al. introduced foul recognition as a dedicated computer-
       selection of the falling player.                                     vision task with the VARS system [22] and the SoccerNet-MVFouls
     • A per-component evaluation: predicted contact frames com-            dataset [20], which collects approximately 3,900 foul actions cap-
       pared against 20 human-annotated contact frames (10 Foul,            tured by two to four synchronised camera views and annotates
       10 Dive), with the model’s asymmetric 16-frame window                each action with ten properties. The action-type label space in-
       covering the human-annotated frame in 19 of 20 cases; and            cludes eight fine-grained classes — Standing Tackle, Tackle, Hold-
       predicted crops compared against the averaged box of three           ing, Pushing, Challenge, Dive, High Leg, and Elbowing — so a “Dive”
       independent student annotations on the same 20 clips, with           annotation does exist in the multi-view setting; what is absent is
       mean IoU 0.369 ± 0.207 against an inter-annotator ceiling            a single-view binary release of the same examples. Subsequent
       of 0.965 ± 0.062.                                                    SoccerNet challenges [11] have built on this benchmark, and the
                                                                            most recent multi-view VARS reports correct foul-type classifica-
   The remainder of the paper is organised as follows. Section 2            tion on around half of incidents and correct sanction prediction
reviews the relevant literature. Section 3 describes the dataset, the       on roughly 46% of cases, all under the assumption that multiple
four samplers, and the training framework. Section 4 details the            synchronised camera angles are available at inference time [21].
experimental protocol. Section 5 reports the comparative results.           The defining methodological contribution of this line of work is
Section 6 discusses implications and limitations, and Section 7 con-        multi-view aggregation; the setting we consider is strictly more
cludes.                                                                     constrained.

2 Related Work                                                              2.4    Single-View Foul/Dive Recognition
2.1 Video Action Recognition                                                To our knowledge, the only previously published single-view Foul/Dive
Modern video action recognition is dominated by transformer archi-          system is the computer-vision pipeline of Al-Theiabat and Aljar-
tectures that lift the Vision Transformer [15] to the spatio-temporal       rah [1]. Their system works on 25 manually curated tackle clips
domain, including TimeSformer [5], Video Swin [32], ViViT [2], and          (12 Foul, 13 Dive) and proceeds in five stages: manual mouse-
MViT [16]. Prior to the transformer era, two-stream networks [39]           bounded selection of the falling player, Shi–Tomasi corner-point
processed RGB frames and optical flow in parallel, and 3D con-              extraction on that player, optical-flow tracking with the Kanade–
volutional architectures such as C3D [43] and I3D [8] established           Lucas–Tomasi method augmented by pyramid levels and forward–
the inflation paradigm for transferring 2D ImageNet weights to              backward error filtering, computation of two hand-engineered fea-
volumetric video features. Self-supervised pre-training has proved          tures (average and maximum vertical velocity of the player centre
particularly effective in the data-scarce regime: the masked autoen-        of mass), and classification with a Weka NBTree on those two fea-
coder paradigm [19] was extended to video by VideoMAE [42],                 tures under 10-fold cross-validation, reaching 84% accuracy. Their
which masks a high fraction of 3D tubelets and reconstructs them,           reported confusion matrix is asymmetric: all 13 Dive samples are
learning representations that transfer well to small downstream             classified correctly, but 4 of 12 Foul samples are mis-classified as
datasets; VideoMAE V2 [46] subsequently scales this approach with           Dive — the same Foul-recall deficit that content-blind sampling ex-
dual masking. Subsequent extensions such as EVEREST [26] have               hibits on contact-driven actions (Sec. 5.4). Related single-view work
shown that masked video autoencoders can be made markedly                   has explored two-stream deep classifiers on broadcast clips [37],
more efficient by discarding uninformative spatio-temporal cubes            skeleton-based dive detection using OpenPose features and bidi-
during pre-training, but our small-scale fine-tuning regime does not        rectional LSTMs [3, 7], transformer-based dive detection on pro-
require this optimisation. Because our task has only 400 training           prietary clip sets [35], and tracking-data-driven simulation classi-
clips, we adopt VideoMAE-Base pre-trained on Kinetics-400 [29]              fiers [6]; complementary biomechanical studies have characterised
as the backbone.                                                            the kinematic differences between genuine and simulated falls [48].
                                                                        2

Our work differs from these prior single-view efforts in four re-             Table 1: The ten per-frame signals comprising Eq. 1 and their
spects. First, the dataset is approximately 24× larger than [1] and           weights. The first four (dominant) signals carry 0.67 of the
is documented in a single-view setting where their dataset is not             total weight; the remaining six carry 0.33.
publicly released. Second, the pipeline is end-to-end automated:
no per-clip mouse interaction is required, because YOLO detec-                  𝑘   Signal 𝑥b𝑓(𝑘 )                                           𝑤𝑘
tion drives both temporal and spatial pre-processing. Third, the
classifier is a modern self-supervised video backbone (VideoMAE-                1   𝑣 𝑓 : holder–opponent approach velocity
                                                                                    b                                                        0.22
Base, fine-tuned), rather than a two-feature NBTree. Fourth, beyond             2   ℓb𝑓 : leg-region IoU between two closest players         0.18
end-to-end accuracy, we evaluate the two front-end blocks against               3   𝜙b𝑓 : fall onset (drop in height/width ratio)            0.15
human annotation. These differences are scale and methodology                   4    |Δ𝜙b𝑓 | : ratio velocity                                0.12
rather than novelty in problem framing; [1] was the first to state
the problem in computer-vision terms.                                          5    inverse holder–opponent distance (proximity)             0.10
                                                                               6    body-IoU between holder and nearest opponent             0.08
                                                                               7    holder-bbox area frame-to-frame change (size drop)       0.07
2.5    Single-View Broadcast Football Video                                    8    ball-bbox displacement frame-to-frame                    0.05
A separate body of work targets single-view broadcast footage but              9    inverse referee–players distance (referee approach)      0.02
focuses on different tasks. SoccerNet [18] and its successors [13]             10   frame-level mean pixel motion                            0.01
treat the problem as action spotting; other single-view work ad-
dresses ball detection, player localisation, event captioning, head-                Total                                                    1.00
impact recognition [30], and rule-specific decisions such as offside
calls from a single broadcast camera [14]. Efficient video action
recognition tailored to football [24] has further confirmed the suit-         layer with two outputs and fine-tune the entire backbone with a
ability of masked-autoencoder backbones for short football action             layer-wise learning-rate decay of 0.75 [4].
clips. A complementary line of recent work scales soccer video un-
derstanding to a corpus of 1,988 full matches with a visual-language
                                                                              3.3    Temporal Sampling Strategies
foundation model [36]; that release is again designed for general-            Four samplers are compared, each returning 𝑇 =16 frame indices:
purpose tasks (event classification, commentary generation, multi-                 • Uniform. Evenly spaced indices in [0, 𝐹 − 1].
view foul recognition) rather than a single-view binary Foul-vs-Dive               • Random. Indices drawn uniformly without replacement
split.                                                                               from [0, 𝐹 − 1] at each epoch.
                                                                                   • Random window. A random contiguous sub-clip of length
2.6    Detection-Driven Pre-processing                                               𝑇 ′ > 𝑇 is drawn, and 𝑇 uniformly-spaced indices are taken
                                                                                     inside it.
The use of an off-the-shelf detector to drive video pre-processing                 • Contact-aware (proposed). Detailed below.
is common in action localisation and in fine-grained sports ana-
                                                                                The contact-aware sampler runs a YOLO ball-and-player tracker
lytics. Our use of YOLO [38], in the YOLOv8 incarnation [28], as
                                                                              on each frame and computes ten per-frame signals (Table 1), all
a temporal- and-spatial guide for VideoMAE follows this lineage;
                                                                              min–max normalised within the clip. A combined score
the detector affects only the input pipeline and does not require
                                                                                                              10
modifying the backbone. Related work on player and ball detection                                             ∑︁
in broadcast football [44, 45] demonstrates the practical reliability                                  𝑠𝑓 =         𝑤𝑘 𝑥b𝑓(𝑘 )                    (1)
                                                                                                              𝑘=1
of such detectors as a front-end to downstream recognition.
                                                                              is calculated with the weights of Table 1; the hat indicates per-clip
                                                                              normalisation. The series 𝑠 𝑓 is filtered with a moving average of
3 Method                                                                      width 𝑤=3 frames so that a single detection spike cannot dominate
3.1 Problem Statement                                                         the estimate of contact.
We address Foul-vs-Dive recognition in the single-view setting.                   Approach-window guard. The estimated contact instant is taken
Given a video clip 𝑉 ∈ R𝐹 ×𝐻 ×𝑊 ×3 , where 𝐹 is the number of                 from the maximum of 𝑠˜ subject to an approach-window guard: a
frames and 𝐻 ×𝑊 is its resolution, we want to predict a binary                candidate frame 𝑓 ★ is accepted only if at least three frames of
label 𝑦 ∈ {Dive, Foul}. In our setting 𝐻 =720, 𝑊 =1280, the frame             monotonic inter-player closing motion can be observed within the
rate is 25 fps, and the clip length is fixed at 5 s, giving 𝐹 ≈125. The       previous 6-frame guard window; otherwise the next-best candidate
downstream model requires 𝑇 =16 frames at 224×224.                            is tried. If no candidate meets the guard, the system falls back to
                                                                              the raw arg max.
3.2    Backbone                                                                  Frame layout. The𝑇 =16 frames are laid out asymmetrically around
We take pre-trained weights from VideoMAE-Base [42] (the ViT-                 𝑓 ★ — nine before the contact frame, the contact frame itself, and
Base configuration with 16×16 patches and 224×224 input), which               six after, at stride 𝜏=3, covering ≈ 1.8 s. The asymmetric layout
is trained on Kinetics-400 [29]. It has 86,228,738 parameters, pro-           was chosen over a symmetric 8+8 layout because the approach
cesses 𝑇 =16 frames with a tubelet size of 2, and produces a 768-             phase (closing velocity, intent indicators, body positioning) is more
dimensional feature. We swap out the classifier head for a linear             discriminative for the foul/dive distinction than the aftermath (the
                                                                          3

Algorithm 1 Contact-aware temporal sampling and priority crop.                        4 Experimental Setup
Require: clip frames 𝑉 ∈ R𝐹 ×𝐻 ×𝑊 ×3 , target 𝑇                                       4.1 Dataset
               −1 ← YOLO(𝑉 )
  1: {𝐵 𝑓 } 𝐹𝑓 =0                                    // per-frame detections             Composition. We build a balanced single-view Foul/Dive dataset
             b𝑓(𝑘 ) for 𝑘 = 1, . . . , 10 from 𝐵 𝑓
  2: compute 𝑥                                                                        containing 600 broadcast football clips, each 5 s long at 1280×720
  3: compute 𝑠 𝑓 via Eq. 1                                                            and 25 fps, split 400/100/100 for train/val/test with class balance
  4: 𝑠˜ ← MovingAvg(𝑠, 𝑤=3)                                                           enforced in every split. Files are stored in separate class directories
  5: 𝑓 ★ ← first element of argsort(−˜𝑠) satisfying approach-window                   (one for foul clips and one for dive clips); no frame-level annotations
     guard                                                                            are required at training time. The same numeric clip identifier may
  6: I ← {𝑓 ★ −9𝜏, . . . , 𝑓 ★, . . . , 𝑓 ★ +6𝜏 }                                     appear under both class directories and refers to two different clips
  7: 𝑐 ← Gaussian-weighted priority centre over I                                     disambiguated by the parent folder.
  8: C ← square crop on 𝑐, resize-256 then centre-crop-224
                                                                                        Sources. Foul clips were extracted from the SoccerNet-v2 spot-
  9: return 𝑉 [𝑓 ] [C]
                              𝑓 ∈I                                                    ting annotations [13], using the labelled foul timestamps to obtain
                                                                                      5 s broadcast segments. Dive clips required manual curation be-
fall, the referee reaction), which is visually similar across the two                 cause no public single-view Dive corpus exists. Candidate dive
classes [48].                                                                         moments were identified using the catalogue of curated dive in-
                                                                                      cidents published by the Stop Diving initiative [40], which lists
                                                                                      the broadcasters, matches, and approximate timestamps of notable
3.4     Adaptive Crop                                                                 documented dives; the corresponding full-broadcast footage was
The same detector drives a priority crop of size 224×224. For the 𝑇                   then trimmed to 5-second windows of the live feed around each
selected frames a per-frame weight is computed as the product of a                    referenced timestamp, with the contact instant manually verified
Gaussian decay around 𝑓 ★ and the combined signal 𝑠˜𝑓 , with anchor                   by the authors. Using Stop Diving only as a source of timestamps
priorities 𝑤 ball =3.0, 𝑤 holder =2.5, 𝑤 opp =2.0, 𝑤 fall =1.8, 𝑤 leg =1.5. The       (not a source of frames) keeps the dive distribution consistent with
weighted centroid 𝑐 specifies the centre of a square crop whose                       the broadcast-feed visual conditions of the SoccerNet foul clips.
side is the tightest box covering the top-60% weighted evidence,
clamped to [180, 380] pixels at decode resolution (360×640, scaling                       Scale framing. This is a small-scale, proof-of-concept dataset and
to [360, 760] pixels at native 1280×720). The square crop is then                     we make no other claims. It is two orders of magnitude smaller
resized to 256×256 and centre-cropped to 224×224, matching the                        than SoccerNet-MVFouls, with a total of 50 minutes of footage. It
ImageNet/Kinetics pre-processing recipe used during VideoMAE                          is, however, approximately 24× larger than the 25-clip dataset of
pre-training. Referees are excluded from anchor selection using a                     Al-Theiabat and Aljarrah [1], which to our knowledge is the only
jersey-colour KMeans team assigner. If all anchors are absent from                    previous single-view Foul/Dive corpus reported in the computer-
a clip (< 2% of cases), the crop falls back to the frame centre.                      vision literature, and whose clips are not publicly released. We aim
                                                                                      to enable the first large-enough single-view Foul/Dive study to
                                                                                      support modern fine-tuning protocols.
3.5     Why Detection-Driven?
                                                                                      4.2    Implementation Details
An important question is whether the detection-driven adaptive
crop is necessary, or if a fixed centre crop is sufficient. Both branches             We use the VideoMAE-Base model pre-trained on Kinetics-400 [29]
share the contact-aware sampler, the same 𝑇 =16 frames, and the                       with𝑇 =16, tubelet size 2, and input resolution 224×224. AdamW [33]
same resize-256/centre-crop-224 tail; only the centroid differs. The                  with peak learning rate 5×10−5 , minimum 10−6 , two-epoch linear
centre crop takes a fixed 760×760-pixel square at (𝑊 /2, 𝐻 /2).                       warm-up from 10−5 , and a cosine schedule over 30 epochs. Layer-
   Figure 2 shows the comparison. Broadcast frames are composed                       wise LR decay 0.75 [4], weight decay 0.1, drop-path 0.2 [23]. Aug-
for narrative rather than for classification, so the action is typically              mentation: RandAugment [12] (magnitude 7, 4 operations per im-
displaced from the geometric centre. On this clip the centre crop                     age, magnitude standard deviation 0.5, increasing severity), Mixup [50]
captures grass and one off-action player while the foul-causing pair                  with 𝛼=0.4, and label smoothing 0.1 [41]. Batch size 4. Early stop-
is clipped at the frame edge; the adaptive crop places those actors                   ping is triggered if no validation improvement is seen after 4 consec-
at the centre of the 224×224 input. The quality of the adaptive crop                  utive epochs. Video decoding uses Decord [9] for efficient random-
is evaluated separately against author annotations in Sec. 5.3.                       access frame access.

                                                                                         Why 𝑇 =16. A 16-frame window at stride 𝜏=3 covers ≈ 1.8 s,
                                                                                      matching the timescale over which a foul/dive sequence unfolds:
3.6     Training Framework                                                            approach (≈ 0.5 s), contact (≈ 0.04 s), and reaction (≈ 0.5 s). At
The pipeline is built around a hierarchical YAML configuration: a                     𝑇 =8 the window shrinks to ≈ 0.9 s, truncating the approach phase
single base configuration file contains shared defaults, with the four                that the contact-aware sampler is specifically designed to capture
sampler-specific files only overriding the sampling-mode setting.                     (Sec. 3.3). At 𝑇 =32 the window expands to ≈ 3.6 s, exceeding the
Each run produces a metadata record, a resolved configuration, the                    discriminative interval and effectively reverting toward uniform-
per-epoch JSON log, the best checkpoint, and a run summary file,                      style sampling. 𝑇 =16 is also the configuration in which VideoMAE-
so the four modes are reproducible in one command per mode.                           Base is pre-trained on Kinetics-400, so this choice preserves the
                                                                                  4

Figure 1: Per-frame saliency signals on a representative Foul (left) and Dive (right) clip. Plotted: b
                                                                                                     𝑣 𝑓 , ℓb𝑓 , |Δ𝜙b𝑓 |, and the smoothed
combined score 𝑠˜𝑓 (bold). Shaded region: the 𝑇 =16-frame window centred on 𝑓 .  ★



                                                                              headline final result. We report Top-1 accuracy as the primary
                                                                              metric and macro-F1 as the class-balanced complement.

                                                                              4.5    Per-Component Qualitative Evaluation
                                                                              End-to-end accuracy alone cannot reveal whether the two front-end
                                                                              components — the frame selector and the adaptive crop — are be-
                                                                              having as designed. We therefore add two qualitative comparisons
Figure 2: Adaptive vs. fixed-centre crop on a representative                  against human-annotated ground truth.
contact frame. Left: both regions on the full frame (green:
                                                                                  Frame-selector annotation. 20 clips were drawn from the dataset
adaptive, cyan: centre). Middle/right: the resulting 224×224
                                                                              (10 Foul, 10 Dive). The annotator (the first author) watched each clip
crops.
                                                                              at the native 1280×720 resolution and scrubbed through it frame-by-
temporal patch grid and avoids reinitialising the temporal positional         frame in a video player to mark the contact instant. An important
embedding. Higher values of 𝑇 were not ablated under our compute              semantic distinction was made: in football, players make incidental
budget.                                                                       physical contact constantly — run-up jostling, shoulder-to-shoulder
   All four samplers are trained under seed 42 as the primary exper-          play, leg brushes — and not all contact is foul-causing [27]. The
imental protocol. For the two best-performing samplers (contact-              annotator therefore marked the contact event most directly causing
aware and uniform) we additionally re-train under seeds 7 and 123             the foul outcome (in Foul clips) or the onset of the simulated fall
to verify reproducibility of the seed-42 result; these are not separate       (in Dive clips), ignoring earlier incidental contacts. We compare
                                                                              this human-marked frame to the contact frame 𝑓pred    ★ returned by
experimental conditions but a seed-stability check (Sec. 5.7).
                                                                              the frame selector, which has no such semantic notion and simply
4.3    Hardware                                                               maximises the smoothed saliency 𝑠˜𝑓 .
All experiments, including the primary seed-42 runs and the repro-
                                                                                  Adaptive-crop annotation. For the same 20 clips, three of the
ducibility runs under seeds 7 and 123 (Sec. 5.7), are performed on a
                                                                              authors (the three student authors) independently drew a square
single NVIDIA T4 GPU (16,GB) on Google Colab Pro with 25,GB of
                                                                              axis-aligned bounding box around the offence region on the human-
system RAM. The training pipeline remains consistent across all
                                                                              marked contact frame at native 1280×720 resolution, excluding ref-
runs, with the data-loader worker count set to zero (single-process
                                                                              erees, using the Pixlab Annotate web tool (https://annotate.pixlab.
loading) to ensure stable execution within the Colab environment.
                                                                              io/). Each annotator submitted their annotations without consulting
4.4    Evaluation Protocol                                                    the others. For each clip, the element-wise mean of the three boxes
                                                                              is taken as the consensus reference, and the model’s adaptive crop
The validation split is used exclusively for model selection (per-            Cpred is compared against it via intersection-over-union (Eq. 3). Per-
run early stopping and best-epoch checkpointing). The 100-clip                annotator and inter-annotator IoUs are also computed and reported
test split is held out from selection and is touched only once per            below as context.
sampler at the end of training, when each run’s best validation
checkpoint is evaluated on it to obtain per-class precision, recall,             Honest framing. The frame-selector evaluation was conducted
and F1. Validation accuracies (Sec. 5, Table 2) appear in the paper           by one author; the adaptive-crop evaluation was conducted by three
for training-dynamics figures and for the multi-seed reproducibility          of the authors independently to give an inter-annotator ceiling and
check (Sec. 5.7); the test-set per-class numbers (Table 3) are the            a consensus target. Both evaluations are at a focused small-scale
                                                                          5

                                            Figure 3: Overview of the contact-aware pipeline.

                                                                             Table 2: Validation-set ablation (100 clips, 50 Foul / 50 Dive),
                                                                             seed 42, identical hyper-parameters across runs. Used for
                                                                             model selection (early stopping and best-epoch checkpoint-
                                                                             ing). Test-set numbers — with per-class precision, recall, and
                                                                             F1 for all four samplers — are reported separately in Table 3.

                                                                                   Sampler               Best Best Best Final Ep.
                                                                                                         Acc Ep. Loss Acc
                                                                                   Cont.-Aware (prop.)   95%    6    0.21   95%   10
    Figure 4: Representative single-view broadcast clips.                          Uniform               88%    7    0.40   86%   11
                                                                                   Rand. Window          87%    2    0.37   80%    6
level, and we acknowledge the in-team annotation as a limitation in                Random                86%    5    0.36   84%    9
Sec. 6.4. The purpose of these evaluations is diagnostic — to show
what each of the two front-end blocks does well and where each
one fails, in concrete cases the reader can inspect — not to establish
a benchmark or a statistically certified claim.

5 Results
5.1 End-to-End Comparison
Table 2 reports the validation-set ablation under seed 42. The
contact-aware sampler achieves the highest best-epoch accuracy,
and its final-epoch accuracy matches its best, indicating stable con-
vergence; the three baselines exhibit volatile trajectories whose
final accuracy falls below their best epoch.
   Table 3 reports the test-set evaluation, the headline final result.
Test predictions for all four samplers were generated in a single
end-to-end inference pass on each run’s best validation checkpoint,
                                                                             Figure 5: Test-set accuracy and per-class F1 across the four
allowing direct computation of per-class precision, recall, and F1.
                                                                             samplers (seed 42, 𝑛=100).
Figure 5 visualises the comparison. Two observations are worth
highlighting. First, the proposal-vs-baseline gap widens on the held-        gap is smallest for the contact-aware sampler (9 pp) and random-
out test data: the contact-aware sampler reaches 86.0% accuracy              window (8 pp), and largest for uniform (14 pp), suggesting that
and 0.860 macro-F1, against 74.0% and 0.740 for uniform, a 12 pp             content-driven sampling not only improves accuracy but reduces
gap (cf. 7 pp on validation). Second, the val-to-test generalisation         over-fitting to the model-selection split.
                                                                         6

Table 3: Test-set per-class precision, recall, and F1 across the four samplers, seed 42, on the held-out 100-clip test split (50 Dive
/ 50 Foul). Best macro-F1 in bold. These are the final results; the validation accuracies in Table 2 were used only for model
selection.


                       Sampler                    Acc      F1Dive    PDive    RDive   F1Foul   PFoul    RFoul      Macro-F1
                       Uniform                   74.0%     0.745     0.731    0.760   0.735    0.750    0.720       0.740
                       Random                    75.0%     0.713     0.838    0.620   0.779    0.698    0.880       0.746
                       Random Window             79.0%     0.769     0.854    0.700   0.807    0.746    0.880       0.788
                       Contact-Aware (prop.)     86.0%     0.863     0.846    0.880   0.857    0.875    0.840       0.860


5.2    Frame Selector vs. Human Annotation                                    Table 4: Frame-selector evaluation on 20 hand-annotated
                                                                              clips (10 Foul, 10 Dive). Frame indices are absolute clip-
   Annotation protocol. We drew 20 clips from the dataset (10 Foul,
                                                                              frame indices. TE is in frames at 25 fps. “In window” in-
10 Dive) and one author hand-annotated the contact instant on
                                                                              dicates whether the human-annotated frame lies inside
each one. An important distinction was made during annotation:
                                                                              the model’s 16-frame window centred at 𝑓pred★  (i.e. inside
in football, players make incidental physical contact constantly —
shoulder-to-shoulder bumps, run-up jostling, leg-on-leg in normal             [ 𝑓pred − 27, 𝑓pred + 18 ]).
                                                                                 ★           ★

play — and not all contact is foul-causing [27]. The human annotator
therefore marked the contact event most directly causing the foul                        Clip ID Class 𝑓gt★ 𝑓pred
                                                                                                             ★    TE In win.
or dive outcome, ignoring earlier incidental contacts. The contact-
aware sampler, by contrast, has no semantic notion of “the foul-                         Foul-1      Foul     73    91      18     ✓
causing contact” — the frame selector simply maximises 𝑠˜𝑓 from                          Foul-2      Foul     69    60      9      ✓
Eq. 1 over the entire clip. This asymmetry is important context for                      Foul-3      Foul     66    48      18     ✓
interpreting the temporal-error distribution below.                                      Foul-4      Foul     76    84       8     ✓
   We measure the per-clip temporal error                                                Foul-5      Foul     66    78      12     ✓
          ★         ★
                                                                                         Foul-6      Foul     75    93      18     ✓
   TE𝑖 = 𝑓pred,𝑖 − 𝑓gt,𝑖    (frames at 25 fps; 1 frame=40 ms).      (2)                  Foul-7      Foul     46    22      24     —
                                                                                         Foul-8      Foul     72    90      18     ✓
   Frame layout matters. Recall from Sec. 3.3 that the contact-aware
sampler selects the 𝑇 =16 frames asymmetrically around 𝑓pred   ★ : 9                     Foul-9      Foul     73    91      18     ✓
                                                                                         Foul-10     Foul     75    62      13     ✓
frames before, the contact frame, and 6 after, at stride 𝜏=3. The
effective receptive field covers [ 𝑓pred
                                    ★ − 27, 𝑓 ★ + 18 ] frames. The
                                              pred                                       Dive-1      Dive     15    15       0     ✓
right metric for whether the sampler succeeds at its job is therefore                    Dive-2      Dive     73    63      10     ✓
               ★ matches the human-annotated frame exactly, but
not whether 𝑓pred                                                                        Dive-3      Dive     77    92      15     ✓
           ★
whether 𝑓gt falls inside this window so that the classifier sees the                     Dive-4      Dive     78    78       0     ✓
contact event.                                                                           Dive-5      Dive     70    73       3     ✓
                                                                                         Dive-6      Dive     74    65       9     ✓
  Results. Table 4 reports the per-clip comparison.                                      Dive-7      Dive     76    76       0     ✓
                                                                                         Dive-8      Dive      9    27      18     ✓
   The headline result: window coverage is 19/20. In 19 of 20 clips the
human-annotated contact frame lies inside the 16-frame window                            Dive-9      Dive     38    38       0     ✓
the contact-aware sampler selects. This is the metric that matters for                   Dive-10     Dive     62    68       6     ✓
downstream classification: whether or not 𝑓pred★ exactly equals 𝑓 ★ ,
                                                                     gt
the asymmetric 9+1+6 frame layout at stride 3 reaches 27 frames
into the past and 18 into the future, which is wide enough to en-             Table 5: Summary statistics across the 20 annotated clips,
velope the contact event in almost every clip. Only Foul-7 (TE=24)            split by class. Median is more representative than mean here
falls outside the window.                                                     because the distribution is bimodal — Dive clips concentrate
                                                                              at low TE while Foul clips spread across the contact event.
   The Foul/Dive asymmetry. The mean and median TE are notice-
ably higher for Foul clips (median 18 frames) than for Dive clips                Subset                Mean TE        Median TE        Max TE
(median 4.5 frames). This is consistent with the structural difference
between the two classes:                                                         All clips (𝑛=20)           10.8            11.0         24
                                                                                 Foul clips (𝑛=10)          15.6            18.0         24
      • A Dive clip typically contains one unambiguous salient                   Dive clips (𝑛=10)           6.1             4.5         18
        event — the onset of the simulated fall — because by defini-
        tion there is no real foul-causing contact [48]. The smoothed                 model converge on the same instant. Six of the ten Dive
        combined score 𝑠˜𝑓 is nearly unimodal and both human and                      clips have TE ≤ 3 frames; four are exact matches.
                                                                          7

      • A Foul clip typically contains multiple contact events: the              Table 6: Inter-annotator IoU on the 20-clip adaptive-crop
        run-up jostling, shoulder-to-shoulder contact, the foul-causing          evaluation set, three subsets. Pairs refers to all three pairwise
        contact itself, and the subsequent fall. All of these produce            combinations per clip. The third row is the strictest estimate
        peaks in 𝑠˜𝑓 . The human annotator semantically picks the                because it excludes clips where annotators produced identical
        foul-causing contact; the algorithm picks the strongest sig-             coordinates.
        nal peak, which may correspond to a different contact in
        the same event chain. Hence the wider TE distribution on                   Subset                           Clips Pairs Mean±𝜎 IoU
        Foul clips.
                                                                                   All clips                          20      60     0.965 ± 0.062
   This asymmetry is a known limitation of any heuristic contact
detector that lacks semantic understanding of intent. It does not,                 Clips with any disagreement        13      39     0.946 ± 0.071
however, prevent the classifier from succeeding: as long as the foul-              All-pair disagreement (strict)      7      21     0.934 ± 0.065
causing contact is inside the 16-frame window (which holds for 9
of the 10 Foul clips here), the backbone sees enough of the event to
                                                                                 Table 7: Adaptive-crop evaluation summary. Model crop vs
make the binary decision.
                                                                                 averaged random people box across 20 clips. Per-annotator
   Failure case. The single out-of-window clip is Foul-7 (𝑓gt★=46,               IoUs are nearly identical (mean 0.369, 0.366, 0.365 for the
𝑓pred =22, TE=24). Inspection shows that an early run-up collision
 ★                                                                               three annotators respectively), consistent with the high inter-
between two players produces a sharper saliency peak than the later              annotator agreement reported in Table 6.
foul-causing contact, attracting the arg max even after smoothing
and the approach-window guard. This is the second failure mode                        Quantity                                        Value
we identified during pipeline development: double-event clips where
a non-foul collision precedes the foul-causing one. The first failure                 Mean model-vs-random people IoU    0.369 ± 0.207
mode — YOLO detection drop-out during fast pans — did not occur                       Median model-vs-random people IoU      0.312
in this 20-clip sample.                                                               Maximum model-vs-random people IoU     0.793
                                                                                      Minimum model-vs-random people IoU     0.112
5.3    Adaptive Crop vs. Human Annotations
                                                                                      Alignment band counts (𝑛=20):
For the 20 clips already used in the frame-selector evaluation (Sec. 5.2),
                                                                                        High (IoU≥0.7)                                   3
three random people independently drew a square axis-aligned
ground-truth box around the offence region on the human-annotated                       Moderate (0.5≤IoU<0.7)                           2
contact frame, at native 1280×720 resolution. For each clip the                         Poor (IoU<0.5)                                  15
element-wise mean of the three boxes is taken as the consensus
                                                                                 peak IoU 0.793 and minimum 0.112. The distribution is bimodal: 3
reference, and the model’s adaptive crop Cpred is compared against
                                                                                 clips reach High alignment (IoU≥0.7), 2 Moderate, and 15 Poor. The
it using intersection-over-union:
                                                                                 gap between the model and the human ceiling (≈ 0.93) is substantial,
                                  |Cpred ∩ Cgt |                                 and we discuss its dominant cause below.
                         IoU =                   .                    (3)
                                  |Cpred ∪ Cgt |
                                                                                    Failure mode. The dominant failure mode of the adaptive crop
We adopt three operating bands: High (IoU≥0.7, the crop is cor-                  is YOLO detection drop-out [44, 45]. The pipeline composes ball,
rectly anchored on the offence); Moderate (0.5≤IoU<0.7, the of-                  holder, opponent, fall, and leg-overlap anchors into a priority cen-
fence is captured but the box is offset); and Poor (IoU<0.5, the box             troid (Sec. 3.4); when any of the three primary anchors (ball, holder,
misses a key actor).                                                             opponent) is missing on the contact frame, the centroid is pulled
   Inter-annotator agreement. Table 6 reports inter-annotator IoU                by whichever anchors remain, producing a lateral shift that clips
statistics on the 20-clip set under three increasingly strict definitions.       part of the offence. Inspection of the 15 Poor-band clips shows ball
Across all 20 clips and 60 pairwise IoUs, mean inter-annotator                   drop-out (small object, fast pans) as the dominant cause. This is the
agreement is 0.965 ± 0.062. This figure is partially inflated by 7 clips         same root cause as the single out-of-window frame-selector failure
on which all three annotators produced byte-identical coordinates,               (Sec. 5.2): both stem from YOLO detection reliability on small /
consistent with the Pixlab tool snapping to detected bounding boxes.             fast-moving targets, and replacing YOLO with a more robust ball-
Restricted to the 13 clips on which at least one pair of annotators              and-player tracker is the most direct target for future improvement
disagrees, mean agreement is 0.946 ± 0.071 (𝑛=39 pairs); restricted              (Sec. 6.4).
further to the 7 clips on which all three pairwise annotations differ
                                                                                    What this tells us. The result is honest rather than flattering. At
(the strictest independent-agreement estimate), mean agreement is
                                                                                 the current pipeline stage, and with the current YOLO detector,
0.934 ± 0.065 (𝑛=21 pairs). We treat ≈ 0.93 as the realistic human
                                                                                 the adaptive crop attains High alignment with author annotations
ceiling for this task.
                                                                                 only when all three primary anchors are detected reliably; on the
   Model vs averaged annotator box. Table 7 reports the model’s                  majority of clips it falls in the Poor band. Two things qualify this.
adaptive crop versus the averaged random people box across 20                    First, the binary-classification accuracy result (Table 3: 86% test,
clips, and Fig. 6 shows representative best, average, and worst cases.           0.860 macro-F1) is attained despite the imperfect crop, indicating
Mean model-vs-authors IoU is 0.369 ± 0.207 over 𝑛=20 clips, with                 that the classifier tolerates moderate spatial misalignment as long
                                                                             8

Figure 6: Adaptive-crop qualitative cases at the human-annotated contact frame. Green solid: averaged author box (element-wise
mean of three independent annotations); red dashed: predicted crop from the adaptive crop module.




                                                                             Figure 8: Validation accuracy (left) and loss (right) for all four
                                                                             samplers, seed 42.
Figure 7: Test-set confusion matrix of the contact-aware sam-
pler (seed 42, 100 held-out clips). Macro-F1=0.860.                          to 0.196 at epoch 9 (best 0.206 at epoch 6). The three baselines
                                                                             converge more slowly and are more volatile.
as the offence is partially in-frame — which is consistent with the
contact-aware sampler’s window-coverage result of 19/20. Second,
the failure mode is single-sourced (YOLO anchor drop-out), which             5.6    Qualitative Frame Selection vs. Uniform
makes it a concrete target for a future-work step rather than a              Figure 9 contrasts the frames selected by uniform sampling and
fundamental limitation of the contact-aware design.                          by the contact-aware sampler on a representative Dive clip. Uni-
                                                                             form sampling spreads its 𝑇 =16 frames across 𝐹 ≈125 at stride ≈8;
5.4    Per-Class Behaviour                                                   the contact-aware sampler concentrates them inside an ≈ 1.8 s
Figure 7 shows the test-set confusion matrix of the contact-aware            window centred on 𝑓 ★=66, so every selected frame lies inside the
sampler. Per-class performance is near-symmetric on the held-out             discriminative segment.
split: Dive precision/recall = 0.846/0.880, Foul precision/recall
= 0.875/0.840, macro-F1 = 0.860. Looking across all four sam-                5.7    Reproducibility and Seed Stability
plers in Table 3, only the contact-aware sampler achieves balanced
Foul precision and recall (both ≥0.84); the three content-blind              The primary experimental protocol (Sec. 4) fixes the random seed
baselines exhibit asymmetric per-class behaviour — e.g. Random               at 42. To verify that the seed-42 ranking is not a consequence of
reaches 𝑅Foul =0.88 but only 𝑅Dive =0.62, indicating it over-predicts        a fortunate initialisation, we re-train the proposed contact-aware
Foul on ambiguous clips. This asymmetric Foul-vs-Dive bias is the            sampler and the strongest baseline (uniform) under two additional
characteristic failure mode of content-blind processing on contact-          seeds {7, 123}, keeping every other aspect of the training recipe
driven actions, and the same effect is visible in the earlier optical-       identical. Random and random-window are not re-trained because
flow baseline of Al-Theiabat and Aljarrah [1], where all four mis-           the purpose of this check is to validate the proposal against the
classifications were Foul predicted as Dive. The contact-aware sam-          strongest baseline, not to re-rank the weaker baselines that already
pler corrects this asymmetry.                                                lose under the primary protocol.
                                                                                Table 8 reports the best-epoch validation accuracy under each
                                                                             seed. Three observations support the seed-42 conclusion:
5.5    Convergence and Stability
Figure 8 shows the validation accuracy and loss curves under seed                  • Within-sampler variance is small relative to the between-
42, used for model selection. The contact-aware sampler reaches                      sampler gap. The standard deviation across the three
92% by epoch 2 and 95% at epoch 6 and stabilises without oscillation;                seeds is 𝜎CA =2.1 pp and 𝜎Uniform =2.9 pp, both well below
its validation loss decreases monotonically from 0.677 at epoch 0                    the 8.0 pp mean gap.
                                                                         9

          Figure 9: Frame indices selected by uniform (top) and contact-aware (bottom) on the same Dive clip (𝐹 ≈125).

Table 8: Seed-stability check for the proposed sampler and                     has only a 𝑇 /𝐹 ≈ 13% chance of placing any one of its 𝑇 =16 frames
its strongest baseline: best validation accuracy under three                   in the most informative half-second of a 5 s clip. By anchoring the
seeds. The primary experimental result (Table 2) uses seed 42;                 sampling window on a YOLO-derived contact estimate, the contact-
the additional seeds {7, 123} verify that the seed-42 ranking is               aware sampler systematically increases the probability that the
robust. † Training interrupted at epoch 8 before early stopping                model sees the moment that decides the label.
triggered; the value is the best validation accuracy at the                       The test-set evaluation reinforces this argument empirically.
saved checkpoint (epoch 7).                                                    Whereas all four samplers see a drop from validation to test accu-
                                                                               racy — a normal consequence of using val for model selection — the
 Sampler                Seed 42 Seed 7 Seed 123              Mean±𝜎            magnitude of that drop differs. The contact-aware sampler loses
                                                                               9 pp (val 95% → test 86%), random-window loses 8 pp, but uniform
 Cont.-Aware (prop.)      95.0      96.0†       92.0        94.3 ± 2.1         loses 14 pp (val 88% → test 74%). Content-driven sampling appears
 Uniform                  88.0      88.0        83.0        86.3 ± 2.9         to over-fit to the validation split less than content-blind sampling,
 Per-seed gap (CA − Uniform):                               {7, 8, 9}          plausibly because the contact-anchored window is determined by
                                                                               the YOLO-driven signal rather than by training-data idiosyncrasies,
 Paired 𝑡-test:                                          𝑡=13.9, 𝑝=0.005
                                                                               leaving fewer degrees of freedom for the classifier to exploit.
     • The ranking is preserved on every seed. The per-seed                       The qualitative per-component evaluations (Sec. 5.2–5.3) make
       gap (CA − Uniform) is {7, 8, 9} pp, all of the same sign; the           this concrete. On the 20-clip annotated subset the asymmetric 16-
       worst contact-aware seed (92%, seed 123) still exceeds the              frame window selected by the sampler covers the human-annotated
       best uniform seed (88%, seeds 42 and 7) by 4 pp.                        contact frame in 19 of 20 cases, indicating that the sampler reliably
     • The improvement is statistically supported. A paired 𝑡-                 places the discriminative event inside the frames the classifier sees.
       test on the three per-seed gaps yields 𝑡=13.9 (𝑑 𝑓 =2, 𝑝=0.005),        The exact-frame agreement is tighter on Dive clips (median TE=4.5
       significant at 𝛼=0.01. We treat this as corroborative rather            frames, with 4/10 exact matches) than on Foul clips (median TE=18
       than definitive given the small seed count.                             frames), because Foul clips contain multiple contact events — run-up
                                                                               jostling, shoulder-to-shoulder contact, foul-causing contact — and
   These runs are reported strictly to validate reproducibility of the         the algorithm picks the strongest signal peak whereas the human
seed-42 result; they are not used to compute the per-class metrics,            picks the foul-causing peak semantically. This Foul/Dive asymme-
confusion matrix, or qualitative analyses elsewhere in the paper,              try is consistent with the nature of the two classes and is not a
which remain seed-42-only.                                                     malfunction. On the 20-clip three-annotator adaptive-crop compar-
                                                                               ison the model attains mean IoU=0.369 ± 0.207 against the averaged
6 Discussion                                                                   author box, against an inter-annotator ceiling of ≈ 0.93. Three clips
6.1 Why Contact-Awareness Matters                                              reach the High alignment band and 15 fall in the Poor band; inspec-
                                                                               tion traces the Poor-band behaviour to YOLO anchor drop-out —
The foul/dive distinction is a fine-grained action whose discrimina-
                                                                               the same root cause as the single out-of-window frame-selector
tive information lies almost entirely in a few hundred milliseconds
                                                                               failure — meaning the adaptive crop is bounded by the underlying
around the instant of contact [48]. Uniform sampling, while simple,
                                                                          10

detector rather than by the priority-centroid design itself. Figure 1          would need severity and intent labels [27]. These are explicit limi-
provides the mechanistic counterpart: the four detection-derived               tations, not hidden ones; they shape the realistic claims this paper
signals exhibit qualitatively different temporal profiles on Foul vs.          can make.
Dive clips, which is why the smoothed combined score 𝑠˜ produces
a cleanly contact-aligned 𝑓 ★ on most clips.                                   7    Conclusion and Future Work
                                                                               We presented a contact-aware temporal-sampling and spatial-cropping
6.2    Why Single-View Matters                                                 front-end for VideoMAE fine-tuning on the single-view foul-vs-
The contact-aware sampler can be read as a single-view substitute              dive recognition task. The contribution is engineering and pre-
for the contact disambiguation that multi-view pipelines obtain for            sentation, not architectural: a documented 600-clip single-view
free from a close-up replay angle. In a multi-view setup such as               dataset (approximately 24× larger than the only previous single-
SoccerNet-MVFouls, a close-up replay typically resolves the contact            view Foul/Dive corpus [1]), a reproducible end-to-end automated
moment by virtue of being aimed at the offence. In our single-view             pipeline, and a qualitative per-component evaluation that compares
setting no such auxiliary view is available, so the model itself must          predicted contact frames and predicted crops against human anno-
answer when and where. The sampler externalises both questions                 tation. On the held-out test split the contact-aware sampler attains
to a lightweight YOLO detector: when, by maximising 𝑠˜𝑓 ; where, by            86% accuracy and macro-F1=0.860 (vs. 74% and 0.740 for uniform,
anchoring the priority crop on the detected ball, holder, and falling          a 12 pp gap that is larger than the corresponding 7 pp validation-
player.                                                                        set gap and that holds across three random seeds, paired 𝑡=13.9,
                                                                               𝑝=0.005). On the 20-clip annotated subset the model’s asymmetric
                                                                               16-frame window covers the human-annotated contact frame in
6.3    Cost, Memory, and Trade-offs                                            19 of 20 cases, with Dive clips showing tight agreement and Foul
The contact-aware sampler is approximately 40% slower per train-               clips a wider spread caused by the multiple contact events typical
ing step than uniform on T4 hardware because it runs YOLO on                   of a foul sequence. On the 20-clip three-annotator adaptive-crop
every frame. Its dominant memory cost is holding the entire de-                comparison the model attains mean IoU=0.369 ± 0.207 against the
coded clip in CPU RAM (≈ 1.5 GB at 1280×720, 25 fps, 5 s), which               averaged author box (3/20 High, 2/20 Moderate, 15/20 Poor), with
forces single-process data loading on T4. At inference time the                the Poor-band behaviour traceable to YOLO anchor drop-out — the
sampler runs once per clip, so the amortised cost is small.                    same root cause as the single out-of-window frame-selector failure
                                                                               — making the failure mode diagnosable and a concrete target for
6.4    Limitations                                                             future improvement. Within the limitations of a focused small-scale
                                                                               study, the front-end blocks behave as designed and their failure
First, our YOLO detector inherits its failure modes (occlusion, mo-
                                                                               modes are diagnosable.
tion blur, low-contrast kit colours) [44, 45], and these account for
                                                                                   Natural extensions include: extending the multi-seed protocol to
the worst-case temporal-error and IoU outliers in Sec. 5.2–5.3; the
                                                                               all four samplers and a larger seed count; a larger annotated subset
same clip (Foul-7) is the worst case in both evaluations, and the
                                                                               with annotators external to the author team; replacing the YOLO
shared root cause is YOLO anchor drop-out. Second, the dataset is
                                                                               detector with a more robust ball-and-player tracker [44] to address
modest (600 clips) from professional broadcast footage; generali-
                                                                               the anchor drop-out failure mode identified above; a learned aggre-
sation to amateur or alternative-competition footage is not eval-
                                                                               gator to replace the hand-tuned signal weights; football-domain
uated. Third, the per-component evaluations remain small-scale
                                                                               self-supervised pre-training with VideoMAE V2 [46]; multi-class
. The adaptive-crop evaluation uses 20 clips and three indepen-
                                                                               extension to foul severity and intent [27]; and cross-domain evalu-
dent student annotators, all of whom are co-authors of this paper;
                                                                               ation on amateur footage.
annotators external to the author team, together with a larger an-
notated subset, would strengthen the certificates against shared
methodological biases. The current 20-clip set reaches the High                Acknowledgments
alignment band only on 3 clips; a larger subset would more pre-                The authors thank the Stop Diving initiative for maintaining the
cisely characterise how often the pipeline succeeds in absolute                publicly accessible catalogue of documented dive incidents that
terms versus how often it is bottlenecked by YOLO detection re-                supported the curation of the dive subset of the dataset [40].
liability. Fourth, the seed-stability check (Sec. 5.7) is restricted to
the proposed sampler and its strongest baseline at 𝑛=3 seeds; a                References
fully matched four-sampler × multi-seed factorial would tighten                 [1] Hamzah Al-Theiabat and Isaac Aljarrah. 2018. A Computer Vision System to
the ranking among the weaker baselines (though it would not                         Detect Diving Cases in Soccer. In Proceedings of the 4th International Conference
affect the central proposal-vs-uniform claim, which is already vali-                on Advanced Technologies for Signal and Image Processing (ATSIP). Sousse, Tunisia,
                                                                                    1–6.
dated under three seeds and a paired test). Fifth, we cannot directly           [2] Anurag Arnab, Mostafa Dehghani, Georg Heigold, Chen Sun, Mario Lučić, and
compare our test-set numbers to the 84% 10-fold cross-validation                    Cordelia Schmid. 2021. ViViT: A Video Vision Transformer. In Proceedings of the
                                                                                    IEEE/CVF International Conference on Computer Vision (ICCV). 6816–6826.
accuracy reported by Al-Theiabat and Aljarrah [1], because their                [3] Yang Bai et al. 2021. Skeleton-Based Dive Detection in Football Broadcast Video
25-clip dataset is not publicly released and their pipeline requires                Using Bidirectional LSTM. In Proceedings of the IEEE International Conference on
per-clip manual selection of the falling player. We can only compare                Acoustics, Speech and Signal Processing (ICASSP). 2255–2259.
                                                                                [4] Hangbo Bao, Li Dong, Songhao Piao, and Furu Wei. 2022. BEiT: BERT Pre-
protocols and per-class behaviour, as discussed in Sec. 5.4. Sixth,                 Training of Image Transformers. In International Conference on Learning Repre-
we evaluate only the binary case; a complete refereeing assistant                   sentations (ICLR).
                                                                          11

 [5] Gedas Bertasius, Heng Wang, and Lorenzo Torresani. 2021. Is Space-Time                    [29] Will Kay et al. 2017. The Kinetics Human Action Video Dataset. arXiv preprint
     Attention All You Need for Video Understanding?. In International Conference                   arXiv:1705.06950 (2017).
     on Machine Learning (ICML).                                                               [30] Mohsen Khosravi et al. 2022. Automated Soccer Head Impact Exposure Tracking
 [6] Lotte Bransen, Jan Van Haaren, and Michel van de Velden. 2019. Measuring                       Using Video and Deep Learning. Scientific Reports 12, 9520 (2022).
     Football Players’ On-the-Ball Contributions and Simulated Fall Detection Us-              [31] Bruno Korbar, Du Tran, and Lorenzo Torresani. 2019. SCSampler: Sampling
     ing TRACAB Tracking Data. In Proceedings of the MIT Sloan Sports Analytics                     Salient Clips from Video for Efficient Action Recognition. In Proceedings of the
     Conference.                                                                                    IEEE/CVF International Conference on Computer Vision (ICCV). 6232–6242.
 [7] Zhe Cao et al. 2021. OpenPose: Realtime Multi-Person 2D Pose Estimation                   [32] Ze Liu, Jia Ning, Yue Cao, Yixuan Wei, Zheng Zhang, Stephen Lin, and Han Hu.
     Using Part Affinity Fields. IEEE Transactions on Pattern Analysis and Machine                  2022. Video Swin Transformer. In Proceedings of the IEEE Conference on Computer
     Intelligence 43, 1 (2021), 172–186.                                                            Vision and Pattern Recognition (CVPR). 3192–3201.
 [8] João Carreira and Andrew Zisserman. 2017. Quo Vadis, Action Recognition? A                [33] Ilya Loshchilov and Frank Hutter. 2019. Decoupled Weight Decay Regularization.
     New Model and the Kinetics Dataset. In Proceedings of the IEEE Conference on                   In International Conference on Learning Representations (ICLR).
     Computer Vision and Pattern Recognition (CVPR). 6299–6308.                                [34] Yue Meng et al. 2020. AR-Net: Adaptive Frame Resolution for Efficient Ac-
 [9] Tianqi Chen et al. 2019. Decord: An Efficient Video Loader for Deep Learning                   tion Recognition. In Proceedings of the European Conference on Computer Vision
     with PyTorch/MXNet/numpy Interface. https://github.com/dmlc/decord.                            (ECCV). 86–104.
[10] Anthony Cioppa et al. 2020. A Context-Aware Loss Function for Action Spotting             [35] Aditya Naik, Bhaskar Panda, and Sudipta Roy. 2022. Detecting Diving in Football
     in Soccer Videos. In Proceedings of the IEEE/CVF Conference on Computer Vision                 Videos Using Video Transformers. In Proceedings of the International Conference
     and Pattern Recognition (CVPR). 13126–13136.                                                   on Pattern Recognition and Machine Intelligence (PReMI). 142–151.
[11] Anthony Cioppa et al. 2024. SoccerNet 2024 Challenges Results. arXiv preprint             [36] Jiayuan Rao, Haoning Wu, Hao Jiang, Yuxuan Zhang, Yifan Wang, and Weidi
     arXiv:2409.10587 (2024).                                                                       Xie. 2024. Towards Universal Soccer Video Understanding. arXiv preprint
[12] Ekin D. Cubuk, Barret Zoph, Jonathon Shlens, and Quoc V. Le. 2020. RandAug-                    arXiv:2412.01820 (2024).
     ment: Practical Automated Data Augmentation with a Reduced Search Space. In               [37] Jiayuan Rao, Han Xu, Weidi Xie, and Jiaming Jia. 2020. Foul or Dive? Using Deep
     Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition                  Learning to Detect Simulation in Association Football. In Proceedings of the IEEE
     Workshops (CVPRW). 702–703.                                                                    International Conference on Multimedia and Expo (ICME).
[13] Adrien Deliège et al. 2021. SoccerNet-v2: A Dataset and Benchmarks for Holistic           [38] Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali Farhadi. 2016. You
     Understanding of Broadcast Soccer Videos. In Proceedings of the IEEE Conference                Only Look Once: Unified, Real-Time Object Detection. In Proceedings of the IEEE
     on Computer Vision and Pattern Recognition Workshops (CVPRW). 4508–4519.                       Conference on Computer Vision and Pattern Recognition (CVPR). 779–788.
[14] Shrey Desai. 2024. Real-Time Offside Detection Using a Single Camera in Soccer.           [39] Karen Simonyan and Andrew Zisserman. 2014. Two-Stream Convolutional
     Technical Report. Rochester Institute of Technology, Department of Computer                    Networks for Action Recognition in Videos. In Advances in Neural Information
     Science.                                                                                       Processing Systems (NeurIPS). 568–576.
[15] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xi-              [40] Stop Diving. [n. d.]. All About Diving: A Catalogue of Documented Dive Incidents
     aohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg                     in Association Football. https://www.stopdiving.org/all-about-diving. Accessed
     Heigold, Sylvain Gelly, Jakob Uszkoreit, and Neil Houlsby. 2021. An Image is                   2026.
     Worth 16x16 Words: Transformers for Image Recognition at Scale. In International          [41] Christian Szegedy, Vincent Vanhoucke, Sergey Ioffe, Jonathon Shlens, and Zbig-
     Conference on Learning Representations (ICLR).                                                 niew Wojna. 2016. Rethinking the Inception Architecture for Computer Vision.
[16] Haoqi Fan, Bo Xiong, Karttikeya Mangalam, Yanghao Li, Zhicheng Yan, Jitendra                   In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition
     Malik, and Christoph Feichtenhofer. 2021. Multiscale Vision Transformers. In                   (CVPR). 2818–2826.
     Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV).           [42] Zhan Tong, Yibing Song, Jue Wang, and Limin Wang. 2022. VideoMAE: Masked
     6804–6815.                                                                                     Autoencoders are Data-Efficient Learners for Self-Supervised Video Pre-Training.
[17] Christoph Feichtenhofer, Haoqi Fan, Jitendra Malik, and Kaiming He. 2019. Slow-                In Advances in Neural Information Processing Systems (NeurIPS).
     Fast Networks for Video Recognition. In Proceedings of the IEEE/CVF International         [43] Du Tran, Lubomir Bourdev, Rob Fergus, Lorenzo Torresani, and Manohar Paluri.
     Conference on Computer Vision (ICCV). 6201–6210.                                               2015. Learning Spatiotemporal Features with 3D Convolutional Networks. In
[18] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and Bernard Ghanem. 2018.                    Proceedings of the IEEE International Conference on Computer Vision (ICCV). 4489–
     SoccerNet: A Scalable Dataset for Action Spotting in Soccer Videos. In Proceedings             4497.
     of the IEEE Conference on Computer Vision and Pattern Recognition Workshops               [44] Renaud Vandeghen, Julien Dubois, Marc Van Droogenbroeck, and Anthony
     (CVPRW). 1711–1721.                                                                            Cioppa. 2022. Semi-Supervised Learning for Football Tracking with Kalman
[19] Kaiming He, Xinlei Chen, Saining Xie, Yanghao Li, Piotr Dollár, and Ross Girshick.             Filter-Aided Detection. In Proceedings of the IEEE Conference on Computer Vision
     2022. Masked Autoencoders Are Scalable Vision Learners. In Proceedings of the                  and Pattern Recognition Workshops (CVPRW).
     IEEE Conference on Computer Vision and Pattern Recognition (CVPR). 16000–                 [45] Kanav Vats, Pascale Walters, Mehrnaz Fernando, and David A. James. 2021.
     16009.                                                                                         Event Detection in Football Using YOLOv4 and Multi-View Object Tracking. In
[20] Jan Held et al. 2024. The SoccerNet 2024 Multi-View Foul Recognition Challenge.                Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition
     In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition               Workshops (CVPRW). 4567–4576.
     Workshops (CVPRW).                                                                        [46] Limin Wang et al. 2023. VideoMAE V2: Scaling Video Masked Autoencoders
[21] Jan Held, Anthony Cioppa, Silvio Giancola, Abdullah Hamdi, Christel Devue,                     with Dual Masking. In Proceedings of the IEEE/CVF Conference on Computer Vision
     Bernard Ghanem, and Marc Van Droogenbroeck. 2024. Towards AI-Powered                           and Pattern Recognition (CVPR). 14549–14560.
     Video Assistant Referee System (VARS) for Association Football. arXiv preprint            [47] Limin Wang, Yuanjun Xiong, Zhe Wang, Yu Qiao, Dahua Lin, Xiaoou Tang, and
     arXiv:2407.12483 (2024).                                                                       Luc Van Gool. 2016. Temporal Segment Networks: Towards Good Practices for
[22] Jan Held, Anthony Cioppa, Silvio Giancola, Abdullah Hamdi, Bernard Ghanem,                     Deep Action Recognition. In Proceedings of the European Conference on Computer
     and Marc Van Droogenbroeck. 2023. VARS: Video Assistant Referee System for                     Vision (ECCV). 20–36.
     Automated Soccer Decision Making from Multiple Views. In Proceedings of the               [48] Pierre Weiss, Antoine Lemaire, and Christophe Morin. 2012. Kinematic Analysis
     IEEE Conference on Computer Vision and Pattern Recognition Workshops (CVPRW).                  of Genuine and Simulated Falls in Association Football. Journal of Sports Sciences
     5085–5096.                                                                                     30, 12 (2012), 1260–1271.
[23] Gao Huang, Yu Sun, Zhuang Liu, Daniel Sedra, and Kilian Q. Weinberger. 2016.              [49] Zuxuan Wu, Caiming Xiong, Chih-Yao Ma, Richard Socher, and Larry S. Davis.
     Deep Networks with Stochastic Depth. In Proceedings of the European Conference                 2019. AdaFrame: Adaptive Frame Selection for Fast Video Recognition. In Proceed-
     on Computer Vision (ECCV). 646–661.                                                            ings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
[24] Sam Hurault, Coloma Ballester, and Gloria Haro. 2023. Efficient Video Action                   1278–1287.
     Recognition for Football Using Masked Autoencoders. In Proceedings of the IEEE            [50] Hongyi Zhang, Moustapha Cissé, Yann N. Dauphin, and David Lopez-Paz. 2018.
     Conference on Computer Vision and Pattern Recognition Workshops (CVPRW).                       mixup: Beyond Empirical Risk Minimization. In International Conference on
[25] Shabbir Hussain, Aakash Bhatt, and Mubarak Shah. 2023. Event-Anchored                          Learning Representations (ICLR).
     Temporal Sampling for Contact-Sport Action Recognition. In Proceedings of the             [51] Mohammadreza Zolfaghari, Kamaljeet Singh, and Thomas Brox. 2018. ECO:
     IEEE International Conference on Image Processing (ICIP).                                      Efficient Convolutional Network for Online Video Understanding. In Proceedings
[26] Sunil Hwang, Jaehong Yoon, Youngwan Lee, and Sung Ju Hwang. 2024. EVEREST:                     of the European Conference on Computer Vision (ECCV). 695–712.
     Efficient Masked Video Autoencoder by Removing Redundant Spatiotemporal
     Tokens. In International Conference on Machine Learning (ICML).
[27] International Football Association Board. 2023. Laws of the Game 2023/24, Law 12:
     Fouls and Misconduct. https://www.theifab.com/laws-of-the-game-documents/.
[28] Glenn Jocher, Ayush Chaurasia, and Jing Qiu. 2023. YOLOv8: A New State-of-
     the-Art Computer Vision Model. https://github.com/ultralytics/ultralytics.
                                                                                          12

