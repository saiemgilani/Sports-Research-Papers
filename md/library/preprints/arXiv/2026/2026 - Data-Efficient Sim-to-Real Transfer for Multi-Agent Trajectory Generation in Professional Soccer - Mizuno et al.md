<!-- source: library/preprints/arXiv/2026/2026 - Data-Efficient Sim-to-Real Transfer for Multi-Agent Trajectory Generation in Professional Soccer - Mizuno et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.42244 -->
<!-- authors: Takayuki Mizuno, Shouji Fujimoto, Atushi Ishikawa, Takuma Narizuka, Hiroshi Iyetomi -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Data-Efficient Sim-to-Real Transfer for Multi-Agent Trajectory Generation in Professional Soccer

                                         RESEARCH



                                           Data-Efficient Sim-to-Real Transfer for Multi-Agent Trajectory

                                                                     Generation in Professional Soccer

                                                 Takayuki Mizuno1*, Shouji Fujimoto2 , Atushi Ishikawa2 , Takuma Narizuka3 ,
                                                                              Hiroshi Iyetomi3
                                           1*
arXiv:2612.42244v1 [cs.LG] 25 Dec 2026




                                                National Institute of Informatics, 2-1-2 Hitotsubashi, Chiyoda-ku, Tokyo 101-8430, Japan.
                                                 2
                                                   Department of Information Engineering, Kanazawa Gakuin University, 10 Sue-machi,
                                                                          Kanazawa, Ishikawa 920-1392, Japan.
                                                  3
                                                    Department of Data Science, Rissho University, 1700 Magechi, Kumagaya, Saitama
                                                                                     360-0194, Japan.


                                                                 *Corresponding author(s). E-mail(s): mizuno@nii.ac.jp;


                                                                                              Abstract

                                            Multi-agent trajectory generation in professional soccer is constrained by the cost and scarcity of

                                            tracking data. We propose a data-efficient sim-to-real framework: an autoregressive Transformer is

                                            pretrained on 4250 of the 5000 eSoccer matches—soccer video-game matches played automatically

                                            with eFootball™—with the 22 players and the ball represented as discrete position tokens, and

                                            adapted to Japan’s 2023 J1 League tracking data by low-rank adaptation (LoRA). The target

                                            is a whole half rather than a short local play: because play boundaries are tokens, the model

                                            starts from three frames and, with no further real input, generates all players and the ball to the

                                            end of the half, across dead balls and restarts, without restart-type labels. Pretraining greatly

                                            reduces the real data required: LoRA with 50 matches reaches the test loss of scratch training

                                            with all 245 (0.6697 versus 0.6695; roughly fivefold), LoRA with 10 matches that of about 130

                                            scratch matches, and full fine-tuning performs similarly. None of the generated first halves (500

                                            eSoccer, 306 J1) meets our predefined severe-breakdown criteria, restart-position consistency is

                                            comparable to real data (J1: 97.9% versus 96.8%), and the distributions of goals per half, play

                                            duration, ball-to-nearest-player distance, and speed largely follow those of real matches in both

                                            domains. An open-data experiment with FootySim and SkillCorner reproduces the transfer benefit

                                            (cross-entropy 0.773 to 0.650). Simulated soccer, despite its domain gap, supplies transferable

                                            spatiotemporal structure for whole-half generation of professional soccer from scarce real data.
                                            Keywords: eSoccer, low-rank adaptation, multi-agent trajectory generation, parameter-efficient fine-tuning,
                                            sim-to-real transfer, soccer tracking data, synthetic data pretraining



                                                                                                   1

1 Introduction

Soccer is a rare example of a fully observed human many-body system: the positions of 22 players and the

ball are recorded at every instant [1], and individual decisions accumulate into collective patterns such as

formations, pressing, and the switching between attack and defense [2]; the game is thus a representative

instance of multi-agent trajectory generation [3, 4]. Our target is not the forecasting or imputation of a local

play but the long-horizon generation of the in-play trajectories of all 23 entities over a whole half, across

play boundaries: the end of a play and the restart configuration after the dead ball are handled by the

same sequence model, which must therefore acquire the “grammar” of the game, in which a ball leaving the

field is followed by a restart from a rule-determined position (throw-in, corner kick, goal kick, or kick-off),

without being given the restart type. Existing sports trajectory models [5–11] forecast, impute, or generate

scenes of seconds to tens of seconds within a play, and reinforcement-learning (RL) systems built on football

simulators [12–15] learn winning policies, mostly in simplified small-sided scenarios; statistically reproducing

the collective motion of real matches is outside their scope (Section 2). Such generation supplies synthetic

tracking data, tactical what-if simulation, and a testbed for collective-motion science [1].

   The obstacle is data. Professional optical tracking data are commercial products with substantial cost,

licensing, and redistribution restrictions [1], a league season yields at most 300–380 matches (here, all 306

matches of the 2023 season of Japan’s first division, the J1 League, from DataStadium [16]), and open data

are far smaller (20 A-League matches from SkillCorner [17]). A whole season is only about 1.6 × 108 tokens

in our representation (≈ 5 × 105 per match), orders of magnitude below the corpora used to pretrain large

language models, and our scratch-training curve (Section 5.1) confirms the data-limited regime: from scratch,

245 real matches reach a test loss (0.6695) no better than 50 matches with a pretrained model with low-rank

adaptation (LoRA) (0.6697), and 10 matches give 0.883 against 0.699 with LoRA. For the model size, training

setup, and data used here, real tracking data alone are therefore insufficient; the question is how such a model

can be established when real data are this scarce.

   Our answer is to treat game simulation as a large-scale synthetic data source. Throughout this paper,

eSoccer denotes soccer video games in general; such a game embeds the rules, the pitch geometry, and the

roles and interactions of eleven players per team, and generates matches cheaply in bulk [18, 19]. As the

eSoccer platform we adopt eFootball™ (Konami Digital Entertainment) [20] and use 5000 matches played

automatically between its built-in artificial intelligence (AI) teams, 16 times the number of J1 matches: each

30-minute match is about 1.6 × 105 tokens of in-play frames in our representation, and the corpus about 8 × 108

tokens. eSoccer is, however, not real soccer: there is a reality gap [19] in speeds, play duration (per-match mean

113 s versus 33 s in J1), ball control (the ball is within 0.5 m of a player 16% versus 48% of the time), and

event frequencies, and the pretrained model applied to J1 without adaptation attains a test loss of 1.196 versus

0.646 after adaptation. Our hypothesis is that eSoccer supplies, in abundance, the spatiotemporal structure



                                                        2

common to all soccer (positioning, interaction, formations, the connection between consecutive plays), so

that a small amount of real data suffices to correct what is specific to human professional matches (speed,

event frequency, inter-team distance); hence large-scale synthetic pretraining followed by parameter-efficient

adaptation with LoRA [21]. For machine learning on big data, the same recipe (volume from about 8 × 108

synthetic tokens, value from a real sample five times smaller, veracity from statistical verification) applies to

any data-scarce multi-agent spatiotemporal domain, such as traffic, crowds, or in-store customer flows.

   We model soccer as a language: trajectories are verbalized as sequences of discrete position and entity

tokens with end-of-frame ([EOF]) and end-of-play ([EOP]) delimiters, and a decoder-only Transformer based

on the Large Language Model Meta AI (LLaMA) architecture [22] (125.9 million parameters) is trained

by next-token prediction, given only the word order and no interaction rule. This continues our group’s

language-model approach to human mobility [23–26] and extends it from a single agent within one data

source to a coupled system of 23 interacting entities transferred from a synthetic game engine to human

professional matches, validated by rule consistency and collective statistics rather than position-prediction

accuracy (Section 2). Three adaptation strategies, training from scratch on J1 data only, full fine-tuning,

and LoRA [21], are compared with 10 to 245 J1 training matches under the same architecture, batch size,

optimization-step budget, and checkpoint-selection protocol, with method-specific learning rates.

   We ask three research questions (RQs). RQ1 (data efficiency): by how much does eSoccer pretraining

reduce the real data needed for J1 generation, and does the choice between full fine-tuning and LoRA

matter? RQ2 (soccer plausibility): to what extent do generated matches agree with, and where do they depart

from, real matches in physical plausibility, consistency with the laws of the game, and the distributions of

soccer statistics, assessed in eSoccer and J1 with 95% confidence intervals (CIs) from match-level t-tests,

the size of a difference being judged against the between-match standard deviation (SD) of real matches?

RQ3 (reproducibility): can the pipeline be reproduced from public resources (FootySim [27], SkillCorner [17])

without the commercial data?

   Our contributions are threefold. (1) A data-efficient sim-to-real pipeline: eSoccer pretraining followed

by parameter-efficient adaptation, in which pretraining is what matters, most at the 10–25-match scale of

open datasets, where LoRA is worth 7–13 times as many scratch matches (LoRA with 10 matches equals

scratch training with about 130), while LoRA with 50 matches matches scratch training with all 245 (fivefold);

LoRA and full fine-tuning reach similar best losses, LoRA being the more robust and cheaper option. (2)

Long-horizon generation of in-play trajectories over a whole half across play boundaries, with multi-level

plausibility validation: 22 players and the ball are generated over the in-play frames of a whole half from a

three-frame prompt, with no further real input, including [EOP] and the restart configurations, and evaluated

by (a) physical plausibility (no severe breakdown), (b) rule consistency (restart-position consistency after

line exits comparable to real data in both domains), and (c) the distributions of goals, play duration, speeds,




                                                       3

and ball-to-nearest-player distance [1, 2], which follow those of real matches in both domains, the remaining

differences (a shift toward lower speeds in J1 and fewer goals) being quantified by match-level t-tests; the

protocol tests whether position-consistent restarts emerge from coordinates without explicit restart-type

labels. (3) Open-data confirmation of the transfer benefit with FootySim [27] and SkillCorner [17].


2 Related work

2.1 Multi-agent trajectory modeling in sports and its evaluation

Multi-agent trajectory modeling grew out of pedestrian trajectory prediction [3, 4]. In sports, baller2vec applied

a multi-entity Transformer to National Basketball Association (NBA) tracking data [5], TranSPORTmer

unified forecasting, imputation, and game-state classification [6], variational recurrent models generated

diverse plays [7], off-screen players were predicted in football [8], and Sports-Traj unified prediction and

imputation [11] (see [1] for a survey). Closer to our setting, JointDiff [9] generates multi-agent trajectories

jointly with discrete possession events by diffusion, supports conditional generation, and argues, as we do,

that individual-level average displacement error (ADE) and final displacement error (FDE) cannot capture

scene-level coherence, replacing them with scene-level metrics; its soccer experiments, however, concern scenes

of 6.4 s and exclude scenes containing out-of-play intervals. GenTac [10] generates long-horizon trajectories

jointly with tactical events, and SportsNGEN [28] generates sustained tennis gameplay with a Transformer

decoder validated against match statistics. Our setting differs in three respects: generation runs across play

boundaries (dead ball and restart) over the in-play frames of a whole half, without explicit restart-type labels;

the scarcity of real tracking data is treated as the central problem and addressed by sim-to-real pretraining;

and validation asks whether the laws of the game (restart positions) and match-level statistics are reproduced,

judged by match-level tests against the between-match variability of real matches. Because likelihood and

sample quality do not coincide, such a distributional comparison is required in addition to cross-entropy; we

repurpose the standard statistics of soccer analytics [1, 2] for it.


2.2 Learning to play football in simulation

RoboCup [12] and Google Research Football [13] are the standard testbeds; most studies control one or a few

players in simplified scenarios [13, 15], and TiKick [14] and TiZero [15] address the full 11-versus-11 game.

We share the premise that a game engine produces unlimited matches cheaply, but use built-in-AI match logs

[20] as a pretraining corpus instead of training agents.


2.3 Trajectory generation as language modeling and sim-to-real transfer

Discretizing positions into tokens and applying an autoregressive language model (here LLaMA [22]) has

been developed in our group for individual daily trajectories [23], in-store customer journeys [24, 25], and


                                                        4

the small-data adaptation of human mobility [26]. The present study differs in the three respects stated in

Section 1 (23 coupled entities, synthetic-to-real transfer, and rule- and statistics-based validation). Sim-to-real

transfer in robotics and RL [19] and training-data generation from game engines [18] share one lesson, that

simulators are cheap and abundant but leave a reality gap; combining this with the pretrain-then-adapt

paradigm [22] and parameter-efficient adaptation [21], we place the object of sim-to-real transfer on the

generative distribution of collective trajectories rather than on a control policy, quantify the gap (zero-shot

versus adapted), and shrink it from a small amount of real data.


3 Datasets

Table 1 summarizes the four datasets: two proprietary ones for the main experiment and two public ones for

the reproducibility experiment (RQ3).

Table 1 Datasets for pretraining, adaptation and evaluation

Dataset                   Source and role                  Matches              Frame rate    Use in the study
                                                        (train / val. / test)      (fps)

eSoccer                   Konami Digital                    5000                  10 → 2      Built-in AI teams play two 15-
(generated with           Entertainment Co., Ltd.       (4250 / 500 / 250)                    min halves. Generation uses
eFootball™ [20])          Pretraining                                                         500 validation first halves.

J1 League                 DataStadium Inc.                   306                25 → 3.125    Adaptation uses 10, 25, 50,
2023 [16]                 Optical tracking for            (245 / 31 / 30)                     100, 200 or 245 matches.
                          adaptation                                                          Generation uses all 306 first
                                                                                              halves.

FootySim [27]             Public simulator                  5000                  10 → 2      Used to replicate the pipeline
                          Pretraining for replication   (4250 / 500 / 250)                    with public resources.

Australian A-League       SkillCorner Open Data             20                   10 → 3.33    The first 10 matches are used
2024/25 [17]              Adaptation for replication      (10 / — / 10)                       for adaptation and the
                                                                                              remaining 10 for evaluation.
All four datasets contain two-dimensional positions for 22 players and the ball. Frame rates are shown before and after
subsampling in frames per second (fps). Val. denotes validation. A dash indicates that no separate validation set was used.




3.1 eSoccer dataset generated with eFootball™ (Konami Digital Entertainment)

The pretraining corpus is an eSoccer dataset generated with the soccer video game eFootball™: 5000 matches

played automatically between its built-in AI-controlled teams, provided by Konami Digital Entertainment

Co., Ltd. [20]; each match lasts 30 minutes (two 15-minute halves). The original logs record the 23 entities

representing the 22 players on the pitch and the ball at 10 frames per second (fps); the preprocessed trajectories

are sampled at 2 fps, and plays are delimited by the in-play status recorded in the game log. The matches are

split into 4250 training, 500 validation, and 250 test matches. In the token representation of Section 4.1, each

30-minute match at 2 fps amounts to about 1.6 × 105 tokens of in-play frames (about 93% of the frames are

in play) and the corpus to roughly 8 × 108 tokens, five times the 1.6 × 108 tokens of the J1 season.


                                                              5

3.2 Professional soccer tracking data from the J1 League

The target domain is real professional soccer: all 306 matches of the 2023 J1 League season, constructed from

the optical tracking data of DataStadium Inc. [16]. The original data are sampled at 25 fps and subsampled

to 3.125 fps (every 8th frame; Section 4.4). Plays are delimited by the official event records; short gaps inside

a play are linearly interpolated, and plays shorter than 40 original frames are discarded (except the first

play of each half). The matches are split into 245 training, 31 validation, and 30 test matches: the validation

matches serve model selection and the frame-rate selection of Section 4.4, the test matches, unseen during

adaptation and selection, serve the reported losses (Section 5.1), and the generation analysis of Sections 5.2

and 5.3 uses all 306 first halves (Section 4.5).


3.3 Simulated matches for replication with FootySim

Because the eFootball™ match logs cannot be redistributed, we replicate the pretraining stage with the

publicly available simulator FootySim [27], which records the positions of the 22 players and the ball, together

with ball possession, every 100 ms (10 fps); we subsample the trajectories to 2 fps, the rate of the eSoccer

data. Its simplified agent-based rules differ from real football in, e.g., assist frequency, passing volume, and

running distance, so it is not a realistic surrogate but an open substitute for the proprietary pretraining

data, used to test the reproducibility of the framework. We generate 5000 FootySim matches, split into 4250

training, 500 validation, and 250 test matches.


3.4 Open SkillCorner tracking data from the Australian A-League

As an open alternative to the J1 data, we use the freely available open tracking data of SkillCorner [17]:

20 matches of the 2024/25 Australian A-League with the trajectories of 22 players and the ball at 10 fps,

subsampled to 3.33 fps (every third frame). The first 10 matches are used for adaptation and the remaining

10 for evaluation; because no separate validation matches are available, the checkpoint with the minimum loss

on the 10 evaluation matches is selected, in the same way for scratch training and LoRA. With 20 matches

against 306 in the main experiment, this dataset tests the reproducibility of the adaptation procedure, not

the full-scale performance.


4 Methods

4.1 Spatial tokenization and sequence construction

We extend the position tokenization of [23–26] to a multi-entity setting. A rectangular region of about

111.6 m × 72.3 m centered at the pitch center (the 105 m × 68 m pitch enlarged by 1/32 on each side so that

positions outside the lines are representable) is divided into 128 × 64 = 8192 grid cells of 0.87 m × 1.13 m,

each represented by a unique position token.


                                                       6

    The ball and the players are identified by 23 entity tokens ([B]; [H01]–[H11] and [A01]–[A11] for the

home and away teams), assigned at kick-off by position as goalkeeper (GK), defender (DF), midfielder (MF)

or forward (FW) and, within a category, from right to left when facing the attacking direction; a substitute

inherits the token of the player he replaces. Two special tokens delimit the sequence: [EOF] marks the end of

a frame, and [EOP] replaces it after the last frame of a play; [EOP] is a separator inside the sequence, not a

terminal symbol.

    The state of all 23 entities at time t is written as the 46-token block


                                       St = [B] pB,t [H01] pH01,t · · · [H11] pH11,t

                                              [A01] pA01,t · · · [A11] pA11,t ,                                                                 (1)


where pi,t is the position token of entity i at time t. The in-play frames of a first half form a single token

sequence obtained by concatenating the frame states in temporal order, each followed by one delimiter, [EOF] if

the next frame continues the same play and [EOP] if the next frame is the first frame of a new play (a restart):


                                   S1 [EOF] S2 [EOF] · · · Sk [EOP] Sk+1 [EOF] · · · ,                                                          (2)


where Sk is the last frame of a play and Sk+1 the restart configuration; one frame occupies 47 tokens. Since

the first half is learned and generated as one sequence by next-token prediction, play endings and restart

configurations are handled by the same model and in the same framework as the position tokens, with no

restart-type label (Fig. 1).


                                              Time (frame by frame)

  frame St−2 (play continues)                 frame St−1 (play ends)                       frame St (restart)
                                                                                                                           Within-frame order




     B    H01 H02 · · · A11 EOF               B    H01 H02 · · · A11 EOP               B    H01 H02 · · · A11         ?




     B    H01 H02 · · · A11 EOF               B    H01 H02 · · · A11 EOP               B   H01 H02 · · · A11          ?




     B    H01 H02 · · · A11 EOF               B    H01 H02 · · · A11 EOP               B    H01 H02 · · · A11         ?


          Known position                 Frame or play end                 Current position               To be generated
Fig. 1 Sequence construction and autoregressive generation. Each frame contains 23 position tokens for the ball and
the 22 players in a fixed order. Entity tokens are omitted for clarity. The delimiter [EOF] marks the end of a frame within a play.
At the end of a play, [EOP] replaces [EOF] and the next frame specifies the restart configuration. The rows show successive steps
in the generation of that frame.




                                                                7

4.2 Model architecture and adaptation strategies

4.2.1 Model architecture

The generator is a LLaMA-style decoder-only autoregressive Transformer [22] with 12 layers, hidden size 768,

12 attention heads, a feed-forward dimension of 3072, and rotary position embedding (RoPE) [29], totaling

125.9 million parameters (Table 2). The training objective is next-token prediction with the cross-entropy
            ∑︁N
L(θ) = − N1 j=1 log pθ (xj | x<j ) averaged over all N tokens of a sequence, including the entity tokens; all

losses reported below are such per-token averages over the 47 tokens of a frame. Because the entity tokens

are deterministic given the format, their loss is near zero for every model compared, so the reported losses

in effect compare the prediction of positions and play boundaries. The model is pretrained on the eSoccer

trajectories with a sequence length of 4089 tokens (87 frames, about 44 s at 2 fps), an effective batch size of

64, and a learning rate of 10−4 for 10 epochs; the final validation loss was 0.519, with no sign of overfitting.

Table 2 Model architecture and hyperparameters for training and adaptation

Group               Item                                         Value
Architecture        Model and positional encoding                LLaMA-style decoder-only Transformer [22] with RoPE [29]
                    Layers / hidden size / attention heads       12 / 768 / 12
                    Feed-forward dimension                       3072
Training            Learning rate                                10−4 for pretraining, scratch training and full fine-tuning,
                                                                 2 × 10−4 for LoRA
                    Effective batch size                         64
                    Training budget                              10 pretraining epochs, 28 170 adaptation steps
                    Checkpoint selection for adaptation          Minimum validation loss
LoRA                Rank r / α / dropout                         64 / 128 / 0.05
                    Target modules                               Query, key, value, output, gate, up and down projections
                    Trainable parameters                         Approximately 13.6 million (10.8%)




4.2.2 Adaptation to professional soccer

We compare three strategies under the same architecture, batch size, optimization-step budget, and checkpoint-

selection protocol, with method-specific learning rates: training from scratch (all parameters, J1 data only,

random initialization), full fine-tuning (all parameters, initialized from the eSoccer-pretrained model), and

LoRA fine-tuning [21], which initializes from the same pretrained model, freezes its weights W , and learns

only a low-rank update W ′ = W + (α/r)BA with B ∈ Rd×r , A ∈ Rr×k , r = 64, α = 128, and dropout 0.05

for each target linear layer (the query, key, value, and output projections of attention and the gate, up, and

down projections of the feed-forward blocks in all 12 layers); the trainable parameters amount to 13.6 million,

or 10.8% of the model. The adaptation protocol is common to the three strategies except for the learning rate,

10−4 for scratch training and full fine-tuning and 2 × 10−4 for LoRA (the defaults of the respective recipes;

no hyperparameter search was performed): effective batch size 64, training subsets of 10, 25, 50, 100, 200, and


                                                             8

245 matches (the full training split), a maximum of 28 170 optimization steps without early stopping, and

model selection by the checkpoint with the minimum loss on the 31 validation matches (one run per setting);

the losses reported in Section 5.1 are those of the selected checkpoints on the 30 test matches (test loss).


4.3 Symmetry-based data augmentation and side-swap correction

A soccer configuration does not depend on which end a team defends or on which team is called “home.” We

therefore augment each training trajectory into eight symmetry-equivalent copies: four geometric transfor-

mations (identity, left–right reflection, front–back reflection, and 180◦ rotation), each with and without the

home and away labels swapped; the copies are used only in training.

    A single-axis reflection, however, reverses left and right relative to the attacking direction and would

violate the right-to-left convention of Section 4.1. We therefore apply a side-swap correction: in the four

single-axis reflections, the entity tokens of laterally paired slots are exchanged by a mirror permutation, so

that a token always denotes the same side relative to the attacking direction. The 180◦ rotation preserves

handedness and requires no correction.


4.4 Temporal alignment between eSoccer and professional soccer

The pretraining data are sampled at 2 fps, whereas the J1 tracking data are recorded at 25 fps, and the frame

interval determines how the pretrained transition statistics transfer. We selected the J1 frame interval by

subsampling the 25-fps trajectories by factors k = 5 to 12 (5 to 2.08 fps), adapting the pretrained model with

LoRA at each rate, and comparing the validation cross-entropy relative to a first-order Markov (bigram)

baseline recomputed at the same rate, which removes the intrinsic decrease of entropy with coarser sampling

(Fig. 2). The minimum is broad (2.78–3.57 fps), and we adopt 3.125 fps (∆t = 0.32 s, k = 8), at which the

per-frame displacement of players (≈0.76 m) is close to that of the 2-fps eSoccer data (≈0.63 m).




Fig. 2 Selection of the J1 League frame interval. The vertical axis shows the validation cross-entropy of the LoRA-adapted
model minus that of a first-order Markov baseline. J1 trajectories recorded at 25 fps were subsampled by factors k = 5, 7, 8, 9, 10, 12.
The minimum spans 2.78–3.57 fps. We selected 3.125 fps (∆t = 0.32 s).




                                                                   9

4.5 Generation procedure

The prompt is the first three frames of a real match (S1 to S3 , each followed by [EOF]; spanning 0.64 s in J1

and 1.0 s in eSoccer), in the coordinate frame and with the entity assignment of that match; no later real

position or play boundary is supplied, so everything after the prompt is generated freely. Entity tokens are

inserted deterministically, and only the 23 position tokens and the trailing delimiter ([EOF] or [EOP]) of each

frame are sampled at temperature T = 1.0 without top-k truncation (grammar-constrained sampling); when

[EOP] is sampled, generation simply continues, so the restart configuration is itself generated. Top-p sampling

with p = 0.95 is applied to the position tokens and not to the delimiter. When the context exceeds 4089

tokens, the oldest frame is dropped (a sliding window). Generation stops at the number of in-play frames of

the source first half, so that each real first half has exactly one generated counterpart of the same length (the

second half is not generated). Position tokens are decoded to the centers of their cells, and the real data are

quantized to the same grid before any comparison. eSoccer is generated with the pretrained model (validation

loss 0.519) and J1 with LoRA-245 (test loss 0.646); one J1 first half takes about 17.5 minutes on one NVIDIA

A100 graphics processing unit (GPU).


4.6 Use of AI tools

The authors used Claude (Anthropic) for English language editing and manuscript formatting, as well as for

refining the illustration in Fig. 1 originally designed by the authors. The research design, model development

and training, data analysis, and preparation of the original manuscript prior to language editing were carried

out by the authors themselves. The authors have reviewed all text and numerical values generated by the AI

tool and take full responsibility for the content of this article.


5 Results

Two experiments with different objects follow. The first (Section 5.1) measures data efficiency by the next-

token cross-entropy of the adapted models on held-out test matches. The second (Sections 5.2 and 5.3) assesses

the validity of free generation: given only the first three frames of a real first half (spanning 0.64 s in J1 and

1.0 s in eSoccer) as the initial condition, the model generates the in-play trajectories of the whole first half

without being fed any subsequent real position or play boundary, and what is evaluated is the agreement

between the distributions of match statistics of these free generations and of the real matches of the same

season, not the prediction of each match’s continuation.


5.1 Data efficiency in professional soccer adaptation

We first address RQ1. Fig. 3 shows the test loss, i.e., the cross-entropy on the 30 held-out J1 test matches at

the checkpoint selected on the validation matches, as a function of the number of J1 training matches for


                                                        10

the three strategies. The pretrained model applied to J1 without any adaptation gives 1.196, whereas after

adaptation the loss falls to 0.646 (LoRA-245): the domain gap between eSoccer and professional soccer is real

and large, and a small amount of real data removes most of it.




Fig. 3 Data efficiency of adaptation to professional soccer. Test cross-entropy on 30 held-out J1 matches is plotted
against the number of training matches on a logarithmic scale. For each method, the selected checkpoint minimizes validation
loss. Without adaptation, the pretrained model has a loss of 1.196. The dotted line at 0.67 marks the level reached by LoRA with
50 matches and by training from scratch with 245 matches. LoRA and full fine-tuning attain similar best losses.



    The decisive comparison is pretrained versus scratch: both pretrained strategies dominate scratch training

at every data size, and the gap widens as the data shrink. With 10 matches, scratch training reaches only

0.883, whereas full fine-tuning and LoRA reach 0.707 and 0.699, values that scratch training attains only

beyond 100 matches (0.711 at 100, 0.678 at 200); interpolating the scratch curve, LoRA-10 is worth about

127 scratch matches, a factor of 12.7 (7.3 at 25 matches, 4.9 at 50). With 50 matches, LoRA (0.6697) equals

scratch training with all 245 matches (0.6695), the dotted line in Fig. 3 and the fivefold data efficiency stated

in the abstract.

    The choice between the two pretrained strategies matters much less. LoRA attains a lower best loss than

full fine-tuning at all six data sizes, but only by 0.006–0.008 (0.646 versus 0.653 at 245 matches), a margin

too small to support a claim of superiority; we therefore regard the two as reaching similar best losses and as

differing mainly in their training dynamics. Beyond the best checkpoint, we also observed the post-optimum

degradation: with 10 training matches, the final-to-best loss ratio was 4.8 for full fine-tuning, 3.6 for scratch

training, and 2.9 for LoRA, and the ratio for LoRA with 245 matches was 1.02. Thus, in the evaluated

settings, LoRA degraded less after the optimum than full fine-tuning did. In both strategies the largest weight

changes were concentrated in layers 3–6 (query/key and feed-forward gate/up projections); in full fine-tuning

the token embeddings and the output layer changed least.




                                                              11

   Open-data reproducibility experiment. To answer RQ3, we repeated the pipeline with public data only:

pretraining on 5000 FootySim matches and adaptation to the 10 SkillCorner A-League matches released

first, evaluating the loss on the 10 matches added later. The FootySim-pretrained model without adaptation

gives 3.138; scratch training on the 10 matches gives 0.773; and LoRA adaptation of the pretrained model

gives 0.650. Both the ordering LoRA < scratch (16% lower loss, versus 21% for J1 with 10 matches) and the

zero-shot gap are thus also reproduced with public data alone. The experiment confirms, with a different

simulator and league, the direction of the main result: synthetic pretraining followed by adaptation beats

training on the real data alone.


5.2 Plausibility of generated soccer trajectories

We now turn to RQ2 and compare real with generated first halves (Section 4.5): eSoccer real (the 500

validation matches) versus eSoccer generated (500 sequences generated by the pretrained model from the same

matches), and J1 real (all 306 matches) versus J1 generated (306 sequences generated by LoRA-245 likewise).

The J1 reference distribution comprises all 306 matches of the 2023 season, including the 245 adaptation

matches. Each generated sequence has the same number of in-play frames as its source; play boundaries are

the [EOP] tokens in generated data and the delimiters of Section 3 in real data. Unless stated otherwise, a

difference in means (generated minus real) is tested with Welch’s t-test on per-match values, each match

contributing one sample (n = 500 and 306), and its size is judged against the between-match SD of the

real per-match values. Two rates in Table 3 are treated differently: restart-position consistency is a pooled

proportion and receives a two-proportion Wald interval, whereas the offside-candidate rate is strongly skewed

across matches, so its CI comes from a paired match-level bootstrap (5000 resamples of the match pairs).


5.2.1 Physical plausibility

The three prompt frames are excluded from these checks. A valid transition connects two adjacent observations

within the same play with finite coordinates for the entity being evaluated. A sequence is counted as a severe

breakdown if (i) some frame St is malformed; (ii) in a sequence observed for at least 10 s, all 22 players remain

simultaneously stationary in at least 95% of valid frame-to-frame transitions or continuously for at least 10 s;

or (iii) speeds exceed 12 m/s in at least 1% of valid player transitions pooled across all 22 players, or 40 m/s

in at least 1% of valid ball transitions. No severe breakdown was found in any of the 500 eSoccer or 306 J1

sequences, real or generated, so the generated coordinates can be analyzed with the same tools as real data.


5.2.2 Rule consistency

Rule consistency asks whether the play boundaries produced by the model connect to restarts as the laws of

the game prescribe, although no restart-type label was ever given (the model sees only [EOP]); we examine

the ball position immediately before and after each boundary. This check is limited to restart positions. The


                                                       12

Table 3 Restart-position consistency and offside candidates in real and generated first halves

Dataset (matches)                       Real                          Generated                    ∆ [95% CI] (percentage points)

Restart-position consistency
eSoccer (500)                   88.0% (1120/1273)                 87.7% (1027/1171)                       −0.3 [−2.9, +2.3]
J1 (306)                        96.8% (6471/6686)                 97.9% (7744/7907)                       +1.2 [+0.6, +1.7]

Offside-candidate rate per [EOP]
eSoccer (500)                          2.18%                            1.65%                            −0.53 [−1.20, +0.11]
J1 (306)                               2.54%                            1.52%                            −0.99 [−1.31, −0.67]
The difference ∆ is generated minus real. Restart-position consistency is the pooled proportion of line-exit candidates followed
by a ball position in the appropriate restart region (throw-in for a touch-line exit, goal kick or corner kick for a goal-line exit).
Its 95% confidence interval (CI) is a two-proportion Wald interval. Offside-candidate rates are pooled over play boundaries
detected as described in Section 5.2.2. For these rates, ∆ is the mean of paired match-level differences, with a paired bootstrap
CI from 5000 resamples. The J1 estimate therefore differs from the difference of the pooled rates (−1.02 percentage points).




restarting team, last-touch team, and required choice between a goal kick and a corner kick are not evaluated.

A play is a line-exit candidate if it ends with the ball near a touch line (|z| ≥ 33 m, |x| ≤ 52 m on a 105

m × 68 m pitch) or near a goal line outside the goal mouth (|x| ≥ 52 m, |z| > 4 m), and the restart is

position-consistent if the first ball position of the next play lies in the throw-in region (|z| ≥ 33 m, |x| ≤ 52

m) after a touch-line exit, or in the goal-kick (|x| ≥ 44.5 m, |z| ≤ 10 m) or corner-kick (|x| ≥ 52 m, |z| ≥ 33

m) region after a goal-line exit, with the same conditions for all groups. In eSoccer, 88.0% (1120/1273) of the

line-exit candidates in real data and 87.7% (1027/1171) in generated data are position-consistent (difference

−0.3 points, 95% CI [−2.9, +2.3]); in J1, the rates are 96.8% (6471/6686) for real and 97.9% (7744/7907)

for generated data (+1.2 points, [+0.6, +1.7]; Table 3). Generated trajectories thus attain restart-position

consistency comparable to that of real data under our coordinate-based criterion, in both domains; Fig. 4

illustrates this on one J1 match, where the frame after a generated [EOP] following a touch-line exit shows a

throw-in configuration. (The lower eSoccer rates stem from the strict corner condition on the grid; relaxing it

by 1 m gives about 99%.) The line-exit candidates themselves are more numerous in generated J1 data (7907

versus 6686, +18%) although the mean play duration differs by only −4% (Section 5.3.2): a larger share of

generated plays meets our line-exit-candidate criterion.

    As an exploratory probe of a more demanding rule, we also detect offside-like sequences from the coordinates

alone: within 5 s before each [EOP] we search for a pass (the ball leaving a player) whose receiver, at the

pass and at the next observation, is in the opponent’s half and more than 1 m beyond both the ball and the

second-last defender. The candidate rate per play boundary is 2.18% in real and 1.65% in generated eSoccer

data (difference −0.53 points, bootstrap 95% CI [−1.20, +0.11]), and 2.54% in real and 1.52% in generated J1

data (−0.99 points as the mean per-match difference, [−1.31, −0.67]): generated J1 data produce offside-like

situations less often than real matches. Since this position-based detector cannot observe the referee’s decision

and captures only a small fraction of the officially recorded J1 offsides, we read it as a lower frequency of a

class of events rather than as an offside rate.




                                                                13

                                                                   last frame of play                    restart frame
     Real (J1 League)         t = 0 s (kick-off, prompt)        (ball crosses touch line)           after [EOP] (throw-in)                 trestart + 10 s




                                                                                                                                                                      home
                                                                                                                                                                      away
                        t = 0.0 s                          t = 212.5 s                       t = 212.8 s                     t = 222.7 s
                                                                                                                                                                      ball, with its
                                                                                                                                                                      trajectory over
                                                                                                                                                                      the preceding 5 s
  (same prompt)
    Generated




                        t = 0.0 s                          t = 882.6 s                       t = 882.9 s                     t = 892.8 s


Fig. 4 A real and a generated throw-in in the J1 League. The real first half (top) and generated first half (bottom)
begin with the same three prompt frames (left). The middle columns show the last frame of a play in which the ball crosses
the touch line and the first frame after [EOP]. The model generates a throw-in configuration without a restart-type label. The
rightmost column shows play 10 s after each restart. The ball trajectory covers the preceding 5 s.


5.3 Statistical properties of soccer dynamics

Finally, we compare standard match statistics between real and generated data in both domains (Table 4;

Figs. 5 and 6). Means and SDs are those of the per-match values across matches, the estimator to which the

t-tests refer, whereas the histograms, percentiles, and distances pool all plays or frames. Distances between

the pooled distributions are the Jensen–Shannon (JS) divergence in bits for goal counts and, for continuous

statistics, the 1-Wasserstein distance (WD) after normalizing each distribution by its mean (dimensionless;

raw values are given in the text).

Table 4 Match-level statistics of real and generated first halves

Statistic                                               Real             Generated                   ∆ [95% CI]                 Rel.         |∆|/SDreal           p          Distance
                                                      Mean / SD          Mean / SD                                              (%)

eSoccer (500 validation matches)
Goals per half           2.10 / 1.30                                      1.76 / 1.33        −0.33 [−0.50, −0.17]             −16                        0.25   <0.001    JS 0.0183
Play duration (s)        113.4 / 41.3                                    120.1 / 40.8         +6.6 [+1.5, +11.7]              +5.9                       0.16   0.011     WD 0.0333
Player speed (m/s)      1.253 / 0.042                                    1.228 / 0.043      −0.025 [−0.030, −0.020]           −2.0                        0.6   <0.001    WD 0.0422
Ball speed (m/s)          3.16 / 0.11                                     3.05 / 0.10        −0.11 [−0.12, −0.10]             −3.5                        1.0   <0.001    WD 0.0354
Nearest distance (m)     2.26 / 0.12                                      2.19 / 0.12       −0.072 [−0.087, −0.057]           −3.2                        0.6   <0.001    WD 0.0386

J1 League (306 matches)
Goals per half         1.14 / 1.11                                        0.90 / 0.99        −0.24 [−0.41, −0.07]             −21                        0.22    0.005    JS 0.0145
Play duration (s)       33.3 / 8.4                                         32.0 / 4.8          −1.3 [−2.4, −0.2]              −3.9                       0.15    0.019    WD 0.0232
Player speed (m/s)    2.376 / 0.112                                      1.978 / 0.056      −0.398 [−0.412, −0.384]          −16.8                        3.6   <0.001    WD 0.0751
Ball speed (m/s)       7.01 / 0.30                                        6.09 / 0.22        −0.92 [−0.96, −0.88]            −13.1                        3.1   <0.001    WD 0.0402
Nearest distance (m)   1.86 / 0.13                                        1.94 / 0.19       +0.083 [+0.057, +0.110]           +4.5                        0.6   <0.001    WD 0.0667

Means and standard deviations (SDs) are calculated across matches, with one observation per match. ∆ is the generated
mean minus the real mean. The 95% confidence intervals and p values are based on Welch’s t-test. Rel. expresses ∆ as a
percentage of the real mean. |∆|/SDreal expresses the absolute difference in units of the between-match SD of the real data.
JS is the Jensen–Shannon divergence in bits. WD is the dimensionless 1-Wasserstein distance between the pooled
distributions after each is normalized by its mean. Goals are counted using the same position-based detector for both domains
(Section 5.3.1). Nearest distance is the distance from the ball to the nearest player.




                                                                                                    14

5.3.1 Goal-count distribution

We count the goals per first half (both teams) with the same position-based detector in all groups: a goal

is a play after the first that starts from a kick-off configuration (ball at the center spot). On J1 real data

the detector gives 1.14 goals per half against 1.15 in the official record. The mean count is 2.10 for real and

1.76 for generated eSoccer halves (difference −0.33, 95% CI [−0.50, −0.17]) and 1.14 for real and 0.90 for

generated J1 halves (−0.24, [−0.41, −0.07], p = 0.005): generated halves contain fewer goals in both domains,

by about a quarter of the between-match SD. A Poisson fit with the sample mean as rate (dashed lines in

Fig. 5(a) and (b)), tested with Pearson’s χ2 statistic and a 5000-replicate parametric bootstrap, is rejected at

the 5% level only for real eSoccer (p = 0.019; variance-to-mean ratio 0.80). The JS divergence between the

real and generated distributions is 0.0183 bits for eSoccer and 0.0145 bits for J1: the shapes are very similar,

shifted toward fewer goals.


5.3.2 Play-duration distribution

Play duration is the interval between consecutive play boundaries ([EOP] in generated data). Averaged per

match and then across matches, it is 113.4 s in real and 120.1 s in generated eSoccer data (difference +6.6 s,

95% CI [+1.5, +11.7], p = 0.011) and 33.3 s in real and 32.0 s in generated J1 data (−1.3 s, [−2.4, −0.2],

p = 0.019); both differences are below 0.2 between-match SDs. Pooling all plays instead gives 103.2 versus

109.9 s and 32.2 versus 31.3 s; the mean-normalized WD is 0.0333 for eSoccer (8.07 s in raw units) and

0.0232 for J1 (0.945 s). The threefold difference in play duration between eSoccer and J1 is one of the largest

domain gaps, and the LoRA-adapted model reproduces the J1 value to within 4% with a distribution of the

same shape (Fig. 5(c) and (d)); in eSoccer the generated plays are 6% longer, that is, the model emits [EOP]

somewhat less often than the engine.


5.3.3 Distribution of the distance from the ball to the nearest player

The per-frame distance from the ball to the nearest of the 22 players, averaged per match, is 2.26 m in real

and 2.19 m in generated eSoccer data (difference −0.072 m, 95% CI [−0.087, −0.057]) and 1.86 m in real

and 1.94 m in generated J1 data (+0.083 m, [+0.057, +0.110]); both differences are significant (p < 0.001)

but amount to 0.6 between-match SDs, and the mean-normalized WD is 0.0386 for eSoccer and 0.0667 for

J1 (0.075 and 0.125 m in raw units). The domain gap is again large (Fig. 5(e) and (f); Section 1), and the

adapted model reproduces the body of the J1 distribution with a heavier tail: the 95th and 99th percentiles

of the pooled distributions are 6.83 and 9.98 m (real) versus 7.13 and 11.83 m (generated) in J1, against 6.28

and 9.09 m versus 6.24 and 9.06 m in eSoccer, that is, the generated ball is occasionally farther from every

player than in real play.




                                                      15

Fig. 5 Goals, play duration and distance from the ball to the nearest player. The left column shows 500 eSoccer
validation matches and the right column shows 306 J1 matches. a, b Goals per first half for both teams combined, counted with
the position-based detector of Section 5.3.1 rather than taken from the official record. Dashed lines show Poisson fits with the
sample mean. The fit is rejected only for real eSoccer at the 5% level (p = 0.019). c, d Play duration between consecutive [EOP]
tokens in 10-s bins for eSoccer and 5-s bins for J1. e, f Distance per frame in 0.5-m bins. The comb-like pattern reflects grid
quantization. Distributions pool observations across matches. Table 4 reports match-level means and 95% CIs.


5.3.4 Player and ball speed distributions

Speeds are computed on the quantized grid from displacements over about 1 s within a play (two frame

intervals, 1.0 s, in eSoccer and three, 0.96 s, in J1), taken without overlap from the start of each play, with the

22 players pooled. Fig. 6 compares the resulting distributions. The two domains differ about twofold in speed

(per-match means of real data: 1.253 m/s in eSoccer versus 2.376 m/s in J1 for players, and 3.16 versus 7.01

m/s for the ball): eSoccer players seldom exceed 3 m/s and the eSoccer ball 8 m/s, speeds that are common in

J1. In each domain the generated distribution follows the real one over the whole range, with peaks at the same




                                                              16

speeds (including the comb-like pattern imposed by the grid) and a tail over the same range of speeds: after

adaptation, the generator produces speeds distributed as in professional matches, not as in the game engine on
                                                                                                 ∑︁
which it was pretrained. The overlap of the generated and real histograms binned as in Fig. 6, b min(pb , qb )

with pb and qb the real and generated probabilities of bin b, is 97.7% (players) and 96.8% (ball) in eSoccer

and 88.7% and 92.6% in J1, and the mean-normalized WD, which compares the shapes of the distributions

after each is scaled by its mean, is 0.0422 and 0.0354 in eSoccer and 0.0751 and 0.0402 in J1 (Table 4).




Fig. 6 Player and ball speed distributions in real and generated first halves. Panels a, b show player speeds in bins of
0.5 m/s and c, d show ball speeds in bins of 1 m/s. The left column shows 500 eSoccer validation matches and the right column
shows 306 J1 matches. Speeds are based on within-play displacements over approximately 1 s, pooling all 22 players for player
speeds (Section 5.3.4). In both domains the generated distribution follows the real one, although the domains differ about twofold
in speed. The comb-like pattern in J1 reflects grid quantization. Distributions pool observations across matches. Table 4 reports
match-level means and 95% CIs.



    The part of the J1 distributions that does not overlap is a displacement of probability from high to low

speeds: the share of player observations below 0.5 m/s, that is, without displacement on the grid over about 1

s, is 10.1% in generated against 7.1% in real data and that above 4 m/s 7.2% against 12.9%; the share of

ball observations below 2 m/s is 18.3% against 12.7% and that above 9 m/s 23.0% against 29.6%, whereas

the intermediate range of the ball distribution (3.5–8 m/s) is reproduced. The mean speed of the player

observations above 4 m/s is almost the same (5.15 versus 5.24 m/s): generated players run about as fast as real

ones, but less often. The per-match mean speeds of generated J1 halves are accordingly lower than those of

real ones: 1.978 versus 2.376 m/s for players (−0.398 m/s, 95% CI [−0.412, −0.384], −16.8%) and 6.09 versus

7.01 m/s for the ball (−0.92 m/s, [−0.96, −0.88], −13.1%), that is, 3.6 and 3.1 between-match SDs; the 95th



                                                               17

percentiles are 4.54 versus 5.11 m/s for players and 14.37 versus 15.83 m/s for the ball. In eSoccer the means

agree to within 4%: 1.228 versus 1.253 m/s for players (−0.025 m/s, [−0.030, −0.020]) and 3.05 versus 3.16

m/s for the ball (−0.11 m/s, [−0.12, −0.10]), significant (p < 0.001, as in J1) but small differences of 0.6 and

1.0 between-match SDs. Reducing the shift toward low speeds in J1 is the concrete target for improvement.


6 Discussion

Sim-to-real pretraining is data-efficient

eSoccer pretraining beat scratch training at every data size, with the gain largest where data are scarcest

(Section 5.1). At the same time, the zero-shot loss of 1.196 versus 0.646 after adaptation shows that eSoccer

alone cannot reproduce the J1 League: the domain gap is quantified in the loss, and correction by real data is

indispensable. eSoccer nevertheless works as a pretraining source because it supplies, at scale, the transferable

structure common to the two domains (the reality-gap situation of sim-to-real transfer [18, 19]).


LoRA versus full fine-tuning in the data-limited regime

The two pretrained strategies reach similar best losses (a difference of 0.006–0.008), so we do not claim that

LoRA is more accurate; what differs is robustness and cost. Biderman et al. [30] found that LoRA learns

less and forgets less than full fine-tuning, its low-rank constraint acting as a regularizer that preserves the

pretrained representation; with at most 245 target matches this shows up not as a lower loss but in the

training dynamics: LoRA showed less post-optimum degradation than full fine-tuning in the evaluated settings,

which makes it the safer choice when checkpoint selection is noisy, at one tenth of the trainable parameters.

Since [30] reports that full fine-tuning prevails with sufficiently large target data, we restrict the claim to

the data-scarce sim-to-real regime. In both strategies the weight changes concentrate in layers 3–6; in full

fine-tuning the embeddings and output layer stay near their pretrained values, which is compatible with a

position vocabulary and output format shared by the two domains, but we state this as a hypothesis drawn

from full fine-tuning alone, since under LoRA these layers are frozen by construction.


Generated halves follow the distributions of real matches

Beyond cross-entropy, we evaluated, in halves generated freely from a three-frame prompt, physical plausibility,

restart-position consistency, and the distributions of goals, play duration, speed, and ball-to-player distance.

The generated sequences showed no severe breakdowns under our predefined criteria, and their restart-position

consistency was comparable to that of real data under our coordinate-based criterion, in both domains and

without explicit restart-type labels. The distributions of play duration, ball-to-nearest-player distance, and

player and ball speeds followed the real ones in both domains (Figs. 5 and 6), although eSoccer and J1 differ

threefold in play duration and about twofold in speed: adaptation to real data moved the generator from the


                                                       18

statistics of the game engine to those of professional matches. The agreement was closest for play duration

and ball-to-nearest-player distance, reproduced to within ±5% in the J1 League; the J1 speed distributions

were shifted toward low speeds (mean player and ball speeds 17% and 13% lower), and goals and offside-like

candidates were somewhat fewer; in eSoccer the four non-goal statistics stayed within −4 to +6%. The lower

mean player speed arises because generated players run less often and stand still more often, not because

they run more slowly, and fast balls are likewise less frequent (Section 5.3.4). The origin of this shift remains

to be identified. The token representation alone does not account for it, since the same model reproduces the

eSoccer speeds to within 4%; the shift has the direction of the source domain, in which players and the ball

move about half as fast, and only 245 real matches were available for adaptation. Fine-scale motion, which

the 0.87 m × 1.13 m grid resolves only as occasional changes of cell, and the model size, which we did not

vary, are further candidates. The basic temporal and rule structure of the game and the form of its kinematic

distributions thus transfer, and the shift toward low speeds and the lower event frequencies in the J1 League

are where improvement should be sought. Moreover, the between-match variability of the generated J1 halves

(SD of the per-match means) is about half that of the real ones (play duration 4.8 versus 8.4 s, player speed

0.056 versus 0.112 m/s): single samples at T = 1.0 are less diverse across matches than reality and tend

toward the average.


Limitations

The main experiment uses professional-soccer data from a single league and season. The J1 generation analysis

uses the full 2023 season, including the adaptation matches, as its reference: with a near-identical kick-off

prompt, a 4089-token window, and T = 1.0, each generated half is a sample from the learned distribution rather

than a recollection of its source, so the evaluation measures within-season distributional fidelity; generalization

to other seasons and leagues is untested. Goals and offsides are inferred from position sequences rather than

from event records, so they are candidates rather than officiated events (the goal detector reproduces the

official J1 count to within 1.15%). The evaluation covers physics, rules, and univariate statistics, not tactical

collective dynamics such as formations, pressing, and team compactness [2]; each real match has a single

generated counterpart, and the within-frame serialization order is fixed. Future work should verify the approach

on multiple leagues, with multiple generated samples per match, tactical indicators, and alternative orderings.


7 Conclusions

We proposed a data-efficient sim-to-real framework for multi-agent trajectory generation in professional soccer,

in which a LLaMA-style autoregressive model is pretrained on large-scale eSoccer trajectories and adapted to

real professional-soccer tracking data using LoRA. Its target is not the short-horizon prediction or imputation

of a local play but the generation of a whole half: starting from three frames and receiving no further real



                                                        19

input, the model generates the in-play trajectories of all 22 players and the ball to the end of the half, and

because play endings and restarts are handled within the same sequence model, generation continues across

play boundaries without explicit restart-type labels. The results show that simulation-based pretraining

substantially reduces the amount of real tracking data required for adaptation: LoRA using approximately 50

J1 League matches achieved a test loss comparable to scratch training using 245 matches, and, at the 10-match

scale of open datasets, the level of about 130 scratch matches; full fine-tuning and LoRA reached similar

best losses. Over this horizon, none of the 500 eSoccer and 306 J1 first halves generated met our predefined

severe-breakdown criteria, restart-position consistency under our coordinate-based criterion was comparable

to real data, and the distributions of play duration, ball-to-nearest-player distance, and speed followed those

of real matches in both domains; in the J1 League the speed distributions were shifted toward lower speeds

(mean player and ball speeds 13–17% lower) and some event frequencies were lower. An open-data experiment

with FootySim and SkillCorner reproduced the transfer benefit (cross-entropy 0.773 to 0.650). These findings

suggest that large-scale simulated soccer trajectories can provide transferable spatiotemporal structure for

generating professional soccer over whole halves, even when real tracking data are scarce.


List of abbreviations

ADE average displacement error, AI artificial intelligence, CI confidence interval, DF defender, EOF end of

frame, EOP end of play, eSoccer soccer video games, FDE final displacement error, fps frames per second,

FW forward, GK goalkeeper, GPU graphics processing unit, J1 J1 League, the first division of Japan’s

professional soccer league, JS Jensen–Shannon, LLaMA Large Language Model Meta AI, LoRA low-rank

adaptation, MF midfielder, NBA National Basketball Association, RL reinforcement learning, RoPE rotary

position embedding, RQ research question, SD standard deviation, WD 1-Wasserstein distance.


Declarations

Ethics approval and consent to participate

Not applicable. The study used existing match data provided by DataStadium Inc. under an academic

agreement with Rissho University and by SkillCorner through its open data program; it involved no experiments

on human participants or animals.


Consent for publication

Not applicable. The results are presented as aggregate statistics and pitch diagrams without player names or

personal identifiers.




                                                      20

Availability of data and materials

Konami Digital Entertainment Co., Ltd. supplied the eFootball™ match logs for this study [20]. The logs

cannot be redistributed. The 2023 J1 League tracking data were obtained under a paid academic agreement

between Rissho University and DataStadium Inc. Enquiries about access should be directed to DataStadium

Inc. [16]. So that the transfer experiment can be reproduced without these data, we replicated it with openly

available data, which are provided by the following sources. The simulator used to generate the 5000 simulated

matches is available from the FootySim repository [27], and the Australian A-League tracking data and match

list are available from the SkillCorner Open Data repository [17].


Competing interests

The authors declare that they have no competing interests.


Funding

This work was supported by the Japan Society for the Promotion of Science (JSPS) Grants-in-Aid for Scientific

Research (KAKENHI), grants JP25K01453, JP25K08191 and JP26K01163, and by the Ministry of Education,

Culture, Sports, Science and Technology (MEXT) program Supporting Pioneering Research through AI for

1,000 Discovery challenges (SPReAD), grant JPMXP1726298309.


Authors’ contributions

TM conceived the study, designed the research plan, developed the structure of the manuscript, wrote the

manuscript and supervised the project. SF developed and trained the model. AI (Atushi Ishikawa) led

the design of the analytical approach. TN conducted the match-level statistical analyses. HI conducted

the statistical analyses of individual player and ball trajectories. All authors read and approved the final

manuscript.


Acknowledgements

The authors gratefully acknowledge Konami Digital Entertainment Co., Ltd. for providing the eFootball™

match logs used as the eSoccer pretraining data in this study free of charge. The authors also thank

DataStadium Inc. for providing the tracking data for the 2023 J1 League season under a paid academic

agreement with Rissho University.


Authors’ information

ORCID identifiers




                                                     21

Takayuki Mizuno 0000-0003-1332-076X

Shouji Fujimoto 0000-0001-7195-634X

Atushi Ishikawa 0000-0003-2148-2910

Takuma Narizuka 0000-0001-6721-4431

Hiroshi Iyetomi 0000-0001-8867-5261


References

 [1] Gudmundsson J, Horton M. Spatio-temporal analysis of team sports. ACM Comput Surv. 2017;50(2):22.

    https://doi.org/10.1145/3054132.

 [2] Narizuka T, Yamazaki Y. Clustering algorithm for formations in football games. Sci Rep. 2019;9:13172.

    https://doi.org/10.1038/s41598-019-48623-1.

 [3] Alahi A, Goel K, Ramanathan V, Robicquet A, Fei-Fei L, Savarese S. Social LSTM: human trajectory

    prediction in crowded spaces. In: Proceedings of the IEEE Conference on Computer Vision and Pattern

    Recognition. 2016. p. 961–71. https://doi.org/10.1109/CVPR.2016.110.

 [4] Gupta A, Johnson J, Fei-Fei L, Savarese S, Alahi A. Social GAN: socially acceptable trajectories with

    generative adversarial networks. In: Proceedings of the IEEE/CVF Conference on Computer Vision and

    Pattern Recognition. 2018. p. 2255–64. https://doi.org/10.1109/CVPR.2018.00240.

 [5] Alcorn MA, Nguyen A. baller2vec: a multi-entity transformer for multi-agent spatiotemporal modeling.

    arXiv:2102.03291. 2021. https://doi.org/10.48550/arXiv.2102.03291.

 [6] Capellera G, Ferraz L, Rubio A, Agudo A, Moreno-Noguer F. TranSPORTmer: a holistic approach to

    trajectory understanding in multi-agent sports. In: Computer Vision – ACCV 2024. Springer; 2024. p.

    333–52. https://doi.org/10.1007/978-981-96-0901-7_20.

 [7] Yeh RA, Schwing AG, Huang J, Murphy K. Diverse generation for multi-agent sports games. In:

    Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition. 2019. p. 4610–9.

    https://doi.org/10.1109/CVPR.2019.00474.

 [8] Omidshafiei S, Hennes D, Garnelo M, Wang Z, Recasens A, Tarassov E, et al. Multiagent off-screen

    behavior prediction in football. Sci Rep. 2022;12:8638. https://doi.org/10.1038/s41598-022-12547-0.

 [9] Capellera G, Ferraz L, Rubio A, Alahi A, Agudo A. JointDiff: bridging continuous and discrete in

    multi-agent trajectory generation. In: International Conference on Learning Representations. 2026.

    arXiv:2509.22522. https://openreview.net/forum?id=6jThckejtL. Accessed 18 Dec 2026.



                                                   22

[10] Rao J, Gui T, Wu H, Wang Y, Xie W. GenTac: generative modeling and forecasting of soccer tactics.

    arXiv:2604.11786. 2026. https://doi.org/10.48550/arXiv.2604.11786.

[11] Xu Y, Fu Y. Sports-Traj: a unified trajectory generation model for multi-agent movement in sports.

    In: International Conference on Learning Representations. 2025. https://openreview.net/forum?id=

    9aTZf71uiD. Accessed 18 Dec 2026.

[12] Kitano H, Asada M, Kuniyoshi Y, Noda I, Osawa E. RoboCup: the robot world cup initiative. In:

    Proceedings of the First International Conference on Autonomous Agents. 1997. p. 340–7. https://doi.

    org/10.1145/267658.267738.

[13] Kurach K, Raichuk A, Stańczyk P, Zając M, Bachem O, Espeholt L, et al. Google Research Football:

    a novel reinforcement learning environment. Proc AAAI Conf Artif Intell. 2020;34(4):4501–10. https:

    //doi.org/10.1609/aaai.v34i04.5878.

[14] Huang S, Chen W, Zhang L, Xu S, Li Z, Zhu F, et al. TiKick: towards playing multi-agent football full

    games from single-agent demonstrations. arXiv:2110.04507. 2021. https://doi.org/10.48550/arXiv.2110.

    04507.

[15] Lin F, Huang S, Pearce T, Chen W, Tu WW. TiZero: mastering multi-agent football with curriculum

    learning and self-play. In: Proceedings of the International Conference on Autonomous Agents and

    Multiagent Systems. 2023. p. 67–76.

[16] DataStadium Inc. J.LEAGUE tracking data, 2023 J1 League season [licensed dataset]. 2023. Data

    provision for research and academic purposes. https://datastadium.co.jp/en/service-detail/yUmZrHJo.

    Accessed 18 Dec 2026.

[17] SkillCorner. SkillCorner Open Data. Australian A-League tracking data, 2024/25 season [dataset]. GitHub.

    https://github.com/SkillCorner/opendata. Accessed 18 Dec 2026.

[18] Richter SR, Vineet V, Roth S, Koltun V. Playing for data: ground truth from computer games. In:

    Computer Vision – ECCV 2016. Springer; 2016. p. 102–18. https://doi.org/10.1007/978-3-319-46475-6_7.

[19] Zhao W, Queralta JP, Westerlund T. Sim-to-real transfer in deep reinforcement learning for robotics: a

    survey. In: IEEE Symposium Series on Computational Intelligence. 2020. p. 737–44. https://doi.org/10.

    1109/SSCI47803.2020.9308468.

[20] Konami Digital Entertainment Co., Ltd. eFootball™. 2021–2026. https://www.konami.com/efootball/.

    Accessed 18 Dec 2026.




                                                     23

[21] Hu EJ, Shen Y, Wallis P, Allen-Zhu Z, Li Y, Wang S, et al. LoRA: low-rank adaptation of large language

    models. In: International Conference on Learning Representations. 2022.

[22] Touvron H, Lavril T, Izacard G, Martinet X, Lachaux MA, Lacroix T, et al. LLaMA: open and efficient

    foundation language models. arXiv:2302.13971. 2023. https://doi.org/10.48550/arXiv.2302.13971.

[23] Mizuno T, Fujimoto S, Ishikawa A. Generation of individual daily trajectories by GPT-2. Front Phys.

    2022;10:1021176. https://doi.org/10.3389/fphy.2022.1021176.

[24] Horikomi T, Mizuno T. Generating in-store customer journeys from scratch with GPT architectures.

    Eur Phys J B. 2024;97:144. https://doi.org/10.1140/epjb/s10051-024-00778-1.

[25] Horikomi T, Mizuno T. Interaction-aware agent-based simulation of customer trajectories in retail stores

    with transformer architectures. Sci Rep. 2025;15:38972. https://doi.org/10.1038/s41598-025-22885-4.

[26] Mizuno T, Horikomi T, Fujimoto S, Ishikawa A. A language modeling framework for generating and

    adapting human mobility trajectories. J Soc Phys. 2026;1(1):2. https://doi.org/10.53941/jsp.2026.100002.

[27] Tobilion. FootySim: spatial agent-based football match engine [software]. GitHub. https://github.com/

    Tobilion/footysim. Accessed 18 Dec 2026.

[28] Thorpe L, Bawden L, Vendal K, Bronskill J, Turner RE. SportsNGEN: sustained generation of real-

    istic multi-player sports gameplay. In: Proceedings of the 12th International Conference on Sport

    Sciences Research and Technology Support. SciTePress; 2024. p. 119–30. https://doi.org/10.5220/

    0012892000003828.

[29] Su J, Ahmed M, Lu Y, Pan S, Bo W, Liu Y. RoFormer: enhanced transformer with rotary position

    embedding. Neurocomputing. 2024;568:127063. https://doi.org/10.1016/j.neucom.2023.127063.

[30] Biderman D, Portes J, Gonzalez Ortiz JJ, Paul M, Greengard P, Jennings C, et al. LoRA learns less and

    forgets less. Trans Mach Learn Res. 2024. https://openreview.net/forum?id=aloEru2qCG. Accessed 18

    Dec 2026.




                                                     24

