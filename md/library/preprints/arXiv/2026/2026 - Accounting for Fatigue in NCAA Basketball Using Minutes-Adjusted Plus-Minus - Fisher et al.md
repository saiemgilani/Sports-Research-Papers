<!-- source: library/preprints/arXiv/2026/2026 - Accounting for Fatigue in NCAA Basketball Using Minutes-Adjusted Plus-Minus - Fisher et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.40069 -->
<!-- authors: Jared D. Fisher, Nathan Sandholtz, Tyler S. Barlow -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-25; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Accounting for Fatigue in NCAA Basketball Using Minutes-Adjusted Plus-Minus

                                                               Accounting for Fatigue in NCAA Basketball
                                                                  Using Minutes-Adjusted Plus-Minus

                                                     Jared D. Fisher ∗                  Nathan Sandholtz                       Tyler S. Barlow
                                                  Brigham Young University             Brigham Young University             Brigham Young University

                                                                                          December 25, 2026
arXiv:2612.40069v1 [stat.AP] 23 Dec 2026




                                                                                                 Abstract
                                                     In basketball, in-game fatigue is widely believed to degrade player performance, yet standard player-
                                                 evaluation models treat each player’s contribution as fixed throughout a game. We address this gap by
                                                 extending Regularized Adjusted Plus-Minus (RAPM) to a varying-coefficient framework in which each
                                                 player’s marginal contribution declines linearly with cumulative playing time. The model has a conve-
                                                 nient collapsing property: it reduces to standard RAPM with one additional covariate, the shift-level
                                                 difference in cumulative minutes between the home and away lineups. To regularize player effects, we
                                                 use a hierarchical prior whose mean is linear in a player’s average minutes per game, with team-specific
                                                 intercepts. We fit the model in a Bayesian hierarchical framework using play-by-play data from NCAA
                                                 Division I men’s basketball games between Power Four conference teams from 2021–2025. We find a
                                                 credible fatigue effect, with a player estimated to contribute 1.05 fewer points per 100 possessions after
                                                 30 minutes of play than when fully rested. We also demonstrate a downstream playing-time optimization
                                                 that translates the fitted model into actionable minute-allocation recommendations. The optimal allo-
                                                 cations give the best players more minutes than coaches currently do, even after accounting for in-game
                                                 fatigue.

                                           Keywords: varying-coefficient model, Bayesian hierarchical model, playing-time optimization, player evalu-
                                           ation, regularized adjusted plus-minus.


                                           1     Introduction
                                           Fatigue is a universally accepted phenomenon in sports. Coaches, analysts, fans, and (sometimes) even
                                           players recognize that performance diminishes as exertion accumulates. In basketball, the concept of a
                                           player being a “spark off the bench”, i.e. a fresh substitute who brings energy to a tired team, is predicated
                                           on the idea that performance degrades with playing time. Coaches manage minutes and stagger lineup
                                           rotations with this degradation implicitly in mind. Yet, despite the central role fatigue plays in substitution
                                           and playing-time decisions, the relationship between accumulated playing time and in-game player value has
                                           received little formal statistical attention.
                                           A related idea that has received attention in basketball analytics is the relationship between a player’s
                                           offensive workload and efficiency, commonly referred to as the skill curve or usage curve (Oliver, 2004;
                                           Goldman and Rao, 2011, 2017). Usage curves describe how shooting efficiency tends to decline as a player
                                           assumes a larger share of the offense, typically measured through shot attempts, free throws, and turnovers.
                                           Implicit in this framework is the notion that increased workload can degrade performance. However, usage
                                           curves are generally limited to offensive efficiency and do not account for a player’s overall contribution on
                                           the court.
                                              ∗ Contact corresponding author at fisher@stat.byu.edu. We would like to thank Candace Berrett and Nathan Chantry for

                                           helpful discussions.


                                                                                                     1

Adjusted plus-minus (APM) models provide a natural framework for studying this broader question. Rather
than aggregating individual box-score statistics as many advanced metrics do, APM seeks to estimate a
player’s total impact on team performance (as measured by score differential) while accounting for the
teammates and opponents sharing the court. As a result, APM is a holistic metric that captures contributions
beyond scoring, including defense, rebounding, playmaking, and other aspects of winning that are difficult to
measure directly. Traditional APM models assume that a player’s contribution remains constant throughout
a game. However, if player effectiveness changes with accumulated playing time, this assumption confounds
two distinct quantities: underlying player ability and fatigue-induced performance degradation. In other
words, players who accumulate large workloads may appear less valuable not because they are less talented,
but because they spend more time competing in a fatigued state. In this paper, we relax the constant-
contribution assumption and propose a framework to account for fatigue in adjusted plus-minus models.
We propose a Bayesian varying-coefficient extension of adjusted plus-minus that allows player contributions
to vary as a function of accumulated playing time. We call this method “minutes-adjusted plus-minus”, or
MAPM, and it differs from traditional APM models in two key ways. First, it uses a minutes-informed prior
instead of traditional ridge regression on the player-specific coefficient parameters, which allows the regu-
larization of the parameters to reflect a player’s average playing time instead of simply regularizing toward
zero. Second, MAPM has an explicit component to capture within-game changes in player effectiveness as
a function of cumulative playing-time.
Applying the model to NCAA Division I men’s basketball, we find that a player’s on-court value decreases
by 0.035 points per 100 possessions for every minute played. Practically, this means that on a typical
roster, the best player performs about as well after 30 minutes as the fourth-best player does when fresh,
and the fourth-best player after 30 minutes performs about as well as a fresh sixth-best player. We also
demonstrate how the resulting MAPM estimates can be used not only for player evaluation but also to
study minute-allocation decisions. Maximizing a team’s expected point differential, the resulting optimal
allocations concentrate minutes among fewer players than coaches typically use.
More broadly, the framework we introduce illustrates how commonly available game play-by-play or substitution-
level data can be used to better estimate player value as well as learn about player fatigue. This expands the
types of performance questions that can be studied in leagues, sports, and historical datasets where modern
technology like tracking data is not readily available.
The remainder of the paper is organized as follows. Section 2 reviews related work on adjusted plus-minus
models, fatigue, and time-varying player-performance modeling. Section 3 describes the NCAA play-by-play
data and develops the varying-coefficient APM model and its minutes-informed prior specification. Section 4
presents posterior estimates of the fatigue effect and player abilities. Section 5 formulates and solves the
playing-time optimization and compares the results with observed coaching decisions. Section 6 concludes
with implications and directions for future work.


2     Related Work
2.1    Adjusted plus-minus models
Adjusted plus-minus (APM) models estimate player value from observational lineup data by relating scoring
outcomes to the players on the court. Originally developed in basketball (Rosenbaum, 2004; Ilardi, 2007),
APM seeks to separate an individual player’s contribution from those of their teammates and opponents.
However, the resulting regression has two estimation problems. First, the covariates are highly collinear
because players frequently appear on the court together. Second, some players are rarely observed and
provide little data for estimating their effects.
The primary way these issues are addressed is by applying ridge regression to stabilize player estimates.
Introduced by Sill (2010) and called Regularized Adjusted Plus-Minus (RAPM), this approach has become
the dominant implementation of APM. Subsequent work has extended RAPM through Bayesian formulations,


                                                     2

offensive-defensive decompositions, alternative outcome measures, and dynamic player effects (Fearnhead and
Taylor, 2011; Deshpande and Jensen, 2016; Engelmann, 2017). Similar approaches have since been applied
across numerous team sports. We refer the interested reader to Hvattum (2019) and Macdonald et al. (2025)
for reviews.
It is also worth noting that the aforementioned second problem (insufficient sample size) is also commonly
addressed in RAPM models by dropping players from the model if their playing time is below a certain
threshold. Essentially, this is the strongest version of regularization as it fixes those players’ RAPM values
at 0. In recent work, however, Watts et al. (2026) find that including dummy variables for the number of
dropped players in the lineup allows for superior out-of-sample performance. In essence, instead of forcing
those players’ coefficients to be zero, they may be jointly estimated as some other value.
Despite substantial methodological development, existing APM models almost universally assume that player
contributions remain constant within a season and certainly a game. Extensions have allowed player effects
to evolve across seasons (Fearnhead and Taylor, 2011), but comparatively little attention has been paid to
within-game variation arising from accumulated playing time and fatigue.

2.2    Fatigue and performance degradation in basketball
The sports science literature has long recognized fatigue as a multidimensional phenomenon affecting athletic
performance. Reviews by Edwards et al. (2018) and Stojanović et al. (2018) document declines in a variety
of physical measures over the course of basketball games, including running intensity, sprint frequency,
jump performance, and other physiological markers. Fatigue has also been linked to increases in turnovers,
poorer decision-making, reductions in shooting accuracy, and changes in collective team behavior (Moreira
et al., 2018; Cao et al., 2022; Li et al., 2025; Cao et al., 2024). These references represent only a small
sample of a much larger literature. While this body of work provides substantial evidence that performance
changes as exertion accumulates, much of it is based on controlled experiments, physiological measurements,
or isolated performance outcomes rather than observed competitive game performance. Moreover, these
studies generally focus on specific dimensions of performance rather than overall player value.
Basketball analytics has approached fatigue from a different perspective. Rather than measuring physio-
logical markers directly, most studies examine how workload influences specific basketball outcomes. The
usage curve literature, for example, models the decline in shooting efficiency as a player’s offensive workload
increases (Oliver, 2004; Goldman and Rao, 2011). Other work has used player-tracking data to quantify
fatigue through distance traveled and movement patterns (Stephen et al., 2021), while studies of schedule
congestion and back-to-back games have documented performance declines associated with inadequate rest
(Entine and Small, 2008; Esteves et al., 2021). Collectively, this literature provides substantial evidence that
fatigue affects basketball performance, but it typically focuses on particular dimensions of the game rather
than how a player’s overall contribution varies during a game.

2.3    Optimizing player rotations and playing time
A natural consequence of fatigue is the need to make player substitutions and share playing time across
multiple players on a team. Research on player rotations has examined how teams distribute playing time
and how that allocation might be optimized. Hughes (2017) used a dynamic programming approach that
accounted for changes in players’ endurance levels to find an optimal rotation strategy. Their substitution
policy resulted in higher cumulative lineup value across simulated games than a fixed rotation or even a
“greedy” lineup where the next-best player is subbed in. Cardazzi et al. (2024) found that distributions of
playing time closer to even were associated with a higher winning percentage across teams in the NBA, after
accounting for team talent. Sampaio et al. (2026) looked at player rotation patterns for teams across two
seasons of EuroLeague basketball and found team-specific patterns that persisted between seasons.
Chan et al. (2024) combine APM estimates with a model of fatigue to allocate minutes in a different sport,
wheelchair rugby. Though not basketball, wheelchair rugby’s substitution rules are similar to how basketball


                                                       3

teams think about player skills and positions. They fit a standard APM model to a dataset of shifts and then
solve several playing-time problems using linear and mixed-integer optimization models for lineup selection.
Their fatigue rate is posited to be a step function, and though it is not estimated from data, having a function
allows them to consider optimal allocation of minutes in the synthetic example.


3        Methodology
3.1      Shift-level data
The observational unit in our analysis is a shift: a contiguous period of game time during which the ten
players on the court remain unchanged. Shifts begin and end whenever a substitution occurs or a period
boundary is reached. For each shift, play-by-play data provide the players on the court, the points scored
by each team, the number of possessions, and the duration of the shift. This definition of shift does have
some nuances to consider, the most notable of which is free throws. We attribute any points scored on free
throws to the shift in which the foul was called, whose ten players are not necessarily those who were on the
court when the free throws were made.
The data we use for this analysis consist of all players, scores, and playing time for all shifts from NCAA
Division I men’s basketball games between teams from the “Power Four” conferences over four seasons, from
the 2021–22 season through 2024–25.1 Table 1 shows the first five and last five shifts from the 2025 NCAA
championship game, Florida vs. Houston. The Home/Away lineup columns report the player names of the
five players on the court for their respective teams. For each shift, we also know how many possessions
occurred, how much the score changed during the shift (home team points scored minus away team points
scored), and how many minutes of game time the shift lasted. These data were scraped using the bigBallR
package (Flancer, 2026).2

                                                                                                           Score
          Home Lineup (Houston)                     Away Lineup (Florida)                          Poss.    diff.     Minutes
     1    Sharp, Tugler, Roberts, Cryer, Uzan       Condon, Martin, Chinyelu, Clayton, Richard       13         0      4.07
     2    Sharp, Francis, Roberts, Cryer, Uzan      Martin, Handlogten, Haugh, Clayton, Richard       5         0      0.85
     3    Sharp, Francis, Roberts, Cryer, Uzan      Martin, Aberdeen, Handlogten, Haugh, Clayton      5         0      1.37
     4    Francis, Tugler, Cryer, Uzan, Arceneaux   Martin, Aberdeen, Handlogten, Haugh, Clayton      2         0      0.52
     5    Francis, Tugler, Cryer, Uzan, Arceneaux   Condon, Aberdeen, Haugh, Clayton, Richard         3         2      1.12
     .                        .                                           .                            .          .      .
     .                        .                                           .                            .          .      .
     .                        .                                           .                            .          .      .
    27    Sharp, Francis, Roberts, Cryer, Uzan      Condon, Martin, Haugh, Clayton, Richard           3       −3       1.10
    28    Sharp, Tugler, Roberts, Cryer, Uzan       Condon, Martin, Haugh, Clayton, Richard           6       −1       1.53
    29    Sharp, Francis, Roberts, Cryer, Uzan      Condon, Martin, Haugh, Clayton, Richard           1         0      0.33
    30    Sharp, Francis, Roberts, Uzan, Wilson     Martin, Aberdeen, Haugh, Clayton, Richard         1       −1       0.12
    31    Sharp, Francis, Roberts, Cryer, Uzan      Condon, Martin, Haugh, Clayton, Richard           1         0      0.32


Table 1: Example of shift-level data from the 2025 NCAA championship game between Houston and Florida,
showing the first five and last five of the game’s 31 shifts.


3.2      Baseline adjusted plus-minus model
We begin by specifying the traditional adjusted plus-minus (APM) model. Let i = 1, . . . , I index shifts and
j = 1, . . . , J index players. Let yi denote the outcome for shift i, defined as the points scored by the home
team minus the points scored by the away team during the shift, standardized to a per-100-possession basis.
   1 The Power Four conferences include the ACC, Big Ten, Big 12, and SEC. Fifteen of the 68 teams in our data joined one of

these conferences during this interval and thus have fewer games than the rest of the teams. BYU, Cincinnati, Houston, and
UCF joined in 2023–24, and Arizona, Arizona State, California, Colorado, Oregon, SMU, Stanford, UCLA, USC, Utah, and
Washington joined in 2024–25.
   2 Although the NCAA’s pbp data list the ten players on the court for every play, these fields can lag a few events behind

each substitution, so points and possessions are sometimes attributed to the incorrect shift. We did not try to correct these
instances in our analysis, as doing so requires guesswork and subjectivity.




                                                               4

The baseline APM model is
                                                             J
                                                            ∑︂
                                               yi = η1i +         βj xij + ϵi ,                                        (1)
                                                            j=1

where η is the home advantage (at the shift level), 1i is an indicator that shift i’s game was played at the
home team’s arena (i.e., not at a neutral site), and ϵi is an additive error term. The covariate xij indicates
whether player j participated in shift i, taking value 1 if player j was on the court for the home team, −1 if
player j was on the court for the away team, and 0 otherwise. The player-specific coefficients βj , j = 1, . . . , J,
are the primary quantities of interest and represent each player’s estimated contribution to the shift-level
scoring margin yi , adjusted for the other players on the court.
The APM model can be viewed as a regression of shift-level outcomes y on a structured lineup design matrix
X. However, estimation in this model is challenging because the columns of X are often highly collinear
since players tend to appear repeatedly with the same teammates. In addition, players with limited playing
time are only weakly identified, leading to high-variance and potentially unstable estimates. For example,
a player who appears only briefly in a single game may receive an extreme estimate based on very little
information.
Two common approaches are used to mitigate these issues. The first is to remove players below a low-minute
playing-time threshold from the design matrix, effectively fixing their βj values at zero. These excluded
players then serve as the reference group, often referred to as “replacement level”, since such low-minute
players can generally be signed to a roster quickly and at little cost. The second is to regularize the APM
estimates, most commonly through ridge regression (Sill, 2010). We instead address both lineup collinearity
and sparse player exposure through a Bayesian formulation, in which prior distributions provide explicit
regularization for player effects and no players are dropped from the dataset.

3.3    Fatigue-augmented player effects through varying-coefficient regression
We propose modifying the traditional APM model in (1) using a varying-coefficient regression framework
(Hastie and Tibshirani, 1993). Specifically, we allow each player’s contribution to depend on their accumu-
lated playing time within the game:
                                                           J
                                                          ∑︂
                                             yi = η1i +         βj (tij )xij + ϵi ,                                    (2)
                                                          j=1

where tij is the total amount of time player j has played in the game up to shift i, measured immediately
before shift i begins. Thus, at the beginning of a game, tij = 0 for all players j. As the game progresses,
players accumulate playing time, which we use as a proxy for fatigue.
We model the effect of accumulated playing time using the linear specification

                                                   βj (tij ) = αj + ϕtij ,                                             (3)

where αj is player j’s baseline skill level when fully rested and ϕ is a global linear fatigue rate.3 Under this
parameterization, negative values of ϕ correspond to declining player effectiveness as accumulated playing
time increases. Although it is plausible that players fatigue at different rates, we adopt a common fatigue
rate across players as APM models are already estimated in a low signal-to-noise setting.
This formulation has the useful consequence of reducing to a standard regression model. Combining Equa-
  3 We also explored a global quadratic fatigue function, but found no evidence of an effect beyond the linear term.




                                                             5

tions (2) and (3),
                                               J
                                              ∑︂
                                 yi = η1i +         [αj + ϕtij ]xij + ϵi                                   (4)
                                              j=1
                                                               ⎛               ⎞
                                               J
                                              ∑︂                    J
                                                                   ∑︂
                                   = η1i +          αj xij + ϕ ⎝         tij xij ⎠ + ϵi ,                  (5)
                                              j=1                  j=1

                  ∑︁J
where the term j=1 tij xij is the difference between the cumulative playing time of the home lineup and the
cumulative playing time of the away lineup, measured before shift i begins. For example, if the five players
currently on the court for the home team have, in aggregate, played five more minutes than the five players
currently on the court for the away team, then this summation equals 5.0. Figure 1 summarizes this covariate
across the 89,707 shifts in our data. It is centered at zero (Figure 1a), since neither home nor away lineups
are systematically more fatigued, and its spread grows steadily over the course of a game (Figure 1b). Early
in the first half the two lineups differ by only a few minutes, while by the end of regulation the middle 90%
of shifts span roughly ±50 minutes. As a result, second-half shifts account for about 88% of the covariate’s
total sum of squares, and therefore most of the information about ϕ.




                         (a)                                                                (b)
                                  ∑︁
Figure 1: The fatigue covariate j tij xij , the difference between the home and away lineups’ cumulative
playing time before each shift. (a) Histogram across all shifts. (b) The same covariate against the minute
of the game at which each shift starts, with dashed lines showing the 5th, 25th, 75th, and 95th percentiles
within each minute. Both panels are truncated at ±100 minutes, which excludes 0.1% of shifts, and (b) omits
overtime.


3.4    Minutes-informed prior for player effects
The literature on adjusted plus-minus (APM) modeling suggests that player ability parameters, αj , require
regularization for two reasons: (1) each player’s shift-level indicator xij is highly collinear with those of
their teammates, and (2) many players receive little playing time and therefore have limited lineup-level
data. Both factors increase the variance of coefficient estimates. RAPM addresses these challenges by using
ridge regression to shrink player effects toward zero, which reduces the variance of the estimates at the cost


                                                           6

of introducing some bias, typically lowering their overall error. However, regularizing toward zero implies
that players with little observed playing time are of average skill level in expectation. We argue that this
implicit assumption built into RAPM does not reflect the typical belief that playing time is correlated with
player ability. We propose that, a priori, players that receive few minutes of playing time should instead be
considered below average.
Accordingly, rather than centering all player effects at zero, we allow the prior mean for αj to depend on
player usage and team context:

                                   αj ∼ N θTj + ω(mpgj − mpg), σα2 ,
                                           (︁                          )︁

where mpgj is player j’s average minutes per game, mpg is the average of mpgj across all players, and Tj
indexes the team for player j. This specification uses playing time as a noisy proxy for latent ability. Players
who receive more minutes presumably have higher ability on average (i.e., ω is expected to be positive), but
the relationship is learned from the data. The team-specific intercept θTj allows the ability implied by a
given number of minutes to vary by team, since a player who earns heavy minutes on a strong team is likely
better than one who earns the same minutes on a weaker team. The team parameters also receive a normal
prior, θTj ∼ N (0, σθ2 ), centered at zero so that zero represents an average Power Four conference team.
Because players may change teams or roles across seasons, we treat each player-season combination as a
distinct player index j. This allows the model to capture changes in player ability over time. While each
player-season j and each team T have their own fixed effects, the model still shares information across
seasons/teams/players through the global parameters ω, σα , and σθ .

3.5      Full Bayesian model specification
We now integrate the ideas described in Sections 3.3 and 3.4 within a full Bayesian model specification,
which we refer to as minutes-adjusted plus-minus (MAPM):
                                            (︂      J
                                                   ∑︂             J
                                                                 ∑︂                  )︂
                                      yi ∼ N η1i +    αj xij + ϕ    tij xij , σy2 /pi ,                                        (6)
                                                          j=1           j=1

                                     αj ∼ N θTj + ω(mpgj − mpg), σα2 ,
                                           (︁                       )︁
                                                                                                                               (7)
                                     θTj ∼ N (0, σθ2 ),                                                                        (8)

where pi is the number of possessions in shift i and all other terms are as defined above. The variance
σy2 /pi gives greater weight to shifts with more possessions, which contain more information about player
performance, and is analogous to weighted least squares for a per-possession outcome.
We use flat priors for the global parameters η, ω, and ϕ, and we constrain η and ω to be positive.4 Home-court
advantage η is widely considered to be positive, indicating that the home team performs better on average,
as the moniker suggests. We require ω to be positive to reflect that, on average, within a specific team,
players receiving more minutes are the team’s better players. We hypothesize that ϕ is negative, meaning
that, on average, player performance decreases with time played. However, we leave ϕ unconstrained so that
the posterior probability of ϕ < 0 can quantify the evidence for the fatigue effect. Finally, the standard
deviations σy , σα , and σθ also receive flat priors, restricted to positive values.


4      Posterior Parameter Estimates
We fit the model specified in (6)–(8) in Stan with four chains (Carpenter et al., 2017; Guo et al., 2020). Each
chain ran for 20,000 iterations with the first 5,000 discarded as warmup, resulting in 60,000 posterior samples
across all chains. All parameters had R̂ ≈ 1 and effective sample sizes greater than 400, as recommended by
    4 Flat priors were chosen for simplicity after we found that more specific priors produced effectively the same results.




                                                                 7

 Parameter      Interpretation                                    Posterior Mean      2.5th Percentile    97.5th Percentile
     ϕ          Fatigue effect per cumulative player-minute               −0.035              −0.070                 0.000
     η          Home-court advantage                                        2.638               2.196                3.080
     ω          MPG slope in player-effect prior mean                       0.168               0.142                0.195

                      Table 2: Posterior summaries of the model’s three global coefficients.


Vehtari et al. (2021). Table 2 summarizes the posterior distributions of our model’s three global coefficients.
The posterior distributions of the three global standard deviation parameters are summarized in Appendix
A.
The posterior mean fatigue effect is ϕ̂ = −0.035 with a 95% credible interval of (−0.07, 0.00). This implies
that a player who has accumulated 30 minutes of playing time is expected to contribute 1.05 fewer points per
100 possessions than when fully rested. The posterior probability of ϕ < 0 is 0.974, which provides strong
evidence that player effectiveness decreases as cumulative playing time increases.
The estimated home-court advantage is η̂ = 2.6 points per 100 possessions, with a 95% credible interval
of (2.2, 3.1), indicating a modest advantage for home teams after controlling for player ability and fatigue.
The median number of possessions per game in our dataset is about 137, which would imply a home-court
advantage of about 3.56 points per game. This is consistent with other studies on the home-court point
advantage in the NCAA (Harville and Smith, 1994; Pomeroy, 2017) and with betting lines, which usually
place the home court advantage between 2 and 4 points in college games (Pomeroy, 2018).
Finally, the posterior estimate of ω̂ = 0.17 indicates that players who receive more minutes per game tend to
have higher baseline ability estimates, supporting the use of average playing time as an informative predictor
in the hierarchical prior specification. Specifically, all else equal, a player who averages 10 more minutes
per game is expected, a priori, to have a baseline contribution approximately 1.7 points per 100 possessions
higher.

4.1     Estimated player and team fixed effects
Figure 2 shows, for each season, the posterior distributions of αj for the first five players from Power Four
programs that were selected in the subsequent NBA draft. If the model were perfect and if the NBA only
drafted a player based on their current talent level, then we’d expect the ordering of posterior means (the
numbers above the box plots) to be one through five.5 Of course, though, professional teams draft players
based on forecasts of future ability. Yet, as anecdotal support of our model, in three of these four seasons
the player with the highest posterior mean α̂j was also the highest drafted college player in that subsequent
NBA draft (Banchero, Miller, and Flagg).
To put the size of the fatigue effect in context, we compare it to the typical spread in αj within a team.
Suppose we order the players on each roster from best to worst by their posterior means α̂j . Averaging across
rosters, a team’s best player typically has α̂j ≈ 2.9, the fourth-best player 1.8, and the sixth-best 0.7. Since
30 minutes of playing time lowers a player’s expected contribution by about 1.05 points per 100 possessions,
a typical team’s best player after 30 minutes performs about as well as its fourth-best player does when
fresh. Likewise, the fourth-best player after 30 minutes performs about as well as a fresh sixth-best player.
Figure 3 shows the posterior team effects θT for the ten teams with the highest and the ten teams with the
lowest winning percentages in games between Power Four teams, over the seasons each team appears in our
data. Because θT enters the prior mean of every player on team T , it captures a shift in the baseline ability
of that team’s players beyond what their minutes per game imply. The estimated team effects line up closely
with team success. The six teams with the best Power Four records (Houston, Duke, Purdue, Auburn,
   5 Both the players shown and their corresponding ranks are limited to Power Four programs, so international players (e.g.,

Victor Wembanyama, the first pick in 2023) affect neither. This is why a player’s overall draft pick (gray) can be larger than
their position among the five players shown.


                                                              8

                                                                2021−22                              2022−23                               2023−24                              2024−25
                                             8
                                                                                            (1)
            ^ (points per 100 possessions)                                                                                                      (3)                    (1)                  (3)
                                                   (1)
                                                                     (3)
                                             6                             (16)                   (16)                           (14)
                                                             (19)
                                                                                                          (50)                                         (68)                                       (55)
                                                                                                                                                                                     (73)
                                                                                                                                        (156)                 (111)          (113)
                                                                                                                 (141) (178)
                                                                                  (165)
                                             4



                                             2
            αj




                                             0
                                         1)

                                         3)

                                          )

                                         5)

                                         9)



                                         2)

                                         6)

                                          )

                                        1)

                                          )



                            ha 3)

                                         8)

                                         9)

                                        4)

                                          )



             Ed arp 1)

                                         2)

                            p p 3)

                                          )

                                         5)
                                       #4




                                       10




                                       12




                                       15




                         Ba (#4
                                     (#

                                       #



                     So y (#

                                     (#



                                     (#

                                     (#



                                     #1




                                     (#

                                     (#

                                     (#

                     l W (#1




                                     (#

                                     (#

                                       #



                                     (#
                                   .(

                                     (




                                     #



                                   (#




                                   (#




                                     (
                                   (

                                   (
                                 ro




                                   y



                                an



                 on ller

                                ck




                                 rd

                                 m

                ar dey




                                gg

                  ge er




                                   y
                  Kn be

                                 el
                                Jr

               Ja rra

                                e




                              ile
                              ce

                              rd

                                II




                                n

                                e
                           he




                              a
                             la
                            Iv

                           ch




            Ke gto

                           ar



                            la



                            m
                              i
            eg ith




                           ly
            ec wa




          ob epp
         An n M




                           E
                          la
                           u




                         B




                       rF




                        ue
                        ng




          Ko co
                       nc




                         n




                       ve
                       M




        VJ n H
                       al
        Ke Sm




                    r in
                     ch
                    de




                      o
                      y




                     e
                  Ba




                   illi
                 Sh




                  pe
                   W




                   Li
                 do




                   H
                 an




                 l'e




               Ac
               Za
                  y




                 a
               D
               m
               ri




               k




             oo
               tt
              th
             an




             on




              yl




              n
             C
             lo




              d
           ba




           Je
           re




          ee




           D
        o




          C
         Br



         as




          b
         er
        Ja




        Je
     Pa




        R



       Bu
        R
       C



       D




Figure 2: Posterior summaries of the MAPM parameters αj for the first five players from Power Four
programs selected in each NBA draft, shown for the college season preceding that draft. Points are posterior
means, and thick and thin segments are 50% and 95% credible intervals. Blue numbers in parentheses give
each player’s rank by posterior mean among all Power Four players that season, and gray numbers give each
player’s overall draft pick.


                                                                                    Top 10 win %                                                                Bottom 10 win %

                                                                              (1)
                                              2
                                                       (5)
        θ^T (points per 100 possessions)




                                                               (4)                    (3)   (2)
                                                                       (6)
                                                                                                           (9)
                                                                                                                   (11)
                                              1                                                    (13)
                                                                                                                          (19)     (37)                                                (40)
                                                                                                                                           (47)               (49) (51) (60)
                                                                                                                                                                                              (64)
                                                                                                                                                                                                     (66)
                                              0
                                                                                                                                                      (67)                     (68)


                                             −1
                                                                                       9)


                                                                                         )

                                                                                       7)


                                                                                         )

                                                                                         )

                                                                                       2)


                                                                                         )

                                                                                       6)


                                                                                         )

                                                                                         )


                                                                                       5)

                                                                                       0)


                                                                                         )

                                                                                         )

                                                                                         )

                                                                                       7)


                                                                                         )

                                                                                       0)

                                                                                       6)


                                                                                         )
                                                                                      28




                                                                                      27

                                                                                      32




                                                                                      34




                                                                                      39

                                                                                      43




                                                                                      65

                                                                                      62

                                                                                      60




                                                                                      62




                                                                                      19
                                                   5−




                                                                                    −2




                                                                                    −3




                                                                                    −3




                                                                                     −1

                                                                                    −6




                                                                                     −1




                                                                                     −2

                                                                                     −1
                                                                                   7−




                                                                                   2−

                                                                                   5−




                                                                                   1−




                                                                                   5−

                                                                                   1−




                                                                                   4−

                                                                                   2−

                                                                                   0−




                                                                                   5−




                                                                                   4−
                                                 (4




                                                                                   9




                                                                                   7




                                                                                   1




                                                                                 (8

                                                                                   2




                                                                                 (8




                                                                                 (5

                                                                 izo n (4
                                                                                (8

                                                                                (7

                                                               nn n (7

                                                                                (7

                                                                                (6

                                                                                (7

                                                                                (6

                                                                                (6

                                                                                (7




                                                                                (3

                                                                                (3

                                                                                (3

                                                                                (3




                                                                                (2




                                                                                .(
                                               n




                                                               t V ah




                                                                              ia




                                                                               o



                                                                            St
                                             to

                                                     e

                                                                          ue




                                                                             e

                                                                             a

                                                                          as

                                                                          ky


                                                                             a

                                                                             a




                                                                           ia

                                                                          ch

                                                                            U

                                                                           ia




                                                                           ta

                                                                          ad

                                                                           to
                                                                          rn
                                                   uk




                                                                        se

                                                                       am




                                                                         id

                                                                         in



                                                                           t
                                                                           r




                                                                       LS
                                                                        in




                                                                        rg
                              s




                                                                        U




                                                                       so




                                                                       ng
                                                                       bu




                                                                      na
                                                                      uc
                                                                      ns




                                                                      Te




                                                                       or
                                                                       rd




                                                                      ifo
                           ou




                                                                      ol
                                                                      or




                                                                    irg
                                                   D




                                                                    es




                                                                   eo




                                                                   ne
                                                                  ab




                                                                    hi
                                                                   ol
                                                                 Pu

                                                                  Au




                                                                   nt
                                                                 Ka




                                                                   ar




                                                                   al
                                                                  Fl




                                                                  ia
                  H




                                                               as
                                                                C
                                                                G
                                                              Ke




                                                                C
                                                                C




                                                               in
                                                               Al




                                                              rg




                                                             Ar
                                                             W
                                                            Te




                                                             M
                                                           es
                                                            th




                                                          eo
                                                         or




                                                        W

                                                        G
                                                       N




Figure 3: Posterior team effects θT for the ten teams with the highest and the ten teams with the lowest
winning percentages in the games between Power Four teams in our data, ordered by winning percentage.
Gray numbers in parentheses give each team’s win-loss record in those games. Points are posterior means,
and thick and thin segments are 50% and 95% credible intervals. Blue numbers in parentheses give each
team’s rank by posterior mean among all 68 teams in the dataset.


                                                                                                                          9

Tennessee, and Alabama) are also the top six of the 68 teams in θ̂T , and several of the teams with the worst
records, including Minnesota, Georgia Tech, Arizona St., and Washington, rank near the bottom. Among
the teams shown, the largest disagreements are Colorado and Utah, which joined the Big 12 in 2024–25 and
have only one season in our data. With 25 and 23 games, respectively, compared with an average of about
98 for teams present in all four seasons, their team effects are informed by less data and are therefore pulled
more strongly toward the prior mean of zero.

4.2                                       Differences between MAPM and RAPM
To appreciate what MAPM adds, it is helpful to compare it to standard RAPM. Figure 4 compares our
MAPM estimates to those from a typical Bayesian RAPM, which we obtain by setting ϕ = 0, ω = 0, and
θTj = 0 for all j (i.e., no fatigue effect and a zero-mean normal prior on αj ). Figures 4a and 4b show the
estimates from each model against minutes per game, and Figure 4c shows their differences.

                                                      RAPM                                                                        MAPM                                                                 MAPM minus RAPM
                                  6                                                                             6                                                              4
                                                                                                                                                                                       Fatigue
                                                                                                                                                                                       shift
^ (points per 100 possessions)




                                                                              ^ (points per 100 possessions)




                                  3                                                                             3                                                              2           0.2

                                                                                                                                                                                           0.0




                                                                                                                                                          Difference in α j
                                                                                                                                                                        ^
                                                                                                                                                                                           −0.2
                                  0                                                                             0                                                              0




                                 −3                                                                            −3                                                             −2
 j




                                                                               j
α




                                                                              α




                                 −6                                                                            −6                                                             −4
                                      0     10           20         30   40                                         0   10           20         30   40                            0              10           20         30   40
                                                 Minutes per game                                                            Minutes per game                                                          Minutes per game


                                                   (a)                                                                         (b)                                                                       (c)

Figure 4: Comparison of RAPM and MAPM estimates. Posterior means (black points) and 95% credible
intervals (blue segments) of αj against season average minutes per game under (a) RAPM and (b) MAPM.
In (c), points show the difference between each player’s MAPM and RAPM posterior means. Each segment
extends to the corresponding difference for a model with the minutes-informed prior but no fatigue effect, so
its length and color show the portion of the difference attributable to fatigue. The orange point is El Ellis
(Louisville, 2022–23), the player with the lowest RAPM estimate.


Relative to MAPM, RAPM generally rates low-minute players higher and high-minute players lower. For
players averaging 10 or fewer minutes per game, the MAPM estimate is on average 2.0 points per 100
possessions lower than the RAPM estimate. For players averaging more than 30 minutes, it is on average
2.5 points higher.
Most of this difference comes from the minutes-dependent prior in (7). RAPM shrinks every player toward
zero, so a reserve with a handful of minutes is estimated to be an average Power Four player, as seen in the
concentration of points near α̂j = 0 at the left of Figure 4a. MAPM instead shrinks players toward a mean
that depends on their team and minutes, and the data support this relationship: the 95% credible interval
for ω is well above zero. As a result, players with near-zero minutes have estimates centered around −2.5
(Figure 4b). This is consistent with Watts et al. (2026), who find that representing dropped low-minute
players with dummy variables improves RAPM’s out-of-sample performance, and that the coefficients on
those variables are negative.
The fatigue effect pushes in the same direction, but by less. Because RAPM’s constant coefficient blends a
player’s fresh and fatigued minutes, heavy-minute players absorb the cost of the fatigue they accumulate.


                                                                                                                                10

The colored segments in Figure 4c illustrate this contribution. Accounting for fatigue lowers the estimates
of players averaging fewer than about 12 minutes per game and raises the estimates of those averaging more,
by about 0.27 points per 100 possessions on average for players above 25 minutes.
El Ellis’s 2022–23 season at Louisville (orange point in each panel of Figure 4) provides a stark example of
these differences. Ellis averaged 36 minutes per game and a team-leading 17.7 points per game for a team
that finished 4–28. Ellis also has the lowest baseline RAPM estimate of any player in our data (−2.6). It
is not plausible that the leading scorer on even a struggling Power Four team was the worst player in these
conferences over four seasons. By contrast, while MAPM still gives Ellis the lowest estimate among players
averaging 36 minutes per game at α̂j = 1.2, this estimate puts him at the 66th percentile of all players.


5     Playing Time Optimization
A standard APM model has little to say about how a coach should distribute minutes within a game. If
each player’s value were constant, the best strategy would simply be to play the best five players for all
40 minutes. Once a player’s value depends on their cumulative minutes played, however, minute-allocation
decisions become a genuine trade-off between using stronger players and keeping them fresh. Our model can
be used to analyze this major coaching decision directly.

5.1    Optimization problem
We formulate the playing-time allocation problem as choosing the number of minutes each player on a given
roster r should play in order to maximize the team’s total MAPM over the course of a game. Let mj denote
the total minutes allocated to player j, where j = 1, . . . , Jr indexes the players on roster r. Player j’s
instantaneous contribution after t cumulative minutes is βj (t) = αj + ϕt (see Equation 3), hence a player
who plays mj minutes contributes, in aggregate,
                                     ∫︂ mj
                                                                   ϕ
                                           (αj + ϕt) dt = αj mj + m2j .                                  (9)
                                       0                            2

Under our model, this contribution is independent of 1) when those minutes occur, 2) which teammates share
the court during them, and 3) the opposing lineup’s players. This independence allows us to optimize over
each player’s total minutes directly. Without it, determining total minutes would require choosing which
five players to put on the court at every moment of the game and then tallying each player’s minutes, which
is a far less tractable problem.6
Summing the contributions given by (9) over the roster yields the objective function we maximize:
                                                     Jr [︃           ]︃
                                                    ∑︂           ϕ 2
                                        max               αj mj + mj                                                 (10)
                                      m1 ,...,mJr
                                                    j=1
                                                                 2
                                             s.t.   0 ≤ mj ≤ 40,     j = 1, . . . , Jr ,                             (11)
                                                    Jr
                                                    ∑︂
                                                          mj = 5 · 40,                                               (12)
                                                    j=1

where the constraints in (11) and (12) reflect the fact that each player can only play between 0 and 40
minutes, and that five players must be on the court for all 40 minutes of the game. Intuitively, the linear
term αj mj in (10) rewards allocating more minutes to stronger players, while the quadratic term captures
fatigue-induced diminishing returns (assuming ϕ < 0).
   6 For the interested reader, Appendix B lays out the mathematical connection between the optimization of shifts and the

optimization of playing time.



                                                             11

In addition to (11) and (12), we impose positional constraints to avoid unrealistic scenarios such as five
centers or five point guards playing at the same time. The NCAA records basketball positions as guard,
forward, and center. Teams typically play either three guards and two bigs (forwards or centers) or two
guards and three bigs. Letting Gj and Bj indicate whether player j is a guard or a big, respectively, we
ensure that each allocation can be played with at least two guards and two bigs on the court at all times by
adding the constraints
                                                     Jr
                                                     ∑︂
                                                           mj Gj ≥ 2 · 40                                                  (13)
                                                     j=1
                                                     Jr
                                                     ∑︂
                                                           mj Bj ≥ 2 · 40.                                                 (14)
                                                     j=1

Although these constraints restrict only total minutes, any allocation that satisfies them can be arranged so
that at least two guards and two bigs are on the court at every moment of the game, which follows from a
classical result in scheduling theory (McNaughton, 1959). Letting αr = (α1 , . . . , αJr ) collect the effects of
the Jr players on roster r, we denote the solution to this problem by m∗ (αr , ϕ) = (m∗1 , . . . , m∗Jr ).
We acknowledge that a coach’s objective is typically more complicated than this. Coaches must weigh
considerations such as player development, injury risk, and rest for future games when allocating playing
time, none of which our formulation captures. However, there are certainly instances in which a coach is
purely trying to maximize the team’s probability of winning the game. In these situations, maximizing the
expected point differential is generally a close surrogate, since over the course of a full game, win probability
is driven primarily by expected point margin (Stern, 1994; Skinner, 2011). Even when a coach has other
objectives, the resulting allocation provides a useful benchmark against which to compare their decisions.

5.2     Computation and results
Because αr and ϕ are unknown, the optimal allocation m∗ (αr , ϕ) is itself uncertain and must be estimated.
We thin our posterior sample to S = 1000 draws and, for each roster, solve the optimization problem once
                      (s)                                                                                 (s)
for each draw (αr , ϕ(s) ) using the cvxr package (Fu et al., 2020). The resulting solutions m∗ (αr , ϕ(s) ),
s = 1, . . . , S, are draws from the posterior distribution of the optimal allocation for roster r, which we use to
quantify uncertainty in each player’s recommended minutes. For the 3.4% of thinned draws with ϕ(s) > 0,
we set ϕ(s) = 0, which corresponds to no fatigue effect.
To show a single recommended minute allocation for roster r, we use the Bayes action (Berger, 1985) with
respect to the team’s point differential, that is, the allocation that maximizes the team’s posterior expected
point differential,
                                   ⎡                       ⃓ ⎤                [︄              ]︄
                                      Jr (︃             )︃ ⃓               Jr
                                    ∑︂              ϕ  2 ⃓ ⎦
                                                           ⃓              ∑︂             ϕ̂ 2
                 mˆ︁ r = arg max E ⎣       αj mj + mj ⃓ y = arg max              α̂j mj + mj ,            (15)
                            m
                                     j=1
                                                    2      ⃓         m
                                                                          j=1
                                                                                         2

subject to the same constraints (11)–(14), where α̂j and ϕ̂ are posterior means.7 We write m
                                                                                           ˆ︁ r = (m
                                                                                                   ˆ︁ 1 , . . . , m
                                                                                                                  ˆ︁ Jr ),
so that mˆ︁ j is the recommended number of minutes for player j. Figure 5a plots each player’s Bayes action
m
ˆ︁ j against the player’s average minutes per game in the regular-season games in our data.
The Bayes action assigns zero minutes to 51% of players and the full 40 minutes to 24% of players. In
the observed data, the players assigned zero minutes by the Bayes action (m ˆ︁ j = 0) actually averaged 5.1
minutes per game, while those with m ˆ︁ j = 40 actually averaged 29.5. Relative to the model, coaches give
more minutes to reserves and fewer minutes to top players, with the smoother crossing the 45-degree line
  7 Because the objective is linear in the parameters, the Bayes action is obtained by solving the problem once at the posterior

means.


                                                               12

                                     40                                                                                                   12                     <1%              1%     2%   2%   9%   17% 33%




                                                                                               Observed rank (average minutes per game)
                                                                                                                                          11   1%    <1% <1% <1%       1%   <1%   2%     1%   6%   16% 36% 26%
 Average observed minutes per game



                                                                                                                                          10   1%    <1%               1%   2%    3%   11% 18% 35% 16%        8%

                                     30
                                                                                                                                           9   <1%   1%    <1%   3%    2%   3%    2%   17% 34% 24%      9%    4%
                                                                                                                                                                                                                    Share of
                                                                                                                                           8               1%    2%    3%   5%    13% 38% 26%      6%   4%    <1%   rosters
                                                                                                                                                                                                                        50%
                                                                                                                                           7         2%    2%    2%    7%   14% 38% 22%       9%   3%   <1% <1%         40%
                                     20
                                                                                                                                                                                                                        30%
                                                                                                                                           6   2%    3%    3%    6%    13% 40% 23%       3%   5%   3%   <1%
                                                                                                                                                                                                                        20%
                                                                                                                                           5   3%    2%    8%    17% 29% 22% 13%         4%   <1% <1%
                                                                                                                                                                                                                        10%
                                                                                                                                           4   6%    10% 19% 30% 21% 10%          3%     1%                             0%
                                     10
                                                                                                                                           3   10% 16% 29% 23% 17%          4%


                                                                                                                                           2   26% 34% 24% 12%         3%   <1% <1%


                                      0                                                                                                    1   50% 31% 13%       5%    1%

                                          0          10             20       30           40                                                   1     2     3     4     5    6     7      8    9    10   11    12
                                              Optimized minutes per game (Bayes action)                                                         Model rank (posterior mean of optimized minutes)

                                                              (a)                                                                                                                  (b)

Figure 5: (a) Optimized versus actual minutes for all 231 rosters. Each point is a player, plotted at the Bayes
action mˆ︁ j (x-axis) and the player’s average regular-season minutes per game (y-axis). The red curve is a
loess smoother fit to players with 0 < m ˆ︁ j < 40, and the two red points give the average observed minutes of
players assigned exactly m ˆ︁ j = 0 (51% of players) or mˆ︁ j = 40 (24% of players). Of the players with m
                                                                                                         ˆ︁ j = 0,
39% averaged less than one observed minute per game, so many points overlap near the origin. (b) Players
ranked within each roster by the posterior mean of their optimal minutes (horizontal axis) and by observed
minutes per game (vertical axis). Each cell gives the share of rosters with at least k players in which the
model’s kth-ranked player held that observed rank. Only ranks 1 through 12 are shown, so columns may sum
to less than 100%.


near 20 minutes. In terms of rotation depth, the Bayes action gives minutes to a median of seven players
across the 231 rosters, whereas in actual regular-season games, a median of nine players per team appeared.
These discrepancies are not surprising. Figure 5a shows how minutes would be allocated if the only objective
were to maximize score differential and if in-game fatigue were the only reason to rest players. Of course,
coaches’ actual objectives are much more complicated. They must consider foul trouble, matchup consider-
ations, and longer-term objectives including injury risk and player development, all of which push coaches
toward deeper rotations.
We expect closer agreement in the rank order of players in terms of optimal versus observed minutes.
Figure 5b shows, for each model rank, the share of rosters in which that player held each rank in actual
minutes per game. Because m   ˆ︁ r assigns exactly 0 or 40 minutes to many players, ranking players by the
Bayes action produces many ties. Hence, to compare orderings, we instead rank players within each roster
by the posterior mean of their optimal minutes, E(m∗j | y).
In this view, the model and coaches largely agree. Most of the mass lies on or near the diagonal, particularly
at the top of the rotation. The model’s top-ranked player was also the coach’s most-used player on 50%
of rosters and was among the coach’s two most-used players for 76%. The median within-roster Spearman
correlation between the two orderings is 0.94. Note that part of this agreement is built into the model, since
the prior for αj in Section 3 is centered on the player’s average minutes per game, which pulls the model’s
ordering toward the coach’s, especially for players with few minutes.




                                                                                                                                          13

5.3    Must-win games
The optimization problem given by (10)–(14) assumes that a coach seeks to maximize the team’s chance of
winning a single game without accounting for longer-term objectives (e.g., player development, injury risk,
or rest for future games). This assumption is most plausible in high-stakes postseason games, particularly
the national championship, where there are no future games that season. If longer-term objectives explain
part of the gap between observed and optimized minutes, then we would expect that gap to narrow in these
games. To explore this, we examine the last game of each postseason played between two Power Four teams,
since our data include only games between teams from these conferences. Figure 6 shows the observed and
optimized minutes for both teams in each game. In 2022 and 2025, these were the national championship
games. In 2023, the selected game was the Elite Eight (quarterfinal) matchup between Texas and Miami-FL;
in 2024, it was the Final Four (semifinal) matchup between NC State and Purdue.
Coaches’ decisions in these games were generally closer to the model’s recommendations than their season
averages were. Of the 96 players shown, 79% had actual minutes (triangles) between their season average
(squares) and the Bayes action (circles), inclusive. Actual minutes fell within the 90% credible interval for
m∗j (colored bars) for 86% of players, compared with 58% for season averages. This pattern is expected since
longer-term objectives, such as player development and managing workload, lead coaches to spread minutes
more evenly during the season.
Beyond the precise minute recommendations, the m∗j distributions appear to identify the main rotation
for several teams. For 2023 Texas, eight of the nine players whom the model identified as possible rotation
players appeared in the selected game. For 2024 NC State, the recommended-minute distributions drop after
the seventh player; those seven players and one additional player appeared. For 2025 Houston, the eight
players with nonzero recommended minutes in the posterior were the eight who played in the championship
game.
Overall, our optimization finds that most teams would benefit by playing their best players more and some
players not at all. In addition to the above evidence from winner-take-all games in the NCAA tournament,
we also see recent anecdotal evidence of this in coaches’ choice of minutes in 2026. 2026 NBA draft number
one pick AJ Dybantsa made headlines in February 2026 by having his “most complete game” when playing
all 40 minutes of a game against Iowa State (Lundquist, 2026). Later, in the 2026 NCAA tournament,
underdog Siena played five players for essentially the whole game against powerhouse Duke and kept the
score close despite eventually losing.
We emphasize that exact agreement between the model recommendations and the actual minutes is not
expected. Injuries, foul trouble, and game-specific matchups influence coaching decisions in ways the opti-
mization does not account for. Additionally, the recommended allocations depend on the position constraints
in (13)–(14), which require at least 80 minutes from guards and at least 80 minutes from forwards and cen-
ters. For example, NC State’s four highest-rated players in 2024 (Horne, Morsell, Taylor, and O’Connell)
were listed as guards, so they could not all play 40 minutes under these constraints.


6     Conclusion
In this paper, we present minutes-adjusted plus-minus, or MAPM, a new methodology for jointly estimating
holistic measures of player ability and a global player fatigue rate. We chose to base this work on adjusted
plus-minus (APM) as it measures a player’s whole contribution while in the game and is not biased by the
choice of what box score statistics are kept in a particular sport or league. Our methodology has two key
contributions. First, by employing a varying coefficient in place of the usual APM estimate, we allow a
player’s impact to decrease linearly with the player’s aggregate time played. Second, carefully chosen priors
allow coaches’ priors (how minutes are allotted to players) to guide but not constrain the model in estimating
player-level effects.
We apply this methodology to NCAA basketball players from the Power Four conferences in the four seasons


                                                     14

                                                    North Carolina (L)                                               Kansas (W)
                            R. Davis (G)         Bayes action                              C. Braun (G)
                            A. Bacot (F)         Season MPG                               O. Agbaji (G)
                             C. Love (G)         Game minutes                              J. Wilson (F)
                           B. Manek (F)                                              D. McCormack (F)
             2022            L. Black (G)                                                  D. Harris (G)
                         P. Johnson (G)                                                   R. Martin (G)
                            J. McKoy (F)                                                M. Lightfoot (F)
                           D. Garcia (F)                                                  K. Adams (F)
                          K. Walton (G)                                           J. Colemanlands (G)
                            A. Harris (G)                                                 J. Yesufu (G)
                            D. Styles (F)                                               B. Pettiford (G)
                            D. Dunn (G)                                                Z. Clemence (F)

                                             0       10         20    30     40                             0   10       20        30   40

                                                          Texas (L)                                             Miami−FL (W)
                            M. Carr (G)                                                     J. Miller (G)
                          T. Hunter (G)                                                     I. Wong (G)
                             T. Allen (F)                                                   N. Pack (G)
                            S. Rice (G)                                                   W. Poplar (G)
                         C. Bishop (F)                                                     N. Omier (F)
             2023




                    B. Cunningham (F)                                                    B. Joseph (G)
                         D. Mitchell (F)                                                 H. Beverly (G)
                          A. Morris (G)                                                   A. Walker (F)
                             D. Disu (F)                                                  A. Casey (F)
                     A. Anamekwe (F)                                                     C. Watson (G)
                      G. Perryman (G)                                                  J. Robinson (G)
                             C. Bott (F)                                                      F. Aire (C)

                                             0       10         20    30     40                             0   10       20        30   40

                                                        NC State (L)                                                 Purdue (W)
                           D. Horne (G)                                                   B. Smith (G)
                          C. Morsell (G)                                                   Z. Edey (C)
                            J. Taylor (G)                                                 L. Jones (G)
                            D. Burns (F)                                                   F. Loyer (G)
                           M. Diarra (F)                                                   M. Gillis (F)
             2024




                    B. Middlebrooks (C)                                            T. Kaufmanrenn (F)
                        M. Oconnell (G)                                                   C. Heide (F)
                             B. Pass (G)                                                 M. Colvin (G)
                          D. Parker (G)                                                 E. Morton (G)
                         L. Thomas (G)                                                     C. Furst (F)
                          K. Woods (G)                                                      S. King (F)
                             M. Rice (G)                                                B. Waddell (F)

                                             0       10         20    30     40                             0   10       20        30   40

                                                        Houston (L)                                                  Florida (W)
                             L. Cryer (G)                                               W. Clayton (G)
                           J. Roberts (F)                                                 A. Martin (G)
                             M. Uzan (G)                                                W. Richard (G)
                            E. Sharp (G)                                                 A. Condon (F)
                            J. Francis (F)                                                 T. Haugh (F)
             2025




                           M. Wilson (G)                                                R. Chinyelu (C)
                             J. Tugler (F)                                            D. Aberdeen (G)
                       T. Arceneaux (G)                                              M. Handlogten (C)
                             M. Miller (G)                                                 S. Alexis (F)
                           R. Walker (G)                                                 U. Klavzar (G)
                               C. Lath (C)                                                 I. Brown (G)
                        K. Jefferson (G)                                               K. Kublickas (G)

                                             0       10         20    30     40                             0   10       20        30   40

                                                                           Minutes

Figure 6: Optimized minutes for both teams in each season’s final postseason game between two Power Four
teams. Rows are seasons, with the losing team (L) on the left and the winning team (W) on the right. Within
each panel, players are sorted by decreasing minutes played in the selected game, with ties broken by season
average minutes per game, and only the 12 players with the most minutes per game that season are shown.
Colored circles show the Bayes action m ˆ︁ j , computed for the full roster, and line segments span the 5th to 95th
percentiles of the posterior distribution of optimized minutes m∗j . Gray squares show each player’s average
minutes per game that season, and black triangles show the minutes played in the selected game.


                                                                             15

after the global pandemic (2021–2025). The model’s posterior estimates highlight MAPM’s two key innova-
tions. First, we estimate that, on average, a player’s impact diminishes by 0.035 points per 100 possessions
for each minute they play. Second, players’ MAPM coefficients, i.e. their impact when first in the game,
are zero on average for players who play 16.5 minutes per game, while players averaging near zero minutes
per game have MAPM coefficient estimates of around −2.5. We submit that this reflects true player skill
levels better than RAPM, which holds the mean of all player coefficients at zero and only allows the variance
across players to change as they have more observations in the dataset.
The posterior distributions of player effects and the global fatigue parameter yield an opportunity to find
the distribution of minutes for each player. We assume teams are seeking to maximize their team strength
in terms of aggregate MAPM over a whole game, such that other considerations like player development and
injury risk are not of concern. Our optimization finds that most teams would benefit by playing their best
players more and some players not at all, and we see that coaches’ choice of minutes in winner-take-all games
in the NCAA tournament often lie closer to this recommendation than the players’ season average minutes.
The proposed model and results depend on several assumptions that are reasonable to question. Our model
measures fatigue as a linear decrease in APM due to time played. Likely, a fatigue function is a concave
decreasing function of exertion, not time played. Furthermore, this assumes fatigue is homogeneous, when
players’ conditioning levels certainly vary. Lastly, this operational definition of fatigue does not allow players
to recover some ability when resting on the bench; treating rest periods as zero change as we currently do
means that a true fatigue rate likely has greater magnitude than what we have estimated.
These are all potential areas of future research, and likely can be addressed by using more detailed data.
Ideally we could use biomechanical and/or tracking data to align fatigue with a player’s velocity, acceleration,
heart rate, and so forth. However, these data sources are not publicly available for major leagues and wealthy
sports, and are often not available at all for other sports or leagues. We believe a novel part of this paper’s
method is its generalizability to many other sports that use RAPM, such as hockey, soccer, American
football, volleyball, and more (Macdonald et al., 2025). As our proposed methodology only requires shift-
level data, which is often constructed with play-by-play data, our approach can be implemented and fatigue
rates studied even without access to expensive data sources.


References
James O. Berger. Statistical Decision Theory and Bayesian Analysis. Springer, New York, 2 edition, 1985.
  doi: 10.1007/978-1-4757-4286-2.
Shudian Cao, Soh Kim Geok, Samsilah Roslan, He Sun, Soh Kim Lam, and Shaowen Qian. Mental fatigue
  and basketball performance: a systematic review. Frontiers in Psychology, 12:819081, 2022.
Shudian Cao, Jia Liu, Soh Kim Geok, He Sun, and Xiaopeng Wang. Effects of brief mindfulness intervention
  on mental fatigue and recovery in basketball tactical performance. PLOS One, 19(12):e0306815, 2024.
Alexander Cardazzi, Brad R Humphreys, and Kole Reddig. Sports team success and managerial decisions:
  the role of playing-time concentration. International Journal of Sports Marketing and Sponsorship, 25(2):
  266–287, 2024. doi: 10.1108/IJSMS-09-2023-0198.

Bob Carpenter, Andrew Gelman, Matthew D Hoffman, Daniel Lee, Ben Goodrich, Michael Betancourt,
  Marcus Brubaker, Jiqiang Guo, Peter Li, and Allen Riddell. Stan: A probabilistic programming language.
  Journal of Statistical Software, 76:1–32, 2017.
Timothy CY Chan, Craig Fernandes, Albert Loa, and Nathan Sandholtz. Case article—moneyball for mur-
  derball: Using analytics to construct lineups in wheelchair rugby. INFORMS Transactions on Education,
  24(2):175–181, 2024.




                                                       16

Sameer K Deshpande and Shane T Jensen. Estimating an NBA player’s impact on his team’s chances of
  winning. Journal of Quantitative Analysis in Sports, 12(2):51–72, 2016.
Toby Edwards, Tania Spiteri, Benjamin Piggott, Joshua Bonhotal, G Gregory Haff, and Christopher Joyce.
  Monitoring and managing fatigue in basketball. Sports, 6(1):19, 2018.
Jeremias Engelmann. Possession-based player performance analysis in basketball (adjusted +/- and related
  concepts). In Handbook of Statistical Methods and Analyses in Sports, pages 231–244. Chapman and
  Hall/CRC, 2017.
Oliver Entine and Dylan S Small. The role of rest in the NBA home-court advantage. Journal of Quantitative
  Analysis in Sports, 4(443), 2008.
Pedro T Esteves, Kazimierz Mikolajec, Xavier Schelling, and Jaime Sampaio. Basketball performance is
  affected by the schedule congestion: NBA back-to-backs under the microscope. European Journal of Sport
  Science, 21(1):26–35, 2021.
Paul Fearnhead and Benjamin Matthew Taylor. On estimating the ability of NBA players. Journal of
  Quantitative Analysis in Sports, 7(3), 2011. doi: 10.2202/1559-0410.1298.
Jake Flancer. bigballR: NCAA Basketball Data Analysis Functionality, 2026. URL https://github.com/j
  flancer/bigballR. R package version 0.1.0, commit b2fdca7659a3941122ebb8a9a78587887f9664dd.
Anqi Fu, Balasubramanian Narasimhan, and Stephen Boyd. CVXR: An R package for disciplined convex
 optimization. Journal of Statistical Software, 94:1–34, 2020.
Matt Goldman and Justin M Rao. Allocative and dynamic efficiency in NBA decision making. In Proceedings
 of the MIT Sloan Sports Analytics Conference, pages 4–5, 2011.
Matt Goldman and Justin M Rao. Optimal stopping in the NBA: Sequential search and the shot clock.
 Journal of Economic Behavior & Organization, 136:107–124, 2017.
Jiqiang Guo, Jonah Gabry, Ben Goodrich, and S Weber.              Package ‘rstan’.   URL https://cranr-
  projectorg/web/packages/rstan2020, 2020.
David A. Harville and Michael H. Smith. The home-court advantage: How large is it, and does it vary from
  team to team? The American Statistician, 48(1):22–28, 1994. doi: 10.1080/00031305.1994.10476013.
Trevor Hastie and Robert Tibshirani. Varying-coefficient models. Journal of the Royal Statistical Society
  Series B: Statistical Methodology, 55(4):757–779, 1993.
David W Hughes. An approximate dynamic programming approach to determine the optimal substitution
  strategy for basketball. PhD thesis, George Mason University, 2017. URL https://www.proquest.com/d
  ocview/1937508441?sourcetype=Dissertations%20&%20Theses.
Lars Magnus Hvattum. A comprehensive review of plus-minus ratings for evaluating individual players in
  team sports. International Journal of Computer Science in Sport, 18(1), 2019.
Steve Ilardi. Adjusted plus-minus: An idea whose time has come, October 2007. URL https://www.82ga
  mes.com/ilardi1.htm.
Shuairan Li, Yuanyuan Luo, Yingying Cao, Feng Li, Haodong Jin, and Jing Mi. Changes in shooting accuracy
  among basketball players under fatigue: a systematic review and meta-analysis. Frontiers in Physiology,
  16:1435810, 2025.
Casey Lundquist. Win Over Iowa State Was AJ Dybantsa’s “Most Complete Game”, 2026. URL https:
  //www.si.com/college/byu/basketball/win-over-iowa-state-was-aj-dybantsa-s-most-complet
  e-game.


                                                   17

Brian Macdonald, Nicholas Clark, Bennett Hellman, and Michael Schuckers. Using regression adjusted
  plus-minus to quantify player effect in team sports. In An Invitation to Undergraduate Research in Risk
  Management: Actuarial Science, Mathematical Finance, and Sports Analytics, pages 259–286. Springer,
  2025.
Robert McNaughton. Scheduling with deadlines and loss functions. Management science, 6(1):1–12, 1959.

Alexandre Moreira, Marcelo Saldanha Aoki, Emerson Franchini, Daniel Gomes da Silva Machado, Ana Car-
  olina Paludo, and Alexandre Hideki Okano. Mental fatigue impairs technical performance and alters
  neuroendocrine and autonomic responses in elite young basketball players. Physiology & Behavior, 196:
  112–118, 2018.

Dean Oliver. Basketball on paper: rules and tools for performance analysis. U of Nebraska Press, 2004.
Ken Pomeroy. How to measure home court advantage. https://kenpom.com/blog/how-to-measure-hom
  e-court-advantage/, 2017. Accessed 2026-12-09.
Ken Pomeroy. Mining point spread data: Home court advantage. https://kenpom.com/blog/mining-poi
  nt-spread-data-home-court-advantage/, 2018. Accessed 2026-12-09.

Dan T. Rosenbaum. Measuring how NBA players help their teams win. https://82games.com/comm30.htm,
 4 2004. Online article, accessed 2026-04-02.
Jaime Sampaio, Miguel Ángel Gómez, Francesco Cuzzolin, and Julio Calleja-González. Beyond minutes
  played: rotation architecture as a persistent club-level signature in elite basketball. PLOS ONE, 21(10):
  e0360790, 2026. doi: 10.1371/journal.pone.0360790. Accessed 2026-12-01.
Joseph Sill. Improved NBA adjusted +/- using regularization and out-of-sample testing. In Proceedings of
  the 2010 MIT Sloan Sports Analytics Conference, 2010.
Brian Skinner. Scoring strategies for the underdog: A general, quantitative method for determining optimal
  sports strategies. Journal of Quantitative Analysis in Sports, 7(4):Article 11, 2011. doi: 10.2202/1559-0
  410.1364.
Austin Stephen, Matthew Yep, and Grace Fain. Tired of misattribution, modeling player fatigue in the
 NBA. arXiv preprint arXiv:2112.14649, 2021.
Hal S. Stern. A Brownian motion model for the progress of sports scores. Journal of the American Statistical
  Association, 89(427):1128–1134, 1994. doi: 10.1080/01621459.1994.10476851.
Emilija Stojanović, Nenad Stojiljković, Aaron T Scanlan, Vincent J Dalbo, Daniel M Berkelmans, and Zoran
 Milanović. The activity demands and physiological responses encountered during basketball match-play:
 a systematic review. Sports Medicine, 48(1):111–135, 2018.
Aki Vehtari, Andrew Gelman, Daniel Simpson, Bob Carpenter, and Paul-Christian Bürkner. Rank-
 normalization, folding, and localization: An improved R̂ for assessing convergence of MCMC (with dis-
 cussion). Bayesian Analysis, 16(2):667–718, 2021.
Kenny Watts, Jonathan Pipping-Gamón, and Abraham J Wyner. Dummy RAPM: Representing low-minute
  players in regularized adjusted plus-minus. arXiv preprint arXiv:2608.19454, 2026.




                                                    18

A     Additional Results
  Parameter     Interpretation                                                        Posterior Mean             2.5th Percentile   97.5th Percentile
     σα         Standard deviation of player fixed effects                                      1.154                      0.936               1.371
     σθ         Standard deviation of team fixed effects                                        0.602                      0.467               0.763
     σy         Standard deviation of response variable                                       126.886                    126.295             127.483

                    Table 3: Posterior summaries of the model’s standard deviation parameters.


B     Optimization Derivations
Here we show that choosing which players are on the court at each moment of a game leads to the playing-
time problem in Section 5.1. Our data are recorded in shifts, but coaches do not know in advance when
shifts will start and end. We therefore divide a 40-minute game into I intervals of equal length τ , so that
τ I = 40. In this appendix, i = 1, . . . , I indexes these intervals rather than the observed shifts. Because we
consider only one team, we let xij = 1 if player j is on the court during interval i and xij = 0 otherwise. We
show that as τ → 0, choosing a lineup for each interval becomes a problem of choosing each player’s total
playing time.
Assuming we want to maximize MAPM at all points throughout the game, we’d want to maximize
                                                                                  Jr
                                                                                I ∑︂
                                                                               ∑︂
                                                               max                       βj (tij )xij
                                                             xij ∈{0,1}
                                                                               i=1 j=1

                                                                                                      ∑︁Jr
over the I intervals and Jr players on roster r, subject to constraints of basketball rules, i.e.       j=1 xij =
5, ∀i. For now we ignore the constraints and focus on the maximand. Each interval’s value depends on
the time ∑︁
          played in previous intervals as tij is the time played before the current interval,    (︁∑︁which would
                                                                                                              )︁
be tij =         τ
       (︁∑︁ k<i kj x )︁ . Now our model assumes  a structure for β  (t
                                                                   j ij ) = α j + ϕt ij , so β j     k<i τ xkj =
αj + ϕ     k<i τ xkj such that

                                                                  Jr
                                                                I ∑︂
                                                                          [︄            (︄              )︄]︄
                                                               ∑︂                         ∑︂
                                                    max                        αj + ϕ           τ xkj          xij .
                                                  xij ∈{0,1}
                                                               i=1 j=1                    k<i


Now we swap the order of the summation to focus on the summand over i and multiply by the interval
length τ , which does not change the maximization as τ > 0.
                                         Jr ∑︂
                                             I
                                               [︄       (︄         )︄]︄
                                        ∑︂                ∑︂
                                   max           αj + ϕ      τ xkj      xij τ
                                                 xij ∈{0,1}
                                                               j=1 i=1                   k<i

Note that when xij = 0, the equation does not change. Also, xij = 0 does not affect other values of the
summand (only when xij = 1 are other values changed). Thus, instead of summing over i = 1, ..., I, we
could look at the series from the first interval played to the final interval played, ℓ = 1, ..., Lj :
     I
          [︄        (︄                 )︄]︄
    ∑︂                   ∑︂
           αj + ϕ              τ xkj          xij τ = τ [(αj + ϕ(0)) + (αj + ϕ(τ )) + (αj + ϕ(2τ )) ... + (αj + ϕτ (Lj − 1))]
    i=1                  k<i
                                                       Lj
                                                       ∑︂
                                                   =         (αj + ϕτ (ℓ − 1)) τ
                                                       ℓ=1




                                                                                 19

            ∑︁
where Lj = i xij is the number of intervals played by player j. If we define mj = τ Lj as player j’s total
playing time, this is a left Riemann sum over [0, mj ]. Thus, as τ → 0,
                             Lj                            ∫︂ mj
                             ∑︂                                                             ϕ 2
                      lim          (αj + ϕτ (ℓ − 1)) τ =           (αj + ϕt) dt = αj mj +    m .
                      τ →0                                  0                               2 j
                             ℓ=1


As such, we can rephrase the original problem into optimizing playing time instead of the lineup in each
interval:
                                                         Jr [︃           ]︃
                                                        ∑︂           ϕ 2
                                            max               αj mj + mj ,
                                          m1 ,...,mJr
                                                        j=1
                                                                     2

which is the objective in (10). The requirement that five players be on the court at all times implies
∑︁Jr
  j=1 mj = 5 · 40, and because no player can play more than the full game, 0 ≤ mj ≤ 40.




                                                            20

