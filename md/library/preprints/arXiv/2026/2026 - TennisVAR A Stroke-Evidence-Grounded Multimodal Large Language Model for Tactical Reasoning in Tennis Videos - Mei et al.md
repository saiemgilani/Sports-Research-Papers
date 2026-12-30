<!-- source: library/preprints/arXiv/2026/2026 - TennisVAR A Stroke-Evidence-Grounded Multimodal Large Language Model for Tactical Reasoning in Tennis Videos - Mei et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.12920 -->
<!-- authors: Yifan Mei; Qingling Shi; Changli Wu; Jiayuan Rao; Jiayi Ji; Liujuan Cao -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# TennisVAR: A Stroke-Evidence-Grounded Multimodal Large Language Model for Tactical Reasoning in Tennis Videos

                                             TennisVAR: A Stroke-Evidence-Grounded Multimodal Large Language Model
                                                              for Tactical Reasoning in Tennis Videos
                                                        Yifan Mei1 , Qinglin Shi1 , Changli Wu1,2† , Jiayuan Rao3 , Jiayi Ji1 , Liujuan Cao1∗
                                                                      1
                                                                          Key Laboratory of Multimedia Trusted Perception and Efficient Computing,
                                                                                    Ministry of Education of China, Xiamen University
                                                                                                2
                                                                                                  Shanghai Innovation Institute
                                                                              3
                                                                                School of Artificial Intelligence, Shanghai Jiao Tong University


                                                                          Abstract                              2024; Bai et al. 2025a) have substantially improved event-
                                                                                                                level understanding. Yet understanding a sports match re-
                                             Sports-video understanding is moving beyond event recogni-         quires more than recognizing individual actions; it also re-
                                             tion toward explaining how actions collectively shape match        quires explaining how those actions interact to shape the
                                             progression. However, existing tennis-video methods either         progression of play. This is particularly important in tennis,
                                             perceive individual strokes without modeling their tactical de-    where the natural unit of understanding is an entire rally
arXiv:2608.12920v1 [cs.CV] 13 Aug 2026




                                             pendencies or generate high-level analyses without grounding
                                             them in the underlying events. To bridge this perception-to-
                                                                                                                rather than an isolated stroke.
                                             understanding gap, we formulate stroke-evidence-grounded              Existing tennis-video research has progressed along two
                                             tactical reasoning, a new rally-level task that requires mod-      largely separate directions. Ball-tracking methods and fine-
                                             els to jointly predict an open-ended answer, a hierarchical        grained event benchmarks can localize racket–ball contacts
                                             tactic label, an ordered sequence of supporting strokes, and       and recognize attributes such as the hitter, stroke type, di-
                                             decisive key actions, with each evidence stroke anchored to        rection, and outcome (Huang et al. 2019; Liu et al. 2025).
                                             its racket–ball contact frame. We further introduce TRACE          They provide precise event-level perception, but largely treat
                                             (Tactical Reasoning with Action-Chain Evidence in Tennis),         strokes independently and cannot explain their tactical in-
                                             a large-scale expert-annotated benchmark containing 11,189         teractions. Recent video-language models instead represent
                                             rally videos, 41,485 stroke events, 25,429 tactical units, and
                                             11,189 question–answer pairs. TRACE unifies fine-grained
                                                                                                                rallies as ordered stroke sequences and generate professional
                                             stroke attributes, cross-stroke tactical relations, hierarchical   commentary and analysis (Li et al. 2026; Xia et al. 2025;
                                             tactic annotations, and evidence-grounded questions across         Rao et al. 2025; Xia et al. 2026), enabling higher-level se-
                                             factual perception, tactical understanding, and decision rea-      mantic understanding. However, their predictions may rely
                                             soning. Building on TRACE, we propose TennisVAR (Tennis            on rally outcomes or language priors without explicit ground-
                                             Video Action-chain Reasoner), an evidence-grounded multi-          ing in the underlying events. This creates a fundamental
                                             modal large language model that follows an “event–relation–        perception-to-understanding gap: existing methods nei-
                                             evidence–tactic” reasoning paradigm. An Event Parsing Mod-         ther reconstruct how earlier strokes shape subsequent deci-
                                             ule converts continuous rallies into explicit stroke-event se-     sions nor identify the specific strokes supporting a tactical
                                             quences, while a Tactical Graph-Guided Temporal Reasoner           conclusion, making it difficult to verify whether an analysis
                                             jointly models rally progression and same-player decision de-
                                             pendencies to identify question-relevant evidence and decisive
                                                                                                                truly reflects the rally process.
                                             actions. TennisVAR achieves 73.04 T-F1@8, 56.19 T-IoU@4,              To bridge this gap, we formulate stroke-evidence-
                                             and 70.98 hierarchical tactic F1, outperforming the strongest      grounded tactical reasoning, which requires models to de-
                                             supervised baselines by 19.94, 33.03, and 6.08 points, respec-     rive tactical conclusions from the specific stroke events that
                                             tively. More importantly, it substantially improves the local-     support them. Given a rally video and a natural-language
                                             ization and attribution of stroke-level evidence supporting its    question, a model must jointly predict an open-ended answer,
                                             predictions.                                                       a hierarchical tactical label, an ordered sequence of support-
                                             Project page: https://whynotgit2025.github.io/TennisVAR/.          ing strokes, and a subset of decisive key actions, with each
                                                                                                                evidence stroke anchored to its corresponding racket–ball
                                                                                                                contact frame. The task therefore evaluates not only whether
                                                                   Introduction                                 a tactical answer is correct, but also whether the model can
                                                                                                                reconstruct and ground the reasoning process behind it.
                                         Sports video understanding is evolving from action recogni-               To support this task, we construct TRACE (Tactical
                                         tion and event localization toward rally-level description, re-        Reasoning with Action-Chain Evidence in Tennis), a large-
                                         lational reasoning, and tactical analysis (Deliège et al. 2021;        scale, expert-annotated benchmark for rally-level tactical rea-
                                         Shao et al. 2020). Advances in multimodal large language               soning. TRACE contains 11,189 rally videos, 41,485 stroke
                                         models (MLLMs) (Zhang, Li, and Bing 2023; Maaz et al.                  events, 25,429 tactical units, and 11,189 question–answer
                                                                                                                pairs. Each rally is annotated with fine-grained stroke at-
                                         ∗                                   †
                                             Corresponding author.               Project leader.                tributes, cross-stroke tactical relations, and explicit links

between tactical answers and their supporting evidence.                                   Related Work
TRACE further introduces a hierarchical tactic ontology             Fine-Grained Sports Video Understanding
with 6/17/25 classes and organizes its questions and evi-
dence chains into three progressive reasoning levels: factual       Sports benchmarks increasingly expose fine-grained tem-
perception, tactical understanding, and decision reasoning.         poral and semantic structure. SoccerNet-v2 supports action
By unifying stroke perception, relational reasoning, tactical       spotting and replay grounding in broadcast soccer (Deliège
prediction, and evidence attribution, TRACE provides a sys-         et al. 2021); FineGym and FineDiving decompose complex
tematic test of whether a model can move from recognizing           routines into structured actions or phases (Shao et al. 2020;
individual events to understanding the tactical progression         Xu et al. 2022); and F3 Set provides dense timestamps for fast,
of an entire rally.                                                 frequent events, including tennis strokes (Liu et al. 2025).
   General-purpose MLLMs remain limited in rally-level tac-         Domain-specific vision–language work further addresses
tical reasoning. While they can recognize individual strokes        soccer understanding and commentary generation (Rao et al.
and generate fluent descriptions, they often fail to organize       2025, 2024). These studies establish structured events as an
temporally distributed events into a coherent tactical chain,       important basis for sports understanding, but primarily eval-
distinguish setup strokes from decisive actions and outcomes,       uate event predictions or generated descriptions. Our work
or identify the evidence that supports a tactical conclu-           instead evaluates whether a high-level tactical judgment is
sion (Fu et al. 2025; Wu et al. 2024a; Xiao et al. 2024). The       supported by the relevant domain events.
central challenge is therefore not merely recognizing what
                                                                    Tennis Video Understanding and Tactical Analysis
happened, but modeling how strokes functionally depend on
one another and jointly shape the rally. Without explicit rela-     Tennis analysis has progressed from ball tracking to struc-
tional structures and supervised evidence selection, MLLMs          tured rally modeling. TrackNet estimates fast ball trajecto-
may generate plausible analyses that are weakly grounded in         ries with heatmap representations (Huang et al. 2019), and
the actual match process.                                           F3 Set provides precise contact timestamps and composi-
   To address this challenge, we propose TennisVAR (Ten-            tional stroke labels (Liu et al. 2025). TennisTV evaluates
nis Video Action-chain Reasoner), an evidence-grounded              MLLMs on ordered stroke sequences at stroke and rally lev-
MLLM that performs structured reasoning from stroke events          els (Bao and Zhang 2025), while TennisExpert combines
to tactical conclusions. TennisVAR first introduces an Event        structured parsing with hierarchical temporal memory for
Parsing Module (EPM) that converts a continuous rally video         analytical commentary (Liu et al. 2026). These methods im-
into an ordered sequence of semantically explicit stroke            prove perception and domain-specific generation, but do not
events, providing discrete and interpretable primitives for         treat the supporting strokes of each tactical conclusion as
reasoning. It then employs a Tactical Graph-Guided Tem-             an explicit prediction target. TRACE associates each tacti-
poral Reasoner (TGTR), which constructs a typed graph               cal answer with semantically indexed evidence strokes, their
over these events and jointly models two complementary              contact frames, and a subset of decisive key actions. Mod-
dependencies: the temporal progression between consecutive          els must therefore predict both the answer and the ordered
strokes and the same player’s decision transitions across inter-    strokes that justify it, enabling direct evaluation of event–
vening opponent returns. Conditioned on the question, TGTR          tactic reasoning.
identifies supporting evidence and decisive actions and in-
tegrates them for hierarchical tactical prediction and answer       Evidence-Grounded Video Reasoning
generation. This structured “event–relation–evidence–tactic”        General-purpose video-language models enable open-ended
paradigm explicitly reconstructs how a tactic unfolds across        interaction with video content (Zhang, Li, and Bing 2023;
strokes, making each tactical conclusion traceable to the rally     Maaz et al. 2024; Bai et al. 2025a; Zhou et al. 2025), while
events that support it.                                             benchmarks such as Video-MME and LongVideoBench
   Our main contributions are threefold:                            evaluate temporal reasoning over extended videos (Fu et al.
                                                                    2025; Wu et al. 2024a). Grounded VideoQA further exam-
 • We formulate stroke-evidence-grounded tactical rea-              ines whether answers are supported by relevant evidence:
   soning, a new task that jointly predicts tactical answers,       NExT-QA and NExT-GQA study causal and temporal rea-
   hierarchical labels, supporting strokes, and decisive ac-        soning (Xiao et al. 2021, 2024), MMR-V considers mul-
   tions, extending sports-video understanding from event           tiple temporally distributed evidence segments (Zhu et al.
   recognition to evidence-grounded tactical reasoning.             2026), and CaST-Bench evaluates multi-evidence causal
                                                                    chains (Zhang et al. 2026). These works demonstrate that
 • We introduce TRACE, the first large-scale expert-
                                                                    answer correctness alone is insufficient for reliable video rea-
   annotated benchmark that unifies fine-grained stroke
                                                                    soning. Unlike generic temporal grounding, TRACE repre-
   events, cross-stroke tactical relations, hierarchical tactics,
                                                                    sents evidence as chronologically ordered stroke events with
   and evidence-grounded question answering.
                                                                    explicit tennis semantics. It jointly evaluates hierarchical
 • We propose TennisVAR, an evidence-grounded MLLM                  tactical prediction, evidence-stroke localization, key-action
   with an “event–relation–evidence–tactic” paradigm. It ex-        identification, and contact-frame accuracy. To our knowl-
   plicitly parses stroke events and models rally progression       edge, TRACE is the first tennis-video benchmark to make
   and same-player decision dependencies for traceable tac-         the stroke-level evidence supporting tactical answers an ex-
   tical prediction.                                                plicit target of both supervision and evaluation.

                                                Dataset Construction Pipeline                                                                                       Benchmark Overview
     Rally-level Multimodal Data Preparation                        Evidence-Grounded Tactical Annotation




                                                                                                                                Video
                                               Rally                                    Evidence Chain Construction                                                                                                 ...
          Video            Json
                                             summary
                                                                       Prompt




                                                                                                                                Perception
                                                                                      Setup      Key action     Tactic result                                     Rally-level Multimodal Perception
    Evidence-Grounded Expert QA Generation
                                  Tactical Value Scoring                                 Tactical Unit Generation                                         Video Metadata                   Match Context                      Events
                                                                       GPT-5
                  Prompt                    Low                                      Level 1       Level 2            Level 3
                                      simple event fact
                                                                                                                                                                       Tactical Understanding
                                          Moderate




                                                                                                                                Understanding
                                                                                                                                                           return plus one attack                              approach
                                     tactic construction                  Tactical Annotation Verification                                                                                                     transition
                                            High                                                                                                level 1：B
                                       decision insight                        Comprehensive Expert Review                                      level 2：B2Setup shots：[1,2,3]                                                         ...
                                                                                                                                                key action shots：[4]
                                                               Tennis                Full review and
           Value-guided question selection                   Expert Panel           manual correction                                           tactic result：continued without terminal effect
           Decision Reasoning

         Tactical Understanding                              Semi-Automatic Tactical Reasoning QA Verification                                                 Evidence-grounded Tactical Reasoning
                                             Question                                                                                                                  User
         Factual Understanding                                                          Question–Answer Correctness




                                                                                                                                Reasoning
                                                                                                                                                                       What pattern change did [Player Near] make late in the rally
                                                                                                                                                 Q1 Factual
                                                                                        Evidence Chain Consistency                                                     that led to [Player Far]'s error?
        Evidence & Reasoning Chain Construction
                                                                                        Tactical Reasoning Validity                              Q2 Tactical                  Evidence -> Key Action -> Explanation
                                                                  Expert                                                                                                                                                  TennisVAR
                                                            Screening & checking        Reasoning Chain Completeness                                                   "[Player Near] moved from a cross-court backhand return to an
                                                                                                                                                 Q3 Decision           inside-out forehand groundstroke, and the rally later ended with
    Evidence   Key Action         Explanation    Answer                                                                                                                [Player Far]'s unforced backhand error."




Figure 1: Construction pipeline and benchmark overview of TRACE. Left: Densely annotated strokes are organized into
tactical units consisting of setup strokes, key actions, and locally observable outcomes. Expert-verified units are then used
to construct evidence-grounded QA instances. Right: TRACE contains three progressive reasoning levels: factual perception,
tactical understanding, and decision reasoning. Each rally may contain multiple tactical units but is paired with one QA instance.


          Task Formulation and Benchmark                                                                          Grand Slams, tour-level tournaments, the Olympic Games,
                   Construction                                                                                   and team competitions. As shown in Fig. 1, the benchmark
                                                                                                                  is constructed in three stages.
Task Formulation
                                                                                                                  Rally structuring. We convert the original annotations
Given a rally video V with N ordered strokes and a question
                                                                                                                  into an ordered sequence of stroke facts, including the
q, the model predicts
                                                                                                                  hitter, court region, action, technique, direction, forward
    (a, z, E, K, r) = fθ (V, q), K ⊆ E ⊆ {1, . . . , N },                                      (1)                movement, and outcome. Player identities are replaced with
                                                                1     2      3
                                                                                                                  the camera-relative roles [Player Near] and [Player
where a is an open-ended answer, z = (z , z , z ) is a hierar-                                                    Far]. Rally length, winner, and termination type are then
chical tactic label, E is the ordered set of supporting strokes,                                                  derived to form a structured rally summary.
K contains the decisive key actions, and r is an evidence-
grounded rationale. Each evidence stroke is linked to its                                                         Tactical annotation. We define a three-level tactical hier-
racket–ball contact frame, allowing semantic evidence iden-                                                       archy containing 6, 17, and 25 classes, respectively, including
tification and temporal localization to be evaluated jointly.                                                     a no-primary-tactic class for rallies without a salient tacti-
    For benchmark construction, each rally is also organized                                                      cal structure. Based on the structured rally facts, a language
into question-independent tactical units. Each unit specifies                                                     model proposes candidate tactical units, each describing the
a hierarchical tactic, the executing player, setup strokes, key                                                   corresponding tactical setup, key actions, and locally observ-
actions, and a locally observable outcome. In contrast, E                                                         able outcome. Before formal annotation, three tennis experts
and K are question-conditioned and include only the strokes                                                       are calibrated using a shared set of examples. Each candi-
needed to answer q. TRACE organizes questions into three                                                          date tactical unit is reviewed by at least two experts, while
levels: Q1: Factual perception. Questions target directly ob-                                                     ambiguous cases are jointly adjudicated. Units involving un-
servable stroke or rally facts, such as the hitter, technique,                                                    supported intent inference, irrelevant setup strokes, or unob-
direction, or termination type. Q2: Tactical understanding.                                                       servable outcomes are corrected or discarded.
Questions require reasoning across strokes to identify tac-                                                       QA and Evidence annotation. To reduce model-specific
tical setups, directional patterns, attack–defense transitions,                                                   phrasing bias, we use multiple language-model families to in-
or offensive–defensive responses. Q3: Decision reasoning.                                                         dependently generate candidate question–answer pairs from
Questions examine evidence-supported decisions and their                                                          the verified tactical units and rally facts. With the identities
locally observable consequences, such as a player’s response                                                      of the generating models concealed, human annotators select
to a net approach and the resulting benefit or risk.                                                              and rewrite the candidates based on tactical relevance, evi-
                                                                                                                  dence completeness, and reasoning value. For each retained
TRACE Benchmark Construction                                                                                      QA instance, we annotate the minimal supporting-stroke set
TRACE extends the densely timestamped tennis events in                                                            E, its decisive key-action subset K, and a rationale organized
F3 Set (Liu et al. 2025) from event detection to multi-stroke                                                     as “tactical setup–key action–observable outcome.” All fields
tactical reasoning and evidence-grounded QA. Its source                                                           must remain consistent with the verified rally events. Further
videos cover men’s and women’s professional matches from                                                          details are provided in the supplementary material.

                                                                           TENNIS INPUT                                                                                                Trainable                     Frozen
                                                                                                                                                                                                  Qwen3-VL-8B




                                                                                                            Question
                                                                                                            Tactical
                                                                                                                           What attacking opportunities did
  Video
  Rally


                                                                                                                            [Player Far] create by moving                                        Visual Encoder
                                                                                                                              forward during the rally?

                                                                                                                                                                                                 Qwen3-VL LLM

                                                         F3ED Stroke Event Parser                                          Tactical Graph-Guided
        DINOv3                                                                         ···         800-D                    Temporal Reasoning                                                    Textual LoRA
    Visual Semantics
                                                                                                                                                          Question
                                                                Temporal Attention                             MotionAdapter
                                                                                                                                                          Encoder
                             Frame Feature Fusion
  768-D                ···
                                                                                                                                   256-D

                                                          Contact                   Stroke                          Graph                                  Evidence
           Motion                                        Detection                 Attribute                     Transformer                                 Head
          Statistics
                                                                                                                                   Evidence Router                                  Level1: D Level2: D2 Level3: net-attack
  24-D                 ···                                 Predicted Stroke Graph                                                                                                   Evidence-Shot: [7,8,9] Key-action-shot: [8]
                                                                    Same-Player Relation                               Evidence/Key Action           Tactical
                                                                                                                                                                                    Explanation:    ···    [Player Far] hit a




                                                                                                                                                                       Candidates
                                                                                                                            Selection                 Heads




                                                                                                                                                                        Evidence
                                                      Player      Player      Player               Player      Shot 1      3.9%                                                     forehand ··· and moved forward, earned a net
          TrackNet                                     Near        Far         Near
                                                                                             N      Far                                              Level1/2/3
                                                                                                                                                                                    attack opportunity ··· and then finished the
                                                                                             ···
                                                                                                               Shot 2           10.4%               Answer Type
        Ball Trajectory                                                                                        Shot 3                      58.9%         ···                        point with a cross-court backhand volley winner.
                                                     SHOT 1       SHOT 2      SHOT 3               SHOT N                                          Top-K Strokes
                                                                                                               Shot 4    0.8%
                                                                                                                                                     global/local
                                                                                                               Shot 5              18.8%            video frames                    Answer：··· a chance to finish ··· and converted
  8-D                  ···                                                                                     Shot 6       7.2%                                                    it with a cross-court backhand volley ···
                                                                     Temporal Relation


   Multicue Perception                                         EPM Event Parsing                                   TGTR Tactical Reasoning                                           Grounded Tactical Answer

Figure 2: Overview of TennisVAR. Event Parsing reconstructs contact-centered strokes from complementary visual cues.
Tactical Reasoning organizes them through temporal and same-player relations, routes question-relevant evidence, and predicts
the hierarchical tactic. Selected events and sparse global frames support grounded answer generation.


Benchmark Scale and Statistics                                                                                               language model only verbalizes this evidence-bearing struc-
TRACE contains 11,189 rallies from 109 matches featuring                                                                     ture.
72 players, including 41,485 stroke events, 25,429 expert-                                                                   Event Parsing Module
verified tactical units, and 11,189 open-ended QA instances.
Each rally is paired with one QA instance and contains 2.27                                                                  Racket–ball contacts are brief but tactically decisive. To pre-
tactical units on average.                                                                                                   serve them, we fuse appearance, short-term motion, and ball-
   The data are split at the source-match level into 7,119                                                                   trajectory cues:
                                                                                                                                           xt = ϕfuse [xapp     mot
                                                                                                                                                                    ; xball
                                                                                                                                                                            
training, 1,805 validation, and 2,265 test rallies, preventing                                                                                           t ; xt        t ] .             (3)
match-specific information from being shared across sub-
                                                                                                                             DINOv3 (Siméoni et al. 2026) captures players and court
sets. The three-level 6/17/25 tactical hierarchy covers serve,
                                                                                                                             context, the motion stream captures abrupt changes, and
return, baseline construction, net transition, and defensive
                                                                                                                             TrackNet (Huang et al. 2019) provides the ball trajectory.
counterattack tactics. The QA dataset contains 3,643 Q1,
                                                                                                                               A local-to-global F3ED encoder (Liu et al. 2025) localizes
6,376 Q2, and 1,170 Q3 instances.
                                                                                                                             contacts and predicts observable stroke attributes. Temporal
                                                                                                                             decoding produces
                                                    Method
                                                                                                                                                      Ŝ = {si }N̂
                                                                                                                                                                i=1 ,                 si = (τi , xτi , η i ),                     (4)
Overview
                                                                                                                             where τi is the contact frame, xτi is its fused visual feature,
TennisVAR reorganizes a rally from a frame sequence into                                                                     and η i contains the hitter, stroke type, direction, and out-
a question-conditioned tactical event structure. Given V =                                                                   come. This sequence is the shared interface between visual
{It }Tt=1 and question q, its computation is                                                                                 perception and tactical reasoning. We train contact detection
                                                                                                                             with continuous-target focal binary cross-entropy (Lin et al.
 Ŝ = PθP (V), (ẑ, Ê, K̂) = RθR (Ŝ, q), (â, r̂) = DθD (C(q)),                                                            2017) and supervise attributes only at annotated contacts:
                                                               (2)
where Θ = (θP , θR , θD ); Ŝ is a predicted stroke-event se-                                                                                                       Levt = Ldet + λattr Lattr .                                   (5)
quence; ẑ, Ê, and K̂ are the tactic, supporting strokes, and key                                                              The EPM therefore establishes the contact-aligned seman-
actions; and â and r̂ are the answer and rationale. Evidence                                                                tic units on which all subsequent relations and evidence pre-
contact frames are inherited from Ŝ rather than predicted                                                                   dictions are defined.
separately.
   As shown in Fig. 2, the Event Parsing Module                                                                              Tactical Graph-Guided Temporal Reasoner
(EPM) converts the video into contact-centered seman-                                                                        A tactic emerges from dependencies among strokes rather
tic strokes, while Tactical Graph-Guided Temporal Rea-                                                                       than from any stroke in isolation. TGTR captures both the
soning (TGTR) models their dependencies and routes the                                                                       chronological exchange and each player’s action transitions
question-relevant action chain into tactical prediction. The                                                                 across intervening returns.

Relational event structure. Each stroke forms a node                                    Experiments
whose token combines its visual feature, timestamp, rally         Experimental Setup
position, and attributes. We construct
                                                                  TennisVAR uses Qwen3-VL-8B (Bai et al. 2025a) as its
                 G = (Vs , Rtime ∪ Rplayer ),               (6)   vision-language generator. The EPM employs an F3ED en-
where Rtime links adjacent strokes and Rplayer links              coder that combines DINOv3 appearance features, short-
successive actions by the same predicted player across            term motion features, and TrackNet ball-trajectory features,
an intervening return. Relation-conditioned message pass-         followed by local temporal modules and a temporal Trans-
ing (Schlichtkrull et al. 2018) followed by a Trans-              former. It is trained for 40 epochs with AdamW (Loshchilov
former (Vaswani et al. 2017) yields contextualized stroke         and Hutter 2019), a batch size of 64, and a learning rate of
tokens {gi } and a rally representation gG . All nodes and        2 × 10−4 . TGTR is trained for 120 epochs with AdamW, a
relations come from EPM predictions.                              batch size of 64, and a learning rate of 1.5 × 10−3 . We set
                                                                  λE = λK = 2.0, λ1 = λ2 = λ3 = 1.0, and λS = 0.5.
Evidence-routed tactical inference. Because a rally may           For answer generation, all pretrained Qwen3-VL parameters
contain several tactical patterns, two question-conditioned       are frozen and rank-32 LoRA modules (Hu et al. 2022) are
heads score whether stroke i supports the answer (h = E) or       optimized for 5 epochs with a learning rate of 2 × 10−5 and
is a key action (h = K):                                          an effective batch size of 32. Training uses 8×NVIDIA H20
                                                                  96GB GPUs.
 uhi = fh ([gi ; q]),      phi = σ(uhi ),       h ∈ {E, K}. (7)

Let ph = (phi )N̂
                                                                  Main Results
                 i=1 . The selected evidence is ordered by
contact time, key actions are restricted to this set, and         Evaluation metrics. We evaluate the model from three as-
F̂ = (τi )i∈Ê . With αi = softmaxi (uE                           pects: evidence localization, understanding, and linguistic
                                            i ), the Evidence
Router forms                                                      quality. For evidence localization, we use Temporal F1@8,
                                             !                    Temporal F1@16, Temporal IoU@4, Frame Accuracy@8,
                                X                                 and Frame Accuracy@16 to measure how well the predicted
              gR = Fuse gG ,        αi gi , q .           (8)     evidence strokes match the reference evidence under differ-
                                     i
                                                                  ent temporal and frame-level criteria. For understanding,
The three tactic heads operate on gR , so evidence participates   we use Hierarchical Tactic F1 and Key-action Accuracy. Hi-
in tactical prediction rather than being attached afterward.      erarchical Tactic F1 evaluates tactical predictions under a
                                                                  hierarchical taxonomy, while Key-action Accuracy measures
Learning in the predicted event space. To avoid oracle            whether the decisive stroke in a rally is correctly identified.
stroke indices, we align annotated evidence frames F with         For linguistic quality, we use BLEU-4 (Papineni et al. 2002),
predicted contacts T̂ = {τi } through maximum-cardinality,        ROUGE-L (Lin 2004), and CIDEr (Vedantam, Zitnick, and
minimum-offset one-to-one matching:                               Parikh 2015). Together, these metrics assess whether the
                                  X                               model truly understands tactical information and grounds its
              π ⋆ = arg min           |f − τ |.       (9)
                            max
                          π∈Πδ                                    answers in video evidence, rather than relying only on lan-
                                   (f,τ )∈π
                                                                  guage patterns or response templates. The Total score is com-
Here Πmax       contains admissible maximum-cardinality           puted by first averaging the metrics within each group and
         δ
matchings within temporal tolerance δ. Matched events             then combining the evidence, tactical, and language groups
receive evidence and Key-action labels. Let Ltac =                with weights of 0.50, 0.30, and 0.20, respectively. All metrics
P3                                                                are reported on a 0–100 scale.
   ℓ=1 λℓ Lℓ . TGTR is optimized by

     LTGTR = λE LE + λK LK + Ltac + λS LS .                (10)   Baselines. We compare TennisVAR with zero-shot open-
                                                                  weight and proprietary MLLMs. Open-weight models in-
Here LE and LK are grounding losses, Lℓ supervises tactic         clude Llama-4-Scout and Llama-4-Maverick (Meta AI
level ℓ, and LS is an auxiliary semantic loss. Training in the    2025), DeepSeek-VL2 (Wu et al. 2024b), Qwen2.5-VL-
predicted event space reduces the gap between training and        3B/7B (Bai et al. 2025b), and Qwen3-VL-8B (Bai et al.
inference.                                                        2025a). Proprietary models include Gemini-3-Pro and
Answer realization and inference. The language model              Gemini-3.1-Pro (Google DeepMind 2025, 2026), Claude-
receives sparse global frames, local windows around selected      Opus-4.6 and Claude-Sonnet-4.6 (Anthropic 2026a,b),
contacts, and a serialized event table:                           and GPT-5.5 (OpenAI 2026). We additionally fine-tune
                                                                  InternVL3-8B (Zhu et al. 2025), Qwen2.5-VL-7B, and
                   C(q) = [q; Vg ; Vl (Ê); Tc ].          (11)   Qwen3-VL-8B on TRACE. All baseline models are eval-
                                                                  uated on the same test set.
The table Tc contains event identifiers, timestamps, at-
tributes, and grounding scores. Qwen3-VL (Bai et al. 2025a)       Overall comparison. As shown in Table 1, TennisVAR
generates the answer and rationale, while the tactic, evi-        achieves the best performance across all ten component met-
dence, and key-action fields come from TGTR. At inference,        rics as well as the overall score, demonstrating strong and
all events, relations, and evidence are predicted from (V, q);    balanced capabilities in evidence localization, tactical un-
no oracle input is used.                                          derstanding, and answer generation. Zero-shot MLLMs can

                                                     Evidence                                  Tactical              Text
Setting Model                                                                                                                     Total
                                    T-F1@8 T-F1@16 T-IoU@4 F-Acc@8 F-Acc@16 Hier.F1 Key Acc. R-L CIDEr B-4
                Llama-4-Scout    0.09        0.09      0.00         0.00          0.00      5.52      0.00   19.81   1.88   7.08 2.76
Open-source
 Zero-shot


                Llama-4-Maverick 0.92         1.28     0.89         0.00          0.00      6.24      2.47   19.41   2.25   7.82 3.58
                DeepSeek-VL2     2.97        4.23      1.60         0.00          0.53      1.51      3.50    7.38   0.51   3.19 2.42
                Qwen2.5-VL-3B     5.92       10.69     3.95         0.44          0.84      2.93     10.07    0.63   0.03   0.20 4.19
                Qwen2.5-VL-7B    10.62       16.55     9.88         1.96          3.89      7.73     20.91   10.45   0.74   3.64 9.57
                Qwen3-VL-8B      17.94       21.47    10.87         1.50          3.99      8.15     22.96   19.75   2.20   6.78 12.16
Closed-source




                Gemini-3-Pro         30.15   47.53    12.65         2.13          6.42     11.50     24.11   26.83   3.13   9.98 17.89
  Zero-shot




                Gemini-3.1-Pro       30.59   48.36    12.41         3.54          8.55     13.33     26.02   26.66   3.05   9.63 18.87
                Claude-Sonnet-4.6    27.95   38.20    19.50         0.00          0.00     12.51     16.28   22.15   0.28   5.80 14.77
                Claude-Opus-4.6      27.09   36.21    18.23         0.00          0.00     14.59     16.59   22.47   0.39   5.92 14.75
                GPT-5.5              37.03   49.49    24.54         1.31          2.57     12.67     16.50   26.33   2.16   9.00 18.36
                InternVL3-8B         53.10   68.84    23.16         27.42        43.89     59.91     44.75   55.28 23.82 32.99 44.81
SFT




                Qwen2.5-VL-7B        45.93   66.60    19.61         21.41        35.58     64.90     45.76   54.05 22.31 31.60 42.71
                Qwen3-VL-8B          49.46   67.96    21.06         25.52        39.56     64.49     47.13   56.20 25.32 34.45 44.83
TennisVAR (Ours)                     73.04   76.59    56.19         47.86        51.66     70.98     52.27   57.98 27.12 36.28 57.11

Table 1: Comparison with representative zero-shot and supervised fine-tuning baselines. Higher is better for all metrics. Best
and second-best results are shown in bold and underlined, respectively.


often produce plausible responses, yet remain substantially                 substantially weaker evidence localization. This observation
less effective at identifying the stroke-level evidence that sup-           suggests that lexical-overlap-based metrics primarily capture
ports them. For example, GPT-5.5 obtains a Temporal F1@8                    surface-level agreement with reference answers and may not
of 37.03 and a Temporal IoU@4 of 24.54, whereas Tennis-                     fully reflect whether an answer is supported by the correct
VAR achieves 73.04 and 56.19, respectively. This contrast                   strokes. We therefore evaluate answer quality jointly with
suggests that general-purpose models may draw on language                   stroke-level evidence localization, providing a more compre-
priors and coarse global video context, but have difficulty                 hensive assessment of evidence-grounded tactical reasoning.
precisely grounding their answers in the relevant strokes.
   TennisVAR also substantially outperforms the super-                      Performance across reasoning levels. Table 3 compares
vised fine-tuning baselines. Compared with the strongest                    TennisVAR with the three SFT baselines on factual percep-
SFT baselines on the corresponding metrics, TennisVAR                       tion (Q1), tactical understanding (Q2), and decision reason-
improves Temporal F1@8, Temporal F1@16, Temporal                            ing (Q3). TennisVAR consistently achieves the best perfor-
IoU@4, Frame Accuracy@8, and Frame Accuracy@16 by                           mance at all three levels. On Q1, it surpasses the strongest
19.94, 7.75, 33.03, 20.44, and 7.77 percentage points, re-                  baseline by 23.66 points in T-F1@8, 42.72 points in T-
spectively. The particularly large gain in Temporal IoU@4                   IoU@4, and 6.55 points in Hierarchical F1. On Q2, the corre-
indicates that TennisVAR not only retrieves relevant seg-                   sponding gains are 19.04, 30.56, and 4.63 points. Although
ments of a rally but also aligns the predicted evidence more                Q3 is the most demanding level, TennisVAR retains clear
precisely with the underlying stroke events.                                margins of 14.71 T-F1@8, 20.21 T-IoU@4, and 5.90 Hier-
                                                                            archical Tactic F1 over the strongest SFT baselines, demon-
   The model also delivers consistent improvements in tacti-                strating that its advantage persists as tactical dependencies
cal reasoning. TennisVAR achieves a Hierarchical Tactic F1                  become more complex.
of 70.98 and a Key-action Accuracy of 52.27, exceeding the
strongest SFT baselines by 6.08 and 5.14 percentage points,
respectively. These results are consistent with the intended                Qualitative Analysis
role of question-conditioned graph reasoning: modeling de-                  Figure 3 shows how TennisVAR grounds tactical answers
pendencies across strokes helps the model identify tactically               in ordered stroke evidence. In the Wimbledon example, it
decisive stages of a rally, rather than inferring tactical labels           connects repeated backhand passing attempts with the final
primarily from isolated local observations.                                 down-the-line winner to explain why two volleys failed to
   TennisVAR consistently improves all conventional text-                   finish the rally. In the US Open example, it links repeated
generation metrics, outperforming Qwen3-VL-8B by 1.78,                      inside-out forehands and forward movement to the subse-
1.80, and 1.83 percentage points on ROUGE-L, CIDEr,                         quent net approach. These cases illustrate how the EPM re-
and BLEU-4, respectively. Notably, several general-purpose                  covers contact-aligned strokes and Tactical Reasoning orga-
models achieve competitive text-similarity scores despite                   nizes them into question-relevant evidence chains.

Setting                T-F1@8 T-F1@16 T-IoU@4 F-Acc@8 F-Acc@16 Hier. F1 Key Acc. R-L CIDEr B-4                                                                                                                                                      Total
Video-only              49.46      67.96      21.06      25.52             39.56                             64.49                            47.13                         56.20                  25.32                    34.45 44.83
w/o EPM                 61.58      63.52      40.73      34.53             40.53                             68.89                            45.14                         57.45                  26.41                    35.61 49.16
w/o DINOv3              59.91      70.29      43.70      38.41             46.98                             69.76                            44.06                         57.66                  26.66                    35.78 51.01
w/o TrackNet            62.13      73.62      55.70      47.77             50.79                             69.08                            50.33                         57.32                  26.31                    35.30 54.84
w/o Motion              64.22      74.17      54.91      46.70             49.80                             67.56                            49.32                         57.46                  26.33                    35.46 54.46
w/o TGTR                55.90      68.72      41.57      32.32             44.26                             66.70                            41.35                         55.62                  24.27                    33.47 48.04
w/o Evidence Router     63.56      71.24      54.60      44.68             49.05                             60.80                            46.45                         56.91                  25.98                    35.04 52.26
TennisVAR (Ours)        73.04      76.59      56.19      47.86             51.66                             70.98                            52.27                         57.98 27.12 36.28 57.11

                  Table 2: Component ablation results. The best result in each column is highlighted in bold.

                                                                                          SHOT 9                             SHOT 10                                  SHOT 11                           SHOT 12                             SHOT 13

Level Model                     T-F1@8 T-IoU@4 Hier.F1




                                                                   Wimbledon
       Qwen3-VL-8B-SFT           50.33     22.49      66.62                                                                                                             c

       Qwen2.5-VL-7B-SFT         44.37     21.45      65.22
Q1                                                                              User
       InternVL3-8B-SFT          59.84     27.63      63.45                    Why did [Player Near]'s approach and two forehand volleys fail to finish the rally?
                                                                                                                                                        TennisVAR
                                                                                                                                                                                Evidence_shots:[8,9,10,11,12,13] Key_action_shots:[10,12,13]
                                                                                                                                                                                Explain:Shot 8 shows ··· Shots 9 and 11 record [Player Far]'s backhand passing
                                                                                 [Player Far] repeatedly countered with backhand passing attempts, kept the rally               attempts, ··· Neither volley ended the rally, and Shot 13 completes the
       TennisVAR                 83.50     70.35      73.17                      alive after both volleys, and eventually struck a down-the-line backhand winner.               counterattack with a down-the-line backhand winner.


                                                                                          SHOT 3                              SHOT 4                                  SHOT 5                            SHOT 6                               SHOT 7

       Qwen3-VL-8B-SFT           51.06     21.56      63.19

                                                                   US Open
       Qwen2.5-VL-7B-SFT         48.73     20.06      64.91
Q2
       InternVL3-8B-SFT          52.04     21.98      55.40
       TennisVAR                 71.08     52.54      69.54                    User
                                                                               How did [Player Near] set up the move to the net late in the rally?                              Evidence_shots:[4,5,6,7] Key_action_shots:[4,6]
                                                                                                                                                      TennisVAR                 Explain:Shot 4 shows [Player Near]'s first inside-out forehand ··· this shot links the
                                                                                 [Player Near] first hit an inside-out forehand, then used the same direction again             repeated_pattern with the approach_transition··· Shot 7 records [Player Far]'s
       Qwen3-VL-8B-SFT           37.36     13.94      60.48                                while moving forward, before [Player Far] missed the next backhand.                  subsequent backhand unforced error ···



       Qwen2.5-VL-7B-SFT         33.56     11.65      60.14
Q3                                                                Figure 3: Qualitative examples of evidence-grounded tac-
       InternVL3-8B-SFT          40.17     17.43      51.59
                                                                  tical reasoning. TennisVAR links temporally distributed
       TennisVAR                 54.88     37.64      66.38
                                                                  strokes to its answer and rationale.
Table 3: Performance across reasoning levels. The best result
within each level is shown in bold.
                                                                  points, Temporal IoU@4 by 14.62 points, and Key-action
                                                                  Accuracy by 10.92 points. Within TGTR, removing the Evi-
Ablation Studies                                                  dence Router lowers Hierarchical Tactic F1 by 10.18 points
                                                                  and Total by 4.85 points. These results confirm that rela-
Ablation settings. Table 2 evaluates the two core designs.        tional event modeling recovers cross-stroke tactical struc-
Video-only removes both EPM and TGTR. w/o TGTR retains            ture, while evidence routing connects that structure to the
parsed events but removes Tactical Reasoning, while w/o Ev-       question-specific tactic.
idence Router retains relational reasoning without question-
conditioned evidence routing. For the EPM, we further re-
move appearance, trajectory, and motion cues individually.                                                                                      Conclusion
All variants share the same generator and training protocol.
Event Parsing Module. Adding EPM to the video-only                We introduced stroke-evidence-grounded tactical reason-
model without TGTR improves Temporal F1@8 by 6.44                 ing, a new rally-level task that evaluates both tactical pre-
points and Temporal IoU@4 by 20.51 points, indicating that        dictions and the stroke events supporting them. To sup-
contact-centered semantic events provide stronger tempo-          port this task, we constructed TRACE, a large-scale expert-
ral grounding than raw frames. Conversely, removing EPM           annotated benchmark that unifies fine-grained stroke events,
from the full model reduces these metrics by 11.46 and 15.46      cross-stroke tactical relations, hierarchical tactics, and or-
points, respectively. Among the EPM inputs, removing DI-          dered evidence attribution. We further proposed TennisVAR,
NOv3 causes the largest overall performance drop of 6.10          an evidence-grounded MLLM following an “event–relation–
points, while removing TrackNet or motion decreases Tem-          evidence–tactic” paradigm. By parsing explicit stroke events
poral F1@8 by 10.91 and 8.82 points. These results suggest        and modeling rally progression and same-player decision
that appearance provides the primary semantic context, while      dependencies, TennisVAR substantially improves evidence
trajectory and motion offer complementary contact cues.           localization, key-action identification, and tactical predic-
                                                                  tion. These results demonstrate the importance of structured
Tactical Reasoning. Removing TGTR from the full model             event reasoning and explicit evidence grounding for reliable
decreases Total by 9.07 points, Temporal F1@8 by 17.14            tennis-video understanding.

                        References                                  Lin, C.-Y. 2004. ROUGE: A Package for Automatic Evalu-
Anthropic. 2026a. Introducing Claude Opus 4.6. https:               ation of Summaries. In Text Summarization Branches Out,
//www.anthropic.com/news/claude-opus-4-6.             Published:    74–81. Association for Computational Linguistics.
2026-02-05; accessed: 2026-07-23.                                   Lin, T.; Goyal, P.; Girshick, R. B.; He, K.; and Dollár, P.
Anthropic. 2026b. Introducing Claude Sonnet 4.6. https:             2017. Focal Loss for Dense Object Detection. In IEEE
//www.anthropic.com/news/claude-sonnet-4-6. Published:              International Conference on Computer Vision, ICCV 2017,
2026-02-17; accessed: 2026-07-23.                                   Venice, Italy, October 22-29, 2017, 2999–3007. IEEE Com-
                                                                    puter Society.
Bai, S.; Cai, Y.; Chen, R.; Chen, K.; Chen, X.; Cheng, Z.;
Deng, L.; Ding, W.; Gao, C.; Ge, C.; et al. 2025a. Qwen3-vl         Liu, Z.; Jiang, K.; Ma, M.; Hou, Z.; Lin, Y.; and Dong,
technical report.                                                   J. S. 2025. F3Set: Towards Analyzing Fast, Frequent, and
                                                                    Fine-grained Events from Videos. In The Thirteenth Interna-
Bai, S.; Chen, K.; Liu, X.; Wang, J.; Ge, W.; Song, S.; Dang,
                                                                    tional Conference on Learning Representations, ICLR 2025,
K.; Wang, P.; Wang, S.; Tang, J.; Zhong, H.; Zhu, Y.; Yang,
                                                                    Singapore, April 24-28, 2025. OpenReview.net.
M.; Li, Z.; Wan, J.; Wang, P.; Ding, W.; Fu, Z.; Xu, Y.; Ye,
J.; Zhang, X.; Xie, T.; Cheng, Z.; Zhang, H.; Yang, Z.; Xu,         Liu, Z.; Weng, X.; Hu, L.; Hou, Z.; Jiang, K.; Dong, J. S.; and
H.; and Lin, J. 2025b. Qwen2.5-VL Technical Report.                 Liu, Y. 2026. TennisExpert: towards expert-level analytical
                                                                    sports video understanding.
Bao, Z.; and Zhang, L. 2025. TennisTV: Do Multimodal
Large Language Models Understand Tennis Rallies?                    Loshchilov, I.; and Hutter, F. 2019. Decoupled Weight Decay
                                                                    Regularization. In 7th International Conference on Learning
Deliège, A.; Cioppa, A.; Giancola, S.; Seikavandi, M. J.;
                                                                    Representations, ICLR 2019, New Orleans, LA, USA, May
Dueholm, J. V.; Nasrollahi, K.; Ghanem, B.; Moeslund, T. B.;
                                                                    6-9, 2019. OpenReview.net.
and Droogenbroeck, M. V. 2021. SoccerNet-v2: A Dataset
and Benchmarks for Holistic Understanding of Broadcast              Maaz, M.; Rasheed, H. A.; Khan, S.; and Khan, F. 2024.
Soccer Videos. In IEEE Conference on Computer Vision and            Video-ChatGPT: Towards Detailed Video Understanding via
Pattern Recognition Workshops, CVPR Workshops 2021, vir-            Large Vision and Language Models. In Ku, L.; Martins,
tual, June 19-25, 2021, 4508–4519. Computer Vision Foun-            A.; and Srikumar, V., eds., Proceedings of the 62nd Annual
dation / IEEE.                                                      Meeting of the Association for Computational Linguistics
Fu, C.; Dai, Y.; Luo, Y.; Li, L.; Ren, S.; Zhang, R.; Wang,         (Volume 1: Long Papers), ACL 2024, Bangkok, Thailand,
Z.; Zhou, C.; Shen, Y.; Zhang, M.; Chen, P.; Li, Y.; Lin, S.;       August 11-16, 2024, 12585–12602. Association for Compu-
Zhao, S.; Li, K.; Xu, T.; Zheng, X.; Chen, E.; Shan, C.; He, R.;    tational Linguistics.
and Sun, X. 2025. Video-MME: The First-Ever Comprehen-              Meta AI. 2025. The Llama 4 Herd: The Beginning of a
sive Evaluation Benchmark of Multi-modal LLMs in Video              New Era of Natively Multimodal AI Innovation. https:
Analysis. In IEEE/CVF Conference on Computer Vision and             //ai.meta.com/blog/llama-4-multimodal-intelligence/. Ac-
Pattern Recognition, CVPR 2025, Nashville, TN, USA, June            cessed: 2026-07-23.
11-15, 2025, 24108–24118. Computer Vision Foundation /              OpenAI. 2026. GPT-5.5 System Card. https://openai.com/
IEEE.                                                               index/gpt-5-5-system-card/. Published: 2026-04-23; ac-
Google DeepMind. 2025. Gemini 3 Pro Model Card.                     cessed: 2026-07-28.
https://deepmind.google/models/model-cards/gemini-3-                Papineni, K.; Roukos, S.; Ward, T.; and Zhu, W. 2002. Bleu: a
pro/. Model released November 2025; model card accessed:            Method for Automatic Evaluation of Machine Translation. In
2026-07-23.                                                         Proceedings of the 40th Annual Meeting of the Association
Google DeepMind. 2026. Gemini 3.1 Pro Model Card.                   for Computational Linguistics, July 6-12, 2002, Philadel-
https://deepmind.google/models/model-cards/gemini-3-1-              phia, PA, USA, 311–318. ACL.
pro/. Published: 2026-02-19; accessed: 2026-07-23.                  Rao, J.; Wu, H.; Jiang, H.; Zhang, Y.; Wang, Y.; and Xie,
Hu, E. J.; Shen, Y.; Wallis, P.; Allen-Zhu, Z.; Li, Y.; Wang, S.;   W. 2025. Towards Universal Soccer Video Understanding.
Wang, L.; and Chen, W. 2022. LoRA: Low-Rank Adaptation              In IEEE/CVF Conference on Computer Vision and Pattern
of Large Language Models. In The Tenth International Con-           Recognition, CVPR 2025, Nashville, TN, USA, June 11-15,
ference on Learning Representations, ICLR 2022, Virtual             2025, 8384–8394. Computer Vision Foundation / IEEE.
Event, April 25-29, 2022. OpenReview.net.                           Rao, J.; Wu, H.; Liu, C.; Wang, Y.; and Xie, W. 2024.
Huang, Y.; Liao, I.; Chen, C.; Ik, T.; and Peng, W. 2019.           MatchTime: Towards Automatic Soccer Game Commentary
TrackNet: A Deep Learning Network for Tracking High-                Generation. In Al-Onaizan, Y.; Bansal, M.; and Chen, Y.,
speed and Tiny Objects in Sports Applications. In 16th              eds., Proceedings of the 2024 Conference on Empirical Meth-
IEEE International Conference on Advanced Video and Sig-            ods in Natural Language Processing, EMNLP 2024, Miami,
nal Based Surveillance, AVSS 2019, Taipei, Taiwan, Septem-          FL, USA, November 12-16, 2024, 1671–1685. Association
ber 18-21, 2019, 1–8. IEEE.                                         for Computational Linguistics.
Li, H.; Deng, A.; Liu, J.; Rahmani, H.; Guo, Y.; Schiele, B.;       Schlichtkrull, M. S.; Kipf, T. N.; Bloem, P.; van den Berg, R.;
Bennamoun, M.; and Ke, Q. 2026. Sports-QA: A Large-                 Titov, I.; and Welling, M. 2018. Modeling Relational Data
Scale Video Question Answering Benchmark for Complex                with Graph Convolutional Networks. In Gangemi, A.; Nav-
and Professional Sports. Int. J. Comput. Vis., 134(5): 196.         igli, R.; Vidal, M.; Hitzler, P.; Troncy, R.; Hollink, L.; Tordai,

A.; and Alam, M., eds., The Semantic Web - 15th Interna-           Xiao, J.; Shang, X.; Yao, A.; and Chua, T. 2021. NExT-QA:
tional Conference, ESWC 2018, Heraklion, Crete, Greece,            Next Phase of Question-Answering to Explaining Tempo-
June 3-7, 2018, Proceedings, volume 10843 of Lecture Notes         ral Actions. In IEEE Conference on Computer Vision and
in Computer Science, 593–607. Springer.                            Pattern Recognition, CVPR 2021, virtual, June 19-25, 2021,
Shao, D.; Zhao, Y.; Dai, B.; and Lin, D. 2020. FineGym: A          9777–9786. Computer Vision Foundation / IEEE.
Hierarchical Video Dataset for Fine-Grained Action Under-          Xiao, J.; Yao, A.; Li, Y.; and Chua, T. 2024. Can I Trust
standing. In 2020 IEEE/CVF Conference on Computer Vi-              Your Answer? Visually Grounded Video Question Answer-
sion and Pattern Recognition, CVPR 2020, Seattle, WA, USA,         ing. In IEEE/CVF Conference on Computer Vision and Pat-
June 13-19, 2020, 2613–2622. Computer Vision Foundation            tern Recognition, CVPR 2024, Seattle, WA, USA, June 16-22,
/ IEEE.                                                            2024, 13204–13214. IEEE.
Siméoni, O.; Vo, H. V.; Seitzer, M.; Baldassarre, F.; Oquab,       Xu, J.; Rao, Y.; Yu, X.; Chen, G.; Zhou, J.; and Lu, J. 2022.
M.; Jose, C.; Khalidov, V.; Szafraniec, M.; Yi, S. E.; Rama-       FineDiving: A Fine-grained Dataset for Procedure-aware Ac-
monjisoa, M.; Massa, F.; Haziza, D.; Wehrstedt, L.; Wang, J.;      tion Quality Assessment. In IEEE/CVF Conference on Com-
Darcet, T.; Moutakanni, T.; Sentana, L.; Roberts, C.; Vedaldi,     puter Vision and Pattern Recognition, CVPR 2022, New Or-
A.; Tolan, J.; Brandt, J.; Couprie, C.; Mairal, J.; Jégou, H.;     leans, LA, USA, June 18-24, 2022, 2939–2948. IEEE.
Labatut, P.; and Bojanowski, P. 2026. DINOv3. Trans. Mach.         Zhang, H.; Li, X.; and Bing, L. 2023. Video-LLaMA: An
Learn. Res., 2026.                                                 Instruction-tuned Audio-Visual Language Model for Video
Vaswani, A.; Shazeer, N.; Parmar, N.; Uszkoreit, J.; Jones,        Understanding. In Feng, Y.; and Lefever, E., eds., Proceed-
L.; Gomez, A. N.; Kaiser, L.; and Polosukhin, I. 2017. Atten-      ings of the 2023 Conference on Empirical Methods in Natural
tion is All you Need. In Guyon, I.; von Luxburg, U.; Bengio,       Language Processing, EMNLP 2023 - System Demonstra-
S.; Wallach, H. M.; Fergus, R.; Vishwanathan, S. V. N.; and        tions, Singapore, December 6-10, 2023, 543–553. Associa-
Garnett, R., eds., Advances in Neural Information Process-         tion for Computational Linguistics.
ing Systems 30: Annual Conference on Neural Information            Zhang, M.; Pan, J.; Kumar, A.; Saini, R.; Erdogan, M.;
Processing Systems 2017, December 4-9, 2017, Long Beach,           Yang, H.-K.; Kang, C.; Huang, Y.; Sato, Y.; and Kong, Q.
CA, USA, 5998–6008.                                                2026. CaST-Bench: Benchmarking Causal Chain-Grounded
Vedantam, R.; Zitnick, C. L.; and Parikh, D. 2015. CIDEr:          Spatio-Temporal Reasoning for Video Question Answering.
Consensus-based image description evaluation. In IEEE              Zhou, Y.; Li, L.; Qiu, S.; Yang, Z.; Zhao, Y.; Han, S.; He,
Conference on Computer Vision and Pattern Recognition,             Y.; Li, K.; Ji, H.; Zhao, Z.; Tong, H.; Wang, L.; and Yao,
CVPR 2015, Boston, MA, USA, June 7-12, 2015, 4566–4575.            H. 2025. GLIMPSE: Do Large Vision-Language Models
IEEE Computer Society.                                             Truly Think With Videos or Just Glimpse at Them? In
Wu, H.; Li, D.; Chen, B.; and Li, J. 2024a. LongVideoBench:        Christodoulopoulos, C.; Chakraborty, T.; Rose, C.; and Peng,
A Benchmark for Long-context Interleaved Video-Language            V., eds., Proceedings of the 2025 Conference on Empirical
Understanding. In Globersons, A.; Mackey, L.; Belgrave,            Methods in Natural Language Processing, EMNLP 2025,
D.; Fan, A.; Paquet, U.; Tomczak, J. M.; and Zhang, C., eds.,      Suzhou, China, November 4-9, 2025, 27842–27856. Associ-
Advances in Neural Information Processing Systems 37: An-          ation for Computational Linguistics.
nual Conference on Neural Information Processing Systems           Zhu, J.; Wang, W.; Chen, Z.; Liu, Z.; Ye, S.; Gu, L.; Tian,
2024, NeurIPS 2024, Vancouver, BC, Canada, December 10             H.; Duan, Y.; Su, W.; Shao, J.; et al. 2025. Internvl3: Explor-
- 15, 2024.                                                        ing advanced training and test-time recipes for open-source
Wu, Z.; Chen, X.; Pan, Z.; Liu, X.; Liu, W.; Dai, D.; Gao, H.;     multimodal models.
Ma, Y.; Wu, C.; Wang, B.; Xie, Z.; Wu, Y.; Hu, K.; Wang,           Zhu, K.; Jin, Z.; Yuan, H.; Li, J.; Tu, S.; Cao, P.; Chen, Y.;
J.; Sun, Y.; Li, Y.; Piao, Y.; Guan, K.; Liu, A.; Xie, X.; You,    Liu, K.; and Zhao, J. 2026. MMR-V: What’s Left Unsaid? A
Y.; Dong, K.; Yu, X.; Zhang, H.; Zhao, L.; Wang, Y.; and           Benchmark for Multimodal Deep Reasoning in Videos. In
Ruan, C. 2024b. Deepseek-vl2: Mixture-of-experts vision-           The Fourteenth International Conference on Learning Rep-
language models for advanced multimodal understanding.             resentations.
Xia, H.; Ge, H.; Zou, J.; Choi, H. W.; Zhang, X.; Suradja,
D.; Rui, B.; Tran, E.; Jin, W.; Ye, Z.; Lin, X.; Lai, C.; Zhang,
S.; Miao, J.; Chen, S.; Tracy, R.; Ordonez, V.; Shen, W.; and
Chen, H. 2026. SportR: A Benchmark for Multimodal Large
Language Model Reasoning in Sports. In The Fourteenth
International Conference on Learning Representations.
Xia, H.; Yang, Z.; Zou, J.; Tracy, R.; Wang, Y.; Lu, C.; Lai,
C.; He, Y.; Shao, X.; Xie, Z.; Wang, Y.; Shen, W.; and Chen,
H. 2025. SPORTU: A Comprehensive Sports Understanding
Benchmark for Multimodal Large Language Models. In The
Thirteenth International Conference on Learning Represen-
tations, ICLR 2025, Singapore, April 24-28, 2025. OpenRe-
view.net.

