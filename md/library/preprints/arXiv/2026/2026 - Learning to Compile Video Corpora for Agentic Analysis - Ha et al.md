<!-- source: library/preprints/arXiv/2026/2026 - Learning to Compile Video Corpora for Agentic Analysis - Ha et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.06693 -->
<!-- authors: Seongsu Ha, Baiqi Li, Gedas Bertasius -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-07; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Learning to Compile Video Corpora for Agentic Analysis

                                                           Learning to Compile Video Corpora for Agentic Analysis

                                                                           Seongsu Ha       Baiqi Li      Gedas Bertasius
                                                                             University of North Carolina at Chapel Hill
                                                                                       Chapel Hill, NC, USA
                                                                                {sha17, baiqili, gedas}@cs.unc.edu
arXiv:2612.06693v1 [cs.CV] 4 Dec 2026




                                                                 Abstract                                    gathering and analyzing evidence across many videos and
                                                                                                             their associated records, such as reports and statistics. For
                                        Analyzing large video corpora requires more than retriev-            example, a sports analyst studying how a team defends an
                                        ing relevant clips. Questions often demand comparisons               action over a season must find every instance of the action
                                        across recordings and the integration of visual evidence             across games, link each instance to its game context and
                                        with reports and statistics. Current video agents operate            outcome, and compare the results. We refer to the ability to
                                        either on unprocessed corpus files or on hand-designed in-           perform such analyses as video corpus intelligence.
                                        dices, neither of which is organized around the analyses                 How a corpus is organized determines how much work
                                        the corpus must support. As a result, agents repeat the              these analyses require. Current video agents operate ei-
                                        same searches and computations across questions, which               ther on hand-designed representations or on raw corpus
                                        is costly and error-prone. We propose Video Corpus Com-              files. Hand-designed representations, such as caption in-
                                        piler (VCC), a framework that learns how to organize mul-            dices [42], knowledge graphs [28], and hierarchical sum-
                                        timodal video corpora and develop reusable procedures for            maries [30, 37], are effective for retrieving individual items.
                                        investigating them. Starting from a coding agent on the raw          However, they are not organized around the analyses the
                                        corpus, VCC uses training questions to iteratively revise the        corpus must support, such as counting or comparing all in-
                                        corpus representation, the tools that operate on it, and the         stances of an event. Coding agents instead operate directly
                                        strategies for analyzing it, retaining changes that improve          on raw corpus files, writing and executing code to search for
                                        accuracy or reduce query cost. These three components                evidence, combine records, and compute results, as demon-
                                        form a compiled corpus that is reused for new questions,             strated for text corpora [14, 29]. This offers greater flex-
                                        turning recurring searches and computations into directly            ibility, but the raw corpus is organized by video, so evi-
                                        queryable information and executable operations. To eval-            dence for corpus-wide analysis spans many files. The agent
                                        uate VCC, we introduce VCI, a benchmark for Video Cor-               must therefore gather this evidence at query time and re-
                                        pus Intelligence comprising 2,100 analytical questions that          peat searches and computations across questions, which is
                                        require combining evidence from many games across 5,670              costly and error-prone. This raises the question of how a
                                        hours of sports video, game reports, and statistics. Across          multimodal video corpus should be organized and accessed
                                        basketball and soccer, VCC improves accuracy by 31.5                 so that agents can analyze it accurately and efficiently.
                                        points over the raw corpus and 30 points over the strongest
                                        hand-designed representation for each sport, with 29.3%                 We introduce Video Corpus Compiler (VCC), a frame-
                                        and 51.9% fewer tokens per question, respectively. The               work that learns how to organize and analyze a multimodal
                                        corpus organization, tools, and strategies learned on one            video corpus. VCC starts from a coding agent operating
                                        sport transfer to a different sport, improving accuracy by 36        on the raw corpus and a set of training questions. It exam-
                                        points without any training questions from the target sport.         ines the agent’s answers and execution traces on these ques-
                                        A corpus compiled for one agent also improves the accuracy           tions and iteratively proposes changes to the corpus repre-
                                        of a different agent by 6 points. Code and data are available        sentation, the tools that operate on it, and the strategies that
                                        at https://github.com/seongsuha/VCC.                                 guide the agent’s analysis. For example, a change may add
                                                                                                             a directly queryable table of events, a tool that aggregates
                                                                                                             over this table, or a strategy for verifying an answer. Each
                                        1. Introduction                                                      change is retained if it improves accuracy or reduces query
                                                                                                             cost on the training questions. We refer to the final rep-
                                        Analyzing a large multimodal video corpus requires more              resentation, tools, and strategies together as the compiled
                                        than understanding or retrieving individual clips. It requires       corpus. The compiled corpus is then reused to answer new


                                                                                                         1
                      Question: What move did Derrick Rose use on both of his game-winning shots against New Orleans
                                                but never in the rematch five weeks later?

                               Raw Corpus                                                       Compiled Corpus
                                                                                                    New Orleans                Chicago
                      Videos        Reports        Stats                   Player \ Opponent
                                                                                                Week 1 Week 2 ⋯ Week n   Week 1 Week 2 ⋯ Week n
                                                                                      Winning
                                                                           Derrick     shot
                                                                           Rose       Plays &
                                                                                      records
                                                                                      Winning
                                                                           Alex        shot
                                                                                                                         ⋯
                                                                           Len        Plays &
                                                                                      records
                                                                                      Winning
         1. Search all videos for Rose vs New Orleans.                     Naz         shot
                                                                           Reid       Plays &
         2. Identify his game-winning shots in each game.                             records

         3. Locate the rematch five weeks later.                          1. Select Rose’s games directly from the organized records.
         4. Compare the moves in the winning shots and the rematch.       2. Find the move in the linked plays.

                            Answer: Fadeaway                                                     Answer: Spin move

                45% QA accuracy            465K tokens used                       79% QA accuracy                 235K tokens used

Figure 1. Compiling video corpora for more accurate and efficient analysis. On the raw corpus (left), a coding agent repeats searches
and computations. VCC uses evaluation feedback on training questions to build reusable representations, tools, and strategies. With the
compiled corpus (right), the same agent answers more accurately with less query-time computation.

questions, which turns recurring searches and computations                ble to compiling for the GPT-5.6 agent directly.
into directly queryable information and executable opera-                    Our main contributions are summarized as follows:
tions. Unlike prior methods that rely on hand-designed                    • We formulate video corpus intelligence, the ability to
video representations [28, 33] or that automatically improve                answer analytical questions that require evidence from
an agent’s code [6, 13], VCC learns how the corpus itself                   many videos and their associated records, and introduce
should be organized.                                                        the VCI benchmark, which comprises 2,100 analytical
    To evaluate video corpus intelligence, we introduce VCI,                questions over 7,430 games and 5,670 hours of video.
a benchmark of 2,100 analytical questions that require com-               • We propose Video Corpus Compiler (VCC), a frame-
bining evidence from many games across 5,670 hours of                       work that compiles a raw video corpus into a learned rep-
sports video and the associated game reports and statistics.                resentation, tools, and strategies that agents reuse to an-
Unlike video deep research benchmarks, in which agents                      swer new questions.
gather evidence from the open web [15, 17], VCI questions                 • We show that VCC improves the accuracy and reduces
draw evidence from many videos in a fixed corpus.                           the query cost of a coding agent, and that these bene-
    Across basketball and soccer, a coding agent based on                   fits transfer to unseen corpora, an unseen sport, and other
Qwen3.6 is 31.5 points more accurate with the compiled                      agents. We also analyze the compiled corpora to identify
corpus than with the raw corpus, with 29.3% fewer tokens                    the changes responsible for these gains.
per question. It is 30 points more accurate than with the
strongest hand-designed representation for each sport, using              2. Related Work
51.9% fewer tokens per question. On basketball, the com-
piled corpus reduces GPT-5.6’s tokens per question by 57%                 Agentic video understanding. Video agents actively
while improving accuracy by 5.5 points. Our analysis at-                  search for visual evidence and reason over multiple steps
tributes these gains to directly queryable corpus structures,             using tools [32, 39, 42]. Most of this work targets individual
tools that operate on them, and strategies for gathering and              long videos, in which relevant moments are located through
verifying evidence. The gains generalize beyond the set-                  question-guided exploration. Cross-video methods extend
ting used for compilation. The corpus organization, tools,                the search to evidence distributed across multiple videos
and strategies learned on a basketball corpus transfer to an              through retrieval, structured reasoning, and agent coordi-
unseen soccer corpus, where they improve accuracy by 36                   nation [4, 22, 28]. These methods focus on how an agent
points over the raw corpus without any training questions                 searches at query time. Our work studies a complementary
from soccer. A corpus compiled for the Qwen3.6 agent also                 question, namely how the corpus should be organized be-
improves the GPT-5.6 agent by 6 points, which is compara-                 fore the questions arrive.


                                                                      2
   Basketball                                                                                2
                                                     Inputs                                           Evaluate                               Compiled corpus
 Across four seasons, who scored the most                                                             coding agent              accuracy,
 and put the team ahead in the fastest                                  new corpus                                              query cost
 comeback from at least 15 points behind
 within one quarter?
                                                                                                        v0
                                                   Raw corpus
   Soccer                                                           1                                                       3
                                                       </>                Propose                v1             v2               Retain        Representation
 Considering both leagues, how did win rates                              language model
 compare for teams that scored first but later     Coding agent                                                                                Tools
 fell behind versus all teams that scored first?                  initial                                v2.1        v2.2
                                                                  evaluation                                                                   Strategies
   Hockey
 How did the goalkeepers’ body positions                                                                                                        Reused for
                                                     Training                                                                                  new questions
 differ when stopping Troy Terry’s first two        questions
 career penalty shots?                                                                           answers, traces


             (a) VCI questions                                                             (b) Video Corpus Compiler


Figure 2. Overview of VCI questions and Video Corpus Compiler. (a) VCI Benchmark questions require linking evidence across videos
and complementary records through multiple analyses. (b) Given a raw corpus, a coding agent, and training questions, VCC first evaluates
the agent on the raw corpus. It then uses the answers and execution traces to propose a corpus change (1), evaluates the agent on the new
corpus (2), and retains or discards corpus versions based on accuracy and query cost (3). This loop refines the representation, tools, and
strategies reused for new questions.

Video deep research. Recent video deep research bench-                             Automated agent improvement. Recent work automati-
marks ask agents to search the open web for video and                              cally improves agent architectures, workflows, and code [9,
text evidence [15, 17] or write reports centered on a source                       40, 41]. Meta-Harness [13] optimizes harness code with
video [21]. These approaches combine video analysis with                           a coding agent that inspects prior implementations, eval-
external retrieval [8, 18]. VCI studies a complementary set-                       uation scores, and execution traces through a filesystem.
ting with a fixed corpus of videos and associated records.                         In video understanding, related methods derive reusable
It builds on the corpus of SVI-Bench [24] and covers a                             tool-use procedures from execution trajectories [10], evolve
broader range of analytical capabilities and evidence struc-                       agents [6], and improve harnesses for cost [20] or reliability
tures than its cross-corpus task. Video-DCI [34] focuses on                        and generalization [16]. VCC adopts the filesystem-based
locating and grounding visual evidence in related videos,                          search of Meta-Harness and extends it to the corpus repre-
whereas VCI targets analyses that aggregate and compare                            sentation, built in advance and shared across questions.
evidence across the corpus.
Structured video representations. Structured representa-                           3. Video Corpus Intelligence
tions organize video content to support retrieval and rea-
soning. Hierarchical representations provide coarse-to-                            3.1. Problem Formulation
fine access to video content [22, 33, 37], and graph-based                         A multimodal video corpus C = (V, D) consists of videos
representations capture relationships among entities and                           V and their associated records D in other modalities, such
events [28, 35]. Retrieval-augmented methods index a video                         as text documents and structured data. Given a question q,
corpus for retrieval [11], and memory-based methods store                          an agent interacts with the corpus over multiple steps and
observations for later reasoning [7, 38]. Several of these                         returns an answer. We study analytical questions, whose
representations are built once and then reused across ques-                        answers depend on evidence from many videos and records.
tions [7, 35, 37]. In all of these methods, the form of the rep-                       Answering an analytical question requires three capabil-
resentation is chosen by the designer. VCC instead learns                          ities. First, the agent must find all relevant evidence in the
the corpus representation from training questions, jointly                         corpus. Second, the agent must identify the same entities
with the tools and strategies that operate on it.                                  or events across videos and records, and link the evidence.
Coding agents for corpus analysis. Direct corpus interac-                          Third, the agent must compute the answer from the linked
tion lets agents search raw text corpus files with shell com-                      evidence, for example by counting instances, comparing
mands and programs instead of a retrieval index [14, 29].                          groups, or measuring changes over time. A question may
This approach requires no offline indexing. Follow-up work                         also chain analyses, so one result determines the evidence
adds retrieval and index-time processing to scale this ap-                         needed next. We refer to the ability to find, link, and analyze
proach to larger corpora [19, 44]. VCC adopts such a cod-                          evidence across a corpus as video corpus intelligence.
ing agent for multimodal video corpora and adds an offline                             We consider a fixed corpus over which many questions
compilation stage that uses training questions to improve                          are asked. These questions require different evidence, but
accuracy and reduce query cost.                                                    they share many entities, events, and operations.


                                                                               3
3.2. The VCI Benchmark                                               indicate when one analysis requires the result of another.
                                                                     For example, one analysis may identify games that a team
Corpus. VCI uses the basketball, soccer, and hockey cor-
                                                                     won after trailing at halftime, and another may count the
pus of SVI-Bench [24], where teams, players, and event
                                                                     team’s three-point attempts in those games. We then ask
types recur across thousands of games. The corpus con-
                                                                     Opus 5.5 to formulate a natural question from the graph,
tains 7,430 games with 5,670 hours of video, 6,859 game
                                                                     with the final analysis result as its answer. The question
reports, and 26,448 statistical documents. Each video is
                                                                     must require the connected analyses without revealing key
aligned with a play-by-play log of timestamped events.
                                                                     intermediate results. Supp. Sec. A provides the question-
These records are human-derived: the play-by-play logs
                                                                     generation prompts and pipeline details.
come from league data providers, the reports are written by
journalists, and the statistics are official.                        Validation. We validate automatically generated ques-
Video evidence. Agents access video content through                  tions in four stages. First, language models attempt each
timestamped event descriptions. We evaluate two settings.            question without the corpus, and we remove those they an-
The ground-truth descriptions setting uses human-derived             swer correctly. Second, a separate agent answers from the
play-by-play logs. We use it for the main experiments to             supporting evidence without seeing the reference answer or
separate corpus analysis from perception errors. In the gen-         analysis graph. We retain the question only if its answer
erated descriptions setting, video descriptions are generated        matches the reference. Third, another agent re-executes the
using LLaVA-Video fine-tuned on sports videos [24, 43].              graph’s analyses in dependency order with its own code to
This setting tests corpus analysis with imperfect video evi-         verify that the evidence supports every intermediate result
dence. Both settings use the same questions and reference            and that the question admits no alternative answer. Finally,
answers. Across the three sports, 79.7% of questions use             human reviewers resolve ambiguities, remove redundant
supporting evidence from video events. We calculate this             questions, and balance coverage across evidence structure,
ratio from each question’s supporting evidence recorded              analysis type, and composition. Across the three sports, ap-
during benchmark construction.                                       proximately 5,400 candidate questions entered validation.
                                                                     Question-only testing, answer validation, and graph verifi-
Analytical questions. We characterize each question                  cation retained 3,509, 3,366, and 3,076 questions, respec-
along three dimensions. The first, evidence structure, de-           tively. Final review and curation selected 2,100 questions
scribes the required evidence through its source, scope,             for the benchmark. Supp. Sec. B provides further details.
granularity, and dispersion. Source specifies whether the
evidence comes from event descriptions, reports, or statis-          Splits and evaluation. VCI contains 2,100 questions, 700
tics. Scope indicates whether the investigation spans one            per sport: 300 training, 100 validation, and 300 test ques-
game, multiple games, a season, or the full corpus. Gran-            tions. Of the test questions, 200 evaluate the seen corpus
ularity specifies the unit of evidence, such as an individual        setting, where training and testing use the same videos and
event, a sequence of actions, a period, a game, or a season.         records but different questions. The remaining 100 evaluate
Dispersion describes whether the evidence is concentrated            the unseen corpus setting over a corpus containing videos
in one place or must be gathered from separate records or            and records not seen during training. The unseen sport set-
video segments. The analysis type describes the kind of              ting uses the same 100 target-sport test questions with a cor-
analytical task that can be performed using the evidence.            pus compiled on another sport, without training questions
The VCI benchmark covers 22 analysis types, such as re-              from the target sport. The sports differ in event types, en-
constructing event sequences, identifying relationships, and         tities, and records, so it measures transfer across domains.
tracking changes over time. The composition describes how            We report accuracy and query cost, defined in Section 5.
analyses depend on one another. One finding may deter-
mine what must be examined next, or several findings may             4. Video Corpus Compiler
need to be combined to obtain an answer. Supp. Sec. A
provides the full taxonomy. Figure 2(a) shows how these              Video Corpus Compiler (VCC) takes a raw corpus and
dimensions appear in questions.                                      training questions and produces a compiled corpus consist-
                                                                     ing of a representation, tools, and strategies. At compile
Question generation. Following the three dimensions                  time, VCC iteratively revises these components using the
defined above, we provide Claude Opus 5.5 [1] with the               coding agent’s answers and execution traces on the training
corpus and instruct it to identify analytical tasks spanning         questions. At query time, the agent uses the compiled cor-
different analysis types and evidence structures. It then con-       pus to answer new questions without further compilation.
nects the findings into analysis graphs with diverse depen-          Figure 2 illustrates the overview of the framework. Sec-
dencies among analyses. Each node contains an analysis,              tion 4.1 describes the coding agent, and Sections 4.2 to 4.4
its result, and supporting evidence, while directed edges            describe how the compiled corpus is built and used.

                                                                 4
4.1. Coding Agents for Video Corpus Analysis                          4.3. Compiling the Corpus
VCC starts from a coding agent, a language model that                 VCC searches for a representation, tools, and strategies that
writes and executes code in a terminal. The agent works               maximize training accuracy and minimize mean turns and
directly with raw corpus files containing video descriptions,         tokens per question as three separate objectives. Since ac-
reports, and statistics. Writing code gives the agent the three       curacy and query cost can conflict, VCC retains a set of
capabilities that analytical questions require (Section 3.1).         compiled corpus versions with different trade-offs. The set
The agent can search every corpus file to find all relevant           initially contains only C˜0 , which uses the raw corpus as its
evidence, join records from different files to link evidence          representation, terminal commands as tools, and the coding
about the same entities and events, and compute the answer            agent’s initial instructions as strategies. The coding agent
with a program, which makes counts and comparisons ex-                first answers the training questions with C˜0 . This gives
act. For example, to compare an event’s frequency across              the accuracy and query cost of C˜0 and its execution traces.
days, the agent can use shell commands such as grep and               Starting from these results, VCC repeats the following three
awk to collect matching events from all videos, group them            steps for a fixed number of iterations.
by date, and count the events on each date.
   A coding agent is also flexible in two ways. First, the            Step 1: Propose a change. At iteration t, VCC uses a
agent writes its own programs, so it can perform an analysis          separate language model to identify errors and repeated
even when no existing tool supports it. Second, the agent             searches or computations from the agent’s answers and ex-
works with ordinary files, programs, and text instructions.           ecution traces on training questions. The model selects
A new table is a file, a new tool is a program, and a new             a retained version and proposes a change to its represen-
strategy is a text instruction, so the agent can use each of          tation, tools, or strategies to improve accuracy or reduce
them as soon as it is added. This allows VCC to change                query cost. For example, a table of recurring evidence
how the corpus is organized without changing the under-               improves accuracy and reduces query cost by eliminating
lying agent model. Coding agents have also recently been              costly, error-prone searches. Following Meta-Harness [13],
shown to be effective for analyzing text corpora [14, 29].            VCC stores earlier versions’ code, accuracy, query cost, and
Supp. Sec. C lists the available commands and further im-             execution traces in files the model can inspect. Applying the
plementation details of the agent.                                    proposed change to the selected version produces C˜t .
   However, a coding agent operating on the raw corpus                Step 2: Evaluate. The coding agent answers the training
does not accumulate knowledge about the corpus or im-                 questions with the new corpus version C˜t . This gives the
prove its accuracy and efficiency across questions. The               accuracy and query cost of C˜t and its execution traces.
agent therefore repeats the same searches and computations
across questions, which is costly and error-prone. To ad-             Step 3: Retain or discard. The corpus version C˜t is re-
dress these limitations, VCC uses a set of training questions         tained unless another retained version is no worse on any
to learn how the corpus should be organized and analyzed.             metric and better on at least one. Otherwise, it is discarded.
The result is a compiled corpus, consisting of a representa-          Retained versions that C˜t outperforms under the same rule
tion, tools, and strategies the agent reuses for new questions.       are removed. Because each change starts from a retained
                                                                      version, improvements in accuracy and query cost accumu-
4.2. The Compiled Corpus                                              late over successive iterations.
A compiled corpus consists of three components,                          After the final proposed version is evaluated and retained
                                                                      or discarded, we evaluate all retained versions on a separate
                       C˜ = (R, T, S).                     (1)
                                                                      validation set and select the most accurate as the final com-
The representation R is the organized form in which the               piled corpus (Supp. Sec. C.4).
content of the corpus is stored. It can include tables of
events, links between records that describe the same entity
                                                                      4.4. Using the Compiled Corpus
or event, indices, and precomputed results. The tools T are           At query time, the coding agent answers new questions with
the operations that the agent can apply to the representation,        the compiled corpus. The compiled corpus can also be
such as a function that returns all events of a given type or         transferred to a corpus unavailable at compile time. Because
a function that aggregates over a table. The strategies S are         VCC learns how to organize a corpus, the same organization
written instructions that guide how the agent plans an anal-          is applied to the new corpus to construct its representation,
ysis, selects tools, and verifies an answer. The components           and the tools and strategies are reused without any questions
depend on one another. For example, a tool that aggregates            about the new corpus. If the new corpus is stored in a dif-
over a table of events is useful only if the representation           ferent format, the representation and tools are first adapted
contains this table. VCC thus revises all three components            to this format. Supp. Sec. C describes how the compiled
while the agent’s language model remains fixed.                       corpus is adapted and what adjustments are allowed.

                                                                  5
Table 1. Main results in the seen corpus setting. With the com-            Table 2. Compilation across agent models. Compilation im-
piled corpus, the coding agent achieves the highest accuracy and           proves accuracy and reduces query cost for Qwen3.6 and GPT-5.6.
the lowest token usage in both sports. All agents use Qwen3.6.             The corpus compiled for Qwen3.6 can also be used by Qwen3.8-
We report accuracy (%) and the average turns and tokens (in thou-          27B and GPT-5.6 without further compilation. All results are on
sands) per question.                                                       basketball. We report accuracy (%) and the average turns and to-
                                                                           kens (in thousands) per question.
                         Basketball                  Soccer
                                                                                  Agent / Corpus                 Acc.   Turns   Tok.
Agent / Corpus    Acc.      Turns      Tok.   Acc.     Turns    Tok.
                                                                                  Qwen3.6
Retrieval agent   39.5        13.8    700.1   30.0      14.8   935.1
                                                                                  Coding agent                   45.0    27.7 464.8
+ Graph           43.0        14.7    854.1   34.0      15.0   929.5
                                                                                  + VCC                          78.5    11.7 234.8
+ Hierarchy       48.5        12.6    540.5   33.5      14.7   914.8
                                                                                  Qwen3.8-27B
Coding agent      45.0        27.7    464.8   34.5      27.7   535.5
                                                                                  Coding agent                   68.0    21.4 370.7
+ VCC             78.5        11.7    234.8   64.0      16.9   472.6
                                                                                  + VCC (compiled for Qwen3.6)   86.5     7.3 152.5
                                                                                  GPT-5.6 sol
5. Experimental Setup                                                             Coding agent                   85.5    12.7 118.5
                                                                                  + VCC                          91.0     6.1  51.0
Data. We report results on basketball and soccer in the
                                                                                  + VCC (compiled for Qwen3.6)   91.5     8.7 112.4
main paper, and on hockey in the supplementary material.
Unless stated otherwise, we use ground-truth descriptions
and evaluate in the seen corpus setting. This setting has 200              6. Results
test questions per sport, and the unseen corpus and unseen                 We first evaluate whether compiling the corpus improves
sport settings have 100 each. Section 3.2 defines all settings.            accuracy and query cost (Section 6.1), whether other agent
                                                                           models also benefit from compilation (Section 6.2), and
Agents and baselines. The agents use the open-weight
                                                                           whether the gains transfer to unseen corpora (Section 6.3).
Qwen3.6-35B-A3B [26] model with a limit of 40 turns per
                                                                           We then evaluate VCC with generated descriptions (Sec-
question. We also evaluate Qwen3.8-27B [27], a newer
                                                                           tion 6.4) and compare compilation with additional compu-
open-weight model, and GPT-5.6 sol [23], a stronger pro-
                                                                           tation at query time (Section 6.5).
prietary model. Our main comparison is between the same
coding agent operating on the raw corpus and on the com-                   6.1. Main Results
piled corpus. We also compare with a retrieval agent in
                                                                           Table 1 shows that compiling the corpus increases the ac-
the style of prior video agents [32, 42], which accesses the
                                                                           curacy of the coding agent from 45.0% to 78.5% on bas-
raw corpus through semantic, lexical, and metadata search.
                                                                           ketball and from 34.5% to 64.0% on soccer. Compilation
In addition, we evaluate this agent with two hand-designed
                                                                           also reduces the agent’s tokens per question from 464.8K to
representations inspired by prior work. The graph links the
                                                                           234.8K on basketball and from 535.5K to 472.6K on soccer,
events of each game, in temporal order, to the players in-
                                                                           and its turns from 27.7 to 11.7 and from 27.7 to 16.9. By
volved [28]. The hierarchy groups the event descriptions by
                                                                           comparison, the most accurate hand-designed representa-
season, game, period, and fixed-length segment [37]. Supp.
                                                                           tion reaches 48.5% on basketball and 34.0% on soccer with
Sec. C provides all the implementation details.
                                                                           the retrieval agent, and it requires 540.5K and 929.5K to-
Compilation. VCC uses Claude Opus 5.5 [1] to propose                       kens per question. Learning the organization of the corpus
changes to the corpus. For each sport, VCC runs for ten iter-              from training questions is therefore more effective than de-
ations on the 300 training questions, and the final compiled               signing it by hand, in both accuracy and tokens per question.
corpus is selected with the 100 validation questions.                      6.2. Compilation Across Agent Models
Metrics. We report answer accuracy and query cost,                         Table 2 shows that compilation also benefits other agent
which we measure by the average number of agent turns                      models. GPT-5.6 reaches 85.5% on the raw basketball cor-
and tokens per question. A turn is one response of the agent,              pus. Compiling the corpus for GPT-5.6 raises its accuracy
which can contain tool calls or a final answer. Tokens per                 to 91.0% and reduces its tokens per question from 118.5K
question sum the agent’s input and output tokens over all                  to 51.0K and its turns from 12.7 to 6.1. With the compiled
turns and exclude tokens used by other models, such as                     corpus, the open-weight Qwen3.6 improves from 45.0% to
the judge. A Qwen3.6 judge compares each answer with                       78.5%, which approaches the 85.5% of the stronger propri-
the reference answer. The reference answers are short and                  etary GPT-5.6 on the raw corpus.
objective, such as counts, names, and rankings, so grading                     When GPT-5.6 uses the corpus compiled for Qwen3.6,
only requires checking whether the two answers match.                      its accuracy increases from 85.5% to 91.5%, which is com-


                                                                       6
Table 3. Transfer to unseen corpora. The compiled corpus im-                    Table 4. Results with generated descriptions. Compilation im-
proves the coding agent on corpora unavailable during training.                 proves accuracy in both sports using descriptions from LLaVA-
In the unseen corpus setting, VCC is trained on a different corpus              Video-7B fine-tuned on sports videos [24]. Trends are similar to
from the same sport. In the unseen sport setting, it is trained on the          those with ground-truth descriptions, but description errors lower
other sport. Each sport has 100 test questions. We report accuracy              absolute accuracy. We report accuracy (%) and average turns and
(%) and the average turns and tokens (in thousands) per question.               tokens (in thousands) per question.

                               Basketball                  Soccer                                          Basketball                  Soccer
Agent / Corpus          Acc.     Turns       Tok.   Acc.   Turns     Tok.       Agent / Corpus     Acc.       Turns      Tok.   Acc.     Turns    Tok.
Coding agent            36.0      30.5      484.9   30.0     32.2   633.6       Ground-truth descriptions
+ VCC, unseen corpus    72.0      15.0      318.9   67.0     16.5   415.4       Coding agent       45.0         27.7    464.8   34.5      27.7   535.5
+ VCC, unseen sport     69.0      14.9      309.1   66.0     17.6   433.3       + VCC              78.5         11.7    234.8   64.0      16.9   472.6
                                                                                Generated descriptions
parable to the 91.0% obtained with the corpus compiled                          Coding agent        18.0        28.6    455.2   22.0      33.1   703.6
for GPT-5.6 itself. With the same corpus, the open-weight                       + VCC               27.0        18.4    475.6   39.5      23.0   517.0
Qwen3.8-27B improves from 68.0% to 86.5%, which is on
par with the 85.5% of GPT-5.6 on the raw corpus. The accu-                      6.4. Generated Descriptions
racy gains of compilation therefore carry over to agent mod-
els that were not used during compilation. The corpus com-                      The experiments above use ground-truth descriptions to
piled for Qwen3.6 also reduces GPT-5.6’s turns from 12.7                        separate corpus analysis from perception errors. Table 4
to 8.7, but its tokens per question remain similar (118.5K                      repeats the main comparison with descriptions generated
and 112.4K), whereas the corpus compiled for GPT-5.6 re-                        from raw video by LLaVA-Video-7B fine-tuned on sports
duces them to 51.0K. This difference arises because the                         videos [24]. Accuracy remains lower than with ground-
corpus compiled for Qwen3.6 includes strategies developed                       truth descriptions, but compilation increases it from 18.0%
for a weaker agent, such as a procedure for rechecking an-                      to 27.0% on basketball and from 22.0% to 39.5% on soc-
swers (Section 7). When GPT-5.6 uses this corpus, it also                       cer, and reduces turns from 28.6 to 18.4 and from 33.1
rechecks its answers, which corrects some of its errors but                     to 23.0. We observe that agents tend to repeat searches
requires additional tokens even for correct answers.                            and cross-check visual evidence to verify uncertain details.
                                                                                These checks accumulate tool outputs that must be pro-
6.3. Unseen Corpora and Sports                                                  cessed again in subsequent turns. On basketball, these out-
                                                                                puts remain in context, increasing tokens per turn and off-
Table 3 reports the unseen corpus and unseen sport settings,
                                                                                setting the savings from fewer turns (455.2K to 475.6K per
in which the compiled corpus is transferred without any
                                                                                question). On soccer, VCC learns to compress older tool
questions about the new corpus (Section 4.4). On an un-
                                                                                outputs to reduce repeated context processing, and tokens
seen corpus, the compiled corpus improves accuracy from
                                                                                per question decrease from 703.6K to 517.0K. These results
36.0% to 72.0% on basketball and from 30.0% to 67.0% on
                                                                                show that compilation improves corpus analysis even when
soccer, and it reduces tokens per question from 484.9K to
                                                                                the descriptions contain errors. We expect the remaining
318.9K and from 633.6K to 415.4K. Turns per question also
                                                                                gap to the ground-truth setting to narrow as video caption-
decrease from 30.5 to 15.0 and from 32.2 to 16.5. These ac-
                                                                                ing models improve.
curacy gains are as large as those in the seen corpus setting,
which shows that what VCC learns applies to videos and
                                                                                6.5. Compilation Cost
records that were not available at compile time.
   In the unseen sport setting, the corpus compiled on soc-                     Compilation requires upfront computation, including cor-
cer raises basketball accuracy from 36.0% to 69.0%, and the                     pus building and indexing, so we measure its cost in exe-
corpus compiled on basketball raises soccer accuracy from                       cution time. We test whether additional query-time com-
30.0% to 66.0%. These results are close to the 72.0% and                        putation yields similar gains by raising the raw-corpus cod-
67.0% obtained when the corpus is compiled on the same                          ing agent’s turn limit from 40 to 100. On the 300 basket-
sport. The query cost is also similar, with 14.9 and 17.6                       ball training questions, this increases accuracy from 44.0%
turns and 309.1K and 433.3K tokens per question. This                           to 53.0%, whereas the compiled corpus reaches 78.0% un-
transfer indicates that VCC discovers general ways of or-                       der the 40-turn limit. Using the baseline’s measured aver-
ganizing and analyzing a video corpus, which remain ef-                         age time per turn, the 100-turn allowance corresponds to a
fective beyond the sport on which they were learned. The                        time budget of 59.5 hours. The recorded time for compila-
compiled corpus can thus be reused across related domains                       tion, validation queries, and answering these questions with
without constructing new training sets.                                         the compiled corpus totals 47.5 hours. Even after including


                                                                            7
ns                                Raw video clips
          30



          25                                                                                                                   Video captioner
                                  Visual captions
               Turns per query




                                   Lillard swings it to Jones Jr. in       Zhang comes off Wang's             Huerter drives, but Holmes                                                        After a missed three, Murray
                                                                                                                                                            Jerebko, fouled on the shot,
                                   the corner, wide open. He               screen and pulls up over Zhai      meets him at the rim and the                                                      boxes out and secures the
                                                                                                                                                            sinks the free throw.
                                   knocks it down.                         from the wing. Good.               layup rolls out.                                                                  rebound in traffic.
          20
                                  Queryable attributes, one row per event                                                      Compiler
                                                                           Who                                 What                                     How                          Where                  When
                                   Source     Player                   Defender          Teammate           Event          Play type                    Shot           Contested    Zone        Preceded by      Seconds in
          15                       clip                                                                                                                                                                          possession
                                              Derrick Jones Jr.        Harrison Barnes   Lillard · assist   3-pt made      Catch & shoot                Jumper         No           Corner      Pass             9s
                                              Fan Zhang                Zhai Xiaochuan    Wang · screen      3-pt made      Pick-and-roll                Pull-up        Yes          Wing        Screen           14 s

          10                                  Kevin Huerter            Richaun Holmes –                     2-pt missed    Drive                        Layup          Yes          Paint       Dribble          6s
     10                                       Jonas Jerebko            –                 –                  FT made        –                            Free throw     –            FT line     Shooting foul    –
                                              Dejounte Murray          –                 –                  Def. rebound   –                            –              Yes          Paint       Missed shot      0s


                                 Figure 3. What VCC learns on the basketball corpus. VCC converts the event descriptions of the video clips (top) into a table with one
                                 row per event (bottom). Each row also keeps a link to its source clip. The columns record what happened in the event, such as the players,
                                 the type of play, and the type of shot, and its context, such as the court location and the preceding event. VCC proposes this table and its
                                 columns from the training questions, without manual specification.

                                 compilation and validation queries, VCC fits within the esti-                                                                                                                          30
                                                                                                                                               80
                                 mated 100-turn time budget while achieving 25 percentage
                                 points higher accuracy. Giving the agent more time to work




                                                                                                                                                                                                                               Turns per question
                                                                                                                                                                                                                        25
                                                                                                                                               70
                                                                                                                                Accuracy (%)




                                 on the raw corpus therefore does not match the gains from
                                 reorganizing the corpus and developing reusable tools and                                                                                                                 Accuracy
                                                                                                                                               60                                                                       20
                                 strategies. Furthermore, compilation incurs a one-time cost                                                                                                               Turns
                                 per corpus, whereas a larger turn limit increases the cost
                                 of every question. Supp. Sec. D details the time spent on                                                     50                                                                       15
                                 compilation and querying, and analyzes when query-time
                                 savings recover this upfront cost.
                                                                                                                                               40                                                                       10
                                                                                                                                                    0       1     2        3   4     5      6   7      8     9    10
                                 7. What Does VCC Learn?                                                                                                                Compilation iteration

                                 We examine VCC’s changes to the representation, tools,                                          Figure 4. Compilation on the basketball corpus. Training accu-
                                 and strategies while compiling the basketball corpus. VCC                                       racy and turns per question after each compilation iteration. Ac-
                                 derives these changes automatically from the agent’s an-                                        curacy rises and turns drop sharply in the first few iterations, when
                                 swers and execution traces on training questions, without                                       VCC organizes the events into tables with SQL access that replace
                                 human input. In the representation, VCC removes duplicate                                       repeated file searches. Later iterations refine the tables and tools
                                 event descriptions caused by overlapping video segments                                         and add strategies such as answer review.
                                 and organizes the events into tables with one row per event
                                 (Figure 3). The table columns record attributes such as the                                     ther reduce turns. In the strategies, VCC adds a review pro-
                                 players involved, the type of play, and the court location.                                     cedure for checking answers against supporting evidence,
                                 VCC later adds precomputed fields, such as the score dif-                                       and four strategies for recurring analyses, such as ranking
                                 ference before and after each event, to avoid recomputation                                     players or games that satisfy given conditions or comparing
                                 across questions. In the tools, VCC adds SQL access to                                          event rates between two groups of games. Not every change
                                 these tables, allowing the agent to filter and count events                                     is retained. A change to how points are assigned to scoring
                                 across games with a single statement. The event tables                                          events lowers accuracy and is discarded. Together, these
                                 and SQL access are added in the first two iterations, which                                     changes replace searches and computations repeated on the
                                 increase training accuracy from 44.0% to 67.0% and re-                                          raw corpus with tables, tools, and strategies that the agent
                                 duce tokens per question from 410.3K to 248.4K. Later tool                                      reuses across questions. Figure 4 shows the training accu-
                                 changes allow up to four independent tool calls in one turn                                     racy and turns after each iteration, and Supp. Sec. E lists all
                                 and show database values in the SQL schema, which fur-                                          changes with their effect on accuracy and query cost.


                                                                                                                           8
8. Conclusion and Limitations                                              [5] Gordon V. Cormack, Charles L. A. Clarke, and Stefan
                                                                               Büttcher. Reciprocal rank fusion outperforms condorcet and
We study video corpus intelligence, the ability to find, link,                 individual rank learning methods. In Proceedings of the 32nd
and analyze evidence across a large multimodal video cor-                      International ACM SIGIR Conference on Research and De-
pus. Video Corpus Compiler (VCC) uses evaluation feed-                         velopment in Information Retrieval, pages 758–759, 2009.
back on training questions to iteratively improve corpus rep-              [6] Benlei Cui, Ruize Wang, Junjie Li, Jinhao Chen, Longtao
resentations, tools, and strategies. These components form                     Huang, Yinghao Chen, Yuwen Zhai, Jingqun Tang, Ruijian
a compiled corpus that the agent reuses for new questions.                     Jia, Weiwei Wu, et al. MetaVideoAgent: Automated video-
To evaluate VCC, we introduce VCI, a benchmark of 2,100                        agent evolution for long-form video understanding. arXiv
analytical questions over sports video corpora. Compared                       preprint arXiv:2608.04587, 2026.
with the raw corpus, the compiled corpus raises the coding                 [7] Yue Fan, Xiaojian Ma, Rongpeng Su, Jun Guo, Rujie Wu,
                                                                               Xi Chen, and Qing Li. Embodied VideoAgent: Persis-
agent’s accuracy from 45.0% to 78.5% on basketball and
                                                                               tent memory from egocentric videos and embodied sensors
from 34.5% to 64.0% on soccer, while reducing tokens per                       enables dynamic scene understanding. In Proceedings of
question by 49.5% on basketball. The compiled corpus also                      the IEEE/CVF International Conference on Computer Vision
benefits other agents and transfers to unseen corpora and                      (ICCV), 2025.
an unseen sport without training questions from the target                 [8] Zhen Fang, Yu Zeng, Wenxuan Huang, Yiming Zhao, Shit-
corpus. These results suggest that analytical experience can                   ing Huang, Tianfei Ren, Qi Lu, Qingnan Ren, Qisheng
be retained in the corpus itself and reused across questions                   Su, Lionel Z Wang, et al. Video-DeepResearch: Towards
and agents. Future work could use self-play to generate and                    the next-generation multimodal deepresearch agent. arXiv
solve analytical questions without a fixed training set, and                   preprint arXiv:2608.03979, 2026.
extend VCC to continually adapt the compiled corpus to in-                 [9] Shengran Hu, Cong Lu, and Jeff Clune. Automated design
coming video streams and videos from new domains.                              of agentic systems. In International Conference on Learning
                                                                               Representations (ICLR), 2025.
Limitations. Our evaluation is limited to sports video                    [10] Jing Huang, Luyuan Chen, Zhijie Xu, Yadong Li, Xingzhong
corpora. The compiled corpus transfers to unseen cor-                          Xu, Siye Chen, Jie Liu, Ming Kong, and Qiang Zhu. META:
pora and an unseen sport, but transfer beyond sports re-                       Meta evolution of tool trajectory adaptation for long-video
mains untested. Our main experiments also use ground-                          understanding. In Proceedings of the IEEE/CVF Conference
                                                                               on Computer Vision and Pattern Recognition (CVPR), pages
truth descriptions. With generated descriptions, compila-
                                                                               9837–9846, 2026.
tion still improves accuracy, but accuracy remains much
                                                                          [11] Soyeong Jeong, Kangsan Kim, Jinheon Baek, and Sung Ju
lower because VCC does not improve the underlying video                        Hwang. VideoRAG: Retrieval-augmented generation over
model. Finally, compilation incurs an upfront cost, making                     video corpus. In Findings of the Association for Computa-
it worthwhile only for corpora that receive many questions.                    tional Linguistics: ACL 2025, pages 21278–21298, 2025.
                                                                          [12] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng,
Acknowledgments. This work was supported by the Lab-
                                                                               Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao
oratory for Analytic Sciences via NC State University, ONR                     Zhang, and Ion Stoica. Efficient memory management for
Award N00014-23-1-2356, the Sony Focused Research                              large language model serving with PagedAttention. In Pro-
Award, NSF CAREER Award 2541848, and the Home                                  ceedings of the ACM SIGOPS 29th Symposium on Operating
Team Science and Technology Agency (HTX), Singapore,                           Systems Principles, 2023.
through a research collaboration with ST Engineering.                     [13] Yoonho Lee, Roshen Nair, Qizheng Zhang, Kangwook Lee,
                                                                               Omar Khattab, and Chelsea Finn. Meta-Harness: End-
References                                                                     to-end optimization of model harnesses. arXiv preprint
                                                                               arXiv:2603.28052, 2026.
 [1] Anthropic. Claude Opus 5.5 system card, 2026.                        [14] Zhuofeng Li, Haoxiang Zhang, Cong Wei, Pan Lu, Ping Nie,
 [2] Shuai Bai, Yuxuan Cai, Ruizhe Chen, et al. Qwen3-VL tech-                 Yi Lu, Yuyang Bai, Shangbin Feng, Hangxiao Zhu, Ming
     nical report. arXiv preprint arXiv:2511.21631, 2025.                      Zhong, et al. Beyond semantic similarity: Rethinking re-
 [3] Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo,                         trieval for agentic search via direct corpus interaction. In Ad-
     Defu Lian, and Zheng Liu.           M3-Embedding: Multi-                  vances in Neural Information Processing Systems (NeurIPS),
     linguality, multi-functionality, multi-granularity text embed-            2026.
     dings through self-knowledge distillation. arXiv preprint            [15] Zhengyang Liang, Yan Shu, Xiangrui Liu, Minghao Qin,
     arXiv:2402.03216, 2024.                                                   Nicu Sebe, Jiaxin Mao, Zheng Liu, and Lizi Liao. Video-
 [4] Sanjoy Chowdhury, Mohamed Elmoghany, Yohan                                Browser: Towards open-web agentic video browsing, 2026.
     Abeysinghe, Junjie Fei, Sayan Nag, Salman Khan,                      [16] Zihao Lin, Haoyu Dong, Haobo Xu, Chi-Chih Chang, Xuy-
     Mohamed Elhoseiny, and Dinesh Manocha. MAGNET:                            ing Ning, Yinglong Xia, Shuang Yang, Zhuokai Zhao, Xiny-
     A multi-agent framework for finding audio-visual needles                  ing Song, Dongfang Liu, et al. VideoHarness-SRSI: Struc-
     by reasoning over multi-video haystacks. In Advances in                   tured recursive self-improvement for video understanding
     Neural Information Processing Systems (NeurIPS), 2025.                    harness. arXiv preprint arXiv:2610.19424, 2026.


                                                                      9
[17] Chengwen Liu, Xiaomin Yu, Zhuoyue Chang, Zhe Huang,                 [33] Ziyang Wang, Shoubin Yu, Elias Stengel-Eskin, Jaehong
     Shuo Zhang, Heng Lian, Jisheng Dang, Rui Xu, Sen Hu,                     Yoon, Feng Cheng, Gedas Bertasius, and Mohit Bansal.
     Jianheng Hou, et al. Watching, reasoning, and searching:                 VideoTree: Adaptive tree-based video representation for
     A video deep research benchmark on open web for agentic                  LLM reasoning on long videos. In Proceedings of the Com-
     video reasoning, 2026.                                                   puter Vision and Pattern Recognition Conference (CVPR),
[18] Wenqi Liu, Shijie Ma, Yunxiao Wang, Meng Liu, Qile Su,                   pages 3272–3283, 2025.
     Han Liu, Bohan Hou, Zeyu Wang, Xuanyu Zheng, Changyi                [34] Garry Yang, Yuqiao Liu, Hao Lin, Luohao Pan, Xinru Chen,
     Liu, et al. Thinking beyond videos: Unifying video reason-               Wanqi Ren, Zhikang Xu, Yizhan Huang, Huaixiao Tou, and
     ing and deep research for open-world video agents. arXiv                 James Cheng. Video-DCI: How far are VLM agents from
     preprint arXiv:2608.23329, 2026.                                         human viewers in direct video corpus interaction? arXiv
[19] Yi Lu, Zhuofeng Li, Ping Nie, Haoxiang Zhang, Yuyu                       preprint arXiv:2611.09951, 2026.
     Zhang, Kai Zou, Wenhu Chen, Jimmy Lin, Dongfu Jiang,                [35] Songyuan Yang, Weijiang Yu, Ziyu Liu, Guijian Tang, Wen-
     and Yu Zhang. DR-DCI: Scaling direct corpus interac-                     jing Yang, Huibin Tan, and Nong Xiao. Graph-to-Frame
     tion via dynamic workspace expansion. arXiv preprint                     RAG: Visual-space knowledge fusion for training-free and
     arXiv:2606.14885, 2026.                                                  auditable video reasoning. In Proceedings of the IEEE/CVF
[20] Bingjun Luo, Jialin Guo, and Siqi Li. Video-RSI: Recursive               Conference on Computer Vision and Pattern Recognition
     self-improvement of video understanding agents via harness               (CVPR), 2026.
     evolution. arXiv preprint arXiv:2609.37950, 2026.                   [36] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran,
[21] Jiahao Meng, Qize Yang, Yuxuan Wang, Yunfei Chu, Wensi                   Karthik Narasimhan, and Yuan Cao. ReAct: Synergizing
     Dai, Jin Xu, and Yunhai Tong. Beyond watching and search-                reasoning and acting in language models. In International
     ing: Benchmarking agents for video-centered deep research                Conference on Learning Representations, 2023.
     reports. arXiv preprint arXiv:2610.31158, 2026.                     [37] Xinlei Yin, Xiulian Peng, Xiao Li, Zhiwei Xiong, and Yan
[22] Yiran Meng, Junhong Ye, Wei Zhou, Guanghui Yue, Xudong                   Lu. Hierarchical long video understanding with audiovi-
     Mao, Ruomei Wang, and Baoquan Zhao.              VideoFor-               sual entity cohesion and agentic search. arXiv preprint
     est: Person-anchored hierarchical reasoning for cross-video              arXiv:2601.13719, 2026.
     question answering. In Proceedings of the ACM Interna-              [38] Yufei Yin, Qianke Meng, Minghao Chen, Jiajun Ding, Zhen-
     tional Conference on Multimedia (ACM MM), pages 836–                     wei Shao, and Zhou Yu. VideoARM: Agentic reasoning over
     845, 2025.                                                               hierarchical memory for long-form video understanding. In
[23] OpenAI. GPT-5.6 system card, 2026.                                       Proceedings of the IEEE/CVF Conference on Computer Vi-
[24] Yulu Pan, Han Yi, Seongsu Ha, Md Mohaiminul Islam,                       sion and Pattern Recognition (CVPR), 2026.
     Benjamin Zhang, Lorenzo Torresani, and Gedas Bertasius.             [39] Ce Zhang, Ziyang Wang, Yulu Pan, Oluwatumininu Ogun-
     SVI-Bench: A dynamic microworld for strategic video in-                  tola, Pranav Wagh, Qiyu Wu, Hiromi Wakaki, Mohit Bansal,
     telligence. In European Conference on Computer Vision                    and Gedas Bertasius. Searching videos as trees: Self-
     (ECCV), 2026.                                                            correcting agents for grounded long video QA. In Advances
[25] Qwen Team. Qwen3.5: Towards native multimodal agents,                    in Neural Information Processing Systems (NeurIPS), 2026.
     2026.
                                                                         [40] Jiayi Zhang, Jinyu Xiang, Zhaoyang Yu, Fengwei Teng,
[26] Qwen Team. Qwen3.6-35B-A3B: Agentic coding power,                        Xionghui Chen, Jiaqi Chen, Mingchen Zhuge, Xin Cheng,
     now open to all, 2026.                                                   Sirui Hong, Jinlin Wang, et al. AFlow: Automating agentic
[27] Qwen Team. Qwen3.8-Max: A new bar for coding and                         workflow generation. In International Conference on Learn-
     cowork, 2026.                                                            ing Representations, pages 34040–34077, 2025.
[28] Xubin Ren, Lingrui Xu, Long Xia, Shuaiqiang Wang, Dawei
                                                                         [41] Jenny Zhang, Shengran Hu, Cong Lu, Robert Lange, and
     Yin, and Chao Huang. VideoRAG: Retrieval-augmented
                                                                              Jeff Clune. Darwin Gödel Machine: Open-ended evolution
     generation with extreme long-context videos. arXiv preprint
                                                                              of self-improving agents. In International Conference on
     arXiv:2502.01549, 2025.
                                                                              Learning Representations (ICLR), 2026.
[29] Alireza Salemi, Chang Zeng, Atharva Nijasure, Jui-Hui
                                                                         [42] Xiaoyi Zhang, Zhaoyang Jia, Zongyu Guo, Jiahao Li, Bin
     Chung, Razieh Rahimi, Fernando Diaz, and Hamed Zamani.
                                                                              Li, Houqiang Li, and Yan Lu. Deep video discovery: Agen-
     GrepSeek: Training search agents for direct corpus interac-
                                                                              tic search with tool use for long-form video understand-
     tion. arXiv preprint arXiv:2605.29307, 2026.
                                                                              ing. In Advances in Neural Information Processing Systems
[30] Parth Sarthi, Salman Abdullah, Aditi Tuli, Shubh Khanna,
                                                                              (NeurIPS), 2025.
     Anna Goldie, and Christopher D. Manning. RAPTOR: Re-
                                                                         [43] Yuanhan Zhang, Jinming Wu, Wei Li, Bo Li, Zejun Ma, Zi-
     cursive abstractive processing for tree-organized retrieval.
                                                                              wei Liu, and Chunyuan Li. LLaVA-Video: Video instruction
     In International Conference on Learning Representations
                                                                              tuning with synthetic data. arXiv preprint arXiv:2410.02713,
     (ICLR), 2024.
                                                                              2024.
[31] Gemma Team. Gemma 4 technical report, 2026.
[32] Xiaohan Wang, Yuhui Zhang, Orr Zohar, and Serena Yeung-             [44] Shengyao Zhuang, Yuansheng Ni, Hengxin Fun, Jimmy Lin,
     Levy. VideoAgent: Long-form video understanding with                     and Xueguang Ma. Towards retrieving interaction spaces for
     large language model as agent. In European Conference on                 agentic search. arXiv preprint arXiv:2606.06880, 2026.
     Computer Vision (ECCV), 2024.


                                                                    10
                   Learning to Compile Video Corpora for Agentic Analysis
                                              Supplementary Material

Contents
A. VCI Benchmark Construction                                                                                                   2
    A.1. Corpora and Question Splits . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    2
    A.2. Analytical Question Taxonomy . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       3
    A.3. Question Construction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    4
    A.4. Generation Prompts and Examples . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      4

B. VCI Benchmark Validation                                                                                                     15
    B.1. Validation Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    15
    B.2. Question-Only Testing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    15
    B.3. Evidence-Provided Answer Validation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      15
    B.4. Code-Based Analysis Verification . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     16
    B.5. Review and Final Curation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    16

C. Implementation and Experimental Details                                                                                      18
    C.1. Models and Execution Settings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      18
    C.2. Coding and Retrieval Agents . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    18
    C.3. Hand-Designed Representations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      19
    C.4. Compilation Procedure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    19
    C.5. Adaptation and Transfer Settings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     21
    C.6. Answer Grading . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     21

D. Additional Experiments and Cost Analysis                                                                                     32
    D.1. Hockey Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   32
    D.2. Optimization Objectives . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    32
    D.3. Robustness to the Judge Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      33
    D.4. Additional Baselines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   34
    D.5. Performance by Evidence Structure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      35
    D.6. Multimodal Evidence Ablation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     35
    D.7. Compilation Cost and Amortization . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      36
    D.8. Query Cost Decomposition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     37

E. Compilation Histories and Agent Behavior                                                                                     38
    E.1. Compilation Histories . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    38
    E.2. The Selected Basketball Compiled Corpus . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        38
    E.3. How VCC Proposes Changes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         41
    E.4. Agent Execution Case Studies . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     41
    E.5. Agent Behavior with Generated Descriptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       43
    E.6. A Remaining Failure Case . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     43




                                                                1
This supplement provides the details and additional evi-               Table 5. VCI corpus statistics by sport. VCI uses the full
dence behind the main paper. Section A describes how                   SVI-Bench corpus [24]. Statistical documents give player and
VCI is built, including its corpora and splits, the taxonomy           team statistics per game and per season. Video hours are rounded
                                                                       to the nearest hour.
of analysis types and evidence structures, and the genera-
tion prompts and example questions. Section B describes
how every question is validated by question-only testing                                          Basketball Soccer Hockey       Total
with four models from different families, evidence-provided               Leagues                         1        2        1      4
answer validation, code-based verification of each analy-                 Seasons                         5        4        4     13
sis, and review by two of the authors. Section C gives                    Games                       3,307    1,641    2,482 7,430
the implementation of the agents, the hand-designed repre-                Video (h)                   2,588      677    2,405 5,670
sentations, the compilation procedure, the transfer settings,             Game reports                3,307    1,070    2,482 6,859
and answer grading. Section D reports results on hockey,
                                                                          Statistical documents       9,547    7,771    9,130 26,448
the effect of the optimization objectives, the robustness of
the gains to judges from other model families and to hu-
man judges, compilation from the retrieval agent, additional           Table 6. Question splits. Each sport has 700 questions. Training
                                                                       questions guide compilation, validation questions select the final
baselines that give the raw-corpus agent Python or direct
                                                                       version, and unseen-corpus test questions require evidence from
database access, accuracy by evidence structure, the contri-
                                                                       the added season.
bution of each modality, and the costs of compilation and
of each query. Section E presents the compilation histories,
                                                                           Split                  Basketball Soccer Hockey Total
the selected compiled corpus, examples of how individual
changes alter the agent’s investigation, the agent’s behavior              Training                    300      300      300     900
with generated descriptions, and a failure case.                           Validation                  100      100      100     300
                                                                           Seen-corpus test            200      200      200     600
A. VCI Benchmark Construction                                              Unseen-corpus test          100      100      100     300
Figure 5 summarizes benchmark construction and valida-                     Total                       700      700      700 2,100
tion. We use Claude Opus 5.5 [1] as the agent for every
construction step. The following subsections describe the
                                                                       the participants, the action, and sport-specific details such
corpora and question splits (Supp. Sec. A.1), the taxonomy
                                                                       as shot location, passing direction, or puck location. These
that defines the categories of analysis and evidence (Supp.
                                                                       event descriptions are the ground-truth descriptions of Sec-
Sec. A.2), the construction of analysis graphs and questions
                                                                       tion 3.2. SVI-Bench derives them from the human-derived
(Supp. Sec. A.3), and the prompts and examples used in
                                                                       play-by-play logs of league data providers and aligns them
construction (Supp. Sec. A.4).
                                                                       with the video. The clips are short windows around game
A.1. Corpora and Question Splits                                       events, with mean durations of 10.9 seconds for basketball,
                                                                       12.9 for soccer, and 12.1 for hockey. Adjacent clips in SVI-
We use the SVI-Bench [24] corpora described in Sec-                    Bench can overlap, so the same event can appear in more
tion 3.2. Table 5 gives statistics by sport, including the ad-         than one clip record.
ditional seasons used for unseen-corpus evaluation. Com-
pilation uses basketball seasons 2018–19 through 2021–22,              Question selection. The split sizes and evaluation set-
soccer seasons 2021–22 through 2023–24, and hockey sea-                tings are defined in Section 3.2 and summarized in Ta-
sons 2019–20, 2021–22, and 2022–23. Unseen-corpus eval-                ble 6. Training, validation, and seen-corpus test questions
uation adds 2022–23 for basketball, 2024–25 for soccer, and            are selected from validated candidates constructed over the
2023–24 for hockey. The expanded corpora retain the ear-               earlier-season corpora, using the stratified sampling and re-
lier seasons to keep evidence gathering and analysis chal-             view described in Supp. Sec. B.5. Unseen-corpus test ques-
lenging over a large corpus, while allowing questions to               tions are constructed separately over the expanded corpora,
combine new and previously available evidence.                         as described next.

Corpus records and video windows. We use the game                      Constructing questions for the added season. Candi-
records and video clips of SVI-Bench [24] as provided.                 dates for unseen-corpus evaluation are generated over the
A game can have reports, statistics, and clip records, and             expanded corpora using the procedure in Supp. Sec. A.3.
player and team records contain entity information and sea-            Additional generation instructions require indispensable ev-
son statistics. A clip record stores its video interval, period,       idence from the added season. Removing that evidence
game-clock interval, and the events in the clip. Each event            must make the answer indeterminable, rather than merely
has a timestamp, the running score, and a description of               remove a cited example. This evidence may support any


                                                                   2
   1 Explore the corpus         2 Build the analysis graph                                  3 Generate Q&A                       4 Validation

                               Connect findings to build an analysis graph.                Create diverse, complex questions       Question-only test
                                                                                                                                   Reject if solved
                                                             Identify sequences
     Videos   Reports Stats                                  across games                  Q When the Warriors’ 12-game            Evidence-provided test
                               Locate the first event
                                                                                              win streak ended, which shooting     Check answer correctness
                                 after the sequence
                                                                                              rate showed the largest increase
              Opus 5.5                                                                        over its season average, and
                               Analyze relevant                Compute averages                                                    Graph verification
                                                               from season statistics         by how much?                         Check analysis steps with code
                               events in the video

    Exploration Results                                                                    A Three-point attempt rate,
                                                        A   Answer
                                                                                                                                   Human review
     Analytical tasks                                                                         10 percentage points higher.
                                                                                                                                   Check clarity and diversity
     Supporting evidence              Compare metrics across time scales



Figure 5. VCI benchmark construction and validation. In corpus exploration, Claude Opus 5.5 writes and runs code over the event
logs, reports, and statistics of many games, carries out concrete analyses, and records each result with the records that support it. It then
connects these findings into an analysis graph and formulates a question that requires the connected analyses. Validation (Supp. Sec. B)
removes questions answerable without the corpus, checks the answer against an independently derived one, verifies each analysis step by
executing code, and ends with human review of clarity and diversity.

intermediate analysis, and earlier-season evidence may also                             establish, not player names, raw fields, wording, answer for-
be used. The agent must identify the analysis that requires                             mat, or evidence source alone. Figure 6 shows the prompt.
the new-season evidence and explain this dependency in                                  The following paragraphs describe each dimension’s cate-
the answer derivation. The instructions discourage cross-                               gories.
season comparisons added solely to satisfy this condition.
                                                                                        Evidence structure. Evidence structure describes what
Corpus-wide counts, rankings, and comparisons use the
                                                                                        evidence an analysis needs and how that evidence is spread
records actually available in the expanded corpus.
                                                                                        across the corpus. It captures the demands of gathering ev-
Other evaluation settings. The unseen-sport setting                                     idence, separately from the analysis performed on it. It has
reuses these target-sport test questions as defined in Sec-                             four aspects. Source is the type of record, scope is the range
tion 3.2. Supp. Sec. C.5 details system adaptation. Ques-                               of the investigation, granularity is the unit of evidence in-
tion construction and validation use ground-truth evidence.                             spected, and dispersion is how far apart the required pieces
Generated-description evaluation follows the setting in Sec-                            lie. Table 7 lists the categories for each aspect. Annota-
tion 3.2. It replaces the event descriptions while preserving                           tions are assigned to individual analyses rather than only
the resulting questions and answers. Supp. Sec. C.1 speci-                              to the final question, because the required evidence can
fies the video model and generation settings.                                           change within one question. In Figure 11, a report identifies
                                                                                        a comeback before individual goal descriptions establish a
A.2. Analytical Question Taxonomy                                                       shared visual attribute. An analysis that combines earlier
Staged construction. Creating an analytical question re-                                results is annotated with the evidence behind all of them.
quires exploring the corpus to find what can be analyzed                                Scope and granularity are annotated separately. A season-
and with which evidence. Doing this from scratch for ev-                                wide investigation can require individual events, while a
ery question is costly and leaves less effort for composing                             single-game investigation can require evidence from sep-
the question itself. We therefore separate taxonomy explo-                              arated video segments.
ration from question construction. The first stage defines
                                                                                        Analysis types and subtypes. An analysis type describes
categories along the dimensions in Section 3.2, deriving
                                                                                        what an analysis must establish from its evidence, such as
the analysis types from the corpus. Question construction
                                                                                        a count, a ranking, or a change over time. Evidence struc-
(Supp. Sec. A.3) then uses these categories to guide its ex-
                                                                                        ture describes what is gathered, and the analysis type de-
ploration and records the analyses and evidence each ques-
                                                                                        scribes what is done with it. Types are shared across sports,
tion requires, which lets curation track coverage.
                                                                                        while subtypes specify more concrete tasks and can differ
Taxonomy exploration. The agent explores entities, re-                                  by sport. The taxonomy contains 22 types, with 186 sub-
port facts, statistics, event sequences, and game-state                                 types for basketball and 185 each for soccer and hockey.
changes across games, generalizing concrete observations                                Table 8 lists all 22 types with example subtypes, and the
into recurring information needs. For example, a particular                             full list of subtypes is released with the benchmark. For ex-
score transition becomes a lead change. Repeated explo-                                 ample, aggregation subtypes include counting distinct enti-
ration and human review add missing categories and merge                                ties, totaling quantities, calculating proportions, and aggre-
overlapping ones. Categories reflect what an analysis must                              gating within a condition or group. Reconstructing a score


                                                                                  3
progression and reconstructing a player’s participation over         prompt that covers this step, graph construction, and the ini-
time are different subtypes of state reconstruction. Mov-            tial question.
ing from one game to many games changes the scope rather
than creating a new subtype.                                         Analysis graph construction. The analyses from corpus
                                                                     exploration are then connected into an analysis graph. Each
Composition. Composition describes how the analyses in               node is an analysis that produces a concrete result, anno-
a question depend on one another. Evidence structure and             tated with its analysis type and evidence structure, and an
analysis type characterize each analysis, whereas composi-           edge indicates that one result is required to carry out an-
tion characterizes how their results combine to reach the            other. The graph ends in a single analysis whose result is
answer. We record it as an analysis graph, in which an               the answer. An earlier result can determine a later analysis’s
edge indicates that one analysis requires the result of an-          target entity, candidate set, comparison group, time inter-
other. Dependencies take two main forms. An intermediate             val, condition, or input quantity, and several independent re-
result can restrict the evidence examined next or supply a           sults can be combined. Only the analyses and dependencies
quantity for a later calculation, and separate branches can          needed to resolve the problem are kept. Each dependency
establish quantities that are later compared. A recorded de-         records how the earlier result determines the later analy-
pendency must be necessary to resolve the problem. Several           sis. For a broad or exhaustive search, it also records the
unrelated facts about the same game do not form a com-               evidence searched and the operation, so that validation can
posed task merely because they can be listed together. The           recheck the result over all qualifying cases (Supp. Sec. B).
construction instructions therefore require the agent to ex-
plain which earlier findings each analysis needs, rather than        Question and answer formulation. The question is then
treating the number of steps as the composition.                     written from the completed graph (Section 3.2). It states the
                                                                     sporting situation and the conditions that define the prob-
Coverage in the final questions. Tables 9 and 10 show                lem, asks only for the final target, and keeps intermediate
how the 2,100 questions cover the taxonomy. The first                results hidden. The answer is one coherent result, such as
counts the analysis types used for each sport and reports the        a number, an entity, a small set, an ordered sequence, or a
size and depth of the analysis graphs, and the second gives          before-and-after change, while supporting findings and cal-
the percentages for source, scope, granularity, and disper-          culations remain in the answer derivation, which is stored
sion. A question counts toward every category required by            separately for validation. A separate revision step then
any of its analyses. For example, a question that looks up           rewrites the question to read naturally, without changing the
a report and then compares events counts toward the cate-            supporting graph, evidence, or answer. Figure 8 shows the
gories of both steps.                                                prompt for this revision.
A.3. Question Construction                                           A.4. Generation Prompts and Examples
This stage builds each question using the categories defined         Figures 6–8 show the prompts for taxonomy exploration,
in Supp. Sec. A.2, following the analysis-graph procedure            analysis construction, and question revision, in the order
in Section 3.2. We use Claude Opus 5.5 as the agent to               they are used. The additional-season generation condition
explore the corpus and carry out concrete analyses, connect          supplements these instructions with the evidence-necessity
the analyses a question needs into an analysis graph, and            requirements described in Supp. Sec. A.1. Figures 9–11
write the question and answer from that graph. The graph             give final benchmark questions, answers, analyses, and de-
and its recorded evidence are kept with each question for            pendencies. The prompts in this supplement omit file paths,
validation (Supp. Sec. B).                                           tool-specific identifiers, and long output schemas, and keep
                                                                     the instructions to the model.
Corpus exploration. The agent receives the corpus and                   The examples cover different combinations of the di-
the taxonomy. Unlike taxonomy exploration, which iden-               mensions in Supp. Sec. A.2, as described in their cap-
tifies the kinds of analysis the corpus supports, this explo-        tions. Table 11 adds questions from all three sports and
ration carries out concrete analyses and records their results       from single-game to corpus-wide scopes, including ques-
and supporting evidence. It moves between programmatic               tions that depend on visual attributes recorded in the event
exploration across many records and inspection of individ-           descriptions and questions that test a claim from a game re-
ual records, and follows promising observations into related         port or a common belief against the records.
records before committing to a problem. Figure 7 shows the




                                                                 4
Table 7. Evidence structure. Each analysis is annotated along four aspects. Source is the type of record that provides the evidence, scope
is the range of the investigation, granularity is the unit of evidence inspected, and dispersion is how far apart the required pieces of
evidence lie in the corpus. Each source stores its records line by line, and a cluster is a run of adjacent lines in one source, such as
consecutive events in a game log or neighboring sentences in a report. Video evidence is accessed through the timestamped event
descriptions of each clip.


Aspect         Category                 Description


Source         Video                    Fine-grained evidence about actions, participants, event order, and the circumstances of a play.

               Reports                  Narrative evidence about games, events, participants, and surrounding circumstances.

               Statistics               Structured quantitative records about players and teams.


Scope          Single-game              The investigation is bounded to one game.

               Multi-game               The investigation requires evidence from multiple games, without treating an entire season as the
                                        unit of analysis.

               Season                   The investigation or conclusion concerns a season.

               Corpus-wide              The investigation ranges across the available corpus rather than a previously identified game, sub-
                                        set, or single season.


Granularity    Clip                     A short video segment containing one or more nearby events.

               Event                    An individual play or recorded action.

               Possession               A connected sequence of actions during a possession.

               Period                   A quarter, half, or period, including overtime, depending on the sport.

               Game                     A game considered as a unit of evidence or analysis.

               Season                   A season-level record, pattern, or aggregate.


Dispersion     Localized                The required evidence lies within one compact region of the corpus.

               Clustered                Multiple pieces of evidence remain within one coherent local cluster.

               Distributed              Evidence must be gathered from distinct, separated clusters.

               Widely dispersed         Evidence spans clusters broadly separated across a substantial part of the relevant season or corpus.




                                                                    5
Table 8. Analysis types and example subtypes. The 22 types describe the kinds of analysis supported by the corpus. Subtypes specify
more concrete analytical tasks within each type. The taxonomy has 186 subtypes for basketball and 185 each for soccer and hockey, and
the table lists examples.

Analysis type                           Description                                          Example subtypes

Aggregation / Quantification            Combine observations into quantitative               The total number of shots; the share that
                                        summaries.                                           scored.
Anomaly / Exception Detection           Identify cases that depart from a relevant pattern   An unusually high score; a rare sequence of
                                        or comparison group.                                 events.
Association / Conditional Pattern       Examine co-occurrence and conditional                How often an action was followed by a goal.
Analysis                                relationships without assuming causation.
Causal / Explanatory Reasoning          Recover an explanation when the corpus provides A coach’s stated reason for a loss; an
                                        an explicit basis for it.                       injury’s reported effect on a team.
Classification / Typing                 Determine which meaningful category describes        Left- versus right-handed shots.
                                        an item or case.
Comparison / Ranking                    Compare cases or order them under a stated           Players ranked by the number of points they
                                        criterion.                                           scored.
Derived Computation                     Compute information not directly stated in the       Points scored per minute played.
                                        records.
Discovery / Identification              Identify an initially unknown entity, game, event, A player identified from a description.
                                        segment, or record from descriptive evidence.
Distribution / Variability              Describe how observations are spread,                How much a player’s scoring varied across
Characterization                        concentrated, or variable.                           games.
Enumeration / Set Recovery              Recover all items satisfying a condition.            All games in which a team came from
                                                                                             behind to win.
Evidence Sufficiency / Missingness      Determine whether the available evidence is          Whether the records cover all relevant
                                        complete and reliable enough to support a            games.
                                        conclusion.
Factual Understanding                   Establish a concrete fact about an event,          Who made a pass; how many points a player
                                        participant, game, season, or surrounding context. scored.
Grouping / Similarity / Archetype       Discover similar cases and recurring patterns        Players with similar scoring and passing
Discovery                               without requiring predefined categories.             patterns.
Provenance / Evidence Attribution       Trace a fact to its supporting record, entity, event, Which report supports a claim; who made a
                                        or speaker.                                           quoted statement.
Reconciliation                          Resolve duplicate, partial, or differently           Whether two records describe the same
                                        described records into a coherent account.           player or event.
Relational Understanding                Identify relationships among entities, events,       Who passed to whom; which team a player
                                        game states, and contextual facts.                   belonged to.
Sequence / Episode Understanding        Determine how events form a connected episode        How a team went from losing to taking the
                                        or recurring sequence.                               lead.
Situational / Spatial Understanding     Determine the location and local circumstances       Where a shot was taken; whether a defender
                                        of an event.                                         was nearby.
State Reconstruction                    Recover an evolving state from observations          How the score and leading team changed
                                        across time or records.                              during a game.
Temporal Understanding                  Determine when events occur and how their            The order of two events; the time between
                                        times are related.                                   them.
Trend / Change Detection                Identify changes, shifts, or reversals over time.    How a player’s scoring changed from game
                                                                                             to game.
Verification                            Determine whether the evidence supports a claim. Whether a reported event occurred or a
                                                                                         claimed total is correct.




                                                                   6
Table 9. Analysis types in the final VCI questions. Each column covers 700 questions. A question is counted once for each type used by
at least one of its analyses, so the counts are not mutually exclusive. Graph depth is the number of analyses on the longest directed path,
including its first and last analyses.

             Analysis type                                                           Basketball        Soccer         Hockey
             Aggregation / Quantification                                                  397            363             314
             Anomaly / Exception Detection                                                  11             16              12
             Association / Conditional Pattern Analysis                                     22             36              15
             Causal / Explanatory Reasoning                                                  7             37              29
             Classification / Typing                                                       121            168             132
             Comparison / Ranking                                                          326            316             271
             Derived Computation                                                           174            209              97
             Discovery / Identification                                                    258             96             211
             Distribution / Variability Characterization                                    64             25              15
             Enumeration / Set Recovery                                                    423            457             482
             Evidence Sufficiency / Missingness                                              4              7              35
             Factual Understanding                                                         218            211             209
             Grouping / Similarity / Archetype Discovery                                     9             17              13
             Provenance / Evidence Attribution                                               3              8              16
             Reconciliation                                                                 17             11              16
             Relational Understanding                                                      161            167             285
             Sequence / Episode Understanding                                               89            177             107
             Situational / Spatial Understanding                                            33             52              39
             State Reconstruction                                                          168            200             165
             Temporal Understanding                                                        135            114             166
             Trend / Change Detection                                                      131            138             156
             Verification                                                                   12              9              24
             Mean analyses per question                                                    5.82          5.94            5.93
             Mean graph depth                                                              4.13          4.10            4.13



Table 10. Evidence structure in the final VCI questions. Values are percentages of the 700 questions for each sport. A category is
counted when at least one analysis uses evidence of that kind, and the same fact can appear in several sources. A question can combine
categories within the same aspect. Video evidence is accessed through event descriptions.

                          Aspect              Category                  Basketball       Soccer         Hockey
                          Source              Video                          86.3           69.0           84.0
                                              Reports                        58.7           22.9           64.3
                                              Statistics                     37.0           48.4           37.1
                          Scope               Single-game                    71.0           47.9           64.0
                                              Multi-game                     43.6           33.7           45.6
                                              Season                         25.9           31.4           29.7
                                              Corpus-wide                    32.0           49.0           42.6
                          Granularity         Clip                            5.7            7.6            6.0
                                              Event                          58.4           59.6           75.1
                                              Possession                     14.9           26.6            8.6
                                              Period                         31.1           20.9           22.4
                                              Game                           77.1           67.0           81.4
                                              Season                         24.6           40.7           33.1
                          Dispersion          Localized                      56.3           37.1           56.1
                                              Clustered                      37.9           29.1           32.4
                                              Distributed                    59.9           49.3           56.4
                                              Widely dispersed               44.0           69.3           65.4


                                                                    7
  Taxonomy exploration
  Inputs

    • Corpus root: {CORPUS_ROOT}
    • Output root: {OUTPUT_ROOT}

  Task

  Examine multiple games across event descriptions, reports, and statistics to identify the information and
  analytical tasks that the corpus supports. Consider entities and their relationships, facts described in reports,
  quantities that can be recovered or computed, event patterns and sequences, and changes in game state, across
  both nearby events and evidence separated by longer intervals.

  Generalize concrete examples into broad analysis types and subtypes that distinguish the specific aspects
  analyzed. Do not treat individual names, game-specific values, or raw field names as categories. Distinguish
  analytical tasks by what must be understood or determined, rather than by wording, answer format, or evidence
  source alone.

  Continue exploring additional games to identify missing categories and consolidate overlapping ones.

  Output

  Save the taxonomy under the output root, with a definition for each analysis type and for each of its subtypes.

Figure 6. Taxonomy exploration prompt. The agent identifies and refines analysis types and subtypes by examining evidence across
games.

  Analysis construction
  You are generating grounded analytical questions over a {SPORT} corpus.

  1. Inputs

    • Corpus root: {CORPUS_ROOT}
    • Analysis types and subtypes (Supp. Sec. A.2): {ANALYSIS_TAXONOMY}
    • Evidence structure definitions (Table 7): {EVIDENCE_STRUCTURE}
    • Output root: {OUTPUT_ROOT}

  2. Overall generation objective

  Generate diverse, grounded analytical tasks through broad exploration of the corpus, prioritizing the quality of
  each task over the number produced. Each task should be a coherent research problem whose answer is worth
  discovering and whose information requirements form genuine dependencies.

  3. Analysis types, subtypes, and evidence structure

  Assign each analysis an analysis type and subtype from the supplied definitions, and annotate its evidence with
  source, scope, granularity, and dispersion according to the evidence it actually requires. These annotations
  describe each analysis’s evidence needs and do not prescribe its position in the analysis graph.

  4. Corpus exploration and problem discovery

  Explore the corpus before committing to a research problem, moving between programmatic exploration
  and contextual inspection rather than relying predominantly on one mode. Follow promising observations
  into related records and analyses. Observations need not already constitute a complete question. From them,
  formulate one coherent inquiry whose findings matter together in resolving it. Do not manufacture a problem
  merely to fit a category or a fixed question template.



                                                                 8
  Analysis construction (continued)
  5. Analysis graph construction

  A node represents an analysis that produces a concrete result. An edge X → Y means that the result of X is
  required to carry out Y . The graph must end in one final analysis whose result is the answer, and each result
  must be grounded in corpus evidence or earlier results.

  Seek varied dependencies. An earlier result may determine a later analysis’s target entity or event, candidate
  set, comparison group, time interval, condition, input quantity, or interpretation, and several independently
  obtained results may need to be combined. Retain only analyses and dependencies needed to resolve the
  problem. Do not add background facts, redundant checks, or unnecessary analyses merely to enlarge the graph.

  6. Question and answer requirements

  Write a direct question that states the sporting situation and the conditions needed to define the problem, then
  asks only for the final analytical target. Keep key intermediate results and solution steps hidden, and do not
  reveal a small set of candidate answers that allows the question to be answered without resolving the evidence.

  The answer must contain one coherent result. Valid forms include a number, entity, category, a small set or
  pair whose members jointly form one result, an ordered sequence, a before-and-after change, or a concise
  proposition. A single sentence is not sufficient if it bundles independently reportable answers. Keep supporting
  findings, calculations, and explanatory detail in the answer derivation rather than in the final answer.

  7. Evidence and output records

  Save structured JSON records under the output root. Each record contains the question, answer, answer
  derivation, and analysis graph. Each node records its analysis, analysis type and subtype, evidence structure,
  result, and supporting evidence references. Each edge records which earlier result is required and why. For a
  broad or exhaustive search, the node also records the evidence set searched and the operation applied. Keep
  enough detail to check each analysis result and the final answer against the corpus.

  8. Diversity across tasks

  Seek substantively different research problems by varying the phenomena, evidence requirements,
  investigation scopes, relationships among findings, and final information targets. Changing only names, dates,
  thresholds, or wording provides weaker diversity. Let answer forms emerge from the research problems rather
  than choosing a desired answer value first or forcing uniform coverage of answer categories.

Figure 7. Analysis construction prompt. The agent explores the corpus, records each analysis with its result, supporting evidence, and
dependencies in an analysis graph, and writes an initial question and answer from the graph.




                                                                   9
  Question revision
  Revise the supplied analytical QA item so that its question reads like a natural question asked by a person. The
  analytical task is already fixed. Change only the question wording, and preserve the answer and all supporting
  analysis records. The revised question must define the same problem and require the same analyses.

  1. Natural and self-contained wording

  Use ordinary language about the underlying sport. Prefer direct wording that is easy to parse and focuses on the
  information sought rather than the mechanics of solving the task. Do not shorten a question merely for brevity.

  2. Describe the sporting situation

  Describe the events and participants rather than the dataset, storage format, or annotation system. Avoid
  references to fields, tags, rows, identifiers, or facts being “logged” or “recorded,” unless provenance,
  disagreement, or missing evidence is itself part of what the question asks.

  3. Keep the analysis process hidden

  Express the information need rather than a sequence of research operations. Convert instructions such as
  searching, reconstructing, or determining one thing before another into the conditions they represent. Keep
  key intermediate results hidden, retaining one only when it is needed as natural context to identify the intended
  situation.

  4. Preserve discriminative context

  Keep information that identifies the intended situation, defines the scope, or establishes a qualifying or
  comparison condition, and remove repetition or details that merely reveal the solution path. An exact date
  or final score may be redundant when the question already identifies a distinctive performance, matchup, or
  milestone, but a date, score, margin, or time that defines the task must stay. Do not invent new clues or make the
  question cryptic or ambiguous.

  5. Make the requested answer clear

  The required answer should follow naturally from the question. Preserve the intended referent, qualifying and
  comparison conditions, number of requested items, and relationships among answer components.

  Make the smallest change needed, and leave the question unchanged if it already satisfies these requirements.

Figure 8. Question revision prompt. The model revises question wording while preserving the analytical task, supporting analyses, and
answer.




                                                                 10
  Basketball example: linking team changes with scoring records
  Question. From 2018–19 through 2021–22, among players who changed teams during a season and scored for
  both teams in games between them, who had the largest increase in total points after the move?

  Answer. Harrison Barnes.

  Evidence. Player appearances and scoring statistics across four basketball seasons.

   1. Recover team histories. Across all 2,657 games, identify the teams each player represented within each
      season and order them by the player’s first dated appearance for each team. Harrison Barnes played for
      Dallas before Sacramento in 2018–19.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

   2. Group scoring records. Total each player’s points by season, team, and opponent. Barnes’s records contain
      15 points for Dallas against Sacramento and 34 for Sacramento against Dallas.
      Evidence structure: Statistics, Corpus-wide, Game, Widely dispersed

   3. Identify qualifying cases. Combine the team histories and scoring records. Retain player–season team
      pairings in which the player represented both teams and scored for each side in games between them that
      season. There are 27 qualifying cases.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

   4. Total points before the move. For each qualifying case, sum the player’s points against the later team while
      representing the earlier team. Barnes scored 15 points for Dallas against Sacramento.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

   5. Total points after the move. Sum the player’s points against the earlier team while representing the later
      team. Barnes scored 16 and 18 points for Sacramento against Dallas, totaling 34.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

   6. Calculate the increases. Subtract the earlier-team total from the later-team total for all 27 cases. Barnes’s
      increase is 34 − 15 = 19 points.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

   7. Find the largest increase. Rank the increases. Barnes’s 19-point increase is uniquely largest. Greg Monroe
      is next with 17.
      Evidence structure: Statistics, Corpus-wide, Season, Widely dispersed

  Composition. Analyses 1 and 2 independently recover team histories and scoring totals. Analysis 3 combines
  them to identify qualifying cases. Analyses 4 and 5 calculate the before- and after-move totals, which analysis 6
  uses to compute increases. Analysis 7 ranks those increases.

Figure 9. Basketball question and supporting analyses. Two independent corpus-wide results are combined before chained calculations
and a ranking. Each analysis lists its evidence structure as source, scope, granularity, and dispersion (Table 7).




                                                                11
  Soccer example: comparing conditional outcomes
  Question. Across three seasons of Premier League and LaLiga footage, how did the win rate for the team that
  scored first change in matches where the opponent later took the lead, compared with first scorers overall?

  Answer. It fell to about an eighth, roughly 8% compared with roughly 63%.

  Evidence. Goal sequences and final scores for 391 matches from 2021–22 through 2023–24.

   1. Reconstruct score sequences. Order the goals in each match and track the running score, including goals
      credited to the opposing team. All 391 reconstructed sequences match their final scores.
      Evidence structure: Video, Corpus-wide, Game, Widely dispersed

   2. Establish the overall win rate. Of the 370 matches with at least one goal, the first-scoring team wins 234
      (63.2%), draws 77, and loses 59. The remaining 21 matches are goalless.
      Evidence structure: Video, Corpus-wide, Game, Widely dispersed

   3. Find matches where both teams lead. Use the reconstructed sequences to identify 79 matches in which the
      opponent later takes the lead, comprising 62 in the Premier League and 17 in LaLiga.
      Evidence structure: Video, Corpus-wide, Game, Widely dispersed

   4. Determine the outcomes in this group. The first-scoring team wins 6 (7.6%), draws 14, and loses 59. In 72
      matches the lead changes hands only once. In seven, the first leader regains the lead. Six end in wins and
      Valladolid–Mallorca ends 3–3.
      Evidence structure: Video, Corpus-wide, Game, Widely dispersed

   5. Compare the win rates. Compare 6/79 with 234/370. Their ratio is approximately 0.12, so the conditional
      win rate is about an eighth of the overall first-scorer win rate.
      Evidence structure: Video, Corpus-wide, Game, Widely dispersed

  Composition. Analysis 1 supplies the score sequences used by analyses 2, 3, and 4. Analysis 3 identifies the
  qualifying matches whose outcomes analysis 4 examines. Analysis 5 compares the win rates from analyses 2
  and 4.

Figure 10. Soccer question and supporting analyses. One reconstructed score sequence supports the analyses that define and compare
the win rates. Evidence structure is listed as in Figure 9.




                                                                12
  Hockey example: linking a reported comeback with visual details
  Question. During Florida’s comeback from 4–0 down at Boston on November 12, 2019, what body position was
  Tuukka Rask in on all four goals?

  Answer. A split stance.

  Evidence. The game report identifies the comeback, and event descriptions record the goalkeeper’s position on
  each goal.

   1. Identify the comeback. Read the report to identify Florida’s four-goal third-period comeback from 4–0 to
      4–4, the largest in club history.
      Evidence structure: Reports, Single-game, Period, Clustered

   2. Recover all four goals. Identify the goals within that comeback. Aaron Ekblad, Frank Vatrano, Mike
      Hoffman, and Keith Yandle score in that order.
      Evidence structure: Video, Single-game, Event, Distributed

   3. Inspect the first goal. Read the event description for Ekblad’s goal. Rask is in a split stance.
      Evidence structure: Video, Single-game, Clip, Localized

   4. Inspect the second goal. Read the event description for Vatrano’s goal. Rask is in a split stance.
      Evidence structure: Video, Single-game, Clip, Localized

   5. Inspect the third goal. Read the event description for Hoffman’s goal. Rask is in a split stance.
      Evidence structure: Video, Single-game, Clip, Localized

   6. Inspect the tying goal. Read the event description for Yandle’s goal. Rask is in a split stance.
      Evidence structure: Video, Single-game, Clip, Localized

   7. Identify the common position. Compare the four findings. A split stance is common to all four goals.
      Evidence structure: Video, Single-game, Period, Distributed

  Composition. Analysis 1 defines the comeback, and analysis 2 identifies its four goals. Analyses 3–6 inspect
  those goals independently, and analysis 7 combines their findings to identify the position shared by all four.

Figure 11. Hockey question and supporting analyses. A game report defines the comeback, which limits the goals and clips inspected
for the goalkeeper’s position. Evidence structure is listed as in Figure 9.




                                                                13
Table 11. Additional VCI questions. The questions span the three sports, with evidence ranging from a single game to the full corpus.
Several depend on visual attributes recorded in the event descriptions, such as the shooting hand, defensive pressure, body part, and shot
type.

 Sport         Question                                                                                 Answer

 Basketball    In Alex Caruso’s return against Cleveland on March 12, 2022, what fraction of his        2 of 4 (50%)
               steals led directly to a Bulls basket that he scored or assisted?

               During the Knicks’ closing 13–1 run against the Lakers on March 17, 2019, what did       Right-handed and contested
               all four of LeBron James’s field-goal attempts have in common in shooting hand and
               defensive pressure?

               Khris Middleton’s two highest-scoring games of 2019–20 came against the same             9
               opponent. How many three-pointers did he make in those two games combined?

               From 2018–19 through 2021–22, which court area shows the largest drop in                 Low post
               field-goal percentage on contested attempts relative to uncontested ones?

               After beating Sacramento with a left-handed layup in the final seconds, JJ Redick        Left: 8 of 13 (62%); right: 27 of
               said he practices off-hand layups before shootarounds. That season, how did his          58 (47%)
               restricted-area shooting with his left hand compare with his right?

 Soccer        Brighton beat Bournemouth 1–0 in February 2023 on Kaoru Mitoma’s late header.            Pascal Groß
               Who was playing left-back for Brighton when Mitoma scored?

               Darwin Núñez hit the woodwork four times in Liverpool’s January 2024 win over          Right foot three times, head once
               Chelsea. Which body parts did he use on those four attempts?

               In the available 2023–24 Premier League footage, how did Chris Wood finish the five      Four left-footed finishes and one
               goals assisted by Anthony Elanga?                                                        header

               In the available Premier League footage, how did the rate of dissent cards per match     0.18 → 0.45 → 0.13
               change from 2022–23 to 2023–24 and to 2024–25 through March 16, 2025?

               Premier League match reports from 2021–22 to 2023–24 often say that a result put a       About 70% (16 of 23)
               manager under pressure, or added to or eased that pressure. What share of the
               managers described this way left their clubs before the end of the same season?

 Hockey        In Boston’s January 13, 2022 win over Philadelphia, in what order did David              Goal, goal, interference,
               Pastrnak’s goals and penalties occur?                                                    roughing, goal

               Timo Meier scored twice on plays where MacKenzie Weegar was at fault, against            Backhand, then slapshot
               Florida in February 2020 and against Calgary in December 2022. What shot did
               Meier use on each goal?

               In November 2022, Marc-André Fleury set an NHL record with a regular-season             Columbus Blue Jackets
               shutout against his 28th different opponent. Which team became the 29th?

               From 2019–20 through 2022–23, which goalie recorded a shutout in a game in which         Mackenzie Blackwood
               he also assisted on a regulation goal shown in the footage?

               A goal in the final minute of a period is often called a momentum swing. In the          Less often: 46% (223 of 484)
               available footage from 2019–20 through 2023–24, how often did a team that scored         versus 49% (4,034 of 8,182)
               in the final minute of the first or second period also score the next goal, compared
               with other first- and second-period goals, excluding empty-net goals?




                                                                    14
B. VCI Benchmark Validation                                             Table 12. Questions remaining after each validation stage. The
                                                                        columns follow question-only testing (Q-only, Supp. Sec. B.2),
B.1. Validation Overview                                                evidence-provided answer validation (Answer, Supp. Sec. B.3),
                                                                        code-based analysis verification (Graph, Supp. Sec. B.4), and
The construction procedure in Supp. Sec. A produces 5,419               final curation, which selects 700 questions per sport (Supp.
candidate questions across the three sports. Because the                Sec. B.5).
questions and answers are generated automatically, each
candidate passes through four validation stages before se-                   Sport        Candidates   Q-only   Answer   Graph   Final
lection. Each stage targets a different way a question can
                                                                             Basketball       1,778     1,087    1,057     959    700
fail. Question-only testing removes questions that can be
                                                                             Soccer           1,750     1,037    1,007     996    700
answered without the corpus. Evidence-provided answer                        Hockey           1,891     1,385    1,302   1,121    700
validation checks that the answer can be derived indepen-
                                                                             Total            5,419     3,509    3,366   3,076   2,100
dently from the corpus. Code-based analysis verification
checks that every recorded analysis supports its result and
that no other answer fits the question. Review and final cu-              Question-only testing
ration check that the question is clear and contributes to a di-
verse benchmark. The second and third stages are comple-                  Answer the question directly and as accurately
mentary. An independently recovered answer tests whether                  as you can. Give your best answer, even if you
the question and evidence suffice without revealing the in-               are unsure. If you cannot give any answer, give
tended solution, whereas checking the graph tests whether                 UNKNOWN as the final answer.
that recorded solution is supported at every step rather than             Question: {QUESTION}
only at the final answer. Supp. Secs. B.2–B.5 describe the
four stages, which correspond to the validation panel of Fig-             End your reply with the final answer, in the form
ure 5. Table 12 gives the number of questions remaining                   the question asks for.
after each stage for each sport.
                                                                        Figure 12. Question-only testing prompt. The model answers
B.2. Question-Only Testing                                              without access to corpus evidence.
A question that a model can answer from prior knowledge
does not test corpus analysis. Question-only testing there-             Codex with GPT-5.6 each answer every question indepen-
fore checks whether a question can be answered without                  dently. Using agents from two providers keeps the check
consulting the corpus. Models receive only the question,                from depending on the strengths or blind spots of a single
without the reference answer, analysis graph, supporting                model. Each agent receives the question, supporting evi-
evidence, or access to the corpus or external tools. Fig-               dence pointers, and access to the corpus and its schema, but
ure 12 shows the testing prompt. Every question is an-                  not the reference answer or analysis graph. The pointers are
swered by each of Qwen3.5-122B-A10B [25], Gemma-4-                      the supporting-evidence references recorded in the analy-
31B [31], Claude Opus 5.5 [1], and GPT-5.6 [23]. The four               sis graph, given without the analyses or results attached to
models come from different families, two open-weight and                them, and identify records where the investigation can be-
two proprietary, and include Claude Opus 5.5, which gen-                gin. The agent can also search other records, compare evi-
erates the questions, so that a question answerable from the            dence, and perform computations as needed, so the pointers
prior knowledge of any of them, including the generating                reduce the work of locating relevant records without sup-
model, is flagged.                                                      plying the intended answer or prescribing the sequence of
    Qwen3.5-122B-A10B and GPT-5.6 each grade every re-                  analyses. Figure 13 shows the agent prompt.
sponse against the reference answer for semantic equiva-                    Claude Opus 5.5 and GPT-5.6 each grade both derived
lence. A matching response must recover all facts requested             answers against the reference answer for semantic equiva-
by the question. Matching only the direction of a quantita-             lence. Agreement requires a complete answer, including the
tive change is insufficient. If either grader finds a matching          entities, values, and qualifications requested by the ques-
answer from any model, the question is marked for review.               tion. If either agent’s answer disagrees with the reference
Reviewers (Supp. Sec. B.5) drop it when they confirm that               under either grader, or either agent marks its answer uncer-
it is answerable without corpus evidence. This stage retains            tain, the question is marked for review. Reviewers drop it
3,509 of 5,419 questions and removes 1,910 (35.2%).                     when they confirm a genuine problem with the question or
                                                                        its reference answer. When the review finds the reference
B.3. Evidence-Provided Answer Validation                                answer correct and the disagreement caused by an agent’s
This stage checks whether an independent agent can derive               error, the question is kept. This stage retains 3,366 of 3,509
the reference answer from the corpus. Claude Opus 5.5 and               questions and removes 143 (4.1%).


                                                                   15
  Evidence-provided answer validation
  Task

  Answer a batch of {SPORT} research questions using only the provided corpus. Each question comes with
  evidence pointers. Treat them as starting points rather than complete evidence, and investigate further through
  search, comparison, aggregation, or cross-checking whenever this could resolve the question. Handle each
  question as an independent research task.

  Inputs

    • Questions with item IDs and evidence pointers: {INPUT}
    • Corpus with its schema: {CORPUS}

  Output

  For each item, return its ID, answer, confidence, a brief explanation of how the answer was determined, and any
  issue that materially affected the investigation.

  Mark confidence as CONFIDENT when the corpus supports the answer reliably, and as UNCERTAIN only if no
  single answer can be determined after investigating the relevant evidence. Keep the answer concise, but include
  every detail needed to fully answer the question.

Figure 13. Evidence-provided answer validation prompt. Two independent agents each investigate the corpus from supplied evidence
pointers, without seeing the reference answer or analysis graph.

B.4. Code-Based Analysis Verification                                   conflicting evidence, or a result that cannot be settled reli-
                                                                        ably, the question is marked for review. Reviewers drop it
Agreement on the final answer does not show that each in-
                                                                        when they confirm the reported problem. This stage retains
termediate analysis is correct or that no other answer is pos-
                                                                        3,076 of 3,366 questions and removes 290 (8.6%).
sible. Because each answer results from a chain of depen-
dent analyses, an error at any step, or a second candidate              B.5. Review and Final Curation
that meets the same conditions, can change it. This stage
                                                                        The automated stages check answerability and correctness,
therefore verifies every analysis in the question’s analysis
                                                                        but not whether a question is clear or whether the bench-
graph, from the first to the last, and serves as the main
                                                                        mark as a whole is diverse. Final selection therefore com-
safeguard for the uniqueness of the final answer under the
                                                                        bines stratified sampling with human review. For each sport,
recorded analyses. Ambiguity in the question’s wording can
                                                                        we sample questions from the validated pool by stratified
surface as a disagreement in Supp. Sec. B.3 and is judged in
                                                                        sampling over evidence structure, analysis type, and com-
the review in Supp. Sec. B.5. Claude Opus 5.5 and Codex
                                                                        position (Supp. Sec. A.2), which preserves coverage across
with GPT-5.6 each verify every graph independently, in de-
                                                                        all three.
pendency order. Each agent receives the question, reference
                                                                            The sampled questions are reviewed by two of the au-
answer, graph with its evidence pointers, and access to the
                                                                        thors, who have research experience in video understand-
corpus. For filtering, counting, aggregation, ranking, se-
                                                                        ing and video deep research. Each reviewer independently
quence reconstruction, or linking events, the agent writes
                                                                        examines every sampled question together with its answer,
and executes its own Python code to derive the result from
                                                                        analysis graph, and the findings from the preceding stages.
the corpus. Figure 14 shows the verification prompt.
                                                                        Reviewers revise questions whose wording can be clarified.
   For each analysis, the agent checks whether the evidence
                                                                        A question is removed when any reviewer finds a problem
supports the stored result and whether the stated operation
                                                                        that revising its wording cannot fix, such as inconsistency
determines a unique result. For selections such as a max-
                                                                        with its answer or supporting analyses, or semantic redun-
imum or minimum, it examines the full set of qualifying
                                                                        dancy with another sampled question. This selection uses
candidates and checks for ties under any specified tie rule,
                                                                        no results from the agents evaluated in the paper. Sampling
rather than only recomputing the value for the proposed an-
                                                                        continues within the same strata until 700 questions per
swer. A question passes directly when both agents verify
                                                                        sport pass this review, which selects 2,100 of the 3,076 val-
every analysis and find that the final result is uniquely deter-
                                                                        idated questions. Training, validation, and seen-corpus test
mined and agrees with the reference answer. If either agent
                                                                        splits are then sampled at random within the same strata.
reports an unsupported result, an unresolved tie, missing or


                                                                   16
  Code-based analysis verification
  Task

  Verify a batch of stored {SPORT} questions using only the provided corpus. Each item gives a question, its
  answer, and the analysis graph that produced the answer. The graph consists of nodes, each stating an operation
  and its result, connected by the inputs each node uses. For every node, check whether its stored result is
  supported by the corpus and by the verified outputs of its input nodes, and whether its operation determines
  that one result. Handle each item as an independent task.

  Inputs

    • Questions with their answers, analysis graphs, and evidence pointers: {INPUT}
    • Corpus with its schema: {CORPUS}

  Evidence pointers are starting points, not necessarily the complete evidence a node needs.

  Verification

   1. Verify the nodes in dependency order, using the verified outputs of each node’s input nodes as its inputs.
   2. Check each node under its stated operation and evidence scope, without looking for alternative
      interpretations of the operation or question.
   3. Check a result directly against the corpus evidence and verified inputs where possible. When an operation
      must be rebuilt, write and run a Python program that computes the result. Derive every result rather than
      copying values from the stored result.
   4. Check whether every claim in the stored result is supported and whether the operation determines one
      result. Where uniqueness is in question, output the full candidate table, ranking, or qualifying set, and apply
      any stated tie rule.
   5. Flag missing evidence, material conflicts, or judgments that cannot be settled reliably. A failed analysis
      cannot serve as a verified input.
   6. For the final analysis, also check whether the verified result matches the reference answer. Exact wording
      need not match.

  Output

  For each node, record the verification method, the inputs and evidence used, the derived result, whether the
  stored result is supported and unique, and any unresolved issue. For the graph, report the final verified result
  and whether it matches the reference answer.

Figure 14. Code-based analysis verification prompt. Two independent agents each check every analysis result and its dependencies
against corpus evidence, writing and running their own code wherever a result must be recomputed.




                                                                17
C. Implementation and Experimental Details                            Video description generation
C.1. Models and Execution Settings                                    Input

Models. The primary coding and retrieval agents use                   {VIDEO_FRAMES}
Qwen3.6-35B-A3B [26]. Additional coding-agent evalua-
tions use Qwen3.8-27B [27] and GPT-5.6 sol [23], referred             Instruction
to as GPT-5.6 below. VCC uses Claude Opus 5.5 [1] to pro-             Write a detailed caption of the sports video clip,
pose changes. Experimental answers are graded by a sepa-              describing the key actions, events, and the final
rate Qwen3.6-35B-A3B judge with its own grading prompt
                                                                      outcome.
(Supp. Sec. C.6). The retrieval agent uses BGE-M3 [3]
for text embeddings and Qwen3-VL-8B-Thinking [2] for its
                                                                    Figure 15. Video description generation prompt.
question-answering tools, which read the retrieved descrip-         LLaVA-Video receives sampled video frames and generates a
tions or documents (Supp. Sec. C.2).                                description of the actions and outcome.

Decoding settings. Unless otherwise stated, agents have
                                                                    Input tokens include the context supplied again in each re-
a limit of 40 turns per question. Qwen agents use temper-
                                                                    quest, including earlier tool outputs that remain in the con-
ature 0, seed 42, and a maximum of 10,000 output tokens
                                                                    versation. This metric measures calls to the answering
per response, including a thinking budget of 9,000 tokens.
                                                                    agent. Tokens used by the answer judge, video model, com-
GPT-5.6 uses medium reasoning effort and a maximum of
                                                                    pilation proposer, or separate models inside QA tools are
32,000 output tokens per response. Claude Opus 5.5 uses
                                                                    not added to it. Turns and tokens are averaged over all eval-
high effort during compilation. The QA tools use Qwen3-
                                                                    uated questions using the same denominator as accuracy.
VL-8B-Thinking with temperature 0, a context window of
32,768 tokens, and a maximum of 4,096 output tokens per             Execution environment. Open-weight models are served
response, including a thinking budget of 3,000 tokens. The          locally through vLLM [12], while GPT-5.6 and Claude
answer judge uses temperature 0, seed 42, and a maximum             Opus 5.5 are accessed through their respective services.
of 4,096 output tokens. Figure 25 shows the judge prompt.           The main local experiments use nodes with eight NVIDIA
                                                                    A6000 GPUs, 32 CPU cores, and 256 GB of memory. The
Video description model. For generated descriptions, we             Qwen3.6 agent server uses four-way tensor parallelism and
reuse the sports-fine-tuned LLaVA-Video-7B-Qwen2 [43]               a context window of 262,144 tokens.
checkpoint from SVI-Bench [24]. It is jointly fine-tuned
on 280,000 structured play descriptions and 300,000 fine-           C.2. Coding and Retrieval Agents
grained video question–answer examples. The descrip-                Agent execution. Both agents follow a ReAct [36] loop.
tion data contain 100,000 basketball, 80,000 soccer, and            They select an action, receive its result, and use the accu-
100,000 hockey examples, while the QA data contain                  mulated evidence to choose the next action or answer the
100,000 examples per sport. Fine-tuning updates the vision          question. The initial implementations execute one tool call
encoder, multimodal projector, and language model for one           per turn. Each question starts a new conversation, without
epoch with a learning rate of 10−5 . LLaVA-Video is fine-           retaining observations from earlier questions. After compi-
tuned on a different video split from the one used for the          lation, only the selected representation, tools, and strategies
VCI corpus.                                                         persist across questions. The system prompt specifies the
   During caption generation, we uniformly sample 16                research instructions, describes the available corpus, and
frames per clip and use FP16 inference with greedy decod-           provides the answer format. Tool interfaces are supplied
ing and a maximum of 4,096 new tokens. The model re-                separately as function schemas. Execution ends when the
ceives the prompt in Figure 15 through its qwen 1 5 con-            agent returns a final answer or reaches its turn budget.
versation template. The {VIDEO FRAMES} placeholder
denotes the 16 sampled frames supplied as the video input.          Coding agent. The coding agent accesses the corpus
   Both description settings use the same clip metadata,            through a read-only shell whose working directory is the
such as the game and the time span of each clip, taken from         corpus root. It can inspect directories, search file contents,
the ground truth. Only the description text differs between         parse records, and combine commands to perform compu-
the two settings. Descriptions are generated before com-            tations. For example, it can use grep to locate matching
pilation, and the video model remains fixed throughout the          records, jq to extract JSON fields, and awk, sort, and
VCC experiments.                                                    uniq to group and count events. Table 14 lists the initial
                                                                    command set. The initial coding agent can run only these
Token accounting. Tokens per question sum the answer-               read-only commands and has no general-purpose interpreter
ing model’s reported input and output tokens over all turns.        such as Python, so it writes its programs as shell pipelines


                                                               18
and awk or jq scripts. This keeps its starting capabilities          a game. Consecutive event nodes are also linked in the or-
comparable to those of the retrieval agent. Supp. Sec. D.4           der recorded by the corpus. The agent can search event de-
evaluates the same agent with Python access. Each shell              scriptions, follow participant links, and inspect preceding or
call has a default timeout of 30 seconds and returns up to           subsequent events.
20,000 characters, with a notice when the output is trun-
cated. Compilation can extend this initial interface with ad-        Hierarchy. We organize the corpus into a temporal tree
ditional operations, as described in Supp. Sec. C.4.                 whose lower levels are games, periods, and fixed-length
                                                                     segments. For basketball, the upper levels group games
Retrieval agent. The retrieval baseline follows the tool-            by season and competition phase, with calendar months for
based approach of prior video agents [32, 42] and indexes            regular-season games and series for postseason games. For
reports, statistics, and video descriptions in Elasticsearch.        soccer, games are grouped by league, season, and month.
Documents are divided at sentence or section boundaries,             The segments span three minutes in basketball regulation
with three neighboring sentences retained on either side for         periods, two and a half minutes in basketball overtime,
context. Each video clip is indexed through its description.         and five minutes in soccer halves. Soccer segments extend
Search combines BGE-M3 semantic retrieval and lexical re-            through the latest recorded event in each half to include
trieval using reciprocal rank fusion [5] with a rank constant        added time. Each segment contains the ordered event de-
of 60. Table 15 lists the six retrieval tools, their metadata        scriptions assigned to its interval, with repeated event iden-
filters, and the size of result pages. After searching, the          tifiers merged. The upper nodes store metadata and child
agent can read the source directly or ask a focused question         pointers, while the segment text preserves the underlying
through a QA tool. Both video-reading tools operate on the           evidence. The agent can descend through the tree or re-
descriptions supplied in each evaluation setting.                    trieve segments directly using semantic and lexical search
                                                                     with metadata filters.
Prompts. Figures 16 and 19 show the coding-
agent and retrieval-agent prompts.                 In both,          Agent interfaces. For a fair comparison, the tools keep
{CORPUS DESCRIPTION} shows an example of each file                   the search, reading, and QA functions of the retrieval agent
type in the corpus, and for the coding agent it also outlines        and operate on clips for flat retrieval, events for the graph,
the directory structure, so that the agent does not spend            and segments for the hierarchy. Traversal operations ex-
turns learning the corpus layout. The question is supplied           pose the structure of each representation, without adding
separately. The document qa and video qa tools use                   corpus-specific analytical functions. Event and segment re-
Figures 17 and 18. Each call fills {context} with one                trieval use BGE-M3 embeddings and lexical retrieval with
source and {query} with the agent’s question.                        reciprocal rank fusion, as in Supp. Sec. C.2, and the QA
                                                                     tools answer independently for each requested event or seg-
C.3. Hand-Designed Representations                                   ment. Both baselines use the same agent model, turn bud-
Design. We design two corpus representations for VCI,                get, and planning and evidence-verification instructions as
inspired by graph-based and hierarchical organization in             the retrieval agent. Tables 16 and 17 list the graph- and
prior work [28, 37]. The graph provides access through               hierarchy-agent tools, and Figure 20 shows the QA prompt
participants and their events, while the hierarchy provides          shared by event qa and segment qa.
access through progressively narrower time intervals. Both           Shared graph- and hierarchy-agent prompt. Both
representations are constructed before evaluation and re-            agents use the shared instructions in Figure 21, with
main fixed across questions. Both agents retain access to re-        {VIDEO UNIT ID} set to event id for the graph and
ports and statistics through the same document search, read-         segment id for the hierarchy. As for the retrieval agent,
ing, and QA tools as the retrieval agent (Supp. Sec. C.2).           the corpus-description placeholder shows an example of
Graph. We construct an event–player graph for each                   each file type, and it also describes the representation, the
game. Each event node stores its original description and            sport, and the corpus scope.
metadata, including the game, date, period, and game clock.
                                                                     C.4. Compilation Procedure
Repeated occurrences of the same event in overlapping
video segments are merged using the corpus event identi-             Initialization and evaluation. VCC starts from the raw
fiers. An event is connected to its participants with labels         corpus and the initial coding agent in Supp. Sec. C.2, with
derived from the roles explicitly stated in its description.         the agent’s model and turn budget fixed. Each version is
Examples include shooting, assisting, defending, and re-             evaluated on the same 300 training questions, and we record
bounding in basketball, and passing, receiving, shooting,            accuracy, mean turns, mean tokens, answers, and execution
and goalkeeping in soccer. Player identities are resolved            traces. The raw-corpus version appears as iteration 0 in the
against the corpus records, and player nodes are specific to         compilation histories (Supp. Sec. E.1).


                                                                19
Version retention. Retention follows the rule in Sec-                  gies may be added, revised, or removed. The strategy cata-
tion 4. A version that is more accurate but costlier can               log and activation interface make reusable procedures avail-
therefore remain alongside a cheaper one, and versions tied            able to the agent. Every version is timed by stage, from pro-
on all three metrics do not dominate one another. A sub-               posal generation to evaluation, so that compilation cost can
sequent proposal can start from any retained version, not              be compared across versions (Supp. Sec. D.7).
necessarily the latest. The From columns in Supp. Sec. E.1
trace these choices.                                                   Providing learned tools and strategies at query time.
                                                                       The selected version supplies the agent’s corpus descrip-
Proposing changes. VCC maintains files containing ear-                 tion and tool interfaces before it answers a question. A
lier implementations, evaluation results, and execution                learned tool is registered alongside the existing tools, so
traces [13]. Claude Opus 5.5 receives the training questions,          its name, purpose, and argument schema are available to
feedback from previous evaluations, and the implementa-                the model. For example, the selected basketball version
tion interfaces for the agent and corpus representation. The           adds a read-only SQL tool while retaining terminal access.
feedback identifies the retained versions, their metrics, and          Strategies use a separate catalog appended to the agent’s
the changes already attempted, and per-question results in-            system instructions. Each entry gives a procedure’s name
clude the agent’s answer, the expected answer, the grading             and description, rather than its full body. The agent calls
outcome, and the execution trace. The model chooses a re-              activate skill(name) when a description matches
tained version as its starting point and writes a change to its        the investigation it needs to perform. Activation inserts the
representation, tools, or strategies. Each proposal tests one          full procedure into its instructions for the remainder of that
coherent idea about improving the investigation. The idea              question and consumes a turn. Activation is optional and
may require coordinated changes, such as a new represen-               can occur after the investigation has begun. Supp. Sec. E.2
tation together with the tool needed to use it, but unrelated          shows the selected basketball version’s schema, SQL inter-
changes go into separate proposals. This keeps each evalu-             face, strategy catalog, and one strategy body.
ation attributable to a single idea, and independent ideas are
combined only in a later proposal whose starting version al-           Execution checks and repair. Before full evaluation, we
ready contains one of them. Each proposal also records the             check that the proposed implementation can be imported,
chosen version, the change, its expected effect, and whether           exposes the required interfaces, and can use its declared
the corpus artifacts must be rebuilt. Derived corpus infor-            corpus artifacts. If rebuilding is required, the build must
mation must be obtained from the corpus during building                complete and its outputs must pass verification. We then
or answering, rather than copied into the implementation as            run a single trial question end to end to check that the agent
constants or stored question–answer mappings. Figure 22                and tools execute together. This check tests execution rather
shows the proposer prompt.                                             than answer accuracy. A failed check returns its error to the
Proposer environment. The proposer runs as a headless                  proposer, which repairs the same candidate. A repair keeps
Claude Code session with Claude Opus 5.5. It works in                  the proposed change and its logic, and fixes only the cause
a workspace directory that holds the files described above,            of the failure, such as a minor bug or a violation of the in-
with tools for reading, searching, editing, and running shell          terfaces and inheritance rules required by the build. It does
commands, and it may delegate subtasks to subagents.                   not replace the proposal with a new one. The procedure al-
User-level settings, plugins, and external tool servers are            lows up to five attempts per iteration, including the initial
disabled, and the session’s memory is cleared after each it-           proposal. A candidate that still fails is recorded as a failed
eration, so the workspace files are its only record of earlier         revision and rejected without a full training evaluation. Its
iterations. Each proposal session has a wall-clock limit of            iteration is not repeated, and the time spent on it is included
40 minutes and no limit on the number of turns.                        in the compilation cost. An executable candidate proceeds
                                                                       to the training evaluation, whose metrics determine reten-
Building a version. Changes to corpus artifacts trigger a              tion.
new build from the source corpus. A build reads the source
records, derives the representation, and writes the resulting          Final selection. Validation questions are not used dur-
artifacts. Depending on the representation, it may also com-           ing compilation, because evaluating versions on them, even
pute embeddings and construct indices. The artifacts may               with the results hidden from the proposer, would let them
be ordinary files, a database, or a search index. The initial          influence later proposals through which versions are re-
raw-corpus version uses the source directory directly and              tained. Only after the last iteration are the retained versions
requires no substantive preprocessing. Changes confined to             evaluated on the 100 validation questions. The most ac-
query-time tools or instructions reuse the chosen version’s            curate version is selected, with ties broken by lower query
existing corpus artifacts. Each new version starts from its            cost, and fixed for testing. Supp. Sec. E.1 reports the indi-
chosen predecessor’s implementation and strategies. Strate-            vidual changes and their measured effects.


                                                                  20
C.5. Adaptation and Transfer Settings                                  Changes in each setting. Table 13 distinguishes the
                                                                       changes made in each setting. Transfer within a sport re-
A compiled corpus can be transferred to a corpus, sport, or
                                                                       builds artifacts over the expanded records and leaves the
agent unavailable at compile time. Transfer to a new corpus
                                                                       strategies unchanged. Transfer across sports also changes
or sport has a separate adaptation stage, in which Claude
                                                                       how events and game state are interpreted and adapts the
Opus 5.5 adjusts the implementation to the target corpus
                                                                       strategies to the target sport’s events and rules. Divided by
without target questions or accuracy feedback. The adapted
                                                                       the iteration that introduced them, the compiled parts are
system is then built, checked for execution, and fixed before
                                                                       reused, adapted, or dropped in 10, 20, and 4 of 34 cases
evaluation. Transfer across agents needs no adaptation, be-
                                                                       from basketball to soccer, and in 9, 21, and 7 of 37 cases
cause the target agent uses the compiled corpus as it is. The
                                                                       from soccer to basketball. The dropped parts include pos-
following paragraphs describe the adaptation, the transfer
                                                                       session rules that need soccer’s dense passing records.
settings, and the changes made in each setting.
                                                                       Transfer across agents. For cross-agent transfer, we keep
Adaptation to a new corpus. We construct artifacts from                the corpus compiled for Qwen3.6, including its representa-
the target corpus using the organization, tools, and strategies        tion, tools, and strategies, and use Qwen3.8-27B or GPT-5.6
learned on the source corpus. Adaptation accommodates                  to answer the same 200 basketball test questions. Only the
the target data while preserving the source system’s core              answering model and its model-specific execution settings
architecture and processing workflow. Adaptation may re-               change (Supp. Sec. C.1), and no further compilation or se-
quire new corpus artifacts but does not repeat the question-           lection uses the target agent’s performance. Supp. Sec. E.1
driven optimization used during compilation.                           contrasts this corpus with the one compiled for GPT-5.6.
                                                                       The Qwen3.6 corpus adds strategies such as answer review,
Permitted adjustments. We use Claude Opus 5.5 to in-
                                                                       which GPT-5.6 follows on the transferred corpus, so its to-
spect the selected source implementation, its development
                                                                       kens per question stay high.
history, the initial version on the target corpus and its im-
plementation interfaces, and the target corpus through read-           C.6. Answer Grading
only access. The model can adjust data readers, parsing
rules, schemas, build logic, tool interfaces, prompts, and             Judge inputs, criterion, and scoring. Checking whether
research procedures as needed to accommodate the target                a predicted answer matches the reference needs a model,
format and sport-specific semantics. The source system’s               because a prediction can state the correct answer in other
way of preparing, organizing, and accessing evidence is re-            words, units, or numerical forms, such as a decimal instead
tained. The model records the changes and any source ca-               of a fraction. We use the open-weight Qwen3.6-35B-A3B
pabilities that could not be carried over. Figures 23 and 24           as the judge so that every answer of every run can be graded
show the adaptation prompts for a new corpus of the same               at low cost and the grading can be reproduced, and Supp.
sport and for a different sport.                                       Sec. D.3 shows that the conclusions hold under judges from
                                                                       other model families and under human judges. The judge
Transfer settings. In the unseen-corpus setting, the                   runs as a separate call with its own grading prompt (Fig-
source and target belong to the same sport. The basket-                ure 25), the same for every run, and does not share the an-
ball system is compiled on the 2018–19 through 2021–22                 swering agent’s conversation. It receives the sport, ques-
corpus, and the expanded target corpus includes 2022–23.               tion, reference answer, and predicted answer, without the
The soccer system is compiled on 2021–22 through 2023–                 answering agent’s identity or execution trace. The judge ac-
24, and the expanded target includes 2024–25. The hockey               cepts the same substantive answer in paraphrased or short-
system is compiled on 2019–20, 2021–22, and 2022–23,                   ened wording whose meaning is clear from the question,
and the expanded target includes 2023–24. In the unseen-               and in equivalent units or numerical forms up to ordinary
sport setting, we transfer the basketball system to soccer             rounding. It requires the details that distinguish the correct
and the soccer system to basketball. Both settings use the             answer, including relevant qualifiers and supporting facts,
same 100 target-sport questions requiring evidence from the            and marks contradictory or materially incomplete answers
additional season, as defined in Supp. Sec. A.1.                       as incorrect. The judge returns a binary verdict, Right or
                                                                       Wrong, with a short reason. We report the fraction of eval-
Execution checks. The adapted implementation is built                  uated questions marked Right, without partial credit, and
when new artifacts are required and passes the import, in-             count unreadable verdicts as incorrect.
terface, artifact, and runtime checks described in Supp.
Sec. C.4. On failure, the model receives only the error
that prevented execution, never question-answering scores.
Once these checks pass, the adapted system is fixed before
evaluation on the target benchmark questions.


                                                                  21
Table 13. Changes made during adaptation. Every setting builds artifacts from the target records without using target questions,
reference answers, or accuracy feedback.

 Transfer                Carried over                                              Adjusted for the target corpus
 Added season, each      The selected version.                                     Update the season range in the corpus instructions
 sport                                                                             and rebuild the artifacts with the additional season’s
                                                                                   records.
 Basketball to soccer    Database tables with a SQL tool that lists column         Parse halves and added time, own goals, and soccer
                         values, possessions, score-margin and lead columns,       event attributes and statistics. Rebuild the tables and
                         answer review, several tool calls per turn, and four      revise the instructions and all four procedures for
                         analysis procedures for counting, investigating game      soccer.
                         intervals, locating events, and comparing rates.
 Soccer to basketball    SQL tool, a display of the remaining turns, continued     Parse quarters, overtime, and the remaining-time
                         investigation after an answer that gives up, and          clock. Adapt soccer’s goal-sequence table to
                         representations of scoring sequences and possessions.     basketball scoring plays and rebuild possessions
                                                                                   using basketball rules. Join basketball events and
                                                                                   statistics, rebuild the database, and rewrite the table
                                                                                   descriptions in the instructions.

Table 14. Initial coding-agent command interface. Before compilation, the agent has one tool, shell(command), which runs a
read-only command in the corpus directory and returns its output. Pipes and command chaining are supported. Restricting the agent to
these commands keeps its starting capabilities comparable to those of the retrieval agent (Table 15). Compilation can add further tools.

  Initial coding-agent command interface

  Function                                  Commands

  Locate and read files                     ls, find, cat, head, tail, wc
  Search and parse                          grep, sed, awk, jq
  Transform and combine                     cut, sort, uniq, tr, nl, rev, tac, column, comm, join, paste, diff
  Compose commands                          xargs, echo, printf, basename, dirname



Table 15. Retrieval-agent tool interface. The agent searches clips and documents, then reads the retrieved evidence or asks a focused
question through a QA tool. Search combines semantic and lexical retrieval, and metadata filters restrict results by game, team, season,
and date, and for clips also by period and game clock. Filters can be used without a text query. Results come in pages of 20 documents or
100 clips, and page requests a later page. Arguments in brackets are optional.

  Retrieval-agent tool interface

  Tool                         Arguments                                                   Returns

  search_documents             [query, doc_type, game_ids, teams, season,                  Ranked documents with IDs,
                               date, page]                                                 metadata, and matched passages.
  search_videos                [query, game_ids, teams, period, season,                    Ranked clips with IDs and metadata.
                               date, game_clock, page]
  read_document                ids; [start, count]                                         The text of each document.
  read_video                   ids                                                         The descriptions of each clip.
  document_qa                  doc_ids, query                                              An answer and evidence from each
                                                                                           document.
  video_qa                     clip_ids, query                                             An answer and evidence from each
                                                                                           clip.



                                                                    22
  Initial coding agent
  Role

  You are a precise research assistant answering questions about a corpus of sports games. The corpus consists of
  ordinary files in ordinary directories, which you reach with a read-only shell.

  Rules

   1. Answer only from observations. Do not use prior knowledge about sports, teams, or events.
   2. Read at least one file before answering. A filename that looks right or a directory that exists says nothing
      about what is written inside.
   3. Use paths exactly as ls, find, or grep printed them. Never guess a path or complete one from memory.
   4. Make each command consistent with the plan you stated.
   5. If exhaustive search finds nothing, state that the answer cannot be found in the provided documents or
      videos.

  Execution protocol

  Each turn consists of reasoning followed by one action.

   1. Reasoning. On the first turn, form a global plan by decomposing the question into sub-steps, each with a
      command. On later turns, compare the latest observation with the plan and decide whether to continue or
      change course. Once the evidence suffices, gather the observations from earlier turns and reason toward the
      answer. Throughout, state what you know and what you still need to find.
   2. Action. Make exactly one tool call, or on the final turn give the answer inside <answer> tags. Write nothing
      after the tool call or the answer.

  Reading effectively

    • When unsure how much a command will print, check the size first by counting matching files or lines. Output
      beyond the tool’s limit is cut off, and the visible part does not reveal what was lost.
    • A line found by search arrives without its surrounding lines. When its meaning depends on context, such
      as whose action it was, when it happened, or which team was involved, read the surrounding lines before
      concluding.
    • Reports, box scores, season statistics, and video clips may cover different details of the same game.
      Information missing from one source may appear in another. Resolve direct conflicts only when they matter
      to the answer.

  The corpus

  {CORPUS_DESCRIPTION}

  Final answer

  Inside <answer> tags, give a concise, direct answer that includes the concrete numbers or facts supporting it.

Figure 16. Initial coding-agent prompt. The instructions specify planning, shell use, evidence inspection, and the final answer format.
{CORPUS DESCRIPTION} outlines the directory structure and shows an example of each file type, so that the agent does not spend
turns learning the corpus layout.




                                                                   23
  Document QA tool
  You are a helpful assistant. Read the provided document content and answer the user’s question with high
  accuracy. If you cannot find the information needed to answer, return “there is no evidence” as the answer.

  Document content: {context}
  Question: {query}

  Provide your answer in the following JSON format, enclosed in answer tags.

  <answer>
  {
    "answer": "Your answer here.",
    "evidence": "A short paragraph giving the text that supports your answer and your reasoning."
  }
  </answer>


Figure 17. Document QA prompt. The document qa tool answers a focused question from one retrieved document and returns
supporting evidence.


  Video QA tool
  You are a helpful assistant. Analyze the provided textual description of a video clip and answer the user’s
  question. If you cannot find the information needed to answer, return “there is no evidence” as the answer.

  Clip description: {context}
  Question: {query}

  Provide your answer in the following JSON format, enclosed in answer tags.

  <answer>
  {
    "answer": "Your answer here.",
    "evidence": "A short paragraph giving the events that support your answer and your reasoning."
  }
  </answer>


Figure 18. Video QA prompt. The video qa tool answers a focused question from the description of one clip and returns supporting
evidence.




                                                               24
  Retrieval agent
  Role

  You are a precise research assistant specializing in multimodal information retrieval from the provided video
  and document corpus.

  Rules

   1. Answer only from observations. Do not use prior knowledge about sports, teams, or events.
   2. Use at least one corpus tool before answering.
   3. Use document and clip IDs exactly as the tools return them. Never guess or modify an ID.
   4. Make each tool call consistent with the plan you stated.
   5. If exhaustive search finds nothing, state that the answer cannot be found in the provided documents or
      videos.

  Execution protocol

  Each turn consists of reasoning followed by one action.

   1. Reasoning. On the first turn, form a global plan by decomposing the question into sub-steps, each assigned
      to a tool. On later turns, compare the latest observation with the plan and decide whether to continue or
      change course. Once the evidence suffices, gather the observations from earlier turns and reason toward
      the answer. Throughout, state what you know and what you still need to find.
   2. Action. Make exactly one tool call, or on the final turn give the answer inside <answer> tags. Write nothing
      after the tool call or the answer.

  Searching effectively

    • Break a complex question into specific, targeted questions rather than sending it whole to a QA tool.
    • If a search returns nothing, adjust the keywords or time range in the next turn’s plan.
    • A search result may show only part of the context. When the answer depends on details not visible in the
      result, inspect the source with a read or QA tool before concluding.
    • Reports, box scores, season statistics, and video clips may cover different details of the same game.
      Information missing from one source may appear in another. Resolve direct conflicts only when they matter
      to the answer.

  The corpus

  {CORPUS_DESCRIPTION}

  Final answer

  Inside <answer> tags, give a concise, direct answer that includes the concrete numbers or facts supporting it.

Figure 19. Retrieval-agent prompt. The instructions specify planning, corpus search, evidence verification, and the final answer format.
{CORPUS DESCRIPTION} shows an example of each file type in the corpus, so that the agent does not spend turns learning the file
formats.




                                                                   25
Table 16. Graph-agent tool interface. Each game is an event–player graph, in which each event links to the players named in its
description and to the neighboring events. Video evidence is accessed at the event level, and the document tools are the same as for the
retrieval agent (Table 15). Arguments in brackets are optional.

  Graph-agent tool interface

  Tool                         Arguments                                                   Returns
  search_events                [query, game_ids, teams, period, season,                    Ranked events with IDs and
                               date, game_clock, page]                                     metadata.
  read_event                   event_ids                                                   The description and metadata of
                                                                                           each event.
  event_qa                     event_ids, query                                            An answer and evidence from each
                                                                                           event.
  browse_graph                 node_id; [relations, page]                                  The node’s metadata and its
                                                                                           connected players or neighboring
                                                                                           events.


Table 17. Hierarchy-agent tool interface. The corpus is a temporal tree that groups games by season and by month or playoff series, and
divides each game into periods and fixed-length segments of event descriptions. Video evidence is accessed at the segment level, and the
document tools are the same as for the retrieval agent (Table 15). Arguments in brackets are optional.

  Hierarchy-agent tool interface

  Tool                         Arguments                                                   Returns
  search_segments              [query, game_ids, teams, period, season,                    Ranked segments with IDs and
                               date, game_clock, page]                                     metadata.
  read_segment                 segment_ids                                                 The descriptions and metadata of
                                                                                           each segment.
  segment_qa                   segment_ids, query                                          An answer and evidence from each
                                                                                           segment.
  browse_hierarchy             [node_id] (the root if omitted)                             The node’s metadata, its parent, and
                                                                                           its immediate children.



  Event and segment QA tools
  You are a helpful assistant. Analyze the provided video event captions and answer the user’s question. If you
  cannot find the information needed to answer, return “there is no evidence” as the answer.

  Video event captions: {context}
  Question: {query}

  Provide your answer in the following JSON format, enclosed in answer tags.

  <answer>
  {
    "answer": "Your answer here.",
    "evidence": "A short paragraph giving the events that support your answer and your reasoning."
  }
  </answer>


Figure 20. Event and segment QA prompt. The graph agent’s event qa and the hierarchy agent’s segment qa use the same prompt
and answer a focused question from the supplied event or segment descriptions.




                                                                    26
  Graph and hierarchy agents
  Role

  You are a precise research assistant specializing in multimodal information retrieval from the provided video
  and document corpus.

  Rules

   1. Answer only from observations. Do not use prior knowledge about sports, teams, or events.
   2. Use at least one corpus tool before answering.
   3. Use document IDs, {VIDEO_UNIT_ID} values, and node IDs exactly as the tools return them. Never guess or
      modify an ID.
   4. Make each tool call consistent with the plan you stated.
   5. If exhaustive search finds nothing, state that the answer cannot be found in the provided documents or
      videos.

  Execution protocol

  Each turn consists of reasoning followed by one action.

   1. Reasoning. On the first turn, form a global plan by decomposing the question into sub-steps, each assigned
      to a tool. On later turns, compare the latest observation with the plan and decide whether to continue or
      change course. Once the evidence suffices, gather the observations from earlier turns and reason toward
      the answer. Throughout, state what you know and what you still need to find.
   2. Action. Make exactly one tool call, or on the final turn give the answer inside <answer> tags. Write nothing
      after the tool call or the answer.

  Searching effectively

    • Break a complex question into specific, targeted questions rather than sending it whole to a QA tool.
    • If a search returns nothing, adjust the keywords or time range in the next turn’s plan.
    • A search result may show only part of the context. When the answer depends on details not visible in the
      result, inspect the source with a read or QA tool before concluding.
    • Reports, box scores, season statistics, and video event captions may cover different details of the same game.
      Information missing from one source may appear in another. Resolve direct conflicts only when they matter
      to the answer.

  The corpus

  {CORPUS_DESCRIPTION}

  Final answer

  Inside <answer> tags, give a concise, direct answer that includes the concrete numbers or facts supporting it.

Figure 21. Graph- and hierarchy-agent prompt. Both agents share these instructions, which follow the retrieval-agent prompt
(Figure 19) and name the identifiers of their own tools. {VIDEO UNIT ID} is an event identifier for the graph agent and a segment
identifier for the hierarchy agent. As in Figure 19, {CORPUS DESCRIPTION} shows an example of each file type, and it also describes
the representation, sport, and corpus scope.




                                                                27
Compilation proposer instructions
A system called the agent answers questions about a corpus of {SPORT} games. It reads the corpus with a tool,
reasons about what it finds, and produces an answer. Your job is to make it better, one coherent idea at a time.

What happens in one iteration
You are one step in a loop that repeats.

1. You read the feedback, which reports what was tried before and how it scored.
2. You write one candidate, a new version of the agent, together with a short description of what you changed.
3. The loop checks that the candidate runs and is well formed. If a check fails, you get another attempt, which
   repairs the same candidate rather than introducing a new idea.
4. The loop runs the candidate on a set of questions and scores its answers. You never see this step.
5. The loop decides whether the candidate is retained for future iterations.

Produce exactly one candidate in every iteration. If an approach is not working, try a different one.

What you write
A candidate is a single Python file containing exactly one agent class, which subclasses the class of the run’s
initial version. That class carries the system prompt and representation written for it.
Alongside the file, write a short proposal that states in one sentence what the candidate changes, names the
parent when the feedback offers a choice, indicates whether the corpus must be rebuilt, and gives the expected
outcome. A candidate that changes what the initial version’s build produces requires a rebuild and should name
the resulting representation after what it does.

The system you are changing
The system has four parts, and a candidate can reach all of them.
 • The agent answers one question. It holds a system prompt, a set of tools, and a loop that alternates between
   calling a tool and reasoning about the result until it has an answer or runs out of turns. The prompt, the
   control flow, and how context is carried between turns can all be changed.
 • The representation decides what the corpus becomes, how the agent reaches it, and which tools the agent is
   given.
 • The tools are what the agent can call. The agent knows them only through their descriptions and parameter
   schemas, so anything not described there cannot be requested.
 • Research skills are reusable reasoning procedures that evolve alongside the other parts, as described below.
The model and the execution budget are fixed. The budget is part of the research problem, so consider how
the candidate allocates its limited effort, not only whether information can eventually be recovered. The
reference for the initial version describes what it provides and the minimal candidate to start from. Read it
before changing anything.

The workspace
The workspace contains the feedback, the training questions, every earlier candidate with its source and per-
question results, and the code for the agent, representations, tools, and data ingestion. This code is a read-only
snapshot. Edits to it have no effect, so change a tool or representation by subclassing it in the candidate file. Do
not read outside the workspace or connect to the network.

Research skills
Besides its code, a candidate may carry research skills, which the agent can load into its context partway through
a question when it judges one relevant. A research skill is a named, reusable procedure for reasoning about
evidence. It specifies what to establish, in what order, and how to verify it. Its steps may use abstract operations
such as searching, filtering, comparing, aggregating, or checking evidence, but must not depend on a particular
tool, schema field, file layout, or representation.



                                                         28
  Compilation proposer instructions (continued)
  Apply this test to each step. If the harness or the representation beneath it were replaced by another one
  supporting the same operations, would the step still be useful in essentially the same form? If not, that detail
  belongs in the candidate’s code or prompt, not in the skill. A skill must also be self-contained and must not rely
  on workarounds supplied elsewhere in the prompt.
  Each skill has a one-line description, which is all the agent sees until it activates the skill, and a body containing
  the procedure itself.
  A candidate inherits its parent’s skills. Declare only the skills you add, rewrite, or remove, and leave the
  repertoire unchanged if revising it is not part of your theme. Activating a skill costs the agent one turn.

  One theme per iteration
  A theme is one coherent hypothesis about how to do the research better. It may require coordinated changes
  across several parts of the system. A new representation together with the tool needed to use it, or a new tool
  together with the instructions for using it, forms one theme. The same tool together with an unrelated change to
  how answers are phrased forms two, and they belong in separate iterations.
  The reason is attribution. If a candidate changes several unrelated things and the score moves, nothing is
  learned about which change caused it. Test independent ideas separately first, and combine them only in a later
  iteration whose parent already contains one of them.
  Start from your parent’s implementation and compare your change against it before you finish. You may read
  and borrow from any other candidate, but whatever you borrow becomes part of your change and must serve the
  same theme.

  What a candidate may and may not contain
  Building a structure over the corpus is the job, not a violation. The rules below concern where knowledge lives,
  not whether the candidate may have any.
    • The representation may hold anything the candidate’s code derived from the corpus, but the code itself must
      not hardcode values found by inspection. Such values silently become wrong when the corpus changes.
    • Never store answers in any form. Training results may be read to understand why a question failed, but every
      answer must be found in the corpus when the question is asked.
    • Derive vocabularies from the corpus rather than transcribing them by hand.
  Everything the candidate knows about the corpus must be found by the candidate itself, either while building the
  representation or while answering a question. The only exception is the format in which the source arrives.

  What you expect to happen
  In the proposal, state what you changed and a prediction specific enough to turn out false. “Answers should
  improve” cannot be wrong. “Questions needing two sources should improve while questions needing one stay
  unchanged” can. A wrong prediction is a useful iteration, but an unfalsifiable one is not.

Figure 22. Compilation proposer prompt. The proposer revises the representation, tools, and strategies of a retained version using the
evaluation results on training questions. In the prompt, research skills are the strategies of the compiled corpus.




                                                                  29
  Adaptation to a new corpus
  You are transferring a compiled system to another corpus of the same sport. Reproduce the selected source
  version on the target corpus without introducing further improvements.

  Inputs

    • Source system, with the selected version and its compilation history: {SOURCE_SYSTEM}
    • Initial version on the target corpus and its build information: {TARGET_INITIAL_VERSION}
    • Target corpus, with read-only access: {TARGET_CORPUS}
    • Implementation interfaces, covering what the system can change and what the environment provides:
      {IMPLEMENTATION_INTERFACES}
    • Feedback on the transfer task and errors from earlier attempts: {FEEDBACK}
    • Output root: {OUTPUT_ROOT}

  Instructions

   1. Read the selected source version and the earlier versions it was developed from, including what each change
      was intended to do, how it was implemented, and how it performed.
   2. Read the initial version on the target corpus, its implementation interfaces, and its build information.
   3. Write the transferred implementation under the output root. Start from the selected source implementation,
      change only what the target corpus or its build requires, and preserve the functionality developed during
      source compilation.
   4. Save a JSON proposal under the output root describing what was transferred, what changed for the target,
      and anything that could not be transferred and why. Rebuild only when the transferred version changes the
      corpus artifacts. Otherwise, reuse the build of that initial version.

  The transferred version is then checked, built if required, and run. If any step fails, the error is returned in the
  feedback. Repair the same implementation and update its proposal.

Figure 23. Adaptation prompt for a new corpus. The model reproduces the selected source system on the target corpus and adjusts its
implementation as needed.




                                                                 30
  Adaptation to a new sport
  You are transferring a compiled system to a target corpus with a different structure and sport. Adapt the selected
  source version while preserving its core architecture and how it prepares, organizes, and accesses evidence.

  Inputs
    • Source system, with the selected version and its compilation history: {SOURCE_SYSTEM}
    • Initial version on the target corpus and its build information: {TARGET_INITIAL_VERSION}
    • Target corpus, with read-only access: {TARGET_CORPUS}
    • Implementation interfaces: {IMPLEMENTATION_INTERFACES}
    • Feedback on the transfer task and errors from earlier attempts: {FEEDBACK}
    • Output root: {OUTPUT_ROOT}

  Instructions

   1. Read the selected source version and its development history, including its effective strategies.
   2. Inspect the target corpus and the implementation interfaces of its initial version.
   3. Write the adapted implementation under the output root, changing the representation, build logic, tools,
      prompts, and strategies only as needed for the target’s corpus structure and sport. Declare the strategies the
      adapted system will use, since source strategies are not inherited automatically.
   4. Save a JSON proposal under the output root describing what was transferred and changed, which
      capabilities carry over, and any limitations. Rebuild only when the adapted system needs artifacts beyond
      the build of that initial version. Otherwise, reuse that build.

  If checking, building, or running the adapted system fails, repair the same implementation using the returned
  error.

Figure 24. Adaptation prompt for a new sport. The model accommodates the target corpus and sport while preserving the source
system’s architecture and evidence-processing workflow.


  Answer judge
  You are an expert judge for {SPORT} research questions.
  Question: {QUESTION}
  Ground Truth: {GT_ANSWER}
  Prediction: {PRED_ANSWER}
  Decide whether the Prediction correctly answers the Question with the same substantive answer as the Ground
  Truth.
    • Judge the Prediction in the context of the Question rather than comparing answer strings in isolation.
    • Accept differences in wording or format that preserve the meaning, and extra context that does not change
      the answer.
    • Require the details that distinguish the correct answer from a materially different one, along with
      enough supporting evidence to substantiate it. Similar-sounding labels for different concepts are not
      interchangeable.
    • For numerical answers, accept equivalent forms of the same value. After converting to the same unit, allow
      rounding differences of at most 0.1 in that unit, and reject values that only share the direction or magnitude.
    • Mark Wrong if the Prediction contradicts the Ground Truth or fails to give an answer.
  Return a Right or Wrong verdict with a one-sentence reason.

Figure 25. Answer-grading prompt. The judge compares a prediction with the reference answer in the context of the question and
returns a binary verdict.




                                                                31
D. Additional Experiments and Cost Analysis                          Table 18. Results on hockey. All results use Qwen3.6, with 200
                                                                     test questions in the seen-corpus setting and 100 questions in the
This section reports results on hockey (Supp. Sec. D.1),             unseen-corpus setting. In the unseen-corpus setting, the compiled
the effect of the optimization objectives (Supp. Sec. D.2),          corpus is the selected version adapted to the added season (Supp.
the robustness of the gains to the judge model and to hu-            Sec. C.5). We report accuracy (%) and average turns and tokens
man judges (Supp. Sec. D.3), additional baselines, in-               (in thousands) per question.
cluding compilation from the retrieval agent and Python
or direct database access (Supp. Sec. D.4), accuracy by                                        Seen corpus        Unseen corpus
evidence structure (Supp. Sec. D.5), the contribution of                   Agent / Corpus Acc. Turns     Tok. Acc. Turns        Tok.
each modality (Supp. Sec. D.6), the cost of compilation
                                                                           Ground-truth descriptions
(Supp. Sec. D.7), and the decomposition of query cost                      Retrieval agent 40.0 16.4 1,058.0 35.0      14.9    873.6
(Supp. Sec. D.8).                                                          Coding agent 38.5 30.2 515.4 31.0           30.3    564.2
                                                                           + VCC           70.5 15.1 355.3 68.0        14.0    303.3
D.1. Hockey Results
                                                                           Generated descriptions
We extend the evaluation to hockey using the retrieval and
                                                                           Retrieval agent 21.0 17.5 1,138.9 18.0      17.5 1,140.3
coding agents, the 40-turn limit, and the grading proce-                   Coding agent 17.0 31.9 570.8 16.0           30.2 546.6
dure described in Supp. Secs. C.2 and C.6. We evalu-                       + VCC           35.0 21.4 554.7 34.0        22.4 535.5
ate in the seen-corpus setting using 200 test questions over
the hockey corpus described in Supp. Sec. A.1, and in the
                                                                     Table 19. Effect of the optimization objectives. Query
unseen-corpus setting using 100 questions that require ev-           efficiency refers to reducing turns and tokens per question. Joint
idence from the added 2023–24 season, with both ground-              optimization achieves accuracy comparable to accuracy-only
truth and generated descriptions. Table 18 reports accuracy          optimization with substantially lower query cost. Optimizing
and the average turns and tokens per question. With ground-          query efficiency alone reduces cost further but gives lower
truth descriptions, compilation raises accuracy from 38.5%           accuracy. All results use Qwen3.6 and ground-truth descriptions
to 70.5% and reduces tokens per question from 515.4K to              on the 200 basketball test questions. Tokens are in thousands.
355.3K, consistent with the gains on basketball and soccer.
The retrieval agent reaches 40.0% with 1,058.0K tokens per                 Compilation objective                Acc.   Turns    Tok.
question, so the compiled corpus is 30.5 points more accu-                 Raw corpus                           45.0    27.7   464.8
rate while using about a third of its tokens. On the unseen
corpus, the compiled corpus reaches 68.0%, compared with                   Accuracy only                        77.5    24.0 419.1
                                                                           Query efficiency only                54.5     6.0 40.8
31.0% for the coding agent and 35.0% for the retrieval agent
                                                                           Accuracy + query efficiency (ours)   78.5    11.7 234.8
on the raw corpus. With generated descriptions, compila-
tion raises accuracy from 17.0% to 35.0% on the seen cor-
pus and from 16.0% to 34.0% on the unseen corpus, above              Results. Accuracy-only optimization reaches 77.5% (Ta-
the 21.0% and 18.0% of the retrieval agent, while slightly           ble 19), close to the 78.5% of joint optimization, but uses
reducing tokens per question.                                        419.1K rather than 234.8K tokens per question. Joint opti-
                                                                     mization therefore uses 44.0% fewer tokens while maintain-
D.2. Optimization Objectives
                                                                     ing comparable accuracy. Query-efficiency-only optimiza-
Settings. We examine how the optimization objectives af-             tion reduces tokens to 40.8K and turns to 6.0, but accuracy
fect the accuracy and query cost of the compiled corpus.             falls to 54.5%. These results show that the objectives given
We compare maximizing accuracy alone, minimizing query               in the compilation feedback shape what VCC learns, so the
cost alone, and the default setting that optimizes both. Mean        same procedure can produce a compiled corpus suited to
turns and tokens per question are separate query-cost objec-         accuracy, query cost, or both.
tives. The objective list is stated in the compilation feed-
back, which reports the metrics of the retained versions to          Learned changes. All three runs build similar queryable
the proposer (Supp. Sec. C.4), and it determines which cor-          tables, but they differ in how their strategies spend the turn
pus versions are retained under the rule in Section 4. All           budget. The accuracy-only version investigates the question
settings start from the same raw corpus and coding agent             again from a fresh context when at least ten turns remain
and perform ten compilation iterations on the same 300 bas-          and reconciles the two answers if they differ. On the test
ketball training questions. They use Qwen3.6, ground-truth           questions, the second investigation starts for 188 questions
descriptions, a 40-turn limit, and the same proposer instruc-        and accounts for 49% of the turns and tokens. The first in-
tions. After compilation, we evaluate the retained versions          vestigation alone uses 12.3 turns and 213.8K tokens, close
on the same 100 validation questions and report results on           to the joint version. The efficiency-only run retains every
the same 200 test questions in the seen-corpus setting.              version that lowers turns or tokens, so its training accuracy


                                                                32
Table 20. Accuracy under different judges. Accuracy (%), raw           Table 21. Agreement between judges. Agreement and Cohen’s
→ compiled, with ground-truth descriptions on the 200                  κ compare the verdicts on each of the 2,800 answers. Spearman ρ
seen-corpus test questions per row. GPT-5.6 uses the corpus            compares the accuracies of the 16 runs. Qwen3.6 is the judge
compiled for it. Qwen3.6 is the judge used in the main paper.          used in the main paper.

                                     Judge                                     Judge A    Judge B    Agreement (%)    κ    ρ
 Agent, sport       Qwen3.6    GPT-5.6    Opus 5.5   Gemma-4                   Qwen3.6    GPT-5.6        92.9        0.86 0.98
                                                                               Qwen3.6    Opus 5.5       94.2        0.89 0.97
 Qwen3.6, basketball 45.0→78.5 39.0→72.5 41.5→73.5 44.0→77.0
                                                                               Qwen3.6    Gemma-4        96.6        0.93 1.00
 Qwen3.6, soccer     34.5→64.0 29.5→48.0 29.0→54.5 32.0→59.0
                                                                               GPT-5.6    Opus 5.5       96.9        0.94 0.99
 Qwen3.6, hockey     38.5→70.5 33.5→64.5 34.0→65.5 35.0→67.5
                                                                               GPT-5.6    Gemma-4        95.1        0.90 0.98
 GPT-5.6, basketball 85.5→91.0 81.0→88.5 81.5→90.0 83.5→90.5
                                                                               Opus 5.5   Gemma-4        96.3        0.93 0.97


falls from 73.0% at iteration 5 to 52.0% as it shortens out-           swers and rank the 16 runs in nearly the same order.
puts and prompts and limits research first to 16 and then to
10 turns. On the test questions, 37 of its 91 errors reach this        Compilation gains. The compilation gains hold under ev-
limit without an answer, and it correctly answers 29 of the            ery judge (Table 20). Pooling the seen- and unseen-corpus
82 questions on which the joint version uses more than ten             settings, the gain with ground-truth descriptions is 28.4–
turns, compared with 55 for the joint version. The joint ver-          32.9 points across judges, and the gain with generated de-
sion keeps cost-reducing changes, such as several tool calls           scriptions is 9.0–13.3 points. Under every judge, both 95%
per turn and database values in the SQL schema, and checks             confidence intervals exclude zero, and GPT-5.6’s gain on
each draft with a single answer review, which uses 17.3%               basketball is 5.5–8.5 points. We compute the intervals with
of its turns and 21.5% of its input and output tokens on the           a paired bootstrap over questions, resampling raw and com-
test questions. Because accuracy is also a retention objec-            piled verdicts for the same question together 10,000 times
tive in the joint run, more accurate versions remain available         and taking percentile intervals over the 800 questions with
as starting points and for final selection when cheaper ver-           ground-truth descriptions and the 400 with generated de-
sions are added, whereas in the efficiency-only run cheaper            scriptions. Every raw-to-compiled gain is positive under
versions displace them.                                                every judge, and the ordering of the four basketball runs,
                                                                       from Qwen3.6 on the raw corpus to GPT-5.6 on its com-
D.3. Robustness to the Judge Model                                     piled corpus, is the same under every judge.
The main experiments use Qwen3.6-35B-A3B [26] as the                   Self-preference. We compare the Qwen3.6 judge’s ac-
answer judge (Supp. Sec. C.6). Because the judge is the                curacy with the mean of the three other judges. Self-
same model as the main answering agent, we test whether                preference is tested by comparing answers from two model
this choice affects our conclusions. We regrade 2,800 an-              families to the same questions. On the raw basketball cor-
swers from 16 runs with three judges from other model fam-             pus, where both Qwen3.6 and GPT-5.6 answer the same
ilies: GPT-5.6 [23], Claude Opus 5.5 [1], and Gemma-4-                 questions, the Qwen3.6 judge exceeds the mean of the other
31B [31]. The runs cover the raw-to-compiled comparisons               judges by 3.5 points for both models, showing no prefer-
of the coding agent with ground-truth descriptions in the              ence for answers from its own family. On the other runs, the
seen-corpus setting for all three sports and in the unseen-            margin is 3.0–4.3 points on the raw runs with ground-truth
corpus setting for basketball and soccer, with generated de-           descriptions, 1.0–6.5 points on the raw runs with generated
scriptions in the seen-corpus setting for basketball and soc-          descriptions, and 1.3–10.2 points on the compiled runs. The
cer, and GPT-5.6 with the corpus compiled for it on basket-            largest margin is on the compiled soccer run, so the soccer
ball. We hold the question, reference answer, predicted an-            gain is smaller under the other judges, ranging from 18.5
swer, and grading instructions fixed. The alternative judges           points under GPT-5.6 to 27.0 points under Gemma-4, com-
do not receive the answering model’s identity or its raw or            pared with 29.5 points under Qwen3.6.
compiled condition.
                                                                       Agreement with human judges. Two of the authors in-
Agreement between judges. The Qwen3.6 verdicts agree                   dependently grade 160 answers, 10 sampled at random from
with the other judges on 92.9–96.6% of answers (Cohen’s                each of the 16 runs, using the same grading guidelines as the
κ = 0.86–0.93), and the other judges agree with one another            judges and without knowing which run produced each an-
on 95.1–96.9% (κ = 0.90–0.94). Across the 16 runs, the                 swer. They agree on 159 answers (99.4%, κ = 0.99). The
accuracies under the Qwen3.6 judge and under each other                remaining answer reaches the correct conclusion with an in-
judge have Spearman rank correlations of 0.97–1.00 (Ta-                complete comparison. Asked whether a goalie’s first period
ble 21). The four judges thus agree on most individual an-             stood out for rebounds, it answers no by comparing rebound


                                                                  33
Table 22. Agreement with human judges. Two human judges independently grade 160 answers, 10 sampled at random from each of the
16 runs, and agree on 159. Agreement between the human judges is computed on all 160 answers, and each model judge is compared
with their consensus label on the 159 answers on which they agree. Gains in the text are computed before rounding.

                                                      Human judges                Model judges, compared with the consensus
                                        Human A vs. Human B          Consensus    Qwen3.6    GPT-5.6     Opus 5.5    Gemma-4
                Agreement (%)                     99.4                  –           96.9       93.7        94.3         96.9
                Cohen’s κ                         0.99                  –           0.94       0.87        0.89         0.94
                Raw accuracy (%)                      –                38.0         39.2       32.9        32.9         35.4
                Compiled accuracy (%)                 –                58.8         63.8       51.2        52.5         60.0


Table 23. Compilation from a retrieval agent. Qwen3.6                       Table 24. Effect of Python and SQL access to the raw corpus.
answers the same 200 test questions per sport using ground-truth            Python adds an interpreter to the shell commands. Direct SQL
or generated descriptions. We report accuracy (%), mean turns,              loads raw records into a database, removes repeated events, and
and tokens per question (thousands).                                        exposes a SQL tool. The final row shows the full compiled
                                                                            system. All rows use Qwen3.6 with ground-truth descriptions.
                         Basketball            Soccer                       Tokens are in thousands per question.

      Agent / Corpus Acc. Turns   Tok. Acc. Turns          Tok.
                                                                                                       Basketball           Soccer
      Ground-truth descriptions
                                                                                   Agent / Corpus Acc. Turns      Tok. Acc. Turns    Tok.
      Retrieval agent 39.5 13.8 700.1 30.0     14.8       935.1
      + VCC           74.0    8.3 240.2 62.0   17.1       593.6                    Coding agent   45.0    27.7 464.8 34.5      27.7 535.5
                                                                                   + Python       49.5    20.5 326.5 37.5      21.4 499.1
      Generated descriptions
                                                                                   + Direct SQL   55.0    22.6 451.0 48.5      20.7 484.0
      Retrieval agent 20.5 14.5 812.0 23.5     15.0 1,036.9
      + VCC           27.0 12.5 454.5 36.0     18.6 850.5                          + VCC          78.5    11.7 234.8 64.0      16.9 472.6


counts across periods instead of rates against the league                      The selected versions are evaluated on the same 200 test
norm, and one human judge accepts it while the other does                   questions in the seen-corpus setting. Compilation can re-
not. On the 159 answers on which the human judges agree,                    vise the representation, tools, and strategies of this starting
the model judges agree with their grades on 93.7–96.9% of                   system, including adding tools that perform computations
answers, and Qwen3.6 and Gemma-4 agree most closely                         over structured records.
(Table 22). All five answers on which Qwen3.6 differs are
accepted by Qwen3.6 and rejected by both human judges,                      Results. Starting from the retrieval agent with ground-
and four are numerical answers from compiled runs that dif-                 truth descriptions, compilation raises accuracy from 39.5%
fer from the reference by more than rounding. The human                     to 74.0% on basketball and from 30.0% to 62.0% on soccer,
judges therefore find a gain of 20.8 points from the raw to                 and reduces tokens per question from 700.1K to 240.2K and
the compiled runs, compared with 24.5 under Qwen3.6 and                     from 935.1K to 593.6K. With generated descriptions, com-
18.3–24.6 under the other judges, and the compiled runs                     pilation from the retrieval agent raises accuracy from 20.5%
are more accurate in every setting. Every judge, human or                   to 27.0% on basketball and from 23.5% to 36.0% on soc-
model, thus finds a gain of at least 18 points from the raw                 cer, and reduces tokens in both sports. The coding-agent
to the compiled runs.                                                       starting point achieves equal or higher final accuracy in ev-
                                                                            ery setting (Table 4), while compilation improves accuracy
D.4. Additional Baselines                                                   from either starting point and reduces tokens in most set-
                                                                            tings. Table 23 also shows why turns and tokens are treated
Compilation starting from the retrieval agent. We                           separately. On soccer, the compiled retrieval agent uses
also apply VCC to the retrieval agent described in Supp.                    more turns but fewer tokens per question with both kinds of
Sec. C.2. This starting system accesses event descrip-                      descriptions. Compilation can therefore reduce query cost
tions and documents through search, reading, and question-                  without reducing the number of interactions.
answering tools. We use Qwen3.6 with ground-truth de-
scriptions and a 40-turn limit. For each sport, VCC per-                    Python access on the raw corpus. The raw-corpus cod-
forms ten compilation iterations on the same 300 training                   ing agent runs read-only shell commands without a general-
questions, optimizes the same accuracy and query-cost ob-                   purpose interpreter (Table 14). To test whether this restric-
jectives, and selects the final version using the same 100                  tion limits the baseline, we give the same agent a Python
validation questions.                                                       interpreter in addition to its shell commands. Python ac-


                                                                      34
Table 25. Accuracy by evidence structure and graph depth.                 Table 26. Multimodal evidence ablation. The raw-corpus
Accuracy (%) of Qwen3.6 with ground-truth descriptions on the             coding agent and the selected basketball version, compiled with
seen-corpus test questions, grouped as in Tables 7 and 9. N is the        Qwen3.6 and ground-truth descriptions, are evaluated with both
number of questions in each group, and a question can fall in             modalities or with one modality on the 200 test questions.
several scope or dispersion groups.                                       Documents are game reports and statistics, and video is accessed
                                                                          through event descriptions. Tokens are in thousands per question.
                            Basketball          Soccer
       Group             N Raw VCC          N Raw VCC                               Agent / Corpus          Acc.     Turns    Tok.

       Scope                                                                        Coding agent on the raw corpus
       Single-game      145 58.6     86.2   92 59.8      87.0                       Documents and video      45.0     27.7   464.8
       Multi-game        82 47.6     82.9   62 21.0      62.9                       Documents only           18.5     28.9   412.2
       Season            40 52.5     82.5   64 23.4      51.6                       Video only               21.5     31.1   428.8
       Corpus-wide       63 6.3      58.7   94 5.3       45.7                       Coding agent with VCC
       Dispersion                                                                   Documents and video      78.5     11.7   234.8
       Localized        108 56.5     84.3 73    63.0     87.7                       Documents only           26.5     25.3   420.5
       Clustered         82 65.9     82.9 60    63.3     91.7                       Video only               69.0     15.0   256.7
       Distributed      110 53.6     87.3 95    47.4     74.7
       Widely dispersed 82 20.7      67.1 138   15.2     51.4
                                                                          into columns and link events to game context. Both results
       Graph depth                                                        use the same answering agent, turn limit, and ground-truth
       1–3               25 52.0     80.0 24 41.7        75.0             descriptions. On the same 200 test questions, iteration 2
       4–5              163 44.8     80.4 167 34.1       62.9
       6 or more         12 33.3     50.0   9 22.2       55.6
                                                                          reaches 69.0% accuracy with 14.0 turns and 230.2K tokens
                                                                          per question, compared with 55.0%, 22.6 turns, and 451.0K
                                                                          tokens for Direct SQL. The selected basketball system gains
cess raises accuracy from 45.0% to 49.5% on basketball                    a further 9.5 points over iteration 2. On soccer, Direct SQL
and from 34.5% to 37.5% on soccer, with fewer turns (Ta-                  and the selected compiled system use similar token counts
ble 24), while direct SQL reaches 55.0% and 48.5% and the                 per question (484.0K and 472.6K versus 535.5K on the raw
compiled corpus 78.5% and 64.0%. A general-purpose in-                    corpus), while the compiled system achieves 15.5 percent-
terpreter therefore leaves most of the gap to the compiled                age points higher accuracy in fewer turns (16.9 versus 20.7).
corpus.
                                                                          D.5. Performance by Evidence Structure
Query access and organization. The Qwen3.6 compila-
tion runs for both sports and both description settings each              Table 25 breaks down the main Qwen3.6 results by evi-
make their tables queryable through a database within their               dence scope, dispersion, and analysis-graph depth. We use
first three iterations (Supp. Sec. E.1). The gain could there-            the same saved answers and grading decisions as the main
fore come from query access itself or from how compila-                   experiments. A question belongs to an evidence category
tion organizes the records that the agent queries. To test                when at least one of its analyses has that requirement.
how much of the gain can be recovered by querying the raw                    Compilation improves accuracy in every group in Ta-
records directly, we evaluate a Direct SQL control on both                ble 25. For questions requiring corpus-wide analyses, bas-
sports. It loads the raw event, game, player, team, and report            ketball accuracy rises from 6.3% to 58.7% and soccer accu-
records into a database, with repeated events from overlap-               racy from 5.3% to 45.7%. For widely dispersed evidence,
ping clips removed, keeps each event description as a single              the corresponding gains are from 20.7% to 67.1% and from
text column, and gives the coding agent a query tool, with-               15.2% to 51.4%. These are among the largest gains in
out further organization.                                                 the table, and they occur on the questions central to video
    Direct SQL raises accuracy from 45.0% to 55.0% on                     corpus intelligence, whose evidence is spread across many
basketball and from 34.5% to 48.5% on soccer, while the                   games and scattered across files in the raw corpus.
selected compiled systems reach 78.5% and 64.0%, respec-
tively. These gains of 10.0 and 14.0 points over the raw cor-
                                                                          D.6. Multimodal Evidence Ablation
pus are measured after loading the records into a database,               VCI questions can require evidence from two modalities:
removing repeated events, and providing a SQL tool. To                    documents, namely game reports and statistics, and video,
compare two record organizations under the same query ac-                 accessed through event descriptions (Supp. Sec. A.2). To
cess, we use basketball iteration 2, the first compiled ver-              measure how much the compiled system relies on each
sion that queries its tables through a database (Table 28).               modality, we evaluate the selected basketball version com-
Both systems provide SQL access to deduplicated events.                   piled with Qwen3.6 and ground-truth descriptions on cor-
Direct SQL keeps each event description in a single text                  pora restricted to one modality. The documents-only corpus
column, while the compiled tables separate event attributes               removes the event descriptions, and the video-only corpus


                                                                     35
Table 27. Execution-time components for basketball                                                                    (a)                                          (b)
compilation. Stage times include the initial evaluation and ten                               10     8       5                                10     8         5
                                                                                         80
compilation iterations. Validation-question evaluation covers the                                                6
                                                                                               9                                                     9         6
three retained versions. Totals are computed before rounding.                                                                                            7




                                                                          Accuracy (%)
                                                                                         70    7 3       4                                      3
                                                                                                                                                     4
                                                                                                     2                                         2
                                                                                                                          1                                              1
               Component                        Hours                                    60
                                                                                                                                       100T                                        100T

               Proposal generation               0.91                                    50
                                                                                                                                   0                                           0
               New corpus builds                 0.17
               Execution checks                  0.02                                    40
               Training-question evaluation     24.04                                     10       15            20           25         40   250        300       350       400   850
               Grading of training answers       4.49                                                    Turns / query                               Tokens / query (K)

                                                                                                                     Baseline (0)         Pareto             100-turn
               Compilation subtotal             29.64
                                                                                                                     Other                Selected
               Validation-question evaluation    2.31
               Upfront total                    31.95                    Figure 26. Accuracy and query cost during compilation.
               300 subsequent queries           15.58                    Accuracy against (a) turns and (b) tokens per query with Qwen3.6
               Combined total                   47.52                    on the 300 basketball training questions. Numbers mark iterations
                                                                         under the 40-turn limit, with 0 for the raw corpus. Pareto marks
                                                                         the other retained versions, Other marks removed or discarded
removes the reports and statistics. Both keep the game in-               versions, and the star marks the selected version. The diamond is
formation, such as dates, teams, and final scores. For each              the raw-corpus agent with a 100-turn limit.
corpus, we rebuild the compiled system’s artifacts after re-
moving every component tied to the excluded modality, and
                                                                         ing Qwen3.6 on the 300 basketball training questions with
keep the agent, the remaining tools and strategies, and the
                                                                         ground-truth descriptions.
turn budget unchanged. We also evaluate the raw-corpus
coding agent on the same restricted corpora. Both agents                 Upfront cost. The initial evaluation and ten compilation
are most accurate with both modalities (Table 26). The                   iterations take 29.64 hours (Table 27). Evaluating the three
raw-corpus agent reaches 18.5% with documents only and                   retained versions on the 100 validation questions adds 2.31
21.5% with video only, compared with 45.0% with both,                    hours of wall-clock time, giving 31.95 hours of one-time
and the compiled system reaches 26.5%, 69.0%, and 78.5%.                 cost before subsequent questions are answered. On the
Compilation improves accuracy with every corpus, and the                 raw corpus, many turns go to locating files, retrying after
gain is largest with video only, from 21.5% to 69.0%, where              empty results or failed commands, and counting matches
the event descriptions that the compiled system organizes                one search at a time, and about one in five tool calls fails or
into tables remain available. These results reflect the design           returns nothing. The compiled corpus replaces these steps
of VCI, in which 79.7% of questions use evidence from                    with queries, so each turn interprets a larger result and com-
video events (Section 3.2), and 86.3% of basketball ques-                putes over it. The learned answer review then adds about
tions do (Table 10). Its questions combine this evidence                 two turns per question, which account for 27% of the se-
with game reports and statistics across the corpus, so nei-              lected version’s output tokens on these training questions.
ther modality alone suffices.                                            As a result, the selected version uses fewer than half as
D.7. Compilation Cost and Amortization                                   many turns but generates about twice as many output to-
                                                                         kens per turn. Its output per question stays similar (9.1K
Time measurements. We measure compilation cost in                        versus 9.4K tokens) while input tokens fall by 39%, and
execution time rather than tokens, because compilation in-               because query time is dominated by output generation, it
cludes corpus construction and indexing, which consume                   changes little, from 198.22 to 186.93 seconds per question.
no model tokens, as well as model calls. Compilation is a                At this rate, 300 queries over the compiled corpus account
one-time cost paid once per corpus, analogous to training,               for 15.58 hours of cumulative query time, bringing the total
whereas query time is paid again for every subsequent ques-              including compilation and validation to 47.5 hours.
tion. We record proposal generation, new corpus builds,
execution checks, training-question evaluation, and grading              Compilation versus longer investigation. Compilation
separately. Evaluation and grading during compilation use                spends additional compute before any question is answered.
wall-clock time, with the training questions answered con-               A natural alternative is to give the raw-corpus agent more
currently. Reused build artifacts are not charged again. For             turns to investigate each question at query time. Raising the
answering subsequent questions, we use the mean execution                raw-corpus agent’s turn limit from 40 to 100 improves ac-
time per question, including tool execution, and multiply it             curacy from 44.0% to 53.0% on the 300 training questions
by the number of questions. We measure these costs us-                   and from 45.0% to 49.0% on the 200 held-out questions.


                                                                    36
                  450                                                                                                                    Investigation tokens        Fixed prompt × calls       Training accuracy
                                                                      Baseline        Iter 5
                                                                      Iter 2          Iter 10 (final)                                                                                                     100
 Amortized time


                                                                      Iter 3
  per query (s)


                  350                                                                                                                   400




                                                                                                              Tokens per question (K)




                                                                                                                                                                                                                Training accuracy (%)
                                                                                                                                                                                                          80

                  250                                                                                                                   300
                                                                                                                                                                                                          60

                  150                                                                                                                   200
                                                                                                                                                                                                          40
                            0                3k             6k                   9k                12k
                                                   Cumulative queries                                                                   100                                                               20
                                                                                           10,187
                       10                           4,071
                                                                                                                                          0                                                               0
                        8
                                                                                                                                                0    1    2      3    4   5    6    7       8   9   10
           Iteration




                        6                                                                                                                                       Compilation iteration
                                   1,075
                        4                          4,013
                                  548                                                                         Figure 28. Query cost during basketball compilation. The bars
                        2
                            454            1,815                                                              split the tokens per question on the 300 training questions with
                        0                                                                                     ground-truth descriptions into investigation tokens and the fixed
                            0           2k          4k           6k          8k              10k
                                                                                                              prompt repeated in every model call. The line shows training
                                    Queries to recover compilation cost
                                                                                                              accuracy. Bar totals equal the token values in Table 28.
Figure 27. Compilation cost and query-time savings. The top                                                   Compilation lengthens the fixed prompt but cuts investigation
panel shows amortized time per query at selected iterations. The                                              tokens by 58%, so the selected version (iteration 10) uses 38%
dashed line marks the mean query time on the raw corpus under                                                 fewer tokens than the raw corpus (iteration 0).
the 40-turn limit. The bottom panel shows the queries needed to
recover each iteration’s upfront cost. The cost of the selected                                               compares this recovery across iterations. Because later iter-
version includes validation-query execution and is recovered after                                            ations add upfront work and change query latency, the ver-
10,187 queries relative to the 40-turn raw-corpus agent. Earlier                                              sion selected for validation accuracy is not the one that re-
iterations show compilation cost through that iteration.                                                      covers its cost earliest. In every comparison, the compiled
                                                                                                              corpus answers each question faster than the raw corpus, so
With the original 40-turn limit, the compiled system reaches                                                  its one-time cost is recovered with continued use, while its
78.0% and 78.5%, respectively. At the baseline’s measured                                                     accuracy gain applies from the first question.
7.14 seconds per turn, the 100-turn allowance corresponds
to 713.96 seconds per question, or 59.5 hours for 300 ques-                                                   D.8. Query Cost Decomposition
tions. In Figure 26, the 100-turn agent (diamond) uses more                                                   The tokens per question that we report as query cost consist
turns and tokens than any compiled version, yet its accu-                                                     of two parts. The fixed part is the instructions and tool de-
racy is below that of every version from the first iteration                                                  scriptions sent with every model call, so its cost grows with
onward. For this agent, organizing the corpus therefore im-                                                   both their length and the number of calls. The investiga-
proves accuracy far more than allowing longer investiga-                                                      tion part covers the rest, mainly the tool and model outputs
tions of the raw corpus.                                                                                      that accumulate as the agent investigates. Figure 28 sepa-
                                                                                                              rates the two parts for each iteration of basketball compi-
Cost recovery. Let C be the upfront cost, tb the mean
                                                                                                              lation with ground-truth descriptions. Investigation tokens
query time on the raw corpus, and tc the mean query time
                                                                                                              fall by 58%, from 323.9K to 135.8K per question, and most
on the compiled corpus. For the 40-turn raw-corpus base-
                                                                                                              of the reduction comes at iteration 2, when the event ta-
line, tb = 198.22 seconds per question, compared with
                                                                                                              bles become queryable. The fixed part grows from 3.1K
tc = 186.93 seconds for the selected compiled corpus. For
                                                                                                              to 9.4K tokens per call as later iterations add table descrip-
N subsequent questions, the respective costs are N tb and
                                                                                                              tions, schema notes in the SQL tool, and the strategy cat-
C + N tc . When tb > tc , the first query count at which
                                                                                                              alog, and its share of the tokens rises from 21% to 47%.
compilation is no more costly is
                                                                                                              Compilation therefore increases the fixed cost of each call
                          
                               C
                                                                                                             but reduces the cost of the investigation itself far more, so
                    N⋆ =               .               (2)                                                    the selected version uses 38% fewer tokens per question
                            tb − t c
                                                                                                              than the raw corpus. The same holds on the 200 test ques-
Using the unrounded upfront cost and the observed mean                                                        tions, where investigation tokens fall from 378.6K on the
query times, cost recovery occurs after 10,187 questions rel-                                                 raw corpus to 125.2K with the selected version, whereas di-
ative to the 40-turn baseline, and after 451 questions relative                                               rect SQL access leaves them nearly unchanged at 370.2K
to the 100-turn baseline’s measured query time. Figure 27                                                     (Supp. Sec. D.4).


                                                                                                         37
E. Compilation Histories and Agent Behavior                             Changes inherited by the selected versions. For basket-
                                                                        ball with ground-truth descriptions, iteration 6 is discarded
This section reports the compilation histories (Supp.                   and iteration 7 instead starts from iteration 5. The selected
Sec. E.1), the contents of the selected basketball compiled             iteration 10 inherits the queryable event tables, answer re-
corpus (Supp. Sec. E.2), how VCC derives its proposals                  view, multiple calls per turn, and four analysis procedures
from execution traces (Supp. Sec. E.3), how learned tools               developed along its sequence of earlier versions. For soccer
and strategies change agent executions (Supp. Sec. E.4),                with generated descriptions, the selected iteration 9 com-
how the agent handles errors in generated descriptions                  bines the shorter tool-output context introduced at iteration
(Supp. Sec. E.5), and a remaining failure case (Supp.                   8 with the multiple calls per turn introduced at iteration 7.
Sec. E.6).                                                              Both proposals start from the same earlier version, iteration
                                                                        3. With generated basketball descriptions, validation selects
E.1. Compilation Histories                                              iteration 8 even though iteration 10 has higher training accu-
Tables 28–31 report the compilation iterations for basket-              racy, illustrating why final selection uses separate validation
ball and soccer under ground-truth and generated descrip-               questions.
tions. Table 32 reports the three iterations run with GPT-5.6
                                                                        Compilation with GPT-5.6. Table 32 gives the changes
as the coding agent on basketball. Iteration 0 is the starting
                                                                        made with GPT-5.6 as the coding agent. To limit the cost
coding agent on the raw corpus. Each later row records a
                                                                        of repeated GPT-5.6 evaluations, we run three compilation
proposed change and its evaluation on the same 300 train-
                                                                        iterations for this agent. Validation selects iteration 3 with
ing questions for that sport. The From column identifies the
                                                                        95.0% accuracy. On the 200 test questions, it reaches 91.0%
earlier version used as the starting point. Changes are de-
                                                                        with 6.1 turns and 51.0K tokens per question, as reported in
scribed relative to that version, so the selected system need
                                                                        Table 2. In these three iterations, every retained change is
not include every preceding proposal. The component la-
                                                                        to the representation. VCC builds play tables joined with
bels refer to the representation (R), tools (T ), and strategies
                                                                        game, player, and team statistics and extends them with
(S). A change may target more than one component.
                                                                        scoring links and season statistics, which GPT-5.6 queries
Version retention and final selection. Retained means                   with its terminal commands. With Qwen3.6, compilation
that a version remains in the retained set after compilation.           also adds a tool for querying these tables, multiple calls per
Removed means that it was retained when first evaluated but             turn, answer review, and analysis procedures. The GPT-
was later dominated by another version. Discarded means                 5.6 version therefore contains no strategies, such as the an-
that it was dominated when first evaluated. The selected                swer review that leads GPT-5.6 to recheck its answers on
version is marked in bold. Each caption gives the selected              the Qwen3.6 corpus and keeps its tokens per question high
version’s accuracy on the 100 validation questions used for             (Section 6.2).
selection and on the 200 test questions.                                E.2. The Selected Basketball Compiled Corpus
Compilation trajectories. With ground-truth descrip-                    The selected basketball version under ground-truth descrip-
tions, both sports first turn the event descriptions into tables        tions is iteration 10. It reuses the database built at iteration
with game context and then make them queryable, which                   9, adds database values and corrections to the SQL tool,
raises training accuracy from 57.7% to 67.0% in basketball              and retains the four analysis procedures introduced at itera-
and from 52.3% to 55.0% in soccer. Later changes build on               tion 8. The representation groups deduplicated plays, game
these tables in sport-specific ways. Basketball adds scoring            summaries, entities, possessions, and official statistics into
categories, possession sequences, official statistics, answer           related tables. Some columns separate the fields stated in
review, and analysis procedures, reaching up to 79.3%. Soc-             each event description, such as the shot type, hand, defen-
cer separates player identities from event wording, reinves-            sive contest, and defender. Other columns are computed by
tigates premature give-up answers, adds game-level statis-              combining events, such as team possessions, added at itera-
tics, and links goals to their contributing players, reaching           tion 3, and score differences, changes of lead, and whether
up to 64.0%. With generated descriptions, the changes in-               a lead lasts to the end of the game, added at iteration 9
stead address descriptions that omit or misattribute details.           (Table 28). Figure 30 lists their units and representative
Basketball parses the descriptions into actions and players             columns from this database, and Table 35 gives the added
and checks counts derived from them against official statis-            tool interface. Game identifiers link event records to game-
tics, rising from 11.3% to at most 25.7%. Soccer manages                level context and statistics, and the play sequence and score
turns and context, keeping the agent within its budget as it            fields let the agent filter by time without reconstructing them
reads long, less informative descriptions, rising from 18.0%            for each question. Figure 31 lists the four procedures as they
to at most 34.3%. Supp. Sec. D.8 separates the query cost of            appear in the catalog, and Figure 32 gives the full body of
each basketball iteration into fixed and investigation tokens.          one procedure.

                                                                   38
Table 28. Basketball compilation with ground-truth descriptions. All metrics are measured on the 300 training questions. Accuracy is
in percent and tokens are in thousands per question. From gives the parent version, and components are the representation (R), tools (T),
and strategies (S). Status describes retention at the end of compilation. Retained versions remain after compilation, Removed versions
were retained and later dominated on accuracy, turns, and tokens, and Discarded versions were dominated when first evaluated. The
selected version is bold. Validation selects iteration 10, with 78.0% accuracy on the validation questions and 78.5% on the test questions.


          Iter. From Component Change                                                                      Acc. Turns   Tok. Status

             0     – –            Raw corpus and terminal commands.                                        44.0   27.8 410.3 Removed
             1     0 R            Remove repeated events from overlapping clips and write event tables 57.7       23.4 376.2 Removed
                                  that split each description into fields and add game context.
             2     1 R, T         Load the tables into SQLite and add a tool for SQL queries.              67.0   15.4 248.4 Retained
             3     2 R, T         Add scoring categories and sequences of team possession, with guid- 75.0        15.2 255.4 Removed
                                  ance on the columns.
             4     3 R            Add official player and team statistics by period and game.              76.7   16.0 287.9 Removed
             5     4 S            Review the draft answer against the question and evidence before ac- 79.0       16.7 314.8 Removed
                                  cepting it.
             6     5 R            Revise when scores are updated and how points are assigned to scoring 76.0      16.5 308.6 Discarded
                                  events.
             7     5 T            Allow up to four independent tool calls in one agent turn.               76.7   14.3 292.2 Removed
             8     7 S            Add four procedures for counting, investigating game intervals, locating 79.3   14.0 291.0 Retained
                                  events, and comparing rates.
             9     8 R, T         Precompute score differences, changes of lead, and whether a lead lasts 77.3    14.1 273.0 Removed
                                  to the end.
           10      9 T            Show database values in the SQL schema and suggest corrections for 78.0         12.6 254.5 Retained
                                  unmatched values or columns.


Table 29. Soccer compilation with ground-truth descriptions. All metrics are measured on the 300 training questions. Accuracy is in
percent and tokens are in thousands per question. Columns and status follow Table 28. The selected version is bold. Validation selects
iteration 9, with 63.0% accuracy on the validation questions and 64.0% on the test questions.


          Iter. From Component Change                                                                      Acc. Turns   Tok. Status

             0     – –            Raw corpus and terminal commands.                                        39.7   28.1 542.6 Removed
             1     0 R            Write event and statistics tables with game context and score changes.   52.0   23.8 548.4 Removed
             2     1 T, S         Show the remaining turn budget and reserve the final turn for an answer. 52.3   23.2 516.1 Removed
             3     2 T            Add SQL access to the existing tables, including joins and numerical 55.0       17.3 393.6 Removed
                                  operations.
             4     3 R            Separate player identities from recurring event wording and store their 55.0    16.7 366.7 Retained
                                  roles explicitly.
             5     4 T, S         Return premature or unsupported give-up responses for further investi- 63.0     17.6 414.0 Retained
                                  gation.
             6     5 R            Add game-level statistics for all games and distinguish their coverage 60.3     16.3 414.8 Retained
                                  from video events.
             7     6 R            Group events into sequences while the ball remains in play and under 63.7       17.4 445.2 Removed
                                  team control.
             8     7 R            Link each goal to its scorer, assists, and other contributing players.   64.0   16.4 425.8 Retained
             9     8 R            Trace the events leading to each goal, including how the scoring team 62.3      15.8 445.9 Retained
                                  gained the ball.
            10     8 S            Add five procedures for defining groups, measuring rates, explaining 61.7       16.2 416.1 Retained
                                  changes, computing counterfactual results, and checking comparisons.



                                                                         39
Table 30. Basketball compilation with generated descriptions. All metrics are measured on the 300 training questions. Accuracy is in
percent and tokens are in thousands per question. Columns and status follow Table 28. The selected version is bold. Validation selects
iteration 8, with 29.0% accuracy on the validation questions and 27.0% on the test questions.


          Iter. From Component Change                                                                        Acc. Turns    Tok. Status

             0     – –            Raw corpus and terminal commands.                                          11.3    29.9 467.5 Removed
             1     0 R            Write tables of games, player and team statistics, and video descriptions. 23.0    27.3 592.6 Removed
             2     1 R            Parse generated descriptions into shot, player, team, and action at- 20.7          27.0 554.4 Removed
                                  tributes.
             3     2 R, T         Load the derived tables into SQLite and add SQL access.                    19.0    21.6 448.8 Removed
             4     3 R            Recover multiple actions within each description and separate actors 22.3          21.3 457.6 Removed
                                  from defenders.
             5     4 S            Review the draft answer and check description-derived counts against 21.7          22.5 454.6 Removed
                                  official statistics.
             6     4 R            Check attributed shooters and assists against the available player statis- 21.0    20.1 427.5 Removed
                                  tics.
             7     4 S            Add five analysis procedures that use score changes and official statistics 22.0   20.4 434.0 Removed
                                  to check counts.
             8     4 T            Add a tool that reconstructs scoring sequences and interval totals using 24.0      18.2 417.0 Retained
                                  descriptions and statistics.
             9     8 T            Use official statistics for complete periods and bounded estimates for 25.3        18.7 463.2 Removed
                                  partial periods.
            10     9 R            Assign teams to described shots using scores and other players when the 25.7       17.6 424.9 Retained
                                  shooter is unmatched.


Table 31. Soccer compilation with generated descriptions. All metrics are measured on the 300 training questions. Accuracy is in
percent and tokens are in thousands per question. Columns and status follow Table 28. The selected version is bold. Validation selects
iteration 9, with 40.0% accuracy on the validation questions and 39.5% on the test questions.


          Iter. From Component Change                                                                       Acc. Turns     Tok. Status

            0      – –            Raw corpus and terminal commands.                                          18.0    34.2 744.4 Removed
            1      0 R            Write game, statistics, roster, and video-description tables with shared 30.7      28.8 760.7 Removed
                                  identifiers.
            2      1 T            Add SQL access to the derived tables and game reports.                     30.0    25.8 673.8 Removed
            3      2 T, S         Track the remaining turns, avoid exact repeated calls, and reserve the 34.3        23.8 671.7 Retained
                                  final turn for an answer.
            4      3 S            Add a procedure for explaining changes through their contributing fac- 32.0        24.2 660.5 Removed
                                  tors.
            5      3 T, S         Reject empty answers and unfinished plans so investigation can con- 33.0           24.3 660.7 Removed
                                  tinue.
            6      3 R, T         Index described goals, penalties, and other key moments with match 32.3            23.6 576.2 Retained
                                  times and player checks.
            7      3 T            Allow up to four independent tool calls in one turn.                       33.3    21.6 659.8 Retained
            8      3 T            Shorten older tool outputs in later requests while keeping recent outputs 33.3     25.2 485.8 Retained
                                  available.
            9      8 T            Combine shorter context with multiple calls per turn and preserve the 31.0         22.3 484.2 Retained
                                  latest batch outputs.
           10      3 T            Add a tool for retrieving matching descriptions together with surround- 31.3       25.3 817.4 Discarded
                                  ing events.




                                                                        40
Table 32. Basketball compilation with GPT-5.6. All metrics are measured on the 300 training questions with ground-truth descriptions.
Accuracy is in percent and tokens are in thousands per question. Columns and status follow Table 28. The selected version is bold.
Validation selects iteration 3, with 95.0% accuracy on the validation questions and 91.0% on the test questions.


          Iter. From Component Change                                                                    Acc. Turns    Tok. Status

            0      – –           Raw corpus and terminal commands.                                       84.3    12.1 103.8 Removed
            1      0 R           Build deduplicated play tables and joined game, player, and team statis- 91.7   6.3   46.2 Retained
                                 tics for direct terminal queries.
            2      1 R           Link assists and beaten-defender attributes to scoring events, including 92.3   6.2   47.1 Retained
                                 free throws.
            3      2 R           Add season-statistics tables and guidance for selecting the appropriate 93.7    6.1   51.7 Retained
                                 season-average baseline.


E.3. How VCC Proposes Changes                                             preserves every output from the latest turn so the agent can
                                                                          read a complete batch before any of its outputs are short-
The proposal records show how VCC uses the agent’s exe-
                                                                          ened. Relative to iteration 8, mean turns decrease from 25.2
cution traces and the outcomes of earlier versions to decide
                                                                          to 22.3, while training accuracy decreases from 33.3% to
what to change. We trace three proposals from the observed
                                                                          31.0%. The version remains in the retained set and is sub-
execution behavior to the changes VCC makes and their
                                                                          sequently selected using the separate validation set (Supp.
measured effects. All metrics in this subsection are mea-
                                                                          Sec. E.1). Proposals can thus combine earlier changes, and
sured on the 300 training questions unless stated otherwise.
                                                                          evaluation decides whether the trade-off is retained.
Replacing repeated analysis code with a reusable opera-
tion. At basketball iteration 2 with ground-truth descrip-                E.4. Agent Execution Case Studies
tions, VCC examines the incorrect answers and execution                   Trajectories on test questions. Figure 29 compares the
traces from iteration 1. The traces show the agent writing                raw-corpus agent with the selected compiled version on one
shell programs to aggregate event tables across seasons and               test question per sport that only the compiled version an-
recover sequences of events within games. Of the 300 ques-                swers correctly. All runs use Qwen3.6 with ground-truth
tions, 42 exhaust the turn budget. VCC proposes loading the               descriptions. On the raw corpus, the agent spends most
existing tables into a SQLite database and adding a read-                 of its turns locating files, retrying commands that are re-
only SQL tool, so these analyses become database queries.                 jected or return nothing, and parsing individual games. It
The resulting version increases accuracy from 57.7% to                    reaches the 40-turn limit without an answer in basketball
67.0% and reduces mean turns from 23.4 to 15.4.                           and hockey. In soccer, it reads clip files line by line, misses
                                                                          the start of the possession, and counts 10 passes instead of
Changing how existing tools are used. At basketball it-                   19. With the compiled corpus, the agent answers each ques-
eration 7, VCC compares earlier versions and inspects the                 tion in 6 to 9 turns by querying tables of games, plays, goal
tool calls in iteration 5’s traces. It finds that the model some-         chains, or goals. In basketball, the learned answer review
times requests several calls in one response, while the exe-              checks the draft, and the agent keeps its answer.
cution loop runs only the first. VCC starts from iteration 5,
which was retained at that point, rather than the discarded               Effects of individual changes. Each comparison runs a
iteration 6, and allows up to four independent calls per turn.            version and the version derived from it by one change sep-
It also updates the instructions to keep calls that depend on             arately on the same training question, so the later version
earlier outputs in separate turns. The corpus tables are un-              does not revise the earlier version’s answer. The examples
changed, while mean turns decrease from 16.7 to 14.3. Ex-                 cover representation and strategy changes in both sports,
ecution traces can thus motivate a change to tool execution               and Table 33 summarizes their answers and query costs.
without rebuilding the representation.
                                                                          Representing the quantity a question asks about. The
Combining changes from different earlier versions.                        first basketball question asks, over the 2018–19 through
For soccer with generated descriptions, iterations 7 and 8                2021–22 seasons, what percentage of teams that won each
both start from iteration 3 but address different costs. Iter-            of the first three quarters outright also won the fourth quar-
ation 7 allows multiple calls per turn. Iteration 8 shortens              ter outright. Iteration 3 has no scores by quarter, so the agent
older tool outputs in subsequent model requests. At iter-                 compares the cumulative score at the end of each quarter. It
ation 9, VCC compares their results and code, starts from                 therefore counts teams that lead after each quarter rather
iteration 8, and adds iteration 7’s multiple calls per turn. It           than teams that win each quarter, and answers 85.2%. It-


                                                                     41
(a) Basketball. Across the 2018–19 through 2021–22 seasons, in games where both teams scored at least 120 points, which offensive action gave winners the
largest average season-by-season advantage over losers in share of field-goal attempts? Reference answer: Post-up.


                                                                                                                                                                       40 turns, 650K tokens
 Raw corpus
                                                                                                                                                                       ✗ No answer
                                        1                                           2                                                3                          4
                       1 Explores files and formats          2 Filters 120-point games 3 Parses one game’s stat text 4 Budget ends, no answer

                                        review
                                                                                                                                                                       6 turns, 79K tokens
 Compiled corpus                                ✓
                                                                                                                                                                       ✓ Post-up
                           1       2    3       4
                       1 Counts 120-point games 2 Play-type shares per season 3 Averages the advantage 4 Draft reviewed, answer kept


(b) Soccer. Brighton’s first goal in their 3–2 defeat at Chelsea in December 2023, scored by Facundo Buonanotte just before half-time, came at the end of a long spell
of possession. How many of the passes in that move were made by Brighton’s goalkeeper and back four? Reference answer: 19.


                                                                                                                                                                       34 turns, 503K tokens
 Raw corpus                                                                                                                                  ✗
                                                                                                                                                                       ✗ 10
                                                    1                                   2                           3                        4
                       1 Finds the Chelsea match 2 Greps clips for the goal 3 Reads raw clip JSON lines 4 Answers 10 (wrong)


                                                                                                                                                                       7 turns, 113K tokens
 Compiled corpus                                    ✓
                                                                                                                                                                       ✓ 19
                       1       2        3           4
                       1 Finds the match            2 Gets the goal’s chain 3 Counts passes in possession 4 Answers 19


(c) Hockey. From 2019–20 through 2022–23, which two skaters, each in two different seasons, were at fault on an opponent’s goal and then scored the game-winner
in the same game? Reference answer: Vladislav Gavrikov and Jimmy Vesey.


                                                                                                                                                                       40 turns, 1286K tokens
 Raw corpus
                                                                                                                                                                       ✗ No answer
                                        1                                               2                                                3                      4
                       1 Finds the fault wording          2 Parses one game with jq 3 Retries scans; loops rejected 4 Budget ends, no answer


                                                                                                                                                                       9 turns, 183K tokens
 Compiled corpus                                                             ✓
                                                                                                                                                                       ✓ Gavrikov, Vesey
                           1                2                     3          4
                       1 Reads blame, winner fields           2 Joins blamed players to winners 3 Verifies each player’s games   4 Answers Gavrikov and Vesey

   Navigate        Search              Read             Count or parse           SQL query       ✓ ✗ Answer             Turn limit reached       Failed, empty, or rejected call


Figure 29. Agent trajectories on test questions. For one test question per sport, the raw-corpus agent and the selected compiled version
are run with Qwen3.6 and ground-truth descriptions. Each block is one tool call, ordered from left to right, and its color indicates the
purpose of the call. Red dots mark calls that failed, returned nothing, or were rejected. Numbered brackets group calls into the stages
listed below each row. The last block shows the answer, or that the turn limit was reached without one.

eration 4 adds official team statistics by period. The agent                                            Following a learned analysis procedure. The second
compares each team’s points with its opponent’s in every                                                soccer question asks what share of the points Everton took
quarter in a single query and answers 37.9% in 3 turns.                                                 in the 2023–24 Premier League footage depended on goals
                                                                                                        from set pieces, excluding penalties. Both versions find
                                                                                                        the same matches and the same set-piece goals. Iteration
Replacing a long reconstruction with one query. The                                                     8 counts every point from a match with a set-piece goal
first soccer question asks which players took part in ev-                                               as dependent on it and answers 7 of 7 points. Iteration 10
ery goal that a club scored in the 2023–24 Premier League                                               activates a learned procedure for counterfactual results, re-
footage from a move starting with its own goal kick, with-                                              moves the set-piece goals, and recomputes each result, so
out the opponents winning the ball. Iteration 6 tries to re-                                            only 5 of the 7 points depend on those goals.
build these moves from 1,192 goal-kick events. Two of its
queries exceed the time limit, and it then inspects matches                                             Further investigation after reviewing a draft answer.
one at a time until it reaches the 40-turn limit without an an-                                         The second basketball question asks how Orlando and
swer. Iteration 7 groups events into sequences in which the                                             Brooklyn performed on two-point shots between Brook-
ball remains in play under one team’s control. The agent                                                lyn’s largest lead and Orlando’s subsequent first lead in their
selects the sequences that start with a goal kick, end in a                                             February 24, 2020 game. At iteration 4, the agent counts
goal, and contain no opponent possession, which identi-                                                 only events labeled as ordinary two-point makes or misses
fies Chelsea’s four goals, and reads their players to answer                                            and reports Orlando making 9 of 9 attempts, omitting two
Moisés Caicedo and Conor Gallagher in 12 turns.                                                        successful shots followed by a foul. At iteration 5, the


                                                                                                  42
Table 33. Effects of individual changes. Each example runs a               it. The tool lists this basket as made by one of three Indiana
version and the version derived from it by one change on the               players. The agent then finds in the box score that Turner
same training question, using Qwen3.6 and ground-truth                     has no turnovers and that Lamb’s two turnovers and one
descriptions. Each heading names the question and the change it
                                                                           field goal fall in the fourth quarter, and it answers Jeremy
isolates. Tokens are in thousands per question.
                                                                           Lamb in 25 turns. The raw-corpus agent notices this con-
                                                                           flict only at turn 38 and, at the turn limit, answers Myles
   Iter. Final answer                         Correct Turns    Tok.
                                                                           Turner from the descriptions.
   Basketball, quarters won: official statistics
     3 85.2% (1,311 of 1,538)                    No       9   105.1        Visual details without another record. The soccer ques-
     4 37.9% (195 of 514)                        Yes      3    27.4        tion asks which combination of foot and goalmouth location
   Soccer, goal-kick moves: possession sequences
                                                                           all four goals scored from shots shared in Burnley’s 4–1 loss
     6 No answer within the turn limit       No          40 2,419.5        to Chelsea in October 2023. In the ground-truth descrip-
     7 Caicedo and Gallagher                 Yes         12 178.0          tions, all four are left-footed finishes into the bottom right
                                                                           corner. The generated descriptions describe three of these
   Soccer, points from set pieces: analysis procedures
                                                                           shots as right-footed toward the bottom left, one of them as
     8 All 7 of 7 points                        No        8   139.0
    10 5 of 7 points                           Yes        7   116.5
                                                                           off target, omit the foot and placement of the penalty, and at-
                                                                           tribute two of the goals to other players. The compiled ver-
   Basketball, shots during a comeback: answer review                      sion for generated descriptions compares the goal descrip-
     4 Orlando 9/9; Brooklyn 4/13            No        7      138.1
                                                                           tions with the player statistics and the match report and cor-
     5 Orlando 11/11; Brooklyn 4/13         Yes       16      409.3
                                                                           rects the scorers. Neither source records the foot or the goal-
                                                                           mouth location, so the agent takes both from the descrip-
learned review asks the agent to check its draft against the               tions and answers right foot and bottom left corner. With
question’s premises, conditions, and evidence. The agent                   ground-truth descriptions, the corresponding compiled ver-
finds that its draft uses the wrong interval, corrects it to run           sion answers correctly in 5 turns. Together, the two cases
from Brooklyn’s 19-point lead to Orlando’s first lead, and                 show that compilation helps the agent correct description
recomputes the counts with the event attributes that include               errors when another record contains the same fact, whereas
shots followed by a foul. Its final answer, Orlando 11 of 11               errors in details that only the video records remain, which
and Brooklyn 4 of 13, matches the reference answer, at a                   lowers accuracy with generated descriptions (Table 4).
cost of 16 turns and 409.3K tokens compared with 7 turns
and 138.1K tokens at iteration 4.                                          E.6. A Remaining Failure Case
                                                                           Even with directly queryable records, the agent can incor-
E.5. Agent Behavior with Generated Descriptions                            rectly translate a question’s temporal scope into the events
Generated descriptions preserve the game context more re-                  it aggregates. We examine a training question answered by
liably than the identities of players. Across all clips, the               the selected basketball version, iteration 10, with ground-
score stated in a generated basketball description matches                 truth descriptions.
the ground truth in 90.5% of clips, but only 17.1% of the                  Including an event from the preceding interval. The
player names in the ground-truth descriptions appear in the                question asks what share of Charlotte’s points Kemba
generated text exactly as written. In soccer, 21.5% of the                 Walker scores after his personal scoring run puts the team
names appear, and 68.8% of the ground-truth goal clips are                 eight points ahead, through the end of a game that goes
also described as goals. Table 34 shows descriptions that                  to double overtime. Answering requires linking the run
are nearly correct, partly wrong, badly wrong, or missing                  described in the game report to its endpoint in the event
details.                                                                   records, then counting the subsequent points for Walker and
Checking descriptions against official records. The                        his team. The agent identifies the endpoint as Walker’s
basketball question asks which Indiana player both com-                    three-pointer with 3:20 remaining in the fourth quarter,
mitted multiple turnovers and made Indiana’s only field                    which makes the score 104–96. The aggregation also counts
goal during Philadelphia’s 31–6 closing run on January 31,                 that basket, which completes the preceding run rather than
2021. The answer is Jeremy Lamb. The generated descrip-                    following it. It therefore counts seven points for Walker
tions attribute that basket to Doug McDermott and Lamb’s                   out of 31 for Charlotte, rather than four out of 28, and an-
two turnovers to Myles Turner, and Lamb’s name does not                    swers 22.6% instead of about 14%. The review repeats the
appear in this game’s generated descriptions. The com-                     calculation with the same boundary and leaves the answer
piled version for generated descriptions includes a tool that              unchanged. This failure occurs when converting a narrative
assigns a basket to the described shooter only when that                   time reference into the precise evidence interval needed for
player’s official box score for the quarter still has room for             aggregation.


                                                                      43
Table 34. Ground-truth and generated descriptions of the same clips. The generated descriptions come from the video model in Supp.
Sec. C.1. Each description is summarized by its fields, and fields that differ are shown in bold.

Sport        Ground-truth description                                Generated description                                Difference

Basketball   Aldridge · 3PT made, jumper from the point · catch Aldridge · 3PT made, jumper from the point ·              Nearly correct: play type and
             and shoot · right hand, uncontested · defender Theis pick’n’pop · right hand, uncontested · defender         defender.
             · assist DeRozan · 43–43                             Tatum · assist DeRozan · 43–43

             Lamb · 2PT made, floater with a quick first step        McDermott · 2PT made, jumper from the short          Partly wrong: shooter,
             from the high post · catch and drive · right hand,      corner · catch and drive · right hand, contested ·   passer, defender, court area,
             contested · defender Thybulle · assist McConnell ·      defender Simmons · assist Turner · 106–96            and shot type.
             106–96

             Howard · free throw made · 108–113                      Simmons · free throw missed · 108–121                Badly wrong: shooter, result,
                                                                                                                          and score.

Soccer       Saka dribbles at Klich and keeps the ball → Saka        Saka duels Ayling, then Koch, and keeps the ball →   Nearly correct: the opposing
             scores, left foot, bottom left, past Meslier            Saka scores, left foot, bottom left, past Meslier    players.

             Ouattara dribbles at van Dijk → Ouattara crosses,       Kerkez passes to Solanke → Solanke passes, assist    Partly wrong: scorer, passers,
             assist → Billing scores, right foot, low middle, past   → Christie scores, right foot, bottom left, past     and placement.
             Alisson                                                 Alisson

             Palmer · penalty scored · left foot · bottom right ·    Palmer · penalty scored · foot not stated ·          Missing details: foot and
             past Trafford                                           placement not stated                                 placement.



  Selected basketball database

  Table                        Unit                                  Main columns

  plays                        One deduplicated event                Event. game_id, seq, period, clock, gsec, team,
                                                                     player, action, pts, assist
                                                                     From the description. area, finish, move, playtype,
                                                                     hand, contest, defender
                                                                     Computed across events. margin_before, margin_after,
                                                                     ahead_for_good, poss, poss_start
  games                        One game                              game_id, date, season, team1, team2, winner,
                                                                     lead_changes, times_tied, winner_max_deficit
  players, teams               One entity in a season                season, id, name, team, games_played
  possessions                  One team possession                   game_id, poss, offense, defense, start_clock,
                                                                     end_clock, first_seq, last_seq, pts, fga, fgm,
                                                                     tov
  player_periods,              One player or team in a               game_id, period, team, opponent, points,
  team_periods                 game period                           rebounds, assists, field_goals_made,
                                                                     field_goals_attempted
  player_games,                One player or team in a               game_id, team, opponent, won, points, rebounds,
  team_games                   game                                  assists, field_goals_made, field_goals_attempted


Figure 30. Tables in the selected basketball corpus. Each table’s unit and main columns are listed from the database used by iteration
10. In plays, seq orders events within a game, gsec is the elapsed game time in seconds, and pts is the points scored on the play.
area, finish, move, and playtype give the court area, shot type, dribble move, and offensive play type. margin before and
margin after are the team’s score difference before and after the play, ahead for good marks the play after which the winner
keeps the lead to the end, and poss and poss start give the possession number and how it began. lead changes, times tied,
and winner max deficit summarize each game’s score flow, and fga, fgm, and tov give field goals attempted, field goals made,
and turnovers in a possession.


                                                                           44
Table 35. SQL tool in the selected basketball version. The agent sees this description followed by the database schema, summarized in
Figure 30, and supplies one query. Queries return tab-separated rows or an error with column and value suggestions.

  SQL tool in the selected basketball version
  Tool. sql

  Input. One required string argument, query.

  Description. Run one read-only SQLite query (SELECT or WITH ... SELECT) against the play-by-play database
  built from this corpus. Use it for anything that counts, sums, ranks, filters across many games, or looks at the
  play before/after another (window functions such as LAG, LEAD, ROW_NUMBER, SUM() OVER are supported).
  Text comparisons with = are case-sensitive; LIKE is not. Results come back tab-separated with a header line;
  put ORDER BY and LIMIT on queries that may return many rows. Each reply also checks the quoted values your
  query compares columns with (=, IN, LIKE, != ...) against the values those columns actually hold, and names any
  that match no row, with the closest values that exist; an unknown column name comes back with the closest
  column names. In the schema below, a column with few values lists them in {braces}.

  Argument instructions. One SQL statement, e.g. "SELECT player, SUM(pts) AS p FROM plays WHERE
  game_id=’{GAME_ID}’ GROUP BY player ORDER BY p DESC". No semicolon-separated second statement; nothing
  can be written.


  Strategy catalog

  Procedure                             Description

  Investigating an interval             For questions about a stretch inside one game (a run, a comeback, from a
  within a game                         deficit or lead to a later moment, the closing minutes): pin both ends exactly
                                        and account for every event between them.

  Locating events from                  For questions that point to a game, play, occasion or group of players by
  descriptive clues                     narrative clues (a quote, a milestone, a record, an absence, a trade or signing)
                                        rather than by date: find it and verify every clue before analysing it.

  Counting and ranking a                For questions that count, rank, or take a percentage over many games,
  defined population                    players or plays (often across seasons): define the population exactly, check it
                                        against the question’s own facts, then compute.

  Comparing distributions and           For questions comparing a mix or rate in a subset (one game, wins, overtime,
  rates                                 a stretch, a group of games) with a baseline (a season profile, other games,
                                        regulation, everywhere else): compute both sides the same way and rank the
                                        change.


Figure 31. Learned analysis procedures in the selected basketball version. The catalog shows each procedure’s description. Activating
a procedure supplies its full body.




                                                                 45
  Investigating an interval within a game
  Description. For questions about a stretch inside one game (a run, a comeback, from a deficit or lead to a later
  moment, the closing minutes): pin both ends exactly and account for every event between them.

  Procedure.

   1. Identify the game and confirm every premise the question states against it: date, opponent, final score, home
      or away, overtime, and for a playoff game its number in the series (count the series games before it).
   2. Fix the start: the first moment the stated condition holds — the named score, the lead or deficit first reaching
      its size, the largest deficit. If the condition holds more than once, take the occurrence that fits the other clues
      (period, time left, what followed). Decide whether the event that created the condition belongs to the stretch;
      usually the stretch is what happens after it.
   3. Fix the end the same way: the named basket, score or buzzer. "The basket that first put them ahead" is
      the first event after the start at which their score exceeds the opponent’s; "the end of regulation" excludes
      overtime.
   4. List every event between the two ends, in recorded order and unfiltered. Several events can share one clock
      time; keep their order.
   5. Classify from that full list what the question asks about: points by team or player, shots made and missed,
      and how each possession of the team in question ended (a made basket, a miss the other team rebounded, a
      turnover). A lost ball may be recorded only as the opponent’s steal or as an error that led to a basket: count
      each lost ball once, from whichever record exists. Note offensive rebounds that kept a possession alive.
   6. Reconcile: each team’s points in the stretch must equal its score change between the two ends; the two
      teams’ possession counts should differ by at most one; any size the question gives (a 17-0 run, a 14-point
      deficit) must match. If anything fails, a boundary or a classification is wrong: fix it.
   7. Report the values at both ends and the counts, in the question’s unit.

Figure 32. Learned procedure for investigating an interval within a game. Its description appears in the catalog in Figure 31, and
activating it supplies this body.




                                                                  46
