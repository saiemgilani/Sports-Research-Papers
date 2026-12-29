<!-- source: library/preprints/arXiv/2026/2026 - Teamfights as a Lens for Exploring Cross-Cultural Differences in League of Legends An Exploratory Analysis - Grigoryan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.45172 -->
<!-- authors: Grigor Grigoryan, Cesar O. Diaz, Albert Sanchez-Niubo, Jordi Sanchez-Riera -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Teamfights as a Lens for Exploring Cross-Cultural Differences in League of Legends: An Exploratory Analysis

                                          Teamfights as a Lens for Exploring Cross-Cultural Differences
                                                in League of Legends: An Exploratory Analysis
                                         Grigor Grigoryan1 , Cesar O. Diaz2 , Albert Sanchez-Niubo3 , and Jordi Sanchez-Riera1
                                                      1
                                                     Institut de Robotica i Informatica Industrial (IRI), CSIC-UPC
                                                                             2
                                                                               Omashu S. L.
                                             3
                                               Department of Social Psychology and Quantitative Psychology, University of
                                                                                Barcelona.
arXiv:2612.45172v1 [cs.OH] 28 Dec 2026




                                                                                   December 29, 2026


                                                                                          Abstract
                                              Aims. This study quantifies and compares teamfight engagement behaviour across professional
                                              League of Legends competitive ecosystems, asking whether regional, demographic, and cultural
                                              factors are reflected in observable gameplay.
                                              Methods and Results. An automated video-analysis pipeline that detects teamfights and esti-
                                              mates the evolving game state yielded match-level behavioural metrics for 40 professional matches
                                              from seven ecosystems (2018-2026), examined through six research questions using non-parametric
                                              tests. None reached statistical significance at this sample size. Regional differences in engagement
                                              intensity are unresolved rather than excluded: a small-to-medium effect the sample could not
                                              support (η 2 = 0.06, p = 0.246), with a league ranking that did not reproduce the aggression
                                              stereotypes attributed to these regions. For the East-West contrast the estimate was essentially
                                              zero (0.208 versus 0.209; Hodges-Lehmann difference -0.002, 95% CI -0.071 to 0.063; p = 1.00),
                                              as was the association with roster nationality composition. Team age and roster tenure were un-
                                              related to engagement, and the model’s game-state advantage identified the winner in 62.5% of
                                              matches, above chance but not significantly so (p = 0.077). The clearest structure was a mono-
                                              tonic rise in engagement intensity with ecosystem maturity (emerging 0.179 < established 0.244
                                              < international 0.304, p = 0.059).
                                              Conclusions. We identify several descriptive trends in professional playstyles across esports
                                              ecosystems, although these differences are not statistically separable at the current sample size.
                                              These findings provide an exploratory mapping of regional and ecosystem-level behavioral patterns
                                              and suggest trends that should be further investigated and validated using larger datasets.

                                         Highlights
                                            • An automated pipeline detects teamfights and estimates game state directly from match broad-
                                              casts.

                                            • Engagement intensity rises with ecosystem maturity (emerging < established < international).
                                            • No statistical East–West cultural divide in teamfight behaviour is observed.
                                            • Team demographics (age, roster tenure, nationality homogeneity) show no link to engagement.

                                            • Initial exploratory results with a 40-match sample.
                                         Keywords: esports; League of Legends; teamfights; regional playstyles; cross-cultural analysis; com-
                                         puter vision




                                                                                               1

1    Introduction
League of Legends has evolved from a popular online game into a global competitive ecosystem involving
professional players, coaches, analysts, international leagues, and millions of spectators. Its competitive
scene brings together players from different countries, regions, and cultural backgrounds, all operating
within the same game rules while potentially approaching competition, cooperation, risk, and strategic
decision-making in different ways. This combination of global participation and highly structured
competition has made League of Legends an increasingly attractive environment for interdisciplinary
research in computer science, data analytics, psychology, sports science, economics, and organisational
studies [1, 2, 3].
    Over the last decade, research has examined many correlates of competitive success—from me-
chanical skill, coordination, and risk-taking to fine-grained in-game statistics such as kills, gold, and
objective control—substantially advancing our understanding of individual and team performance.
    However, most existing analyses describe performance through either individual statistics or ag-
gregated match-level indicators. While these measures are informative, they do not fully capture the
collective moments in which strategic decisions, mechanical execution, spatial positioning, and team
coordination converge. In League of Legends, these elements become especially visible during team-
fights: short but highly consequential engagements in which several players from both teams interact
simultaneously.
    Teamfights are among the most decisive and complex events in a match. A single engagement can
determine control of an important objective, reverse an existing advantage, alter the momentum of
the game, or create a direct path to victory. Unlike isolated kills or individual performance statistics,
teamfights reflect collective behaviour. They reveal whether a team prefers to initiate engagements or
avoid them, whether players remain grouped or dispersed, how frequently teams commit to high-risk
situations, and how effectively they coordinate under pressure.
    Despite their strategic importance, teamfights have received comparatively limited attention as
a primary unit of analysis. Existing research has extensively investigated who wins, which player
performs better, and which statistical factors are associated with success. Yet considerably less is
known about how often teams choose to engage in teamfights and whether these engagement patterns
vary across competitive environments. In particular, it remains unclear whether teams and players from
different leagues, nationalities, or regions exhibit systematically different levels of teamfight activity.
    This question is especially relevant because professional League of Legends is organised into geo-
graphically and culturally distinct competitive ecosystems. Teams from Europe, China, Korea, Japan,
Brazil, and other regions compete under the same formal rules, but they develop within different coach-
ing traditions, competitive structures, communication styles, and strategic cultures. These differences
may influence how teams interpret risk, coordinate collective actions, and decide when to engage or
disengage. Nevertheless, such potential variation is rarely examined through the direct analysis of
teamfight behaviour.
    In this work, we address this gap by studying teamfights across professional League of Legends
matches from different competitive leagues and regional contexts. We define a teamfight as an engage-
ment involving at least three actively participating champions from each team. The methodology used
for teamfight detection is described in Subsection 3.1.
    We then examine whether teamfight frequency and engagement behaviour differ by competitive
league, player nationality, and place of residence, treating teamfights as indicators of broader strategic
tendencies such as aggression, risk acceptance, and collective coordination.
    By shifting the focus from player-centred statistics to coordinated team engagements, this study
offers a complementary perspective on how strategic styles vary across professional environments—
of use to coaches and analysts—and on how cultural and regional differences surface in collective
decision-making within a shared virtual environment.
    Research Motivation
    Regional ecosystems such as Korea (LCK), China (LPL), Europe (LEC), Brazil (CBLOL), Japan
(LJL), and international tournaments (e.g., Worlds, EMEA Masters) have historically developed dis-
tinct strategic identities, often described qualitatively (e.g., “LPL aggression” versus “LCK control”);
yet few studies quantitatively compare regional playstyles using behavioural match data.
    One important dimension of professional gameplay is engagement intensity, defined in this study
as the frequency of teamfights relative to overall match duration. Teamfights represent moments of
direct conflict between teams and are often decisive in determining competitive outcomes. Regions


                                                    2

characterized by aggressive gameplay may exhibit higher engagement intensity, while slower and more
macro-oriented regions may demonstrate more selective engagement patterns.
   Research Questions
   Given a data sample of 40 professional matches across seven leagues, we perform an exploratory
study framed around research questions rather than confirmatory hypotheses. Each question is an-
swered descriptively and with effect sizes, and directional expectations from prior literature are noted
where relevant.

    • RQ1: Does engagement intensity differ across competitive regions (LCK, LPL, LEC, LJL,
      CBLOL, EMEA Masters, and Worlds)? Regions traditionally associated with aggressive game-
      play (e.g., LPL, certain Western teams at Worlds) might be expected to show higher engagement
      intensity, and macro-oriented regions lower.
    • RQ2: Are longer matches associated with lower engagement intensity, and does this relationship
      differ across regions?

    • RQ3: Are teams with younger, less experienced rosters associated with higher engagement
      intensity, and do older, more experienced teams show more controlled play?
    • RQ4: Do some regions show more consistent gameplay styles than others—for example, lower
      variability in LCK and greater variability in emerging regions such as LJL and CBLOL?

    • RQ5: Can gameplay behaviour help predict match outcomes—does a greater model-estimated
      game-state advantage increase the probability of winning?
    • RQ6: Is engagement intensity associated with cultural bloc (East vs. West) or with roster
      nationality composition (homogeneity)?


2     Related Work
Esports has emerged as an important research domain spanning computer science, sports analytics,
psychology, and behavioural science. Unlike traditional sports, esports provides highly granular dig-
ital records of player actions, enabling researchers to investigate individual performance, teamwork,
strategic decision-making, and competitive dynamics using large-scale datasets [1, 2, 3]. This has led
to a growing literature on the structure and organisation of esports ecosystems [4], audience behaviour
and spectating experiences [5], and competitive performance.
    Within League of Legends (LoL), previous studies have primarily focused on player performance
evaluation, behavioural prediction, communication patterns, and match outcome prediction. Machine
learning techniques have frequently been employed to estimate win probabilities, evaluate player skill,
and identify gameplay features associated with successful performance [6, 7, 8, 9]. These studies
demonstrate the usefulness of behavioural gameplay data for understanding competitive performance,
but they generally emphasise in-game statistics rather than broader demographic or regional charac-
teristics.
    A growing body of research has also examined cultural influences within esports and competitive
gaming. Cultural values have long been associated with differences in sporting success and competi-
tive behaviour across nations [10]. Similar questions have recently been explored within esports, where
cultural background has been shown to influence player behaviour, communication, and support for
international competitions such as the Olympic Games [11, 12]. Studies have further suggested that
national culture contributes to differences in online behaviour, including toxic communication patterns
observed in multiplayer games [13, 14]. Although these studies indicate that culture plays an impor-
tant role in competitive gaming, relatively little work has quantitatively examined whether regional
gameplay styles differ in professional League of Legends competition.
    Team-composition variables have also received attention: cultural and skill diversity can influence
performance in multinational rosters [15, 16], while gender-related barriers [17, 18] and communication
patterns [19, 20] further shape individual behaviour and team coordination.
    Outside the esports literature, organisational and sports management research has consistently
demonstrated that cultural diversity influences communication, coordination, creativity, and overall
team performance [21, 22]. These findings provide theoretical support for examining demographic


                                                   3

characteristics such as nationality composition and professional experience within competitive esports
teams, and for linking them to broader cultural frameworks (e.g., individualism–collectivism) frequently
applied in cross-cultural sport studies [12, 23].
    Despite the growing literature on esports analytics, relatively few studies integrate demographic
characteristics, regional differences, behavioural gameplay metrics, and competitive outcomes within
a single analytical framework. Existing research typically focuses on either gameplay analytics or
cultural factors independently, leaving an important gap in understanding how team composition and
regional ecosystems jointly influence professional playstyles.


3     Method
3.1    Teamfight Detection and Prediction
Detection. The proposed teamfight detection pipeline formalizes video temporal segmentation and
semantic classification through the following formulation:
                                                         t(q)
                                            S (q) = {It } e (q)
                                                         t=ts

The input gameplay video V is partitioned into non-overlapping temporal segments S (q) of fixed dura-
tion s = 5 seconds. To preserve local spatiotemporal dynamics while minimizing computational over-
head, each segment is uniformly subsampled at 1 Hz, yielding a sequence of 5 representative frames.
A fine-tuned YOLO object detector [24] maps each frame It ∈ S (q) to a set of localized champion
bounding boxes for both teams.
           (q)        (q)
     Let c̄blue and c̄red denote the frame-averaged count of detected active champions for the blue and red
                  (q)
teams across S , respectively. Grounded in a spatial engagement condition requiring simultaneous
participation from multiple opposing champions, the pipeline predicts a binary teamfight indicator
z (q) ∈ {0, 1} for each interval according to:
                                              {︄
                                                         (q)           (q)
                                                 1, if c̄blue ≥ θp ∧ c̄red ≥ θp
                                      z (q) =
                                                 0, otherwise

where θp ≥ 3 represents the minimum per-team participation threshold within the localized interaction
region.
    Prediction. To complement match-level state tracking, teamfight outcome prediction is performed
using a Long Short-Term Memory (LSTM) network equipped with an attention mechanism to model
the localized, fine-grained dynamics of individual engagements. Operating on frame sequences within
detected teamfight intervals, the model takes as input feature vectors that encode the spatial configura-
tion of champions—including player positions, team centroids, convex hull formation areas (Area(Ht )),
and spatial spread (S t )—alongside team cohesion and active champion counts. By capturing evolving
spatial relationships and short-term momentum shifts across frames, the attention-based LSTM pro-
cesses these spatiotemporal representations to predict one of three fight outcomes: a victory for the
blue team, a victory for the red team, or a tie.

3.2    Dataset Construction
This study investigates regional differences in professional League of Legends gameplay using a match-
level dataset constructed from publicly available esports broadcasts and player demographic informa-
tion. Each observation in the dataset represents a single professional match and combines gameplay-
derived metrics, demographic characteristics, and contextual information describing both competing
teams.
    Professional match videos were collected from publicly available YouTube broadcasts and official
league channels covering Tier 1 and Tier 2 competitions, including the League of Legends Champions
Korea (LCK), League of Legends Pro League (LPL), League of Legends EMEA Championship (LEC),
Campeonato Brasileiro de League of Legends (CBLOL), League of Legends Japan League (LJL),
EMEA Masters, and the League of Legends World Championship. These competitions were selected
to represent a diverse range of competitive regions and gameplay styles.


                                                    4

    Between three and six matches were collected from each regional league (CBLOL 4, LCK 3, LEC
4, LPL 6, LJL 6, EMEA Masters 6), while eleven matches were selected from the World Championship
because of its greater diversity of participating teams and regions.
    For each match, demographic and contextual information was collected from the League of Leg-
ends Esports Wiki [25] and official team profiles. Player-level variables include nationality, age, and
professional experience, which were subsequently aggregated into team-level measures such as average
player age and average years of professional experience. Additional contextual variables include team
identity, represented country, league, and season.
    Teamfight detections and predictions, as described in Subsection 3.1, were subsequently aggregated
to produce match-level behavioural variables, including the total number of detected teamfights, the
number of analysed gameplay segments, model-based predictions of team advantage, and the ground-
truth match outcome.
    The resulting dataset integrates four categories of variables:
   • Contextual variables, including league, season, team identities, and represented countries.
   • Demographic variables, including player nationality, average player age, gender, and average
     professional experience.

   • Gameplay variables, including the number of detected teamfights and total analysed gameplay
     segments.
   • Outcome variables, including model-based advantage predictions and the ground-truth match
     winner.

   Table 1 summarizes all variables included in the final dataset.

           Table 1: Variables included in the professional League of Legends match dataset.
   Variable                       Description
   teamA                          Name of Team A
   teamA country                  Country represented by Team A
   teamB                          Name of Team B
   teamB country                  Country represented by Team B
   Season                         Competition season or year
   League                         Professional league or tournament
   A nat p1–A nat p5              Nationality of each player on Team A
   Gender A                       Gender of Team A roster
   A avg age                      Average age of Team A players
   A avg exp                      Average years Team A players have been in the current roster
   B nat p1–B nat p5              Nationality of each player on Team B
   Gender B                       Gender of Team B roster
   B avg age                      Average age of Team B players
   B avg exp                      Average years Team B players have been in the current roster
   teamfights                     Total number of teamfights detected by the behavioural model
   total segments                 Total number of analysed 5-second gameplay segments
   teamA win                      Number of segments in which the model predicted Team A to be
                                  winning
   teamB win                      Number of segments in which the model predicted Team B to be
                                  winning
   Won the game                   Ground-truth winner of the match


3.3    Statistical Analysis Details
The automated analysis pipeline (teamfight detection and prediction), the initial data processing, and
the descriptive statistics (Table 2) were produced in Python (version 3.5) using pandas, SciPy, and
statsmodels. The inferential statistical analyses reported in this study were carried out in R (version
4.6.0) with the tidyverse, rstatix, and broom packages, which fully reproduce the reported values.


                                                  5

Descriptive statistics were first computed for all continuous variables to summarize the characteristics
of the dataset across competitive regions. For each gameplay variable, the mean, standard deviation
(SD), median, and range were calculated to provide an overview of the central tendency and variability
within each region.
    To evaluate regional differences in gameplay behaviour, inferential analyses were performed using
non-parametric methods, appropriate given the small, unequal group sizes and the non-normal, count-
based distributions of the gameplay variables. The Kruskal–Wallis H test was used as the primary
test for comparing gameplay variables across the competitive regions [26].
    The Kruskal–Wallis test was applied to compare gameplay variables, including the number of
detected teamfights and gameplay segments, across the competitive regions. The null hypothesis for
each analysis stated that the distributions of the gameplay variable were identical across all regions,
while the alternative hypothesis stated that at least one region differed significantly.
    Whenever the Kruskal–Wallis test indicated a statistically significant difference (p < 0.05), post-
hoc pairwise comparisons were performed using Dunn’s test with Bonferroni correction to determine
which specific regional pairs differed significantly while controlling the family-wise error rate [27, 28].
This approach reduces the likelihood of Type I errors that arise from conducting multiple pairwise
comparisons.
    To quantify the magnitude of statistically significant regional differences, the effect size for each
                                                              2
Kruskal–Wallis test was calculated using eta-squared (ηH        ), which provides an estimate of the pro-
portion of variability attributable to regional differences. Effect sizes were interpreted according to
conventional guidelines, where values of approximately 0.01, 0.06, and 0.14 represent small, medium,
and large effects, respectively [29].
    Relationships between continuous demographic variables, including average player age and average
professional experience, and gameplay characteristics were assessed using Spearman’s rank correlation
coefficient (ρ). Spearman’s correlation was selected because it measures monotonic relationships with-
out assuming linearity or normally distributed variables, making it appropriate for the characteristics
of the present dataset [30].
    For all statistical analyses, statistical significance was determined using a significance level of α =
0.05. Where appropriate, exact test statistics, degrees of freedom, adjusted p-values, and effect sizes
are reported to facilitate interpretation and reproducibility of the findings.


4     Results
The results are presented according to the research questions introduced in Section 1. First, descriptive
statistics provide an overview of the dataset and regional characteristics. This is followed by inferen-
tial analyses addressing regional differences in engagement intensity (RQ1), the relationship between
match duration and engagement behaviour (RQ2), the influence of demographic variables (RQ3), the
consistency of regional playstyles (RQ4), the ability of gameplay behaviour to predict match outcomes
(RQ5), and cultural blocs and roster nationality (RQ6). An exploratory analysis of ecosystem maturity
closes the section.

4.1    Game Information Statistics
Before addressing the research questions, descriptive statistics were computed to characterise the games
in the dataset. For each match, we derived:

    • the total number of detected teamfights;
    • the total number of 5-second gameplay segments (a proxy for match duration);
    • engagement intensity, defined as the ratio of teamfights to segments;

    • the number of segments in which Team A or Team B was predicted to be in a winning position;
    • the final match outcome;
    • additional covariates capturing team composition, including average player age and average com-
      petitive experience.


                                                    6

   Table 2 reports the descriptive statistics for the main variables in the dataset, including means,
standard deviations, and distributional properties (minimum, quartiles, and maximum values). These
summaries provide an overview of both match-level dynamics and structural characteristics of teams
across the sample.

                  Table 2: Descriptive statistics of key match and team variables.
       Variable                 Mean       Std       Min     25% Median        75%      Max
       Season                 2024.18     2.26 2018.0 2024.5        2025.0 2025.0     2026.0
       A avg age                23.17     1.55       19.0    22.4      23.1    24.2     26.4
       A avg exp (years)          1.58    0.86       0.29    0.95      1.43     2.1      4.7
       B avg age                23.44     1.44       21.0    22.2      23.0    24.5     26.6
       B avg exp (years)          1.37    1.09       0.23    0.66      1.09    1.57      4.7
       teamfights               84.05 39.77          22.0    60.0      74.5 100.75     211.0
       total segments          362.35 64.63        263.0 315.75       351.0   394.0    552.0
       teamA win segments       106.6 34.16          52.0   78.75     101.0   130.5    180.0
       teamB win segments      104.32 28.74          57.0   86.75      98.5 117.25     204.0

   The descriptive statistics provide a baseline view of how often teams engage in fights, how long
games tend to last, and how these patterns vary across regions. The subsequent inferential analyses
build on these statistics to address RQ1–RQ6 using the methods described in Section 3.




Figure 1: Geographical distribution of dataset samples across countries. Darker regions indicate a
larger number of professional match samples included in the dataset.


4.2    Descriptive Statistics
The final dataset consisted of 40 professional League of Legends matches collected from seven compet-
itive ecosystems: CBLOL (Brazil, n = 4), LCK (Korea, n = 3), LEC (Europe, n = 4), LPL (China,
n = 6), LJL (Japan, n = 6), EMEA Masters (n = 6), and the World Championship (n = 11). The
matches span multiple competitive seasons between 2018 and 2026 and include both regional leagues
and international tournaments.
    Figure 1 illustrates the geographical distribution of the collected matches. The dataset covers
professional competitions from Asia, Europe, and South America, together with international tourna-
ments that include teams from multiple competitive regions. This geographical diversity provides an
appropriate basis for investigating regional differences in professional gameplay behaviour.
    Table 3 summarizes the descriptive statistics—including sample size, mean, standard deviation,
median, minimum, and maximum values—for both the total number of detected teamfights and overall
gameplay segments across competitive regions. While the teamfight frequency provides an overview


                                                 7

of regional gameplay aggression, the total segment count serves as a proxy for overall match duration
(with each segment representing five seconds of gameplay), establishing key contextual metrics prior
to addressing the research questions.

          Table 3: Descriptive statistics of gameplay variables across competitive regions.
                                  Detected teamfights               Gameplay segments
        League           n Mean SD Median Range Mean SD Median Range
        CBLOL            4 86.5 7.9           88.0    76–94 409.5 29.2 396.5 392–453
        LCK              3 91.0 21.0          96.0   68–109 345.7 68.4 315.0 298–424
        LEC              4 103.2 36.7 109.5 55–139 381.2 66.8 370.0 323–462
        LPL              6 93.3 41.1          89.5   34–141 421.3 94.3 420.0 300–552
        LJL              6 57.2 34.1          55.0   22–113 345.2 44.3 349.5 276–397
        EMEA Masters 6 57.8 18.8              54.5   39–84 343.2 28.6 345.0 302–372
        Worlds          11 98.2 52.7          72.0   52–211 330.5 56.7 316.0 263–469

   To compare gameplay structure across regions, Figure 2 decomposes the average match into time
spent in teamfights and time spent outside them (in minutes).




Figure 2: Comparative gameplay metrics by competitive region, including average match duration
(minutes), average time spent outside teamfights (minutes), and average time spent in teamfights
(minutes).

    Overall, the combined descriptive results indicate clear regional variation in gameplay structure and
engagement patterns. However, these differences remain descriptive and require inferential statistical
testing before drawing formal conclusions.

4.3    RQ1 — Regional Differences in Engagement Intensity
RQ1 asked whether engagement intensity differs across professional competitive regions. Engagement
intensity was operationalized as the ratio between detected teamfights and total gameplay segments,
thereby controlling for differences in overall match duration.
    A Kruskal–Wallis H test (non-parametric, consistent with the Method section) found no significant
                                                                          2
effect of region on engagement intensity, H(6) = 7.89, p = 0.246, ηH          = 0.057 (small-to-medium).
Because the omnibus test was non-significant, no post-hoc pairwise comparisons were performed.
    Overall, the leagues rank in an intuitive descriptive order, but the differences are not statistically
resolvable at this sample size (n = 40): the answer to RQ1 is not resolvable here, and the ordering
should be reported as exploratory.




                                                    8

4.4    RQ2 — Match Duration and Engagement Behaviour
RQ2 asked whether longer matches are associated with lower engagement intensity. The underlying
assumption was that extended games involve slower pacing, increased macro-oriented play, and fewer
direct engagements relative to total game duration.
    The descriptive findings, however, produced mixed evidence. As Figure 2 shows, Chinese (LPL)
competitions had among the longest matches, yet these longer games did not correspond to lower en-
gagement intensity; many long-duration LPL matches maintained moderate or high levels of sustained
aggression throughout the game.
    For example, LPL matches were the longest in the sample (mean 421 segments, about 35 minutes)
yet showed only intermediate engagement intensity (0.213), whereas Worlds matches were the shortest
(mean 330 segments, about 28 minutes) and the most engagement-intensive (0.304).
    These observations suggest that longer games do not inherently reduce engagement behaviour.
Instead, extended matches may create additional opportunities for repeated skirmishes, objective con-
tests, and late-game teamfights. Professional matches with strong competitive balance may naturally
generate prolonged gameplay alongside continued engagement frequency.
    The relationship between match duration and aggression therefore appears more complex than
initially expected. Rather than being negatively correlated, duration and engagement may interact
differently depending on regional strategic identity. Some regions appear to maintain high aggression
regardless of match length, whereas others adopt more selective engagement strategies even during
shorter matches.
    The global Spearman correlation between duration and engagement intensity was weak and non-
significant (ρ = −0.12, p = 0.449), and within-league coefficients flipped sign (LPL ρ = +0.60, Worlds
ρ = −0.33). The answer to RQ2 is negative: duration and engagement are essentially independent.

4.5    RQ3 — Demographics and Playstyle
RQ3 asked whether demographic characteristics are associated with gameplay behaviour. Specifi-
cally, younger and less experienced rosters were expected to exhibit higher engagement intensity and
more aggressive playstyles, whereas older and more experienced teams were expected to display more
controlled gameplay.
    The dataset included player age and estimated professional experience for all participants, enabling
descriptive comparisons across regions. Emerging and academy-level competitions generally contained
younger rosters with lower average professional experience. For example, several LJL and EMEA
Masters teams featured players with less than one year of competitive experience on average. In
contrast, established LCK and Worlds rosters often included players with longer roster tenure (this
field measures years on the current roster, not career length; its maximum in the data is 4.7 years).
    Despite these demographic differences, no direct statistically significant relationship was identified
between average team age or experience and engagement intensity (team-level Spearman: age ρ =
−0.11, roster tenure ρ = −0.04, homogeneity ρ = +0.06; all p > 0.3).
    Overall, RQ3 is answered in the negative: neither team age, roster tenure, nor nationality homo-
geneity shows a measurable association with engagement intensity.

4.6    RQ4 — Consistency of Playstyles Across Regions
RQ4 asked whether some regions exhibit more consistent gameplay identities than others. Specifically,
it was expected that established major regions such as LCK would demonstrate lower variability
in engagement behaviour, while emerging regions such as LJL and CBLOL would display greater
inconsistency.
   A Fligner–Killeen test of homogeneity of variances across leagues was not significant (χ2 (6) = 7.34,
p = 0.29), so the findings do not support this hypothesis.
   Overall, there is no statistical evidence that playstyle consistency differs across ecosystems;
the descriptive CV pattern only partially matches the expectation in RQ4 (LJL most variable, but
CBLOL—not LCK—most consistent).




                                                    9

Figure 3: Average teamfight ratio across different League of Legends professional leagues and interna-
tional tournaments. The figure compares the proportion of teamfights observed in each competition,
highlighting differences in gameplay tendencies.
4.7    RQ5 — Predicting Match Outcome from Behaviour
RQ5 asked whether gameplay behaviour can help predict match outcomes. In particular, it was
expected that higher engagement intensity and stronger teamfight performance would be associated
with increased probability of victory.
   Because teamfights is a single match-level count shared by both teams, a per-team “teamfight ad-
vantage” does not exist; the valid predictor is the model’s game-state advantage adv diff = teamA win −
teamB win. Using it, the favoured team won 25 of 40 matches (62.5%), above chance but only
marginally (one-sided binomial p = 0.077).
   To model this relationship more formally, a logistic regression was fitted with the model-estimated
game-state advantage as the predictor of match outcome:
                                                         1
                                   P (win) =                                                        (1)
                                               1 + e−(β0 +β1 adv dif f )
    where the predictor is the game-state advantage adv diff, not a per-team teamfight difference. The
coefficient had the expected positive sign but was not significant (odds ratio = 1.012 per segment,
95% CI [0.998, 1.029], p = 0.112; McFadden R2 = 0.048; in-sample AUC = 0.667).
    Overall, the model’s advantage predicts the winner above chance but only weakly, at trend
level (62.5%, AUC 0.667); the answer to RQ5 is directional only and indicates a trend that should be
further evaluated with more samples.

4.8    RQ6 — Cultural Blocs and Roster Nationality
RQ6 asked whether engagement intensity is associated with broader cultural blocs or with roster
nationality composition. Grouping the leagues into an Eastern bloc (LCK, LPL, LJL), a Western
bloc (LEC, CBLOL, EMEA Masters) and an international category (Worlds), a Kruskal–Wallis test
found no difference in engagement intensity across blocs (H(2) = 1.74, p = 0.420). The East and
West blocs had almost identical mean engagement intensity (0.208 versus 0.209; Hodges–Lehmann
difference −0.002, 95% CI [−0.071, 0.063]); the corresponding pairwise contrast, reported here descrip-
tively because the omnibus test was not significant, was null (Dunn p = 1.00). Roster nationality
homogeneity—the share of a team’s five players sharing the most common nationality—was likewise
unrelated to engagement (team-level Spearman ρ = +0.06, p = 0.584), although it tracked region as
expected (fully homogeneous LCK rosters versus multinational LEC and EMEA rosters). The an-
swer to RQ6 is therefore negative: no East–West cultural signal or nationality-composition effect is
detectable in these data.




                                                  10

4.9    Exploratory Analysis: Ecosystem Maturity
Because none of the pre-specified questions produced a significant regional effect, we additionally
examined a theory-driven grouping into three ecosystem-maturity tiers: emerging (LJL, CBLOL,
EMEA Masters), established (LCK, LPL, LEC) and international (Worlds). Engagement intensity
increased monotonically across the tiers (Figure 4; emerging 0.179 < established 0.244 < international
0.304), a difference that reached trend-level significance (Kruskal–Wallis p = 0.059); raw teamfight
counts showed the same ordering (p = 0.071). This maturity gradient is the clearest structure in the
data and is advanced as an exploratory finding rather than a confirmed effect.




Figure 4: Engagement intensity by ecosystem-maturity tier. Boxes show the median and interquartile
range, grey points individual matches, and white diamonds the tier mean. Mean engagement intensity
rises across tiers (emerging 0.179, established 0.244, international 0.304; Kruskal–Wallis p = 0.059,
n = 40).



5     Discussion
5.1    Principal findings
While non-parametric testing across the 40-match sample showed that regional variances did not
cross standard statistical significance thresholds, the empirical trends revealed intuitive alignments in
engagement intensity across leagues. Furthermore, behavioural features demonstrated a modest ability
to predict match winners, achieving performance slightly above chance level. Consequently, this work
serves as a foundational, exploratory blueprint of professional playstyles, offering an initial framework
for understanding regional tactical nuances and guiding future confirmatory research.

5.2    Established versus emerging ecosystems
The clearest structure emerged when the seven leagues were collapsed into three ecosystem-maturity
tiers, where mean engagement intensity rose monotonically from emerging to established to interna-
tional play (Figure 4; trend level, p ≈ 0.06). This is consistent with the idea that more mature,
higher-stakes competition converges on a more engagement-heavy style. The gradient concerns the
average level of engagement rather than its variability: within-league consistency did not differ sig-
nificantly across ecosystems (RQ4), and one emerging league (CBLOL) was in fact descriptively the
most consistent of all. A caveat is that the international tier may rank highest because the World
Championship concentrates the strongest teams under high-stakes conditions, rather than through
ecosystem maturity as such—a distinction the present design cannot resolve. We nonetheless advance


                                                   11

the gradient as the study’s central exploratory pattern and the most promising target for confirmatory
work with a larger sample.

5.3    Absence of an East–West divide
Contrary to the individualism–collectivism framing common in cross-cultural sport research [12, 31],
we found no measurable East–West difference in engagement behaviour (Dunn p = 1.00), and roster
nationality homogeneity was likewise unrelated to engagement (RQ6). Whatever cultural variation
exists between, for example, Korean and European professional play is not expressed through teamfight
frequency at this scale. This null result is itself informative and cautions against reading strong cultural
narratives into aggregate gameplay counts.

5.4    Practical implications
For practitioners, the pipeline offers a low-cost way to quantify a team’s or an opponent’s engagement
tendencies directly from broadcast video, without proprietary telemetry. Engagement pacing emerges
as a scouting axis worth tracking, though the trend-level evidence means such use should for now
remain descriptive.

5.5    Limitations
Several limitations constrain interpretation. The sample is small and unequal (n = 40; some leagues
have as few as three matches), which limits statistical power and is the most likely reason the descriptive
orderings do not reach significance. League and competitive season/meta are partially confounded (for
example, all sampled LPL matches are from 2023 and LCK and CBLOL from 2026), so regional
style cannot be separated from the patch of that year. Matches were sampled from publicly available
broadcasts, and the accuracy of the teamfight-detection and game-state models was not formally
validated here. Finally, engagement intensity is a match-level metric shared by both teams, which
limits team-level behavioural inference.

5.6    Future work
The most direct improvement is more data: expanding to roughly 20–30 matches per region would
likely resolve the maturity gradient and enable adequately powered regional and cultural comparisons.
Formal validation of the detection and game-state models against annotated ground truth would
strengthen the pipeline as a measurement instrument, and richer behavioural features such as objective
timing and spatial dispersion could capture strategic dimensions beyond teamfight frequency.


6     Conclusion
This study analysed 40 professional League of Legends matches from seven competitive ecosystems
using an automated video-analysis pipeline that detects teamfights and estimates the evolving game
state. Across six research questions, none produced a statistically supported answer at this sample size:
regional differences in engagement were visible descriptively but not resolvable, no East–West cultural
divide appeared, team demographics were unrelated to playstyle, and behaviour predicted winners only
weakly. The one coherent pattern was a trend-level rise in engagement with ecosystem maturity. The
study’s contributions are therefore an automated, reusable pipeline for behavioural esports analysis
and a first exploratory mapping of regional playstyles, which together motivate a larger, adequately
powered study before firm cultural conclusions are drawn.


References
 [1] J. Hamari and M. Sjöblom, “What is esports and why do people watch it?,” Internet Research,
     vol. 27, no. 2, pp. 211–232, 2017.
 [2] J. G. Reitman, M. J. Anderson-Coto, M. Wu, J. W. Lee, and C. Steinkuehler, “Esports research:
     A literature review,” Games and Culture, vol. 15, no. 1, pp. 32–50, 2020.


                                                    12

 [3] T. M. Scholz, eSports is Business: Management in the World of Competitive Gaming. Cham,
     Switzerland: Palerave Pivot, 2019.
 [4] A. D. Pizzo, B. J. Baker, S. Na, M. Lee, D. Kim, and D. C. Funk, “Esport vs. sport: A comparison
     of spectator motives,” Sport Management Quarterly, vol. 27, no. 2, pp. 108–123, 2018.
 [5] Y.-T. Hua, K.-Y. Liu, H.-C. Huang, et al., “Testing variation in esports spectators’ motivations
     in relation to consumption behaviour,” Sustainability, vol. 15, no. 3, p. 2028, 2023.
 [6] P. Yang, B. E. Harrison, and D. Roberts, “Identifying patterns in combat that are predictive of
     success in moba games,” in International Conference on Foundations of Digital Games, 2014.
 [7] C. Cordova, C. Villaceran, and C. Peña, “Predicting league of legends match outcomes through
     machine learning models using past match player performance,” in IEEE International Conference
     on Computing, pp. 522–527, 12 2024.
 [8] A. Drachen, M. Yancey, J. Maguire, D. Chu, I. Y. Wang, T. Mahlmann, M. Schubert, and
     D. Klabjan, “Skill-based differences in spatio-temporal team behaviour in defence of the ancients
     2 (dota 2),” in 2014 IEEE Games Media Entertainment Conference (GEM), pp. 1–8, IEEE, 2014.

 [9] J. B. S. Junior and C. E. C. Campelo, “League of legends: Real-time result prediction,” arXiv
     preprint arXiv:2309.02449, 2023.
[10] A. Sava, N. Jolde, and S. Olar, “The impact of cultural values on sporting excellence: A study of
     nations worldwide,” International Journal of Academic Research in Business and Social Sciences,
     vol. 14, pp. 770–784, 09 2024.

[11] T. Ribeiro, V. Almeida, A. Calapez, H. Matsuoka, and R. Yamashita, “Esports and olympic games:
     a cross-cultural exploration of the player support behaviour towards the olympics,” International
     Journal of Sports Marketing and Sponsorship, vol. 24, pp. 700–721, 04 2023.
[12] K. Lee and Y. J. Sah, “Cultural differences in digital game experiences: Psychological responses
     to avatar and game environments,” International Journal of Gaming and Computer-Mediated
     Simulations, vol. 14, pp. 1–15, 01 2022.
[13] B. Kordyaka, J. Krath, S. Park, H. Wesseloh, and S. Laato, “Understanding toxicity in multiplayer
     online games: The roles of national culture and demographic variables,” in Proceedings of the 55th
     Hawaii International Conference on System Sciences, pp. 2908–2917, 2022.

[14] Z. Yang, N. Grenon-Godbout, and R. Rabbany, “Game on, hate off: A study of toxicity in online
     multiplayer environments,” ACM Games: Research and Practice, vol. 2, no. 2, 2024.
[15] V. Kotrba and A. Střı́šková, “Cultural and skill diversity: drivers of success in global esports
     teams,” Sport, Business and Management: An International Journal, vol. 15, no. 1/2/3/4, 2025.
[16] S. Lin, Z. Xu, and Z. Xie, “Cultural diversity in semi-virtual teams: A multicultural esports team
     study,” Journal of International Business Studies, vol. 54, pp. 718–730, June 2023.
[17] B. Kordyaka, J. Lauber, and N. C. Krämer, “Gender disparities in esports – an explanatory
     mixed-methods approach,” Computers in Human Behavior, vol. 149, p. 107930, 2023.
[18] D. Tang, B. Peng, and K.-w. R. Sum, “Dispelling stigma and enduring bias: exploring the per-
     ception of esports participation among young women,” Humanities and Social Sciences Commu-
     nications, vol. 12, no. 195, 2025.
[19] S. Şengün, J. M. Santos, J. Salminen, S.-g. Jung, and B. J. Jansen, “Do players communicate
     differently depending on the champion played? exploring the proteus effect in league of legends,”
     Technological Forecasting and Social Change, vol. 177, p. 121556, 2022.

[20] A. Vinot and N. Perez, “Voice communication analysis in esports,” Independent Research / Re-
     searchGate Preprint, 2024.



                                                  13

[21] G. K. Stahl, M. L. Maznevski, A. Voigt, and K. Jonsen, “Unraveling the effects of cultural diversity
     in teams: A meta-analysis of research on multicultural work groups,” Journal of International
     Business Studies, vol. 41, no. 4, pp. 690–709, 2010.
[22] S. T. Bell, “Deep-level composition variables as predictors of team performance: a meta-analysis,”
     Journal of Applied Psychology, vol. 92, no. 3, pp. 595–615, 2007.

[23] S. J. Heine, Cultural Psychology, ch. 37. John Wiley & Sons, Ltd, 2010.
[24] R. Varghese and S. M., “Yolov8: A novel object detection algorithm with enhanced performance
     and robustness,” in ADICS, 2024.
[25] Leaguepedia Contributors, “League of legends esports wiki,” 2026. Accessed: 2026-08-10.

[26] W. H. Kruskal and W. A. Wallis, “Use of ranks in one-criterion variance analysis,” Journal of the
     American Statistical Association, vol. 47, no. 260, pp. 583–621, 1952.
[27] O. J. Dunn, “Multiple comparisons using rank sums,” Technometrics, vol. 6, no. 3, pp. 241–252,
     1964.

[28] C. E. Bonferroni, “Teoria statistica delle classi e calcolo delle probabilità,” Pubblicazioni del R.
     Istituto Superiore di Scienze Economiche e Commerciali di Firenze, vol. 8, pp. 3–62, 1936.
[29] M. Tomczak and E. Tomczak, “The need to report effect size estimates revisited. an overview of
     some recommended measures of effect size,” Trends in Sport Sciences, vol. 1, no. 21, pp. 19–25,
     2014.

[30] C. Spearman, “The proof and measurement of association between two things,” The American
     Journal of Psychology, vol. 15, no. 1, pp. 72–101, 1904.
[31] Y.-H. Lee and D. Wohn, “Are there cultural differences in how we play? examining cultural effects
     on playing social network games,” Computers in Human Behavior, vol. 28, p. 1307–1314, 07 2012.




                                                   14

