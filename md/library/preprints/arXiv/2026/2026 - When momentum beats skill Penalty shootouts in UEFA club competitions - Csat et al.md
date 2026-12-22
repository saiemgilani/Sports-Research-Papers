<!-- source: library/preprints/arXiv/2026/2026 - When momentum beats skill Penalty shootouts in UEFA club competitions - Csat et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.29476 -->
<!-- authors: László Csató, Róbert Rácz -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# When momentum beats skill: Penalty shootouts in UEFA club competitions

                                                                 When momentum beats skill: Penalty
                                                                 shootouts in UEFA club competitions
                                                                           László Csató∗                  Róbert Rácz†
arXiv:2612.29476v1 [physics.soc-ph] 1 Nov 2026




                                                                                     21st December 2026


                                                 “The outcome of penalty shoot-outs is often referred to as a “lottery”, suggesting that luck,
                                                 rather than the skill level of the player, predetermines outcome success.”1

                                                                                              Abstract
                                                        In contrast to consistent results in the literature, a recent study found that stronger
                                                        football teams, identified by Elo ratings, are no more likely to win a penalty shootout
                                                        than their weaker opponents. Using an extended sample from European international
                                                        club competitions, our paper tests the robustness of this unexpected result by
                                                        considering alternative measures of strength: the UEFA club coefficient and the
                                                        market value of the goalkeeper. Furthermore, psychological momentum is quantified
                                                        based on the exact time of the last goal. We find that, while stronger teams do not
                                                        win with a higher probability, scoring the last goal towards the end of the match
                                                        may provide some advantage. Consequently, future studies on penalty shootouts
                                                        should control for the time of the last goal.

                                                 Keywords: football; market value; momentum; penalty shootout; skills
                                                 MSC class: 62P20, 90B90
                                                 JEL classification number: C42, D79, Z20




                                                    ∗
                                                       Corresponding author
                                                 E-mail: laszlo.csato@sztaki.hun-ren.hu
                                                 Institute for Computer Science and Control (SZTAKI), Hungarian Research Network (HUN-REN),
                                                 Laboratory on Engineering and Management Intelligence, Research Group of Operations Research and
                                                 Decision Systems, Budapest, Hungary
                                                 Corvinus University of Budapest (BCE), Institute of Operations and Decision Sciences, Department of
                                                 Operations Research and Actuarial Sciences, Budapest, Hungary
                                                    †
                                                       E-mail: raczr2002@gmail.com
                                                 Budapest University of Technology and Economics, Budapest, Hungary
                                                     1
                                                       Source: Wood et al. (2015, Abstract).
1     Introduction
A unique natural experiment exists in sports where the subjects are professionals who
have to perform a simple task: football penalty shootouts. Penalty shootouts are used
as a final tie-breaking rule in knockout tournaments to determine the winner for decades.
Unsurprisingly, this setting has received serious attention in both empirical and theoretical
economics (Azar and Bar-Eli, 2023) since the pioneering study of Apesteguia and Palacios-
Huerta (2010).
    Our paper contributes to the literature on predicting success in penalty shootouts by
focusing on two factors. The first is the role of team strength. Arrondel et al. (2019)
and Krumer (2020) find that clubs from a higher division have a higher probability
of winning a penalty shootout in national cups. Stronger teams identified by betting
odds (Wunderlich et al., 2020; Pipke, 2025) and the market values of the players (van
Hemert and van der Kamp, 2026) are also significantly more likely to win, though the
advantage appears moderate. In contrast, higher Football Club Elo Ratings do not
provide a significant advantage in club competitions organised by the Union of European
Football Associations (UEFA) and their qualifiers (Csató and Petróczy, 2026). We join the
controversy by checking the robustness of this unexpected result to alternative measures
of team strength. In particular, our paper considers UEFA club coefficients and the
market value of goalkeepers. While UEFA club coefficients are known to be inferior to Elo
rating in predicting match outcomes, as the club coefficient does not account for domestic
performance (Csató, 2024), teams with more international experience may perform better
in penalty shootouts, where psychological pressure is a more important issue than during
the match. The skills of the goalkeeper can also be crucial to winning a penalty shootout
due to their involvement in all penalties kicked by the opposing team. Indeed, goalkeeper
market value has a significant positive impact on winning in a sample of 409 shootouts
(van Hemert and van der Kamp, 2026, Appendix III). Analogously, players miss the goal
significantly more often against goalkeepers with higher market value, even though the
probability of saving a penalty shot on target is basically identical for all goalkeepers
(Brinkschulte et al., 2023).
    The second dimension addressed by us is psychological momentum. According to
Krumer (2021), an additional goal scored by the away team in regular time significantly
increases the chance of winning the penalty shootout, but this effect is insignificant for
the home team. Other studies do not find evidence for the impact of scoring the last goal
(Csató and Petróczy, 2026; van Hemert and van der Kamp, 2026) or more goals (Csató
and Petróczy, 2026). Our innovation here resides in considering the exact time of the last
goal. This might be crucial because the psychological shock suffered from a late last goal,
almost at the end of regular or extra time, is probably higher compared to a shock from
an early last goal.
    Our results based on all (292) penalty shootouts in UEFA club competitions from
2000/01 to 2026 show that neither a higher UEFA club coefficient nor a more valuable
goalkeeper provides a significant advantage for the stronger (or weaker) team. However,
a function of remaining time after the last goal is mildly significant in some model
specifications: teams scoring the last goal, which is “responsible” for reaching the penalty
shootout, towards the end of the match are more likely to win.
    The study is structured as follows. Section 2 describes the data and details the methods
used in the statistical analysis. The results are presented in Section 3 and discussed in
Section 4.


                                             2
Table 1: Penalty shootouts in UEFA club competitions from the 2000/01 season to 2026

                    Champions League            Europa League           Conference League           Total
Qualification           44 (22)                    105 (33)                  79 (79)              228 (134)
Knockout stage           14 (5)                     29 (11)                   9 (9)                52 (25)
Final                    7 (1)                       5 (3)                    0 (0)                 12 (4)
Total                       65 (28)                  139 (47)                  88 (88)            292 (163)
  Notes: The UEFA Conference League was called UEFA Europa Conference League until the 2023/24
  season.
  Knockout stage contains the knockout stage without the final, since the final is played on a neutral field in
  contrast to the standard two-legged matches.
  Numbers in parenthesis show the matches played from the 2020/21 season to 2026.


2       Data and methodology
The data of all penalty shootouts in UEFA club competitions and their qualifiers are
collected from the beginning of the 2000/01 season until the end of 2026. Thus, only the
qualification matches are included from the 2026/27 season. Compared to the sample of
Csató and Petróczy (2026), the 24 shootouts played in 2026 are added. Table 1 shows the
distribution across the three tournaments and their stages.
    The final dataset consists of 292 matches decided by a penalty shootout with the
following details: (1) the day of the match; (2) the round of the match in the tournament;
(3) the names of both clubs; (4) the location of the match; (5) the number of goals scored
by both clubs; (6) the club scoring the last goal in regular or extra time; (7) the time of the
last goal (minute); (8) the club kicking the first penalty (first-mover); (10) the UEFA club
coefficients of both clubs; (9) the Transfermarkt (https://www.transfermarkt.com/)
market value of the goalkeeper who defended in the penalty shootout for both clubs. One
goalkeeper was substituted in 11 matches, including five where this happened just before
the penalty shootout.
    Missing data occur for two reasons. 43 matches ended in a goalless draw, when the last
goal and its time are non-existent. The value of at least one goalkeeper is not announced
by Transfermarkt in 46 matches, which excludes computing the relative market value.
    The number of penalty shootouts by season can be seen in Figure 1, together with the
availability of goalkeeper market values. A substantial growth arises from the 2020/21
season, when the majority of qualifying matches were played in one leg due to the Covid-19
pandemic. The away goals rule was scrapped in the 2021/22 season, which mechanically
increased the probability of penalty shootouts, by about ten percentage points from 5%
to 15% in balanced ties (Forrest et al., 2025). Finally, the third competition, the UEFA
(Europa) Conference League, also started in 2021/22. Hence, more than half (55.8%) of
all penalty shootouts occurred in the last seven seasons (Table 1).
    Matches without goalkeeper market value data are excluded from the relevant analyses.
The missing values usually appear in the matches played earlier (Figure 1) or by weaker
teams. For example, the value remains unknown only for the Faroese team KÍ Klaksvik
in both the 2022/23 and 2023/24 seasons. However, it is reasonable to assume that the
dynamics of penalty shootouts are not influenced by the availability of market values.
    17 matches were played on a neutral field: 11 finals, four matches played by a Belarusian
team and two matches played by an Israeli team. Matches played behind closed doors or
in another stadium are counted as a home match for the team playing in its home country.


                                                     3
                                30
 Number of penalty shootouts



                                25


                                20


                                15


                                10


                                 5


                                 0
                                     2000    2002     2004   2006      2008   2010   2012   2014   2016   2018   2020   2022   2024   2026
                                                                                      Season
                                              Shootouts with market values                  Shootouts without market values

                               Figure 1: Number of penalty shootouts in UEFA club competitions in each season
Note: Seasons are identified by the year when they started.


For the 2011/12 UEFA Champions League final, played in München, Bayern München is
considered the home team.
   Standard statistical methods are used to analyse winning in penalty shootouts. First,
two-sided binomial tests are conducted. The numbers of wins and losses are computed for
three definitions of relative team strength and the time of the last goal.
   Second, we estimate logistic regressions in the following form:
                                                     (︃        )︃
                                                        𝑝𝑖
                                                  log               = 𝛽0 + 𝛽1 SD 𝑖 + 𝛽2 LG 𝑖 + 𝛽3 𝐹𝑖 + 𝛽4 𝐾𝑖 + 𝛽5 GD 𝑖 ,
                                                      1 − 𝑝𝑖

where 𝑝𝑖 is the (unobserved) winning probability of team A. The approach of Krumer
(2021) and van Hemert and van der Kamp (2026) is adopted; the dependent variable equals
0 (1) if the randomly assigned team A loses (wins) the penalty shootout. The covariates
are match location (𝐹𝑖 = 1 if team A plays at home, 𝐹𝑖 = −1 if team A plays away, 𝐹𝑖 = 0
if the match is played on a neutral field), shooting order (𝐾𝑖 = 1 if team A kicks the first
penalty in each round, 𝐾𝑖 = −1 if team A kicks the second penalty in each round), and
goal difference (GD 𝑖 equals the number of goals scored by team A minus the number of
goals scored by team B in both regular and extra time).
    The two independent variables reflect relative skills (SD 𝑖 ) and psychological momentum
(LG 𝑖 ). For strength difference SD 𝑖 , we consider three alternative definitions:
                                            (1)
                                 1. SD 𝑖          is the UEFA club coefficient of team A minus the club coefficient of team B;
                                            (2)
                                 2. SD 𝑖 is the UEFA club coefficient of team A divided by the sum of club coefficients
                                    of teams A and B;


                                                                                      4
               (3)
          3. SD 𝑖 is the goalkeeper market value of team A divided by the sum of goalkeeper
             market values of teams A and B.
    (3)
SD 𝑖 coincides with the definition of van Hemert and van der Kamp (2026), the only
previous study using market value as a measure of team strength in penalty shootouts.
    Figures 2 and 3 show the histograms of strength differences based on UEFA club
                 (1)        (2)                                   (3)
coefficients (SD 𝑖 and SD 𝑖 ) and goalkeeper market values (SD 𝑖 ), respectively. Even
though the condition that the matches are decided by a penalty shootout suggests some
similarity between the two teams, the data are quite heterogeneous, especially regarding
market values when the shares are not far from a uniform distribution.
    Let 1 ≤ 𝑡 ≤ 120 denote the time of the last goal. We consider two main specifications
for the last goal variable LG 𝑖 as follows.
                     ⎧√︁
                     ⎪
                     ⎪
                     ⎪
                     ⎨ √︁
                         1/ (130 − 𝑡)−0     if team A scored the last goal,
               (1)
            LG 𝑖 = ⎪−      1/ (130 − 𝑡)0    if team B scored the last goal,
                     ⎪ √︁
                     ⎩0 1/ (121 − 𝑡)−
                     ⎪
                                            if the match ended in a goalless draw.
                                      (1)
According to the first metric LG 𝑖 , a goal scored 1 (5) minutes before the end of the
match is twice as valuable as a goal scored 34 (50) minutes before the end.
    However, this definition does not reflect that a goal scored at the end of regular time
may have a higher effect, as it leads to extra time and, finally, penalty shootouts, compared
to a goal scored at the beginning of extra time. This is addressed by the second measure.
            ⎧√︁
            ⎪
            ⎪
            ⎪   1/ (130 − 𝑡)−0      if team A scored the last goal in extra time (𝑡 ≥ 91),
            ⎪
            ⎪  √︁
              − 1/ (130 − 𝑡)0       if team B scored the last goal in extra time (𝑡 ≥ 91),
            ⎪
            ⎪
            ⎪
            ⎪
            ⎨√︁
   (2)
LG 𝑖 = ⎪        1/ (100 − 𝑡)−0      if team A scored the last goal in regular time (𝑡 ≤ 90),
            ⎪   √︁
              −    1/ (100 − 𝑡)0    if team B scored the last goal in regular time (𝑡 ≤ 90),
            ⎪
            ⎪
            ⎪
            ⎪
            ⎪
            ⎪  √︁
            ⎩0 1/ (121 − 𝑡)−
            ⎪
                                    if the match ended in a goalless draw.
                                                                       (3)         (4)
    As a robustness check, three further definitions are used. LG 𝑖 and LG 𝑖 coincide
         (1)         (2)                                                                 (5)
with LG 𝑖 and LG 𝑖 , respectively, but they do not take the square root. Finally, LG 𝑖
equals +1 (−1) if team A (team B) scored the last goal, and 0 if the match ended in a
goalless draw.
                                                                      (1)   (4)
    Figure 4 presents the distributions of the last goal variables LG 𝑖 –LG 𝑖 . As expected,
the last goal is usually scored towards the end of the match; in particular, 33 and 10 last
goals are scored in the last minute of regular time and extra time (including injury time
in both cases), respectively.


3         Results
Figure 5 reports the results of binomial tests that examine the impact of UEFA club
coefficients; five different thresholds are considered for both the difference and ratio of club
coefficients to identify the favourite team. While a higher share of UEFA club coefficients
(Figure 5.b) does not appear to affect the winning probability, the chance of the stronger
team monotonically increases as the difference between club coefficients grows (Figure 5.a).
However, the 𝑝-values always remain above 0.21; thus, we cannot reject the null hypothesis
that the outcome of a penalty shootout is random with respect to UEFA club coefficients.

                                                5
                                                                                                                                                                                                                                                (1)
 Number of penalty shootouts                                                   (a) Distribution of club coefficient difference SD 𝑖


                               50


                               40


                               30


                               20


                               10


                               0
                                             < −50


                                                                  < −35


                                                                                            < −25


                                                                                                                   < −15


                                                                                                                                            < −5


                                                                                                                                                                     <0


                                                                                                                                                                                           <5


                                                                                                                                                                                                                  < 15


                                                                                                                                                                                                                                         < 25


                                                                                                                                                                                                                                                              < 35


                                                                                                                                                                                                                                                                                      < 50

                                                                                                                                                                                                                                                                                                         (1)
                                                                                                                                                                                                                                                                                                              50 ≤ SD 𝑖
                                                                                                                                                                    (1)



                                                                                                                                                                                        (1)



                                                                                                                                                                                                                 (1)



                                                                                                                                                                                                                                        (1)



                                                                                                                                                                                                                                                           (1)



                                                                                                                                                                                                                                                                                     (1)
                                                                                                                                                                     −5 ≤ SD 𝑖


                                                                                                                                                                                           0 ≤ SD 𝑖
                                                                                                                                           (1)




                                                                                                                                                                                                                  5 ≤ SD 𝑖


                                                                                                                                                                                                                                         15 ≤ SD 𝑖


                                                                                                                                                                                                                                                              25 ≤ SD 𝑖


                                                                                                                                                                                                                                                                                      35 ≤ SD 𝑖
                                         (1)



                                                                (1)



                                                                                           (1)



                                                                                                                 (1)




                                                                                                                                            −15 ≤ SD 𝑖
                                             SD 𝑖


                                                                  −50 ≤ SD 𝑖


                                                                                            −35 ≤ SD 𝑖


                                                                                                                   −25 ≤ SD 𝑖




                                                     Home team UEFA club coefficient minus away team UEFA club coefficient

                                                                                                                                                                                                                                         (2)
                                                                                          (b) Distribution of club coefficient share SD 𝑖
                               30
 Number of penalty shootouts




                               25

                               20

                               15

                               10

                                5

                                0
                                    0–0.05

                                                     0.05–0.1

                                                                0.1–0.15

                                                                               0.15–0.2

                                                                                                 0.2–0.25

                                                                                                            0.25–0.3

                                                                                                                                0.3–0.35

                                                                                                                                           0.35–0.4

                                                                                                                                                         0.4–0.45

                                                                                                                                                                          0.45–0.5

                                                                                                                                                                                     0.5–0.55

                                                                                                                                                                                                      0.55–0.6

                                                                                                                                                                                                                  0.6–0.65

                                                                                                                                                                                                                             0.65–0.7

                                                                                                                                                                                                                                               0.7–0.75

                                                                                                                                                                                                                                                          0.75–0.8

                                                                                                                                                                                                                                                                          0.8–0.85

                                                                                                                                                                                                                                                                                        0.85–0.9

                                                                                                                                                                                                                                                                                                   0.9–0.95

                                                                                                                                                                                                                                                                                                                      0.95–1




                                             Home team UEFA club coefficient divided by the sum of UEFA club coefficients

                                                                Figure 2: Distribution of relative UEFA club coefficients


   Figure 6 repeats the same statistical test for goalkeeper market value. Analogous to
Figure 5.a, teams with a substantial advantage in goalkeeper market value win more than
55% of penalty shootouts, which suggests a potential positive impact, although the null


                                                                                                                                                                     6
 Number of penalty shootouts   25


                               20


                               15


                               10


                                5


                                0
                                    0–0.05

                                             0.05–0.1

                                                        0.1–0.15

                                                                   0.15–0.2

                                                                              0.2–0.25

                                                                                         0.25–0.3

                                                                                                    0.3–0.35

                                                                                                               0.35–0.4

                                                                                                                          0.4–0.45

                                                                                                                                         0.45–0.5

                                                                                                                                                    0.5–0.55

                                                                                                                                                               0.55–0.6

                                                                                                                                                                          0.6–0.65

                                                                                                                                                                                     0.65–0.7

                                                                                                                                                                                                0.7–0.75

                                                                                                                                                                                                           0.75–0.8

                                                                                                                                                                                                                      0.8–0.85

                                                                                                                                                                                                                                 0.85–0.9

                                                                                                                                                                                                                                            0.9–0.95

                                                                                                                                                                                                                                                       0.95–1
                                                Home team goalkeeper market value divided by the sum of market values

                                                                                                                                                                                                                      (3)
                                                Figure 3: Distribution of goalkeeper market value share SD 𝑖


hypothesis of randomness cannot be rejected (the minimal 𝑝-value exceeds 0.19).
    Figure 7 shows binomial tests for the time of the last goal, which has not been studied
in the previous literature. The team scoring the last goal wins consistently more than
half of all penalty shootouts, and this proportion gradually increases when the last goal is
scored later. A last goal in extra time implies a success rate over 60%. However, none of
these values are statistically significant at the 5% level. Nonetheless, if the last goal is
scored in the second half of the match or in extra time, the winning probability of the
club scoring the last goal becomes significant at the 10% level (𝑝 = 0.085).
    The impact of strength difference and the time of the last goal on the probability of
winning is investigated by logistic regressions, where we control for the venue, the shooting
order, and the overall goal difference in the second leg. The results for LG 1 and LG 2 are
presented in Table 2. All coefficients are insignificant at the 5% level, but a last goal scored
later has a significant effect at the 10% level if team strength is measured by goalkeeper
market value (models M3 and M6). If UEFA club coefficients are used for this purpose,
the estimated coefficient 𝛽2 remains positive and close to significant with a 𝑝-value below
0.15.
    This mild evidence for the momentum effect is reinforced by the alternative specifications
in Tables A.1 and A.2 in the Appendix, based on LG 3 and LG 4 , as well as the identity
of the club that scored the last goal (LG 5 ). Again, all coefficients are insignificant at
the 5% level, but a last goal scored later has a significant effect at the 10% level if team
strength is measured by goalkeeper market value, with considering regular and extra time
equivalently (model A3). The corresponding coefficients are all positive with a 𝑝-value
below 0.15, suggesting that the insignificance is probably caused by limited sample size.




                                                                                                                                     7
  Number of penalty shootouts




                                                                                      Number of penalty shootouts
                                30                                                                                  40



                                20
                                                                                                                    20

                                10


                                 0                                                                                   0
                                     0.1       0.15      0.2     0.25     0.3                                            0.1       0.15     0.2     0.25     0.3
                                                                    (1)                                                                                (2)
                                             Last goal variable LG 𝑖                                                             Last goal variable LG 𝑖
 Number of penalty shootouts




                                                                                     Number of penalty shootouts
                                30                                                                                  40



                                20
                                                                                                                    20

                                10


                                0                                                                                   0
                                      0.02       0.04     0.06    0.08     0.1                                            0.02       0.04    0.06    0.08     0.1
                                                                    (3)                                                                                (4)
                                             Last goal variable LG 𝑖                                                             Last goal variable LG 𝑖

                                                      Figure 4: Distribution of the last goal variables


4                               Discussion
Investigating whether stronger football teams win significantly more penalty shootouts
than their weaker opponents has been a popular research topic recently. Previous studies
quantified team strength by the division of the club (Arrondel et al., 2019; Krumer, 2020),
betting odds (Wunderlich et al., 2020; Pipke, 2025), or market value (van Hemert and
van der Kamp, 2026). They uniformly find that penalty shootouts differ from a pure coin
toss and skills are positively related to success. However, according to Csató and Petróczy
(2026), penalty shootouts in UEFA club competitions do not fit into this picture when
team strengths are measured by Football Club Elo Ratings: better teams win with the
same probability of 50%.
    Inspired by this controversy, our work has examined the same sample from UEFA
club competitions – after including matches played in the last season – by analysing two
alternative measures of team strength: UEFA club coefficient and the market value of
the goalkeeper. Club coefficients reflect performance in the last five seasons of UEFA
club competitions and have never been used in existing studies. van Hemert and van der
Kamp (2026) have already investigated the market value of the goalkeeper, but for
a different sample of 409 penalty shootouts, which merges national cups, UEFA club
competitions without their qualifiers, and matches of national teams. We have also
considered psychological momentum in a novel way, by taking into account the exact time

                                                                                 8
                                                                      (a) Club coefficient difference



                           60
 Winning probability (%)




                           55



                           50



                           45



                           40



                                                 0                                5                         10                           15                        25
                                        diff >                oeff d
                                                                    iff >                           iff >                        iff >                     iff >
                                coeff                    lub c                               coeff d                  ub co
                                                                                                                            eff d                   coeff d
                           Club                         C                             Cl u b                     Cl                           Cl ub


                                                                            (b) Club coefficient ratio



                           60
 Winning probability (%)




                           55



                           50



                           45



                           40




                                                >   1                             1.5                     >2                           >3                      >    4
                                   eff r   atio                   ff ra   tio >                    atio                         atio                      atio
                             ub co                          b coe                            oeff r                ub co
                                                                                                                         eff r                      oeff r
                           Cl                        Clu                              C lub c                    Cl                           Club c

                                                     Figure 5: Binomial tests: UEFA club coefficient
Note: The dashed lines show the bounds of the 95% Clopper–Pearson exact confidence interval around no
advantage of 50% in a two-sided test.


of the last goal.


                                                                                              9
                            60
  Winning probability (%)




                            55



                            50



                            45



                            40



                                                1                      1.5                      2                     3                     5
                                        tio >                 tio >                  ratio
                                                                                           >
                                                                                                            ratio
                                                                                                                  >
                                                                                                                                  ratio
                                                                                                                                        >
                                V ra                     MV
                                                            ra                    MV                     MV                    MV
                            GK M                    GK                       GK                     GK                    GK

                                                Figure 6: Binomial tests: Goalkeeper market value
Note: The dashed lines show the bounds of the 95% Clopper–Pearson exact confidence interval around no
advantage of 50% in a two-sided test.

                            70

                            65
  Winning probability (%)




                            60

                            55

                            50

                            45

                            40

                            35

                            30

                                           ≥1                    l≥4
                                                                    6                  ≥   75                 ≥ 90                  ≥   106
                                      goal                goa                     goal                   goal                  goal
                                 Last                Last                    Last                   Last                  Last

                                          Figure 7: Binomial tests: Time of the last goal (minute)
Note: The dashed lines show the bounds of the 95% Clopper–Pearson exact confidence interval around no
advantage of 50% in a two-sided test.




                                                                                  10
                   Table 2: Logistic regression models for winning a penalty
                     shootout, baseline last goal variables LG 1 and LG 2

 Model                                M1         M2       M3        M4         M5        M6
                                        (1)       (2)       (3)       (1)       (2)        (3)
 Strength difference                 SD 𝑖      SD 𝑖      SD 𝑖      SD 𝑖      SD 𝑖       SD 𝑖
 Last goal variable                            LG 1                          LG 2
 Constant (𝛽0 )          Coeff     −0.176     −0.230    −0.343    −0.172    −0.230    −0.330
                         SE         0.119      0.276     0.262     0.119     0.276     0.262
                         𝑝-value    0.140      0.404     0.191     0.149     0.404     0.208
                         Odds       0.839      0.794     0.710     0.842     0.794     0.719
 Strength (𝛽1 )          Coeff      0.005      0.112     0.434     0.005     0.120     0.415
                         SE         0.005      0.503     0.474     0.005     0.504     0.472
                         𝑝-value    0.335      0.824     0.359     0.322     0.812     0.380
                         Odds       1.005      1.118     1.544     1.005     1.127     1.514
 Last goal (𝛽2 )         Coeff      1.476      1.455     1.827     1.018     0.993     1.194
                         SE         0.902      0.902     0.979     0.650     0.650     0.716
                         𝑝-value    0.102      0.107    0.062*     0.117     0.127    0.095*
                         Odds       4.377      4.283     6.217     2.769     2.699     3.300
 Field (𝛽3 )             Coeff     −0.164     −0.163    −0.180    −0.166    −0.164    −0.182
                         SE         0.129      0.129     0.140     0.129     0.129     0.140
                         𝑝-value    0.203      0.206     0.198     0.198     0.202     0.194
                         Odds       0.849      0.850     0.835     0.847     0.848     0.834
 First (𝛽4 )             Coeff      0.127      0.124     0.141     0.127     0.124     0.137
                         SE         0.121      0.121     0.133     0.121     0.121     0.133
                         𝑝-value    0.294      0.302     0.288     0.293     0.302     0.302
                         Odds       1.135      1.133     1.152     1.135     1.133     1.147
 Goal diff (𝛽5 )         Coeff      0.010      0.001    −0.048     0.007     0.000    −0.045
                         SE         0.142      0.141     0.153     0.143     0.143     0.155
                         𝑝-value    0.943      0.992     0.754     0.959     0.998     0.771
                         Odds       1.010      1.001     0.953     1.007     1.000     0.956
 Observations                         292        292       246       292       292       246
 AIC                                407.9      408.8     344.6     408.1     409.0     345.3
   Notes: The dependent variable is 1 (0) if the randomly chosen team A wins (loses) the penalty
   shootout. Each column represents a separate regression.
   Standard errors are in parentheses. Significance: * 𝑝 < 10%; ** 𝑝 < 5%; *** 𝑝 < 1%.
   Strength difference and last goal variables are defined in Section 2.


    Regarding team strength, our results are fully in line with Csató and Petróczy (2026):
skills do not matter. Consequently, they contradict previous findings that stronger teams
are more likely to win a penalty shootout. Csató and Petróczy (2026) provide an extensive
discussion of the potential causes. The most likely explanation is the relatively homogeneous
sample of clubs in UEFA club competitions. For example, even though teams with more
valuable goalkeepers have a significantly higher probability of winning according to van
Hemert and van der Kamp (2026), two-thirds of their sample contains shootouts from
national cups (276 out of 409) where the pressure on the favourite team may be weaker.
Another possible cause can be the dominance of penalty shootouts kicked in the last seven
seasons, which provide the majority of our sample (see Figure 1 and Table 1). For instance,
in contrast to earlier works (Apesteguia and Palacios-Huerta, 2010; Palacios-Huerta, 2014;

                                               11
Rudi et al., 2020), recent studies on large samples (Pipke, 2025; Vollmer et al., 2024) do
not find evidence for a first-mover advantage; and the first-mover advantage indeed became
less important in the Netherlands over time (van Ours and van Tuijl, 2026). Weaker teams
perhaps devote more time now to practice penalties, justified by the higher frequency of
penalty shootouts after the removal of the away goals rule.
    We have found mild evidence that psychological momentum, quantified through the
time of the last goal, could have a significant effect on winning probabilities. This would
make sense as, without the last goal, the opponent would qualify, so their players might
be disappointed when they are forced to play a penalty shootout by late events. Krumer
(2021) reports a similar psychological effect: scoring more goals in the second leg has a
positive effect on the probability of winning the shootout, but only for the away team.
    Naturally, the current study has inherent limitations. We do not control for some
variables such as supportive spectators behind the goal, although this factor is found
to be insignificant by Butler et al. (2026). Our sample contains fewer than 300 penalty
shootouts, even though it is comprehensive regarding the last two and a half decades of
UEFA club competitions. The sample size could be increased mainly by waiting for the
arrival of more data over time, since goalkeeper market values are essentially unavailable
before 2000, as Figure 1 shows. Finally, the data come from elite European club football,
and the dynamics of penalty shootouts at lower levels, in domestic cups, and in women’s
football may be different.
    To conclude, our paper has two important messages for research on penalty shootouts.
The impact of team strength (players’ skills) requires further investigation, as empirical
observations remain inconclusive so far. Even more importantly, since scoring the last
goal towards the end of the match appears to be positively associated with the win of the
comeback team, appropriate control variables should be included in all future studies.


Data availability statement
The data analysed during the current study are public and available from the corresponding
author on reasonable request.


Acknowledgements
We appreciate the help of Milán Kolonics and Dóra Gréta Petróczy in data collection.
The research was supported by the National Research, Development and Innovation
Office under Grants Advanced 152220 and FK 145838, and by the János Bolyai Research
Scholarship of the Hungarian Academy of Sciences.


References
Apesteguia, J. and Palacios-Huerta, I. (2010). Psychological pressure in competitive
 environments: Evidence from a randomized natural experiment. American Economic
 Review, 100(5):2548–2564.

Arrondel, L., Duhautois, R., and Laslier, J.-F. (2019). Decision under psychological
  pressure: The shooter’s anxiety at the penalty kick. Journal of Economic Psychology,
  70:22–35.

                                            12
Azar, O. H. and Bar-Eli, M. (2023). Penalty kicks as cross-fertilization: On the economic
  psychology of sports. Asian Journal of Sport and Exercise Psychology, 3(1):8–12.
Brinkschulte, M., Wunderlich, F., Furley, P., and Memmert, D. (2023). The obligation to
  succeed when it matters the most–The influence of skill and pressure on the success in
  football penalty kicks. Psychology of Sport and Exercise, 65:102369.
Butler, D., Butler, R., and Singleton, C. (2026). Do professionals choke in the face of
 pressure and distraction? Journal of Economic Psychology, 117:102940.
Csató, L. (2024). Club coefficients in the UEFA Champions League: Time for shift
  to an Elo-based formula. International Journal of Performance Analysis in Sport,
  24(2):119–134.
Csató, L. and Petróczy, D. G. (2026). Are penalty shootouts better than a coin toss?
  Evidence from international club football in Europe. Journal of Sports Economics,
  27(6):713–734.
Forrest, D., Kościółek, S., and Tena, J. D. (2025). The removal of the away goals rule:
  Intended or unintended consequences? Manuscript. DOI: 10.2139/ssrn.5239269.
Krumer, A. (2020). Pressure versus ability: Evidence from penalty shoot-outs between
  teams from different divisions. Journal of Behavioral and Experimental Economics,
  89:101578.
Krumer, A. (2021). Does psychological momentum differ for home and away teams?
  Evidence from penalty shoot-outs in European cups. In Altman, H. J. R., Altman,
  M., and Torgler, B., editors, Behavioural Sports Economics, pages 159–171. Routledge,
  London, United Kingdom.
Palacios-Huerta, I. (2014). Beautiful Game Theory: How Soccer Can Help Economics.
  Princeton University Press, Princeton, New Jersey, USA.
Pipke, D. (2025). No evidence of first-mover advantage in a large sample of penalty
  shootouts. Journal of Economic Psychology, 108:102816.
Rudi, N., Olivares, M., and Shetty, A. (2020). Ordering sequential competitions to reduce
  order relevance: Soccer penalty shootouts. PLoS ONE, 15(12):e0243786.
van Hemert, R. and van der Kamp, J. (2026). Team strength and penalty shootouts in
  soccer: Market value predicts the winner. International Journal of Sports Science &
  Coaching, in press. DOI: 10.1177/17479541261416771.
van Ours, J. C. and van Tuijl, M. (2026). Performing under pressure: Revisiting penalty
  shootouts. Manuscript. URL: https://papers.tinbergen.nl/26052.pdf.
Vollmer, S., Schoch, D., and Brandes, U. (2024). Penalty shoot-outs are tough, but the
  alternating order is fair. PLoS ONE, 19(12):e0315017.
Wood, G., Jordet, G., and Wilson, M. R. (2015). On winning the “lottery”: Psychological
 preparation for football penalty shoot-outs. Journal of Sports Sciences, 33(17):1758–1765.
Wunderlich, F., Berge, F., Memmert, D., and Rein, R. (2020). Almost a lottery: The
 influence of team strength on success in penalty shootouts. International Journal of
 Performance Analysis in Sport, 20(5):857–869.

                                            13
Appendix

               Table A.1: Logistic regression models for winning a penalty
                 shootout, alternative last goal variables LG 3 and LG 4

Model                                A1         A2        A3        A4         A5        A6
                                      (1)       (2)        (3)       (1)       (2)        (3)
Strength difference                SD 𝑖      SD 𝑖       SD 𝑖      SD 𝑖      SD 𝑖       SD 𝑖
Last goal variable                           LG 3                           LG 4
Constant (𝛽0 )        Coeff      −0.180     −0.236    −0.340     −0.173    −0.236    −0.322
                      SE          0.119      0.276     0.262      0.119     0.276     0.261
                      𝑝-value     0.129      0.392     0.194      0.146     0.392     0.217
                      Odds        0.835      0.790     0.711      0.841     0.789     0.725
Strength (𝛽1 )        Coeff       0.005      0.114     0.417      0.005     0.130     0.394
                      SE          0.005      0.503     0.473      0.005     0.505     0.472
                      𝑝-value     0.354      0.821     0.378      0.326     0.796     0.404
                      Odds        1.005      1.121     1.518      1.005     1.139     1.483
Last goal (𝛽2 )       Coeff       6.360      6.359     8.387      3.537     3.465     4.201
                      SE          4.160      4.161     4.518      2.396     2.401     2.670
                      𝑝-value     0.126      0.126    0.063*      0.140     0.149     0.116
                      Odds        578.0      577.9    4391.7      34.38     31.97     66.74
Field (𝛽3 )           Coeff      −0.162     −0.161    −0.180     −0.165    −0.164    −0.182
                      SE          0.129      0.129     0.140      0.129     0.129     0.140
                      𝑝-value     0.208      0.212     0.200      0.198     0.203     0.193
                      Odds        0.850      0.852     0.836      0.848     0.849     0.833
First (𝛽4 )           Coeff       0.125      0.123     0.141      0.126     0.123     0.134
                      SE          0.121      0.121     0.133      0.121     0.121     0.133
                      𝑝-value     0.301      0.309     0.288      0.297     0.306     0.313
                      Odds        1.133      1.130     1.152      1.134     1.131     1.144
Goal diff (𝛽5 )       Coeff       0.046      0.036    −0.010      0.029     0.020    −0.022
                      SE          0.135      0.135     0.146      0.139     0.139     0.151
                      𝑝-value     0.736      0.788     0.946      0.836     0.883     0.882
                      Odds        1.047      1.037     0.990      1.029     1.021     0.978
Observations                        292        292       246        292       292       246
AIC                               408.5      409.4     345.5      408.2     409.0     344.5
  Notes: The dependent variable is 1 (0) if the randomly chosen team A wins (loses) the penalty
  shootout. Each column represents a separate regression.
  Standard errors are in parentheses. Significance: * 𝑝 < 10%; ** 𝑝 < 5%; *** 𝑝 < 1%.
  Strength difference and last goal variables are defined in Section 2.




                                             14
       Table A.2: Logistic regression models for winning
          a penalty shootout, last goal variable LG 5

Model                                     A7           A8            A9
                                           (1)          (2)           (3)
Strength difference                     SD 𝑖        SD 𝑖           SD 𝑖
Last goal variable                                 LG 5
Constant (𝛽0 )      Coeff            −0.172        −0.218        −0.337
                    SE                0.119         0.275         0.262
                    𝑝-value           0.148         0.429         0.198
                    Odds              0.842         0.804         0.714
Strength (𝛽1 )      Coeff             0.005         0.094         0.436
                    SE                0.005         0.502         0.473
                    𝑝-value           0.329         0.852         0.357
                    Odds              1.005         1.098         1.546
Last goal (𝛽2 )     Coeff             0.214         0.208         0.262
                    SE                0.149         0.149         0.162
                    𝑝-value           0.151         0.162         0.106
                    Odds              1.239         1.231         1.299
Field (𝛽3 )         Coeff            −0.169        −0.168        −0.187
                    SE                0.129         0.129         0.140
                    𝑝-value           0.190         0.192         0.182
                    Odds              0.845         0.846         0.830
First (𝛽4 )         Coeff             0.125         0.123         0.138
                    SE                0.121         0.120         0.133
                    𝑝-value           0.300         0.309         0.299
                    Odds              1.133         1.131         1.148
Goal diff (𝛽5 )     Coeff             0.002        −0.006        −0.056
                    SE                0.147         0.147         0.159
                    𝑝-value           0.991         0.969         0.724
                    Odds              1.002         0.994         0.945
Observations                            292           292           246
AIC                                   408.4         409.3         345.6
 Notes: The dependent variable is 1 (0) if the randomly chosen team A wins
 (loses) the penalty shootout. Each column represents a separate regression.
 Standard errors are in parentheses. Significance: * 𝑝 < 10%; ** 𝑝 < 5%;
 *** 𝑝 < 1%.
 Strength difference and last goal variables are defined in Section 2.




                                   15
