<!-- source: library/preprints/arXiv/2026/2026 - RAAP A Resource-Aware Adaptive Prediction System for Event-Structured Dynamic Interactions -- Evidence from Battle-Royale Fight Prediction - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.25746 -->
<!-- authors: Minxing Wang, Pavel Braslavski, Dmitry I. Ignatov -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# RAAP: A Resource-Aware Adaptive Prediction System for Event-Structured Dynamic Interactions -- Evidence from Battle-Royale Fight Prediction

                                               RAAP: A Resource-Aware Adaptive Prediction System
                                               for Event-Structured Dynamic Interactions — Evidence
                                                        from Battle-Royale Fight Prediction
arXiv:2612.25746v1 [stat.AP] 16 Dec 2026




                                                   Minxing Wanga (wangminxing581@gmail.com), Pavel Braslavskib,a ,
                                                                             Dmitry I. Ignatova


                                           a
                                               Department of Computer Science, HSE University, Moscow, 11 Pokrovskiy
                                           Boulevard, 109028, Russia
                                           b
                                               Institute of Natural Sciences and Mathematics, Ural Federal University,
                                           Yekaterinburg, 19 Mira, 620062, Russia



                                           Corresponding author at: Department of Computer Science, HSE
                                           University, Moscow, 11 Pokrovskiy Boulevard, 109028, Russia.
                                           Minxing Wang
                                           Department of Computer Science, HSE University
                                           Moscow, 11 Pokrovskiy Boulevard, 109028, Russia
                                           Email: wangminxing581@gmail.com
RAAP: A Resource-Aware Adaptive Prediction System
for Event-Structured Dynamic Interactions — Evidence
          from Battle-Royale Fight Prediction

            Minxing Wanga,∗, Pavel Braslavskib,a , Dmitry I. Ignatova
  a Department of Computer Science, HSE University, Moscow, 11 Pokrovskiy Boulevard,

                                     109028, Russia
b Institute of Natural Sciences and Mathematics, Ural Federal University, Yekaterinburg, 19

                                  Mira, 620062, Russia




Abstract

Event-structured dynamic interactions—focal interactions repeatedly perturbed
by external events—pose a system problem: represent the perturbation, deploy
cheaply, and decide when another observation is worth its wait. We present
RAAP, evaluated on Apex Legends Global Series battle-royale fight prediction:
an open setting with directional third-party intervention and informative cen-
soring. Stage I introduces R2e, an event-aware log-odds correction on the focal
bilateral predictor that adds about +0.014 AUC on HGB, where static third-
party features are not established. Stage II distils an R2e-corrected TabICLv2
teacher into 32-dimensional TabM students; at k = 4 it matches the teacher
(AUC 0.9200 vs 0.9198; Brier 0.1138 vs 0.1143), non-inferior within margins of
AUC 0.005 and Brier 0.003. Stage III uses a confidence-gated policy with a
continuation guardrail under a Brier-equivalent waiting penalty. At λ = 0.0025,
J = 0.0160 and 0.0196 on Storm Point and E-District (+0.0047/ + 0.0047 over
fixed k = 12); at λ = 0.005, 0.0084 and 0.0099 (+0.0144/ + 0.0119). Over
the λ grid (0.0005–0.01), paired 95% intervals exclude zero against k = 12 at
17/20 (Storm Point) and 19/20 (E-District), and against k = 8 at 20/20 on
both maps. A confidence-only ablation is within 0.0008/0.0002 in J, identifying


  ∗ Corresponding author.

   Email address: wangminxing581@gmail.com (Minxing Wang )




Preprint                                                                December 17, 2026
the confidence margin as first-order; the continuation term is a guardrail and
router. A sealed 366-game holdout confirms the R2e gain, capability transfer,
and Stage III frontier.
Keywords: battle royale, event-aware representation, adaptive prediction,
knowledge distillation, cost-sensitive observation, tabular models


1. Introduction

   Many prediction problems are event-structured dynamic interactions: a focal
interaction between two parties unfolds over time while external events perturb
it. The system question is not only which model to use. It is also how to
represent the perturbation, how to deploy the predictor at low computational
cost, and when another observation is worth its wait.
   Battle-royale fights are a demanding instance of this class. A fight is a
dyadic encounter between two focal teams: two lineups meet, exchange damage,
and one side is eliminated or disengages. The episode is short, event-rich, and
observation is irreversible once the fight ends. Dota 2 team fights are a useful
reference: they are bounded episodes in which two lineups commit resources,
and the outcome is read as a test of composition, execution, and timing (Drachen
et al., 2014). A battle-royale fight differs in one structural respect: it is rarely
closed. Third parties can intervene at any moment and the episode can end
before the next observation, so a predictor that treats the fight as a closed
bilateral exchange misses both the direction of the external perturbation and
the fact that a later checkpoint may never arrive.
   This open structure also explains why the setting has received little system-
atic study at the fight level: most esports prediction work targets closed team-
versus-team contests—MOBA match outcomes and player ratings, or round-
based tactical shooters (De Bois et al., 2025; Hayakawa et al., 2025)—or aggre-
gate player behaviour, while battle-royale analyses have concentrated on player
dynamics or overall survival (Port et al., 2025; Sagong et al., 2025). The ALGS
replay telemetry has exact timestamps, an observable third-party event stream,


                                         2
and an explicit observation cost, which makes it a stringent testbed for the
system problem above rather than a convenient single-game case study.
   A third squad may arrive while the fight is running, intervene against either
side, at a different time, and with a different consequence, without becoming a
stable participant. It may damage one side, knock a player, force a disengage-
ment, or simply occupy the space through which the fight is moving. The fight is
therefore better characterized as an externally perturbed dyadic encounter than
as a conventional closed team-versus-team interaction. The perturbation is di-
rectional and temporal: the same third team can help one side and hurt the
other, and its effect depends on when it arrives.
   This structure creates a representation problem. A bilateral table can be
extended with third-team attributes, such as the number of third-party players
nearby, their distance, or their arrival time. Such features describe presence and
proximity, but they do not describe what the third party does to which side. Two
fights with the same third-party presence can have different outcomes because
the intervention is asymmetric, because it arrives at a different moment, or
because it converts an existing advantage into a knock or a kill. Adding third-
team columns to a bilateral table does not, by itself, capture direction, timing,
or consequence.
   R2e answers this representation problem. It is an event-conditioned log-
odds correction that preserves the focal bilateral predictor and adds an explicit,
directionally attributed third-party event block: who intervened, against which
side, with what damage, knock or kill, and when. The prediction target remains
the focal bilateral fight; the event block modifies its logit rather than replacing
it with a joint three-team outcome. This keeps the bilateral prior intact and
lets the correction carry only the external perturbation.
   Once the representation is fixed, two operational constraints remain, and
they are measured in different units. The first is computation. A high-capacity
tabular predictor, such as TabICLv2 corrected by R2e, answers in seconds per
call; a system that scores every fight at every checkpoint cannot pay that cost
in a live or near-live workflow. The second is information acquisition. A later


                                        3
checkpoint can carry more evidence about the fight, but the system must wait
for it, and the fight may end before it arrives. Waiting is measured in seconds
and, in our measurements, dominates the online cost by five to six orders of
magnitude. The two constraints cannot be collapsed into a single speed or
accuracy number.
   RAAP (Resource-Aware Adaptive Prediction) is a resource-aware predic-
tive system that integrates event-conditioned prediction enhancement, efficient
capability transfer, and adaptive information acquisition. It does not treat pre-
diction accuracy, computational efficiency, and observation timing as isolated
objectives. It organizes them into a unified predictive system that adapts how
predictive capability is acquired, deployed, and used.
   The argument proceeds in four steps. First, the predictive signal in a battle-
royale fight is carried by the direction of external events, not by static third-party
proximity. Second, the resulting event-aware predictor can be distilled from a
frozen high-capacity teacher into a compact student, making inference cheap
enough to query at every checkpoint. Third, once inference is cheap, the binding
constraint becomes the time needed to acquire the next observation. Fourth, a
parsimonious value gate with a survival guardrail turns that constraint into a
cost-adjusted frontier.

Contributions. The paper makes three contributions, ordered as the three lay-
ers of the system. To our knowledge, it is the first checkpointed fight-outcome
prediction pipeline evaluated on professional battle-royale (ALGS) replay
telemetry—a non-closed setting with directional third-party intervention and
informative censoring of later checkpoints.

   1. C1: Direction-aware predictive enhancement. R2e preserves the fo-
      cal bilateral predictor and adds a directionally attributed event correction
      for the externally perturbed dyadic encounter. The event-level represen-
      tation is the first in our comparison with a confirmed gain (about +0.014
      AUC on HGB and +0.011–0.013 on the other backbones), whereas static
      third-party presence and proximity are not statistically established. The


                                          4
     real-versus-sham audit supports the direction of the effect. R2e is a cor-
     rection on the focal bilateral logit, and the setting is the open, non-closed
     battle-royale fight rather than a closed bilateral contest.
  2. C2: Efficient transfer of event-aware capability. R2e-PCD is the
     representation and compute bridge between the high-capacity teacher
     and the online policy: it transfers R2e-TabICLv2 supervision to the
     32-dimensional TabM family using a deliberately standard mixture of
     hard-label and soft-target BCE. At k = 4 the student is within 0.0003
     AUC and 0.0004 Brier of the teacher, inside the prespecified margins of
     AUC 0.005 and Brier 0.003. The online system does not call the teacher.
  3. C3: Confidence-gated adaptive observation with a continuation
     guardrail. At k = 4, the confidence margin is the first-order signal
     for whether waiting is worthwhile, and a continuation model acts as a
     guardrail and router under informative censoring. At λ = 0.0025 the
     full policy reaches J = 0.0160 and 0.0196 on Storm Point and E-District,
     above fixed k = 12 by +0.0047 and +0.0047; at λ = 0.005 it reaches 0.0084
     and 0.0099, above fixed k = 12 by +0.0144 and +0.0119. The paired 95%
     interval against fixed k = 8 excludes zero at all 20 λ grid points on both
     maps. A confidence-only ablation is practically indistinguishable in J
     (within 0.0008 on Storm Point and 0.0002 on E-District), identifying the
     confidence margin as the first-order signal; the continuation term acts as
     a guardrail that reduces fallback on Storm Point and as a router between
     k = 8 and k = 12. The advantage is confirmed on the sealed 366-game
     holdout: the paired ∆J against fixed k = 12 excludes zero in all four
     map–penalty cells. Fixed k = 12 remains the accuracy reference; the
     contribution is a cost-adjusted frontier that exceeds it over most of the λ
     range.

Organisation. Section 2 reviews the relevant lines of work. Section 3 formulates
the fight process, the two resources, the cost-adjusted score, and the evaluation
protocol. Section 4 develops the event-aware representation and R2e, Section 5


                                       5
the capability transfer, and Section 6 the adaptive observation policy. Section 7
reports the empirical results, and Section 8 discusses the interpretation, the
scope of the evidence, and the limitations.


2. Related Work

Esports and battle-royale analytics. Spatial and tactical analytics have a long
history in esports, from movement and role analysis in MOBAs (Drachen
et al., 2014) and sketch-based visual querying of game states (Xenopoulos
et al., 2022) to encounter detection and team behaviour (Schubert et al., 2016).
Most outcome-prediction work addresses closed team-versus-team contests,
such as match outcomes and player skill ratings in MOBA titles (De Bois
et al., 2025) and round outcomes in tactical shooters (Hayakawa et al., 2025).
Battle-royale-specific work has studied player dynamics (Port et al., 2025)
and survival prediction (Sagong et al., 2025), and a companion analysis of the
same ALGS corpus separates spatial persistence, directional movement, and
ring-driven environmental change (Wang et al., 2026); the latter models the
spatial process rather than real-time, resource-constrained fight prediction, and
uses a different unit and target. A recent ESWA line applies machine learning
and expert knowledge to gameplay telemetry for fair-play detection (Orlova
et al., 2026); that task is account-level, whereas ours is fight-level assessment
and sequential observation. Most of this literature is descriptive, aggregate, or
focuses on a single snapshot. Two features of our setting are not covered by
it: the prediction target is a fight rather than a match, and the information
that arrives during the fight is an exogenous third-party stream rather than a
continuation of the two-sided exchange. In addition, a battle-royale episode is
open and can terminate before the next observation checkpoint (Section 3.1);
outcome prediction at a sequence of checkpoints with a cost for waiting has,
to our knowledge, not been systematically studied on professional battle-royale
telemetry. Survival prediction is the closest neighbour, but it predicts player or
match survival from aggregate telemetry, not a fight outcome at a sequence of


                                        6
checkpoints with a cost for waiting.

Tabular foundation models. TabICL is a tabular foundation model for in-
context learning on large data (Qu et al., 2025); TabICLv2 improves its speed
and scalability (Qu et al., 2026). TabM takes a different route to the same
problem class, replacing a single deep tabular network with a parameter-efficient
ensemble of submodels (Gorishniy et al., 2025), which keeps inference cheap
while remaining competitive on tabular benchmarks. We use TabICLv2 as the
base of the teacher and TabM in two roles: as a third frozen base to which
R2e is attached, and as the distilled student. Neither model is fine-tuned in
the enhancement experiments. The event layer is fitted on the base model’s
out-of-fold probabilities, so it can be attached to a different base without
retraining that base.

Frozen foundation-model wrappers. A separate line adapts frozen foundation
models with lightweight post-hoc components rather than weight updates.
TFM-Retouche learns an input-space residual adapter for tabular foundation
models and improves TabICLv2 on TabArena-Lite (Nguyen et al., 2026);
CalArena standardizes post-hoc calibration across tabular and vision models
and shows that smooth, regularized calibrators are strong defaults (Berta et al.,
2026). Decoupling is also a broader expert-system pattern: a physics-informed
system separates deterministic dynamics from stochastic trajectory residuals
(Luo et al., 2026); our version separates a dense bilateral prior from sparse
event shocks. Our adapter differs in two ways: it operates on the log-odds scale
with an explicit event-attribution structure, and its output is consumed by a
distillation procedure and an observation policy rather than only by a static
metric. The contribution is the event-conditioned correction and the chain that
carries it to deployment; the adapter itself is deliberately simple.

Knowledge distillation and efficient deployment. Knowledge distillation trains
a compact student on the softened outputs of a larger teacher (Hinton et al.,
2015). The classical argument is that soft targets carry more information per


                                        7
example than hard labels, because they encode the teacher’s relative prefer-
ences rather than a single outcome; the same argument applies to a probability-
valued target, where the teacher’s confidence is part of the supervision. Dis-
tillation is also a deployment tool: it moves accuracy from a model that is
expensive per call to one that is cheap, and the economics depend on how often
the teacher must be regenerated relative to how often the student is queried.
TabM’s parameter-efficient ensembling is a complementary route to cheap tabu-
lar inference (Gorishniy et al., 2025). Distillation of tabular foundation models
into efficient predictors has recently become a line of its own (Jeong et al., 2026),
with synthetic-query expansion and staged anchoring (Qin et al., 2026); these
works optimise the distillation recipe for general tabular benchmarks. Our dis-
tillation loss is deliberately simple—a task-driven mixture of a hard-label BCE
and a soft-target BCE—so that the empirical question is what is transferred,
not how the loss is designed. What is specific here is the pair that is distilled.
The teacher is not a larger network but a frozen tabular foundation model cor-
rected by R2e, so the soft labels carry the event-conditioned correction, and the
student input is chosen so that the correction can be expressed at all, which we
test by ablation against a base-only student.

Proper scoring and calibration. The Brier score (Brier, 1950) decomposes into
reliability, resolution and uncertainty (Murphy, 1973); calibration assessment
and proper scoring are reviewed by Silva Filho et al. (2023). BiPC calibrates
probabilities bidirectionally under unsupervised domain adaptation (Zhou et al.,
2025); our shift is across map builds rather than domains, and we treat cali-
bration as a proper-scoring property of the fixed correction. Both consumers
in RAAP read the probability level: the distillation target is a probability, and
the cost-adjusted score is defined in Brier units. We therefore report AUC and
Brier together, and we do not treat a ranking gain as sufficient evidence for a
probability gain.

Early classification, sequential stopping and value of information. Early classifi-
cation of time series separates the decision of when to predict from the prediction


                                         8
itself (Renault et al., 2025); TEASER is a two-tier example that trades earliness
against accuracy (Schäfer & Leser, 2020). Recent work learns trigger functions
with deep reinforcement learning (Renault et al., 2026a), derives optimal stop-
ping rules within finite horizons (Ebihara et al., 2025), studies non-stationary
decision costs (Renault et al., 2026b) and end-to-end training (Renault et al.,
2026c), and examines when early classification is meaningful (Wu et al., 2022);
irregularly sampled series relax the fixed-cadence assumption (Hartvigsen et al.,
2022). Recent ESWA work brings the time axis into model design: structure–
efficiency co-design for multivariate time series (Zhou & Li, 2026) and crucial-
timestamp guidance for classification (Zhang et al., 2024). Our policy makes a
related decision at the observation layer rather than in the architecture. Two
structural differences separate our setting from standard ECTS. First, observa-
tions are exogenous checkpoints rather than features the system can request:
active feature acquisition studies which feature to request next (Aronsson et al.,
2026), and recent budgeted variants plan sequential acquisition policies (Wang,
2026); in RAAP the observations arrive on their own, so the question is whether
to wait for the next checkpoint, not which feature to buy. Second, a later check-
point may never be observed because the episode terminates first; this is infor-
mative censoring of the observation sequence (Klein & Moeschberger, 2003), not
ignorable missingness or a complete sequence that simply has not been observed
yet. Standard ECTS assumes that the sequence continues to the decision point;
RAAP’s gate therefore couples a value signal with a continuation model and a
fallback rule. Sequential analysis (Wald, 1947) and optimal stopping (Peskir &
Shiryaev, 2006) provide the language for deciding when to stop observing, while
the value of information (Howard, 1966) and metareasoning (Russell & Wefald,
1991; Horvitz, 1988) motivate the cost-adjusted score: the expected reduction
in loss from one more observation, compared with its cost; recent decision work
shows that a threshold rule on the value of information is the natural policy
form when a plug-in estimate is available (Giacchetta et al., 2026). Our contri-
bution is empirical rather than normative. We estimate the value from source
data, freeze the thresholds before the target read, and then test whether the


                                        9
policy produces useful operating points.

Stacking and cross-fitting. R2e is a stacked residual layer (Wolpert, 1992;
Breiman, 1996).    Because the base probabilities are themselves out-of-fold
predictions, a naive second layer can leak information across folds. We use
nested game-grouped cross-fitting on source, and the game is the grouping unit
throughout: every fold and every bootstrap keeps a game’s fights together. The
same discipline carries into the distillation protocol, where the teacher labels
are outer out-of-fold probabilities and the student folds are game-disjoint.

Positioning. Across these lines, the gap this paper addresses is not any single
element but a chain tested on a non-closed setting with informative censor-
ing of later observations. Event attribution exists in the esports literature,
frozen-model adapters exist in the tabular foundation-model literature, proper
scoring is standard, distillation is a mature deployment tool, and early classi-
fication supplies the decision vocabulary. What is missing is a chain in which
an event-aware fight representation, a distilled predictor, and a state-dependent
observation policy are evaluated together, in a setting where a later checkpoint
may never be observed, and in which inference cost and observation delay are
reported as separate resources rather than collapsed into one score. RAAP’s
contribution is that three-stage chain and the evidence that each link holds,
together with the boundaries at which it stops holding.


3. Problem Formulation

3.1. Fight process and checkpoints

   A fight i is a dyadic encounter between two focal teams, A and B. It starts at
game time si and ends at si + di , where di is its realized duration. We observe
the fight at checkpoints k ∈ {4, 8, 12} seconds after si . At checkpoint k, the
system has access to the bilateral state, the event stream up to si + k, and the
checkpoint-specific exchange features; it does not have access to any event after
si + k. The prediction target is the fight winner, yi = 1 if team A wins.


                                       10
   The evaluation cohort is di > 4, so every fight is alive at the first checkpoint.
A fight may end before k = 8 or k = 12; the system can then only use the
latest checkpoint at which the fight was observed. In survival-analysis terms
this is informative censoring: whether a later checkpoint exists is determined
by the fight-duration process, which is related to the outcome being predicted,
rather than by an ignorable sampling mechanism (Klein & Moeschberger, 2003).
Treating the absent later observation as ignorable missing data, or assuming that
every sequence reaches the decision point, would bias both evaluation and policy
learning. This informative censoring is the central constraint of Stage III: the
policy must distinguish waiting that will be observed from waiting that ends in
a fallback.
   The corpus spans several game builds (patch versions), which the replay
metadata identify with short codes. The development target partition covers
seven builds—three Storm Point builds (J66, J48, J49 ) and four E-District
builds (J48, J35, J66, J77 )—while the World’s Edge holdout includes builds
such as hu and mu5. Game rules, combat parameters, and event attributes can
change across builds, so pooling all fights without build stratification would let
the largest builds dominate and could confound representation and policy com-
parisons. Development-partition results are therefore reported equal-weighted
over the seven target builds, with per-build breakdowns where build-specific sta-
bility matters (Section 7.1); source data come from earlier seasons of the same
map cohort and target builds are never used for threshold selection. Table 1
records the cohorts and the protocol constants that are fixed for the rest of the
paper.

3.2. Two resources
   RAAP manages two resources that are measured in different units.

Inference cost. A high-capacity teacher (TabICLv2 with the R2e correction)
has a per-call cost of seconds. A lightweight student (TabM) answers in mi-
croseconds to milliseconds. Stage II transfers the teacher’s predictive capability
to the student, so that the online system does not need the teacher.


                                        11
Table 1: Development cohorts, protocol constants, and teacher out-of-fold pro-
tocols. The evaluation cohort is d > 4 throughout.
Item                              Value

Storm Point cohort                48 games / 1,325 fights
E-District cohort                 76 games / 2,157 fights
Checkpoints                       k = 4, 8, 12 s after fight start
Evaluation cohort                 d>4s
Reference penalties               λ = 0.0025 (primary) and 0.005 (secondary)
Policy selection                  (θ, θu ) from source OOF at each λ; target scored once
Bootstrap                         game-level paired, 2,000 resamples
Sealed holdout                    366 games; three prespecified reads (Table 7, 8, 13)

Teacher out-of-fold protocol
All k                             nested OOF: base OOF outer, R2e fitted on an inner
                                  OOF



Observation delay. A later checkpoint can carry more information, but the sys-
tem must wait for it, and the fight may end before it arrives. Waiting is measured
in seconds and is the dominant online cost in this system.
   The two resources are not converted into a single currency. Inference cost
is reported separately and never enters the score J(λ), while observation delay
is compared only across an explicit sweep of the waiting penalty λ; the system
is evaluated on a two-dimensional surface of prediction quality and observation
delay.


3.3. Resource-aware objective

   Let θ denote the student family and π the observation policy. The design
objective is
                      min E[L(Y, pθ,π )], Cinfer (θ, π), Twait (π) ,                (1)
                         (︁                                       )︁
                      θ,π

where L is the prediction loss, Cinfer the online inference cost, and Twait the
realized observation delay. The representation is fixed in Stage I; the objective




                                            12
is optimized over the student family and the policy. RAAP addresses these
objectives with a layered design:

  1. Stage I chooses the event-aware representation and the R2e correction.
  2. Stage II transfers that capability to a low-cost student family.
  3. Stage III chooses the observation checkpoint on that family.
  4. The system is evaluated on the joint resource-performance surface.

We therefore call RAAP a three-stage layered framework, not an end-to-end
jointly optimized controller. Figure 1 shows the three stages and the interface
between them.

3.4. Cost-adjusted score
   Stage II lowers the online inference cost to microseconds per fight, five to six
orders of magnitude below the observation wait; once the student family is fixed
at Stage III, the operative trade-off is between prediction quality and waiting
time, with inference cost reported separately (Section 7.8).
   For a policy π and a waiting penalty λ (Brier units per second),

                 J(λ) = Brier(k=4) − Brier(π) − λ E[Twait (π)].                (2)

λ is a Brier-equivalent waiting penalty that lets us compare policies at a stated
wait budget. J(λ) is a sensitivity frontier, in the spirit of an ROC curve: it
exposes the operating points, and a reader can read off the λ that matches their
latency tolerance.
   Twait is the actual elapsed time from k = 4 to the selected checkpoint or to
the fight end, whichever comes first. For fight i with realized duration di and
policy target checkpoint ci ∈ {4, 8, 12},
                         ⎧
                         ⎨0,
                         ⎪                            ci = 4,
               Twait,i =                                                       (3)
                         ⎩max{0, min(d , c ) − 4},
                         ⎪
                                                      ci ∈ {8, 12}.
                                          i i

A fight that decides to wait but ends at 6 s counts 2 s, not 0. The expectation
E[Twait ] is the mean over the initial d > 4 cohort, including zeros for non-
waiters and elapsed time for fights that end before the target checkpoint. This


                                       13
   Stage I: event-aware representation and R2e


                                base
     Frozen bilateral           logit          R2e event block             offset
                                                                                         Corrected logit
        predictor                             who / which side /
                                                                                        logit(p0) + offset
         B1 + Kk                           damage, knock, kill / time



   Stage II: efficient capability transfer


                                 soft
                                               R2e-PCD           distill               R2e-DTabM
      R2e-TabICLv2              labels
                                              0.5 BCE(y)                               k=4 / 8 / 12
        teacher                              + 0.5 BCE(pT)                            32D students



   Stage III: adaptive information acquisition                                                   student
                                                                                                 family



                        state            Continuation + value      scores                Policy            action    Selected
      k=4 state
                                             HGB s8, s12                            wait 8 / wait 12                checkpoint
    32D + events
                                            u4 = |p4 - 0.5|                         or predict now                  + fallback




                        Layered: event-aware representation -> cheap predictor -> when to observe.




Figure 1: RAAP system schematic. Stage I applies the R2e event correction to
the focal bilateral predictor. Stage II transfers the corrected capability from the
R2e-TabICLv2 teacher, through the R2e-PCD loss, to a family of 32-dimensional
TabM students at k = 4, 8, 12. Stage III observes the k = 4 state, computes
continuation scores with an HGB gate and the confidence margin u4 = |p4 −0.5|,
and selects wait-8, wait-12, or predict-now; if the fight ends before the target
checkpoint, the policy falls back to the latest available checkpoint. The stages
are layered, not jointly optimized.




                                                                 14
is the definition used by every policy comparison and by the paired bootstrap
in Section 7.


3.5. Evaluation protocol

  • Unit: fight, clustered by game.

  • Confidence intervals: game-level paired bootstrap with at least 2,000 re-
     samples.

  • Policies are compared on the same starting cohort (d > 4).

  • Thresholds are selected on source out-of-fold predictions; target labels are
     not used for threshold selection or tuning. The target cohort is used for
     retrospective evaluation (Section 8.5).

  • The 366-game holdout is read three times under prespecified protocols:
     R2e prediction (Table 7), k = 4 capability transfer (Table 8), and the
     Stage III policy (Table 13). Policy thresholds are selected on source out-
     of-fold predictions and frozen before the holdout read; the development
     target cohort supplies the operating points used in Sections 7.5–7.6.


4. Stage I: Event-Aware Predictive Representation and Enhancement

   Stage I addresses the representation problem: how should a fight predictor
represent third-party activity so that the direction, timing, and consequence of
an intervention are available to the model? The stage has three parts: a formal
description of the externally perturbed dyadic encounter, the R2e correction,
and a representation comparison that isolates event-level direction from static
presence and proximity.


4.1. Externally perturbed dyadic encounters

   A fight is a dyadic encounter between two focal teams, A and B, observed
at checkpoints k ∈ {4, 8, 12} (Section 3.1). The prediction target is yi = 1 if
A wins. At checkpoint k, the system has access to the bilateral state B1 , the


                                      15
checkpoint exchange block Kk , the bilateral asymmetry block A, and the event
stream up to si + k; it does not have access to any event after si + k.
   A third-party event at time τ ∈ [si , si + k] is an event whose actor is not
A or B and whose target is one of them. We aggregate damage, knocks, and
kills by target side, and record the time to the first event and the event count.
The event block Ei,k is the resulting 12-dimensional summary. The definition
is exchange-symmetric: swapping A and B swaps the side-specific features and
flips the label. This is a property of the attribution, not an assumption about
the learner.
   The event block summarizes what a third team did to the two focal teams
inside the observation window: damage, knocks, kills, timing, and count. The
third team’s own state and objectives are outside its scope, and the object of
prediction remains the dyadic fight.


4.2. R2e: directionally attributed event correction

   The base predictor is frozen. At checkpoint k, it produces a bilateral prior
p0i,k from the dense state B1 and the checkpoint exchange block Kk . R2e adds
a low-dimensional log-odds offset:

               logit pcorr    = logit p0i,k + wk⊤ Xi,k  ; Ai,k ; Ei,k + bk ,   (4)
                    (︁     )︁        (︁    )︁    [︁ int              ]︁
                       i,k


where Xi,k
       int
           = [B1 ; Kk ] is the intrinsic state block that also produces the base
logit, A the bilateral asymmetry block, and E the 12-dimensional third-party
event block. The base logit is held as a fixed offset; only wk , bk are fitted, on
source out-of-fold base probabilities. The correction is a modular layer: it can
be attached to a different base without changing that base’s weights. The L2
penalty shrinks the correction toward the prior when events are absent, and
the offset form prevents a single event from moving a fight across the whole
probability range.
   R2e preserves the focal bilateral predictor and estimates a correction to its
logit from the measured interventions. It asks how the external interventions



                                            16
that have already occurred change the probability that one of the two focal
teams wins the ongoing fight.


4.3. Representation comparison: static pressure vs event-level intervention

   The representation argument is empirical. We compare three nested repre-
sentations at k = 4, all on the same source/target protocol:

   1. a bilateral representation with static third-party presence, B1 , which in-
      cludes tp100/200/300, the counts of third-party players within 100, 200,
      and 300 m at fight start;
   2. the same representation plus static asymmetric pressure: rdiff (the differ-
      ence in each side’s distance to the nearest third team), arrdiff (an arrival-
      time proxy), and ring position;
   3. the event-level R2e representation, which adds the directionally attributed
      event block E.

Table 2 summarizes the comparison. We write M1 and M2 for the linear models
on representations 1 and 2, and HGB1 and HGB2 for the corresponding HGB
models, so that B1 and B2 keep naming the feature blocks.
   The static-pressure extension is directionally consistent but not statistically
established. In the linear structured comparison, the difference between the
intrinsic model and the model with static asymmetric pressure ranges from
−0.0004 to +0.0029 AUC, and every interval crosses zero. In the HGB feature-
block ablation, the difference between HGB2 and HGB1 ranges from +0.0013 to
+0.0064, with an average of +0.0040, and every interval again crosses zero. The
point estimates are positive in most builds, so the proxy is not uninformative;
but the evidence does not establish a gain. We describe it as directionally
consistent but not statistically established, not as evidence that third-party
pressure is irrelevant.
   The event-level representation is the first representation with a con-
firmed gain. R2e adds +0.0143 [+0.0094, +0.0191] AUC on HGB, +0.0133
[+0.0082, +0.0175] on TabICLv2, and +0.0114 [+0.0060, +0.0166] on TabM.


                                        17
Table 2: Representation comparison at k = 4. The middle row is a static
third-party pressure representation, not a full three-team identity or state
model; the comparison isolates directional event content from static presence
and proximity. The baseline already contains static third-party presence counts
(tp100/200/300), so “bilateral” here means a bilateral model with third-party
presence counts, not a model blind to third parties.
Representation                      What it encodes             ∆AUC

Bilateral + static                  whether third parties are   baseline
third-party                         near at fight start
presence (B1 ;
tp100/200/300)
+ static asymmetric                 distance/arrival            +0.0013 to +0.0064, CIs cross 0;
pressure                            asymmetry,                  average +0.0040
(rdiff , arrdiff , ring position)   no event direction
+ event-level directional           who intervened, against     +0.0143 [+0.0094, +0.0191]
intervention (R2e)                  which                       (HGB); +0.0133 (TabICLv2);
                                    side, damage/knock/kill,    +0.0114 (TabM)
                                    timing



A real-versus-sham audit, which permutes the event-to-team assignment while
keeping counts and timing, gives +0.0142 [+0.0092, +0.0192].                       The gain is
therefore attributable to the direction of the intervention rather than to the
presence of activity. This is the empirical justification for R2e: what matters is
not that a third party is near, but what it does to which side.
    The comparison isolates the incremental value of directional event content
over the static presence and proximity already present in B1 ; cross-backbone
and sham validations are reported in Section 7.1.


5. Stage II: Efficient Capability Transfer

    Stage II asks whether the event-aware capability can be moved from the
expensive teacher to a cheap student, so that Stage III can query a predictor at
every checkpoint without calling the teacher. It is a representation and compute
bridge rather than a new distillation algorithm: the training loss is deliberately


                                                    18
standard, and the empirical question is whether the event-conditioned correction
survives compression into a 32-dimensional input at online cost. The stage has
four components: a teacher that produces out-of-fold soft labels, a student
family trained on those labels, the representational condition for the transfer,
and a cost account.


5.1. Teacher and soft labels

   The teacher is TabICLv2 corrected by R2e (R2e-TabICLv2). For each source
fight, the soft label is the teacher’s out-of-fold corrected probability. The teacher
that produces a fight’s label never saw that fight’s game.
   All checkpoints use the nested OOF protocol (Table 1, bottom panel): the
base OOF is outer and R2e is fitted on an inner OOF, so the correction for a
fight is always fitted on rows that the base model did not see. Target evaluation
uses real labels.


5.2. Student family

   The student is a 32-dimensional TabM with input

                              full
                                   = B1 ; Kk ; A; Ei,k ,                         (5)
                                    [︁                ]︁
                             Xi,k

M = 16 submodels, dblock = 512, three blocks, and dropout 0.1. The training
loss mixes hard labels and teacher soft labels:

                L = (1 − λd ) BCE(y, pS ) + λd BCE clip(pT ), pS ,               (6)
                                                  (︁            )︁


with λd = 0.5 and the mean taken over the M submodels. We refer to this
distillation procedure as R2e-PCD and to the resulting checkpoint-specific stu-
dents as R2e-DTabM. Training uses AdamW (learning rate 2 × 10−3 , weight
decay 3 × 10−4 ), batch size 512, at most 40 epochs, patience 8, and early stop-
ping on a 10% game-held-out split using real-label AUC. Folds are five-fold
game-grouped with seed 20261206.
   The k = 4, k = 8, and k = 12 students are separate models, not a shared-
parameter temporal network. This is a deliberate design choice: the system


                                         19
needs a predictor at each checkpoint, and the data at each checkpoint has a
different survival-selected cohort.


5.3. Representational condition for transfer

   With a 17-dimensional base-only input, the same loss and teacher leave
a large gap to the teacher (Table 3): ∆AUC is −0.0119 [−0.0197, −0.0051]
on Storm Point and −0.0124 [−0.0185, −0.0066] on E-District, with ∆Brier
+0.0085 and +0.0075. In the development comparison, the 17D student also
does not exceed the plain TabM+R2e baseline. With the 32-dimensional full
input, the student approaches the teacher at k = 2 and k = 4 (Table 4) and
is within the non-inferiority margins on the development cohort (Table A.3).
Distillation cannot create information that the input cannot express. The 32-
dimensional input adds the three-dimensional asymmetry block A and the 12-
dimensional event block E; the static-pressure comparison (Table 2) shows that
static asymmetry alone (M2 −M1 , HGB2 −HGB1 ) is not statistically established,
so the effective addition is the directionally attributed event content. The 17D
result establishes the representational condition for the transfer.

Table 3: 17D base-only student versus the frozen teacher at k = 4 on the devel-
opment cohort (seed 0). Paired differences are student minus teacher with 95%
game-level bootstrap intervals. The 17D student reaches AUC 0.9124/0.9004
against the teacher’s 0.9241/0.9128 (SP/ED); the 32D student is non-inferior
on the same cohort (Table A.3).
         Map               ∆AUC [95% CI]                 ∆Brier [95% CI]

         SP      −0.0119 [−0.0197, −0.0051]    +0.0085 [+0.0031, +0.0148]
         ED      −0.0124 [−0.0185, −0.0066]    +0.0075 [+0.0031, +0.0117]


   At k = 2 and k = 4 the 32D student matches the teacher within noise; at
k = 1 it is 0.0025 AUC below. Against plain TabM+R2e, the point-estimate
gain is +0.0025 at k = 1, +0.0024 at k = 2, and +0.0008 at k = 4. The
transfer also carries the teacher’s calibrated probability, not only its ranking:



                                       20
Table 4: Representation condition for transfer on the development partition
(seven builds, equal weight; AUC / Brier). “Student” is the 32-dimensional full
input B1 + Kk + A + E. These are development-partition point estimates; the
sealed-holdout non-inferiority test is in Table 8.
  Model                            k=1               k=2               k=4

  Teacher (R2e-TabICLv2)      0.8934 / 0.1326   0.9024 / 0.1275   0.9181 / 0.1162
  Student, 32D                0.8909 / 0.1350   0.9025 / 0.1274   0.9179 / 0.1157
  TabM+R2e                    0.8884 / 0.1377   0.9001 / 0.1289   0.9171 / 0.1163
  TabM, no distillation       0.8906 / 0.1350   0.9016 / 0.1272   0.9170 / 0.1170



the student reaches Brier 0.1157 against 0.1163 for TabM+R2e and 0.1170 for
undistilled TabM on the development partition (Table 4).

5.4. Cost accounting

   Stage II has two cost components. The offline cost is teacher OOF generation
and soft-label creation. It is paid once per teacher refresh and is amortized over
student refreshes and target batches. The online cost is student inference. On
the development batch, a TabM forward pass is about 3 ms for 1,325 rows,
excluding data preparation.
   The teacher is never called online in the deployed path. The student refresh
(five-fold OOF plus full fit) is about 22.4 s for Storm Point at k = 4 when the
teacher labels are cached.


6. Stage III: Adaptive Information Acquisition

   Stage III answers the information question: given the cheap event-aware
predictor at k = 4, when is another observation worth its wait? The policy
is built on the student family of Stage II, but the gate is a separate auxiliary
model. The motivation is the duration gradient of Section 7.4: short fights are
largely decided at k = 4, while the long fights that dominate the shared errors
are still uncertain at that checkpoint, so the value of another observation is state
dependent. We refer to the resulting policy as a confidence-gated policy with


                                         21
a continuation guardrail: the confidence term decides whether to wait, and the
continuation term checks whether the next checkpoint is likely to be observable
and, if so, whether it should be k = 8 or k = 12.

6.1. State, continuation, and value
   At k = 4, the system observes the 32-dimensional state and computes three
quantities from it:

 s8 = Pr(d > 8 | X≤4 ),    s12 = Pr(d > 12 | X≤4 ),    p4 = Pr(y = 1 | X≤4 ). (7)

The two survival scores come from an auxiliary HGB continuation model; p4
comes from the Stage II student. The continuation model is trained on source
data with game-grouped OOF; target scores come from a full-source fit and
never see target labels. It is an auxiliary model, not a TabM head; the system
is a hybrid by design. Its role is tied to the informative censoring of Section 3.1:
a later checkpoint exists only if the fight survives to it, and the continuation
scores estimate that availability before the system commits to waiting.
   Waiting has value only if the current prediction could change. We summarize
this with the confidence margin

                                  u4 = |p4 − 0.5|.                               (8)

A small u4 means the fight is still undecided, so another checkpoint may move
the prediction; a large u4 means the current evidence is already decisive, so
waiting is unlikely to buy much. The margin is a transparent, model-free value
proxy; a learned expected-gain regressor is left to future work (Section 8.6).

6.2. Action space and policy
   The policy waits only when the prediction is still uncertain and the fight is
likely to survive to a later checkpoint:
                        ⎧
                        ⎪
                        ⎪
                        ⎪ 12, u4 < θu and s12 ≥ θ,
                        ⎪
                        ⎨
                   ci = 8, u4 < θu and s12 < θ and s8 ≥ θ,                       (9)
                        ⎪
                        ⎪
                        ⎪
                        ⎩4,
                        ⎪
                               otherwise,


                                        22
where ci is the target checkpoint. The pair (θ, θu ) is map-specific and selected on
source OOF under λ. The survival-only design is the special case θu = 1 (wait
regardless of confidence); the confidence-only baseline sets θ = 0 and targets 12,
so the survival condition is inactive.
   We also evaluate a two-step variant: after choosing 12 at k = 4, the policy
stops at k = 8 and uses p8 when |p8 − 0.5| ≥ τ8 . It is an ablation, not the main
system. The main policy makes one decision at k = 4 and does not re-decide
later; the two-step variant is the only place where a second decision is evaluated.


6.3. Fallback semantics

   If the fight ends before the target checkpoint, the policy uses the latest
available checkpoint prediction:

  • target 12, fight ends in (8, 12]: use p8 if the k = 8 observation exists,
      otherwise p4 ;

  • target 8 or 12, fight ends at or before 8: use p4 ;

  • target 12, fight survives: use p12 .

The system does not compute a terminal-state prediction at fight end. That
would be a different deployment mode and is not evaluated here.


6.4. Policy evaluation

   For each policy, we report AUC and Brier at the selected checkpoint, J(λ) at
the stated penalty, mean realized wait, action share (decided to wait), reached
target (actually observed at the target checkpoint), fallback share (decided to
wait but ended before the target), and online inference cost counted from the
actual call path.
   The fixed-checkpoint baselines (k = 4, k = 8, k = 12) use the same cohort
and the same fallback rule. Fixed k = 12 is a fixed maximum-horizon policy: it
waits for k = 12 whenever the fight is still running and falls back to the latest
available checkpoint when the fight ends earlier. It is executable online, because


                                         23
fight termination is observed rather than known in advance; it does not need
the realized duration to select its target. What it lacks is state dependence: the
target horizon never changes with the observed k = 4 state. It therefore serves
as the accuracy reference of the fixed-horizon family.
   The adaptive family is evaluated in four variants: survival-only (θu = 1,
the continuation-only design), confidence-only (θ = 0, wait to 12 when the
prediction is uncertain), value-aware (both terms), and the two-step ablation.
For every λ, the pair (θ, θu ) is selected on source OOF by net J and then applied
once to the target cohort. We sweep λ from 0.0005 to 0.01.


7. Results

   This section is organised by seven questions. All numbers use the evaluation
protocol of Section 3: the wait definition of Eq. (3), the latest-available fallback,
and the same-λ cost-adjusted score. Policy thresholds are selected on source
OOF; the target cohort is evaluated once.

7.1. Does the event-aware representation improve prediction?

   Table 2 and Section 4.3 report the representation comparison. Static third-
party presence and asymmetric proximity are directionally consistent but not
statistically established: the linear M2−M1 difference ranges from −0.0004 to
+0.0029, and the HGB2 −HGB1 difference from +0.0013 to +0.0064, with every
interval crossing zero. The event-level representation is the first with a con-
firmed gain: +0.0143 [+0.0094, +0.0191] on HGB, +0.0133 [+0.0082, +0.0175]
on TabICLv2, and +0.0114 [+0.0060, +0.0166] on TabM. The real-versus-sham
audit gives +0.0142 [+0.0092, +0.0192], so the gain follows the direction of the
intervention rather than the presence of activity. Cross-backbone transfer and
the sham audit therefore support the representation claim, while the static-
pressure comparison shows that the gain is not explained by third-party presence
or proximity alone.




                                         24
7.2. Does the correction transfer across backbones and reach the decision layer?

   The representation claim has three supporting tests: the correction must
survive a change of backbone, it must be attributable to event direction rather
than to activity, and it must reach the decision layer without re-tuning the
policy.

Cross-backbone. Table 5 reports the equal-weight gain at k = 4 on three bases.
R2e adds +0.0143 [+0.0094, +0.0191] to HGB, +0.0133 [+0.0082, +0.0175] to
TabICLv2, and +0.0114 [+0.0060, +0.0166] to TabM used as a third base. The
matched-cohort point estimates are +0.0138, +0.0132 and +0.0137; they agree
with the equal-weight estimates for HGB and TabICLv2 and are consistent in
sign and magnitude for TabM, whose interval is computed on its full d > k
cohort. The correction is refitted on each base’s out-of-fold probabilities; the
coefficients are not shared.
Table 5: Cross-backbone R2e gain at k = 4. The equal-weight protocol uses the
seven development builds; the matched-cohort columns place the three bases on
the same 3,482 rows. HGB and TabICLv2 are separate bases with R2e refitted
on each base’s source OOF; TabM is a third base here, not the distilled student
of Stage II. The TabM equal-weight interval is computed on its full d > k cohort;
its matched-cohort point estimate is +0.0137.
Base                ∆AUC            95% CI          Matched ∆AUC   Matched ∆Brier

HGB                 +0.0143    [+0.0094, +0.0191]      +0.0138        −0.0080
TabICLv2            +0.0133    [+0.0082, +0.0175]      +0.0132        −0.0085
TabM (third base)   +0.0114    [+0.0060, +0.0166]      +0.0137        −0.0090




Real versus sham. The sham permutes the event-to-team assignment while
keeping counts and timing. Table A.1 reports the paired real-minus-sham dif-
ference. The correctly attributed event adds +0.0142 [+0.0092, +0.0192] over
the sham on average. Five of the seven builds have an interval that excludes
zero; the two exceptions are SP J49 and ED J66, the latter only marginally.
The sham is not zero, because a misattributed event still carries a weak activity


                                         25
signal, but the real attribution accounts for most of the gain. This rules out the
interpretation that any “an event happened” feature would do.

Frozen decision layer. The corrected probability is fed into the expected-value-
of-waiting (EVW) policy without re-estimating its threshold. We write E0 for
the base predictor, E1 for the predictor with R2e, and E2 for the variant that re-
estimates the EVW threshold on the corrected source OOF. Table 6 reports the
result. At budget B = 2 s, E1 reduces Brier loss by −0.0067 [−0.0097, −0.0036];
at B = 4 s, by −0.0083 [−0.0115, −0.0050]. The mean observation time changes
by +0.026 s at B = 2 s and −0.027 s at B = 4 s, so the gain is not bought
by waiting longer. E2 does not improve the Pareto trade-off and is kept as a
negative control.

Table 6: Frozen expected-value-of-waiting (EVW) integration: E0 (base) versus
E1 (R2e) at the two prespecified budgets. Equal weight over seven builds; paired
game-cluster bootstrap. ∆time is the change in mean observation time; positive
means E1 waits longer.
    Budget B    E0 Brier     E1 Brier             ∆Brier [95% CI]    ∆time (s)

    2s              0.1313     0.1245   −0.0067 [−0.0097, −0.0036]     +0.026
    4s              0.1249     0.1166   −0.0083 [−0.0115, −0.0050]     −0.027



First external read. The first read of the sealed 366-game holdout evaluates
R2e prediction and frozen-EVW transfer on the 330 applicable games. The 366
games are 134 Storm Point, 110 E-District, 86 World’s Edge, and 36 Olympus;
Olympus lies outside the three map environments and enters no read, which
leaves the 330 applicable games. Within those games the read covers the 3,707
Storm Point and 3,106 E-District fights that last longer than 4 s and carry a
valid ring-margin frame at k = 4; the Stage III read uses the same analysis
population (Table 13). Table 7 reports the four strata. At k = 4 the Brier
gain is −0.0051 on Storm Point, −0.0050 on E-District, −0.0084 on World’s
Edge hu, and −0.0075 on the mu5 cold start; all four intervals exclude zero.
The equal-weight gain is −0.0060 over the three map environments. This is


                                        26
the first of three prespecified analyses of the same holdout; the second is the
k = 4 capability transfer (Table 8), and the third is the Stage III confirmation
(Table 13).

Table 7: First read of the sealed 366-game holdout: R2e prediction at k = 4.
T0 is TabICLv2, T1 is TabICLv2+R2e; the ∆Brier column is T1−T0. WE is
World’s Edge. n is the number of fights longer than 4 s with a valid ring-margin
frame at k = 4. This is the first of three prespecified analyses of the same
holdout.
 Stratum                 Games    n T0 AUC T1 AUC T0 Brier                 ∆Brier [95% CI]

 SP mu2                    134 3,707   0.9114    0.9187   0.1200 −0.0051 [−0.0076, −0.0028]
 ED mu1                    110 3,106   0.9055    0.9129   0.1244 −0.0050 [−0.0082, −0.0019]
 WE hu                      24   720   0.9070    0.9197   0.1240 −0.0084 [−0.0149, −0.0023]
 WE mu5                     62 1,731   0.9240    0.9339   0.1108 −0.0075 [−0.0111, −0.0039]

 Equal-weight (3 maps)       – 9,264       –         –        –                    −0.0060



   Table A.2 reports the decision layer on the same read. At budget B =
4 s, E1 reduces loss on all three maps (−0.0051 Storm Point, −0.0049 E-
District, −0.0080 World’s Edge); all intervals exclude zero. At B = 2 s, Storm
Point and World’s Edge exclude zero, while E-District is borderline (−0.0032
[−0.0065, +0.0002]). The mean observation time changes by at most 0.08 s.


7.3. Does the student preserve the teacher at k = 4?

   The k = 4 student is non-inferior to the teacher within the prespecified
deployment tolerances (Table 8; Figure 2 gives the point estimates). The non-
inferiority rule is

           LCB5% (∆AUC) > −0.005           and     UCB95% (∆Brier) < 0.003,             (10)

from a paired game-cluster bootstrap. The claim is non-inferiority within de-
ployment tolerances.
   The student’s advantage is probability calibration rather than a large AUC
margin. On the development partition, the 32D student reaches Brier 0.1157
against 0.1170 for TabM without distillation and 0.1163 for TabM+R2e, while


                                            27
AUC is within 0.0009 (Table 4). The transfer therefore preserves the teacher’s
calibrated event-aware probability, not only its ranking.

Table 8: k = 4 capability transfer on the sealed 366-game holdout (330 appli-
cable games, n = 9,264 fights across three maps). Entries are AUC / Brier for
the student and teacher, and paired differences with 95% intervals. Negative
∆Brier favours the student. The decision column applies the rule in Eq. (10).
The k = 2 and k = 1 columns are earlier-checkpoint sensitivity analyses outside
the k = 4/8/12 operating range. The TabM+R2e point estimate shown in Fig-
ure 2 is a reference marker and is not part of the non-inferiority decision, so it
is not tabulated here.
                      k = 4 primary             k = 2 secondary            k = 1 sensitivity

Student AUC               0.9200                     0.9039                     0.8905
Student Brier             0.1138                     0.1254                     0.1342
Teacher AUC               0.9198                     0.9045                     0.8932
Teacher Brier             0.1143                     0.1251                     0.1325
∆AUC [95% CI] +0.0003 [−0.0008, +0.0013] −0.0007 [−0.0020, +0.0007] −0.0027 [−0.0045, −0.0009]
∆Brier [95% CI] −0.0004 [−0.0013, +0.0004] +0.0003 [−0.0007, +0.0013] +0.0017 [+0.0005, +0.0030]
Decision               non-inferior                   pass                 pass (marginal)



    The sealed-holdout read is single-seed, so we also vary the student/fold seed
on the development cohort (three seeds; the holdout is not re-read). Table A.3
reports the student-minus-teacher differences. The largest AUC deficit is 0.0017
and the largest Brier increase is 0.0008, both well inside the prespecified margins;
the holdout read remains the single prespecified confirmation.

7.4. How does early predictability vary across realized fight durations?
    At a fixed checkpoint k = 4, prediction quality falls sharply with the realized
fight duration (Table 9; Figure 3). Realized duration is a post-outcome variable:
it is used here only for retrospective stratification and is never provided as an
input to the prediction or continuation models. The question is therefore not
whether the model can see the future, but how difficult the same k = 4 prediction
problem turns out to be for fights that eventually last longer.
    Fights longer than 16 s are 54% of the cohort but contribute about 82%
of the shared errors. The pattern is not a model-capacity artifact: the same


                                              28
                 (a) k=4 AUC (higher is better)                                      (b) k=4 Brier (lower is better)

                                                                          0.11475
       0.9205
                                                                          0.11450
                              0.9200 (+0.0003)                                           0.1143                      0.1143 (ref)
       0.9200        0.9198                                               0.11425




                                                                  Brier
 AUC




                                                                          0.11400
       0.9195                                     0.9194 (ref)                                    0.1138 (-0.0004)
                                                                          0.11375

       0.9190                                                             0.11350

                                                                          0.11325
                Teacher           Student         TabM+R2e                          Teacher           Student        TabM+R2e




Figure 2: Capability transfer at k = 4. Teacher, distilled student, and the
TabM+R2e reference on the sealed holdout. The student matches the teacher
within the prespecified margins; the figure is a point-estimate view and does
not replace the paired intervals in Table 8. Point estimates are shown at four
decimals, with paired differences computed from unrounded predictions; ref
marks the TabM+R2e reference marker.




Table 9: Duration-stratified prediction difficulty at a fixed k = 4 checkpoint.
Shared error is the fraction of fights in each bin on which both the distilled
student and its R2e teacher are misclassified at the 0.5 threshold. Bins are
defined by realized fight duration.
                          Duration                n      AUC               Brier       Shared error

                          ≤8s                    585     0.995             0.028                  2.6%
                          8–16 s             1,011       0.973             0.063                  7.3%
                          16–32 s            1,179       0.880             0.140                  17.7%
                          > 32 s                 707     0.720             0.224                  29.3%




                                                                 29
student and the same features are used; only the realized duration differs. The
practical implication is that a single early checkpoint is not equally informative
across fights, which is what motivates a state-dependent decision about whether
to wait.
   Waiting helps, but only for fights that survive. On the common d > 12
cohort, moving from k = 4 to k = 12 improves HGB AUC by +0.0471 on Storm
Point and +0.0513 on E-District, with Brier reductions of 0.0271 and 0.0279
(Table 10). The PCD student shows the same direction, which is what makes
the wait–accuracy trade-off of Stage III possible.

Table 10: Effect of waiting on the common d > 12 cohort (HGB, equal weight
over builds; Storm Point n = 930, E-District n = 1,430). Intervals are 95%
game-level paired bootstrap intervals for k = 12 minus k = 4. Negative ∆Brier
favours k = 12. The point estimate and interval are bootstrap summaries over
games and need not equal the difference of the two pooled AUCs shown.
  Map           AUC k = 4 → k = 12            ∆AUC [95% CI]             ∆Brier [95% CI]

  Storm Point        0.8432→0.8934 +0.0471 [+0.0318, +0.0636] −0.0271 [−0.0359, −0.0184]
  E-District         0.8396→0.8916 +0.0513 [+0.0407, +0.0616] −0.0279 [−0.0346, −0.0211]




7.5. Does value-aware gating improve the frontier?

   The main comparison is the value-aware policy against fixed checkpoints. It
waits only when the current prediction is still uncertain and the fight is likely
to survive, and it falls back to the latest available checkpoint when the fight
ends early. Fixed k = 4 is the zero reference; fixed k = 8 reaches J = 0.0065
on Storm Point and 0.0073 on E-District at λ = 0.0025, and −0.0028 and
−0.0021 at λ = 0.005. Table 11 reports the cost-adjusted comparison at the
two reference penalties; Table 12 gives the operating points. At λ = 0.0025 the
value-aware policy reaches J = 0.0160 and 0.0196, against 0.0113 and 0.0150
for fixed k = 12. At λ = 0.005 it reaches 0.0084 and 0.0099, against −0.0060
and −0.0020 for fixed k = 12. The paired contrast against fixed k = 12 excludes
zero in all four cells.



                                            30
                           (a) AUC at k=4 by duration                                            (b) Share of total shared errors
              1.00
                                                                                         0.4




                                                                Share of shared errors
              0.95
                                                                                         0.3
 AUC at k=4




              0.90

              0.85                                                                       0.2

              0.80
                                                                                         0.1
              0.75


                     <=8        8-16        16-32         >32                                  <=8       8-16        16-32      >32
                                Fight duration (s)                                                       Fight duration (s)




Figure 3: Duration-stratified prediction difficulty at k = 4. (a) AUC by realized
fight duration. (b) Each duration bin’s share of the total shared errors (fights on
which both the student and its teacher are misclassified); the within-bin shared-
error rates are 2.6%, 7.3%, 17.7%, and 29.3%. Long fights are a minority of the
cohort but dominate the error, which is the empirical motivation for state-
dependent observation.




Table 11: Cost-adjusted comparison at the two reference penalties (SP = Storm
Point, ED = E-District). Each policy cell is J(λ); the value-aware cell also gives
its 95% game-level paired bootstrap interval. The last column is the paired
contrast of the value-aware policy against fixed k = 12. Survival-only and
confidence-only isolate the two components of the gate. ∆J is computed from
unrounded values and may differ from the difference of the rounded cells by
0.0001.
Map λ                   Fixed k=12 Survival Confidence Value-aware J [95% CI]                                    ∆J vs k=12 [95% CI]

SP             0.0025        0.0113   0.0121         0.0167   0.0160 [0.0105, 0.0209] +0.0047 [+0.0014, +0.0073]
SP             0.005        −0.0060   0.0025         0.0088   0.0084 [0.0034, 0.0129] +0.0144 [+0.0103, +0.0177]
ED             0.0025        0.0150   0.0151         0.0198   0.0196 [0.0142, 0.0247] +0.0047 [+0.0035, +0.0058]
ED             0.005        −0.0020   0.0014         0.0099   0.0099 [0.0057, 0.0138] +0.0119 [+0.0082, +0.0154]




                                                              31
   Table 12 makes the division of labour explicit. At λ = 0.0025 the value-aware
policy waits 3.86 s on Storm Point and 4.70 s on E-District, against 6.90 s and
6.79 s for fixed k = 12, while keeping AUC within 0.007. On E-District the
action share drops from 100% to 63.9%, which removes the degenerate “always
wait” behaviour of the survival-only gate. Relative to confidence-only, value-
aware changes the fallback share by −0.5 pp at λ = 0.0025 and −0.4 pp at
λ = 0.005 on Storm Point, with the action share nearly unchanged and the
mean wait within 0.04 s. On E-District, where fights are longer, the selected
survival threshold is inactive: the survival constraint binds less and the value
term dominates, which is the appropriate adaptation of the same policy to
a different duration distribution. The survival scores therefore serve a routing
role: they reduce the share of waits that end before the target and route between
k = 8 and k = 12. The value margin decides whether to wait at all.

Table 12: Operating points and routing (SP = Storm Point, ED = E-District).
Action is the share that decided to wait; reached target and fallback are its two
exhaustive components. Shares are rounded to one decimal place; the identity
is computed from unrounded shares. Mean wait is in seconds. The three policy
rows at each map and penalty separate the value term from the continuation
term.
        Map λ                  Policy   AUC    Brier Mean wait Action Reach/fall

        SP   0.0025     Survival-only 0.9538 0.0860       5.67   89.7% 71.8 / 17.9
        SP   0.0025 Confidence-only 0.9512 0.0858         3.90   51.5%   44.2 / 7.3
        SP   0.0025      Value-aware 0.9504 0.0866        3.86   51.4%   44.6 / 6.8
        SP   0.005      Survival-only 0.9403 0.0977       2.42   46.8%   44.8 / 2.0
        SP   0.005    Confidence-only 0.9487 0.0877       3.17   41.4%   36.7 / 4.8
        SP   0.005       Value-aware 0.9483 0.0881        3.15   41.4%   37.1 / 4.4
        ED   0.0025     Survival-only 0.9498 0.0863       6.63 100.0% 67.8 / 32.2
        ED   0.0025 Confidence-only 0.9492 0.0864         4.70   63.9% 50.8 / 13.2
        ED   0.0025      Value-aware 0.9491 0.0865        4.70   63.9% 50.8 / 13.2
        ED   0.005      Survival-only 0.9275 0.1069       1.94   38.6%   36.4 / 2.2
        ED   0.005    Confidence-only 0.9368 0.0963       2.35   31.3%   26.4 / 4.9
        ED   0.005       Value-aware 0.9369 0.0963        2.35   31.3%   26.4 / 4.9



   The confidence-only ablation is within 0.0008 of the value-aware policy on
Storm Point and within 0.0002 on E-District, identifying the value term as the


                                              32
first-order signal. The two-step variant reduces mean wait by 0.02–0.13 s and
changes J by at most 0.0004; the one-shot policy therefore captures most of the
value of a sequential controller without maintaining a multi-step state machine
online. Section 7.6 details the continuation guardrail.

                        (a) Storm Point                                              (b) E-District
         0.03                             Fixed k=8
                                          Fixed k=12                 0.03
                                          Survival-only
         0.02
                                          Confidence-only            0.02
                                          Value-aware
         0.01
                                                                     0.01
         0.00
 J(λ)




                                                             J(λ)
                                                                     0.00
        −0.01
                                                                    −0.01
        −0.02
                                                                    −0.02
        −0.03
                                                                    −0.03
        −0.04
                 0.002 0.004 0.006 0.008 0.010                               0.002 0.004 0.006 0.008 0.010
                Waiting penalty λ (Brier per second)                        Waiting penalty λ (Brier per second)




Figure 4: Cost-adjusted score J(λ) for fixed and adaptive policies. (a) Storm
Point, (b) E-District. Dashed lines are fixed checkpoints; solid lines are survival-
only, confidence-only, and value-aware policies selected on source OOF at each
λ. The shaded band is the 95% game-level bootstrap interval for the value-aware
J. Vertical dotted lines mark λ = 0.0025 and 0.005.

        Figure 4 sweeps λ from 0.0005 to 0.01. The value-aware policy is above fixed
k = 12 at 19 of 20 grid points on both maps, and the paired interval excludes
zero at 17 of 20 on Storm Point and 19 of 20 on E-District; against fixed k = 8
the interval excludes zero at every point on both maps. The advantage is not
an artefact of the two reference penalties.
        The decision accounting is exact for the value-aware policy:

                    action_share = reached_target + fallback_share.                                         (11)

At λ = 0.0025, Storm Point gives 51.4% ≈ 44.6% + 6.8% and E-District gives
63.9% ≈ 50.8% + 13.2%; at λ = 0.005, 41.4% ≈ 37.1% + 4.4% and 31.3% ≈
26.4% + 4.9% (Table 12); the displayed values are rounded to one decimal, and
the identity holds exactly for the unrounded shares in every cell. Reached target


                                                            33
is the share actually observed at the target checkpoint; fallback share is the share
that decided to wait but ended before it. Reporting only the action share would
conflate the decision with the observation, which is why the two components
are separated.
   The value-aware thresholds selected on source OOF are θ = 0.45, θu = 0.40
on Storm Point and θ = 0.30, θu = 0.45 on E-District at λ = 0.0025; at
λ = 0.005 they are θ = 0.45, θu = 0.35 and θ = 0.30, θu = 0.30. Target labels
play no role in their selection, and the target cohort is used for retrospective
evaluation.


7.6. Why a parsimonious gate suffices

   The gate is deliberately parsimonious: a first-order value signal decides
whether waiting is worthwhile, and a continuation model acts as a guardrail
and router. The three variants at the two reference penalties are reported in
Table A.4 of the Appendix; their J cells duplicate the survival-only, confidence-
only, and value-aware columns of Table 11.
   The continuation-only design produces differentiated operating points but
a lower cost-adjusted score; the confidence-only design is not worse than the
full policy in J and is within 0.0008 on Storm Point and 0.0002 on E-District
(Table 11).      A paired game-level bootstrap of the difference (value-aware
minus confidence-only) gives ∆J = −0.0007 [−0.0019, +0.0001] on Storm
Point at λ = 0.0025, −0.0003 [−0.0010, +0.0001] at λ = 0.005, and −0.0001
[−0.0004, +0.0000] and +0.00002 [0.00000, +0.00005] on E-District; the confi-
dence margin alone therefore already attains the frontier. This is the intended
hierarchy, which we summarise as a confidence-gated policy with a continuation
guardrail: the value signal carries the decision, while the survival scores act
as a guardrail that avoids waits which cannot be observed and as a router
between k = 8 and k = 12. The guardrail’s measurable effect on the decision
accounting is visible on Storm Point: it reduces the fallback share from 7.32%
to 6.79% at λ = 0.0025 (paired difference −0.53 pp, 95% CI [−0.91, −0.15] pp)
and from 4.75% to 4.38% at λ = 0.005 (−0.38 pp, [−0.70, −0.08] pp; Table 12);


                                        34
on E-District, where fights are longer, it does not bind (fallback difference
0.00 pp) and lets the value signal operate. A two-step variant reduces wait
by only 0.02–0.13 s and changes J by at most 0.0004, so the one-shot policy
captures most of the value of a sequential controller without maintaining a
multi-step state machine online.


7.7. Does the policy confirm on the sealed holdout?

   The sealed 366-game holdout is a true external read: the students and the
gate are trained on the development source, the value-aware thresholds are
frozen from source OOF, and the holdout labels enter this comparison once.
Table 13 reports the Stage III comparison on the 134 Storm Point and 110 E-
District holdout games. In all four map–penalty cells, the value-aware policy
has a higher cost-adjusted score than fixed k = 12, and every paired interval
excludes zero. The AUC is 0.002–0.015 lower, which is the intended trade: the
policy spends less time waiting and accepts a small ranking loss in exchange for
a better cost-adjusted outcome. The holdout therefore confirms the Stage III
frontier rather than only the development-cohort ordering.

Table 13: Stage III on the sealed 366-game holdout (SP: 3,707 fights / 134
games; ED: 3,106 fights / 110 games). The cohort is the d > 4 analysis popu-
lation with complete k = 4 features, the same population as the first two reads;
72 Storm Point and 51 E-District fights fail these conditions. Students and gate
are trained on the development source; the value-aware thresholds are frozen
from source OOF. ∆J is the paired game-level contrast against fixed k = 12.
All columns are from the same run.
   Map        λ    Value-aware J   Fixed k=12 J                  ∆J [95% CI]

   SP     0.0025          0.0152           0.0090   +0.0062 [+0.0045, +0.0077]
   SP      0.005          0.0075        −0.0085     +0.0160 [+0.0140, +0.0179]
   ED     0.0025          0.0191           0.0163   +0.0027 [+0.0012, +0.0038]
   ED      0.005          0.0089        −0.0007     +0.0097 [+0.0062, +0.0130]




                                      35
7.8. How does the system perform on the two resources?

   Amortized model inference cost is 2.3–7.8 microseconds per fight,
against seconds per call for the teacher: 3 ms / 1,325 rows for TabM and 2.9 ms
/ 1,325 rows for HGB, forward plus sigmoid/mean. This measures the model-
side forward pass rather than feature construction or end-to-end deployment
latency; observation wait is 0–6.9 seconds (Table 14). A single-fight batch-1
forward pass of the same TabM student takes about 0.11 ms wall-clock on the
same GPU (model call plus dispatch, feature assembly excluded). Even at this
per-call latency, the predictor remains more than three orders of magnitude
below the observation wait.
Table 14: Resource table. Mean wait is in seconds; online cost is the batch-
amortized forward-pass estimate in microseconds per fight. AUC is reported
separately for Storm Point and E-District. Cells with a single value apply to
both maps.
 Policy                    Mean wait     Online cost (µs/fight)   AUC (SP / ED)

 Fixed k = 4                  0.00               2.26             0.9227 / 0.9145
 Fixed k = 8                  3.74            4.16 / 4.14         0.9430 / 0.9371
 Fixed k = 12              6.90 / 6.79        5.75 / 5.64         0.9564 / 0.9501
 Survival-only primary     5.67 / 6.63        7.40 / 7.76         0.9538 / 0.9498
 Survival-only secondary   2.42 / 1.94        5.79 / 5.52         0.9403 / 0.9275
 Value-aware (0.0025)      3.86 / 4.70        6.53 / 6.93         0.9504 / 0.9491
 Value-aware (0.005)       3.15 / 2.35        6.15 / 5.71         0.9483 / 0.9369



   The inference cost is five to six orders of magnitude smaller than the wait.
Distillation has removed the compute bottleneck; the remaining operational
constraint is information-acquisition latency. This is the resource hierarchy that
motivates RAAP. Figure 5 places the operating points on the two-dimensional
resource plane.




                                         36
                                             (a) Storm Point                                                                      (b) E-District
                                                                                                                    8
                                                                                                                                                          0.96
                                 7
Online forward cost (us/fight)




                                                                                   Online forward cost (us/fight)
                                                                                                                    7
                                                                                                                                                          0.95
                                 6
                                                                                                                    6
                                                                                                                                                          0.94




                                                                                                                                                                 AUC
                                 5
                                                                                                                    5
                                                                                                                                                          0.93
                                 4                                                                                  4
                                                            Survival-only
                                            Fixed k=4       secondary
                                                                                                                                                          0.92
                                            Fixed k=8
                                 3          Fixed k=12
                                                            Value-aware (0.0025)
                                                                                                                    3
                                                            Value-aware (0.005)
                                            Survival-only                                                                                                 0.91
                                            primary
                                                                                                                    2
                                     0       2        4          6                                                       0       2         4          6
                                         Mean observation wait (s)                                                           Mean observation wait (s)




Figure 5: Two-dimensional resource plane. Observation wait (s) on the x-axis,
online forward-pass cost (µs/fight) on the y-axis, and AUC as colour, separately
for (a) Storm Point and (b) E-District. Value-aware operating points at λ =
0.0025 and 0.005 are included. The two resources are not collapsed into one
currency.


7.9. Summary of the results

                                 The event-aware representation is the first representation with a confirmed
gain (Section 7.1). On that representation, the system has a low-cost predictor
(Section 7.3), a strong duration-dependent predictability signal (Section 7.4),
and a value-aware policy that produces a significantly better cost-adjusted fron-
tier (Sections 7.5–7.7). Fixed long observation remains the accuracy reference;
the adaptive policy’s value is in choosing when the extra observation is worth
its wait. The resource analysis (Section 7.8) shows that inference is negligible
and observation delay is the binding constraint.


8. Discussion and Limitations

8.1. Three stages of evidence

                                 RAAP is supported at three levels, and they are not additive. At the repre-
sentation level, the event block is the first representation in our comparison with


                                                                                                                    37
a confirmed gain; static presence and proximity are directionally consistent but
not statistically established. At the transfer level, the 32D student preserves
the teacher’s k = 4 prediction within the prespecified margins on the sealed
366-game holdout. At the policy level, the value-aware gate produces a cost-
adjusted frontier that exceeds fixed k = 12 over most of the λ range, and the
sealed 366-game holdout confirms this frontier, while fixed k = 12 remains the
raw-accuracy reference. The representation raises the prediction level, transfer
lowers its cost, and the gate extracts the gain from waiting.


8.2. Why the transfer works

   The teacher is not a larger version of the student. It is a frozen tabular
foundation model with an additive, low-dimensional event correction on the
log-odds scale. That structure determines what can be transferred.
   The correction is a residual on the log-odds scale. The dense bilateral state
produces a base logit, the sparse event block produces an offset, and the teacher’s
soft label is the sigmoid of their sum. It is a structured residual, not an arbi-
trary function of the 32 inputs. A student that sees the same event block can
represent the residual directly. A student that sees only the 17-dimensional base
cannot, because the information is absent from its input. The 17D result is the
counterfactual: same loss, same teacher, same folds, but ∆AUC −0.0119 on
Storm Point and −0.0124 on E-District, with intervals excluding zero (Table 3).
Adding capacity to the 17D student cannot restore event-level information that
is absent from its input; the limitation is representational, not optimization.
   The 32D student is trained on the same soft labels with a 0.5/0.5 hard/soft
mixture. The soft term carries the teacher’s residual; the hard term anchors the
student to the observed outcome and keeps the teacher’s calibration errors from
dominating, so the residual transfers without the teacher defining the target
outright. The result is non-inferiority at k = 4: the +0.0003 AUC point estimate
has an interval that includes zero (Table 8), and the three-seed development
check keeps the gap inside the margins (Table A.3); the structured correction
survives compression.


                                        38
   This also explains why the teacher is frozen. Joint fine-tuning would let the
residual structure move while the student is fitted, so the 32D input would no
longer be tied to a fixed event correction. Freezing the teacher fixes the target of
the transfer; the student’s job is to realize it in a cheaper hypothesis class. The
17D ablation shows what happens when the hypothesis class cannot express the
target.


8.3. What the adaptive policy does and does not establish

   The value-aware policy does not dominate fixed long observation on raw
accuracy. Fixed k = 12 remains the accuracy reference: it waits for the latest
checkpoint the fight reaches and achieves the highest AUC and the lowest Brier,
but it never adapts its horizon to the observed state.
   What the policy establishes is a cost-adjusted frontier: at λ = 0.0025 it
exceeds fixed k = 12’s J on both maps with 2–3 s less wait, and at λ = 0.005
both value-aware and survival-only remain positive while fixed k = 8 and k = 12
are negative. The decomposition is the useful result. The value term—is the
current prediction still uncertain?—is first-order. The continuation term—will
the fight survive?—supplies feasibility and routing; survival tells the system
whether the information will arrive, not whether it is worth waiting for. That
is why the policy is framed as value-aware rather than survival-aware.


8.4. The resource hierarchy

   The Stage II distillation result changes the resource picture. Before distilla-
tion, the teacher’s per-call cost is measured in seconds. After distillation, the
student’s batch-amortized forward pass is measured in microseconds per fight.
The online compute bottleneck is largely removed.
   What remains is observation delay. A fight may end before the next check-
point; the system can decide to wait but cannot control whether the information
will arrive. This is why action share and reached target must be reported sepa-
rately: deciding to wait and actually observing the next checkpoint are different
events.


                                        39
   The resource hierarchy is the core RAAP argument:

      Capability distillation reduces the computational burden, making
      information acquisition latency the dominant operational constraint.

The layered design is also an engineering advantage. The base predictor is swap-
pable (HGB, TabICLv2, TabM) without retraining the base; R2e is a lightweight
post-hoc correction fitted on the base’s out-of-fold probabilities. The frozen
teacher fixes the distillation target, and the policy thresholds can be updated
for a new λ without retraining the predictor. These are properties a jointly
optimized end-to-end model would not provide.


8.5. Scope of the evidence

   The empirical scope is the ALGS replay data used in this study: Storm Point
and E-District, with the development target builds and the frozen feature and
teacher protocols. The sealed 366-game holdout confirms the R2e prediction
gain, the k = 4 non-inferiority result, and the Stage III cost-adjusted frontier;
policy thresholds remain source-only.
   The policy thresholds are selected on source out-of-fold predictions and
frozen before the target read; target labels are not used for threshold selection.
The target cohort is therefore a source-calibrated policy evaluation. Game-level
bootstrap quantifies sampling uncertainty; a prospective fresh-tournament test
is left to future work.
   We describe the policy results as a source-calibrated target-cohort eval-
uation on the development cohort, confirmed on the sealed holdout in Sec-
tion 7.7.


8.6. Limitations

   • Data scope and external validity. The “bilateral” baseline already
      contains static third-party presence counts, so the comparison isolates
      directional event content over presence and proximity rather than a full
      three-team identity model. The event-level gain varies across builds (the


                                        40
     weakest is +0.006 and not significant), and overlapping fights can count
     the same event more than once (21.4% of event-fight pairs, maximum 7).
     The policy evidence covers Storm Point and E-District; a fresh-tournament
     or cross-season test is future work.

  • Seeds and holdout. The teacher labels at all checkpoints are nested,
     and target evaluation uses real labels. All three holdout reads (R2e pre-
     diction, capability transfer, and Stage III) are single-seed; a three-seed
     development check (Table A.3) keeps the student within the same mar-
     gins.

  • Gate and cost proxies.          The value term is the confidence margin
     |p4 − 0.5|, a transparent first-order proxy; the continuation model supplies
     feasibility and routing. The online cost is a batch-amortized model-side es-
     timate, not an end-to-end deployment latency, and λ is a Brier-equivalent
     penalty per second. The frontier is a sensitivity surface over λ.

  • One-shot policy and fallback. The main policy decides at k = 4 and
     does not re-decide at k = 8; the two-step ablation reduces mean wait
     by at most 0.13 s. When a fight ends before the target checkpoint, the
     system falls back to the latest available checkpoint prediction rather than
     a terminal-state prediction.

8.7. Future work

   The current conclusions would be strengthened or revised by:

  1. a fresh-tournament sample with the frozen policy, at a prespecified feasible
     allocation (about 210 games, e.g., 110 Storm Point / 100 E-District, for a
     50% effect at 80% joint power);
  2. a calibrated value-of-information regressor, to replace the confidence mar-
     gin with an explicit expected-gain estimate;
  3. multiple seeds and a third map, to separate model variance from map
     effects;


                                       41
  4. a measured waiting cost from a downstream action model, to replace the
     Brier-equivalent penalty with a calibrated utility.

These extensions would raise the evidence level beyond the present study.


8.8. Broader applicability

   The same structure—a dense baseline prior, sparse directional shocks, and
a decision window that can close—appears in real-time fraud detection, clinical
deterioration triage, and cyber-intrusion response. RAAP’s ingredients are not
tied to battle royale: a frozen prior with an event-conditioned correction, a
distilled student that makes the correction cheap, and a value-aware observation
policy. The present evidence is from ALGS; extending the pipeline to a second
domain is future work.


8.9. Conclusion

   RAAP demonstrates a layered approach to prediction in event-structured
dynamic interactions. It represents directional external interventions, transfers
the resulting predictive capability to lightweight multi-horizon predictors, and
allocates observation effort according to both the predicted availability of the
next checkpoint and the value of the information it would provide. In ALGS
replay evaluation, event-conditioned enhancement yields consistent gains across
three backbones, the distilled k = 4 student is non-inferior to its corrected
teacher within prespecified tolerances, and value-aware checkpoint selection sig-
nificantly improves the cost-adjusted score over fixed checkpoints across most of
the waiting-cost range, and the sealed 366-game holdout confirms this frontier,
while fixed k = 12 remains the raw-accuracy reference. The resource analysis
further shows that, after capability transfer, measured online forward-pass cost
is small relative to the time required to acquire later observations. These re-
sults establish adaptive information acquisition as an important component of
resource-aware predictive-system design.




                                       42
Appendix A. Supplementary tables

   This appendix collects secondary tables removed from the main text: the
per-build real-versus-sham detail (Table A.1), the holdout EVW read (Ta-
ble A.2), seed stability (Table A.3), and the gate ablation (Table A.4).

Table A.1: Real event versus misattributed-event sham at k = 4: AUC differ-
ence. The sham permutes the event-to-team assignment while keeping counts
and timing; the reported quantity is real minus sham. Equal weight over the
seven builds.
             Map            Build    Real − sham               95% CI

             SP             J66          +0.0260    [+0.0135, +0.0433]
             SP             J48          +0.0096    [+0.0002, +0.0221]
             SP             J49          +0.0033    [−0.0038, +0.0105]
             ED             J48          +0.0099    [+0.0012, +0.0200]
             ED             J35          +0.0097    [+0.0008, +0.0184]
             ED             J66          +0.0258    [−0.0005, +0.0486]
             ED             J77          +0.0151    [+0.0069, +0.0265]

             Equal-weight   –            +0.0142    [+0.0092, +0.0192]



Table A.2: First read: frozen expected-value-of-waiting (EVW) policy on the
sealed holdout. Entries are Brier loss at the mean observation time, written
as loss@time with time in seconds; E0 is the base predictor, E1 adds R2e, and
∆loss is E1−E0. WE is World’s Edge.
        Map Budget E0 loss@time E1 loss@time                 ∆loss [95% CI]

        SP      2s     0.1251@1.87   0.1200@1.89 −0.0050 [−0.0079, −0.0021]
        SP      4s     0.1200@3.88   0.1149@3.87 −0.0051 [−0.0076, −0.0028]
        ED      2s     0.1339@1.68   0.1308@1.71 −0.0032 [−0.0065, +0.0002]
        ED      4s     0.1244@3.47   0.1196@3.42 −0.0049 [−0.0081, −0.0017]
        WE      2s     0.1220@1.93   0.1136@2.01 −0.0084 [−0.0125, −0.0046]
        WE      4s     0.1148@3.37   0.1068@3.44 −0.0080 [−0.0116, −0.0049]




                                        43
Table A.3: Seed stability of the k = 4 student on the development cohort (three
seeds; the sealed holdout is not re-read). Entries are student minus teacher on
the same target rows. All cells are inside the margins of Eq. (10).
                     Map              Seed        ∆AUC       ∆Brier

                     Storm Point      0          −0.0012    +0.0008
                     Storm Point      1          −0.0017    +0.0004
                     Storm Point      2          −0.0010    +0.0004
                     E-District       0          +0.0009    −0.0010
                     E-District       1          +0.0008    −0.0005
                     E-District       2          +0.0013    −0.0014




Table A.4: Gate ablation at the two reference penalties. Each cell is J(λ); the
value-aware policy is the main system.
 Variant              SP J(0.0025)        SP J(0.005)      ED J(0.0025)   ED J(0.005)

 Continuation-only           0.0121              0.0025          0.0151        0.0014
 Confidence-only             0.0167              0.0088          0.0198        0.0099
 Value-aware                 0.0160              0.0084          0.0196        0.0099




                                            44
CRediT authorship contribution statement

   Minxing Wang: Conceptualization, Methodology, Software, Investigation,
Writing – original draft, Writing – review & editing.       Pavel Braslavski:
Methodology, Supervision, Writing – review & editing. Dmitry I. Ignatov:
Supervision, Validation, Writing – review & editing.


Declaration of Competing Interest

   The authors declare that they have no known competing financial interests or
personal relationships that could have appeared to influence the work reported
in this paper.


References

Aronsson, L., Rahbar, A., & Chehreghani, M. H. (2026). A survey on active fea-
    ture acquisition strategies. In Proceedings of the Thirty-Fifth International
    Joint Conference on Artificial Intelligence (IJCAI) (pp. 7740–7748).

Berta, E., Holzmüller, D., Bach, F. et al. (2026). CalArena: A large-scale
    post-hoc calibration benchmark. arXiv preprint arXiv:2605.30188.

Breiman, L. (1996). Stacked regressions. Machine Learning, 24 , 49–64.

Brier, G. W. (1950). Verification of forecasts expressed in terms of probability.
    Monthly Weather Review, 78 , 1–3.

De Bois, M., Parmentier, F., Puget, R., Tanti, M., & Peltier, J. (2025). Pan-
    daSkill — player performance and skill rating in esports: Application to
    League of Legends. arXiv preprint arXiv:2501.10049.

Drachen, A., Yancey, M., Maguire, J., Chu, D., Wang, I. Y., Mahlmann, T.,
    Schubert, M., & Klabajan, D. (2014). Skill-based differences in spatio-
    temporal team behaviour in defence of the Ancients 2 (DotA 2). In 2014
    IEEE Games, Media, Entertainment Conference (GEM) (pp. 1–8). Piscat-
    away, NJ, USA: IEEE.


                                       45
Ebihara, A. F., Miyagawa, T., Sakurai, K., & Imaoka, H. (2025). Learning
    the optimal stopping for early classification within finite horizons via se-
    quential probability ratio test. In International Conference on Learning
    Representations (ICLR). ArXiv:2501.18059.

Giacchetta, C., Bogani, A., Barbera, C., De Toni, G., Caprio, M., Pugnana,
    A., & Passerini, A. (2026). Should i stay or should i show? learning to
    selectively disclose information. arXiv preprint arXiv:2609.39818.

Gorishniy, Y., Kotelnikov, A., & Babenko, A. (2025). TabM: Advancing tab-
    ular deep learning with parameter-efficient ensembling. In International
    Conference on Learning Representations (ICLR). ArXiv:2410.24210.

Hartvigsen, T., Gerych, W., Thadajarassiri, J., Kong, X., & Rundensteiner,
    E. (2022). Stop&hop: Early classification of irregular time series. In
    Proceedings of the 31st ACM International Conference on Information &
    Knowledge Management (CIKM) (pp. 4639–4643). doi:10.1145/3511808.
    3557460.

Hayakawa, N., Shimari, K., Yamasaki, K., Hoshikawa, H., Tsuchida, R., &
    Matsumoto, K. (2025). Round outcome prediction in VALORANT using
    tactical features from video analysis. In IEEE Conference on Games (CoG).
    doi:10.1109/CoG64752.2025.11114177.

Hinton, G., Vinyals, O., & Dean, J. (2015). Distilling the knowledge in a neural
    network. arXiv preprint arXiv:1503.02531.

Horvitz, E. J. (1988). Reasoning under varying and uncertain resource con-
    straints. In Proceedings of the Seventh National Conference on Artificial
    Intelligence (AAAI) (pp. 111–116).

Howard, R. A. (1966). Information value theory. IEEE Transactions on Systems
    Science and Cybernetics, 2 , 22–26.

Jeong, M., Lee, D., Lee, J., & Yoo, J. (2026). Distillation of tabular foundation
    models into efficient predictors. arXiv preprint arXiv:2610.01435.


                                       46
Klein, J. P., & Moeschberger, M. L. (2003). Survival Analysis: Techniques for
    Censored and Truncated Data. (2nd ed.). New York: Springer.

Luo, X., Qi, W., Shen, K., Deng, Z., & Wu, J. (2026). A decoupled physics-
    informed expert system for stochastic trajectory prediction via spatio-
    temporal-frequency fusion. Expert Systems with Applications, 329 , 132985.
    doi:10.1016/j.eswa.2026.132985.

Murphy, A. H. (1973). A new vector partition of the probability score. Journal
    of Applied Meteorology, 12 , 595–600.

Nguyen, D., Jawhar, M., & Chesneau, N. (2026).            TFM-Retouche:      A
    lightweight input-space adapter for tabular foundation models.       arXiv
    preprint arXiv:2605.06047.

Orlova, J., Stepanov, A., & Somov, A. (2026). GUARD: Enabling fair gaming
    through the gameplay analysis using machine learning methods and expert
    knowledge. Expert Systems with Applications, 305 , 130908. doi:10.1016/
    j.eswa.2025.130908.

Peskir, G., & Shiryaev, A. (2006). Optimal Stopping and Free-Boundary Prob-
    lems. Basel: Birkhäuser.

Port, E., Jacobs, C., & Kider, J. T., Jr. (2025). Understanding player dynamics
    in battle royale environments: A data-driven analysis using the Caldera
    dataset. In Proceedings of the 2025 18th ACM SIGGRAPH Conference on
    Motion, Interaction, and Games (pp. 1–11). New York, NY, USA: ACM.

Qin, Q., Zhu, J., Chen, D., Zhang, Y., Han, J.-X., Zhang, P., Yan, Y., Sun,
    Y., & Su, Y. (2026). GEAR: Generative expansion and real anchoring
    for two-stage distillation of tabular foundation models. arXiv preprint
    arXiv:2608.18849.

Qu, J., Holzmüller, D., Varoquaux, G., & Le Morvan, M. (2025). TabICL: A
    tabular foundation model for in-context learning on large data. In Proceed-


                                      47
    ings of the 42nd International Conference on Machine Learning (ICML).
    ArXiv:2502.05564.

Qu, J., Holzmüller, D., Varoquaux, G., & Le Morvan, M. (2026).              TabI-
    CLv2: A better, faster, scalable, and open tabular foundation model.
    ArXiv:2602.11139.

Renault, A., Bondu, A., Cornuéjols, A., & Lemaire, V. (2025). Early classifi-
    cation of time series: A survey and benchmark. Transactions on Machine
    Learning Research. arXiv:2406.18332.

Renault, A., Bondu, A., Cornuéjols, A., & Lemaire, V. (2026a). Alert: Learn-
    ing trigger functions for early classification of time series using deep-rl.
    Transactions on Machine Learning Research, . ArXiv:2502.06584.

Renault, A., Bondu, A., Cornuéjols, A., & Lemaire, V. (2026b). Early clas-
    sification of time series in non-stationary cost regimes. arXiv preprint
    arXiv:2602.00918.

Renault, A., Bondu, A., Cornuéjols, A., & Lemaire, V. (2026c). End-to-end
    early classification of time series in non-stationary environments. arXiv
    preprint arXiv:2608.20044.

Russell, S., & Wefald, E. (1991). Principles of metareasoning. Artificial Intelli-
    gence, 49 , 361–395.

Sagong, C., Woo, J. Y., & Kim, H. K. (2025). Are you a hunter or camper?
    a phase-based framework for real-time survival prediction in battle royale
    using FightScore and ActiveScore. Entertainment Computing, 55 , 101040.

Schäfer, P., & Leser, U. (2020). TEASER: early and accurate time series clas-
    sification. Data Mining and Knowledge Discovery, 34 , 1336–1362.

Schubert, M., Drachen, A., & Mahlmann, T. (2016). Esports analytics through
    encounter detection. In Proceedings of the MIT Sloan Sports Analytics
    Conference.


                                       48
Silva Filho, T., Song, H., Perello-Nieto, M., Santos-Rodriguez, R., Kull, M.,
    & Flach, P. (2023). Classifier calibration: a survey on how to assess and
    improve predicted class probabilities. Machine Learning, 112 , 3211–3260.

Wald, A. (1947). Sequential Analysis. New York: Wiley.

Wang, M., Braslavski, P., & Ignatov, D. I. (2026). Disentangling persistence,
    direction, and environmental change in competitive battle royale: A multi-
    scale analysis of Apex Legends. arXiv preprint arXiv:2612.01565.

Wang, Y. (2026). Deconfounded Bellman planning for budgeted active feature
    acquisition. arXiv preprint arXiv:2611.35636.

Wolpert, D. H. (1992). Stacked generalization. Neural Networks, 5 , 241–259.

Wu, R., Der, A., & Keogh, E. J. (2022). When is early classification of time series
    meaningful? IEEE Transactions on Knowledge and Data Engineering, .
    doi:10.1109/TKDE.2021.3108580. ArXiv:2102.11487.

Xenopoulos, P., Rulff, J., & Silva, C. (2022). ggViz: Accelerating large-scale
    esports game analysis. Proceedings of the ACM on Human-Computer In-
    teraction, 6 , 238:1–238:22. doi:10.1145/3549501.

Zhang, D., Gao, J., & Li, X. (2024). Multivariate time series classification
    with crucial timestamps guidance. Expert Systems with Applications, 255 ,
    124591. doi:10.1016/j.eswa.2024.124591.

Zhou, G., & Li, K. (2026). TS-CoDesign: Structure–efficiency co-design for
    multivariate time-series classification. Expert Systems with Applications,
    329 , 133008. doi:10.1016/j.eswa.2026.133008.

Zhou, W., Zhou, Z., Shang, J., Niu, C., Zhang, M., Tao, X., & Wang, T.
    (2025). BiPC: Bidirectional probability calibration for unsupervised domain
    adaption. Expert Systems with Applications, 261 , 125460. doi:10.1016/j.
    eswa.2024.125460.



                                        49
