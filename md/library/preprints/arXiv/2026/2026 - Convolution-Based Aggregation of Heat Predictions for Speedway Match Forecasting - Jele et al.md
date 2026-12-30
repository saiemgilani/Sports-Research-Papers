<!-- source: library/preprints/arXiv/2026/2026 - Convolution-Based Aggregation of Heat Predictions for Speedway Match Forecasting - Jele et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.20819 -->
<!-- authors: Łukasz Jeleń; Alicja Jeleń; Rafał Gurgurewicz -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Convolution-Based Aggregation of Heat Predictions for Speedway Match Forecasting

                                             Convolution-Based Aggregation of Heat Predictions for Speedway
                                                                  Match Forecasting
                                                                 Łukasz Jeleń1 , Alicja Jeleń2 and Rafał Gurgurewicz3
                                         1
                                             Faculty of Computer Science and Telecommunications, Wrocław University of Science and
                                                                           Technology, Wrocław, Poland
                                             2
arXiv:2612.20819v1 [cs.LG] 13 Dec 2026




                                               Foundation for the Support of Innovation, Research and Development, Wrocław, Poland
                                                                          3
                                                                            GuruStats, Warszawa, Poland


                                                                                           Abstract
                                                   A speedway match consists of 15 four-rider heats with five main outcomes, and the final
                                                score is the sum of heat results. We propose a convolution-based forecasting method that
                                                combines calibrated heat-level distributions into a final margin distribution updated after each
                                                heat. Heat results are predicted from Elo-based rider ratings, starting gates and heat number with
                                                multinomial logistic regression or gradient-boosted trees, and calibrated by temperature scaling.
                                                The calibrated heat distributions are convolved into the distribution of the final match margin,
                                                from which win, draw and loss probabilities follow. The proposed method was evaluated on 587
                                                matches in the PGE Ekstraliga from 2017 to 2025 in a rolling-origin design, together with a frozen
                                                hold-out test on the 2024 and 2025 seasons. The method matches a team rating before the match
                                                and lowers the log-loss by 0.024 once the last two heats are nominated, while each in-play update
                                                takes less than a millisecond. We also propose a latent match effect with a closed-form Bayesian
                                                update that corrects the under-dispersion caused by assuming independent heats, raising the
                                                coverage of the nominal 80% prediction interval from 73% to 82%. The approach applies to any
                                                outcome that is a sum of predictable discrete subevents.
                                                Keywords: probabilistic forecasting, convolution, calibration, speedway forecasting


                                         Introduction
                                         Many systems produce a cumulative quantity that is the sum of a known number of discrete, noisy
                                         subevents such as the energy of a pulse train, the number of defects in a batch, or the score of
                                         a match. When each subevent can be forecast individually, the distribution of the aggregate is
                                         obtained by convolution, and the forecast can be updated exactly as subevents are observed. This
                                         paper studies such a compositional forecasting method in motorcycle speedway, a sport with an
                                         unusually clean structure.
                                         In the PGE Ekstraliga in Poland, the world’s strongest speedway league, a match consists of 15
                                         heats. In each heat, two riders of the home team meet two riders of the away team over four laps.
                                         The riders score 3, 2, 1 and 0 points depending on the finishing position. Apart from rare exclusions,
                                         a heat therefore ends with one of five team results: 5:1, 4:2, 3:3, 2:4 or 1:5. The line-up of heats 1-13
                                         is fixed before the match, and the riders for heats 14 and 15 are nominated by the team managers
                                         after heat 13. The team with the most points after heat 15 wins the match, and a draw at 45:45 is
                                         also possible.



                                                                                                1

In the literature, speedway has received little attention in forecasting. Kaczorek et al. [1] recently
predicted individual riders’ points in a heat. Nevertheless, no published model links heat-level
predictions to match-outcome probabilities nor is there a model that updates these probabilities
during a match. These models might be valuable to broadcasters, team analysts, and anyone
interested in live match estimates.
In this paper, we introduce a forecasting framework for speedway match prediction. The proposed
method uses a discrete convolution, which combines calibrated heat-level distributions and is updated
after each heat. To evaluate the framework, we use a frozen hold-out set alongside a rolling-origin
setup [2] on twelve seasons of data. The performance is demonstrated against both pre-match
and in-play baselines. Additionally, we analyze the limitations of assuming independent heats
by incorporating a latent match effect with a closed-form Bayesian update, effectively correcting
under-dispersion in the predicted margin distribution.


Related Work
The literature review was performed across five main themes. The first was match-level modeling,
which is a widely used outcome model in sport. In football, independent [3] and dependent [4, 5]
Poisson models of goals are standard. The dynamic versions allow team strengths to evolve as state-
space processes [6, 7]. Furthermore, rating systems such as Elo [8] and its Bayesian extensions [9]
summarize strength as one number per competitor and provide effective baselines without additional
complexity [10]. With the development of machine learning, models relying on engineered features
have become increasingly popular [11, 12]. However, a review by Bunker and Susnjak [13] on the
application of machine learning techniques for predicting team sport results noted that performance
gains over simple rating baselines are often small. Similarly, Štrumbelj and Šikonja [14] as well as
Wunderlich and Memmert [15] reported that bookmaker odds serve as a strong predictive benchmark
when available. However, no consistent historical archive of odds was accessible for this study.
Another explored area was the composition of match level prediction based on smaller units. Here,
tennis is the best example of this strategy, where scoring rules are a combination of point by point
win probabilities into a game, set, and match results, automatically producing live in play predictions
[16, 17]. Speedway follows a similar cumulative structure but with simpler composition rules. It
uses a fixed number of heats, each described by a discrete probability distribution that is added
together to produce the final score. The main difference here is that, in tennis, the probability of
winning a point is usually assumed constant throughout a match. In speedway, rider pairs change
from heat to heat and this requires a unique probability distribution.
A similar approach is used in in-play forecasting strategy, where a compositional structure was
substituted with a probability function. This function like a Brownian motion approximation [18], a
Bayesian model of goalscoring rates [19] or a dynamically updated calibration [20] binds current
score, the time remaining and pre match player strength and determines an in-play win probability.
The fourth theme addresses model calibration and evaluation, where forecasting models must be
both calibrated and sharp [21]. Standard post hoc calibration techniques include Platt, isotonic
scaling [22] and temperature scaling [23]. In the Methods section, we describe the proper scoring
rules that are used throughout this study. In speedway, the fifth area of literature exploration, except
for rider point prediction at a heat level of Kaczorek et al. [1], the existing speedway literature
focuses mainly on starting gate advantage [24] and reaction times [25]. Both areas demonstrate the
heat level dynamics what gives a strong rationale for the direct application of a compositional model.


                                                   2

Dataset
For the purpose of this study, we used a GuruStats PGE Ekstraliga statistics for heats from 2014
to 2025 [26], collected and maintained by one of the authors. Matches with less than 15 heats or
nonstandard scores were removed leaving 774 matches with a total of 11610 heats. To verify the data,
a random sample of 7 matches per season, for a total of 84 matches was checked against the official
match records published by Speedway Ekstraliga, and no discrepancies were found. Furthermore,
points recorded as letter codes for exclusion, fall, tape or engine failure were converted to zero. In a
typical speedway match, each can have one of the five results summarized in Table 1. The 3:3 results
from two different orders, what explains the most frequent appearance in the dataset. Additionally,
the heat result is expressed as the home margin m = H − A. Irregular results caused by exclusions
are very rare, only 0.52% of all heats and therefore they were mapped to the nearest main class.

                            Table 1: Heat results, home finishing positions.

                   Result   Home positions                     Margin m   Frequency
                     5:1    1st and 2nd                              +4        20.4%
                     4:2    1st and 3rd                              +2        19.3%
                     3:3    1st and 4th or 2nd and 3rd                0        35.3%
                     2:4    2nd and 4th                              −2        13.9%
                     1:5    3rd and 4th                              −4        11.1%


To test the proposed framework, we split the dataset to training, validation and test sets and this
split was kept frozen. For training we have used results from seasons 2014-2022 with 569 matches,
season 2023 with 68 matches served as validation and seasons 2024 and 2025 consisting of 137
matches was used for testing. Because 137 matches give wide confidence intervals, we also run a
rolling-origin evaluation [2], where each season s from 2017 to 2025 is predicted by models trained
on seasons before s, with calibration based on season s − 1. This pipeline allowed us to obtain 587
out of sample matches.


Methods
In this section, we describe a forecasting framework for speedway matches that aggregates heat
level outcome distributions into overall match predictions. The proposed approach starts with the
calculations of rider rating and is followed with feature engineering for individual heats used by the
compositional model that is then applied to predict individual heat results and match outcome.
To determine rider’s rating, we have applied an Elo system, which is a self-correcting rating scheme
that updates a competitor’s skill rating [8]. It is based on the difference between their actual match
outcome and their expected probability of winning. In the proposed framework, the Elo rating is
updated after every heat from the four cross team pairs:

                                                         1
                                       Eij =                         ,                              (1)
                                               1 + 10(Rj −Ri )/400

                                    Ri′ = Ri + Ki
                                                    ∑︂
                                                         (Sij − Eij ) ,                             (2)
                                                     j


                                                    3

where Ki = 40, 30 or 20 for riders with fewer than 75, 75 to 150 and more than 150 career heats [1].
Ratings are frozen at the start of each match, so a pre-match forecast doesn’t use any information
from the current match.
With the updated rider ratings used as a primary input, we built a heat-level classifier that predicts
each heat margin. For a given heat j, the feature set consist of the sorted ratings for each scheduled
rider of both teams, their starting gates, the mean rating of each team, rating differences, and the
heat number. Because the reserves used during the match are not known in advance, the algorithm
always uses the scheduled rider. The only exception is when a rider replacement is declared before
the match. Heats 14 and 15 are nominated during the match and after heat 13, therefore, before
that point their features are replaced by each team’s two highest rated riders, which we refer to as
the top 2 proxy. For these heats, a second model without gate features is used. To estimate the
probabilities over the heat outcome classes c ∈ {−4, −2, 0, +2, +4}, a multiclass classifier such as
gradient-boosted trees (XGB) or multinomial logistic regression (LR) is used [27]. Hyperparameters
were fixed in advance to 400 trees of depth 3, learning rate 0.03, and subsampling 0.8. They were
not tuned and the probabilities were calibrated by temperature scaling on the validation season
according to Eq. 3.

                                                   exp (zjc /T )
                                        pj (c) = ∑︁      (︁       )︁ ,                                    (3)
                                                   c′ exp zjc′ /T

where zjc are the log probabilities of the classifier and T is fitted by minimizing the validation
log-loss.
Furthermore, if we assume that heats are conditionally independent, the probability mass function
(pmf ) of the final match margin M can be calculated by convolving the individual heat pmf ’s. After
observing k heats with an accumulated home margin sk , the distribution over the remaining heats is
convolved and shifted by the current score:


                              P (M = m | k) = (δsk ∗ pk+1 ∗ . . . ∗ p15 ) (m).                            (4)

The final score probabilities are determined directly from the accumulated pmf, according to:

                     ∑︂                                                                ∑︂
        P (home) =         P (M = m),    P (draw) = P (M = 0),            P (away) =         P (M = m).
                     m>0                                                               m<0

Because the overall margin is bounded within [−60, +60], the pmf is evaluated on a fixed 151-point
grid, reducing each convolution with a 5-point heat pmf to five shifted additions. This allows for no
more than 15 × 5 × 151 scalar operations for a complete update. This takes under 1 ms on a single
CPU core with NumPy and therefore allows for real-time forecast refreshes after every heat.
Typical match conditions like track preparations, local weather, and team performance on the day
can produce positive correlation between heat results within the same meeting. To capture this
intra-match dependence, we introduce a latent match-level random shift µ:

                                                                         (︂   )︂
                              mj = E [mj ] + µ + εj ,        µ ∼ N 0, σµ2 ,                               (5)

where εj has the heat model variance vj . Approximating εj as Gaussian, the posterior of µ after
observing k heats with residuals ej = mj − E [mj ] is Gaussian with precision λk and mean µ̂k :

                                                      4

                            λk = σµ−2 +         vj−1 ,       µ̂k = λ−1         ej vj−1 .
                                          ∑︂                             ∑︂
                                                                    k                              (6)
                                          j≤k                            j≤k


Each of the nr = 15 − k remaining heats is shifted by the same µ, so their sum incorporates an
additional Gaussian term with mean nr µ̂k and variance n2r /λk .
The remaining heat pmf from Eq. (4) is then convolved with this Gaussian shift and discretized
over the margin grid.
Because the total match margin is the sum of 15 heat differences, its total variance exceeds the sum
of individual heat variances by exactly 152 σµ2 , which is the extra variance contribution before the
match. This yields the estimate of method-of-moments as:

                                                    1 (︂ 2     )︂
                                          σ̂µ2 =        S  − V    ,                                (7)
                                                   152
where S is the sum of heat residuals and V is the sum of predicted heat variances in a match, both
averaged over all training matches (S 2 and V ). To prevent data leakage, this estimator uses only
test set residuals obtained through leave-one-season-out validation, and earlier seasons only in the
rolling design.
In this study we compare the pre-match forecasts against three baselines: empirical outcome
frequencies estimated from the training data, multinomial logistic regression using the difference in
mean team ratings, and Gaussian regression predicting the final match margin from team ratings.
For in-play evaluation at each step k, a separate multinomial logistic regression model is fitted at
each step k, using the current margin and team rating difference as predictors. The forecast quality
is calculated with three class log-loss, the Brier score [28], and the Ranked Probability Score (RPS)
[29, 30]:

                                                     ⎛                ⎞2
                                            2
                                         1 ∑︂  ∑︂
                                   RPS =      ⎝    (Pi − Yi )⎠ ,                                   (8)
                                         2 r=1 i≤r

where outcomes are ordered as home win, draw, and away win.
Given limitations of the RPS applied to match outcome probabilities [31], we treat log-loss as the
primary evaluation metric. Full margin distributions are evaluated using the continuous ranked
probability score (CRPS) [32] together with the empirical coverage of the central 50% and 80%
prediction intervals. Statistical significance of performance differences is tested with a paired
bootstrap over matches using 5,000 resamples [33].


Results
In this section, we look at how the compositional model performs across both pre-match and in-play
scenarios and compare it against baseline methods on out-of-sample data. At first, we evaluate
the overall accuracy and calibration on final match results. In the next step, continuous margin
distributions are assessed and the evolution of the forecasts as the heats progress is tracked. In
Table 2 the heat models are compared. Experiments were performed on 2055 test heats. From the
table we can notice that both classifiers clearly improve on class frequencies, with LR slightly ahead


                                                         5

of XGB at heat level. It can also be noted that fitted temperatures were close to 1 and therefore
we can assume that the raw models were already nearly calibrated. Looking at Figure 1, we can
see that the frequencies follow the predicted probabilities across the whole range with a per class
calibration error of 0.011. This also confirms the calibration observations. In addition, the largest
class level deviations are slightly under 3:3 prediction, with mean prediction of 33.0% against 35.8%
observed and over prediction of 2:4, with prediction of 15.7% against 12.8%.
The last two rows of Table 2 also show the predictive value of rider nominations. For heats 14
and 15 competitors are replaced by each team’s two highest rated riders. As can be noticed, for
all heats, the proxy increases the log-loss only moderately to 1.495 for LR and 1.491 for XGB. To
test the predictive value of these nominations, we ran an additional experiment on the test seasons
(2024–2025) by evaluating heats 14 and 15 twice. At first, we use the top 2 proxy riders, and then
with the riders actually nominated. Because these two heats bring together each team’s best riders,
they are naturally more competitive and harder to forecast than standard heats. Also, their log-loss
is higher than the all-heat values in Table 2. Taking into consideration only these two heats, the
obtained log-loss is 1.576 with the proxies and 1.561 with the nominated riders. The heat level gain
is small because teams usually nominate their two best performing riders. Contrary, at match level
this effect is more visible and with heats 1 to 13 fixed at their actual results and using the nominated
riders rather than top 2 proxies reduces match log-loss from 0.181 to 0.160.
Table 2: Heat models, tested on seasons 2024 and 2025, for a total of 2055 heats. LR: multinomial logistic
regression, XGB: gradient-boosted trees, Acc.: accuracy, ECE: expected calibration error.

                    Heat model                             Log-loss    Acc.    ECE
                    Class frequencies                        1.522     0.358
                    LR, actual riders                        1.430     0.381   0.012
                    XGB, actual riders                       1.444     0.382   0.028
                    LR, top 2 proxy for heats 14-15          1.495     0.358   0.024
                    XGB, top 2 proxy for heats 14-15         1.491     0.355   0.012




             Figure 1: Reliability of the calibrated heat model for XGB, with 95% intervals.

Moving from heat level accuracy, we now turn to pre-match predictions of overall match results.
In Table 3 we gathered the results of model evaluation on a single, hold-out test that was kept

                                                    6

untouched during model training and validation. Composition achieves the lowest log-loss, Brier
score, and RPS on 137 tested matches. Interestingly, the XGB heat predictions are slightly better
than LR predictions even though their standalone heat-level log-loss is higher. Still, the paired
bootstrap confidence interval of the log-loss gain over the team rating model is not statistically
significant and equal to -0.019. The 95% confidence interval, estimated with a paired bootstrap,
included zero (−0.041 to 0.003). For the test performed season by season on all seasons, both
approaches performed nearly the same with the 3-class log-loss scores of 0.672 and 0.667 respectively,
and 95% confidence interval between -0.013 and 0.024. Overall, before the match, compositional
forecasting matches the accuracy of a better team level baseline rather than outperforming it.
Table 3: Pre-match results forecasts for test seasons 2024 & 2025. RPS: ranked probability score, Acc.:
accuracy.

                   Model                            Log-loss      Brier     RPS   Acc.
                   Class frequencies                    0.710     0.431   0.201   0.708
                   Team Elo, LR                         0.547     0.316   0.144   0.752
                   Team Elo, Gaussian margin            0.547     0.320   0.146   0.759
                   Composition, LR heats                0.533     0.312   0.142   0.759
                   Composition, XGB heats               0.529     0.307   0.139   0.752
                   Composition + latent                 0.541     0.314   0.143   0.752


                       Table 4: In-play log-loss after k heats, rolling evaluation.

                           k    Composition      + latent       Score + Elo LR
                            0       0.672         0.685             0.667
                            3       0.601         0.613             0.612
                            6       0.526         0.539             0.539
                            9       0.438         0.453             0.455
                           12       0.354         0.369             0.363
                           13       0.269         0.282             0.295
                           14       0.196         0.198             0.218


Going from pre-match forecasts to live score updates, we used the same rolling evaluation as before,
where the model is retrained and assessed step by step across multiple seasons rather than on a
single fixed dataset. Each time only data from prior seasons was used for training. Results of that
evaluation are reported in Table 4 and Figure 2. From the 3rd heat onward, the compositional model
outperforms the logistic regression baseline at every k. As can be seen from the table, the average
log-loss improvement for heats k = 1-6 is -0.009 with 95% CI from -0.026 to 0.008, -0.015 for heats k
= 7-12 (95% CI: -0.030 to 0.000) and reaches -0.024 for heats 13 and 14 (95% CI: -0.039 to -0.009).
The largest improvement occurs when the rider nominations for heats 14 and 15 are known. The
proposed heat model incorporates the nominated lineups directly, whereas the logistic regression
baseline cannot and uses only the current match margin and the team rating difference. The static
hold-out test shows the same ranking at every k, achieving a log-loss after heat 13 of 0.160 for a
compositional model and 0.189 for the regression baseline model.
To assess whether the overall in-play advantage of the compositional model over the logistic regression
baseline was consistent across seasons, we compared the models’ log-loss scores separately for each

                                                    7

              Figure 2: In-play log-loss versus number of observed heats, rolling evaluation.


season. The results are presented in Table 5. From the table, we can note that for the in-play
scenario, the compositional model achieved lower log-loss in six of nine seasons and is worse by no
more than 0.008 in the remaining three (seasons 2020-2022). In pre-match forecasting neither model
consistently leads, which is consistent with their overall equivalence. Log-loss also varies across
seasons. In 2017, the mean rating difference of 58 Elo points between opponents was smallest with
highest log-loss. In 2025, the mean gap of 87 Elo points was one of the largest and log-loss the
lowest.
Table 5: Mean log-loss by season under rolling in-play evaluation. n: number of matches, comp.: composition.

                  Year    n    Pre: comp.     Pre: LR    In-play: comp.     In-play: LR
                  2017    61      0.867        0.907           0.710            0.770
                  2018    64      0.670        0.650           0.494            0.517
                  2019    64      0.637        0.649           0.458            0.477
                  2020    61      0.688        0.641           0.444            0.438
                  2021    63      0.799        0.756           0.489            0.485
                  2022    69      0.679        0.662           0.493            0.485
                  2023    68      0.634        0.668           0.447            0.461
                  2024    68      0.592        0.587           0.383            0.406
                  2025    69      0.515        0.507           0.313            0.315


Having examined the accuracy of win, draw, and loss forecasting across seasons, we next assess how
well compositional model captures uncertainty in the final match margin, see Figure 3. Assuming
heat independence, the prediction intervals are too narrow. The observed variance of the margin
forecast errors is 1.41 times the predicted variance on the frozen test and 1.62 times the predicted
variance for the leave-one-season-out training errors. On the frozen test, the nominal 80% prediction
interval covers only 73% of matches, see Table 6. With first order residual autocorrelation of only
0.015, the excess variance reflects small positive correlations distributed across the entire meeting.
This means that an average pairwise correlation of about 0.03 across the 15 heats would be sufficient
to produce a variance ratio of roughly 1.4 if the heat variances were similar. Equation (5) captures
this type of dependence through a shared match-level effect, with an estimated standard deviation
σµ of 0.47 points per heat on the frozen-test fit and 0.20-0.40 points across the season-by-season fits.

                                                     8

Adding µ restores the coverage bringing it closer to the nominal 80%. The coverage rises from 73%
to 82% on the frozen test and from 76% to 80% in the season-by-season evaluation. It also reduces
the continuous ranked probability score (CRPS) to the level of the Gaussian margin regression. The
improvement in margin forecasts comes at the cost of higher match result log-loss as seen in Table
4. Integrating over µ spreads probability mass towards larger margins, which matters for intervals
but not that much for win-draw-loss probabilities, where the independent model is already precise
enough.




Figure 3: Predicted final margin pmf for a 2024 test match: before the match, after heat 7 and after heat 13.

Table 6: Pre-match margin distribution for 2024-2025 test set. CRPS: continuous ranked probability score,
MAE: mean absolute error, Cov.: empirical coverage of the central prediction interval.

                Model                            CRPS      MAE     Cov. 50%      Cov. 80%
                Gaussian margin regression        6.16     8.73        0.52         0.80
                Composition                       6.23     8.86        0.49         0.73
                Composition + latent              6.17     8.86        0.56         0.82


Discussion
Compositional forecasting offers three practical advantages without sacrificing the pre-match accuracy.
First, in-play updating is exact, computationally inexpensive, and requires no separate models for
every match heat. Here, one heat model is used to forecast points for all 15 heats, both pre-match
and after each of 1–14 heats. The second advantage is that the new information that arrives during
the match, like rider substitutions and nominations for the final two heats is seamlessly incorporated
through the heat model. The value of this is reflected in the larger accuracy gains observed after
heat 13. The third is that a full margin distribution is available for example for the probability of a
bonus point in the two-leg aggregate which depends on the margin and not only on the winner.
The comparison with tennis illustrates why composition adds value across different sports. In tennis,
composition is valuable mainly because the scoring rules are non-linear. The nonlinear scoring
rules can amplify small changes in point probabilities into large changes in match probabilities.
In speedway, match aggregation is a simple addition and before the match results suggest that a
team-level model already captures much of the available predictive information. The advantage of
the compositional forecasting becomes clearer during the match, where the exact rider pairings and
starting gates of the remaining heats are known.

                                                     9

The main limitation of the baseline compositional framework is the heat independence assumption.
While the latent match effect formulated in Equations (5)-(7) provides a simple correction, it restores
prediction interval coverage at cost of categorical results log-loss. Moreover, allowing the latent shift
to vary by heat or by team could help balance the prediction interval coverage and result log-loss
trade-off. Another extension would be to allow µ to include tactical reserves, when a team that
loses by six or more points can substitute a stronger rider. This rule is not modeled here and is one
reason for the remaining dependence. Furthermore, integrating additional information like starting
gate bias [24] and rider reaction times [25] could improve the heat model itself.


Conclusion
Combining a heat-level classifier with discrete convolution provides a unified probabilistic model
for both the outcome and the final margin of a speedway match. Before the match, this model
equals the team rating and improves in-play forecasts significantly once the final heats lineups are
nominated. It also provides margin distributions whose calibration is restored with a closed-form
latent match effect. Moreover, it is worth to notice that each forecast update takes less than a
millisecond making the approach suitable for live forecasting. More broadly, this compositional
framework naturally generalizes and can be applied to any forecast domain where an aggregate
result is the sum of individual predictable subevents.


References
 [1] P. Kaczorek, J. Słupski, F. Kornobis, M. Zaręba, T. Górecki, and T. Piłka. Racing beyond the
     gate: predicting speedway results with expected points (xP). In Machine Learning and Data
     Mining for Sports Analytics (MLSA 2025), volume 2833 of Communications in Computer and
     Information Science, pages 19–31. Springer, Cham, 2026. doi: 10.1007/978-3-032-15165-0_2.
 [2] L. J. Tashman. Out-of-sample tests of forecasting accuracy: an analysis and review. International
     Journal of Forecasting, 16(4):437–450, 2000.
 [3] M. J. Maher. Modelling association football scores. Statistica Neerlandica, 36(3):109–118, 1982.
 [4] M. J. Dixon and S. G. Coles. Modelling association football scores and inefficiencies in the
     football betting market. Journal of the Royal Statistical Society: Series C (Applied Statistics),
     46(2):265–280, 1997.
 [5] D. Karlis and I. Ntzoufras. Analysis of sports data by using bivariate Poisson models. Journal
     of the Royal Statistical Society: Series D (The Statistician), 52(3):381–393, 2003.
 [6] M. E. Glickman and H. S. Stern. A state-space model for National Football League scores.
     Journal of the American Statistical Association, 93(441):25–35, 1998.
 [7] S. J. Koopman and R. Lit. A dynamic bivariate Poisson model for analysing and forecasting
     match results in the English Premier League. Journal of the Royal Statistical Society: Series A
     (Statistics in Society), 178(1):167–186, 2015.
 [8] A. E. Elo. The rating of chessplayers, past and present. Arco Publishing, New York, 1978.
 [9] M. E. Glickman. Parameter estimation in large dynamic paired comparison experiments. Journal
     of the Royal Statistical Society: Series C (Applied Statistics), 48(3):377–394, 1999.



                                                   10

[10] L. M. Hvattum and H. Arntzen. Using ELO ratings for match result prediction in association
     football. International Journal of Forecasting, 26(3):460–470, 2010.
[11] R. P. Bunker and F. Thabtah. A machine learning framework for sport result prediction. Applied
     Computing and Informatics, 15(1):27–33, 2019.
[12] O. Hubáček, G. Šourek, and F. Železný. Learning to predict soccer results from relational data
     with gradient boosted trees. Machine Learning, 108(1):29–47, 2019.
[13] R. Bunker and T. Susnjak. The application of machine learning techniques for predicting match
     results in team sport: a review. Journal of Artificial Intelligence Research, 73:1285–1322, 2022.
[14] E. Štrumbelj and M. R. Šikonja. Online bookmakers’ odds as forecasts: the case of European
     soccer leagues. International Journal of Forecasting, 26(3):482–488, 2010.
[15] F. Wunderlich and D. Memmert. The betting odds rating system: using soccer forecasts to
     forecast soccer. PLOS ONE, 13(6):e0198668, 2018.
[16] F. J. G. M. Klaassen and J. R. Magnus. Forecasting the winner of a tennis match. European
     Journal of Operational Research, 148(2):257–267, 2003.
[17] T. Barnett and S. R. Clarke. Combining player statistics to predict outcomes of tennis matches.
     IMA Journal of Management Mathematics, 16(2):113–120, 2005.
[18] H. S. Stern. A Brownian motion model for the progress of sports scores. Journal of the American
     Statistical Association, 89(427):1128–1134, 1994.
[19] P. Robberechts, J. Van Haaren, and J. Davis. A Bayesian approach to in-game win probability
     in soccer. In Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery and
     Data Mining, pages 3512–3521, 2021.
[20] S. Kovalchik and M. Reid. A calibration method with dynamic updates for within-match
     forecasting of wins in tennis. International Journal of Forecasting, 35(2):756–766, 2019.
[21] T. Gneiting, F. Balabdaoui, and A. E. Raftery. Probabilistic forecasts, calibration and sharpness.
     Journal of the Royal Statistical Society: Series B (Statistical Methodology), 69(2):243–268, 2007.
[22] A. Niculescu-Mizil and R. Caruana. Predicting good probabilities with supervised learning. In
     Proceedings of the 22nd International Conference on Machine Learning, pages 625–632, 2005.
[23] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger. On calibration of modern neural networks.
     In Proceedings of the 34th International Conference on Machine Learning, volume 70 of PMLR,
     pages 1321–1330, 2017.
[24] C. A. Williamson. Reducing starting position bias in the Speedway Grand Prix. Journal of
     Sports Analytics, 6(2):99–109, 2020.
[25] M. Markowski, S. Szczepan, M. Zatoń, S. Martin, and K. Michalik. The importance of reaction
     time to the starting signal on race results in elite motorcycle speedway racing. PLOS ONE, 18
     (1):e0281138, 2023.
[26] R. Gurgurewicz and K. Gurgurewicz. Speedway statistics. https://gurustats.pl, 2026. Accessed
     10 December 2026.
[27] T. Chen and C. Guestrin. XGBoost: a scalable tree boosting system. In Proceedings of the



                                                  11

    22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages
    785–794, 2016.
[28] G. W. Brier. Verification of forecasts expressed in terms of probability. Monthly Weather
     Review, 78(1):1–3, 1950.
[29] E. S. Epstein. A scoring system for probability forecasts of ranked categories. Journal of Applied
     Meteorology, 8(6):985–987, 1969.
[30] A. C. Constantinou and N. E. Fenton. Solving the problem of inadequate scoring rules for
     assessing probabilistic football forecast models. Journal of Quantitative Analysis in Sports, 8
     (1), 2012.
[31] E. Wheatcroft. Evaluating probabilistic forecasts of football matches: the case against the
     ranked probability score. Journal of Quantitative Analysis in Sports, 17(4):273–287, 2021.
[32] T. Gneiting and A. E. Raftery. Strictly proper scoring rules, prediction, and estimation. Journal
     of the American Statistical Association, 102(477):359–378, 2007.
[33] B. Efron and R. J. Tibshirani. An introduction to the bootstrap. Chapman & Hall, New York,
     1993.




                                                  12

