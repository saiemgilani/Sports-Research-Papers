<!-- source: library/preprints/arXiv/2026/2026 - Ranking-based competitive balance measures in Formula One - Petr czy et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.23303 -->
<!-- authors: Dóra Gréta Petróczy, László Csató -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Ranking-based competitive balance measures in Formula One

                                                            Ranking-based competitive balance
                                                                measures in Formula One
                                                              Dóra Gréta Petróczya                        László Csatób

                                                                                   28th July 2026


                                                                                       Abstract
                                                 Competitiveness in racing sports can be measured by comparing the start and finish
arXiv:2607.23303v1 [econ.GN] 25 Jul 2026




                                                 rankings within races, as well as the start and finish rankings across races in a season.
                                                 Since the importance of position changes is non-uniform and variance at the top
                                                 of the ranking is more interesting than at the bottom of the ranking, we propose
                                                 using weighted distances for this purpose. Therefore, two weighting schemes are
                                                 applied and compared to the standard Kemény distance to analyse the Formula One
                                                 between 1950 and 2024. The evolution of competitive balance is unexpectedly robust
                                                 to the weights, but competition is more intense if one focuses on the top positions.
                                                 Competitive balance has been more unfavourable in the last two decades than ever
                                                 before. Statistical tests uncover three structural breaks in competitive balance that
                                                 are closely related to regulatory changes, highlighting the role of decision-makers in
                                                 the evolution of competitiveness.
                                                 Keywords: competitive balance; Formula One; ranking; sports economics; weighted
                                                 distance
                                                 MSC class: 62P20, 91-10, 91B14
                                                 JEL classification number: D63, L83, Z20




                                             a
                                                E-mail: apetroczy@metropolitan.hu
                                           Budapest Metropolitan University, Budapest, Hungary
                                              b
                                                E-mail: laszlo.csato@sztaki.hun-ren.hu
                                           Institute for Computer Science and Control (SZTAKI), Hungarian Research Network (HUN-REN),
                                           Laboratory on Engineering and Management Intelligence, Research Group of Operations Research and
                                           Decision Systems, Budapest, Hungary
                                           Corvinus University of Budapest (BCE), Institute of Operations and Decision Sciences, Department of
                                           Operations Research and Actuarial Sciences, Budapest, Hungary


                                                                                            1

1     Introduction
The seminal paper Szymanski (2003) raises the following question as a prominent example
of a design issue in sports: How evenly balanced should the competing teams be in the
NASCAR or Formula One championships? The answer to this problem calls first for
an appropriate measure of competitive balance. Peeters and Wesselbaum (2023) have
recently suggested quantifying competitive balance in racing sports based on the idea that
each race establishes a ranking of the contestants, and the variability of this ranking over
the season is directly related to outcome uncertainty. However, using Kemény distance
(Kemeny, 1959; Kemeny and Snell, 1962)—the number of pairs of alternatives ranked in
an opposite order—to measure the dissimilarity between two rankings is debatable, as its
value does not depend on where the switches occur. Consequently, the distance between
two race results is the same if the first two or the last two drivers are exchanged.
    Contrarily, it is reasonable to assume that the ranking places need to be distinguished
according to their significance for fans (Manasis and Ntzoufras, 2014). In sports, the race
winner is usually more important than the runner-up, the second place is more important
than the third, and so on. Indeed, even though Formula One has used several point
scoring systems in its history, the differences between the value of subsequent positions
have always been monotonically decreasing (Haigh, 2009; Csató, 2023).
    Therefore, instead of the Kemény distance, we will use a class of semi-metrics introduced
by Can (2014), which allows quantifying disagreements according to their positions in the
ranking. This measure generalises the Kemény metric on strict preferences. It satisfies
the triangle inequality and can be calculated relatively easily if the associated weights are
monotonically decreasing from the top to the bottom of the ranking, as assumed by us.
    Our main contribution to the extensive literature on competitive balance resides in
suggesting novel indicators based on the weighted distance of Can (2014). The parametric
method can be used to quantify the (dis)similarity of two strict rankings. The only
restriction on the weights assigned is that they should be monotonically decreasing (or
increasing, but this is not relevant in the context of sports). The exact weights may be
determined by questionnaires or empirical estimations; alternatively, a wide set of weights
is worth considering to explore the robustness of the findings.
    We apply these competitive balance measures to Formula One by comparing start and
finish rankings within races, as well as start rankings and finish rankings in subsequent
races of a season. Since the race results rank the drivers rather than the teams, our focus
is on driver-level competitive balance in order to avoid the numerous problems caused by
deriving team-corrected rankings. The paper contains two further novelties in measuring
competitive balance in Formula One. First, we use the Bai–Perron test to automatically
detect and date structural breaks with the aim of connecting them to regulatory changes.
Second, we consider the longest possible dataset, covering all seasons from 1950 to 2024.
    The structure of the study is as follows. Section 2 provides a concise overview of
related papers, focusing on competitive balance and its effects in Formula One. Section 3
introduces the methodology and data used to conduct the numerical analysis in Section 4.
Section 5 ends with concluding remarks.


2     Literature review
Formula One is often considered as the pinnacle of motorsport. Unsurprisingly, its
competitive balance has been the subject of several academic papers. Mastromarco and

                                             2

Runkel (2009) is the first study connecting rule changes to competitive balance in Formula
One. Based on the seasons from 1950 to 2005, they find evidence that rule changes usually
follow unbalanced seasons and significantly improve competitive balance in the subsequent
years. Krauskopf et al. (2010) introduce the ‘superstar’ effect: attractiveness is increased
not just by better competitive balance, but also by the duel at the top. Judde et al.
(2013) examine competitive balance between 1950 and 2010 using indicators such as the
championship decision point, the number of lead changes per race, and concentration indices
based on wins and points. Rule changes are shown to significantly increase championship
uncertainty by keeping title races alive longer, while they have a limited impact on race-level
uncertainty or long-term dominance. Budzinski and Feddersen (2020) broaden the analysis
by distinguishing within-race, within-season, and inter-season competitive balance and
considering several indicators, including lead changes, Gini coefficients, leading laps, leading
distance, and rank-correlation measures. Conclusions about competitive balance are found
to strongly depend on the measurement approach, although several indicators suggest
a modest long-run improvement in competitiveness, with signs of renewed dominance
since 2010. Lee et al. (2026) use Gini coefficients and Lorenz curves to compare the
inequality in lap times in the 2021 and 2022 seasons. Quantile regressions reveal that lap
times decreased for the slowest drivers and increased for faster drivers in 2022, implying a
reduced lap-time dispersion.
    Analogous to team sports (Groot, 2008; Csató and Petróczy, 2025), ranking-based
approaches have recently been suggested to measure competitive balance in Formula One.
Peeters and Wesselbaum (2023) use a method based on Kemény distance (Kemeny, 1959),
which captures the number of positional changes—interpreted as the minimal number of
overtakes—required to transform one race ranking into another. This approach improves
on traditional indices (e.g. Gini, Herfindahl–Hirschman index, standard deviation) by
incorporating the full distribution of positions rather than focusing on winners or points
totals. Similarly, Pedroche (2024) applies a ranking-based normalised strength index
derived from Kendall-type measures to evaluate competitive balance across seasons.
    Using race-by-race rankings, Pedroche (2024) finds relatively stable levels of competit-
iveness between 2012 and 2022, with similar patterns across the championships of drivers
and constructors. In contrast, Peeters and Wesselbaum (2023) identify temporal variation
linked to regulatory changes, including a decline in competitiveness during the mid-2000s
to early 2010s, associated with rule changes such as engine restrictions. Races have become
increasingly predictable over time, particularly due to reduced mechanical failures and
more homogeneous strategic conditions.
    The second major strand of literature investigates the economic implications of compet-
itive balance, particularly its impact on spectator demand. Classical theory predicts that
higher uncertainty increases fan interest; however, empirical evidence from Formula One
remains mixed and often contradictory. According to Schreyer and Torgler (2018), TV
demand is shaped by race outcome uncertainty, proxied by performance differences among
drivers with the best qualifying performances. Based on Google Trends data, a third of
search interest for the Formula One world drivers’ championship is lost when pennant-
race uncertainty is removed (Garcia-del Barrio and Reade, 2022). On the other hand,
Gasparetto et al. (2024) find a non-linear (inverted U-shaped) relationship between attend-
ance and uncertainty; hence, both overly predictable and excessively random outcomes
reduce demand. Baecker et al. (2024) demonstrate that the effect of outcome uncertainty
is context-dependent, varying across broadcast channels, audiences, and measurement
methods, and is often weaker than other factors such as race timing or accessibility. Fahy


                                               3

et al. (2026) do not find any evidence to support the uncertainty of outcome hypothesis:
the audience in the United States may even prefer less competitive races, with higher
viewership associated with greater differences in betting odds, that is, more predictable
outcomes.
    To summarise, competitive balance in Formula One is moderate, rule-sensitive, and
not necessarily positively linked to demand. While recent advances in measurement—
particularly ranking-based methods—have improved our understanding of competitiveness,
empirical evidence on its effects is far from conclusive.


3     Data and methodology
Section 3.1 presents the underlying data, and Section 3.2 describes the proposed method
to measure competitive balance in Formula One. Finally, Section 3.3 summarises the
background of identifying structural breaks.

3.1    Data
We have downloaded the Formula 1 World Championship (1950–2024) database from
Kaggle, compiled from the ERGAST API. This contains the start and finish positions of
all the 1125 races in the 75 seasons between 1950 and 2024 (15 races per year on average).
The number of drivers and races each year is given in Table A.1 in the Appendix. Note
the declining trend in the number of drivers and the consistent increase in the number
of races: in recent years, the two values are roughly equal around 20, while there were
usually at most 10 races in the 1950s with more than 80 drivers.
    According to our definition, if a driver does not qualify or starts the race from the pit
lane, he is assigned to the last starting position. For example, Valtteri Bottas qualified as
the 17th in the 2024 Canadian Grand Prix, but was required to start the race from the pit
lane; thus, we assign the 19th position to him. In the case of more than one driver starting
from the pit lane, the final race result is used as a tie-breaking rule in the last positions.
    The official methodology is followed for the final ranking; retired drivers are ranked
according to their number of laps finished. For instance, the last driver who finished the
2024 Canadian Grand Prix was the 15th Zhou Guanyu. Five drivers retired in the race
due to accident, collision, or engine failure. Among them, Carlos Sainz Jr. was the 16th
by performing 52 laps, and Logan Sargeant was the 20th since he retired after 23 laps.

3.2    Weighted distance between rankings
Peeters and Wesselbaum (2023) use the Kemény distance (Kemeny, 1959; Kemeny and
Snell, 1962) to measure competitive balance in Formula One. This is simply the number
of pairwise disagreements between two rankings. However, although the minimum number
of overtakes that should have occurred during a race is indeed relevant, it neglects the
position-dependent importance of the positional changes. Therefore, as discussed in the
Introduction, we use the weighted distance proposed by Can (2014).
    The Kemény distance of the reference and observed rankings counts the number of
adjacent swaps in an arbitrary order. In contrast, the weighted distance of Can (2014)
should be computed by the winners’ decomposition if the weights are monotonically
decreasing in order to obtain a measure satisfying the triangle inequality. Starting from an


                                              4

observed ranking, the winners’ decomposition permutes first the winner of the reference
ranking to the top, then the runner-up to the second place, and so on, as illustrated below.

Example 1. Consider four items 𝐴, 𝐵, 𝐶, and 𝐷. The observed ranking is 𝐶 > 𝐴 >
𝐷 > 𝐵, and the reference ranking is 𝐴 > 𝐵 > 𝐶 > 𝐷. We want to create the reference
ranking from the observed ranking.
   In the first step, 𝐴 should be moved to the first position, which can be achieved by
one swap between positions 1 and 2:

                        𝐶>𝐴>𝐷>𝐵               →        𝐴>𝐶>𝐷>𝐵

In the second step, 𝐵 needs to be moved to the second position, which can be done by
two swaps, one between positions 3 and 4, and the next between positions 2 and 3:

           𝐴>𝐶>𝐷>𝐵             →     𝐴>𝐶>𝐵>𝐷                    →   𝐴>𝐵>𝐶>𝐷

The reference ranking is created, no further swap is necessary.
   The total number of adjacent swaps is 𝑑𝐾 = 3: one between positions 1 and 2, one
between positions 2 and 3, and one between positions 3 and 4.

   For 𝑛 items, the maximum number of pairwise disagreements is 𝑛(𝑛 − 1)/2. Hence,
the normalised Kemény distance is
                                                2𝑑𝐾
                                     𝑑˜𝐾 =             ,
                                              𝑛(𝑛 − 1)

which equals 0.5 in Example 1.
   In the case of Formula One, it is reasonable to distinguish swaps between different
positions. Therefore, we use the weighted distance of Can (2014):
                                               𝑛−1
                                        (w)
                                     𝑑𝐶 =
                                               ∑︁
                                                     𝑤 𝑘 𝑠𝑘 ,
                                               𝑘=1

where 𝑠𝑘 denotes the number of swaps between positions 𝑘 and 𝑘 + 1, and w = [𝑤𝑘 ] is
a nonnegative, monotonically decreasing (𝑛 − 1)-dimensional weight vector. Note that
 (w)
𝑑𝐶 = 𝑑𝐾 if 𝑤𝑘 = 1 for all 1 ≤ 𝑘 ≤ 𝑛 − 1.
                      (w)
   The maximum of 𝑑𝐶 is achieved when two opposite rankings are compared, which
implies 𝑘 swaps between positions 𝑘 and 𝑘 + 1. Hence, the normalised weighted distance is
                                              ∑︀𝑛−1
                                                𝑤 𝑘 𝑠𝑘
                                    𝑑˜𝐶 = ∑︀𝑘=1
                                      (w)
                                            𝑛−1        .
                                            𝑘=1 𝑤𝑘 𝑘

   We consider three sets of weights:

     • Standard Kemény distance: 𝑤𝑘 = 1 for all 1 ≤ 𝑘 ≤ 𝑛 − 1;

     • The top-heavy inverse weighting (Csató, 2017): 𝑤𝑘 = 1/𝑘 for all 1 ≤ 𝑘 ≤ 𝑛 − 1;
                                                                      √︁
     • The inverse square root weighting (Ausloos, 2024): 𝑤𝑘 =             1/𝑘 for all 1 ≤ 𝑘 ≤
       𝑛 − 1.



                                               5

                                                                       (w)
In the case of the top-heavy weighting 𝑤𝑘 = 1/𝑘, the maximum is 𝑑𝐶,max = 𝑛 − 1. Thus,
𝑑˜𝐶 = (1 + 1/2 + 1/3)/3 = 11/18 ≈ 0.611 in Example 1, and competitive balance is more
  (w)

favourable when changes in the top positions are judged to be more important.
    The value of our competitiveness measure, the normalised weighted distance 𝑑˜𝐶 , is
                                                                                 (w)

between 0 and 1; a higher value means more variation and more intense competition.
    Analogous to Peeters and Wesselbaum (2023), the following indicators of competitive
balance are computed each year, consisting of 𝑚 races:

      • Weighted distance of start–finish rankings: the average normalised distance
        between the rankings implied by start and finish positions in all races;

      • Weighted distance of start–start rankings: the average normalised distance between
        the rankings implied by start positions in all the possible 𝑚(𝑚 − 1) pairs of races
        (restricted to the set of drivers who took part in both races);

      • Weighted distance of finish–finish rankings: the average normalised distance
        between the rankings implied by finish positions in all the possible 𝑚(𝑚 − 1) pairs
        of races (restricted to the set of drivers who took part in both races).

3.3    Identifying structural breaks
The structural changes in our competitive balance measures are detected and dated by
the Bai–Perron method (Bai and Perron, 1998, 2003). This procedure has been used to
identify significant changes in competitive balance for association football (Lee and Fort,
2012), baseball (Lee and Fort, 2005), and basketball (Mills and Salaga, 2015), but, as far
as we know, no previous study has applied it to analyse competitive balance in Formula
One.
    The method is designed to estimate unknown break dates in linear models by minimising
the residual sum of squares over alternative segmentations of the sample. In our setting, the
dependent variable is an annual competitive balance measure, and the model is specified
as follows:
                       CB 𝑡 = 𝛼𝑗 + 𝛽𝑗 𝑡 + 𝑢𝑡 ,   𝑡 = 𝑇𝑗−1 + 1, . . . , 𝑇𝑗 ,
where CB 𝑡 denotes the competitive balance measure in season 𝑡, and and 𝛼𝑗 and 𝛽𝑗 are
regime-specific parameters in segment 𝑗. Consequently, the breakpoints indicate structural
changes in the trend of competitive balance rather than merely a temporary fluctuation
in one season. The breakpoints are estimated by the breakpoints function of the R
package strucchange (Zeileis et al., 2002). We use the default setting of the package for
the trimming parameter of minimum segment size, ℎ = 0.15; each regime must contain
at least 15% of the observations. Crucially, the Bai–Perron procedure allows structural
changes in competitive balance to be detected endogenously rather than imposing the
number of breaks or their dates in advance.


4     Results
First, we calculate the normalised Kemény distance between the start and finish positions
within all races in a season, and take their average. Thus, Figure 1 is comparable to Peeters
and Wesselbaum (2023, Figure 2), but they used different normalisation and focused on



                                             6

                             0.34
Normalised Kemény distance



                             0.32


                              0.3


                             0.28


                             0.26


                             0.24



                                       1995                     2000                              2005                                 2010                    2015
                                                                                                      Year

                                Figure 1: Normalised Kemény distance of start–finish rankings, 1993–2019
                                                                       sliding skirts, Concorde




                                                                                                                                                                         Ground effect
                                                                                                                     Safety reform

                                                                                                                                     Narrow cars




                                                                                                                                                          Aero reform
                                                                                                         Turbo ban
                                              1.5L era




                                                                                                                                                            Hybrid
                              0.4




                                                                                                                                                             DRS
                                                         3.0L
Normalised Kemény distance




                             0.35



                              0.3



                             0.25



                              0.2


                                1950      1960                  1970   1980                                    1990                                2000     2010        2020
                                                                                                      Year

                                          Figure 2: Normalised Kemény distance of start–finish
                                                 rankings with major regulatory changes


teams rather than on drivers. Nonetheless, the pattern is quite similar; only the trends
around 2000 differ slightly.
   Figure 2 shows the competitive balance values for the whole period from 1950 to 2024,
highlighting the most important rule changes. In 1961, the introduction of the 1.5-litre
engine marked a fundamental shift toward lower-powered cars. This was followed in 1966
by the transition to the 3.0-litre era, leading to increased power and renewed competitive


                                                                                                  7

                              0.45
 Normalised Kemény distance




                               0.4


                              0.35


                               0.3


                              0.25


                               0.2

                                 1950   1960   1970         1980          1990      2000         2010   2020
                                                                       Year
                                                      Original           5-year moving average

        Figure 3: Normalised Kemény distance of start–finish rankings with structural breaks


differentiation among teams. Another major turning point occurred in 1989 with the ban
on turbocharged engines, which eliminated a key source of performance disparity. The
1994 season implemented comprehensive safety reforms in response to fatal accidents (the
San Marino Grand Prix saw the death of the three-time World Champion Ayrton Senna),
including restrictions on electronic driver aids and aerodynamic features. In 1998, further
regulatory reform resulted in narrower cars and grooved tyres.
    The 2009 aerodynamic overhaul, often associated with the emergence of Brawn GP,
aimed to promote overtaking by simplifying airflow structures, thereby influencing race
variability. In 2011, the introduction of the Drag Reduction System (DRS) provided a
mechanical tool to facilitate overtaking, though its effectiveness depended on the underlying
competitive parity. The 2014 transition to hybrid power units marked another profound
technological shift. Most recently, the 2022 regulations—in the focus of the recent study Lee
et al. (2026)—reintroduced ground-effect aerodynamics with the explicit goal of improving
wheel-to-wheel racing and reducing turbulence.
    Most of these regulatory interventions have empirically observable effects on competitive
balance, especially in the first year when they become effective. However, the impact of
the rule changes appears to be more moderate in recent years.
    As described in Section 3.3, structural breaks are identified using the method of Bai
and Perron (2003). Figure 3 presents the 5-year moving average of competitive balance, as
well as the three breakpoints that are detected. The moving average highlights long-term
structural changes, smoothing out short-term fluctuations. The first breakpoint coincides
with the transition from the 1.5-litre engine to the subsequent 3.0-litre era: the 1965
season was the final year of the 1.5-litre regulation, the following season allowed 3.0-litre
naturally aspirated engines and 1.5-litre supercharged engines. The second break in the
early 1980s occurred in a period marked by both technical and institutional changes after
more than a decade of worsening competitive balance. In 1981, restrictions on sliding skirts

                                                                   8

       Table 1: Sensitivity analysis of the Bai–Perron test, start–finish positions

                                           Weight vector
 Min                                                                     √︁
           𝑤𝑘 = 1 (Kemény)           𝑤𝑘 = 1/𝑘 (Csató, 2017)       𝑤𝑘 =        1/𝑘 (Ausloos, 2024)
 5%     1965, 1981, 1987, 1990           1965, 1981, 1991                1965, 1982, 1991
 10%       1965, 1982, 1991              1965, 1981, 1991                1965, 1982, 1991
 15%       1965, 1981, 1992              1965, 1981, 1992                1965, 1982, 1992
 20%          1965, 1991                       1967                         1965, 1991
   Min is the trimming parameter, the minimum distance required between two consecutive breakpoints
   as a proportion of the total sample size.
   The cells show the years of structural breaks.


were introduced to curb the extreme performance of ground-effect cars, while the first
Concorde Agreement reshaped the commercial and organisational structure of Formula
One. In contrast, Formula One did not undergo a single technical reset, comparable to the
1966 engine regulation or the 1981 ground-effect restrictions, around the third breakpoint
in 1992. Rather, it seems that competitive balance has become less volatile due to the
continuously decreasing rate of technical failures.
    Peeters and Wesselbaum (2023) found three breakpoints visually in 2005, 2011, and
2019. Our results with longer data are different, and we do not detect any breakpoint in
the 1993–2019 period analysed by them.
    Figure 4 repeats this investigation by using weighted distances. The main disagreement
is that in the early years, the new measures are less volatile since most of the swaps were
at the bottom of the ranking. The patterns of the two weighting schemes, proposed by
Csató (2017) and Ausloos (2024), are almost identical. However, the absolute value of the
indicator is consistently higher for the top-heavy weighting 𝑤𝑘 = 1/𝑘. Consequently, the
competition turns out to be more balanced if one focuses on the top positions.
    Figure 5 aims to explore the evolution of competitive balance based on our three
indicators, standardised to their level in 1950. Their movements are highly consistent,
especially in the last three decades, although the Kemény distance suggests a more
unfavourable picture roughly until 1990. Crucially, competitiveness within races is worse
in the last two decades—after the dominance of Michael Schumacher—than ever before.
This key result has not been observed by Peeters and Wesselbaum (2023) due to their
restricted sample.
    Table 1 investigates the sensitivity of the structural breaks to the minimum distance
of two consecutive breakpoints in the Bai–Perron test. Clearly, the existence of three
structural breaks is difficult to deny.
    Peeters and Wesselbaum (2023) also compute the average Kemény distance between
the start and finish positions over all races within the seasons, which they call mean
competitiveness across seasons. Figure 6 substantially extends their dataset. The main
conclusion remains the same: the finish positions always imply a higher competitive balance
than the start positions. This is expected as retirement gives an additional randomness to
finish rankings, and qualifying is more predictable than the race itself due to the minimal
interaction between cars.
    The time series based on finish positions varies less. We find only one structural
break for the finish rankings (1963), and three for the start rankings (1967, 1994, 2009).
The Bai–Perron test reinforces the statement of Peeters and Wesselbaum (2023) that


                                                9

                                                 (a) Weight vector: 𝑤𝑘 = 1/𝑘 (Csató, 2017)
                               0.55


                                0.5
Normalised weighted distance




                               0.45


                                0.4


                               0.35


                                0.3


                               0.25

                                  1950   1960         1970         1980               1990       2000        2010   2020
                                                                               Year

                                                                               √︀
                                                (b) Weight vector: 𝑤𝑘 =             1/𝑘 (Ausloos, 2024)

                               0.45
Normalised weighted distance




                                0.4



                               0.35



                                0.3



                               0.25



                                0.2
                                  1950   1960         1970         1980               1990       2000        2010   2020
                                                                               Year
                                                             Original                5-year moving average

    Figure 4: Normalised weighted distance of start–finish rankings with structural breaks


competitiveness based on start positions increased between 1993 and 2005, as well as
between 2011 and 2019. However, competitive balance certainly did not improve in recent
decades based on finish positions.
   Analogously, according to the weighted distances in Figure 7, the start rankings have

                                                                          10

      Standardised distance (1950 = 1)   1.4



                                         1.2



                                           1



                                         0.8



                                         0.6


                                           1950         1960       1970         1980           1990         2000    2010    2020
                                                                                            Year
                                                        Kemény distance 𝑤𝑘 = 1                 Weighted distance 𝑤𝑘 = 1/𝑘
                                                                               √︀
                                                        Weighted distance 𝑤𝑘 = 1/𝑘

                                               Figure 5: Evolution of competitive balance based on start–finish rankings

                                          0.5

                                         0.45
Normalised Kemény distance




                                          0.4

                                         0.35

                                          0.3

                                         0.25

                                          0.2

                                         0.15

                                          0.1
                                            1950         1960      1970         1980           1990         2000    2010    2020
                                                                                            Year
                                                                          Start–start              Finish–finish

                                                         Figure 6: Normalised Kemény distance of start–start
                                                           and finish–finish rankings with structural breaks


become increasingly competitive relative to the finish rankings. The break points are
almost identical to those in Figure 5. There are again three changes in 1967, 1996, 2009

                                                                                       11

                                                (a) Weight vector: 𝑤𝑘 = 1/𝑘 (Csató, 2017)
                               0.6
Normalised weighted distance




                               0.5



                               0.4



                               0.3



                               0.2

                                 1950   1960        1970         1980              1990      2000    2010   2020
                                                                          Year
                                                           Start–start              Finish–finish

                                                                              √︀
                                               (b) Weight vector: 𝑤𝑘 =         1/𝑘 (Ausloos, 2024)



                               0.5
Normalised weighted distance




                               0.4



                               0.3



                               0.2




                                 1950   1960        1970         1980              1990      2000    2010   2020
                                                                          Year
                                                           Start–start              Finish–finish

                                        Figure 7: Normalised weighted distance of start–start
                                          and finish–finish rankings with structural breaks


for start-start positions, and one change in 1965 for finish-finish positions. Last but not
least, the top-heavy weights 𝑤𝑘 = 1/𝑘 indicate a more intense competition.

                                                                         12

   Interestingly, as revealed by all measures, competitive balance based on start positions is
moving closer and closer to competitive balance based on finish positions after a substantial
gap between 1965 and 1995. In the last seasons, the rankings in the qualifications and the
races are fully comparable in terms of their volatility.


5     Conclusions
This paper has developed an approach to measuring competitive balance in Formula One
by using weighted distances between race rankings. Building on the ranking-based method
of Peeters and Wesselbaum (2023), we argue that the standard Kemény distance can be
refined by taking into account the position-dependent importance of swaps. In particular,
a change at the top of the ranking is likely to be more relevant to both decision-makers
and spectators compared to a change at the bottom of the ranking. The weighted distance
suggested by Can (2014) can address this issue.
    Using the longest available Formula One dataset, covering all seasons from 1950 to
2024, we have calculated both standard and weighted competitive balance indicators at
the level of drivers. The key results emerge: (1) the long-run evolution of competitive
balance is unexpectedly robust with respect to the weighting scheme; (2) the intensity
of competition is higher among the fastest drivers; and (3) competitive balance is more
unfavourable in the last two decades than ever before.
    According to the structural break analysis, competitive balance in Formula One has
evolved through distinct regimes. Most shifts detected by the Bai–Perron procedure
can be interpreted in light of major technical, regulatory, and institutional developments
in the sport. Therefore, competitive balance is closely connected to the regulatory
environment of Formula One, and decision-makers have powerful tools to influence the
level of competitiveness.
    Our analysis highlights the importance of distinguishing between different dimensions of
competitive balance. For example, the trends in the start–start and finish–finish rankings
do not always move identically, reinforcing the complex nature of competitive balance in
racing sports.
    In the proposed methodology, the choice of weights remains an important issue to
explore. Future research could estimate position weights empirically, for example, from
fan surveys, official point-scoring systems, or television viewing data. Such an approach
would help determine the relative importance of changes in the top and bottom positions.
    Finally, the framework developed here can be extended beyond Formula One. Other
racing competitions, such as IndyCar, MotoGP, NASCAR, cycling stage races, or endurance
racing, also generate full rankings and involve position-dependent fan interest. Weighted
distances of rankings provide a flexible tool for comparing competitive balance in all these
sports. Applying them to sports where rankings play a central role may contribute to a
more nuanced understanding of outcome uncertainty.


AI use
We used Microsoft Copilot to improve the linguistic quality of the manuscript and to get
ideas for the illustrative examples. The authors reviewed and edited the content as needed
and take full responsibility.



                                             13

Acknowledgements
The research was supported by the National Research, Development and Innovation Office
under Grants Advanced 152220, FK 145838 and PD 153835, and the János Bolyai Research
Scholarship of the Hungarian Academy of Sciences.


References
Ausloos, M. (2024). Hierarchy selection: New team ranking indicators for cyclist multi-stage
  races. European Journal of Operational Research, 314(2):807–816.

Baecker, N., Ansari, P., and Schreyer, D. (2024). Formula 1 Grands Prix demand across
  different distribution channels. Managing Sport and Leisure, 29(6):869–882.

Bai, J. and Perron, P. (1998). Estimating and testing linear models with multiple structural
  changes. Econometrica, 66(1):47–78.

Bai, J. and Perron, P. (2003). Computation and analysis of multiple structural change
  models. Journal of Applied Econometrics, 18(1):1–22.

Budzinski, O. and Feddersen, A. (2020). Measuring competitive balance in Formula
 One racing. In Rodríguez, P., Kesenne, S., and Humphreys, B. R., editors, Outcome
 Uncertainty in Sporting Events. Edward Elgar Publishing, Cheltenham, United Kingdom.

Can, B. (2014). Weighted distances between preferences. Journal of Mathematical
 Economics, 51:109–115.

Csató, L. (2017). On the ranking of a Swiss system chess team tournament. Annals of
 Operations Research, 254(1-2):17–36.

Csató, L. (2023). A comparative study of scoring systems by simulations. Journal of
  Sports Economics, 24(4):526–545.

Csató, L. and Petróczy, D. G. (2025). Competitive balance in the UEFA Champions
  League group stage: Novel measures show no evidence of decline. Annals of Operations
  Research, 352(1-2):105–120.

Fahy, R., Butler, D., and Butler, R. (2026). Broadcasting demand for Formula One:
  Viewer preferences for outcome uncertainty in the United States. Managing Sport and
  Leisure, 31(1):181–192.

Garcia-del Barrio, P. and Reade, J. J. (2022). Does certainty on the winner diminish
 the interest in sport competitions? The case of Formula One. Empirical Economics,
 63(2):1059–1079.

Gasparetto, T., Orlova, M., and Vernikovskiy, A. (2024). Same, same but different:
 analyzing uncertainty of outcome in Formula One races. Managing Sport and Leisure,
 29(4):651–665.

Groot, L. (2008). Economics, Uncertainty and European Football: Trends in Competitive
 Balance. New Horizons in the Economics of Sport. Edward Elgar Publishing, Cheltenham,
  United Kigndom.

                                            14

Haigh, J. (2009). Uses and limitations of mathematics in sport. IMA Journal of Manage-
 ment Mathematics, 20(2):97–108.

Judde, C., Booth, R., and Brooks, R. (2013). Second place is first of the losers: An analysis
  of competitive balance in Formula One. Journal of Sports Economics, 14(4):411–439.

Kemeny, J. G. (1959). Mathematics without numbers. Daedalus, 88(4):577–591.

Kemeny, J. G. and Snell, L. J. (1962). Preference ranking: an axiomatic approach. In
 Mathematical Models in the Social Sciences, pages 9–23. Ginn, New York.

Krauskopf, T., Langen, M., and Bünger, B. (2010). The search for optimal competitive
  balance in Formula One. CAWM Discussion Paper 38, Westfälische Wilhelms-Universität
  Münster, Centrum für Angewandte Wirtschaftsforschung (CAWM).

Lee, J. M., Prince, C. S., and Zeager, L. A. (2026). Lap-time dispersion as an aspect of
  within-race competitive balance in Formula one. Applied Economics, in press. DOI:
  10.1080/00036846.2026.2683698.

Lee, Y. H. and Fort, R. (2005). Structural change in MLB competitive balance: The
  depression, team location, and integration. Economic Inquiry, 43(1):158–169.

Lee, Y. H. and Fort, R. (2012). Competitive balance: Time series lessons from the English
  Premier League. Scottish Journal of Political Economy, 59(3):266–282.

Manasis, V. and Ntzoufras, I. (2014). Between-seasons competitive balance in European
 football: review of existing and development of specially designed indices. Journal of
 Quantitative Analysis in Sports, 10(2):139–152.

Mastromarco, C. and Runkel, M. (2009). Rule changes and competitive balance in Formula
 One motor racing. Applied Economics, 41(23):3003–3014.

Mills, B. M. and Salaga, S. (2015). Historical time series perspectives on competitive
 balance in NCAA Division I basketball. Journal of Sports Economics, 16(6):614–646.

Pedroche, F. (2024). Competitiveness of Formula 1 championship from 2012 to
  2022 as measured by Kendall corrected evolutive coefficient. Manuscript. DOI:
  10.48550/arXiv.2501.00126.

Peeters, R. and Wesselbaum, D. (2023). Competitiveness in Formula One. Sports
  Economics Review, 2:100007.

Schreyer, D. and Torgler, B. (2018). On the role of race outcome uncertainty in the TV
  demand for Formula 1 Grands Prix. Journal of Sports Economics, 19(2):211–229.

Szymanski, S. (2003). The economic design of sporting contests. Journal of Economic
  Literature, 41(4):1137–1187.

Zeileis, A., Leisch, F., Hornik, K., and Kleiber, C. (2002). strucchange: An R package for
  testing for structural change in linear regression models. Journal of Statistical Software,
  7(3-4):1–38.




                                             15

Appendix

    Table A.1: The number of drivers and races in Formula One seasons

    Season      Drivers     Races        Season   Drivers    Races
    1950          81          7          1988       36        16
    1951          84          8          1989       47        16
    1952         105          8          1990       40        16
    1953         108          9          1991       41        16
    1954          97          9          1992       37        16
    1955          84          7          1993       35        16
    1956          85          8          1994       46        16
    1957          76          8          1995       35        17
    1958          87         11          1996       24        16
    1959          88          9          1997       28        17
    1960          91         10          1998       23        16
    1961          62          8          1999       24        16
    1962          61          9          2000       23        17
    1963          62         10          2001       26        17
    1964          41         10          2002       23        17
    1965          54         10          2003       24        16
    1966          33          9          2004       25        18
    1967          45         11          2005       27        19
    1968          43         12          2006       27        18
    1969          31         11          2007       26        17
    1970          43         13          2008       22        18
    1971          50         11          2009       25        17
    1972          42         12          2010       27        19
    1973          43         15          2011       28        19
    1974          62         15          2012       25        20
    1975          52         14          2013       23        19
    1976          54         16          2014       24        19
    1977          61         17          2015       22        19
    1978          46         16          2016       24        21
    1979          36         15          2017       25        20
    1980          41         14          2018       20        21
    1981          39         15          2019       20        21
    1982          40         16          2020       23        17
    1983          35         15          2021       21        22
    1984          35         16          2022       22        22
    1985          36         16          2023       22        22
    1986          32         16          2024       24        24
    1987          32         16




                                    16


