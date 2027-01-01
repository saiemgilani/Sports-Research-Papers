<!-- source: library/preprints/arXiv/2026/2026 - Disentangled Skill Representations for Predictive Human Modeling - Schrum et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.23776 -->
<!-- authors: Mariah Schrum; Deepak Gopinath; Srijan Srivatsa; Guy Rosman; Tiffany Chen -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Disentangled Skill Representations for Predictive Human Modeling

                                                     Disentangled Skill Representations for Predictive Human Modeling

                                                      Mariah Schrum, Deepak Gopinath, Srijan Srivatsa, Guy Rosman, Tiffany Chen
                                                                                                  Toyota Research Institute
                                                                                                 Los Altos, California, USA




                                                                     Abstract                                    fatigue or risk-taking, whereas skill represents stable abil-
arXiv:2608.23776v2 [cs.LG] 21 Dec 2026




                                                                                                                 ities that generalize across contexts (Iso-Ahola 2024; Fitts
                                           Understanding human skill is important for AI systems that            and Posner 1967). Conflating the two can lead to inaccurate
                                           collaborate with, coach, or assist people. Unlike typical latent      assessment and inappropriate interventions.
                                           variable estimation problems which rely on single observa-
                                                                                                                    We propose that an effective skill representation should
                                           tions, skill is a persistent, compositional, and behaviorally
                                           grounded construct that must be inferred from patterns over           satisfy three desiderata:
                                           time. We introduce Skill Abstraction with Interpretable La-              (1) Construct Validity (Messick 1995): representations
                                           tents (SAIL), a method for modeling human skill as an inter-          should remain stable across sessions and robust to trial-level
                                           pretable, multi-dimensional construct inferred from naturalis-        noise.
                                           tic behavior. Our approach produces a skill embedding that is            (2) Predictive Utility: representations should support ac-
                                           robust to transient performance fluctuations and learns a trans-      curate behavior prediction across in-domain contexts.
                                           ferable representation of human subskills. Furthermore, SAIL             (3) Interpretability: representations should decompose
                                           supports skill-informed behavior prediction that generalizes          into disentangled subskills that correspond to human-
                                           across a variety of in-domain contexts. We represent each in-
                                                                                                                 recognizable aspects of expertise.
                                           dividual with a persistent skill embedding that controls a blend
                                           between expert and novice bases and is trained using coun-               To satisfy these desiderata, we introduce Skill Abstraction
                                           terfactual subskill swaps for disentanglement. This design en-        with Interpretable Latents (SAIL), a computational frame-
                                           courages representations that are both robust to performance          work for representing human skill. Rather than learning an
                                           variation and structured for interpretability. We demonstrate         unconstrained latent embedding and hoping it reflects skill,
                                           across racing and baseball that SAIL achieves strong pre-             SAIL incorporates inductive biases inspired by theories of
                                           dictive performance and consistently improves behaviorally            skill acquisition: skill is persistent across observations, ex-
                                           grounded disentanglement over the evaluated baselines, while          pressed through behavior, progresses relative to expertise,
                                           also improving downstream AI coaching performance.                    and is composed of interpretable subskills.
                                                                                                                    Intuitively, we ask how an individual’s behavior differs
                                                                                                                 from characteristic novice and expert behaviors, rather than
                                                              1     Introduction                                 asking the representation to explain every observed trajectory
                                         AI systems that support, collaborate with, or coach humans              directly. This constrains the representation to encode struc-
                                         must reason about human skill to personalize instruction,               tured, skill-relevant variation instead of behavioral fluctua-
                                         anticipate behavior, and adapt assistance over time. Unlike             tions. To encourage interpretability, we supervise subskill-
                                         many latent variables in machine learning, human skill can-             specific latent slices with behaviorally grounded metrics and
                                         not be inferred from individual actions or outcomes. In-                introduce a counterfactual training procedure that encourages
                                         stead, it is a persistent, behaviorally grounded, and compo-            each latent slice to represent a distinct subskill. Importantly,
                                         sitional construct that must be inferred from patterns across           behavior prediction serves as a supervision signal for learn-
                                         repeated interactions while accounting for noise, variabil-             ing the representation rather than the primary objective.
                                         ity, and changing task conditions (Iso-Ahola 2024; Langley,                In this work we contribute the following:
                                         Cummings, and Shapiro 2004).                                            1. We formulate human skill modeling as a representation
                                            Human skill differs from many notions of “skill” used                    learning problem and identify construct validity, predic-
                                         in machine learning. In robotics and reinforcement learn-                   tive utility, and interpretability as key desiderata.
                                         ing, skill often refers to reusable action primitives or poli-          2. We propose SAIL, a participant-level skill representation
                                         cies for task execution (Lesort et al. 2018). In contrast, we               that combines participant embeddings, novice–expert ba-
                                         model human skill as a persistent, participant-level construct              sis blending, and counterfactual supervision to learn sta-
                                         composed of multiple interpretable subskills (Newell 1991;                  ble, predictive, and interpretable skill representations.
                                         Ericsson, Krampe, and Tesch-Römer 1993). We further dis-                3. We demonstrate across racing and baseball that SAIL
                                         tinguish skill from performance: performance reflects trial-                outperforms strong baselines and improves downstream
                                         specific outcomes influenced by situational factors such as                 instructor-feedback prediction by 10%.
                    2       Related Work                             {τ1 , . . . , τN } denote a set of trajectories, where each τi =
Human skill has been studied across education, sports sci-           {xti }Tt=1
                                                                             i
                                                                                  is a sequence of feature vectors xti ∈ RD executed in
ence, robotics, and human–AI interaction (Anderson 2014;             a task context c ∈ C (e.g., racetrack or batting condition). We
Ericsson, Krampe, and Tesch-Römer 1993). Unlike task per-            assume contexts ci are observed at both train and test time
formance, skill is a persistent, latent construct that must be       and that an individual’s skill is transferable across contexts,
inferred from behavior accumulated over time rather than in-         while its behavioral expression depends on c. Trajectories
dividual outcomes (Newell 1991; Schmidt et al. 2018). Tra-           may include multimodal features such as vehicle telemetry,
ditional measures such as completion time or accuracy (Fitts         gaze, or body kinematics.
and Posner 1967) are highly context dependent and often re-             Our goal is to infer an individual-specific skill embedding
flect transient performance rather than underlying skill. Psy-       zs ∈ Rd that is stable across trajectories and transferable
chometric approaches, including Item Response Theory and             across in-domain contexts (task instances drawn from the
Bayesian Knowledge Tracing, estimate related latent con-             same domain). We distinguish skill, a persistent construct,
structs (Embretson and Reise 2013; Corbett and Anderson              from performance (Iso-Ahola 2024), which reflects trial-
1994; Piech et al. 2015), but are designed for discrete re-          specific outcomes and is sensitive to situational factors. We
sponses rather than continuous behavioral trajectories.              represent skill as compositional in which zs decomposes into
                                                                                                          (k)
   Trajectory-based approaches, including clustering and in-         interpretable subcomponents zs corresponding to distinct
verse reinforcement learning, infer latent structure from            subskills, consistent with motor learning theories that de-
demonstrations (Ziebart et al. 2008; Abbeel and Ng 2004).            scribe skill as arising from multiple interacting components
Likewise, work in robot teaching and reinforcement learning          (Newell 1991; Anderson 1982).
often represents "skills" as reusable action primitives or con-         To connect subskills with behavior, we use skill metrics
trol policies (Argall et al. 2009; Cakmak and Thomaz 2012;           m ∈ M. Skill metrics provide noisy behavioral proxies.
Hausman et al. 2018; Petangoda et al. 2019; Dave and Rueck-          These metrics are derived from trajectories, expert anno-
ert 2025). While effective for policy learning, these methods        tations, or auxiliary tasks. Multiple metrics may map to
do not model skill as a persistent, interpretable construct that     the same subskill and they provide supervision for learn-
generalizes across repeated observations.                            ing structured representations of zs (described in Sec 3.3).
   Representation learning methods, including autoencoders,          Our approach is detailed in Alg. 1 and described below.
variational autoencoders, and contrastive learning, have
been widely used to encode human behavior (Kingma and                3.1   Participant-Specific Skill Embedding
Welling 2013; van den Oord, Li, and Vinyals 2018; Zhang
                                                                     Human skill is a persistent characteristic of an individual
et al. 2019). More recently, participant-level representations
                                                                     rather than a single behavioral observation. Inferring skill
have been explored to model persistent latent characteris-
                                                                     independently from each trajectory therefore conflates stable
tics across repeated interactions, supporting personalization,
                                                                     ability with trial-specific factors such as fatigue, measure-
adaptive human–AI interaction, and human behavior mod-
                                                                     ment noise, environmental variation, and strategy. Moreover,
eling (Jacques et al. 2019; Gopinath, Jain, and Argall 2017;
                                                                     trajectory-level embeddings are not inherently tied to the in-
DeCastro et al. 2024; Jeon, Losey, and Sadigh 2020; Schrum,
                                                                     dividual who produced them.
Hedlund-Botti, and Gombolay 2023). Disentangled repre-
sentation learning further seeks to recover interpretable la-           To model persistence, SAIL assigns each training par-
tent factors (Higgins et al. 2017; Chen et al. 2016; Kim and         ticipant a learnable skill embedding zs ∈ Rd , optimized
Mnih 2018), although purely unsupervised objectives do not           jointly with the model parameters (Alg. 1, Line 1). A single
guarantee semantic alignment or identifiability (Locatello           embedding is shared across all trajectories from the same
et al. 2019). While these methods demonstrate the value of           participant, pooling evidence across repeated observations
participant-specific representations and disentangled latent         to capture stable behavioral tendencies despite trial-to-trial
spaces, they generally optimize downstream prediction or             variability. This is conceptually similar to participant em-
personalization rather than explicitly modeling human skill          beddings used in recommender systems and speaker recog-
as a persistent, interpretable construct.                            nition (Koren, Bell, and Volinsky 2009; Snyder et al. 2018).
   Our work differs by modeling human skill as a persistent             However, persistence alone does not imply skill: a partic-
participant-level representation that is explicitly optimized        ipant embedding could simply summarize average behavior.
for construct validity, predictive utility, and interpretable sub-   In the following section, we introduce an additional induc-
skill decomposition. By combining participant-specific em-           tive bias by constraining behavior to be generated relative to
beddings, novice–expert basis blending, and counterfactual           canonical novice and expert behavior bases, encouraging zs
subskill supervision, SAIL learns representations that are           to encode expertise rather than arbitrary behavioral variation.
stable across repeated observations, predictive across con-             At test time, the model parameters (gϕ , qθ , and hψ ) are
texts, behaviorally interpretable, and useful for downstream         frozen, and only the participant embedding is optimized us-
personalization tasks.                                               ing the trajectory reconstruction loss.
                                                                        To prevent collapse of the embedding, we introduce an
                                                                     auxiliary network qθ that reconstructs zs from generated tra-
                        3    Approach                                jectories. This provides a variational lower bound on the
Problem Formulation: We aim to learn a latent repre-                 mutual information between zs and predicted behavior and
sentation of human skill from behavioral data. Let D =               encourages the embedding to encode information that is both
Figure 1: Overview of SAIL. Each participant is associated with a persistent skill embedding zs learned across multiple
behavioral observations. Rather than decoding trajectories directly, zs predicts behavior by blending canonical novice and
expert basis trajectories, encouraging the representation to capture stable skill-related variation instead of transient behavioral
fluctuations. The embedding is partitioned into subskill-specific slices that are supervised using behaviorally grounded skill
metrics and disentangled through counterfactual subskill swaps.


Algorithm 1: Training SAIL                                              measurement noise, environmental conditions, and idiosyn-
Require: Trajectories τi , contexts ci , subskill metrics mi            cratic execution. Consequently, the learned representation is
 1: Initialize participant embeddings zs,i ∼ N (0, 0.1)                 encouraged to memorize trajectories rather than isolate the
 2: for each training iteration do                                      latent factors responsible for expertise.
 3:    Sample batch of participants and trajectories                       Instead, we model behavior relative to canonical novice
 4:    Predict behavior τ̂zs via expert–novice blending (Sec. 3.2)      and expert behaviors. Rather than asking the embedding to
 5:    Decode predicted subskill metrics m̂ = hψ (τ̂zs )                generate a trajectory from scratch, we ask it to explain where
 6:    Compute total loss L = λtraj Ltraj + λmetric Lmetric + λMI LMI   an individual’s behavior lies relative to representative novice
 7:    if CF step (probability 1 − p) then                              and expert executions for the task context. This imposes an
                    (k)   (k)       (k)      (k)
 8:       Swap (zorig , morig ) ← (zdonor , mdonor )                    inductive bias: the embedding need only encode deviations
 9:       Reconstruct CF trajectory τ̃orig from z̃orig                  associated with expertise, while the basis trajectories explain
10:        Skip trajectory reconstruction loss; apply metric loss
                                                                        common behavioral structure shared across participants. As
          only for swapped subskill k
11:    end if                                                           a result, transient variation and stylistic differences are less
12:    Update model parameters and participant embeddings               likely to be absorbed into the skill representation.
       jointly via back-propagation                                        For each task context c (e.g., a racetrack or batting con-
13: end for                                                             dition), we define sets of canonical novice and expert basis
                                                                        trajectories,
                                                                                      (i)
                                                                         Bexp (c) = {Bexp (c)}M
                                                                                              i=1 ,
                                                                                                                       (i)
                                                                                                          Bnov (c) = {Bnov (c)}K
                                                                                                                               i=1 ,
behaviorally meaningful and recoverable from observed tra-
jectories (Kingma and Welling 2013; Chen et al. 2016).                  where each basis trajectory, B (i) ∈ RT ×D , represents a char-
                                                                        acteristic mode of behavior observed near the extremes of
3.2    Skill Representation via Novice–Expert Basis                     the skill distribution. The basis trajectories may be obtained
       Blending                                                         from demonstrations, learned jointly with the model, or gen-
A participant-specific embedding provides a persistent rep-             erated by an optimal controller. In our implementation, we
resentation of an individual, but persistence alone does not            define the expert basis using trajectories from the demonstra-
imply that the embedding represents skill. Without addi-                tor with the strongest domain-specific performance measure
tional inductive structure, the embedding may instead encode            and derive the novice basis by applying principal component
an individual’s average behavior, preferred driving style, or           analysis (PCA) to novice trajectories. The resulting novice
other participant-specific characteristics unrelated to exper-          bases capture the dominant modes of variation among in-
tise. The challenge is therefore to constrain the representation        experienced participants, while the expert basis provides a
so that it explains the stable behavioral variation associated          canonical target behavior.
with skill while remaining insensitive to transient perfor-                The participant embedding is mapped by gϕ to expert and
mance fluctuations.                                                     novice basis weights, wexp (zs , c) and wnov (zs , c), together
   A straightforward approach is to decode trajectories di-             with an interpolation coefficient α(zs , c) ∈ [0, 1]T ×D . The
rectly from the learned skill embedding. However, this re-              basis weights are constrained to the simplex so that the pre-
quires the embedding to account for every aspect of the ob-             dicted behavior is expressed as an element-wise convex in-
served behavior, including variability arising from fatigue,            terpolation of the expert and novice bases (Fig. 1):
                                                                            with domain experts. Skill metrics reflect a measurable be-
                                                                            havioral quantity that serves as a proxy for an underlying
                    ∑︂
   B̄• (zs , c) =        w•(j) (zs , c)B•(j) (c),   • ∈ {exp, nov},
                    j                                                 (1)   subskill (e.g., steering smoothness for control or gaze dis-
                                                                            persion for visual attention). These metrics provide weak yet
          τ̂zs = α ⊙ B̄exp (zs , c) + (1 − α) ⊙ B̄nov (zs , c).
                                                                            semantically meaningful supervision that anchors each sub-
   Although behavior is expressed as a blend of novice and                  skill dimension to interpretable aspects of human behavior.
expert bases, our formulation does not assume that skill lies                  To enforce CF consistency, we perform subskill swaps
on a single linear axis. Multiple novice bases capture diverse              between a randomly chosen pair of training examples: an
low-skill strategies (e.g., overcautious, inconsistent, or poorly           original sample (the one being modified) and a donor sample
timed behavior), while multiple expert bases can represent                  (the one borrowed from). For a subskill k, we replace the k-th
distinct high-skill styles. Furthermore, each subskill inde-                slice of the original embedding with that of the donor:
pendently modulates its own blending coefficients, enabling                               (k)      (k)       (ℓ)      (ℓ)
complex, nonlinear representations of skill.                                           z̃orig = zdonor , z̃orig = zorig ∀ℓ ̸= k,
   Unlike direct trajectory decoding, this formulation encour-              and apply the same operation to the associated skill metrics
ages the embedding to explain behavior in terms of deviations               to ensure supervision remains consistent:
from canonical novice and expert behaviors rather than mem-                              (k)      (k)         (ℓ)       (ℓ)
                                                                                       m̃orig = mdonor , m̃orig = morig ∀ℓ ̸= k.
orizing every trajectory detail. Behavior prediction serves as
a supervision signal that encourages the embedding to cap-                  In practice, we interleave CF and standard training. With
ture stable, skill-related structure while remaining predictive             probability p, a batch is trained using the regular reconstruc-
of behavior.                                                                tion and metric objectives, and with probability (1 − p), a
                                                                            batch is trained with CF swaps (Alg. 1, Lines 7–8). This pro-
3.3   Counterfactual Training for Subskill                                  cedure creates CF examples where the original zs retains all
      Disentanglement                                                       except one subskill slice which is borrowed from the donor.
                                                                            Doing so allows the model to learn how isolated subskills
Human skill is inherently compositional: coaches reason                     should influence predicted behavior and skill metrics.
about performance in terms of multiple interacting subskills                   This approach encourages reconstruction fidelity while
and design interventions that target individual deficiencies                also promoting disentanglement. Since no ground-truth tra-
(Ericsson, Krampe, and Tesch-Römer 1993; Newell 1991;                       jectory exists for this CF, we do not apply a reconstruction
Wulf 2016; Anderson 1982). Accordingly, we partition the                    loss to τ̂zs for the swapped items (Alg. 1 Line 10). Instead,
latent representation into subskill-specific components that                the predictor network, hψ , is required to output the swapped
should independently influence the behaviors associated with                metric for subskill k, thus forcing the model to adjust behav-
each subskill. This requires both disentanglement (indepen-                 ior in a way that matches the intervention.
dent latent factors) and identifiability (each factor corre-                   Unlike approaches that impose constraints directly on the
sponds to a human-recognizable subskill).                                   latent space (Lin et al. 2020), our method encourages dis-
   Existing disentanglement methods (e.g., InfoGAN, β-                      entanglement through behavior. By requiring reconstructed
VAE, FactorVAE) encourage statistical independence but do                   trajectories to predict subskill metrics during CF swaps, each
not ensure that latent dimensions correspond to meaningful                  latent slice is forced to encode its designated subskill.
subskills or support selective behavioral interventions (Hig-
gins et al. 2017; Kim and Mnih 2018; Locatello et al. 2019).                3.4    Modeling Details and Losses
Conditional supervision associates latent dimensions with                   The overall training objective encourages predictive accu-
labels (Kingma et al. 2014; Sohn, Lee, and Yan 2015), but                   racy, semantic alignment, and disentanglement:
changing a supervised latent need not produce the expected
behavioral change.                                                                      L = λtraj Ltraj + λmetric Lmetric + λMI LMI .       (2)
   To address this limitation, we explicitly partition the em-                  Here, Ltraj (τ̂zs , τ ) is a trajectory reconstruction loss be-
bedding into subskill-specific slices and train the represen-               tween the predicted trajectory τ̂zs and the observed trajectory
tation using counterfactual interventions. During training,                 τ . Lmetric (hψ (τ̂zs ), m) supervises behaviorally grounded
one subskill slice is replaced with that of another partici-                subskill metrics by comparing predicted metrics hψ (τ̂zs )
pant while the remaining slices are held fixed. The model                   to targets m. Finally, LMI = −Eτ̂ ∼pϕ (τ̂ |zs ,c) [log qθ (zs | τ̂ )]
is then required to produce behavior that reflects only the                 is a mutual-information objective. The mutual-information
substituted subskill, encouraging both disentanglement and                  term is implemented by re-encoding the predicted trajectory
identifiability. The embedding space is partitioned as                      τ̂zs through qθ to obtain ẑs , and encourages the embedding
                                                                            zs to be recoverable from generated behavior. During CF
                 zs = zs(1) , zs(2) , . . . , zs(K) ,
                      [︁                           ]︁
                                                                            training steps, Ltraj is omitted since no ground-truth trajec-
                                                                            tory exists for the swapped embedding, and only the metric
                        (k)dk
        ∑︁ slice zs ∈ R is intended to represent subskill
where each                                                                  loss for the swapped subskill is applied.
k, and k dk = d.                                                                Our model integrates skill embeddings with trajectory and
   Reconstructed trajectories τ̂zs are passed through a pre-                context encoders from established sequence architectures.
dictor network hψ to produce subskill metrics m̂ (Fig. 1)                   The trajectories are predicted via two decoders, which pro-
that serve as behaviorally grounded supervision signals dur-                duce elementwise blending weights for basis blending. hψ
ing training. Each subskill metric is defined in collaboration              uses an LSTM to predict the skill metrics from τ̂zs .
              4    Domains and Datasets                            associated metrics of hitting: (i) the kinematic chain, or the
We evaluate SAIL in two domains with substantially dif-            sequential transfer of momentum across body segments; (ii)
ferent movement dynamics and subskill structure: high-             pelvis pausing, or the ability to momentarily stabilize the
performance racing and baseball batting. Both domains re-          pelvis to build rotational power; and (iii) thigh pausing, or
quire coordinated mastery of multiple interacting subskills        the controlled deceleration of the lead thigh. The contexts c
and provide measurable behavioral outcomes, making them            are tee batting and machine-pitch batting.
suitable testbeds for evaluating human skill representations.1        To address the limited size of the dataset, we generated
                                                                   synthetic participants by applying trajectory augmentations
4.1   High-Performance Racing                                      (time warping, noise injection, and scaling) to the data. For
High-performance racing is a compelling domain for study-          players with both tee and machine-pitch trials, we estimated
ing skill because it requires the integration of multiple sub-     a global offset between conditions and used it to synthesize
skills to achieve mastery. We focus on six core subskills iden-    additional regular swings. This produced artificial batting tri-
tified by expert coaches and prior work (Schrum et al. 2025):      als that preserved the underlying structure while introducing
(i) vehicle handling, (ii) gaze control, (iii) know-how, (iv)      diversity.
control inputs, (v) physical ability, and (vi) perceptual abil-       To our knowledge, there are no existing datasets that cap-
ity. These subskills correspond to how professional coaches        ture multimodal behavioral signals and skill metrics that are
diagnose driver weaknesses and training interventions.             comparable in richness to our racing dataset. Unlike the rac-
    Each trajectory τi consists of vehicle pose, speed, and        ing dataset, the baseball dataset is smaller, narrower in sub-
control signals downsampled to 100 points per track segment.       skill coverage, and augmented with synthetic trials. We there-
The context c for this dataset refers to the racetrack that the    fore treat this baseball dataset as a supplemental, secondary
trajectory was performed on. We collected a dataset of racing      domain to test the generality of SAIL.
trajectories from 95 participants spanning novices to experts,
using a driving simulator. We collected data in two phases:                                 5   Results
70 participants each completed at least ten laps on a single       Since our contribution is a representation learning method
track modeled after a nearby raceway, and 25 participants          rather than a policy-learning or imitation-learning algorithm,
completed four laps on each of four distinct tracks at the same    we compare SAIL against established representation learn-
venue. This design provided both breadth (a large participant      ing baselines designed to evaluate latent representations.
pool) and depth (multiple laps and multiple contexts). In total    Composite scores are shown for Racing (Fig. 2), our pri-
we collected 1545 laps.                                            mary domain, while Baseball results are reported in Table 1
    To connect observed behavior to underlying subskills, we       as a supplemental domain.
used a set of behaviorally grounded skill metrics m ∈ M,              SimCLR (contrastive baseline). A self-supervised
defined in collaboration with expert coaches in prior work         method that uses contrastive losses to encourage invariance
(Schrum et al. 2025). Each metric is derived from a task de-       within an individual. We adapt SimCLR to trajectory data to
signed to probe a specific subskill. For example, peak lateral     test whether a contrastive objective is sufficient for extracting
g-force in a skidpad drill reflects vehicle handling, gaze fixa-   skill-relevant embeddings (Chen et al. 2020).
tion during driving sessions reflects gaze policy, and written        β-VAE (disentanglement baseline). An extension of the
test scores reflect know-how of racing lines and other HPD         VAE with stronger KL regularization that encourages factor-
techniques. These metrics (among others) provide partial,          ized latents. We include β-VAE as a disentanglement method
noisy evidence about latent subskills and provide the super-       to test whether standard disentanglement approaches yield
vision signals necessary for learning disentangled represen-       interpretable subskills (Higgins et al. 2017).
tations of zs .                                                       AE (autoencoder baseline). A standard trajectory autoen-
                                                                   coder (Hinton and Salakhutdinov 2006) that captures per-trial
4.2   Baseball Hitting                                             variability but is not designed to model persistent skill or
We applied SAIL to a supplemental dataset of baseball hit-         subskill structure.
ting collected from 13 players on a competitive adult team            AE-LC (AE with linear constraints). An extension of
in a semi-professional league. While all participants were         the AE framework that incorporates linear constraints de-
experienced players, they were not at the level of an expert       rived from subskill metrics to encourage semantically mean-
benchmark and thus exhibited substantial variation across          ingful and identifiable latents. We include this method to
subskills. In collaboration with a coach, one highly skilled       test whether metric-based structure alone can recover inter-
participant was identified as an expert and used to define         pretable subskills compared to SAIL (Lin et al. 2020).
the canonical expert basis for blending, while the remain-            Ablation: without CF training (SAIL w/o CF). This
ing players provided a diverse set of trajectories. In total, 74   ablation removes the CF swap objective and trains only with
batting trials were recorded, across both pitching machine         behavioral prediction via expert–novice basis blending to
sessions and tee batting conditions. Whole-body kinemat-           isolate the contribution of CF supervision.
ics of swing motions were captured using an optical motion            Ablation: without expert–novice basis and CF training
capture system. The coach identified three core subskills and      (SAIL w/o basis). This ablation decodes trajectories directly
                                                                   from the skill embedding without basis blending or CF super-
  1                                                                vision to test whether the basis decomposition is necessary
    The human-subjects data collection protocol was approved by
WCG IRB in June 2023.                                              for isolating skill-related variation from transient factors.
Table 1: Results in Racing (R) and Baseball (B). Higher is better for ↑, lower is better for ↓. Bold = best. Values report mean
(standard error) across evaluation folds.
                                             SAIL (ours)                SAIL w/o CF                 SAIL w/o basis                  SimCLR                        β-VAE                             AE                       AE-LC
                                         R              B             R              B             R              B             R              B             R              B             R               B             R              B
Construct Validity
Silhouette (↑)                        .72 (.08)                    .77 (.16)                    .67 (.07)                    .40 (.44)                    .74 (.16)                    .75 (.18)                     .67 (.18)
Test–retest similarity (↑)           .995 (.003)   1.000 (.003)   .995 (.001)   .998 (.001)    .990 (.004)   .995 (.003)    .928 (.10)     .958 (.119)   .928 (.02)    .498 (.330)    .839 (.12)     .979 (.090)    .891 (.22)    .998 (.001)
Overall Construct Score (↑)             1.86           1.00           2.0          .994           1.69          .992            .57           .919          1.49          0.00            .95           .961           1.06          .996
Predictive Utility
Behavior prediction (RMSE ↓)         2.75 (.12)    .161 (.070)    2.75 (.12)    .155 (.075)     5.05 (.26)   .176 (.088)     4.15 (.99)    .204 (.087)    4.48 (.36)   .479 (.158)     4.61 (.38)    .257 (.117)     4.87 (.55)   .191 (.093)
OOC generalization (RMSE ↓)          6.37 (3.0)    .120 (.053)    6.50 (3.1)    .115 (.061)    12.77 (3.1)   .115 (.059)    10.27 (5.0)    .395 (.090)   12.51 (3.5)   .768 (.128)    12.42 (3.1)    .152 (.087)    14.12 (2.8)   .153 (.094)
Overall Predictive Score (↑)            2.0           1.94           1.98          2.00            .17          1.89            .89            .98           .46          0.00            .41            .81            .08           .95
Disentanglement & Interpretability
Alignment Ratio (AR ↑)               3.25 (.79)    0.758 (.025)   1.24 (.083)   0.416 (.023)   1.11 (.21)    0.301 (.057)    1.73 (.78)   0.087 (.074)   1.12 (.11)    0.046 (.052)   1.05 (.14)     0.387 (.030)   2.40 (.17)    0.724 (.029)
Targeted Change Index (TCI ↑)         .93 (.06)    0.146 (.019)     .89 (.10)   0.139 (.013)    .73 (.05)    0.128 (.010)     .45 (.10)   0.132 (.011)    .63 (.03)    0.140 (.021)    .78 (.06)     0.134 (.022)   .63 (.03)     0.144 (.023)
Relative Influence Ratio (RIR ↑)     2.11 (.46)    1.244 (.054)    1.76 (.19)   1.129 (.177)   1.67 (.22)    1.104 (.107)   1.85 (1.14)   1.101 (.076)   1.86 (.23)    0.731 (.267)   1.61 (.32)     1.203 (.049)   1.56 (.28)    1.122 (.072)
Overall Interpretability Score (↑)       3.0           2.85           1.37          1.82           .81           1.08            .83          .97            .95           1.00           .78            1.68          1.20           2.46




                                                                                                                                    repeated trials.
                                                                                                                               Discussion: As shown in Figure 2 and Table 1, among the
                                                                                                                            evaluated methods, SAIL achieves strong overall construct
                                                                                                                            validity across both racing and baseball. SAIL produces
                                                                                                                            highly stable embeddings (test–retest similarity of 0.995 in
                                                                                                                            racing and 1.000 in baseball), indicating that zs captures per-
                                                                                                                            sistent aspects of skill rather than trial-level variability. The
                                                                                                                            no-CF ablation performs similarly, suggesting that counter-
                                                                                                                            factual supervision preserves construct validity while pri-
                                                                                                                            marily benefiting interpretability. In contrast, removing the
                                                                                                                            novice–expert basis reduces clustering quality, likely because
                                                                                                                            the embedding captures more trial-specific variation. Over-
                                                                                                                            all, these results suggest that participant-level embeddings
Figure 2: Composite scores across the three desiderata in                                                                   and basis blending contribute to learning stable skill repre-
Racing. Bars show performance of (SAIL), ablations, and                                                                     sentations. We do not report silhouette scores for baseball
baselines. Higher is better for all desiderata.                                                                             because discrete skill labels are unavailable.

                                                                                                                            5.2           Predictive Utility
   For all baselines that operate at the trial level (SimCLR,
AE, β-VAE, AE-LC), we extract embeddings per trajectory                                                                     We next investigate predictive utility by evaluating if the
and pool across laps for each participant which produces a                                                                  learned skill embeddings support accurate trajectory predic-
participant-level embedding comparable to our method. We                                                                    tion within and across contexts. Predictive utility is a key
evaluate our approach and baselines along the three desider-                                                                desideratum, because it indicates whether SAIL can be used
ata introduced in Section 1: (1) construct validity, (2) pre-                                                               to anticipate behavior for a given skill and how behavior will
dictive utility , and (3) disentanglement and interpretabil-                                                                change under novel conditions. We evaluate predictive utility
ity. For each desideratum, we compute a composite score                                                                     using in-context (trained and tested on the same set of race-
by min–max normalizing each metric across methods, re-                                                                      tracks, with held-out trials) and out-of-context (trained on
versing lower-is-better metrics, and summing the normalized                                                                 one racetrack, tested on different track) prediction metrics.
values. We also evaluate whether the learned representation                                                                   • In-context prediction (RMSE ↓): trajectory accuracy
improves a downstream AI coaching model and validate the                                                                        within the same context.
representation against a professional coach’s ratings.
                                                                                                                              • Out-of-context prediction (RMSE ↓): generalization to
                                                                                                                                novel contexts.
5.1       Construct Validity
We evaluate construct validity by measuring whether the                                                                        Discussion: As shown in Figure 2 and Table 1, SAIL
learned embedding captures stable, skill-relevant structure                                                                 achieves the best predictive performance in racing and re-
rather than transient fluctuations (Table 1). We operational-                                                               mains competitive in baseball. Removing counterfactual
ize construct validity as stable within-participant and dis-                                                                (CF) supervision has little effect on prediction, indicating
criminative across-skill representations. Because no coach-                                                                 that CF primarily improves interpretability. In contrast, re-
ing occurred during data collection, we assume participants’                                                                moving novice–expert basis blending nearly doubles predic-
underlying skill remained approximately constant. We eval-                                                                  tion error in racing, suggesting that the basis is the primary
uate construct validity using silhouette score and test–retest                                                              source of predictive generalization by separating stable skill
similarity.                                                                                                                 from transient variation. Together, these results indicate that
                                                                                                                            participant-level embeddings and basis blending drive pre-
 • Silhouette score (↑): clustering quality by skill group.                                                                 dictive utility, while CF selectively improves disentangle-
 • Test–retest similarity (↑): stability of embeddings across                                                               ment.
Table 2: Downstream coaching-instruction prediction (mean         on the SAIL embedding yields a 10.0% relative improvement
± SE over 15 participant-held-out folds). SAIL significantly      in weighted F1 over the unconditioned model and signifi-
outperforms the trial-time baseline on weighted F1 (paired        cantly outperforms trial-time conditioning on weighted F1
t(14)=2.50, p=.025) and accuracy (p=.028); on macro F1,           and accuracy. Unlike trial time, SAIL also significantly im-
SAIL is the only condition that significantly improves over       proves macro F1, suggesting that the representation captures
no conditioning (p<.001).                                         information beyond overall ability and improves prediction
                                                                  across both common and infrequent instruction categories.
  Conditioning    Weighted F1 ↑    Macro F1 ↑      Acc. ↑         These results suggest that access to zs enables more accurate
  None              .541 (.015)    .504 (.018)   .538 (.014)      prediction of both when and what instructors will coach.
  Trial time        .573 (.014)    .520 (.020)   .567 (.014)
  SAIL (ours)       .595 (.014)    .537 (.018)   .589 (.013)      5.5   External Validation by Professional Coach
                                                                  To assess whether the learned representation aligns with
                                                                  expert human judgment, we compare SAIL skill estimates
5.3   Disentanglement and Interpretability                        against independent ratings from a professional driving coach
Finally, we evaluate whether the representation decomposes        who evaluated 22 held-out participants over the course of a
into interpretable subcomponents that correspond to distinct      coaching study. These ratings were collected independently
subskills via alignment ratio, targeted change index, and rel-    of the drill-based metrics used for training supervision. To
ative influence ratio metrics (Table 1): Together, these met-     obtain a scalar overall skill estimate from SAIL, we project
rics evaluate disentanglement along three complementary           each participant’s embedding onto the direction between the
axes: semantic alignment (AR), selective intervention effects     mean novice and expert embeddings and convert the resulting
(TCI), and relative influence on outputs (RIR).                   position to a percentile, where 0 and 100 correspond to the
 • Alignment Ratio (AR ↑): measures how well each sub-            novice and expert reference points, respectively. The coach’s
                (k)                                               overall skill ratings agree strongly with SAIL’s overall skill
   skill slice zs predicts its intended metrics compared          estimate (Spearman ρ = 0.81, p < .001, 95% bootstrap CI
   to non-target ones, indicating subskill–metric correspon-      [0.56, 0.94], n = 22), indicating that the embedding aligns
   dence (Eastwood and Williams 2018).                            well with human expert judgments of skill. Because these
 • Targeted Change Index (TCI ↑): operationalizes the             coach ratings and downstream coaching labels were not used
   idea of intervention selectivity described in Bengio et al.    as supervision for learning the representation, these results
   (2019) and Schölkopf et al. (2021) and quantifies the ef-      provide evidence that SAIL captures information beyond the
   fect of CF swaps by checking whether trajectory changes        behaviorally grounded metrics used during training.
   are concentrated in the targeted features, with higher val-
   ues reflecting more selective control.
                                                                                       6    Limitations
 • Relative Influence Ratio (RIR ↑): complements TCI by
   perturbing one subskill at a time and measuring how much       Our evaluation is limited by dataset scale and scope, par-
   this changes an expected behavioral feature, relative to the   ticularly in the baseball domain where data are small and
   change induced by perturbing other subskills.                  augmented. The method also depends on noisy, predefined
                                                                  subskill metrics, and assumes a smooth novice–expert con-
   Discussion: Figure 2 and Table 1 show that SAIL consis-        tinuum that may miss certain strategies. While metrics are
tently achieves the strongest disentanglement across both do-     defined in collaboration with domain experts, they may be
mains. Removing counterfactual (CF) supervision substan-          incomplete or biased. Our evaluation focuses on practical
tially reduces all interpretability metrics, demonstrating that   properties of a useful skill representation—stability, predic-
CF training is the primary mechanism for learning semanti-        tive utility, interpretability, and agreement with expert judg-
cally meaningful subskill representations. Although AE-LC         ment—rather than establishing a unique or complete compu-
incorporates explicit metric supervision, it consistently un-     tational definition of human skill. Future work should investi-
derperforms SAIL, indicating that supervision alone is in-        gate additional forms of construct validation and longitudinal
sufficient to produce behaviorally grounded, selectively con-     studies of skill acquisition.
trollable representations.

5.4   Skill-Informed Coaching                                                              References
Finally, we evaluate the downstream utility of SAIL by in-        Abbeel, P.; and Ng, A. Y. 2004. Apprenticeship learning via
corporating the learned skill representation into a previously    inverse reinforcement learning. In ICML, 1–8.
proposed imitation-learning model for predicting instructor       Anderson, J. R. 1982. Acquisition of cognitive skill. Psy-
feedback (Gopinath et al. 2025). We augment the original          chological Review, 89(4): 369–406.
model with a frozen participant embedding computed from
the participant’s previous four laps, and compare against         Anderson, J. R. 2014. Learning and memory: An integrated
conditioning on a scalar baseline (trial time) over the same      approach. John Wiley & Sons.
window. We evaluate on two previously collected simulator         Argall, B. D.; Chernova, S.; Veloso, M.; and Browning, B.
coaching datasets comprising 38 participants (Sumner et al.       2009. A Survey of Robot Learning from Demonstration.
2026; Schrum et al. 2026). As shown in Table 2, conditioning      Foundations and Trends in Robotics, 1(4): 1–157.
Bengio, Y.; Deleu, T.; Rahaman, N.; Ke, R.; Lachapelle, S.;     Hinton, G. E.; and Salakhutdinov, R. R. 2006. Reducing
Bilaniuk, O.; Goyal, A.; and Pal, C. 2019. A Meta-Transfer      the Dimensionality of Data with Neural Networks. Science,
Objective for Learning to Disentangle Causal Mechanisms.        313(5786): 504–507.
arXiv preprint arXiv:1901.10912.                                Iso-Ahola, S. E. 2024. A theory of the skill-performance
Cakmak, M.; and Thomaz, A. L. 2012. Designing Robot             relationship. Frontiers in Psychology, 15: 1296014.
Learners that Ask Good Questions. In Proceedings of the         Jacques, N.; Lazaridou, A.; Hughes, E.; Gulcehre, C.; Ortega,
7th Annual ACM/IEEE International Conference on Human-          P. A.; Strouse, D.; Leibo, J. Z.; and de Freitas, N. 2019. So-
Robot Interaction (HRI), 17–24.                                 cial Influence as Intrinsic Motivation for Multi-Agent Deep
Chen, T.; Kornblith, S.; Norouzi, M.; and Hinton, G. 2020.      Reinforcement Learning. In Proceedings of the 36th Inter-
A Simple Framework for Contrastive Learning of Visual           national Conference on Machine Learning (ICML), 3040–
Representations. In International Conference on Machine         3049. PMLR.
Learning (ICML), 1597–1607.                                     Jeon, H. J.; Losey, D. P.; and Sadigh, D. 2020. Shared
Chen, X.; Duan, Y.; Houthooft, R.; Schulman, J.; Sutskever,     autonomy with learned latent actions. arXiv preprint
I.; and Abbeel, P. 2016. InfoGAN: Interpretable representa-     arXiv:2005.03210.
tion learning by information maximizing generative adver-       Kim, H.; and Mnih, A. 2018. Disentangling by factorising.
sarial nets. In NeurIPS.                                        arXiv preprint arXiv:1802.05983.
Corbett, A. T.; and Anderson, J. R. 1994. Knowledge tracing:    Kingma, D. P.; Rezende, D. J.; Mohamed, S.; and Welling,
Modeling the acquisition of procedural knowledge. User          M. 2014. Semi-supervised learning with deep generative
Modeling and User-Adapted Interaction, 4: 253–278.              models. Advances in neural information processing systems,
Dave, V.; and Rueckert, E. 2025. Skill Disentanglement          27.
in Reproducing Kernel Hilbert Space. In Proceedings of          Kingma, D. P.; and Welling, M. 2013. Auto-encoding varia-
the AAAI Conference on Artificial Intelligence, volume 39,      tional Bayes. arXiv preprint arXiv:1312.6114.
16153–16162.
                                                                Koren, Y.; Bell, R.; and Volinsky, C. 2009. Matrix factor-
DeCastro, J.; Silva, A.; Gopinath, D.; Sumner, E.; Balch,
                                                                ization techniques for recommender systems. In Computer,
T. M.; Dees, L.; and Rosman, G. 2024. Dreaming to Assist:
                                                                volume 42, 30–37. IEEE.
Learning to Align with Human Objectives for Shared Control
in High-Speed Racing. In Conference on Robot Learning           Langley, P.; Cummings, K.; and Shapiro, D. 2004. Hierarchi-
(CoRL).                                                         cal Skills and Cognitive Architectures. In Proceedings of the
                                                                Annual Meeting of the Cognitive Science Society (CogSci),
Eastwood, C.; and Williams, C. K. I. 2018. A Framework for
                                                                779–784.
the Quantitative Evaluation of Disentangled Representations.
In Proceedings of the International Conference on Learning      Lesort, T.; Díaz-Rodríguez, N.; Goudou, J.-F.; and Filliat, D.
Representations (ICLR).                                         2018. State representation learning for control: An overview.
                                                                Neural Networks, 108: 379–392.
Embretson, S. E.; and Reise, S. P. 2013. Item response theory
for psychologists. Psychology Press.                            Lin, X.; Thekumparampil, K. K.; Fanti, G.; and Oh, S. 2020.
Ericsson, K. A.; Krampe, R. T.; and Tesch-Römer, C. 1993.       Learning Semantically Meaningful Embeddings Using Lin-
The role of deliberate practice in the acquisition of expert    ear Constraints. In International Conference on Learning
performance. Psychological Review, 100(3): 363–406.             Representations (ICLR).
Fitts, P. M.; and Posner, M. I. 1967. Human performance.        Locatello, F.; Bauer, S.; Lucic, M.; Raetsch, G.; Gelly, S.;
Brooks/Cole.                                                    Schölkopf, B.; and Bachem, O. 2019. Challenging common
                                                                assumptions in the unsupervised learning of disentangled
Gopinath, D.; Cui, X.; DeCastro, J.; Sumner, E.; Costa, J.;     representations. In ICML, 4114–4124.
Yasuda, H.; Morgan, A.; Dees, L.; Chau, S.; Leonard, J.;
Chen, T.; Rosman, G.; and Balachandran, A. 2025. Compu-         Messick, S. 1995. Validity of psychological assessment:
tational Teaching for Driving via Multi-Task Imitation Learn-   Validation of inferences from persons’ responses and perfor-
ing. In Proceedings of the IEEE International Conference        mances as scientific inquiry into score meaning. American
on Robotics and Automation (ICRA), 7019–7027.                   Psychologist, 50(9): 741–749.
Gopinath, D.; Jain, S.; and Argall, B. 2017. Human-in-          Newell, K. M. 1991. Motor skill acquisition. Annual Review
the-Loop Optimization of Shared Autonomy in Assistive           of Psychology, 42(1): 213–237.
Robotics. In Proceedings of the IEEE International Con-         OpenAI. 2024. ChatGPT. https://chat.openai.com/. Ac-
ference on Robotics and Automation (ICRA), 3925–3932.           cessed: 2026-01.
Hausman, K.; Springenberg, J. T.; Wang, Z.; Heess, N.; and      Petangoda, J. C.; Gammulle, H.; Denman, S.; Fookes, C.;
Riedmiller, M. 2018. Learning an Embedding Space for            Sridharan, S.; et al. 2019. Disentangled skill embeddings for
Transferable Robot Skills.                                      reinforcement learning. arXiv preprint arXiv:1906.09223.
Higgins, I.; Matthey, L.; Pal, A.; Burgess, C.; Glorot, X.;     Piech, C.; Bassen, J.; Huang, J.; Ganguli, S.; Sahami, M.;
Botvinick, M.; Mohamed, S.; and Lerchner, A. 2017. beta-        Guibas, L.; and Sohl-Dickstein, J. 2015. Deep knowledge
VAE: Learning basic visual concepts with a constrained vari-    tracing. In Advances in Neural Information Processing Sys-
ational framework. In ICLR.                                     tems, volume 28.
Schmidt, R. A.; Lee, T. D.; Winstein, C.; Wulf, G.; and                                A    Appendix
Zelaznik, H. N. 2018. Motor Learning and Performance:            A.1    Use of AI Assistance
From Principles to Application. Human Kinetics.
                                                                 Portions of the manuscript were edited with the assistance
Schölkopf, B.; Locatello, F.; Bauer, S.; Ke, N. R.; Kalch-       of ChatGPT (OpenAI 2024) to improve clarity, grammar,
brenner, N.; Goyal, A.; and Bengio, Y. 2021. Toward Causal       and readability. Undermind (Undermind 2024) was used to
Representation Learning. Proceedings of the IEEE, 109(5):        help identify related work. All scientific ideas, model devel-
612–634.                                                         opment, experiments, analyses, and conclusions were con-
Schrum, M.; Morgan, A.; Gopinath, D.; Costa, J.; Sum-            ceived and performed by the authors.
ner, E.; Rosman, G.; and Chen, T. 2025. A Data-Driven
Framework for Skill Representation. In Proceedings of the                      B    Common Framework
ACM/IEEE International Conference on Human-Robot In-
                                                                 This appendix provides implementation details omitted from
teraction (HRI) Workshops. LEAP-HRI Workshop paper.
                                                                 the main paper. We first describe components shared across
Schrum, M. L.; Hedlund-Botti, E.; and Gombolay, M.               both application domains before presenting domain-specific
2023. Reciprocal MIND MELD: Improving Learning From              preprocessing, model architectures, and evaluation protocols
Demonstration via Personalized, Reciprocal Teaching. In          for racing and baseball.
Liu, K.; Kulic, D.; and Ichnowski, J., eds., Proceedings of
the 6th Conference on Robot Learning, volume 205 of Pro-         B.1   Participant Skill Representation
ceedings of Machine Learning Research, 956–966. PMLR.            Both domains represent each participant using a persistent
Schrum, M. L.; Srivatsa, S.; Dees, L.; Dixon, E.;                learnable skill embedding
Reyes Gomez, P.; Gopinath, D.; Sumner, E. S.; Rosman,
G.; and Chen, T. L. 2026. Skill Modulates Coaching Lan-                                    zs ∈ Rd ,
guage in Embodied Motor Learning. In Proceedings of the
                                                                    where the embedding dimensionality depends on the ap-
Extended Abstracts of the 2026 CHI Conference on Human
                                                                 plication domain. A single embedding is associated with each
Factors in Computing Systems, CHI EA ’26, 1–6. New York,
                                                                 participant and is shared across all observations belonging to
NY, USA: Association for Computing Machinery.
                                                                 that participant, allowing the representation to capture stable
Snyder, D.; Garcia-Romero, D.; Sell, G.; Povey, D.; and Khu-     characteristics of skill rather than trial-specific behavior.
danpur, S. 2018. X-vectors: Robust DNN embeddings for               Participant embeddings are initialized from
speaker recognition. In 2018 IEEE International Confer-
ence on Acoustics, Speech and Signal Processing (ICASSP),                                  N (0, 0.1)
5329–5333. IEEE.
                                                                    and optimized jointly with the remainder of the model
Sohn, K.; Lee, H.; and Yan, X. 2015. Learning structured out-    during training. At inference time, all network parameters
put representation using deep conditional generative models.     are frozen and only the embedding for a previously unseen
Advances in neural information processing systems, 28.           participant is optimized using that participant’s observed be-
Sumner, E.; Gopinath, D. E.; Dees, L.; Reyes Gomez, P.;          havior.
Cui, X.; Silva, A.; Costa, J.; Morgan, A.; Schrum, M.; Chen,        In both domains, the embedding is partitioned into seman-
T. L.; Balachandran, A.; and Rosman, G. 2026. SimCoach-          tically meaningful subskill slices,
Corpus: A Naturalistic Dataset with Language and Trajecto-                             [︂                           ]︂
ries for Embodied Teaching. In Proceedings of the 32nd                            zs = zs(1) , zs(2) , . . . , zs(K) ,
ACM SIGKDD Conference on Knowledge Discovery and
Data Mining V.2.                                                    where each slice represents a distinct behavioral compe-
Undermind. 2024. Undermind. https://undermind.ai/. AI-           tency. Subskill-specific supervision encourages each slice to
assisted research literature discovery tool; accessed 2026-01.   encode a separate, interpretable aspect of expertise while
                                                                 jointly forming the complete participant representation.
van den Oord, A.; Li, Y.; and Vinyals, O. 2018. Repre-
sentation learning with contrastive predictive coding. arXiv     B.2   Training Procedure
preprint arXiv:1807.03748.
                                                                 Unless otherwise noted, models are optimized using Adam
Wulf, G. 2016. Attentional focus and motor learning: a re-       with a learning rate of 2 × 10−4 , weight decay of 10−5 , and
view of 15 years. International Review of Sport and Exercise     random seed 42.
Psychology, 9(1): 77–104.                                           Training jointly optimizes behavior reconstruction to-
Zhang, S.; Li, H.; Gan, H.; Xu, L.; and Zhang, X. 2019.          gether with auxiliary objectives that encourage the latent
Self-supervised learning for human activity recognition us-      representation to be predictive, interpretable, and disentan-
ing 700,000 accelerometer records. IEEE Transactions on          gled. Depending on the application domain, these objectives
Mobile Computing, 20(9): 2424–2437.                              include
Ziebart, B. D.; Maas, A.; Bagnell, J. A.; and Dey, A. K. 2008.    • behavior reconstruction,
Maximum entropy inverse reinforcement learning. In AAAI,          • subskill metric prediction,
1433–1438.
                                                                  • trajectory-to-subskill prediction,
 • task-specific performance prediction,                             which together describe vehicle position and driver control
 • latent skill recovery,                                         inputs.
                                                                     To enable pointwise comparison between participants, ev-
 • counterfactual supervision, and
                                                                  ery trajectory is represented in a map-centered coordinate
 • latent regularization.                                         frame derived from the corresponding expert reference tra-
   Exact loss weights, optimization settings, and architecture-   jectory. Each participant trajectory is resampled onto the
specific hyperparameters are provided in Section Implemen-        expert reference arc-length parameterization by uniformly
tation Details.                                                   sampling 50 points along the expert trajectory and linearly
                                                                  interpolating all participant features onto this shared coor-
B.3   Counterfactual Training                                     dinate system. For the final segment of non-skidpad tracks,
To encourage disentangled latent representations, we per-         trajectory samples extending beyond the endpoint of the ex-
form counterfactual training by selectively replacing indi-       pert reference are removed prior to interpolation.
vidual subskill slices with those from a different participant       Each map segment contains
while leaving the remaining slices unchanged.                      • left lane boundary,
   For each counterfactual example, the data pipeline samples      • right lane boundary,
 • a donor participant, and                                        • expert reference trajectory, and
 • one subskill slice to intervene upon.                           • nearby traffic cones.
   The selected latent slice is replaced by the corresponding        Maps are transformed using the same rigid-body transfor-
donor slice before behavior generation, producing a hybrid        mation applied to the corresponding participant trajectory to
skill representation that combines the target participant with    preserve geometric consistency. Lane boundaries are down-
one borrowed competency. Only the intervened slice is mod-        sampled to at most 50 points per polyline, while cones more
ified; all remaining latent dimensions are preserved.             than seven meters from the expert reference trajectory are
   Because no real trajectory exists for the resulting hybrid     discarded.
participant, counterfactual supervision is applied through be-
haviorally grounded metrics rather than direct trajectory re-     C.2    Skill Representation
construction. The generated behavior is evaluated using a         The racing domain represents each participant using a 12-
frozen trajectory-to-metric predictor, and only the metrics       dimensional latent skill embedding,
associated with the intervened subskill are required to match
those of the donor participant.                                                           zs ∈ R12 ,
   During optimization, gradients are routed only through the
                                                                    corresponding to the following behavioral competencies:
selected slice of the original participant embedding using a
straight-through replacement operator. This encourages indi-      1. know-how,
vidual latent slices to produce predictable, subskill-specific    2. physical ability,
behavioral changes while minimizing unintended effects on         3. gaze policy,
the remaining representation.
   Counterfactual updates are applied to approximately 20%        4. vehicle handling,
of training batches. Application-specific implementation de-      5. control inputs
tails are described in the corresponding domain sections.         6. perception.
                                                                     Each latent slice is supervised using behaviorally
                  C    Racing Domain                              grounded metrics, encouraging the representation to learn
This section describes the racing dataset, preprocessing          semantically meaningful factors of driving expertise.
pipeline, model architecture, and behavior representations           The same participant embedding is shared across every
used throughout the experiments.                                  lap and driving context associated with that participant.

C.1    Dataset and Preprocessing                                  C.3    Model Architecture
Participants completed repeated laps in a high-fidelity           Map encoder. Each map segment is encoded using a
driving simulator across six training contexts: west-             PointNet–Transformer encoder that processes local lane ge-
counterclockwise, west-clockwise, east-clockwise, east-           ometry and produces a 64-dimensional embedding. Segment
counterclockwise, slalom-easy, and slalom-hard. Depending         representations are subsequently aggregated to provide con-
on the track, each lap is divided into up to ten semantically     textual information for behavior generation.
consistent track segments. Shorter tracks contain fewer valid
segments, and unused segment positions are masked during          Behavior decoder. Driving behavior is modeled as a con-
both training and evaluation.                                     tinuous interpolation between expert and participant-specific
   For each trajectory segment we retain six behavioral sig-      novice behavior bases.
nals,                                                                Given the participant skill embedding zs together with the
                                                                  map encoding, the decoder predicts
          [x, y, steering, throttle, brake, speed],                • interpolation coefficients α, and
 • novice PCA coefficients β.                                       C.5    Behaviorally Grounded Skill Metrics
   The β coefficients reconstruct a participant-specific novice     Following prior work in high-performance driver education
trajectory, while α determines how strongly each trajectory         (Schrum et al. 2025), we supervise each latent dimension
feature should resemble the novice or expert basis. This de-        using behaviorally grounded measurements of driving ex-
composition allows the model to generate behavior that varies       pertise.
continuously with participant skill rather than selecting be-       Know-how. Procedural and declarative understanding of
tween discrete behavior templates.                                  racing strategy is assessed using a written knowledge exam-
Skill recovery network. To encourage the generated be-              ination.
havior to preserve participant identity, a Transformer encoder      Physical ability. Motor ability and endurance are mea-
predicts the participant skill embedding from the predicted         sured using grip strength and related physical assessments.
interpolation coefficients.
   The encoder consists of two Transformer layers with hid-         Gaze policy. Visual attention is quantified using gaze dis-
den dimension 128, four attention heads, and dropout 0.1.           persion, fixation duration, dwell time, and fixation frequency
                                                                    on apex cones.
Trajectory-to-subskill predictor. An auxiliary trajectory
encoder predicts subskill metrics directly from the generated       Vehicle handling. Vehicle handling ability is measured
trajectory. This additional supervision encourages each latent      using racing-line deviation, lateral acceleration, skidpad per-
subskill to correspond to observable driving behavior rather        formance, and slalom performance.
than arbitrary latent variation.                                    Perception. Perceptual skill is evaluated using occlusion-
                                                                    based prediction tasks in which participants infer hidden
C.4    Behavior Basis Construction                                  portions of the racetrack.
Driving behavior is represented relative to canonical expert           Participants completed repeated lap sessions together with
and novice behavior bases.                                          dedicated assessment tasks throughout the data collection
                                                                    protocol. This design enables the latent representation to
Expert basis. The expert basis is provided by the reference
                                                                    capture persistent driving skill while remaining robust to
trajectory associated with each track segment. Reference tra-
                                                                    transient variations in performance.
jectories contain position, steering, throttle, brake, and speed
and are resampled onto the same 50-point arc-length grid
used for participant trajectories.                                                   D     Baseball Domain
                                                                    This section describes the baseball dataset, preprocessing
Novice basis. Novice bases are constructed independently            pipeline, synthetic participant generation, model architec-
for every track context and segment.                                ture, and skill representation used for evaluating SAIL in a
   Within each training fold, participants are ranked by their      second motor-skill domain.
average lap time. The slowest 30% of participants are desig-
nated as novices, subject to a minimum of three participants.       D.1    Dataset and Preprocessing
east-counterclockwise tracks, the slowest 40% are used ow-
                                                                    Each baseball swing is represented as a single trajectory
ing to the smaller participant pool.
                                                                    containing 100 normalized timesteps and seven kinematic
   Principal component analysis is performed independently
                                                                    signals, (thigh, pelvis, thorax, upper arm, bat speed, shoulder-
for five trajectory feature groups,
                                                                    hip twist angle, center-of-mass speed).
                                                                       Raw trajectories are linearly interpolated onto a common
 {x, y},   {steering},     {throttle},     {brake},   {speed},      temporal grid of 100 samples. To align left- and right-handed
                                                                    batters, the sign of the shoulder–hip twist-angle trajectory
   retaining the first six principal components for each group.     is reversed for right-handed swings. Each feature is sub-
   To reduce trial-specific variability, participant trajectories   sequently standardized using statistics computed over the
are averaged before PCA for position, steering, and speed.          recorded training trajectories.
Throttle and brake traces retain individual lap variation be-          The expert reference trajectory is processed indepen-
cause timing differences remain behaviorally meaningful.            dently before serving as the canonical expert basis. Spurious
   The resulting novice representation consists of a mean tra-      spikes in the bat-speed channel are removed using a robust
jectory µnov together with PCA components {Pj }6j=1 . Given         difference-based detector with a Hampel-filter fallback. All
decoder-predicted coefficients β, the reconstructed novice          expert signals except upper-arm motion are then smoothed
behavior is                                                         using a second-order Savitzky–Golay filter with a window
                                                                    spanning approximately 15% of the trajectory.
                                    6
                                   ∑︂
                  B̂nov = µnov +          β j Pj .                  D.2    Synthetic Participant Generation
                                    j=1
                                                                    Because the recorded baseball dataset contains relatively few
   The final generated trajectory is obtained by interpolating      participants, we augment the training data by generating syn-
the reconstructed novice behavior with the expert trajectory        thetic participant identities that preserve consistent within-
using the predicted interpolation coefficients α.                   participant behavior.
   We first identify five canonical novice participants. For       Behavior decoder. The model represents batting behavior
each recorded participant observed under both batting con-         as a continuous interpolation between expert and participant-
ditions, trials are averaged separately for tee batting and        specific novice trajectories.
machine-pitch batting. Participant skill is measured as the           Two lightweight multilayer perceptrons are conditioned on
feature-normalized distance between the participant and the        the participant embedding and batting condition.
expert reference trajectory. Specifically, root-mean-square er-       The β decoder predicts PCA coefficients that reconstruct a
ror is computed independently for each trajectory feature,         participant-specific novice trajectory for each trajectory fea-
normalized by the feature standard deviation, and summed           ture. The α decoder predicts interpolation coefficients con-
across features. The five participants with the largest aver-      trolling the relative contribution of the reconstructed novice
age distance from the expert are selected as canonical novice      trajectory and the expert reference.
exemplars.                                                            The generated trajectory is
   Each synthetic participant is generated by sampling one
novice exemplar together with a persistent scalar skill value                   τ̂f = αf τexp,f + (1 − αf )τ̂nov,f ,
                                                                      where τ̂nov,f denotes the reconstructed novice basis for
                         s ∼ U (0, 1),                             feature f .
   where s = 0 corresponds to the novice exemplar and s = 1           Because baseball consists of a single trajectory segment,
corresponds to the expert reference.                               each interpolation weight remains constant across the trajec-
   For each batting condition c, a participant-specific base       tory while differing across motion features. Consequently, a
trajectory is constructed as                                       participant may exhibit expert-like behavior in some aspects
                                                                   of the swing while remaining novice-like in others.
                  (c)            (c)     (c)
                 τbase = (1 − s)τnov + sτexp .
                                                                   D.5    Novice Behavior Basis
    The sampled novice identity and skill value are shared         Participant-specific novice behavior is generated from
across both batting conditions, ensuring consistent partici-       feature-wise principal component bases.
pant behavior.                                                        A separate PCA model is fit independently for each of the
    Each synthetic participant contributes five tee-batting tri-   seven trajectory features. Let
als and five machine-pitch trials. Trial-level variability is
introduced using smooth feature-dependent Gaussian pertur-                               Xf ∈ RN ×100
bations together with nonlinear temporal warping. Noise is
filtered with a Savitzky–Golay filter before being added to          contain all normalized trajectories for feature f .
the trajectory. Bat speed and shoulder–hip twist receive larger      After subtracting the feature mean,
perturbations than center-of-mass speed, while participant-
level noise magnitudes remain fixed across all trials belong-                            Xf − µf ,
ing to the same synthetic participant.                               principal components are obtained using singular-value
                                                                   decomposition,
D.3    Skill Representation
                                                                                       Xf − µf = Uf Σf Vf⊤ .
Each participant is represented by a persistent seven-
dimensional latent skill embedding,                                   The first eight principal directions define the novice basis
                                                                   for each feature.
                           zs ∈ R7 ,                                  Given decoder-predicted coefficients βf,j , the recon-
                                                                   structed novice trajectory is
   partitioned into three semantically meaningful subskill
slices,                                                                                              8
                                                                                                    ∑︂
                                                                                   τ̂nov,f = µf +         βf,j Pf,j .
                zs = zschain , zspelvis , zsthigh ,
                     [︁                          ]︁
                                                                                                    j=1
  where                                                              Independent PCA models are learned for thigh motion,
                                                                   pelvis motion, thorax motion, upper-arm motion, bat speed,
                                                                   shoulder–hip twist angle, and center-of-mass speed.
      zschain ∈ R3 ,     zspelvis ∈ R2 ,    zsthigh ∈ R2 .
                                                                   D.6    Behaviorally Grounded Skill Metrics
   The participant embedding is shared across every recorded
trial and both batting conditions. Each latent slice is super-     Each latent subskill is supervised using trajectory-derived
vised only by the metrics associated with its corresponding        behavioral measurements.
behavioral competency, encouraging the representation to           Kinematic chain. The kinematic-chain subskill is charac-
learn disentangled motor skills.                                   terized by the normalized timing of the thigh, pelvis, and
                                                                   thorax events,
D.4    Model Architecture
Unlike the racing domain, baseball does not include map                         mchain = [tthigh , tpelvis , tthorax ].
information. Instead, behavior generation depends only on            These measurements capture the temporal coordination of
participant skill and batting context.                             lower- and upper-body rotation during the swing.
Pelvis pausing. Pelvis pausing is described using four                   Model                                  Weighted F1
complementary statistics:                                                Baseline coaching model                   0.542
 • interquartile range,                                                  Baseline + SAIL skill representation      0.596
 • total flat time,
                                                                   Table 3: Performance on downstream instructor-feedback
 • plateau ratio,                                                  prediction.
 • early-trajectory gradient.
Thigh pausing. The same four statistics are computed for           E.3   Skill-Conditioned Coaching Model
thigh motion to quantify pausing behavior in the lower body.
   All behavioral metrics are normalized using robust per-         The participant skill embedding is incorporated into the
centile scaling, where the first and ninety-ninth percentiles      coaching model through two complementary conditioning
computed across both recorded and synthetic participants           mechanisms.
define the scaling range.                                          Behavior-representation conditioning. First, the partici-
                                                                   pant embedding conditions the snippet-level driving repre-
      E   Downstream Coaching Experiment                           sentation through a gated residual connection. This allows
We evaluate whether the participant representations learned        similar local driving behavior to be interpreted differently
by SAIL transfer to a downstream coaching task. Specifi-           depending on the driver’s persistent skill profile.
cally, we augment an existing imitation-learning model that           For example, the same trajectory deviation may warrant
predicts instructor feedback from driving behavior (Gopinath       different feedback for a novice participant who has not yet
et al. 2025). The original model maps short driving snippets,      developed stable vehicle control than for an experienced par-
synchronized vehicle telemetry, and map information to dis-        ticipant exhibiting an isolated execution error.
crete instructor-action categories.                                Instruction-prior conditioning. Second, the participant
   To isolate the contribution of the learned skill representa-    embedding is mapped to a participant-level prior over in-
tion, we leave the coaching architecture, training procedure,      struction logits before the final prediction layer. This path-
supervision, and evaluation protocol unchanged. The only           way allows the model to capture systematic differences in
modification is the addition of the participant skill embed-       the types of feedback that instructors provide to drivers with
ding produced by SAIL.                                             different skill profiles, independently of the current driving
                                                                   snippet.
E.1    Datasets and Evaluation Protocol                               All other components of the coaching model remain un-
We evaluate the skill-conditioned coaching model on two            changed. Consequently, any difference in predictive perfor-
previously collected simulator-based coaching datasets.            mance can be attributed to conditioning on the participant
   The first dataset contains 15 participants who received         representation learned by SAIL rather than to additional
one-on-one instruction while driving on a single racetrack.        changes in model capacity or training procedure.
The second dataset contains 23 participants recruited to span
a broad range of driving experience and skill. These partic-       E.4   Results
ipants completed coached driving sessions across the four          Conditioning the coaching model on the participant represen-
racetracks used in the primary racing experiments.                 tation learned by SAIL improves weighted F1 from 0.542 to
   Both datasets contain synchronized vehicle trajectories,        0.596. This corresponds to an absolute improvement of 0.054
map information, and instructor verbal feedback. Instructor        and a relative improvement of approximately 10.0%.
utterances were annotated into discrete driving-instruction           These results indicate that the learned representation cap-
categories following the procedures described in (Sumner           tures participant-specific information that is useful for pre-
et al. 2026).                                                      dicting instructor feedback beyond what can be inferred from
   All evaluation settings, including data splits, optimization,   local driving behavior and map context alone. More broadly,
and prediction targets, are identical to those used by the         the experiment demonstrates that the representation is useful
original coaching model.                                           not only for reconstructing participant behavior but also for
                                                                   a downstream personalized-interaction task.
E.2    Participant Skill Estimation
Participant skill embeddings are estimated using a frozen                          F    Evaluation Metrics
SAIL model. For each participant, the embedding is inferred        This section provides additional details for the evaluation
from the participant’s four most recent laps preceding the         metrics used throughout Section 5. We evaluate learned rep-
coaching example being evaluated.                                  resentations along three desiderata: construct validity, pre-
   Once estimated, the participant embedding remains fixed         dictive utility, and disentanglement.
while the coaching model predicts instructor feedback for
subsequent driving snippets. This protocol ensures that the        F.1   Construct Validity
skill representation is derived only from prior driving behav-     Construct validity measures whether the learned participant
ior and does not use information from the target coaching          embedding captures stable differences in participant skill
example.                                                           rather than transient trial-to-trial variation.
Silhouette score (↑). For the racing dataset, a subset of           Targeted Change Index (TCI ↑). Targeted Change Index
participants is labeled as novice or expert based on prior          evaluates whether intervening on a single latent subskill pro-
driving experience. We compute the silhouette score of the          duces selective behavioral changes.
learned participant embeddings using these labels. Higher              We perform counterfactual swaps of individual latent
values indicate that participants with similar expertise form       slices and measure the extent to which the resulting behav-
compact clusters that are well separated from participants of       ioral changes occur within trajectory features associated with
different skill levels.                                             the intervened subskill relative to unrelated features. Higher
   Because no equivalent expertise labels are available in the      values indicate more selective control of behavior with less
baseball dataset, this metric is omitted for that domain.           off-target interference (Schölkopf et al. 2021; Bengio et al.
                                                                    2019).
Test–retest similarity (↑). To evaluate temporal stability,
participant embeddings are independently estimated from             Relative Influence Ratio (RIR ↑). Some behavioral out-
two disjoint subsets of each participant’s observations. Con-       puts naturally depend on multiple subskills. Relative Influ-
struct stability is quantified as the cosine similarity between     ence Ratio measures the magnitude of behavioral change
these two embeddings. Higher similarity indicates that the          induced by perturbing each latent slice, allowing compar-
representation captures persistent participant characteristics      ison of the relative influence of different competencies on
rather than trial-specific behavior.                                shared trajectory features.
                                                                       For example, perturbing the control-input subskill should
                                                                    primarily influence steering, throttle, and braking behavior,
F.2   Predictive Utility                                            whereas perturbing the gaze subskill is expected to produce
Predictive utility evaluates whether the learned representa-        larger changes in vehicle position.
tion can be used to generate or predict participant behavior.
                                                                    F.4   Composite Scores
In-context behavior prediction (RMSE ↓). We first eval-
                                                                    To summarize overall performance, we compute one com-
uate prediction within the same behavioral context used to
                                                                    posite score for each desideratum.
infer participant skill. For racing, this corresponds to estimat-
                                                                       Within each desideratum, constituent metrics are first min–
ing a participant’s embedding from one track and predicting
                                                                    max normalized across all evaluated methods after correcting
trajectories on that same track. Lower reconstruction error
                                                                    for metric direction so that larger values always indicate bet-
indicates that the representation captures participant-specific
                                                                    ter performance. The normalized metrics are then summed
behavioral tendencies.
                                                                    to obtain a single composite score.
Out-of-context generalization (RMSE ↓). To evaluate                    Consequently, the maximum attainable composite equals
transfer, participant embeddings inferred from one driving          the number of metrics included within that desideratum. For
context are applied to previously unseen contexts. In the rac-      example, Predictive Utility combines two metrics, whereas
ing domain, this corresponds to predicting trajectories on          Disentanglement combines three. In the baseball domain,
different racetracks than those used to estimate the partici-       Construct Validity contains only test–retest similarity be-
pant embedding.                                                     cause expert/novice labels required for silhouette analysis
   Lower prediction error indicates that the representation         are unavailable.
captures stable behavioral skill that generalizes beyond the           These composite scores provide an overall comparison
specific conditions under which it was learned.                     while preserving the individual metrics reported in the main
                                                                    paper.
F.3   Disentanglement                                               F.5   DCI Disentanglement Analysis
Disentanglement evaluates whether individual latent subskill        As an additional point of comparison with prior disentan-
slices correspond to distinct, interpretable behavioral com-        glement literature, we evaluate the learned representations
petencies.                                                          using the Disentanglement, Completeness, and Informative-
                                                                    ness (DCI) framework (Eastwood and Williams 2018). DCI
Alignment Ratio (AR ↑). For each latent subskill slice              trains predictive models from the latent representation to the
  (k)
zs , we train a shallow linear probe to predict its associated      annotated factors and measures how concentrated the result-
behavioral metrics. Alignment Ratio measures how much               ing feature importance is across latent dimensions. High DCI
better the intended metrics are predicted relative to metrics       Disentanglement indicates that individual latent dimensions
belonging to other subskills.                                       primarily predict a single factor, while high Completeness
   High values indicate that each latent slice primarily en-        indicates that each factor is predicted primarily from a single
codes its designated behavioral competency while minimiz-           latent dimension.
ing cross-subskill leakage. Unlike unsupervised disentangle-           We report DCI as a complementary evaluation rather than
ment metrics, Alignment Ratio explicitly evaluates seman-           one of the primary metrics used throughout the paper. The
tic alignment using behaviorally grounded supervision and           objective of SAIL is to learn latent subskills that support se-
is inspired by the DCI framework (Eastwood and Williams             lective behavioral intervention and counterfactual behavior
2018).                                                              generation rather than maximizing statistical independence
        Method                  DCI Disentanglement ↑                     Objective                            Weight
        SimCLR                       0.082 ± 0.038                        Counterfactual subskill prediction    0.1
        Standard AE                  0.105 ± 0.030                        Original subskill prediction          0.1
        AE-LC                        0.102 ± 0.011                        Trajectory reconstruction             0.1
        β-VAE                        0.110 ± 0.015                        Trajectory normalization              0.1
        SAIL w/o CF                  0.131 ± 0.024                        Trajectory smoothness                 0.1
                                     0.147 ± 0.023                        Residual trial-time prediction        2.0
        SAIL w/o basis SAIL         0.199 ± 0.021                         Skill recovery                       0.001

Table 4: DCI Disentanglement on the racing domain (mean          Table 6: Objectives optimized in the racing configuration.
± standard deviation over five folds).

                                                                by DCI, is less pronounced.
          Method              DCI Disentanglement ↑
          SimCLR                  0.063 ± 0.022                             G     Implementation Details
          β-VAE                   0.069 ± 0.007
          Standard AE             0.071 ± 0.012                 This section summarizes the optimization settings, evalu-
          SAIL w/o basis          0.076 ± 0.015                 ation protocol, loss functions, and hyperparameters used
          SAIL w/o CF             0.081 ± 0.023                 throughout the experiments.
          SAIL                    0.091 ± 0.016
          AE-LC                  0.114 ± 0.024                  G.1    Evaluation Protocol
                                                                Unless otherwise stated, all experiments use participant-
Table 5: DCI Disentanglement on the baseball domain (mean       disjoint evaluation splits. Each participant and all associated
± standard deviation).                                          trajectories remain exclusively in either the training or eval-
                                                                uation set to prevent identity leakage.
                                                                   Cross-validation experiments use shuffled K-fold cross-
between latent variables. Consequently, our primary dis-        validation with random seed 42. For every fold, all trajecto-
entanglement metrics—Alignment Ratio, Targeted Change           ries associated with a participant are assigned to the same
Index (TCI), and Relative Influence Ratio (RIR)—directly        split.
evaluate the desired properties of the representation: seman-      For the baseball domain, participant-disjoint splits addi-
tic alignment with behaviorally grounded subskills, selective   tionally preserve both batting conditions and all synthetic
modification of generated behavior, and minimal unintended      augmentations within the same fold.
cross-subskill interference.
   Furthermore, the behavioral competencies considered in       G.2    Racing Implementation
both domains are naturally correlated. For example, im-         Training uses the Adam optimizer with learning rate 2 ×
provements in kinematic-chain timing often co-occur with        10−4 , weight decay 10−5 , training batch size 256, and evalu-
changes in pelvis and thigh pausing during batting, while       ation batch size 1. Models are trained for a maximum of 1200
driving competencies such as gaze behavior, vehicle han-        epochs using random seed 42 on an NVIDIA RTX PRO 6000
dling, and control inputs similarly exhibit behavioral depen-   Blackwell.
dence. These correlations reduce the degree to which la-
                                                                   The reported racing model optimizes the objectives sum-
tent dimensions can be statistically isolated, even when they
                                                                marized in Table 6.
support accurate and selective counterfactual interventions.
                                                                   Table 7 summarizes the principal architecture and opti-
We therefore interpret DCI as a useful measure of statis-
                                                                mization hyperparameters.
tical factorization that complements, rather than replaces,
intervention-based evaluations of disentanglement.
                                                                G.3    Baseball Implementation
   Tables 4 and 5 report DCI Disentanglement scores for all
evaluated methods.                                              Baseball models use the same optimizer and learning rate as
   In the racing domain, SAIL achieves the highest DCI Dis-     the racing experiments but are trained with a batch size of 30
entanglement score, improving from 0.147 for the MI base-       for a maximum of 2000 epochs.
line to 0.199. In the baseball domain, DCI improvements are        The optimization objectives are summarized in Table 8.
more modest, with the proposed method outperforming all            Table 9 summarizes the remaining implementation details.
representation-learning baselines except the linear autoen-
coder. This observation is consistent with the stronger cou-    G.4    Behavioral Effects of Subskill Interpolation
pling among baseball subskills, where improvements in one       Figure 3 illustrates how changing individual subskill repre-
competency naturally influence multiple related biomechan-      sentations affects predicted racing behavior. For each dis-
ical variables. Nevertheless, as demonstrated by the primary    played subskill, we interpolate its latent slice between the
intervention-based evaluations in the main paper, the learned   mean embeddings of low- and high-assessment training
representation supports selective counterfactual modification   groups, while holding the participant’s other slices and track
of behavior even when statistical factorization, as measured    context fixed. Reference endpoints are defined separately
 Hyperparameter               Value
 Skill dimension              12
 Subskill dimensions          2, 1, 2, 3, 3, 1
 Trajectory features          6
 Maximum track segments       10
 Points per segment           50
 Map encoding dimension       64
 Decoder hidden dimension     64
 Novice PCA components        6 per feature group
 Learning rate                2 × 10−4
 Weight decay                 10−5
 Training batch size          256
 Evaluation batch size        1
 Maximum epochs               1200
 Segment dropout              0.1
 Model dropout                0
 Counterfactual probability   0.2
 Embedding initialization     N (0, 0.1)
 Random seed                  42
 Hardware                     NVIDIA RTX PRO 6000 Blackwell      Hyperparameter                     Value
                                                                 Skill dimension                    7
          Table 7: Racing implementation details.                Subskill dimensions                3, 2, 2
                                                                 Trajectory features                7
                                                                 Trajectory length                  100
          Objective                            Weight            Segments per trial                 1
          Original subskill prediction          1.0              Batting contexts                   Tee, machine pitch
          Counterfactual subskill prediction    0.5              Novice PCA components              8 per feature
          Trajectory reconstruction             0.1              Context dimension                  1
          Trajectory normalization              0.1              Decoder hidden dimension           64
          Skill recovery                       0.001             Counterfactual encoder dimension   128
                                                                 Counterfactual encoder layers      3
                                                                 Skill recovery encoder layers      2
Table 8: Objectives optimized in the baseball configuration.     Attention heads                    4
                                                                 Learning rate                      2 × 10−4
                                                                 Weight decay                       10−5
within each training fold. The curves show participant-          Training batch size                30
average changes relative to the low-assessment endpoint          Evaluation batch size              1
(α = 0), pooled over 78 held-out participants across five        Maximum epochs                     2000
folds. We examine two track regions: region A (s = 436–          Model dropout                      0
570 m) and region B around corner 7 (s = 1693–1901 m).           Segment dropout                    0.1
   The interpolations produce graded, spatially structured       Embedding initialization           N (0, 0.1)
changes, with different response profiles across subskills.      Random seed                        42
In region A, the physical and gaze sweeps produce larger
average increases in speed and throttle than the vehicle-            Table 9: Baseball implementation details.
handling sweep. Vehicle handling instead produces a pro-
nounced change in the lateral-offset profile, transitioning
from positive displacement early in the region to negative
displacement later, while its speed effect remains compara-
tively small. The know-how and input sweeps also alter lat-
eral placement, with effects that vary along the track. These
results show that the influence of a slice depends on both the
behavioral channel and the location being evaluated.
Figure 3: Participant-average changes in predicted racing behavior during subskill interpolation in regions A and B. Rows
identify the swept subskill; columns show changes in speed, lateral offset, throttle, brake, and steering within each region. Color
indicates interpolation from the low-assessment training-group mean (light, α = 0) to the high-assessment training-group mean
(dark, α = 1), with all other latent slices and context fixed. Changes are measured relative to the low-assessment prediction
and averaged over 78 held-out participants across five folds, using fold-specific reference endpoints. Vertical scales are shared
across rows within each column. Throttle and brake use raw 0–1 units; steering uses raw units.
