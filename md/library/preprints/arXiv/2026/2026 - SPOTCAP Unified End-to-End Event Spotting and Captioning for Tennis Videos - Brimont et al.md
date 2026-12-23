<!-- source: library/preprints/arXiv/2026/2026 - SPOTCAP Unified End-to-End Event Spotting and Captioning for Tennis Videos - Brimont et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.37121 -->
<!-- authors: Antoine Brimont, Titus Zaharia -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos

                                         S POT C AP: Unified End-to-End Event Spotting and Captioning for Tennis Videos

                                                                             Antoine Brimont         Titus Zaharia
                                                                    SAMOVAR, Télécom SudParis, Institut Polytechnique de Paris
                                                                                     91120 Palaiseau, France
                                                                                   antoine.brimont@telecom-sudparis.eu
arXiv:2612.37121v1 [cs.CV] 22 Dec 2026




                                         Figure 1. Overview of S POT C AP. Each frame i of rally t is encoded by a DINOv2 backbone and compressed by the adapter into a single
                                         visual token zi . A single LLM processes visual tokens with bidirectional attention and text tokens causally, generating the caption tokens
                                         yj . Spotting heads on the visual hidden states predict whether an event occurs (Lcoarse ) and its attributes (Lgroup ). The predicted point
                                         winner is inserted into the prompt Rt of the current rally, while generated captions and accumulated match statistics feed the memory
                                         (St+1 , Lt+1 ) of the following points.


                                                                    Abstract                                      bidirectional attention across visual tokens within a causal
                                                                                                                  language decoder, and supervises each visual token with
                                         Automatically analyzing broadcast tennis requires both the               spotting objectives alongside the captioning loss. We fur-
                                         precise localization of fast events and the generation of                ther show that spotting annotations can be converted into
                                         rich natural-language commentary. Precise Event Spotting                 question-answering pairs for pre-training. For spotting,
                                         (PES) models capture high-frame-rate dynamics but are re-                S POT C AP almost matches the dedicated TennisExpert spot-
                                         stricted to a fixed set of classes, whereas Video-LLMs pro-              ter in event detection on independently annotated rallies,
                                         duce fluent descriptions but operate at low frame rates. Re-             while remaining behind on fine-grained attributes. More-
                                         cent tennis-specific methods combine the two through de-                 over, the spotting supervision structures its visual represen-
                                         coupled pipelines, in which an external spotter serializes               tations by event type, which improves captioning. For cap-
                                         detected events into text for a Video-LLM. We introduce                  tioning, S POT C AP outperforms the memory-free TennisEx-
                                         S POT C AP, to our knowledge the first single model that                 pert pipeline and remains competitive with its full version,
                                         jointly performs frame-level event spotting and rally-level              while using a single 4.2B-parameter model, a 14× shorter
                                         captioning from native high-frame-rate video. S POT C AP                 input context and roughly half the inference memory.
                                         compresses each frame into a single visual token, applies


                                                                                                              1

1. Introduction                                                         per frame and bidirectional attention over visual tokens.
                                                                        Applied in sliding windows, its spotting heads also seg-
Tennis ranks among the most widely broadcast sports                     ment full broadcasts into rallies without retraining, en-
worldwide. Its standardized broadcasts, with canonical                  abling end-to-end match commentary.
camera angles, distinct ball-impact sounds and clear score-           • Spotting supervision applied directly to the LLM’s visual
board overlays, make it well suited for automated video                 tokens, which structures the visual representations and
analysis, supporting match statistics, performance analyt-              improves captioning, and a pre-training stage, based on
ics, automated coaching and real-time commentary genera-                Q&A pairs built from spotting annotations, that improves
tion.                                                                   both tasks.
    In sports, identifying the exact timestamp and semantic           • Partially revised TennisVL event annotations from hu-
category of an action is formalized as Precise Event Spot-              man F3 Set labels and audio-timed Match Charting Project
ting (PES) [10]. Existing methods perform well using ei-                records, used for training and for an evaluation indepen-
ther skeleton-based representations [4, 6, 14] or end-to-end            dent of the TennisExpert spotter.
architectures combining a visual backbone with a temporal             • Event detection close to that of the dedicated TennisEx-
head [10, 15, 30]. However, being formulated around a fi-               pert spotter on these rallies, and captioning on par with
nite set of classes, they cannot produce detailed, contextual           TennisExpert, with a single 4.2B-parameter model and a
descriptions of the play.                                               14× shorter input context.
    Generalist Video Large Language Models (Video-
LLMs) have become strong baselines across diverse vi-                 2. Related work
sual tasks, but remain ill-suited for fine-grained temporal
understanding. They typically sample 1 to 2 frames per                S POT C AP lies at the intersection of three lines of work.
second and encode each frame into hundreds of visual to-              Generalist Video-LLMs describe videos but rarely reason at
kens [1, 28, 34], which becomes intractable at the 25 to              the frame level, precise event spotting localizes fast actions
60 fps needed to follow fast actions: the resulting token ex-         without producing language, and existing sports captioning
plosion saturates the context and memory, forcing a trade-            systems chain separate models.
off between temporal resolution and contextual capacity.              2.1. Generalist Video-LLMs
    TennisExpert [17] addresses this in tennis with a decou-
pled pipeline: an independent PES model processes high-               Generalist video-LLMs [1, 28, 34] combine a visual en-
frame-rate video and serializes the detected events into text         coder, an adapter mapping visual features into the textual
for a Video-LLM. This strategy bypasses the context-length            space, and an LLM decoder, and perform well on video
barrier, but requires training and deploying separate models,         question answering, captioning and retrieval. To capture
inflates the decoder input with lengthy event descriptions            spatial detail, they allocate hundreds of tokens per frame
(∼14k tokens per rally), and introduces a semantic bottle-            and sample videos sparsely. Even with adaptive token bud-
neck: visual cues outside the predefined event vocabulary             gets, processing hundreds of frames per clip remains pro-
are discarded. In addition, the event annotations released            hibitive. Most also keep a causal attention mask over vi-
with TennisVL are produced by this PES model, which was               sual tokens, inherited from language pre-training. For event
trained on F3 Set rallies that partly overlap TennisVL. We            spotting, however, bidirectional attention across frames is
therefore compare against it on test rallies labeled indepen-         essential: classifying and localizing a fleeting event often
dently.                                                               depends on what happens a few frames later. Prefix-LM ar-
    We present S POT C AP 1 , a unified model that jointly per-       chitectures such as PaliGemma [3] and bidirectional models
forms event spotting and rally-level captioning. S POT C AP           such as VidLaDA [9] relax this constraint, but bidirectional
ingests native high-frame-rate video and avoids token ex-             modeling across dense frame sequences remains largely un-
plosion by compressing each frame into a single visual to-            explored.
ken. Visual tokens attend to each other bidirectionally be-           2.2. Precise Event Spotting
fore text decoding, and the network is jointly optimized
with spotting, attribute-classification and captioning losses.        PES is central to sports analytics, where fast and repeti-
Our contributions are:                                                tive actions call for frame-level localization. Benchmarks
• S POT C AP, to the best of our knowledge the first sin-             span figure skating and gymnastics [10, 25], soccer [5, 8]
   gle model that jointly performs frame-level event spot-            and badminton [29]. For tennis, F3 Set [15] provides
   ting, with fine-grained attributes, and rally-level caption-       frame-accurate human annotations of broadcast shots with
   ing from native high-frame-rate video, using one token             over 1,000 fine-grained event types. Methods follow two
                                                                      paradigms: skeleton-based graph networks [4, 6, 13, 14, 26,
  1 Code available at https : / / github . com / ABrimont /           35], and RGB models with a temporal head [10, 15, 30].
SpotCap.                                                              Hybrid approaches such as UMEG-Net [16] distill pose


                                                                  2

and object keypoints into RGB representations. Skeleton              3.1. Visual encoding
pipelines require an upstream pose estimator, sensitive to
                                                                     Unlike generalist video-LLMs, which sample clips sparsely,
occlusions and motion blur, and pure skeletons discard non-
                                                                     S POT C AP ingests up to 2,200 frames per rally to preserve
human cues such as the ball or the court. S POT C AP there-
                                                                     the temporal resolution needed for spotting. To keep this
fore relies on visual signals only.
                                                                     tractable and to align each frame with one position in the
                                                                     sequence, every frame is compressed into exactly one vi-
2.3. Sports video captioning and foundation models                   sual token, whose final hidden state in the LLM is fed to
                                                                     the spotting heads. The visual backbone is DINOv2-ViT-
Early tennis work paired dense event annotations with                S/14 [20].
descriptions [7]. In soccer, SoccerNet-Caption [19] an-                  The adapter refines the 256 patch tokens (of dimen-
chors commentaries to timestamps with a detect-then-                 sion 384) of each 224×224 frame through four transformer
describe baseline, and MatchTime [22] shows the impor-               blocks (self-attention and FFN) whose residual branches are
tance of video–text alignment. Sports foundation mod-                zero-initialized, so that the stack starts as an identity map-
els such as UniSoccer [23] and SoccerMaster [32] train               ping and progressively specializes. Then, an attention pool-
shared encoders on multiple tasks, and TimeSoccer [33]               ing layer, in which a single learnable query attends to the
predicts commentary timestamps and captions within a sin-            refined tokens through one cross-attention layer, condenses
gle MLLM, but at a coarse temporal resolution and without            each frame into a single 2,560-dimensional embedding. Fi-
frame-level event spotting.                                          nally, a two-layer projection MLP aligns this vector with the
    In tennis, TennisExpert [17] introduces TennisVL,                embedding space of the language model.
40,523 broadcast rallies with commentaries generated by
                                                                     3.2. Text decoder
Gemini 3 Pro from commentator transcripts, Match Chart-
ing Project shot records and score context. Its pipeline seri-       For the language decoder, we build upon Qwen3-4B [31]
alizes the outputs of an event spotter and a scoreboard parser       with a customized attention mechanism. Standard auto-
into a textual prompt Mt for a separate Video-LLM, which             regressive decoders strictly enforce causal masking across
prevents end-to-end optimization and discards fine-grained           all positions, ensuring each token attends only to prior
visual cues. Its event metadata are predictions of this spot-        context. While most video-LLMs retain this causal struc-
ter rather than human labels. We discuss their use for               ture to avoid disrupting the pre-trained weights, it hinders
evaluation in Sec. 4.1. Concurrently, TennisVAR [18] ad-             fine-grained temporal localization (Sec. 4.5): precise event
dresses evidence-grounded tactical question answering on             boundaries often span only two to three adjacent frames,
F3 Set rallies with its TRACE benchmark, but also relies on          where future visual context is critical to resolve ambiguity
a cascaded design in which a separate event parser feeds a           and pinpoint the exact event moment.
serialized event table to the LLM, and it does not generate             Inspired by prefix-LM paradigms [3] and recent bidirec-
rally-level commentary.                                              tional video LLMs [9], we modify the attention mask into
                                                                     a hybrid formulation: visual tokens attend to one another
                                                                     bidirectionally via non-causal attention, while text prompt
3. SpotCap                                                           and caption tokens retain standard causal masking. Finally,
                                                                     we anchor the rotary position indices of visual tokens to
S POT C AP follows the standard Video-LLM design: a visual           elapsed time rather than frame rank: the i-th frame of a
backbone, an adapter mapping frame features into the em-             clip recorded at f fps receives the (real-valued) position
bedding space of the LLM, and an autoregressive language             pi = 25 i/f , so that one position unit always corresponds
decoder. Jointly spotting events and captioning rallies re-          to 1/25 s. This keeps temporal distances consistent across
quires three changes to this design. First, each frame is            TennisVL clips, whose native frame rate ranges from 25 to
compressed into a single visual token, so that dense sam-            59.94 fps.
pling remains tractable. Second, visual tokens attend to
each other bidirectionally, so that each frame can use both          3.3. Scoreboard understanding
past and future context. Third, spotting losses supervise            In broadcast tennis videos, on-screen scoreboards provide
each visual token directly, alongside the captioning loss.           critical context for coherent commentary. TennisVL ob-
   Scoreboard information, in contrast, can be read by a             tains its scoreboard metadata from a large proprietary model
lightweight parser, so we keep it outside the model and pro-         (Gemini-3-flash) guided by hand-crafted prompts [17]. We
vide it in the prompt: game state, players and server, com-          show that a much lighter pipeline suffices: a lightweight
plemented by short- and long-term memory following Ten-              segmentation model detects the scoreboard, a fine-tuned
nisExpert [17]. The model can thus devote its capacity to            Qwen3-VL-2B [1] reads the cropped region, and determin-
visual dynamics and commentary generation.                           istic score-transition rules recover both static metadata (e.g.,

                                                                 3

player identities, server) and dynamic match state (e.g.,            of these losses:
score trajectory, point outcomes). It matches the displayed
score, player names and server on 98.5% of test rallies, so                   Ltotal = λcoarse Lcoarse + λgroup Lgroup + λcap Lcap .                       (1)
we use the dataset metadata as its proxy in rally-level ex-
periments. Over a full match, the per-second reads are de-           3.5. Inference
coded globally by dynamic programming over stable read-
ing plateaus, which makes the score trajectory robust to iso-        Visual tokens precede the text prompt and attend only to
lated misreads (Sec. 4.8).                                           each other, so their hidden states do not depend on the
   Adapted from the prompting taxonomy of TennisEx-                  prompt. A first pass over the visual tokens therefore yields
pert [17], we define four conditioning tiers, none of which          all spotting predictions. Events are extracted from the
exposes rally-level event ground truth at inference time:            coarse head by keeping local maxima of the event proba-
                                                                     bility above τ = 0.5 within a ±2-frame window, and their
1. Vt : minimal instruction prompt, “professionally com-             attributes are read from the group heads. The point winner
   mentate this tennis point.”                                       is derived from these predictions: the side (near/far) of the
2. Rt : point-level scoreboard context (players, server, cur-        first detected event (the serve) is matched against the known
   rent score and point situation, e.g., game or set point),         server identity to anchor each side to a player, and the win-
   taken from the match metadata as a proxy for a real-time          ner is inferred from the side and result attribute (winner vs.
   scoreboard parser, together with the point winner pre-            error) of the last detected event. This winner is inserted
   dicted by S POT C AP (Sec. 3.5).                                  into Rt , the prompt is appended to the cached visual keys
3. St : Rt enriched with the generated commentaries of the           and values, and the caption is decoded autoregressively, so
   last four points, kept in a first-in-first-out buffer.            the visual tokens are encoded only once. In all rally-level
4. Lt : St plus cumulative match statistics computed since           experiments, the winner comes from this rule only, so that
   the start of the match from the events predicted by the           it reflects S POT C AP alone.
   spotting heads: aces, double faults, first-serve percent-             For full-match inference, with the same weights, the
   age, return points won, winners and unforced errors, for          coarse head is run over a raw broadcast in 512-frame win-
   each player.                                                      dows with a stride of 256. Frames whose event probability
   The score in Rt is the one displayed before the point, so         exceeds 0.99 are grouped into clusters (gaps of at most 150
that no tier reveals the point outcome. St and Lt are built          frames), each padded into a rally segment (60 frames be-
exclusively from S POT C AP’s own predictions on previous            fore, 75 after). A segment’s end is extended to any chained
points (generated commentaries and spotted events), never            peak above 0.9 within 150 frames, capped before the next
from ground truth, except in the oracle study of Table 5.            segment, so that a final shot detected with lower confi-
                                                                     dence is not cut off. The higher threshold limits false de-
3.4. Training objectives                                             tections between points. Each segment is then processed
                                                                     as above. The winner is read from the scoreboard when a
We apply the spotting losses of F3 Set [15] to the hidden            score change is detected within the segment, and from the
state of each visual token. The training objective combines          spotting rule otherwise.
three terms:
• Lcoarse : a class-weighted cross-entropy loss computed             4. Experiments
  over a linear classification head, with two classes, back-
  ground and event, applied to the final hidden state of             We evaluate S POT C AP on TennisVL, currently the only
  each visual token, predicting frame-level event presence.          benchmark pairing fine-grained event annotations with
  Ground-truth labels are assigned a hard binary target: a           rally-level commentaries, and ablate pre-training, bidirec-
  frame is labeled event if it falls within ±2 frames of an          tional visual attention, the spotting loss and each condition-
  annotated event, and background otherwise.                         ing tier.
• Lgroup : fine-grained attribute classification supervised
  only on frames labeled event by the same ±2-frame
  rule as Lcoarse . For each mutually exclusive axis of the          Table 1. Computational efficiency at inference. VRAM and la-
  F3 Set [15] taxonomy (side, court, type, direction, re-            tency for TennisExpert cover only its Video-LLM and exclude the
                                                                     external PES model that produces Mt , so its full pipeline cost is
  sult, hand and technique), a dedicated linear classification
                                                                     higher. Token counts are per-rally averages.
  head is trained using standard cross-entropy loss.
• Lcap : the standard cross-entropy loss for autoregressive           Model                  Input                    Input Tokens   VRAM (GB)   Latency (s)
  caption generation conditioned on the prefix tokens.                Generalist video-LLM   Full raw video up to t      O(T )         OOM          High
                                                                      TennisExpert           Vt + Mt + St + Lt        O(1) (∼14k)      ∼20          <2
                                                                      S POT C AP             V t + R t + S t + Lt     O(1) (∼1k)       ∼11           ∼2
   The overall training objective is a weighted combination


                                                                 4

4.1. Dataset                                                                         the detector reaches an F1 of 95.3 at ±2 frames.
TennisVL [17] comprises 40,523 rallies from 202 pro-                                 4.2. Training strategy
fessional matches (7.68 s on average), split at the match
                                                                                     We train S POT C AP in two stages on the corrected events
level into 182 training matches (35,687 rallies) and 20 test
                                                                                     and the TennisVL captions.
matches (4,836 rallies). Each rally is paired with a com-
                                                                                         During the first stage, we extract sliding windows of 256
mentary of 31.42 words on average, generated by Gem-
                                                                                     frames and convert their event annotations into synthetic
ini 3 Pro from commentator transcripts, Match Charting
                                                                                     question-answer pairs. For each window, one question is
Project (MCP) [24] shot records and score context. Event
                                                                                     sampled among seven categories covering event presence
annotations follow F3 Set [15]: each event is defined by its
                                                                                     (“Is there a serve in this clip?”), shot count, serving side,
hit frame and seven attributes (side, court, type, direction,
                                                                                     rally outcome, and the description of individual or ordered
result, hand, technique).
                                                                                     shots (“Describe the last shot of this clip.” → “a backhand
    The event metadata released with TennisVL are predic-                            winner cross-court”). We train the visual backbone with a
tions of the TennisExpert PES model. Since this model was                            reduced learning rate, together with the adapter, the LoRA
trained on F3 Set rallies that partly overlap TennisVL, these                        weights [11] and the spotting heads, for 5 epochs of 24k
labels are not independent ground truth for evaluating spot-                         windows. The spotting losses are applied in this stage as
ting. We therefore build alternative annotations with the fol-                       well, so variants fine-tuned without them keep the spotting
lowing priority, applied per rally:                                                  heads learned in Stage 1.
    (1) human F3 Set labels when the rally belongs to F3 Set                             In the second stage, we freeze the visual backbone and
(9.4% of test rallies), (2) MCP shot labels timed by an au-                          the adapter, and train the LoRA weights and the spotting
dio hit detector, when the number of detected hits matches                           heads on the full objective for 6 epochs. Training rallies
the number of charted shots (23.0%), (3) PES timestamps                              are truncated to 500 frames to fit in the memory of a sin-
with MCP labels, when the PES and MCP shot counts agree                              gle GPU (about 5% of rallies). Test rallies are processed in
(56.1%), (4) PES metadata otherwise (11.4%). Only rules                              full. During training, the point winner in Rt and the mem-
(1)–(2) are independent of the PES. On the training set, rule                        ory (St, Lt) are taken from ground truth. Variants without
(2) covers 17.5% of rallies, so training still relies largely on                     pre-training skip Stage 1 and train the adapter from random
PES timestamps.                                                                      initialization jointly with the LoRA weights and heads, the
    The audio hit detector localizes racket impacts in the                           backbone remaining frozen.
broadcast soundtrack. Broadcast audio is often out of sync                               We use LoRA rank 256 (α = 512) and learning rates of
with the video (median offset of 2.75 frames, above two                              10−4 for the LoRA weights, MLP and heads, 5 × 10−5 for
frames for 83% of matches), so we apply one constant offset                          the adapter and 10−5 for the visual backbone, with gradient
per match, fitted on the PES timestamps (F3 Set labels where                         accumulation over 16 steps. We set λcoarse = 1 throughout,
available). Individual shot times thus remain independent of                         with λgroup = 1 and λcap = 1 in the first stage, and λgroup =
the PES. On F3 Set rallies that pass the count check (93.5%),                        0.2 and λcap = 3 in the second. The event class is weighted

Table 2. Comparison of S POT C AP with open-weight, proprietary and specialized models on TennisVL rally captioning. All results except
S POT C AP are reported from TennisExpert.

                                                          Traditional Metrics                         LLM-based Metrics
                         Model
                                            BLEU-4 METEOR ROUGE-L CIDEr                     Acc    Coh     Exc     Pro    Pac    Total
                         Open-Weight Models (Zero-Shot)
                         InternVL3.5-8B      0.75       20.20          13.61        0.08    0.90    5.10    6.69   2.86   3.47   19.02
                         InternVL3.5-38B     0.84       20.58          13.22        0.11    1.45    8.98   10.56   4.16   5.25   30.40
                         Qwen3-VL-8B         1.20       18.90          14.90        3.89    1.70   10.56   11.78   5.05   8.59   37.68
                         Qwen3-VL-32B        1.24       20.42          15.46        2.61    2.19   10.74   10.81   5.50   8.74   37.97
                         Qwen3.5-35B         1.19       19.66          14.61        3.70    3.32   14.11   10.95   7.18   9.12   44.67
                         Proprietary Models (Zero-Shot)
                         Claude-4.5-sonnet    1.22         19.99       14.20         2.09   3.06   15.76   12.90 9.19 9.84 50.75
                         Qwen3.5-plus         1.51         21.74       16.61         5.44   2.70   15.21   14.01 9.49 11.14 52.55
                         Gemini-3-flash       1.57         19.11       16.02         7.31   5.31   13.11   13.08 10.19 10.81 52.50
                         GPT-5.2              1.32         18.39       15.95        7.52    3.73   16.02   14.26 10.82 11.76 56.59
                         Gemini-3-pro         1.78         20.02       17.41        10.11   3.96   16.50   14.54 11.63 13.25 59.89
                         Specialized Models (Finetuned)
                         TennisExpert          7.98     31.54          29.16        43.71   15.79 19.29 16.84 16.73 19.40 88.05
                         S POT C AP (Ours)     7.86     32.05          28.71        43.89   14.89 19.10 16.75 16.59 19.30 86.63




                                                                                5

Table 3. Ablation study comparing TennisExpert and S POT C AP across input representa-                                                    Table 4. Spotting vs. the TennisExpert
tions, memory conditioning and event spotting supervision. Spotting scores are computed                                                   PES on Audio-MCP (1,113 rallies) and
on the full test set and only compared across S POT C AP variants (comparison with the PES                                                F3 Set (456 rallies, seen by the PES dur-
in Table 4). Each row is a separately trained model. C: CIDEr, M: METEOR, R: ROUGE-                                                       ing training), see Sec. 4.3.
L, B: BLEU-4.
                                                                                                                                          Subset     Model   Edit   F1det   F1evt   Win.
                                           Spotting                     Captioning                       LLM-based Metrics
Input       Memory     Spot Loss                                                                                                                    TE PES 78.36 95.02 45.73 80.97
                                                                                                                                          Audio-MCP
                                    Edit   F1det    Win. Acc.    C       M       R       B   Acc    Coh      Exc    Pro    Pac    Total             Ours   77.38 94.22 38.33 79.27
Zero-Shot (Qwen3-VL-8B)                                                                                                                              TE PES 88.11 90.54 59.13 90.73
Vt          –        ×               –       –         –        3.89    18.90 14.90 1.20     1.70   10.56 11.78 5.05 8.59 37.68           F3 Set
                                                                                                                                                     Ours   82.36 97.43 54.53 86.97
Vt + Mt –            ×               –       –         –        4.40    21.17 16.39 1.58     7.86   14.62 14.10 11.20 13.75 61.53
TennisExpert - Fine-Tuned (Qwen3-VL-8B)
Vt         –           ×            –        –         –        7.86    16.30   16.15   1.95 4.10 15.05 6.63 6.49 10.46 42.74
Vt + Mt –              ×            –        –         –        24.15   25.61   23.80   4.27 10.84 17.07 15.14 12.46 18.23 73.74
Vt + Mt St             ×            –        –         –        41.92   31.54   29.24   7.88 15.49 18.75 16.92 15.63 19.17 85.97          Table 5. Effect of prediction errors on
Vt + Mt St + Lt ×                   –        –         –        43.71   31.54   29.16   7.98 15.79 19.29 16.84 16.73 19.40 88.05          S POT C AP captioning (Vt +Rt +St +Lt ):
S POT C AP-4B - Fine-Tuned (Without Pre-Training, causal visual attention)                                                                predicted context vs. oracle point winner
Vt          –           ✓           33.18 86.5       66.95      15.98 21.58 20.09 3.43        –      –        –      –       –     –
                                                                                                                                          and oracle memory.
S POT C AP-4B - Fine-Tuned (Without Pre-Training)
Vt          –           ×             –      –          –       7.83 17.66 18.00 2.44         3.3   14.1     10.0    7.4   14.3   49.2    Context            C      M        R       B
Vt          –           ✓           71.01 94.8        78.32     18.05 22.70 21.27 4.01        4.4   14.8     12.4    9.8   16.4   57.9
Vt + Rt –               ✓           71.14 94.7        78.32     31.12 28.37 24.70 5.61       11.8   18.6     16.2   15.3   18.7   80.5    Predicted       43.89 32.05 28.71 7.86
S POT C AP-4B - Pre-Training only (Stage 1)                                                                                               Oracle winner   49.48 33.48 30.40 8.72
Vt          –           ✓            79.54 96.2       85.26     1.17    7.90    12.10 0.90    –      –        –      –       –     –      + oracle memory 60.53 35.21 31.40 9.94
S POT C AP-4B - Fine-Tuned (With Pre-Training)
Vt          –           ×           76.47 95.7        81.55     17.78   22.60   21.58   4.10 4.7    14.8 12.7   9.7   16.5 58.5
Vt          –           ✓           77.90 95.7        83.05     20.79   25.42   22.93   5.14 4.2    14.9 13.0 10.6 16.6 59.3
Vt + Rt –               ✓           78.51 96.1        84.48     42.69   31.56   28.34   7.79 14.85 19.09 16.63 16.40 19.25 86.21
Vt + Rt St              ✓           78.40 96.1        84.11     44.29   31.82   28.58   7.84 14.62 19.10 16.64 16.48 19.24 86.08
Vt + Rt St + Lt ✓                   78.86 96.1        83.92     43.89   32.05   28.71   7.86 14.89 19.10 16.75 16.59 19.30 86.63




by 5 in Lcoarse . All models are trained on a single RTX 4090.                                                Expert [17], we also report an LLM-based score: a judge
Captions are decoded with beam search (beam size 5, length                                                    (Gemini-3-flash) grades each commentary on 0–100 across
penalty 1.15).                                                                                                five dimensions of 20 points each: factual accuracy, nar-
                                                                                                              rative coherence, excitement, tactical professionalism and
4.3. Evaluation protocol                                                                                      pacing.
Following F3 Set [15], the Edit score is a normalized Leven-
shtein similarity between predicted and ground-truth event
                                                                                                              4.4. Main results
sequences, after removing background frames and merging                                                       Table 2 compares S POT C AP with zero-shot models and
consecutive duplicates. It measures whether the right events                                                  with TennisExpert. As observed in [17], zero-shot mod-
are detected in the right order, regardless of timing. F1det is                                               els lack domain grounding: none exceeds a CIDEr of 10.11
the F1 score of event detection within ±2 frames, regardless                                                  or an LLM score of 59.89, and scaling model size brings
of attributes, and F1evt is the official F3 Set metric, which                                                 inconsistent gains. S POT C AP performs on par with Ten-
also requires correct attributes, within ±1 frame. Edit is                                                    nisExpert, with slightly higher CIDEr and METEOR but
averaged over rallies and F1 scores are computed over all                                                     slightly lower BLEU-4, ROUGE-L and LLM score (86.63
events. We also report the accuracy of the predicted point                                                    vs. 88.05). This parity is obtained with a much lighter de-
winner (Sec. 3.5), which conditions Rt , St and Lt .                                                          sign: TennisExpert cascades a dedicated spotter and an 8B
    Since 67.5% of test timestamps still derive from the PES                                                  Video-LLM that reads the spotted events serialized as text
(rules 3–4), spotting scores on the full test set favor Ten-                                                  (Mt ), whereas S POT C AP performs both tasks within a sin-
nisExpert and are only used to compare S POT C AP vari-                                                       gle 4.2B model, reducing the input context from ∼14k to
ants (Table 3). We compare S POT C AP with the TennisEx-                                                      ∼1k tokens and the memory from ∼20 to ∼11 GB (Ta-
pert PES on two subsets whose labels do not come from                                                         ble 1).
it: Audio-MCP (1,113 rallies, rule 2), whose Edit score is                                                        Table 4 compares S POT C AP with the dedicated Tennis-
unbiased but whose timing slightly favors the PES through                                                     Expert PES on the two independent subsets, both of which
the per-match audio offset, and F3 Set (456 rallies, rule 1),                                                 favor the PES. On Audio-MCP, S POT C AP stays within two
with human labels but about 80% of rallies seen by the PES                                                    points of it in Edit score, F1det and winner accuracy, while
during training.                                                                                              the PES remains ahead in F1evt (45.73 vs. 38.33). On F3Set,
    We report BLEU-4 [21], METEOR [2], ROUGE-L [12]                                                           where the PES was trained on about 80% of the rallies, re-
and CIDEr [27] on the full test set, whose reference com-                                                     sults are mixed: SPOTCAP obtains a higher F1det (97.43
mentaries do not depend on the PES. Following Tennis-                                                         vs. 90.54), while the PES is ahead in ordering, attributes


                                                                                                         6

Figure 2. Effect of pre-training and spotting loss on visual representations. Rows: model variants. (Left) PCA of last-layer hidden states of
visual tokens at annotated test events, colored by shot outcome and shot type. These two components explain 15.4%, 17.2% and 70.6% of
the variance (top to bottom). Without spotting loss, representations collapse onto a few dominant directions. (Right) Occlusion sensitivity
maps: spotting loss and pre-training shift sensitivity from the players toward the net and the court regions related to the ball trajectory.


and winner accuracy. Given this overlap, we report this sub-             whereas Mt also encodes the spotted shots and their at-
set for completeness and do not draw conclusions from it.                tributes. This suggests that a textual serialization of spotted
                                                                         events is not required when the decoder has direct access to
4.5. Ablation study                                                      dense visual tokens, although the two systems also differ in
Table 3 analyzes bidirectional visual attention, the spotting            backbone and prompt content.
loss, pre-training and each conditioning tier. Without pre-                  Memory tiers substantially improve TennisExpert but
training, replacing the hybrid mask with causal attention                bring only marginal gains to S POT C AP, which therefore re-
over visual tokens drops the Edit score from 71.01 to 33.18              mains slightly below TennisExpert on the LLM score. As
and degrades all captioning metrics (e.g., CIDEr from 18.05              memory is built from predictions, errors propagate across
to 15.98). Causal attention prevents each frame from seeing              points, and Table 5 shows that S POT C AP is sensitive to
the following ones, which are often needed to localize and               them: the ground-truth point winner raises CIDEr from
classify a fleeting event.                                               43.89 to 49.48, and ground-truth memory further to 60.53.
    Adding the spotting loss improves captioning (e.g.,                  In full-match inference, score changes read on the score-
CIDEr from 17.78 to 20.79 with pre-training): frame-level                board can supply the winner for many points, reducing
supervision helps caption generation rather than competing               this source of error. The limited capacity of a 4B decoder
with it. Stage 1 pre-training, which combines Q&A super-                 adapted with LoRA, which must process up to 2,200 vi-
vision with visual backbone fine-tuning, further improves                sual tokens, spot events and generate commentary, may also
both tasks, raising the Edit score from 71.01 to 77.90 with              limit its use of cross-point context. Larger decoders or full
video input only. After Stage 1 alone, S POT C AP already                fine-tuning are natural directions (Sec. 5.2).
reaches an Edit score of 79.54, although it cannot yet gen-
erate commentary. Across fine-tuned configurations with                  4.6. Visual representation analysis
pre-training, the Edit score stays between 76.5 and 78.9:                We project the last-layer hidden states of visual tokens at
additional context does not degrade spotting. Each configu-              the 20,451 annotated test events onto their first two prin-
ration is trained separately, so spotting scores vary slightly           cipal components, colored by shot type and by shot out-
across tiers although, for given weights, spotting does not              come (Fig. 2). Without pre-training or spotting loss, the
depend on the prompt. With video input only (Vt ), S POT-                first two components explain 70.6% of the variance, against
C AP outperforms TennisExpert on all lexical metrics and                 17.2% with the spotting loss and 15.4% with both: rep-
approaches TennisExpert with Vt + Mt , although the lat-                 resentations collapse onto a few dominant directions, and
ter reads the events predicted by its external spotter. With             neither shot types nor outcomes are organized. Spotting
Vt + Rt , S POT C AP outperforms TennisExpert with Vt + Mt               supervision spreads the representations over more dimen-
on all metrics (86.21 vs. 73.74 LLM score), although Rt                  sions and separates serves from other shots, while strokes
only contains the score context and the predicted winner,                and returns remain entangled. With pre-training, serves


                                                                     7

Figure 3. Qualitative examples on TennisVL test rallies, with three key frames per rally and the ball trajectory overlaid. Green marks facts
consistent with the ground truth (GT) and red marks contradictions. (1) TennisExpert reverses the point outcome. (2) Both models are
correct. (3) Failure case: S POT C AP reverses the point outcome and the resulting score.


form well-separated clusters, strokes and returns become                 call, the fraction of annotated points overlapped by a pre-
partially distinguishable, and errors begin to separate from             dicted segment, and clean segmentation, the fraction of an-
in-play shots. Frame-level supervision thus structures the               notated points captured by a single segment that contains
visual token space around the event attributes that caption-             all of their shots and none from a neighboring point. One of
ing relies on.                                                           the authors manually reviewed all 105 predicted segments
   Occlusion sensitivity maps (Fig. 2, right) show which                 without a matching clip. 100 predicted segments are real
image regions most affect the spotting predictions. Without              points missing from TennisVL and only 5 are false detec-
pre-training or spotting loss, sensitivity is weak and mostly            tions (3 of them replays), for a false-positive rate of 0.7%
concentrated on the players. With spotting supervision, and              (5/703 segments). Scoreboard tracking is evaluated inde-
more markedly with pre-training, it extends to regions rele-             pendently of segmentation: the globally decoded state (sets,
vant to the rally beyond the players, such as the net and the            games, points) at the start of each clip agrees with the Ten-
court zones toward which the ball is likely to travel. Spot-             nisVL scoreboard metadata on all 613 points, using multi-
ting supervision and pre-training thus guide the model to-               ple frames per plateau (a majority vote over the once-per-
ward the contextual cues needed to interpret shot outcomes.              second OCR reads) so that a single frame with an occluded
                                                                         or misread scoreboard does not flip the decoded state.
4.7. Qualitative results
Figure 3 shows three test rallies. In the first, S POT C AP
correctly describes the net approach and the volley winner,
whereas TennisExpert reverses the point outcome. In the                   Match                            Pts Recall Clean FP State
second, both models capture the serve-and-volley pattern                  USO’21 Raducanu–Fernandez 165          98.8    96.4 0.0 100
and the resulting score. The third is a failure case: S POT-              AO’24 Sinner–Medvedev     339          97.1    95.6 1.1 100
C AP reverses the point outcome and the resulting score,                  RG’24 Swiatek–Paolini     109          99.1    97.2 0.8 100
while TennisExpert describes the rally correctly. In both
                                                                          All                              613   97.9    96.1 0.7 100
failure cases, a wrong point outcome leads the model to
hallucinate shots that justify it, consistent with the impact
                                                                         Table 6. Full-match segmentation and scoreboard tracking on
of the point winner observed in Table 5.
                                                                         three held-out finals (US Open, Australian Open, Roland-Garros),
                                                                         in %. Pts: number of annotated points. Recall: fraction of anno-
4.8. Full-match inference
                                                                         tated points overlapped by a predicted segment. Clean: fraction
We run segmentation and scoreboard tracking on three com-                of annotated points captured by a single segment containing all of
plete held-out finals and compare them with the TennisVL                 their shots and none from a neighboring point. FP: false-positive
point clips (Table 6). TennisVL does not contain a clip for              rate among predicted segments, verified manually. State: fraction
every point, so we selected, before evaluation, the three test           of points whose pre-point score and server are both decoded cor-
                                                                         rectly.
matches with the fewest annotation gaps. Even these miss
individual points, so a predicted segment without a match-
ing clip is not necessarily an error. We therefore report re-


                                                                     8

5. Conclusion                                                        5.2. Future work
                                                                     A first direction is a cleaner and less synthetic benchmark
We introduced S POT C AP, to the best of our knowledge the           built from Match Charting Project records, with human shot
first single model that jointly performs frame-level event           labels timed by audio and commentaries derived from hu-
spotting, with fine-grained event attributes, and rally-level        man sources such as commentator transcripts rather than
captioning from native high-frame-rate video. Its spotting           generated captions. As a first step, we will release our
heads can also segment raw broadcasts into rallies without           corrected annotations under the MCP license (CC BY-NC-
retraining, opening the way to full-match commentary with-           SA 4.0). Acoustic cues, such as impact sounds and um-
out an external spotter. To evaluate spotting fairly, we also        pire calls, could also be given to the model to disambiguate
built test annotations independent of the TennisExpert spot-         uncertain events and the point winner, the main source
ter from human F3 Set labels and audio-timed MCP records.            of headroom (Table 5). Finally, a larger decoder or full-
With a single 4.2B-parameter model trained on one RTX                parameter fine-tuning should help exploit cross-point mem-
4090, S POT C AP is competitive with TennisExpert in cap-            ory, and allocating one token per attribute axis rather than
tioning while using a 14× shorter input context and about            per frame, with an adapted temporal encoding, is another
half the inference memory. Our experiments show that:                promising direction.
(i) without memory, SPOTCAP outperforms TennisExpert
with a 14× shorter context and no serialized events, sug-            References
gesting that such a serialization is not required, (ii) a pre-
training stage using Q&A pairs derived from spotting anno-            [1] Shuai Bai et al. Qwen3-VL technical report. arXiv preprint
tations improves both tasks, (iii) a single token per frame               arXiv:2511.21631, 2025. 2, 3
nearly matches the dedicated TennisExpert spotter in event            [2] Satanjeev Banerjee and Alon Lavie. METEOR: An auto-
detection on audio-annotated rallies, although it remains be-             matic metric for MT evaluation with improved correlation
                                                                          with human judgments. In Proceedings of the ACL Workshop
hind on fine-grained attributes, (iv) frame-level spotting su-
                                                                          on Intrinsic and Extrinsic Evaluation Measures for Machine
pervision improves captioning and structures the visual to-
                                                                          Translation and/or Summarization, pages 65–72, 2005. 6
ken space by event category, and (v) bidirectional attention
                                                                      [3] Lucas Beyer, Andreas Steiner, Xiaohua Zhai, Alexander
over visual tokens is essential for precise spotting, doubling            Kolesnikov, Xiao Wang, Sylvain Gelly, Michael Tschannen,
the Edit score compared with causal attention.                            and Neil Houlsby. PaliGemma: A versatile 3B VLM for
                                                                          transfer. arXiv preprint arXiv:2407.07726, 2024. 2, 3
                                                                      [4] Yuxin Chen, Ziqi Zhang, Chunfeng Yuan, Bing Li, Ying
5.1. Limitations                                                          Deng, and Weiming Hu. Channel-wise topology refinement
                                                                          graph convolution for skeleton-based action recognition. In
                                                                          Proceedings of the IEEE/CVF International Conference on
Our corrected annotations remain partial: only 32.4% of test
                                                                          Computer Vision (ICCV), pages 13359–13368, 2021. 2
rallies are labeled independently of the TennisExpert PES,
                                                                      [5] Adrien Deliège, Anthony Cioppa, Silvio Giancola,
and training still relies largely on its timestamps, which fa-            Meisam J. Seikavandi, Jacob V. Dueholm, Kamal Nas-
vors the PES in our comparisons and bounds the timing pre-                rollahi, Bernard Ghanem, Thomas B. Moeslund, and Marc
cision S POT C AP can learn. Reference commentaries are                   Van Droogenbroeck. SoccerNet-v2: A dataset and bench-
generated by Gemini 3 Pro and the LLM-based score relies                  marks for holistic understanding of broadcast soccer videos.
on a Gemini judge, which may favor Gemini-like phras-                     In Proceedings of the IEEE/CVF Conference on Computer
ing. Scoreboard context is taken from the dataset meta-                   Vision and Pattern Recognition (CVPR) Workshops, pages
data, which our lightweight parser matches on 98.5% of test               4508–4519, 2021. 2
points, but its residual errors are not propagated. Mem-              [6] Haodong Duan, Yue Zhao, Kai Chen, Dahua Lin, and Bo
ory is built from predictions, so prediction errors propa-                Dai. Revisiting skeleton-based action recognition. In Pro-
gate into our results: oracle context raises CIDEr from                   ceedings of the IEEE/CVF Conference on Computer Vision
43.89 to 60.53 (Table 5), which may partly explain why                    and Pattern Recognition (CVPR), pages 2969–2978, 2022. 2
memory benefits S POT C AP less than TennisExpert. Point              [7] Hayden Faulkner and Anthony Dick. TenniSet: A dataset
                                                                          for dense fine-grained event recognition, localisation and
winner prediction reaches about 84% accuracy, most er-
                                                                          description. In International Conference on Digital Image
rors arising from ambiguous final shots close to the lines,               Computing: Techniques and Applications (DICTA), pages 1–
and a wrong winner can lead to hallucinated shots (Fig. 3).               8, 2017. 3
In full-match inference, the scoreboard can supply it for             [8] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
many points. The comparison with TennisExpert also in-                    Bernard Ghanem. SoccerNet: A scalable dataset for action
volves different backbones, and all results are obtained with             spotting in soccer videos. In Proceedings of the IEEE/CVF
a single seed. Finally, TennisVL only contains professional               Conference on Computer Vision and Pattern Recognition
broadcast footage.                                                        (CVPR) Workshops, pages 1711–1721, 2018. 2


                                                                 9

 [9] Zhihao He, Tieyuan Chen, Kangyu Wang, Ziran Qin, Yang                     Howes, Po-Yao Huang, Shang-Wen Li, Ishan Misra, Michael
     Shao, Chaofan Gan, Shijie Li, Zuxuan Wu, and Weiyao Lin.                  Rabbat, Vasu Sharma, Gabriel Synnaeve, Hu Xu, Hervé
     VidLaDA: Bidirectional diffusion large language models for                Jégou, Julien Mairal, Patrick Labatut, Armand Joulin, and
     efficient video understanding. In Proceedings of the 43rd In-             Piotr Bojanowski. DINOv2: Learning robust visual features
     ternational Conference on Machine Learning, pages 41094–                  without supervision. Transactions on Machine Learning Re-
     41124. PMLR, 2026. 2, 3                                                   search (TMLR), 2024. 3
[10] James Hong, Haotian Zhang, Michaël Gharbi, Matthew                  [21] Kishore Papineni, Salim Roukos, Todd Ward, and Wei-Jing
     Fisher, and Kayvon Fatahalian. Spotting temporally precise,               Zhu. BLEU: a method for automatic evaluation of machine
     fine-grained events in video. In Proceedings of the Euro-                 translation. In Proceedings of the 40th Annual Meeting of
     pean Conference on Computer Vision (ECCV), pages 33–51,                   the Association for Computational Linguistics (ACL), pages
     2022. 2                                                                   311–318, 2002. 6
[11] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-             [22] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and
     Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen.                    Weidi Xie. MatchTime: Towards automatic soccer game
     LoRA: Low-rank adaptation of large language models. In In-                commentary generation. In Proceedings of the Confer-
     ternational Conference on Learning Representations (ICLR),                ence on Empirical Methods in Natural Language Processing
     2022. 5                                                                   (EMNLP), pages 1671–1685, 2024. 3
[12] Chin-Yew Lin. ROUGE: A package for automatic evalua-                 [23] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng
     tion of summaries. In Text Summarization Branches Out:                    Wang, and Weidi Xie. Towards universal soccer video un-
     Proceedings of the ACL-04 Workshop, pages 74–81, 2004. 6                  derstanding. In Proceedings of the IEEE/CVF Conference
[13] Hongda Liu, Yunfan Liu, Min Ren, Hao Wang, Yunlong                        on Computer Vision and Pattern Recognition (CVPR), pages
     Wang, and Zhenan Sun. Revealing key details to see differ-                8384–8394, 2025. 3
     ences: A novel prototypical perspective for skeleton-based           [24] Jeff Sackmann. The tennis abstract match charting project.
     action recognition. In Proceedings of the IEEE/CVF Confer-                https://github.com/JeffSackmann/tennis_
     ence on Computer Vision and Pattern Recognition (CVPR),                   MatchChartingProject, 2013. CC BY-NC-SA 4.0.
     pages 29248–29257, 2025. 2                                                Accessed: 2026-11. 5
[14] Ziyu Liu, Hongwen Zhang, Zhenghao Chen, Zhiyong Wang,                [25] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. FineGym:
     and Wanli Ouyang. Disentangling and unifying graph con-                   A hierarchical video dataset for fine-grained action under-
     volutions for skeleton-based action recognition. In Proceed-              standing. In Proceedings of the IEEE/CVF Conference on
     ings of the IEEE/CVF Conference on Computer Vision and                    Computer Vision and Pattern Recognition (CVPR), 2020. 2
     Pattern Recognition (CVPR), pages 143–152, 2020. 2                   [26] Lei Shi, Yifan Zhang, Jian Cheng, and Hanqing Lu.
[15] Zhaoyu Liu, Kan Jiang, Murong Ma, Zhe Hou, Yun Lin, and                   Skeleton-based action recognition with directed graph neu-
     Jin Song Dong. F3 Set: Towards analyzing fast, frequent, and              ral networks. In Proceedings of the IEEE/CVF Conference
     fine-grained events from videos. In International Conference              on Computer Vision and Pattern Recognition (CVPR), pages
     on Learning Representations (ICLR), 2025. 2, 4, 5, 6                      7912–7921, 2019. 2
[16] Zhaoyu Liu, Kan Jiang, Murong Ma, Zhe Hou, Yun Lin, and              [27] Ramakrishna Vedantam, C. Lawrence Zitnick, and Devi
     Jin Song Dong. Few-shot precise event spotting via uni-                   Parikh. CIDEr: Consensus-based image description evalu-
     fied multi-entity graph and distillation. In Proceedings of               ation. In Proceedings of the IEEE Conference on Computer
     the AAAI Conference on Artificial Intelligence, pages 7422–               Vision and Pattern Recognition (CVPR), pages 4566–4575,
     7430, 2026. 2                                                             2015. 6
[17] Zhaoyu Liu, Xi Weng, Lianyu Hu, Zhe Hou, Kan Jiang,                  [28] Weiyun Wang et al. InternVL3.5: Advancing open-source
     Jin Song Dong, and Yang Liu. TennisExpert: Towards                        multimodal models in versatility, reasoning, and efficiency.
     expert-level analytical sports video understanding. arXiv                 arXiv preprint arXiv:2508.18265, 2025. 2
     preprint arXiv:2603.13397, 2026. 2, 3, 4, 5, 6                       [29] Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and Wen-
[18] Yifan Mei, Qinglin Shi, Changli Wu, Jiayuan Rao, Jiayi Ji,                Chih Peng. ShuttleSet: A human-annotated stroke-level sin-
     and Liujuan Cao. TennisVAR: A stroke-evidence-grounded                    gles dataset for badminton tactical analysis. In Proceedings
     multimodal large language model for tactical reasoning in                 of the ACM SIGKDD Conference on Knowledge Discovery
     tennis videos. arXiv preprint arXiv:2608.12920, 2026. 3                   and Data Mining (KDD), 2023. 2
[19] Hassan Mkhallati, Anthony Cioppa, Silvio Giancola,                   [30] Artur Xarles, Sergio Escalera, Thomas B. Moeslund, and Al-
     Bernard Ghanem, and Marc Van Droogenbroeck.                               bert Clapés. T-DEED: Temporal-discriminability enhancer
     SoccerNet-Caption: Dense video captioning for soccer                      encoder-decoder for precise event spotting in sports videos.
     broadcasts commentaries. In Proceedings of the IEEE/CVF                   In Proceedings of the IEEE/CVF Conference on Computer
     Conference on Computer Vision and Pattern Recognition                     Vision and Pattern Recognition (CVPR) Workshops, pages
     (CVPR) Workshops, pages 5074–5085, 2023. 3                                3410–3419, 2024. 2
[20] Maxime Oquab, Timothée Darcet, Théo Moutakanni, Huy                [31] An Yang et al. Qwen3 technical report. arXiv preprint
     Vo, Marc Szafraniec, Vasil Khalidov, Pierre Fernandez,                    arXiv:2505.09388, 2025. 3
     Daniel Haziza, Francisco Massa, Alaaeldin El-Nouby, Mah-             [32] Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie.
     moud Assran, Nicolas Ballas, Wojciech Galuba, Russell                     SoccerMaster: A vision foundation model for soccer under-


                                                                     10

     standing. In Proceedings of the IEEE/CVF Conference on
     Computer Vision and Pattern Recognition (CVPR), 2026. 3
[33] Ling You, Wenxuan Huang, Xinni Xie, Xiangyi Wei,
     Bangyan Li, Shaohui Lin, Yang Li, and Changbo Wang.
     TimeSoccer: An end-to-end multimodal large language
     model for soccer commentary generation. In Proceedings
     of the ACM International Conference on Multimedia (ACM
     MM), 2025. 3
[34] Yuanhan Zhang, Jinming Wu, Wei Li, Bo Li, Zejun Ma, Zi-
     wei Liu, and Chunyuan Li. LLaVA-Video: Video instruction
     tuning with synthetic data. Transactions on Machine Learn-
     ing Research (TMLR), 2025. arXiv:2410.02713. 2
[35] Yuxuan Zhou, Xudong Yan, Zhi-Qi Cheng, Yan Yan, Qi Dai,
     and Xian-Sheng Hua. BlockGCN: Redefine topology aware-
     ness for skeleton-based action recognition. In Proceedings of
     the IEEE/CVF Conference on Computer Vision and Pattern
     Recognition (CVPR), pages 2049–2058, 2024. 2




                                                                     11
