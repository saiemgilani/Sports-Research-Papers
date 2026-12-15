<!-- source: library/preprints/arXiv/2026/2026 - The Price of Velocity A Causal Analysis of Pitcher Injury Risk - Glazer et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.22900 -->
<!-- authors: Amanda Glazer, Scott Powers, Rose Graves, Marina Vannucci -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-15; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Price of Velocity: A Causal Analysis of Pitcher Injury Risk

                                               The Price of Velocity: A Causal Analysis of Pitcher
                                                                   Injury Risk
                                                   Amanda Glazer, Scott Powers, Rose Graves, Marina Vannucci
                                                                               December 15, 2026
arXiv:2612.22900v1 [stat.AP] 14 Dec 2026




                                                                                       Abstract
                                                    Ulnar collateral ligament (UCL) injuries have become an increasing concern in
                                                professional baseball, with fastball velocity widely cited as a risk factor. However,
                                                existing studies are largely correlational, comparing injured and non-injured pitchers
                                                on average velocity rather than estimating the causal effect of a velocity change on
                                                subsequent injury risk. We develop a three-step causal framework to address this gap.
                                                First, we apply a changepoint detection algorithm to identify pitchers who exhibit a
                                                statistically significant sustained increase in four-seam fastball velocity. Second, we
                                                construct a matched cohort using an efficient implementation of GroupMatch with
                                                instance replacement, which accommodates rolling treatment assignment by matching
                                                treated pitcher-starts to comparable control pitcher-starts flexibly across time. Third,
                                                we estimate the survival probability causal effect (SPCE) using weighted Kaplan-Meier
                                                estimators, with inference via block bootstrap. Applying this framework to pitch-level
                                                Statcast data from the 2017–2024 MLB seasons, we find no statistically significant
                                                evidence that a sustained fastball velocity increase elevates UCL surgery risk over our
                                                follow-up period. However, the estimated effects are too uncertain to rule out clinically
                                                meaningful increases in injury risk. Beyond baseball, our framework applies whenever
                                                treatment status and onset must be inferred from longitudinal data, and we make
                                                explicit the identification assumptions it requires.


                                           1    Introduction
                                           Ulnar collateral ligament (UCL) injuries have become an increasingly large concern in pro-
                                           fessional baseball, with rates of UCL, or “Tommy John,” surgery rising over the past two
                                           decades (Blum 2024). UCL surgery typically requires 12-18 months of recovery before a Ma-
                                           jor League Baseball (MLB) player is able to pitch again at the major league level, if at all.
                                           Due to the substantial negative impact on player health and performance, there is serious
                                           interest in identifying modifiable risk factors that could inform UCL injury prevention.
                                               A large body of literature has focused on identifying risk factors for elbow injury among
                                           MLB pitchers, with much of this work centering on fastball velocity. The four-seam fastball
                                           is both the most commonly thrown pitch in MLB and, on average, the fastest, so a pitcher’s
                                           four-seam velocity is a natural proxy for how hard they throw overall; harder throwing


                                                                                           1
plausibly places increased strain on the UCL and elevates injury risk. Consistent with this
reasoning, numerous studies have found a positive association between fastball velocity and
elbow injury risk (Chalmers et al. 2016, Whiteside et al. 2016, DeFroda et al. 2016, Prodromo
et al. 2016, Mastroianni et al. 2025), and MLB’s own internal qualitative study from 2024
identified rising fastball velocities as a likely cause of the league-wide increase in pitcher
injuries (Blum 2024).
     This evidence, however, is correlational and cannot establish whether increases in fastball
velocity themselves causally increase injury risk. In fact, several studies using MLB data
have failed to find a statistically significant difference in pitch velocity between pitchers
who underwent UCL reconstruction and matched-control pitchers who did not (Keller et al.
2016, Portney et al. 2019, Cohen et al. 2022). These conflicting findings may result in part
from differences in confounding control across studies: cohorts that are not matched on
factors such as age, MLB experience, performance quality, workload, or underlying pitching
mechanics may show a velocity–injury association that is driven by these correlated factors
rather than by velocity itself (Portney et al. 2019).
     Pitchers who throw harder may systematically differ from those who throw softer in
ways that independently affect injury risk, such as mechanical profile, workload, and injury
history. These differences are compounded by the fact that MLB pitchers are a highly
selected population, since reaching and remaining in the major leagues depends strongly on
velocity, performance, and health. This selection means that velocity is closely intertwined
with other factors that affect injury risk, consistent with the conflicting findings above, and
that pitchers who experience a velocity increase may have few close comparators among
those who do not. We therefore expect any design that requires close comparisons to retain
only a subset of pitchers with velocity increases, and our conclusions apply to pitchers who
have already reached the major leagues and for whom comparable controls exist. Because
velocity changes cannot be randomly assigned, estimating their causal effect requires a careful
analysis of observational data.
     Quantifying the causal effect of a pitcher’s velocity increase on injury risk poses several
methodological challenges. First, defining treatment itself is not straightforward: velocity
fluctuates naturally from pitch to pitch and generally declines gradually over a pitcher’s
career due to aging, so a single fast start or an arbitrary threshold comparison is not suffi-
cient to identify an actual sustained shift in a pitcher’s underlying velocity. Isolating true
increases from natural noise requires a principled statistical procedure rather than an ad
hoc rule. Second, finding matched controls is complicated by the fact that pitchers can
experience a velocity increase at any point across multiple seasons, meaning treatment as-
signment occurs on a rolling basis (i.e., rolling enrollment) rather than at a single shared
calendar time, as is typically assumed in standard matching frameworks. Third, even with
an appropriate matched comparison, choosing the right estimand is critical: the hazard ratio,
though commonly used in survival analysis, does not have a causal interpretation outside of
restrictive conditions, because it implicitly conditions on survival to time t, a variable that
is itself affected by treatment (Hernán 2010, Martinussen et al. 2020). An estimand robust
to this issue is needed to draw valid causal conclusions about injury risk.
     More broadly, this setting illustrates a class of causal inference problems in which neither
treatment status nor treatment onset is directly observed, but both must be inferred from a
noisy longitudinal process. Unlike conventional rolling enrollment designs, the construction

                                               2
of the treated and control cohorts therefore depends on a preliminary detection procedure
that may itself be influenced by subsequent outcomes. This introduces additional challenges
for causal identification beyond those associated with asynchronous treatment assignment
and time-to-event outcomes. We develop an integrated framework for addressing these chal-
lenges and make explicit the assumptions required for causal interpretation.
    Our work also contributes to a small but growing literature applying formal causal in-
ference methods to sports analytics. Gibbs et al. (2022) study the effect of calling a time-
out on stopping an opposing run in basketball, offering a particularly careful treatment of
the assumptions underlying causal identification in this setting, including the stable unit-
treatment-value assumption (SUTVA). Other applications in basketball include the causal
effect of the two-for-one strategy (Sasan & Swartzentruber 2026) and of in-game momentum
(Weimer et al. 2023), as well as causal approaches to translating player performance across
leagues (Glazer 2026); in football, the causal effect of fourth-down decision-making (Yam
& Lopez 2019); and in baseball, the causal effect of plate discipline (Vock & Vock 2018),
pitching strategy (Nakahara et al. 2023), and double steals (Ortega et al. 2026). To our
knowledge, no prior work has applied a formal causal inference framework to the important
problem of estimating the effect of a velocity changepoint on subsequent UCL surgery risk.
    To address these methodological challenges and to fill this gap in the literature, we develop
a causal framework that evaluates the effect of a sustained velocity increase on subsequent
elbow injury risk. We proceed in three steps that correspond to the methodological challenges
above:

  1. Identify treated units: to address the challenge of defining treatment, we apply a
     changepoint detection algorithm to flag starting pitchers who exhibit a statistically
     significant increase in their fastball velocity by at least 1 mile per hour (mph).
  2. Construct matched control units: to accommodate rolling treatment assignment,
     we use the GroupMatch with instance replacement matching method (Pimentel et al.
     2020, Glazer & Pimentel 2023), which allows treated pitchers to be matched to similar
     control pitcher-timepoints flexibly across time rather than at a single calendar date,
     considering all eligible starts as potential controls. The existing implementation of
     this algorithm (Gellar et al. 2026) is computationally infeasible at the scale of our
     dataset, so we implement an efficient variant that preserves its design features and
     further extend it to allow covariate calipers, ensuring close matches on key covariates
     within matched sets.
  3. Estimate causal effects on injury risk: to avoid the non-causal interpretation of
     the hazard ratio, we compare treated and control units using the survival probability
     causal effect (Mao et al. 2018):
                                    ˆ SPCE (t∗ ) = Sˆ1 (t∗ ) − Sˆ0 (t∗ )
                                    ∆

      where ŜZ (t∗ ) is the Kaplan-Meier estimate of the survival function for group Z at time
      t∗ .

    Applying this framework, we find no clear evidence that a sustained fastball velocity
increase elevates the risk of UCL surgery or throwing arm/elbow Injured List (IL) placement

                                                 3
over the follow-up available within our 2017–2024 study window. However, the uncertainty
in the estimated effects and the limitations of the observational design warrant caution in
interpreting these findings.
    The paper is organized as follows. Section 2 describes the data sources and construction of
pitcher-level covariates. Section 3 defines the treatment, a statistically significant sustained
increase in fastball velocity, and describes the changepoint detection algorithm used to iden-
tify treated units. Section 4 introduces the matching framework, including the adaptation of
the GroupMatch algorithm for this setting. Section 5 defines the survival probability causal
effect and describes the estimation procedure, as well as assumptions. Section 6 presents
the results, including covariate balance diagnostics and treatment effect estimates. Section 7
discusses limitations and directions for future work.


2     Data
We use pitch-level data from the 2017–2024 Major League Baseball seasons obtained from
Baseball Savant.
    For each pitch, we extract pitch type, velocity, spin rate, and vertical break. Fastballs
include generic fastballs (FA), four-seam fastballs (FF), cutters (FC), and sinkers (SI). Using
these data, we construct start-level features by computing rolling averages over each pitcher’s
three most recent starts. The metrics included are summarized in Table 1.
    Metric                                 Definition
    Fastball spin rate                     Mean spin of FA, FF, FC, SI pitches
    Four-seam vertical break               Mean vertical break (with gravity) of FF
                                           pitches
    Slider/sweeper spin rate               Mean spin of SL and ST pitches
    Curveball spin rate                    Mean spin of CU and KC pitches
    Total pitches thrown                   Total pitches in the start
    Percent fastballs thrown               Percent of total pitches that are FA, FF, FC,
                                           or SI
    Percent sliders/sweepers thrown        Percent of total pitches that are SL or ST
    Percent curveballs thrown              Percent of total pitches that are CU or KC
    Percent changeups and splitters thrown Percent of total pitches that are CH or FS

                    Table 1: Start-level rolling metrics (3-start window)

    In addition to the pitch characteristics calculated over the 3-start rolling window, we also
calculate pitcher age (on game date), the pitcher’s appearance number within the season,
and the total number of pitches thrown in the previous calendar year.
    We also consider injury data from Injured List (IL) placements from 2012-2025 and
publicly reported UCL tears resulting in UCL reconstruction (“Tommy John surgery”), UCL
repair with internal brace surgery, or hybrid UCL surgeries from 2010-2025 (Roegele 2026).
These data allow us to construct pre-treatment and time-varying injury history covariates
that capture a pitcher’s baseline elbow health and recent injury burden. Table 2 summarizes
the injury-related features included in our analysis.

                                               4
 Metric                                              Definition
 Prior UCL surgery                                   Indicator for any UCL reconstruction/repair
                                                     prior to the velocity changepoint
 UCL surgery (last 3 years)                          Indicator for any UCL reconstruction/repair
                                                     in the three years prior to the velocity
                                                     changepoint
 Any arm/elbow IL stint (previous season)            Binary indicator for at least one throwing
                                                     arm/elbow IL placement in previous season

                       Table 2: Injury covariates included in the analysis.

3     Treatment definition
To determine the causal effect of an increase in velocity on pitcher elbow injury risk, we
must identify pitchers that experienced an increase in velocity, i.e., our “treated” units.
    Let pitchers be indexed by i = 1, ..., N . We observe a time series of four-seam fastball
velocities {vit : t = 1, ..., Ni }, where t indexes the pitch number, and Ni is the total number
of four-seam fastballs that pitcher i threw.
    We model the observed velocities as

                                            vit = µit + ϵit

     where ϵit is a noise term with zero mean and finite variance. We assume that µi1 , ..., µiNi
is piecewise constant with ki ≥ 0 changepoints: µi,τi,j +1 = µi,τi,j +2 = ... = µi,τi,j+1 ̸= µi,τi,j+1 +1
for j = 0, ..., ki − 1. We represent τij as the changepoints for player i, 0 < τi,1 < ... < τi,ki <
τi,ki +1 < Ni . If ki = 0, pitcher i has no changepoints and µi1 = ... = µiNi is constant across
their career.
     The jth changepoint τij for player i corresponds to a jump in the mean equal to

                                        ∆ij = µi,τij +1 − µi,τij .
    We are interested in changepoints that correspond to an increase in velocity, i.e., ∆ij ≥ 0.
Based on the aging curve analysis in Appendix A, we considered a minimal detectable jump
size δ = 1, such that ∆ij ≥ δ. Appendix C repeats the full analysis with δ = 0.5, the smallest
increase that departs from a pitcher’s expected aging trajectory, and finds substantively
similar results.
    For a pitcher i, we estimated their velocity changepoints {τ̂ij }, restricted to confirmed
increases satisfying ∆ij ≥ δ, using the method outlined in Glazer (2025). This algorithm
identifies candidate changepoints by maximizing a likelihood ratio statistic across all odd-
indexed timepoints. Then, candidate changepoints are evaluated on the even-indexed time-
points (i.e., using split sample inference) using a permutation test with shift parameter δ,
which tests whether the jump size at each candidate changepoint is at least δ. If the p-value
from the permutation test is less than α = 0.05 then we declare the candidate changepoint
a confirmed changepoint. Glazer (2025) show that this procedure controls Type I error at
the nominal level and reports its power as a function of jump size and series length. In sim-
ulations with a single known changepoint, the procedure locates the changepoint to within

                                                    5
a few pitches among detected series, with detection probability depending on series length
and jump size (see Appendix B).
    The changepoint detection algorithm was run on any pitcher who threw at least 80 four-
seam fastballs and at least one season pitching as a starter (which we define as an average of
at least 75 pitches/game for that season). For pitchers with multiple detected changepoints,
the first changepoint was considered the time of entry into “treatment.” We let τ̂i,1 denote
the pitch number of pitcher i’s treatment time (i.e., their first confirmed changepoint), and
let si (τ̂i,1 ) denote the pitcher-start containing pitch τ̂i,1 . We define the set of treated pitcher-
starts as
                            T = {si (τ̂i,1 ) : i has a confirmed changepoint}.
    To illustrate the changepoint procedure in practice, Figure 1 shows a detected change-
point in Gerrit Cole’s four-seam fastball velocity. The changepoint in May 2018 coincides
with Cole joining the Houston Astros and significantly reducing his slider usage in favor of a
four-seam-heavy approach (Sawchik 2019), after which his fastball velocity remains elevated
for several seasons before gradually declining with age.




Figure 1: Gerrit Cole’s four-seam fastball velocity with detected changepoint in May 2018.
Points represent pitch-level velocities, colored by period relative to each changepoint.



4     Matching method: GroupMatch with instance re-
      placement
To match our identified “treated” pitchers (i.e., those with a velocity increase) to similar
“control” pitchers (i.e., those without a velocity increase), we consider control timepoints

                                                  6
Figure 2: Example of GroupMatch with instance replacement. Treated pitchers match to
two control instances (i.e., starts). Control instances can be matched to more than one
treated pitcher, but treated pitchers cannot match to more than one instance from the same
control pitcher.

immediately following each pitcher-start in the regular season. While post-season pitches are
included in the calculation of covariates (e.g., number of pitches thrown in the last year),
post-season starts are not used as matching timepoints due to differences between postseason
and regular-season pitching (e.g., pitchers often throw with greater effort and less volume in
the postseason). We do not include pitchers in our control set that experienced an increase
in velocity of at least δ at any point in their career.
    We match on the covariates listed in Table 1, as well as pitcher age (on game date),
game date (month and day), game year, the pitcher’s appearance number within the season,
and the total number of MLB pitches thrown and average MLB fastball velocity in the last
365 days. We also include the injury covariates listed in Table 2. Start dates in 2017 were
excluded from the match as 2017 is the first season in our dataset, so the calculation of some
covariates, e.g., number of MLB pitches thrown in the last 365 days, will not be accurate for
2017 game dates.
    We use the matching method, GroupMatch with instance replacement, described in
Glazer & Pimentel (2023) and match on Mahalanobis distance computed across all matching
covariates. GroupMatch with instance replacement allows treated pitchers (i.e., those with a
velocity increase) to match with multiple control instances (i.e., starts), but does not allow a
treated pitcher to match to more than one instance from the same control pitcher. Figure 2
visualizes this matching method with a small toy example.
    Glazer & Pimentel (2023) implement GroupMatch with instance replacement as a net-
work flow problem, but note that under instance replacement the match for each treated unit
does not depend on the matches of other treated units. The best matches are therefore the

                                               7
nearest control instances drawn from distinct control pitchers. The network implementation
(Pimentel et al. 2020, Gellar et al. 2026) does not scale to our data, so we implement this
unit-wise procedure directly (Algorithm 1).

 Algorithm 1: GroupMatch with instance replacement and covariate calipers
  Input: Treated pitcher-starts T ; control pitcher-starts C; covariate calipers γ;
           exact-match covariates E; maximum controls per treated unit kmax
  Output: Matched sets {Mu }u∈T with control weights
  for each treated pitcher-start u ∈ T do
     Compute the Mahalanobis distance d(u, c) to all c ∈ C;
     Exclude any c that exceeds the caliper γ on any covariate, or fails to exactly
       match u on E;
     Order the remaining candidates by d(u, c);
     Select the k ≤ kmax closest candidates, allowing at most one start per control
       pitcher;
     if k ≥ 1 then
          Form matched set Mu = {c1 , . . . , ck }, assigning weight 1/k to each ci ∈ Mu ;
     else
          Discard u (no eligible control found);
     end
  end

    We further extend this implementation with covariate calipers and exact-match con-
straints, which only restrict each treated unit’s set of eligible controls, and with a variable
number of controls per treated unit (k ≤ kmax , weighted 1/k). Calipers restrict matches
to control pitcher-starts within a pre-specified distance on covariates: fastball velocity (0.25
SD), age (1 SD), and pitch characteristics including spin rates, pitch usage percentages,
and workload measures (1 SD each). We additionally enforce exact matching on prior UCL
surgery history, prior-season arm/elbow IL stint, and an indicator for whether the start oc-
curred during the pandemic-shortened 2020 season. Matching uses a variable ratio of 1:k
controls per treated unit (k = 1, . . . , 10), retaining all treated units with at least one eligible
control. Within each matched set, control observations are weighted by 1/k so that every
matched set contributes equally to the estimate regardless of how many controls it contains.


5     Survival probability causal effect
Following the matched cohort construction described above, we estimate the causal effect
of a sustained fastball velocity increase on subsequent elbow injury risk using the survival
probability causal effect (SPCE) framework (Mao et al. 2018). For each matched unit, we
define time zero as the index date: the changepoint game date for treated pitchers, and the
corresponding matched game date for control pitchers.




                                                 8
5.1    Outcome and follow-up
We consider two outcomes of interest: 1) UCL surgery and 2) throwing arm IL placement.
UCL surgery is defined as any UCL reconstruction (i.e., Tommy John surgery), UCL repair
with internal brace, or hybrid UCL procedure occurring after the index date. Surgery dates
were obtained from publicly reported records spanning 2010–2025 (Roegele 2026). Throwing
arm IL placement is defined as any Injured List stint due to a throwing arm or elbow injury
occurring after the index date.
    For both outcomes, pitchers are followed from their index date until the event of interest,
retirement from professional baseball (defined as last observed MLB appearance), or the end
of the study period (October 1, 2024), whichever occurs first. Censoring at last observed
MLB appearance accounts for pitchers who left the league without experiencing the outcome,
avoiding the assumption that all pitchers remained at risk through 2024.

5.2    Estimand
Let Ti denote the time (in pitches) from the index date to the outcome (UCL surgery or
throwing arm IL placement) for unit i, and let Zi ∈ {0, 1} indicate control and treated status,
respectively. Let Ti (1) and Ti (0) denote the potential times to outcome with and without a
sustained velocity increase, and let Tm ⊆ T denote the treated pitcher-starts retained after
matching (those with at least one eligible control in Algorithm 1). For z ∈ {0, 1}, define
                                           (︁                  )︁
                                 Sz (t) = P Ti (z) > t | i ∈ Tm .

We focus on the survival probability causal effect at time t∗ ,

                                 ∆SPCE (t∗ ) = S1 (t∗ ) − S0 (t∗ ),

an effect on the treated, restricted to treated pitcher-starts for which comparable controls
exist. A negative value indicates that the velocity increase lowers survival probability, i.e.,
raises the incidence of the outcome by time t∗ .

5.3    Estimation
We estimate the survival functions S0 (t) and S1 (t) separately for control and treated pitchers
using the Kaplan-Meier estimator (Kaplan & Meier 1958). The Kaplan-Meier estimator is
given by:
                                            ∏︂ (︃       dz,m
                                                             )︃
                                 Ŝz (t) =         1−                                        (1)
                                           m:t ≤t
                                                        nz,m
                                              m

   where tm is a time where at least one UCL surgery/throwing arm IL placement is observed
in group z, dz,m is the number of surgeries/IL placements at tm , and nz,m is the number
of pitchers at risk just prior to tm (i.e., pitchers who have neither undergone surgery/IL
placement nor been censored).
   The SPCE is then estimated as the difference between the control and treatment group
survival curves at each time point of interest:

                                                  9
                                   ˆ SPCE (t∗ ) = Ŝ1 (t∗ ) − Ŝ0 (t∗ )
                                   ∆                                                               (2)
    A negative value of ∆   ˆ SPCE (t∗ ) indicates that treated pitchers have lower survival proba-
bility, equivalently, higher cumulative UCL surgery/throwing arm IL placement incidence, at
time t∗ relative to matched controls. We evaluate ∆     ˆ SPCE (t∗ ) at t∗ ∈ {1000, 2000, 3000, 4000, 5000}
pitches post-index for the UCL surgery outcome and at t∗ ∈ {500, 1000, 1500, 2000} pitches
post-index for the throwing arm IL placement outcome. To account for the variable-ratio
matched design, control observations are weighted by 1/kj , where kj is the number of controls
in matched set j, ensuring each matched set contributes equally to the estimated survival
curves regardless of the number of matched controls.
    To obtain standard errors and confidence intervals for ∆          ˆ SPCE (t∗ ), we use a block boot-
strap, resampling pitchers (both treated and control) with replacement. If a control pitcher
appears in multiple matched sets, all of his appearances (and associated weights) are re-
sampled together as a single unit, following Glazer & Pimentel (2023). For each bootstrap
replicate, we recompute the weighted Kaplan-Meier estimates Ŝ1 (t∗ ) and Ŝ0 (t∗ ) and the re-
sulting ∆ˆ SPCE (t∗ ); standard errors are taken as the empirical standard deviation of ∆      ˆ SPCE (t∗ )
across B = 1000 replicates.
    To assess residual confounding by general injury risk, we conducted a negative control
analysis using first lower-body (knee/ankle) IL placement as the outcome, with the same
matched sample, estimator, and bootstrap procedure (see Appendix D).

5.4     Assumptions
S1 (t∗ ) can be estimated directly from the treated pitchers retained after matching. Estimat-
ing S0 (t∗ ) from the matched control pitchers requires the following assumptions, which are
summarized in the causal diagram in Figure 3. Because our treatment indicator is based
on detected changepoints, we distinguish detected from true treatment status: Ẑi denotes
detected status (so Zi = Ẑi in the analysis), and Zi∗ = 1 if pitcher-start i is the start of the
pitcher’s first true sustained velocity increase, while Zi∗ = 0 if the pitcher never experiences
one. The first six assumptions follow the identification assumptions for GroupMatch (Glazer
& Pimentel 2023) and standard survival analysis; the last two are specific to our setting, in
which treatment is detected from the data rather than directly observed.

Consistency. The observed outcome equals the potential outcome under the treatment
actually received: Ti = Ti (Zi∗ ).

Unconfoundedness. Let ri denote the calendar time of unit i’s index start. Conditional
on the matching covariates and calendar time, true treatment status is independent of the
potential outcome under control:

                                        Ti (0) ⊥ Zi∗ | Xi , ri .

Because our estimand is an effect on the treated, we require this only for Ti (0). Since Zi∗ = 0
requires that the pitcher never experience a velocity increase, this assumption also rules out
injury affecting whether a pitcher later experiences one (blue arrow in Figure 3). This is

                                                   10
                                               Later              Detected
                                              velocity             status




                                Increase at                               Later
             Covariates                                  Injury
                                index start                              increase



                      Unmeasured
                      confounders

Figure 3: Causal diagram for a pitcher-start. Dashed boxes are unobserved, and the double-
bordered box is the variable the analysis conditions on. “Increase at index start” and “Later
increase” denote true sustained velocity increases at and after the index start; a control
pitcher-start (Zi∗ = 0) requires neither, and for such starts the injury outcome is Ti (0). The
unconfoundedness assumption rules out the dashed arrows from unmeasured confounders and
the blue arrow, by which an injury, whether or not it ends a career, alters the opportunity to
later experience a velocity increase. The outcome-independent detection assumption rules
out the red arrow, by which an injury affects whether an increase is detected.

the analog of the L-ignorability assumption in Glazer & Pimentel (2023), which requires
that eventual treatment status be unrelated to potential outcomes given covariates. This
assumption requires that after matching on mechanical profile, workload, age, calendar year,
and injury history, the remaining difference in elbow injury rates between treated and control
pitchers is attributable to the fastball velocity changepoint and not to other pre-existing
differences between the two groups. The primary concern is unmeasured confounding by
factors such as training workload or pitching biomechanics that may simultaneously drive
velocity increases and affect elbow stress. While such confounders cannot be fully ruled
out, our matching design controls for the mechanical and workload covariates most plausibly
associated with both velocity changes and injury risk.

Timepoint agnosticism. Matching across calendar time requires that, for pitcher-starts
with the same covariates, the distribution of the potential time to outcome under control
does not depend on calendar time: for all r, r′ and for all t ≤ tmax ,

              P Ti (0) > t | Xi = x, ri = r = P Ti (0) > t | Xi = x, ri = r′ .
                (︁                         )︁     (︁                        )︁


We state this condition on the full survival function rather than on mean survival time,
because the SPCE contrasts survival probabilities and equal means do not imply equal
survival curves.
    This assumption could be violated by long-term trends in pitcher workload management,
training practices, or medical care that affect injury risk independently of the matched
covariates. We partially address this concern by matching on calendar year and appearance


                                                11
number within the year, and by enforcing exact matching on an indicator for the 2020
pandemic-shortened season.
    Because only certain covariates are matched exactly, we additionally rely on potential
survival under control varying smoothly enough in the remaining covariates that within-
caliper discrepancies induce negligible bias.

Overlap. Every treated pitcher-start has a positive probability of being assigned to the
control condition. Formally, for all x in the support of the covariate distribution among
treated pitcher-starts,
                                 P (Zi = 1 | Xi = x) < 1.
In practice, overlap is enforced through the matching procedure: treated units for which no
eligible control exists within the specified covariate calipers are excluded from the analysis,
which is why the estimand is defined over the retained treated pitcher-starts Tm (Section 5.2).

Independent censoring. We assume that censoring is independent of the potential sur-
vival times, conditional on treatment status and the matched covariates:

                                      Ci ⊥ Ti (z) | Zi , Xi

where Ci denotes the censoring time for unit i. This assumption requires that the reasons
a pitcher is censored—retirement or end of follow-up on October 1, 2024—are unrelated to
their underlying elbow injury risk after conditioning on the matched covariates.

Stable unit treatment value assumption (SUTVA). SUTVA assumes that (i) there
is no interference between units, i.e., a pitcher’s injury outcome is unaffected by the velocity
trajectories of other pitchers, and (ii) the treatment is well-defined, meaning there is a
single version of the velocity increase. The no-interference assumption is plausible given
that a pitcher’s elbow injury outcome is determined by his own biomechanical load and
is not meaningfully affected by the velocity trajectories of other pitchers. To strengthen
the single-version assumption, we restrict treatment to sustained four-seam fastball velocity
increases of at least 1 mph, excluding changepoints for other pitch types and smaller velocity
fluctuations.

Outcome-independent detection. Because changepoints are detected using a pitcher’s
full velocity series, detected treatment status Ẑi depends on pitches thrown after the index
date. We assume that, conditional on the matching covariates and true treatment status,
detected treatment status is independent of the potential outcomes:

                                   Ẑi ⊥ Ti (0), Ti (1) | Xi , Zi∗ .
                                        (︁             )︁

This assumption plays a role similar to covariate L-exogeneity in Glazer & Pimentel (2023),
which requires that future covariates used in matching do not encode information about the
outcome; here, the future velocity data used to define treatment must not encode information
about injury. It requires that injuries occurring after the index date do not affect whether
a true velocity increase is detected. Under this assumption, errors in changepoint detection

                                               12
(e.g., missed increases due to limited power or false detections) are unrelated to injury risk
and would bias our estimates toward the null. We discuss ways this assumption could be
violated in Section 7.

Correct index date specification. We assume that the changepoint identified by the
detection algorithm corresponds to the true onset of the sustained velocity increase, and that
the matched game date accurately reflects the analogous reference point for control pitchers.
In practice, the detected changepoint may not precisely coincide with the true onset of the
velocity shift (see Appendix B for localization error simulations), and changepoint detection
is restricted to regular season starts, meaning pitchers whose velocity increase began during
the postseason would not have a changepoint detected until the following season. Both
sources of error would tend to bias our estimates toward the null; we discuss this point
further in Section 7.


6     Results
The changepoint detection algorithm was run on any pitcher who had at least 80 four-
seam fastballs (N = 623) and at least one season pitching as a starter (which we define as an
average of at least 75 pitches/game for that season). We detected 363 changepoints across 252
pitchers. The initial changepoints of these 252 pitchers composed our candidate treatment
data. We then filtered out all starts (for both treated pitchers and candidate control starts)
where the pitcher’s average number of pitches thrown across their three previous starts was
less than 50. This step filtered out starts where the pitcher was likely not currently pitching
as a starter. We also filtered out start dates in 2017, as we would not have complete covariate
information for those starts. These filtering steps left us with 133 candidate treated starts
and 14,663 candidate control starts.

6.1    Covariate balance
We matched treated to control starts using GroupMatch with instance replacement, applying
covariate calipers to ensure that all treated pitcher-starts included in the matched set had
at least one comparable control pitcher-start that it could be matched to. This procedure
resulted in 53 matched treated starts, paired with 151 control starts. The rest of the candi-
date treated starts (80) had no control within the caliper on all covariates and were dropped
rather than matched to a poor-fitting control.
    The match achieves good balance on the standardized mean difference (defined as treated
minus control) and variance ratio between treated units and matched controls (Stuart &
Rubin 2008, Stuart 2010). Balance is excellent across all pitch mechanics covariates. Age
exhibits the most imbalance: the standardized mean difference of −0.311 exceeds the ±0.25
threshold, though the variance ratio remains close to 1. In a sensitivity analysis with δ = 0.5
(Appendix C), age is well balanced (standardized mean difference −0.118), and the treatment
effect estimates lead to the same conclusions. Covariate balance is summarized in Table 3.




                                              13
                          Table 3: Covariate balance after matching
      Covariate                              Type       Std. Mean Diff.    Variance Ratio
      FF velocity (3-start)                Continuous       −0.030              1.015
      Average FF velocity, last 365 days   Continuous        0.031              1.002
      Fastball spin rate (3-start)         Continuous        0.018              0.946
      Slider spin rate (3-start)           Continuous       −0.086              0.942
      Curveball spin rate (3-start)        Continuous       −0.071              0.935
      FF vertical break (3-start)          Continuous       −0.082              1.311
      Total pitches thrown (3-start)       Continuous        0.027              1.074
      % fastballs thrown (3-start)         Continuous        0.161              1.038
      % sliders thrown (3-start)           Continuous        0.013              1.139
      % curveballs thrown (3-start)        Continuous       −0.065              1.215
      Total pitches, last 365 days         Continuous       −0.079              0.980
      UCL surgery, last 3 yrs                Binary         −0.019                —
      Prior UCL surgery                      Binary         0.000†                —
      Arm/elbow IL stint last season         Binary         0.000†                —
      Year is 2020                           Binary         0.000†                —
      Age                                  Continuous       −0.311              0.974
      Game year                            Continuous       −0.090              0.837
      Appearance number (in season)        Continuous       −0.008              1.067
   Note: Standardized mean differences (treated minus control) within ±0.25 and variance ratios
   within [0.5, 2] are considered balanced (Stuart & Rubin 2008, Stuart 2010). † Exact matched,
   so treated and control groups are balanced on this covariate by construction.


6.2     Treatment effect estimation
We estimate the treatment effect of a sustained velocity increase, as in Equation 2, on
both the UCL surgery and throwing arm IL placement outcomes. We report the treatment
effect estimates with 90% confidence intervals computed via block bootstrap, as well as the
underlying survival functions, as in Equation 1.

UCL surgery outcome. We find no evidence of an effect of a sustained fastball velocity
increase on UCL surgery rate. Figure 4 plots the cumulative incidence curves for treated
and matched control pitchers. While cumulative incidence is initially elevated for treated
pitchers (through 3000 pitches), the curves are nearly identical at later timepoints. The
SPCE estimates are negative through 3000 pitches but not statistically significant, and the
confidence intervals are wide. Figure 5 plots the SPCE with 90% confidence interval for each
timepoint t∗ ∈ {1000, 2000, 3000, 4000, 5000}.
    As discussed in Section 7, this null result should be interpreted cautiously given the
limited sample size and follow-up available; if an effect exists, it may only emerge over
longer horizons than those observable in our data.




                                              14
Figure 4: Kaplan-Meier cumulative incidence curves for time to UCL surgery among treated
pitchers (those with a sustained fastball velocity increase; red) and their matched controls
(blue).




Figure 5: Estimated survival probability causal effect (SPCE) on UCL surgery outcome for
t∗ ∈ {1000, 2000, 3000, 4000, 5000}, with 90% confidence intervals.

Throwing Arm IL placement outcome. We find no evidence of an effect of a sustained
fastball velocity increase on throwing arm IL placement. Figure 6 plots the cumulative
incidence curves for treated and matched control pitchers, and Figure 7 plots the estimated


                                            15
Figure 6: Kaplan-Meier cumulative incidence curves for time to throwing arm IL placement
among treated pitchers (those with a sustained fastball velocity increase; red) and their
matched controls (blue).

SPCE with 90% confidence intervals. The survival curves are nearly identical and the SPCE
is small at every timepoint with confidence intervals containing zero.


7    Discussion
This paper develops a causal framework for evaluating the effect of a sustained fastball ve-
locity increase on subsequent elbow injury risk in MLB pitchers. To our knowledge, this is
the first study to apply formal causal inference methods to estimate the effect of a velocity
changepoint on UCL injury risk, as opposed to comparing pitchers who throw at differ-
ent velocity levels. The prior literature on velocity and elbow injury has largely relied on
case-control designs that compare pitch characteristics, including fastball velocity, between
pitchers who underwent UCL surgery and those who did not (Prodromo et al. 2016, Keller
et al. 2016, Chalmers et al. 2016, Whiteside et al. 2016, DeFroda et al. 2016, Portney et al.
2019, Cohen et al. 2022, Mastroianni et al. 2025). Our analysis asks a fundamentally different
question: does a within-pitcher increase in velocity causally elevate subsequent injury risk?
If velocity increases have little causal effect, the association observed in prior work could
reflect selection bias (pitchers who throw harder may differ systematically from those who
throw softer in ways that independently affect injury risk) rather than a direct biomechani-
cal effect of velocity itself. As an illustrative example, consider Gerrit Cole; Cole’s detected
velocity increase in 2018 preceded his UCL surgery by seven years, illustrating that velocity
increases do not necessarily result in near-term injury.
    We find no statistically significant evidence of an effect on UCL surgery rate nor throwing
arm IL placement rate among pitchers who experienced a sustained velocity increase. How-

                                              16
Figure 7: Estimated survival probability causal effect (SPCE) on throwing arm IL placement
outcome for t∗ ∈ {500, 1000, 1500, 2000}, with 90% confidence intervals.

ever, we caution against strong conclusions given the substantial data limitations described
below.
    Our study is likely underpowered to detect the effect sizes suggested by our point esti-
mates. Low power in this setting is difficult to remedy: the pool of pitchers with a detected
velocity changepoint is inherently constrained by the size of the MLB pitcher population,
the relatively low base rate of UCL surgery, and the span of Statcast data available, which
extends back only to 2017. As more seasons of data accumulate, the same framework applied
to a longer observation window will allow for greater power to detect delayed effects that
may require several seasons to manifest. Our null UCL surgery result should therefore be
interpreted not as evidence of no effect, but as evidence that any effect is not large enough
or immediate enough to detect given the data currently available.
    Our workload covariates were constructed using MLB pitch data only, meaning that the
total pitch count over the last 365 days will undercount true workload for pitchers recently
called up from the minor leagues. While this limits our ability to fully characterize workload
history for such pitchers, it does mean that our matching procedure effectively compares
pitchers on the basis of their Major League workload specifically. We additionally exclude
pitchers for whom no eligible caliper match exists on this covariate, which in practice removes
recently called-up pitchers without comparable controls. This exclusion is arguably a feature
of the design: velocity increases in recently called-up pitchers may partly reflect natural
strength development rather than a meaningful departure from an established trajectory,
and retaining such cases without suitable comparators could introduce bias.
    Some pitchers in our sample transition between starting and relief roles during the follow-
up period. Our primary analysis does not censor at the first transition to a relief role, as
doing so would substantially reduce our already limited sample size; pitchers who make a


                                              17
small number of relief appearances before returning to a starting role, such as Nick Pivetta,
would be unnecessarily censored. Measuring follow-up in pitches thrown rather than calendar
time partially mitigates this concern, as pitchers who transition to relief roles accumulate
pitches more slowly and therefore contribute less follow-up to the analysis naturally. We
acknowledge that censoring at role transition represents a natural alternative that we leave
for future work.
    While detected changepoint locations are treated as the exact date of entry into treat-
ment, the estimated locations are subject to two sources of error. First, the detected change-
point start may not precisely coincide with the true onset of the velocity shift, introducing
some uncertainty in the index date. In simulations with a single known changepoint, the
detection procedure locates the changepoint to within a few pitches among detected series,
which is small relative to the length of a start (see Appendix B). Second, changepoint detec-
tion is restricted to regular season starts; pitchers whose velocity increase truly began during
the postseason would not have a changepoint detected until the following season. In both
cases, the index date may be assigned later than the true treatment onset, meaning that the
pre-treatment covariate window used for matching may already reflect some post-treatment
pitching. This covariate contamination would tend to make treated and control pitchers
appear more similar than they truly are at the moment of treatment, biasing our estimates
toward the null. Our causal estimates should therefore be interpreted as conservative.
    Another potential limitation is that treatment and control status are defined using post-
index velocity data, so injuries after the index date may affect classification (see Figure 3).
An injury shortly after a true changepoint could truncate the series before the increase is
confirmed, though we expect this to affect few pitchers, if any, since confirmation requires
only a short post-changepoint window (see Appendix B). Separately, because control pitch-
ers cannot experience a velocity increase at any point in their career, eventual treatment
status may itself depend on injury: injuries can shorten careers, leaving fewer opportuni-
ties for an increase, or be followed by post-recovery velocity gains. This concern is not
specific to our setting. The corresponding assumption, that eventual treatment status is
unrelated to potential outcomes given covariates, is standard in rolling enrollment designs
with never-treated controls (Pimentel et al. 2020, Glazer & Pimentel 2023). The negative
control analysis (Appendix D) shows no consistent difference in general injury risk, though
with limited power. Future work could avoid these issues by defining control status using
only information available at the index date, for example, by allowing a pitcher’s starts to
serve as controls until his first detected changepoint, or by using online changepoint detec-
tion, which classifies each start using only prior pitches. These approaches involve tradeoffs,
as online detection identifies increases later and may have less power to detect them, and
censoring controls at a later changepoint would shorten their follow-up.
    While our analysis has limitations, it represents a first step toward a general methodology
for causal inference when neither treatment status nor treatment onset is directly observed
but both must be inferred from a noisy longitudinal process. Our framework combines
changepoint detection to define treatment, matching under rolling enrollment to construct
comparisons, and a survival estimand with a causal interpretation, and it makes explicit the
assumptions this setting requires. In particular, because the treated and control groups are
constructed by a detection procedure that may itself be influenced by subsequent outcomes,
identification requires assumptions beyond those of conventional rolling enrollment designs.

                                              18
These challenges arise well beyond baseball, in any setting where treatment onset must be
inferred from the data, and developing methods that relax these assumptions is an important
direction for future work.
    Future work could apply this framework to examine other factors that the literature has
previously identified as associated with UCL injuries. For example, particular pitch usage
and workload characteristics have also been identified as potentially associated with UCL
injuries (Mastroianni et al. 2025, Whiteside et al. 2016).


Acknowledgments
We thank Sam Pimentel for insightful feedback and helpful discussions on the methodology.


Appendix A: Typical aging patterns in fastball velocity
We investigated the typical trajectory of fastball velocity as pitchers age to better understand
what constitutes a meaningful increase in fastball velocity. To visualize general aging trends,
we compute season-over-season changes in four-seam fastball (FF) velocity and regress these
changes on pitcher age using linear regression. The resulting aging curve is shown in Figure 8.




Figure 8: Estimated aging curves for four-seam fastball (FF) velocity. Curves show the ex-
pected season-over-season change in velocity (in mph) as a function of pitcher age, estimated
via linear regression.


                                              19
    FF velocity shows slight improvement (peaking at a cumulative increase of approximately
0.29 mph) early in a pitcher’s career (ages 20-24), followed by a steady decline beginning
in the mid-20s and continuing throughout the remainder of a pitcher’s career. Because
these estimates are based on pitchers who remain active from one season to the next, they
likely represent an upper bound on the true population-level rate of decline; pitchers who
lose velocity more rapidly are less likely to remain in MLB. Actual declines are therefore
plausibly even steeper than those observed in Figure 8.
    Based on these aging curves, an increase in FF velocity, especially larger than 0.5 mph,
would represent a departure from a pitcher’s expected trajectory. This motivates our use of
changepoint detection to identify sustained, statistically significant velocity increases, which
we then treat as the “treatment” in our causal analysis of elbow injury risk.


Appendix B: Changepoint Localization Simulation
To examine how precisely the changepoint detection procedure locates a change, we simulate
velocity series with a single known change and apply the same procedure used in the main
analysis.

Design. We simulate velocity series of length n ∈ {500, 1000, 2000} pitches, with the
changepoint at the midpoint τ = n/2. Before the changepoint, pitch velocities are drawn
from N (93, 1); after it, from N (93 + ∆, 1), where ∆ is the true jump size. All pitches are
independent. For each of 1000 replications, the true jump ∆ is drawn from Uniform(1.1, 2)
mph, so every true jump exceeds the minimum detectable jump δ = 1 mph. We apply
binary segmentation with split-sample inference (α = 0.05, minimum segment length 80
pitches). When more than one changepoint is returned, we record the one closest to the true
changepoint.

Results. Table 4 summarizes detection and localization. Detection probability decreases
as the series shortens, from 96.8% with 1000 pitches on each side of the changepoint to 83.1%
with 250. Among detected series, localization error is small and similar across lengths: the
mean absolute error is between 2.6 and 2.8 pitches, and the detected changepoint tends
to fall slightly before the true one (mean signed error between −0.8 and −1.1 pitches). A
typical pitcher-start contains about 30 fastballs on average, so errors of this size will usually
place the index date in the correct start or an adjacent one.

Table 4: Changepoint detection and localization by series length. True jump ∆ ∼
Uniform(1.1, 2) mph, δ = 1 mph, 1000 replications per row. Errors are among detected
series; negative values indicate the detected changepoint precedes the true one.
           Pitches per side Detection rate Mean abs. error Mean signed error
                      1000             0.968              2.71              −0.82
                        500            0.916              2.80              −0.90
                        250            0.831              2.56              −1.06



                                               20
Appendix C: Sensitivity Analysis
We consider the treatment effect for different values of the minimum detectable jump size δ.
The main analysis uses δ = 1 mph. Here we repeat the full pipeline (changepoint detection,
matching, and SPCE estimation) with δ = 0.5 mph, which Appendix A identifies as the
smallest increase that departs from a pitcher’s expected aging trajectory. All other design
choices, including covariates, calipers, exact-match variables, the variable matching ratio
(kmax = 10), and the block bootstrap, are unchanged.

Covariate balance. Table 5 summarizes balance after matching. Seventeen of the eigh-
teen covariates are within the ±0.25 threshold for the standardized mean difference. The
exception is FF vertical break (0.271), and all variance ratios are within [0.5, 2]. Age, which
exceeded the threshold in the main analysis, is balanced here (−0.118).

                     Table 5: Covariate balance after matching (δ = 0.5)
    Covariate                            Type          Std. Mean Diff. Variance Ratio
    FF velocity (3-start)                Continuous            −0.042           1.030
    Average FF velocity, last 365 days Continuous              −0.037           1.033
    Fastball spin rate (3-start)         Continuous            −0.086           0.929
    Slider spin rate (3-start)           Continuous            −0.150           0.921
    Curveball spin rate (3-start)        Continuous            −0.054           0.958
    FF vertical break (3-start)          Continuous              0.271          1.154
    Total pitches thrown (3-start)       Continuous              0.149          0.935
    % fastballs thrown (3-start)         Continuous            −0.030           1.009
    % sliders thrown (3-start)           Continuous            −0.054           1.085
    % curveballs thrown (3-start)        Continuous            −0.074           1.077
    Total pitches, last 365 days         Continuous              0.032          1.079
    UCL surgery, last 3 yrs              Binary                  0.016             —
                                                                      †
    Prior UCL surgery                    Binary                 0.000              —
    Arm/elbow IL stint last season       Binary                 0.000†             —
    Year is 2020                         Binary                 0.000†             —
    Age                                  Continuous            −0.118           1.028
    Game year                            Continuous            −0.073           0.921
    Appearance number (in season)        Continuous              0.008          0.935
  Note: Standardized mean differences (treated minus control) within ±0.25 and variance ratios within
  [0.5, 2] are considered balanced (Stuart & Rubin 2008, Stuart 2010). † Exact matched, so treated and
                       control groups are balanced on this covariate by construction.



UCL surgery. Figure 9 shows the Kaplan-Meier curves and Figure 10 the estimated SPCE
with 90% confidence intervals. As with δ = 1, we do not find evidence of an effect on UCL
surgery: all 90% intervals contain zero, and they remain wide.

Throwing arm IL placement. Figures 11 and 12 show the corresponding results for IL
placement. We do not find evidence that velocity increases elevate the risk of arm/elbow IL

                                                  21
Figure 9: Kaplan-Meier cumulative incidence curves for time to UCL surgery among treated
pitchers (red) and matched controls (blue), δ = 0.5.

placement.


Appendix D: Negative Control Outcome Analysis
Our primary outcomes are time to UCL surgery and time to throwing arm injured-list (IL)
placement. A concern in any observational comparison of treated pitchers (those with a
detected increase in fastball velocity, defined here by a changepoint of δ = 1 mph) and
matched control pitchers is that the groups may differ in general injury risk for reasons not
captured by the matching covariates, such as underlying health or team medical practices.
These differences could produce spurious effects or mask true ones. To assess this, we
repeated the analysis with a negative control outcome: an injury type that shares these
general determinants of injury risk but that a change in fastball velocity should not plausibly
cause.
    The negative control event was the first IL placement for a lower-leg, knee, ankle, or foot
injury (IL body-part categories “Lower Leg/Knee” and “Ankle/Foot/Toes”) after the index
date. These injuries in pitchers are largely acute or incidental and are not on the throwing-
arm kinetic chain. All other elements were identical to the primary analysis: the same
matched sample (53 treated pitchers and 151 matched control rows, with control weights of
1/nc within each matched set), index dates, censoring at the last observed game or study
end (October 1, 2024), time scale (pitches thrown after the index game), and estimator.
We estimated the survival probability causal effect, ∆  ˆ SPCE (t∗ ) = Ŝ1 (t∗ ) − Ŝ0 (t∗ ), at t∗ ∈
{500, 1000, 1500, 2000} pitches, with 90% percentile confidence intervals from a pitcher-level
block bootstrap (1000 replicates).
    There were 8 negative control events among treated units and 19 among control rows.

                                                 22
Figure 10: Estimated SPCE on UCL surgery for t∗ ∈ {1000, 2000, 3000, 4000, 5000}, with
90% confidence intervals, δ = 0.5.

Cumulative incidence remained below 0.12 in both arms through 2000 pitches, and follow-up
was similar across arms (see Figure 13).
    Estimated effects were small and inconsistent in direction (see Figure 14): ∆    ˆ SPCE was
approximately 0.02, 0.00, 0.03, and -0.03 at 500, 1000, 1500, and 2000 pitches, respectively.
The 90% intervals covered zero at all time points except 500 pitches. At 500 pitches the
interval narrowly excluded zero. No treated unit had a negative control event before about
970 pitches, so the treated survival estimate was 1 in nearly all bootstrap replicates and this
interval reflects variability in only the control arm; we do not interpret it as evidence of a
difference.
    The negative control analysis found no evidence that treated and matched control pitchers
differ systematically in general injury risk, which supports the validity of the matched design
for the primary outcomes.


References
Blum, R. (2024), ‘MLB study: Velocity, max efforts likely causing pitching injuries; rule
  changes should be considered’, Associated Press.
  URL:                             https://apnews.com/article/mlb-pitcher-injuries-report-
  a5606c566920da8f4ebae2ad5a6146ab

Chalmers, P. N., Erickson, B. J., Ball, B., Romeo, A. A. & Verma, N. N. (2016), ‘Fastball
 Pitch Velocity Helps Predict Ulnar Collateral Ligament Reconstruction in Major League
 Baseball Pitchers’, The American Journal of Sports Medicine 44(8), 2130–2135.



                                              23
Figure 11: Kaplan-Meier cumulative incidence curves for time to throwing arm IL placement
among treated pitchers (red) and matched controls (blue), δ = 0.5.

Cohen, S. A., Portney, D. A., Cohen, L. E., Bolia, I. K., Weber, A. E. & Saltzman, M. D.
  (2022), ‘Using pitch-tracking data to identify risk factors for medial ulnar collateral lig-
  ament reconstruction in major league baseball pitchers’, Orthopaedic journal of sports
  medicine 10(3), 23259671211065756.

DeFroda, S. F., Kriz, P. K., Hall, A. M., Zurakowski, D. & Fadale, P. D. (2016), ‘Risk
  Stratification for Ulnar Collateral Ligament Injury in Major League Baseball Players: A
  Retrospective Study From 2007 to 2014’, Orthopaedic Journal of Sports Medicine 4(2).

Gellar, J., Hansen, B. B., Fredrickson, M., Glazer, A., Forrow, L. & Pimentel, S. (2026),
 GroupMatch: Optimal Matching under Rolling Enrollment. R package version 0.1.0, com-
 mit 3ec7ffd08146317e2827d40377d187eae4e576c7.
 URL: https://github.com/jgellar/GroupMatch

Gibbs, C. P., Elmore, R. & Fosdick, B. K. (2022), ‘The causal effect of a timeout at stopping
  an opposing run in the nba’, The Annals of Applied Statistics 16(3), 1359–1379.

Glazer, A. (2025), ‘Tractable algorithms for changepoint detection in player performance
  metrics’, arXiv preprint arXiv:2510.25961 .

Glazer, A. K. (2026), ‘Nuthin’but ag league: Estimating league translation factors’, Journal
  of Sports Analytics 12, 22150218261428808.

Glazer, A. K. & Pimentel, S. D. (2023), ‘Robust inference for matching under rolling enroll-
  ment’, Journal of Causal Inference 11(1), 20220055.

Hernán, M. A. (2010), ‘The hazards of hazard ratios’, Epidemiology 21(1), 13–15.

                                             24
Figure 12: Estimated SPCE on throwing arm IL placement for t∗ ∈ {500, 1000, 1500, 2000},
with 90% confidence intervals, δ = 0.5.

Kaplan, E. L. & Meier, P. (1958), ‘Nonparametric estimation from incomplete observations’,
 Journal of the American statistical association 53(282), 457–481.

Keller, R. A., Marshall, N. E., Guest, J.-M., Okoroha, K. R., Jung, E. K. & Moutzouros, V.
  (2016), ‘Major league baseball pitch velocity and pitch type associated with risk of ulnar
  collateral ligament injury’, Journal of Shoulder and Elbow Surgery 25(4), 671–675.

Mao, H., Li, L., Yang, W. & Shen, Y. (2018), ‘On the propensity score weighting analy-
 sis with survival outcome: Estimands, estimation, and inference’, Statistics in medicine
 37(26), 3745–3763.

Martinussen, T., Vansteelandt, S. & Andersen, P. K. (2020), ‘Subtleties in the interpretation
 of hazard contrasts’, Lifetime Data Analysis 26(4), 833–855.

Mastroianni, M. A., Kunes, J. A., El-Najjar, D. B., Obana, K. K., Desai, S. S., Morrissette,
 C. R., Alexander, F. J., Rondon, A. J., Trofa, D. P., Popkin, C. A., Levine, W. N. &
 Ahmad, C. S. (2025), ‘Advanced Analytic and Pitch-Tracking Metrics Associated with
 UCL Surgery in Major League Baseball Pitchers: A Case-Control Study’, Orthopaedic
 Journal of Sports Medicine 13(2).

Nakahara, H., Takeda, K. & Fujii, K. (2023), ‘Pitching strategy evaluation via stratified
  analysis using propensity score’, Journal of Quantitative Analysis in Sports 19(2), 91–
  102.

Ortega, R., Levine, R. A. & Osborne, J. A. (2026), ‘Double steals in major league baseball’,
  Journal of Sports Analytics 12, 22150218251414487.


                                             25
Figure 13: Cumulative incidence of lower-body (knee/ankle) injured-list placement by pitches
thrown after the index game, for treated pitchers (red) and matched control pitchers (blue).
Control units are weighted by the inverse of the number of controls in their matched set.
Tick marks denote censored observations.




Figure 14: Negative control survival probability causal effect for lower-body IL placement
at t∗ ∈ {500, 1000, 1500, 2000} pitches after the index game. Points are estimates and bars
are 90% percentile intervals from a pitcher-level block bootstrap (1000 replicates).


                                            26
Pimentel, S. D., Forrow, L. V., Gellar, J. & Li, J. (2020), ‘Optimal matching approaches in
  health policy evaluations under rolling enrolment’, Journal of the Royal Statistical Society
  Series A: Statistics in Society 183(4), 1411–1435.

Portney, D. A., Buchler, L. T., Lazaroff, J. M., Gryzlo, S. M. & Saltzman, M. D.
  (2019), ‘Influence of pitching release location on ulnar collateral ligament reconstruc-
  tion risk among major league baseball pitchers’, Orthopaedic journal of sports medicine
  7(2), 2325967119826540.

Prodromo, J., Patel, N., Kumar, N., Denehy, K., Tabb, L. P. & Tom, J. (2016), ‘Pitch
  Characteristics Before Ulnar Collateral Ligament Reconstruction in Major League Pitchers
  Compared with Age-Matched Controls’, Orthopaedic Journal of Sports Medicine 4(6).

Roegele, J. (2026), ‘Tommy John Surgery List’, Google Sheets. Maintained by @MLBPlay-
  erAnalys.
  URL:             https://docs.google.com/spreadsheets/d/1gQujXQQGOVNaiuwSN680Hq-
  FDVsCwvN-3AazykOBON0

Sasan, P. & Swartzentruber, D. (2026), ‘The causal effect of the two-for-one strategy in the
  national basketball association’, Journal of Quantitative Analysis in Sports 22(2), 211–
  226.

Sawchik, T. (2019), ‘How Gerrit Cole Went From So-So To Unhittable’.
  URL: https://fivethirtyeight.com/features/how-gerrit-cole-went-from-so-so-to-unhittable/

Stuart, E. A. (2010), ‘Matching methods for causal inference: A review and a look forward’,
  Statistical science: a review journal of the Institute of Mathematical Statistics 25(1), 1.

Stuart, E. A. & Rubin, D. B. (2008), ‘Best practices in quasi-experimental designs’, Best
  practices in quantitative methods pp. 155–176.

Vock, D. M. & Vock, L. F. B. (2018), ‘Estimating the effect of plate discipline using a
  causal inference framework: An application of the g-computation algorithm’, Journal of
  Quantitative Analysis in Sports 14(2), 37–56.

Weimer, L., Steinert-Threlkeld, Z. C. & Coltin, K. (2023), ‘A causal approach for detecting
 team-level momentum in nba games’, Journal of Sports Analytics 9(2), 117–132.

Whiteside, D., Martini, D. N., Lepley, A. S., Zernicke, R. F. & Goulet, G. C. (2016), ‘Pre-
 dictors of Ulnar Collateral Ligament Reconstruction in Major League Baseball Pitchers’,
 The American Journal of Sports Medicine 44(9), 2202–2209.

Yam, D. R. & Lopez, M. J. (2019), ‘What was lost? a causal estimate of fourth down
  behavior in the national football league’, Journal of Sports Analytics 5(3), 153–167.




                                             27
