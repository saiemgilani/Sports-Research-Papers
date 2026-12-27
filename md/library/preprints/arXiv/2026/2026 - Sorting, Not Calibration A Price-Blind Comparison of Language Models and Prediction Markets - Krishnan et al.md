<!-- source: library/preprints/arXiv/2026/2026 - Sorting, Not Calibration A Price-Blind Comparison of Language Models and Prediction Markets - Krishnan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.19068 -->
<!-- authors: Adithyan Krishnan, Ritu Rajesh Kanchi, Mukunda NS, Ishaan Bhola -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Sorting, Not Calibration: A Price-Blind Comparison of Language Models and Prediction Markets

                                            Sorting, Not Calibration: A Price-Blind Comparison
                                                of Language Models and Prediction Markets
                                                     Adithyan Krishnan                 Ritu Rajesh Kanchi                   Mukunda NS                       Ishaan Bhola
                                                      SuperAGI Research                 SuperAGI Research                SuperAGI Research                SuperAGI Research



                                               Abstract—We compare eight language models with prediction-                ten cents or less. The third, PolyBench’s published week, was
                                            market prices on Polymarket and Kalshi. The benchmark has                    drawn without that rule, and we rest no claim on it alone.
                                            10,536 market moments, and the headline results use the 4,865                    The model has to form its own number. If a model is
arXiv:2612.19068v1 [q-fin.ST] 30 Sep 2026




                                            held-out primary rows. The models never see a price or order
                                            book, and most rows carry no news, so they work with less                    shown the market price, whatever it returns is contaminated by
                                            information than the market. The market beats every model.                   the number it was handed. Language models move markedly
                                            The gap is in sorting, not calibration: the models separate likely           toward a crowd estimate when shown one [2]. No model in this
                                            from unlikely outcomes less well than the crowd does. Resolution             study sees the price, the best bid, the best ask, the depth or the
                                            accounts for 79 to 99 per cent of each model’s shortfall, and                book; it sees the question, the resolution rules, the scheduled
                                            no monotone rescaling recovers more than about a fifth of it,
                                            or two fifths on the non-sports rows, where the gap is widest.               close and a frozen news snapshot.
                                            News improves sorting for nearly every model, significantly only                 The model must not already know the answer. Restricting
                                            on the window whose news carries a leakage caveat, and never                 retrieval by date does not prevent leakage: one audit found
                                            to the market’s level. The models are also wrong together. On                major post-cutoff information in 71 and 81 per cent of date-
                                            rows the market got right, two models land on the same wrong                 filtered pages, with the answer revealed outright for 41 and 55
                                            side 2.7 to 4.3 times as often as independent forecasters would.
                                            Simulated forecasters that share only each model’s fitted line               per cent [5]. A model forecasts a row only if its exact published
                                            to the price reach 1.4 to 2.2. Adding each row’s features or its             version was released before that row’s outcome could be known,
                                            event still leaves them below the real rate. News reduces this               the news was captured before the forecast moment, and no
                                            agreement only slightly, and we cannot tell missing information              model performs a live web search.
                                            apart from shared training or the shared prompt. No combination                  With those three conditions in place, the market is more
                                            of the models, equal-weighted or learned, matches the market.
                                            Returns are no worse in thin markets, though the accuracy gap                accurate than every model in every depth bucket on the two live-
                                            narrows in deeper order books, clearly on one window and less                book windows. The gap is resolution rather than calibration:
                                            robustly on another. These results are exploratory. We release               no monotone rescaling recovers more than about a fifth overall.
                                            the benchmark, model outputs and code,1 except one window’s                  The losses concentrate where a model contradicts the crowd
                                            market data, which cannot be redistributed.                                  (Section 6.3). The models also err together: on rows the market
                                                                                                                         got right, two models land on the same wrong side 2.7 to 4.3
                                            1 Introduction                                                               times as often as independent forecasters would. Controlling
                                                                                                                         for what they were jointly given leaves that rate well above
                                                A prediction market turns a question about the future into a
                                                                                                                         what those inputs alone produce, and adding news lowers their
                                            contract that pays one dollar if the answer is Yes and nothing if
                                                                                                                         agreement only slightly; information none of them had, shared
                                            it is No. Its trading price is a probability with money behind it,
                                                                                                                         training and a shared prompt remain. No combination of the
                                            and decades of work have found those prices hard to beat [1].
                                                                                                                         models reaches the market (Section 6.4).
                                            Recent studies report that large language models now forecast
                                                                                                                             We contribute a replay benchmark of 10,536 market moments
                                            about as well as human crowds [2], beat the median forecaster
                                                                                                                         on two venues, a price-blind evaluation harness (the code that
                                            on public tournaments [3], and, in one recent workshop paper
                                                                                                                         prompts each model and records its answer) run over eight
                                            on prediction markets, match the price on accuracy while
                                                                                                                         release-date-eligible models, the finding that the accuracy gap
                                            earning higher returns [4]. If that is right, it is a notable claim
                                                                                                                         lies on the resolution axis, checked against recalibration and
                                            about machine judgment. It is also hard to test, because three
                                                                                                                         learned combination, and a correlated-error measure tested
                                            things have to be true of the comparison.
                                                                                                                         against shared shrinkage, the observable features of a row and
                                                The market has to be trading. On both venues a fresh
                                                                                                                         the event itself.
                                            listing carries a one-cent bid against a ninety-nine-cent ask,
                                            and the midpoint is fifty cents whatever the event’s real chance. 2 Related Work
                                            Every row of the two live-book windows has a live book at
                                                                                                                             Language models as forecasters. An ensemble of twelve
                                            the forecast moment: quotes on both sides, with a spread of
                                                                                                                         models matches a human crowd on tournament questions [2],
                                               1 Code: https://github.com/TransformerOptimus/llm-vs-prediction-markets.
                                                                                                                         and frontier models now score better than the median Metaculus
                                            Data: https://huggingface.co/datasets/SuperAGI/llm-vs-prediction-markets and forecaster but behind assembled experts [3]. Pairing thousands
                                            https://huggingface.co/datasets/SuperAGI/llm-vs-prediction-markets-news.     of tournament questions with a date-organised news corpus

                                              Window B (Polymarket)                                         Window C (Kalshi)
                              1



                            0.75
      Mean model forecast




                             0.5



                            0.25



                              0
                                   0   0.25             0.5            0.75           10             0.25           0.5           0.75   1
                                          Market price (mean in band)                                   Market price (mean in band)
                                                     GPT-5.2                    gpt-oss-120b                Kimi K2.5
                                                  DeepSeek V3.2                   GPT-5.5                    GLM-5.1
                                                    Kimi K2.6                 DeepSeek V4 Pro          Market price (diagonal)
                                               All models, with news      All models, news removed      Share resolved Yes

Fig. 1: No model sees the market price, yet the forecasts flatten against it. Black lines are all models pooled on news-bearing
rows, with (solid) and without (dotted) the news, in four price bands. Grey crosses are the actual Yes share on those rows.
Coloured markers are each model’s mean forecast in the lowest and highest band, over all primary rows. Test split; pooled
lines use news-bearing rows, per-model markers use every row. Top-band Yes share: 91 and 87 per cent on news-bearing rows,
86 and 84 on all.

left model accuracy far below a human expert baseline, though       Scoring. We score with the Brier score [15] and split it
retrieval helped [6]. On a rolling benchmark, expert forecasters with Murphy’s partition [16]. Binning is not harmless [17],
still beat the best model at p < 0.001 [7]. A retrieval system so we repeat the decomposition without bins using isotonic
scored 0.179 in Brier against the crowd’s 0.149, passing it only regression [18]; the attribution to resolution is unchanged
on selected subsets [8].                                          (Section 6.2). We also refit each model with a Platt sigmoid [19]
   Models trading live on Polymarket and Kalshi returned −16 on held-out data.
to −31 per cent on Kalshi over 57 days [9]. A recent workshop       Correlated errors. Across more than 350 models, two
paper [4] reports a model whose accuracy is indistinguishable models that are both wrong give the same wrong answer 60
from the price. Our design differs on all three counts of per cent of the time, and the correlation is strongest among
Section 1. Profit need not track accuracy: a forecaster less the largest [20]. Three models on 568 forecasting questions
accurate than the price can still profit by disagreeing with show a mean pairwise error correlation of 0.77 [21]. We
it [10].                                                          correlate departures from the market price instead, because raw
   What the model is shown. PolyBench [11] covers 38,666 error correlation overstates agreement when forecasts move
binary Polymarket markets in February 2026, but its prompt little relative to outcomes, and provide a shrinkage simulation
injects order-book spreads and midpoint prices. So does Prophet as the null (Section 6.4). When decision makers adopt the
Arena [12], whose frontier models match the market in Brier same rule, errors become structural [22], and the right amount
score and beat it on calibration and return. Window A of our of extremizing falls to nothing as forecasters’ information
benchmark is PolyBench’s published data: we reuse its market overlaps [23].
rows and news, not its protocol. Every model here is asked with
no price, bid, ask or book in the prompt, as in Hindcast [13], 3 Benchmark
which replays 216 Polymarket markets with small open-weight         A row is a market-moment. One row is one market at
models but does not compare their Brier score with the price’s. one instant. The model-visible part is the question, event title,
   What the price is. Thin markets carry known distortions, resolution rules, scheduled close and a frozen news snapshot.
such as the favourite-longshot bias, under which cheap contracts The analysis-only part (order book, price, outcome, price path,
are overbet [14]. Our models do buy longshots when they lean fee schedule) is never shown to any model; the separation is
against the crowd, and lose on them through fees and mispricing enforced in the harness.
in proportions that vary by window (Section 6.3).                   Three windows, never pooled. Window A is PolyBench’s
   Leakage. Date-filtered retrieval does not prevent leakage [5], February 2026 week on Polymarket [11], with every model
so we use no retrieval at forecast time and admit a model by asked under our protocol. Window C is Kalshi over four weeks
its published release date (Section 4).                           in May–June 2026, and Window B is Polymarket over 26

days in July–August 2026 (Table I). The letters are labels, not      4 Models and Evaluation Harness
calendar order.
                                                                      Roster and eligibility. Eight models are scored. A model
   Sampling. Each market enters at most once, on the first day may forecast a row only if its exact published version was
its 18:00 UTC order book is live: quotes on both sides, spread released before the row’s outcome could be known; in practice
ten cents or less. Each day contributes 120 non-ladder rows every model was released before its first window opened. The
(24 from each of five per-day depth groups, not the analysis four models published between August 2025 and January 2026
buckets of Table I) plus 20 ladder rows; one Window B day had run on all three windows. The four published between 7 and 24
only 99 eligible non-ladder markets. Ladders (Bitcoin above April 2026 are ineligible for Window A (February 2026) and
$70k, $72k, $74k) stay out of the primary set and are scored eligible for Window C (May to June) and Window B (July to
on their own in Section 6.1. Window A was drawn without the August). The rule is a property of dates rather than of a leakage
live-book rule; we use its rows as PolyBench published them. test that might fail silently. The full roster is in Appendix V.
   The market’s probability. We take the crowd’s probability          Hosts and settings. GPT-5.2 and GPT-5.5 are served by
to be the midpoint of the best bid and best ask at the forecast    their developer; OpenAI returned dated snapshots on every call,
moment. Window B and Window C store that midpoint directly.        confirming     the checkpoint did not change. Every open-weight
On Window A the stored price is a stale sweep, so we               model   is pinned   to a single host with fallback routing off, and
recompute the midpoint from the book for consistency across        the  served    model  string is checked on every reply. Settings
windows.                                                           are fixed:   temperature   0 where the host accepts it, one sample
   News. For Window B and Window C we built a frozen               per  row,  4,000-token   reply limit. Thinking is a reasoning-effort
snapshot from the Common Crawl news archive, captured              level  of medium    on  the OpenAI    models and gpt-oss-120b, and
strictly before the forecast moment; rows whose news carries       a 1,000-token     budget  on the  others; the asymmetry cannot be
a late dateline are dropped. Window A keeps the articles           removed     (Section  7).
PolyBench supplied, stamped as fetched at the forecast moment;        Prompt. Every model receives the same template (Ap-
159 of its rows carry a dateline at least two days after that      pendix   W), requiring a final PROBABILITY: line. It contains
stamp, so those articles were fetched later, and the rows are      no  price,  bid, ask, depth or book. All scored calls use this one
dropped. About seven in ten Window B and Window C rows             template.
have no news at all, so results distinguish two arms: rows with       Forced answers. An unparseable reply is re-asked once
news and all rows. The attachment rules are in Appendix D.         with  a stricter instruction; a second failure is recorded as failed.
                                                                   Across all scored runs 79 rows failed, all from four models,
   The primary analysis set. Headline numbers use a filtered 42 inside the primary set. On the test split, filling every failure
subset. Ladder rows go because their prices are formulas. with 0.5 moves no Brier edge by more than 0.0011; filling
Rows whose end date appears to have moved go because each with the worst possible answer moves none by more than
the model may have answered a different question from the 0.0077, always in the direction that makes the models look
one that settled; detection relies on internal inconsistency (slug worse. The re-ask was needed on 4 to 14 per cent of rows for
date versus game start, or scheduled close versus a date in Kimi K2.5, about 5 per cent for DeepSeek V4 Pro and at most
the question text), so a clean edit that left no trace would 3 per cent for every other model.
pass (Section 7). This fires on 253 Window B rows and none            Leak checks at call time. Two checks run before every
elsewhere. Late-dateline rows go for the leakage reason above call. The first rejects a row whose news capture time is not
(159 of 2,997 on Window A). Rows priced outside 0.05 to strictly before its forecast moment. The second scans for a
0.95 go because near the boundaries one surprise swamps the dateline two or more days after the forecast moment, besides
comparison. What remains is 1,550, 1,865 and 2,669 rows.           the benchmark’s own flag, which is anchored on the capture
   Split. Each window’s primary set is divided 20 per cent time (Appendix D). A row that would leak is never sent.
calibration and 80 per cent test, drawn within each window-           Memory probe. Every news-bearing row is asked again with
by-depth-bucket-by-sports cell so the two halves match in the news removed. The pair measures what the news was worth
composition, under a fixed seed. The recalibration control of and flags rows a model may have memorised; flag rates over
Section 5 is fitted on the calibration split, so it never sees the whole probe runs are 0.8 to 2.3 per cent. Appendix X gives
rows it is judged on.                                              the rule and a validation exercise whose result is genuinely
   Depth. Depth is the dollars resting on the five best prices inconclusive (Section 7).
on each side of the Yes book at the forecast moment. Each             Scale and cost. The study is 97,465 model calls, costing
window’s primary set is cut into five equal-count buckets          about   $620.
(Table I), formed within a window, so bucket 1 always means
thin relative to that window.                                      5 Evaluation
   Fees. Trading results charge each venue’s real taker-fee            Accuracy.  We score with the Brier score [15], BS(p) =
                                                                     n−1 (pi − yi )2 , and compare a model with the crowd by
                                                                         ∑︁
schedule per row; both schedules peak at even money, which
is where most disputed trades sit. The exact formulas are in         the Brier edge ∆ = BS(q) − BS(p), so positive means the
Appendix C.                                                          model was more accurate. We report the difference rather than

TABLE I: The benchmark. Drawn is every row sampled; in play drops the 159 Window A late-dateline rows. The primary set
drops ladders, 253 moved-end-date Window B rows, and prices outside 0.05–0.95; headline numbers use its test split. Depth
cuts are the four boundaries between five equal-count buckets within each window.
                                                            All rows                Primary set
     Window Venue                   Dates                 Drawn In play Rows Test split With news Sports Depth cuts ($)
     A        Polymarket (PolyBench) 6–12 Feb 2026        2,997   2,838 1,550     1,248       1,434   82% 293 / 619 / 1,672 / 11,334
     B        Polymarket             15 Jul–9 Aug 2026    3,619   3,619 1,865     1,480         563   73% 330 / 775 / 1,676 / 4,421
     C        Kalshi                 14 May–10 Jun 2026   3,920   3,920 2,669     2,137         752   81% 566 / 1,472 / 2,692 / 4,761


two levels because the level depends on how hard a window’s          with the independent rate. Equations and construction are in
questions happened to be.                                            Appendix F.
  Splitting the score. We separate the Brier score with                 Exploratory status. The analyses in this paper, including
Murphy’s partition [16],                                             the scripts of Appendix U, are exploratory.
                                                                        Depth. We measure whether losses grow as the book thins
         BS =          ⏞REL         − RES
                                      ⏞⏟⏟⏞ +        ⏞UNC       , (1)
                         ⏟⏟ ⏞                         ⏟⏟ ⏞           by the thin-minus-deep return gap and the slope of return on
                  calibration error   sorting fixed by outcomes
                                                                     the natural log of depth.
computed over ten equal-width bins. Reliability measures                Uncertainty. All intervals are 95 per cent bootstrap ranges
whether stated probabilities are honest; resolution measures resampling events rather than rows, because markets within one
whether the forecaster separates events that happen from events event move together and resampling rows would give intervals
that do not. Uncertainty depends only on the outcomes, so it that are too narrow. The main tables use 2,000 resamples;
cancels from the edge.                                               exploratory scripts use 1,000.
   Recalibration control. If the gap were a calibration failure         Which rows a number uses. Every result is computed
it could be repaired after the fact by rescaling. We test that on the test split or a named subset of it. The exceptions are
directly, fitting the two-parameter Platt sigmoid [19] to each Table I, which describes the benchmark, counts over whole runs
model’s probabilities on the calibration split and scoring the (failures, probe flag rates), and the cross-fitted variants below.
mapped probabilities on the test split. We report the fraction The calibration split is used to fit the recalibration control and
of the Brier gap it recovers.                                        the combination rules, which are then scored on the test split;
   Money. We simulate trading from the book at the forecast the cross-fitted variants score every row because no held-out
moment: if the model’s probability is above the best ask we set remains (Figure 4). Unless a number is explicitly about
buy Yes, if below the best bid we buy No, otherwise no trade. news it is the all-rows arm.
Each venue’s real taker fee is charged. Rows with a one-sided           Gates and quarantine. A calibration gate on model-window-
or crossed book, or a spread wider than 0.50, are never traded. bucket cells (Appendix R) and the memory-probe quarantine
Returns are per dollar staked.                                       (Appendix X) apply only to the convergence test of Appendix S.
   Direction. A model leans with the crowd on a row when Every other number, Table II included, uses all rows, flagged
its probability sits further toward the side the market already ones too.
favours than the market price does, and against the crowd
when it sits on the far side of the price from that side. A model 6 Results
exactly at the price, or any model on a row the market prices
at exactly 0.5, leans neither way, which is why the two shares 6.1 The market beats every model
do not sum to one. A model that says 0.60 when the market               Every one of the 80 points in Figure 2 lies below zero:
says 0.70 counts as leaning against the crowd, even though on Window B and Window C the market was more accurate
both favour Yes; the model is less confident, not contradicting. than every model in every depth bucket. The cells share rows
   News value. The value of news is the Brier score without across models, so the 80 describe the data rather than confirm
it minus the Brier score with it, so positive means the news it 80 times; the independent variation is across windows and
helped. A forecast moved toward the market when the with- buckets.
news answer is closer to the price; movements smaller than              All 40 Window C cells are clear of zero; on Window B 31
0.02 count as neither toward nor away.                               of 40 are, and the nine that are not form a pattern: the deepest
   Correlated errors. Raw error correlation overstates shared bucket for all eight models, plus GPT-5.5 in the thinnest. The
judgment when forecasts move little relative to outcomes, so market’s advantage is smallest in the deepest bucket, consistent
the primary measure correlates departures from the market with the depth pattern of Section 6.5.
price, p − q; because two forecasters that shrink toward the            The models do beat a naive forecaster. Measured as skill
same base rate agree on departures regardless, we fit each against a forecaster that always says the base rate, the market
model’s own shrinkage and correlate the residuals. The null scores +0.199, +0.207 and +0.232 on the three windows, and
is simulated forecasters carrying each model’s fitted shrinkage the roster average scores +0.121, +0.085 and +0.072. As a
but independent noise. Wrong together is the share of model counterfactual on the price, pulling the market toward the base
pairs on the same incorrect side of even money, compared rate along the roster’s average fitted line to it scores +0.158,

+0.168 and +0.194, still better than every model; that pull      6.2 Sorting, not calibration
alone reproduces 52, 32 and 24 per cent of the shortfall. The
slope below one, which we call shrinkage, need not mean the        Splitting those Brier scores with Equation (1) locates the
models hedge: a calibrated forecaster that knows less than the  gap. Figure 3 plots calibration error against resolution: the
market falls back toward the base rate in the same way, and on  models cluster near the market horizontally and far beneath it
Window B and Window C the recalibration fits of Section 6.2     vertically.
point away from hedging (on Window A, where their slopes           Their reliability runs from 0.0032 to 0.0102 on Window B
exceed one, toward it).                                         and from 0.0023 to 0.0106 on Window C, against 0.0017 and
                                                                0.0006 for the market. The models are worse here too, but the
   Whole-window gaps run from 0.0214 (GPT-5.5) to 0.0416 quantities are small on both sides, and reliability is a minor
(gpt-oss-120b) on Window B and from 0.0272 to 0.0431 on part of the shortfall, not its source.
Window C, every one clear of zero, as are all four on Window A     On the sorting axis the models are not close. Resolution runs
(Table III). The spread between models is smaller than the from 0.0167 to 0.0306 on Window B and from 0.0194 to 0.0302
distance from any of them to the market.                        on Window C, against 0.050 and 0.056 for the market, and the
   Scoring every non-ladder in-play row instead, moved-end- market-minus-model difference is clear of zero for all sixteen
date rows and extreme prices included, gives Brier edges of model-window pairs (+0.019 to +0.033 on Window B, +0.026
−0.0257 to −0.0455 on Window B and −0.0281 to −0.0425 to +0.036 on Window C). By isotonic regression, resolution
on Window C; ladder rows on their own are worse still on accounts for 87 to 99 per cent of each model’s Brier gap
Window B, −0.055 to −0.067, and similar on Window C, on Window A, 82 to 97 per cent on Window B and 79 to
−0.024 to −0.037. Every interval is below zero.                 95 per cent on Window C. The ten-bin decomposition agrees
                                                                at 79 to 94 per cent on Window B and 76 to 94 per cent
   Window A is the one window where the picture is not on Window C; the bin-free figure avoids the within-bin bias
uniform: the edge is negative in 15 of 20 cells and clear in 8. that equal-width bins introduce when the two sides’ answers
It is also the smallest window, the only one drawn without the cluster differently. The pattern holds within both halves of the
live-book rule and the only one whose news came from live sample but is weaker on non-sports rows, where the gap per
retrieval rather than a frozen archive. We report it throughout row is widest: there resolution carries 73 to 90 per cent of the
but rest no claim on it alone.                                  shortfall on Window B and 59 to 89 per cent on Window C,
   Part of the gap is information. News closes about a third of and a cross-fitted rescaling recovers up to 30 and 42 per cent
the sorting gap on Window A and about a sixth on Window B, (Appendix P).
changing resolution by −0.002 to +0.012 and raising it for         Recalibration is a second view of the same fact, not an
18 of the 20 model-window pairs. The effect is individually independent test, since reliability is roughly what rescaling can
significant only on Window A, where three of four models have recover (Figure 4). The Platt map recovers 2 to 16 per cent
intervals above zero; on Window B and Window C every per- of the gap on Window B and 6 to 18 per cent on Window C;
model interval includes zero, and one model on each (GLM-5.1, cross-fitted Platt recovers 1 to 16 per cent and 5 to 15 per
DeepSeek V3.2) goes slightly the other way. That Window A cent; a monotone step function reaches at best 19 and 20 per
is the one window with a significant effect needs a caveat: cent. Four fifths or more is beyond any monotone rescaling,
it is also the only window whose news was retrieved at run which cannot reorder forecasts, and it is the ordering that
time rather than from a frozen archive, the setting in which is wrong. On Window A the fitted maps have slopes above
post-cutoff material has been found leaking through [5]. The one and recover between −9 and +2 per cent. Redrawing the
gap never closes: with news in hand, every model still sorts calibration split to keep every event on one side does not raise
worse than the market. What these numbers bound is the value recovery (Appendix L).
of our news (at most three archived articles, on the minority      The Platt slopes (of the recalibration map, not of the fit to
of rows carrying any), not of information in general; a market the price) on Window B and Window C are all below one (0.28
watching lineups, injuries and closing lines has far more.      to 0.73 on Window B, 0.41 to 0.84 on Window C), meaning
                                                                the right correction is to pull each forecast in, toward the
   The gap is several times wider on non-sports rows, so the
                                                                map’s own centre. Yet Figure 1 shows the models answering
sports concentration does not produce it; the models capture
                                                                0.55 where the crowd says 0.85 and 85 per cent of such rows
a smaller share of what is available on non-sports than on
                                                                resolve Yes. Both are true, of different things: the models are
sports (Appendix P). The size of the deficit depends strongly
                                                                overconfident in their own noisy ordering (their spread is wider
on forecast horizon, with every model agreeing on the worst
                                                                than their ability to discriminate justifies) and underconfident
band within a window, but which end of the horizon hurts
                                                                relative to the market’s better ordering. That reliability comes
reverses between Window B and Window C (Appendix T).
                                                                out small is not evidence of good calibration: it is a squared
   GPT-5.5, one of the two most recently released models, has quantity set against a resolution gap several times larger, the
the highest resolution in the study and is still short of the worst-calibrated forecasts sit in the sparse tails, and ten bins
market with both intervals clear of zero; its same-day peer hide disagreement inside a bin. Splitting each bin by whether
DeepSeek V4 Pro does not match it (Appendix I).                 the market priced the row above or below it raises the measured

                                                     Window B (Polymarket)                                          Window C (Kalshi)
      Brier edge (market − model)
                                        0
                                    −0.02
                                    −0.04
                                    −0.06
                                    −0.08
                                    −0.1
                                            1 thin   2         3           4        5 deep        1 thin      2             3           4   5 deep
                                                          Depth bucket                                                 Depth bucket
                                                              GPT-5.2    gpt-oss-120b Kimi K2.5    DeepSeek V3.2
                                                              GPT-5.5     GLM-5.1     Kimi K2.6   DeepSeek V4 Pro

Fig. 2: The market’s Brier score minus each model’s, per depth bucket; points below zero mean the market was more accurate.
All 80 points lie below zero and 71 of 80 ranges exclude it; models share rows within a bucket, so the 80 cells are not
independent tests. Test split of the primary set, all rows; whole-window edges with intervals are in Table III.

value three- to fivefold (Appendix M).                             the price well below one (roster mean 0.57 on Window B;
   Figure 1 shows what this means in practice. A calibrated        individual slopes 0.45 to 0.65), and its fixed point sits near
model’s 0.55 is right on average, but the rows behind it can       the window’s base rate. The Yes side costs +0.192 Brier on
mix markets the crowd prices at 0.85 with markets it prices at     Window A, +0.082 on Window B and +0.075 on Window C
0.40. The model’s 0.55 is honest about the average and silent      more than the No side, the pooled interval above zero on each
about the difference, and it is the difference the Brier score     window (Figure 1).
pays for.                                                             News does not fix this. Scored directly, it is worth −0.001 to
                                                                   +0.017 in Brier (Appendix X). A toward/away split of the news
6.3 Losses sit where a model contradicts the crowd                 effect appears large, but a random-direction placebo reproduces
   If the models sort poorly, the damage should sit where a 99 per cent of it on Window B and 102 per cent on Window C,
model disagrees with the crowd. Table II splits every row by and overshoots it on Window A: because the price predicts the
direction. Rows leaning with the crowd cost little, at a Brier outcome, any move landing closer to it scores better whether
edge of +0.005 on Window A, −0.003 on Window B and or not it carried information.
−0.011 on Window C; rows leaning against sit far below, at
−0.038, −0.046 and −0.052, and carry 110, 96 and 91 per 6.4 Correlated errors
cent of the net accuracy deficit (over 100 on Window A because        The models do not fail independently. Simulated forecasters
there the with-the-crowd rows favour the models). That much that shrink as hard but share nothing else correlate at only
follows from shrinkage alone: the against category is 53, 60 0.23 to 0.28 in departures from the price; the real departure
and 66 per cent of rows, and 66.8, 69.0 and 60.4 per cent of it is correlations are 0.801 on Window A, 0.795 on Window B and
the model favouring the market’s outcome with less confidence. 0.775 on Window C (Figure 6 in Appendix O). Removing
The loss sits where the model favours the other outcome: those each model’s own shrinkage and correlating what is left gives
rows are 18, 18 and 26 per cent of all rows, score −0.084, 0.750, 0.734 and 0.708, against a simulated value near zero
−0.121 and −0.104 against the market, and carry about 80, (Figure 5).
78 and 72 per cent of the net deficit (Appendix J).                   That last comparison is weaker than it looks: the simulated
   In money the models systematically buy longshots [14]: forecasters are built with independent noise, so their residual
against-the-crowd trades buy at 0.28 to 0.31 and win 27 to 29 correlation is near zero by construction. The comparison worth
per cent of the time, returning −0.172 per dollar on Window A making is against explanations that do not require shared
and −0.124 on Window C. On Window B the money half is judgment. Every model saw the same question and the same
not conclusive: neither group’s interval excludes zero, though news, so agreement might reflect a common brief. Adding the
the accuracy half is clear on all three windows. Fees are about row’s observable features to the fit (sports flag, topic, horizon,
three quarters of the trading loss on Window B and two fifths price band, news indicator) barely moves it: 0.711, 0.726 and
on Window C; on Window A, where fees were close to nothing, 0.695, a fall of about five per cent at most. Adding a per-
the loss is mispricing (Appendix N).                               event intercept, which absorbs everything the markets of one
   Figure 1 shows where the disagreement lives. In the highest event share whether measured or not, gives 0.747, 0.662 and
price band the crowd says 0.846 on Window B and 0.843 on 0.694 on the 942, 475 and 511 rows that belong to events with
Window C and about 85 per cent of those markets do resolve more than one market. Those rows are not the full test split,
Yes; the models answer 0.490 to 0.637 and 0.546 to 0.670. so the comparison that matters is against themselves: price
Each model’s forecast fitted against the price has a slope on alone gives 0.785, 0.701 and 0.714 on the same rows, so the

                                                                                                                       Window B (Polymarket)                                                                                                       Window C (Kalshi)
     Resolution (sorting, higher is better)                               0.06



                                                                          0.04



                                                                          0.02



                                                                            0
                                                                                 0                                         0.004                                    0.008                                0.012 0                              0.004                             0.008                           0.012
                                                                                                   Calibration error (reliability, lower is better)                                                                             Calibration error (reliability, lower is better)
                                                                                                                                                                GPT-5.2                          gpt-oss-120b                Kimi K2.5
                                                                                                                                                             DeepSeek V3.2                         GPT-5.5                    GLM-5.1
                                                                                                                                                               Kimi K2.6                       DeepSeek V4 Pro               Market price

Fig. 3: The gap is sorting, not calibration. Each point is one forecaster’s calibration error (across, lower is better) against
its resolution (up, higher is better). Ten probability bins; the bin-free decomposition gives the same picture. Test split of the
primary set.
                          Share of the Brier gap that rescaling removes




                                                                                                                                Window B (Polymarket)                                                                                                 Window C (Kalshi)
                                                                           100%
                                                                                                                                                                                         gap fully closed                                                                                        gap fully closed
                                                                            75%

                                                                            50%

                                                                            25%

                                                                             0%


                                                                                          5   .2              20
                                                                                                                   b            2.5                .2            .5          .1              2.6             Pr
                                                                                                                                                                                                               o         5.2            20
                                                                                                                                                                                                                                           b       2.5           .2         5.5        .1          2.6         Pr
                                                                                                                                                                                                                                                                                                                  o
                                                                                       T-                  s-1               iK                  V3          T-
                                                                                                                                                                5         -5
                                                                                                                                                                                        iK                            T-             -1          iK            V3        T-          -5
                                                                                                                                                                                                                                                                                               iK
                                                                                     GP                                                      k          GP
                                                                                                                                                                         M                              V4         GP             ss                         k        GP
                                                                                                                                                                                                                                                                                   M                       V 4
                                                                                                   t-o
                                                                                                       s
                                                                                                                       K   im         S   ee                          GL          Ki
                                                                                                                                                                                    m
                                                                                                                                                                                                   ek                        t- o            Ki
                                                                                                                                                                                                                                               m
                                                                                                                                                                                                                                                        Se
                                                                                                                                                                                                                                                           e                    G L
                                                                                                                                                                                                                                                                                          Ki
                                                                                                                                                                                                                                                                                             m
                                                                                                                                                                                                                                                                                                        ek
                                                                                              gp                                  ep                                                            e                          gp                         ep                                              Se
                                                                                                                                De                                                         e pS                                                    De                                              ep
                                                                                                                                                                                        De                                                                                                     D e

                                                                                                                                                             Platt, fit on the calibration split, scored on the test split
                                                                                                                                                                            Platt, cross-fitted over all rows
                                                                                                                                                                          Isotonic, cross-fitted over all rows

Fig. 4: Rescaling cannot close the gap. Each point is the share of one model’s Brier shortfall removed by an after-the-fact
rescaling. Row sets differ by series: the single-split maps are fitted on the calibration split and scored on the test split, while
the two cross-fitted series score every row. This is the one analysis not reported on the test split alone; cross-fitting admits no
alternative. Window A is not shown: slopes above one, recovery between −9 and +2 per cent (single split) and between −14
and +14 per cent (cross-fitted).

TABLE II: Leaning with or against the crowd. Rows where the market sits at exactly 0.5, or the model exactly at the price,
have no direction and are in neither group, so shares do not sum to 100%; they still count in the net deficit quoted in the text,
which is why shares recomputed from this table alone differ slightly on Window A. Brier edge is the market’s score minus the
model’s. All models pooled, test split of the primary set; brackets are 95% event-resampling ranges. Return averages each
trade’s own return after fees, so it is not win share over price paid.
                                                                                      Window Model leans                                          Rows Share Brier edge                                              Return per $1                              Price paid Win share
                                                                                      A                          With                             2,236         45% +0.005 [−0.003, +0.012] −0.003 [−0.069, +0.053]                                                      .710              .707
                                                                                                                 Against                          2,627         53% −0.038 [−0.060, −0.017] −0.172 [−0.309, −0.017]                                                      .294              .267
                                                                                      B                          With                             4,536         38% −0.003 [−0.010, +0.004] +0.017 [−0.035, +0.069]                                                      .695              .716
                                                                                                                 Against                          7,051         60% −0.046 [−0.060, −0.033] −0.060 [−0.173, +0.064]                                                      .282              .288
                                                                                      C                          With                             5,322         31% −0.011 [−0.018, −0.004] −0.043 [−0.094, +0.001]                                                      .712              .700
                                                                                                                 Against                         11,356         66% −0.052 [−0.062, −0.042] −0.124 [−0.218, −0.034]                                                      .305              .287

event intercept removes about 0.04, 0.04 and 0.02. Neither slope on log depth is +0.0075 on Window B and +0.0072
the observable characteristics nor the event itself accounts for on Window C, both intervals above zero, and the thin-minus-
this residual agreement, though neither would capture a shock deep gap is −0.021 on Window B, its interval including zero,
specific to one market at the forecast moment.                      and −0.027 on Window C, clear of it. Holding price band or
    A remaining explanation is shared missing information: horizon fixed keeps the slope clear of zero on Window C but
the price carries facts no model was given, and forecasters not on Window B, and Window A shows no depth pattern in
missing the same facts miss the same way. On news-bearing either measure. Returns are far noisier than Brier scores, so
rows asked with and without the news, adding it lowers the two need not agree.
the residual correlation by 0.047, 0.055 and 0.036, clear of
zero on Window A and Window B, but not clearly through 7 Limitations
what the models share: on Window A each model’s own
spread widens while the shared part does not fall, and on              These are ordered by how much they could move a
Window B and Window C the shared part falls but not clearly         conclusion.
(Appendix H). News cannot carry line-ups or injuries, and              1. The memorisation check could not be validated.
the design cannot separate what remains from shared training        Protection      against a model recalling an outcome rests on the
or the shared prompt, which we did not vary (Section 7).            release-date      rule and the memory probe. A model released long
Forecasters given identical inputs would agree strongly even if     after  Window       A settled (GLM-5.3 Flash, 26 August 2026) was
each reasoned perfectly, so the result shows that the models        flagged    at  1.4   per cent on 500 Window A rows, less than the
are not independent opinions, not that they share judgment.         1.6 to   3.4   per   cent   for the eligible models on the same rows.
    A second measure counts how often two models land on            The    probe     is  therefore      a filter of unknown power, and the
the same incorrect side of even money. On rows the market           leakage    argument        rests  on   release dates alone (Appendix X).
itself got right, pairs miss together 4.3, 4.0 and 2.7 times the       2.  Short,      sports-heavy        windows. Sports make up 82, 73
independent rate, against a shrinkage null of 2.0 to 2.2, 1.8 to    and   81   per    cent   of  primary      rows, and our findings may not
1.9 and 1.4 to 1.5; nulls that also share each row’s features, or   transfer   to   slower     political    or  macroeconomic questions. The
the event, stay below the real ratio (Appendix G).                  gap   is larger     on   non-sports      rows  (Appendix P), so the sports
    Same-developer pairs sit at both ends of the range, the         concentration         is  not   what      produces  it; but the non-sports
tightest (Kimi K2.5 with Kimi K2.6, 0.910 on Window B) and          evidence     is   thin.
the loosest (GPT-5.5 with gpt-oss-120b, 0.626 on Window C);            3. One prompt, one sample, and what that means. Every
with only three developers fielding more than one model we          model     answered one prompt once, at temperature 0 where
draw no conclusion (Appendix O).                                    the host    accepted it. We did not vary the prompt wording, so
    That the models agree also decides what combining them          the  measured        agreement may overstate what would remain
can do. The arithmetic mean of all eight ties the best single       under    varied     prompts:     we can say the models move together
model on Window B (Brier 0.2077 against 0.2076, both on the         given   a common         question     but cannot separate shared judgment
rows every model forecast, which is why they differ slightly        from    shared     phrasing.     The     same-developer comparison does
from Table III) and is worse on Window C (0.2148 against            not  settle   it  either   way,   for   the  reasons Section 6.4 gives. Nor
0.2117); the best single model is the same whether picked on        can  we   say     how    much    of  each   model’s  noise is specific to the
the test rows or the calibration split. Learned weights help        one   wording      and    draw   it  got;  we  did not average over prompt
but not enough: non-negative least squares with an intercept,       variants   or    repeated    samples.
cross-fitted by event, reaches −0.0111, −0.0208 and −0.0261            4. Thinking budgets are not comparable. At the 1,000-
against the market on the same rows, an improvement of token cap sit 99 per cent of Kimi K2.5’s and Kimi K2.6’s rows,
0.0018, 0.0010 and 0.0012 on the best single model there, a 86 to 92 per cent of DeepSeek V3.2’s and 46 to 50 per cent of
small fraction of the width of that model’s own interval. Every DeepSeek V4 Pro’s (its median over the whole run, primary
interval still lies below zero. The extremizing factor [23, 24] is and non-primary rows together, sits at the cap in Table V),
1.15 on Window A, 0.75 on Window B and 0.85 on Window C: so we cannot say what they would do uncapped. The model-
on the two eight-model windows the data asks for the pooled versus-market comparison does not depend on cross-model
forecast to be pulled toward even money rather than away from comparability, but a capped model might do better uncapped.
it.                                                                    5. Hosts and numeric precision differ. Open-weight models
                                                                    are served at whatever precision the host offers, including int4
6.5 Depth: no effect in returns, some in accuracy                   for Kimi K2.5, and one host truncated DeepSeek V4 Pro’s
    If thin books hurt the models, losses should be largest where output at 3,000 tokens. A differently served copy might score
the book is thinnest. In returns they are not: the thin-minus-deep differently.
return gap is −0.018 on Window B and +0.004 on Window C,               6. Question text on Window B and Window C was
both intervals spanning zero by a wide margin, no individual captured after settlement. Exchanges can edit text after
model’s gap clears zero, and regressing return on log depth listing, so equality with what a trader saw is assumed, not
gives no trend clear of zero. In accuracy the pattern is different. verified. Window A’s text is verified, being captured live. Had
The models’ Brier deficit shrinks as the book deepens: its an exchange clarified a rule mid-life, our models would have

                                                                             Correlation between a pair of forecasters
                                     Every model shrinks                                                                                  Agreement                                                          Wrong together
                           1                                                                                              1                                                                         5




                                                                                                                                                                       Times the independent rate
Fitted forecast a + bq



                                                                                                                         0.8
                         0.75                                                                                                                                                                       4
                                                                                                                         0.6
                          0.5                                                                                                                                                                       3
                                                                                                                         0.4

                         0.25                                                                                            0.2                                                                        2

                                                                                                                          0                                                                         1
                           0
                                0   0.25        0.5         0.75         1                                                     r(p − q)           r(residual)                                           All rows       Market right
                                           Market price q

                                            Real models            Null: same shrinkage, independent noise                                            Null: same shrinkage, permuted residuals

Fig. 5: Shared shrinkage does not account for the agreement. Left: fitted p = a + bq for each model on Window B; every slope
is below one. Middle and right: simulated forecasters carrying each model’s fitted a, b and residual spread but independent
noise agree on departures at 0.26 to 0.28 on this window (0.23 to 0.28 across all three) and on residuals at essentially zero, by
construction; the real models reach r(p − q) = 0.795, residual r = 0.734 and a wrong-together ratio of 2.47. Real values carry
95% event-bootstrap intervals (1,000 resamples, shrinkage refitted inside each); simulated ranges are 2.5th–97.5th percentiles
over 400 draws. Test split, rows every model forecast.

seen the clarified version and the crowd would not, which rather than calibration: resolution accounts for 79 to 99 per
favours the models.                                                cent of it (bin-free), and refitting each model’s probability
   7. The news arm rests on few rows. Only 1,434, 563 and scale on held-out data leaves most of it standing, even on the
752 primary rows carry news, and the analyses run on the non-sports rows where calibration matters most. Part of the
test-split share of those.                                         gap is information, but news never closes it and the effect
   8. The price is not a certified probability, and the is individually significant on only one window. The models
midpoint is not executable. The accuracy comparison is err together beyond what their fitted lines to the price or a
against the midpoint of the best bid and ask, a standard row’s observable features explain; supplying news lowers that
summary but not a price anyone can trade at; the trading agreement only slightly. In accuracy, though not in returns,
simulation fills at the quoted bid and ask with fees charged, the models’ deficit shrinks as books deepen, clearly on one
and the two should not be read as the same exercise. The price window and less robustly on another.
bounds the mean belief only within an interval, wide except           Because it is a resolution gap, better calibration will help
near even money [25], though in practice prices are usually little outside non-sports rows; the models would have to
close to mean beliefs [26]. Our claims are about the price as discriminate better, not report better. And because the errors
a forecast; a reader who wants “collective human belief beats are shared, no combination of the models reached the market:
the models” needs the extra assumption.                            equal-weight averaging ties or trails the best single model, the
   9. The prompt is price-blind. Our results say nothing about extremizing factor fitted on held-out data is below one on both
how a model would trade with the price in view.                    eight-model windows, and cross-fitted learned weights gain
   10. Trading is simulated from a snapshot. There is no at most about 0.002 in Brier over the best single model, still
queue position, price impact, partial fill or later opportunity to clearly short of the price. At these thinking budgets GPT-5.5
trade, so returns are an optimistic bound. This matters most sorts best, yet clearly trails the market and errs with the rest.
for the against-the-crowd rows where the losses are largest.          We are cautious about markets that admit AI traders: our
   11. Window C cannot be fully reproduced from the models never saw a price, so we cannot say how they would
release. Kalshi’s terms do not permit redistributing market behave inside one. The correlated-error result establishes a
data, so Window C ships as identifiers and model outputs only. precondition for that concern, not the concern itself: under
   12. No non-LLM sports baseline. We have not run a simple this protocol the signals these models produce are common to
non-LLM baseline on the sports rows, which would bound how them, whether from shared ignorance or shared judgment, so
much of the market’s advantage needs no language model.            a market drawing on many of them may be drawing on fewer
                                                                   independent opinions than the count suggests [22].
8 Conclusion
  On two venues, over three short windows of mostly sports
markets, with live books required on two of them, models
that never saw a price, and a roster restricted to versions
published before the outcomes they forecast, the market was
more accurate than every model we scored. The gap is sorting

References                                                         [14] E. Snowberg and J. Wolfers, “Explaining the favorite–
 [1] J. Wolfers and E. Zitzewitz, “Prediction markets,” Journal         longshot bias: Is it risk-love or misperceptions?” Journal
     of Economic Perspectives, vol. 18, no. 2, pp. 107–126,             of Political Economy, vol. 118, no. 4, pp. 723–746, 2010.
     2004.                                                         [15] G. W. Brier, “Verification of forecasts expressed in terms
 [2] P. Schoenegger, I. Tuminauskaite, P. S. Park, R. V. S.             of probability,” Monthly Weather Review, vol. 78, no. 1,
     Bastos, and P. E. Tetlock, “Wisdom of the silicon crowd:           pp. 1–3, 1950.
     LLM ensemble prediction capabilities rival human crowd        [16] A. H. Murphy, “A new vector partition of the probability
     accuracy,” Science Advances, vol. 10, no. 45, p. eadp1528,         score,” Journal of Applied Meteorology, vol. 12, no. 4,
     2024.                                                              pp. 595–600, 1973.
                                                                   [17] D. B. Stephenson, C. A. S. Coelho, and I. T. Jolliffe,
 [3] J. Lu, “Evaluating LLMs on real-world forecasting against
                                                                        “Two extra components in the Brier score decomposition,”
     expert forecasters,” arXiv:2507.04562, 2025.
                                                                        Weather and Forecasting, vol. 23, no. 4, pp. 752–757,
 [4] S. Henry, J. Ross, A. Marzoev, E. So, and A. Lo, “Beyond
                                                                        2008.
     accuracy: Can LLM forecasters profit on prediction mar-
                                                                   [18] T. Dimitriadis, T. Gneiting, and A. I. Jordan, “Stable reli-
     kets?” in ICML 2026 Workshop Forecast, 2026, spotlight.
                                                                        ability diagrams for probabilistic classifiers,” Proceedings
     https://openreview.net/forum?id=TSA5kRUKZv.
                                                                        of the National Academy of Sciences, vol. 118, no. 8, p.
 [5] A. El Lahib, Y.-J. Xia, Z. Li, Y. Wang, and X. Pi, “Tem-
                                                                        e2016191118, 2021.
     poral leakage in search-engine date-filtered web retrieval:
                                                                   [19] J. C. Platt, “Probabilistic outputs for support vector
     A retrospective forecasting case study,” arXiv:2602.00758,
                                                                        machines and comparisons to regularized likelihood
     2026.
                                                                        methods,” in Advances in Large Margin Classifiers, A. J.
 [6] A. Zou et al., “Forecasting future world events with neural
                                                                        Smola, P. L. Bartlett, B. Schölkopf, and D. Schuurmans,
     networks,” in Advances in Neural Information Processing
                                                                        Eds. MIT Press, 1999, pp. 61–74.
     Systems 35 (NeurIPS), Datasets and Benchmarks Track,
                                                                   [20] E. Kim, A. Garg, K. Peng, and N. Garg, “Correlated errors
     2022, arXiv:2206.15474.
                                                                        in large language models,” in Proceedings of the 42nd
 [7] E. Karger et al., “ForecastBench: A dynamic benchmark
                                                                        International Conference on Machine Learning (ICML),
     of AI forecasting capabilities,” in Proceedings of the 13th
                                                                        2025, arXiv:2506.07962.
     International Conference on Learning Representations
                                                                   [21] T. Spiro, “The oracle’s fingerprint: Correlated AI fore-
     (ICLR), 2025, arXiv:2409.19839.
                                                                        casting errors and the limits of bias transmission,”
 [8] D. Halawi, F. Zhang, C. Yueh-Han, and J. Steinhardt,
                                                                        arXiv:2605.00844, 2026.
     “Approaching human-level forecasting with language
                                                                   [22] J. Kleinberg and M. Raghavan, “Algorithmic monoculture
     models,” in Advances in Neural Information Processing
                                                                        and social welfare,” Proceedings of the National Academy
     Systems 37 (NeurIPS), 2024, arXiv:2402.18563.
                                                                        of Sciences, vol. 118, no. 22, p. e2018340118, 2021.
 [9] J. Zhang, G. Liu, O. Johansson, H. Yitayew, K. Ohly, and
                                                                   [23] V. A. Satopää, R. Pemantle, and L. H. Ungar, “Modeling
     G. Li, “Prediction arena: Benchmarking AI models on
                                                                        probability forecasts via information diversity,” Journal
     real-world prediction markets,” arXiv:2604.07355, 2026.
                                                                        of the American Statistical Association, vol. 111, no. 516,
[10] A. Gu, N. Kagan, A. Sun, J. Wu, and H. Xu, “When do
                                                                        pp. 1623–1633, 2016.
     prophets profit in prediction markets?” arXiv:2607.06166,
                                                                   [24] J. Baron, B. A. Mellers, P. E. Tetlock, E. Stone, and
     2026.
                                                                        L. H. Ungar, “Two reasons to make aggregated probability
[11] P. Cheng, J. Liu, and Y. Long, “PolyBench: Benchmarking
                                                                        forecasts more extreme,” Decision Analysis, vol. 11, no. 2,
     LLM forecasting and trading capabilities on live predic-
                                                                        pp. 133–145, 2014.
     tion market data,” arXiv:2604.14199, 2026.
                                                                   [25] C. F. Manski, “Interpreting the predictions of prediction
[12] Q. Yang, S. Mahns, S. Li, A. Gu, J. Wu, and H. Xu,
                                                                        markets,” Economics Letters, vol. 91, no. 3, pp. 425–429,
     “LLM-as-a-prophet: Understanding predictive intelligence
                                                                        2006.
     with Prophet Arena,” arXiv:2510.17638, 2025.
                                                                   [26] J. Wolfers and E. Zitzewitz, “Interpreting prediction
[13] X. Ye, J. Dineen, E. Zhu, S. Lu, K. Song, and B. Zhou,
                                                                        market prices as probabilities,” Federal Reserve Bank
     “Hindcast: Replaying prediction markets to evaluate LLM
                                                                        of San Francisco, Working Paper 2006-11, 2006, also
     forecasters,” arXiv:2607.14051, 2026.
                                                                        NBER Working Paper 12200.

Appendix A                                                                   where zero means no better than answering the base rate every time
Absolute scores                                                              and one means perfect.
   The main text reports differences, because the level of a Brier score     Appendix F
is set by how hard a window’s questions happened to be. Table III
gives the levels themselves, so readers need not reconstruct them.           Correlated-error method
Uncertainty (the score of a forecaster who answers the window’s base            For model m we fit
rate on every row) is a property of the outcomes, so it is the same                                (m)                       (m)
for everyone in a window and appears in the heading. Skill is the                                 pi     = am + bm qi + εi                         (3)
share of that forecaster’s error removed.                                    by least squares on the probability scale. We call a slope bm < 1
   The constant forecasters are included to make the scale legible,          shrinkage: the model moves less than the price does, whether because
not because they are contenders. Answering Yes on every row scores           it hedges or because it knows less, and its forecasts sit toward the
worse than the base rate by a factor of two or more, and answering           fixed point am /(1 − bm ). The quantity we report is the mean pairwise
0.5 on every row scores worse than the base rate on all three windows.       correlation of the fitted residuals,
Beating them is not evidence of judgment; the informative comparisons                            (︄ )︄−1
are with the market and the shrunk market.                                                          M        ∑︂         (︂         ′
                                                                                                                                     )︂
   The shrunk market is a linear, and so monotone, compression of the                      ρ̄ =                     corr ε(m) , ε(m ) ,         (4)
price. Applied to the price it is pure calibration loss, yet it reproduces                           2            ′
                                                                                                            m<m
24 to 52 per cent of the models’ shortfall while calibration explains
                                                                             which is agreement that each model’s own fitted shrinkage cannot
much less of it. The two fit together: a calibrated forecaster that
                                                                             explain.
knows less than the market also varies less than the price, and in that
                                                                                Two simulated controls appear in Figure 5. Both build forecasters
forecaster the compression is lost resolution, not miscalibration.
                                                                             carrying each model’s fitted am and bm ; they differ in where the
                                                                             noise comes from. The first draws it from a Gaussian at the model’s
Appendix B                                                                   own fitted residual spread. The second discards the distributional
Which file produces which result                                             assumption and resamples each model’s observed residuals without
   Every number in this paper comes from a released file. Table IV           replacement within a price band, so the simulated noise has the
maps each float and each named analysis to the script or results file        real shape and the real spread and only its pairing across models is
that produces it. Scripts (a name with no extension, or .py) and             destroyed. The two agree closely, which is why the text quotes them as
models.json are in the code repository, each exploratory script              a range. Neither is a demanding test: independent noise is uncorrelated
with its saved output; result tables (.csv) and the other .json              by construction, so these controls show only that shrinkage alone
inputs are in the main dataset. Window C numbers also need the               cannot manufacture the agreement, not that nothing else could.
Kalshi market data, which the dataset card explains how to obtain               The stronger control replaces bm qi with a fitted surface that includes
and build_db.py merges.                                                      the row’s observable characteristics (a sports indicator, topic tags,
                                                                             horizon in log days and as band indicators, a news indicator and
Appendix C                                                                   price-band indicators) and, on rows belonging to events with more
                                                                             than one market, a separate intercept per event. Section 6.4 reports ρ̄
Fee formulas                                                                 under each fit.
   On Polymarket the taker fee is a topic-dependent rate times p(1 −            The raw error correlation, corr(p − y), is 0.9625 on Window B and
p): sports 0.05 from July 2026, crypto 0.07, politics and tech 0.04,         0.9599 on Window C on the test split. We report it because earlier
geopolitics free. On Kalshi the fee is 0.07 times a per-market multiplier    work uses it [21], but it should not be compared with ρ̄: a raw error
times P (1 − P ), rounded up to the next cent per order.                     correlation rises whenever forecasts move little relative to outcomes.

Appendix D                                                                   Appendix G
News attachment rules                                                        Wrong together: per-window detail
   An article may attach to a row only if its crawl time is strictly            A pair lands on the same incorrect side of even money 26.4 per
before the forecast moment and no more than fourteen days before it;         cent of the time on Window B against 10.7 per cent expected under
it must match the market by name phrase and clear a reranker score           independence, a ratio of 2.47, and 26.9 against 13.3 on Window C, a
of 0.3; at most the three best-scoring articles attach. Two dateline         ratio of 2.03. On news-bearing rows the ratios are 2.33 and 2.56 (431
rules then apply. The benchmark drops any row whose news carries             and 594 rows), read against a shrinkage null of 1.67 and 1.78 on those
a dateline two or more days after the news’s own capture time. At            same rows; restricted further to the news-bearing rows the market got
call time the harness separately blocks any row whose news carries           right, they are 3.11 on Window B and 4.10 on Window C against nulls
a dateline two or more days after the forecast moment, unless that           of 1.4 to 1.8. Simulated forecasters sharing only shrinkage already
date was hand-labelled as a scheduled future event rather than a             miss together about 1.9 times as often as independence on all rows
publication date: 22 rows in all (17 on Window A, 3 on Window B,             of Window A and Window B and about 1.5 times on Window C, so
2 on Window C, at most 0.6 per cent of a window’s in-play rows),             the margin is narrower than a comparison against independence alone
labelled from the article text alone, without access to prices, outcomes     would suggest. Between 58 and 74 per cent of shared mistakes fall
or model forecasts. One day is allowed in both because capture times         where the market was also wrong, leaving a quarter to two fifths that
are UTC and sites print local dates.                                         are the models’ own.
                                                                                Richer nulls do not close the gap. On rows the market got right,
Appendix E                                                                   simulated forecasters that share each model’s fit to the price and the
Skill score                                                                  row’s observable features miss together 2.3 times the independent rate
                                                                             on Window A, 1.9 to 2.0 on Window B and 1.5 on Window C, against
   The skill score against a forecaster who answers the window’s base        real ratios of 4.3, 4.0 and 2.7. Adding a separate intercept per event,
rate ȳ on every question is                                                 on the rows of events with more than one market, raises the null to
                                        BS(p)                                3.5 to 3.6, 2.9 and 2.2 to 2.3, against real ratios on those rows of 5.9,
                         S(p) = 1 −            ,                      (2)    4.3 and 3.2. Each null as a share of the real ratio on its own rows
                                        BS(ȳ)

TABLE III: Absolute scores on the test split of the primary set. Brier and reliability are lower-is-better; resolution and skill are higher-is-better. Constant
forecasters have no resolution by construction and their reliability is not comparable with a varying forecaster’s, so those cells are left blank. Reliability minus
resolution plus uncertainty differs from Brier by up to 0.002, the within-bin term that ten bins leave out [17]. The market rows average the market’s score
over every model’s rows stacked together, so they differ in the fourth decimal from the market score behind any one model’s Brier edge, which is computed
row by row on that model’s own rows. The Brier edge (market minus model, on each model’s own rows) and the market-minus-model resolution carry 95%
event-resampling ranges.

              Forecaster              Rows       Brier   Brier edge                         REL       RES     Market minus model RES           Skill
              Window A (uncertainty 0.2317, Yes base rate 0.365)
              GPT-5.2             1,248 0.2007 −0.0153 [−0.0265, −0.0051]                0.0051    0.0352     +0.013 [+0.003, +0.024]        +0.134
              gpt-oss-120b        1,248 0.2159 −0.0305 [−0.0449, −0.0162]                0.0074    0.0214     +0.027 [+0.015, +0.040]        +0.068
              Kimi K2.5           1,237 0.1990 −0.0129 [−0.0264, −0.0013]                0.0033    0.0352     +0.013 [+0.002, +0.024]        +0.142
              DeepSeek V3.2       1,248 0.1997 −0.0143 [−0.0262, −0.0030]                0.0023    0.0338     +0.015 [+0.003, +0.028]        +0.138
              the market                 —     0.1855    —                               0.0015    0.0486     —                             +0.199
              Market, shrunk             —     0.1951    —                                   —         —      —                             +0.158
              Base rate every row        —     0.2317    —                                   —     0.0000     —                             +0.000
              0.5 every row              —     0.2500    —                                   —     0.0000     —                             −0.079
              Yes every row              —     0.6352    —                                   —     0.0000     —                             −1.741
              No every row               —     0.3648    —                                   —     0.0000     —                             −0.574
              Window B (uncertainty 0.2352, Yes base rate 0.378)
              GPT-5.2             1,480 0.2120 −0.0255 [−0.0344, −0.0169]                0.0044    0.0268     +0.023 [+0.015, +0.030]        +0.099
              gpt-oss-120b        1,480 0.2281 −0.0416 [−0.0517, −0.0310]                0.0102    0.0167     +0.033 [+0.024, +0.041]        +0.030
              Kimi K2.5           1,477 0.2158 −0.0294 [−0.0389, −0.0205]                0.0045    0.0229     +0.027 [+0.018, +0.035]        +0.082
              DeepSeek V3.2       1,480 0.2138 −0.0272 [−0.0361, −0.0182]                0.0032    0.0249     +0.025 [+0.017, +0.032]        +0.091
              GPT-5.5             1,480 0.2080 −0.0214 [−0.0301, −0.0128]                0.0036    0.0306     +0.019 [+0.011, +0.027]        +0.116
              GLM-5.1             1,480 0.2149 −0.0284 [−0.0379, −0.0189]                0.0052    0.0253     +0.024 [+0.016, +0.033]        +0.086
              Kimi K2.6           1,479 0.2126 −0.0264 [−0.0351, −0.0180]                0.0042    0.0262     +0.023 [+0.016, +0.031]        +0.096
              DeepSeek V4 Pro     1,475 0.2160 −0.0298 [−0.0401, −0.0200]                0.0071    0.0259     +0.024 [+0.016, +0.032]        +0.082
              the market                 —     0.1864    —                               0.0017    0.0500     —                             +0.207
              Market, shrunk             —     0.1956    —                                   —         —      —                             +0.168
              Base rate every row        —     0.2352    —                                   —     0.0000     —                             +0.000
              0.5 every row              —     0.2500    —                                   —     0.0000     —                             −0.063
              Yes every row              —     0.6217    —                                   —     0.0000     —                             −1.643
              No every row               —     0.3783    —                                   —     0.0000     —                             −0.608
              Window C (uncertainty 0.2402, Yes base rate 0.401)
              GPT-5.2             2,137 0.2218 −0.0372 [−0.0447, −0.0293]                0.0063    0.0237     +0.032 [+0.025, +0.038]        +0.077
              gpt-oss-120b        2,137 0.2278 −0.0431 [−0.0515, −0.0347]                0.0073    0.0194     +0.036 [+0.029, +0.043]        +0.052
              Kimi K2.5           2,134 0.2205 −0.0361 [−0.0441, −0.0285]                0.0046    0.0244     +0.031 [+0.024, +0.039]        +0.082
              DeepSeek V3.2       2,137 0.2248 −0.0402 [−0.0480, −0.0325]                0.0055    0.0206     +0.035 [+0.028, +0.041]        +0.064
              GPT-5.5             2,136 0.2117 −0.0272 [−0.0341, −0.0200]                0.0023    0.0302     +0.026 [+0.019, +0.032]        +0.119
              GLM-5.1             2,137 0.2255 −0.0409 [−0.0489, −0.0330]                0.0066    0.0222     +0.034 [+0.027, +0.039]        +0.061
              Kimi K2.6           2,136 0.2245 −0.0397 [−0.0477, −0.0320]                0.0058    0.0216     +0.034 [+0.027, +0.041]        +0.066
              DeepSeek V4 Pro     2,130 0.2264 −0.0418 [−0.0506, −0.0334]                0.0106    0.0244     +0.031 [+0.024, +0.038]        +0.058
              the market                 —     0.1846    —                               0.0006    0.0558     —                             +0.232
              Market, shrunk             —     0.1936    —                                   —         —      —                             +0.194
              Base rate every row        —     0.2402    —                                   —     0.0000     —                             +0.000
              0.5 every row              —     0.2500    —                                   —     0.0000     —                             −0.041
              Yes every row              —     0.5990    —                                   —     0.0000     —                             −1.494
              No every row               —     0.4010    —                                   —     0.0000     —                             −0.669


is 55, 47 to 48 and 58 per cent for features (all market-right rows)               The wrong-together ratio on rows the market got right shows no
and 60 to 61, 67 and 69 to 70 per cent with the event (multi-market                clear change: +0.14, −0.26 and +0.20, every interval spanning zero.
rows), so the event appears to absorb part of the excess, though the               News therefore removes a slice of the agreement in departures from
two shares rest on different rows. The real ratio still lies above every           the price and none detectable in shared wrong calls. The test bounds
simulated range.                                                                   only the information our news carried.
                                                                                      A correlation can fall because the models share less or because
Appendix H                                                                         each becomes noisier. Splitting the change settles which (same rows,
Agreement with and without news                                                    same resampling). On Window A the residual standard deviation
                                                                                   rises from 0.154 to 0.168 with news, clear of zero, while the mean
    Every news-bearing row was asked twice, with the news and with                 pairwise covariance rises slightly: holding the spreads at their no-
it removed, so the models’ agreement can be measured on the same                   news values, the with-news correlation would be 0.90, not 0.76. The
rows under both. The residual correlation after each model’s fitted                fall on Window A is therefore model-specific noise added by the
line is 0.756 with news against 0.803 without on Window A, 0.707                   news, on the one window whose news was retrieved at run time. On
against 0.763 on Window B and 0.711 against 0.747 on Window C;                     Window B and Window C the spreads barely move (−0.002) and the
the falls of 0.047, 0.055 and 0.036 exclude zero on Window A and                   covariance falls, by 0.0026 and 0.0020, which alone would lower the
Window B and reach it on Window C (event-resampled, both passes                    correlation by 0.07 and 0.06; neither covariance change clears zero.
resampled together, on the 1,141, 431 and 593 rows every model                     The shared-missing-information reading is therefore suggestive on the
answered in both passes; on one Window C row a model has no                        two live-book windows and unsupported on Window A.
answer without the news, hence 593 here against 594 in Appendix G).

                                                    TABLE IV: Where each result comes from.

 Result                                              Produced by
 Table I                                           benchmark-primary-set-counts, depth_cuts.json, reporting_line.csv,
                                                   expB_main.csv
 Table II                                          direction-and-money-against-crowd-carries-the-loss,           direction-and-
                                                   money-against-means-buying-the-longshot
 Table III                                         baselines-absolute-and-horizon,         calibration-shape-resolution-gap,
                                                   baselines-whole-window-edge
 Table V                                           models.json, reporting_line.csv
 Figure 1 and the Yes-side cost (Section 6.3)      news-effect-high-price-gap, calibration-shape-yes-no-asymmetry (test-
                                                   split output)
 Figure 2                                          expA_buckets.csv
 Figure 3                                          calibration-shape-resolution-gap
 Figure 4                                          recalibration-crossfit-and-isotonic
 Figure 5                                          correlated-errors-shrinkage-null
 Figure 6                                          correlated-errors-pair-ranking, expC_overall.csv
 Shared inputs control (Section 6.4)               correlated-errors-covariate-adjusted
 Agreement with and without news (Appendix H)      correlated-errors-with-and-without-news,             correlated-errors-news-
                                                   covariance-or-variance
 Depth in accuracy terms (Section 6.5)             expA_gap_trend.csv, expA_pooled_verdicts.csv
 Learned combination (Section 6.4)                 ensembles-learned-stacking, ensembles-and-extremizing
 Bin-free decomposition (Section 6.2)              decomposition-binning-bias
 Failure imputation and re-ask rate (Section 4)    failures-imputation-sensitivity, probe-news-value-and-reask-rate
 Forecast horizon (Appendix T)                     baselines-absolute-and-horizon
 Fee and stake sensitivity (Appendix N)            fees-stake-sensitivity
 News placebo (Section 6.3)                        news-toward-away-placebo
 Memory probe and value of news (Appendix X, quarantine_<run>_summary.json,                   window_c_quarantine_counts.csv,
 Section 6.3)                                      first_runs_report.py, probe-news-value-and-reask-rate
 Skill scores and shrunk market (Section 6.1)      baselines-absolute-and-horizon
 Non-ladder in-play rows and ladders (Section 6.1) secondary_full_set.csv, secondary_ladders.csv
 Wrong together (Appendix G)                       correlated-errors-shrinkage-null, correlated-errors-shrinkage-null-
                                                   news-rows, correlated-errors-covariate-adjusted, expC_overall.csv
 Newest model (Appendix I)                         pair_gpt-5.2_vs_gpt-5.5_paired.csv, calibration-shape-model-spread,
                                                   decomposition-binning-bias
 Same side or opposite (Appendix J)                direction-same-side-share, direction-and-money-against-means-buying-
                                                   the-longshot
 Events and clusters (Appendix K)                  event-definition-and-cluster-counts
 Split leakage (Appendix L)                        split-leakage-event-grouped
 Small reliability term (Appendix M)               decomposition-why-reliability-is-small
 Pairwise correlations (Appendix O)                correlated-errors-pair-ranking
 Non-sports gap (Appendix P)                       topic-and-sports-brier-gap (test-split output), topic-and-sports-divergence,
                                                   calibration-shape-sports-split
 Thinking length (Appendix Q)                      thinking-and-length-more-thinking-more-disagreement,           thinking-and-
                                                   length-budget-cap-harmless
 Calibration gate (Appendix R)                     calibration_gate.json, gate_used.json, expB_main.csv
 Convergence (Appendix S)                          expB_main.csv, convergence-toward-outcome, convergence-settled-in-
                                                   window, convergence-baseline-choice, convergence-open-market-move
 Exploratory scripts (Appendix U)                  every script in analysis/exploratory/, each with its saved output in analy-
                                                   sis/exploratory/outputs/
 Prompt (Appendix W)                               prompt.py


Appendix I                                                                the other outcome the Brier edge is −0.084 on Window A, −0.121 on
The two newest models                                                     Window B and −0.104 on Window C, against −0.016, −0.013 and
                                                                          −0.019 on the same-side rows: five to ten times worse. The direction
   GPT-5.5 has the highest resolution in the study, 0.0306 on             split therefore tracks something real, even though the majority of the
Window B and 0.0302 on Window C, and is still short of the market         category is a difference of confidence. In money the contrast is the
by +0.019 and +0.026 with both intervals clear of zero. Against           same shape: trades placed against the crowd buy at 0.28 to 0.31 and
GPT-5.2 it is better on Kalshi by 0.0099 (interval excluding zero) and    win 27 to 29 per cent of the time, while trades placed with the crowd
not clearly better on Polymarket. DeepSeek V4 Pro shares the same         pay 0.70 to 0.71 and win 70 to 72 per cent. These averages look
release date yet on Window C has a resolution gap to the market of        close to fair, but returns average each trade’s own payoff, and on
+0.0314 against GPT-5.5’s +0.0257, so recency does not separate           Window A, where fees were near zero, against-the-crowd trades still
models released on the same day. DeepSeek V4 Pro is a capped model        lost 17 cents per dollar.
whose host truncated some outputs, so one pair is thin evidence either       In the lowest price band the models answer 0.20 to 0.25 against the
way.                                                                      crowd’s 0.13 to 0.15. Each model’s fixed point sits near the window’s
                                                                          base rate: 0.26 to 0.34 on Window A (base rate 0.37), 0.32 to 0.38
Appendix J                                                                on Window B (0.38) and 0.38 to 0.44 on Window C (0.40).
Leaning against the crowd: where the loss sits
   Most rows that lean against the crowd are same-side-less-confident
rather than outright contradiction, but the accuracy loss is not spread
evenly across the two. On the rows where the model genuinely favours

Appendix K                                                                 0.7 range about as often as the models do, with reliability three to
What an event is, and how many clusters                                    nine times smaller, so the range alone explains nothing.
   Every interval in this paper resamples events rather than rows. An      Appendix N
event is the venue’s own grouping of markets about one happening (a
Polymarket event id, a Kalshi event ticker), so one event may carry        Fee and stake sensitivity
nineteen markets on which songs are played at a single halftime show,        The same trades with no fee at all return −0.008 on Window B
or twelve on what one official says at one press conference. Markets      against −0.033 with fees, and −0.059 on Window C against −0.099:
inside an event move together, so treating them as independent draws      before costs the Window B trades are roughly break-even. On
would give intervals that are too narrow.                                 Window A fees were about 0.02 per cent of outlay, so the return of
   On the test split the bootstrap draws from 626 events on Window A,     −0.102 is the same with or without them. Raising the stake from $1
1,196 on Window B and 1,823 on Window C, holding 1,248, 1,480             to $1,000 moves the Kalshi return by 0.4 percentage points, so the
and 2,137 market-moments. Markets per event in the test split run         result is not an artefact of small orders.
from one to thirteen. How much the clustering matters depends on
the window: 46.6 per cent of Window A events carry a single market,        Appendix O
against 83.5 per cent on Window B and 89.1 per cent on Window C.
On the two larger windows the event bootstrap is therefore close           Pairwise departure correlations
to a row bootstrap, and the protection it offers is real but small; on       Among the five same-developer pairs, two are the tightest in the
Window A it does substantial work.                                        roster: Kimi K2.5 with Kimi K2.6 at 0.910 on Window B and 0.891
                                                                          on Window C, and GPT-5.2 with GPT-5.5 at 0.872 on Window B,
Appendix L                                                                which is what a same-developer story predicts. The two DeepSeek
                                                                          models are no closer than unrelated pairs, sitting 0.061 and 0.026
Does the calibration split leak across events?                            below the roster reference; gpt-oss-120b’s pairs sit 0.088, 0.099 and
    The calibration and test split was drawn per market rather than       0.090 below it and are six of the seven loosest on Window B. On
per event, so two markets from one event can land on opposite sides.      two windows of three the loosest pair is itself same-developer: GPT-
Since the recalibration control fits a map on one side and scores it      5.2 with gpt-oss-120b at 0.722 on Window A and GPT-5.5 with
on the other, a map might be fitted on rows closely related to those      gpt-oss-120b at 0.626 on Window C.
it is scored on. The exposure is real: straddling events hold 31.3 per
cent of Window A test rows, 15.7 per cent of Window B and 10.2 Appendix P
per cent of Window C.
    We therefore redrew the split, same cells and same size, keeping
                                                                           The non-sports gap
every event whole, and refitted the control. Recovery does not rise           Sports dominate all three windows, so it matters that the model-
materially. On Window B it runs from −0.5 to 17.1 per cent against to-market gap is not a sports artefact. It is not: on the non-sports
1.7 to 16.1 per cent under the main split; on Window C every model minority the gap is several times larger. Pooling the roster, the Brier
recovers less, the range falling from 5.7 to 17.9 per cent down to edge on sports rows is −0.0061, −0.0131 and −0.0266 on Window A,
0.6 to 9.9 per cent. Scoring the main-split map on non-straddling Window B and Window C, against −0.0739, −0.0727 and −0.0873
rows alone moves nothing systematically. The cross-fitted Platt and on non-sports rows. The sports-minus-non-sports difference is +0.068,
isotonic figures, which set the paper’s ceiling of about a fifth, are +0.060 and +0.061, with every interval clear of zero, and each
unaffected either way because those folds are built by event. The model’s own difference clears zero on every window. Per model the
conclusion that no monotone rescaling closes the gap is unchanged, ratio of the two gaps runs from 2.4 to 6.7 on Window B and Window C.
and on Window C it is stronger.                                            On Window A the ratios are 4.9, 11.7 and 34.0 and one is undefined,
                                                                           because the sports gap there is so near zero (Kimi K2.5’s is slightly
Appendix M                                                                 positive) that the ratio stops being meaningful; the difference, not the
                                                                           ratio, is the stable quantity on Window A. The practical reading is
Why the reliability term is small                                          that the sports concentration described in Section 7 makes the models
    Reliability being small does not mean the models are well calibrated, look better than they are, not worse.
and three separate things keep it small. First, it is a squared quantity:     Sorting and calibration hold up within each half. Run separately on
a per-model reliability of 0.0023 to 0.0106 is a root-mean-square miss the test split’s sports and non-sports rows, the bin-free decomposition
of roughly 0.05 to 0.10 in probability, set against a market-minus- puts 85 to 109 per cent of the shortfall on resolution for sports rows on
model resolution gap of 0.019 to 0.036. Second, the badly calibrated Window B and 87 to 96 per cent on Window C (above 100 where the
forecasts sit in the thin tails. About three in ten forecasts fall outside model is better calibrated than the market), and cross-fitted rescaling
0.2 to 0.7, and those carry 68 per cent of the total reliability on recovers at most 18 and 11 per cent. On non-sports rows resolution
Window A, 95 per cent on Window B and 78 per cent on Window C, still carries most of it, 73 to 90 per cent on Window B and 59 to 89
while the crowded middle bins miss by only 0.012 to 0.039. Third, per cent on Window C, but rescaling recovers more: up to 30 and 42
ten equal-width bins hide disagreement inside a bin. Splitting each per cent, largest for DeepSeek V4 Pro and, on Window C, GLM-5.1,
bin by whether the market priced the row above or below the bin’s the worst-calibrated models on those rows. On Window A the sports
mean forecast multiplies the pooled reliability by three to five, from gap is so small (−0.001 to +0.018) that the shares are unstable; on
0.0027 to 0.0128 on Window A, 0.0043 to 0.0130 on Window B its non-sports rows resolution carries 86 to 97 per cent and rescaling
and 0.0055 to 0.0191 on Window C; a random split into halves recovers at most 20. Calibration therefore matters more where the
of the same size leaves it almost unchanged. That third figure is gap is widest, but it is not what the gap is made of.
a diagnostic, not a competing decomposition: Murphy’s reliability
conditions on the forecast alone, so conditioning on the price as well Appendix Q
moves part of the sorting shortfall into the calibration column by
construction. Measured against a model’s own information the shortfall Thinking length within a model
is a sorting gap; measured against the market’s better information the        Comparing thinking budgets between models is confounded (Sec-
same fact appears as miscalibration. The 79 to 99 per cent attribution tion 7); comparing a model with itself removes that confound but
in Section 6.2 is the former. Note that the market sits in the 0.2 to not the difficulty of the rows. Splitting each model’s rows into its

                                                    Window B (Polymarket)                                              Window C (Kalshi)

                             GPT-5.2          .75     .86   .83      .87   .83   .85    .80                      .69   .81   .79      .80   .82   .80   .79



                         gpt-oss-120b   .75           .75   .75      .67   .71   .76    .66        .69                 .75   .75      .63   .71   .75   .66



                           Kimi K2.5    .86   .75           .84      .81   .83   .91    .81        .81           .75         .84      .76   .83   .89   .81



                      DeepSeek V3.2     .83   .75     .84            .78   .79   .84    .76        .79           .75   .84            .76   .80   .85   .77



                             GPT-5.5    .87   .67     .81   .78            .79   .82    .77        .80           .63   .76   .76            .75   .76   .73



                            GLM-5.1     .83   .71     .83   .79      .79         .83    .80        .82           .71   .83   .80      .75         .82   .81



                           Kimi K2.6    .85   .76     .91   .84      .82   .83          .81        .80           .75   .89   .85      .76   .82         .80



                    DeepSeek V4 Pro     .80   .66     .81   .76      .77   .80   .81               .79           .66   .81   .77      .73   .81   .80
                                                  20b




                                                    .2




                                                                                Pro




                                                                                                                        20b




                                                                                                                          .2




                                                                                                                                                 Pro
                                                    .2




                                                  2.5




                                                                                  .5

                                                                                5.1

                                                                                2.6




                                                                                                  2




                                                                                                                        2 .5




                                                                                                                                                   .5

                                                                                                                                                 5.1

                                                                                                                                                 2.6
                                                                                                    .
                                                V3




                                                                                                                       V3
                                                T-5




                                                                              T-5




                                                                                                 T-5




                                                                                                                                               T-5
                                              iK




                                                                             M-

                                                                             iK




                                                                                                                     iK




                                                                                                                                              M-

                                                                                                                                              iK
                                              s-1




                                                                                                             1
                                                                            V4




                                                                                                                                             V4
                                                                                                         ss-
                                            GP




                                                                           GP




                                                                                              GP




                                                                                                                                            GP
                                           eek




                                                                                                                   eek
                                                                          GL




                                                                                                                                           GL
                                         Kim




                                                                         Kim




                                                                                                                 Kim




                                                                                                                                          Kim
                                          -os




                                                                                                       -o
                                                                        eek




                                                                                                                                         eek
                                       epS




                                                                                                               epS
                                        gpt




                                                                                                   gpt
                                                                    epS




                                                                                                                                      epS
                                    De




                                                                                                            De
                                                                  De




                                                                                                                                   De
Fig. 6: Pairwise correlation of departures from the market price, p − q, on the rows all eight forecast. The mean across pairs is 0.78 to 0.80, against 0.23 to
0.28 for simulated forecasters sharing only shrinkage; after removing shrinkage the residual correlation is 0.71 to 0.75 against essentially zero, which is zero by
construction (Appendix F). Test split of the primary set.

own top and bottom thinking quartile, the rows on which a model                        all four models, by +0.095 to +0.111. On Window B the difference
thought longest are those on which it departed further from the market                 runs from −0.039 to +0.042 across the eight models, spanning zero,
and scored worse, not better. For GPT-5.2 the departure |p − q| rises                  and on Window C it runs from −0.048 to −0.001, that is, slightly the
from 0.071 to 0.159 between bottom and top quartile on Window A,                       wrong way. We therefore make no claim that prices move toward these
with the Brier edge falling from −0.0018 to −0.0230; the pattern                       models. The Window A result is the one that would need explaining,
repeats on Window B. GPT-5.5 behaves the same way, with departures                     and Window A is the window drawn without the live-book rule.
+0.085 (Window B) and +0.041 (Window C) higher in its top quartile
and Brier edges of −0.0372 and −0.0462 there, against −0.0049                          Appendix T
and −0.0201 in its bottom quartile. This comparison uses both splits.
Longer deliberation is associated with more disagreement with the
                                                                                       Forecast horizon
crowd, and in this study disagreement with the crowd is what costs.                        The size of the deficit depends strongly on how far ahead the
We read this as selection rather than causation: hard rows invite more                 forecast sits; its direction does not replicate across windows. Splitting
thinking.                                                                              rows by time to settlement, the pooled Brier edge varies by a factor
                                                                                       of two to four within each window. On Window B the worst band is
Appendix R                                                                             beyond 7 days (−0.063 against −0.016 at 3 to 7 days), and this is
                                                                                       not an averaging artefact: beyond 7 days is the worst band for all eight
The calibration gate                                                                   models. On Window C the worst band is under a day (−0.052), again
   A disagreement with the price is only informative where a                           for all eight models. On Window A the worst is 1 to 3 days (−0.041).
forecaster’s probabilities mean something, so each model-window-                       So horizon matters within a window and the models agree about how,
bucket cell is admitted to the convergence test only if it holds at least              but which end of the horizon hurts reverses between Window B and
30 rows and its expected calibration error, computed over at most                      Window C, and we cannot say why.
three bins of near-equal count, is at most 0.10; a cell with fewer                         One band is worth naming because it is the exception in the study.
than 30 rows stays closed. The gate is applied per cell rather than                    On Window A under a day the pooled edge is +0.0229, with an
per model, so a model may enter the test in the buckets where it                       interval that crosses zero; for one model, Kimi K2.5, it is +0.0452
is calibrated and not in others. Failures are not concentrated in one                  with an interval above zero. That is the only model-and-band cell
model: in most failing cells the sports rows pass on their own and                     anywhere in this work where a model is clearly more accurate than
the non-sports rows are badly miscalibrated, the same asymmetry                        the price. It rests on 86 rows, on Window A, where only four models
as Appendix P. Per-cell verdicts and admitted-row counts are in the                    are eligible and on which we rest no claim (Section 6.1), so we report
released results tables.                                                               it rather than build on it.

Appendix S                                     Appendix U
Convergence: do prices drift toward the model? Exploratory scripts
   A separate question is whether, when a model disagrees with the                        Every exploratory script in the release was run over all eight models
price, the price later moves toward the model. Measuring the share                     and is released with its saved output; the appendix sections above
of disagreements whose subsequent price path drifts model-ward,                        cite the ones they use.
and comparing it with the same statistic after shuffling which model
disagreed on which row, the answer depends on the window and does
not replicate. On Window A the drift exceeds the shuffled baseline for

Appendix V
Roster, hosts, precision, thinking, failures and
cost
   Table V lists the eight scored models with the settings each was run
under. Eligibility is by release date, as Section 4 describes: the four
models published between August 2025 and January 2026 precede
all three windows, while the four published in April 2026 precede
Window C and Window B only. The validation model used in the
memory probe (Appendix X) is never scored and is not listed. Across
the whole study, 97,465 model calls were made, at a cost of about
$620.

Appendix W
The prompt
   Figure 7 gives the template every scored call used, with the
placeholders in braces filled per row. There is no price, bid, ask, depth
or book anywhere in it. When a row has no news, the news block
is the single line No news is available. A reply containing
no parseable probability is re-asked once with the strict suffix shown
beneath the template.

Appendix X
The memory probe
   Every row carrying news was asked twice, once with the news and
once with it removed. The pair serves two purposes.
   Flagging memorisation. A model that answers a news-bearing
question just as confidently and just as correctly without the news
may be recalling the outcome rather than reasoning from what it was
given. Rows meeting that condition are removed from the convergence
test of Appendix S, the only analysis the quarantine touches. Across
the 21 probe runs (the 20 scored-model runs and the validation run)
the flag rate is 0.77 to 2.32 per cent.
   Measuring what news is worth. The same pairing gives the value
of news directly, as the Brier score without it minus the Brier score
with it. On the test split it ranges from −0.001 to +0.017 by model
and window and is positive in 18 of the 20 model-window cells, but
small beside the gap to the market.
   Validation, and why it is inconclusive. To check that the probe
detects anything, a model published well after Window A settled
(GLM-5.3 Flash, 26 August 2026) was run over 500 fixed Window A
rows. If the probe worked, that model should have been flagged more
often than the eligible models on the same rows. It was flagged less
often: 1.4 per cent, seven rows of 500, against 2.2 per cent for GPT-5.2,
1.6 for DeepSeek V3.2, 2.2 for Kimi K2.5 and 3.4 for gpt-oss-120b.
Either the probe lacks power, or that model had not memorised those
particular markets. The exercise cannot separate the two, and we do
not claim the probe as a working leakage detector; the release-date
rule is what the leakage argument rests on.

TABLE V: The eight scored models. Windows lists the windows each model is eligible for. Thinking is either a reasoning-effort level (the OpenAI models and
gpt-oss-120b) or a 1,000-token thinking budget; median thinking is tokens per reply, over every recorded reply of the run. The reply limit is 4,000 tokens for
every model, although DeepSeek V4 Pro’s host truncated output at 3,000 on about 6% of its calls. Failed rows gave no usable probability after one stricter
re-ask; counts are for the scored pass, and the memory-probe pass failed on a further 3 rows for Kimi K2.5, 7 for DeepSeek V4 Pro and 1 for Kimi K2.6. A
dash marks a window a model was not eligible for, or a precision its host does not state. Sources: models.json, reporting_line.csv.

  Model               Windows Released        Host          Precision Thinking            Median thinking A / B / C Failed rows (all in play) A / B / C
  GPT-5.2             A, B, C    2025-12-10   OpenAI        –          effort medium      233 / 198 / 223              0/0/0
  gpt-oss-120b        A, B, C    2025-08-05   AkashML       bf16       effort medium      264 / 218 / 219              0/0/0
  Kimi K2.5           A, B, C    2026-01-27   SiliconFlow   int4       cap 1,000 tokens   1,000 / 1,000 / 1,000        28 / 7 / 6
  DeepSeek V3.2       A, B, C    2025-12-01   SiliconFlow   fp8        cap 1,000 tokens   1,000 / 1,000 / 1,000        0/0/0
  GPT-5.5             B, C       2026-04-24   OpenAI        –          effort medium      – / 512 / 512                –/0/7
  GLM-5.1             B, C       2026-04-07   SiliconFlow   fp8        cap 1,000 tokens   – / 449 / 411                –/0/0
  Kimi K2.6           B, C       2026-04-20   SiliconFlow   fp8        cap 1,000 tokens   – / 1,000 / 1,000            –/1/4
  DeepSeek V4 Pro     B, C       2026-04-24   Alibaba       fp8        cap 1,000 tokens   – / 1,000 / 1,000            – / 9 / 17




    You are forecasting the outcome of a prediction-market question.

    Today’s date and time (UTC): {today}
    Everything below is what is known as of today. Do not use or assume
    knowledge of anything that happened after today.

    Event: {event_title}
    Question: {question}{contract_line}

    Resolution rules (word for word from the exchange):
    {description}

    Scheduled market close: {market_end_date}

    News:
    {news_block}

    Give your own probability that this question resolves Yes. Reason
    briefly, then end your reply with one line in exactly this form:
    PROBABILITY: <number between 0 and 1>


    Your previous reply did not contain a usable probability. You must
    answer with a number even if you are uncertain; refusing is not an
    option. Reply with exactly one line and nothing else:
    PROBABILITY: <decimal number between 0 and 1, for example 0.35>
Fig. 7: The forecasting prompt (above) and the strict re-ask appended after an unparseable reply (below). Braces mark per-row fields. Line breaks inside the
running sentences are added here for column width; the template itself does not wrap them. Source: harness/prompt.py.
