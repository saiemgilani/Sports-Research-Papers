<!-- source: library/preprints/arXiv/2026/2026 - Groups Shape Futures, Futures Define Groups Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting - Gan et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.36455 -->
<!-- authors: Rui Gan, Jiaxi Liu, Zheng Li, Sixu Li, Zihao Li, Keshu Wu, Yang Zhou, Xiaopeng Li -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-11-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting

                                                Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned
                                                    Hypergraph Flow Matching for Collective Motion Forecasting

                                              Rui Gan1 , Jiaxi Liu1 , Zheng Li1 , Sixu Li1 , Zihao Li2 , Keshu Wu1,∗ , Yang Zhou3 , Xiaopeng Li1
                                                   1
                                                     University of Wisconsin-Madison, 2 Marquette University, 3 Texas A&M University


                                                                                                                        Input                       Per-agent                     Group-aware                    H²Flow (ours)
arXiv:2611.36455v1 [cs.CV] 26 Nov 2026




                                                                     Abstract                                       shared by all                   every agent                  groups of the past, groups of its future,
                                                                                                                     hypotheses                      on its own                  same for all futures at every flow step

                                         Predicting collective motion requires anticipating both                                hypothesis
                                                                                                                observed past X             1                                                                ✓                               ✓
                                         where agents will move and which agents will move to-                                                      A       C                        A       C                       A       C
                                                                                                                                                        B                                B                               B
                                         gether. Existing group-aware forecasters infer their in-                                                                           E                                E                               E
                                                                                                                    A       C         E                             D                                D                               D
                                         teraction structure from the observed motion before gen-                       B       D
                                         erating future hypotheses, even though different futures                                           2   A B                                A B
                                                                                                                                                                                                             ✕
                                                                                                                                                                                                                 A B
                                                                                                                                                                                                                                             ✓

                                         may involve different groups. We introduce hypothesis-                           flow
                                                                                                                        t: 0 → 1                                C       E                        C       E                       C       E
                                         conditioned groups, in which each predicted future forms                                                                   D                                D                               D
                                         its own groups as it is generated. Our framework, H2 Flow,             noise Y 0 ∼        (0, I)
                                                                                                                            C               K                   C E                              C E         ✕                   C E         ✓
                                         integrates this principle into multi-hypothesis flow match-                B                 E

                                         ing. A scene hypergraph encoder captures higher-order in-                                                          B                                B                               B
                                                                                                                                                                D                                D                               D
                                                                                                                A
                                                                                                                            D       t=0         A                                A                               A
                                         teractions in observed motion, while each hypothesis con-
                                         structs its own multi-scale hypergraphs from its evolving es-                                              ✕ no groups                 ✕ fits one future only ✓ fits every future
                                                                                                                past now future
                                         timate of the future. These groups guide trajectory genera-
                                         tion through group tokens and a group-factorized predic-               Figure 1. Hypothesis-conditioned groups: every hypothesis of
                                         tion head, coupling the evolution of motion and interaction            H2 Flow forms the groups of the future it predicts.
                                         structure. To promote collective consistency, a hyperedge-
                                         level winner-take-all objective selects a shared winning hy-
                                         pothesis for interacting agents without group annotations.             goes and which agents move together. Even for the same
                                         Experiments on basketball, American football, and soccer               observed motion, group membership can differ across plau-
                                         datasets demonstrate improved trajectory accuracy and col-             sible futures and change over time within each future.
                                         lective forecasting performance. Analyses confirm that each               Recent generative forecasters represent the future as a
                                         hypothesis forms the groups of its own predicted future and            set of K hypotheses drawn from a learned distribution. Dif-
                                         that the gains come from groups formed from the predicted              fusion models [15, 31] and, more recently, flow matching
                                         futures and from scoring the hypotheses on them.                       models such as MoFlow [12] generate hypotheses for all
                                                                                                                agents jointly. Group-aware forecasters model interactions
                                                                                                                with hypergraphs whose hyperedges connect several agents
                                         1. Introduction                                                        at once [21, 24, 44, 47]. Several such methods infer their
                                                                                                                hyperedges before the futures are generated, from the ob-
                                         Collective motion, from players running a set play to pedes-           served motion [21, 44] or from a first-stage prediction [43].
                                         trians crossing a square and vehicles merging into traf-               All hypotheses therefore share the same groups, even when
                                         fic, emerges from agents that coordinate in groups through             the predicted trajectories bring different agents together.
                                         higher-order interactions [6, 10, 18, 32, 52]. Forecasting             Other methods update the interaction structure as each fu-
                                         it is central to sports analytics [31, 44], social robot naviga-       ture unfolds, but model these interactions pairwise [23, 28].
                                         tion, and autonomous driving [13, 14, 26, 33, 39, 42], where
                                                                                                                   Even when a model predicts all agents jointly, a per-
                                         decisions depend on how groups act together. Because the
                                                                                                                agent winner-take-all loss [17] lets each agent select its own
                                         future is uncertain, forecasters predict several plausible fu-
                                                                                                                best hypothesis. In basketball, one hypothesis may predict
                                         tures, each of which must capture both where every agent
                                                                                                                the ball handler accurately and another the defender, even if
                                           ∗ Corresponding author.                                              neither captures their movements together. Low per-agent
                                            Project page: https://keshuw95.github.io/H2Flow/                    errors can therefore hide incoherent joint futures [41]. Se-


                                                                                                            1
lecting one winner per scene during training can also be            networks [11] pass messages over hyperedges that connect
too coarse when a scene contains several loosely coupled            any number of nodes [53], a natural fit for the higher-order
groups. A group-level objective lets each group select a hy-        interactions of groups [6, 52]. Group-aware forecasters pool
pothesis that predicts its members well together.                   agents into learned groups [2] or build such hypergraphs
   We propose hypothesis-conditioned groups, in which               over them: GroupNet [44] at multiple scales from pair-
each hypothesis forms its own groups as its future trajecto-        wise affinities, MART [21] with an adaptive group estima-
ries are generated. Our model, H2 Flow, couples trajectory          tor and a hyper-relational transformer, DynGroupNet [47]
prediction and group formation in two directions (Fig. 1).          and EvolveHypergraph [24] with groups that evolve over
Futures define groups. Flow matching with data prediction           the horizon, and RHINO [43] over the predicted modes of
gives each hypothesis an estimate of its future at every flow       a first-stage forecaster. GroupNet, MART, and RHINO in-
step. Self-conditioning [9] passes that estimate to the next        fer their hyperedges once, before the futures are sampled,
step, where each decoder block rebuilds hyperedges of sev-          so every sampled future shares the same groups. Structure
eral sizes using the agent tokens and the distances between         that does follow individual futures has, to our knowledge,
agents in the estimated future. This reuses the previous es-        been pairwise: EvolveGraph [23] re-encodes an interaction
timate without an additional network evaluation. Groups             graph along each sampled rollout, BeTopNet [28] selects
shape futures. Agents attend to their hypothesis’s group to-        the agents that each mode query attends to in every decoder
kens, and a group-factorized endpoint adds a trajectory cor-        layer, and M2I [40] and GameFormer [19] condition the
rection shared by each group’s members. During training,            prediction of an agent on the predicted futures of others.
a hyperedge-level winner-take-all loss compares hypothe-            Hypothesis-conditioned groups bring this per-future struc-
ses by the mean trajectory error over the members each as-          ture to hyperedges: each hypothesis of H2 Flow forms its
signs to a given hyperedge. On NBA, the groups formed               own hyperedges from its estimated future at every flow step.
by each hypothesis more closely match those in its own              Multi-hypothesis Learning and Joint Evaluation.
predicted future than those in another hypothesis’s future          Winner-take-all objectives [49] build on multiple choice
(Sec. 4.7). Removing the hyperedge-level loss increases             learning [17]; in multi-agent scenes, the winner is selected
scene-level trajectory error (Sec. 4.6).                            per agent (marginal) or per scene (joint) [33], and marginal
   We make three contributions.                                     and joint metrics can rank methods differently [41].
1. Futures Define Groups. We introduce hypothesis-                  H2 Flow adds an intermediate level that selects one winner
    conditioned groups that update as each hypothesis re-           per hyperedge, scoring each hypothesis on the groups it
    fines its trajectory estimates.                                 formed, and we evaluate it per agent, group, and scene.
2. Groups Shape Futures. Group tokens and a group-
    factorized endpoint couple the predictions of interacting       3. Method
    agents. A hyperedge-level winner-take-all loss selects a
    shared winner per group without group labels.                   3.1. Problem Formulation
3. Accurate and Coherent Futures. At a 4.0 s horizon,               A scene has N agents observed over Tp frames. For every
    H2 Flow achieves the lowest trajectory errors among the         agent and frame, the context C ∈ RN ×Tp ×6 holds the posi-
    methods evaluated on NBA and NFL at every level from            tion, the position relative to the last observed frame, and the
    single agents to whole scenes. On NBA, it reduces               velocity. The task is to forecast the future Y ∈ RN ×2Tf :
    per-agent min20 ADE by 3.7% and Scene-min20 ADE by              the positions of all agents over the next Tf frames, relative
    6.2% relative to MoFlow.                                        to their last observed positions. A multi-hypothesis fore-
                                                                    caster outputs K scene-level hypotheses Sk ∈ RN ×2Tf ,
2. Related Work                                                     each a joint future of all agents with row Sk,i for agent i,
                                                                    and logits ζk ∈ RN that score hypothesis k for each agent.
Multi-agent Trajectory Forecasting. Early forecasters
                                                                    Hypothesis k errs on agent i by its average displacement
model social interactions by pooling over neighbors [16] or                    PTf
with spatio-temporal graphs [36, 46], and transformers at-          dk,i = T1f τ =1   ∥Sk,i,τ − Yi,τ ∥2 . A forecast is accurate per
tend densely across agents and time [33, 39]. Generative            agent if every agent has some close hypothesis, and jointly
models capture the multi-modality of future motion with             if one hypothesis is close for all agents of a group (Sec. 4.1).
diffusion [8, 15, 20, 31, 51] or flow matching [27, 29, 50]:
MoFlow [12] generates K correlated scene-level hypothe-
                                                                    3.2. Preliminaries
ses and distills them into a one-step student [25]. Self-           Hypergraphs as Interaction Representations. A hyper-
conditioning [9, 50] feeds a generative model its own pre-          graph (V, E) over the agents V = {1, . . . , N } represents
vious clean estimate; in H2 Flow, it is the future from which       higher-order interactions [6, 11, 53]: each of its E hyper-
each hypothesis forms its groups.                                   edges is a group e ⊆ V of any size whose agents interact
Group-aware Relational Reasoning. Hypergraph neural                 jointly, encoded by the incidence matrix H ∈ {0, 1}N ×E


                                                                2
                                P
with Hi,e = 1[i ∈ e] and |e| = i Hi,e .                                     3.3.1. Scene Hypergraph Encoder
Flow Matching with Data Prediction. Flow matching [27,                      Agent Embedding. The context frames of agent i, each
29] transports noise Y 0 ∼ p0 = N (0, I) to the future Y 1 =                with a sinusoidal encoding of its index τ , are embedded
Y along a velocity field, dY t /dt = vθ (Y t , C, t) over the               and projected into n0i , with a role embedding (team or ball)
flow time t ∈ [0, 1], which it regresses on the linear path                 added on NBA.
Y t = (1 − t)Y 0 + tY 1 :
                                                                            Pairwise Interaction Transformer with Relative Geom-
                                                              2
   LCFM = Et,Y 0 ,Y 1 vθ (Y t , C, t) − (Y 1 − Y 0 ) 2 .          (1)       etry. Whether two agents interact depends on their relative
                                                          1
                                                                            position and motion, e.g., a defender closing in on a ball
A data predictor Dθ estimates the clean future Y and de-                    handler. Every ordered pair therefore starts from a relation
fines the velocity                                                          that adds this geometry to both embeddings,
                                Dθ (Y t , C, t) − Y t
            vθ (Y t , C, t) =                         ,           (2)
                                                                            rij = FFNr [n0i ; n0j ] +FFNg [xj −xi ; ẋj −ẋi ; ∥xj −xi ∥2 ] ,
                                                                                                                                             
                                       1−t
so that Eq. (1) regresses Dθ toward Y 1 with weight (1 −                                                                                  (5)
t)−2 . Every step of an Euler solver thus yields an estimate                where xi and ẋi are the last observed position and velocity
of the clean future, and the last one is the forecast.                      of agent i and [· ; ·] is concatenation. A pairwise interac-
Multi-hypothesis Flow Matching. For multi-modal fu-                         tion transformer Fpair of L relational attention layers [21]
tures, Dθ outputs K hypotheses Sk and logits ζ from one                     then lets each agent attend to all agents through its rela-
noisy input [12], and each hypothesis follows its own veloc-                tions to them and updates the relations, giving npair    i     =
     (k)
ity vθ = (Sk − Ykt )/(1 − t). In training, the hypotheses                   Fpair (n0 , r)i , where n0 and r stack all n0i and rij .
share one noise draw, Ykt = Y t , and differ through learned                Hyperedge Builder. To model groups at several scales, we
query embeddings; only the best hypothesis of each agent                    fix a set of group sizes S = {s1 , . . . , s|S| } and learn the
is regressed toward Y 1 , without the weight (1 − t)−2 ,                    members: the hyperedge of size s ∈ S anchored at agent j
                                                                                                                                       (s)
                                     N
                                                                            holds j and the s − 1 agents of highest affinity to it, Hi,j =
                                  h1 X             i                                      (s)
           Lagent = Et,Y 0 ,Y 1            min dk,i ,             (3)       1[αij ≥ αj ], where αij = z̄i⊤ z̄j is the cosine affinity
                                   N i=1     k                                                                            (s)
                                                                            of centered agent projections z̄i and αj is the s-th largest
and a cross-entropy Lcls trains ζ to pick this winner; as in                affinity of agent j. Together, the E = |S|N hyperedges
multiple choice learning [17], the hypotheses spread over                   form H = [H (s1 ) , . . . , H (s|S| ) ] ∈ {0, 1}N ×E . A straight-
the modes of the future. This per-agent winner-take-all                     through estimator [7] with temperature κ trains the mem-
never asks one hypothesis to be rightP for several agents                   bers through the hard selection. The decoder reuses this
at once; the per-scene one, mink N1 i dk,i , asks it for all                builder with a hypothesis-dependent affinity (Sec. 3.3.2).
agents, too coarse for loosely coupled groups.                              Group Interaction Transformers. For every size s, a
                                                                                                                   (s)
3.3. Model Structure                                                        group interaction transformer Fgrp of L layers [21] lets each
                                                                            agent attend to all agents through its hyperedges and up-
Group-aware forecasters decode all K hypotheses with one                    dates each hyperedge feature he from its members, giving
hypergraph per scene, built before the futures are gener-                     (s)     (s)
                                                                            ni = Fgrp (n0 , H (s) )i . Fusing all branches gives the agent
ated [21, 43, 44], yet which agents move together depends                                                               (s )           (s ) 
on which future unfolds, and it changes over the horizon.                   features Fi = LN Wo [n0i ; npair  i      ; ni 1 ; . . . ; ni |S| ] , and
We therefore propose hypothesis-conditioned groups: ev-                     the final hyperedge features give the encoder group tokens
ery hypothesis forms the groups of the future it predicts.                  Γ = LN(Wγ [he ]E e=1 ).
The data predictor Dθ of H2 Flow (Fig. 2) pairs a scene hy-
pergraph encoder, run once per scene, with a hypothesis-                    3.3.2. Hypothesis-Conditioned Decoder
conditioned decoder, run at every flow step:                                Query Tokens and Self-conditioning. Each decoder to-
                                                                                  (0)                                               
                (F, Γ) = Encθ (C),                                          ken Gk,i = MLP2 MLP1 ([Fi ; Uk,i ; ϕt ]) + ωk + νi fuses
                                                                            the agent feature Fi , an embedding Uk,i of the path point
             (S, ζ, H) = Decθ (Y t , t, Ŷ ; F, Γ).               (4)         t
                                                                            Yk,i scaled to unit variance, the flow-time embedding ϕt ,
The encoder gives agent features F ∈ R           N ×D
                                                and encoder                 and learned embeddings ωk of the hypothesis and νi of the
group tokens Γ ∈ RE×D ; from the K flow states Y t and                      agent. For self-conditioning [9], Uk,i also adds an embed-
their estimate Ŷ ∈ RK×N ×2Tf , the decoder predicts the                    ding of the estimate Ŷk,i , the previous step’s endpoint.
endpoints S (estimates of Y 1 ), logits ζ ∈ RK×N , and                      Futures Define Groups. Each hypothesis groups agents by
groups H = {Hk }K    k=1 . In the decoder, the estimated fu-                the similarity of their tokens and their proximity in its own
tures define the groups of each hypothesis, and these groups                estimated future. For each of M = 2 horizon segments with
shape its future (Sec. 3.3.2). The appendix details all layers.             frames Tm , block b measures the mean distance of agents i


                                                                        3
        Scene                                 Scene Hypergraph Encoder                                                   Hypothesis-Conditioned Decoder                                      Hypothesis Groups
    Input
                                                             Hyperedge Builder: top-𝑠 → 𝐻(𝑠)                                     Path Point    𝑌𝑡, 𝑡         Estimate Ŷ             𝑘=1                          𝑘=2
                                           Pairs               𝑠=2               𝑠=3                𝑠=5                  𝐹
                                                                                                                                 Query Tokens                  𝐺 ∈ ℝ𝐾×𝑁×𝐷
                                   𝑛0
    team A     team B     ball
    Past Trajectories
                                                                                                                                        Decoder Block    ×𝐵
                                                                                                                                      Adaptive LayerNorm                            𝑘=3
       𝐶 ∈ ℝ𝑁×𝑇𝑝×6                                                                                                                                                                                               … up to 𝐾 = 20
             position                   pair features
             relative position                                       𝐻(2)                𝐻(3)              𝐻(5)                       Hypothesis Attention                                                             𝑠=2        0–2 s
             velocity
                                        𝑟 ∈ ℝ𝑁×𝑁×𝐷
                                                                                                                                                                                                                       𝑠=3        2–4 s
                                                                                                                                       Hypothesis Groups                                                               𝑠=5        future
   Agent Embedding                        Pairwise             Group            Group               Group                            𝛼𝑘      𝐻𝑘       𝛾𝑘
   Positional Encoding                   Interaction         Interaction      Interaction         Interaction                                                                            Future-Conditioned Affinity
                                        Transformer         Transformer      Transformer         Transformer                             Agent Attention
                                                                                                                         Γ                                                                 𝛼𝑏,𝑚       ⊤                  𝑚
                                                                                                                                                                                              𝑘,𝑖𝑗 = 𝑔̄ 𝑘,𝑖 𝑔̄𝑘,𝑗 − 𝑡 𝑤 𝛿 𝑘,𝑖𝑗
                                            ℱpair              ℱ(2)grp           ℱ(3)grp            ℱ(5)grp
             MLP                                                                                                                       𝐺𝑘        Γ                   𝛾𝑘                𝑡 flow time, 𝑤 learned weight, 𝑚 segment
                                               𝑛pair               𝑛(2)               𝑛(3)              𝑛(5)                         agent         encoder     hypothesis
   + Role Embedding                                                                                                                 tokens          groups       groups                                              top-𝑠
                                                                          Fuse
                                         Linear         LayerNorm                𝐹 ∈ ℝ𝑁×𝐷           Γ ∈ ℝ 𝐸×𝐷                                    endpoints 𝑆 ∈ ℝ𝐾×𝑁×2𝑇𝑓              𝑔̄𝑘 𝑔̄𝑘⊤ 𝑡 𝑤 𝛿𝑘        𝛼𝑘               𝐻𝑘     𝛾𝑘
    tokens 𝑛0 ∈ ℝ𝑁×𝐷
                                                                                                                                 Heads
                                                                            agent features      group tokens                                     logits 𝜁 ∈ ℝ𝐾×𝑁                    similarity distance   affinity       groups tokens



                                                                  𝐷𝜃 = Scene Hypergraph Encoder + Hypothesis-Conditioned Decoder

                                                            Flow-Matching Training                                                                                      Flow-Matching Inference
  data 𝑌1                                                                                                  Losses                                                                                                        Output
                        Interpolate          𝑌𝑡                           𝑆𝑘 endpoints          ℒ = ℒagent      per-agent                                                                                        …
                                                       𝐷𝜃                                                                                                          𝐷𝜃
                  𝑌𝑡 = (1 − 𝑡) 𝑌0 + 𝑡 𝑌1                                  𝜁𝑘 logits               + ℒcls        classification

  noise 𝑌0                                                                𝐻𝑘 groups               + 𝜆𝑞 ℒgrp hyperedge-level                  𝑌0 ∼ 𝒩(0, 𝐼)        × 10       velocity 𝑣(𝑘)𝜃       𝑡 = 0.3               𝑡 = 1: 𝐾 = 20
                                 Self-Conditioning Ŷ
                                                                                                                                                  Euler Step       𝑌𝑡+Δ𝑡𝑘 = 𝑌𝑡𝑘 + Δ𝑡 𝑣(𝑘)𝜃 ,   𝑣(𝑘)𝜃 = (𝑆𝑘 − 𝑌𝑡𝑘) / (1 − 𝑡)


Figure 2. Overview of H2 Flow. The encoder runs once per scene; in every decoder block, each hypothesis forms the groups of its estimated
future, and these groups shape its prediction.


and j in the estimated future of hypothesis k,                                                                               and in the agent attention of block b, the agent tokens of hy-
                                                                                                                             pothesis k attend to each other, to the encoder group tokens,
   m              M X                                                                                                        and to its own M E group tokens,
  δk,ij =                            (xi + Ŷk,i,τ ) − (xj + Ŷk,j,τ ) 2 ,                                 (6)
                  Tf
                         τ ∈Tm
                                                                                                                                 Gk,: ← AgentAttnb [Gk,: ; Γ; γkb,1 ; γkb,2 ] 1:N ,
                                                                                                                                                                             
                                                                                                                                                                                       (10)
and subtracts it from the token similarity,
                                                                                                                             keeping only the N agent outputs. The group-factorized
                             b,m      ⊤                m
                            αk,ij = ḡk,i ḡk,j − t w δk,ij ,                                              (7)               endpoint couples the members of each group through a
                                                                                                                             shared correction: Sk,i adds to a per-agent term the mean
where ḡk,i is the centered and normalized projection of Gk,i                                                                correction that the groups containing agent i predict from
and w > 0 is learned. As the future term grows with                                                                          their tokens in the last block B,
t, the groups shift from token similarity toward proximity
                                                                                                                                                           P       B,m            B,m 
in the estimated future as it forms. The hyperedge builder                                                                                         (B)      m,e H̃k,i,e MLPgrp γk,e
(Sec. 3.3.1) with this affinity forms the groups of hypothesis                                                                Sk,i = MLPreg Gk,i +                 P        B,m
                                                                                                                                                                                        .
k for segment m in block b,                                                                                                                                           m,e H̃k,i,e
                                                                                                                                                                                     (11)
               Hkb,m = Groupb,m Gk,: , Ŷk , t ,
                                               
                                                           (8)                                                               The straight-through incidence H̃ lets the forecasting loss
                                                                                                                             train the hyperedge builder. The logits are ζk,i =
so every hypothesis has its own hyperedges of several sizes,                                                                            (B)
                                                                                                                             MLPcls (Gk,i ), and Eq. (2) gives the velocity of each flow.
rebuilt in every block and at every flow step.
Groups Shape Futures. In turn, the groups shape                                                                              3.4. Training
the future of their hypothesis through group tokens, a                                                                       Training samples t ∼ LogitNormal(−0.5, 1.5) and one
group-factorized endpoint, and the hyperedge-level loss of                                                                   noise draw Y 0 per scene (Sec. 3.2), and minimizes
Sec. 3.4. Every group becomes a token, the mean of its                                                                                                                     
members’ tokens plus a segment embedding ψm ,                                                                                         L = Et,Y 0 ,Y Lagent + Lcls + λq Lgrp ,   (12)

          b,m
                         1 X b,m           
                                                                                                                             with Lagent and Lcls of Sec. 3.2, dk,i in meters, and a
         γk,e = LN Whb           Hk,i,e Gk,i + ψm ,      (9)
                         |e| i                                                                                               hyperedge-level loss Lgrp with weight λq at epoch q.


                                                                                                                     4
Hyperedge-level Winner-take-all. Lgrp scores each hy-                    measure joint accuracy at three scales independently of the
pothesis on its own groups and keeps the best hypothesis                 learned groups. We evaluate per scene, whereas the public
per hyperedge,                                                           code of MoFlow selects one hypothesis index per batch of
                                                                         1,000 test scenes.
                                 ME
                            1 X
                 Lgrp =           min ϵk,e .                 (13)        4.2. Implementation Details
                           M E e=1 k
                                                                         We build on the official MoFlow code, whose decoder
An index e fixes an anchor, a size, and a segment; ek is the             blocks all read the initial tokens G(0) , so only the last block
group of hypothesis k at this index in the
                                        P last block, with in-           is effective; we chain the blocks (Eq. (10)). MoFlow is re-
                     B,m
cidence Hk,:,e = Hk,:,e  , and ϵk,e = i Hk,i,e dk,i /|ek | is            trained with this decoder and our training recipe on NFL
its mean error. A hypothesis wins a hyperedge only by pre-               and soccer and in all team-sport experiments beyond Tabs. 1
dicting its whole group well, and different hyperedges can               and 2, and with its released code otherwise. H2 Flow uses
select different winners, so the loosely coupled groups of               D = 128, L = 4 encoder layers, group sizes S = {2, 3, 5},
one scene may follow different hypotheses. The incidence                 B = 4 decoder blocks, and M = 2 segments of 2.0s. On
is detached, so Lgrp cannot favor easy-to-predict groups.                NBA, we train with AdamW and a cosine schedule with
Loss Schedule and Self-conditioning. As Lgrp trades per-                 warm-up for J = 100 epochs, also in the ablations, and
agent for joint accuracy (Sec. 4.6), its weight    decays over           MoFlow for 150 epochs; sampling uses 10 Euler steps. Re-
the J epochs as λq = λ20 1 + cos(πq/J) , with λ0 = 0.25.
                                           
                                                                         sults average three runs of H2 Flow and two of MoFlow on
For self-conditioning, half the batches first estimate Ŷ with-          NBA, two of each on NFL and soccer, and three of each on
out gradients and condition on it; the others use none.                  ETH-UCY and SDD; other entries use one run (settings in
                                                                         the appendix).
3.5. Inference
                                                                         4.3. Baselines
One noise sample Y 0 starts all K flows, which thus dif-
fer at the first step only through ωk . At every Euler step t ∈          On NBA, we compare with the baselines reported by
{0, ∆t, . . . , 1−∆t}, the decoder maps (Y t , t, Ŷ ) to the end-       MoFlow [12] (MemoNet [45], NPSN [3], MID [15],
points Sk , logits ζk , and groups Hk , and each flow moves              LED [31], and GroupNet [44]), the group-aware Dyn-
along its own velocity, Ykt+∆t = Ykt +∆t (Sk −Ykt )/(1−t).               GroupNet [47] and MART [21], the state-space Social-
The endpoints of one step are the estimate Ŷ of the next,               Mamba [30], and MoFlow itself. For Tab. 1, LED, Group-
so every hypothesis rebuilds its groups from its latest esti-            Net, MART, Social-Mamba, MoFlow, and H2 Flow are
mate (Eq. (7)) at no extra network evaluation. The last step             trained on the same scenes of all three sports.
reaches Yk1 = Sk , so agent i receives the K trajectories
                                                                         4.4. Quantitative Results
xi + Sk,i , scored by ζk,i .
                                                                         NBA. H2 Flow is the most accurate per agent from 2.0s to
4. Experiments                                                           4.0s (Tab. 2); at 4.0s, its min20 ADE/FDE of 0.67/0.84 is
                                                                         3.7%/4.1% below MoFlow (0.699/0.878, matching the pub-
4.1. Datasets and Metrics                                                lished 0.70/0.88). The gains grow where several agents
Datasets. NBA SportVU (10 players and the ball) follows                  must be right together (Tab. 1): MoFlow’s best hypothesis
the standard protocol [12, 31]: 2.0s of past (10 frames)                 per scene errs twice as much as its best per agent (1.463
predict 4.0s (20 frames) at 5Hz, with 32.5k/12.5k train-                 vs. 0.699), and H2 Flow lowers G3-, Team-, and Scene-
ing/test scenes. NFL (2017 season) and soccer (Soccer-                   min20 ADE by 6.2–6.3%, beyond its run spread (1.368–
Track [37], one match), with 22 players and the ball, use the            1.375). The scene encoder alone already matches it per
same frames and the splits of Sports-Traj [48] (23.1k/3.5k               agent (0.672/0.841, three runs of 150 epochs), so the
and 32.2k/684 scenes). ETH-UCY [22, 34] (SocialGAN                       hypothesis-conditioned groups and Lgrp lower the group-
split [16]) and SDD [35] (TUTR split [38]) predict 4.8s (12              level errors by a further 2.8–3.4%.
frames) from 3.2s (8) [12], on the baselines’ trajectories.              NFL and Soccer. The gains carry over to 22 players and
Metrics. All metrics use K = 20 hypotheses, in meters                    the ball (Tab. 1): H2 Flow lowers min20 ADE by 2.1% on
(pixels on SDD). min20 ADE/FDE match each agent to its                   NFL and 11.7% on soccer and Scene-min20 ADE by 3.8%
best hypothesis; G3-, Team-, and Scene-min20 ADE/FDE                     and 11.3% relative to MoFlow, beyond the run spread.
match each group (the 3 nearest neighbors of each agent at               Pedestrian Benchmarks.           On ETH-UCY and SDD,
the last observed frame, a team, or all agents) to the hypoth-           H2 Flow has the lowest min20 ADE on Zara1 and SDD and
esis with the lowest mean error over its members and aver-               the lowest min20 FDE on Hotel (tied on Zara2), but trails
age over groups, so Scene equals JADE/JFDE [41]. H2 Flow                 most methods on ETH (Tab. 3). Its best configurations fore-
trains on none of these groupings, so G3, Team, and Scene                cast each pedestrian alone on ETH, Univ, Zara2, and SDD,


                                                                     5
Table 1. Results on team sports at 4.0s: min20 ADE/FDE (m) per agent, per three-nearest-neighbor group (G3), per team, and per scene,
with all models retrained on the same scenes. Improvement: over the best other method. Best in bold, second underlined.

                                                          NBA                                                    NFL                                                  Soccer
Method               Venue         Agent           G3            Team            Scene         Agent       G3          Team        Scene         Agent           G3            Team        Scene
GroupNet [44]     CVPR’22 0.891/1.224 1.512/2.610 1.632/3.071 2.043/3.798 1.918/3.301 3.390/6.610 4.586/9.299 5.174/10.508                    1.104/2.016   1.945/4.045    2.354/5.160   2.821/6.079
LED [31]          CVPR’23 0.808/1.152 1.346/2.267 1.404/2.579 1.593/2.854 1.470/2.649 2.399/4.615 2.916/5.849 3.159/6.315                     1.061/1.890   1.675/3.233    1.676/3.390   1.921/3.834
MART [21]         ECCV’24 0.736/0.924 1.281/2.150 1.367/2.546 1.540/2.792 1.209/1.943 2.074/3.940 2.570/5.164 2.773/5.556                     1.003/1.757   1.584/3.037    1.584/3.199   1.824/3.618
MoFlow [12]       CVPR’25 0.699/0.878 1.219/2.067 1.310/2.485 1.463/2.695 1.104/1.794 1.887/3.649 2.358/4.816 2.499/5.086                     1.091/1.766   1.727/3.077    1.798/3.359   2.028/3.730
Social-Mamba [30] ECCV’26 0.729/0.925 1.284/2.175 1.368/2.585 1.534/2.814 1.168/1.922 2.020/3.909 2.533/5.193 2.704/5.499                     0.938/1.637   1.556/3.017    1.590/3.254   1.797/3.615
H2 Flow              Ours      0.673/0.842 1.143/1.959 1.227/2.346 1.372/2.554 1.081/1.743 1.811/3.511 2.274/4.669 2.405/4.922 0.964/1.611 1.534/2.864 1.588/3.132 1.799/3.487
Improvement                    3.7%/4.1% 6.2%/5.2% 6.3%/5.6% 6.2%/5.2% 2.1%/2.8% 4.0%/3.8% 3.5%/3.1% 3.8%/3.2% −2.7%/1.6% 1.4%/5.1% −0.3%/2.1% −0.1%/3.5%




Table 2. Per-agent min20 ADE/FDE (m) on NBA at 1.0–4.0s. Best                                              Table 4. Ablation on NBA at 4.0s (m; abbreviations in Sec. 4.6).
in bold, second underlined.                                                                                Best in bold, second underlined.

 Method                  Venue              1.0s          2.0s            3.0s             4.0s            (a) Groups shape futures                Per agent          Per group (best hypothesis)
 MemoNet [45]          CVPR’22         0.38/0.56        0.71/1.14       1.00/1.57        1.25/1.47         Variant          GT GF Lgrp min20 ADE/FDE↓ G3↓ Team↓                           Scene↓
 NPSN [3]              CVPR’22         0.35/0.58        0.68/1.23       1.01/1.76        1.31/1.79
 GroupNet [44]         CVPR’22         0.21/0.32        0.42/0.67       0.66/0.98        0.89/1.22         H2 Flow            ✓   ✓     ✓        0.672/0.840          1.144    1.226       1.373
 MID [15]              CVPR’22         0.28/0.37        0.51/0.72       0.71/0.98        0.96/1.27         w/o GT                 ✓     ✓        0.678/0.854          1.148    1.233       1.377
 LED-D [31]            CVPR’23         0.21/0.28        0.44/0.64       0.69/0.95        0.94/1.21         w/o GF             ✓         ✓        0.679/0.858          1.139    1.223       1.365
 LED-I [31]            CVPR’23         0.18/0.27        0.37/0.56       0.58/0.83        0.81/1.15         w/o Lgrp           ✓   ✓              0.692/0.871          1.227    1.307       1.464
 DynGroupNet [47]       NN’24          0.19/0.28        0.40/0.61       0.65/0.90        0.89/1.13         w/o GT, GF                   ✓        0.681/0.854          1.144    1.226       1.373
 MART [21]             ECCV’24         0.18/0.26        0.36/0.51       0.54/0.72        0.74/0.92
                                                                                                           w/o GT, Lgrp           ✓              0.690/0.869          1.226    1.309       1.466
 MoFlow [12]           CVPR’25         0.18/0.25        0.33/0.46       0.51/0.67        0.70/0.88
 Social-Mamba [30]     ECCV’26         0.17/0.25        0.34/0.50       0.53/0.72        0.73/0.92         w/o GF, Lgrp       ✓                  0.675/0.848          1.189    1.282       1.437
 H2 Flow                    Ours       0.17/0.25        0.33/0.45       0.49/0.64        0.67/0.84         (b) Futures define groups
                                                                                                           Variant         SC FUT TW

Table 3. Pedestrian results at 4.8s: min20 ADE/FDE on ETH-UCY                                              H2 Flow            ✓   ✓     ✓        0.672/0.840          1.144    1.226       1.373
                                                                                                           w/o TW             ✓   ✓              0.672/0.839          1.145    1.230       1.375
(m) and SDD (pixels). Best in bold, second underlined.                                                     w/o FUT            ✓                  0.673/0.849          1.141    1.226       1.372
                                                                                                           w/o SC                                0.677/0.850          1.143    1.223       1.366
                                                   ETH-UCY
Method               Venue      ETH        Hotel   Univ    Zara1 Zara2        AVG           SDD
MID [15]          CVPR’22 .39/.66 .13/.22 .22/.45 .17/.30 .13/.27 .21/.38 9.73/15.32                       Table 5. Group loss Lgrp on NBA at 4.0s (m): (a) scored groups
GroupNet [44]     CVPR’22 .46/.73 .15/.25 .26/.49 .21/.39 .17/.33 .25/.44 9.31/16.11                       (random and true-future ones of the hypothesis-group sizes); (b)
LED [31]          CVPR’23 .39/.58 .11/.17 .26/.44 .18/.26 .13/.22 .21/.33 8.48/11.66
TUTR [38]         ICCV’23 .40/.61 .11/.18 .23/.42 .18/.34 .13/.25 .21/.36 7.76/12.69                       initial weight λ0 and schedule. Best in bold, second underlined.
EigenTraj [4]     ICCV’23 .36/.53 .12/.19 .24/.34 .19/.33 .14/.24 .21/.33 8.05/13.25
SingularTraj [5]  CVPR’24 .35/.42 .13/.19 .25/.44 .19/.32 .15/.25 .21/.32 8.40/13.99
                                                                                                                                            Per agent       Per group (best hypothesis) Final epoch
MoFlow [12]       CVPR’25 .42/.59 .12/.18 .23/.40 .17/.29 .12/.22 .21/.34 7.68/12.33
Social-Mamba [30] ECCV’26 .43/.79 .19/.40 .32/.60 .18/.29 .14/.23 .25/.46 8.16/13.46                       Variant                     min20 ADE/FDE↓ G3↓ Team↓                Scene↓    min20 ADE↓
H2 Flow              Ours      .44/.64 .12/.16 .23/.41 .16/.29 .13/.22 .22/.34 7.44/11.92                  (a) Groups scored by Lgrp (λ0 = 0.25, cosine decay)
                                                                                                           none (no Lgrp )                0.692/0.871      1.227   1.307       1.464       0.692
                                                                                                           hypothesis groups (H2 Flow)    0.672/0.840      1.144   1.226       1.373       0.679
                                                                                                           encoder groups                 0.674/0.846      1.140   1.213       1.365       0.685
                                                                                                           random groups                  0.676/0.851      1.129   1.208       1.352       0.689
so these benchmarks test its decoder more than its groups.                                                 true-future groups             0.672/0.844      1.151   1.255       1.400       0.679
                                                                                                           whole scene                    0.676/0.845      1.137   1.214       1.345       0.690
4.5. Qualitative Results                                                                                   average of the five             0.674/0.845      1.140 1.223        1.367       0.684
                                                                                                           (b) Weight λ0 and schedule of Lgrp on the hypothesis groups
On an NBA, an NFL, and a soccer play (Fig. 3), the best                                                    λ0 = 0.25, cosine (H2 Flow)     0.672/0.840      1.144 1.226        1.373       0.679
joint hypothesis of H2 Flow follows the true future most                                                   λ0 = 0.1, cosine                0.676/0.847      1.178 1.261        1.411       0.676
                                                                                                           λ0 = 0.5, cosine                0.684/0.865      1.128 1.211        1.353       0.707
closely (ADE over all agents 0.83, 1.83, and 1.86m, against                                                λ0 = 1, cosine                  0.707/0.901      1.128 1.205        1.356       0.796
                                                                                                           λ0 = 0.25, constant             0.677/0.852      1.131 1.218        1.361       0.695
at least 1.07, 2.30, and 2.23m for the baselines). The hy-
potheses of one play (Fig. 4) form different groups, each
from its own estimated future; 10 of the 15 shown are dis-
tinct, so the hypotheses differ in which players move to-                                                  and in pairs; (b) self-conditioning (SC), the future term
gether as well as in where they go. Fixed rules select and                                                 (FUT), and its time weight (TW), through which the futures
rank the candidate plays; the appendix adds more plays, all                                                define the groups, each removed with its dependent parts.
20 futures of two agents, and the groups over the flow steps.                                              Tab. 5 varies the groups Lgrp scores (a) and its weight (b).
                                                                                                           Groups Shape Futures. Lgrp drives joint accuracy
4.6. Ablation Studies                                                                                      (Tab. 4a): removing it from H2 Flow or from the vari-
Tab. 4 varies two sets of parts: (a) the hypothesis group to-                                              ants without GT or without GF raises Scene-min20 ADE by
kens (GT), the group-factorized endpoint (GF), and Lgrp ,                                                  0.072–0.091, and without it the endpoint raises the error
through which the groups shape the futures, removed alone                                                  further (1.464 vs. 1.437). Alone, Lgrp matches the Scene-


                                                                                                       6
  Ground truth                                H²Flow (ours)                                  LED                                              GroupNet                                           MART                                             Social-Mamba                               MoFlow




  NBA · scene 467                            ADE/FDE 0.83/1.44                           ADE/FDE 1.13/2.05                                ADE/FDE 1.72/3.17                                  ADE/FDE 1.22/1.95                                ADE/FDE 1.07/1.72                          ADE/FDE 1.11/1.96




  NFL · scene 463                            ADE/FDE 1.83/3.22                           ADE/FDE 3.36/6.15                                ADE/FDE 4.97/10.06                                 ADE/FDE 2.51/4.41                                ADE/FDE 2.95/5.25                          ADE/FDE 2.30/4.25




  Soccer · scene 4                           ADE/FDE 1.86/3.74                           ADE/FDE 2.37/4.60                                ADE/FDE 2.85/5.81                                  ADE/FDE 2.23/4.21                                ADE/FDE 2.36/4.45                          ADE/FDE 2.52/4.41

                                             team A              team B                          ball
   past   now        4s


          Figure 3. Best joint hypothesis of each model on an NBA, an NFL, and a soccer play, with its ADE/FDE (m) in the badge.


                                    1                                                                1                                                                                                                                                                1                                                           1
                                                                                                                                                          1
                                                                                                                                                                                                                1
                                                                                                     2                                                    2                                                                                                               2                                                       2
                                    2                                                                                                                                                                            2                                                                                                    4
                                                                                                                                                                                                                                                              4                                                           5
                                                                                         45                                                   4 5                                                                                                                 5
                        4       5                                                                                                                                                                     4 5                                                             5                                               3           5
                                                                                                                                                                                                                                                              3                                                   2
                            3                                                            3                                                    3                                                       3                                                   2
                    2                                                                                5                                    2           5                                                                                                               4 1                                                         4 1 3
                                        45                                           2                                                                                                                                                                                  3
                                                                                                     41                                               4 1                                         2             45 1
                                        1
                                        3                                                                3                                                    3                                                     3

   scene 60                                            ADE/FDE 0.67/1.35                                          ADE/FDE 0.65/1.21                                    ADE/FDE 0.74/1.63                                         ADE/FDE 1.16/2.32                                 ADE/FDE 1.26/2.74


                                                      size   1   2   3   4   5   1   2       3   4   5        size    1   2   3   4   5   1   2   3   4       5       size   1   2   3   4   5    1   2     3   4       5      size   1   2   3   4   5   1   2   3   4       5   size   1   2   3   4   5    1   2   3       4   5


                                                       2                                                          2                                                    2                                                        2                                                  2
                                    1
                                    2
                                                       3                                                          3                                                    3                                                        3                                                  3
                            45
                            3
                        2           51
                                    4
                                                       5                                                          5                                                    5                                                        5                                                  5
                                        3

   ADE/FDE 0.63/1.44                                  past                   now                             4s                       team A                          team B                      ball                      ball carrier                      size 2               size 3                    size 5


Figure 4. Hypotheses of H2 Flow on one NBA play with their score rank and the most-supported group of each size (top), and their four
best-supported hyperedges per size over 2.0–4.0s (bottom).


min20 ADE of H2 Flow (1.373) at a higher min20 ADE/FDE                                                                                                                 (vs. 1.372 for H2 Flow). The sources trade joint for per-
(0.681/0.854); the tokens and the endpoint lower it to                                                                                                                 agent accuracy: random groups and the whole scene give
0.672/0.840 only together (0.679/0.858 with the tokens                                                                                                                 the lowest G3- and Scene-min20 ADE (1.352 and 1.345 for
alone, 0.678/0.854 with the endpoint alone), while remov-                                                                                                              Scene), and the hypothesis and true-future groups the low-
ing either moves the group-level errors by at most 0.008.                                                                                                              est per-agent error and the least drift (0.672, final 0.679).
Futures Define Groups. Forming the groups from the es-                                                                                                                 The weight sets the same trade-off (Tab. 5b); cosine decay
timated futures mainly affects the per-agent error (Tab. 4b):                                                                                                          limits a constant weight’s drift (final 0.679 vs. 0.695).
removing TW or FUT moves min20 ADE by at most 0.001
and the group-level errors by at most 0.004, and removing                                                                                                              4.7. Hypothesis Group Analysis
SC as well raises min20 ADE/FDE to 0.677/0.850 while the                                                                                                               Tab. 6a scores the 2.0–4.0s groups of the last decoder block
group-level errors stay within 0.007.                                                                                                                                  (SEG: the two segments of the future term) by their Jaccard
Scoring the Hypotheses on Groups. Every group source                                                                                                                   overlap with the nearest-neighbor groups of three futures
lets Lgrp lower Scene-min20 ADE by 0.064–0.119 (Tab. 5a),                                                                                                              and by how often its own future is the closest of the 20;
so on NBA its gain comes from selecting one winner per hy-                                                                                                             Tab. 6b swaps the groups the decoder reads at test time.
peredge; over three runs, encoder groups even reach 1.366                                                                                                              Every Hypothesis Forms the Groups of Its Own Future.


                                                                                                                                                                  7
Table 6. Hypothesis groups on NBA: (a) the groups formed for                                    Table 7. Sensitivity of H2 Flow on NBA, with MoFlow for the
2.0–4.0s; (b) errors at 4.0s (m) with other groups read at test time.                           settings it shares: minK ′ ADE/Scene-minK ′ ADE (m) of the K ′
H2 Flow and (b): three runs. Best in bold, second underlined.                                   top-scored hypotheses. Shaded: default. Best in bold, second un-
                                                                                                derlined per row.
(a) Groups formed      Groups differ (%)      Overlap with the groups of       Own future
                      between    between     own     another       true    closest              Hypotheses K ′          1           5          10          20
Variant              hypotheses flow steps future↑ hyp.’s future future↑ (×chance)↑
                                                                                                  H2 Flow          1.788/1.675 1.179/1.451 0.908/1.395 0.672/1.373
H2 Flow                 38.8        3.9       0.687        0.654      0.581      2.6×             MoFlow           1.885/1.800 1.212/1.541 0.928/1.479 0.692/1.446
w/o Lgrp                35.2        3.7       0.704        0.676      0.576      2.5×
w/o GF, Lgrp            44.8        3.5       0.623        0.604      0.546      1.9×           Group sizes S          {3}        {2, 3}    {2, 3, 5}   {2, 3, 8}
 + w/o SEG, TW          45.7        3.5       0.616        0.610      0.545      1.3×                              0.674/1.367 0.670/1.379 0.672/1.373 0.675/1.379
 + w/o FUT              51.2        0.9       0.539        0.541      0.499      0.9×
 + w/o SC               55.4        0.7       0.534        0.542      0.498      0.8×           Euler steps            10          20
                                                                                                  H2 Flow          0.672/1.373 0.673/1.374
(b) At test time, H2 Flow reads                Per agent     Per group (best hypothesis)          MoFlow           0.692/1.446 0.692/1.447
Groups                                        min20 ADE↓       G3↓    Team↓      Scene↓         Temperature κ          0.05        0.1         0.5
own groups (H2 Flow)                            0.6728       1.1429   1.2271     1.3720                            0.676/1.381 0.672/1.373 0.674/1.372
groups of another hypothesis                    0.6732       1.1432   1.2275     1.3726
                                                                                                Decoder blocks B        2           4
groups of one hypothesis, for all               0.6731       1.1435   1.2279     1.3728
groups frozen after the first flow step         0.6729       1.1431   1.2272     1.3722                            0.677/1.382 0.672/1.373
nearest-neighbor groups of its own estimate     0.6735       1.1437   1.2275     1.3725
random groups of the same sizes                 0.6766       1.1488   1.2307     1.3770
encoder groups                                  0.6773       1.1500   1.2312     1.3775

                                                                                                minK ′ ADE within 6% of all 20, while minK ′ ADE rises by
                                                                                                75% (Tab. 7); MoFlow, which also scores its hypotheses, is
A hypothesis’s groups overlap most with those of its own
                                                                                                less accurate at every K ′ . Joint accuracy thus concentrates
future (0.687, vs. 0.654 for another hypothesis’s, 0.581 for
                                                                                                in the top-ranked hypotheses, and the top scene hypothesis
the true future, and 0.21 for random groups), which is the
                                                                                                beats each agent’s own top one (1.675 vs. 1.788): pooled
closest of the 20 at 2.6× chance. Groups from the to-
                                                                                                scores rank futures more reliably.
kens alone differ more between hypotheses (51.2–55.4% vs.
38.8%) but match their own future at chance (0.8–0.9×); the                                     Other Settings. With learned members, group sizes and
future term, its segments, and the endpoint raise the match                                     temperature matter little: both errors stay within 0.006 of
to 1.3×, 1.9×, and 2.5×. 77% of hyperedges join players                                         the spread of three runs. Twenty Euler steps bring no gain
of both teams.                                                                                  to either model, whereas two decoder blocks, each rebuild-
The Decoder Reads Groups Formed from Predicted Mo-                                              ing the groups, raise Scene-min20 ADE beyond the spread
tion. Random or encoder groups raise Scene-min20 ADE                                            (1.382).
by 0.50 and 0.55 cm, whereas the other swaps of Tab. 6b
change it by only 0.02–0.08 cm: the decoder depends on
groups formed from predicted motion, and only slightly on                                       5. Conclusions
which hypothesis formed them.
One Grouping per Play. Trained with one grouping per                                            We introduce hypothesis-conditioned groups for multi-
play, formed from the mean tokens and estimated distances                                       agent trajectory forecasting: every hypothesis forms the
of its hypotheses, the decoder is as accurate as H2 Flow                                        groups of the future it predicts. H2 Flow lets the motion and
(min20 ADE and Scene-min20 ADE 0.13 and 0.11 cm higher                                          the groups of each hypothesis evolve together during flow
over three runs; differences between paired runs −0.7 to                                        matching and improves on MoFlow from single agents to
+0.9 cm). On NBA, the accuracy thus comes from forming                                          whole scenes in three sports. Our findings suggest treating
groups from the estimated futures and scoring the hypothe-                                      interaction structure as part of the predicted future: a fore-
ses on them; per-hypothesis groups add each hypothesis’s                                        caster’s own estimates of the future can define the groups of
match with its own future at no extra network evaluation.                                       each hypothesis, and scoring hypotheses on groups trains
Groups and Joint Accuracy. H2 Flow has a lower Scene-                                           them to be right for several agents together.
min20 ADE than MoFlow in 69% of the test plays (by                                              Limitations. H2 Flow fixes the sizes of its groups and as-
0.074m on average); its gain is 6.0% in the fifth of plays                                      sumes a fixed set of fully observed agents; groups of dy-
that regroup least in the true future and 4.1% in the fifth that                                namic size, partial observations, and agents that enter or
regroups most (2.8% per agent in both).                                                         leave the scene are left to future work. It sees only past tra-
                                                                                                jectories, while human motion is inherently stochastic and
4.8. Sensitivity Analysis
                                                                                                driven by intentions and context that these trajectories do
Number of Hypotheses. Ranked by their scores (per                                               not reveal. Its groups are inferred from predicted motion
agent for minK ′ ADE, by the mean over agents for                                               and may miss latent or implicit interactions, such as distant
Scene-minK ′ ADE), the top five hypotheses keep Scene-                                          agents coordinating through shared intentions.


                                                                                            8
References                                                                    diction via motion indeterminacy diffusion. In CVPR, 2022.
                                                                              1, 2, 5, 6
 [1] Javad Amirian, Bingqing Zhang, Francisco Valente Cas-
                                                                         [16] Agrim Gupta, Justin Johnson, Li Fei-Fei, Silvio Savarese,
     tro, Juan José Baldelomar, Jean-Bernard Hayet, and Julien
                                                                              and Alexandre Alahi. Social GAN: Socially acceptable tra-
     Pettré. OpenTraj: Assessing prediction complexity in human
                                                                              jectories with generative adversarial networks. In CVPR,
     trajectories datasets. In ACCV, 2020. 16
                                                                              2018. 2, 5, 16
 [2] Inhwan Bae, Jin-Hwi Park, and Hae-Gon Jeon. Learning
                                                                         [17] Abner Guzman-Rivera, Dhruv Batra, and Pushmeet Kohli.
     pedestrian group representations for multi-modal trajectory
                                                                              Multiple choice learning: Learning to produce multiple
     prediction. In ECCV, 2022. 2
                                                                              structured outputs. In NeurIPS, 2012. 1, 2, 3
 [3] Inhwan Bae, Jin-Hwi Park, and Hae-Gon Jeon. Non-
                                                                         [18] Dirk Helbing, Illés Farkas, and Tamás Vicsek. Simulating
     probability sampling network for stochastic human trajectory
                                                                              dynamical features of escape panic. Nature, 407(6803):487–
     prediction. In CVPR, 2022. 5, 6
                                                                              490, 2000. 1
 [4] Inhwan Bae, Jean Oh, and Hae-Gon Jeon. EigenTrajectory:
                                                                         [19] Zhiyu Huang, Haochen Liu, and Chen Lv. GameFormer:
     Low-rank descriptors for multi-modal trajectory forecasting.
                                                                              Game-theoretic modeling and learning of transformer-based
     In ICCV, 2023. 6, 17
                                                                              interactive prediction and planning for autonomous driving.
 [5] Inhwan Bae, Young-Jae Park, and Hae-Gon Jeon. Singu-
                                                                              In ICCV, 2023. 2
     larTrajectory: Universal trajectory predictor using diffusion
     model. In CVPR, 2024. 6, 17                                         [20] Chiyu Max Jiang, Andre Cornman, Cheolho Park, Ben Sapp,
                                                                              Yin Zhou, and Dragomir Anguelov. MotionDiffuser: Con-
 [6] Federico Battiston, Enrico Amico, Alain Barrat, Gines-
                                                                              trollable multi-agent motion prediction using diffusion. In
     tra Bianconi, Guilherme Ferraz de Arruda, Benedetta
                                                                              CVPR, 2023. 2
     Franceschiello, Iacopo Iacopini, Sonia Kéfi, Vito La-
     tora, Yamir Moreno, Micah M. Murray, Tiago P. Peixoto,              [21] Seongju Lee, Junseok Lee, Yeonguk Yu, Taeri Kim, and Ky-
     Francesco Vaccarino, and Giovanni Petri. The physics                     oobin Lee. MART: Multiscale relational transformer net-
     of higher-order interactions in complex systems. Nature                  works for multi-agent trajectory prediction. In ECCV, 2024.
     Physics, 17(10):1093–1098, 2021. 1, 2                                    1, 2, 3, 5, 6, 12, 17, 18, 20
 [7] Yoshua Bengio, Nicholas Léonard, and Aaron Courville.              [22] Alon Lerner, Yiorgos Chrysanthou, and Dani Lischinski.
     Estimating or propagating gradients through stochastic                   Crowds by example. Computer Graphics Forum, 2007. 5,
     neurons for conditional computation.          arXiv preprint             16
     arXiv:1308.3432, 2013. 3                                            [23] Jiachen Li, Fan Yang, Masayoshi Tomizuka, and Chiho
 [8] Guillem Capellera, Antonio Rubio, Luis Ferraz, and Antonio               Choi. EvolveGraph: Multi-agent trajectory prediction with
     Agudo. Unified uncertainty-aware diffusion for multi-agent               dynamic relational reasoning. In NeurIPS, 2020. 1, 2
     trajectory modeling. In CVPR, 2025. 2                               [24] Jiachen Li, Chuanbo Hua, Jinkyoo Park, Hengbo Ma, Vic-
 [9] Ting Chen, Ruixiang Zhang, and Geoffrey Hinton. Analog                   toria Dax, and Mykel J. Kochenderfer. EvolveHypergraph:
     bits: Generating discrete data using diffusion models with               Group-aware dynamic relational reasoning for trajectory pre-
     self-conditioning. In ICLR, 2023. 2, 3                                   diction. arXiv preprint arXiv:2208.05470, 2022. 1, 2
[10] Iain D. Couzin, Jens Krause, Nigel R. Franks, and Simon A.          [25] Ke Li and Jitendra Malik. Implicit maximum likelihood es-
     Levin. Effective leadership and decision-making in animal                timation. arXiv preprint arXiv:1809.09087, 2018. 2
     groups on the move. Nature, 433(7025):513–516, 2005. 1              [26] Sixu Li, Yang Zhou, Xinyue Ye, Jiwan Jiang, and Meng
[11] Yifan Feng, Haoxuan You, Zizhao Zhang, Rongrong Ji, and                  Wang. Sequencing-enabled hierarchical cooperative CAV
     Yue Gao. Hypergraph neural networks. In AAAI, 2019. 2                    on-ramp merging control with enhanced stability and fea-
[12] Yuxiang Fu, Qi Yan, Lele Wang, Ke Li, and Renjie Liao.                   sibility. IEEE Transactions on Intelligent Vehicles, 10(1):
     MoFlow: One-step flow matching for human trajectory fore-                65–80, 2025. 1
     casting via implicit maximum likelihood estimation based            [27] Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maxi-
     distillation. In CVPR, pages 17282–17293, 2025. 1, 2, 3,                 milian Nickel, and Matt Le. Flow matching for generative
     5, 6, 14, 18, 20                                                         modeling. In ICLR, 2023. 2, 3
[13] Rui Gan, Pei Li, Keke Long, Bocheng An, Junwei You,                 [28] Haochen Liu, Li Chen, Yu Qiao, Chen Lv, and Hongyang
     Keshu Wu, and Bin Ran.            Planning safety trajecto-              Li. Reasoning multi-agent behavioral topology for interac-
     ries with dual-phase, physics-informed, and transportation               tive autonomous driving. In NeurIPS, 2024. 1, 2
     knowledge-driven large language models. arXiv preprint              [29] Xingchao Liu, Chengyue Gong, and Qiang Liu. Flow
     arXiv:2504.04562, 2025. 1                                                straight and fast: Learning to generate and transfer data with
[14] Rui Gan, Haotian Shi, Pei Li, Keshu Wu, Bocheng An, Jun-                 rectified flow. In ICLR, 2023. 2, 3
     wei You, Linheng Li, Junyi Ma, Chengyuan Ma, and Bin                [30] Po-Chien Luan, Wuyang Li, Yang Gao, and Alexandre
     Ran. Goal-based neural physics vehicle trajectory predic-                Alahi. Social-Mamba: Socially-aware trajectory forecasting
     tion model. Transportation Research Part C: Emerging Tech-               with state-space models. In ECCV, 2026. 5, 6, 17, 18, 20
     nologies, 179:105283, 2025. 1                                       [31] Weibo Mao, Chenxin Xu, Qi Zhu, Siheng Chen, and Yan-
[15] Tianpei Gu, Guangyi Chen, Junlong Li, Chunze Lin, Yong-                  feng Wang. Leapfrog diffusion model for stochastic trajec-
     ming Rao, Jie Zhou, and Jiwen Lu. Stochastic trajectory pre-             tory prediction. In CVPR, 2023. 1, 2, 5, 6, 17, 18, 20


                                                                     9
[32] Máté Nagy, Zsuzsa Ákos, Dora Biro, and Tamás Vicsek. Hi-          [47] Chenxin Xu, Yuxi Wei, Bohan Tang, Sheng Yin, Ya Zhang,
     erarchical group dynamics in pigeon flocks. Nature, 464                    Siheng Chen, and Yanfeng Wang. Dynamic-group-aware
     (7290):890–893, 2010. 1                                                    networks for multi-agent trajectory prediction with relational
[33] Jiquan Ngiam, Benjamin Caine, Vijay Vasudevan, Zheng-                      reasoning. Neural Networks, 170:564–577, 2024. 1, 2, 5, 6
     dong Zhang, Hao-Tien Lewis Chiang, Jeffrey Ling, Rebecca              [48] Yi Xu and Yun Fu. Sports-Traj: A unified trajectory gener-
     Roelofs, Alex Bewley, Chenxi Liu, Ashish Venugopal, David                  ation model for multi-agent movement in sports. In ICLR,
     Weiss, Ben Sapp, Zhifeng Chen, and Jonathon Shlens. Scene                  2025. 5, 14
     Transformer: A unified architecture for predicting future tra-        [49] Yihong Xu, Victor Letzelter, Mickaël Chen, Éloi Zablocki,
     jectories of multiple agents. In ICLR, 2022. 1, 2                          and Matthieu Cord. Annealed winner-takes-all for motion
[34] Stefano Pellegrini, Andreas Ess, Konrad Schindler, and Luc                 forecasting. In ICRA, 2025. 2
     Van Gool. You’ll never walk alone: Modeling social behav-             [50] Qi Yan, Brian Zhang, Yutong Zhang, Daniel Yang, Joshua
     ior for multi-target tracking. In ICCV, 2009. 5, 16                        White, Di Chen, Jiachao Liu, Langechuan Liu, Binnan
[35] Alexandre Robicquet, Amir Sadeghian, Alexandre Alahi,                      Zhuang, Shaoshuai Shi, and Renjie Liao. TrajFlow: Multi-
     and Silvio Savarese. Learning social etiquette: Human tra-                 modal motion prediction via flow matching. In IROS, 2025.
     jectory understanding in crowded scenes. In ECCV, 2016. 5,                 2
     16                                                                    [51] Junwei You, Rui Gan, Weizhe Tang, Zilin Huang, Jiaxi Liu,
[36] Tim Salzmann, Boris Ivanovic, Punarjay Chakravarty, and                    Zhuoyu Jiang, Haotian Shi, Keshu Wu, Keke Long, Sicheng
     Marco Pavone. Trajectron++: Dynamically-feasible trajec-                   Fu, Sikai Chen, and Bin Ran. FollowGen: A scaled noise
     tory forecasting with heterogeneous data. In ECCV, 2020.                   conditional diffusion model for car-following trajectory pre-
     2                                                                          diction. Communications in Transportation Research, 5:
                                                                                100215, 2025. 2
[37] Atom Scott, Ikuma Uchida, Masaki Onishi, Yoshinari
     Kameda, Kazuhiro Fukui, and Keisuke Fujii. SoccerTrack:               [52] Yuanzhao Zhang, Maxime Lucas, and Federico Battiston.
     A dataset and tracking algorithm for soccer with fish-eye and              Higher-order interactions shape collective dynamics differ-
     drone videos. In CVPR Workshops, 2022. 5, 16                               ently in hypergraphs and simplicial complexes. Nature Com-
                                                                                munications, 14:1605, 2023. 1, 2
[38] Liushuai Shi, Le Wang, Sanping Zhou, and Gang Hua. Tra-
                                                                           [53] Dengyong Zhou, Jiayuan Huang, and Bernhard Schölkopf.
     jectory unified transformer for pedestrian trajectory predic-
                                                                                Learning with hypergraphs: Clustering, classification, and
     tion. In ICCV, 2023. 5, 6, 16, 17
                                                                                embedding. In NeurIPS, 2006. 2
[39] Shaoshuai Shi, Li Jiang, Dengxin Dai, and Bernt Schiele.
     Motion transformer with global intention localization and lo-
     cal movement refinement. In NeurIPS, 2022. 1, 2
[40] Qiao Sun, Xin Huang, Junru Gu, Brian C. Williams, and
     Hang Zhao. M2I: From factored marginal trajectory predic-
     tion to interactive prediction. In CVPR, 2022. 2
[41] Erica Weng, Hana Hoshino, Deva Ramanan, and Kris Ki-
     tani. Joint metrics matter: A better standard for trajectory
     forecasting. In ICCV, 2023. 1, 2, 5
[42] Keshu Wu, Zihao Li, Sixu Li, Xinyue Ye, Dominique Lord,
     and Yang Zhou. AI2-Active Safety: AI-enabled interaction-
     aware active safety analysis with vehicle dynamics. arXiv
     preprint arXiv:2505.00322, 2025. 1
[43] Keshu Wu, Yang Zhou, Haotian Shi, Dominique Lord, Bin
     Ran, and Xinyue Ye. Hypergraph-based motion generation
     with multi-modal interaction relational reasoning. Trans-
     portation Research Part C: Emerging Technologies, 180:
     105349, 2025. 1, 2, 3
[44] Chenxin Xu, Maosen Li, Zhenyang Ni, Ya Zhang, and Si-
     heng Chen. GroupNet: Multiscale hypergraph neural net-
     works for trajectory prediction with relational reasoning. In
     CVPR, 2022. 1, 2, 3, 5, 6, 17, 18, 20
[45] Chenxin Xu, Weibo Mao, Wenjun Zhang, and Siheng Chen.
     Remember intentions: Retrospective-memory-based trajec-
     tory prediction. In CVPR, 2022. 5, 6
[46] Chenxin Xu, Robby T. Tan, Yuhong Tan, Siheng Chen,
     Yu Guang Wang, Xinchao Wang, and Yanfeng Wang. Eq-
     Motion: Equivariant multi-agent motion prediction with in-
     variant interaction reasoning. In CVPR, 2023. 2


                                                                      10
                                                         Appendix
Overview. This appendix completes the main text with the                                           Table 8. Notation.
details of the model and the experiments and with the results
left out for space. Each part below names the sections of the         Symbol               Meaning
main text that it extends.                                            N ; i, j             number of agents; agent indices
                                                                      K; k                 number of hypotheses; hypothesis index
• A. Model details (Sec. 3): the notation (Tab. 8), the layers        K′                   number of hypotheses kept (Sec. C.5)
                                                                      Tp , Tf ; τ          observed and future frames; frame index
  of the encoder and the decoder (Fig. 5), the flow param-            E; e                 number of hyperedges per segment; hyperedge
  eterization and the losses, and the training and sampling           S; s                 set of group sizes; group size
  algorithms (Algorithms 1 and 2, Fig. 6).                            M; m                 number of horizon segments; segment index
                                                                      B; b                 number of decoder blocks; block index
• B. Experimental setup (Secs. 4.1–4.3): the datasets                 L; D                 number of layers of each encoder transformer; hidden
  (Tab. 9, Fig. 7), the joint metrics G3, Team, and Scene,                                 channels
  the training settings (Tab. 10), and the baselines.                 t; ∆t                flow time; Euler step size
                                                                      C; ci,τ              context, N × Tp × 6; its features of agent i at frame τ
• C. Additional quantitative results (Secs. 4.4, 4.6, and
                                                                      Y , Y 0, Y t         true future, source sample, and path point, N × 2Tf
  4.8): the error over the horizon (Figs. 8 and 9, Tab. 11),                               per hypothesis
  the significance of the gains (Tab. 12), joint accuracy on          S, Ŷ , ζ            predicted endpoints, self-conditioning estimate, logits
  ETH-UCY (Tab. 13), the ablation on NFL and soccer and,              Dθ ; dk,i ; G        decoder; error of hypothesis k for agent i; groups of a
  on NBA, without the endpoint and Lgrp (Tabs. 14 and 15,                                  joint metric
                                                                      xi , ẋi             position and velocity of agent i at the last observed
  Fig. 10), and the number and diversity of the hypotheses                                 frame
  (Fig. 11, Tab. 16).                                                 ui,τ , ρi            frame embedding; role embedding
                                                                                     (s)
• D. Computational cost: the training and sampling time               n0i , npair
                                                                             i    , ni     agent features after the embedding, the pairwise, and
  of all models on the three sports (Tab. 17), their accu-                                 the group transformer of size s
                                                                      rij , he , h̄i       pair relation, hyperedge feature, mean feature of the hy-
  racy against cost on NBA (Fig. 12), and the growth of the                                peredges of agent i
  sampling cost with the numbers of agents and hypotheses             ℓij ; dh             attention logit; channels per head
  (Fig. 13).                                                          F, Γ                 encoder agent features and group tokens
• E. Flow steps and hypothesis groups (Sec. 4.7): the                 H (s) , Hkb,m        encoder incidence of size s; groups of hypothesis k in
                                                                                           block b and segment m
  states, endpoints, and groups of the hypotheses over the                m
                                                                      α, δk,ij             affinity; mean distance of agents i, j in the estimated
  flow steps (Figs. 14 and 15), and statistics of the groups                               future
  (Tab. 18).                                                          z̄i , ḡk,i          centered unit projections of the encoder and decoder
                                                                                           builders
• F. Additional qualitative results (Sec. 4.5): the selection           (s)         (s)
                                                                      αj , ᾱj             s-th largest affinity of agent j; cut between the mem-
  rules, the best joint hypothesis of every model on NFL,                                  bers and the rest
  soccer, and ETH-UCY (Figs. 16 to 18) with failure cases             H̃, σij
                                                                              (s)
                                                                                           straight-through incidence; soft incidence
  against MoFlow (Fig. 19), the hypothesis groups (Figs. 20                b,m
                                                                      G, γk,e              decoder tokens; hypothesis group tokens
  to 22), and all 20 futures of two agents (Figs. 23 to 27).          Uk,i , cin (t)       embedding of the path point (and estimate); input scale
                                                                                           of the path point
                                                                      ωk , νi , ϕt , ψm    embeddings of hypothesis, agent, flow time, and seg-
                                                                                           ment
                                                                      κ; w, β              straight-through temperature; weight of the future term,
A. Model Details                                                                           its parameter
                                                                      µb , ηb              scale and shift of the time modulation in block b
                                                                      Ỹ ; σd              normalized future; standard deviation of the data
This section gives the equations of every module of Fig. 2            ymin , ymax          bounds of the training futures
as implemented in our code, and Tab. 8 lists the symbols of           pdrop (t); ki∗       drop probability of the path-point embedding; winner
                                                                                           of agent i
the main text and the appendix. Linear maps W include
                                                                      ek , ϵk,e            group of hypothesis k at hyperedge index e; its mean
a bias, FFN(x) = W2 ReLU(W1 x) is a two-layer net-                                         error
work, PE is a sinusoidal encoding, σ is the sigmoid, and              λq , J               weight of Lgrp at epoch q; number of epochs
sg[·] stops the gradient. Every attention or feed-forward
sublayer f is followed by a residual connection and layer
normalization (post-norm), x ← LN(x + f (x)), and TF
is a transformer layer: a multi-head self-attention sublayer
and a feed-forward sublayer with 4D hidden channels. At-              A.1. Scene Hypergraph Encoder
tention layers have 8 heads of dh = D/8 channels, with
D = 128; the equations show one head, whose outputs are               Agent Embedding. Frame τ of agent i holds the 6 features
concatenated over the heads and projected linearly.                   ci,τ of the context C (Sec. 3.1). They are embedded with


                                                                 11
the frame index and flattened over the Tp frames,                         of agents, the hyperedge holds all of them. Every agent an-
                                                                        chors one hyperedge of every size, so E = N |S| (33 on
             ui,τ = Wt Wc ci,τ ; PE(τ ) ,                                 NBA, 69 on NFL and soccer); as all sizes rank the same
                                                              (14)
              n0i = Wn ui,1 ; . . . ; ui,Tp + ρi ,                        affinities, the hyperedges of one anchor are nested.
                                          
                                                                          Group Interaction Transformers. The transformer of size
where ρi is the learned embedding of the role of agent i                  s embeds every hyperedge e from its members,
(team one, team two, or ball), used on NBA only. The ve-
                                                                                                          N
locity in the relations of Eq. (5) is the last observed displace-                                      1 X
                                                                                                                     (s)
                                                                                                                            
ment per frame, ẋi = xi,Tp − xi,Tp −1 .                                                he = FFNh                  H̃i,e n0i .           (19)
                                                                                                         |e| i=1
Pairwise Interaction Transformer. Starting from n0 and
the relations rij of Eq. (5), each of the L layers lets agent i           In each of its L layers, every agent adds the mean feature
attend to every agent j through their relation [21]:                            P      (s)    P     (s)
                                                                          h̄i = e H̃i,e he / e H̃i,e of its hyperedges to its query,
                               ⊤                                        key, and value [21]:
             Wq ni + Wqr rij        Wk nj + Wkr rij
     ℓij =                     √                          ,                                              ⊤                      
                                   dh                                                  Wq ni + Wqh h̄i        Wk nj + Wkh h̄j
                  N                                           (15)             ℓij =                     √                           ,
                 X                                                                                         dh
     ni ← LN ni +   softmaxj (ℓij ) vij ,                                                    N                                           (20)
                                                                                            X                   
                        j=1
                                                                                ni ← LN ni +   softmaxj (ℓij ) vj ,
with the value vij = Wv nj + Wvr rij , followed by ni ←                                          j=1

LN(ni + FFN(ni )). The relations are then updated from
                                                                          with the value vj = Wv nj + Wvh h̄j , followed by the feed-
both directions of the pair and both agents,
                                                                          forward sublayer. Every hyperedge is then updated from the
                                                                          mean of its members,
                                                
      rij ← LN rij + FFN([rij ; rji ; nj ; ni ]) ,
                                                   (16)
      rij ← LN rij + FFN(rij ) .                                                            h         N
                                                                                                    1 X (s) i
                                                                             he ← LN he + FFN he ;        H̃ ni ,                        (21)
                                                                                                   |e| i=1 i,e
After L layers, the agent features are npair
                                          i  . All feed-
forward networks of the encoder have 2D hidden channels,
                                                                          followed by he ← LN(he + FFN(he )). Through the
and the encoder uses no dropout on the team sports.
                                                                          straight-through incidence in Eqs. (19) to (21), the forecast-
Hyperedge Builder. The builder projects the agent em-
                                                                          ing loss trains the builder. Each size runs its own L layers
beddings, removes their mean over the agents of the scene,                                                           (s)
and normalizes them to unit length:                                       from n0 , and the final agent features ni and hyperedge
                                                                          features he of all sizes are fused into F and Γ (Sec. 3.3.1).
                                         zi − ⟨z⟩
             zi = Wz n0i ,      z̄i =               ,                     A.2. Hypothesis-Conditioned Decoder
                                        ∥zi − ⟨z⟩∥2           (17)
            αij = z̄i⊤ z̄j ,                                              Fig. 5 shows where the three inputs of one decoder evalua-
                                                                          tion enter: the path point Y t , the estimate Ŷ , and the flow
where ⟨z⟩ = N1 j zj and Wz is initialized to the identity.
                 P                                                        time t. The path point and the estimate enter the tokens,
The centering removes the component that all embeddings                   and the estimate also sets the future term of the groups. The
share, which would otherwise give every pair a high affinity.             flow time scales the path point, conditions the tokens of ev-
As αjj = 1 is the largest affinity of agent j, every agent                ery block, weights the future term, and turns the endpoint
belongs to the hyperedges it anchors. With the s-th largest               into a velocity.
          (s)                              (s)
affinity αj of agent j and the midpoint ᾱj = 21 (αj +
                                                       (s)                Flow Time and Path Point. The flow time is embedded as
 (s+1)                                                                    ϕt = FFNt (PE(1000 t)). The embedding of the path point
αj     ) between the last member and the first non-member,                mixes the hypotheses and the agents with two transformer
the incidence of size s is                                                layers of 4 heads,
           (s)             (s)    (s)      (s) 
         H̃i,j = 1 αij ≥ αj + σij − sg σij ,                                   Uk,i = MLPU cin (t) Yk,i  t
                                                                                                            
                                                                                                              + ωk + ν i ,
           (s)               (s)                     (18)                                                                           (22)
          σij = σ (αij − ᾱj )/κ ,                                                         U
                                                                                U:,i ← TFK (U:,i ),        Uk,: ← TFU N (Uk,: ),

with κ = 0.1. Its value is the hard incidence H (s) of                    where MLPU maps 2Tf → D → D → D with ReLU,
Sec. 3.3.1, and its gradient is that of the soft incidence: at a          cin is the input scale of Eq. (29), TFUK attends over the K
               (s)           (s)       (s)
fixed cut, ∂ H̃i,j /∂αij = σij (1 − σij )/κ, which is largest             hypotheses of agent i, and TFU  N   over the N agents of hy-
for the agents closest to the cut. If s exceeds the number                pothesis k. In training, the embedding of a scene is set to


                                                                     12
                                                               one evaluation of the data predictor Dθ, at every flow step

                                           F agent features                        Decoder block ×B                                                                    Γ encoder group tokens

            Path-Point                       Query                 Time            Hypothesis                  Hypothesis Groups                                 Agent                  Heads
           Embedding                         Tokens              Modulation         Attention                                                                   Attention
                                                                                    k=1                                                     s=2s=3
                                                                   ⊙     +                                        −t w         =
                                                                                      K
      cin(t) Ykt            Uk           F Uk ϕt Gk(0)           Gk 1+μb ηb               G:,i          ḡkḡ⊤k          δkm       αkb, m     Hkb, m      Gk       Γ        γkb, m       Sk, ζk
      path point embedding                             query         scale shift     tokens of        similarity distance affinity           groups       agent encoder hypothesis    endpoints,
                                                      tokens                          agent i                                                            tokens groups groups           logits
            + MLPsc(Ŷ k)                                                                              the s most affine agents per anchor



Ykt
path point
Ŷk                                                                                                                                         in sampling, Sk becomes Ŷ k of the next step;
estimate                                                                                                                                                           the first step has none
t
flow time
             cin(t)              pdrop(t), training                                                        weight t w (w = 1)
                      7.7
              1

             0              1    0           1                                                             0               1



Figure 5. Where the inputs of one decoder evaluation enter Dθ (Sec. A.2). Top: its stages and their symbols. Lanes: the path point Y t , the
flow time t, and the estimate Ŷk (dashed; absent at the first step), each linked to where it enters. Charts: the schedules cin (t), pdrop (t), and
t w. Glyphs are schematic.


zero with probability pdrop (t) = σ(20(t − 12 )), which drops                                         where ⟨gk ⟩ averages over the agents of hypothesis k, and
                                                                                                              1
half of the scenes at t = 0.5 and over 99% above t = 0.75.                                            w = 10    softplus(β), with a learned β initialized so that
                                                                                                                                   m
Late in the path, the decoder thus learns to predict the end-                                         w = 0.1. The distance δk,ij      is measured between abso-
                                                                                                                                     m
point from the context and the estimate. Self-conditioning                                            lute positions in meters; as δk,jj  = 0, every agent stays in
then adds the embedded estimate,                                                                      the hyperedges it anchors. Equation (18) with this affinity
                                                                                                      gives the incidence H̃kb,m , and the group tokens pool their
                            Uk,i ← Uk,i + MLPsc (Ŷk,i ),                             (23)            members,
                                                                                                                                  P b,m
where MLPsc maps 2Tf → D → D with ReLU; without                                                                            
                                                                                                                                    i H̃k,i,e Gk,i
                                                                                                                                                   
                                                                                                                 b,m            b
                                                     (0)
an estimate, nothing is added. The query tokens Gk,i fol-                                                       γk,e = LN Wh P b,m                   + ψm ,    (26)
                                                                                                                                       i H̃k,i,e
low Sec. 3.3.2, where MLP1 (3D → D → D) and MLP2
(D → D → D) have a layer normalization and a ReLU                                                     with the segment embedding ψm initialized to zero. With-
between their two layers, and ωk and νi are the embeddings                                            out an estimate (at the first flow step and in the training
of Eq. (22).                                                                                          batches without self-conditioning), the future term is ab-
Decoder Block. Block b updates the tokens G = G(b−1) in                                               sent, and one set of E groups without segment embed-
four steps. First, the flow time modulates every token,                                               ding replaces the M segment sets. Fourth, the agents
                                                                                                      of hypothesis k attend to the N + (M + 1)E tokens
                            Gk,i ← (1 + µb ) ⊙ Gk,i + ηb ,
                                                                                      (24)            Xk = [Gk,: ; Γ; γkb,1 ; γkb,2 ] in the transformer layer TFbN
                      [µb ; ηb ] = Wtb SiLU(ϕt ),                                                     (AgentAttnb in Eq. (10)). The attention of agent i normal-
                                                                                                      izes over the agent and group tokens together,
with Wtb initialized to zero, so every block starts from the
identity. Second, the K hypotheses of every agent attend                                                                                                (W G )⊤ W x 
                                                                                                                                                           q k,i  k
                                                                                                                          X
                                                                                                          ok,i =                    softmaxx                 √         Wv x,                 (27)
to each other, G:,i ← TFbK (G:,i ). Third, every hypothesis                                                                                                    dh
                                                                                                                         x∈Xk
forms its groups with the builder of block b applied to its
tokens, with the affinity of Eq. (7):                                                                 and only the N agent outputs are kept. All decoder layers
                                                                                                      use dropout 0.1.
                                                            gk,i − ⟨gk ⟩
        gk,i = Wzb Gk,i ,                        ḡk,i =                   ,                          Output Heads. The endpoint and the logits read the to-
                                                           ∥gk,i − ⟨gk ⟩∥2            (25)            kens G(B) of the last block (Eq. (11)). MLPreg maps
       b,m      ⊤                m
      αk,ij = ḡk,i ḡk,j − t w δk,ij ,                                                               D → 128 → 256 → 2Tf , MLPcls maps D → 128 →


                                                                                                 13
128 → 1, and MLPgrp maps D → D → 2Tf , all with                       Algorithm 1 One training step of H2 Flow.
ReLU. The output layer of MLPgrp is initialized to zero, so
                                                                      Require: context C, normalized future Ỹ (Eq. (28)), epoch q
training starts from the per-agent endpoint. In the group-             1: (F, Γ) ← Encθ (C)
factorized endpoint (Eq. (11)), the denominator counts the             2: t ∼ LogitNormal(−0.5, 1.5), Y 0 ∼ N (0, I)
groups that contain agent i, at least the M |S| it anchors,            3: Ykt ← (1 − t) Y 0 + t Ỹ for k = 1, . . . , K ▷ noise shared by
and the straight-through incidence carries the gradient of                the hypotheses
the endpoint error to the builder of the last block.                   4: Ŷ ← ∅
                                                                       5: if u < 21 with u ∼ U(0, 1) then              ▷ self-conditioning
A.3. Flow Parameterization and Losses                                  6:     Ŷ ← sg S with (S, ·, ·) = Decθ (Y t , t, ∅; F, Γ)
                                                                                       

                                                                       7: end if
Coordinates. The network works in normalized coordi-                                                                          b,m
                                                                       8: (S, ζ, H) ← Decθ (Y t , t, Ŷ ; F, Γ) ▷ groups Hk in every
nates, in which every coordinate of the future offsets lies
                                                                          block
in [−1, 1]:                                                            9: dk,i ← error of Sk,i , ki∗ ← arg mink dk,i
                        Y − ymin                                      10: L ← Tf Lagent + λq Lgrp + Lcls                        ▷ Eq. (32)
                Ỹ = 2               − 1,             (28)
                       ymax − ymin                                    11: update θ with ∇θ L

with the smallest and largest coordinate ymin and ymax of
the training futures. The noise, the path, the endpoints S,
                                                                      which scales dk,i by Tf there, so the loss of a batch B of
and the estimate Ŷ live in these coordinates, whereas the
                                             m                        scenes is
errors dk,i of all losses and the distances δk,ij are computed
in meters after inverting Eq. (28).                                              1 Xh                                i
                                                                          L=             Tf Lagent + λq Lgrp + Lcls .       (32)
Input Scale and Flow Time. The path point enters the de-                        |B|
                                                                                       B
coder scaled to unit variance,
                                                                      This scaling leaves the winners unchanged and weights the
                                           −1/2
             cin (t) = σd2 t2 + (1 − t)2           ,     (29)         regression terms by Tf (20 on the team sports, 12 on ETH-
                                                                      UCY and SDD) relative to Lcls . For self-conditioning, a
the inverse standard deviation of Y t = (1 − t)Y 0 + tỸ              batch first estimates Ŷ = sg[S] with probability 12 , from the
for unit-variance noise and data of standard deviation σd ,           same t and Y t and without an estimate; the other batches
with σd = 0.13 (0.0663 on SDD). Dθ outputs the endpoint               use none. We optimize with AdamW, with a learning rate
directly, and the losses carry no weight over t. Training             that rises linearly over the first 5% of the iterations and then
draws t = σ(u) with u ∼ N (−0.5, 1.52 ), the logit-normal             decays to 10−6 along a cosine, and clip the gradients to
density                                                               norm 1.

                1             (logit t + 0.5)2                      A.4. Training and Sampling Algorithms
 p(t) =      √            exp −                   , (30)
          1.5 2π t(1 − t)          2 · 1.52                           Algorithms 1 and 2 give one training step and the sampling
                                                                      of K hypotheses (Secs. 3.4 and 3.5), and Fig. 6 illustrates
whose median σ(−0.5) = 0.38 favors the noisier half of                both. In training, Y t is a point of the linear path, and the
the path. Sampling takes 10 Euler steps of equal size, at             estimate comes from a first pass at the same t and Y t , so
tn = n/10 for n = 0, . . . , 9.                                       the decoder learns to use an estimate without unrolling the
Losses. With the winner ki∗ = arg mink dk,i of agent i, the           sampler. In sampling, Y t is the state of the Euler solver
per-agent losses of Sec. 3.2 are                                      and the estimate is the endpoint of the previous step; each
                                                                      step moves the state ∆t/(1 − t) of the way toward the new
                     1 X
                         N                                            endpoint, so the last step lands on it.
          Lagent =        dk∗ ,i ,
                     N i=1 i
                                                         (31)         B. Experimental Setup
                          N
                        1 X        exp ζki∗ ,i                        This section completes the setup of Secs. 4.1–4.3.
             Lcls = −         log PK            .
                        N i=1      k=1 exp ζk,i
                                                                      B.1. Datasets
Lgrp (Eq. (13)) uses the hard incidence of the last block             Tab. 9 summarizes the five datasets, and Fig. 7 shows one
                                           B,m
with the gradient stopped, Hk,:,e = sg[Hk,:,e  ], over its            test scene of each. Over the future, NFL players move about
M E hyperedge indices (E in the batches without an es-                twice as far as NBA players, and soccer players in between.
timate). It scores the groups of both segments by the er-             NBA SportVU tracking uses the split of MoFlow [12].
ror over the whole horizon. The implementation sums the               NFL uses the Next Gen Stats tracking of the 2017 season
displacements over the Tf frames in the regression terms,             released with Sports-Traj [48]. Every play with 11 players


                                                                 14
 (a) Sampling: one decoder evaluation per Euler step (schematic, one hypothesis)
      Encoder: F, Γ
      once per scene                                            Ŷ = S (1) estimate                                                                                  ̂      (9)
                                                                                                                                                              ⋯ Y=S               estimate

  Y 0 noise                                                                      Y 0.1 state                                                                             Y 0.9 state                                                                           Y 1 = S (10)
                                                                Euler
                       Dθ                                                                               Dθ                                                                                      Dθ
                                                                    +                                                                                  +      ⋯                                                                                    +
                       t=0                                                                             t = 0.1                                                                                t = 0.9
                                          S (1)                                                                                          S (2)                                                                         S (10)                                   forecast
                                      endpoints                                                                                      endpoints                                                                 endpoints
                          Δt/(1 − t) = 1/10                                                                       Δt/(1 − t) = 1/9                                                                   Δt/(1 − t) = 1
                    δk2           HkB, 2                                                              δk2                HkB, 2                                                               δk2          HkB, 2

                    none

                 distance    groups                                                                 distance                     groups                                                   distance          groups
              no future term                                                                         × 0.1 w                                                                               × 0.9 w

 (b) Training: one flow time per scene (schematic)                                                                                                                                  (c) Velocity at t = 0.8 (schematic)
                                                                half of the batches: Ŷ = ∅                                                                                         v = (S − Y t)/(1 − t)                          Y t + Δt = Y t + Δt v
                             Linear path                                            Dθ                                   Lagent, Lcls                      λq Lgrp

   future Y                                                                     no gradient
                                                                                      Ŷ = sg[S]                        k

                                                                                    Dθ              S, ζ, H
                          Y t = (1 − t) Y 0 + t Y                                                                            dk, i error             εk, e group error
  noise Y 0                                                                       Y t, t, Ŷ                                 per agent               per hyperedge
                       path point at t = 0.38
  flow time t            (the median of t)
                                                                        other half: Ŷ = ∅                                       ringed: the minimum over k

  0           1


Figure 6. The hypothesis-conditioned decoder in sampling and training. Schematic, on a toy scene: five agents, four frames, K = 4; a
future is drawn as its x and y displacements. (a) Sampling (Algorithm 2), steps 1, 2, and 10: the state moves ∆t/(1 − t) of the way toward
the predicted endpoints S (n) , which become the next estimate Ŷ ; below, the distances δk2 and groups HkB,2 formed from it. (b) Training
(Algorithm 1): the flow-time density (dotted: median); in half of the batches, a first pass without gradients gives the estimate; matrices:
errors dk,i per agent and ϵk,e per hyperedge (ring: regressed hypothesis). (c) One coordinate pair of (a) (agent 3, frame 2): its states, the
field v of its endpoint S (9) at t = 0.8, and the Euler step, which covers half of the remaining way.

NBA 5 + 5 players and the ball · 2 s → 4 s                                              NFL 11 + 11 players and the ball · 2 s → 4 s                                              Soccer 11 + 11 players and the ball · 2 s → 4 s
                                                                    3                                                                                                                                                              4
                                                                                                                                                                                                                                                       5
                                                                                                                                                                                                                                                           3
                                                                5
                                                                                                                                                                                                                   2                           911
                                                    1
                                                                                                                                                                                                                                                 4                    11
                                                        4                                                                                                                                                              5                                   10
                                                                                                                                                                                          1
                                                                                                                  34                 9                                                                                                 6
                                                                                                              6              8                   3                                                                         8                           3
                                                                                                          7                              6                                                                                                 1
                                                                                                                   7                                                                                                       2
                                                                        2                                         10 1                           4
                                              1
                                                                                                5           111        8                                                                                       9
                                                                            2                                        10                                                                                 8                                      7
                                                            3                                  29                                                                                                                                          6
                                          4                                                                                      5                                                                            10
                                                                                                                       112
                                                                                                                                                                                                               7
  test scene 213                                                                          test scene 36                                                                            test scene 299
                                                            5


ETH-UCY Zara1, 8 pedestrians · 3.2 s → 4.8 s                                            SDD Hyang, 1 + 5 agents (turned 90°) · 3.2 s → 4.8 s
                                                                                                                                                                                     Tracks
                                                                                                                                                                                                    now                             end node: the
                                                                                                                                                                                                                               7    player number
                                                                                                                                                                                        observed          true future               within its team
                                                                                                                                                                                                     one bead per step
                                                                                                                                                                                     Team sports            Pedestrians
                                                                                                                                                                                           team A                          ETH-UCY, one color each
                                                                                                                                                                                           team B                          SDD evaluated agent
                                                                                                                                                                                           ball                            SDD neighbors
                                                                        2m                                                                                    2 m (58 px)
  test sequence 2                                                                         test sample 921                                                                                  ball carrier



Figure 7. One test scene of each dataset; panel titles give the agents and the horizon. ETH-UCY and SDD lie on their camera frames (SDD
in pixels, turned by 90◦ ). Scenes: on the team sports, the one whose players move farthest among the first 500 test scenes; on Zara1 and
SDD, the first with eight pedestrians and with five neighbors.




                                                                                                                                         15
Algorithm 2 Sampling K hypotheses with n Euler steps.                               Table 10. Settings of H2 Flow on the team sports.
Require: context C, number of steps n
                                                                                                                   NBA            NFL           Soccer
 1: (F, Γ) ← Encθ (C)                              ▷ once per scene
 2: Y 0 ∼ N (0, I), Yk0 ← Y 0 for all k, Ŷ ← ∅, ∆t ← 1/n                  Agents N                                  11             23             23
                                                                           Observed / future frames               10 / 20        10 / 20        10 / 20
 3: for t = 0, ∆t, . . . , 1 − ∆t do                                       Hidden dimension D, heads              128, 8         128, 8         128, 8
 4:     (S, ζ, H) ← Decθ (Y t , t, Ŷ ; F, Γ) ▷ groups from tokens         Encoder layers L, decoder blocks B       4, 4           4, 4           4, 4
    and Ŷ                                                                 Group sizes S, segments M            {2, 3, 5}, 2   {2, 3, 5}, 2   {2, 3, 5}, 2
 5:     Ykt+∆t ← Ykt + ∆t (Sk − Ykt )/(1 − t) for all k                    Hyperedges per segment E                  33             69            69
                                                                           Temperature κ                            0.1            0.1            0.1
 6:     Ŷ ← S                                                             Hypotheses K, Euler steps              20, 10         20, 10         20, 10
 7: end for                                                                Learning rate, weight decay          10−3 , 0.05    10−3 , 0.05    10−3 , 0.05
 8: map S back to meters (Eq. (28))                                        Batch size (scenes)                      192            96              96
 9: return trajectories xi + Sk,i and scores softmaxk (ζ:,i )              Epochs J                                 100            100             10
                                                                           Initial weight λ0                       0.25           0.25           0.25

Table 9. Datasets: agents per scene (ETH-UCY: mean and maxi-
mum per test sequence; SDD: ego + neighbors), training and test            dataset. On Zara2 and Univ, the frame is the per-pixel me-
scenes (ETH-UCY: trajectories; SDD: samples), and mean dis-                dian of the recording, which removes the walking pedes-
placement of an agent over the future (4.0s; ETH-UCY and SDD:              trians. SDD is drawn in pixels on the reference frame of
4.8s).
                                                                           its scene from OpenTraj. The soccer pitch is drawn as
                                                                           105×68m centered in the camera frame, since the data gives
       Dataset         Agents           Train   Test    Motion
                                                                           no pitch markings.
       NBA          11 (10 + ball)      32,500 12,500 5.8m
       NFL          23 (22 + ball)      23,127 3,548 11.2m                 B.2. Evaluation Protocol
       Soccer       23 (22 + ball)      32,225 684    6.7m
       ETH            2.6 (max 5)       29,809 181      4.8m               With the error dk,i of hypothesis k for agent i (Sec. 3.1) and
       Hotel          3.5 (max 8)       29,152 1,053    2.1m               a set G of groups of agents, the group-level metrics match
       Univ         25.7 (max 57)        9,231 24,334   2.5m               every group to its best hypothesis:
       Zara1         3.7 (max 14)       28,010 2,253    4.6m
       Zara2         6.3 (max 14)       25,507 5,833    2.5m                                                1 X     1 X
                                                                                     G-minK ADE =               min        dk,i .                   (33)
       SDD       1 + 1.0 (max 1 + 10)   8,985   2,829   127px                                              |G|   k |g|
                                                                                                                       i∈g
                                                                                                                g∈G

                                                                           FDE is defined likewise with the error at the last frame, and
per team and the ball in all its frames is resampled from 10               minK ADE is the case of single-agent groups. The three
to 5Hz and converted from yards to meters. It is cut into                  joint metrics differ in their groups: G3 pairs every agent,
windows of 2s observed and 4s future that start every 1s for               the ball included, with its two nearest agents at the last ob-
training and every 2s for testing, with training and test plays            served frame; Team takes the players of each team, so the
from different games (73 and 18).                                          ball counts only in G3 and Scene; Scene puts all agents in
Soccer uses the top-view recordings of one match of Soc-                   one group. The released evaluation code of MoFlow selects
cerTrack [37] (60 clips of 30s at 30fps). The center of each               one hypothesis index per batch of 1,000 scenes for its joint
bounding box in the 4K drone frame is converted to meters                  metrics, so we evaluate the 20 hypotheses of all models with
with the pitch width (68m over 2,160 pixels) and resampled                 the per-scene definition above.
to 5Hz. Windows of 6s start every 0.2s for training and
every 0.4s for testing, without crossing a clip (48 and 12                 B.3. Training Settings
clips). On NFL and soccer, windows with a tracking glitch                  Team Sports. Tab. 10 lists the settings on the three sports.
(a player step faster than 12m/s or a ball step faster than                On NFL and soccer, MoFlow and H2 Flow use batches of 96
40m/s) are dropped, and the agents are ordered by team,                    scenes. On soccer, both overfit after 2–3 epochs, so both are
with the ball last.                                                        trained for 10 epochs and evaluated after every epoch.
ETH-UCY [22, 34] uses the leave-one-out split of Social-                   Pedestrian Benchmarks. On ETH-UCY and SDD, we use
GAN [16]. A sequence holds all pedestrians present in the                  a learning rate of 10−4 , a weight decay of 0.01, 32 or 48
same 20 frames at 2.5Hz, so the test sequences of Univ hold                agents per batch, and per-agent rotation, with pair geometry
many more pedestrians than those of the other subsets.                     in the scene frame. On Hotel and Zara1, a scene holds an
SDD [35] uses the split of TUTR [38] in pixels, with one                   agent and its three nearest neighbors, and the model has two
evaluated ego per sample and its neighbors as context.                     pairwise interaction layers, dropout 0.1, and λ0 = 0.1 and
Rendering. The figures of this appendix draw ETH-UCY                       trains for 60 epochs. On the other datasets, a scene holds
on the camera frame of each scene from OpenTraj [1],                       one agent, and the model trains for 100–150 epochs, with
mapped onto the ground plane with the homography of the                    the agent encoder of MoFlow on ETH and Zara2. For the


                                                                      16
joint metrics (Sec. C.3) and the ETH-UCY figures, sepa-                                                   (a) all models at 4.0 s (Tab. 1)
rate scene models take all pedestrians of a sequence, with                                                  ADE           FDE                                 ADE                   FDE
a learning rate of 2 × 10−4 , 64 agents per batch, and 100                                   H²Flow

epochs.                                                                                      MoFlow
                                                                         Social-Mamba
B.4. Baselines                                                                                MART

MoFlow. On the team sports, every result of this appendix                                       LED
                                                                                        GroupNet
uses MoFlow retrained with chained decoder blocks and our
                                                                                                                0.7       0.9     1.1                           1.5              2.5        3.5
training recipe (Sec. 4.2). Only the figures that plot the val-
                                                                                                                   error per agent (m)                                    error per scene (m)
ues of Tab. 1 (Fig. 8a and Figs. 9 and 12) and the NBA
                                                                                             (b) gain over MoFlow (cm)                                      (c) relative gain (%)
timing of Tab. 17 use the NBA model of that table, trained                              8                                                              15                  at 4 s           cm          %
with its released code. On NBA, the retrain is slightly more                                                                                                                 Scene          7.4     5.1
                                                                                        6                                                                                    Team           6.6     5.1
accurate than the model of Tab. 1. On ETH-UCY, MoFlow                                                                                                  10                    G3             5.7     4.7
                                                                                                                                                                             Agent          2.0     2.9
is the retrained model of Tab. 3.                                                       4

Team Sports. We retrain LED [31], GroupNet [44],                                        2
                                                                                                                                                        5

MART [21], and Social-Mamba [30] with their released
                                                                                        0                                                               0
code on the scenes of Tab. 1, with one run of 100 epochs                                              1               2         3            4                        1          2       3              4
each (10 epochs for Social-Mamba on soccer). GroupNet                                                           horizon (s)                                                  horizon (s)
forecasts 20 future frames with the agents and teams of each
sport and with groups of 5 and of all agents, and MART uses            Figure 8. NBA. (a) min20 ADE (filled) and min20 FDE (open) of
its NBA configuration on all sports. Social-Mamba fore-                all models at 4.0s, per agent and per scene. (b) Error reduction of
casts every agent as the primary agent, and its joint metrics          H2 Flow over MoFlow across the horizon, with 95% intervals over
take the hypotheses with the same index. Since the code                the 12,500 test scenes; (c) the same, relative to MoFlow.
of LED trains only its leapfrog initializer (LED-I), we first
train its denoising model with its own loss, with 100 epochs                                    Agent              G3           Team             Scene         range over run pairs

for each stage. All baselines are evaluated with our evalua-                                 (a) min20ADE: reduction vs. MoFlow at 4.0 s
tion code (Sec. B.2), which reproduces the per-agent errors                             15                                                                                   11.6
                                                                                                                                                                                     11.2 11.7 11.3
reported by the code of GroupNet and MART.
                                                                        reduction (%)




                                                                                        10
ETH-UCY Figures. In the ETH-UCY figures of Sec. F,                                                        6.2     6.3     6.2
H2 Flow is the scene model of Sec. B.3, and MoFlow and                                   5
                                                                                                3.7                                              4.0   3.6    3.8
                                                                                                                                       2.1
Social-Mamba are the retrained models of Tab. 3. Singu-
larTraj [5] and TUTR [38] are retrained with their released                              0
                                                                                                           NBA                                    NFL                                Soccer
code and configurations (one run each), and EigenTraj [4] is
the released pretrained model with the LB-EBM predictor,
                                                                                             (b) min20FDE: reduction vs. MoFlow at 4.0 s
as in Tab. 3.
                                                                                        15                                                                                    8.8
                                                                        reduction (%)




C. Additional Quantitative Results                                                      10                                                                                           6.9
                                                                                                                                                                                           6.8    6.5
                                                                                                4.1       5.2     5.6     5.2
This section extends the quantitative results (Sec. 4.4), the                            5                                             2.8
                                                                                                                                                 3.8
                                                                                                                                                       3.1    3.2
ablation (Sec. 4.6), and the top-scored hypotheses of Tab. 7
(Sec. 4.8).                                                                              0
                                                                                                           NBA                                    NFL                                Soccer

C.1. Error over the Horizon and the Sports
                                                                       Figure 9. Error reduction of H2 Flow over MoFlow at 4.0s in (a)
The Gains Grow with the Horizon. On NBA, the error                     min20 ADE and (b) min20 FDE, per agent and for the best joint
reduction of H2 Flow over MoFlow grows over the horizon,               hypothesis per G3 group, team, and scene. Bars: means of Tab. 1;
to 2.0 cm per agent and 5.7–7.4 cm for the joint metrics at            whiskers: range over all pairs of runs.
4.0s (Fig. 8b, c). It holds on all three sports and in every
pair of runs (Fig. 9). On NFL and soccer, H2 Flow has the
lowest min20 FDE from 2.0s on (Tab. 11).                               H2 Flow is more accurate on most scenes, up to 85% of them
                                                                       on soccer.
C.2. Significance of the Gains
The gains of H2 Flow over MoFlow are significant on ev-
                                                                       C.3. Joint Accuracy on ETH-UCY
ery sport and metric (Tab. 12): paired over the test scenes,           JADE/JFDE match one hypothesis index to all pedestrians
the 95% bootstrap intervals of the reduction exclude zero.             of a test sequence, as Scene-min20 ADE/FDE does for a play


                                                                  17
Table 11. Per-agent min20 ADE/FDE (m) on NFL and soccer at                                   the best variant across all three sports, whereas every vari-
1.0–4.0s; MoFlow and H2 Flow: mean of two runs. Best in bold,                                ant raises at least one of its errors by 0.05m or more. On
second underlined.                                                                           NFL and soccer, every variant remains more accurate than
                                                                                             MoFlow (Tab. 1).
   Method                       1.0s          2.0s         3.0s          4.0s
                                                                                             Each Sport Relies on Different Parts. As on NBA, Lgrp
   NFL                                                                                       drives the joint accuracy on NFL: without it, the G3, Team,
   GroupNet [44]     0.39/0.61 0.82/1.50 1.36/2.47 1.92/3.30
   LED [31]          0.22/0.36 0.55/1.00 0.98/1.78 1.47/2.65                                 and Scene errors rise by 0.04–0.07m. On soccer, the future
   MART [21]         0.25/0.35 0.51/0.80 0.84/1.36 1.21/1.94                                 term drives the joint accuracy, and the group tokens and the
   MoFlow [12]       0.21/0.31 0.44/0.72 0.75/1.24 1.10/1.79                                 group-factorized endpoint lower the per-agent error.
   Social-Mamba [30] 0.20/0.31 0.46/0.79 0.79/1.36 1.17/1.92
                                                                                             Futures Define Groups Without the Endpoint and Lgrp .
   H2 Flow                  0.23/0.32 0.45/0.70 0.74/1.20 1.08/1.74                          On NBA, Tab. 15 removes the parts of (b) one after an-
   Soccer                                                                                    other from the variant without GF and Lgrp . Removing
   GroupNet [44]     0.21/0.33 0.45/0.82 0.76/1.41                     1.10/2.02             the segments with the time weight, the future term, and
   LED [31]          0.20/0.31 0.44/0.77 0.73/1.30                     1.06/1.89
   MART [21]         0.20/0.30 0.43/0.72 0.70/1.20                     1.00/1.76             self-conditioning raises min20 ADE from 0.675 to 0.687 and
   MoFlow [12]       0.28/0.38 0.51/0.79 0.79/1.26                     1.09/1.77             Scene-min20 ADE from 1.437 to 1.465 (Sec. 4.6).
   Social-Mamba [30] 0.18/0.27 0.39/0.68 0.65/1.15                     0.94/1.64
   H2 Flow                  0.24/0.30 0.43/0.67 0.68/1.12 0.96/1.61
                                                                                             C.5. Number of Hypotheses
                                                                                             Fig. 11 extends the top-scored hypotheses of Tab. 7 to every
Table 12. Error reduction (%) of H2 Flow relative to MoFlow at                               K ′.
4.0s on the full test sets, with 95% paired bootstrap intervals over                         H2 Flow Is More Accurate for Every Number of Hy-
scenes, and the share of scenes where H2 Flow is lower. Wilcoxon                             potheses. With random and with top-scored hypotheses,
signed-rank p < 10−25 throughout.                                                            H2 Flow is more accurate than MoFlow for every K ′ , and
                                                                                             its gain is largest for a single hypothesis.
                   min20 ADE            G3              Team             Scene
                                                                                             Scores Rank Whole Scenes. The top-scored scene hy-
NBA              2.9 [2.6, 3.3]   4.7 [4.5, 4.9]    5.1 [4.9, 5.3]    5.1 [4.9, 5.3]
  scenes lower       57%              67%               69%               69%                potheses are more accurate than random ones for every
NFL             2.4 [1.8, 3.1]    4.6 [4.2, 5.0]    3.9 [3.6, 4.3]    4.2 [3.8, 4.6]         K ′ < 20.
  scenes lower       58%              69%               66%               66%
Soccer         12.4 [10.8, 14.1] 10.7 [9.7, 11.6] 11.4 [10.5, 12.2] 11.2 [10.3, 12.0]
  scenes lower       73%              81%               85%               82%                C.6. Diversity of the Hypotheses
                                                                                             Tab. 16 measures the diversity of the 20 hypotheses with
Table 13. Joint accuracy on ETH-UCY at 4.8s: JADE/JFDE (m)                                   the metrics of the evaluation code of MoFlow: AVar and
with all pedestrians of a test sequence in one scene (one run each).                         FVar, the variance of the hypotheses averaged over the hori-
Best in bold.                                                                                zon and at 4.0s, and MASD, the largest distance between
                                                                                             two hypotheses averaged over the horizon. The gains of
    Method            ETH       Hotel        Univ    Zara1     Zara2     AVG
                                                                                             H2 Flow do not come from wider sampling: on no sport do
    MoFlow [12] .46/.73 .26/.49 .57/1.18 .32/.65 .29/.63 .38/.73
                                                                                             its hypotheses spread more widely than those of MoFlow.
    H2 Flow     .52/.79 .20/.35 .59/1.22 .30/.62 .28/.59 .38/.71

                                                                                             D. Computational Cost
                 2
(Tab. 13). H Flow uses the scene models of Sec. B.3, and                                     Sampling evaluates the encoder once per scene and the de-
MoFlow its retrained model of Tab. 3. H2 Flow has the lower                                  coder once per Euler step; self-conditioning adds no evalu-
JADE/JFDE on Hotel, Zara1, and Zara2 and the lower av-                                       ation. The group tokens grow the agent attention from N to
erage JFDE.                                                                                  N + (M + 1)E tokens per hypothesis, which raises its cost
                                                                                             per block and step from O(KN 2 D) to O(KN (N + (M +
C.4. Additional Ablations                                                                    1)E)D).
Tab. 14 repeats the ablation of Tab. 4 on NFL and soccer
beside its NBA results, and Fig. 10 marks where each part                                    D.1. Training and Sampling Time
acts. The variants of (a) remove the parts through which                                     Tab. 17 and Fig. 12 compare the training and sampling time
the groups shape the futures: the hypothesis group tokens                                    of all models of Tab. 1 on one A100. Training time is mea-
(GT), the group-factorized endpoint (GF), and Lgrp . Those                                   sured with each model’s own batch size, optimizer, and loss
of (b) remove the parts through which the futures define the                                 and scaled to one epoch of each sport; sampling time is the
groups: self-conditioning (SC), the future term (FUT), and                                   median of five runs that draw 20 hypotheses for each of the
its time weight (TW).                                                                        first 1,000 test scenes (soccer: all 684).
The Full Model Is the Most Consistent. No variant is best                                    H2 Flow Lies on the Pareto Front. On NBA, for both er-
on every sport and metric, but the full model stays closest to                               rors, H2 Flow lies on the Pareto front of accuracy and time,


                                                                                        18
Table 14. Ablation at 4.0s (m) with the variants of Tab. 4. NBA from that table, H2 Flow on soccer from Tab. 1 (mean of two runs), all other
cells one run. Best in bold, second underlined, per sport in (a) and (b).

(a) Groups shape futures                                   NBA                                          NFL                                          Soccer
Variant            GT   GF   Lgrp min20 ADE/FDE↓ G3↓ Team↓ Scene↓ min20 ADE/FDE↓ G3↓ Team↓ Scene↓ min20 ADE/FDE↓ G3↓ Team↓ Scene↓
H2 Flow            ✓    ✓     ✓        0.672/0.840         1.144    1.226   1.373       1.083/1.761      1.815    2.279    2.410       0.964/1.611    1.534   1.588        1.799
w/o GT                  ✓     ✓        0.678/0.854         1.148    1.233   1.377       1.087/1.737      1.817    2.280    2.413       1.006/1.762    1.565   1.598        1.822
w/o GF             ✓          ✓        0.679/0.858         1.139    1.223   1.365       1.093/1.768      1.819    2.272    2.403       0.995/1.714    1.533   1.583        1.796
w/o Lgrp           ✓    ✓              0.692/0.871         1.227    1.307   1.464       1.090/1.764      1.856    2.330    2.467       0.952/1.577    1.519   1.545        1.766
w/o GT, GF                    ✓        0.681/0.854         1.144    1.226   1.373       1.097/1.780      1.815    2.274    2.407       0.999/1.721    1.557   1.599        1.813
w/o GT, Lgrp            ✓              0.690/0.869         1.226    1.309   1.466       1.098/1.780      1.866    2.338    2.478       0.949/1.547    1.534   1.578        1.804
w/o GF, Lgrp       ✓                   0.675/0.848         1.189    1.282   1.437       1.098/1.773      1.868    2.343    2.484       0.961/1.603    1.548   1.602        1.828
(b) Futures define groups
Variant         SC FUT        TW
H2 Flow            ✓    ✓     ✓        0.672/0.840         1.144    1.226   1.373       1.083/1.761      1.815    2.279    2.410       0.964/1.611    1.534   1.588        1.799
w/o TW             ✓    ✓              0.672/0.839         1.145    1.230   1.375       1.087/1.739      1.823    2.285    2.415       0.995/1.640    1.576   1.631        1.861
w/o FUT            ✓                   0.673/0.849         1.141    1.226   1.372       1.082/1.724      1.817    2.275    2.407       0.998/1.699    1.587   1.632        1.872
w/o SC                                 0.677/0.850         1.143    1.223   1.366       1.092/1.783      1.810    2.262    2.394       0.988/1.667    1.542   1.578        1.798


                                   self-conditioning: endpoint → estimate Ŷ k of the next step                        Remove         ⇄ Replace               Training only


                                                           Decoder block ×B, every flow step
                                              SC                                                                 GT                         GF                      Lgrp
          past C                    tokens Gk                      affinity αk → Hk                   [ Gk; Γ; γk ]                Sk = MLP(Gk)         per hyperedge
                                                                                  FUT                                              + group term
                                                                 δ     future term                                γk
                                                                       → similarity                                                          +
                                                                                TW ⇄                                                                          min
            F, Γ                    Ykt , t, Ŷk                      time weight t                                                                             k

     once per scene                  → no Ŷ k                         → constant w                     → no γk                    → per agent            → dropped


 Scene Hypergraph               Query Tokens                     Hypothesis Groups              Agent Attention              Group-Factorized             Group Loss
     Encoder                                                                                                                    Endpoint


                                             (b) Futures define groups                                                 (a) Groups shape futures


Figure 10. Where each ablated part acts in H2 Flow: rings mark the removed parts with their abbreviations in Tab. 14, and the dashed card
marks the parts that act only in training. Removing SC also removes FUT and TW, and removing FUT removes TW.


Table 15. Futures define groups without the endpoint and Lgrp on                             Table 16. Diversity of the 20 hypotheses at 4.0s, mean over runs:
NBA at 4.0s (m): each “+” row also removes its part from the row                             AVar and FVar (m2 ) and MASD (m), with min20 ADE and Scene-
above (SEG: the two segments of the future term). These are the                              min20 ADE (m) for reference, the lower in bold.
variants of Tab. 6a; the first two rows are from Tab. 4. Best in bold,
second underlined.                                                                                           Method       AVar     FVar MASD min20 ADE Scene
                                                                                                  NBA        MoFlow 7.63 18.78             5.52       0.695      1.456
                               Per agent           Per group (best hypothesis)                               H2 Flow 7.35 18.16            5.28       0.673      1.372
  Variant                   min20 ADE/FDE↓ G3↓ Team↓                   Scene↓                     NFL        MoFlow 24.55 65.80            9.54       1.104      2.499
  H2 Flow                     0.672/0.840          1.144   1.226        1.373                                H2 Flow 23.10 60.94           8.45       1.081      2.405
  w/o GF, Lgrp                0.675/0.848          1.189   1.282        1.437                     Soccer MoFlow 10.31 26.31                8.13       1.091      2.028
   + w/o SEG, TW              0.682/0.858          1.205   1.293        1.451                            H2 Flow 10.19 25.57               7.79       0.964      1.799
   + w/o FUT                  0.679/0.853          1.204   1.293        1.450
   + w/o SC                   0.687/0.864          1.223   1.306        1.465

                                                                                             D.2. Scaling with Agents and Hypotheses
in sampling and in training (Fig. 12). On all three sports,                                  Fig. 13 measures how the sampling cost of MoFlow and
it trains and samples faster than Social-Mamba and LED                                       H2 Flow grows with the numbers of agents and hypotheses;
(Tab. 17).                                                                                   the operations are counted exactly, independent of the hard-


                                                                                        19
             H²Flow      MoFlow           random K ′        top-K ′ by score (dots: Tab. 7)        the first 250 test plays with clear motion (players move 3–
         (a) minK ′ ADE (m), per agent                 (b) Scene-minK ′ ADE (m)                    7m in 4.0s) that the other figures do not show, the play is
   2.4                                          2.4                                                the one on which the endpoint of the two players improves
   2.0                                          2.2                                                most from step 1 to step 10 and is most accurate at step 10.
                                                2.0                                                The States Move Straight to the Endpoints. The initial
   1.6
                                                1.8                                                state is Gaussian noise shared by all K hypotheses, and it
   1.2
                                                1.6                                                spreads far beyond the court, so rows (a) and (c) zoom out
   0.8                                          1.4                                                before t = 0.8. At every step, the decoder predicts the
              1    5     10      15      20                1     5          10     15   20
             number of hypotheses K ′                     number of hypotheses K ′
                                                                                                   endpoints, and the Euler step moves the state ∆t/(1 − t) of
                                                                                                   the way toward them, so the error of the state falls linearly
         (c) gain per agent (cm)                       (d) gain per scene (cm)
                                                                                                   with t. The last step lands on the endpoint of step 10, which
                                                                                                   is the forecast.
    30                                          30
                                                                                                   The Field Points at One Endpoint. To draw row (c), we
    20                                          20                                                 move the 4.0s position of a player over a grid on the court,
    10                                          10
                                                                                                   keep the rest of the state as sampled, and evaluate the de-
                                                                                                   coder at every grid point. The field points straight at the
     0                                            0
              1    5     10      15      20                1     5          10     15   20         endpoint, and its speed grows as 1/(1 − t) while the re-
             number of hypotheses K ′                     number of hypotheses K ′                 maining distance shrinks as 1 − t, so the points travel along
                                                                                                   straight lines at a constant speed.
Figure 11. Best of K ′ hypotheses on NBA. (a) minK ′ ADE and                                       The Best Hypothesis Improves over the Steps. The
(b) Scene-minK ′ ADE of K ′ random (solid; mean of 10 draws)                                       20 endpoints keep their spread over the steps, and the
or top-scored hypotheses (dashed; dots: the K ′ of Tab. 7). (c, d)                                 hypothesis shown, the best for the two players at every
Error reduction of H2 Flow over MoFlow, with 95% intervals over
                                                                                                   step, improves its ADE/FDE from 0.43/0.58m at step 1 to
the test scenes.
                                                                                                   0.37/0.41m at step 10.
Table 17. Training time per epoch and sampling time per scene                                      E.2. Groups over the Flow Steps
(20 hypotheses, default sampler; 10 Euler steps for MoFlow and
H2 Flow) on one A100; LED-I trains in two stages, summed. Low-                                     Fig. 15 follows the estimated futures and the groups of two
est in bold, second underlined.                                                                    hypotheses of one play over five flow steps. Among the first
                                                                                                   512 test plays, whose groups we store at every step, the play
                                      Training (min/epoch) Sampling (ms/scene)                     is the one with clear motion (players move more than 3.5m
Method                 Params (M) NBA          NFL Soccer NBA                    NFL Soccer        in 4.0s) whose 20 hypotheses form the most different 2.0–
GroupNet [44]             3.22         3.17 2.02 2.92 0.31 0.71 0.83                               4.0s groups at the last step. The two hypotheses are its best
LED-I [31]               11.20        23.06 31.19 43.53 10.41 21.76 21.75
MART [21]                 1.57         0.46 0.37 0.47 0.03 0.11 0.11                               joint hypothesis and, among the eight top-scored others, the
MoFlow [12]               3.78         0.24 0.49 0.64 1.61 2.98 3.02                               one whose groups and estimated future differ most from it.
Social-Mamba [30]         1.91        14.31 47.13 65.71 7.17 31.16 31.15
                                                                                                   Each panel shows the estimate of the 4.0s future at that step
H2 Flow                   8.91          1.57   2.34       3.26       6.94    17.22 17.26
                                                                                                   and the three groups of three agents that occur in the most
                                                                                                   hyperedges of the hypothesis in the last decoder block.
                                                                                                   Each Hypothesis Refines Its Groups with Its Future. As
ware. The memory of H2 Flow grows linearly with N , at
                                                                                                   its estimate improves over the steps, each hypothesis adjusts
about 1MB per agent and scene, and the cost of both mod-
                                                                                                   its groups, and the two hypotheses keep different groups
els grows linearly with K.
                                                                                                   throughout.
E. Flow Steps and Hypothesis Groups                                                                E.3. Statistics of the Hypothesis Groups
This section follows the sampler of Algorithm 2 over its                                           Tab. 18 breaks down by size the groups that H2 Flow forms,
Euler steps and extends Sec. 4.7. It follows the states, end-                                      which Sec. 4.7 summarizes over all sizes.
points (Sec. E.1), and groups (Sec. E.2) of the hypotheses                                         The Groups Mix the Teams. On NBA and soccer, pairs
on single plays, and gives statistics of the groups over the                                       and groups of three join both teams more often than random
first 512 test plays of each sport (Sec. E.3).                                                     groups of the same size and nearly as often as the groups
                                                                                                   of the true future; groups of five almost always join both
E.1. States and Endpoints                                                                          teams.
Fig. 14 follows two players of one play through the 10-step                                        Larger Groups Vary More. Groups of five differ more
Euler sampler: the ball carrier at 4.0s and its nearest op-                                        than pairs between the hypotheses of a play, between flow
ponent, in the hypothesis that is best for the two. Among                                          steps, and between the two segments of the horizon.


                                                                                              20
                               Pareto front                                                          better: lower left; shading: models beaten in both time and error (darker: more)

                         (a) min20ADE (m)                            (b) Scene-min20ADE (m)                     (c) min20ADE (m)                             (d) Scene-min20ADE (m)
        0.90                                                                                             0.90
                                                               2.0                                                                                     2.0
        0.85                                                                                             0.85

                                                               1.8                                                                                     1.8
        0.80                                                                                             0.80

        0.75                                                   1.6                                       0.75                                          1.6

        0.70                                                                                             0.70
                                                               1.4                                                                                     1.4
        0.65                                                                                             0.65
                              0.1        1        10                     0.1        1        10              0.1           1        10                   0.1           1        10
                          sampling time per scene (ms)               sampling time per scene (ms)               training time per epoch (min)               training time per epoch (min)


Figure 12. Accuracy against cost on NBA (Tab. 17): min20 ADE and Scene-min20 ADE against (a, b) sampling time per scene and (c, d)
training time per epoch. Shading: how many models a point would beat in both time and error; dashed: Pareto front.


                         (a) operations against N              (b) operations against K                  Table 18. Hypothesis groups of H2 Flow by size, in % (last decoder
                                 NBA NFL        H²Flow
                                                                                      H²Flow
                                                                                                         block, first 512 test scenes): groups that join both teams or hold
                   102
 GFLOP per scene




                                                                                                         the ball (H2 Flow / true future / random), and groups that differ
                                                         101
                                                                                                         between hypotheses, flow steps, or the two segments.
                   101                          MoFlow
                                                                                      MoFlow


                   100
                                                                                                                                   Composition                        Variation
                                                         100
                                                                                                           Sport     Size Both teams            Ball         Hypotheses Step Segment
                           4     8    16 32    64                5       10    20    40
                                  N (agents)                          K (hypotheses)                       NBA         2   56 / 62 / 46 13 / 20 / 18             58       1.8     12
                         (c) memory against N                  (d) memory against K                                    3   82 / 88 / 76 23 / 30 / 27             81       3.8     21
                   102                                                                                                 5   97 / 99 / 97 42 / 46 / 45             93       6.6     32
                                 NBA NFL        H²Flow                                H²Flow
                                                                                                           NFL         2   48 / 63 / 48 6 / 9 / 8                52       3.6     23
 MB per scene




                   101                          MoFlow   101                                                           3   73 / 83 / 75 9 / 12 / 13              72       6.4     37
                                                                                      MoFlow                           5   91 / 94 / 95 14 / 19 / 22             85      10.0     49

                   100                                                                                     Soccer      2   66 / 72 / 48 7 / 10 / 9               46       7.6     15
                                                         100                                                           3   87 / 86 / 76 10 / 15 / 13             64      12.9     23
                           4     8    16 32    64                5       10    20    40                                5   97 / 95 / 95 17 / 23 / 22             80      20.2     33
                                  N (agents)                          K (hypotheses)



Figure 13. Sampling cost per scene (10 Euler steps, random
weights, synthetic scenes) against the number of agents N (K =                                           use the first 512 scenes of each sport, for which the groups
20) and of hypotheses K (N = 16): (a, b) floating-point opera-                                           are stored. Unless stated otherwise, the players move 3–7m
tions and (c, d) peak GPU memory. Dotted: NBA (11 agents) and                                            in 4.0s on average (3–10m on NFL and soccer). Each kind
NFL and soccer (23).                                                                                     of figure has its own candidates and ranking:
                                                                                                         • Best joint hypothesis of all models (Fig. 3 and Figs. 16
                                                                                                           and 17): plays on which H2 Flow has the lowest Scene-
F. Additional Qualitative Results                                                                          min20 ADE of all models, ranked by its margin over the
This section extends Sec. 4.5. It first gives the rules that                                               best other model. On ETH-UCY (Fig. 18): test sequences
select the plays (Sec. F.1). It then shows the best joint hy-                                              of 3–8 pedestrians who each walk at least 1m in 4.8s,
pothesis of every model on NFL, soccer, and ETH-UCY                                                        ranked by the ratio of the best joint ADE of H2 Flow to
with failure cases against MoFlow (Sec. F.2), the hypothesis                                               that of the best other model.
groups (Sec. F.3), and all 20 futures of two agents (Sec. F.4).                                          • Failure cases (Fig. 19): plays on which the Scene-
ETH-UCY is drawn on the camera frames (Sec. B.1).                                                          min20 ADE of H2 Flow exceeds that of MoFlow, ranked
                                                                                                           by the ratio of the two.
F.1. Selection of the Plays                                                                              • Hypothesis groups (Fig. 4 and Fig. 20): plays whose
Fixed rules select and rank the candidate plays and se-                                                    best joint ADE is below the median and on which at least
quences, and no NBA play appears in two figures. NBA and                                                   two thirds of the groups shown are distinct, ranked by the
NFL plays come from the first 1,000 test scenes and soccer                                                 mean ADE of the hypotheses shown. The hypotheses are
plays from all 684, except for the hypothesis groups, which                                                chosen without the ground truth: the top-scored one first,


                                                                                                    21
                                                                           step 1, t = 0.0                             step 3, t = 0.2           step 5, t = 0.4                      step 7, t = 0.6                               step 9, t = 0.8                     step 10, t = 0.9




                                                 noisy state Ykt
                                                   (a) input
               3
                   4




       scene 225                                                           ADE/FDE 35.11/30.33                         ADE/FDE 28.10/24.27       ADE/FDE 21.08/18.19                  ADE/FDE 14.06/12.11                           ADE/FDE 7.04/6.03                   ADE/FDE 3.54/2.99


          past                           4s
                                                 endpoints S1, …, SK




                         ball carrier
                         opponent
                                                    (b) output




                         other
                         hypotheses                                          3                                                 3                         3                              3                                             3                                     3                 +                3
                                                                                 4                                                 4                         4                              4                                             4                                     4                                  4
                         other players

                                                                           ADE/FDE 0.43/0.58                           ADE/FDE 0.43/0.60         ADE/FDE 0.42/0.57                    ADE/FDE 0.41/0.53                             ADE/FDE 0.38/0.45                   ADE/FDE 0.37/0.41                 ADE/FDE 0.37/0.41


                         learned field
                         point + move
                                                 v = (Sk − Ykt )/(1 − t)




                         its endpoint
                                                     (c) velocity




                         view of (b)
          field of each 4 s point,
          all else fixed


                                                                           mean |v| 10                                 mean |v| 13               mean |v| 17                          mean |v| 26                                   mean |v| 53                         mean |v| 107



  Figure 14. Flow matching on one NBA play, one column per Euler step: the ball carrier at 4.0s (navy) and its nearest opponent (crimson).
  (a) Noisy state Ykt of the hypothesis best for both. (b) Endpoints S1 , . . . , SK (Sk in beads). (c) Velocity field at each player’s 4.0s point,
  with its Euler move and endpoint. Steps 1–7 of (a, c) are zoomed out (box: view of b). Badges: ADE/FDE (m) of Sk ; mean speed in the
  box.

                       Ground truth                                                  flow step 1, t = 0.0                              flow step 3, t = 0.2                            flow step 5, t = 0.4                                       flow step 7, t = 0.6                      flow step 10, t = 0.9

                                                                                                               1                                                 1                                                  1                                                       1                                      1
       Hypothesis 10




                                             1
                                                                                                                                                 3                                                  3                                                       3                                         3
score rank 2




                                                                                               3
                            3 4 3
                                                                                                                                                 4 3                                                4 3                                                     4 3
                              25                                                               4
                                                                                               2 3                                               2                                                  2                                                       2
                                                                                                                                                                                                                                                                                                      4 3
                                                                                                                                                                                                                                                                                                      2
                                                                                               5                                                 5                                                  5                                                       5                                         5
                                                                                                               5                                                 5                                                  5                                                       5                                      5
                               1                                                           1
                                    2                                                                                                        1                                                  1                                                       1                                         1

                                                                                                                   4                                                 4                                                  4                                                       4                                      4
                                                                                                   2                                                 2                                                  2                                                       2                                         2
                                         4
                                    5




                       1 2 3            group rank                                                                 1                                                 1                                                  1                                                       1                                      1
       Hypothesis 5




                             team A                                                                3                                                 3                                                  3                                                       3                                         3
score rank 6




                             team B                                                                4                                                 4
                                                                                                                                                                     3
                                                                                                                                                                                                        4
                                                                                                                                                                                                                        3
                                                                                                                                                                                                                                                                4               3                      4               3
                                                                                                   2               3                                 2                                                  2                                                       2                                      2
                                                                                                       5                                                 5                                                  5                                                       5                                      5
                             ball                                                                                          5                                                 5                                                  5                                                       5                                      5
                                                                                           1                                                 1                                                  1                                                       1                                         1
                             ball carrier
                                                                                                                       4                                                 4                                                  4                                                       4                                      4
                                                                                                           2                                                 2                                                  2                                                       2                                      2
                       estimate of the 4 s future
                       at each flow step



                                                                           Figure 15. Estimates and groups of two hypotheses of one play at flow steps 1, 3, 5, 7, and 10.


    then each time the one among the ten top-scored whose                                                                                                                                 pedestrians who each walk at least 1m in 4.8s, on which
    groups differ most from those already chosen. On ETH-                                                                                                                                 H2 Flow has the lowest error for the two, ranked by its
    UCY (Fig. 21): test sequences of 6–10 pedestrians who                                                                                                                                 ratio to that of the better baseline.
    each walk at least 1m in 4.8s, with the same distinctness                                                                                                                           The plays of Figs. 14 and 15 follow the rules of Secs. E.1
    condition and ranking and no bound on the joint error,                                                                                                                              and E.2.
    which grows with the number of pedestrians.
                                                                                                                                                                                        F.2. Best Joint Hypothesis of All Models
  • All 20 futures of two agents (Figs. 23 to 26): plays with
    a pass of more than 6m between teammates on which                                                                                                                                   Figs. 16 and 17 show the three top-ranked NFL and soccer
    H2 Flow has the lowest error for the receiver and its near-                                                                                                                         plays of the rule of Fig. 3. Fig. 18 shows one test sequence
    est opponent, ranked by its margin over the better base-                                                                                                                            of each ETH-UCY subset with the six models of Sec. B.4;
    line. On ETH-UCY (Fig. 27): pairs of pedestrians who                                                                                                                                as for JADE (Tab. 13), the best joint hypothesis uses one
    stay within 2m of each other, in test sequences of 3–8                                                                                                                              hypothesis index for all pedestrians of a sequence.
                                                                                                                                                                                        Failure Cases. Fig. 19 shows the three plays on which


                                                                                                                                                                                 22
Ground truth         H²Flow (ours)            LED                 GroupNet               MART               Social-Mamba        MoFlow




 scene 366         ADE/FDE 1.94/4.18         ADE/FDE 3.49/7.92   ADE/FDE 5.03/10.69    ADE/FDE 3.31/7.40   ADE/FDE 2.78/6.18   ADE/FDE 3.08/7.04




 scene 304         ADE/FDE 1.69/2.98         ADE/FDE 2.62/5.06   ADE/FDE 4.83/8.98     ADE/FDE 2.69/5.31   ADE/FDE 2.54/4.79   ADE/FDE 2.27/4.69




 scene 195         ADE/FDE 1.33/2.23         ADE/FDE 2.13/4.48   ADE/FDE 4.28/8.65     ADE/FDE 1.78/3.32   ADE/FDE 1.96/3.92   ADE/FDE 1.80/3.63

                   team A        team B         ball
 past   now   4s


                                       Figure 16. Best joint hypothesis of each model on three NFL plays.

Ground truth         H²Flow (ours)            LED                 GroupNet               MART               Social-Mamba        MoFlow




 scene 33          ADE/FDE 1.35/2.66         ADE/FDE 1.83/3.48   ADE/FDE 2.66/6.03     ADE/FDE 1.74/3.40   ADE/FDE 1.78/3.53   ADE/FDE 1.93/3.93




 scene 664         ADE/FDE 1.56/3.45         ADE/FDE 2.14/4.44   ADE/FDE 3.14/7.25     ADE/FDE 2.03/3.83   ADE/FDE 2.00/4.21   ADE/FDE 2.33/4.07




 scene 677         ADE/FDE 1.78/4.31         ADE/FDE 2.33/5.54   ADE/FDE 3.23/7.67     ADE/FDE 2.23/5.31   ADE/FDE 2.22/5.51   ADE/FDE 2.20/4.74

                   team A        team B         ball
 past   now   4s


                                       Figure 17. Best joint hypothesis of each model on three soccer plays.


H2 Flow errs most relative to MoFlow. The gap comes                              F.3. Hypothesis Groups
mostly from the ball on the first play and from three play-
ers on the second. On the third, H2 Flow is more accurate                        Fig. 20 shows one NFL and one soccer play of the rule of
per agent, but its best joint hypothesis errs more than that of                  Fig. 4; with 23 agents, these show four hypotheses each, so
MoFlow on two players of one team.                                               that the incidence matrices stay legible.
                                                                                 ETH-UCY. Fig. 21 shows the groups of the ETH-UCY
                                                                                 scene models (Sec. B.3) on the top-ranked Zara1 and Univ
                                                                                 sequences, with five hypotheses each. In the Zara1 se-


                                                                           23
         Ground truth            H²Flow (ours)            TUTR                     EigenTraj                                  SingularTraj                                                MoFlow                                     Social-Mamba




  ETH

         sequence 24            ADE/FDE 0.55/1.20        ADE/FDE 0.62/1.30       ADE/FDE 0.73/1.57                        ADE/FDE 0.51/1.04                                          ADE/FDE 0.61/1.19                           ADE/FDE 0.88/2.16




 Hotel

         sequence 195           ADE/FDE 0.21/0.26        ADE/FDE 0.35/0.64       ADE/FDE 0.19/0.25                        ADE/FDE 0.34/0.60                                          ADE/FDE 0.26/0.50                           ADE/FDE 0.37/0.66




  Univ

         sequence 917           ADE/FDE 0.40/0.99        ADE/FDE 0.57/1.21       ADE/FDE 0.46/1.16                        ADE/FDE 0.53/1.30                                          ADE/FDE 0.53/1.25                           ADE/FDE 0.63/1.35




 Zara1

         sequence 285           ADE/FDE 0.13/0.26        ADE/FDE 0.33/0.67       ADE/FDE 0.20/0.37                        ADE/FDE 0.24/0.46                                          ADE/FDE 0.21/0.43                           ADE/FDE 0.18/0.31




 Zara2

         sequence 186           ADE/FDE 0.31/1.07        ADE/FDE 0.48/1.05       ADE/FDE 0.41/0.99                        ADE/FDE 0.45/1.24                                          ADE/FDE 0.40/0.51                           ADE/FDE 0.51/1.46

                                          ground truth      one colour per pedestrian; ADE / FDE (m) of the best joint hypothesis over them
         past   now     4.8 s


Figure 18. Best joint hypothesis of each model on one test sequence per ETH-UCY subset, on the camera frame. One color per pedestrian;
dashed line ending in a ring: true future.


quence, pedestrians 1–3 walk left and pedestrians 4–8 walk                                        Ground truth                                                       MoFlow, best joint                                H²Flow, best joint
right; all five hypotheses group the five who walk right, and                                                                 3

hypothesis 16 also groups the three who walk left. The                                                                                                                                    3
                                                                                                                                                                                                                                                    3

                                                                                                                                                                                         1                                            1
groups change with the hypothesis: on the Univ sequences                                                               1
                                                                                                                        5
                                                                                                                      4 3
                                                                                                                                                                                 2 3                                             3
                                                                                                                                                                                                                                 2
                                                                                                                                                                                  2                                              2 1
                                                                                                                                                                                 45
of at least four pedestrians, the 20 hypotheses form a me-                                                    1
                                                                                                                      5
                                                                                                                                  2    2
                                                                                                                                                                                 1 5                                             45
                                                                                                                                                                                                                                     5

                                                                                                                                                                                                   4                                            4
dian of 20 distinct sets of 2.4–4.8s groups.                                                                                          4



All Groups of Fig. 4. Fig. 22 shows every group of each
size that the two top-scored hypotheses of Fig. 4 form, 6–10                                                              4                                                              4                                            4
                                                                                                                                                                                                                                                                 5
                                                                                                                  2                                        5   5                              2                                                                  5
                                                                                                                                                                                                                 5
distinct groups per size and hypothesis, with their incidence                                             1
                                                                                                              4                                2
                                                                                                                                                                            13
                                                                                                                                                                                 4
                                                                                                                                                                                                       1
                                                                                                                                                                                                               2
                                                                                                                                                                                                                35
                                                                                                                                                                                                                            1
                                                                                                                                                                                                                             3
                                                                                                                                                                                                                                 4          2
                                                                                                                                                                                                                                                    1
                                                                                                                                                                                                                                                            32

                                                                                                                  3                                    3
matrices. The group shown for each size in Fig. 4 is the                                                                      1

best-supported one, the first column of each matrix.
F.4. All Futures of Two Agents
                                                                                                  2                                                                                                        2
                                                                                                                                      2                                      2                                                                  2

Figs. 23 and 24 show all 20 futures of a pass receiver and                                            3
                                                                                                                                           4
                                                                                                                                                       5
                                                                                                                                                                                     3
                                                                                                                                                                                              4
                                                                                                                                                                                                       4
                                                                                                                                                                                                       1        1
                                                                                                                                                                                                                            2
                                                                                                                                                                                                                                                             1
                                                                                                                                                   5                                                                                                1
                                                                                                                                               1                                                                5
its nearest opponent on the six top-ranked NBA plays of the                                                   4
                                                                                                                          1
                                                                                                                                                               3
                                                                                                                                                                                                               53                3
                                                                                                                                                                                                                                 4          4
                                                                                                                                                                                                                                                        5
                                                                                                                                                                                                                                                        3
                                                                                                                                                                                                                                                                 5


rule, and Figs. 25 and 26 on three NFL and three soccer
plays. Each panel shows the true future (dashed) and the                                                                                                           team A                         team B             ball                 ball carrier
                                                                                                  past        now                     4s
best of the 20 futures for the two players (beads), with its
ADE/FDE in the badge.
                                                                                           Figure 19. Failure cases: best joint hypothesis of MoFlow and
    Fig. 27 shows all 20 futures of two pedestrians who walk                               H2 Flow on the three NBA plays on which H2 Flow errs most rela-
together on one test sequence of each ETH-UCY subset, for                                  tive to MoFlow.
Social-Mamba, MoFlow, and H2 Flow.


                                                                                     24
                                                                                                                                                                                                                                                                                                                                                                                                                                                         11


                                        117                                                                                                                                                                                                                                                                                                                                                                                                                  7                    1
                                                                                                                                                       11
                                                                                                                                                                                1                                                                                                                                                                                  11                                                                                                            8 5
                                                                                                                                                       7                   8 5                                                                                                                                                                                     7                        1                                                                            9 22
                                                         81 9                                                                                                                                                                                                                                                                                                                           8       5                                                                        10
                                                                                                                                                                             2                                                                                                                                                                                                                                                                                              6                              7
                                                     5 63542                                                                                                            9 52                                                                                                    1                                                                                                      22                                                                                354
                                                                                                                                                                                                                                                                                                                                                                                                                                                                         8  11
                                                    9 81012                                7                                                                                                             7                                                7 11           8                                                                                                          9546                                                                 10
                                                                                                                                                                                                                                                                                                                                                                                                                                                                           4 3
                                                                                                                                                                           46                                                                                                5                                                                                                                                                                                            61
                                                                                                                                                                                                                                                                                                                                                                                                                                                                          9
                                                  10 43                                                                                                                 381011
                                                                                                                                                                            4
                                                                                                                                                                             3                                                                                            22                                                                                                          11
                                                                                                                                                                                                                                                                                                                                                                                     10 3                       7
                                                         11                                                                                                               91
                                                                                                                                                                           6                                                                                                                                                                                                        38
                                                                                                                                                       10                                                                                                                5
                                                                                                                                                                                                                                                                       9 46                                                                                                          9164
                                                                  6                                                                                                                                                                                                         3
                                                                                                                                                                                                                                                                            11                                                                                    10
                                                                                                                                                                                                                                                                       310914
                                                                                                                                                                                                                                                                        86                                    7
                                                                                                                                                                                                                                                          10
          scene 375                                                                                                 ADE/FDE 1.46/2.43                                                                                       ADE/FDE 2.62/5.71                                                                                   ADE/FDE 1.46/2.11                                                                                ADE/FDE 1.98/3.32


                                                                                                            size            1 2 3 4 5 6 7 8 9 1011                      1 2 3 4 5 6 7 8 9 1011                         size         1 2 3 4 5 6 7 8 9 1011                  1 2 3 4 5 6 7 8 9 1011                         size         1 2 3 4 5 6 7 8 9 1011                  1 2 3 4 5 6 7 8 9 1011                       size     1 2 3 4 5 6 7 8 9 1011                 1 2 3 4 5 6 7 8 9 1011




                                                                                                                2                                                                                                           2                                                                                                  2                                                                                                 2

                                             11
                                             7                    1
                                                              8           5
                                                             22
                                                          9546
                                                                                                                3                                                                                                           3                                                                                                  3                                                                                                 3
                                                            113                                7
                                                          310
                                                           8
                                                           9164
                                        10

                                                                                                                5                                                                                                           5                                                                                                  5                                                                                                 5
          ADE/FDE 1.46/2.11

          past                          now                                                4s                           team A                                              team B                             ball                          ball carrier                                                 size 2                            size 3                              size 5




                                                                                                                                                                                                                                                                                                                                                                                                                                                     4    5
                       4                5                                                                                                      4        5                                                                                                                                                                                                     4       5
                                                                                                                                                                                                                                                          4       5                                                                                                                                                                                                                            3
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          9
                       2                    11 6                      9 3                                                                                                                9
                                                                                                                                                                                             3                                                                                                    3                                                                                             9 3                                             2                11 6
                                                                                                                                           2                11 6                                                                                                                          9                                                               2                11 6                                                                          8
                               8                                                                                                                                                                                                                      2                11 6                                                                                        8                                                                                                                      1        10
                                                                      1       10                                                                       8                                         10                                                               8                                                                                                                             1       10                                                               5
                                                          5                                                                                                                              1                                                                                                            10                                                                        5                                                1                        3                  8                                  11
          1                                                                                11                       1                                                   5                                     11                                                            5                1                    11                1                                                                               11                                                            2
                                                          82                      4                                                                    3                                                                        1                                                                                                                                  3                8       2                                                                                                          4
                 9                                                                                                                                                          8       2                4                                                                          8    2                                                                                                                      4                            9
                                   3                                                                                              9                                                                                                                               3                                       4                                      9
                                                                                                                                                                                                                                             9

                                             7                                6                                                                                                                                                                                                                                                                                                                                                                                   7                                6
                  10                                                                                                                                                7                            6                                                                                                                                                                          7                           6                                  10
                                                                                                                                      10                                                                                                                                7                             6                                              10
                                                                                                                                                                                                                                                 10
                                                  7                                                                                                                                                                                                                                                                                                                         7                                                                                        7
                                                                                                                                                                    7                                                                                                   7
          scene 359                                                                                                 ADE/FDE 0.95/2.05                                                                                       ADE/FDE 1.64/3.47                                                                                   ADE/FDE 1.82/3.86                                                                                ADE/FDE 1.47/2.98


                                                                                                            size            1 2 3 4 5 6 7 8 9 1011                      1 2 3 4 5 6 7 8 9 1011                         size         1 2 3 4 5 6 7 8 9 1011                  1 2 3 4 5 6 7 8 9 1011                         size         1 2 3 4 5 6 7 8 9 1011                  1 2 3 4 5 6 7 8 9 1011                       size     1 2 3 4 5 6 7 8 9 1011                 1 2 3 4 5 6 7 8 9 1011




                           4        5                                                                           2                                                                                                           2                                                                                                  2                                                                                                 2
                                                                  9 3
                       2                    11 6
                                   8                                          10
                                                                      1
          1                                       5                                            11
                                   3                  8       2                   4                             3                                                                                                           3                                                                                                  3                                                                                                 3
                 9


                  10                          7                               6


                                              7                                                                 5                                                                                                           5                                                                                                  5                                                                                                 5
          ADE/FDE 0.88/1.86

          past                          now                                                4s                           team A                                              team B                             ball                          ball carrier                                                 size 2                            size 3                              size 5



Figure 20. Hypothesis groups of H2 Flow on one NFL play (top) and one soccer play (bottom), with four hypotheses each. The plays are
selected with three hypotheses (Sec. F.1); the fourth is the next one the same rule picks, so some groups repeat.



                                                                                       5                                                                                        5                                                                                                                                                                                                                                            5                                                                                  5
                                                                                                                                                                                                                                                              5                                                                                  5
                                                                                   4                                                                                                                  1 2 3                                                                         1 2 3                                                                                    3
                 1 3
                                                                                                           1 2 3                                                        64                                                                                4
                                                                                                                                                                                                                                                                                                                                                                  1
                                                                                                                                                                                                                                                                                                                                                                       2                                                 4
                                                                                                                                                                                                                                                                                                                                                                                                                                         1 2 3
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           46
                  2                                                                6                                                                                                                                                                      6                                                                                 4                                                                           6
                                                              7                                                                                                                                                                                                                                                                              6
                                                              8                                                                                         7                                                                                                                                                                                                                                                   7                                                                                  7
                                                                                                                                                       8                                                                                 7                                                                                  7                                                                           8
                                                                                                                                                                                                                                        8                                                                                                                                                                                                                                                     8
                                                                                                                                                                                                                                                                                                                           8

              Zara1, sequence 481                                                                    ADE/FDE 0.37/0.70                                                                           ADE/FDE 0.42/0.85                                                          ADE/FDE 0.40/0.89                                                                 ADE/FDE 0.52/1.06                                                         ADE/FDE 0.34/0.65


                                                                                                    size        1       2         3    4           5        6           7           8        size        1     2       3        4       5        6    7           8     size             1        2        3      4    5        6       7        8        size         1        2        3          4   5       6        7       8    size      1        2       3       4            5        6       7       8

                                                                                                     2                                                                                        2                                                                             2                                                                              2                                                                           2
                                                                                       5
               1 2 3                                                              46
                                                                                                     3                                                                                        3                                                                             3                                                                              3                                                                           3
                                                           7
                                                          8

                                                                                                     5                                                                                        5                                                                             5                                                                              5                                                                           5
              ADE/FDE 0.29/0.59




                                                                  2
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  7
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       2
                                                                                                                                                   7                        2                                                       7                                                                                  7
                                                                                                                                                                                                                                                      2                                                                                     2                     10                                        7
                                                          7                                                10                                                                                                                                                                       10
                                                                                                                                                                                                                                                                                                                                                                                        89                                   2
                               1    8                                                                                        89                                                                          10            89                                                                             89
                                    9                                                                               1                                                                                                                                                                         1                                                                                 1                                                               10
                 10                                                                                                                                                                                                1                                                                                                                                                                                                                                     1 89
                           5                                                                                                                                                                                                                                                                                                                                                5                                                                                                                      6
                                                                          6                                                                                                                                   5                                  6                                           5
                                                                                                                    5                                           6                                                                                                                                                                   6
                                                              3                                                                                                                                                                          3                                                                                                                                                                          6                                                                     43
                                                                                                                                                        3                                                                                                                                                                                                                                                                                            5
                                                              4                                                                                        4                                                                                4                                                                                  3                                                                                3
                                                                                                                                                                                                                                                                                                                           4                                                                                4

              Univ, sequence 853                                                                     ADE/FDE 0.71/1.48                                                                           ADE/FDE 0.67/1.36                                                          ADE/FDE 0.74/1.60                                                                 ADE/FDE 0.72/1.59                                                         ADE/FDE 0.75/1.51


                                                                                                    size        1 2 3 4 5 6 7 8 9                                                   10       size        1 2 3 4 5 6 7 8 9                                        10    size             1 2 3 4 5 6 7 8 9                                       10       size        1 2 3 4 5 6 7 8 9                                          10   size      1 2 3 4 5 6 7 8 9                                              10


                                                                                                     2                                                                                        2                                                                             2                                                                              2                                                                           2
                                                      7
                 10
                                                                              2
                                   89
                           1

                       5
                                                                                                     3                                                                                        3                                                                             3                                                                              3
                                                                  6                                                                                                                                                                                                                                                                                                                                                                    3
                                                          3
                                                          4
                                                                                                     5                                                                                        5                                                                             5                                                                              5
              ADE/FDE 0.65/1.39                                                                                                                                                                                                                                                                                                                                                                                                        5

              past                            now                                          1 4.8 s (pedestrian 1)                                                       size 2                               size 3                          size 5                             groups of 2.4–4.8 s; matrix: the four best-supported hyperedges of each size



Figure 21. Hypothesis groups of H2 Flow on one Zara1 (top) and one Univ (bottom) test sequence, with five hypotheses each, on the
camera frame. The sequences are selected with three hypotheses; the other two are the next ones the same rule picks, so some groups
repeat. Pedestrians are numbered as the columns of the incidence matrices; hulls: the best-supported group of each size at 2.4–4.8s.


                                                                                                                                                                                                                                                           25
                                                                                        size 2                    pairs                                                                                                    size 3         triples                                                                                      size 5                        groups of five
                                                                                                                                                                               8 8 7 7 7 6                                                                                                                5544433322                                                                                                              221111111
                                                                                                                                                                       A1                                                                                                                         A1                                                                                                                   A1
                                                                                                                                                                       A2                                                                                                                         A2                                                                                                                   A2
                                                                  1                                                                                      1                                                                                                                   1                                                                                                                     1
                                                                                                                                                                       A3                                                                                                                         A3                                                                                                                   A3
                                                                                                                                                          2            A4                                                                                                        2                A4                                                                                                   2               A4
                                                                      2
                                                                                                                                          4 5                          A5                                                                                          4 5                            A5                                                                                         4 5                       A5
                                             4        5
                                                 3
                                                                                                                                          3                            B1                                                                                      3                                  B1                                                                                     3                              B1
                                     2                                                                                                                    5                                                                                                                      5                                                                                                                     5
                                                                       45                                                         2                       41           B2                                                                                  2                     41               B2                                                                                 2                 41               B2
                                                                       1                                                                                               B3                                                                                                                         B3                                                                                                                    B3
                                                                       3                                                                                          3                                                                                                                  3                                                                                                                     3
                                                                                                                                                                       B4                                                                                                                         B4                                                                                                                    B4
                                                                                                                                                                       B5                                                                                                                         B5                                                                                                                    B5
    scene 60                                                                             ADE/FDE 0.67/1.35                                                            ball                                                    10 groups                                                       ball                                         9 groups                                                                    ball


                                                                                                                                                                               9 8 7 7 7 6 6                                                                                                              5 5 5 4 4 3 3 3                                                                                                         221111111
                                                                                                                                                                       A1                                                                                                                         A1                                                                                                                   A1
                                                                                                                                                                       A2                                                                                                                         A2                                                                                                                   A2
                                                                                                                                                      1                A3                                                                                                    1                    A3                                                                                               1                   A3
                                                                  1
                                                                   2
                                                                                                                                                         2             A4                                                                                                    2                    A4                                                                                               2                   A4
                                                                                                                                      4 5                              A5                                                                                      4 5                                A5                                                                                     4 5                           A5
                                                 45                                                                                                                       B1                                                                                                                      B1                                                                                                                    B1
                                                                                                                                      3                                                                                                                        3                                                                                                                         3
                                                 3                                                                                                    5                                                                                                                      5                                                                                                                     5
                                                                                                                              2
                                                                                                                                                      4 1                 B2                                                                           2
                                                                                                                                                                                                                                                                             4 1                  B2                                                                             2
                                                                                                                                                                                                                                                                                                                                                                                                   4 1                  B2
                                         2                        51
                                                                  4
                                                                                                                                                                          B3                                                                                                                      B3                                                                                                                    B3
                                                                          3                                                                                  3                                                                                                                   3                                                                                                                     3
                                                                                                                                                                          B4                                                                                                                      B4                                                                                                                    B4
                                                                                                                                                                          B5                                                                                                                      B5                                                                                                                    B5
    ADE/FDE 0.63/1.44                                                                    ADE/FDE 0.65/1.21                                                            ball                                                    8 groups                                                        ball                                         9 groups                                                                    ball

    past                       now                                                4s                           team A                                            team B                              ball                        ball carrier                                size 2                                size 3              size 5                                                more support


Figure 22. Every group of each size that the two top-scored hypotheses of Fig. 4 form (2.0–4.0s, last decoder block and flow step), as
hulls around the members’ predicted 4.0s positions and as incidence matrices (support above each column; stronger: more support). Left:
ground truth (top) and best of 20 (bottom).




             Social-Mamba                                                               MoFlow                                                                        H²Flow                                                                            Social-Mamba                                                              MoFlow                                                           H²Flow
                                         3                                                                            3                                                                          3
                                         3                                                                            3                                                                          3                                                                                        2                                                              2                                                                        2
                                                                                                                                                                                                                                                                                              5                                                              5                                                                        5
                                                                                                                                                                                                      1                                                                  5                                                                 55                                                                      55       1
                                     5           11                                                               5       1                                                                     5 5 1                                                                         11                                                                11                                                                           1
scene 536




                                                                                                                                                                                                                                           scene 353




                                             5
                                                                           5
                                                                              1                                        51                         5
                                                                                                                                                     1
                                                                                                                                                                                                                          5
                                                                                                                                                                                                                             1                                               5
                                                                            4                                                                      4                                                                       4
                                                                              4                                                                      4                                                                       4                                                                    3                                                              3                                                                        3
                                                                                                                                                                                                                                                                                        14                                                              14                                                                       14
                                                          2                                                                   2                                                                           2                                                                          23                                                              23                                                                       23


                                         2                                                                         2                                                                            2                                                                    4                                                                 4                                                                       4


            ADE/FDE 0.67/1.15                                 1
                                                                                       ADE/FDE 0.65/1.03                          1
                                                                                                                                                                  ADE/FDE 0.36/0.93                           1
                                                                                                                                                                                                                                                       ADE/FDE 1.15/1.37                                                         ADE/FDE 0.83/0.63                                             ADE/FDE 0.58/0.71

                                                                                                                                                                                                                                                                                                  1                                                              1                                                                        1
                                                                              3                                                                   3                                                                       3
                                                                  1                                                                       1                                                                       1
                                 4                                                                            4                                                                             4
                                         5                                                                            5                                                                          5
                                                                       2                                                                      2                                                                       2                                                                           5       5                                                      5       5                                                                5       5
                                                                                                                                                                                                                                                                         2                                                                 2                                                                       2
scene 953




                                                                                                                                                                                                                                           scene 857




                                                                                                                                                                                                                                                                                                      1                                                              1                                                                        1
                                                                                                                                                                                                                                                                                      2                                                              2                                                                        2

                                                     34                                                                       43                                                                          4
                                                                                                                                                                                                      3                                                                                                                                                                                                                         3
                                                      5       3                                                               5       3                                                                5      3                                                                               4                                                      4
                                                              2                                                                       2                                                                       2                                                                      34                                                          343                                                                        3 34 4
                                                      2                                                                                                                                               2                                                                                                                                          33
                                                                                                                                      2                                                                                                                                          33 3                                                                                                                                            3



            ADE/FDE 1.12/2.18                                                          ADE/FDE 1.54/1.43                                                          ADE/FDE 0.94/1.99                                                                    ADE/FDE 1.02/1.15                                                         ADE/FDE 0.80/0.70                                             ADE/FDE 0.57/1.73
                           5                                                                         5                                                                             5


                       4                                                                         4                                                                             4



                           4                                                                         4                                                                             4
                                                                                                                                                                                                                                                                                                                             1                                                           1                                                                        1
scene 417




                                                                                                                                                                                                                                           scene 102




                                                              1                                                                    1                                                                          1                                                                                                          5                                                           5                                                                        5
                               3                                                                           3                                                                            3                                                                                    3
              3                                                                          3                                                                            3                                                                                                                                                                                                                                                 3
                  2        5                                                       1         2       5 5                                                      1           2        5                                             1                                           3                3                                                3 3                                                                     3
                       5                                                                                                                                                           5                                                                                                      3   4       2
                                                                                                                                                                                                                                                                                                                                                         33 4        2
                                                                                                                                                                                                                                                                                                                                                                                                                                  33 4        2
                           2 2                                                                           22                                                                            22

                                                                                                                                                                                                                                                                                                           4                                                             4                                                                        4
                                                                                                                                                                                                                                                                                                                     1                                                           1                                                                        1

                                                                                                                                                                                                                                                                                                               5                                                             5                                                                        5
            ADE/FDE 0.57/0.71                                                          ADE/FDE 0.45/0.36                                                          ADE/FDE 0.30/0.30                                                                    ADE/FDE 0.74/1.22                                                 2       ADE/FDE 0.62/0.78                                   2         ADE/FDE 0.44/0.63                                              2



                      best of 20 (team A, B)                                                     20 hypotheses                                                         true future                                                                                   best of 20 (team A, B)                                                20 hypotheses                                               true future



Figure 23. All 20 futures of a pass receiver and its nearest oppo-                                                                                                                                                                         Figure 24. All 20 futures of a pass receiver and its nearest oppo-
nent on three NBA plays.                                                                                                                                                                                                                   nent on three further NBA plays.




                                                                                                                                                                                                                                     26
                                                                                                                                                                                                                                                                                                                                  6                                                                                  6                                                                                 6

                                                                                                                                                                                                                                                                                                                  5                                                                                 5                                                                                  5

                             Social-Mamba                                                                     MoFlow                                                                    H²Flow                                                                                    4
                                                                                                                                                                                                                                                                                      Social-Mamba
                                                                                                                                                                                                                                                                                         1
                                                                                                                                                                                                                                                                                                                                                                         4
                                                                                                                                                                                                                                                                                                                                                                             MoFlow
                                                                                                                                                                                                                                                                                                                                                                               1
                                                                                                                                                                                                                                                                                                                                                                                                                                                            4
                                                                                                                                                                                                                                                                                                                                                                                                                                                                H²Flow
                                                                                                                                                                                                                                                                                                                                                                                                                                                                   1


                                                                                                                                                                                                                                                                                                                                  3                                                                                  3                                                                                 3
                                                                                                                                                                                                                                                                                                                                               3                                                                                  3                                                                             3
                                                         8                                                                                                                                                                                                                    2                       8                                                              2                      8                                                           2                      8
                                     3
                                     10            5
                                                  10
                                                  11                                                                  3
                                                                                                                      10       811
                                                                                                                                 5
                                                                                                                                10                                                                3
                                                                                                                                                                                                  10         510
                                         1       81                                                                            81                                                                          8811                               11                                  9                                   11                                                 9
                                                                                                                                                                                                                                                                                                                                                                         5                               11                                                 9
                                                                                                                                                                                                                                                                                                                                                                                                                                                            5                                                                        5
                                         72                       7       9                                               72    1           7       9                                                 72
                                                                                                                                                                                                             11          7       9                                                                            4                                                                                 4                                                                                  4
                                                     18                                                                         18                                                                           18
         scene 195




                                                                                                                                                                                                                                                                  scene 178
                                                                                                                                                                                                                                                                                                  6                                                                                        6                                                                               6
                                     3                        6       4                                               3                  6      4                                                 3                    6     4                                          2                                                                                       2                                       1                                          2
                             5            4                                                                   5            4                                                            5              4                                                                                                                                                                                                                                                                                           1
                                         11           2                                                                   11        2                                                                 11         2                                                      9                                                 8   1                        7        9                                           8                             7        9                                           8                        7
                                                                                                                                                                                                                                                                                                                                      1                                                                                  1                                                                             1
                                                             9                                                                          9                                                                            9                                                                                                                        10                                                                                 10                                                                            10
                                                                                                                                                                                                                                                                                                                      7                                                                                 7                         10                                                       7                   10
                                                                                                                                                                                                                                                                                      10                                      10                                             10                                                                                 10
                                 6                           2                                                    6                     2                                                     6                      2
                                                                                                                                                                                                                                                                                                              11                                                                                    11                                                                                 11
                         ADE/FDE 1.91/4.53                                                                ADE/FDE 1.13/1.24                                                         ADE/FDE 0.41/0.51                                                                         ADE/FDE 2.23/4.06                                                                      ADE/FDE 2.12/4.29                                                                  ADE/FDE 1.44/2.54
                                                                          11                                                                        11                                                                           11                                               3                                                                                      3                                                                                  3
                                                                                                      9                                                                         9                                                                       9
                                                      9                                                                             9                                                                            9
                                                  1                                          6110                               1                                      6110                                 1                                       6110
                                                                                               8 5 10                                                                    8 5 10                                                                       8 5 10
                                                                                                 7 84                                                                      7 84                                                                         7 84
                                                                                                      37                                                                        37                                                                           37
                                                     6                                                                          6                                                                            6                                                                                                                            10                                                                                                                                                               10
                                                                                                                                                                                                                                                                          4                                                                   10                 4                                                            10                    4                                                       10
                                                                               4                                                                             4                                                                            4                                                                                                                                                                                  10
         scene 84




                                                                                                                                                                                                                                                                  scene 29
                                                                                                                                                                                                                                                                                                      5                                                                                     5                                                                                  5
                                                                                             3                                                                         3                                                                            3                                                                                                                                                                                                                              5
                                                                                                                                                                                                                                                                                                          5                                                                                     5
                                                                                        11                                                                        11                                                                           11                                                         9                                                                                     9                                                                                  9
                                                                          5                                                                                                                                                                                                                       8                                                                                        8                                                                               8
                                                                                                                                                         5                                                                             5
                                                                               2        25                                                                   2 25                                                                     22 5                                2           5                                                                          2           5                                                                      2           5
                                                                                                                                                                                                                                                                                                                          3                                                                                 3                                                                                  3

                                                                                                                                                                                                                                                                                                      5                                                        11                           5                                                     11                           5                                                11
                                                                                                                                                                                                                                      1                                                                       1                                                                                     1
                                                                                                                                                                                                                                                                         8                                                        3                              8                                                   3                              8               3
                         ADE/FDE 1.80/5.29                                                                ADE/FDE 1.67/4.22                                                         ADE/FDE 0.99/2.38                                                                     4 ADE/FDE 21.16/2.861
                                                                                                                                                                                                                                                                          9      6
                                                                                                                                                                                                                                                                                          9
                                                                                                                                                                                                                                                                                                                                                                 4 ADE/FDE 21.22/2.581
                                                                                                                                                                                                                                                                                                                                                                 9      6
                                                                                                                                                                                                                                                                                                                                                                                  9                                                                                  9
                                                                                                                                                                                                                                                                                                                                                                                                                                                    4 ADE/FDE 20.79/1.74
                                                                                                                                                                                                                                                                                                                                                                                                                                                    9     6
                                                                                                                                                                                                                                                                                                                                                                                                                                                                        1
                                                                                                                                                                                                                                                                                      11                                                                                     11                                                                                 11
                                                                                                                                                                                                                                                    1                                      1 10                                                                                   1 10                                                                               10
                                                                                                                                                                                                                                                                                                  6                                       11                                            6                                    11                                            6                               11
                                                                                                                                                                                                                                                                                                                  2                                4                                                    2                             4                                                 2                           4
                                                                                                                                                                                                                                                                     2 1057                                                                                    2 1057                                                                             2 1057
                                             91                                                                            91                                                                          91                                                                                                                                                  3                                                                                  3                                                                             3
                                         8                                                                                8                                                                           8 91                                                                                    7                                                                                  11 7                                                                               11 7                                                                 11
                                                                                                                                                                                                                                                                                                  8                                       4                                             8                                    4                                             8                               4
                                                                                                                               91                                                                                                                                             8                               1                                                      8                          1                                                       8                          1
                                                 9            1                                                                                                                                                                                                               9                                                                                      9                 7                                                                9
         scene 753




                                                                                                                                                                                                                                                                  scene 476
                                                                                                                                                                                                                                                                                  10 7                7
                                                                                                                                                                                                                                                                                                      7                       6                                          10 7               7                   66                                          10 7               7
                                                                                                                                                                                                                                                                                                                                                                                                                                                                               7                   6 6
                                                                          57                                                                        57                                                                           57                                                                                           6

                  4                          9                                                    4                        9                                                4                          9                                                                                   6                                                                                       6                                                                                  6
    11                                                                             11                                                                        11
6            10                                                                6                 10                                                      6                 10
    3                                                                              3                                                                         3
                3                                                                                 3                                                                         3
               8 4                                        2                                      8 4                                 2                                     8 4                                     2
                         ADE/FDE 1.77/6.33                                                                ADE/FDE 1.14/4.44                                                         ADE/FDE 0.69/2.20                                                                         ADE/FDE 0.86/1.40                                                                      ADE/FDE 1.01/1.53                                                                  ADE/FDE 0.59/1.71
                 2 11                                                                             2 11                                                                      2 11
                     6                                                                                6                                                                         6
                         1       best of 20 (team A, B)
                                 5                                                                        1       5   20 hypotheses                                                 1       true
                                                                                                                                                                                               5 future                                                                                           best of 20 (team A, B)                                                                        20 hypotheses                                                       true future



         Figure 25. All 20 futures of a pass receiver and its nearest oppo-
                                                          10
                                                          7                                                                          10
                                                                                                                                     7                                                                             10
                                                                                                                                                                                                                   7
                                                                                                                                                                                                                                                                  Figure 26. All 20 futures of a pass receiver and its nearest oppo-
         nent on three NFL plays.                                                                                                                                                                                                                                 nent on three soccer plays.


                         ETH sequence 25                                                                                  Hotel sequence 53                                                                                  Univ sequence 861                                                                                Zara1 sequence 273                                                                                          Zara2 sequence 317
         Social-Mamba




                             ADE/FDE 1.50/3.80                                                                            ADE/FDE 0.15/0.26                                                                                  ADE/FDE 0.31/0.97                                                                                ADE/FDE 0.16/0.46                                                                                           ADE/FDE 0.09/0.22
         MoFlow




                             ADE/FDE 0.79/1.57                                                                            ADE/FDE 0.25/0.57                                                                                  ADE/FDE 0.26/0.79                                                                                ADE/FDE 0.19/0.25                                                                                           ADE/FDE 0.12/0.21
         H²Flow (ours)




                             ADE/FDE 0.59/1.36                                                                            ADE/FDE 0.06/0.05                                                                                  ADE/FDE 0.15/0.38                                                                                ADE/FDE 0.07/0.17                                                                                           ADE/FDE 0.05/0.09


                                                                           past, then the best of 20 over the two                                                                                                    20 hypotheses                                                            true future                                                                    other pedestrians; badge: ADE / FDE (m) of the best of 20



         Figure 27. All 20 futures of two pedestrians who walk together on one test sequence of each ETH-UCY subset, on the camera frame:
         Social-Mamba, MoFlow, and H2 Flow (rows). Hairlines: the 20 futures of each pedestrian; beads: the best of the 20 for the two together,
         with its ADE/FDE (m) in the badge; dashed line ending in a ring: true future; gray lines: the other pedestrians.



                                                                                                                                                                                                                                                            27
