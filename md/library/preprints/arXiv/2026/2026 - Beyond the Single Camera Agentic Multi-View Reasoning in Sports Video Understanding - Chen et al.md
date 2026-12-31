<!-- source: library/preprints/arXiv/2026/2026 - Beyond the Single Camera Agentic Multi-View Reasoning in Sports Video Understanding - Chen et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.11844 -->
<!-- authors: Kerui Chen; Jinglu Wang; Xiaoyi Zhang; Yan Lu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Beyond the Single Camera: Agentic Multi-View Reasoning in Sports Video Understanding

                                                            Beyond the Single Camera: Agentic Multi-View Reasoning
                                                                         in Sports Video Understanding

                                                                       Kerui Chen1∗ , Jinglu Wang2 , Xiaoyi Zhang2 , Yan Lu2†
                                                                                    1
                                                                                        Zhejiang University 2 Microsoft Research Asia




                                                                    Abstract
                                          Recent Multimodal Large Language Models (MLLMs)
                                          achieve strong performance on single-view video understand-
                                          ing benchmarks. However, sports videos involve dense occlu-
                                          sion, rapid motion, and complex interactions that are difficult
                                          to resolve from a single viewpoint. In practice, sports events
arXiv:2607.11844v2 [cs.CV] 4 Aug 2026




                                          are recorded from multiple camera angles, providing comple-
                                          mentary evidence used by referees. Yet, no existing benchmark
                                          evaluates MLLMs on multi-view sports video understanding.
                                          To address this gap, we introduce SportMV-Bench, a com-
                                          prehensive benchmark built from official match recordings,             Figure 1: Importance of multi-view perspectives in sports
                                          through a dedicated pipeline combining LLM-based genera-               understanding. (a) Single views (View 1 & 2) can yield
                                          tion, MLLM-based verification, and human filtering to ensure           incorrect judgments (Player #7 out) due to occlusion, while
                                          quality and consistency. SportMV-Bench contains 1022 multi-            a more informative view (View 3) reveals the correct result
                                          view video bundles and 3015 question-answer pairs spanning             (Player #23 out). (b) Accurate decisions require aggregating
                                          10 sports across three categories: Perception-Aware Recogni-           complementary evidence from multiple views to resolve vi-
                                          tion (PAR), Rule Event aware Interpretation (REI), and Ad-             sual ambiguities: the attacker fouls an opponent (View 1)
                                          judicative Decision Reasoning (ADR). Our analysis shows                without touching the ball (View 2), awarding the defensive
                                          that current MLLMs fail to effectively exploit multi-view in-
                                          formation, with the bottlenecks lying in fine-grained visual
                                                                                                                 team a free kick.
                                          perception and view selection rather than logical reasoning or
                                          domain knowledge. We propose SportMV-Agent, an agentic
                                          framework that orchestrates an iterative loop of active view           broadcast videos, they typically assume that a single camera
                                          selection, perception tool execution, and evidence-grounded            view provides sufficient evidence for question answering.
                                          reasoning, achieving a significant 15.61% relative improve-               In real-world, sports events are captured from multiple
                                          ment over the strongest MLLM baseline.                                 viewpoints to provide a complete perspective for referees and
                                                                                                                 audiences. Occlusion is common in sports: players often clus-
                                                                Introduction                                     ter around decisive moments, making critical actions hard to
                                        Sports video understanding has received significant atten-               observe from a single view. Moreover, athletes may intention-
                                        tion due to its wide applications in analytics (Mackenzie and            ally obscure events through exaggerated contact or simulated
                                        Cushion 2013), coaching (Groom and Nelson 2013), offi-                   falls, making single-view evidence not only incomplete but
                                        ciating support (Held et al. 2024b,a), content retrieval (Yu             sometimes misleading. As illustrated in Fig. 1(a), using only
                                        et al. 2003), and audience engagement (Midoglu et al. 2024).             View 1 or View 2 leads to an incorrect out-of-bounds
                                        Recent Multimodal Large Language Models (MLLMs) (Bai                     decision because the decisive touch is occluded, while in-
                                        et al. 2025; Team et al. 2024; a20 2025; Li et al. 2024a;                corporating View 3 reveals the correct outcome. Beyond
                                        Chen et al. 2026) demonstrate strong capabilities in video               occlusion, some queries require combining complementary
                                        understanding and reasoning, making them promising for                   evidence across views that may even appear conflicting. For
                                        sports video analysis. However, sports videos pose unique                example, in Fig. 1(b), View 1 localizes contact inside the
                                        challenges for MLLMs, such as rapid movements, dense                     penalty area, while View 2 shows that the defender did not
                                        player interactions, domain-specific rules, and the need for             touch the ball. Only by combining both views can the cor-
                                        fine-grained subtle visual cues. Several benchmarks have                 rect decision be made: a yellow card to attacker, and award
                                        been developed to study sports video understanding, such                 opponents a defensive free kick rather than a penalty. These
                                        as SoccerNet (Giancola et al. 2018), Sports-QA (Li et al.                examples highlight the importance of multi-view reasoning
                                        2024b), and multi-sport datasets (Xia et al. 2025, 2024).                for sports video understanding. Professional officiating sys-
                                        While these benchmarks advance holistic understanding of                 tems such as VAR, Instant Replay, and Hawk-Eye already
                                           ∗                                                                     rely on multi-camera setups for this reason. However, ex-
                                             This work was done when K. Chen was an intern at Microsoft
                                        Research Asia.
                                           †
                                             Corresponding author.

isting sports QA benchmarks do not evaluate the ability of          and Vasconcelos 2018), gymnastics (Shao et al. 2020a) and
MLLMs to reason across multiple views of the same event,            figure skating (Liu et al. 2020). Later datasets expanded the
as they provide only single-view inputs.                            task from simple action classification to temporal action pars-
    To fill this gap, we introduce SportMV-Bench, the first         ing (Shao et al. 2020b; Liu et al. 2021) and spatio-temporal
benchmark for multi-view sports video understanding. It             localization (Xu et al. 2024), and also introduced a wider
spans 10 different sports and comprises 1022 multi-view             variety of sports categories (Li et al. 2021).
video bundles (each with 2-5 diverse and asynchronous                  With the advent of MLLMs (Liu et al. 2024; Fang et al.
views) and 3015 QA pairs across three reasoning levels:             2024; Fu et al. 2025b,a; Yue et al. 2024), question-answering
Perception-Aware Recognition (PAR), Rule Event aware In-            (QA) benchmarks emerged as the standard paradigm for eval-
terpretation (REI), and Adjudicative Decision Reasoning             uating multimodal understanding in sports scenarios. Single-
(ADR). All videos are sourced from official public match            sport datasets include SoccerNet-X Foul (Held et al. 2023)
recordings to ensure real-world authenticity. QA pairs are          and SoccerBench (Rao et al. 2025) for recognition in soc-
constructed through a four-stage pipeline combining auto-           cer, FSBench (Gao et al. 2025) for scoring in figure skating,
matic generation, multimodal verification and human veri-           and FineBadminton (He et al. 2025) for rally-level under-
fication to ensure correctness, consistency with the videos,        standing in badminton. Other datasets like Sports-QA (Li
and visual answerability.                                           et al. 2024b), SPORTU (Xia et al. 2024) and SPORTR (Xia
    Through extensive experiments and analysis, we find that        et al. 2025) extend evaluation to multiple sports, incorporat-
current MLLMs perform poorly and fail to exploit multi-view         ing higher-level reasoning over rules and tactics. However,
information effectively. Providing all views jointly improves       these benchmarks typically offer a single-view video input,
only 0.9 points over a random single view, whereas anchoring        which cannot simulate or evaluate realistic scenarios where
an oracle view yields a 13.4% relative gain, indicating that        occlusions in one viewpoint necessitate joint reasoning over
decisive evidence exists across views but current models fail       multiple views.
to extract it. Moreover, providing annotated perception labels      Sports understanding methods. Early approaches cast
improves accuracy by +21.72 points, highlighting the critical       sports understanding as a classification or regression task,
role of fine-grained perception in overall performance. We          focusing on action recognition (Shao et al. 2020a; Li et al.
also observe that chain-of-thought reasoning degrades per-          2021), foul classification (Held et al. 2024b), and action qual-
formance, and textual domain-specific knowledge provides            ity assessment (Gao et al. 2025; Li, Li, and Vasconcelos
little improvement. These findings suggest that the primary         2018; Parmar and Morris 2019). With the development of
bottleneck lies not in logical reasoning or domain knowledge,       MLLMs, recent state-of-the-art models such as Qwen fami-
but in visual perception.                                           lies (Bai et al. 2025; Wang et al. 2024), GPT families (Jaech
    Motivated by these findings, we propose SportMV-Agent,          et al. 2024; Hurst et al. 2024a), and Gemini families (Team
an agentic multi-view reasoning framework. An orchestra-            et al. 2024, 2023) show remarkable general capabilities in
tor coordinates an iterative loop of evidence collection and        sports videos. Many existing efforts treat them as a unified
evidence-grounded reasoning: it actively selects informative        tool for tactical analysis (Caron and Müller 2023; Zhang et al.
views, invokes perception tools to extract fine-grained evi-        2025) and rule-based reasoning (Held et al. 2024c). However,
dence, and accumulates findings until sufficient confidence         these approaches typically operate on a single viewpoint and
is reached. Compared to the baseline (GPT-4.1), SportMV-            assume that all information required to answer the question
Agent improves the overall performance from 59.12% to               is fully contained within that view. This assumption sim-
68.35%, a relative gain of 15.61%.                                  plifies the problem compared to real-world sports scenarios,
    To sum up, our contributions are as follows:                    where key evidence is often distributed across multiple views
 • We present SportMV-Bench, the first multi-view                   and individual camera angles may suffer from occlusion. As
   sports video understanding benchmark, consisting of              a result, the capabilities of MLLMs in realistic multi-view
   1022 multi-view video bundles and 3015 QA pairs across           settings remain largely untested and underexplored, which
   three reasoning levels (PAR, REI, ADR).                          motivates our evaluation of MLLMs on multi-view sports
                                                                    video understanding.
 • We conduct a comprehensive empirical study revealing
   that current MLLMs fail to exploit multi-view evidence,
   with the bottleneck in visual perception and view selec-                         Sport-MV Benchmark
   tion rather than logical reasoning or domain knowledge.          In this section, we present SportMV-Bench, a benchmark
 • We propose SportMV-Agent, an agentic framework                   for multi-view sports video understanding designed to eval-
   whose orchestrator coordinates active view selection, per-       uate the capabilities of MLLMs in multi-view scenarios. We
   ception tool execution, and evidence-grounded reasoning,         detail its problem formulation, data construction pipeline and
   with design directly motivated by the empirical findings.        resulting data statistics.
                                                                    Problem formulation. We consider the task of multi-view
                      Related Work                                  sports video understanding. Let V = {V1 , V2 , . . . , VN } de-
Sports understanding benchmarks. Early sports under-                note N videos capturing the same sports event from different
standing datasets primarily focused on action classification        camera viewpoints, which may not be temporally synchro-
or action quality assessment in specific sports like soccer (Gi-    nized. Given a natural-language question q, the goal is to
ancola et al. 2018), basketball (Xu et al. 2024), diving (Li, Li,   infer the correct answer a by aggregating evidence across the

                                                                  hallucinated entities, and enforces a fixed JSON output con-
                                                                  taining the question, options, and gold answer, denoted as the
                                                                  tuple (q, A, a∗ ). Each synthesized item is linked to its corre-
                                                                  sponding multi-view clips for later multimodal verification.
                                                                  Stage 3: Multimodal verification. Despite the constraints in
                                                                  Stage 2, some synthesized items still deviate from the referee
                                                                  report, are answerable by commonsense alone, are unrelated
                                                                  to the video, or lack sufficient visual evidence. We therefore
                                                                  employ a strong MLLM (GPT-5 (a20 2025)) as an auditor.
                                                                  For each candidate tuple (q, A, a∗ ) with the referee report
Figure 2: Overview of SportMV-Bench. (a) The benchmark            R and multi-view clips V, the auditor 1) verifies whether
comprises ten sports categories and three types of questions,     the gold answer is consistent with R; 2) determines whether
each designed to evaluate a different aspect of sports under-     the item is answerable by commonsense alone, 3) checks
stading. (b) A real-match multi-view video example with its       whether the QA pair is semantically aligned with the video,
corresponding three types.                                        and 4) assesses whether the answer can be inferred from
                                                                  the video. We define a quality score ∈ [0, 10] to quantify
multi-view videos.                                                this verification process. Items that fail the consistency or
                                                                  commonsense check, or fall below the confidence threshold,
Dataset Construction                                              are filtered out. To reduce artifacts, the audit is repeated three
To construct a reliable and semantically rich QA corpus, we       times with the view order shuffled, and an item must pass all
design a pipeline leveraging LLMs and MLLMs, as illus-            three runs to be accepted.
trated in Figure 3, which comprises four stages: data col-        Stage 4: Authoritative manual filtering. Finally, we re-
lection, LLM-Based QA generation, multimodal verification         cruit five expert annotators to review the remaining items
and authoritative human annotations.                              to filter out ambiguous, non-visual, weakly grounded, or ill-
Stage 1: Data collection. We collect video sources and their      posed questions, and to refine the wording and options so
corresponding official refereeing decisions from public video     that the gold answer is clear and unique. The resulting cor-
platforms. To ensure sport diversity, SportMV-Bench spans         pus achieves high linguistic and multimodal alignment, pro-
ten sports: basketball, soccer, cricket, rugby, American foot-    viding a robust basis for evaluating multi-view, fine-grained
ball, ice hockey, baseball, tennis, volleyball and Australian     visual–textual understanding in sports officiating.
football. These sports jointly feature both global and local
viewpoints, exhibit significant diversity across camera angles    Dataset Statistics
and scenes, and involve frequent occlusions with complex          Our final SportMV-Bench consists of 3015 QA pairs, each
player interactions. Across all sources, we deliberately prior-   pairing a natural-language question with multi-view clips
itize contested and challenge plays to maximize difficulty. To    of the same event and requiring cross-view evidence ag-
obtain multi-view observations of the same event, we employ       gregation and reasoning to answer. As shown in Fig. 2, we
a three-stage pipeline comprising viewpoint-change detec-         categorize questions into three types, PAR, REI and ADR,
tion with PySceneDetect, content and quality filtering using      which account for 35.23%, 36.98%, and 27.79% of the cor-
a vision-language model, and viewpoint clustering based on        pus, respectively. These categories reflect increasing levels
DINOv2 (Oquab et al. 2024) features. After stage 1, for each      of reasoning and dependence on multi-view evidence. We
data instance, we obtain a multi-view video set V and its         detail each category as follows:
associated referee report R. Notably, these views are not
                                                                   • Perception-Aware Recognition (PAR). Evaluates low-
temporally synchronized, further increasing difficulty by re-
                                                                     level perceptual grounding of what happened across
quiring cross-view alignment. More details are provided in
                                                                     views (e.g., tackle, block, push). The focus is on robust
the supplementary material.
                                                                     action identification under occlusion, motion blur, or ad-
Stage 2: LLM-Based QA proposal. Conditioning an
                                                                     verse framing, benefiting from cross-view corroboration.
MLLM directly on the multi-view clips for QA synthesis
tends to produce hallucinated or redundant questions an-           • Rule Event Aware Interpretation (REI). Probes mid-
chored to salient but non-decisive content. We therefore             level, event/rule-sensitive reasoning: the question hinges
ground QA generation in the referee report, an authorita-            on a rule or event-based anchors specified in the query.
tive event-level answer source. Specifically, we prompt an           The model must localize these anchors in space and time
LLM to act as a referee certification exam setter. For each          across views and then obtain rule or event-related answers
report, the LLM proposes multiple-choice questions strictly          about what happens before or after these anchors.
grounded in the report text, with a gold answer extracted          • Adjudicative Decision Reasoning (ADR). Assesses
verbatim. The stem is anonymized (no team, player, or date           high-level normative inference by synthesizing multi-
names) to prevent the answer from leaking through surface            camera views to conclude what should be called. This
cues. Distractors must share the same semantic type as the           involves localizing the foul context (e.g., inside vs. out-
gold answer and be minimally contrasting variants drawn              side the box), estimating severity and intent, and mapping
from non-deciding details, preventing shortcuts based on             the situation to the appropriate sanction (yellow/red card,
type mismatch. The prompt forbids external knowledge and             free kick, penalty, flagrant) without any explicit hints,

                     Data collection                                     LLM-Based QA Proposal                   Multimodal Verification                   Manual Filtering
            Sports video              Foul label
                             {"Offense": "Offense",            Instruction                                                                                                  Final
                              "Contact": "With Contact",     - Simulate referee                                                                                           Benchmark
                              "Bodypart": "Under body",
                              "Action": "Tackling",
                                                             certification exam
                                                                                             Question                                 Filtering
                                                             - Follow referee
                                     ...,
                                                             report               LLM     Answer Choice                     MLLM
                              "Touch Ball": "No" }
                                                                                           Gold Answer
                                   Event caption                 Foul label                                              Verification Criteria             Filtering Criteria
                              5:18 2nd Quarter (2PT/3PT)                                   Referee report                                                  - Referee guidelines
             Segment by       Replay Center communicated
                                                                                                                         - Referee guidelines
                                                                                                                                                           - Commonsense inferable
                                                                                                                         - Commonsense inferable
           scene detection    with the courtside               Event caption                                             - Video correlation               - Visual inferable
                              administrator and overturned
                              the 3pt fg to a 2pt fg.                                                                    - Visual inferable                - Answer ambiguity




Figure 3: Benchmark construction pipeline. We construct the benchmark through four stages. First, we collect paired videos
and official referee reports from public video platforms. Second, we employ a LLM to propose candidate QA pairs based on
event captions and foul annotations, which helps mitigate the hallucination issue in MLLMs arising from redundant video
content. Third, we apply a MLLM to filter these pairs according to criteria such as video–QA consistency and commonsense
verification. Finally, human annotators further refine the dataset by removing ambiguous or unreasonable QA pairs.

    thereby rigorously testing cross-view spatiotemporal in-                                                   Setting              PAR            REI         ADR           Overall
    tegration and rule-grounded decision making.                                                        1-View (Random)            41.73           52.58       27.84           42.35
In summary, SportMV-Bench is the first benchmark that                                                     1-View (Best)            44.41           56.27       32.46           45.91
requires MLLMs to jointly reason across multiple asyn-                                                  M-View (Guided)            48.36           59.86       33.21           49.04
chronous camera views of the same sports event. Its three-                                                M-View (All)             42.63           52.41       29.97           43.26
level question hierarchy (PAR, REI, ADR) mirrors the cogni-                                                 + Knowledge            43.59           56.68       31.82           45.43
tive process of real-world sports officiating, from perceiving                                              + Oracle Tool          88.71           61.09       38.15           64.98
actions, to interpreting events under rules, to rendering ad-                                                  + COT               39.82           44.53       29.18           39.32
judicative decisions.
                                                                                              Table 1: Analysis of view configurations and different strate-
        Benchmark Analysis and Findings                                                       gies on MLLM performance. The highlighted row is Qwen3-
In this section, we establish a baseline evaluation protocol                                  VL-30B under our baseline evaluation protocol, and the bot-
for MLLMs on SportMV-Bench and conduct a systematic                                           tom three rows build on it with different strategies.
analysis to diagnose performance bottlenecks.
                                                                                              Can MLLMs effectively leverage multi-view information?
Baseline Evaluation Protocol                                                                  To examine how multi-view information affects MLLM per-
Given the multi-view video set V and question q, an MLLM                                      formance, we evaluate MLLMs under four view configura-
predicts the answer â by aggregating evidence across views.                                  tions that vary in two dimensions: view quantity (single vs.
A straightforward baseline treats the multi-view bundle as                                    multiple) and view quality (random vs. best vs. guided).
a single concatenated input, delegating all view selection                                      • 1-View (Random): a single randomly sampled viewpoint;
and cross-view fusion to the MLLM. Specifically, we pack                                        • 1-View (Best): the most suitable viewpoint for the ques-
all views with view-identifier tokens and question q into a                                       tion, annotated by a strong MLLM (GPT-5);
unified sequence S and feed it to the MLLM:                                                     • M-View (All): all available viewpoints provided jointly;
  â = MLLM(S), S = [ q; ⟨V 1⟩ X1 ; . . . ; ⟨V N ⟩ XN ], (1)                                    • M-View (Guided): multiple views provided, with explicit
where Xi denotes uniformly sampled frames from view Vi .                                          instruction to prioritize the best view while using others
For multiple-choice QA, the prediction follows likelihood                                         as auxiliary references.
maximization: â = arg maxak ∈A log pθ (ak | S). This base-
                                                                                              All configurations follow the baseline evaluation protocol in
line imposes no explicit structure for cross-view reasoning;
                                                                                              Eq. 1, differing only in the active views included in S and in
the MLLM must implicitly identify informative viewpoints,
                                                                                              prompting. We evaluate Qwen3-VL-30B, with results shown
discount misleading perspectives, and integrate complemen-
                                                                                              in Tab. 1, and observe two key findings:
tary cues within its fixed context budget.
                                                                                              1) Quantity of views ̸= quality of information. M-View (All)
   We evaluate a broad set of state-of-the-art open-source
                                                                                              yields only marginal gains over 1-View (Random) and re-
and proprietary MLLMs under this protocol. The detailed
                                                                                              mains substantially worse than 1-View (Best). Redundant,
experimental setup and full quantitative results are provided
                                                                                              occluded, or misleading angles introduce visual noise that
in experiment section. Overall, even the strongest models
                                                                                              offsets the benefit of complementary perspectives.
perform poorly, revealing substantial challenges in this task.
                                                                                              2) Active view selection is critical. M-View (Guided)
Bottleneck Analysis                                                                           achieves the best performance. The optimal strategy is not to
                                                                                              ingest more views, but to selectively focus on and aggregate
Beyond general video understanding, multi-view sports un-
                                                                                              the informative ones. Current MLLMs lack explicit mecha-
derstanding introduces two additional challenges: (1) effec-
                                                                                              nisms for autonomous view selection, structured cross-view
tive exploitation of multi-view information, and (2) robust
                                                                                              aggregation, and evidence-aware reasoning.
sports-specific reasoning. We analyze these aspects through
controlled experiments and extract insights that guide our                                    What can improve sports-specific reasoning? We fur-
method design.                                                                                ther examine representative strategies targeting reasoning

Figure 4: Overview of SportMV-Agent. The orchestrator coordinates an iterative loop: at each step it selects views, invokes
perception tools, analyzes evidence reliability, and decides whether to continue or emit the final answer.

bottlenecks:(1) Chain-of-Thought (COT), a widely adopted            Algorithm 1: SportMV-Agent workflow.
strategy for enhancing reasoning in LLMs; (2) Sports-               Require: q, V = {V1 , . . . , VN }, T , πθ
specific knowledge (SP-Knowledge), which provides do-               Ensure: Predicted answer â
main knowledge that the MLLM may lack; and (3) Fine-                 1: V0act ← V; E0 ← ∅; t ← 1                                       ▷ initialize
grained visual perception (FG-Perception), which sup-                2: while t ≤ tmax do
                                                                                        act
plies fine-grained action and contact recognition and ground-        3:    st ← (q, Vt−1    , Et−1 )                            ▷ construct state
ing information. The effects of these strategies are shown in        4:    (Ht , ot ) ← πθ (st ) ▷ generate thought + op.
Tab. 1. We draw the following three lessons:                         5:    if sufficient confidence from Ht then
1) COT solely cannot improve performance. Despite its                6:       return â ← ot                                 ▷ emit final answer
                                                                     7:    else if ot is ViewSelect then
proven effectiveness in many language and vision-language
                                                                     8:       Vtact ← ot (V)                                       ▷ select views
tasks, COT reasoning surprisingly leads to a decline in ac-          9:       Et ← πθ (Vtact )                                ▷ collect evidence
curacy for Qwen3-VL-30B on our benchmark. This suggests             10:    else if ot is ToolExec then
that in complex multi-view sports scenes, sequential reason-        11:        (T act, V tool ) ← ot (T , V)            ▷ select tool, target view
ing without reliable visual grounding amplifies hallucination       12:        Et ← πθ (T act (V tool ))                      ▷ collect evidence
rather than improving decision quality.                             13:    end if
2) Domain knowledge is not the primary bottleneck. We               14:    Et ← Et−1 ∪{Et }; t ← t+1                      ▷ accumulate evidence
provide detailed sports-specific guidelines for each option,        15: end while
generated by GPT-5 to highlight decisive cues. As shown
in Tab. 1, performance gains are negligible, indicating that
conceptual knowledge is not the limiting factor.                    at once, including occlusion and misleading views. We in-
                                                                    stead adopt an agentic approach: SportMV-Agent actively
3) Fine-grained visual perception is decisive. When supplied
                                                                    decides which view to examine, invokes specialized percep-
with annotated action and contact, performance improves
                                                                    tion tools to extract concrete evidence, and iteratively accu-
dramatically. This indicates that precise perception of player
                                                                    mulates findings until sufficient confidence is reached.
actions and interactions constitutes a primary bottleneck for
MLLMs in multi-view sports understanding. High-level rea-           Overview. As illustrated in Fig. 4, SportMV-Agent takes
soning strategies alone cannot compensate for deficiencies          as input a question q, multi-view videos V, and a set of
in low-level perceptual accuracy.                                   perception tools T , and outputs the predicted answer â. The
                                                                    framework consists of an orchestrator that coordinates an
Summary. Our analysis reveals three core bottlenecks for
                                                                    iterative loop of evidence collection and evidence-grounded
baseline MLLMs: (1) the inability to autonomously select
                                                                    reasoning, continuing until sufficient evidence is gathered
informative views, (2) fragile reasoning performance that is
                                                                    for a confident prediction.
highly sensitive to perceptual errors, and (3) insufficient fine-
grained visual perception, particularly for action recognition
                                                                    Orchestration
and contact detection.
                                                                    The orchestrator πθ serves as the central controller of
                                                                    SportMV-Agent. The full procedure is summarized in Alg. 1.
                     SportMV-Agent                                                                            act
                                                                    It maintains a reasoning state st = (q, Vt−1  , Et−1 ) compris-
As analyzed in the above section, existing MLLMs strug-             ing the question, the currently active views, and the evidence
gle with multi-view sports understanding. A single forward          accumulated from previous steps. At each iteration, given st ,
pass forces the model to passively process all perspectives         the orchestrator generates a thought Ht and an operation ot .

Ht represents a textual analysis and plan for the next step.                     Model                 PAR     REI     ADR     Overall
ot is either the final answer or an evidence collection op-           LLaVa-Next (Li et al. 2024a)     47.18   56.50   32.85   47.43
eration for next step, determined by the confidence of Ht .         Qwen2.5-VL-72B (Bai et al. 2025)   45.31   53.99   35.75   45.34
If the confidence is insufficient, the orchestrator triggers the      Qwen3-VL-30B (Team 2025)         42.63   52.41   29.97   43.26
                                                                     InternVL2.5 (Chen et al. 2024)    45.16   56.73   34.42   45.79
evidence-collection operation ot to obtain new evidence Et ;          GLM-4.5V (Team et al. 2025)      48.36   56.95   33.95   48.40
otherwise, it outputs the final answer â.                           DeepSeek-VL (Wu et al. 2024)      32.31   37.46   27.17   32.88
                                                                       GPT-4o (Hurst et al. 2024b)     52.25   59.55   41.80   52.31
Evidence Collection                                                   GPT-4.1 (Hurst et al. 2024b)     58.23   65.99   49.09   59.12
Evidence is collected through two complementary opera-                      SportMV-Agent              68.57   72.56   62.22   68.35
tions, chosen by the orchestrator according to the current         Table 2: Quantitative comparisons of the existing state-of-
state st : active view selection, which decides where to look,     the-art MLLMs on the SportMV-Bench. The best and second
and active tool execution, which decides what to extract.          best results are bold and underlined. All the numbers are
Active view selection. In complex sporting events, the “op-        presented in %.
timal” view is dynamic and context-dependent. When the
orchestrator determines that the current view suffers from
occlusion, motion blur, or lacks critical detail, it triggers a    Implementation details. Videos are processed at 2 fps. We
view-selection operation ot = ViewSelect to select infor-          report exact-match accuracy averaged over three runs. Each
mative angles Vtact ⊆ V. The system starts with access to the      model receives the same prompt and outputs the answer
full set of available views, denoted as V0act = V. Whenever        within <answer>...</answer> tags, parsed via regex
a view switch occurs, the video segment from the newly se-         (with gpt-4.1-mini as fallback). In SportMV-Agent, GPT-4.1
lected view is integrated into the agent’s observation context.    serves as the orchestrator, while Qwen2.5-VL-72B imple-
Active tool selection and execution. Fine-grained percep-          ments the perception tools, returning top-3 predictions with
tion is demonstrated to be critical for multi-view sports under-   confidence scores. Additional details are provided in the sup-
standing. We equip the framework with a Perception Toolbox         plementary material.
T that delivers sports-specific expertise as perception rather
than text. The orchestrator invokes these tools through the        Main Result
operation ot = ToolExec, which selects the appropriate             We report the main quantitative results in Tab. 2. Among
tool and target view based on the current state. The toolbox       all the baseline MLLMs, GPT-4.1 achieves the best per-
is extendable and currently includes three fundamental tools       formance at 59.12%, while GLM-4.5V is the strongest
designed for sports analysis:                                      open-source model (48.40%), leaving a substantial gap be-
  • Action Recognition (Tact ): outputs a ranked list of ac-       tween open- and closed-source models. Notably, models
    tion names with confidence scores.                             with strong general video understanding capabilities, such
  • Contact Detection (Tcon ): outputs a binary judgment           as Qwen3-VL-30B, show a performance drop on our multi-
    of whether physical contact occurs between two players.        view benchmark, highlighting the unique challenges of multi-
  • Contact Part Detection (Tpar ): triggered when contact         perspective sports reasoning. A category-wise results reveal
    is detected, outputs the body region involved.                 that most models excel in REI but struggle with PAR and
For example, given a football play question, the orchestrator      ADR, with average performance gaps of about 8.5% and
may start from a global view to identify the foul area. Re-        19.3%, respectively. As discussed in benchmark analysis,
alizing that the specific action type and physical contact is      REI often depends on a single decisive cue, whereas PAR
obscured, it triggers a view switch to a close-up sideline an-     is hindered by severe occlusions and ADR requires inte-
gle, invokes Tact to categorize the type of action, and then       grating evidence across multiple viewpoints together with
invokes Tcon to determine the situation of contact before          rule-based reasoning. SportMV-Agent, using GPT-4.1 as the
emitting a final decision.                                         orchestrator, significantly boosts performance from 59.12%
                                                                   to 68.35%, a relative improvement of 15.61%. This validates
                                                                   that the agentic design, effectively bridges the multi-view
                       Experiment                                  reasoning gap that standard MLLMs fail to address.
In this section, we evaluate both baseline MLLMs and                  A qualitative comparison with the COT baseline is shown
our proposed SportMV-Agent on SportMV-Bench. We first              in Fig. 5. COT suffers from visual error accumulation,
present the main results comparing SportMV-Agent against           whereas SportMV-Agent actively selects the most informa-
state-of-the-art MLLMs, followed by ablation studies that          tive view to capture critical details and reach the correct de-
validate the contribution of each component.                       cision. This example demonstrates how view switching and
Baseline MLLMs. We evaluate eight state-of-the-art                 tool invocation mitigates occlusion and improves multi-view
MLLMs on SportMV-Bench using the protocol in bench-                evidence integration.
mark analysis, including open-source models (LLaVA-
Next (Li et al. 2024a), Qwen2.5-VL-72B (Bai et al. 2025),
Qwen3-VL-30B (Team 2025), InternVL2.5-38B (Chen et al.
                                                                   Ablation Study
2024), GLM-4.5V (Team et al. 2025), DeepSeek-VL (Wu                We conduct ablation studies to evaluate the contributions of
et al. 2024)) and proprietary models (GPT-4o (Hurst et al.         key components in SportMV-Agent, summarized in Tab. 3.
2024b), GPT-4.1).                                                  The performance of SportMV-Agent is shown in Row 6.

Figure 5: Qualitative example. Comparison between the reasoning outputs of SportMV-Agent and the COT baseline. The
COT strategy suffers from visual error accumulation: due to occlusions in View 1 and View 2, it fails to consider the critical
evidence visible in View 3, incorrectly classifying the shot as a 3-pointer. In contrast, SportMV-Agent actively selects the most
informative viewpoint (View 3), capturing the player’s foot-on-line detail. By combining view selection with perception tools,
the framework correctly identifies the event as a 2-point field goal without foul. Key clues are highlighted in yellow, view
analysis in blue, tool perception in green.

    Orchestrator    Tool     Top-K VS PAR            REI        ADR         Overall       while the other two categories even decline slightly. This
1    GPT-4.1         -         -     -   58.23-10.34 65.99-6.57 49.09-13.13 59.12-9.23    suggests that the framework is robust to the choice of percep-
2    GPT-4o         Qwen     Top-3   ✓   57.44-11.13 65.30-7.26 46.01-16.21 57.36-10.99
3    GPT-4.1        Qwen     Top-3   ×   61.37-7.20 64.54-8.02 53.69-8.53 60.63-7.72      tion models and can leverage more cost-effective alternatives
4    GPT-4.1       GPT-4.1   Top-3   ✓   71.43+2.86 71.95-0.61 61.48-0.74 68.76+0.41      without significant loss in performance.
5    GPT-4.1        Qwen     Top-1   ✓   67.97-0.60 70.17-2.39 57.33-4.89 66.18-2.17
6    GPT-4.1        Qwen     Top-3   ✓   68.57       72.56      62.22       68.35         Robustness to tool response noise. As shown in Row 5, re-
                                                                                          stricting the retrieved results from top-3 candidates to top-1
Table 3: Ablation study on the key elements in SportMV-                                   results leads to a performance drop of 2.17%. This suggests
Agent. The VS column indicates whether the framework uses                                 that the framework possesses an inherent self-correction
active view selection. Red/green numbers indicate improve-                                mechanism; by providing a broader candidate set, the or-
ment/decline relative to our implementation of SportMV-                                   chestrator’s evidence analysis can filter out noise and rectify
Agent (row 6).                                                                            potential retrieval errors.

Impact of the orchestrator model. As shown in Row 2, re-                                                         Conclusion
placing GPT-4.1 with the less capable GPT-4o as the orches-                               In this paper, we introduce SportMV-Bench, the first multi-
trator results in a performance drop of 10.99%, underscoring                              view benchmark designed to evaluate MLLMs on multi-view
the critical role of a strong reasoning backbone for effective                            sports video understanding. SportMV-Bench is built from
evidence-grounded multi-view understanding.                                               real-world sports match videos, covers 10 different sports and
Impact of active view selection. As shown in Row 3, dis-                                  three primary question types, and contains 3015QA pairs that
abling the view switching module leads to a performance                                   have been dual filtered by an MLLM and human annotators.
drop of 7.72%. By actively switching to viewpoints with                                   Experiments reveal that current models often fail to select de-
fewer occlusions, the orchestrator provides higher-quality vi-                            cisive viewpoints, perform precise perception, and aggregate
sual inputs for perception tools, thereby reducing perceptual                             complementary evidence, leading to large gaps in multi-view
ambiguity and limiting error propagation. This observation                                sports understanding. To address these challenges, we present
is consistent with the view-selection bottleneck revealed in                              SportMV-Agent, an agentic framework equipped with an ac-
our benchmark analysis.                                                                   tive view selection mechanism and the ability to invoke var-
                                                                                          ious perception tools. We hope this challenging benchmark
Impact of perception tool models. As shown in Row 4, re-
                                                                                          will foreground the importance of multi-view evidence in
placing the Qwen perception tool with GPT-4.1 yields only a
                                                                                          sports videos and promote robust multi-view reasoning for
marginal overall improvement of 0.41%. Only the PAR cat-
                                                                                          sports understanding in real-world applications.
egory that focuses more on perception improves by 2.86%,

                        References                                 multiple views. In Proceedings of the IEEE/CVF Conference
2025. GPT-5 System Card OpenAI.                                    on Computer Vision and Pattern Recognition, 5086–5097.
Bai, S.; Chen, K.; Liu, X.; Wang, J.; Ge, W.; Song, S.; Dang,      Held, J.; Itani, H.; Cioppa, A.; Giancola, S.; Ghanem, B.;
K.; Wang, P.; Wang, S.; Tang, J.; et al. 2025. Qwen2. 5-vl         and Van Droogenbroeck, M. 2024b. X-vars: Introducing ex-
technical report. arXiv preprint arXiv:2502.13923.                 plainability in football refereeing with multi-modal large lan-
                                                                   guage models. In Proceedings of the IEEE/CVF Conference
Caron, M.; and Müller, O. 2023. TacticalGPT: uncovering            on Computer Vision and Pattern Recognition, 3267–3279.
the potential of LLMs for predicting tactical decisions in
professional football. In StatsBomb Conference, 1–11.              Held, J.; Itani, H.; Cioppa, A.; Giancola, S.; Ghanem, B.;
                                                                   and Van Droogenbroeck, M. 2024c. X-vars: Introducing ex-
Chen, K.; Wang, J.; Zhang, J.; Li, M.; Lu, Y.; and                 plainability in football refereeing with multi-modal large lan-
Fan, H. 2026. Scaling Video Understanding via Com-                 guage models. In Proceedings of the IEEE/CVF Conference
pact Latent Multi-Agent Collaboration. arXiv preprint              on Computer Vision and Pattern Recognition, 3267–3279.
arXiv:2605.00444.
                                                                   Hurst, A.; Lerer, A.; Goucher, A. P.; Perelman, A.; Ramesh,
Chen, Z.; Wang, W.; Cao, Y.; Liu, Y.; Gao, Z.; Cui, E.; Zhu, J.;   A.; Clark, A.; Ostrow, A.; Welihinda, A.; Hayes, A.; Rad-
Ye, S.; Tian, H.; Liu, Z.; et al. 2024. Expanding performance      ford, A.; et al. 2024a. Gpt-4o system card. arXiv preprint
boundaries of open-source multimodal models with model,            arXiv:2410.21276.
data, and test-time scaling. arXiv preprint arXiv:2412.05271.
                                                                   Hurst, A.; Lerer, A.; Goucher, A. P.; Perelman, A.; Ramesh,
Fang, X.; Mao, K.; Duan, H.; Zhao, X.; Li, Y.; Lin, D.; and        A.; Clark, A.; Ostrow, A.; Welihinda, A.; Hayes, A.; Rad-
Chen, K. 2024. Mmbench-video: A long-form multi-shot               ford, A.; et al. 2024b. Gpt-4o system card. arXiv preprint
benchmark for holistic video understanding. Advances in            arXiv:2410.21276.
Neural Information Processing Systems, 37: 89098–89124.            Jaech, A.; Kalai, A.; Lerer, A.; Richardson, A.; El-Kishky,
Fu, C.; Chen, P.; Shen, Y.; Qin, Y.; Zhang, M.; Lin, X.; Yang,     A.; Low, A.; Helyar, A.; Madry, A.; Beutel, A.; Carney,
J.; Zheng, X.; Li, K.; Sun, X.; et al. 2025a. MME: A compre-       A.; et al. 2024. Openai o1 system card. arXiv preprint
hensive evaluation benchmark for multimodal large language         arXiv:2412.16720.
models. In The Thirty-ninth Annual Conference on Neural            Li, F.; Zhang, R.; Zhang, H.; Zhang, Y.; Li, B.; Li, W.; Ma,
Information Processing Systems Datasets and Benchmarks             Z.; and Li, C. 2024a. Llava-next-interleave: Tackling multi-
Track.                                                             image, video, and 3d in large multimodal models. arXiv
Fu, C.; Dai, Y.; Luo, Y.; Li, L.; Ren, S.; Zhang, R.; Wang,        preprint arXiv:2407.07895.
Z.; Zhou, C.; Shen, Y.; Zhang, M.; et al. 2025b. Video-            Li, H.; Deng, A.; Ke, Q.; Liu, J.; Rahmani, H.; Guo, Y.;
mme: The first-ever comprehensive evaluation benchmark             Schiele, B.; and Chen, C. 2024b. Sports-qa: A large-scale
of multi-modal llms in video analysis. In Proceedings of           video question answering benchmark for complex and pro-
the Computer Vision and Pattern Recognition Conference,            fessional sports. arXiv preprint arXiv:2401.01505.
24108–24118.
                                                                   Li, Y.; Chen, L.; He, R.; Wang, Z.; Wu, G.; and Wang, L.
Gao, R.; Liu, X.; Hu, Z.; Xing, B.; Xia, B.; Yu, Z.; and           2021. Multisports: A multi-person video dataset of spatio-
Kälviäinen, H. 2025. Fsbench: A figure skating benchmark           temporally localized sports actions. In Proceedings of the
for advancing artistic sports understanding. In Proceedings        IEEE/CVF International Conference on Computer Vision,
of the Computer Vision and Pattern Recognition Conference,         13536–13545.
13595–13605.                                                       Li, Y.; Li, Y.; and Vasconcelos, N. 2018. Resound: Towards
Giancola, S.; Amine, M.; Dghaily, T.; and Ghanem, B. 2018.         action recognition without representation bias. In Proceed-
Soccernet: A scalable dataset for action spotting in soccer        ings of the European conference on computer vision (ECCV),
videos. In Proceedings of the IEEE conference on computer          513–528.
vision and pattern recognition workshops, 1711–1721.               Liu, S.; Liu, X.; Huang, G.; Feng, L.; Hu, L.; Jiang, D.;
Groom, R.; and Nelson, L. 2013. The Application of Video-          Zhang, A.; Liu, Y.; and Qiao, H. 2020. Fsd-10: a dataset
Based Performance Analysis in the Coaching Process 1: The          for competitive sports content analysis. arXiv preprint
coach supporting athlete learning. In Routledge handbook of        arXiv:2002.03312.
sports coaching, 96–107. Routledge.                                Liu, S.; Zhang, A.; Li, Y.; Zhou, J.; Xu, L.; Dong, Z.; and
He, X.; Liu, W.; Ma, S.; Liu, Q.; Ma, C.; and Wu, J.               Zhang, R. 2021. Temporal segmentation of fine-gained se-
2025. FineBadminton: A Multi-Level Dataset for Fine-               mantic action: A motion-centered figure skating dataset. In
Grained Badminton Video Understanding. arXiv preprint              Proceedings of the AAAI conference on artificial intelligence,
arXiv:2508.07554.                                                  volume 35, 2163–2171.
Held, J.; Cioppa, A.; Giancola, S.; Hamdi, A.; Devue, C.;          Liu, Y.; Duan, H.; Zhang, Y.; Li, B.; Zhang, S.; Zhao, W.;
Ghanem, B.; and Van Droogenbroeck, M. 2024a. Towards               Yuan, Y.; Wang, J.; He, C.; Liu, Z.; et al. 2024. Mmbench: Is
AI-powered video assistant referee system for association          your multi-modal model an all-around player? In European
football. arXiv e-prints, arXiv–2407.                              conference on computer vision, 216–233. Springer.
Held, J.; Cioppa, A.; Giancola, S.; Hamdi, A.; Ghanem, B.;         Mackenzie, R.; and Cushion, C. 2013. Performance analy-
and Van Droogenbroeck, M. 2023. VARS: Video assistant              sis in football: A critical review and implications for future
referee system for automated soccer decision making from           research. Journal of sports sciences, 31(6): 639–676.

Midoglu, C.; Sabet, S. S.; Sarkhoosh, M. H.; Majidi, M.;          Xu, J.; Zhao, G.; Yin, S.; Zhou, W.; and Peng, Y. 2024.
Gautam, S.; Solberg, H. M.; Kupka, T.; and Halvorsen, P.          Finesports: A multi-person hierarchical sports video dataset
2024. Ai-based sports highlight generation for social media.      for fine-grained action understanding. In Proceedings of
In Proceedings of the 3rd Mile-High Video Conference, 7–          the IEEE/CVF Conference on Computer Vision and Pattern
13.                                                               Recognition, 21773–21782.
Oquab, M.; Darcet, T.; Moutakanni, T.; Vo, H.; Szafraniec,        Yu, Y.; Liu, H.; Wang, H.; and Zhou, D. 2003. Content-based
M.; Khalidov, V.; Fernandez, P.; Haziza, D.; Massa, F.; El-       TV sports video retrieval using multimodal analysis. In Third
Nouby, A.; et al. 2024. Dinov2: Learning robust visual fea-       International Symposium on Multispectral Image Processing
tures without supervision. Transactions on Machine Learn-         and Pattern Recognition, volume 5286, 962–967. SPIE.
ing Research Journal.                                             Yue, X.; Ni, Y.; Zhang, K.; Zheng, T.; Liu, R.; Zhang, G.;
Parmar, P.; and Morris, B. 2019. Action quality assessment        Stevens, S.; Jiang, D.; Ren, W.; Sun, Y.; et al. 2024. Mmmu:
across multiple actions. In 2019 IEEE winter conference on        A massive multi-discipline multimodal understanding and
applications of computer vision (WACV), 1468–1476. IEEE.          reasoning benchmark for expert agi. In Proceedings of
Rao, J.; Li, Z.; Wu, H.; Zhang, Y.; Wang, Y.; and Xie, W.         the IEEE/CVF Conference on Computer Vision and Pattern
2025. Multi-agent system for comprehensive soccer under-          Recognition, 9556–9567.
standing. In Proceedings of the 33rd ACM International            Zhang, J.; Han, D.; Han, S.; Li, H.; Lam, W.-K.; and Zhang,
Conference on Multimedia, 3654–3663.                              M. 2025. ChatMatch: Exploring the potential of hybrid
Shao, D.; Zhao, Y.; Dai, B.; and Lin, D. 2020a. Finegym:          vision–language deep learning approach for the intelligent
A hierarchical video dataset for fine-grained action under-       analysis and inference of racket sports. Computer Speech &
standing. In Proceedings of the IEEE/CVF conference on            Language, 89: 101694.
computer vision and pattern recognition, 2616–2625.
Shao, D.; Zhao, Y.; Dai, B.; and Lin, D. 2020b. Intra-and
inter-action understanding via temporal action parsing. In
Proceedings of the IEEE/CVF conference on computer vision
and pattern recognition, 730–739.
Team, G.; Anil, R.; Borgeaud, S.; Alayrac, J.-B.; Yu, J.; Sori-
cut, R.; Schalkwyk, J.; Dai, A. M.; Hauth, A.; Millican, K.;
et al. 2023. Gemini: a family of highly capable multimodal
models. arXiv preprint arXiv:2312.11805.
Team, G.; Georgiev, P.; Lei, V. I.; Burnell, R.; Bai, L.;
Gulati, A.; Tanzer, G.; Vincent, D.; Pan, Z.; Wang, S.;
et al. 2024. Gemini 1.5: Unlocking multimodal understand-
ing across millions of tokens of context. arXiv preprint
arXiv:2403.05530.
Team, Q. 2025. Qwen3 Technical Report. arXiv:2505.09388.
Team, V.; Hong, W.; Yu, W.; et al. 2025. Glm-4.5 v and
glm-4.1 v-thinking: Towards versatile multimodal reason-
ing with scalable reinforcement learning. arXiv preprint
arXiv:2507.01006.
Wang, P.; Bai, S.; Tan, S.; Wang, S.; Fan, Z.; Bai, J.; Chen,
K.; Liu, X.; Wang, J.; Ge, W.; et al. 2024. Qwen2-vl: En-
hancing vision-language model’s perception of the world at
any resolution. arXiv preprint arXiv:2409.12191.
Wu, Z.; Chen, X.; Pan, Z.; Liu, X.; Liu, W.; Dai,
D.; Gao, H.; Ma, Y.; Wu, C.; Wang, B.; et al. 2024.
Deepseek-vl2: Mixture-of-experts vision-language models
for advanced multimodal understanding. arXiv preprint
arXiv:2412.10302.
Xia, H.; Ge, H.; Zou, J.; Choi, H. W.; Zhang, X.; Suradja,
D.; Rui, B.; Tran, E.; Jin, W.; Ye, Z.; et al. 2025. SportR: A
Benchmark for Multimodal Large Language Model Reason-
ing in Sports. arXiv preprint arXiv:2511.06499.
Xia, H.; Yang, Z.; Zou, J.; Tracy, R.; Wang, Y.; Lu, C.; Lai,
C.; He, Y.; Shao, X.; Xie, Z.; et al. 2024. Sportu: A com-
prehensive sports understanding benchmark for multimodal
large language models. arXiv preprint arXiv:2410.08474.

      Beyond the Single Camera: Agentic                                         Which offense category best applies to this infringement?




                                                                  View 1
                                                                                                                                            Confused Image

     Multi-View Reasoning in Sports Video                                       A:Direct free kick for holding an opponent.
                                                                                B:Penalty kick for tripping an opponent..
                Understanding                                                   C:No offense; fair challenge.




                                                                  View 2
                                                                                D:Deliberate handball resulting in a direct free kick.


               Supplementary Material
                                                                  Figure 1: Hallucinated Answer Choice Example. The direct
  In this supplementary material, we present the following:       free kick is actually caused by a sliding tackle, but the MLLM
 • Discussion of MLLM-Based QA Generation                         introduces wrong visual information into the options, so none
 • More Qualitative Example                                       of the options is correct.
 • More Implementation Details
                                                                                       As the Manchester United attacker cuts inside near the right edge
 • More Data Construction Details




                                                                  View 1
                                                                                       of the penalty area, the Arsenal defender slides and clips the
                                                                                       attacker’s leg with no clear ball contact. Which action
 • Dataset QA Examples                                                                 classification best describes the defender’s challenge in the clip?
                                                                                       A:Aerial challenge.
                                                                                       B:Standing tackle.




                                                                  View 2
 Discussion of MLLM-Based QA Generation                                                C:Sliding tackle.
                                                                                       D:Goalkeeper’s challenge with hands.
As mentioned in the main paper, using MLLMs as a QA
generator can yield undesirable items once visual input is
introduced. Beyond the failure mode discussed in the main         Figure 2: Easily Answerable Item Example. The key cue
paper, we observe three additional types:                         “slide” already appears in the question, so the MLLM can
                                                                  easily produce the correct answer without real understanding,
 • Hallucinated Answer Choice. The MLLM sometimes                 which is undesirable for evaluation.
   misperceives the visual scene, and such erroneous vi-
   sual information is mixed with the correct signals from
   the referee report, giving rise to spurious but plausible                   More Qualitative Example
   answer options. As shown in Fig. 1, the referee report
   clearly labels the decision as a free kick. However, after     In this section, we provide a qualitative comparison result
   incorporating visual information, the MLLM incorrectly         (Fig. 3) in addition between our SportMV-Agent and the
   introduces spurious events (e.g., a holding foul in the con-   COT strategy. As illustrated in Fig. 3, CoT fails to provide
   fused image) into the options, resulting in no candidate       a correct ruling for this complex ADR case. A closer in-
   corresponding to the true decision.                            spection of the CoT reasoning process reveals that its lack of
                                                                  dynamic viewpoint switching leads it to overlook the illegal
 • Easily Answerable Item. Some questions are supposed            contact initiated by the offensive player in View 3. In con-
   to require first perceiving the video and then reasoning       trast, SportMV-Agent successfully identifies this infraction
   over the context. However, the MLLM may directly in-           by strategically switching perspectives and invoking special-
   clude the information that should be visually perceived        ized contact-detection tools. By capturing the upper-body
   in the question, making the resulting item overly sim-         contact (specifically at the neck) and synthesizing informa-
   ple. As shown in Fig. 2, although the correct answer is        tion across multiple views, our method correctly classifies
   a sliding tackle, the MLLM explicitly encodes the ob-          the incident as an offensive foul in accordance with official
   served visual cue (“defender slide”) in the question. This     regulations.
   causes the question to be trivial and easily answerable
   even without watching the video. Meanwhile, when we
   use the same MLLM (GPT-5) to both generate and answer                     More Implementation Details
   the QA pairs, it solves almost all questions correctly. We     As mentioned in the main paper, we leverage Qwen2.5-VL-
   hypothesize that this is because constraining the MLLM         72B (Bai et al. 2025) as the action recognition tool, contact
   to produce visually verifiable questions encourages it to      detection tool and contact part detection tool in our proposed
   generate relatively simple items whose answers lie well        agentic framework. The output of the action recognition and
   within GPT-5’s existing capabilities, thereby failing to       contact part detection tool comprises the Top-3 retrieval re-
   probe the model’s unknown weaknesses or more chal-             sults and their corresponding confidence scores. In this sec-
   lenging failure modes.                                         tion, we will provide more details. For action recognition,
 • General Video Question. The introduction of visual in-         we restrict the model’s output space to the predefined action
   formation may lead the MLLM to generate overly gen-            taxonomies of the respective datasets. Specifically, for soccer
   eral questions that can be answered without any sports-        tasks, the model is constrained to the action classes defined
   specific understanding, which is misaligned with our eval-     in SoccerNet(Giancola et al. 2018); for basketball tasks, it is
   uation objective. As shown in Fig. 4, the generated ques-      limited to the categories within FineSports(Xu et al. 2024).
   tion asks about the phase of the NBA season, which can         This definition of action sets is comprehensive enough for the
   be answered directly from the scoreboard in view 1. How-       relevant sports categories, effectively preventing ’open-set’
   ever, this question is unrelated to sports knowledge and       hallucinations and facilitating a more objective evaluation
   thus misaligned with our evaluation goal.                      of the reasoning pipeline. For the contact part detection tool,
                                                                  we employ a hierarchical classification strategy. The model is

Figure 3: Qualitative example. Comparison between the reasoning outputs of SportMV-Agent and the COT baseline. The COT
strategy suffers from visual missing: it fails to consider the critical evidence visible in View 3, incorrectly classifying the foul
as a defensive shooting foul. In contrast, SportMV-Agent actively selects the most informative viewpoint (View 3), capturing
the offensive player’s illegal contact with the defender’s neck. By synthesizing this with consistent observations of the defender’s
legal verticality and positioning across other views, SportMV-Agentaccurately concludes an offensive foul.


                  Based on the given videos, during which phase of the NBA season        Sport                 Official video-review source
View 1




                  is this game being played?
                                                                                         Basketball            NBA Replay Center
                  A:Late regular-season game fighting for playoff seeding.               Soccer                Video Assistant Referee (VAR)
                  B:Eastern Conference Play-In Tournament.                               Cricket               Decision Review System (DRS)
View 2




                  C:Eastern Conference Finals, Game 1.
                  D:Eastern Conference First-Round playoff game.
                                                                                         Rugby                 Television Match Official (TMO)
                                                                                         American football     Instant Replay review
                                                                                         Ice hockey            NHL Situation Room review
Figure 4: General Video Question Example. The question                                   Baseball              MLB Replay Review
and options are all correct, but is unrelated to the sports                              Tennis                Hawk-Eye challenge
                                                                                         Volleyball            Video Challenge System
knowledge.
                                                                                         Australian football   AFL Score Review

                                                                                    Table 1: Official video-review mechanism used as the multi-
required to first categorize the contact as either upper body or
                                                                                    view source for each of the ten sports in SportMV-Bench.
under body before specifying the exact anatomical part. This
coarse-to-fine approach reduces initial search complexity and
minimizes fine-grained confusion, mirroring the systematic
observation process of professional referees.                                       several broadcast cameras and announces an authoritative
                                                                                    ruling. Such broadcasts are thus an ideal source of multi-
          More Data Construction Details                                            view data: a single clip already contains the same event from
                                                                                    multiple angles, together with a ground-truth decision that we
Video Sources Collection                                                            later use as the answer source for QA construction (Stage 2).
SportMV-Bench is built from officiating-review (replay)                             Tab. 1 lists the review mechanism we target for each of the ten
broadcasts. Our key observation is that, to adjudicate a con-                       sports. Basketball clips are collected from the NBA official
tested play, every major sport operates an official video-                          replay archive, soccer clips are adopted from SoccerNet (Gi-
review protocol that replays the same decisive moment from                          ancola et al. 2018), and the remaining eight sports are crawled

Figure 5: QA examples from SportMV-Bench. We show four examples drawn from baseball, volleyball, cricket, and rugby.
Each example pairs a question and its four answer options with the corresponding multi-view clips. Deriving the correct answer
requires aggregating evidence across cameras rather than relying on a single view.


from a public video platform (YouTube).                            Multi-View Segmentation and Filtering.
Crawling procedure. For each of the eight crawled sports,          Since review footage interleaves distinct viewpoints of the
we design a set of event-level search queries that target          same action within a single continuous stream, we design a
single-event review clips rather than long compilations, e.g.,     three-step procedure to recover a clean set of camera view-
“cricket DRS review overturned out decision”, “rugby TMO           points. (i) Shot segmentation. We apply shot-boundary de-
try or no try”, and “tennis Hawk-Eye challenge ball in or          tection to partition each review sequence into consecutive
out”. For every query, candidate videos are retrieved and          shots. (ii) Content filtering. Broadcast streams are heav-
filtered on the fly by three complementary rules:                  ily interleaved with non-action content, such as scoreboards,
 • Duration window. We keep only clips whose length                graphics, decision cards, and tight close-ups of players or ref-
   matches a typical single-event review, using a per-sport        erees; treating every shot as a viewpoint therefore severely
   window of 15–45 s for fast reviews (cricket, rugby, ten-        over-counts. With a single vision-language model (GPT-4.1)
   nis, Australian football) and 15–90 s for longer replay         call per clip, we classify the representative frame of every
   segments (American football, ice hockey, baseball, vol-         shot as game, close-up or graphic, and, for game shots, addi-
   leyball). This removes both trivially short junk and hour-      tionally assign a coarse camera-viewpoint label (e.g., broad-
   long compilations, talks, or full matches.                      case wide, high behind goal, sideline). We retain only game
                                                                   shots and discard all graphic and close-up shots. (iii) View-
 • Positive title requirement. A candidate is retained only        point clustering. As the broadcast repeatedly cuts back and
   if its title matches a per-sport keyword whitelist cover-       forth between the same cameras, multiple shots may corre-
   ing the sport name and its officiating jargon (e.g. DRS,        spond to an identical viewpoint. We extract DINOv2 features
   TMO, VAR, Hawk-Eye, situation room, score                       from the retained shots and perform agglomerative cluster-
   review). This is our primary anti-drift guard, preventing       ing to merge visually redundant shots, yielding the set of
   cross-sport contamination such as an American-football          genuinely distinct camera viewpoints. Only instances with
   query returning soccer VAR clips.                               at least two distinct viewpoints are kept as valid multi-view
 • Blocklist. We reject titles matching an explainer/com-          samples, while single-view instances are discarded. Notably,
   pilation blocklist (e.g., explainer, top 10, compilation,       the resulting multi-view clips for a given event are not tem-
   reaction, press conference) and video-game footage (e.g.,       porally synchronized, which further increases task difficulty
   Madden, 2K, FIFA), which otherwise leak in when gen-            by requiring the model to establish correspondence across
   uine in-sport review clips are scarce.                          unaligned views.
All retrieved videos are downloaded at up to 720p, dedupli-
cated across runs via a global download archive, and capped        Human Filtering and Refining
per sport to maintain balance. For each clip, we retain the        The automatic pipeline (Stages 1–3) already removes most
official decision, together with its metadata (title, uploader,    low-quality items, but a small fraction of QA pairs remain
and description recording the verdict), as authoritative textual   ambiguous, weakly grounded, or answerable without watch-
ground truth. All material is used strictly for non-commercial     ing the videos. We therefore conduct a final round of expert
academic research.                                                 human filtering and refinement.

Annotators. We recruit five annotators with prior experience
in the corresponding sports and their officiating rules. Be-
fore annotation, all annotators are given a unified guideline
describing the three question types (PAR, REI, ADR), the
definition of a valid multi-view question, and the reasons an
item should be rejected.
Review protocol. Each item is presented together with its
question, four options, and the associated multi-view clips.
An annotator first attempts to answer the question from the
videos alone, and then judges the item against four criteria:
 • Visual answerability. The correct answer must be deriv-
   able from the multi-view clips, not from commonsense
   or textual priors.
 • Grounding and uniqueness. The gold answer must be
   consistent with the official ruling, and exactly one option
   should be correct.
 • Clarity. The question and options must be unambiguous
   and free of leaking cues.
For each item, an annotator either keeps, edits, or discards
it. Editing includes rephrasing the question for neutrality and
clarity, and revising distractors so that they remain plausi-
ble yet clearly incorrect. To ensure reliability, every item is
reviewed by at least two annotators, and an item is retained
only when they agree; disagreements are resolved by a third
annotator. This stage removes a further 13.81% of the can-
didate items and refines the wording of many others, yield-
ing the final 3015 QA pairs. The resulting corpus exhibits
high linguistic quality and multimodal alignment, provid-
ing a reliable basis for evaluating multi-view, fine-grained
visual-textual understanding in sports officiating.

                Dataset QA Examples
To provide a more intuitive understanding of SportMV-
Bench, Fig. 5 presents representative QA examples in dif-
ferent sports. Each example pairs a question and four an-
swer options (with the correct answer highlighted) with its
multi-view clips. Answering correctly requires aggregating
evidence across cameras rather than relying on a single view.
