<!-- source: library/preprints/arXiv/2026/2026 - From Skill Representations to Coaching Decisions A Skill-Conditioned Policy for Real-Time Instruction - Schrum et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.35964 -->
<!-- authors: Mariah L. Schrum, Deepak Edakkattil Gopinath, Zixuan Lao, Srijan Srivatsa, Guy Rosman, Tiffany L. Chen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction

                                         From Skill Representations to Coaching Decisions: A
                                          Skill-Conditioned Policy for Real-Time Instruction


                                                          Mariah L. Schrum Deepak Edakkattil Gopinath Zixuan Lao
                                                                Srijan Srivatsa Guy Rosman Tiffany L. Chen
                                                                             Toyota Research Institute
                                                               {mariah.schrum,deepak.gopinath,zixuan.lao,
arXiv:2612.35964v1 [cs.AI] 21 Dec 2026




                                                           srijan.srivatsa,guy.rosman,tiffany.chen}@tri.global



                                                                                             Abstract
                                                   Pretrained representations of people can support personalization by encoding
                                                   stable individual characteristics. Once such a representation conditions an agent’s
                                                   actions, however, its consequences extend beyond prediction: the represented
                                                   person becomes the recipient of decisions shaped by the representation, including
                                                   its errors. We therefore ask whether a pretrained human representation is actionable:
                                                   which decisions it influences, whether those influences align with human behavior,
                                                   and how misalignment between the representation and the person propagates
                                                   through interaction. Our setting is real-time verbal coaching for high-performance
                                                   driving, where an agent must combine a driver’s immediate behavior with persistent
                                                   skill to decide when and what to instruct. We develop a hierarchical coaching
                                                   policy conditioned on a skill embedding learned independently of coaching data and
                                                   frozen during policy training. In participant-held-out evaluation, skill conditioning
                                                   provided little improvement in moment-level instruction-onset discrimination, but
                                                   reduced participant-level coaching-rate error by 46% and improved instruction-
                                                   category prediction over both a no-skill ablation and a scalar lap-time baseline. To
                                                   identify which decisions depend on the representation, we substitute embeddings
                                                   from other drivers while holding driving context fixed. These interventions change
                                                   coaching frequency and three of six instruction categories, while other categories
                                                   remain unchanged despite exhibiting skill-related patterns in held-out predictions,
                                                   showing that observational alignment alone does not establish that a policy uses
                                                   a representation. Finally, in a 36-participant within-subject study, participants
                                                   experienced coaching conditioned on a matched representation, a deliberately
                                                   mismatched representation, and no skill representation. Relative to mismatched
                                                   conditioning, matched conditioning produced greater above-chance compliance,
                                                   greater end-of-block lap-time improvement, and better perceived skill calibration.
                                                   Relative to no skill representation, its clearest advantage was perceived calibration;
                                                   compliance and lap-time improvement favored the matched condition but did not
                                                   reach significance. Pretrained human representations should therefore be evaluated
                                                   not only by what they encode, but by which agent decisions they influence and how
                                                   representational errors affect the people who experience those decisions.


                                         1    Introduction
                                         Pretrained representations can encode persistent characteristics of the people with whom an agent
                                         interacts. Human representations pose a particular challenge: the person being represented is also the
                                         recipient of the agent’s actions, so errors may propagate from the agent’s internal model, through its
                                         decisions, to the person’s response. Whether such errors can propagate at all depends on whether

                                         40th Conference on Neural Information Processing Systems (NeurIPS 2026). Workshop: PTA: From Pretrained Representations
                                         to Acting Agents.

the agent’s decisions use the representation, and predictive content alone does not establish that
they do. Intervening on the representation while holding all other inputs fixed shows directly which
decisions depend on it. Here, we ask whether a pretrained human representation is actionable in
three increasingly consequential senses: whether conditioning on it improves and aligns the agent’s
decisions, whether intervening on it changes those decisions, and what happens to the person when
the representation is inaccurate or absent.
Real-time verbal coaching for high-performance driving provides a setting in which these questions
matter. As drivers navigate a racetrack, coaching decisions depend on information at two timescales.
Immediate driving behavior determines what feedback is relevant in the current situation, whereas
persistent skill shapes how much coaching a learner needs and which guidance is appropriate [Iso-
Ahola, 2024]. Two drivers may make the same observable error but require different interventions
because one is learning a basic technique and the other is refining an advanced one. A policy based
only on immediate behavior risks reverting to population-average assistance, while one based only on
persistent skill cannot respond to the current situation. Effective coaching must combine both.
Prior analyses of professional high-performance driving instruction support this formulation: human
coaches vary both the amount and content of instruction with learner skill [Schrum et al., 2026b].
Existing tutoring systems similarly model learners to adapt curriculum progression, hints, or moti-
vational feedback [Corbett and Anderson, 1994, Piech et al., 2015, Leyzberg et al., 2018, Gordon
et al., 2016]. However, these systems typically infer learner state from discrete task outcomes,
which may reflect transient performance rather than persistent ability and do not alone capture the
multidimensional structure of embodied skill [Kantak and Winstein, 2012, Soderstrom and Bjork,
2015]. More broadly, prior work leaves open how a pretrained, multidimensional representation
of a person influences an agent’s real-time actions, whether those influences constitute appropriate
adaptation, and how errors in the representation affect the person inside the interaction loop.
We address this gap with a hierarchical coaching policy conditioned on a frozen skill representation
pretrained independently of the coaching task [Schrum et al., 2026a]. The policy combines this
persistent representation with local driving context to decide whether to intervene and which aspect
of behavior to address.
First, under naturally occurring inputs, we test both predictive utility—whether conditioning on the
complete skill representation improves held-out coaching decisions relative to a context-only no-skill
policy and a scalar performance baseline—and observational alignment—whether the resulting policy
reproduces skill-dependent patterns observed in human coaching. Second, we test representational
control: whether changing the representation while holding the recipient and driving context fixed
changes the policy’s decisions. This distinction is necessary because skill covaries with driving
behavior. A policy may reproduce a skill-dependent relationship from observable context even if
changing the supplied representation has no effect. Conversely, a representation may exert substantial
control over a decision even when the corresponding relationship is not apparent in observational
data. Third, we test closed-loop consequences: whether supplying an aligned, misaligned, or absent
skill representation changes the coaching delivered and the response of the person receiving it.
Our offline results show that the representation influences policy decisions selectively. Skill condition-
ing improves participant-level coaching-rate calibration and instruction-category prediction, but adds
little to moment-level onset discrimination. Holding driving context fixed, embedding substitutions
change coaching frequency and some instruction categories while leaving others largely unchanged.
We further examine actionability in a 36-participant within-subject study comparing matched, mis-
matched, and no-skill coaching. Together, these conditions test the effect of representational alignment
under a fixed policy and the value of an aligned representation relative to context-only coaching.
We trace their effects through delivered coaching, perceived calibration, compliance, and driving
performance. Matched coaching improved perceived calibration, above-chance compliance, and
end-of-block lap-time improvement relative to mismatched coaching; relative to no-skill coaching,
only the perceived-calibration advantage was statistically reliable.


2   Related Work

Learner modeling and adaptive tutoring. Intelligent tutoring systems summarize interaction
histories in learner models—from Bayesian Knowledge Tracing [Corbett and Anderson, 1994] to


                                                    2

neural representations of response sequences [Piech et al., 2015]—to guide problem selection, hints,
and feedback, with substantial learning gains [VanLehn, 2011, Kulik and Fletcher, 2016]. These
models largely target discrete academic exercises; our setting requires multidimensional motor skill
inferred from continuous behavior for second-by-second action selection.

Personalization in human–robot interaction. Personalized HRI systems model user preferences,
capabilities, affect, and interaction styles [Rossi et al., 2017]. Robot tutors have adapted instruction to
learning differences and proficiency [Leyzberg et al., 2014, 2018, Gordon et al., 2016], while MIND
MELD uses a personalized embedding of demonstrator suboptimality to transform human feedback
during robot learning [Schrum et al., 2022]. These works establish the value of personalization but
primarily adapt curriculum, social behavior, task strategy, or learning signals; we instead condition
the timing and semantic content of real-time actions on a pretrained representation of embodied skill.

Feedback and coaching for motor learning. Effective motor instruction depends on learner ability
and task demands [Guadagnoli and Lee, 2004], and feedback frequency, modality, content, and
attentional focus all shape learning [Sigrist et al., 2013, Wulf, 2013]. Computational coaches predict
driving instructions from vehicle behavior and local context [Gopinath et al., 2025], and instructors
vary coaching frequency and content with driver skill [Schrum et al., 2026b]. Building on a pretrained
driving-skill representation [Schrum et al., 2026a], we ask whether it can condition real-time actions
and whether manipulating its alignment changes agent behavior and participant response.

Pretrained representations for acting agents. Frozen pretrained representations are widely reused
for downstream control [Nair et al., 2022, Parisi et al., 2022, Ma et al., 2023], but are typically
evaluated through aggregate task success, which does not identify which decisions they drive [Hansen
et al., 2023]. Probing work shows that decodable information need not be used [Hewitt and Liang,
2019], so reliance is established by intervening on the representation [Elazar et al., 2021, Geiger et al.,
2021]; we apply this distinction to a pretrained representation of a person, where the represented
individual is also the recipient of the resulting actions.


3     From Pretrained Skill Representations to Coaching Actions

Professional instructors vary both coaching frequency and content with learner skill [Schrum et al.,
2026b], providing an empirical target for a skill-conditioned policy. However, reproducing this
relationship on held-out data does not establish that the policy uses the skill representation, because
driving context also varies with skill. We therefore develop a hierarchical policy that combines a
frozen, pretrained skill embedding with local driving context and evaluate both whether it recovers
skill-dependent coaching patterns and whether intervening on the embedding changes its actions.

3.1   Pretrained Learner Representation

We build on Skill Abstraction with Interpretable Latents (SAIL) [Schrum et al., 2026a], a pretrained
representation of persistent driver skill introduced in prior work. SAIL was pretrained on 1,545
simulator laps from 95 drivers spanning novice to expert, without access to instructor speech or
coaching labels. It represents each driver with a five-dimensional embedding zs whose components
correspond to subskill of driving (vehicle handling, gaze control, know-how, control inputs, and
physical ability), each supervised using behaviorally grounded metrics developed with expert coaches.
Prior validation found high test–retest stability and strong agreement between the derived skill
coordinate and ratings from a professional coach (ρ = .81, p < .001).
For a driver unseen during SAIL training, the embedding is obtained by optimizing it against the
SAIL objective with all model weights Θ⋆SAIL frozen:
                                zs = arg min5 LSAIL (τ s ; z, Θ⋆SAIL ) ,                               (1)
                                           z∈R

where τ s is the driver’s four most recent laps. During coaching-policy training, described in Sec. 3.2
zs is treated as a fixed input: coaching-loss gradients update only the coaching policy, not zs or the
SAIL parameters, Θ⋆SAIL . The policy must therefore learn to act on the pretrained representation
rather than reshape it to predict coaching labels.


                                                    3

Figure 1: Overview of the skill-conditioned hierarchical coaching policy. The skill representation zs
is obtained by optimizing Eq. 1 against the frozen SAIL model Θ⋆SAIL . Skill enters through three
learned pathways (purple): btime , a gated residual, and bcat ; the modifier stage is not skill-conditioned.
The dashed donor input marks where zs is swapped (§3, §6).


Scalar skill coordinate. Several analyses require a scalar ordering of embeddings along a novice–
expert axis. Following Schrum et al. [2026a], we compute reference centroids µN and µE from
novice and expert embeddings and project onto the direction between them:
                                                    (zs − µN )⊤ (µE − µN )
                                  p(zs ) = 100 ·                           .                               (2)
                                                         ∥µE − µN ∥22
The novice and expert centroids map to 0 and 100 respectively, although drivers beyond these
reference points may receive values outside this range. We use p(zs ) only to order embeddings and
summarize relationships; the coaching policy always receives the complete representation zs .

3.2   Hierarchical Coaching Policy

We use the pretrained skill representation to condition a real-time coaching policy that combines
persistent information about the driver with their moment-to-moment driving context. The policy is
hierarchical because producing an instruction requires three distinct decisions: whether to intervene,
what action to recommend, and how that action should be performed. This decomposition also lets us
identify which aspects of coaching are influenced by the skill representation.
At each timestep t, the policy selects a structured coaching action at = (yt , ct , mt ) through three
sequential decisions:

      1. Timing yt : whether to initiate an instruction;
      2. Category ct : what action the driver should take; and
      3. Modifier mt : how that action should be performed.

Categories and modifiers are predicted only when yt = 1. We factorize the policy as
              p(at | ht , zs , ∆t ) = p(yt | ht , zs , ∆t ) p(ct | yt , ht , zs ) p(mt | ct , yt , ht ),   (3)


Here ht encodes the local driving context from the preceding three-second observation window
xt−3:t , and ∆t is the elapsed time since the previous instruction onset. Trajectories are segmented
into three-second windows at 2 Hz. Skill enters the policy through three separate learned pathways—a
timing prior, a gated residual, and a category prior—and conditions timing and category but not the
modifier, following our findings that conditioning skill did not improve the modifier’s predictions.
Figure 1 summarizes the architecture.

Driving context. The context encoder receives the preceding three seconds of vehicle state and
control history together with the local track geometry. Following prior work [Gopinath et al., 2025],
separate trajectory and map encoders produce representations that are fused with a learned track
embedding to give ht = fcontext (xt−3:t , Mt , etrack ). This representation describes the driver’s
immediate behavior and local driving situation. It is shared by all three policy stages, while zs
supplies persistent skill information that is only partially recoverable from the three-second window.


                                                          4

Instruction timing. The timing stage predicts whether an instruction should begin within the
subsequent one-second window. We model skill as a prior on instruction likelihood:
                   ℓtime
                    t    = ftime (ht , ∆t ) + btime (zs ),     p(yt = 1) = σ(ℓtime
                                                                              t    ).                  (4)
The context term determines whether the current situation warrants intervention, while the skill-
dependent bias calibrates the policy’s overall tendency to intervene for a particular driver. We
additionally supervise the skill pathway with the driver’s observed instruction rate ωs (instructions per
minute): a linear head frate maps btime (zs ) to a predicted rate ω̂s , trained with Lrate = MSE(ω̂s , ωs )
and used only during training. This prevents the skill pathway from acting as an unconstrained
auxiliary feature and explicitly aligns it with a persistent property of human coaching: how much
instruction a learner receives.

Instruction category. When yt = 1, the category stage predicts one of six coaching actions:
move left, move right, throttle on/stay, throttle off, brake on, or brake off. Of several conditioning
mechanisms we explored, a gated residual combined with a category prior performed best. The gate
controls how strongly the skill representation modifies the current driving context,
                       gt = σ(fgate ([ht ; zs ])) ,     ˜︁ t = ht + gt ⊙ ϕ(zs ),
                                                        h                                           (5)
where ϕ projects the skill embedding into the context-representation space. The residual form
preserves the context-only representation while allowing skill to change how the same driving
situation is interpreted, and the gate lets this influence vary across situations rather than requiring
skill to affect every decision equally. A skill-prior head additionally biases the category logits,
                       ℓcat = fcat (h
                       t
                                    ˜︁ t ) + bcat (zs ),  p(ct ) = softmax(ℓcat ),
                                                                               t                     (6)
so that the gated residual captures context-specific interactions between skill and behavior while the
prior captures persistent differences in which kinds of guidance suit a learner.

Instruction modifier. The deployed system additionally selects a category-specific modifier (e.g.,
brake a little versus brake fully) conditioned on ct and ht . We evaluated conditioning this stage on zs ,
but found that skill conditioning did not improve modifier prediction. We thus use the context-only
modifier model and exclude modifiers from the representation-actionability analyses below.

Counterfactual skill sweep. To measure how much of the policy’s behavior is attributable to zs
rather than to context that covaries with it, we vary the supplied embedding directly. For each held-out
window from driver s, we hold the trajectory, map, track embedding, and ∆t fixed while replacing zs
with donor embeddings zd spanning the observed range of the scalar skill coordinate p(zd ) defined
in Eq. 2. We summarize the sweep using the slope of each predicted quantity against p(zd ), reported
per 10-point increase. Because only the supplied embedding varies, systematic changes reveal the
policy’s dependence on the representation rather than on correlated features of the driving context.
Donor substitution may produce context–representation combinations that do not occur naturally, so
the sweep probes policy sensitivity to the representation rather than predicting deployed behavior.

4   Coaching Data and Training Setup
The policy is trained on two existing corpora of high-performance driving instruction [Schrum et al.,
2026b, Sumner et al., 2026], collected in a static CARLA-based simulator with the same professional
coach and synchronized telemetry, control inputs, and speech. They contribute 25 participants across
four Thunderhill configurations and 15 on one, totaling 40 participants, 647 coached laps, and 10,985
utterances. Utterances were transcribed, onset-aligned, and labeled with the six instruction categories
(Sec. 3.2) and category-specific modifiers. Skill embeddings used each participant’s four most recent
laps, matching deployment. All offline results use 15-fold participant-held-out cross-validation.
Training and deployment share the same simulator and vehicle model, so the policy retains its
observation and action spaces in the human study (Sec. 6).

5   From Observational Alignment to Representational Control
We evaluate the first two levels of actionability for the policy’s skill-conditioned timing and category
decisions. At the first level, the policy receives each held-out participant’s representation alongside


                                                     5

Table 1: Skill-dependent changes in coaching amount and composition per 10 skill-percentile points.
Rate effects are expressed in instructions/min and composition effects in percentage points.
                                        Human             Held-out policy     Intervention
               Outcome           Between      Within    Between     Within      Swap zs
               Instruction amount (instructions/min)
               Instruction rate −1.61∗∗∗       −0.04     −0.87∗  +0.18         −0.39∗∗∗
               Instruction composition (percentage points)
               Move right       −1.42∗∗ −1.27∗∗∗ −1.66∗∗ −1.27∗∗∗              −0.93∗∗∗
               Move left          −0.41       −0.79∗∗     −0.62  −0.34         −0.41∗∗
               Throttle on/stay   +0.38        +0.44      +0.73  +0.25         +1.70∗∗∗
               Throttle off       +0.61      +1.14∗∗∗ +0.69     +0.94∗∗         +0.01
               Brake on           +0.44       +0.37∗∗     +0.63  +0.33          −0.28
               Brake off          +0.40        +0.12      +0.23  +0.10          −0.08




their natural driving context: predictive utility compares held-out performance against no-skill and
previous-lap-time baselines, and observational alignment tests whether predictions reproduce skill-
dependent patterns in human coaching. Because skill and driving behavior co-occur in these analyses,
neither establishes that the policy’s decisions depend on zs .
At the second level, we test representational control by replacing each recipient’s representation
with donor embeddings spanning the observed skill range while holding the recipient and driving
context fixed. Systematic changes under these substitutions identify decisions controlled by zs ,
distinguishing patterns the policy reproduces under natural inputs from adaptations it produces
through the pretrained representation.
We compare the skill-conditioned model against two baselines with progressively less learner in-
formation. For instruction-category prediction, the previous-lap-time baseline replaces zs with the
driver’s previous lap time, ℓs,t−1 , testing whether the multidimensional representation adds value
beyond a scalar measure of recent performance. The no-skill baseline removes zs entirely, testing
whether any persistent learner representation adds value beyond immediate driving context.


Instruction timing: predictive utility and observational alignment. During model development,
we first tested whether conditioning the context-dependent timing predictor directly on zs improved
moment-level instruction-onset discrimination. It provided little benefit over the no-skill baseline
(ROC-AUC = .729 vs. = .723). We therefore do not use skill to change how the final timing model
ranks individual driving contexts. Instead, zs supplies a participant-level additive prior that calibrates
the overall propensity to intervene. Observed instruction rate and the skill-conditioned model both
decreased with skill (r = −.29 and r = −.33), whereas the no-skill baseline was nearly invariant
(r = −.05) and regressed toward the population mean. The skill-conditioned model consequently
reduced per-participant absolute rate error from 4.89 instructions/min for the no-skill baseline to 2.66
instructions/min (p < .001).
Table 1 separates between- and within-participant relationships. Across the complete annotated
coaching corpus, human instruction rate decreased between participants by 1.61 instructions/min
per 10 skill-percentile points, whereas the within-participant relationship was near zero (−0.04).
The held-out timing policy exhibited the same negative between-participant relationship (−0.87),
but no reliable within-participant relationship (+0.18). Thus, the representation primarily calibrates
differences in coaching amount across learners rather than trial-to-trial fluctuations within a learner.


Instruction timing: representational control. Substituting donor embeddings while holding ht ,
∆t , and all other inputs fixed caused predicted instruction rate to decrease by 0.39 instructions/min
per 10-point increase in donor skill percentile. This matches the negative direction of the human and
held-out between-participant relationships. Because only zs varies across donors, the intervention
isolates a representation-mediated change in the policy’s propensity to coach rather than a relationship
inherited from skill-correlated driving behavior.


                                                    6

Together, these results reveal complementary roles for immediate context and persistent skill. Local
driving context largely determines whether a specific moment calls for instruction, whereas the skill
representation calibrates the policy’s overall tendency to intervene across moments and learners.

Instruction category: predictive utility and observational alignment. Skill conditioning im-
proved prediction of which instruction should be given. Across 15 participant-held-out folds, weighted
F1 was highest for the skill-conditioned policy (M = .594, SEM = .014), followed by the previous-
lap-time baseline (M = .570, p = .010 relative to the skill-conditioned policy) and the no-skill
baseline (M = .538, p < .001). The skill-conditioned policy outperformed the no-skill baseline in
all 15 folds and the previous-lap-time baseline in 11 of 15. The previous-lap-time baseline recovered
.032 of the .056 gap between the skill-conditioned policy and the no-skill baseline (57%), leaving
an additional .024 weighted F1 associated with the multidimensional representation. Thus, a scalar
performance proxy captures some learner-dependent variation but not all information provided by zs .
The held-out predictions also reproduced the overall skill-dependent composition of human coaching
(Table 1). We estimate composition effects at two levels: between participants, relating each driver’s
mean skill to their mean instruction mix, and within participants, relating trial-level deviations in
skill to deviations in composition. Human coaching shifts from lateral-position guidance toward
longitudinal control as skill increases, most clearly within participants: move right decreases by 1.27
percentage points, move left by 0.79, and throttle off increases by 1.14 per 10 skill-percentile points.
The held-out policy closely tracks the complete human effect profile at both levels (r = .98 between
and r = .97 within), although not every category-specific effect is individually reliable.

Instruction category: representational control. Fixed-context substitutions reveal that observa-
tional alignment and representational control do not always coincide. Lateral guidance aligns across
analyses: higher-skill donors reduce move right by 0.93 percentage points and move left by 0.41 per
10 skill-percentile points, consistent with the negative human and held-out policy relationships.
Throttle off illustrates alignment without representational control. It shows strong human within-
participant and held-out policy relationships (+1.14 and +0.94 percentage points), yet remains
unchanged under representation substitution (+0.01, n.s.). Its predicted skill dependence therefore
arises primarily from driving-context inputs that covary with skill, rather than from zs .
Conversely, the predicted share of throttle on/stay increases under substitution (+1.70, p < .001)
despite exhibiting no reliable human or held-out observational relationship. This effect should
be interpreted cautiously: because category probabilities are compositional, it may partly reflect
probability mass redistributed from the lateral-guidance categories as their predicted shares decrease.
It nevertheless shows that changing zs alters the policy’s category distribution, but not that this
particular change constitutes human-aligned adaptation.
Together, these results show why observational alignment and representational control must be
evaluated separately. A policy can reproduce a human skill-dependent pattern through context
without using the representation to produce it, while representation interventions can also expose
sensitivities that lack corresponding evidence in human coaching.

6     What Misalignment Costs
The offline evaluation establishes that the pretrained representation can influence the coaching
policy’s actions. We next examine the closed-loop consequences of this influence for the person
being represented. In a 36-participant within-subject study, we compare coaching generated using a
matched, a deliberately mismatched, and no skill representation. This design distinguishes the value
of conditioning on an accurate representation from the cost of conditioning on an inaccurate one. We
evaluate how these conditions affect participants’ perceptions, compliance, and driving performance.

6.1   Study Design and Procedure

We recruited 36 participants (28 male, 8 female; ages 20–50) for an IRB-approved within-subject
driving-simulator study.
Participants experienced three counterbalanced conditions: Matched, using their inferred skill
representation; Mismatched, using the training-set embedding farthest (Euclidean) from their inferred


                                                   7

Figure 2: Effects of matched, mismatched, and no-skill conditioning. (a) Above-chance compliance.
(b) Lap-time improvement from baseline to the last coached lap. (c) Perceived skill calibration.

representation; and No skill, using no learner-specific representation. Matched and Mismatched used
identical policy parameters and differed only in the representation supplied at inference, treating
representation accuracy itself as the intervention. No skill used a separately trained context-only
policy with the same architecture minus the three skill pathways, differing from the other conditions in
parameters as well as inputs. No-skill therefore does not isolate the effect of removing the embedding
from an otherwise fixed policy, which we leave to future work.
Participants drove in a static CARLA-based simulator using a physical cockpit with a steering wheel
and pedals. The simulator used the same vehicle model and observation space as the simulator
coaching dataset used to train the policy. Policy-generated verbal instructions were synthesized and
delivered through a headset.
Before the conditions, participants completed a questionnaire, two practice laps, and two uncoached
laps to initialize their skill representation. Each condition comprised eight coached laps. After each
lap, the frozen encoder updated the representation using the four most recent laps, or all available laps
if fewer than four had been completed. In the Mismatched condition, we reselected the training-set
embedding farthest from the updated representation in Euclidean distance for use on the next lap.
After each block, participants completed a post-condition questionnaire and two uncoached laps that
initialized the next block’s skill estimate.

6.2   Measures and Analysis

All condition comparisons were paired within participant. We tested the planned directional contrasts
Matched > Mismatched and Matched > No skill using one-sided Wilcoxon signed-rank tests, with
Holm correction across the two contrasts within each outcome.

Perceived skill calibration. Our subjective outcome was a four-item, seven-point agreement scale
measuring whether participants perceived the coaching as appropriate for their skill level. After
reverse-coding the negatively worded item, responses were averaged, with higher scores indicating
greater perceived skill calibration.

Behavioral compliance. We measure whether participants changed the relevant vehicle control in
the instructed direction following instruction onset. Because the action may occur coincidentally, we
estimate chance compliance by moving each instruction to 20 random times within the same lap and
applying the same scoring rule. Above-chance compliance is Cexcess = Cobserved − Cpermuted .

Driving performance. We measure lap-time improvement from the mean of the two uncoached
pre-condition baseline laps to the last coached lap. Improvement is calculated as baseline minus
coached lap time, so positive values indicate faster driving.

6.3   Study Results

Figure 2 summarizes the three outcomes through which we evaluate the downstream consequences of
representation alignment: behavioral response, driving improvement, and perceived skill calibration.

Alignment increased above-chance compliance relative to mismatch. Compliance exceeded the
within-lap permutation baseline in all three conditions. Mean above-chance compliance was 0.113


                                                   8

under Matched coaching, 0.088 under Mismatched coaching, and 0.100 under No-skill coaching.
Matched produced greater above-chance compliance than Mismatched (∆ = .026, one-sided p =
.005) and directionally greater compliance than No skill (∆ = .014), although the latter difference
was not significant (p = .194).

Alignment increased lap-time improvement relative to mismatch. Participants’ last coached lap
was 2.17 s faster than baseline under Matched coaching, 1.31 s faster under Mismatched coaching,
and 1.34 s faster under No-skill coaching. Matched produced greater lap-time improvement than
Mismatched (∆ = .86 s, one-sided p = .024) and directionally greater improvement than No skill
(∆ = .83 s), although the latter difference was not reliable (p = .314).

Participants perceived whether the representation was aligned. Participants rated Matched
coaching as better calibrated to their skill than both Mismatched coaching (M = 4.13 vs. 3.56;
∆ = .57, one-sided p = .024) and No-skill coaching (M = 4.13 vs. 3.49; ∆ = .65, p = .024).
Mismatched and No-skill coaching received similar ratings. Unlike compliance and lap-time improve-
ment, perceived calibration therefore distinguished coaching informed by an accurate representation
from both an inaccurate representation and no representation.
Together, these results show that representation alignment propagated beyond the policy’s internal
decisions. Relative to an inaccurate representation, the matched representation increased compliance,
improved end-of-block lap time, and produced coaching that participants perceived as better calibrated.
Relative to no representation, matched coaching was also directionally better on all three outcomes,
but only the difference in perceived calibration was statistically reliable.

7   Discussion and Limitations
Our results show that actionability of a pretrained human representation cannot be established by
predictive accuracy alone. Predictive utility, observational alignment, and representational control
captured different properties of the coaching policy. Some skill-dependent patterns were reproduced
from driving context without being mediated by the representation, whereas embedding substitutions
exposed sensitivities not evident in naturally occurring predictions. A policy can therefore appear
appropriately personalized without using the representation to produce that adaptation, and can use a
representation in ways not demonstrably aligned with human behavior. Evaluating pretrained human
representations downstream requires both observational and interventional evidence.
The human study shows why this distinction matters. Relative to a deliberately mismatched repre-
sentation, an aligned one improved compliance, end-of-block lap-time improvement, and perceived
calibration, demonstrating that representational errors propagate through an agent’s actions to the
person receiving them. The No-skill comparison was more limited: only perceived calibration
reliably favored Matched coaching. Conditioning on a representation is thus not uniformly better
than immediate context alone; its value depends on its accuracy, suggesting agents should estimate
representation uncertainty and reduce or withhold its influence when alignment is doubtful.

Limitations. These findings are limited to one driving simulator, vehicle, coaching policy, and
primary instructor. Our timing evaluation does not weight missed instructions by urgency. Moreover,
the modifier stage was context-only, so the present representation-actionability analysis does not test
whether skill changes the intensity of a recommended action. The deliberately distant Mismatched
embeddings provide a clear intervention but may exceed naturally occurring estimation errors. The
36-participant study measured short-term responses over eight coached laps and cannot establish
retention or transfer, and the compliance window was selected from the observed data. Future work
should test naturally occurring degrees of misalignment, preregister response measures, and evaluate
whether these effects generalize across instructors, domains, and longer-term interaction.

8   Conclusion
Pretrained human representations become actionable when they influence an agent’s decisions, but
their value depends on whether that influence is aligned with the person receiving those decisions.
Evaluating them therefore requires tracing representations through policy actions and into their
consequences for people, not only measuring what the representations encode or predict.


                                                  9

Acknowledgments and Disclosure of Funding
This work was funded by Toyota Research Institute. The authors declare no other competing interests.

References
Albert T. Corbett and John R. Anderson. Knowledge tracing: Modeling the acquisition of procedural
  knowledge. User Modeling and User-Adapted Interaction, 4(4):253–278, 1994. doi: 10.1007/
  BF01099821.
Yanai Elazar, Shauli Ravfogel, Alon Jacovi, and Yoav Goldberg. Amnesic probing: Behavioral
  explanation with amnesic counterfactuals. Transactions of the Association for Computational
  Linguistics, 9:160–175, 2021.
Atticus Geiger, Hanson Lu, Thomas Icard, and Christopher Potts. Causal abstractions of neural
  networks. Advances in Neural Information Processing Systems, 34, 2021.
Deepak Gopinath, Xiongyi Cui, Jonathan DeCastro, Emily Sumner, Jean Costa, Hiroshi Yasuda,
  Allison Morgan, Laporsha Dees, Sheryl Chau, John Leonard, Tiffany Chen, Guy Rosman, and
  Avinash Balachandran. Computational teaching for driving via multi-task imitation learning. In
  Proceedings of the IEEE International Conference on Robotics and Automation (ICRA), pages
  7019–7027, 2025. doi: 10.1109/ICRA55743.2025.11127621.
Goren Gordon, Samuel Spaulding, Jacqueline Kory Westlund, Jin Joo Lee, Luke Plummer, Marayna
  Martinez, Madhurima Das, and Cynthia Breazeal. Affective personalization of a social robot
  tutor for children’s second language skills. In Proceedings of the AAAI Conference on Artificial
  Intelligence, volume 30, 2016. doi: 10.1609/aaai.v30i1.9914.
Mark A. Guadagnoli and Timothy D. Lee. Challenge point: A framework for conceptualizing the
 effects of various practice conditions in motor learning. Journal of Motor Behavior, 36(2):212–224,
 2004. doi: 10.3200/JMBR.36.2.212-224.
Nicklas Hansen, Zhecheng Yuan, Yanjie Ze, Tongzhou Mu, Aravind Rajeswaran, Hao Su, Huazhe Xu,
  and Xiaolong Wang. On pre-training for visuo-motor control: Revisiting a learning-from-scratch
  baseline. In International Conference on Machine Learning (ICML), 2023.
John Hewitt and Percy Liang. Designing and interpreting probes with control tasks. In Proceedings
  of EMNLP-IJCNLP, 2019.
Seppo E Iso-Ahola. A theory of the skill-performance relationship. Frontiers in Psychology, 15:
  1296014, 2024.
Shailesh S. Kantak and Carolee J. Winstein. Learning–performance distinction and memory processes
  for motor skills: A focused review and perspective. Behavioural Brain Research, 228(1):219–231,
  2012. doi: 10.1016/j.bbr.2011.11.028.
James A. Kulik and J. D. Fletcher. Effectiveness of intelligent tutoring systems: A meta-analytic
  review. Review of Educational Research, 86(1):42–78, 2016. doi: 10.3102/0034654315581420.
Daniel Leyzberg, Samuel Spaulding, and Brian Scassellati. Personalizing robot tutors to individuals’
  learning differences. In Proceedings of the 2014 ACM/IEEE International Conference on Human-
  Robot Interaction, pages 423–430, 2014. doi: 10.1145/2559636.2559671.
Daniel Leyzberg, Aditi Ramachandran, and Brian Scassellati. The effect of personalization in
  longer-term robot tutoring. ACM Transactions on Human-Robot Interaction, 7(3):1–19, 2018. doi:
 10.1145/3283453.
Yecheng Jason Ma, Shagun Sodhani, Dinesh Jayaraman, Osbert Bastani, Vikash Kumar, and Amy
  Zhang. VIP: Towards universal visual reward and representation via value-implicit pre-training. In
  International Conference on Learning Representations (ICLR), 2023.
Suraj Nair, Aravind Rajeswaran, Vikash Kumar, Chelsea Finn, and Abhinav Gupta. R3M: A universal
  visual representation for robot manipulation. In Conference on Robot Learning (CoRL), 2022.


                                                10

Simone Parisi, Aravind Rajeswaran, Senthil Purushwalkam, and Abhinav Gupta. The unsurprising
  effectiveness of pre-trained vision models for control. In International Conference on Machine
  Learning (ICML), 2022.
Chris Piech, Jonathan Bassen, Jonathan Huang, Surya Ganguli, Mehran Sahami, Leonidas J. Guibas,
  and Jascha Sohl-Dickstein. Deep knowledge tracing. In Advances in Neural Information Processing
  Systems, volume 28, 2015.
Silvia Rossi, François Ferland, and Adriana Tapus. User profiling and behavioral adaptation for HRI:
   A survey. Pattern Recognition Letters, 99:3–12, 2017. doi: 10.1016/j.patrec.2017.06.002.
Mariah Schrum, Deepak Gopinath, Srijan Srivatsa, Guy Rosman, and Tiffany L. Chen. Disentangled
 skill representations for predictive human modeling, 2026a. URL https://arxiv.org/abs/
 2608.23776.
Mariah L. Schrum, Erin Hedlund-Botti, Nina Moorman, and Matthew C. Gombolay. MIND
 MELD: Personalized meta-learning for robot-centric imitation learning. In 2022 17th ACM/IEEE
 International Conference on Human-Robot Interaction (HRI), pages 157–165, 2022. doi:
 10.1109/HRI53351.2022.9889616.
Mariah Lynn Schrum, Srijan Srivatsa, Laporsha Dees, Evelyn Dixon, Patricio Reyes Gomez,
 Deepak E. Gopinath, Emily Sarah Sumner, Guy Rosman, and Tiffany L. Chen. Skill modu-
 lates coaching language in embodied motor learning. In Proceedings of the Extended Abstracts of
 the 2026 CHI Conference on Human Factors in Computing Systems, CHI EA ’26, pages 1–6, New
 York, NY, USA, 2026b. Association for Computing Machinery. doi: 10.1145/3772363.3799008.
 URL https://doi.org/10.1145/3772363.3799008.
Roland Sigrist, Georg Rauter, Robert Riener, and Peter Wolf. Augmented visual, auditory, haptic,
  and multimodal feedback in motor learning: A review. Psychonomic Bulletin & Review, 20(1):
  21–53, 2013. doi: 10.3758/s13423-012-0333-8.
Nicholas C. Soderstrom and Robert A. Bjork. Learning versus performance: An integrative review.
  Perspectives on Psychological Science, 10(2):176–199, 2015. doi: 10.1177/1745691615569000.
Emily Sumner, Deepak E. Gopinath, Laporsha Dees, Patricio Reyes Gomez, Xiongyi Cui, Andrew
 Silva, Jean Costa, Allison Morgan, Mariah Schrum, Tiffany L. Chen, Avinash Balachandran, and
 Guy Rosman. SimCoachCorpus: A naturalistic dataset with language and trajectories for embodied
 teaching. In Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and
 Data Mining V.2, 2026. doi: 10.1145/3770855.3817517.
Kurt VanLehn. The relative effectiveness of human tutoring, intelligent tutoring systems, and other
  tutoring systems. Educational Psychologist, 46(4):197–221, 2011. doi: 10.1080/00461520.2011.
  611369.
Gabriele Wulf. Attentional focus and motor learning: A review of 15 years. International Review of
  Sport and Exercise Psychology, 6(1):77–104, 2013. doi: 10.1080/1750984X.2012.723728.




                                                11
