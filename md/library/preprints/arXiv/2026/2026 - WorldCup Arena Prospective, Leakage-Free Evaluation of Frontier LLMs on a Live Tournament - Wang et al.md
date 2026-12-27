<!-- source: library/preprints/arXiv/2026/2026 - WorldCup Arena Prospective, Leakage-Free Evaluation of Frontier LLMs on a Live Tournament - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.04008 -->
<!-- authors: Zhenran Wang, Zhonghan Bian, Jinsong Li, Zhangyang Qi -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# WorldCup Arena: Prospective, Leakage-Free Evaluation of Frontier LLMs on a Live Tournament

                                        W O R L D C U P A R E N A : Prospective, Leakage-Free Evaluation of
                                                       Frontier LLMs on a Live Tournament

                                                      Zhenran Wang*      Zhonghan Bian*      Jinsong Li   Zhangyang Qi

                                                              Project page co-minder.github.io/worldcup2026




                                                                                  Abstract

                                        Benchmarks that measure the forecasting ability of large language models are almost always
arXiv:2608.04008v1 [cs.CL] 4 Aug 2026




                                        retrospective: the event has happened, the answer is somewhere on the Web, and the evaluation
                                        must defend itself against memorisation. We report the opposite design. Over the 39 days of
                                        the 2026 FIFA World Cup, six frontier LLMs—all with extended thinking and native server-side
                                        web search—were asked before every kickoff, one match at a time, to fill in a seven-market
                                        prediction card for all 104 matches, plus 12 group winners and a pre-tournament outright
                                        pool; no answer existed when the question was asked, so the evaluation is leakage-free by
                                        construction rather than by filtering, and the frozen archive holds 4,494 scored predictions.
                                        What the tournament establishes is a set of behaviours the six systems share. On match outcome
                                        they average 63.9%, level with backing the bookmaker’s favourite—which is in fact what they
                                        usually do. They agree with one another far more often than they are right, so a majority vote
                                        adds nothing. They under-commit to draws and to goals, and crowd their scoreline picks onto
                                        a single prototypical result. Accuracy tracks how lopsided a fixture is rather than how much is
                                        known about it: it collapses in the closest ties, where the dossiers are richest, while questions
                                        about the tournament as a whole are answered well. On this task the current generation of
                                        frontier systems is not sharply differentiated: the standings hold up at the top and the bottom
                                        across the run and churn in the middle, and the margins stay narrow throughout. The briefing
                                        dossiers, fixtures and official results are released as a benchmark, together with the scoring
                                        code.


                                        1. Introduction
                                        Forecasting is an unusually honest test of a reasoning system. A model that has read the entire
                                        Web can recall, summarise and re-derive; it cannot recall an event that has not happened yet.
                                        This makes genuine future events the one evaluation setting in which contamination is a category
                                        error rather than a threat to be mitigated: at the moment of asking, the answer exists nowhere to
                                        be recalled.
                                           Almost all published LLM forecasting evaluations nonetheless operate retrospectively. Au-
                                        tocast (Zou et al., 2022) freezes questions from resolved tournaments; LiveBench (White et al.,
                                        2025) and LiveCodeBench (Jain et al., 2025) rotate in newly published items; detection work asks
                                        whether a benchmark has leaked at all (Golchin and Surdeanu, 2024; Sainz et al., 2023); our own


                                        *Equal contribution.
                                        Correspondence: qizhangyang2000@gmail.com, zhenran.w.1103@gmail.com

Figure 1 | Top: a retrospective evaluation asks after the event resolves; this study asks before kickoff.
Bottom: the pipeline at one fixture, from the frozen pre-match package to the settled result.


S O C I E T Y B E N C H (Wang et al., 2026) anonymises real events into counterfactual worlds. Each
is a proxy for the property one actually wants: the answer did not exist when the model was asked.
ForecastBench (Karger et al., 2025) attains it by continuously refreshing questions that resolve in
the future, and is the closest antecedent to this work.
    We report a study in which that property holds exactly, over a single dense, fully observed
event: the 2026 FIFA World Cup. Between 10 June and 19 July 2026 a daily pipeline refreshed
a dossier for each of the 48 teams, locked fixture, venue, kickoff, weather, referee and a fixed
bookmaker handicap line into a prompt header, and asked six frontier LLMs—all with extended
thinking and native web search—to commit to seven markets for the next match, always before
kickoff. All 104 were covered. Results were settled afterwards, so the input to match 𝑡 +1 contains
the outcome of match 𝑡 and nothing later. Figure 1 sets the two designs side by side and shows
what happens at a single fixture.
    Two design choices make the result harder to explain away. The models ran at full strength:
each used extended thinking at its highest available setting and the provider’s own server-side
web search, so at prediction time they could read the same morning’s team news, injury reports
and odds that a human forecaster would. Every retrieval was executed by the provider’s
own service, which keeps the comparison a test of the model’s tool use, and 757 of the 848
stored responses carry a provider flag attesting that search was actually exercised. Coverage is
complete: all 104 fixtures, group stage through the final, every one answered before kickoff and
every run kept. Whatever the models did here, they did it with live access to the world and on
the complete fixture list.
    The headline result is a leaderboard. The six span 897 to 813 points, and on this task the
current generation of frontier systems is not sharply differentiated: the top and bottom of the
table hold up across the run rather than emerging only at the end, the middle reorders under a
change of scoring, and the margins stay narrow throughout. The tournament also resolves the
behaviour the six models share.
    They track the betting market rather than beat it, siding with the bookmaker’s favourite on
85.6–90.4% of matches for a mean accuracy, 63.9%, that is within noise of the 64.4% obtained


                                                   2

                                 SOCIETYBENCH                    W O R L D C U P A R E N A (this report)
           Temporal stance       Retrospective                   Prospective
           Leakage control       3-phase anonymisation           Answer did not exist when asked
           Ground truth          Extracted from discourse        Official scoreline
           Answer format         Probability + date              Single choice per market
           Scoring axes          Calibration, temporal           Market-weighted points
           Breadth               25 events, 2 languages          1 event, 104 matches, 39 days
           Elicitation           One-shot per cutoff             Rolling, one match at a time
           Key limitation        Anonymisation is a proxy        Single event; one choice per market

Table 1 | W O R L D C U P A R E N A is the prospective control condition for S O C I E T Y B E N C H : it buys freedom
from the memory assumption at the cost of breadth.


by mechanically backing that favourite. They are conservative in a way specific to football,
predicting 8–14 draws where 27 occurred and placing 28.0% of all scoreline picks on 2–1. They
herd, agreeing on the outcome in 76.0% of matches, so a majority vote adds nothing. Their
accuracy is a function of how lopsided the fixture is rather than of how much is known—86.5%
in the round of 32 against 8.3% in the semi-finals, where the dossiers are richest. And they are
macro-strong but micro-weak: the same systems answer tournament-level questions 20 to 44
points better than single matches. Section 4.3 gives the evidence.
Contributions. First, a fully prospective, leakage-free evaluation protocol for LLM forecasting,
executed end-to-end on a complete tournament with objective ground truth. Second, a frozen
public benchmark: the 48 team dossiers across 46 timestamped snapshots, the 104-fixture list
with team and venue metadata, and the official results that answer it. Third, an uncertainty-
aware reading of the leaderboard—bootstrap intervals and five alternative scoring designs—
together with five behavioural findings that survive all of them.


2. Related Work
Agent benchmarks. Most LLM and agent benchmarks target the task-completion axis: SWE-
bench (Jimenez et al., 2024) resolves real GitHub issues, WebArena (Zhou et al., 2024) runs
long-horizon web tasks, OSWorld (Xie et al., 2024) covers desktop workflows, and GAIA (Mialon
et al., 2024) poses assistant questions requiring tool use. All ask whether a system can execute a
sequence of operations to reach a known end state, and all can be graded the moment the run
finishes. W O R L D C U P A R E N A asks the opposite kind of question: not whether a model can
reach an answer that already exists, but whether it can name one that does not exist yet.


Forecasting benchmarks for LLMs. A separate line poses questions verifiable only once events
play out. Autocast (Zou et al., 2022) established the format of scoring LLMs against resolved
forecasting-tournament questions; Halawi et al. (Halawi et al., 2024) show that a retrieval-
and-reasoning pipeline can approach human crowd accuracy; Schoenegger et al. (Schoenegger
and Park, 2023; Schoenegger et al., 2024) run LLMs inside live tournaments and find that
ensembles rival crowds while individual models lag; ForecastBench (Karger et al., 2025) makes
the question refresh continuous, so that resolution always postdates the query. These sample
broadly and thinly—many questions, many domains, one shot each. W O R L D C U P A R E N A
trades that breadth for density: 104 tightly coupled predictions from a single domain, under a
fixed template, over 39 consecutive days, which is what makes within-tournament trends and
cross-model agreement measurable at all.


                                                          3

        Label      Model identifier            Thinking (highest available) Search (provider’s own)
        • Claude   claude-opus-4-8        thinking, 24k budget              native (web_search)
        • GPT      gpt-5.5                reasoning effort high             native (web_search)
        • Gemini   gemini-3.1-pro-preview thinking budget 24,576            native (google_search)
        • Kimi     kimi-k2.6              built-in thinking                 first-party ($web_search)
        • GLM      glm-5.2                thinking                          first-party search endpoint
        • Seed     doubao-seed-2-0-pro    reasoning effort high             native (web_search)

Table 2 | The six evaluated configurations, as of the end of the tournament. Every model ran at the
highest thinking setting its API exposes and used its provider’s own server-side search; the two
columns look heterogeneous only because vendors expose those controls under different names—a token
budget, a reasoning-effort level, or a switch with no dial. Every retrieval was executed by the provider’s
own service. Every prediction record carries a flag attesting whether search was actually exercised; 757 of
848 stored responses carry it. The cohort is a purposive snapshot: each family’s reasoning flagship at the
time of the run.


Contamination and live evaluation. Static benchmarks decay as their content enters pre-
training corpora (Sainz et al., 2023), and detection can only bound the damage after the
fact (Golchin and Surdeanu, 2024). The prevailing remedies are continuous refresh (Jain et al.,
2025; White et al., 2025) and live human preference (Chiang et al., 2024). Each is a proxy for
the property one actually wants—that the answer did not exist when the question was asked.
W O R L D C U P A R E N A obtains that property directly rather than approximating it, and pays for
it in scope: an event guaranteed uncontaminated is one that happens only once.


Football forecasting and market efficiency. Statistical models of football scorelines run from
Maher’s independent-Poisson formulation (Maher, 1982) through the Dixon–Coles correc-
tion (Dixon and Coles, 1997) to Bayesian-network systems (Constantinou et al., 2012). A parallel
literature treats bookmaker odds as a forecast in their own right and finds them hard to beat (For-
rest et al., 2005), the football instance of the efficient-market hypothesis (Fama, 1970). Most
LLM forecasting work is scored against chance or against other models; the betting line gives
W O R L D C U P A R E N A something stronger—a public, well-calibrated competitor that a model
must actually beat rather than merely exceed.


Relation to S O C I E T Y B E N C H . S O C I E T Y B E N C H (Wang et al., 2026) collects Web news and
discourse on a real social event, distils a chronology and generates an audited question bank
along two axes, calibration and temporal accuracy. Because those events have already occurred,
it applies a three-phase entity-and-date anonymisation so that a model cannot match a story
to memory—its single largest assumption. W O R L D C U P A R E N A is the same question asked
without that assumption: the tournament had not been played, real names and real dates go
to the models, and ground truth is an objective scoreline. The two are designed to be read as a
pair rather than ranked. S O C I E T Y B E N C H buys breadth—25 events, two languages, two scoring
axes—at the price of trusting anonymisation; W O R L D C U P A R E N A buys depth on a single
event and needs no such trust, and so serves as the control condition: if the anonymised setting
and the genuinely-future setting yield the same picture of what these models can and cannot
forecast, the assumption S O C I E T Y B E N C H makes was doing no harm. Together the two bracket
the question. Table 1 states the contrast term by term.




                                                     4

                                (a) Score accrues almost in lockstep                                      (b) Bootstrap intervals on match points
                          800                                                                   Claude
                                       Claude       Gemini        GLM
                                       GPT          Kimi          Seed
Cumulative match points




                                                                                                  GPT
                          600

                                                                                                  Kimi

                          400
                                                                                                 Seed


                          200                                                                     GLM


                                                  Group                    R32       R16 QFSF   Gemini
                            0
                                         20         40          60         80            100                    700        800
                                                   Match (chronological)                                 Match points (95% bootstrap CI)

Figure 2 | (a) Cumulative match points. The six trajectories are nearly parallel: models gain and lose
together—their herding, seen in the time domain. (b) Bootstrap intervals on the match component,
alongside the ordering of Table 3.


3. Method
The benchmark is one question asked 104 times. What follows is the shape of that question at a
single fixture, the rolling material a model reads before answering it, the three locks that keep
every answer ahead of its own result, and the arithmetic that turns seven fields into points.


3.1. Task

For each match the model receives a header identifying the fixture (competition stage, group,
date, kickoff time in two time zones, venue, city, altitude, home/neutral status, weather at
kickoff, appointed referee, and both head coaches), a fixed bookmaker handicap line, and the
full pre-match dossier of both teams. It is asked to reason step by step and then emit a single
JSON object with exactly seven fields:


                                     Market                                Options                                         Points
                                     Handicap (against a fixed line)       home covers / push / away covers                      4
                                     Half-time/full-time                   9 combinations                                        3
                                     Match outcome (1X2)                   home / draw / away                                    2
                                     Over/under 2.5 goals                  over / under                                          2
                                     Both teams to score                   yes / no                                              2
                                     Correct score                         X–Y                                                   2
                                     Odd/even total goals                  odd / even                                            1


All seven settle on the 90-minute scoreline including stoppage time; extra time and penalties
never count. The handicap line is fixed by us before kickoff and given to every model, so all
six face an identical line. The prompt requires the seven fields to be mutually consistent with
the stated scoreline. The system prompt states that the dossier is reference material and that the
model may rely on its own knowledge and searches. Markets, options and weights were fixed
before the tournament and held throughout; the template wording was refined twice.
   Every model always sat the same exam. At each fixture all six models received a byte-
identical prompt—same header, same dossiers, same handicap line, same template—and an-
swered it within the same window. Every comparison this report draws between models is

                                                                                 5

             Model       Total   Match    Group     Outright    𝑃 (rank 1)   95% CI (match)
             • Claude      897      786        55          56       0.536         [698, 879]
             • Seed        853      747        50          56       0.116         [665, 830]
             • GPT         845      764        50          31       0.206         [673, 856]
             • Kimi        839      749        55          35       0.104         [659, 838]
             • Gemini      827      717        50          60       0.012         [631, 800]
             • GLM         813      732        50          31       0.026         [641, 820]

Table 3 | Final standings. Match is out of a maximum 1664, Group out of 60, Outright out of 66. 𝑃 (rank 1)
and the confidence interval come from 10,000 bootstrap resamples of the 104 matches.


therefore a within-fixture comparison under identical conditions, and every refinement of the
template reached all six models alike. What a refinement can affect is comparison across time: a
rate computed over early fixtures is comparable to the same rate over late ones within the same
wording. Every prompt sent is archived verbatim.
    Two further question types are asked once each, before the tournament: the winner of each
of the 12 groups, fed the four dossiers of that group, and an outright pool—champion, the two
finalists, the four semi-finalists, the winning confederation, and whether total goals exceed a
line of 285.5—fed a compressed 48-team digest. The digest exists for a mundane reason: the full
dossiers run to roughly 420k tokens, far beyond the smallest context in the cohort, so a fixed
extraction compresses them to about 118k. All six receive the identical digest.


3.2. Rolling dossiers

Each team has a Markdown dossier containing a headline block (FIFA ranking, Elo, seeding), a
14-column squad table with market values, World Cup history, the last four years of results, key
players, recent developments, an overall assessment, and a market-value section. The frozen
pre-tournament baseline totals 623,383 characters across the 48 teams; by the final snapshot, after
match reports, injury updates and news had been folded in, it had grown to 1,171,239 characters.
We keep 46 timestamped snapshots, and each prediction records which snapshot it was served.


3.3. Three leakage locks

The design is leakage-free by construction, but three procedural locks protect the construction:

1. Snapshot lock. A prediction is served the snapshot current at that moment, which contains
   results of matches already played and nothing about the match being asked. Integration of a
   match report is gated on the match date being in the past.
2. Kickoff lock. Because the models search the live Web, a prediction issued after kickoff could
   simply retrieve the score. Every prediction in the archive was issued before its match kicked
   off, and the kickoff time is what gates the call.
3. Template lock. The prompt template, market list, scoring weights and the handicap line for
   a match are fixed before the six models are called, and the actual prompt sent is archived
   verbatim alongside the responses (171 archived prompts), retained for audit.


3.4. Scoring

Each market carries the weight shown above; group winners are worth 5 points each and the
outright pool 25 (champion), 10 (per correct finalist), 4 (per correct semi-finalist), 5 (winning

                                                    6

                                1X2 Handicap O/U 2.5 BTTS Odd/Even HT-FT Score
                                (+2)    (+4)    (+2) (+2)      (+1)  (+3) (+2)
       • Claude                 66.3        58.7       58.7   56.7        48.1    35.4    14.4
       • GPT                    63.5        52.9       62.5   55.8        51.9    32.9    16.3
       • Gemini                 61.5        52.9       50.0   54.8        47.1    32.9    11.5
       • Kimi                   64.4        53.8       54.8   53.8        52.9    32.9    15.4
       • GLM                    64.4        54.8       53.8   54.8        43.3    31.6    11.5
       • Seed                   63.5        53.8       61.5   53.8        52.9    30.4    11.5
       Mean                     63.9        54.5       56.9   55.0        49.4    32.7    13.5
       Majority vote            65.4        58.7       52.9   53.8        49.0    32.9    13.5
       Uniform guess       33.3             50.0       50.0   50.0        50.0    11.1     —
       Always modal answer 45.2               —        53.8   54.8          —       —     13.5
       Bookmaker favourite 64.4             53.8         —      —           —       —      —

Table 4 | Per-market accuracy (%) over 104 matches, with three reference points. The models clear
uniform guessing on 1X2 and HT-FT, but not the bookmaker-favourite baseline on 1X2, and barely the
coin flip on the highest-weighted market, the handicap.


confederation) and 4 (total-goals line). A match is therefore worth at most 16 points and
the match component at most 16 × 104 = 1664. Weights were set before the tournament and
deliberately flattened relative to bookmaker payout intuition, because several markets that look
hard are mostly luck. Scoring is a deterministic script over two frozen JSON files: the same
inputs always give the same totals.


4. Experiments
That protocol ran once, live, for the length of the tournament. This section first reports the six
systems that sat it and how the run proceeded, then the standings it produced together with the
uncertainty around them, and then two further readings of the same answers: accuracy market
by market against three reference points, and what survives when the archive is scored five
other ways.


4.1. Setup

Table 2 lists the six systems. All six are the reasoning-oriented flagship of their family at the time
of the run, and all six were run under the same two rules: thinking turned up as far as the API
allows, and search performed by the provider itself. Both rules hold for every model in this
cohort. What differs between rows of Table 2 is vocabulary, not treatment—one vendor takes a
token budget, another a reasoning-effort level, a third exposes a single fixed setting. Retrieval
was left entirely to the provider’s own service, which keeps the comparison a test of the model’s
tool use. Two models therefore ran on their vendors’ first-party endpoints, the only route that
exposes server-side search for them.
   The evaluation itself ran for the 39 days of the tournament, from 10 June to 19 July 2026.
Every fixture was answered live, in the hours before its kickoff and in the order the tournament
played them. The archive fixes 104 × 7 × 6 = 4,368 match-market picks, 12 × 6 = 72 group-winner
picks and 54 outright slots, for 4,494 scored predictions in total; the raw store holds 848 model
responses across 53 batches, comprising 786,626 characters of model-written analysis.




                                                   7

                                                     Uniform / modal guess      Claude        Gemini           GLM
                           64.4                      Bookmaker favourite        GPT           Kimi             Seed
               60
                                        53.8
Accuracy (%)




               40



               20



                0
                    1X2      Handicap      O/U 2.5        BTTS       Odd/Even         HT-FT            Score
                    (+2)       (+4)         (+2)          (+2)         (+1)           (+3)             (+2)

Figure 3 | Per-market accuracy against uniform/modal guessing (dashed grey) and, where it applies, the
bookmaker-favourite baseline (solid violet). The two violet lines are the standard these predictions are
measured against. Bar colours identify models consistently across every figure and table.


4.2. The leaderboard

Claude finishes first with 897 points and GLM last with 813, a spread of 84 points (10.3%).
Table 3 and Figure 2b report what a bootstrap over matches makes of that spread (Efron and
Tibshirani, 1994). Claude is first in 53.6% of 10,000 resamples; the paired difference against GPT
is +22 points with a 95% interval of [−49, +94], and even against last-placed-on-match-points
Gemini it is +69 with [−6, +148]. Only the Claude–Gemini contrast approaches conventional
significance ( 𝑃 ( Δ > 0) = 0.964), and it does so on the component where Gemini is weakest while
Gemini simultaneously wins the outright pool.
   Seen over time rather than as a final tally, the order is reasonably stable at both ends. The
cumulative leader changed four times, all of them inside the first twelve days, and Claude
stayed in front from 23 June onward; Gemini and GLM spent most of the second half in the
bottom two. The middle is a different matter—Kimi and Seed trade places from day to day.
Figure 2a plots the trajectories. The margin behind that order is 84 points over 104 matches,
and the bootstrap in Table 3 gives the leader a 0.54 probability of finishing first on a resampled
tournament. Six systems from six organisations, all at their highest thinking setting and all
searching the live Web, land within a few percentage points of each other on every market we
score.


4.3. Market-level accuracy

Table 4 and Figure 3 give the market-level picture. The models are far above uniform guessing
where the option set is large—63.9% against 33.3% on 1X2, 32.7% against 11.1% on half-time/full-
time—and that signal disappears against a competent baseline. Mechanically backing the side
the handicap line favours yields 64.4% on 1X2, which only Claude (66.3%) exceeds, by two
matches; on the handicap market itself the baseline yields 53.8% against a model range of
52.9–58.7%. Aggregation does not help either: a majority vote reaches 65.4% on 1X2, within
noise of the best single model.
    Figure 4 and Tables 5 and 6 give the evidence for the five shared properties set out in Section 1:
the models track the betting line, under-commit to draws and to goals, agree with one another
far more often than they are right, lose accuracy as fixtures tighten, and answer tournament-level
questions far better than single matches. Read together, the five describe one property with one
cause. Forecasting an unplayed match sits outside every training objective in this cohort, so what

                                                      8

                                (a) Draw blindness                                                       (b) Goals under-predicted                                     (c) Scoreline mode collapse




                                                                        Implied tournament goals
                           30
Draws predicted (of 104)


                                                       actual 27                                                               actual 303                                                            Predicted
                                                                                                   300                                                           25




                                                                                                                                            Share of picks (%)
                                                                                                                                                                                                     Actual

                           20                                                                                                                                    20
                                                                                                   200
                                                                                                                                                                 15

                           10                                                                                                                                    10
                                                                                                   100
                                                                                                                                                                  5

                            0                                                                        0                                                            0
                                               i      i                                                                 i      i
                                  de GPT    in      m     M   ed                                           de GPT    in      m     M   ed
                                                        GL Se                                                                    GL Se




                                                                                                                                                                       1
                                                                                                                                                                           0
                                                                                                                                                                                2
                                                                                                                                                                                     1
                                                                                                                                                                                          2
                                                                                                                                                                                               0
                                                                                                                                                                                                    0
                                                                                                                                                                                                         0
                                                                                                                                                                                                              1
                               au         m      Ki                                                     au         m      Ki




                                                                                                                                                                      2-
                                                                                                                                                                           2-
                                                                                                                                                                                1-
                                                                                                                                                                                     1-
                                                                                                                                                                                          0-
                                                                                                                                                                                               3-
                                                                                                                                                                                                    1-
                                                                                                                                                                                                         0-
                                                                                                                                                                                                              0-
                            Cl         Ge                                                            Cl         Ge

Figure 4 | Three faces of the same conservatism. (a) Draws predicted versus the 27 that occurred. (b) Total
goals implied by the models’ scoreline picks versus the 303 actually scored. (c) Distribution of scoreline
picks against the true distribution; 2–1 absorbs 28.0% of all picks.

                                Round                  𝑛    Draws Model mean Bookmaker fav. Best model Points/match
                                Group                72            20                                      64.4                      63.9                             68.1                          7.26
                                Round of 32          16             3                                      86.5                      81.2                             87.5                          8.47
                                Round of 16           8             1                                      52.1                      75.0                             75.0                          6.42
                                Quarter-final         4             2                                      45.8                      50.0                             50.0                          5.79
                                Semi-final            2             0                                       8.3                       0.0                             50.0                          4.42
                                Final & 3rd           2             1                                       8.3                       0.0                             50.0                          3.75

Table 5 | 1X2 accuracy (%) and match points by round. Information about the teams is at its richest in the
last four rows and performance at its worst.


the benchmark measures is a by-product of general reasoning and retrieval—and by-products of
the same recipe converge. That is the simplest account of why six systems from six organisations
score alike.


4.4. Five scoring designs

Every number so far rests on one scoring design, and that design is a choice. The archive lets us
test how much the conclusions depend on it: we re-aggregate the same 4,494 locked predictions
five ways—the same stored answers throughout, only the arithmetic changes—and ask whether
the ranking survives.
    Three different models finish first. Claude leads three views, Seed the second half of the
tournament, GPT the daily index; the only ordering statement that survives all five is that
Gemini is never better than third. The two views that overturn the headline each remove a
specific advantage. View 3 splits the tournament at its midpoint—Claude wins the first half by
14 points and loses the second by 3, so its lead is built on group-stage football. View 5 removes
magnitude, counting each day equally, and Claude falls to fifth. Its advantage is concentrated in
a minority of high-scoring days, which view 5 brings out.
    Averaged over the five, the order is Claude, GPT, Kimi and Seed, GLM, Gemini. Mean
rank across the designs: 2.0, 2.6, 3.2 and 3.2, 4.8 and 5.2. Figure 5b gives each model’s share of
the points available under every design.
   Within a day the spread is ten times the tournament-long spread. The 104 matches fall
on 34 days, and a day is what a reader of the live site actually saw (Figure 6). The mean gap


                                                                                                                     9

        Model            Groups (/12) Champion Finalists (/2) Semis (/4)                                                                       Confed. Goals line Points
        • Claude                   11                   ✓                    1                                                  3                     ✓              ✓                56
        • GPT                      10                   —                    1                                                  3                     ✓              ✓                31
        • Gemini                   10                   ✓                    1                                                  4                     ✓              ✓                60
        • Kimi                     11                   —                    1                                                  4                     ✓              ✓                35
        • GLM                      10                   —                    1                                                  4                     ✓              —                31
        • Seed                     10                   ✓                    1                                                  3                     ✓              ✓                56

Table 6 | Tournament-level questions, all answered before the opening match. Ground truth: champion
Spain; finalists Spain and Argentina; semi-finalists France, Spain, England, Argentina; winning confeder-
ation Europe; 303 goals against a line of 285.5.

            (a) Three different models finish first                                                                             (b) Share of available points in each view




                                                                                       Score (% of that view's maximum)
        1                                                                  GPT                                                         Claude             Gemini     GLM
                                                                                                                          100
                                                                                                                                       GPT                Kimi       Seed

        2                                                                  Kimi
                                                                                                                           80

        3                                                                  GLM
                                                                                                                           60
 Rank




        4                                                                  Seed
                                                                                                                           40

        5                                                                  Claude
                                                                                                                           20

        6                                                                  Gemini
                                                                                                                            0
             nly           alf              alf        card          100                                                             nly            half      half      card        100
        ch o       First h             nd h       Full          ly =                                                          ch o         Firs
                                                                                                                                                t         ond      Full        ly =
Mat                              Sec
                                    o
                                                            Dai                                                            Mat                        Sec                  Dai

Figure 5 | (a) Rank of each model under the five scoring designs of Table 7. Three different models finish
first depending only on how the points are added up. (b) Each view rescaled to its own maximum, giving
every model’s share of the points available in it.


between the best and worst model within a single day is 43.6 points on the 0–100 index, whereas
over the whole tournament the six are separated by 4.1. Resolving a margin of that size scales as
√
  𝑛 in the number of matches. Every model led at least one day, and 26 of the 34 days have a
unique leader.


5. Conclusion
We ran six frontier LLMs through the entire 2026 World Cup in real time. Each was given a
rolling dossier for all 48 teams, refreshed daily across 46 timestamped snapshots, and was asked
before every kickoff to fill in a seven-market prediction card for the next fixture, one match
at a time, for all 104 matches. The same six also answered 12 group-winner questions and a
pre-tournament outright pool. That is 4,494 scored predictions, from 53 prediction batches,
alongside 848 stored model responses containing 786,626 characters of model-written analysis
and 171 prompts archived byte-identically to what was sent.
   Results were settled from the official 90-minute scoreline and written back into the dossiers
only afterwards, so no model ever saw an outcome before committing to it. Because the
tournament had not been played, leakage-freedom is a property of the calendar itself: the
evaluation is clean by construction rather than by filtering.
        Scoring is a deterministic script over two frozen JSON files. The benchmark is released—the


                                                                                  10

                  # View                                                       Claude GPT Gemini Kimi GLM Seed Winner
                  1   Match markets only (/1664)                                        786       764              717      749          732            747      Claude
                  2   First half of tournament (/832)                                  403       389               384      372         356             361      Claude
                  3   Second half of tournament (/832)                                  383       375              333      377          376            386      Seed
                  4   Full scorecard (/1790)                                            897       845              827      839          813            853      Claude
                  5   Daily, best model = 100 (/100)                                   75.5      78.7             72.8      76.3        76.2            75.7     GPT
                      Rank range across the five                                       1–5       1–5              3–6       2–4             3–6         1–5

Table 7 | The same predictions, five scoring designs. View 1 keeps only the 104 pick cards; views 2 and 3
split those cards at the chronological midpoint; view 4 is the full scorecard including group winners and
the outright pool; view 5 scores each of the 34 match-days separately, rescales each day so that day’s
best model reads 100, and averages the 34 daily indices—which weights days rather than points and so
removes the size of a win. Bold marks the leader of each view.

                      (a) Daily index: each match-day rescaled so its best model reads 100 (red ring = that day's best)
                                                                                                                                                                             100
       Claude
                                                                                                                                                                             80
               GPT
      Gemini                                                                                                                                                                 60

               Kimi                                                                                                                                                          40

               GLM
                                                                                                                                                                             20
               Seed
                                                                                                                                                                             0
                      06-11


                               06-13


                                       06-15


                                               06-17


                                                       06-19


                                                               06-21


                                                                       06-23


                                                                               06-25


                                                                                         06-27


                                                                                                  06-29


                                                                                                          07-01


                                                                                                                    07-03


                                                                                                                            07-05


                                                                                                                                    07-07


                                                                                                                                                07-10


                                                                                                                                                         07-14


                                                                                                                                                                     07-18
                      (b) Spread within a day                                                                                               (c) Every model won a day
               100                                                                                                          Claude
Best − worst




                                                                                                                               GPT
                                                                                                                            Gemini
                50            mean 43.6
                                                                                                                               Kimi
                                                                                                                               GLM
                                                                                                                              Seed
                 0
                                                                                                                                            0                    5
                                                                                                                                            Days won (ties shared)

Figure 6 | The 34 match-days. (a) Each day rescaled so its best model reads 100; a red ring marks that
day’s leader. (b) The gap between the day’s best and worst model. (c) Days led, with ties shared.


48 dossiers across 46 timestamped snapshots, the fixtures and the official results—together with
the scoring code and the analysis code that regenerates every number and figure in this report.
Prompts, raw model responses and our own predictions are retained and available for audit;
what the public release carries is the question paper and the answer key. A public site carries the
per-match pick cards, a live leaderboard, and links to the benchmark materials and the pipeline:
https://co-minder.github.io/worldcup2026/.




                                                                                          11

References
W.-L. Chiang, L. Zheng, Y. Sheng, A. N. Angelopoulos, T. Li, D. Li, B. Zhu, H. Zhang, M. I.
 Jordan, J. E. Gonzalez, and I. Stoica. Chatbot arena: An open platform for evaluating LLMs by
 human preference. In International Conference on Machine Learning (ICML), 2024.

A. C. Constantinou, N. E. Fenton, and M. Neil. pi-football: A Bayesian network model for
  forecasting association football match outcomes. Knowledge-Based Systems, 36:322–339, 2012.

M. J. Dixon and S. G. Coles. Modelling association football scores and inefficiencies in the
 football betting market. Journal of the Royal Statistical Society: Series C, 46(2):265–280, 1997.

B. Efron and R. J. Tibshirani. An Introduction to the Bootstrap. Chapman and Hall/CRC, 1994.

E. F. Fama. Efficient capital markets: A review of theory and empirical work. The Journal of
  Finance, 25(2):383–417, 1970.

D. Forrest, J. Goddard, and R. Simmons. Odds-setters as forecasters: The case of English football.
  International Journal of Forecasting, 21(3):551–564, 2005.

S. Golchin and M. Surdeanu. Time travel in LLMs: Tracing data contamination in large language
   models. In International Conference on Learning Representations (ICLR), 2024.

D. Halawi, F. Zhang, C. Yueh-Han, and J. Steinhardt. Approaching human-level forecasting
  with language models. arXiv preprint arXiv:2402.18563, 2024.

N. Jain, K. Han, A. Gu, W.-D. Li, F. Yan, T. Zhang, S. Wang, A. Solar-Lezama, K. Sen, and I. Stoica.
  LiveCodeBench: Holistic and contamination free evaluation of large language models for
  code. In International Conference on Learning Representations (ICLR), 2025.

C. E. Jimenez, J. Yang, A. Wettig, S. Yao, K. Pei, O. Press, and K. Narasimhan. SWE-bench: Can
  language models resolve real-world GitHub issues? In International Conference on Learning
  Representations (ICLR), 2024.

E. Karger, H. Bastani, C. Yueh-Han, Z. Jacobs, D. Halawi, F. Zhang, and P. E. Tetlock. Forecast-
   Bench: A dynamic benchmark of AI forecasting capabilities. In International Conference on
  Learning Representations (ICLR), 2025.

M. J. Maher. Modelling association football scores. Statistica Neerlandica, 36(3):109–118, 1982.

G. Mialon, C. Fourrier, C. Swift, T. Wolf, Y. LeCun, and T. Scialom. GAIA: A benchmark for
  general AI assistants. In International Conference on Learning Representations (ICLR), 2024.

O. Sainz, J. A. Campos, I. García-Ferrero, J. Etxaniz, O. L. de Lacalle, and E. Agirre. NLP
  evaluation in trouble: On the need to measure LLM data contamination for each benchmark.
  In Findings of the Association for Computational Linguistics: EMNLP, 2023.

P. Schoenegger and P. S. Park. Large language model prediction capabilities: Evidence from a
   real-world forecasting tournament. arXiv preprint arXiv:2310.13014, 2023.

P. Schoenegger, I. Tuminauskaite, P. S. Park, and P. E. Tetlock. Wisdom of the silicon crowd: LLM
   ensemble prediction capabilities rival human crowd accuracy. Science Advances, 10(45), 2024.

Z. Wang, Z. Bian, J. Li, and Z. Qi. SocietyBench: Forecasting counterfactual social-world
  evolution, 2026. Manuscript under review.


                                                12

C. White, S. Dooley, M. Roberts, A. Pal, B. Feuer, S. Jain, R. Shwartz-Ziv, N. Jain, K. Saifullah,
  S. Naidu, C. Hegde, Y. LeCun, T. Goldstein, W. Neiswanger, and M. Goldblum. LiveBench: A
  challenging, contamination-limited LLM benchmark. In International Conference on Learning
  Representations (ICLR), 2025.

T. Xie, D. Zhang, J. Chen, X. Li, S. Zhao, R. Lu, K. Tan, Y. Xu, Q. Sun, Y. Cheng, T. Ou, Y. Su,
   C. Wang, and T. Yu. OSWorld: Benchmarking multimodal agents for open-ended tasks in real
   computer environments. In Advances in Neural Information Processing Systems (NeurIPS), 2024.

S. Zhou, F. F. Xu, H. Zhu, X. Zhou, R. Lo, A. Sridhar, X. Cheng, T. Ou, Y. Bisk, D. Fried, U. Alon,
   and G. Neubig. WebArena: A realistic web environment for building autonomous agents. In
   International Conference on Learning Representations (ICLR), 2024.

A. Zou, T. Xiao, R. Jia, J. Kwon, M. Mazeika, R. Li, D. Song, J. Steinhardt, O. Evans, and
  D. Hendrycks. Forecasting future world events with neural networks. In Advances in Neural
  Information Processing Systems (Datasets and Benchmarks Track), 2022.




                                                13
