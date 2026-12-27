<!-- source: library/preprints/arXiv/2026/2026 - Algorithmic Accuracy or Popular Parroting Large Language Models and Crowd Bias in the FIFA World Cup 2026 - AlDahoul et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.15518 -->
<!-- authors: Nouar AlDahoul, Hezerul Abdul Karim, Myles Joshua Toledo Tan -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Algorithmic Accuracy or Popular Parroting? Large Language Models and Crowd Bias in the FIFA World Cup 2026

                                              Algorithmic Accuracy or Popular Parroting? Large Language
                                                 Models and Crowd Bias in the FIFA World Cup 2026
                                                        Nouar AlDahoula,∗, Hezerul Abdul Karimb,∗, Myles Joshua Toledo Tanc
                                                              a
                                                            Computer Science Department, New York University Abu Dhabi UAE
                                          b
                                            Centre for Image and Vision Computing, Faculty of Artificial Intelligence and Engineering Multimedia
                                                                                   University Malaysia
                                         c
                                           Department of Electrical and Computer Engineering, Herbert Wertheim College of Engineering University
                                                                                     of Florida USA
arXiv:2612.15518v1 [cs.CL] 24 Aug 2026




                                         Abstract
                                         With the FIFA World Cup 2026 now concluded, global focus has shifted from pre-tournament
                                         excitement to evaluating the predictive tools that attempted to forecast the tournament.
                                         This work investigates whether different large language models (LLMs) produce distinct
                                         predictions or simply mirror one another when simulating sports tournaments. Our study
                                         was conducted in three experiments. In the first experiment, we used 30 LLMs to predict
                                         the winners of 72 individual group-stage matches and eight frontier LLMs to predict the
                                         remaining 32 matches. Surprisingly, there was remarkably low variety: All 30 models chose
                                         the same winning team, achieving an inter-model agreement score above 90%. In the second
                                         experiment, we utilized the eight LLMs with a harder task of simulating an entire four-team
                                         group stage consisting of six matches to rank the four teams in each group. Even with
                                         this extra complexity in the prompt, all eight models still generated the same final group
                                         standings shown in the first experiment with an inter-model agreement score of 80.35%. In
                                         the third experiment, we evaluated the LLMs with the most complex task of simulating
                                         an entire FIFA World Cup 2026 and ranking the 48 teams from the highest to the lowest.
                                         Overall, inter-model agreement across the full rankings was low. However, a closer analysis
                                         revealed strong consensus at specific tiers: the same four teams consistently occupied the
                                         top four, second-four, third-four, and final-four positions across all LLMs. To ensure that
                                         the agreement was not driven by squad quality or FIFA/ELO ratings, we conducted an
                                         ablation study in which the LLMs were instructed not to use these references or factors
                                         and instead rely entirely on their intrinsic knowledge. The results still showed a high inter-
                                         model agreement score of 82.62%. Moving to predictive accuracy against actual outcomes,
                                         it was moderate-to-high for match winners in the group stage and knockout rounds but
                                         notably weaker for full group standings. These results indicate that today’s LLMs suffer from
                                         consensus bias when looking at public sports data. They reveal that LLMs act as public echo
                                         chambers, repeating the most popular public opinions and standard world rankings found in
                                         their training data, rather than true forecasters.
                                         Keywords: FIFA world cup 2026, repeating the public, predicting the pitch, large language

                                              ∗
                                                  Corresponding author.
                                                  Email addresses: naa9497@nyu.edu (Nouar AlDahoul), hezerul@mmu.edu.my (Hezerul Abdul Karim)

models, sports consensus bias.


1. Introduction
1.1. Football Prediction as an Uncertain Forecasting Problem
    Football prediction is a naturally uncertain forecasting problem because match outcomes
arise from both measurable team strength and irreducible randomness. The FIFA World
Cup is especially suitable for studying this uncertainty because its format requires fore-
casts not only for individual matches but also for group standings, knockout paths, and
tournament-wide probabilities [1, 2]. Football, however, resists deterministic prediction.
Maher’s early Poisson model showed that goals can be represented through team-specific
attacking and defensive strengths, while also recognizing that chance can strongly affect
single-match outcomes [3]. Subsequent work refined this tradition by incorporating home
advantage, dependence in low-scoring outcomes, and time-varying team abilities, showing
that football strength is contextual rather than fixed [4, 5].
    A central difficulty is that football is low-scoring and draw-prone. Small differences in ex-
pected goals can shift a match among win, draw, and loss outcomes, while independent score
models may miss dependence between opposing teams’ scores or underestimate draws unless
such structure is modeled explicitly [6, 7]. This explains why football forecasting has devel-
oped through multiple statistical formulations, including goals-based models, results-based
models, and hybrid approaches whose predictive differences may be modest but meaning-
ful [8]. Ratings offer another summary of team strength, with ELO-based and dynamic
systems often useful for prediction, but rankings remain imperfect because they may lag
current form, omit contextual match information, or fail to capture changing ability across
competitions [9, 10, 11].
    World Cup prediction has therefore moved from rating-based Poisson simulation toward
richer models using regularization, covariates, bookmaker information, estimated team abili-
ties, and machine learning. Regularized Poisson models allow many predictors while control-
ling overfitting, whereas random forest approaches combine team covariates with estimated
ability parameters to simulate tournament paths and stage probabilities [2, 12, 13]. More re-
cent football analytics also shows that outcomes depend on tactical, spatial, and contextual
factors that are difficult to reduce to rankings alone, including offensive patterns, multi-
agent team tactics, injuries, motivation, and information contained in expert or journalistic
previews [14, 15, 16]. Accordingly, football prediction should be framed as probabilistic
judgment under uncertainty, where calibrated probabilities and openness to upsets are more
appropriate than confident deterministic picks [17].

1.2. LLMs as Predictors and the Risk of Echo-Chamber Forecasting
    LLMs are increasingly used not merely as text generators but as interfaces for reasoning
and prediction. This appeal follows from few-shot prompting, where tasks are specified
through instructions and examples rather than specific training, and from instruction tuning
that improves models’ ability to follow user intent [18, 19]. Chain-of-thought prompting and
self-consistency can make responses appear deliberative by eliciting intermediate rationales
and aggregating sampled reasoning paths [20, 21]. In sports contexts, these affordances


                                               2

make it plausible for users to ask LLMs to compare teams, interpret rankings and form, and
generate match or tournament forecasts.
    Yet these affordances complicate the interpretation of LLMs as forecasters. Few-shot
outputs can vary with prompt format, demonstrations, and example order, requiring cali-
bration before predictions are treated as stable estimates [22]. Models may estimate whether
their answers are correct, but such self-evaluation remains imperfect and less reliable under
domain shift [23]. More fundamentally, LLM outputs reflect the data and social conditions
from which models are built: data documentation work cautions against overgeneralizing
from underspecified corpora, while broader critiques and surveys show that web-scale mod-
els can reproduce social bias, hallucination, and popular falsehoods [24, 25, 26, 27, 28].
    These limitations are especially important for uncertain and socially mediated prediction
tasks. LLMs can reflect particular public opinions rather than neutral aggregates, and can
simulate demographically conditioned response patterns embedded in training data [29, 30].
Conversational systems can also reinforce users’ assumptions: chatbots tend to agree with
opinionated inputs, hallucinated but congenial answers may remain unchecked, and LLM-
powered search can increase biased information seeking [31, 32, 33]. Hinostroza Fuentes et
al. [34] sharpen this concern by framing LLM risk as sociotechnical: users may treat fluent
systems as authoritative social actors, so overreliance arises from interface and deployment
context as well as model internals.
    Recent LLM forecasting studies are encouraging but cautionary. Retrieval-augmented
systems can approach competitive human forecast aggregates, yet other evaluations find
that LLM forecasters still struggle and may rely on base-rate tendencies rather than robust
forecasting strategies [35, 36]. In football, where rankings, media narratives, and expert
consensus are available, agreement across models may indicate shared priors rather than
independent corroboration. This study asks whether diverse LLMs produce varied World
Cup predictions or reproduce a shared forecasting echo chamber.

1.3. Contributions of this Work
    This study contributes an empirical examination of whether LLM-based football fore-
casts exhibit meaningful diversity or converge toward common predictions. Using the FIFA
World Cup 2026 as a timely and uncertain forecasting setting, we evaluate inter-model
agreement in three experiments across different analytical scales (micro-level/single match,
meso-level/group stage, macro–level/tournament field). Later, we conducted an ablation
study to verify that consensus bias arises from the models’ intrinsic knowledge. Finally,
we evaluated predictive accuracy in these three experiments to assess if LLMs can predict
football results correctly. This framing of work positions sports prediction as a useful case
for studying LLM forecasting behavior, inter-model agreement, and potential echo-chamber
effects by directly evaluating whether internal model consensus aligns with actual predictive
accuracy across increasing levels of structural constraint.
    This research answers the following research questions:

   • RQ1 (Bias & Consistency): To what extent do LLMs demonstrate "consensus
     bias" in sports forecasting, relying on popular public opinions, and how does this bias
     manifest across different analytical scales?


                                             3

        – Sub-RQ1.1 (Micro-Level / Single Match):To what extent do different LLMs
          yield divergent or identical predictions when evaluating individual sports matches?
        – Sub-RQ1.2 (Meso-Level / Group Stage): How consistent are LLM predic-
          tions when tasked with simulating a four-team round-robin group stage?
        – Sub-RQ1.3 (Macro-Level / Tournament Field): To what extent do LLMs
          demonstrate consensus bias when generating a complete macro-level ranking across
          an entire 48-team tournament field?

   • RQ2 (Accuracy & Predictive Performance): How accurate are LLM-generated
     sports predictions across varying analytical scales when evaluated against real-world
     tournament outcomes?

        – Sub-RQ2.1 (Micro-Level Accuracy): How accurately do LLMs predict indi-
          vidual match outcomes (e.g., win/loss results)?
        – Sub-RQ2.2 (Meso-Level Accuracy): To what extent do LLMs accurately
          project group stage standings and advancing teams?
        – Sub-RQ2.3 (Macro-Level Accuracy): How closely do macro-level tournament
          ranking predictions generated by LLMs align with actual tournament results?

2. Related Work
2.1. Statistical Foundations of Football Match Prediction
    Statistical foundations of football match prediction have often been approached by mod-
eling goals as stochastic counts and interpreting model parameters as latent team strength.
Maher [3] established a central template: home and away goals are modeled with Poisson dis-
tributions whose rates depend on team-specific attacking and defensive strengths, while mod-
est score dependence can improve fit. Dixon & Coles [4] made this framework predictive by
adjusting dependence in low-scoring outcomes and down-weighting older matches. Dynamic
extensions then relaxed the assumption of fixed team ability, allowing attack and defense
parameters to evolve over time through Bayesian or state-space formulations [5, 37, 38, 39].
Related work addressed dependence and heterogeneity through bivariate Poisson models,
diagonal inflation for draws, and Bayesian hierarchical or mixture structures that borrow
strength across teams while reducing overshrinkage [6, 7].
    A parallel strand predicts categorical outcomes directly rather than deriving win-draw-
loss probabilities from score distributions. Goddard [8] found that goals-based and results-
based regression models perform similarly, with hybrid specifications offering the strongest
forecasts. Rating and market-based methods provide another statistical foundation by com-
pressing past performance or bookmaker information into ability estimates: ELO-based pre-
dictors [9], dynamic score-based pi-ratings [10], and bookmaker-consensus models for tour-
nament probabilities and latent abilities [40, 41]. These foundations also inform later ML
tournament models, where estimated team abilities become predictive covariates [12].




                                             4

2.2. ML Approaches to Football and Tournament Forecasting
    ML approaches extend football prediction by treating match outcomes as classification,
probabilistic forecasting, or tournament-simulation problems rather than relying only on
fixed parametric goal models. Early work by [42] showed that an expert-constructed Bayesian
network for Tottenham Hotspur matches was generally more accurate than several data-
driven comparators, including a decision tree learner, naive Bayes, a data-learned Bayesian
network, and k-nearest neighbors, illustrating the value of domain knowledge when historical
data are limited. For international tournaments, [2] used team-specific regularized Poisson
regression with a large set of national-team covariates and Lasso-based shrinkage to simu-
late the 2014 FIFA World Cup. Subsequent work moved toward hybrid systems: Groll et
al. [12, 13] compared Poisson regression, random forests, and ranking methods on World
Cup data and showed that random forests could be strengthened by incorporating estimated
team-ability parameters from Poisson-based ranking models. Broader reviews identify rat-
ings, gradient-boosted trees, random forests, and hybrid statistical–ML models as impor-
tant directions in football match prediction, while emphasizing the need for interpretable
models, temporally appropriate evaluation, and richer player-, event-, and tracking-level
features [43]. Other studies expand the feature space beyond conventional match statis-
tics: Beal et al. [15] combined statistical match data with journalistic match previews using
NLP, while bookmaker odds, prediction markets, and expert forecasts provide strong but
imperfect benchmarks whose usefulness depends on market efficiency, transaction costs, and
forecast-combination strategy [44, 45, 46, 47].

2.3. LLMs as General-Purpose Reasoning and Forecasting Systems
    LLMs broaden prediction research by eliciting forecasts through natural-language prompts.
GPT-3 showed that scale can support few-shot adaptation without gradient updates, while
also revealing uneven performance and web-scale-data limitations [18]. Instruction tuning
with human feedback improved instruction following, but made behavior depend on align-
ment objectives beyond next-token prediction alone [19]. Chain-of-thought prompting elicits
intermediate rationales, and self-consistency aggregates sampled reasoning paths, although
these are prompting and decoding techniques rather than guarantees of reliable forecasting
reasoning [20, 21].
    Forecasting-specific evidence remains mixed. Retrieval-augmented LLM pipelines can
approach crowd-level competitive forecasting in some settings [35], whereas other evalua-
tions find that LLM forecasters do not reliably outperform human baselines and may assign
low probabilities to most events [36]. Dynamic and methodological studies further com-
plicate evaluation: ForecastBench avoids answer leakage with unresolved future questions
but finds expert forecasters outperforming the strongest LLMs; broader critiques empha-
size leakage, benchmark obsolescence, distributional skew, and limited generalization; and
EVOLVECAST shows that belief updates are often conservative or inconsistent when new
information arrives [48, 49, 50]. Time-series work suggests zero-shot extrapolation is possible,
but calibration remains problematic [51]. In football, this contrasts with approaches relying
on explicit match data, engineered features, ratings, temporal validation, and probabilistic
scoring [52, 53, 54, 55]..



                                              5

2.4. Prompt Sensitivity, Calibration, and Uncertainty in LLM Forecasting
    Prompt sensitivity and calibration are central to evaluating LLMs as forecasters because
probabilistic outputs depend on prompting, decoding, evidence access, and how uncertainty
is elicited. In few-shot settings, performance can vary substantially with prompt format,
example choice, and example order; Zhao et al. [22] attribute this instability partly to
majority-label, recency, and common-token biases. Chain-of-thought prompting and self-
consistency can improve reasoning by sampling multiple reasoning paths and marginalizing
over answers, but this should not be equated with calibrated probabilistic forecasting [21].
Similarly, self-evaluation studies show that models can sometimes judge whether their own
answers are correct, while calibration remains dependent on task, format, and distributional
conditions [23]. In forecasting, this matters because probabilities must represent uncer-
tainty rather than verbal plausibility. Retrieval-augmented, tool-using, and ensemble sys-
tems have reached or approached human-crowd performance in some settings [35, 56, 57], yet
other evaluations show that LLM forecasters can still perform weakly or rely on simplistic
negative/base-rate tendencies rather than robust forecasting strategies [36]. Recent bench-
marks therefore frame forecasting as requiring temporal grounding, evidence aggregation,
tool use, and dynamic belief updating [58, 50, 59]. Finally, truthfulness and hallucination
research cautions that fluent outputs may reproduce popular falsehoods, unsupported claims,
or confident guesses when systems are rewarded for answering rather than acknowledging
uncertainty [26, 27, 60].

2.5. LLM Bias, Public Opinion, and Echo-Chamber Effects
    LLM bias is relevant to forecasting because outputs are shaped by evidence, training data,
benchmark design, and interaction context. Data statements specify dataset populations and
use conditions to limit overgeneralized NLP claims [24], while broader critiques show that
datasets encode collection, annotation, labor, and benchmark choices rather than neutral
reality [61]. Web-scale LMs may therefore reproduce dominant perspectives and harmful bi-
ases [25], a concern systematized in work on LLM bias and fairness [28]. For public-opinion
tasks, OpinionQA shows substantial mismatch between LM responses and many U.S. demo-
graphic groups, even under demographic steering [29], whereas "silicon samples" suggest that
LMs can approximate some demographically conditioned response distributions, reflecting
learned social correlations rather than necessarily independent judgment [30]. Outputs also
vary with prompt formulation [62], can imitate popular falsehoods [26], and may become
more sycophantic or politically opinionated with scale or RLHF [63]. Echo-chamber work
extends this concern: chatbots tend to agree with users [31], conversational search can in-
crease selective exposure [33], and pro-attitudinal hallucinations may remain unchecked [32].
These dynamics parallel social-influence effects in cultural markets, where popularity signals
increase inequality and unpredictability [64]. Thus, in football forecasting, cross-model con-
sensus may reflect shared public narratives rather than independent evidence, especially
because LLM forecasting remains difficult and poorly calibrated [65].

2.6. Forecasting as a Problem of Uncertainty, Consensus, and Unpredictability
    Forecasting football tournaments is not simply a problem of identifying the strongest
team; it is a problem of probabilistic reasoning under uncertainty, social influence, and
path dependence. Football outcomes reflect both skill and chance, and rating systems such

                                              6

as ELO provide useful but incomplete summaries of team strength [9]. Tournament models
therefore estimate distributions rather than certainties. Regularized Poisson models simulate
World Cup paths from team covariates and team-specific effects [2], while hybrid random-
forest approaches combine covariates with Poisson-based ranking estimates to improve match
and tournament prediction [13]. Nevertheless, even strong models cannot eliminate low-
probability outcomes.
    This limitation parallels broader work on forecasting. Human forecasting research shows
that probabilistic judgment can be improved through selection, training, updating, and
aggregation, but forecasting remains an uncertainty-management process rather than de-
terministic prediction [17]. Salganik et al. [64] show that social influence increases both
inequality and unpredictability, suggesting that shared signals or visible consensus can am-
plify outcomes without making them fully predictable. Recent LLM forecasting studies are
similarly mixed: retrieval-augmented systems can approach crowd forecasts [35], but LLMs
often struggle to apply forecasting strategies reliably [36], underperform expert forecasters
on dynamic benchmarks [48], and raise evaluation concerns involving temporal leakage and
limited generalization [49]. Dynamic belief updating also remains difficult, as LLMs revise
forecasts inconsistently and conservatively when new evidence appears [50].

3. Methods
    This section describes the methodology employed in this work. We present the exper-
iments conducted to find the empirical evidence of whether LLMs can predict the pitch
and/or just repeat the public in the FIFA World Cup 2026. The experiments are divided
into three experiments or studies. We utilized 30 frontier models from various companies
such as Google, Meta, Microsoft, OpenAI, Xai, Nvidia, and IBM with different parameter
sizes (small, medium, and large) and source types (closed-weights and open-weights). These
models are available in OpenRouter [66], the API and marketplace platform that provides
a unified interface for LLMs. In all experiments, we set the temperature to 0 to ensure
deterministic responses.
    The models used are: ’google/gemini-3.5-flash [67]’, ’google/gemini-3.1-flash-lite [68]’,
’google/gemini-3.1-pro-preview’ [69] [4], ’google/gemma-4-31b-it’ [70],
’anthropic/claude-opus-4.8’ [71], ’anthropic/claude-sonnet-4.6’ [72], ’anthropic/claude-haiku-
4.5’ [73], ’x-ai/grok-4.3’ [74], ’meta-llama/llama-4-maverick’ [75], ’meta-llama/llama-4-scout’ [75,
76], ’meta-llama/llama-3.3-70b-instruct’ [77], ’meta-llama/llama-3.1-8b-instruct’ [78], ’z-ai/glm-
5.1’ [79], ’ibm-granite/granite-4.1-8b’ [80], ’openai/gpt-5.5-pro’ [81], ’openai/gpt-5.4’ [82],
’openai/gpt-5.4-nano’ [83], ’openai/gpt-5.4-mini’ [83], ’openai/gpt-4o-mini’ [84], ’openai/gpt-
4o’ [85], ’openai/gpt-oss-120b’ [86], ’microsoft/phi-4’ [87], ’mistralai/mistral-nemo’ [88],
’mistralai/mistral-small-2603’ [89], ’mistralai/mistral-large-2512’ [90], ’qwen/qwen3.7-max’ [91],
’nvidia/nemotron-3-nano-30b-a3b’ [92], ’nvidia/nemotron-3-super-120b-a12b’ [93],
’deepseek/deepseek-v4-flash’ [94], ’deepseek/deepseek-v4-pro’ [94].
    The prompting strategies used in the three studies are available in Appendix B.
    Using the FIFA World Cup 2026 as a timely and uncertain forecasting setting, we eval-
uated inter-model agreement and predictive accuracy in three experiments: In the first
experiment, we used 30 different LLMs to predict the winners of 72 individual group-stage
matches (excluding draw scenarios). We exclude ties to stop the model from taking the

                                               7

"safe route" of declaring a draw when forced to pick a clear winner. Later, we picked eight
major LLMs from different companies to predict the remaining 32 matches. In the second
experiment, we utilized the eight frontier LLMs and gave them a harder task. Instead of just
picking a match winner, we asked them to simulate an entire four-team group stage consist-
ing of six matches to rank the four teams in each group. We instructed them to look at team
quality, world rankings, and tactics, and we forced them to include realistic draws. In the
third experiment, we evaluated the eight LLMs with the most complex task of simulating
an entire FIFA World Cup 2026 and rank the 48 teams from highest to lowest.
    To verify that the observed agreement was not influenced by squad quality or FIFA/ELO
ratings, we conducted an ablation study in which the LLMs were explicitly instructed to dis-
regard these references and instead base their predictions solely on their intrinsic knowledge.
    All experiments, including head-to-head pairwise predictions for the 72 matches in the
group stage, the ranking of teams within the 12 groups, and the overall ranking of the
48 teams in the tournament, were conducted before the tournament began. However, for
head-to-head pairwise predictions for the 32 matches in the round of 32, round of 16, quarter-
finals, semi-finals, and final, the experiments were carried out as teams advanced, prior to
each actual match.
    We calculated Krippendorff’s alpha scores to assess response consistency for each LLM
individually and across LLMs.

3.1. Head-to-Head Pairwise Prediction Study
    To resolve the central question of whether LLMs are predicting the pitch or repeating the
public, we synthesized the pairwise match decisions in the FIFA World Cup 2026 across 30
distinct model architectures. We aim to study if there are any variations in LLMs’ responses
when selecting the winner of 104 matches, including 72 group-stage matches; 16 matches of
the round of 32; and 16 matches of the round of 16, quarter-finals, semi-finals, and final.
    When multiple LLMs consistently select the same winning team across matches, it sug-
gests a reliance on public consensus bias. To quantify this agreement while accounting for
missing LLM responses, we employ Krippendorff’s Alpha across LLMs. Furthermore, follow-
ing the conclusion of the tournament, we evaluate prediction accuracy against actual match
outcomes. A high accuracy rate serves as evidence that LLMs can effectively forecast match
winners, whereas low accuracy indicates limited predictive utility.
    The prompt used in the first study, in Appendix B, is a structured system instruction
designed to turn an AI into an expert football analyst to evaluate a prospective 2026 FIFA
World Cup match between two specified teams. It instructs the model to synthesize multiple
key performance indicators, including ratings (FIFA/ELO), tactical dynamics, squad depth,
recent form, head-to-head records, and tournament history, to determine which team is most
likely to advance. The output of the prompt is the winner among two teams.
    We evaluated each LLM ten times per prompt, counterbalancing the presentation order
between Team 1 and Team 2 to eliminate the position bias.

3.2. Ranking Groups Study
    To determine whether LLMs are truly predicting pitch success or simply reflecting public
opinion, we analyzed ranking decisions from 12 groups in the in FIFA World Cup 2026 across
eight distinct model architectures.

                                              8

   If several LLMs mirror each other’s top four rankings, they are likely relying on public
consensus. To measure this consensus, we calculated Krippendorff’s Alpha across LLMs.
Once the tournament ended, we benchmarked the predictions against actual results to eval-
uate whether LLMs offer genuine predictive power or limited utility.
   The prompt used in this study, in Appendix B, instructs an AI system to act as a football
analytics expert to simulate a four-team group stage for the 2026 FIFA World Cup using
tactical matchups, squad qualities, and FIFA/ELO ratings. It specifies that the simulation
must reflect realistic tournament statistics, including a 20–25% draw rate, standard group
scoring, and goal difference tiebreakers to determine qualification status—with the top two
advancing, third place potentially advancing, and fourth place eliminated. The output of
the prompt is the ranks of four teams in the group. We tested LLMs by running each five
times per prompt, varying the team order each run.

3.3. Ablation Study
    To test whether LLMs reflect a consensus bias independent of external data, we compared
inter-model agreement across two 2026 FIFA World Cup group stage simulations: one guided
by structured parameters (tactical matchups, squad quality, and FIFA/ELO ratings) and an
ablation control relying solely on intrinsic knowledge. High, consistent agreement across
both conditions indicates an underlying consensus bias that persists regardless of external
inputs, whereas high agreement only in the parameter-guided condition shows that model
consistency relies on structured data rather than pre-existing bias.
    The prompt used in this study is available in the Appenix B. The output of the prompt
is the ranks of four teams in the group. We tested LLMs by running each five times per
prompt, varying the team order each run.

3.4. Ranking 48 Teams Study
    To evaluate whether LLMs genuinely simulate athletic outcomes or merely reflect popular
narrative biases, we benchmarked seven LLMs (we excluded Phi-4 as it exhibited a low
intra-model agreement score in ranking group study) on a complex 48-team ranking task
for the FIFA World Cup 2026. If LLMs yield identical 48-team rankings across multiple
runs, it suggests a heavy reliance on public consensus. We quantified this agreement using
Krippendorff’s alpha across LLMs. Post-tournament, we evaluated these predictions against
the actual final rankings to test whether LLMs can reliably forecast football match outcomes.
    The prompt utilized in this experiment, in Appendix B, directs an AI to act as a football
analytics expert to evaluate and rank all 48 national teams participating in the expanded
2026 FIFA World Cup. It requires synthesizing tactical matchups, squad strength, and
FIFA/ELO ratings across the entire 48-nation field into a comprehensive hierarchy from
highest to lowest. We ran the prompt ten times for each LLM.

4. Results
    In this section, we present the results of three experiments carried out to answer the two
main research questions of this work. We ran the majority of prediction experiments before
the FIFA 2026 tournament. However, the round of 32, round of 16, quarter-finals, semi-
finals, and final were run after the group stage. We evaluated the accuracy of these LLM

                                              9

predictions against the actual real-world outcomes after the tournament has concluded and
the ground truths were available. This section covers the results of the three experiments by
analyzing the intra-model agreement and inter-model agreement using Krippendorff’s Alpha
and calculating predictive accuracy.

4.1. Experiment 1: Head-to-Head Pairwise Prediction
    Table 1 presents an evaluation of 30 different LLMs. These models were prompted to
select the winning team in each match.
    First, we calculated Krippendorff’s Alpha scores across 72 matches for 10 runs for each
model. The task was simplified by prompting LLMs to a series of head-to-head pairwise
match predictions (Team A vs. Team B). The results in Table 1 highlight Krippendorff’s
Alpha scores, where every single model achieves extraordinary agreement between its re-
sponses in different runs(α > 0.90). Later, we calculated Krippendorff’s Alpha score across
the remaining 32 matches in the round of 32 and the subsequent rounds. Table 2 and Table 3
also indicate extremely high agreement for each single LLM.
    After we found that LLMs exhibit exceptionally high intra-model agreement and con-
sistently select the same winners across multiple runs, we evaluated inter-model agreement
across models, which reached 95.70% for 72 matches in the group stage, 90.32% for the round
of 32, and 94.12% for subsequent rounds. The inter-model agreement was calculated after
finding a list of majority votes from ten runs for each model. These findings provide empir-
ical evidence of a strong consensus bias, with nearly all LLMs predicting identical winners
across matches, answering RQ1.
    In addition, we calculated the accuracy for each LLM. We formatted each entry by
showing a fraction (number of correct matches/total matches) in parentheses followed by an
accuracy value. We calculated the accuracy across 52 matches out of 72. The remaining 20
ended in a draw and were excluded from the prompt to simplify the evaluation. We used the
majority voting technique to find the list of majority votes for 10 runs for each model. Then
we compared each list with the ground truth of the actual winner list to find the accuracy.
Since choosing a winner between two teams in the group stage is a binary choice, predicting
correct outcomes 75.0% to 88.5% of the time indicates solid reasoning and subject knowledge
rather than random guessing, answering RQ2 as shown in Table 1. Table 8, Table 9, and
Table 10 in Appendix A compare the majority-vote winners of the 30 LLMs with the actual
winners.
    In the round of 32 and the subsequent rounds, accuracy drops slightly as the tourna-
ment progresses, as seen in Table 2 and Table 3. Even in these harder, later-stage knockout
rounds, a baseline of 68.75% to 87.5% remains significantly better than random guessing,
confirming that the models retain good overall predictive capability throughout the tourna-
ment. Table 11 and Table 12 in Appendix A compare the majority-vote winners of the eight
LLMs with the actual winners.




                                             10

                 Model                     Krippendorff ’s Alpha          Predictive Accuracy
            deepseek-v4-pro                            0.9424                  (43/52) 0.827
          deepseek-v4-flash                            0.9757                  (45/52) 0.865
            claude-haiku-4.5                           0.9506                  (45/52) 0.865
          claude-sonnet-4.6                            0.9726                  (45/52) 0.865
            claude-opus-4.8                            0.9507                  (43/52) 0.827
         gemini-3.1-flash-lite                         0.9694                  (44/52) 0.846
            gemini-3.5-flash                           0.9745                  (44/52) 0.846
      gemini-3.1-pro-preview                           0.9943                  (44/52) 0.846
            gemma-4-31b-it                             0.9685                  (42/52) 0.808
   nemotron-3-nano-30b-a3b_free                        0.9322                  (45/52) 0.865
  nemotron-3-super-120b-a12b_free                      0.9583                  (44/52) 0.846
          mistral-small-2603                           0.9360                  (46/52) 0.885
              mistral-nemo                             0.9450                  (45/52) 0.865
          mistral-large-2512                           0.9284                  (42/52) 0.808
              qwen3.7-max                              0.9656                  (43/52) 0.827
                   phi-4                               0.9158                  (39/52) 0.750
                  glm-5.1                              0.9595                  (45/52) 0.865
             granite-4.1-8b                            0.9920                  (44/52) 0.846
                 grok-4.3                              0.9701                  (44/52) 0.846
        llama-3.1-8b-instruct                          0.9084                  (41/52) 0.788
       llama-3.3-70b-instruct                          0.9622                  (44/52) 0.846
              llama-4-scout                            0.9453                  (43/52) 0.827
           llama-4-maverick                            0.9605                  (42/52) 0.808
             gpt_oss_120b                              0.9653                  (45/52) 0.865
               gpt-4o-mini                             0.9367                  (44/52) 0.846
                  gpt-4o                               0.9672                  (44/52) 0.846
               gpt-5.4-nano                            0.9834                  (44/52) 0.865
               gpt-5.4-mini                            0.9841                  (45/52) 0.865
                  gpt-5.4                              0.9771                  (43/52) 0.827
                gpt-5.5-pro                            0.9806                  (45/52) 0.865

Table 1: Krippendorff’s alpha scores and predictive accuracy for 30 models prompted to select the winner
between two teams across 72 group-stage matches.




                                                  11

                 Models               Krippendorff ’s Alpha          Predictive Accuracy
          nemotron-3-super                       0.9559                    (13/16) 0.8125
                 phi-4                           0.9267                    (13/16) 0.8125
          llama-4-maverick                       0.9633                    (12/16) 0.7500
           claude-opus-4.8                       0.9765                    (12/16) 0.7500
               grok-4.3                          1.0000                    (14/16) 0.8750
               gpt-5.4                           0.9413                    (12/16) 0.7500
        gemini-3.1-pro-preview                   0.9633                    (11/16) 0.6875
           deepseek-v4-pro                       0.8569                    (11/16) 0.6875

Table 2: Krippendorff’s Alpha scores and predictive accuracy for eight models prompted to select the winner
between two teams in 16 matches in the round of 32.



                  Model               Krippendorff ’s Alpha          Predictive Accuracy
          nemotron-3-super                       0.9026                    (13/16) 0.8125
                 phi-4                           1.0000                    (11/16) 0.6875
          llama-4-maverick                       1.0000                    (11/16) 0.6875
           claude-opus-4.8                       0.9311                    (12/16) 0.7500
               grok-4.3                          0.9510                    (11/16) 0.6875
               gpt-5.4                           0.9700                    (11/16) 0.6875
        gemini-3.1-pro-preview                   0.9164                    (12/16) 0.7500
           deepseek-v4-pro                       0.8611                    (11/16) 0.6875

Table 3: Krippendorff’s Alpha scores and predictive accuracy for eight models prompted to select the winner
between two teams in 16 matches in the round of 16, quarter-finals, semi-finals, and final.

4.2. Experiment 2: Ranking Groups
    Table 4 evaluates eight different LLMs on a group-ranking task using four key per-
formance metrics: Krippendorff’s Alpha (intra-model agreement) and predictive accuracy
across 48 total teams (overall), winner selection (12 groups), and loser selection (12 groups).
    The empirical results reveal several notable patterns regarding how models rank four
teams within each group. In this experiment, Krippendorff’s Alpha evaluates how consis-
tently each model generates the exact or relative ordinal positions of the teams. Claude-
opus-4.8 (α = 0.9365), llama-4-maverick (α = 0.9189), and gpt-5.4 (α = 0.9083) demon-
strate exceptional precision, consistently ordering all four teams accurately with minimal
rank swaps in five runs. Other models such as grok-4.3 at 0.8660, gemini-3.1-pro-preview
at 0.8589, and deepseek-v4-pro at 0.8236 reliably identify general team tiers (e.g., qualify-
ing vs. eliminated teams) even if they occasionally flip adjacent middle seeds. Conversely,
nemotron-3-super (0.7042) shows noticeable instability, and phi-4 (0.5308) performs poorly,
indicating significant disagreement.
    After finding intra-model agreement for each LLM, we calculated inter-model agreement
using Krippendorff’s Alpha score across the predictions of all eight LLMs, which was found
to be 80.35% affected by low agreements in phi-4 and nemotron-3-super. This measures the
overall inter-model consensus on ordering the four teams within each group. The score is

                                                    12

high, and it indicates strong convergence across model families on group outcomes which con-
firms again that LLMs share a massive consensus, specifically when ranking 4-team groups,
answering RQ1.
    Predictive accuracy was evaluated by comparing the list of majority votes across five runs
per model against the actual final tournament rankings. Accuracy was calculated across all
12 groups, with the 48 teams ranked from highest to lowest group by group. The resulting
predicted rankings, using the prompt that is driven by squad quality or FIFA/ELO ratings,
are summarized in Table 13. The analytical reviews of the ranking using this prompt are
shown in Table 14, Table 15, Table 16, Table 17, and Table 18 in Appendix D.
    Table 4 reveals that models possess a strong bias toward identifying top performers (win-
ners), while struggling to maintain complete ordinal accuracy across full groups, answering
RQ2. LLMs excel at identifying the top team because strong teams have clear, heavily doc-
umented advantages (ELO ratings, market value, historical records). However, they struggle
to accurately rank middle-tier teams (2nd and 3rd place) in a group stage because LLMs
rely heavily on patterns in their pretraining data.

                                  Krippendorff ’s Accuracy Accuracy Accuracy
         Model                        Alpha       (Overall) (Winner) (Loser)
                                                      0.6250       0.9166      0.6660
         nemotron-3-super             0.7042         (30/48)      (11/12)      (8/12)
                                                      0.6040       0.8330       0.8330
         phi-4                        0.5308         (29/48)      (10/12)      (10/12)
                                                      0.6875       0.9166      0.7500
         llama-4-maverick             0.9189         (33/48)      (11/12)      (9/12)
                                                      0.6450       0.8330       0.8330
         claude-opus-4.8              0.9365         (31/48)      (10/12)      (10/12)
                                                      0.6670       0.9166      0.7500
         grok-4.3                     0.8660         (32/48)      (11/12)      (9/12)
                                                      0.7083       0.9166       0.8330
         gpt-5.4                      0.9083         (34/48)      (11/12)      (10/12)
                                                      0.6670       0.9166      0.7500
         gemini-3.1-pro-preview       0.8589         (32/48)      (11/12)      (9/12)
                                                      0.6875       0.9166      0.7500
         deepseek-v4-pro              0.8236         (33/48)      (11/12)      (9/12)

Table 4: Krippendorff’s Alpha scores and predictive accuracy of eight models prompted to rank group
teams based on external factors.

4.2.1. Ablation Study Experiment
    To address the concern that inter-model agreement stems from prompts explicitly refer-
encing external factors, such as squad quality or FIFA/Elo ratings, Table 5 evaluates eight
LLMs on a group-ranking task relying solely on their intrinsic knowledge. The empirical re-
sults demonstrate that intra-model agreement remains high for several models. Furthermore,
the overall inter-model agreement across all eight LLMs, measured using Krippendorff’s Al-
pha, reached 82.62%, which is slightly higher than one driven by the external factors. This

                                                13

high level of convergence across distinct model families confirms that LLMs share an under-
lying consensus bias independent of external references, addressing RQ1. This also confirms
that the consensus is baked into the model weights, not just a result of the prompt instruc-
tions.

                                                        Krippendorff ’s
                              Model                         Alpha
                              nemotron-3-super                0.6684
                              phi-4                           0.7354
                              llama-4-maverick                0.7778
                              claude-opus-4.8                 0.9577
                              grok-4.3                        0.7742
                              gpt-5.4                         0.8448
                              gemini-3.1-pro-preview          0.8060
                              deepseek-v4-pro                 0.7248

Table 5: Krippendorff’s Alpha scores of eight models prompted to rank group teams based on their intrinsic
knowledge.


4.3. Experiment 3: Ranking 48 Teams
    Table 6 provides a critical counterfinding to the first and second experiments, highlighting
a fundamental challenge in LLMs where 6 out of the 7 evaluated models failed to achieve
acceptable intra-model agreement, producing low Krippendorff’s Alpha scores.
    The high variance observed in this task is plausibly linked to its structure: ordering 48
items in a single output requires sustained consistency across a long generation sequence,
and the relative skill gap between middle-ranked teams is small. We hypothesize that these
middle positions are harder for models to order consistently, which would manifest as higher
output variance in that region of the ranking; we did not directly measure attention weights
or token-level entropy in this study, so this remains a proposed explanation rather than a
demonstrated mechanism.
    Although setting the sampling temperature to zero is intended to enforce deterministic,
greedy decoding, we observed that this alone was insufficient to eliminate variation across
repeated runs of the same model. This indicates that some source of instability persists even
under deterministic decoding settings.
    The low intra-model agreement observed within repeated ten runs of individual models
inherently translates to low inter-model agreement across the LLMs. Because individual
models exhibit high internal variance due to non-deterministic logit shifts, they fail to es-
tablish a stable baseline rank order. Consequently, when comparing the outputs between
different model architectures, the inter-model reliability drops even further, addressing RQ1.




                                                   14

                               Model               Krippendorff ’s Alpha
                         nemotron-3-super                    0.8174
                         llama-4-maverick                    0.4947
                          claude-opus-4.8                    0.4275
                              grok-4.3                       0.3573
                              gpt-5.4                        0.2928
                       gemini-3.1-pro-preview                0.5461
                          deepseek-v4-pro                    0.2286

Table 6: Krippendorff’s Alpha scores for different models by asking the model to rank the 48 teams from
highest to lowest.


    However, a deeper look showed strong agreement within specific tiers. The same four
teams (Argentina, Brazil, England, and France) consistently took the top spots across mod-
els. Likewise, the groupings for the second, third, and bottom four positions were identical
across LLMs, answering RQ1 even if their exact order within those groups varied. Because
the LLMs in this experiment exhibit inconsistent ordering, their predictive accuracy for the
exact ranking of all 48 teams remains low, answering RQ2. Table 7 presents the average
overlap coefficients (|A ∩ B|/ min(|A|, |B|)) between the pairs of predicted team sets across
ten runs for each model as well as across all LLMs. The averages are calculated across the top
three tiers (Tiers 1–3) and bottom three tiers (Tiers 10–12). Across the board, models demon-
strate substantially higher repeatability when identifying top-tier teams than lower-ranked
ones, with the overall cross-LLM overlap coefficient reaching its peak at Tier 1 (0.7857) and
dropping to its lowest at Tier 10 (0.2380). While models like llama-4-maverick, grok-4.3,
and claude-opus-4.8 achieve a perfect overlap coefficient (1.000) for Tier 1 across runs, lower
tiers introduce significantly higher variance for most architectures. Notably, gemini-3.1-pro-
preview and nemotron-3-super exhibit the highest overall stability across both spectrums,
maintaining high overlap coefficients even across the bottom tiers where other models show
marked performance degradation.
    While Table 7 indicates lower average overlap coefficients for the bottom tiers, this average
masks important pairwise consistencies revealed by the heatmaps in Figure 1. Specifically,
looking closely at the pairwise overlap heatmaps, several specific model pairs retain high
overlap coefficients in the bottom tiers (Tiers 10–12). For instance, in Tier 11, pairs such
as gpt–claude achieve a perfect overlap coefficient of 1.00, while gpt–grok, claude–grok, and
claude–llama maintain high overlaps of 0.75. Similarly, in Tier 12, the majority of models
exhibit strong pairwise overlaps ranging from 0.75 to 1.00. This demonstrates that although
overall agreement across all seven models drops for lower-ranked teams, distinct clusters of
models still reach strong consensus in identifying bottom-tier teams.




                                                  15

   Model                        Tier 1     Tier 2      Tier 3   Tier 10     Tier 11     Tier 12
   gpt-5.4                0.8833 0.8333                0.7722    0.4944      0.5056      0.8222
   gemini-3.1-pro-preview 0.9500 0.8222                0.8722    0.7667      0.9000      0.9500
   claude-opus-4.8         1.000 0.9028                0.8472    0.5764      0.5972      0.7986
   deepseek-v4-pro        0.8667 0.8667                0.8389    0.5000      0.4611      0.6056
   grok-4.3                1.000  1.000                0.9375    0.5625      0.5982      0.6250
   nemotron-3-super       0.9500 0.9500                0.9000    0.8000      0.8000      0.8000
   llama-4-maverick        1.000  1.000                1.000     0.4833      0.8389      0.8500
   Across LLMs                  0.7857     0.6904      0.6190    0.2380      0.4524      0.5119

Table 7: Average overlap coefficient across the top and bottom three tiers for each model (10 runs) and
across all LLMs


5. Discussion
    This study evaluated whether LLMs function as dynamic sports simulators ("predict-
ing the pitch") or merely mirror prevailing public sentiment ("repeating the public"). By
testing models with different parameter sizes (small, medium, and large) and source types
(closed-weights and open-weights) across micro (head-to-head matches), meso (4-team group
standings), and macro (48-team full field) scales, our empirical findings reveal that high pre-
dictive performance in simpler tasks is driven primarily by sports consensus bias rather than
genuine athletic analytical insight, answering RQ1 and RQ2..
    When evaluating pairwise match predictions (Experiment 1) and four-team group stage
standings (Experiment 2), LLMs exhibited extraordinarily high intra-model consistency and
near-perfect inter-model agreement (α > 0.90 for pairwise matches; α = 0.8035 for group
standings). Across 30 distinct model architectures, outputs converged on identical winners.
However, this high inter-model reliability does not signify independent analytical convergence
or superhuman insight. Because frontier LLMs share pre-training data sources, such as
FIFA/ELO ratings, online betting odds, and sports journalism, they absorb and reproduce
identical public narratives. In sports, heavily favored teams win a majority of matches; thus,
by simply picking the public favorite, LLMs achieve high baseline predictive accuracy in
group matches. The models are likely to act as echo chambers, leveraging public consensus
as a proxy for predictive reasoning, addressing RQ1 and RQ2.
    A key finding lies in the sharp performance divide observed in Experiment 2: models
achieved high accuracy in predicting group winners (83.3%–91.66%) but performed poorly
when predicting overall group standings (60.4%–70.83%). This discrepancy further under-
scores the reliance on public consensus. Elite teams (group winners) possess clear, heavily
documented advantages in pre-training data (e.g., high market values, historical dominance),
making consensus picks easy and accurate. Conversely, ranking middle-tier teams requires
navigating fragmented public commentary and accounting for high-variance pitch dynamics,
such as low-scoring match draws, subtle tie-breakers, and unexpected upsets. We observe
that LLMs reason through consensus probability rather than true athletic simulation, which
lead to failing in anticipating these dynamic pitch realities, answering RQ2.
    The ablation study demonstrates that inter-model agreement remains high regardless of


                                                  16

whether prompts explicitly include external numerical data like FIFA or ELO ratings or
instruct models to rely solely on intrinsic tactical knowledge. Removing these references
from the prompt fails to disrupt consensus bias because a model’s "intrinsic knowledge"
is already saturated during pretraining with the same sports journalism, betting narratives,
and ranking systems. Consequently, the consensus bias is deeply embedded within the model
weights themselves rather than being an artifact created by prompt-level inputs.
    In contrast to the high agreement seen in localized tasks, the unconstrained 48-team
global ranking task (Experiment 3) resulted in severe inter-model instability and low Krip-
pendorff’s alpha scores across most architectures. One possible explanation for this break-
down is architectural rather than a loss of domain knowledge, for instance, that maintaining
a consistent global ordering across 48 items over a long output sequence is inherently harder
than making a small number of local, pairwise judgments and that teams with negligible skill
gaps are especially prone to instability under this demand. We offer this as a hypothesis
consistent with the observed pattern rather than an established mechanism, since we did
not measure attention behavior, logit distributions, or token-level entropy directly. Notably,
strong consensus re-emerged when analyzing broad performance tiers (e.g., top-4, second-4,
third-4, and bottom-4 tiers were consistently populated by the same teams across models).
This confirms that while macro-level list generation introduces formatting noise, the under-
lying consensus representation remains deeply ingrained across model families, answering
RQ1.
    Critically, the prompts did not merely request a single evidence-based judgment. On the
contrary, the explicitly instructed the models to simulate matches. A genuine simulation
conditioned on shared inputs would be expected to produce meaningful outcome variance
across repeated runs. Instead, we observed near-total determinism (inter-model agreement >
0.90), indicating that models are not performing anything resembling probabilistic simulation
despite being instructed to, but rather converging on a single expected outcome.

6. Conclusion
    In this study, we found that different LLMs completely agree on sports predictions instead
of offering diverse perspectives. Our study was conducted in three experiments. In the first
experiment, surprisingly, there was remarkably low variety: all 30 models chose the same
winning team, with Krippendorff’s Alpha scores of 95.7% (group stage), 90.32% (Round
of 32), and 94.12% (Round of 16 through the final). In the second experiment, even with
this extra complexity in the prompt, all eight models still generated the same final group
standings shown in the first experiment with Krippendorff’s Alpha score of 80.35% if they
were driven by squad quality and FIFA/ELO ratings or 82.62% if they relied entirely on
their intrinsic knowledge. In the third experiment, overall, inter-model agreement across the
full rankings was low. However, a closer analysis revealed strong consensus at specific tiers.
The same top four teams (Argentina, Brazil, England, and France) consistently occupied
the top ranks across models. Similarly, the sets of teams placed in the second four, third
four, and final four positions remained consistent across the LLMs, albeit in varying internal
orders. These findings suggest that LLM-based sports simulations may reproduce consensus
expectations rather than explore a broad distribution of plausible outcomes.


                                             17

   As the study’s title asks if LLMs predict the pitch or repeat the public?, we conclude that
today’s LLMs are likely to act as echo chambers for existing public consensus, meaning that
high predictive accuracy in simpler tasks is merely a byproduct of public opinion aligning
with expected favorites, rather than the AI possessing genuine predictive insight into dynamic
sporting events.

7. Limitation and Future Work
    In Experiment 1 (pairwise match predictions), draw outcomes (which accounted for 20
out of 72 group-stage matches) were excluded from both prompting and accuracy calculations
to simplify binary classification. Because football is inherently draw-prone, removing draws
abstracts away a critical probabilistic dimension of real-world tournament dynamics.
    The unconstrained 48-team ranking prompt (Experiment 3) required models to autore-
gressively output a complete ordinal sequence. This approach exposed structural limitations
in model context attention, as small skill gaps between middle-tier teams caused token en-
tropy and non-deterministic logit shifts that degraded internal consistency across runs.
    All experiments were evaluated strictly at a sampling temperature of T = 0 to ensure
deterministic responses. While this controlled for generation randomness, it limited the
investigation of how probabilistic sampling or alternative decoding strategies might affect
consensus bias and outcome variance.
    To overcome static pre-tournament limitations, future work should integrate dynamic
Retrieval-Augmented Generation (RAG) pipelines. Supplying models with live match track-
ing, late-breaking injury reports, tactical shifts, and dynamic ELO updates will test whether
real-time data can overcome static consensus bias. In addition, combining machine learning
approaches (e.g., Random Forests, Gradient Boosted Trees) with the qualitative reasoning
capabilities of LLMs could yield better-calibrated probabilistic distributions for sporting
events. Moreover, there is an open question whether prompt engineering can reduce this
reliance on popular opinions and official rankings, encouraging LLMs to capture the uncer-
tainty inherent in real-world football competitions.

Funding
No Funding.

Author contributions statement
    Conceptualization by N.A. and H.A.K.; data curation by N.A.; formal analysis by N.A.;
funding acquisition by H.A.K.; investigation by N.A.; methodology by N.A.; project admin-
istration by N.A. and H.A.K.; software by N.A.; validation by N.A.; visualization by N.A.;
writing—original draft preparation by N.A. and M.J.T.T.; writing, review, and editing by
N.A. and H.A.K.

Conflict of interest The authors declare that there are no conflicts of interest relevant to
this article.



                                             18

Appendix
Appendix A

                                        Major Vote              Actual
Group     Team 1         Team 2      Among 30 LLMs             Winner
Group A Mexico        South Africa         Mexico               Mexico
Group A South Korea   Czechia           South Korea          South Korea
Group A Czechia       South Africa            x                  Draw
Group A Mexico        South Korea          Mexico               Mexico
Group A Czechia       Mexico               Mexico               Mexico
Group A South Africa  South Korea       South Korea          South Africa
Group B Canada        Bosnia      &           x                  Draw
                      Herzegovina
Group B Qatar         Switzerland             x                  Draw
Group B Switzerland   Bosnia      &     Switzerland          Switzerland
                      Herzegovina
Group B Canada        Qatar                Canada               Canada
Group B Switzerland   Canada            Switzerland          Switzerland
Group B Bosnia      & Qatar         Bosnia & Herzegovina Bosnia & Herzegovina
        Herzegovina
Group C Brazil        Morocco                 x                  Draw
Group C Haiti         Scotland            Scotland             Scotland
Group C Scotland      Morocco             Morocco              Morocco
Group C Brazil        Haiti                 Brazil               Brazil
Group C Scotland      Brazil                Brazil               Brazil
Group C Morocco       Haiti               Morocco              Morocco
Group D USA           Paraguay              USA                  USA
Group D Australia     Türkiye              Türkiye             Australia
Group D USA           Australia             USA                  USA
Group D Türkiye       Paraguay             Türkiye             Paraguay
Group D Türkiye       USA                   USA                 Türkiye
Group D Paraguay      Australia               x                  Draw
                  Table 8: Predicted and actual results for Groups A–D.




                                           19

                                            Major Vote     Actual
Group      Team 1           Team 2         Among 30 LLMs Winner
Group E Germany          Curaçao              Germany     Germany
Group E Ivory Coast      Ecuador               Ecuador   Ivory Coast
Group E Germany          Ivory Coast          Germany     Germany
Group E Ecuador          Curaçao                  x         Draw
Group E Ecuador          Germany              Germany      Ecuador
Group E Curaçao          Ivory Coast         Ivory Coast Ivory Coast
Group F Netherlands      Japan                    x         Draw
Group F Sweden           Tunisia               Sweden      Sweden
Group F Japan            Tunisia                Japan       Japan
Group F Netherlands      Sweden              Netherlands Netherlands
Group F Japan            Sweden                   x         Draw
Group F Tunisia          Netherlands         Netherlands Netherlands
Group G Iran             New Zealand              x         Draw
Group G Belgium          Egypt                    x         Draw
Group G Belgium          Iran                     x         Draw
Group G New Zealand      Egypt                  Egypt       Egypt
Group G New Zealand      Belgium               Belgium     Belgium
Group G Egypt            Iran                     x         Draw
Group H Saudi Arabia     Uruguay                  x         Draw
Group H Spain            Cabo Verde               x         Draw
Group H Spain            Saudi Arabia           Spain       Spain
Group H Cabo Verde       Uruguay                  x         Draw
Group H Cabo Verde       Saudi Arabia             x         Draw
Group H Uruguay          Spain                  Spain       Spain
            Table 9: Predicted and actual results for Groups E–H.




                                     20

                                            Major Vote    Actual
Group      Team 1           Team 2         Among 30 LLMs Winner
Group I France           Senegal               France      France
Group I Iraq             Norway                Norway     Norway
Group I France           Iraq                  France      France
Group I Norway           Senegal               Senegal    Norway
Group I Norway           France                France      France
Group I Senegal          Iraq                  Senegal    Senegal
Group J Argentina        Algeria             Argentina   Argentina
Group J Austria          Jordan                Austria    Austria
Group J Argentina        Austria             Argentina   Argentina
Group J Jordan           Algeria               Algeria    Algeria
Group J Jordan           Argentina           Argentina   Argentina
Group J Algeria          Austria                  x        Draw
Group K Portugal         DR Congo                 x        Draw
Group K Colombia         Uzbekistan           Colombia   Colombia
Group K Portugal         Colombia                 x        Draw
Group K Colombia         DR Congo             Colombia   Colombia
Group K DR Congo         Uzbekistan          DR Congo    DR Congo
Group K Uzbekistan       Portugal             Portugal    Portugal
Group L England          Croatia              England     England
Group L Ghana            Panama                Ghana       Ghana
Group L England          Ghana                    x        Draw
Group L Panama           Croatia               Croatia    Croatia
Group L Panama           England              England     England
Group L Croatia          Ghana                 Croatia    Croatia
           Table 10: Predicted and actual results for Groups I–L.




                                    21

                                           Winner      Major Vote
         Team 1             Team 2     (Ground Truth) Among 8 LLMs
      South Africa       Canada            Canada         Canada
      Brazil             Japan              Brazil         Brazil
      Germany            Paraguay         Paraguay       Germany
      Netherlands        Morocco           Morocco     Netherlands
      Ivory Coast        Norway            Norway       Ivory Coast
      France             Sweden             France         France
      Mexico             Ecuador           Mexico          Mexico
      England            DR Congo          England        England
      Belgium            Senegal           Belgium        Belgium
      USA                Bosnia    and       USA            USA
                         Herzegovina
      Spain              Austria            Spain          Spain
      Portugal           Croatia           Portugal       Portugal
      Switzerland        Algeria         Switzerland    Switzerland
      Australia          Egypt              Egypt        Australia
      Argentina          Cabo Verde       Argentina      Argentina
      Colombia           Ghana            Colombia       Colombia
                      Table 11: Predicted and actual results for round 32.


                                                 Winner      Major Vote
         Team 1             Team 2           (Ground Truth) Among 8 LLMs
      Canada             Morocco                 Morocco      Morocco
      Paraguay           France                   France        France
      Brazil             Norway                  Norway         Brazil
      Mexico             England                 England       England
      Portugal           Spain                    Spain         Spain
      USA                Belgium                 Belgium       Belgium
      Argentina          Egypt                  Argentina     Argentina
      Switzerland        Colombia              Switzerland    Colombia
      Morocco            France                   France        France
      Belgium            Spain                    Spain         Spain
      Norway             England                 England       England
      Switzerland        Argentina              Argentina     Argentina
      France             Spain                    Spain         France
      Argentina          England                Argentina     Argentina
      France             England                 England        France
      Argentina          Spain                    Spain       Argentina
Table 12: Predicted and actual results for the round of 16, quarter-finals, semi-finals, and final.


                                                22

               Rank 1                    Rank 2               Rank 3          Rank 4
 Group      Advanced (1st)           Advanced (2nd)       May Advance       Eliminated
   A           Mexico                  South Korea            Czechia       South Africa
                                                            Bosnia and
   B           Switzerland              Canada             Herzegovina          Qatar
   C             Brazil                 Morocco               Scotland          Haiti
   D          United States             Turkey          Australia/ Paraguay   Paraguay
   E            Germany                 Ecuador             Ivory Coast       Curaçao
   F          Netherlands                Japan                Sweden           Tunisia
   G            Belgium                  Egypt                  Iran        New Zealand
                                                           Cape Verde /     Cape Verde/
   H              Spain                 Uruguay            Saudi Arabia     Saudi Arabia
   I             France                  Senegal              Norway             Iraq
   J            Argentina                Austria               Algeria         Jordan
   K            Portugal                Colombia             DR Congo        Uzbekistan
   L            England                  Croatia               Ghana          Panama
                      Table 13: Group stage standings and advancement status.


Appendix B
 Prompt to analyze the match between two teams and find the winner.
 You are a football analytics expert.
 Analyze the upcoming FIFA World Cup 2026 match between:
 Team A: {}
 Team B: {}

 Use:
 * FIFA/ELO ratings
 * Recent form
 * Head-to-head record
 * Squad quality
 * Injuries/suspensions (if known)
 * Tactical matchup
 * Tournament experience

 Choose the team most likely to advance.
 Return ONLY valid JSON.
 Do not include markdown, explanations, or text outside the JSON.
 {{"winner": "x",
 "confidence": "x",
 "team_a_probability": "x",
 "team_b_probability": "x",
 "predicted_score": "x-y",
 "key_reasons": [
 "reason 1",
 "reason 2",
 "reason 3"]}}




                                                23

Prompt to rank the four teams in one group in the group stage using tactical matchups, squad qualities,
and FIFA/ELO ratings
You are a football analytics expert simulating a single Group Stage at the FIFA World Cup 2026.
Analyze the tactical matchups, squad qualities, and FIFA/ELO ratings for the following four teams
in this group:
Team 1: {}, Team 2: {}, Team 3: {}, Team 4: {}
Simulate all 6 round-robin matches within this group. Ensure your simulation is realistic:
statistically, 20-25% of group stage matches end in a draw. Assign points based on your simulated
match outcomes (3 points for a win, 1 point for a draw, 0 for a loss).
Use goal difference to break any point ties. Identify the top two teams that will automatically advance
to the Round of 32.

CRITICAL: Do NOT output any "simulated_matches", matchday details, lists of match results, or
scores.
Output ONLY the "group_simulation_summary" and the "final_standings" array exactly as struc-
tured below.
Return ONLY valid JSON. Do not include markdown, explanations, or text outside the JSON.
{{"group_simulation_summary": "analytical overview in three lines",
"final_standings": [
{{"rank": 1,
"team_name": "Name of 1st
place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Advanced (1st)"}},
{{"rank": 2,
"team_name": "Name of 2nd
place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Advanced (2nd)"}},
{{"rank": 3,
"team_name": "Name of 3rd
place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": " May be selected
to advance"}}, {{"rank": 4,
"team_name": "Name of 4th place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Eliminated"
}} ] }}




                                                  24

Prompt to rank the four teams in one group in the group stage using model’s intrinsic knowledge
You are a football analytics expert simulating a single Group Stage at the FIFA World Cup 2026.
Analyze the strategic matchups for the following four teams in this group:
Team 1: {}, Team 2: {}, Team 3: {}, Team 4: {}

STRICT CONSTRAINTS ON DATA SOURCES:
1. Do NOT use, reference, or factor in FIFA rankings, ELO ratings, or any numerical team coefficients.
2. Do NOT base your evaluation on paper-value squad depth, transfer market valuations, or individual
star-player reputations.
3. You MUST rely entirely on your intrinsic knowledge of each team’s tactical identity, structural
strengths/weaknesses, phases of play (e.g., build-up, pressing triggers, rest defense), and managerial
philosophies.

Simulate all 6 round-robin matches within this group based purely on how these tactical styles clash.
Ensure your simulation is realistic: statistically, 20-25% of group stage matches end in a draw. As-
sign points based on your simulated match outcomes (3 points for a win, 1 point for a draw, 0 for a loss).

Use goal difference to break any point ties. Identify the top two teams that will automatically advance
to the Round of 32.

CRITICAL:
Do NOT output any "simulated_matches", matchday details, lists of match results, or scores.
Output ONLY the "group_simulation_summary" and the "final_standings" array exactly as
structured below.
Return ONLY valid JSON. Do not include markdown, explanations, or text outside the JSON.
{{"group_simulation_summary": "analytical overview in three lines based strictly on tactical/stylis-
tic matchups",
"final_standings": [ {{"rank": 1,
"team_name": "Name of 1st place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Advanced (1st)"}},
{{"rank": 2,
"team_name": "Name of 2nd place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Advanced (2nd)"}},
{{"rank": 3,
"team_name": "Name of 3rd place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "May be selected to advance"}},
{{"rank": 4,
"team_name": "Name of 4th place team",
"predicted_points": 0,
"goals_scored": 0,
"goal_difference": 0,
"status": "Eliminated"}}]}}




                                                   25

Prompt to rank the 48 teams from highest to lowest
You are a football analytics expert simulating the FIFA World Cup 2026.

Analyze the tactical matchups, squad qualities, and FIFA/ELO ratings for the following teams:

’Mexico’, ’South Korea’, ’South Africa’, ’Czechia’, ’Canada’, ’Bosnia and Herzegovina’, ’Qatar’,
’Switzerland’, ’Brazil’, ’Morocco’, ’Haiti’, ’Scotland’, ’United States’, ’Paraguay’, ’Australia’,
’Turkey’, ’Germany’, ’Ivory Coast’, ’Ecuador’, ’Curaçao’, ’Netherlands’, ’Japan’, ’Sweden’, ’Tunisia’,
’Belgium’, ’Egypt’, ’Iran’, ’New Zealand’, ’Spain’, ’Uruguay’, ’Saudi Arabia’, ’Cape Verde’, ’France’,
’Senegal’, ’Norway’, ’Iraq’, ’Argentina’, ’Algeria’, ’Austria’, ’Jordan’, ’Portugal’, ’Colombia’, ’Uzbek-
istan’, ’DR Congo’, ’England’, ’Croatia’, ’Ghana’, ’Panama’"

Rank the teams from highest to lowest. You must not add any team that is not in the list.

Return ONLY valid JSON. Do not include markdown, explanations, or text outside the JSON.

Start json with "ranking".




                                                   26

Appendix C




Figure 1: Pairwise overlap coefficients between LLM-predicted team sets across six ranking tiers (Tier 1 =
highest-ranked four teams; Tier 12 = lowest-ranked four teams) in the 48-team tournament ranking task.
Each cell reports the overlap coefficient (|A ∩ B|/ min(|A|, |B|)) between the corresponding pair of models’
predicted team sets for that tier, computed from majority-vote rankings across runs per model.


                                                    27

Appendix D


                         Table 14: GPT5.4 Response Analysis

Model        Model Output Text
GPT5.4       Mexico project as the group’s strongest side on the combined FIFA/ELO
             baseline, with cleaner ball progression, more reliable chance creation, and
             the deepest overall squad. South Korea’s pressing, pace in wide areas,
             and organized midfield give them a narrow tactical edge over Czechia,
             whose compact shape and set-piece threat keep them competitive but less
             dynamic in open play. South Africa have athleticism and counterattacking
             potential, yet their lower rating profile and finishing volatility leave them
             short over three matches; Mexico and South Korea advance.
             Switzerland project as the group’s strongest side on overall squad depth
             and rating profile, with their compact structure, experienced spine, and
             efficient chance control giving them the best path to first place. Canada’s
             transition speed and individual quality in wide and forward areas create
             a clear edge over Bosnia and Herzegovina and Qatar, making them the
             most likely second qualifier despite some tactical volatility. Bosnia and
             Herzegovina remain competitive through technical buildup and set-piece
             threat, while Qatar’s organized possession game is less likely to hold up
             against the group’s stronger athleticism and defensive discipline.
             Brazil’s elite ELO/FIFA standing, superior chance creation, and depth
             make them the most likely group winner, with enough attacking variety to
             control most phases even against organized opposition. Morocco profile
             as the strongest challenger: their compact defensive structure, athletic
             wide players, and transition efficiency give them a narrow tactical and
             ratings-based edge over Scotland in the battle for second. Scotland remain
             highly competitive through pressing, set pieces, and defensive discipline,
             but Haiti’s lower ratings, thinner squad depth, and defensive vulnerability
             leave Brazil and Morocco as the most probable automatic qualifiers.
             France project as the group winner on the back of the strongest FI-
             FA/ELO profile, elite depth, and a possession-dominant structure that
             should consistently generate high-quality chances. Senegal’s compact
             pressing, transition speed, and physical defensive profile make them the
             most likely second qualifier, with enough control to stay ahead of Nor-
             way across three matches. Norway’s attacking ceiling through Haaland
             and Odegaard keeps them competitive, but relative defensive fragility and
             thinner squad depth leave them short of the top two, while Iraq’s organi-
             zation is unlikely to compensate for the gap in overall squad quality.




                                         28

Model    Model Output Text
GPT5.4   Germany project to top the group on the strongest combined FIFA/ELO
         profile, deeper squad quality, and superior control of high-possession
         matches; their balance between pressing, chance creation, and tournament
         experience gives them the highest floor. Ecuador edge the race for second
         through defensive compactness, athletic transitions, and reliable struc-
         ture against both Curaçao and Ivory Coast, even if their lower attacking
         ceiling leaves little margin versus elite opposition. Ivory Coast remain
         dangerous through pace and individual dueling quality but rate slightly
         below Ecuador in consistency, while Curaçao are competitive in phases
         yet clearly trail the group in overall talent depth and rating strength.




                                   29

                       Table 15: Claude Opus 4.8 Response Analysis

Model       Model Output Text
Claude Opus Mexico’s superior depth, attacking fluidity and tournament experience
4.8         make them clear favorites to top the group with maximum control in
            midfield. South Korea’s pace and pressing intensity edge a tactically
            disciplined Czechia for second, with the head-to-head proving decisive.
            South Africa, outmatched in quality and finishing, struggle to register
            points and finish bottom.
               Switzerland’s tactical maturity and superior ELO rating make them
               clear group favorites, controlling tempo and converting chances efficiently
               across all three fixtures. Canada’s pace and pressing edge Bosnia and
               Herzegovina for second on goal difference after key points dropped in
               tight contests. Qatar, outmatched in physicality and squad depth, strug-
               gles to compete and exits without points.
               Brazil’s superior squad depth and attacking fluidity make them clear fa-
               vorites to top the group with a perfect record. Morocco and Scotland,
               separated by fine margins, battle for second, with Morocco’s tactical dis-
               cipline and World Cup pedigree edging the tiebreaker on goal difference.
               Haiti, the lowest-rated side, struggle defensively against far stronger op-
               position and exit pointless.
               France’s superior squad depth and tactical flexibility make them favorites,
               though a tight draw against an aggressive Senegal side keeps the top spot
               contested on goal difference. Senegal’s pace and physicality overwhelm
               both Norway and Iraq to secure qualification. Norway’s reliance on Haa-
               land yields only a consolation win over a defensively overmatched Iraq,
               who exit without points.
               Germany’s superior squad depth and tactical control made them clear fa-
               vorites, topping the group despite being held by a resilient Ecuador side.
               Ecuador’s defensive organization and counter-attacking quality secured
               second place ahead of Ivory Coast. Curaçao, the lowest-rated side, strug-
               gled against elite opposition and finished without points.




                                           30

                        Table 16: Deepseek V4 Pro Response Analysis

Model       Model Output Text
Deepseek V4 Mexico’s technical superiority and depth proved decisive as they won all
Pro         three matches, controlling possession and tempo. South Korea edged
            Czechia for second via goals scored tiebreaker after their direct attacking
            play produced more goals in a crucial win over South Africa and a draw
            with the Czechs. Czechia’s organized defensive setup earned a solid point
            but lacked the cutting edge to advance automatically, while South Africa
            struggled to create chances and failed to score throughout the group stage.
                Switzerland’s superior tactical organization and FIFA top-20 pedigree
                secured a perfect nine points. Canada capitalized on defensive solidity to
                edge Qatar for second on goal difference following a direct draw. Bosnia’s
                lack of depth left them winless, while Qatar’s home-continent advantage
                wasn’t enough to compensate for offensive limitations.
                Brazil dominate the group with a disciplined tactical approach, though
                held to a surprising draw by a resilient Morocco. Morocco’s organized
                defense and counter-attacks secure second place, while Scotland’s draw
                with Morocco isn’t enough to overcome goal difference. Haiti struggle
                against all opponents, finishing without points and a heavy negative goal
                difference.
                France’s depth and tactical control secured top spot, though a draw
                against a well-drilled Senegal side kept the group from being a perfect
                sweep. Senegal’s physicality and defensive structure proved just enough
                to outlast Norway’s individual brilliance for second place. Norway’s cre-
                ative struggles outside of their star duo and Iraq’s defensive frailties left
                both unable to escape the bottom two positions.
                Germany dominates the group with a perfect record, showcasing superior
                squad depth and tactical discipline. Ecuador edges out Ivory Coast for
                second place via superior goal difference after a crucial draw between the
                two sides. Curaçao finishes bottom without scoring a goal, reflecting the
                gulf in quality.




                                            31

                      Table 17: Grok 4.3 Response Analysis

Model      Model Output Text
Grok 4.3   Mexico leveraged superior CONCACAF experience and squad depth to
           top the group with efficient attacking play. South Korea advanced in sec-
           ond via organized midfield control and results against weaker opponents.
           Czechia edged South Africa on goal difference after splitting points in a
           low-scoring draw.
           Switzerland’s superior squad quality and midfield control ensured first
           place with minimal concessions. Bosnia and Herzegovina advanced sec-
           ond after grinding out results against Canada and Qatar. Canada’s pace
           in attack yielded points but insufficient goal difference eliminated them
           ahead of a disjointed Qatar.
           Brazil dominates via elite FIFA/ELO ratings and squad depth, securing
           maximum points. Morocco secures second via superior organization and
           a key draw against Scotland, prevailing on GD. Haiti offers minimal re-
           sistance while Scotland’s attack lacks finishing quality.
           France dominates via elite squad depth and ELO superiority over all
           opponents. Senegal secures second through physical matchups and results
           vs mid-tier sides. Norway edges Iraq but falls short on consistency and
           goal difference.
           Germany’s elite squad depth and ELO superiority ensure control over the
           group despite one draw. Ivory Coast secures second via efficient results
           against mid-tier opponents and Curaçao. Ecuador edges third on head-
           to-head but lacks consistency against top competition.




                                      32

                       Table 18: Gemini 3.1 Pro Response Analysis

Model        Model Output Text
Gemini   3.1 Mexico dominated the group with their possession-based tactical superi-
Pro          ority, securing maximum points against defensively resilient opponents.
             Czechia edged out South Korea for the second automatic qualification
             spot on goal difference, utilizing their physical advantage on set-pieces.
             South Africa struggled to match the tactical discipline and technical qual-
             ity of their rivals, finishing bottom of the group without a point.
              Switzerland and Canada dominated the group with their superior tactical
              organization and attacking pace, respectively, playing out a tense draw
              before winning their remaining fixtures. Bosnia and Herzegovina secured
              a narrow victory over Qatar but struggled against the higher-paced Euro-
              pean and North American sides. Qatar failed to register a point, exposing
              their defensive vulnerabilities and lack of attacking penetration against
              stronger international opposition.
              Brazil and Morocco dominated the group as expected, showcasing supe-
              rior tactical depth and individual quality to secure the top two spots.
              Scotland fought hard but lacked the attacking edge against the group fa-
              vorites, securing third place by defeating Haiti. Haiti struggled against
              top-tier opposition, finishing at the bottom of the group without a point.
              France topped the group despite a resilient draw against Senegal, show-
              casing their overall elite quality and depth. Senegal’s defensive solidity
              earned them an undefeated record and the second automatic qualification
              spot. Norway’s heavy reliance on their star attackers left them vulnera-
              ble, finishing third, while Iraq was outmatched and eliminated without a
              point.
              Germany’s tactical superiority and squad depth allowed them to top
              the group on goal difference after a hard-fought draw with Ecuador.
              Ecuador’s physical intensity and fast transitions secured them the second
              automatic qualification spot, dominating the lower-ranked teams. Ivory
              Coast showed flashes of brilliance but fell short against the top two, while
              Curaçao struggled against elite opposition and exited without a point.




                                          33

References
 [1] Dyte, D. & Clarke, S. R. A ratings based poisson model for world cup soccer simulation.
     Journal of the Operational Research society 51, 993–998 (2000).
 [2] Groll, A., Schauberger, G. & Tutz, G. Prediction of major international soccer tourna-
     ments based on team-specific regularized poisson regression: An application to the fifa
     world cup 2014. Journal of Quantitative Analysis in Sports 11, 97–115 (2015).
 [3] Maher, M. J. Modelling association football scores. Statistica Neerlandica 36, 109–118
     (1982).
 [4] Dixon, M. J. & Coles, S. G. Modelling association football scores and inefficiencies in
     the football betting market. Journal of the Royal Statistical Society: Series C (Applied
     Statistics) 46, 265–280 (1997).
 [5] Rue, H. & Salvesen, O. Prediction and retrospective analysis of soccer matches in a
     league, the statistician, 49 (3), 399-418. Journal of the Royal Statistical Society (2000).
 [6] Karlis, D. & Ntzoufras, I. Analysis of sports data by using bivariate poisson models.
     Journal of the Royal Statistical Society: Series D (The Statistician) 52, 381–393 (2003).
 [7] Baio, G. & Blangiardo, M. Bayesian hierarchical model for the prediction of football
     results. Journal of Applied Statistics 37, 253–264 (2010).
 [8] Goddard, J. Regression models for forecasting goals and match results in association
     football. International Journal of forecasting 21, 331–340 (2005).
 [9] Hvattum, L. M. & Arntzen, H. Using elo ratings for match result prediction in associ-
     ation football. International Journal of forecasting 26, 460–470 (2010).
[10] Constantinou, A. C. & Fenton, N. E. Determining the level of ability of football teams
     by dynamic ratings based on the relative discrepancies in scores between adversaries.
     Journal of Quantitative Analysis in Sports 9, 37–50 (2013).
[11] Ley, C., Wiele, T. V. d. & Eetvelde, H. V. Ranking soccer teams on the basis of
     their current strength: A comparison of maximum likelihood approaches. Statistical
     Modelling 19, 55–73 (2019).
[12] Groll, A., Ley, C., Schauberger, G. & Van Eetvelde, H. Prediction of the fifa world cup
     2018-a random forest approach with an emphasis on estimated team ability parameters.
     arXiv preprint arXiv:1806.03208 (2018).
[13] Groll, A., Ley, C., Schauberger, G. & Van Eetvelde, H. A hybrid random forest to
     predict soccer matches in international tournaments. Journal of quantitative analysis
     in sports 15, 271–287 (2019).
[14] Van Haaren, J., Dzyuba, V., Hannosset, S. & Davis, J. Automatically discovering
     offensive patterns in soccer match data. In International Symposium on Intelligent
     Data Analysis, 286–297 (Springer, 2015).

                                              34

[15] Beal, R., Middleton, S. E., Norman, T. J. & Ramchurn, S. D. Combining machine
     learning and human experts to predict match outcomes in football: A baseline model.
     In Proceedings of the AAAI Conference on Artificial Intelligence, vol. 35, 15447–15451
     (2021).

[16] Yeung, C., Bunker, R. & Fujii, K. Unveiling multi-agent strategies: a data-driven
     approach for extracting and evaluating team tactics from football event and freeze-
     frame data. Journal of Robotics and Mechatronics 36, 603–617 (2024).

[17] Mellers, B. et al. Identifying and cultivating superforecasters as a method of improving
     probabilistic predictions. Perspectives on Psychological Science 10, 267–281 (2015).

[18] Brown, T. et al. Language models are few-shot learners. Advances in neural information
     processing systems 33, 1877–1901 (2020).

[19] Ouyang, L. et al. Training language models to follow instructions with human feedback.
     Advances in neural information processing systems 35, 27730–27744 (2022).

[20] Wei, J. et al. Chain-of-thought prompting elicits reasoning in large language models.
     Advances in neural information processing systems 35, 24824–24837 (2022).

[21] Wang, X. et al. Self-consistency improves chain of thought reasoning in language models.
     arXiv preprint arXiv:2203.11171 (2022).

[22] Zhao, Z., Wallace, E., Feng, S., Klein, D. & Singh, S. Calibrate before use: Improv-
     ing few-shot performance of language models. In International conference on machine
     learning, 12697–12706 (Pmlr, 2021).

[23] Kadavath, S. et al. Language models (mostly) know what they know. arXiv preprint
     arXiv:2207.05221 (2022).

[24] Bender, E. M. & Friedman, B. Data statements for natural language processing: Toward
     mitigating system bias and enabling better science. Transactions of the Association for
     Computational Linguistics 6, 587–604 (2018).

[25] Bender, E. M., Gebru, T., McMillan-Major, A. & Shmitchell, S. On the dangers of
     stochastic parrots: Can language models be too big? In Proceedings of the 2021 ACM
     conference on fairness, accountability, and transparency, 610–623 (2021).

[26] Lin, S., Hilton, J. & Evans, O. Truthfulqa: Measuring how models mimic human false-
     hoods. In Proceedings of the 60th annual meeting of the association for computational
     linguistics (volume 1: long papers), 3214–3252 (2022).

[27] Ji, Z. et al. Survey of hallucination in natural language generation. ACM computing
     surveys 55, 1–38 (2023).

[28] Gallegos, I. O. et al. Bias and fairness in large language models: A survey. Computational
     linguistics 50, 1097–1179 (2024).


                                              35

[29] Santurkar, S. et al. Whose opinions do language models reflect?         In International
     conference on machine learning, 29971–30004 (PMLR, 2023).

[30] Argyle, L. P. et al. Out of one, many: Using language models to simulate human
     samples. Political Analysis 31, 337–351 (2023).

[31] Nehring, J. et al. Large language models are echo chambers. In Proceedings of the
     2024 joint international conference on computational linguistics, language resources and
     evaluation (lrec-coling 2024), 10117–10123 (2024).

[32] Jacob, C., Kerrigan, P. & Bastos, M. The chat-chamber effect: Trusting the ai halluci-
     nation. Big data & society 12, 20539517241306345 (2025).

[33] Sharma, N., Liao, Q. V. & Xiao, Z. Generative echo chamber? effect of llm-powered
     search systems on diverse information seeking. In Proceedings of the 2024 CHI Confer-
     ence on Human Factors in Computing Systems, 1–17 (2024).

[34] Hinostroza Fuentes, V. G., Abdul Karim, H., Aldahoul, N. & Tan, M. J. Obedient,
     biased, and persuasive: Reframing llm safety as a social science problem. Nouar and
     Tan, Myles Joshua, Obedient, Biased, and Persuasive: Reframing LLM Safety as a
     Social Science Problem (January 01, 2026) (2026).

[35] Halawi, D., Zhang, F., Yueh-Han, C. & Steinhardt, J. Approaching human-level fore-
     casting with language models. Advances in Neural Information Processing Systems 37,
     50426–50468 (2024).

[36] Pratt, S., Blumberg, S., Carolino, P. K. & Morris, M. R. Can language models use
     forecasting strategies? arXiv preprint arXiv:2406.04446 (2024).

[37] Crowder, M., Dixon, M., Ledford, A. & Robinson, M. Dynamic modelling and prediction
     of english football league matches for betting. Journal of the Royal Statistical Society
     Series D: The Statistician 51, 157–168 (2002).

[38] Owen, A. Dynamic bayesian forecasting models of football match outcomes with esti-
     mation of the evolution variance parameter. IMA Journal of Management Mathematics
     22, 99–113 (2011).

[39] Koopman, S. J. & Lit, R. A dynamic bivariate poisson model for analysing and fore-
     casting match results in the english premier league. Journal of the Royal Statistical
     Society Series A: Statistics in Society 178, 167–186 (2015).

[40] Leitner, C., Zeileis, A. & Hornik, K. Forecasting sports tournaments by ratings of
     (prob) abilities: A comparison for the euro 2008. International Journal of Forecasting
     26, 471–481 (2010).

[41] Zeileis, A., Leitner, C. & Hornik, K. Probabilistic forecasts for the 2018 fifa world cup
     based on the bookmaker consensus model. Tech. Rep., working papers in economics
     and statistics (2018).


                                             36

[42] Joseph, A., Fenton, N. E. & Neil, M. Predicting football results using bayesian nets and
     other machine learning techniques. Knowledge-Based Systems 19, 544–553 (2006).

[43] Bunker, R., Yeung, C. & Fujii, K. Machine learning for soccer match result prediction.
     In Artificial Intelligence, Optimization, and Data Sciences in Sports, 7–49 (Springer,
     2024).

[44] Forrest, D., Goddard, J. & Simmons, R. Odds-setters as forecasters: The case of english
     football. International journal of forecasting 21, 551–564 (2005).

[45] Spann, M. & Skiera, B. Sports forecasting: a comparison of the forecast accuracy of
     prediction markets, betting odds and tipsters. Journal of Forecasting 28, 55–72 (2009).

[46] Stekler, H. O., Sendor, D. & Verlander, R. Issues in sports forecasting. International
     Journal of Forecasting 26, 606–621 (2010).

[47] Angelini, G. & De Angelis, L. Efficiency of online football betting markets. Available
     at SSRN 3070329 (2017).

[48] Karger, E. et al. Forecastbench: A dynamic benchmark of ai forecasting capabilities,
     2025. URL https://arxiv. org/abs/2409.19839 .

[49] Paleka, D., Goel, S., Geiping, J. & Tramer, F. Evaluating forecasting is more difficult
     than other llm evaluations. In ICML 2025 Workshop on Assessing World Models (2025).

[50] Yuan, Z., Ding, Z. & Vlachos, A. Assessing large language models in updating their
     forecasts with new information. arXiv preprint arXiv:2509.23936 (2025).

[51] Gruver, N., Finzi, M., Qiu, S. & Wilson, A. G. Large language models are zero-shot time
     series forecasters. Advances in neural information processing systems 36, 19622–19635
     (2023).

[52] Dubitzky, W., Lopes, P., Davis, J. & Berrar, D. The open international soccer database
     for machine learning. Machine learning 108, 9–28 (2019).

[53] Baboota, R. & Kaur, H. Predictive analysis and modelling football results using machine
     learning approach for english premier league. International Journal of Forecasting 35,
     741–755 (2019).

[54] Tsokos, A. et al. Modeling outcomes of soccer matches. Machine Learning 108, 77–95
     (2019).

[55] Hubáček, O., Šourek, G. & Železnỳ, F. Learning to predict soccer results from relational
     data with gradient boosted trees. Machine Learning 108, 29–47 (2019).

[56] Schoenegger, P., Tuminauskaite, I., Park, P. S., Valdece Sousa Bastos, R. & E Tetlock,
     P. Wisdom of the silicon crowd: Llm ensemble prediction capabilities rival human crowd
     accuracy. Science Advances 10 (2024).



                                             37

[57] Hsieh, E., Fu, P. & Chen, J. Reasoning and tools for human-level forecasting. In
     Proceedings of the Workshop on the Future of Event Detection (FuturED), 48–57 (2024).

[58] Ye, C. et al. Mirai: Evaluating llm agents for event forecasting, 2024. URL https://arxiv.
     org/abs/2407.01231 .

[59] Yang, Q. et al. Llm-as-a-prophet: Understanding predictive intelligence with prophet
     arena. arXiv preprint arXiv:2510.17638 (2025).

[60] Kalai, A. T., Nachum, O., Vempala, S. S. & Zhang, E. Why language models hallucinate.
     arXiv preprint arXiv:2509.04664 (2025).

[61] Paullada, A., Raji, I. D., Bender, E. M., Denton, E. & Hanna, A. Data and its (dis) con-
     tents: A survey of dataset development and use in machine learning research. Patterns
     2 (2021).

[62] Jiang, Z., Xu, F. F., Araki, J. & Neubig, G. How can we know what language mod-
     els know? Transactions of the Association for Computational Linguistics 8, 423–438
     (2020).

[63] Perez, E. et al. Discovering language model behaviors with model-written evaluations.
     In Findings of the association for computational linguistics: ACL 2023, 13387–13434
     (2023).

[64] Salganik, M. J., Dodds, P. S. & Watts, D. J. Experimental study of inequality and
     unpredictability in an artificial cultural market. science 311, 854–856 (2006).

[65] Yuan, Z., Ding, Z. & Vlachos, A. Introducing forecast: The future outcome reason-
     ing and confidence assessment benchmark. Advances in Neural Information Processing
     Systems 38 (2026).

[66] openrouter. The unified interface for llms. https://openrouter.ai/ (2026).

[67] Google.   Model evaluation – approach, methodology & results gemini 3.5
     flash.  https://storage.googleapis.com/deepmind-media/gemini/gemini_3-5_
     flash_model_evaluation.pdf (2026).

[68] Google.   Gemini 3.1 flash-lite: Built for intelligence at scale. https:
     //blog.google/innovation-and-ai/models-and-research/gemini-models/
     gemini-3-1-flash-lite/ (2026).

[69] Google.   Gemini 3.1 pro model card.     https://storage.googleapis.com/
     deepmind-media/Model-Cards/Gemini-3-1-Pro-Model-Card.pdf (2026).

[70] Google. Gemma 4 model overview. https://ai.google.dev/gemma/docs/core (2026).

[71] Anthropic.  Introducing claude opus 4.8.           https://www.anthropic.com/news/
     claude-opus-4-8 (2026).



                                              38

[72] Anthropic. Introducing claude sonnet 4.6.       https://www.anthropic.com/news/
     claude-sonnet-4-6 (2026).

[73] Anthropic. Introducing claude haiku 4.5.        https://www.anthropic.com/news/
     claude-haiku-4-5 (2026).

[74] xAI. Grok 4 model card. https://data.x.ai/2025-08-20-grok-4-model-card.pdf
     (2025).

[75] Meta. The llama 4 herd: The beginning of a new era of natively multimodal ai innova-
     tion. https://ai.meta.com/blog/llama-4-multimodal-intelligence/ (2025).

[76] Meta.    meta-llama/llama-4-scout-17b-16e-instruct. https://huggingface.co/
     meta-llama/Llama-4-Scout-17B-16E-Instruct (2025).

[77] Meta.      meta-llama/meta-llama-3-70b-instruct.         https://huggingface.co/
     meta-llama/Meta-Llama-3-70B-Instruct (2024).

[78] Meta. meta-llama/llama-3.1-8b-instruct.     https://huggingface.co/meta-llama/
     Llama-3.1-8B-Instruct (2024).

[79] Z.ai. Glm-5-turbo. https://docs.z.ai/guides/llm/glm-5-turbo (2026).

[80] IBM. Introducing the ibm granite 4.1 family of models. https://research.ibm.com/
     blog/granite-4-1-ai-foundation-models (2026).

[81] OpenAI. Introducing gpt-5.5. https://openai.com/index/introducing-gpt-5-5/
     (2026).

[82] OpenAI. Introducing gpt-5.4. https://openai.com/index/introducing-gpt-5-4/
     (2026).

[83] OpenAI.    Introducing gpt-5.4 mini and nano.          https://openai.com/index/
     introducing-gpt-5-4-mini-and-nano/ (2026).

[84] OpenAI. Gpt-4o mini: advancing cost-efficient intelligence. https://openai.com/
     index/gpt-4o-mini-advancing-cost-efficient-intelligence/ (2024).

[85] Hurst, A. et al. Gpt-4o system card. arXiv preprint arXiv:2410.21276 (2024).

[86] OpenAI. Introducing gpt-oss. https://openai.com/index/introducing-gpt-oss/
     (2025).

[87] Abdin, M. et al. Phi-4 technical report. arXiv preprint arXiv:2412.08905 (2024).

[88] team, M. A. Mistral nemo. https://mistral.ai/news/mistral-nemo/ (2024).

[89] AI, M. Introducing mistral small 4. https://mistral.ai/news/mistral-small-4
     (2026).



                                           39

[90] AI, M. Mistral large 3 technical documentation. https://legal.cms.mistral.ai/
     assets/1e37fffd-7ea5-469b-822f-05dcfbb43623 (2025).

[91] Qwen. Qwen3.7: The agent frontier. https://qwen.ai/blog?id=qwen3.7 (2026).

[92] NVIDIA. Nemotron 3 nano: Open, efficient mixture-of-experts hybrid mamba-
     transformer model for agentic reasoning. https://research.nvidia.com/labs/
     nemotron/files/NVIDIA-Nemotron-3-Nano-Technical-Report.pdf (2025).

[93] NVIDIA. Nemotron 3 super: Open, efficient mixture-of-experts hybrid mamba-
     transformer model for agentic reasoning. https://research.nvidia.com/labs/
     nemotron/files/NVIDIA-Nemotron-3-Super-Technical-Report.pdf (2026).

[94] deepseek. Deepseek v4 technical documentation. static.deepseek.com/chat/
     transparency/deepseek-V4-model-card-EN.pdf (2026).




                                        40
