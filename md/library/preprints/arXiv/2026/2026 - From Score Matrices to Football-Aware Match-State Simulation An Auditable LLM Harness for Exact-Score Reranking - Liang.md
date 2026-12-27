<!-- source: library/preprints/arXiv/2026/2026 - From Score Matrices to Football-Aware Match-State Simulation An Auditable LLM Harness for Exact-Score Reranking - Liang.pdf -->
<!-- item: https://arxiv.org/abs/2608.05030 -->
<!-- authors: Shaopeng Liang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# From Score Matrices to Football-Aware Match-State Simulation: An Auditable LLM Harness for Exact-Score Reranking

                                               From Score Matrices to Football-Aware Match-State
                                                                   Simulation:
                                                  An Auditable LLM Harness for Exact-Score Reranking
                                                                                             Shaopeng Liang
                                                                                           Independent Researcher

                                                                                              5 August 2026


                                        Abstract                                                             does and does not improve score selection.


                                        Football score forecasting has a useful statistical core and a       1    Introduction
                                        difficult contextual edge. Dynamic Poisson-family models
                                        understand statistical regularities: they estimate current
arXiv:2608.05030v1 [cs.AI] 5 Aug 2026




                                                                                                             Association-football forecasts have unusually high out-
                                        strength, expected goals, and coherent score probabilities.          come entropy. A small number of goals, correlated low-
                                        They do not, by themselves, understand football in the               score outcomes, and match-state feedback make exact-
                                        semantic sense of roles, tactical matchups, motivation, or           score prediction especially brittle. Poisson and Dixon–
                                        the way a first goal changes behaviour. Large language               Coles models remain attractive because they produce a
                                        models (LLMs) can reason about those concepts, yet they              complete, internally consistent score distribution rather
                                        are neither calibrated probability engines nor guaranteed            than only a label [1]. Dynamic weighting and time depre-
                                        elite football experts. We therefore treat complementar-             ciation help those models reflect current team strength [4].
                                        ity, rather than replacement, as the modeling premise.               Recent distribution-first work similarly argues for predict-
                                        This paper documents four major system iterations. V1                ing the mechanisms that generate scores—for example
                                        is a dynamic score-driven Dixon–Coles baseline. V2 in-               shot quantity and quality—before simulating outcomes
                                        serts an LLM residual between two mathematical layers                [5].
                                        and maps contextual ratings back into λ. V3 replaces                    The missing layer is often not another generic tabular
                                        scalar correction with three explicit goal-by-goal simula-           model. Shortly before kickoff, an analyst wants to inter-
                                        tions over a frozen score-candidate set. V4 adds shared              pret whether a reported absence is structurally important,
                                        first-breakthrough and post-goal cascade judgments, time-            whether a replacement changes ball progression or rest
                                        aware stopping, and deterministic tail candidates. The               defence, whether a particular winger-fullback matchup is
                                        information harness defines every input field, supplies pre-         repeatable, and whether the match incentives favour risk
                                        match evidence, and constrains the LLM to an auditable               or control. These are relational, contextual judgments.
                                        reasoning route.                                                     An LLM has broad football knowledge and general rea-
                                           On an interim chronological replay of the first 150               soning ability, but it should not be presumed to possess
                                        matches of the 2025–26 English Premier League, V1 score-             the consistent specialist judgment of an elite coach, scout,
                                        matrix ordering achieved 10.0% Top-1 and 26.7% Top-                  or analyst. The harness is therefore not a passive prompt
                                        3 exact-score accuracy. V3 reached 12.0% and 30.0%;                  wrapper: it supplies definitions, reference frames, struc-
                                        V4 reached 14.7% and 30.7%. V4 increased candidate                   tured team and player evidence, uncertainty cues, and a
                                        coverage from 77.3% to 84.7%, but no newly added tail                required reasoning route. It turns two incomplete compo-
                                        candidate became an exact Top-3 hit. The LLM ranking                 nents into a new system-level forecaster. A new generation
                                        versions did not emit normalized probabilities, so proper            of football benchmarks has begun evaluating LLMs and
                                        scoring rules cannot be computed for them; V1’s native               research agents under pre-match evidence constraints [6].
                                        1X2 distribution achieved 0.9878 log loss, 0.5870 Brier              However, letting an LLM freely predict a score introduces
                                        score, 0.2095 ranked probability score, and 53.3% argmax             three problems: numerical priors can be ignored, explana-
                                        accuracy on the same slice. These results are exploratory            tions can be post-hoc, and historical simulations can leak
                                        rather than a claim of state-of-the-art performance: the             results.
                                        slice informed model development, and input isolation                   This work asks a narrower question:
                                        cannot rule out outcome knowledge in a closed-weight
                                        LLM. The main contribution is therefore an auditable                     Can an LLM add useful, auditable match-
                                        architecture, four clearly separated design iterations, and              mechanism reasoning while remaining subordi-
                                        negative findings that clarify where football simulation                 nate to a frozen probabilistic score prior?


                                                                                                         1

   The project reached its current form through four major        strained model knowledge, we study how an LLM can
iterations and two interface changes. V1 was purely math-         be inserted after a score-distribution model under a fixed
ematical. V2 used a “mathematics + LLM + mathematics”             interface, and we preserve its complete inputs, outputs,
sandwich: the base model produced λ, the LLM scored               and validation decisions.
football information, and a learned numerical bridge con-
verted that signal back into λ. The global residual pro-
duced only small, temporally unstable gains. V3 therefore         3     System Architecture
changed the LLM’s job from parameter correction to ex-
plicit match simulation. V4 retained that interface and           Figure 1 shows the separation of responsibilities. V1
made the shared first-goal, stopping, and cascade judg-           owns numerical probability. The harness owns evidence
ments observable. In V3 and V4, the mathematical model            provenance and semantics. V4 owns structured match
provides the probabilistic prior and candidate geometry;          simulation. A deterministic validator owns schema com-
the LLM reads that prior through the harness, constructs          pliance and ensures that the returned scores belong to
causal score paths, and returns a ranking without another         the allowed candidate pool.
formula overwriting its reasoning.
   Our contributions are:                                         3.1    V1: dynamic probabilistic prior
• an auditable hybrid architecture separating probabilis-
   tic state estimation, evidence packaging, LLM reason-          V1 is a score-driven (generalized autoregressive score,
   ing, and deterministic validation;                             GAS) attack–defence model. For team i, the pre-match
• a documented evolution from feature extraction and              attack and vulnerability states decay toward zero as
   scalar residuals to explicit match-state paths, shared                                      
                                                                                                         ∆t
                                                                                                            
   root adjudication, and cascade depth;                                       a−
                                                                                i,t = ai,t− exp  − log 2      ,        (1)
                                                                                                         h
• a chronological replay protocol that freezes prompts                                                     
   and responses before outcome scoring, with per-match                         −                        ∆t
                                                                               vi,t = vi,t− exp − log 2       .        (2)
   input/output archives and hashes; and                                                                 h
• an honest interim benchmark including proper-score
                                                                  where h = 1440 days in the selected V1 configuration. For
   baselines, paired comparisons, failure slices, and limi-
                                                                  home team H and away team A,
   tations of historical LLM evaluation.
                                                                   λH = µH exp(a−    −
                                                                                H + vA ),          λA = µA exp(a−    −
                                                                                                                A + vH ). (3)


2    Related Work                                                 The states are updated after each date-batch using clipped,
                                                                  standardized score innovations. The selected gains are
Classical score models estimate team attack and defence ef-       ga = 0.04 for attack and gv = 0.02 for vulnerability. This
fects and construct a joint distribution for home and away        combines gradual forgetting with rapid online reaction
goals. Dixon and Coles introduced a dynamic Poisson-              to surprising goals; the half-life alone does not determine
regression framework and a low-score correction for the           responsiveness.
cells most affected by independence assumptions [1]. Ley            Independent Poisson masses are multiplied by the
et al. compared strength-based models under match-                Dixon–Coles low-score correction τxy (λH , λA , ρ), with
importance and time-depreciation weights and found in-            ρ = −0.05, and renormalized:
dependent and bivariate Poisson formulations compet-
                                                                                        Pois(x; λH ) Pois(y; λA )τxy
itive under ranked probability score (RPS) evaluation                       p(x, y) =                                .    (4)
[4]. More recent comparisons report that changing the                                                Z
machine-learning family or feature set often yields only          Aggregating matrix cells gives native home/draw/away
modest improvements over careful Poisson baselines [2].           probabilities. Sorting cells gives exact-score candidates.
   Distribution forecasting is important because a sin-           These are different decision problems: the modal score’s
gle exact score hides uncertainty. Mendes-Neves et al.            match result need not equal the largest aggregate 1X2
combine Elo information, learned shot distributions, and          class.
Monte Carlo simulation to obtain match distributions [5].            V1 was selected using 18,665 matches from 2015–16
Proper scoring rules reward an honest predictive distribu-        through 2024–25, covering five top domestic leagues and
tion rather than a fortunate hard label [3]. We report log        the UEFA Champions League, Europa League, and Con-
loss, Brier score, and RPS for V1, while noting that the          ference League. Seasons through 2021–22 formed the
relative suitability of RPS and local ignorance/log scores        training window; 2022–23 through 2024–25 formed valida-
for football remains debated [7].                                 tion. The selected configuration achieved 0.9855 1X2 log
   WorldCupArena evaluates LLMs and deep-research                 loss, 0.5876 Brier score, 0.2004 RPS, and 52.8% accuracy
agents using evidence available before kickoff and reports        on 5,330 domestic validation matches. The 2025–26 sea-
result, exact-score, and graded scoreline metrics [6]. Our        son was not used in V1 parameter selection, but it is used
focus is complementary: instead of benchmarking uncon-            in the retrospective LLM development described below.


                                                              2

                                                                                  No result fields

                                                                                   Annotated                 V4 match
      Past match results    V1 statistical prior       Score matrix
                                                                                   pre-match                 simulation
      chronological state         λH , λ A          frozen candidates
                                                                                evidence harness        root, cascade, paths

                             Probability owner


                                                                                Freeze prediction
                                                     Reveal outcome                                     Validated ranking
                                                                                  prompt, out-
                                                      and evaluate                                       Top-1 / Top-3
                                                                                   put, hashes

                                                                                                         No post-hoc formula



Figure 1: The V4 pipeline. The forward path is strictly one-way: predictions are frozen before a separate evaluator
reads outcomes. Temporal input isolation does not exclude outcome memory inside a closed LLM.


3.2      The pre-match evidence harness                              paths and reranks candidates without changing λ.
                                                                  4. V4: shared-root and cascade simulation. The
Each match packet explains both values and their mean-               path model adds a common first-breakthrough decision,
ings. It contains:                                                   time-aware stopping, post-goal response and expansion,
• kickoff and evidence cutoff; home/away identity and                and controlled tail candidates.
   competition context;                                             The later iterations do not claim that the LLM is a
• V1 λH , λA , full matrix semantics, and ranked candi-           top football expert. They make broad football knowledge
   dates;                                                         operational by supplying missing specialist context and
• table position, season objective, recent form, goals,           forcing the reasoning through auditable states. In this
   formations, rest, and schedule congestion;                     sense, the harness is part of the predictive model itself.
• player starts, minutes, role, position, expected lineup,
   rotation, replacement, and availability information;
• pre-match reporting and one or more key tactical                4.1    V2: a clean scalar residual was too
   matchups; and                                                         uniform
• explicit reminders that reporting is uncertain evidence
   rather than ground truth.                                      V2 assigns four LLM values—home attack, home defence,
                                                                  away attack, and away defence—relative to each team’s
  The LLM must use football reasoning, including source
                                                                  own mathematical baseline centred at 10. A single learned
authority and contextual plausibility, rather than literal
                                                                  κ maps rating differences into capped log-λ adjustments.
keyword matching. The harness does not ask the LLM to
                                                                  This architecture preserves a normalized probability dis-
prove whether a report was ultimately correct. Its task is
                                                                  tribution and is easy to evaluate, but it compresses a
to judge the information available at prediction time and
                                                                  conditional football story into one scalar bridge.
explain how much it should matter. Appendix A docu-
ments the prompt contracts and representative success                The final V2 review combined three chronological seg-
and failure cases.                                                ments totalling 320 matches. Pooled 1X2 log loss im-
                                                                  proved by 0.1365%, but the last 99-match segment re-
                                                                  gressed by 0.2387% and lost three hard 1X2 picks. The
4      Why the Model Changed                                      result suggested that a global κ was trying to do incom-
                                                                  patible jobs. Ordinary evidence should produce almost no
Table 1 summarizes four major research iterations. In-            movement; decisive absences or tactical mismatches may
ternal engineering builds are intentionally collapsed into        deserve more; and a first goal can change the sign or mag-
these public model versions; the paper studies changes of         nitude of later effects. These are conditional transitions,
representation rather than a sequence of prompt patches.          not one residual.
1. V1: mathematics alone. A dynamic score model
   learns team strength and produces a coherent probabil-         4.2    V3: from parameter correction to ex-
   ity matrix, but football meaning enters only indirectly               plicit paths
   through past goals.
2. V2: mathematics + LLM + mathematics. The                       V3 changes the interface rather than adding scalar features.
   LLM interprets current football information; one resid-        The LLM receives V1’s λ values, score-matrix semantics,
   ual adapter compresses that judgment and pushes it             frozen Top-10, and annotated pre-match evidence. It must
   back into λ.                                                   construct three distinct paths from 0–0. Each transition
3. V3: mathematics + LLM path simulation. The                     is one home goal, one away goal, or a stop. After every
   statistical model supplies the prior and candidate geom-       goal, it reassesses the leader’s risk reduction, the trailer’s
   etry; the LLM explicitly simulates three goal-by-goal          pressure and actual response capacity, newly exposed


                                                              3

      Version   LLM’s job                 Hypothesis                                What the experiment taught us
      V1        None                      Dynamic team states plus a                Retained as the numerical baseline
                                          corrected score matrix form a stable      and probability owner.
                                          probabilistic backbone.
      V2        Produce four relative     A compact numerical adapter can           Pooled gains were tiny and
                attack/defence ratings;   connect contextual football judgment      temporally unstable. One residual
                one learned κ maps        to the probability model.                 cannot express evidence whose value
                them back into λ.                                                   is asymmetric or state-dependent.
      V3        Build three explicit      Causal match simulation can               Interpretability improved, but
                goal-by-goal paths from   discipline score selection without        candidate coverage became a hard
                0–0 and rerank a frozen   editing λ.                                ceiling and stopping assumptions
                Top-10.                                                             were exposed as failure modes.
      V4        Judge first               Repeatable scoring channels and the       Top-3 improved descriptively, but
                breakthrough,             trailing side’s response capacity         0–0 remained unsolved and added
                remaining-time            should control score depth.               tail candidates contributed no new
                stopping, and post-goal                                             exact hit.
                cascade over an
                expanded candidate
                pool.

Table 1: Four public research versions and the design reasoning behind each transition. Internal mappings are V1/V3.2,
V2/V5.3, V3/V7.25, and V4/V7.28.


space, fatigue, substitutions, and key matchups. The               erately presented as an interim development benchmark.
three terminal scores become the returned Top-3. The               The first 100 matches informed V4’s design, so the 150-
LLM cannot edit λ, invent an arbitrary score, or apply a           match result is not an untouched final test. Although
post-output weighting formula.                                     later fixtures were also replayed during development, they
                                                                   are outside the main benchmark requested for this draft
                                                                   and cannot be retroactively recovered as unseen data. A
4.3    V4: shared root, stopping, and cas-                         credible generalization claim requires a new future season
       cade                                                        or competition frozen before outcomes.
V4 retains V3’s explicit paths and adds the state variables           For each round, up to 10 matches were processed con-
needed to control their depth. Before the paths diverge,           currently but independently. Each match used a fresh
one shared root judges whether the 0–0 equilibrium is              LLM context. Prompt, source packet, structured response,
likely to break. Each node records score, estimated time           schema version, model identifier, and content hashes were
band, remaining time, and stop-versus-continue evidence.           written and synchronized before a separate evaluator
After the first goal, one shared cascade assessment asks           opened the result file. The same date-batch was then
whether the scoring mechanism is repeatable, whether               supplied to V1’s online update before the following round.
the trailing side can actually respond, and whether the            This prevents target-result fields from entering the prompt
leading side can exploit newly opened space. The cascade           and prevents within-round updates.
may close the game, leave openness roughly unchanged,                 This protocol is temporal input isolation, not a proof
or open it bilaterally or asymmetrically.                          of full non-contamination. The closed-weight reasoning
   The deterministic builder also appends up to five matrix-       model was executed after the historical season; its un-
derived tail anchors: a high-scoring draw, high-scoring            known pretraining or retrieval history could contain match
home and away wins, and home and away runaway scores.              outcomes. The experiment did not probe parametric
These are optional candidates rather than mandatory                memorization. Consequently, the benchmark validates
selections. V4 still cannot alter λ or invent scores outside       the software and reasoning interface more strongly than
the frozen pool.                                                   it validates an unbiased LLM forecasting edge.


                                                                   5.2    Metrics
5     Experimental Protocol
                                                                   We report exact-score Top-1 and Top-3 accuracy. We also
                                                                   map the Top-1 score to home/draw/away, denoted score-
5.1    Interim development benchmark
                                                                   derived 1X2 accuracy. For V1 we separately report native
The reported V4 benchmark is the first 150 chronological           1X2 argmax accuracy, obtained by summing the whole
fixtures of the 2025–26 English Premier League, grouped            score matrix by outcome before taking the maximum.
into 15 league rounds of 10 matches. The slice is delib-             For a three-class probability vector p = (pH , pD , pA )


                                                               4

    Model                       Top-1        Top-3     Score-1X2                         Model    Top-1   Top-3    Score-1X2
    V1 score order           15 (10.0)    40 (26.7)     48 (32.0)
    V3 path simulation       18 (12.0)    45 (30.0)     71 (47.3)                        V3          13      29           47
    V4 cascade simulation   22 (14.7)    46 (30.7)     75 (50.0)                         V4          14      32           49

Table 2: First 150 EPL matches. Counts are followed                           Table 4: Hits out of 100 matches on the shared develop-
by percentages in parentheses. “Score-1X2” is the result                      ment slice.
implied by the Top-1 exact score.


       V1 native probability metric                    Value
                                                                              6.2    First-100 V3-to-V4 comparison
       1X2 argmax accuracy               80/150 (53.33%)                      The first-100 slice provides a common descriptive com-
       Log loss                                 0.987803                      parison, although it is also the slice that motivated V4.
       Brier score                              0.586970                      Relative to V3, V4 added one Top-1 hit, three Top-3
       Normalized RPS                           0.209451                      hits, and two score-derived 1X2 hits. These counts are
       Mean included matrix mass                0.996674                      descriptive development results rather than independent
                                                                              evidence.
Table 3: Proper-probability evaluation of V1 on the same
first-150 slice. The truncated score matrix was renormal-
ized per match.
                                                                              6.3    Candidate ceiling and tail failure

and observed one-hot vector o, we use                                         The true score appeared in V1’s Top-10 for 116 of 150
                                                                              matches (77.3%). V4’s deterministic anchors expanded
                                                                              theoretical coverage to 127 matches (84.7%), an increase
            LogLoss = − log py ,                                    (5)       of 11. Yet an added anchor entered the final Top-3 in only
                         X
              Brier =            (pk − ok )2 ,                      (6)       3 matches, and none was an exact hit. Thus V4 improved
                        k∈{H,D,A}                                             the availability of tail scores but did not learn how to
                        2  j      j
                                                      !2                      promote them.
                     1X X         X
                                                                                 There were 43 matches with at least four total goals
               RPS =         pk −   ok                     .        (7)
                     2 j=1                                                    and 24 with a margin of at least three goals. V4’s Top-
                                 k=1        k=1
                                                                              3 exactly matched 4 and 3 of these, respectively. By
                                                                              contrast, among 14 actual 1–1 results, V4 placed 1–1
Lower is better. V3 and V4 return only an ordering, not
                                                                              first four times and inside Top-3 ten times. None of the
a normalized posterior, so assigning them arbitrary rank
                                                                              eight 0–0 results appeared in Top-3. The model is much
weights would not produce valid proper scores.
                                                                              better at choosing among central low-score outcomes than
                                                                              recognizing a genuine no-breakthrough state or a far tail.


6     Results
                                                                              6.4    Reasoning-node diagnostics
6.1     First-150 comparison
                                                                              V4 required an explicit root verdict, but all 150 cases
Table 2 gives the central benchmark. V4 improves Top-1                        selected first_goal_more_likely. This is a useful neg-
exact score by 4.7 percentage points over V1’s score-cell                     ative result: exposing an implicit decision creates an
mode and Top-3 by 4.0 points. Its score-derived 1X2                           auditable variable, but does not create calibration. In the
accuracy is 18 points higher. Paired exact McNemar                            first 100 matches, V4 labelled 72 cascades as opens_game,
tests are not significant for Top-1 (p = 0.2295) or Top-3                     21 as neutral, and only 7 as closing the game. The open-
(p = 0.3075); the score-derived 1X2 difference is significant                 game group had lower Top-3 accuracy than the two other
(p = 0.0024). This last comparison must not be confused                       groups combined, suggesting a generic simulation bias
with V1’s native 1X2 decision, which reaches 53.3% and                        toward escalation.
remains above V4’s score-derived 50.0%.                                          The large-margin adjustment was more promising. In
   The contrast between 32.0% score-derived and 53.3%                         the first 100 matches, four fixtures received a value of
native 1X2 accuracy is not a bug in matrix aggregation.                       at least 2.0; three truly ended with a margin of at least
The most likely individual score cell is often 1–1 or a                       three goals. This is high precision but low recall (3 of
narrow result, while the sum of many home-win cells can                       15 tail events) and was not yet mapped into a trained
exceed the diagonal. A single modal score is therefore a                      ranking rule. It should be treated as a candidate signal,
poor substitute for a categorical probability decision.                       not evidence of a solved tail problem.


                                                                          5

7     Discussion                                                   experiment should separate two questions: whether the
                                                                   candidate generator covers the outcome and whether the
7.1    What the LLM appears to add                                 reasoner promotes it. Coverage and ranking should be
                                                                   scored independently.
The strongest empirical case is not that the LLM replaces             Fourth, exact score is intrinsically noisy. Future reports
the probability model. V1’s native 1X2 probability de-             should add a graded scoreline distance metric, total-goal
cision remains stronger than V4’s score-derived result.            and goal-difference distributions, calibration plots, and
Rather, the combined system changes which specific score           decision-quality measures alongside exact hits. World-
cells are made visible to a human and supplies a struc-            CupArena’s fine-grained scoreline evaluation offers one
tured causal simulation for that ordering. Relative to             relevant direction [6].
V1’s score-cell mode, Top-1 and Top-3 exact-score rates
improve descriptively. The explicit tree also makes er-
rors inspectable: one can distinguish an incorrect first-
breakthrough judgment, an incorrect reaction to a lead, a          8    Validity, Reproducibility, and
correct mechanism with insufficient candidate depth, and
a candidate-generation failure.
                                                                        Responsible Use
   The result supports a division of epistemic labour. V1          Development reuse. The first 100 matches influenced
is strong where the task is aggregation: many histori-             V4. The first-150 benchmark is therefore an engineer-
cal observations, time decay, coherent probabilities, and          ing benchmark, not confirmatory evidence. Statistical
repeatable arithmetic. It is weak where the task is seman-         p-values are descriptive and do not repair adaptive model
tic: why a nominal replacement changes build-up, why               selection.
a matchup creates a repeatable channel, or why league
position changes risk appetite. The LLM has the opposite
profile. It can connect those concepts and simulate con-
                                                                   Model-memory contamination. The LLM was run
ditional consequences, but its knowledge is broad rather
                                                                   after the target season. Inputs exclude target scores and
than consistently expert, and its raw numerical confidence
                                                                   are frozen before scoring, but a closed model may have
is not calibrated. The harness is the engineered bridge
                                                                   memorized outcomes. The current audit cannot rule this
that constrains each component to the work it performs
                                                                   out. A future live, preregistered evaluation is mandatory.
best.
   The evolution also supports a broader modeling prin-
ciple. Context value is heterogeneous. A routine avail-            Stochasticity. LLM ranking can vary across runs. The
ability report should not receive the same global residual         present benchmark reports one archived run per version.
weight as the loss of a unique ball-progressor, nor should         Replicated inference with fixed sampling metadata and
a first-half absence have the same effect after a game state       paired uncertainty intervals is needed.
changes. V2 treated context too much like a fixed tabular
feature. V3 and V4 represent it as conditional evidence
attached to transitions.
                                                                   Evidence quality. Pre-match reports can be incom-
                                                                   plete, revised, strategically misleading, or wrong. The
7.2    What remains unresolved                                     method intentionally asks the LLM to reason under un-
                                                                   certainty, but source reliability remains a model input
First, V3 and V4 produce rankings, not probabilities.              rather than verified truth.
They cannot yet improve or even be compared on proper
scoring rules. A future version should output a normalized
posterior over the candidate set and reserved tail mass,           Reproducibility. Code, version contracts, prompts,
then be calibrated on a development window and frozen              structured outputs, and review logs are anchored at Git
before a true forward test.                                        tag football-forecast-v7.28-frozen-2026-08-04.
   Second, V4’s root and cascade fields are semantically           The internal LLM run identifier is gpt-5.6-sol with high
rich but poorly calibrated. The all-positive first-goal            reasoning effort. Because this is a closed-weight service
verdict cannot identify 0–0; the frequent open-game label          model, exact external reproduction is not guaranteed
does not reliably select high totals. These signals need an        even with identical prompts.
empirical mapping, but returning to one global κ would
repeat the V2 error. A hierarchical calibration layer
should condition on signal type, confidence, information           Responsible use. This research studies football fore-
value, game state, and remaining time, with shrinkage              casting and human-readable AI reasoning. It does not
toward no adjustment.                                              provide wagering recommendations. Exact-score outputs
   Third, candidate expansion alone is insufficient. Tail          are uncertain hypotheses, and reported historical accuracy
candidates existed but were rarely ranked. The next                should not be interpreted as expected financial return.


                                                               6

9     Conclusion                                                   [4] Christophe Ley, Tom Van de Wiele, and Hans
                                                                       Van Eetvelde. Ranking soccer teams on basis of their
This project began with a purely statistical model and                 current strength: A comparison of maximum likeli-
then moved to a conventional hybrid idea: estimate two                 hood approaches. Statistical Modelling, 19(1):55–73,
scoring rates, let an LLM interpret context, and convert               2019. doi: 10.1177/1471082X18762450.
that interpretation back into a small mathematical cor-
rection. The experiments showed why that “mathematics              [5] Tiago Mendes-Neves, Yassine Baghoussi, Luís Meire-
+ LLM + mathematics” sandwich was incomplete. LLM                      les, Carlos Soares, and João Mendes-Moreira. Fore-
player-state judgments could be useful while their aggre-              casting soccer matches through distributions. arXiv
gate λ effect was wrong; a global κ could show a tiny                  preprint, 2025.
pooled gain while failing temporally; and a richer prompt          [6] Zhaokai Wang, Tianlin Gui, Jiayuan Rao, Shangzhe
could make reasoning easier to inspect without making                  Di, Yihong Tang, and Dingli Liang. WorldCupArena:
the root decision more discriminative.                                 Fine-grained evaluation of language models and deep-
   V4 therefore represents a different model class from                research agents on football forecasting. arXiv preprint,
V2’s residual sandwich: “mathematics + LLM”. The sta-                  2026.
tistical component keeps ownership of probability and
candidate generation. The LLM contributes football se-             [7] Edward Wheatcroft. Evaluating probabilistic fore-
mantics and conditional simulation. The harness supplies               casts of football matches: The case against the ranked
the domain scaffolding neither component has alone and                 probability score. Journal of the Royal Statistical Soci-
makes the joined reasoning executable and auditable. On                ety: Series A (Statistics in Society), 183(4):1683–1702,
the first-150 development replay, V4 reaches 14.7% Top-1               2020. doi: 10.1111/rssa.12604.
and 30.7% Top-3 exact-score accuracy, but does not out-
perform V1’s native 1X2 probability decision, solve 0–0,
or convert new tail coverage into tail hits.
   The main result is a methodology for disciplined hy-
                                                                   A     Prompt Design and Represen-
bridization, not a headline accuracy claim. The next                     tative Cases
scientifically meaningful step is a preregistered, live for-
ward test in which the LLM outputs a calibrated posterior          This appendix explains what the LLM was actually asked
and neither developers nor model services have access to           to do at each stage. The production prompts were written
outcomes at prediction time.                                       in Chinese and are archived with the code. To keep
                                                                   the paper readable, the boxes below are faithful English
                                                                   contract summaries rather than full verbatim copies. Each
Acknowledgments                                                    case reproduces values from an archived input/output
                                                                   artifact; the result is mentioned only in the post-hoc case
The author used an LLM-based coding and reasoning                  review. Several cases come from development splits and
assistant to help implement experiments, audit artifacts,          therefore illustrate behaviour rather than independent
and draft this manuscript. The human author is respon-             performance.
sible for all claims, numerical results, citations, and the
final submitted text.                                              A.1     Prompt design across versions
                                                                   The prompt evolved along four axes: the object being
                                                                   predicted, the numerical authority granted to the LLM,
References                                                         the explicitness of the reasoning route, and the output
[1] Mark J. Dixon and Stuart G. Coles. Modelling associ-           that deterministic code could validate. Table 5 makes
    ation football scores and inefficiencies in the football       those changes explicit.
    betting market. Journal of the Royal Statistical Soci-           The public versions map to the frozen internal im-
    ety: Series C (Applied Statistics), 46(2):265–280, 1997.       plementations V3.2, V5.3, V7.25, and V7.28. Raw
    doi: 10.1111/1467-9876.00065.                                  prompt sources, response schemas, validators, and com-
                                                                   plete match-level inputs and outputs are archived indepen-
[2] Mirko Fischer and Andreas Heuer. Match predictions             dently; the public naming keeps the scientific argument
    in soccer: Machine learning vs. poisson approaches.            readable without changing those immutable artifacts.
    arXiv preprint, 2024.
                                                                   A.2     V2: relative ratings and a numerical
[3] Tilmann Gneiting and Adrian E. Raftery. Strictly                       bridge
    proper scoring rules, prediction, and estimation. Jour-
    nal of the American Statistical Association, 102(477):         Prompt contract. V2 begins with a crucial division
    359–378, 2007. doi: 10.1198/016214506000001437.                of authority: “The mathematical baseline owns absolute


                                                               7

      Version   Prediction object     Required reasoning                  Structured output              Hard constraint
      V1        Score distribution;   Chronological team-state            Normalized score and 1X2       Target match cannot
                no LLM                update → λH , λA → corrected        probabilities                  update its own prior
                                      score matrix
      V2        Match-day residual    Baseline → lineup and roles →       Four attack/defence ratings,   Ratings are centred at
                relative to V1        matchup, schedule, motivation       confidence, causal rationale   each team’s own 10.0
                                      → four relative ratings                                            baseline; deterministic
                                                                                                         κ alone changes λ
      V3        Three causal          Three paths from 0–0; after         Three score paths,             Terminals must equal
                terminal scores and   each goal reassess risk, response   mechanisms, and a Top-10       Top-3; no arbitrary
                full candidate        capacity, space, fatigue,           permutation                    score, λ edit, or
                ordering              substitutes, and matchup effects                                   post-output formula
      V4        Shared root and       First breakthrough →                Root verdict, cascade class,   All paths share root
                cascade plus timed    score/time stopping →               tail-risk signals, timed       and cascade; tail
                paths over an         repeatability, trailing response,   paths, and full-pool           anchors are optional
                expanded pool         leading expansion, and cascade      permutation                    and require
                                      depth                                                              match-specific
                                                                                                         support

Table 5: Executable contracts for the four public versions. The principal change is from estimating context as a static
residual to simulating conditional match states.


worldwide team strength.” The LLM must judge only                   to rank concrete score scenarios under explicit constraints.
how today’s attack and defence differ from the rolling
state already represented by λH and λA . A value of 10.0
means 100% of that team’s own baseline, not a universal             A.3     V3: explicit score paths
club rating. The required route is: interpret the baseline;
                                                                    Prompt contract. V3 receives the frozen V1 λ values,
infer lineup and roles; compare replacement functions;
                                                                    score matrix, Top-10 candidates, and complete pre-match
integrate the opponent-specific matchup, schedule, fitness,
                                                                    packet. The prompt explains that the matrix is an un-
motivation, and expected game state; then derive residual
                                                                    conditional prior and plausibility map, not a final answer.
indices with an explicit causal bridge. A causal-ownership
                                                                    The LLM must expose three paths from 0–0. Each step
ledger prevents one mechanism from being counted from
                                                                    increments only the home or away score by one, and every
both teams’ perspectives. Deterministic code alone maps
                                                                    goal triggers a fresh judgment of tactical risk, space, fa-
final indices into capped log-λ changes through κ.
                                                                    tigue, substitutes, response capacity, and matchup effects.
                                                                    The three terminals must be distinct and must equal the
Case V2-C1:             Newcastle United versus                     returned Top-3.
Bournemouth. The V1 prior was (λH , λA ) =
(1.649, 1.403), with a modal 1–1 and away-win probability
0.322. The LLM described Newcastle as needing to press              Case V3-C1: Brentford versus Manchester City.
at home while Bournemouth was structurally better                   The input rates were (1.315, 1.884) and V1’s first three
suited to transition into the space behind the full-backs.          cells were 1–1, 1–2, and 0–2. V3 returned 1–2, 0–2, and
Gordon remained Newcastle’s principal outlet, but                   1–3. Its three stories were: City score, Brentford equalize,
Bournemouth had more simultaneous progression and                   and City find the winner; City score twice while suppress-
finishing contributions. It returned home attack/defence            ing the counter; or Brentford equalize before its higher
indices (9.4, 9.4) and away indices (10.5, 10.2) with 0.69          line leaves space for a third City goal. The actual score
confidence. Under the fitted κ = 2.0 adapter, the rates             was 0–1. V3 corrected the broad direction but missed the
became (1.400, 1.714) and away-win probability rose                 exact score because every leading path assumed either a
to 0.445. The actual score was 1–2, so the adjustment               Brentford response or a second City goal. The explicit
moved the result distribution in the correct direction;             simulation made the missing 0–1 stopping branch visible.
nevertheless, the modal exact score remained 1–1. The                  This case is taken from the dedicated V3 audit artifact,
case captures both the attraction and the limitation of             not substituted into the first-150 score table. Its purpose
the sandwich architecture: the LLM found a plausible                is to show how an exact-score error becomes a specific
matchup signal, while a single residual bridge could not            path error.
fully express the score path.
                                                                    A.4     V4: shared root, stopping, cascade,
Why the prompt changed next. Across larger sam-                             and tail candidates
ples, the scalar bridge produced small, unstable gains.
The system therefore stopped asking the LLM to be a                 Prompt contract. V4 begins with one shared root
noisy numerical parameter estimator and asked it instead            before the three paths. The LLM must separately state


                                                                8

evidence for no breakthrough and for at least one goal, dis-          anchors produced no exact Top-3 hit over the first 150
tinguish theoretical channels from recently verified ones,            matches.
and report a root verdict, information value, and confi-              For future versions, each new prompt field should there-
dence. Each path node then records current score, esti-            fore satisfy two tests: it must make a previously hidden
mated time band, and remaining time; it must compare               football decision observable, and that observable decision
score holds with another goal before choosing a scorer.            must show calibration or ranking value on a genuinely
After the first goal, a shared cascade judgment identifies         forward sample. Interpretability is necessary for diagnosis,
the mechanism and asks whether it is repeatable. The               but it is not itself predictive improvement.
LLM separately judges the trailing side’s actual response
capacity and the leader’s ability to reuse the mechanism
or attack newly opened space. It distinguishes bilateral           B     Audit Checklist
opening from one-sided expansion. The output includes
closes_game, neutral, or opens_game; high-total and                For each target match, a valid archived run must satisfy
large-margin signals; runaway direction; timed paths; in-          all of the following:
formation value; and confidence.                                   1. the packet cutoff precedes kickoff and contains no target
   The deterministic input builder also appends at most                result field;
five matrix-derived anchors: the highest-probability high-         2. V1 prediction is generated before the match update;
scoring draw, high-scoring home and away wins, and home            3. prompt and response are stored in full with hashes;
and away runaway scores. The prompt repeatedly warns               4. the response passes the version-specific JSON schema;
that these are candidates rather than mandatory tail               5. every returned score belongs to the frozen candidate
selections.                                                            pool;
                                                                   6. three Top-3 terminals are distinct and connected to
Case V4-C1: Arsenal versus Nottingham For-                             explicit paths;
est. The root favoured a first goal, noting Arsenal’s              7. prediction artifacts are synchronized before the result
recent striker and delivery output, Forest’s five goals con-           reader executes; and
ceded in three matches, and the conditional risk of a              8. all matches on one date are predicted before any same-
higher defensive line. The cascade classified the first goal           date state update.
as opens_game, with high-total adjustment +1.3, large-
margin adjustment +2.1, home runaway direction, 0.80
information value, and 0.73 confidence. Its mechanism
                                                                   C     Version Contracts
was asymmetric: Forest had a real Wood/Gibbs-White
                                                                   V1 owns normalized probability. V2 alone may modify λ,
response route, but chasing the game was more likely to
                                                                   and only through its deterministic κ adapter. V3’s path
expose the same space Arsenal had already used. The
                                                                   node permits three transitions: next home goal, next away
leading-side expansion label was strong, while the trail-
                                                                   goal, or stop. V4 places one shared first-breakthrough
ing response was opens_more_space. The Top-3 became
                                                                   object before the paths, records score and time at every
2–0, 3–0, 2–1; the actual score was 3–0, a Top-2 hit.
                                                                   node, places one shared cascade object after the root,
   The result should be interpreted carefully. The cor-            and expands the candidate pool deterministically. Earlier
rect 3–0 cell already belonged to V1’s Top-10, so the hit          implementations and outputs remain immutable; no later
demonstrates successful cascade-driven reranking, not a            field is silently backported.
direct success of the newly appended tail anchors. This
distinction is exactly why V4 audits candidate coverage
and ranking separately.                                            D     Planned Confirmatory Evalua-
                                                                         tion
A.5     Cross-case lessons
The cases reveal a consistent pattern. Prompt structure            A future protocol should be registered before fixtures be-
can make a useful football judgment more explicit, but             gin. It should freeze: leagues and rounds; evidence cutoff;
cannot guarantee that the judgment is calibrated or trans-         LLM model/version and sampling settings; prompt and
ferred correctly:                                                  schema hashes; candidate-generation rules; probability-
                                                                   calibration procedure; primary metric; and stopping rule.
• V2 identified a useful matchup direction, but the global
                                                                   The primary outcome should be a proper score on normal-
   numerical bridge compressed a conditional story into
                                                                   ized probabilities. Exact Top-1/Top-3, graded scoreline
   one residual.
                                                                   distance, 0–0 recall, high-total recall, and candidate cov-
• V3 made score selection auditable by exposing the
                                                                   erage should be secondary diagnostics. All predictions
   missing 0–1 stopping path in a concrete failed case.
                                                                   should be timestamped and publicly committed before
• V4 could promote a plausible large-margin score when
                                                                   kickoff.
   the cascade mechanism was specific, yet its shared root
   remained biased toward a first goal and its added tail


                                                               9
