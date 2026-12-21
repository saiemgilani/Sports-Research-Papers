<!-- source: library/preprints/arXiv/2026/2026 - FIELD A Prospective Cross-Sport Benchmark for Language-Model Forecasting and Information Use - Zhao et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.23783 -->
<!-- authors: Yiran Zhao, Lu Zhou, Ruyi Chen, Chiyu Zhang, Jiati Tang, Xiaogang Xu, Jiafei Wu, Liming Fang, Zhe Liu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# FIELD: A Prospective Cross-Sport Benchmark for Language-Model Forecasting and Information Use

                                         Preprint




                                         FIELD: A P ROSPECTIVE C ROSS -S PORT B ENCHMARK
                                         FOR L ANGUAGE -M ODEL F ORECASTING AND I NFOR -
                                         MATION U SE

                                                              Yiran Zhao1 Lu Zhou1,5,6,∗ Ruyi Chen1 Chiyu Zhang1
                                                                  Jiati Tang7 Xiaogang Xu2,3,4,8,† Jiafei Wu2,3,4,8
                                                                             Liming Fang1 Zhe Liu2,3,4,∗
                                                                       1
                                                                        Nanjing University of Aeronautics and Astronautics
                                                                   2
                                                                      Ningbo Global Innovation Center, Zhejiang University
                                                                      3
                                                                        School of Software Technology, Zhejiang University
arXiv:2612.23783v1 [cs.AI] 15 Dec 2026




                                             4
                                               Innovation and Management Center, School of Software Technology (Ningbo), Zhejiang University
                                                     5
                                                       Collaborative Innovation Center of Novel Software Technology and Industrialization
                                                               6
                                                                 Network and Data Security Key Laboratory of Sichuan Province
                                                            7
                                                              Hong Kong University of Science and Technology, Hong Kong, China
                                                                                          8
                                                                                            OceanMind
                                                                           ∗                            †
                                                                               Corresponding authors.       Project leader.


                                                                                          A BSTRACT

                                                    Forecasting unresolved events requires models to use evolving evidence, express
                                                    uncertainty, and update beliefs, yet how observable information use and belief up-
                                                    dating relate to forecast quality remains unclear. Sports provide a natural testbed
                                                    for studying these relationships, with scheduled events, verifiable outcomes, and
                                                    meaningful intermediate states. We introduce FIELD, a dynamic, prospective
                                                    cross-sport benchmark for early and near-event forecasting of how sporting events
                                                    unfold and end. FIELD freezes forecasts and observable workflow records be-
                                                    fore each event, enabling assessment of both predictive quality and information
                                                    use. We evaluate seven frontier language-model systems on 232 football, bas-
                                                    ketball, and baseball events. Across sports, forecast performance is strongest
                                                    for final Outcome, while richer score distributions and trajectories remain harder.
                                                    We further find that better trajectory forecasts are associated with better outcome
                                                    forecasts; observable workflow does not reliably track forecast quality; and later
                                                    forecasts mostly refine probabilities rather than change the leading prediction. A
                                                    separate STEP study prospectively tests whether these findings can be translated
                                                    into a structured forecasting procedure, with effects varying substantially across
                                                    events. A subsequent prospective cohort provides independent evidence for the
                                                    trajectory–Outcome association and further tests diagnosis-motivated forecasting
                                                    procedures, illustrating FIELD’s role as a continuously usable evaluation and re-
                                                    search framework.


                                         1   I NTRODUCTION

                                         Forecasting real-world future events is emerging as an important application of LLMs and research
                                         agents (Su et al., 2026; Lopez-Lira & Tang, 2026; Metaculus, 2026). Beyond its value for decisions
                                         under uncertainty, forecasting evaluation provides a demanding test of core model capabilities: in-
                                         tegrating incomplete and evolving evidence, expressing uncertainty probabilistically, and revising
                                         judgments as new information arrives. Accordingly, recent work has increasingly studied language-
                                         model forecasting through forecasting agents, dynamic benchmarks, and continuously refreshed
                                         unresolved questions (Halawi et al., 2024; Karger et al., 2025; Zeng et al., 2026; Yang et al., 2026).
                                         Rigorous forecasting evaluation increasingly follows a prospective and probabilistic paradigm: fore-
                                         casts are collected at fixed prediction times to prevent access to future information (Paleka et al.,
                                         2026), and, once events resolve, the submitted probabilities are evaluated with proper scoring


                                                                                                 1
Preprint




             Sports as Natural Testbed                                                                  Structured Forecasts
                  Dynamic. Real-world. Measurable.                                                Flexible predictions for real sports questions.




      Football              Basketball          Baseball
                                                                                                 Outcome             Distribution            Match Trajectory
         Repeated               Public            Evolving                                        Who wins?       What’s the full picture?   How does it unfold?
         future events          resolution        information                                                       Margin + Total               T1 + T2


          Two Complementary Views
              Same question, different perspectives.
                                                                   FIELD
                                                                     Prospective sports
                                                                                                             Benchmark Outputs
                                                                                                        A holistic view of forecasting performance.
                                                                   forecasting with LLMs.                        One score + two profiles.

                             Align or
                             diverge?
                                                                                                                         Forecast                Workflow
                                                                                             Forecast Score          Diagnostic Profile       Diagnostic Profile
      Forecast View                          Workflow View                                  Overall performance
                                              What workflow is                                                      What the forecasts        What the workflow
    What do LLMs predict?                        observable?                                                               reveal                    reveals
     Submitted forecasts                     Observable workflow                                           Diagnostics can inform follow-up analysis




Figure 1: Conceptual overview of FIELD. Sports provide repeated, prospectively observable
events with public outcomes and evolving information. FIELD maps each event into three forecast
facets—Outcome, Distribution, and Match Trajectory—and evaluates the submitted forecast and
observable workflow through complementary Forecast and Workflow views. Only forecast quality
contributes to the Forecast Score; complementary diagnostic profiles support deeper analysis and
future system design.


rules (Gneiting & Raftery, 2007). Yet predictive performance alone shows how well a system fore-
casts, not what characterizes strong forecasting or how information use and belief updating relate
to forecast quality. Similar scores may arise from very different workflows, while well-supported
evidence can still be translated into poor probabilistic judgments. Recent work has therefore begun
to examine forecasting pipelines, information acquisition, evidence grounding, and belief revision
alongside forecast outcomes (Yang et al., 2026; Yuan et al., 2026; Chi et al., 2026).
Yet differences in tasks and resolution criteria complicate such joint evaluation across domains. We
therefore focus on sports as a structured testbed. Sports events are scheduled in advance, recur
at scale, resolve against public records, and retain meaningful uncertainty until resolution. They
also expose richer future structure than a winner label alone, supporting linked forecasts of final
outcome, score distribution, and intermediate game states. Sports forecasting further involves time-
sensitive information gathering and integration; when retrieval and workflow traces are exposed,
these processes can be studied alongside the forecasts they produce. Broad forecasting benchmarks
such as FutureX include sports among many domains (Zeng et al., 2026), while dedicated prospec-
tive sports benchmarks provide fine-grained evaluation within football (Schröder et al., 2026; Wang
et al., 2026). Yet broad coverage and single-sport depth leave a question: which patterns of fore-
casting competence recur across sports? A shared cross-sport protocol allows us to examine these
patterns across different event structures while preserving sport-specific semantics.
We introduce FIELD, a dynamic, prospective cross-sport benchmark for measuring and studying
language-model forecasting (Figure 1). FIELD maps heterogeneous sports onto three linked fore-
cast facets—Outcome (final result), Distribution (final-score uncertainty), and Match Trajectory (in-
termediate game states)—evaluated at H1 = T − 24h and H2 = T − 2h under provider-Native
and shared-Controlled settings (Sec. 3.2). FIELD pairs a Forecast View of predictive quality with a
Workflow View of observable information use (Sec. 3.3). These views allow us to examine whether
stronger forecasts are accompanied by stronger measured workflows, and where they diverge.
We instantiate FIELD on 232 sporting events across football, basketball, and baseball, evaluating
seven frontier language-model systems. The resulting leaderboard summarizes deployed-system
performance on a frozen prospective cohort, while the two-view diagnostics ask which forecasting
patterns extend beyond that single ordering. A subsequent, independently collected cohort allows us
to revisit these patterns on new unresolved events without altering the original benchmark results.
Across sports, forecast performance is strongest for final Outcome, while richer score distributions
and match trajectories remain more challenging. FIELD’s diagnostics reveal three patterns: (1) more
accurate forecast records tend to include more accurate trajectory predictions and, in some settings,


                                                                            2
Preprint




greater attention to intermediate game states; (2) observable workflow and forecast quality show
some local associations but no stable overall correspondence; and (3) as events approach, forecasts
usually refine existing probabilities rather than reverse the leading prediction.
These findings motivate testable hypotheses for forecasting-system design: modeling match trajec-
tories, mapping evidence to probabilities, and revisiting earlier premises when updating forecasts.
We probe them in a separate prospective 68-event STEP study: 20 of 59 fully paired events show
positive mean gains, with at least 4 of 6 models improving. Mixed effects in the remaining fully
paired events leave when and how these interventions help an open empirical question. Our contri-
butions are threefold:
• A dynamic, prospective cross-sport benchmark. To our knowledge, FIELD is the first prospec-
  tive LLM benchmark to unify Outcome, Distribution, and Match Trajectory forecasting across
  sports, with seven systems evaluated on 232 events.
• A two-view paradigm for forecasting evaluation. We introduce complementary Forecast and
  Workflow views to separately assess predictive quality and observable information use, enabling
  joint diagnosis beyond aggregate scores.
• Testable directions for forecasting-system design. FIELD’s diagnostic findings motivate design
  hypotheses, which an exploratory prospective STEP study probes on new events.

2     R ELATED W ORK
2.1   LLM F ORECASTING AND I TS E VALUATION

Forecasting has become an important setting for evaluating language-model judgment under uncer-
tainty. Modern systems do more than emit a final label: they retrieve time-bounded information,
combine heterogeneous evidence, express uncertainty probabilistically, and may revise beliefs as
new evidence arrives (Halawi et al., 2024; Ye et al., 2024; Zeng et al., 2026; Yang et al., 2026;
Yuan et al., 2026). Correspondingly, forecasting benchmarks span several temporal protocols, from
historical cutoffs and news-based questions (Jin et al., 2021; Zou et al., 2022), to repeatedly re-
freshed unresolved events (Karger et al., 2025; Zeng et al., 2026), continuous evaluation against
incoming information (Dai et al., 2025), and controlled pastcasting within frozen historical informa-
tion environments (Wildman et al., 2025). Evaluation has also expanded beyond final correctness
to proper probabilistic scoring, calibration, consistency, updating, and tighter control of temporal
validity (Gneiting & Raftery, 2007; Paleka et al., 2025; Yuan et al., 2026; Paleka et al., 2026). These
advances make forecasting evaluation increasingly realistic, but aggregate scores still reveal little
about how forecasts are formed.

2.2   S PORTS AS A T ESTBED FOR R EAL -W ORLD F ORECASTING

Sports provide a particularly structured setting for real-world forecasting: events are scheduled in ad-
vance, outcomes resolve objectively, information changes rapidly before the event, and uncertainty
remains meaningful until resolution (Spann & Skiera, 2009; Wunderlich & Memmert, 2020). Recent
studies around the 2026 FIFA World Cup extend beyond winner prediction to compare information
access, prompting and forecast horizons, detailed match and tournament targets, autonomous search,
and market-based baselines (Schröder et al., 2026; Wang et al., 2026; Ding et al., 2026; Shianifar
& Faiud, 2026). SPORTU and SportR further show that heterogeneous sports can share evalua-
tion abstractions while retaining sport-specific semantics, though for multimodal understanding and
reasoning rather than prospective probabilistic forecasting (Xia et al., 2025; 2026). Together, these
efforts leave open a shared cross-sport setting for prospective probabilistic forecasting, making it dif-
ficult to determine which forecasting patterns are sport-specific and which generalize across sports.
FIELD addresses this gap with a common task and scoring framework for Outcome, Distribution,
and Match Trajectory while preserving sport-specific semantics.

2.3   F ORECAST O UTCOMES AND O BSERVABLE F ORECASTING P ROCESSES

A parallel line of work has begun to examine observable forecasting processes. Forecasting agents
have been decomposed into research and judgment stages, observable research traces have been
analyzed, and belief revision has been studied as new information arrives (Yang et al., 2026; Lip-


                                                   3
Preprint




     1     Event registration &                               2 Prospective forecast collection                                  3     Two-view evaluation                        4    Scoring & outputs
           task mapping
                                                                                                                                                                                 Scoring pipeline       R1 only         Resolved truth
                                                             Forecast timeline (per event)                                      Forecast View (R1–R4)
                      From official                                                                                                                                                        Proper Loss
                      schedules                              H1 = T − 24h              H2 = T − 2h        Match Start                  How good are the forecasts?
                                                                                                                                                                                           Brier / WIS

                                                                    H1 forecast + context                                         R1   Quality                                             Reference-relative score
                                                                   (when delivery is verified)
                                                                                                                                                                                           Normalize against frozen reference
                                                                    30-minute window at each horizon                              R2   Calibration & Sharpness
                                                                                                                                  R3   Consistency                                         Hierarchical aggregation
     Football     Basketball           Baseball              Forecast collection (two environments)                                                                                        Targets → facets → horizons / sports / settings
                                                                                                                                  R4   Updating
    Registered event                                                    Native                          Controlled
                                                                                                        Shared harness ·
                                                                                                                                                                                 Benchmark outputs
       Event identity                                                   Provider-native
                                                                                                        Bounded retrieval
                                                                                                                                Workflow View (W1–W4)
                                                                        system                                                                                                             Forecast Score
       Ordered participants
                                                                                                                                       What information use is observable?                 Overall benchmark performance
       Scheduled start (T)
                                                             Archived run / record                                               W1    Needs                                               Forecast Diagnostic Profile
    Shared targets                                                      Archived at prediction time
                                                                                                                                 W2    Retrieval                                           Calibration, consistency, and updating

                    Σ
 Outcome Margin Total        T1:               T2:
                                                                                                                                 W3    Evidence Support
                                                                                                                                       Controlled; sampled semantic evaluation             Workflow Diagnostic Profile
                        First-scoring side Midpoint leader                                                                       W4    Revision Support                                    Observable information use
                                                                                                                                       Controlled; sampled semantic evaluation
                Shared semantics                                         Forecasts               Observable records




Figure 2: FIELD operational pipeline. 1: register future events and map shared cross-sport targets
(§3.1); 2: collect and archive forecasts and observable records under two settings and two pre-event
horizons (§3.2); 3: evaluate Forecast and Workflow views separately (§3.3); 4: normalize forecast
quality against frozen references and aggregate benchmark scores (§3.4).


tay et al., 2026; Yuan et al., 2026). WorldReasoner likewise evaluates forecast outcomes together
with temporally valid evidence and explicit reasoning structure, and identifies the conversion of
grounded evidence into forecast probabilities as an important remaining challenge (Chi et al., 2026).
Methods for factuality and citation grounding further support the evaluation of externally verifi-
able evidence (Min et al., 2023; Gao et al., 2023), while work on reasoning faithfulness cautions
against treating generated rationales as transparent access to latent reasoning (Lanham et al., 2023).
Although recent studies explore forecasting processes, how observable information use relates to
forecast quality remains insufficiently understood. FIELD examines this relationship through sepa-
rate evaluation and joint analysis of the same prospective records.

3        FIELD F RAMEWORK AND M ETHODOLOGY
FIELD turns unresolved sporting events into time-stamped prospective forecasting records through
four stages. First, we register future events and map heterogeneous sports onto a shared forecasting
task (§3.1). Second, we collect forecasts prospectively under fixed temporal and information con-
ditions (§3.2). Third, each archived run is evaluated through separate Forecast and Workflow views
(§3.3). Finally, forecast quality is normalized against frozen historical references and aggregated
into benchmark outputs (§3.4). Figure 2 summarizes this end-to-end pipeline; Appendices A–C
detail execution protocols, truth resolution, and statistical procedures.

3.1        P ROSPECTIVE R EGISTRATION AND C ROSS -S PORT F ORECASTING TASK

FIELD begins by registering unresolved sporting events before forecasting and mapping football,
basketball, and baseball onto a shared five-target task: final Outcome, final-score Margin (score dif-
ference) and Total (combined score), and two intermediate-state targets, T 1 and T 2. These targets
form three connected forecast facets. Outcome is the final categorical result; Distribution rep-
resents final-score uncertainty through Margin (Sa − Sb ) and Total (Sa + Sb ), each submitted as
five predictive quantiles (q.10 , q.25 , q.50 , q.75 , q.90 ); and Match Trajectory captures how the event
unfolds through T 1, the first scoring side, and T 2, the leader/tie state at a sport-specific midpoint—
halftime in football, the end of the second quarter in basketball, and the state after five completed
innings in baseball. Because Distribution elicits predictive quantiles rather than a single point es-
timate, a narrow quantile interval centered near zero Margin directly expresses high confidence in
a tight game, with WIS balancing interval width against penalties when the realized outcome falls
outside the predictive intervals (Appendix C). Football additionally permits a draw for Outcome
and no score for T 1. Each event’s sport, participant ordering, scheduled start time, and side-
a/side-b orientation are fixed before forecasts are collected, providing a common task abstraction
while preserving sport-specific semantics. These three sports constitute the present instantiation of


                                                                                                                            4
Preprint




Table 1: FIELD two-view evaluation framework. Only R1 contributes to the aggregate Forecast
Score; R2–R4 and W1–W4 are diagnostic measurements. Complete forecast-metric and workflow-
diagnostic definitions are provided in Appendices C and D.
View       Dimension      What it asks                              Main measurement
           R1 Forecast    Did the model assign good probabilities Brier/WIS proper losses;
           Quality        to what eventually occurred?            reference-relative score (Appendix C).
Forecast
           R2 Calibration Does stated uncertainty match empirical Top-label ECE; predictive-interval
           & Sharpness outcomes without being unnecessarily coverage and width (§C.8).
                          diffuse?
           R3 Forecast    Is the submitted forecast numerically      Probability/quantile validity; necessary
           Consistency    valid and coherent across related targets? coherence violations (§C.9).
           R4 Forecast    How does the forecast change as the      Forecast movement; H1 → H2
           Updating       event approaches, and does realized loss realized-loss gain (§C.10).
                          improve?
         W1               What information does the model say it Declared information topics;
         Information      needs, and does it pursue it?          topic-pursuit rate (§D.2).
Workflow Needs

           W2             What information does the model search Requested queries/run; opened sources;
           Information    for, access, and receive?              delivered evidence (§D.2).
           Retrieval
           W3 Evidence Are checkable factual claims supported Conditional evidence-support rate
           Support     by prediction-time evidence?           (§D.3).
           W4 Revision    Are stated reasons for changing or        Conditional revision-support rate (§D.3).
           Support        retaining a forecast supported by
                          prediction-time evidence?




FIELD rather than the framework’s fixed scope. Additional sports and newly scheduled cohorts
can be incorporated continuously under the same pre-event freezing protocol whenever events can
be registered prospectively, targets resolve objectively, and shared targets admit clear sport-specific
realizations. Complete category spaces, target definitions, and target-level truth-resolution rules for
the present instantiation are given in Appendix B.



3.2    P ROSPECTIVE F ORECAST C OLLECTION

With the shared cross-sport task defined, FIELD next collects forecasts prospectively at two pre-
event horizons, H1 = T − 24h and H2 = T − 2h, each with a 30-minute execution window. We
evaluate two deployment settings that reflect two common paradigms for using LLMs on complex
tasks. Native treats the provider’s deployed end-to-end system as the forecasting system itself,
including the information-access capabilities exposed by that deployment. Controlled instead uses
each model as the backbone of a shared external agent harness with a common task format, bounded
retrieval interface, and common procedure. Together, these settings evaluate forecasting in provider-
native deployments and under a shared external harness. Detailed retrieval budgets and execution
procedures are given in Appendix A.
The two horizons define a sequential forecasting trajectory for each event. H1 provides the initial
forecast. When delivery of the earlier forecast and carried context is verified, H2 can begin from
the accepted H1 forecast and the context actually carried forward before seeking new information
and submitting an updated five-target forecast. FIELD archives submitted forecasts, observable
information records, and the realized H1 → H2 lineage from the as-run record. The prospective
record for each horizon is fixed when its execution window closes. This preserves the information
boundary while capturing both an earlier and a near-event view of the same unresolved event.


                                                     5
Preprint




3.3   T WO -V IEW F ORECAST AND W ORKFLOW E VALUATION

Once forecasts and their observable records have been archived prospectively, FIELD evaluates
them through two complementary perspectives. The Forecast View evaluates the submitted predic-
tions themselves, while the Workflow View characterizes the observable information-seeking and
evidence-use process surrounding them. Table 1 summarizes the eight evaluation dimensions and
their main measurements.


Forecast View. R1 measures predictive quality with proper scoring rules, so forecasts are rewarded
for assigning probability mass accurately rather than only for selecting the eventual outcome. Out-
come, T 1, and T 2 use normalized Brier loss, which measures the squared discrepancy between the
submitted categorical probabilities and the realized outcome. Margin and Total use finite-quantile
Weighted Interval Score (WIS), which balances the width of the submitted predictive intervals
against penalties when the realized score falls outside them (Brier, 1950; Gneiting & Raftery, 2007;
Bracher et al., 2021). R2 evaluates calibration and sharpness—whether expressed uncertainty agrees
with empirical outcomes and how concentrated that uncertainty is. For categorical forecasts, top-
label expected calibration error (ECE) measures the discrepancy between confidence in the most
probable category and its empirical frequency of being correct; a well-calibrated set of forecasts
assigned roughly 70% confidence, for example, should realize that category at approximately the
same rate. For Margin and Total, predictive-interval coverage measures how often realized scores
fall within the submitted intervals, while interval width characterizes their concentration.
R3 evaluates numerical validity and coherence across related forecast components. Categorical
probabilities must form valid distributions, predictive quantiles must remain ordered, and linked tar-
gets must satisfy necessary compatibility constraints. In particular, the submitted probability that
side a wins should remain compatible with the range implied by the corresponding Margin quan-
tiles. The principal R3 summary reports the rate at which evaluable forecasts violate this necessary
Outcome–Margin coherence condition. R4 evaluates temporal updating on matched H1 –H2 fore-
casts. For target d, ∆Ld = LH1 ,d − LH2 ,d , so positive values indicate lower realized loss at H2 ; the
model-level R4 gain summarizes these improvements after reference normalization. Exact formulas
and additional diagnostics are provided in Appendix C, with R2–R4 detailed in §C.8–§C.10.
Workflow View. Workflow evaluation uses only artifacts observable at the system boundary; un-
exposed provider activity and private reasoning are not reconstructed. W1 measures whether infor-
mation topics declared as needed are subsequently pursued, while W2 characterizes the resulting
retrieval trace, including queries, opened sources, and delivered evidence. W3 evaluates whether
externally checkable factual claims are supported by evidence available at prediction time, and W4
evaluates whether stated reasons for revising or retaining a forecast are similarly supported. W3/W4
semantic judgments are computed from source-bound prediction-time records and validated against
two independent human references. Their reported support rates characterize support among the
extracted and evaluated units. Full extraction, sampling, and validation procedures are given in
§D.2–§D.4.
Lower R2 ECE and R3 violation rates indicate more favorable measurements, as do higher R4,
W3, and W4 values; W1 and W2 are descriptive rather than intrinsically ordered. Only R1 Fore-
cast Quality contributes to the aggregate Forecast Score. R2–R4 and W1–W4 remain diagnostic
measurements, allowing predictive performance and observable forecasting process to be studied
together without conflating them.


3.4   R EFERENCE -N ORMALIZED S CORING AND B ENCHMARK O UTPUTS

The final step is to place heterogeneous forecast targets on a common scale. FIELD first scores
each forecast directly against realized truth, using Brier loss for Outcome, T1, and T2 and WIS
for Margin and Total. Because these raw losses are not directly comparable across heterogeneous
targets, we normalize them against frozen sport- and target-specific historical references using the
standard skill-score transformation from forecast verification (Murphy, 1988; Wilks, 2011). We call
the resulting quantity a reference-relative score and use it for benchmark aggregation; underlying


                                                   6
Preprint




Table 2: FIELD forecasting performance and diagnostic profiles. Overall and facet scores use
the shared valid support in Section 4.1; diagnostics use their own eligible records or temporal pairs.
Panel B reports Controlled W1–W4, with W3/W4 conditional on sampled, extracted units assigned
substantive support labels. Only R1 contributes to Overall. Facet scores are reference-relative. Ar-
rows and bold mark favorable observed values where intrinsically ordered; W1/W2 are descriptive.
Bold does not imply significant superiority. Definitions and coverage are in Appendices C–D.4.
                                                  Panel A: Forecast View
Model                                 R1 Forecast Quality                                    Forecast Diagnostics
                       Overall          Outcome        Distrib.      Traj.         R2              R3                 R4
                   Forecast Score ↑     Score ↑        Score ↑      Score ↑      ECE (%)↓       Viol. (%)↓      Gain (×100)↑
Gemini-3.8-flash        16.11             28.63         11.53        8.18         12.08           4.66                  0.68
Kimi-K3                 15.44             25.81         11.36        9.16         10.31            2.44                 0.15
DeepSeek-v4-pro         14.54             24.44         10.24        8.95          8.43           2.11                  0.00
GPT-5.6-sol             14.52             24.33         10.29        8.94         12.01           9.24                  2.20
Grok-4.6                14.44             24.20         10.34        8.78         10.69           5.28                  1.03
Claude-Opus-5           12.90             24.49          7.64        6.55         11.06           14.07                -1.03
Qwen3.8-max             11.80             22.31          7.23        5.85         10.08            1.64                 1.01


                                           Panel B: Workflow View (Controlled)
                   W1 Information Needs        W2 Information Retrieval       W3 Evidence Support         W4 Revision Support
Model                   Pursuit (%)                  Queries / run             Cond. support (%)↑          Cond. support (%)↑
Gemini-3.8-flash            59.3                             9.27                    85.31                          73.6
Kimi-K3                     70.7                            11.94                    83.79                          81.8
DeepSeek-v4-pro             78.7                            10.51                    91.43                          91.1
GPT-5.6-sol                 79.9                            10.90                    92.98                          91.2
Grok-4.6                    80.5                            11.99                    89.99                          83.7
Claude-Opus-5               77.4                            11.69                    85.07                          80.0
Qwen3.8-max                 82.3                            11.75                    90.19                          90.4




raw losses are reported in Table 5. For model m in evaluation cell c with eligible event support Im,c ,
                                             (︄     ∑︁         model
                                                                     )︄
                                                      i∈I     Li,c
                             Scoreref
                                   m,c = 100 1 − ∑︁
                                                          m,c
                                                                 ref
                                                                        .
                                                        i∈Im,c Li,c

The reference serves as a fixed, sport- and target-specific normalization scale, with the model and
reference evaluated on the exact same events. A score of 0 matches the reference, positive values
indicate lower aggregate loss, and negative values indicate higher aggregate loss. The frozen ref-
erence uses 120 previously resolved events in each sport–target cell, restricted by a pre-evaluation
historical cutoff; we separately examine sensitivity to competition-matched historical references in
Appendix C.12.
FIELD then aggregates these normalized scores hierarchically. Outcome forms one facet; Distri-
bution averages Margin and Total; and Match Trajectory averages T 1 and T 2. The three facets
receive equal weight, followed by equal weighting across the two forecast horizons and the three
sports. Native and Controlled scores are computed separately and then equally combined into the
final Forecast Score. Full reference construction and aggregation rules are provided in Appendix C.


4     FIELD B ENCHMARK R ESULTS AND S CIENTIFIC A NALYSIS

We first establish the main benchmark comparison and assess its robustness to analysis choices.
We then compare cross-sport forecasting profiles and use FIELD’s diagnostic records to examine
trajectory prediction, observable workflow, and temporal updating.

4.1     P ROSPECTIVE E VALUATION AND B ENCHMARK VALIDATION

Our initial prospective evaluation covers 232 events and seven systems. Because some scheduled
forecasts are missing or invalid and are never backfilled, the main Forecast Score comparison uses
shared valid support across all seven systems. This shared support spans a union of 226 events,


                                                               7
Preprint




with the exact event set determined separately across forecast targets and evaluation conditions (Ap-
pendix C.4). The resulting ranking is highly concordant with the ranking obtained from each sys-
tem’s own available forecasts (Spearman ρ = 0.964), and also with a reference-free aggregation
of within-cell raw-loss ranks (ρ = 0.964; Appendix C.11). It remains unchanged under three al-
ternative facet weightings (ρ = 1.000), and an additional event-count-weighted sport aggregation
likewise preserves the complete seven-system ordering (Appendix C.11). While leave-one-sport ex-
clusions maintain high rank concordance (ρ = 0.857–0.964; Appendix C.11), the pointwise 95%
bootstrap intervals for all six adjacent-system differences include zero (Table 8); the leading point
estimate therefore summarizes top performance on this cohort while fine-grained rank separations
remain close. Because W3/W4 rely on automated semantic evaluation, we also validate the auto-
mated judgments against two independent human references. Weighted agreement is 89.5–90.6%,
while agreement between the two human annotators is κ = .883 (Appendix D.4).

4.2   C ROSS -S PORT B ENCHMARK R ESULTS AND C APABILITY T RENDS

Table 2 summarizes each system’s aggregate and facet-level forecast performance together with its
Forecast and Workflow diagnostic profile.
Forecasting strength is multidimensional. Gemini has the highest Overall, Outcome, and Dis-
tribution scores, while Kimi performs best on Match Trajectory. The diagnostic profiles reveal a
different pattern. DeepSeek has the lowest R2 top-label ECE, indicating the closest alignment be-
tween categorical confidence and empirical accuracy; Qwen has the lowest R3 necessary-coherence
violation rate, indicating greater consistency between its outcome and score-margin forecasts; and
GPT shows the largest positive R4 updating gain, corresponding to the greatest average realized-
loss improvement from H1 to H2 . GPT also has the highest conditional W3 and W4 support rates,
meaning that, among the evaluated extracted units, its factual claims and stated revision reasons are
most often fully supported by prediction-time evidence. These contrasts show that stronger aggre-
gate forecasting performance does not imply uniformly stronger calibration, coherence, updating, or
observable information use.
The clearest common pattern is endpoint-heavy reference-relative forecasting. Under FIELD’s
frozen sport–target references, the Outcome facet score exceeds both Distribution and Match Tra-
jectory in all 21 model–sport combinations; within Distribution, Margin also consistently exceeds
Total (Table 16). Because these facet scores normalize heterogeneous tasks against target-specific
historical baselines, the pattern indicates stronger reference-relative performance for final Outcome
than for richer score distributions or intermediate event states (Section 3.4). Holding forecasts and
outcomes fixed, replacing the reference with competition-matched historical alternatives on the cov-
ered original football and basketball subsets preserves the aggregate Outcome-over-Distribution di-
rection, with corroborating evidence from a separate prospective NBA cohort; the magnitude of
cross-target differences remains reference-dependent (Appendix C.12). Calibration shows another
shared tendency: across all 14 model–setting categorical profiles, top-label accuracy exceeds mean
confidence, indicating average underconfidence (Table 17).

4.3   D IAGNOSING F ORECASTING C OMPETENCE B EYOND AGGREGATE S CORES

Aggregate benchmark scores tell us which forecasts perform better, but leave important aspects
of forecasting competence unresolved. We therefore use FIELD’s archived prospective records to
examine three complementary questions: what characterizes more accurate forecast records at a
fixed prediction time; how observable forecasting processes align with or diverge from forecast
quality; and how forecasts evolve as the same event approaches.

More accurate forecast records show better representations of how the event may unfold.
Outcome accuracy is about 74% when the midpoint-state target T2 is correct, versus about 38%
when T2 is wrong. The association persists after controlling for event, model, and setting: a one-
standard-deviation improvement in trajectory quality is associated with a 0.17–0.20 increase in Out-
come quality, measured as negative reference-normalized loss. Observable search behavior provides
complementary evidence. At H2 , systems with the strongest Outcome forecasts within an event
more often query midpoint states and first-scoring events than other systems forecasting the same
event, with no detected increase in total query count. Thus, stronger records combine more accurate


                                                 8
Preprint




    A Trajectory and outcome                                    B Forecast vs workflow                                                 C Forecast evolution
                                                                                                                                              H1 (T−24h) → H2 (T−2h)
                                                                                   W1           W2            W3             W4

                                                                                                                                                    95.5%
                          37.6%           73.6%
      T2 · H1
                                                               R1: Quality       −0.00240     +0.00317     +0.00043       −0.00521
                          38.3%            74.8%
      T2 · H2                                                                                                                                      Top-label persistence
                                                               R2: Sharpness     +0.00017     +0.00026     +0.00043       +0.00106
                     26.4%                      85.2%
 T1 & T2 · H1
                                                                                                                                       Same top label
                                                               R3: Coherence     −0.00106     −0.00108     +0.00005       −0.00145
 T1 & T2 · H2
                     25.6%                       86.1%
                                                                                                                                                        −0.00244
                                                                                                                                                    Half-Brier loss change
                                                                                                                                                                                      Changed

                                                               R4: Updating      −0.00066     +0.00524     +0.00051       −0.00063
                0      25       50        75             100                                                                                        (H2−H1; lower is better)
                       Outcome accuracy (%)                                    Regression β; outcome scales differ by row                         95% CI [−0.00431, −0.00054]
                                                                                        W2: query-topic breadth                                 4,501 categorical pairs; 141 events
            Wrong / both wrong      Correct / both correct
                                                                                No stable global mapping                                       Reported macro-averaged summaries
                                                                         0/16 associations survive BH correction
 Trajectory correctness is associated with outcome accuracy      Local supplement: W3 support vs ECE, ρ = −0.41, q = .030 (42 cells)     Updating mostly refines probabilities



Figure 3: Three diagnostic views of forecasting competence. A, more accurate trajectory forecasts
are associated with higher Outcome accuracy. B, the pre-specified Forecast–Workflow atlas shows
no stable global mapping after multiplicity correction, while a separate calibration analysis identifies
a local W3–ECE association that is not stable across sensitivity analyses. C, matched forecasts usu-
ally retain the same leading category from H1 to H2 while improving probabilistic loss, indicating
predominantly probability refinement rather than answer reversal.


trajectory predictions with, in some settings, greater attention to the event’s unfolding dynamics (Ta-
bles 9–10). Across the eligible BASE analyses within an independent 62-event prospective cohort,
trajectory quality was again positively associated with Outcome quality (Appendix F), confirming
that this observational link recurs across distinct event cohorts.
Forecast quality and observable workflow are complementary, not interchangeable. None of
the 16 pre-specified R1–R4 × W1–W4 associations survives Benjamini–Hochberg correction at
5%, leaving no stable global mapping within the tested atlas (Appendix C.7). Two follow-up au-
dits clarify this non-detection: an event-clustered simulation quantifies the detectable effect scale
under the observed support and multiplicity procedure (Appendix C.13), while an independent 80-
record, two-annotator W4 audit achieves 94.5% human–human agreement on fixed extracted spans
and shifts the weighted mean W4 by only +0.89 percentage points when confirmed omissions are
incorporated across 72 denominator-comparable records (Appendix D.5), indicating that extraction
omissions in the sampled frame do not materially alter aggregate revision-support patterns. Archived
cases further show mismatches in both directions: stronger measured workflow signals can accom-
pany weaker forecasts, and stronger forecasts can arise with weaker measured workflow signals
(Table 13). Observable workflow can therefore inform but not replace direct forecast evaluation,
supporting FIELD’s two-view design.

Later forecasts mainly refine an existing belief as search behavior narrows. From H1 to H2 ,
the macro-averaged top-label persistence is 95.5% across matched categorical forecasts, yet half-
Brier loss improves by 0.00244 (95% CI [0.00054, 0.00431]). Updating therefore occurs mainly
through probability refinement rather than answer reversal. Search behavior changes at the same
time: Controlled H2 forecasts issue queries spanning roughly 1.5 fewer topic families, with broad
history, standings, and form queries receding while market-, venue/weather-, and official-source-
oriented queries become relatively more prominent. Later forecasting therefore combines a narrower
search regime with refinement of an already formed belief.

5      O UTLOOK AND D ISCUSSION
5.1      I MPLICATIONS FOR S PORTS -F ORECASTING S YSTEMS

FIELD’s benchmark and diagnostic analyses offer three practical insights for the forecasting com-
munity. Model the path, not only the endpoint. Under FIELD’s frozen references, Outcome
achieves the highest reference-relative score across all 21 original model–sport profiles. Across the
original evaluation and subsequent prospective cohort, higher trajectory quality repeatedly accom-
panies better Outcome forecasts. These findings motivate richer score-distribution and intermediate-
state representations, both as diagnostic targets and as promising directions for forecasting-system


                                                                                               9
Preprint




Table 3: Prospective five-target Forecast Score contrasts across intervention cohorts. Each
row reports the paired six-model panel difference against unchanged BASE on strict common valid
support with 95% sport-stratified event-cluster bootstrap intervals. Cohorts are separate prospec-
tive event sets; positive values favor the structured procedure. The original study uses equal sport
weights, whereas the 62-event pooled analysis uses event-count-proportional sport weights (22/62,
20/62, 20/62) and is reported as a supplementary cross-execution summary.
               Prospective study             Events     ∆ Forecast Score   95% CI
               Original STEP vs. BASE            68               −0.57    [−1.40, +0.28]
               New cohort TRAJ vs. BASE          62               +0.17    [−0.91, +1.31]
               New cohort STEP vs. BASE          62               +0.56    [−0.52, +1.71]



design (§5.2). Separate information acquisition from probabilistic judgment. Observable work-
flow provides useful local signals but is not a stable surrogate for forecast quality, so evidence acqui-
sition and probability assignment should be treated as distinct capabilities. Treat repeated forecasts
as belief updates. Later forecasts usually preserve the leading category while refining probabilities,
motivating explicit belief-state carryover as a design hypothesis for repeated forecasting.


5.2   E XPLORATORY P ROSPECTIVE I NTERVENTION S TUDIES

We prospectively probe these insights through structured forecasting procedures that leave un-
derlying model weights and retrieval budgets unchanged (Table 3). First, STEP operationalizes
State/Trajectory modeling (S), Evidence-to-Probability projection (EP), and Transition-aware up-
dating (T): at H1 , it represents how the event may unfold and connects evidence to forecast prob-
abilities; at H2 , it revisits earlier premises using newly available information. Evaluated against
unchanged BASE on 68 newly registered events (Appendix E), 28 of 59 events with complete ex-
ploratory gains show positive mean effects (20 improving for at least four of six models across all
three sports, and 20/28 remaining positive at both horizons), while the pre-specified overall STEP–
BASE effect is −0.57 Forecast Score points (95% CI [−1.40, 0.28]).
Second, on an independent 62-event prospective cohort, we probe the contribution of trajectory-
focused instructions by comparing unchanged BASE against TRAJ (which applies only component
S to represent plausible trajectories before scoring, without EP or T) and full STEP across the six-
model panel (Appendix F). In a strict-common-support pooled summary across 7,232 target posi-
tions, point estimates favor both structured variants (TRAJ−BASE = +0.17, 95% CI [−0.91, 1.31];
STEP − BASE = +0.56, [−0.52, 1.71]), with paired intervals spanning zero. Third, a separately de-
signed 33-event matched two-stage exploration tests an explicit commitment protocol under frozen
retrieval evidence: PROCESS requires Stage 1 to submit and lock T 1/T 2 probabilities and pri-
mary/alternative trajectories before Stage 2 submits the final forecast, whereas GENERAL uses an
unconstrained Stage 1 memo (Appendix G). PROCESS yields a favorable point-estimate reduction
in Outcome half-Brier loss (+0.00316, 95% CI [−0.00446, 0.01126]). Together, these prospective
studies demonstrate how FIELD turns diagnostic findings into testable workflow designs and accu-
mulates empirical evidence on when structured procedures help.


5.3   L IMITATIONS AND F UTURE D IRECTIONS

FIELD currently covers three sports, so observed patterns may not transfer directly to other sports or
forecasting domains. As an as-run prospective benchmark, deployments can differ in provider avail-
ability, exposed tools, and delivery. Shared support improves comparability, but missing forecasts
may still limit representativeness. Historical references normalize scores rather than serve as com-
petitive forecasting baselines; future versions can add time-aligned market or statistical baselines.
Workflow analyses are limited to observable, successfully extracted artifacts; for W4, the owner
audit further indicates incomplete extraction coverage (Appendix D.4). We therefore view FIELD
as a continuing prospective benchmark whose successive cohorts can sharpen model comparisons,
test which diagnostic patterns recur, and accumulate evidence on when forecasting strategies are
effective.


                                                   10
Preprint




6   C ONCLUSION

We introduced FIELD, a prospective cross-sport benchmark for evaluating language-model fore-
casts and observable forecasting processes. Across football, basketball, and baseball, FIELD reveals
multidimensional forecast quality and complementary structure across forecast outcomes, observ-
able workflow, and temporal updating. We distill these findings into practical insights for future
forecasting systems and probe them prospectively through STEP; the intervention produces recur-
ring positive responses on a subset of events, without establishing an average benefit. These mixed
results highlight both what FIELD can already reveal and the open questions that require continued
prospective evidence. FIELD therefore provides a shared framework for comparison, diagnosis, and
cumulative study across future events, systems, and interventions.


AI USE STATEMENT

We used generative AI tools to assist with literature and source discovery, research ideation and anal-
ysis workflows, software development, and drafting and polishing portions of the manuscript. All
experimental designs, evaluation protocols, data processing procedures, statistical analyses, numer-
ical results, and scientific claims were reviewed and verified by the authors. AI-generated outputs
were not treated as ground truth. The authors take full responsibility for the content of the paper.


E THICS STATEMENT

FIELD is designed as a research benchmark for evaluating language-model forecasting, not as bet-
ting or financial advice. The study uses scheduled sporting events, publicly observable pre-event
information, and public match outcomes. Forecasting outputs are analyzed for model evaluation and
should not be interpreted as recommendations to wager or make financial decisions. Where retrieved
third-party material is subject to copyright, access, or redistribution restrictions, the reproducibility
record preserves provenance and integrity information without assuming that the underlying page
can be republished.
The human-validation stage asked two annotators to evaluate model-generated claim or revision
units against archived prediction-time evidence. Human labels were used only to validate the au-
tomated semantic evaluator and did not retroactively alter forecast submissions or select favorable
model results. Annotator identities and restricted admin-side materials are kept out of the public
evidence release; paper-facing analyses use aggregate statistics and de-identified validation arti-
facts. The validation record also preserves its documented limits, including the post-inspection
dual-reference amendment and the absence of a separate attestation about annotators’ use of outside
tools or exposure to admin-side answers.


R EPRODUCIBILITY STATEMENT

FIELD is governed by prospective registries, time-stamped forecast records, target-level truth rules,
a fixed historical reference, explicit analysis populations, and versioned analysis outputs. The
authors retain the broader prospective research archive, including provider-dependent execution
records and restricted third-party material where redistribution is not permitted. The accompanying
portable evidence package is a processed-input, bounded offline replay package: it contains the scor-
ing and analysis implementations, processed truth/reference inputs, result tables, source mappings,
and validation artifacts needed to audit the reported analyses, but it does not claim to reproduce
every original provider response or third-party web capture.
After publication, we intend to release the author-generated benchmark specifications, registries,
prompts where redistributable, scoring and analysis code, processed result tables, and de-identified
validation artifacts supporting the paper. Third-party or provider-originated material will be redis-
tributed only where permitted; otherwise the release will preserve provenance pointers, integrity
information, and derived auditable artifacts. Exact regeneration of live provider outputs may be
affected by provider availability or model updates, so deterministic offline recomputation is distin-
guished from provider-dependent prospective execution.


                                                   11
Preprint




R EFERENCES
Johannes Bracher, Evan L. Ray, Tilmann Gneiting, and Nicholas G. Reich. Evaluating epidemic
  forecasts in an interval format. PLoS Computational Biology, 2021.
Glenn W. Brier. Verification of forecasts expressed in terms of probability. Monthly Weather Review,
  1950.
Yizhou Chi, Eric Chamoun, Zifeng Ding, and Andreas Vlachos. WorldReasoner: Evaluating
  whether language model agents forecast events with valid reasoning. arXiv, 2026.
Hui Dai, Ryan Teehan, and Mengye Ren. Are LLMs prescient? a continuous evaluation using daily
  news as the oracle. In Proceedings of the 42nd International Conference on Machine Learning,
  2025.
Jiacheng Ding, Cong Guo, and Jason Xu. FIFA World Cup 2026 as a Contamination-Free Bench-
   mark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches. arXiv, 2026.
Tianyu Gao, Howard Yen, Jiatong Yu, and Danqi Chen. Enabling large language models to generate
  text with citations. In Proceedings of the 2023 Conference on Empirical Methods in Natural
  Language Processing, 2023.
Tilmann Gneiting and Adrian E. Raftery. Strictly proper scoring rules, prediction, and estimation.
   Journal of the American Statistical Association, 2007.
Danny Halawi, Fred Zhang, Yueh-Han Chen, and Jacob Steinhardt. Approaching human-level fore-
  casting with language models. In Advances in Neural Information Processing Systems, 2024.
Woojeong Jin, Rahul Khanna, Suji Kim, Dong-Ho Lee, Fred Morstatter, Aram Galstyan, and Xiang
 Ren. ForecastQA: A question answering challenge for event forecasting with temporal text data.
 In Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and
 the 11th International Joint Conference on Natural Language Processing, 2021.
Ezra Karger, Houtan Bastani, Yueh-Han Chen, Zachary Jacobs, Danny Halawi, Fred Zhang, and
  Philip E. Tetlock. ForecastBench: A dynamic benchmark of AI forecasting capabilities. In
  International Conference on Learning Representations, 2025.
Tamera Lanham, Anna Chen, Ansh Radhakrishnan, Benoit Steiner, Carson Denison, Danny Hernan-
  dez, Dustin Li, Esin Durmus, Evan Hubinger, et al. Measuring faithfulness in chain-of-thought
  reasoning. arXiv, 2023.
Tom Liptay, Dan Schwarz, Rafael Poyiadzi, Jack Wildman, and Nikos I. Bosse. Evaluating strategic
  reasoning in forecasting agents. arXiv, 2026.
Alejandro Lopez-Lira and Yuehua Tang. Can ChatGPT forecast stock price movements? return
  predictability and large language models. Journal of Financial Economics, 2026.
Metaculus. Forecasting tools: A framework for building AI forecasting bots. https://github.
 com/Metaculus/forecasting-tools, 2026.
Sewon Min, Kalpesh Krishna, Xinxi Lyu, Mike Lewis, Wen-tau Yih, Pang Wei Koh, Mohit Iyyer,
  Luke Zettlemoyer, and Hannaneh Hajishirzi. FActScore: Fine-grained atomic evaluation of fac-
  tual precision in long form text generation. In Proceedings of the 2023 Conference on Empirical
  Methods in Natural Language Processing, 2023.
Allan H. Murphy. Skill scores based on the mean square error and their relationships to the correla-
  tion coefficient. Monthly Weather Review, 1988.
Daniel Paleka, Abhimanyu Pallavi Sudhir, Alejandro Alvarez, Vineeth Bhat, Adam Shen, Evan
  Wang, and Florian Tramèr. Consistency checks for language model forecasters. In International
  Conference on Learning Representations, 2025.
Daniel Paleka, Shashwat Goel, Jonas Geiping, and Florian Tramèr. Pitfalls in evaluating language
  model forecasters. In International Conference on Learning Representations, 2026.


                                                12
Preprint




Jonas Schröder, Jonas Schweisthal, Oliver Müller, Markus Weinmann, and Stefan Feuerriegel.
  LLM-SoccerArena: Benchmarking LLMs on real-world predictions in sports. arXiv, 2026.
Jonaid Shianifar and Iias Faiud. AI World Cup 2026: Benchmarking Large Language Models for
  End-to-End Football Tournament Prediction. arXiv, 2026.
Martin Spann and Bernd Skiera. Sports forecasting: A comparison of the forecast accuracy of
 prediction markets, betting odds and tipsters. Journal of Forecasting, 2009.
Shiqian Su, Sen Xing, Xuan Dong, Muyan Zhong, Bin Wang, Xizhou Zhu, Yuntao Chen, Wenhai
  Wang, Yue Deng, Pengxiang Zhu, Ziyuan Liu, Tiantong Li, Jiaheng Yu, Zhe Chen, Lidong Bing,
  and Jifeng Dai. MiroFlow: Towards high-performance and robust open-source agent framework
  for general deep research tasks. arXiv, 2026.
Zhaokai Wang, Tianlin Gui, Jiayuan Rao, Shangzhe Di, Yihong Tang, and Dingli Liang. World-
  CupArena: Fine-grained evaluation of language models and deep-research agents on football
  forecasting. arXiv, 2026.
Jack Wildman, Nikos I. Bosse, Daniel Hnyk, Peter Mühlbacher, Finn Hambly, Jon Evans, Dan
  Schwarz, and Lawrence Phillips. Bench to the future: A pastcasting benchmark for forecasting
  agents. arXiv, 2025.
Daniel S Wilks. Statistical methods in the atmospheric sciences. Academic press, 2011.
Fabian Wunderlich and Daniel Memmert. Are betting returns a useful measure of accuracy in
  (sports) forecasting? International Journal of Forecasting, 2020.
Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy, Yuqing Wang, Chi Lu, Christopher Lai, Yan-
  jun He, Xun Shao, Zhuoqing Xie, Yuan-fang Wang, Weining Shen, and Hanjie Chen. SPORTU:
  A comprehensive sports understanding benchmark for multimodal large language models. In
  International Conference on Learning Representations, 2025.
Haotian Xia, Haonan Ge, Junbo Zou, Hyun Woo Choi, Xuebin Zhang, Danny Suradja, Botao Rui,
  Ethan Tran, Wendy Jin, Zhen Ye, Xiyang Lin, Christopher Lai, Shengjie Zhang, Junwen Miao,
  Shichao Chen, Rhys Tracy, Vicente Ordonez, Weining Shen, and Hanjie Chen. SportR: A bench-
  mark for multimodal large language model reasoning in sports. In International Conference on
  Learning Representations, 2026.
Qingchuan Yang, Simon Mahns, Sida Li, Anri Gu, Jibang Wu, and Haifeng Xu. LLM-as-a-Prophet:
  Understanding predictive intelligence with prophet arena. In International Conference on Learn-
  ing Representations, 2026.
Chenchen Ye, Ziniu Hu, Yihe Deng, Zijie Huang, Mingyu Derek Ma, Yanqiao Zhu, and Wei Wang.
  MIRAI: Evaluating LLM agents for event forecasting. arXiv, 2024.
Zhangdie Yuan, Zifeng Ding, and Andreas Vlachos. Do language models update their forecasts with
  new information? arXiv, 2026.
Zhiyuan Zeng, Jiashuo Liu, Siyuan Chen, Tianci He, Yali Liao, Yixiao Tian, Jinpeng Wang, Zaiyuan
  Wang, Yang Yang, Lingyue Yin, Mingren Yin, Zhenwei Zhu, et al. FutureX: An advanced live
  benchmark for LLM agents in future prediction. In International Conference on Learning Repre-
  sentations, 2026.
Andy Zou, Tristan Xiao, Ryan Jia, Joe Kwon, Mantas Mazeika, Richard Li, Dawn Song, Jacob
  Steinhardt, Owain Evans, and Dan Hendrycks. Forecasting future world events with neural net-
  works. In Advances in Neural Information Processing Systems, 2022.




                                               13
Preprint




A     D ETAILED E XPERIMENTAL P ROTOCOLS
A.1   P ROSPECTIVE REGISTRATION AND TIMING

Each FIELD event is registered before forecasting with a fixed event identity, sport, participant
ordering, scheduled start time, terminal resolution phase, and sport-specific category spaces for the
five forecast targets. For an event scheduled at time T , FIELD collects forecasts at
                                H1 = T − 24h,         H2 = T − 2h.
Each nominal horizon opens a 30-minute execution window. Public information retrieved during
that window may be used, but the final submitted forecast must be received before the window
closes. FIELD never regenerates, backfills, or replaces a forecast after its deadline.
The registry stores scheduled times in UTC together with the source-local representation and time-
zone provenance used for conversion. If an official schedule changes, the event follows the frozen
rescheduling policy described in Appendix B. Available execution timestamps and archive pointers
support temporal auditing; a separate Primary finalization timestamp was not recorded.
The seven evaluated systems are GPT-5.6-sol, Claude-Opus-5, Gemini-3.8-flash, Grok-4.6,
Qwen3.8-max, DeepSeek-v4-pro, and Kimi-K3.
Each is evaluated under both Native and Controlled settings. System names denote archived de-
ployment identifiers, not independently verified immutable checkpoints. The supplement records
requested and returned identifiers, route variants, and available budgets in its execution tables.

A.2   NATIVE FORECASTING

The Native setting evaluates each provider’s end-to-end deployed system, including native
information-access capabilities when they are exposed by that deployment. FIELD supplies the
forecasting task and records the returned system output, but does not replace provider-native re-
trieval with the Controlled retrieval stack.
Providers differ in which search, citation, and tool-use artifacts they expose. FIELD records only ex-
ternally visible material and never reconstructs opaque internal state or private reasoning. Provider-
specific transport or continuation recovery is permitted only inside the original execution window
and may not alter an already submitted forecast or create a post-deadline replacement.

A.3   C ONTROLLED FORECASTING

The Controlled setting places each model backbone in the same external forecasting harness. The
interaction follows

        plan → initial retrieval → source selection → follow-up retrieval → final forecast.

The planning stage may request at most eight initial search queries. After observing the returned
search results, the model may open at most eight retrieved sources and issue at most four follow-
up searches. Retrieved content is bounded to 6,000 visible characters per page and 72,000 visible
characters in total; up to 12,000 characters of prior interaction history are retained in the bounded
model context.
The harness executes authorized retrieval actions, assigns source identifiers, enforces budgets and
deadlines, archives delivered observations, and applies the same frozen filtering rules for all model
backbones. The model remains responsible for deciding what to search, which sources to inspect,
how to use the evidence, and what probabilities and quantiles to submit. Retrieval budgets are not
reset by retries or batching.

A.4   S EQUENTIAL FORECASTING ACROSS HORIZONS

The protocol defines the two horizons as a sequential forecasting trajectory rather than two inde-
pendent prediction attempts. When delivery is verified, the H2 context may include the model’s


                                                 14
Preprint




accepted H1 forecast together with archived material that was actually carried forward from the ear-
lier run; previously delivered evidence is not re-fetched from the later web state. Realized execution
is checked from the archived lineage rather than assumed from the nominal protocol.
The model may then seek additional information and submit a new five-target forecast. A valid
H2 forecast remains independently scoreable if H1 is unavailable. Primary R4 is computed on the
frozen matched numerical H1 –H2 as-run support; membership in that numerical pair set does not
by itself certify delivery of carried H1 context. W4 requires lineage-verified delivered H1 context,
and the STEP R4 manipulation check likewise uses verified delivered own-arm H1 → H2 lineages.

A.5   A RCHIVING AND LOSSLESS PARSING

Raw provider responses are preserved before parsing. FIELD permits only deterministic, content-
preserving normalization required to recover a unique submitted payload, such as removing an un-
ambiguous presentation wrapper. Both raw and normalized forms are retained.
Forecast parsing never uses another language model to repair numerical predictions, select among
semantically different candidate answers, renormalize probability vectors, sort crossing quantiles,
clip values, or impute missing targets. A forecast therefore enters evaluation only through the values
that were actually submitted.

B     T RUTH R ESOLUTION AND C ROSS -S PORT TARGET D EFINITIONS
B.1   O FFICIAL - FIRST, TARGET- LEVEL TRUTH RESOLUTION

FIELD follows an official-first, auditable multi-source fallback policy. Whenever a governing
competition, league, federation, official statistics feed, official play-by-play, box score, gamebook,
or official post-event report unambiguously resolves a target, that authoritative record is sufficient.
If an authoritative post-event source is unavailable or insufficient for a particular target, FIELD
permits fallback resolution when at least two reasonably independent and reliable evidence families
corroborate the same target value. These may include reputable professional sports databases, major
sports or news organizations, or official club reports. Multiple URLs that clearly derive from the
same upstream record are not counted as independent corroboration.
Truth is resolved target by target. An event may therefore have resolved Outcome, Margin, and
Total values while T 1 or T 2 remains unresolved. Unresolved targets are never inferred from nearby
game states or from the final score. In particular, FIELD does not infer a halftime state from the
final score, infer a first-scoring side from the winner, or use model predictions to reconstruct truth.
The registry fixes side a, side b, competition identity, and event orientation before forecasting.
All truth values are resolved against that frozen orientation. Later corrections are recorded append-
only rather than silently overwriting the provenance of the original resolution.

B.2   O UTCOME AND FINAL - SCORE TARGETS

Let Sa and Sb denote the official final scores of the two registered sides at the event’s frozen terminal
resolution phase. FIELD defines
                                         Margin = Sa − Sb ,                                          (1)
                                          Total = Sa + Sb .                                          (2)

Football resolves at the end of regulation including stoppage time. Basketball includes officially
played overtime, and baseball includes extra innings through the official final.
Outcome is
                                     {side a, draw, side b}
for football and
                                         {side a, side b}
for basketball and baseball.


                                                   15
Preprint




Table 4: Frozen truth semantics for the five FIELD targets. All values use the pre-registered
side a/side b orientation.
 Target           Resolved truth type       Truth definition
 Outcome          Categorical               Final result at the registered terminal phase; football allows a
                                            draw.
 Margin           Scalar                    Final Sa − Sb .
 Total            Scalar                    Final Sa + Sb .
 T1               Categorical               First official scoring side; football additionally allows
                                            no score.
 T2               Categorical               Leader/tie state at football halftime, basketball end-Q2, or
                                            baseball after five completed innings.



B.3   M ATCH -T RAJECTORY TARGETS

The Match-Trajectory facet contains exactly two targets.

T 1: first scoring side. For football, T 1 is the side credited with the first official goal; a completed
scoreless match resolves to no score. For basketball, T 1 is the side credited with the first official
scoring play. For baseball, it is the side credited with the first official run. Thus,
                         {︃
                            {side a, side b, no score}, football,
                  YT 1 =                                                                              (3)
                            {side a, side b},                       basketball/baseball.

T 2: midpoint state.    T 2 is the categorical leader state
                         {side a leading, tied, side b leading}.
The checkpoint is sport specific: football uses the official halftime score, basketball uses the end of
the second quarter, and baseball uses the score after five completed innings. If the corresponding
midpoint state cannot be reliably resolved, T 2 remains unresolved.

B.4   S CHEDULE CHANGES AND UNRESOLVED EVENTS

An ordinary late physical start does not change the registered forecast windows when the official
scheduled start time itself is unchanged. If an event is officially rescheduled before forecasting, its
future windows are recomputed mechanically from the corrected scheduled start and the revision is
retained in provenance.
Forecasts already collected for an earlier scheduled time are never silently transferred to a materially
rescheduled event. Cancelled events are not scored. A suspended contest that later resumes as the
same official event retains its event identity and is resolved from the completed official record. If the
event or an individual target cannot be resolved reliably, that target remains unresolved rather than
being imputed.

C     S CORING , A NALYSIS P OPULATIONS , AND S TATISTICAL P ROCEDURES

C.1   TARGET- LEVEL PROPER LOSSES

Outcome, T 1, and T 2 use normalized Brier loss. For a probability vector p and one-hot realized
outcome y,
                                                  K
                                               1 ∑︂
                              LBrier (p, y) =       (pk − yk )2 .                             (4)
                                               2
                                                        k=1
                                                                                              ∑︁
A categorical submission is numerically valid only when every probability lies in [0, 1] and | k pk −
1| ≤ 10−6 . FIELD does not renormalize invalid submissions. This validity tolerance differs from
the 10−12 threshold for Outcome–Margin coherence violations.


                                                   16
Preprint




Margin and Total use finite-quantile WIS. Let
                                    q.10 ≤ q.25 ≤ q.50 ≤ q.75 ≤ q.90
denote the submitted quantiles and y the realized scalar value. For a central interval [l, u] with
miscoverage α,
                                               2                  2
                  ISα (l, u; y) = (u − l) +      (l − y)I[y < l] + (y − u)I[y > u].                     (5)
                                               α                  α

The finite-quantile WIS is
                       0.5|y − q.50 | + 0.1 IS0.2 (q.10 , q.90 ; y) + 0.25 IS0.5 (q.25 , q.75 ; y)
             LWIS =                                                                                .    (6)
                                                          2.5

Quantiles must be finite and non-crossing. They are evaluated without sorting, clipping, rounding,
imputation, or semantic repair.

C.2   F ROZEN HISTORICAL REFERENCE AND REFERENCE - RELATIVE SCORE

Because Brier and WIS operate on different numerical scales, every target is normalized against
a frozen historical reference forecast. The reference is constructed separately for each of the 3 ×
5 = 15 sport–target cells using only events resolved before 2026-09-07T17:00:00Z. Each
frozen cell contains 120 historical observations. Events from either prospective study never enter
this reference.
The reference is sport–target specific, not competition matched. In particular, the basketball refer-
ence comprises 120 WNBA regular-season games, whereas the Primary basketball evaluation con-
tains 7 FIBA Women’s World Cup, 8 BBL Pokal, and 3 Basketball Champions League qualification
games. Reference and evaluation competition compositions are provided in the supplement.
For categorical targets, the reference forecast is the empirical historical category distribution. For
Margin and Total, it uses the empirical q.10 , q.25 , q.50 , q.75 , q.90 quantiles, following the empirical
inverse-CDF (nearest-rank) convention, qτ = inf{x : Fn (x) ≥ τ }.
For model m, target d, and eligible event support I, define
                                                (︄                            )︄
                                                                      model
                                                       ∑︁
                                                                i∈I Li,d
                              Scoreref
                                   m,d (I) = 100        1−     ∑︁      ref
                                                                                   .                    (7)
                                                                  i∈I Li,d


The model and reference are always evaluated on exactly the same event support. A value of zero
matches the frozen historical reference, positive values indicate lower aggregate loss, and negative
values indicate worse performance. FIELD does not average per-event relative scores and does not
apply participant-dependent min–max normalization or clipping.
This normalization has the conventional mathematical form of a forecasting skill score; we use the
term reference-relative score to avoid ambiguity with model or agent “skills” in the LLM literature.

C.3   H IERARCHICAL AGGREGATION

Aggregation is performed only after target-level reference normalization. Within each sport–
horizon–setting cell,
                   RSOutcome = RSoutcome ,                                                              (8)
                                 1
                 RSDistribution = (RSmargin + RStotal ) ,                                               (9)
                                 2
                                 1
                  RSTrajectory = (RST 1 + RST 2 ) ,                                                    (10)
                                 2
                                 1
                        RScell = (RSOutcome + RSDistribution + RSTrajectory ) .                        (11)
                                 3


                                                      17
Preprint




Table 5: Raw predictive losses on the frozen Balanced support. Entries report mean raw loss,
equally averaged over the four setting–horizon cells within each sport–target combination. Outcome,
T1, and T2 use Brier loss; Margin and Total use WIS. The Reference row reports the corresponding
frozen historical-reference loss evaluated on the same cell supports. Lower is better. Values are
directly comparable within a sport–target column, but raw losses should not be compared across
targets with different loss functions or scales. Exact per-cell losses and support sizes are provided in
the supplementary material.
                       Model        Outcome    Margin      Total      T1      T2
                       Football
                       Gemini          0.287     0.866     0.955    0.246   0.305
                       Kimi            0.283     0.858     0.950    0.246   0.304
                       DeepSeek        0.283     0.860     0.967    0.245   0.302
                       GPT             0.283     0.884     0.982    0.249   0.304
                       Grok            0.286     0.889     0.983    0.247   0.307
                       Claude          0.287     0.887     1.016    0.254   0.310
                       Qwen            0.291     0.876     1.001    0.254   0.313
                       Reference       0.326     1.066     0.983    0.267   0.334
                       Basketball
                       Gemini          0.097     8.765   12.264     0.237   0.236
                       Kimi            0.120     8.847   11.979     0.216   0.245
                       DeepSeek        0.134     9.366   12.251     0.217   0.259
                       GPT             0.131     9.075   12.164     0.226   0.231
                       Grok            0.133     8.618   12.332     0.230   0.239
                       Claude          0.134     9.787   12.562     0.244   0.246
                       Qwen            0.140    10.008   13.271     0.230   0.248
                       Reference       0.279    13.507   13.524     0.245   0.334
                       Baseball
                       Gemini          0.229     2.452     2.875    0.245   0.301
                       Kimi            0.232     2.466     2.959    0.252   0.294
                       DeepSeek        0.230     2.445     2.952    0.245   0.296
                       GPT             0.234     2.494     2.865    0.245   0.304
                       Grok            0.230     2.449     2.950    0.243   0.297
                       Claude          0.226     2.464     3.007    0.246   0.299
                       Qwen            0.234     2.488     2.923    0.250   0.320
                       Reference       0.250     2.624     2.780    0.245   0.303


Table 6: Setting-specific Forecast Scores. Native and Controlled scores use the same cell-specific
shared-support construction as Table 2; Overall is their equal-weight average. Setting-specific dif-
ferences vary in both magnitude and direction across models: Qwen scores higher under Controlled
than Native (13.75 vs. 9.84), whereas GPT shows the reverse pattern (13.86 vs. 15.18).
                            Model              Native Controlled Overall
                            Gemini-3.8-flash    16.62       15.60     16.11
                            Kimi-K3             14.84       16.04     15.44
                            DeepSeek-v4-pro     14.35       14.74     14.54
                            GPT-5.6-sol         15.18       13.86     14.52
                            Grok-4.6            14.83       14.05     14.44
                            Claude-Opus-5       12.23       13.56     12.90
                            Qwen3.8-max          9.84       13.75     11.80



The two horizons are equally weighted within each sport. Football, basketball, and baseball then
receive equal macro weight regardless of their raw event counts. Native and Controlled are reported
separately, and the final Forecast Score is
                                           1
                        ForecastScore =      (ScoreNative + ScoreControlled ) .                    (12)
                                           2

R2–R4 and W1–W4 never enter these equations. Equal setting weights define a balanced bench-
mark summary rather than equivalent execution environments. Setting-specific Forecast Scores are
reported in Table 6.


                                                  18
Preprint




Table 7: Numerical forecast coverage in the initial evaluation population. Coverage is scored
target records divided by truth-eligible target opportunities in the archived Primary analysis.
                                   Model               Coverage (%)
                                   Gemini-3.8-flash             83.2
                                   Kimi-K3                      96.9
                                   GPT-5.6-sol                  95.5
                                   DeepSeek-v4-pro              92.1
                                   Grok-4.6                     98.0
                                   Claude-Opus-5                94.2
                                   Qwen3.8-max                  98.4


C.4   A NALYSIS P OPULATIONS AND S HARED S UPPORT

The registered evaluation universe contains 236 prospective events. FIELD fixes the initial 232-event
evaluation population (127 football, 18 basketball, and 87 baseball events) without using model
performance; we retain the name Primary for its archived analysis outputs. An event is removed
from this population only when a required setting–horizon opportunity is structurally empty for the
entire seven-system panel.
Within the Primary analysis, each system is evaluated on its own valid target-level forecast support
with resolved truth. Invalid or missing forecasts are not assigned fabricated numerical losses; in-
stead they are excluded from the numerical loss sum and reduce the reported forecast coverage. In
particular, no arbitrary finite sentinel is assigned to an invalid or missing Distribution forecast.
The main-text Forecast Score comparison uses the frozen availability-balanced analysis, while the
larger Primary analysis is retained as a sensitivity comparison. For each sport × setting × horizon
× target cell, the event support is restricted to the exact intersection on which all seven systems have
valid scoreable forecasts. The frozen availability-balanced analysis contains 60 target cells, spans
the union of 226 unique events, and contains 3,203 common-support event–cell positions per model,
or 22,421 matched model-target records across the seven systems. The 226-event union is not an
event-level complete-case cohort: membership is frozen separately within each target cell. Pairwise
model contrasts use their own exact pair-specific common valid support.
Across the 232 Primary events there are 6,496 model–setting–event–horizon run opportunities and
32,480 target opportunities. The archived valid-support analysis contains 30,546 scored target
records and 1,934 null losses. Null losses are retained as availability observations rather than re-
placed by failure penalties; valid targets from partial runs remain usable.
These fixed populations and their existing outputs are accepted for descriptive as-run comparison,
not as an execution-equivalent official leaderboard. Observed score ordering is not an isolated mea-
sure of intrinsic model capability. Execution strata with supported, differing, or unverified oppor-
tunities are retained without result-based selection; event-support balancing does not remove this
execution heterogeneity.
The diagnostics shown in Table 2 use different denominators. R2 ECE is aggregated over evaluable
categorical cells; R3 pools evaluable Outcome–Margin runs and counts violations above 10−12 .
R4 summarizes matched numerical temporal support, which alone does not certify shared carried
context. Controlled W1 averages observed plan-topic pursuit within runs before macro aggregation,
whereas W2 reports requested queries per run. Neither the seven-model Balanced mask nor a single
common denominator is imposed on all these diagnostics.
Workflow observability is independent of numerical forecast validity. A valid forecast can therefore
contribute to R1 even when a Native provider does not expose enough workflow information for a
particular W diagnostic.

C.5   PAIRWISE COMPARISONS AND UNCERTAINTY

Direct model–model contrasts use exact pairwise common support. For each model pair, the score
difference is recomputed only on event–target records for which both systems have valid losses and
a valid frozen-reference loss. The reference is evaluated on that same intersection.


                                                  19
Preprint




Table 8: Adjacent-model uncertainty on the Balanced Forecast Score. Differences are computed
on the same frozen seven-model shared support as Table 2, with the higher-ranked system listed
first. Intervals are pointwise 95% percentile event-cluster bootstrap intervals from 2,000 replicates
and are not multiplicity-adjusted.
                     Pair                              Difference         95% CI
                     Gemini-3.8-flash − Kimi-K3            +0.67    [−1.01, +2.63]
                     Kimi-K3 − DeepSeek-v4-pro             +0.90    [−0.99, +3.33]
                     DeepSeek-v4-pro − GPT-5.6-sol         +0.02    [−3.57, +2.77]
                     GPT-5.6-sol − Grok-4.6                +0.08    [−1.55, +1.67]
                     Grok-4.6 − Claude-Opus-5              +1.55    [−2.82, +5.59]
                     Claude-Opus-5 − Qwen3.8-max           +1.10    [−1.88, +4.90]


Uncertainty is estimated with 2,000 percentile bootstrap replicates. Events, rather than individual
target rows, are the resampling units, and resampling is stratified by sport so that all targets, set-
tings, and horizons belonging to a sampled event move together. The analysis uses the fixed seed
20260909.
For the main Balanced ranking, Table 8 reports pointwise uncertainty for adjacent systems. All
six intervals include zero, so the current sample does not reliably separate closely matched neigh-
boring ranks. Ranking stability under alternative analysis choices is assessed separately in Ap-
pendix C.11. Continued prospective operation of FIELD will increase event support and sharpen
these fine-grained comparisons over time.

C.6   T RAJECTORY A SSOCIATIONS AND T EMPORAL U PDATING

The temporal analysis in Figure 3C compares forecasts for the same event and categorical target
at H1 and H2 . For Outcome, T1, and T2, the exact intersection of the frozen Balanced supports
contains 643 event–setting–target positions. Each position contributes one H1 –H2 pair per system,
giving 4,501 model-level pairs across 141 events. The five-target update composite uses a different
support of 1,491 matched runs from 139 events; the Controlled information-regime comparison uses
808 matched runs from 120 events.
Top-label persistence and update summaries are macro-averaged over the frozen analysis cells,
rather than pooled across all records. The categorical loss change is measured in raw half-Brier
loss, not reference-relative score. Intervals use 2,000 sport-stratified event-cluster bootstrap repli-
cates with seed 20260909. The productive-update retrieval screen conditions on the corresponding
H1 feature and applies Benjamini–Hochberg correction within the pre-specified family.
The trajectory–Outcome analysis in Figure 3A asks whether more accurate trajectory forecasts ac-
company better Outcome forecasts. For sport s, let µref
                                                     s,d be the frozen reference mean loss for target
                                                                        1
d on the Primary truth support. We use QO = −LO /µref                            ref           ref
                                                      s,O and QT = − 2 (LT 1 /µs,T 1 +LT 2 /µs,T 2 ).
Larger values indicate better forecasts; binary Outcome correctness is coded as 0/1. Continuous tra-
jectory and behavior predictors are standardized using their population standard deviation (ddof 0),
while binary T1/T2 correctness indicators remain 0/1.
The trajectory regressions include event, model, and setting fixed effects. Controlled behavior re-
gressions include event and model fixed effects. Standard errors are clustered by event with the
finite-cluster correction G/(G − 1), and 95% intervals use the normal critical value 1.959964. Be-
havioral tests receive Benjamini–Hochberg correction separately within each horizon × lens family.
These models estimate associations rather than causal effects.
Table 9 reports the trajectory regressions. Separately, Table 10 compares the observable behavior
of the Outcome-best system with that of other systems forecasting the same event under Controlled
H2 .

C.7   F ORECAST–W ORKFLOW A SSOCIATIONS AND C ASE E VIDENCE

The atlas tests all 16 pairings between R1–R4 and W1–W4. Each pairing uses a fixed measure-
ment of the forecast dimension and a compatible workflow measurement, listed in Table 11. These


                                                  20
Preprint




Table 9: Trajectory–Outcome quality associations. The response is negative reference-normalized
Outcome loss and the predictor is trajectory quality standardized by its population standard devia-
tion. Regressions include event, model, and setting fixed effects; intervals use event-clustered stan-
dard errors.
                         Horizon Records Events β per SD           95% CI
                         H1          2,092      175    0.172    [0.107, 0.237]
                         H2          2,393      195    0.197    [0.139, 0.256]



Table 10: Controlled H2 Outcome-best versus same-event peers. Descriptive differences com-
pare the Outcome-best system in each event with the remaining systems forecasting the same event.
                    Feature                   Groups Difference 95% CI
                    Midpoint-state query        146     +0.0573 [0.0060, 0.1109]
                    First-score query           146     +0.0508 [0.0046, 0.1087]
                    Requested queries / run     146     -0.2359 [-0.6280, 0.1005]



measurements are chosen for the association analysis and differ from the model-level summaries in
the main table. W1/W2 come from observable Controlled-run traces; W3/W4 come from the final
sampled semantic evaluations. Each pairing uses its own complete observations, without replacing
missing workflow measurements by zero.
For a complete run, R1 is − d wd Ld /µref
                               ∑︁
                                           s,d , with wO = 1/3 and wd = 1/6 for the other four
targets. R2 is the mean top-label confidence across Outcome, T 1, and T 2, used here as a categorical
sharpness proxy rather than ECE. R3 is the negative Outcome–Margin coherence gap, and R4 is the
matched H2 − H1 change in the R1 primitive. The reference means follow the trajectory-quality
definitions above.
We fit an unweighted fixed-effects regression for each pairing, standardizing the workflow predictor
by its population standard deviation. Cross-sectional regressions include event and model fixed
effects, and horizon fixed effects except for W4. Temporal regressions relate matched forecast
gains to compatible workflow measurements. Standard errors are clustered by event, and the 16
associations form one pre-specified Benjamini–Hochberg family.
For W3/W4, the regressions describe runs or pairs with sampled, adjudicable measurements. They
are not inverse-inclusion-probability-weighted population estimates, and their intervals do not in-
clude a separate model of semantic-judgment error.
Table 12 reports the complete 16-cell atlas. None of the associations survives BH correction at
q < .05. R3–W1, R3–W2, and R3–W4 have nominal p < .05 but each has q ≈ 0.25. We therefore
use the atlas to test for a stable cross-view mapping rather than to declare local nominal associations
as discoveries.
Two supplementary analyses are kept separate from the 16-cell atlas. The first asks whether work-
flow summaries are associated with categorical calibration. It uses Controlled forecasts on frozen
Balanced categorical support, with 42 model–sport–horizon cells for W1–W3 and 21 H2 cells for
W4. Thus, the observations are cell summaries rather than individual runs. ECE follows the con-
struction in Section C.8, and the four Spearman correlations form a separate Benjamini–Hochberg
family.
W3 evidence support has the strongest original association with ECE (ρ = −0.407, q = .030;
Table 14). The dependence checks in Table 15, however, do not establish its robustness. For W3–
ECE, the sport-stratified event-bootstrap 95% interval is [−0.551, 0.062], and the exact model-block
permutation gives p = .505. The correlation remains negative after removing any single model or
horizon, but changes sign when Basketball is excluded. We therefore retain it as a local descriptive
association rather than a robust cross-view finding. The table reports bootstrap and permutation
checks for all four workflow dimensions.
Second, same-event pairwise process-similarity analyses compare planning, query, opened-domain,
and evidence overlap with forecast similarity. The archived mismatch index provides descriptive ex-


                                                  21
Preprint




Table 11: Frozen primitives used in the cross-view coupling atlas. R4 cells are temporal and
therefore use change/H2 workflow primitives rather than purely cross-sectional quantities.
Dim.       Forecast primitive             Workflow primitive(s)
R1         broad forecast quality         W1 pursuit; W2 semantic breadth; final W3/W4 support
R2         categorical sharpness          W1 pursuit; W2 semantic breadth; final W3/W4 support
R3         coherence quality              W1 pursuit; W2 semantic breadth; final W3/W4 support
R4         broad H1 →H2 gain              ∆W1 pursuit; ∆W2 semantic breadth; H2 W3/W4 support



Table 12: Complete Forecast–Workflow association atlas. Coefficients correspond to the frozen
analysis primitives in Table 11. Workflow predictors are standardized within their eligible support;
intervals use event-clustered uncertainty, and q values apply Benjamini–Hochberg correction jointly
across all 16 associations.
Pair           Records          Events                 β          95% CI                      p            q
R1–W1             2137              217         -0.00240          [-0.00748, +0.00269]    0.355        0.745
R1–W2             2318              217         +0.00317          [-0.00193, +0.00827]    0.223        0.658
R1–W3             2179              215         +0.00043          [-0.00363, +0.00448]    0.836        0.910
R1–W4              672              167         -0.00521          [-0.01403, +0.00361]    0.247        0.658
R2–W1             2137              217         +0.00017          [-0.00147, +0.00181]    0.838        0.910
R2–W2             2318              217         +0.00026          [-0.00126, +0.00178]    0.738        0.910
R2–W3             2179              215         +0.00043          [-0.00093, +0.00179]    0.537        0.910
R2–W4              672              167         +0.00106          [-0.00127, +0.00340]    0.373        0.745
R3–W1             2137              217         -0.00106          [-0.00206, -0.00006]    0.038        0.250
R3–W2             2318              217         -0.00108          [-0.00215, -0.00001]    0.049        0.250
R3–W3             2179              215         +0.00005          [-0.00083, +0.00094]    0.910        0.910
R3–W4              672              167         -0.00145          [-0.00288, -0.00001]    0.049        0.250
R4–W1              675              120         -0.00066          [-0.00658, +0.00526]    0.828        0.910
R4–W2              808              120         +0.00524          [-0.00027, +0.01075]    0.063        0.250
R4–W3              772              120         +0.00051          [-0.00400, +0.00501]    0.825        0.910
R4–W4              511              118         -0.00063          [-0.00823, +0.00696]    0.870        0.910



amples of alignment and tension between the two views. Table 13 shows representative mismatches
in both directions: higher forecast quality with weaker measured workflow signals, and lower fore-
cast quality with stronger measured workflow signals. These cases are descriptive and are not used
to estimate population prevalence or define the 16-cell association family.

C.8    R2: C ALIBRATION AND S HARPNESS

For categorical targets, top-label confidence is ci = maxk pik , and correctness indicates whether
the selected top category matches the resolved target. Top-category ties in the main R2 sum-
mary follow the registered category order. The ECE reported in Table 2 uses ten equal-width bins,
[0, .1), . . . , [.8, .9), [.9, 1]. Within each model–sport–setting–horizon–target cell,

                                                 ∑︂ nb
                                      ECE =                |accb − conf b | ,
                                                       n
                                                   b


where nb is the number of forecasts in bin b, accb is their realized top-label accuracy, and conf b
is their mean top-label confidence. The model-level summary reported in Table 2 macro-averages
these cell-level ECE values and multiplies the result by 100.
The separate cross-view calibration analysis in Section C.7 instead pools eligible categorical tar-
gets within Controlled model–sport–horizon cells and retains its frozen right-closed bin convention,
[0, .1], (.1, .2], . . . , (.9, 1]; top-category ties follow the serialized probability-key order used by the
frozen implementation.
For Margin and Total, FIELD reports coverage and width for the submitted central predictive inter-
vals. The 50% interval is [q.25 , q.75 ] and the 80% interval is [q.10 , q.90 ]. Coverage is the fraction


                                                       22
Preprint




Table 13: Illustrative forecast–workflow mismatches from the frozen case index. Cases are de-
scriptive examples selected from the frozen mismatch index and are not used to estimate prevalence.
“High/low forecast” follows the index’s R1 broad-quality classification. W1 is topic-pursuit rate and
W3 is conditional evidence support among substantive sampled semantic units; parentheses report
fully supported / substantive sampled units. Registered start times in UTC uniquely identify the
corresponding events.
Direction          Event / system            Horizon           Forecast signal      Workflow signal
Forecast strong,   Kreisbau Kirchheim        H2                High R1 broad        W1 pursuit = 0.40;
workflow weak      Knights–MHP RIESEN                          quality              W3 support = 0.00
                   Ludwigsburg                                                      (0/1)
                   2026-09-13 13:00 UTC;
                   GPT-5.6-sol
Forecast strong,   Atlanta Braves–Tampa      H2                High R1 broad        W3 support = 0.00
workflow weak      Bay Rays                                    quality              (0/1)
                   2026-09-08 23:15 UTC;
                   Kimi-K3
Workflow strong,   Miami Marlins–New         H2                Low R1 broad quality W1 pursuit = 1.00;
forecast weak      York Mets                                                        W3 support = 1.00
                   2026-09-09 22:40 UTC;                                            (3/3)
                   Qwen3.8-max
Workflow strong,   Al Khaleej–Al Nassr       H1                Low R1 broad quality W1 pursuit = 1.00;
forecast weak      2026-09-12 18:00 UTC;                                            W3 support = 1.00
                   Claude-Opus-5                                                    (6/6)


Table 14: Controlled calibration-cell correlations. ECE is computed over eligible Balanced cate-
gorical predictions pooled within model–sport–horizon cells. W4 is available only at H2 . The four
Spearman correlations form a separate Benjamini–Hochberg family from the 16-cell atlas.
                                Workflow Cells            ρ      p       q
                                W1            42 -0.311       0.045   0.090
                                W2            42 -0.203       0.197   0.263
                                W3            42 -0.407       0.008   0.030
                                W4            21 +0.002       0.993   0.993


of truth-evaluable intervals containing the realized value, including endpoints; width is the upper
quantile minus the lower quantile. These diagnostics do not modify R1 losses.

C.9    R3: F ORECAST C ONSISTENCY

R3 records numerical validity, quantile ordering, and necessary cross-target coherence. For Margin
quantiles {qτj }, a necessary interval for the probability that side a wins is
                                           (︁                        )︁
                                ℓ = max {0} ∪ {1 − τj : qτj > 0} ,                            (13)
                                          (︁                        )︁
                                u = min {1} ∪ {1 − τj : qτj ≤ 0} .                            (14)

FIELD records the Outcome–Margin coherence gap
                                      max{ℓ − pa , 0, pa − u},
and counts a violation only when this gap exceeds 10−12 . This is a necessary coherence diagnostic,
not a reconstructed joint distribution, and it never repairs or rescales the submitted forecast.

C.10    R4: T EMPORAL U PDATING

For a valid matched H1 –H2 target pair,
                                       ∆Ld = LH1 ,d − LH2 ,d ,                                     (15)
so positive values indicate lower realized loss at H2 .


                                                  23
Preprint




Table 15: Dependence sensitivity for workflow–ECE correlations. Intervals use 2,000 sport-
stratified event-cluster bootstrap replicates. Block permutation preserves sport/horizon structure
while permuting model identity globally.
                             Workflow     Bootstrap 95% CI     Block p
                             W1            [−0.476, −0.003]        .816
                             W2            [−0.471, +0.050]        .936
                             W3            [−0.551, +0.062]        .505
                             W4            [−0.375, +0.369]        .991


FIELD reports forecast movement separately from realized improvement. For complete five-target
temporal pairs, the temporal-pair-level normalized update gain is
                             1 ∆LOutcome      1          ∑︂       ∆Ld
                       Gr =                 +                          ,                  (16)
                             3 µref
                                  Outcome     6                   µref
                                                                   d
                                                d∈{Margin,Total,T 1,T 2}

where µref
       d is the frozen reference mean loss for target d on the corresponding Primary truth support.
The model-level R4 summary reported in the main paper is 100 times the macro-averaged Gr .
A valid H2 forecast without a matched H1 remains eligible for its own R1 score but does not con-
tribute to an R4 update pair.

C.11   R ANKING S ENSITIVITY AND P ERFORMANCE P ROFILES

The main aggregation weights are frozen before result analysis. We examine how the model ordering
changes with analysis support, facet weights, reference normalization, and sport composition, while
retaining the main shared-support comparison.
Changing analysis support from Primary to availability-balanced yields highly concordant rankings
(Spearman ρ = 0.964), with only GPT and DeepSeek exchanging positions.
For facet weighting on the frozen Balanced population, we give the emphasized facet weight 0.50
and each remaining facet weight 0.25. Outcome-heavy, Distribution-heavy, and Trajectory-heavy
aggregation all preserve the complete seven-model ordering under equal facet weights (Spearman
ρ = 1.000 in each case).
A reference-free aggregation of within-cell raw-loss ranks also agrees closely with the formal rank-
ing (ρ = 0.964), with only GPT and Grok exchanging positions.
For sport composition, we omit one sport at a time from the same Balanced population. Relative
to the full three-sport ranking, Spearman correlations are 0.857 without Football, 0.857 without
Basketball, and 0.964 without Baseball. DeepSeek leads when Basketball is removed; Gemini leads
under the other two exclusions. High overall rank concordance therefore coexists with a change in
the leading model.
To assess sensitivity to the small basketball sample without discarding any sport, we also reweight
the three sports proportionally to their Balanced event union counts (126 football, 18 basketball,
and 82 baseball events); this event-count-weighted aggregation preserves the complete seven-system
rank ordering (Gemini > Kimi > DeepSeek > GPT > Grok > Claude > Qwen). Within Section 4.3,
excluding Basketball preserves the positive trajectory–Outcome quality association (H1 : β = 0.158,
95% CI [0.100, 0.217]; H2 : β = 0.166, 95% CI [0.118, 0.215]).

Evidence for cross-sport and calibration trends. Tables 16 and 17 report the complete model-
level profiles underlying the 21/21 cross-sport pattern and the 14/14 calibration pattern summarized
in Section 4.2.

C.12   C OMPETITION -M ATCHED H ISTORICAL R EFERENCE S ENSITIVITY

To examine whether the endpoint-heavy pattern in Section 4.2 is an artifact of cross-competition
reference normalization, we hold all model forecasts and resolved truth fixed and substitute
competition-matched historical references where reconstructable (Table 18).


                                                24
Preprint




Table 16: Cross-sport reference-relative score profiles on shared valid support. Each row
equally averages the two settings and horizons. Outcome exceeds both Distribution and Trajectory,
and Margin exceeds Total, in all 21 model–sport rows.
Model                  Sport            Outcome           Distrib.     Traj.       Margin         Total
Gemini-3.8-flash       Football            12.27           10.79       8.20            18.76      2.82
Gemini-3.8-flash       Basketball          65.07           22.23      16.11            35.23      9.22
Gemini-3.8-flash       Baseball             8.54            1.56       0.23             6.52     -3.41
Kimi-K3                Football            13.24           11.37       8.33            19.41      3.33
Kimi-K3                Basketball          56.91           22.94      19.13            34.56     11.31
Kimi-K3                Baseball             7.29           -0.22       0.02             5.95     -6.39
DeepSeek-v4-pro        Football            13.22           10.39       8.94            19.20      1.58
DeepSeek-v4-pro        Basketball          52.16           19.98      16.73            30.68      9.28
DeepSeek-v4-pro        Baseball             7.93            0.35       1.19             6.79     -6.10
GPT-5.6-sol            Football            13.50            8.53       7.82            17.01      0.05
GPT-5.6-sol            Basketball          52.95           21.42      19.07            32.93      9.91
GPT-5.6-sol            Baseball             6.53            0.93      -0.08             4.91     -3.04
Grok-4.6               Football            12.29            8.26       7.81            16.58     -0.05
Grok-4.6               Basketball          52.38           22.49      17.22            36.31      8.67
Grok-4.6               Baseball             7.94            0.27       1.31             6.59     -6.05
Claude-Opus-5          Football            12.22            6.66       6.01            16.64     -3.32
Claude-Opus-5          Basketball          51.84           17.32      13.30            27.64      6.99
Claude-Opus-5          Baseball             9.43           -1.06       0.35             6.06     -8.19
Qwen3.8-max            Football            10.83            7.83       5.51            17.55     -1.88
Qwen3.8-max            Basketball          49.78           13.82      15.84            25.86      1.77
Qwen3.8-max            Baseball             6.30            0.04      -3.79             5.13     -5.06


Table 17: Categorical calibration profiles. Entries are percentages and macro-average the eligible
sport–horizon–target cells within each model and setting on Primary valid-target support. Accuracy
exceeds mean confidence in all 14 rows. ECE is the average of cell-level ECE values.
Model                     Setting            Accuracy (%)            Confidence (%)            ECE (%)
Gemini-3.8-flash          Native                        63.20                  57.08             12.66
Gemini-3.8-flash          Controlled                    61.56                  56.51             11.49
Kimi-K3                   Native                        60.97                  57.66              9.66
Kimi-K3                   Controlled                    62.19                  57.61             10.96
DeepSeek-v4-pro           Native                        59.56                  57.44              7.83
DeepSeek-v4-pro           Controlled                    61.47                  57.35              9.02
GPT-5.6-sol               Native                        62.63                  56.91             12.10
GPT-5.6-sol               Controlled                    62.66                  56.14             11.92
Grok-4.6                  Native                        59.99                  55.63              9.73
Grok-4.6                  Controlled                    62.48                  55.78             11.65
Claude-Opus-5             Native                        56.39                  54.65             10.03
Claude-Opus-5             Controlled                    60.19                  55.41             12.08
Qwen3.8-max               Native                        58.13                  53.79              9.20
Qwen3.8-max               Controlled                    59.97                  55.22             10.97


First, across the 48 original-cohort football matches from five major European leagues covered by
2025/26 league-matched historical records (excluding T 1, which lacks historical ground truth in
that source), Outcome maintains a higher point estimate than Distribution (13.38 vs. 8.88; paired
difference +4.50, 95% CI [−3.58, +13.66]), though per-league magnitudes vary and the paired in-
terval spans zero. Second, constructing competition-matched historical references for the 18 origi-
nal basketball matches yields pooled diagnostic scores of 42.85 for Outcome, 10.22 for Distribution,
and 17.89 for Match Trajectory, preserving the Outcome-over-Distribution ordering while reflecting
small-sample tournament heterogeneity. Third, on a separate 25-match prospective Live NBA cohort
normalized against 1,230 historical NBA games, Outcome exceeds Distribution by +19.35 points at
H1 (95% CI [+8.39, +28.45]) and +12.59 points at H2 ([+0.80, +23.74]). On that same Live NBA
cohort, all six main paired comparisons against a historical team-strength baseline include zero, re-
inforcing that historical references serve as fixed normalization scales rather than state-of-the-art
competitive forecasters.


                                                   25
Preprint




Table 18: Sensitivity to competition-matched historical references. All analyses hold model
predictions and resolved outcomes fixed while replacing the frozen reference baseline. The 25-
match Live NBA cohort is an independent prospective evaluation set rather than a rescoring of the
original 18 basketball matches.
Evaluation subset                           Events Outcome Distrib. Notes / Paired Outcome−Distrib.
Original European football (5 leagues)         48      13.38    8.88   +4.50 ([−3.58, +13.66]); T 1 unavailable
Original basketball (competition-matched)      18      42.85   10.22   Trajectory = 17.89; small-sample diagnostic
Separate prospective Live NBA (H1 )            25         —       —    Paired diff. +19.35 ([+8.39, +28.45])
Separate prospective Live NBA (H2 )            25         —       —    Paired diff. +12.59 ([+0.80, +23.74])



Table 19: Conditional detection sensitivity across simulated single- and multi-signal scenarios.
Simulated under the observed support, fixed-effect structure, event-cluster wild-sign resampling, and
joint 16-test Benjamini–Hochberg correction (sourced from POWER GRID THRESHOLDS.csv).
Thresholds reflect conditional simulation sensitivity rather than unconditional minimum detectable
effects across all possible alternatives.
           Simulation scenario      Target / Pair    Injected effect threshold   Detection rate (%)
           group R1 W1 W4              R1–W 1        0.006482970415445083                80.43
           group R1 W1 W4              R1–W 2        0.006505247337274155                86.87
           group R1 W1 W4              R1–W 3        0.007241513663323427                84.27
           group R1 W1 W4              R1–W 4         0.01575083416594967                 83.7
           single R1 W4                R1–W 4        0.018000953332513905                85.17



C.13     C ONDITIONAL D ETECTION S ENSITIVITY FOR THE F ORECAST–W ORKFLOW ATLAS

Because none of the 16 pre-specified R1–R4 × W1–W4 regressions passes Benjamini–Hochberg
correction at q < .05 (Table 12), we conduct an event-clustered wild-sign simulation under the
exact observed support, fixed-effect specification, and joint 16-test multiplicity correction to charac-
terize conditional detection sensitivity. Under a single-signal alternative on the R1–W4 pairing (672
records across 167 events; observed β = −0.00521, 95% CI [−0.01403, +0.00361]), an injected
effect of approximately 0.018 R1 quality units per standard deviation of W4 achieves roughly 85%
detection probability (84.8% under Bonferroni). This quantifies the effect scale detectable on the
present support without implying mathematical proof of independence below that threshold.

D      W ORKFLOW D IAGNOSTIC RUBRICS AND VALIDATION

D.1    O BSERVABILITY BOUNDARY

FIELD evaluates only workflow artifacts exposed at the system boundary. Controlled runs provide
public planning text, explicit search queries, source-opening actions, delivered content, source iden-
tifiers, and retrieval status. Native runs contribute only material that the provider actually exposes
through its interface. Opaque internal tool use and private reasoning are never reconstructed.
For every extracted workflow unit, FIELD retains the exact public candidate span and the exact
archived evidence material that was visible at prediction time. An H1 fragment may enter an H2
W4 record only if that literal archived material was actually carried forward.

D.2    W1 AND W2: O BSERVABLE W ORKFLOW T RACES

W1 Information Needs measures whether publicly stated information needs are followed by ob-
servable retrieval actions. The frozen implementation maps declared needs and later actions to a
topic vocabulary using lexical matching, then computes pursuit over distinct declared topics within
each run. This measures observable follow-through, not the quality of the plan or the success of
retrieval; neither need counts nor planning verbosity is scored as planning quality.
W2 Information Retrieval describes exposed retrieval activity: search queries, page opens, deliv-
ered pages, source identifiers, outcomes, failures, and truncation. The main table reports requested


                                                       26
Preprint




queries per run. The cross-view analyses use a separate query-topic breadth feature, whose topic
system is distinct from the W1 vocabulary. These quantities describe different aspects of retrieval,
and larger values are not automatically better.


D.3   W3 AND W4: S AMPLED AUTOMATED S EMANTIC E VIDENCE E VALUATION

W3 Evidence Support evaluates externally checkable factual claims in the public forecasting
record. W4 Revision Support evaluates the stated factual basis for changing or retaining a forecast
from H1 to H2 . W4 may use only evidence literally carried from H1 and evidence newly observed at
H2 ; it does not evaluate whether the resulting probability update was numerically beneficial, which
belongs to R4.
Candidate spans come from a frozen extraction frame constructed from Gemini and Luna parser
outputs. Subsequent source binding, duplicate resolution, eligibility filtering, and sampling are
deterministic, retaining prediction-time material with auditable archive provenance.
We evaluate a fixed 30% stratified sample of the source-verifiable observable Controlled frame.
Sampling is frozen before semantic judging within model × sport × dimension (W3/W4) strata.
Each stratum records its population size N , sample size n, inclusion probability n/N , and survey
weight w = N/n.
The sample contains 20,527 semantic units: 20,481 receive technically valid judgments, and 46
remain technical failures. These failures stay explicit in coverage accounting and are neither imputed
nor replaced by a new sample.
A fixed Gemini-3.8-flash evaluator judges each sampled span against its archived prediction-time
evidence under a frozen prompt. Its inputs exclude realized match outcomes, forecast losses, model
ranks, post-event web evidence, and private reasoning. It returns one of seven labels: S UPPORTED,
PARTIALLY S UPPORTED, C ONTRADICTED, N OT S UPPORTED, U NRESOLVED, U NOBSERVABLE,
or O UT OF S COPE.
A compound span remains one evaluation unit. S UPPORTED requires support for all meaningful
components and qualifiers. PARTIALLY S UPPORTED requires substantive support with an explicit
remaining gap and no contradicted component. C ONTRADICTED requires a contradiction within the
matching scope. N OT S UPPORTED means that a complete observable archive does not support the
claim, not that the claim is false. When the archive is insufficient for that negative judgment, the
label remains U NRESOLVED.
For W4, a substantive label also requires an explicit textual connection to changing or retaining the
H1 forecast.
For a Controlled model m, sport s, and dimension d ∈ {W3, W4}, define the substantive denomi-
nator set S = {S UPPORTED, PARTIALLY S UPPORTED, C ONTRADICTED, N OT S UPPORTED}. The
final conditional support rate is
                                             ∑︁
                                                i w∑︁
                                                   i I[Yi = S UPPORTED ]
                           Support
                            ˆ︂ m,s,d =                                     .                     (17)
                                                       i wi I[Yi ∈ S]


The rate measures full support among units assigned a substantive label. PARTIALLY S UPPORTED
enters the denominator but contributes nothing to the numerator; it is also reported separately. U N -
RESOLVED, U NOBSERVABLE, O UT OF S COPE , and technical failures remain separate coverage
categories rather than zero-valued support judgments.
The model-level values in Table 2 are equal-weight averages of the three sport-level conditional
support rates. All three sports are required, and a sport does not receive more weight because
it has more observable units. Sport-level intervals use the frozen conditional run/W4-pair cluster
bootstrap; the model-level table reports no confidence interval.
Final W3/W4 metrics are reported only for Controlled runs. Native values remain N/A because
provider interfaces do not expose traces in a standardized way, even when some intermediate mate-
rial is visible.


                                                  27
Preprint




Table 20: Human validation of W3/W4 semantic labels. Agreement and macro-F1 use inverse-
inclusion-probability weights from the frozen validation design; intervals use 5,000 stratified owner-
cluster bootstrap replicates. Alpha and Beta remain separate references under the post-inspection
dual-reference amendment.
                   View    Reference   Agreement (95% CI)       Macro-F1 (95% CI)
                   All     Alpha            .906 [.845, .959]      .909 [.821, .956]
                   All     Beta             .895 [.828, .952]      .884 [.772, .943]
                   W3      Alpha            .905 [.836, .964]      .884 [.728, .952]
                   W3      Beta             .901 [.825, .966]      .858 [.673, .946]
                   W4      Alpha            .910 [.829, .976]      .908 [.828, .971]
                   W4      Beta             .850 [.754, .932]      .833 [.724, .922]



D.4   H UMAN VALIDATION OF THE AUTOMATED EVALUATOR

Human validation addresses two questions: whether the automated labels agree with independent
human judgments, and how completely the extraction recovers relevant content from the source
records. The semantic frame contains 168 technically valid W3/W4 units across 42 model × sport
× dimension strata. Its estimates use the inverse-inclusion-probability weights from the frozen
validation design. A separate frame of 168 owners audits extraction completeness and atomicity at
the owner-record level.
For semantic validation, two annotators receive the same de-identified items in different determin-
istic orders and return independent labels. We report results against both references, Alpha and
Beta. This dual-reference approach replaced the original single-adjudicated-gold plan after annota-
tion and preliminary inspection of agreement/results; the amendment was post-inspection and not
preregistered. All disagreements are retained, and neither reference is selected on the basis of more
favorable evaluator performance.
The release pipeline de-identified the annotation packets. No separate attestation was collected
concerning annotators’ use of outside tools or exposure to admin-side answers.

Semantic-label reliability. Alpha and Beta agree on 94.0% of the 168 semantic units, with un-
weighted Cohen’s κ = .883 (95% CI [0.822, 0.939]). Table 20 compares the automated evaluator
with each reference using inverse-inclusion-probability weights from the frozen validation design.
Agreement is 90.6% against Alpha and 89.5% against Beta; weighted macro-F1 is .909 and .884,
respectively. Macro-F1 averages classwise F1 over the union of classes present in the reference or
automated predictions; classes absent from both are omitted. Both references exceed the unchanged
semantic validation thresholds (agreement ≥ .80, macro-F1 ≥ .70, and recall ≥ .50 for every ref-
erence class with at least 10 sampled examples). These results validate semantic labeling on the
sampled frame. Automated atomicity accuracy is not estimable because the direct-judge pipeline
does not produce a frozen atomicity prediction.
The class-level audit is necessarily uneven. S UPPORTED, PARTIALLY S UPPORTED, U NRESOLVED,
and O UT OF S COPE have enough representation for the planned reference-class checks, and both
references meet the recall threshold for classes with n ≥ 10. C ONTRADICTED appears only once in
each human reference, while N OT S UPPORTED and U NOBSERVABLE do not appear in the semantic
sample. We therefore do not infer reliable class-specific performance for those rare or absent la-
bels. Abstention-like labels are retained in the seven-label confusion matrices rather than dropped
to inflate agreement.

Dependence-aware uncertainty. Confidence intervals in this human-validation section use 5,000
percentile bootstrap replicates with seed 20260921. Resampling is stratified by the frozen semantic
strata and performed at the owner-cluster level, carrying together all sampled units belonging to the
same owner; inverse-inclusion-probability weights from the frozen validation design are retained.
Owner-audit intervals analogously resample owner rows within their frozen strata. These are design-
aware bootstrap intervals conditional on the validation sample, not IID-row or exact finite-population
intervals.


                                                 28
Preprint




Extraction completeness and atomicity. The owner audit examines completeness of the extracted
material at the owner-record level. Weighted by inverse inclusion probability, W3 completeness is
83.3% YES (95% CI [77.7, 88.9]), 4.2% NO, 10.9% UNCERTAIN, and 1.7% NO-SOURCE. W4
is less complete: 28.9% YES ([19.6, 38.6]), 52.4% NO ([41.7, 63.1]), and 18.7% UNCERTAIN
([11.1, 27.3]).
These percentages describe owner-level judgments, not the fraction of individual semantic units
omitted. They show that W4 extraction does not recover all observable revision-support objects.
Accordingly, Table 2 measures support conditional on an extracted revision unit receiving a sub-
stantive label in S, rather than coverage of the full revision-support record.
The auxiliary atomicity audit reports weighted YES/UNCERTAIN proportions of 57.9%/40.4% for
W3 and 87.0%/12.6% for W4, with essentially no explicit NO judgments. These are human charac-
terizations of the sampled owner records, not accuracy estimates for an automated atomicity predic-
tor.

D.5    I NDEPENDENT T WO -A NNOTATOR W4 E XTRACTION -S ENSITIVITY AUDIT

To evaluate whether incomplete W4 extraction distorts aggregate revision-support estimates, we
conduct an independent two-annotator audit on 80 H2 owner records spanning 65 events. Note
that the 28.9% YES figure reported in Section D.4 measures the proportion of whole owner records
judged completely extracted with zero omissions, rather than unit-level fact recall.
Across 563 fixed automatically extracted spans, independent human references A and B agree on
532/563 = 94.5% of labels. Among the 169 spans carrying valid archived automated labels,
automated-to-human agreement is 152/169 = 89.9% against A and 158/169 = 93.5% against
B. Both annotators independently confirmed 9 eligible omitted revision reasons occurring within
the exact same 6 owner records. Holding the original extracted spans and human labels fixed and
adding only these confirmed omissions across the 72 owner records with comparable pre- and post-
addition denominators shifts weighted mean W4 from 0.4343 to 0.4432 for reference A (+0.0089,
or +0.89 percentage points) and from 0.4396 to 0.4485 for reference B (+0.0089, or +0.89 percent-
age points; unweighted shift +1.81 percentage points). This audit bounds the impact of confirmed
omissions on sample-level conditional W4 means, while not claiming unconditional total fact recall
or invariance of downstream fixed-effect regressions.

E     E XPLORATORY P ROSPECTIVE STEP S TUDY
E.1   F ROM FIELD ANALYSIS TO STEP

The intervention study translates three observations from the primary evaluation into a structured
forecasting procedure: (i) endpoint quality is associated with trajectory quality; (ii) H2 is a sequen-
tial updating problem; and (iii) evidence gathering does not automatically translate into calibrated
probabilistic judgment.
STEP consists of three components: State/Trajectory modeling, Transition-aware updating, and
Evidence-to-Probability projection.

E.2   S TATE /T RAJECTORY MODELING

Before committing to the final endpoint forecast, S requires a compact event-state representation
covering relative competitive conditions, first-score dynamics, the midpoint state, a main plausible
trajectory, and a credible alternative trajectory. The trajectory is used to inform Outcome, Margin,
and uncertainty rather than as a deterministic rule.

E.3   T RANSITION - AWARE UPDATING

T is applied only at H2 . The forecaster revisits the important premises carried from H1 and classifies
them as still supported, newly resolved or changed, contradicted, or unresolved. It then decides
what additional information, if any, should be retrieved and whether each forecast target should be
retained, increased, decreased, widened, narrowed, or materially revised.


                                                  29
Preprint




Table 21: STEP components and their FIELD motivation. The table summarizes the intervention
logic; detailed instructions follow below.
Comp.              Operation                                    What it changes                                                           FIELD motivation
S                  State/Trajectory                             Represents plausible event states                                         Endpoint quality is associated with
                   modeling                                     and trajectories before endpoint                                          trajectory quality.
                                                                probabilities are finalized.
T                  Transition-aware                             At H2 , revisits earlier premises                                         Short-horizon forecasting is a
                   updating                                     before deciding what to retrieve and                                      sequential refinement problem.
                                                                revise.
EP                 Evidence-to-                                 Connects evidence strength,                                               Observable evidence quality is not
                   Probability                                  conflict, redundancy, and                                                 itself a surrogate for forecast
                   projection                                   uncertainty to                                                            quality.
                                                                probabilities/quantiles.


    A STEP Design Schematic
           Six-model analysis; 68 events
                                                                                                                           B STEP Results
                                                                                                                                  Paired Forecast Score Differences
                       H1 = T − 24h                                           H2 = T − 2h                                  Contrast                              Effect                      Estimate / 95% CI
                            BASE-H1                                                BASE-H2                                 Overall effect                                                    −0.57 [−1.40, 0.28]
    STEP vs BASE                                                                                                           STEP − BASE
                                                  Shared accepted
Overall Intervention                             STEP-H1 forecast
                            STEP-H1                  + context                     STEP-H2                                 H1                                                                −0.61 [−1.50, 0.29]
 H1→H2 chains
                                                                               S    + T + EP           Added               STEP-H1 − BASE-H1
                             S    + EP                                                                 transition-aware
                                                                                                       instruction         H2                                                                −0.52 [−1.46, 0.56]
                                                                                   SEP-H2                                  STEP-H2 − BASE-H2
                                                       Prespecified                S   +   EP
                                                    ablation: 30 events                                                    T ablation
                                                                           No added transition-aware                                                                                         −0.05 [−0.45, 0.34]
                                                                                                                           STEP-H2 − SEP-H2
                                                                                 instruction
    Diagnosis-Guided Components                                                                                                                −1.5    −1.0 −0.5       0     +0.5
                   S — State/Trajectory                T — Transition-Aware                  EP — Evidence-to-                                          Difference in Forecast Score
                   Modeling                                Updating                            Probability Projection
                                                                                                                                   Favors BASE / SEP                                      Favors STEP
                   T1/T2 + main and                    Revisits H1 premises                  Maps evidence to
                   alternative trajectories            before H2 updates                     probabilities and quantiles        95% percentile CI; 2,000 sport-stratified event-cluster bootstrap replicates.
                                                                                                                                           Diagnostic summaries are reported separately.
                       Native / Controlled · Nominally matched model, budgets, targets & scoring.




Figure 4: Prospective STEP study. A, STEP combines State/Trajectory modeling (S), Evidence-
to-Probability projection (EP), and transition-aware updating (T); the pre-specified SEP ablation
removes the added transition-aware instruction at H2 while retaining the accepted STEP-H1 history.
B, paired Forecast Score differences for the overall STEP–BASE effect, the two forecast horizons,
and the pre-specified T ablation. Intervals are 95% percentile bootstrap confidence intervals.


T does not require a categorical reversal and does not prescribe a fixed set of “late” information
categories.

E.4        E VIDENCE - TO -P ROBABILITY PROJECTION

EP asks the forecaster to connect evidence explicitly to the relevant state or target, considering
direction, strength, redundancy, independence, conflicting evidence, and residual uncertainty. Sub-
mitted probabilities and quantiles should reflect this evidence strength and are followed by the same
necessary coherence checks used elsewhere in FIELD.

E.5        E XPERIMENTAL ARMS AND TEMPORAL LINEAGE

The intervention is evaluated prospectively on 68 newly registered events: 30 football, 11 basketball,
and 27 baseball events.
Every event contains parallel BASE and STEP trajectories:
                                                                               BASEH1 → BASEH2 ,
and
                                                                     STEPS+EP
                                                                         H1   → STEPS+T
                                                                                    H2
                                                                                        +EP
                                                                                            .

A pre-specified subset of 30 events additionally includes
                                                                                           SEPS+EP
                                                                                              H2   ,


                                                                                                       30
Preprint




which is required to receive the same accepted STEP-H1 forecast and carried context as the full
STEP-H2 arm when that shared prior is verified; otherwise the corresponding ablation comparison
is not treated as lineage-matched. On verified shared-prior, common-valid support, STEP-H2 versus
SEP-H2 targets the incremental contribution of T after an already treated S + EP history. It does
not separately identify the effects of S and EP.

E.6   O PPORTUNITY PARITY

The intervention design nominally matches forecasting resources across BASE, STEP, and SEP:
model backbone, Native/Controlled definition, five targets, deadlines, output schema, truth defini-
tions, retrieval/context budgets, model-call opportunities, provider routes, retry policy, and scoring
procedure. This design does not imply identical realized provider availability, retrieval delivery, or
prior-context delivery across every run; those quantities are checked from the archived execution
record.
In Controlled runs, STEP changes the instructions used at the existing planning, source-selection,
and finalization stages without adding retrieval rounds. In Native runs, the same forecasting prin-
ciples are incorporated into the provider-native task request without recreating the Controlled agent
graph.

E.7   I NTERVENTION ANALYSIS

The primary intervention endpoint is the paired STEP–BASE difference in Forecast Score on exact
common valid support. The analysis also reports:

       • the H1 effect of S + EP ;
       • the full H2 effect of S + T + EP ;
       • target- and facet-level effects;
       • Native/Controlled and model-level heterogeneity;
       • forecast coverage and execution validity; and
       • the STEP-H2 versus SEP-H2 contrast on the fixed ablation subset.

R2–R4 and W1–W4 are secondary diagnostic and manipulation-check outcomes rather than addi-
tional success criteria. The pre-specified primary endpoint remains the paired Forecast Score dif-
ference. Increases in search volume, plan length, trajectory terminology, or forecast movement are
interpreted only as descriptive consequences of the intervention.
For each contrast, we first score both arms on their exact common-valid target support using the
frozen target–facet–horizon–sport–setting aggregation. We then compute a score difference for each
model and average those differences equally across the six analyzable models to obtain the panel
estimate.
Intervals use 2,000 sport-stratified event-cluster bootstrap replicates with seed 20260909; all
paired records from a sampled event move together. Only the overall STEP–BASE endpoint is
confirmatory. Intervals for secondary contrasts are pointwise and are not adjusted for multiple com-
parisons.

E.8   STEP RESULT SCOPE , HETEROGENEITY, AND MANIPULATION CHECKS

Analysis population and execution scope. The six models included in the formal STEP ef-
fect analysis are GPT-5.6-sol, Gemini-3.8-flash, Grok-4.6, Qwen3.8-max, DeepSeek-v4-pro, and
Claude-Opus-5. Kimi-K3 was excluded from STEP effect estimation under a scope decision fixed
before effect analysis: provider/route failures prevented the intended two-horizon intervention from
being realized on comparable support. No H1 -only, Controlled-only, pooled, or model-specific Kimi
estimate is included. This restriction applies only to the intervention study and does not modify the
primary FIELD evaluation.
The STEP–BASE primary analysis uses exact event–model–setting–horizon– target common sup-
port and the same frozen scoring/reference hierarchy as the primary FIELD evaluation. The pre-


                                                 31
Preprint




Table 22: Prospective STEP effect decomposition. Panel A reports aggregate contrasts in Forecast
Score. Panel B reports the complete panel-level facet and target decomposition using reference-
relative score differences. Positive values favor STEP; negative values favor BASE or SEP in the
corresponding contrast. Only the overall STEP–BASE contrast is the pre-specified primary end-
point. Secondary intervals are pointwise 95% percentile bootstrap intervals without multiplicity
adjustment.
                                   Panel A: Aggregate contrasts
Contrast                                     ∆ Forecast Score                         95% CI
STEP–BASE overall                                         -0.57                       [-1.40, +0.28]
  H1                                                      -0.61                       [-1.50, +0.29]
  H2                                                      -0.52                       [-1.46, +0.56]
  Native                                                  -0.22                       [-1.43, +0.93]
  Controlled                                              -0.91                       [-2.44, +0.82]
STEP–SEP H2 overall                                       -0.05                       [-0.45, +0.34]

                              Panel B: Facet and target decomposition
Metric              STEP–BASE            95% CI                   STEP–SEP H2         95% CI
Outcome                   -0.11          [-1.52, +1.32]                 -0.76         [-1.49, -0.11]
Distribution              -0.72          [-1.81, +0.58]                 +0.56         [-0.18, +1.24]
Trajectory                -0.87          [-1.87, +0.06]                 +0.06         [-0.35, +0.43]
Margin                    -0.50          [-1.76, +1.01]                 -0.35         [-1.45, +0.60]
Total                     -0.95          [-2.58, +0.84]                 +1.46         [+0.51, +2.48]
T1                        +0.03          [-1.51, +1.43]                 -0.22         [-0.72, +0.35]
T2                        -1.76          [-3.05, -0.57]                 +0.34         [-0.32, +0.92]



specified overall estimate is −0.5676 Forecast Score points with 95% CI [−1.3953, 0.2777] across
68 events and 8,095 paired target positions. H1 and H2 estimates are −0.6140 ([−1.5016, 0.2900])
and −0.5212 ([−1.4591, 0.5574]), respectively. The fixed 30-event STEP–SEP H2 ablation is
−0.0456 ([−0.4500, 0.3373]).

Exploratory responder stability. Event-level gains are exploratory summaries derived from the
frozen paired support and are not additive components of the primary estimator. The 59 events with
complete event-level gains each contain all 120 paired positions across six models, two settings,
two horizons, and five targets; the remaining nine events retain partial paired support and remain
included in the 68-event primary analysis. Among the 59 complete events, 28 gains are positive
and 31 are negative. H1 and H2 gains have Spearman ρ ≈ 0.63; 42/59 events retain the same sign,
and 20/28 positive-gain events are positive at both horizons. Leave-one-event-out primary estimates
range from approximately −0.66 to −0.34, so removing any single event does not reverse the sign
of the primary estimate.
The setting comparison is exploratory. On each setting’s own evaluable support, the median event-
level gain is about +0.53 for Native (n = 64) and −0.77 for Controlled (n = 63). On the 59 events
jointly evaluable in both settings, the Native median is +0.21, and Native exceeds Controlled for
38/59 events. These setting-specific summaries use different evaluable supports and are reported
separately; no ex-ante responder model is estimated.

Frozen diagnostic checks. The forecast diagnostics capture different changes under STEP. R2
uses the primary FIELD evaluation’s cell-level calibration definition. Averaged across six models
and both settings, categorical accuracy rises from 0.5729 to 0.5778, but ECE also rises from 0.1497
to 0.1578 and mean Brier loss from 0.2540 to 0.2557. Thus, the small accuracy increase is not
accompanied by improved calibration.
R3 shows modestly better coherence: the violation rate falls from 0.0562 to 0.0525 and the coher-
ence gap from 0.00245 to 0.00183. R4 uses verified delivered own-arm H1 → H2 lineages with
the unchanged reference normalization. Its pooled descriptive mean difference in five-target update
gain is near zero (4.2 × 10−5 ), combining opposite setting directions (Native +0.00429, Controlled
−0.00422). These R3/R4 summaries are descriptive diagnostics, not causal mediation estimates.


                                                  32
Preprint




For Controlled traces, mean W1 topic pursuit falls from 0.7753 to 0.7444 and declared W2 search
requests from 10.69 to 10.52. These are changes in observable behavior, not improvements or
failures by definition: neither measure is intrinsically ordered. In particular, the intervention does
not increase average declared search volume on this support.


W3/W4 applicability. STEP shares the primary evaluation’s fixed Gemini semantic judge,
prompt, and schema validator. Candidate extraction has a different provenance: STEP uses Gemini
only, whereas the primary frame includes Gemini and Luna outputs. STEP contains 10,540 sampled
units, with 10,528 technically valid judgments and 12 residual technical failures.
These judgments support descriptive W3/W4 summaries for each arm. BASE, STEP, and SEP
were sampled independently, and no paired semantic effect estimator with a fixed aggregation and
weighting rule was specified. BASE–STEP and STEP–SEP W3/W4 effects therefore remain N OT
E STIMABLE.


E.9   R ESPONSE PATTERNS AND ILLUSTRATIVE INTERVENTION CASES

The population-level results above average over substantial event-level heterogeneity. We therefore
provide two complementary descriptive views. First, we summarize recurrent response patterns on
the frozen event-level responder table. Second, we inspect a small set of positive and negative cases
to illustrate how the same structured intervention can either improve or degrade forecasts. These
cases are selected post hoc for complete support and strong cross-model sign consistency, not for
population inference, and they do not define a deployable responder rule.


Recurring positive responses. Positive responses recur across models as well as horizons. Of the
28 positive-gain events described above, 20 improve for at least four of the six analyzable models.
These events span all three sports: 11 football, 3 basketball, and 6 baseball events. Together with
the temporal patterns reported above, this shows that observed gains are not confined to one model,
sport, or forecasting cutoff. The pattern remains exploratory and does not identify in advance which
events will benefit.


Negative-response forensics. The 31 negative-gain events also show recurrent degradation.
Twenty-two are negative at both horizons; Controlled response is negative at H1 for 28/31 and
at H2 for 27/31. In the pooled event-weighted summary, BASE Outcome top-label accuracy is
0.620 for negative-gain events versus 0.485 for positive-gain events. After STEP, negative-gain
events more often change a correct Outcome label to an incorrect one than repair an incorrect label
(4.44% vs. 1.88%), whereas positive-gain events show the reverse pattern (1.94% vs. 4.32%). The
50% predictive-interval coverage changes by −1.68 and +2.98 percentage points, respectively. In
Controlled runs, negative-gain events also lose more opened sources (−0.39 per run on average)
and successful observations (−0.54) than positive-gain events (−0.13 and −0.16). Because these
groups are defined by observed STEP–BASE gains, these post-hoc profiles are descriptive. They
are compatible with misdirected refinement or scaffold interference, but do not establish a causal
mechanism or a prospective rule for identifying which events will benefit from STEP.


Interpretation. The positive cases illustrate that the FIELD-derived intervention can improve
forecasts across different sports, horizons, and models, sometimes alongside better quantitative
placement or richer realized evidence use. The negative cases show why the same structure should
not be interpreted as a universal recipe: explicit re-representation and re-projection can perturb an
already strong forecast, concentrate probability around a worse center, or interact poorly with an
existing forecasting scaffold. The case evidence therefore supports a conservative interpretation
of STEP: FIELD-derived insights can be operationally useful, but their application should remain
modular, prospectively evaluated, and sensitive to the surrounding forecasting process.


                                                 33
Preprint




Table 23: Illustrative positive and negative STEP cases. Event gains aggregate the frozen event-
level STEP–BASE response across models, settings, horizons, and targets. Cases are descriptive
examples selected for complete support and cross-model consistency. Registered start times in UTC
uniquely identify the corresponding events.
Event / registered start    Gain Models Response pattern             Illustrative forecast/process change
                                 +
ADO Den Haag–SC            +3.98 5/6     Positive at both            Controlled runs show slightly more
Cambuur                                  horizons and both           opened/successfully observed
Football; 2026-09-19                     settings; all five target   evidence; mean q.50 absolute error
14:30 UTC                                gains are positive.         improves for Margin (0.33 → 0.21)
                                                                     and Total (1.04 → 0.96).
Cleveland                  +2.67 6/6     Positive at both            Mean probability on the realized
Guardians–Athletics                      horizons and both           Outcome rises from 0.618 to 0.632;
Baseball; 2026-09-19                     settings; all five target   Controlled runs add 1.42 successful
22:10 UTC                                gains are positive.         observations per run on average.
FC Bayern München–1.      −5.53 0/6     Negative at both            BASE assigns 0.848 probability to the
FC Union Berlin                          horizons and both           realized Outcome; STEP lowers it to
Football; 2026-09-18                     settings; all five target   0.835, while mean q.50 absolute error
18:30 UTC                                gains are negative.         worsens for Margin (4.42 → 4.88) and
                                                                     Total (3.08 → 3.42).
Valencia Basket–FC         −4.66 1/6     Negative at both            Mean probability on the realized
Barcelona                                horizons and both           Outcome falls from 0.540 to 0.509 and
Basketball; 2026-09-19                   settings; strongest         top-label accuracy from 0.667 to
19:00 UTC                                losses appear in            0.500; Controlled runs open 1.67
                                         Outcome and T2.             fewer sources per run on average.



F     S UBSEQUENT 62-E VENT P ROSPECTIVE C OHORT: R EPLICATION AND
      TRAJ/STEP E VALUATION

F.1   C OHORT D ESIGN , E LIGIBILITY, AND P OOLED S UMMARY S PECIFICATION

To evaluate FIELD’s continuing prospective operation and test whether trajectory-focused prompt-
ing improves forecasts, we registered an independent prospective cohort of 62 events (22 football,
20 basketball, and 20 baseball, including 17 pre-event authorized same-category schedule replace-
ments). Across nine logged models, the cohort comprises 6, 696 registered run opportunities and
6, 565 strictly qualified five-target forecasts (3, 311 at H1 and 3, 254 at H2 ), with incomplete or
invalid runs retained in availability accounting rather than imputed.
Consistent with the primary intervention study (Appendix E), we evaluate the six analyzable mod-
els (GPT-5.6-sol, Gemini-3.8-flash, Grok-4.6, Qwen3.8-max, DeepSeek-v4-pro, and Claude-Opus-
5) across three arms under matched budgets and horizons: unchanged BASE, a trajectory-only
prompt (TRAJ, applying component S without EP or T), and full STEP. We report a supplemen-
tary, post-hoc cross-execution-stratum pooled summary restricted to the exact intersection of 7, 232
strict common-support event–model–setting–horizon–target positions (21, 696 target-level predic-
tions across all 62 events, out of 7, 440 theoretical six-model positions). Sports are weighted pro-
portionally to their event counts (22/62 football, 20/62 basketball, 20/62 baseball), while models,
settings (Native/Controlled), and horizons (H1 /H2 ) are equally weighted under the standard five-
target hierarchy (1/3 Outcome, 1/6 each for Margin, Total, T 1, and T 2). Confidence intervals use
10, 000 sport-stratified event-cluster bootstrap replicates (seed=20261107).

F.2   R ESULTS , E XECUTION S ENSITIVITY, AND O BSERVATIONAL R EPLICATION

As summarized in Table 24, pooled point estimates favor both structured variants over BASE
(TRAJ − BASE = +0.1674; STEP − BASE = +0.5619), but all paired confidence intervals include
zero, providing no confirmatory evidence of an average score gain. Excluding emergency-window
records or special Gemini Native search-wiring records leaves the STEP − BASE point estimate
virtually unchanged (+0.5619 → +0.5720).


                                                  34
Preprint




Table 24: Supplementary 62-event prospective cohort: pooled Forecast Score and execution-
sensitivity checks. Evaluated across the six-model panel on 7, 232 strict common-support target
positions with event-count-proportional sport weights (22/62, 20/62, 20/62) and 10, 000 sport-
stratified event-cluster bootstrap replicates.
Metric / Sensitivity specification               Estimate             95% CI 97.5% CI / Notes
BASE Forecast Score                                  5.84 [−0.83, +11.65] Unchanged baseline arm
TRAJ Forecast Score                                  6.01 [−0.46, +11.65] Trajectory-only instruction (S)
STEP Forecast Score                                  6.40 [+0.03, +12.07] Full STEP instruction (S+EP / S+T+EP)
TRAJ − BASE                                        +0.17      [−0.91, +1.31] 97.5% CI [−1.07, +1.47]
STEP − BASE                                        +0.56      [−0.52, +1.71] 97.5% CI [−0.69, +1.88]
STEP − TRAJ                                        +0.39      [−0.52, +1.26] Exploratory bundled difference
STEP − BASE (excl. emergency-window records)       +0.56                  — Exact point estimate +0.5635
STEP − BASE (excl. Gemini Native search-wire)      +0.57                  — Exact point estimate +0.5704
STEP − BASE (excl. both record subsets)            +0.57                  — Exact point estimate +0.5720



Table 25: Trajectory–Outcome quality associations in untreated H1 BASE records (62-event
cohort). Fixed-effects regressions include event, model, and setting fixed effects with event-
clustered 95% confidence intervals across the three eligible audit-defined execution subsets (60
events total).
                  Eligible execution subset     Events      Records    β per SD       95% CI
                  Subset 1                          17          102     +0.118     [0.044, 0.192]
                  Subset 2                          24          144     +0.267     [0.171, 0.363]
                  Subset 3                          19          114     +0.482     [0.381, 0.584]



Within untreated H1 BASE records on this new cohort, standardized trajectory quality again exhibits
a positive fixed-effects association with Outcome quality across all three eligible audit-defined ex-
ecution subsets of the six-model panel (60 total events across the three subsets; Table 25). While
TRAJ visibly increases trajectory-oriented retrieval actions, these manipulation shifts do not yield
a statistically decisive average reduction in Outcome loss.

G     I NDEPENDENT 33-E VENT T WO -S TAGE P ROCESS E XPLORATION

G.1     T WO -S TAGE C OMMITMENT P ROTOCOL

To isolate whether explicitly committing to intermediate trajectory and first-score predictions before
final endpoint judgment improves accuracy, we conducted a separate prospective exploration on 33
events (17 NBA basketball and 16 baseball) across three original models (GPT-5.6-sol, Gemini-
3.8-flash, and Claude-Opus-5) in the Controlled setting at H1 (99 matched event–model pairs;
198 final forecasts; 297 evaluable target pairs). Within each event–model pair, both arms share
identical frozen external retrieval evidence and matched two-stage call budgets, with 198/198 Stage-
2 artifact deliveries verified. In GENERAL, Stage 1 produces an unconstrained analysis memo
before Stage 2 submits the final forecast. In PROCESS, Stage 1 explicitly commits to and locks
T 1/T 2 probabilities alongside primary and alternative game trajectories, which are then passed as a
frozen artifact before the Stage-2 endpoint forecast is submitted.

G.2     O UTCOME AND S CORE -D ISTRIBUTION R ESULTS

The primary pre-committed endpoint is Outcome half-Brier loss (lower is better), averaged
equally across the three models and two sports with 10, 000 sport-stratified event-cluster boot-
strap replicates (seed=20261109). Mean Outcome half-Brier loss is 0.2316 for GENERAL
versus 0.2285 for PROCESS, yielding a favorable point-estimate reduction of +0.00316 (95% CI
[−0.00446, +0.01126]) whose confidence interval spans zero (Table 26). Descriptive splits show
small positive point-estimate reductions in both sports (+0.00385 in basketball; +0.00248 in base-
ball) and all three models (+0.00540 for GPT-5.6-sol; +0.00355 for Gemini-3.8-flash; +0.00053
for Claude-Opus-5).


                                                         35
Preprint




Table 26: Independent 33-event matched two-stage exploration (GENERAL vs. PROCESS).
Controlled setting at H1 across 99 matched event–model pairs (17 NBA, 16 baseball; three models)
sharing frozen retrieval evidence. Positive GENERAL − PROCESS values indicate lower loss for
PROCESS.
Target / Metric        Scope                         Pairs GENERAL PROCESS GENERAL − PROCESS
Outcome (half-Brier ↓) Overall (equal sport/model)    99        0.2316   0.2285 +0.00316 ([−0.00446, +0.01126])
Outcome (half-Brier ↓) Basketball (NBA, 17 events)    51        0.1980   0.1941 +0.00385 (descriptive)
Outcome (half-Brier ↓) Baseball (16 events)           48        0.2653   0.2628 +0.00248 (descriptive)
Margin (WIS ↓)         Basketball (native points)     51        10.304   10.725   −0.421 (descriptive)
Margin (WIS ↓)         Baseball (native runs)         48         2.375    2.452   −0.077 (descriptive)
Total (WIS ↓)          Basketball (native points)     51         8.085    8.250   −0.165 (descriptive)
Total (WIS ↓)          Baseball (native runs)         48         1.755    1.761   −0.006 (descriptive)



However, secondary Margin and Total WIS losses (reported in native sport units without cross-
sport pooling) do not show parallel improvements, with PROCESS exhibiting slightly higher mean
WIS across all four sport–target combinations. Because post-event T 1/T 2 ground truth and W3/W4
semantic judging were not collected for this separate experiment, these results are reported strictly
as an exploratory probe of observable two-stage submission order rather than a five-target Forecast
Score comparison or evidence of latent reasoning order.




                                                           36
