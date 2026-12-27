<!-- source: library/preprints/arXiv/2026/2026 - LLM-SoccerArena Benchmarking LLMs on Real-World Predictions in Sports - Schr der et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.24573 -->
<!-- authors: Jonas Schröder, Jonas Schweisthal, Markus Weinmann, Oliver Müller, Stefan Feuerriegel -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# LLM-SoccerArena: Benchmarking LLMs on Real-World Predictions in Sports

                                                       LLM-SoccerArena: Benchmarking LLMs on Real-World
                                                                     Predictions in Sports
                                                            Jonas Schröder†                          Jonas Schweisthal†                              Markus Weinmann
                                                         MCML & LMU Munich                           MCML & LMU Munich                              University of Cologne
                                                           Munich, Germany                             Munich, Germany                               Cologne, Germany
                                                        jonas.schroeder@lmu.de                     jonas.schweisthal@lmu.de                     weinmann@wiso.uni-koeln.de

                                                                                    Oliver Müller                           Stefan Feuerriegel
                                                                                Paderborn University                       MCML & LMU Munich
                                                                                Paderborn, Germany                           Munich, Germany
arXiv:2607.24573v2 [cs.AI] 14 Dec 2026




                                                                         oliver.mueller@uni-paderborn.de                    feuerriegel@lmu.de

                                         Abstract                                                                  CCS Concepts
                                         Large language models (LLMs) increasingly support decisions about         • Computing methodologies → Machine learning; Natural
                                         uncertain future events, yet evaluating their ability to forecast         language processing.
                                         real-world outcomes remains difficult. In particular, existing bench-
                                         marks are typically static and retrospective, and therefore can-          Keywords
                                         not test how information is synthesized by LLMs to predict fu-            large language models, forecasting, live benchmark, soccer, sports
                                         ture events under uncertainty. We introduce LLM-SoccerArena               analytics
                                         (https://llm-soccerarena.com), a prospective live benchmark that
                                         evaluates how well LLMs forecast real-world sports events before          ACM Reference Format:
                                                                                                                   Jonas Schröder, Jonas Schweisthal, Markus Weinmann, Oliver Müller,
                                         the outcomes are known. LLM-SoccerArena provides (1) a prospec-
                                                                                                                   and Stefan Feuerriegel. 2027. LLM-SoccerArena: Benchmarking LLMs on
                                         tive live benchmark protocol, (2) a public open-source platform,
                                                                                                                   Real-World Predictions in Sports. In Proceedings of the 33rd ACM SIGKDD
                                         and (3) a factorial benchmark design together with tournament-            Conference on Knowledge Discovery and Data Mining V.1 (KDD 2027),
                                         related questions (e.g., which team will win). LLM-SoccerArena            August 1–5, 2027, San Jose, CA, USA. ACM, New York, NY, USA, 42 pages.
                                         automatically records timestamped, schema-validated forecasts of          https://doi.org/10.1145/3862868.3871565
                                         unresolved events, together with prompts, model versions, and
                                         provider-returned citation and usage metadata where available.
                                         The factorial design varies along four dimensions: (1) model version          Resources: The r LLM-SoccerArena benchmark infrastructure

                                         (e.g., GPT-5.5, Claude Opus 4.8); (2) information access (i.e., with           Platform & live leaderboard (continuously updated)
                                                                                                                       https://www.llm-soccerarena.com/
                                         or without web search); (3) prompting strategy (i.e., scoreline or
                                                                                                                       õ Frozen World Cup 2026 data & provenance (v1)
                                         outcome probabilities), and (4) forecast horizon (i.e., whether predic-       https://www.llm-soccerarena.com/data/worldcup2026-2026-07-21-v1
                                         tions are made at stage opening, 24 hours before kickoff, or 2 hours          § Versioned manifest, settings & reproduction code
                                         before kickoff). We demonstrate LLM-SoccerArena through a large-              Release manifest and file checksums (see Appendix C)
                                         scale evaluation of the 2026 FIFA World Cup, in which seven LLMs
                                         generated forecasts for all 104 matches and 15 tournament-related
                                         questions. We provide a detailed analysis of model performance            1     Introduction
                                         across information access, prompting strategy, and forecast hori-         Forecasting future events is important for decision-making in busi-
                                         zon. As a result, LLM-SoccerArena provides new evidence about             ness, public policy, or personal life [17, 21, 34]. Recently, there
                                         the forecasting performance of state-of-the-art LLMs. For exam-           has been a growing interest in whether large language models
                                         ple, LLMs with web access outperform those without, but only              (LLMs) can provide such forecasts at scale [16, 22, 45]. However,
                                         by a small margin (i.e., a 0.023 improvement in Brier score), and         forecasting real-world events is challenging for various reasons: rel-
                                         the strongest LLM performs on par with the bookmaker consen-              evant information changes over time, outcomes remain unresolved,
                                         sus. LLM-SoccerArena will be continuously updated, and can be             and models must reason under uncertainty based on incomplete
                                         directly applied to future national and international tournaments         evidence [13, 20, 42]. As such, forecasting with LLMs implicitly
                                         and league competitions.                                                  tests whether they can synthesize evolving information into well-
                                                                                                                   founded probabilistic judgments about future events before the
                                                                                                                   outcome is known.
                                         † Joint first authors.                                                       Existing benchmarks for LLM-based forecasting have impor-
                                                                                                                   tant limitations. Most are static and inherently retrospective. This
                                                                                                                   means they either evaluate questions for which outcomes are al-
                                                                                                                   ready known [42, 45] or which can be solved through reasoning
                                         KDD 2027, San Jose, CA, USA.
                                         2027. ACM ISBN 979-8-4007-3134-1/2027/08                                  from available information [2, 23, 40]. In contrast, forecasting is
                                         https://doi.org/10.1145/3862868.3871565                                   fundamentally prospective. It requires a model to predict an outcome

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                      Schröder and Schweisthal, et al.


that is still unresolved using only the information available at the      retrieve, weigh, and combine heterogeneous evidence under uncer-
time of prediction. Hence, static benchmarks cannot reliably assess       tainty. More broadly, sports are often used in research as a proxy
real-world forecasting ability because their questions and outcomes       for studying complex management and decision-making problems.
may already appear in model training data, causing performance             3 Soccer provides a challenging forecasting problem: low score
to reflect memorization [5] or benchmark familiarity rather than          counts, draws, and unexpected results preserve substantial uncer-
real-world forecasting ability [23, 30, 40]. Further, asking a model      tainty even when teams differ in strength, which has motivated
to forecast from a historical date does not ensure that it ignores        extensive statistical and machine learning research on match and
ex ante knowledge acquired after that date [29].                          tournament prediction [9, 14, 15, 31]. 4 Sports provide a continuous,
   Dynamic benchmarks partly address this problem by continually          scalable stream of comparable events. Our platform is interoperable
adding, replacing, or updating tasks as models and training data          with different league competitions (e.g., English Premier League, the
change [23, 30, 40]. In particular, live forecasting benchmarks go fur-   German Bundesliga, and Spain’s La Liga), which together provide
ther by collecting predictions before the corresponding outcomes          dozens of new forecasting events each week and thereby enable
are known [22, 32, 43]. For example, ForecastBench [22] covers            frequent benchmark updates. 5 The benchmark can evaluate a
broad questions drawn from prediction markets and continuously            broad range of currently relevant system capabilities, including
updated datasets; Prophet Arena [43] evaluates prediction-market          probabilistic predictions (e.g., how well models can predict exact
events across politics, economics, entertainment, and science; and        scores vs. outcome probabilities), calibration, and web search. Here,
TS-Arena [32] focuses on live numerical time series forecasts in the      established models from sports analytics as well as bookmaker
energy sector. However, continuous prospective evaluation remains         probabilities also provide external reference points for evaluating
difficult because existing benchmarks are constrained by the lim-         these forecasts [26, 27, 44].
ited availability of standardized unresolved events. Moreover, the           LLM-SoccerArena is a flexible and fully open-source forecast-
available event streams are often small, irregular, or heterogeneous,     ing framework. LLM-SoccerArena supports the complete real-time
making repeated and controlled comparisons challenging.                   benchmark environment in an automated, end-to-end manner,
   In this paper, we introduce LLM-SoccerArena (https://llm-              from event registration and forecast scheduling to model execu-
soccerarena.com), a general-purpose system for prospectively eval-        tion, schema validation, archival, outcome retrieval, evaluation, and
uating LLM forecasts of unresolved real-world sports events. A            maintaining a live leaderboard. We make available not only the
key strength of LLM-SoccerArena is that it provides an automated,         resulting predictions and evaluation data, but also the underlying
prospective evaluation protocol to assess LLM forecasts before out-       platform (under a permissive MIT License; see our GitHub). Below,
comes are known. LLM-SoccerArena provides 1 a prospective live            we demonstrate the system using the 2026 FIFA World Cup as the
benchmark protocol that registers unresolved events and records           initial case study. The framework is designed to operate contin-
timestamped, schema-validated forecasts before their outcomes             uously across competitions and already collects forecasts for La
are known; 2 a public open-source platform that stores forecasts          Liga, the Premier League, and the Bundesliga to offer a continuous,
together with the corresponding prompts, model versions, raw              prospective benchmarking platform.
responses, provider-returned citation annotations, generated ev-
idence (i.e., the LLM-generated rationale for the forecast), and            Our contributions
reported token use and cost where available; and 3 a factorial
                                                                             1 Prospective live benchmark protocol. We provide a
benchmark design to evaluate predictions of match results and of
tournament-related questions (e.g., which team will win). The fac-          prospective, real-time protocol that records and evaluates
torial benchmark design allows us to compare various settings that          LLM forecasts for unresolved events before their outcomes
differ in 1 model versions (e.g., GPT-5.5, Claude Opus 4.8), 2 in-          are known.
formation access (i.e., with or without web search); 3 prompting             2 Public open-source platform. We provide a public plat-
strategy (i.e., scoreline or outcome probabilities), and 4 forecast         form under an open-source license, together with a live leader-
horizon (i.e., whether predictions are made at start of a tourna-           board and an auditable archive of past LLM forecasts and
ment, 24 hours before a match, or 2 hours before a match). Further,         results.
LLM-SoccerArena also supports a broad set of evaluation measures,            3 Factorial benchmark design. We compare LLM fore-
including accuracy and Brier score.                                         casts across different model versions, information access con-
   LLM-SoccerArena has several strengths as a general benchmark             ditions, prompting strategies, and forecast horizons on the
for LLM forecasting. 1 It is fully prospective: forecasts are recorded      same events. Thereby, we derive recommendations for effec-
while outcomes remain unresolved, so performance reflects actual            tive LLM use in real-world forecasts.
prediction (and prevents artifacts due to reconstruction, memo-              4 Case study using the 2026 FIFA World Cup. We demon-
rization, or access to known outcomes). 2 It supports complex               strate LLM-SoccerArena on all 104 matches and 15 tourna-
reasoning and information synthesis in a highly standardized real-          ment questions of the 2026 FIFA World Cup, analyze forecast
world setting. Sports matches take place at scheduled times and             quality, reliability, and tool use, and compare the LLMs with
produce objective, verifiable outcomes. The setting is further chal-        bookmaker odds and fitted statistical and machine learning
lenging because the relevant information changes continuously               models. We also provide a qualitative analysis of the men-
before kickoff and may include recent results, team rankings, his-          tioned evidence that is provided by the LLM to justify a pre-
torical matchups, injuries, expected lineups, venue information,            diction.
weather, betting odds, and news. Models must therefore identify,

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                    KDD 2027, August 1–5, 2027, San Jose, CA, USA.


2    Related Work                                                         Table 1: Comparison of related research streams. ✓ = sup-
                                                                          ported, ~ = partially supported, ✗ = not supported.
Below, we position LLM-SoccerArena relative to three relevant
research streams (i.e., LLM evaluation, prospective LLM forecasting,
                                                                          Research stream                            Open-    New unresolved    Factorial   Auditable forecast
and soccer forecasting) and explain how LLM-SoccerArena is novel                                                     source       events       benchmark         records
(see Table 1).                                                            Public LLM evaluation [7, 28, 30]            ✓            ✗              ✗                ~
                                                                          Dynamic LLM evaluation [2, 23, 40]           ~            ✗              ✗                ~
   LLM evaluation. Standardized benchmarks and public evalua-             Live forecasting benchmarks [22, 32, 43]     ~            ✓              ~                ~
tion platforms make comparisons across LLMs more transparent              LLM-SoccerArena                              ✓            ✓              ✓                ✓
and reproducible by providing shared tasks, metrics, and evaluation
procedures [7, 28, 30]. Existing benchmarks are often static and
therefore retrospective [12, 42, 45]. Dynamic benchmarks address
benchmark aging and training data contamination by collecting             inexpensive to extend to new events and domains. It also allows us
new examples or regularly updating tasks [2, 5, 23, 40]. These ap-        to directly test whether LLMs can synthesize relevant information
proaches establish the importance of LLM evaluations that are             and reason under uncertainty, and examine what additional infor-
public, repeatable, and continuously updated. However, dynamic            mation is retrieved through web search and how it is integrated
benchmarks are often still retrospective: their outputs can gener-        into the forecasts. We nevertheless report statistical and machine
ally be evaluated against an existing answer or human judgment            learning models as well as bookmaker odds as reference points,
and therefore cannot test whether LLMs can forecast future out-           which place the LLM forecasts in the context of established soccer
comes that are unknown.                                                   forecasting.
   Prospective LLM forecasting. Prior work evaluates LLMs in                 Research gap. To the best of our knowledge, LLM-SoccerArena
prospective forecasting tasks. One approach is represented by Auto-       is the first prospective benchmark for systematically evaluating
cast [45] and Autocast++ [42], which reconstruct the information          LLMs on recurring real-world sports forecasts.
available at earlier dates using time-indexed news and retrieval
to preserve the temporal order of information and reduce leakage          3     LLM-SoccerArena
from events occurring after the forecast date. However, such retro-
                                                                          LLM-SoccerArena consists of three components (see Figure 1): • 1
spective reconstruction cannot fully prevent information leakage
                                                                          Prospective live benchmark protocol: to register unresolved
from post-forecast knowledge already encoded in the model and
                                                                          events and record LLM forecasts before their outcomes are known
does not support benchmarking capabilities such as live agentic
                                                                          (§3.1). • 2 Public open source platform: to provide forecasts,
search and tool use under real-world conditions.
                                                                          outcomes, data, code, and evaluation results using an auditable
   A second research stream provides live forecasting benchmarks,
                                                                          archive [35]. • 3 Factorial benchmark design: to compare se-
often in comparison with human forecasters [16, 20, 37]. Exist-
                                                                          lected model versions and other conditions (e.g., information access,
ing examples are scarce. ForecastBench [22] and Prophet Arena
                                                                          prompting strategies, and forecast horizons) on the same event [33].
[43] collect probabilistic forecasts for heterogeneous questions for
which the outcomes are unresolved at forecast time, and TS-Arena
[32] records live numerical forecasts for recurring energy data. As       3.1       Live Benchmark Protocol
such, these benchmarks can establish the value of LLMs in prospec-        The live benchmark protocol has two parts: (1) The forecasting tasks
tive forecasting. However, they are often difficult to scale because      define what each LLM must predict. (2) The prospective benchmark
unresolved events may be limited or irregular, and the tasks are          environment defines how unresolved events and their forecasts are
heterogeneous and not standardized (e.g., questions or events vary        registered, collected, validated, stored, resolved, and evaluated.
across time). In addition, benchmarks from this stream often do
not systematically evaluate prompting strategies or information           3.1.1 Forecasting Tasks. We define two complementary forecast-
access (e.g., web search) and provide limited qualitative insight into    ing tasks. (a) Match forecasts evaluate repeated short horizon pre-
reasoning traces or evidence from LLM-generated justifications.           dictions for individual matches. (b) Tournament forecasts evaluate
LLM-SoccerArena addresses this gap through a recurring stream of          structured predictions over longer horizons, such as group winners,
comparable soccer events evaluated under a standardized protocol.         semifinalists, or the champion.
   Soccer forecasting. Soccer forecasting traditionally uses cu-               • Match forecasts. For each match 𝑖, let 𝑌𝑖 ∈ C = {H, D, A}
rated domain information, such as historical results, team strength,      denote the realized outcome after 90 min plus stoppage time
rankings, player availability, and betting odds, to predict match         (home win, draw, away win); extra time and penalty shootouts
scores, outcomes, or tournament progress [9, 15, 27, 31, 44]. Several     are    excluded. )︁ The LLM outputs a probability vector p𝑖 =
                                                                             𝑝𝑖,H, 𝑝𝑖,D, 𝑝𝑖,A ∈ Δ2, where 𝑝𝑖,𝑐 is the probability the model
                                                                          (︁
works develop statistical and machine learning models specifically
for this setting [4, 38]. At the same time, bookmaker probabilities       assigns to the outcome 𝑌𝑖 = 𝑐 and where Δ2 denotes the probability
                                                                                                      ∑︁
provide a strong external baseline that is often hard to beat [14, 26].   simplex, i.e., 𝑝𝑖,𝑐 ≥ 0 with 𝑐 ∈ C 𝑝𝑖,𝑐 = 1.
However, LLM-SoccerArena has a different goal: we aim to evalu-                For a knockout match, the LLM additionally reports advance-
ate the general-purpose forecasting abilities of LLMs rather than         ment probabilities, denoted by 𝑎𝑖,H and 𝑎𝑖,A with 𝑎𝑖,H + 𝑎𝑖,A = 1,
proposing a new specialized soccer model. We therefore deliberately       where advancement accounts for extra time and penalty shootouts.
do not provide curated statistics or domain features beyond basic         We separate the 90 minute outcome from advancement because a
event information. This design keeps the benchmark simple and             knockout match can be drawn after 90 minutes even though exactly
                                                                          one team advances.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                                                                                                                                          Schröder and Schweisthal, et al.


                         1. INPUTS & CONTEXT                                                                    2. LLM-SOCCERARENA PLATFORM                                                                                    3. EVALUATION & INSIGHTS
                          Tournament & Match Data                                                                                                                                                                                 Match-Level Forecast: Final
                           FIFA
                           FIFA World
                                 World Cup
                                        Cup2026
                                              2026                                                                                                                                                                                        Predicted
                           · Final                                                                        Interactive Visualizations               Forecast Explorer              Real-time Updates                                    Scoreline (Top-1)
                           schedule, teams, venues                          Live Leaderboard
                           · 19 Jul 2026, 16:00 ET
                                                                                                          Match & tournament                       Search, filters &                                              Spain                                                  Argentina
                           · New Jersey Stadium, USA                        Model rankings &                                                                                      New forecasts &                                            1-0
                                                                            performance                   insights                                 detailed views                 outcomes
                Teams                                                                                                                                                                                         Predicted Probabilities                       Actual Outcome:

                                     vs                                                                         Unified Data Store (All Timestamped)                                                                                Home (ESP) 42.5%
                                                                                                                                                                                                                                                                    0-0
                          Spain           Argentina                                                                                                                                                                                 Draw 30.3%
                                                                                                                                                                                                                                    Away (ARG) 27.2%        Draw after 90min
                Historical Information                                          Forecast                            Outcome                       Outcome                          Evaluation
                        • ELO: ARG 2110 | ESP 2043                              Recorded                             Barrier                      Revealed                         Unlocked
                        • FIFA Ranking: ESP 2 | ARG 1                                                                                                                                                                         Metric: Brier Score (Lower is Better)
                                                                             Before outcome                    No information                After kickoff/                Metrics computed
                        • H2H (all comps): ESP 3W, ARG 3W
                                                                                 occurs                           leakage                    end of match                       & stored                        Outcome (one-hot): [0, 1, 0] (Draw)
                        • Past results: ESP WDW|ARG WLW
                                                                                                                                                                                                                Prediction: [0.425, 0.303, 0.272]
                Real-time Information                                                                                                                                                                                         Brier Score = sum((p − y)²) = 0.740

                        • Recent form: Spain beat France 2–0;
                        Argentina beat England 2–1.                                                                  Open Resources & Reproducibility                                                              0 (best)                                           2 (worst)
                        • Market signal: Spain were favorites;
                        a tight, low-scoring final was expected.
                        • Venue: neutral site.                                                                                                                                                                                      Evaluation Dimensions
                                                                             Dataset (CSV)                      Code & Scripts                  API / Export                   Documentation
                                                                                                                                                                                                                   Proper Scoring Rules (Brier, Log Loss)
                Forecast Timing                                               Timestamped forecasts             Evaluation, analysis &          Programmatic                   Guides, methodology
                                                                                                                reproduction                    access to all records          & data dictionary                   Accuracy Metrics (Exact Score, Directional, Top-1)
                        24h before kickoff                                    & outcomes
                        (18 Jul 2026, 15:00 ET)                                                                                                                                                                    Calibration & Reliability (ECE, Reliability Curves)
                                                                                                                                                                                                                   Robustness & Validity (Consistency, Diversity)
                  All inputs are timestamped and versioned                                                                                                                                                         Efficiency (Latency, Tokens, Cost)



                                  LLM FORECASTERS                                                                      FORECAST CONDITIONS                                                                           FORECAST OUTPUTS


                                                                                               Information Access                  Prompting Style                      Forecast Timing
                                                                                               Web search /                        Scoreline First /                    Stage Start /
                        GPT-5.5, Claude Opus 4.8, Gemini 3.1 Pro Preview,                      Internal Only                       Probabilities First                  24h / 2h before KO
                                                                                                                                                                                                      Scoreline     Probabilities    Confidence     Rationales
                        Grok 4.3, DeepSeek V4 Pro, Qwen 3.7 Max, and                                                                                                                                                                                & Citations
                                                                                                                                                                                                      (e.g. 2-1) (Home / Draw / Away) (0-100%)
                        Mistral Large 2512




                                                                   Figure 1: LLM-SoccerArena architecture and public interface.


    Each response also contains the expected number of goals for                                                                                              curated historical results (e.g., form statistics, rankings, injuries,
both teams, the most likely scoreline (e.g., 2–1), the model’s self-                                                                                          lineups, betting odds, or news). This design has two advantages.
reported overall confidence on a continuous scale from 0 to 1, and a                                                                                          First, LLM forecasts can be collected without building and main-
short generated rationale (which we refer to as evidence). Predicted                                                                                          taining a separate structured data pipeline. Second, this allows us
mean goals are not the football expected goals (“xG”) statistic. Con-                                                                                         to assess which current information an LLM retrieves through web
fidence is the model’s overall self assessment and is not treated as a                                                                                        search and includes in the generated evidence. Table 5 defines
probability that the selected outcome is correct. The generated evi-                                                                                          all recorded forecast fields and their interpretation. Appendix G
dence provides a rationale supporting the forecast and is therefore                                                                                           provides the exact prompts, response schemas, candidate lists, and
distinct from the model’s private reasoning traces. These additional                                                                                          repair instructions.
information later allow us to evaluate how confident the model is
and how the model reasoned over a forecast.
    • Tournament forecasts. Tournament forecasts are collected                                                                                             3.1.3 Prospective Benchmark Environment. The prospective bench-
through natural-language questions over a predefined candidate set                                                                                         mark environment separates forecast collection from resolving
T𝑞 . Depending on the question, exactly one or exactly 𝑘𝑞 candidate                                                                                        the outcome. This separation ensures that every LLM forecast is
teams are correct. For every candidate 𝑗 ∈ T𝑞 , the LLM reports an                                                                                         recorded under known conditions before the corresponding out-
associated probability together with its final prediction(s).                                                                                              come becomes available. It proceeds in four steps:
    For one-team questions (e.g., “Which team will win the FIFA                                                                                               (1) Event registration. We register each match or tournament
World Cup?”) there is exactly one correct answer 𝑌𝑞 ∈ T𝑞 . The LLM                                                                                         question while the corresponding outcome is unresolved. The reg-
reports a probability distribution 𝝅 𝑞 over T𝑞 , where 𝜋𝑞,𝑗 denotes                                                                                        istration contains a unique event identifier, the participating teams,
the probability assigned to team 𝑗, together with one final selection.                                                                                     the stage, the scheduled time, the available venue information, and
    Some questions instead require selecting exactly 𝑘𝑞 teams from                                                                                         the rule used to resolve the outcome. The same schema can register
the candidate set, such as predicting the four semifinalists. In this                                                                                      future tournaments and league fixtures, which creates a continu-
case, the LLM reports the marginal probability 𝜌𝑞,𝑗 ∈ [0, 1] that                                                                                          ally updated stream of unresolved events without changing the
team 𝑗 belongs to the correct set 𝑆𝑞 ⊆ T𝑞 and outputs exactly 𝑘𝑞                                                                                           forecasting tasks.
final selections. Because exactly 𝑘𝑞 candidate teams are correct,                                                                                             (2) Forecast collection. For each registered event, a cron-based
coherent marginal probabilities should sum to 𝑘𝑞 .                                                                                                         scheduler automatically triggers the required forecast requests at
                                                                                                                                                           prespecified forecast horizons. For match-level events, requests are
3.1.2 LLM prompt. For both tasks, we provide only basic informa-                                                                                           targeted at 𝑇 − 24 h and 𝑇 − 2 h relative to the scheduled kickoff.
tion in prompt blocks shared across all benchmark conditions. In                                                                                           stage opening forecasts are generated before the group stage begins
particular, the prompt has two blocks: (1) The match block contains                                                                                        or, for knockout stages, once all relevant pairings are known. The
the competition, edition, stage, UTC kickoff time, teams, known                                                                                            scheduler checks for due requests every 15 minutes and submits
venue, and knockout status. (2) The tournament block contains                                                                                              them through OpenRouter, which serves as a common API gate-
the tournament structure, official fixtures, valid candidate teams,                                                                                        way to the registered model versions. Each request specifies the
and the exact question definition. We deliberately do not provide                                                                                          model version, information access condition, prompting strategy,

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                KDD 2027, August 1–5, 2027, San Jose, CA, USA.


and forecast horizon. Because execution may deviate from the tar-         live benchmark protocol. Other researchers can run and extend the
get time, we store both the scheduled and actual request timestamps       benchmark independently of our hosted instance. Together, these
and calculate the realized lead time as the interval between the ac-      resources make LLM-SoccerArena a public, continuously updated,
tual request and kickoff. We additionally retain the exact prompt,        auditable, and reproducible benchmark.
raw response, parsed forecast, generated evidence, and available
provider-returned citation annotations, latency, token use, and cost.     3.3    Factorial Benchmark Design
    (3) Validation. A deterministic parser checks the response
schema, required fields, finite numbers, probability ranges, sum-         The factorial benchmark design compares LLM forecasts under
to-one constraints, score formats, and event-specific fields. It          controlled combinations along four dimensions: 1 model ver-
normalizes small deviations from a required sum of one with a             sion, 2 information access, 3 prompting strategy, and 4
predefined rule and records each normalization. Other invalid             forecast horizon. This design allows us to isolate how each factor
responses receive at most one repair call. We retain the original         contributes to forecast quality and to derive practical recommenda-
responses, all transformations, API errors, timeouts, and unrepaired      tions for using LLMs in real-world forecasting. Let
outputs, which allows us to evaluate operational failures alongside
successful forecasts.                                                              Z = M × A × P × H,             𝑧 = (𝑚, 𝑎, 𝑝, ℎ) ∈ Z,           (1)
    (4) Outcome resolution. Official outcomes enter the benchmark
only after the corresponding forecasts have been stored. This step        where M, A, P, and H denote the sets of model versions, informa-
acts as a barrier that prevents known outcomes from affecting the         tion access conditions, prompting strategies, and forecast horizons,
recorded forecasts. After resolution, we link each valid forecast to      respectively. For each registered match 𝑖, LLM-SoccerArena creates
its outcome, calculate the evaluation measures (see Section 4.1), and     forecasts for every applicable configuration 𝑧 ∈ Z. All configura-
create a frozen analysis snapshot with integrity checks and hashes.       tions receive the same event information as input and produce the
The snapshot makes each benchmark release reproducible, while             same structured forecast outputs. Consequently, the benchmark
later events and model versions can be evaluated through the same         dimensions modify only the conditions under which a forecast is
prospective live benchmark protocol.                                      generated (i.e., the model version, information access, prompting
    Appendix C describes the validation rules, archived fields, and       strategy, and forecast horizon), while the forecasting task itself
snapshot checks. Appendix G provides the exact response schemas           remains identical across all configurations. This controlled design
and repair prompts.                                                       enables direct comparisons of individual benchmark factors with-
                                                                          out confounding them with differences in the underlying prediction
3.2    Public Open-Source Platform                                        task.
The open-source platform (https://llm-soccerarena.com) imple-                 (1) Model version. The model version identifies the exact model
ments the live benchmark protocol and makes all records public. It        endpoint used to produce a forecast. For every forecast, we record
provides timestamped match and tournament forecasts, resolved             both the configured OpenRouter API identifier and the canonical
outcomes, a filterable leaderboard, released data, and evaluation         frozen model version. Different model versions may vary in their
code. The versioned release preserves the evaluated prediction set        numerical reasoning capabilities, reasoning strength, tool use. Here,
independently of the evolving website. Stable prediction identifiers      we instantiate LLM-SoccerArena with the following LLMs: GPT-5.5,
link forecasts to the retained prompts, raw responses, model identi-      Claude Opus 4.8, Gemini 3.1 Pro Preview, Grok 4.3, DeepSeek V4
fiers, benchmark conditions, validation records, generated evidence,      Pro, Qwen 3.7 Max, and Mistral Large 2512. Comparing them on
and available citation and usage metadata. The website is accessed        the same events and under identical conditions tests which model
in a read-only mode, so that website interaction cannot modify            versions produce better forecasts, rather than confounding model
stored forecasts or affect their evaluation. The released data retain     differences with event difficulty or deployment settings. Recording
both valid forecasts and operational failures, while the released         the exact endpoint also makes comparisons reproducible and allows
code provides the corresponding evaluation procedures. Figure 1           future model versions to be evaluated under the same protocol.
summarizes the platform architecture.                                         (2) Information access. The information access condition tests
   Leaderboard. The website presents the LLM forecasts through            whether knowledge encoded during LLM training is already suffi-
four complementary views. Match forecasts display the predictions         cient for forecasting current events and whether access to recent
for individual matches, including probabilities, predicted scorelines,    external information improves the forecasts. (i) In the closed-book
generated evidence, and benchmark conditions. Tournament ques-            condition, web search is disabled and the LLM relies solely on
tions summarize longer-horizon forecasts, such as group winners,          its internal knowledge and the provided event information. (ii) In
semifinalists, or the tournament champion. Bracket views visual-          the open-book condition, web search is enabled and the LLM is
ize the predicted tournament progression and allow comparisons            instructed to retrieve current public information before forecasting.
with the realized tournament path. Performance summaries aggre-           This comparison tests whether current information changes pre-
gate evaluation metrics across models and benchmark conditions,           dictions and improves accuracy, as well as agentic web search can
providing rankings and interactive comparisons. Figure 3 shows            identify relevant information. For the subsequent analysis, we addi-
screenshots of the leaderboard.                                           tionally record observed search use and the mentioned evidence to
   Future updates. The platform already collects forecasts for La         qualitatively study whether an open-book model actually retrieves
Liga, the Premier League, and the Bundesliga and can register new         relevant information and whether this information is reflected in
unresolved soccer events and new model versions under the same            its forecast.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                Schröder and Schweisthal, et al.


    (3) Prompting strategy. The reasoning abilities of LLMs are           winners, the four semifinalists, the world champion, and the team
known to deteriorate depending on whether qualitative or quanti-          of the top scorer. Each question was evaluated under both infor-
tative outputs are prompted [1]. Hence, by varying the prompting          mation access conditions and both prompting strategies. The main
strategy, we can later test how LLMs can deal with events under           evaluation therefore contains 15 × 7 × 2 × 2 = 420 tournament
uncertainty. (i) In the scoreline condition, the LLM is asked to report   forecasts. We recorded these forecasts once at stage opening and
the most likely scoreline (and should then append the predicted           froze them before the corresponding outcomes were known. We
mean goals and the outcome probabilities). (ii) In the probabilistic      do not update them during the tournament because their purpose
forecast condition, the LLM is asked to report the outcome probabil-      is to test whether LLMs can forecast the final tournament structure
ities and predicted mean goals (and should then combine these into        before it unfolds.
the most likely scoreline). Both conditions use the same information,         Performance Metrics. We use different performance metrics to
definitions, and response fields. Comparing the two conditions tests      assess scoreline predictions, probability forecasts, and the accuracy
whether eliciting a concrete scoreline improves score prediction          of one-team questions. • Our primary metric is the unscaled multi-
or whether eliciting probabilistic forecast improves probabilistic        class Brier score [↓]. For match 𝑖, let p𝑖 denote the reported H/D/A
forecast quality.                                                         probability vector and let y𝑖 denote the one-hot encoding of the re-
    (4) Forecast horizon. The forecast horizon tests whether fore-        alized 90-minute outcome. We additionally report the log loss [↓].
                                                                                                                           (︁         )︁ 2
casts change as more recent event information becomes available
                                                                                                                     ∑︁
                                                                          The two metrics are defined as BS𝑖 = 𝑐 ∈ C 𝑝𝑖,𝑐 − 𝑦𝑖,𝑐 , LL𝑖 =
and whether these changes improve prediction quality. Each match          − log 𝑝𝑖,𝑌𝑖 .
is forecast at three prespecified horizons. (i) Stage opening provides        Lower values indicate better forecasts. A perfect forecast has a
an early forecast before the corresponding tournament stage begins.       Brier score of zero, the worst possible forecast has a score of two,
(ii) T–24h provides the primary forecast approximately 24 hours           and a uniform forecast has a score of 2/3. We use the Brier score
before kickoff. (iii) T–2h provides a late forecast that may incorpo-     because it evaluates the complete probability distribution, rather
rate recent injuries, suspensions, expected lineups, and other team       than only the outcome with the highest probability [3, 13]. Log
news. Comparing these horizons tests whether LLMs can effectively         loss penalizes confident incorrect forecasts more strongly. • The
retrieve, synthesize, and reason over newly available information         modal H/D/A accuracy [↑] measures whether the realized out-
and thus become more accurate.                                            come has the highest reported probability; if 𝑘 outcomes share the
    Statistical analysis. For each comparison between two model           maximum probability, each receives credit 1/𝑘. • The exact-score
versions or benchmark conditions (e.g., open versus closed book),         accuracy [↑] measures whether the reported scoreline equals the
we calculate one within-match metric difference and test whether          realized 90-minute score. • The Scoring System [↑] provides a
its mean differs from zero using 10,000 two-sided sign-flip per-          graded scoreline measure: five points are awarded for the exact
mutations [12, 24]. We apply Holm correction within prespecified          score, two for the correct goal difference, one for the correct H/D/A
families of related comparisons to correct for multiple compar-           tendency, and zero otherwise.1
isons [19]. Appendix C provides further details about the statistical         For one-team questions, such as the world champion, we report
analysis.                                                                 Brier score, log loss, and accuracy. For the semifinalist question, we
                                                                          also report whether all four teams are correct, how many semifi-
4 Case Study using the 2026 FIFA World Cup                                nalists are correct, the mean squared error between each team’s
                                                                          reported probability of reaching the semifinals and the observed
4.1 Evaluation Setup                                                      outcome, and whether these probabilities sum to four. Table 6 de-
We demonstrate the abilities of LLM-SoccerArena using the 2026            fines all measures.
FIFA World Cup. The tournament contains 104 matches among                     We organize the following results around five evaluation di-
48 teams and provides a sequence of match events with objective           mensions: (1) model performance, (2) information access, (3)
outcomes and rich information that can be used for web search. This       prompting strategy, (4) calibration, and (5) tournament fore-
setting allows us to evaluate all benchmark conditions repeatedly         casts. Unless stated otherwise, match results use the balanced seven-
on the same forecast targets.                                             model panel and compare forecasts on the same matches under
   Model versions. Our main evaluation includes seven state-of-           matched benchmark conditions.
the-art LLMs from different provider families: GPT-5.5, Claude Opus
4.8, Gemini 3.1 Pro Preview, Grok 4.3, DeepSeek V4 Pro, Qwen 3.7          4.2     Model Performance
Max, and Mistral Large 2512. Table 4 lists the exact model versions.      Forecast quality. Overall, the seven LLMs exhibit comparable
   Match forecasts. For every match, we apply the full factorial          forecasting performance, with small differences depending on the
design with seven model versions, three forecast horizons, two            evaluation metric. Gemini achieves the best probabilistic forecasts,
information access conditions, and two prompting strategies. The          obtaining the lowest Brier score and log loss, whereas other mod-
main evaluation therefore contains 104 × 7 × 3 × 2 × 2 = 8,736            els perform best on complementary metrics such as modal H/D/A
match forecasts. Each LLM thus comes with 1,248 forecasts. This           accuracy, exact score accuracy, or Scoring System points. Across
balanced and fully matched design allows every model version and          models, Brier scores range only from 0.506 to 0.546. Consistent with
benchmark condition to be compared on the same matches without            these small differences, none of the 21 paired model comparisons
imputation.                                                               remains statistically significant after Holm correction (smallest
   Tournament forecasts. Before the tournament began, the seven
model versions answered 15 longer horizon questions: the 12 group         1 The scoring system is inspired by https://www.kicktipp.de/.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                               KDD 2027, August 1–5, 2027, San Jose, CA, USA.


  Table 2: Complete-panel T–24h probabilistic forecast performance. Values are means with 95% match-bootstrap intervals.

Model                                     Brier [95% CI]↓ Log loss [95% CI]↓ Modal H/D/A accuracy, % [95% CI]↑ Exact score, % [95% CI]↑ Scoring System [95% CI]↑
  Gemini 3.1 Pro Preview                 0.506 [0.433, 0.587]    0.853 [0.757, 0.963]            63.7 [54.0, 72.6]        15.4 [9.8, 22.8]          1.36 [1.10, 1.68]
  GPT-5.5                                0.517 [0.454, 0.584]    0.873 [0.789, 0.963]            62.0 [52.4, 70.9]       15.4 [10.0, 22.5]          1.39 [1.12, 1.70]
  DeepSeek V4 Pro                        0.520 [0.452, 0.596]    0.877 [0.781, 0.980]            63.7 [54.2, 72.4]        13.9 [9.0, 20.6]          1.27 [1.02, 1.56]
  Grok 4.3                               0.524 [0.455, 0.600]    0.876 [0.781, 0.979]            63.5 [53.6, 72.4]        11.5 [7.0, 18.1]          1.19 [0.96, 1.48]
  Qwen 3.7 Max                           0.527 [0.463, 0.597]    0.887 [0.803, 0.978]            61.1 [51.1, 70.1]        13.5 [8.6, 20.3]          1.24 [0.99, 1.54]
  Claude Opus 4.8                        0.528 [0.465, 0.597]    0.888 [0.803, 0.982]            63.0 [53.2, 71.8]        14.9 [9.5, 22.3]          1.25 [0.98, 1.57]
  Mistral Large 2512                     0.546 [0.493, 0.604]    0.913 [0.839, 0.989]            59.6 [50.2, 68.1]        12.5 [7.6, 19.2]          1.17 [0.93, 1.47]


Table 3: Reference baselines at T–2h. LLM forecasts use open-                           and has a lower mean Brier score than every fitted model, although
book access and probabilistic forecast prompting. Values are                            none of these differences is significant after Holm correction (Ta-
mean Brier scores with 95% match-bootstrap intervals.                                   ble 3). Hence, LLMs with web access are competitive with strong,
                                                                                        specialized soccer forecasts.
                  Forecaster                       Brier [95% CI]↓
                                                                                         Key finding. The leaderboard shows no clear winner, the seven models
                    Gemini 3.1 Pro Preview       0.497 [0.423, 0.582]                    produce highly similar forecasts, and the strongest LLM matches the
                    GPT-5.5                      0.500 [0.427, 0.582]
                  Equal-weight LLM ensemble      0.507 [0.438, 0.584]                    bookmaker consensus.
                  Bookmaker consensus            0.497 [0.422, 0.580]
                  TabPFN with odds               0.508 [0.429, 0.598]
                                                                                        4.3    Information Access
                  XGBoost with odds              0.533 [0.460, 0.616]                   Forecast quality. Open-book access provides the clearest con-
                  Dixon–Coles                    0.539 [0.471, 0.614]
                  Independent Poisson            0.540 [0.470, 0.617]                   trolled improvement in forecast quality. At T–24h, the mean Brier
                  TabPFN without odds            0.555 [0.490, 0.628]
                  XGBoost without odds           0.574 [0.513, 0.641]
                                                                                        score decreases from 0.535 in the closed-book condition to 0.512 in
                                                                                        the open-book condition. The paired closed-minus-open difference
                                                                                        is 0.0228, with a 95% confidence interval of [0.0044, 0.0403] and a
adjusted 𝑝 = 0.055 for GPT versus Mistral). The absence of statis-                      Holm-adjusted 𝑝-value of 0.045. This corresponds to a 4.3% reduc-
tically significant differences is unsurprising given the sample of                     tion from the closed-book mean. The information access effect is
104 matches and is consistent with findings from other prospective                      significant after Holm correction, whereas the 21 pairwise model
LLM forecasting benchmarks. Table 2 reports the complete results,                       comparisons indicate similar performance across the seven models.
while Figure 4 in Appendix D.2 shows cumulative and stage-specific                      Information access therefore represents a more important source of
performance over the tournament.                                                        variation in forecast quality than the observed differences among
    Forecast diversity. We now study whether forecasts are similar                      model versions. Figure 2(a) shows the model-specific effects, while
or correlated. Within the same match and benchmark conditions,                          panel (b) shows how the effect develops over the tournament (i.e.,
the seven LLMs assign highly correlated H/D/A probabilities, with                       hinting toward a slight upward trend). At T–2h, the paired differ-
a mean pairwise correlation of 0.943. The corresponding mean                            ence is 0.0246, with a 95% confidence interval of [0.0049, 0.0431],
Jensen–Shannon divergence is only 0.0044. The models therefore                          which corresponds to a 4.6% reduction.
provide largely overlapping forecast signals, rather than independent                      Forecast horizon. More recent open-book forecasts (i.e., T–
forecasts of the same event.                                                            2h instead of T–24h) improve only slightly. The mean Brier score
    We thus test whether the across-model diversity is useful through                   decreases by 0.0054 from stage opening to T–24h and by 0.0021
an equal-weight ensemble. The ensemble improves on the aver-                            from T–24h to T–2h. Closed-book forecasts change little across
age member by only 0.0047 Brier, which directly reflects the low                        the same horizons. Thus, web access improves forecast quality, but
disagreement among the forecasts, and none of the seven ensem-                          forecasting closer to kickoff does not by itself improve performance.
ble–model comparisons remains significant after Holm correction.                           Search use. The LLMs search in most open-book forecasts.
Aggregation therefore provides only a small gain because the under-                     Provider-returned citations and search counters indicate search
lying forecasts are already highly similar. Figure 5 in Appendix D.2                    in 93.1% of open-book forecasts at T–24h and 93.6% at T–2h, and
reports the pairwise similarity matrices and ensemble contrasts.                        the providers return no search signal for the remaining calls. Re-
The same appendix provides the complete pairwise tests and results                      stricting open-book forecasts to those with positive provider search
by tournament stage.                                                                    counters yields a similar improvement (Appendix D.3). Open-book
    Reference baselines. We compare the LLM forecasts with two                          access adds on average 22,306 input tokens, 885 output tokens,
established types of soccer forecasts: (1) the bookmaker consensus,                     3.92 seconds of latency, and USD 0.110 per forecast. Figure 6 in
i.e., the median margin-free bookmaker probabilities at the same                        Appendix D.3 reports the pooled access effect, forecast horizon
forecast horizon [26, 44], and (2) fitted models trained on interna-                    comparisons, forecast changes across snapshots, and operational
tional matches before the World Cup, namely independent Poisson                         costs.
and Dixon–Coles models [9, 31] as well as XGBoost [6] and TabPFN                           Mentioned evidence. We qualitatively analyze the LLM-
[18] on 45 structured features, each with and without odds as in-                       generated evidence from 1,456 forecasts using the T–24h forecast
put (Appendix F). At T–2h, the strongest open-book LLM (Gemini)                         horizon and the probabilistic forecast prompting strategy. We
matches the bookmaker consensus with a mean Brier score of 0.497                        analyze the evidence using the following prespecified categories:

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                          Schröder and Schweisthal, et al.


markets or odds, recent form, injuries or lineups, rankings or team         vectors of the seven model versions. The calibration curves broadly
strength, tactics, venue or travel, tournament context, explicit sources,   follow the diagonal, but several probability ranges deviate.
and generic unsupported claims. For this, we use a released keyword            (2) Confidence. A pooled correlation would conflate model-
lexicon together with a frozen GLM 5.2 annotator to label the               specific confidence scales and treat repeated forecasts for the same
rationales. Following recommendations in [11], we cross-checked             match as independent. We therefore rank confidence within each
the labels using a blinded human audit of 196 rationales. Figure 12         model-version, information-access, and prompting-strategy cell
in Appendix E reports detailed results across different evidence            and compare relative confidence groups. From the lowest to the
categories and model-specific patterns.                                     highest group, the mean Brier score decreases from 0.620 to 0.423,
   Compared with closed-book rationales, open-book rationales               while modal H/D/A accuracy increases from 49.8% to 73.1%. Higher
mention recent form 68.0 percentage points more often, markets              relative confidence is thus associated with better forecasts, but is not
or odds 60.2 percentage points more often, and injuries or lineups          a calibrated probability of correctness. Figure 10 and Appendix D.5
53.0 percentage points more often. Conversely, generic unsupported          provide the detailed results.
claims—predictive assertions or football clichés without a concrete
                                                                             Key finding. Probability calibration shows no consistent bias, while
factual or mechanistic basis in the rationale—occur 18.1 percentage
                                                                             higher self reported confidence identifies more accurate forecasts.
points less often. All seven LLMs show the same directional patterns
(Figure 2(d)). In a separate audit of 42 rationale excerpts about
odds, form, or player availability, 23 contained a checkable claim          5    Discussion
with retained source text. The source text fully supported 17 of            Strengths. LLM-SoccerArena offers several advantages as a bench-
these claims, partially supported four, and did not support two.            mark setting for real-world LLM forecasting. (1) It is fully prospec-
Appendix D.3 reports robustness and observed-search analyses and            tive yet scalable: forecasts are recorded before outcomes are known,
decomposes Brier-score variation across models and conditions.              while recurring tournaments and league competitions provide a con-
Appendix E details the annotation protocol, the human audit, and            tinuous stream of events with standardized outcomes for evaluating
the source audit. Table 13 shows how three exemplary open-book              new LLMs over time. (2) Sports provide a well-established empiri-
forecasts changed before kickoff and how each compared with its             cal setting for studying broader management and organizational
matched closed-book forecast.                                               phenomena, including decision-making, competition, collaboration,
 Key finding. Web access improves forecasts, but forecasting closer to
                                                                            leadership, and performance under uncertainty [8, 41]. Hence, the
 kickoff adds little.                                                       findings can inform recommendations for effective LLM prompting
                                                                            in practice. The standardized format of sports outcomes further
                                                                            enables direct comparisons between LLMs, but also against spe-
4.4     Prompting Strategy                                                  cialized statistical and machine learning models, human forecasts,
We find no evidence that prompt order changes average forecast              prediction markets, and bookmaker-implied probabilities on the
quality. For each match, we compare Brier scores from score-first           same outcomes. (3) Forecasting soccer results presents a challeng-
and probabilistic forecast under otherwise identical conditions. The        ing test of information retrieval and synthesis; web-enabled agents
mean difference, calculated as score first minus probabilistic, is          must distinguish relevant evidence from noise and conflicting re-
−0.0008, with a 95% confidence interval of [−0.0044, 0.0029] and a          ports, account for uneven coverage across countries and languages,
Holm-adjusted 𝑝-value of 0.693. Positive values would favor proba-          and integrate signals such as form, injuries, lineups, weather, and
bilistic forecast.                                                          market information. The collected rationales and provider-returned
   Forecast structure. Compared with score-first prompting, prob-           citation annotations provide qualitative insights into the evidence
abilistic forecast produces 3.98 percentage points more predicted           mentioned in support of forecasts. (4) The complete benchmark
draw scorelines and 4.05 percentage points more 1–1 scorelines,             platform is open source.
while the mean probability assigned to a draw is 0.21 percentage               Practical implications for LLM prompting and deployment.
points lower. Six of the seven model versions show an increase in           Our results suggest three concrete recommendations for managers
predicted draw scorelines.                                                  deploying LLM forecasts. (1) Provide web access when decisions de-
   Details are in Appendix D.4 and Table 7 in Appendix C.                   pend on current information rather than relying solely on a larger or
                                                                            newer model. Our results show that open-book forecasts outperform
 Key finding. Prompt order does not change accuracy, but probabilistic
                                                                            closed-book forecasts, whereas model differences are small. How-
 forecast produces more draw scorelines and more disagreement with
                                                                            ever, practitioners should verify actual search use and record the
 outcome probabilities.
                                                                            retrieved evidence, because access to search does not ensure that
                                                                            the model uses it. (2) Prompt design can benefit from probabilistic
4.5     Analysis for Calibration and Confidence                             approaches. Score-first forecasts may be easier to communicate, but
We evaluate two reported outputs. First, we test the calibration, that      in our results, score-first prompting did not improve predictive ac-
is, whether the H/D/A probabilities match observed frequencies              curacy (and only increased consistency across the reported outputs).
(i.e., whether outcomes assigned 60% occur about 60% of the time).          For decision support [36, 39], probability distributions may be more
Second, we test whether higher self-reported confidence (i.e., the          useful because they make uncertainty and alternative outcomes
model’s overall self-assessment) is linked to more accurate forecasts.      explicit. In practice, this could imply that managers prompt LLMs
(1) Calibration. For each T–24h forecast horizon, information ac-           to construct several plausible scenarios, assess their relative like-
cess condition, and prompting strategy, we average the probability          lihoods, and combine them into a coherent probabilistic forecast

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                                                      KDD 2027, August 1–5, 2027, San Jose, CA, USA.


                                                                                                                                                                                               Correct picks
                                                                                                                                                Random guess (25%)
                                                                                                                            Group A                                                            26/28
                                      GPT                                                                                   Group B                                                            28/28
                                                                                                                            Group C                                                            28/28
                                    Mistral
                                                                                                                            Group D                                                            28/28
      Claude Opus                                                                                                           Group E                                                            28/28
                                                                                                                            Group F                                                            28/28
                                     Grok
(a)                                                                                                                         Group G                                                            28/28
                  DeepSeek                                                                                                  Group H                                                            28/28
                                                                                                                 (c)
                                    Gemini                                                                                   Group I                                                           28/28
                                                                                                                            Group J                                                            28/28
                                     Qwen                                                                                   Group K                                                            0/28
                                              −0.4         −0.2          0.0           0.2         0.4                      Group L                                                            28/28
                                                                                                                                                   8.3%
                                                     Δ Brier = closed − open (positive favors open book)                Semifinalists                                                          10/28 exact
                                                                                                                                                2.1%
                                                                                                                     Top-scorer team                                                           25/28
                                                      Group stage        R32             R16       QF                        Winner                                                            5/28
                                                      SF                 Third place     Final
                                                                                                                                         0%           20%       40%      60%       80%      100%
      (positive favors open book)




                                                                                                                                                 Probability assigned to realized outcome
        Δ Brier = closed − open




                                     0.2
                                                                                                                               Recent form                                                     +68.0 pp
                                     0.1
                                                                                                                            Markets / odds                                                     +60.2 pp
(b)                                  0.0
                                                                                                                           Injuries / lineups                                                  +53.0 pp
                                    −0.1
                                                                                                                           Explicit sources                                                    +18.0 pp
                                                                                                                 (d)
                                    −0.2
                                                                                                                             Team strength                                                     -14.4 pp
                                                     20             40           60          80            100         Unsupported claims                                                      -18.1 pp
                                                      Completed matches in chronological order
                                                                                                                                                0%                    50%                   100%
                                                                                                                                                     Share of rationales mentioning category


Figure 2: (a) Model-specific and (b) match-level effects of open-book access. (c) Tournament-question forecasts. (d) Evidence-
category shares open-book vs. closed-book.


rather than requesting only a single prediction. (3) Self-reported                                                new model generations improve in forecast accuracy, calibration,
confidence should be used carefully. Although practitioners may be                                                search behavior, and cost over time. (2) The standardized setting
tempted to ask an LLM how confident it is, similar to how managers                                                allows researchers to test how prompting strategies and agent
consult human experts, the reported confidence is not necessarily                                                 designs affect numerical reasoning. For example, researchers could
well calibrated. In some cases, it may help prioritize relatively easier                                          test whether probabilistic forecasts could be improved through
or harder tasks, but it should not be interpreted as a signal whether                                             more structured prompting strategies that require intermediate
the forecast is correct.                                                                                          calculations or consistency checks. (3) The recorded rationales
   Limitations. As with any benchmark, LLM-SoccerArena has                                                        and citation annotations enable analysis of associations between
limitations. First, our case study covers only one tournament, but                                                mentioned sources and forecast quality. For example, models
the platform already collects forecasts for La Liga, the Premier                                                  sometimes retrieve archival or otherwise weakly relevant sources
League, and the Bundesliga, and can be extended for further leagues                                               (e.g., arxiv.org), which makes it possible to study how source
and tournaments. Second, analyzing the generated justifications                                                   selection, evidence quality, and prompting interventions affect
and mentioned evidence by LLMs provides useful qualitative in-                                                    forecasting performance and how these behaviors change across
sights, but these outputs do not reveal private model reasoning or                                                model generations.
establish which information causally influenced a forecast. Third,                                                   Conclusion. We propose LLM-SoccerArena, an open-source,
we deliberately use simple and standardized prompts to ensure                                                     prospective benchmark and live leaderboard for evaluating LLM
comparability and to test how LLMs benefit from web searches.                                                     forecasts of real-world events where the outcomes are unknown.
This provides many opportunities for future research to examine                                                   We demonstrate the benchmark through a case study of the 2026
alternative prompting strategies, more advanced agent architec-                                                   FIFA World Cup, while the design of LLM-SoccerArena is flexible
tures, retrieval procedures, and additional forms of tool use. Fourth,                                            and can easily be extended to other tournaments, leagues, and
similar to humans, LLM forecasts are not perfect. However, this also                                              model versions. To the best of our knowledge, LLM-SoccerArena is
reflects the inherent difficulty of soccer forecasting, where substan-                                            the first benchmark to provide such a continuously operating and
tial uncertainty, draws, and unexpected outcomes persist even for                                                 standardized evaluation of LLM forecasting in sports.
specialized statistical models and betting markets. As such, the ir-
reducible uncertainty is precisely what makes soccer a challenging
setting for evaluating real-world forecasting capabilities.
   Research opportunities. LLM-SoccerArena creates several
concrete opportunities for future research. (1) The design as a                                                   Acknowledgments
continuous benchmark enables longitudinal studies of whether                                                      Appendix A discloses the use of LLM tools.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                                    Schröder and Schweisthal, et al.


References                                                                                 [16] Danny Halawi, Fred Zhang, Yueh-Han Chen, and Jacob Steinhardt. 2024. Ap-
 [1] Shubham Atreja, Joshua Ashkinaze, Lingyao Li, Julia Mendelsohn, and Libby                  proaching Human-Level Forecasting with Language Models. Advances in Neural
     Hemphill. 2025. What’s in a Prompt?: A Large-Scale Experiment to Assess the                Information Processing Systems 37. doi:10.52202/079017-1598
     Impact of Prompt Design on the Compliance and Accuracy of LLM-Generated               [17] Robin M. Hogarth and Spyros Makridakis. 1981. Forecasting and Planning: An
     Text Annotations. Proceedings of the International AAAI Conference on Web and              Evaluation. Management Science 27, 2 (Feb. 1981), 115–138. doi:10.1287/mnsc.27.
     Social Media 19 (June 2025), 122–145. doi:10.1609/icwsm.v19i1.35807                        2.115
 [2] Mislav Balunovic, Jasper Dekoninck, Ivo Petrov, Nikola Jovanović,                     [18] Noah Hollmann, Samuel Müller, Lennart Purucker, Arjun Krishnakumar, Max
     and Martin Vechev. 2025.            MathArena: Evaluating LLMs on Uncon-                   Körfer, Shi Bin Hoo, Robin Tibor Schirrmeister, and Frank Hutter. 2025. Accurate
     taminated Math Competitions. In Advances in Neural Information                             predictions on small data with a tabular foundation model. Nature 637, 8045
     Processing Systems, Vol. 38.               https://proceedings.neurips.cc/paper_           (2025), 319–326. doi:10.1038/s41586-024-08328-6
     files/paper/2025/hash/1d27c01ebd3e3aebe226b44fc970d803-Abstract-                      [19] Sture Holm. 1979. A Simple Sequentially Rejective Multiple Test Procedure.
     Datasets_and_Benchmarks_Track.html                                                         Scandinavian Journal of Statistics 6, 2 (1979), 65–70.
 [3] Glenn W. Brier. 1950. Verification of Forecasts Expressed in Terms of Probability.    [20] Elvis Hsieh, Preston Fu, and Jonathan Chen. 2024. Reasoning and Tools for
     Monthly Weather Review 78, 1 (1950), 1–3.                                                  Human-Level Forecasting. In Proceedings of the Workshop on the Future of Event
 [4] Rory Bunker, Calvin Yeung, and Keisuke Fujii. 2024. Machine Learning for Soccer            Detection (FuturED). Association for Computational Linguistics, Miami, Florida,
     Match Result Prediction. https://arxiv.org/abs/2403.07669v1.                               USA, 48–57. doi:10.18653/v1/2024.futured-1.5
 [5] Simin Chen, Yiming Chen, Zexin Li, Yifan Jiang, Zhongwei Wan, Yixin He, Dezhi         [21] Rob J. Hyndman and George Athanasopoulos. 2018. Forecasting: Principles and
     Ran, Tianle Gu, Haizhou Li, Tao Xie, and Baishakhi Ray. 2025. Benchmarking                 Practice. OTexts.
     Large Language Models Under Data Contamination: A Survey from Static to               [22] Ezra Karger, Houtan Bastani, Yueh-Han Chen, Zachary Jacobs, Danny Halawi,
     Dynamic Evaluation. In Proceedings of the 2025 Conference on Empirical Methods in          Fred Zhang, and Philip E. Tetlock. 2025. ForecastBench: A Dynamic Benchmark
     Natural Language Processing. Association for Computational Linguistics, Suzhou,            of AI Forecasting Capabilities. International Conference on Learning Represen-
     China, 10080–10098. doi:10.18653/v1/2025.emnlp-main.511                                    tations. doi:10.48550/arXiv.2409.19839
 [6] Tianqi Chen and Carlos Guestrin. 2016. XGBoost: A Scalable Tree Boosting              [23] Douwe Kiela, Max Bartolo, Yixin Nie, Divyansh Kaushik, Atticus Geiger, Zhengx-
     System. In Proceedings of the 22nd ACM SIGKDD International Conference on                  uan Wu, Bertie Vidgen, Grusha Prasad, Amanpreet Singh, Pratik Ringshia, Zhiyi
     Knowledge Discovery and Data Mining. 785–794. doi:10.1145/2939672.2939785                  Ma, Tristan Thrush, Sebastian Riedel, Zeerak Waseem, Pontus Stenetorp, Robin
 [7] Wei-Lin Chiang, Lianmin Zheng, Ying Sheng, Anastasios Nikolas Angelopoulos,                Jia, Mohit Bansal, Christopher Potts, and Adina Williams. 2021. Dynabench:
     Tianle Li, Dacheng Li, Hao Zhang, Banghua Zhu, Michael Jordan, Joseph E.                   Rethinking Benchmarking in NLP. In Proceedings of the 2021 Conference of the
     Gonzalez, and Ion Stoica. 2024. Chatbot Arena: An Open Platform for Evaluating             North American Chapter of the Association for Computational Linguistics: Hu-
     LLMs by Human Preference. arXiv:2403.04132 [cs.AI] https://arxiv.org/abs/2403.             man Language Technologies. Association for Computational Linguistics, Online,
     04132                                                                                      4110–4124. doi:10.18653/v1/2021.naacl-main.324
 [8] David V. Day, Sandy Gordon, and Corinna Fink. 2012. The Sporting Life: Exploring      [24] Frank Konietschke and Markus Pauly. 2014. Bootstrapping and Permuting Paired
     Organizations through the Lens of Sport. Academy of Management Annals 6, 1                 T-Test Type Statistics. Statistics and Computing 24, 3 (May 2014), 283–296. doi:10.
     (2012), 397–433. doi:10.1080/19416520.2012.678697                                          1007/s11222-012-9370-4
 [9] Mark J. Dixon and Stuart G. Coles. 1997. Modelling Association Football Scores        [25] Anders Krogh and Jesper Vedelsby. 1994. Neural Network Ensembles, Cross
     and Inefficiencies in the Football Betting Market. Journal of the Royal Statistical        Validation, and Active Learning. In Advances in Neural Information Process-
     Society: Series C 46, 2 (1997), 265–280. doi:10.1111/1467-9876.00065                       ing Systems 7. MIT Press. https://proceedings.neurips.cc/paper/1994/hash/
[10] Stefan Feuerriegel, Christopher Barrie, M. J. Crockett, Laura K. Globig, Killian L.        b8c37e33defde51cf91e1e03e51657da-Abstract.html
     McLoughlin, Dan-Mircea Mirea, Arthur Spirling, Diyi Yang, Tim Althoff, Maria          [26] Christoph Leitner, Achim Zeileis, and Kurt Hornik. 2010. Forecasting Sports
     Antoniak, Lisa P. Argyle, Ashwini Ashokkumar, Mohammad Atari, Hannah                       Tournaments by Ratings of (Prob)abilities: A Comparison for the EURO 2008.
     Bailey, Kevin Bauer, Umang Bhatt, Yidong Chai, Tanmoy Chakraborty, Yanto                   International Journal of Forecasting 26, 3 (2010), 471–481. doi:10.1016/j.ijforecast.
     Chandra, Huimin Chen, Hal Daumé III, Gianmarco De Francisci Morales, Morteza               2009.10.001
     Dehghani, Danica Dillion, Johannes C. Eichstaedt, Kerstin Forster, Dominique          [27] Christophe Ley, Tom Van de Wiele, and Hans Van Eetvelde. 2019. Ranking Soccer
     Geissler, Kurt Gray, Thomas L. Griffiths, Hartmann Jochen, Oliver P. Hauser,               Teams on the Basis of Their Current Strength: A Comparison of Maximum
     James K. He, Rahul Hemrajani, Felix Holzmeister, Angel Hsing-Chi Hwang,                    Likelihood Approaches. Statistical Modelling 19, 1 (2019), 55–73. doi:10.1177/
     Tiancheng Hu, Anna A. Ivanova, Nils Köbis, Yara Kyrychenko, Himabindu                      1471082X18817650
     Lakkaraju, Jia Liu, Abdurahman Maarouf, Sebastian Maier, Lennart Meincke,             [28] Percy Liang, Rishi Bommasani, Tony Lee, Dimitris Tsipras, Dilara Soylu, Michi-
     Rada Mihalcea, Brent Mittelstadt, Saif M. Mohammad, Mor Naaman, Oded Netzer,               hiro Yasunaga, Yian Zhang, Deepak Narayanan, Yuhuai Wu, Ananya Kumar,
     Alice Oh, Desmond C. Ong, Francesco Pierri, Barbara Plank, Iyad Rahwan, Talal              Benjamin Newman, Binhang Yuan, Bobby Yan, Ce Zhang, Christian Cosgrove,
     Rahwan, Pooja S. B. Rao, Claire E. Robertson, David M. Rothschild, Matthew J.              Christopher D. Manning, Christopher Ré, Diana Acosta-Navas, Drew A. Hudson,
     Salganik, Eric Schulz, Chirag Shah, Yash Raj Shrestha, Ekaterina Shutova, Alexan-          Eric Zelikman, Esin Durmus, Faisal Ladhak, Frieda Rong, Hongyu Ren, Huaxiu
     dra A. Siegel, Almog Simchon, Huan Sun, Malte Toetzke, Jay J. Van Bavel, Michelle          Yao, Jue Wang, Keshav Santhanam, Laurel Orr, Lucia Zheng, Mert Yuksekgonul,
     Vaccaro, Jennifer Wortman Vaughan, Effy Vayena, Pedro O. S. Vaz de Melo, Briana            Mirac Suzgun, Nathan Kim, Neel Guha, Niladri Chatterji, Omar Khattab, Pe-
     Vecchione, Angelina Wang, Robert West, Robb Willer, Dirk U. Wulff, Renwen                  ter Henderson, Qian Huang, Ryan Chi, Sang Michael Xie, Shibani Santurkar,
     Zhang, Simone Zhang, Steve Rathje, and Manoel Horta Ribeiro. 2026. A Reporting             Surya Ganguli, Tatsunori Hashimoto, Thomas Icard, Tianyi Zhang, Vishrav
     Checklist for Large Language Models in Behavioural Science. Nature Human                   Chaudhary, William Wang, Xuechen Li, Yifan Mai, Yuhui Zhang, and Yuta Ko-
     Behaviour 10, 7 (July 2026), 1182–1186. doi:10.1038/s41562-026-02492-7                     reeda. 2023. Holistic Evaluation of Language Models. arXiv:2211.09110 [cs.CL]
[11] Stefan Feuerriegel, Abdurahman Maarouf, Dominik Bär, Dominique Geissler,                   https://arxiv.org/abs/2211.09110
     Jonas Schweisthal, Nicolas Pröllochs, Claire E. Robertson, Steve Rathje, Jochen       [29] Yachuan Liu, Xiaochun Wei, Lin Shi, Xinnuo Li, Bohan Zhang, Paramveer Dhillon,
     Hartmann, Saif M. Mohammad, Oded Netzer, Alexandra A. Siegel, Barbara Plank,               and Qiaozhu Mei. 2026. ExAnte: A Benchmark for Ex-Ante Inference in Large
     and Jay J. Van Bavel. 2025. Using Natural Language Processing to Analyse Text              Language Models. In Proceedings of the 19th Conference of the European Chapter of
     Data in Behavioural Science. Nature Reviews Psychology 4, 2 (2025), 96–111.                the Association for Computational Linguistics (Volume 1: Long Papers). Association
     doi:10.1038/s44159-024-00392-z                                                             for Computational Linguistics, Rabat, Morocco, 1551–1571. doi:10.18653/v1/2026.
[12] Dennis Frauen, Athiya Deviyani, Mihaela van der Schaar, and Stefan Feuerriegel.            eacl-long.72
     2026. Nonparametric LLM Evaluation from Preference Data. arXiv preprint               [30] Zhiyi Ma, Kawin Ethayarajh, Tristan Thrush, Somya Jain, Ledell Wu, Robin Jia,
     arXiv:2601.21816 (2026). arXiv:2601.21816                                                  Christopher Potts, Adina Williams, and Douwe Kiela. 2021. Dynaboard: An
[13] Tilmann Gneiting and Adrian E. Raftery. 2007. Strictly Proper Scoring Rules,               Evaluation-As-A-Service Platform for Holistic Next-Generation Benchmarking.
     Prediction, and Estimation. J. Amer. Statist. Assoc. 102, 477 (2007), 359–378.             Advances in Neural Information Processing Systems 34. https://proceedings.
     doi:10.1198/016214506000001437                                                             neurips.cc/paper/2021/hash/55b1927fdafef39c48e5b73b5d61ea60-Abstract.html
[14] Andreas Groll, Christophe Ley, Gunther Schauberger, and Hans Van Eetvelde.            [31] M. J. Maher. 1982. Modelling Association Football Scores. Statistica Neerlandica
     2019. A Hybrid Random Forest to Predict Soccer Matches in International                    36, 3 (1982), 109–118. doi:10.1111/j.1467-9574.1982.tb00782.x
     Tournaments. Journal of Quantitative Analysis in Sports 15, 4 (2019), 271–287.        [32] Marcel Meyer, Sascha Kaltenpoth, Henrik Albers, Kevin Zalipski, and Oliver
     doi:10.1515/jqas-2018-0060                                                                 Müller. 2025. TS-Arena – A Live Forecast Pre-Registration Platform. arXiv
[15] Andreas Groll, Gunther Schauberger, and Gerhard Tutz. 2015. Prediction of Major            preprint arXiv:2512.20761. doi:10.48550/arXiv.2512.20761
     International Soccer Tournaments Based on Team-Specific Regularized Poisson           [33] Douglas C. Montgomery. [n. d.]. Design and Analysis of Experiments, 10th Edition
     Regression: An Application to the FIFA World Cup 2014. Journal of Quantitative             | Wiley. https://www.wiley.com/en-us/design-and-analysis-of-experiments-10th-
     Analysis in Sports 11, 2 (2015), 97–115. doi:10.1515/jqas-2014-0051                        edition-p-9781119492443.
                                                                                           [34] Fotios Petropoulos, Daniele Apiletti, Vassilios Assimakopoulos, Mohamed Zied
                                                                                                Babai, Devon K. Barrow, Souhaib Ben Taieb, Christoph Bergmeir, Ricardo J.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                   KDD 2027, August 1–5, 2027, San Jose, CA, USA.


     Bessa, Jakub Bijak, John E. Boylan, Jethro Browell, Claudio Carnevale, Jennifer L.
     Castle, Pasquale Cirillo, Michael P. Clements, Clara Cordeiro, Fernando Luiz
     Cyrino Oliveira, Shari De Baets, Alexander Dokumentov, Joanne Ellison, Pi-
     otr Fiszeder, Philip Hans Franses, David T. Frazier, Michael Gilliland, M. Sinan
     Gönül, Paul Goodwin, Luigi Grossi, Yael Grushka-Cockayne, Mariangela Guidolin,
     Massimo Guidolin, Ulrich Gunter, Xiaojia Guo, Renato Guseo, Nigel Harvey,
     David F. Hendry, Ross Hollyman, Tim Januschowski, Jooyoung Jeon, Victor
     Richmond R. Jose, Yanfei Kang, Anne B. Koehler, Stephan Kolassa, Nikolaos
     Kourentzes, Sonia Leva, Feng Li, Konstantia Litsiou, Spyros Makridakis, Gael M.
     Martin, Andrew B. Martinez, Sheik Meeran, Theodore Modis, Konstantinos
     Nikolopoulos, Dilek Önkal, Alessia Paccagnini, Anastasios Panagiotelis, Ioannis
     Panapakidis, Jose M. Pavía, Manuela Pedio, Diego J. Pedregal, Pierre Pinson,
     Patrícia Ramos, David E. Rapach, J. James Reade, Bahman Rostami-Tabar, Michał
     Rubaszek, Georgios Sermpinis, Han Lin Shang, Evangelos Spiliotis, Aris A. Syn-
     tetos, Priyanga Dilini Talagala, Thiyanga S. Talagala, Len Tashman, Dimitrios
     Thomakos, Thordis Thorarinsdottir, Ezio Todini, Juan Ramón Trapero Arenas,
     Xiaoqian Wang, Robert L. Winkler, Alisa Yusupova, and Florian Ziel. 2022. Fore-
     casting: Theory and Practice. International Journal of Forecasting 38, 3 (2022),
     705–871. doi:10.1016/j.ijforecast.2021.11.001
[35] Joelle Pineau, Philippe Vincent-Lamarre, Koustuv Sinha, Vincent Larivière,
     Alina Beygelzimer, Florence d’Alché-Buc, Emily Fox, and Hugo Larochelle.
     2020. Improving Reproducibility in Machine Learning Research (A Report
     from the NeurIPS 2019 Reproducibility Program). arXiv:2003.12206 [cs.LG]
     doi:10.48550/arXiv.2003.12206
[36] Daniel J. Power. 2002. Decision Support Systems: Concepts and Resources for
     Managers (1. publ ed.). Quorum Books, Westport, Conn.
[37] Sarah Pratt, Seth Blumberg, Pietro Kreitlon Carolino, and Meredith Ringel Mor-
     ris. 2024. Can Language Models Use Forecasting Strategies? arXiv preprint
     arXiv:2406.04446. doi:10.48550/arXiv.2406.04446
[38] Markel Rico-González, José Pino-Ortega, Amaia Méndez, Filipe Clemente, and
     Arnold Baca. 2022. Machine Learning Application in Soccer: A Systematic Review.
     Biology of Sport 40, 1 (2022), 249–263. doi:10.5114/biolsport.2023.112970
[39] J. Shim, Merrill Warkentin, James Courtney, Daniel Power, Ramesh Sharda, and
     Christer Carlsson. 2002. Past, Present, And Future Of Decision Support Tech-
     nology. Decision Support Systems 33, 2 (Jan. 2002), 111–126. doi:10.1016/S0167-
     9236(01)00139-7
[40] Colin White, Samuel Dooley, Manley Roberts, Arka Pal, Benjamin Feuer, Sid-
     dhartha Jain, Ravid Shwartz-Ziv, Neel Jain, Khalid Saifullah, Sreemanti Dey,
     Shubh Agrawal, Sandeep Sandha, Siddartha Naidu, Chinmay Hegde, Yann LeCun,
     Tom Goldstein, Willie Neiswanger, and Micah Goldblum. 2025. LiveBench: A
     Challenging, Contamination-Limited LLM Benchmark. International Conference
     on Learning Representations. https://proceedings.iclr.cc/paper_files/paper/2025/
     hash/e4a46394ba5378b3f9a186a5b4c650d1-Abstract-Conference.html
[41] Richard A. Wolfe, Karl E. Weick, John M. Usher, James R. Terborg, Laura Poppo,
     A. J. Murrell, John M. Dukerich, Deborah C. Core, Kevin E. Dickson, and James S.
     Jourdan. 2005. Sport and Organizational Studies: Exploring Synergy. Journal of
     Management Inquiry 14, 2 (2005), 182–210. doi:10.1177/1056492605275245
[42] Qi Yan, Raihan Seraj, Jiawei He, Lili Meng, and Tristan Sylvain. 2024.
     AutoCast++: Enhancing World Event Prediction with Zero-Shot Ranking-
     Based Context Retrieval.          International Conference on Learning Rep-
     resentations.           https://proceedings.iclr.cc/paper_files/paper/2024/hash/
     93f01c8d9b355d7bbe3f353b44ccde66-Abstract-Conference.html
[43] Qingchuan Yang, Simon Mahns, Sida Li, Anri Gu, Jibang Wu, and Haifeng Xu.
     2026. LLM-as-a-Prophet: Understanding Predictive Intelligence with Prophet
     Arena. International Conference on Learning Representations.              https://
     openreview.net/forum?id=VpiHkMSPqI
[44] Achim Zeileis, Christoph Leitner, and Kurt Hornik. 2018. Probabilistic Forecasts
     for the 2018 FIFA World Cup Based on the Bookmaker Consensus Model. Working
     Papers in Economics and Statistics 2018-09. University of Innsbruck, Innsbruck,
     Austria. https://EconPapers.repec.org/RePEc:inn:wpaper:2018-09
[45] Andy Zou, Tristan Xiao, Ryan Jia, Joe Kwon, Mantas Mazeika, Richard Li, Dawn
     Song, Jacob Steinhardt, Owain Evans, and Dan Hendrycks. 2022. Forecasting
     Future World Events with Neural Networks. Advances in Neural Informa-
     tion Processing Systems 35. https://proceedings.neurips.cc/paper/2022/hash/
     aec870a6772336c15dac992c16f2e7c9-Abstract-Datasets_and_Benchmarks.html

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                       Schröder and Schweisthal, et al.


A     Use of LLM Tools                                                    We assembled the package from the retained records after the
We used OpenAI Codex and Anthropic Claude as assistive tools              evaluation, so its hashes verify integrity but do not timestamp
for software development, analysis implementation, visualization,         the forecasts. It preserves the original 21 July 2026 CSV byte for
and manuscript drafting and editing. The authors conceived the            byte: 9,984 match attempts and 480 tournament predictions. We
study, directed and verified all work, and take responsibility for the    reconcile the 104 resolved fixtures and all match and tournament
final content. The rationale analysis additionally uses a frozen LLM      prediction identifiers against a read-only database snapshot. The
annotator as part of the method (Appendix E).                             deployment seed in the repository contains only a partial startup
                                                                          dataset, and analyses should use this release.
B     Long-Term Operation                                                    The release includes CSV and compressed JSONL files, a
                                                                          schema, missingness and reconciliation reports, and a versioned
Long-term operation, maintenance, and extensions.                         manifest.json with SHA-256 hashes, row counts, join keys,
LLM-SoccerArena is designed as a continuously operating                   source references, and artifact locations. Stable prediction IDs link
benchmark. Its automated end-to-end pipeline supports event               the exported records to raw prompts and responses, prompt hashes,
registration, forecast collection, validation, outcome resolution,        recorded inference settings, provider metadata, available citation
evaluation, and leaderboard updates with limited manual                   annotations, latency, token counts, costs, and retained repair
intervention. Three components keep the benchmark useful                  responses. The original CSV omitted an empty Actual advancer
beyond a single tournament. (1) We recorded and froze the                 field in its 480 tournament rows. The companion snapshot.csv
World Cup forecasts before the outcomes were known. This                  restores that column; match rows and Table 2 are unchanged.
prospective record cannot be recreated after the tournament               Tournament correctness fields and zero points in this CSV are
and remains a fixed reference for future model versions. (2) The          unscored placeholders.
same infrastructure collects forecasts for the 2026/27 seasons               The balanced main panel contains 8,736 valid match forecasts.
of La Liga, the Premier League, and the Bundesliga at season              Table 2 uses the 1,456 probabilistic forecasts made at T−24h by seven
opening and at T–24h. (3) We release the complete pipeline, from          models for 104 matches under two information-access conditions.
event registration to evaluation and leaderboard, under the MIT           The release lists both cohorts’ prediction IDs. Its standalone Python
License. Other researchers can therefore run, extend, or modify           runner averages the two access conditions within each match, then
the benchmark for new models and competitions independently               reproduces all 35 point estimates and 70 confidence limits in Table 2
of our hosted instance. Long-term maintenance can include                 at the reported precision using the documented stratified bootstrap
regularly registering new model versions and forecasting                  and fixed per-metric seeds.
configurations. Continuous operation enables evaluation at scale             After extracting the release and installing Python 3.12 and
and creates a longitudinal record of changes in LLM forecasting,          NumPy 2.5.1, the complete offline commands are:
tool use, and probabilistic reasoning.                                    python reproduce-table2.py --verify-checksums .
                                                                          python reproduce-table2.py --csv snapshot-original.csv
   Interim league results. The ongoing league collection currently
contains 155 completed matches: 69 from La Liga, 50 from the              The runner writes recomputed results and fails on integrity, cohort,
Premier League, and 36 from the Bundesliga. For 127 of these              metric, or reported-value mismatches. REPRODUCTION.md gives en-
matches, all seven LLMs produced a valid T–24h forecast. We com-          vironment setup and output options. No API key, model call, or
pare these forecasts with the bookmaker consensus at the same             search request is required.
nominal horizon, constructed as in Appendix F. The bookmaker
                                                                             Inference settings and archival limits. The retained records specify
consensus reaches a mean Brier score of 0.5778 [0.5187, 0.6375],
                                                                          temperature 0, top-𝑝 1, one sample, and maximum output tokens
the best individual LLM (Qwen) 0.5779 [0.5232, 0.6327], and the
                                                                          of 5,000 for match forecasts and 9,000 for tournament forecasts.
equal-weight LLM ensemble 0.5785 [0.5252, 0.6317]. No individual
                                                                          Historical request-building code configures JSON responses and
LLM differs significantly from the bookmaker consensus after Holm
                                                                          web-search limits of three results per search, with six total results
correction. These interim results cover the opening part of each
                                                                          for match forecasts or eight for tournament forecasts, and low
season. The platform publishes all league forecasts and results.
                                                                          search context. Because complete request bodies, runtime overrides,
                                                                          collection-time Git revisions, search-engine routing, and random
C     Evaluation and Reproducibility Details
                                                                          seeds were not stored for every run, we report these search settings
This appendix provides the details required to reproduce the World        as the historical defaults in the source code. SETTINGS.md separates
Cup 2026 evaluation. It defines the frozen analysis snapshot, model       recorded fields from historical defaults and identifies the archived
registry, recorded fields, evaluation measures, statistical procedures,   source files.
and supplementary analyses. The main results use the balanced                Provider-returned traces consist of citation annotations where
seven-model panel without imputation. Claude Fable is retained            available, rather than complete internal query, retrieval, or exe-
only as additional archive coverage and is excluded from all main         cution histories. The legacy num_tool_calls field counts stored
analyses. Reporting follows [10].                                         annotation entries and does not measure the number of search
                                                                          invocations. Provider-reported search counters complement these
C.1     Frozen Analysis Snapshot                                          annotations where available (Appendix E). Missing trace metadata
The evaluated prediction set is released as worldcup2026-                 therefore leaves the search status unknown. Reported costs and
2026-07-21-v1 at the versioned data entry point on the first page.        tokens describe the stored completion where available; retained

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                KDD 2027, August 1–5, 2027, San Jose, CA, USA.


repair responses may contain separate usage, but a complete ledger        C.6    Output Validation
of all retries, repairs, and internal search charges is unavailable.      The archive contains 9,984 scheduled match attempts. The seven
Missing values remain missing.                                            main model versions each provide a complete panel of 1,248 valid
                                                                          forecasts, giving the 8,736 forecasts used in the main evaluation.
                                                                          Claude Fable contributes 580 additional valid forecasts and 668
C.2     Frozen Model Registry
                                                                          API errors. Across the full archive, 9,106 responses are directly
Table 4 resolves every short model name used in the paper. All calls      valid and 210 become valid after one repair. No match response
were routed through OpenRouter to the listed provider endpoint.           requires deterministic probability normalization. Table 7 reports
The frozen registry did not store a verified public-weight release        the model-specific counts.
for any exact deployed endpoint, so the table reports “unverified”
rather than inferring availability from a related model family. Web       C.7    Artifact Provenance
search was assigned in the open-book condition and disabled in the
                                                                          The versioned release manifest inventories the packaged CSV,
closed-book condition. Observed search use is analyzed separately.
                                                                          JSONL provenance, cohort identifiers, historical source files, set-
                                                                          tings documentation, and standalone Table 2 reproduction code. It
C.3     Recorded Forecast Fields                                          records artifact hashes, counts, join keys, available provenance, and
                                                                          limitations. A separate SHA256SUMS file also covers the manifest.
Table 5 defines the content and provenance stored for every match
                                                                          Release assembly revisions are identified separately from the
forecast. All benchmark conditions use the same response schema.
                                                                          unknown collection-time deployment revision; integrity hashes
Information access and prompting strategy change how the forecast
                                                                          are not independent timestamps or signatures.
is produced, not what the model must report.
                                                                             The packaged reproduction/table2.json records the recom-
                                                                          puted estimates, intervals, standard errors, per-metric bootstrap
C.4     Evaluation Measures                                               seeds, cohort hashes, and validation results. reproduction/
                                                                          table2.csv presents the corresponding table. Acceptance checks
Table 6 defines the complete evaluation set. We keep the measures
                                                                          cover SQLite integrity, the 104-match universe, exact prediction-
separate because probability quality, categorical accuracy, score
                                                                          ID reconciliation, prompt hashes, CSV-to-record agreement,
prediction, confidence, output validity, and operational behavior
                                                                          completeness of the seven-model panel, probability bounds and
capture different properties of an LLM forecast.
                                                                          sums, stored-metric recomputation, and all 105 displayed Table 2
                                                                          values. This release’s verified standalone reproduction target is
C.5     Statistical Analysis                                              Table 2; it does not claim a complete executable artifact for every
                                                                          supplementary figure or analysis.
The primary match analysis evaluates T–24h H/D/A forecasts from
                                                                             The public original CSV and retained match provenance con-
the balanced seven-model panel without imputation. Information
                                                                          tain the same 9,984 match attempts. Corrections to a published
access is analyzed by assigned closed-book or open-book condition
                                                                          package receive a new release version; the live analytics page and
regardless of observed search. A secondary sensitivity analysis
                                                                          deployment seed are not substitutes for this fixed snapshot.
retains only open-book forecasts with positive provider search
counters. Model-version and prompting-strategy comparisons hold           C.8    Public Platform Views
the remaining benchmark conditions fixed.
    Each paired contrast is reduced to one difference per match af-
ter the stated aggregation. We estimate uncertainty with 10,000
studentized bootstrap replicates that resample complete matches
within group-stage and knockout strata. We test paired mean differ-
ences with 10,000 sign-flip permutations. We report estimates, 95%
intervals, raw 𝑝-values, Holm-adjusted 𝑝-values where applicable,
and the relevant match and record counts. The declared Holm fam-
ilies cover information-access and prompting-strategy contrasts,
complete-panel model pairs, operational snapshots, eligible stages,
ensemble comparisons, and the comparisons with the market and
fitted reference baselines. All random procedures use master seed
20260715.
    Robustness checks preserve the paired design. They restrict real-
ized lead times, repeat the information-access estimate after delet-
ing each match in turn, summarize tournament stages, and resample
complete matches for calibration intervals. Tournament forecasts
are analyzed at the question level because all configurations for one
question share the same realized outcome. Confidence and rationale
results are associative; they do not establish causal information use
or private model reasoning.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                         Schröder and Schweisthal, et al.


Table 4: Model registry. The seven complete model versions form the balanced main analysis panel. The online archive also
includes Claude Fable 5 with partial coverage, because data collection was temporarily paused while U.S. export controls
restricted access to the model.

Model                    Provider       Configured API identifier       Canonical frozen version             Public       Web access   Analysis role
                                                                                                             weights

GPT-5.5                  OpenAI         openai/gpt-5.5                  openai/gpt-5.5-20260423              Unverified   Assigned     Main panel
Claude Opus 4.8          Anthropic      anthropic/claude-opus-4.8       anthropic/claude-4.8-opus-20260528   Unverified   Assigned     Main panel
Gemini 3.1 Pro Preview   Google         google/gemini-3.1-pro-preview   google/gemini-3.1-pro-preview-       Unverified   Assigned     Main panel
                                                                        20260219
Grok 4.3                 xAI            x-ai/grok-4.3                   x-ai/grok-4.3-20260430               Unverified   Assigned     Main panel
DeepSeek V4 Pro          DeepSeek       deepseek/deepseek-v4-pro        deepseek/deepseek-v4-pro-20260423    Unverified   Assigned     Main panel
Qwen 3.7 Max             Qwen           qwen/qwen3.7-max                qwen/qwen3.7-max-20260520            Unverified   Assigned     Main panel
Mistral Large 2512       Mistral AI     mistralai/mistral-large-2512    mistralai/mistral-large-2512         Unverified   Assigned     Main panel


                               Table 5: Forecast content and provenance recorded for each match-level attempt.

 Object                               Stored fields                                          Interpretation and use
 90-minute probabilities              𝑝𝑖,H , 𝑝𝑖,D , and 𝑝𝑖,A                                 Probabilities of a home win, draw, and away win after regulation
                                                                                             time plus stoppage time. Values must lie in [0, 1] and sum to one.
                                                                                             This is the primary forecast target.
 Goal and score forecast              Predicted mean home and away goals; most               Predicted mean goal counts and one most likely scoreline. These
                                      likely 90-minute score                                 fields support exact-score, goal-difference, tendency, error, and
                                                                                             scoreline-probability agreement analyses.
 Advancement forecast                 Home and away advancement probabilities                For knockout matches, the probability that each team advances after
                                                                                             extra time and penalties if required. For group-stage matches, these
                                                                                             fields are null.
 Self assessment and rationale        Confidence in [0, 1]; short generated rationale        Confidence is the model’s overall self assessment, not a probability
                                                                                             that its selected outcome is correct. The rationale supports analysis
                                                                                             of mentioned evidence and is not treated as private model reasoning.
 Benchmark identity                   Match, model version, provider, forecast horizon,      These fields form the stable forecast key and prevent accidental
                                      information access, prompting strategy, sample         duplication or mixing of benchmark conditions.
                                      ID
 Execution provenance                 Scheduled and actual timestamps, minutes to            These fields support audit of timing, failures, cited sources, and
                                      kickoff, raw prompt and prompt hashes, raw             reported completion usage. Coverage and missingness are explicit;
                                      response, response ID, provider citation               annotations are not full search logs and costs are not an exhaustive
                                      annotations, and available latency, token, and         retry ledger.
                                      cost fields
 Validation provenance                Parsed fields, validation status and errors,           Raw responses are never overwritten. Validated values and every
                                      original and final probability sums,                   permitted transformation remain linked to the original response.
                                      normalization and repair flags, scoring eligibility

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                                               KDD 2027, August 1–5, 2027, San Jose, CA, USA.


Table 6: Evaluation measures. Lower is better for losses and errors; higher is better for accuracy, points, validity, and observed-
search rates. Calibration, confidence, agreement, diversity, and rationale analyses are diagnostic.

 Dimension                         Measure                                             Definition
 Probability quality               Brier score; log loss; ranked probability score     Unscaled three-class Brier score and negative log probability assigned to the realized 90-minute outcome. The
                                                                                       ranked probability score treats home win, draw, and away win as ordered outcomes and averages the squared
                                                                                       differences between the cumulative forecast and outcome distributions. Analogous two-class scores are computed
                                                                                       for advancement forecasts.
 Categorical quality               Modal H/D/A accuracy; advancement accuracy          Whether the realized class belongs to the set of maximum-probability classes. If 𝑘 classes share the maximum, each
                                                                                       receives credit 1/𝑘 . Advancement uses the larger of the two advancement probabilities.
 Scoreline quality                 Exact score; goal difference; tendency; absolute    Indicators for the exact 90-minute score, correct signed goal difference, and correct H/D/A tendency implied by the
                                   errors                                              scoreline. Absolute errors cover home goals, away goals, total goals, and goal difference.
 Game-style score                  Scoring System points                               Five points for the exact score, two for the correct goal difference, one for the correct tendency, and zero otherwise.
                                                                                       The categories are mutually exclusive.
 Calibration                       Outcome-specific reliability                        For home, draw, and away separately, mean predicted probabilities are compared with observed frequencies in five
                                                                                       approximately equal-frequency bins. Uncertainty resamples complete matches.
 Self reported confidence          Within-condition confidence association             Confidence is ranked within each model-version, information-access, and prompting-strategy condition. Brier score
                                                                                       and modal accuracy are compared across relative confidence groups.
 Scoreline probability agreement   Modal agreement; mean-goal distance; sum            Agreement between the H/D/A outcome implied by the most likely scoreline and the outcome with the highest
                                   audits                                              reported probability; distance between predicted mean goals and scoreline goals; deviations from required probability
                                                                                       sums.
 Forecast diversity                Probability correlation; Jensen–Shannon             Pairwise similarity of model probability vectors within identical match and benchmark conditions, plus the perfor-
                                   divergence; same-condition ensemble                 mance of an equal-weight probability average formed without mixing conditions.
 Output validity                   Validity, repair, normalization, and missingness    Shares of scheduled calls that are directly valid, valid after deterministic normalization, valid after one repair, invalid
                                   rates                                               after repair, API errors, or timeouts.
 Observed search use               Search-observed and trace-availability rates        Among open-book calls, we report evidence of retrieval from returned citations or positive provider counters. Calls
                                                                                       with neither signal have unknown status. Search tools are disabled for closed-book calls.
 Resource use                      Latency, input and output tokens, and cost          Per-attempt distributions and aggregate consumption by model version and benchmark condition. Failed calls
                                                                                       remain in operational denominators when metadata are available.
 Generated rationale               Length and evidence-category prevalence             Word count and adjudicated mentions of prespecified evidence types in non-empty rationales. Categories describe
                                                                                       generated text, not factual correctness, actual source use, or private model reasoning.
 Tournament forecasts              Choice scores, set recovery, and probability        Brier score, log loss, and final-selection accuracy for one-team questions; exact four-team set recovery, mean team
                                   sums                                                recovery, marginal probability error, and probability-sum audit for semifinalists.


Table 7: Validation outcomes for all scheduled match attempts. Repaired responses are valid for scoring. Claude Fable is
excluded from the balanced main analysis.

                               Model version                      Scheduled           Directly valid          Valid after repair              API error          Scorable
                               GPT 5.5                                     1,248                   1,248                               0                   0           1,248
                               Claude Opus 4.8                             1,248                   1,246                               2                   0           1,248
                               Gemini 3.1 Pro Preview                      1,248                   1,194                              54                   0           1,248
                               Grok 4.3                                    1,248                   1,246                               2                   0           1,248
                               DeepSeek V4 Pro                             1,248                   1,230                              18                   0           1,248
                               Qwen 3.7 Max                                1,248                   1,232                              16                   0           1,248
                               Mistral Large 2512                          1,248                   1,134                             114                   0           1,248
                               Main panel                                  8,736                   8,530                             206                  0            8,736
                               Claude Fable 5                              1,248                     576                               4                668              580
                               Full archive                                9,984                   9,106                             210                668            9,316

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                            Schröder and Schweisthal, et al.




(a) Match forecasts with scorelines, probabilities, benchmark condi-   (b) Filterable performance summaries and trajectories.
tions, and generated rationales.

Figure 3: Public interfaces to the auditable benchmark archive. Figure 1 summarizes the platform architecture; this figure
shows the records that readers can inspect on the public website.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                               KDD 2027, August 1–5, 2027, San Jose, CA, USA.


D Supplementary Results
D.1 Results

   We organize the results around five evaluation dimensions: (1)            The supplementary results follow the five evaluation dimensions
model performance, whether model versions differ in forecast              in the main paper. They provide the robustness checks, diagnostic
quality and provide distinct forecast signals; (2) information ac-        analyses, and complete figures that support the concise main-text
cess, whether current web information is retrieved, changes fore-         findings.
casts, and improves accuracy; (3) prompting strategy, whether
score-first or probabilistic forecast prompting changes forecast qual-
ity and cross-field consistency; (4) calibration, whether reported        D.2    Model Performance Details
probabilities and self-reported confidence correspond to observed         Model comparisons. The complete family contains 21 paired Brier-
accuracy; and (5) tournament forecasts, whether LLMs can pro-             score comparisons among the seven model versions. None remains
duce coherent longer-horizon predictions about the tournament             significant after Holm correction. The smallest adjusted 𝑝-value is
structure. Unless stated otherwise, match results use the balanced        0.055 for GPT compared with Mistral. The descriptive leaderboard
seven-model panel and compare forecasts on the same matches               therefore does not establish statistically distinct model tiers.
under matched benchmark conditions.                                          Tournament progression. Cumulative Brier score and modal
                                                                          accuracy are volatile early and stabilize as matches accumulate.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                                         Schröder and Schweisthal, et al.


Match-level median Brier increases from 0.403 in the group stage to                             matches, so this pattern describes the realized tournament rather
0.453 in the round of 32, 0.504 in the round of 16, 0.591 in the quar-                          than a general increase in difficulty.
terfinals, and 0.663 in the semifinals. The late stages contain few



                     A                    Cumulative Brier score                                                          B      Cumulative modal H/D/A accuracy




                                                                                       Accuracy (fractional tie credit)
                                                                                                                          100%
                 Mean Brier score




                                    0.6
                                                                                                                          80%


                                    0.4                                                                                   60%


                                    0.2                                                                                   40%

                                          0     20       40   60       80   100                                                  0     20     40     60        80       100
                                                 Completed matches                                                                      Completed matches



                 C                        Match-level forecast error by tournament stage
  Mean Brier score across models




                                    1.5

                                    1.2
         (lower is better)




                                    0.9

                                    0.6

                                    0.3

                                    0.0
                                           Group stage   Round of 32   Round of 16   Quarterfinal                                Semifinal Third-place match      Final
                                             (n=72)        (n=16)        (n=8)         (n=4)                                      (n=2)          (n=1)            (n=1)


Figure 4: Performance across the tournament. Cumulative trajectories use the balanced T–24h aggregation across both
information-access conditions and both prompting strategies. Stage distributions show one complete-panel mean per match
with raw observations and stage sample sizes.

   Forecast similarity. We compare model versions only within                                     Open-book access does not detectably increase this convergence.
the same T–24h match, information-access condition, and prompt-                                 Mean pairwise Jensen–Shannon divergence is 0.00452 in the closed-
ing strategy. Mean pairwise Jensen–Shannon divergence is 0.00442                                book condition and 0.00432 in the open-book condition. The paired
nats, with a range from 0.00162 to 0.00834. Mean pairwise proba-                                open-minus-closed difference is −0.2 × 10−3 nats, with a 95% confi-
bility correlation is 0.943, with a range from 0.903 to 0.984. These                            dence interval of [−0.9, 0.6] × 10−3 and 𝑝 = 0.593.
values show that the seven model versions produce highly similar                                  Same-condition ensemble. We average the seven probability
probability forecasts.                                                                          vectors only within the same match and benchmark conditions.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                               KDD 2027, August 1–5, 2027, San Jose, CA, USA.


The ensemble Brier score is 0.0047 lower than the average member                        [25]. The ensemble directionally outperforms four model versions
score. Under Brier loss, this difference is the nonnegative disagree-                   and trails three; none of the seven ensemble comparisons remains
ment term created by averaging nonidentical probability forecasts                       significant after Holm correction.



                         A           Pairwise JS divergence                                           B       Pairwise probability correlation
                                            Access contrast (open − closed)      10−3 nats                             Fisher-z mean across H/D/A        Mean r
                                               Δ = -0.2 [-0.9, 0.6], p = 0.593      10                                                                      1.00
                                      3.7                                                                      0.95
                                                                                    8
                                      3.3    2.5                                                               0.96 0.97                                    0.95
                                                                                    6
                                      4.2    5.6   4.4                                                         0.95 0.94 0.95
                                                                                    4
                                      1.6    3.2   2.4   4.1                                                   0.97 0.96 0.98 0.95                          0.90
                                                                                    2
                                      4.2    7.6   8.3   6.0   4.4                                             0.93 0.91 0.92 0.92 0.92
                                                                                    0                                                                       0.85
                                      3.5    4.5   4.4   6.0   3.2   5.6                                       0.94 0.93 0.95 0.93 0.94 0.90




               C                     Same-cell ensemble comparisons
  Average member (identity)




                                       −0.04              −0.03             −0.02             −0.01           0.00              0.01             0.02
                                                                             Δ Brier (ensemble − comparator)
                                                                            Negative values favor the ensemble


Figure 5: Forecast similarity and same-condition ensemble performance. The matrices report pairwise Jensen–Shannon
divergence and combined probability correlation. The forest plot compares the equal-weight ensemble with the average
member and each model version without mixing forecast horizons, information-access conditions, or prompting strategies.


D.3     Information Access Details

   Robustness. The T–24h closed-minus-open Brier improvement                               Observed search sensitivity. Among open-book forecasts with
remains stable when any one match is removed. The leave-one-                            positive provider search counters, paired Brier improvements over
match-out estimates range from 0.0208 to 0.0253. Restricting the                        the matched closed-book forecasts were 0.0255 (95% CI 0.0064–
analysis to calls made within 1,440 ± 90 minutes of kickoff gives an                    0.0433) at T–24h and 0.0272 (0.0074–0.0458) at T–2h. This subset
effect of 0.0217, with a 95% confidence interval of [0.0021, 0.0401],                   conditions on observed model behavior. In an instrumental-variable
across 101 matches. The three excluded matches fall outside this                        sensitivity analysis, assigned access served as the instrument for re-
prespecified timing window. The primary analysis retains all 104                        trieval. We jointly resampled matches for the Brier and retrieval-rate
matches.                                                                                contrasts. Counting all calls with unknown status first as searched
   The effect is largest in the round of 32, where the paired differ-                   and then as unsearched gave point-estimate ranges of 0.0228–0.0245
ence is 0.0611, with a 95% confidence interval of [0.0216, 0.0935] and                  and 0.0246–0.0262 at the two horizons, respectively. All endpoint
a Holm-adjusted 𝑝-value of 0.012. Stage-specific estimates remain                       confidence intervals excluded zero. An interpretation as a retrieval
secondary because the knockout stages contain few matches.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                               Schröder and Schweisthal, et al.


effect requires that access affects scores only through retrieval and             Variation across factors. A two-way decomposition of the 7×4
that enabling search does not prevent retrieval.                               matrix of T–24h cell means attributes 44.8% of the variation to the
   Model-specific effects. Access gains vary descriptively across              four information-access and prompting-strategy conditions, 40.5%
model versions. They range from approximately zero for Qwen to                 to model version, and 14.7% to their interaction. Bootstrap distribu-
0.0349 for GPT. These estimates are not treated as separate confir-            tions are broad. The decomposition supports treating information
matory effects. The model-specific distributions appear in Figure 7.           access as a first-class benchmark factor without claiming that it
                                                                               dominates every model difference.



                                     Access effect by tournament stage                                             Access effect over the match calendar
                             A                                                                    B
                          Overall                                                                                              Group stage              Knockout rounds
                                                                                                             0.2
             Group stage (n=72)




                                                                                      Closed − open Brier
             Round of 32 (n=16)                                                                              0.1
               Round of 16 (n=8)
                                                                                                             0.0
               Quarterfinal (n=4)
           Semifinal (n=2; desc.)                                                                           −0.1

  Third-place match (n=1; desc.)
                                                                                                            −0.2
               Final (n=1; desc.)

                                    −0.16 −0.08   0.00   0.08   0.16   0.24                                               20         40        60         80          100
                                           Δ Brier (closed − open)                                                          Chronological match number
                                 Positive values favor open-book forecasts

                             C       Forecast change across snapshots                             D                Operational burden
           Open: stage → T−24h                                                                     Mistral

                                                                                    DeepSeek

           Open: T−24h → T−2h                                                                               Grok

                                                                                                       Qwen

         Closed: stage → T−24h                                                    Claude Opus

                                                                                                            GPT

         Closed: T−24h → T−2h                                                                  Gemini

                                     −0.004 0.000 0.004 0.008 0.012 0.016                                          0%     50%       100%       $0.00     $0.15      $0.30
                                             Δ Brier (earlier − later)                                             Observed search use                 Added cost
                                    Positive values favor the later snapshot                                                                           per forecast


Figure 6: Information-access results. Panels show the pooled T–24h access effect, horizon comparisons, forecast changes across
snapshots, and operational burden. Observed search use in panel D is based on returned citations only. Positive Brier differences
favor open-book forecasts.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                               KDD 2027, August 1–5, 2027, San Jose, CA, USA.




                             GPT

                          Mistral

                Claude Opus

                            Grok

                    DeepSeek

                         Gemini

                           Qwen

                                         −0.4                 −0.2        0.0               0.2                0.4
                                                    Δ Brier = closed − open (positive favors open book)

Figure 7: Model-specific distributions of T–24h closed-minus-open Brier-score differences. The pooled access contrast is
prespecified; model-specific results are descriptive.


D.4     Prompting Strategy Details

   Complete metric comparison. We orient effects so that posi-            scoreline implies a draw while another H/D/A outcome has the
tive values favor probabilistic forecast prompting. The Brier-score       highest probability. At the same time, the mean reported draw prob-
effect is −0.0008, with a 95% confidence interval of [−0.0044, 0.0029]    ability decreases by 0.21 percentage points. Six of the seven model
and a Holm-adjusted 𝑝-value of 0.693. No significant effect appears       versions show the increase in draw scorelines.
for log loss, modal H/D/A accuracy, exact-score accuracy, or Scor-           Scoreline probability agreement. Agreement means that the
ing System points. Modal accuracy directionally favors score-first        most likely scoreline implies the outcome with the highest H/D/A
prompting by 0.89 percentage points, but the difference does not          probability, such as 2:1 together with home win. In the closed-
remain significant after correction.                                      book condition, agreement decreases from 69.0% under score-first
   Information-access interaction. Score-first prompting is di-           prompting to 62.4% under probabilistic forecast prompting. In the
rectionally better in the closed-book condition, while probabilis-        open-book condition, it decreases from 83.8% to 79.7%. Disagree-
tic forecast prompting is directionally better in the open-book           ment does not necessarily make a forecast invalid because one exact
condition. The additional probabilistic forecast advantage under          scoreline can be most likely even when another aggregate outcome
open-book access is 0.0067, with a 95% confidence interval of             has the highest probability.
[0.0001, 0.0138], raw 𝑝 = 0.055, and Holm-adjusted 𝑝 = 0.110.                Output validation. No prompting-strategy condition requires
   Reported forecasts. Probabilistic forecast prompting produces          deterministic probability normalization. Repairs are retained as
3.98 percentage points more score-implied draws, 4.05 points more         valid forecasts when the repaired response satisfies the original
exact 1–1 predictions, and 5.36 points more cases in which the            schema. Table 7 reports the complete match-level validation counts.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                 Schröder and Schweisthal, et al.



                       A                                                         B
    Overall prompt effect                                              Score-implied draw



                                                                                 Exact 1-1



                                                                           Draw probability



  Open-book interaction                                                   Modal divergence
                                                 0.000    0.006   0.012                       0.0        2.5           5.0             7.5
                                          Brier advantage                                     Probabilities first - score first
                                 (positive favors probabilities first)                            (percentage points)

Figure 8: Prompting-strategy effects. The left panel reports paired Brier contrasts. The right panel reports changes in score-
implied draws, exact 1–1 predictions, mean draw probability, and scoreline-probability disagreement. Positive values favor
probabilistic forecast prompting.




                                    Closed book
                                                             62.4%           69.0%




                                                         Score first       Probabilities first

                                                                                 79.7%           83.8%
                                       Open book
                                                         55.0%       65.0%      75.0%         85.0%
                                                          Share with score tendency matching
                                                               a modal H/D/A outcome

Figure 9: Agreement between the outcome implied by the most likely scoreline and the outcome with the highest reported
probability. Exact-score and aggregate-outcome modes need not coincide, so disagreement is not labeled a logical inconsistency.


D.5     Calibration Details

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                                     KDD 2027, August 1–5, 2027, San Jose, CA, USA.


   Probability calibration. For each T–24h match, information-                                      percentage points, with a 95% confidence interval of [−12.5, 4.9]
access condition, and prompting strategy, we average the seven                                      and 𝑝 = 0.461. The outcome-specific deviations do not establish
model probability vectors. This produces one probability vector                                     one consistent bias across all three outcomes.
for each of the 104 × 2 × 2 = 416 matched conditions. We divide                                        Self reported confidence. We rank confidence within each
the predicted probabilities into five approximately equal-frequency                                 model version, information-access condition, and prompting strat-
bins separately for home, draw, and away outcomes. Pointwise                                        egy because model versions use different confidence scales. We
intervals resample complete matches.                                                                preserve ties and group forecasts by relative confidence rank. From
   The calibration curves broadly follow the ideal diagonal, but                                    the lowest to the highest group, mean Brier score decreases from
several bins deviate and the uncertainty intervals are wide. Home                                   0.620 to 0.423, while modal H/D/A accuracy increases from 49.8%
probabilities vary around the diagonal without a simple directional                                 to 73.1%. Confidence therefore identifies easier and harder forecasts
pattern. Mean draw probability is 24.7%, compared with an observed                                  within a model configuration, but it is not interpreted as a calibrated
draw rate of 27.9%. The predicted-minus-observed difference is −3.2                                 probability of correctness.



    A                                Home outcome                                Draw outcome                                              Away outcome
                             100%


                              80%
        Observed frequency




                              60%


                              40%


                              20%


                               0%
                                    0%       20%   40%   60%       80% 100%     0%    20%    40%                  60%   80% 100%          0%     20%     40%    60%      80% 100%
                                                                                     Mean predicted probability
    B                               Brier score vs confidence                                 C                          Accuracy vs confidence
                                         1
                                                               2
  Mean Brier score




                             0.6                                                                                  80%
                                                                                             (higher is better)




                                                                                                                                                                                     5
                                                                                             Modal accuracy
  (lower is better)




                                                                      3                                                                                           4
                                                                           4                                                                             3
                             0.5
                                                                                         5                                                           2
                                                                                                                  60%
                             0.4                                                                                              1

                             0.3
                                                                                                                  40%

                                   56%       60%      64%      68%        72%   76%                                     56%       60%      64%       68%       72%        76%
                                                   Mean elicited confidence                                                             Mean elicited confidence


Figure 10: Probability calibration and self reported confidence. Home, draw, and away outcomes use separate reliability panels
with pointwise match-bootstrap intervals. Confidence groups are defined within model version, information access, and
prompting strategy; lower Brier score and higher modal accuracy indicate better forecasts.

D.6                          Tournament Forecast                                                        One-team questions. Across the 12 group-winner questions,
Before the tournament, the seven model versions answered 15                                          91.1% of final selections are correct. Group A has 26 correct selec-
longer-horizon questions: the 12 group winners, the four semifinal-                                  tions, ten groups have 28, and Group K has none. All 28 configura-
ists, the world champion, and the team of the top scorer. We evaluate                                tions select Portugal for Group K, which Colombia wins. This shared
both the final selections and the reported probabilities. Appendix G,                                error shows that agreement does not guarantee correctness. For
including Table 12, provides the exact question definitions.                                         the two tournament-wide one-team questions, 25 configurations
                                                                                                     select France as the team of the top scorer. The world champion is
                                                                                                     much harder: only five configurations select Spain, while 18 select

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                           Schröder and Schweisthal, et al.


France. Figure 2(c) reports the probability assigned to each realized       and four-pick checks. Three were accepted unchanged, 23 required
outcome and the correct-selection counts.                                   only rank recalculation, and two required one repair call followed
   Semifinalists. Ten of 28 configurations recover the exact four-          by rank recalculation (Claude Opus, open book, probabilistic fore-
team semifinal set. The mean forecast contains 3.29 of the four             cast; DeepSeek, closed book, score first). Both repairs preserved the
correct teams, so the final selections are often close even when the        reported probabilities, and no semifinal probabilities were rescaled.
complete set is not correct.                                                All 28 forecasts therefore enter both the four-pick set evaluation
                                                                                                                                1 ∑︁48              2
   Probability-sum audit. The 48 semifinal inclusion probabili-             and the candidatewise marginal Brier diagnostic 48      𝑗=1 (𝜌 𝑗 − 𝑦 𝑗 ) ,
ties should sum to four. Neither the instantiated prompts nor the           where 𝑦 𝑗 indicates actual semifinal qualification. Figure 11 reports
validation enforced this coherence condition, so we audit it after          the sums of the retained, unrescaled probabilities.
collection. All 28 main-panel forecasts passed the candidate, range,




                                                        Coherent target = 4
        0                        2                  4                   6                       8                      10                        12
                                           Sum across 48 semifinalist inclusion probabilities

Figure 11: Sums of the 48 retained semifinal inclusion probabilities across 28 configurations. The coherent target is four. Final
marginals, including the two repaired responses, are shown without rescaling.


E     Rationale Analysis

E.1     Scope                                                               E.2    Annotation Procedure
The rationale analysis covers 1,456 complete-panel T–24h prob-              A released keyword lexicon and the frozen annotator
abilistic forecast rationales. It studies generated text and observ-        z-ai/glm-5.2 label every rationale independently. The anno-
able provider traces, not private model reasoning. Source annota-           tator receives a fixed prompt, a temperature of zero, and no access
tions indicated search in 84.5% of open-book T–24h forecasts in the         to outcomes, forecast performance, model identity, or keyword
probabilistic-prompt panel. Across open-book forecasts, combining           labels. Raw responses from 73 batches covering all 1,456 rationales
annotations with provider search counters identified search evi-            are cached and frozen because temperature zero does not guarantee
dence in 93.1% at T–24h and 93.6% at T–2h. Search status remained           identical regeneration.
unknown for the other calls. At T–24h, 115 open-book calls had a               The prespecified categories are markets or odds, recent form, in-
positive search count but no returned citation. At T–2h this applied        juries or lineups, rankings or strength, tactics, venue or travel, tour-
to 134 calls. Closed-book calls had search disabled.                        nament context, explicit sources, and generic unsupported claims.
                                                                            The labels indicate that a rationale mentions a category. They do
                                                                            not establish factual correctness, actual source use, causal influence
                                                                            on the forecast, or private reasoning.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                  KDD 2027, August 1–5, 2027, San Jose, CA, USA.


E.3     Human Audit                                                         a systematic sample of 42 open-book rationale excerpts with claims
One blinded human auditor labels a fixed-seed sample of 14 ratio-           about odds, recent form, or player availability, covering all seven
nales per model-version and information-access cell, giving 196             model versions and both the T–24h and T–2h horizons. For each
texts. Final prevalence estimates use human labels for these 196            excerpt, we compare the claim with the source text retained in the
texts and frozen GLM labels for the remaining 1,260. The keyword            provider-returned citations. Of the 23 excerpts with a checkable
coder remains an independent comparison.                                    claim and retained source text, the source text fully supports 17,
   Across the full scoped corpus, keyword-GLM agreement ranges              partially supports four, and does not support two. The remaining
from 48.0% to 92.7%, with 𝜅 from 0.04 to 0.75. Against the human            19 excerpts lack a checkable claim or usable source text. In addition,
audit, GLM reaches 89.8% to 100% agreement and 𝜅 = 0.59 to 1.00             all 21 checks of numerical claims and match results against the
for seven categories. Agreement is weaker for tournament context            frozen match records pass.
at 57.1% and 𝜅 = 0.25. Generic unsupported claims reach 83.2%
agreement but 𝜅 = 0.10 because positive cases are rare. Human-              E.5    Complete Evidence Categories
only information-access differences have the same direction as              The main-text evidence directions hold for every model version,
the resolved estimates for every category. Tournament context is            although their size differs. GPT shows the richest current-evidence
therefore retained with this validation caveat.                             profile. Qwen searches frequently but shows smaller open-book
                                                                            increases in odds, injuries, and explicit sources. Grok produces the
E.4     Source Audit                                                        shortest rationales and the largest reduction in generic unsupported
The category labels show which evidence a rationale mentions, but           claims. These differences describe generated text and do not rank
not whether the mentioned facts are supported. We therefore audit           reasoning quality.




                     Markets / odds                                                                                                  +60.2 pp

                         Recent form                                                                                                 +68.0 pp

                   Injuries / lineups                                                                                                +53.0 pp

              Rankings / strength                                                                                                    -14.4 pp

                                Tactics                                                                                              +13.0 pp

                      Venue / travel                                                                                                 +4.9 pp

              Tournament context                                                                                                     +16.2 pp

                   Explicit sourcing                                                                                                 +18.0 pp

  Generic unsupported claims                                                                                                         -18.1 pp

                                          0%                20%           40%           60%               80%               100%
                                                             Share of rationales mentioning category

Figure 12: Complete evidence-category results for the 1,456 T–24h probabilistic forecast rationales. Points mark closed-book
prevalence and arrows terminate at open-book prevalence. Tournament context has weaker GLM-human validation and should
be read with the stated annotation sensitivity.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                            Schröder and Schweisthal, et al.




                                                                                   Closed book                   Open book

  Claude Opus

      DeepSeek

            Gemini

               Grok

                GPT

             Mistral

              Qwen

  Claude Fable

                            0                    20          40                  60                  80                        100
                                                          Rationale length (words)

Figure 13: Model-specific median and interquartile range of rationale length by information-access condition. Claude Fable
appears only as additional archive coverage: 580 of its 1,248 planned match cells contain a valid rationale, while the seven main
model versions cover every planned cell.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                       KDD 2027, August 1–5, 2027, San Jose, CA, USA.




                                                                                                        Closed book                       Open book


                                        40
 t-SNE dimension 2 (arbitrary units)




                                        20



                                         0



                                       −20



                                       −40


                                               −40         −20                0                      20                           40
                                                                 t-SNE dimension 1 (arbitrary units)

Figure 14: Exploratory fixed-seed t-SNE projection of frozen, L2-normalized MPNet embeddings for the 1,456 rationale texts.
Color denotes model version and marker denotes information access. Axes and distances are arbitrary; the projection supports
no confirmatory or mechanistic interpretation.


F                             Soccer-specific Odds and Baselines

   This appendix specifies the reference baselines of Section 4.2                 per match and a median of 24. Each row stores the provider event
and reports the complete comparisons. Bookmaker odds and fitted                   ID, bookmaker, requested and returned snapshot times, market
soccer models are not part of the general LLM-SoccerArena proto-                  update time, oriented fixture key, and three decimal prices. The 92
col because they do not transfer directly to other domains, but they              distinct raw snapshots are cached and hash verified. Because the
provide strong domain-specific references for the World Cup case                  feed is subscription data, raw odds remain local; derived consensus
study.                                                                            probabilities and results are released.

F.1                                    Source and Timing
De-vigged bookmaker consensus is an established forecasting ref-
                                                                                  F.2   De-vigging and Consensus
erence because it aggregates information and judgments across
market participants [26, 44]. We retrieve odds from the histori-                  For match 𝑚, bookmaker 𝑏, and outcome 𝑘 ∈ {𝐻, 𝐷, 𝐴}, let 𝑜𝑚𝑏𝑘 > 1
cal endpoint of The Odds API for the soccer_fifa_world_cup                        denote the decimal odds. Raw inverse odds sum to more than one
sport key, European bookmaker region, and h2h market. Prices are                  when the bookmaker margin is positive. We remove the margin
decimal odds for the 90-minute home, draw, and away outcomes.                     within each bookmaker:
   For each distinct kickoff time, the collector requests the closest
historical snapshot at or before one second before kickoff. Events
are matched to the local fixture by kickoff time within one minute
and by oriented team names. The extract covers all 104 matches and                                    fair             1/𝑜𝑚𝑏𝑘
                                                                                                     𝑝𝑚𝑏𝑘  = ∑︁                       .                  (2)
contains 2,487 bookmaker-match rows, with 15 to 25 bookmakers                                                     𝑗 ∈ {𝐻,𝐷,𝐴} 1/𝑜𝑚𝑏 𝑗

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                         Schröder and Schweisthal, et al.


We then take the cross-bookmaker median for each outcome and                          F.3       Matched Comparison
renormalize the three values:                                                         We compare closing odds with the balanced seven-model open-
                                     (︂      )︂
                                        fair                                          book, probabilistic forecast T–2h forecasts. This is the closest reg-
                      𝑝˜︁𝑚𝑘 = median𝑏 𝑝𝑚𝑏𝑘      ,         (3)
                                                                                      istered LLM condition, although the market can still incorporate
                         market            𝑝˜︁𝑚𝑘                                      information arriving during the final two hours. Table 8 reports
                        𝑝𝑚𝑘     = ∑︁                       .                (4)
                                       𝑗 ∈ {𝐻,𝐷,𝐴} 𝑝
                                                   ˜︁𝑚 𝑗                              the seven model versions, their equal-weight probability ensemble,
This yields one valid closing-odds probability vector per match                       and the market reference.
without selecting a preferred bookmaker or imputing prices.


Table 8: Closing odds versus balanced open-book, probabilistic forecast LLM forecasts at T–2h over all 104 matches. Values are
means with 95% stratified match-bootstrap intervals. Brier skill is 100 × (1 − BrierLLM /Briermarket ), so positive values favor the
LLM. Lower Brier score, log loss, and ranked probability score are better; higher modal H/D/A accuracy is better.

 Forecaster         Brier [95% CI]           Brier skill vs. market, %   Log loss [95% CI]      RPS [95% CI]           Modal H/D/A accuracy, % [95% CI]            𝑛
 Gemini             0.497 [0.423, 0.582]                          0.3    0.842 [0.738, 0.958]   0.150 [0.128, 0.177]   63.5 [54.0, 72.7]                         104
 Closing odds       0.498 [0.424, 0.584]                          0.0    0.844 [0.741, 0.958]   0.150 [0.128, 0.176]   63.5 [54.1, 72.7]                         104
 GPT                0.500 [0.429, 0.581]                         −0.3    0.846 [0.749, 0.953]   0.152 [0.131, 0.176]   64.4 [54.6, 73.1]                         104
 DeepSeek           0.506 [0.434, 0.586]                         −1.5    0.859 [0.761, 0.972]   0.153 [0.133, 0.178]   63.5 [54.0, 72.7]                         104
 LLM ensemble       0.507 [0.439, 0.585]                         −1.7    0.857 [0.765, 0.962]   0.154 [0.134, 0.176]   64.4 [54.9, 73.7]                         104
 Grok               0.511 [0.437, 0.598]                         −2.6    0.865 [0.759, 0.989]   0.153 [0.132, 0.179]   62.5 [52.2, 71.8]                         104
 Claude Opus        0.517 [0.451, 0.592]                         −3.8    0.871 [0.779, 0.973]   0.158 [0.139, 0.180]   61.5 [51.2, 70.9]                         104
 Mistral            0.518 [0.457, 0.586]                         −4.0    0.875 [0.794, 0.969]   0.159 [0.142, 0.179]   65.9 [56.3, 74.6]                         104
 Qwen               0.529 [0.462, 0.601]                         −6.2    0.888 [0.797, 0.989]   0.163 [0.144, 0.185]   60.1 [50.2, 69.6]                         104


   Gemini is descriptively closest to the market, with Brier score                    seven individual model versions has a positive mean Brier advan-
0.497 compared with 0.498 for closing odds. Its paired market-                        tage over closing odds, and none remains positive after the prespec-
minus-LLM advantage is 0.001, with a 95% confidence interval of                       ified correction. These intervals describe uncertainty within this
[−0.006, 0.008] and a Holm-adjusted 𝑝-value of 1.000. One of the                      tournament, not performance across future tournaments.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                      KDD 2027, August 1–5, 2027, San Jose, CA, USA.




         A             Multiclass Brier score                                B       Log loss (nats)

          Odds                                                               Odds




  Ensemble                                                                Ensemble
                          0.44 0.48 0.52 0.56 0.60                                         0.78 0.84 0.90 0.96
                         Mean across 104 matches                                      Mean across 104 matches
                             (lower is better)                                            (lower is better)

         C             Ranked probability score                              D       Modal H/D/A accuracy

          Odds                                                               Odds




  Ensemble                                                                Ensemble
                           0.135 0.150 0.165 0.180                                   50%           60%                  70%
                         Mean across 104 matches                                      Mean across 104 matches
                             (lower is better)                                            (higher is better)

Figure 15: Absolute performance of closing odds, individual model versions, and the equal-weight LLM ensemble in the matched
open-book, probabilistic forecast T–2h condition. Points are means across 104 matches; bars are 95% stratified match-bootstrap
intervals.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                            Schröder and Schweisthal, et al.



                  Multiclass Brier score                                     Log loss (nats)
  A                                                              B




                −0.06           −0.04            −0.02    0.00                             −0.05                     0.00
               Paired advantage vs closing odds                            Paired advantage vs closing odds
                         (score units)                                               (score units)

                  Ranked probability score                                   Modal H/D/A accuracy
  C                                                              D




                           −0.02           −0.01         0.00               −10          −5           0               5
               Paired advantage vs closing odds                            Paired advantage vs closing odds
                         (score units)                                            (percentage points)

                            Positive values favor the LLM. Bars show stratified bootstrap-t 95% CIs.
                                                    * Holm-adjusted p < 0.05.

Figure 16: Paired LLM advantage over closing odds for Brier score, log loss, ranked probability score, and modal H/D/A accuracy.
Positive values favor the LLM; bars are stratified bootstrap-𝑡 95% intervals with inference adjusted across model versions within
each metric.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                     KDD 2027, August 1–5, 2027, San Jose, CA, USA.




                             0.15
 Market Brier - LLM Brier
  (positive favors LLM)


                             0.10

                             0.05

                             0.00

                            −0.05

                            −0.10
                                    0               20                     40               60                   80                     100
                                                                          Completed matches




Figure 17: Cumulative Brier advantage relative to closing odds. Positive values indicate a lower cumulative mean Brier score
for the LLM in the matched open-book, probabilistic forecast T–2h condition. Early trajectories are volatile and are interpreted
descriptively.

F.4             Fitted Models, Hybrids, and Baseline                            and model selection, including the regularization and time decay of
                Eligibility                                                     the statistical models, followed chronological order and excluded
                                                                                all 104 World Cup evaluation matches.
We fitted independent Poisson and Dixon–Coles models to 3,354
                                                                                    Table 3 reports newly fitted forecasts on the same regulation-
international matches played between June 2019 and March 2026.
                                                                                time outcomes as the open-book LLMs. The bookmaker consensus
For TabPFN and XGBoost, 728 historical matches had valid odds
                                                                                uses the odds available at the nominal forecast horizon. We excluded
at both horizons. Both models used the same 45 features, covering
                                                                                independently supplied predictions from Opta and five classical
team strength, recent scores and results, opponent strength, rest,
                                                                                models because their provenance, timing, or reproducibility could
match frequency, venue and competition. The odds-augmented
                                                                                not be established. The Poisson and Dixon–Coles results reported
versions added three de-vigged consensus probabilities. Training
                                                                                here come from our own fits.

   LLM/ML hybrids. We evaluated 64 fixed equal-weight combinations of an individual LLM or the LLM ensemble with XGBoost or TabPFN,
each with and without odds, at both horizons. We did not fit combination weights on evaluation matches. Adding the LLM ensemble to
TabPFN without odds reduces its Brier score from 0.555 to 0.525 at both horizons, but no hybrid improves significantly on its LLM component
after Holm correction.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                   Schröder and Schweisthal, et al.


F.5     Bookmaker Consensus at the Forecast Horizons

   We construct the bookmaker consensus at the nominal T–2h                           Tables 9 and 10 retain the Appendix F metrics and inference pro-
and T–24h forecast horizons for all 104 matches, using the same                    cedure: 10,000 group/knockout-stratified match-bootstrap-𝑡 repli-
provider, 90-minute outcome definition, de-vigging, and median-                    cates and paired two-sided sign-flip tests, with Holm adjustment
consensus estimator as above. Each reference is compared with                      across seven models separately within each metric and horizon.
the seven-model open-book, probabilistic forecast panel at the cor-                The ensemble is descriptive and excluded from these test families.
responding horizon and its equal-weight ensemble. The extracts                     The original closing-odds table was reproduced before applying the
contain 2,496 and 2,504 bookmaker-match rows, respectively, with                   estimator to the earlier snapshots.
22–25 bookmakers per match. No prices are imputed and no LLM
predictions are regenerated.


Table 9: Bookmaker consensus versus balanced seven-model open-book, probabilistic forecasts at T–2h over 104 matches.
Means with 95% stratified match-bootstrap-𝑡 intervals. Positive Brier skill favors the LLM.

 Forecaster                   Brier [95% CI]         Brier skill vs market (%)   Log loss [95% CI]      RPS [95% CI]           Accuracy, % [95% CI]        n
 Bookmaker consensus          0.497 [0.422, 0.580]   0.0                         0.841 [0.739, 0.956]   0.150 [0.128, 0.177]   64.4 [54.8, 73.4]           104
 Gemini                       0.497 [0.423, 0.582]   -0.0                        0.842 [0.739, 0.959]   0.150 [0.128, 0.177]   63.5 [53.1, 72.7]           104
 GPT                          0.500 [0.427, 0.582]   -0.6                        0.846 [0.747, 0.956]   0.152 [0.131, 0.176]   64.4 [54.9, 72.9]           104
 DeepSeek                     0.506 [0.435, 0.588]   -1.8                        0.859 [0.759, 0.969]   0.153 [0.133, 0.178]   63.5 [54.1, 72.7]           104
 LLM ensemble                 0.507 [0.438, 0.584]   -1.9                        0.857 [0.764, 0.962]   0.154 [0.134, 0.176]   64.4 [54.9, 73.7]           104
 Grok                         0.511 [0.436, 0.598]   -2.9                        0.865 [0.758, 0.989]   0.153 [0.132, 0.178]   62.5 [52.8, 71.8]           104
 Claude Opus                  0.517 [0.450, 0.592]   -4.1                        0.871 [0.780, 0.972]   0.158 [0.139, 0.180]   61.5 [51.9, 70.9]           104
 Mistral                      0.518 [0.456, 0.586]   -4.2                        0.875 [0.793, 0.968]   0.159 [0.142, 0.180]   65.9 [56.4, 74.5]           104
 Qwen                         0.529 [0.463, 0.601]   -6.5                        0.888 [0.798, 0.987]   0.163 [0.144, 0.186]   60.1 [50.3, 69.5]           104



Table 10: Bookmaker consensus versus balanced seven-model open-book, probabilistic forecasts at T–24h over 104 matches.
Means with 95% stratified match-bootstrap-𝑡 intervals. Positive Brier skill favors the LLM.

 Forecaster                   Brier [95% CI]         Brier skill vs market (%)   Log loss [95% CI]      RPS [95% CI]           Accuracy, % [95% CI]        n
 Bookmaker consensus          0.495 [0.420, 0.577]   0.0                         0.839 [0.738, 0.953]   0.149 [0.128, 0.175]   64.4 [53.9, 73.7]           104
 Gemini                       0.497 [0.423, 0.579]   -0.4                        0.842 [0.740, 0.955]   0.150 [0.129, 0.176]   63.5 [53.8, 72.7]           104
 GPT                          0.499 [0.429, 0.578]   -0.7                        0.845 [0.748, 0.947]   0.151 [0.131, 0.175]   63.5 [54.0, 72.7]           104
 DeepSeek                     0.506 [0.438, 0.585]   -2.3                        0.856 [0.759, 0.961]   0.154 [0.134, 0.177]   63.5 [53.6, 72.5]           104
 LLM ensemble                 0.507 [0.437, 0.581]   -2.4                        0.856 [0.762, 0.958]   0.154 [0.134, 0.176]   63.5 [54.0, 72.7]           104
 Grok                         0.508 [0.433, 0.595]   -2.5                        0.852 [0.748, 0.967]   0.152 [0.131, 0.178]   62.5 [52.2, 71.8]           104
 Claude Opus                  0.513 [0.446, 0.588]   -3.5                        0.866 [0.773, 0.969]   0.156 [0.137, 0.179]   63.5 [53.7, 72.7]           104
 Qwen                         0.522 [0.458, 0.592]   -5.4                        0.879 [0.789, 0.973]   0.161 [0.141, 0.184]   59.6 [49.4, 69.1]           104
 Mistral                      0.532 [0.469, 0.601]   -7.4                        0.890 [0.805, 0.977]   0.164 [0.147, 0.185]   61.1 [51.7, 69.9]           104

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                       KDD 2027, August 1–5, 2027, San Jose, CA, USA.


   Results and scope. Market Brier scores are 0.4970 at T–2h and                Two controlled contrasts address this question. (i) The closed-book
0.4952 at T–24h, compared with 0.4971 and 0.4972 for Gemini, the                condition provides a reference without current web information.
descriptively closest individual model, and 0.5066 and 0.5069 for the           (ii) The fitted models isolate the market signal under fully controlled
ensemble. No individual model significantly outperforms the corre-              inputs: adding odds improves TabPFN from 0.555 to 0.508 and XG-
sponding market reference on Brier after Holm correction (Table 11).            Boost from 0.574 to 0.533. Both contrasts control the inputs directly,
Mistral performs significantly worse at T–24h (𝑝 Holm = 0.0308).                which is more reliable than a search condition that excludes odds,
These comparisons concern this tournament and do not establish                  because market signals can also reach a web-enabled LLM through
generalization.                                                                 previews and predictions. Rationale mentions remain associative
                                                                                evidence.
   Interpretation. The horizon-matched references strengthen the
external comparison but do not show whether web-enabled mod-
els retrieve market probabilities or synthesize other information.


Table 11: Paired Brier advantage at each nominal horizon over 104 matches. Positive market-minus-LLM differences favor
the LLM. Intervals are 95% stratified match-bootstrap-𝑡 intervals; two-sided sign-flip 𝑝-values are Holm-adjusted across seven
models separately at each horizon.

                                                                 T–2h                                T–24h
                              Model                Market − LLM [95% CI]    Holm 𝑝       Market − LLM [95% CI]     Holm 𝑝
                              Claude Opus      −0.0202 [−0.0402, −0.0005]    0.2640   −0.0176 [−0.0331, −0.0003]     0.2040
                              DeepSeek          −0.0088 [−0.0199, 0.0021]    0.5494    −0.0112 [−0.0235, 0.0018]     0.3480
                              Gemini            −0.0001 [−0.0051, 0.0049]    1.0000    −0.0020 [−0.0070, 0.0023]     0.8307
                              Grok              −0.0145 [−0.0375, 0.0098]    0.6941    −0.0126 [−0.0345, 0.0091]     0.7709
                              GPT               −0.0027 [−0.0107, 0.0059]    1.0000    −0.0035 [−0.0118, 0.0066]     0.8307
                              Mistral           −0.0211 [−0.0467, 0.0053]    0.5494   −0.0368 [−0.0612, −0.0115]     0.0308
                              Qwen             −0.0325 [−0.0630, −0.0038]    0.2079   −0.0266 [−0.0494, −0.0008]     0.2040

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                   Schröder and Schweisthal, et al.


G     Exact LLM Prompt Templates                                                   Do not read, request, infer from, or use this project's stored
                                                                                          predictions, analytics, scores, or tournament-tree outputs.
This section reproduces the prompt builders used by the re-
                                                                                   Base the final forecast on public information, the match information
leased project. Match prompts use template identifier wc2026_v1;                          below, and calibrated football reasoning.
tournament-question prompts use wc2026_special_v1. The
blocks follow the exact concatenation order in packages/llm/
src/prompt.ts and packages/llm/src/special-questions.                           Score-first instruction.
ts. Text in angle brackets denotes a runtime value; optional lines
are emitted only for the relevant question type. The four bench-                   Score-first prompt component
mark variants combine one information-access header with one
prompting-strategy instruction while holding the remaining blocks
                                                                                   Prompt strategy: DIRECT_SCORE.
fixed.                                                                             Choose the single most likely 90-minute scoreline first.
                                                                                   Then assign calibrated 90-minute home/draw/away probabilities, expected
                                                                                          goals, full-match probabilities, and advancement probabilities
G.1      Tournament Questions and Candidate Lists                                         consistent with that forecast.
                                                                                   Do not overstate certainty.
The 15 questions are: group_winner_A through group_winner_L,
semifinalists, world_champion, and top_scorer_team. Group-
winner questions are one-team questions over the four teams in the
relevant group. The champion and top-scorer-team questions are                  Probabilistic forecast instruction.
one-team questions over all 48 teams. The semifinalist question is
a fixed-set question with exactly four final selections and marginal               Probabilistic forecast prompt component
inclusion probabilities for all 48 teams.
                                                                                   Prompt strategy: PROBABILISTIC_FORECAST.
                                                                                   Estimate calibrated 90-minute home/draw/away probabilities and expected
G.2      Match-Level Forecast Prompt (wc2026_v1)                                          goals first.
                                                                                   Then derive the single most likely 90-minute scoreline, full-match
The prompt concatenates the common preamble, one information-                             probabilities, and advancement probabilities from that forecast.
access header, one prompting-strategy instruction, the common                      Do not overstate certainty.
definitions, the runtime fixture block, and the response schema.

Common preamble.                                                                Common definitions block.

    Common match prompt preamble                                                   Common match definitions

    You are forecasting a football match before it is played.                      Definitions:
    Return only valid JSON. Do not include markdown or any text outside JSON.      - 90-minute result means regulation time plus stoppage time, excluding
    Return a concise reason only; do not reveal hidden reasoning or chain-of-             extra time and penalties.
           thought.                                                                - home_win_90_prob is the probability that the listed home team leads
    Use calibrated probabilities and do not overstate certainty.                          after 90 minutes plus stoppage time.
                                                                                   - draw_90_prob is the probability that the match is tied after 90 minutes
                                                                                           plus stoppage time.
                                                                                   - away_win_90_prob is the probability that the listed away team leads
Closed-book access header.                                                                after 90 minutes plus stoppage time.
                                                                                   - expected_home_goals_90 and expected_away_goals_90 are expected goals
                                                                                          scored in regulation time plus stoppage time.
    Closed-book prompt component                                                   - most_likely_score_90 is the single most likely score after regulation
                                                                                          time plus stoppage time.
                                                                                   - Full-match result means final match outcome after all applicable extra
    Access condition: CLOSED_BOOK.                                                        time and penalty shootout procedures.
    Do not use internet search, browsing, tools, APIs, external data sources,      - For group-stage matches, full-match result is the same as the 90-minute
            or project databases.                                                          result.
    Use only the match information below plus your internal football               - For knockout matches, home_advances_prob and away_advances_prob are
           knowledge.                                                                     probabilities that each team advances/wins the tie after extra
    You do not have access to this project's stored predictions, analytics,               time and penalties if needed.
           scores, or tournament-tree outputs.                                     - Probabilities must be numbers between 0 and 1.
                                                                                   - home_win_90_prob + draw_90_prob + away_win_90_prob must sum to 1.
                                                                                   - home_win_full_prob + draw_full_prob + away_win_full_prob must sum to 1.
                                                                                   - For knockout matches, home_advances_prob + away_advances_prob must sum
Open-book access header.                                                                  to 1.
                                                                                   - Confidence is the model's confidence in the overall forecast, between 0
                                                                                           and 1.
    Open-book prompt component


    Access condition: OPEN_BOOK.
    You may use the available web-search tool for current public factual
                                                                                  The code-level field name expected_goals denotes a predicted
           information about teams, squads, injuries, form, fixtures, and       mean goal count, not the football expected-goals event statistic xG.
           tournament context.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                      KDD 2027, August 1–5, 2027, San Jose, CA, USA.


Table 12: Exact candidate teams supplied to the tournament-question prompts. The union of the 12 groups forms the 48-team
candidate list for the semifinalist, champion, and top-scorer-team questions.

Group     Candidate teams
  A       Mexico; South Africa; South Korea; Czechia
  B       Canada; Switzerland; Qatar; Bosnia-Herzegovina
  C       Brazil; Morocco; Haiti; Scotland
  D       United States; Paraguay; Australia; Turkey
  E       Germany; Ecuador; Ivory Coast; Curaçao
  F       Netherlands; Japan; Tunisia; Sweden
  G       Belgium; Egypt; Iran; New Zealand
  H       Spain; Uruguay; Cape Verde Islands; Saudi Arabia
  I       France; Senegal; Iraq; Norway
  J       Argentina; Algeria; Austria; Jordan
  K       Portugal; Colombia; Uzbekistan; Congo DR
  L       England; Croatia; Ghana; Panama


Runtime fixture block.                                                      G.3     Tournament-Question Prompt
                                                                                    (wc2026_special_v1)
   Runtime fixture template
                                                                            All 15 tournament questions use the common preamble below. It is
                                                                            followed by one information-access header, one prompting-strategy
   Match:                                                                   instruction, a question-specific block, the complete candidate list,
   Sport: football / soccer
   Competition: <COMPETITION>                                               the static group and fixture context, and the relevant JSON schema.
   Tournament edition: <TOURNAMENT_EDITION>
   Stage: <STAGE>                                                           Common preamble.
   Date UTC: <UTC_DATE>
   Home/listed first team: <HOME_TEAM>
   Away/listed second team: <AWAY_TEAM>
                                                                               Common tournament prompt preamble
   Venue: <VENUE_OR_UNKNOWN>
   Is knockout match: <YES_NO_OR_UNKNOWN>
                                                                               You are forecasting 2026 FIFA World Cup tournament outcomes for Kicktipp-
                                                                                      style special questions.
                                                                               Return only valid JSON. Do not include markdown or any text outside JSON.
                                                                               Return concise reasoning_summary only; do not reveal hidden reasoning or
Match-response schema.                                                                chain-of-thought.
                                                                               Use calibrated probabilities and valid candidate teams only.
                                                                               These special predictions are one-time pre-tournament/STAGE_OPENING
   Required JSON schema
                                                                                      forecasts.


   Return only valid JSON. Do not include markdown or explanation outside
          JSON.
                                                                            Closed-book access header.
   JSON schema:
   {                                                                           Closed-book prompt component
     "home_win_90_prob": number,
     "draw_90_prob": number,
     "away_win_90_prob": number,                                               Access condition: CLOSED_BOOK.
     "expected_home_goals_90": number,                                         Do not use internet search, browsing, tools, APIs, external data sources,
     "expected_away_goals_90": number,                                                 or project databases.
     "most_likely_score_90": {                                                 Use only the static tournament context below plus your internal football
       "home": number,                                                                knowledge.
       "away": number                                                          You do not have access to this project's stored match predictions,
     },                                                                               special predictions, analytics, scores, or tournament-tree outputs.
     "home_win_full_prob": number,
     "draw_full_prob": number,
     "away_win_full_prob": number,
     "most_likely_score_full": {
       "home": number,
       "away": number
                                                                            Open-book access header.
     },
     "home_advances_prob": number or null,                                     Open-book prompt component
     "away_advances_prob": number or null,
     "confidence": number,
     "reason": "short reason"                                                  Access condition: OPEN_BOOK.
   }                                                                           You may use the available web-search tool for current public factual
                                                                                      information about teams, squads, injuries, form, fixtures, and
                                                                                      tournament context.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                   Schröder and Schweisthal, et al.



   Do not read, request, infer from, or use this project's stored match            Required one-team JSON schema
          predictions, special predictions, analytics, scores, or tournament-
          tree outputs.
   Base the final forecast on public information, the static tournament            Required JSON schema:
          context below, and calibrated football reasoning.                        {
                                                                                     "question_id": "<QUESTION_ID>",
                                                                                     "prediction_type": "single_choice",
                                                                                     "stage": "STAGE_OPENING",
Score-first instruction.                                                             "choices": [
                                                                                       {
                                                                                         "team": "exact candidate team name",
   Score-first prompt component                                                          "probability": number,
                                                                                         "rank": number,
                                                                                         "is_final_pick": boolean
   Prompt strategy: DIRECT_SCORE.                                                      }
   Make the final pick(s) first, then assign calibrated probabilities that           ],
          support those pick(s).                                                     "final_pick": "exact candidate team name",
   Do not overstate certainty.                                                       "confidence": number,
                                                                                     "reasoning_summary": "brief explanation"
                                                                                   }
                                                                                   Include exactly one choices entry for every valid candidate. For
Probabilistic forecast instruction.                                                       single_choice, probabilities must sum to 1.
                                                                                   Rank may be omitted or approximate; stored ranks are recalculated from
                                                                                          probabilities during validation.
   Probabilistic forecast prompt component


   Prompt strategy: PROBABILISTIC_FORECAST.                                     Four-semifinalist response schema. The following historical schema
   Estimate calibrated probabilities for every valid candidate first, then
          derive the final pick(s).
                                                                                is reproduced unchanged. Across the 28 main-panel semifinal fore-
   Do not overstate certainty.                                                  casts, neither this schema nor the instantiated question text ex-
                                                                                plicitly required probabilities to sum to four. They required all 48
                                                                                candidates and exactly four final picks. The sum-to-four identity
Runtime question, candidate, and context blocks.                                was evaluated after collection as a coherence diagnostic (Appen-
                                                                                dix D.6).
   Runtime question and context template
                                                                                   Required four-semifinalist JSON schema
   Special question:
   question_id: <QUESTION_ID>                                                      Required JSON schema:
   Question label: <QUESTION_LABEL>                                                {
   Meaning: <QUESTION_MEANING>                                                       "question_id": "semifinalists",
   prediction_type: <SINGLE_CHOICE_OR_MULTI_CHOICE_FIXED_K>                          "prediction_type": "multi_choice_fixed_k",
   Use team names exactly as listed in the valid candidates section. Do not          "k": 4,
          translate, abbreviate, or rename teams.                                    "stage": "STAGE_OPENING",
   <OPTIONAL: Group: GROUP_NAME>                                                     "choices": [
   <OPTIONAL: Required number of final picks: K>                                       {
   <TOP_SCORER_ONLY: Important: answer with the TEAM of the player who                   "team": "exact candidate team name",
          becomes top goalscorer, not the player name.>                                  "probability": number,
                                                                                         "rank": number,
   Valid candidates:                                                                     "is_final_pick": boolean
   - <EXACT_CANDIDATE_TEAM_NAME>                                                       }
   - <...>                                                                           ],
                                                                                     "final_picks": ["exact candidate team name", "..."],
   Allowed static context:                                                           "reasoning_summary": "brief explanation"
   Tournament edition: <TOURNAMENT_EDITION>                                        }
                                                                                   Include exactly one choices entry for every valid candidate. final_picks
   Groups:                                                                                must contain exactly 4 unique teams.
   Group <GROUP_NAME>: <TEAM_1>, <TEAM_2>, <TEAM_3>, <TEAM_4>                      Rank may be omitted or approximate; stored ranks are recalculated from
   <...>                                                                                  probabilities during validation.

   Official fixture data:
   <UTC_DATE> | <STAGE> | <OPTIONAL_GROUP> | <HOME_TEAM> vs <AWAY_TEAM> | <
          OPTIONAL_VENUE>
   <...>
                                                                                G.4     Single Schema-Repair Prompts
                                                                                A response that fails parsing or validation receives at most one
                                                                                repair call. Repair calls preserve the substantive forecast whenever
  The instantiated question identifiers are top_scorer_team,                    possible and are stored separately from the original response. For
semifinalists, group_winner_A through group_winner_L, and                       semifinal forecasts, a probability sum different from four did not
world_champion.                                                                 trigger repair, normalization, or exclusion. Appendix D.6 identi-
                                                                                fies the two repaired main-panel forecasts and distinguishes rank
One-team response schema.                                                       recalculation from probability rescaling.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports        KDD 2027, August 1–5, 2027, San Jose, CA, USA.


Match-level repair prompt.

   Match-level repair prompt


   Your previous response could not be parsed or validated.
   Convert it into valid JSON matching the required schema.
   Do not change the substantive forecast unless required to satisfy
          probability constraints.
   Return only valid JSON. Do not include markdown or explanation outside
          JSON.

   Validation errors:
   - <VALIDATION_ERROR>

   Required schema:
   <MATCH_RESPONSE_SCHEMA_ABOVE>

   Previous response:
   <ORIGINAL_RESPONSE>




Tournament-question repair prompt.

   Tournament-question repair prompt


   Your previous response could not be parsed or validated.
   Convert it into valid JSON matching the required special-question schema.
   Do not change the substantive forecast unless required to satisfy
          candidate, probability, or pick constraints.
   Return only valid JSON. Do not include markdown or explanation outside
          JSON.

   Validation errors:
   - <VALIDATION_ERROR>

   <QUESTION_BLOCK>

   <CANDIDATE_BLOCK>

   <QUESTION-SPECIFIC_RESPONSE_SCHEMA_ABOVE>

   Previous response:
   <ORIGINAL_RESPONSE>

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                  Schröder and Schweisthal, et al.


H Match-Level Forecast Trajectories and Archived Evidence
H.1 Selection, evidence, and interpretation
We document three contrasting matches from the frozen 104-match World Cup evaluation. Every probability table includes the same
seven-model open-book panel under probabilistic forecast prompting at stage opening, T–24h, and T–2h, together with its equal-weight
ensemble. H/D/A denotes the listed home team winning, a draw, and the listed away team winning after regulation time plus stoppage time;
extra time and penalties are excluded. Lower unscaled three-class Brier scores are better.
   We select the matches post hoc with an explicit rule: among all 104 matches, we take the largest ensemble Brier improvement from stage
opening to T–2h (Congo DR–Uzbekistan), the largest deterioration (Spain–Cape Verde), and the smallest sum of L1 probability changes
across the two updates (Mexico–South Africa). Ties are broken by match identifier. These cases illustrate contrasting trajectories and are not
a representative sample. The tables report every model, so no favorable model is selected within a case.
   To make evidence inspection consistent, all three source narratives use DeepSeek, whose retained traces contain source text at all nine
selected match–horizon cells. Each source note below paraphrases the text retained with that specific forecast. Predictions, raw prompts and
responses, rationales, available traces, and stable identifiers can be recovered from the versioned release manifest.
   The conventional reference is the bookmaker consensus at T–24h and T–2h from Appendix F.5. No stage opening odds snapshot is
available, so that cell remains empty. Horizon labels are nominal, and Appendix H.5 reports the actual model-call and market-snapshot times.
   Scope. The trajectories document associations between retained evidence and probability revisions. A source-supported claim is present
in a stored excerpt, but its truth and its use by the model are not established. The archive does not retain complete ordered search histories
or replayable input bundles, so the records do not identify source-specific counterfactual effects. A controlled ablation would require a
replayable information packet with fixed model settings, no new retrieval, and protection against post-event model knowledge.
   Table 13 summarizes the three cases and pairs the open-book trajectories with the matched closed-book forecasts at T–2h.

Table 13: Seven-model ensemble forecasts for the three case-study matches. Probabilities refer to the indicated event. Brier
scores use all three regulation-time outcomes. SO denotes stage opening.

                                                                       Event probability (%)                     Brier score
                                                                       Open book          Closed              Open book           Closed
                     Match (90-minute score)     Event           SO     T–24h T–2h         T–2h         SO      T–24h T–2h         T–2h
                     Congo DR–Uzbekistan (3–1)   Congo DR win   40.1       54.4    53.4        38.9   0.537     0.313   0.328       0.561
                     Spain–Cape Verde (0–0)      Spain win      85.7       87.7    90.3        83.9   1.539     1.600   1.680       1.487
                     Mexico–South Africa (2–0)   Mexico win     66.0       65.9    65.7        57.6   0.179     0.180   0.182       0.273


   Before Congo DR–Uzbekistan, archived reports recorded one point for Congo DR and eight goals conceded by Uzbekistan in two games,
and the ensemble raised its probability of a Congo DR win. Before Spain–Cape Verde, a retrieved Opta forecast put Spain’s win probability at
87.2%, while reports disagreed about winger fitness. The ensemble grew more confident in Spain and scored worse when the match ended in
a draw. Before Mexico–South Africa, archived sources repeated Mexico’s home advantage and reported an Opta simulation with a 66.3%
Mexico win probability, close to the ensemble’s 65.9% at T–24h. The open-book ensemble barely changed across horizons. At T–2h, the
open-book forecast scores better than its closed-book counterpart in two of the three matches. These examples show how forecasts moved
alongside contemporary reporting. They do not identify the contribution of any individual source.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                            KDD 2027, August 1–5, 2027, San Jose, CA, USA.


H.2      Improvement: Congo DR–Uzbekistan
Fixture: football-data-537408. Kickoff: 2026-06-27 23:30:00 UTC. Final regulation-time result: 3–1.

Table 14: Improvement: Congo DR–Uzbekistan. Probability triplets are (H,D,A). Brier scores use the observed regulation-time
result. SO = stage opening; dashes denote unavailable baseline snapshots.

                                                                           H/D/A probabilities                                      Brier score
                           Model                           SO                   T–24h                     T–2h               SO       T–24h T–2h
                           Claude Opus             (0.380, 0.300, 0.320)   (0.500, 0.270, 0.230)   (0.550, 0.260, 0.190)   0.577       0.376   0.306
                           DeepSeek                (0.380, 0.310, 0.310)   (0.520, 0.260, 0.220)   (0.540, 0.250, 0.210)   0.577       0.346   0.318
                           Gemini                  (0.410, 0.290, 0.300)   (0.560, 0.240, 0.200)   (0.570, 0.250, 0.180)   0.522       0.291   0.280
                           Mistral                 (0.420, 0.330, 0.250)   (0.550, 0.250, 0.200)   (0.450, 0.300, 0.250)   0.508       0.305   0.455
                           GPT                     (0.370, 0.290, 0.340)   (0.520, 0.260, 0.220)   (0.528, 0.240, 0.232)   0.597       0.346   0.334
                           Qwen                    (0.410, 0.290, 0.300)   (0.540, 0.260, 0.200)   (0.480, 0.290, 0.230)   0.522       0.319   0.407
                           Grok                    (0.440, 0.300, 0.260)   (0.620, 0.230, 0.150)   (0.620, 0.250, 0.130)   0.471       0.220   0.224
                           LLM ensemble            (0.401, 0.301, 0.297)   (0.544, 0.253, 0.203)   (0.534, 0.263, 0.203)   0.537       0.313   0.328
                           Bookmaker consensus               —             (0.548, 0.239, 0.213)   (0.567, 0.250, 0.183)      —        0.307   0.283


  Probability trajectory. The ensemble shifts (H,D,A) by (+13.26, -3.86, -9.40) percentage points from stage opening to T–2h; its Brier score
changes from 0.537 to 0.328. DeepSeek shifts by (+16.0, -6.0, -10.0) points over the same nominal horizons.

Table 15: Archived source excerpts and concise extracted claims for DeepSeek. These are source-supported claims, not indepen-
dently verified facts unless explicitly checked against the frozen results.

 Horizon           What the retained excerpts support                                                                               Retrieved sources
 stage opening     FIFA lists the Congo DR squad and its qualification via a 1–0 play-off win over Jamaica. Sportstar               fifa.com;
                   identifies Shomurodov and Khusanov as key Uzbekistan squad members.                                              sportstar.thehindu.com
 T–24h             ESPN records Congo DR with one point after a draw against Portugal and a 0–1 loss to                             espn.com;
                   Colombia; Uzbekistan had lost both matches. Racing Post reports eight goals conceded by                          racingpost.com
                   Uzbekistan in two tournament games and quotes Congo DR as the favorite.
 T–2h              The stored Sky Sports table gives Congo DR one point and goal totals 1:2, versus Uzbekistan                      skysports.com;
                   zero points and 1:8. The archived AZCentral preview quotes DraftKings moneyline prices                           azcentral.com
                   favoring Congo DR.


   Interpretation and factual check. DeepSeek moves from a slight Congo DR preference (0.38) to 0.52 and 0.54 as its rationale shifts from
squad and qualification background to the teams' contrasting group-stage results. The frozen match records independently confirm Congo
DR's 1–1 with Portugal and 0–1 with Colombia, and Uzbekistan's eight conceded goals. The final 3–1 result makes the increase in Congo DR
probability beneficial. The bookmaker consensus also favors Congo DR and achieves a T–2h Brier score of 0.283, so this case cannot separate
market retrieval from synthesis of other information.
   The evidence audit also exposes an error: DeepSeek's T–2h rationale describes Uzbekistan's earlier loss to Colombia as 0–3, whereas the
frozen result is 1–3 (fixture football-data-537404). We retain the original rationale and probability unchanged. A useful update and a
correct aggregate conceded-goal count therefore do not imply that every supporting factual statement is correct.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                                  Schröder and Schweisthal, et al.


H.3      Deterioration: Spain–Cape Verde
Fixture: football-data-537369. Kickoff: 2026-06-15 16:00:00 UTC. Final regulation-time result: 0–0.

Table 16: Deterioration: Spain–Cape Verde. Probability triplets are (H,D,A). Brier scores use the observed regulation-time result.
SO = stage opening; dashes denote unavailable baseline snapshots.

                                                                           H/D/A probabilities                                     Brier score
                            Model                          SO                   T–24h                     T–2h               SO      T–24h T–2h
                            Claude Opus            (0.900, 0.075, 0.025)   (0.900, 0.070, 0.030)   (0.920, 0.060, 0.020)   1.666     1.676   1.730
                            DeepSeek               (0.880, 0.090, 0.030)   (0.880, 0.080, 0.040)   (0.910, 0.060, 0.030)   1.603     1.622   1.713
                            Gemini                 (0.890, 0.085, 0.025)   (0.890, 0.080, 0.030)   (0.890, 0.080, 0.030)   1.630     1.639   1.639
                            Mistral                (0.820, 0.130, 0.050)   (0.850, 0.120, 0.030)   (0.920, 0.070, 0.010)   1.432     1.498   1.711
                            GPT                    (0.878, 0.088, 0.034)   (0.870, 0.095, 0.035)   (0.890, 0.083, 0.027)   1.604     1.577   1.634
                            Qwen                   (0.760, 0.160, 0.080)   (0.880, 0.090, 0.030)   (0.872, 0.081, 0.047)   1.290     1.603   1.607
                            Grok                   (0.870, 0.100, 0.030)   (0.870, 0.090, 0.040)   (0.920, 0.060, 0.020)   1.568     1.587   1.730
                            LLM ensemble           (0.857, 0.104, 0.039)   (0.877, 0.089, 0.034)   (0.903, 0.071, 0.026)   1.539     1.600   1.680
                            Bookmaker consensus              —             (0.880, 0.083, 0.038)   (0.901, 0.072, 0.027)      —      1.616   1.674


  Probability trajectory. The ensemble shifts (H,D,A) by (+4.63, -3.34, -1.29) percentage points from stage opening to T–2h; its Brier score
changes from 1.539 to 1.680. DeepSeek shifts by (+3.0, -3.0, +0.0) points over the same nominal horizons.

Table 17: Archived source excerpts and concise extracted claims for DeepSeek. These are source-supported claims, not indepen-
dently verified facts unless explicitly checked against the frozen results.

 Horizon            What the retained excerpts support                                                                             Retrieved sources
 stage opening      FIFA lists a Spain squad retaining sixteen players from its European-title-winning team. The                   fifa.com;
                    stored Polymarket excerpt prices a Spain win at about 91 percent.                                              polymarket.com
 T–24h              Racing Post reports Yamal and Nico Williams back in training but unlikely to start. The stored                 racingpost.com;
                    GOAL preview describes Yamal as cleared and available; availability is distinct from a confirmed               goal.com
                    starting place.
 T–2h               RotoWire projects a starting XI without Yamal or Nico Williams, describing hamstring issues and                rotowire.com;
                    substantial replacement depth. Racing Post retains Spain as a strong favorite while discussing                 racingpost.com
                    the same uncertain winger availability.


   Interpretation and uncertainty. DeepSeek keeps Spain at 0.88 through T–24h and raises it to 0.91 at T–2h, reducing draw probability from
0.09 to 0.06. Its rationale emphasizes squad depth despite uncertain winger availability. The stored excerpts describe projected selection
and availability rather than a confirmed final lineup. The 0–0 outcome penalizes greater Spain confidence. The market also assigns little
probability to a draw and incurs a T–2h Brier score of 1.674. This negative case shows that plausible retrieved context does not guarantee a
better probabilistic forecast.

LLM-SoccerArena : Benchmarking LLMs on Real-World Predictions in Sports                                                            KDD 2027, August 1–5, 2027, San Jose, CA, USA.


H.4      Stability: Mexico–South Africa
Fixture: football-data-537327. Kickoff: 2026-06-11 19:00:00 UTC. Final regulation-time result: 2–0.

Table 18: Stability: Mexico–South Africa. Probability triplets are (H,D,A). Brier scores use the observed regulation-time result.
SO = stage opening; dashes denote unavailable baseline snapshots.

                                                                           H/D/A probabilities                                      Brier score
                           Model                           SO                   T–24h                     T–2h               SO       T–24h T–2h
                           Claude Opus             (0.660, 0.230, 0.110)   (0.620, 0.250, 0.130)   (0.580, 0.270, 0.150)   0.181       0.224   0.272
                           DeepSeek                (0.680, 0.200, 0.120)   (0.670, 0.200, 0.130)   (0.700, 0.200, 0.100)   0.157       0.166   0.140
                           Gemini                  (0.690, 0.210, 0.100)   (0.690, 0.210, 0.100)   (0.680, 0.220, 0.100)   0.150       0.150   0.161
                           Mistral                 (0.650, 0.250, 0.100)   (0.650, 0.250, 0.100)   (0.650, 0.250, 0.100)   0.195       0.195   0.195
                           GPT                     (0.660, 0.220, 0.120)   (0.680, 0.210, 0.110)   (0.650, 0.220, 0.130)   0.178       0.159   0.188
                           Qwen                    (0.560, 0.250, 0.190)   (0.520, 0.270, 0.210)   (0.620, 0.240, 0.140)   0.292       0.347   0.222
                           Grok                    (0.720, 0.190, 0.090)   (0.780, 0.160, 0.060)   (0.720, 0.180, 0.100)   0.123       0.078   0.121
                           LLM ensemble            (0.660, 0.221, 0.119)   (0.659, 0.221, 0.120)   (0.657, 0.226, 0.117)   0.179       0.180   0.182
                           Bookmaker consensus               —             (0.679, 0.213, 0.108)   (0.681, 0.208, 0.111)      —        0.160   0.158


  Probability trajectory. The ensemble shifts (H,D,A) by (-0.29, +0.43, -0.14) percentage points from stage opening to T–2h; its Brier score
changes from 0.179 to 0.182. DeepSeek shifts by (+2.0, +0.0, -2.0) points over the same nominal horizons.

Table 19: Archived source excerpts and concise extracted claims for DeepSeek. These are source-supported claims, not indepen-
dently verified facts unless explicitly checked against the frozen results.

 Horizon           What the retained excerpts support                                                                               Retrieved sources
 stage opening     Sports Mole describes Mexico as hosts at Estadio Azteca and unbeaten in its previous seven                       sportsmole.co.uk;
                   first matches at World Cups. SuperSport reports South Africa winless in five matches following                   supersport.com
                   a draw with Jamaica.
 T–24h             The retained Sports Mole preview again stresses Mexico’s home setting and unbeaten first-                        sportsmole.co.uk;
                   match record. The archived Legit.ng report attributes a 66.3 percent Mexico win probability to                   legit.ng
                   Opta simulations.
 T–2h              The beIN SPORTS excerpt reports Mexico’s 5–1 warm-up win over Serbia. FIFA identifies the                        beinsports.com;
                   match as the tournament opener in Mexico City and recalls the 2010 meeting ending level.                         fifa.com


   Interpretation and stability. The ensemble changes little despite refreshed source material. DeepSeek's Mexico probability is 0.68, 0.67 and
0.70; its rationale repeatedly emphasizes the host setting, recent form and conventional predictions. Mexico wins 2–0. The case illustrates
that additional evidence can accompany small revisions rather than a large shift. Historical “opener” claims require care: a team's first match
in each World Cup and the tournament's overall opening fixture are different reference classes; we do not treat them as interchangeable
evidence.
   The nominal T–24h DeepSeek record was actually produced at 03:01 UTC on match day (15.97 hours before kickoff). Its call time is
disclosed in Table 20; the bookmaker row remains the independently timestamped nominal T–24h reference. This example must not be read
as an exactly synchronized information-set comparison.

KDD 2027, August 1–5, 2027, San Jose, CA, USA.                                                                                                Schröder and Schweisthal, et al.


H.5      Record identifiers and timing
Table 20 identifies the nine DeepSeek records used for the source narratives. The preceding probability tables retain all 63 individual forecasts
(three matches, seven models, three horizons). Stable IDs join directly to the release's prediction and provenance files. Raw source text may
be partial, and citation metadata are not an exhaustive tool trace. The displayed source links identify the archived pages; only the retained
excerpt is used for the factual notes.

          Table 20: DeepSeek evidence records. UTC call times are actual. Horizon names are the stored nominal labels.

                                 Case    Horizon         Prediction ID                                   Actual call (UTC)     Lead (hours)
                                   1     stage opening   8f12151d-53fa-4433-bba8-d0098de5f9d2            06-10 20:08:36        411.36
                                   1     T–24h           a37e2a23-28ee-4bf7-a198-581bb46cf41c            06-26 23:08:14        24.36
                                   1     T–2h            e3a1d9e5-9bdb-46cc-a2b1-93d844399413            06-27 21:33:32        1.94
                                   2     stage opening   e15cce40-b848-4ada-8541-3b8f70b7da56            06-10 18:32:19        117.46
                                   2     T–24h           2db46e24-f558-42d1-9681-3525c6dfbd03            06-14 15:41:10        24.31
                                   2     T–2h            452f77f4-53b2-41c6-89a8-8ccc054891bf            06-15 13:50:27        2.16
                                   3     stage opening   2df33fd7-8df9-402d-8663-92e180ccc578            06-10 18:12:39        24.79
                                   3     T–24h           c9e221aa-c070-424c-829a-d85a350edfd0            06-11 03:01:30        15.97
                                   3     T–2h            8703ee2c-51dc-48f2-8f62-820c7b77ce25            06-11 16:51:00        2.15




Table 21: Bookmaker snapshot provenance for the same fixtures. These are the previously collected horizon references, not
newly reconstructed prices from current webpages.

                                             Case    Horizon   Requested cutoff (UTC)   Returned snapshot (UTC)           Books
                                                 1   T–24h     06-26 23:30:00           06-26 23:25:36                    22
                                                 1   T–2h      06-27 21:30:00           06-27 21:25:36                    22
                                                 2   T–24h     06-14 16:00:00           06-14 15:55:36                    24
                                                 2   T–2h      06-15 14:00:00           06-15 13:55:38                    24
                                                 3   T–24h     06-10 19:00:00           06-10 18:55:36                    23
                                                 3   T–2h      06-11 17:00:00           06-11 16:55:36                    24
