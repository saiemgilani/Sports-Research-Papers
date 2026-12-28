# Sports Analytics Papers — Novelty / Practicality / Reproducibility Ranking

An interactive version of this report is published as an HTML artifact (`paper-ranking-report.html`). Full per-file scores are in `paper-ranking-scores.csv`.

## Method

All 266 curated PDFs (repo root + `Soccer/`, `Pythagorean Win Expectancy and Weibull/`, and the `randoms/` grab-bag) were text-extracted and read at the front-matter level (title, abstract, intro, data/method section). Each was scored 1–10 on three axes:

- **Novelty** — originality at time of publication.
- **Practicality** — actionable value to a working analyst / front office / public practitioner.
- **Reproducibility** — could a competent analyst rebuild the result today? Public data (play-by-play, Retrosheet, Big Data Bowl, nflfastR/sportsdataverse) and released code raise the score; proprietary optical tracking (SportVU, Second Spectrum, Noah), slides-only decks, and commercial black boxes lower it.

**Composite** = N + P + R (out of 30). This is a fast directional triage from front-matter reads, not peer review. 8 scanned/slide-only PDFs were scored from filename + known literature.

## Collection at a glance

| Metric | Value |
|---|---|
| Papers read & scored | 266 |
| Unique works (curated, after dedup) | 165 |
| Duplicate copies found | 22 (across 20 works) |
| Public-data papers / mean reproducibility | 93 / 6.6 |
| Proprietary-data papers / mean reproducibility | 44 / 2.9 |
| Sport mix | Basketball 85 · NFL 26 · Soccer 12 · MLB 9 · NHL 8 · CFB 7 · other 18 |


## Top 25 overall (by composite)

| # | Paper | Yr | Sport | N | P | R | Σ/30 |
|--:|---|--:|---|--:|--:|--:|--:|
| 1 | nflWAR: a reproducible method for offensive player evaluation in football | 2019 | NFL | 8 | 8 | 9 | **25** |
| 2 | Overconfidence vs. Market Efficiency in the National Football League | 2005 | NFL | 9 | 9 | 7 | **25** |
| 3 | A Starting Point for Analyzing Basketball Statistics | 2007 | NBA | 6 | 8 | 9 | **23** |
| 4 | Analytics, have some humility: a statistical view of fourth-down decision making | 2023 | NFL | 8 | 7 | 8 | **23** |
| 5 | Improved NBA Adjusted +/- Using Regularization and Out-of-Sample Testing | 2010 | NBA | 8 | 8 | 7 | **23** |
| 6 | Operations Research on Football | 1971 | NFL | 10 | 7 | 6 | **23** |
| 7 | Colley's Bias Free College Football Ranking Method: The Colley Matrix Explained | 2003 | CFB | 7 | 6 | 9 | **22** |
| 8 | A Regression-based Adjusted Plus-Minus Statistic for NHL Players | 2010 | NHL | 7 | 7 | 8 | **22** |
| 9 | CourtVision: New Visual and Spatial Analytics for the NBA | 2012 | NBA | 8 | 7 | 7 | **22** |
| 10 | Statistical Methods in Sports with a Focus on Win Probability and Performance Evaluation | 2016 | NFL | 7 | 8 | 7 | **22** |
| 11 | A No-Tanking Draft Allocation Policy | 2020 | NBA | 7 | 6 | 8 | **21** |
| 12 | Modified Kelly Criteria | 2018 | Betting | 6 | 7 | 8 | **21** |
| 13 | An Expected Goals Model for Evaluating NHL Teams and Players | 2012 | NHL | 7 | 7 | 7 | **21** |
| 14 | Meta-Analytics: Tools for Understanding the Statistical Properties of Sports Metrics | 2016 | Multi | 7 | 7 | 7 | **21** |
| 15 | Route Identification in the National Football League | 2019 | NFL | 7 | 7 | 7 | **21** |
| 16 | SEAM: Synthetic Estimated Average Matchup for Player Matchups | 2020 | MLB | 7 | 7 | 7 | **21** |
| 17 | Measuring Spatial Allocative Efficiency in Basketball | 2020 | NBA | 8 | 7 | 6 | **21** |
| 18 | A Multiresolution Stochastic Process Model for Predicting Basketball Possession Outcomes (EPV) | 2016 | NBA | 9 | 7 | 5 | **21** |
| 19 | Using Zone Entry Data To Separate Offensive, Neutral, And Defensive Zone Performance | 2013 | NHL | 8 | 8 | 5 | **21** |
| 20 | The Price of Anarchy in Basketball | 2011 | NBA | 8 | 4 | 8 | **20** |
| 21 | A Derivation of the Pythagorean Won-Loss Formula in Baseball | 2006 | MLB | 8 | 4 | 8 | **20** |
| 22 | Evaluating one-shot tournament predictions | 2021 | Soccer | 7 | 5 | 8 | **20** |
| 23 | Track Anything: Segment Anything Meets Videos | 2023 | Other | 7 | 5 | 8 | **20** |
| 24 | Estimating NBA Team Shot Selection Efficiency from Aggregations of True, Continuous Shot Charts: A GAM Approach | 2024 | NBA | 6 | 6 | 8 | **20** |
| 25 | An easily implemented and accurate model for predicting NCAA tournament at-large bids | 2016 | NBA | 5 | 7 | 8 | **20** |

## Most novel

| N | Paper | Yr | Sport |
|--:|---|--:|---|
| 10 | Operations Research on Football | 1971 | NFL |
| 9 | Overconfidence vs. Market Efficiency in the National Football League | 2005 | NFL |
| 9 | A Multiresolution Stochastic Process Model for Predicting Basketball Possession Outcomes (EPV) | 2016 | NBA |
| 9 | POINTWISE: Predicting Points and Valuing Decisions in Real Time with NBA Optical Tracking Data | 2014 | NBA |
| 9 | POINTWISE: Predicting Points and Valuing Decisions | 2014 | NBA |
| 8 | nflWAR: a reproducible method for offensive player evaluation in football | 2019 | NFL |
| 8 | Improved NBA Adjusted +/- Using Regularization and Out-of-Sample Testing | 2010 | NBA |
| 8 | Analytics, have some humility: a statistical view of fourth-down decision making | 2023 | NFL |
| 8 | CourtVision: New Visual and Spatial Analytics for the NBA | 2012 | NBA |
| 8 | Using Zone Entry Data To Separate Offensive, Neutral, And Defensive Zone Performance | 2013 | NHL |
| 8 | Measuring Spatial Allocative Efficiency in Basketball | 2020 | NBA |
| 8 | The Price of Anarchy in Basketball | 2011 | NBA |

## Most practical

| P | Paper | Yr | Sport |
|--:|---|--:|---|
| 9 | Overconfidence vs. Market Efficiency in the National Football League | 2005 | NFL |
| 8 | nflWAR: a reproducible method for offensive player evaluation in football | 2019 | NFL |
| 8 | A Starting Point for Analyzing Basketball Statistics | 2007 | NBA |
| 8 | Improved NBA Adjusted +/- Using Regularization and Out-of-Sample Testing | 2010 | NBA |
| 8 | Statistical Methods in Sports with a Focus on Win Probability and Performance Evaluation | 2016 | NFL |
| 8 | Using Zone Entry Data To Separate Offensive, Neutral, And Defensive Zone Performance | 2013 | NHL |
| 8 | Machine learning for sports betting: should forecasting models be optimised for accuracy or calibration? | 2023 | NBA |
| 8 | Analytics for the Front Office: Valuing Protections on NBA Draft Picks | 2019 | NBA |
| 8 | Predicting NBA Talent from Enormous Amounts of College Basketball Tracking Data | 2021 | NCAAB |
| 8 | The Logic of Sports Betting | 2019 | Betting |
| 7 | Operations Research on Football | 1971 | NFL |
| 7 | Analytics, have some humility: a statistical view of fourth-down decision making | 2023 | NFL |

## Most reproducible

| R | Paper | Yr | Sport |
|--:|---|--:|---|
| 9 | nflWAR: a reproducible method for offensive player evaluation in football | 2019 | NFL |
| 9 | A Starting Point for Analyzing Basketball Statistics | 2007 | NBA |
| 9 | Colley's Bias Free College Football Ranking Method: The Colley Matrix Explained | 2003 | CFB |
| 9 | An improvement to the baseball statistic "Pythagorean Wins" | 2016 | MLB |
| 8 | Analytics, have some humility: a statistical view of fourth-down decision making | 2023 | NFL |
| 8 | A Regression-based Adjusted Plus-Minus Statistic for NHL Players | 2010 | NHL |
| 8 | A No-Tanking Draft Allocation Policy | 2020 | NBA |
| 8 | Modified Kelly Criteria | 2018 | Betting |
| 8 | The Price of Anarchy in Basketball | 2011 | NBA |
| 8 | An easily implemented and accurate model for predicting NCAA tournament at-large bids | 2016 | NBA |
| 8 | Evaluating one-shot tournament predictions | 2021 | Soccer |
| 8 | Estimating NBA Team Shot Selection Efficiency from Aggregations of True, Continuous Shot Charts: A GAM Approach | 2024 | NBA |

## The proprietary-data trap

High novelty (≥7) but low reproducibility (≤3) — strong ideas locked behind optical-tracking feeds you can't buy. This is the collection's dominant fault line, concentrated in the 2012–2019 NBA SportVU / Second Spectrum era.

| Paper | Yr | Sport | N | P | R |
|---|--:|---|--:|--:|--:|
| POINTWISE: Predicting Points and Valuing Decisions in Real Time with NBA Optical Tracking Data | 2014 | NBA | 9 | 7 | 3 |
| POINTWISE: Predicting Points and Valuing Decisions | 2014 | NBA | 9 | 6 | 2 |
| Predicting NBA Talent from Enormous Amounts of College Basketball Tracking Data | 2021 | NCAAB | 8 | 8 | 2 |
| Approaching In-Venue Quality Tracking from Broadcast Video using Generative AI | 2024 | Soccer | 8 | 7 | 2 |
| Deconstructing the Rebound with Optical Tracking Data | 2012 | NBA | 8 | 6 | 3 |
| The Dwight Effect: A New Ensemble of Interior Defense Analytics for the NBA | 2013 | NBA | 8 | 6 | 3 |
| The Three Dimensions of Rebounding | 2014 | NBA | 8 | 6 | 3 |
| Counterpoints: Advanced Defensive Metrics for NBA Basketball | 2015 | NBA | 8 | 6 | 3 |
| Possession Sketches: Mapping NBA Strategies | 2017 | NBA | 8 | 6 | 3 |
| Data-Driven Ghosting using Deep Imitation Learning | 2017 | Soccer | 8 | 6 | 2 |
| The Hot Hand: A New Approach to an Old "Fallacy" | 2014 | NBA | 8 | 5 | 3 |
| To Crash or Not To Crash: Offensive Rebounding vs. Transition Defense in the NBA | 2013 | NBA | 7 | 7 | 3 |
| Quantifying Shot Quality in the NBA | 2014 | NBA | 7 | 7 | 2 |
| Recognizing and Analyzing Ball Screen Defense in the NBA | 2016 | NBA | 7 | 7 | 2 |

## Best of the `randoms/` folder

| Σ/30 | Paper | Yr | Sport | N | P | R |
|--:|---|--:|---|--:|--:|--:|
| 20 | Adjusted Plus-Minus for NHL Players using Ridge Regression | 2012 | NHL | 7 | 7 | 6 |
| 20 | An Improved Adjusted Plus-Minus Statistic for NHL Players | 2011 | NHL | 7 | 7 | 6 |
| 20 | Characterizing the Spatial Structure of Defensive Skill in Professional Basketball | 2015 | NBA | 9 | 7 | 4 |
| 20 | Evaluating NHL Goalies, Skaters, and Teams Using Weighted Shots | — | NHL | 7 | 7 | 6 |
| 19 | Large Data and Bayesian Modeling: Aging Curves of NBA Players | 2019 | NBA | 7 | 6 | 6 |
| 19 | Strategies for Pulling the Goalie in Hockey | — | NHL | 7 | 7 | 5 |
| 19 | The Harsh Rule of the Goals: Data-Driven Football Performance Indicators | — | Soccer | 7 | 6 | 6 |
| 18 | Basketball Teams as Strategic Networks | 2012 | NBA | 7 | 5 | 6 |
| 18 | Estimation of NBA Players' Offense/Defense Ratings through Shrinkage | 2014 | NBA | 6 | 6 | 6 |
| 17 | An Analysis of Factors Contributing to Wins in the NHL | 2014 | NHL | 5 | 6 | 6 |
| 17 | Archetypoid Analysis for Sports Analytics | — | Multi | 7 | 5 | 5 |
| 17 | Depth of Player Rotation on Game Performance in NCAA Men's Basketball | — | NBA | 5 | 6 | 6 |

## Duplicate / near-duplicate groups

Same work stored under different filenames (byte-identical copies or arXiv-vs-conference versions); scores held identical across copies:

- Three Dimensions of Rebounding (x3)
- Body Shots / Shooting Styles / Steph Curry (x3)
- Meta-Analytics (x2, + JQAS version)
- Graphical Model for Basketball Match Simulation (x2)
- Applying Deep Learning to Basketball Trajectories (x2)
- Possession Sketches: Mapping NBA Strategies (x2)
- Recognizing and Analyzing Ball Screen Defense (x2)
- Using In-Game Shot Trajectories / Defensive Impact (x2)
- Evaluating NFL Plays: EP Adjusted for Schedule (x2)
- Modeling Player and Team Performance in Basketball (x2)
- Estimating NBA Team Shot Selection Efficiency (x2)
- Miller Pythagorean Won-Loss derivation (x2)
- Testing Pythagorean on D-I CFB (x2)
- 2023 Estimating Positional Plus-Minus (.docx x2)

## Additions since the 2026-07 ranking pass

Papers added to the collection after the original 266-PDF sweep. Same 1–10 rubric, same
composite; they are appended to `paper-ranking-scores.csv` with `folder = library` so the
original pass's counts above stay reproducible.

| Paper | Yr | Sport | N | P | R | Σ/30 |
|---|--:|---|--:|--:|--:|--:|
| **Nuthin' But A G League: Estimating league translation factors** | 2026 | NBA | 8 | 7 | 8 | **23** |
| Lineup Regularized Adjusted Plus-Minus (L-RAPM) | 2026 | NBA | 7 | 8 | 6 | **21** |
| A predictive metamodel for college football | 2025 | CFB | 6 | 8 | 7 | **21** |
| Lasso Multinomial Performance Indicators for in-play Basketball Data | 2024 | NBA | 6 | 8 | 7 | **21** |
| Hierarchical Bayesian Modeling of Cross-League Performance Translation in Elite Football | 2026 | Soccer | 6 | 6 | 8 | **20** |
| WINSCORE revisited: A model-based evaluation of player performance in the NBA and EuroLeague | 2026 | NBA | 5 | 8 | 7 | **20** |
| iWinRNFL: A Simple, Interpretable & Well-Calibrated In-Game WP Model for NFL | 2017 | NFL | 5 | 7 | 8 | **20** |
| A causal approach for detecting team-level momentum in NBA games | 2023 | NBA | 8 | 5 | 7 | **20** |
| mWAR: A Bayesian estimator of manager value | 2026 | MLB | 7 | 6 | 7 | **20** |
| Understanding team collapse via probabilistic graphical models | 2024 | NBA | 7 | 4 | 7 | **18** |
| Implicit Biases in Refereeing: Lessons from NBA Referees | 2022 | NBA | 5 | 5 | 8 | **18** |
| tHoops: A Multi-Aspect Analytical Framework for Spatio-Temporal Basketball Data | 2017 | NBA | 7 | 5 | 6 | **18** |
| The Anatomy of the Three-Point Shot | 2016 | NBA | 7 | 4 | 7 | **18** |
| Footballonomics: The Anatomy of American Football | 2016 | NFL | 5 | 5 | 8 | **18** |
| Predictions of european basketball match results with ML algorithms | 2023 | basketball | 5 | 6 | 7 | **18** |
| DeepHoops: Evaluating Micro-Actions in Basketball | 2019 | NBA | 8 | 5 | 4 | **17** |
| Big data analytics for scoring probability under high pressure *(abstract only)* | 2017 | basketball | 6 | 5 | 4 | **15** |
| Concurrent validity of computer-vision AI player tracking from broadcast footage | 2026 | Soccer | 5 | 7 | 3 | **15** |
| How to assess leader capabilities: AI algorithms to evaluate NBA head coaches | 2025 | NBA | 4 | 4 | 6 | **14** |
| The Anatomy of Corner 3s in the NBA | 2021 | NBA | 7 | 6 | 3 | **16** |

### Hierarchical Bayesian Modeling of Cross-League Performance Translation in Elite Football

Shaikh, *Journal of Sports Analytics* 12 (SAGE, Aug 2026), [10.1177/22150218261481583](https://doi.org/10.1177/22150218261481583), CC BY-NC.
Markdown: [`md/library/journals/Journal of Sports Analytics/2026/…`](md/library/journals/Journal%20of%20Sports%20Analytics/2026/2026%20-%20Hierarchical%20Bayesian%20Modeling%20of%20Cross-League%20Performance%20Translation%20in%20Elite%20Football%20-%20Shaikh.md).

**What it does.** Estimates the "league tax" — how a footballer's per-90 process metrics shift
when they move into the Premier League from La Liga, Bundesliga, Serie A or Ligue 1. The
response is a log-ratio of destination-to-source per-90 rate (with an ε = 0.05 offset); the mean
is decomposed into a source-league random effect, a destination-team random effect and a
quadratic age term, fit as a **joint multivariate Student-t (ν = 6)** with an **LKJ(η = 3) prior**
on the metric correlation matrix. Two separate bridges — attacking/midfield (KP, PrgP, PrgC,
SCA; n = 174 train / 45 test) and defensive (TklW, Int, Clr, Blocks; n = 106 / 35) — because
forcing one covariance structure across both metric families learns team style, not player talent.
PyMC + NUTS, 2 chains × 1500 draws, zero divergences, R̂ ≤ 1.005.

**The two ideas worth stealing.**

1. **Within-league transfers as an untreated control.** Intra-Premier-League moves are included
   in training with the league term pinned to τ = 0. They contribute nothing directional but they
   give the residual and team-level variance components an empirical anchor for the *universal*
   shock of changing clubs — new teammates, new system, new manager. Without that anchor, a
   cross-border-only bridge silently attributes ordinary transfer friction to the league. This is a
   general trick for any "translation factor" problem where the treatment and the move are
   confounded, and it is directly portable to NCAA→NBA, G League→NBA, and portal transfers.
2. **Calibration is the gate; MAE is a diagnostic.** The paper states up front that it does not
   claim to beat Ridge or a GBM on point error, and it doesn't — Ridge and GBM edge it on MAE
   on several metrics. What it delivers is empirical coverage of the nominal 90% HDI: 0.889–0.933
   on the attacking bridge. It then reports the one place calibration fails (interceptions, 0.657)
   and traces it to a real train/test variance shift (0.380 → 0.486) rather than burying it.

**Where it is weak.** Premier League destinations only, outfield players only, Year-1 only,
n = 174/106 training rows. The single credible empirical finding is one coefficient — La Liga SCA,
posterior mean +0.306, 90% HDI [+0.015, +0.578] — and the paper is explicit that transfer
selection is non-random, so even that is a conditional association and not a league effect. The
DEF bridge pools centre backs and full backs because position labels were unavailable, which
is the stated cause of its Clr/Int miscalibration. Novelty is 6 rather than higher because the
machinery (partial pooling, LKJ, Student-t) is standard and league-as-random-effect goes back to
McHale & Szczepański (2014); what is new is the control group and the evaluation posture.

**Why reproducibility scores 8** — the joint top mark among the soccer papers in this collection,
where the median is 3. Public FBref-derived Kaggle datasets named by URL; every prior written
out; likelihood, ν, η, the minutes-weighting function and its sensitivity range all specified;
the full stack pinned to patch version (PyMC 5.28.5, NumPyro 0.21.0, JAX 0.7.2, ArviZ 0.22.0,
scikit-learn 1.6.1); seed fixed at 42; sampler settings given; code public at
`github.com/mohammadarshan/football-league-translation` (reachable as of 2026-09-02). It loses
two points only because the bridge-construction judgment calls (the 5×90s inclusion floor, the
ε offset, the ATT/MID bucketing) are described but not independently verified here.

> **Provenance note.** The stored PDF is the author's open SocArXiv preprint
> ([10.31235/osf.io/59a7s](https://doi.org/10.31235/osf.io/59a7s)); SAGE's version of record is
> Cloudflare-blocked from datacenter IPs. Abstract, tables and reported numbers match the
> published record; final copy-editing may differ.

### Lineup Regularized Adjusted Plus-Minus (L-RAPM): Basketball Lineup Ratings with Informed Priors

Petridis & Pelechrinis, arXiv:[2601.15000](https://arxiv.org/abs/2601.15000) \[cs.LG], Jan 2026.
Markdown: [`md/2026 Lineup Regularized Adjusted Plus-Minus (L-RAPM)…`](md/2026%20Lineup%20Regularized%20Adjusted%20Plus-Minus%20(L-RAPM)%20-%20Petridis,%20Pelechrinis.md).

**What it does.** Rates *lineups*, not players. Two stages: fit Sill-style RAPM on the prior season to get player coefficients (λ<sub>off</sub> = 4000, λ<sub>def</sub> = 6000 by validation), then fit a second ridge on the current season where the covariates are the offensive and defensive **five-man units** rather than individuals — and shrink each lineup coefficient not toward zero but toward a prior equal to league points-per-possession plus the sum of its five players' RAPM. Evaluated on NBA 2022–23 → 2023–24 in an expanding weekly window, out-of-sample throughout, scored on RMSE.

**Why it matters more than its effect size suggests.** The headline gain is 1.5–5% RMSE over raw lineup ratings, which sounds negligible until the paper contextualises it: 1.5% over a game's possessions is ≈ 3.4 points, larger than the ~2-point home edge books carry. Two structural properties do the real work:

1. **It rates lineups that have never played.** Raw ratings cannot — the baseline falls back to league-average points per possession — and LinNet, the prior art, cannot either, because an unseen lineup is not in the training network. L-RAPM has a prior for every combination of five rostered players, so it answers "should I try this five?" That is the question a coach actually asks, and δ ≈ 5% on unseen lineups is the paper's largest gain.
2. **The gain is inversely proportional to sample size.** Above ~500 possessions raw ratings have converged and L-RAPM adds almost nothing; below ~50 it dominates. Since the average NBA lineup sees ~17 offensive and ~17 defensive possessions a season, the regime where it helps *is* the regime.

The motivating arithmetic is worth quoting: a lineup with 10 offensive possessions and 13 points has a raw offensive rating of 113.0; flip one made three to a miss — a 64% event — and it reads 100.0. **That single-shot swing spans the gap between the best and worst offence in the league.**

**Where it is weak.** Rookies and other players absent from the prior season get RAPM = −1 on both sides, a large arbitrary penalty on a points-per-possession scale; the authors flag it and propose in-season updating instead. One shared λ for offensive and defensive lineup coefficients, when their own player-level model uses two and the cited literature says offence stabilises faster. No code or data artifact, and the possession-level lineup panel has to be assembled from play-by-play — hence reproducibility 6 rather than higher, since the *method* is fully specified (both objective functions are written out) but nothing ships.

---

### WINSCORE revisited: A model-based evaluation of player performance in the NBA and EuroLeague

Carta & Favero, *Journal of Sports Analytics* 12 (SAGE, Jul 2026), [10.1177/22150218261468843](https://doi.org/10.1177/22150218261468843), CC BY-NC.
Markdown: [`md/library/journals/Journal of Sports Analytics/2026/…`](md/library/journals/Journal%20of%20Sports%20Analytics/2026/2026%20-%20WINSCORE%20revisited%20-%20A%20model-based%20evaluation%20of%20player%20performance%20in%20the%20NBA%20and%20EuroLeague%20-%20Carta,%20Favero.md).

**What it does.** Re-derives Berri et al. (2006) WINSCORE as a structural two-parameter regression: season wins on the difference between points per *employed* possession and opponent points per *acquired* possession. Because the box-score statistics enter through a nonlinear possession ratio rather than as separate regressors, the collinearity that wrecks an unrestricted wins-on-everything regression never arises — the model has exactly two free parameters. The per-statistic weights are then recovered **by simulation**, not estimation: perturb one statistic off its mean, re-predict wins, take the difference. That construction is what makes the weights internally consistent — a made three is worth its three points *net of the possession it consumed*.

**The three results worth keeping.**

1. **PIR is statistically retired.** In the encompassing regression of actual wins on both models' fitted values, the WINSCORE coefficient is never distinguishable from 1 and the PIR coefficient is never distinguishable from 0, in all three samples; the joint restriction δ₁ = 1, δ₂ = 0 is never rejected. The same holds against Four Factors, OBPM, DBPM, BPM and VORP. Team R² is 0.95/0.93/0.86 for WINSCORE versus 0.91/0.91/0.76 for PIR.
2. **Every possession-changing event carries the same weight** (+0.036 EuroLeague, +0.032 NBA): offensive rebound, defensive rebound, steal, forced turnover, team rebound. That is the model's central structural claim and precisely what PIR's unit weights get wrong. The weights are stable across a 1994–2005 NBA sample, a 2021–24 NBA sample, and the EuroLeague.
3. **The low-minute extrapolation trap — the part most directly applicable elsewhere.** Berri's player-level measure projects each player to full-season minutes before building the role benchmark. Since the projection factor is mechanically largest exactly where the sample is thinnest, a handful of bench players distort the benchmark for *everyone in that role*. The EuroLeague evidence is stark: a 5.3-minute guard projects to −38.6 wins, two players under 100 minutes out-project the best full-season player at their position, and the guard-role average **flips from −0.506 to +0.039** once the edge cases are dropped. The fix is a caliper rather than a cutoff — benchmark each player only against same-role players whose minutes fall within ±10% of his — and the diagnostic that proves it works is that summed player contributions should equal team wins: the uncorrected version turns Berlin's 5 real wins into 15.5, the caliper version into −1.6.

**Where it is weak.** The core model is twenty years old and re-estimated; novelty 5 reflects that the contributions are the caliper, the EuroLeague replication and the single-game opponent-matched variant, not the framework. Validation is cross-sample and cross-league by choice, with no held-out predictive test — defensible given the stated measurement (not forecasting) objective, but it means "R² = 0.93" is in-sample. Assists, blocks and fouls sit outside the possession structure and are folded back in through auxiliary regressions whose coefficients are insignificant. And the single-game case study is one game, explicitly labelled an illustration.

> **Provenance note.** **No PDF is held for this paper.** SAGE's version of record is Cloudflare-blocked from datacenter IPs and, unlike the Shaikh paper above, there is no preprint or repository copy anywhere (OpenAlex: `any_repository_has_fulltext = false`). The markdown was extracted from the SAGE HTML version of record through the `r.jina.ai` reader proxy on 2026-09-02: **prose is verbatim, tables are transcribed, but equations were reconstructed by hand from mangled MathJax and the figures and Appendices A–B are absent.** Verify any formula against the publisher PDF before implementing. A replication package with an R data-retrieval and estimation pipeline is referenced in footnote 2, but no URL for it appears in the extracted text — hence `code = referenced` rather than `yes`, and reproducibility 7 rather than 8.

---

## The Pelechrinis arXiv batch (added 2026-09-02)

Thirteen arXiv preprints, every one with Konstantinos Pelechrinis as an author — effectively his public corpus. **Four were already in the collection** under their published filenames and were *not* re-added as second copies; they are recorded in the duplicate list below with their arXiv identifiers so the link is captured without a redundant PDF. The other **nine are new** and scored above.

All nine markdown files in `md/` are **machine conversions** (`pdftotext` + scripted reflow, headed by an explicit provenance comment). Equations, tables and figures are not preserved — consult the PDF for those. This matches how the rest of the `md/` corpus was produced.

### The two that matter most for a public-data practitioner

**Lasso Multinomial Performance Indicators (2024) — 21/30, the highest of the batch.** Damoulaki, Ntzoufras & Pelechrinis run the RAPM bake-off nobody had published: ridge (the standard) versus lasso versus regularized binary and multinomial logistic, over **322,852 possessions** from every NBA game in 2021–22. The observation driving it is almost embarrassingly simple and correct — **points per possession is a discrete variable taking values 0 to 3, so fitting OLS or ridge to it is the wrong likelihood.** A regularized multinomial logit gets the response family right; their final indicator, **wEPTS**, takes expected points from that model and weights each player by his share of the team's possessions, and it beats every other RAPM variant they test. Lasso also beats ridge on their validation criteria. For anyone shipping a ridge-on-points RAPM — which is nearly everyone public — this is a directly comparable upgrade path with the comparison already done.

**iWinRNFL (2017) — 20/30.** A ten-variable logistic in-game win probability model on seven seasons of public play-by-play, 75% winner accuracy against a 63% pre-game baseline, and — the actual point — **well calibrated**. Its most useful contribution is a negative result stated plainly: *"we have also evaluated more complex, non-linear, models using the same set of features, without any significant improvement in performance."* The paper's framing is that the proprietary models under scrutiny after the 2016 comeback season could not be evaluated at all, and that an open, calibrated, boring model is worth more than a closed accurate one. That argument has aged well.

### The rest

- **Understanding team collapse (2024) — 18/30.** A probabilistic graphical model of team dynamics with learnable parameters, used to identify what causes a team to collapse and to state principles for resilient teams; validated in simulation and real-world experiments before the NBA application. Code is public. Novelty 7 — nothing else in this collection models collapse — but practicality 4, because the NBA half is diagnostic rather than a metric anyone ships.
- **Implicit Biases in Refereeing (2022) — 18/30.** Three bias types tested on the league's own **Last Two Minutes reports** (public, released for every game within 5 points in the final 2 minutes since 2015) plus play-by-play. Findings: home bias is real and playoff-amplified but shrank after the pandemic; specific players draw favourable calls beyond chance, though **no** negative bias toward individual players or teams; and no evidence of racial bias. Reproducibility 8 — the entire data set is public, which is rare for officiating work and makes this the most rebuildable referee paper in the collection.
- **tHoops (2017) — 18/30.** PARAFAC decomposition of an entity × court-location × time tensor into interpretable prototype spatio-temporal patterns, with a method for choosing the number of components; every team, player or possession is then a weighted mix of prototypes. The generalisation past shot-location-only comparison is the contribution. Runs on the public SportVU dump, hence 6 rather than 3.
- **The Anatomy of the Three-Point Shot (2016) — 18/30.** The tidiest result in the batch: shot attempts show a statistically significant **discontinuity** between the one-foot zones just inside and just outside the arc, while field goal percentage across those same zones is **statistically identical**. Shooters are behaving rationally; it is the line's placement that leaves the space just inside it unexploited. A fractal-inspired metric quantifies the unused dimensionality.
- **Footballonomics (2016) — 18/30.** The only peer-reviewed item in the batch (PLOS ONE, [10.1371/journal.pone.0168716](https://doi.org/10.1371/journal.pone.0168716)). Rejects the rational-coaching hypothesis on PAT and fourth-down decisions over 2009–2015, then shows a small logistic plus bootstrap reaches ~63% accuracy, comparable to far more complex systems and beating expert analysts 60% of the time. Reproducibility 8 (public `nflgame` pipeline, seasons named); novelty 5, since Romer had established fourth-down irrationality a decade earlier.
- **DeepHoops (2019) — 17/30.** The highest novelty in the batch (8): an end-to-end deep sequence model over tracking data emitting a running expected-points stream, framed as multi-class classification of the *terminal* action of a possession, with a parameterised downsampling scheme for the severe class imbalance. It values off-ball micro-actions — a screen, a backdoor cut — that no box score records. Reproducibility 4: the model is trained on proprietary NBA tracking, and only a realtime-application repo is public.
- **The Anatomy of Corner 3s (2021) — 16/30.** Lowest composite, best single fact: corner threes are efficient **because they are assisted over 90% of the time**, not because they are two feet shorter than an above-the-break three — explicitly contrary to the mass-media explanation. More than half involve a shooter anchored in the corner waiting for the kick-out. The offense/defense game they define has a Nash equilibrium of committing either to the corner shooter or to the drive, never splitting the difference — which is what the defenses in their data actually did. Reproducibility 3: Second Spectrum tracking throughout.

### Already in the collection — arXiv identifiers recorded, no second copy added

Scores held at their existing values; each was checked rather than assumed.

| Existing entry | arXiv | Existing score |
|---|---|---|
| LinNet: Probabilistic Lineup Evaluation Through Network Embedding | [1707.01855](https://arxiv.org/abs/1707.01855) | 6 / 5 / 6 = 17 |
| Going Deep: Continuous-Time Within-Play Valuation … American Football | [1906.01760](https://arxiv.org/abs/1906.01760) | 8 / 7 / 4 = 19 |
| A Naive Bayes Approach for NFL Passing Evaluation (= *next-gen-scraPy*) | [1906.03339](https://arxiv.org/abs/1906.03339) | 7 / 6 / 6 = 19 |
| The Hot Hand in Actual Game Situations | [2006.14609](https://arxiv.org/abs/2006.14609) | 5 / 3 / 4 = 12 |

The Hot Hand entry's `data = proprietary`, `R = 4` was re-checked against the arXiv text and is correct — SportVU and Second Spectrum optical tracking throughout.

**Note on reading this batch as a whole:** it is one researcher's output, so it is not a sample of the field. Its internal split is still informative — the papers built on **public data** (Last Two Minutes reports, `nflgame`, shot charts, the public SportVU dump) score 6–8 on reproducibility, and the two built on **contracted optical tracking** score 3 and 4, with no relationship to how good the underlying idea is. DeepHoops has the batch's highest novelty and its second-lowest composite for exactly this reason. That is the same pattern the collection-wide "proprietary-data trap" section documents, reproduced inside a single author's bibliography.

---

## The *Journal of Sports Analytics* batch (added 2026-09-02)

Nine SAGE-hosted links. **Seven are open access and were stored in full**; one is closed access and is held as a metadata stub only; one was already in the collection.

Every one of the seven carries the same provenance limitation as *WINSCORE revisited* above: **no PDF is held.** SAGE's version of record is Cloudflare-blocked from datacenter IPs and none of these has a preprint or repository copy, so the text came from the SAGE HTML version of record through the `r.jina.ai` reader proxy. Prose and tables are as published; **equations are lost** — MathJax does not survive text extraction — and figures and appendices are absent. Consult the publisher page before implementing any formula.

### Nuthin' But A G League: Estimating league translation factors — **23/30, the highest score of any 2026 addition**

Glazer, *JSA* 12 (Feb 2026), [10.1177/22150218261428808](https://doi.org/10.1177/22150218261428808), **CC BY**.

The causal counterpart to the hierarchical-Bayes translation paper above, and the first application of a causal-inference framework to league translation factors. The design in one line: **players who stayed in the G League for two consecutive seasons are the control group for players who went G League → NBA**, matched on age, position, usage rate and the prior-season value of the statistic being translated, then differenced twice.

- **Genetic matching** (`MatchIt`, `method = "genetic"`, `distance = "glm"`) with replacement, generalising propensity-score and Mahalanobis matching via an evolutionary search for balance. Balance is verified against the Rubin (2001) / Stuart (2010) criteria — standardised mean differences below 0.25, variance ratios below 2.
- **Rate statistics only, deliberately**, because the G League runs experimental rules (the Elam Ending, the one-free-throw rule) that would contaminate totals. Tip-Off Tournament games excluded for the same reason.
- The estimand is the **ATT** under parallel trends, and the paper is candid that with only one pre-treatment season a formal pre-trend test is infeasible; it substitutes covariate balance plus a check that pre-transition performance levels do not differ between treated and matched controls.

| Statistic | Same-season | Difference-in-differences |
|---|---:|---:|
| FG% | −3.6% (0.7%) | −2.9% (1.1%) |
| 3P% | −1.7% (1.1%) | −0.3% (2.1%) |
| eFG% | −3.0% (0.8%) | −2.0% (1.3%) |
| FT% | −2.3% (1.5%) | −1.2% (3.0%) |
| AST% | −5.1% (0.66%) | −3.3% (1.14%) |
| DRB% | −3.1% (0.43%) | −1.1% (0.96%) |
| TOV% | −1.5% (0.45%) | −1.3% (0.69%) |
| ORB% / STL% / BLK% | −0.3% / −0.4% / −0.3% | −0.2% / −0.3% / **+0.12%** |

Bootstrap standard errors in parentheses; 81–88 matched pairs, 2021–22 through 2023–24.

**The two findings that generalise beyond basketball.** First, **the DD estimates are consistently smaller in magnitude than the same-season estimates** — the naive comparison of players who appear in both leagues in one season overstates the league effect, because it absorbs within-season development and does not adjust for aging. Second, **the naive league-average and z-score approaches are not merely imprecise, they are directionally wrong**: NBA free-throw percentage exceeds the G League's because NBA players are better free-throw shooters, not because NBA rims are kinder, so a league-average adjustment gets the sign backwards. Glazer notes this differs from baseball, where some minor-league averages exceed the majors'.

The honest limitation is stated: the framework requires player overlap between the two leagues, and extending it to league pairs with little or no overlap "would require additional methodological development."

### A predictive metamodel for college football — 21/30

Coleman, *JSA* 11 (Jul 2025), [10.1177/22150218251365223](https://doi.org/10.1177/22150218251365223), CC BY-NC.

Only the third published attempt to identify the best *ensemble* of college football rating systems, after Fair & Oster (2007) and Coleman (2014). 29 systems, 5,925 games, 2016–24 with 2020 omitted; train/validate on 4,416 games (2016–22), test on 1,509 (2023–24).

Three methodological choices worth copying. **Predictors are projected victory margins, not rank differences** — which also folds in each system's own home-field treatment instead of a single global HFA dummy. **Selection is by cross-validated predicted SSE, not statistical significance**, via forward selection with six-fold season-wise holdout. And **coefficients are constrained non-negative**, sacrificing a little fit for a model that a non-specialist will trust.

The winning ensemble is five of the 29 — Dokter Entropy, Pi-Rate Bias, Keeper, ESPN FPI, Pigskin Index — with an in-sample R² of 0.451 and, notably, **none of the four systems that previous studies had selected**. Performance:

| | Validation (n=4,116) | Test (n=1,419) |
|---|---:|---:|
| Metamodel MAE | 12.6014 | **12.2572** |
| Opening line MAE | 12.5685 | 12.1663 |
| Closing line MAE | 12.4598 | 12.0550 |
| Metamodel accuracy | 74.59% | **74.14%** |
| Closing line accuracy | 74.78% | 73.93% |

So it does not beat the closing line on MAE, but it lands within a quarter-point of it and edges it on winner accuracy in the test years, and it is statistically significant in the presence of the opening line. **The opening-line comparison is the right one** and the paper argues why: ratings are built from information available immediately after the previous week, whereas the midweek and closing lines have absorbed everything since — including, plausibly, the published system predictions themselves.

### A causal approach for detecting team-level momentum in NBA games — 20/30

Weimer, Steinert-Threlkeld & Coltin, *JSA* 9 (2023), [10.3233/JSA-220592](https://doi.org/10.3233/JSA-220592), CC BY-NC.

A positive momentum result in a literature that mostly finds none, and it earns it with an identification strategy rather than a bigger model. **TV timeouts occur at fixed clock points, exogenous to the flow of play**, so they isolate the effect of a pause from the effect of a coach choosing to call one. Matched design, Poisson regression, dependent variable = points scored by the team on a run in the following three minutes.

| Run threshold | TV timeout coefficient | n |
|---|---:|---:|
| ≥ 6 points | −0.119\*\*\* (0.012) | 5,148 |
| ≥ 10 points | −0.123\*\*\* (0.036) | 576 |
| ≥ 15 points | −0.368\*\*\* (0.129) | **48** |

A TV timeout cuts the momentumed team's subsequent scoring by **11.2%**, roughly 50% more than an opposing substitution. Two controls do the interpretive work: the coefficient on run size is ~0 and insignificant, so **this is not mean reversion**; and the momentumed team substituting its own player costs ~16%, more than the timeout — which makes sense, since swapping a player means the team that had the momentum is no longer on the floor.

Read the ≥15 row with care: **n = 48**. The headline is the ≥6 row. The stated limitation is that timeouts permit non-substitution strategy changes (defensive assignments, a speech) that the design cannot observe, though the authors argue those should not be stronger during TV timeouts than during other stoppages, which form the control.

### mWAR: A Bayesian estimator of manager value — 20/30

Kahan, *JSA* 12 (May 2026), [10.1177/22150218261452597](https://doi.org/10.1177/22150218261452597), CC BY-NC. 80 references.

500+ managers across AL/NL seasons since 1901, with team performance measured against the record predicted by aggregate player WAR. The methodological discipline is the reason to read it, and it comes in two parts.

**A precondition test before any estimator is built.** Manager deviations from WAR-predicted records are compared against a *realistic simulated null* — how far teams would deviate with no manager decision-making at all. Only after clearing that does the paper proceed. The paper is explicit that this is the test Pythagorean-Expectation-based manager studies fail: they measure a residual and name it the manager without ever showing the residual is larger than chance.

**A decision rule instead of a point estimate.** A multilevel hierarchical model (team performance at level one, a manager-specific latent effect drawn from a population distribution at level two, MCMC) yields posteriors, and those are then read against a **region of practical equivalence** — here ±0.012 win probability, i.e. ±2 wins per 162 games. What gets reported per manager is the posterior mass outside the ROPE: the probability the manager's true value is practically consequential. Readers who prefer a different threshold can recompute it from the published posterior means and variances. The conclusion is that a substantial fraction of managers, current ones included, have moved winning percentage by ≥ ±0.012 over their careers.

### Predictions of european basketball match results with ML algorithms — 18/30

Lampis, Ntzoufras, Vassalos & Dimitriou, *JSA* 9 (2023), [10.3233/JSA-220639](https://doi.org/10.3233/JSA-220639), CC BY-NC.

A conventional bake-off — logistic regression, random forest, XGBoost, plus an ensemble — over 5,214 games from four European competitions (EuroLeague, EuroCup, Greek Basket League, Liga ACB), 2013–18, scored on Brier, accuracy and F1 across three scenarios (full season, mid-season, playoffs). The transferable part is not the algorithm ranking but the **feature construction**: Elo, PageRank and pi-rating features, with the rating-system parameters tuned per tournament on dedicated training data, and these lift the models materially over a team-name-only vanilla baseline.

The result worth remembering is where the lift *isn't*. The improvement is **smallest in the EuroLeague**, whose Brier-score gain is near zero, and **largest in the EuroCup**. The authors attribute this to competitive balance: the EuroLeague is uniformly top-class and therefore genuinely unpredictable, while the EuroCup mixes strong teams with teams not contesting the tournament seriously. Feature engineering buys the most in unbalanced leagues, which is a useful prior when deciding where to spend effort across a portfolio of competitions.

### Concurrent validity of computer-vision AI player tracking from broadcast footage — 15/30

Crang et al., *JSA* 12 (May 2026), [10.1177/22150218261445834](https://doi.org/10.1177/22150218261445834), **CC BY**.

Three commercial computer-vision providers measured against TRACAB Gen 5 multi-camera tracking on one match at the 2022 World Cup, across tactical, programme and camera-1 feeds at 720p and 1080p. Position RMSE **1.68 to 16.39 m**; speed RMSE **0.34 to 2.38 m·s⁻¹**; total distance mean bias **−1,745 m (−21.8%) to +1,945 m (+24.3%)**.

Low composite, high decision value. That distance-bias range spans 46 percentage points *between vendors on the same match*, which settles the question of whether broadcast-derived tracking is a commodity: it is not, and provider choice dominates. The practical guidance is concrete — **use a tactical feed**, which maximises player detection and therefore accuracy, and **resolution is not the constraint**: 720p and 1080p are both adequate given competent models. Reproducibility 3 because it is one match, the providers are anonymised, and the reference system is proprietary.

### How to assess leader capabilities: AI algorithms to evaluate NBA head coaches — 14/30, lowest of the batch

Kim & Lee, *JSA* 11 (Jul 2025), [10.1177/22150218251357538](https://doi.org/10.1177/22150218251357538), CC BY-NC.

24 seasons (1999–2023), 772 team-seasons. A model predicts each team's win differential from **prior-season** player statistics only, deliberately excluding coaching, and the gap between prediction and outcome is called the coach's marginal contribution. LightGBM is selected as the best of four learners.

The design is the standard coach-residual idea, and the problem is that **the residual is attributed to coaching by assumption**. Roster turnover, injuries, schedule, front-office moves and ordinary variance all live in the same gap, and the paper does not test the residual against a null. Put it directly beside mWAR above, which does exactly that test first and reports the null as a precondition — the two papers ask a near-identical question, and the difference in inferential care is the whole distance between 20/30 and 14/30. Two further notes: the reported margins run from −18 to +17 wins with a mean near zero, which is described as evidence of calibration but is equally consistent with a centred noise distribution; and **the abstract quotes LightGBM accuracy of 68.50% while Table 1 reports 67.25%** (with SVM tied at 67.25%), a discrepancy the extracted text does not reconcile.

### Closed access — metadata stub only

**Big data analytics for modeling scoring probability in basketball: The effect of shooting under high-pressure conditions.** Zuccolotto, Manisera & Sandri, *International Journal of Sports Science & Coaching* 13 (2017), [10.1177/1747954117737492](https://doi.org/10.1177/1747954117737492).

Alone in this batch, Crossref lists **no Creative Commons licence** for this paper. Per the repo's rule against committing licensed files, only the publisher abstract and bibliographic record are stored, at `md/library/journals/International Journal of Sports Science and Coaching/2017/…METADATA ONLY.md`. **Its 6/5/4 = 15 was assigned from the abstract alone** — the same lower-confidence class as the 8 scanned/slide-only PDFs noted in the Method section, and flagged as such in the CSV. The same group's *Measuring Sport Performances Under Pressure by Classification Trees* (composite 17) is already in the collection and covers the same programme without a subscription.

### Already in the collection

| Existing entry | DOI | Existing score |
|---|---|---|
| Beyond runs expectancy — Jim Albert | [10.3233/JSA-140001](https://doi.org/10.3233/JSA-140001) | 6 / 6 / 7 = 19 |

Also closed access (no CC licence), and already held as a PDF from before this batch.

### What the batch says as a set

Two pairs of papers in this batch ask the same question with different rigour, and the ranking gap between each pair is entirely about inferential discipline rather than data or technique. **Glazer (23) versus the naive league-average translation** she benchmarks against: same data, but a control group turns a directionally-wrong adjustment into a causal estimate. **mWAR (20) versus the NBA head-coach paper (14)**: both read a residual against a roster-based baseline, but one tests that residual against a simulated null before naming it, and one does not. If there is a single transferable lesson here, it is that in this literature **the control group and the null test are worth more than the model.**

## The arXiv roundup-routine backlog (added 2026-11-01)

**46 arXiv preprints** surfaced by the daily *Sports analytics weekly roundup* routine between 2026-09-07 and 2026-11-01. Each run pushed its own unmerged `claude/*` branch, so most papers were re-found and re-filed several times under different names and folders; this batch is the de-duplicated union (latest copy of each paper wins). Every arXiv id was checked against arxiv.org. Scores are the routine's own rubric scores, carried over unchanged. PDFs live in `library/preprints/arXiv/2026/` with a markdown copy of each in `md/library/preprints/arXiv/2026/` (machine-converted full text for most; a few are summaries or triage stubs only, so follow the arXiv link for the complete paper); the routine's dated roundups are in [`roundups/`](roundups/).

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [A Fairness Audit of the Duckworth-Lewis-Stern Method: Format-Specific and Gender-Differential Bias, with an Interpretable Calibration Layer for Cricket Target Revision](https://arxiv.org/abs/2609.04754) | cricket | 8 | 8 | 9 | 25/30 | First large-scale (8,150-match Cricsheet) empirical bias audit of DLS; finds a +6.13-run gender-differential miscalibration and ships DLS-Cal, a drop-in state-conditioned correction layer, plus a new Win-Flip Rate fairness metric, code, models, and audit dataset. |
| [Contact, Power, and Balls in Play: A Three-Rate Decomposition of Batting Average and the Disappearance of the .400 Hitter](https://arxiv.org/abs/2610.21836) | MLB | 7 | 8 | 10 | 25/30 | BA = c{h+(1-h)b}: contact rate (YoY r 0.86) and HR rate (0.74) are skills, BABIP is mostly noise (0.41); negative contact-power covariance explains the post-1941 absence of .400 hitters. Lahman-based. |
| [Quantifying and Predicting Pitch Sequence Effectiveness Using Visual Deception Metrics](https://arxiv.org/abs/2610.35714) | MLB | 7 | 7 | 9 | 23/30 | Angular-separation deception metrics (DAS/AAS) and residualized SwStr Lift from Statcast 2021-25. |
| [Comparing wins above replacement across baseball history](https://arxiv.org/abs/2610.39088) | MLB | 7 | 7 | 8 | 22/30 | iWAR from Retrosheet PBP; 21.8% lower same-season MAE vs bWAR/fWAR on 1,471 team-seasons; ridge beats neural net on franchise-pair forecasts. |
| [Dummy RAPM: Representing Low-Minute Players in Regularized Adjusted Plus-Minus](https://arxiv.org/abs/2608.19454) | NBA | 5 | 8 | 9 | 22/30 | Five indicator columns restore lineup information for excluded low-minute players; lowers held-out game-margin RMSE in 13 of 16 seasons (average reduction 0.042). |
| [ELASTIC: Trajectory-Based Synchronization of Event and Tracking Data in Soccer](https://arxiv.org/abs/2608.30227) | Soccer | 7 | 8 | 7 | 22/30 | Event-location-agnostic alignment of event and tracking streams via trajectory-derived candidate frames and Needleman-Wunsch matching, recovering ball receptions; public GitHub code and a public Sportec Open DFL benchmark, extended with proprietary Eredivisie data. |
| [The Calibration-Leverage Tradeoff in Exactly Solvable Win-Probability Models](https://arxiv.org/abs/2608.14696) | Cricket | 7 | 7 | 8 | 22/30 | Exact Markov/backward-induction T20 chase WP that is an exact martingale; shows miscalibration and ties leverage/WPA to it. |
| [The profit-bias identity in sports betting: bookmaker profit as the public's prediction error](https://arxiv.org/abs/2609.06739) | Betting | 8 | 7 | 7 | 22/30 | Derives a closed-form profit-bias identity generalizing Levitt (2004) into hold + price-shading x public-lean + bet-share/outcome covariance; on 1,139 MLB games pooled bias vanishes game-by-game (a Simpson's paradox) while bettors show uncorrected favorite bias. |
| [Learning Human Sports Motion Feasibility via Quantile Regression on Tracking Data](https://arxiv.org/abs/2610.36183) | Multi | 7 | 7 | 7 | 21/30 | Time-to-arrival as lower-quantile regression; MLP beats six physics baselines; transfers to basketball and one NFL game. Code: github.com/mguti97/TTA-Quantile. |
| [Possession-Level Player Impact in the Pre-Play-by-Play NBA Era: A Video-Reconstructed RAPM Database, 1984--1996](https://arxiv.org/abs/2605.24056) | NBA | 8 | 7 | 6 | 21/30 | First possession-level RAPM database for 1984-96 (2,179 games reconstructed so far). |
| [Quantifying Officiating Impact in the NBA: A Referee Impact Metric Analysis Using ESPN Win-Probability Data](https://arxiv.org/abs/2605.17845) | NBA | 6 | 7 | 8 | 21/30 | Aggregates win-probability swings around officiating events using ESPN WP data. |
| [Who Blocks Whom? Probabilistic Pass-Blocking Assignments for Evaluating Blockers and Pass Rushers in American Football](https://arxiv.org/abs/2609.33664) | NFL | 8 | 7 | 6 | 21/30 | Defensive-matchup HMM adapted to pass protection; continuous-time blocking credit, block-shed survival metrics. (Sept, 180-day context) |
| [Auditing Contextual Bias in Human Ball-Strike Calls Using KBO's Automated Umpiring Transition](https://arxiv.org/abs/2609.03786) | baseball | 8 | 7 | 5 | 20/30 | Uses the KBO's 2024 league-wide ABS rollout as a natural experiment: human umpires showed a -17.17pp strike-call effect at 0-2 counts and +6.61pp at 3-0 that vanished under automated calling, isolating count-pressure bias from other suspected effects (reputation, framing, home-context) that were weaker or non-significant. |
| [Beyond Expected Goals: A Probabilistic Framework for Shot Occurrences in Soccer](https://arxiv.org/abs/2512.00203) | Soccer | 8 | 7 | 5 | 20/30 | xG+ jointly models shot occurrence and shot quality at the possession level instead of conditioning on observed shots alone, fixing a known selection-bias flaw in expected-goals models and yielding a more stable player-skill signal. |
| [Beyond Match Results: Bayesian Mediation of Ability, Performance, and Winning in Professional Tennis](https://arxiv.org/abs/2610.21023) | Tennis | 7 | 6 | 7 | 20/30 | Bayesian mediation of ability -> in-match performance -> winning, with Bradley-Terry link. |
| [Concave Processes for Multi-Task Career Trajectories: Evaluating Aging Across Multiple Measures of NBA Performance](https://arxiv.org/abs/2609.33752) | NBA | 8 | 6 | 6 | 20/30 | Concave-process prior + shared latent embedding for aging curves across metrics; comparable-player retrieval. (Sept, 180-day context) |
| [From Metrics to Decisions in NBA Analytics: A Critical Integrative Review and Decision-Readiness Framework](https://arxiv.org/abs/2609.27245) | NBA | 5 | 8 | 7 | 20/30 | Integrative review with six decision-readiness gates (point-in-time validity, uncertainty, portability, feasibility, observability, evaluation). |
| [When the Strike Zone Becomes Algorithmic: Umpire Judgment and Player Challenge Decisions under AI Review](https://arxiv.org/abs/2609.25525) | MLB | 6 | 6 | 8 | 20/30 | MLB 2026 ABS challenge system: 4.11M called pitches 2015-26 + 8,447 challenges. Effective called boundary moved toward the automated zone; umpires adjust briefly after overturns; players leave many overturnable calls unchallenged. Statcast data (public). |
| [Who Gains When the Umpire Is a Machine? Evidence from the Automated Ball-Strike System (ABS)](https://arxiv.org/abs/2610.27576) | MLB/KBO | 8 | 7 | 5 | 20/30 | KBO 2024 automated ball-strike rollout, 1M+ pitches 2021-26: separates removed discretion (count effects, framing, star-batter edge, a few runs per player-season) from new zone geometry (more strikes for tall batters; PA effects near zero); pitchers adapted by throwing higher, batters did not. [PDF held] Scored from full-text skim. |
| [A Markov Chain Approach to Modeling Rugby Union](https://arxiv.org/abs/2610.04813) | rugby | 6 | 7 | 6 | 19/30 | Markov chain over score difference, time and pitch location for Rugby Union; calibrated win probability and expected points from any state. |
| [Credit Attribution in Timestamped Soccer Networks Using Multivariate Hawkes Processes](https://arxiv.org/abs/2610.12775) | Soccer | 7 | 6 | 6 | 19/30 | Multivariate Hawkes processes over pass/shot sequences to credit buildup beyond the final pass. |
| [Efficient Frontier Optimization of NBA Shot Selection Using Markov Reward Processes](https://arxiv.org/abs/2607.02933) | NBA | 6 | 6 | 7 | 19/30 | Possession-level Markov reward process with mean-variance shot allocation and defense response cost. |
| [Hierarchical Bayesian Joint Modeling of Athlete Performance Trajectories and Latent Peak Ages](https://arxiv.org/abs/2610.35473) | Multi | 7 | 6 | 6 | 19/30 | Hierarchical Bayesian joint model linking noisy performance trajectories to a latent peak-age regression. |
| [Mapping Academic Sports Analytics: A Content Analysis of JQAS and JSA](https://arxiv.org/abs/2610.32354) | Multi | 6 | 7 | 6 | 19/30 | Classifies ~700 JQAS/JSA papers 2005-2024 by sport, method and research area; directly relevant to this repo's corpus coverage. |
| [The Traveling Tournament Problem: An Overview](https://arxiv.org/abs/2609.03612) | multi | 4 | 7 | 8 | 19/30 | 25-year literature survey of the canonical sports-scheduling optimization problem (MLB travel-minimizing round robins) by, among others, Michael Trick himself; succeeds and continues validating his original RobinX lower/upper-bound benchmark repository rather than merely describing it. |
| [The efficacy-competitiveness frontier in the Swiss system](https://arxiv.org/abs/2610.01997) | Other | 6 | 5 | 8 | 19/30 | Simulation of Swiss-system chess team tournaments: more rounds improve efficacy but raise the chance of a stakeless last round; board points beat match points alone. Relevant to esports Swiss formats. |
| [The life and death of football team runs: survival of collective modes shapes Lévy-like transport](https://arxiv.org/abs/2609.15541) | Soccer | 6 | 4 | 9 | 19/30 | Decomposes player displacement into centroid translation vs in-formation motion on public SoccerMon GPS (Toppserien); survival analysis of centroid-run lifetimes. |
| [Unified Pitch Graphs for Diagnosing Pitching Strategy](https://arxiv.org/abs/2609.03810) | MLB | 7 | 6 | 6 | 19/30 | Hierarchical multi-resolution graph representation of individual MLB pitches (3.94M Statcast pitches, 2021-2026) with support-adaptive backoff that lifts held-out path coverage from 18.9% to 94.9% and localizes pitching-strategy shifts invisible to discrete pitch-mix models. |
| [On the fairness of single round-robin tournaments: Evidence from European football](https://arxiv.org/abs/2610.21296) | Soccer | 5 | 5 | 8 | 18/30 | Elo-based strength-of-schedule metric; finds no significant SoS effect on points in single round-robin sub-tournaments. |
| [Throwing4: Phase-Aware Pose Modeling for Throw-Distance Prediction in Elite Athletics](https://arxiv.org/abs/2610.16383) | Athletics | 6 | 4 | 8 | 18/30 | 500 broadcast throwing clips (javelin, discus, hammer, shot put) with 2D pose, phase labels and official distances; phase-conditioned encoders reduce distance-prediction error across graph pose backbones. Dataset on GitHub. No PDF held. |
| [Zero-Shot Multimodal Event Spotting in Soccer Broadcasts](https://arxiv.org/abs/2610.37583) | Soccer | 6 | 6 | 6 | 18/30 | Zero-shot LMM event spotting (72.0% F1@5s on 130 events, 3 matches) with storyboard input cutting inference cost 72%; small evaluation. |
| [FromPitch2Board: Benchmarking LLM Agents in Long-Horizon Football Management](https://arxiv.org/abs/2609.34710) | Soccer | 6 | 3 | 8 | 17/30 | Deterministic football-management simulator benchmark isolating model, scaffold, responsibility scope and horizon effects for LLM agents. |
| [SambaGraph: Action-Reaction Spatio-Temporal Graphs for Soccer Tactical Response Modeling](https://arxiv.org/abs/2609.25569) | Soccer | 7 | 5 | 5 | 17/30 | Benchmark of 4,070 action-centered 23-node graph episodes from the 2022 World Cup with code released; built on PFF FC Enhanced data, so the underlying data is not freely redistributable. |
| [AI Soccer Analyst: Stage-Aware and Verifiable Human-AI Collaboration for Soccer Data Analysis](https://arxiv.org/abs/2609.11224) | Soccer | 6 | 5 | 5 | 16/30 | Mixed-initiative LLM analyst with six revisable stages on public Wyscout 2017; 16-participant study completed 33/48 tasks and participants rated verifiability favourably. Relevant to LLM-driven sports-data tooling (sdv-docs MCP). |
| [Does 3D Pose Improve Action Valuation in Football? An Empirical Study of Pose Representations and Learning Objectives](https://arxiv.org/abs/2610.38308) | Soccer | 7 | 5 | 4 | 16/30 | Honest negative result: 3D pose helped return prediction in 3 of 50 comparisons and hurt in 12; training objective (dropping action-prediction loss) mattered more; UCL tracking/pose data not public. |
| [Explaining Basketball Shot Classifications with Grad-CAM: An Investigation of Shortcut Reliance with Spatiotemporal Correlations](https://arxiv.org/abs/2610.33263) | NBA | 5 | 5 | 6 | 16/30 | Grad-CAM + blur-intervention audit of an R(2+1)D shot-outcome model; central blur 43.7% vs 69.3% baseline vs 50.9% random blur. Small audit. |
| [Hierarchical Possession-Aware Graph Pointer Network for Pass Receiver Selection](https://arxiv.org/abs/2609.04803) | soccer | 6 | 5 | 5 | 16/30 | Graph + pointer-network architecture predicting a soccer passer's intended receiver from broadcast-style partial freeze-frame data (anonymous visible candidates only, no full trajectories); ablations support the graph-interaction, event-context, and dual-branch possession-history components. |
| [MoveBench: A Rubric-Based Benchmark for Evaluating Large Language Models in Sports and Health Coaching](https://arxiv.org/abs/2610.26185) | Other | 5 | 4 | 7 | 16/30 | Rubric-scored LLM benchmark for exercise safety, personalization and coaching quality; adjacent to performance science rather than game analytics. |
| [Revisiting Risky Tackle Detection with Vision Transformers](https://arxiv.org/abs/2609.35562) | NFL | 4 | 4 | 8 | 16/30 | ICPR 2026 reproducibility companion: ViViT on 733 practice-video clips (SATT-3 rubric); traces risky-class recall 0.667 / F1 0.588 to scripts and folds; brightness dominates the ablation. |
| [Automated Detection of Match Phases in Football from Spatio-Temporal Tracking Data Using Graph Neural Networks](https://arxiv.org/abs/2610.11571) | soccer | 6 | 6 | 3 | 15/30 | GNN-LSTM with Delaunay passing-lane graphs and SEAConv classifies seven match phases per second across 203 matches; beats XGBoost/LSTM by 4.6 macro-F1. |
| [Strategic Multi-Agent Learning for Interpretable Action Valuation of All Players in Football](https://arxiv.org/abs/2610.05961) | soccer | 8 | 4 | 3 | 15/30 | MPE-inspired multi-agent RL values on-ball, off-ball and defensive actions with interpretable EDMS states; 95 J1 League tracking matches. |
| [Unified Trajectory and 3D Pose Forecasting for Multi-Agent Sports Analysis](https://arxiv.org/abs/2610.30519) | soccer | 6 | 4 | 5 | 15/30 | Joint trajectory + 3D pose forecaster (socio-temporal factorized attention, per-joint loss reweighting, frequency-domain smoothing); state of the art on WorldPose (World Cup broadcast) and 3DPW, and corrects an evaluation bias from overlapping sequences. [PDF held] Scored from full-text skim. |
| [Event Detection in Table Tennis Videos using 2D Keypoints](https://arxiv.org/abs/2610.08286) | Table tennis | 5 | 3 | 6 | 14/30 | EventNet two-stage keypoint-transformer pipeline for frame-accurate ball-racket contact events; code released. |
| [A Statistical and Machine Learning Framework for Quantifying Offensive Impact in Professional Box Lacrosse](https://arxiv.org/abs/2609.06610) | lacrosse | 4 | 4 | 5 | 13/30 | xG and expected-assist attribution from 1,006 hand-annotated NLL shots; honest result: context adds ~1% log-loss over base rate. |
| [Economic resources, sporting efficiency and uncertainty: a global test on the 2026 FIFA World Cup](https://arxiv.org/abs/2610.28344) | Soccer | 4 | 3 | 6 | 13/30 | Applies an AFCON-2025 stochastic-optimization model to all 48 teams: GDP+population explain ~9% of single-tournament variance vs 33% for FIFA points; residual 'over/under-performers' not a structural efficiency estimate. |
| [TTNet - Multi-Task Deep Learning for Table Tennis Player Analysis with Smart Racket](https://arxiv.org/abs/2610.07823) | Table tennis | 4 | 3 | 5 | 12/30 | Multitask CNN/ResNet/attention on six-axis smart-racket data (AI CUP 2025) predicting gender, hand, experience, skill. |

*Throwing4* (2610.16383) has a markdown copy only — no run saved its PDF.

## arXiv roundup 2026-11-02

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Can Event Detectors Leave the Broadcast Camera? Evidence from Tennis](https://arxiv.org/abs/2610.38042) | Tennis | 6 | 6 | 8 | 20/30 | Frame-level tennis bounce/hit benchmark (345 events, 8 clips): broadcast-trained spotters collapse off-broadcast (E2E-Spot bounce F1 0.130) while the pose+ball-track arbiter RallyArb holds >0.8. |
| [How exceptional was the Big Three era? Extremes and persistence in men's professional tennis](https://arxiv.org/abs/2608.27362) | Tennis | 7 | 5 | 7 | 19/30 | Bayesian dynamic Bradley-Terry on 197,926 matches (1968-2025): only Djokovic separates on peak strength; the Big Three anomaly is duration of joint dominance, plus a compressed upper tail 1990-2002. |
| [HoopMind: A Real-Time Neural Game-Tree System for Opponent-Aware Possession Planning](https://arxiv.org/abs/2608.29563) | NBA | 6 | 6 | 6 | 18/30 | Fuses five public sources into 4.23M shots/21 seasons (99.5-100% alignment), ShotNet MLP shot values + expectimax possession planner in a browser; two data pitfalls reported. |
| [Forecasting the Winner of a Live Tennis Match](https://arxiv.org/abs/2609.07617) | Tennis | 5 | 7 | 6 | 18/30 | Hybrid 'Trace' live win-probability model on 8,222 Grand Slam matches/1.5M points: 76.1/82.2/88.3% accuracy at 25/50/75% progress (test 2023-24). |
| [A 3D Pose-Based Ensemble Framework for Cricket Shot Classification and Automated Biomechanical Analysis](https://arxiv.org/abs/2609.26923) | Cricket | 5 | 5 | 5 | 15/30 | YOLO + MeTRAbs 3D pose (30 keypoints) and an ensemble classifier for four cricket shots at 97.68% accuracy, with joint-angle feedback vs expert batsmen. |
| [Perceiving and Predicting Dynamic Sports: Spatiotemporal Intelligence in Vision Models for Egocentric Tennis Video](https://arxiv.org/abs/2610.37619) | Tennis | 6 | 3 | 5 | 14/30 | Egocentric tennis dataset + seven prediction tasks (ball 0.54 m, contact time 0.14 s error); depth helps 3D ball localization; diffusion model for whole-body motion. |
| [Deep Learning Based Illegal Bowling Action Detection](https://arxiv.org/abs/2610.07223) | Cricket | 4 | 4 | 3 | 11/30 | Flags illegal bowling actions by elbow-angle change between shoulder and release frames (>15 deg threshold) on 62 videos of 11 bowlers. |

## arXiv roundup 2026-11-03

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Challenge or Pass? A Dynamic Policy for MLB's Automated Ball-Strike System](https://arxiv.org/abs/2610.39452) | MLB | 8 | 8 | 6 | 22/30 | Dynamic challenge policy for MLB's ABS: run-expectancy value of an overturn vs. cost of a lost challenge, Bayesian pitch-location perception model, dynamic programming over challenges remaining. |
| [Ranking by points and ordinal models](https://arxiv.org/abs/2608.23859) | Multi | 7 | 5 | 8 | 20/30 | Shows points-based league tables are sufficient statistics only for constant-sum rules under an adjacent-categories model; NHL and 3-point football fail the condition. |
| [Towards Comprehensive Basketball Understanding](https://arxiv.org/abs/2608.23435) | NBA | 7 | 6 | 5 | 18/30 | BasketballBench: 7,980 questions over 2025-26 NBA play-by-play, rosters and 2,501 broadcast clips, plus a tool-composing BasketballSkills agent; MLLMs struggle on multi-skill questions. |
| [SoccerNet-FoulRet: Retrieving Semantically Similar Soccer Foul Videos](https://arxiv.org/abs/2610.09742) | Soccer | 6 | 4 | 6 | 16/30 | SoccerNet-FoulRet: semantic foul-retrieval benchmark (693 human-verified queries from SoccerNet-MVFoul); zero-shot embedders remain weak, relevance defined by refereeing interpretation. |
| [BMASH: Ball-Motion-Aware Soccer Header Spotting](https://arxiv.org/abs/2609.39300) | Soccer | 5 | 4 | 5 | 14/30 | BMASH fuses Video Swin action features with ball-presence/motion features to spot headers in broadcast video, with game-level splits; relevant to head-impact monitoring. |
| [Field Converter: Geometry-Initialized Temporal Residual Refinement for World-Grounded Player Pose Estimation from Soccer Broadcasts](https://arxiv.org/abs/2609.10498) | Soccer | 6 | 4 | 4 | 14/30 | Field Converter: ray-ground-intersection root init plus temporal residual (TCN) refinement cuts root error 49 cm to 10 cm for world-grounded 3D player pose from calibrated soccer broadcasts. |
| [Multimodal Injury Risk Prediction in Tennis](https://arxiv.org/abs/2608.25126) | Tennis | 4 | 4 | 3 | 11/30 | PART: multimodal readiness/injury-risk framework for tennis from physiological and wearable data on nine collegiate players; very small sample. |

## arXiv roundup 2026-11-04

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Identifying the determinants of soccer coach turnover by competing risks models: a case study on Italian League Serie A](https://arxiv.org/abs/2611.04572) | Soccer | 6 | 6 | 5 | 17/30 | Competing-risks (cause-specific Cox, LASSO, Random Survival Forests) model of Serie A head-coach exits 2010-2019; recent performance (points/match) drives sacking, personal traits matter little once performance is controlled. |
| [Beyond the Federer paradox in tennis](https://arxiv.org/abs/2611.03702) | Tennis | 7 | 6 | 8 | 21/30 | Winning with fewer points (Federer: 80% of matches on 54% of points) follows from hierarchical scoring plus crucial-point leverage; amplification is set by points per match; 4.7% of ATP 1991-2025 matches were won with fewer points, more than an iid-points model predicts. |
| [Economic resources, sporting efficiency and uncertainty: a stochastic optimization model of football performance in Africa](https://arxiv.org/abs/2610.06967) | Soccer | 5 | 3 | 4 | 12/30 | HJB stochastic-control model of national football performance with latent efficiency SDE and investment control; relates to SFA/DEA; mostly theoretical. |

## arXiv roundup 2026-11-05

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [GM League Arena: An Interactive Long-Horizon Task Benchmark Based on Professional Sports League Management](https://arxiv.org/abs/2611.05147) | Multi | 6 | 4 | 5 | 15/30 | GM Bench: LLM-agent benchmark simulating multi-season roster/finance management across four sports with salary caps, player demands and a market; LLM-eval oriented, light on analytics. |
| [Graph-to-Grid (G2G): Continuous-Coordinate Feature Painting for Soccer Pass Surfaces](https://arxiv.org/abs/2609.24040) | Soccer | 6 | 5 | 4 | 15/30 | Bilinearly scatters per-player features onto the pitch grid at measured coordinates so the pass-surface loss trains the player encoder end to end; ablation of the graph-to-grid interface for pass success/selection/value surfaces. |
| [Context-adjusted Player Evaluation for Twenty20 Cricket](https://arxiv.org/abs/2608.18020) | Cricket | 7 | 7 | 7 | 21/30 | Reproducible runs-above-expected framework for T20 batters/bowlers: multiplicative log-linear context model (conditional Poisson MLE, backfitting, empirical-Bayes shrinkage) giving one interpretable runs scale. |
| [Longitudinal Bayesian networks for assessing team performance in the National Basketball Association](https://arxiv.org/abs/2608.09824) | NBA | 6 | 6 | 6 | 18/30 | Static, autoregressive dynamic and further longitudinal Bayesian-network variants treating team box-score variables as stochastic processes across games. |
| [A Bayesian bivariate conditional Poisson regression for goal dependence in the English Premier League](https://arxiv.org/abs/2608.07168) | Soccer | 6 | 6 | 7 | 19/30 | Bayesian bivariate conditional Poisson model capturing home/away goal dependence (incl. negative) beyond independent-Poisson/Dixon-Coles; fit on EPL results with match covariates. |
| [Regional advantage in rugby sevens: Is there a home effect when nobody is home?](https://arxiv.org/abs/2608.16312) | Rugby | 6 | 5 | 6 | 17/30 | 2,672 World Rugby Sevens matches 2016-2025: continuous geographic/temporal/cultural proximity to host replaces binary home flag; finds a regional differential even without formal home teams. |

## arXiv roundup 2026-11-09

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Competitive Balance Beyond Standings: Bayesian Inference for Latent Tiers and Structural Heterogeneity](https://arxiv.org/abs/2611.08856) | Multi | 7 | 6 | 6 | 19/30 | Bradley-Terry model with an inferred number of latent competitive tiers plus a [0,1] structural balance parameter tied to tier separation; a standings-free alternative to HHI/Gini parity measures. |
| [Semantic Action Graph: A Shared Representation for Agent Grounding and Human Interpretation of Sports Highlights](https://arxiv.org/abs/2609.20768) | Multi | 6 | 4 | 3 | 13/30 | Closed-vocabulary event graph (performer/action/recipient/moment/state) that lets an LLM highlight agent and a viewer UI share one verifiable structure (SportSAGE probe); HCI-oriented, little analytics. |
| [Pre-game paired-comparison modeling of professional League of Legends map outcomes](https://arxiv.org/abs/2609.08060) | Esports | 6 | 6 | 6 | 18/30 | Calibrated pre-game win-probability logistic model (EWMA same-side form + ridge-shrunk Bradley-Terry strength + first-pick) vs REML/BLUP rival on 5,135 pro LoL maps; transferable walk-forward calibration recipe. |

## arXiv roundup 2026-11-10

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [When Should AI Overturn a Human Decision? Controversy at the 2026 World Cup and a $\sqrt{2/π}$ Solution](https://arxiv.org/abs/2611.11819) | Soccer | 7 | 5 | 6 | 18/30 | ML rule for when a VAR measurement should overturn a referee's offside call: reversal threshold sqrt(2/pi)*sigma_AI^2/sigma_H under Gaussian errors; closed-form, calibratable, generalizes to any human-call + AI-measurement setting. |
| [Match forecasts in UEFA club competitions: Elo ratings versus Transfermarkt valuations](https://arxiv.org/abs/2609.21674) | Soccer | 5 | 6 | 7 | 18/30 | Elo and Transfermarkt values give near-identical out-of-sample accuracy on 2020/21-2024/25 UCL/UEL matches; combining helps modestly; Elo-based seeding is near-optimal. |

## arXiv roundup 2026-11-11

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Modeling the Joint Distribution of Box Score Statistics: A Gaussian Copula Approach](https://arxiv.org/abs/2611.10152) | NBA | 6 | 8 | 8 | 22/30 | Per-player Gaussian copula over points/rebounds/assists gives joint threshold (parlay/PRA prop) probabilities; matches or beats independence and empirical-frequency baselines over ~22k player-games, with big gains at high joint thresholds. |
| [How much can a human being lift? A Bayesian latent capability model for Olympic weightlifting](https://arxiv.org/abs/2611.14032) | Weightlifting | 8 | 6 | 7 | 21/30 | Latent maximal-capability model for Olympic weightlifting: every attempt is a trial of an unobserved daily max (extreme-value mixture + athlete random effect) on 117,892 attempts 2017-2026; men's ceiling only 1-3% above current bests, women's 12-16%; record books overstate ceilings. |
| [When Do Sports Leagues Stop Being Competitive? Bayesian Detection of Competitive-Balance Eras from Match-Level Data](https://arxiv.org/abs/2611.07335) | Soccer | 7 | 6 | 6 | 19/30 | Bayesian graph-fused-l1 ability model with recurring competitive-balance regimes and exact-tie rank tiers; EPL 25 seasons show a stratification shift from 2005/06 (2010/11 the only reversion); model-based alternative to standings parity indices. |
| [Detecting Common Golfing Faults Using AI and Video-Derived Biomechanical Features](https://arxiv.org/abs/2611.11515) | Golf | 6 | 7 | 6 | 19/30 | Markerless phone-video golf-swing fault detector: pose + clubhead tracking in a body frame feeding shallow boosted trees on coach-style biomechanical features; ROC-AUC 0.975 (over-the-top) and 0.911 (early extension) on ~150 public swings; interpretable by design. |
| [SRA: Spatial Reasoning Adapter via Evolving Social Interaction Graphs for Trajectory Prediction](https://arxiv.org/abs/2611.10506) | Multi | 6 | 4 | 7 | 17/30 | SRA: plug-in graph-denoiser adapter that re-reads interactions on the evolving predicted future inside diffusion/flow trajectory predictors; ~6-7% ADE/FDE gains on NBA, soccer and NFL tracking benchmarks; code released. |
| [The maximum concentration of results in incomplete round-robin tournaments](https://arxiv.org/abs/2611.01750) | Multi | 6 | 4 | 6 | 16/30 | Bounds on maximum Herfindahl-Hirschman Index for incomplete (pot-based, Swiss-style) round-robin tournaments: lower bound from independent groups, upper from bipartite schedules; computing it is hard even for UCL-like structures; needed to normalize HHI balance metrics. |

## arXiv roundup 2026-11-12

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Imputing Missing Data in Longitudinal Life-Logging Athlete Data](https://arxiv.org/abs/2610.41226) | Sports science | 6 | 7 | 7 | 20/30 | Six imputation methods benchmarked on 7 athlete self-tracking datasets (231 people incl. PMData, SoccerMon), 4 missingness mechanisms, 10-80% missing: PAIN best point-wise, BRITS/GRU-D/GRIN better at preserving temporal and multivariate structure; pick by analytical goal. |
| [The Athlete as a Scientist of One: Agentic Bayesian Experimental Design for Individualized Physiology from Consumer Wearables](https://arxiv.org/abs/2610.40370) | Cycling | 7 | 5 | 6 | 18/30 | EpiCoach: LLM agent doing auditable N-of-1 science on one mountain biker with an evidence-gated prediction registry and an HR/fitness-fatigue/descending-skill digital twin; twin beats forecasters on HR but not segment time; registry and protocol released. |
| [A Resource Allocation Tournament](https://arxiv.org/abs/2610.31418) | Multi | 6 | 3 | 6 | 15/30 | Round-robin Blotto contest with budgets pre-allocated across every match: closed-form equilibria for 3 players, Blotto-type equilibria under total points for 4+, best-response dynamics for winner-takes-all; a formal model of rotation/resting across a fixture list. |

## arXiv roundup 2026-11-13

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [A Modified Glicko Model for Rating Soccer Clubs and National Teams Worldwide](https://arxiv.org/abs/2611.15378) | Soccer | 7 | 8 | 9 | 24/30 | Glicko with order effects, strength-dependent draws, goal adjustment and non-inflating promotion/relegation; one worldwide scale for 1.2M club and 12.6k national-team matches; beats Elo, ties score-matrix models, wins cross-league/cross-confederation; data and code public. |
| [One Hierarchy, Many Sports: Hierarchy-Aligned Multi-Task Learning for Next-Shot Prediction](https://arxiv.org/abs/2611.15529) | Racket sports | 6 | 5 | 7 | 18/30 | MT-HTA: shot-rally-scoring-unit hierarchical multi-task Transformer for next-shot attributes in table tennis, badminton and tennis; best mean task-averaged F1 on 4 datasets; code released. |
| [Clustering professional football players using Gaussian mixture models: A case study of the English Premier League 2024/25](https://arxiv.org/abs/2611.17024) | Soccer | 4 | 7 | 6 | 17/30 | GMM on PCA of 314 EPL outfield players: 7 archetypes with soft memberships that quantify role hybridity; simple baseline for recruitment role tagging. |

## arXiv roundup 2026-11-14

No new papers. The arXiv API's newest sports submissions (2026-11-08 → 11-12) are all already in the library, and the 11-13 submissions are not announced until 2026-11-15/16. See `roundups/2026-11-14.md`.

## arXiv roundup 2026-11-15

No new papers. All sports submissions dated 2026-11-08 → 11-15 in the arXiv API are already in the library; the 11-13 submissions are announced the evening of 2026-11-15 (ET). See `roundups/2026-11-15.md`.

## arXiv roundup 2026-11-16

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Match classification in the last round of four-team round-robin tournaments](https://arxiv.org/abs/2605.25610) | Soccer | 6 | 6 | 6 | 18/30 | First head-to-head of deterministic vs probabilistic last-round match classification (World Cup groups); all 6 probabilistic types occurred in 2018; for 2026, 48 teams hurt balance, best-third qualification helps (antagonistic → offensive matches), head-to-head tie-breakers hurt. v3 revision announced 2026-11-15; first saved now. |

## arXiv roundup 2026-11-17

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Who is who: injury rates between players and within each player in professional team sports](https://arxiv.org/abs/2608.11228) | Multi (team sports) | 7 | 7 | 7 | 21/30 | Public match records for 22,573 players in nine sports. Usual injury rates differ about 1.83× between two random players. Simulations with no load effect still read heavy weeks as 1.05–2.19× riskier within a player's season, because injuries lower later load, so within-player load comparisons need a simulation check. Scripts and aggregated results are on Zenodo. v4 announced 2026-11-17; first saved now. |
| [Anomaly detection using surprisals](https://arxiv.org/abs/2603.09318) | Cricket (Test) / methods | 6 | 5 | 9 | 20/30 | Hyndman & Frazier score an anomaly as the tail probability of its surprisal (negative log density), using an empirical or GPD tail. It holds up under model mis-specification and catches low-density "inlier" anomalies; the Test-cricket batting data is one application. Code is in the R package `weird` and a reproducible repo. v2 announced 2026-11-17. |
| [Subarchetypal Analysis: A Semi-Supervised Framework for Archetypal Analysis](https://arxiv.org/abs/2611.19930) | NBA / Multi | 6 | 5 | 8 | 19/30 | Archetypes and archetypoids built only from chosen subsets, such as the DEA-efficient frontier. Applied to 2025–26 NBA totals, it gives an "efficient ideal" profile per position. R package `subarchetypes`. |
| [New rules, old habits: across seven team sports, each league keeps its own way of using the rules](https://arxiv.org/abs/2609.05584) | Multi (team sports) | 6 | 5 | 7 | 18/30 | 101 leagues in seven sports. When soccer moved from 3 to 5 substitutes, the 14 top leagues kept their usage order (ρ = 0.89). A prediction for 12 second tiers, written before their records were read, held (ρ = 0.73). Leagues kept their order in 4 of 8 other rule-change tests. Judge a rule change league by league. v2 announced 2026-11-16; first saved now. |

## arXiv roundup 2026-11-18

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Capturing Intransitive Dominance in Tennis Forecasting: A Graph Neural Network Approach](https://arxiv.org/abs/2510.20454) | Tennis | 7 | 6 | 6 | 19/30 | A directed, time-ordered "who beat whom" graph fed to a MagNet GNN, on about 40k top-tier ATP/WTA matches from tennis-data.co.uk (2012–2025). Alone it ties Weighted Elo (65.7%, Brier 0.214), but a forecast-encompassing test shows it carries information Elo lacks: the Elo+GNN blend beats Elo, most on A>B>C>A matchups. Accepted in IJF (2027). v3 announced 2026-11-11; first saved now. |
| [A market-initialised accelerated failure time model for in-play football forecasting](https://arxiv.org/abs/2605.16066) | Soccer | 6 | 7 | 5 | 18/30 | A Weibull AFT goal-arrival model whose team strengths are fit to Betfair kick-off 1X2 and over/under prices, with cumulative shots (FBref) as a time-varying covariate. On 280 EPL matches it trails Betfair in-play prices (RPS 0.1325 vs 0.1281). A Poisson, a Cox process and a birth process with the same initialisation score about the same, so the market start, not the model family, carries the accuracy. Betting ROI is +1.0% with a CI that spans zero. v2, substantially revised, announced 2026-11-11; first saved now. |
| [Inference in a generalized Bradley-Terry model for paired comparisons with covariates and a growing number of subjects](https://arxiv.org/abs/2507.22472) | NBA / methods | 5 | 5 | 7 | 17/30 | Bradley–Terry with per-comparison covariates such as home/away. As the number of teams grows, the MLE is consistent and asymptotically normal, but the covariate estimate carries an asymptotic bias that the team merits do not. Example: the 2018–19 NBA home effect is 0.45 (SE 0.065). Theory only, no code. v2 announced 2026-11-13; first saved now. |

## arXiv roundup 2026-11-19

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Training-free motion statistics match self-supervised behavior encoders](https://arxiv.org/abs/2611.24792) | Basketball (synthetic) / tracking methods | 6 | 5 | 7 | 18/30 | Generic per-frame movement measurements, summarised over short fixed windows and reduced by PCA, are compared with self-supervised behavior encoders (BAMS, hBehaveMAE) under a preregistered protocol: frozen representations of equal size, one shared classifier. The hand-built features win on mice (CalMS21 85.8 vs 82.4 macro F1; MABe22 +3.4, 95% CI +2.1 to +4.7), on flies, and on Shot7M2, a simulated basketball player (68.8 vs 64.7). hBehaveMAE still leads on the shortest movements. Lesson for tracking-data embeddings: report a hand-built baseline. Code promised with the conference version. Announced 2026-11-19. |
| [Bayesian Computation of Copula-based Multivariate Models with an Application to Doping Detection](https://arxiv.org/abs/2611.24801) | Anti-doping (multi-sport) | 6 | 5 | 3 | 14/30 | A copula extension of the Athlete Biological Passport's ADAPTIVE model (haemoglobin + OFF-score), fit two ways. The joint MCMC is about 9× faster (17 s vs 159 s at n=500) and calibrates the dependence better; the two-step Bayesian IFM protects the margins when the copula is misspecified. On NADO Italia profiles (23 athletes, 223 samples, not public), both flag 85–86% of samples from court-ruling doping cases. No code. Announced 2026-11-19. |

## arXiv roundup 2026-11-20

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [MyoChallenge 2025: A New Benchmark for Human Athletic Intelligence](https://arxiv.org/abs/2605.15650) | Table tennis / Soccer (simulated biomechanics) | 7 | 3 | 9 | 19/30 | The NeurIPS 2025 MyoSuite challenge had two muscle-driven tracks: a table-tennis rally (arm, hand and trunk) and a penalty kick (legs and trunk, 290 muscles). About 70 teams made 560+ submissions. Off-the-shelf PPO/SAC succeed 0–2% of the time. The table-tennis winner reached 64% in phase 2. Only one soccer team beat the baselines, and it did so by fine-tuning an existing gait-imitation policy (KINESIS) rather than training from scratch. The environments and the winners' code are public. v2 announced 2026-11-19; first saved now. |
| [SpecFlow: Flow Matching in the Acceleration Spectrum for Multi-Agent Trajectory Forecasting](https://arxiv.org/abs/2611.26390) | NBA (SportVU tracking) / trajectory methods | 6 | 4 | 6 | 16/30 | Flow matching generates the DCT spectrum of future accelerations, which is integrated to velocity and position from the last observed state; an endpoint predictor picks a destination from observed context only. On NBA SportVU (all 11 entities jointly, best-of-20) it reaches 0.69/0.86 m at 4 s, the lowest ADE and a tied-best FDE, but the ranking against IAD and MoFlow changes by horizon. Per-scene latency on NBA drops from 17.55 to 3.68 ms. Best-of-20 metrics reward diversity, not one usable forecast. Code promised. Announced 2026-11-20. |

## arXiv roundup 2026-11-21

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Volley3D: Unified 3D Full-Sequence Reconstruction from Monocular Broadcasts](https://arxiv.org/abs/2610.38358) | Volleyball (broadcast tracking) | 7 | 4 | 5 | 16/30 | A training-free (no 3D supervision) pipeline that lifts single-camera volleyball broadcasts to 3D. Pose-based jump spotting with Newtonian interpolation fixes the depth drift that ground-plane homography gives airborne players (court-depth MAE 1.05 → 0.23 m). A TCN cuts 2D ball tracks into sub-trajectories between contacts (F1 0.898 at a 1-frame tolerance on TrackNetV3 detections), and drag-aware ballistics anchored to reconstructed 3D hands give 0.27 m 3D RMSE against MonoTrack's 1.56 m. The 3D check covers only 10 triangulated rallies from VolliQ's static four-camera rig, so the full broadcast path has no 3D ground truth yet. Annotations are promised; no code. Announced 2026-10-28; missed by earlier sweeps and first saved now. |

## arXiv roundup 2026-11-22

No new papers. No arXiv announcement on weekends, so the newest announced sports submissions (2026-11-19) were swept on 11-20/11-21. All 80 recent sports-keyword submissions back to 2026-10-05 are already in the library or were judged off-topic. See `roundups/2026-11-22.md`.

## arXiv roundup 2026-11-23

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [The Science and Mythology of Sports Rankings: Evaluating the methods, assumptions, and attributes used to rank NCAA teams](https://arxiv.org/abs/2611.27886) | NCAA multi-sport (lacrosse focus) / ranking systems | 4 | 6 | 4 | 14/30 | A conceptual framework from the former Laxpower operator, written with the NCAA MD1 lacrosse ranking committee. It treats prediction, retrospective evaluation, selection and seeding as separate tasks, and lists 25 attributes in four clusters for judging RPI/NPI/NET-style systems by what they are meant to do. Table 2 compares nine D-I sports on schedule density and connectivity, but the connectivity values are qualitative estimates. No model, data or code. Announced 2026-11-22. |

## arXiv roundup 2026-11-24

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [AI-Assisted Decision Support for Formula 1 Pit-Stop Strategy: Deep Reinforcement Learning and Mathematical Programming](https://arxiv.org/abs/2611.26909) | Formula 1 (race strategy) | 6 | 7 | 8 | 21/30 | A race simulator fit to FastF1/OpenF1 data (2021–2024: tire degradation, driver form, overtaking, yellow flags, rivals' pit behaviour) trains five DRL agents, compared with a quadratic MIP that is exact for a deterministic single-driver race. Against a full stochastic grid, only PPO and Recurrent PPO beat the QMIP on average over eight 2024 circuits (PPO +0.33 positions simulated, +0.49 on race replays), and on replay PPO finishes 0.66 places ahead of the drivers' actual strategies. The look-ahead tool shows the outcome distribution of each pit choice. Rivals follow behavioural models, not strategic ones. Data and code on Zenodo. Announced 2026-11-20; missed by earlier sweeps and first saved now. |
| [X-AQA: Unifying Action Quality Assessment with Multimodal Large Language Models and Multi-Domain Learning](https://arxiv.org/abs/2611.28548) | Multi (diving, skating, gymnastics, badminton, cricket) / video AQA | 6 | 4 | 7 | 17/30 | 22 action-quality datasets (35% competitive sports) recast as question answering with official scoring rules in the prompt, used to LoRA-tune Qwen3.5-9B. It beats open MLLMs and GPT-6.1 Sol in-distribution (SRCC 0.607 vs 0.465), but on MTL-AQA diving it reaches 0.886 SRCC while specialist models reach about 0.96. Multi-domain training lifts held-out SRCC from 0.107 to 0.244, still weak. A generalist judging baseline, not a replacement for sport-specific scorers. Data and model on Hugging Face. Announced 2026-11-23. |

## arXiv roundup 2026-11-25

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [SoccerNarrate: Event-Grounded Streaming Soccer Commentary with Macro-Window Preference Alignment](https://arxiv.org/abs/2611.32153) | Soccer / broadcast video commentary | 5 | 4 | 7 | 16/30 | A time-anchored commentary corpus from 436 SoccerNet full matches (391 train / 45 test) trains a Qwen2.5-VL-7B streaming model with macro-window preference alignment, using event-mismatched human commentary as the hard negatives. Event F1 over 14 classes (class-averaged / overall) rises from 30.0/35.3 to 46.9/54.4 against a fine-tuned StreamingVLM, with higher precision than offline clip models. A new event-entailment benchmark comes with it. The model still makes up background facts after context eviction. Code and models on GitHub; SoccerNet video under NDA. Announced 2026-11-25. |
| [StreamCoach: Proactive Sports Coaching via Continuous Visual Reasoning](https://arxiv.org/abs/2611.32281) | Multi (basketball, soccer, bouldering) / streaming coaching | 6 | 4 | 5 | 15/30 | EE4D-Stream re-annotates 1,213 Ego-Exo4D sequences (about 15 h) into 51,596 LLM-extracted, time-localised coaching claims (spot audit: 94.8% polarity agreement). A streaming video-LM with an evidence-gated speak token, trained by RL on timing and content, ranks first on eight metrics against 11 baselines, including +53.6% Speak F1 over Claude Opus 5.5. It still trails baselines given the true feedback times on BERTScore. Labels are LLM-derived; no code link. Announced 2026-11-25. |

## arXiv roundup 2026-11-26

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Who Fills the Gap? Role Similarity and Teammates' Minutes When NBA Players Are Ruled Out](https://arxiv.org/abs/2611.34688) | NBA / availability and minutes | 6 | 7 | 8 | 21/30 | 2,441 team-games (2023-24 to 2025-26) with a core player ruled out on the official injury report at least 6 h before tip. Within a game, one within-case SD more role similarity to the absent set (3PA, assists, rebounds per minute) goes with about 0.63 more minutes, replicated in two earlier seasons. The association does not measurably reduce minute-forecast error, and role coverage shows no consistent link to team output or margin. Public inputs (ESPN summaries, injury-report PDFs); code, a SHA-256 source manifest and derived tables released; 2026-27 replication pre-registered on OSF. Announced 2026-11-26. |
| [Shooting for Fit: Risk-Averse Stochastic Roster Construction from Bayesian Shot-Pattern Models](https://arxiv.org/abs/2611.33820) | NBA / roster construction | 7 | 7 | 6 | 20/30 | A Bayesian shot-pattern model on nba_api pbp and shot locations (25 zone x movement cells, seven roles) estimates how teammates shift each player's shot mix and efficiency, and feeds a risk-averse two-stage stochastic MIP under the CBA salary rules. On 240 team-offseasons plus two frozen held-out seasons, compatibility-aware plans pick different rosters and would move a league-average offense to about sixth; flexible minutes absorb most role uncertainty. Public data, no code link. Announced 2026-11-26. |
| [Sports Agent: A Self-Evolving System for Conversational Data Analytics](https://arxiv.org/abs/2611.33700) | Multi / LLM text-to-SQL | 5 | 4 | 2 | 11/30 | Alibaba's production sports QA agent: an agentic Qwen3.6-35B-A3B SQL model, a planning harness and a feedback engine that turns failures into synthetic training data and bounded prompt/skill updates. Beats Qwen3.8-Max at about 3x the inference efficiency; in production +10.5 points factual correctness and -41.3% latency. Proprietary database, no benchmark or weights released. Announced 2026-11-26. |

## arXiv roundup 2026-11-27

No new papers. arXiv skipped the Thanksgiving mailing (the listings still show 2026-11-26), so the newest announced sports submissions (2026-11-25) were swept yesterday. All 200 recent sports-keyword submissions back to 2026-11-20 are already in the library or were judged off-topic. See `roundups/2026-11-27.md`.

## arXiv roundup 2026-11-30

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [The Goal Attractor: A Model and Test for Match-Level End Asymmetry in Association Football](https://arxiv.org/abs/2611.34969) | Soccer / match-level shot asymmetry | 6 | 4 | 9 | 19/30 | Recovers physical ends from direction-normalised StatsBomb events via the half-time switch and tests each match's end split as a beta-binomial. In 1,550 matches (five leagues, 2015/16) the busier goal gets 59.8% of shots vs 58.2% by chance (overdispersion 1.40, CI 1.31–1.49), replicated in four leagues; a persistent end effect is rejected and the tilt is not predictable within a match. Open data and a script that reproduces every table. Submitted 2026-10-15, announced 2026-11-30. |
| [What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling](https://arxiv.org/abs/2611.35059) | Tennis / next-shot prediction | 5 | 6 | 6 | 17/30 | On 4.62M Match Charting Project shots (5,568 men's matches, 2010–2026), most of the value of rally history sits in the last four contacts. HITinnes (phase-dependent conditional factors, partial-label learning, exact marginals) cuts Macro-NLL 2.96% vs independent heads and beats Markov and neural baselines. Public data, no code. Announced 2026-11-30. |
| [Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting](https://arxiv.org/abs/2611.36455) | Multi (NBA, NFL, soccer) / trajectory forecasting | 6 | 4 | 6 | 16/30 | Each sampled future forms its own hypergraph groups during flow-matching generation, trained by a label-free hyperedge winner-take-all loss. NBA SportVU min20 ADE/FDE 0.67/0.84 (3.7%/4.1% below MoFlow, group errors −6%); NFL −2.1%, SoccerTrack −11.7%. Public benchmarks, project page, no code yet. Announced 2026-11-30. |
| [Explainable AI for Olympic Medal Prediction: A Two-Level Framework for Temporal Generalization and Sport-Specific Advantage](https://arxiv.org/abs/2611.37081) | Olympics / national medal forecasting | 4 | 5 | 5 | 14/30 | ICONIP 2026. National attainment/accumulation plus NOC × Games × sport models on 17 Summer Games and World Bank WDI, validated on withheld Paris 2024: RMSE 2.66 medals (−18.3% vs persistence), sport-level AP 0.78 vs 0.52; SHAP finds delegation size and sport history dominate. No code. Announced 2026-11-30. |

## arXiv roundup 2026-12-01

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Missed Fouls under Selective Review: What the NBA's Last Two Minute Reports Identify](https://arxiv.org/abs/2611.39689) | NBA / officiating, Last Two Minute reports | 7 | 5 | 8 | 20/30 | Pairs the NBA's Last Two Minute reports with 2015-16 public SportVU tracking (223 games, 170 listed missed calls) and treats the reports' selective listing of non-calls as a missing-data problem: report counts alone cap the share of true fouls called at about 78% (0.777 [0.744, 0.806]); if every missed foul is listed, the call propensity rises with a pre-whistle geometry score (logit slope 0.390); a pre-registered test (OSF sr243) finds the score does not separate listed missed fouls from correct non-calls (AUC 0.469). Completeness enters only as bounds and tipping points. Announced 2026-12-01. |
| [Structural pressure networks and the collective resolution of high-pressing sequences in football](https://arxiv.org/abs/2611.39934) | Soccer / pressing | 7 | 7 | 6 | 20/30 | Builds a structural pressure network per high-press event (pressure on carrier and receivers, passing lanes, space, team shape) from StatsBomb 360 frames, fits an XGBoost success/failure/neither model on 1.2M pressing sequences in 9,220 matches, and averages success-minus-failure into an expected press value that correlates positively with xG difference per match in all 29 league-seasons; counterfactual moves of one presser show positional sensitivity. Licensed 360 data at scale, fitted models and code on GitHub with an open-data example. Announced 2026-12-01. |
| [Strength in Numbers: How Widely Shared Preferences Outweigh Stronger Ones in Football's Player Awards](https://arxiv.org/abs/2611.40013) | Soccer / award voting bias | 6 | 5 | 9 | 20/30 | On 16,091 published ballots from FIFA's men's and women's player awards (2010-2025, 32 contests) a rank-ordered model finds jurors boost compatriots (odds x3.7-13.1 per ranking step) and, more weakly, same-confederation players; yet replaying 40 contests with bonuses off, every changed winner comes from the regional bonus, and balancing regional blocs cuts the chance favoritism decides a tied race from 0.38 to 0.12 while barring compatriot votes does almost nothing. Coaches' national bias follows their job, not passport. Data and code on Zenodo. Announced 2026-12-01. |
| [MM-CleanJerk: A Synchronized Multimodal Wearable-IMU and Dual-View Video Dataset of Olympic Clean and Jerk Lifting with Phase Annotations](https://arxiv.org/abs/2611.41034) | Weightlifting / wearable IMU + video dataset | 5 | 4 | 8 | 17/30 | Dataset paper: 246 clean-and-jerk lifts (19 athletes, novice to national, Sri Lanka) with 26 synchronized 100 Hz IMUs and dual-view 30 fps video for 28 sets (median residual lag 31.2 ms), 12 events / 11 phases marked by three annotators (median SD 69.4 ms), plus consensus markers and loads. Released on Zenodo; a benchmark for phase-transition detection from wearables rather than a result. Announced 2026-12-01. |
| [Should They Shoot?](https://arxiv.org/abs/2611.41124) | Soccer / shot decision policy | 7 | 6 | 4 | 17/30 | Frames 'should he shoot?' as causal policy learning: CATE-based policies are unstable where shooting is rarely observed, so a behavioral-regularization term uses expert actions as a directional signal to stabilize the sign of the treatment-effect score in low-overlap states (its population minimizer is proportional to the behavior policy's log-odds). On simulations with known CATE and 2024-25 synchronized event+tracking data from six European leagues (GNN over spatio-temporal graphs), it is the only variant with DragonNet-level factual fit and a realistic shot rate and expert agreement. Proprietary tracking; code on GitHub. Announced 2026-12-01. |
| [Switchback: A Long-Horizon Agent System for Ultrarunning Training](https://arxiv.org/abs/2611.41099) | Endurance running / LLM training agent | 5 | 4 | 7 | 16/30 | NeurIPS 2026 GenAI for Health workshop. An open-source ultrarunning coaching agent (constitution, user-owned memory, skills, exercise-science KB, wearable tools) used by the author for 174 days (102 runs, 1,154 km), distilled into UltraBench (60 synthetic scenarios); on 48 held-out scenarios across six models it lifts the mean score from 73.4 to 79.6 (+6.2, CI 4.2-8.2) vs plain CLI agents. n=1 deployment; framework and benchmark released. Announced 2026-12-01. |
| [BasketTactics: Benchmarking Possession-Level Tactical Reasoning in Basketball](https://arxiv.org/abs/2611.40744) | NBA / video tactical reasoning benchmark | 5 | 4 | 5 | 14/30 | BasketTactics: 1,968 NBA possessions (video from PL-NBA) with 39,954 QA pairs that ask multimodal LLMs to anticipate actions, tactics and outcomes from video prefixes and, with the full clip, reconstruct offensive/defensive execution and grade tactical success separately from scoring. Ten zero-shot MLLMs and one fine-tune struggle most with anticipating possession development and reconstructing execution; errors trace to incomplete evidence and perception. Release terms not stated. Announced 2026-12-01. |
| [puma·ai: Poomsae Uncertainty-Aware Movement Alignment](https://arxiv.org/abs/2611.41375) | Taekwondo / poomsae video assessment | 5 | 2 | 2 | 9/30 | Proposes puma-ai, an uncertainty-aware edit alignment of a poomsae pose trajectory to an expert-curated reference form that keeps a set of near-optimal alignments, adds a visibility gate and an exact forward-backward edge-support test; only an abstract worked example, with athlete-disjoint tests and a judge reader study proposed. No empirical results yet. Announced 2026-12-01. |

## arXiv roundup 2026-12-02

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [A Spatial Hierarchical Item Response Theory for Soccer Shot Outcomes](https://arxiv.org/abs/2612.00732) | Soccer / shot outcomes, xG decomposition | 6 | 6 | 8 | 20/30 | Splits each EPL shot (82,598 non-header, non-penalty shots, 2014-15 to 2024-25, from worldfootballR/Understat) into three conditional stages - escape a block, hit the target, beat the keeper - each a hierarchical spatial item-response model with shooter, attacking-team, defending-team, formation, home, game-state and spatial-field effects, fitted by a Gibbs sampler. Gives stage-specific player and team profiles, but calibrated Understat xG still predicts held-out goals better on all shots (log loss 0.248 vs 0.262), so the value is decomposition, not forecasting. Processed data and R/Rcpp code on GitHub. Announced 2026-12-02. |
| [Evaluating Open-Ended Decision-Making with LLM-as-Environment](https://arxiv.org/abs/2612.02437) | NFL / LLM-simulated head-coach decision benchmark | 6 | 3 | 6 | 15/30 | FuzzyDecisionBench uses expert-prompted LLM umpires as the transition model for long-horizon decisions; one of its three environments has an agent run an NFL team for up to ten seasons (roster, cap, schemes, owner trust) with expected Super Bowls as utility. Replaying five held-out real coaching tenures (anonymised, built from PFR, Over The Cap, ESPN), the simulator's total absolute title error is 2.88 vs 3.28 for a 1-in-32 prior and 2.14 for preseason betting lines; frontier agents close only 37-69% of the gap to an oracle and converge on conventional strategies. Code on GitHub; football realism is only as good as the dynamics LLM. Announced 2026-12-02. |
| [GoldToken: Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics](https://arxiv.org/abs/2612.01068) | Trampoline gymnastics / video action-quality assessment | 5 | 3 | 6 | 14/30 | On the public Trampoline-AQA video set (201 routines, 79 athletes, athlete-grouped CV) GoldToken segments routines into elements via 3D pose, predicts official total scores and ranks elements against gold-exemplar memories to flag movements for judge review. Adding motion barely helps (MAE 4.78 vs 4.97; paired CI -0.45 to 0.06), reference comparisons give no scoring gain, and flagged element deviations show no clear link to execution marks; the authors say outputs cannot be read as verified errors without element-level deduction labels. Code release not stated. Announced 2026-12-02. |

## arXiv roundup 2026-12-03

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Posterior Computation over Mixture Structures for Two-Tier Bayesian Copula Models of Player Roles](https://arxiv.org/abs/2612.03168) | NBA / player roles, Bayesian copula mixture | 7 | 6 | 7 | 20/30 | On 1,474 NBA player-seasons (2021-22 to 2024-25, Basketball-Reference box and advanced stats) a two-tier Bayesian mixture lets height and weight pick a branch and career stage pick a role, with a Gaussian copula holding the dependence between twelve statistics (e.g. threes against drawing fouls); three new algorithms (regrouping mode search, bridge-sampled marginal likelihoods, certified Hermite series) make the posterior tractable. It settles on six roles in three branches and beats listed positions (by 0.35 log score per player-season, SE 0.11), nine published clusterings and a latent process mixture on held-out 2025-26; most of the edge over positions comes from points, usage and BPM. Matching young players to similar veterans improves the calibration of later-role forecasts (+0.22 next season), not top-role accuracy. Code promised, not yet posted. Announced 2026-12-03. |
| [Bayesian nonparametric clustering of streaming football data](https://arxiv.org/abs/2612.03880) | Soccer / playing-style clustering from pass maps | 6 | 4 | 7 | 17/30 | Turns each team-match pass-count map (6,848 team performances from 3,424 StatsBomb Open Data matches, via StatsBombR) into tensor-spline coefficients and clusters them with a Dirichlet process mixture fitted by a streaming mean-field variational Bayes update, so new matchdays join existing styles or open new ones without a refit. 18 clusters emerge, but three hold over 95% of performances and track pass volume and field tilt (defensive, balanced, dominant), so they mostly mirror team strength and opponent (74% of Arsenal's opponents fall in the defensive cluster). Variational intervals are narrower than MCMC; StatsBomb's open set is not a random sample of matches. No code release stated. Announced 2026-12-03. |

## arXiv roundup 2026-12-04

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [A general Bayesian two-stage rating system for inferring teams and individuals from paired comparisons](https://arxiv.org/abs/2612.04891) | Doubles tennis / beach volleyball / team ratings (Elo, Glicko) | 5 | 6 | 6 | 17/30 | Stage one runs any team rating system (Elo, Glicko, TrueSkill); stage two splits each team update across its members, so a player's rating follows them to new partners. On women's beach volleyball (2015 test) and ATP men's doubles (2018-19 test) two-stage Elo cuts long-term error 0.334 to 0.304 and 0.407 to 0.389 (McNemar p <= 0.003), most where partners change often. The baseline treats every pair as a new team, so it is weak, and accuracy is the only metric. On Halo 2 games with uneven teams, summing member strengths is over-confident. No code release stated. Announced 2026-12-04. |
| [Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment](https://arxiv.org/abs/2612.04917) | Functional fitness (CrossFit) / video rep judging | 6 | 4 | 5 | 15/30 | An LLM compiles the rulebook into per-movement phase patterns, pose-derived joint angles cut reps and keyframes, and a LoRA-tuned text-only Qwen3.5-9B judge rules each rep from skeleton and angle evidence. RepCountA counting nMAE 0.222 vs 0.287; CFRep valid-rep F1 0.921 vs 0.859 for the best zero-shot VLM, with 3.7x fewer tokens. The comparison is fine-tuned vs zero-shot: zero-shot it trails (0.764). Small eval sets; public data, no code stated. Announced 2026-12-04. |

## arXiv roundup 2026-12-05

No new papers: arXiv does not announce on Saturdays, and a re-check of the 80 most recent sports-keyword submissions found nothing relevant that is not already in the library. See `roundups/2026-12-05.md`.

## arXiv roundup 2026-12-07

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Learning to Compile Video Corpora for Agentic Analysis](https://arxiv.org/abs/2612.06693) | Basketball / soccer / hockey video corpora, LLM analysis agents | 7 | 5 | 7 | 19/30 | A coding agent learns how to organise a 5,670-hour sports video corpus (event tables, tools, strategies), keeping only changes that raise accuracy or cut cost. On the new VCI benchmark (2,100 multi-game questions, 7,430 games) accuracy rises 31.5 points over the raw corpus and 30 over the best hand-built index, with 29-52% fewer tokens; a basketball-compiled corpus lifts soccer by 36 points. Code and data on GitHub. Announced 2026-12-07. |
| [SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation](https://arxiv.org/abs/2612.07256) | Soccer / broadcast video event spotting | 6 | 4 | 4 | 14/30 | Test-time adaptation for header spotting across 15 men's and women's World Cups (1990-2018): a memory bank of rare event clips, a batch-norm tether to source statistics and a drift-adaptive teacher lift tight mAP from 48.0 to 52.0, where plain RoTTA falls below the unadapted model. Single event type; code promised, dataset release unclear. Announced 2026-12-07. |
| [The Soccer Similarity Score](https://arxiv.org/abs/2612.06465) | Soccer / EPL team-season similarity | 3 | 4 | 7 | 14/30 | Mahalanobis (whitened) distance on 40 basic FBref stats ranks the most similar EPL team-seasons, 2000-2025, with a Shiny explorer; no outcome validation. Useful as a record that Stats Perform ended FBref's Opta feed in early 2026, which removed xG and other advanced stats. Announced 2026-12-07. |

## arXiv roundup 2026-12-08

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis](https://arxiv.org/abs/2612.08019) | Tennis / prediction markets (Polymarket) | 6 | 8 | 6 | 20/30 | Live ensemble forecasts logged before resolution (Apr-Jun 2026, 5,498 observations): the market is calibrated before play, the live models are not; a clean rebuild fixes calibration but still ranks worse than the price on 486 shared matches, the models mostly anticipate the next day's price on thin books, and no taker strategy clears zero gross. An "edge" against a price is not evidence the price is wrong. Public data; replication package on request. Announced 2026-12-08. |
| [SpaceEval: A Multi-Sport Python Framework for Spatial Evaluation in Invasion Sports](https://arxiv.org/abs/2603.06585) | Ultimate / soccer / basketball spatial-control software | 5 | 7 | 8 | 20/30 | Open-source framework (open-starlab/spaceEval) that standardizes tracking + event data across providers and runs OBSO, CRSV and BIMOS through one interface, with a small new Ultimate set (UFATrack) and a World Cup 2022 BIMOS-vs-OBSO comparison. Infrastructure rather than a new model; code released. v2 posted 2026-12-06. |
| [EventGate: Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays](https://arxiv.org/abs/2612.07298) | Esports (Counter-Strike) / live WP refresh | 6 | 6 | 7 | 19/30 | Re-querying a frozen round-win model on scoreboard changes uses 43.4% fewer calls than 10 s polling and lowers displayed log loss; event-gating a team model beats polling a better player model by 4.8x the model-upgrade gain. Keep trigger delay under half the polling period; coalesce bursts. 2.3M+ public CS2/CS:GO states; no code stated. Announced 2026-12-08 (v2). |
| [NFL-World: A Multimodal World Model for Understanding American Football Plays](https://arxiv.org/abs/2612.10827) | NFL / tracking + sideline video | 7 | 6 | 3 | 16/30 | Lopez, Yurko et al.: a causal transformer over compressed tracking and video tokens (2025 season, 270 games) beats a Big Data Bowl winner, SportsTrackingTransformer and video world models on play classification (macro-F1 83.5 vs 81.7), similar-play retrieval (defense nDCG@1 .553 vs .331) and 1-4 s motion forecasting. NFL-internal data, no code; transfers to public Football-U. Announced 2026-12-08. |
| [FitAQA: A Benchmark of Fitness Action Quality Assessment for Multimodal Large Language Models](https://arxiv.org/abs/2608.08736) | Fitness / exercise-form assessment | 5 | 4 | 7 | 16/30 | 2,219 videos, 5,512 QA over 30 bodyweight exercises with a 38-error expert taxonomy; best MLLM perception accuracy is 54.3%, and judgement jumps when given ground-truth perception, so perception is the bottleneck. Data on Hugging Face. v2 posted 2026-12-07. |

## arXiv roundup 2026-12-09

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Win Martingales and the Delayed Halftime Principle](https://arxiv.org/abs/2612.13313) | Multi-sport (NBA, WNBA, NCAA M/W basketball, NFL, NHL) / win-probability dynamics | 8 | 7 | 7 | 22/30 | Kalshi prices over 13,323 games are too concentrated at halftime for Aldous's halftime principle; an Ornstein-Uhlenbeck score (trailers push, leaders protect) makes the win martingale a Bass martingale on a lagging clock, and out-of-fold fits put "effective halftime" near two-thirds of regulation in all six competitions (61.4-67.2%), where adjusted prices are close to uniform. A one-parameter time change any Brownian WP model can adopt. WNBA and NCAA scores from SportsDataverse; no code stated. Announced 2026-12-09. |

## arXiv roundup 2026-12-10

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [The Reach of a Runner with a Speed Limit: Optimal Turning, Minimum Time, and Who Reaches the Ball First](https://arxiv.org/abs/2612.09696) | Soccer / player reachability (pitch control, interception) | 7 | 5 | 7 | 19/30 | A runner with bounded push, drag and a top speed has exactly one furthest motion in each direction: push straight, or slow below top speed to turn sharper, then hold top speed. Without drag, never complete more than 60 degrees of turn at top speed. Gives provable reach-set bounds that survive tracking error and a certified press-vs-retreat comparison (favours pressing on a stylized example, unresolved at realistic error). A rigorous substitute for constant-speed time-to-intercept in pitch control; untested on tracking data; code supplementary. Posted 2026-12-06 (missed by the 12-08 and 12-09 runs). |
| [How Sharply Should a Runner Turn? Optimal Control, a Speed Limit, and a Hanging Chain](https://arxiv.org/abs/2612.14869) | Soccer / player motion (teaching article) | 5 | 4 | 8 | 17/30 | Teaching companion to the paper above: the 60-degree rule via a heavy chain in a circular cup (a wall can push but not pull); a straight-line shortcut wrongly gives 70.5 degrees, and drag lowers the angle. Exercises, instructor's guide and NumPy/SciPy code. Announced 2026-12-10. |
| [From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket](https://arxiv.org/abs/2612.13816) | Cricket / officiating computer vision | 5 | 5 | 3 | 13/30 | On single-phone grassroots stills a CNN ensemble gets AUC 0.864, but colour histograms alone (0.756) nearly match pose geometry (0.777), so stills are separable by background. A 60 fps video pipeline finds 38/38 deliveries and judges the planted front foot against a calibrated crease with a review band (per-clip AUC up to 1.00, pooled 0.69). Lesson for any officiating model: check it learned the rule, not the scene. Six clips; data on request; no code. Announced 2026-12-09. |

## arXiv roundup 2026-12-14

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Does recent match performance improve Bayesian football forecasts beyond Elo ratings? Evidence from five European leagues](https://arxiv.org/abs/2612.16804) | Soccer / match forecasting (Bayesian goal models, Elo, recent form) | 5 | 7 | 7 | 19/30 | Double-Poisson and Dixon-Coles models over 12,533 big-five matches (2018/19-2024/25): Elo usually improves fixed-origin forecasts, but EWMA form (goal, shot, corner differentials, Elo-adjusted) adds only a modest, league-dependent gain (EPL 2024/25 second half Brier 0.620 to 0.581). Closing odds beat every model over a half season. Test form against a rating baseline; don't assume it helps. Public data; no code stated. Announced 2026-12-11. |
| [Motion-Dependent Uncertainty for Asynchronous Stereo Human Pose Reconstruction: A Controlled Reliability Study](https://arxiv.org/abs/2612.17057) | Tennis / consumer multi-camera pose reconstruction | 6 | 4 | 7 | 17/30 | Treats the clock offset between unsynchronised phones as velocity-dependent error and propagates it through triangulation with abstention and identity gating: risk-coverage area down 16.8% on synthetic asynchronous regimes (not significant after Holm correction; ellipsoids uncalibrated); on collegiate tennis clips it removes bridged identity switches. Code and synthetic generator on GitHub. Announced 2026-12-11. |
| [SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent](https://arxiv.org/abs/2612.16825) | Multi-sport / vision-language benchmark | 5 | 4 | 5 | 14/30 | 9,109 images, eight sports, six tasks (counting, VQA, referring comprehension/segmentation, captioning) for multimodal LLMs, plus a decompose-and-retrieve agent (CASRA) that improves on the backbones it wraps, mostly through retrieval of sports knowledge. Data/code release not stated. Announced 2026-12-11. |

## arXiv roundup 2026-12-15

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [The Price of Velocity: A Causal Analysis of Pitcher Injury Risk](https://arxiv.org/abs/2612.22900) | MLB / pitcher injury (causal inference, survival) | 7 | 7 | 7 | 21/30 | Changepoint-detected sustained fastball velocity jumps (≥1 mph), GroupMatch with instance replacement for rolling treatment, and weighted Kaplan-Meier SPCE over pitches thrown: on Statcast 2017-2024 (53 matched treated starts, 151 controls) no significant effect on UCL surgery or arm IL placement, but intervals too wide to rule out a meaningful rise. A reusable template for "treatment inferred from a time series" questions. Public data; no code stated. Announced 2026-12-15. |
| [Street-scale Wet-Bulb Globe Temperature modelling for marathon heat-risk management](https://arxiv.org/abs/2612.19137) | Marathon / event medicine (WBGT heat stress) | 6 | 6 | 6 | 18/30 | SOLWEIG-GPU checked against five Chicago Marathon WBGT stations (2022-2026): reanalysis forcing alone runs 3.9 °C cold; station forcing plus wet-bulb, averaging-period and sun-shade matching gets the bias to -0.3 °C and flags 13 of 15 high-risk hours with 1 false alarm (open-field model: 15 with 10 false alarms). Model open source; scripts promised on Zenodo. Submitted 2026-12-06; first seen 2026-12-15. |
| [Hard Cases Need More Experts: Boundary-Aware MoE for Action Quality Assessment](https://arxiv.org/abs/2612.19629) | Figure skating / rhythmic gymnastics AQA | 5 | 3 | 5 | 13/30 | Routes more mixture-of-experts capacity, and more training passes, to clips in dense score regions where pairwise ranking errors cluster; matches or beats prior work on Fis-V, FS1000 and RG (Spearman). Public benchmarks; no code stated. Announced 2026-12-15. |
| [JVC: Joint Vision Cross-Attention for Fine-Grained Badminton Stroke Recognition](https://arxiv.org/abs/2612.21588) | Badminton / stroke recognition | 4 | 3 | 5 | 12/30 | Pose-joint tokens attend to per-frame visual tokens (early RGB-pose fusion): 79.0% eight-class accuracy on FineBadminton-20K, +1.8 pts over the best fusion baseline. ECCV workshop (non-archival); no code stated. Announced 2026-12-15. |

## arXiv roundup 2026-12-21

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [From Shots to Skills: Rethinking Expected Goals through a Spatial Deep Cognitive Diagnostic Model](https://arxiv.org/abs/2612.23717) | Soccer / expected goals, finishing skill (Bayesian latent attributes) | 8 | 7 | 7 | 22/30 | SDCDM: a spatial count model for where a player shoots plus a logistic model for whether it goes in, tied by two latent meta-attributes (five shooting-style and three finishing attributes), fit by HMC with an exact likelihood factorization. Shows that ignoring informative shot selection misspecifies finishing estimates. On StatsBomb open, Wyscout public and Impect open data (men's and women's, 1,329 players), xG/90 is far more persistent season to season than goals above expectation (r 0.79 vs 0.19); top attackers differ mostly in team context and chance creation, not finishing. No code statement. Submitted 2026-12-15. |
| [Reading the Court: A Nonparametric Framework for Testing and Localizing Differences in Shot Patterns](https://arxiv.org/abs/2612.29394) | NBA / shot charts (spatial point-process testing) | 7 | 7 | 7 | 21/30 | NESTS: a bias-reduced nearest-neighbour sharpened kernel intensity estimator, then a permutation combination test over complementary discrepancy measures (grey-scale Delta, a polar-coordinate depth KS), giving a two-sample test for shot charts with Type I control and a map of where two charts differ. Applied to 191 NBA players (2017-18) and season-over-season changes (2016-17 vs 2017-18) from public NBA shot data. Code link is a placeholder (github.com/USERNAME/NESTS). Submitted 2026-12-17. |
| [Offensive--Defensive Elo Ratings for Tactical Analytics in International Football](https://arxiv.org/abs/2612.25619) | International soccer / ratings (two-dimensional Elo) | 6 | 6 | 9 | 21/30 | 2EloOD splits Elo into attack and defence ratings updated by closed-form goal-residual exchanges over 49,520 internationals (1872-2026), normalised to contemporary elite peers. Dates a 28-year defensive era among World Cup champions and the top 20 from Italy-Brazil 1982 to 2011 and quantifies underdog effects over 4,035 matches. Public Kaggle results data; code on GitHub (cesarrennocosta/multiElo). Submitted 2026-12-15. |
| [Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video](https://arxiv.org/abs/2612.20641) | Badminton / 3D rally reconstruction from monocular video | 6 | 5 | 7 | 18/30 | An offline four-view teacher fits geometric and motion constraints to make 3D targets for 1,308 rallies with no manual 3D labels; a 6.6M-parameter single-view student then reconstructs joints, racket heads, shuttle and hits: 8.4 cm joint and 23.2 cm shuttle point-to-ray error (best baselines 16.1 and 232 cm). Coordinates-as-text lift a zero-shot LLM's FBBench accuracy from 68.7% (video) to 77.1%. Code on GitHub. Submitted 2026-12-13 (v2), first seen 2026-12-21. |
| [Can Video Generators Simulate Strategic Behavior?](https://arxiv.org/abs/2612.27842) | Basketball, soccer / video generation as play simulators | 7 | 4 | 6 | 17/30 | Nine image-to-video generators produce 6,000+ continuations from 200 broadcast decision frames, screened by ~12,000 expert annotations and scored by value models trained on real tracking/event data. Most fail to produce coherent multi-agent play; the best (Seedance 2.0) still has an error in 34% of basketball and 73% of soccer clips, but best-of-16 error-free continuations average 1.54 expected points and 0.28 xG vs 1.02 and 0.08 for the real plays. Code and data on the project page. Submitted 2026-12-17. |
| [CourtNet: From Basketball Broadcast to Tactic Recognition](https://arxiv.org/abs/2612.25695) | Basketball / broadcast game-state reconstruction and tactic recognition | 6 | 5 | 5 | 16/30 | CourtBench pairs broadcast clips with player and ball trajectories across 98 games, plus a tactic-recognition split. CourtNet-GSR combines visual reconstruction with trajectory completion for identity-consistent 2D player and 3D ball positions (66.1 GS-HOTA vs 50.9); CourtNet-Tactic reaches 61.9 micro-F1 on tactical events from reconstructed trajectories. No explicit release statement found. Submitted 2026-12-16. |
| [FIELD: A Prospective Cross-Sport Benchmark for Language-Model Forecasting and Information Use](https://arxiv.org/abs/2612.23783) | Soccer, basketball, baseball / LLM forecasting benchmark | 6 | 5 | 4 | 15/30 | FIELD freezes forecasts and observable workflow records before 232 events for seven frontier LM systems. Outcome forecasts are best, score distributions and trajectories harder; better trajectory forecasts go with better outcome forecasts; visible workflow does not track quality; later forecasts refine probabilities rather than flip the pick. A prospective second cohort confirms the trajectory-outcome link. Release of specifications and registries promised after publication. Submitted 2026-12-15. |
| [TSpot: A Simple Ensemble Sets the One-Frame State of the Art in Tennis Event Spotting](https://arxiv.org/abs/2612.28294) | Tennis / broadcast event spotting | 4 | 4 | 6 | 14/30 | Five-model RegNet-Y ensemble reaches 97.30 mAP@1 on E2E-Spot tennis. The method is ordinary; the evaluation is the point: all rival checkpoints re-run on the same frames, one scorer, and a pre-registered, Bonferroni-corrected paired clip bootstrap (+0.25 mAP@1 over AdaSpot-b, CI [+0.05, +0.48]), with AdaSpot-b still better at the exact frame on 25x less compute. Prediction files and bootstrap code on request. Submitted 2026-12-17. |
| [SnookerBench: From Visual Perception to Physical Prediction](https://arxiv.org/abs/2612.28594) | Snooker / broadcast-to-physics benchmark | 5 | 3 | 6 | 14/30 | Converts snooker broadcasts into pre-strike observations and reconstructed reference routes (6,398 train, 256 eval strokes); separates target/position planning from path and physical prediction. Current models localise the start well but miss the stopping position badly (best 118 px MAE); chain-of-thought SFT of a 27B model helps first contact, not stopping. Project page. Submitted 2026-12-17. |
| [RAAP: A Resource-Aware Adaptive Prediction System for Event-Structured Dynamic Interactions -- Evidence from Battle-Royale Fight Prediction](https://arxiv.org/abs/2612.25746) | Esports / Apex Legends battle-royale fight prediction | 5 | 4 | 4 | 13/30 | Event-aware log-odds correction for third-party interventions (+0.014 AUC), distillation of a TabICLv2 teacher into 32-dim TabM students that match it (AUC 0.920, Brier 0.114), and a confidence-gated wait-or-predict policy under a Brier-equivalent waiting penalty, confirmed on a sealed 366-game holdout. No code or data release stated. Submitted 2026-12-16. |

## arXiv roundup 2026-12-22

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Model-estimation error and the reliability of model-derived player metrics: evidence from soccer and basketball](https://arxiv.org/abs/2612.33974) | Soccer, basketball / metric reliability (split-half, model-estimation error) | 8 | 8 | 8 | 24/30 | Reliability of a model-derived player metric is distorted when the model is fit once on the full season and only the outcomes are split. The sign depends on how the player's own fitted term enters: value metrics look too reliable (basketball possession value 0.70 fit-once vs 0.49 refit), above-expected metrics with player offsets look too unreliable, even reversed (passes completed above expectation -0.75 vs 0.69). Placebo players with no true differences still get 0.44 from fitting once, 0.02 from refitting. Fix: refit in each half and check standard errors on refitted metrics only. Two OSF registrations, a replication on 2019 Chinese Super League tracking (7 of 10 predictions held in full), code in the supplement and on GitHub; the replication data are private. Submitted 2026-12-21. |
| [Spot, Spell, Score: Rule-Aligned Fine-Grained Figure Skating Assessment](https://arxiv.org/abs/2612.26562) | Figure skating / rule-aligned technical scoring | 6 | 5 | 6 | 17/30 | Splits the technical score the way judges do: spot each element, name it among 205 rulebook categories, look up its base value, then grade execution separately. Reports the best TES results on FineFS and most PCS metrics, and outputs an auditable score sheet. Tested on FineFS only, one rulebook version. AAAI 2027; project page. Submitted 2026-12-16 (missed by the 12-21 run). |
| [The network structure of multidimensional excellence: Rank aggregation, specialization and versatility](https://arxiv.org/abs/2612.33795) | Alpine skiing, cycling, swimming / multi-discipline ranking | 6 | 4 | 7 | 17/30 | An index for comparing specialists with all-rounders: extra top rankings count with geometrically decreasing weight, with exact expectations under independent rank permutations. In 33 of 34 sex-year strata the observed mean score is below that expectation, because the same athletes collect the high ranks. A principled option for multi-event or multi-category leaderboards. Scripts and synthetic data on GitHub. Submitted 2026-12-21. |
| [When momentum beats skill: Penalty shootouts in UEFA club competitions](https://arxiv.org/abs/2612.29476) | Soccer / penalty shootouts | 5 | 5 | 6 | 16/30 | All 292 shootouts in UEFA club competitions, 2000/01 to 2026: neither a higher club coefficient nor a more valuable goalkeeper gives a significant edge. Teams that scored the last goal late win more often, but only at the 10% level in some specifications. Treat shootouts as close to even and control for the time of the last goal. Underpowered, as the authors say. Data on request. Listed 2026-12-21. |
| [Non-Player Track Removal Using Group-Level Spatial and Motion Features for Multi-Object Tracking in Sports Videos](https://arxiv.org/abs/2612.32863) | Basketball / broadcast and fixed-camera player tracking | 5 | 5 | 6 | 16/30 | A post-processing filter that drops referees and spectators from tracker output using how often a track appears, how much of it lies in an area inferred from the tracks, and its motion relative to the group (XGBoost). Mean HOTA rises from 44.4 to 54.9 on TeamTrack and TrackID3x3 basketball, and from 45.7 to 55.6 when moved to unseen recording conditions, with no change to detector or tracker. No code stated. Submitted 2026-12-20. |
| [PhysLift: Monocular 3D Tennis Trajectory Reconstruction with Event-Conditioned Physical Constraints](https://arxiv.org/abs/2612.32768) | Tennis / monocular 3D ball tracking | 6 | 5 | 5 | 16/30 | Lifts a 2D broadcast ball track to 3D and corrects it with detected bounces, racket hits and ball-flight physics: mean 3D error 0.641 m on real rallies, 0.137 m on synthetic. Introduces 156 motion-capture ball tracks and 30,000 simulated rallies; the abstract calls the dataset public, but access is by email request. Spin is not modelled in the refinement step. AAAI-27. Submitted 2026-12-17. |
| [DreamTeam4D: Collaborative Motion Understanding via Forecasting](https://arxiv.org/abs/2612.27848) | Basketball, soccer, dance / multi-person motion forecasting | 6 | 4 | 6 | 16/30 | Forecasts body pose, position and attention for 2 to 22 people at once, cutting error 9% to 32% against the strongest prior method on six datasets. The learned representation separates NBA from NCAA play and tracks attacker and defender roles, so it doubles as a style and skill probe. Sports are two of several domains. Project page. Submitted 2026-12-17 (missed by the 12-21 run). |
| [H-SynerFlow: Learning Synergetic Spatio-Temporal Flows via Hypergraph Structures for Action Quality Assessment](https://arxiv.org/abs/2612.18182) | Rhythmic gymnastics, figure skating / action quality assessment | 5 | 3 | 7 | 15/30 | Skeleton hypergraph model that scores long routines from short local windows rather than global temporal modelling. Spearman 0.870 on the RG rhythmic gymnastics set against 0.810 for the best earlier result; also tested on Fis-V and FS1000. IEEE TCSVT; code on GitHub. Submitted 2026-12-11 (missed by earlier runs). |
| [An Energy-Based Model of Solo and Cooperative Cycling with Inverse Feasibility Analysis](https://arxiv.org/abs/2612.27296) | Cycling / pacing and drafting energetics | 3 | 5 | 6 | 14/30 | Combines known drag, grade, drivetrain and drafting terms with critical-power limits, run forward (power needed) or backward (speed, range or duration available). In its scenarios drafting extends range by 17-18% at each time horizon. Checked against published benchmarks for magnitude only, which the authors say is not validation. A usable planning calculator, not new physics. Listed this week. |
| [Beyond Availability: Delivery and Near-Real-Time Highlights in Multi-Camera Youth Sports Streaming](https://arxiv.org/abs/2612.34003) | Youth basketball / live-stream operations | 4 | 4 | 3 | 11/30 | One weekend of a youth league (28 scheduled games, three courts): on day 1 playlists listed new video in 99.3% of ten-second windows while streams delivered only 0.49 s of media per second. Proposes reporting delivered media ratio beside uptime. The highlight system is a black box and the authors are its vendor's employees. Submitted 2026-12-21. |

## arXiv roundup 2026-12-23

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Fair turn orders for N players: the Prouhet-Thue-Morse sequence, boundary terms, and when to adapt](https://arxiv.org/abs/2612.33660) | Drafts, fantasy football / fair turn order | 6 | 5 | 9 | 20/30 | Which pick order is fairest when items fall in value. In 220 simulated fantasy drafts (nflverse season points 2015-2025, 8 to 14 teams, same values for all), a fixed order is always worst and letting the team that is behind pick next is always best: with 12 teams over 15 rounds the median spread is 10.6% of a fair share for a fixed order, 3.2% for a snake and 0.16% for behind-first. The Prouhet (Thue-Morse) order is no better than a snake on real value curves. Ignores roster needs and private rankings. Code and data on Zenodo. Submitted 2026-12-20 (missed by the 12-22 run). |
| [Optimal Program Design in Elite Figure Skating](https://arxiv.org/abs/2612.31417) | Figure skating / program optimization | 6 | 6 | 6 | 18/30 | Picks and orders a skater's elements by integer programming on predicted technical scores, from 13,876 programs in 2018-2024. On 2,500 held-out programs the chosen layouts score 8.25 points higher on average, but the same model picks and scores them, and none has been skated. Choosing on base value alone keeps 6.81 of those points. Component scores and deductions are left out. Submitted 2026-11-02, listed this week. |
| [Variance Scaling of Elo Ratings under Rating-Based Matching](https://arxiv.org/abs/2612.36369) | Elo ratings / matchmaking theory | 6 | 4 | 8 | 18/30 | Proves that pairing players by rating widens the Elo scale by itself: variance grows with the square of the batch size used for matching, even when every player has equal skill. In simulation it rises from 0.74 to 126 as matching gets more local. Forecasts stay sound for games that get played and get worse for random pairs. A caution for any Elo fitted on self-selected opponents. Replication code in the arXiv ancillary files. Submitted 2026-12-22. |
| [SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos](https://arxiv.org/abs/2612.37121) | Tennis / event spotting and captioning | 6 | 5 | 7 | 18/30 | One 4.2B-parameter model, trained on a single RTX 4090, that both times the shots and describes the rally. It nearly matches a dedicated spotter on event detection but trails on shot attributes, and uses about half the inference memory of the two-stage pipeline. Only 32.4% of test rallies have independent labels, and the reference captions and the judge are both Gemini. Code link in the paper. Submitted 2026-12-22. |
| [CourtCode: When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding](https://arxiv.org/abs/2612.37331) | Basketball / broadcast event detection | 6 | 4 | 5 | 15/30 | Turns ball motion, rim contact and possession changes into a text code, finds when an event happens from that code alone, then names it from code plus frames. Beats frames-only and zero-shot models. The timing test has only 81 events; on the larger BasketEvent set (3,961 clips, 33 unseen games) the code adds 2.7 mAP. No code release stated. Submitted 2026-12-22. |
| [How opponent selection shapes the skill-rating relationship of players in competitive games](https://arxiv.org/abs/2612.36952) | Chess / Elo and opponent selection | 4 | 4 | 5 | 13/30 | An agent model in which playing similar-rated opponents, not skill alone, produces the rating range seen in chess, and a weaker player can out-rate a stronger one by choosing opponents. Skill is fixed and the headline cases are idealized, so it shows what can happen, not how often. Read it beside the Elo variance paper. Submitted 2026-12-22. |
| [Video2Commentary-Bench: Can MLLMs Generate Clue-Grounded Commentary from Streaming Sports Videos?](https://arxiv.org/abs/2612.37119) | Multi-sport / live commentary benchmark | 5 | 3 | 5 | 13/30 | 81 continuous sports videos (932.5 minutes) with 3,254 timed commentary segments, most tied to boxes marking the visual evidence. Across 11 multimodal models factual accuracy peaks at 11.88%, even with the evidence boxes supplied. Strong evidence against unattended automatic commentary. Submitted 2026-12-22. |
| [Learning from Instructors: Instruction-Guided Tai Chi Action Quality Assessment without Task-Specific Annotations and Training](https://arxiv.org/abs/2612.36555) | Tai Chi / action quality assessment | 5 | 4 | 4 | 13/30 | Turns written instructions into checkpoints measured on 3D pose, then asks a multimodal model to explain the differences from instructors, with no training. 88.5% of its feedback was judged reasonable, on ten practitioners with one reviewer per case. The checkpoint idea could carry over to other technique coaching. Submitted 2026-12-22. |
| [Scandalous: Characterizing Knowing Error in Football Decisions](https://arxiv.org/abs/2612.37045) | Soccer / officiating error audit | 4 | 3 | 5 | 12/30 | A formal lower bound on how likely a wrong call was made knowingly. The bound rests on an assumed knowledge level, and the author says actual knowledge is not measured in any match record, so it supports no claim about a real official. The useful part is separate: in 5,272 lab ratings, referee disagreement flags calls that differ from the expert reference (AUC 0.832, 95% interval 0.733-0.922). Submitted 2026-11-30, listed this week. |
| [From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction](https://arxiv.org/abs/2612.35964) | Motorsport simulator / AI coaching | 5 | 3 | 3 | 11/30 | A driving coach model conditioned on a learned skill profile. In a 36-person study, coaching matched to skill beat deliberately mismatched coaching on compliance and lap-time gain, but against no skill input only perceived calibration clearly improved. One simulator and one main instructor; funded by Toyota Research Institute. NeurIPS 2026 workshop. Submitted 2026-12-21. |
| [Skill Modulates Coaching Language in Embodied Motor Learning](https://arxiv.org/abs/2612.35977) | Motorsport simulator / coaching language | 4 | 4 | 2 | 10/30 | As drivers improve, one expert coach talks less and moves from concrete instructions to evaluation and encouragement. 23 participants, a single coach, skill rated by that coach. Descriptive groundwork for the same group's coaching model. CHI 2026. Submitted 2026-12-21. |

## arXiv roundup 2026-12-24

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Decomposing Basketball Team Efficiency Using the Four Factors and Shapley Values](https://arxiv.org/abs/2305.13032) | Basketball / four factors | 5 | 9 | 10 | 24/30 | Writes offensive rating as an exact formula of the four factors, then splits a team's gap from the league into parts that add up. For the NBA 2000-2025 it matches play-by-play ratings with an average error of 0.188 points per 100 possessions. Spread across teams since 1997 is 45% shooting, 23% offensive rebounding, 20% turnovers, 12% free throws. Results depend on the chosen baseline. R code and data are public. arXiv 2023, revised 2026-10-13; the JQAS version was registered 2026-12-17. |
| [Predicting a Tennis Player's Skill Level Without Seeing the Player](https://arxiv.org/abs/2612.38414) | Tennis / skill from video, dataset audit | 5 | 6 | 8 | 19/30 | Shows that the THETIS amateur and experienced labels leak the recording setup: two strips at the edges of one frame predict the group with 89.9% accuracy, against 84.4% for the best skeleton model (a gap not clearly different from zero). Also finds 12 duplicated video pairs. A simple network without a skeleton graph beats the graph network on strokes, 85.9% to 79.4%. One dataset, RGB video only. Scripts and the duplicate list are in the arXiv ancillary files. Submitted 2026-12-23. |
| [Who Is on the Pitch Matters: Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer](https://arxiv.org/abs/2612.37769) | Soccer / intention forecasting from tracking | 6 | 6 | 5 | 17/30 | Forecasts the next action, receiver and pass height at the 2022 World Cup, describing players by shrunken club-season rates instead of an ID. The gain is real but small: receiver log-loss 1.145 to 1.135, top-1 60.6% to 60.9%, and it holds for unseen players. It also shows that the provider's off-camera positions use later frames. 54 matches; the player ratings are not shared. Submitted 2026-12-22. |
| [Structured Kinematic Routing for Unified Action Difference Reasoning](https://arxiv.org/abs/2612.38162) | Basketball, soccer, climbing / action comparison | 6 | 4 | 4 | 14/30 | Compares two people doing the same skill, scores both and explains the difference from pose. Rank correlation with expert scores is 0.76, against 0.73 for the best earlier method. The reference explanations were written by Gemini 2.5 from expert comments, and only 13 of 1,782 test pairs are soccer. ICLR 2027. Submitted 2026-12-23. |
| [Predicting Chess Puzzle Outcomes from Pre-Move EEG: Towards a Human Model of Multi-Step Problem Solving](https://arxiv.org/abs/2612.39227) | Chess / EEG outcome prediction | 4 | 2 | 7 | 13/30 | Predicts whether a player will solve a chess puzzle from brain activity before the first move. The headline 70.7% used feature selection on all the data; the authors report 58.4% when selection is repeated inside each fold, against a 53.0% baseline. 21 participants and 23 puzzles. Useful mainly as a leakage example. Submitted 2026-12-23. |

## arXiv roundup 2026-12-25

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Accounting for Fatigue in NCAA Basketball Using Minutes-Adjusted Plus-Minus](https://arxiv.org/abs/2612.40069) | College basketball / plus-minus and fatigue | 6 | 7 | 6 | 19/30 | Adds two things to regularized plus-minus: a starting value for each player set by minutes per game and team, and a shared drop in value for every minute already played that game. A player loses 1.05 points per 100 possessions after 30 minutes, but the 95% interval (-0.070 to 0.000 per minute) reaches zero. The starting value matters far more: players under 10 minutes a game rate 2.0 lower than under standard plus-minus, those over 30 rate 2.5 higher. 89,707 shifts between Power Four teams, 2021-22 to 2024-25. No held-out test against standard plus-minus. Submitted 2026-12-23. |
| [Opening Wide, Moving Fast: Polymarket Spread Dynamics](https://arxiv.org/abs/2612.35574) | Prediction markets / trading costs, sports against other topics | 5 | 5 | 9 | 19/30 | Measures what it costs to trade in the first 24 hours of about 160,000 Polymarket contracts, October 2025 to March 2026. Sports markets open with a median 3-cent spread, against 8 to 21 cents for other topics, and the median early sports trade does not move the price an hour later. Medians only, no significance tests, and only contracts with at least $5,000 traded. The sample ends the day before new fees began. Submitted 2026-08-07, listed this week (missed by the 12-23 run). |
| [Multi-Scale Persistent Homology for Competitive Collective Systems](https://arxiv.org/abs/2612.30773) | Soccer / topology of tracking data | 5 | 3 | 8 | 16/30 | Groups the 22 players at three distances (2.75, 11.75 and 23 m) and counts the rings they form at each. Mid-size rings appear in 18.8% of frames, against 9.1% for random points inside the same outline. Ten A-League matches. Shows the shape is real, not that it helps predict or explain play. Submitted 2026-11-06, listed this week (missed by the 12-22 run). |
| [Variation in Offensive and Defensive Momentum: A State-Space and Change-Point Analysis of the Golden State Warriors](https://arxiv.org/abs/2612.37023) | NBA / momentum | 3 | 2 | 5 | 10/30 | Fits a momentum model to each of 411 Golden State Warriors games, 2015-16 to 2018-19, and looks for shifts over time. It finds nothing firm: a typical game's 95% interval is more than 1 wide on a scale from -1 to 1, the number of shifts depends on the settings, no shift stays significant after correction, and injuries and the playoffs show no consistent pattern. One team, and a drafting note is still in the text. Submitted 2026-11-26, listed this week (missed by the 12-23 run). |

## arXiv roundup 2026-12-26

Nothing new was listed on arXiv since the 12-25 run. These 26 papers come from a check of the last 180 days: each matched a sports search but was in neither the library nor an earlier roundup.

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [Does a Structural Model Add Anything to the Closing Price? Calibrated forecasting, incremental information, and match leverage in the Italian Serie A](https://arxiv.org/abs/2608.11505) | Soccer / forecasting against the closing price | 6 | 8 | 9 | 23/30 | Asks the right question of a forecast: does it add anything the closing price lacks? Over 7,220 Serie A matches the best weight on a tuned Dixon-Coles model is 0.000, and a shots-on-target version also gets 0.000. The market wins in all seven test seasons (ranked probability score 0.1905 against 0.1972). The model's home-win margin is still better calibrated (slope 0.995 against 1.103), so it suits season simulations and match importance, not betting. One league, no player information. Submitted 2026-08-11, found in the 12-26 backlog check. |
| [Stated, Realized, and Optimal Aiming Strategies for the Tennis Serve: Experimental Evidence from Collegiate Athletes](https://arxiv.org/abs/2607.28500) | Tennis / where to aim a serve | 7 | 7 | 9 | 23/30 | Eight college players named their targets, then hit 567 serves at them. With each player's spread measured, the best aim point can be solved for. Players name targets that are too aggressive, but their real serve centers land closer to the best spot: the remaining gap is clearly nonzero in only 17 of 64 cases. Returner positions were estimated, not recorded. Submitted 2026-07-30, found in the 12-26 backlog check. |
| [NRCD: An Open Database of Collegiate Running with Unified Performance Standardization](https://arxiv.org/abs/2608.14776) | College running / open database | 6 | 7 | 10 | 23/30 | First large open set of US college running results: 143,868 performances by 31,351 athletes, 2003 to 2026, with a Python package (nrcd). Its distance, hill and heat corrections cut a cross-country runner's race-to-race spread by 51% for women and 35% for men. The heat correction is a rule of thumb, and corrections were checked on cross country only. Submitted 2026-08-14, found in the 12-26 backlog check. |
| [Modelling Athletic Ageing Relative to an Estimated Performance Envelope](https://arxiv.org/abs/2608.06635) | MLB / aging curves | 7 | 6 | 9 | 22/30 | Models each player against the best speeds seen at his age instead of the average, with terms for level and pace of aging. Faster players lose sprint speed sooner (correlation -0.80, but a resampling range of -0.83 to -0.11). When a player peaks can be estimated for bolt rate, not for sprint speed. Cites baseballr. Submitted 2026-08-06, found in the 12-26 backlog check. |
| [Isotonic Bradley-Terry Model for Paired Comparison Data](https://arxiv.org/abs/2608.02081) | Soccer, baseball, tennis / rating models | 6 | 6 | 9 | 21/30 | Bradley-Terry ratings that learn the curve from rating gap to win probability instead of assuming a logistic one. Win probabilities improve when training data is scarce, and more widely for the large ATP field. In the small leagues the gain fades as data grows. No home advantage and no change over time. Submitted 2026-08-03, found in the 12-26 backlog check. |
| [Training-Free Off-Screen Player Imputation for Broadcast-Based Spatial Football Analytics](https://arxiv.org/abs/2607.11548) | Soccer / players outside the TV picture | 6 | 7 | 8 | 21/30 | A broadcast camera shows 10 to 16 of 22 players. Ignoring the rest puts pitch control in the hidden area off by 25 to 27 points. A simple rule based on each player's role roughly halves that (12 to 14 points) with no training. Three matches, and a simulated camera that does not zoom. Submitted 2026-07-13, found in the 12-26 backlog check. |
| [Prices, Probabilities, and Parlays: Systematic Bias in Sports Prediction Markets](https://arxiv.org/abs/2607.14430) | Prediction markets / Kalshi sports and parlays | 7 | 8 | 5 | 20/30 | Uses 23 million Kalshi game-winner trades. Prices match results mid-contract and drift in the last ten minutes. Cross-game parlays cost more than the product of their legs, but only the long ones: the median ratio is 0.99 to 1.00 for 2 to 4 legs, 1.07 at eight and 1.31 at eleven. The abstract does not say so. 12,639 parlays over 15 days, and only 57 and 12 of them at ten and eleven legs. Submitted 2026-07-15, found in the 12-26 backlog check. |
| [Baseball, An Extensive-Form Game-Theoretic Duel](https://arxiv.org/abs/2607.29041) | MLB / pitcher against batter as a game | 7 | 5 | 8 | 20/30 | Solves a whole plate appearance as a game of hidden choices, pitch by pitch, scored in runs. It also gives the cost of a poor choice at each count. The worked example is cut down to three balls, two strikes and three pitch types, uses April 2024 league-wide data, and compares swing rates with real ones only in a figure. Submitted 2026-07-31, found in the 12-26 backlog check. |
| [Estimating the Time Advantage of Split-Staggered Starts in Record-Breaking Middle-Distance Races](https://arxiv.org/abs/2609.10833) | Track / split starts and records | 7 | 5 | 8 | 20/30 | Many recent distance records used a split start, which spares some runners the crowded first turn. Estimates its worth at 0.1 to over 1 second. Without it, the 2026 mile record of 3:42.66 becomes about 3:43.3 to 3:43.5, behind the 1999 record. The size depends on model assumptions. One author, not peer reviewed. Submitted 2026-09-09, found in the 12-26 backlog check. |
| [Bayesian Conway-Maxwell-Poisson model with spike-and slab priors for dispersed count data with application to football scores](https://arxiv.org/abs/2607.18009) | Soccer / goal counts | 6 | 5 | 8 | 19/30 | Lets each team's goals vary more or less than a Poisson model allows. Fit improves in all five Premier League seasons tested. In 2023-24 forecasts the gain is almost all in over/under 2.5 goals (0.974 to 0.929); match results barely move (1.327 to 1.326). Which teams stand out changes from season to season. Submitted 2026-07-20, found in the 12-26 backlog check. |
| [FIFA World Cup 2026 as a Contamination-Free Benchmark for LLM Forecasting Agents: Four Models, a Bookmaker, and 104 Matches](https://arxiv.org/abs/2607.17765) | Soccer / language models as forecasters | 5 | 5 | 9 | 19/30 | Four AI models forecast all 104 matches of the 2026 World Cup before kickoff. They made the same top pick 92% of the time and none beat the betting market's Brier score. Betting returns ran from -18% to +10%, and always backing the favorite beat all four. One tournament, and mostly one book's opening odds. Submitted 2026-07-20, found in the 12-26 backlog check. |
| [An Adaptive Glicko-2 Rating Framework for Probabilistic Football Forecasting and Season Simulation](https://arxiv.org/abs/2607.01722) | Soccer / ratings from margin and shots | 5 | 5 | 8 | 18/30 | Weights each Glicko-2 update by winning margin and shot balance. On 1,140 Premier League matches the Brier score falls from 0.5928 to 0.5891, a small but clear gain; Bet365 scores 0.5800. It gives away teams too little chance by 4.6 points. The test seasons are old, 2013-14 to 2015-16. Submitted 2026-07-02, found in the 12-26 backlog check. |
| [Space-Creating versus Dead Possession: An Off-Ball Possession-Quality Index for Broadcast Football](https://arxiv.org/abs/2608.09887) | Soccer / useless possession | 6 | 6 | 6 | 18/30 | Flags possessions that go nowhere while a team is level or behind. Across 103 World Cup matches the flag goes with fewer points (r = -0.37), even after accounting for on-ball value. Of 31 flagged clips checked on video, 74% gained no space. Same-match association, not a forecast, and the clips were hand-picked. Submitted 2026-08-10, found in the 12-26 backlog check. |
| [The Favorite-Longshot Bias in Prediction Markets: Evidence from Polymarket](https://arxiv.org/abs/2609.12878) | Prediction markets / longshot bias on Polymarket | 6 | 6 | 6 | 18/30 | Across 588 million Polymarket trades, longshot buyers lose and favorite buyers gain a little in crypto and politics. Sports is the exception: longshots earned a positive return and favorites did not do so consistently. The overall answer flips with how contracts are grouped, so treat any single bias number with care. Submitted 2026-09-11, found in the 12-26 backlog check. |
| [How Efficient Are Prediction Markets? Evidence from 766 Million Polymarket Trades](https://arxiv.org/abs/2612.15568) | Prediction markets / Polymarket efficiency | 6 | 7 | 5 | 18/30 | Tests 491,202 Polymarket markets. A boosted-tree model does no better than the price (AUC 0.9554 against 0.9563), and trading strategies lose 14% to 53% after costs. The apparent mispricing of favorites sits in tiny markets: the median sports one had traded $37. Weight by volume before calling a price wrong. Submitted 2026-09-07, found in the 12-26 backlog check. |
| [Ranking-based competitive balance measures in Formula One](https://arxiv.org/abs/2607.23303) | Formula 1 / competitive balance | 5 | 4 | 8 | 17/30 | Measures how much the running order changes within and between races, 1950 to 2024 (1,125 races), giving more weight to the front. The last two decades are the least balanced on record. Finds three breaks in the trend, which the authors tie to rule changes. The weights barely change the picture. Submitted 2026-07-25, found in the 12-26 backlog check. |
| [LOPMM: A Low-Order Parlay Market Maker](https://arxiv.org/abs/2607.18299) | Prediction markets / pricing parlays | 7 | 5 | 5 | 17/30 | A way to make markets in parlays by sharing information from shorter ones to longer ones. Replaying 83 Kalshi NBA games, separate books lose $174,050 and this method makes $31. 87% of parlay trades had 13 legs or fewer. A chain of valid trades could still drain it, and the authors leave that open. Submitted 2026-07-13, found in the 12-26 backlog check. |
| [Drivers of Success: A Bayesian State-Space Model to Disentangling Latent Driver and Constructor Abilities in Formula One](https://arxiv.org/abs/2608.04629) | Formula 1 / driver against car | 6 | 5 | 5 | 16/30 | Splits qualifying times and race order into driver and car ability that change race by race, over 160 races from 2014 to 2021. Drivers are steadier; cars move more and often matter more. Compares no rival model and makes no out-of-sample forecast. Submitted 2026-08-05, found in the 12-26 backlog check. |
| [The Effective Gravitational Field of the Ball in Association Football](https://arxiv.org/abs/2608.20395) | Soccer / movement toward the ball | 5 | 3 | 8 | 16/30 | Outfield players drift toward the ball at about 0.9 m/s on average, and the pull stays roughly flat with distance instead of fading. It weakens near the goals, where only defenders move away. Ten matches. Describes play well but links it to no result. Submitted 2026-07-01, found in the 12-26 backlog check. |
| [Vector field theory in motion: Revealing latent potentials in soccer dynamics](https://arxiv.org/abs/2607.27838) | Soccer / team movement as a field | 6 | 4 | 5 | 15/30 | Turns ball and player movement into smooth maps of flow, with a pattern specific to each team. The abstract says an entire season; the text says 100 matches from the first ten rounds of LaLiga 2019-20. No forecast test. Submitted 2026-07-30, found in the 12-26 backlog check. |
| [A behavioral principle underlying attacker-defender interactions in soccer](https://arxiv.org/abs/2607.05845) | Soccer / one-on-one duels | 7 | 4 | 3 | 14/30 | From 306 J1 League games: a defender tries to match the attacker's speed and direction over the next moments, and the attacker moves first to stop that. A clean, testable idea. It does not yet show that following it wins the duel. Submitted 2026-07-07, found in the 12-26 backlog check. |
| [Scoreboard pressure and batting performance in T20 cricket: A state-dependent DCCA approach](https://arxiv.org/abs/2612.15543) | T20 cricket / scoreboard pressure | 4 | 3 | 7 | 14/30 | Tracks how required run rate and wickets move together in IPL chases. The link weakens as the required rate rises. Match state explains very little of the variation, and the turning point is uncertain. Submitted 2026-09-01, found in the 12-26 backlog check. |
| [Chess on Ice: Curling Tactical Decision-Making via Backward Induction and Deep Reinforcement Learning](https://arxiv.org/abs/2608.02379) | Curling / shot choice | 6 | 4 | 4 | 14/30 | Teaches an agent to choose curling shots without human examples. It ties a hand-written strategy, but in the four-stone version tested the team with the last stone wins 97% of the time, so nothing could have done better. Single ends only, no sweeping. Submitted 2026-08-03, found in the 12-26 backlog check. |
| [Topological Data Analysis and Graph-Theoretic Approaches for Tennis Match Prediction](https://arxiv.org/abs/2607.23509) | Tennis / network features | 4 | 4 | 6 | 14/30 | Adds shape-of-network features to tennis forecasts. Accuracy is 66.2%, and the authors put the gain from the new features at 0.2 points over rankings and simple network measures. The split was random, not by date, and on one later tournament it got 20 of 35 right. Submitted 2026-07-26, found in the 12-26 backlog check. |
| [A Hidden Markov Analysis of Wet-Weather Tyre Crossover in Formula One](https://arxiv.org/abs/2611.14538) | Formula 1 / when to change to wet tires | 4 | 3 | 6 | 13/30 | Combines a hidden rain state with a lap-time rule for leaving slick tires. It picks lap 27 of the 2024 British Grand Prix, the lap most teams chose, but a different setting moves it to lap 20. The rule was built and tested on the same race, as the authors say. Submitted 2026-10-14, found in the 12-26 backlog check. |
| [Gap distributions between successive personal bests in cricket: Data and Models](https://arxiv.org/abs/2608.01882) | Cricket / gaps between personal bests | 4 | 2 | 5 | 11/30 | The gaps between a batter's personal bests follow a power law with exponents of 0.80 to 0.84. Shuffling the order of innings moves them to 0.94 to 0.98, so career order matters. Leading players only, and no use for forecasting is shown. Submitted 2026-08-03, found in the 12-26 backlog check. |

## arXiv roundup 2026-12-27

arXiv posts no new papers on weekends. These 29 come from a second check of the last 180 days, with more search terms than the 12-26 one, including the ten papers that run listed as a possible next batch.

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [What a Shorter Contest Really Costs: Serial Dependence, Effective Trials, and Evidence from a Rule Change in Professional Esports](https://arxiv.org/abs/2610.05251) | Esports / how much a shorter match costs | 7 | 6 | 8 | 21/30 | Shortening a contest costs less than the usual math says when rounds are not independent: a 20% cut loses about 5% of discriminating power, not 11%. Counter-Strike cut its rounds from 30 to 24, and over 72,576 maps discrimination fell 10% overall and 35% near the switch. A new game engine arrived at the same time, so the drop cannot be pinned on length. Submitted 2026-10-04, found in the 12-27 backlog check. |
| [LLM-SoccerArena: Benchmarking LLMs on Real-World Predictions in Sports](https://arxiv.org/abs/2607.24573) | Soccer / language models as forecasters | 6 | 5 | 9 | 20/30 | Seven AI models forecast the 2026 World Cup live. The best one and the bookmaker consensus have the same Brier score (0.497), and none of the 21 model-to-model gaps is significant. Web access helped by only 0.023. The platform stays open for league play. One tournament so far. Submitted 2026-07-27, found in the 12-27 backlog check. |
| [Do In-Match Hydration Breaks Alter Match Momentum? A Within-Match Case-Crossover Analysis of the 2026 FIFA World Cup](https://arxiv.org/abs/2607.19783) | Soccer / hydration breaks and momentum | 6 | 5 | 9 | 20/30 | The 2026 World Cup forced a break near minute 22 of each half. The leading side did fade afterward, but it fades just as fast without a break. Uses non-break minutes of the same match as the comparison. 99 matches, too few to rule out a small effect, and momentum is a vendor index. Submitted 2026-07-22, found in the 12-27 backlog check. |
| [When do prophets profit in prediction markets?](https://arxiv.org/abs/2607.06166) | Prediction markets / turning accuracy into profit | 8 | 7 | 5 | 20/30 | Shows how to size bets so that beating the market on a scoring rule guarantees expected profit. In a test on 94,453 AI forecasts, it out-earned five other staking rules for the models that beat the market (the Kelly version had no cap on stakes). The live test made $161 on $200, but without its three best markets it lost money. Assumes enough liquidity. Submitted 2026-07-07, found in the 12-27 backlog check. |
| [Sorting, Not Calibration: A Price-Blind Comparison of Language Models and Prediction Markets](https://arxiv.org/abs/2612.19068) | Prediction markets, mostly sports / models against prices | 6 | 6 | 8 | 20/30 | Eight language models that never saw a price all lose to Polymarket and Kalshi. The gap is not calibration: 79% to 99% of it is failure to separate likely from unlikely, so rescaling cannot fix it. The models also miss together, and averaging them does not catch the market. Three short windows, about 73% to 82% sports. Submitted 2026-09-30, found in the 12-27 backlog check. |
| [DShuttleNet: A Badminton Doubles Dataset for Evaluating Team Coordination](https://arxiv.org/abs/2610.14016) | Badminton doubles / open dataset | 5 | 5 | 8 | 18/30 | First public stroke-by-stroke set for badminton doubles: 58 elite matches, 4,483 rallies and 54,141 shots, with an expert label for why each rally was lost. Adds measures of partner spacing and coverage. The loss reasons are judgment calls. Submitted 2026-09-29, found in the 12-27 backlog check. |
| [Pitwall: Faithful Natural-Language Race-Strategy Briefings from a Calibrated Real-Time Monte Carlo Engine](https://arxiv.org/abs/2607.06495) | Formula 1 / live race simulation | 6 | 6 | 6 | 18/30 | A live race simulator that writes briefings and checks every sentence against the simulated state. On 2025 and 2026 races held out of the fit, the winner was among its top three picks 90.3% of the time. A better overtaking model did not improve race forecasts. No rain, and rivals do not react to the car being studied. Submitted 2026-07-07, found in the 12-27 backlog check. |
| [WorldCup Arena: Prospective, Leakage-Free Evaluation of Frontier LLMs on a Live Tournament](https://arxiv.org/abs/2608.04008) | Soccer / language models as forecasters | 5 | 5 | 8 | 18/30 | Six AI models picked all 104 World Cup matches before kickoff and got 63.9% right; always taking the bookmaker favorite got 64.4%. They took that favorite 86% to 90% of the time and predicted 8 to 14 draws when 27 happened. Submitted 2026-08-04, found in the 12-27 backlog check. |
| [Three Centuries of the Laws of Cricket Reveal Core Principles of the Evolution of Regulatory Mechanisms](https://arxiv.org/abs/2607.05586) | Cricket / how the laws grew | 7 | 2 | 9 | 18/30 | Tracks 268 years of the Laws of Cricket. The rule book grows exponentially over time but more slowly than matches played, and its structure changes in sudden jumps, with focus moving from play to officiating. History of rules, not of performance. Submitted 2026-07-06, found in the 12-27 backlog check. |
| [Volatility in Prediction Markets: A Structural Approach](https://arxiv.org/abs/2607.08199) | Prediction markets / price volatility on Kalshi | 6 | 6 | 6 | 18/30 | Predicts how much a Kalshi price will move from the price level, time to the deadline, spread and volume. One parameter beats a standard GARCH model by 15% on interval score, tested on 41,348 contracts. Single-game sports prices jump on events, which the model leaves out. Submitted 2026-07-09, found in the 12-27 backlog check. |
| [Modeling Risks with Masked Causes and Variable Exposure](https://arxiv.org/abs/2611.18889) | Youth sports / concussion rates by sport | 6 | 6 | 6 | 18/30 | Estimates injury rates per hour when a survey records the injury but not the activity. Per hour played, football has 2.46 times the concussion rate of the other reported sports (95% interval 1.37 to 4.43) and soccer 2.41 (1.45 to 4.00). Injuries and hours are parent-reported. Submitted 2026-11-13, found in the 12-27 backlog check. |
| [Double elimination formats for a 64-team FIFA World Cup](https://arxiv.org/abs/2607.10422) | Soccer / a 64-team World Cup | 5 | 5 | 7 | 17/30 | Simulates double elimination for a 64-team World Cup. No match is meaningless, total matches stay at 111 to 125 against 127, and the top team wins 35.0% of the time instead of 29.4%. The cost: a champion could need 11 matches instead of 7, and weak teams go home after two. Submitted 2026-07-11, found in the 12-27 backlog check. |
| [WorldCupArena: Fine-Grained Evaluation of Language Models and Deep-Research Agents on Football Forecasting](https://arxiv.org/abs/2607.18084) | Soccer / language models as forecasters | 5 | 4 | 8 | 17/30 | Thirteen AI systems forecast the 2026 World Cup. The best got 70.7% of results right, a group of fans 69.7% and a bookmaker 68.3%. Letting models search the web did not reliably help. Scorelines, lineups and events separate the models more than results do. Submitted 2026-07-20, found in the 12-27 backlog check. |
| [H-VAEP and H-xT: Valuing Offensive On-the-Ball Actions in Handball by Estimating Probabilities](https://arxiv.org/abs/2608.12926) | Handball / valuing actions | 6 | 6 | 5 | 17/30 | First full versions of Expected Threat and VAEP for handball, over five Bundesliga seasons. Score bands work better than exact scores, and longer histories let the model recognize the team instead of the play, so it uses three actions. Attack only. Submitted 2026-08-13, found in the 12-27 backlog check. |
| [Prompt, Probe, Train, or Annotate? Single-camera sports video understanding in amateur settings](https://arxiv.org/abs/2609.28049) | Volleyball / stats from one amateur camera | 6 | 7 | 4 | 17/30 | Tests four ways to turn single-camera amateur video into stats, on 66 matches and 46,648 labeled contacts. Volleyball rules recover the rally score almost perfectly. Naming the player is the unsolved part: only 56.5% of contacts even carry a jersey number in the labels. One sport and region. Submitted 2026-09-23, found in the 12-27 backlog check. |
| [SoccerNet 2026 Challenges Results](https://arxiv.org/abs/2607.07320) | Soccer / video benchmarks | 3 | 5 | 8 | 16/30 | Results of the yearly SoccerNet contest: 427 teams, five tasks. Every winner beat its baseline, but guessing the next ball action is still hard (24.1 mean average precision). Useful as a map of what video models can and cannot do. Submitted 2026-07-08, found in the 12-27 backlog check. |
| [BasketEvent: Understanding Who Did What and When in Basketball Videos](https://arxiv.org/abs/2607.21267) | NBA / events from broadcast video | 5 | 5 | 5 | 15/30 | A dataset of 34,931 clips from 226 NBA games that ties each event to the player who made it. The model raises F1 from 0.46 to 0.68 over the best rival. Not yet accurate enough to replace play-by-play, and only 1,000 samples have exact times. Submitted 2026-07-23, found in the 12-27 backlog check. |
| [AI World Cup 2026: Benchmarking Large Language Models for End-to-End Football Tournament Prediction](https://arxiv.org/abs/2608.03416) | Soccer / language models as forecasters | 4 | 3 | 8 | 15/30 | Ten AI assistants each filled in one full World Cup bracket. The winner was the only one to pick Spain, and total score tracked knockout points (r = 0.99) but not group-stage accuracy. Stated confidence was unrelated to accuracy. One run per model, so the ranking is mostly luck. Submitted 2026-08-04, found in the 12-27 backlog check. |
| [Learning Latent Memory States from Longitudinal Athlete Monitoring Data](https://arxiv.org/abs/2608.06290) | Soccer / athlete monitoring | 4 | 3 | 8 | 15/30 | Turns recent training and wellness history into a reusable table of athlete states with uncertainty. It scores 0.73 against 0.40 for simple averages, on a quality index the paper itself defines. Two teams, 66 athletes, and gains on only some wellness targets. Submitted 2026-08-06, found in the 12-27 backlog check. |
| [The Best Are Always the Best: COVID-19 Lockdown Stringency and the Dispersion of Olympic Medal Outcomes](https://arxiv.org/abs/2608.16325) | Olympics / lockdowns and medals | 4 | 3 | 7 | 14/30 | Stricter COVID lockdowns did not change average medal counts from 2016 to 2020, but among smaller nations the changes were three to six times more spread out. The result disappears with a top-10 cut for the dominant nations. Submitted 2026-08-17, found in the 12-27 backlog check. |
| [New perspectives for the fitness fatigue model: how to revisit questions about the science of sports training from the perspective of systems control theory](https://arxiv.org/abs/2609.26506) | Training load / fitness-fatigue model | 4 | 4 | 6 | 14/30 | Recasts the 50-year-old fitness-fatigue model in control theory, so a training plan for a target date can be solved for directly instead of searched for by simulation. A tutorial with no athlete data; the authors say it still needs validation. Submitted 2026-09-22, found in the 12-27 backlog check. |
| [When should one stop the most exciting game? Sequential Inference for win-martingales](https://arxiv.org/abs/2608.12291) | Prediction markets / when to stop watching | 6 | 2 | 6 | 14/30 | Works out when to stop watching a win probability and call the result, given a cost of waiting. Covers several standard models of how a game unfolds, and the stopping line can move up and down over time. Pure mathematics, with no game data. Submitted 2026-08-12, found in the 12-27 backlog check. |
| [Monocular Badminton Speed Estimation with Air Drag and Court Geometry](https://arxiv.org/abs/2611.00031) | Badminton / shot speed from one phone | 5 | 5 | 4 | 14/30 | Estimates shuttle speed from one phone by fitting gravity and drag. Requiring the path to cross the net plane cuts the typical error from 13.3% to 8.6%. Measured against a two-camera estimate, not radar, on 51 shots from two sessions. Submitted 2026-10-05, found in the 12-27 backlog check. |
| [On-Demand Combinatorial Event Markets on Kalshi: Instantiation, Concentration, and Effective Market Breadth](https://arxiv.org/abs/2609.17610) | Prediction markets / Kalshi combination markets | 4 | 4 | 5 | 13/30 | Kalshi created 7.6 million combination markets in one week, about 1.09 million a day. One collection holds 94.8% of them, and only 35% showed any volume or open interest. Count events and traded markets, not tickers. One week, no trade history. Submitted 2026-09-14, found in the 12-27 backlog check. |
| [A PDE-Based Model of Runner Flow in Mass Participation Events](https://arxiv.org/abs/2610.35206) | Running / crowd flow in a marathon | 4 | 4 | 5 | 13/30 | Models marathon runners as a flow, using 2,967 finishers of the 2023 Columbus Marathon. Letting speed vary over time cuts the average finish-time error from 4.4% to 2.4%, but the flow error (RMSE) got worse at all five checkpoints, which the text does not mention. Fitted and checked on the same race. Submitted 2026-10-26, found in the 12-27 backlog check. |
| [Algorithmic Accuracy or Popular Parroting? Large Language Models and Crowd Bias in the FIFA World Cup 2026](https://arxiv.org/abs/2612.15518) | Soccer / do language models copy the crowd | 4 | 3 | 6 | 13/30 | Thirty AI models agree almost completely on World Cup winners (agreement of 0.90 to 0.96), and telling them to ignore ratings barely changes it. Asking several models is close to asking one. The claim that they repeat public opinion is inferred, not tested directly. Submitted 2026-08-24, found in the 12-27 backlog check. |
| [From Score Matrices to Football-Aware Match-State Simulation: An Auditable LLM Harness for Exact-Score Reranking](https://arxiv.org/abs/2608.05030) | Soccer / exact scores with a language model | 4 | 3 | 5 | 12/30 | Adds an AI model to a Dixon-Coles forecast. Exact-score hits rise from 10.0% to 14.7% on 150 Premier League matches, but win-draw-loss picks do not improve. The author calls it exploratory: the matches were used in development and the AI may remember results. Submitted 2026-08-05, found in the 12-27 backlog check. |
| [Generalized Fiducial Inference for Hybrid Discrete-Continuous Count Data: Theory and Application](https://arxiv.org/abs/2609.38611) | Women's soccer / tracking-count statistics | 5 | 3 | 4 | 12/30 | A faster way to put intervals on hundreds of tracking counts per player. In 216 sessions from 17 players, position and age patterns appear, but shuffling the player labels gives patterns just as strong, so they are not evidence. Statistical method first. Submitted 2026-09-29, found in the 12-27 backlog check. |
| [Multimodal Injury Risk and Performance Prediction in Tennis Using Weighted Ensemble Learning](https://arxiv.org/abs/2608.21530) | Tennis / injury risk and readiness | 4 | 4 | 2 | 10/30 | Combines wearables, surveys, jumps and video into a readiness score for nine college players. The injury models are weak (AUC 0.61 to 0.65). A reported R² of 0.993 for physical capability on so few players should not be trusted. A pilot. Submitted 2026-08-21, found in the 12-27 backlog check. |

## arXiv roundup 2026-12-28

| Paper | Sport | N | P | R | Score | Takeaway |
|---|---|--:|--:|--:|--:|---|
| [How Much Velocity Does Off-Ball Space Value Need? A Broadcast-Viewport Benchmark](https://arxiv.org/abs/2609.10801) | Soccer / player speed in broadcast pitch control | 6 | 5 | 9 | 20/30 | Tests when player speed matters for pitch control built from TV footage. Leaving speed out adds 1.5 to 1.8 points to the average error of the map but only 0.12 to 0.19 to a team's share of the pitch. Guessing the position of players off camera is the bigger problem: it under-credits the defending team near its own goal by 5 to 9 points. Three public Metrica matches, first halves, and one control model. Submitted 2026-09-09, found in the 12-28 backlog check. |
| [ShuttleArena: Interpretable Self-Play in Physics-Based Badminton](https://arxiv.org/abs/2608.25246) | Badminton / simulated singles rallies | 5 | 3 | 7 | 15/30 | A badminton simulator in which an agent learns by playing itself where to hit and where to move next. With the shots held fixed, its learned recovery positions beat always returning to the center by about 250 Elo points over five seeds. Its rallies are shorter than those of professionals, and it has no fatigue or deception, so it is not evidence about real tactics. Submitted 2026-08-26, found in the 12-28 backlog check. |
| [The triumphs and tragedies of fandom: Emotional arcs in NFL tweets](https://arxiv.org/abs/2607.18461) | NFL / fan mood on Twitter | 5 | 3 | 4 | 12/30 | Tracks the mood of NFL tweets, 2011 to 2014, on a 1 to 9 happiness scale. Winners' and losers' tweets start level (6.14 and 6.09), both drop after kickoff, and separate only after halftime, ending at 6.12 and 5.77. Fan regions run from 121 km (Ravens) to 782 km (Seahawks), but oceans and borders distort them. Word counting, old data, and no longer open to collect. Submitted 2026-07-20, found in the 12-28 backlog check. |
