<!-- source: library/preprints/arXiv/2026/2026 - When the Rule-Maker Runs the World Championship Late Patches and Procedural Accountability in League of Legends - Kwak.pdf -->
<!-- item: https://arxiv.org/abs/2610.07427 -->
<!-- authors: Haewoon Kwak -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-02; equations, tables and figures are NOT preserved - consult the PDF for those -->

# When the Rule-Maker Runs the World Championship: Late Patches and Procedural Accountability in League of Legends

                                        When the Rule-Maker Runs the World Championship: Late Patches
                                              and Procedural Accountability in League of Legends
                                                                                  Haewoon Kwak
                                                                          Indiana University Bloomington
                                                                                  hwkwak@iu.edu
arXiv:2610.07427v1 [cs.CY] 5 Oct 2026




                                                                                        Abstract
                                                 Riot Games, which runs the League of Legends World Championship (Worlds), also changes
                                             the game shortly before each tournament. This concentration of authority raises a governance
                                             question: Who scrutinizes how the benefits and burdens of late rule changes are distributed?
                                             We examine all ten championships from 2016 to 2025, combining 1,097 games, 215 team-years,
                                             and LLM coding of 1,090 champion changes across 40 patches. On average, 33% of a team’s
                                             prior picks were on champions with net nerfs in the patches it had not played before Worlds,
                                             and 8% were on champions with net buffs. Within a year, the median gap between the most and
                                             least affected teams was 23 percentage points for nerfed picks and 12 for buffed picks. Nerfs fell
                                             mainly on the most-contested champions and buffs on less-contested ones, as Riot’s published
                                             balancing criteria anticipate. Pools concentrated on the prevailing meta therefore had more
                                             negative net exposure, and even the winners of a year’s four major regional leagues differed in
                                             net exposure about as much as four randomly drawn teams. Higher buff exposure was associated
                                             with additional opponent bans on buffed champions, although its size depends on the model.
                                             Among quarterfinalists, the most buff-exposed team of each year reached six of ten finals and
                                             won four titles. The team with the most negative net exposure reached two finals and won
                                             one. These exploratory descriptions identify unequal exposure, not causal gains or losses. The
                                             association between net exposure and winning remains uncertain, at +1.3 percentage points
                                             per standard deviation with a 95% interval from −0.9 to +3.7. We argue that scrutiny of late
                                             rulemaking should not depend on proving that a patch changed who won Worlds. Earlier patch
                                             commitments, team-level impact disclosure, independent review, and a formal opportunity to
                                             challenge decisions would make publisher authority more accountable.


                                        1    Introduction
                                        Who should be able to change the conditions of a sports competition just before it begins? Established
                                        sports offer procedures for making such decisions. In football, changes to the Laws of the Game
                                        pass through the International Football Association Board (IFAB), where FIFA and the four British
                                        associations share voting authority and a three-quarters majority is required (The International
                                        Football Association Board, n.d.). The 2025/26 changes were approved in March for a normal
                                        effective date of July 1, with provisions for competitions already under way (The International
                                        Football Association Board, 2025). Football’s rules also evolve, and its institutions combine
                                        regulatory and commercial roles. The relevant comparison is how rule changes are scheduled,
                                        justified, and subjected to collective scrutiny.
                                            Compared with football, publisher-run esports concentrate this authority to an unusual degree,
                                        because the rule-maker also runs the championship. For example, Riot Games owns League of
                                        Legends (LoL), develops its balance patches, and runs its World Championship (“Worlds”) (Taylor,


                                                                                             1

2012; Scholz, 2019; Karhulahti, 2017). Patches strengthen or weaken champions, items, and systems,
changing which resources teams can bring to competition. Even at Worlds, the designated patch
arrives close to the event. Across the ten Worlds we study, its release preceded the start of the
championship by 5 to 21 days (Appendix H). Riot explicitly uses this discretion to shape the
competition. Its 2024 Worlds patch notes describe changes intended to produce a “varied and
action-packed Worlds,” including interventions in champion selection and lane-swap incentives (Riot
Games, 2024a). The company making these choices also has a commercial interest in the event and
the game (Karhulahti, 2017; Holden et al., 2017).
    Riot releases patch notes that explain changes along with selected design goals. It has also
published criteria for balancing around professional play (Riot Games, 2020b). These documents
help teams and fans follow what changes, but by themselves they do not make balancing decisions
accountable. Criteria defined over champions’ aggregate presence, and a list of the resulting changes,
cannot establish how competing objectives were weighed in a given patch, which teams’ established
pools bear the costs, or how affected participants can obtain independent review. The governance
concern is therefore present even when balancing decisions are made in good faith. A common
patch can have unequal consequences for teams that qualified using different champion pools and
often different versions of the game across regions. Those consequences deserve scrutiny before the
championship begins, including for teams that receive little attention after early elimination.
    We investigate all ten World Championships from 2016 to 2025 to examine how these consequences
are distributed and the limits of judging them from match results. Our central argument is procedural.
The authority to revise a championship’s competitive conditions shortly before play should carry
obligations to disclose team-level incidence, justify tradeoffs, and provide a meaningful route to
challenge the decision. The empirical analysis makes part of that incidence observable. It does
not recover internal publisher deliberations or identify how a tournament would have unfolded on
another patch. We measure a team’s exposure from its prior official picks and the coded changes in
patches it had not played before Worlds. This measure does not capture lost champion mastery, the
practice time needed to adapt, or changes in title probability.
    We make four contributions to this argument.

  1. Who is affected. Using team-specific patch windows and prior pick shares, we show that
     nerfs concentrate on the most-contested champions and buffs on less-contested ones, as Riot’s
     published presence-based criteria anticipate. Teams specialized in the prevailing meta therefore
     carry more negative exposure. Even among the winners of each year’s four major regional
     leagues, exposure differs about as much as among randomly drawn teams (Sections 3 and 4.1).

  2. How exposure may reach competition. Greater buff exposure is associated with additional
     opponent bans on a team’s buffed champions. The size of this association depends on how
     pick share is modeled (Section 4.2).

  3. What results can and cannot settle. Associations between exposure and winning remain
     uncertain in ten championships, and our outcome analysis therefore does not settle disputes
     over late patches in either direction. Cases on both sides, the most buff-exposed and the
     most negatively exposed quarterfinalists, illustrate why a dispute about a particular title is
     hard to settle from match results at all. Each title is a single event without an observable
     counterfactual (Sections 4.3 and 4.4).

  4. Procedural accountability. We propose safeguards that operate before competition and
     argue that they are justified on their own, without proof that a patch changed who won
     Worlds (Section 5).


                                                  2

2    Background and related work
Patches and the World Championship. LoL is a popular multiplayer online battle arena
(MOBA) game in which two teams of five players try to destroy the opposing team’s base, with
each player controlling a character called a champion. Teams ban and pick champions in a draft.
Each team can ban five champions per game, three in 2016, and picks five, and a champion picked
or banned by one team is unavailable to the other in that game. In 2025, fearless draft additionally
made champions picked by either team in earlier games of the series unavailable (Riot Games, 2025).
Riot changes champion statistics and abilities through patches. Changes that strengthen a champion
are called buffs, and changes that weaken it nerfs.
    In 2020, Riot published criteria for balancing around professional play (Riot Games, 2020b). At
the Mid-Season Invitational (MSI) and Worlds, a champion receives a nerf when its pick-and-ban
presence, the share of games in which it is picked or banned, reaches 90% in one patch or 80% in two
consecutive patches. Champions below 5% presence are considered underpowered at the professional
level, and diversity goals guide buffs, such as at least ten picks per position with 5% presence or
more for Worlds 2020. Low professional presence alone, however, does not guarantee a buff. Large
or systemic changes are to be minimized in the lead-up to Worlds. Riot’s balance framework treats
professional play as one of four player groups. It flags a champion for nerfs if it overperforms in
any group and for buffs if it underperforms in all of them, and it leaves room for interventions on
game-health grounds (Riot Games, 2020a). These criteria concern champions’ aggregate presence
and performance, not how changes fall on the teams that qualified with particular pools. Worlds
uses a designated patch, while participants’ last officially played patches can differ.
    Kica et al. study patches and champion win rates (Kica et al., 2016). He et al. examine patch-
related performance changes in LoL, including variation across players and team compositions (He
et al., 2021). We build on this work by measuring team-specific exposure to coded champion changes
around Worlds and by distinguishing exposure, draft associations, and outcome uncertainty.

Rule changes and competitive balance. Sports economics treats the distribution of advantage
and uncertainty of outcome as central features of a contest (Rottenberg, 1956; Neale, 1964; Fort
and Quirk, 1995; Szymanski, 2003). Rule changes can alter incentives and competitive balance
(Moschini, 2010; Judde et al., 2013). Equipment changes can also affect performance, as in baseball’s
investigation of home-run rates (Albert et al., 2018). Worlds brings together frequent software
revision, a short interval before championship play, and control of both game design and event
operation within the publisher. This combination makes the process for authorizing changes a
substantive part of competitive governance.

Esports governance and integrity. Work on esports governance emphasizes publishers’ own-
ership of the intellectual property underlying professional competition (Karhulahti, 2017; Holden
et al., 2017). Sport integrity is a broader, contested concept (Gardiner et al., 2017). We connect this
institutional concern to the distribution of specific pre-event changes across teams. The contribution
is an empirical basis for scrutiny of publisher discretion, with procedural proposals that address
the concern. We do not measure audience trust, participant perceptions, or the effectiveness of
existing consultation. Nor do we assume that esports lacks all independent dispute resolution. Riot’s
EMEA mechanism refers contractual and financial disputes between teams, players, and coaches to
independent arbitrators (Riot Games, 2024b). We argue that similar procedural mechanisms are
essential for reviewing championship patch decisions.




                                                  3

3     Data and measures
3.1    Matches
We use Oracle’s Elixir match data (Sevenhuysen, 2026), including game dates, patches, picks, bans,
and results. Oracle’s Elixir lacks some games that Worlds participant teams played before Worlds,
mostly in 2016–2019, such as Rift Rivals and the 2016 International Wildcard Qualifier. We restore
547 games of that year’s participants in the 365 days before Worlds from Leaguepedia’s scoreboards
(Leaguepedia contributors, 2026), matching the two sources by champion picks, timing, and linked
team identities (Appendix A). On the 15,793 participants’ games matched in both sources, they
agree on the winner in 99.99% and on the bans in 99.7%. We also correct Oracle’s Elixir records
that fail consistency checks. Records that copy another game are excluded, and sides recorded under
the wrong team are moved to the team whose players played them. A missing winner is set only
when at least two sources agree and none contradicts. These sources are the end-of-game statistics
in Oracle’s Elixir, Leaguepedia, a Games of Legends game page (2026), and a Liquipedia series
score (2026). Games whose Oracle’s Elixir and Leaguepedia winners differ are excluded. Table 3
reports the corrections, none of which touches a Worlds game. We exclude three MSI 2022 games
that Riot voided and replayed because of a latency error and keep the replays (Riot Games, 2022).
    We study 2016–2025 because earlier years have too few regional games in the source for pre-
tournament measures. Each Worlds is defined by its designated patch and dates, covering play-ins
and the main event. The 2023 Worlds Qualifying Series on October 9 decided the last participating
team before play-ins began on October 10. Its games therefore count as pre-event history, not as
Worlds games (Riot Games, 2023c,b). Our final dataset contains 1,097 games and 215 team-years.
All 215 team-years have at least ten official games in the preceding 100 days, and therefore the main
exposure–outcome model includes all 1,097 games. Knockouts are the last seven series of each event.
We call the teams that won the last domestic playoff final before Worlds in the LCK, LPL, LEC
(EU LCS before 2019), and LCS (LTA in 2025) regional winners.

3.2    Patch window and blind coding
For each year we collected the official notes of every patch after the earliest last-regular-season patch
among the participants, up to and including the Worlds patch (hereafter, the coded patches). The
40 patches contain 1,093 champion-level changes. Three applied only to the All Random, All Mid
(ARAM) mode, leaving 1,090 changes on Summoner’s Rift, the map used in professional play. Each
change was coded for direction (buff, nerf, adjustment, rework, or bug fix) and for magnitude from 1
to 3. The signed score is the magnitude for buffs, minus the magnitude for nerfs, and zero otherwise.
    We used Claude Opus 5.5 (Anthropic) agents for the coding, following work on large language
model (LLM) text annotation (Gilardi et al., 2023; Ziems et al., 2024), with the additional checks
described below. The agents were instructed to work from the patch-note text only and not to look
up esports results, winners, or professional picks, and an audit of their tool calls found no access to
match data (Appendix B).
    We check the codes in three ways. First, the author coded a stratified sample of 120 changes with
the same coding scheme, without seeing the LLM codes. Direction agreed in 87.5% and the sign in
89.2% (Cohen’s κ = 0.84), and most disagreements concerned whether a change that mixes increases
and decreases is an adjustment. Second, a separately run coder using the same model re-coded
309 champion–patch pairs from three years and agreed on the sign in 99.4% of them (κ = 0.99).
Third, independently of the patch notes’ wording, we compared each champion’s values in the game
data with those of the preceding patch. Where the values moved in only one direction, the coded
sign matched it in 94.9% of 450 changes, and in 98.4% of the 434 that the LLM coded as buffs or

                                                   4

nerfs. The codes are also consistent with professional behavior. Among champions selectable at that
Worlds, those coded as buffed rose in pick-and-ban presence at Worlds relative to the preceding
regional games by 7.8 pp on average, and nerfed champions fell by 12.6 pp (correlation between
coded score and presence change r = 0.42, n = 504). Additionally, we reran the full pipeline after
recoding the changes that contradict the game data, ignoring magnitudes, or taking directions from
the game data where they are comparable. The direction and statistical conclusions of the main
results remained unchanged (Appendix B).
    Item, rune, and system changes were also coded, but independent coders agreed on their direction
in only 52–71% of cases, because which champions such a change helps or hurts must often be
inferred. Exposure is therefore restricted to direct champion changes. It is a partial measure and
not a lower bound on the total effect, because omitted changes could reinforce or offset champion
changes.

3.3   Exposure
We define a team’s exposure to a Worlds patch from two quantities: how often the team played each
champion and how much that champion was buffed or nerfed in the patches the team had not yet
played. We use wi (r, c) to represent the share of team i’s games in the preceding 100 days in which
it played champion c in role r. Likewise, we use δi (c) to represent champion c’s summed signed
score over the coded patches newer than the version of team i’s last official game before Worlds,
through the Worlds patch. This version-based definition differs from one based on release dates,
because official matches are often played on an older patch after a newer one has been released.
Then, the team’s net exposure can be formally written as:
                                                      X
                                 net exposurei =               wi (r, c) δi (c).                  (1)
                                                         r,c

By definition, a team that had already played the Worlds patch before Worlds began has zero net
exposure, because δi (c) then sums over no patch versions. Keeping roles separate lets exposure be
split by role (Section 4.1 and Appendix F). Because net exposure combines buffs and nerfs into one
number, we also define buff exposure and nerf exposure to see how each acts separately. They use
the positive and negative parts of each champion’s net change:
                                               X
                            buff exposurei =         wi (r, c) max(δi (c), 0),                    (2)
                                               r,c
                                               X
                            nerf exposurei =         wi (r, c) max(−δi (c), 0).                   (3)
                                               r,c

Both are nonnegative, and each grows with the size of the corresponding buffs or nerfs. Net exposure
is therefore buff exposure minus nerf exposure.
    For a simpler description that ignores the size of the change, we also report the percentage of a
team’s picks on champions with a net buff or a net nerf:
                                                         1      X
                              buffed pick sharei =                      wi (r, c),                (4)
                                                         5 r,c: δ (c)>0
                                                                  i

                                                         1      X
                              nerfed pick sharei =                      wi (r, c).                (5)
                                                         5 r,c: δ (c)<0
                                                                  i


The factor 1/5 normalizes the sum to a share of all picks, because a team plays five champions in
each game.

                                                     5

    Exposure scores are standardized within year over eligible teams, and pick shares are reported as
percentages. The same δi (c) enters the pool, ban, and pick analyses. The number of coded patches
in a team’s window ranges from zero to six (mean 3.2).

3.4    Pre-tournament strength
To adjust outcome associations for observed pre-tournament strength, we rate every team with a
Bradley–Terry model (Bradley and Terry, 1952) fitted to all games in the 365 days before each
Worlds. The model has a blue-side term, league effects linked through international events, penalized
team deviations, and exponential down-weighting of older games with a half-life of 240 days. It
correctly classifies the winner in 68.7% of Worlds games with a log loss of 0.608, or 0.611 when its two
hyper-parameters, the half-life and the penalty on team deviations, are chosen leave-one-year-out.
Aggregating its game forecasts over the games actually played, which conditions on each series’
realized length and sides, classifies 72.3% of series correctly. It underrates LCK teams by 5.2 pp
per cross-region game. Appendix C reports sensitivity to region controls and to the team-rating
window.

3.5    Inference
We model match results with game-level logistic regressions. The outcome is whether the blue
side won, and the predictors are the two teams’ differences in pre-event rating and in exposure.
For readability, we report each coefficient β as 100β/4. This is the change in win probability, in
percentage points, for a one-standard-deviation (SD) increase in a team’s exposure relative to its
opponent’s in an evenly matched game. Because games at the same Worlds are not independent,
the main 95% interval resamples whole events 2,000 times. With only ten events to resample, the
interval may contain the true value less often than its nominal 95%.
    As a supplementary test, we shuffle exposure among the teams of the same year 2,000 times and
refit the model each time. The test statistic is the coefficient divided by its model-based standard
error, and the two-sided p-value is (1 + #{|z ∗ | ≥ |z|})/(1 + B), where z is the observed statistic, z ∗ a
shuffled one, and B = 2,000 (Efron and Tibshirani, 1993; Good, 2005). Shuffling treats exposure as
interchangeable among the teams of a year when it has no association with winning. Dividing by the
standard error keeps the test closer to its nominal error rate than the raw coefficient when exposure
is not fully interchangeable (Chung and Romano, 2013). We call this the studentized permutation
test. It still does not guarantee validity for observational exposures. Section 4.3 therefore checks the
test on outcomes simulated from a rating-only model, with no exposure effect, a check that holds
only under that model.
    To study bans, we define a team’s core champions as those it picked in at least 10% of its games
in the same 100 days, that is, champions with r wi (r, c) ≥ 0.1. For each Worlds game, we count
                                                   P

the opponent’s bans on the team’s core champions and compare this count with an expected count,
based on how often those champions were banned in the other games of the same Worlds. Excess
bans are then the observed minus the expected count. Champions that could not be selected are
left out of both counts. Riot disabled ten champions for all or part of a Worlds. Eight were new or
reworked champions released too close to the event, and two were disabled for bugs. They are listed
with sources in the replication files. In 2025, fearless draft also made champions picked earlier in
the series unavailable.
    Two measures describe the style of a team’s champion pool, both from the same 100 days. Pool
breadth averages, over the five roles, the effective number of champions the team played in each



                                                    6

role, the exponential of the Shannon entropy of its pick shares (Hill, 1973; Jost, 2006):
                                       1X      X                        
                          breadthi =       exp −   wi (r, c) ln wi (r, c) .                     (6)
                                       5 r       c

The effective number is the number of equally played champions that would give the same entropy.
   Meta concentration weights each champion by its pick-and-ban presence π−i (c) in other teams’
games of the same 100 days:
                                                      1X
                            meta concentrationi =           wi (r, c) π−i (c).                  (7)
                                                      5 r,c

A team with high meta concentration relies on champions that other teams also often pick or ban.
Both measures are standardized within year.
    Teams are linked across documented renames and whole-team acquisitions, ten lineages listed
with sources in Appendix E. Regressions of exposure on breadth and meta concentration use standard
errors clustered by organization, with Worlds-level alternatives in Appendix D, and the champion-
level ban model clusters by team-year (Appendix G). Champion comparisons and secondary models
are exploratory, and reported p-values are not corrected for the number of analyses.
    For the descriptive cases in Section 4.4, we rank buff exposure and net exposure among
quarterfinalists and, as checks, among all participating teams and by nerf exposure. All such
comparisons are post hoc, and their tournament finishes are descriptive.


4     Results
Figure 1 summarizes the results at three levels: team pools, drafts, and match results. We first
show which teams the late patches affected most and why nerfs concentrate on the contested
meta (Section 4.1). We then ask whether buff exposure reached the draft through opponent
bans (Section 4.2) and what match results can and cannot establish about exposure and winning
(Section 4.3). Finally, we describe the most visible cases, the most buff-exposed and the most
negatively exposed quarterfinalists of each year (Section 4.4).

4.1   Who pays for balance? Nerfs follow the contested meta
The patches a team had not played before Worlds changed many of the champions it relied on.
On average, 33% of a team’s pre-Worlds picks were on champions with net nerfs in those patches
and 8% on champions with net buffs (Figure 1a). Within a single year, the median gap between
the most and least affected teams was 23 percentage points in nerfed picks and 12 in buffed picks.
The burden also differs by role. On average, 46% of bottom-lane and 41% of jungle picks were on
champions with net nerfs, compared with 24% in top lane and 22% in support. In 133 of the 201
team-years with a unique largest role, jungle or bottom lane had the largest absolute net exposure
(Appendix F). Exposure varies even among each year’s most successful regional teams. Within a
year, the four regional winners differed by a median of 1.80 SD in net exposure, close to the 2.06
SD expected for four randomly drawn teams, whose median range has a 90% interval of 1.55–2.61.
In 2023, the regional winners’ nerfed-pick shares ranged from 17% (G2 Esports) to 44% (NRG).
    Nerfs concentrate on the most-contested champions, those with the highest pick-and-ban presence,
and buffs on less-contested ones. Figure 2a sorts champions by their pick-and-ban presence in the
100 days before Worlds, counting with equal weight every game in the match data, from all leagues
Oracle’s Elixir covers, including development leagues, plus the restored games. For this comparison

                                                  7

                                     a Pool: the same patch lands differently

                                                                                                   Other teams        Quarterfinalists         Worlds winner         Regional winner
                                          SKT                                                                                                                        SKT
       2016
                                         SSG                                                                                                      SSG
       2017
                                                           IG                                                         IG
       2018
                                                                              FPX                                                 FPX
       2019
                                               DWG                                                         DWG
       2020
                                                      EDG                                                                                                        EDG
       2021
                                                      DRX                                                                                DRX
       2022
                                                          T1                                                                                      T1
       2023
                                                     T1                                                                                         T1
       2024
                                           T1                                                                    T1
       2025

                                     0                10          20          30      0       10            20                30           40                   50               60
                                                       Buffed picks (%)                                                    Nerfed picks (%)



                                           b Draft: excess bans by buff exposure                                             c Results: interval includes zero

                                    0.8                               Buffed core champions
                                                                      Other core champions
  Opponent's excess bans per game




                                                                                                                                                     +1.3 pp (-0.9 to +3.7)
                                    0.6                                                                    Per game
        (actual − expected)




                                                                                                                                          80% power: −3.4, +3.4 pp
                                    0.4


                                                                                                                                                        +2.5 pp (-1.7 to +6.9)
                                    0.2                                                                     Best-of-5
                                                                                                              series

                                                                                                                                                     80% power: −6.4, +6.3 pp
                                    0.0


                                           Bottom third      Middle          Top third                                     −10            −5               0               5           10
                                             Team's buff exposure (within-year tercile)                                          Estimated win-probability association
                                                                                                                                     per SD of net exposure (pp)

Figure 1: Late patches at three levels, 2016–2025. a, Each team’s pre-Worlds picks on champions with net
buffs (left) and nerfs (right) in the patches it had not played before Worlds. b, Excess opponent bans on core
champions by buff-exposure tercile. c, Association of net exposure with win probability per SD, with 80%
power thresholds in gray.




                                                                                               8

  Champions changed in the patch window (%)        a Nerfs follow the contested meta                                                                   b Meta concentration and net exposure

                                                        Nerfed                                                                                                                           slope -0.42 SD per SD, r = -0.42
                                              50                                                                                                                                T1 ’22
                                                        Buffed




                                                                                                             Net patch exposure (within-year z)
                                                                                                                                                   2                 T1 ’24

                                              40
                                                                                                                                                   1

                                              30                                                                                                                                    T1 ’23
                                                                                                                                                   0
                                                                                                                                                                                     T1 ’25
                                              20
                                                                                                                                                  −1
                                                                                                                                                            Other teams
                                              10                                                                                                            Quarterfinalists
                                                                                                                                                  −2
                                                                                                                                                            Worlds winner
                                                                                                                                                            Regional winner
                                               0
                                                    1   2    3    4    5    6    7    8    9   10                                                      −3          −2          −1             0         1          2
                                               Pick-and-ban presence before Worlds, all recorded games                                                           Meta concentration of pre-Worlds pool
                                                       (within-year decile; 10 = most contested)                                                                           (within-year z)


Figure 2: Where nerfs and buffs fall. a, Share of champions with a net nerf or buff across each year’s coded
patches, by pre-Worlds pick-and-ban presence decile; nerfs concentrate on the most-contested champions. b,
Net exposure against meta concentration for 215 team-years, both standardized within year.


we sum changes across each year’s coded patches, whereas team exposures use each team’s own
unplayed versions.
    Figure 2a covers 1,502 champion-years with nonzero presence. In the most-contested decile, 52%
of champions were nerfed and 1% buffed. In the bottom eight deciles, 6% were nerfed and 23%
buffed. The pattern holds when presence counts only the four major regional leagues or is measured
in the 100 days before each year’s first coded patch was released (Appendix D). Riot’s published
criteria anticipate this pattern, since high professional presence triggers nerfs and buffs aim to widen
the set of viable picks (Riot Games, 2020b). The criteria are defined over champions, however, and
do not say how the resulting changes fall on teams whose pools differ.
    Teams whose champion pools concentrate on the contested meta therefore experience more
negative exposure. A one-SD increase in meta concentration predicts +0.35 SD of nerf exposure
(p < 0.001), −0.20 SD of buff exposure (p = 0.004), and −0.40 SD of net exposure (p < 0.001;
Figure 2b). Interestingly, pool breadth adds no detectable association once meta concentration is
included. The line in Figure 2b is an unadjusted fit, while these coefficients adjust for breadth.
The associations of meta concentration with nerf exposure and with net exposure also hold when
dependence among teams at the same Worlds is allowed for (p ≤ 0.01) and under every presence
definition. Its association with buff exposure does not (Appendix D), and we draw no conclusion
from it. Among the 40 regional winners alone, meta concentration is also negatively correlated with
net exposure, with meta concentration spanning −2.4 to +1.7 SD (r = −0.50, against r = −0.42 for
all eligible teams).
    A linear model of net exposure on pool breadth and meta concentration, fitted on the other
nine years, ranks the held-out year’s teams with an average Spearman correlation of 0.35 (range
−0.31 to 0.61). In other words, pool style alone ordered each held-out year’s teams by net exposure
in the right direction in nine of the ten years, though only moderately. The exception, 2020, is the
year in which the late patches nerfed the fewest of the most-contested champions (13%, against
35–79% in other years). Averaged over the other nine years, the correlation is 0.42.



                                                                                                         9

4.2   Do teams get to use their buffs? Bans follow buff exposure
A buff helps a team only if it can pick the buffed champion. Opponents can take that option away
by banning the champion in the draft. We ask whether they did so more often against teams with
high buff exposure.
    Teams in the top third of buff exposure faced 0.22 opponent bans per game on buffed core
champions against 0.10 expected, an excess of 0.12, where the expected count comes from how often
the same champions were banned in the other games of the same Worlds. The bottom third’s excess
was approximately zero (Figure 1b, where bars are 95% bootstrap intervals over teams).
    More bans on buffed champions could mean that these champions were banned often against
everyone or that opponents banned them more against this team. Across the 212 team-years with
nonzero buff exposure, buff exposure correlates with the fraction of that exposure removed by
opponent bans (r = 0.22, p < 0.001). Splitting that fraction into the part expected from the other
games of the same Worlds and the excess beyond it, the correlation comes from the excess (r = 0.24,
p < 0.001), not the expected part (r = 0.03, p = 0.59). Opponents thus banned these champions
more against high-buff-exposure teams than against other teams at the same Worlds.
    Bans on a team’s other core champions moved the other way. Across the thirds of buff exposure,
excess bans on other core champions decreased from 0.63 to 0.46. Within a team-year, an additional
excess ban on a buffed champion was associated with 0.36 fewer on other core champions (p < 0.001),
consistent with each team’s fixed number of bans per game.
    In the champion-level model, an opponent’s ban probability rises with the team’s prior pick share
of a champion. A one-SD increase in team buff exposure makes this rise steeper by 11.8 pp per unit
of pick share for buffed champions (p = 0.004) and flatter by 2.5 pp for other champions (p = 0.055).
For two buffed champions whose pick shares differ by 10 points, the gap in ban probability therefore
widens by about 1.2 pp (0.1 × 11.8 pp) per SD of buff exposure. The steeper rise for buffed champions
is well supported, whereas the evidence that the team’s other champions were banned less is weak.
Restricted to series game 1, the rise for buffed champions is steeper by 13.1 pp (p = 0.012). The
association therefore does not require adaptation to earlier games of the same series, although teams
may still learn from other series. Because team buff exposure contains each champion’s own pick
share, how much steeper the rise is depends on how pick share is modeled. Across three alternative
specifications it stays steeper, by 9.6 to 13.3 pp (Appendix G).

4.3   Does exposure change who wins? The evidence is inconclusive
Match results show no clear association between exposure and winning. Net exposure is associated
with +1.3 pp in win probability per SD, with a 95% event-bootstrap interval from −0.9 to +3.7
(studentized permutation p = 0.333, n = 1,097; Figure 1c). In a model containing both buff and
nerf exposure, the buff coefficient is +2.2 pp (interval −1.2 to +5.2, p = 0.111), but its size depends
on how change directions are coded (Appendix B). Replacing the pre-tournament rating with other
strength controls, or dropping it, does not change this picture (Appendix C). Figure 1c also converts
the per-game estimate to a best-of-five series, an illustrative conversion that assumes independent
games with constant win probability (Appendix I).
    Exposure could also reach match results through the draft, where opponents ban a team’s
champions and the team picks its own. We therefore also relate two draft measures to winning.
These are excess bans and pick advantage, the net coded change of a team’s five picked champions
minus that of its opponent’s picks. They have associations of −1.2 and −1.5 pp per SD, respectively,
with intervals including zero.
    To judge what associations the 1,097 Worlds games can detect, we simulated outcomes from a


                                                  10

rating-only model, holding the observed match schedules and exposures fixed. The studentized test
rejected 5.1% of 2,000 null simulations. Estimated power was 49% at a positive 2.5 pp slope and
83.2% at 3.5 pp, with an interpolated 80% threshold of about 3.4 pp in either direction (Appendix I).
Under the rating model, the test thus rejects about as often as it should when exposure has no
association with winning, but these games would usually reveal only per-game associations of about
3.4 pp per SD or larger. Our outcome analysis establishes neither a causal advantage from late
patches nor its absence, because the observed interval includes zero.

4.4   Which teams stand out? The most buff-exposed and most negatively exposed
      quarterfinalists
We illustrate the exposure distribution with prominent cases at both extremes. Both are drawn
from quarterfinalists, the most visible teams at each Worlds. This frame, however, keeps only teams
that advanced after the patch and drops exposed teams that exited early. We therefore also report
counts over all participating teams and check whether a ranking by nerf exposure picks the same
teams.

The most buff-exposed quarterfinalist. Table 1 lists the quarterfinalist with the highest buff
exposure each year. That team reached six of ten finals and won four titles. From 2022 to 2025
it was T1 each year, and T1 reached four finals and won three. These counts are descriptive. We
do not test them against a random-quarterfinalist benchmark, which would ignore team strength,
bracket position, and recurring organizations.
    The corresponding highest-net-exposure quarterfinalist won twice. Across all participating teams,
the most buff-exposed team reached two finals and won one title, and six of the ten exited before
the quarterfinals. T1’s pools were the broadest among quarterfinalists in 2022–2025, and their
ranks from least to most meta-concentrated were 2, 1, 1, and 3. None of T1’s buff exposure came
from the most-contested decile of pre-Worlds presence (Section 4.1). Pooled across these four years
and weighted by raw buff exposure, 64% came from champions with at least 20% presence in all
recorded games during the 100 days before the year’s first coded patch was released. This share
ranged from 17% to 79% across years. In each year, 65–94% came from champions also net-buffed
in at least one other quarterfinalist’s pool, using each team’s own unplayed versions. For example,
in 2022, Lee Sin made up 28% of T1’s jungle picks and 65% of its buff exposure across roles. After
a descriptive adjustment for breadth and meta concentration with the regression of Section 4.1, T1
ranked first among quarterfinalists in 2022 and 2025, third in 2023, and fourth in 2024. Although
these data locate where T1’s buff exposure came from, they show neither why particular champions
were buffed nor any preferential treatment, and we do not test for such treatment. The T1 case
thus makes differential exposure visible around high-profile outcomes but does not identify an effect
on who won Worlds. More broadly, whether teams differ systematically in buff exposure cannot be
settled from these data. The answer depends on whether renamed teams count as one organization
and rests largely on a single lineage (Appendix E).

The most negative net exposure among quarterfinalists. Focusing on the most buff-exposed
team can overlook teams whose frequently picked champions were nerfed. We therefore select, for
each year, the quarterfinalist with the lowest net exposure (Table 2). The table also gives the
number of coded patches newer than each team’s last officially played version. A negative net
exposure means that, after combining buffs and nerfs, the coded changes weakened the champions
the team had been playing.



                                                 11

                 Table 1: The quarterfinalist with the highest buff exposure each year.

             Year   Most buff-exposed quarterfinalist     Finish            Worlds winner
             2016   EDward Gaming                         Quarterfinal      SK Telecom T1
             2017   Longzhu Gaming                        Quarterfinal     Samsung Galaxy
             2018   Fnatic                                Runner-up        Invictus Gaming
             2019   FunPlus Phoenix                       Winner           FunPlus Phoenix
             2020   DRX                                   Quarterfinal    DAMWON Gaming
             2021   MAD Lions                             Quarterfinal     EDward Gaming
             2022   T1                                    Runner-up              DRX
             2023   T1                                    Winner                  T1
             2024   T1                                    Winner                  T1
             2025   T1                                    Winner                  T1


    Six of these ten teams lost in the quarterfinals, two in the semifinals, and one reached the final
and lost it. One, Samsung Galaxy in 2017, won the title. The most negative exposure among
quarterfinalists thus did not preclude a championship, just as high buff exposure did not guarantee
one. The recent cases were Weibo Gaming in 2023 (−1.68 SD), Top Esports in 2024 (−2.07 SD),
and Anyone’s Legend in 2025 (−1.16 SD). Each was eliminated by T1, the most buff-exposed
quarterfinalist in those years. T1 beat Weibo in the final and the other two in the quarterfinals. As
with the T1 case, these pairings do not show what would have happened under another patch.
    The identity of the most exposed team depends on the question asked. Among quarterfinalists,
lowest net exposure and highest nerf exposure identify the same team in eight of ten years. Across
all participating teams, the team with the lowest net exposure exited before the quarterfinals in five
of ten years and never won. Together, the two perspectives make clear why scrutiny should cover
the whole field and both directions of change.

              Table 2: The quarterfinalist with the most negative net exposure each year.

             Year   Lowest-net-exposure quarterfinalist    Net (SD)      Versions   Finish
             2016   Cloud9                                    −1.78            3    QF
             2017   Samsung Galaxy                            −1.19            3    Winner
             2018   KT Rolster                                −1.88            4    QF
             2019   Invictus Gaming                           −1.80            4    SF
             2020   G2 Esports                                −1.73            3    SF
             2021   Cloud9                                    −1.42            4    QF
             2022   Rogue                                     −1.07            3    QF
             2023   Weibo Gaming                              −1.68            6    Runner-up
             2024   Top Esports                               −2.07            3    QF
             2025   Anyone’s Legend                           −1.16            3    QF




5    Discussion
Late rulemaking is a governance decision. The authority to alter champions shortly before
Worlds is authority over the resources with which teams compete. Our evidence locates an observable
distribution of those changes. Teams more reliant on widely contested champions have more negative
net exposure, and greater buff exposure is associated with additional bans on buffed champions,
although the size of this association depends on how pick share is modeled. These patterns give

                                                  12

concrete content to the institutional concern that the game owner also stages the championship.
A patch can pursue legitimate balance goals while imposing unequal adjustment demands. The
publisher should explain how it weighs competitive stability, adaptation, champion diversity, and
the viewing experience when exercising that authority.

Accountability should not require a lost-title counterfactual. A team eliminated after late
changes cannot show from its elimination alone that it would have advanced without those changes.
Likewise, a winning team’s high buff exposure does not show that the publisher favored it. Our
outcome analysis does not settle such disputes in either direction. Even after pooling ten events,
the association between exposure and winning remains uncertain. Under our simulation model,
per-game associations smaller than about 3.4 pp in either direction are detected less than 80% of the
time, which corresponds to roughly 6.3 pp in an evenly matched best-of-five under the illustrative
conversion. More fundamentally, a dispute about a particular title concerns a single event without
an observable counterfactual. Larger samples can sharpen estimates of average effects, but not the
answer for one championship. This is one reason to set procedural standards that do not depend
on proving that a patch changed who won. The legitimacy of a decision process can be examined
through its timing, stated objectives, evidence, and response to objections before a disputed result
occurs. That examination should also include the teams with the most adverse exposure, which
draw little attention once they are eliminated.

From publishing changes to explaining decisions. Riot’s patch notes already discuss
professional-play goals (Riot Games, 2023a, 2024a), and its published criteria state when pro-
fessional presence calls for a nerf and how buffs serve diversity targets (Riot Games, 2020b,a). That
is a meaningful step, and our results show that measured net exposure is partly predictable from
team pools. Predictability, however, is not accountability. A team specialized in the meta can expect
its champions to be targets, but not which changes will arrive or whether they will come before or
after its last official matches. The public materials we reviewed document no independent route for
contesting a trade-off made against it. A governance record should go further. It should identify
the intended competitive problem, the alternatives considered, the anticipated team-level incidence,
and the reasons for proceeding so close to the event. Our exposure measure offers one reproducible
input to such a record. It is feasible for the publisher, which knows the changes it is planning, while
teams’ recent picks are public. Estimates are available while changes are being designed. Once
teams have played their last official games, the exposure measures we propose here can be computed
exactly before the tournament begins, without any forecast. A useful disclosure would cover all
qualified teams, distinguish buffs from nerfs, record the patch versions each team has played, and
show sensitivity to coding and pool definitions. It should also acknowledge item and system changes
omitted here. Such a record would allow outside analysts and participants to question the decision
on shared evidence. Disclosure alone provides no authority to seek reconsideration.

Procedural safeguards before competition.              We propose four linked safeguards.

  1. An earlier commitment and a defined freeze. Riot already aims to minimize large and
     systemic changes in the lead-up to Worlds (Riot Games, 2020b). A defined freeze would make
     that commitment checkable. Announce the championship patch timetable in advance and
     allow a meaningful preparation interval after substantive changes are fixed. State narrow
     exceptions for critical bugs or competitive exploits, with published reasons for using them.
     Our analysis does not identify an optimal number of weeks.


                                                  13

    2. A team-level impact statement. Before the patch is locked, publish its goals, the trade-offs
       among them, and team-level exposure of the kind described above, with its sensitivity to
       coding. Update the statement as teams qualify and changes are revised. Distinguish estimates
       made while teams’ pools and the set of qualified teams could still change from exact figures
       computed after teams’ last official games.

    3. Independent review with participant representation. Give a panel with player and
       team representation access to the proposed changes and their rationale, with independence
       from both event promotion and the patch’s authors. Publish its recommendation and the
       publisher’s reasoned response. The panel should assess consistency with declared criteria, with
       conflicts of interest disclosed.

    4. A time-bounded route to challenge. Specify who can object, what evidence is required,
       who reviews the objection, and when a decision must be issued before Worlds. Permit concerns
       about procedure or concentrated exposure. Retain decisions and responses for retrospective
       review.

    These safeguards are proposals motivated by the concentration of authority and the observed
incidence. Earlier freezes can lock in an imbalance that a later patch would have corrected, and
teams have incentives to defend their own preferred champions. Review therefore needs common
criteria, not a veto for any adversely exposed team. Equal numerical exposure is not the policy
objective, since balancing dominant champions and rewarding adaptation can be legitimate. Instead,
the objective is a timely, reviewable explanation of why these changes, with these consequences,
belong immediately before the championship. We do not catalog every existing consultation channel.
The proposed standard concerns what participants and outsiders should be able to inspect and
contest.


6     Limitations
Inference. Only ten events support the event-bootstrap intervals, and teams recur across them.
Ratings and exposure are measured with uncertainty that the conditional power simulation does not
propagate. Serial dependence, model misspecification, and observational confounding can also affect
inference. The associations do not separate pool style from the length of a team’s patch window.
Champion comparisons and secondary models are exploratory, their p-values are not corrected for
the number of analyses, and the cases compare teams selected post hoc from quarterfinalists.

Measurement. Exposure counts direct champion changes only, and item, rune, and system
changes can reinforce or offset them. Future work could extend exposure to items and runes.
Leaguepedia scoreboards record each player’s final items and runes in professional games. Each
team’s pre-Worlds builds could then weight item and rune changes, as pick shares weight champion
changes here. Changes in purchase rates after each patch could check the coded directions, as
changes in pick-and-ban presence do for champions. Human validation rests on one coder, the
author, and on first-pass codes. The game-data check uses a heuristic direction rule and cannot
see changes the game data do not record. Magnitude codes are less reliable than directions, and
agreement does not validate their assumed spacing, although the main results do not depend on
magnitudes. Pools observed before Worlds may already reflect adaptation to announced patches.
The 2025 eligibility correction accounts for prior picks under fearless draft, but does not model
every strategic consequence of that format. Excess bans and pick advantage are jointly determined


                                                  14

by both teams, and the size of the ban association depends on how pick share is modeled. The
association between meta concentration and buff exposure depends on how presence is defined and
on allowing for dependence within a Worlds, whereas its associations with nerf exposure and net
exposure do not.

Data. The 547 games restored from Leaguepedia cannot themselves be checked against Oracle’s
Elixir. The two sources agree closely on the games both hold, and games that neither source records
are not recovered. The record corrections follow fixed rules, but the sources behind them are not
fully independent, because Leaguepedia and the statistics services draw partly on the same official
match data. Games whose winners the two sources record differently are excluded although they
were actually played, and one of them falls within a participant’s pre-Worlds window (Appendix A).

Scope. The balancing criteria we cite were published in 2020, and we did not assess whether
individual patches followed them. We cannot infer publisher intent, causal title effects, or perceived
fairness, and we have not tested whether the proposed safeguards would work.


7    Conclusion
Even at its premier championship, LoL combines late changes to the game with publisher control
over the event. Across ten Worlds tournaments, those changes intersected unevenly with team pools
and were associated with differences in opponent bans. Net exposure was more negative for teams
whose pools concentrated on the contested meta, including regional winners. Looking at both the
most buff-exposed and the most negatively exposed quarterfinalists makes the distribution visible
beyond the title winner. Our analysis of match results does not resolve whether that distribution
changed who won. Accountability should therefore begin before play, with an earlier commitment,
explicit assessment of team-level incidence, independent scrutiny, and a usable process for challenging
decisions. The warning is about concentrated discretion over competitive conditions. The remedy is
to make its exercise visible, justified, and contestable.


Ethics statement
This study uses publicly available records of professional matches and publicly released patch notes.
It involves no private data and no interaction with players, teams, or the publisher. We name teams,
including T1 and the quarterfinalists in Table 2, because the governance questions concern specific,
publicly visible championships. Naming them is not intended to diminish any team’s achievements.
Championships are won by players and staff who adapt to whatever version of the game is in place,
and our analysis provides no evidence that any title was undeserved or that the publisher favored
any team. T1 features prominently because it was the most buff-exposed quarterfinalist in four
consecutive years. We use it as an illustrative case to show why late rule changes deserve procedural
scrutiny, with the aim of contributing to a fairer path for esports, not of questioning particular
results. Likewise, the quarterfinalists with the most negative net exposure are included to show
adverse exposure that is easily overlooked, not to explain or excuse their results.


Data and code availability
Match data are available from Oracle’s Elixir (Sevenhuysen, 2026). The 547 games restored from
Leaguepedia (Leaguepedia contributors, 2026) are included in the repository under Leaguepedia’s

                                                  15

CC BY-SA 3.0 license. The coded patch notes, validation data, analysis code, and all derived tables
are available in a public repository at https://github.com/haewoon/lol-worlds-patch-accou
ntability.


Use of AI tools
The research idea originated with the author. AI assistants (Claude from Anthropic and Codex
from OpenAI) helped with coding and writing. They wrote and reviewed analysis code and revised
parts of the manuscript. Patch notes were also coded by LLM agents, as described in Section 3.2
and validated in Appendix B. The author checked all code, analyses, and text, and takes full
responsibility for the content of this paper.


References
Jim Albert, Jay Bartroff, Roger Blandford, Dan Brooks, Josh Derenski, Larry Goldstein, Anette
  Hosoi, Gary Lorden, Alan Nathan, and Lloyd Smith. Report of the committee studying home
  run rates in Major League Baseball. Technical report, Major League Baseball, 2018. URL
  https://www.mlb.com/press-release/major-league-baseball-receives-report-on-inc
  reased-home-run-rate-278136100. Commissioned by the Commissioner of Baseball.

Howard S. Bloom. Minimum detectable effects: A simple way to report the statistical power of
 experimental designs. Evaluation Review, 19(5):547–556, 1995. doi: 10.1177/0193841X9501900504.

Ralph Allan Bradley and Milton E. Terry. Rank analysis of incomplete block designs: I. The method
  of paired comparisons. Biometrika, 39(3/4):324–345, 1952. doi: 10.1093/biomet/39.3-4.324.

A. Colin Cameron, Jonah B. Gelbach, and Douglas L. Miller. Bootstrap-based improvements for
  inference with clustered errors. The Review of Economics and Statistics, 90(3):414–427, 2008.
  doi: 10.1162/rest.90.3.414.

A. Colin Cameron, Jonah B. Gelbach, and Douglas L. Miller. Robust inference with multiway
  clustering. Journal of Business & Economic Statistics, 29(2):238–249, 2011. doi: 10.1198/jbes.201
  0.07136.

EunYi Chung and Joseph P. Romano. Exact and asymptotically robust permutation tests. The
 Annals of Statistics, 41(2):484–507, 2013. doi: 10.1214/13-AOS1090.

CommunityDragon. CommunityDragon: Extracted League of Legends game files. https://raw.co
  mmunitydragon.org, 2026. Champion .bin.json files by patch; accessed September 2026.

Bradley Efron and Robert J. Tibshirani. An Introduction to the Bootstrap. Chapman & Hall, New
  York, 1993.

Rodney Fort and James Quirk. Cross-subsidization, incentives, and outcomes in professional team
 sports leagues. Journal of Economic Literature, 33(3):1265–1299, 1995.

Games of Legends. Games of Legends: League of Legends esports statistics. https://gol.gg, 2026.
 Game pages; accessed September 2026.




                                                16

Simon Gardiner, Jim Parry, and Simon Robinson. Integrity and the corruption debate in sport:
  Where is the integrity? European Sport Management Quarterly, 17(1):6–23, 2017. doi: 10.1080/
  16184742.2016.1259246.

Fabrizio Gilardi, Meysam Alizadeh, and Maël Kubli. ChatGPT outperforms crowd workers for
  text-annotation tasks. Proceedings of the National Academy of Sciences, 120(30):e2305016120,
  2023. doi: 10.1073/pnas.2305016120.

Phillip Good. Permutation, Parametric, and Bootstrap Tests of Hypotheses. Springer, New York,
  third edition, 2005.

Yuzi He, Christopher Tran, Julie Jiang, Keith Burghardt, Emilio Ferrara, Elena Zheleva, and
  Kristina Lerman. Heterogeneous effects of software patches in a multiplayer online battle arena
  game. In Proceedings of the 16th International Conference on the Foundations of Digital Games,
  pages 1–9, 2021. doi: 10.1145/3472538.3472550.

M. O. Hill. Diversity and evenness: A unifying notation and its consequences. Ecology, 54(2):
 427–432, 1973. doi: 10.2307/1934352.

John T. Holden, Anastasios Kaburakis, and Ryan M. Rodenberg. The future is now: Esports policy
  considerations and potential litigation. Journal of Legal Aspects of Sport, 27(1):46–78, 2017. doi:
  10.1123/jlas.2016-0018.

Lou Jost. Entropy and diversity. Oikos, 113(2):363–375, 2006. doi: 10.1111/j.2006.0030-1299.14714.x.

Chris Judde, Ross Booth, and Robert Brooks. Second place is first of the losers: An analysis of
 competitive balance in Formula One. Journal of Sports Economics, 14(4):411–439, 2013. doi:
 10.1177/1527002513496009.

Veli-Matti Karhulahti. Reconsidering esport: Economics and executive ownership. Physical Culture
  and Sport. Studies and Research, 74(1):43–53, 2017. doi: 10.1515/pcssr-2017-0010.

Artian Kica, Andrew La Manna, Lindsay O’Donnell, Tom Paolillo, and Mark Claypool. Nerfs,
  buffs and bugs – analysis of the impact of patching on League of Legends. In Proceedings of the
 International Conference on Collaboration Technologies and Systems (CTS), pages 128–135, 2016.
  doi: 10.1109/CTS.2016.0039.

Leaguepedia contributors. Leaguepedia: League of Legends esports wiki. https://lol.fandom
  .com, 2026. ScoreboardGames and ScoreboardPlayers tables via Special:CargoExport, accessed
  September 29, 2026; content licensed CC BY-SA 3.0.

Liquipedia contributors. Liquipedia: League of Legends wiki. https://liquipedia.net/leagueo
  flegends/, 2026. Series results; accessed September 30, 2026; content licensed CC BY-SA 3.0.

GianCarlo Moschini. Incentives and outcomes in a strategic setting: The 3-points-for-a-win system
  in soccer. Economic Inquiry, 48(1):65–79, 2010. doi: 10.1111/j.1465-7295.2008.00177.x.

Walter C. Neale. The peculiar economics of professional sports: A contribution to the theory of the
 firm in sporting competition and in market competition. The Quarterly Journal of Economics, 78
 (1):1–14, 1964. doi: 10.2307/1880543.

Riot Games. /dev: Balance framework update. https://www.leagueoflegends.com/en-gb/news
  /dev/dev-balance-framework-update/, 2020a. June 30, 2020; accessed September 29, 2026.

                                                 17

Riot Games. /dev: Balancing for pro play. https://www.leagueoflegends.com/en-us/news/dev
  /dev-balancing-for-pro-play/, 2020b. August 20, 2020; accessed September 29, 2026.

Riot Games. Riot Games Tech Blog: Artificial latency for remote competitors. https://lolesports
  .com/en-GB/news/riot-games-tech-blog-artificial-latency-for-remote-competitors,
  2022. LoL Esports; accessed September 29, 2026.

Riot Games. Patch 13.19 notes. https://www.leagueoflegends.com/en-gb/news/game-updat
  es/patch-13-19-notes/, 2023a.

Riot Games. Announcing Worlds 2023 venues, dates, and ticket sales. https://lolesports.com/e
  n-US/news/announcing-worlds-2023-venues-dates-and-ticket-sales, 2023b.

Riot Games. 2023 Worlds Qualifying Series. https://lolesports.com/en-US/news/2023-world
  s-qualifying-series, 2023c.

Riot Games. Patch 14.18 notes. https://www.leagueoflegends.com/en-us/news/game-updat
  es/patch-14-18-notes/, 2024a. September 10, 2024; accessed September 24, 2026.

Riot Games. Dispute resolution for Riot Games’ esports (EMEA). https://competitiveops.rio
  tgames.com/en-US/dispute-resolution-emea, 2024b. November 7, 2024; accessed September
  24, 2026.

Riot Games. Fearless draft takes over 2025. https://lolesports.com/en-PH/news/fearless-d
  raft-takes-over-2025, 2025.

Riot Games. Data Dragon. https://developer.riotgames.com/docs/lol, 2026. Champion data
  files by patch version; accessed September 2026.

Simon Rottenberg. The baseball players’ labor market. Journal of Political Economy, 64(3):242–258,
  1956. doi: 10.1086/257790.

Tobias M. Scholz. eSports is Business: Management in the World of Competitive Gaming. Palgrave
  Pivot, Cham, 2019.

Tim Sevenhuysen. Oracle’s Elixir: LoL esports stats. https://oracleselixir.com, 2026. Accessed
  September 2026.

Stefan Szymanski. The economic design of sporting contests. Journal of Economic Literature, 41
  (4):1137–1187, 2003. doi: 10.1257/jel.41.4.1137.

T. L. Taylor. Raising the Stakes: E-Sports and the Professionalization of Computer Gaming. MIT
  Press, Cambridge, MA, 2012.

The International Football Association Board. Circular No. 30: Decisions of the 139th Annual
 General Meeting. https://downloads.theifab.com/downloads/circular-30?l=en, 2025.
 March 26, 2025.

The International Football Association Board. The IFAB Organisation. https://www.theifab.co
  m/organisation/, n.d. Accessed September 24, 2026.

Matthew D. Webb. Reworking wild bootstrap-based inference for clustered errors. Canadian Journal
 of Economics, 56(3):839–858, 2023. doi: 10.1111/caje.12661.


                                               18

Caleb Ziems, William Held, Omar Shaikh, Jiaao Chen, Zhehao Zhang, and Diyi Yang. Can large
  language models transform computational social science? Computational Linguistics, 50(1):
 237–291, 2024. doi: 10.1162/coli_a_00502.


A     Games restored from Leaguepedia
Oracle’s Elixir does not record some games that Worlds participants played before the event. We
compared it with Leaguepedia’s scoreboard tables (Leaguepedia contributors, 2026) over the 365
days before each Worlds, the window of the pre-event ratings. Matching proceeds in two stages.
First, a Leaguepedia game is matched to an Oracle’s Elixir game when the same ten champions were
picked within 36 hours. Matches are one-to-one and pair the same game of a series first, because
teams occasionally repeat a draft in the next game, and then the nearest in time. Leaguepedia
team names are linked to Oracle’s Elixir team identifiers from these matches only, and only when
at least three matches and 90% of the name’s matches point to one identifier, within the year or
otherwise across years. Other names keep a separate identifier. The links recover every participant
of every Worlds. Second, an unmatched game may match a remaining Oracle’s Elixir game of the
same two linked teams within 36 hours when at least eight of the ten picks agree, which allows for a
pick recorded differently. An unmatched game is restored when a participant of that year’s Worlds
played in it and it belongs to a competition of the kinds Oracle’s Elixir records. These are regional
leagues with their playoffs, qualifiers, and cups, domestic and third-party cups such as the Demacia
Cup, KeSPA Cup, NEST, and IEM, and international events, including Rift Rivals and the 2016
International Wildcard Qualifier, which Oracle’s Elixir does not cover at all. National-team events,
showmatches, and one-off invitationals are not restored. Where Oracle’s Elixir holds games of the
same two teams within 36 hours, only the surplus is restored, because the same game may carry a
different pick record. Restored games of such a partly recorded series take the series’ Oracle’s Elixir
patch. Opponents that appear only in restored cup games take the cup as their league in the rating
model, as teams that appear only in the cups Oracle’s Elixir records already do.
     This adds 547 games: 185 from the LPL, 147 from Rift Rivals, 116 from other regional leagues
and their cups, 75 from domestic and third-party cups (including Brazil’s Superliga ABCDE), 23
from the 2016 International Wildcard Qualifier, and one from MSI. Of these, 488 are from 2016–2019.
On the 15,793 participants’ games matched in both sources, Leaguepedia’s first-listed team is the
blue side in all of them, and the sources agree on the winner in 99.99% and on the set of bans in
99.7%. Of the 15,518 games for which both record a patch, they agree on it in 99.8%, and the
32 differences are each one version apart. These rates describe the games both sources hold. The
restored games themselves cannot be checked against Oracle’s Elixir. Restoration changes the last
officially played version of seven team-years: INTZ and Albus NoX Luna in 2016, EDward Gaming,
Royal Never Give Up, and Team WE in 2017, Ascension Gaming in 2018, and MEGA in 2019. It
also changes the 100-day pools of 55 team-years, and four team-years that had fewer than ten games
in Oracle’s Elixir now have eligible pools. The restored games are in the replication files with their
Leaguepedia identifiers, under Leaguepedia’s CC BY-SA 3.0 license.
     Oracle’s Elixir itself contains records that fail internal checks. Table 3 lists the problems, the
rule applied to each, and the number of records affected, and the replication files list every record
with its evidence. In total, 93 records are removed, 39 winners set, 17 games excluded, and 5 records
moved. A record that shares statistics across drafts can also appear in the copy and winner rows of
the table. Two records hold one game when they have identical player rows (players, champions,
and results), game length, and start time. They also hold one game when they share the draft,
game length, and each player’s kills, deaths, assists, gold, and result, even if player names or a

                                                  19

few seconds of start time differ. A shared draft alone does not make two records a copy. At most
one record is retained per copy group. If the records name different team pairs and Leaguepedia
confirms none, the whole group is removed. Removing copies also allows restoration of displaced
games, such as game 2 of EDward Gaming’s 2018 Demacia Cup series against Shadow Cream.
    For results, an Oracle’s Elixir record counts as one source, whether we read its result or its
statistics. Its statistics name the side with at least two more towers destroyed and more gold. A
missing winner is set only when at least two sources agree and none contradicts. The other sources
are the Leaguepedia record, a Games of Legends game page, and a Liquipedia series score that
forces the result given the other games of the series. We do not use Liquipedia’s order of maps,
because it conflicts with both other sources in several 2018 LDL series. Games whose recorded
winner differs from Leaguepedia’s are therefore excluded, and statistics copied from another game
are not used. As a consistency check, the statistics rule names a side in 85,721 of the 90,458 Oracle’s
Elixir games of 2016–2025 with one recorded winner and agrees with that winner in 99.71%. This is
agreement within Oracle’s Elixir, not accuracy against another record. Two of the relabeled records
are 2023 Coupe de France games of Team BDS Academy recorded as Team BDS. No correction
touches a Worlds game.
    Two games that participants played are missing from the data. The first is game 1 of the 2016
Demacia Cup final, won by EDward Gaming according to Leaguepedia and Liquipedia’s 3–0 series
score but by I May according to Oracle’s Elixir. The second is game 3 of Snake Esports’ 2–1 win
over Invictus Gaming in the 2017 Demacia Championship, which Oracle’s Elixir records as a copy
of game 2 and neither source’s scoreboard holds.

                            Table 3: Corrections to Oracle’s Elixir records.

    Problem                          Rule                                               Result
   Copies naming the same teams      keep one record                                    41 removed
   Copies carrying another game’s    keep the record whose team rows fit its            3 removed
   team rows                         players
   Copies naming different team      keep the record whose pair Leaguepedia             3 kept, 49
   pairs (18 groups, from Benelux,   confirms                                           removed
   Northern European, and
   Taiwanese competitions)
   Statistics shared across drafts   keep only when Leaguepedia records the             6 kept
   (5 groups, 22 records)            same winner
   Winner differs from               sources contradict                                 13 excluded
   Leaguepedia (13 games)
   No winner recorded (42 games,     set when two sources agree and none                39 set, 3 excluded
   35 of them from the 2018 LDL      contradicts
   finals)
   Team rows from another game       keep without bans when Leaguepedia, the            4 kept, 1
   (5 records with a recorded        result, and the statistics agree                   excluded
   winner)
   Wrong team label                  move the side to the team Leaguepedia names        5 moved
                                     when at least three of its five players are that
                                     team’s regulars and at most one is a regular
                                     of the recorded team (regulars: players in at
                                     least 20% of the team’s other games within
                                     180 days before or after the game)

   A scan of the 16,531 games that participants played in the 365 days before Worlds finds 54


                                                    20

in which a participant used at most one of its regular players (57 participant–game records). For
the 33 games (34 records) from Oracle’s Elixir, the team agrees with the matched Leaguepedia
game. The other 21 (23 records) were restored from Leaguepedia and keep its labels. They are
earlier-season rosters, substitutes, and academy rosters that an organization entered under its own
name, for example in the KeSPA Cup and the Demacia Cup, and they count as the team’s games.
The scan flags unusual lineups but does not establish that no other team-label error remains.


B     Patch-note coding
Procedure. LLM agents coded the patch notes on September 23, 2026 (Claude Opus 5.5, model
identifier claude-opus-5-5, Anthropic), run as independent sub-agents in Claude Code. Five
agents each coded the patches of two consecutive tournament years, from 2016–17 to 2024–25. A
sixth agent independently re-coded 2019, 2022, and 2025 for reliability. Each agent retrieved the
notes itself, using official Riot patch notes, through the Internet Archive for older patches, and
the League of Legends Wiki patch pages for hotfixes and exact numbers. Agents included hotfixes
released before the start of that year’s Worlds. The instructions began: “Work from the patch-note
TEXT only (blind coding): do not use or look up esports results, which teams won, or what pro
players picked.” Agents were told not to open any other file in the project. The full prompts are in
the replication files.

Coding scheme. For every champion changed in a patch, the agent combined all lines into one
net judgment. It recorded direction as buff (net power increase), nerf (net power decrease), adjust
(mixed or sidegrade), rework (visual or gameplay update with unclear net effect), or bugfix. For
buffs and nerfs it recorded magnitude as 1 for small changes, roughly one number and under 10% of
one ability or stat, 2 for moderate ones, several numbers or a meaningful change to a core ability or
base stat, and 3 for large ones, a multi-part change clearly meant to move the champion’s viability.
It also recorded pro_targeted, whether the notes say the change targets professional or high-level
play, hotfix, and a summary of at most 20 words. A later hotfix to the same champion within
a patch is a separate row. Changes to modes other than Summoner’s Rift were excluded. Three
rows describing ARAM-only changes were removed afterward and are listed in the replication files.
Table 4 summarizes the codes.

Audit. We audited every tool call of the six agents. Their web searches all concerned locating patch
notes or hotfixes (e.g., “League of Legends patch 12.18 hotfix September 2022 mid-patch”), and every
page they fetched was on leagueoflegends.com, the League of Legends Wiki, or web.archive.org.
No esports-results site was accessed. No agent opened the match data, any analysis output, or
another agent’s coding file. Because a language model may carry knowledge of esports history
from pre-training, blindness here is procedural, not absolute. The game-data check below does not
depend on any language model.

Human validation. The author coded a stratified sample of 120 changes, 12 per year, with the
same scheme and without access to the LLM codes. A coding page showed the scheme’s definitions
and listed, for each change, the numeric lines extracted from the official notes, the release date,
whether the row was a hotfix, and a link to the full notes. Direction agreed in 105 of the 120 changes
(87.5%) and the sign (buff, nerf, or neither) in 107 (89.2%, κ = 0.84). Signed scores correlated at
0.84. Among the 64 changes that both coders coded as the same buff or nerf, magnitude agreed
exactly in 75% and within one level in all. Of the 15 disagreements, 11 had an adjustment code


                                                 21

             Table 4: Coded Summoner’s Rift champion changes, 2016–2025 (40 patches).

                                       Direction        Changes
                                       Buff                 358
                                       Nerf                 262
                                       Adjustment            54
                                       Rework                10
                                       Bug fix              406
                                       Total              1,090


on one side, typically for changes that mix increases and decreases, and 2 were between a buff
and a rework or bug fix. The one sign reversal arose where the coding page omitted the notes’
explanatory text, and the author coded a stronger ally shield for Hwei in patch 14.18 as a nerf. For
one hotfix row (Orianna, 7.16), the coding page also displayed the main-patch changes. We report
these first-pass codes without adjudication.

Reliability. A separately run LLM coder using the same model re-coded 2019, 2022, and 2025, a
total of 309 champion–patch pairs. Sign agreement was 99.4% (κ = 0.99), agreement among pairs
where either coder recorded a buff or nerf 98.9%, and the correlation of signed scores 0.97. Team
net exposures computed from the two codings correlate at 0.99.

Game-data check. To check direction independently of the notes’ wording, we compared each
coded champion’s game values in the patch with those in the preceding patch. For 2016–2018 we
used Riot’s official Data Dragon (Riot Games, 2026), which hold base statistics, ability cooldowns,
costs, and ranges, and unnamed ability values. For 2019–2025 we used the game data extracted
by CommunityDragon (CommunityDragon, 2026), which hold base statistics and named ability
values and coefficients. We excluded hotfix rows (56) and patches 10.17 and 10.18 (40 rows), since
neither source holds 10.17. Because the snapshots reflect each patch at release, a mid-patch hotfix
to the preceding patch first appears in the next snapshot. We therefore also excluded 17 changes
to champions hotfixed on Summoner’s Rift during the preceding patch, listed in the replication
files. Only Summoner’s Rift values were compared, with values of other modes identified by name
markers in the game data. This left 977 changes. A changed value counted as stronger if it grew in
magnitude, except cooldowns, costs, delays, cast times, recharge times, and required counts, which
count as stronger when they fall. Tooltip-only values were ignored. Rank-dependent values were
compared over the ability’s recorded number of ranks, or ranks 1–5 where the game data do not
record it. Values whose rank-by-rank changes differed in sign were treated as reshaped. This rule
is a heuristic. It counts changed values, not their size, and cannot see changes the game data do
not record, such as passive abilities in Data Dragon. Table 5 cross-tabulates the codes against the
direction of the numbers for the 977 comparable non-hotfix changes. Its columns “Only up” and
“Only down” refer to directional values, which may coexist with reshaped values, and “Reshaped”
contains no directional change. We call a change one-directional when every value with a directional
change moved the same way, and 79 of the 450 such changes also contain reshaped values. Counting
any other code as a mismatch, the coded sign matched the one-directional data in 94.9% of the 450
changes (91.1% with Data Dragon, 96.2% with CommunityDragon) and in 97.8% of the 371 without
reshaped values. Most mismatches are changes coded as adjustments, reworks, or bug fixes. Among
the 434 one-directional changes coded as buffs or nerfs, the sign matched in 98.4%. Of changes
coded as buffs, 74% showed only increases and 1.8% only decreases. Of nerfs, 76% showed only

                                                   22

decreases and 0.4% only increases. Most of these seven contradictions, six buffs and one nerf, reflect
the limits of the game data or the rule, for example a passive buff that Data Dragon does not record
alongside a recorded ability nerf. Of changes coded as bug fixes, 95% showed no numeric change.
In the author’s sample, 110 changes were comparable and 55 were one-directional. On these same
changes the coded sign matched in 96.4% for the LLM codes and 90.9% for the author’s codes, and
in 100% and 97.8% on the 46 without reshaped values.

     Table 5: LLM codes against game-data directions between consecutive patches (977 changes).

                                                   Game values
                 LLM code     Only up    Only down    Mixed   Reshaped    No change
                 Buff              245            6      25          18          39
                 Nerf                1          182      30           8          17
                 Adjustment          4            5      32           2           8
                 Rework              1            0       8           0           0
                 Bug fix             5            1       0          12         328



Coding sensitivity. We reran the entire analysis pipeline, from pre-tournament ratings through
the ban models, power simulations, and permutation calibration, under three alternative codings
(Table 6, where bracketed values are 95% event-bootstrap intervals). In (A), the 23 changes whose
game values moved in only one direction but were not coded with that sign take the direction of the
numbers. A reversed sign keeps its magnitude, and a formerly unsigned code receives magnitude 1.
In (B), every comparable change takes its direction from the numbers, and changes whose values
are mixed, reshaped, or unchanged score zero. Signed changes keep the LLM magnitude, or 1 if
newly signed. Changes without comparable game data, namely hotfixes, patches 10.17–10.18, and
champions hotfixed during the preceding patch, keep their LLM codes. B is therefore a stress test
of the coded directions, not an LLM-free coding. Because it discards changes the game data do
not record, such as passive changes before 2019, it is not a correction either. In (C), magnitudes
are ignored, and each buff scores +1 and each nerf −1. Across the three codings, nerfs remain
concentrated on the contested meta, the ban interaction for buffed champions remains, the outcome
interval still includes zero, the null rejection rate stays near 5%, and the 80% detection threshold
stays near 3.4 pp per game. The most buff-exposed quarterfinalists still reach six finals and win
four titles, with T1 in each year from 2022 to 2025. The most negatively exposed quarterfinalists
reach two finals and win one title under A and C, as in the main coding. Under B, the 2017 team is
Longzhu Gaming instead of Samsung Galaxy, leaving one final and no title. Under B, the identity
of these teams changes in three and two of the ten years, respectively. Variant B weakens the meta
slope and the share of top-decile champions nerfed, because Riot’s changes to contested champions
often mix increases and decreases and B scores them as zero. The buff coefficient in the model with
separate buff and nerf exposure stays at +2.2 pp under A but falls to +0.7 pp under B. B removes
many buffs that even the official game data cannot see. Of the 88 buffs that B removes or reverses,
39 show no change at all in the game data. Before 2019, for example, Riot’s Data Dragon did not
record passive abilities, and Jarvan IV’s shorter passive cooldown in patch 8.19 counts as no change.
The buff coefficient is therefore sensitive to coding and should not be read as evidence.




                                                 23

                        Table 6: Main results under three alternative codings.

                                                      Main            A              B            C
  Changes recoded (of 1,090)                             –            23          160           369
  Team net exposure, r with main                         1          0.99         0.92          0.96
  Pre-Worlds picks nerfed / buffed (%)          33.4 / 7.5    33.3 / 7.8   28.3 / 6.1    31.9 / 7.5
  Top-decile champions nerfed / buffed (%)          52 / 1        52 / 2       45 / 2        50 / 1
  Meta concentration → net exposure (SD)            −0.40         −0.39        −0.30         −0.41
  Regional winners: median range (SD)                 1.80          1.79         1.99          1.48
  Regional winners: meta–exposure r                 −0.50         −0.46        −0.41         −0.49
  Ban interaction, buffed (pp; p)            +11.8 (0.004) +11.8 (0.003) +9.7 (0.003) +11.3 (0.007)
  Ban interaction, other (pp; p)              −2.5 (0.055) −2.5 (0.056) −2.1 (0.129) −2.3 (0.087)
  Net exposure → win (pp per SD)                     +1.3          +1.3         +1.4          +1.3
    interval                                  [−0.9, +3.7] [−0.9, +3.6] [−0.4, +3.2] [−1.0, +3.5]
    permutation p                                    0.333         0.326        0.301         0.356
    null rejection rate (%)                            5.1           5.2          5.1           5.1
    80% detection threshold (pp)                       3.4           3.4          3.4           3.4
  Buff exposure → win (pp; p)                 +2.2 (0.111) +2.2 (0.114) +0.7 (0.587) +2.4 (0.079)
  Most buff-exposed QF team: finals / titles         6/4           6/4          6/4           6/4
  Lowest-net QF team: finals / titles                2/1           2/1          1/0           2/1


C     Pre-tournament strength and robustness
Table 7 evaluates the rating model on Worlds games. Its two hyper-parameters are the half-life of
the down-weighting (120, 240, or 480 days) and the penalty on team deviations (1, 2, 4, 8, 16, or
32). The main rating uses the pair with the lowest log loss over all Worlds games, 240 days and 8,
and the leave-one-year-out version chooses the pair for each year from the other years. Most of its
accuracy comes from differences between regions, since league effects alone correctly classify 67.8%
of games. The rating is somewhat over-confident, with a calibration slope of 0.77 (95% CI 0.65–0.90).
Our models estimate the rating’s coefficient, which permits recalibration without eliminating rating
error. In cross-region games LCK teams won 5.2 pp more than predicted (95% CI 0.3–10.0) and
LPL teams 3.2 pp less (CI −7.6 to 1.1). The rank correlation between pre-tournament rating and
final placement averages 0.70 per year, and the eventual winner’s rating rank averages 3.0.
               Table 7: Accuracy of pre-tournament predictions on 1,097 Worlds games.

              Model                                                 Accuracy     Log loss
              Coin flip                                               50.0%       0.693
              Blue side only                                          54.0%       0.690
              League effects only                                     67.8%       0.615
              Rating (hyper-parameters chosen on all years)           68.7%       0.608
              Rating (hyper-parameters chosen leave-one-year-out)     68.6%       0.611

     Figure 3 re-estimates the four outcome associations with three alternative strength controls. The
first is a rating that re-estimates team strength from the last 90 days only and keeps the one-year
league effects, because the 90 days before Worlds contain few or no international games. The second
adds region dummies to the one-year rating, and the third uses no control. A rating based on the
last 90 days alone, league effects included, has worse log loss than a coin flip (0.749 versus 0.693)
and is omitted from the figure. In the figure, excess bans use the first game of each series, and
pick advantage is the difference in the two teams’ picked-champion scores, each over that team’s

                                                 24

own unplayed versions. Buff exposure is modeled jointly with nerf exposure, and intervals resample
events.

                             Net exposure (pre-event)                              Buff exposure (pre-event)

     1-year rating (main)                                            +1.3                                                         +2.2


    90-day season rating                                             +1.2                                                          +2.6


 1-year + region dummies                                              +0.8                                                    +1.6


      No strength control                                      +0.4                                                           +1.7



                             Excess bans (draft, game 1)                           Pick advantage (draft)

     1-year rating (main)                                     -1.2                                                -1.5


    90-day season rating                                      -1.0                                                -1.5


 1-year + region dummies                                     -1.3                                                      -1.0


      No strength control                                   -1.6                                                -2.4


                            −10        −5            0                5          −10            −5            0               5

                    Win-probability association per SD (pp, at a 50:50 game); lines = 95% event-bootstrap intervals


            Figure 3: Outcome associations under alternative pre-tournament strength controls.




D     Presence reference and dependence within a Worlds
Presence in the main analysis counts every game in the match data in the 100 days before Worlds,
each weighted equally. These include all leagues Oracle’s Elixir covers, with development leagues
such as the LDL and the LCK Challengers League, and the restored games of Appendix A. Riot’s
published criteria refer mainly to the major regions (Riot Games, 2020b), and some of these games
were played after a coded patch was released. Table 8 therefore repeats the champion-level and
team-level comparisons with two other presence references. One uses the four major regional leagues
only (LCK, LPL, LEC or EU LCS, and LCS or NA LCS, with the whole LTA in 2025). The other
uses the 100 days before each year’s first coded patch was released. Team pools and breadth are
unchanged, and meta concentration is recomputed from the same games. The release-by-release
version measures presence in the 100 days before each of 71 coded releases, counting hotfixes
separately, and asks whether that release nerfed or buffed the champion. None of these versions
tests whether individual patches followed Riot’s criteria. In Table 8, percentages are shares of
champion-years, or of champion-releases in the release-by-release column, in the top presence decile
or the bottom eight deciles whose coded net change was a nerf or a buff. Coefficients are SD of
exposure per SD of meta concentration, adjusted for breadth, with organization-clustered p-values
in parentheses.
    The team-level regressions cluster standard errors by organization. Because teams at the same
Worlds also share its patches and meta, we report two further inferences for the main definition.

                                                                     25

One uses two-way clustering by organization and Worlds with a t reference on nine degrees of
freedom (Cameron et al., 2011). The other is a wild cluster bootstrap over the ten Worlds with
Webb weights, the null imposed, and 9,999 draws (Cameron et al., 2008; Webb, 2023). For net, nerf,
and buff exposure, the two-way p-values are 0.002, 0.004, and 0.048, and the bootstrap p-values
0.006, 0.009, and 0.096. With ten Worlds, neither is exact. The buff association thus weakens under
Worlds-level inference, and it disappears when presence is measured before each year’s first change
(Table 8). The nerf and net associations hold throughout.

      Table 8: Champion-level and team-level comparisons under alternative presence definitions.

                                      All games (main)   Major leagues    Before first change By release
  Observations                             1,502             1,245              1,484          10,491
  Top decile: nerfed / buffed (%)         52 / 1             62 / 2            41 / 7         8.7 / 1.6
  Bottom eight: nerfed / buffed (%)       6 / 23             7 / 26            8 / 23         1.3 / 3.8
  Meta → net exposure                 −0.40 (<0.001)     −0.42 (<0.001)     −0.24 (0.001)         –
  Meta → nerf exposure                +0.35 (<0.001)     +0.35 (<0.001)     +0.24 (0.002)         –
  Meta → buff exposure                 −0.20 (0.004)     −0.23 (0.001)      −0.01 (0.923)         –




E    Team lineages and persistence
Table 9 lists the ten lineages and the change Leaguepedia records for each (Leaguepedia contributors,
2026). Detailed evidence and page links are in the replication files.

        Table 9: Team lineages linked across documented renames and whole-team acquisitions.

     Lineage                                  Recorded change                                   Year
     SK Telecom T1 → T1                       Rebrand                                           2019
     Samsung Galaxy → Gen.G                   Roster and LCK slot acquired, later Gen.G         2017
     Longzhu Gaming → DRX                     Rebrand after a sale, as Kingzone DragonX         2018
     ROX Tigers → Hanwha Life Esports         Rebrand, roster and LCK slot acquired             2018
     I May → Bilibili Gaming                  Roster and LPL slot acquired                      2017
     Suning → Weibo Gaming                    Rebrand                                           2021
     Splyce → MAD Lions → Movistar KOI        Rebrand keeping the LEC slot, later renames       2019
     Counter Logic Gaming → NRG               Roster and LCS slot acquired                      2023
     Lyon Gaming → Movistar R7                Forced rename to Rainbow7, later Movistar R7      2017
     Young Generation → Vikings Esports       Renames via Phong Vũ and Saigon Buffalo          2018

    With teams linked across documented renames and whole-team acquisitions as in the main
analysis, we ask whether style and buff exposure persist within organizations. When teams renamed
after a sponsorship or ownership change are linked, correlations across successive appearances are
0.28 for breadth and 0.25 for meta concentration, compared with 0.17 for buff exposure (p = 0.06,
132 pairs). Treating them as separate teams gives 0.35, 0.26, and 0.12 (p = 0.20, 119 pairs). Pool
breadth and meta concentration persist under either definition, whereas buff exposure persists
less clearly. Whether organizations differ in buff exposure also depends on what counts as one
organization. An organization-variance test compares the variance of organization means, over
organizations with at least three appearances, with its distribution when exposures are permuted
within year. Treating renamed teams as separate, the test gives p = 0.15 before style adjustment and
p = 0.075 after it. Linking documented renames gives p = 0.01 and p = 0.006. The linked result rests


                                                   26

largely on one lineage. Longzhu Gaming (2017) and its renamed successor DRX (2020, 2022), whose
2017 roster shared no player with the later ones, averaged +2.2 SD of buff exposure, and without
them p = 0.26. Without T1, p = 0.006. The test therefore establishes neither organization-specific
differences nor their absence, and it cannot test intent.


F     Role-level exposure
Role exposure applies the net-exposure formula within each position recorded in the match data,
P
   c wi (r, c) δi (c) for role r, with the same pick shares and team-specific changes. The five role
exposures sum to the team’s net exposure, and a champion played in several roles counts in each
role in which it was played. Table 10 reports the average share of each role’s pre-tournament picks
on champions that the team’s unplayed patches nerfed or buffed, as means over 215 team-years with
95% intervals from resampling team-years. It also counts the team-years in which each role alone
carried the largest absolute exposure. These counts cover 201 team-years, excluding 13 with tied
largest roles and one with no exposure. Nerfed shares are highest in the bottom lane and jungle and
lowest in top lane and support. Buffed shares are highest in top lane. Among the 214 team-years
with nonzero exposure, the role with the largest absolute exposure accounted for a median of 40%
of the sum of absolute role exposures (interquartile range 34–45%), compared with 20% if exposure
were spread evenly. Of these, 13 had two or more roles tied for the largest. Under each alternative
coding of Appendix B, bottom lane, jungle, and mid remain the three roles with the highest nerfed
shares, in that order. These are descriptive summaries. The intervals resample team-years and
ignore dependence within events and organizations.

                Table 10: Pre-tournament picks on nerfed or buffed champions, by role.

                      Role       Nerfed picks (%)     Buffed picks (%)        Sole largest
                      Top         23.7 [20.7, 26.7]        10.5 [9.1, 12.0]             2
                      Jungle      40.6 [37.8, 43.2]          5.7 [4.8, 6.7]            71
                      Mid         34.5 [31.9, 37.2]          7.8 [6.6, 9.0]            48
                      Bottom      45.8 [43.2, 48.5]         9.4 [8.0, 10.7]            62
                      Support     22.3 [20.0, 24.6]          4.1 [3.3, 5.0]            18




G     Ban model
The champion-level ban model of Section 4.2 has one observation for each Worlds game, focal team,
and eligible champion. Its outcome is whether the opponent banned the champion. The baseline
linear probability model includes the focal team’s role-summed pre-event pick share, the opponent’s
pick share, and champion-year and banning-team-game fixed effects. The main interaction model
adds pick share interacted with team-specific buffed and nerfed status, plus buff exposure interacted
separately with buffed and other champion pick shares. Standard errors are clustered by focal
team-year. Removing champion choices that were unavailable (champions disabled for all or part of
an event and, in 2025, champions locked by earlier picks in the series) leaves 258,494 observations.
    In the baseline model, a unit increase in pick share is associated with +43.9 pp in ban probability.
In the patch-status model, nerfed champions have a −11.5 pp pick-share interaction (p = 0.007).
The main exposure-interaction model yields +11.8 pp for buffed champions (95% interval +3.8 to
+19.7) and −2.5 pp for other champions (−5.2 to +0.1).


                                                      27

    We apply the same exposure-interaction specification to three restricted samples or outcomes.
Excluding 2025 gives +12.0 pp for buffed champions (p = 0.003) and −2.8 pp for others (p = 0.036).
Series game 1 gives +13.1 and −2.3 pp (p = 0.012 and 0.103). First-phase bans give +7.7 and
−1.3 pp (p = 0.032 and 0.266). These checks support a more consistent positive association for
buffed champions than a reduction for other champions, although the first-phase estimate is smaller.
None identifies causal displacement.
    The interaction multiplies a champion’s pick share by the team’s buff exposure, which itself
contains that champion’s pick share times its buff magnitude. The linear pick-share control does
not separate this construction from team-wide exposure. We therefore report three post-hoc
specifications. Recomputing exposure without the champion’s own contribution (keeping the year’s
mean and SD) gives +10.7 pp for buffed champions (p = 0.015) and −2.6 pp for others (p = 0.051).
Adding squared pick share separately for buffed and other champions gives +9.6 pp (p = 0.031;
95% interval +0.9 to +18.3) and −3.3 pp (p = 0.022). Because team-specific windows make buffed
status vary within champion-year, adding buffed and nerfed indicators and an interaction between
buffed status and exposure gives +13.3 pp (p = 0.002) and −3.0 pp (p = 0.024). The sign of the
buffed-champion interaction is stable, while its size ranges from +9.6 to +13.3 pp across specifications.
The p-values are not corrected for these several checks.
    Buff exposure had little team-level correlation with the share of Worlds picks on champions the
team had played at least twice in the same role during the preceding 100 days (r = 0.03). Within
team-years, one additional excess ban on buffed champions was associated with a 1.8-percentage-
point lower familiar-pick share (β = −0.018, p = 0.31). These results do not establish equivalence
in draft difficulty.


H     Championship patch timing
Table 11 compares the release date we recorded for each designated Worlds patch with the event start
in our manifest, including play-ins. Patch identifiers follow Oracle’s Elixir, and 15.20 corresponds
to Riot’s 25.20 label in 2025. The interval ranges from 5 to 21 calendar days (median 9.5). These
dates describe release of the designated Worlds patch, not the first announcement, preview, access
to a test server, or private notice to teams. They do not measure each team’s preparation time, nor
do they include the timing of later hotfixes. The exposure analyses use a different, team-specific
window, which contains all coded patches newer than the team’s last officially played patch through
the Worlds patch. Date metadata and source URLs are retained in the replication files.

                Table 11: Release of the designated Worlds patch and start of the event.

                        Year   Patch    Recorded release   Worlds start   Days
                        2016     6.18    September 8       September 29     21
                        2017     7.18    September 13      September 23     10
                        2018     8.19    September 26        October 1       5
                        2019     9.19    September 25        October 2       7
                        2020    10.19    September 16      September 25      9
                        2021    11.19    September 22        October 5      13
                        2022    12.18    September 21      September 29      8
                        2023    13.19    September 27       October 10      13
                        2024    14.18    September 11      September 25     14
                        2025    15.20      October 8        October 14      6




                                                   28

I   Outcome-test calibration and conditional power
We assess power under independent Bernoulli outcomes generated from the fitted rating-only model,
the outcome model with the rating difference but no exposure, plus a known exposure coefficient,
holding the observed match schedules, ratings, and exposures fixed. Each simulation refits the
outcome model for the observed exposure and 1,000 within-year permutations, using the same
studentized statistic as the main test. In 2,000 null simulations, the rejection rate was 5.1% (95%
Monte Carlo interval 4.2–6.2%). The unstudentized coefficient test rejected 6.0%. These rates
support calibration under that model, not an exact test for observational data. With 500 simulations
per nonzero effect, power is 49% at a positive 2.5 pp slope and 83.2% at 3.5 pp. Interpolated 80%
thresholds are approximately 3.4 pp in either direction (Bloom, 1995). Pointwise Monte Carlo
intervals at +2.5 and +3.5 pp are 44.6–53.4% and 79.7–86.2%. An illustrative conversion of the
positive threshold to a best-of-five series gives about 6.3 pp, assuming identical independent games
with constant win probability around 0.5. This conversion is not an estimate of a team’s title
probability, and adaptive drafts can violate its assumptions.




                                                29

