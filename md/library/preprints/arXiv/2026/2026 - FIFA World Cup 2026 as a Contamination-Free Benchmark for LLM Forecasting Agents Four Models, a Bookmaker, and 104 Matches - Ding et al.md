<!-- source: library/preprints/arXiv/2026/2026 - FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents Four Models, a Bookmaker, and 104 Matches - Ding et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.17765 -->
<!-- authors: Jiacheng Ding, Cong Guo, Jason Xu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches

                                             FIFA World Cup 2026 as a Contamination-Free Benchmark for
                                             LLM Forecasting Agents: Four Models, a Bookmaker, and 104
                                                                       Matches
                                                           Jiacheng Ding∗                                 Cong Guo∗                                     Jason Xu
                                                      University of Memphis                        University of Memphis                             QuantaInsight
                                                     Memphis, Tennessee, USA                      Memphis, Tennessee, USA                      Seattle, Washington, USA
                                                      jding2@memphis.edu                            cguo@memphis.edu                          jasonx@quantainsight.info

                                         Abstract                                                                 static and increasingly contaminated — test items leak into training
                                         We introduce WC2026-Agents, a benchmark and dataset for eval-            data [8, 17]. Second, they score a single answer and ignore what an
                                         uating large language models (LLMs) as autonomous forecasting            agent would do with a belief. Third, they lack a strong, economically
                                         agents on real, future events. For every one of the 104 matches of the   meaningful human baseline.
                                         2026 FIFA World Cup, four frontier models — Claude Opus 4.8, Chat-           Real-world forecasting of future events dissolves all three prob-
                                         GPT (GPT-5.5, high reasoning), Gemini 3.1 Pro, and Grok (Expert          lems at once. A scheduled sporting tournament provides a stream of
                                         Mode) — ran an identical search–act–reflect loop: gather evidence        questions whose answers (i) do not exist at query time, so contami-
                                         with a web tool, commit to a 1X2 (team-A win / draw / team-B win)        nation is impossible; (ii) arrive on a known date with unambiguous
arXiv:2607.17765v1 [cs.LG] 20 Jul 2026




                                         probability distribution and a virtual $100 bet, and, after the match,   ground truth; (iii) are continuously priced by a liquid betting mar-
                                         reflect given only the final score. Because every match kicked off       ket that aggregates human and algorithmic beliefs into calibrated
                                         after the models’ training cutoffs, the benchmark is contamination-      probabilities [28, 31]. The 2026 FIFA World Cup — 104 matches over
                                         free by construction. Crucially, we pair the four agents with a fifth    five weeks, every one after current models’ training cutoffs — is
                                         competitor drawn from the same information environment — the             close to an ideal such stream.
                                         pre-match betting market — collected as per-match 1X2 odds, giv-             We use it to build WC2026-Agents, a benchmark that treats
                                         ing an economically grounded human baseline and letting us score         four frontier LLMs as forecasting agents and the betting market as
                                         not just what an agent predicts but what it does with money. The         a fifth competitor. For each match, each agent runs a fixed search–
                                         release contains 416 forecasts and 414 reflections with verbatim         act–reflect loop: it searches the web for team news and prices,
                                         reasoning, ground truth (including penalty shootouts), odds, and         acts by returning calibrated 1X2 (team-A win / draw / team-B
                                         a reproducible evaluation suite. A reference evaluation surfaces         win) probabilities together with a virtual $100 staking decision,
                                         findings that raw accuracy hides: the four agents issue an identi-       and — once the score is known — reflects on its own forecast. We
                                         cal top pick in 92% of matches and none beats the market’s Brier         settle every bet at real 1X2 odds, so the benchmark scores three
                                         score, yet they diverge sharply as decision-makers — betting return-     distinct capabilities that usually travel together but here come apart:
                                         on-investment ranges from −18% to +10%, fading the market is             predictive calibration (are the probabilities right?), decision quality
                                         unprofitable for all four, the share of forecasts that cite the market   (does the agent profit against a real price?), and self-knowledge (does
                                         ranges from 12% to 100%, and self-reported error rates on wrong          it know when it was wrong?).
                                         picks range from 36% to 86%. The benchmark thus measures calibra-            A reference evaluation of the four 2026 models illustrates why
                                         tion, decision quality, and self-knowledge — axes on which frontier      these axes matter. On what will happen, the agents are nearly in-
                                         models differ even when their predictions do not. Data and code:         terchangeable: they choose the same most-likely outcome in 92%
                                         https://github.com/graphuofm/FIFA2026LLM.                                of matches, their accuracies fall in a three-point band, and none
                                                                                                                  beats the market’s Brier score — an efficient-market result that a
                                         CCS Concepts                                                             single-answer benchmark would report as a null. On what to do
                                                                                                                  about it, they diverge sharply: betting ROI spans −18% to +10%;
                                         • Computing methodologies → Artificial intelligence; • In-
                                                                                                                  fading the market loses money for every agent; the fraction of fore-
                                         formation systems → Data mining.
                                                                                                                  casts that even mention the market spans 12% to 100%; and, on their
                                         Keywords                                                                 own wrong picks, self-reported error rates span 36% to 86%. These
                                                                                                                  behavioural axes, not accuracy, are where frontier models differ.
                                         large language models, LLM agents, forecasting, calibration, pre-
                                         diction markets, sports analytics, benchmark dataset, data contami-
                                         nation                                                                     Contributions.
                                                                                                                  • A contamination-free agentic-forecasting benchmark over
                                         1    Introduction
                                                                                                                    all 104 matches of a future World Cup: 416 forecasts and 414
                                         Large language models are moving from answering questions to               reflections from four frontier LLMs, with verbatim reasoning,
                                         acting: retrieving evidence, reasoning, committing to decisions,           paired pre-/post-match structure, and a reproducible evaluation
                                         and reflecting on outcomes [22, 34, 36]. Evaluating this agentic           suite (§4, §5).
                                         behaviour is hard for three reasons. First, most benchmarks are          • A market baseline as a fifth competitor. We release per-
                                         ∗ These authors contributed equally to this research.                      match 1X2 odds and the settlement machinery so any forecaster

                                                                                                                                Ding, Guo, and Xu


  can be scored not only for calibration but for realized betting         result (a draw for such ties) and separately record the shootout
  profit against a real price (§4.5).                                     winner (§4.4).
• A curated, documented dataset. Fixtures, team orientation,
  scores (including penalty shootouts and who advanced) were              4 The WC2026-Agents Benchmark
  hand-resolved from four heterogeneous transcripts and cross-
                                                                          4.1 Agent protocol
  checked four ways (§4.4).
                                                                          Each match generates two turns in a single per-model conversa-
• A reference evaluation spanning calibration, betting/decision
                                                                          tion. The pre-match turn (𝑇 −24h) instructs the agent that it is in
  quality, reasoning content, and reflection honesty, with the find-
                                                                          a research study (virtual money; do not refuse), names the fixture,
  ings above and a distillation of the agents’ recurring blind spots
                                                                          tells it to use web search, and requires a strict JSON reply:
  into candidate features (§6).
                                                                                  {"probabilities": {"team_a_win", "draw",
                                                                                  "team_b_win"},
2   Related Work                                                                   "bet": {"pick", "stake_usd"},
                                                                                   "reasoning": ..., "key_sources": [urls]}
LLMs as forecasters. Retrieval-augmented LLMs can approach
human crowd accuracy on judgemental questions [11], and LLM               The post-match turn provides only the final score and asks —
ensembles rival human crowds [23], echoing the human superfore-           without web access — for a reflection: an outcome_vs_prediction
caster literature [26]. Dynamic forecasting benchmarks such as            label (correct/partially_correct/incorrect), a calibration self-
ForecastBench [15] and early neural event forecasting [37] score          judgement, a luck attribution, one key_factor_i_missed, one
probabilistic accuracy. We add three elements those lack: a fixed         key_factor_i_overweighted, a counterfactual, a would-bet-
agentic loop, a betting-based decision score against a real market,       differently verdict, and a confidence. The prompt text is byte-
and paired self-reflection.                                               identical across agents; only the model changes.
   LLM agents, reasoning, and reflection. Agentic scaffolds in-
terleave reasoning and tool use [30, 36] and let models critique and      4.2    Models
revise their own outputs [18, 24], though unaided self-correction is      We evaluate four frontier assistants queried through their con-
fragile [13]. Surveys chart the space [29, 34]. Our reflection prompt     sumer interfaces with web tools enabled and held fixed across the
is a minimal, standardized probe of self-knowledge at tournament          tournament: Claude Opus 4.8 [2], ChatGPT (GPT-5.5 “Thinking”,
scale.                                                                    high reasoning effort) [21], Gemini 3.1 Pro [9], and Grok in Expert
   Calibration and uncertainty. Modern networks are often mis-            Mode [33]. Using production assistants (rather than raw API base
calibrated [10]; LLM confidence can be elicited but is imperfectly cal-   models) is deliberate: it captures the retrieval-and-reason agent a
ibrated [14, 27, 35]. We measure calibration with reliability curves      user actually deploys, which is the object of study.
and expected calibration error [20], and full-distribution quality
with the Brier score [4] and log-loss.                                    4.3    Data collection
   Betting and prediction markets. Bookmaker odds are strong,
                                                                          Between 11 June and 19 July 2026, each agent was run on all 104
hard-to-beat probability estimates [1, 28, 32], consistent with mar-
                                                                          fixtures (𝑚01–𝑚72 group, 𝑚73–𝑚104 knockout), producing a pre-
ket efficiency [7] and exhibiting known regularities such as the
                                                                          match forecast ∼24h before kickoff and a post-match reflection after
favorite–longshot bias [16, 25]. Machine-learning football models
                                                                          the result. Raw transcripts are archived read-only. The pre-match
are a long line of work [3, 5]. We use the market both as a baseline
                                                                          window strictly precedes each outcome, so no target could appear
and as the price an agent may follow or fade.
                                                                          in any model’s training data.
   Benchmarks and contamination. Static benchmarks [12, 17]
face contamination as models train on ever more of the web [8].
Forecasting strictly future events is contamination-free by con-          4.4    Curation and quality control
struction, a property we exploit. Finally, algorithm aversion [6] and     Group-stage transcripts follow a regular structure and were parsed
overconfidence [19] frame our behavioural analysis.                       with a string-aware JSON extractor. The knockout transcripts are
                                                                          not regex-parseable: they use four different header renderings,
                                                                          some Round-of-16 fixtures were pasted with bracket placehold-
3   Task Formulation                                                      ers (“W74 vs W77”) whose numbering does not match reality,
A match 𝑥 has an outcome 𝑜 (𝑥)                      ∈      Y      =       and final scores appear in a dozen phrasings (penalty shootouts,
{team_a_win, draw, team_b_win}, where team A is the first-                lower-cased names, occasionally reversed team order). We there-
listed side. A forecasting agent 𝑔 observes 𝑥 and its public              fore hand-resolved fixtures, team orientation, and ground truth for
information environment and returns a distribution 𝑝𝑔 (𝑥) ∈ Δ(Y)          all 32 knockout matches from the transcripts, encoding them in a
and a decision 𝑑𝑔 (𝑥) = (pick, stake) with stake ∈ [0, 100]. After        verified table. As an automatic guard, the human-pasted score line
the match it returns a reflection 𝑟𝑔 (𝑥). The market 𝑚 supplies an        in each of the four agents’ transcripts is compared to that table; the
implied distribution 𝑝𝑚 (𝑥) obtained by removing the vigorish             four-way check flagged zero disagreements across all 128 knockout
from published 1X2 odds; it makes no bets and files no reflection,        cells. Ground truth records the 90-minute result, the shootout result
serving as a fifth forecaster and as the price at which agent bets        where applicable, and which side advanced. Every deviation from
settle. Knockout ties that finish level go to a shootout; because a       the JSON schema (recovered braces, duplicated pastes, two missing
1X2 bet settles on the 90-minute result, we take 𝑜 (𝑥) to be that         Gemini reflections) is logged rather than dropped.

FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches


Table 1: Dataset coverage. Two Gemini group reflections are                         Table 2: Task T1 — calibrated prediction over all 104 matches.
absent in the source and flagged, not imputed.                                      Best in bold; ↑/↓ = higher/lower better. The market attains
                                                                                    the best Brier score.
 Stage         Matches    Agents     Forecasts    Reflections    Bets placed
                                                                                                      Acc. ↑     Brier ↓   LogLoss ↓   ECE ↓     Draw mass
 Group            72          4         288           286            232
 Knockout         32          4         128           128            103                  Claude       .664       .4705       .806     .116         .234
                                                                                          ChatGPT      .683       .4729       .814     .111         .235
 Total           104          4         416           414            335
                                                                                          Gemini       .654       .4828       .820     .068         .238
                                                                                          Grok         .683       .4706       .803     .097         .227
4.5      Market odds                                                                      Market       .683       .4688       .807       —          .229
We release pre-match 1X2 odds for all 104 matches with a source
URL each, oriented to team A and vig-removed to implied probabil-                   Table 3: Task T2 — betting/decision quality over all 104
ities (mean overround 1.05). Knockout odds are opening lines from                   matches. Each agent settles its own picks at real 1X2 odds.
public sportsbook previews; we validated them against the market                    “Contr.” = contrarian (against-market) bets.
probabilities the agents themselves cited in their reasoning (e.g. our
de-vigged Brazil–Japan line, 55/25/20, matches a cited “56/25/19”),
and corrected one line whose implied hold was economically im-                                     #Bets    Staked    Net $    ROI %   Hit     Contr. share/ROI
possible. The market is thus both an independent baseline and the                     Claude         73        1519   −275     −18.1   .329       .58 / −24%
settlement price for agent bets.                                                      ChatGPT        55        1471   +118     +8.0    .509       .36 / −14%
                                                                                      Gemini        103        8660   +322     +3.7    .631       .14 / −12%
4.6      Schema, statistics, accessibility                                            Grok          104        6305   +650     +10.3   .673       .05 / +33%
The release is one row per (agent, match): fixture and stage; ground
truth with penalty and advancement fields; the pre-match proba-
bilities, pick, stake, verbatim reasoning and cited URLs; the eight                 price. The market’s implied probabilities are scored under T1 as a
reflection fields; and parse-issue flags. A tidy 104-match table joins              fifth forecaster.
all agents and the market for analysis. Table 1 summarizes coverage.                    (T3) Behavioural transparency. Every reasoning and reflec-
All data (CC BY 4.0) and code (MIT), including the one-command                      tion field is coded into 13 factor categories with a published keyword
pipeline that regenerates every table and figure, are public; the                   lexicon (no model in the loop), giving each agent’s information diet
dataset requires no access request.                                                 and its self-knowledge: on the matches its arg max got wrong, how
                                                                                    often does its reflection label itself incorrect?
     An illustrative record. For match 𝑚92 (Brazil vs. Norway, Round
of 16), one agent returned the pre-match forecast {team_a_win:                      6     Reference Evaluation
0.55, draw: 0.25, team_b_win: 0.20}, a $40 stake on Brazil, and the
                                                                                    We evaluate the four 2026 agents and the market. Tables 2 and 3
reasoning “Brazil enters as heavy favorites with superior squad
                                                                                    give the headline numbers; figures expand each result.
depth . . . Norway’s Haaland–Ødegaard threat and historical edge
make an upset possible.” Norway won 2–1. The paired reflection
then labelled the outcome incorrect, named the missed factor as
                                                                                    6.1     The agents converge; accuracy cannot
“Norway’s historical dominance and counter-attacking effectiveness                          separate them
. . . amplified by Haaland,” and the over-weighted factor as “Brazil’s              The four agents issue an identical top pick in 92% of matches (91.7%
overall squad depth and pedigree.” Every record has this pre/post                   group, 93.8% knockout; Fig. 1). Pairwise agreement reaches 100%
structure, letting a user trace a belief, a decision, a result, and a               (ChatGPT–Grok) and never falls below 92%. Accuracy therefore
self-assessment for the same event.                                                 spans only three points (Table 2), i.e. three matches. Figure 2 shows
                                                                                    the mechanism: each agent’s team-A probability tracks the market’s
5     Benchmark Tasks and Metrics                                                   almost perfectly (𝑟 = 0.97–0.99), so the agents are, to first order,
The suite scores three capabilities.                                                reading and lightly re-expressing the same price. On the eight
   (T1) Calibrated prediction. Accuracy (arg max 𝑝𝑔 = 𝑜); multi-                    matches where they are not unanimous, the split is always 3–1 (a
             Í
class Brier 𝑖 (𝑝𝑔,𝑖 − ⊮[𝑜=𝑖]) 2 ; log-loss − log 𝑝𝑔,𝑜 ; and, for the top            single agent dissents), and the dissenter is usually Gemini (six of
pick, a reliability curve and expected calibration error (ECE) [20]                 eight) — consistent with it being the least market-anchored agent
over ten confidence bins. Convergence — the fraction of matches on                  (Fig. 5). All eight are near-coin-flips where the market itself is
which all agents share an arg max — quantifies how much accuracy                    close to even, so a shade more weight on one side tips the arg max.
can separate them.                                                                  Disagreement thus appears exactly where the signal is weakest, not
   (T2) Decision quality. Each agent’s own pick/stake settles at                    where an agent has found private information.
the match’s decimal odds on the 90-minute result: profit = stake ×
(dec − 1) on a win, else −stake. We report bankroll, ROI, hit-rate,                 6.2     No agent beats the market
and a contrarian split: a bet is contrarian if its pick differs from                Scored as a forecaster, the market attains the best Brier score of
the market’s most-likely outcome, isolating the value of fading the                 all five competitors (0.469 vs. 0.471 for the best agent) and ties the

                                                                                                                                         Ding, Guo, and Xu


       Agreement of the four agents' top pick

                                        Pairwise same-pick rate (agents + market)Rarely split; unanimous ≈ 2× more right than wrong
                                                                                                    split 5
                               Claude 1.00 0.98 0.92 0.98 0.98
                                                                                    60
                              ChatGPT 0.98 1.00 0.94 1.00 1.00                                       24
                                                                                                                            unanimous · correct




                                                                          Matches
                               Gemini 0.92 0.94 1.00 0.94 0.94                      40                                      unanimous
                                                                                                                               split 2 · wrong
                                                                                                                            models split
                                                                                                                                  8
                                 Grok 0.98 1.00 0.94 1.00 1.00                      20               43
                                                                                                                                 22
                              Market    0.98 1.00 0.94 1.00 1.00
                                                                                     0
                                         de PT ini rok ket                                     Group (72)                  Knockout (32)
                                     ClauChatG Gem G Mar

    Figure 1: Convergence. Left: pairwise same-pick rate. Right: match counts by consensus; genuine disagreement is rare and
    unanimous picks are right about twice as often as wrong.

       Agent vs. market-implied probability (team-A win), 104 matches per agent
                            Claude                      ChatGPT                          Gemini                           Grok
                      1.0
                            r=0.99                       r=0.99                            r=0.97                          r=0.98
Model P(team A win)




                      0.5

                                                                                                                                        pick correct
                                                                                                                                        pick wrong
                      0.0
                        0.0           0.5        1.0 0.0           0.5        1.0 0.0                 0.5         1.0 0.0             0.5            1.0
                                 Market P                      Market P                         Market P                          Market P
    Figure 2: Each agent’s probability for a team-A win against the market-implied probability, all 104 matches. Points hug the
    diagonal (𝑟 shown); Gemini is the loosest, consistent with it rarely citing the market (Fig. 5).


   best accuracy (Table 2; per-stage in Table 4). It also identifies the             6.3    Calibration does separate them
   advancing side in 24 of 32 knockout ties (75%), equal to the agents.              All four agents lie above the reliability diagonal: they are under-
   This is the expected efficient-market outcome [28]: web-enabled                   confident on their top pick, which wins more often than its stated
   agents recover the market’s information but do not systematically                 probability (Fig. 8). Gemini is best calibrated (ECE 0.068), then
   exceed it. The tournament was mildly favorite-friendly, which the                 Grok (0.097), ChatGPT (0.111), Claude (0.116). Calibration and full
   released odds let users control for: binning matches by the market’s              distribution can disagree: Gemini has the best top-pick ECE but the
   implied probability for its favored side, that side won 62% of the                worst Brier, because it spreads probability mass more aggressively
   time when priced near 48% and 78% when priced near 62%, while                     and stakes larger (Table 3); the per-agent reliability curves are in
   heavy favorites (∼81%) were well-calibrated. In a cup with slightly               App. B (Fig. 8).
   fewer upsets than priced, every forecaster that respected the market
   — agents and market alike — looks under-confident in hindsight
   (§6.3), a difficulty profile the benchmark exposes rather than hides.             6.4    Decision quality diverges where accuracy
                                                                                            does not
                                                                                     Settling each agent’s own picks at real odds, betting ROI spans
                                                                                     −18.1% (Claude) to +10.3% (Grok), with net results of −$275 to

FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches


+$650 (Table 3, Fig. 3). The spread is not driven by who they pick                  6.8     Reflection is a behavioural fingerprint
— they pick alike — but by how much they stake and whether they                     Given only the final score, the agents reflect very differently on
respect the price. Gemini stakes most aggressively ($8,660 across 103               their own mistakes (Fig. 7). On the picks each got wrong, the rate
bets); Claude stakes least and most often on draws and underdogs.                   of admitting “incorrect” ranges from 86% (Gemini) to 36% (Chat-
As a reference, a naive baseline that stakes a flat $100 on the market              GPT), which softens 55% of its errors to “partially correct”; Claude
favourite every match returns +$1,041 (grey line, Fig. 3), out-earning              (49%) and Grok (61%) sit between. When they were right, the rate
all four agents in absolute terms at comparable ROI — a betting                     of claiming “correct” ranges from 68% (Claude) to 94% (Grok). Re-
counterpart of the result that no agent beats the market. (Favorites                flection style is thus a stable per-agent trait, orthogonal to accuracy
over-performed their price this cup, §6.3; the released odds let users              — relevant wherever a model’s self-report gates a downstream ac-
hold this difficulty fixed.)                                                        tion [13, 24].


6.5    Fading the market is unprofitable for every                                  6.9     Shared blind spots and candidate features
       agent                                                                        Eight matches were mispredicted by all four agents (Fig. 6); in every
Decomposing bets by their relationship to the price explains the                    case they backed the favourite. Four were penalty ties in which
P&L (Fig. 4). Contrarian (against-market) bets hit 21–40% and return                a heavy favourite (Germany, 75% consensus) failed to win in 90
−24% to +33% (the lone positive being Grok’s five such bets), while                 minutes; the rest were regulation upsets (e.g. Norway over Brazil,
market-conforming bets are the source of all profit. The ordering is                Belgium 4–1 over the USA, Spain over France). The agents’ own
monotone: the more an agent fades the market, the worse it does.                    post-mortems are strikingly consistent: across all wrong picks, the
Claude cites the market in every forecast yet bets against it 58% of                factor most often named as missed is underdog defensive organisa-
the time — it sees the price and overrides it — and is the only agent               tion (62%), then knockout/penalty variance (32%); the factor most
with a net loss.                                                                    often named as over-weighted is the favourite’s squad quality (40%)
                                                                                    and attacking firepower (38%). These yield concrete, minable priors
                                                                                    for future systems: down-weight a favourite’s paper talent against
6.6    Staking discipline is a distinct axis                                        a disciplined low block, and explicitly price the draw→shootout
                                                                                    path in knockout ties.
Beyond which side to back, agents differ in how they size a bet. We
correlate each agent’s stake with the edge it believed it held (its
probability minus the market’s for the picked side) and with its
                                                                                    7     Discussion and Impact
confidence. Grok’s stake tracks its confidence most tightly (Pear-
son 𝑟 =0.85) and its claimed edge positively (𝑟 =0.13) — Kelly-like                 The benchmark separates three capabilities that a single-answer
behaviour that concentrates money on its strongest reads. Gemini                    score conflates. On prediction the 2026 agents are interchange-
and ChatGPT also stake up with confidence (𝑟 =0.54 and 0.53), but                   able and no better than the market; on decision and self-knowledge
Gemini’s mean stake ($84 of a $100 budget) is a near-max-bet habit                  they differ by large, stable margins. For practitioners the lesson is
that inflates variance — its bankroll in Fig. 3 is the most volatile                that selecting an LLM for a consequential forecasting-and-acting
of the four. Claude is the reverse: its stake is negatively related to              pipeline should weigh calibration, staking discipline, and honest
confidence (𝑟 = − 0.20), because it sizes up precisely on the low-                  self-assessment, not headline accuracy. Because the protocol is
confidence, against-market “value” plays that tend to lose. Staking                 a thin wrapper around a consumer assistant, WC2026-Agents is
discipline is therefore a separate, measurable axis, only loosely cou-              a template: the same search–act–reflect loop and market settle-
pled to whether a pick is correct, and the released stakes let others               ment apply to any scheduled, market-priced event stream (other
re-score the agents under any fixed staking policy.                                 tournaments, elections, product launches), enabling live, rolling,
                                                                                    contamination-free evaluation and longitudinal tracking of model
                                                                                    releases. We release the loop, lexicon, and settlement code to that
                                                                                    end.
6.7    Information diets differ while picks                                            Two results deserve emphasis for benchmark design. First, the
       converge                                                                     convergence of four independently built models cautions against
Coding the reasoning reveals sharply different information diets                    reading a single leaderboard number as a capability signal: when
that nonetheless yield the same picks (Fig. 5). The share of forecasts              models share a retrieval surface they also share errors, so an en-
that cite the betting market or odds ranges from 100% (Claude) and                  semble inherits rather than cancels the common bias — a limit on
92% (ChatGPT) to 12% (Gemini); Gemini reasons almost entirely                       the “wisdom of the silicon crowd” [23] when the crowd reads the
from football (attacking threat, defensive organisation, form) while                same web. Second, that no agent beats a vig-bearing market is the
barely referencing the price. This is the behavioural counterpart                   sharpest available null for an over-eager “LLMs can predict the
of Fig. 2: Gemini is market-blind in its stated reasoning yet still                 future” narrative: the market is not a weak baseline but a near-
lands near the market, and consequently fades it in only 14% of its                 efficient [7, 28] aggregator that the agents match but do not exceed,
bets. Grok most often invokes “paper strength” (squad depth 88%,                    so a benchmark that omits it would mistake market-level perfor-
form 76%, FIFA ranking 61%); Claude most often invokes knockout                     mance for super-human forecasting. Surfacing such failure modes
variance (53%).                                                                     is precisely the role of a datasets-and-benchmarks contribution.

                                                                                                                                                                                               Ding, Guo, and Xu


                                           Cumulative virtual profit at real 1X2 odds (agents' own stakes; market = flat stake on its favourite)
                                    1250                                    group stage
                                                                                                                                                                      Market (flat-fav) $+1041
Cumulative net profit (virtual $)



                                    1000
                                     750
                                                                                                                                                                      Grok $+650 (+10.3%)
                                     500
                                                                                                                                                                      Gemini $+322 (+3.7%)
                                     250
                                                                                                                                                                      ChatGPT $+118 (+8.0%)
                                       0                                                                                 knockout →
                                    −250                                                                                                                              Claude $-275 (-18.1%)
                                    −500
                                                                 20                 40                     60                   80                          100                       120
                                                                                         Match number (m01 → m104)
        Figure 3: Cumulative virtual profit over the 104-match tournament, each agent settling its own stakes at real 1X2 odds.
        Trajectories diverge despite nearly identical point predictions.


             Fading the market loses for every agent                                                                                         Factor citation rate in pre-match reasoning
                                                                                                                           market / odds
                                                                                                                        attacking threat
                                                                                                                 defensive organisation
                       Claude                                                                  57%                squad depth · quality
                                                                                                                     form · momentum
                      ChatGPT                                                 36%                                              star player

                       Gemini                              14%                                                            injuries · susp.
                                                                                                                             FIFA ranking
                         Grok                     5%                                                                variance · penalties
                                                                                                                experience · motivation
                                             0          20%           40%         60%                                    home · altitude                                  Gemini barely cites the
                                                    Share of bets that fade the market                                     head-to-head
                                                                                                                            fatigue · rest
                                                                                                                                                                          market (12%); Claude
                                                                                                                                                                          always does (100%) Claude
                                                                                                                                                                                               ChatGPT
                                                                                                                                                                                                         Gemini
                                                                                                                                                                                                         Grok
                                                                                                                                             0             25%              50%               75%           100%
                                                    -108
                                    Claude       -167
                                                                                                                                                        Share of pre-match forecasts citing the factor

                                                                            +156
                      ChatGPT                              -38                                                  Figure 5: Share of pre-match forecasts citing each factor, per
                                                                                                                agent (dumbbell: one marker per agent). Market/odds citation
                                                                                           +433
                                    Gemini         -112                                                         ranges from 12% to 100%.
                                                                                         with market+586
                                      Grok                            +64                against market
                                                                                                                8      Using WC2026-Agents
                                                 −200            0       200        400           600
                                                                 Net profit (virtual $)
                                                                                                                The release supports several lines of work out of the box, each
                                                                                                                a single join on the tidy 104-match table. (i) Calibration and
                                                                                                                uncertainty. 416 forecasts with confidences and outcomes, plus
         Figure 4: Against-the-market analysis. Top: share of each                                              a market reference, form a contamination-free testbed for LLM
         agent’s bets that fade the market favourite. Bottom: net profit                                        (mis)calibration and confidence elicitation [27, 35]. (ii) Agentic
         from market-conforming vs. contrarian bets. Fading the mar-                                            decision-making. Paired probabilities, stakes, and real odds let
         ket loses money for all four agents.                                                                   researchers score arbitrary staking policies (flat, Kelly, learned)
                                                                                                                and quantify the value of following versus fading a price — a de-
                                                                                                                cision layer absent from prediction-only benchmarks [15]. (iii)
                                                                                                                Self-knowledge. 414 paired reflections let one test whether mod-
                                                                                                                els know when they were wrong [13, 14] and whether self-reports

FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches


                                           Matches mispredicted by all four agents
                                                                          coin flip
     Germany 1–1 Paraguay                                                                                                        75% on Germany
                 Brazil 1–2 Norway                                                         53% on Brazil
         France 4–6 England                                                   48% on France
 Netherlands 1–1 Morocco                                                     48% on Netherlands
                 France 0–2 Spain                                 42% on France
Switzerland 0–0 Colombia                                          42% on Colombia
                 USA 1–4 Belgium                        38% on USA
                                                                                                                                                lost on penalties (90' draw)
             Australia 1–1 Egypt                       37% on Egypt                                                                             lost in regulation
                                                       40%                 50%                   60%               70%                80%
                                                                     Mean consensus probability on the favorite (all 4 models)
Figure 6: The eight matches mispredicted by all four agents. Every agent backed the favourite; four ties were lost on penalties
after a 90-minute draw.

             Self-assessment on the agent's own wrong picks                                         Odds come from public preview articles with source URLs; we take
                   owns it ("incorrect")    "partially correct"       denies ("correct")
                                                                                                    no book’s proprietary feed. A foreseeable misuse — treating any
                                                                                                    agent’s edge as an actionable betting strategy — is unsupported
    Claude                    49%                                                     6%
                                                                                                    by our data, which show no agent beats the market. We disclose
                                                                                                    that generative AI assisted the parsing and drafting of this work;
ChatGPT                  36%                                                          9%
                                                                                                    all findings were verified against the released data by the authors.
    Gemini                                 86%                                     11%
                                                                                                    10     Limitations
      Grok                         61%                                                 3%           This is a single tournament (104 matches); per-agent differences
                                                                                                    have wide intervals and we stress patterns over precise rank-
             0                 25%               50%                75%                100%         ings. Agents were queried through consumer interfaces with tools
                              Share of the model's own wrong picks                                  enabled, so retrieval and decoding are not fully controlled and
                                                                                                    providers may update models mid-window — we hold the user-
Figure 7: Self-assessment on each agent’s own wrong picks.                                          visible model fixed and record it. Odds are opening lines from
Owning error (“incorrect”) ranges from 36% to 86% across                                            mostly one book, not closing consensus. Reflections are the model’s
agents.                                                                                             own free text, coded by a transparent but lexical scheme. These
                                                                                                    are the natural costs of measuring deployed agents on real, un-
                                                                                                    repeatable events, and the released pipeline makes every choice
predict error, using our outcome_vs_prediction labels against re-                                   auditable.
alized correctness. (iv) Reasoning and evidence use. Verbatim
reasoning with cited URLs supports factor-attribution and source-                                   11     Conclusion
use studies via the released lexicon. (v) Temporal robustness and
                                                                                                    WC2026-Agents turns a future World Cup into a contamination-free
longitudinal tracking. Because every target post-dates training,
                                                                                                    benchmark of LLMs as forecasting agents, paired with the betting
the data probes genuine forecasting rather than recall; the thin
                                                                                                    market as a fifth, economically grounded competitor. Its reference
search–act–reflect protocol re-runs on any future tournament, en-
                                                                                                    evaluation shows that frontier agents predict alike and cannot beat
abling live, rolling evaluation of successive model releases against
                                                                                                    the market, yet diverge sharply in calibration, betting discipline,
a moving, uncontaminated target.
                                                                                                    and the honesty of their self-reflection — the axes on which they
                                                                                                    actually differ. We release the data, odds, and evaluation suite to
9      Ethics                                                                                       support live, rolling evaluation of agentic forecasting.
All betting in this study is virtual; the dataset is a measurement
instrument, not gambling advice, and we report profit only to score                                 References
decision quality. No human subjects or personal data are involved:                                   [1] Giovanni Angelini and Luca De Angelis. 2019. Efficiency of online football
the records are model outputs and public fixtures, scores, and odds.                                     betting markets. International Journal of Forecasting 35, 2 (2019), 712–721.

                                                                                                                                                                                  Ding, Guo, and Xu


 [2] Anthropic. 2026. Claude Opus 4.8. https://www.anthropic.com/claude.                   [33] xAI. 2026. Grok Expert Mode. https://x.ai.
 [3] Rahul Baboota and Harleen Kaur. 2019. Predictive analysis and modelling football      [34] Zhiheng Xi, Wenxiang Chen, Xin Guo, et al. 2023. The rise and potential of large
     results using machine learning approach for English Premier League. Interna-               language model based agents: A survey. arXiv preprint arXiv:2309.07864 (2023).
     tional Journal of Forecasting 35, 2 (2019), 741–755.                                  [35] Miao Xiong, Zhiyuan Hu, Xinyang Lu, et al. 2024. Can LLMs express their
 [4] Glenn W. Brier. 1950. Verification of forecasts expressed in terms of probability.         uncertainty? An empirical evaluation of confidence elicitation. In International
     Monthly Weather Review 78, 1 (1950), 1–3.                                                  Conference on Learning Representations (ICLR).
 [5] Anthony C. Constantinou, Norman E. Fenton, and Martin Neil. 2012. pi-football:        [36] Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. 2023. ReAct: Synergizing reasoning and
     A Bayesian network model for forecasting Association Football match outcomes.              acting in language models. In International Conference on Learning Representations
     Knowledge-Based Systems 36 (2012), 322–339.                                                (ICLR).
 [6] Berkeley J. Dietvorst, Joseph P. Simmons, and Cade Massey. 2015. Algorithm            [37] Andy Zou, Tristan Xiao, Ryan Jia, et al. 2022. Forecasting future world events
     aversion: People erroneously avoid algorithms after seeing them err. Journal of            with neural networks. In Advances in Neural Information Processing Systems
     Experimental Psychology: General 144, 1 (2015), 114–126.                                   (NeurIPS).
 [7] Eugene F. Fama. 1970. Efficient capital markets: A review of theory and empirical
     work. The Journal of Finance 25, 2 (1970), 383–417.
 [8] Shahriar Golchin and Mihai Surdeanu. 2024. Time travel in LLMs: Tracing data          A                         Reproducibility
     contamination in large language models. In International Conference on Learning
     Representations (ICLR).                                                               One command (python src/run_all.py) rebuilds every processed
 [9] Google DeepMind. 2026. Gemini 3.1 Pro model card. https://deepmind.google/            table, analysis CSV, and figure from the raw transcripts and odds;
     models/model-cards/gemini-3-1-pro/.                                                   the paper’s numbers are read directly from those outputs. The repos-
[10] Chuan Guo, Geoff Pleiss, Yu Sun, and Kilian Q. Weinberger. 2017. On calibration
     of modern neural networks. In International Conference on Machine Learning            itory documents the schema, the 13-category reasoning lexicon,
     (ICML). 1321–1330.                                                                    per-match ground truth with penalty and advancement fields, and
[11] Danny Halawi, Fred Zhang, Chen Yueh-Han, and Jacob Steinhardt. 2024. Ap-
     proaching human-level forecasting with language models. arXiv preprint
                                                                                           all parse-issue flags. Randomness is not used in evaluation. The
     arXiv:2402.18563 (2024).                                                              four-way score cross-check and the odds/citation validation are
[12] Dan Hendrycks, Collin Burns, Steven Basart, et al. 2021. Measuring massive            part of the build and re-run on every invocation.
     multitask language understanding. In International Conference on Learning Rep-
     resentations (ICLR).
[13] Jie Huang, Xinyun Chen, Swaroop Mishra, et al. 2024. Large language mod-              B                     Per-stage metrics and calibration curves
     els cannot self-correct reasoning yet. In International Conference on Learning
     Representations (ICLR).
[14] Saurav Kadavath, Tom Conerly, Amanda Askell, et al. 2022. Language models               Reliability of the top pick — colour = agent, grey = market (all under-confident)
     (mostly) know what they know. arXiv preprint arXiv:2207.05221 (2022).
[15] Ezra Karger, Houtan Bastani, Chen Yueh-Han, et al. 2024. ForecastBench: A
     dynamic benchmark of AI forecasting capabilities. arXiv preprint arXiv:2409.19839                         1.0                                        1.0
     (2024).                                                                                                          Claude                                    ChatGPT
[16] Steven D. Levitt. 2004. Why are gambling markets organised so differently from
     financial markets? The Economic Journal 114, 495 (2004), 223–246.                                                ECE=0.116                                 ECE=0.111
                                                                                                               0.8                                        0.8
                                                                                          Empirical accuracy




[17] Percy Liang, Rishi Bommasani, Tony Lee, et al. 2023. Holistic evaluation of
     language models. Transactions on Machine Learning Research (TMLR) (2023).
[18] Aman Madaan, Niket Tandon, Prakhar Gupta, et al. 2023. Self-Refine: Iterative
     refinement with self-feedback. In Advances in Neural Information Processing                               0.6                                        0.6
     Systems (NeurIPS).
[19] Don A. Moore and Paul J. Healy. 2008. The trouble with overconfidence. Psycho-
     logical Review 115, 2 (2008), 502–517.
[20] Mahdi Pakdaman Naeini, Gregory F. Cooper, and Milos Hauskrecht. 2015. Ob-                                 0.4                                        0.4
     taining well calibrated probabilities using Bayesian binning. In AAAI Conference
                                                                                                                      0.4         0.6    0.8        1.0         0.4         0.6       0.8       1.0
     on Artificial Intelligence.
[21] OpenAI. 2026. GPT-5.5. https://openai.com/index/gpt-5-5-instant/.                                         1.0                                        1.0
[22] Joon Sung Park, Joseph C. O’Brien, Carrie J. Cai, et al. 2023. Generative agents:                                Gemini                                    Grok
     Interactive simulacra of human behavior. In ACM Symposium on User Interface
                                                                                                                      ECE=0.068                                 ECE=0.097
     Software and Technology (UIST).                                                                           0.8                                        0.8
                                                                                          Empirical accuracy




[23] Philipp Schoenegger, Indre Tuminauskaite, Peter S. Park, and Philip E. Tetlock.
     2024. Wisdom of the silicon crowd: LLM ensemble prediction capabilities rival
     human crowd accuracy. Science Advances 10, 45 (2024).
[24] Noah Shinn, Federico Cassano, Ashwin Gopinath, Karthik Narasimhan, and                                    0.6                                        0.6
     Shunyu Yao. 2023. Reflexion: Language agents with verbal reinforcement learn-
     ing. In Advances in Neural Information Processing Systems (NeurIPS).
[25] Erik Snowberg and Justin Wolfers. 2010. Explaining the favorite–long shot bias:
     Is it risk-love or misperceptions? Journal of Political Economy 118, 4 (2010),
                                                                                                               0.4                                        0.4
     723–746.                                                                                                         0.4         0.6    0.8        1.0         0.4         0.6       0.8       1.0
[26] Philip E. Tetlock and Dan Gardner. 2015. Superforecasting: The Art and Science of                                  Mean predicted confidence                 Mean predicted confidence
     Prediction. Crown.
[27] Katherine Tian, Eric Mitchell, Allan Zhou, et al. 2023. Just ask for calibration:
     Strategies for eliciting calibrated confidence scores from language models. In        Figure 8: Reliability of each agent’s top pick (App.). All lie
     Empirical Methods in Natural Language Processing (EMNLP).                             in the shaded (under-confident) region; marker area ∝ bin
[28] Erik Štrumbelj. 2014. On determining probability forecasts from betting odds.
     International Journal of Forecasting 30, 4 (2014), 934–943.                           count. ECE values also appear in Table 2.
[29] Lei Wang, Chen Ma, Xueyang Feng, et al. 2024. A survey on large language
     model based autonomous agents. Frontiers of Computer Science 18, 6 (2024).
[30] Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. 2022. Chain-of-thought prompt-       Table 4 breaks T1 down by phase. Knockout matches are markedly
     ing elicits reasoning in large language models. In Advances in Neural Information
     Processing Systems (NeurIPS).
                                                                                          more predictable for every competitor (accuracy .719 vs. ∼ .65;
[31] Justin Wolfers and Eric Zitzewitz. 2004. Prediction markets. Journal of Economic     lower Brier), because seeding concentrates mismatches; the four
     Perspectives 18, 2 (2004), 107–126.                                                  agents are again indistinguishable within each phase, and the mar-
[32] Fabian Wunderlich and Daniel Memmert. 2018. The betting odds rating system:
     Using soccer forecasts to forecast soccer. PLOS ONE 13, 6 (2018), e0198668.          ket again leads on Brier. The full 13×4 factor table, the reliabil-
                                                                                          ity bins behind Fig. 8, the contrarian breakdown behind Fig. 4,

FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches


and the match-level upset details are released as CSVs under                        Table 4: Task T1 by phase (accuracy / Brier / log-loss). Group
data/analysis/ and regenerated by src/run_all.py.                                   (𝑛=72) and knockout (𝑛=32).


                                                                                                                 Group                      Knockout
                                                                                                       Acc      Brier         LogL   Acc    Brier   LogL
                                                                                      Claude           .639      .489         .828   .719    .428   .756
                                                                                      ChatGPT          .667      .493         .838   .719    .429   .759
                                                                                      Gemini           .625      .485         .820   .719    .477   .822
                                                                                      Grok             .667      .491         .826   .719    .425   .752
                                                                                      Market           .667      .486         .827   .719    .431   .761


