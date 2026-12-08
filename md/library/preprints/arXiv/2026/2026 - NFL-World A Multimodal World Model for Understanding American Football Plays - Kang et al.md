<!-- source: library/preprints/arXiv/2026/2026 - NFL-World A Multimodal World Model for Understanding American Football Plays - Kang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.10827 -->
<!-- authors: Haisen Kang, Chen Xu, Michael J. Lopez, Ronald Yurko, Chenyan Xiong -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-08; equations, tables and figures are NOT preserved - consult the PDF for those -->

# NFL-World: A Multimodal World Model for Understanding American Football Plays

                                        Preprint.




                                        NFL-W ORLD : A M ULTIMODAL W ORLD M ODEL FOR
                                        U NDERSTANDING A MERICAN F OOTBALL P LAYS
                                         Haisen Kang1,∗ , Chen Xu1,∗ , Michael J. Lopez2 , Ronald Yurko1 , Chenyan Xiong1
                                         1
                                           Carnegie Mellon University 2 National Football League
                                         ∗
                                           Equal contribution



                                                                                       A BSTRACT

                                                    We introduce NFL-World, a multimodal world model for American football that
arXiv:2612.10827v1 [cs.LG] 7 Dec 2026




                                                    learns compact, predictive game-state representations from synchronized video and
                                                    player tracking. NFL-World first learns modality-specific representations through
                                                    temporal prediction and compresses them into latent tokens. It then interleaves these
                                                    tokens in a causal transformer trained to predict successive modality representations,
                                                    integrating player interactions and visual context into a shared predictive state.
                                                    Experiments show that NFL-World achieves the best overall performance among
                                                    the evaluated methods in play classification, similar-play retrieval, and player-
                                                    motion forecasting. Further analyses show that video complements tracking to
                                                    improve tactical understanding, retrieval, and long-horizon forecasting, and that
                                                    compression substantially reduces fusion computation without sacrificing play-
                                                    understanding performance.


                                        1    I NTRODUCTION

                                        American football is the most popular sport to watch in the
                                        US (Jones, 2024), and analytics plays a big role in how teams                  83 Lockette    21 Butler

                                        evaluate and improve their game. At the heart of this research                 Video                  Tracking
                                                                                                             (a) Initial alignment
                                        is understanding how a play unfolds, since knowing what hap-
                                        pened in a game helps teams to analyze how player motion and          83                 21
                                                                                                                                         83              21
                                        positioning lead to the very outcome, either good or bad (NFL
                                        Football Operations, n.d.). These analyses are becoming pos-
                                                                                                             (b) Blocking develops
                                        sible for statistical and machine learning models given the
                                        increasingly rich data sources, specifically, video data and          83                 21           83        21
                                        tracking data. Tracking captures the geometric movements of
                                        every player and the ball, while video adds visual cues about
                                                                                                             (c) Interception
                                        how they act and interact.                                                    21
                                                                                                               83                                  83    21
                                        Existing work in football analytics has used video to recognize
                                        offensive formations (Atmosukarto et al., 2013) and tracking                                      Interception?
                                                                                                                                           Reception?
                                        data to identify defensive coverage (Dutta et al., 2020), predict
                                        tackle locations, and estimate player movements (Ranasaria &
                                        Vabishchevich, 2025; Ohkawa, 2026). However, most of these           Figure 1: Seattle’s final offensive
                                        methods learn representations for a single task from a single        play in Super Bowl XLIX: Butler in-
                                        modality. This is limited since training for an individual task      tercepts the pass intended for Lock-
                                        will produce representations that could hardly transfer across       ette.
                                        tasks, and using a single modality would omit the unique and
                                        complementary information from the other.
                                        For example, understanding the interception in Figure 1 requires following how routes, blocking,
                                        and defensive responses unfold together to produce the outcome. Tracking describes these evolving
                                        movements. Video helps distinguish a catch from an interception and provides cues about players’
                                        actions and intent that may help anticipate what happens next. The central challenge is therefore to
                                        learn one representation from both modalities that captures the current game state and how it evolves,
                                        so that it supports both tactical understanding and motion forecasting.


                                                                                              1
Preprint.




A multimodal world model is a perfect fit for this challenge. According to Ha & Schmidhuber
(2018), LeCun (2022), and Assran et al. (2025), a world model is defined as a model that learns a
compact state of its environment and predicts how that state evolves. In football, the environment, or
state, is the play we observe through synchronized tracking and video. To predict the next state, the
representation not only has to serve as a good prediction prior for motion forecasting, but it also has
to keep track of the movements and interactions that decide what happens next, which makes it also a
good source of tactical understanding.
We propose NFL-World, a multimodal world model that combines learned token compression with
causal multimodal prediction to learn compact predictive states from synchronized tracking and video.
Following the joint-embedding predictive architecture framework (Assran et al., 2023; Bardes et al.,
2024), we train the model in two stages:
• Stage 1: Modality-specific compression. We learn compact latent tokens within each modality
  through temporal prediction. This provides pretrained representations for fusion while keeping its
  token budget small.
• Stage 2: Causal multimodal fusion. We freeze the modality encoders and compressors and train
  a causal transformer on the interleaved tokens. The transformer predicts current-window video
  representations from tracking and past context, and next-window tracking representations from the
  combined multimodal context.
We evaluate NFL-World on data from the 2025 NFL season using three tasks. (1) Play classifica-
tion identifies tactical attributes and outcomes, such as formations, defensive coverage, and pass
completion, (2) similar-play retrieval finds plays with similar offensive or defensive structure, and
(3) player-motion forecasting predicts player trajectories over the following second and, through
autoregressive rollout, over longer horizons. NFL-World achieves the best overall performance
among the evaluated methods across these three tasks, supporting the use of its learned states for both
play understanding and prediction.
Beyond overall task performance, our experiments provide three empirical insights. (1) Fusion
improves over the tracking-only model on most classification tasks, such as contested catches and
run-pass options. It also helps defensive retrieval and long-horizon forecasting, suggesting video
provides cues about players’ actions that tracking geometry omits. (2) Our compression experiments
suggest that compression not only improves fusion-training efficiency but also suppresses redundant
detail, which makes the retained structure easier to predict. (3) The compact autoregressive model
appears to be data-limited, given that each increase in training data improves performance.
Our contributions are threefold:
• We propose NFL-World, a multimodal world model that learns shared predictive game states from
  synchronized tracking and video through cross-modal and temporal prediction.
• We show that token compression substantially reduces fusion-training computation, while
  further analysis indicates that representation quality is maintained or improved.
• We demonstrate the best overall performance among the evaluated methods across play classifi-
  cation, similar-play retrieval, and player-motion forecasting, and show that video complements
  tracking to improve play understanding, tactical retrieval, and long-horizon forecasting.

2   R ELATED W ORK
Football analytics. Research on American football has mostly focused on task-specific methods
using a single modality. For instance, tracking-based approaches work on identifying defensive
coverage (Dutta et al., 2020), estimating within-play value (Yurko et al., 2020), predicting tackle
locations (Ranasaria & Vabishchevich, 2025), and forecasting player trajectories (Ohkawa, 2026).
Video-based approaches, on the other hand, include methods like recognizing offensive formations
from game videos (Atmosukarto et al., 2013). These approaches typically model tracking or video
separately, which leaves the complementary information uncombined. The same holds for general
sports models. Sports-Traj (Xu & Fu, 2025) and JointDiff (Capellera et al., 2026) model multi-agent
trajectories, and SoccerMaster (Yang et al., 2026) learns from video. In soccer, TrajSV combines
video-derived trajectories with visual features through contrastive learning (Wang et al., 2026).


                                                  2
Preprint.




However, its evaluations focus on understanding observed events rather than forecasting future player
motion. This leaves open how to learn a shared predictive state from synchronized tracking and video
that supports both play understanding and forecasting, which is the focus of NFL-World.

Multimodal prediction. We build on multimodal prediction, which uses complementary observa-
tions to learn representations for understanding and generation. Two recent examples are MJEPA,
which predicts features within and across audio and video (Teotia et al., 2026), and Epona, which
jointly predicts driving video and ego trajectories (Zhang et al., 2025). Football poses a different
problem: it pairs the joint configuration of many interacting players with shared third-person video.
Tracking explicitly describes individual players, whereas video presents their actions together in a
less structured scene. By comparison, an ego trajectory describes only a single agent, and pairing
audio with video is quite unlike pairing tracking with video. To address this mismatch, NFL-World
first applies modality-specific encoding and compression and then uses predictive fusion to connect
player geometry with the shared visual context.

World models. World models provide a basis for predicting how scenes evolve, and existing ones
vary largely in how they treat control and in their prediction targets. Specifically, Dreamer and Motus
learn how dynamics evolve, given an action from the agent (Hafner et al., 2025; Bi et al., 2026). In
football, however, there are no annotations for the controls behind player movements, and having
them inferred from evidence we have is extremely difficult. This leads to actionless world models like
V-JEPA, which learns through bidirectional masked feature prediction (Bardes et al., 2024). However,
adapting it to forecasting would mean giving up this bidirectionality for leakage prevention. Other
world models like Cosmos perform well at generating future videos (NVIDIA et al., 2025a), which
is unnecessary and not the task football is interested in. NFL-World learns directly from observed
tracking and video through causal interleaved prediction of compact latent states, requiring neither
explicit control inputs nor future-frame reconstruction.

3     M ETHOD

In this section, we present the problem formulation and describe NFL-World’s architecture and
training objectives. Figure 2 summarizes the architecture and two-stage training procedure.

3.1   P ROBLEM FORMULATION

For each football play p, we represent it as a sequence of synchronized video and tracking observations,
                Tp
p = {(vt , xt )}t=1 , where t indexes one-second windows and Tp is the number of windows in the
play. Here, vt denotes the video clip for window t, while xt contains the corresponding tracking
measurements for all players and the ball. From these observations, we aim to learn a multimodal
state st = Fθ (v≤t , x≤t ) that summarizes the observed play history and supports prediction of
subsequent player motion. We learn this state through cross-modal and temporal prediction without
using downstream task labels. We evaluate the resulting states on three tasks: play classification,
similar-play retrieval, and player-motion forecasting.

3.2   O UR M ETHOD : NFL-W ORLD

Overall framework. Given the video and tracking history of a play, NFL-World computes the
game state in three steps:
                           st = Fθ (v≤t , x≤t ) = [Tf ◦ C ◦ E] (v≤t , x≤t )t .                      (1)
The encoders E process each modality separately, the compressors C summarize the resulting features
into a few latent tokens, and the fusion transformer Tf causally fuses the interleaved tokens across
modalities and time. The subscript t takes the outputs at the current window.

Modality-specific encoding E. We first extract features hm
                                                         t from each modality m ∈ {x, v}, using
that modality’s observations up to window t. Here, hm
                                                    t represents modality-specific features before
multimodal fusion.


                                                   3
Preprint.




next-window                  x                      v                  predicted
   prediction             zet+1                  zet+1                                         x
                                                                                       zbtv zbt+1
                                                                       next token

                Causal predictor      Causal predictor
                                                                                                    game state
   one token                 x                       v
 per window
                            z≤t                     z≤t                  last hidden layer

                                                                    Fusion transformer                    Task readers
                  Compressor            Compressor
                                                                                                         Play classification
                Tracking encoder       Video encoder                                                   Similar-play retrieval
                                                                                                     Player-motion forecasting




                                                          window     t−2       t−1           t
      Stage 1: modality-specific temporal prediction        Stage 2: multimodal predictive fusion

Figure 2: NFL-World architecture and staged learning. Encoders represent tracking and video.
Compressors reduce each modality to compact tokens, pretrained by next-window prediction (Stage 1).
Interleaved causal fusion predicts current video and next-window tracking (Stage 2), and the hidden
states of its last layer form the game state used by the task readers. Dashed tokens are predictions.
The figure shows one token per window for each modality, and token budgets vary by task.

• For tracking, we project each entity’s measurements within a window into a token and add identity,
  temporal, and spatial embeddings. The tracking encoder Ex uses block-causal attention to capture
  interactions among entities in the current and preceding windows, while maintaining consistent
  entity slots across time.
• For video, a football-adapted V-JEPA 2.1 encoder (Mur-Labadia et al., 2026) extracts spatiotemporal
  patch features. It processes each clip independently, using bidirectional attention only within the
  observed window.

Token compression C. To support efficient processing of the history states, we compress each
modality’s features into latent token blocks ztm = Cm (hm t ), m ∈ {x, v}. Each compressor uses
learned queries and summarizes features through cross-attention (Jaegle et al., 2021). These com-
pressed token blocks serve two roles: inputs to multimodal fusion and targets for predictive learning.
For tasks requiring player correspondence, we retain the individual tracking features by bypassing
tracking compression.1

Causal multimodal fusion Tf .          We arrange the latent blocks into one interleaved sequence,
                                         z≤t = (z1x , z1v , . . . , ztx , ztv ).
The fusion transformer projects the blocks to a common width through modality-specific input
adapters and attends over the sequence causally:
                                   sm
                                    t = [Tf (z≤t )](t,m) ,            st = [sxt ; svt ].                                     (2)
The output sxt at the tracking block of window t has seen the current tracking and all earlier windows.
The output svt at the video block has also seen the current video. The game state st joins the two
along the token dimension.

3.3       O BJECTIVE O PTIMIZATION

Overall training. We train NFL-World in two stages, both in latent space and without reconstructing
raw observations or using downstream task labels. In Stage 1, we train each modality by temporal
      1
    Each of the 23 entity tokens already summarizes one entity’s ten frames in the window, so “bypassing”
means only that these tokens are not merged further.


                                                           4
Preprint.




prediction with Lm . In Stage 2, we freeze the modality branches and train the fusion transformer
by multimodal prediction with Lf , so fusion builds on predictive modality representations while its
inputs and targets stay fixed. Algorithm 1 summarizes the training procedure.

Modality-specific prediction loss Lm . For each modality, we train a causal predictor Qm that
reads the tokens observed so far and predicts the next window’s tokens, zet+1
                                                                          m          m
                                                                              = Qm (z≤t ). The targets
z̄t+1 come from an exponential-moving-average (EMA) branch:
  m
                                                                                
                    Lm = MAE zet+1 x          x
                                       , sg(z̄t+1                 v
                                                  ) + MAEnorm zet+1         v
                                                                     , sg(z̄t+1 ) ,                (3)
where sg is the stop-gradient and norm normalizes each predicted and target token across feature
channels. The reason for using an EMA branch is that it changes more slowly than the online branch,
which gives a stable prediction target for preventing representation collapse (Grill et al., 2020; Assran
et al., 2023). Additionally, we also make sure targets use observations only up to their window, so
as to keep them causal.

Multimodal prediction loss Lf . On top of these representations, we train the fusion network to
predict successive blocks in the interleaved sequence: zbtv = Pv (sxt ) and zbt+1
                                                                                x
                                                                                   = Px (svt ), where
Pv and Px are modality-specific prediction heads. The first prediction estimates current video
from tracking and prior multimodal history, and the second predicts next-window tracking after
incorporating current video. Together, these complementary objectives encourage cross-modal
correspondence and temporal prediction:
                                                                                
                   Lf = MSEnorm (b   ztv , sg(ztv )) + MSEnorm zbt+1
                                                                 x         x
                                                                     , sg(zt+1 ) .                (4)
In this stage, we take both the observed conditioning tokens and the fixed targets from the frozen
modality branches. To keep the fusion transformer from relying on a single modality, we apply
modality dropout (Neverova et al., 2016), occasionally replacing one conditioning stream with
learned null tokens while keeping the original targets. During training, we never feed predictions
back as conditioning inputs, but at evaluation we can roll the model out autoregressively by
feeding its predicted tracking tokens back as inputs. We average the losses over valid windows
and count next-window terms only where a subsequent window exists. Appendix A gives further
implementation details, including the EMA updates.

4         E XPERIMENTS
In this section, we evaluate the quality of NFL-World’s game-state representations and its ability to
learn play dynamics. We first compare downstream performance with baselines (RQ1) and examine
component robustness (RQ2). We then analyze how modality fusion, compression, and data/model
scaling affect performance in RQ3–RQ5, respectively.

4.1        E XPERIMENTAL SETUP

Dataset. We work with tracking, synchronized sideline video, and play annotations from the 2025
NFL season. The 270 games are split by game into 242 training, 14 validation, and 14 test games, so
the three splits hold approximately 16.7k, 916, and 966 plays. For tracking, we have all 22 players
and the ball at 10 Hz, with field coordinates, speed, acceleration, movement direction, and body
orientation. The labels we evaluate on, such as pass completion, defensive coverage, and player
routes, come from play-by-play records and charting annotations, and Appendix B.1 gives their
definitions and sources.

Evaluation protocol. Each task uses a reader, a small network trained on top of the learned represen-
tations. Reader training, metric definitions, task weights, and the similarity rubric are in Appendix B.
• Play classification. An attentive reader with one learned query per task predicts eleven tactical
  attributes and outcomes. The modality encoders stay frozen, and the compressors and fusion trunk
  are lightly tuned with the reader.2 We report macro-F1 for each task and a weighted overall score
  in which pass length and pass location count half.
      2
          For the frozen-representation results, see Appendix D.1.


                                                           5
Preprint.




Algorithm 1 Staged predictive learning of NFL-World
Require: Synchronized tracking and video; football-adapted video encoder.
    Stage 1: Modality-specific temporal prediction
 1: Initialize EMA copies of the trainable encoders and compressors (video encoder frozen).
 2: for each modality m ∈ {x, v}, repeating over minibatches do
 3:     Compute online tokens ztm and detached EMA targets z̄t+1          m
                                                                              .
 4:                m
        Predict zet+1  = Qm (z≤t  m
                                    ) and compute the corresponding term of Lm .
 5:     Update the modality’s trainable parameters, including its predictor.
 6:     Update its EMA encoder/compressor copies.
 7: end for
    Stage 2: Multimodal predictive fusion
 8: Freeze the trained modality encoders and compressors.
 9: for each paired minibatch do
10:      Compute and interleave z = (z1x , z1v , . . . , zTxp , zTvp ), and keep the original tokens as targets.
11:      Apply modality dropout to a conditioning copy of z.
12:      Apply Tf with causal attention between modality blocks to obtain sxt , svt .
13:      Predict zbtv = Pv (sxt ) and zbt+1
                                        x
                                            = Px (svt ).
14:      Minimize Lf , updating fusion, input adapters, learned null tokens, and prediction heads.
15: end for


• Similar-play retrieval. A late-interaction reader (Khattab & Zaharia, 2020) with Sinkhorn player
  matching (Cuturi, 2013) ranks the database plays for each query play. We score the ranking against
  an annotation-derived similarity rubric with nDCG (Järvelin & Kekäläinen, 2002) and Precision at
  ranks 1 and 10. Precision counts only matches in the highest rubric grade, and nDCG also credits
  partial matches.
• Player-motion forecasting. A coordinate reader predicts each player’s position after the obser-
  vation cutoff. We report coordinate RMSE in yards over valid player frames, excluding the ball,
  for each of the first four seconds. Four seconds is the last full second the direct baselines predict.
  Beyond the first second, we roll the model forward autoregressively and replace all video after the
  cutoff with the learned null token (Appendix B.5).

Baselines. We compare NFL-World with task-specific methods and with general video foundation
models. Appendix C gives the preprocessing and fitting details of every baseline.

• Play classification. The tracking baselines are BDB, adapted from the winning solution of the
  NFL Big Data Bowl 2026 prediction competition (Ohkawa, 2026), and STT, the Sports Tracking
  Transformer (Ranasaria & Vabishchevich, 2025). The vision-language baselines are the InternViT
  encoder of InternVL2.5 (Chen et al., 2024) and Qwen3-VL-2B (Bai et al., 2025). The world-
  model baselines are V-JEPA 2.1 (Mur-Labadia et al., 2026), Cosmos-Predict2.5-2B (NVIDIA
  et al., 2025b), and the Wan2.2-5B video backbone of Motus (Bi et al., 2026). We also report a
  majority-class predictor. BDB and the video baselines are read by attentive readers on frozen
  features, and STT follows its own end-to-end supervised recipe.
• Similar-play retrieval. We compare with Chalkboarding (Sha et al., 2016), which retrieves plays
  by aligning player trajectories, with play2vec (Wang et al., 2019), which learns representations of
  trajectory sequences, and with random ranking. We also train our late-interaction reader on raw
  tracking features, which separates the contribution of the representation from that of the reader.
• Player-motion forecasting. We compare with BDB, STT, constant-velocity extrapolation, and co-
  ordinate heads fitted to frozen features of Qwen3-VL-2B, InternVL3.5-2B (Wang et al., 2025), the
  public V-JEPA 2.1, Cosmos-Predict2.5-2B, and Motus. We also train Sports-Traj (Xu & Fu, 2025)
  on our data. The video heads read features from two observed seconds, with no frames after the fore-
  cast cutoff and one head per future second. BDB, STT, and Sports-Traj predict all horizons directly.

Implementation. We use a football-adapted V-JEPA 2.1 ViT-B/16 video encoder and a six-layer
fusion transformer of width 512. For classification, each modality is compressed to one token per
second. Retrieval and forecasting keep one tracking token for each player and the ball, plus one
video token per second, to preserve player correspondence. Checkpoints and downstream readers are
selected by validation performance. Training and reader details are in Appendices A and B.


                                                             6
Preprint.




Table 1: Downstream performance on held-out test games. (a) Classification macro-F1 (%) for each
task and the weighted overall score. (b) Similar-play retrieval. (c) Player-motion forecasting as
coordinate RMSE in yards, where lower is better. We mark the best result in bold and abbreviate
formation as Form., pass completion as Pass comp., run-pass option as RPO, and quarterback outside
the pocket as Out pocket.
(a) Play classification

                                 Tactical attributes       Passing attributes        Outcomes and contact

                                   Man/                 Pass Pass Out     Pass      QB Cont.
Method                       Form. zone RPO             len. loc. pocket comp. Sack hit catch Penalty                 Overall

Majority                     40.7 38.7 48.5             43.8 19.3 46.6          36.8 47.9 44.7 45.9       49.7         43.09
BDB                          99.6 80.2 76.2             92.0 88.3 89.0          90.1 85.8 88.0 65.9       51.5         81.65
STT                          98.8 81.2 76.5             90.5 84.4 88.8          93.7 85.7 77.2 45.7       49.6         78.46
InternVL2.5 (InternViT)      94.6 72.6 57.5             76.8 50.0 69.1          70.8 62.0 63.3 50.3       49.7         65.33
Qwen3-VL-2B                  92.7 74.6 61.2             77.4 52.3 73.3          76.9 65.0 68.1 57.8       46.2         68.07
V-JEPA 2.1 (public ViT-B) 95.6 73.5 68.9                83.3 77.6 73.8          77.8 70.8 65.0 48.1       49.7         70.36
Cosmos-Predict2.5-2B      90.0 74.1 64.8                83.9 74.8 73.4          75.8 66.1 63.2 53.8       43.8         68.44
Motus (Wan2.2-5B video) 88.6 67.8 62.5                  79.7 76.6 69.0          71.2 64.9 62.1 51.9       46.3         66.25
NFL-World                    99.9 83.5 80.5             91.7 91.5 89.9          89.1 96.6 85.7 65.0       52.9         83.47

(b) Similar-play retrieval

                                                            Defense                                  Offense
                                             nDCG                     Precision            nDCG                Precision
Method                                      @1         @10          @1      @10           @1       @10           @1     @10
Random                                      .078       .085        .004     .004          .053     .054        .005     .005
play2vec                                    .083       .092        .003     .006          .077     .073        .012     .007
Chalkboarding                               .331       .309        .069     .049          .302     .258        .167     .101
Raw tracking: late interaction              .216       .201        .052     .032          .308     .277        .152     .110
NFL-World: late interaction                 .553       .515        .395     .309          .497     .448        .324     .235

(c) Player-motion forecasting
                                                                          Cosmos
        Constant         Sports-        Qwen3-VL InternVL3.5 V-JEPA 2.1 Predict
Horizon velocity BDB STT Traj NFL-World    2B         2B     public ViT-B 2.5-2B Motus
   1s       .3786   .2517 .325      1.454          .1685            .333          .332           .334       .323       .326
   2s       1.640    .830 1.179     2.250           .854           1.379          1.412          1.365      1.385      1.393
   3s       3.344   1.955 2.371     3.783          1.943           2.786          2.740          2.723      2.758      2.773
   4s       4.954   3.223 3.603     5.051          3.143           3.999          4.048          3.997      4.018      4.039


4.2     RQ1: H OW WELL DOES NFL-W ORLD PERFORM ON DOWNSTREAM TASKS ?

NFL-World’s compact predictive states support both play understanding and forecasting (Table 1),
and we highlight three findings below.
• NFL-World classifies plays best overall. It reaches the highest weighted macro-F1, and its gains
  cover tactical attributes as well as play outcomes (Table 1a). Since NFL-World also outperforms
  the tracking, video, and vision-language baselines, we take this as a sign that compact multimodal
  states capture information useful across different football-understanding tasks.
• NFL-World retrieves the most similar plays on both offense and defense. Its late-interaction
  reader achieves the highest scores for offense and defense, ahead of all baselines (Table 1b). The
  same reader trained on raw tracking stays far behind, so the gain comes from the representation


                                                               7
Preprint.




  rather than from the reader. These results suggest that NFL-World’s representation geometry
  captures tactical relationships that a player-level matching reader can recover.
• NFL-World forecasts player motion best at every horizon but one. At the next second, its error
  is about a third lower than that of BDB, the strongest baseline, and its lead over the other baselines
  grows with the horizon (Table 1c). The one exception is BDB at two seconds. A coordinate reader
  trained on the frozen states can therefore recover motion over the next second and beyond from
  states learned through latent prediction.3
Together, these results show that one set of learned states serves classification, retrieval, and
forecasting.

4.3       RQ2: H OW DO FUSION ARCHITECTURE AND TRAINING CHOICES AFFECT
          REPRESENTATION QUALITY ?

Fusion architecture. Interleaved predictive fusion gives the strongest classification among the
fusion designs we compare (Figure 3a). All designs build on the same pretrained modality representa-
tions. Joint prediction combines the current modalities to predict both next-window representations.
Gated cross-attention, as in Flamingo (Alayrac et al., 2022), lets tracking tokens query video, and a
learned tanh gate scales the update added to the tracking state. The near-zero pretrained gate suggests
that this variant degrades to a tracking-only model. Late concatenation joins the modality tokens
directly in the classification reader. These comparisons favor interleaved predictive exchange among
the evaluated fusion designs.

Fusion training recipe.       We next examine how the training recipe supports predictive multimodal
representations.
• Cross-modal prediction and regularization. Removing the video-prediction target reduces classi-
  fication performance (Figure 3a). With the same trained predictor, combining tracking and video
  history produces substantially lower video-prediction loss than either input alone (Figure 3b), show-
  ing video-target prediction as a way to encourage the learned state to incorporate complementary
  multimodal information. Removing modality dropout also reduces classification performance,
  supporting its role as an additional regularizer.
• Staged learning. In a separate from-scratch experiment, we jointly optimize the modality encoders,
  compressors, and fusion model without first training each modality individually. These results
  motivate staged training: joint end-to-end learning yields weak classification performance and no
  sustained advantage over copying the current latent representation unchanged as the next-window
  prediction (Figure 3c).
Architecture definitions, training settings, and predictive diagnostics are detailed in Appendix E.

4.4       RQ3: D OES MULTIMODAL FUSION HELP, AND WHY ?

Fusion improves over tracking alone in classification, retrieval, and long-horizon motion forecasting
(Table 2).4 We compare the fusion model with two counterparts. The tracking-only model is the
Stage 1 tracking model without fusion. The video-nulled model is the same fusion model with every
video token replaced by the learned null token.
• Fusion helps classification and retrieval. It scores best on classification and on both offensive
  and defensive retrieval, with larger gains for defense (Table 2a,b).
• Fusion helps long-horizon forecasting. In rollout, it improves over the tracking-only model
  from three seconds onward, as visual cues about players’ actions and intent matter more at longer
  horizons (Table 2c). Nulling the observed video increases error at every horizon, and the difference
  is statistically significant at each (Appendix D.2).

      3
      We also fit a forecasting reader on the public Football-U dataset used by Sports-Traj, keeping NFL-World
frozen (Appendix D.4).
    4
      Additional classification results and protocol: Appendix D.1, Table D1. Multi-seed rollout results and 95%
confidence intervals: Appendix D.2, Table D2.


                                                       8
Preprint.




(a) Fusion choices                                                   (b) Video prediction                                             (c) From-scratch
                                                                                                                                          joint training




                                                                     Video prediction loss
               Interleaved                            83.47                                         0.199




                                                                                                                                       Loss ratio to copying
                                                                                                               0.196
                                                                                             0.2                                                               3
            Joint prediction          82.26
                     Gated            82.27 near-zero
                                            (−0.031)
                                                      gate
                                                                                                                                                               2
                                                                                                                                                                             Macro-F1 ≈ 56%
               Late concat.           82.30                                                  0.1                        0.075
            No video target             82.46                                                                                                                  1
                                                                                                                                                                       Copying = 1
                No dropout             82.41                                                  0
                                                                                                   Tracking Video       Both                                   0
                                 82           83           84                                        only   only                                                   0           5            10
                                Weighted macro-F1 (%) ↑                                               Inputs to predictor                                                    Epoch

Figure 3: Fusion design and training diagnostics. (a) Classification macro-F1 by fusion design
and training removal. (b) Video-prediction loss during training with tracking, video, or both as input.
(c) Prediction loss relative to copying the current latent in from-scratch joint training, with the final
macro-F1 annotated.

Figure 4 shows plays where visual evidence changes the prediction.

Case studies: why does multimodal fusion help? Multimodal fusion helps because video reveals
physical actions and outcomes that similar tracking patterns can leave ambiguous (Figure 4). In (a),
the nearby paths of the receiver and defender indicate close coverage, but video shows the defender
challenging the receiving action. In (b), converging paths do not establish possession, whereas video
supplies evidence of a completed reception. In (c), the trajectories of the quarterback and running back
leave ball handling ambiguous, and video provides visual evidence of their actions as they separate.
Fusion correctly identifies this non-RPO play, whereas the video-nulled model predicts RPO.

4.5           RQ4: D OES COMPRESSION HELP, AND WHY ?

Compression makes fusion far cheaper and keeps or improves play understanding, as long as each
task keeps the structure it needs. We vary the number of tracking tokens with one video token per
second, and the number of video tokens with one tracking token for each player and the ball. We then
measure classification, retrieval, and next-second forecasting (Figure 5a,b).

• Quality is kept or improved. The smallest configuration classifies best, and compact video gives
  stronger defensive retrieval than dense video features. The exception is next-second forecasting,
  which suffers under aggressive tracking compression because the coordinate reader needs a separate
  motion state for each player.

                    (a) Contested catch                           (b) Pass completion                                             (c) Run–pass option
                          Ground truth: Yes                               Ground truth: Yes                                                        Ground truth: No
                   Douglas #3                              Addison #3                                                       Smith #7
 Tracking




                   Alford #20                              Ringo #7                                                         Jeanty #2
                   5 yd                                    5 yd                                                                 5 yd

                   +3.50 s                                 +2.75 s                                   +3.50 s                +0.25 s                                       +1.50 s
  Video




                          ATL–NE · Q2 0:47                                     PHI–MIN · Q4 3:45                                                         LV–IND · Q2 4:03
                                              % = P(yes)                                                       % = P(yes)                                                            % = P(yes)
             Fusion                      Yes (74.2%)       Fusion                                           Yes (98.7%)     Fusion                                               No (3.4%)
             Tracking / BDB                   No / No      Tracking / BDB                                        No / No    Tracking / BDB                                        Yes / Yes
             Video nulled                 No (48.5%)       Video nulled                                      No (40.6%)     Video nulled                                        Yes (89.6%)


Figure 4: Case studies of complementary observations. We show the ground-truth labels above
each panel and give predicted probabilities as percentages. Open markers show where trajectories
start, filled markers show where they end, and circles highlight interactions rather than model attention.
Times are relative to the snap, and Tracking is the tracking-only model.


                                                                                               9
Preprint.




Table 2: Contribution of modality fusion. (a) Overall task performance in the main run, best in bold.
(b) Per-task F1 differences in percentage points, gains for fusion in bold. (c) Mean rollout RMSE
differences over five reader seeds, in yards (negative favors fusion). Abbreviations follow Table 1.
(a) Overall task performance

Metric                                                           Fusion                                      Video nulled                             Tracking only
Classification F1 (%)                                             83.47                                         81.87                                        82.74
Defensive nDCG@10                                                 .5153                                         .5030                                        .4938
Offensive nDCG@10                                                 .4478                                         .4419                                        .4455
Next-second RMSE (yards)                                          .1685                                         .1700                                        .1612

(b) Per-task classification differences (pp)

                                            Tactical attributes                Passing attributes                              Outcomes and contact

                                                 Man/                 Pass                      Pass Out              Pass                           QB      Cont.
Comparison                                 Form. zone RPO             len.                      loc. pocket          comp. Sack                      hit     catch Penalty

Fusion − tracking only                     +0.12 +1.74 +0.50         −1.15 +1.15 +2.27                               −2.01 −0.07 −1.08 +4.99 +0.79
Fusion − video nulled                      +0.12 +0.46 +3.38         +1.81 +1.11 +2.26                               +1.91 +0.97 +0.31 +3.15 +1.96

(c) Rollout RMSE differences (yards)

Comparison                                                 1s                              2s                   3s                              4s                  5s
Fusion − tracking only                                +.0074              −.0001                             −.0485                       −.1169                −.2050
Fusion − video nulled                                 −.0015              −.0035                             −.0049                       −.0061                −.0062


     (a) Classification                           (b) Retrieval                                      (c) Predictability                          (d) State variation

   Weighted macro-F1 (%)                         Defense        Offense                    (tracking, video) =            (1,1)                  (23,1)          (23,1152)
         Tracking tokens                                                                                                                                        std = 0.81
                                                                      Loss reduction (%)




                                                                                                60
                                                                                                                               Effective rank


  83.47 81.43 81.62 82.84                  0.5
                                 nDCG@10




                                                                                                                                                300
    1       4      8       23                                                                   40
                                           0.4                                                                                                                  std = 0.93
          Video tokens                                                                                                                          200
                                                                                                20
  82.84 83.02 82.38 81.90                  0.3
                                                                                                 0                                              100
                                                  1   4     8 1,152                                  0        25          50                          0        25          50
    1       4      8     1,152
                                                   Video tokens                                          Training epoch                                   Training epoch


Figure 5: Compression and predictive learning. (a) Classification by token budget, varying tracking
tokens with one video token and video tokens with 23 tracking tokens. (b) Retrieval nDCG@10 with
95% intervals. (c) Video-prediction loss reduction relative to copying. (d) Effective rank of the fused
states, with the mean per-feature standard deviation at each endpoint. Legends give tracking and
video tokens per second (Appendix E.4).

• Fusion becomes far cheaper. Keeping one token for each player and the ball and compressing
  video shrinks the fusion input from 1,175 to 24 tokens per second. Compressing each modality
  to one token per second reduces fusion-training FLOPs by approximately 3,200× relative to
  uncompressed fusion (Table E1).
• Stage 1 is cheap as well. Our tracking model alone outperforms BDB in classification with
  lower training computation. Training the video compressor on cached video features requires
  approximately 99× fewer FLOPs than the full-backbone training estimate for InternVL2.5, and
  22,000× fewer than that for Cosmos (Appendix E.5).

These results suggest that learned compression concentrates useful information and reduces
redundancy.


                                                                     10
                                                                                                                                                Ours: uncompressed
                                                                                                                 80




                                                                                           Weighted macro
                                                                                                                            BDB
                                                                                                                 75                  STT
Preprint.                                                                                                                                                 Cosmos
                                                                                                                 70
                                                                                                                                          InternVL2.5
                                                                                                                 65
                                                                                                                      101          103             105                  107
                                                                                                                              Training GFLOPs / 12-s play
(a) Accuracy vs. compute                                                                 (b) Data and model scaling
                                     Tracking          Video            Fusion       Training data                                25%             50%              100%
  Weighted macro-F1 (%)                                                              Hidden dimension                             256             512              768
                             Ours: tracking




                                                                                         Weighted macro-F1 (%)
                          85                                                                                                                            83.47
                                       Ours: compressed                                                          84               82.60
                                                Ours: uncompressed
                          80  BDB                                                                                82
                                          STT                                                                                                                    82.19
                          75                                                                                     80

                          70                                         Cosmos                                      78
                                                      InternVL2.5
                          65                                                                                     76
                               101              103            105            107
                                                                                                                      2×105               106                   5×106
                                         Training GFLOPs / 12-s play
                                                                                                                              Total fusion-training GFLOPs
(b) Data and model scaling                                                                                                          50 fusion epochs
Training data        25%          50%           100%
Hidden
Figuredimension      256and scaling.
         6: Efficiency            512 (a) Training
                                                768 cost versus classification score. The uncompressed
Weighted macro-F1 (%)




point 84
       counts only the   fusion stage,83.47
                                       so  its full cost is higher. InternVL2.5 and Cosmos costs are for
                    82.60
full-backbone fine-tuning, and their scores use frozen features. (b) Data and model scaling. The
dashed82line is the nondominated frontier (Appendices E.5 and E.6).
                                         82.19
                          80

Why 78compression helps. Compression keeps predictive learning informative by producing more
predictable
      76     video targets and sustaining the development of compact fused states. For video targets,
prediction loss on compressed targets continues to fall relative to copying, and prediction of the 1,152
         2×105tokens plateaus
native video                 106 earlier (Figure
                                            5×1065c). This suggests that compression reduces appearance
variation, suchTotal
                 as turf  texture or GFLOPs
                      fusion-training  camera-angle changes, that is less relevant to play dynamics. For
fused states, one-token 50 representations
                           fusion epochs    retain a wider feature spread, and their effective rank continues
rising after the entity-token configuration stabilizes, although the entity-token states start at a higher
rank (Figure 5d). Together with its classification advantage, these trends support compression as a
way to sustain useful predictive learning.


4.6                       RQ5: H OW DO DATA AND MODEL SIZE AFFECT PERFORMANCE ?

More data improves classification at every model width, and the best width depends on the amount
of data (Figure 6b). We compare data and model scaling through classification performance and
fusion-training compute. The smallest model performs best with a quarter of the data, the middle
width becomes preferable with more data, and the largest width is never preferred in the tested range.
Training therefore remains data-limited, so further scaling should grow the training corpus along
with model capacity.


5                         C ONCLUSION

We introduced NFL-World, which learns compact game-state representations from synchronized
football tracking and video through causal latent prediction. One set of compact predictive states
served classification, tactical retrieval, and motion forecasting, which supports their use as reusable
representations of football plays. Compression did not reduce play-understanding quality, and
player-level tasks did better when entity correspondence was retained. Adding video through
multimodal fusion helped further, with gains in play understanding, tactical similarity, and long-
horizon forecasting.
Our scaling experiments suggest that NFL-World is still data-limited, since each increase in training
data improved performance. We therefore see broader training data, together with greater fusion
capacity, as the next step. With data from seasons beyond 2025, we could also test generalization
across seasons and recording conditions, and add expert judgments to complement the annotation-
derived tactical relevance we use now. Lastly, we have not yet conditioned motion forecasting on
actions, so action-conditioned evaluation is needed to tell whether these predictive states can also
support planning and simulation.


                                                                                    11
Preprint.




ACKNOWLEDGMENTS

We thank Tom Bliss of the NFL, who organized the data and shared it with us.


R EFERENCES
Jean-Baptiste Alayrac, Jeff Donahue, Pauline Luc, Antoine Miech, Iain Barr, Yana Hasson, Karel
  Lenc, Arthur Mensch, Katherine Millican, Malcolm Reynolds, Roman Ring, Eliza Rutherford,
  Serkan Cabi, Tengda Han, Zhitao Gong, Sina Samangooei, Marianne Monteiro, Jacob L Menick,
  Sebastian Borgeaud, Andy Brock, Aida Nematzadeh, Sahand Sharifzadeh, Mikołaj Bińkowski,
  Ricardo Barreira, Oriol Vinyals, Andrew Zisserman, and Karén Simonyan. Flamingo: a visual
  language model for few-shot learning. In Advances in Neural Information Processing Systems,
  volume 35, pp. 23716–23736. Curran Associates, Inc., 2022. doi: 10.52202/068431-1723. URL
  https://proceedings.neurips.cc/paper_files/paper/2022/hash/960a1
  72bc7fbf0177ccccbb411a7d800-Abstract-Conference.html.

Mahmoud Assran, Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat,
 Yann LeCun, and Nicolas Ballas. Self-supervised learning from images with a joint-embedding
 predictive architecture. In Proceedings of the IEEE/CVF Conference on Computer Vision and
 Pattern Recognition, pp. 15619–15629, 2023. doi: 10.1109/CVPR52729.2023.01499. URL
 https://openaccess.thecvf.com/content/CVPR2023/html/Assran_Sel
 f-Supervised_Learning_From_Images_With_a_Joint-Embedding_Predict
 ive_Architecture_CVPR_2023_paper.html.

Mahmoud Assran, Adrien Bardes, David Fan, Quentin Garrido, Russell Howes, Mojtaba Komeili,
 Matthew Muckley, Ammar Rizvi, Claire Roberts, Koustuv Sinha, Artem Zholus, Sergio Arnaud,
 Abha Gejji, Ada Martin, Francois Robert Hogan, Daniel Dugas, Piotr Bojanowski, Vasil Khalidov,
 Patrick Labatut, Francisco Massa, Marc Szafraniec, Kapil Krishnakumar, Yong Li, Xiaodong Ma,
 Sarath Chandar, Franziska Meier, Yann LeCun, Michael Rabbat, and Nicolas Ballas. V-JEPA
 2: Self-supervised video models enable understanding, prediction and planning. arXiv preprint
 arXiv:2506.09985, 2025. URL https://arxiv.org/abs/2506.09985.

Indriyati Atmosukarto, Bernard Ghanem, Shaunak Ahuja, Karthik Muthuswamy, and Narendra Ahuja.
  Automatic recognition of offensive team formation in American football plays. In Proceedings of
  the IEEE Conference on Computer Vision and Pattern Recognition Workshops, pp. 991–998, 2013.
  doi: 10.1109/CVPRW.2013.144. URL https://openaccess.thecvf.com/content_
  cvpr_workshops_2013/W19/papers/Atmosukarto_Automatic_Recognition
  _of_2013_CVPR_paper.pdf.

Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng, Lianghao Deng,
  Wei Ding, Chang Gao, Chunjiang Ge, Wenbin Ge, Zhifang Guo, Qidong Huang, Jie Huang, Fei
  Huang, Binyuan Hui, Shutong Jiang, Zhaohai Li, Mingsheng Li, Mei Li, Kaixin Li, Zicheng Lin,
  Junyang Lin, Xuejing Liu, Jiawei Liu, Chenglong Liu, Yang Liu, Dayiheng Liu, Shixuan Liu,
  Dunjie Lu, Ruilin Luo, Chenxu Lv, Rui Men, Lingchen Meng, Xuancheng Ren, Xingzhang Ren,
  Sibo Song, Yuchong Sun, Jun Tang, Jianhong Tu, Jianqiang Wan, Peng Wang, Pengfei Wang,
  Qiuyue Wang, Yuxuan Wang, Tianbao Xie, Yiheng Xu, Haiyang Xu, Jin Xu, Zhibo Yang, Mingkun
  Yang, Jianxin Yang, An Yang, Bowen Yu, Fei Zhang, Hang Zhang, Xi Zhang, Bo Zheng, Humen
  Zhong, Jingren Zhou, Fan Zhou, Jing Zhou, Yuanzhi Zhu, and Ke Zhu. Qwen3-VL technical report.
  arXiv preprint arXiv:2511.21631, 2025. URL https://arxiv.org/abs/2511.21631.

Adrien Bardes, Quentin Garrido, Jean Ponce, Xinlei Chen, Michael Rabbat, Yann LeCun, Mido
 Assran, and Nicolas Ballas. Revisiting feature prediction for learning visual representations from
 video. Transactions on Machine Learning Research, 2024. URL https://openreview.n
  et/forum?id=QaCCuDfBk2.

Hongzhe Bi, Hengkai Tan, Shenghao Xie, Zeyuan Wang, Shuhe Huang, Haitian Liu, Ruowen Zhao,
 Yao Feng, Chendong Xiang, Yinze Rong, Hongyan Zhao, Hanyu Liu, Zhizhong Su, Lei Ma,
  Hang Su, and Jun Zhu. Motus: A unified latent action world model. In Proceedings of the
  IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 35101–35113, 2026.


                                                12
Preprint.




  URL https://openaccess.thecvf.com/content/CVPR2026/html/Bi_Motus
  _A_Unified_Latent_Action_World_Model_CVPR_2026_paper.html.

Guillem Capellera, Luis Ferraz, Antonio Rubio, Alexandre Alahi, and Antonio Agudo. JointDiff:
  Bridging continuous and discrete in multi-agent trajectory generation. In International Conference
  on Learning Representations, 2026.

Zhe Chen, Weiyun Wang, Yue Cao, Yangzhou Liu, Zhangwei Gao, Erfei Cui, Jinguo Zhu, Shenglong
  Ye, Hao Tian, Zhaoyang Liu, Lixin Gu, Xuehui Wang, Qingyun Li, Yiming Ren, Zixuan Chen,
  Jiapeng Luo, Jiahao Wang, Tan Jiang, Bo Wang, Conghui He, Botian Shi, Xingcheng Zhang, Han
  Lv, Yi Wang, Wenqi Shao, Pei Chu, Zhongying Tu, Tong He, Zhiyong Wu, Huipeng Deng, Jiaye
  Ge, Kai Chen, Kaipeng Zhang, Limin Wang, Min Dou, Lewei Lu, Xizhou Zhu, Tong Lu, Dahua
  Lin, Yu Qiao, Jifeng Dai, and Wenhai Wang. Expanding performance boundaries of open-source
  multimodal models with model, data, and test-time scaling. arXiv preprint arXiv:2412.05271,
  2024. URL https://arxiv.org/abs/2412.05271.

Marco Cuturi. Sinkhorn distances: Lightspeed computation of optimal transport. In Advances in
 Neural Information Processing Systems, volume 26, 2013. URL https://proceedings.ne
 urips.cc/paper/2013/hash/af21d0c97db2e27e13572cbf59eb343d-Abstr
 act.html.

Rishav Dutta, Ronald Yurko, and Samuel L. Ventura. Unsupervised methods for identifying pass
  coverage among defensive backs with NFL player tracking data. Journal of Quantitative Analysis
  in Sports, 16(2):143–161, 2020. doi: 10.1515/jqas-2020-0017. URL https://doi.org/10
  .1515/jqas-2020-0017.

Jean-Bastien Grill, Florian Strub, Florent Altché, Corentin Tallec, Pierre Richemond, Elena
  Buchatskaya, Carl Doersch, Bernardo Avila Pires, Zhaohan Guo, Mohammad Gheshlaghi Azar,
  Bilal Piot, Koray Kavukcuoglu, Remi Munos, and Michal Valko. Bootstrap your own latent - a
  new approach to self-supervised learning. In Advances in Neural Information Processing Systems,
  volume 33, pp. 21271–21284, 2020. URL https://papers.nips.cc/paper/2020/ha
  sh/f3ada80d5c4ee70142b17b8192b2958e-Abstract.html.

David Ha and Jürgen Schmidhuber. World models. arXiv preprint arXiv:1803.10122, 2018. URL
  https://arxiv.org/abs/1803.10122.

Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, and Timothy Lillicrap. Mastering diverse control tasks
  through world models. Nature, 640:647–653, 2025. doi: 10.1038/s41586-025-08744-2. URL
  https://www.nature.com/articles/s41586-025-08744-2.

Andrew Jaegle, Felix Gimeno, Andrew Brock, Oriol Vinyals, Andrew Zisserman, and Joao Carreira.
  Perceiver: General perception with iterative attention. In Proceedings of the International Confer-
  ence on Machine Learning, volume 139 of Proceedings of Machine Learning Research, pp. 4651–
 4664, 2021. URL https://proceedings.mlr.press/v139/jaegle21a.html.

Jeffrey M. Jones. Football retains dominant position as favorite U.S. sport. Gallup, February 2024.
   URL https://news.gallup.com/poll/610046/football-retains-dominan
   t-position-favorite-sport.aspx.

Kalervo Järvelin and Jaana Kekäläinen. Cumulated gain-based evaluation of IR techniques. ACM
 Transactions on Information Systems, 20(4):422–446, 2002. doi: 10.1145/582415.582418. URL
  https://doi.org/10.1145/582415.582418.

Omar Khattab and Matei Zaharia. ColBERT: Efficient and effective passage search via contextualized
 late interaction over BERT. In Proceedings of the 43rd International ACM SIGIR Conference on
 Research and Development in Information Retrieval, pp. 39–48, 2020. doi: 10.1145/3397271.3401
 075. URL https://doi.org/10.1145/3397271.3401075.

Yann LeCun. A path towards autonomous machine intelligence. OpenReview, 2022.


                                                13
Preprint.




Lorenzo Mur-Labadia, Matthew Muckley, Amir Bar, Mido Assran, Koustuv Sinha, Mike Rabbat,
  Yann LeCun, Nicolas Ballas, and Adrien Bardes. V-JEPA 2.1: Unlocking dense features in video
  self-supervised learning. arXiv preprint arXiv:2603.14482, 2026. URL https://arxiv.or
  g/abs/2603.14482.
Natalia Neverova, Christian Wolf, Graham W. Taylor, and Florian Nebout. ModDrop: Adaptive
  multi-modal gesture recognition. IEEE Transactions on Pattern Analysis and Machine Intelligence,
  38(8):1692–1706, 2016. doi: 10.1109/TPAMI.2015.2461544. URL https://doi.org/10
  .1109/TPAMI.2015.2461544.
NFL Football Operations. Evolution of technology. NFL Football Operations, n.d. URL https:
 //operations.nfl.com/game-operations-logistics/technology/evolut
 ion-of-technology. Accessed September 25, 2026.
NVIDIA, Niket Agarwal, Arslan Ali, Maciej Bala, Yogesh Balaji, Erik Barker, Tiffany Cai, Prithvijit
 Chattopadhyay, Yongxin Chen, Yin Cui, Yifan Ding, Daniel Dworakowski, Jiaojiao Fan, Michele
 Fenzi, Francesco Ferroni, Sanja Fidler, Dieter Fox, Songwei Ge, Yunhao Ge, Jinwei Gu, Siddharth
 Gururani, Ethan He, Jiahui Huang, Jacob Huffman, Pooya Jannaty, Jingyi Jin, Seung Wook Kim,
 Gergely Klár, Grace Lam, Shiyi Lan, Laura Leal-Taixe, Anqi Li, Zhaoshuo Li, Chen-Hsuan Lin,
 Tsung-Yi Lin, Huan Ling, Ming-Yu Liu, Xian Liu, Alice Luo, Qianli Ma, Hanzi Mao, Kaichun Mo,
 Arsalan Mousavian, Seungjun Nah, Sriharsha Niverty, David Page, Despoina Paschalidou, Zeeshan
 Patel, Lindsey Pavao, Morteza Ramezanali, Fitsum Reda, Xiaowei Ren, Vasanth Rao Naik Sabavat,
 Ed Schmerling, Stella Shi, Bartosz Stefaniak, Shitao Tang, Lyne Tchapmi, Przemek Tredak, Wei-
 Cheng Tseng, Jibin Varghese, Hao Wang, Haoxiang Wang, Heng Wang, Ting-Chun Wang, Fangyin
 Wei, Xinyue Wei, Jay Zhangjie Wu, Jiashu Xu, Wei Yang, Yen-Chen Lin, Xiaohui Zeng, Yu Zeng,
 Jing Zhang, Qinsheng Zhang, Yuxuan Zhang, Qingqing Zhao, and Artur Zolkowski. Cosmos
 world foundation model platform for physical AI. arXiv preprint arXiv:2501.03575, 2025a. URL
 https://arxiv.org/abs/2501.03575.
NVIDIA, Arslan Ali, Junjie Bai, Maciej Bala, Yogesh Balaji, Aaron Blakeman, Tiffany Cai, Jiaxin
 Cao, Tianshi Cao, Elizabeth Cha, Yu-Wei Chao, Prithvijit Chattopadhyay, Mike Chen, Yongxin
 Chen, Yu Chen, Shuai Cheng, Yin Cui, Jenna Diamond, Yifan Ding, Jiaojiao Fan, Linxi Fan, Liang
 Feng, Francesco Ferroni, Sanja Fidler, Xiao Fu, Ruiyuan Gao, Yunhao Ge, Jinwei Gu, Aryaman
 Gupta, Siddharth Gururani, Imad El Hanafi, Ali Hassani, Zekun Hao, Jacob Huffman, Joel Jang,
 Pooya Jannaty, Jan Kautz, Grace Lam, Xuan Li, Zhaoshuo Li, Maosheng Liao, Chen-Hsuan Lin,
 Tsung-Yi Lin, Yen-Chen Lin, Huan Ling, Ming-Yu Liu, Xian Liu, Yifan Lu, Alice Luo, Qianli
 Ma, Hanzi Mao, Kaichun Mo, Seungjun Nah, Yashraj Narang, Abhijeet Panaskar, Lindsey Pavao,
 Trung Pham, Morteza Ramezanali, Fitsum Reda, Scott Reed, Xuanchi Ren, Haonan Shao, Yue
 Shen, Stella Shi, Shuran Song, Bartosz Stefaniak, Shangkun Sun, Shitao Tang, Sameena Tasmeen,
 Lyne Tchapmi, Wei-Cheng Tseng, Jibin Varghese, Andrew Z. Wang, Hao Wang, Haoxiang Wang,
 Heng Wang, Ting-Chun Wang, Fangyin Wei, Jiashu Xu, Dinghao Yang, Xiaodong Yang, Haotian
 Ye, Seonghyeon Ye, Xiaohui Zeng, Jing Zhang, Qinsheng Zhang, Kaiwen Zheng, Andrew Zhu,
 and Yuke Zhu. World simulation with video foundation models for physical AI. arXiv preprint
 arXiv:2511.00062, 2025b. URL https://arxiv.org/abs/2511.00062.
Yasuhiro Ohkawa. NFL competition 2026: 1st place solution. 5th Kanto Kaggler Meetup, Speaker
  Deck, January 2026. URL https://speakerdeck.com/ohkawa3/di-5hui-guan-d
  ong-kagglerhui-nflkonpe-2026-jie-fa-shao-jie. Slide deck in Japanese; title
  translated from Japanese. Posted January 16, 2026; presented January 17, 2026.
Udit Ranasaria and Pavel Vabishchevich. Attention is all you need, for sports tracking data, November
  2025. URL https://github.com/SumerSports/SportsTrackingTransformer
 /blob/main/paper/Attention%20is%20All%20You%20Need%2C%20for%20Sp
  orts%20Tracking%20Data.pdf. Public manuscript; presented at CMU Sports Analytics
  Conference, October 2025.
Olivier Roy and Martin Vetterli. The effective rank: A measure of effective dimensionality. In
  Proceedings of the European Signal Processing Conference, pp. 606–610, 2007. URL https:
  //infoscience.epfl.ch/bitstreams/2907ab8a-23f5-481d-bb07-1d56a3f
  3511f/download.


                                                 14
Preprint.




Long Sha, Patrick Lucey, Yisong Yue, Peter Carr, Charlie Rohlf, and Iain Matthews. Chalkboarding:
  A new spatiotemporal query paradigm for sports play retrieval. In Proceedings of the 21st
  International Conference on Intelligent User Interfaces (IUI), pp. 336–347, 2016. doi: 10.1145/28
  56767.2856772. URL https://studios.disneyresearch.com/2016/03/07/ch
  alkboarding-a-new-spatiotemporal-query-paradigm-for-sports-pla
  y-retrieval/.
Revant Teotia, Adrien Bardes, Michael Rabbat, Sumit Chopra, Matthew Muckley, and Nicolas
  Ballas. MJEPA: A simple and scalable joint-embedding predictive architecture for audio-visual
  learning. In Computer Vision – ECCV 2026, volume 17002 of Lecture Notes in Computer
  Science, pp. 97–114. Springer, 2026. doi: 10.1007/978-3-032-36969-7_6. URL https:
  //link.springer.com/chapter/10.1007/978-3-032-36969-7_6.
Aaron van den Oord, Yazhe Li, and Oriol Vinyals. Representation learning with contrastive predictive
  coding. arXiv preprint arXiv:1807.03748, 2018. URL https://arxiv.org/abs/1807.0
  3748.
Weiyun Wang, Zhangwei Gao, Lixin Gu, et al. InternVL3.5: Advancing open-source multimodal
 models in versatility, reasoning, and efficiency. arXiv preprint arXiv:2508.18265, 2025. URL
 https://arxiv.org/abs/2508.18265.
Zheng Wang, Cheng Long, Gao Cong, and Ce Ju. Effective and efficient sports play retrieval with
  deep representation learning. In Proceedings of the 25th ACM SIGKDD International Conference
  on Knowledge Discovery and Data Mining, pp. 499–509, 2019. doi: 10.1145/3292500.3330927.
  URL https://doi.org/10.1145/3292500.3330927.
Zheng Wang, Shihao Xu, and Wei Shi. TrajSV: A trajectory-based model for sports video rep-
  resentations and applications. IEEE Transactions on Circuits and Systems for Video Tech-
  nology, 36(2):1810–1822, 2026. doi: 10.1109/TCSVT.2025.3599544. URL https:
  //doi.org/10.1109/TCSVT.2025.3599544.
Yi Xu and Yun Fu. Sports-Traj: A unified trajectory generation model for multi-agent movement in
  sports. In International Conference on Learning Representations, 2025.
Greg Yang, Edward J. Hu, Igor Babuschkin, Szymon Sidor, Xiaodong Liu, David Farhi, Nick Ryder,
  Jakub Pachocki, Weizhu Chen, and Jianfeng Gao. Tuning large neural networks via zero-shot
  hyperparameter transfer. In Advances in Neural Information Processing Systems, volume 34, pp.
  17084–17097. Curran Associates, Inc., 2021. URL https://proceedings.neurips.cc
  /paper_files/paper/2021/file/8df7c2e3c3c3be098ef7b382bd2c37ba-P
  aper.pdf.
Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie. SoccerMaster: A vision foundation model
  for soccer understanding. In Proceedings of the IEEE/CVF Conference on Computer Vision and
  Pattern Recognition, 2026.
Ronald Yurko, Francesca Matano, Lee F. Richardson, Nicholas Granered, Taylor Pospisil, Kon-
  stantinos Pelechrinis, and Samuel L. Ventura. Going deep: models for continuous-time within-
  play valuation of game outcomes in American football with tracking data. Journal of Quan-
  titative Analysis in Sports, 16(2):163–182, 2020. doi: 10.1515/jqas- 2019- 0056. URL
  https://doi.org/10.1515/jqas-2019-0056.
Kaiwen Zhang, Zhenyu Tang, Xiaotao Hu, Xingang Pan, Xiaoyang Guo, Yuan Liu, Jingwei Huang,
  Li Yuan, Qian Zhang, Xiao-Xiao Long, Xun Cao, and Wei Yin. Epona: Autoregressive diffusion
  world model for autonomous driving. In Proceedings of the IEEE/CVF International Conference
  on Computer Vision, pp. 27220–27230, 2025. URL https://openaccess.thecvf.com/
  content/ICCV2025/html/Zhang_Epona_Autoregressive_Diffusion_World
 _Model_for_Autonomous_Driving_ICCV_2025_paper.html.




                                                15
Preprint.




A PPENDIX C ONTENTS

A Method details                                                                                   17
   A.1 Inputs and alignment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      17
   A.2 Encoders and compressors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        17
   A.3 Football-specific video adaptation . . . . . . . . . . . . . . . . . . . . . . . . . .      18
   A.4 Modality-specific predictive pretraining . . . . . . . . . . . . . . . . . . . . . . .      18
   A.5 Causal fusion and its predictive objective . . . . . . . . . . . . . . . . . . . . . . .    19

B Evaluation protocol                                                                              21
   B.1 Tasks and labels . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    21
   B.2 Play classification . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   21
   B.3 Similarity rubric for retrieval . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   22
   B.4 Similar-play retrieval reader . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     24
   B.5 Player-motion forecasting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     26
   B.6 Confidence intervals . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      27

C Baselines                                                                                        27
   C.1 Tracking baselines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      27
   C.2 Video baselines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     28
   C.3 Retrieval baselines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     30
   C.4 Reference predictors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      31

D Additional results                                                                               31
   D.1 Classification with a frozen representation and across seeds . . . . . . . . . . . . .      31
   D.2 Fusion against the tracking-only model across reader seeds . . . . . . . . . . . . .        32
   D.3 Token budget and forecasting . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      33
   D.4 Evaluation on Football-U . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      33

E Analysis details                                                                                 33
   E.1 Fusion designs and training variants . . . . . . . . . . . . . . . . . . . . . . . . .      34
   E.2 Predictive diagnostics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    34
   E.3 Modality contribution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     34
   E.4 Compression configurations and diagnostics . . . . . . . . . . . . . . . . . . . . .        35
   E.5 Training computation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      35
   E.6 Data and model scaling . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      35




                                                 16
Preprint.




A     M ETHOD DETAILS

In this section, we give the implementation details of NFL-World that Section 3 leaves out, covering
the inputs, the encoders and compressors, and the training stages. The notation follows Section 3,
and the budgets Kx and Kv count tokens per one-second window.

A.1    I NPUTS AND ALIGNMENT

The two streams share a snap-relative clock. Window t covers [t, t + 1) seconds relative to the snap
and becomes available after its observations have been collected.

Tracking measurements. Each window contains ten samples at 10 Hz for 22 players and the
ball. For each entity and frame, the input has eight channels, which are relative field coordinates,
two velocity components, sin θ and cos θ of the body orientation θ, scalar acceleration magnitude,
and a validity bit that indicates whether the frame is valid. Body orientation describes where a
player faces. Player velocities are obtained from recorded speed and movement direction, while
ball velocity is computed by finite differences of its trajectory. We standardize the seven continuous
channels using the means and standard deviations of the training set. Invalid frames are zeroed after
standardization, and the validity bit is kept so that missing observations remain distinguishable from
observed zero-valued features.

Coordinate frame and play interval. We rotate coordinates, velocities, and orientation vectors so
that the offense always attacks in the same direction. The first valid ball position in the supplied clip
gives us the fixed translation anchor, and we keep two additional standardized scalars for the anchor’s
distance to the attacking end zone and its lateral coordinate.
The play interval starts at the last recognized line-set event before the snap and ends 0.5 s after the first
recognized post-snap end event. End events are tackle, out of bounds, touchdown, incomplete pass,
interception, sack, kneel, spike, and fumble, so a completed pass ends at the tackle, out-of-bounds, or
touchdown that follows the catch. We limit the interval to eight seconds on either side of the snap and
divide it into snap-aligned windows. Windows at either end of the interval can be partially observed,
and we mark their missing frames with the validity channel. All baselines use the same plays and
intervals.

Video timing and tokenization. To place video on the same clock, we use the difference between
the tracking and video snap timestamps. Each one-second video window contains four frames resized
to 384 × 384. Temporal tubelets of two frames and spatial patches of 16 × 16 pixels yield 1,152
spatiotemporal features per window. The video encoder processes each window independently, with
attention restricted to frames in that window.

A.2    E NCODERS AND COMPRESSORS

The encoders extract modality-specific features, and the compressors control how many of those
features enter temporal prediction and fusion (Table A1). Compression reduces token count while
preserving each modality’s feature width.

Tracking encoder. A linear map projects each entity’s flattened 10×8 measurements to the encoder
width. We add embeddings for entity type (offense, defense, or ball), playing position, within-play
slot, and snap-relative window index, together with a learned projection of the two field-location
scalars. A transformer then produces the tracking features hxt ∈ R23×256 . Its block-causal mask
permits interaction among entities in the current and earlier windows. Rotary positions also encode
window time, and a final LayerNorm normalizes the encoder output.
A slot associates an entity’s observations across windows. It is not a global player identifier and does
not require matching that player to a person in video. During tracking pretraining, slot identifiers
are randomly permuted within each play and kept consistent across its windows. Fusion feature
extraction uses the entity-slot ordering directly without re-randomizing it.


                                                    17
Preprint.




Learned-query compressors. For the features hm     t ∈R
                                                          N ×D
                                                                of modality m, the compressor starts
from K learned query vectors and updates them by attending to the features. Multihead cross-
attention combines content-dependent aggregations of the features, with residual and feed-forward
updates refining the queries. The output has K rows regardless of the input token count. Shared
query parameters learn through the latent-prediction objective below, and their attention weights and
summaries adapt to each window’s observed features.
Both compressors initialize their learned query vectors randomly in all main experiments. The
tracking compressor maps the current tracking features, which already contain the causal tracking
history, to Kx tokens, and the video compressor maps the video features to Kv tokens. Compression
separately maps each window’s available features to the tokens ztx and ztv defined in Section 3.2.

One-token and entity-token configurations. In the one-token configuration, (Kx , Kv ) = (1, 1),
the two output tokens summarize the tracking and video observations for play-level reasoning, and
the compressed tracking token summarizes the entity set. In the entity-token configuration, used for
tasks requiring separate entity features, we bypass tracking compression and use ztx = hxt , retaining
all entity tokens with one video token. The (23, 1) configuration provides 24 fusion inputs per second,
compared with 1,175 for the entity tokens together with the native video tokens. This shortens the
sequence processed by fusion, although the video encoder still processes its native patches.

Table A1: Sizes of the model components. Outputs are per one-second window, and Kx and Kv are
the tracking and video token budgets.
Component             Architecture                                  Output
Tracking encoder      6 layers, 8 heads, width 256                  23 entity tokens of width 256
Tracking compressor   2 layers, 8 heads                             Kx tokens of width 256
Tracking predictor    6 layers, 8 heads, width 512, with learned    Next-window tracking tokens
                      projections from and back to width 256
Video encoder         V-JEPA 2.1 ViT-B/16, football-adapted         1,152 tokens of width 768
Video compressor      Learned queries with cross-attention          Kv tokens of width 768
Input adapters        LayerNorm and a linear layer for each         Tokens of width 512
                      modality
Fusion transformer    6 layers, 8 heads, width 512                  One state per input token
Prediction heads      Affine in the one-token configuration,        Width 768 for video and 256 for
                      learned-query attention in the entity-token   tracking
                      configuration


A.3   F OOTBALL - SPECIFIC VIDEO ADAPTATION

We adapt the public V-JEPA 2.1 ViT-B/16 encoder (Mur-Labadia et al., 2026) to football by continued
pretraining on training-split clips (Table A2). We summarize each two-frame temporal unit with a
Perceiver compressor (Jaegle et al., 2021), and a temporal predictor estimates the representations
of masked units from the visible units. An EMA encoder and compressor supply normalized latent
targets for an L1 prediction loss. After adaptation, we retain the video encoder and freeze it for the
subsequent video latent-prediction stage.

A.4   M ODALITY- SPECIFIC PREDICTIVE PRETRAINING

Before fusion, each stream learns to predict its next-window latent features from earlier observations,
as introduced in Section 3.3. An online branch learns by gradient descent, while a target branch
supplies a slowly changing reference. For online parameters ψ and target parameters ψ̄, the target
update after an optimizer step is
                                        ψ̄ ← ρψ̄ + (1 − ρ)ψ,                                        (5)
where ρ controls target smoothing, and targets receive no gradient. For tracking, the target branch
contains the encoder and, when used, the compressor. For video-compressor pretraining, it contains


                                                   18
Preprint.




              Table A2: Football-specific adaptation settings of the ViT-B video encoder.
Setting                     Value
Input clip                  64 frames at 4 fps, resized to 384 × 384
Epochs                      20
Updates per epoch           64
Effective batch size        256 (8 GPUs × 8 clips × 4 accumulation steps)
Optimizer                   AdamW, β = (0.9, 0.999), ϵ = 10−8
Peak learning rate          1.73 × 10−4
Learning-rate schedule      Linear decay to 10−6 over 1,600 updates, 1.25 times the 1,280-update budget
Encoder initialization      Frozen for 192 updates, then ramped over the next 64
New-module ramp             First 64 updates
Weight decay                0.04, excluding biases and one-dimensional parameters
Target EMA coefficient      0.99925
Temporal predictor          12 layers, width 384, 12 heads
Initial mask fraction       Uniform between 0.4 and 0.6, in one or two contiguous temporal blocks
Final mask block            Placed at the clip end with probability 0.5
Random resized cropping     Area fraction 0.3 to 1.0, aspect ratio 0.75 to 1.35
Precision                   BF16
Seed                        0


only the compressor because the video encoder is frozen. The temporal predictors belong only to the
online branches. Tracking and video-compressor pretraining follow Table A3.

Tracking prediction. The online tracking predictor Qx reads the causal sequence and predicts the
next window’s target features. With entity tokens, each prediction is paired with the same entity in
the next window, and the L1 loss is averaged over feature channels and valid entity transitions. With
one tracking token, it is averaged over channels and valid window transitions. Both online and target
tracking encoders use causal masks, so the target for t + 1 uses observations through that window.
The tracking loss applies L1 directly to these features, with no additional normalization.

Video-compressor prediction. The football-adapted video encoder Ev stays frozen while its
compressor Cv and temporal predictor Qv learn. Let hvt = Ev (vt ), ztv = Cv (hvt ), and z̄tv = C̄v (hvt ),
where C̄v is the EMA target compressor. The predictor produces zet+1   v
                                                                          = Qv (z≤t  v
                                                                                       ). For a batch
indexed by b, the video term of Lm in Eq. 3 is
                            X            Kv
                                         X
                                                      v                     v
                                  Mb,t         LN0 (e
                                                    zb,t+1,k ) − LN0 (sg(z̄b,t+1,k )) 1
                            b,t          k=1
                    Lvm =                                  X                              ,               (6)
                                                   Dv Kv         Mb,t
                                                           b,t

where Mb,t requires both successive windows to be valid, Dv = 768, and sg denotes stop-gradient.
The operator LN0 normalizes each token independently across feature channels without learned affine
parameters, so the video objective compares normalized feature patterns. The denominator averages
over valid transitions, queries, and feature channels. Gradients update the online compressor and
predictor, and the EMA update changes the target compressor.

A.5       C AUSAL FUSION AND ITS PREDICTIVE OBJECTIVE

Fusion freezes the pretrained encoders and compressors and learns cross-modal dynamics against
their fixed features (Table A3), whereas modality pretraining uses the evolving EMA targets described
above. Fusion training updates the adapters, embeddings, transformer, and prediction heads, and
these representation-learning objectives use no downstream task labels.



                                                      19
Preprint.




Table A3: Modality-prediction and fusion-training hyperparameters. The video encoder stays frozen
while the video compressor is trained, and both modality branches stay frozen during fusion.
Setting               Tracking                        Video compressor               Fusion
Epochs                35                              20                             50
Batch size            256                             256                            32
Peak learning rate    5 × 10−3                        1.73 × 10−4                    10−3
Optimizer             AdamW                           AdamW, β = (0.9, 0.95)         AdamW
Warmup                12% of steps                    12% of steps, from one         200 steps
                                                      tenth of the peak
Decay                 Cosine                          Cosine, to one hundredth       Cosine
                                                      of the peak
Weight decay          0.04 → 0.4                      0.04 → 0.4                     0.05 (matrices)
Gradient norm cap     10                              10                             1
Target EMA            0.998 → 1                       0.998 → 1                      Fixed targets
Modality dropout                                                                     Both streams 0.5, tracking
                                                                                     dropped 0.25, video
                                                                                     dropped 0.25


Adapters, embeddings, and attention order. A learned adapter, a LayerNorm followed by a linear
layer, maps each modality to the width of the fusion transformer. The normalization accommodates
the different feature scales of the two streams. Modality embeddings identify tracking versus video,
and multi-token configurations additionally use within-modality slot embeddings.
In the interleaved sequence . . . , zt−1
                                     x      v
                                         , zt−1 , ztx , ztv , . . ., rotary positions use the snap-relative window
time t, while attention order uses the block index, which is 2t for the tracking block and 2t + 1 for
the video block of window t. A valid query can attend to valid keys from its own or an earlier block,
which permits all tracking entities in a window to interact before incorporating that window’s video.
As a result, sxt contains tracking through t and video through t − 1, while svt also contains video from
t. This ordering supplies separate states for current-video and next-tracking prediction.

Prediction heads. In the one-token configuration, affine heads map sxt to the current-video pre-
diction zbtv and svt to the next-tracking prediction zbt+1
                                                       x
                                                           . The entity-token head departs from this form
of Section 3.3, in that next-tracking queries additionally read the current tracking-position states sxt .
This preserves the same causal boundary while adding entity-specific conditioning. The entity-token
configuration uses a single learned video query to pool the tracking block and 23 learned tracking
queries to read both current blocks,
                                                            
                        zbtv = Wv LNv MHA(rv , sxt , sxt ) ,                                           (7)
                                                                 
                       x
                     zbt+1 = Wx LNx MHA(Ux + Sx , st , st ) ,                     x v
                                                                           st = [st ; st ].            (8)
Here MHA is multihead attention with query, key, and value arguments. The query rv produces one
video prediction, while the rows of Ux and the tracking-slot embeddings Sx identify the 23 entity
predictions. Learned normalizations and output maps return the token widths of video and tracking.
These prediction queries aggregate the fused states and are distinct from the compression queries,
which aggregate encoder features before fusion.

Normalized loss. Both prediction terms in Eq. 4 use the channel-averaged distance between a
prediction zb and its target z of width D, which is D−1 ∥ LN0 (b
                                                               z ) − LN0 (z)∥22 . We average over target
slots and valid windows, then add the two modality losses with equal weight.

Modality dropout. One draw per play selects (1) both streams, (2) tracking dropout, or (3) video
dropout, with the probabilities of Table A3, and the chosen condition applies across the play. Every
token in a dropped stream is replaced by its learned null token plus its modality embedding, removing
both content and slot embeddings. Both original target streams and both losses remain active, so the
network still learns to predict the missing stream’s targets from the available observations.


                                                       20
Preprint.




B      E VALUATION PROTOCOL

In this section, we describe how the learned representations are read for the three tasks of Section 4.1
and how we score them (Table B1). A reader maps representation features to task outputs, which
are (1) play labels, (2) a similarity score between two plays, or (3) future player coordinates, and
each task has its own fitted reader. Classification uses the one-token configuration and adapts the
compressors and the fusion transformer with task labels. Retrieval and forecasting use the entity-
token configuration and keep the representation fixed while fitting their readers. All tasks use the
game-disjoint split described in the main text.
During representation training, we evaluate classification every five epochs with a reader fitted on
3,000 labeled training plays for 20 epochs. These evaluations operate on copies of the representation
modules and do not modify representation training. We retain the checkpoint with the highest
validation weighted macro-F1 and the final checkpoint as candidates for full evaluation, and the same
classification validation criterion applies to the baselines.

Table B1: Task inputs, reader outputs, and parameter updates for NFL-World. The modality encoders
remain frozen in all three evaluations.
Task             Reader input                    Reader output                  Parameters fitted with task
                                                                                supervision
Classification   Valid fused states across the   Class logits for each          Compressors, input adapters,
                 observed play                   classification task            fusion transformer, and
                                                                                attentive reader
Retrieval        Frozen player-by-time           Player-matching similarity     Temporal pooling,
                 features for a query and        score                          player-slot embeddings, and
                 candidate play                                                 residual MLP
Forecasting      Frozen entity features, last    Ten coordinate residuals for   Coordinate reader, including
                 observed position, and          the next second                entity-slot embeddings when
                 velocity                                                       used


B.1    TASKS AND LABELS

The classification labels describe tactical attributes, passing attributes, and play outcomes (Table B2).
Play-by-play records supply outcome annotations, while play charting supplies formation, coverage,
RPO, and interaction annotations. Labels are joined to tracking and video by play identity. An
unavailable annotation is treated as missing rather than as a negative example and is excluded from
the corresponding task loss and metric.
Table B3 gives the evaluation pools. For retrieval, all methods rank the same queries against the
same database within each side, and the database plays come from training games. Eligible plays are
dropbacks, play-action passes, screens, and RPOs with the required charting, and two plays lack the
offensive-token eligibility required for the offensive pool.

B.2    P LAY CLASSIFICATION

For play classification, an attentive reader pools the fused states of the whole observed play with
one learned query per task (Table B4). Each task’s query attends to all valid fused states of the play
as keys and values through a shared attention layer, with invalid positions masked. The resulting
task-specific pooled vector passes through LayerNorm, a shared width-preserving linear layer, GELU,
and a second LayerNorm, and a separate linear output layer for each task produces its class logits.
Different tasks can attend to different parts of the same play. The reader summarizes the available
play sequence and reads the outputs of the fusion transformer.

Parameters updated for classification. Reader fitting updates copies of the compressors, input
adapters, and fusion transformer, while the tracking and video encoders and the modality, slot, and null


                                                     21
Preprint.




Table B2: The eleven classification tasks and their weights in the overall score. Pass location has
three classes, and the other ten tasks have two.
Group                     Task                  Label meaning                                          Weight
Tactical attributes       Formation             Charted offensive formation, shotgun or under center     1
                          Man/zone              Charted defensive coverage, man or zone                  1
                          RPO                   Whether the play is charted as a run-pass option         1
Passing attributes        Pass length           Short or deep in the play-by-play record, where deep    0.5
                                                is more than 15 air yards
                          Pass location         Left, middle, or right in the play-by-play record       0.5
                          QB out of pocket      Whether the quarterback leaves the pocket                1
Outcomes and contact      Pass completion       Whether the pass is completed                            1
                          Sack                  Whether the quarterback is sacked                        1
                          QB hit                Whether a quarterback hit is recorded                    1
                          Contested catch       Whether the receiving action is charted as contested     1
                          Penalty               Whether a penalty is recorded for the play               1


Table B3: Evaluation pools and bootstrap resamples. Query and database games are disjoint. Since
495 of the 580 defensive test queries have a grade-3 database match, the highest possible mean
Precision@1 is 85.34%.
                      Pool                                               Validation    Test
                      Plays for classification and forecasting                  916    966
                      Retrieval queries per side                                558    580
                      Games in each query pool                                   14     14
                      Retrieval database, defensive plays                     10,100
                      Retrieval database, offensive plays                     10,098
                      Bootstrap resamples, single model                        2,000
                      Bootstrap resamples, paired retrieval difference        10,000
                      Bootstrap resamples, paired rollout difference           5,000


embeddings remain frozen. The attentive reader, including its task queries, shared attention and MLP,
and task-specific output layers, is trained jointly with these adapted modules. Validation weighted
macro-F1 selects the fitted classifier epoch. Unless stated otherwise, NFL-World classification results
use pretraining seed 0 and this lightly tuned setting.

Training objective and metrics. The reader is trained jointly across the labeled classification tasks
with class-weighted cross-entropy. Each task’s loss is normalized by the sum of its valid examples’
class weights, the resulting task losses are averaged, and missing labels contribute no loss. For each
task, macro-F1 averages the classwise F1 scores with equal weight across that task’s evaluated classes.
The reported overall score is a separate weighted average across the eleven tasks, with the weights
of Table B2, and these reporting weights do not enter the training loss. For each model, one fitted
classifier supplies all eleven reported task scores.

B.3     S IMILARITY RUBRIC FOR RETRIEVAL

Given a query play, retrieval ranks plays from a database by tactical similarity, and a deterministic
similarity rubric defines which plays count as similar (Table B5). Offense and defense are evaluated
separately. The rubric uses charted annotations and tracking-derived descriptors to assign relevance to
each pair of query and candidate plays, independently of the learned retrieval reader, and it supplies
supervision for the reader and the reference ranking for evaluation. It scores a pair of plays in four
steps.


                                                        22
Preprint.




Table B4: Reader fitting settings. (a) Settings for each task. (b) Learning rates of the modules tuned
for classification, where both modality encoders and the modality, slot, and null embeddings stay
frozen.
(a) Fitting settings by task

Setting         Classification                    Retrieval                        Forecasting
Reader          Attentive reader, 4 heads,        Late interaction with            Coordinate reader, hidden
                one query per task                Sinkhorn matching,               width 512, with an entity-slot
                                                  ϵ = 0.05, 20 iterations          embedding of width 32 for
                                                                                   shared tokens
Loss            Class-weighted                    InfoNCE-style, 8 negatives,      Squared position error
                cross-entropy                     τ = 0.05
Epochs          30                                Up to 40                         20
Optimizer       AdamW, gradient norm cap          AdamW                            AdamW
                5, BF16 precision
Learning rate   Panel b                           10−3                             10−3 or 3 × 10−3
Schedule        Constant                          Cosine                           Cosine
Weight decay    10−4                              10−4                             10−4
Batch size      64                                256                              4,096
Selected by     Validation weighted               Validation nDCG@10               Validation coordinate RMSE
                macro-F1

(b) Classification learning rates by module

 Attentive reader          Tracking             Video compressor       Input adapters        Fusion transformer
                          compressor
       10−3                3 × 10−3                  10−4                   10−4                    10−5


1. Tokens. Each play is described by a list of player tokens, defined below for defense and for
   offense.
2. Matching. Token-pair similarities are aggregated with a maximum-weight one-to-one matching
   (Eq. 9), which is independent of the order in which players appear in each token list.
3. Reflection. The rubric compares the original candidate and its lateral reflection and retains the
   larger score. Reflection exchanges left and right assignments on defense, and player sides and
   quarterback rollout direction on offense.
4. Relevance grades. The score is converted into one of four relevance grades with the thresholds of
   Table B6, and grades 0 through 3 indicate increasing similarity under the corresponding rubric.

Weighted player matching. Both rubrics compute the maximum-weight matching by Hungarian
assignment. For query tokens i and candidate tokens j, let wi , wj be their weights, σij their
compatibility, and M a matching with no repeated token. We define
                     2           X wi + wj                      X              X
       A(q, c) =           max                   σij ,   Wq =       wi , Wc =      wj .    (9)
                  Wq + W c M               2                      i             j
                                      (i,j)∈M

For two eleven-player defenses, this matches all eleven tokens. For offensive token sets of different
sizes, unmatched tokens add nothing to the numerator, but their weights remain in the denominator.
A token category a with frequency pa among training tokens has weight
                                  log(1/pa )               X
                           wa =              ,     H=−         pb log pb ,                       (10)
                                      H
                                                                   b

so less frequent categories receive greater weight.



                                                      23
Preprint.




Defense. Each defender is represented by a role type (rush, man, deep zone, or underneath zone),
a charted coverage assignment when present, and a position group, which is interior defensive
line, edge, linebacker, or defensive back. Defenders without a charted coverage assignment are
represented as rushers, and plays without any charted defender assignments are excluded. Weights
are estimated separately for each zone assignment, one shared man-coverage category, and each
pass-rusher position group.
Table B5a gives the content score between two tokens of the same role type, with the following
groups.
• Deep zone. The left and right regions each combine that side’s half-field, third-field, and inside
  and outside quarter-field assignments, and the middle region combines the central third, deep-free,
  and prevent assignments.
• Underneath zone. The three families are flat coverage, curl/flat coverage, and hook/curl coverage
  together with the hole assignment, with left and right variants in the same family.
• Rush. The position groups are ordered as interior line, edge, linebacker, and defensive back.
Writing µ(c) for the reflected candidate, defensive relevance is
                                Sdef (q, c) = max{A(q, c), A(q, µ(c))}.                                (11)

Offense. Offensive tokens describe wide receivers, tight ends, running backs, and fullbacks using
snap alignment, side, position group, and route information. A player marked as running a route
becomes a route token when its charted label belongs to the twelve-label route vocabulary, and the
remaining skill-player rows become blocker tokens. When fewer than five skill-player rows are
present, synthetic offensive-line blockers fill the shortfall, and token sets are capped at seven. Route
depth is the maximum downfield displacement from the line of scrimmage between the snap and the
first recognized throw. Route-token weights use Eq. 10 with route-label frequencies among training
route tokens, and blocker tokens have weight 0.40.
For two route tokens, compatibility is
                                                               
                            route
                           σij    = 0.55Rij + 0.25Dij + 0.20Bij γij δij ,                              (12)
with the terms of Table B5b. The route families are vertical routes (go, post, corner, and wheel),
in-breaking routes (slant, in, cross, and angle), out-breaking routes (out and flat), settle routes (hitch),
and screens. A route token and a blocker token have zero compatibility, and two blockers have
compatibility γij (0.5 + 0.5Bij ). These compatibilities define the route and blocker matching score
Aoff through Eq. 9.
The context score C(q, c) is the mean of the available personnel, formation-shape, quarterback-
alignment, motion, and quarterback-drop comparisons, where formation shape is the unordered pair
of non-backfield token counts on the two sides. The offensive score combines this context score with
route and blocker matching,
                                                                                     
             Soff (q, c) = ′ max F (q, c′ )L(q, c′ ) 0.85Aoff (q, c′ ) + 0.15C(q, c′ ) ,        (13)
                            c ∈{c,µ(c)}

where F is the play-family factor and L the launch factor of Table B5c. A quarterback release with
an absolute lateral displacement below 4 yards is classed as pocket, and larger displacements define
the two rollout directions.

B.4    S IMILAR - PLAY RETRIEVAL READER

The late-interaction reader keeps one feature per valid player until the two plays are compared
(Table B4). We use the frozen fused states at the tracking positions of the side’s eleven players over
the first eight post-snap windows, excluding the ball. Their width is d = 512. Let ft,p ∈ Rd be
the frozen feature of player p at time t, mt,p ∈ {0, 1} its validity mask, and αt = softmax(η)t the
weights given by learned temporal logits ηt . For each player, the reader computes
                 P
                     αm f                                                                  
      ¯
      fp =        Pt t t,p t,p       , f˜p = f¯p + bp , ep = normalize f˜p + MLP(f˜p ) .          (14)
            max( t αt mt,p , 10−6 )

                                                    24
Preprint.




Table B5: Constants of the similarity rubric. (a) Content score between two defensive tokens of the
same role type. Tokens of different role types score 0, and the score is multiplied by 0.70 for different
position groups, except for rushers. (b) Terms of the route-token compatibility. (c) Offensive context
components and play-level factors.
(a) Defensive content score

Role type            Score 1                           Score 0.60                        Score 0.30
Man                  Any two man-coverage
                     assignments
Deep zone            Identical assignment              Same lateral region               Other regions
Underneath zone      Identical assignment              Same family                       Other families
Rush                 Same position group               Adjacent groups                   More distant groups

(b) Route-token compatibility

Term                 Weight      Value
Route label R        0.55        1 for equal labels, 0.60 for the same family, 0 otherwise
Depth band D         0.25        1, 0.60, 0.20, and 0 for bands 0, 1, 2, and 3 apart, with bands below 0, [0, 5),
                                 [5, 14), and at least 14 yards
Alignment B          0.20        Table B7
Position group γ     Factor      1 for equal groups, 0.70 otherwise
Side δ               Factor      1 for the same side, 0.85 for opposite sides

(c) Context components and play-level factors

Component                    Value
Personnel                    1 for the same category, 0.50 between two of the 11, 12, and 21 personnel categories,
                             0 otherwise
Formation shape              1 for equal shapes, 0.40 otherwise
Quarterback alignment        1, 0.50, and 0 for equal, adjacent, and two-apart bands, with band limits at −2 and
                             −4 yards
Quarterback drop             1, 0.50, and 0 for equal, adjacent, and two-apart bands, with band limits at −5 and
                             −8 yards
Motion                       1 for agreement, 0 for disagreement
Play family F                1 for equal families, 0.60 for dropback against play action, 0.50 for either against
                             RPO, 0.20 for screen against another family
Launch L                     1 for equal classes, 0.90 for opposite rollout directions, 0.75 for pocket against rollout


                   Table B6: Relevance-grade thresholds of the two similarity rubrics.
Rubric       θ1         θ2           θ3     How the thresholds are set
Defense     0.6683    0.8570        1.0     Fixed rubric cutoffs, so grade 3 requires an exact match up to tolerance
Offense      0.495    0.632        0.744    75th, 95th, and 99.5th percentiles of training-pair scores


The learned player-slot embedding bp is initialized to zero, the residual MLP has widths d, 2d, d with
GELU, and the final normalization gives a unit-length player vector ep . Offensive and defensive
readers are fitted separately, and within each reader the same parameters encode query and candidate
plays.

Matching players across plays. For a query with nq valid players and a candidate with nc valid
players, the matrix Sij = ei (q)⊤ ej (c) contains all player-pair cosine similarities. Balanced entropic




                                                          25
Preprint.




Table B7: Offensive alignment compatibility Bij . The matrix is symmetric. Alignment is backfield
for a snap depth below −2.75 yards. Otherwise, it is tight when the lateral distance beyond the
outermost lineman is below 4 yards, outside when the player is widest on its side, and slot in all other
cases.
                                           Backfield    Tight      Outside    Slot
                             Backfield          1.00        0.30      0.10   0.30
                             Tight              0.30        1.00      0.25   0.50
                             Outside            0.10        0.25      1.00   0.50
                             Slot               0.30        0.50      0.50   1.00


transport finds a soft matching between the two player sets,
            Π⋆ = arg             max              {⟨Π, S⟩ + ϵH(Π)},             s(q, c) = ⟨Π⋆ , S⟩,   (15)
                       Π1=1/nq , Π⊤ 1=1/nc , Π≥0

where the marginals give every valid player equal mass and H is entropy. We obtain Π⋆ with
log-domain Sinkhorn iterations, and the final ranking score s(q, c) averages player-pair similarities
under this matching and excludes the entropy term.

Reader supervision. For each training query, a cross-game, grade-3 candidate supplies the positive,
and the negatives are sampled below the first relevance threshold, two from each of four rubric-score
bins. Negatives may come from any training game, and there are no additional in-batch negatives.
The reader is trained with an InfoNCE-style objective (van den Oord et al., 2018), and only the reader
parameters are optimized. Each representation receives its own reader, and validation nDCG@10
selects it separately for offense and defense.

Ranking metrics. We report nDCG and Precision at ranks 1 and 10. nDCG rewards all nonzero
relevance grades and their rank order, with gain 2g − 1 for grade g, whereas Precision measures the
fraction of grade-3 matches among the top k results. Both metrics average over queries, separately
for offense and defense.

B.5   P LAYER - MOTION FORECASTING

The forecasting reader maps an observed play prefix to player coordinates over the next second
(Table B4). It predicts all ten samples in this interval directly from the observed features and
kinematics. In the entity-token configuration, a player’s feature concatenates its fused state at the
tracking position and its prediction-query feature before the final tracking projection (Eq. 8), with
each component independently normalized across channels. The prediction query attends to both
modalities in the current observed window, so the combined feature includes current-window video
and earlier context, and it uses no observations after the forecast cutoff.

Coordinate output. Let t⋆ denote the observation cutoff in seconds relative to the snap. For entity
p, write ft⋆ ,p for the feature available at this cutoff, rt⋆ ,p ∈ R2 for its last observed position in
yards, and ut⋆ ,p ∈ R2 for its last observed velocity in yards per second. The reader R outputs ten
two-dimensional residuals for the next second,
                   rbt⋆ +∆j ,p = rt⋆ ,p + ∆j ut⋆ ,p + R([ft⋆ ,p ; rt⋆ ,p /10; ut⋆ ,p /10])j ,
                                  j                                                              (16)
                          ∆j =      ,     j = 1, . . . , 10.
                                 10
The term rt⋆ ,p + ∆j ut⋆ ,p extrapolates at constant velocity, and the learned residual adjusts this
trajectory. For entity tokens, the reader normalizes the concatenated feature, position, and velocity
vector and applies a hidden linear layer, GELU, and an output linear layer. For shared compressed
tokens in the token-budget comparison, it normalizes the feature vector and concatenates a learned
entity-slot embedding, which identifies the entity to decode, and the kinematic inputs.



                                                       26
Preprint.




Fitting and coordinate RMSE. We fit the reader by minimizing squared position error over
valid targets. Training examples can include the ball, but all reported forecasting metrics exclude
it. Tracking and fusion use separately fitted readers with the same architecture family, fitting data,
budget, and selection rule. Let V be the set of valid evaluated player frames in the next second, with
predicted and true coordinates (x̂i , ŷi ) and (xi , yi ). We report
                                        sP                                    
                                                                2            2
                                               i∈V (x̂i − xi ) + (ŷi − yi )
                           RMSE =                                                ,                (17)
                                                             2|V|
which averages over both spatial coordinates as well as valid player frames and is in yards. The
next second covers ten offsets after the cutoff, so the reported RMSE measures error throughout this
interval.

Autoregressive rollout. For longer horizons, we roll the model out autoregressively, with the
observed multimodal prefix as context. At each rollout step, (1) predicted tracking tokens are fed
back into the fusion model, while predicted video tokens are not, (2) video slots after the observation
cutoff contain the learned null token, and (3) the same next-second coordinate reader decodes the
prediction. From the second step onward, the reader’s position and velocity inputs come from the
preceding prediction in place of the last observed values. We report coordinate RMSE over each later
second, and the tracking-only model is rolled out in the same way.

B.6   C ONFIDENCE INTERVALS

Confidence intervals for retrieval and rollout come from a bootstrap that resamples test games
(Table B3). For a single model, each resample draws query games with replacement and keeps all
queries of the games it draws, and the model, database, and ranked results all stay the same. The
2.5th and 97.5th percentiles of the resampled mean give the 95% interval. For the difference between
fusion and its tracking-only model or its video-nulled control, in retrieval and in rollout, we use a
paired version. Each resample draws the test games with replacement, scores both models on the
same games, and pools the five reader seeds, and the percentiles of the resampled difference give the
interval.

C     BASELINES

In this section, we give the architectures, adaptations, and fitting settings of the baselines. Each
baseline is evaluated on the same plays, intervals, and splits as NFL-World.

C.1   T RACKING BASELINES

The tracking baselines are BDB, STT, and Sports-Traj (Table C1).
• BDB. The BDB baseline first learns a tracking representation through supervised trajectory predic-
  tion. Its temporal convolutional encoder processes each player separately, and a player transformer
  combines the resulting features. Inputs include position, orientation, and velocity, together with
  team side and the last observed position, and partially observed input windows are padded. The
  competition-specific landing-point and receiver-role inputs are not available here, and training uses
  the main Gaussian negative log-likelihood, without the auxiliary speed and acceleration loss, and a
  single model. Dynamic features and displacement targets are standardized using training-set statis-
  tics. For classification, this representation is frozen, and the reader attends to its post-transformer
  features across valid times and players, after per-channel standardization using training-set statistics.
  A single fitted reader state supplies all reported task scores.
• STT. STT is trained end to end as a supervised classifier, following its original training recipe, which
  makes it the exception to frozen-backbone baseline classification. The six input features are position
  relative to a fixed football anchor, two velocity components, team side, and distance to the anchor.
  After input batch normalization and feature embedding, the transformer processes the 22 players
  within each frame. Mean pooling over players and valid frames yields a play vector, and the original


                                                   27
Preprint.




  decoder maps this vector to separate task-specific linear heads. Training averages unweighted
  cross-entropy across the trained tasks, ignoring missing labels. For forecasting, STT uses a
  separate model, in which a SportsTransformer encodes the players within each observed frame,
  temporal averaging yields a feature for each player, and a head predicts all future displacement
  frames directly. This forecaster is trained end to end on displacement targets standardized using
  training-set statistics, and its input augmentation and standardization follow the BDB window
  pipeline.
• Sports-Traj. We also train Sports-Traj (Xu & Fu, 2025) on our training plays with its released
  code and recipe, select its history length on validation, and score it on the same test windows with
  the same coordinate RMSE. Its released checkpoint reproduces the published Football-U result
  (Table D4), and its four-second result comes from a separate model trained with a four-second
  future.
For the next-second comparison, we evaluate the first ten predicted frames from each fitted BDB and
STT forecaster, and the two-, three-, and four-second rows use the following blocks of ten frames of
the same predictions. These are direct predictions from the unchanged trained output heads.

                      Table C1: Training settings of the BDB and STT baselines.
Setting          BDB                         BDB reader           STT classifier       STT forecaster
Architecture     Temporal convolution per    Attentive reader,    8 layers, width      SportsTransformer
                 player, then a 3-layer,     4 heads, one         512, 16 heads,       per frame, head of
                 8-head transformer of       query per task       feed-forward         hidden width 512
                 width 256 and                                    width 2,048,
                 feed-forward width 1,024                         dropout 0.3,
                                                                  decoder width 128
Input            Up to 20 frames at 10 Hz,   Frozen features of   48 frames sampled    20 frames,
                 augmented by temporal       width 256            across the play      augmented as BDB
                 shift with probability
                 0.675, rotation and
                 reflection with
                 probability 0.5 each, and
                 Gaussian position shifts
                 of 1 and 1.5 yards
Output           48 future displacement      Class logits         Class logits         48 future
                 frames                                                                displacement frames
Loss             Gaussian negative           Class-weighted       Unweighted           Masked
                 log-likelihood              cross-entropy        cross-entropy        mean-squared error
Optimizer        RAdam                       AdamW                AdamW                AdamW
Learning rate    5 × 10−4 , constant         10−3 , constant      10−4 , constant      10−4 , cosine
Epochs           35                          30                   Up to 200,           35, patience 10
                                                                  patience 10
Other settings   Weight decay 10−4 ,         Weight decay         Batch size 256, as   Weight decay 10−4 ,
                 batch size 64, gradient     10−4 , batch size    64 × 4               gradient norm cap 1,
                 norm cap 200, FP16          256, gradient        accumulation steps   FP16
                                             norm cap 5
Selected by      EMA with decay 0.9995,      Task-weighted        Validation           Validation RMSE
                 RMSE over 48 frames         validation score     macro-F1             over 48 frames


C.2       V IDEO BASELINES

Every video baseline keeps its backbone frozen and receives video through its native preprocessing
pipeline (Table C2). We compare Cosmos-Predict2.5-2B (NVIDIA et al., 2025b), the Wan2.2-5B
video backbone of Motus (Bi et al., 2026), Qwen3-VL-2B, InternVL2.5 (InternViT), and the public


                                                     28
Preprint.




and football-adapted V-JEPA 2.1 ViT-B checkpoints. Every model receives the same clips and
observed play intervals, and frames beyond the last used second repeat the boundary frame. Both
diffusion models receive a fixed, task-neutral scene description shared across plays, retained after a
validation comparison with an empty prompt, and the action tokens of Motus remain noise.

Classification readers. For Cosmos, Motus, and Qwen3-VL, we extract hidden states at video-
token positions and pool them into 6 × 6 spatial cells at two temporal slices per second. Features
are standardized per dimension using training-set statistics, a learned linear projection maps each
backbone’s feature width to a common width, and the same attentive reader uses learned task queries
and separate classification heads (Table C3). For Cosmos and Motus, validation also selects between
neutral and empty text conditioning. The reported InternVL2.5 and public V-JEPA 2.1 rows use
native-feature readers. InternVL2.5 uses the frozen InternViT-300M-448px-V2_5 vision encoder
without a language model, and each reader uses self-attention blocks followed by learned-query
cross-attention and an MLP, with separate task heads.

Forecasting heads. For each play and cutoff second t, we use tokens from seconds t − 1 and t,
standardized using training-set statistics, and all features exclude frames after the forecast cutoff.
Each model uses the same coordinate-head design, which is a linear projection with learned position
embeddings, followed by either mean pooling or per-player cross-attention. Attention queries encode
player identity, last observed position, and velocity. A two-layer MLP combines the readout with
these player attributes and predicts offsets from constant-velocity motion for the ten frames of the
target second.
We fit a separate head for each of the first four future seconds, with backbone weights frozen. We
retain the best validation epoch and jointly select the feature layer, readout, and learning rate by
mean validation coordinate RMSE across the three horizons, before evaluating test once, and the
fourth-second head reuses the selected configuration. All these baselines use the same evaluation
windows and coordinate-RMSE definition as Table 1c.

Feature extraction.    The backbones differ in how features are extracted for a forecast cutoff.
• Cosmos. We use the publicly released, post-trained Cosmos-Predict2.5-2B. The video autoen-
  coder produces 24 latent frames per segment, and we add Gaussian noise and run one diffusion-
  transformer forward pass in text-to-world mode. The noise level stays fixed while feature depth is
  selected on validation. Because Cosmos attends across its entire segment, we construct a separate
  segment for each forecast cutoff, ending at the last allowed video frame and padding at the clip
  start when insufficient history is available. The head reads tokens for seconds t − 1 and t, while the
  encoder can use earlier observations within that segment. Replacing every frame after the cutoff
  leaves the extracted features bit-identical.
• Motus. We use the publicly released Motus checkpoint. Its mixture-of-transformers combines a
  Wan2.2-5B video expert, a vision-language expert, and an action expert, and this baseline reads
  the video expert. The vision-language expert has identical weights to public Qwen3-VL-2B and is
  evaluated separately in the Qwen3-VL row. After encoding with the Wan2.2 video autoencoder, the
  conditioning frame remains clean and the following frames are noised. We run one forward pass
  through the full mixture-of-transformers, and the action stream remains pure noise, so no action
  information is supplied. Because the video expert attends across its entire chunk, we construct
  a separate native chunk for each forecast cutoff t, which ends at or before the last allowed video
  frame and covers observations from both seconds t − 1 and t. Replacing every frame after the
  cutoff leaves the extracted features bit-identical.
• Qwen3-VL, InternVL3.5, and V-JEPA. The two vision-language models, Qwen3-VL-2B and
  InternVL3.5-2B (Wang et al., 2025), are read through their language models. Visual processing in
  the VLMs is confined to short, non-overlapping frame groups and their language models are causal,
  while V-JEPA encodes each second independently. For InternVL3.5, validation selects layer 11
  with per-player attention.




                                                  29
Preprint.




Table C2: Video input of each frozen video baseline, and the layer and readout selected on validation
for forecasting.
Model                    Frames                      Resolution     Other settings              Forecasting
                                                                                                readout
Cosmos-Predict2.5-       Consecutive 93-frame        480 × 832      VAE latents noised at       Block 11, mean
2B                       segments at 16 fps                         t = 0.5, one                pooling
                                                                    denoising step, blocks
                                                                    11, 15, 19, and 23 of
                                                                    28 compared
Motus (Wan2.2-5B         1.6 s chunks of one         352 × 640      Noise level σ = 0.5,        Layer 9, mean
video)                   conditioning frame                         layers 9, 14, 19, and       pooling
                         and eight frames at                        24 of 30 compared
                         5 Hz
Qwen3-VL-2B              64 frames at 4 fps,         640 × 352      Video precedes text         Layer 15,
                         with timestamps                                                        per-player
                                                                                                attention
InternVL2.5              One frame per second        448 × 448      Bicubic resizing,           Not used
(InternViT)                                                         ImageNet
                                                                    normalization
V-JEPA 2.1 ViT-B         Four-frame,                 384 × 384      None                        Block 12,
                         one-second windows                                                     per-player
                                                                                                attention


                            Table C3: Readers fitted on frozen video features.
Setting                   Classification on pooled       Classification on native       Forecasting
                          features                       features
Backbones                 Cosmos, Motus,                 InternVL2.5, public            All five video baselines
                          Qwen3-VL                       V-JEPA 2.1
Tokens per second         72                             1,024 for InternViT, 1,152     72, from the last two
                                                         for V-JEPA                     observed seconds
Reader                    Linear projection to width     Three 16-head                  Linear projection to width
                          768, then an attentive         self-attention blocks,         512, then mean pooling or
                          reader with task queries       learned-query                  per-player cross-attention
                                                         cross-attention, and an        and a two-layer MLP
                                                         MLP
Epochs                    30                             20                             20
Learning rate             10−3                           10−4                           10−3 or 3 × 10−3 , cosine
                                                                                        schedule
Other settings            Class-weighted                 Weight decay 0.8 for           Squared offset error,
                          cross-entropy, AdamW,          InternViT and 0.1 for          AdamW
                          weight decay 10−4 , batch      V-JEPA, batch size 16
                          size 256, gradient norm
                          cap 5
Selected on validation    Feature layer among four       Configuration and fitted       Feature layer, readout, and
                          candidates                     state                          learning rate


C.3       R ETRIEVAL BASELINES

The retrieval baselines use the similarity rubric of Appendix B.3 and the ranking metrics of Ap-
pendix B.4 (Table C4).


                                                        30
Preprint.




• Raw tracking with late interaction. We train the reader of Appendix B.4 on each player’s raw
  tracking in the window, which is ten frames of seven kinematic features, with the same rubric pairs,
  training budget, and validation selection.
• Chalkboarding. We re-implement Chalkboarding (Sha et al., 2016) using role-aligned trajectories.
  Gaussian role templates are fitted on training plays through alternating Hungarian assignment
  and Gaussian refitting. Frame-level assignments are combined over the observed window, with
  vote collisions resolved by Hungarian assignment on vote counts. Ranking uses the Euclidean
  distance between role-aligned trajectories and takes the smaller distance to the original and mirrored
  database play, and search is exhaustive.
• play2vec. We reproduce play2vec (Wang et al., 2019) by porting the released implementation
  to PyTorch. Tracking segments become occupancy grids, and segments merge into vocabulary
  entries by Jaccard overlap. One corrupted copy perturbs a share of positions with Gaussian noise.
  Segment embeddings are trained with sampled-softmax skip-gram, and an LSTM encoder-decoder
  then reconstructs clean token sequences. The top-layer encoder cell state is the play embedding,
  and retrieval uses Euclidean distance with mirror minimization. Validation nDCG@10 selects the
  reader epoch separately for offense and defense.


                  Table C4: Settings of the Chalkboarding and play2vec baselines.
Baseline         Setting             Value
Chalkboarding    Role templates      Eleven roles, using each side’s eleven players
                 Observed window     Three post-snap seconds for defense, five for offense, selected on
                                     validation
play2vec         Segments            Ten frames, occupancy grids with 3-meter cells
                 Vocabulary          Segments merge at a Jaccard threshold of 0.3
                 Corrupted copy      20% of positions perturbed with Gaussian noise of standard deviation 1
                                     meter
                 Skip-gram           20 epochs
                 Encoder-decoder     Two-layer LSTM, ten epochs, Adam, value clipping at 5


C.4   R EFERENCE PREDICTORS

The remaining baselines are the majority class, constant velocity, and random ranking. For each
classification task, the majority-class baseline predicts the most frequent class in the training set for
every evaluation play. The constant-velocity baseline extrapolates each player’s last observed position
with its last observed velocity. It has no trainable parameters and is evaluated with the coordinate
RMSE of Appendix B.5, excluding the ball, and the same extrapolation is continued for later seconds.
Random ranking reports the analytic expectation under a uniformly random ordering of database
plays.

D     A DDITIONAL RESULTS
In this section, we report additional results that support the comparisons of Section 4.

D.1    C LASSIFICATION WITH A FROZEN REPRESENTATION AND ACROSS SEEDS

NFL-World’s play classification results hold with a frozen representation and across seeds (Table D1).
With the whole model frozen and only the attentive reader trained, NFL-World still outperforms
all baselines, including BDB, the strongest one. In these frozen rows, no NFL-World parameter is
updated. We train only the attentive reader, with the reader recipe of the frozen baselines (Table C1),
and we vary the reader seed while the pretrained model stays fixed.
Under our lightly tuned recipe, NFL-World improves over the tracking-only model across three
pretraining seeds, and the 95% interval of the paired gain excludes zero. In these rows, we start


                                                   31
Preprint.




from three pretrained checkpoints, seed 0 from the main experiments and two additional pretraining
runs with different seeds. For each checkpoint, we fit the classifier as in Appendix B.2, for both
NFL-World and its tracking-only model. The interval is a Student t interval over the three paired
differences.

Table D1: Classification with a frozen representation and across seeds. The weighted overall score
(%) is given as mean ± standard deviation, and the last row is the paired gain in percentage points
with its 95% interval.
            Representation        Model                       Seeds                             Overall
            Frozen                BDB                         5 reader seeds              81.72 ± 0.42
            Frozen                NFL-World                   5 reader seeds              82.24 ± 0.37
            Lightly tuned         Tracking only               3 pretraining seeds        82.73 ± 0.14
            Lightly tuned         NFL-World                   3 pretraining seeds        83.40 ± 0.34
            Lightly tuned         NFL-World − tracking only   Paired                 +0.68 [0.19, 1.16]


D.2   F USION AGAINST THE TRACKING - ONLY MODEL ACROSS READER SEEDS

Fusion keeps its advantage over the tracking-only model across five reader seeds (Table D2).
• Fusion is ahead in defensive retrieval. We compare the defensive nDCG@10 of the two models
  over the same five reader seeds.
• Fusion is ahead in rollout from three seconds onward. Each model is chained autoregressively
  with its own coordinate reader, following Appendix B.5. Fusion is worse at one second and has an
  interval spanning zero at two seconds.
• Nulling the observed video increases the rollout error at every horizon. Each 95% interval
  excludes zero. In this control, each pair uses the same fusion checkpoint and coordinate reader.
  We replace only the video tokens in the observed prefix by the learned null token and refit nothing.
  Video slots after the cutoff are null in both conditions, and only tracking is rolled forward.
All intervals use the paired bootstrap of Appendix B.6.

Table D2: Fusion against the tracking-only model and the video-nulled control over five reader seeds,
with 95% paired game-bootstrap intervals. (a) Defensive retrieval. (b) Rollout RMSE differences
in yards, where negative values favor fusion. The video-nulled control keeps the fusion model and
reader fixed within each pair.
(a) Defensive nDCG@10

          Fusion                       Tracking only              Difference                  95% interval
            .516                           .493                       +.023                  [+.009, +.038]

(b) Rollout RMSE differences

                            Fusion − tracking only                             Fusion − video nulled
Horizon              Difference               95% interval             Difference               95% interval
1s                    +.0074               [+.0069, +.0079]             −.0015               [−.0018, −.0011]
2s                    −.0001               [−.0036, +.0022]             −.0035               [−.0044, −.0025]
3s                    −.0485               [−.0642, −.0392]             −.0049               [−.0069, −.0032]
4s                    −.1169               [−.1528, −.0935]             −.0061               [−.0099, −.0032]
5s                    −.2050               [−.2668, −.1644]             −.0062               [−.0111, −.0018]




                                                         32
Preprint.




D.3    T OKEN BUDGET AND FORECASTING

Next-second forecasting depends on keeping one tracking token per entity, and it is not affected by
video compression (Table D3). The comparison varies the tracking budget with one video token and
uses the entity-slot coordinate reader of Appendix B.5. With one tracking token per entity, we also
replace the single video token by the native video tokens. These are the next-second forecasting
results discussed in the main text.

               Table D3: Token budgets and next-second coordinate RMSE in yards.
                               Tracking tokens    Video tokens    RMSE
                                             1               1     .2775
                                             4               1     .2805
                                             8               1     .2860
                                            23               1     .1685
                                            23           1,152     .1691


D.4    E VALUATION ON F OOTBALL -U

NFL-World’s frozen representation transfers to Football-U, a public dataset of NFL tracking from the
2017 season without video (Table D4). With only a one-second reader fitted on Football-U, it has
lower error than both constant velocity and the released Sports-Traj checkpoint (Xu & Fu, 2025).

Table D4: Forecasting on the full Football-U test set (2,624 sequences with 22 players). All methods
observe three seconds. Coordinate RMSE is in yards, and lower is better. NFL-World’s representation
is frozen, and only its one-second reader is fitted on Football-U. The released Sports-Traj checkpoint
reproduces the published Football-U result (minADE20 3.55).
                           Model                                 1s        2s
                           Constant velocity                    .563   2.369
                           Sports-Traj (released checkpoint)   3.148   4.014
                           NFL-World                            .341   1.281

We evaluate NFL-World pretrained on our data, and its inputs use only Football-U’s positional
tracking, as follows.
• Velocity, speed, direction, and acceleration are computed from consecutive positions.
• Team assignments follow the dataset’s agent order.
• The snap is the ball’s first motion.
• The offense is the team of the player nearest the ball at that time.
• Video slots contain the learned null token.
We fit only the one-second coordinate reader, on Football-U’s training sequences, and obtain two-
second predictions by autoregressive rollout with the same reader (Appendix B.5). Sports-Traj uses
its released Football-U checkpoint. Both models observe three seconds and predict the next two
seconds.

E     A NALYSIS DETAILS

In this section, we specify the model variants and measurements behind the analyses of RQ2 to RQ5.
Representation training follows Appendix A, and readers follow Appendix B.




                                                  33
Preprint.




E.1   F USION DESIGNS AND TRAINING VARIANTS

All fusion designs in Figure 3a build on the same pretrained modality representations and differ in
the fusion mechanism. Classification fitting follows Appendix B.2.
• Interleaved fusion. The reference follows Appendix A.5. The tracking block predicts current
  video, and the video-conditioned block predicts next-window tracking.
• Joint prediction. Tracking and video tokens from the same window attend to one another and to
  earlier windows, and separate heads predict both next-window modality blocks.
• Gated cross-attention. The Flamingo-style pathway (Alayrac et al., 2022) introduces video
  through gated residual cross-attention, s′ = s + tanh(α) CrossAttn(s, z v ), followed by a gated
  feed-forward update. The reported cross-attention coefficient tanh α is near zero (Figure 3a),
  indicating a small residual contribution through that gate.
• Late concatenation. Projected modality tokens are concatenated and passed directly to the attentive
  reader, bypassing the fusion transformer.
Removing video-target prediction sets its loss weight to zero while retaining both input streams, and
removing modality dropout always supplies both streams. In the dropout comparison, both variants
receive both inputs during evaluation, so the only intervention is dropout during training. These
variants train fusion for 50 epochs.
From-scratch training jointly optimizes the tracking and video pathways, including the compressors
and the fusion pathway, without first learning separate modality representations. Tracking is randomly
initialized, and video starts from the public pretrained encoder. The run uses an ungated cross-
attention fusion pathway and predicts a next fused-state target from EMA copies of the complete
target-producing pathway, whereas the staged recipe predicts fixed modality targets. This is the
from-scratch experiment shown in Figure 3c.

E.2   P REDICTIVE DIAGNOSTICS

The predictive diagnostics measure latent losses directly. Figure 3b measures video-prediction loss
under tracking-only, video-only, and combined inputs, and it uses the same trained predictor under all
three input conditions.
We measure predictive skill against a copy baseline, which repeats the preceding window’s target.
We evaluate it on the same valid target positions and with the same loss as the learned predictor,
and define rcopy = Lpred /Lcopy . Figure 3c plots the mean of the logged prediction-to-copying loss
ratios within each epoch. In this from-scratch training trajectory, the ratio settles around one after an
initial decline, indicating no sustained improvement over copying. Figure 5c uses the same baseline
definition within each video-target space and reports 100(1 − rcopy ), where zero means the same
loss as copying and positive values mean lower loss. These copy comparisons use training losses.

E.3   M ODALITY CONTRIBUTION

We compare full fusion with two counterparts, the video-nulled model and the tracking-only model.
• Full fusion. It uses both observed modalities.
• Video-nulled model. It is the same pretrained fusion model with every video input token replaced
  by its learned null token throughout the play. Classification and retrieval fit separate readers for
  this input condition under the same task-specific protocols, and for retrieval, video is nulled during
  reader fitting, database construction, and query evaluation.
• Tracking-only model. It is the pretrained tracking model that supplies tracking features to the
  corresponding fusion model, and its downstream reader is fitted without video or fusion.
The multi-seed results and the rollout control are in Appendices D.1 and D.2.




                                                   34
Preprint.




E.4     C OMPRESSION CONFIGURATIONS AND DIAGNOSTICS

The compression comparison changes one token budget at a time. For classification, we vary the
tracking budget with one video token and the video budget with one tracking token per entity, at the
budgets shown in Figure 5a. Retrieval varies the video budget with one tracking token per entity.
Modality predictors are fitted for the corresponding configurations before 50 epochs of fusion training
and fresh downstream reader fitting. The entity-token configuration bypasses the tracking compressor,
and the configuration with the native video tokens bypasses video compression. Classification fitting
follows Appendix B.2, including adaptation of any active compressors.
Figure 5c uses the copy-loss reduction of Appendix E.2, with each model compared with copying in
its own video-target space. Figure 5d measures variation among valid fused-state rows from the test
split for the one-token configuration and the entity-token configuration, where each row is a fused state
at a valid token position. The effective-rank diagnostic (Roy & Vetterli, 2007) centers valid state rows
feature-wise, normalizes the singular values of a 4,096-row matrix, and takes the exponential of their
entropy. It summarizes how broadly variation is distributed across feature directions, so concentration
in a few directions gives a lower value, while equal singular values across r directions give r. The
accompanying feature-spread statistic averages the per-feature standard deviation over valid rows.
Rank describes the distribution of variation, and standard deviation describes its magnitude.

E.5     T RAINING COMPUTATION

Table E1 gives the training cost of each NFL-World stage, which is the source of the reductions
reported in RQ4 and of our points in Figure 6a. We count the dense matrix products and convolutions
needed to train on one reference play of twelve one-second windows, forward and backward, including
the EMA target passes. NFL-World trains on cached features of the frozen video encoder, so that
encoder and the downstream readers are outside the count. For BDB and STT we count the complete
models with their own objectives. For InternVL2.5 and Cosmos we estimate one update of the full
backbone from its layer shapes, and their scores use frozen features. These estimated updates cost
approximately 99× and 22,000× as much as the video-compressor stage, respectively.

Table E1: Training computation per reference play for each NFL-World stage, in GFLOPs, with two
FLOPs per multiply-add.
Stage                            What is counted                              Tokens per play    GFLOPs
Tracking (“Ours: tracking”)      Encoder, one-token compressor, predictor,                          13.06
                                 EMA target forward
Video compressor                 Compressor, projection, predictor, EMA                           263.20
                                 compressor
Fusion, compressed               Input adapters, fusion transformer,                       24        2.81
                                 prediction heads
All three stages (“Ours:         One pass through each stage                                      279.07
compressed”)
Fusion, uncompressed (“Ours:     Input adapters, fusion transformer,                   14,100    9,084.89
uncompressed”)                   prediction heads


E.6     DATA AND MODEL SCALING

The scaling sweep crosses three training-data fractions with three fusion widths, and every cell
repeats the full staged protocol (Figure 6b). We use one token per modality per second throughout.
In each cell, the corresponding data subset supplies modality representation learning, fusion training,
and downstream reader fitting. Modality representations are frozen during fusion training, and the
validation and test splits stay fixed across the sweep. Every fusion fit is followed by the reader fitting
and validation selection of Appendix B. Fusion depth and attention-head dimension stay fixed, with
4, 8, and 12 heads at the three widths.


                                                   35
Preprint.




We use a µP-style width-dependent parameterization (Yang et al., 2021) with reference width
d0 = 512. The learning rate forphidden and output matrices is η(d) = η(d0 )d0 /d, and output-head
initialization is multiplied by d0 /d. Input adapters, embeddings, normalization parameters, and
biases retain their base learning rates. This rule is applied within the same warmup and cosine
schedule used for the reference-width model.
Reported GFLOPs count fusion training only, over all 50 fusion-training epochs, excluding modality
pretraining, football-specific video adaptation, downstream readers, and evaluation. Figure 6b places
each measured configuration at its total fusion-training compute and classification score. A point is
dominated when another measured configuration achieves at least its score with no more compute,
improving strictly on at least one of those quantities. The dashed line connects the remaining,
nondominated points in increasing compute order, and it summarizes the tradeoff between compute
and performance among the nine measured configurations.




                                                 36
