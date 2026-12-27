<!-- source: library/preprints/arXiv/2026/2026 - Double elimination formats for a 64-team FIFA World Cup - Renn -Costa.pdf -->
<!-- item: https://arxiv.org/abs/2607.10422 -->
<!-- authors: César Rennó-Costa -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Double elimination formats for a 64-team FIFA World Cup

                                         Double elimination formats for a 64-team FIFA World
                                                                Cup™
                                                                        César Rennó-Costa
                                            Instituto Metrópole Digital (IMD), Universidade Federal do Rio Grande do Norte
                                                                       (UFRN), Natal, RN, Brazil




                                         Abstract
arXiv:2607.10422v1 [cs.GT] 11 Jul 2026




                                         The recent expansion of the FIFA World Cup™ to 48 teams has prompted
                                         discussions regarding a potential further increase to a 64-team format. Scal-
                                         ing the traditional tournament architecture (a round-robin group stage fol-
                                         lowed by a knockout phase) to 64 teams exacerbates existing structural
                                         flaws, notably increasing the frequency of matches lacking competitive rele-
                                         vance and reducing the probability of fixtures between top-ranked contenders.
                                         This paper investigates alternative tournament designs by analyzing double-
                                         elimination structures for a 64-team mega-event. We evaluate the proposed
                                         formats based on competitive fairness, match quality, and scheduling fea-
                                         sibility. Our analysis demonstrates that a double-elimination format elimi-
                                         nates mathematically irrelevant matches and significantly increases the fre-
                                         quency of high-profile games. However, these benefits introduce complex
                                         operational constraints, including heightened scheduling complexity and an
                                         asymmetric distribution of matches per team, which require specific logisti-
                                         cal adjustments. Ultimately, our findings suggest that the continuous scaling
                                         of mega-sporting events necessitates a paradigm shift toward non-traditional
                                         tournament designs to preserve competitive integrity.


                                         1. Introduction
                                            The recent expansion of the FIFA World Cup™ to 48 teams has prompted
                                         ongoing discussions about potentially scaling the event further to a 64-team
                                         format (Rennó-Costa, 2023). However, applying the traditional tournament

                                            Email address: cesar@imd.ufrn.br (César Rennó-Costa)

architecture (a round-robin group stage followed by a knockout phase) to
64 teams exacerbates existing structural flaws. Specifically, this traditional
scaling increases the frequency of matches lacking competitive relevance, gen-
erating games where teams might already be mathematically qualified or
eliminated prior to kickoff. These "dead rubbers" severely impact the com-
petition’s integrity, as qualified teams often lack the incentive to compete
with maximum effort or may field alternative players, which can unfairly
lead to the elimination of other contenders (Csató and Gyimesi, 2026). As
comprehensively documented by Kendall and Lenten (2017), the implementa-
tion of suboptimal sports rules can systematically induce perverse incentives
that go awry, encouraging teams to behave strategically rather than com-
petitively. These concerns reflect the debates that arose during the 48-team
transition, notably when the initial proposal of 16 groups of three teams faced
severe criticism due to its intrinsic vulnerability to collusion (Guyon, 2020;
Csató, 2025). In that configuration, one team is obligatorily idle during the
final matchday, leaving them entirely at the mercy of the combined result of
their two opponents (Guyon, 2020; Rennó-Costa, 2023). Furthermore, the
traditional format naturally reduces the probability of high-stakes fixtures
between top-ranked contenders, eliminating strong teams rapidly through
high-variance single-elimination matches (Devriesere et al., 2025a).
    To address these challenges, the double-elimination format emerges as a
disruptive alternative (Rennó-Costa, 2023). By completely abolishing the
group stage in favor of a purely knockout format with a repechage bracket,
this design ensures that every match maintains a decisive character. In this
structure, a team is only eliminated from the tournament after suffering two
losses, guaranteeing that no team is eliminated after a victory and ensuring
that every single game is competitively relevant. Consequently, this struc-
tural shift effectively removes the incentives for bilateral collusion that plague
traditional round-robin stages. Furthermore, it mitigates unilateral manipu-
lative behaviors, such as "tanking"—a scenario of incentive incompatibility
where a team might effectively "win by losing," deliberately underperforming
to obtain a more favorable path in the bracket or avoid stronger opponents
(Dagaev and Sonin, 2018; Devriesere et al., 2025b).
    The operations research community has recently tackled these systemic
integrity issues through various analytical lenses. For instance, Csató and
Gyimesi (2026) explored the implementation of deliberately imbalanced groups
as an alternative framework to minimize the probability of "stakeless matches"
for elite teams, noting that these games carry a substantial reputational cost

                                       2

to the tournament’s integrity when strong teams have no incentive to win.
Conversely, Guajardo and Krumer (2024) proved that the FIFA-adopted for-
mat of 12 groups of four teams—where the top two teams and the best
third-placed teams advance—maintains critical vulnerabilities to collusion.
This system introduces a severe information asymmetry, as teams in groups
scheduled later enter the pitch knowing the exact number of points and goals
required to qualify, thus creating structural incentives to manipulate out-
comes. To counter this, they proposed complex calendar optimization and
mathematical programming to mitigate these strategic manipulation oppor-
tunities and synchronize crucial matches. Furthermore, Devriesere et al.
(2025b) developed a two-dimensional taxonomy to classify tournament ma-
nipulation, distinguishing between bilateral collusion and unilateral strategic
losses, emphasizing the need for tournament designs that are structurally
resilient to these tactics.
    Building upon these recent theoretical advancements, this paper investi-
gates alternative tournament designs by analyzing double-elimination struc-
tures specifically for a 64-team mega-event. To determine their practical
viability, we evaluate the proposed formats based on competitive fairness,
match quality, and operational logistics. This includes a thorough analysis
of scheduling feasibility, taking into account calendar lengths, required rest
days between rounds, and the maximum daily broadcast capacity, ensur-
ing that the theoretical integrity of the format aligns with the physical and
logistical constraints of a global sporting event.

2. Methods
2.1. ELO-Poisson Match Model Fitting
    Following the foundational framework established by Maher (1982) and
later expanded by Dixon and Coles (1997), the core match simulation engine
is built upon an ELO-Poisson regression model fitted using historical World
Cup data from 1994 to 2022. The model assumes that the goals scored
by Team A (GA ) and Team B (GB ) in a standard 90-minute match are
independent Poisson-distributed random variables:

                  GA ∼ Poisson(λA ),       GB ∼ Poisson(λB )               (1)

   ELO ratings have been extensively validated as robust predictors of in-
ternational football match outcomes (Hvattum and Arntzen, 2010; Lasek

                                       3

et al., 2013). Consequently, the expected goal intensities λA and λB are
modeled as functions of the ELO rating difference between the two teams
(d = ELOA − ELOB ):

                             λA = exp(β0 + β1 d) · s                         (2)

                             λB = exp(β0 − β1 d) · s                         (3)
Where β0 = 0.1183 is the baseline log-intensity of goals scored per team,
representing the baseline log-goals. β1 = 0.00223 represents the sensitivity
of goal scoring to ELO rating differences. s is a scaling factor. For regular
regulation matches, s = 1.0, which yields an expected average of 2.7 goals
per match:
                               λA + λB = 2.7                              (4)
   The parameters β0 and β1 were estimated by maximum likelihood (MLE)
using historical ELO ratings from just after the World Cup, available at
https://eloratings.net/.

2.2. Match Simulation Mechanics
Group Stage Match Outcomes (Standard Format)
    In the Standard format, group stage matches can end in a draw. The
outcome probabilities are dictated by the joint probability mass function of
the independent Poisson variables, where the probability of a Team A win is
P (GA > GB ) and a Team B win is P (GB > GA ). The probability of a draw
is calculated as:

                   ∞
                   X                                                p
  P (GA = GB ) =         P (GA = k) · P (GB = k) = e−(λA +λB ) I0 (2 λA λB ) (5)
                   k=0

    where I0 is the modified Bessel function of the first kind. Points are
awarded with 3 for a win, 1 for a draw, and 0 for a loss. At the end of
the group stage, team standings are resolved using sequential tie-breakers
starting with total points, followed by head-to-head match outcomes for two
tied teams or mini-table points for three tied teams. If teams remain tied,
the subsequent criteria applied are Goal Difference (GD), Goals Forced (GF),
and finally, the Team ELO Rating as the ultimate tie-breaker.



                                        4

Knockout & Double-Elimination Match Outcomes
   Knockout matches (and all matches in double-elimination brackets) can-
not end in a draw. Ties after 90 minutes are resolved in two phases:

Phase 1: Extra Time. If GA = GB at the end of regulation, an extra-time
period (30 minutes) is simulated. The additional goals in extra time are
modeled using the same ELO-Poisson equations, but the scaling factor s
is reduced to s = 1/3 to reflect the shorter duration (30 minutes vs. 90
minutes), yielding an average expectation of 0.9 goals:
                                                    1
                         λA,ET = exp(β0 + β1 d) ·                         (6)
                                                    3
                                                  1
                         λB,ET = exp(β0 − β1 d) ·                        (7)
                                                  3
The extra-time goals are added to the regulation goals. If one team has more
total goals, they are declared the winner.

Phase 2: Penalty Shootout. If the score remains tied after extra time, a
penalty shootout is simulated. Teams take turns shooting penalties.
    Each shot is simulated as a Bernoulli trial with a constant success prob-
ability p = 0.75, reflecting the historical average success rate of penalties
in elite international competitions (Apesteguia and Palacios-Huerta, 2010).
The shootout follows standard FIFA rules (best of 5 kicks, followed by sudden
death if tied).

2.3. Probabilistic ELO Seeding Generation
    To ensure that the tournament simulations are robust to specific ELO
rating initializations, we implemented a generative ELO seeding model based
on the historical distribution of World Cup teams after 1990:
  1. Top 12 Teams (Ranks 1 to 12): For each rank r ∈ [1, 12], we fitted
     independent normal distributions N (µr , σr ) to the ELO ratings occu-
     pying that position across all historical World Cups from 1994 to 2022.
     The generated values are sorted in descending order:

                              E1 ≥ E2 ≥ · · · ≥ E12                       (8)




                                     5

  2. Bottom 52 Teams (Ranks 13 to 64): Modeled using a normal distribu-
     tion derived from the remaining 52 teams in the current 64-team ELO
     ratings vector:

                       E13...64 ∼ N (µ = 1733.46, σ = 86.74)              (9)

     Rejection sampling is applied to enforce the constraint that no team in
     the bottom 52 exceeds the ELO rating of the 12th team:

                             Er ≤ E12    ∀r ∈ [13, 64]                  (10)

2.4. Tournament Formats Simulated
    For each simulation run, we execute the championship 10,000 times across
five formats:

   • Standard: Group stage (16 groups of 4) → Top 2 advance → Single-
     elimination bracket from the Round of 32.

   • DElm R32: Double-elimination block stage of 8 blocks → Winners (2-
     0) and runners-up (2-1) advance → Single-elimination from the Round
     of 32.

   • DElm R16: Double-elimination block stage of 8 blocks → Undefeated
     (3-0) and 1-defeat (3-1/2-1) teams advance → Single-elimination from
     the Round of 16.

   • DElm QF: Double-elimination bracket → Transition to single-elimination
     from the Quarterfinals.

   • DElm SF: Double-elimination bracket → Transition to single-elimination
     from the Semifinals/Final.

2.5. Comparative Analysis Metrics
    To measure the entertainment and quality of the games played, two met-
rics are evaluated for every match simulated. The first is the ELO Difference
(|ELOA −ELOB |), which measures competitiveness, where a lower difference
implies a more competitive and balanced match. The second metric is the
Interest Score (I), defined as:

               I = (ELOA + ELOB ) − 2 · |ELOA − ELOB |                  (11)

                                     6

    This score rewards matchups between strong teams by favoring a high sum
of ELOs while penalizing lopsided matches characterized by a large ELO dif-
ference. Furthermore, a “high-stakes game” is defined as any match between
two teams in the Top 8 ELO ratings of the tournament, ranging from the
strongest to the eighth strongest. For these games, we compute both the av-
erage number of high-stakes matches per tournament and the exact frequency
distribution, or probability mass function, across all 10,000 simulation runs.
We also track the survival rate of Tier 1 teams, defined as the top 8 seedings,
at each stage of the tournament, including the Group Stage, Round of 32,
Round of 16, Quarterfinals, Semifinals, Final Four, and Champion. Finally,
champion quality metrics are evaluated by computing the champion proba-
bility by seeding rank, which demonstrates the win probability percentage
for seeding positions first through tenth.

Logistical Durations
    Tournament durations are computed by placing matches into daily slots.
The total calendar length in days is defined as a function of the minimum rest
period required for any team between rounds (tested at 3 and 4 days) and
the tournament’s matches per day capacity, which represents the maximum
number of games broadcasted daily (tested from 3 up to 10). This duration
is calculated using the following formula:
                               X  Mr           
                       D=                    +R −R                       (12)
                             r∈Rounds
                                         C

where Mr is the number of matches in round r, C is the daily capacity, and
R represents the number of rest days.

3. Results
3.1. ELO-Poisson Model Fit
    The log-linear Poisson model fitted on historical World Cup match data
post-1994 yielded a baseline goal log-intensity parameter β0 = 0.1183 and an
ELO rating sensitivity coefficient β1 = 0.00223. Under this model, a matchup
between two equally rated teams (d = 0) results in an expected goal intensity
λA = λB ≈ 1.126 goals per team, translating to an expected 2.25 goals
scored per 90-minute regulation match (before tournament-specific capacity
scalings are applied). To evaluate the predictive calibration of the model, we

                                      7

Figure 1: ELO-Poisson Model Fit and Empirical Verification. Goodness-of-fit comparison
demonstrating the alignment between the theoretical win, draw, and loss probabilities
projected by the ELO-Poisson model (solid lines) and the empirical frequencies observed in
World Cup matches since 1994 (scatter points). The empirical data points represent match
outcome rates binned into 100-unit ELO rating-difference intervals. Green, orange, and
red denote win, draw, and loss rates/probabilities, respectively, showing strong structural
calibration across the entire spectrum of ELO differentials.


compared the theoretical match outcome probabilities (win, draw, and loss)
derived from the joint Poisson distribution with the empirical frequencies,
binned into 100-point ELO rating-difference intervals (Figure 1). As the ELO
difference (ELOA − ELOB ) increases, the theoretical probability of a Team
A win rises monotonically towards 1.0, while the probability of a Team A
loss drops asymptotically to 0.0, and the probability of a draw peaks at ELO
parity before flattening out in both directions. The empirical match outcomes
closely follow these theoretical curves across all bins, confirming that ELO
rating differences under a Poisson distribution provide a highly calibrated
and statistically sound framework for simulating competitive international
football matches.

3.2. Competitive Fairness
    To evaluate the mathematical meritocracy of each tournament design, we
analyzed the championship win probability as a function of the initial seeding
rank position across 10,000 simulations (Figure 2). In the Standard format,


                                            8

Figure 2: Championship Win Probability by Seeding Rank Position. Title prob-
ability (%) plotted across the top 10 initial ELO seeding positions (from 1st to 10th)
across 10,000 simulation runs for each of the five tournament formats. The line markers
show that double-elimination formats (specifically DElm SF) increase the win probability
of top favorites while reducing the chances of lower-ranked underdogs, thereby making the
tournament more meritocratic.


the absolute favorite team (Strongest, Rank 1) has a title probability of ap-
proximately 29.4%, reflecting the high variance and vulnerability inherent in
single-elimination knockout rounds. Under double-elimination formats, this
probability increases significantly in proportion to the depth of the safety
net, peaking at approximately 35.0% in the DElm SF format. Conversely, the
title probabilities of lower-ranked teams and underdogs are systematically
suppressed in the double-elimination systems compared to the Standard for-
mat. This divergence confirms that double-elimination structures act as ef-
fective filters against random variance and "flukes," significantly increasing
the probability that the tournament crowning aligns with ELO-based team
merit.
    We further assessed the durability of the tournament favorites by ana-
lyzing the stage-by-stage survival curves of Tier 1 teams (Figure 3). Tier 1
comprises the top 8 teams in the ELO vector (ranging from the Strongest
to the 8th Strongest), representing the elite contenders entering the com-
petition. In the Standard format, Tier 1 survival rates decay rapidly once

                                           9

Figure 3: Survival Rate of Tier 1 Favorites by Stage. Stage-by-stage survival
rate (%) of Tier 1 teams (defined as the top 8 seeded teams) across the seven primary
tournament stages. The curves illustrate the comparative effectiveness of the double-
elimination safety net in formats such as DElm SF and DElm QF, keeping top-tier contenders
alive significantly longer than in the Standard single-elimination bracket.


the tournament transitions to the single-elimination Round of 32, as even
top-tier teams face high-variance elimination in single-match knockouts. Un-
der double-elimination designs—particularly DElm SF and DElm QF—Tier 1
teams show significantly higher survival rates through the middle and late
stages of the tournament (such as the Round of 16 and Quarterfinals). The
second-chance bracket serves as an effective safety net, protecting elite teams
from premature elimination due to single-match upsets and ensuring a higher
density of strong matchups in the final rounds.

3.3. Interesting matches
    We analyzed the structural composition of matches in each tournament
design to evaluate the total number of games played and the proportion of
high-value elimination matches (Figure 4). In all double-elimination formats
(DElm R32, DElm R16, DElm QF, and DElm SF), there are exactly 63 elimina-
tion matches, as 64 teams enter the competition and only 1 wins, requiring
exactly 63 matches that directly eliminate a team from the tournament. In
contrast, the Standard format contains only 31 elimination matches, as 32

                                           10

teams are eliminated simultaneously at the end of the round-robin group
stage. Furthermore, the Standard format features 96 group stage matches,
of which approximately 13.2 matches are of low interest (where one team is al-
ready mathematically qualified or eliminated) and 2.0 matches are completely
useless (where both teams have already qualified or been eliminated prior
to kickoff). The double-elimination designs eliminate these useless "dead
rubber" matches entirely. The total number of matches in the tournament
is lowest in DElm R32 (111 matches) and rises to 125 matches in DElm SF,
which remains lower than the Standard format (127 matches). This indicates
that double-elimination formats achieve a significantly higher proportion of
high-value elimination matches without increasing the overall match volume.




Figure 4: Composition of Matches by Value and Stake. A stacked bar chart compar-
ing the average number of matches and their respective categories across the five tourna-
ment formats. Red segments represent direct elimination matches (where the losing team
is immediately eliminated from the tournament). Green segments denote high-interest,
non-elimination matches. For the Standard format, orange and grey segments highlight
low-interest and useless matches occurring in the group stage. Double-elimination formats
maximize the number of high-stakes elimination games (63 matches vs. 31 matches in the
Standard format) while maintaining a lower total match volume.

    To evaluate the overall competitiveness of the matches played under each
format, we analyzed the probability density of the absolute ELO rating dif-
ference between competing teams (Figure 5a, left panel). A lower ELO differ-
ence indicates a more balanced, highly competitive match. The kernel den-

                                           11

sity estimation (KDE) shows that the double-elimination formats (DElm R32,
DElm R16, DElm QF, and DElm SF) exhibit distributions with peaks shifted
toward lower ELO differences compared to the Standard format. This struc-
tural shift is driven by the bracket organization of double elimination, which
dynamically matches teams with similar records (winners vs. winners and
losers vs. losers) in the block and bracket stages. Consequently, the double-
elimination formats systematically produce matches that are more balanced
and competitive on average than the group-stage format.
    We further assessed the overall quality and viewer appeal of the matches
using the Match Appeal (Interest Score) metric, which rewards matchups
between high-ELO teams and heavily penalizes large ELO imbalances (Fig-
ure 5b, right panel). The KDE distribution of interest scores reveals that
double-elimination formats—particularly DElm SF and DElm QF—display dis-
tributions that are significantly shifted to the right, showing a higher fre-
quency of high-scoring, high-interest matchups. Standard group-stage tour-
naments, by contrast, exhibit a flatter distribution with a much higher den-
sity of low-interest games. By channeling winning teams into progressive
brackets, double-elimination formats guarantee that the highest-performing,
most appealing matchups occur with greater frequency, while minimizing
lopsided games between mismatched opponents.
    Finally, we analyzed the occurrence of "top games," defined as high-stakes
matchups between two teams from the Top 8 ELO ratings of the tournament
(Figure 6). The five-panel frequency distribution illustrates a clear increase
in the number of these elite matchups as the double-elimination safety net
is expanded. The average number of top games per tournament rises from
3.93 in the Standard format to 4.05 in DElm R32, 4.18 in DElm R16, 5.86
in DElm QF, and peaks at 6.97 in DElm SF. In the Standard format, the
distribution is narrow and rarely exceeds 6 top matches. In contrast, the
DElm SF distribution is significantly broader and shifted to the right, showing
that it is very common to have 7, 8, or even 9 matches between Top-8 teams.
This indicates that double-elimination formats not only protect favorites from
early exits but also generate significantly more high-profile games between
the tournament’s strongest contenders.

3.4. Matches Played per Team and Champion Workload
    To analyze the relationship between a team’s strength and their match
workload, we evaluated the average number of games played per team as a
function of their ELO rating (Figure 7). In the Standard format, all teams

                                      12

Figure 5: Analysis of Match Competitiveness and Appeal. Comparative kernel
density estimation (KDE) distributions showing (a) the absolute ELO rating difference be-
tween competing teams (left panel) and (b) the Match Appeal Interest Score (right panel)
across all simulated matches for each of the five tournament formats. Double-elimination
formats yield tighter ELO differences (higher competitiveness) and a rightward-shifted
distribution of interest scores (greater match appeal) compared to the Standard format.




Figure 6: Frequency Distribution of High-Stakes Top Games. Side-by-side five-
panel frequency distribution showing the percentage of tournaments (Y-axis) that feature
a given number of matchups between two Top-8 ELO teams (X-axis). The red dashed ver-
tical line indicates the mathematical mean of each format, showing a progressive increase
in elite matches from the Standard format (3.93) up to the DElm SF format (6.97).




                                           13

are guaranteed a minimum of 3 matches in the group stage. Stronger teams
advance further into the single-elimination bracket, resulting in a slight pos-
itive slope where average matches range from 3.0 (for the weakest teams) to
approximately 5.5 (for the favorites). In contrast, all double-elimination for-
mats exhibit a much steeper, highly correlated positive relationship. Weaker
teams (lower ELO ratings) are eliminated quickly, playing an average of only
2.0 to 2.5 matches. Conversely, the strongest teams (high ELO ratings)
survive much longer, playing an average of 6.0 to 8.0 matches. This demon-
strates that double-elimination formats optimize match allocation: they re-
duce meaningless, low-stakes games for weaker teams while increasing the
playing time and exposure of the tournament’s strongest contenders.




Figure 7: Average Matches Played per Team vs. ELO Rating. Scatter plot showing
the average number of matches played by each of the 64 teams as a function of their
ELO rating across 10,000 simulations. Double-elimination formats show a steep positive
correlation, ensuring that weaker teams are eliminated early (playing only 2 matches)
while stronger teams play more matches, whereas the Standard format guarantees a flat
minimum of 3 games for all teams.

   We also investigated the tournament workload of the eventual winner
by plotting the distribution of matches played by the champion (Figure 8).
In the Standard format, the champion always plays exactly 7 matches (3
group stage and 4 single-elimination knockout matches) with zero variance.

                                         14

For the double-elimination formats, the champion’s workload becomes a dis-
crete probability distribution that depends on whether they suffered a defeat
during the double-elimination phases. Under DElm R32, the champion plays
either 7 or 8 matches. Under DElm R16, the workload ranges from 7 to 9
matches. For the deeper double-elimination formats, the workload shifts fur-
ther: the champion plays between 7 and 10 matches in DElm QF, and between
8 and 11 matches in DElm SF. This indicates that while double-elimination
formats increase the potential match workload for the winner, the maximum
workload remains well within physically viable limits (peaking at 11 games
in the most extreme double-elimination path).




Figure 8: Distribution of Matches Played by the Champion. Frequency distribution
of the total number of matches played by the tournament winner. The Standard format is
fixed at exactly 7 matches, whereas the double-elimination formats show varying workloads
depending on the path taken (undefeated vs. loser-bracket runs), peaking at 11 matches
in the pure double-elimination format (DElm SF).


3.5. Tournament Logistical Durations and Calendar Constraints
    To evaluate the scheduling feasibility of each format, we calculated the
total calendar duration in days under different logistical constraints, varying
the minimum rest period between rounds (3 vs. 4 days) and the maximum
matches broadcasted per day (3 up to 10 matches/day) (Figure 9). The
lines demonstrate a clear logarithmic relationship representing diminishing

                                           15

returns: increasing daily matches from 3 to 5 significantly reduces the tour-
nament calendar (e.g., in the 3-day rest configuration, DElm SF drops from
73 to 57 days), whereas increasing capacity from 6 to 10 matches/day yields
very minor calendar savings. Due to its reduced number of rounds (8), the
DElm R32 format is consistently the shortest, requiring only 37 days (under 3
rest days, 8 matches/day). Conversely, the pure double-elimination DElm SF
format (which features 10 rounds) is the longest, but remains highly viable,
requiring just 46 days under the same 3-day rest and 8 matches/day con-
figuration. This confirms that all double-elimination formats are logistically
practical for international scheduling, fitting comfortably within a 40-to-55-
day window when daily broadcast capacity is optimized.




Figure 9: Tournament Duration in Calendar Days vs. Matches per Day Capac-
ity. A two-panel line chart comparing the total calendar duration of the five tournament
formats under a 3-day rest period (left panel) and a 4-day rest period (right panel). The
X-axis represents the daily match broadcast capacity (ranging from 3 to 10 matches per
day). The markers show that all formats exhibit diminishing returns as matches per day
increase, with DElm R32 representing the most compact design and DElm SF the longest.



4. Discussion
   The comprehensive analysis of tournament structures for a 64-team mega-
event demonstrates that the double-elimination format successfully resolves
the primary structural deficiencies inherent in the traditional group stage
model. Most notably, the simulations confirm that the double-elimination
architecture entirely eliminates mathematically irrelevant matches, or "dead

                                           16

rubbers," guaranteeing that every fixture maintains absolute competitive
relevance. Concurrently, this format significantly increases the frequency
of high-profile games between the tournament’s strongest contenders. By
dynamically matching teams with similar win-loss records and providing a
safety net for top-tier teams against early, high-variance upsets, the double-
elimination design ensures a much higher density of elite, high-stakes matchups
throughout the competition.
     These empirical results hold significant theoretical implications for tour-
nament integrity when contextualized within the broader literature on oper-
ations research in sports. As argued by Csató (2021), applying Operations
Research is fundamental to formulating robust sports rules and improving the
structural integrity of events of the FIFA World Cup’s magnitude. According
to the systematic review conducted by Devriesere et al. (2025a), tournament
designs must be evaluated across the critical dimensions of efficacy, justice,
and attractiveness. The mathematical definition of "efficacy"—specifically a
system’s capacity to correctly rank competitors according to their true la-
tent strengths—is a cornerstone of modern tournament evaluation (Sziklai
et al., 2022). In this framework, Stanton and Williams (2013) provide direct
mathematical backing for the double-elimination format, demonstrating its
structural superiority in maximizing justice and efficacy while neutralizing
the random factors that often distort standard single-elimination outcomes.
     Furthermore, this structural efficacy directly translates into a robust re-
silience against strategic manipulation. Applying the two-dimensional ma-
nipulation taxonomy proposed by Devriesere et al. (2025b), the double-
elimination format effectively neutralizes opportunities for bilateral collu-
sion. Because the tournament relies entirely on continuous knockout brack-
ets where every match strictly dictates survival or bracket placement, teams
cannot cooperatively engineer mutually beneficial outcomes, removing the
vulnerability inherent in traditional round-robin group stages (Guajardo and
Krumer, 2024; Csató, 2025).
     Despite these theoretical advantages, it is essential to candidly address
the primary limitation of the double-elimination format: the inherent con-
tradiction between mathematical efficacy and logistical planning viability.
As highlighted by Kendall et al. (2010), sports scheduling encompasses im-
mense complexity, particularly when optimizing calendars against rigid travel
restrictions and venue availability. The dynamic nature of the repechage
bracket introduces complex operational constraints and heightened schedul-
ing complexity. Specifically, the unpredictable geographical paths for teams

                                      17

entering the losers’ bracket complicate travel planning for fans and the man-
agement of visas and border crossings for tournament organizers. However,
this logistical burden is partially offset by the clear predictability of the main
bracket, as winning teams know their exact path to the final from their very
first game. This deterministic scheduling for successful teams is arguably
easier to manage than the chaotic and asymmetrical pathways generated by
the current FIFA format, which relies heavily on the uncertain qualification
of the best third-placed teams.
    Another critical trade-off involves the athlete workload and the highly
asymmetric distribution of matches per team. While the format success-
fully reduces meaningless games for weaker teams, squads navigating the
repechage bracket face a significant physical overload. A team suffering an
early defeat might need to play up to nine or eleven matches to secure the
championship. As physiologically demonstrated by Laux et al. (2015), failing
to maintain a proper recovery-stress balance significantly elevates injury risks
among professional football players. This extreme match volume risks in-
ducing severe fatigue or even strategic underperformance (tanking) as teams
attempt to manage physical exhaustion. Consequently, implementing this
format requires specific logistical adjustments, such as optimizing rest in-
tervals and restricting extra time exclusively to the final stages, to protect
player health and maintain match quality.
    The success of this format is also heavily dependent on second-order ef-
fects, particularly the chain of integrity originating from the qualification
phases. As demonstrated by Csató et al. (2025), the efficacy of the final
tournament is strictly conditioned by the relative quality and merit of its
participants. If the expansion to 64 teams relies on arbitrary political quotas
rather than empirical sporting merit, the resulting skill disparity will rapidly
polarize the double-elimination bracket. This artificial disparity would in-
evitably lead to excessively unbalanced early matches, undermining the for-
mat’s core objective of producing highly competitive fixtures.
    The expansion of the FIFA World Cup™ to 64 teams introduces profound
economic pressures that extend beyond tournament logistics to the broader
cultural ecosystem. The increased scale places significant financial burdens
on fans through higher travel costs, extended accommodations, and inflated
secondary markets. This economic strain is also evident in related cultural
phenomena. For instance, Alvarenga et al. (2026) demonstrated that the
tournament’s expansion to a massive 980-item sticker album creates a costly
collective-action dilemma. Their simulations reveal a structural parallel to

                                       18

tournament design: just as inflexible trading norms exacerbate financial in-
efficiencies and severely penalize the least fortunate collectors, rigid legacy
tournament formats trap teams in irrelevant matches and punish early up-
sets. In both scaled systems, adopting adaptable frameworks (such as altru-
istic trading networks or double-elimination brackets) is essential to optimize
collective efficiency and mitigate systemic costs.
    Ultimately, as mega-sporting events continue to expand in scale, relying
on incrementally modified versions of legacy structures is no longer sustain-
able. This reality is already prompting structural revolutions in other elite
competitions, such as the UEFA Champions League’s recent transition from
traditional round-robin groups to a single-league format designed specifically
to evaluate and maintain competitiveness (Devriesere et al., 2026). In this
same vein, the continuous scaling of the FIFA World Cup™ necessitates a
paradigm shift toward non-traditional tournament designs to preserve com-
petitive integrity and ensure the event remains a true test of global sporting
merit.

5. Acknowledgement
   This research was supported by the High Performance Computing Center
at UFRN (NPAD/UFRN), INCT NeuroComp, CNPq, Itaú ICTi, CAPES
and UFRN/PROPESQ.

References
Alvarenga, L.F., Costa, C.A., Rennó-Costa, C., 2026.           The
  power of altruism in sticker economics:          Generosity mini-
  mizes collective costs and overprotective norms fuel ineffi-
  ciency.       URL: https://doi.org/10.48550/arXiv.2606.10330,
  doi:10.48550/arXiv.2606.10330, arXiv:2606.10330.

Apesteguia, J., Palacios-Huerta, I., 2010. Psychological pressure in com-
 petitive environments: Evidence from a randomized natural experiment.
 American Economic Review 100, 2548–2564. doi:10.1257/aer.100.5.2548.

Csató, L., 2021. Tournament Design: How Operations Research Can Improve
  Sports Rules. 1st ed., Palgrave Macmillan, Cham, Switzerland.



                                      19

Csató, L., 2025. On head-to-head results as tie-breaker and consequent op-
  portunities for collusion. IMA Journal of Management Mathematics 36,
  215–230. doi:10.1093/imaman/dpae016.

Csató, L., Gyimesi, A., 2026. Increasing competitiveness by imbalanced
  groups: The example of the 48-team fifa world cup. European Journal of
  Operational Research 332, 868–879. doi:10.1016/j.ejor.2025.11.025.

Csató, L., Kiss, L.M., Szádoczki, Z., 2025. The allocation of FIFA world
  cup slots based on the ranking of confederations. Annals of Operations
  Research 344, 153–173. doi:10.1007/s10479-024-06091-5.

Dagaev, D., Sonin, K., 2018. Winning by losing: Incentive incompatibil-
 ity in multiple qualifiers. Journal of Sports Economics 19, 1122–1146.
 doi:10.1177/1527002517704022.

Devriesere, K., Csató, L., Goossens, D., 2025a. Tournament design: A review
  from an operational research perspective. European Journal of Operational
  Research 324, 1–21. doi:10.1016/j.ejor.2024.10.044.

Devriesere, K., Goossens, D., Spieksma, F., 2026. From groups to a single
  league: evaluating competitiveness in the UEFA champions league. Journal
  of Quantitative Analysis in Sports doi:10.1515/jqas-2025-0128.

Devriesere, K., Goossens, D., Willem, A., 2025b. Manipulation unraveled:
  A new framework to analyze the impact of tournament design on manip-
  ulation opportunities. International Journal of Sports Science & Coaching
  doi:10.1177/17479541251339972.

Dixon, M.J., Coles, S.G., 1997. Modelling association football scores and
  inefficiencies in the football betting market. Journal of the Royal Statisti-
  cal Society: Series C (Applied Statistics) 46, 265–280. doi:10.1111/1467-
  9876.00065.

Guajardo, M., Krumer, A., 2024. Tournament design for a FIFA world cup
 with 12 four-team groups: Every win matters, in: Breuer, M., Forrest,
 D. (Eds.), The Palgrave Handbook on the Economics of Manipulation in
 Sport. Springer, pp. 207–230. doi:10.1007/978-3-031-63581-6_11.

Guyon, J., 2020. Risk of collusion: Will groups of 3 ruin the FIFA world
 cup? Journal of Sports Analytics 6, 1–21. doi:10.3233/JSA-200414.

                                      20

Hvattum, L.M., Arntzen, H., 2010. Using elo ratings for match result pre-
  diction in association football. International Journal of Forecasting 26,
  460–470. doi:10.1016/j.ijforecast.2009.10.002.

Kendall, G., Knust, S., Ribeiro, C.C., Urrutia, S., 2010. Scheduling in sports:
  An annotated bibliography. Computers & Operations Research 37, 1–19.
  doi:10.1016/j.cor.2009.05.013.

Kendall, G., Lenten, L.J.A., 2017. When sports rules go awry. European
  Journal of Operational Research 257, 377–394.

Lasek, J., Szlávik, Z., Bhulai, S., 2013. The predictive power of ranking
  systems in association football. International Journal of Applied Pattern
  Recognition 1, 27–46. doi:10.1504/IJAPR.2013.052339.

Laux, P., Krumm, B., Diers, M., Flor, H., 2015. Recovery-stress balance and
  injury risk in professional football players: a prospective study. Journal of
  Sports Sciences 33, 2140–2148. doi:10.1080/02640414.2015.1064538.

Maher, M.J., 1982. Modelling association football scores. Statistica Neer-
 landica 36, 109–118. doi:10.1111/j.1467-9574.1982.tb00782.x.

Rennó-Costa, C., 2023.           A      double-elimination format for a
  48-team FIFA world cup.               arXiv preprint arXiv:2301.03411.
  doi:10.48550/arXiv.2301.03411.

Stanton, I., Williams, V.V., 2013. The structure, efficacy, and manipulation
  of double-elimination tournaments. Journal of Quantitative Analysis in
  Sports 9, 319–335. doi:10.1515/jqas-2012-0055.

Sziklai, B.R., Biró, P., Csató, L., 2022.     The efficacy of tour-
  nament designs.      Computers & Operations Research 144, 105821.
  doi:10.1016/j.cor.2022.105821.




                                      21
