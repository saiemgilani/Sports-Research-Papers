<!-- source: library/preprints/arXiv/2026/2026 - The Best Are Always the Best COVID-19 Lockdown Stringency and the Dispersion of Olympic Medal Outcomes - Delbianco et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.16325 -->
<!-- authors: Fernando Delbianco, Federico Fioravanti, Fernando Tohmé -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Best Are Always the Best: COVID-19 Lockdown Stringency and the Dispersion of Olympic Medal Outcomes

                                           ARTICLE

                                           The Best Are Always the Best: COVID-19 Lockdown Stringency and
                                           the Dispersion of Olympic Medal Outcomes

                                           Fernando Delbiancoa,b , Federico Fioravantic and Fernando Tohméa,b
                                           a
                                             Departamento de Economı́a, Universidad Nacional del Sur (UNS), Bahı́a Blanca, Argentina;
                                           b
                                             Instituto de Matemática Bahı́a Blanca (INMABB), CONICET, Bahı́a Blanca, Argentina;
                                           c
                                             Université Jean Monnet Saint-Étienne, CNRS, Université Lyon 2, emlyon business school,
                                           GATE, 42023, Saint-Étienne, France.

                                                ARTICLE HISTORY
arXiv:2608.16325v1 [econ.EM] 17 Aug 2026




                                                Compiled August 18, 2026

                                                ABSTRACT
                                                We ask whether COVID-19 lockdown stringency altered national Olympic perfor-
                                                mance between Rio 2016 and Tokyo 2020, using the Oxford Stringency Index and
                                                the 99 countries that won a medal in either edition. As in Liu, Ornelas, and Shi
                                                (2024), mean performance is unaffected: stringency is insignificant in every OLS
                                                and ANOVA specification. The distribution is not. Among the 84 non-traditionally
                                                dominant nations, medal changes are three to six times more dispersed in high-
                                                stringency countries; the difference is absent among dominant nations and concen-
                                                trated in men’s events. A common shock left the competitive hierarchy intact while
                                                sharply raising outcome uncertainty for smaller Olympic teams.

                                                KEYWORDS
                                                COVID-19; Olympic Games; stringency index; outcome uncertainty; medal
                                                dispersion


                                           JEL classification: Z20; Z28; I18


                                           1.     Introduction

                                           The Tokyo 2020 Games, postponed by a year and staged without spectators, came af-
                                           ter a months-long period of pandemics, which gave rise to an unusually heterogeneous
                                           episode of policy divergence. Between Rio 2016 and Tokyo 2020, while some govern-
                                           ments closed training facilities, restricted movement and canceled domestic competi-
                                           tion for months, others barely intervened. Because those choices responded to epidemi-
                                           ological concerns and their domestic political response rather than to sport planning,
                                           they created the conditions for cross-country variation in the constraints faced by elite
                                           athletes over an entire Olympic cycle.
                                              Two strands in the literature meet here. The first explains national Olympic suc-
                                           cess through population, income, host status, public policy and institutions (Hoffmann,
                                           Ging, and Ramasamy 2002; Bernard and Busse 2004; Johnson and Ali 2004; Mitchell
                                           and Stewart 2007; Potts 2014; Kufenko and Geloso 2021; Rewilak 2021), and doc-
                                           uments how persistent that success is once achieved (Csurilla and Fertő 2022). The

                                               CONTACT Federico Fioravanti. Email: federico.fioravanti@univ-st-etienne.fr

second uses the pandemic as a natural experiment in sport (Reade, Schreyer, and
Singleton 2021; Destefanis, Addesa, and Rossi 2022; Parnell et al. 2022; Ehrlich and
Potter 2023; Delbianco, Fioravanti, and Tohmé 2023). The closest antecedent to the
present work, Liu, Ornelas, and Shi (2024), combines them, showing that countries
with higher COVID-19 mortality or stricter lockdowns won essentially the same num-
ber of medals predicted by their prior performance. The accurate predictions of the
forecasting methodology in (Schlembach et al. 2022) also show that lockdowns had
little effect on the results in the Olympic games.
   Those previous results focused on the means of the distributions. We ask here a
different question, closer to Baimbridge’s (1998) treatment of outcome uncertainty at
the Olympics: did lockdown stringency change the dispersion of medal outcomes? The
underlying economics is simple. A common shock interacting with heterogeneous orga-
nizational capacity should widen the outcome distribution without necessarily moving
its center (Williams et al. 2017). Teams with deep organizational capital (De Bosscher
et al. 2006) can be insulated by creating training bubbles, facility exemptions, and
remote monitoring. The performance of Olympic programs without those resources
would be closer to a lottery. The results should then reveal an asymmetry among the
teams, with variance amplification concentrated among non-dominant nations.
   We confirm this result and document exactly that asymmetry. Among the 84 non-
dominant countries in our sample, medal changes were three to six times more dis-
persed under highly stringent lockdowns. Among the 15 historically dominant nations,
they were not. The effect is most notorious in men’s events.


2.   Data and methods

We draw our base data (medal counts by country, athlete sex, and event type) from
the official IOC records for Rio 2016 and Tokyo 2020. The outcome is the change in
the total medal count, diffTotal = medals2020 − medals2016 . The sample is the N = 99
countries that won at least one medal in either edition.
   Policy exposure is obtained from the Oxford COVID-19 Government Response
Tracker stringency index (Hale et al. 2021), a 0–100 composite of containment mea-
sures, averaged over March 2020–July 2021, i.e. the preparation window ending at
the opening ceremony. A historical control, hist2012 (total medals at London 2012),
captures the strength and regression to the mean of national Olympic programs.
   Fifteen countries are classified as historically dominant based on cumulative medal
count across the 1992–2012 Summer Games, corresponding to all nations that won at
least 15 medals at the 2012 London Games and maintained top-tier standing across
multiple preceding editions (USA, Russia, UK, Germany, China, Australia, France,
Japan, South Korea, Italy, Cuba, Hungary, Netherlands, Canada, Spain). The re-
maining 84 constitute the non-dominant subsample. Results are robust to a top-20
cut (F [63, 14] = 0.268, p < .001; F [44, 33] = 0.278, p < .001) but sensitive to a top-10
cut (n.s.), where the Netherlands (diffTotal = +17, low-stringency) enters the non-
dominant pool and inflates low-stringency variance. Table 1 reports the descriptive
statistics.
   For means, we estimate OLS of diffTotal on the stringency index, with and with-
out hist2012 , on both samples, and run one-way ANOVA comparing high- and low-
stringency groups at five thresholds: two data-driven breakpoints obtained by ordering
countries on the index and applying the procedure of Zeileis et al. (2002) (53.57 and
21.48), and the sample median (49.07), mean (49.73) and first quartile (38.89).

                                            2

                   Table 1. Descriptive statistics.

                   Variable                    N         M      SD     Min   Max
                   Panel A: full sample (N = 99)
                   Medal change (diffTotal)   99        1.19    5.11   −11    18
                   Stringency index           99       49.73   16.84    11    87
                   2012 medals (hist2012 )    99        9.51   17.74     0   104
                   Panel B: non-dominant subsample (n = 84)
                   Medal change (diffTotal) 84    0.43    3.30         −11     9
                   Stringency index         84   49.32   17.23          11    87
                   2012 medals (hist2012 )  84    3.73    4.27           0    19

                   Note. Medal change = Tokyo 2020 − Rio 2016. At the mean
                   stringency threshold (49.73): full sample, n = 48 high and n =
                   51 low; non-dominant subsample, n = 42 in each group.



   For dispersion, we report the two-sample F test of equality of variances, F =
var(low)/var(high), so that F < 1 signals greater dispersion under high stringency. Be-
cause that test assumes normality (Shapiro–Wilk: high-stringency group W = 0.947,
p = .051, borderline), every result is confirmed with Brown–Forsythe tests (Levene’s
test centered on the median, robust to non-normality); all key results hold (Table 3,
note). Wilcoxon rank-sum tests find no significant location differences at any threshold,
consistent with a pure variance effect. All computations are programmed in R.
   Identification rests on stringency being set for epidemiological and political reasons
unrelated to Olympic planning. The main threat is that richer countries locked down
less and always invest more in elite sport. Adding log GDP (2019, World Bank) and
log GDP per capita as controls on the same N = 99 sample leaves the stringency
coefficient insignificant (β̂ = −0.003, p = .936 with log GDP; β̂ = 0.002, p = .949 with
both), with VIF < 1.13 throughout.


3.     Results

3.1.    No effect on mean performance
Table 2 reports the OLS estimates. In the full sample the stringency coefficient is 0.010
(SE = 0.031, p = .759): ten additional points of stringency (about six-tenths of a
standard deviation) move the expected medal change by one-tenth of a medal. Adding
hist2012 leaves it unchanged, and the non-dominant subsample delivers a coefficient
of the opposite sign and equally insignificant. ANOVA at all five thresholds yields no
significant mean differences (all p > .05; the largest statistic is F = 3.483, p = .066,
at the upper breakpoint in the non-dominant subsample).
   This replicates Liu, Ornelas, and Shi (2024) on an independent design (Summer
Games only, a pre–post comparison around a single shock) and, as Abadie (2020)
argues, a precisely estimated null from a theoretically motivated specification is infor-
mative in its own right: the standard errors here rule out effects larger than roughly
0.07 medals per stringency point.


3.2.    Dispersion among non-dominant nations
Table 3 turns to second moments. Among non-dominant nations the variance ratio
is 0.336 at the upper breakpoint (p < .001), variance is three times larger under
high stringency, 0.271 at the mean threshold (≈ 3.7×) and 0.164 at the first quartile


                                                   3

                Table 2. OLS regressions predicting the change in Olympic medal count
                (diffTotal).

                                         Full sample (N = 99)             Non-dominant (n = 84)
                Predictor                   (1)             (2)             (3)              (4)
                StrIndex                   0.010         0.007             −0.007        −0.007
                                          (0.031)       (0.030)            (0.021)       (0.021)
                                         p = .759      p = .818           p = .750      p = .735
                hist2012                                0.066∗                           −0.132
                                                        (0.029)                          (0.085)
                                                       p = .023                         p = .123
                Intercept                  0.720         0.217             0.762         1.270
                                          (1.616)       (1.596)           (1.103)       (1.141)
                R2                          .001            .054           .001              .030
                Adj. R2                    −.009            .034           −.011             .006
                One-way ANOVA by stringency group (selected thresholds)
                Breakpoint (> 53.57) F = 0.212, p = .646       F = 3.483, p = .066
                Mean (> 49.73)       F = 0.000, p = .993       F = 0.352, p = .555

                Note. Standard errors in parentheses. Models (1) and (3) include StrIndex
                only; models (2) and (4) add hist2012 . ∗ p < .05.


       Table 3. F tests for equality of variance in medal change by stringency group.

       Sample               Threshold    Cutoff        F             p      Interpretation
       Non-dominant         Breakpoint    53.57     0.336     < .001        High stringency more dispersed
                            Mean          49.73     0.271     < .001        High stringency more dispersed
                            Q1            38.89     0.164     < .001        High stringency more dispersed
                            2nd break     21.48     0.148       .074        Not significant
       Full sample          Breakpoint    53.57     0.579          .058     Marginal
                            Mean          49.73     0.726          .266     Not significant
                            Q1            38.89     0.371          .007     High stringency more dispersed
                            2nd break     21.48     0.062          .015     High stringency more dispersed

       Note. F = var(low stringency)/var(high stringency); F < 1 indicates greater dispersion
       under high stringency. Degrees of freedom, non-dominant subsample: breakpoint F (50, 32),
       mean F (41, 41), Q1 F (22, 60). Full sample: F (59, 38), F (50, 47), F (25, 72). Shapiro–Wilk,
       non-dominant subsample: high stringency W = 0.947, p = .051; low stringency W = 0.969,
       p = .321. Brown–Forsythe tests (Levene centred on median), non-dominant subsample:
       breakpoint L(1, 82) = 7.14, p = .009; mean L(1, 82) = 6.61, p = .012; Q1 L(1, 82) = 5.61,
       p = .020. Full sample: breakpoint L = 2.53, p = .115; mean L = 1.29, p = .258 (same
       pattern as F tests).



(≈ 6×). Levene and Wilcoxon rank-sum tests agree at every significant threshold, and
Shapiro–Wilk statistics indicate approximate normality in both groups. The pattern
replicates when medal shares are used instead of counts.
   The predicted asymmetry holds. In the full sample, which adds the 15 dominant
nations, the same tests are weaker and inconsistent (lower panel of Table 3): pooling
insulated Olympic teams with exposed ones attenuates the pattern, as implied by the
organizational-capacity mechanism. Within the non-dominant subsample, the effect is
significant for individual events (F [50, 32] = 0.459, p = .013) but not for team events
(F [50, 32] = 0.567, p = .070), consistent with individual athlete preparation being the
operative channel. Figure 1 displays the distributions.


3.3.   Gender disaggregation
Neither men’s nor women’s medal changes are predicted by stringency in any spec-
ification (all p > .40). Women’s outcomes are strongly path dependent: London

                                                       4

Figure 1. Distribution of medal count changes by stringency group, non-dominant countries (n = 84). Box
plots compare diffTotal (Tokyo 2020 − Rio 2016) above and below the mean stringency threshold (49.73). The
wider spread in the high-stringency group corresponds to the variance ratio reported in Table 3.



2012 medals predict the change in women’s medals in the full sample (β̂ = 0.102,
SE = 0.016, p < .001, R2 = .30), with at most a marginal analogue for men. The
dispersion effect is confined to men’s events (breakpoint F [50, 32] = 0.190, p < .001,
mean threshold F [41, 41] = 0.250, p < .001) and absent for women’s (breakpoint
F [50, 32] = 1.166, p = .653). Gender-asymmetric pandemic effects are well docu-
mented in other domains (Alon et al. 2020). Here the asymmetry favors women, con-
sistent with the institutionalized structures that Lowen, Deaner, and Schmitt (2016)
and Berdahl, Uhlmann, and Bai (2015) link to women’s Olympic success. Athlete-level
evidence on pandemic distress (Håkansson, Jönsson, and Kenttä 2020) suggests that
individual-level mechanisms may also play a role, and are a matter of future work.


4.   Conclusion

Lockdown stringency did not shift the center of the Olympic medal distribution, but it
stretched the tails for countries outside the traditional elite. The first result confirms
Liu, Ornelas, and Shi (2024): the competitive hierarchy survived. The second qualifies
it. Reading the null hypothesis as “the pandemic did not matter” conflates a mean
with a distribution. For an Olympic team outside the traditional elite, a three- to
six-fold increase in the variance of medal outcomes is a large change in risk even when
the expected value is unchanged, and precisely the change that mean-based analyses,
including forecasting models (Schlembach et al. 2022), are not designed to detect.
   Read through the outcome-uncertainty tradition that Baimbridge (1998) brought
to the Olympics, COVID-19 acted as an uncertainty shock. Greater uncertainty raises
the option value of participation for marginal national teams while making returns to
investment in elite sport less predictable, an ambiguity already detected in the analysis


                                                    5

of the relation between institutions and inequality in Olympic outcomes (Kufenko and
Geloso 2021).


Disclosure statement

No potential conflict of interest was reported by the authors.


Funding

This work was supported by the French National Research Agency under Grant ANR-
24-EXMA-0001 PEPR MathsVivES CONDORCET.


Data availability statement

Medal data are publicly available from the International Olympic Committee. The Ox-
ford COVID-19 Government Response Tracker data are available at https://github.
com/OxCGRT/covid-policy-tracker. Replication code is available from the corre-
sponding author on request.


References

Abadie, Alberto. 2020. “Statistical Nonsignificance in Empirical Economics.” American Eco-
  nomic Review: Insights 2 (2): 193–208.
Alon, Titan, Matthias Doepke, Jane Olmstead-Rumsey, and Michèle Tertilt. 2020. “The Impact
  of COVID-19 on Gender Equality.” Covid Economics: Vetted and Real-Time Papers 4: 62–
  85.
Baimbridge, Mark. 1998. “Outcome Uncertainty in Sporting Competition: The Olympic Games
  1896–1996.” Applied Economics Letters 5 (3): 161–164.
Berdahl, Jennifer L., Eric Luis Uhlmann, and Feng Bai. 2015. “Win-Win: Female and Male
  Athletes from More Gender Equal Nations Perform Better in International Sports Compe-
  titions.” Journal of Experimental Social Psychology 56: 1–3.
Bernard, Andrew B., and Meghan R. Busse. 2004. “Who Wins the Olympic Games: Economic
  Resources and Medal Totals.” Review of Economics and Statistics 86 (1): 413–417.
Csurilla, Gergely, and Imre Fertő. 2022. “How Long Does a Medal Win Last? Survival Analysis
  of the Duration of Olympic Success.” Applied Economics 54 (43): 5006–5020.
De Bosscher, Veerle, Paul De Knop, Maarten Van Bottenburg, and Simon Shibli. 2006. “A
  Conceptual Framework for Analysing Sports Policy Factors Leading to International Sport-
  ing Success.” European Sport Management Quarterly 6 (2): 185–215.
Delbianco, Fernando, Federico Fioravanti, and Fernando Tohmé. 2023. “Home Advantage and
  Crowd Attendance: Evidence from Rugby During the Covid 19 Pandemic.” Journal of Quan-
  titative Analysis in Sports 19 (1): 15–26.
Destefanis, Sergio, Francesco Addesa, and Giambattista Rossi. 2022. “The Impact of COVID-
  19 on Home Advantage: A Conditional Order-m Analysis of Football Clubs’ Efficiency in
  the Top-5 European Leagues.” Applied Economics 54 (58): 6639–6655.
Ehrlich, Justin, and Joel Potter. 2023. “Estimating the Effect of Attendance on Home Advan-
  tage in the National Basketball Association.” Applied Economics Letters 30 (11): 1471–1482.
Håkansson, Anders, Caroline Jönsson, and Göran Kenttä. 2020. “Psychological Distress and
  Problem Gambling in Elite Athletes during COVID-19 Restrictions—A Web Survey in Top


                                             6

  Leagues of Three Sports during the Pandemic.” International Journal of Environmental
  Research and Public Health 17 (18): 6693.
Hale, Thomas, Noam Angrist, Rafael Goldszmidt, Beatriz Kira, Anna Petherick, Toby Phillips,
  Samuel Webster, et al. 2021. “A Global Panel Database of Pandemic Policies (Oxford
  COVID-19 Government Response Tracker).” Nature Human Behaviour 5 (4): 529–538.
Hoffmann, Robert, Lee Chew Ging, and Bala Ramasamy. 2002. “Public Policy and Olympic
  Success.” Applied Economics Letters 9 (8): 545–548.
Johnson, Daniel K. N., and Ayfer Ali. 2004. “A Tale of Two Seasons: Participation and Medal
  Counts at the Summer and Winter Olympic Games.” Social Science Quarterly 85 (4): 974–
  993.
Kufenko, Vadim, and Vincent Geloso. 2021. “Who Are the Champions? Inequality, Economic
  Freedom and the Olympics.” Journal of Institutional Economics 17 (3): 411–427.
Liu, Xuepeng, Emanuel Ornelas, and Huimin Shi. 2024. “Was COVID-19 a Game Changer for
  the Tokyo and Beijing Olympics?” Journal of Sports Economics 25 (7): 866–886.
Lowen, Aaron, Robert O. Deaner, and Erika Schmitt. 2016. “Guys and Gals Going for Gold:
  The Role of Women’s Empowerment in Olympic Success.” Journal of Sports Economics 17
  (3): 260–285.
Mitchell, Heather, and Mark F. Stewart. 2007. “A Competitive Index for International Sport.”
  Applied Economics 39 (5): 587–603.
Parnell, Daniel, Paul Widdop, Alex Bond, and Rob Wilson. 2022. “COVID-19, Networks and
  Sport.” Managing Sport and Leisure 27 (1–2): 78–84.
Potts, Todd B. 2014. “Governance, Corruption and Olympic Success.” Applied Economics 46
  (31): 3882–3891.
Reade, J. James, Dominik Schreyer, and Carl Singleton. 2021. “Stadium Attendance Demand
  during the COVID-19 Crisis: Early Empirical Evidence from Belarus.” Applied Economics
  Letters 28 (18): 1542–1547.
Rewilak, Johan. 2021. “The (Non) Determinants of Olympic Success.” Journal of Sports Eco-
  nomics 22 (5): 546–570.
Schlembach, Christoph, Sascha L. Schmidt, Dominik Schreyer, and Linus Wunderlich. 2022.
  “Forecasting the Olympic Medal Distribution—A Socioeconomic Machine Learning Model.”
  Technological Forecasting and Social Change 175: 121314.
Williams, Trenton A., Daniel A. Gruber, Kathleen M. Sutcliffe, Dean A. Shepherd, and
  Eric Yanfei Zhao. 2017. “Organizational Response to Adversity: Fusing Crisis Management
  and Resilience Research Streams.” Academy of Management Annals 11 (2): 733–769.
Zeileis, Achim, Friedrich Leisch, Kurt Hornik, and Christian Kleiber. 2002. “strucchange: An
  R Package for Testing for Structural Change in Linear Regression Models.” Journal of
  Statistical Software 7 (2): 1–38.




                                             7
