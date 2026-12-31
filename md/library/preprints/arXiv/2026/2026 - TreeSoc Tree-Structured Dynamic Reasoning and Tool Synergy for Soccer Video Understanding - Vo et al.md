<!-- source: library/preprints/arXiv/2026/2026 - TreeSoc Tree-Structured Dynamic Reasoning and Tool Synergy for Soccer Video Understanding - Vo et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.10990 -->
<!-- authors: Thanh-Nhan Vo; Thanh-Khoi Nguyen; Trong-Thuan Nguyen; Trung-Hoang Le; Minh-Triet Tran -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# TreeSoc: Tree-Structured Dynamic Reasoning and Tool Synergy for Soccer Video Understanding

                                              TreeSoc: Tree-Structured Dynamic Reasoning and Tool
                                                    Synergy for Soccer Video Understanding
                                                         Thanh-Nhan Vo1,2 , Thanh-Khoi Nguyen1,2 , Trong-Thuan Nguyen1,2 ,
                                                                   Trung-Hoang Le1,2 , and Minh-Triet Tran1,2
                                                           1
                                                               University of Science, VNU-HCM, Ho Chi Minh City, Vietnam
                                                                2
                                                                  Vietnam National University, Ho Chi Minh City, Vietnam

                                                                                          ABSTRACT
                                         Automated understanding of complex soccer scenarios from video remains a significant challenge for contempo-
                                         rary vision-language models (VLMs), which suffer from shallow cross-modal alignment and exhibit fundamental
                                         limitations in multi-step reasoning and coordinated tool integration. We present TreeSoc, a structured reason-
                                         ing framework that reformulates soccer video question answering as a hierarchical search problem rather than a
                                         single-pass prediction. Specifically, TreeSoc employs a dynamic depth-first search (DFS) mechanism that decom-
                                         poses complex queries into sequentially ordered sub-tasks, enabling iterative reasoning refinement through ex-
arXiv:2607.10990v1 [cs.CV] 13 Jul 2026




                                         plicit intermediate states. This tree-structured decomposition naturally supports adaptive tool routing, wherein
                                         domain-specific modules are selectively activated and their outputs incorporated at each reasoning node to pro-
                                         duce contextually grounded predictions. On SoccerBench, TreeSoc achieves state-of-the-art performance, with
                                         accuracies of 85.2%, 87.4%, and 82.2% on TextQA, ImageQA, and VideoQA, respectively. Additionally, TreeSoc
                                         further demonstrates strong cross-domain generalization, attaining 74.16% accuracy on NExT-QA. These results
                                         establish structured, tool-augmented tree reasoning as an effective paradigm for robust video understanding.
                                         Code is available at: https://github.com/thanhnhan29/TreeSoc.
                                         Keywords: Video Question Answering, Soccer Video Understanding, Tree-Search Reasoning, Multimodal Large
                                         Language Models (MLLMs), Multi-Agent Systems

                                                                                     1. INTRODUCTION
                                         Visual Question Answering (VQA) has emerged as an important paradigm for extracting semantic and contextual
                                         information from visual data, particularly in dynamic video environments [1]. In the sports domain, especially
                                         soccer, VQA supports a wide range of specialized analytical tasks, including foul recognition, player tracking,
                                         tactical interpretation, and commentary generation [2, 3, 4]. Beyond answering factual questions, high-level
                                         soccer VQA requires models to reason over complex spatio-temporal events, such as tactical buildups, player
                                         interactions, and the causal factors underlying refereeing decisions [3]. These characteristics make soccer video
                                         understanding a challenging yet valuable foundation for studying domain-specific visual reasoning.
                                             Despite significant progress in video understanding and sport analysis, existing vision-language models
                                         (VLMs) still face notable limitations when applied to complex sports VQA tasks. In particular, most current
                                         models rely on single-pass inference and implicit visual-textual alignment, which limits their capacity to construct
                                         explicit reasoning trajectories, coordinate specialized perception tools, and revise intermediate decisions [5, 6].
                                         These limitations are particularly critical in soccer videos, where relevant evidence is often distributed across
                                         multiple video frames, grounded in domain-specific concepts, and dependent on external knowledge sources or
                                         specialized analytical modules [7, 8]. Therefore, early visual misinterpretations may propagate directly to the
                                         final answer when the reasoning process lacks structured verification and adaptive replanning mechanisms [9].
                                             In this paper, we propose TreeSoc, a structured reasoning framework for visual question answering over soccer
                                         videos. Rather than treating VQA as a single-pass prediction problem, TreeSoc reformulates it as a multi-step
                                         state-space search over a hierarchical reasoning tree [10]. The framework employs a Multimodal Large Language
                                         Model (MLLM) as a central coordinator to recursively decompose complex questions into manageable subtasks.
                                         For each subtask, the coordinator adaptively selects and invokes domain-expert modules, including YOLO26 [11],
                                         PRTREID [12], and UniSoccer [4], or retrieves relevant information from external databases [2, 13]. Through

a dynamic depth-first search (DFS), TreeSoc updates its execution queue based on intermediate observations,
enabling adaptive replanning and reducing the impact of error propagation during multi-step reasoning.
   The main contributions of this paper are summarized as follows. First, we introduce a tree-structured
reasoning formulation for soccer VQA that explicitly decomposes complex questions into hierarchical subtasks.
Second, we design an LLM-driven coordination mechanism that dynamically routes subtasks to specialized
perception tools and external knowledge sources. Third, we incorporate adaptive replanning through DFS-
based execution, allowing the system to revise its reasoning path according to intermediate results. Finally,
we demonstrate the effectiveness of TreeSoc on both domain-specific and general video QA benchmarks. On
SoccerBench [2], TreeSoc achieves 85.2% on TextQA, 87.4% on ImageQA, and 82.2% on VideoQA. Moreover, it
shows strong zero-shot generalization on the in-the-wild NExT-QA dataset [14], reaching 74.16% accuracy.

                                           2. RELATED WORK
Vision-Language Models for Sports Video Understanding Recent advances in sports video understand-
ing have positioned it as a challenging domain that requires substantial domain-specific knowledge for tasks such
as foul recognition [3, 15], player tracking [16, 17], and commentary generation [4, 13]. Traditionally, these
tasks have been addressed using bespoke models optimized for individual objectives. With the emergence of
VLMs [2,4,12], however, research has increasingly shifted toward more unified and holistic formulations of sports
video understanding. Nevertheless, existing VLMs remain limited in their ability to coordinate multiple ana-
lytical capabilities in dynamic environments such as soccer. This limitation is particularly evident in high-level
VQA scenarios, where models must analyze tactical buildups, infer causal game events, and reason over complex
spatio-temporal relations. Current VLMs largely rely on implicit visual-textual alignment and therefore lack
explicit reasoning mechanisms for adaptively integrating diverse analytical skills.
Soccer Video Understanding Soccer video understanding has transitioned from primitive event detection to
fine-grained spatio-temporal game state reconstruction. Early methodologies primarily focused on isolated tasks
such as shot boundary detection or macro-event spotting. However, the introduction of comprehensive datasets
like SoccerNet [17] has catalyzed a paradigm shift toward detailed athlete tracking, team affiliation clustering,
and complex, dense video captioning. Recent specialized architectures, such as UniSoccer [4], attempt to establish
universal foundation models for soccer by learning broad semantic representations directly from match broadcasts.
Concurrently, automated decision-making frameworks such as VARS [15] and X-VARS [3] have introduced multi-
view explainability into refereeing and foul-severity recognition. To systematically evaluate these multi-faceted
analytical capabilities, the SoccerBench [2] benchmark was introduced, establishing a rigorous multi-task public
test that evaluates models across diverse modalities, including TextQA, ImageQA, and VideoQA. Despite these
advancements, existing approaches either rely on rigid, non-adaptive pipelines or expect monolithic models to
zero-shot complex tactical queries, highlighting a critical gap in dynamic, multi-step reasoning.

                                    3. PROBLEM FORMULATION
Given a video V and a natural language query q0 , the objective of specialized sports video question answering
is to derive the optimal global solution A. We define the contextual state at execution step t as St , initialized
as S0 = {V, q0 }. Instead of formulating this mapping as a conventional single-pass end-to-end prediction task,
we model the problem as a multi-step state-space search over a hierarchical reasoning tree T = (VT , ET ). Let
Dmax and Wmax denote the maximum allowable search depth and branching width of T , respectively. For
any arbitrary sub-task query qn ∈ VT located at depth dn , its mathematical execution policy E(qn , dn , St ) is
conditionally formulated based on an atomic termination constraint cn , which is formally defined in Eqn. (1).
                                                       (
                                                           Solve(qn , St ), if cn
                                  E(qn , dn , St ) =                                                           (1)
                                                           ALLM (Rn ),      otherwise.
where cn = IsSimple(qn , St ) ∨ (dn = Dmax ), and Solve(qn , St ) represents a direct deterministic execution map-
ping to a specific domain-expert perception module or a local database. In cases where cn = False, the sub-task

                                                                               (0)
space expands dynamically into a sequential execution queue Qn = [qn,1 , . . . , qn,k ], where k ≤ Wmax . The ob-
jective of this formulation is to recursively resolve the set of intermediate sub-task outputs Rn = {rn,1 , . . . , rn,m }
to enable the target aggregation function ALLM (Rn ) to compute the final validated state response A.
    We consider a diverse set of query types following the SoccerBench taxonomy [2] and the additional tasks
in the current evaluation protocol. They are organized into three multimodal clusters. Text-Based Knowledge
and Match Queries cover non-visual factual reasoning, including background knowledge about players, teams,
referees, and venues (Q1), as well as match-specific information such as lineups, coaches, goals, and cards from
major European leagues between 2014 and 2024 (Q2). Static Image Perception Tasks focus on extracting evidence
from individual broadcast frames, including camera status, visual knowledge, jersey numbers, scoreboards, timers,
and constrained player counting (Q3-Q7). Dynamic Video Analysis Tasks require spatio-temporal reasoning over
clips, covering camera transitions, replay grounding, action classification, commentary-related tasks, jersey color
reasoning, and multi-view foul recognition with type and severity estimation (Q8-Q14).

                                          4. THE PROPOSED APPROACH
As shown in Figure 1, TreeSoc reformulates special-




                                                                                                                  AGGREGATION
ized sports visual question answering from a conven-




                                                                                                                   LLM-based
                                                                                                                Final Answer
tional single-pass prediction into a multi-step state-
space search over a hierarchical reasoning tree. Section
                                                                                        Reasoning Graph         Adaptive Tool Routing
4.1 details the core of TreeSoc, where a Large Lan-                                                               Vision & Perception tools
                                                                          Dynamic DFS-Based Reasoning Agent
guage Model operates as a dynamic depth-first search                                                              Vision & Perception tools

(DFS) agent that recursively decomposes complex, Self-Correcting
                                                            Feedback Loop    Query          DFS Planner
                                                                                                        Context     SocceWiki
                                                                          Decomposition                 Memory      SoccerReplay1988
non-trivial input queries into a structured subtask tree                                                            SoccerNet-Caption

. Subsequently, Section 4.2 outlines the query-specific
                                                           Figure 1: Overview of TreeSoc. TreeSoc decomposes an
strategies and tool synergy, explaining how the central
                                                           input query into a DFS-based subtask tree and adap-
agent adaptively routes and triggers domain-specific
                                                           tively invokes domain-specific tools or retrieval sources
perception tools (such as YOLO26[11] and UniSoc-
                                                           to update the reasoning context.
cer[4]) or queries external retrieval databases (like Soc-
cerWiki[2] and SR-1988[4]) via explicit tool calls. By continuously utilizing these intermediate results to dy-
namically update the context, TreeSoc establishes a self-correcting feedback loop that coordinates multifaceted
analytical skills and mitigates error propagation before aggregating the response.

4.1 Dynamic DFS-based Reasoning Agent
The core of TreeSoc is a recursive depth-first reasoning agent that decomposes complex queries, invokes special-
ized tools, and updates its plan based on intermediate evidence. Unlike static pipelines with predefined execution
orders, TreeSoc incrementally constructs a query-specific reasoning tree, which is well-suited for soccer under-
standing, where later steps often depend on earlier visual, temporal, or knowledge-based observations. Given an
input x and an initial query q0 , TreeSoc builds a reasoning tree Gx = (Vx , Ex ), where each node is a sub-query
and each directed edge represents a dependency. The root corresponds to q0 intermediate nodes, which require
further decomposition, and leaf nodes are atomic operations resolved by a tool call or direct inference. The
search is bounded by Dmax and branching width Wmax . Alg. 1 summarizes the recursive inference process.

Node planning and termination. At each node n, the coordinator invokes Think to determine whether
the current text query can be answered directly or should be decomposed into an ordered subtask queue Qn =
[qn,1 , qn,2 , . . . , qn,k ], k ≤ Wmax . In particular, this ordering captures dependencies among the sub-tasks. For
example, a player-related knowledge query may first require action localization, followed by player identification
and an external database lookup. If the coordinator selects the Direct mode, produces no valid sub-tasks, or
reaches Dmax value, the node is resolved using direct inference without further expansion.

Recursive depth-first traversal. For each subtask qn,i , TreeSoc first determines whether it is a leaf node.
Leaf nodes are atomic operations that can be resolved by a specialized tool or direct inference. In particular,
non-leaf reasoning nodes instead construct a child context Ci and recursively invoke DFS-Reason at depth
d + 1. Then, the recursive call is completed before the agent continues with qn,i+1 . Consequently, TreeSoc

Algorithm 1 Core DFS-Based Reasoning
Require: Context ctx, evidence state S, tool bank T , depth d
Ensure: Response r
 1: procedure DFS-Reason(ctx, S, d)
 2:    if d ≥ Dmax then return Direct-Answer(ctx, S)
 3:    (m, Q) ← Think(ctx, d)                                                   ▷ Decision and initial subtask queue
 4:    if m = Direct or Q = ∅ then return Direct-Answer(ctx, S)
 5:    while Q ̸= ∅ do
 6:       qi ← Pop(Q)
               (                                                                                 ▷ Get next subtask
                 Execute-Task(qi , ctx, S, T ), Is-Leaf-Task(qi )
 7:       ri ←                                                                                ▷ Recursive reasoning
                 DFS-Reason(qi , S, d + 1),     otherwise
 8:       S ← S ∪ {(qi , ri )}
 9:       a ← Reflect(qi , ri , S)                                                              ▷ Evaluate progress
10:       if a = Stop then break
11:       Q ← Update-Queue(Q, a)                                                    ▷ Insert, Modify, Skip, or Rerun
12:    end while
13:    return Synthesize(ctx, S)
14: end procedure


fully explores the current reasoning branch before returning to the remaining sibling subtasks, which yields a
depth-first traversal of the dynamically constructed tree. This recursive execution more accurately reflects the
implemented inference procedure than a breadth-first expansion or a globally predefined plan.

Tool execution and evidence accumulation. For an atomic sub-task, the coordinator selects a suitable
tool from the tool bank T = {τk }K k=1 through a routing function conditioned on the subtask and the accumulated
evidence. In particular, the selected tool may correspond to a visual perception model, temporal analysis module,
domain-specific recognizer, or external retrieval system. In addition, its output is appended to the evidence state
St+1 = St ∪ {(qn,i , rn,i )}. When a subtask depends on an earlier result, Resolve-Dependencies replaces its
unresolved references with the corresponding evidence in the state St of the current t. As a result, this allows
later operations to use concrete outputs, such as a recognized player identity, localized temporal segment, or
retrieved match record, instead of relying on assumptions made during the initial decomposition.

Reflection, replanning, and synthesis. After each subtask
                                                             is resolved,
                                                                          TreeSoc
                                                                                   updates the remaining
                                                                                                 
                                                          (i+1)                 (i)
execution plan according to the newly collected evidence Qn , ai = ΦLLM Qn , qn,i , rn,i , St+1 , where
ai ∈ {Keep, Modify, Insert, Skip, Retry, Stop}. This reflection step allows the coordinator to revise, skip,
rerun, or terminate sub-tasks based on intermediate observations, so reliable evidence can simplify the remaining
plan while ambiguous evidence can trigger verification. When the sub-task queue is exhausted or Stop is selected,
the collected evidence is aggregated into the current node response, rn = ALLM (Cn , S). The response is returned
to the parent node as new evidence, and the same aggregation process at the root produces the multiple-choice
outputs constrained to the provided options and open-ended outputs following the required format.

4.2 Query-Specific Strategies and Tool Synergy
Visual Grounding and Player-centric Perception (Q4-Q7, Q9, Q10): To reduce alignment noise in
standard vision-language models, TreeSoc uses specialized perception modules for visual grounding, temporal
localization, and player-centric reasoning. For image- and video-based queries, the agent invokes task-specific
tools such as face recognition for player identification (Q4), jersey-region extraction from sparsely sampled
frames for number recognition (Q5), OCR over scoreboard regions for score and time QA (Q6), replay retrieval
through spatio-temporal similarity matching (Q9), and UniSoccer [4] for action classification (Q10). For player
counting and identification (Q7), TreeSoc further decomposes the task into detection, re-identification, team
clustering, and tactical assignment. Specifically, YOLO26 first extracts candidate player boxes, which are filtered
by confidence and passed to a re-identification model to obtain player embeddings. These embeddings are
clustered to infer team affiliation, while a tactical mapping function uses pitch geometry and spatial distribution

Table 1: Quantitative comparison (%) on SoccerBench test set against APIs and open-source baselines reported
from the official leaderboard. TreeSoc achieves the best overall performance across TextQA, ImageQA, and
VideoQA categories. Best results in bold and second-best results are underlined; ”–” is unreported results.
                             TextQA                      ImageQA                                     VideoQA                           Overall
Model
                             Q1   Q2       Q3     Q4       Q5    Q6        Q7    Q8    Q9     Q10      Q11 Q12      Q13    Q14    Text Image Video
                                                                   Commercial APIs
Claude 3.7 Sonnet            58.1   58.2   51.3   32.0     63.3     63.9   -    39.8   26.8   48.3    49.3   38.6   43.9   45.5   58.1   47.1   43.4
Gemini 2.0 Flash             61.9   52.2   63.2   41.0     88.5     67.3   -    59.0   46.0   56.1    62.7   42.8   52.4   55.0   57.6   56.5   54.0
GPT-4o                       64.0   58.5   76.7   46.0     89.6     70.6   -    61.3   40.0   66.4    70.0   43.7   49.9   59.7   61.6   62.3   57.5
                                                                  Open-Source Models
DeepSeek-v3                  56.0   49.5    -      -        -        -     -     -      -      -       -      -      -      -     53.1    -      -
DeepSeek-R1                  68.3   51.1    -      -        -        -     -     -      -      -       -      -      -      -     60.6    -      -
Qwen2.5-VL (7B)              35.6   53.5   58.5   35.8     82.0     66.0   -    56.8   31.6   52.2    51.6   35.0   46.9   50.7   43.6   52.4   46.8
Qwen2.5-VL (72B)             49.4   37.7   66.5   45.9     87.0     67.5   -    67.5   19.5   58.8    58.5   51.0   49.0   58.7   44.2   59.3   53.2
LLaVA-onevision (7B)         37.4   42.5   47.6   32.3     84.5     62.8   -    38.2   23.0   24.5    26.8   35.5   29.1   49.3   39.6   48.1   30.3
VideoLLaMA3 (7B)              -      -     54.3   41.9     78.6     66.3   -    49.5   23.3   39.6    43.6   35.0   46.3   43.0    -     50.4   40.4
LLaVA-Video (7B)              -      -     59.3   39.6     38.0     61.0   -    50.9   26.3   41.2    49.8   41.8   48.4   59.3    -     54.1   45.0
VideoChat-Flash-Qwen2 (7B)    -      -      -      -        -        -     -    51.8   21.9   40.5    48.7   54.8   42.2   48.3    -      -     45.0
SoccerAgent (MCQ)            95.9 71.4 73.4 69.2 85.7 75.8   -   51.1 35.7 85.0 72.9 49.0 46.0 55.5 85.0                                 73.3   60.9
TreeSoc (Ours)               88.0 78.0 90.0 90.0 100.0 87.0 76.0 90.0 70.0 84.0 100.0 90.0 54.0 67.0 85.2                                87.4   82.2



to assign attacking and defending roles. The resulting identities, timestamps, action labels, and team-level
assignments are injected into the reasoning context as compact semantic evidence for downstream reasoning.

Retrieval-Augmented Reasoning (Q11, Q12, Q13): To resolve language-grounded queries and mitigate
the severe logical hallucinations common in unconstrained video-to-text generation, we formalize a Retrieval-
Augmented Generation (RAG) framework. Given a target natural language query qn , a structured suite of seman-
tic retrieval operators K = {MatchSearch, EntitySearch} is invoked to query external domain-specific
                                                                                             S        knowledge
bases Dext = {DReplay , DCaption }, fetching the top-k relevant factual contexts Rctx = Top-k k∈K k(qn | Dext ) .
The retrieved text blocks, encompassing fine-grained match statistics such as team formations, precise lineups,
and referee data, are dynamically appended to the current reasoning state via a set union operator, establish-
ing an updated context formulation St+1 = St ∪ Rctx . Therefore, this context accumulation explicitly grounds
the coordinator LLM’s deductive trajectory. It is worth noting that for Jersey Color Relevant QA (Q13 ) , our
preliminary empirical analysis revealed substantial label noise within the public test bed annotations.

Foul and Camera Understanding (Q3, Q8, Q14): For fine-grained foul recognition and camera-related
tasks, TreeSoc relies on specialized perception modules to produce compact semantic evidence for the reasoning
agent. For Q14, a multi-view spatial-temporal model estimates foul categories and severity levels, which are
aggregated across views using voting or mode-based consensus before being injected into the context memory.
For Q3 and Q8, a camera classifier predicts broadcast camera status from frame-level visual features, while
shot-level segmentation allows the model to track camera transitions. These structured labels provide high-level
visual evidence, enabling the coordinator to reason over foul severity, camera status, and viewpoint changes.

                                                5. EXPERIMENT RESULTS
5.1 Experimental Setup
Implementation Details. We employ Qwen3.5-9B as the core LLM, deployed via the vLLM [18] engine to
ensure high-throughput inference. Auxiliary perception modules are integrated as callable tools. Specifically, we
utilize a domain-finetuned YOLO26 [11] object detector configured with a confidence threshold of 0.3, alongside
PRTReID [12] for player re-identification. Furthermore, we incorporate a dedicated face recognition module,
which is setup on an aggregated image dataset curated from SoccerWiki [2] and UniSoccer [4] to enhance
domain-specific accuracy. The generation parameters are configured as follows: temperature 0.7, Top-p 0.8,
Top-k 20, presence penalty 1.5, and repetition penalty 1.0. For reproducibility, the random seed is fixed to 0.

Datasets and Metrics. We evaluate TreeSoc on SoccerBench [2] and NExT-QA [14]. SoccerBench contains
500 public test samples for domain-specific multi-task soccer understanding, while NExT-QA includes 8,564
samples for evaluating temporal localization and causal reasoning in in-the-wild videos. For SoccerBench [2], we
use accuracy as the primary metric and report results across both individual subtasks and three modality-specific
groups: TextQA, ImageQA, and VideoQA. For NExT-QA [14], we evaluate on the official test set using overall
accuracy and further report performance across causal, descriptive, and temporal reasoning categories.

5.2 Experimental Discussion
Results on SoccerBench. Table 1 reports the re-                              Ours                                             74.16%
sults on the SoccerBench [2] public test. TreeSoc               SeViLA (4 frames)                                            73.80%
                                                                  TS-LLaVA (34B)                                             73.60%
achieves strong performance across modalities, ob-             VideoAgent (GPT-4)                                       71.30%
taining 85.2% text accuracy, 87.4% image accuracy,           IG-VLM (LLaVA v1.6)                                       70.90%
                                                              MoReVQA (PaLM-2)                                     69.20%
and 82.2% video accuracy. It also shows clear ad-               TraveLER (GPT-4)                                 68.20%
vantages over open-source multimodal models, includ-                LLoVi (GPT-4)                              67.70%
                                                              LongVA (32 frames)                              67.10%
ing Qwen2.5-VL (72B) and LLAVA-Video [19] (7B). SlowFast-LLaVA              (34B)                       64.20%
Notably, on commentary generation (Q11), TreeSoc                      VideoChat2                   61.70%
                                                               ViperGPT (GPT-3.5)              60.00%
reaches 100.0%, substantially outperforming Qwen2.5-               Qwen2.5-VL-3B        57.10%
VL (72B), which achieves 58.5%, suggesting that co-
                                                                                  50 55      60         65         70         75
ordinating specialized perception tools through struc-                                           Accuracy (%)
tured tree search can be more effective than relying              Figure 2: Evaluation on the NExT-QA dataset.
solely on larger multimodal backbones. More impor-
tantly, TreeSoc improves upon SoccerAgent [2], a soccer-specific agentic baseline. Unlike SoccerAgent, which
relies on relatively fixed tool-calling or multi-agent prompting, TreeSoc formulates reasoning as a dynamic task-
decomposition tree T = (V, E), allowing the agent to update its remaining subtask queue as new intermediate
evidence St+1 is obtained. This adaptive mechanism helps reduce error propagation and leads to better visual-
temporal reasoning, as shown by the perfect score on Q5 compared with 85.7% for SoccerAgent, and stronger
fine-grained foul recognition on Q14, where TreeSoc achieves 67.0% versus 55.5%. As a result, these results
demonstrate the effectiveness of dynamic tree-structured reasoning for soccer video understanding.
Results on in-the-wild Videos. To evaluate the robustness and generalization of our approach beyond
soccer-specific settings, we further test it on the official NExT-QA [14] test set, a widely used benchmark for
temporal understanding and causal reasoning in unconstrained real-world videos. Compared with SoccerBench,
NExT-QA covers more diverse everyday activities, objects, and interactions, making it suitable for assessing cross-
domain transfer. As shown in Figure 2, TreeSoc achieves an overall accuracy of 74.16%, slightly outperforming
SeViLA at 73.80%, and surpassing TS-LLaVA [20], VideoAgent [21], and MoReVQA [22] by 0.56, 2.86, and 4.96
percentage points, respectively. These results suggest that TreeSoc’s effectiveness is not solely tied to soccer-
specific tools or knowledge; rather, its dynamic task decomposition, intermediate context accumulation, and
adaptive reasoning strategy can transfer to broader video question answering tasks involving causal, temporal,
and descriptive reasoning. The consistent performance across SoccerBench [2] and NExT-QA [14] highlights the
potential of tree-structured, tool-augmented reasoning for general video understanding.
Fine-grained Reasoning Analysis. To investigate the individual contributions of our dynamic tree-structured
reasoning, we conduct an ablation analysis on the NExT-QA [14] test set, in which TreeSoc achieves a robust
Average accuracy of 74.16%. As summarized in Table 2, in causal reasoning, TreeSoc scores 75.64% on How and
73.49% on Why tasks. While monolithic models struggle to link non-adjacent factors in long videos, TreeSoc
                                                                                                (0)
isolates causal conditions by decomposing queries into a hierarchical sub-task queue Qn , where sequential con-
text accumulation (St+1 = St ∪ {rn,i }) provides solid anchors that prevent logical hallucinations. For Descriptive
Reasoning, our proposed approach achieves 67.70% on Count, an exceptional peak of 90.87% on Location, and
81.97% on Other. Finally, TreeSoc scores 74.29% on Present and 67.27% on Prev&Next tasks.
Qualitative Results. Figure 3a presents representative successful examples across soccer understanding tasks,
showing TreeSoc’s ability to handle diverse reasoning requirements, including visual-knowledge reasoning and
commentary selection. These cases require temporal modeling, visual grounding, and external knowledge integra-
tion: the model grounds the relevant player/action before retrieving structured information for knowledge-based
answers, while in commentary selection, it identifies the referee’s booking action and matches it with the most

Table 2: Detailed performance (%) breakdown of our proposed approach, TreeSoc, across different question
categories on the NExT-QA test set, including causal, descriptive, and temporal reasoning tasks.
                                                  Causal                                              Descriptive                                                Temporal
             Method                                                                                                                                                                                          Avg.
                                          How                  Why                 Count                Location             Other                 Present                 Prev&Next

             TreeSoc                    75.64                73.49                 67.70                   90.87             81.97                  74.29                        67.27                       74.16




 When did the defensive midfielder wearing the armband who failed to complete the through ball in                   Please label the football event in this video with a category.
 this video extend his contract with Wolfsburg until 2012?                                                         (O1): goal, (O2): lead to corner, (O3): substitution, (O4): saved by goal-keeper (ours)

 (O1): 15 March 2010, (O2): 29 April 2010, (O3): 12 May 2010, (O4): 20 June 2010




  Write a matching commentary text for this football video.                                                         Which club did the midfielder who delivered the beautiful cross into the penalty area in this video
(O1): [TEAM] hold the ball and display nice passing from player to player.                                          score their first UEFA Champions League goal for?
(O2): [PLAYER] Soares ([TEAM]) sends a cross into the box, but [PLAYER] comes off his line to gather the ball.     (O1): Chelsea, (O2): Wolfsburg (ours), (O3): Genk, (O4): Manchester City
(O3): Is that a yellow card in the referee's hand? It is! [PLAYER] ([TEAM]) gets booked.
(O4): [TEAM] seem to be finding their feet as they enjoy some possession. They are waiting for the right moment
to create new attacking opportunities.

    (a) Representative successful predictions by TreeSoc.                                                                        (b) Representative failure cases of TreeSoc.
Figure 3: Qualitative analysis of TreeSoc on soccer video understanding tasks. The examples illustrate both
successful predictions and failure cases across diverse reasoning scenarios. Best view in color and zoom in.


semantically consistent description. Figure 3b shows limitations, where TreeSoc may be distracted by visually
salient secondary actions, such as predicting a goalkeeper save instead of a substitution, or suffer from error
propagation when incorrect player grounding leads to wrong results and a plausible but incorrect prediction.

                                                                                            6. CONCLUSION
In this paper, we introduced TreeSoc, a dynamic tree-structured framework for specialized sports video question
answering. Instead of relying on monolithic single-pass prediction, TreeSoc uses a large language model as a
central coordinator to decompose complex queries into a hierarchical task tree T and navigate it through dynamic
depth-first search. This design enables context propagation, adaptive tool orchestration, and real-time replanning
via the transition function ΦLLM , helping reduce visual-temporal noise and error propagation. Experiments on
SoccerBench [2] show that TreeSoc achieves competitive performance across TextQA, ImageQA, and VideoQA
tasks, outperforming commercial APIs and domain-specific agentic baselines, while zero-shot results on NExT-
QA [14] further indicate its generalization potential. Nevertheless, TreeSoc still depends on the reliability of
its perception tools, retrieval modules, and intermediate reasoning steps, and its tree-search process introduces
additional computational overhead compared with single-pass VLM inference. Future work will focus on more
efficient search strategies, uncertainty-aware replanning, and broader adaptation to general video understanding.

                                                                                  ACKNOWLEDGMENTS
Trong-Thuan Nguyen was funded by the PhD Scholarship Programme of Vingroup Innovation Foundation
(VINIF), VinUniversity, code VINIF.2025.TS63. The authors would like to acknowledge Saigon AI Hub, jointly
established by VNG Group and Vietnam National University Ho Chi Minh City, for providing computing infras-
tructure, resources, and a collaborative research environment that supported this work.

                                               REFERENCES
 [1] Wu, Q., Teney, D., Wang, P., Shen, C., Dick, A., and Van Den Hengel, A., “Visual question answering: A
     survey of methods and datasets,” CVIU 163, 21–40 (2017).
 [2] Rao, J., Li, Z., Wu, H., Zhang, Y., Wang, Y., and Xie, W., “Multi-agent system for comprehensive soccer
     understanding,” in [ACM MM ], 3654–3663 (2025).
 [3] Held, J., Itani, H., Cioppa, A., Giancola, S., Ghanem, B., and Van Droogenbroeck, M., “X-vars: Introducing
     explainability in football refereeing with multi-modal large language models,” in [CVPR ], 3267–3279 (2024).
 [4] Rao, J., Wu, H., Jiang, H., Zhang, Y., Wang, Y., and Xie, W., “Towards universal soccer video understand-
     ing,” in [CVPR ], (2025).
 [5] Campbell, D., Rane, S., Giallanza, T., De Sabbata, N., Ghods, K., Joshi, A., Ku, A., Frankland, S. M.,
     Griffiths, T. L., Cohen, J. D., et al., “Understanding the limits of vision language models through the lens
     of the binding problem,” NeurIPS 37, 113436–113460 (2024).
 [6] Rahman, A., “A systematic review of vision language models: Comprehensive analysis of architectures,
     applications, datasets and challenges towards robust multimodal intelligence,” Array 30, 100739 (2026).
 [7] Jiang, T., Wang, H., Salekin, M. S., Atighehchian, P., and Zhang, S., “Domain adaptation of vlm for soccer
     video understanding,” in [CVPR ], 6111–6121 (2025).
 [8] Diba, A., Fayyaz, M., Sharma, V., Paluri, M., Gall, J., Stiefelhagen, R., and Van Gool, L., “Large scale
     holistic video understanding,” in [ECCV ], 593–610, Springer (2020).
 [9] Feng, Y., Chen, Z., Wu, H., Zhou, J., and Bosselut, A., “Tracking the limits of knowledge propagation:
     How LLMs fail at multi-step reasoning with conflicting knowledge,” in [EACL ], Demberg, V., Inui, K., and
     Marquez, L., eds., 5813–5847, Association for Computational Linguistics, Rabat, Morocco (Mar. 2026).
[10] Yin, S., Lei, T., and Liu, Y., “Toolvqa: A dataset for multi-step reasoning vqa with external tools,” in
     [ICCV ], 4424–4433 (2025).
[11] Sapkota, R., Cheppally, R. H., Sharda, A., and Karkee, M., “Yolo26: key architectural enhancements and
     performance benchmarking for real-time object detection,” arXiv preprint arXiv:2509.25164 (2025).
[12] Mansourian, A. M., Somers, V., De Vleeschouwer, C., and Kasaei, S., “Multi-task learning for joint re-
     identification, team affiliation, and role classification for sports visual tracking,” in [ACM MMSports ], 103–
     112 (2023).
[13] Mkhallati, H., Cioppa, A., Giancola, S., Ghanem, B., and Van Droogenbroeck, M., “Soccernet-caption:
     Dense video captioning for soccer broadcasts commentaries,” in [CVPR ], 5073–5084 (2023).
[14] Xiao, J., Shang, X., Yao, A., and Chua, T.-S., “Next-qa: Next phase of question-answering to explaining
     temporal actions,” in [CVPR ], 9777–9786 (June 2021).
[15] Held, J., Cioppa, A., Giancola, S., Hamdi, A., Ghanem, B., and Van Droogenbroeck, M., “Vars: Video
     assistant referee system for automated soccer decision making from multiple views,” in [CVPR ], 5086–5097
     (2023).
[16] Scott, A., Uchida, I., Kuroda, K., Kim, Y., and Fujii, K., “Soccertrack v2: A full-pitch multi-view soccer
     dataset for game state reconstruction,” arXiv preprint arXiv:2508.01802 (2025).
[17] Cioppa, A., Giancola, S., Deliege, A., Kang, L., Zhou, X., Cheng, Z., Ghanem, B., and Van Droogenbroeck,
     M., “Soccernet-tracking: Multiple object tracking dataset and benchmark in soccer videos,” in [CVPR ],
     3491–3502 (2022).
[18] Kwon, W., Li, Z., Zhuang, S., Sheng, Y., Zheng, L., Yu, C. H., Gonzalez, J., Zhang, H., and Stoica, I.,
     “Efficient memory management for large language model serving with pagedattention,” in [ACM SOSP ],
     611–626 (2023).
[19] Zhang, Y., Wu, J., Li, W., Li, B., Ma, Z., Liu, Z., and Li, C., “Llava-video: Video instruction tuning with
     synthetic data,” arXiv preprint arXiv:2410.02713 (2024).
[20] Qu, T., Li, M., Tuytelaars, T., and Moens, M.-F., “Ts-llava: Constructing visual tokens through thumbnail-
     and-sampling for training-free video large language models,” arXiv preprint arXiv:2411.11066 (2024).
[21] Wang, X., Zhang, Y., Zohar, O., and Yeung-Levy, S., “Videoagent: Long-form video understanding with
     large language model as agent,” in [ECCV ], 58–76, Springer (2024).
[22] Min, J., Buch, S., Nagrani, A., Cho, M., and Schmid, C., “Morevqa: Exploring modular reasoning models
     for video question answering,” in [CVPR ], 13235–13245 (2024).
