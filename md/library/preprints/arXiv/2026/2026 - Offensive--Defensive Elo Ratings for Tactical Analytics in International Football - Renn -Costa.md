<!-- source: library/preprints/arXiv/2026/2026 - Offensive--Defensive Elo Ratings for Tactical Analytics in International Football - Renn -Costa.pdf -->
<!-- item: https://arxiv.org/abs/2612.25619 -->
<!-- authors: César Rennó-Costa -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Offensive--Defensive Elo Ratings for Tactical Analytics in International Football

                                           Offensive–Defensive Elo Ratings for Tactical Analytics
                                                         in International Football
                                                                                César Rennó-Costaa

                                                                               17th December 2026
arXiv:2612.25619v1 [stat.AP] 15 Dec 2026




                                                                                       Abstract
                                                 Standard Elo ratings summarize a football team with a single number, which works
                                                 well for leaderboards and seeding but hides how teams play. Two equally rated
                                                 sides can look very different on the pitch, one relying on attacking volume and the
                                                 other on defensive organization. This paper introduces a two-dimensional offensive–
                                                 defensive Elo model (2EloOD) that updates attacking output and defensive solidity
                                                 separately through closed-form goal-residual exchanges across 49,520 international
                                                 matches from 1872 to 2026. Normalizing both dimensions against contemporary
                                                 elite peers places squads from different decades on the same tactical scale. Applied
                                                 to 76 years of modern international football, the model tests the widely discussed
                                                 1982 World Cup turning point: Italy’s victory over Brazil in Barcelona marked
                                                 the start of a 28-year defensive shift across both World Cup champions and the
                                                 World Top-20 before elite play returned to its pre-1982 balance after 2011. At the
                                                 same time, the data separate Brazil’s sharp absolute defensive tightening after 1982
                                                 from its later peer-relative defensive shift. The framework also maps multi-decade
                                                 national identities, tracks tactical changes inside single federations, and quantifies
                                                 the underdog effect in Paraguay’s 2026 World Cup upset over Germany and across
                                                 4,035 competitive underdog matches.
                                                 Keywords: sports analytics; Elo rating; offensive and defensive modeling; tactical
                                                 evolution; 1982 World Cup; underdog strategy




                                             a
                                               E-mail: cesar@imd.ufrn.br
                                           Universidade Federal do Rio Grande do Norte, Instituto Metrópole Digital, Natal-RN, Brazil
1     Introduction
Scalar rating systems such as the official FIFA World Ranking (FIFA, 2018) and World
Football Elo Ratings (eloratings.net) (Lasek et al., 2013; Gásquez and Royuela, 2016)
dominate international football governance because one number immediately supports pub-
lic leaderboards, tournament seeding pots, confederation slot allocations, and evaluations of
competition formats (Csató, 2021; Rennó-Costa, 2023; Csató et al., 2025; Devriesere et al.,
2025; Rennó-Costa, 2026). Compressing a team into a single scalar, however, discards how
it plays. Two national teams of equal overall strength can rely on opposite styles: one may
pair a strong attack with an open defense in high-scoring games, whereas another relies on
compact defense and wins low-scoring matches by narrow margins. A single rating treats
both sides as identical, so it cannot tell whether elite football has become more defensive
over time, separate tactical shifts inside the same federation, or measure how contrasting
styles affect underdog upsets.
     Separating team strength into attacking and defensive components is well established
in static and dynamic bivariate Poisson and state-space models (Maher, 1982; Dixon and
Coles, 1997; Karlis and Ntzoufras, 2003; Ley et al., 2019; Gorgi et al., 2023). Dynamic
state-space approaches estimate time-varying attack and defense paths by maximum
likelihood, Kalman filtering, or sequential Monte Carlo, which suits dense domestic leagues
but requires global iterative re-estimation across the whole match network. Recursive
Elo updates work differently: updating two zero-sum ratings after each fixture runs in
𝑂(1) time per match, keeps every adjustment traceable to realized scorelines, and remains
stable across 154 years of sparse cross-confederation fixtures where teams from different
continents meet rarely (Gerken et al., 2026).
     This paper presents a two-dimensional offensive–defensive Elo model (2EloOD) designed
for historical and tactical analysis of international football. The model updates separate
attacking and defensive ratings through zero-sum goal-residual exchanges, combining
competition-tier weights, capped goal-margin scaling, and causal annual home-advantage
updates. Normalizing both dimensions against contemporary elite peers places squads from
1950 to 2026 on a common inflation-free scale, while pairing the ratings with a bivariate
Dixon–Coles scoreline model allows matchup probability and counterfactual calculations.
Using this framework, the paper examines how FIFA World Cup champions shifted across
tactical eras, tests the 1982 turning point following Italy’s win over Brazil across both
global elite football and Brazil’s own trajectory, traces long-term national profiles and
generational changes among World Cup winners, and measures how tactical orientation
affects underdogs in modern knockout upsets and competitive fixtures.


2     Methodology
This section defines the historical match dataset, the two-dimensional offensive–defensive
Elo model, its coupling to bivariate Dixon–Coles scoreline probabilities for matchup
analysis, and the cross-era normalization used to compare squads across seven decades.

2.1    Historical Match Dataset
This analysis uses the public international men’s football archive of 49,520 matches played
between 30 November 1872 and 19 July 2026 (Jürisoo, 2026). Each record provides
the match date, competing national teams, full-time goals scored (𝑔𝐴 , 𝑔𝐵 ), neutral-venue

                                             2
indicator, and tournament category spanning international friendlies, minor and regional
tournaments, FIFA World Cup and continental qualifiers, continental championship finals,
and FIFA World Cup final tournaments. Every team’s offensive and defensive ratings
are initialized uniformly at 1,500 points in 1872 and propagated chronologically match-
by-match so that pre-match ratings at any date depend strictly on earlier fixtures. All
tactical and historical analyses focus on the post-1949 modern era (1950–2026, 𝑁 = 46,182
matches), covering all 20 FIFA World Cup editions since the resumption of international
competition after the Second World War.

2.2    Two-Dimensional Goal-Residual Elo Model
Instead of assigning each team a single overall strength, the 2EloOD model represents
                                                                          (𝑡)    (𝑡)    (𝑡)
national team 𝑖 at match time 𝑡 by a two-dimensional state vector R𝑖 = [𝑅Off,𝑖 , 𝑅Def,𝑖 ]⊤ ,
         (𝑡)                                                          (𝑡)
where 𝑅Off,𝑖 measures attacking goal-generation capacity and 𝑅Def,𝑖 measures defensive
goal-prevention solidity. Higher values in both components denote stronger performance
(higher attacking output and stronger defensive resistance).
    For a match between home team 𝐴 and away team 𝐵, expected goal scoring rates 𝜇          ^𝐴
and 𝜇^𝐵 depend on the asymmetric matchup between each side’s attack and its opponent’s
defense, scaled relative to the historical international baseline 𝜇base = 1.35 goals per team:
                                               (︁                    )︁
                                                     (𝑡)     (𝑡)
                                                    𝑅Off,𝐴 −𝑅Def,𝐵 +ℎ𝑚 /𝐷OD
                             ^𝐴 = 𝜇base · 10
                             𝜇                                                ,                    (1)
                                               (︁                    )︁
                                                     (𝑡)     (𝑡)
                                                    𝑅Off,𝐵 −𝑅Def,𝐴 −ℎ𝑚 /𝐷OD
                             ^𝐵 = 𝜇base · 10
                             𝜇                                                ,                    (2)

where 𝐷OD is the goal-expectation scale divisor and ℎ𝑚 = 𝐻𝑦OD for non-neutral fixtures
(ℎ𝑚 = 0 on neutral ground). To keep extreme mismatches numerically stable, exponents
are bounded to [−3, 3] and expected goal rates to [0.01, 15.0]. Home advantage enters
symmetrically by raising the home team’s expected scoring rate and lowering the away
team’s expected scoring rate by the same offset ℎ𝑚 .
   After observing the realized scoreline (𝑔𝐴 , 𝑔𝐵 ), offensive and defensive ratings are
updated via two independent zero-sum goal-residual exchanges pairing home attack with
away defense and away attack with home defense:
        (𝑡+1)     (𝑡)        (𝑚)                            (𝑡+1)     (𝑡)         (𝑚)
       𝑅Off,𝐴 = 𝑅Off,𝐴 + 𝐾eff · (𝑔𝐴 − 𝜇
                                      ^𝐴 ) ,               𝑅Def,𝐵 = 𝑅Def,𝐵 + 𝐾eff · (^
                                                                                     𝜇𝐴 − 𝑔𝐴 ) ,   (3)
        (𝑡+1)    (𝑡)      (𝑚)                               (𝑡+1)    (𝑡)      (𝑚)
       𝑅Off,𝐵 = 𝑅Off,𝐵 + 𝐾eff · (𝑔𝐵 − 𝜇
                                      ^𝐵 ) ,               𝑅Def,𝐴 = 𝑅Def,𝐴 + 𝐾eff · (^
                                                                                     𝜇𝐵 − 𝑔𝐵 ) .   (4)

Because Δ𝑅Off,𝐴 + Δ𝑅Def,𝐵 = 0 and Δ𝑅Off,𝐵 + Δ𝑅Def,𝐴 = 0, the sum of all offensive and
defensive ratings across the international match network is strictly conserved after every
fixture, preventing unbounded rating inflation over 154 years. Whenever team 𝐴 scores
more goals than expected against team 𝐵’s defense (𝑔𝐴 > 𝜇         ^𝐴 ), team 𝐴’s offensive rating
rises by the exact amount that team 𝐵’s defensive rating falls.
                                  (𝑚)
    The effective update step 𝐾eff = 𝐾tier · 𝐺(𝑁eff ) combines a monotonic competition-
tier weight 𝐾tier ∈ {𝐾friendly , 𝐾minor , 𝐾qual , 𝐾major , 𝐾WC } with a non-linear goal-margin
multiplier 𝐺(𝑁eff ):
                                   ⎧
                                   ⎨1,
                                   ⎪
                                   ⎪                           if 𝑁eff ≤ 1;
                        𝐺(𝑁eff ) = 𝐺2 ,                        if 𝑁eff = 2;                        (5)
                                  ⎪
                                  ⎪
                                  ⎩
                                    𝑎margin + 𝑏margin · 𝑁eff , if 𝑁eff ≥ 3;

                                                      3
Table 1: Model specification listing 2EloOD rating parameters alongside fitted
    bivariate Dixon–Coles scoreline coefficients. Left panel reports the rating
parameters governing Eqs. (1)–(7) (with fixed 𝐻0OD = 100, 𝜇base = 1.35, and margin cap
   𝐶 = 3); right panel lists the maximum-likelihood bivariate Dixon–Coles regression
                           coefficients governing Eqs. (9)–(11).

            2EloOD Rating Parameters                                Bivariate Dixon–Coles Coefficients
 Parameter                             Value                  Regression Term            Home (𝜆)    Away (𝜇)
 𝐾friendly / 𝐾minor                 24.48 / 24.49             Intercept (𝛽0 )            +0.5044      −0.0095
 𝐾qual / 𝐾major                     24.49 / 29.54             Δ̃𝑟off (𝛽off )             +0.4326      −0.0965
 𝐾WC                                    35.32                 Δ̃𝑟def (𝛽def )             −0.0859      +0.4573
 𝐻0OD (1872) / 𝐾𝐻   OD
                                    100.00 / 4.00             Neutral (𝑁𝑚 , 𝛽neutral )   −0.1418      +0.2696
 𝐷OD / 𝜇base                       1703.20 / 1.35             Dixon–Coles 𝜌                      −0.0413
 𝐺2 / 𝑎margin / 𝑏margin / 𝐶   1.283 / 0.644 / 0.177 / 3       Total Regression Params    9 (4 Home + 4 Away + 𝜌)


where 𝑁eff = min(|𝑔𝐴 − 𝑔𝐵 |, 𝐶) caps the effective margin at 𝐶 = 3 goals. Because the
residual (𝑔 − 𝜇^) in Eqs. (3)–(4) already scales linearly with goals scored, capping 𝐺 at
three goals retains sensitivity to scoreline residuals while preventing quadratic distortion
from extreme blowouts in mismatched qualifiers.
    To account for the historical evolution of home-field advantage in international football
without look-ahead bias or sensitivity to intra-day fixture ordering, 𝐻𝑦OD adapts once at
the end of each calendar year 𝑦. When home advantage is properly calibrated, home teams
should accrue zero net rating change on average across non-neutral fixtures; accordingly,
𝐻𝑦OD updates from the annual mean net offensive and defensive rating transfer of home
teams across the set ℳhome
                         𝑦    of non-neutral matches played in year 𝑦:
                                            (︁                                      )︁
                            OD
                         𝐻𝑦+1   = max 0, 𝐻𝑦OD + 𝐾𝐻  OD
                                                       · ΦOD,
                                                          𝑦
                                                              mean
                                                                   ,                                            (6)
                                     1
                      ΦOD, mean
                                              ∑︁
                       𝑦        =                   (Δ𝑅Off,ℎ,𝑚 + Δ𝑅Def,ℎ,𝑚 ) ,                                  (7)
                                  2|ℳhome
                                     𝑦    | 𝑚∈ℳhome
                                                          𝑦


initialized at 𝐻0OD = 100 points in 1872. Normalizing by the annual match count |ℳhome𝑦  |
keeps the feedback step scale-invariant even as annual international match volume expanded
more than tenfold from the 1950s to the 2020s. The complete parameter values used
throughout the study are listed in the left panel of Table 1.

2.3      Bivariate Dixon–Coles Scoreline Model
To translate two-dimensional offensive and defensive ratings into neutral-venue win probab-
ilities, expected match scoring volume, and tactical matchup counterfactuals (Sections 3.3
and 3.5), I pair 2EloOD with a log-linear bivariate Dixon–Coles Poisson regression (Dixon
and Coles, 1997). Each fixture supplies two standardized asymmetric matchup differentials:
                                    (𝑡)          (𝑡)                          (𝑡)        (𝑡)
                          𝑅      − 𝑅Def,𝐵                𝑅      − 𝑅Def,𝐴
               Δ̃𝑟off,𝑚 = Off,𝐴           ,    Δ̃𝑟def,𝑚 = Off,𝐵          ,             (8)
                                400                            400
measuring home attacking advantage against away defense and away attacking advantage
against home defense, respectively. Expected home (𝜆𝑚 ) and away (𝜇𝑚 ) scoring intensities
follow independent log-linear equations with neutral-venue indicator 𝑁𝑚 ∈ {0, 1}:
                   ln(𝜆𝑚 ) = 𝛽0,ℎ + 𝛽off,ℎ Δ̃𝑟off,𝑚 + 𝛽def,ℎ Δ̃𝑟def,𝑚 + 𝛽neutral,ℎ 𝑁𝑚 ,                         (9)
                   ln(𝜇𝑚 ) = 𝛽0,𝑎 + 𝛽off,𝑎 Δ̃𝑟off,𝑚 + 𝛽def,𝑎 Δ̃𝑟def,𝑚 + 𝛽neutral,𝑎 𝑁𝑚 .                     (10)

                                                          4
Joint scoreline probabilities over the truncated 11 × 11 goal grid (𝑥, 𝑦 ∈ {0, . . . , 10}) follow
the bivariate Dixon–Coles distribution, renormalized to unity:

                                                                               𝜆𝑥𝑚 𝑒−𝜆𝑚 𝜇𝑦𝑚 𝑒−𝜇𝑚
              𝑃 (𝑌𝐴 = 𝑥, 𝑌𝐵 = 𝑦 | 𝜆𝑚 , 𝜇𝑚 , 𝜌) = 𝜏 (𝑥, 𝑦, 𝜆𝑚 , 𝜇𝑚 , 𝜌)                           ,                 (11)
                                                                                   𝑥!       𝑦!
where 𝜏 (𝑥, 𝑦, 𝜆𝑚 , 𝜇𝑚 , 𝜌) equals 1 − 𝜆𝑚 𝜇𝑚 𝜌 for (0, 0), 1 + 𝜇𝑚 𝜌 for (1, 0), 1 + 𝜆𝑚 𝜌 for (0, 1),
1 − 𝜌 for (1, 1), and 1 otherwise. Estimating all nine coefficients by joint maximum
likelihood across modern international matches yields the values in the right panel of
Table 1. Expected home scoring responds primarily to home attack versus away defense
(𝛽off,ℎ = +0.4326), while away scoring responds symmetrically to away attack versus
home defense (𝛽def,𝑎 = +0.4573). Both cross-channel slopes are small and negative
(𝛽def,ℎ = −0.0859, 𝛽off,𝑎 = −0.0965), which reflects a practical tactical trade-off: facing a
stronger opposing attack slightly lowers a team’s own expected scoring rate, consistent
with holding more players back in defense. Although ℎ𝑚 enters Eqs. (1)–(2) symmetrically,
the separate neutral-venue coefficients (𝛽neutral,ℎ = −0.1418 versus 𝛽neutral,𝑎 = +0.2696)
allow the scoreline model to reflect the empirical asymmetry between home attacking
boost and away defensive suppression.

2.4     Cross-Era Tactical Normalization
Although raw 2EloOD ratings are zero-sum across all active nations, comparing teams
separated by seven decades requires accounting for the expansion of international football
from roughly 50 active FIFA members in 1950 to more than 200 in 2026. As the pool
of weaker nations grows, the mean rating of elite contenders drifts upward even when
their superiority over peer contenders stays constant. To compare historical squads on a
common, inflation-free scale, I define the Top-10 Consensus Expected Dominance Index.
    At any date 𝑡, let 𝒜𝑡 denote the set of active national teams that have played at least
                                                                         (𝑡)
one international match within the preceding 24 months. Sorting {𝑅Off,𝑖 : 𝑖 ∈ 𝒜𝑡 } and
   (𝑡)                                                                      ¯ (𝑡) and 𝑅
                                                                                      ¯ (𝑡) as
{𝑅Def,𝑖 : 𝑖 ∈ 𝒜𝑡 } in descending order, I compute trimmed elite anchors 𝑅     Off       Def
the arithmetic mean of ranks 3 through 8 in each dimension, excluding the top two outliers
so a single dominant generation does not distort the contemporary reference bar. Team 𝑖’s
normalized offensive and defensive dominance indices on a 0 to 10 scale are then defined
via the model’s own scale divisor 𝐷OD :
              (𝑡)                      10                          (𝑡)                       10
      IndexOff,𝑖 =             (︁              )︁        ,   IndexDef,𝑖 =            (︁              )︁        .   (12)
                                    ¯ (𝑡) −𝑅(𝑡)
                                    𝑅                                                     ¯ (𝑡) −𝑅(𝑡)
                                      Off   Off,𝑖 /𝐷OD                                    𝑅 Def   Def,𝑖 /𝐷OD
                      1 + 10                                                1 + 10
A score of 5.0 represents parity with the contemporary world Top-10 consensus in that
phase of play; values above 5.0 denote elite dominance even among top contenders, while
values below 5.0 denote sub-elite capability. From these two coordinates, I define two
summary quantities:

                (𝑡)   1 (︁      (𝑡)          (𝑡)
                                                  )︁
                                                                   (𝑡)            (𝑡)                 (𝑡)
              𝑄𝑖 =         IndexOff,𝑖 + IndexDef,𝑖 ,             Δstyle,𝑖 = IndexOff,𝑖 − IndexDef,𝑖 .              (13)
                      2
        (𝑡)                                                                                 (𝑡)
Here 𝑄𝑖 measures combined overall quality, while the tactical tilt Δstyle,𝑖 measures stylistic
balance: positive values denote an attack-tilted identity (offense stronger than defense
relative to contemporary peers), negative values denote a defense-tilted identity, and values
near zero indicate balanced two-way strength. Plotting teams in the (IndexDef , IndexOff )

                                                             5
plane partitions international football into four quadrants around the (5.0, 5.0) elite
baseline: balanced elite teams (IndexOff ≥ 5, IndexDef ≥ 5), attack-first teams (IndexOff ≥
5, IndexDef < 5), defense-first specialists (IndexOff < 5, IndexDef ≥ 5), and developing or
sub-baseline sides (IndexOff < 5, IndexDef < 5).


3     Tactical Analytics in International Football
3.1    Elite Identities in Normalized Tactical Space
Applying the Top-10 Consensus Expected Dominance normalization (Eq. (12)) across all
active international teams from 1950 to 2026 maps both multi-decade national football
cultures and peak tournament squads onto a single inflation-free plane. Figure 1(A)
plots the 76-year historical mean offensive and defensive dominance indices alongside
1𝜎 dispersion ellipses for 14 representative nations spanning Europe, South America,
North America, Asia, and Africa, evaluated on a uniform 15-day calendar grid (1,864
snapshots per nation). Clear structural clusters form around the (5.0, 5.0) Top-10 consensus
threshold. Brazil is the only nation whose 76-year mean sits strictly inside the Balanced
Elite quadrant (IndexDef = 5.29, IndexOff = 5.25, combined strength 𝑄 = 5.27, mean
tilt −0.04), reflecting sustained two-way strength across generations. Germany stands
alone in the Offensive Heavy quadrant (IndexOff = 5.06, IndexDef = 4.67, mean tilt
+0.39), whereas Italy (IndexDef = 5.08, IndexOff = 4.32, mean tilt −0.76) and England
(IndexDef = 5.11, IndexOff = 4.79, mean tilt −0.33) anchor the Defensive Heavy quadrant.
Argentina (𝑄 = 4.89, tilt −0.14), Spain (𝑄 = 4.74, tilt −0.16), the Netherlands (𝑄 = 4.60,
tilt +0.05), and France (𝑄 = 4.59, tilt −0.16) sit close to the elite boundary, with the
Netherlands showing the widest historical dispersion (𝜎Def = 0.64, 𝜎Off = 0.64) due to
sharp generational cycles. Non-European challengers such as Mexico (𝑄 = 4.31), South
Korea (𝑄 = 3.96), and Nigeria (𝑄 = 3.75) occupy lower tiers in the sub-baseline quadrant
while displaying measurable defensive tilt (−0.11 to −0.33).
    Figure 1(B) shifts from long-term averages to peak international performance, overlaying
all 315 quarterly snapshots of sustained World #1 tenures (≥ 90 days ranked first in
combined strength 𝑄) alongside all 20 FIFA World Cup champions (gold stars) and 13
notable non-World-Cup-winning squads (silver circles). Brazil accounts for 146 of the
315 quarterly World #1 snapshots (46.3%), followed by Germany (37), Argentina (31),
England (27), the Netherlands (15), Hungary (14), France (10), Italy (9), and Spain (9).
Even at comparable overall strength, World #1 spells and notable tournament squads
occupy very different parts of the plane. Hungary’s 1954 finalists still hold the highest
offensive dominance in the 76-year record (IndexOff = 6.41, IndexDef = 5.13, tilt +1.29),
while the Netherlands 1974 (IndexOff = 5.62, tilt +0.47), Brazil 1982 (IndexOff = 5.80,
tilt +0.50), Belgium 2018 (IndexOff = 5.72, tilt +1.08), and Spain 2024 (IndexOff = 5.65,
tilt +0.66) mark offensive peaks above the balance diagonal. Spain’s Euro 2012 squad
sat almost directly on the balance line (IndexDef = 5.69, IndexOff = 5.73, 𝑄 = 5.71),
whereas underdog runs such as Greece 2004 (IndexDef = 4.61, tilt −0.76), Paraguay 2010
(IndexDef = 4.87, tilt −1.45), and Morocco 2022 (IndexDef = 4.96, tilt −1.34) sit in the
lower defensive region well below the offensive baseline.




                                             6
                                                                        (A) Historical National Team Profiles (1950–2026)                                                                                                    (B) World #1 Tenures with Notable Squads (1950–2026)
                                                     6.0
                                                           Offensive Heavy                                                       Balanced Elite                                                              6.5   Offensive Heavy                                                                  Balanced Elite
                                                           (High Attack / Lower Defense)                          (High Attack & High Defense)                                                                     (High Attack / Moderate Def.)                                     (High Attack & High Defense)
Offensive Dominance Index (IndexOff, 0 … 10 Scale)




                                                                                                                                                        Offensive Dominance Index (IndexOff, 0 … 10 Scale)
                                                     5.5                                                                                                                                                     6.0




                                                                                                                                                                                                             5.5
                                                     5.0



                                                                                                                                                                                                             5.0

                                                     4.5


                                                                                                                                                                                                             4.5


                                                     4.0

                                                                                                                                                                                                             4.0


                                                     3.5
                                                           Sub-Top-10 Tier                                                Defensive Heavy                                                                    3.5                                                                                 Defensive Heavy
                                                           (Below Baseline)                                   (High Defense / Lower Attack)                                                                                                                                           (High Defense / Modest Off.)


                                                                 3.5             4.0         4.5            5.0               5.5             6.0                                                                   4.0                4.5                 5.0                 5.5                    6.0
                                                                         Defensive Dominance Index (IndexDef, 0 … 10 Scale)                                                                                                       Defensive Dominance Index (IndexDef, 0 … 10 Scale)


                                                                                                                                                                                                                                 #1 Brazil         #1 England       #1 France        World Cup Champions
                                                                                                                                                                                                                                 #1 Germany        #1 Netherlands   #1 Italy         Notable Squads
                                                                                                                                                                                                                                 #1 Argentina      #1 Hungary       #1 Spain




Figure 1: Normalized tactical style space separates enduring national football
  identities across 76 years of international competition. (A) 76-year historical
average offensive and defensive dominance indices (IndexDef , IndexOff ) with 1𝜎 dispersion
   ellipses across 14 representative national teams (1950–2026, 2EloOD). (B) Quarterly
snapshots of sustained World #1 tenures (≥ 90 days ranked first in combined strength 𝑄,
      colored by nation), all 20 FIFA World Cup champions (gold stars), and notable
  non-World-Cup-winning squads (silver circles). Dashed crosshairs mark the (5.0, 5.0)
Top-10 consensus baseline and the dotted diagonal indicates equal offensive and defensive
                                          balance.


3.2                                                             Global Tactical Evolution of FIFA World Cup Champions
Tracking all 20 FIFA World Cup champions from 1950 to 2026 in this normalized style
space shows how successful playing styles changed across eras. Table 2 and Figure 2
summarize champion offensive dominance, defensive dominance, tactical tilt (Δstyle =
IndexOff − IndexDef ), and pre-tournament global ranks across three tactical periods.
    World Cup winners did not drift steadily toward a single style; instead, the era centroids
in Figure 2(A) and the per-edition tilt bars in Figure 2(B) show a swing across three
periods. Between 1950 and 1978, six of the eight World Cup champions were attack-tilted
(mean IndexOff = 5.52 vs. IndexDef = 5.18, mean tilt +0.35, entering the tournament
ranked on average 6.0th in offense versus 10.0th in defense), led by West Germany 1954
(+0.89), Brazil 1970 (IndexOff = 6.03, IndexDef = 4.73, tilt +1.30), West Germany 1974
(+0.21), and Argentina 1978 (+0.56), alongside Hungary’s 1954 finalists.
    From 1982 onward, championship profiles flipped sharply. Across the eight World Cup
editions from 1982 through 2010, six of the eight champions were defense-tilted, averaging
IndexDef = 5.38 against IndexOff = 5.09 (mean tilt −0.29, with pre-tournament defensive
rank averaging 5.6th versus 13.0th in offense). That shift from the 1950–1978 attacking era
(+0.35) to the 1982–2010 defensive control era (−0.29) is statistically significant (two-sided
Welch 𝑡 = 2.27, 𝑝 = 0.040). Alongside Italy 1982 (IndexOff = 4.34, IndexDef = 5.21,
tilt −0.88), this period includes Argentina 1986 (−0.19), Brazil’s pragmatic 1994 squad
(−0.43), France 1998 (IndexDef = 5.61, tilt −0.82), Italy 2006 (IndexDef = 5.54, tilt −0.52),
and Spain 2010 (IndexDef = 5.89, tilt −0.52), interrupted only by attacking wins for West
Germany 1990 (+0.64) and Brazil 2002 (+0.36). Since 2014, champions moved back


                                                                                                                                                    7
 Table 2: FIFA World Cup champions shifted significantly toward defensive
  control from 1982 through 2010 before rebounding toward attacking play.
Mean post-final offensive dominance (IndexOff ), defensive dominance (IndexDef ), tactical
  tilt (Δstyle = IndexOff − IndexDef ), combined strength 𝑄, and pre-tournament world
 offensive and defensive ranks among active nations across all 20 editions (1950–2026).
Historical Era                                                            Editions IndexOff       IndexDef   Tilt (Δstyle )    Strength (𝑄)   Pre-WC Off                                                     Pre-WC Def         Representative Champions
1950–1978 (Attacking Era)                                                    8       5.52           5.18           +0.35            5.35                               #6.0                                        #10.0        Brazil ’70 (+1.30), Germany ’54 (+0.89), Argentina ’78 (+0.56)
1982–2010 (Defensive Control)                                                8       5.09           5.38           −0.29            5.24                               #13.0                                       #5.6         Italy ’82 (−0.88), France ’98 (−0.82), Italy ’06 (−0.52), Spain ’10 (−0.52)
2014–2026 (Modern High-Press)                                                4       5.44           5.24           +0.20            5.34                               #3.2                                        #10.5        Germany ’14 (+1.21), France ’18 (+0.47), Spain ’26 (−0.75)
All 20 Champions (1950–2026)                                                 20      5.33           5.27           +0.06            5.30                                   #8.2                                    #8.3         10 Attack-Tilted / 10 Defense-Tilted (Era 1 vs. 2: 𝑝 = 0.040* )
All 20 Runners-Up (1950–2026)                                                20      5.11           5.02           +0.09            5.06                                   n/a                                     n/a          Paired 𝑡-test vs. Winners: Def 𝑝 = 0.047* , Off 𝑝 = 0.200



                                                         (A) Tactical Pendulum of World Cup Champions                                                                                                             (B) Offensive vs. Defensive Tilt of World Cup Champions
                                                Balance (Off = Def)
                                       6.5
                                                1950–78 (Attack, n=8)                                                                                                                                                                                    Defensive Era (1982–2010)
                                                1982–10 (Defense, n=8)                                                                                                                               1.5                              BRA                Mean Tilt = -0.29 (6/8 Def)
                                                2014–26 (Press, n=4)                                                                                                                                                                  '70                 vs. 1950–78: p = 0.040*                GER




                                                                                                                                                  Champion Tilt (Def ← IndexOff − IndexDef → Off)
                                                                                                                                                                                                                                                                                                 '14
                                                Era Mean (→ Shift)
Offensive Dominance Index (IndexOff)




                                       6.0      Notable Non-WC Squad
                                                                                                                                                                                                                  GER
                                                                                                                                                                                                     1.0          '54

                                                                                                                                                                                                                                                               GER
                                       5.5                                                                                                                                                                                                   ARG               '90
                                                                                                                                                                                                                                             '78                                                       FRA
                                                                                                                                                                                                                                                                                 BRA                   '18
                                                                                                                                                                                                     0.5                                                                         '02
                                             Attack-Tilted
                                       5.0   (Off > Def)

                                                                                                                                                                                                     0.0
                                       4.5                                                                                                                                                                                                                                                                   ARG
                                                                                                                                                                                                                                                         ARG                                                 '22
                                                                                                                                                                                                                        BRA                              '86
                                                                                                                                                                                                                        '58
                                                                                                                                                                                                    −0.5                                                             BRA
                                                                                                                                                                                                                                ENG                                  '94               ITA ESP
                                       4.0
                                                                                                                                                                                                                                '66                                                    '06 '10

                                                                                                                                                                                                                                                                                                                   ESP
                                                                                                                                                                                                                                                                           FRA                                     '26
                                                                                                                                                                                                                                                   ITA                     '98
                                                                                                                                                                                                    −1.0                                           '82
                                       3.5                                                                                 Defense-Tilted
                                                                                                                           (Def > Off)

                                              3.5              4.0            4.5           5.0              5.5              6.0                                                                          1950          1960      1970       1980           1990           2000          2010          2020
                                                                      Defensive Dominance Index (IndexDef)                                                                                                                                  FIFA World Cup Edition




  Figure 2: FIFA World Cup champions swung from an attacking regime in
 1950–1978 to a defensive control era in 1982–2010 before rebounding from
2014 onward. (A) Post-final offensive and defensive dominance indices for all 20 World
Cup champions grouped into three historical eras (colored markers), era centroids (stars
connected by arrows tracing the era shifts), and notable non-World-Cup-winning squads
including Brazil 1982 (purple crosses). (B) Per-edition tactical tilt (IndexOff − IndexDef ,
   positive values indicating more offensive play and negative values indicating more
   defensive play) across 1950–2026, highlighting the 1982–2010 defensive control era
    initiated by Italy’s 1982 triumph (shaded blue, Welch 𝑝 = 0.040 vs. 1950–1978).


toward aggressive, high-pressing attack (mean IndexOff = 5.44, mean pre-tournament
offensive rank 3.2nd), led by Germany 2014 (IndexOff = 6.00, tilt +1.21) and France 2018
(+0.47), followed by balanced Argentina 2022 (IndexOff = 5.36, IndexDef = 5.48) and
Spain’s defensively resolute 2026 World Cup title (IndexDef = 5.69, tilt −0.75).
    A direct paired comparison between all 20 World Cup champions and their beaten
finalists quantifies the old coaching adage that defense wins finals. Across 1950–2026,
winners and runners-up do not differ significantly in offensive dominance (5.33 vs. 5.11,
paired 𝑡-test 𝑝 = 0.200), whereas champions outperform runners-up in defensive dominance
(5.27 vs. 5.02, paired 𝑡-test 𝑝 = 0.047). Every major European Championship underdog
title over the past four decades also relied on a defensive tilt, including Denmark 1992
(IndexOff = 4.60, IndexDef = 4.93, tilt −0.33), Greece 2004 (IndexOff = 3.85, IndexDef =
4.61, tilt −0.76), Portugal 2016 (−0.49), and Italy 2021 (−0.47). Because 20 World Cup
titles form a small sample, the next section examines the 1982 shift directly through the
Italy–Brazil match, the wider World Top-20 field, and Brazil’s own post-1982 record.



                                                                                                                                              8
   Table 3: Italy’s pre-match defensive specialization at Sarrià raised both
  non-loss and outright win probabilities while compressing expected match
   scoring by more than a full goal. Bivariate Dixon–Coles projections for Italy
  (𝑄ITA = 4.24) against Brazil (𝑄BRA = 5.66, ΔBRA = +0.24) on 5 July 1982, holding
            Italy’s combined quality fixed across three tactical orientations.
Italy Tactical Profile (𝑄ITA = 4.24 Fixed) 𝑃 (Win) 𝑃 (Draw)     𝑃 (Non-Loss) Exp. Total Goals Exp. Brazil Goals          Gain vs. Open
Actual Defensive Italy (ΔITA = −1.24)         10.46%   20.15%     30.61%           2.67             2.02          1.32× Non-Loss (+16.7% Win)
Counterfactual Balanced Italy (ΔITA = 0.00)    9.92%   17.18%     27.10%           3.14             2.38           1.17× Non-Loss (+10.7% Win)
Flipped Attacking Italy (ΔITA = +1.24)         8.96%   14.23%     23.19%           3.73             2.83                       ref.




3.3         The 1982 Sarrià Turning Point
The 5 July 1982 second-round World Cup match between Italy and Brazil at Estadi de
Sarrià in Barcelona, remembered in Brazil as the Tragédia do Sarrià, is widely treated by
football historians and former players as a turning point after which pragmatic defensive
organization overtook open attacking play (Wilson, 2018). Using 2EloOD, this hypothesis
can be tested directly at three levels: the pre-match tactical asymmetry at Sarrià, the
long-run trajectory of the World Top-20 from 1950 to 2026, and Brazil’s own record after
1982 (Figure 3).
    Pre-match 2EloOD ratings show how stark the stylistic contrast was at Sarrià. Entering
the group decider, Telê Santana’s Brazil stood atop world football (𝑅Off = 2,408.4, ranked
1st in the world; 𝑅Def = 2,387.9, ranked 2nd; 𝑄BRA = 5.66, attack-tilted at ΔBRA = +0.24).
Enzo Bearzot’s Italy entered as a clear underdog (𝑄ITA = 4.24) with an extreme defensive
skew: ranked 7th in the world defensively (𝑅Def = 2,185.3, IndexDef = 4.86) yet only
36th offensively (𝑅Off = 1,755.8, IndexOff = 3.62, tilt ΔITA = −1.24). Figure 3(A) and
Table 3 hold Italy’s combined strength fixed at 𝑄ITA = 4.24 while varying its tactical tilt
from its actual defensive profile (ΔITA = −1.24) through balanced (ΔITA = 0.00) to an
equally strong attacking counterfactual (ΔITA = +1.24). Because Brazil needed only a
draw to reach the semifinals whereas Italy required a win, the counterfactual evaluates
both survival and outright win chances. Italy’s defensive build lowered expected match
scoring by more than a full goal (3.73 down to 2.67 total goals, pulling Brazil down from
2.83 to 2.02 expected goals), lifting Italy’s non-loss probability by 32.0% relative (23.19%
to 30.61%) and its outright win probability by 16.7% relative (8.96% to 10.46%, or +20.0%
relative when holding Italy’s raw mean rating constant). Although the match unfolded as
a 3–2 counter-attacking win, the pre-match scoreline surface confirms that Italy’s defensive
organization gave it the widest upset margin against the tournament’s leading attack.
    Next, I test whether elite international football as a whole shifted toward defensive
play after 1982 and when that shift reversed. Interpreting raw rating trajectories requires
care because expected scoring in Eqs. (1)–(2) is anchored to the fixed historical baseline
𝜇base = 1.35 goals per team. Whenever global scoring rates fall below 𝜇base , negative
goal residuals mechanically transfer zero-sum rating mass from 𝑅Off to 𝑅Def across the
network; as a result, the raw Top-20 mean tilt (𝑅        ¯ Off − 𝑅
                                                                 ¯ Def ) combines tactical changes
with secular shifts in average international goals per match. To separate peer-relative
style from global scoring drift, I pair the inflation-free Top-10 Expected Dominance
Index (Δstyle in Section 3.2) with the Top-20 excess tilt relative to the global field,
 ¯ Top-20 − 𝑅
(𝑅          ¯ All ) − (𝑅
                       ¯ Top-20 − 𝑅
                                  ¯ All ) in Figure 3(C). Because global scoring shifts move the
   Off        Off        Def        Def
Top-20 and the full field together, excess tilt cancels that baseline drift and isolates whether
top nations pull ahead of the field mainly through defense or through attack.
    Figure 3(C) shows both the drop in scoring and the peer-relative defensive shift over

                                                                        9
                                                             (A) Catalyst Match Counterfactual (Italy vs. Brazil, 5 July 1982)                                                                                                                                     (B) Brazil After Sarrià (Absolute vs. Peer-Relative Tilt)
                                                                                                                                                                                                                                                                                                                                                        1.5
                                                                                           Actual Italy '82                                    Flipped Open Italy           4.25                                                                             400
                                                                               35          (Def #7, Off #36, -1.24)                       (Tilt = +1.24, Same Q)




                                                                                                                                                                                                                Brazil Raw Tilt (Def ← ROff − RDef → Off)




                                                                                                                                                                                                                                                                                                                                                                                 Peer-Relative Tilt (Def ← Δstyle → Off)
                                                                                                                                                                                                                                                                                                                                                        1.0
                                               Italy Outcome Probability (%)




                                                                                                                                                                            4.00




                                                                                                                                                                                   Expected Total Match Goals
                                                                               30
                                                                                                                                                                            3.75                                                                             200
                                                                                                                                                                                                                                                                                                                                                        0.5

                                                                               25                                                                                           3.50
                                                                                                                                                                                                                                                               0                                                                                        0.0
                                                                                                                                                                            3.25
                                                                               20

                                                                                                                                                                            3.00                                                                                                                                                                        −0.5
                                                                                                                                                                                                                                                            −200
                                                                               15
                                                                                                                                                                            2.75
                                                                                                                                                                                                                                                                                                                                                        −1.0
                                                                               10          Italy Non-Loss P(W + D) (Left)                                                                                                                                   −400
                                                                                                                                                                            2.50
                                                                                           Italy Outright Win P(Win) (Left)                                                                                                                                              Brazil Raw Tilt ROff − RDef (3-yr, Left)
                                                                                                                                                                                                                                                                         Brazil Peer-Relative Tilt Δstyle (3-yr, Right)
                                                                                                                                                                                                                                                                                                                                                        −1.5
                                                                                           Expected Total Goals (Right)
                                                                                5                                                                                           2.25
                                                                                             −1.0       −0.5         0.0          0.5        1.0                                                                                                                1950      1960        1970   1980   1990   2000   2010                       2020
                                                                                                Italy Tactical Tilt ΔITA (QITA = 4.24 Fixed)                                                                                                                                            Calendar Year (1950–2026)




                                                                                                          (C) Global Population-Level Defensiveness Shift Across the World Top-20 Nations (1950–2026)
Top-20 Elo Tilt (Def ← Off − Def → Off, pts)




                                                                                                                                                                                  Post-1982 Defensive Trough (1982–2010)                                                                                             Return to Baseline (2011–2026)     5.5




                                                                                                                                                                                                                                                                                                                                                              FIFA World Cup Goals per Match
                                                                      200                                                                                                  Top-20 Raw = -136.6 vs. 1966–81 (-53.4), p = 0.0002***                                                                                   Raw = -84.0 (p < 1e-4 vs. 82–10)
                                                                                                                                                                                    Italia '90 Nadir: -200.4 pts (2.21 g/m)                                                                                          p = 0.13 vs. 66–81 | Exc = -30.8
                                                                                                                                                                                                                                                                                                                                                        5.0

                                                                      100                                                                                                                                                                                                                                                                               4.5


                                                                                                                                                                                                                                                                                                                                                        4.0
                                                                                0
                                                                                                                                                                                                                                                                                                                                                        3.5


                                                                                                                                                                                                                                                                                                                                                        3.0
                                                   −100

                                                                                                                                                                                                                                                                                                                                                        2.5

                                                   −200                                                                                                                                                                                                                                                                                                 2.0

                                                                                    1950                    1960                       1970                     1980                                                    1990                                                   2000                        2010                     2020
                                                                                                                                                                   Calendar Year (1950–2026)


                                                                                                                              1966–1981 Modern Baseline (-53.4 pts)                                                                                          Top-20 Excess Tilt vs. World Field (5-yr smooth, Left)
                                                                                                                              Top-20 Raw Rating Tilt R̄Off − R̄Def (5-yr smooth, Left)                                                                       FIFA World Cup Goals/Match (Right)




Figure 3: The 1982 Sarrià upset triggered a measurable 28-year global defensive
     shift while splitting Brazil’s absolute tightening from its peer-relative
standing. (A) Pre-match bivariate Dixon–Coles counterfactual for Italy versus Brazil on
 5 July 1982 holding Italy’s combined strength fixed (𝑄ITA = 4.24), showing how Italy’s
extreme defensive asymmetry (ΔITA = −1.24) raised both non-loss (23.2% to 30.6%) and
outright win (9.0% to 10.5%) probabilities while compressing expected total match goals
 (3.73 to 2.67). (B) Brazil’s 3-year smoothed raw Elo tilt (𝑅Off − 𝑅Def , solid green, left
   axis) contrasted with its peer-relative normalized tilt (Δstyle , dashed gold, right axis)
across 1950–2026, with positive values indicating more offensive play and negative values
indicating more defensive play. (C ) Population-level test across all World Top-20 national
  teams tracking five-year smoothed raw rating tilt (𝑅 ¯ Off − 𝑅
                                                               ¯ Def , solid blue), excess tilt
 relative to the world field (dashed purple), and FIFA World Cup goals per match (red
 diamonds, right axis), confirming a deep post-1982 defensive trough (𝑝 = 2.4 × 10−4 vs.
  1966–1981) followed by a return to the pre-1982 modern equilibrium after 2011–2014.




                                                                                                                                                                                                          10
time. Following the high-scoring post-war era of 1950–1965 (Top-20 raw tilt +211.3
points, only 18.8% of Top-20 sides defense-tilted), elite football settled into a modern
pre-1982 baseline during 1966–1981 (Top-20 raw tilt −53.4 points, Top-10 raw tilt −48.1
points, 61.2% defense-tilted, Top-32 competitive scoring 2.52 goals per match). After 1982,
even compared with this 1966–1981 baseline, top teams became markedly more defensive:
across 1982–2010, Top-20 raw tilt dropped to −136.6 points (two-sided Welch 𝑡 = 4.45,
𝑝 = 2.4 × 10−4 vs. 1966–1981; 𝑝 = 4.0 × 10−9 vs. 1950–1981), Top-10 raw tilt fell to −140.6
points (𝑝 = 0.0011, and −161.6 during 1982–1993, 𝑝 = 2.4 × 10−4 ), and Top-20 excess tilt
relative to the world field stood at −91.4 points (75.3% of Top-20 nations defense-tilted).
The series hit its lowest point at the 1990 FIFA World Cup in Italy, where single-year
Top-20 raw tilt reached −200.4 points (Top-10 raw tilt −239.7 points), competitive Top-32
matches fell to 2.11 goals per game, and World Cup finals averaged a record-low 2.21 goals
per match.
     The same series shows when the post-1982 defensive phase ended. Although FIFA’s
1992 back-pass ban and 1994 three-points-for-a-win rule halted the 1986–1990 scoring
decline, top teams stayed heavily defense-tilted relative to the rest of the world throughout
1994–2010 (Top-20 raw tilt −129.8 points, Top-20 excess tilt vs. the world field −106.7
points, with the 2006 and 2010 World Cups dropping back to 2.30 and 2.27 goals per
match). A sustained recovery began in 2011–2014, when the five-year rolling Top-20 raw
tilt climbed back above −100 points (2011) and the five-year rolling excess tilt rose back
above −50 points (2014). Across 2011–2026, Top-20 raw tilt rebounded from −136.6 to
−84.0 points (Welch 𝑡 = −4.68, 𝑝 = 4.7 × 10−5 vs. 1982–2010), Top-10 raw tilt rose from
−140.6 to −63.4 points (𝑝 = 1.4 × 10−4 ), Top-20 excess tilt relative to the world field
recovered from −91.4 to −30.8 points (𝑝 = 5.9 × 10−6 , reaching −7.6 during 2020–2026),
and FIFA World Cup finals scoring increased from 2.50 to 2.77 goals per match (𝑝 = 0.034,
reaching 2.96 in 2026). Comparing 2011–2026 against the modern pre-1982 baseline of
1966–1981 shows no statistically significant difference in either Top-10 (𝑝 = 0.562) or
Top-20 (𝑝 = 0.128) raw tilt. Together, the normalized champion indices (Δstyle ) and
global-field excess tilt indicate that elite international football returned to its 1966–1981
balance after 2011–2014 without reverting to the high-scoring post-war period before 1966.
     The 2EloOD record also allows testing how players from Brazil’s 1982 squad remembered
the aftermath of Sarrià. Reflecting on the loss to Italy in his biography, captain Sócrates
wrote that “the defeat of that team, in the fateful match in Barcelona against Italy (who
went on to become world champions), was a heavy blow to the Brazilian style of play
that our side represented so well. From that moment on, greater emphasis than ever
before was placed on results-driven football, because the football business was growing
enormously and financial resources always chase winners, even when they offer spectacles
of poorer quality. Brazilian football, from that point onward, would never be the same”
(Downie, 2017). In documentary reflections on the same match, Zico similarly argued that
“Brazilian football paid a very high price for that defeat. From 1982 onward, physical
strength, marking, and playing for a single goal began to be prioritized, leaving aside the
creativity and talent that had always been our hallmark” (Santiago and Tendler, 2014;
Salles, 2026).
     Brazil’s own 2EloOD trajectory in Figure 3(B) separates absolute defensive performance
from peer-relative standing. In absolute terms, the numbers match Sócrates and Zico’s
account: across competitive fixtures, Brazil’s goals conceded fell from 0.99 per match during
1950–1982 (𝑁 = 190) to 0.75 during 1983–2010 (𝑁 = 224, Welch 𝑡 = 2.49, 𝑝 = 0.013),
clean sheets climbed from 42.1% to 50.4% (and in World Cup finals from 40.8% to 52.5%,


                                             11
with goals conceded dropping from 0.94 to 0.65), scoring eased from 2.34 to 2.01 goals
per match (𝑝 = 0.067), and Brazil’s raw competitive 2EloOD tilt (𝑅Off − 𝑅Def ) swung
from +4.2 to −55.9 points (𝑝 = 0.0037). Immediately after Sarrià, Brazil’s normalized
World Cup profile also turned defensive, moving from +0.43 in 1982 to −0.07 in 1986,
−0.67 in 1990, and −0.43 when winning the 1994 World Cup (IndexDef = 5.54). Measured
relative to contemporary Top-10 peers over the full 1983–2010 span, however, Brazil
remained slightly more attack-tilted than the elite average (mean normalized tilt +0.18
vs. −0.12 in 1950–1982, 𝑝 = 0.040, lifted by attacking sides in 1998 at +0.41, 2002 at
+0.55, and 2006 at +0.74), because rival elite nations moved even further toward defensive
containment. Brazil’s deepest peer-relative defensive shift occurred later, during 2011–2026
(IndexDef = 5.65, 𝑝 = 0.0016 vs. 1983–2010; mean normalized tilt −0.29, 𝑝 = 0.016; raw
competitive tilt −163.6 points, reaching −0.73 in 2018 and −1.20 in 2022), right when the
rest of top-tier international football was shifting back toward attack.

3.4    Longitudinal Trajectories of World Cup Champion Nations
Tracking teams continuously in the (IndexDef , IndexOff ) plane shows whether national
football cultures persist across generations or change style across eras. Figure 4 plots
the 76-year smoothed trajectories (1950–2026, 45-day resampled with six-month rolling
smoothing and dynamic linewidth proportional to combined strength 𝑄) for all eight FIFA
World Cup champion nations, marking every World Cup participation with dark circles
and every World Cup title with gold stars.
     The eight panels show distinct long-term styles that scalar ratings hide. Germany
displays the strongest sustained attacking identity of any major football nation (76-year
mean tilt +0.40), spending almost its entire post-war history above the balance diagonal
and winning all four World Cup titles (1954, 1974, 1990, and 2014) in the attack-tilted
half-plane. Italy sits at the opposite end (mean tilt −0.76), whose path stays almost
exclusively in the defense-tilted region across seven decades, reflecting decades of Italian
defensive organization from the catenaccio era through its 1982 and 2006 World Cup titles.
England (mean tilt −0.33) and Uruguay (mean tilt −0.21) also lean defensive over the full
76-year span, whereas Brazil (mean tilt −0.04), Argentina (−0.14), France (−0.16), and
Spain (−0.16) cross both sides of the balance diagonal depending on generational talent
and coaching philosophy.
     To see how decoupled ratings track tactical changes within a single federation over
time, Figure 5 compares Spain’s 2006–2026 public scalar rankings (FIFA SUM and
eloratings.net) with its decoupled 2EloOD offensive and defensive ratings. In Panel (A),
both public scalar systems follow closely aligned paths that make Spain’s 2008–2012 treble
and its 2024–2026 resurgence look like two similar peaks. Panel (B) shows that those two
peaks rested on very different foundations. During Spain’s Euro 2008 and 2010 World Cup
breakthrough, its defensive rating ran well ahead of its offensive rating (climbing past 2,580
points, IndexDef = 5.89 at the 2010 World Cup, conceding only two goals in seven matches)
before reaching balanced two-way strength at Euro 2012 (IndexOff = 5.73, IndexDef = 5.69).
After a decade-long rebuild in which offense briefly rose around 2018 while defense dipped,
Spain’s Euro 2024 title came on the back of a sharp offensive surge driven by vertical wing
play (𝑅Off rising above 2,520 points, IndexOff = 5.65 vs. IndexDef = 4.99, tilt +0.66), before
settling into a more defensive unit at the 2026 World Cup (𝑅Def = 2,669, IndexDef = 5.69,
tilt −0.75, defeating Argentina 1–0 in the final). Comparable intra-federation shifts appear
in Figure 4 for France (moving from a −0.82 defensive tilt in 1998 to a +0.47 attacking


                                             12
                                                 Longitudinal Tactical Trajectories of All Eight FIFA World Cup Champion Nations (1950–2026)
                                                             Top-10 Expected Dominance Normalization (2EloOD, DOD = 1703.20)
                                                 (A) Brazil (mean tilt -0.04)                                                                                   (B) Germany (mean tilt +0.40)
    Offensive Dominance Index (IndexOff)


                                           6.5                                                                                                            6.5




                                                                                                                   Offensive Dominance Index (IndexOff)
                                                                                                           2026                                                                                                           2026

                                           6.0                                                                                                            6.0

                                           5.5                                                                                                            5.5

                                           5.0                                                                                                            5.0

                                           4.5                                                             '88                                            4.5                                                             '88

                                           4.0                                                                                                            4.0

                                           3.5                                                                                                            3.5

                                           3.0                                                                                                            3.0
                                                                                                           1950                                                                                                           1950
                                           2.5                                                                                                            2.5
                                              2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5                                                     2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5
                                                           Defensive Dominance Index (IndexDef)                                                                           Defensive Dominance Index (IndexDef)


                                                 (C) Italy (mean tilt -0.76)                                                                                    (D) Argentina (mean tilt -0.14)
    Offensive Dominance Index (IndexOff)




                                           6.5                                                                                                            6.5




                                                                                                                   Offensive Dominance Index (IndexOff)
                                                                                                           2026                                                                                                           2026

                                           6.0                                                                                                            6.0

                                           5.5                                                                                                            5.5

                                           5.0                                                                                                            5.0

                                           4.5                                                             '88                                            4.5                                                             '88

                                           4.0                                                                                                            4.0

                                           3.5                                                                                                            3.5

                                           3.0                                                                                                            3.0
                                                                                                           1950                                                                                                           1950
                                           2.5                                                                                                            2.5
                                              2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5                                                     2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5
                                                           Defensive Dominance Index (IndexDef)                                                                           Defensive Dominance Index (IndexDef)


                                                 (E) France (mean tilt -0.16)                                                                                   (F) Spain (mean tilt -0.16)
    Offensive Dominance Index (IndexOff)




                                           6.5                                                                                                            6.5
                                                                                                                   Offensive Dominance Index (IndexOff)




                                                                                                           2026                                                                                                           2026

                                           6.0                                                                                                            6.0

                                           5.5                                                                                                            5.5

                                           5.0                                                                                                            5.0

                                           4.5                                                             '88                                            4.5                                                             '88

                                           4.0                                                                                                            4.0

                                           3.5                                                                                                            3.5

                                           3.0                                                                                                            3.0
                                                                                                           1950                                                                                                           1950
                                           2.5                                                                                                            2.5
                                              2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5                                                     2.5    3.0     3.5    4.0   4.5    5.0    5.5    6.0   6.5
                                                           Defensive Dominance Index (IndexDef)                                                                           Defensive Dominance Index (IndexDef)


                                                 (G) England (mean tilt -0.33)                                                                                  (H) Uruguay (mean tilt -0.21)
    Offensive Dominance Index (IndexOff)




                                           6.5                                                                                                            6.5
                                                                                                                   Offensive Dominance Index (IndexOff)




                                                                                                           2026                                                                                                           2026

                                           6.0                                                                                                            6.0

                                           5.5                                                                                                            5.5

                                           5.0                                                                                                            5.0

                                           4.5                                                             '88                                            4.5                                                             '88

                                           4.0                                                                                                            4.0

                                           3.5                                                                                                            3.5

                                           3.0                                                                                                            3.0
                                                                                                           1950                                                                                                           1950
                                           2.5                                                                                                            2.5
                                              2.5    3.0   3.5   4.0  4.5   5.0   5.5   6.0          6.5                                                     2.5    3.0   3.5   4.0  4.5   5.0   5.5   6.0          6.5
                                                       Defensive Dominance Index (IndexDef)                                                                           Defensive Dominance Index (IndexDef)



      Figure 4: All eight FIFA World Cup champion nations trace distinct
multi-decade tactical signatures across normalized offensive–defensive space.
Each panel tracks a nation’s six-month smoothed path in (IndexDef , IndexOff ) space from
 1950 to 2026 under 2EloOD, using national-identity color gradients to encode calendar
  time and linewidth to encode combined strength 𝑄. Dark circles denote World Cup
participations, gold stars mark World Cup championships, dashed crosshairs denote the
 (5.0, 5.0) Top-10 consensus baseline, and dotted diagonals indicate equal offensive and
                                    defensive balance.


                                                                                                                  13
                                                             (A) Public Scalar Ranking Trajectories for Spain (2006–2026)

                                     1750
                                                                                                                                                              2300
                                     1700




                                                                                                                                                                     World Football Elo Points
  FIFA SUM Points




                                     1650                                                                                                                     2200

                                     1600

                                                                                                                                                              2100
                                     1550


                                     1500
                                                                                                                                                              2000

                                     1450
                                                                                                                        FIFA World Ranking (SUM)
                                     1400                                                                                                                     1900
                                                                                                                        World Football Elo (eloratings.net)



                                                                     (B) Decoupled 2EloOD Trajectories for Spain

                                     2800
  2EloOD Decoupled Rating (Points)




                                     2700

                                     2600

                                     2500

                                     2400

                                     2300

                                     2200

                                     2100
                                                                                                                            2EloOD Offensive Rating (ROff)
                                                                                                                            2EloOD Defensive Rating (RDef)
                                     2000

                                        2006   2008   2010       2012       2014        2016       2018     2020       2022          2024           2026
                                                                                   Match Calendar Date



  Figure 5: Decoupled 2EloOD ratings distinguish the tactical profiles behind
Spain’s similar scalar peaks from 2006 to 2026. (A) Public scalar rankings plotted
   across two aligned vertical axes: official FIFA SUM (blue solid, left axis) and World
 Football Elo from eloratings.net (green dashed, right axis). (B) Decoupled 2EloOD
  offensive rating (𝑅Off , orange dashed) and defensive rating (𝑅Def , blue solid). Shaded
vertical bands denote FIFA World Cups (gold) and UEFA European Championships (light
               blue), with starred markers marking Spain’s five major titles.


tilt in 2018) and Brazil (shifting from +1.30 attacking dominance in 1970 to disciplined
defensive balance at −0.43 in 1994).

3.5                                         Underdog Tactical Strategy
A practical question in tournament preparation is how an underdog facing a stronger
opponent should balance attacking ambition against defensive solidity. Because pairing
2EloOD with the bivariate Dixon–Coles model (Section 2.3) separates overall strength
(𝑄) from tactical tilt (Δstyle ), I evaluate underdog strategy on the fitted scoreline surface,
examine Paraguay’s 2026 World Cup knockout upset over Germany, and check the pattern
across 4,035 historical competitive matches.
    Figure 6(A) first maps neutral-venue win probability 𝑃 (Win) against a standardized
Top-10 consensus opponent (5.0, 5.0) using the fitted bivariate Dixon–Coles model (Table 1),
overlaying 13 historical squads directly onto the probability contours. The 𝑃 (Win) = 0.50
iso-probability contour slopes gently across the grid and bends slightly at extreme offensive
ratings, reflecting the non-linear bivariate Poisson mapping from log scoring intensities
to discrete match outcomes. Elite balanced or attacking squads such as Hungary 1954,
Germany 2014, Brazil 1970, Brazil 1982, and Spain 2010 sit comfortably above the 0.55–0.70


                                                                                          14
Table 4: Holding overall strength constant, defensive specialization multiplies
underdog non-loss probabilities under fitted bivariate Dixon–Coles projections.
  Top panel evaluates a general heavy underdog (𝑄und = 3.5) against an elite favorite
  (𝑄fav = 6.5) on neutral ground; bottom panel evaluates exact pre-match ratings for
Paraguay (𝑄PAR = 3.76) facing Germany (𝑄GER = 4.65, ΔGER = +1.44) in the 29 June
  2026 FIFA World Cup knockout round while holding Paraguay’s combined strength
                                       constant.
Matchup / Favorite Style           Underdog Tactical Profile                       𝑃 (Win)   𝑃 (Draw)   𝑃 (Non-Loss)   Exp. Total Goals     Gain vs. Open
                                   Low-Block Underdog (Δund = −1.0)                 1.41%     8.09%        9.50%             3.12                4.4×
Defensive Favorite (Δfav = −0.8)   Balanced Underdog (Δund = 0.0)                   0.97%     4.55%        5.53%             4.07                2.5×
                                   Open-Attack Underdog (Δund = +1.0)               0.42%     1.76%        2.18%             5.61                 ref.
                                   Low-Block Underdog (Δund = −1.0)                 1.04%     5.08%        6.12%             3.87                5.4×
Balanced Favorite (Δfav = 0.0)     Balanced Underdog (Δund = 0.0)                   0.65%     2.63%        3.28%             5.06                2.9×
                                   Open-Attack Underdog (Δund = +1.0)               0.24%     0.89%        1.13%             6.97                 ref.
                                   Low-Block Underdog (Δund = −1.0)                 0.57%     2.55%        3.12%             4.97                7.2×
Attacking Favorite (Δfav = +0.8)   Balanced Underdog (Δund = 0.0)                   0.31%     1.16%        1.47%             6.49                3.4×
                                   Open-Attack Underdog (Δund = +1.0)               0.10%     0.34%        0.43%             8.94                 ref.
                                  Actual Defensive Paraguay (ΔPAR = −0.84)         17.17%    21.49%       38.66%             3.03         1.13× (+20.6% Draw)
2026 World Cup (29 June 2026)
                                  Counterfactual Balanced Paraguay (ΔPAR = 0.00)   17.00%    19.69%       36.69%             3.41          1.07× (+10.5% Draw)
Germany ’26 (𝑄 = 4.65, Δ = +1.44)
                                  Flipped Attacking Paraguay (ΔPAR = +0.84)        16.38%    17.81%       34.19%             3.84                  ref.




neutral win-probability bands against a contemporary Top-10 peer, whereas well-known
defensive overachievers such as Italy 1982, Greece 2004, Morocco 2022, Paraguay 2010,
and Paraguay 2026 sit well below the 0.45 neutral win band despite solid defensive ratings,
consistent with tournament runs built on goal suppression, narrow wins, and knockout
resilience.
    Figure 6(B) and the top panel of Table 4 isolate the pure effect of tactical specialization
when a heavy underdog with fixed combined strength 𝑄und = 3.5 faces an elite opponent
with fixed strength 𝑄fav = 6.5 on neutral ground. Varying the underdog’s specialization
Δund ∈ [−1.2, +1.2] (setting IndexOff = 𝑄und + Δund and IndexDef = 𝑄und − Δund so
total rating 𝑄und stays fixed) against the favorite’s specialization Δfav yields a monotonic
advantage for defensive low-block specialization. Against a balanced favorite (Δfav =
0.0), shifting from an open attacking posture (Δund = +1.0) to a disciplined low-block
(Δund = −1.0) raises the underdog’s non-loss probability 𝑃 (Win) + 𝑃 (Draw) more than
fivefold, from 1.13% to 6.12% (with draw probability jumping from 0.89% to 5.08% and
win probability rising more than fourfold from 0.24% to 1.04%). Against an attacking
favorite (Δfav = +0.8), open shootouts are heavily punished (0.43% non-loss, 8.94 expected
total goals), whereas adopting a low-block multiplies survival probability by 7.2× (to
3.12%, compressing expected total goals to 4.97). The highest upset probabilities appear
when a defensive underdog meets a conservative favorite (Δfav = −0.8), where total match
scoring drops to 3.12 goals and underdog non-loss reaches 9.50%.
    The underlying statistical mechanism is variance amplification at low goal counts.
In a discrete bivariate Poisson process with negative Dixon–Coles dependence (𝜌 =
−0.0413, which slightly boosts 0–0 and 1–1 outcomes), reducing total match scoring
volume concentrates probability mass on low-scoring scorelines where a single set piece
or counter-attack decides the result or forces a draw (and, in knockout football, extra
time and penalty shootouts). Trading defense for offense, on the other hand, inflates
the number of scoring events, allowing the law of large numbers to assert the favorite’s
superior underlying skill.
    Paraguay’s upset elimination of four-time champions Germany in the Round of 32 at
the 2026 FIFA World Cup (29 June 2026 in Foxborough, finishing 1–1 before Paraguay
won the penalty shootout) illustrates this knockout effect directly. Pre-match 2EloOD
ratings expose an extreme stylistic contrast across 237 active nations: Germany entered

                                                                             15
                                                      (A) Neutral Win Prob. vs. Top-10 Baseline (5.0, 5.0)                                                                                                                        (B) Underdog Non-Loss Surface (Q = 3.5 vs. 6.5)

                                                                          0.6          0.7        0.8                            0.9                                                                                                     2%                                                                     12.0
                                                                             0            0          0
                                                                                                                                                                                                                     1.0
                                               7
                                                                                                                                                                                                                                                                                    1%




                                                                                                                                                                      Favorite Tilt Δfav (Def ← Qfav = 6.5 → Off)
                                                                                                                                 0.8                                                                                                                                                                            10.5
                                                       0.
                                                         30

                                                                                                                                 0.7
                  Offensive Index (IndexOff)




                                                                                                                                                                                                                     0.5                                                                 Open Shootout          9.0
                                               6                                                                                                                                                                                                                                                (0.4%)
                                                      0.
                                                        20




                                                                                                                                                                                                                                                                                                                           P(Win) + P(Draw) (%)
                                                                                                                                                                                                                                                             3%
                                                                                                                                 0.6                                                                                   Defensive Bunker
                                                                                                                                                                                                                            (6.1%)                                                                              7.5
                                                                                                     P=




                                                                                                                                       P(Win)
                                                                                                       0.5
                                               5                                                             0                   0.5                                                                                 0.0
                                                                                                                                                                                                                                                                                                                6.0
                                                                                                                                                                                                                                                      5%
                                                                                                                                                                                                                                                                  Balanced
                                                                                                                                 0.4                                                                                                                               (3.3%)
                                                                                                             0.4                                                                                                                                                                                                4.5
                                                                                                                0
                                               4                                                                                                                                                                    −0.5
                                                                                                                                 0.3
                                                                                                                                                                                                                                                                                                                3.0

                                                                                                                                 0.2
                                                                                                                                                                                                                                                            7%                                                  1.5
                                               3                                                                                                                                                                                              9%
                                                                                                                                                                                                                    −1.0   11
                                                                                                                                                                                                                             %
                                                                                                                                 0.1
                                                                                                                                                                                                                                                                                                                0.0
                                                        3                  4                  5          6             7                                                                                                     −1.0             −0.5            0.0           0.5                        1.0
                                                                           Defensive Index (IndexDef)                                                                                                                                     Underdog Tilt Δund (Def ← Qund = 3.5 → Off)


                                           (C) 2026 World Cup Knockout Counterfactual (Paraguay vs. Germany)                                                                                                                      (D) Real Underdog Fixtures (N = 4,035, 1950–2026)

                                                                                                                                 4.5                                                                                             Non-Loss Rate (%)
                                                              Actual Paraguay '26                  Flipped Open Paraguay                                                                                            20.0
                                                              (Def #16, Off #52, -0.84)             (Tilt = +0.84, Same Q)                                                                                                       Draw Rate (%)
                                                                                                                                                                                                                                 Mean Total Goals (Right)                                                       5.5
  Paraguay Match Outcome Probability (%)




                                                                                                                                                                                                                    17.5
                                           40
                                                                                                                                                                               Empirical Outcome Frequency (%)




                                                                                                                                 4.0                                                                                                                             15.2%                             4.78 g       5.0




                                                                                                                                                                                                                                                                                                                       Mean Total Goals per Match
                                                                                                                                        Expected Total Match Goals




                                                                                                                                                                                                                    15.0
                                                                                                                                                                                                                                 13.8%

                                                                                                                                                                                                                                                                                               12.3%            4.5
                                           30                                                                                                                                                                       12.5
                                                                                                                                 3.5
                                                                                                                                                                                                                                                                             11.0%
                                                                                                                                                                                                                                              10.2%
                                                                                                                                                                                                                    10.0                                                                                        4.0
                                                                                                                                                                                                                                                                      3.62 g
                                                                                                                                                                                                                                                                                                         8.3%
                                           20                                                                                    3.0
                                                                                                                                                                                                                     7.5            3.30 g                                                                      3.5


                                                                                                                                                                                                                     5.0
                                                                                                                                                                                                                                                                                                                3.0
                                                                                                                                 2.5
                                           10          Paraguay 90-min Non-Loss P(W + D) (Left)
                                                       Paraguay 90-min Draw P(Draw) (Left)                                                                                                                           2.5
                                                       Paraguay 90-min Win P(Win) (Left)                                                                                                                                                                                                                        2.5
                                                       Expected Total Goals (Right)
                                                                                                                                 2.0                                                                                 0.0
                                                   −1.00 −0.75 −0.50 −0.25            0.00      0.25     0.50     0.75    1.00                                                                                                     Defensive                         Balanced                     Attacking
                                                      Paraguay Tactical Tilt ΔPAR = IndexOff − IndexDef (QPAR = 3.76 Fixed)                                                                                                       (Tilt < -0.4)                    (|Tilt| ≤ 0.4)               (Tilt > +0.4)
                                                                                                                                                                                                                                    N = 970                         N = 2,073                     N = 992




   Figure 6: Defensive specialization raises underdog survival probabilities by
   compressing expected match goal volume. (A) Neutral-venue win probability
  𝑃 (Win) against a Top-10 consensus opponent (5.0, 5.0) under fitted 2EloOD bivariate
  Dixon–Coles probabilities, overlaid with 13 historical squads including Paraguay 2026.
  (B) General underdog non-loss probability 𝑃 (Win) + 𝑃 (Draw) for a heavy underdog
(𝑄und = 3.5) facing an elite favorite (𝑄fav = 6.5) across underdog tilt Δund and favorite tilt
Δfav , marking three canonical tactical archetypes. (C ) Counterfactual analysis of the 29
    June 2026 FIFA World Cup Round of 32 match between Paraguay (𝑄PAR = 3.76,
 pre-match tilt −0.84) and Germany (𝑄GER = 4.65, tilt +1.44), showing how Paraguay’s
 defensive specialization raised its 90-minute draw (17.8% to 21.5%) and non-loss (34.2%
to 38.7%) probabilities while cutting expected total match goals (3.84 to 3.03) relative to
  an equally strong attack-tilted Paraguay. (D) Empirical non-loss rate, draw rate, and
   mean total match goals across 4,035 real competitive underdog fixtures (1950–2026,
             𝑄fav − 𝑄und ≥ 1.5) grouped by pre-match underdog tactical tilt.




                                                                                                                                                                     16
ranked 1st in the world in offense (𝑅Off = 2,543.2, IndexOff = 5.37) yet only 26th in
defense (𝑅Def = 2,150.2, IndexDef = 3.93, giving 𝑄GER = 4.65 and an extreme attacking
tilt ΔGER = +1.44). Paraguay entered as a heavy overall underdog (𝑄PAR = 3.76) with
the opposite profile: ranked 16th in the world defensively (𝑅Def = 2,227.2, IndexDef = 4.18,
ten places higher than Germany in defense) yet only 52nd offensively (𝑅Off = 1,923.4,
IndexOff = 3.34, defensive tilt ΔPAR = −0.84). Figure 6(C) and the bottom panel of
Table 4 hold Paraguay’s combined strength fixed at 𝑄PAR = 3.76 while sweeping its tactical
tilt from its actual defensive build (ΔPAR = −0.84) to a flipped open-attack counterfactual
(ΔPAR = +0.84). Against the world’s top-ranked attack, Paraguay’s defensive structure
cut expected match scoring by 0.80 goals (3.84 down to 3.03, pulling Germany’s expected
scoring down from 2.59 to 2.04). In a knockout match where a 90-minute draw leads
to penalties, that goal compression lifted Paraguay’s draw probability by 20.6% relative
(17.81% to 21.49%), raised its 90-minute non-loss probability by 13.1% relative (34.19%
to 38.66%), improved its 90-minute win probability by 4.8% relative (16.38% to 17.17%),
and lifted its implied knockout advancement probability under a symmetric shootout
(𝑃 (Win) + 12 𝑃 (Draw)) by 10.4% relative (25.29% to 27.92%). Holding Germany to a 1–1
draw and winning on penalties played out along the exact margin identified by the model.
     To check whether this theoretical expectation holds broadly across international football
and is not an artifact of log-linear extrapolation or isolated upsets, I examined all 𝑁 = 4,035
real competitive (non-friendly) matches played from 1950 to 2026 in which an underdog
faced a substantially stronger favorite (𝑄fav − 𝑄und ≥ 1.5). Figure 6(D) groups these real
fixtures by the underdog’s pre-match tactical tilt into defensive underdogs (Δstyle < −0.4,
𝑁 = 970, mean gap 2.05), balanced underdogs (|Δstyle | ≤ 0.4, 𝑁 = 2,073, mean gap 1.99),
and attacking underdogs (Δstyle > +0.4, 𝑁 = 992, mean gap 1.96).
     The counterfactuals in Panels (B)–(C) and the observational data in Panel (D) measure
different things. Whereas the counterfactual varies tactical balance at fixed team quality
𝑄, pre-match Elo tilt (Δstyle ) in the 4,035 historical fixtures is not a match-day dial that
a coach can turn freely before kickoff; it reflects roster and tactical tendencies built up
over prior matches, contrasting defensively constructed squads with attack-heavy ones.
Even with that caveat, the match record backs the goal-compression effect while adding a
practical qualification. Attacking underdogs play much higher-scoring matches, averaging
4.78 total goals per game compared to 3.62 for balanced underdogs and 3.30 for defensive
underdogs (an OLS regression controlling for quality gap 𝑄gap , home status, and neutral
venue yields a slope of +1.083 total goals per unit of underdog attacking tilt, 𝑡 = 15.47,
𝑝 = 1.67 × 10−52 ). Open attacking underdogs also suffer the worst empirical survival
outcomes, recording the lowest non-loss rate (12.30%) and lowest draw rate (8.27%),
trailing both defensive underdogs (13.81% non-loss, 10.21% draw, despite facing a larger
mean rating gap) and balanced underdogs (15.24% non-loss, 11.05% draw; controlled
logistic regression shows a negative draw slope on attacking tilt of −0.177, 𝑝 = 0.072).
The slight edge of balanced underdogs over extreme defensive underdogs in real fixtures
(15.24% vs. 13.81%) points to a practical floor on attacking ability: squads whose extreme
negative tilt reflects structural inability to counter-attack rarely recover once the favorite
scores first. Defensively oriented underdogs survive at higher rates than open attacking
ones provided they retain sufficient counter-attacking threat, a balance seen in effective
tournament runs such as Greece 2004, Paraguay 2010, Morocco 2022, and Paraguay 2026.




                                              17
4     Conclusions
This paper introduced a two-dimensional offensive–defensive Elo model (2EloOD) for
 historical and tactical analysis of international football, applied across 49,520 matches from
1872 to 2026. Separating attacking output from defensive solidity via symmetric, zero-sum
 goal-residual updates, capped goal-margin scaling, and causal annual home-advantage
 adaptation yields a lightweight rating system for tracking how national teams play and
win across eras.
     The main empirical result is a multi-level confirmation of the 1982 turning point in
 international football. Italy’s pre-match defensive skew against Brazil at Sarrià (ΔITA =
 −1.24) lowered expected match scoring by more than a full goal and raised its upset odds
 at fixed overall strength. Over the next 28 years, FIFA World Cup champions shifted from
 the attacking pattern of 1950–1978 into the defensive control era of 1982–2010 (𝑝 = 0.040),
while paired comparisons across all 20 finals show that defensive strength separates winners
 from runners-up (𝑝 = 0.047). Across the wider World Top-20, teams became significantly
 more defensive after 1982 (𝑝 = 2.4 × 10−4 vs. 1966–1981), hit their lowest point at Italia
’90, and returned to their 1966–1981 balance only after 2011–2014 (𝑝 < 10−4 vs. 1982–2010;
 𝑝 = 0.128 vs. 1966–1981). Comparing Brazil’s 2EloOD record with Sócrates and Zico’s
 accounts separates absolute from relative change: Brazil tightened sharply in absolute
 defensive terms right after 1982 (𝑝 = 0.013 in goals conceded; 𝑝 = 0.0037 in raw tilt), yet
 because rival elite nations shifted even further toward defense, Brazil’s deepest peer-relative
 defensive period arrived later in 2011–2026 just as the rest of world football moved back
 toward attack.
     One open question raised by the 2011–2014 international rebound is what drove elite
 football back from defensive containment toward proactive attacking play. Many football
 historians and analysts point to the positional-play revolution led by Pep Guardiola from
2008 onward, which drew on Johan Cruyff’s 1974 Netherlands and Telê Santana’s 1982
 Brazil (futebol bonito), as a likely catalyst for the return to attacking play (Wilson, 2018;
 Cox, 2019). Yet national-team fixtures alone cannot isolate that mechanism directly,
 because tactical ideas usually originate and spread first through elite club football, where
 coaches work with players daily across dense weekly domestic and continental calendars
 before those principles filter unevenly into international squads. Testing whether the
 Guardiola era drove a wider return to attacking play therefore requires extending 2EloOD
 to longitudinal club Elo datasets, building on recent studies showing the effectiveness of
 Elo-based rating formulas in European club competitions (Csató, 2024; Csurilla and Csató,
2026). Such an extension must account for structural differences absent from international
 football, including transfer-driven roster turnover, wide financial gaps and squad market
valuations across clubs and leagues (Csurilla and Csató, 2026), seasonal promotion and
 relegation, higher match frequencies that alter appropriate learning rates, and club-specific
 home-advantage dynamics.
     Normalizing offensive and defensive ratings against contemporary Top-10 peers also
 captures enduring national profiles (such as Italy’s defensive identity and Germany’s
 attacking tilt), separates distinct tactical periods within single federations (such as Spain
 across 2008–2026), and quantifies the underdog effect. Combining the bivariate Dixon–
 Coles probability surface, Paraguay’s 2026 World Cup shootout elimination of top-attacking
 Germany (+20.6% relative draw boost from goal compression), and 4,035 real competitive
 underdog matches demonstrates that compact defensive organization lowers expected goal
volume (𝑝 < 10−51 ) and raises survival chances against stronger opponents, provided the


                                              18
underdog retains enough counter-attacking threat to stay dangerous. Because 2EloOD
requires only match scorelines, dates, venues, and tournament tiers, and updates ratings
in 𝑂(1) closed-form steps without iterative global state-space re-estimation, it stays
transparent, easy to audit, and numerically stable across sparse match networks spanning
historical eras, youth and women’s international competitions, and lower-tier domestic
leagues where optical tracking and event-stream data are unavailable. Future work
can extend this representation to club-level tactical diffusion studies, integrate expected
goals (xG) into the goal-residual update equations where shot-level data exist, and
apply the tactical tilt surface to live in-game win-probability, knockout strategy, and
expanded World Cup tournament format simulations where realistic stylistic matchups
shape competitive balance (Csató, 2021; Rennó-Costa, 2023; Devriesere et al., 2025;
Rennó-Costa, 2026). All code and reproducible scripts are publicly available at https:
//github.com/cesarrennocosta/multiElo.


Acknowledgements
The author thanks László Csató for relevant discussions. This work was supported by the
Coordenação de Aperfeiçoamento de Pessoal de Nível Superior (CAPES) – Finance Code
001, the Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq), and the
Universidade Federal do Rio Grande do Norte (UFRN) via the Pró-Reitoria de Pesquisa
(PROPESQ) and the Instituto Metrópole Digital (IMD). Computational resources were
provided by the High-Performance Computing Center of UFRN (Núcleo de Processamento
de Alto Desempenho – NPAD/UFRN).


References
Cox, M. (2019). Zonal Marking: The Making of Modern European Football. HarperCollins,
  London.

Csató, L. (2021). Tournament Design: How Operations Research Can Improve Sports
  Rules. Palgrave Pivots in Sports Economics. Palgrave Macmillan, Cham, Switzerland.

Csató, L. (2024). Club coefficients in the UEFA Champions League: Time for shift
  to an Elo-based formula. International Journal of Performance Analysis in Sport,
  24(2):119–134.

Csató, L., Kiss, L. M., and Szádoczki, Zs. (2025). The allocation of FIFA World Cup slots
  based on the ranking of confederations. Annals of Operations Research, 344(1):153–173.

Csurilla, G. and Csató, L. (2026). Match forecasts in UEFA club competitions: Elo ratings
  versus Transfermarkt valuations. Manuscript. DOI: 10.48550/arXiv.2609.21674.

Devriesere, K., Csató, L., and Goossens, D. (2025). Tournament design: A review from an
  operational research perspective. European Journal of Operational Research, 324(1):1–21.

Dixon, M. J. and Coles, S. G. (1997). Modelling association football scores and inefficiencies
  in the football betting market. Journal of the Royal Statistical Society: Series C (Applied
  Statistics), 46(2):265–280.



                                             19
Downie, A. (2017). Doctor Sócrates: Footballer, Philosopher, Legend. Simon & Schuster
 UK, London. Published in Portuguese as Doutor Sócrates: A Biografia.

FIFA (2018). Revision of the FIFA / Coca-Cola World Ranking. https://digitalhub.f
  ifa.com/m/f99da4f73212220/original/edbm045h0udbwkqew35a-pdf.pdf.

Gásquez, R. and Royuela, V. (2016). The determinants of international football success:
 A panel data analysis of the Elo rating. Social Science Quarterly, 97(2):125–141.

Gerken, J., Zhang, H., Garnica Caparrós, M., Gardeweg, L., Memmert, D., and Wunderlich,
  F. (2026). The issue of sparse networks in sports competitions: can Elo ratings efficiently
  compare football teams that never play a match? Journal of the Operational Research
 Society, in press. DOI: 10.1080/01605682.2025.2612140.

Gorgi, P., Koopman, S. J., and Lit, R. (2023). Estimation of final standings in football
 competitions with premature ending: the case of COVID-19. AStA Advances in Statistical
 Analysis, 107(1-2):233–250.

Jürisoo, M. (2026). International football results from 1872 to 2026. Original Kaggle
  dataset (https://www.kaggle.com/datasets/martj42/international-football-
  results-from-1872-to-2017); archived 1872–2026 snapshot preserved at https:
  //github.com/cesarrennocosta/multiElo. Accessed 26 July 2026.

Karlis, D. and Ntzoufras, I. (2003). Analysis of sports data by using bivariate Poisson
 models. Journal of the Royal Statistical Society: Series D (The Statistician), 52(3):381–
 393.

Lasek, J., Szlávik, Z., and Bhulai, S. (2013). The predictive power of ranking systems in
  association football. International Journal of Applied Pattern Recognition, 1(1):27–46.

Ley, C., van de Wiele, T., and van Eetvelde, H. (2019). Ranking soccer teams on the basis
  of their current strength: A comparison of maximum likelihood approaches. Statistical
  Modelling, 19(1):55–73.

Maher, M. J. (1982). Modelling association football scores. Statistica Neerlandica, 36(3):109–
 118.

Rennó-Costa, C. (2023). A double-elimination format for a 48-team FIFA World Cup.
  Manuscript. DOI: 10.48550/arXiv.2301.03411.

Rennó-Costa, C. (2026). Double elimination formats for a 64-team FIFA World Cup.
  Manuscript. DOI: 10.48550/arXiv.2607.10422.

Salles, W. (2026). Sócrates Brasileiro. Documentary series, Globoplay.

Santiago, M. and Tendler, D. (2014). Seleção Brasileira: Paixão de um Povo. Documentary
  series, HBO Latin America.

Wilson, J. (2018). Inverting the Pyramid: The History of Football Tactics. Orion Books,
 London, 10th anniversary edition.




                                             20
