<!-- source: library/preprints/arXiv/2026/2026 - What Matters for Predicting the Next Tennis Shot Local Context and Multi-Attribute Modeling - Li et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.35059 -->
<!-- authors: Qizhe Li, Junbiao Lu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-11-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling

                                                   What Matters for Predicting the Next Tennis Shot? Local Context and
                                                                       Multi-Attribute Modeling
                                                                                               Qizhe Li1,2 , Junbiao Lu3
                                                                                    1
                                                                                        The Chinese University of Hong Kong, Shenzhen
                                                                                           2
                                                                                             Shenzhen Research Institute of Big Data
                                                                                                3
                                                                                                  City University of Hong Kong


                                                                     Abstract                                             Recent History         Current State                        Phase
arXiv:2611.35059v1 [cs.LG] 25 Nov 2026




                                                                                                                                                                                      Serve
                                                                                                                                                                                      Return
                                           Understanding how tennis players select their next shot is fun-                                                                t=4          Rally
                                                                                                                   Et−4     Et−3   Et−2   Et−1
                                           damental to characterizing their behavior during competitive
                                           matches. Each shot emerges from an evolving sequence of in-
                                           teractions, yet predicting a player’s response from recorded                                                          Next shot to predict
                                           match events remains challenging: the predictive value of                                                             Serve    Direction

                                           preceding exchanges is not well understood, while shot at-                                                                     Stroke

                                           tributes exhibit dependencies that vary across serving, re-                                                           Return   Direction
                                                                                                                                                                          Depth
                                           turning, and rallying. In this work, we investigate how local                                                         Rally    Stroke
                                                                                                                                                                          Direction
                                           interaction history informs multi-attribute next-shot predic-
                                           tion and how such dependencies can be modeled probabilis-
                                           tically. Through analysis of contextual information, we find
                                           that recent interactions provide substantial predictive value
                                                                                                                 Figure 1: Multi-attribute next-shot prediction in tennis. Given
                                           beyond the current playing state, with more benefits con-             the pre-contact state, preceding interactions within the cur-
                                           centrated within a short history window. Building on this             rent point, and known playing phase, the predictor estimates
                                           finding, we propose HITinnes, a history-informed predictor            distributions over the applicable shot attributes: direction for
                                           that integrates interaction-aware event representations with          serves; stroke, direction, and depth for returns; and stroke
                                           phase-dependent conditional modeling. The framework fur-              and direction for rallies.
                                           ther accommodates incomplete annotations through factor-
                                           wise supervision and produces target-level distributions via
                                           exact marginal inference. Experiments on professional men’s-
                                                                                                                 vary across playing phases: serve prediction concerns di-
                                           singles match records demonstrate that HITinnes outperforms
                                           statistical, neural, and alternative multi-attribute predictors,      rection; return prediction involves stroke type, direction, and
                                           reducing Macro-NLL by 2.96% relative to independent pre-              depth; and rally prediction involves stroke type and direction.
                                           diction heads while improving Macro-F1. Further analyses              Such phase-dependent, multi-attribute prediction provides a
                                           reveal the contributions of interaction representation, partial-      finer characterization of shot-selection behavior than a single
                                           label learning, and probabilistic inference, offering empirical       action label.
                                           insights into how temporal context and attribute dependencies            A fundamental question is what information makes the
                                           shape the predictability of tennis shot behavior.                     next shot predictable. Sequential event models have demon-
                                                                                                                 strated the value of historical observations for forecasting
                                         Keywords: Tennis Shot Prediction; Sequential Event Mod-                 subsequent events (Mei and Eisner 2017; Zhang et al. 2020).
                                         eling; Sports Analytics.                                                In racket sports, existing approaches incorporate rally pro-
                                                                                                                 gression, player characteristics, spatial information, and in-
                                                              1     Introduction                                 teraction history to predict future actions (Fernando et al.
                                         A tennis rally unfolds through a sequence of interactions,              2020; Wang et al. 2022; Chang, Wang, and Peng 2023; Pu
                                         where each shot responds to preceding exchanges and shapes              and Zha 2026). However, these approaches differ in their
                                         the context for the next action. Understanding and anticipat-           available observations and prediction objectives, making it
                                         ing these shot choices is important for characterizing player           difficult to distinguish the contributions of individual contex-
                                         behavior and identifying patterns in competitive play. Yet              tual sources. In particular, how much recent shot interactions
                                         a player’s next shot is not determined by the current situa-            contribute beyond the current playing state, whether player
                                         tion alone: preceding interactions may reveal how the rally             identities provide additional information, and how far useful
                                         has developed, while multiple actions remain plausible be-              temporal dependencies extend remain important questions.
                                         fore contact. This motivates a probabilistic view of next-shot          Characterizing these contributions under a common obser-
                                         prediction, in which the objective is to estimate the distri-           vational setting can provide an empirical basis for selecting
                                         butions of possible shot attributes from observable match               and representing the context used in next-shot prediction.
                                         information. As illustrated in Fig. 1, the prediction targets              Beyond identifying informative context, a second chal-
lenge lies in modeling the attributes of the forthcoming shot.         tive performance on professional tennis records through
Stroke type, direction, and depth describe different aspects of        comparisons with statistical, neural, and alternative multi-
an action, yet their distributions may be statistically depen-         attribute predictors, together with controlled analyses of
dent. Predicting each attribute independently overlooks these          representation, supervision, and inference.
relationships, while treating every complete attribute combi-
nation as a distinct class directly parameterizes a larger joint                       2    Related Work
output space. Conditional factorization offers an alternative
representation of dependent categorical outputs through suc-        Sequential Modeling and Shot Prediction Sequential
cessive conditional distributions (Read et al. 2009; Dem-           prediction models capture dependencies among preceding
bczyński, Cheng, and Hüllermeier 2010). In tennis, this mod-        observations to anticipate subsequent events. Neural event
eling problem is further complicated by phase-specific pre-         models and attention-based architectures provide flexible
diction targets and incomplete event annotations. An effec-         mechanisms for representing such dependencies (Mei and
tive predictor must therefore connect historical context with       Eisner 2017; Vaswani et al. 2017; Zhang et al. 2020). In
a coherent distribution over the attributes applicable to each      racket sports, memory-based models predict tennis shot loca-
phase, while accommodating partially observed training la-          tions from rally history (Fernando et al. 2020), Transformer-
bels and uncertainty in intermediate attribute predictions.         based approaches model tennis shot attributes (Pu and Zha
   Together, these challenges raise a central research ques-        2026), and ShuttleNet combines rally progression with player
tion: How can local temporal dependencies be identified             characteristics for badminton stroke forecasting (Wang et al.
and used for structured probabilistic forecasting of the            2022). Further studies incorporate player interactions and
next tennis shot? To address this question, we first conduct a      spatiotemporal information for action and movement fore-
controlled analysis of contextual information, examining the        casting (Chang, Wang, and Peng 2023; Ibh, Graßhof, and
incremental predictive value of the current playing state, re-      Hansen 2024). These approaches highlight the importance
cent shot history, and player identities. History-window and        of interaction history, while differences in input information
lag-wise analyses further characterize the temporal scope           and prediction protocols motivate a controlled examination
of useful information. These findings guide the selection of        of which contextual observations contribute most to next-
a compact history representation for HITinnes, a history-           shot prediction.
informed multi-attribute shot predictor. HITinnes encodes           Multi-Attribute Prediction and Tennis Analytics Pre-
preceding events through interaction-aware features and tem-        dicting multiple related attributes can be approached through
poral modeling, integrating their representations with the          independent classifiers, joint categorical models, or condi-
current pre-contact state. It then constructs phase-dependent       tional probability factorization. Autoregressive density esti-
joint distributions through conditional factors, supporting         mation and probabilistic classifier chains establish ways to
factor-wise learning from incomplete annotations and exact          represent output dependencies (Germain et al. 2015; Read
marginal inference over unknown upstream attributes.                et al. 2009; Dembczyński, Cheng, and Hüllermeier 2010),
   We evaluate the proposed framework using profes-                 while the relevance of these dependencies depends on the
sional men’s-singles records from the Match Charting                prediction objective (Dembczyński et al. 2012). In tennis,
Project (Sackmann 2013). The contextual analysis re-                notational analysis and event-level datasets support the study
veals substantial predictive information in recent interac-         of shot patterns and player behavior (Martínez 2018; Torres-
tions beyond the current playing state, with most history-          Luque et al. 2018; Acha, Kosters, and Vis 2010; Sackmann
window gains captured within four preceding contacts. Under         2013; Zhao et al. 2025). Complementary approaches use
matched evaluation conditions, HITinnes achieves improved           spatial tracking and tactical visualization to analyze interac-
multi-attribute prediction performance, reducing Macro-             tions and playing strategies (Wei et al. 2013; Kovalchik et al.
NLL by 2.96% relative to independent prediction heads while         2020; Wu et al. 2022, 2023). In table tennis, video-based tech-
also improving Macro-F1. Further comparisons and compo-             nique recognition combines visual observations with contex-
nent analyses provide insights into the roles of interaction-       tual knowledge (He et al. 2024). HITinnes addresses phase-
aware representation and structured probabilistic modeling          dependent, multi-attribute prediction from categorical shot
in next-shot prediction.                                            records, enabling us to examine how conditional modeling
   Our main contributions are summarized as follows:                of attribute relationships complements informative temporal
 • Predictive context characterization. We systematically           context.
   investigate the predictive contributions of the current
   playing state, local shot interactions, and player identities,                 3    Problem Formulation
   characterizing the effective temporal scope and lag-wise
   sensitivity of historical information.                           Prediction Setting and Context We consider a tennis
                                                                    point as an ordered sequence of shot events (E0 , . . . , ET ),
 • Structured probabilistic forecasting. We develop                 where T is the final contact index. At each contact t, the task
   HITinnes, integrating interaction-aware history represen-        is to predict the forthcoming shot using only information
   tations with phase-dependent conditional distributions,          available before that contact.
   partial-label learning, and exact marginal inference for            Let St denote the observed pre-contact state, including
   dependent shot attributes.                                       surface, point/game/set score, serve attempt, rally position,
 • Empirical evaluation and insights. We evaluate predic-           and serving role, and let ϕt ∈ {serve, return, rally} denote
the known shot phase. The preceding k events form a local
history                                                                           1.10                                        1.10




                                                                    Macro-NLL ↓




                                                                                                                Macro-NLL ↓
                (k)
             Ht = (Emax(0,t−k) , . . . , Et−1 ),                                  1.04       ΔNLL
                                                                                             −0.130                           1.04
which is reset at each point boundary. Acting-player and op-
ponent identities, denoted by Pt and Ot , are also considered                     0.98
as candidate contextual information. The available context                                                                    0.98
               (k)           (k)                                                  0.92
is therefore Xt = (St , Ht , Pt , Ot , ϕt ), from which dif-                             S   +H   +P   +O                            0     1   2   4   8 16
ferent input configurations are evaluated. All current-shot
                                                                                             Context                                     History length k
attributes and subsequent outcomes are excluded from the
prediction inputs.
                                                                                  (a) Context gains.                      (b) History window.
Phase-Dependent Prediction Targets The next shot is
represented by multiple categorical attributes whose appli-                          Figure 2: Predictive value of local context.
cability depends on the current phase. Let Rt , Dt , and Zt
denote stroke type, direction, and return depth, respectively.
The phase-specific action is defined as                           one sample standard deviation (SD) across three seeds. Re-
                  serve                                          cent history provides the largest incremental improvement.
                 Dt       ,        ϕt = serve,                   Adding preceding contacts reduces Macro-NLL from 1.0928
           At = (Rt , Dt , Zt ), ϕt = return,             (1)     to 0.9631, corresponding to an 11.9% relative reduction. In-
                 
                    (Rt , Dt ),     ϕt = rally.                   corporating player and opponent identities yields smaller ad-
                                                                  ditional improvements, reaching 0.9465 and 0.9427, respec-
The attributes are categorical with phase-specific vocabular-     tively. These results indicate that recent interactions pro-
ies, yielding six prediction targets across the three phases.     vide substantial predictive information beyond the current
Some applicable attributes may be unannotated, and such           state under the evaluated context configurations. Accord-
missing labels are excluded from the corresponding super-         ingly, HITinnes uses the current state and local shot history
vised objectives and evaluations through the corresponding        as its prediction context.
observation masks.
   Let Ct denote an input configuration formed by select-         Effective Temporal Scope We next examine how predic-
                                                 (k)              tive performance changes as the historical context is ex-
ing components of the candidate context Xt , and let θ
                                                                  tended. Using a development subset drawn exclusively from
denote the trainable model parameters. Our goal is to esti-
                                                                  the training partition, we evaluate a sequence of candidate
mate the conditional distribution pθ (At | Ct ) and the asso-
                                                                  history lengths while keeping the prediction targets and
ciated marginal distributions of its attributes. HITinnes uses
             (k⋆ )                                                model configuration fixed. As shown in Fig. 2(b), Macro-
Ct = (St , Ht , ϕt ), where k ⋆ is selected through temporal-     NLL decreases sharply when the first few preceding con-
context analysis. The resulting model characterizes the distri-   tacts are introduced, while additional history yields dimin-
bution of observed shot choices conditioned on the available      ishing improvements. The predictive benefit largely saturates
pre-contact information.                                          around four preceding contacts.
                                                                     We therefore select k ⋆ = 4 as a compact operating horizon
       4    Predictive Value of Shot Context                      for HITinnes. This selection is based on the development-
Before developing the prediction model, we investigate how        subset screen, independently of the formal held-out test
observable context contributes to next-shot prediction. Our       matches. The resulting horizon balances the predictive value
study examines the incremental value of different information     of recent interactions against the inclusion of increasingly
sources, the effective temporal scope of shot history, and        distant events.
prediction sensitivity to individual historical events.
                                                                  Sensitivity to Historical Lags To further characterize the
Incremental Value of Context We first compare four                temporal distribution of predictive information, we examine
nested input configurations under matched model capac-            how a fitted history model responds to perturbations at differ-
ity and training settings. Starting from the pre-contact          ent lag positions. Lag occlusion removes a selected historical
state (MS ), we progressively incorporate recent shot his-        event and compacts the remaining sequence, whereas condi-
tory (MH ), acting-player identity (MP ), and opponent iden-      tional permutation exchanges complete event tokens among
tity (MP O ). The incremental contribution of each infor-         samples matched by prediction phase and lag-specific ac-
mation source is measured by the reduction in Macro-              tor role. Both analyses keep the model parameters fixed and
NLL, which equally averages the negative log-likelihood           measure the resulting increase in Macro-NLL.
across six phase-specific prediction targets. Identity-specific      Prediction is considerably more sensitive to recent interac-
residual effects are regularized by training support using        tions. Permuting the immediately preceding event increases
g(n, τ ) = n/(n + τ ), where n is the corresponding player        Macro-NLL by 0.2837 nats, compared with 0.0015 nats at lag
or opponent’s training-contact count. We use τ = 5000 for         four. Occlusion exhibits the same ordering, with increases of
both identity residuals.                                          0.2779 and 0.0055 nats, respectively. Occlusion also changes
   In Fig. 2(a), S, +H, +P, and +O denote the successive state,   the positions of retained events. The consistent sensitivity or-
history, player, and opponent configurations. Error bars show     dering across both perturbations supports the importance of
the nearest interaction.                                          Temporal Encoding and Context Fusion A causally
    Together, these findings characterize localized temporal      masked Transformer maps the retained within-point contacts
dependence in the evaluated shot sequences. A compact his-        to a history summary zt ∈ Rde . Context fusion combines this
tory captures most of the observed predictive gain, and the       summary with the current state to produce ht ∈ Rdh . The di-
fitted model is most sensitive to the nearest contacts. These     mensions and sequence-mask implementation are specified
observations motivate the history-conditioned representation      in Section 6.2.
developed in the following section.                                  Let ℓt = max(0, t − k ⋆ ). The history encoder Enchist
                                                                  produces a summary that is fused with the current pre-contact
  5    History-Informed Shot Prediction with                      state.
                     HITinnes                                                                                          
                                                                     zt = LastValid Enchist (START, eℓt , . . . , et−1 ) ,
Motivated by the predictive value of local interactions iden-                                                              (4)
tified in Section 4, we develop HITinnes, a History-Informed         ht = Fθ Emb(St , ϕt ), zt ,
model for multi-attribute tennis shot prediction. HITinnes en-
codes preceding shot interactions together with the current       where LastValid extracts the final valid encoded position and
pre-contact state and models the next shot through phase-         Fθ denotes the context-fusion network. For the first contact,
dependent conditional distributions. As illustrated in Fig. 3,    the START token supplies the historical representation.
the framework integrates interaction-aware history represen-         The fused vector ht combines the current playing con-
tation, conditional action modeling, and probabilistic learn-     text with preceding shot interactions. It is shared across
ing and inference.                                                all prediction targets, providing a common representation
                                                                  from which the phase-dependent action distribution is con-
5.1   Interaction-Aware History Representation                    structed. The target-wing configuration also embeds acting-
HITinnes summarizes the preceding k ⋆ contacts into a repre-      player and opponent handedness in the current state. The
sentation of local shot interactions. While the original event    pressure variant additionally concatenates serve side, game-
records describe individual shot attributes, their interpreta-    pressure category, set-pressure category, and a tiebreak in-
tion can depend on the relationship between the acting player     dicator into this state embedding before Fθ . Game pressure
and the receiver. We explicitly encode this relationship before   distinguishes ordinary play, deuce, and server/receiver game-
aggregating the historical events.                                point or tiebreak-point states. Set pressure identifies whether
                                                                  either player can close the set. These features are computed
Receiver-Relative Encoding We preserve the charted di-            from pre-contact scores.
rection di and derive its receiver-relative target wing using
the mapping ρ.                                                    5.2   Phase-Dependent Conditional Prediction
  wi = ρ(di , qi ),   wi ∈ {FH, BH, middle, unknown},             Given ht , HITinnes estimates a distribution over the action at-
                                                           (2)    tributes applicable to the current phase. Independent predic-
where qi is receiver handedness, and FH and BH denote fore-       tion heads model each attribute separately, while a flat joint
hand and backhand. For lateral direction code 1, the mapping      classifier assigns probabilities to complete action combina-
yields FH for a right-handed receiver and BH for a left-          tions. We instead use conditional factorization to represent
handed receiver. Code 3 reverses these assignments. Code          dependencies among attributes through reusable conditional
2 maps to middle regardless of handedness. Serve-specific         prediction components.
codes and unresolved combinations of direction and hand-
edness map to unknown. Their original direction remains           Conditional Action Factorization Following the action
available through di , while ρ adds receiver-relative categor-    definition in Eq. 1, the serve phase is represented by a di-
ical semantics.                                                   rection distribution. Let r, d, and z denote candidate stroke,
   For each preceding event, xi contains stroke, depth, phase,    direction, and depth categories. The return and rally joint
serve number, and six charted modifiers comprising ap-            distributions are factorized as
proach, serve-and-volley, court position, net-cord contact,
drop-volley indication, and fault type. We concatenate their              pret                  ret         ret
                                                                           θ (r, d, z | ht ) = pθ (r | ht )pθ (d | r, ht )
embeddings with those of di , wi , and actor role ri , which                                  · pret
                                                                                                 θ (z | r, d, ht ),           (5)
indicates whether the historical actor is the current target
                                                                            pral               ral         ral
                                                                             θ (r, d | ht ) = pθ (r | ht )pθ (d | r, ht ).
player or opponent. A learned projection We maps these
feature embeddings into a shared event space.                     Serve direction is modeled directly as pser
                                                                                                            θ (d | ht ). Here ret,
            ei = We [ Emb(xi )∥ Emb(di )∥                         ral, and ser denote return, rally, and serve, respectively.
                                                           (3)       For return, the stroke distribution is conditioned on the
                      Emb(wi )∥ Emb(ri )] + pi ,
                                                                  contextual representation, direction additionally depends on
where Emb denotes learned categorical embeddings, ∥ de-           stroke, and depth depends on both stroke and direction. Rally
notes concatenation, ei ∈ Rde , and pi is a learned positional    follows a corresponding two-attribute factorization. This or-
embedding within the retained history. The resulting event        dering specifies statistical dependence within a single action.
token combines the recorded action, its interaction-relative      The attribute order is a modeling factorization of the con-
semantics, and its position in the local sequence.                temporaneous shot attributes.
  Preliminary Study                                                                HITinnes
                                            Interaction-Aware Representation & Phase-Dependent Prediction                    Learning & Inference
           Context Contribution
                                                                                                                                       Training
            Effective Scope



            Lag Sensitivity                                                                                              •   Supervise eligible conditional
                                                                                                                             factors
                                                                                                                         •   Mask unobserved targets
         Design Choices                                                                                                                Inference
✅ Use local shot history.

✅ Set a compact window

✅ Model interaction-aware context                                                                                    •       Integrate over upstream attributes
                                                                                                                             to preserve predictive uncertainty



Figure 3: HITinnes framework. The preliminary study selects the history horizon. Receiver-relative event encoding and a causal
sequence encoder summarize the retained contacts, which are fused with the pre-contact state. Phase-specific conditional factors
support partial-label learning and exact marginal prediction.


   Each factor is implemented as a categorical prediction                    factor receives supervision when both direction and its con-
head. The first factor receives ht , whereas downstream fac-                 ditioning stroke are observed. For factors with no upstream
tors additionally receive embeddings of their upstream at-                   attributes, the empty product in Eq. 7 equalsP one.
tributes. For example, the direction logits are                                 For a minibatch B, define NB,j =             t∈B me t,j and
                    ℓϕD (r, ht ) = WD
                                    ϕ       ϕ
                                      [ht ∥vR (r)] + bϕD ,         (6)       JB = {j | NB,j > 0}. Here NB,j counts eligible obser-
                                                                             vations for target j, and JB contains the targets with eligible
for ϕ ∈ {return, rally}, where r is a stroke category, ℓϕD is                minibatch labels. The target-balanced conditional negative
                                  ϕ
the vector of direction logits, WD   and bϕD are learned pa-                 log-likelihood is
               ϕ
rameters, and vR (r) is the phase-specific stroke embedding.                                      1 X 1 X
The return-depth factor analogously receives embeddings of                           LB (θ) =                       me t,j
                                                                                                |JB |      NB,j
both stroke and direction.                                                                            j∈JB      t∈B                      (8)
   Applying softmax to each head yields normalized condi-
                                                                                                    h                            i
                                                                                                  · − log pϕθ t (at,j | ht , at,P(j) ) .
tional probabilities. Their product defines a normalized joint
distribution for each phase. The conditional heads represent
                                                                             Here at,j is the observed value of target j, and at,P(j) collects
relationships among output attributes and share prediction
                                                                             its observed upstream values. The objective balances eligi-
components across action combinations.
                                                                             ble conditional likelihoods across the available targets and
5.3      Partial-Label Learning and Marginal                                 preserves factor-wise supervision from partially annotated
                                                                             events.
         Inference
The conditional structure supports different uses of attribute               Exact Marginal Inference At prediction time, HITinnes
information during training and prediction. Observed up-                     propagates upstream uncertainty into each target distribution
stream attributes provide conditioning values for eligible                   through exact marginalization of the phase-specific joint dis-
factors during learning. At inference, the model integrates                  tribution.
uncertainty over possible upstream values through its condi-                                        X ϕ
tional distribution.                                                                    p̄t,j (a) =  pθ t (at,j = a, at,−j | ht ),      (9)
                                                                                                  at,−j
Partial-Label Supervision The event records contain par-
tially annotated shots. HITinnes uses the available labels to                where a is a candidate value of target j, and at,−j denotes
supervise eligible conditional factors. A factor contributes to              the remaining phase-applicable attributes.
the training objective when both its target and the upstream                    For return depth, the marginal sums over all stroke and
attributes on which it conditions are annotated.                             direction combinations for each depth category z.
   Let mt,j indicate whether target j is applicable and ob-                                         X
served at contact t, and let P(j) denote the upstream at-                               p̄t,Z (z) =      pret          ret
                                                                                                          θ (r | ht )pθ (d | r, ht )
tributes required by its conditional factor. The effective su-                                      r,d                              (10)
pervision mask is                                                                                         ret
                                                                                                       · pθ (z | r, d, ht ).
                                 Y
                  me t,j = mt,j        mt,q .               (7)              Since the action spaces are finite and categorical, the required
                                       q∈P(j)                                sums can be evaluated exactly. This produces normalized
For example, a return with observed stroke and direction but                 marginal probabilities for the six phase-specific targets while
missing depth can supervise its first two factors. The direction             preserving uncertainty across dependent action attributes.
                    6    Experiments                                Method                   Macro-NLL ↓         Macro-F1 ↑
6.1   Research Questions                                            Count-based predictors
We evaluate HITinnes through two research questions, fo-            Global frequency            1.1260              0.1525
cusing on predictive effectiveness and the contributions of         State frequency             1.1038              0.1802
its key modeling choices.                                           First-order Markov          1.0590              0.2277
  • RQ1: Prediction Effectiveness. How effectively does             Second-order Markov         1.0570              0.2304
    HITinnes predict multi-attribute shot distributions com-        Neural sequence predictors
    pared with existing statistical, neural, and structured pre-    MLP                    0.9170 ± 0.0009     0.2912 ± 0.0012
    diction approaches?                                             BiLSTM                 0.9170 ± 0.0003     0.2902 ± 0.0009
  • RQ2: Design Analysis. How do interaction-aware repre-           CNN–LSTM               0.9176 ± 0.0007     0.2907 ± 0.0011
    sentation, partial-label supervision, and probabilistic in-     Transformer            0.9158 ± 0.0008     0.2941 ± 0.0008
    ference contribute to prediction quality?                       Geometry–J1            0.9154 ± 0.0006     0.2945 ± 0.0008
                                                                    Output modeling alternatives
6.2   Experimental Setup                                            Independent heads      0.9203 ± 0.0030 0.2921 ± 0.0022
Dataset and Evaluation Protocols We use the men’s-                  Flat joint             0.9472 ± 0.0040 0.2850 ± 0.0027
singles records of the Match Charting Project (Sackmann             HITinnes              0.8931 ± 0.0030 0.3021 ± 0.0024
2013), containing 4.62 million valid shot events from 5,568
matches involving 705 players (2010–2026). All partitions                    Table 1: Overall prediction performance.
are match-disjoint, and predictions use only the pre-contact
state and preceding events within the current point. The pre-
liminary study uses 3,898/835/835 training/validation/test         6.3   Overall Prediction Performance
matches.
                                                                   Table 1 summarizes count-based predictors, neural sequence
Baselines and Implementation We compare HITinnes                   predictors, and output modeling alternatives. Within the
with count-based, neural, and alternative multi-attribute pre-     generic-predictor block, learned sequence representations
dictors. Count-based controls use global or state frequencies      improve likelihood over count-based controls, while the eval-
and first- or second-order Markov models. Neural controls          uated neural backbones have similar scores.
include a multilayer perceptron (MLP), bidirectional long             Within the matched output-model block, HITinnes obtains
short-term memory (BiLSTM) (Hochreiter and Schmidhuber             the lowest Macro-NLL and highest Macro-F1. Independent
1997; Schuster and Paliwal 1997), a convolutional neural net-      Heads uses the same history representation and encoder ar-
work followed by long short-term memory (CNN–LSTM),                chitecture, so this comparison evaluates the conditional out-
and Transformer (Vaswani et al. 2017). Output modeling             put design under controlled inputs. Flat Joint assigns sepa-
alternatives use independent heads and flat joint classifica-      rate scores to complete tuples. HITinnes shares conditional
tion. The archived Geometry–J1 reference uses the same en-         prediction components across action combinations. The fol-
riched inputs and Transformer encoder as the neural control        lowing analyses examine representation, supervision, and in-
but adopts a conditional decoder and a different checkpoint-       ference choices.
selection objective.                                                  Geometry–J1 and the standard Transformer show compa-
   HITinnes employs a two-layer causal Transformer (de =           rable performance under the enriched-input protocol. Their
64, four attention heads, feed-forward width 192) and a            mean Macro-NLL differs by approximately 0.0004 nats,
context-fusion network (dh = 128), with dropout 0.15 and a         compared with across-seed SDs of 0.0006 and 0.0008. The
four-contact history window. We train using AdamW (learn-          two configurations share the enriched inputs and encoder and
ing rate 3 × 10−4 , weight decay 10−4 , batch size 1,024) for      differ in their decoder and checkpoint objective.
up to 20 epochs with early stopping (patience 3). Matched
comparisons retain the input representation, encoder, and          6.4   Analysis of Modeling Choices
training budget, while varying the components under study.
Repeated experiments use three random seeds.                       Interaction-Aware Representation Figure 4(a) tracks
                                                                   Macro-NLL across cumulative input configurations. Adding
Evaluation Metrics Our primary metric is Macro-NLL,                categorical modifiers reduces NLL from 0.9508 to 0.9284.
which equally weights the six phase-specific prediction tar-       Receiver-relative target-wing encoding yields the largest fur-
gets:                                                              ther reduction, to 0.8931. Pressure context changes NLL to
                      6     P
                                                                   0.8935, so the target-wing configuration remains the likeli-
                  1 X − t mt,j log p̄t,j (at,j )
    Macro-NLL =                  P                ,    (11)        hood reference. Figure 4(b) shows the corresponding Macro-
                  6 j=1             t mt,j                         F1 values of 0.2809, 0.2878, 0.3021, and 0.3028. Pressure
where p̄t,j denotes the predicted target marginal and mt,j         thus provides a small classification gain while slightly in-
indicates an applicable, annotated target. We also report          creasing likelihood loss. Base, Mod., Wing, and Pr. denote
Macro-F1, averaged over classes within each target and then        basic history and the cumulative additions of modifiers, tar-
across the six targets. Evaluation masks are independent of        get wing, and pressure, respectively.
training prerequisite masks. Repeated results are reported as         The target-wing gain is consistent with interaction-relative
mean ± standard deviation.                                         semantics. The same charted direction can target differ-
                                                                                                        Serve direction        0.0020
                 0.95
                                                                    0.30                                  Return stroke           0.0100
   Macro-NLL ↓




                                                       Macro-F1 ↑
                 0.93                                                                                  Return direction                        0.0420
                                                                    0.29                                  Return depth                                  0.0570
                 0.91
                                                                                                           Rally stroke           0.0100
                 0.89                                               0.28                                 Rally direction                       0.0422
                        Base Mod. Wing   Pr.                               Base Mod. Wing   Pr.
                                                                                                                           0.00     0.02    0.04    0.06
                        Cumulative inputs                                  Cumulative inputs
                                                                                                                           ΔNLL (Independent Heads − HITinnes)
                 (a) Macro-NLL.                                      (b) Macro-F1.
                                                                                                            Figure 5: Target-wise gains of HITinnes.
                         Figure 4: Representation enrichment.
                                                                                                  turn direction (0.0420). Return and rally stroke each improve
  Configuration                          Macro-NLL ↓                       Macro-F1 ↑             by 0.0100, while serve direction changes by 0.0020. These
  Independent heads 0.9203 ± 0.0030   0.2921 ± 0.0022                                             six differences average to 0.0272 nats, matching the aggre-
  w/o partial labels  0.9032 ± 0.0032 0.2980 ± 0.0023                                             gate difference between independent heads and HITinnes in
  Greedy inference    0.8993 ± 0.0028 0.3017 ± 0.0021                                             Table 1.
  Full HITinnes      0.8931 ± 0.0030 0.3021 ± 0.0024                                                 The strongest gains occur for attributes modeled through
                                                                                                  downstream conditional factors, consistent with the intended
 Table 2: Ablation of supervision and inference strategies.                                       role of multi-attribute prediction. Serve direction is predicted
                                                                                                  directly from the context representation and shows the small-
                                                                                                  est difference. Red bars identify downstream conditional tar-
ent receiving wings depending on handedness. A separate                                           gets and gray bars identify directly predicted targets. The
three-seed fixed-decoder study supports the enriched in-                                          representation and target-wise comparisons report point es-
put bundle, reducing Macro-NLL from 0.9773 ± 0.0004                                               timates.
to 0.9154 ± 0.0006 and increasing Macro-F1 from 0.2745
to 0.2945. Its largest paired target-NLL reductions oc-                                                                    7    Conclusion
cur for return stroke (0.1926 ± 0.0014) and rally stroke                                          We investigated history-conditioned multi-attribute predic-
(0.1578 ± 0.0013). This repeated input comparison uses a                                          tion in tennis shot sequences. Controlled context analysis
separate protocol and changes multiple features together.                                         identified the predictive value of recent interactions and mo-
Partial-Label Learning and Marginal Inference We ex-                                              tivated a compact history window. Building on this finding,
amine the effects of partial-label supervision and exact                                          HITinnes combines interaction-aware history representation
marginal inference in Table 2. Both ablations increase Macro-                                     with phase-dependent conditional prediction, partial-label
NLL, indicating the benefit of the complete learning and                                          learning, and exact marginal inference. Empirical compar-
inference configuration.                                                                          isons support the effectiveness of this formulation, while
   Partial-label supervision. Incomplete action annotations                                       component studies further characterize the roles of input rep-
limit complete-tuple training but can still provide supervi-                                      resentation and probabilistic estimation. The findings char-
sion for individual conditional factors. Among 73,273 re-                                         acterize observed shot behavior in professional men’s singles
turn contacts in the training partition, 50,575 have complete                                     records, providing a basis for extending structured event pre-
return-action labels. Factor-wise supervision retains 22,492                                      diction to richer observations and broader player populations.
additional stroke labels and 19,231 additional direction labels
beyond complete-tuple supervision. This additional training                                                                    References
signal helps explain the improvement over the complete-tuple                                      Acha, A. T.; Kosters, W. A.; and Vis, J. K. 2010. Tactical
variant, which retains the same loss formulation and training                                     Analysis Modeling through Data Mining: Pattern Discovery
settings.                                                                                         in Racket Sports. In Proceedings of the International Con-
   Marginal inference. The greedy variant reuses the full                                         ference on Knowledge Discovery and Information Retrieval,
model checkpoint and conditions downstream predictions on                                         176–181.
the most likely upstream attributes. Exact marginalization av-                                    Chang, K.-S.; Wang, W.-Y.; and Peng, W.-C. 2023. Where
erages over the possible upstream outcomes to obtain each                                         Will Players Move Next? Dynamic Graphs and Hierarchical
target distribution. The lower Macro-NLL of exact marginal-                                       Fusion for Movement Forecasting in Badminton. In Pro-
ization supports propagating uncertainty across conditional                                       ceedings of the AAAI Conference on Artificial Intelligence,
factors.                                                                                          volume 37, 6998–7005.
Target-wise Prediction Gains Figure 5 shows the target-                                           Dembczyński, K.; Cheng, W.; and Hüllermeier, E. 2010.
specific difference ∆ NLLj = NLLInd.,j − NLLHITinnes,j .                                          Bayes Optimal Multilabel Classification via Probabilistic
Positive values favor HITinnes. The largest gain is for return                                    Classifier Chains. In Proceedings of the 27th International
depth (0.0570), followed by rally direction (0.0422) and re-                                      Conference on Machine Learning, 279–286.
Dembczyński, K.; Waegeman, W.; Cheng, W.; and Hüller-           Vaswani, A.; Shazeer, N.; Parmar, N.; Uszkoreit, J.; Jones,
meier, E. 2012. On Label Dependence and Loss Minimiza-          L.; Gomez, A. N.; Kaiser, Ł.; and Polosukhin, I. 2017. At-
tion in Multi-Label Classification. Machine Learning, 88:       tention Is All You Need. In Advances in Neural Information
5–45.                                                           Processing Systems, volume 30.
Fernando, T.; Denman, S.; Sridharan, S.; and Fookes, C.         Wang, W.-Y.; Shuai, H.-H.; Chang, K.-S.; and Peng, W.-C.
2020. Memory Augmented Deep Generative Models for               2022. ShuttleNet: Position-Aware Fusion of Rally Progress
Forecasting the Next Shot Location in Tennis. IEEE Trans-       and Player Styles for Stroke Forecasting in Badminton. In
actions on Knowledge and Data Engineering, 32(9).               Proceedings of the AAAI Conference on Artificial Intelli-
Germain, M.; Gregor, K.; Murray, I.; and Larochelle, H.         gence, volume 36, 4219–4227.
2015. MADE: Masked Autoencoder for Distribution Esti-           Wei, X.; Lucey, P.; Morgan, S.; and Sridharan, S. 2013.
mation. In Proceedings of the 32nd International Conference     Sweet-Spot: Using Spatiotemporal Data to Discover and Pre-
on Machine Learning, volume 37 of Proceedings of Machine        dict Shots in Tennis. In MIT Sloan Sports Analytics Confer-
Learning Research, 881–889. PMLR.                               ence.
He, Y.; Yuan, Z.; Wu, Y.; Cheng, L.; Deng, D.; and Wu, Y.       Wu, J.; Liu, D.; Guo, Z.; and Wu, Y. 2023. RASIPAM:
2024. ViSTec: Video Modeling for Sports Technique Recog-        Interactive Pattern Mining of Multivariate Event Sequences
nition and Tactical Analysis. In Proceedings of the AAAI        in Racket Sports. IEEE Transactions on Visualization and
Conference on Artificial Intelligence, volume 38, 8490–8498.    Computer Graphics, 29(1): 940–950.
Hochreiter, S.; and Schmidhuber, J. 1997. Long Short-Term       Wu, J.; Liu, D.; Guo, Z.; Xu, Q.; and Wu, Y. 2022. Tac-
Memory. Neural Computation, 9(8): 1735–1780.                    ticFlow: Visual Analytics of Ever-Changing Tactics in Racket
                                                                Sports. IEEE Transactions on Visualization and Computer
Ibh, M.; Graßhof, S.; and Hansen, D. W. 2024. A Stroke          Graphics, 28(1): 835–845.
of Genius: Predicting the Next Move in Badminton. In Pro-
                                                                Zhang, Q.; Lipani, A.; Kirnap, O.; and Yilmaz, E. 2020. Self-
ceedings of the IEEE/CVF Conference on Computer Vision
                                                                Attentive Hawkes Process. In Proceedings of the 37th Inter-
and Pattern Recognition Workshops, 3376–3385.
                                                                national Conference on Machine Learning, volume 119 of
Kovalchik, S.; Ingram, M.; Weeratunga, K.; and Goncu, C.        Proceedings of Machine Learning Research, 11183–11193.
2020. Space-Time VON CRAMM: Evaluating Decision-                Zhao, Z.; Cui, Y.; Gómez, M.-Á.; Zong, S.; and Qi, B. 2025.
Making in Tennis with Variational Generation of Complete        Quantifying the Technical-Tactical Diversity of Elite Tennis
Resolution Arcs via Mixture Modeling. arXiv preprint            Players During Match-Play. Frontiers in Sports and Active
arXiv:2005.12853.                                               Living, 7: 1634573.
Martínez, R. 2018. Tactical Analysis in Tennis: From Its
Origins to the Present. ITF Coaching and Sport Science
Review, 26(74): 30–32.
Mei, H.; and Eisner, J. 2017. The Neural Hawkes Process:
A Neurally Self-Modulating Multivariate Point Process. In
Advances in Neural Information Processing Systems, vol-
ume 30.
Pu, J.; and Zha, X. Y. 2026. Identification and Prediction
of Tennis Players’ Technical and Tactical Behaviors Based
on Transformer Model. Advanced Electromagnetics, 15(3):
5274–5286.
Read, J.; Pfahringer, B.; Holmes, G.; and Frank, E. 2009.
Classifier Chains for Multi-Label Classification. In European
Conference on Machine Learning and Knowledge Discovery
in Databases, 254–269.
Sackmann, J. 2013. The Match Charting Project: Crowd-
sourced Shot-by-Shot Professional Tennis Data. GitHub
repository. Accessed 25 September 2026; CC BY-NC-SA
4.0.
Schuster, M.; and Paliwal, K. K. 1997. Bidirectional Recur-
rent Neural Networks. IEEE Transactions on Signal Pro-
cessing, 45(11): 2673–2681.
Torres-Luque, G.; Fernández-García, Á. I.; Cabello-
Manrique, D.; Giménez-Egido, J. M.; and Ortega-Toro, E.
2018. Design and Validation of an Observational Instru-
ment for the Technical-Tactical Actions in Singles Tennis.
Frontiers in Psychology, 9: 2418.
