<!-- source: library/preprints/arXiv/2026/2026 - SportsMM A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent - Zhang et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.16825 -->
<!-- authors: Shijie Zhang, Zongjian Wu, Tong Zhang, Lei Zhang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-14; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent

                                                     SportsMM: A Sports Multimodal Understanding Benchmark with
                                                               Controller-Augmented Reasoning Agent

                                                                    Shijie Zhang1,∗ , Zongjian Wu1,∗ , Tong Zhang1 , Lei Zhang1,†
                                                     1
                                                         School of Microelectronics and Communication Engineering, Chongqing University
                                                                                      Chongqing 400044, China
                                                                          {202512131128, zongjianwu, 20254654}@stu.cqu.edu.cn
arXiv:2612.16825v1 [cs.CV] 10 Dec 2026




                                                                                             leizhang@cqu.edu.cn



                                                                     Abstract                                   ① Counting                                                    ② REC
                                                                                                                How many red curling stones are inside the rings?              Locate the player currently serving.


                                         Vision-Language Models (VLMs) have achieved remark-                                                                   1


                                         able progress across a wide range of general-purpose tasks.                                                           2

                                         However, their performance degrades significantly when
                                                                                                                                                    3
                                         applied to specialized domains such as sports, where pro-
                                         fessional domain knowledge is essential. Although a few                Prediction：2                            Ground truth：3             Prediction            Ground truth
                                                                                                                                                          (a) Representative errors on SportsMM
                                         datasets have been recently introduced for sports scenarios,
                                                                                                                                         100.00
                                         they are limited by narrow task coverage and insufficient di-                                                                                                    Public benchmarks
                                                                                                                                                                                                          Ours (SportsMM)
                                                                                                                 Score of visual tasks




                                                                                                                                          80.00
                                         versity in sports categories. To address these limitations, we
                                                                                                                                          60.00
                                         introduce SportsMM, a comprehensive sports-scene multi-
                                         modal understanding benchmark encompassing six diverse                                           40.00

                                         tasks, along with a significantly broader range of sports                                        20.00

                                         categories. Furthermore, to mitigate the challenges faced                                         0.00
                                                                                                                                                  ① Counting
                                                                                                                                                    ① Count        ②②REC
                                                                                                                                                                     REC    ③③VQA
                                                                                                                                                                               VQA          ④④RES
                                                                                                                                                                                               RES       ⑤ Captioning
                                                                                                                                                                                                           ⑤ Caption
                                         by Multimodal Large Language Models (MLLMs) in sports
                                                                                                                                                           (b) Public benchmarks vs. SportsMM
                                         understanding, including the lack of domain-specific knowl-
                                         edge and the omission of critical visual cues, we propose
                                         Controller-Augmented Sports Reasoning Agent (CASRA),                 Figure 1. Multitask visual understanding challenges in SportsMM
                                                                                                              benchmark. (a) Representative prediction errors of Qwen3-VL-
                                         a self-aware sports reasoning agent. CASRA decomposes
                                                                                                              32B-Instruct on SportsMM, including miscounting objects and in-
                                         complex queries into structured sub-problems and inte-
                                                                                                              correct grounding for REC. (b) Model performance consistently
                                         grates external domain knowledge, enabling more accu-                drops on SportsMM compared with public benchmarks over dif-
                                         rate and context-aware sports understanding. Extensive ex-           ferent tasks, showing that sports scenarios present unique, harder
                                         periments on both proposed SportsMM and other public                 demands for visual understanding.
                                         benchmarks demonstrate that our approach substantially
                                         improves the multimodal understanding capabilities of ex-
                                         isting MLLMs in sports scenarios, paving the way towards             (VQA) [4, 18, 20, 21, 59], Referring Expression Compre-
                                         robust and generalizable sports multimodal intelligence.             hension (REC) [8, 13, 22, 36, 46, 58], Referring Expression
                                                                                                              Segmentation (RES) [11, 28, 41, 54, 57], Counting [2, 7,
                                                                                                              12, 31, 39], Region Captioning [14, 23, 44, 52, 60], Image
                                         1. Introduction                                                      Captioning [3, 26, 30, 40, 51], and other vision-language
                                                                                                              tasks, demonstrating strong capabilities in visual percep-
                                         Recent advances in Multimodal Large Language Models
                                                                                                              tion, semantic understanding, and cross-modal reasoning.
                                         (MLLMs) have led to remarkable progress in general vi-
                                                                                                              However, such general-purpose capabilities do not neces-
                                         sual understanding and vision-language interaction. By
                                                                                                              sarily translate into reliable understanding of specialized
                                         effectively integrating visual and linguistic information,
                                                                                                              domains, particularly sports scenarios, which often require
                                         MLLMs have been widely adopted across a broad range
                                                                                                              fine-grained visual perception and domain-specific knowl-
                                         of downstream tasks, including Visual Question Answering
                                                                                                              edge. As shown in Fig. 1, MLLMs exhibit a substantial per-
                                            ∗ Equal contributions. † Corresponding author.




                                                                                                          1
 Counting                                                                                                                  Visual Question Answering
 How many players are visible?          How many visible stones are red?                                                                                              what is the role of the   Which player has won more games?
                                                                                                                           Which player is                            person who tries to
                                                                           How many darts are on                                                                      hit or redirect the
                                                                                                                           currently serving?
                                                                           the board?                                                                                 pitched ball



 A: 3                                                               A: 2                                  A: 3             A: CHOU T.C.                               A: batter                                        A: ADRIANA DIAZ




 Referring Expression Comprehension                                                                                        Referring Expression Segmentation
 Locate the current striker.                                                                                                                                          Which pixels belong to    Generate a binary
                                                                                                   locate the player
                                                                                                                                                                      the referee?              mask for player
                                        Locate the                                                 representing
                                        player in                                                  China and return                                                                             POPOV.
                                        possession                                                 the bounding box
                                        of the ball
                                        and provide                                                                        Return the pixel-level mask for the dart
                                        the bbox.                                                                          nearest to the bullseye.




 Region Captioning                                                                                                         Image Captioning
 Player in white jersey with number 6   A baseball                         A male badminton                                One athlete is                             A table tennis
 leaps for a dunk, holding the          player in a white                  player in a red shirt                           delivering a                               player in a blue
 basketball above                       and red uniform                    and white shorts is                             curling stone                              uniform leans over
 the rim during a                       sprints away                       lunging forward                                 while the other                            the table, holding a
 basketball game.                       from home plate,                   near the net,                                   stands nearby                              red paddle and            A snooker referee in a black suit and
                                        helmet on, after                   preparing to return                             holding a                                  preparing to serve a      white gloves is adjusting the position of
                                        dropping the bat                   a shot during a                                 broom.                                     white ball.               the snooker ball.
                                                                           doubles match.




Figure 2. Tasks and examples in SportsMM. SportsMM covers six tasks, including Counting, Visual Question Answering (VQA), Referring
Expression Comprehension (REC), Referring Expression Segmentation (RES), Region Captioning, and Image Captioning. The figure
shows representative examples of each task.


formance drop on sports scenarios compared with existing                                                                     further supported by an external knowledge base containing
general-purpose public benchmarks across multiple tasks.                                                                     1,017 entries across 17 sports, which is accessed through
The qualitative examples further reveal their difficulties                                                                   retrieval-augmented generation (RAG) [25] when domain-
in accurately identifying and detecting sports-related tar-                                                                  specific knowledge is required. We conduct extensive
gets, highlighting a significant gap between general vision-                                                                 experiments on the self-developed SportsMM benchmark
language capabilities and fine-grained sports multimodal                                                                     and the public SportR benchmark across diverse MLLMs
understanding.                                                                                                               and agent baselines to evaluate the effectiveness of the
   Although a few datasets [16, 35] have been recently in-                                                                   proposed CASRA approach, respectively, and demonstrate
troduced for sports scenarios, they are limited by narrow                                                                    consistent improvements in multitask multimodal under-
task coverage and insufficient diversity in sports categories.                                                               standing performance and generalization capability over
To address this gap, we introduce SportsMM, a compre-                                                                        previous models.
hensive benchmark for sports multimodal understanding.                                                                          Our contributions are summarized as follows:
As illustrated in Fig. 2, SportsMM covers six complemen-                                                                     • A comprehensive sports multimodal understanding
tary tasks, including Visual Question Answering (VQA),                                                                         benchmark. We introduce SportsMM covering eight
Referring Expression Comprehension (REC), Referring Ex-                                                                        sports and six complementary tasks. It provides a unified
pression Segmentation (RES), Counting, Region Caption-                                                                         testbed for systematically evaluating MLLMs in diverse
ing, and Image Captioning. By integrating diverse task                                                                         sports scenarios.
types across multiple sports, SportsMM provides a uni-                                                                       • A controller-augmented sports reasoning agent. We
fied testbed for systematically evaluating the visual percep-                                                                  present CASRA, a training-free agent that dynamically
tion, semantic understanding, and reasoning capabilities of                                                                    assembles reasoning modules conditioned on queries and
MLLMs in sports scenarios.                                                                                                     accumulated evidence, and further incorporates RAG to
   Furthermore, to address the challenges of MLLMs in                                                                          inject sports knowledge.
sports understanding, we propose Controller-Augmented                                                                        • Extensive empirical evaluation. We evaluate diverse
Sports Reasoning Agent (CASRA), a training-free                                                                                MLLMs and agent baselines on SportsMM, demonstrat-
controller-augmented framework that coordinates visual                                                                         ing CASRA’s effectiveness across different MLLMs on
evidence and domain-specific reasoning through dynam-                                                                          sports understanding. Experiments on SportR dataset fur-
ically constructed modular reasoning chains. CASRA                                                                             ther validate its generalization beyond SportsMM.
comprises six specialized modules: Evidence, Relation,
State, Entity, Rule, and Target, responsible for visual
observation, spatial interaction, game-state interpretation,
entity association, sport-specific rule application, and
answer generation, respectively. The reasoning process is


                                                                                                                       2
  (a) Image-Level Query Generation                     (b) Region-Level Query Generation                              (c) Query-Guided Annotation Generation

                                                                                   REC / RES Query ：                                                                       (d) Annotation Review
                                                                                   The female referee in                                             Region Caption:
                                                                                   black at the far end of the                                       A referee in a
                                                                                   table.                                                            black jacket and            Qwen Revise
                                                                                                                                                     dark shirt stands
                                                                                                                                                                           1
                                                                                                      Web                                            at the far end of
                                                                                     Qwen                                                            the snooker table,
                                                                                                      Search                                         watching a player

           Web
                                                                                                                                   +                 lean over the green
                                                                                                                                                     cloth to prepare a           Human Review
                          Qwen                     [Object1]: Snooker Player                                          REC / RES Query: The female                          2
           Search                                                                                                                                    shot.
                                                   [BBox1]: [718, 251, 867, 366]                                      referee in black at the far
                                                                                                                      end of the table.              VQA Answer:
                                                   [Object2]: Referee
   Image Caption: A player aims over the snooker   [BBox2]: [541, 147, 634, 355]                                      VQA Query: What are Zhao       Zhao Xintong: 27.
   table beside a referee. The scoreboard shows                                                                       Xintong’s and Ding Junhui’s    Ding Junhui: 11.
                                                   [Object3]: Red Ball (Left)
   Zhao Xintong, Ding Junhui and their scores.
                                                   [BBox3]: [441, 451, 485, 495]
                                                                                                                      current frame scores on the
                                                                                                                                                     Count Answer:         3      Annotations
   VQA Query: What are Zhao Xintong’s and Ding                                                                        bottom scoreboard?
   Junhui’s current frame scores on the bottom     [Object4]: Red Ball (Center)                                                                      8
   scoreboard?                                     [BBox4]: [556, 426, 593, 464]                                      Count Query: How many red
   Count Query: How many red balls are clearly
                                                                                              SAM 3                   balls are clearly visible on
                                                                                                                      the green table?
   visible on the green table?                                                                                                                               Qwen



Figure 3. SportsMM annotation pipeline. Qwen3.8 generates queries and annotations guided by spatial relations, sports rules, and visible
match states, supported by web search and SAM 3. Model self-checking and human correction refine annotations


2. Related work                                                                                                  set of image understanding tasks across various sports.
2.1. Sports Understanding                                                                                        2.3. Large Language and Multimodal Agents
Early work on sports understanding focused on tasks                                                              Agents have evolved from text-based problem-solving to-
such as soccer event spotting with CALF [9] and                                                                  wards multimodal understanding and domain-specific ap-
diving performance assessment with TSA [50]. Later                                                               plications. ReAct [56] integrates reasoning and action
work addressed automatic commentary generation with                                                              for tool-augmented problem-solving, while VisProg [19]
MatchTime [32], tactical prediction and recommenda-                                                              and ViperGPT [37] leverage executable programs to ad-
tion with TacticAI [42], and multi-task soccer under-                                                            dress compositional visual tasks. Subsequent frameworks,
standing with MatchVision [34]. Recent work such as                                                              including MM-REACT [55] and AutoGen [45], extend
SportR [49] examines how multimodal large language                                                               agent capabilities through multimodal expert integration
models (MLLMs) combine visual evidence with domain                                                               and multi-agent collaboration. VideoAgent [15] further
knowledge to answer sports questions. Despite these ad-                                                          introduces memory-based reasoning for long-video under-
vances, existing research remains fragmented across indi-                                                        standing. In sports understanding, SoccerAgent [33] com-
vidual tasks and sports disciplines, lacking a unified bench-                                                    bines domain knowledge, specialized tools, and collabora-
mark for comprehensive evaluation of multimodal sports                                                           tive task decomposition to answer soccer-related questions.
understanding and reasoning. To bridge this gap, we in-                                                          However, the ability of a unified agent framework to support
troduce SportsMM, a comprehensive benchmark spanning                                                             diverse image understanding tasks across multiple sports re-
multiple tasks and sports disciplines to evaluate the general-                                                   mains underexplored. To address this gap, we introduce
ization and reasoning capabilities of MLLMs across diverse                                                       Controller-Augmented Sports Reasoning Agent, enabling
sporting contexts.                                                                                               more accurate and context-aware sports understanding.
2.2. Sports Benchmarks                                                                                           3. Proposed Benchmark: SportsMM
Existing sports benchmarks evaluate a range of capabilities,
including event analysis, sports knowledge, and multimodal                                                       3.1. Dataset Construction
reasoning. SoccerNet [17] evaluates video event recogni-                                                         Query Construction. Guided by spatial relations, sports
tion and localization, while SportsMOT [10] benchmarks                                                           rules, and visible match states, and supported by
multi-object tracking across sports. SportQA [47] intro-                                                         web search, Qwen3.8 generates full-image captions and
duces text-based sports QA, SPORTU [48] evaluates video                                                          VQA/counting queries. For regions, it identifies object cate-
understanding, and FSBench [16] focuses on figure skating.                                                       gories to prompt SAM 3 [6] for candidate boxes and masks.
More recently, SoccerBench [33] evaluates soccer under-                                                          Qwen3.8 then uses these three dimensions to select an in-
standing, CultSportQA [35] assesses cultural and multilin-                                                       stance and generate its referring expression. The instance’s
gual sports knowledge, SportR [49] examines cross-sport                                                          box and mask provide REC and RES labels, respectively.
rule and tactical reasoning, and CourtSI [53] targets spa-                                                       Annotation and Review. Given the image and task query,
tial intelligence. However, existing benchmarks suffer from                                                      Qwen3.8 generates VQA answers, non-negative integer
limited task diversity and sports coverage. To address these                                                     counts and region captions, then checks their consistency
limitations, we introduce SportsMM, which unifies a rich                                                         with these inputs. All annotations are manually reviewed,


                                                                                                         3
Table 1. Comparison of SportsMM with existing sports benchmarks. We compare input modalities, sport coverage, supported tasks,
and understanding dimensions. SportsMM unifies six complementary image understanding tasks across multiple sports, covering three
understanding dimensions: spatial relations, sports rules, and game states.

                                                                                                                                                      Supported Tasks                    Understanding Dimensions
        Dataset                               Venue                                      Modality             Sport Types
                                                                                                                             VQA REC RES Counting Global Captioning Region Captioning   Spatial   Rule      State
        SportsMOT     ICCV’23        Video                                                                     Multi-sport    -    -     -        -              -            -           ✓         -         -
        SoccerNet    CVPRW’18        Video                                                                         1          -    -     -        -              -            -           -         -         ✓
        SportQA      NAACL’24         Text                                                                     Multi-sport    -    -     -        -              -            -           -         ✓         -
        SPORTU        ICLR’25    Video + Text                                                                  Multi-sport    ✓    -     -        -              -            -           ✓         ✓         ✓
        CultSportQA EMNLP’25     Image + Text                                                                  Multi-sport    ✓    -     -        ✓              -            -           -         ✓         -
        SoccerBench ACM MM’25 Image + Video + Text                                                                 1          ✓    -     -        ✓              -            -           ✓         ✓         ✓
        SportR        ICLR’26 Image + Video + Text                                                             Multi-sport    ✓    ✓     -        -              -            -           ✓         ✓         ✓
        FSBench       CVPR’25    Video + Text                                                                      1          ✓    -     -        -              ✓            -           -         ✓         ✓
        SportsMM                                -                                   Image + Text               Multi-sport    ✓    ✓     ✓        ✓              ✓            ✓           ✓         ✓         ✓




                         50                                                 1,600                                                                Query Vocabulary. Fig. 4 (c) shows vocabularies after
                                Ours (REC)
Percentage of bbox (%)




                                                                                                                                                 query deduplication and stopword removal under the same
                                                            Distinct query count




                         40     SportR (Q5)                                 1,200

                         30                                                                                                                      task setting used for query diversity analysis. SoccerBench
                                                                                   800
                         20                                                                                                                      ImageQA emphasizes player knowledge and match infor-
                                                                                   400
                         10
                                                                                                                                                 mation (i.e., player, club, goals, season, appearances).
                          0                                                         0
                                                                                         Ours SoccerBench SportR                                 SportR Image focuses on rules and tactics (i.e., infraction,
                              Small   Medium        Large                                      (ImageQA) (Image)
                  (a) Referring target size distribution (b) Number of distinct queries (c) Word cloud of expressions
                                                                                                                                                 foul, penalty), including offensive and defensive forma-
                                                                                                                                                 tions. SportsMM spans broader vocabulary covering sports
Figure 4. Dataset analysis. (a) Target size distribution for                                                                                     entities (i.e., player, ball), grounding and segmentation (i.e.,
SportsMM REC and SportR Q5 [49]; (b) Distinct query counts; (c)                                                                                  bbox, mask, segmentation), and match-state and spatial con-
Word cloud of SportsMM queries after removing duplicate queries                                                                                  cepts (i.e., score, current, closest). This breadth reflects
and stopwords.                                                                                                                                   its broader task coverage, combining sports semantics with
                                                                                                                                                 grounding, segmentation, counting, and spatial reasoning
                                                                                                                                                 for comprehensive sports multimodal understanding.
with errors corrected if possible and unreliable samples dis-
carded. Finally, the dataset retains accepted and corrected                                                                                      3.3. Comparison with Existing Datasets
annotations.
                                                                                                                                                 Table 1 compares sports benchmarks across modalities,
3.2. Dataset Analysis                                                                                                                            sport coverage, supported tasks, and understanding dimen-
                                                                                                                                                 sions. Among the compared benchmarks, SportsMM is the
SportsMM contains 10,101 task annotations across 9,109
                                                                                                                                                 only one that supports all six tasks within a unified multi-
images. We analyze the dataset in terms of target size dis-
                                                                                                                                                 sport image–text setting, while covering spatial, rule, and
tribution, query diversity, and query vocabulary in Fig. 4.
                                                                                                                                                 game-state understanding. Its task coverage spans VQA,
Target Size Distribution. We analyze target sizes based on
                                                                                                                                                 REC, RES, Counting, and Global and Region Captioning.
bounding-box areas (A) in the original images in Fig. 4 (a),
                                                                                                                                                 SportsMM also contains 9,109 images, approximately 1.90
following COCO-style thresholds [27]: small (A < 322 ),
                                                                                                                                                 times more than the latest SportR benchmark, offering a
medium (322 ≤ A < 962 ), and large (A ≥ 962 ). Small
                                                                                                                                                 larger evaluation pool.
and medium targets account for 32.55% of SportsMM REC,
substantially higher than 15.15% in SportR Q5 [49]. This
                                                                                                                                                 4. The Proposed Controller-Augmented Sports
greater proportion of smaller targets introduces additional
grounding challenges, requiring fine-grained visual percep-                                                                                          Reasoning Agent (CASRA)
tion and precise bounding-box prediction.                                                                                                        Sports understanding requires complex rule-aware reason-
Query Diversity. We compare the number of distinct                                                                                               ing [43], yet conventional CoT often lacks structured rea-
queries across SportsMM, SoccerBench ImageQA, and                                                                                                soning control, leading to costly supervision, entangled
SportR benchmarks in Fig. 4 (b), which contain 1,440,                                                                                            reasoning processes, and redundant inference. To ad-
1,065, and 7 distinct queries respectively. For SportsMM,                                                                                        dress these limitations, we introduce Controller-Augmented
the substantially larger query vocabulary demonstrates                                                                                           Sports Reasoning Agent (CASRA), which leverages a
greater linguistic diversity, exposing models to a wider                                                                                         frozen MLLM to adaptively compose and execute special-
range of instructions for understanding sports scenarios.                                                                                        ized reasoning modules, as illustrated in Fig. 5.


                                                                                                                                             4
         Reasoning History
        Evidence History (Round 1)                 State History (Round 2)                       Rule History (Round 3)                         Entity History (Round 4)                            Target History (Round 5)
    scoreboard text + triangle observed      scoreboard fields + striker interpreted                 Leader: Mark Allen                          Mark Allen ↔ Candidate 1                            Mark Allen · Candidate 1
                                                                                                                                                                                                    bbox: [605, 128, 1000, 875]

                                                                     Guide selection                          Provide context                                       Append current round result

          Question Input                                                                                    Step 2: Execute One Module by Step1
                                                     Step 1: Select Next                                                                                                                                           Output Result
                                                     ModuleQwen
                                                              by MLLM                            Execution Trace (execute one operator in one round)
    “Give the bounding box of                                                                    Round1:
                                                                                                 Evidence
    the player in the lead in the                                                                                 Evidence1: “Williams 0 2 (11) 1 9 Allen”
                                                                                                                  Evidence2: “Triangle beside Allen’s 9”                                                                        Candidate 1
          current game.”                                      Module
                                                             Controller              Selected
                                                                                     module
                                                                                                 Round2:       Player         Frame score   Frames            Striker            Knowledge
                                                                                                 State         Williams           0            2                No               K001/K004
                                                                                                               Allen              9            1      Yes (triangle indicator)
             Picture Input                                                                       Round3:          Current-frame score: Williams 0; Allen 9                       Knowledge
                                                                                                 Rule             Leader: Mark Allen                                             K008

                                                             Controller                          Round4:                  Candidate 1                    Candidate 2             Knowledge                         Candidate 1：
                                                                                                                          Mark Allen                     Mark Williams
                                                              Decision                           Entity
                                                                                                                          striker                        waiter
                                                                                                                                                                                 K004 / K007
                                                                                                                                                                                                                    Mark Allen
                                                                                                 Round5:                   Target: Mark Allen · Candidate 1                                                bbox: [605, 128, 1000, 875]
                                                                                                 Target                    bbox: [605, 128, 1000, 875]


                                                                              Invoke current round module                                                                         Knowledge return to current round module
  Modules & Resources                                                               Return current round module                                        Query for the unknown information

   Sport Perception & Reasoning Modules (Optional)                                   Supporting tools (Optional)                                 RAG
          Evidence                Relation                   State                                                                                   Knowledge Base (abridged)
          Raw
          observations
                                  Visual
                                  interactions
                                                             Semantic
                                                             interpretation
                                                                                                 SAM                          RAG                    K001:  Outer numbers: current-game points; inner numbers: frames won.
                                                                                                                                                     …
                                                                                                 Optional /                   Sports                 K004:  Scoreboard pointer → current striker.
          Entity                  Rule                       Target                              External                     knowledge              …
                                                                                                                                                     K007:     Cueing → striker; seated away → waiter; officiating → referee (roles, not names).
          Role-instance           Apply relevant             Resolve final
          binding                 rules                      output                                                                                  K008:     Higher current-game score → leader.
                                                                                                                                                     …
                          Shared MLLM backbone                                                  RAG supports and SAM use                             K100:     An effective concession cannot be withdrawn.




Figure 5. CASRA Architecture Overview. We use a dynamic controller to adaptively select specialized reasoning modules, incorporating
retrieved sports knowledge to progressively construct reasoning chains for sports understanding.


4.1. Formulation                                                                                                      inputs, reasoning operations, and output format to ensure
                                                                                                                      structured, task-specific outputs.
Given an image I, an instruction q, and a task type τ , the
CASRA agent produces a reasoning trajectory Γ and a task                                                              Evidence. Collects task-relevant text, numbers, object at-
prediction ŷ, formulated as                                                                                          tributes, and spatial positions from the image into an ex-
                                                                                                                      plicit evidence set.
                   (Γ, ŷ) = CASRA(I, q, τ ; M, K),                                                  (1)              Relation. Identifies spatial relationships and physical inter-
                                                                                                                      actions among task-relevant entities, including proximity,
where M is the reasoning module set, K is the sports                                                                  contact, overlap, and relative direction.
knowledge base, and Γ records the executed modules in or-                                                             State. Interprets visual evidence as game states, such as
der.                                                                                                                  mapping scoreboard entries to the corresponding players’
                                                                                                                      or teams’ scores.
4.2. Dynamic Controller                                                                                               Entity. Links a text-described entity to its image instance
To address the redundant reasoning during inference caused                                                            and represents the association with a bounding box.
by the lack of an explicit early-stopping mechanism in CoT,                                                           Rule. Applies task-relevant criteria to the reasoning history
we introduce a controller that uses the information accumu-                                                           to determine outcomes such as the match winner or whether
lated so far to select the next reasoning module or terminate                                                         a foul has occurred.
the reasoning process.                                                                                                Target. Returns a non-empty answer derived from the rea-
                                                                                                                      soning history. If no such answer is available, the shared
4.2.1. Composable Reasoning Modules                                                                                   MLLM answers directly from the original image and ques-
Reasoning chains in sports scenarios primarily involve six                                                            tion. For RES, call sam3 [6] to generate a mask.
dimensions, including visual evidence acquisition, relation
                                                                                                                      4.2.2. Reasoning History
analysis, game-state interpretation, entity association, rule
application, and final output generation. We therefore de-                                                            The history Ht−1 stores the reasoning results generated by
sign six corresponding modules that share a pretrained                                                                modules executed before step t. However, accumulating
MLLM. The following describes the six specialized mod-                                                                these results may introduce redundant information and in-
ules, each governed by dedicated instructions that define its                                                         crease the context burden. Therefore, we further compress


                                                                                                              5
the history as follows:                                             the current result zt as the final prediction ŷ and terminates
                                                                    the chain:
                  H̄t−1 = Compact(Ht−1 ).                (2)                    {︄
                                                                                  continue, Cθ (q, τ, H̄t ) ∈ M,
4.2.3. Next-Module Selection                                                                                                    (5)
                                                                                  ŷ = zt ,    Cθ (q, τ, H̄t ) = STOP.
The controller is implemented using the shared MLLM.
Given the question q, task type τ , and compressed reason-          4.3.2. Knowledge-Guided Execution
ing history H̄t−1 , it determines whether the accumulated           To supplement sports knowledge that may be missing from
information is sufficient to produce the requested output.          the pretrained MLLM, we construct an external knowledge
If further reasoning is needed, it selects the next reasoning       base K containing 1,017 entries across 17 sports. It cov-
module; otherwise, it selects the termination action STOP.          ers a broad range of sports knowledge, including scoring
This decision is expressed as                                       conventions, game-state interpretation, entity roles, playing
                              {︄                                    environments, equipment, and sport-specific rules.
                                 mt ,    continue,                      At time step t, when the selected module mt encounters
          Cθ (q, τ, H̄t−1 ) =                             (3)
                                 STOP, otherwise,                   information that it cannot interpret using the available con-
                                                                    text and the MLLM’s internal knowledge, it constructs re-
where θ denotes the fixed parameters of the MLLM and                trieval queries ut,j from unresolved information and current
mt ∈ M denotes the next module selected to obtain the               reasoning history. The results of these queries are combined
information still needed.                                           into the retrieved context used at the current step:
4.3. Modular Reasoning Chain Construction                                     Rt =
                                                                                    ⋃︂            [︁    (︁
                                                                                        TopKd∈K sim e(ut,j ), e(d) ,
                                                                                                                      )︁]︁
                                                                                                                              (6)
To enhance dimension-specific reasoning and facilitate the                          j
construction of structured reasoning chains in sports sce-
narios, we propose the Modular Reasoning Chain (MRC).               where j indexes the queries issued at step t, d denotes a
MRC adaptively composes modules from M into an input-               knowledge entry, e is a sentence encoder, and sim is cosine
specific reasoning chain, guided by the relevant domain             similarity. The operator TopK returns the highest-ranked
knowledge.                                                          knowledge entries for each query. The retrieved context Rt
                                                                    is supplied to Emt in Eq. 4 to support the module’s rea-
4.3.1. Zero-Shot Chain Construction                                 soning and generation of zt . If no external knowledge is
The reasoning chain is constructed one step at a time, start-       needed, Rt = ∅.
ing from an empty history H0 and trajectory Γ0 . At time
step t, the controller uses the question q, task type τ , and       5. Experiments
compressed history H̄t−1 to select a module or terminate
                                                                    We benchmark diverse MLLMs on SportsMM to assess
the process. When a module mt ∈ M is selected, it receives
                                                                    their capabilities and limitations, with results reported in
the accumulated history H̄t−1 together with the inputs re-
                                                                    Table 2. We evaluate CASRA across multiple MLLM back-
quired for its reasoning operation and produces a structured
                                                                    bones, with cross-backbone comparisons reported in Ta-
result zt . The result is appended to the history as Ht , and
                                                                    ble 3, agent comparisons and component ablations in Ta-
the executed module is recorded in the trajectory as Γt . For
                                                                    ble 4, and generalization results on SportR [49] in Table 5.
each step at which a module is selected, this process is ex-
pressed as                                                          5.1. Experimental Settings
             mt = Cθ (q, τ, H̄t−1 ),                                Sampling protocol. For each task, we draw a 10% subset
                              (mt )                                 of the data without replacement for each of three random
             zt    = Emt (q, xt       , H̄t−1 , Rt ),               seeds and report the mean results. All methods use the same
                                                         (4)
             Ht = Ht−1 ∥ [(mt , zt )],                              sampled subsets.
             Γt = Γt−1 ∥ [mt ].                                     Compared methods.         We evaluate 11 representative
                                                                    MLLMs to comprehensively benchmark their performance
Here, Emt denotes the execution procedure of the selected           and the effectiveness of the proposed CASRA. These
           (m )
module, xt t equals the image I when visual inspection              models encompass both closed-source and open-source
is required and ∅ otherwise, and Rt denotes the retrieved           MLLMs, including three closed-source models (Claude
knowledge used at that step, if any. The symbol ∥ denotes           Sonnet 4.6, GPT-5.6-luna, and GPT-5.4-mini) and eight
sequence concatenation. After each execution, the con-              open-source models (InternVL3-38B, LLaVA-NeXT-34B,
troller evaluates the updated history. If it selects another        Qwen2.5-VL-7B-Instruct, InternVL3-8B, Muse Glimmer-
module, the above process continues; otherwise, it returns          30B, Gemma4-31B, Qwen3.6-27B, and Qwen3-VL-32B).


                                                                6
         Table 2. Baseline performance comparison across different MLLMs on proposed SportsMM. Best results are in bold.

Model                     VQA Acc. REC Acc.@0.5 REC mIoU RES mIoU RES P@0.5 Counting Acc. Global Cap. Region Cap.                        Avg
Closed-source Models
Claude Sonnet 4.6            76.86            52.56           46.18           56.51       62.67       60.96        71.00       75.50    65.64
GPT-5.6-luna                 74.46            58.18           49.95           58.95       64.33       47.88        73.67       71.67    64.20
GPT-5.4-mini                 70.62            31.21           31.87           40.13       44.33       46.04        75.33       64.17    53.30
Open-source Models
InternVL3-38B [61]           70.62            38.45           35.56           32.31       30.67       53.22        76.00       71.33    55.88
LLaVA-NeXT-34B [29]          49.52            33.58           32.06           37.60       40.00       42.54        48.33       42.17    42.38
Qwen2.5-VL-7B-Instruct       63.43            55.31           48.54           53.47       57.67       44.75        70.83       64.50    58.28
InternVL3-8B [61]            61.03            30.59           31.07           31.79       34.00       44.20        71.33       68.33    49.22
Muse Glimmer-30B [1]         73.62            54.81           46.63           54.18       58.33       64.83        73.33       68.67    65.17
Gemma4-31B [38]              76.26            72.53           61.90           74.30       82.00       64.09        73.83       72.00    73.05
Qwen3.6-27B                  73.74            57.43           51.12           58.98       64.67       57.27        72.50       73.33    65.55
Qwen3-VL-32B [5]             70.98            61.05           55.95           61.91       67.67       51.57        72.00       70.50    64.70


 Table 3. Comparison of Baseline, Baseline+CoT, and ours (CASRA) across MLLM backbones on SportsMM. Best results are in bold.

Model               Method           VQA Acc. REC Acc.@0.5 REC mIoU RES mIoU RES P@0.5 Counting Acc. Global Cap. Region Cap.             Avg
                    Baseline          76.26           72.53           61.90       74.30      82.00       64.09       73.83      72.00   73.05
Gemma4-31B          Baseline+CoT      77.82           74.91           64.38       73.59      81.33       69.24       76.83      74.00   75.42
                    Ours              88.13           73.16           63.02       75.92      83.67       72.01       77.17      78.50   78.95
                 Baseline             73.62           54.81           46.63       54.18      58.33       64.83       73.33      68.67   65.17
Muse Glimmer-30B Baseline+CoT         76.38           51.31           43.79       48.69      53.00       57.09       74.50      72.17   63.58
                 Ours                 81.41           55.18           47.75       57.13      62.00       60.77       77.00      71.67   67.67
                    Baseline          73.74           57.43           51.12       58.98      64.67       57.27       72.50      73.33   65.55
Qwen3.6-27B         Baseline+CoT      74.94           68.41           60.08       67.49      74.00       58.93       72.50      75.00   70.09
                    Ours              82.25           67.04           59.11       68.99      75.67       58.75       75.00      77.33   72.32
                    Baseline          70.98           61.05           55.95       61.91      67.67       51.57       72.00      70.50   64.70
Qwen3-VL-32B        Baseline+CoT      73.26           61.55           54.31       59.56      65.33       59.67       72.83      70.83   66.76
                    Ours              77.46           66.29           59.89       66.17      73.00       64.09       73.83      78.17   71.47



Evaluation metrics. VQA uses automatic answer match-                              RES, while Claude Sonnet 4.6 excels in VQA and Re-
ing with human adjudication of semantic equivalence [24].                         gion Captioning tasks. InternVL3-38B achieves the highest
REC accuracy and RES P@0.5 measure the proportion of                              Global Captioning score, while Muse Glimmer-30B per-
boxes and masks with IoU > 0.5 against the ground truth,                          forms the best in Counting task. Overall, models gener-
respectively; Counting uses exact integer accuracy. Cap-                          ally exhibit stronger performance in VQA and Captioning,
tions are manually scored: 0 for incorrect or hallucinated                        whereas REC and Counting remain more challenging, with
content, 0.5 for partially correct content without hallucina-                     substantial variations in localization and segmentation per-
tions, and 1 for fully correct, visually grounded content. We                     formance across models. These findings unveil the limi-
average each task’s results across batches and report the Avg                     tations of existing MLLMs in achieving holistic sports un-
as the sample-weighted score across six tasks, excluding the                      derstanding, motivating the development of stronger models
separately reported REC and RES mIoU.                                             with balanced capabilities across diverse tasks.
5.2. Results on SportsMM Benchmark                                                5.3. Evaluation of the Proposed CASRA
Table 2 presents the performance of representative closed-                        5.3.1. Effectiveness across different MLLMs
source and open-source MLLMs across six tasks in                                  Table 3 presents a comprehensive comparison of CASRA
SportsMM, revealing distinct strengths and weaknesses                             against the Baseline and Baseline+CoT across four repre-
among different models. Among them, Gemma4-31B                                    sentative MLLM backbones. CASRA consistently achieves
achieves the best overall performance, leading in REC and                         the best overall performance on all four backbones, demon-


                                                                              7
   Table 4. Comparison with agentic baselines and component ablations on SportsMM using Gemma4-31B. Best results are in bold.

Method                    VQA Acc. REC Acc.@0.5 REC mIoU RES mIoU RES P@0.5 Counting Acc. Global Cap. Region Cap.                 Avg
Agent-based Baselines
ReAct + RAG                 77.58         71.79         61.88      73.81        81.00        67.22         77.33        78.67     74.66
Plan-and-Execute + RAG      77.22         71.54         61.49      73.77        81.33        67.03         76.83        75.50     74.14
Component Ablations
Full framework w/o MRC      83.92         74.91         64.24      74.51        82.33        65.19         76.50        78.50     76.86
Full framework w/o DC       87.28         71.66         62.28      75.86        83.00        69.43         75.00        79.00     77.64
Full framework w/o RAG      79.23         70.29         61.29      72.01        79.33        70.53         74.17        74.67     74.44
Baseline                    76.26         72.53         61.90      74.30        82.00        64.09         73.83        72.00     73.05
Full framework (CASRA)      88.13         73.16         63.02      75.92        83.67        72.01         77.17        78.50     78.95


    Table 5. External evaluation of Baseline and ours (CASRA) on SportR [49]. All values are percentages. Best results are in bold.

Model                     Method           Q1           Q2            Q3         Q4          Q5           Q6          Q7              Avg
                          Baseline        60.96       22.42        17.30        26.62        6.33       27.94        26.38        31.06
Gemma4-31B
                          Ours            68.43       32.96        23.71        37.67        6.89       35.19        36.09        38.38
                          Baseline        55.35       24.59        16.51        20.25        4.28       59.92        63.68        32.43
Muse Glimmer-30B
                          Ours            58.88       30.10        22.34        25.51        4.66       59.53        59.85        35.77
                          Baseline        57.63       28.00        35.70        22.37        4.84       57.43        24.98        35.11
Qwen3.6-27B
                          Ours            65.11       34.72        42.60        27.48        6.70       42.32        37.51        39.60
                          Baseline        67.39       19.47        25.49        15.50        5.40       65.87        26.46        34.78
Qwen3-VL-32B
                          Ours            66.15       29.37        31.17        20.13        5.21       63.71        29.78        37.39



strating its effectiveness across diverse model architectures.         tion order for the modules—results in a performance drop,
In particular, it brings consistent improvements in VQA and            which underscores the importance of adaptive module se-
RES, achieving the highest scores in both tasks across all             lection. Furthermore, the removal of RAG leads to a sig-
backbones. It also substantially improves captioning per-              nificant performance degradation across all six tasks, con-
formance, particularly in Global and Region Captioning,                firming the value of incorporating retrieved knowledge to
while maintaining competitive results on REC and Count-                supplement the model’s internal parametric knowledge. In
ing. These results demonstrate that CASRA can effec-                   summary, these results indicate that modular reasoning, dy-
tively enhance multimodal understanding beyond individ-                namic control, and knowledge retrieval play complementary
ual model architectures, highlighting its strong adaptability          roles in multimodal sports understanding tasks.
and generalizability across different MLLMs.
                                                                       5.3.3. Generalization Evaluation on Public SportR
5.3.2. Agent Comparison and Ablation Study                             To further evaluate the generalization of CASRA, we con-
Table 4 compares CASRA with ReAct and Plan-and-                        duct experiments on the public SportR benchmark. Follow-
Execute using the same backbone, knowledge base, and                   ing its official semantic evaluation protocol, we use three
comparable visual tools, while evaluating the contributions            updated judges (GPT-5.4, Claude Sonnet 5.5, and Gem-
of MRC, DC, and RAG. CASRA achieves higher overall                     ini 3.8 Flash) to score model responses, with the final
performance than ReAct and Plan-and-Execute on sports                  score averaged across all three judges. As shown in Ta-
understanding tasks, demonstrating the advantages of its               ble 5, CASRA achieves higher overall scores across all four
specialized reasoning framework in addressing the diverse              backbones, with consistent improvements in foul classifica-
perception and reasoning demands for sports scenarios.                 tion, penalty prediction, and free-form explanation. It also
Replacing MRC with RAG and CoT leads to a decline                      improves defensive tactic identification across most back-
in overall performance, highlighting the value of decom-               bones. These results demonstrate that CASRA generalizes
posing complex tasks into specialized reasoning modules.               beyond SportsMM to external sports benchmarks, high-
Similarly, removing DC—thereby enforcing a fixed execu-                lighting its effectiveness and general applicability across


                                                                  8
different scenarios.                                                        Huang, et al. Sam 3: Segment anything with concepts. In
                                                                            International conference on learning representations, pages
6. Conclusion                                                               138846–138923, 2026. 3, 5
                                                                        [7] Prithvijit Chattopadhyay, Ramakrishna Vedantam, Ram-
In this work, we introduce SportsMM, a comprehen-                           prasaath R Selvaraju, Dhruv Batra, and Devi Parikh. Count-
sive sports understanding benchmark that jointly evalu-                     ing everyday objects in everyday scenes. In 2017 IEEE con-
ates MLLMs across six complementary tasks. To advance                       ference on computer vision and pattern recognition (CVPR),
sports understanding, we propose CASRA, a training-free                     pages 4428–4437. IEEE, 2017. 1
sports agent that adaptively orchestrates reasoning mod-                [8] Juntao Chen, Wen Shen, Zhihua Wei, Lijun Sun, and
ules to address diverse task requirements. Extensive exper-                 Hongyun Zhang. Leveraging debiased cross-modal atten-
iments demonstrate that CASRA consistently outperforms                      tion maps and code-based reasoning for zero-shot refer-
direct answering, CoT prompting, and general-purpose                        ring expression comprehension. In 2025 IEEE/CVF In-
                                                                            ternational Conference on Computer Vision (ICCV), pages
agents on the SportsMM benchmark, with its performance
                                                                            20413–20424. IEEE, 2025. 1
gains further validated on the external SportR benchmark.
                                                                        [9] Anthony Cioppa, Adrien Deliege, Silvio Giancola, Bernard
SportsMM and CASRA establish a comprehensive bench-                         Ghanem, Marc Van Droogenbroeck, Rikke Gade, and
mark and an adaptive reasoning agent framework, offering a                  Thomas B Moeslund.         A context-aware loss function
promising direction for developing more capable and gener-                  for action spotting in soccer videos. In Proceedings of
alizable models towards sports multimodal understanding.                    the IEEE/CVF conference on computer vision and pattern
                                                                            recognition, pages 13126–13136, 2020. 3
LLM Usage Statement                                                    [10] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,
                                                                            Gangshan Wu, and Limin Wang. Sportsmot: A large multi-
We used an MLLM to generate initial SportsMM annota-
                                                                            object tracking dataset in multiple sports scenes. In 2023
tions, with all samples manually reviewed, errors corrected,
                                                                            IEEE/CVF International Conference on Computer Vision
and unreliable samples discarded. The LLM judges speci-
                                                                            (ICCV), pages 9887–9897. IEEE, 2023. 3
fied in our SportR evaluation scored model responses. We
                                                                       [11] Ming Dai, Wenxuan Cheng, Jiang-jiang Liu, Sen Yang,
used LLM assistance with English writing and LaTeX for-
                                                                            Wenxiao Cai, Yanpeng Sun, and Wankou Yang. Deris: De-
matting.
                                                                            coupling perception and cognition for enhanced referring
                                                                            image segmentation through loopback synergy. In 2025
References                                                                  IEEE/CVF International Conference on Computer Vision
 [1] Arash Ebrahim Abtahizadeh, Muna Aghamelu, Adil Ahmed,                  (ICCV), pages 19936–19946. IEEE, 2025. 1
     Juan C. Angeles Acuna, Alexis Audran-Reiss, Asaf Avra-            [12] Siyang Dai, Jun Liu, and Ngai-Man Cheung. Referring ex-
     hamy, Yoram Bachrach, Can Balioglu, Amar Budhiraja,                    pression counting. In 2024 IEEE/CVF Conference on Com-
     Onur Çelebi, et al. Muse glimmer 30b: An on-device agentic             puter Vision and Pattern Recognition (CVPR), pages 16985–
     model. arXiv preprint arXiv:2610.24628, 2026. 7                        16995. IEEE, 2024. 1
 [2] Niki Amini-Naieni, Tengda Han, and Andrew Zisserman.              [13] Jiajun Deng, Zhengyuan Yang, Tianlang Chen, Wengang
     Countgd: Multi-modal open-world counting. Advances in                  Zhou, and Houqiang Li. Transvg: End-to-end visual ground-
     Neural Information Processing Systems, 37:48810–48837,                 ing with transformers. In 2021 IEEE/CVF International
     2024. 1                                                                Conference on Computer Vision (ICCV), pages 1749–1759.
 [3] Peter Anderson, Xiaodong He, Chris Buehler, Damien                     IEEE, 2021. 1
     Teney, Mark Johnson, Stephen Gould, and Lei Zhang.                [14] Debidatta Dwibedi, Vidhi Jain, Jonathan Tompson, Andrew
     Bottom-up and top-down attention for image captioning and              Zisserman, and Yusuf Aytar. Flexcap: Describe anything in
     visual question answering. In 2018 IEEE/CVF conference on              images in controllable detail. Advances in Neural Informa-
     computer vision and pattern recognition, pages 6077–6086.              tion Processing Systems, 37:111172–111198, 2024. 1
     IEEE, 2018. 1                                                     [15] Yue Fan, Xiaojian Ma, Rujie Wu, Yuntao Du, Jiaqi Li, Zhi
 [4] Stanislaw Antol, Aishwarya Agrawal, Jiasen Lu, Margaret                Gao, and Qing Li. Videoagent: A memory-augmented mul-
     Mitchell, Dhruv Batra, C Lawrence Zitnick, and Devi Parikh.            timodal agent for video understanding. In European Con-
     Vqa: Visual question answering. In Proceedings of the IEEE             ference on Computer Vision, pages 75–92. Springer, 2024.
     international conference on computer vision, pages 2425–               3
     2433, 2015. 1                                                     [16] Rong Gao, Xin Liu, Zhuozhao Hu, Bohao Xing, Baiqiang
 [5] Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui               Xia, Zitong Yu, and Heikki Kälviäinen. Fsbench: A fig-
     Chen, Zesen Cheng, Lianghao Deng, Wei Ding, Chang Gao,                 ure skating benchmark for advancing artistic sports under-
     Chunjiang Ge, et al. Qwen3-vl technical report. arXiv                  standing. In 2025 IEEE/CVF Conference on Computer Vi-
     preprint arXiv:2511.21631, 2025. 7                                     sion and Pattern Recognition (CVPR), pages 13595–13605.
 [6] Nicolas Carion, Laura Gustafson, Yuan-Ting Hu, Shoubhik                IEEE, 2025. 2, 3
     Debnath, Ronghang Hu, Didac Suris Coll-Vinent, Chaitanya          [17] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and
     Ryali, Kalyan Vasudev Alwala, Haitham Khedr, Andrew                    Bernard Ghanem. Soccernet: A scalable dataset for ac-


                                                                   9
     tion spotting in soccer videos. In 2018 IEEE/CVF Con-                    ternational Conference on Computer Vision (ICCV), pages
     ference on Computer Vision and Pattern Recognition Work-                 22067–22077. IEEE, 2023. 1
     shops (CVPRW), pages 1792–179210. IEEE, 2018. 3                     [29] Haotian Liu, Chunyuan Li, Yuheng Li, Bo Li, Yuanhan
[18] Yash Goyal, Tejas Khot, Douglas Summers-Stay, Dhruv Ba-                  Zhang, Sheng Shen, and Yong Jae Lee. LLaVA-NeXT: Im-
     tra, and Devi Parikh. Making the v in vqa matter: Elevating              proved reasoning, OCR, and world knowledge, 2024. 7
     the role of image understanding in visual question answer-          [30] Ruotian Peng, Haiying He, Yake Wei, Yandong Wen, and
     ing. In Proceedings of the IEEE conference on computer                   Di Hu. Patch matters: Training-free fine-grained image cap-
     vision and pattern recognition, pages 6904–6913, 2017. 1                 tion enhancement via local perception. In 2025 IEEE/CVF
[19] Tanmay Gupta and Aniruddha Kembhavi. Visual program-                     Conference on Computer Vision and Pattern Recognition
     ming: Compositional visual reasoning without training. In                (CVPR), pages 3963–3973. IEEE, 2025. 1
     2023 IEEE/CVF Conference on Computer Vision and Pat-                [31] Viresh Ranjan, Udbhav Sharma, Thu Nguyen, and Minh
     tern Recognition (CVPR), pages 14953–14962. IEEE, 2023.                  Hoai. Learning to count everything. In 2021 IEEE/CVF
     3                                                                        Conference on Computer Vision and Pattern Recognition
[20] Yushi Hu, Hang Hua, Zhengyuan Yang, Weijia Shi, Noah A                   (CVPR), pages 3393–3402. IEEE, 2021. 1
     Smith, and Jiebo Luo. Promptcap: Prompt-guided image                [32] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and
     captioning for vqa with gpt-3. In 2023 IEEE/CVF Interna-                 Weidi Xie. Matchtime: Towards automatic soccer game
     tional Conference on Computer Vision (ICCV), pages 2951–                 commentary generation. In Proceedings of the 2024 Confer-
     2963. IEEE, 2023. 1                                                      ence on Empirical Methods in Natural Language Processing,
[21] Drew A Hudson and Christopher D Manning. Gqa: A new                      pages 1671–1685, 2024. 3
     dataset for real-world visual reasoning and compositional           [33] Jiayuan Rao, Zifeng Li, Haoning Wu, Ya Zhang, Yanfeng
     question answering. In 2019 IEEE/CVF Conference on Com-                  Wang, and Weidi Xie. Multi-agent system for comprehen-
     puter Vision and Pattern Recognition (CVPR), pages 6693–                 sive soccer understanding. In Proceedings of the 33rd ACM
     6702. IEEE, 2019. 1                                                      International Conference on Multimedia, pages 3654–3663,
[22] Lei Jin, Gen Luo, Yiyi Zhou, Xiaoshuai Sun, Guannan Jiang,               2025. 3
     Annan Shu, and Rongrong Ji. Refclip: A universal teacher            [34] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng
     for weakly supervised referring expression comprehension.                Wang, and Weidi Xie. Towards universal soccer video un-
     In 2023 IEEE/CVF Conference on Computer Vision and Pat-                  derstanding. In 2025 IEEE/CVF Conference on Computer
     tern Recognition (CVPR), pages 01–10. IEEE, 2023. 1                      Vision and Pattern Recognition (CVPR), pages 8384–8394.
[23] Justin Johnson, Andrej Karpathy, and Li Fei-Fei. Densecap:               IEEE, 2025. 3
     Fully convolutional localization networks for dense caption-        [35] Punit Kumar Singh, Nishant Kumar, Akash Ghosh, Ku-
     ing. In Proceedings of the IEEE conference on computer                   nal Pasad, Khushi Soni, Manisha Jaishwal, Sriparna Saha,
     vision and pattern recognition, pages 4565–4574, 2016. 1                 Syukron Abu Ishaq Alfarozi, Asres Temam Abagissa, Kit-
[24] Ehsan Kamalloo, Nouha Dziri, Charles LA Clarke, and                      suchart Pasupa, et al. Let’s play across cultures: A large mul-
     Davood Rafiei. Evaluating open-domain question answer-                   tilingual, multicultural benchmark for assessing language
     ing in the era of large language models. In Proceedings                  models’ understanding of sports. In Proceedings of the 2025
     of the 61st annual meeting of the Association for Compu-                 Conference on Empirical Methods in Natural Language Pro-
     tational Linguistics (volume 1: long papers), pages 5591–                cessing, pages 15205–15252, 2025. 2, 3
     5606, 2023. 7                                                       [36] Wei Su, Peihan Miao, Huanzhang Dou, and Xi Li. Scan-
                                                                              former: Referring expression comprehension by iteratively
[25] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio
                                                                              scanning. In 2024 IEEE/CVF Conference on Computer Vi-
     Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küt-
                                                                              sion and Pattern Recognition (CVPR), pages 13449–13458.
     tler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, et al.
                                                                              IEEE, 2024. 1
     Retrieval-augmented generation for knowledge-intensive nlp
                                                                         [37] Dídac Surís, Sachit Menon, and Carl Vondrick. Vipergpt:
     tasks. Advances in neural information processing systems,
                                                                              Visual inference via python execution for reasoning. In
     33:9459–9474, 2020. 2
                                                                              2023 IEEE/CVF International Conference on Computer Vi-
[26] Junnan Li, Dongxu Li, Caiming Xiong, and Steven Hoi.
                                                                              sion (ICCV), pages 11854–11864. IEEE, 2023. 3
     Blip: Bootstrapping language-image pre-training for unified
                                                                         [38] Gemma Team, Sherif El Abd, Vaibhav Aggarwal, Robin Al-
     vision-language understanding and generation. In Interna-
                                                                              gayres, Alek Andreev, Olivier Bachem, Ian Ballantyne, Cor-
     tional conference on machine learning, pages 12888–12900.
                                                                              mac Brick, Victor Cărbune, Michelle Casbon, et al. Gemma
     PMLR, 2022. 1
                                                                              4 technical report. arXiv preprint arXiv:2607.02770, 2026.
[27] Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays,
                                                                              7
     Pietro Perona, Deva Ramanan, Piotr Dollár, and C Lawrence
                                                                         [39] Nikola Ðukić, Alan Lukežič, Vitjan Zavrtanik, and Matej
     Zitnick. Microsoft coco: Common objects in context. In
                                                                              Kristan. A low-shot object counting network with itera-
     European conference on computer vision, pages 740–755.
                                                                              tive prototype adaptation. In Proceedings of the IEEE/CVF
     Springer, 2014. 4
                                                                              international conference on computer vision, pages 18872–
[28] Fang Liu, Yuhao Liu, Yuqiu Kong, Ke Xu, Lihe Zhang, Bao-                 18881, 2023. 1
     cai Yin, Gerhard Hancke, and Rynson Lau. Referring image            [40] Oriol Vinyals, Alexander Toshev, Samy Bengio, and Du-
     segmentation using text supervision. In 2023 IEEE/CVF In-                mitru Erhan. Show and tell: A neural image caption gen-


                                                                    10
     erator. In Proceedings of the IEEE conference on computer                 Bengio. Show, attend and tell: Neural image caption gen-
     vision and pattern recognition, pages 3156–3164, 2015. 1                  eration with visual attention. In International conference on
[41] Zhaoqing Wang, Yu Lu, Qiang Li, Xunqiang Tao, Yandong                     machine learning, pages 2048–2057. PMLR, 2015. 1
     Guo, Mingming Gong, and Tongliang Liu. Cris: Clip-driven             [52] Linjie Yang, Kevin Tang, Jianchao Yang, and Li-Jia Li.
     referring image segmentation. In 2022 IEEE/CVF Confer-                    Dense captioning with joint inference and visual context.
     ence on Computer Vision and Pattern Recognition (CVPR),                   In 2017 IEEE Conference on Computer Vision and Pattern
     pages 11676–11685. IEEE, 2022. 1                                          Recognition (CVPR), pages 1978–1987. IEEE, 2017. 1
[42] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad                   [53] Yuchen Yang, Yuqing Shao, Duxiu Huang, Linfeng Dong,
     Tomašev, Laurel Prince, Michael Kaisers, Yoram Bachrach,                  Yifei Liu, Suixin Tang, Xiang Zhou, Yuanyuan Gao, Wei
     Romuald Elie, Li Kevin Wenliang, Federico Piccinini, et al.               Wang, Yue Zhou, et al. Stepping vlms onto the court:
     Tacticai: an ai assistant for football tactics. Nature commu-             Benchmarking spatial intelligence in sports. arXiv preprint
     nications, 15(1):1906, 2024. 3                                            arXiv:2603.09896, 2026. 3
[43] Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten                     [54] Zhao Yang, Jiaqi Wang, Yansong Tang, Kai Chen, Heng-
     Bosma, Fei Xia, Ed Chi, Quoc V Le, Denny Zhou, et al.                     shuang Zhao, and Philip HS Torr. Lavt: Language-aware
     Chain-of-thought prompting elicits reasoning in large lan-                vision transformer for referring image segmentation. In
     guage models. Advances in neural information processing                   2022 IEEE/CVF Conference on Computer Vision and Pat-
     systems, 35:24824–24837, 2022. 4                                          tern Recognition (CVPR), pages 18134–18144. IEEE, 2022.
[44] Jialian Wu, Jianfeng Wang, Zhengyuan Yang, Zhe Gan,                       1
     Zicheng Liu, Junsong Yuan, and Lijuan Wang. Grit: A gener-           [55] Zhengyuan Yang, Linjie Li, Jianfeng Wang, Kevin Lin,
     ative region-to-text transformer for object understanding. In             Ehsan Azarnasab, Faisal Ahmed, Zicheng Liu, Ce Liu,
     European Conference on Computer Vision, pages 207–224.                    Michael Zeng, and Lijuan Wang. Mm-react: Prompting
     Springer, 2024. 1                                                         chatgpt for multimodal reasoning and action. arXiv preprint
[45] Qingyun Wu, Gagan Bansal, Jieyu Zhang, Yiran Wu, Beibin                   arXiv:2303.11381, 2023. 3
     Li, Erkang Zhu, Li Jiang, Xiaoyun Zhang, Shaokun Zhang,              [56] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran,
     Jiale Liu, et al. Autogen: Enabling next-gen llm ap-                      Karthik Narasimhan, and Yuan Cao. React: Synergizing
     plications via multi-agent conversation. arXiv preprint                   reasoning and acting in language models. arXiv preprint
     arXiv:2308.08155, 2023. 3                                                 arXiv:2210.03629, 2022. 3
[46] Zongjian Wu and Lei Zhang. Towards open-world re-                    [57] Linwei Ye, Mrigank Rochan, Zhi Liu, and Yang Wang.
     ferring expression comprehension: A benchmark with                        Cross-modal self-attention network for referring image seg-
     training-free multi-task consistency checker. arXiv preprint              mentation. In 2019 IEEE/CVF Conference on Computer Vi-
     arXiv:2605.25706, 2026. 1                                                 sion and Pattern Recognition (CVPR), pages 10494–10503.
[47] Haotian Xia, Zhengbang Yang, Yuqing Wang, Rhys Tracy,                     IEEE, 2019. 1
     Yun Zhao, Dongdong Huang, Zezhi Chen, Yan Zhu, Yuan-                 [58] Licheng Yu, Zhe Lin, Xiaohui Shen, Jimei Yang, Xin Lu,
     fang Wang, and Weining Shen. Sportqa: A benchmark for                     Mohit Bansal, and Tamara L Berg. Mattnet: Modular at-
     sports understanding in large language models. In Proceed-                tention network for referring expression comprehension. In
     ings of the 2024 Conference of the North American Chap-                   2018 IEEE/CVF Conference on Computer Vision and Pat-
     ter of the Association for Computational Linguistics: Hu-                 tern Recognition, pages 1307–1315. IEEE, 2018. 1
     man Language Technologies (Volume 1: Long Papers), pages
                                                                          [59] Zhou Yu, Jun Yu, Yuhao Cui, Dacheng Tao, and Qi Tian.
     5061–5081, 2024. 3
                                                                               Deep modular co-attention networks for visual question an-
[48] Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy,
                                                                               swering. In 2019 IEEE/CVF Conference on Computer Vision
     Yuqing Wang, Chi Lu, Christopher Lai, Yanjun He, Xun
                                                                               and Pattern Recognition (CVPR), pages 6274–6283. IEEE,
     Shao, Zhuoqing Xie, et al. Sportu: A comprehensive sports
                                                                               2019. 1
     understanding benchmark for multimodal large language
                                                                          [60] Yuqian Yuan, Wentong Li, Jian Liu, Dongqi Tang, Xin-
     models. In International Conference on Learning Represen-
                                                                               jie Luo, Chi Qin, Lei Zhang, and Jianke Zhu. Osprey:
     tations, pages 29892–29950, 2025. 3
                                                                               Pixel understanding with visual instruction tuning. In 2024
[49] Haotian Xia, Haonan Ge, Junbo Zou, Hyun Choi, Xuebin
                                                                               IEEE/CVF Conference on Computer Vision and Pattern
     Zhang, Danny Suradja, Botao Rui, Ethan Tran, Wendy Jin,
                                                                               Recognition (CVPR), pages 28202–28211. IEEE, 2024. 1
     Zhen Ye, et al. Sportr: A benchmark for multimodal large
                                                                          [61] Jinguo Zhu, Weiyun Wang, Zhe Chen, Zhaoyang Liu, Shen-
     language model reasoning in sports. In International Con-
                                                                               glong Ye, Lixin Gu, Hao Tian, Yuchen Duan, Weijie Su,
     ference on Learning Representations, pages 22777–22804,
                                                                               Jie Shao, et al. Internvl3: Exploring advanced training and
     2026. 3, 4, 6, 8
                                                                               test-time recipes for open-source multimodal models. arXiv
[50] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie
                                                                               preprint arXiv:2504.10479, 2025. 7
     Zhou, and Jiwen Lu. Finediving: A fine-grained dataset
     for procedure-aware action quality assessment. In 2022
     IEEE/CVF Conference on Computer Vision and Pattern
     Recognition (CVPR), pages 2939–2948. IEEE, 2022. 3
[51] Kelvin Xu, Jimmy Ba, Ryan Kiros, Kyunghyun Cho, Aaron
     Courville, Ruslan Salakhudinov, Rich Zemel, and Yoshua


                                                                     11
