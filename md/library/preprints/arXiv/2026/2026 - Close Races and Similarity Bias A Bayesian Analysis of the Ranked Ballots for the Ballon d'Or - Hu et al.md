<!-- source: library/preprints/arXiv/2026/2026 - Close Races and Similarity Bias A Bayesian Analysis of the Ranked Ballots for the Ballon d'Or - Hu et al.pdf -->
<!-- item: https://arxiv.org/abs/2610.36175 -->
<!-- authors: Guanyu Hu; Xiao Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Close Races and Similarity Bias: A Bayesian Analysis of the Ranked Ballots for the Ballon d'Or

                                                Close Races and Similarity Bias: A Bayesian Analysis of the
                                                            Ranked Ballots for the Ballon d’Or
                                                                          Guanyu Hu                                 Xiao Wang
                                                            Department of Statistics and Probability          Department of Statistics
                                                                  Michigan State University                     Purdue University
                                                                     huguanyu@msu.edu                         wangxiao@purdue.edu
arXiv:2610.36175v1 [stat.AP] 26 Oct 2026




                                                                                            Abstract
                                                     The Ballon d’Or ranks players whose contributions have no common unit, so its results are
                                                 often disputed. Regressions of award points describe associations but not how complete ballots
                                                 arise or how likely a different winner would be. We propose a Bayesian mixture-of-experts model
                                                 for partial rankings that learns nonlinear performance relationships, the number of voting styles
                                                 and journalists’ style memberships. A shared soft regression tree with style-specific leaf values
                                                 lets styles evaluate the same season records differently on a common basis. Region-dependent
                                                 mixing probabilities and journalist–nominee similarity terms separate geographic differences in
                                                 voting styles from affinity within a style, and journalist- and rank-specific precisions capture
                                                 remaining variation. We establish identification and consistency for the number of occupied
                                                 styles under explicit conditions; simulations examine recovery, calibration and robustness to
                                                 misspecification. Applied to all 176 published ballots from 2019 and 99 from 2024, the model
                                                 compares award outcomes under changes in affinity and jury composition. For 2019, Messi’s
                                                 probability of winning with a new jury from the same countries rises from 0.49 to 0.76 when
                                                 similarity terms are removed. For 2024, the direction of this change depends on whether affinities
                                                 differ by region. Regional representation changes winner probabilities more than jury size.

                                           Keywords: Mixture of experts; Plackett–Luce model; rank data; similarity bias; sports analytics;
                                           voting.


                                           1    Introduction
                                           Individual football awards turn diverse contributions to team success into a single ranking. Goals,
                                           defending, creative play and tournament achievements have no common unit, so reasonable ob-
                                           servers can disagree about their value. The Ballon d’Or resolves these judgments through journal-
                                           ists’ ranked ballots and a scoring rule. Yet the resulting points table leaves an important distinction
                                           hidden: a close result may reflect broad agreement with a few disputed placements, or different
                                           groups applying different criteria. These explanations imply different answers to a practical ques-
                                           tion: would another jury choose the same winner? The 2019 and 2024 awards make this question
                                           concrete. Messi beat van Dijk by 686 points to 679 in 2019, despite receiving fewer first-place
                                           votes. The debate contrasted attacking achievement with defensive contribution (Baldwin, 2019).
                                           In 2024 Rodri beat Vinícius Júnior by 1,170 to 1,129; their different roles and club and international
                                           achievements again offered competing grounds for judgment (UEFA, 2024a). Real Madrid’s absence
                                           from the ceremony made the disagreement especially visible (Hofman and Fáez, 2024). Both cases
                                           raise the same issue: how much did the outcome depend on evaluation criteria, journalist–nominee
                                           affinity and the countries represented on the jury? We select these years as focused case studies

                                                                                                 1

because the results were disputed and all published ballots are available: 176 top-five ballots in
2019 and 99 top-ten ballots in 2024. Changes to the evaluation window, criteria and jury between
the awards (Agence France-Presse, 2022; TNT Sports, 2022) give two contrasting voting settings,
though not a causal evaluation of the reform (nominees and performance records also changed) or a
representative sample of award history. Answering the jury question requires more than summaries
of the realized vote. Point totals, first-place counts and regional shares do not separate evaluation
criteria from similarity between journalists and nominees. Regressions of points describe condi-
tional associations but do not specify a distribution of ordered ballots. Without that distribution,
the probability of a different winner under another jury or scoring rule remains undefined.
    A substantial literature studies similarity in award and contest voting. Shared nationality, club,
league or cultural similarity is associated with voting in the FIFA award (Coupé et al., 2018; Johnson
and McCarthy, 2022), judged sports (Zitzewitz, 2006; Emerson et al., 2009) and the Eurovision
Song Contest (Ginsburgh and Noury, 2008; Spierdijk and Vellekoop, 2009). Coupé et al. (2018)
compare captains, coaches and journalists using indicators close to ours and argue that similarity
bias is most likely to affect the Ballon d’Or winner when the leading candidates are close. Johnson
and McCarthy (2022) find media voters the least biased, while Kopkin and Roberts (2022) also find
racial and religious similarity in ordered probit models of individual votes. These studies motivate
affinity terms, but the link from individual associations to an award’s winning probability requires
a model for the ranked ballots themselves.
    Models for rank data provide this. Deng et al. (2014) develop Bayesian aggregation of rank data
(BARD), estimating ranker-specific reliability jointly with the aggregate ranking and accounting
for redundancy among correlated rankers. Mixtures of experts allow ranking preferences and mix-
ing weights to vary across voters (Gormley and Murphy, 2008); latent-class choice models identify
segments with different preferences (Kamakura and Russell, 1989), explain segment membership by
covariates (Gupta and Chintagunta, 1994), and allow segments to differ in ranking capability (Fok
et al., 2012). Bayesian Plackett–Luce mixtures and related nonparametric models describe het-
erogeneous rankings and uncertainty about their groups (Mollica and Tardella, 2017; Caron et al.,
2014; Johnson et al., 2020), while rank-dependent precision distinguishes disagreement at the top
from less informative lower positions (Hausman and Ruud, 1987; Benter, 2008). Most directly
related, Pearce (2026) develops Bayesian Benter inference through positive-stable and exponential
augmentation, with Gibbs updates for item worths and Metropolis updates for dampening param-
eters. That model uses a common worth vector; our focus is the interaction between rank-position
noise and heterogeneous evaluation criteria in a gated mixture. Dyad-ranking models additionally
allow preferences to depend on joint features of the ranker and item (Schäfer and Hüllermeier,
2015, 2018). Within the Thurstone family, Li et al. (2022) develop Bayesian analysis of rank
data with covariates (BARC) and extensions for varying ranker quality and clustered opinions,
including incomplete lists and uncertainty in the aggregated ranking. Extending nonlinear rank-
ing regression, Iacopini et al. (2026) introduce static ROBART and autoregressive ARROBART
models, using Bayesian additive regression trees for covariate-dependent latent scores and allow-
ing temporal dependence in the latter; theirs is the closest precedent for tree-based rank models.
Pearce and Erosheva (2025) develop a joint Bradley–Terry–Luce–Binomial model for rankings and
ratings, using a Bayesian mixture of finite mixtures to infer the number of preference classes and
judge-specific effects to accommodate rating behavior. Unlike independently reported ratings, Bal-
lon d’Or points are determined by the ballot and scoring rule. A related line of work groups the
items being ranked: Santi and Friel (2026) embed Bradley–Terry comparisons in a stochastic block
model, learning tied-strength groups and their uncertainty from tennis results. Santi et al. (2026)
jointly group assessors and items in a Plackett–Luce latent block model, providing a common item
partition for comparing assessor preferences.

                                                  2

    These approaches already accommodate ranker reliability, covariates, nonlinear scores and het-
erogeneous preferences. We propose a Bayesian covariate-gated mixture of Benter ranking models
in which all voting styles share one soft regression tree but have their own leaf values. The model
jointly learns the tree, the number of styles and their memberships, compares the styles on a com-
mon basis and carries their uncertainty through to the outcome of the award. The tree captures
nonlinear performance associations and interactions without prescribing them separately for each
style; shared routing and style-specific leaf values provide regularization and a common comparison
basis. An additive linear specification would require these interactions to be specified in advance.
Nominee residuals, dyadic affinity and separate journalist and rank-position precisions account for
additional ballot variation. Our methodological contributions are:
    1. A common covariate-defined basis for comparing latent evaluation criteria (Proposition 1),
       with regional differences entering through both style prevalence and journalist–nominee affin-
       ity. Shared routing makes style contrasts comparable on the same performance regions, while
       style-specific leaf values allow different evaluations of similar nominee records.
    2. Posterior comparisons of winning probabilities under changes in jury composition, size, scoring
       rules and affinity, propagating uncertainty in the tree, styles and ballots rather than fixing
       an estimated partition. These comparisons separate uncertainty about the fitted preferences
       from variation across hypothetical juries.
    3. Conditional identification and occupied-style consistency results (Theorems 1–2), together
       with joint transdimensional posterior computation. The theory requires an unverified expert-
       identification condition and, for consistency, a distinct-style prior restriction beyond the fitted
       prior. Prior-recovery checks and simulations assess sampler implementation and finite-sample
       behavior, including the difficulty of recovering weakly separated styles.
    Applied to the two awards, the framework reveals different sources of outcome uncertainty.
Under the partially pooled regional-affinity model for 2019, new journalists from the same countries
elect Messi with probability 0.49; removing affinity while holding other parameters fixed raises this
to 0.76 and increases his expected margin by 41 points (90% interval: 17–67). In 2024, the direction
of the affinity comparison is undetermined once bonuses may vary by region. The direction of the
2019 comparison holds across the regional-affinity specifications we examine; the 2024 attribution
does not.
    Across the scenarios studied, regional representation changes winning probabilities more than
jury size does. Journalists disagree, but the ballots do not split into sharply separated voting
blocs. The comparisons remain model-based assessments of specified changes, not causal effects of
similarity bias or the jury reforms.
    The remainder of the paper is organized as follows. Section 2 describes the data and sports
questions. Section 3 introduces the ballot model, shared tree, priors and posterior computation.
Sections 4 and 5 examine the award outcomes and the roles of affinity, voting criteria and re-
gion. Section 6 concludes. The Supplementary Material (Hu and Wang, 2026) provides proofs,
computation, simulations, additional results and model assessment.


2     Data and Sports Questions
2.1    The award and its ballots
The Ballon d’Or is awarded each year by the magazine France Football. A jury of journalists, one
per country, ranks a published list of nominees, positions on a ballot are converted to points, and the

                                                    3

nominee with the most points wins. We analyze the 2019 and 2024 cycles, for which France Football
published every journalist’s ballot. In 2019, 176 journalists each ranked 5 of 30 nominees, and the
positions earned 6, 4, 3, 2, 1 points. In 2024, 99 journalists each ranked 10 of 30 nominees for 15,
12, 10, 8, 7, 5, 4, 3, 2, 1 points. Between the two cycles the organizer moved the evaluation window
from the calendar year to the football season, reduced the jury to about one hundred journalists,
asked voters to weight individual performance above team honors (Agence France-Presse, 2022),
and removed a player’s career from the voting criteria (TNT Sports, 2022). The 2024 jury was
drawn from the countries in the top one hundred of the FIFA men’s ranking.
     The award’s stated criteria motivate the performance information collected below. For 2024,
the three criteria, in their prescribed order of importance, concern (i) individual performance,
including how decisive and impressive the player was; (ii) team performance and achievements; and
(iii) class and fair play (UEFA, 2024b; Troude, 2026). These are broad judgments, not a published
formula assigning numerical weights to goals, trophies or conduct. The criteria in force in 2019
were different: individual and collective achievement during the year formed one criterion, class
including talent and fair play a second, and the player’s career a third (Troude, 2026). Thus the
performance covariates address a common part of both awards, but the 2024 ordering should not
be read back into the 2019 rules.
     Both races were close. In 2019 Lionel Messi received 686 points and Virgil van Dijk 679, a gap
of 7 points over 176 ballots, although van Dijk was ranked first by more journalists (69 against 61).
Plurality would therefore have elected van Dijk, whereas a Borda count (points from the ballot
length down to one) agrees with the official rule (625 against 610). In 2024 Rodri received 1,170
points and Vinícius Júnior 1,129, and Rodri also led on first places, 49 to 35. Totals recomputed
from the published ballots reproduce the official totals except for a one-point difference between
two 2019 nominees outside the top two (Supplement S1).
     Figure 1 shows how the first-place votes for the two leading nominees divide by the journalist’s
region. In 2019, European journalists gave 55% of their first places to van Dijk and 21% to Messi,
whereas journalists from North and Central America and from South America gave Messi 52% and
60% of theirs. In 2024 Europe favored Rodri (68% of European first places) and Africa favored
Vinícius (55%). These raw splits combine at least three sources of variation: regions may weigh the
season record differently, journalists may favor players with whom they share a nation, confederation
or league, and a region with ten journalists produces noisy shares. Separating these sources is the
purpose of the model in Section 3.

2.2   Nominee information
We choose covariates to describe the observable performance and achievement dimensions of these
criteria while keeping their interpretation comparable across nominees. A list limited to goals
and trophies would favor particular types of contribution before the ballots are analyzed: scoring
is central to an attacker’s record, but ball progression, chance creation and defensive work help
describe the records of midfielders and defenders. Conversely, individual event statistics alone would
omit the collective success that voters are explicitly asked to consider. The resulting four groups
organize the fitted performance surface for interpretation; they are not official criteria (Supplement
Table S1).
    The individual group describes the first performance dimension through league goals and assists,
non-penalty expected goals and expected assisted goals, key passes, progressive carries, passes and
passes received, successful take-ons, and tackles and interceptions. The rate measures are recorded
per 90 minutes, alongside the season totals for goals and assists. These variables cover finishing,
chance creation, progression and ball-winning. An indicator for a top-five Champions League


                                                  4

                       2019                                                                  2024
                              Lionel Messi       Virgil van Dijk                                      Rodri       Vinícius Júnior


                              21%                                                                                       68%
       Europe (53)                                                           Europe (41)
                                             55%                                                    22%

                                     37%                                                              27%
         Africa (49)                                                           Africa (22)
                                 29%                                                                              55%

                                    34%                                                                       47%
   Asia-Pacific (41)                                                     Asia-Pacific (15)
                                       44%                                                                  40%

                                           52%                                                                45%
 North America (23)                                                    North America (11)
                              22%                                                                          36%

                                              60%                                                      30%
South America (10)                                                     South America (10)
                                 30%                                                                        40%

                       0%      25%         50%      75%       100%                           0%      25%         50%     75%        100%
                              Share of first-place votes                                            Share of first-place votes


Figure 1: Share of each region’s first-place votes received by the official winner and runner-up.
Numbers of journalists in parentheses. Lines join the two nominees within a region.


scorer adds information about scoring prominence in European competition. It is a coarse measure
of individual distinction. The public scorer tables list only players above a goal threshold, so an
indicator of appearing among the leaders avoids treating an unlisted player’s goal count as zero.
    The club group addresses collective achievement through domestic league finish, the main do-
mestic cup result and the stage reached in European competition. The international group extends
the record to national-team tournaments using tournament outcome and goals. The former de-
scribes collective success and the latter individual contribution, so this group spans the first two
official performance dimensions; it is separated from club results because club and national-team
achievements need not be valued in the same way. Tournament outcomes record the success of a
nominee’s team, not the share of that success attributable to the nominee. A nominee’s club is the
club represented during the evaluation window, not the club at the ceremony.
    The role group contains position, age and an indicator of playing outside the five major European
leagues. These are contextual variables, not official award criteria. Position lets the model relate
performance measures to the kind of contribution a player makes, including interactions between
role and the season record in the shared tree. Age permits differences associated with career
stage without treating age as a measurement of career achievement. The league indicator records
a different competitive and data-coverage context, particularly for the five 2019 nominees whose
league measures require imputation.
    The third 2024 criterion, class and fair play, is not directly measured in the harmonized data.
Nor do we observe a comparable career-achievement history for the 2019 nominees. The covariates
therefore do not cover all the official criteria. The nominee effect in Section 3 absorbs these
omissions, other aspects of performance and model error, but cannot identify a separate fair-play
or career effect.
    The 2024 window is the 2023–24 club season with the 2024 European Championship, the 2024
Copa América and the 2023 Africa Cup of Nations, which was played in January and February
2024. The 2019 award covered the calendar year, but season statistics are compiled by season, so
we use the 2018–19 club season, the tournaments of summer 2019 and the Asian Cup of January
2019. Club form between August and November 2019, which voters had seen, is therefore not in


                                                                   5

the covariates; Section 3 introduces a nominee-specific residual that absorbs this and other appeal
the covariates do not record.
    Supplement S1 lists the corrections made to the supplied nominee file, each with its source. In
2019, 5 nominees played for Ajax or Benfica, outside the coverage of the league measures; their
league measures are imputed by the mean over nominees in the same position, and the outside-
the-five-leagues indicator lets the model shift their utility. This indicator is constant, and therefore
dropped, in 2024.

2.3   Journalist information
A journalist is identified by country, and the country’s confederation gives the region: Europe
(UEFA), Africa (CAF), Asia–Pacific (AFC and OFC; the latter has 4 journalists in 2019 and 1
in 2024), North and Central America (CONCACAF; “North America” in tables and figures) and
South America (CONMEBOL). The 2019 jury comprises 53 European, 49 African, 41 Asia–Pacific,
23 North and Central American and 10 South American journalists. The 2024 jury is smaller and
more European: 41, 22, 15, 11 and 10 in the same order, so Europe’s share rises from 30% to 41%.
    For each journalist–nominee pair we record three affinity indicators: the journalist’s country is
the nominee’s nationality (same nation), the two belong to the same confederation (same confed-
eration), and the nominee’s club plays in the journalist’s country (same league country). Affinity
is visible in the raw ballots. In 2019 a journalist ranked a compatriot nominee in 50.0% of the 30
compatriot pairs, against 16.5% for all other pairs; in 2024 the corresponding rates are 56.7% and
33.1% (the base rate is higher because the 2024 ballot is twice as long), and a nominee playing in
the journalist’s country is ranked in 50.0% of such pairs. Such contrasts do not separate affinity
from quality: a country whose compatriot is a strong candidate would rank that nominee often
without any preference for compatriots. The model in Section 3 estimates affinity conditional on
each nominee’s utility.
    Unlike the performance covariates, the region variables and affinity indicators describe who
votes and the journalist’s relationship to a nominee. They let us ask whether geographic patterns
remain after accounting for the recorded performance and achievement dimensions of the award
criteria, subject to the omissions described above.

2.4   Sports questions
The ballots allow five questions about how an international jury reaches a collective ranking. Each
question motivates a component of the model in Section 3 and is answered in the section named
below.

Q1. How fragile were the 2019 and 2024 results, and what decided them? We call a result fragile if
    a new jury drawn from the same countries would elect a different winner with non-negligible
    probability. We ask how often the official winner would win if the same journalists, or new
    journalists from the same countries, voted again, and how that probability changes when
    journalist–nominee affinity is removed, when the other cycle’s jury votes, when only European
    or only non-European journalists vote, and when plurality or Borda scoring replaces the official
    rule. The organizer chooses the jury’s countries and the scoring rule, so these are the levers it
    controls (Section 4).

Q2. What does a ballot reward? We ask how strongly journalists favor nominees of their own
    nation, confederation or league country once quality is accounted for, how steeply attention



                                                   6

      declines down a ballot, and how much of a nominee’s standing each covariate group explains,
      and how much is left to unrecorded factors such as reputation (Section 5.1).
Q3. Is there one electorate or several voting styles? If journalists differ in what they reward, the
    aggregate ranking averages over distinct criteria. The answer requires inferring the number of
    styles from the ballots rather than fixing it (Section 5.2).
Q4. Does a journalist’s region predict the criteria the journalist applies? If it does, the jury’s
    regional composition shapes the result through criteria and not only through affinity (Sec-
    tion 5.3).
Q5. Do these patterns recur across the two cycles? The 2022 changes to the jury and to the
    evaluation window make the two cycles a natural comparison, but different nominees and a
    single change of rules do not permit a causal statement about the reform; the comparison is
    descriptive (Section 5.4).


3     Model
We fit the model separately to each cycle. Journalists are indexed by i = 1, . . . , n, nominees by
j = 1, . . . , q, and xj ∈ Rp denotes nominee j’s covariates, standardized within the cycle. Journalist
i reports the ballot Ri = (ri1 , . . . , rik ), where rim is the nominee placed in position m; the remaining
q − k nominees are unranked and unordered. Figure 2 shows how the parts of the model generate
a ballot.

3.1    Ballots as sequential choices
Given a voting style zi = c, we model the ballot as a sequence of choices from the nominees still
available, Sim = {1, . . . , q} \ {ri1 , . . . , ri,m−1 }:
                                              k
                                              Y       exp{αm uicrim }
                      P (Ri | zi = c, θ) =                               ,         α1 = 1.              (1)
                                                     j∈Sim exp{αm uicj }
                                                    P
                                              m=1
Setting αm ≡ 1 gives the top-k Plackett–Luce model (Plackett, 1975; Luce, 1959). Unranked
nominees enter the choice-set denominators but contribute no relative ordering. Following Benter
(2008) and Gormley and Murphy (2008), positive rank-position precisions allow later choices to be
less (αm < 1) or more (αm > 1) concentrated than the first. They are shared across journalists
and styles, with no monotonicity constraint. Maximum-likelihood fits show declining precision, and
the Bayesian information criterion favors a single Benter ranking over every fitted Plackett–Luce
mixture (Supplement S6), so we model positional noise separately from style heterogeneity.
    The utility of nominee j for journalist i under style c is
                                     uicj = κi T (xj ; µc ) + bj + γ ⊤ hij ,
                                               
                                                                                                        (2)
combining style-specific performance, a shared nominee residual and journalist–nominee affinity.
The journalist precision κi > 0 controls concentration across the whole ballot, whereas αm varies
by position. Allowing low precision for atypical ballots reduces pressure to create small styles solely
to accommodate noise (Cai et al., 2021; Johnson et al., 2020). For two available nominees j, j ′ at
position m, the conditional choice Jim satisfies
                         P (Jim = j | Sim , zi = c, θ)        
                   log             ′
                                                       = αm κi T (xj ; µc ) − T (xj ′ ; µc )
                         P (Jim = j | Sim , zi = c, θ)
                                                              + bj − bj ′ + γ ⊤ (hij − hij ′ ) .
                                                                                               


                                                        7

                                                                           Rank precision                                      Official scoring
                                                                                     αm                                      Points and winner

                            Model components

   Leaf prior scale
        σµ = 2                                                  Ranked ballot: sequential choice
                                                                                          exp(αmuicj)
                                                           P(rim = j | Sim, zi = c, θ) =
                                                                                         ∑ exp(αmuicv)
                                                                                              v∈Sim
   Style leaf values                                   Repeat over the available nominees at positions 1, ..., k                                    Journalist
          µcl                                                                                                                                            κi




                                    Shared performance tree                                               Journalist-nominee utility
   Nominee record                                                                                                                                   Pair affinity
                                                 L                                                                 ⎧                   ⎫
          xj                            Tc(xj) = ∑ µclφl(xj)                                              uicj = κi⎨Tc(xj) + bj + γThij⎬                 hij
                                                l=1                                                                ⎩                   ⎭


                                                                                                                                                  Affinity weights
                                                         Style selects leaf values
                                                                                                                                                         γ

                                                                Region-dependent voting styles
  Journalist region                                                                                                                               Nominee effect
                                                                       P(zi = c | wi) = πc(wi)
          wi                                                                           exp wTi ϕc
                                                                                          (       )                                                      bj
                                                                         πc(wi) =     K
                                                                                      ∑ exp wTi ϕr
                                                                                              (       )
                                                                                     r=1




  Gate coefficients             Routing bandwidth                         Occupied styles                                                         Residual scale
          ϕc                         τ = 0.25                                        K                                                                   σb


                Parameter                            Hyperparameter                                             Observed or fixed input




Figure 2: Hierarchical representation of the ranking model. The red-bordered components show
the region-dependent voting styles, shared performance tree, journalist–nominee utility and sequen-
tial ballot choices. Here Tc (xj ) = T (xj ; µc ) and Sim is the set of nominees available at position
m. Blue arrows connect model components and the scoring of the resulting ballot; black arrows
connect parameters and inputs to their components. Yellow boxes denote parameters, blue boxes
hyperparameters and gray boxes observed or fixed quantities. The leaf scale is fixed at σµ = 2 and
the routing bandwidth at τ = 0.25; the residual scale σb is learned.




                                                                                     8

These are choice-set odds, not marginal finishing-order probabilities. Ballots are conditionally
independent given styles and parameters before occupancy conditioning (Section 3.5).

3.2    A shared soft tree with style-specific leaves
The covariates describe individual performance, club and international achievements, and playing
role (Section 2.2); all retained variables, including binary indicators, are standardized within cycle.
A linear specification x⊤    j βc would impose additive, constant slopes unless interactions were specified
explicitly. For example, the value of additional goals could depend on position or club success.
Because each cycle contains only 30 distinct nominee records, we use one regularized nonlinear
basis shared across styles rather than separate high-dimensional functions.
    Specifically, all styles share a soft binary tree and differ in the values they attach to its leaves. A
binary tree with internal nodes v splits on covariate sv at threshold tv , but the split is soft: nominee
j goes left at v with probability ψv (xj ) = expit{(tv − xjsv )/τ }, where expit(a) = 1/(1 + e−a ) is
the logistic function and τ a fixed bandwidth (Irsoy et al., 2012; Linero and Yang, 2018). The
probability that xj reaches leaf l is the product of the branch probabilities along the path, ϕl (xj ) =
Q                    ⊮[l∈left(v)] {1 − ψ (x )}⊮[l∈right(v)] , and style c assigns
  v∈path(l) ψv (xj )                    v j

                                                        L
                                                        X
                                       T (xj ; µc ) =         µcl ϕl (xj ).                            (3)
                                                        l=1

The routing weights are nonnegative and sum to one. All styles share the topology, split variables
and thresholds but have distinct leaf values, giving KL coefficients on a common basis. The tree
prior favors small bases; soft routing smooths threshold effects and approaches hard routing as
τ → 0. We fix τ = 0.25, examine alternatives in sensitivity analyses, and estimate the remaining
tree parameters jointly.
    Style contrasts satisfy T (xj ; µc ) − T (xj ; µr ) = l (µcl − µrl )ϕl (xj ), permitting comparisons on
                                                         P

the same basis while propagating tree and label uncertainty. Splits describe associations, not inde-
pendently identified or causal effects: correlated covariates may substitute for one another. Unlike
the item blocks of Santi et al. (2026), leaves are covariate-defined and membership is soft, without
imposing equal nominee utilities. Sharing a topology trades some flexibility for regularization and
comparability. Supplement S8 compares it with free nominee utilities but not with a fitted linear
model.
    The shared residual bj ∼ N (0, σb2 ) absorbs unrecorded standing, including reputation, omitted
performance and model error; in 2019 it can also reflect career and post-season information (Sec-
tion 2.2). A common residual can accommodate a nominee rated above the recorded performance
without creating another style, and cancels from between-style contrasts.

3.3    Journalist–nominee affinity
The vector hij ∈ {0, 1}3 indicates shared nation, confederation and league country (Section 2.3).
Bonuses are additive; since shared nationality implies shared confederation, γnation is the additional
compatriot bonus. Following studies of football awards (Coupé et al., 2018; Johnson and McCarthy,
2022) and judged contests (Zitzewitz, 2006; Emerson et al., 2009; Ginsburgh and Noury, 2008;
Spierdijk and Vellekoop, 2009), we call these associations similarity bias. This is descriptive: the
model cannot separate preference from familiarity (Li, 2017) or geographically aligned criteria.
Including affinity helps distinguish these associations from regional differences in voting styles.
    The base coefficients are shared across styles and regions. Two variants relax regional pooling
of the confederation bonus. One assigns region ρ a coefficient γconf,ρ with independent N (0, 1.02 )

                                                        9

priors. The other pools them partially, γconf,ρ = γ̄ + ζρ with γ̄ ∼ N (0, 1.02 ), ζρ ∼ N (0, τγ2 )
and τγ ∼ N + (0, 1.02 ). Bonuses for regions without a nominee from their confederation (North
America; Asia–Pacific in 2024) do not enter the likelihood (Supplement S2.2). Because the partially
pooled variant predicts better in 2019 (Section 4.2), we report outcome attribution under both
specifications; other analyses use the common bonus.

3.4   Covariate-gated voting styles
Journalist i belongs to style zi ∈ {1, . . . , K} with probability
                                                             exp(wi⊤ φc )
                             P (zi = c | wi ) = πc (wi ) = PK         ⊤
                                                                            ,                          (4)
                                                            r=1 exp(wi φr )

where wi contains an intercept and region indicators, with Europe as baseline. Journalists in
a region share mixing probabilities, not necessarily styles. The gate changes the distribution of
criteria; affinity changes pair-specific utility. The data separate the two only partly. This mixture-
of-experts construction (Jacobs et al., 1991; Gormley and Murphy, 2008) parallels latent-class choice
models (Kamakura and Russell, 1989), in particular those with covariate-dependent membership
(Gupta and Chintagunta, 1994). Because common shifts of φc leave the gate unchanged, we use
exchangeable priors and report δc = φc − K −1 r φr .
                                                   P


3.5   The number of styles and the prior
The number of styles is unknown. We let K count occupied styles: the model is conditioned on
the event OK that each of the K styles has at least one journalist, so the joint posterior is
                                                         n
                                                         Y
           p(K, λ, θ, z | R) ∝ p(K | λ) p(λ) p(θ | K)          πzi (wi ) P (Ri | zi , θ) ⊮{z ∈ OK },   (5)
                                                         i=1

with a truncated shifted Poisson prior p(K | λ) ∝ λK−1 /(K − 1)! on {1, . . . , Kmax } and λ ∼
Gamma(1.0, 1.0), a mixture of finite mixtures in the sense of Miller and Harrison (2018) and
Frühwirth-Schnatter et al. (2021). Pearce and Erosheva (2025) use an MFM for ranking and rating
preferences; our gate and occupancy restriction give a different joint target. Occupancy conditioning
multiplies the prior mass of K by P (OK | K), equal to one at K = 1 and 0.96 and 0.75 at Kmax in
2019 and 2024 (Supplement S3.1). We display this induced prior and verify its recovery without the
likelihood (Supplement S4). We choose Kmax = 3 and 5, respectively, from the largest K outside
the non-identifiable region k ≤ 2K −2 for free-utility Plackett–Luce mixtures (Zhao and Xia, 2019).
This guides the design but does not guarantee identification of the gated Benter model.
    Under the tree prior of Chipman et al. (1998), a node at depth d splits with probability 0.95(1 +
   −2
d) ; its split variable is uniform over the retained covariates and its threshold has a standard
normal prior on the standardized scale. Conditional on the tree, µcl ∼ N (0, 2.02 ) independently
across styles and leaves. The unexplained nominee effects satisfy bj | σb ∼ N (0, σb2 ) with σb ∼
N + (0, 1.02 ), and the three common affinity coefficients have independent N (0, 1.02 ) priors. Each
five-dimensional gate coefficient has prior φc ∼ N5 (0, 1.502 I5 ). We use κi ∼ Gamma(3.0, 3.0),
in shape–rate notation, so its mean is one, and log αm ∼ N (0, 2.02 ) independently for m ≥ 2,
with α1 fixed at one. These priors precede occupancy conditioning; regional-affinity variants use
Section 3.3’s hierarchy. Supplement Table S3 collects the priors, and Supplement S7 examines
hyperparameter sensitivity.
    Supplement S8 compares the full model with reduced models: a single Plackett–Luce ranking
with free nominee utilities (M1); one style with the tree, residual, affinity and both precisions (M2);

                                                    10

styles with a gate that ignores region (M3); gated styles with free utilities in place of the tree (M4);
and the full model without, in turn, the residual (M5b), the affinity terms (M5n), the journalist
precisions (M5u) or the rank-position precisions (M5p).

3.6    Identification and posterior learning
Only centered utilities enter the likelihood (Supplement Lemma S1); their scale is fixed by the preci-
sion distribution. We report centered utilities, shared-tree style contrasts and winning probabilities.
Individual leaf values and the tree–residual decomposition remain prior-dependent.
    Theoretical setup. Write Φjl = ϕl (xj ) for the shared routing matrix, uc = Φµc + b for the
baseline utility vector of style c, and Cq = Iq − q −1 1q 1⊤
                                                           q , so ũc = Cq uc is centered. The centered
gate coefficients are δc = φc − K −1 r φr .
                                      P

Proposition 1 (Style contrasts through the shared tree). For styles c and r,

                                          ũc − ũr = Cq Φ(µc − µr ),

which does not involve b. If Φ has full column rank, then ũc = ũr if and only if µc − µr is a multiple
of 1L . Thus, for a given tree, the leaf-value contrasts are determined up to a common shift by the
utility contrasts. Each function x 7→ T (x; µc ) is infinitely differentiable. If Ds is the largest number
of splits on covariate s along any root-to-leaf path, then
                                ∂T (x; µc )   Ds
                                                                                      
                                            ≤    max µcl − min µcl .
                                   ∂xs        4τ  l         l

     For identification, let Q be the parameter-independent distribution of the country-derived pro-
files (w, h), with finite support, where h collects the q nominees’ affinity vectors. Let fα (R | v)
denote the ranking probability in (1) with utilities v, and integrate a new journalist’s precision
against its fixed prior law:
                                            Z ∞
                          g0 (R | v; α) =         fα (R | κv) Gamma(dκ; 3.0, 3.0).
                                              0

The conditional ballot law is
                                                  K
                                                        πc (w)g0 (R | uc + γ ⊤ h; α).
                                                  X
                             pϑ (R | w, h) =
                                                  c=1

Here ϑ collects the centered utilities, centered gate coefficients, affinity coefficients and rank-position
precisions, rather than a separately identified tree and residual decomposition. We require the
following two conditions.

Condition 1 (Identification of the experts). For K, K ′ ≤ Kmax , suppose
                                 K                             K′

                                                                    a′r g0 (· | vr′ ; α′ )
                                 X                             X
                                       ac g0 (· | vc ; α) =
                                 c=1                          r=1

with positive weights and distinct centered vectors within each mixture. Then K = K ′ , α = α′ , and
{(ac , Cq vc )}c≤K = {(a′r , Cq vr′ )}r≤K ′ after a permutation.

Condition 2 (Affinity variation). The only χ ∈ R3 satisfying Cq χ⊤ (h − h′ ) = 0 for every h, h′ in
the support of Q is χ = 0.

                                                          11

Theorem 1 (Identification of the gated model). Suppose Conditions 1 and 2 hold and the region
vectors w in the support of Q span R5 . Let ϑ and ϑ′ have K, K ′ ≤ Kmax styles, each with distinct
centered utilities. If pϑ (· | w, h) = pϑ′ (· | w, h) on the support of Q, then K = K ′ , (γ, α) = (γ ′ , α′ ),
and
                                       {(ũc , δc )}c≤K = {(ũ′c , δc′ )}c≤K
after a common permutation.
    Condition 1 is a global expert-mixture identification assumption, which we cannot verify for the
precision-mixed Benter model; Theorem 1 is therefore conditional. Condition 2 holds for the three
common affinity indicators in both cycles (rank 3), and the gate design spans its five-dimensional
space because all five regions are represented. The regional-bonus variants require deleting coeffi-
cients whose indicators are identically zero before applying the rank condition (Supplement S2.2).
The theorem identifies the listed utility and gate quantities, not the tree, its individual leaf values
or the division of standing between the tree and b.
                  S
    Let Θ = K≤Kmax ΘK , where ΘK contains these identified parameters with distinct centered
style utilities, modulo label permutations. Write Π for the induced unconditioned prior, Dn =
{(Ri , wi , hi )}ni=1 , and ΠO for the occupancy-conditioned posterior of (5).
Theorem 2 (Consistency for the number of styles). Suppose (Ri , wi , hi ) are independent draws
from pϑ0 (R | w, h) Q(dw, dh), the assumptions of Theorem 1 hold, and the prior gives probability
one to Θ and positive probability to every K ≤ Kmax . Then, for Π-almost every ϑ0 with K0 styles,
                                         ΠO (K = K0 | Dn ) −→ 1
almost surely. The posterior mode of K equals K0 for all sufficiently large n, almost surely.
    The fitted prior permits an unsplit root, for which styles have identical centered utilities. The-
orem 2 instead applies after conditioning on a split root, ensuring distinct utilities almost surely.
This conditioning changes posterior event probabilities by at most the posterior probability of a
single-leaf tree, 0.006 in 2019 and below 0.0005 in 2024 (Supplement S2), but does not establish
consistency under the fitted unconditioned prior. The result has no rate, holds only for prior-almost
every true parameter, and concerns a hypothetical journalist population. We treat K descriptively
for these juries.
    Proofs of Proposition 1 and Theorems 1–2 are in Supplement S2, together with the invariance
lemma and the local-identifiability result. Supplement S6.3 checks local identifiability at posterior
draws. The predictive winning probabilities remain the primary outcome-level summaries; their
sensitivity to Kmax , chains and model classes is assessed in Section 5.2 and Supplement S8.

3.7    Posterior computation
We sample (5) by Metropolis-within-Gibbs, retaining the leaf values and gate coefficients explicitly.
Allocation, dimension-changing, Hamiltonian and tree updates jointly explore the occupied styles
and performance basis. Supplement S3 gives full proposal densities, Jacobians and acceptance
ratios.
    For the current tree T and continuous parameters θ, define
                       ℓi (c) = log P (Ri | zi = c, θ),     Wic = πc (wi ) exp{ℓi (c)}.
If journalist i belongs to a style with at least two members, the allocation update is
                                                   Wic
                             P (zi = c | rest) = PK       ,        c = 1, . . . , K.                       (6)
                                                  r=1 Wir


                                                      12

Singleton allocations remain fixed in this block. Birth–death moves add or remove singleton styles;
split–merge moves reallocate larger groups. Births draw new parameters from their priors, while
splits use opposite perturbations. Acceptance ratios include the change in K, proposal probabilities
and all journalists’ softmax normalizers. Splits creating an empty style are rejected.
    For the continuous updates, write bj = σb ξj with ξj ∼ N (0, 1) and let

                                     η = (µ, ξ, log σb , γ, log α2 , . . . , log αk ).

Conditional on (K, T , z, φ, κ), the log target for η is
                              n
                              X                                                            k
                                                                                           X
          log p(η | rest) =         ℓi (zi ) + log p(µ, ξ, σb , γ, α | K, T ) + log σb +         log αm + C,   (7)
                              i=1                                                          m=2

where C is constant in η and the last two terms are transformation Jacobians. We update this
block by Hamiltonian Monte Carlo using analytic likelihood gradients. The gate coefficients have
a separate Hamiltonian update with log target
                                              n                                 K
                                              X                          1     X
                      log p(φ | rest) =             log πzi (wi ) −                ∥φc ∥2 + C.
                                              i=1
                                                                      2(1.50)2 c=1

Each journalist precision is updated on the log scale. With κ′i = κi exp(0.5ϵi ) and ϵi ∼ N (0, 1), the
acceptance probability is
                                                                gκ (κ′i )κ′i
                                                                            
                               min 1, exp{ℓ′i (zi ) − ℓi (zi )}                ,                    (8)
                                                                gκ (κi )κi
where gκ is the Gamma(3, 3) prior density and ℓ′i uses the proposed precision. Common-shift and
scale-ridge moves additionally explore the likelihood-invariant directions described in Supplement
S2.
    Threshold, change and grow–prune moves update the tree. Growing replaces a leaf by two with
oppositely perturbed values in each style; pruning reverses the move. Acceptance ratios include
tree and leaf priors, all ballot likelihoods and the Jacobian. A random walk on log λ targets

                                            p(λ | rest) ∝ p(λ) p(K | λ),

including the normalizing constant of the truncated shifted Poisson distribution.
    For 2024, we use parallel tempering with 9 replicas and ballot-likelihood powers 1 = ν1 > · · · >
                                                                     P
ν9 = 0.48. The gate and priors are not tempered. Write ℓ(θ, z) = i ℓi (zi ). After each iteration, a
uniformly selected adjacent pair (t, t + 1) proposes to exchange its complete states with probability

                          min {1, exp [(νt − νt+1 ){ℓ(θt+1 , zt+1 ) − ℓ(θt , zt )}]} .                         (9)

Only the untempered replica supplies posterior draws. Warm-up adaptation is frozen before draws
are recorded. The additional split–merge and tree attempts, mass-matrix adaptation and residual-
scale interweaving used for the reported 2024 fits are specified in Supplement S3.
    Algorithm 1 summarizes one chain; in the tempered analysis its update blocks are applied to
each replica at its own likelihood power. We use 8 independent chains with 600,000 post-warm-up
iterations after 40,000 warm-up iterations for 2019, and 300,000 after 15,000 for 2024. Sampler
validation is in Supplement S4, and convergence diagnostics and Monte Carlo error assessments are
in Supplement S6.1. The latter limit the 2024 style interpretation to qualitative summaries and its
auxiliary fits to indicative comparisons.

                                                            13

Algorithm 1 Posterior sampling for the shared-tree gated ranking model
 1: Initialize an occupied allocation z, K, T , λ and θ.
 2: for s = 1, . . . , Stotal iterations do
 3:     for each journalist i in a nonsingleton style do
 4:         Sample zi using (6).
 5:     end for
 6:     Propose birth–death and split–merge updates of K, z,
         the leaf values and the gate coefficients.
 7:     Update η by Hamiltonian Monte Carlo targeting (7).
 8:     Update the gate coefficients by a separate Hamiltonian step.
 9:     Update each κi using (8).
10:     Apply common-shift and scale-ridge updates.
11:     Update T by threshold, change and grow–prune proposals.
12:     Update log λ by random-walk Metropolis.
13:     if parallel tempering is used then
14:         Propose an adjacent-replica exchange using (9).
15:     end if
16:     if warm-up is complete and this iteration is selected for storage then
17:         Store (K, z, T , λ, θ) from the untempered replica.
18:     end if
19: end for


4     Fragility of the 2019 and 2024 Results
Sections 4 and 5 take the questions of Section 2.4 in turn; Supplement S8 assesses the model. All
summaries come from the full model fitted separately to each cycle; Table 1 and Section 4.2 also use
its variant with partially pooled regional bonuses (Section 3.3), and Table 2 further specifications.
We write pooled for partially pooled below. This section answers Q1.

4.1   Counterfactual juries
A scenario fixes a posterior draw θ and simulates a jury: a list of journalists, each with a region
vector and affinity indicators, who draw their styles from the gate and their precisions from the
prior (in a re-vote the observed journalists keep those of the draw) and cast one top-k ballot each.
Unranked nominees receive no points, and the winner is the nominee with the most official points
among all 30, with ties broken by first places and then at random. Table 1 reports, with a common
and with partially pooled regional bonuses, the posterior mean of P (win | θ), the probability that
the official winner wins, which is the posterior predictive probability, and its 90% interval across
draws. The posterior predictive probability averages over the parameters and over the randomness
of a new jury. The interval shows the uncertainty about the parameters alone, and the finite
number of simulated juries adds the Monte Carlo error bounded in the caption. The juries are
the observed jury, with the observed or new journalists; the same with γ = 0 and every other
parameter unchanged; this cycle’s journalists resampled with replacement within region to the
other cycle’s regional shares at this cycle’s size, or to the other cycle’s size at this cycle’s shares;
the other cycle’s countries, with affinity indicators recomputed for this cycle’s nominees; and the
European or non-European journalists alone (53 and 123 in 2019, 41 and 58 in 2024), whose smaller
juries add sampling variation. The bootstrap resamples the observed ballots within region (5,000


                                                  14

Table 1: Probability that the official winner wins: posterior predictive probability and 90% interval
of P (win | θ) across posterior draws with a confederation bonus common to all regions and with
partially pooled regional bonuses, and a bootstrap of the observed ballots within region. 2019:
Messi over van Dijk; 2024: Rodri over Vinícius Júnior. Each draw’s P (win | θ) is estimated from
100 (common) or 400 (pooled) simulated juries, so the intervals include binomial noise with standard
deviation at most 0.05 and 0.025. Under the common bonus, each probability and its interval come
from separate runs. In the 2019 jury-size row the common and pooled columns agree only after
rounding (0.513 and 0.506). Between-chain Monte Carlo standard errors of the probability with
new journalists are 0.006 and 0.011 (common), 0.011 and 0.012 (pooled). The 2024 pooled fit is
indicative. Margins under the common bonus are in Figure 3.
      Scenario                            Common bonus          Pooled regional bonuses   Bootstrap
                                          Win    P (win | θ)    Win    P (win | θ)             Win
      2019
      Same journalists vote again         0.57   [0.09, 0.97]   0.52   [0.07, 0.93]               –
      New journalists, same countries     0.55   [0.16, 0.97]   0.49   [0.06, 0.93]            0.56
      New journalists, affinity removed   0.84   [0.45, 1.00]   0.76   [0.28, 1.00]               –
      Other cycle’s regional shares       0.48   [0.06, 0.88]   0.40   [0.04, 0.89]            0.45
      Other cycle’s jury size             0.51   [0.16, 0.89]   0.51   [0.16, 0.89]               –
      Other cycle’s countries             0.47   [0.10, 0.84]   0.43   [0.09, 0.83]               –
      European journalists only           0.06   [0.00, 0.25]   0.13   [0.00, 0.45]            0.04
      Non-European journalists only       0.86   [0.55, 1.00]   0.77   [0.25, 0.99]            0.88
      New journalists, plurality rule     0.55   [0.09, 0.96]   0.47   [0.05, 0.90]            0.23
      New journalists, Borda count        0.55   [0.16, 0.96]   0.50   [0.07, 0.92]            0.67
      2024
      Same journalists vote again         0.77   [0.37, 1.00]   0.77   [0.28, 1.00]               –
      New journalists, same countries     0.70   [0.21, 0.99]   0.68   [0.19, 0.99]            0.76
      New journalists, affinity removed   0.51   [0.06, 0.97]   0.57   [0.06, 0.98]               –
      Other cycle’s regional shares       0.52   [0.07, 0.96]   0.55   [0.08, 0.96]            0.54
      Other cycle’s jury size             0.68   [0.06, 1.00]   0.72   [0.14, 1.00]               –
      Other cycle’s countries             0.57   [0.04, 1.00]   0.58   [0.04, 0.99]               –
      European journalists only           0.96   [0.79, 1.00]   0.95   [0.81, 1.00]            1.00
      Non-European journalists only       0.24   [0.00, 0.62]   0.24   [0.01, 0.69]            0.07
      New journalists, plurality rule     0.81   [0.42, 1.00]   0.79   [0.37, 1.00]            0.95
      New journalists, Borda count        0.62   [0.15, 0.98]   0.62   [0.15, 0.96]            0.62


replicates) without the model; it answers a related question, so agreement checks the model’s
regional predictions rather than estimating the same quantity independently. A re-vote keeps each
journalist’s style and precision and redraws only the model’s choice noise, not how differently the
same journalist might vote.
    Figure 3 displays the corresponding margins and winning probabilities under the common-bonus
model. European and non-European juries favor different finalists in both cycles. Removing affinity
helps Messi in 2019 and Vinícius in 2024, and the 2024 direction is not robust to regional bonuses
(Table 1).
    With new journalists from the same countries, Lionel Messi wins with probability 0.55 and
Rodri with 0.70 (bootstrap 0.56 and 0.76); a re-vote by the same journalists gives 0.57 and 0.77.
The model and a resampling of the ballots thus agree that 2019 was close to a toss-up and that the
2024 result was likelier but not secure. The intervals of P (win | θ) are wide, 0.16 to 0.97 in 2019
and 0.21 to 0.99 in 2024 for new journalists: the fragility reflects uncertainty about the parameters

                                                   15

                                      2019                              2024
                                                                 Win                                       Win

      Same journalists vote again                                0.57                                      0.77

 New journalists, same countries                                 0.55                                      0.70

New journalists, affinity removed                                0.84                                      0.51

          Other cycle's countries                                0.47                                      0.57

        European journalists only                                0.06                                      0.96

  Non-European journalists only                                  0.86                                      0.24

    New journalists, plurality rule                              0.55                                      0.81

    New journalists, Borda count                                 0.55                                      0.62

                                             -1   0       1                    -2.5       0.0        2.5
                                          Points per ballot                        Points per ballot
                                         Messi minus van Dijk                     Rodri minus Vinícius


Figure 3: Predicted margin of the official winner over the runner-up in official points per ballot
(the jury’s margin divided by its number of journalists), with 90% intervals, and the probability
that the official winner wins (right). The official winner is Messi in 2019 and Rodri in 2024. This
figure uses the common confederation bonus to visualize the scenario contrasts; Table 1 also reports
partially pooled regional bonuses. Multiplied by the jury size (176 in 2019 and 99 in 2024 for new
journalists from the same countries), the margin gives the points over the jury used in the text and
Table 2. Removing affinity holds the other fitted parameters fixed and is not a causal intervention.


as well as the chance composition of a jury.

4.2      The effect of affinity
The coefficients γ describe an association between shared characteristics and rankings, given the
model’s account of each nominee. The effect of removing affinity, ∆, is a controlled decomposition
within the fitted model: γ is set to zero while the tree, residuals, gate and precisions keep their
posterior values. A causal effect of journalists’ preferences would require separating preference
from familiarity and from regionally valued characteristics the covariates miss. The ballots do not
identify it, and we do not estimate it. We estimate the first quantity and compute the second. ∆
is not an affinity-free refit; it assumes that those parts would be unchanged if similarity played no
role, and its posterior intervals describe uncertainty within one model, not across model classes.
For each posterior draw we simulate juries of new journalists twice with common random numbers
(the same styles, precisions and Gumbel perturbations), with and without affinity (Supplement
Table S13). In 2019 affinity lowers Lionel Messi’s expected margin over the jury from 59 points
(90% interval −3 to 123) to 11 (−42 to 68) and his probability of winning from 0.84 to 0.55; the
expected favorite reverses in 0.32 of posterior draws, and two juries that differ only in affinity elect
different winners in 0.28 of pairs. In 2024 affinity raises Rodri’s expected margin from 3 to 39 points
and his probability of winning from 0.51 to 0.70; the expected favorite reverses in 0.24 of posterior
draws, and paired juries elect different winners in 0.17 of pairs. Table 2 gives the posterior of the


                                                                16

Table 2: Change in the official winner’s expected margin, in official points over the jury, due
to affinity, from paired simulated juries (posterior mean and 90% interval across posterior draws).
Negative values favor the runner-up. Upper panel: the part of affinity named in each row is removed
from the primary fit; journalists from Africa, Asia-Pacific and North America share no indicator
with either finalist, and their rows (not shown) lie within five points of zero. Lower panel: all
similarity terms are removed under alternative specifications, each with its own posterior; region-
by-nominee and region-by-finalist effects are kept. Region-by-nominee effects cannot be separated
from the confederation indicator by the likelihood, so those rows depend on the prior (Supplement
S6.4). The Monte Carlo standard deviation of a draw’s expected change is about 1.9 points in 2019
and 2.0 in 2024.
               Affinity removed                           2019                2024
               Part of affinity removed (common confederation bonus)
               All affinity                             −47 [−70, −22]        37 [16, 60]
               Same nation only                         −1 [−3, 1]            1 [−1, 3]
               Same confederation only                  −48 [−70, −25]        35 [12, 60]
               Same league country only                 0 [−1, 1]             0 [−2, 3]
               Journalists from Europe                  −58 [−83, −33]        46 [19, 75]
               Journalists from South America           10 [6, 15]            −9 [−16, −4]
               All affinity removed, alternative specifications
               Separate regional confederation bonuses −40 [−68, −15]         23 [−23, 73]
               Partially pooled regional bonuses             −41 [−67, −17]   24 [−22, 73]
               Region-by-finalist effects                    −50 [−71, −28]   34 [12, 56]
               Region-by-nominee effects, prior sd 0.25 −50 [−76, −30]        40 [12, 62]
               Region-by-nominee effects, prior sd 0.5       −47 [−74, −22]   43 [11, 75]
               Region-by-nominee effects, prior sd 1         −43 [−77, −11]   45 [4, 87]
               One compatriot coefficient per pair           −49 [−70, −26]   36 [14, 58]


change, −47 points (−70 to −22) in 2019 and 37 (16 to 60) in 2024. The observed margins of 7
and 41 points are single realizations, so the comparison conveys the size of the effect rather than
decomposing the observed result.
    Nearly all of the effect runs through the shared confederation and the European journalists
(Table 2). The same-nation and same-league-country terms concern few journalists and change the
margin by less than four points, and 53 journalists in 2019 and 41 in 2024 shared a confederation
with the European finalist, against 10 and 10 with the South American one.
    The confederation bonus may also differ by region, or stand in for region-specific appeal of
particular nominees, such as European journalists’ regard for van Dijk on grounds the season
record misses. The lower panel of Table 2 refits the model with separate or partially pooled
regional bonuses and with region-by-finalist effects, one coefficient for each region and finalist. In
2019 the bonus differs by region: with separate bonuses it is 0.60 (0.21 to 0.99) for European and
1.91 (1.38 to 2.47) for African journalists, and the between-region standard deviation of the pooled
bonuses is 1.08 (0.49 to 1.90). The pooled bonuses predict the 2019 ballots better than the common
one, by 8.2 in expected log predictive density (standard error 3.0, Monte Carlo error 0.3), and as
well as separate bonuses (Supplement S6). The common coefficient 0.88 thus averages a large
African and a smaller European bonus and applies the average to the European journalists, whose
ballots carry the effect on the outcome. Under the pooled bonuses the shift is −41 (−67 to −17)
points, and removing affinity raises Lionel Messi’s probability of winning from 0.49 to 0.76; with a
common bonus and region-by-finalist effects the shift is −50 (−71 to −28). In 2024 the pooled and


                                                   17

common bonuses predict about equally well (difference 1.7, standard error 1.6; indicative, as the
2024 regional fits do not meet the log-likelihood criterion). With a common bonus the shift survives
region-by-finalist effects, 34 (12 to 56) points, but not regional bonuses: with pooled bonuses it
is 24 (−22 to 73) points, and the between-region standard deviation, 0.99 (0.16 to 2.00), nearly
reproduces its half-normal prior (0.06 to 1.96). Reweighting the draws to prior scales of one half
and two gives shifts of 26 (−11 to 66) and 23 (−28 to 73) points (Supplement S6.7). The 2024
ballots thus do not pin down the regional structure of the bonus; the 2024 refits mix less well than
the primary fit and are indicative.
    The table also reports refits with one coefficient for every region and nominee. A journalist’s
region is the confederation of their country, so the likelihood cannot separate these effects from
the confederation bonus (Supplement S6.4): those rows are a decomposition defined by the prior,
whereas the region-by-finalist refit is identified by the likelihood.
    European journalists alone would have elected the European finalist in both cycles, and the
other journalists the South American one (Table 1). Without affinity the 2019 split disappears,
with Lionel Messi winning with probability 0.76 in a European jury and 0.80 in a non-European
one, but the 2024 split does not (0.81 and 0.26 for Rodri); Section 5.3 asks whether the data require
this split to run through voting styles.

4.3   Jury composition and scoring rule
The 2024 jury is smaller and more European than the 2019 jury (Section 2.3). With a common
bonus, moving the 2019 jury to the 2024 regional shares lowers Lionel Messi’s probability from 0.55
to 0.48 (bootstrap 0.45), reducing it to 99 journalists gives 0.51, and the 2024 countries give 0.47.
For Rodri the corresponding probabilities are 0.52 (bootstrap 0.54), 0.68 with 176 journalists, and
0.57. Over a grid of jury sizes and European shares (Supplement Table S16), moving the European
share from one fifth to one half changes the official winner’s probability by at least 0.30 in 2019
and 0.33 in 2024 at every size, whereas changing the size at a fixed share changes it by at most
0.14 and 0.11, mostly because a small jury pulls the probability toward one half. With pooled
regional bonuses the share effect remains (0.49 to 0.40 in 2019), and over the grid the share moves
the probability by at least 0.24 and 0.23, the size by at most 0.07 and 0.13. This reflects the small
expected margins of these two races, not ranked juries in general, and describes the fitted model
under another jury, not the effect of the 2022 reform.
    Plurality gives one point to the first name on a ballot, and Borda scoring gives k points to
the first name, k − 1 to the second and so on, with unranked nominees receiving none. With new
journalists from the same countries, plurality and Borda scoring give Lionel Messi probabilities of
0.55 and 0.55, and Rodri 0.81 and 0.62. On the same simulated juries, the official rule and plurality
elect different winners in 15% of juries in 2019 and 22% in 2024, and the official rule and Borda in
5% and 10%. The observed 2019 ballots show how the rule can decide a close race: van Dijk received
more first places than Messi (69 against 61) and was ranked above him on 88 ballots against 86,
yet Messi won on points. For plurality the model and the bootstrap disagree in 2019 (0.55 against
0.23). The disagreement is consistent with a calibrated model: van Dijk’s observed lead of 8 first
places has predictive tail probability 0.23 under new juries, while the model’s expected lead for
van Dijk is −3 (−18 to 13). The bootstrap inherits the observed first places, whereas the model
estimates first-choice probabilities from the whole ballot, so for a rule that uses first places alone
the bootstrap is the more direct guide.
    Answer to Q1. Both results were fragile under the model and under a resampling of the ballots,
and much of the fragility reflects uncertainty about the parameters. In 2019 the confederation
bonus differs by region, and under partially pooled regional bonuses the fitted model attributes to


                                                 18

affinity, mainly the European journalists’ bonus for nominees of their own confederation, a fall in
Messi’s probability of winning from 0.76 to 0.49 (from 0.84 to 0.55 with a common bonus): the
fitted model gives a near toss-up with affinity and a probable Messi win without it, and a common
bonus with region-by-finalist effects gives the same conclusion. In 2024 the model with a common
bonus attributes 37 points (16 to 60) of Rodri’s expected margin to affinity, but with separate
or partially pooled regional bonuses the direction of the effect is uncertain, and the regional split
remains without affinity. In both cycles and under both bonus specifications, the regional shares
of the jury change the official winner’s probability more than its size does, and plurality and the
official rule elect different winners in 15% and 22% of simulated juries.


5     Ballots, Voting Styles and Regions
5.1   Q2: what does a ballot reward?
Affinity. Figure 4a and Supplement Table S10 report the affinity coefficients, which we read as
associations (Section 4.2): how much more readily journalists rank nominees who share their nation,
confederation or league country than nominees of equal estimated standing. In 2019 journalists
favor compatriots strongly. The same-nation coefficient is 3.09 (90% interval 2.12 to 4.07), so for
a journalist of average precision choosing a first name, a compatriot is 21.9 times as likely to be
chosen as a nominee of equal standing from the same confederation and 53 times as likely as one
from another confederation (posterior medians). The same-confederation coefficient is 0.88 (0.46
to 1.27), and playing in the journalist’s country adds nothing (−0.13, −1.08 to 0.82). In 2024 the
same-nation coefficient falls to 0.80 (0.03 to 1.59), the same-confederation coefficient is 0.55 (0.23
to 0.90), and the same-league-country coefficient is 1.56 (0.66 to 2.44). These estimates condition
on each nominee’s utility, unlike the raw contrasts of Section 2.3, and agree in direction with the
similarity bias reported for the FIFA award by Coupé et al. (2018) and Johnson and McCarthy
(2022).
    The three coefficients rest on different numbers of journalists: 149 in 2019 and 73 in 2024 share
a confederation with some nominee, but only 15 and 13 a nation, and 7 and 5 a league country, so
the 2024 league-country coefficient describes a handful of journalists (Supplement Table S17 gives
the counts by region). No single journalist drives the estimates: leaving out one journalist at a
time, by Pareto-smoothed importance weights, keeps the same-nation coefficient between 2.76 and
3.35 in 2019 and the same-league-country coefficient between 1.02 and 1.73 in 2024 (Supplement
S8).
    Attention down the ballot. Choices become noisier with position (Figure 4b). In 2019 the
precision of the second choice is 0.81 (0.66 to 0.98) and that of the fifth 0.50 (0.40 to 0.61) relative
to the first. In 2024 the second choice is as precise as the first (1.12, 0.85 to 1.45), and precision
falls to 0.40 (0.28 to 0.55) at the tenth position.
    Season record and unexplained nominee effect. The posterior favors small trees (median 3
leaves in 2019 and 5 in 2024), split most often on the European club competition stage in 2019 and
the national-team tournament result in 2024. By the baseline-Shapley contributions of Figure 5
(Sundararajan and Najmi, 2020), club covariates account for 30% to 52% of the tree component of
the utility, not of the whole ballot, in 2019 and individual covariates for 27% to 47%, depending
on the style; in 2024 club covariates contribute at most 4%, and individual (41% to 65%) and
international covariates (30% to 53%) share the rest. The season record nevertheless explains a
small part of the spread in standing: the ratio of the variance of the nominee residuals to that of the
style utilities is 0.92 to 0.96 across styles in 2019 and 0.76 to 0.97 in 2024. Rarely ranked nominees
do not drive the ratio: over the 10 and 17 nominees ranked on at least a tenth of the ballots it

                                                  19

                      (a) Journalist-player affinity                                       (b) Rank-position precision

       same nation

                                                                                     1.2




                                                                      Precision αm
                                                                                     0.8
 same confederation


                                                                                     0.4


same league country
                                                                                     0.0
                       -1    0         1       2          3      4                          1   2   3   4   5    6   7    8   9   10
                                 Affinity coefficient γ                                                 Rank position m

                                                              2019    2024



Figure 4: (a) Posterior means and 90% intervals of the affinity coefficients. (b) Posterior means
and 90% bands of the rank-position precisions, with α1 = 1. The precisions are not constrained to
decline: in 2024 the posterior mean of α2 exceeds one.


is 0.83 to 1.05 in 2019 and 0.74 to 1.00 in 2024. The unexplained nominee effect, which contains
reputation and, in 2019, the career criterion and the autumn form missing from the covariates,
therefore carries most of a nominee’s standing. How standing divides between the tree and this
effect depends on the prior scale sb of the residuals: across sb = 0.5, 1.0 and 2.0 the variance ratio
ranges from 0.84 to 0.97 in 2019 and from 0.62 to 1.00 in 2024 (Supplement Table S11). The effect
carries most of the standing under each scale, but in 2019 a smaller sb shifts the tree’s share from
club toward individual covariates.
    Journalist precision. Only 9 journalists in 2019 and 4 in 2024 have posterior mean precision
below one half. The precision measures agreement with the fitted styles, not the quality of a
judgment.
    Answer to Q2. A nominee’s standing rests mostly on what the season record does not capture,
the unexplained nominee effect, of which reputation is one component. Similarity bias is large
for the journalists it concerns: the 2019 compatriot bonus of 3.09 is comparable to the gap of
3.0 between the second and the fifth nominee in the consensus utilities, but few journalists have
a compatriot among the nominees. The smaller confederation bonus concerns most of the jury
and is the part of affinity that bears on the outcome. Within the season record, club success and
individual production account for most of the tree utility in 2019, and individual and national-team
performance in 2024.

5.2   Q3: one electorate or several voting styles?
Figure 6 compares the posterior of the number of styles with its prior after conditioning on occu-
pancy. In 2019 the posterior probability of two or more styles is 0.88 against a prior probability
of 0.47 (Bayes factor 8.2), and the modal number is 3, the bound. In 2024 the posterior prob-
ability of two or more styles is 1.00, with 0.40 on four styles and 0.37 on five, the bound. The
data thus indicate more than one style but do not determine how many, and we read the styles


                                                                 20

                2019                                                  2024
                    Style 1           Style 2           Style 3            Style 1             Style 2           Style 3           Style 4


   Individual



        Club



International



        Role


                0     1       2   0     1       2   0     1       2   0     1        2   0       1       2   0    1        2   0    1        2
                          Mean |contribution| (utility)                                      Mean |contribution| (utility)


Figure 5: Mean absolute baseline-Shapley contribution of each covariate group to the tree utility,
by voting style at the modal number of styles, with 90% intervals. These are contributions to the
tree component, not shares of total nominee standing or causal effects. The 2024 style labels are
not well determined and are interpreted qualitatively (Supplement S6.1). Supplement S6.17 defines
the baseline-Shapley calculation.


as components that approximate heterogeneity among journalists rather than as distinct types of
voter. With Kmax set to 2 to 5 in 2019 the posterior probability of more than one style lies be-
tween 0.78 and 0.94, and the headline counterfactuals barely move: the affinity shift lies between
−52 and −45 points. In 2024, with Kmax from 3 to 6, the posterior probability of more than one
style is at least 0.99 and the shift lies between 35 and 37 points (Supplement Tables S14 and S15).
Raising the bound moves posterior mass to more styles: the posterior mean of K rises from 2.44
at Kmax = 3 to 3.34 at Kmax = 5 in 2019 and from 4.11 to 4.48 at Kmax = 6 in 2024, where the
posterior probability of Kmax styles is 6 and 15 times its prior probability, as expected when styles
approximate heterogeneity (Supplement S2.3).
    The styles are weakly separated (Figure 7). The mean posterior entropy of a journalist’s allo-
cation is 0.98 in 2019 and 0.94 in 2024, against maxima of 1.10 and 1.39 for uniform allocations
over three and four styles, so most journalists cannot be assigned to a style with confidence. The
2019 styles differ in what they reward: one weights club success most heavily and gives Virgil van
Dijk a first-choice probability of 0.57 against 0.20 for Lionel Messi, and another weights individual
production and reverses the order, 0.51 for Lionel Messi against 0.20 for Virgil van Dijk. In 2024
the styles divide by finalist: in the partition that minimizes the posterior expected Binder loss,
clusters totalling 52 journalists most often place Rodri first and clusters totalling 47 place Vinícius
Júnior first. In 2019 a single style with the same layers predicts nearly as well as the full model
(−1.8, standard error 2.2, in expected log predictive density), and the posterior probability of two
or more styles ranges from 0.54 to 0.99 across the priors for the journalist precisions. In 2024 a
single style is worse than the best model by 11.8 (standard error 6.1) in expected log predictive
density.
    Answer to Q3. The ballots are more heterogeneous than a single ranking with affinity and
journalist precisions allows, but they do not divide the jury into well-separated styles. In 2019 the
evidence for more than one style is modest and depends on the prior. In 2024 several styles improve


                                                                      21

                    2019                                            2024
              75%                                            75%

                                               0.56
Probability




              50%                                            50%
                                                                                                                          0.40
                                                                                                                                   0.37
                                   0.32

              25%                                            25%                                             0.19
                        0.12
                                                                                             0.04
                                                                         0.00
              0%                                               0%
                         1          2           3                         1                    2              3                4    5
                         Number of voting styles K                                                 Number of voting styles K

                                                             Posterior     Prior (occupied styles)



Figure 6: Posterior of the number of voting styles and its prior after conditioning on every style
being occupied. The posterior puts its largest mass at or next to the bound Kmax in both cycles,
and the allocation of most journalists to styles is uncertain (Section 5.2).




                        2019                                                                   2024


              Europe
                                                                                     Europe




               Africa

                                                                                      Africa



      Asia-Pac.                                                                    Asia-Pac.


                                                                                N. America
N. America
                                                                                S. America
 S. America

                                                       Posterior co-clustering probability


                                                      0.00       0.25      0.50        0.75           1.00


Figure 7: Posterior probability that two journalists share a voting style, with journalists ordered
by region and, within region, by average-linkage clustering of these probabilities. Blocks of high
probability would indicate well-separated styles.




                                                                              22

prediction and separate the supporters of the two finalists, but their number is not determined. In
neither cycle can most journalists be assigned to a style with confidence.

5.3   Q4: does region predict style?
Because style labels switch between draws, we measure the association between region and style by
a label-invariant contrast: the posterior probability that two journalists from the same region share
a style, minus that for two journalists from different regions. The contrast is 0.086 (90% interval
−0.009 to 0.244) in 2019 and 0.100 (0.022 to 0.229) in 2024, so journalists from the same region are
somewhat more likely to share a style, clearly so only in 2024 (Supplement Figure S1 gives the style
probabilities by region). Region can act through the gate or through the confederation bonus, and
the posterior partly trades one for the other: across draws, the correlation between the confederation
coefficient and the mean total-variation distance between the regions’ style distributions is −0.31
in 2019 and −0.08 in 2024. Without affinity, region can affect ballots only through the gate. The
European and non-European juries of Section 4 still differ without affinity in 2024 but not in
2019, so in the fitted 2024 model the regional split runs partly through the gate. A model with a
constant gate predicts as well, however (Supplement Table S22), and gives nearly the same outcome
probabilities: under it the official winner wins with probability 0.69 with affinity and 0.53 without
in 2024 (0.56 and 0.88 in 2019; Supplement Tables S14 and S15). The data therefore do not require
a regional gate; it is one decomposition the ballots allow.
    Answer to Q4. Region predicts style weakly, and the gate adds little predictive information. In
the fitted 2019 model the regional difference in the outcome comes from affinity. In 2024 the fitted
model routes part of it through differences between regions in the prevalence of voting styles, but
a model without a regional gate fits the ballots as well, so this attribution is not established.

5.4   Q5: the two cycles compared
The nominees, ballot length, evaluation window and jury all differ between the cycles, so the
comparison is descriptive. Both races were between a European and a South American nominee,
and in both the European journalists’ confederation bonus favored the European. In 2019 the
model attributes to the bonus most of the fall in Messi’s probability of winning; in 2024 its effect
is not established once it may differ by region. Affinity changed form, from a strong compatriot
bonus and no league-country bonus in 2019 (3.09 and −0.13) to a weaker compatriot bonus and
a league-country bonus resting on 5 journalists in 2024 (0.80 and 1.56). The longer ballot may
contribute, since ten places leave more room for players from the home league, but two cycles
cannot separate this from changes in the jury. The criteria that separate the styles moved with the
season, from club success in 2019 to individual and national-team performance in the European
Championship year, and the 2024 styles separate the two finalists’ supporters rather than criteria.
    Model assessment is reported in Supplement S8. Predictive comparisons support the perfor-
mance structure, residual effects and rank-position precision, but neither predictive checks nor style
recovery establish sharply separated voting blocs. Compatriot votes remain under-predicted, and
the 2024 comparisons inherit the convergence limitations of their fits.


6     Discussion
We develop a Bayesian framework for partial rankings that combines a shared soft tree, an unknown
number of voting styles, region-dependent mixing probabilities and journalist–nominee affinity. The
common performance basis makes styles comparable, while joint posterior inference propagates


                                                 23

uncertainty to award-outcome comparisons. Identification and consistency hold under stated con-
ditions. In the Ballon d’Or data, the fitted model attributes much of the closeness of the 2019 race
to the European journalists’ confederation bonus, leaves the direction of the 2024 affinity effect
unsettled, and finds that regional representation changes winning probabilities more than jury size,
although the ballots do not split into sharply separated voting blocs.
    Several limitations remain. Affinity measures association, not a causal preference effect, and can
reflect familiarity or omitted regional criteria. The two cycles differ in nominees, electorates and
evaluation windows, so they do not identify the effect of the 2022 reform. Each has only 30 nominee
records, with imperfect performance measurements and weakly separated styles. Identification
relies on an unverified expert-mixture condition, and style-count consistency requires a distinct-
style prior restriction not imposed in the fitted model. Computational diagnostics also limit the
2024 style summaries and auxiliary comparisons (Supplement S6.1). The outcome comparisons are
model-based predictions under specified changes, not causal claims about alternative juries.
    Future work could extend the framework longitudinally, allowing performance relationships,
voting styles and regional representation to evolve across awards while accounting for changing
nominees and rules. A second direction is conformal inference for prediction, using ranking-based
conformity scores to construct prediction sets for future ballots, nominee ranks or award win-
ners. Establishing coverage would require calibration schemes suited to dependent voters, temporal
change and varying candidate sets; the present posterior intervals do not provide such guarantees.
Richer affinity measures and hierarchical country effects could further distinguish national from
regional variation.


Supplementary material
Data construction and corrections (S1); the theory summarized in Section 3.6 and its proofs (S2);
the priors and the sampler’s moves and acceptance ratios (S3); validation of the sampler (S4); the
simulation study (S5); additional results (S6); sensitivity analyses (S7); model assessment (S8).

Code and data
A zip archive with the ballots, the nominee and journalist data, and the code that builds the data,
fits the models and writes every number, table and figure of the article into its LaTeX sources,
with the stored result summaries but not the posterior draws, which refitting rebuilds (run times
in Supplement S3.2). The licenses of the Opta-derived league measures may restrict redistribution,
so for these columns the archive names the source tables (with URLs) and gives the player and
season identifiers and the merging code in place of the values.


References
Agence France-Presse. Ballon d’Or to revamp format from next season. The 42, https://www.
 the42.ie/ballon-dor-format-5708303-Mar2022/, 2022. Published 11 March 2022; accessed
 10 October 2026.

Alan Baldwin. Van Dijk deserved to win Ballon d’Or, says Klopp. Reuters, republished by Eu-
  ronews, 2019. URL https://www.euronews.com/2019/12/03/van-dijk-deserved-to-win-
  ballon-dor-says-klopp. 3 December 2019.




                                                 24

William Benter. Computer based horse race handicapping and wagering systems: A report. In
 Donald B. Hausch, Victor S. Y. Lo, and William T. Ziemba, editors, Efficiency of Racetrack
 Betting Markets, pages 183–198. World Scientific, Singapore, 2008. doi: 10.1142/9789812819192_
 0019. Reprint of the 1994 Academic Press edition.

Diana Cai, Trevor Campbell, and Tamara Broderick. Finite mixture models do not reliably learn
  the number of components. In Proceedings of the 38th International Conference on Machine
  Learning, volume 139 of Proceedings of Machine Learning Research, pages 1158–1169. PMLR,
  2021.

François Caron, Yee Whye Teh, and Thomas Brendan Murphy. Bayesian nonparametric Plackett–
  Luce models for the analysis of preferences for college degree programmes. The Annals of Applied
  Statistics, 8(2):1145–1181, 2014. doi: 10.1214/14-aoas717.

Hugh A. Chipman, Edward I. George, and Robert E. McCulloch. Bayesian CART model search.
 Journal of the American Statistical Association, 93(443):935–948, 1998. doi: 10.1080/01621459.
 1998.10473750.

Tom Coupé, Olivier Gergaud, and Abdul Noury. Biases and strategic behaviour in performance
  evaluation: The case of the FIFA’s best soccer player award. Oxford Bulletin of Economics and
  Statistics, 80(2):358–379, 2018. doi: 10.1111/obes.12201.

Ke Deng, Simeng Han, Kate J. Li, and Jun S. Liu. Bayesian aggregation of order-based rank
 data. Journal of the American Statistical Association, 109(507):1023–1039, 2014. doi: 10.1080/
 01621459.2013.878660.

John W. Emerson, Miki Seltzer, and David Lin. Assessing judging bias: An example from the 2000
  Olympic games. The American Statistician, 63(2):124–131, 2009. doi: 10.1198/tast.2009.0026.

Dennis Fok, Richard Paap, and Bram van Dijk. A rank-ordered logit model with unobserved
  heterogeneity in ranking capabilities. Journal of Applied Econometrics, 27(5):831–846, 2012.
  doi: 10.1002/jae.1223.

Sylvia Frühwirth-Schnatter, Gertraud Malsiner-Walli, and Bettina Grün. Generalized mixtures
  of finite mixtures and telescoping sampling. Bayesian Analysis, 16(4):1279–1307, 2021. doi:
  10.1214/21-ba1294.

Victor Ginsburgh and Abdul G. Noury. The Eurovision Song Contest. is voting political or cultural?
  European Journal of Political Economy, 24(1):41–52, 2008. doi: 10.1016/j.ejpoleco.2007.05.004.

Isobel Claire Gormley and Thomas Brendan Murphy. A mixture of experts model for rank data
  with applications in election studies. The Annals of Applied Statistics, 2(4):1452–1477, 2008. doi:
  10.1214/08-aoas178.

Sachin Gupta and Pradeep K. Chintagunta. On using demographic variables to determine segment
  membership in logit mixture models. Journal of Marketing Research, 31(1):128–136, 1994. doi:
  10.1177/002224379403100111.

Jerry A. Hausman and Paul A. Ruud. Specifying and testing econometric models for rank-ordered
  data. Journal of Econometrics, 34(1–2):83–104, 1987. doi: 10.1016/0304-4076(87)90068-6.




                                                 25

Gustavo Hofman and Rodrigo Fáez.     Vinícius Júnior, Real Madrid to skip Ballon d’Or
 awards. ESPN, 2024. URL https://global.espn.com/football/story/_/id/42052014/
 child/child/Message. 28 October 2024.

Guanyu Hu and Xiao Wang. Supplement to “Close Races and Similarity Bias: A Bayesian Analysis
 of the Ranked Ballots for the Ballon d’Or”, 2026.

Matteo Iacopini, Eoghan O’Neill, and Luca Rossini. Static and dynamic BART for rank-order
 data. Journal of Business & Economic Statistics, 2026. doi: 10.1080/07350015.2025.2604128.
 Published online 13 April 2026.

Ozan Irsoy, Olcay Taner Yildiz, and Ethem Alpaydin. Soft decision trees. In Proceedings of the
 21st International Conference on Pattern Recognition, pages 1819–1822, 2012.

Robert A. Jacobs, Michael I. Jordan, Steven J. Nowlan, and Geoffrey E. Hinton. Adaptive mixtures
  of local experts. Neural Computation, 3(1):79–87, 1991. doi: 10.1162/neco.1991.3.1.79.

Michael R. Johnson and Ian P. McCarthy. Cultural similarity and impartiality on voting bias: The
 case of FIFA’s World’s Best Male Football Player Award. PLOS ONE, 17(7):e0270546, 2022.
 doi: 10.1371/journal.pone.0270546.

S. R. Johnson, D. A. Henderson, and R. J. Boys. Revealing subgroup structure in ranked data
  using a Bayesian WAND. Journal of the American Statistical Association, 115(532):1888–1901,
  2020. doi: 10.1080/01621459.2019.1665528.

Wagner A. Kamakura and Gary J. Russell. A probabilistic choice model for market segmentation
 and elasticity structure. Journal of Marketing Research, 26(4):379–390, 1989. doi: 10.1177/
 002224378902600401.

Nolan Kopkin and Andrew Roberts. Biases in elections with well-informed voters: Evidence from
 public voting for football awards. Social Science Quarterly, 103(7):1551–1571, 2022. doi: 10.
 1111/ssqu.13216.

Danielle Li. Expertise versus bias in evaluation: Evidence from the NIH. American Economic
 Journal: Applied Economics, 9(2):60–92, 2017. doi: 10.1257/app.20150421.

Xinran Li, Dingdong Yi, and Jun S. Liu. Bayesian analysis of rank data with covariates and
  heterogeneous rankers. Statistical Science, 37(1):1–23, 2022. doi: 10.1214/20-STS818.

Antonio R. Linero and Yun Yang. Bayesian regression tree ensembles that adapt to smoothness
 and sparsity. Journal of the Royal Statistical Society Series B: Statistical Methodology, 80(5):
 1087–1110, 2018. doi: 10.1111/rssb.12293.

R. Duncan Luce. Individual Choice Behavior: A Theoretical Analysis. Wiley, New York, 1959.

Jeffrey W. Miller and Matthew T. Harrison. Mixture models with a prior on the number of
  components. Journal of the American Statistical Association, 113(521):340–356, 2018. doi: 10.
  1080/01621459.2016.1255636.

Cristina Mollica and Luca Tardella. Bayesian Plackett–Luce mixture models for partially ranked
  data. Psychometrika, 82(2):442–458, 2017. doi: 10.1007/s11336-016-9530-0.

Michael Pearce. Efficient Bayesian inference for Benter models on ranked data, 2026.

                                               26

Michael Pearce and Elena A. Erosheva. Modeling preferences: A Bayesian mixture of finite mixtures
 for rankings and ratings. Journal of the American Statistical Association, 120(551):1621–1632,
 2025. doi: 10.1080/01621459.2024.2444700.

R. L. Plackett. The analysis of permutations. Applied Statistics, 24(2):193–202, 1975. doi: 10.
  2307/2346567.

Lapo Santi and Nial Friel. The Bradley–Terry stochastic block model. The Annals of Applied
  Statistics, 20(2):1766–1787, 2026. doi: 10.1214/26-AOAS2193.

Lapo Santi, Nial Friel, and Valeria Vitelli. Bayesian Plackett–Luce latent block models for ranked
  data, 2026. URL https://arxiv.org/abs/2607.26949.

Dirk Schäfer and Eyke Hüllermeier. Dyad ranking using a bilinear Plackett–Luce model. In Ma-
  chine Learning and Knowledge Discovery in Databases (ECML PKDD 2015), Lecture Notes in
  Computer Science, pages 227–242, Cham, 2015. Springer. doi: 10.1007/978-3-319-23525-7_14.

Dirk Schäfer and Eyke Hüllermeier. Dyad ranking using Plackett–Luce models based on joint feature
  representations. Machine Learning, 107(5):903–941, 2018. doi: 10.1007/s10994-017-5694-9.

Laura Spierdijk and Michel Vellekoop. The structure of bias in peer voting systems: lessons from
  the Eurovision Song Contest. Empirical Economics, 36(2):403–425, 2009. doi: 10.1007/s00181-
  008-0202-5.

Mukund Sundararajan and Amir Najmi. The many Shapley values for model explanation. In
 Proceedings of the 37th International Conference on Machine Learning, volume 119 of Proceedings
 of Machine Learning Research, pages 9269–9278. PMLR, 2020.

TNT Sports. Ballon d’Or 2022: How does the format for the Ballon d’Or work? changes made
 to football’s prestigious award. https://www.tntsports.co.uk/football/ballon-d-or/
 2021/ballon-dor-2022-how-does-the-format-for-the-ballon-dor-work-changes-made-
 to-footballs-prestigious-aw_sto9181603/story.shtml, 2022. Updated 12 October 2022;
 accessed 11 October 2026.

Théo Troude. What do you really need to do to win the Ballon d’Or? Ballon d’Or, France
 Football, 2026. URL https://ballondor.com/news/posts/what-do-you-really-need-to-
 do-to-win-the-ballon-dor.

UEFA.    Rodri wins 2024 men’s Ballon d’Or, 2024a.    URL https://www.uefa.com/
 uefachampionsleague/news/0292-1c33aa864c69-d47a84004f4d-1000--rodri-wins-2024-
 men-s-ballon-d-or/. 28 October 2024.

UEFA. Ballon d’Or: How are the winners decided?, 2024b. URL https://www.uefa.com/
 ballondor/news/0292-1c2705cb8fd5-8f2dcb111a8a-1000--ballon-d-or-how-are-the-
 winners-decided/. 28 October 2024.

Zhibing Zhao and Lirong Xia. Learning mixtures of Plackett–Luce models from structured partial
  orders. In Advances in Neural Information Processing Systems 32, pages 10143–10153, 2019.

Eric Zitzewitz. Nationalism in winter sports judging and its lessons for organizational decision
  making. Journal of Economics & Management Strategy, 15(1):67–99, 2006. doi: 10.1111/j.1530-
  9134.2006.00092.x.


                                               27

