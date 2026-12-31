<!-- source: library/preprints/arXiv/2026/2026 - Beyond a Single Crop In-Context Adaptation for Player Re-Identification - Luo et al.pdf -->
<!-- item: https://arxiv.org/abs/2610.13259 -->
<!-- authors: Ge Luo; Changhuo Yang; Weisi Fan; Rui Yang; Shaokai Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Beyond a Single Crop: In-Context Adaptation for Player Re-Identification

                                              Beyond a Single Crop: In-Context Adaptation for Player Re-Identification

                                                                               Ge Luo1 * Changhuo Yang1 * Weisi Fan2
                                                                                     Rui Yang3 Shaokai Wang1†
                                                                                      1
                                                                                        Central South University
                                                                           2
                                                                             Iowa State University 3 Shandong University
                                                                                           skwang@csu.edu.cn
arXiv:2610.13259v2 [cs.CV] 23 Nov 2026




                                                                 Abstract                                         Embedding                Contextualized Embedding


                                         Person re-identification is typically addressed by learning                 Visual                          VLM
                                         identity-discriminative embeddings from individual person                  Encoder
                                         crops. However, player re-identification in broadcast sports                                                        Joint VLM input
                                         videos presents a unique challenge: players from the same
                                         team often share similar appearances. Conventional meth-                                                     ...          +
                                         ods encode each player crop independently, overlooking the                 target crop                                     target crop
                                                                                                                                                  context crops
                                         surrounding players and repeated observations that could
                                                                                                              (a) Conventional ReID            (b) ContextReID
                                         help resolve these ambiguities. Here, we propose Contex-
                                         tReID, a framework for visual in-context adaptation that
                                         represents a player by jointly considering other players in        Figure 1. Visual in-context adaptation for player ReID. Conven-
                                         the same frame and observations from different frames of           tional ReID encodes each player crop independently. Contex-
                                         the broadcast sequence. We implement this framework with           tReID adapts the target embedding to supplied spatial and tem-
                                         a vision-language backbone trained with contrastive ob-            poral player context, without parameter updates or context iden-
                                                                                                            tity labels at inference. The output remains a retrieval vector for
                                         jectives for player retrieval and identity matching across
                                                                                                            similarity-based matching.
                                         the supplied context. Without requiring parameter updates
                                         or context identity labels at inference, the trained model
                                         adapts the target embedding to the supplied visual context.        efficient retrieval and has driven progress in metric learn-
                                         Experiments on SportsMOT, DanceTrack, and SoccerNet-               ing, CNN architectures, and transformer-based representa-
                                         GSR demonstrate superior retrieval performance compared            tions [6, 7, 11]. However, independently encoding each
                                         with single-crop baselines. Cross-sport transfer experi-           crop leaves surrounding visual evidence unused. For player
                                         ments within SportsMOT further show that in-context adap-          re-identification, that evidence can help determine which
                                         tation can improve retrieval on sports excluded from train-        appearance cues distinguish a target from other players in
                                         ing. These results highlight the empirical value of our            the sequence.
                                         method in utilizing spatial and temporal context without re-           Broadcast sports present a particular combination of am-
                                         quiring identity labels or cross-frame identity associations       biguity and context. Teammates often wear nearly identical
                                         at inference.                                                      uniforms, while distinguishing details such as jersey num-
                                                                                                            bers, accessories, and body shape may be small, occluded,
                                                                                                            or blurred. Yet players are rarely observed in isolation:
                                         1. Introduction                                                    other players appear alongside them, and additional frames
                                                                                                            provide observations under different poses and viewpoints.
                                         Person re-identification (ReID) aims to retrieve observa-
                                                                                                            A cue that is weak in isolation may become useful when
                                         tions of the same person across images or cameras [21].
                                                                                                            interpreted relative to these alternatives. This motivates a
                                         Most approaches learn an identity-discriminative embed-
                                                                                                            question: can a trained retrieval model adapt a player’s rep-
                                         ding from each person crop independently and compare the
                                                                                                            resentation to the visual context of a sequence, without pa-
                                         resulting vectors by similarity. This formulation supports
                                                                                                            rameter updates or identity labels for that context?
                                           * Equal contribution.                                                We address this question through visual in-context adap-
                                           † Corresponding author: skwang@csu.edu.cn.                       tation. Inspired by in-context learning [1], we supply con-


                                                                                                        1

textual evidence directly to the model and allow it to in-            single-crop reference baselines. For occluded and am-
fluence the target representation during the forward pass.            biguous detections, BPBReID learns body-part represen-
Here, adaptation refers to a change in the embedding con-             tations [14], and KPR uses keypoint prompts to identify
ditioned on the supplied visual input; the model parameters           the intended person [15]. PRTReID extends sports identity
remain fixed at inference. The context contains unassoci-             learning with team-affiliation and role-classification super-
ated player detections from the target frame and a small set          vision [12]. ContextReID instead adapts a target representa-
of other frames. It requires neither identity labels nor cross-       tion using surrounding players and observations from other
frame associations, and the target identity need not appear           frames, without requiring context identity or attribute labels
in the additional frames. This differs from aggregating ob-           at inference.
servations from a known target tracklet or predicting iden-
tities from ID-labeled historical trajectories, as in MOTIP           2.2. Vision-Language Models for ReID
[5].
                                                                      CLIP-ReID adapts image–text pretraining to person re-
    We propose ContextReID, which implements this for-
                                                                      trieval through learned identity-related prompts [10, 13].
mulation with a vision-language backbone. The model
                                                                      LVLM-ReID converts a large vision-language model into
jointly processes player crops organized by frame and pro-
                                                                      a discriminative person feature extractor by generating and
duces a normalized retrieval embedding for the target crop.
                                                                      refining a semantic token for an individual image [19]. We
Training combines a contextual identity-matching objective
                                                                      similarly use a VLM to produce retrieval vectors, building
with a retrieval objective, encouraging the model to use rela-
                                                                      on Qwen2-VL and Qwen3-VL-Embedding [9, 18]. Our fo-
tionships within the supplied context while producing vec-
                                                                      cus is visual in-context adaptation: the trained backbone
tors suitable for cosine-similarity matching. We instantiate
                                                                      conditions each target embedding on supplied unlabeled
the framework with Qwen2-VL-2B-Instruct and Qwen3-
                                                                      player crops rather than encoding that crop independently.
VL-Embedding-2B [9, 18]. Figure 1 contrasts independent
                                                                      This changes the representation at inference without param-
crop encoding with this context-conditioned representation.
                                                                      eter updates.
    Experiments on SportsMOT, DanceTrack, and
SoccerNet-GSR demonstrate that visual in-context                      2.3. Temporal Evidence and Player Identity
adaptation improves player retrieval across two vision-
language backbones. Cross-sport transfer experiments                  SportsMOT and DanceTrack expose the difficulty of asso-
further show that contextual evidence can improve retrieval           ciating people with similar appearances [4, 17], while Soc-
on sports excluded from task-specific training. Additional            cerNet player retrieval and game-state reconstruction em-
analyses examine when contextual information is useful                phasize identity in structured sports scenes [3, 16]. Group-
and distinguish its contribution from the capabilities of the         aware ReID uses graphs of neighboring group members to
underlying pretrained models.                                         improve individual retrieval [20]. Video ReID typically ag-
    Our contributions are threefold:                                  gregates target tracklets, while sports trackers use appear-
• We introduce ContextReID, a framework that adapts                   ance for association [22]. MOTIP formulates tracking as in-
   player embeddings to unlabeled spatial and temporal crop           context ID prediction, decoding current detection IDs from
   context at inference, without parameter updates, context           historical trajectories carrying ID information [5]. Contex-
   identity labels, or cross-frame identity associations.             tReID requires no target tracklet or cross-frame association:
• We train two vision-language backbones with contex-                 its context comprises unassociated detections, and the target
   tual identity-matching and retrieval objectives to produce         identity need not occur in the shared context. It retains crop-
   context-adapted player embeddings.                                 level retrieval while using spatial and temporal evidence to
• We demonstrate retrieval improvements on three bench-               adapt the embedding.
   marks and under cross-sport transfer, with controlled
   analyses supporting the role of contextual evidence.               3. Method

2. Related Work                                                       3.1. Overall Design
                                                                      ContextReID learns a retrieval representation that adapts to
2.1. Person Re-Identification
                                                                      the visual evidence supplied at inference. Given a target
Conventional person ReID learns identity-discriminative               player crop, detections of other players in its frame, and
crop embeddings through metric learning and strong train-             a small set of context frames, the model produces a nor-
ing recipes [7, 11]. TransReID models long-range spatial              malized embedding conditioned on these observations. We
interactions with a transformer [6], while SOLIDER learns             refer to this process as visual in-context adaptation: the sup-
general human-centric representations through semantic-               plied context changes the target representation through at-
controllable pretraining [2]. These methods provide our               tention, while the trained model parameters remain fixed.


                                                                  2

             common context

    context C1            context C2                 anchor frame                                       candidate embeddings
                                          ... +                                       VLM                                              Lctx
                                                                                                                   ...


      {x1,n }                {x2,n }                                                                              hA
                                                          A : {xA
                                                                n}
                                                                                                                   n
                                                                                         shared                             Lret
          same common context

    context C1            context C2                  query frame                                         query embeddings
                                          ... +                                       VLM                          ...


      {x1,n }                {x2,n }                                                                               Q
                                                                Q                                                hn
                                                          Q : {xn }


Figure 2. Detailed method. The anchor and query passes append different target frames to the same identity-free context prefix. The shared
backbone produces contextual candidate and query embeddings, optimized jointly by correspondence and retrieval losses. Dotted boxes
denote the common context; highlighted players are illustrative only and no identity or tracking information enters the model.


Context crops carry no identity labels and require no cross-                    The model infers relationships among these observations
frame association.                                                              from their visual content. Only a few frames are required;
   The design draws inspiration from in-context learning,                       the full video is not supplied.
where input examples condition a model’s behavior with-                            For each crop xt,n , we extract the hidden state hend
                                                                                                                                     t,n at its
out parameter updates [1]. Here, unlabeled player observa-                      final visual token and normalize it:
tions provide visual evidence for distinguishing the target
                                                                                                                hend
                                                                                                                  t,n
from surrounding alternatives. The model is trained to use                                            zt,n =            .                  (2)
this evidence through two complementary objectives: con-                                                       ∥hend
                                                                                                                 t,n ∥2
textual identity matching encourages relationships among                        This produces a crop-specific retrieval vector conditioned
jointly encoded observations, while retrieval learning makes                    on the observations preceding it. Because the backbone
embeddings from separate forward passes comparable by                           uses causal attention, we append the anchor or query frame
cosine similarity. Identity annotations define supervision                      after the shared context prefix.
during training but are never supplied as model inputs.                             During training, a P –K sampler selects up to P play-
   Let Ft = {xt,1 , . . . , xt,Nt } contain the detected player                 ers from a query frame, an anchor frame, and up to K − 2
crops at time t, where xt,n is the n-th crop. During training,                  context frames from the same sequence. Identity annota-
a shared context C is followed by either an anchor frame A                      tions guide this sampling but are not included in the model
or a query frame Q. The same backbone processes [C, A]                          input. During training, we shuffle the player-crop order
and [C, Q] in separate passes, producing contextual candi-                      within each frame so that fixed crop positions do not re-
date embeddings and query embeddings, respectively. Fig-                        veal cross-frame identity correspondences. When a selected
ure 2 summarizes this construction and the associated train-                    identity is absent from another frame, its position is filled
ing objectives.                                                                 with another player from that frame, preventing fixed po-
                                                                                sitions from specifying correspondence. Whenever possi-
3.2. Frame-Wise Contextual Input
                                                                                ble, we also remove one query–anchor shared identity from
We represent a small set of selected frames as a multi-                         the context, providing training examples in which the target
turn vision-language conversation. Each frame forms one                         must be matched without another observation of that iden-
user turn containing the fixed prompt frame: followed by                        tity in the context.
its player crops. Frame boundaries preserve the grouping
of observations, while the input contains no player names,                      3.3. Contextual and Retrieval Objectives
identity labels, team attributes, or cross-frame associations.                  We train the model with two complementary objectives.
For M selected frames, the input takes the form                                 Contextual correspondence learning encourages the model
                                                                                to extract identity-discriminative evidence from the sup-
                [frame: x1,1 , . . . , x1,N1 ], . . . ,                         plied observations, while retrieval learning makes embed-
                                                                      (1)
                [frame: xM,1 , . . . , xM,NM ].                                 dings produced in separate forward passes comparable for


                                                                            3

player matching. Training uses identity annotations only               overall objective averages the two groups independently be-
to form positive and negative sets outside the model. Let              fore combining them,
s(zi , zj ) = τ zi⊤ zj denote scaled cosine similarity with tem-
                                                                                             L = Lret + Lctx ,                    (6)
perature scale τ . For an embedding zi , a designated positive
zp(i) , and negative index set Ni , we use the contrastive clas-       giving the two independently averaged losses equal weight
sification loss                                                        regardless of the number of valid rows contributed by each.

                            exp(s(zi , zp(i) ))                        3.4. Inference-Time Adaptation
  ℓi = − log                        P                      .
               exp(s(zi , zp(i) )) + j∈Ni exp(s(zi , zj ))             At inference, ContextReID adapts a target embedding us-
                                                           (3)         ing unlabeled player detections from its own frame and a
If an identity has multiple positive occurrences, we desig-            few available frames from the sequence. Context players
nate its last matching occurrence as the positive and exclude          are neither aligned nor associated across frames, and the
the remaining true matches from the negative set. Rows                 target identity need not appear in the context. Constructing
without a valid positive are excluded from the correspond-             the input requires only detections and frame membership;
ing loss.                                                              identity annotations are used exclusively for training super-
                                                                       vision and evaluation.
                                                                          For last-position targets, we reorder the target frame sep-
Contextual correspondence loss. This objective encour-
                                                                       arately for each crop, placing that crop after its same-frame
ages the model to extract identity-discriminative evidence
                                                                       companions. Under causal attention, its embedding can
from the supplied observations. The contextual pass jointly
                                                                       then incorporate both the preceding context frames and the
encodes the context frames followed by the anchor frame.
                                                                       other players in its own frame. The resulting representation
For every crop whose identity occurs in another frame of
                                                                       adapts to this visual evidence without parameter updates.
this pool, we retrieve the designated matching crop against
                                                                       Placing the target first instead removes access to its same-
all other identities in the same example. This yields
                                                                       frame companions.
                              1        X                                  A fixed context prefix can be reused across targets within
                   Lctx =                      ℓi ,         (4)        a sequence. Its key–value states can be computed once and
                            |Vctx |
                                      i∈Vctx                           reused during per-target encoding, amortizing part of the
                                                                       extraction cost. With the prefix fixed, gallery embeddings
where Vctx is the set of crops with at least one cross-frame
                                                                       can also be stored for subsequent retrieval. Changing the
match. Players within a frame are guaranteed to be distinct
                                                                       shared context generally requires re-encoding gallery crops
and therefore provide natural hard negatives, while repeated
                                                                       to obtain embeddings conditioned on the new context. We
identities across frames provide positives. Since the anchor
                                                                       specify the experimental frame-selection policy and exam-
is last, the designated last match corresponds to its anchor
                                                                       ine alternative selections in Section 4.
occurrence whenever that identity is present there.
                                                                       4. Experiments
Retrieval loss. This objective makes embeddings pro-
duced in separate forward passes comparable for player
                                                                       4.1. Datasets
matching. The retrieval pass separately encodes the same               We evaluate on three identity-annotated multi-object track-
context followed by the query frame. Only embeddings                   ing datasets. SportsMOT contains broadcast clips from
from the final query frame are supervised. Each query em-              basketball, football, and volleyball and emphasizes rapid
bedding is matched against the contextual candidate pool               motion, moving cameras, and visually similar teammates
produced by the context-plus-anchor pass. The anchor oc-               [4]. DanceTrack contains group-dance videos in which peo-
currence of the same identity is the positive, other occur-            ple have highly uniform appearance but diverse and non-
rences of that identity are ignored, and all different identi-         linear motion [17]. SN-GSR-2025 is the 2025 release of
ties are negatives:                                                    the SoccerNet Game State Reconstruction benchmark; its
                                                                       30-second soccer clips annotate players, goalkeepers, and
                              1     X
                                                                       referees together with persistent within-clip track identities
                   Lret =             ℓi .                  (5)
                            |Vret |                                    [16]. We convert every annotated person box into a player
                                      i∈Vret
                                                                       crop. For SN-GSR, we retain the player, goalkeeper, and
Here, Vret denotes the set of crops in the final query frame           referee categories.
whose identities have a valid positive in the contextual can-             Table 1 summarizes the frozen training, development,
didate pool. This branch preserves the retrieval interface:            and test splits. SportsMOT’s labeled validation split is parti-
query and candidate vectors are produced in separate for-              tioned into 15 development and 30 test sequences, preserv-
ward passes and compared only by their dot product. The                ing source-video groups. DanceTrack’s validation split is


                                                                   4

       Dataset         Set     Seq. Frames   IDs    Crops                4.3. Baselines and Implementation
       SportsMOT       Train    45 28,574    639 312,579                 We retrain three single-crop baselines on the combined
                       Dev      15    377    215 4,175                   training splits: SOLIDER (Swin-Base) [2], TransReID
                       Test     30    719    426 7,814                   (ViT-B/16) [6], and R50-IBN-a [11]. All use 128 × 256
       DanceTrack      Train    40 41,796    419 348,930                 crops, sequence-local identity supervision, and a triplet ob-
                       Dev       8    393     97 3,378                   jective. Unless otherwise stated, training uses P = 20,
                       Test     17    903    176 8,071                   K = 5 crop sampling and 25,560 optimizer updates with
       SN-GSR-2025 Train        57 42,750 1,349 690,624                  SGD and cosine learning-rate decay; checkpoints maximize
                   Dev          19    570 436 9,231                      mean development mAP. We additionally evaluate the re-
                   Test         49 1,470 1,139 21,216                    leased PRTReID (HRNet-W32) checkpoint on SN-GSR-
                                                                         2025 [12].
Table 1. Dataset statistics after selecting annotated person cate-           ContextReID uses Qwen2-VL-2B-Instruct [18] or
gories. Dev and Test report retrieval inputs after approximately         Qwen3-VL-Embedding-2B [9], with 128×256 source crops
1-FPS sampling; Train uses all annotated frames. IDs count               and crop-specific <|vision end|> pooling. We fine-
sequence-local tracks present in the reported frames.                    tune with LoRA [8] for approximately 14,100 optimizer up-
                                                                         dates, using a learning rate of 10−4 and P = 20, K = 5
                                                                         frame sampling. Checkpoints minimize development query
partitioned into 8 development and 17 test sequences. For                contrastive loss. We report update counts because the base-
SoccerNet-GSR, we use 19 official validation sequences for               line and ContextReID samplers define epochs differently.
development and all 49 labeled official test sequences for                   Results are averaged over three training seeds, except
testing; the remaining validation sequences are unused. De-              where noted. Additional implementation details and ex-
velopment data are used for checkpoint selection, separately             tended experimental results are provided in the supplemen-
from final testing. An identity is a distinct track within one           tary material.
sequence, and counts are summed over sequences rather                    4.4. Main Results
than globally deduplicated.
                                                                         Table 2 compares ContextReID with conventional single-
                                                                         crop ReID models and summarizes the context-count vari-
4.2. Evaluation Protocol                                                 ants used in our ablation study. CF denotes the number of
                                                                         inference-time context frames and TP denotes the target-
We construct a fixed retrieval benchmark from the held-out               crop position, with F and L indicating first and last, respec-
test sequences in Table 1. SportsMOT and DanceTrack use                  tively. Because the VLM uses causal attention, TP controls
held-out portions of their labeled validation splits because             whether the target embedding can incorporate other players
their public test annotations do not contain ground-truth                from its own frame. With TP=F, the target crop precedes
identities, whereas SN-GSR-2025 uses its labeled official                its same-frame teammates and therefore cannot attend to
test split. We sample annotated frames at approximately                  them; with TP=L, it follows the other crops and can use
one frame per second using the native frame rate of each                 their appearance as same-frame context. For the main re-
dataset. With a fixed random seed, one sampled frame from                sults, we fix the context pool to the first three sampled non-
every sequence is selected as the query frame; every per-                query frames of each sequence. CF=1, 2, and 3 use the first
son crop in that frame forms a separate query. The query                 one, two, and three frames of this pool, respectively; CF=0
frame is excluded from the shared cross-frame context pool.              uses no cross-frame context. All crops from the three-frame
Context frames are excluded from gallery ranking, leaving                pool are excluded from gallery ranking for every method
the remaining sampled non-query frames as retrieval candi-               and configuration, including the single-crop baselines. This
dates.                                                                   shared protocol prevents context crops from also serving as
   Ranking is performed independently within each se-                    retrieval candidates and keeps every method on the same
quence. A gallery crop is relevant exactly when it shares                query–gallery split.
the query sequence and track identifier. We avoid pooling                    The released zero-shot checkpoints provide a reference
galleries across sequences because the datasets provide no               for the effect of task-specific training. Both Qwen2-VL-
global person identity, and distinct clips can come from the             2B-Instruct and Qwen3-VL-Embedding-2B are substan-
same game; treating an unannotated recurrence as a nega-                 tially below their fine-tuned ContextReID counterparts un-
tive would therefore introduce label noise. Queries whose                der isolated-crop inference indicating the importance of
identity does not recur in the gallery are excluded. We                  adapting the pretrained representations to player retrieval.
rank normalized embeddings by cosine similarity and report                   The conventional baselines serve as reference points for
mean average precision (mAP) and CMC Rank-1 accuracy.                    single-crop retrieval rather than parameter-matched com-


                                                                     5

                         SportsMOT DanceTrack SN-GSR                     Rank-1 gains are less uniform. The results support the value
                                                                         of in-context adaptation across both backbones.
  Method        CF TP mAP        R-1 mAP      R-1 mAP      R-1
  PRTReID        –    –     –     –     –     – 69.96 85.91              4.5. Cross-Sport Transfer
  R50-IBN-a      –    – 68.35 88.52 25.56 59.14 76.64 89.87
  TransReID      –    – 70.07 88.52 23.91 49.03 79.26 91.34              We evaluate cross-sport transfer with a leave-one-sport-out
  SOLIDER†       –    – 81.79 94.76 26.84 56.13 82.41 92.75              protocol on SportsMOT. For each target sport, we train the
                                                                         Qwen-3 variant and SOLIDER, the strongest baseline, on
                      Qwen2-VL-2B-Instruct
                                                                         the other two sports and select checkpoints using develop-
  Zero-shot   –       – 23.66 43.11 16.83 34.19 24.24 45.30              ment data from the source sports only. The target sport is
              0       F 79.59 92.02 33.15 57.63 78.14 89.00              excluded from task-specific training and checkpoint selec-
              0       L 84.55 94.01 37.27 59.78 81.47 91.16              tion. At inference, the model receives unlabeled visual con-
  ContextReID 1       L 86.51 95.11 39.02 60.86 83.40 91.57              text from the target sequence without parameter updates.
              2       L 87.19 95.11 39.29 60.43 83.70 91.25              Table 3 reports means over three training seeds; full mean
              3       L 87.32 94.81 39.05 58.49 83.47 90.42
                                                                         ± standard deviation results and transfer-specific training
                     Qwen3-VL-Embedding-2B                               settings are provided in the supplementary material.
  Zero-shot   –       – 39.85 60.48 23.79 43.23 39.97 65.06                  Even without in-context adaptation (CF=0, TP=F),
              0       F 82.56 93.51 36.52 63.23 80.04 90.93              Qwen-3 shows a transfer advantage over the Swin base-
              0       L 86.10 94.41 40.99 64.30 83.16 92.40              line when soccer or basketball is held out. On soccer, it
  ContextReID 1       L 89.03 96.01 43.39 62.80 85.93 93.37              achieves 60.30% mAP and 80.99% Rank-1, compared with
              2       L 89.92 96.41 44.04 60.86 86.60 93.00              55.00% and 77.96% for Swin; on basketball, it achieves
              3       L 90.67 96.21 43.57 58.49 86.64 93.37              76.38% mAP and 92.86% Rank-1, compared with 63.06%
                                                                         and 90.82%. On held-out volleyball, isolated-crop mAP
Table 2. Player retrieval results (%). R-1 denotes CMC Rank-1.           is similar (76.35% versus 76.38%), while Rank-1 is lower.
Models report means over three training seeds, except SOLIDER† ,         These results indicate that the backbone already provides
which averages two seeds; one seed was excluded due to NaN loss.
                                                                         useful transfer capabilities before contextual adaptation.
Full mean ± standard deviation results are provided in the supple-
mentary material. Best values are bold and second-best values are
                                                                             In-context adaptation further improves retrieval, increas-
underlined.                                                              ing mAP on all three held-out sports. With CF=1, TP=L,
                                                                         the gains over isolated-crop inference are 2.94 points on
                                                                         soccer, 3.45 on volleyball, and 7.09 on basketball. With
parisons: their architectures, parameter counts, and pre-                three context frames, these gains reach 4.09, 7.04, and 9.22
training differ from those of ContextReID. Without in-                   points, respectively. Rank-1 gains vary across context set-
context adaptation (CF=0, TP=F), each target is represented              tings, although each held-out sport benefits from at least one
as an isolated crop. Both ContextReID variants achieve                   contextual configuration. These within-checkpoint compar-
broadly comparable retrieval performance to SOLIDER, al-                 isons show that unlabeled visual context can improve re-
though differences vary across datasets and metrics. For ex-             trieval beyond the backbone’s existing transfer capability,
ample, SportsMOT mAP is 79.59% for Qwen-2 and 82.56%                     without additional parameter updates.
for Qwen-3, compared with 81.79% for SOLIDER. On
DanceTrack, both variants already achieve higher mAP in
                                                                         4.6. Ablation Studies
this isolated-crop setting. Thus, the larger backbones do                We use the ContextReID variants in Table 2 to study
not uniformly yield large gains under isolated-crop infer-               the effects of same-frame and cross-frame context. The
ence. More directly, comparing each ContextReID check-                   CF=0, TP=F configuration represents the performance of
point with and without context holds its parameters and                  the Qwen-based model under a conventional ReID set-
training fixed, allowing us to assess the additional benefit             ting, where each target is embedded without cross-frame
of in-context adaptation independently of model size.                    or same-frame player context. Moving the target to the last
    Both Qwen-2 and Qwen-3 benefit from in-context adap-                 position at CF=0 supplies same-frame context and improves
tation. With the fixed CF=1, TP=L setting, mAP im-                       both metrics on all three datasets for both backbones.
proves over their respective isolated-crop results on all three             For Qwen-3, mAP peaks at three context frames on
datasets: by 6.92, 5.87, and 5.26 percentage points for                  SportsMOT and SN-GSR-2025 and at two on DanceTrack.
Qwen-2, and by 6.47, 6.87, and 5.89 points for Qwen-                     Rank-1 peaks at two on SportsMOT, at zero with the target
3 on SportsMOT, DanceTrack, and SN-GSR, respectively.                    last on DanceTrack, and ties at one and three on SN-GSR-
These gains arise without parameter updates or identity la-              2025. These comparisons measure the effect of inference-
bels for the supplied context at inference. Additional con-              time context, which support that both same-frame player
text frames further improve mAP in several settings, while               context and observations from additional frames contribute


                                                                     6

                 Source / Target              B+V                  S              B+S                   V              S+V            B
        Method                 CF TP mAP            R-1 mAP             R-1    mAP      R-1 mAP              R-1     mAP    R-1 mAP          R-1
        SOLIDER (Swin-B)           –   –   82.82 94.05 55.00 77.96             75.02 92.69 76.38 90.72               78.38 91.38 63.06 90.82
                                   0   F   84.01   93.11   60.30       80.99   77.81   90.41    76.35       88.70 76.09 89.12 76.38       92.86
         ContextReID               0   L   86.36   94.84   61.14       78.51   79.96   91.02    78.47       91.88 78.44 91.38 79.14       95.24
             w/                    1   L   89.32   95.93   63.24       78.79   82.54   91.17    79.80       91.59 80.32 89.97 83.47       95.24
        Qwen3-VL-2B                2   L   90.39   96.09   64.29       83.75   83.77   91.93    81.21       91.01 81.40 91.53 84.75       93.88
                                   3   L   91.50   96.24   64.39       84.30   84.07   91.78    83.39       90.43 82.59 91.24 85.60       93.88

Table 3. Cross-sport transfer on SportsMOT (%), averaged over three training seeds. B, V, and S denote basketball, volleyball, and soccer
(the dataset’s football category), respectively. Each model is trained on the two source sports and evaluated on both the held-out target sport
and independent test sequences from the source sports. Best and second-best values within each metric column are bold and underlined,
respectively; ties receive the same emphasis.


      Context    SportsMOT         DanceTrack      SN-GSR                                                          mAP / ∆mAP
      First  88.93 ± 0.11 43.27 ± 0.19 86.03 ± 0.38                                            CF SportsMOT DanceTrack SN-GSR
      Middle 90.79 ± 0.09 43.68 ± 0.04 85.26 ± 0.31
                                                                                               0             82.56         36.52     80.04
      Last   90.26 ± 0.24 43.39 ± 0.22 85.46 ± 0.05
                                                                                               1             -0.17         -0.04     +0.52
      Overall 89.99 ± 0.13 43.45 ± 0.14 85.58 ± 0.24
                                                                                               2             -0.34         -0.15     +0.42
                                                                                               3             -0.65         -0.41     +0.01
Table 4. Context-frame selection with Qwen-3 (CF=1, TP=L):
mean ± sample standard deviation of mAP (%) over three seeds.
                                                                                Table 5. Qwen-3 context-content control with TP=F, averaged
Overall mean averages the three selection policies.
                                                                                over three seeds. The first row reports absolute CF=0, TP=F mAP
                                                                                (%) from Table 2; subsequent rows report signed mAP percentage-
                                                                                point changes relative to this reference. Unrelated context com-
to the learned representation, although the optimal number                      prises seeded random frames drawn from a different dataset.
of context frames varies by metric and dataset.
                                                                                                                     mAP / ∆mAP
Context-frame selection. We examine sensitivity to the                                   CF TP SportsMOT DanceTrack SN-GSR
supplied context using the Qwen-3 variant with CF=1,
TP=L. We select the first, middle, or last sampled non-query                              0        F           89.21         43.94     83.83
frame, retaining the same query set and a common gallery                                  0        L           +1.89         +3.77     +3.23
that excludes all three candidate context frames. Table 4 re-                             1        L           +2.37         +4.71     +3.02
ports three-seed mean mAP and sample standard deviation.                                  2        L           +3.00         +3.26     +2.14
The preferred selection varies across datasets: the middle                                3        L           +1.26         +2.72     +1.40
frame yields the highest mAP on SportsMOT and Dance-
Track, while the first frame performs best on SN-GSR. Nev-                      Table 6. Qwen-3 target-absence control on a fixed one-identity-
                                                                                per-sequence query subset, averaged over three seeds. The first
ertheless, the spread across selection means is limited to
                                                                                row reports absolute single-crop mAP (%); subsequent rows report
1.86, 0.41, and 0.77 points, respectively, indicating stable
                                                                                signed mAP percentage-point changes relative to it. The desig-
retrieval performance across the tested choices. Together                       nated query identity is removed from shared cross-frame context.
with the contextual gains in the main results, this suggests
that useful adaptation is not restricted to the first-frame pol-
icy.                                                                            erence from Table 2. Unrelated context decreases mAP on
                                                                                SportsMOT and DanceTrack; on SN-GSR, the largest gain
Context-content control. We test whether gains arise                            is 0.52 points. These changes are small relative to the gains
merely from additional visual input by replacing the shared                     from sequence context in the main results, suggesting that
context with seeded random frames from an unrelated                             additional visual input alone is insufficient to explain those
dataset. SportsMOT and SN-GSR-2025 use DanceTrack                               gains.
donors, while DanceTrack uses SN-GSR-2025 donors. All
settings use the Qwen-3 variant with TP=F. Table 5 com-                         Target-absence control. We test whether contextual
pares three-seed mean mAP against the CF=0, TP=F ref-                           gains require the query identity to appear in the shared


                                                                           7

          (a) CF=0, TP=First            (b) CF=3, TP=Last                                                                                5.3
                                                                                               12       Full
                                                                                                        Cached, TP=L                     5.2




                                                                                                                                           Peak process VRAM (GiB)
   20
                                                                                               10       Cached, TP=F




                                                                           TFLOPs per target
                                                                                                        VRAM (full)                      5.1
   10
                                                                                                8                                        5.0
    0                                                                                           6                                        4.9
                                                       Track ID
                                                         0
                                                         1
                                                                  4
                                                                  5
                                                                                                4                                        4.8
 −10
                                                         10       6
                                                         11       7                             2                                        4.7
                                                         2        8
 −20                                                     3        9
                                                                                                0                                        4.6
         −20        0         20       −20         0        20                                      1      15          30    45     60
                                                                                                            Number of input crops
Figure 3. Joint t-SNE visualization for the same player crops from
one SportsMOT sequence. Both configurations are projected to-              Figure 4. Qwen-3 computational footprint. Left axis: full versus
gether using cosine distance; colors and numeric labels denote             cached computation per target, excluding one-time prefix construc-
ground-truth track identities. Compared with isolated-crop embed-          tion for cached curves. Right axis: full-forward BF16/SDPA peak
dings (left), contextualized embeddings using three context frames         process VRAM. Full and cached memory peaks are similar, so only
and a last-position target (right) form more compact within-identity       full-forward results are shown.
groups.


cross-frame context. We retain one query identity per se-                  the total number of player crops. FLOPs are counted with
quence (30 SportsMOT, 17 DanceTrack, and 49 SN-GSR-                        eager attention, treating a multiply–add as two operations;
2025 queries) and remove it from the shared context for                    runtime peak process VRAM is measured separately with
both query and gallery encoding. Own-frame context and                     SDPA and NVML. Each input uses 32 visual tokens per
gallery membership remain unchanged. Table 6 reports                       crop.
three-seed Qwen-3 means. Every contextual setting im-                          Figure 4 compares full recomputation with prefix-cache
proves mAP over isolated crops. Relative to same-frame                     reuse on fixed examples containing 15 crops per frame.
context alone (CF=0, TP=L), the best additional gain is                    With one, two, and three context frames and TP=L, full for-
1.11 points on SportsMOT (CF=2) and 0.94 on DanceTrack                     wards require 5.78, 8.84, and 12.02 TFLOPs, whereas en-
(CF=1). On SN-GSR-2025, same-frame context alone gives                     coding a target with an existing prefix cache requires 2.88,
the highest mAP. These results support adaptation from sur-                2.94, and 3.00 TFLOPs. These cached costs exclude the
rounding players.                                                          one-time prefix construction. TP=F further reduces com-
                                                                           putation because only the target crop is processed after the
4.7. Embedding Case Study                                                  prefix. The right axis shows full-forward process-memory
Figure 3 qualitatively compares the isolated-crop and con-                 peaks, increasing from 4.68 GiB for one crop to 5.19 GiB
textualized embedding spaces for one SportsMOT se-                         for 60 crops. Matched full and cached probing gives sim-
quence. We jointly fit a single t-SNE projection to the                    ilar process-memory peaks across the tested settings, with
embeddings from both configurations, using the same set                    absolute differences below 0.05 GiB; we therefore display
of crops in each, and color points by ground-truth track                   only the full-forward measurements. Cache reuse primar-
identity. Under CF=0, TP=F, several identities exhibit vis-                ily reduces repeated computation rather than peak process
ibly dispersed embeddings across their observations. With                  VRAM in these measurements.
CF=3, TP=L, observations of the same identity form more
compact groups while remaining separated from other iden-                  5. Conclusion
tities. Although t-SNE is only a qualitative visualization,                We presented ContextReID, a framework for visual in-
this example illustrates how contextualization can reduce                  context adaptation in player re-identification. By condition-
variation across repeated observations and produce more                    ing a target embedding on co-occurring players and obser-
coherent identity structure.                                               vations from a few additional frames, the trained model uses
                                                                           spatial and temporal evidence without parameter updates,
4.8. Computational Analysis
                                                                           context identity labels, or cross-frame identity associations
We profile the Qwen3-VL-Embedding-2B variant in BF16                       at inference. Experiments across two vision-language back-
using SportsMOT inputs, grouping complete forwards by                      bones and three benchmarks demonstrate retrieval improve-


                                                                       8

ments beyond the same models’ isolated-crop representa-                    [7] Alexander Hermans, Lucas Beyer, and Bastian Leibe. In de-
tions. Cross-sport experiments further show that contextual                    fense of the triplet loss for person re-identification. arXiv
adaptation improves mAP on sports excluded from task-                          preprint arXiv:1703.07737, 2017. 1, 2
specific training. Controlled analyses support the value                   [8] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-
of relevant visual context, including when the designated                      Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen.
                                                                               Lora: Low-rank adaptation of large language models. In In-
query identity is absent from the shared context. These find-
                                                                               ternational Conference on Learning Representations, 2022.
ings highlight the empirical value of adapting player repre-
                                                                               5, 11
sentations to the visual evidence available at inference.                  [9] Mingxin Li, Yanzhao Zhang, Dingkun Long, Keqin Chen,
                                                                               Sibo Song, Shuai Bai, Zhibo Yang, Pengjun Xie, An Yang,
LLM Usage Statement                                                            Dayiheng Liu, Jingren Zhou, and Junyang Lin. Qwen3-
                                                                               vl-embedding and qwen3-vl-reranker: A unified framework
OpenAI Codex assisted with manuscript drafting and re-
                                                                               for state-of-the-art multimodal retrieval and ranking. arXiv
vision, bibliographic verification, LATEX formatting, and
                                                                               preprint arXiv:2601.04720, 2026. 2, 5, 11
preparation of figures and tables from experimental out-                  [10] Siyuan Li, Li Sun, and Qingli Li. CLIP-ReID: Exploiting
puts. It also assisted with code development, dataset prepa-                   vision-language model for image re-identification without
ration, experiment execution, and analysis of evaluation re-                   concrete text labels. In Proceedings of the AAAI Conference
sults. The evaluated ContextReID variants use Qwen2-VL-                        on Artificial Intelligence, pages 1405–1413, 2023. 2
2B-Instruct and Qwen3-VL-Embedding-2B as described in                     [11] Hao Luo, Wei Jiang, Youzhi Gu, Fuxu Liu, Xingyu Liao,
the method and experiments.                                                    Shenqi Lai, and Jianyang Gu. A strong baseline and batch
                                                                               normalization neck for deep person re-identification. IEEE
References                                                                     Transactions on Multimedia, 22(10):2597–2609, 2020. 1, 2,
                                                                               5, 11
 [1] Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Sub-                [12] Amir M. Mansourian, Vladimir Somers, Christophe
     biah, Jared Kaplan, Prafulla Dhariwal, Arvind Neelakantan,                De Vleeschouwer, and Shohreh Kasaei. Multi-task learning
     Pranav Shyam, Girish Sastry, Amanda Askell, Ariel Herbert-                for joint re-identification, team affiliation, and role classifi-
     Voss, Gretchen Krueger, Tom Henighan, Rewon Child,                        cation for sports visual tracking. In Proceedings of the 6th
     Aditya Ramesh, Daniel M. Ziegler, Jeffrey Wu, Clemens                     International Workshop on Multimedia Content Analysis in
     Winter, Christopher Hesse, Mark Chen, Eric Sigler, Mateusz                Sports (MMSports), pages 103–112, Ottawa, Canada, 2023.
     Litwin, Scott Gray, Benjamin Chess, Jack Clark, Christopher               ACM. 2, 5, 11
     Berner, Sam McCandlish, Alec Radford, Ilya Sutskever, and            [13] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya
     Dario Amodei. Language models are few-shot learners. In                   Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry,
     Advances in Neural Information Processing Systems, pages                  Amanda Askell, Pamela Mishkin, Jack Clark, Gretchen
     1877–1901, 2020. 1, 3                                                     Krueger, and Ilya Sutskever. Learning transferable visual
 [2] Weihua Chen, Xianzhe Xu, Jian Jia, Hao Luo, Yaohua                        models from natural language supervision. In Proceedings of
     Wang, Fan Wang, Rong Jin, and Xiuyu Sun. Beyond ap-                       the International Conference on Machine Learning (ICML),
     pearance: A semantic controllable self-supervised learning                pages 8748–8763, 2021. 2
     framework for human-centric visual tasks. In Proceedings of          [14] Vladimir Somers, Christophe De Vleeschouwer, and
     the IEEE/CVF Conference on Computer Vision and Pattern                    Alexandre Alahi. Body part-based representation learning
     Recognition (CVPR), pages 15050–15063, 2023. 2, 5, 11                     for occluded person re-identification. In Proceedings of the
 [3] Anthony Cioppa, Adrien Deliege, Silvio Giancola, Bernard                  IEEE/CVF Winter Conference on Applications of Computer
     Ghanem, and Marc Van Droogenbroeck. SoccerNet-v3:                         Vision (WACV), pages 1613–1623, 2023. 2
     Scaling up soccernet with multi-view spatial localization and        [15] Vladimir Somers, Alexandre Alahi, and Christophe
     re-identification. Scientific Data, 9:355, 2022. 2                        De Vleeschouwer. Keypoint promptable re-identification. In
 [4] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,                        Computer Vision – ECCV 2024, pages 216–233. Springer,
     Gangshan Wu, and Limin Wang. SportsMOT: A large multi-                    2024. 2
     object tracking dataset in multiple sports scenes. In Proceed-       [16] Vladimir Somers, Victor Joos, Anthony Cioppa, Silvio Gian-
     ings of the IEEE/CVF International Conference on Com-                     cola, Seyed Abolfazl Ghasemzadeh, Floriane Magera, Bap-
     puter Vision (ICCV), pages 9921–9931, 2023. 2, 4                          tiste Standaert, Amir Mohammad Mansourian, Xin Zhou,
 [5] Ruopeng Gao, Ji Qi, and Limin Wang. Multiple object                       Shohreh Kasaei, Bernard Ghanem, Alexandre Alahi, Marc
     tracking as ID prediction. In Proceedings of the IEEE/CVF                 Van Droogenbroeck, and Christophe De Vleeschouwer. Soc-
     Conference on Computer Vision and Pattern Recognition                     cerNet game state reconstruction: End-to-end athlete track-
     (CVPR), pages 27883–27893, 2025. 2                                        ing and identification on a minimap. In Proceedings of
 [6] Shuting He, Hao Luo, Pichao Wang, Fan Wang, Hao Li,                       the IEEE/CVF Conference on Computer Vision and Pattern
     and Wei Jiang. TransReID: Transformer-based object re-                    Recognition Workshops (CVPRW), pages 3293–3305, 2024.
     identification. In Proceedings of the IEEE/CVF Inter-                     2, 4
     national Conference on Computer Vision (ICCV), pages                 [17] Peize Sun, Jinkun Cao, Yi Jiang, Zehuan Yuan, Song Bai,
     15013–15022, 2021. 1, 2, 5, 11                                            Kris Kitani, and Ping Luo. DanceTrack: Multi-object track-


                                                                      9

     ing in uniform appearance and diverse motion. In Proceed-
     ings of the IEEE/CVF Conference on Computer Vision and
     Pattern Recognition (CVPR), pages 20993–21002, 2022. 2,
     4
[18] Peng Wang, Shuai Bai, Sinan Tan, Shijie Wang, Zhihao Fan,
     Jinze Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin
     Ge, Yang Fan, Kai Dang, Mengfei Du, Xuancheng Ren, Rui
     Men, Dayiheng Liu, Chang Zhou, Jingren Zhou, and Jun-
     yang Lin. Qwen2-VL: Enhancing vision-language model’s
     perception of the world at any resolution. arXiv:2409.12191,
     2024. 2, 5, 11
[19] Qizao Wang, Bin Li, and Xiangyang Xue. When large
     vision-language models meet person re-identification. In
     Proceedings of the IEEE International Conference on Acous-
     tics, Speech and Signal Processing (ICASSP), 2026. 2
[20] Yichao Yan, Jie Qin, Bingbing Ni, Jiaxin Chen, Li Liu,
     Fan Zhu, Wei-Shi Zheng, Xiaokang Yang, and Ling Shao.
     Learning multi-attention context graph for group-based re-
     identification. IEEE Transactions on Pattern Analysis and
     Machine Intelligence, 45(6):7001–7018, 2023. 2
[21] Mang Ye, Jianbing Shen, Gaojie Lin, Tao Xiang, Ling
     Shao, and Steven C. H. Hoi. Deep learning for person re-
     identification: A survey and outlook. IEEE Transactions
     on Pattern Analysis and Machine Intelligence, 44(6):2872–
     2893, 2022. 1
[22] Ruiheng Zhang, Lingxiang Wu, Yukun Yang, Wanneng Wu,
     Yueqiang Chen, and Min Xu. Multi-camera multi-player
     tracking with deep player identification in sports video. Pat-
     tern Recognition, 102:107260, 2020. 2




                                                                      10

     Beyond a Single Crop: In-Context Adaptation for Player Re-Identification
                                             Supplementary Material
A. Detailed Implementation Setup                                     select the checkpoint maximizing the unweighted mean de-
                                                                     velopment mAP across the three datasets; test scores are not
This section expands the baseline and ContextReID imple-             used for selection. Development retrieval uses the sampled
mentation details described in Section 4.3 of the main pa-           sequence-local query/gallery protocol described in the main
per. Unless otherwise stated, the following settings apply to        paper.
the main three-dataset comparison; the cross-sport baseline
                                                                        Runs use training seeds 42, 43, and 44 with fixed devel-
uses the separate settings described below.
                                                                     opment/test selections. SOLIDER’s main-table mean uses
A.1. Models and Initialization                                       seeds 42 and 44 because seed 43 encountered NaN loss. The
                                                                     supplementary numerical results should be interpreted with
We retrain SOLIDER with Swin-Base [2], TransReID with                this two-run exception.
ViT-B/16 [6], and the ResNet50-IBN-a strong baseline
[11]. SOLIDER starts from its released human-centric                 A.4. Released PRTReID Reference
pretrained weights, while TransReID and R50-IBN-a start
from ImageNet-pretrained weights. All models receive in-             For PRTReID [12], we use the HRNet-W32 checkpoint
dividual player crops resized to width 128 and height 256            distributed with the SoccerNet Game State Reconstruction
pixels. Training uses random horizontal flipping, padding            baseline, without retraining. We report this reference on
followed by random cropping, normalization, and random               SoccerNet-GSR only. Its saved crop embeddings are evalu-
erasing. Evaluation uses resizing and normalization with-            ated under the current sequence-restricted test protocol and
out stochastic augmentation.                                         shared non-query context-frame gallery exclusions. As a
                                                                     fixed released checkpoint, PRTReID is not included in the
A.2. Sampling and Supervision                                        three-seed training protocol.
All retrained baselines use the combined training sequences          A.5. Cross-Sport Transfer Baseline
of SportsMOT, DanceTrack, and SoccerNet-GSR under the
frozen development/test partition in the main paper. We              The leave-one-sport-out study retrains SOLIDER on the
construct sequence-restricted identity batches with up to            two source sports using BF16, the softplus triplet loss, and
P = 20 identities and K = 5 crops per identity, giving               P = 20, K = 5 sampling. These runs use a reduced base
at most 100 crops per batch. Track identities are scoped to          learning rate of 10−5 , a 600-epoch maximum, and early
individual sequences. We train with a triplet objective and          stopping after 100 epochs without improvement in source-
omit identity classification to avoid additional assumptions         development mAP. Each seed starts from the released pre-
about identities across clips. Training uses BF16 mixed pre-         trained weights. Checkpoints are selected exclusively us-
cision; the TransReID and SOLIDER runs use the numer-                ing source-development mAP and then evaluated on both
ically stable softplus formulation of the soft-margin triplet        source-sport test sequences and the held-out sport. Source-
loss, while R50-IBN-a uses the original loss implementa-             test aggregates weight each sport’s metric by its valid-query
tion.                                                                count within a run before averaging across seeds 42, 43, and
   A baseline epoch draws K crops per identity rather than           44.
traversing every annotated crop. The main training sched-
ule contains 213 batches per epoch and 120 epochs, corre-            A.6. ContextReID Configuration
sponding to 25,560 optimizer-update steps. These epochs              We initialize ContextReID from Qwen2-VL-2B-Instruct
are therefore not directly comparable to ContextReID’s               [18] or Qwen3-VL-Embedding-2B [9]. Both variants re-
frame-based sampling epochs.                                         ceive source crops resized to 128 × 256 pixels and pool the
                                                                     hidden state at each crop-specific <|vision end|> to-
A.3. Optimization and Checkpoint Selection                           ken, followed by ℓ2 normalization. Qwen3-VL uses 16×16
We use SGD with weight decay 10−4 and a cosine learning-             patches with 2 × 2 spatial pooling, yielding 32 visual tokens
rate schedule. The base learning rates are 2 × 10−4 for              per crop. Qwen2-VL uses 14 × 14 patches with 2 × 2 pool-
SOLIDER, 8 × 10−3 for TransReID, and 2 × 10−3 for R50-               ing; its native processor maps the source crops to 140 × 252
IBN-a. The first 20 epochs use warmup starting at 1% of              pixels, yielding 45 visual tokens.
the base rate; the cosine scheduler has a minimum rate of               We fine-tune with LoRA [8], using rank 8, scaling fac-
0.2% of the base rate.                                               tor 8, and dropout 0.1 on the applicable q proj, v proj,
   Development retrieval is evaluated every ten epochs. We           and qkv modules. Training uses BF16 precision on two


                                                                11

                                           SportsMOT                    DanceTrack                  SoccerNet-GSR
           Method         CF TP        mAP            R-1             mAP           R-1           mAP            R-1
           PRTReID         –   –       –            –            –            –          69.96        85.91
           R50-IBN-a       –   – 68.35 ± 0.45 88.52 ± 1.05 25.56 ± 0.56 59.14 ± 0.37 76.64 ± 0.52 89.87 ± 0.79
           TransReID       –   – 70.07 ± 1.07 88.52 ± 0.86 23.91 ± 0.89 49.03 ± 1.12 79.26 ± 0.54 91.34 ± 0.52
           SOLIDER†        –   – 81.79 ± 0.15 94.76 ± 0.21 26.84 ± 0.76 56.13 ± 2.74 82.41 ± 0.23 92.75 ± 0.68
                                                       Qwen2-VL-2B-Instruct
           Zero-shot       –   –       23.66        43.11        16.83        34.19        24.24        45.30
           ContextReID     0   F   79.59 ± 0.56 92.02 ± 0.69 33.15 ± 1.09 57.63 ± 0.99 78.14 ± 0.33 89.00 ± 0.35
           ContextReID     0   L   84.55 ± 0.36 94.01 ± 1.04 37.27 ± 0.66 59.78 ± 3.31 81.47 ± 0.29 91.16 ± 0.50
           ContextReID     1   L   86.51 ± 0.19 95.11 ± 0.35 39.02 ± 0.42 60.86 ± 1.97 83.40 ± 0.32 91.57 ± 0.77
           ContextReID     2   L   87.19 ± 0.10 95.11 ± 0.62 39.29 ± 0.25 60.43 ± 2.98 83.70 ± 0.20 91.25 ± 0.83
           ContextReID     3   L   87.32 ± 0.19 94.81 ± 0.91 39.05 ± 0.43 58.49 ± 2.44 83.47 ± 0.16 90.42 ± 0.81
                                                     Qwen3-VL-Embedding-2B
           Zero-shot       –   –       39.85        60.48        23.79        43.23        39.97        65.06
           ContextReID     0   F   82.56 ± 0.14 93.51 ± 1.13 36.52 ± 0.06 63.23 ± 1.71 80.04 ± 0.21 90.93 ± 0.49
           ContextReID     0   L   86.10 ± 0.20 94.41 ± 0.62 40.99 ± 0.23 64.30 ± 1.34 83.16 ± 0.29 92.40 ± 0.63
           ContextReID     1   L   89.03 ± 0.10 96.01 ± 0.75 43.39 ± 0.08 62.80 ± 1.49 85.93 ± 0.39 93.37 ± 0.24
           ContextReID     2   L   89.92 ± 0.31 96.41 ± 0.60 44.04 ± 0.65 60.86 ± 1.34 86.60 ± 0.34 93.00 ± 0.68
           ContextReID     3   L   90.67 ± 0.11 96.21 ± 0.62 43.57 ± 0.40 58.49 ± 1.34 86.64 ± 0.23 93.37 ± 0.77

Table S1. Full main results (%): mean ± sample standard deviation across training seeds. † SOLIDER averages two seeds; all other
retrained models average three. Fixed released checkpoints are shown without a standard deviation. CF and TP follow the definitions in
the main paper.


NVIDIA RTX A6000 GPUs, 8-bit PagedAdamW, a learn-                     runs. Released zero-shot checkpoints and PRTReID have
ing rate of 10−4 , and a linear schedule with 10% warmup.             no training-seed variation; we report their fixed-checkpoint
The per-device batch size is one example, with eight                  scores without a standard deviation.
gradient-accumulation steps. The training budget is ap-
proximately 14,100 optimizer updates, and checkpoints are             C. Full Cross-Sport Transfer Results
selected by the lowest development query contrastive loss
rather than test retrieval performance.                               Tables S2–S4 report three-seed means and sample stan-
    Each training example samples up to P = 20 players and            dard deviations for the source-test and held-out-target eval-
K = 5 frames: one query frame, one anchor frame, and up               uations, covering B + V → S, B + S → V, and S +
to three context frames. We shuffle crop order within frames          V → B, respectively. All models are selected using
during training to prevent order from encoding identity as-           source-development data only. Source-test metrics are first
sociations. The contextual-matching and retrieval losses              weighted by valid-query counts across the two source sports
use cosine-similarity scaling τ = 20 and are summed with              within each seed; standard deviations are then computed
equal weight. Both variants use the same training splits and          across seeds. B, V, and S denote basketball, volleyball, and
sequence-local identity supervision as the retrained base-            soccer, respectively. The training and test partitions and se-
lines, with seeds 42, 43, and 44. Because the identity-               lected checkpoints match the main-paper transfer table.
balanced baseline sampler and multi-frame ContextReID
sampler define epochs differently, we compare training bud-           D. Input Format and Crop-Order Ablations
gets in optimizer updates rather than epochs.
                                                                      D.1. Training Input Format
B. Full Main Results                                                  We compare frame-wise conversations with a flat/shuffled
                                                                      input using Qwen3-VL-Embedding-2B. Both variants use
Table S1 expands the main-paper comparison with sample                the same pretrained initialization, training splits, P = 20,
standard deviations (n − 1 denominator). Fine-tuned re-               K = 5 sampling, source-crop resolution, LoRA settings,
sults use training seeds 42, 43, and 44, except SOLIDER,              optimizer schedule, and development-query-loss check-
which uses seeds 42 and 44 after the NaN-loss exclu-                  point selection. We train each variant with seeds 42, 43,
sion. The same frozen evaluation episodes are used for all            and 44 and evaluate on the same frozen test episodes and


                                                                 12

                           B+V→S                                             CF TP     Frame-wise     Flat/shuffled    Paired ∆
                       Source                    Target
                                                                                                  SportsMOT
Method CF TP     mAP          R-1          mAP            R-1
                                                                              0    F   82.56 ± 0.14 82.43 ± 0.37      0.12 ± 0.29
Swin-B –   – 82.82 ± 1.90 94.05 ± 1.43 55.00 ± 1.50 77.96 ± 1.72              0    L   86.10 ± 0.20 83.87 ± 0.71      2.24 ± 0.57
Ours   0   F 84.01 ± 0.71 93.11 ± 0.27 60.30 ± 0.83 80.99 ± 3.60              1    L   89.03 ± 0.10 85.13 ± 0.58      3.89 ± 0.51
Ours   0   L 86.36 ± 0.46 94.84 ± 0.00 61.14 ± 0.93 78.51 ± 0.83              2    L   89.92 ± 0.31 86.26 ± 0.37      3.66 ± 0.15
Ours   1   L 89.32 ± 0.45 95.93 ± 0.72 63.24 ± 1.61 78.79 ± 0.95
Ours   2   L 90.39 ± 0.53 96.09 ± 0.27 64.29 ± 0.50 83.75 ± 1.26
                                                                              3    L   90.67 ± 0.11 87.56 ± 0.48      3.12 ± 0.40
Ours   3   L 91.50 ± 0.43 96.24 ± 0.47 64.39 ± 0.29 84.30 ± 1.65                                  DanceTrack
                                                                              0    F   36.52 ± 0.06 35.44 ± 0.41      1.09 ± 0.39
Table S2. B + V → S transfer: mean ± sample standard deviation                0    L   40.99 ± 0.23 38.46 ± 0.88      2.54 ± 0.94
(%) across three seeds. Ours denotes ContextReID with Qwen3-                  1    L   43.39 ± 0.08 39.47 ± 0.87      3.92 ± 0.92
VL-Embedding-2B. Source scores are query-weighted across the                  2    L   44.04 ± 0.65 39.87 ± 0.96      4.17 ± 1.55
two training sports’ test sets.                                               3    L   43.57 ± 0.40 39.91 ± 0.76      3.67 ± 0.89
                                                                                                SoccerNet-GSR
                           B+S→V                                              0    F   80.04 ± 0.21 80.57 ± 0.20 −0.53 ± 0.32
                       Source                    Target                       0    L   83.16 ± 0.29 81.82 ± 0.13 1.35 ± 0.29
Method CF TP     mAP          R-1          mAP            R-1                 1    L   85.93 ± 0.39 83.29 ± 0.06 2.63 ± 0.42
Swin-B –   – 75.02 ± 1.41 92.69 ± 1.21 76.38 ± 1.18 90.72 ± 1.00              2    L   86.60 ± 0.34 84.05 ± 0.14 2.55 ± 0.40
Ours   0   F 77.81 ± 0.32 90.41 ± 0.91 76.35 ± 2.65 88.70 ± 2.30              3    L   86.64 ± 0.23 84.25 ± 0.15 2.38 ± 0.23
Ours   0   L 79.96 ± 0.61 91.02 ± 3.04 78.47 ± 1.70 91.88 ± 2.80
Ours   1   L 82.54 ± 0.43 91.17 ± 1.73 79.80 ± 1.43 91.59 ± 1.00        Table S5. Input-format ablation: mean ± sample standard devi-
Ours   2   L 83.77 ± 0.24 91.93 ± 0.95 81.21 ± 1.43 91.01 ± 1.33
                                                                        ation of mAP (%) across three training seeds. Paired differences
Ours   3   L 84.07 ± 0.08 91.78 ± 0.46 83.39 ± 1.20 90.43 ± 0.87
                                                                        are computed as frame-wise minus flat/shuffled within each seed
                                                                        before averaging.
Table S3. B + S → V transfer: mean ± sample standard deviation
(%) across three seeds. Ours denotes ContextReID with Qwen3-
VL-Embedding-2B. Source scores are query-weighted across the                  CF TP     SportsMOT     DanceTrack       SN-GSR
two training sports’ test sets.                                               0    L 86.34 ± 0.11 40.60 ± 0.12 82.68 ± 0.06
                                                                              1    L 88.81 ± 0.22 43.31 ± 0.20 85.43 ± 0.14
                           S+V→B
                       Source                    Target                 Table S6. Inference crop-order robustness: mAP (%), mean ±
Method CF TP     mAP          R-1          mAP            R-1           sample standard deviation over five shuffle seeds for one fixed
Swin-B –   – 78.38 ± 0.95 91.38 ± 0.49 63.06 ± 3.50 90.82 ± 2.70
                                                                        training-seed-42 checkpoint. These deviations measure input-
Ours   0   F 76.09 ± 0.65 89.12 ± 0.49 76.38 ± 2.16 92.86 ± 3.68        order sensitivity, not training-seed variability.
Ours   0   L 78.44 ± 1.00 91.38 ± 0.88 79.14 ± 1.10 95.24 ± 0.59
Ours   1   L 80.32 ± 0.71 89.97 ± 0.24 83.47 ± 1.16 95.24 ± 1.18
Ours   2   L 81.40 ± 0.88 91.53 ± 1.53 84.75 ± 0.70 93.88 ± 1.02        training-time context ordering, rather than isolating any one
Ours   3   L 82.59 ± 0.64 91.24 ± 0.49 85.60 ± 0.83 93.88 ± 1.77
                                                                        component.
                                                                            Table S5 shows higher frame-wise mAP on every dataset
Table S4. S + V → B transfer: mean ± sample standard deviation
                                                                        under all TP=L settings. At CF=1, TP=L, the paired im-
(%) across three seeds. Ours denotes ContextReID with Qwen3-
VL-Embedding-2B. Source scores are query-weighted across the            provements are 3.89 points on SportsMOT, 3.92 on Dance-
two training sports’ test sets.                                         Track, and 2.63 on SoccerNet-GSR. Under isolated-crop
                                                                        inference, differences are smaller and mixed, including a
                                                                        0.53-point decrease on SoccerNet-GSR. These results sup-
corrected shared non-query support protocol.                            port preserving frame structure when learning to use con-
    During training, the flat/shuffled variant removes the              textual observations, while leaving the individual contribu-
frame: markers and frame-turn boundaries and places                     tions of markers, boundaries, and ordering unresolved.
context crops in one user turn with their order shuffled
across frames. Anchor/query crops remain at the tail with
                                                                        D.2. Inference Crop-Order Robustness
their supervision aligned. This cross-frame crop-order shuf-            We separately test whether retrieval depends on a par-
fling is used only during training: at inference, both vari-            ticular within-frame crop order. We fix the Qwen3-VL-
ants receive the same crops in the same order, encoded in               Embedding-2B checkpoint trained with seed 42 and eval-
their respective frame-wise or flat representations, without            uate five inference shuffle seeds (0–4) under CF=0, TP=L
additional shuffling. This comparison therefore tests the               and CF=1, TP=L. Each frame’s crops are independently
combined effect of frame markers, turn boundaries, and                  permuted while preserving frame order and keeping the


                                                                   13

crop being embedded last in its own frame. The same                        Aggregation W     SportsMOT    DanceTrack      SN-GSR
shared context ordering is used for query and gallery en-                                          SOLIDER
coding within a run. CF=1 uses the first sampled non-query                 Single crop  –   81.79 ± 0.15 26.84 ± 0.76 82.41 ± 0.23
frame; both configurations retain the main protocol’s first-                            1   74.91 ± 0.22 23.81 ± 1.50 78.03 ± 0.06
                                                                           Nearest crop 2   77.24 ± 0.46 23.46 ± 1.90 78.54 ± 0.35
three-non-query-frame gallery exclusion. Thus, these runs
                                                                                        3   79.00 ± 0.39 23.86 ± 1.27 78.54 ± 0.92
use the same crops and ranking population, changing only                                1   94.63 ± 0.14 88.25 ± 0.00 93.78 ± 0.03
their within-frame input order. Unlike the context-frame-                  Oracle ID    2   96.17 ± 0.06 91.88 ± 0.01 94.34 ± 0.12
selection experiment, this experiment does not exclude the                              3   97.71 ± 0.06 91.83 ± 0.02 94.53 ± 0.12
union of first, middle, and last candidate frames.                                          Qwen3-VL-Embedding-2B
                                                                           Single crop  –   82.56 ± 0.14 36.52 ± 0.06 80.04 ± 0.21
   Table S6 shows limited mAP variation across the tested
                                                                                        1   75.47 ± 0.32 34.50 ± 0.95 75.57 ± 0.46
permutations, with standard deviations of 0.06–0.22 per-                   Nearest crop 2   77.26 ± 0.35 35.08 ± 1.03 75.55 ± 0.49
centage points. Adding one cross-frame context frame im-                                3   79.86 ± 0.61 35.49 ± 0.57 75.78 ± 0.51
proves mean mAP by 2.47 points on SportsMOT, 2.71 on                                    1   95.41 ± 0.20 88.51 ± 0.01 94.35 ± 0.16
                                                                           Oracle ID    2   96.68 ± 0.20 92.19 ± 0.05 94.68 ± 0.16
DanceTrack, and 2.75 on SN-GSR (computed before round-                                  3   97.59 ± 0.10 92.14 ± 0.06 94.82 ± 0.17
ing). These results indicate that the observed contextual
benefit is not restricted to a single within-frame ordering.          Table S7. Temporal aggregation using the first W sampled non-
                                                                      query frames. mAP scores are mean ± sample standard devi-
                                                                      ation (%) over three Qwen3-VL-Embedding-2B seeds and two
E. Temporal Aggregation References                                    SOLIDER seeds. Oracle ID uses ground-truth inference-time as-
                                                                      sociations and is a privileged reference, not a label-free baseline.
ContextReID uses observations from multiple frames, rais-             All rows share the matched gallery for this table.
ing the question of whether its gains can be obtained sim-
ply by pooling independently encoded crops rather than
adapting embeddings to the supplied context. We therefore                  Aggregation W     SportsMOT    DanceTrack      SN-GSR
evaluate post-hoc temporal aggregation with both label-free                                        SOLIDER
nearest-crop associations and ground-truth identity associa-               Single crop  –   80.97 ± 0.25 26.02 ± 0.75 81.43 ± 0.14
                                                                                        1   78.78 ± 0.10 24.74 ± 0.14 79.29 ± 0.35
tions. The former provides a comparison without inference-                 Nearest crop 2   78.38 ± 0.83 23.85 ± 0.57 78.79 ± 0.18
time identity labels, while the latter examines the benefit of                          3   78.25 ± 0.67 24.31 ± 1.42 77.99 ± 0.25
correctly associated temporal evidence under privileged su-                             1   89.03 ± 0.33 30.70 ± 0.75 87.88 ± 0.16
pervision.                                                                 Oracle ID    2   92.10 ± 0.25 34.88 ± 0.28 90.07 ± 0.08
                                                                                        3   93.26 ± 0.19 38.74 ± 0.61 91.39 ± 0.18
   We reuse the trained SOLIDER and Qwen3-VL-
                                                                                            Qwen3-VL-Embedding-2B
Embedding-2B checkpoints without further training;                         Single crop  –   81.83 ± 0.27 36.12 ± 0.04 79.06 ± 0.28
Qwen3-VL-Embedding-2B features are extracted under                                      1   79.38 ± 0.54 35.67 ± 0.71 77.34 ± 0.40
CF=0, TP=F. Qwen3-VL-Embedding-2B averages seeds                           Nearest crop 2   79.12 ± 0.24 35.64 ± 0.59 77.13 ± 0.27
42, 43, and 44, while SOLIDER averages seeds 42 and 44,                                 3   79.02 ± 0.45 36.16 ± 0.52 76.63 ± 0.62
                                                                                        1   90.64 ± 0.36 42.60 ± 0.58 87.63 ± 0.07
retaining the main-paper seed exclusion.                                   Oracle ID    2   93.34 ± 0.15 46.65 ± 0.48 90.38 ± 0.08
                                                                                        3   94.49 ± 0.28 49.90 ± 0.47 92.03 ± 0.05

                                                                      Table S8. Temporal aggregation using each target’s preceding W
Association and pooling. For each target crop, label-free             eligible sampled frames. mAP scores are mean ± sample stan-
nearest-crop pooling independently selects the maximum-               dard deviation (%) over three Qwen3-VL-Embedding-2B seeds
cosine crop from each support frame using the original tar-           and two SOLIDER seeds. Oracle ID uses ground-truth inference-
get embedding. It averages the unit-normalized target and             time associations and is a privileged reference, not a label-free
selected features with equal weight, then normalizes the re-          baseline. All rows share the matched gallery for this table.
sult. No identity labels, confidence threshold, or one-to-
one assignment are used. Query and gallery crops are pro-
cessed independently; gallery aggregation never uses the              Frame policies and matched evaluation. The fixed-first
query frame. The oracle reference instead pools only crops            policy uses the first W ∈ {1, 2, 3} sampled non-query
with the same ground-truth sequence-local identity. Miss-             frames as shared support. All settings exclude the first three
ing observations are skipped without searching beyond the             non-query frames from gallery ranking, matching the main
selected window; if none is available, the original target em-        protocol. The preceding-frame policy uses each query or
bedding is retained. Oracle associations provide privileged           gallery target’s own preceding up-to-W eligible sampled
inference-time information that ContextReID does not re-              frames at approximately 1 FPS. Targets with insufficient
quire.                                                                history use the available frames. In addition to the main


                                                                 14

Context




            0-0   0-1   0-2     0-3     0-4      0-5      0-6      0-7        0-8     0-9     0-10     0-11    0-12    0-13     0-14
Own frame




            1-0   1-1   1-2     1-3     1-4      1-5      1-6      1-7        1-8     1-9     1-10     1-11    1-12    1-13     1-14


Figure S1. All player crops in the attention case study. The top row is the cross-frame context, supplied only under CF=1; the bottom
row is the target’s own frame. IDs 0–7 and 8–14 form the two teams. Gold borders highlight target identity 14 in both frames, with the
own-frame crop 1-14 serving as the embedding target. Columns are identity-aligned for display only.


exclusions, the query’s preceding three sampled frames are               <|vision end|> readout and sum the weights assigned
excluded from ranking for every window and for the single-               to each crop’s 32 visual tokens and its <|vision end|>
crop reference, but remain eligible as gallery aggregation               token. We average these masses over heads, layers, and
history. The query frame is always forbidden in gallery                  orders without renormalizing over crops; attention to other
history. Consequently, the preceding-frame results must be               text and special tokens is not included in the plotted bars.
compared with their own matched reference rather than di-                We exclude the own-frame target self-pair. Cosine distances
rectly with the main table.                                              are computed between final crop readouts and the target
                                                                         readout within each order, then averaged by crop identity.
Results. Tables S7 and S8 report both policies. Nearest-                    Under CF=0, TP=L, we use 14 cyclic rotations and their
crop pooling reduces mAP relative to its matched single-                 14 reversed counterparts, placing every non-target crop at
crop reference on SportsMOT and SoccerNet-GSR for both                   each available position twice while keeping target 14 last.
encoders at every tested window. DanceTrack results also                 Under CF=1, TP=L, we independently rotate the 15 con-
mostly decline, with only a small increase for Qwen3-VL-                 text crops and 14 non-target own-frame crops, yielding
Embedding-2B using three preceding frames. Oracle iden-                  15×14 = 210 combinations, again with the target last. This
tity associations instead substantially improve retrieval, il-           balances positions within each frame group. Error bars are
lustrating the benefit of correctly associated temporal ob-              sample standard deviations across these dependent orders,
servations. These results show that the tested label-free                not independent repetitions or confidence intervals.
association-and-pooling scheme does not reproduce Con-
textReID’s gains. In particular, oracle pooling addresses a              Appearance-related but non-monotonic attention. Fig-
different, association-informed inference setting.                       ure S2(a) shows a negative relationship between embed-
                                                                         ding distance and attention mass under CF=0: Spearman
F. Attention-Mass Case Study                                             ρ = −0.56. Same-team players often have smaller dis-
We examine how ContextReID distributes attention over                    tances and attract more attention, but the correspondence
supplied player crops using Qwen3-VL-Embedding-2B on                     is not strict. For example, player 10 receives less attention
one SportsMOT frame pair. Figure S1 shows all crops: IDs                 than player 1 despite having a substantially smaller embed-
8–14 belong to one team and IDs 0–7 to the other; player                 ding distance. Under CF=1, the correlations remain nega-
14 in the own frame is the target. Labels 0-i and 1-i denote             tive for both the context frame (ρ = −0.60) and other own-
player i in the context and own frame, respectively. IDs                 frame crops (ρ = −0.82). These patterns are consistent
and team membership are used only for this analysis and                  with appearance-related attention.
visualization, not supplied to the model. Identity-aligned
columns in the contact sheet do not represent the permuted               Attention to the cross-frame target observation. With
model input order.                                                       CF=1, TP=L, the context observation of player 14 receives
                                                                         4.03 ± 0.48% attention mass, the largest among all non-
Measurement and order controls. For each attention                       self crops. The next-largest context-crop mean is 1.04% for
head and layer, we take the attention row at the target crop’s           player 9. The emphasis on the same identity across frames


                                                                 15

                         (a) CF=0, TP=L: own frame                                                     (b) CF=1, TP=L: context frame                                                      (c) CF=1, TP=L: own frame
                         ρ = −0.56                   1.0                                                 ρ = −0.60                       1.0                                              ρ = −0.82                   1.0
                     4                                                                             4                                                                                  4
Attention mass (%)




                                                                             Attention mass (%)




                                                                                                                                                                 Attention mass (%)
                                                           Cosine distance




                                                                                                                                               Cosine distance




                                                                                                                                                                                                                            Cosine distance
                     3                                                                             3                                                                                  3

                                                     0.5                                                                                 0.5                                                                          0.5
                     2                                                                             2                                                                                  2


                     1                                                                             1                                                                                  1


                     0                               0.0                                           0                                     0.0                                          0                               0.0
                          0
                          1
                          2
                          3
                          4
                          5
                          6
                          7
                          8
                          9
                         10
                         11
                         12
                         13




                                                                                                         0
                                                                                                         1
                                                                                                         2
                                                                                                         3
                                                                                                         4
                                                                                                         5
                                                                                                         6
                                                                                                         7
                                                                                                         8
                                                                                                         9
                                                                                                        10
                                                                                                        11
                                                                                                        12
                                                                                                        13
                                                                                                        14




                                                                                                                                                                                           0
                                                                                                                                                                                           1
                                                                                                                                                                                           2
                                                                                                                                                                                           3
                                                                                                                                                                                           4
                                                                                                                                                                                           5
                                                                                                                                                                                           6
                                                                                                                                                                                           7
                                                                                                                                                                                           8
                                                                                                                                                                                           9
                                                                                                                                                                                          10
                                                                                                                                                                                          11
                                                                                                                                                                                          12
                                                                                                                                                                                          13
                                 Player ID                                                                         Player ID                                                                       Player ID

                                              Team: IDs 0-7                                       Team: IDs 8-13            Target identity: ID 14                                    Cosine distance


Figure S2. Attention-mass distributions under balanced crop orders: (a) CF=0, TP=L over 28 orders; (b,c) CF=1, TP=L over 210 order
combinations. Bars show mean attention mass (left axis), with sample standard deviations across orders; dashed curves show mean
contextualized-embedding cosine distance from the target (right axis). The target self-pair is excluded. Colors identify the two teams, with
gold denoting the context observation of target identity 14. ρ is the Spearman correlation between per-crop mean distance and mean mass
in each panel. Order variability is not a confidence interval or training-seed variability.


is consistent with the model recognizing a relevant cross-
frame observation without being given its identity or associ-
ation. However, attention alone does not establish success-
ful identity recognition or a causal contribution to retrieval.
This single-target case study reveals some connections be-
tween attention and identity. How these patterns generalize
across frames, players, and sports remains an open question.




                                                                                                                       16
