<!-- source: library/preprints/arXiv/2026/2026 - DreamTeam4D Collaborative Motion Understanding via Forecasting - Wu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.27848 -->
<!-- authors: Chi Hsuan Wu, Kumar Ashutosh, Arjun Somayazulu, Katie Swisher, Karthik Balasubramanian, Rathish Mohan, Georgios Pavlakos, Kristen Grauman -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# DreamTeam4D: Collaborative Motion Understanding via Forecasting

                                                  DreamTeam4D: Collaborative Motion Understanding via Forecasting
                                                           Chi Hsuan Wu1 , Kumar Ashutosh1 , Arjun Somayazulu1 , Katie Swisher2
                                                     Karthik Balasubramanian2 , Rathish Mohan2 , Georgios Pavlakos1 , Kristen Grauman1
                                                                        University of Texas at Austin1 , Amazon2

                                                                     Abstract
                                            Understanding collaborative group behavior is essential
                                         for AI agents to anticipate how to respond to one another
                                         and optimize team coordination. Whereas existing work
arXiv:2612.27848v1 [cs.CV] 17 Dec 2026




                                         focuses on pedestrian trajectories or specific dyadic (two-                                                Forecast

                                         person) interactions, understanding collaborative behav-
                                         ior entails distinct challenges in modeling dynamic motion                        Observation                                Future
                                         dependencies and role-specific decisions. To address this
                                                                                                                                 Collaborative Group Behavior Understanding
                                         gap, we formulate a self-supervised forecasting objective
                                         for multi-person collaboration understanding. Given 3D                            Common interactions and               Identify interacting partners
                                                                                                                           strategies                            in the group
                                         body motion histories, our framework jointly models body
                                         pose, trajectory, and attention to forecast both group mo-                        Recognize and preserve                Recognize and preserve
                                                                                                                           group pattern                         role behavior
                                         tion and individual reactions. Experiments on six datasets
                                         across three diverse collaborative domains—team sports,                Figure 1. Collaborative behavior understanding. Collaboration
                                         group dance, and shared-space everyday activities—show                 involves shared techniques, interaction partners, group patterns,
                                         that our approach reduces forecasting error 9%-32% over                and role-specific movements. For example, a basketball player
                                         the strongest method, while handling densely interactive               (pink) may initiate a drive, and other players (cyan, red) may move
                                         scenes with two to 22 people. Beyond forecasting, our                  closer to defend. We show that motion forecasting as a learning
                                         model enables analysis of team skill and playing style, role-          objective drives understanding of group collaboration, across do-
                                         dependent actions, and group-level coordination patterns—              mains like sports, dance, and shared-space everyday activities.
                                         demonstrating how motion prediction can unlock richer un-
                                                                                                                derstanding, where people coordinate their actions toward
                                         derstanding of collaborative behavior.
                                                                                                                shared goals. Existing multi-person motion research fo-
                                                                                                                cuses on non-collaborative social interactions [32, 51, 68,
                                         1. Introduction                                                        69, 100] and crowd behavior [2, 26, 33, 65, 86, 95], while
                                         People interact with one another every day, from casual con-           existing work on collaborative human behavior remains
                                         versations to collaborative activities such as team sports,            limited to dyadic (two-person) interactions [10, 13, 20, 22,
                                         construction work, and cooking in fine dining kitchens. Un-            28, 46, 85, 91]. In larger collaborating groups, modeling
                                         derstanding multi-person collaborative scenes with dense               motion dependencies becomes more challenging because
                                         interactions requires reasoning about each person’s behav-             people coordinate with shifting interaction partners, bal-
                                         ior in relation to their role, shared intention, and interac-          ancing individual and shared goals according to their roles
                                         tion partners. Imagine a ball handler surveying the court,             and group strategies. Capturing these dependencies requires
                                         spotting a teammate stepping up to set a screen, and initiat-          anticipating how one person’s actions shape others’ subse-
                                         ing a pick-and-roll. Similarly, chefs in a kitchen anticipate          quent movements.
                                         one another’s movements and coordinate tasks to prepare a                 Our key insight is that forecasting group motion provides
                                         dish together. Such collaboration requires people to con-              a self-supervised learning objective for collaborative behav-
                                         tinuously perceive the evolving situation, select whom to              ior understanding. A forecasting model must infer potential
                                         interact with, and plan their next move according to their             strategies, individual roles, and coordination patterns from
                                         roles and group style. Learning to model these interdepen-             people’s motion—and translate these understandings to pre-
                                         dent behaviors would enable applications such as tactical              dict future motions. Hence, a forecasting objective stands to
                                         analysis in team sports, coordination assessment in surgical           elicit the influential factors in group collaboration, without
                                         teams, and human-robot collaboration.                                  explicit supervision for them.
                                            In this work, we study collaborative group behavior un-                To realize this core insight, we introduce DreamTeam4D,
                                                                                                                which contributes to learning collaborative behavior from
                                           1 Project page: https://vision.cs.utexas.edu/projects/DreamTeam4D/   video in four ways. First, we formulate a learning objec-
tive that given observed 3D motion histories, performs (1)       and inferring shared attention targets [75]. Motion fore-
joint motion forecasting, predicting future body poses and       casting has been studied for individuals [3, 6, 58, 102],
trajectories for all individuals, and (2) action-conditioned     while multi-person motion generation and forecasting ad-
reaction prediction, predicting the future motion of the re-     dress behaviors in social [17, 18, 51, 80, 88, 93, 105] and
maining individuals given any one person’s hypothetical          crowd scenes [2, 26, 33]. These include motion genera-
motion. Second, we introduce a forecasting model that in-        tion conditioned on text [32, 43, 67, 68, 83, 101], another
tegrates body pose, trajectory, and human attention to cap-      person’s actions [23, 24, 34, 50, 92, 98], and conversa-
ture evolving interaction dependencies and supports action-      tion [1, 52]. Another line of work studies collaborative
conditioned reaction forecasting. Our model observes the         scenarios such as object handover [85], object rearrange-
3D motion histories of all subjects, including their body        ment [13, 28, 31, 46, 91], and learning from the egocentric
poses and ground plane trajectories, and predicts their fu-      view [10, 22], but remains limited to dyadic interactions.
ture 3D motions without RGB input (see Fig. 1). Notably,         Other multi-agent methods study motion planning [108]
by representing who is looking at whom, our model cap-           and task completion in simulation [20, 45], rather than un-
tures roles and group-level patterns without explicit super-     derstanding collaboration from real human behavior.
vision for these attributes. Third, we develop a pipeline that       Despite these advances, forecasting motion in densely
goes beyond 2D point-based team sports tracking [74, 96] to      collaborating groups remains underexplored. Group collab-
reconstruct full-body 3D multi-person motion in shared co-       oration requires anticipating complementary actions shaped
ordinates from in-the-wild sports broadcast video [42, 55],      by individual roles and shared goals. As the number of par-
yielding 200+ individual-hours across basketball and soc-        ticipants grows, models must identify relevant interaction
cer, about 15 times the volume of the previous largest team-     partners and track their changing influence beyond spatial
sport 3D pose dataset [35], which covers only soccer. Fi-        proximity. Capturing these complex interactions requires
nally, we show how our model unlocks multiple compelling         more than global attention [33, 50, 105] or trajectory sim-
tasks—capturing team-level skill and style of play, inter-       ilarity [59]. We study collaborative motion understanding
person roles and relationships, and group-level spatial coor-    through forecasting under these evolving dependencies.
dination and movement synchrony. In this way, we advance             Team sports. In team sports, researchers have stud-
multi-person video models beyond raw forecasting to actual       ied strategic understanding [40, 56, 107], game state re-
collaboration understanding.                                     construction [12, 35, 53, 74], commentary generation [96],
    We evaluate our method across three distinct collabora-      multi-person tracking [11, 29], group action recogni-
tive domains, using six challenging datasets covering bas-       tion [79], and action quality assessment [104]. For fore-
ketball [42, 55, 107], soccer [35, 42], group dance [37], and    casting tasks, the lack of 3D data has led existing research to
group interactions in an office kitchen [78]. Our experi-        be limited to 2D point-based (ground plane position) fore-
ments consider interactions between as few as two people         casting [19, 27, 48, 77, 94], which omits the effect of body
(e.g., a synchronized Zumba duet) and as many as 22 peo-         poses on coordinating motion. SVI-Bench [56] introduces
ple simultaneously (e.g., two soccer teams). Compared with       benchmarks for understanding causal events in team sport
the strongest baseline, our model improves motion forecast-      videos and 2D player pixel inpainting, and shows that gen-
ing error by 9% for joint forecasting and 32% for action-        erating coherent gameplay remains challenging for current
conditioned reaction prediction. Beyond accuracy, down-          video generation models [41, 81, 82]. Its focus on pixel gen-
stream analyses show that our learned motion representa-         eration complements our study of modeling mutual interac-
tions and forecasts automatically recover role relationships     tions through 3D body motion. Social-CH [107] forecasts
and group structure—for example, discerning the differ-          the body motion of five players performing a single basket-
ences between college versus pro style of play, or capturing     ball drill, whereas we examine more diverse behaviors, as
flow and formation change in dance. We will share all data,      well as the roles and decisions underlying coordination. We
code, and models.                                                study collaborative motion across team sports, group dance,
    Overall, this work offers the first comprehensive study      and kitchen activities, and analyze if models capture team
of collaborative group motion from video, establishes mo-        relationships, group styles, and coordination patterns.
tion forecasting as a powerful learning objective thereof,
and lays a foundation for AI systems that understand how             Group-level behavior patterns. Beyond predicting how
humans achieve shared goals in the physical world.               people move, another line of work analyzes group behav-
                                                                 ioral patterns. Prior work examines individual motion di-
2. Related work                                                  versity in the group [36], stylistic consistency across peo-
                                                                 ple [84], collectiveness and conflict in crowds [70, 106],
Multi-person interactions. Multi-person motion under-            and soccer team identification using match statistics, ball
standing focuses on identifying whom a person is interact-       possession, and player location distributions [9]. Other
ing with [16, 54], understanding group events [40, 56, 79],      work extends single-person skill assessment [4, 14, 57, 61,
 Observed motion Sobs      Attention-guided interaction encoder                 Positions P, Head-facing H                                                                                 Head-facing hi




                                                                                                                                 Directional branch
                                         E                           M                                                    Z
                                                                                Attention-guided
                                                   Temporal                                             Temporal
                              MLP                                                Cross-subject                     pool
                                                  Transformer                                          Transformer
                                                                                   Interaction
                                                      Epre                                C                  Epost                                    Aij = cos(hi, qj − qi)                          Subject i
                                                                                                                                                      Aligned with head-facing → more attended

                                                                        Memory Z
                                                                          Autoregressive decoder         Future motion Ŝfuture
   G                                K                                                         Δŝt+1




                                                                                                                                 Local branch
                                                 Attention-guided
           Temporal Self- &                                                  CVAE &
                                                  Cross-subject
            Cross-attention                                                   MLP
                                                    Interaction
                  Ds                                    Dc                     DR
                                                                                                                                                                                                      ⋯ Distance Dij
            Append next-frame prediction (subject p uses G̃ p for reaction forecasting)                                                                Position qi                                    Closer → more attended



Figure 2. Model architecture. We encode temporal and cross-subject dependencies from poses, trajectories, and human attention, then au-
toregressively forecast each subject’s motion. Attention-guided cross-subject interaction uses a directional branch from attention alignment
to identify potential interaction partners and a local branch for spatial proximity. Action-conditioned reaction prediction is directly enabled
by replacing a player’s predicted motion with the hypothetical motion—“what if they did this?”— before predicting the next frame.

87, 90] to group-level skills, focusing on formation neat-                                              such that Sˆ︁future ∼ Sfuture . For conditional reaction pre-
ness [8, 89, 104]. While prior work characterizes observed                                              diction, we additionally learn a simulation function Fs that
behavior, we show that our model’s motion forecasting cap-                                              takes the observed histories and player p’s ground-truth fu-
tures individual roles and unexplored group-level patterns,                                             ture motion spfuture = (spτ )Tτ =T+t
                                                                                                                                             +1 as input and predicts the
revealing group structure through prediction.                                                           future motion of all remaining players:
                                                                                                                                                 (︂{︁ }︁ )︂T +t
3. Method                                                                                                        \p
                                                                                                              Sˆ︁future = Fs (Sobs , spfuture ) = ŝiτ i̸=p
                                                                                                                                                                                                            τ =T +1
We introduce DreamTeam4D, a framework for collaborative
                                                                                                        This variant is valuable for decision-making: given the
group behavior understanding, encompassing the problem
                                                                                                        group’s behaviors so far, what would be the effects on the
formulation (Sec. 3.1), forecasting model (Sec. 3.2), group
                                                                                                        rest of the group if person p takes a given action? We use
behavior analyses (Sec. 3.3), and a data pipeline for recon-
                                                                                                        a single fixed SMPL [47] shape parameter β 0 for all sub-
structing 4D motion from sports broadcast videos (Sec. 3.4).
                                                                                                        jects, reflecting that specific individual body shape plays a
We focus on collaborative group activities where individu-
                                                                                                        minimal role in the collaborative behavior.
als continually adapt their movements to one another for
                                                                                                           Our pose-centric representation captures subjects’ artic-
the shared goal. These include team sports, where play-
                                                                                                        ulated motion, spatial relationships, and attention, abstract-
ers adapt complementary actions to evolving plays; group
                                                                                                        ing away visual details such as individual appearance, light-
dance, where dancers maintain rhythmic synchrony and col-
                                                                                                        ing, and background clutter. Although RGB cues can in-
lective formations; and shared-space everyday activities,
                                                                                                        form motion, reasoning in a shared 3D motion space avoids
where people coordinate their use of shared resources. Our
                                                                                                        the cost of pixel-level generation and allows the model to
scope centers on pose and motion dependencies, rather than
                                                                                                        focus on the evolving dependencies among subjects’ poses
object manipulation or pedestrian navigation.
                                                                                                        and trajectories. In sports specifically, while ball position is
3.1. Motion Forecasting in Collaborative Scenes                                                         ostensibly an important cue, recent work shows that player-
Given T frames of observed motion s1:T from N subjects                                                  centric information can recover ball location without ex-
in a collaborative scene, our goal is to jointly forecast their                                         plicit tracking [7, 60], supporting our design choice.
motion sT :T +t over the next t frames. In a shared coordi-                                             3.2. Learning Motion Forecasting
nate system, we represent subject i at timestamp τ using
SMPL [47] parameters siτ = (θ iτ , piτ ), where θ iτ denotes                                            Next, we introduce our approach to learning F and Fs . As
the 6D rotations for the 24 body joints, including global                                               shown in Fig. 2, we design an attention-guided interaction
root orientation, and piτ ∈ R3 denotes the global root trans-                                           module for the encoder and the decoder that jointly mod-
lation. In detail, given the observed motion histories                                                  els pose, trajectory, and human attention to capture behav-
                            (︂{︁ }︁N )︂T                                                                iorally relevant dependencies for autoregressive forecasting.
                    Sobs = siτ i=1         ,                                                            Attention-guided interaction encoder. At   (︁ each )︁frame τ ,
                                                         τ =1
                                                                                                        we encode subject i’s state with eiτ = fm θ iτ , piτ , where
we aim to learn a forecasting function F that jointly predicts                                          fm is a MLP. Next, we apply a temporal transformer Epre
all players’ future motion:                                                                             with positional embeddings to each subject’s sequence, fol-
                                (︂{︁ }︁N )︂T +t                                                         lowed by an attention-guided cross-subject interaction mod-
         Sˆ︁future = F(Sobs ) = ŝiτ i=1            ,                                                   ule C that exchanges information among subjects using
                                                                    τ =T +1
head-facing directions as a representation of human atten-                      Decoding future motion. We generate future motions au-
tion.1 Lastly, another temporal transformer Epost aggregates                    toregressively. For each subject and at step t, we project
these interaction-aware features over time:                                     and fuse ŝit and ∆ŝit into a decoder token. We append this
                                                                                token to the generated token sequence Gi and add tempo-
         M = Epre (E),             U = Epost (C(M, P, H)) .                     ral positional encodings. The decoder Ds applies temporal
                                                                                self-attention to Gi and cross-attention to the memory Zi :
Here, E = {eiτ }N,T
                  i=1,τ =1 is the motion embeddings, P is the
                                                                                                      Ki = Ds Gi , Zi .
                                                                                                                (︁      )︁
subject trajectories, and H collects observed head-facing di-
rections. For each subject, we construct decoder memory Zi
                                                                                Next, K passes through a attention-guided module Dc
by temporally pooling features from Ui and appending its
                                                                                to exchange information among subjects, followed by a
last valid feature as an additional token.
                                                                                CVAE [73] and a MLP DR to predict the next frame.
Attention-guided cross-subject interaction. Subjects’
motions depend on both nearby subjects and those they at-                                     ∆ŝt+1 = DR (CV AE(Dc (K))).
tend to. We model human attention using head-facing direc-                         This decoding sequence mirrors an observe–interact–act
tion, indicating whom subjects may perceive and respond                         process in which subjects draw past observations, selec-
to. This guides the model to identify behaviorally relevant                     tively attend to others, and predict their next actions.
dependencies even among many interacting subjects.
                                                                                Action-conditioned reaction prediction. We learn Fs
   In detail, C encodes the motion features M using a lo-
                                                                                by prompting F with a chosen subject p. At each de-
cal branch that emphasizes spatial proximity, and a direc-
                                                                                coding step, we replace subject p’s predicted pose and
tional branch that emphasizes subjects aligned with the ob-
                                                                                translation Gp with hypothetical motion G̃p before con-
server’s attention direction. Let qi ∈ R2 and hi ∈ R2
                                                                                structing subsequent decoder tokens and interaction ge-
denote player i’s horizontal root position and head-facing
                                                                                ometry. This enables action-conditioned forecasting of
direction derived from SMPL [47]. We define the pairwise
                                                                                the remaining subjects without additional training. In
distance, human attention alignment, and relative-position
matrices D, A, R ∈ RN ×N with entries Dij = ∥qj −qi ∥2 ,                                             T       ∑︁most attended subject p =
                                                                                the experiment, we∑︁select the
                                                                                arg maxj∈{1,...,N } τ =T −4 i̸=j Aτij by aggregating hu-
Aij = cossim(hi , qj − qi ), and Rij = fq (qj − qi ),
                                                                                man attention alignment. See Supp. for selection rationale.
where fq is a linear projection. Next, the network attention
weights for the local and directional branches are                              Training objectives. We supervise predicted pose param-
                                                                                eters and root translations with separate MSE losses, Lθ
                 (︂       √                  )︂
                                                                                and Ltr , respectively. Root translations are normalized by
           αl = σ Ql K⊤              2    2
                      l / d + R − D /(2ℓ ) ,
                                                                                subtracting a common scene center and dividing by fixed
                 (︂       √               )︂
           αp = σ Qp K⊤                                                         coordinate scales. We additionally convert predicted and
                       p / d + β1 A − β2 D .
                                                                                ground-truth poses into 3D joints using the shared shape pa-
                                                                                rameter β 0 with SMPL [47]. The joint loss Ljoint measures
Here, σ denotes softmax over subjects, and D2 denotes
                                                                                the MSE between their pelvis-relative joint positions. All
elementwise squaring. Qb , Kb ∈ RN ×d are obtained
                                                                                reconstruction losses are averaged over valid targets. We
through separate learned projections for b ∈ {l, p}. We
                                                                                regularize the CVAE [73] posterior toward its conditional
omit attention-head indices for clarity. ℓ, β1 , and β2 are
                                                                                prior using KL divergence, accumulated across decoder lay-
positive learnable parameters. Each branch aggregates its
                                                                                ers and rollout steps. The overall objective is
value features using the corresponding attention weights
as Cb = αb Vb , where Vb is obtained through separate                                   L = λθ Lθ + λtr Ltr + λj Ljoint + λKL LKL ,
learned projections of the subjects’ motion features. This
yields the local context cl,i and directional context cp,i . We                 where (λθ , λtr , λj , λKL ) are the loss weights.
fuse these contexts with the subject’s own motion feature:
                                                                                3.3. Downstream analyses
                i              i            i    l,i    p,i
                          (︁           (︁                     )︁)︁
            m = LN m + fs m ∥ c ∥ c                                  .          We introduce two analyses to assess the model’s under-
                                                                                standing of collaborative motion.
where fs is the linear projection, and LN denotes layer nor-
                                                                                Group style and coordination. We analyze whether the
malization. The fused feature captures the subject’s own
                                                                                model captures group-level patterns in basketball and group
motion together with interactions informed by spatial prox-
                                                                                dance. For basketball, we examine whether the learned rep-
imity and human attention cues.
    1 While head orientation cannot capture precise eye gaze, it is a well-     resentations capture group-level skill patterns by training a
established marker of visual attention, particularly for identifying interac-   linear probe on the frozen features to classify professional
tion partners and coarse attentional targets in context [5, 62, 76].            (NBA) versus collegiate (NCAA) play. We also test whether
forecasts preserve these distinctive patterns. For each ar-       Dataset             Indiv.-hrs    Seq.   People Domain
chitecture, we train separate NBA and NCAA forecasters            BASKET [55]           151.0      7,226 9.4 (10) Basketball
using 6 seconds to predict the next 2 seconds. A classi-          AIOZ-GDANCE [37]      60.5       1,582   3.7 (7) Group dance
fier identifies the league from latent-space differences be-      MultiSports [42]      57.0       1,277 10.5 (20) Basketball, soccer
tween each model’s forecast and the ground-truth future,          HiK [78]               22.0         4† 8.8 (16) Resource sharing
essentially computing the likelihood for each cross-team          WorldPose [35]         13.4         89 19.5 (22) Soccer
skill style. Inspired by prior work [37, 38] in group dance,      Wusi [107]              3.3        318   5.0 (5) Basketball drill
we analyze whether forecasts reproduce ground-truth group         Table 1. Dataset statistics. Individual-hours sum valid subject
dynamics using two measures: formation change accuracy,           motion durations. People: mean (max) subjects per scene. † Four
the percentage of subject pairs correctly classified as ap-       continuous recordings sampled into 8-second windows.
proaching, stable, or separating based on their pairwise dis-
tance changes; and movement direction similarity, the co-         4. Experiment
sine similarity between predicted and ground-truth motion         We describe the experimental setup, present quantitative
directions relative to the group center. See Supp. for details.   and qualitative results, and show the analyses.
Relational roles. Team affiliation provides a concrete in-
                                                                  Datasets. We evaluate on 6 datasets summarized in Ta-
stance of relational roles, distinguishing potential collabo-
                                                                  ble 1. We reconstruct motion from BASKET [55]’s
rators from opponents. Although jersey appearance can re-
                                                                  NBA/NCAA 8-second clips and MultiSports [42] (508 bas-
veal affiliation, identifying teams from motion alone tests
                                                                  ketball and 769 soccer) using our pipeline in Sec. 3.4.
whether a model captures behavioral cues about who acts
                                                                  We use the provided pose reconstructions in World-
together. We assess whether learned representations encode
                                                                  Pose [35], Human-in-Kitchens (HiK) [78], Wusi [107],
these relationships and forecasts preserve them. To eval-
                                                                  AIOZ-GDANCE [37]. For HiK, we retain active scenes
uate representations, we linear probe each model’s frozen
                                                                  with at least six people, and construct 8-second windows.
features for pairwise player team prediction. To evaluate
                                                                  For all datasets, we split the data at the video level to pre-
forecasts, we train a pairwise team classifier on real-motion
                                                                  vent overlap between splits. See Supp. for details.
segments, apply it to models’ forecasts, and use spectral
clustering to partition players to two teams. We trained the      Baselines. We compare with state-of-the-art methods in
model on pseudo team labels from GPT-4o [30]. Both eval-          motion forecasting [33, 99, 105, 107], multi-person inter-
uations use only motion features without RGB input, and           action generation [50, 100], and trajectory prediction [48]
are evaluated on manually labeled test set. See Supp.             in crowd navigation, social, dance, and sports. These meth-
                                                                  ods support variable numbers of subjects and can be directly
3.4. DreamTeam4D dataset                                          evaluated on diverse multi-person scenes.
We introduce a pipeline that reconstructs multi-person            • Traj2Pose [33], EMPMP [105], ST-MoE [99]: These
SMPL [47] motion in shared coordinates from monocular               methods model spatial and temporal dependencies be-
sport broadcasts to build DreamTeam4D-dataset. To our               tween subjects. Traj2Pose decouples trajectory and pose
knowledge, it is the first training-free pipeline for multi-        modeling, EMPMP combines individual temporal encod-
person reconstruction from monocular sport broadcasts.              ing with cross-subject spatial interactions, and ST-MoE
Unlike existing reconstruction methods [97, 103] that do not        adaptively combines four Mamba [25]-based experts cap-
follow court geometry, our pipeline uses sports-field cues to       turing different spatial and temporal dependencies.
align motion in shared coordinates relative to goals, hoops,      • Social-CH [107]: The method forecasts motion through
and court markings. We stabilize framewise landmark de-             recursively conditioning each subject’s predictions on
tections [53, 66] through point tracking with RoMa [15] and         others’ predicted actions. It is trained by combining be-
SAM2 [64], and estimate image-to-field homographies. We             havioral cloning and adversarial imitation learning.
track players with Deep-EIoU [29], reconstruct SMPL [47]          • MAGNet [50]: The method generates multi-person mo-
motion with WHAM [72], and transform reconstructions                tion with a diffusion forcing transformer to select motion
into shared field coordinates using homographies. We fil-           tokens. We set the window to 200 frames and use the joint
ter unreliable reconstructions based on landmark stability,         prediction sampling strategy for the last 50 frames. To
homography consistency, motion continuity, etc. Applied             account for its stochastic nature, we generate five predic-
to basketball and soccer scenes [42, 55], our pipeline yields       tions per input and select the closest to the ground truth.
200+ individual-hours of motion and ∼ 8.5k sequences.             • SocialGen [100]: The method discretizes motion and
On WorldPose [35], our pipeline reduces reconstruction er-          spatial relation into tokens then feeds the observation to
ror by 52% over GLAMR [103], whose estimates serve as               an LLM [63] to predict future tokens.
evaluation targets in prior work [39, 44, 49], ensuring the       • SocialMamba [48]: The state-of-the-art 2D point-based
data is sound for quantitative evaluation. See Supp.                forecasting model on the NBA trajectory benchmark [21].
                                                      Basket [55]       MultiSports [42]     WorldPose [35]         GDance [37]              HiK [78]                 Wusi [107]
                        Method
                                                WM↓      PA↓    ADE↓ WM↓      PA↓    ADE↓ WM↓      PA↓     ADE↓ WM↓     PA↓     ADE↓ WM↓       PA↓      ADE↓ WM↓         PA↓    ADE↓
                        SocialGen [100]         1261    100.5   1.23   891    84.9   0.85   2416   107.5   2.41   253   119.3   0.17   387    101.7     0.33   472      111.5 0.39
                        Traj2Pose [33]          1247     83.3   1.22   879    59.4   0.85   1784   67.7†   1.77   214    83.0   0.17   403    59.5      0.38   414       96.8 0.37
                        MAGNet [50]             1092    102.0   1.06   923    76.9   0.89   1436   88.3    1.42   248   105.2   0.19   421    75.0      0.40   542      112.3 0.47
    Group forecasting




                        Social-CH [107]         1081     85.2   1.05   767    60.1   0.74   1465    71.6   1.45   255    83.5   0.22   302    62.0      0.28   294†     87.7 0.25†
                        EMPMP [105]             1031     82.4   1.00   814    60.7   0.79   1566    71.5   1.55   323    79.7   0.30   283    56.9      0.26   361       98.3 0.31
                        ST-MoE [99]             1019     85.3   0.99   792    63.1   0.76   2742   102.1   2.73   347    98.3   0.31   277    58.8      0.26   380      102.7 0.33
                        SocialMamba [48]        N/A      N/A    1.55   N/A    N/A    1.09   N/A     N/A    1.58   N/A    N/A    0.28   N/A     N/A      0.40   N/A       N/A  0.69
                        Ours                    888      79.1   0.86   722    58.6   0.69   1306   69.7    1.29   181   78.8    0.14   258     56.2     0.24   282       76.8      0.24
                         w/o directional att.   946      80.8   0.92   754    59.8   0.73   1666   70.7    1.65   185   83.1    0.14   303     62.3     0.28   307       83.9      0.27
                         w/o local att.         955      82.6   0.93   746    59.6   0.72   1471   68.0    1.46   183   83.4    0.14   291     63.2     0.27   310       83.6      0.27
                         w/o human att.         998      82.6   0.97   787    61.1   0.76   1534   75.5    1.51   189   84.0    0.14   272     62.5     0.25   311       86.1      0.27
Action-conditioned




                        MAGNet [50]             1265    105.7   1.23   1343   98.8   1.31   1668   95.7    1.66   245   95.5    0.19   398    77.2      0.37   532      113.2      0.47
                        SocialGen [100]         1247     97.4   1.22   1203   91.8   1.16   1221   90.3    1.18   270   114     0.19   383    107.3     0.33   452      107.0      0.38
     reactions




                        Ours                    906     82.8    0.88   859    74.7   0.82    788   67.7    0.77   185   78.3    0.14   242    56.1      0.22   274      76.6       0.24
                         w/o directional att.   934     79.6    0.91   868    75.9   0.84   1142   68.2    1.13   199   82.8    0.15   301    62.0      0.28   312       85.2      0.27
                         w/o local att.         932     81.2    0.91   869    75.5   0.84    956   65.5    0.94   198   82.8    0.15   291    62.9      0.27   311       84.6      0.27
                         w/o human att.         957     85.0    0.93   900    76.5   0.87    872   68.4    0.85   205   84.7    0.16   245    58.4      0.22   296      81.3       0.26

Table 2. Multi-person motion forecasting results. We evaluate group forecasting and action-conditioned reaction forecasting. Improve-
ments are significant in 141/144 baseline comparisons (p < 0.05; test details in supplementary). † denotes nonsignificant comparisons.
WM: WMPJPE (mm); PA: PA-MPJPE (mm); ADE(m). Bold and underline indicate the best and second-best values in each section. Only
MAGNet and SocialGen support the reaction prediction setting, hence fewer rows for that block.

   We adapt full-body baselines to use the same observed                                               (WMPJPE) without alignment, which jointly reflects the
motion histories and prediction horizon, and train them                                                motion and trajectory accuracy. To separately assess pose
from scratch using the same training protocol as our model.                                            and trajectories, we report Procrustes-aligned MPJPE (PA-
Since SocialMamba [48] predicts only player positions, we                                              MPJPE) for pose, and average displacement error (ADE)
evaluate it on trajectory metrics. For our model, we use the                                           for trajectories, following [48]. In reaction forecasting, the
mean of the CVAE prior for a single deterministic inference.                                           prompted subject is excluded from the evaluation. Due to
We evaluate three ablated variants where w/o human att.                                                space limits, we report MPJPE and final displacement error
replaces our human attention-guided module with standard                                               in Supp.; trends are similar.
self-attention. For action-conditioned reaction forecasting,
MAGNet [50] supports this conditional generation via its                                               Results. Table 2 (top) reports forecasting results on six
partner prediction sampling. We retrain SocialGen [100] by                                             datasets across 3 domains. Our method achieves the low-
adding the prompted player to its observation. The remain-                                             est WMPJPE and ADE on all six datasets with aver-
ing baselines do not directly support this setting.                                                    age relative reductions of 9% and 9.7%, respectively. In
                                                                                                       particular, interaction generation methods (MAGNet [50]
Implementation. We forecast t = 50 frames from T = 150                                                 and SocialGen [100]) consistently exhibit higher PA-
observed frames at 25 fps. For team sports, we normal-                                                 MPJPE and fail to capture collaborative pose dependen-
ize subject translations by court dimensions and horizon-                                              cies. Forecasting methods (ST-MoE [99], EMPMP [105],
tally flip the court with probability 0.5 during training. Epre                                        and Traj2Pose [33]) achieve better pose accuracy but higher
and Epost have 3 and 4 layers, respectively, with hidden                                               trajectory errors, suggesting limitations in learning motion
size 512. We temporally pool U with stride 4. The de-                                                  in large group. Social-Mamba [48] also exhibits high errors,
coder uses a 32-dim CVAE [73] latent space. All atten-                                                 suggesting that trajectory information alone is insufficient.
tion modules have 8 heads. We initialize (ℓ, β1 , β2 ) =                                                   Table 2 (bottom) reports action-conditioned reaction pre-
(1.0, 1.0, 0.1) and train the model for 30 epochs on Mul-                                              diction results. Our model consistently outperforms MAG-
tiSports [42], WorldPose [35], AIOZ-GDANCE [37], and                                                   Net [50] and SocialGen [100], reducing WMPJPE by aver-
Human-in-Kitchen [78], and 60 epochs on BASKET [55]                                                    age 32% relatively. These highlight our model’s ability to
and Wusi [107], using AdamW with batch size 8 and cosine                                               predict others’ reactions by capturing motion dependencies
learning-rate decay from 10−4 to 10−5 . Loss weights are                                               with the prompted subject.
λθ = λj = 1, λtr = 10, and λKL = 10−3 . For each dataset,                                                  Notably, incorporating human attention reduces WM-
we obtain the shared shape parameter β 0 by averaging the                                              PJPE by an average of 8.8% for group forecasting and
SMPL [47] shape parameters across subjects. All models                                                 6.3% for reactions compared with unguided self-attention,
are trained on 8 NVIDIA Quadro RTX 6000 GPUs.                                                          and consistently improves all three metrics. Our model
Metrics. We report world mean per-joint position error                                                 also reduces group forecasting WMPJPE by 22.8% on av-
          Observation 6s                           Future 2s (GT)                       Ours                                  Baseline
                                                                                                                 T2P




 Observation: Light blue sets a screen on green to free purple.        Ours: Successfully predicts the pick-and-roll movements.
 Future GT: Light blue rolls, purple drives; pink and green defend.    T2P: Motion gets stuck for all players.
                                                                                                                  MAGNet




                                                                             Prompt: red's real motion                 Prompt: red's real motion

 Observation: Red raises a hand and runs to take the throw-in.         Ours: Dark blue keeps following red, and the others move right.
 Future GT: All players move right; dark blue follows red.             MAGNET: Dark blue breaks away from red; the others scatter.
                                                                                                                  MAGNet




 Observation: The dancers shift their bodies sideways.                 Ours: The dancers shift their bodies to their right.
 Future GT: The dancers shift their bodies to their right.             MAGNET: The dancers face the wrong direction.
                                                                                                                 SocialGen




 Observation: Yellow walks to the sink as green moves away.            Ours: Yellow moves into green’s spot, as in GT.
 Future GT: Yellow takes green’s spot; green keeps moving.             SocialGen: Yellow stays near its starting point.

   Future GT 2s                            Ours                          Future GT 2s                            Ours




 Failure: The predicted blue player does not take the shot.            Failure: The predicted pink player misses the sharp turn.

Figure 3. Qualitative results for collaborative motion forecasting. Across multiple domains, our model forecasts trajectories and body
poses that more closely match the ground truth than prior methods, capturing movements such as running and dribbling. The last row
presents two failure cases that highlight the challenges of anticipating individual decisions. The kitchen objects in the forth row are shown
for visualization but not used by the model. See video in Supp for clearest visualization.

erage relative to models that incorporate spatial proximity              the purple players, and predicts continuation along with
(EMPMP [105], Traj2Pose [33]) and by 9.5% relative to                    the surrounding defensive responses, illustrating its ability
w/o directional att. These results show the value of model-              to capture coordinated strategies and role-dependent move-
ing whom subjects are observing, not just who is close by.               ments. Row 2 shows reaction forecasting conditioned on the
   Fig. 3 presents qualitative results. In row 1, our model              red player, where our model predicts nearby players mov-
observes the start of a pick-and-roll between the cyan and               ing to defend or support. Interestingly, even without explicit
                          League-specific styles                                                Group formation changes                                     Capturing and preserving roles
            Observation NBA play                                        Future GT              Observation                                    Observation                Ours · teams    Observation: Red, green,
                                                                                                                                                                                         light green, yellow and
                                                                                                                                                                                         orange shift right to defend
                                                                                                                                                                                         the blue–pink pick-and-roll.
                                                                                               Future GT
                                                                                                                                                                                         Ours: Predicts the pick-and-
                                                                                                                                                                                         roll and defense; the classifier
                                                                                                                                                                                         recovers the teams.
                       NBA forecast                              NCAA forecast
                                                                                               Ours                                           Observation                 Ours · teams
                                                                                                                                                                                         Observation: Defender–
                                                                                                                                                                                         attacker pairs run together.

                                                                                               EMPMP                                                                                     Ours: Defenders keep
                    W-MPJPE 764                             W-MPJPE 1355                                                                                                                 tracking their attackers; the
                                                                                                                                                                                         classifier recognizes the roles.
 Given an NBA play, the NBA model predicts a move left
 into open space; the NCAA model, right into congestion.

Figure 4. Left: Basketball style classification. Given the same observed play, NBA-trained and NCAA-trained forecasters predict
different continuations, illustrating league-specific motion patterns. Our model picks up on these distinctions in playing style, as seen in
the league classification results (Fig.5). Middle: Group dance form prediction. Our model successfully predicts the coordinated changes
of group form. Right: Team relationship prediction. We visualize team assignments inferred from forecasted motion, showing how
forecasts preserve cues associated with team relationships, i.e., higher order signals of cooperation vs. competition. See video in Supp.
     Group-level                    Traj2    ST-MoE EMPMP Social      Social                        Social      Multi-    Single-
   behavior pattern        Ours     Pose                   Gen MAGNet Mamba                          CH       player AQ player AQ   ment direction similarity (cf. Sec. 3.3), showing our model’s
Group
 Skill
         Forecast (%) ↑     78.0    72.4          74.1   72.9          71.1    62.2         71.5    75.0        73.3       64.6     strength for forecasting evolving spatial relationships. For
         Probe (%) ↑        76.2    65.2          74.0   74.0          63.7    69.7         64.8    75.1        N/A        N/A
                                                                                                                                    basketball, it also surpasses Single-player Action Qual-
         Form. (%) ↑        51.9    50.8          42.5   39.0          50.6    46.0         42.5    39.0
                                                                                                                 Compared with
Dance
         Dir. Sim. ↑        0.33    0.00          0.02   0.07          −0.05   0.14         0.05    0.08
                                                                                                                GT future motion    ity (AQ) (league prediction from individual motion) and
 Role recognition                BASKET                                MultiSports                           WorldPose              Multi-player AQ (a transformer classifier using the full 8-
Forecast future        Pair (%) ↑     Full (%) ↑         Pair (%) ↑            Full (%) ↑          Pair (%) ↑       Full (%) ↑      second group motion). Fig. 4 (left) illustrates these league-
Ours                      89.7              52.0                92.1                 58.4             66.6               1.7
Traj2Pose                 88.7              47.7                90.9                 53.6             64.4               1.2
                                                                                                                                    specific expectations. Given an NBA play, the NBA-trained
ST-MoE                    88.6              47.1                91.5                 54.9             63.0               1.0        model correctly predicts movement left into open space,
EMPMP                     88.5              46.5                89.3                 47.6             63.4               1.2        whereas the NCAA-trained model predicts movement right
SocialGen                 84.3              33.8                82.3                 26.7             65.8               1.5
MAGNet                    83.5              29.7                87.3                 42.6             63.4               1.4
                                                                                                                                    into congestion. For group dance, our method successfully
SocialMamba               83.4              30.2                82.8                 23.6             62.4               1.6        anticipates a clockwise formation rotation. These results
Social-CH                 88.5              47.2                89.8                 49.1             64.7               1.0        show that our representations and forecasts capture distinc-
Real motion (GT)          90.9              57.4                93.5                 66.9             71.0               2.3
                                                                                                                                    tive group styles and coordination beyond motion accuracy.
Observed motion        Pair (%) ↑     Full (%) ↑         Pair (%) ↑            Full (%) ↑          Pair (%) ↑       Full (%) ↑
Ours                      89.1              44.2                91.3                 49.9             71.0               3.0        Analysis 2: Does the model capture roles and team rela-
Traj2Pose                 79.9              20.1                82.9                 21.8             65.5               1.2
                                                                                                                                    tionships? We report pairwise and full-clip accuracy, with
ST-MoE                    84.0              29.3                81.5                 20.1             65.5               1.3
EMPMP                     81.8              23.7                82.7                 20.6             67.1               2.1
                                                                                                                                    the latter requiring every team assignment to be correct in
SocialGen                 64.5              3.6                 64.0                 0.8              61.0               1.5        Fig. 5. Our method achieves the highest accuracies across
MAGNet                    85.0              30.9                88.5                 37.1             70.4               2.5
                                                                                                                                    all three team sport datasets in both the linear-probing and
SocialMamba               73.8              10.0                71.3                 4.8              67.7               2.3
Social-CH                 78.7              19.2                81.0                 20.6             67.6               1.8
                                                                                                                                    forecast evaluations. Qualitative examples (Fig. 4 right) il-
                                                                                                                                    lustrate that our model learns strategic movements, such as
Figure 5. Downstream analyses (cf. Sec. 3.3). Our model best
                                                                                                                                    providing defensive support or creating offensive opportu-
distinguishes group skill and captures dance formations (top), with
the highest team assignment and probing accuracies (bottom).
                                                                                                                                    nities, that help identify team relationships. These results
                                                                                                                                    indicate that our model captures motion cues associated
ball input, the observed motion implicitly shows ball pos-                                                                          with team relationships and preserves them in its forecasts.
session (top player throws the ball in row 2), and our model
anticipates ball-dribbling (row 1). In contrast, baselines of-                                                                      5. Conclusion
ten produce stalled motion (row 1,4) or varied movements
                                                                                                                                    We explore multi-person motion understanding in collabo-
that deviate from the ground truth (row 2,3). Lastly, two
                                                                                                                                    rative scenes through forecasting. Our method jointly mod-
failure cases highlight our model’s limitations in forecast-
                                                                                                                                    els pose, trajectory, and human attention to predict evolv-
ing individual decisions, such as taking a contested shot or
                                                                                                                                    ing interactions among people. Across 6 datasets span-
abrupt direction change. See Supp. for video examples.
                                                                                                                                    ning 3 domains, it achieves superior forecasting accuracy,
Analysis 1: Do forecasts capture group style and co-                                                                                and downstream analyses show that its forecasts discover
ordination? In Fig. 5, our model achieves the highest                                                                               league-specific styles and team relationships. Our work
group skill pattern classification accuracy (NBA vs. NCAA)                                                                          provides a foundation for studying cross-domain collective
in both linear probing and forecast-output analysis, and                                                                            behavior. In the future, we plan to explore long-horizon col-
the highest dance formation change accuracy and move-                                                                               laboration and richer role dynamics.
LLM Usage Statement                                                     [6] Yujin Bae, Jaewoo Jeong, Hyeonseong Kim, and Kuk-Jin
                                                                            Yoon. Ego-human motion prediction with 3d-aware llm.
Ideation. The research idea is developed without LLM as-                    In European Conference on Computer Vision, pages 20–39.
sistance.                                                                   Springer, 2026. 2
Related Work. We first explored related work manually,                  [7] Neha Balamurugan, Sarah Wu, Cristobal Eyzaguirre, and
then used ChatGPT to identify potentially missing refer-                    Tobias Gerstenberg. Spot the ball: A benchmark for visual
ences.                                                                      social inference. In Proceedings of the IEEE/CVF Confer-
Code and Experiments. We developed the initial exper-                       ence on Computer Vision and Pattern Recognition, pages
imental setup and data pipeline ourselves with assistance                   30919–30928, 2026. 3
from ChatGPT. We subsequently used Codex and Claude to                  [8] Samuel Beck, Nina Doerr, Kuno Kurzhals, Alexander
extend the experiments and analyses.                                        Riedlinger, Fabian Schmierer, Michael Sedlmair, and Stef-
                                                                            fen Koch. Choreovis: planning and assessing formations in
Figures. We manually created initial concept figures in
                                                                            dance choreographies. In Computer Graphics Forum, page
draw.io or PowerPoint and collected source images. We                       e15104. Wiley Online Library, 2024. 3
then used Claude to arrange these visual elements in draw.io            [9] Alina Bialkowski, Patrick Lucey, Peter Carr, Yisong Yue,
or PowerPoint, followed by manual edits to the resulting                    Sridha Sridharan, and Iain Matthews. Identifying team
files. All qualitative results and human pose figures were                  style in soccer using formations learned from spatiotempo-
selected manually without LLM assistance and were not                       ral tracking data. In 2014 IEEE international conference on
edited or modified by any VLM.                                              data mining workshop, pages 9–14. IEEE, 2014. 2
Writing. We used ChatGPT to assist with writing and                    [10] Vivek Chavan, Yasmina Imgrund, Tung Lam Dao, San-
editing through an iterative process: for each section, we                  wantri Bai, Bosong Wang, Ze Lu, Oliver Heimann, and Jörg
drafted the text ourselves, used ChatGPT to correct gram-                   Krüger. Indego: A dataset of industrial scenarios and col-
mar and polish phrasing, and then made the final edits our-                 laborative work for egocentric assistants. In Wearable AI
selves.                                                                     Workshop@ ECCV 2026, 2026. 1, 2
                                                                       [11] Anthony Cioppa, Silvio Giancola, Adrien Deliege, Le
Disclosure Statement                                                        Kang, Xin Zhou, Zhiyu Cheng, Bernard Ghanem, and
                                                                            Marc Van Droogenbroeck. Soccernet-tracking: Multiple
The University of Texas at Austin independently selected                    object tracking dataset and benchmark in soccer videos. In
the datasets and models used in this work. Amazon did not                   2022 IEEE/CVF Conference on Computer Vision and Pat-
direct their use or download, store, access, run, or process                tern Recognition Workshops (CVPRW), pages 3490–3501.
any of them. No Amazon systems or infrastructure were                       IEEE, 2022. 2
                                                                       [12] Leonardo Citraro, Pablo Márquez-Neila, Stefano Savare,
used in this work.
                                                                            Vivek Jayaram, Charles Dubout, Félix Renaut, Andres Has-
                                                                            fura, Horesh Ben Shitrit, and Pascal Fua. Real-time camera
References                                                                  pose estimation for sports fields. Machine Vision and Ap-
  [1] Vasu Agrawal, Akinniyi Akinyemi, Kathryn Alvero,                      plications, 31(3):16, 2020. 2
      Morteza Behrooz, Julia Buffalini, Fabio Maria Carlucci,          [13] Divyanshu Daiya and Aniket Bera. Sketch2colab: Sketch-
      Joy Chen, Junming Chen, Zhang Chen, Shiyang Cheng,                    conditioned multi-human animation via controllable flow
      et al. Seamless interaction: Dyadic audiovisual mo-                   distillation. In Proceedings of the IEEE/CVF Conference on
      tion modeling and large-scale dataset. arXiv preprint                 Computer Vision and Pattern Recognition (CVPR), pages
      arXiv:2506.22554, 2025. 2                                             30675–30685, 2026. 1, 2
  [2] Alexandre Alahi, Kratarth Goel, Vignesh Ramanathan,              [14] Hazel Doughty, Dima Damen, and Walterio Mayol-Cuevas.
      Alexandre Robicquet, Li Fei-Fei, and Silvio Savarese. So-             Who’s better? who’s best? pairwise deep ranking for skill
      cial lstm: Human trajectory prediction in crowded spaces.             determination. In 2018 IEEE/CVF Conference on Com-
      In Proceedings of the IEEE Conference on Computer Vision              puter Vision and Pattern Recognition, pages 6057–6066.
      and Pattern Recognition (CVPR), 2016. 1, 2                            IEEE, 2018. 2
  [3] Kumar Ashutosh, Georgios Pavlakos, and Kristen Grau-             [15] Johan Edstedt, Qiyu Sun, Georg Bökman, Mårten
      man. Fiction: 4d future interaction prediction from video.            Wadenbäck, and Michael Felsberg. Roma: Robust dense
      In 2025 IEEE/CVF Conference on Computer Vision and                    feature matching. In 2024 IEEE/CVF Conference on
      Pattern Recognition (CVPR), pages 17613–17625. IEEE,                  Computer Vision and Pattern Recognition (CVPR), pages
      2025. 2                                                               19790–19800. IEEE, 2024. 5, 1
  [4] Kumar Ashutosh, Chi Hsuan Wu, and Kristen Grauman.               [16] Lifeng Fan, Wenguan Wang, Siyuan Huang, Xinyu Tang,
      Sportskills: Physical skill learning from sports instructional        and Song-Chun Zhu. Understanding human gaze commu-
      videos. arXiv preprint arXiv:2603.25163, 2026. 2                      nication by spatio-temporal graph reasoning. In Proceed-
  [5] Sileye O Ba and Jean-Marc Odobez. Multiperson visual                  ings of the IEEE/CVF International Conference on Com-
      focus of attention from head pose and meeting contextual              puter Vision, pages 5724–5733, 2019. 2
      cues. IEEE Transactions on Pattern Analysis and Machine          [17] Yanwen Fang, Wenqi Jia, Xu Cao, Peng-Tao Jiang,
      Intelligence, 33(1):101–116, 2010. 4                                  Guodong Li, and Jintai Chen. Proxy-bridged game trans-
     former for interactive extreme motion prediction. In Pro-       [29] Hsiang-Wei Huang, Cheng-Yen Yang, Jiacheng Sun,
     ceedings of the IEEE/CVF International Conference on                 Pyong-Kun Kim, Kwang-Ju Kim, Kyoungoh Lee, Chung-I
     Computer Vision (ICCV), pages 13912–13921, 2025. 2                   Huang, and Jenq-Neng Hwang. Iterative scale-up expansio-
[18] Mihai Fieraru, Mihai Zanfir, Elisabeta Oneata, Alin-Ionut            niou and deep features association for multi-object tracking
     Popa, Vlad Olaru, and Cristian Sminchisescu. Three-                  in sports. In 2024 IEEE/CVF Winter Conference on Ap-
     dimensional reconstruction of human interactions. In 2020            plications of Computer Vision Workshops (WACVW), pages
     IEEE/CVF Conference on Computer Vision and Pattern                   163–172. IEEE, 2024. 2, 5
     Recognition (CVPR), pages 7212–7221. IEEE, 2020. 2              [30] Aaron Hurst, Adam Lerer, Adam P Goucher, Adam Perel-
[19] Yuxiang Fu, Qi Yan, Lele Wang, Ke Li, and Renjie Liao.               man, Aditya Ramesh, Aidan Clark, AJ Ostrow, Akila Weli-
     Moflow: One-step flow matching for human trajectory fore-            hinda, Alan Hayes, Alec Radford, et al. Gpt-4o system
     casting via implicit maximum likelihood estimation based             card. arXiv preprint arXiv:2410.21276, 2024. 5
     distillation. In Proceedings of the IEEE/CVF Conference on      [31] Unnat Jain, Luca Weihs, Eric Kolve, Mohammad Rastegari,
     Computer Vision and Pattern Recognition (CVPR), pages                Svetlana Lazebnik, Ali Farhadi, Alexander G Schwing, and
     17282–17293, 2025. 2                                                 Aniruddha Kembhavi. Two body problem: Collaborative
[20] Jiawei Gao, Ziqin Wang, Zeqi Xiao, Jingbo Wang, Tai                  visual task completion. In 2019 IEEE/CVF conference
     Wang, Jinkun Cao, Xiaolin Hu, Si Liu, Jifeng Dai, and                on computer vision and pattern recognition (CVPR), pages
     Jiangmiao Pang. Coohoi: Learning cooperative human-                  6682–6692. IEEE, 2019. 2
     object interaction with manipulated object dynamics. In         [32] Muhammad Gohar Javed, chuan guo, Li Cheng, and
     Advances in Neural Information Processing Systems, pages             Xingyu Li. Intermask: 3d human interaction generation
     79741–79763. Curran Associates, Inc., 2024. 1, 2                     via collaborative masked modeling. In International Con-
[21] Yang Gao, Po-Chien Luan, and Alexandre Alahi. Multi-                 ference on Learning Representations, pages 45683–45704,
     transmotion: Pre-trained model for human motion predic-              2025. 1, 2
     tion. arXiv preprint arXiv:2411.02673, 2024. 5                  [33] Jaewoo Jeong, Daehee Park, and Kuk-Jin Yoon. Multi-
[22] Alexey Gavryushin, Dingxi Zhang, Zhao Huang, Alexan-                 agent long-term 3d human pose forecasting via interaction-
     dros Delitzas, Jiaqi Chen, Ben Ellis, Cedric Zöllner, Man-          aware trajectory conditioning. In 2024 IEEE/CVF Confer-
     than Patel, Manuel Kaufmann, Marc Pollefeys, et al. Co-              ence on Computer Vision and Pattern Recognition (CVPR),
     mind: Understanding collaborative human activity from                pages 16975–16984. IEEE, 2024. 1, 2, 5, 6, 7
     multiple minds and views. In European Conference on             [34] Kaiyang Ji, Ye Shi, Zichen Jin, Kangyi Chen, Lan Xu,
     Computer Vision, pages 502–523. Springer, 2026. 1, 2                 Yuexin Ma, Jingyi Yu, and Jingya Wang. Towards im-
[23] Zichen Geng, Zeeshan Hayder, Wei Liu, Hesheng Wang,                  mersive human-x interaction: A real-time framework for
     and Ajmal Saeed Mian. Armflow: Autoregressive mean-                  physically plausible motion synthesis. In Proceedings of
     flow for online 3d human reaction generation. In Proceed-            the IEEE/CVF International Conference on Computer Vi-
     ings of the IEEE/CVF Conference on Computer Vision and               sion (ICCV), pages 10173–10183, 2025. 2
     Pattern Recognition, pages 30718–30728, 2026. 2                 [35] Tianjian Jiang, Johsan Billingham, Sebastian Müksch, Juan
[24] Anindita Ghosh, Rishabh Dabral, Vladislav Golyanik,                  Zarate, Nicolas Evans, Martin R Oswald, Marc Pollefeys,
     Christian Theobalt, and Philipp Slusallek. Remos: 3d                 Otmar Hilliges, Manuel Kaufmann, and Jie Song. World-
     motion-conditioned reaction synthesis for two-person inter-          pose: A world cup dataset for global 3d human pose estima-
     actions. In European conference on computer vision, pages            tion. In European Conference on Computer Vision, pages
     418–437. Springer, 2024. 2                                           343–362. Springer, 2024. 2, 5, 6, 1, 3
[25] Albert Gu and Tri Dao. Mamba: Linear-time sequence              [36] Nhat Le, Tuong Do, Khoa Do, Hien Nguyen, Erman Tjipu-
     modeling with selective state spaces. arXiv preprint                 tra, Quang D Tran, and Anh Nguyen. Controllable group
     arXiv:2312.00752, 2023. 5                                            choreography using contrastive diffusion. ACM Transac-
[26] Irtiza Hasan, Francesco Setti, Theodore Tsesmelis, Alessio           tions on Graphics (TOG), 42(6):1–14, 2023. 2
     Del Bue, Fabio Galasso, and Marco Cristani. Mx-lstm:            [37] Nhat Le, Thang Pham, Tuong Do, Erman Tjiputra,
     mixing tracklets and vislets to jointly forecast trajectories        Quang D Tran, and Anh Nguyen. Music-driven group
     and head poses. In 2018 IEEE/CVF Conference on Com-                  choreography. In 2023 IEEE/CVF Conference on Computer
     puter Vision and Pattern Recognition, pages 6067–6076.               Vision and Pattern Recognition (CVPR), pages 8673–8682.
     IEEE, 2018. 1, 2                                                     IEEE, 2023. 2, 5, 6, 3, 4
[27] Sandro Hauri, Nemanja Djuric, Vladan Radosavljevic, and         [38] Nhat Le, Khoa Do, Xuan Bui, Tuong Do, Erman Tjiputra,
     Slobodan Vucetic. Multi-modal trajectory prediction of               Quang D Tran, and Anh Nguyen. Scalable group choreog-
     nba players. In 2021 IEEE Winter Conference on Applica-              raphy via variational phase manifold learning. In European
     tions of Computer Vision (WACV), pages 1639–1648. IEEE,              Conference on Computer Vision, pages 293–311. Springer,
     2021. 2                                                              2024. 5
[28] Wenkun He, Yun Liu, Ruitao Liu, and Li Yi. Syncd-               [39] Jiefeng Li, Jinkun Cao, Haotian Zhang, Davis Rempe, Jan
     iff: Synchronized motion diffusion for multi-body human-             Kautz, Umar Iqbal, and Ye Yuan. Genmo: A general-
     object interaction synthesis. In 2025 IEEE/CVF Inter-                ist model for human motion. In 2025 IEEE/CVF Inter-
     national Conference on Computer Vision (ICCV), pages                 national Conference on Computer Vision (ICCV), pages
     11731–11743. IEEE, 2025. 1, 2                                        11766–11776. IEEE, 2025. 5, 3
[40] Lei Li, Sen Jia, and Jenq-Neng Hwang. Multiple human                behavior dataset. arXiv preprint arXiv:2510.16258, 2025.
     motion understanding. In Proceedings of the AAAI Con-               1, 2
     ference on Artificial Intelligence, pages 6297–6305, 2026.     [52] Evonne Ng, Siwei Zhang, Zhang Chen, Michael Zollhoefer,
     2                                                                   and Alexander Richard. Sarah: Spatially aware real-time
[41] Quanhao Li, Zhen Xing, Rui Wang, Hui Zhang, Qi Dai,                 agentic humans. arXiv preprint arXiv:2602.18432, 2026. 2
     and Zuxuan Wu. Magicmotion: Controllable video gen-            [53] Yin May Oo, Yewon Hwang, Muhammad Amrulloh Rob-
     eration with dense-to-sparse trajectory guidance. In 2025           bani, Vanyi Chao, Ankhzaya Jamsrandorj, Hoang Quoc
     IEEE/CVF International Conference on Computer Vision                Nguyen, Kyung-Ryoul Mun, and Jinwook Kim. Broad-
     (ICCV), pages 12112–12123. IEEE, 2025. 2                            cast2pitch: Game state reconstruction from unconstrained
[42] Yixuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gang-                  soccer videos. In 2026 IEEE/CVF Winter Conference on
     shan Wu, and Limin Wang. Multisports: A multi-person                Applications of Computer Vision (WACV), pages 4483–
     video dataset of spatio-temporally localized sports actions.        4493. IEEE, 2026. 2, 5, 1
     In 2021 IEEE/CVF International Conference on Computer          [54] Liangyang Ouyang, Yifei Huang, Mingfang Zhang, Caixin
     Vision (ICCV), pages 13516–13525. IEEE, 2021. 2, 5, 6, 3,           Kang, Ryosuke Furuta, and Yoichi Sato. Multi-speaker
     4                                                                   attention alignment for multimodal social interaction. In
[43] Han Liang, Wenqian Zhang, Wenxuan Li, Jingyi Yu, and                Proceedings of the IEEE/CVF Conference on Computer Vi-
     Lan Xu. Intergen: Diffusion-based multi-human motion                sion and Pattern Recognition (CVPR), pages 24608–24619,
     generation under complex interactions. International Jour-          2026. 2
     nal of Computer Vision, 132(9):3463–3483, 2024. 2              [55] Yulu Pan, Ce Zhang, and Gedas Bertasius. Basket: A
[44] Jing Lin, Ailing Zeng, Shunlin Lu, Yuanhao Cai, Ruimao              large-scale video dataset for fine-grained skill estimation.
     Zhang, Haoqian Wang, and Lei Zhang. Motion-x: A large-              In 2025 IEEE/CVF Conference on Computer Vision and
     scale 3d expressive whole-body human motion dataset.                Pattern Recognition (CVPR), pages 28952–28962. IEEE,
     Advances in Neural Information Processing Systems, 36:              2025. 2, 5, 6, 3, 4
     25268–25280, 2023. 5, 3                                        [56] Yulu Pan, Han Yi, Seongsu Ha, Md Mohaiminul Islam,
[45] Stefan Lionar and Gim Hee Lee. Teamhoi: Learning a uni-             Benjamin Zhang, Lorenzo Torresani, and Gedas Bertasius.
     fied policy for cooperative human-object interactions with          Svi-bench: A dynamic microworld for strategic video in-
     any team size. In Proceedings of the IEEE/CVF Confer-               telligence. In European Conference on Computer Vision,
     ence on Computer Vision and Pattern Recognition (CVPR),             pages 202–223. Springer, 2026. 2
     pages 37121–37132, 2026. 2                                     [57] Paritosh Parmar and Brendan Tran Morris. What and how
[46] Yun Liu, Chengwen Zhang, Ruofan Xing, Bingda Tang,                  well you performed? a multitask learning approach to ac-
     Bowen Yang, and Li Yi. Core4d: A 4d human-object-                   tion quality assessment. In 2019 IEEE/CVF Conference on
     human interaction dataset for collaborative object rear-            Computer Vision and Pattern Recognition (CVPR), pages
     rangement. In 2025 IEEE/CVF Conference on Computer                  304–313. IEEE, 2019. 2
     Vision and Pattern Recognition (CVPR), pages 1769–1782.        [58] Chaitanya Patel, Hiroki Nakamura, Yuta Kyuragi, Kazuki
     IEEE, 2025. 1, 2                                                    Kozuka, Juan Carlos Niebles, and Ehsan Adeli. Uniego-
[47] Matthew Loper, Naureen Mahmood, Javier Romero, Ger-                 motion: A unified model for egocentric motion reconstruc-
     ard Pons-Moll, and Michael J Black. Smpl: A skinned                 tion, forecasting, and generation. In Proceedings of the
     multi-person linear model. In Seminal Graphics Papers:              IEEE/CVF International Conference on Computer Vision
     Pushing the Boundaries, Volume 2, pages 851–866. 2023.              (ICCV), pages 10318–10329, 2025. 2
     3, 4, 5, 6, 2                                                  [59] Xiaogang Peng, Siyuan Mao, and Zizhao Wu. Trajectory-
[48] Po-Chien Luan, Wuyang Li, Yang Gao, and Alexandre                   aware body interaction transformer for multi-person pose
     Alahi. Social-mamba: Socially-aware trajectory forecast-            forecasting. In 2023 IEEE/CVF Conference on Computer
     ing with state-space models. In European Conference on              Vision and Pattern Recognition (CVPR), pages 17121–
     Computer Vision, pages 374–391. Springer, 2026. 2, 5, 6             17130. IEEE, 2023. 2
[49] Mingshuang Luo, Ruibing Hou, Zhuo Li, Hong Chang,              [60] Marc Peral, Guillem Capellera, Luis Ferraz, Antonio Ru-
     Zimo Liu, Yaowei Wang, and Shiguang Shan. M 3 gpt:                  bio, and Antonio Agudo. Multi-modal soccer scene anal-
     An advanced multimodal, multitask framework for motion              ysis with masked pre-training. In 2026 IEEE/CVF Winter
     comprehension and generation. Advances in Neural Infor-             Conference on Applications of Computer Vision (WACV),
     mation Processing Systems, 37:28051–28077, 2024. 5, 3               pages 3536–3545. IEEE, 2026. 3
[50] Vongani H Maluleke, Kie Horiuchi, Lea Wilken, Evonne           [61] Hamed Pirsiavash, Carl Vondrick, and Antonio Torralba.
     Ng, Jitendra Malik, and Angjoo Kanazawa. Diffusion forc-            Assessing the quality of actions. In European conference
     ing for multi-agent interaction sequence modeling. arXiv            on computer vision, pages 556–571. Springer, 2014. 2
     preprint arXiv:2512.17900, 2025. 2, 5, 6, 1                    [62] Marius Pokolm, Marie Kirchhain, Daniel Müller, Geir
[51] Claire McLean, Makenzie Meendering, Tristan Swartz,                 Jordet, and Daniel Memmert. Head movement direction in
     Orri Gabbay, Alexandra Olsen, Rachel Jacobs, Nicholas               football - a field study on visual scanning activity during the
     Rosen, Philippe de Bree, Tony Garcia, Gadsden Merrill,              uefa-u17 and -u21 european championship 2019. Journal
     et al. Embody 3d: A large-scale multimodal motion and               of Sports Science, 2023. 4
[63] Colin Raffel, Noam Shazeer, Adam Roberts, Katherine             [74] Vladimir Somers, Victor Joos, Anthony Cioppa, Sil-
     Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li,              vio Giancola, Seyed Abolfazl Ghasemzadeh, Floriane
     and Peter J Liu. Exploring the limits of transfer learning           Magera, Baptiste Standaert, Amir M Mansourian, Xin
     with a unified text-to-text transformer. Journal of machine          Zhou, Shohreh Kasaei, et al. Soccernet game state re-
     learning research, 21(140):1–67, 2020. 5                             construction: End-to-end athlete tracking and identification
[64] Nikhila Ravi, Valentin Gabeur, Yuan-Ting Hu, Ronghang                on a minimap. In 2024 IEEE/CVF Conference on Com-
     Hu, Chaitanya Ryali, Tengyu Ma, Haitham Khedr, Roman                 puter Vision and Pattern Recognition Workshops (CVPRW),
     Rädle, Chloe Rolland, Laura Gustafson, et al. Sam 2: Seg-           pages 3293–3305. IEEE, 2024. 2
     ment anything in images and videos. In International Con-       [75] Hyun Soo Park and Jianbo Shi. Social saliency prediction.
     ference on Learning Representations, pages 28085–28128,              In Proceedings of the IEEE Conference on Computer Vision
     2025. 5, 1                                                           and Pattern Recognition (CVPR), 2015. 2
[65] Ziyang Ren, Ping Wei, Shangqi Deng, Haowen Tang, Ji-            [76] Rainer Stiefelhagen and Jie Zhu. Head orientation and gaze
     apeng Li, and Huan Li. Totp: Transferable online pedes-              direction in meetings. In CHI, 2002. 4
     trian trajectory prediction with temporal-adaptive mamba        [77] Shan Su, Jung Pyo Hong, Jianbo Shi, and Hyun Soo Park.
     latent diffusion. In Proceedings of the IEEE/CVF Inter-              Predicting behaviors of basketball players from first person
     national Conference on Computer Vision (ICCV), pages                 videos. In Proceedings of the IEEE conference on computer
     26263–26272, 2025. 1                                                 vision and pattern recognition, pages 1501–1510, 2017. 2
[66] Isaac Robinson, Peter Robicheaux, Matvei Popov, Deva            [78] Julian Tanke, Oh-Hun Kwon, Felix B Mueller, Andreas Do-
     Ramanan, and Neehar Peri. Rf-detr: Neural architecture               ering, and Juergen Gall. Humans in kitchens: A dataset for
     search for real-time detection transformers. In International        multi-person human motion forecasting with scene context.
     Conference on Learning Representations, pages 56087–                 Advances in Neural Information Processing Systems, 36:
     56100, 2026. 5, 1                                                    10184–10196, 2023. 2, 5, 6, 3, 4
[67] Pablo Ruiz-Ponce, German Barquero, Cristina Palmero,            [79] Ryuki Tezuka, Chihiro Nakatani, and Norimichi Ukita.
     Sergio Escalera, and José Garcı́a-Rodrı́guez. Mixermdm:             Group-dinomics: Incorporating people dynamics into dino
     Learnable composition of human motion diffusion models.              for self-supervised group activity feature learning. In Pro-
     In Proceedings of the IEEE/CVF Conference on Computer                ceedings of the IEEE/CVF Conference on Computer Vision
     Vision and Pattern Recognition (CVPR), pages 12380–                  and Pattern Recognition (CVPR) Findings, pages 8215–
     12390, 2025. 2                                                       8225, 2026. 2
[68] Pablo Ruiz-Ponce, Sergio Escalera, José Garcı́a-Rodrı́guez,    [80] Timo Von Marcard, Roberto Henschel, Michael J Black,
     Jiankang Deng, and Rolandos Alexandros Potamias. In-                 Bodo Rosenhahn, and Gerard Pons-Moll. Recovering ac-
     teract2ar: Full-body human-human interaction generation              curate 3d human pose in the wild using imus and a moving
     via autoregressive diffusion models. In Proceedings of               camera. In European conference on computer vision, pages
     the IEEE/CVF Conference on Computer Vision and Pattern               614–631. Springer, 2018. 2
     Recognition, pages 23559–23569, 2026. 1, 2                      [81] Team Wan, Ang Wang, Baole Ai, Bin Wen, Chaojie Mao,
[69] Mengyi Shan, Lu Dong, Yutao Han, Yuan Yao, Tao Liu,                  Chen-Wei Xie, Di Chen, Feiwu Yu, Haiming Zhao, Jianx-
     Ifeoma Nwogu, Guo-Jun Qi, and Mitch Hill. Towards open               iao Yang, et al. Wan: Open and advanced large-scale video
     domain text-driven synthesis of multi-person motions. In             generative models. arXiv preprint arXiv:2503.20314, 2025.
     European Conference on Computer Vision, pages 67–86.                 2
     Springer, 2024. 1                                               [82] Angtian Wang, Haibin Huang, Jacob Zhiyuan Fang, Yid-
[70] Jing Shao, Chen Change Loy, and Xiaogang Wang. Scene-                ing Yang, and Chongyang Ma. Ati: Any trajectory in-
     independent group profiling in crowd. In Proceedings of the          struction for controllable video generation. arXiv preprint
     IEEE Conference on Computer Vision and Pattern Recog-                arXiv:2505.22944, 2025. 2
     nition (CVPR), 2014. 2                                          [83] Yabiao Wang, Shuo Wang, Jiangning Zhang, Ke Fan, Ji-
[71] Zehong Shen, Huaijin Pi, Yan Xia, Zhi Cen, Sida Peng,                afu Wu, Zhucun Xue, and Yong Liu. Timotion: Temporal
     Zechen Hu, Hujun Bao, Ruizhen Hu, and Xiaowei Zhou.                  and interactive framework for efficient human-human mo-
     World-grounded human motion recovery via gravity-view                tion generation. In Proceedings of the IEEE/CVF Confer-
     coordinates. In SIGGRAPH Asia 2024 Conference Papers,                ence on Computer Vision and Pattern Recognition (CVPR),
     pages 1–11, 2024. 3                                                  pages 7169–7178, 2025. 2
[72] Soyong Shin, Juyong Kim, Eni Halilaj, and Michael J             [84] Zixuan Wang, Jia Jia, Haozhe Wu, Junliang Xing, Jinghe
     Black. Wham: Reconstructing world-grounded humans                    Cai, Fanbo Meng, Guowen Chen, and Yanfeng Wang.
     with accurate 3d motion. In 2024 IEEE/CVF Conference on              Groupdancer: Music to multi-people dance synthesis with
     Computer Vision and Pattern Recognition (CVPR), pages                style collaboration. In Proceedings of the 30th ACM In-
     2070–2080. IEEE, 2024. 5, 2, 3                                       ternational Conference on Multimedia, pages 1138–1146,
[73] Kihyuk Sohn, Honglak Lee, and Xinchen Yan. Learn-                    2022. 2
     ing structured output representation using deep conditional     [85] Noah Wiederhold, Ava Megyeri, DiMaggio Paris, Sean
     generative models. In Advances in Neural Information Pro-            Banerjee, and Natasha Banerjee. Hoh: Markerless mul-
     cessing Systems. Curran Associates, Inc., 2015. 4, 6                 timodal human-object-human handover dataset with large
     object count. Advances in Neural Information Processing                videos in the wild. In 2023 IEEE/CVF Conference on
     Systems, 36:68736–68748, 2023. 1, 2                                    Computer Vision and Pattern Recognition (CVPR), pages
[86] Conghao Wong, Ziqian Zou, and Beihao Xia. Resonance:                   21222–21232. IEEE, 2023. 5, 3
     Learning to predict social-aware pedestrian trajectories as       [98] Yaoqin Ye, Yiteng Xu, Qin Sun, Xinge Zhu, Yujing Sun,
     co-vibrations. In Proceedings of the IEEE/CVF Inter-                   and Yuexin Ma. Remogen: Real-time human interaction-
     national Conference on Computer Vision (ICCV), pages                   to-reaction generation via modular learning from diverse
     25788–25799, 2025. 1                                                   data. In Proceedings of the IEEE/CVF Conference on
[87] Chi Hsuan Wu, Ashutosh Kumar, and Kristen Grauman.                     Computer Vision and Pattern Recognition (CVPR), pages
     Skillsight: Efficient first-person skill assessment with gaze.         16475–16485, 2026. 2
     In Proceedings of the IEEE/CVF Conference on Computer             [99] Zheng Yin, Chengjian Li, Xiangbo Shu, Meiqi Cao, Rui
     Vision and Pattern Recognition, pages 38891–38903, 2026.               Yan, and Jinhui Tang. Spatiotemporal-untrammelled mix-
     3                                                                      ture of experts for multi-person motion prediction. In Pro-
[88] Peng Xiao, Yi Xie, Xuemiao Xu, Weihong Chen, and                       ceedings of the AAAI Conference on Artificial Intelligence,
     Huaidong Zhang. Multi-person pose forecasting with in-                 pages 12044–12052, 2026. 5, 6, 2
     dividual interaction perceptron and prior learning. In Eu-       [100] Heng Yu, Juze Zhang, Changan Chen, Tiange Xiang, Yusu
     ropean Conference on Computer Vision, pages 402–419.                   Fang, Juan Carlos Niebles, and Ehsan Adeli. Socialgen:
     Springer, 2024. 2                                                      Modeling multi-human social interaction with language
[89] Huangbiao Xu, Xiao Ke, Huanqi Wu, Rui Xu, Yuezhou                      models. In 2026 International Conference on 3D Vision
     Li, Peirong Xu, and Wenzhong Guo. Dancefix: An ex-                     (3DV), pages 1–17. IEEE, 2026. 1, 5, 6, 2
     ploration in group dance neatness assessment through fix-        [101] Qing Yu and Kent Fujiwara. Intercmdm: Block-causal dif-
     ing abnormal challenges of human pose. In Proceedings of               fusion for autoregressive human interaction generation. In
     the AAAI Conference on Artificial Intelligence, pages 8869–            European Conference on Computer Vision, pages 20–37.
     8877, 2025. 3                                                          Springer, 2026. 2
[90] Jinglin Xu, Sibo Yin, Guohao Zhao, Zishuo Wang, and              [102] Ting Yu, Yi Lin, Jun Yu, Zhenyu Lou, and Qiongjie Cui.
     Yuxin Peng. Fineparser: A fine-grained spatio-temporal ac-             Vision-guided action: Enhancing 3d human motion pre-
     tion parser for human-centric action quality assessment. In            diction with gaze-informed affordance in 3d scenes. In
     Proceedings of the IEEE/CVF Conference on Computer Vi-                 Proceedings of the IEEE/CVF Conference on Computer Vi-
     sion and Pattern Recognition (CVPR), pages 14628–14637,                sion and Pattern Recognition (CVPR), pages 12335–12346,
     2024. 3                                                                2025. 2
[91] Jiahao Xu, Xiaohan Yuan, Xingchen Wu, Chongyang Xu,              [103] Ye Yuan, Umar Iqbal, Pavlo Molchanov, Kris Kitani, and
     Kun Li, and Buzhen Huang. Stability-driven motion gener-               Jan Kautz. Glamr: Global occlusion-aware human mesh re-
     ation for object-guided human-human co-manipulation. In                covery with dynamic cameras. In 2022 IEEE/CVF Confer-
     Proceedings of the IEEE/CVF Conference on Computer Vi-                 ence on Computer Vision and Pattern Recognition (CVPR),
     sion and Pattern Recognition (CVPR), pages 38355–38365,                pages 11028–11039. IEEE, 2022. 5, 3
     2026. 1, 2                                                       [104] Shiyi Zhang, Wenxun Dai, Sujia Wang, Xiangwei Shen,
[92] Liang Xu, Yizhou Zhou, Yichao Yan, Xin Jin, Wenhan Zhu,                Jiwen Lu, Jie Zhou, and Yansong Tang. Logo: A long-
     Fengyun Rao, Xiaokang Yang, and Wenjun Zeng. Regen-                    form video dataset for group action quality assessment. In
     net: Towards human action-reaction synthesis. In Proceed-              2023 IEEE/CVF Conference on Computer Vision and Pat-
     ings of the IEEE/CVF Conference on Computer Vision and                 tern Recognition (CVPR), pages 2405–2414. IEEE, 2023.
     Pattern Recognition (CVPR), pages 1759–1769, 2024. 2                   2, 3
[93] Sirui Xu, Yu-Xiong Wang, and Liang-Yan Gui. Stochastic           [105] Yuanhong Zheng, Ruixuan Yu, and Jian Sun. Efficient
     multi-person 3d motion forecasting. In ICLR, 2023. 2                   multi-person motion prediction by lightweight spatial and
[94] Yi Xu and Yun Fu. Sports-traj: A unified trajectory gen-               temporal interactions. In 2025 IEEE/CVF International
     eration model for multi-agent movement in sports. In In-               Conference on Computer Vision (ICCV), pages 10844–
     ternational Conference on Learning Representations, pages              10853. IEEE, 2025. 2, 5, 6, 7
     1065–1084, 2025. 2                                               [106] Bolei Zhou, Xiaoou Tang, and Xiaogang Wang. Measuring
[95] Zirui Xu, Biao Yang, Rongrong Ni, Zhongkai Zhou, and                   crowd collectiveness. In Proceedings of the IEEE Confer-
     Shaobo Shen. W2w: Language-model-based trajectory                      ence on Computer Vision and Pattern Recognition (CVPR),
     prediction with reinforcement learning. In Proceedings of              2013. 2
     the IEEE/CVF Conference on Computer Vision and Pattern           [107] Wentao Zhu, Jason Qin, Yuke Lou, Hang Ye, Xiaoxuan
     Recognition (CVPR), pages 23538–23548, 2026. 1                         Ma, Hai Ci, and Yizhou Wang. Social motion prediction
[96] Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie.                   with cognitive hierarchies. In Advances in Neural Informa-
     Soccermaster: A vision foundation model for soccer under-              tion Processing Systems, pages 77675–77690. Curran As-
     standing. In Proceedings of the IEEE/CVF Conference on                 sociates, Inc., 2023. 2, 5, 6, 1, 3, 4
     Computer Vision and Pattern Recognition, pages 21549–            [108] Zhifan Zhu, Yifei Huang, Yoichi Sato, and Dima Damen.
     21560, 2026. 2                                                         The n-body problem: Parallel execution from single-person
[97] Vickie Ye, Georgios Pavlakos, Jitendra Malik, and Angjoo               egocentric video. arXiv preprint arXiv:2512.11393, 2025.
     Kanazawa. Decoupling human and camera motion from                      2
         DreamTeam4D: Collaborative Motion Understanding via Forecasting
                                              Supplementary Material
A. Supplementary video                                                                               Most attended      Most mover         Most center      Random

We provide a supplementary video that shows the overview                                     1.002                   1.010
                                                                                                                                                1.000
of the paper. It also shows qualitative examples of our pre-




                                                                 Forced / unforced W-MPJPE
                                                                                             1.000
dictions and analyses.                                                                                               1.005
                                                                                             0.998                                              0.995


B. Additional metrics and significance                                                               Basket                  MultiSports                 WorldPose

                                                                                             0.985                                              1.000
Table 2 reports results for group and reaction forecasting                                                           1.002
across three metrics. Here, we report MPJPE for pose ac-                                                             1.000
                                                                                             0.980
curacy and final displacement error (FDE) for trajectory ac-
                                                                                                                     0.998
curacy, along with runtime and model size. We also discuss                                   0.975                                              0.950
why we choose the most attended subject as the prompt in                                             GDance                     HiK                        Wusi
the reaction forecasting experiment. Next, we detail our sig-       Figure 6. Prompted subject selection. Prompting with the future
nificance tests. Lastly, we report our model’s performance          motion of the most attended player yields the largest reduction
under stochastic prediction.                                        in forecasting error for the remaining players relative to the un-
                                                                    prompted prediction.

Additional metrics. Table 3 reports MPJPE and FDE
for the models evaluated in Table 2. Averaged across six            on WorldPose [35] PA-MPJPE (p = 1.000) and Social-
datasets, our method reduces MPJPE by 2.9% for group                CH [107] on Wusi [107] WMPJPE (p = 0.093) and ADE
forecasting and 26.4% for action-conditioned reaction fore-         (p = 0.165).
casting relative to the strongest baseline on each dataset,
consistent with the trend in the main table. In Table 4, we
also report the model size and run time to inference scenes         Best-of-5 prediction. In Table 2, we show the determin-
that contain 10 players, with 150 observed and 50 fore-             istic forecasts of our model obtained by using the mean of
cast frames. We time one forecast per scene, including one          the CVAE’s conditional latent distribution at each frame. In
DDIM sample for MAGNet [50].                                        Table 5, we report the stochastic performance of our model,
                                                                    where we sample five forecasts from the CVAE and select
                                                                    the one with the lowest WMPJPE relative to the ground-
Prompted subject selection. We compare four strategies              truth motion. We observe larger reductions in WMPJPE
for selecting the prompted subject in reaction forecasting.         and ADE, along with a slight increase in PA-MPJPE.
Random selects a subject uniformly at random. Most mover
selects the subject who moves the most during the obser-            C. Data pipeline and quality
vation period. Most center selects the subject closest to
the group center. Most attended selects the subject who re-         We introduce the DreamTeam4D-dataset pipeline in
ceives the most attention from others over the final five ob-       Sec. 3.4. Here we detail how each step is conducted. The
served frames. As shown in Figure 6, Most attended yields           pipeline overview is provided in Figure 7.
the lowest prediction error overall, suggesting that this sub-
ject’s future motion provides the most informative cue for          Field registration. Given a monocular broadcast video,
forecasting how others will move. We therefore use this             we reconstruct all players in a shared field coordinate sys-
strategy in our main experiments.                                   tem, with the surface in the X–Z plane and Y pointing up-
                                                                    ward. For basketball, we detect court landmarks using RF-
Statistical significance. For each baseline, we used a              DETR [66] every five frames, choose a reference frame with
one-sided Wilcoxon signed-rank test on paired per-window            the highest confidence for each court side, and propagate
errors to test whether our method achieved lower er-                the landmarks of the reference frame to other frames using
ror. Across six datasets and three metrics (WMPJPE,                 RoMa [15]. We use SAM2 [64] player masks to exclude oc-
PA-MPJPE, and ADE), improvements were significant in                cluded landmarks. For soccer, we detect pitch landmarks in
105/108 group forecasting and 36/36 reaction forecasting            each frame with Broadcast2Pitch [53]. These observations
comparisons (141/144 overall, unadjusted p < 0.05). The             and the known field geometry establish a per-frame field-
three exceptions before correction were Traj2Pose [33]              to-image homography Ht . For a field landmark (Xk , Zk )
                                                 Basket [55]      MultiSports [42]      WorldPose [35]              GDance [37]                  HiK [78]              Wusi [107]
                        Method
                                                MPJPE↓ FDE↓       MPJPE↓ FDE↓          MPJPE↓ FDE↓             MPJPE↓ FDE↓                MPJPE↓ FDE↓               MPJPE↓ FDE↓
                        SocialGen [100]         208.4     2.22     192.1       1.41     183.5      4.59            170.9        0.26        152.4        0.60        182.9            0.62
                        Traj2Pose [33]          168.5     2.20     136.6       1.39     118.4      3.32            120.7        0.25        102.1        0.59        137.9            0.59
                        MAGNet [50]             220.1     1.83     183.3       1.35     149.9      2.44            157.6        0.26        138.7        0.58        203.7            0.66
    Group forecasting




                        Social-CH [107]         172.7     1.92     136.5       1.21     128.8      2.79            120.2        0.34        106.2        0.52        126.8            0.49
                        EMPMP [105]             169.2     1.82     138.5       1.24     125.3      2.69            116.5        0.34        100.2        0.47        145.2            0.55
                        ST-MoE [99]             172.2     1.82     140.1       1.24     215.2      4.77            144.7        0.40        102.7        0.46        167.6            0.57
                        SocialMamba [48]         N/A      2.41      N/A        1.61      N/A       3.08             N/A         0.31         N/A         0.46         N/A             1.24
                        Ours                    160.7     1.64     133.2       1.14     119.5      2.62            113.2        0.22        100.2        0.44        116.2            0.47
                         w/o directional att.   163.5     1.71     135.8       1.16     119.0      2.93            120.0        0.21        108.9        0.50        121.6            0.48
                         w/o local att.         163.1     1.73     135.5       1.16     119.5      2.76            121.0        0.21        107.8        0.48        122.6            0.48
                         w/o human att.         170.5     1.81     141.1       1.22     137.6      3.03            120.9        0.22        108.7        0.46        126.8            0.49
Action-conditioned




                        MAGNet [50]             223.2     2.10     208.5       1.92     158.5      2.62            147.3        0.27        139.3        0.58        197.5            0.65
                        SocialGen [100]         204.9     2.20     214.1       2.04     172.1      2.77            173.4        0.29        160.0        0.60        173.1            0.61
     reactions




                        Ours                    166.0     1.76     163.0       1.48     110.6      1.76            114.8        0.23        97.3         0.42        112.5            0.46
                         w/o directional att.   162.3     1.75     163.9       1.53     112.0      2.06            123.5        0.24        107.9        0.51        123.3            0.50
                         w/o local att.         162.4     1.73     163.9       1.55     111.9      1.91            124.4        0.25        106.6        0.49        123.5            0.49
                         w/o human att.         178.2     1.82     166.1       1.51     117.7      1.90            126.3        0.25        100.2        0.43        119.0            0.48

Table 3. MPJPE and FDE performance. MPJPE measures root-relative joint error (mm), and FDE measures root displacement error at
the last future frame (m). Bold and underline indicate the lowest and second-lowest distinct values in each column within each section.
Tied values share the same formatting.


                                                                                                                   Basketball                                      Soccer
                           Method                Model size        Runtime
                                                     (MB)         (ms/scene)
                           SocialGen [100]              323    1175.3 ± 29.9
                           MAGNet [50]                  180     2016.7 ± 9.8
                           Social-CH [107]              151       29.6 ± 0.2
                           EMPMP [105]                  143       27.6 ± 0.3
                           Traj2Pose [33]                23       18.7 ± 0.3
                           ST-MoE [99]                   14      163.2 ± 0.4
                                                                                                    2 · Tracking             3 · Registration       2 · Tracking            3 · Registration
                           SocialMamba [48]               7        9.4 ± 0.3                         Deep-EIoU           RF-DETR · RoMa · SAM2       Deep-EIoU              Broadcast2Pitch


                           Ours                         225      569.8 ± 2.9

Table 4. Model size and inference time. Model size includes
all FP32 parameters and buffers. Runtime is the mean ± standard
                                                                                                             WHAM SMPL motion + global alignment → shared field coordinates
deviation over 200 test scenes on one Quadro RTX 6000 at batch
size 1. SocialMamba predicts trajectories only.


observed at pixel (uk,t , vk,t ), this satisfies
                               [uk,t , vk,t , 1]⊤ ∝ Ht [Xk , Zk , 1]⊤ .               (1)

Player tracking and reconstruction. We track players                                            Figure 7. Data pipeline. We reconstruct multi-person motion in a
with Deep-EIoU [29] and apply WHAM [72] to each track                                           shared court coordinate system by tracking players, registering the
to recover individual SMPL [47] body pose and shape. Let                                        court, reconstructing each player’s motion, and globally aligning
b̃i,t denote the bottom center of player i’s bounding box in                                    the reconstructions.
the image. We map this point onto the field as (Xi,t , Zi,t ) =
π(Ht−1 b̃i,t ), where π([a, b, c]⊤ ) = (a/c, b/c). We filter
abrupt displacements, interpolate gaps, and smooth each                                         Global alignment. We approximate camera intrinsics K
player’s ground trajectory.                                                                     using the image center as the principal point and the image
                                 Basket [55] MultiSports [42] WorldPose [35] GDance [37] HiK [78] Wusi [107]
                  Ours
                               WM↓ PA↓ ADE↓ WM↓ PA↓ ADE↓ WM↓ PA↓ ADE↓ WM↓ PA↓ ADE↓ WM↓ PA↓ ADE↓ WM↓ PA↓ ADE↓
Group             Mean         888   79.1   0.86   722   58.6   0.69    1306 69.7     1.29   181   78.8   0.14   258     56.2   0.24   282    76.8     0.24
forecasting       Best-of-5    832   82.4   0.80   704   60.0   0.67    1279 70.7     1.26   167   81.4   0.12   218     55.6   0.19   266    77.2     0.23

Action-conditioned Mean        906   82.8   0.88   859   74.7   0.82     788   67.7   0.77   185   78.3   0.14   242     56.1   0.22   274    76.6     0.24
reactions          Best-of-5   836   83.5   0.81   837   75.2   0.80     758   68.8   0.74   161   73.5   0.12   223     55.1   0.20   264    77.2     0.23


Table 5. Best-of-5 forecasting. Best-of-5: five rollouts per scene of a CVAE checkpoint; the rollout with the lowest scene W-MPJPE is
kept and all metrics are calculated with that rollout. WM: W-MPJPE (mm); PA: PA-MPJPE (mm); ADE (m).


diagonal (in pixels) as the focal length. On the field plane                    Method        PA-MPJPE      G-MPJPE      G-MPJPEpp      Drift        Driftpp
                                                                                                (mm)          (mm)         (mm)        (cm/m)        (cm/m)
Y = 0,
                 K −1 Ht ∝ [ rX,t rZ,t tt ],             (2)                    Ours-WHAM 43.0 / 41.0       1580 / 911     733 / 542   8.8 / 5.6   4.1 / 3.4
                                                                                Ours-GVHMR 41.5 / 40.0      1579 / 906     731 / 540   8.8 / 5.6   4.1 / 3.3
where the columns represent the field’s X and Z axes and                        SLAHMR [97] 74.4 / 71.9 8037 / 7086 1875 / 1524 44.6 / 40.3 10.4 / 9.9
origin in camera coordinates. We recover the vertical axis                      GLAMR [103] 67.9 / 66.1 12533 / 11023 1382 / 1159 69.5 / 61.0 7.7 / 7.0
from rZ,t ×rX,t , orthonormalize the axes, and transpose the
rotation to obtain Rc→f,t .                                                     Table 6. WorldPose reconstruction performance across 200 win-
    For player i, we rotate WHAM’s root orientation into the                    dows and 2,771 player-windows. Each entry reports the mean /
field frame and combine the smoothed ground position with                       median. The subscript pp denotes per-person alignment within
WHAM’s global root height:                                                      each window.
                 field           cam
                Ri,t   = Rc→f,t Ri,t ,
                                                                       (3)      Reconstruction assessment on WorldPose. Table 6 re-
                 pfield           WHAM
                  i,t = (Xi,t , Yi,t   , Zi,t )⊤ .
                                                                                ports multi-person reconstruction performance on 200 non-
After smoothing root yaw while preserving tilt, we recon-                       overlapping 8 s windows from WorldPose [35] at 25 fps,
struct each mesh in the shared field frame using WHAM’s                         covering 2,771 player-windows scored by all three meth-
local joint rotations and body shape.                                           ods. All metrics are calculated following [35]. Ours-
                                                                                WHAM reduces mean G-MPJPE by 80.3% relative to
Quality filtering. Different factors such as blurry motion,                     SLAHMR [97] and by 87.4% relative to GLAMR [103].
low resolution videos, occlusion, extreme camera angle and                      After aligning each player independently within each win-
scene switches, etc., may cause artifacts to the reconstruc-                    dow, Ours-WHAM achieves 61.0% lower than SLAHMR’s
tion. We retain reconstructions that satisfy the following                      error and 52.5% of GLAMR’s error. Our pipeline achieves
criteria:                                                                       comparable global reconstruction performance with either
• Translation. Each player tracklet must have a detec-                          WHAM [72] or GVHMR [71], with GVHMR yielding
   tion that projects inside the court in more than 80% of                      slightly better pose accuracy. GLAMR [103] reconstruc-
   its frames. Any player’s root must not move more than                        tions have been widely used for evaluation [39, 44, 49].
   0.5 m (95th percentile) between two consecutive frames.                      Together, these results support using our reconstructions as
• Homography. At least six detected court landmarks must                        training targets and evaluation references for multi-person
   be unoccluded, and their image positions must be free of                     motion forecasting.
   abrupt frame-to-frame jumps.
• Rotation. At least 50% of frames must have a valid root                       D. Dataset
   rotation, where the rotation matrix is approximately or-
   thonormal with determinant near one, and the root up-axis                    BASKET [55]. We collect 7,226 fixed 8-second clips,
   lies within 80◦ of vertical. We also require the frame-                      comprising ∼ 151 individual hours of motion and 75k valid
   to-frame heading changes to be at most 120◦ (95th per-                       player instances. We split the clips into 5,052 for training,
   centile).                                                                    698 for validation, and 1,476 for testing. No two clips over-
• Coverage. At least six players must each appear in at                         lap with each other. Each training clip is used once per
   least 60% of the sequence.                                                   epoch, and all validation and test clips are evaluated with-
    Overall the passing rate is 72.3% (7,226/10,000) for Bas-                   out temporal sampling.
ket [55], 90.9% (78,389/86,254) for MultiSports Basket-
ball, and 69.9% (255,544/365,474) for MultiSports Soccer.                       WorldPose [35]. We collect 89 soccer clips with an aver-
Soccer scenes have a lower passing rate due to the extreme                      age duration of 34 seconds, totaling approximately 51 min-
camera movement and scene switches.                                             utes of video and 13.4 individual hours of motion. We split
the clips into 62 for training, 9 for validation, and 18 for     than 150 observed frames, the missing leading frames are
testing. We randomly sample 64 windows per training clip         padded and masked. This yields 286 training, 34 validation,
per epoch and extract validation and test windows with a         and 37 test windows.
stride of 20 source frames, yielding approximately 468 and
1,547 windows, respectively.                                     E. Group-level behavioral analyses
                                                                 In Section 3.3, we introduce analyses on group style and
MultiSports [42]. We collect 1,277 videos across bas-            relational roles, and show the performance in Figure 5. We
ketball and soccer, comprising approximately 57 individual       provide more details in this section.
hours of motion. The basketball and soccer subsets contain
508 and 769 videos, with average durations of 16.6 and 20.5
seconds, respectively. We split the videos into 895 for train-   Group skill patterns. We randomly select 2,890 NBA
ing, 258 for validation, and 124 for testing. Each epoch, we     and NCAA clips from Basket [55]. We split the data by
randomly sample 80 windows per basketball training video         source video so that all clips from a given video belong to
and 10 per soccer training video. We extract validation and      a single split. The training set contains 1,445 clips (600
test windows with a stride of 20 frames, yielding 4,436 and      NBA, 845 NCAA), the validation set contains 723 (315
2,343 windows, respectively.                                     NBA, 408 NCAA), and the test set contains 722 (283 NBA,
                                                                 439 NCAA).
                                                                     To test whether forecasts capture league-specific patterns
GDance [37]. We use 1,582 sequences from AIOZ-                   of play, we train separate NBA and NCAA forecasters using
GDANCE, with an average duration of 38.0 seconds, com-           the same training protocol and freeze both for league classi-
prising approximately 60.5 individual hours of motion.           fication. We train the NBA and NCAA forecasters on 1,871
Each sequence contains 2–7 dancers, with 3.7 on average.         and 2,465 additional clips, respectively. These clips and
Following the official split, we use 1,268 sequences for         their source videos are disjoint from the 2,890 clips used
training, 161 for validation, and 153 for testing, excluding     for league classification. For each 8s motion sequence, both
sequences shorter than 200 frames. We extract 200-frame          models observe the first 6s and forecast all players’ motion
windows with a stride of 50 frames, yielding 24,716 train-       over the final 2s. A shared encoder embeds both forecasts,
ing, 2,939 validation, and 2,960 test windows.                   while a separate encoder embeds the ground-truth future.
                                                                 For each player, we compute the latent difference between
Humans-in-Kitchens [78]. HiK contains four continu-              each forecast and the ground-truth future, then concatenate
ous kitchen recordings totaling 7.3 hours and approximately      the two differences. A Transformer encoder uses the full
44.8 individual hours of motion. We extract 200-frame win-       8s sequence to assign one weight to each player. The clas-
dows with a stride of 50 frames and retain those containing      sifier uses the weighted differences to predict whether the
at least six people throughout, with at least two people each    sequence comes from the NBA or NCAA.
walking a total distance of at least 1.5 meters. The retained        To test whether the learned representations capture
windows cover 2.6 hours of recordings and approximately          league-specific patterns, we train a linear probe on each
22.0 individual hours of motion. We temporally split each        model’s final hidden representation to predict the league
recording into 70/15/15% training/validation/test partitions,    (models in Table 2). We train each probe for up to 1,000
removing boundary windows to ensure a gap of at least two        epochs with an early-stopping patience of 50 epochs.
window lengths between partitions. This yields 2,568 train-
ing, 531 validation, and 544 test windows.                       Dance form metrics. To test whether forecasts follow
                                                                 group form, we evaluate the forecasts from the same test
Wusi [107]. We use 318 sequences from the Wusi Bas-              set as Table 2 with two metrics.
ketball Training Dataset [107], captured at 25 FPS, with an      • Formation change accuracy. For each eligible dancer
average duration of 7.4 seconds, comprising approximately          pair, we use the slope of their distance over time to clas-
3.3 individual hours of motion. Each sequence contains             sify the pair as approaching (below −0.05 m/s), separat-
5 players performing intense basketball drills, represented        ing (above 0.05 m/s), or stable (otherwise). We report the
as 15-joint 3D skeletons. Since no official validation split       percentage of forecast labels that match the ground truth,
is provided, we split at the sequence level with an 8:1:1          averaged over scenes.
ratio, using 254 sequences for training, 32 for validation,      • Movement direction similarity. For each dancer, we es-
and 32 for testing, excluding sequences shorter than 100           timate a 2D velocity from the per-axis slopes of their posi-
frames. We extract non-overlapping 200-frame (8-second)            tion relative to the group center, computed separately for
windows, using the first 6 seconds as observation and the          the forecast and ground truth. We score dancers whose
last 2 seconds as prediction target; for windows with fewer        ground-truth relative speed exceeds 0.05 m/s using cosine
  similarity between the two velocities. A static forecast
                                                                to split all tracklet ids into exactly two teams that
  (relative speed ≤ 10−6 m/s) receives a score of zero. We
                                                                are mutually consistent with the pairwise answers.
  average first over scored dancers in each scene, then over
                                                                (3) Fill in final output LAST, after everything else:
  the 1,831 scenes with at least one scored dancer.
                                                                a single line starting with the literal text ‘FINAL
                                                                OUTPUT ’ followed by a Python-literal list of ex-
Relational roles. To test whether forecasts capture team        actly three items – a dict mapping every tracklet id
roles, we train a six-layer Transformer on ground-truth mo-     to its question-(1) same player value (true, false, or
tion to distinguish teammates from opponents. The Trans-        null), then the team a list from question (2), then
former encodes 2s of motion per player across time and          the team b list from question (2). Do not omit any
players, and an MLP predicts a teammate score for each          tracklet id from the dict, and do not drop or shorten
player pair. We train for up to 60 epochs with early stop-      the bbox consistency/team assignment reasoning to
ping based on validation pairwise accuracy. At test time, we    make room for this – final output only summarizes
apply the trained model to forecast motion and use spectral     what you already answered above, it replaces noth-
clustering on the predicted pairwise scores to assign players   ing. Respond ONLY with JSON matching the pro-
to teams.                                                       vided schema.
    For team classification linear probe, we use the same       User: This clip has {N } tracked players with
probing feature as the group skill classification. We project   crops at both the first and last valid frame. Track-
each player’s feature with a shared linear map and take the     let ids: {ids}. Then, for every tracklet: Track-
dot product of the two projections to predict the team re-      let {id} – first frame crop: <image> Track-
lationship of the pair. The model is trained for up to 300      let {id} – last frame crop: <image>.               Fi-
epochs, with early stopping on validation pairwise accuracy.    nally: Now answer all three parts for tracklet ids
During inference the model predicts all the pairwise rela-      {ids}: (1) bbox/identity consistency per tracklet
tionships and applies spectral clustering to determine the      id (same player is true/false/null), (2) judge ev-
final assignment.                                               ery one of these pairs for same-team membership
    We use GPT-4o [30] to generate pseudo-labels for team       first: {pairs}, then output team a/team b consis-
affiliation. For all three datasets, we use the same videos     tent with your pairwise judgments, covering every
and data splits as in Table 2. For each tracklet, we provide    tracklet id exactly once, and (3) final output: ‘FI-
player crops from its first and last frames within the win-     NAL OUTPUT ’ followed by a Python-literal list of
dow. We use separate prompts for basketball and soccer, as      [{tracklet id: same player value (true/false/null) for
shown below.                                                    every id in {ids}}, team a, team b].
                                                                Assistant: JSON with the per-tracklet same player
   Basketball (Basket and MultiSports)
                                                                answers, the pairwise same team answers, team a,
   System: You are assisting with a basketball                  team b, and the final output line.
   computer-vision QA task. You will be shown
   cropped images of tracked players from two dif-              Soccer (WorldPose)
   ferent moments in a short clip: the first frame and
   the last frame in which each tracklet id is visible.         System: You are assisting with a soccer (foot-
   For every tracklet id you will see two crops labeled         ball) computer-vision QA task. You will be shown
   ‘first frame’ and ‘last frame’. Answer three ques-           cropped images of tracked players from two differ-
   tions: (1) For every tracklet id, do the first-frame         ent moments in a short clip: the first frame and
   crop and last-frame crop still show the same per-            the last frame in which each tracklet id is visible.
   son – i.e. did the tracking bounding box drift onto          For every tracklet id you will see two crops labeled
   a different player, a referee, or the background be-         ‘first frame’ and ‘last frame’. Answer three ques-
   tween the two frames? Answer same player as true             tions: (1) For every tracklet id, do the first-frame
   if they clearly show the same player, false if they          crop and last-frame crop still show the same per-
   clearly show a different player (or the box is on a          son – i.e. did the tracking bounding box drift onto
   referee, the crowd/background, or otherwise not the          a different player, a referee, or the background be-
   tracked player), or null if you cannot tell confidently      tween the two frames? Answer same player as true
   either way. (2) For every unordered pair of track-           if they clearly show the same player, false if they
   let ids, decide whether the two players are on the           clearly show a different player (or the box is on
   same team (same jersey color/appearance). Only af-           a referee, the crowd/background, or otherwise not
   ter judging all pairs, use those pairwise judgments          the tracked player), or null if you cannot tell con-
fidently either way. (2) For every unordered pair
of tracklet ids, decide whether the two players are
on the same team (same jersey color/appearance).
Referees and goalkeepers wear a jersey color dis-
tinct from both outfield teams’ colors – if a track-
let is a referee or a goalkeeper, it does not belong
to either team; put it in refs or goalkeeper instead
of team a/team b, and do not let it force a pairwise
same team=true match with an outfield player just
because it’s on the same side of the pitch. Only af-
ter judging all pairs, use those pairwise judgments to
split the outfield tracklet ids into exactly two teams
that are mutually consistent with the pairwise an-
swers, with every remaining (non-outfield) track-
let id in refs or goalkeeper – team a, team b, and
refs or goalkeeper together must cover every track-
let id exactly once. (3) Fill in final output LAST, af-
ter everything else: a single line starting with the lit-
eral text ‘FINAL OUTPUT ’ followed by a Python-
literal list of exactly four items – a dict mapping ev-
ery tracklet id to its question-(1) same player value
(true, false, or null), then the team a list from ques-
tion (2), then the team b list from question (2), then
the refs or goalkeeper list from question (2). Do not
omit any tracklet id from the dict, and do not drop or
shorten the bbox consistency/team assignment rea-
soning to make room for this – final output only
summarizes what you already answered above, it re-
places nothing. Respond ONLY with JSON match-
ing the provided schema.
User: This clip has {N } tracked players with crops
at both the first and last valid frame. Tracklet ids:
{ids}. Then, for every tracklet: Tracklet {id} – first
frame crop: <image> Tracklet {id} – last frame
crop: <image>. Finally: Now answer all three
parts for tracklet ids {ids}: (1) bbox/identity consis-
tency per tracklet id (same player is true/false/null),
(2) judge every one of these pairs for same-
team membership first: {pairs}, then output
team a/team b/refs or goalkeeper consistent with
your pairwise judgments – referees and goalkeepers
wear a distinct jersey color from both outfield teams
and go in refs or goalkeeper, not team a/team b –
covering every tracklet id exactly once across the
three lists, and (3) final output: ‘FINAL OUTPUT
’ followed by a Python-literal list of [{tracklet id:
same player value (true/false/null) for every id in
{ids}}, team a, team b, refs or goalkeeper].
Assistant: JSON with the per-tracklet same player
answers, the pairwise same team answers, team a,
team b, refs or goalkeeper, and the final output
line.
