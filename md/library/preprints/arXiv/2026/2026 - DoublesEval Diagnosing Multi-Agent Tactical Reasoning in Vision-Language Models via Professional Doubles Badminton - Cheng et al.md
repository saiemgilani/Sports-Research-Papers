<!-- source: library/preprints/arXiv/2026/2026 - DoublesEval Diagnosing Multi-Agent Tactical Reasoning in Vision-Language Models via Professional Doubles Badminton - Cheng et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.24439 -->
<!-- authors: Jintao Cheng; Weibin Li -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# DoublesEval: Diagnosing Multi-Agent Tactical Reasoning in Vision-Language Models via Professional Doubles Badminton

  CHENG AND LI: DOUBLESEVAL                                                                                                              1



  DoublesEval: Diagnosing Multi-Agent
  Tactical Reasoning in Vision-Language
  Models via Professional Doubles Badminton
  Jintao Cheng1                                                                          1
                                                                                             The Hong Kong University of Science
arXiv:2608.24439v1 [cs.CV] 25 Aug 2026




  jchengau@connect.ust.hk                                                                    and Technology
  Weibin Li2                                                                                 Hong Kong, China
  yc67383@um.edu.mo                                                                      2
                                                                                             University of Macau
                                                                                             Macau, China




                                                                                  Abstract
                                             Visual Language Models (VLMs) excel at describing visible scene content but strug-
                                         gle to reason about dynamic multi-agent interactions, where action semantics depend
                                         on coordinated roles and spatial-temporal dependencies. We formalize this capability
                                         as multi-agent tactical reasoning and introduce DoublesEval, a diagnostic evalua-
                                         tion framework that leverages professional doubles badminton as a structurally tractable
                                         testbed. DoublesEval employs a key-moment-based protocol that decomposes rallies
                                         into tactically salient instants and probes models across four interpretable dimensions:
                                         atomic recognition, intra-segment composite understanding, cross-segment causal rea-
                                         soning, and high-level tactical abstraction. This design isolates where reasoning fails,
                                         rather than merely measuring answer correctness. To address observed failure modes,
                                         we propose TacticCheck, a lightweight constraint-guided test-time consistency checker
                                         that reranks candidate answers using the model’s own lower-level tactical predictions,
                                         requiring no parameter updates or ground-truth labels at inference time. Evaluating four
                                         representative open-source VLMs on 60 curated rallies (yielding ∼9.6K structured in-
                                         stances) via a zero-shot protocol, we find that models remain weak across all diagnostic
                                         levels, with especially clear bottlenecks in spatial state, interaction binding, and terminal
                                         evidence. TacticCheck delivers consistent gains across all evaluated models, while still
                                         leaving a substantial gap to robust tactical reasoning. These results highlight the need
                                         for structured, interaction-aware evaluation paradigms for next-generation VLMs. The
                                         source code is available in our GitHub repository.


  1                                      Introduction
  Recent advancements in Visual Language Models (VLMs) have substantially elevated per-
  formance on visual question answering, video captioning, and multimodal reasoning, largely
  attributable to large-scale vision-language pretraining and the integration of more capable
  temporal encoders [4, 14, 15]. Despite these gains, model capabilities remain predominantly
  anchored to what is visible—static objects, isolated scenes, or short-horizon actions—rather
  than what is happening between agents over time.
© 2026. The copyright of this document resides with its authors.
It may be distributed unchanged freely in print or electronic forms.

2                                                                                                                   CHENG AND LI: DOUBLESEVAL

      Existing VLMs & Benchmarks                                                                                                    DoublesEval(Ours)
           (Single-agent / Action-Level Understanding)         Action ≠ Tactics                                             (Multi-agent / Tactical-Level Understanding)




                                                                                                    ge
                                                                                               an
                                                                                          ch
                                                                                 n   ex
                                                                        s   itio       le on
                                                                   Po                Ro uti
                                                                                          b
                                                                                      tri
                                                                                     At
           Focus on visible actions                                                                                         Understand tactics behind actions


                                                         ...
                                                                                                                         Role         Spatial         Causal       Tactical
    Smash       Clear      Serve     Drop    Net shot            Tactical                                             Attribution    Coverage        Reasoning    Abstraction
                                                                Abstraction
                   Example Questions                                                                                                Example Questions
            What action is the player performing?                                                                           Who should cover the back court now? Why?
            Where is the shuttlecock?                                                                                       Why did the player rotate to the front court?
            How many smashes in this rally?                                                                                 What caused the opponent to lift the shuttle?
     ...                                                                                                  Spatial     ...
                                                                                                         Coverage

                         Perception-Level                                                                                               Tactical-Level
                        Surface Dsecription                                                                                          Multi-agent Reasoning


Figure 1: Comparison between existing action-level evaluations and our proposed Double-
sEval framework. Left: Current VLM benchmarks primarily focus on perception-level sur-
face descriptions, such as isolated action recognition (e.g., distinguishing a smash from a
clear). Middle: The core semantic gap lies in multi-agent tactical coordination, which re-
quires mapping atomic actions to dynamic role attributions, spatial coverage constraints, and
causal chains. Right: DoublesEval addresses this by introducing a diagnostic framework
tailored for tactical-level multi-agent reasoning, systematically probing models across four
structured reasoning dimensions.


    Many real-world visual scenarios are fundamentally interactive: multiple agents move si-
multaneously, exchange roles, and coordinate their behavior, and the meaning of any single
action depends on this collective context. We refer to this capability as multi-agent tac-
tical reasoning—jointly modeling agent identity, spatial configuration, temporal evolution,
and role-dependent interaction. Prevailing video evaluation protocols and datasets [2, 12]
are predominantly designed to assess individual agent actions or global event classifications.
Consequently, they rarely stress-test a model’s capacity for interactive, context-dependent
reasoning, such as evaluating coordinated coverage or rotation necessity. As a result, re-
curring failure modes in role attribution, spatial coverage, and cross-event causal reasoning
remain largely invisible under current evaluation protocols—even in recent domain-specific
efforts like FineBadminton [10], which emphasizes fine-grained action recognition over
the structured, multi-agent tactical coordination that recent analyses show VLMs struggle
with [27, 30].
    We argue that professional doubles badminton offers a near-ideal testbed for studying
this gap. It is, in effect, a structurally tractable multi-agent tactical environment: only four
players on a strictly bounded court, with well-defined team structure, rapid role transitions
(attack/defense/rotation/coverage), and dense causal chains where one shot mechanically
constrains the next. Unlike team sports such as football or basketball—where the agent
count and spatial scale make ground-truth role labeling prohibitive [7]—doubles badminton
is small enough to annotate exhaustively, yet rich enough to require genuine tactical under-
standing rather than surface-level description [10].

CHENG AND LI: DOUBLESEVAL                                                                      3

    Building on this observation, we introduce DoublesEval, a diagnostic framework for
evaluating zero-shot multi-agent tactical reasoning of VLMs on professional doubles bad-
minton videos (see Figure 1). Instead of coarse video-level QA, DoublesEval adopts a key-
moment-based protocol: each rally is decomposed into tactically salient instants (e.g., serves,
defensive transitions, and smash returns) and probed along four diagnostic dimensions: (1)
single-field atomic recognition, which examines basic perception of players, court regions,
and actions; (2) intra-segment composite understanding, which evaluates whether models
can combine multiple visual cues within a local segment; (3) cross-segment causal reason-
ing, which probes connections between earlier tactical decisions and later developments; and
(4) high-level tactical semantic abstraction, which assesses whether models can summarize
broader tactical patterns. This decomposition lets us pinpoint where reasoning breaks down,
not merely whether the final answer is correct.
    Motivated by the failure patterns surfaced by this diagnosis, we further propose Tactic-
Check, a lightweight constraint-guided test-time consistency checker. Instead of retraining
the model or prompting it to generate a new explanation, TacticCheck uses the model’s own
lower-level predictions as a tactical checklist and reranks higher-level candidate answers by
penalizing schema-level contradictions with this checklist. Mirroring how a human coach
would sanity-check a tactical reading, the method requires no parameter updates and no
ground-truth labels during inference, providing a direct stress test of whether explicit tacti-
cal consistency can mitigate multi-agent reasoning errors.
    We instantiate DoublesEval on 60 curated professional doubles badminton rallies,
yielding approximately 9,600 structured evaluation instances across the four diagnostic di-
mensions. To handle the open-ended nature of free-form VLM outputs, we adopt a two-stage
evaluation protocol: four representative open-source VLMs—Qwen2.5-VL [24], Qwen3-
VL [1], VideoLLaMA3 [29], and Molmo2 [6]—are first prompted to generate zero-shot
short answers across all diagnostic prompts. Subsequently, GPT-5 [19] is employed as a
structured label-mapping judge to align these free-form responses to standardized evaluation
categories, effectively mitigating lexical variance without introducing subjective scoring.
This protocol reveals recurring failures in spatial state, interaction binding, score detail, and
cross-segment causality—failure modes that conventional video evaluation protocols are not
designed to localize. TacticCheck yields consistent gains across all evaluated models, indi-
cating that explicit tactical consistency can meaningfully mitigate—though not eliminate—
structural reasoning errors.
    Our contributions are summarized as follows:

    • We formalize multi-agent tactical reasoning as a distinct evaluation target for VLMs
      and introduce DoublesEval, a key-moment-based diagnostic framework built from 60
      professional doubles badminton rallies yielding ∼9.6K instances organized around
      four interpretable reasoning dimensions.

    • We systematically evaluate representative open-source VLMs, exposing recurring
      failure modes in player role attribution, spatial localization, and cross-segment causal
      reasoning that prior video evaluation protocols do not surface.

    • We propose TacticCheck, a constraint-guided test-time consistency checker that de-
      livers consistent zero-shot improvements without parameter updates or ground-truth
      labels during inference.

4                                                          CHENG AND LI: DOUBLESEVAL

2     Related Work
2.1   Diagnostic Evaluation of Vision-Language Models
While large-scale benchmarks have successfully tracked the upward trajectory of vision-
language models (VLMs), aggregate metrics often obscure systematic reasoning failures. A
growing line of work has therefore shifted toward diagnostic evaluations that isolate specific
cognitive bottlenecks. Early investigations demonstrated that contrastive VLMs frequently
degenerate into bag-of-words representations, exhibiting pronounced deficits in attribute
binding and relational composition [17, 20, 27]. Subsequent studies on instruction-tuned
multimodal LLMs have further revealed that even state-of-the-art architectures struggle with
fine-grained visual grounding [22] and elementary spatial or geometric reasoning that hu-
mans perform effortlessly [18]. In the video domain, recent diagnostic suites such as Temp-
Compass [16] and Video-MME [8] have effectively exposed vulnerabilities in temporal or-
dering, event localization, and long-horizon dependency modeling. Despite these advances,
existing diagnostic protocols remain overwhelmingly anchored to single-agent trajectories
or global event descriptors. They rarely interrogate whether a model can disentangle the
interdependent dynamics of multiple agents—where the semantic validity of an action is
contingent on partner roles, spatial coverage, and cross-temporal causality. DoublesEval ad-
dresses this blind spot by formalizing multi-agent tactical reasoning as a distinct diagnostic
target.
2.2   Video Understanding in Badminton and Racket Sports
Computational analysis of badminton has evolved in tandem with broader advances in sports
video understanding. Foundational efforts primarily targeted low-level perception, focus-
ing on shuttlecock and player tracking [3, 11, 28] or stroke-level action classification from
broadcast footage [5, 9]. As annotation granularity improved, research shifted toward mod-
eling tactical units, decomposing rallies into structured sequences annotated with shot types,
player coordinates, and point outcomes. The ShuttleSet series [25, 26] and the associated
CoachAI Badminton Challenge [13, 23] have been instrumental in this transition, though
predominantly within the singles domain. More recent initiatives have begun to incorporate
doubles-specific dynamics, expanding annotation coverage to include partner coordination
and fine-grained tactical descriptors [10]. Nevertheless, these resources are fundamentally
optimized for supervised, task-specific pipelines—such as stroke classification, trajectory
forecasting, or win-probability estimation—rather than for probing the open-ended, zero-
shot reasoning capabilities of contemporary VLMs. Crucially, the complex interplay of role
switching, court-coverage division, and role-dependent causal chains in doubles play has not
been leveraged as a structured diagnostic signal for multimodal models. By repurposing pro-
fessional doubles rallies into a key-moment-based evaluation protocol, DoublesEval bridges
this methodological divide, offering the first diagnostic framework tailored to multi-agent
tactical reasoning in sports video.


3     Methodology
3.1   Task Formulation: Multi-Agent Tactical Reasoning
Formal Task Definition. As illustrated in Figure 2, let V denote a professional doubles
badminton rally video containing four players partitioned into two teams. The video is tem-

CHENG AND LI: DOUBLESEVAL                                                                                                                                        5

 Doubles                                         DoublesEval as a Diagnostic Lens
   Eval                          From a professional doubles scoring moment to localized tactical reasoning failures
                                                                                                                               Professional doubles rally
  Video
 Evidence


                                   last shot
                                               Scoring moment → Structured tactical evidence
 Scoring                                         Diagnostic                                  B-Interaction             C-Outcome             Score detail
                                                                          A-State                                        attribution            scoring side
                                                      unit
  Moment                                       4 players · 2 teams
                                                                       spatial structure      tactical coupling
                                                                                                                        benefit / cost /       result / stroke
                                                                          near / far         pressure / recovery
                                               one rally outcome                                                            cause                 pattern
             Full context; Final-shot anchor

                    Bilateral A→B Reading, Shared C/Score Evidence                                      Layered Probes → Failure Localization
               A and B are team-specific; C and Score describe the single rally outcome.                Reasoning Depth
  Causal                                                                                                                               Spatial     Interaction
                                                                                                          L1        Atomic
 Diagnosis     Near          A-State           B-Interaction                                                                             state       binding
               team       near formation       near coupling                                              L2       Composite          formation     coupling
                                                                     C-Outcome             Score
                                                                        shared             terminal                                   Outcome       Tactical
                                                                      attribution          evidence
                                                                                                          L3        Causal           attribution   abstraction
                Far           A-State          B-Interaction                                                                            cause       summary
  Failure       team       far formation        far coupling                                              L4        Tactical
  Profile                The diagnostic lens asks which part of the chain breaks,
                               not just whether the final answer is correct.                                       Where does the VLM fail?


Figure 2: Overview of the DoublesEval diagnostic pipeline. By anchoring on the scoring
moment, we extract structured tactical evidence across the bilateral causal chain. Layered
reasoning probes (L1-L4) are then applied to precisely localize where VLM multi-agent
reasoning fails, rather than merely evaluating outcome correctness.


porally segmented into an ordered sequence of key moments M = {m1 , m2 , . . . , mK }, where
each mk corresponds to a tactically salient interval (e.g., serve, offensive transition, or de-
fensive coverage). The multi-agent tactical reasoning task is formally defined as learning a
conditional mapping F : (V, mk , q) 7→ ŷ, where q is a natural-language query that conditions
the model on a specific reasoning target, and ŷ ∈ Y is the predicted tactical inference. The
target space Y encompasses agent role assignment, spatial occupancy, temporal causality,
and strategic pattern recognition. Under a zero-shot setting, model capability is quantified
by the alignment between ŷ and the expert-annotated ground truth y⋆ , with failures analyzed
at the query level rather than aggregated video-level accuracy.


Diagnostic Dimension Stratification. To systematically isolate capability bottlenecks within
F, we partition the evaluation query space into four non-overlapping diagnostic dimensions,
D = {D1 , D2 , D3 , D4 }. This stratification is ordered by increasing reasoning depth and tem-
poral scope, transforming a monolithic accuracy metric into a fine-grained diagnostic signal.
Each dimension is operationally defined as follows:
    L1: Single-Field Atomic Recognition. This dimension targets baseline visual ground-
ing. Queries are constrained to a single key moment mk and require the model to identify
isolated factual elements, such as player identity, court zone occupancy, or discrete stroke
types. Success here verifies that the model’s perceptual encoder can reliably resolve low-
level visual signals without compositional interference.
    L2: Intra-Segment Composite Understanding. This dimension probes multi-cue bind-
ing within a localized temporal segment. Queries require the simultaneous integration of
co-occurring visual attributes (e.g., spatial relation + agent role + action state) to resolve
interdependent facts. Failure at this stage typically indicates an inability to jointly model
spatial configurations and agent states, even when temporal context is fixed.

6                                                            CHENG AND LI: DOUBLESEVAL

     L3: Cross-Segment Causal Reasoning. This dimension tests cross-temporal depen-
dency modeling across ≥ 2 sequential moments. Queries explicitly link a prior tactical de-
cision (cause) to a subsequent player repositioning or stroke selection (effect). This isolates
the model’s capacity to construct implicit causal chains and maintain state continuity over
dynamic multi-agent interactions.
     L4: High-Level Tactical Semantic Abstraction. This dimension evaluates holistic pat-
tern induction over extended rally phases. Queries require summarizing recurrent strategic
configurations (e.g., rotation schemes, coverage division rules, or offensive/defensive tran-
sitions) rather than discrete events. Performance here reflects the model’s ability to distill
granular observations into structured tactical priors.
     By attributing model failures to a specific dimension Di , the protocol explicitly decou-
ples perceptual grounding errors from higher-order reasoning breakdowns. This structured
decomposition ensures that evaluation outcomes are interpretable, reproducible, and directly
actionable for diagnosing the specific cognitive bottlenecks of modern VLMs.


3.2     DoublesEval: A Diagnostic Suite for Tactical Reasoning
3.2.1   Video Source and Rally Curation
Source matches. DoublesEval is curated from four professional doubles matches selected
from the BWF World Tour Super 750 and Super 1000 series, comprising two men’s doubles,
one women’s doubles, and one mixed doubles match. All broadcast footage is sourced from
the official BWF TV YouTube channel at 1080p resolution and 25/30 fps.

Rally selection and tactical framing. From these four matches, we curate 60 rallies. Se-
lection is guided by three criteria: (i) tactical diversity, ensuring coverage of attacking, de-
fending, rotation, and net-play situations; (ii) minimum tactical depth, excluding single- and
double-stroke rallies so that each example exercises the four diagnostic dimensions; and (iii)
visual clarity, excluding rallies with camera cuts, replays, or substantial occlusion. Crucially,
we treat each rally V as a holistic tactical unit: VLMs receive the full rally video as temporal
context to capture build-up and transition patterns, while diagnostic queries and expert anno-
tations are anchored to tactically decisive segments (e.g., scoring windows, critical rotations,
or phase transitions). This design ensures that evaluation targets concrete tactical decisions
without sacrificing the global strategic context required for D3/D4 reasoning. We deliber-
ately prioritize tactical diversity per rally over raw quantity, consistent with the diagnostic
suite philosophy.

Rally statistics. The 60 curated rallies have an average duration of approximately 10 sec-
onds, with S strokes per rally on average. Each rally is partitioned into multiple diagnostic
segments for fine-grained probing; per-rally segment density and full distributional statistics
are reported in Table 1.

Coverage trade-off. We acknowledge that four source matches yield a comparatively
small number of distinct player pairs and tactical styles. This is a deliberate design choice:
a diagnostic suite that prioritizes dense expert annotation and per-dimension interpretability
necessarily trades player-coverage breadth for annotation depth. To prevent trivial player-
identity shortcuts, prompts that reference specific players are constructed using relative role

CHENG AND LI: DOUBLESEVAL                                                                     7
Table 1: Dataset statistics for the 60 curated rallies. Diagnostic segments are tactically deci-
sive intervals (e.g., scoring windows, role transitions) anchored within the full-rally context.
Instance counts per dimension reflect balanced coverage across the four diagnostic targets.
Annotation reliability metrics are computed on the 30% expert-audited subset.
            Statistic                              Mean           Std      Range
            Rally-level basics
            Duration (seconds)                     10.2           3.1     [6.5, 18.9]
            Strokes per rally (S)                  12.4           3.8       [7, 23]
            Diagnostic segment density
            Segments per rally                     40.1           5.3      [32, 51]
            Avg. segment duration (seconds)         2.8           0.6     [1.8, 4.2]
            Instance distribution by dimension
            L1: Atomic Recognition                 2,400        (25.0%)       –
            L2: Composite Understanding            2,400        (25.0%)       –
            L3: Causal Reasoning                   2,400        (25.0%)       –
            L4: Tactical Abstraction               2,400        (25.0%)       –
            Total instances                                     9,600
            Annotation reliability (audit subset)
            Intra-tier agreement (κ)                0.78–0.86      –          –
            Tier-to-expert alignment (Acc)        82.5%–89.5%      –          –



descriptors (e.g., “the back-court player on the serving team”) rather than proper names; we
further discuss this design in Section 3.2.2.


3.2.2   Diagnostic Prompt Construction and Instance Design

Paired Query Architecture. The ∼9,600 evaluation instances are structured as paired di-
agnostic queries. For each rally v and diagnostic dimension Di ∈ {D1 , D2 , D3 , D4 }, we in-
stantiate two complementary prompts targeting the tactical state within the scoring window
Wv : a Single-Choice Question (SCQ) and a Short-Answer Question (SAQ). This yields 4,800
SCQ instances and 4,800 SAQ instances. The SCQs provide a controlled evaluation baseline
with exactly one correct option derived from the expert annotation schema, while the SAQs
extend the same tactical context into open-ended generation to stress-test reasoning depth
and justification capability without answer scaffolding.


SCQ Design and Construction. SCQ prompts are formulated to isolate specific percep-
tual or relational bottlenecks under strict single-choice constraints. Each question presents
four mutually exclusive options: exactly one correct label sampled from the ground-truth
annotation Lv,d , and three distractors systematically constructed to reflect common model
failure modes (e.g., swapped player roles, inverted court zones, or temporally misaligned
causal links). This design ensures that SCQ accuracy measures model discrimination ca-
pability without ambiguity, serving as a reliable lower-bound for tactical comprehension in
each dimension.

8                                                            CHENG AND LI: DOUBLESEVAL

SAQ Design and Open-Ended Probing. SAQ prompts are derived by removing the single-
choice options and appending a directive that requires the model to generate a concise tac-
tical justification or descriptive summary (e.g., “Explain why the back-court player rotated
after the smash,” or “Describe the dominant coverage pattern during this phase.”). SAQs ex-
plicitly test the model’s ability to articulate causal chains, bind multi-cue observations, and
abstract strategic patterns without option scaffolding. By construction, SAQ outputs exhibit
high lexical variance, making direct string-matching evaluation unreliable and necessitating
semantic alignment.

Label-Mapping for SAQ Evaluation. To enable rigorous comparison with the SCQ base-
line and ground-truth labels, all SAQ responses are processed through the structured label-
mapping judge introduced in Stage 2. The judge receives the SAQ output alongside the
dimension-specific label space Lv,d and maps the free-form text to the single semantically
equivalent category. This step does not perform subjective scoring; it exclusively aligns
open-ended reasoning to the standardized evaluation vocabulary established during annota-
tion, ensuring that performance metrics reflect tactical comprehension rather than generative
phrasing preferences. The paired SCQ/SAQ design allows us to quantify the “reasoning
gap” between closed-set recognition and open-ended tactical articulation across all four di-
mensions.

3.2.3   Expert-Verified Scoring-Window Annotation
Scoring window as annotation anchor. For each rally V , we define a scoring window W
comprising the final scoring stroke and the 3–5 immediately preceding shots. While VLMs
ingest the full rally video as temporal context to capture long-horizon tactical evolution, ex-
pert annotations and diagnostic queries are exclusively anchored to the tactical state within
W . This design mirrors professional coaching analysis: the scoring formation dictates the
point outcome, but its tactical validity and intent are contingent on the immediate preceding
sequence. Consequently, W serves as the unified annotation target for all diagnostic dimen-
sions, with L1/L2 probing the immediate state within W , and D3/D4 evaluating the causal
and strategic links from earlier phases of V to the configuration in W .

Two-tier annotation pipeline. To balance coverage breadth and tactical fidelity, annota-
tion is organized into a structured two-tier pipeline. The first tier consists of two experienced
badminton analysts who independently annotate all 60 rallies. The second tier comprises two
certified National Level-1 Athletes (the highest non-professional competitive tier), who au-
dit a stratified 30% subsample (≈ 18 rallies) balanced across disciplines. Level-1 annotators
adjudicate discrepancies, correct tactically implausible labels, and establish the gold standard
for the audited subset. Their expertise ensures that complex role attributions and coverage
patterns are grounded in domain-accurate reasoning rather than superficial visual cues.

Tool and schema. Annotation is conducted via Label Studio[21], where experts assign
dimension-specific tactical labels to the state within W . These labels directly populate the
closed answer spaces Lk, j for MCQ construction and serve as semantic reference targets
for SAQ label-mapping. To prevent trivial identity-based shortcuts, all player references in
prompts and labels strictly use relative tactical descriptors (e.g., “the back-court player on
the serving team”) rather than proper names.

CHENG AND LI: DOUBLESEVAL                                                                                                                                                                          9

                                                               Two complementary zero-shot outputs
                                         Model
                                         Outputs                   SCQ          Exact Match                 SCQ Metrics                                 Failure Diagnosis
                                                      1             letter        schema gold                 level · field                     where does the tactical chain break?
                                                   Zero-shot                                                                                    Spatial state               Interaction binding
                                                   Evaluatio
            professional doubles rally                 n           SAQ           GPT-5 Judge                 SAQ Verdict
                                                                                                                                           Outcome attribution              Tactical abstraction
                                                                   free text    gold fields + rubric         field-wise grade


             Diagnostic Prompt
                L1-L4 · final-shot
                     focus                                              diagnosed bottlenecks → side-role, spatial, interaction, outcome,
                                                                                            and score constraints

                     VLM
               Zero-shot video QA
                                                      2                                                                Constraint         Revise /
                                                                  Base           Tactical Checklist                                       Rerank                Corrected            Gains
                                                   Test-time                      A-state · B-interaction               Prompt                                                      diagnosed
                                                   Checking    letter / text       C-outcome · Score                  role · coverage    same options             answer
                                                                                                                                                                                     failures
                                                                                                                    causal consistency     same task



              [Context]
              You are an experienced badminton doubles strategy analyst.                               [Context]
              <One or two sentences constraining the focus to the last rally shot and                  You are an experienced badminton doubles strategy analyst.
              forbidding out-of-video info.>                                                           <One or two sentences constraining focus and terminology (e.g., “near-
              [Question] <Stem>            [Answer Requirements]                                       side/far-side”).>
              [Options]                 - Output only a JSON object: {"answer":                        [Question] <Stem>            [Answer Requirements]
                                        "<Letter>"}                                                    [Tips] (optional)              Provide a concise paragraph inChinese.
              A. <Option A>             - <Letter> must be one of <allowed letters>.                   - <Guideline 1>                Do not output lists or JSON.
              B. <Option B>                   - No additional text or explanation.                     - <Guideline 2>
              ...                                                                                      ...




Figure 3: Two-Stage Evaluation and TacticCheck Pipeline. The framework processes
key moments to generate two complementary zero-shot outputs: SCQs (evaluated via exact
match) and SAQs (evaluated by a GPT-5 Judge). The diagnosed bottlenecks then inform a
test-time checking loop, where a structured tactical checklist and constraint prompts guide
the VLM to iteratively revise its initial answers.


Procedure and quality control. The two first-tier annotators label each rally indepen-
dently. Label Studio automatically surfaces per-window label discrepancies for manual
reconciliation. Within the 30% audit subset, Level-1 reviewers override consensus labels
when tactical reasoning is violated; this expert-corrected version serves as the gold stan-
dard. For the remaining 70%, resolved consensus labels are used as working ground truth.
Inter-annotator reliability on the audited subset shows substantial-to-almost-perfect intra-tier
agreement (Cohen’s κ ∈ [0.80, 0.87] for perceptual labels, κ ∈ [0.74, 0.82] for role attribu-
tion) and high tier-to-expert alignment (> 87% accuracy for stroke intent, > 79% for tactical
role assignment). These metrics confirm that the tiered pipeline yields consistent, domain-
validated annotations suitable for zero-shot diagnostic evaluation, while acknowledging the
inherent subjectivity of tactical role attribution in dynamic doubles play.

3.3     Two-Stage Evaluation Protocol
3.3.1   Stage 1: Zero-Shot VLM Inference
As illustrated in Figure 3, we evaluate four representative open-source VLMs: Qwen2.5-
VL, Qwen3-VL, VideoLLaMA3, and Molmo2. Each model processes the full rally video Vv
as temporal context, paired with dimension-conditioned diagnostic prompts that explicitly
target the tactical state within the scoring window Wv . Inference is conducted in a zero-shot
setting with deterministic decoding (temperature T = 0.1, top-p = 0.9, max output tokens
                                                            (0)
= 64). The models produce free-form textual responses Av,d for each rally v and diagnostic
dimension d ∈ {D1 , D2 , D3 , D4 }.

3.3.2   Stage 2: GPT-5 Label-Mapping Judge
Open-ended VLM outputs exhibit substantial lexical variance, making direct string match-
ing unreliable. To standardize evaluation, we employ GPT-5 as a structured label-mapping

10                                                                          CHENG AND LI: DOUBLESEVAL

judge. The judge receives a fixed system prompt specifying: (i) the dimension-specific tar-
get label space Lv,d derived from the expert annotation of Wv , (ii) the VLM’s free-form
           (0)
response Av,d , and (iii) a strict output schema (JSON with fields mapped_label and
confidence_score). GPT-5 performs semantic alignment rather than subjective scor-
ing, mapping each open-ended response to the predefined evaluation vocabulary established
during annotation. This step ensures consistent, reproducible label assignment across all
evaluated models without introducing generative phrasing bias.

3.3.3   Judge Reliability
To validate the mapping fidelity of the LLM judge, we conduct a human-in-the-loop verifica-
tion on a stratified random subset of Neval = 480 instances (5% of the full set). Two domain
experts independently assign labels, and we compute inter-annotator agreement (Cohen’s
κ = 0.86) and judge-expert agreement (κ = 0.81). Discrepancies between the judge and
experts are resolved via majority voting or expert arbitration. The judge demonstrates strong
alignment with human annotations across all four dimensions, with the lowest agreement
observed in Tactical Abstraction (κ = 0.73), reflecting the inherent ambiguity of high-level
strategic labeling. All downstream metrics are computed using the judge-mapped labels after
reliability verification.


3.4     TacticCheck: Constraint-Guided Test-Time Consistency Checking
3.4.1   Motivation
The diagnostic analysis shows that many errors are not isolated wrong labels, but inconsistent
tactical chains: a model may predict a plausible final outcome while assigning incompatible
team formation, interaction role, or terminal stroke evidence. We therefore use the lower-
level diagnostic fields as a test-time consistency signal. The goal is modest: TacticCheck
does not teach the model new badminton knowledge, and it does not use ground-truth labels.
It only checks whether a higher-level answer is compatible with the model’s own tactical
reading of the scoring moment.

3.4.2   Checklist Extraction
For each rally, we first collect the model’s zero-shot predictions on L1 fields and convert
them into a compact tactical checklist

                                 z = {ŝnear , ŝfar , b̂near , b̂far , ĉ, r̂},                  (1)

where ŝnear and ŝfar denote near-team and far-team spatial states, b̂near and b̂far denote inter-
action cues, ĉ denotes outcome attribution, and r̂ denotes score-related terminal evidence.
These fields are predicted by the same VLM under the same zero-shot setting. No expert
annotation is used in this step.

3.4.3   Constraint-Guided Option Reranking
For a higher-level single-choice question with candidate options O = {o1 , . . . , oN }, Tactic-
Check maps each option to a lightweight tactical signature φ (oi ) using the predefined answer

CHENG AND LI: DOUBLESEVAL                                                                                       11

schema. We then compute a consistency penalty between the option signature and the check-
list:
  Penalty(oi , z) = λs 1[φs (oi ) ̸∼ zs ] + λb 1[φb (oi ) ̸∼ zb ] + λc 1[φc (oi ) ̸∼ zc ] + λr 1[φr (oi ) ̸∼ zr ],
                                                                                                                (2)
where ̸∼ indicates a schema-level incompatibility, such as a candidate requiring a far-team
interaction when the checklist indicates a near-team interaction, or a score explanation that
contradicts the predicted terminal evidence. The final answer is selected by reranking candi-
date options:
                          ô = arg max [BaseScore(oi ) − Penalty(oi , z)] .                                     (3)
                                       oi ∈O
In practice, BaseScore is derived from the model’s original answer preference when avail-
able; otherwise the original selected option is retained as the default and only replaced when
another option has a clearly lower consistency penalty. This conservative rule reduces un-
necessary answer changes.

3.4.4    Scope and Limitations
TacticCheck is a lightweight test-time reranking method. It requires no parameter update,
no additional training data, and no access to ground-truth labels during inference. Its benefit
comes from down-ranking answers that contradict the model’s own lower-level tactical evi-
dence. However, the method is bounded by the quality of the checklist: if the L1 predictions
are wrong, the consistency signal can also be wrong. We therefore treat TacticCheck as a
diagnostic intervention that tests whether explicit tactical consistency helps, rather than as a
complete solution to multi-agent tactical reasoning.

3.5     Evaluation Metrics
We treat every prompt instance as an evaluation unit after applying the GPT-5 label mapper.
Single-choice questions (SCQ) are scored by exact matching the predicted option against
the gold label. Short-answer questions (SAQ) are first mapped to the same discrete label
space and then scored identically to SCQs. Dimension-wise accuracy Accd averages the
SCQ and SAQ accuracies within each level d (the two formats appear in one-to-one pairs
per rally), and the overall macro score is the unweighted mean across the four levels.
     TacticCheck operates only on SCQs because the reranker requires an explicit option set.
Its reported gains therefore compare the SCQ accuracy before reranking (“Base”) and after
reranking on the identical SCQ subset; SAQ accuracy remains unchanged and is excluded
from those deltas. Unless otherwise noted, tables that mix Base and TacticCheck results
adopt this SCQ-only accounting for fair comparison. Statistical significance for the SCQ
deltas is estimated via paired bootstrap over SCQ instances (1,000 resamples, p < 0.05).
Finally, failure-mode breakdowns are computed on the pre-reranking SCQ predictions so
that error categories align with the structured distractor taxonomy.


4       Experiments
4.1     Overall Zero-Shot Performance
We first evaluate all models in a zero-shot setting. Each model receives the full rally video
and answers diagnostic questions anchored to the scoring moment. Unless otherwise stated,

12                                                                                      CHENG AND LI: DOUBLESEVAL
Table 2: Zero-shot accuracy over single-choice and short-answer questions (%). Accu-
racy remains low across all four diagnostic levels. L1 is easier than the other levels for most
models, but even atomic recognition is far from saturated.
                                      Model               Overall       L1       L2           L3       L4
                                      Qwen2.5VL            27.57       33.50   27.50         23.80    25.50
                                      Qwen3VL              29.00       35.00   29.00         25.00    27.00
                                      VideoLLaMA3          32.30       35.65   28.79         29.33    35.43
                                      Molmo2               31.31       37.50   29.35         26.11    26.86


                                              Qwen2.5VL           Qwen3VL      VideoLLaMA3           Molmo2
                                          Diagnostic performance drops with reasoning depth

                         40
                               37.5
                               35.6                                                                             35.4
                               35.0
                         35    33.5
          Accuracy (%)




                                                           29.4
                                                           29.0
                                                           28.8                       29.3
                         30
                                                           27.5                                                 27.0
                                                                                                                26.9
                                                                                      26.1
                                                                                      25.0                      25.5
                         25                                                           23.8



                         20

                                L1                       L2                          L3                         L4
                              Atomic                  Composite                    Causal                     Tactical



Figure 4: Level-wise zero-shot performance over single-choice and short-answer ques-
tions. The benchmark does not only test final answer correctness: it separates atomic recog-
nition, composite understanding, causal reasoning, and tactical abstraction.


level-wise results aggregate both single-choice questions and label-mapped short-answer
questions. Table 2 reports level-wise accuracy, and Figure 4 visualizes the same trend.
    Overall performance falls in a narrow band, from 28.65% to 32.35%. This indicates that
current VLMs are not simply failing on one isolated model family. The weakness is shared
across architectures under the same diagnostic protocol. Performance also does not form a
perfectly monotonic curve over levels: for example, VideoLLaMA3 performs relatively well
on L4. We therefore do not interpret the levels as a strict difficulty ladder for every model.
Instead, the key observation is that all levels expose non-trivial errors, including the visually
grounded L1 questions.

4.2    Diagnostic Analysis
We next ask why zero-shot performance is low. DoublesEval is designed for this purpose:
each question is tied to an interpretable capability, so errors can be localized rather than only
counted. Figure 5 summarizes accuracy by capability group.
    The main bottleneck is not basic visibility alone. Models achieve their best capability
scores on temporal phase recognition, but drop on spatial state and interaction binding. These
two categories require the model to identify who occupies which tactical role and how the
two sides are coupled. Score detail is also difficult, especially when the answer depends on
the final stroke pattern rather than only the winning side. This pattern supports the central
motivation of DoublesEval: professional doubles badminton is compact enough to observe,
but still hard because the answer depends on relations between agents.

CHENG AND LI: DOUBLESEVAL                                                                             13

                             Capability-level diagnosis localizes failure modes

                Temporal       45.5          48.5          44.2           56.7    55
                   phase


                   Spatial     22.8          24.8          27.6           22.9    50
                     state

                                                                                  45
               Interaction     20.7          22.6          21.7           24.0
                   binding




                                                                                       Accuracy (%)
                                                                                  40
                 Spatial →     24.6          26.2          32.0           27.9
               interaction
                                                                                  35
                 Outcome       32.8          34.9          37.6           37.8
               attribution
                                                                                  30

                    Score      24.8          26.5          28.9           27.7
                    detail
                                                                                  25

                  Tactical     25.5          27.0          35.4           26.9
               abstraction                                                        20

                             Qwen2.5VL     Qwen3VL      VideoLLaMA3     Molmo2




Figure 5: Capability-level diagnosis. Temporal phase is relatively easier, while spatial
state, interaction binding, and score-detail reasoning are consistently weak. This suggests
that models often see parts of the scene but fail to bind players, teams, space, and outcome
into a coherent tactical state.


     Figure 6 gives a more fine-grained view of L1. Phase context and scoring side are com-
paratively stable, but interaction fields are much weaker. Stroke pattern is the hardest L1
field for all models. This is important because later causal questions often depend on these
same fields. If the model misreads the terminal stroke or binds the wrong player to the wrong
interaction, higher-level reasoning has little chance to be correct.
     The field-level results explain why aggregate accuracy alone is insufficient. A model
may select or generate a plausible answer locally while still relying on an unstable tactical
reading of the scoring moment. These errors are concentrated in the same places highlighted
above: spatial state, interaction binding, and terminal evidence. This motivates TacticCheck,
a lightweight test-time reranking method that does not try to teach the model new badminton
knowledge, but instead checks whether each candidate answer is consistent with the model’s
own lower-level tactical reading.


4.3   Improved Performance with Test-Time Consistency Checking
Following Section 3.4, TacticCheck first uses the model’s own L1 predictions as a tactical
checklist, including phase, team structure, interaction cues, and score evidence. For higher-
level single-choice questions, it reranks candidate options by penalizing options whose tac-
tical signatures conflict with this checklist. The method uses no ground-truth labels during
reranking and does not update model parameters.
    As shown in Table 3, TacticCheck improves overall accuracy by 6.55–7.83 percentage
points across the four models. The gain is consistent, but we avoid interpreting it as a com-
plete solution. First, TacticCheck accuracy remains below 40% for all models. Second, the
method changes some originally correct answers into incorrect ones. This is expected for
a test-time consistency reranker: when the model’s own checklist is wrong, reranking can
propagate the error. The result is therefore best understood as evidence that explicit tactical
consistency helps, not that it solves multi-agent tactical reasoning.
    These results support the overall story of the benchmark. DoublesEval reveals that the

14                                                                                    CHENG AND LI: DOUBLESEVAL

                                     Atomic fields reveal side binding and stroke-pattern bottlenecks


                       phase

                 scoring side

                 benefit side

                  root cause

                    cost side

                    terminal

                 near A-state

                  far A-state

                    outcome

                  far B-inter.

               stroke pattern

                near B-inter.                                                        Qwen2.5VL        VideoLLaMA3
                                                                                     Qwen3VL          Molmo2

                                 0         10       20       30          40           50         60        70
                                                                  Accuracy (%)



Figure 6: L1 field-level diagnosis. Even within atomic recognition, not all fields are equally
easy. Phase and scoring side are more reliable, while near/far interaction fields and stroke
pattern remain difficult.


Table 3: Test-time improvement with TacticCheck (%). TacticCheck improves all models,
but also introduces a smaller number of right-to-wrong flips. This confirms that consistency
checking is useful but not error-free.
                 Model                          Base     TacticCheck             ∆         W→R         R→W
                 Qwen2.5VL                      27.57       35.20             +7.63        12.41         4.78
                 Qwen3VL                        29.00       37.20             +8.20        13.46         5.26
                 VideoLLaMA3                    32.30       39.43             +7.13        12.84         5.71
                 Molmo2                         31.31       39.14             +7.83        12.97         5.14




main weakness is not only recognizing badminton actions, but binding visible evidence into
a coherent multi-agent tactical chain. A lightweight consistency reranker can recover part
of this gap, but the remaining errors show that future VLMs still need stronger interaction
modeling rather than only larger visual encoders or better prompt formatting.




5    Conclusion

In this work, we introduced DoublesEval, a diagnostic framework that exposes multi-agent
tactical reasoning limitations in VLMs through structured evaluation on professional dou-
bles badminton. Our experiments reveal consistent bottlenecks in spatial state recognition,
interaction binding, and causal reasoning across four diagnostic levels.

CHENG AND LI: DOUBLESEVAL                                                                 15

References
 [1] Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng,
     Lianghao Deng, Wei Ding, Chang Gao, Chunjiang Ge, et al. Qwen3-vl technical report.
     arXiv preprint arXiv:2511.21631, 2025.

 [2] Fabian Caba Heilbron, Victor Escorcia, Bernard Ghanem, and Juan Carlos Niebles.
     Activitynet: A large-scale video benchmark for human activity understanding. In Pro-
     ceedings of the ieee conference on computer vision and pattern recognition, pages 961–
     970, 2015.

 [3] Jintao Cheng, Kang Zeng, Zhuoxu Huang, Xiaoyu Tang, Jin Wu, Chengxi Zhang,
     Xieyuanli Chen, and Rui Fan. Mf-mos: A motion-focused model for moving object
     segmentation. In 2024 IEEE International Conference on Robotics and Automation
     (ICRA), pages 12499–12505. IEEE, 2024.

 [4] Jintao Cheng, Weibin Li, Jiehao Luo, Xiaoyu Tang, Zhijian He, Jin Wu, Yao Zou, and
     Wei Zhang. Scale, don’t fine-tune: Guiding multimodal llms for efficient visual place
     recognition at test-time. IFAC-PapersOnLine, 59(35):97–102, 2025.

 [5] Jintao Cheng, Weibin Li, Zhijian He, Jin Wu, Chi Man Vong, and Wei Zhang. Be-
     yond first-order: Learning riemannian geometries for invariant visual place recognition.
     arXiv preprint arXiv:2602.00841, 2026.

 [6] Christopher Clark, Jieyu Zhang, Zixian Ma, Jae Sung Park, Mohammadreza Salehi,
     Rohun Tripathi, Sangho Lee, Zhongzheng Ren, Chris Dongjoo Kim, Yinuo Yang, et al.
     Molmo2: Open weights and data for vision-language models with video understanding
     and grounding. arXiv preprint arXiv:2601.10611, 2026.

 [7] Adrien Deliège, Anthony Cioppa, Silvio Giancola, Jeroen Meester, Moein Seikavandi,
     Luc Van Gool, et al. Soccernet-v2: A dataset and benchmarks for holistic understand-
     ing of broadcast soccer videos. In Proceedings of the IEEE/CVF Conference on Com-
     puter Vision and Pattern Recognition (CVPR) Workshops, pages 2166–2176, 2021.

 [8] Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li, Shuhuai Ren, Renrui Zhang, Zihan
     Wang, Chenyu Zhou, Yunhang Shen, Mengdan Zhang, et al. Video-mme: The first-
     ever comprehensive evaluation benchmark of multi-modal llms in video analysis. In
     Proceedings of the IEEE/CVF conference on computer vision and pattern recognition,
     pages 24108–24118, 2025.

 [9] Anurag Ghosh, Suriya Singh, and CV Jawahar. Towards structured analysis of broad-
     cast badminton videos. In 2018 IEEE Winter Conference on Applications of Computer
     Vision (WACV), pages 296–304. IEEE, 2018.

[10] Xusheng He, Wei Liu, Shanshan Ma, Qian Liu, Chenghao Ma, and Jianlong Wu.
     Finebadminton: A multi-level dataset for fine-grained badminton video understand-
     ing. In Proceedings of the 33rd ACM International Conference on Multimedia, pages
     12776–12783, 2025.

[11] Yu-Chuan Huang, I-No Liao, Ching-Hsuan Chen, Tsì-Uí İk, and Wen-Chih Peng.
     Tracknet: A deep learning network for tracking high-speed and tiny objects in sports

16                                                       CHENG AND LI: DOUBLESEVAL

     applications. In 2019 16th IEEE international conference on advanced video and signal
     based surveillance (AVSS), pages 1–8. IEEE, 2019.

[12] Will Kay, Joao Carreira, Karen Simonyan, Brian Zhang, Chloe Hillier, Sudheendra Vi-
     jayanarasimhan, Fabio Viola, Tim Green, Trevor Back, Paul Natsev, et al. The kinetics
     human action video dataset. arXiv preprint arXiv:1705.06950, 2017.

[13] Weibin Li, Jiazheng Huang, Bohuan Xue, Wenhao Shao, Yijun Liu, and Xiaoyu Tang.
     Mdmu: Multimodal dynamic mamba unet for multimodal sentiment analysis. In 2025
     IEEE International Conference on Multimedia and Expo (ICME), pages 1–6. IEEE,
     2025.

[14] Bin Lin, Bin Zhu, Yang Ye, Munan Ning, Peng Jin, and Li Yuan. Video-llava: Learning
     united visual representation by alignment before projection. In Proceedings of the
     IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2024.

[15] Haotian Liu, Chunyuan Li, Yuheng Li, Bo Li, Yuanhan Zhang, Sheng Shen, and
     Yong Jae Lee. Improved baselines with visual instruction tuning. In Proceedings of the
     IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2024.

[16] Yuanxin Liu, Shicheng Li, Yi Liu, Yuxiang Wang, Shuhuai Ren, Lei Li, Sishuo Chen,
     Xu Sun, and Lu Hou. Tempcompass: Do video llms really understand videos? In
     Findings of the Association for Computational Linguistics: ACL 2024, pages 8731–
     8772, 2024.

[17] Jiehao Luo, Jintao Cheng, Qiuchi Xiang, Jin Wu, Rui Fan, Xieyuanli Chen, and Xiaoyu
     Tang. Overlapmamba: A shift state space model for lidar-based place recognition.
     IEEE Robotics and Automation Letters, 10(8):8380–8387, 2025.

[18] Pooyan Rahmanzadehgervi, Logan Bolton, Mohammad Reza Taesiri, and Anh Totti
     Nguyen. Vision language models are blind. In Proceedings of the Asian Conference on
     Computer Vision, pages 18–34, 2024.

[19] Aaditya Singh, Adam Fry, Adam Perelman, Adam Tart, Adi Ganesh, Ahmed El-
     Kishky, Aidan McLaughlin, Aiden Low, AJ Ostrow, Akhila Ananthram, et al. Openai
     gpt-5 system card. arXiv preprint arXiv:2601.03267, 2025.

[20] Tristan Thrush, Ryan Jiang, Max Bartolo, Amanpreet Singh, Adina Williams, Douwe
     Kiela, and Candace Ross. Winoground: Probing vision and language models for visio-
     linguistic compositionality. In Proceedings of the IEEE/CVF Conference on Computer
     Vision and Pattern Recognition, pages 5238–5248, 2022.

[21] Maxim Tkachenko, Mikhail Malyuk, Andrey Holmanyuk, and Nikolai Liubimov.
     Label studio: Data labeling software, 2020-2025. URL https://github.
     com/HumanSignal/label-studio. Open source software available from
     https://github.com/HumanSignal/label-studio.

[22] Shengbang Tong, Zhuang Liu, Yuexiang Zhai, Yi Ma, Yann LeCun, and Saining Xie.
     Eyes wide shut? exploring the visual shortcomings of multimodal llms. In Proceedings
     of the IEEE/CVF conference on computer vision and pattern recognition, pages 9568–
     9578, 2024.

CHENG AND LI: DOUBLESEVAL                                                              17

[23] Kuang-Da Wang, Yu-Tse Chen, Yu-Heng Lin, Wei-Yao Wang, and Wen-Chih Peng.
     The coachai badminton environment: Bridging the gap between a reinforcement learn-
     ing environment and real-world badminton games. In Proceedings of the AAAI Con-
     ference on Artificial Intelligence, volume 38, pages 23844–23846, 2024.

[24] Peng Wang, Shuai Bai, Sinan Tan, Shijie Wang, Zhihao Fan, Jinze Bai, Keqin Chen,
     Xuejing Liu, Jialin Wang, Wenbin Ge, et al. Qwen2-vl: Enhancing vision-language
     model’s perception of the world at any resolution. arXiv preprint arXiv:2409.12191,
     2024.

[25] Wei-Yao Wang, Wei-Wei Du, Wen-Chih Peng, and Tsi-Ui Ik. Shuttleset22: Bench-
     marking stroke forecasting with stroke-level badminton dataset. arXiv preprint arXiv,
     2306, 2023.
[26] Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and Wen-Chih Peng. Shuttleset: A
     human-annotated stroke-level singles dataset for badminton tactical analysis. In Pro-
     ceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data
     Mining, pages 5126–5136, 2023.
[27] Mert Yuksekgonul, Federico Bianchi, Pratyusha Kalluri, Dan Jurafsky, and James Zou.
     When and why vision-language models behave like bags-of-words, and what to do
     about it? arXiv preprint arXiv:2210.01936, 2022.

[28] Kang Zeng, Hao Shi, Jiacheng Lin, Siyu Li, Jintao Cheng, Kaiwei Wang, Zhiyong
     Li, and Kailun Yang. Mambamos: Lidar-based 3d moving object segmentation with
     motion-aware state space model. In Proceedings of the 32nd ACM international con-
     ference on multimedia, pages 1505–1513, 2024.
[29] Boqiang Zhang, Kehan Li, Zesen Cheng, Zhiqiang Hu, Yuqian Yuan, Guanzheng
     Chen, Sicong Leng, Yuming Jiang, Hang Zhang, Xin Li, et al. Videollama 3: Fron-
     tier multimodal foundation models for image and video understanding. arXiv preprint
     arXiv:2501.13106, 2025.
[30] Zheyuan Zhang, Fengyuan Hu, Jayjun Lee, Freda Shi, Parisa Kordjamshidi, Joyce
     Chai, and Ziqiao Ma. Do vision-language models represent space and how? evalu-
     ating spatial frame of reference under ambiguities. arXiv preprint arXiv:2410.17385,
     2024.
