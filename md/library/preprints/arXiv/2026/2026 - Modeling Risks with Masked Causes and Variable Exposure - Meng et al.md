<!-- source: library/preprints/arXiv/2026/2026 - Modeling Risks with Masked Causes and Variable Exposure - Meng et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.18889 -->
<!-- authors: Wenjing Meng, Jeffrey E. Max, Florin Vaida -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Modeling Risks with Masked Causes and Variable Exposure

                                            Modeling Risks with Masked Causes and Variable Exposure
                                                       By WENJING MENG1 , JEFFREY E. MAX2 AND FLORIN VAIDA1,∗
                                                                    1 Division of Biostatistics and Bioinformatics,

                                                     Herbert Wertheim School of Public Health and Human Longevity Science,
                                             University of California San Diego, 9500 Gilman Drive, La Jolla, California 92093, U.S.A.
                                                           2 Department of Psychiatry, University of California San Diego,
arXiv:2611.18889v1 [stat.ME] 13 Nov 2026




                                                                9500 Gilman Drive, La Jolla, California 92093, U.S.A.
                                                      w2meng@ucsd.edu jmax@health.ucsd.edu fvaida@health.ucsd.edu
                                                                                ∗ Corresponding author.


                                                                                          Summary
                                              Cohort studies and surveys often record how much time each subject spent under each of two
                                           or several treatment conditions and whether an event occurred, but not the condition under which
                                           it occurred. We develop two models for such data, for binary and count outcomes. Both start with
                                           events under each treatment condition as independent Poisson counts, and estimate rate ratios
                                           between treatment and control conditions. In the binary model, only an indicator of any event
                                           is observed, and the event probability under each condition follows a complementary log–log
                                           model with a log-exposure offset; development is done for general link functions, including log
                                           and logit. The interpretation of the treatment effect changes accordingly. In the count model, the
                                           number of events combined over all treatment conditions is observed; overdispersion is handled
                                           by Pearson scaling. Parameters are estimated either by the expectation–maximization algorithm
                                           or by direct maximization of the observed-data likelihood with Fisher scoring; standard errors are
                                           available via observed or expected information. When total exposure is common to all subjects,
                                           a relative slope summarizes the treatment effect and, unlike the rate ratio, does not depend on
                                           the assumed total exposure. In simulations, interval coverage was near nominal when enough
                                           events occurred during each treatment condition. The models are implemented in the R package
                                           maskcave.
                                              The motivation and immediate application was the Adolescent Brain Cognitive Development
                                           study of 10,948 children. Assuming 16 waking hours per day, the adjusted sport-to-non-sport rate
                                           ratio for mild traumatic brain injury was 8.78 (95% confidence interval 4.47–17.27). We applied
                                           the count model to concussions during sports reported for 6,379 children at the Year 5 visit: the
                                           concussion rate per hour of football was 2.46 (1.37–4.43) times that of the other reported sports,
                                           effects that are statistically significant and clinically relevant.

                                           Some key words: Complementary log–log link; EM algorithm; Masked cause; Missing data; Variable exposure.



                                                                                     1. Introduction
                                              In certain studies, individuals are exposed to different treatment conditions for varying amounts
                                           of exposure times. The event of interest is the immediate consequence of exposure to a treatment
                                           condition, but the study does not record which of the two or several treatments caused the event.
                                           Inference, however, is possible in large studies, by ascertaining differences in treatment exposures
                                           between individuals, and the associated variation in the risk of events. We develop a statistical

2                                W. Meng, J. E. Max and F. Vaida
setup that uses reported individual-level exposures to each treatment condition to estimate the
risk of event during each treatment condition, when the cause of the observed event is masked.
The actual cause is treated statistically, explicitly or implicitly, as missing data.
   This work is motivated by the Adolescent Brain Cognitive Development (ABCD) study, an
ongoing longitudinal cohort study in which 11,878 children aged 9–10 years were enrolled at 21
research sites in the U.S. beginning in 2016 (Barch et al., 2018). The study aims to characterize
brain, cognitive, behavioral and health development from late childhood through early adulthood,
using biopsychosocial data collected at baseline and at regular follow-up visits. Parents report
their children’s participation in a range of sports and physical activities (hereafter, sports), together
with session frequency and duration. The records include an individual history of occurrence of
mild traumatic brain injury (mTBI), our outcome of interest, but not whether the injury occurred
during sport or another activity. Our aim is to evaluate the risk of mTBI associated with sports
participation (for individual sports or altogether), during the engagement in the activity.
   Youth sports participation has been studied for its physical activity and health benefits (Shull
et al., 2020; Bengtsson et al., 2025; Lee, Pope & Gao, 2018) and for its contribution to pediatric
injury (Adirim & Cheng, 2003). Because brain injuries in children can have behavioral and
psychiatric consequences, the association between sport exposure and mTBI is of clinical interest
(Li & Liu, 2013; Max et al., 2021, 2012). Our previous work examined the risk of mTBI
associated with sports participation in the ABCD study, and found higher risk among children
who participated in soccer or climbing, and lower odds among those who participated in yoga
(Meng et al., 2025a,b,c). Those analyses treated sports participation as binary exposure; here we
use the reported amount of time spent in each sport as a refined measure of exposure, and estimate
the instantaneous risk of mTBI associated with the sport. The analyses use cross-sectional ABCD
data from baseline. Starting with Year 5 visit, the records include counts of concussions occurring
during sports activities, without attributing the injury to individual sports. We use these data,
together with the exposure to each of several sports that the participant played, to develop a
similar model for count data, and compute relative rates of events for different sports.
   Poisson processes provide a starting point, since they account for exposure in a natural way,
and allow dependence on covariates as a generalized linear model (GLM, McCullagh & Nelder,
1989). When counts of one or more events are grouped together, as in our setup, this censored-
count Poisson GLM (Terza, 1985) is equivalent to a Bernoulli GLM with complementary log-log
link (Piegorsch, 1992). Prentice & Gloeckler (1978) arrived to this connection in a grouped-time
proportional hazards context. The underlying Poisson counts can be treated as unobserved or
missing data, with an EM algorithm facilitating maximum likelihood estimation (Dempster et al.,
1977; McLachlan et al., 2022). McMahan, Wang & Tebbs (2013) developed an EM algorithm
with unobserved Poisson counts in the context of regression for current-status survival data.
These methods relate a binary event history to the cumulative event intensity over the period
before assessment. In our case, the cumulative event intensity under each treatment condition
also depends on the exposure to that treatment. To interpret the estimates as rates under each
treatment, the reported exposures must be reasonably accurate. For the ABCD data, the time
spent in sports should measure how participants divided their time over the period covered by the
event history.
   A key feature of our setup is that the cause of the event is masked. Related problems of masked
causes of failure have been addressed in the survival data literature. Goetghebeur & Ryan (1995)
use conditional cause probabilities to weight failures with two competing causes, which are
masked for a subset of the data. Craiu & Duchesne (2004) consider a more general setup with
several possible masked causes of events, with information provided by second-stage autopsy
data. They, as well as Craiu & Reiser (2006) and Craiu & Lee (2005), treat the masked cause

                               Masked causes and variable exposure                                   3
as missing data, with estimators computed using an EM algorithm. In contrast to the competing
risks setup, where the failure has one cause, in the case of binary events or counts with multiple
treatment exposures, the events may occur independently within each treatment exposure. For
example, a child may have sustained one injury during sport and another outside sport, with the
record indicating only that at least one injury occurred.
   Group testing provides another point of comparison with our models. A pooled test, used to
make testing for rare events such as HIV infection more efficient, is positive when at least one
individual in the pool is positive (Petito & Jewell, 2016). Li et al. (2024) develop a model with
the status of individuals within the pool as missing data, and maximum likelihood estimation via
the EM algorithm.
   In our model, the unobserved indicators refer to events during each treatment condition within
an individual. We call it a variable exposure model, because it’s precisely the variation in exposure
between individuals and treatment conditions that provides information that allows us to tease
out the risk specific to each treatment condition. The treatment conditions are competing but not
mutually exclusive causes of the observed events. An underlying Poisson model provides a natural
justification and it leads to Bernoulli GLMs within each treatment condition, with complementary
log-log link. However, our development is for a general link function, and does not require such
an underlying process. The treatment effect is expressed as the treatment coefficient in the GLMs,
with the log-exposures as offsets in the models. The maximum likelihood estimator is computed
via the EM algorithm and via direct Fisher scoring (Lange, 2013), with asymptotic variances given
by inverse Fisher information and via Louis’ formula (Louis, 1982). An extension to multiple
treatment conditions is given. A similar model is developed when the observed outcome is a
number of counts of events, representing the individual-level total due to different, masked causes
(Section 3). Extensive simulations assess the validity of estimation, including bias, confidence-
interval coverage, comparison of computation speed of proposed algorithms, and their behavior
from poor starting values. As a case study we relate the occurrence of mTBI to playing sports,
using the ABCD study baseline data (binary outcome), and counts of traumatic brain injury
and their relation to playing different sports, using Year 5 ABCD study data (count outcome).
Supplementary materials include detailed proofs and derivation, and additional analyses.



                                                 2. Methods
                                          2.1. Statistical Model Setup
   For generic subject 𝑖, we are interested in the causal effect of a binary exposure 𝑍𝑖 on
a binary outcome 𝑌𝑖 . We adjust for relevant confounders, in the form of covariate vector
x𝑖 = (𝑥𝑖1 , . . . , 𝑥 𝑖𝑞 ) ⊤ ; x𝑖 may be a balancing score, such as a propensity score for treatment 𝑍𝑖
(Rosenbaum & Rubin, 1983; Imbens, 2000), or a generalized propensity score (Hirano & Imbens,
2004) or propensity function (Imai & van Dyk, 2004). Each subject is exposed to both treatment
and control conditions, for total known exposures ℎ1𝑖 and ℎ0𝑖 respectively, with ℎ𝑖 = ℎ0𝑖 + ℎ1𝑖 .
Exposure ℎ𝑖 may be a time, count, area, etc. (Diggle, 2013). Some subjects may have a single
exposure, ℎ0𝑖 = 0, or ℎ1𝑖 = 0.
   When event 𝑌𝑖 = 1 occurs, its cause is masked: it is unknown if an event happened during
treatment exposure, control exposure, or both. We are interested in relative and absolute event
rates associated with treatment and control, conditional on covariates, as defined below.
   To model 𝑌𝑖 as a function of exposures ℎ0𝑖 , ℎ1𝑖 , assume momentarily that the event is repeatable,
with unmeasured event counts 𝑊0𝑖 , 𝑊1𝑖 during the control and treatment exposures, assumed
independent. Let 𝑌0𝑖 = min(𝑊0𝑖 , 1), 𝑌1𝑖 = min(𝑊1𝑖 , 1) be the indicators of any events occurring

4                                 W. Meng, J. E. Max and F. Vaida
during each exposure. Then 𝑌𝑖 = min(𝑌0𝑖 + 𝑌1𝑖 , 1) = min(𝑊0𝑖 + 𝑊1𝑖 , 1), the indicator of at least
one event occurring during either exposure.
  The counts 𝑊0𝑖 , 𝑊1𝑖 can be modeled via a Poisson log-linear model
                            𝑊0𝑖 ∼ Poisson(𝜇0𝑖 ),           𝑊1𝑖 ∼ Poisson(𝜇1𝑖 ),
with means 𝜇0𝑖 = ℎ0𝑖 𝜆0𝑖 , 𝜇1𝑖 = ℎ1𝑖 𝜆1𝑖 , proportional to exposures ℎ0𝑖 , ℎ1𝑖 . The rates 𝜆 0𝑖 , 𝜆1𝑖 are
assumed to follow the log-linear model
                         log 𝜆0𝑖 = 𝛼0 + 𝜸 ⊤ x𝑖 ,        log 𝜆 1𝑖 = 𝛼0 + 𝛼1 + 𝜸 ⊤ x𝑖 ,
for appropriate parameters 𝜷 = (𝛼0 , 𝛼1 , 𝜸). (Our notation does not distinguish between row and
column vectors, unless necessary.) The model above assumes treatment effect homogeneity,
i.e., no treatment-by-covariate interaction (Imbens & Rubin, 2015); extensions to heterogeneous
treatment effects are possible. The parameter of primary interest is 𝛼1 : exp(𝛼1 ) = 𝜆1𝑖 /𝜆 0𝑖 is the
conditional rate ratio of events representing the effect of treatment on covariate-adjusted event
rate, per unit of exposure ℎ0𝑖 = ℎ1𝑖 = 1 (Greenland et al., 1999). If the covariates x are centered,
exp(𝛼0 ), exp(𝛼0 + 𝛼1 ) are interpretable, as event rates per unit of exposure, under control and
treatment conditions, for an individual with x = 0.
   Let 𝜋 𝑘𝑖 = 𝜋 𝑘𝑖 ( 𝜷) = 𝑃(𝑌𝑘𝑖 = 1) = 𝑃(𝑊 𝑘𝑖 ≥ 1), for 𝑘 = 0, 1. Then 1 − 𝜋1𝑖 = 𝑃(𝑊1𝑖 = 0) =
𝑒 − 𝜇1𝑖 , and log(− log(1 − 𝜋1𝑖 )) = log 𝜇1𝑖 . Similarly, log(− log(1 − 𝜋0𝑖 )) = log 𝜇0𝑖 . Put x0𝑖 =
(1, 0, x𝑖 ), x1𝑖 = (1, 1, x𝑖 ), and let 𝑔(𝜋) = log(− log(1 − 𝜋)) be the complementary log-log link.
Therefore,
                       𝑔(𝜋0𝑖 ) = log ℎ0𝑖 + 𝜷⊤ x0𝑖          𝑔(𝜋1𝑖 ) = log ℎ1𝑖 + 𝜷⊤ x1𝑖 .                  (1)
𝑌0𝑖 , 𝑌1𝑖 , which are censored versions of Poisson variables 𝑊0𝑖 , 𝑊1𝑖 (Terza, 1985), follow
Bernoulli GLMs with complementary log-log link 𝑔 (Piegorsch, 1992) and same linear pre-
dictors as 𝑊0𝑖 , 𝑊1𝑖 , namely 𝜂0𝑖 = log ℎ0𝑖 + 𝜷⊤ x0𝑖 , 𝜂1𝑖 = log ℎ1𝑖 + 𝜷⊤ x1𝑖 . These include offsets
log ℎ0𝑖 , log ℎ1𝑖 (McCullagh & Nelder, 1989; McMahan et al., 2013). For individuals 𝑖 = 1, . . . , 𝑁
we measure independent variables 𝑌𝑖 , with exposures ℎ1𝑖 , ℎ0𝑖 , and covariates x𝑖 . Individual
event counts 𝑊0𝑖 , 𝑊1𝑖 during 𝑍𝑖 = 0 and 𝑍𝑖 = 1 respectively, as well as 𝑌0𝑖 = min(𝑊0𝑖 , 1) and
𝑌1𝑖 = min(𝑊1𝑖 , 1) are missing data. The GLMs (1) require ℎ1𝑖 , ℎ0𝑖 > 0. The case ℎ1𝑖 = 0 implies
𝑍𝑖 = 0 throughout the entire exposure ℎ𝑖 ; then 𝑌𝑖 = 𝑌0𝑖 , and 𝑊1𝑖 = 𝑌1𝑖 = 0. A similar approach is
taken if ℎ0𝑖 = 0. In these cases, the cause of event is known.
   We develop two methods to derive the maximum likelihood estimator of 𝜷 = (𝛼0 , 𝛼1 , 𝜸)
and its asymptotic variance: the EM algorithm, and a direct Fisher scoring algorithm. While
complementary log-log link has best conceptual justification, the model can be developed for a
generic link function 𝑔 starting with 𝑌0𝑖 , 𝑌1𝑖 directly, without the use of Poisson counts 𝑊0𝑖 , 𝑊1𝑖 .
The choice of link functions is discussed in Section 2.4.

                  2.2. Maximum likelihood estimation via the EM algorithm
  Let the observed data vector be Y = (𝑌1 , . . . , 𝑌𝑁 ) ⊤ . For simplicity, the dependence of the
quantities below on exposures and on covariate matrix X with rows x1 , . . . , x 𝑁 is suppressed in
notation. The maximum likelihood estimator (MLE) maximizes the Bernoulli log-likelihood
                                         𝑁
                                        ∑︁
                           ℓ( 𝜷; Y) =         {𝑌𝑖 log 𝜋𝑖 + (1 − 𝑌𝑖 ) log(1 − 𝜋𝑖 )},                      (2)
                                        𝑖=1

where 𝜋𝑖 = 𝜋𝑖 ( 𝜷) = 𝑃(𝑌𝑖 = 1) = 1 − (1 − 𝜋0𝑖 ) (1 − 𝜋1𝑖 ), 𝑖 = 1, . . . , 𝑁. Given independent miss-
ing data vectors Y0 = (𝑌01 , . . . , 𝑌0𝑁 ) ⊤ , Y1 = (𝑌11 , . . . , 𝑌1𝑁 ) ⊤ , the complete-data log-likelihood

                                 Masked causes and variable exposure                                          5
is the sum of log-likelihoods for Y0 and Y1 , ℓ0 ( 𝜷; Y0 ) and ℓ1 ( 𝜷; Y1 ):
                      ℓ𝑐 ( 𝜷; Y0 , Y1 ) = ℓ0 ( 𝜷; Y0 ) + ℓ1 ( 𝜷; Y1 )
                                          ∑︁
                                        =      {𝑌𝑘𝑖 log 𝜋 𝑘𝑖 + (1 − 𝑌𝑘𝑖 ) log(1 − 𝜋 𝑘𝑖 )}.                  (3)
                                             𝑘,𝑖
         Í
The sum 𝑘,𝑖 is extended over 𝑘 = 0, 1 and 𝑖 = 1, . . . , 𝑁, with the convention 0 · log 0 corre-
sponding to cases ℎ 𝑘𝑖 = 0.
  The complete-data score and expected information are
                                             𝜕ℓ𝑐 ( 𝜷) ∑︁
                        𝑠 𝑐 ( 𝜷; Y0 , Y1 ) =         =        (𝑌𝑘𝑖 − 𝜋 𝑘𝑖 )𝑤 𝑘𝑖 x 𝑘𝑖         (4)
                                               𝜕𝜷        𝑘,𝑖
                                             ∑︁
                                  𝐼𝑐 ( 𝜷) =     𝑣(𝜋 𝑘𝑖 )𝑤 2𝑘𝑖 x 𝑘𝑖 x⊤𝑘𝑖 ,                    (5)
                                                    𝑘,𝑖
                                    𝐺′ ( 𝜂
where 𝑣(𝜋) = 𝜋(1 − 𝜋), 𝑤 𝑘𝑖 = 𝑣 ( 𝜋𝑘𝑖𝑘𝑖)) , and 𝐺 = 𝑔 −1 is the inverse link.
   Following Dempster et al. (1977), define the EM function 𝑄( 𝜷| 𝜷)            ˜ = E{ℓ𝑐 ( 𝜷) | Y, 𝜷}.
                                                                                                   ˜ The
EM algorithm determines the MLE 𝜷ˆ as the limit of the sequence 𝜷 , 𝜷 , . . ., where at step
                                                                                (1)  (2)

𝑡, 𝜷 (𝑡+1) is obtained as 𝜷 (𝑡+1) = arg max𝜷 𝑄( 𝜷| 𝜷 (𝑡 ) ). Let 𝜷˜ = 𝜷 (𝑡 ) . The E-step of the algorithm
involves the computation of 𝑄( 𝜷| 𝜷):˜
                               ˜ = E{ℓ𝑐 ( 𝜷; Y0 , Y1 ) | Y, 𝜷}
                         𝑄( 𝜷| 𝜷)                           ˜ = ℓ𝑐 ( 𝜷; Ỹ0 , Ỹ1 )                         (6)
                     ˜ Ỹ1 = E(Y1 |Y, 𝜷).
where Ỹ0 = E(Y0 |Y, 𝜷),              ˜ Specifically, for 𝑘 = 0, 1, Ỹ 𝑘 has elements
                                                                 ˜
                                                          𝜋 𝑘𝑖 ( 𝜷)
                                                   𝑌˜𝑘𝑖 =           𝑌𝑖 .
                                                                ˜
                                                          𝜋𝑖 ( 𝜷)
Indeed, for 𝑘 = 0, 1, if 𝑌𝑖 = 0, then 𝑌𝑘𝑖 = 0 and E(𝑌𝑘𝑖 |𝑌𝑖 , 𝜷)    ˜ = 0. If 𝑌𝑖 = 1, E(𝑌𝑘𝑖 |𝑌𝑖 , 𝜷)
                                                                                                  ˜ = 𝑃(𝑌𝑘𝑖 =
           ˜
1, 𝑌𝑖 = 1| 𝜷)/𝑃(𝑌 𝑖 =   1| ˜
                           𝜷) = 𝜋 𝑘𝑖 ( ˜
                                       𝜷)/𝜋 𝑖 ( ˜
                                                𝜷).
         ˜ has the form of a quasi-Bernoulli log-likelihood in 𝜷 for fractional responses 𝑌˜𝑘𝑖 with
   𝑄( 𝜷| 𝜷)
linear predictors 𝜂 𝑘𝑖 , link function 𝑔, and variance function 𝑣(𝜋) = 𝜋(1 − 𝜋)(Wedderburn, 1974;
Papke & Wooldridge, 1996). It can be maximized via the usual Fisher scoring algorithm, using
update steps 𝜷 → 𝜷 + 𝐼𝑄 ( 𝜷) −1 𝑠𝑄 ( 𝜷), where 𝑠𝑄 ( 𝜷), 𝐼𝑄 ( 𝜷) are the quasi-score and expected
quasi-information functions given by
                                𝜕𝑄( 𝜷| 𝜷)˜                           ∑︁
                    𝑠𝑄 ( 𝜷) =               = 𝑠 𝑐 ( 𝜷; Ỹ0 , Ỹ1 ) =     (𝑌˜𝑘𝑖 − 𝜋 𝑘𝑖 )𝑤 𝑘𝑖 x 𝑘𝑖
                                   𝜕𝜷                                𝑘,𝑖

and 𝐼𝑄 ( 𝜷) = 𝐼𝑐 ( 𝜷). Since the M-step involves iteration nested within the EM algorithm sequence,
it does not need to be run to convergence: one or several updates that increase Q are sufficient, if it
leads to overall speed gains. This is the EM gradient (EMG) algorithm of Lange (1995), a special
case of the generalized EM (Dempster et al., 1977), that preserves the speed of convergence of
the full M-step algorithm.
   Supplementary Section S1.2 gives the score, Hessian and expected information of the M-step
for the complementary log–log, log and logit links.
   At each step, the EM algorithm climbs up the log-likelihood function, and its convergence to
a stationary point is guaranteed (Wu, 1983; Vaida, 2005).
   Upon convergence to 𝜷,   ˆ the asymptotic variance of 𝜷ˆ is estimated by 𝐼 ( 𝜷)           ˆ −1 . This is com-
puted as follows: Let 𝑢 𝑘𝑖 = 𝑤 𝑘𝑖 𝜋 𝑘𝑖 /𝜋𝑖 , and x𝐵𝑖 = 𝑢 0𝑖 x0𝑖 + 𝑢 1𝑖 x1𝑖 , 𝑖 = 1, . . . , 𝑁. The observed data

6                                      W. Meng, J. E. Max and F. Vaida
expected information can be evaluated via
                                                                             𝑁
                                                                            ∑︁
                                                                                             ⊤
                           𝐼 ( 𝜷) = Var{E(𝑠 𝑐 ( 𝜷; Y0 , Y1 ) | Y)} =              𝑣(𝜋𝑖 )x𝐵𝑖 x𝐵𝑖 ,                        (7)
                                                                            𝑖=1
             ⊤ 𝐷 X , where X is the matrix with rows x , . . . , x
or 𝐼 ( 𝜷) = X𝐵    𝐵 𝐵             𝐵                             𝐵1          𝐵𝑁 , and 𝐷 𝐵 is diagonal, with
diagonal elements 𝑣(𝜋1 ), . . . , 𝑣(𝜋 𝑁 ).
   A line of research, based on ancillary arguments, proposes the use of inverse observed in-
                ˆ −1 , as a better alternative to 𝐼 ( 𝜷)
formation, 𝐽 ( 𝜷)                                     ˆ −1 for estimating Var( 𝜷) ˆ (Cox, 1958; Efron &
Hinkley, 1978; Efron, 1975; Lindsay & Li, 1997). The observed information can be computed
using Louis’ formula (Louis, 1982),
                ˆ = E 𝐽𝑐 ( 𝜷;ˆ Y0 , Y1 ) | Y, 𝜷ˆ − E[𝑠 𝑐 ( 𝜷;               ˆ Y0 , Y1 ) ⊤ |Y, 𝜷],
                                                           ˆ Y0 , Y1 )𝑠 𝑐 ( 𝜷;                ˆ
                                               
            𝐽 ( 𝜷)                                                                                     (8)
where 𝐽𝑐 ( 𝜷; Y0 , Y1 ) is the observed information of complete data (Y0 , Y1 ). Proof for (7) and
a formula for (8) appear in Supplementary Section S1.3. In Supplementary Table S4 we show
results of simulations comparing the performance of the two variance estimators, 𝐼 ( 𝜷)                           ˆ −1 and
    ˆ  −1
𝐽 ( 𝜷) .
    As an added benefit, the EM algorithm provides direct estimates of probabilities of event 𝑌𝑖 = 1
having occurred due to treatment or control exposures. Specifically, for 𝑌𝑖 = 1, the probabilities
that for subject 𝑖 an event occurred during treatment exposure, during control exposure, and
during both treatment and control exposure are 𝜋ˆ𝜋ˆ1𝑖𝑖 , 𝜋ˆ𝜋ˆ0𝑖𝑖 , and 𝜋ˆ 0𝑖 + 𝜋𝜋ˆˆ1𝑖𝑖 − 𝜋ˆ 𝑖 = 𝜋ˆ 0𝑖𝜋ˆ𝜋𝑖ˆ 1𝑖 , where 𝜋ˆ 0𝑖 =
      ˆ 𝜋ˆ 1𝑖 = 𝜋1𝑖 ( 𝜷),
𝜋0𝑖 ( 𝜷),             ˆ 𝜋ˆ 𝑖 = 𝜋𝑖 ( 𝜷).
                                    ˆ Summing these probabilities over subjects gives the expected
numbers of subjects with at least one event during each exposure, 𝑁ˆ 𝑘 = 𝑖=1
                                                                                           Í𝑁
                                                                                                 𝑌𝑖 𝜋ˆ 𝑘𝑖 /𝜋ˆ 𝑖 , 𝑘 = 0, 1.
                  2.3. Maximum likelihood estimation via direct optimization
   The MLE 𝜷ˆ can be computed by direct maximization of the likelihood. Since the log-likelihood
(2) is in standard Bernoulli form, modified forms of GLM formulas apply for the score and
information functions, and the MLE can be obtained via Fisher scoring. Standard derivations
show that the score and expected information are
                                                  𝑁
                                                 ∑︁
                                                                        ⊤
                                      𝑠( 𝜷) =          (𝑌𝑖 − 𝜋𝑖 )x𝐵𝑖 = X𝐵 (Y − 𝝅)                                        (9)
                                                 𝑖=1
                                                  𝑁
                                                 ∑︁
                                                                  ⊤     ⊤
                                      𝐼 ( 𝜷) =         𝑣(𝜋𝑖 )x𝐵𝑖 x𝐵𝑖 = X𝐵 𝐷 𝐵 X𝐵 ,                                     (10)
                                                 𝑖=1

with (10) consistent with (7). Supplementary Section S1.1 gives general proofs, and formulas for
special cases of complementary log–log, log, and logit links (Supplementary Tables S1 and S2).
   A Fisher scoring algorithm updates the parameter sequence via the step 𝜷 → 𝜷 + 𝐼 ( 𝜷) −1 𝑠( 𝜷),
until convergence to 𝜷. ˆ Alternatively, a Newton-Raphson algorithm can be used, with update step
                  −1
𝜷 → 𝜷 + 𝐽 ( 𝜷) 𝑠( 𝜷). The MLE variance is estimated as Var(  c 𝜷)  ˆ = 𝐼 ( 𝜷)
                                                                           ˆ −1 and Var(
                                                                                     c 𝜷)ˆ = 𝐽 ( 𝜷)
                                                                                                 ˆ −1 ,
respectively. Neither method is guaranteed to increase the log-likelihood at every step, and it may
fail to converge from poor starting values. A step-control version 𝜷 → 𝜷 + 𝜖 𝐼 ( 𝜷) −1 𝑠( 𝜷), with 𝜖
set initially to 1 and halved until the log-likelihood increases (step halving), prevents a decrease at
any iteration (Marschner, 2011). In contrast, an EM iteration never decreases the log-likelihood,
and under regularity conditions it converges to a stationary point of the likelihood (Wu, 1983;
Vaida, 2005), although convergence can be slow (Jamshidian & Jennrich, 1997). A practical
strategy is therefore to start with a number of EM iterations and then switch to Fisher scoring
or Newton–Raphson, as in some linear mixed-effects models software (Bates & Pinheiro, 1998;

                                 Masked causes and variable exposure                                        7
Pinheiro & Bates, 2000). Section 4.4 compares EM, EMG, and direct Fisher scoring in the
simulations.

                       2.4. Model extensions and additional considerations
Choice of link function
   The Poisson counts 𝑊0𝑖 , 𝑊1𝑖 introduced in Section 2, combined with the complementary log-log
link 𝑔, allow a natural interpretation of exposures ℎ0𝑖 , ℎ1𝑖 , and of the treatment effect exp(𝛼1 ), as an
underlying conditional rate ratio of events. However, these assumptions are not necessary: model
specification simply requires independent Bernoulli GLMs for 𝑌0𝑖 and 𝑌1𝑖 with common link
𝑔 and linear predictors 𝜂0𝑖 = log ℎ0𝑖 + 𝜷⊤ x0𝑖 , 𝜂1𝑖 = log ℎ1𝑖 + 𝜷⊤ x1𝑖 , and 𝑌𝑖 = min(𝑌0𝑖 + 𝑌1𝑖 , 1).
Other link functions are possible, such as log, 𝑔(𝜋) = log 𝜋, or logit, 𝑔(𝜋) = log 1−𝜋𝜋 . The log
and logit links can be justified as approximations to the complementary log-log link for small
expected means 𝜋 𝑘𝑖 ≈ 0 (McCullagh & Nelder, 1989). The exposure ℎ 𝑘𝑖 is typically incorporated
via a log ℎ 𝑘𝑖 offset under these links as well (Wacholder, 1986; Zhang & Yu, 1998). For unit
exposures ℎ0𝑖 = ℎ1𝑖 = 1 and covariates x𝑖 , we have
                                           exp(𝑔(𝑃(𝑌1𝑖 = 0|x𝑖 , ℎ1𝑖 = 1))
                              exp(𝛼1 ) =                                  .
                                           exp(𝑔(𝑃(𝑌0𝑖 = 1|x𝑖 , ℎ0𝑖 = 1))
                                                                       𝑃 (𝑌1𝑖 =1|x𝑖 ,ℎ1𝑖 =1)
For log link, treatment effect exp(𝛼1 ) is the conditional risk ratio, 𝑃 (𝑌0𝑖 =1|x𝑖 ,ℎ0𝑖 =1) . For logit link,
exp(𝛼1 ) is the conditional odds ratio.
  Simulation results and a case study presented in Sections 4 and 5 compare results using
complementary log-log, log, and logit links.

Average treatment effect among the treated
   Conditional treatment effects given by model (2) can be converted to population-level
(marginal) average treatment effects, using causal inference methodology (Hernán & Robins,
2020; Degtiar & Rose, 2023; Muller & MacLehose, 2014; Daniel et al., 2021). However, mod-
ifications are needed, taking into account exposures ℎ0𝑖 , ℎ1𝑖 . The causal estimand of interest in
this case is E(𝑌1𝑖 |ℎ0𝑖 = ℎ) − E(𝑌0𝑖 |ℎ0𝑖 = ℎ), the difference in expected values of event 𝑌𝑖 under
treatment and control conditions, for same exposure ℎ. The excess number of events in sample due
to treatment can be estimated by subtracting, from the expected number of events under observed
exposures ℎ1𝑖 , the expected number of events when all exposure is converted to control condition,
i.e. with treatment exposure 0 and control exposure ℎ0𝑖 + ℎ1𝑖 ; standard errors and confidence
intervals may be assessed via bootstrap (Snowden et al., 2011) or the delta method (Graubard &
Korn, 1999). An in-depth treatment of this issue will be pursued in a separate report.

Common total exposure
   In our motivating example, the total exposure ℎ𝑖 represents the total time of exposure to mTBI
for child 𝑖. We chose this, somewhat arbitrarily, to be the common wake time, i.e., ℎ𝑖 = ℎ = 16
hours/day for all children. Given sports exposures ℎ1𝑖 , changing the choice of ℎ (e.g., ℎ = 12
or ℎ = 24 hours/day) amounts to a simple reparametrization of the log-likelihood function, that
changes the treatment effect exp(𝛼1 ) in a deterministic way. The data does not help in choosing
ℎ, besides the trivial constraint ℎ ≥ max𝑖=1
                                         𝑁 ℎ . The following result holds:
                                              1𝑖

   Theorem 1. For all 𝑖 = 1, . . . , 𝑁, assume treatment exposures ℎ1𝑖 are given, common exposure
ℎ𝑖 = ℎ, ℎ ≥ ℎ1𝑖 , and control exposures are derived as ℎ0𝑖 = ℎ − ℎ1𝑖 . For complementary log-log
link, 𝜌 = (𝑒 𝛼1 − 1)/ℎ is invariant to the choice of ℎ. That is, log-likelihood (2) depends on 𝛼0 , 𝛼1 ,
and ℎ only through (log ℎ + 𝛼0 , 𝜌).

8                                  W. Meng, J. E. Max and F. Vaida
  Proof. Under the complementary log-log link model, with linear predictors 𝜂0𝑖 = log ℎ0𝑖 +
𝛼0 + 𝜸 ⊤ x𝑖 , 𝜂1𝑖 = log ℎ1𝑖 + 𝛼0 + 𝛼1 + 𝜸 ⊤ x𝑖 , we have that
                     log(− log(1 − 𝜋𝑖 )) = log(− log(1 − 𝜋0𝑖 ) − log(1 − 𝜋1𝑖 ))
                                         = log(exp(𝜂0𝑖 ) + exp(𝜂1𝑖 ))
                                         = 𝛼0 + 𝜸 ⊤ x𝑖 + log(ℎ0𝑖 + ℎ1𝑖 𝑒 𝛼1 )
                                         = (log ℎ + 𝛼0 ) + 𝜸 ⊤ x𝑖 + log(1 + ℎ1𝑖 𝜌)
where 𝜌 = (𝑒 𝛼1 − 1)/ℎ. Log-likelihood (2) is a function of 𝜋1 , . . . , 𝜋 𝑁 , and depends on ℎ, 𝛼0 , 𝛼1
only through (log ℎ + 𝛼0 , 𝜌).                                                                        □
  Given treatment exposures ℎ1𝑖 , 𝜌 is invariant to the choice of ℎ. However, the treatment effect
exp(𝛼1 ) = 1 + ℎ𝜌 depends linearly on ℎ.
  The invariant 𝜌 can be interpreted in connection to the Poisson model. Since
                                                             𝜆1𝑖 − 𝜆 0𝑖
                                      𝜌 = (𝑒 𝛼1 − 1)/ℎ =                ,
                                                               ℎ𝜆0𝑖
𝜌 is the difference in expected event counts under treatment and control conditions, per unit of
exposure, relative to the expected counts over entire exposure ℎ under control condition.
   Put Λ(0) = ℎ𝜆0𝑖 . The expected total event count for subject 𝑖 is Λ(ℎ1𝑖 ) = 𝑒 𝜂0𝑖 + 𝑒 𝜂1𝑖 =
Λ(0)(1 + ℎ1𝑖 𝜌). This is the form of the linear relative-risk and relative-rate models of Pren-
tice & Mason (1986) and Richardson (2008).
   Invariants such as 𝜌 do not exist for other common link functions 𝑔, such as the log or
logit. Supplementary Section S1.4 gives the derivations and conditions for comparing the event
probabilities 𝜋𝑖 as functions of ℎ1𝑖 , at fixed covariate values and different values of ℎ.

Multiple treatment conditions
   So far we considered a binary option for the treatment variable 𝑍, 𝑍 = 0 or 1. More generally,
𝐾 treatment options may be available, corresponding to 𝑍 = 0, 1, . . . , 𝐾 − 1, with 𝑍 = 0 as the
reference. The model above extends directly, with ℎ0𝑖 , . . . , ℎ𝐾 −1,𝑖 being total known exposure
measures for treatments 𝑍 = 0, 𝑍 = 1, . . . , 𝑍 = 𝐾 − 1, with corresponding independent Bernoulli
latent outcomes 𝑌𝑘𝑖 , with means 𝜋 𝑘𝑖 , given by 𝑔(𝜋 𝑘𝑖 ) = 𝜂 𝑘𝑖 = log ℎ 𝑘𝑖 + 𝛼0 + 𝛼 𝑘 + 𝛾 ′ x𝑖 , 𝑘 =
0, . . . , 𝐾 − 1, 𝑖 = 1, . . . , 𝑁. The parameter is 𝜷 = (𝜶, 𝜸), with 𝜶 = (𝛼0 , 𝛼1 , . . . , 𝛼𝐾 −1 ), with rate
ratios exp(𝛼 𝑘 ) representing conditional, individual-level effects of treatment 𝑘 = 1, . . . , 𝐾 − 1
versus the reference 𝑍 = 0. Formulas (2)-(10) extend naturally to this case, see Supplementary
Section S1.


                                          3. A model for counts
   In the same setting and notation of Section 2, assume that, for subjects 𝑖 = 1, . . . , 𝑁, 𝑊0𝑖
and 𝑊1𝑖 are independent Poisson counts of events under treatment and control conditions, with
means 𝜇 𝑘𝑖 = 𝑔 −1 (𝜂 𝑘𝑖 ), where 𝜂 𝑘𝑖 = log ℎ 𝑘𝑖 + 𝜷⊤ x 𝑘𝑖 , 𝑘 = 0, 1. The link function 𝑔 is usually the
natural logarithm, 𝑔(𝜇) = log(𝜇), with inverse 𝐺 (𝜂) = exp(𝜂). Let 𝑊𝑖 = 𝑊0𝑖 + 𝑊1𝑖 , the total
number of events for subject 𝑖. Assume now that, instead of observing the occurrence of binary
outcome 𝑌𝑖 = min(𝑊𝑖 , 1) we observe the total count 𝑊𝑖 , but individual counts 𝑊0𝑖 , 𝑊1𝑖 are
missing data. We are interested in inference regarding parameter 𝜷 = (𝛼0 , 𝛼1 , 𝜸), with primary
interest residing in conditional rate ratio exp(𝛼1 ). For logarithmic link, mean 𝜇 𝑘𝑖 is proportional
to exposure ℎ 𝑘𝑖 , exp( 𝜷′ x 𝑘𝑖 ) is the individual-level event rate per unit of exposure, and exp(𝛼1 ) is
the conditional rate ratio of events, under the treatment versus the control conditions. As in the

                                   Masked causes and variable exposure                                               9
binary case, population-level treatment effects require careful construction, taking into account
the joint distributions of log-exposures and covariates (log ℎ0𝑖 , log ℎ1𝑖 , x𝑖 ).
   For each subject 𝑖 = 1, . . . , 𝑁, suppose that we observe the total event count 𝑊𝑖 = 𝑊0𝑖 + 𝑊1𝑖 ,
exposures ℎ0𝑖 , ℎ1𝑖 , and covariates x𝑖 . The event counts during control and treatment expo-
sure, 𝑊0𝑖 and 𝑊1𝑖 , are missing data. Independence of 𝑊0𝑖 , 𝑊1𝑖 implies 𝑊𝑖 ∼ Poisson(𝜇𝑖 ) and
(𝑊 𝑘𝑖 |𝑊𝑖 ) ∼ Binomial(𝑊𝑖 , 𝜇 𝑘𝑖 /𝜇𝑖 ), where 𝜇𝑖 = 𝜇0𝑖 + 𝜇1𝑖 = 𝐺 (𝜂0𝑖 ) + 𝐺 (𝜂1𝑖 ). (If ℎ 𝑘𝑖 = 0, by con-
vention 𝑊 𝑘𝑖 = 0 with probability 1, and 𝜇 𝑘𝑖 = 0.) We estimate 𝜷 via the MLE 𝜷,      ˆ the maximizer
of log-likelihood
                                                          𝑁
                                                         ∑︁
                                       ℓ( 𝜷; W) =              {𝑊𝑖 log 𝜇𝑖 − 𝜇𝑖 },                                (11)
                                                         𝑖=1

where W = (𝑊1 , . . . , 𝑊 𝑁 ) ⊤ , and terms unrelated to 𝜷 are omitted.


                      3.1. Maximum likelihood estimation via the EM algorithm
   Let W 𝑘 = (𝑊 𝑘1 , . . . , 𝑊 𝑘 𝑁 ), 𝑘 = 0, 1, and W = (𝑊1 , . . . , 𝑊 𝑁 ). Furthermore, denote 𝜇 𝑘𝑖 =
𝜇 𝑘𝑖 ( 𝜷), 𝜇𝑖 = 𝜇𝑖 ( 𝜷), for all 𝑘, 𝑖, to mark their dependence on 𝜷. For complete data (W0 , W1 ), the
log-likelihood is
                                                      ∑︁
                                 ℓ𝑐 ( 𝜷; W0 , W1 ) =     (𝑊 𝑘𝑖 log 𝜇 𝑘𝑖 − 𝜇 𝑘𝑖 )
                                                           𝑘,𝑖

where sums extend over all 𝑘 = 0, 1 and 𝑖 = 1, . . . , 𝑁, with the convention 0 · log 0 = 0, corre-
sponding to cases ℎ 𝑘𝑖 = 0. The complete-data score and expected information are
                                            𝜕ℓ𝑐 ( 𝜷) ∑︁
                       𝑠 𝑐 ( 𝜷; W0 , W1 ) =         =        (𝑊 𝑘𝑖 − 𝜇 𝑘𝑖 )𝑤 𝑘𝑖 x 𝑘𝑖           (12)
                                              𝜕𝜷        𝑘,𝑖
                                            ∑︁
                                  𝐼𝑐 ( 𝜷) =    𝑣(𝜇 𝑘𝑖 )𝑤 2𝑘𝑖 x 𝑘𝑖 x⊤𝑘𝑖 ,                       (13)
                                                   𝑘,𝑖
                                                                             ′
where 𝑣(𝜇) = 𝜇 is the Poisson variance function, and 𝑤 𝑘𝑖 = 𝐺𝑣 ((𝜇𝜂𝑘𝑖𝑘𝑖)) . Due to GLM properties, these
formulas map perfectly on those for binary data in (4, 5). For log link, 𝐺 ′ (𝜂 𝑘𝑖 ) = 𝑣(𝜇 𝑘𝑖 ) = 𝜇 𝑘𝑖 ,
and 𝑤 𝑘𝑖 = 1.
   The MLE 𝜷ˆ is the limit of the sequence 𝜷 (1) , 𝜷 (2) , . . ., defined iteratively as 𝜷 (𝑡+1) =
arg max𝜷 𝑄( 𝜷| 𝜷 (𝑡 ) ), where
                               ˜ = E[ℓ𝑐 ( 𝜷; W0 , W1 )|W, 𝜷]
                         𝑄( 𝜷| 𝜷)                         ˜ = ℓ𝑐 ( 𝜷; W̃0 , W̃1 ),                               (14)
                                                          ˜
where for all 𝑘, 𝑖, 𝑊˜ 𝑘𝑖 = E(𝑊 𝑘𝑖 |𝑊𝑖 , 𝜷)  ˜ = 𝜇𝑘𝑖 ( 𝜷)
                                                         ˜ 𝑊𝑖 , and W̃ 𝑘 = ( W̃ 𝑘1 , . . . , W̃ 𝑘 𝑁 ), 𝑘 = 0, 1. Given
                                                    𝜇𝑖 ( 𝜷)
𝜷˜ = 𝜷 (𝑡 ) , the E-step computes W̃0 , W̃1 ; the M-step determines 𝜷 (𝑡+1) as the limit of the Fisher
scoring sequence 𝜷 → 𝜷 + 𝐼𝑐 ( 𝜷) −1 · 𝑠 𝑐 ( 𝜷; W̃0 , W̃1 ), with 𝑠 𝑐 , 𝐼𝑐 given by (12, 13). Similarly
to the binary case, at E-step 𝑊 𝑘𝑖 is replaced in complete-data log-likelihood by its conditional
expectation, which is a fraction of the observed data. The M-step approach is justified by the fact
that the expected log-likelihood in (14) is formally identical to a quasi-likelihood with identity
variance function, typically maximized via Fisher scoring (Wedderburn, 1974; McCullagh &
Nelder, 1989) Upon convergence, the variance of the MLE is estimated as Var(                            ˆ = 𝐼 ( 𝜷)
                                                                                                         𝜷)      ˆ −1 ,
where 𝐼 ( 𝜷) ˆ is the expected information of W. This computation is analogous to the binary case:
for 𝑖 = 1, . . . , 𝑁, let 𝑢 𝑘𝑖 = 𝑤 𝑘𝑖 𝜇 𝑘𝑖 /𝜇𝑖 , and put x𝐶𝑖 = 𝑢 0𝑖 x0𝑖 + 𝑢 1𝑖 x1𝑖 . Let X𝐶 be the matrix with
rows x𝐶1 , . . . , x𝐶 𝑁 , and 𝐷 𝐶 be the diagonal matrix with diagonal elements 𝜇1 , . . . , 𝜇 𝑁 . We show

10                               W. Meng, J. E. Max and F. Vaida
in Supplementary Section S1.5 that
                                                      ⊤
                                            𝐼 ( 𝜷) = X𝐶 𝐷 𝐶 X𝐶 .                                     (15)
                                       ˆ −1 as an alternative estimator of Var( 𝜷),
Supplementary Section S1.5 derives 𝐽 ( 𝜷)                                       ˆ via Louis’
formula.

                             3.2. Direct likelihood maximization
   The Poisson log-likelihood (11) may also be maximized directly, using a Fisher scoring algo-
rithm with transitions 𝜷 → 𝜷 + 𝐼 ( 𝜷) −1 · 𝑠( 𝜷; W). The score and expected information functions,
as shown in Supplementary Section S1.5, are given by
                                             𝑁
                                            ∑︁
                                                                   ⊤
                             𝑠( 𝜷; W) =           (𝑊𝑖 − 𝜇𝑖 )x𝐶𝑖 = X𝐶 (W − 𝝁)
                                            𝑖=1
                                             𝑁
                                            ∑︁ 𝜕𝜇𝑖              ⊤
                                 𝐼 ( 𝜷) =              · x𝐶𝑖 = X𝐶 𝐷 𝐶 X𝐶 ,
                                            𝑖=1
                                                𝜕 𝜷⊤
where 𝝁 = (𝜇1 , . . . , 𝜇 𝑁 ). Note that the formula for 𝐼 ( 𝜷) is identical to (15).
   As for the binary case, the Fisher scoring algorithm is not guaranteed to increase the log-
likelihood at a given step, unless 𝜷 is close enough to the maximum 𝜷,         ˆ or unless a step-control
                            −1
version 𝜷 → 𝜷 + 𝜖 𝐼 ( 𝜷) · 𝑠( 𝜷; W) is used, for a small enough 𝜖. In practice, the EM algorithm
can be used to get to a solution in vicinity of the MLE, followed by Fisher scoring steps to achieve
fast convergence (Pinheiro & Bates, 2000; Bates & Pinheiro, 1998). Further details are given in
section 4.

                                   3.3. An overdispersed Poisson model
   The Poisson assumption is known to be often restrictive in practice, due to omitted covariates
and clustering (McCullagh & Nelder, 1989; Cox, 1983) The quasi-Poisson extension for 𝑊 𝑘𝑖 , 𝑘 =
0, 1, 𝑖 = 1, . . . , 𝑁 retains the mean relationship 𝜇 𝑘𝑖 = 𝐺 (𝜂 𝑘𝑖 ), but relaxes the variance assumption
to Var(𝑊 𝑘𝑖 ) = 𝜙𝜇 𝑘𝑖 , for overdispersion parameter 𝜙 > 0 (Wedderburn, 1974; Ver Hoef & Boveng,
2007). From independence of 𝑊0𝑖 , 𝑊1𝑖 it follows that 𝜇𝑖 = 𝜇0𝑖 + 𝜇1𝑖 and Var(𝑊𝑖 ) = 𝜙𝜇𝑖 . The
estimation of 𝜷 remains unchanged, with the relevant log-likelihood, score, and information
functions receiving an additional factor 𝜙 −1 . The MLE 𝜷ˆ can be obtained via either EM or Fisher
scoring approaches, or a combination of the two. The overdispersion parameter 𝜙 can be estimated
from the Pearson residuals as
                                                     𝑁
                                         ˆ      1 ∑︁ (𝑊𝑖 − 𝜇ˆ 𝑖 ) 2
                                        𝜙=                             ,
                                              𝑁 − 𝑝 𝑖=1      𝜇ˆ 𝑖
                  ˆ and 𝑝 is the dimension of 𝜷 (McCullagh & Nelder, 1989). The modified
where 𝜇ˆ 𝑖 = 𝜇𝑖 ( 𝜷),
                   ˆ is
estimator of Var( 𝜷)
                                            c 𝜷)
                                            Var(            ˆ −1 ,
                                                 ˆ = 𝜙ˆ 𝐼 ( 𝜷)

where 𝐼 ( 𝜷) is given by (15).


                              4. Simulation Study and Software
  The R package maskcave implements the binary and count models of Sections 2 and 3. For
binary outcomes it fits the complementary log-log, log and logit links; for counts, it fits the Poisson

                               Masked causes and variable exposure                                     11
model, with the optional quasi-Poisson adjustment of Section 3. The MLE is computed by EM,
EMG or direct Fisher scoring, with step-halved Fisher scoring as the default. The package reports
standard errors, the relative exposure slope 𝜌, and, for each subject, the conditional expected
numbers of events separately for treatment and control conditions, given the observed outcome.

                               4.1. Design and performance measures
    We evaluated the binary outcome model in 72 settings, each with 10,000 simulated datasets
without covariates (Supplementary Table S3). Total exposure was ℎ𝑖 = 1. Each subject had
probability 0.85 of some treatment exposure; the remaining subjects had only control exposure
(ℎ1𝑖 = 0), and ℎ0𝑖 = 1 − ℎ1𝑖 . Given the exposures, 𝑊0𝑖 and 𝑊1𝑖 were independent Poisson counts
with means ℎ0𝑖 𝜆0 and ℎ1𝑖 𝜆1 , where 𝜆 0 = exp(𝛼0 ) and 𝜆 1 = exp(𝛼0 + 𝛼1 ), and we observed
𝑌𝑖 = min(𝑊0𝑖 + 𝑊1𝑖 , 1).
    We set the overall event probability 𝑝 = 𝑃(𝑌𝑖 = 1) at 1%, 5% or 15%, the rate ratio 𝑅 = exp(𝛼1 )
equal to 0.5, 1, 2 or 7, and 𝑁 equal to 1,000 or 10,000. Treatment exposure among subjects with
ℎ1𝑖 > 0 followed ℎ1𝑖 ∼ Beta(1, 30) or Beta(0.1, 3) distributions, with the same mean, 3.2%, but
standard deviations of 3.1% and 8.7%, or the longer Beta(2, 5), with mean 28.6% and standard
deviation 16.0%. For each combination of 𝑝, 𝑅 and exposure distribution, 𝛼0 was chosen so that
the overall event probability averaged over the exposure distribution, equalled 𝑝.
    Under the complementary log-log link without covariates, the log-likelihood is concave in
(𝜆0 , 𝜆1 ), because each 𝜇𝑖 = 𝜆0 ℎ0𝑖 + 𝜆 1 ℎ1𝑖 is linear in them. Its maximum over 𝜆0 , 𝜆1 ≥ 0 either
has both rates positive, with finite 𝛼ˆ 1 , or lies on an edge, 𝜆ˆ 0 = 0 or 𝜆ˆ 1 = 0, so 𝛼ˆ 0 = −∞ or
𝛼ˆ 1 = −∞ (Vardi et al., 1985; Marschner, 2010). We call the latter situation boundary datasets.
    The simulation datasets were fitted under the complementary log-log link by EMG with step
halving on 𝑄 and by direct Fisher scoring. (Additional simulation results using log and logit links
for the fit are including in the supplementary materials.) We assessed the percentage of boundary
datasets and, over valid fits, the bias, root mean squared error (RMSE) and coverage of 95% Wald
intervals for 𝛼1 . A fit was valid if it met the stopping rule and returned finite estimates, a finite
log-likelihood and a positive definite covariance matrix from the observed information. Because
these measures exclude boundary datasets, in which 𝛼ˆ 1 is infinite, they may be misleading when
boundary datasets are frequent (Morris et al., 2019) and should be read together with the boundary
percentage.

                                    4.2. Binary model results
   Figure 1 summarizes EMG performance as a function of the expected number of events
during treatment exposure, 𝑁𝜆 1 E(ℎ1𝑖 ) (left panels), and of the first-order standard error of 𝛼ˆ 1
(right panels). The latter is {[𝑁Eℎ {𝐼𝑖 ( 𝜷)}] 𝛼−11 𝛼1 }1/2 , evaluated at the generating parameters, with
the per-subject expected information averaged over the exposure distribution. Results for every
setting, including RMSE, bias and numbers of valid fits, are given in Supplementary Table S3.
   As expected events during treatment exposure increased, coverage approached 95%, and bound-
ary percentages and RMSE generally decreased (Figure 1a, c; Supplementary Table S3). Among
the four settings with 80–100 expected treatment events, boundary percentages were at most
0.8%, the maximum absolute bias was 0.101, and coverage ranged from 94.3% to 95.9% (Sup-
plementary Table S3). Thus, asymptotic Wald intervals achieved near-nominal coverage with
fewer than 100 expected treatment events in these settings. With fewer than 10 expected treatment
events, boundary percentages reached 61.7% and coverage was as low as 62.8%.
   The two short-exposure distributions had the same mean exposure and similar expected treat-
ment event counts. At matched 𝑁, 𝑝 and 𝑅, coverage was consistently lower under Beta(1, 30)
than under Beta(0.1, 3); RMSE and boundary percentages were generally higher (Figure 1a, c).

12                             W. Meng, J. E. Max and F. Vaida
For example, with 𝑁 = 10,000, 𝑝 = 5% and 𝑅 = 1, both distributions gave 14.1 expected treat-
ment events. Under Beta(0.1, 3) and Beta(1, 30), respectively, coverage was 94.5% and 87.2%,
boundary percentages were 2.9% and 23.8%, and RMSE was 0.722 and 0.978 (Supplementary
Table S3).
   Near-nominal coverage was also attained at the smaller sample size 𝑁 = 1,000. Under
Beta(2, 5) exposure with 𝑅 = 7, increasing 𝑝 from 1% to 15% increased expected treatment
events from 7.0 to 114.2. The boundary percentage fell from 33.6% to 0.01%, RMSE decreased
from 1.325 to 0.363, and coverage approached the nominal level, decreasing from 100% to 95.8%
(Supplementary Table S3). At 𝑝 = 1%, the mean estimated standard error among valid fits was
2.72, compared with an empirical standard deviation of 1.27, consistent with overly wide Wald
intervals. Thus, sufficient event and exposure information yielded near-nominal coverage even
with 𝑁 = 1,000.
   Against the first-order standard error, the pattern was the same: as the first-order standard
error decreased, boundary percentages fell and coverage approached 95% (Figure 1(b, d)). With
a first-order standard error of at most 0.5, boundary percentages were at most 0.8% and coverage
ranged from 94.3% to 97.1%; above 1, boundary percentages ranged from 16.0% to 61.7%. The
boundary percentages of the three exposure distributions followed nearly the same curve against
the first-order standard error, but not against expected treatment events (Figure 1a, b), because
the first-order standard error accounts for the spread of treatment exposure as well as the number
of events. At larger first-order standard errors, coverage declined for the two short exposure
distributions, whereas under Beta(2, 5) it ranged from 92.6% to 100% (Figure 1d).

                                       4.3. Count model results
   We evaluated the count model in a separate set of 72 settings, each with 10,000 simulated
datasets (Supplementary Table S7). Exposures and event counts were generated as in Section 4.1,
with the same three exposure distributions and rate ratios, and the counts 𝑊𝑖 = 𝑊0𝑖 + 𝑊1𝑖 were
analyzed with the Poisson model. We set 𝑁 equal to 100 or 1,000 and the mean count per subject,
E(𝑊𝑖 ), equal to 0.3, 1 or 3, with 𝜆 0 chosen to give this mean for each exposure distribution and 𝑅.
Among subjects with at least one event, 14–16%, 42–44% and 80–84% had two or more events
at these three means. Settings with 𝑁 = 100 and E(𝑊𝑖 ) = 3 have the same expected numbers of
events as those with 𝑁 = 1,000 and E(𝑊𝑖 ) = 0.3. The count log-likelihood is also concave in
(𝜆0 , 𝜆1 ), and boundary datasets were defined as for the binary model; for the Poisson model they
can be identified in closed form (Supplementary Section S2.2). The datasets were fitted by direct
Fisher scoring with step halving, valid fits were defined as in Section 4.1, and Wald intervals
used the observed information; with the expected information, coverage differed by at most 0.8
percentage points.
   Overall, 11.6% of the count datasets were boundary datasets. Boundary percentages fell and
coverage approached 95% as expected treatment events increased or the first-order standard error
decreased (Figure 2). In the 35 settings with a first-order standard error of at most 0.5, boundary
percentages were at most 1.5%, the maximum absolute bias was 0.114, and coverage ranged
from 94.7% to 97.2%. With fewer than 10 expected treatment events, boundary percentages
reached 50.0% and coverage was as low as 63.8%. Under Beta(2, 5) exposure with 𝑁 = 100 and
E(𝑊𝑖 ) = 0.3, coverage was above nominal, up to 99.5%. With about 30 expected events in total,
valid fits near the boundary had large standard errors and hence conservative intervals; coverage
fell to 95.4% when E(𝑊𝑖 ) = 3. Settings with the same expected numbers of events performed
similarly: between 𝑁 = 100 with E(𝑊𝑖 ) = 3 and 𝑁 = 1,000 with E(𝑊𝑖 ) = 0.3, boundary percent-
ages differed by at most 2.1 percentage points and coverage by at most 1.2 percentage points.

                                                                      Masked causes and variable exposure                                                                 13

                                                   Beta(1, 30)        Beta(0.1, 3)      Beta(2, 5)              All settings     N = 1,000             N = 10,000

                                    (a)                                                                         (b)

                               60                                                                         60

                               50                                                                         50
       Boundary datasets (%)




                               40                                                                         40

                               30                                                                         30

                               20                                                                         20

                               10                                                                         10

                               0                                                                           0
                                    0     5          10          15         20         25            30         3          2.5      2            1.5            1   0.5   0
                                    (c)                                                                         (d)
                           100                                                                            100
 Wald 95% coverage (%)




                               90                                                                         90



                               80                                                                         80



                               70                                                                         70



                               60                                                                         60
                                    0     5          10          15         20         25            30         3          2.5      2            1.5            1   0.5   0
                                              Expected treatment events, Nλ1 E(h1i )                                                    First-order SE(α̂ 1 )


Fig. 1. Binary model: boundary datasets (a, b) and 95% Wald coverage (c, d), against expected events during treatment
exposure (left) and the first-order SE from expected information at the generating parameters, averaged over the
exposure distribution (right; reversed axis). Each point represents a setting with 10,000 datasets. Left panels show
settings with up to 30 expected treatment events; right panels show settings with first-order SE up to 3. Open symbols,
𝑁 = 1,000; filled symbols, 𝑁 = 10,000. Dashed curves are penalized spline smooths by exposure distribution; the
solid black curve pools all settings. All smooths use the full set of 72 settings. Smoothing uses log x and binomial
responses. The grey reference line marks 95% coverage. Coverage uses valid fits only. Curves are descriptive and not
                                                adjusted for 𝑝, 𝑁 or 𝑅
   Alt text: Four panels show boundary percentages and Wald coverage for the binary model against expected treatment events and
first-order standard error, with the latter axis reversed. Boundary percentages generally fall as expected treatment events increase or
standard errors decrease. At similar expected treatment event counts, boundary percentages are generally higher and coverage lower
under Beta(1,30) exposure. Boundary curves align more closely against standard error. Coverage approaches 95% at small standard
       errors; with less information, coverage can be above nominal under Beta(2,5) exposure and below nominal under the two
                                   short-exposure distributions. Coverage is computed over valid fits.




   To examine overdispersion, we used the six settings with 𝑁 = 1,000, 𝑅 = 2 and E(𝑊𝑖 ) = 1 or
3, and generated counts with 𝜙 = 1.5 or 3 under two mechanisms, with 10,000 datasets for each
combination (Supplementary Table S8). In the first, the counts 𝑊 𝑘𝑖 were generated independently
from Poisson distributions with gamma-distributed means, with shape 𝜇 𝑘𝑖 /(𝜙 − 1) and scale
𝜙 − 1. This gives E(𝑊 𝑘𝑖 ) = 𝜇 𝑘𝑖 and Var(𝑊 𝑘𝑖 ) = 𝜙𝜇 𝑘𝑖 , the quasi-Poisson model of Section 3. In
the second, the two counts of a subject shared a gamma-distributed multiplier with mean 1, so that
the variance-to-mean ratio of 𝑊𝑖 varied between subjects and was 𝜙 on average. With 𝜙 = 1.5 or
3, Wald intervals based on the Poisson information covered 𝛼1 in only 70.5–91.6% of the datasets.
The Pearson quasi-Poisson adjustment of Section 3 restored coverage to 93.4–95.9%, under both
mechanisms, except under Beta(1, 30) exposure with E(𝑊𝑖 ) = 1, where overdispersion raised

14                                                               W. Meng, J. E. Max and F. Vaida

                                                Beta(1, 30)      Beta(0.1, 3)        Beta(2, 5)             All settings         N = 100          N = 1,000

                                    (a)                                                                 (b)

                               60                                                                 60

                               50                                                                 50
       Boundary datasets (%)




                               40                                                                 40

                               30                                                                 30

                               20                                                                 20

                               10                                                                 10

                               0                                                                   0
                                    0     10         20           30            40           50         2                  1.5                1               0.5   0
                                    (c)                                                                 (d)
                           100                                                                    100
 Wald 95% coverage (%)




                               90                                                                 90



                               80                                                                 80



                               70                                                                 70



                               60                                                                 60
                                    0     10         20           30            40           50         2                  1.5                1               0.5   0
                                          Expected treatment events, Nλ1 E(h1i )                                                    First-order SE(α̂ 1 )


Fig. 2. Count model: boundary datasets (a, b) and 95% Wald coverage (c, d), against expected events during treatment
exposure (left) and the first-order SE of b  𝛼1 from the expected information of the count model at the generating
parameters, averaged over the exposure distribution (right; reversed axis), for the 72 count settings of Section 4.3. Each
point represents a setting with 10,000 datasets. Left panels show settings with up to 50 expected treatment events;
right panels show settings with first-order SE up to 2. Open symbols, 𝑁 = 100; filled symbols, 𝑁 = 1,000. Dashed
curves are penalized spline smooths by exposure distribution; the solid black curve pools all settings. All smooths
use the full set of 72 settings. The grey reference line marks 95% coverage. Coverage uses valid fits only. Curves are
                                     descriptive and not adjusted for E(𝑊𝑖 ), 𝑁 or 𝑅
   Alt text: Four panels show boundary percentages and Wald coverage for the count model against expected treatment events and
first-order standard error, with the latter axis reversed. Boundary percentages generally fall as expected treatment events increase or
 standard errors decrease. At similar expected treatment event counts, Beta(1,30) exposure generally gives more boundary datasets
  and lower coverage than the other exposure distributions. Differences between boundary curves are smaller when plotted against
        standard error. Coverage approaches 95% at small standard errors, while some settings under Beta(2,5) exposure have
                                     above-nominal coverage. Coverage is computed over valid fits.


the boundary percentage to 5.8–13.8% and coverage was 90.9–93.1%. With 𝜙 = 1.5, below the
popular rule-of-thumb threshold 𝜙ˆ > 2, Poisson coverage was already 88.5–91.6%. Among valid
fits, a Pearson 𝜒2 test using 𝑁 − 2 degrees of freedom and a 5% significance level rejected 𝜙 = 1
in 100% of datasets generated with 𝜙 = 1.5 or 3, compared with 5.0–5.3% of those generated with
𝜙 = 1 (Supplementary Table S8). This agrees with Payne et al. (2018), who examined thresholds
for overdispersion under the Poisson model, and recommended values such as 1.5.

                         4.4. Comparison of computational methods
  Direct Fisher scoring with step halving provides an alternative to EMG for maximizing the
observed-data likelihood. In the 72 simulation settings of Section 4.1, the two methods gave the
same fits within numerical precision: among the 592,226 datasets in which both fits were valid,

                              Masked causes and variable exposure                                15
estimates of 𝛼1 differed by at most 2 × 10−5 and log-likelihoods by at most 5 × 10−10 . EMG
reached its 20,000-iteration limit in 482 of the 594,296 non-boundary datasets (0.08%). Direct
Fisher scoring gave valid fits for 471 of these datasets, after a median of 18 iterations. These
estimates were finite but close to the edge 𝜆1 = 0, with median 𝛼ˆ 1 = −5.2 and median SE 380,
giving very wide Wald intervals.
   Given a dataset, all competing MLE algorithms maximize the same log-likelihood, so we com-
pared their speed and their behavior with usual and poor starting values. To compare computation
time under a common stopping rule (Proust-Lima et al., 2017) and a common limit of 20,000
updates, we used 1,000 binary and 1,000 count datasets with finite MLEs, 250 from each of four
binary settings in Table S3 and each of the four count scenarios (Supplementary Section S2.1
and Table S6). Every algorithm converged in all datasets. All converged fits reached the same
maximum within numerical precision, which agreed with an independently computed maximum.
Direct Fisher scoring with step halving was fastest in every setting. For the binary model, median
times were 0.013 seconds for direct Fisher scoring, 0.14 seconds for EM with Newton–Raphson
M-steps and 0.11 seconds for EMG with one Fisher scoring step per M-step. The median time
ratios to direct Fisher scoring on the same dataset were 10 and 8 for EM and EMG, respectively.
For counts, median times were 0.011 seconds for direct Fisher scoring, 0.11 seconds for EM with
iterated M-steps and 0.066 seconds for EM with a closed-form M-step.
   To assess the role of step halving from poor starting values, we decreased the usual starting
value of 𝛼0 by 10, leaving 𝛼1 unchanged, in the first 25 datasets of each setting. With step halving
on the log-likelihood for direct Fisher scoring and on 𝑄 for EM and EMG, all methods, including
the hybrids, reached the same maximum in the 100 binary and 100 count datasets, and direct
Fisher scoring remained fastest. Without step halving, direct Fisher scoring and all tested EM and
EMG variants with numerical M-steps failed at the first update. Count EM with a closed-form
M-step converged in all 100 datasets without step halving.



                              5. Application to the ABCD study
Baseline mTBI history and sports participation
   We applied the binary model to ABCD Release 7.0 baseline data from 10,948 children aged 9–
10 years, including 9,317 (85.1%) who participated in at least one sport, and 423 children with an
mTBI history. The baseline questionnaire records participation in each of 23 sports or activities,
and weekly time spent in each of them. The outcome 𝑌𝑖 was a parent-reported history of mTBI.
A minority of children with moderate to severe traumatic brain injury or an unclassifiable injury
history were excluded. Injury histories were obtained from the parent-reported traumatic brain
injury screen (Barch et al., 2018); children with no injury formed the comparison group. Whether
mTBI occurred during sports, 𝑌1𝑖 = 1, or during other activities, 𝑌0𝑖 = 1, was not recorded.
   For clarity, let treatment 𝑍𝑖 be for the moment participation in any sports (i.e., all 23 sports
combined). We assume ℎ𝑖 , the total daily wake time, to be 16 hours, common to all children. The
daily exposure to sports, ℎ1𝑖 , was derived from the questionnaire data. The non-sports exposure
was taken as ℎ0𝑖 = ℎ𝑖 − ℎ1𝑖 . For the 14.9% of children with no sports participation, ℎ0𝑖 = ℎ𝑖 ,
ℎ1𝑖 = 0, 𝑌0𝑖 = 𝑌𝑖 , and 𝑌1𝑖 = 0.
   The daily sport exposure ℎ1𝑖 was computed in two ways: the average across reported sports
exposures, and the maximum of all sport-specific daily exposure times. Sports without valid
time information were excluded from the average. These summaries allow for the possibility that
children participated in different sports at different times. Maximum daily sport exposure was 3.5
hours.

16                             W. Meng, J. E. Max and F. Vaida
   All included children had complete outcome and covariate data. Models adjusted for age,
sex, race and ethnicity, parental education, household income, and the Child Behavior Checklist
internalizing and externalizing T-scores.
   We fitted each complementary log-log model by EMG and direct Fisher scoring, both with
step halving; the two algorithms gave the same estimates. The log and logit models were fitted
by direct Fisher scoring with step halving from four starting values, all of which gave the same
estimates.
   The underlying conditional rate ratio of events, for sports versus non-sports activities, was
exp( 𝛼ˆ 1 ) = 6.96, 95% CI (2.15, 22.54) using average sports exposure, and exp( 𝛼ˆ 1 ) = 8.78, 95%
CI (4.47, 17.27) using maximum sports exposure. The corresponding estimates of 𝜌 were 0.373
(0.072–1.346) and 0.487 (0.217–1.017) per reported hour/day: at fixed covariates, each additional
daily hour of sport participation increased the expected injury count by 37% and 49% of the count
with no sport (expected-count ratios Λ(1)/Λ(0) = 1.373 and 1.487).
   The maximum exposure model had better data support than the average exposure model,
Akaike information criterion (AIC) 3481.4 versus 3490.0. The corresponding complementary
log-log, log, and logit links had nearly identical AIC values (Table 1). With average exposure,
for log link the conditional risk ratio was exp( 𝛼ˆ 1 ) = 7.109 (2.260, 22.366), and for logit link
the odds ratio was exp( 𝛼ˆ 1 ) = 6.812 (2.043, 22.714); with maximum exposure these values were
exp( 𝛼ˆ 1 ) = 8.837 (4.580, 17.054) for log link and 8.722 (4.353, 17.476) for logit link. For each
exposure calculation, the AIC values of the three links differed by less than 0.6, and the expected
numbers of children injured in each setting by less than 0.3. The fitted event probabilities were
below 0.25, so the three links nearly coincide over the observed exposures, as in the simulations
(Supplementary Table S5), and the corresponding rate ratio, risk ratio, and odds ratios are close
approximations of each other.
   The formulas in Section 2.2 provide the expected number of children with an mTBI history
in each injury setting given the data: sport only, non-sport only, or both (Table 1). Of the 423
children with an mTBI history, 373 were sport participants, but only an estimated 57.6 and 96.9
children, under average and maximal exposures respectively, had at least one mTBI during sport.

Assumed waking time
   Under the complementary log-log model, a different assumed waking time changes only the
rate-ratio scale of these results. By Theorem 1, 𝜌,
                                                  ˆ the fitted probabilities and AIC are unchanged,
and exp( 𝛼ˆ 1 ) = 1 + ℎ 𝜌.
                        ˆ Under average exposure assumptions, for example, the conditional rate
ratio is 3.98, 6.96 and 9.94 at 8, 16 and 24 waking hours/day; under maximum exposure it is 4.89,
8.78 and 12.68. Because daily sport exposure was at most 3.5 hours and both slopes are positive,
the conditions of Section 2.4 hold at all three waking times.

Year 5 incident concussions and sports participation
   Starting with the Year 5 visit, parents in the ABCD study were asked to report the number of
concussions their child had during sport or physical activity, since the previous yearly assess-
ment. Counts were coded from 0 to 4 or more. We required a known count, a matching sports
questionnaire, at least one reported activity, complete activity time information and a positive
reporting interval.
   We used the count model of Section 3 to evaluate the concussion risk of individual sports,
relative to the other sports that children played, among children engaged in sports. For each of
the ten most commonly reported sports, a separate model took that sport as treatment condition,
compared to all other reported sports combined, as control. Exposures ℎ 𝑘𝑖 were reported as
daily hours multiplied by the number of days since the previous assessment, so total exposure

                                        Masked causes and variable exposure                                                        17
Table 1. Baseline mTBI analysis: adjusted estimates under two summaries of daily sport exposure.
                                                              Exposure measured by the          Exposure measured by the
                                                            average across reported sports      largest sport-specific value
                                                            Estimate (95% CI)         AIC       Estimate (95% CI)         AIC
       Exposure association, exp( 𝛼1 ), by link
         Cloglog: rate ratio                               6.960 (2.149–22.540)     3490.0     8.784 (4.467–17.274)     3481.4
         Log: risk ratio                                   7.109 (2.260–22.366)     3490.3     8.837 (4.580–17.054)     3481.5
         Logit: odds ratio                                 6.812 (2.043–22.714)     3489.7     8.722 (4.353–17.476)     3481.2
       Relative exposure slope, cloglog
         𝜌: change in expected injury count per
                                                            0.373 (0.072–1.346)                0.487 (0.217–1.017)
         additional sport hour/day, relative to no sport
       Expected mTBI case by injury setting, cloglog
         Sport only                                          55.2 (20.0–131.8)                  93.3 (57.1–143.4)
         Non-sport only                                     365.4 (286.6–402.0)                326.1 (275.0–363.4)
         Both settings                                         2.5 (1.1–5.5)                      3.6 (2.6–5.0)
         Observed total                                             423                                423

All models use the same 10,948 children and adjust for age, sex, race and ethnicity, parental education, household income, and
CBCL internalizing and externalizing T-scores. Female and White were the reference categories for sex and race and ethnicity,
respectively. Age, parental education and household income categories, and CBCL T-scores entered linearly; education and income
used the most recent values available up to baseline. Total waking time is fixed at 16 hours/day. Under the log and logit links,
exp( 𝛼1 ) is the sport-to-non-sport risk ratio and odds ratio, respectively, at equal exposure. Estimates of 𝜌 and expected case counts
use the cloglog link. Expected case counts sum the conditional probabilities from the E-step over the 423 children with an mTBI
history (Section 2.2); the three categories are mutually exclusive and sum to 423 before rounding. Effect CIs use the observed
information. The confidence limits for 𝜌 are obtained by subtracting 1 from each confidence limit for the rate ratio exp( 𝛼1 ) and
dividing by 16. Case-count CIs use the delta method on the logit scale for proportions of these 423 children.
Abbreviations: cloglog, complementary log–log; CI, confidence interval; AIC, Akaike information criterion; CBCL, Child
Behavior Checklist; mTBI, mild traumatic brain injury.


varied across children. The analysis included 6,379 children with complete covariates, with 304
concussions recorded in 272 children. Covariates were measured at Year 5, with Year 4 CBCL
scores used when Year 5 scores were missing.
    The quasi-Poisson scale parameter was 1.76–1.89 in the fitted models, suggestive but not
compelling evidence of overdispersion (Payne et al., 2018). Table 2 gives both Poisson and quasi-
Poisson intervals (Section 3). The adjusted rate ratio, comparing a sport with the other sports
per hour of play, was 2.46 for football (quasi-Poisson 95% CI, 1.37–4.43) and 2.41 (1.45–4.00)
for soccer. For track, running and cross-country, the rate ratio of 0.15 had a Poisson confidence
interval that excluded the value 1, (0.024–0.939), but a quasi-Poisson interval that did not (0.013–
1.709); the quasi-Poisson intervals for the other seven sports also included 1. The binary model,
fitted to the indicators 𝑌𝑖 = I(𝑊𝑖 > 0) as observed outcomes on the same dataset, gave similar
rate ratios, for example 2.69 (1.79–4.04) for football and 2.40 (1.65–3.50) for soccer. EMG and
direct Fisher scoring algorithms reached identical MLE in all 20 count models.


                                        6. Discussion
  We proposed a statistical model for outcomes representing events or counts of events occurring
under two or several treatment conditions, when exposure time differs between conditions and
between individuals, and the cause of each event is masked, i.e., not directly attributed to one
of the conditions. The variation in exposure times allows the quantification of relative risk
between treatment conditions. Maximum likelihood estimation is implemented using either an
EM algorithm, with the causes of events as missing data, or by direct maximization using Newton-

18                                           W. Meng, J. E. Max and F. Vaida
Table 2. Year 5 concussion rates: adjusted comparisons of each sport with the other reported
sports.
                                                                            Count model                    Binary model
                                                                                   95% CI
                                               Average sport
                                  Players,                       Rate                      Quasi-        Rate
          Sport                                  exposure                  Poisson                                 95% CI
                                   𝑛 (%)                         ratio                     Poisson       ratio
                                                (hours/day)
          Basketball            1,618 (25.4)             0.82 0.876 0.477–1.611 0.383–2.003 0.799 0.438–1.457
          Soccer                1,234 (19.3)             0.81 2.409 1.656–3.504 1.452–3.998 2.399 1.647–3.495
          Track / running /
                                1,160 (18.2)             0.95   0.151    0.024–0.939    0.013–1.709     0.160    0.033–0.770
          cross-country
          Football              1,005 (15.8)             1.11   2.463    1.606–3.776    1.368–4.433     2.689    1.791–4.038
          Volleyball              945 (14.8)             0.79   0.928    0.479–1.795    0.378–2.274     1.021    0.569–1.833
          Swimming /
                                  900 (14.1)             0.79   0.702    0.321–1.536    0.243–2.025     0.695    0.303–1.594
          water polo
          Baseball / softball     711 (11.1)             0.98 0.428 0.139–1.319 0.093–1.969 0.474 0.187–1.203
          Skateboarding           655 (10.3)             0.53 0.379 0.074–1.947 0.041–3.485 0.444 0.126–1.571
          Skiing,
                                  637 (10.0)             0.78   0.872    0.319–2.384    0.219–3.465     0.757    0.260–2.200
          snowboarding
          Ballet / dance           560 (8.8)             0.87   0.487    0.188–1.265    0.134–1.776     0.533    0.217–1.310
          Total, any of
                                5,364 (84.1)             1.50
          the ten sports

Each row compares the named sport with all other reported sports in a separate model, including children with no exposure to that
sport and those reporting only that sport. The rate ratio compares concussion rates per hour of play. All models use 6,379 children
with complete covariates, of whom 272 reported 304 concussions. Players are given as a percentage of these children. Average sport
exposure is the participants' mean daily time in that sport. The total row counts each child once; its exposure is the child's daily time
summed over the ten sports. Exposure is daily hours multiplied by days since the previous assessment, with covariates as in Table 1.
Count-model rate-ratio intervals use expected information, with covariance multiplied by the Pearson dispersion 𝜙     b (1.76–1.89) for
quasi-Poisson intervals. The binary cloglog model uses 𝑌𝑖 = I(𝑊𝑖 > 0), direct Fisher scoring with step halving and
observed-information intervals. Intervals are not adjusted for multiple comparisons.



Raphson or Fisher scoring algorithms. This development was motivated by a study of the risk
of brain injury associated with sports activities in the ABCD study. The binary outcome model
is justified via underlying independent Poisson count processes over each treatment condition,
which lead to separate GLM’s for each treatment condition, with additive complementary log
probabilities. While the complementary log-log link for each GLM has a natural justification, the
link function specification is general. In particular, complementary log-log, log, and logit links
allow simple, attractive interpretations for the treatment effect, as conditional, or adjusted, rate
ratio, risk ratio, and odds ratio, respectively.
   We implemented the models and algorithms, under three usual options for the link function, in
an R package, maskcave. We studied the performance of the model and computational algorithms
via extensive simulations. The MLE asymptotics apply when the expected numbers of events
under each treatment conditions are moderate or large. The performance deteriorates, as expected,
when these numbers become small, or when the variation in exposure across individuals is small.
When exposure varies little between subjects, the data mainly inform the overall event rate, and
its division between treatment conditions is less well determined. As simulations show, a larger
sample size alone did not ensure good performance when treatment events were rare. In planning
a study, the first-order standard error can be computed from the planned sample size, exposure
distribution and assumed event rates, and is a useful guide together with the expected number of
treatment events. These features apply to both binary and count outcome models. For count data,

                              Masked causes and variable exposure                                  19
overdispersion made Poisson intervals too narrow, and Pearson scaling restored near-nominal
coverage except in settings with frequent boundary datasets. Already at 𝜙 = 1.5, below the
common rule-of-thumb threshold 𝜙ˆ > 2, Poisson coverage fell below the nominal level, whereas
the Pearson 𝜒2 test detected the overdispersion in every dataset and kept close to its nominal
5% level when 𝜙 = 1 (Section 4.3 and Supplementary Table S8). These results support testing
for overdispersion with the Pearson 𝜒2 test rather than relying on the cutoff 𝜙ˆ > 2, consistent
with Payne et al. (2018). Our simulations were limited to a gamma–Poisson data generating
mechanisms; care is needed when extending conclusions to other forms of overdispersion or
dependence.
   In terms of computational methods, EM, EMG and direct Fisher scoring led to identical
estimates in the simulation study and in the application. In our implementation, Fisher scoring
was about 10 times faster than EM and 8 times faster than EMG (EM with single Fisher scoring
step at M-steps). From poor starting values, all methods except count EM with a closed-form
M-step needed step halving, and with step halving all reached the same maximum. The EM
paradigm provides the expected numbers of events during each treatment condition, given the
observed data.
   Our application of the maskcave model to baseline ABCD data showed that greater reported
sports exposure was associated with higher risk of mTBI, after adjustment for potential demo-
graphic, child-, and family-level confounders. In the analysis of counts of concussions during
sports activities from Year 5 of ABCD study, we found that football and soccer had higher
concussion rates per hour of play than the other sports that children played. These effects were
statistically significant and clinically relevant, corresponding to about 2.5 times higher risk. These
analyses had limitations, many of them representative of any use of this model: Adjustment for
confounders in observational studies is subject to strong, unverifiable assumptions (Hernán &
Robins, 2020). In particular, we assumed a homogeneous treatment effect, that is, that covari-
ates had the same effect under both sport and non-sport conditions. The sports exposure and
the concussions are parent-reported and subject to recall error and bias. For the baseline ABCD
analysis, we assumed a common wake time of 16 hours/day for all children; using a different value
leads to numerically different risks, while leaving statistical significance essentially unchanged.
Finally, the model assumes that the event indicators for each treatment condition are independent,
given exposures and covariates. The ABCD study had thousands of participants and hundreds of
events, ensuring reliable inference. Other applications are bound by the envelope of the method,
as studied in the simulation section, and consistent with the behavior of standard Bernoulli and
Poisson GLMs.
   Several extensions of the maskcave model are currently under way. One way to account for
heterogeneity between subjects is to include subject-specific random effects. The EM algorithm
setup is particularly attractive here, since treating the causes of events as known leads to a
generalized linear mixed-effects model (Fitzmaurice et al., 2011). A second extension involves
applications to longitudinal data, such as those generated by the yearly visits in the ABCD study.
Within-subject correlation can be accounted for via random effects, as discussed above, or via
a GEE-type M-estimator, with robust variance estimation (Liang & Zeger, 1986; Zeger et al.,
1988).
   The maskcave model uses the missing data paradigm to solve a novel problem, with specific
applications to the ABCD study, but which it conceivably occurs in many other settings, including
large observational studies and surveys. Using variation in exposure across individuals is the
key piece that allows determination of treatment effects, and a novel addition to the statistical
armamentarium.

20                                  W. Meng, J. E. Max and F. Vaida
         Declaration of the use of generative AI and AI-assisted technologies
  During the preparation of this work the authors used Claude (Anthropic) in order to check
derivations and check simulation code. After using this tool the authors reviewed and edited the
content as necessary and take full responsibility for the content of the publication.


                                      Acknowledgement
   This work was supported by the Eunice Kennedy Shriver National Institute of Child Health and
Human Development grant R01HD105338 (Principal Investigator: Jeffrey E. Max). We thank the
ABCD participants and their families.
   Data used in the preparation of this article were obtained from the Adolescent Brain
Cognitive Development™ (ABCD) Study, held in the NIH Brain Development Cohorts
Data Sharing Platform. This is a multisite, longitudinal study designed to recruit more than
10,000 children aged 9–10 and follow them over 10 years into early adulthood. The ABCD
Study® is supported by the National Institutes of Health and additional federal partners
under award numbers U01DA041048, U01DA050989, U01DA051016, U01DA041022,
U01DA051018,        U01DA051037,         U01DA050987,        U01DA041174,        U01DA041106,
U01DA041117,        U01DA041028,         U01DA041134,        U01DA050988,        U01DA051039,
U01DA041156,        U01DA041025,         U01DA041120,        U01DA051038,        U01DA041148,
U01DA041093, U01DA041089, U24DA041123, U24DA041147. A full list of supporters
is available at https://abcdstudy.org/about/federal-partners/. ABCD Consortium
investigators designed and implemented the study and/or provided data but did not necessarily
participate in the analysis or writing of this report. This manuscript reflects the views of the
authors and may not reflect the opinions or views of the NIH or ABCD Consortium investigators.
The ABCD data repository grows and changes over time. The ABCD data used in this report
came from NBDC Digital Object Identifier (DOI) 10.82525/8f3w-5260 (ABCD Study, 2026).


                                   Supplementary material
  The Supplementary Material includes derivations of the score, information, expectation–
maximization updates and Louis’ formula for the binary model with 𝐾 treatment conditions
and three links, the effect of changing the total exposure, the information for the count model,
and additional simulation results for the binary and count models.


                                                  References
ABCD Study (2026). [dataset] Adolescent Brain Cognitive Development Study, Release 7.0. NIH Brain De-
  velopment Cohorts Data Sharing Platform, doi:10.82525/8f3w-5260. https://www.nbdc-datahub.org/
  abcd-release-7-0.
Adirim, T. A. & Cheng, T. L. (2003). Overview of injuries in the young athlete. Sports Medicine 33, 75–81.
Barch, D. M., Albaugh, M. D., Avenevoli, S., Chang, L., Clark, D. B., Glantz, M. D. et al. (2018). Demographic,
  physical and mental health assessments in the adolescent brain and cognitive development study: Rationale and
  description. Developmental Cognitive Neuroscience 32, 55–66.
Bates, D. M. & Pinheiro, J. C. (1998). Computational methods for multilevel modelling. Tech. Rep. BL0112140-
  980226-01TM, Bell Labs, Lucent Technologies.
Bengtsson, D., Svensson, J., Wiman, V., Stenling, A., Lundkvist, E. & Ivarsson, A. (2025). Health-related
  outcomes of youth sport participation: a systematic review and meta-analysis. International Journal of Behavioral
  Nutrition and Physical Activity 22, 89.
Cox, D. R. (1958). Some problems connected with statistical inference. The Annals of Mathematical Statistics 29,
  357–372.
Cox, D. R. (1983). Some remarks on overdispersion. Biometrika 70, 269–274.

                                    Masked causes and variable exposure                                             21
Craiu, R. V. & Duchesne, T. (2004). Inference based on the EM algorithm for the competing risks model with
   masked causes of failure. Biometrika 91, 543–558.
Craiu, R. V. & Lee, T. C. M. (2005). Model selection for the competing-risks model with and without masking.
   Technometrics 47, 457–467.
Craiu, R. V. & Reiser, B. (2006). Inference for the dependent competing risks model with masked causes of failure.
   Lifetime Data Analysis 12, 21–33.
Daniel, R., Zhang, J. & Farewell, D. (2021). Making apples from oranges: Comparing noncollapsible effect
   estimators and their standard errors after adjustment for different covariate sets. Biometrical Journal 63, 528–557.
Degtiar, I. & Rose, S. (2023). A review of generalizability and transportability. Annual Review of Statistics and Its
   Application 10, 501–524.
Dempster, A. P., Laird, N. M. & Rubin, D. B. (1977). Maximum likelihood from incomplete data via the EM
   algorithm. Journal of the Royal Statistical Society: Series B (Methodological) 39, 1–22.
Diggle, P. J. (2013). Statistical Analysis of Spatial and Spatio-Temporal Point Patterns. Boca Raton, FL: CRC Press,
   3rd ed.
Efron, B. (1975). Defining the curvature of a statistical problem (with applications to second order efficiency). The
   Annals of Statistics 3, 1189–1242.
Efron, B. & Hinkley, D. V. (1978). Assessing the accuracy of the maximum likelihood estimator: Observed versus
   expected Fisher information. Biometrika 65, 457–483.
Fitzmaurice, G. M., Laird, N. M. & Ware, J. H. (2011). Applied Longitudinal Analysis. Hoboken, NJ: John Wiley
   & Sons, 2nd ed.
Goetghebeur, E. & Ryan, L. (1995). Analysis of competing risks survival data when some failure types are missing.
   Biometrika 82, 821–833.
Graubard, B. I. & Korn, E. L. (1999). Predictive margins with survey data. Biometrics 55, 652–659.
Greenland, S., Robins, J. M. & Pearl, J. (1999). Confounding and collapsibility in causal inference. Statistical
   Science 14, 29–46.
Hernán, M. A. & Robins, J. M. (2020). Causal Inference: What If. Boca Raton: Chapman & Hall/CRC.
Hirano, K. & Imbens, G. W. (2004). The propensity score with continuous treatments. In Applied Bayesian Modeling
   and Causal Inference from Incomplete-Data Perspectives, A. Gelman & X.-L. Meng, eds. Chichester: Wiley, pp.
   73–84.
Imai, K. & van Dyk, D. A. (2004). Causal inference with general treatment regimes: Generalizing the propensity
   score. Journal of the American Statistical Association 99, 854–866.
Imbens, G. W. (2000). The role of the propensity score in estimating dose-response functions. Biometrika 87,
   706–710.
Imbens, G. W. & Rubin, D. B. (2015). Causal Inference for Statistics, Social, and Biomedical Sciences: An Introduc-
   tion. Cambridge University Press.
Jamshidian, M. & Jennrich, R. I. (1997). Acceleration of the EM algorithm by using quasi-Newton methods. Journal
   of the Royal Statistical Society: Series B (Methodological) 59, 569–587.
Lange, K. (1995). A gradient algorithm locally equivalent to the EM algorithm. J. R. Statist. Soc. B 57, 425–437.
Lange, K. (2013). Optimization, vol. 95 of Springer Texts in Statistics. New York: Springer, 2nd ed.
Lee, J. E., Pope, Z. & Gao, Z. (2018). The role of youth sports in promoting children’s physical activity and preventing
   pediatric obesity: A systematic review. Behavioral Medicine 44, 62–76.
Li, L. & Liu, J. (2013). The effect of pediatric traumatic brain injury on behavioral outcomes: a systematic review.
   Developmental Medicine and Child Neurology 55, 37–45.
Li, S., Hu, T., Wang, L., McMahan, C. S. & Tebbs, J. M. (2024). Regression analysis of group-tested current status
   data. Biometrika 111, 1047–1061.
Liang, K.-Y. & Zeger, S. L. (1986). Longitudinal data analysis using generalized linear models. Biometrika 73,
   13–22.
Lindsay, B. G. & Li, B. (1997). On second-order optimality of the observed Fisher information. The Annals of
   Statistics 25, 2172–2199.
Louis, T. A. (1982). Finding the observed information matrix when using the EM algorithm. Journal of the Royal
   Statistical Society: Series B (Methodological) 44, 226–233.
Marschner, I. C. (2010). Stable computation of maximum likelihood estimates in identity link Poisson regression.
   Journal of Computational and Graphical Statistics 19, 666–683.
Marschner, I. C. (2011). glm2: Fitting generalized linear models with convergence problems. The R Journal 3,
   12–15.
Max, J. E., Judd, N., Bigler, E. D., Wilde, E. A., Patterson, J. E., Edwards, T. M. et al. (2021). Three-month
   psychiatric outcome of pediatric mild traumatic brain injury: A controlled study. Journal of Neurotrauma 38,
   3341–3351.
Max, J. E., Wilde, E. A., Bigler, E. D., Thompson, W. K., MacLeod, M., Vasquez, A. C. et al. (2012). Neuroimaging
   correlates of novel psychiatric disorders after pediatric traumatic brain injury. Journal of the American Academy
   of Child & Adolescent Psychiatry 51, 1208–1217.
McCullagh, P. & Nelder, J. A. (1989). Generalized Linear Models. London: Chapman and Hall, 2nd ed.

22                                   W. Meng, J. E. Max and F. Vaida
McLachlan, G. J., Ng, S.-K. & Nguyen, H. D. (2022). EM algorithm. In Wiley StatsRef: Statistics Reference Online.
   John Wiley & Sons.
McMahan, C. S., Wang, L. & Tebbs, J. M. (2013). Regression analysis for current status data using the EM algorithm.
   Statistics in Medicine 32, 4452–4466.
Meng, W., Vaida, F., Dennis, E. L., Wilde, E. A., Jacobus, J., Yang, X. et al. (2025a). Association of sports and
   physical activity with mild traumatic brain injury and behavioral and neurocognitive function. Brain Injury , 1–10.
Meng, W., Vaida, F., Dennis, E. L., Wilde, E. A., Jacobus, J., Yang, X. et al. (2025b). Boys versus girls youth sports
   participation risk for mild traumatic brain injury and behavioral, physical health, and neurocognitive outcomes.
   Journal of Head Trauma Rehabilitation 40, 398–407.
Meng, W., Vaida, F., Dennis, E. L., Wilde, E. A., Jacobus, J., Yang, X. et al. (2025c). Differential effects of sport
   type on brain versus orthopedic injury and sports benefits in the Adolescent Brain Cognitive Development study.
   Brain Injury 39, 1274–1282.
Morris, T. P., White, I. R. & Crowther, M. J. (2019). Using simulation studies to evaluate statistical methods.
   Statistics in Medicine 38, 2074–2102.
Muller, C. J. & MacLehose, R. F. (2014). Estimating predicted probabilities from logistic regression: Different
   methods correspond to different target populations. International Journal of Epidemiology 43, 962–970.
Papke, L. E. & Wooldridge, J. M. (1996). Econometric methods for fractional response variables with an application
   to 401(k) plan participation rates. Journal of Applied Econometrics 11, 619–632.
Payne, E. H., Gebregziabher, M., Hardin, J. W., Ramakrishnan, V. & Egede, L. E. (2018). An empirical
   approach to determine a threshold for assessing overdispersion in Poisson and negative binomial models for count
   data. Communications in Statistics – Simulation and Computation 47, 1722–1738.
Petito, L. C. & Jewell, N. P. (2016). Misclassified group-tested current status data. Biometrika 103, 801–815.
Piegorsch, W. W. (1992). Complementary log regression for generalized linear models. The American Statistician
   46, 94–99.
Pinheiro, J. C. & Bates, D. M. (2000). Mixed-Effects Models in S and S-PLUS. New York: Springer.
Prentice, R. L. & Gloeckler, L. A. (1978). Regression analysis of grouped survival data with application to breast
   cancer data. Biometrics 34, 57–67.
Prentice, R. L. & Mason, M. W. (1986). On the application of linear relative risk regression models. Biometrics 42,
   109–120.
Proust-Lima, C., Philipps, V. & Liquet, B. (2017). Estimation of extended mixed models using latent classes and
   latent processes: The R package lcmm. Journal of Statistical Software 78, 1–56.
Richardson, D. B. (2008). A simple approach for fitting linear relative rate models in SAS. American Journal of
   Epidemiology 168, 1333–1338.
Rosenbaum, P. R. & Rubin, D. B. (1983). The central role of the propensity score in observational studies for causal
   effects. Biometrika 70, 41–55.
Shull, E. R., Dowda, M., Saunders, R. P., McIver, K. & Pate, R. R. (2020). Sport participation, physical activity
   and sedentary behavior in the transition from middle school to high school. Journal of Science and Medicine in
   Sport 23, 385–389.
Snowden, J. M., Rose, S. & Mortimer, K. M. (2011). Implementation of G-computation on a simulated data set:
   Demonstration of a causal inference technique. American Journal of Epidemiology 173, 731–738.
Terza, J. V. (1985). A Tobit-type estimator for the censored Poisson regression model. Economics Letters 18,
   361–365.
Vaida, F. (2005). Parameter convergence for EM and MM algorithms. Statistica Sinica 15, 831–840.
Vardi, Y., Shepp, L. A. & Kaufman, L. (1985). A statistical model for positron emission tomography. Journal of the
   American Statistical Association 80, 8–20.
Ver Hoef, J. M. & Boveng, P. L. (2007). Quasi-Poisson vs. negative binomial regression: how should we model
   overdispersed count data? Ecology 88, 2766–2772.
Wacholder, S. (1986). Binomial regression in GLIM: Estimating risk ratios and risk differences. American Journal
   of Epidemiology 123, 174–184.
Wedderburn, R. W. M. (1974). Quasi-likelihood functions, generalized linear models, and the Gauss–Newton
   method. Biometrika 61, 439–447.
Wu, C. F. J. (1983). On the convergence properties of the EM algorithm. The Annals of Statistics 11, 95–103.
Zeger, S. L., Liang, K.-Y. & Albert, P. S. (1988). Models for longitudinal data: A generalized estimating equation
   approach. Biometrics 44, 1049–1060.
Zhang, J. & Yu, K. F. (1998). What’s the relative risk? a method of correcting the odds ratio in cohort studies of
   common outcomes. Journal of the American Medical Association 280, 1690–1691.

  Supplementary material for “Modeling Risks with Masked
             Causes and Variable Exposure”
            By WENJING MENG1 , JEFFREY E. MAX2 AND FLORIN VAIDA1,∗
                         1 Division of Biostatistics and Bioinformatics,

          Herbert Wertheim School of Public Health and Human Longevity Science,
  University of California San Diego, 9500 Gilman Drive, La Jolla, California 92093, U.S.A.
                2 Department of Psychiatry, University of California San Diego,

                     9500 Gilman Drive, La Jolla, California 92093, U.S.A.
           w2meng@ucsd.edu jmax@health.ucsd.edu fvaida@health.ucsd.edu
                                     ∗ Corresponding author.


                                    S1. Proofs and methods
  The derivations below are for the 𝐾 treatment conditions setup (section 2.4), with the two-
conditions setup 𝐾 = 2 as a particular case. For individuals 𝑖 = 1, . . . , 𝑁 we measure independent
variables 𝑌𝑖 , with exposures ℎ 𝑘𝑖 corresponding to treatment conditions 𝑘 = 0, 1, . . . , 𝐾 − 1, with
𝑘 = 0 as the control condition, and covariates x𝑖 . The exposures must not overlap. 𝑌𝑘𝑖 are inde-
pendent binary latent (missing) outcomes during exposure to condition 𝑘, with 𝜋 𝑘𝑖 = 𝑃(𝑌𝑘𝑖 = 1),
and
               𝑔(𝜋 𝑘𝑖 ) = 𝜂 𝑘𝑖 = log ℎ 𝑘𝑖 + 𝜷⊤ x 𝑘𝑖 ,             𝜷 = (𝛼0 , 𝛼1 , . . . , 𝛼𝐾 −1 , 𝜸 ⊤ ) ⊤ ,
where x0𝑖 = (1, 0, . . . , 0, x⊤  ⊤
                               𝑖 )Î and, for 𝑘 ≥ 1, x 𝑘𝑖 has ones in the positions of 𝛼0 and 𝛼 𝑘 . We have
                                     −1
𝑌𝑖 = max 𝑘 𝑌𝑘𝑖 and 1 − 𝜋𝑖 = 𝐾       𝑘=0 (1 − 𝜋 𝑘𝑖 ). Without loss of generality, we will assume ℎ 𝑘𝑖 > 0,
to avoid unnecessary notation. Zero-exposure terms ℎ 𝑘𝑖 = 0 are in reality ignored. In the notation
of section 2.2, let 𝐺 = 𝑔 −1 be the inverse link, 𝑣(𝜋) = 𝜋(1 − 𝜋) the Bernoulli variance function,
and 𝑤 𝑘𝑖 = 𝐺 ′ (𝜂 𝑘𝑖 )/𝑣(𝜋 𝑘𝑖 ). Define 𝑤 ′𝑘𝑖 = 𝜕𝑤 𝑘𝑖 /𝜕𝜂 𝑘𝑖 , 𝑣 𝑘𝑖 = 𝑣(𝜋 𝑘𝑖 ) and 𝑣 𝑖 = 𝑣(𝜋𝑖 ).

                            S1.1.    Direct calculation of maximum likelihood
  Let
                            𝐺 ′ (𝜂 𝑘𝑖 )                               𝜕𝑒 𝑘𝑖
                   𝑒 𝑘𝑖 =               = 𝜋 𝑘𝑖 𝑤 𝑘𝑖 ,        𝑓 𝑘𝑖 =         = 𝑣 𝑘𝑖 𝑤 2𝑘𝑖 + 𝜋 𝑘𝑖 𝑤 ′𝑘𝑖 ,
                            1 − 𝜋 𝑘𝑖                                  𝜕𝜂 𝑘𝑖

                                        𝐾
                                        ∑︁−1                           𝐾
                                                                       ∑︁−1
                                 d𝑖 =          𝑒 𝑘𝑖 x 𝑘𝑖 ,   𝑀𝑖 =             𝑓 𝑘𝑖 x 𝑘𝑖 x⊤𝑘𝑖 .
                                        𝑘=0                            𝑘=0
                             Î
Differentiating 1 − 𝜋𝑖 =         𝑘 (1 − 𝜋 𝑘𝑖 ) gives
                                     𝜕𝜋𝑖                              𝜕d𝑖
                                         = (1 − 𝜋𝑖 )d𝑖 ,                   = 𝑀𝑖 .
                                     𝜕𝜷                               𝜕 𝜷⊤
The score function corresponding to log-likelihood (2) is
                                             𝑁                         𝑁
                                            ∑︁ 𝑌𝑖 − 𝜋𝑖 𝜕𝜋𝑖            ∑︁ 𝑌𝑖 − 𝜋𝑖
                                  𝑠( 𝜷) =                         =                    d𝑖 .                  (S1.1)
                                              𝑖=1
                                                        𝑣𝑖   𝜕𝜷       𝑖=1
                                                                               𝜋𝑖

2                                    W. Meng, J. E. Max and F. Vaida
The observed information and, since E(𝑌𝑖 ) = 𝜋𝑖 , the expected information are
                                    𝑁
                                       (                                   )
                                   ∑︁    𝑌𝑖 (1 − 𝜋𝑖 )         𝑌  −   𝜋
                                                      d𝑖 d⊤
                                                               𝑖       𝑖
                       𝐽 ( 𝜷; Y) =              2         𝑖 −            𝑀𝑖 ,                                          (S1.2)
                                   𝑖=1
                                              𝜋 𝑖
                                                                 𝜋 𝑖
                                            𝑁
                                           ∑︁ 1 − 𝜋𝑖
                                𝐼 ( 𝜷) =                   d𝑖 d⊤
                                                               𝑖 .                                                     (S1.3)
                                           𝑖=1
                                                   𝜋𝑖

Put 𝑢 𝑘𝑖 = 𝑒 𝑘𝑖 /𝜋𝑖 and x𝐵𝑖 =
                                Í                                                    ⊤       ⊤
                                    𝑘 𝑢 𝑘𝑖 x 𝑘𝑖 = d𝑖 /𝜋𝑖 . Let X𝐵 and X 𝑘 have rows x𝐵𝑖 and x 𝑘𝑖 , respectively,
and 𝐷 𝐵 = diag{𝑣 𝑖 }. Then
                        ⊤                          ⊤
               𝑠( 𝜷) = X𝐵 (Y − 𝝅),       𝐼 ( 𝜷) = X𝐵 𝐷 𝐵 X𝐵 ,
                                                   ∑︁
                         ⊤
            𝐽 ( 𝜷; Y) = X𝐵 diag{𝑌𝑖 (1 − 𝜋𝑖 )}X𝐵 −     X⊤𝑘 diag{(𝑌𝑖 − 𝜋𝑖 ) 𝑓 𝑘𝑖 /𝜋𝑖 }X 𝑘 ,                              (S1.4)
                                                                𝑘
                                                                            ∑︁
                         ⊤
          𝑅 𝐽 ( 𝜷; Y) = X𝐵 diag{(𝑌𝑖 − 𝜋𝑖 ) (1 − 𝜋𝑖 )}X𝐵 −                        X⊤𝑘 diag{(𝑌𝑖 − 𝜋𝑖 ) 𝑓 𝑘𝑖 /𝜋𝑖 }X 𝑘 ,
                                                                            𝑘

where 𝐽 = 𝐼 + 𝑅 𝐽 and E(𝑅 𝐽 ) = 0. A Fisher scoring algorithm updates 𝜷 → 𝜷 + 𝜖 𝐼 ( 𝜷) −1 𝑠( 𝜷).
   Table S1 gives 𝑒 𝑘𝑖 and 𝑓 𝑘𝑖 for three commonly-used links. Under the complementary log-
                                  Í 𝑘𝑖 ) = − log(1 − 𝜋 𝑘𝑖 ), the mean of the latent Poisson count, and
log link, 𝑒 𝑘𝑖 = 𝑓 𝑘𝑖 = 𝜇 𝑘𝑖 = exp(𝜂
𝜋𝑖 = 1 − exp(−𝜇𝑖 ) with 𝜇𝑖 = 𝑘 𝜇 𝑘𝑖 . Under the log link, 𝑒 𝑘𝑖 = 𝜋 𝑘𝑖 /(1 − 𝜋 𝑘𝑖 ) and 𝑓 𝑘𝑖 = 𝜋 𝑘𝑖 /(1 −
𝜋 𝑘𝑖 ) 2 . Under the logit link, 𝑒 𝑘𝑖 = 𝜋 𝑘𝑖 and 𝑓 𝑘𝑖 = 𝜋 𝑘𝑖 (1 − 𝜋 𝑘𝑖 ). The complete-data observed
                                                                                                 Î and
expected information then coincide, but the observed-data ones do not: since 𝜋𝑖 = 1 − 𝑘 (1 −
𝜋 𝑘𝑖 ), logit(𝜋𝑖 ) is not linear in 𝜷, and 𝑅 𝐽 is not zero unless each subject is exposed to a single
condition. With 𝐾 = 2, (S1.1) and (S1.3) reduce to (9) and (10) of the main paper.

Table S1. Coefficients for the observed-data score and information.
                     Link                                            𝑒 𝑘𝑖                       𝑓 𝑘𝑖
                     Complementary log-log                         𝜇 𝑘𝑖                        𝜇 𝑘𝑖
                     Log                                    𝜋 𝑘𝑖 /(1 − 𝜋 𝑘𝑖 )           𝜋 𝑘𝑖 /(1 − 𝜋 𝑘𝑖 ) 2
                     Logit                                         𝜋 𝑘𝑖                  𝜋 𝑘𝑖 (1 − 𝜋 𝑘𝑖 )


                                        S1.2. EM algorithm
    Given latent variables 𝑌𝑘𝑖 , the complete-data score can be written as
                                                                                 𝑁
                                                                                ∑︁
                                        𝑠 𝑐 ( 𝜷; Y0 , . . . , Y𝐾 −1 ) =               𝑠𝑖 ,
                                                                                𝑖=1

where
                                                  𝐾
                                                  ∑︁−1
                                           𝑠𝑖 =          (𝑌𝑘𝑖 − 𝜋 𝑘𝑖 )𝑤 𝑘𝑖 x 𝑘𝑖 .                                      (S1.5)
                                                  𝑘=0

                                              Supplementary material                                      3
  The complete-data observed information is
                                                    𝜕𝑠 𝑐       ∑︁
                   𝐽𝑐 ( 𝜷; Y0 , . . . , Y𝐾 −1 ) = −        =       𝐽𝑖 ,
                                                    𝜕 𝜷⊤         𝑖
                                                   ∑︁
                                              𝐽𝑖 =    {𝑣 𝑘𝑖 𝑤 2𝑘𝑖 − (𝑌𝑘𝑖 − 𝜋 𝑘𝑖 )𝑤 ′𝑘𝑖 }x 𝑘𝑖 x⊤𝑘𝑖 ,   (S1.6)
                                                     𝑘
                                                    ∑︁
                                       𝐼𝑐 ( 𝜷) =          𝑣 𝑘𝑖 𝑤 2𝑘𝑖 x 𝑘𝑖 x⊤𝑘𝑖 .
                                                    𝑘,𝑖

The complete-data expected information does not include the terms with factors (𝑌𝑘𝑖 − 𝜋 𝑘𝑖 ), since
their expectation is 0.
    The EM algorithm alternates E- and M-steps. At iteration 𝑡, given current value 𝜷 (𝑡 ) = 𝜷,  ˜ E-step
                                                           ˜                 ˜                          ˜
amounts to computing conditional expectations 𝑌𝑘𝑖 = E(𝑌𝑘𝑖 |𝑌𝑖 , 𝜷) = 𝑌𝑖 𝜋˜ 𝑘𝑖 /𝜋˜ 𝑖 , where 𝜋˜ 𝑖 = 𝜋𝑖 ( 𝜷),
               ˜
𝜋˜ 𝑘𝑖 = 𝜋 𝑘𝑖 ( 𝜷), 𝑘 = 0, . . . , 𝐾 − 1; this holds because 𝑌𝑘𝑖 = 1 implies 𝑌𝑖 = 1.
    The M-step maximizes
                                         ∑︁
                           𝑄( 𝜷| 𝜷)˜ =       {𝑌˜𝑘𝑖 log 𝜋 𝑘𝑖 + (1 − 𝑌˜𝑘𝑖 ) log(1 − 𝜋 𝑘𝑖 )}.
                                        𝑘,𝑖

This is a Bernoulli quasi-log-likelihood for fractional responses 𝑌˜𝑘𝑖 . With these held fixed, quasi-
Fisher scoring and Newton–Raphson use, respectively,
                      𝜷 → 𝜷 + 𝜖 𝐼𝑐 ( 𝜷) −1 𝑠 𝑐 ( 𝜷; Ỹ0 , . . . , Ỹ𝐾 −1 ),
                      𝜷 → 𝜷 + 𝜖 𝐽𝑐 ( 𝜷; Ỹ0 , . . . , Ỹ𝐾 −1 ) −1 𝑠 𝑐 ( 𝜷; Ỹ0 , . . . , Ỹ𝐾 −1 ).
Step halving on 𝑄 is used when necessary. Iteration to convergence gives the full M-step; one
Fisher scoring update gives EMG.
  For the complementary log-log, log and logit links, the derivative of the inverse link and the
weights are given in Table S2. Substituting these weights into 𝑠 𝑐 , 𝐽𝑐 and 𝐼 𝑐 , with 𝑌˜𝑘𝑖 in place of
𝑌𝑘𝑖 , gives the M-step for each link.

Table S2. Derivative of the inverse link and weights of the M-step for three links.
        Link function                𝐺 ′ (𝜂 𝑘𝑖 )      𝑤 𝑘𝑖               𝑤 ′𝑘𝑖
        Complementary log-log 𝜇 𝑘𝑖 (1 − 𝜋 𝑘𝑖 ) 𝜇 𝑘𝑖 /𝜋 𝑘𝑖 𝜇 𝑘𝑖 /𝜋 𝑘𝑖 − 𝜇2𝑘𝑖 (1 − 𝜋 𝑘𝑖 )/𝜋 2𝑘𝑖
        Log                             𝜋 𝑘𝑖       1/(1 − 𝜋 𝑘𝑖 )  𝜋 𝑘𝑖 /(1 − 𝜋 𝑘𝑖 ) 2
        Logit                     𝜋 𝑘𝑖 (1 − 𝜋 𝑘𝑖 )      1                 0

   Each log-link update must keep 𝜂 𝑘𝑖 < 0, that is 𝜋 𝑘𝑖 < 1, for all positive exposures. Since logit
is the canonical link of the Bernoulli GLM, the observed and expected complete-data information
coincide, so Newton–Raphson and quasi-Fisher scoring M-steps are identical.

                            S1.3. EM algorithm, variance calculations
    Upon convergence of EM algorithm, asymptotic variance estimates for Var( 𝜷)     ˆ are Var(
                                                                                           c 𝜷)ˆ =
    ˆ
𝐼 ( 𝜷) −1     c 𝜷)
          and Var( ˆ = 𝐽 ( 𝜷)
                           ˆ , where 𝐽 ( 𝜷), 𝐼 ( 𝜷) are the observed and expected information based
                              −1

4                                   W. Meng, J. E. Max and F. Vaida
on Y. Expected information (7) can be derived as follows:
                                𝐼 ( 𝜷) = Var{E(𝑠 𝑐 ( 𝜷; Y0 , . . . , Y𝐾 −1 ) | Y)}
                                              𝑁
                                                         !
                                             ∑︁
                                       = Var     𝑌𝑖 x𝐵𝑖
                                                     𝑖=1
                                             𝑁
                                            ∑︁
                                                              ⊤
                                        =          𝑣(𝜋𝑖 )x𝐵𝑖 x𝐵𝑖
                                             𝑖=1
                                           ⊤
                                        = X𝐵 𝐷 𝐵 X𝐵 .
  Observed information is computed using Louis’ formula (8), or in the more general form, i.e.,
           ˆ
not at 𝜷 = 𝜷,
        𝐽 ( 𝜷; Y) = E[𝐽𝑐 ( 𝜷; Y0 , . . . , Y𝐾 −1 )|Y, 𝜷] − Var(𝑠 𝑐 ( 𝜷; Y0 , . . . , Y𝐾 −1 )|Y, 𝜷).          (S1.7)
Since 𝐽𝑐 , 𝑠 𝑐 are sum of independent components, we have that
                                                                  𝑁
                                                                 ∑︁
                                              𝐽 ( 𝜷; Y) =              ( 𝐽˜𝑖 − 𝑅˜𝑖 ),
                                                                 𝑖=1
                        ˜ 𝑅˜𝑖 = Var(𝑠𝑖 |𝑌𝑖 , 𝜷),
where 𝐽˜𝑖 = E(𝐽𝑖 |𝑌𝑖 , 𝜷),                        ˜ computed at 𝜷˜ = 𝜷. Given that 𝑠𝑖 , 𝐽𝑖 in (S1.5, S1.6)
are linear in (𝑌0𝑖 , . . . , 𝑌𝐾 −1,𝑖 ), the computation above only requires the first two conditional
moments of (𝑌0𝑖 , . . . , 𝑌𝐾 −1,𝑖 ), namely
                                                                                              
                              ˜      ˜     𝑌𝑖 𝜋˜ 𝑘𝑖                   ˜    𝑌𝑖 𝜋˜ 𝑘𝑖      𝜋˜ 𝑘𝑖
             E(𝑌𝑘𝑖 | 𝑌𝑖 , 𝜷) = 𝑌𝑘𝑖 =                ,  Var(𝑌𝑘𝑖 | 𝑌𝑖 , 𝜷) =            1−         ,
                                             𝜋˜ 𝑖                            𝜋˜ 𝑖         𝜋˜ 𝑖

                                               ˜ = − 𝑌𝑖 𝜋˜ 𝑘𝑖 𝜋˜ 𝑙𝑖 (1 − 𝜋˜ 𝑖 )
                          Cov(𝑌𝑘𝑖 , 𝑌𝑙𝑖 | 𝑌𝑖 , 𝜷)                                               (𝑘 ≠ 𝑙).
                                                                 𝜋˜ 𝑖2
It follows that, at 𝜷˜ = 𝜷,
                                              𝑁 n ∑︁
                                             ∑︁                                  ∑︁                     o
                            𝐽 ( 𝜷; Y) =                       𝑗 𝑘𝑖 x 𝑘𝑖 x⊤𝑘𝑖 +          𝑗 𝑘𝑙,𝑖 x 𝑘𝑖 x𝑙𝑖⊤ ,
                                             𝑖=1        𝑘                        𝑘≠𝑙

with
                                             𝑌 𝜋                         𝑌𝑖 𝜋 𝑘𝑖     𝜋 𝑘𝑖  2
                       𝑗 𝑘𝑖 = 𝑣 𝑘𝑖 𝑤 2𝑘𝑖 −                  − 𝜋 𝑘𝑖 𝑤 ′𝑘𝑖 −
                                                   𝑖 𝑘𝑖
                                                                                     1−       𝑤 𝑘𝑖 ,
                                                   𝜋𝑖                        𝜋𝑖         𝜋𝑖

                                                    𝑌𝑖 𝜋 𝑘𝑖 𝜋𝑙𝑖 (1 − 𝜋𝑖 )
                                        𝑗 𝑘𝑙,𝑖 =                          𝑤 𝑘𝑖 𝑤 𝑙𝑖 .
                                                             𝜋𝑖2
With 𝑒 𝑘𝑖 = 𝜋 𝑘𝑖 𝑤 𝑘𝑖 and 𝑓 𝑘𝑖 = 𝑣 𝑘𝑖 𝑤 2𝑘𝑖 + 𝜋 𝑘𝑖 𝑤 ′𝑘𝑖 , these are the coefficients of (S1.2): 𝑗 𝑘𝑖 = 𝑌𝑖 (1 −
𝜋𝑖 )𝑢 2𝑘𝑖 − (𝑌𝑖 − 𝜋𝑖 ) 𝑓 𝑘𝑖 /𝜋𝑖 and 𝑗 𝑘𝑙,𝑖 = 𝑌𝑖 (1 − 𝜋𝑖 )𝑢 𝑘𝑖 𝑢 𝑙𝑖 , so the two derivations agree.
𝐾 = 2 case.
                                   𝑁
                                  ∑︁
                                         𝑗0𝑖 x0𝑖 x⊤              ⊤                 ⊤         ⊤
                                     
                    𝐽 ( 𝜷; Y) =                   0𝑖 + 𝑗 1𝑖 x1𝑖 x1𝑖 + 𝑗 01,𝑖 (x0𝑖 x1𝑖 + x1𝑖 x0𝑖 ) ,          (S1.8)
                                  𝑖=1

                                            Supplementary material                                        5
with
                                                                                         ′ 
                                                       (1 − 𝜋0𝑖 )𝜋1𝑖 2                  𝑤 0𝑖
                        𝑗0𝑖 = 𝑣 𝑖 𝑢 20𝑖 − (𝑌𝑖 − 𝜋𝑖 )                    · 𝑢 0𝑖 + 𝑢 0𝑖 ·
                                                            𝜋0𝑖                         𝑤 0𝑖
                                                                                         ′ 
                                                       (1 − 𝜋1𝑖 )𝜋0𝑖 2                  𝑤
                        𝑗1𝑖 = 𝑣 𝑖 𝑢 21𝑖 − (𝑌𝑖 − 𝜋𝑖 )                    · 𝑢 1𝑖 + 𝑢 1𝑖 · 1𝑖
                                                            𝜋1𝑖                         𝑤 1𝑖
                      𝑗01,𝑖 = 𝑣 𝑖 𝑢 0𝑖 𝑢 1𝑖 + (𝑌𝑖 − 𝜋𝑖 ) (1 − 𝜋𝑖 )𝑢 0𝑖 𝑢 1𝑖
and 𝑗01,𝑖 = 𝑗10,𝑖 in the notation above.

                      S1.4. Derivations for the relative exposure slope 𝜌
Changing the assumed total exposure: complementary log-log link By Theorem 1 of the main
paper, the event probabilities 𝜋𝑖 , and hence the likelihood, depend on 𝛼0 , 𝛼1 and ℎ only through
log ℎ + 𝛼0 and 𝜌. For another total ℎ′ , the change of parameters
                    𝛼0′ = 𝛼0 + log(ℎ/ℎ′ ),                 𝛼1′ = log(1 + ℎ′ 𝜌),      𝜸 ′ = 𝜸,        (S1.9)
keeps log ℎ + 𝛼0 and 𝜌 fixed, and therefore every 𝜋𝑖 and the likelihood. It requires ℎ1𝑖 ≤ ℎ′ for
every subject, so that the control exposures ℎ′ − ℎ1𝑖 are nonnegative, and 1 + ℎ′ 𝜌 > 0, so that 𝛼1′
is defined. The rate ratio becomes exp(𝛼1′ ) = 1 + ℎ′ 𝜌.
   The likelihoods agree on their common parameter space. The fitted probabilities and AIC are
unchanged if the maximizer over the larger space lies in that common space; separate expected
counts under treatment and control may change.
Changing the assumed total exposure: log and logit links Under the log link, 𝜋 𝑘𝑖 = exp(𝜂 𝑘𝑖 );
under the logit link, 𝜋 𝑘𝑖 /(1 − 𝜋 𝑘𝑖 ) = exp(𝜂 𝑘𝑖 ), with 𝜆 𝑘𝑖 = exp(𝛼0 + 𝑘𝛼1 + 𝜸 ⊤ x𝑖 ), 𝑘 = 0, 1,
exp(𝜂0𝑖 ) = (ℎ − ℎ1𝑖 )𝜆 0𝑖 and exp(𝜂1𝑖 ) = ℎ1𝑖 𝜆1𝑖 . At a fixed covariate value, the probability of
no event, 1 − 𝜋𝑖 = (1 − 𝜋0𝑖 ) (1 − 𝜋1𝑖 ), is then
                           1 − 𝜋𝑖 = {1 − (ℎ − ℎ1𝑖 )𝜆 0𝑖 }(1 − ℎ1𝑖 𝜆1𝑖 )              (log)
                                  −1
                      (1 − 𝜋𝑖 )        = {1 + (ℎ − ℎ1𝑖 )𝜆 0𝑖 }(1 + ℎ1𝑖 𝜆1𝑖 )         (logit)       (S1.10)
Both expressions are quadratic in ℎ1𝑖 . Under the complementary log-log link, − log(1 − 𝜋𝑖 ) =
ℎ𝜆0𝑖 (1 + ℎ1𝑖 𝜌) is linear in ℎ1𝑖 and depends on ℎ only through ℎ𝜆 0𝑖 and 𝜌.
   For the log and logit links, suppose that two sets of coefficients, at totals ℎ and ℎ′ , give
the same event probabilities for every treatment exposure in an interval of positive length. The
corresponding quadratics in (S1.10) must then have the same roots and coefficients. Under the log
link, assume ℎ𝜆 0𝑖 < 1, so that the unique positive root is 1/𝜆1𝑖 . Under the logit link, the unique
negative root is −1/𝜆1𝑖 . In either case, this identifies 𝜆 1𝑖 . The quadratic coefficient, −𝜆 0𝑖 𝜆1𝑖 , then
identifies 𝜆0𝑖 , and the constant term, 1 − ℎ𝜆 0𝑖 or 1 + ℎ𝜆 0𝑖 , identifies ℎ. Thus ℎ′ = ℎ: under these
conditions, changing the coefficients cannot preserve the entire exposure–probability curve at a
different total exposure.
   The two fits can still be close at the observed exposures. When (ℎ − ℎ1𝑖 )𝜆0𝑖 and ℎ1𝑖 𝜆1𝑖 are
small, all three links give approximately
                            𝜋𝑖 ≈ (ℎ − ℎ1𝑖 )𝜆 0𝑖 + ℎ1𝑖 𝜆1𝑖 = ℎ𝜆0𝑖 (1 + ℎ1𝑖 𝜌),
so when events are rare, the log and logit fits change little with ℎ.

6                               W. Meng, J. E. Max and F. Vaida
                                    S1.5. Count outcome
Expected information via the E-step
  The following derivation proves equation (15) in Section 3.1 of the main paper.
                                𝐼 ( 𝜷) = Var{E[𝑠 𝑐 ( 𝜷; W0 , W1 )|W]}
                                              𝑁
                                                         !
                                             ∑︁
                                       = Var     𝑊𝑖 x𝐶𝑖
                                                  𝑖=1
                                             𝑁
                                            ∑︁
                                                         ⊤
                                        =        𝜇𝑖 x𝐶𝑖 x𝐶𝑖
                                          𝑖=1
                                            ⊤
                                        = X𝐶  𝐷 𝐶 X𝐶 ,

Score and expected information of the observed-data log-likelihood
  The following derivations give the score and expected information in Section 3.2 of the main
paper.
                                      𝜕ℓ( 𝜷; W)
                          𝑠( 𝜷; W) =
                                          𝜕𝜷
                                      ∑︁ 𝜕ℓ( 𝜷; W) 𝜕𝜇𝑖 𝜕𝜇 𝑘𝑖 𝜕𝜂 𝑘𝑖
                                    =              ·          ·       ·
                                      𝑘,𝑖
                                             𝜕𝜇𝑖      𝜕𝜇 𝑘𝑖 𝜕𝜂 𝑘𝑖 𝜕 𝜷
                                      ∑︁ 𝑊𝑖 − 𝜇𝑖
                                    =            · 𝐺 ′ (𝜂 𝑘𝑖 ) · x 𝑘𝑖
                                      𝑘,𝑖
                                             𝜇 𝑖

                                         𝑁
                                        ∑︁
                                    =     (𝑊𝑖 − 𝜇𝑖 )x𝐶𝑖
                                      𝑖=1
                                        ⊤
                                    = X𝐶  (W − 𝝁)
where 𝝁 = (𝜇1 , . . . , 𝜇 𝑁 ) ⊤ .
  The expected information is
                                                                     
                                                      𝜕𝑠( 𝜷; W)
                                        𝐼 ( 𝜷) = E −
                                                        𝜕 𝜷⊤
                                                  𝑁
                                                 ∑︁     𝜕𝜇𝑖
                                               =     x𝐶𝑖 ⊤
                                                 𝑖=1
                                                        𝜕 𝜷
                                                   𝑁
                                                  ∑︁
                                                                 ⊤
                                             =           𝜇𝑖 x𝐶𝑖 x𝐶𝑖
                                                   𝑖=1
                                                ⊤
                                             = X𝐶 𝐷 𝐶 X𝐶 ,
which is identical to (15).

Observed information via Louis’ formula
  Given 𝑊𝑖 , the count 𝑊0𝑖 is binomial with 𝑊𝑖 trials and probability 𝑝 0𝑖 = 𝜇0𝑖 /𝜇𝑖 , and 𝑊1𝑖 =
𝑊𝑖 − 𝑊0𝑖 . With 𝑝 1𝑖 = 𝜇1𝑖 /𝜇𝑖 ,
              Var(𝑊0𝑖 | 𝑊𝑖 ) = Var(𝑊1𝑖 | 𝑊𝑖 ) = − Cov(𝑊0𝑖 , 𝑊1𝑖 | 𝑊𝑖 ) = 𝑊𝑖 𝑝 0𝑖 𝑝 1𝑖 .

                                          Supplementary material                                         7
The conditional covariance of the complete-data score (12) is therefore
                                   𝑁
                                  ∑︁
                 Var(𝑠 𝑐 | W) =         𝑊𝑖 𝑝 0𝑖 𝑝 1𝑖 (𝑤 0𝑖 x0𝑖 − 𝑤 1𝑖 x1𝑖 ) (𝑤 0𝑖 x0𝑖 − 𝑤 1𝑖 x1𝑖 ) ⊤ .
                                  𝑖=1

The complete-data observed information is 𝐽𝑐 = 𝑘,𝑖 {𝜇 𝑘𝑖 𝑤 2𝑘𝑖 − (𝑊 𝑘𝑖 − 𝜇 𝑘𝑖 )𝑤 ′𝑘𝑖 }x 𝑘𝑖 x⊤𝑘𝑖 , where
                                                       Í
𝑤 ′𝑘𝑖 = 𝜕𝑤 𝑘𝑖 /𝜕𝜂 𝑘𝑖 . Its conditional expectation replaces 𝑊 𝑘𝑖 by 𝑊˜ 𝑘𝑖 = 𝑝 𝑘𝑖 𝑊𝑖 . Louis’ formula, in
the form (S1.7) of Section S1.3, gives
                                 𝐽 ( 𝜷; W) = E(𝐽𝑐 | W) − Var(𝑠 𝑐 | W).
For the log link, 𝑤 𝑘𝑖 = 1 and 𝑤 ′𝑘𝑖 = 0, so
                         𝑁
                            (                                                                   )
                       ∑︁                                    𝜇   𝜇
                                                               0𝑖 1𝑖
          𝐽 ( 𝜷; W) =         𝜇0𝑖 x0𝑖 x⊤             ⊤
                                       0𝑖 + 𝜇1𝑖 x1𝑖 x1𝑖 − 𝑊𝑖      2
                                                                     (x1𝑖 − x0𝑖 ) (x1𝑖 − x0𝑖 ) ⊤ .
                        𝑖=1
                                                                𝜇 𝑖

Because x1𝑖 − x0𝑖 = (0, 1, 0⊤ ) ⊤ , the last term changes only the diagonal element for 𝛼1 . Since
                                                              ˆ −1 is an alternative estimator of
E(𝑊𝑖 ) = 𝜇𝑖 , E{𝐽 ( 𝜷; W)} = 𝐼 ( 𝜷) in (15). The inverse 𝐽 ( 𝜷)
     ˆ
Var( 𝜷).


                                        S2. Simulations
                                      S2.1. Binary outcome
   Table S3 gives EMG results under the complementary log-log link for the 72 settings of
Section 4.1 of the main paper. Performance measures use valid fits as defined there, with the same
criteria applied separately to each link.
                   ˆ −1 and 𝐽 ( 𝜷)
Comparison of 𝐼 ( 𝜷)            ˆ −1 as variance estimators
   Table S4 compares standard errors and Wald coverage for 𝛼1 using observed and expected
information at the same EMG estimates. The two approaches gave similar results in the 37 settings
with at least 10 expected events during treatment exposure: median standard errors differed by at
most 1.2% and coverage by at most 0.3 percentage points. With fewer events, expected information
gave mean standard errors up to 31% smaller and coverage up to 3.7 percentage points lower,
in the context of poor statistical performance: For example, under Beta(1, 30) exposure with
𝑁 = 1,000, 𝑝 = 1% and 𝑅 = 1, coverage was 73.0% with observed information and 69.3% with
expected information.

Different links
   Table S5 gives direct Fisher scoring results under the logit and log links for the same datasets,
generated under the complementary log-log model. Boundary maxima were classified separately
under each link. For the log link, infeasible starting values were adjusted by lowering 𝛼0 until the
largest linear predictor was −0.1.
   The three links gave similar estimates with few events during treatment exposure. Under the
logit and log links, however, 𝛼1 is the log odds ratio and log risk ratio for unit exposures,
respectively; the reported bias and coverage relative to the generating log 𝑅 reflect this difference.

8                                         W. Meng, J. E. Max and F. Vaida
Table S3. Binary simulation: estimation of 𝛼1 = log 𝑅 under the complementary log-log link in
all 72 settings
                                        𝑵 = 10,000                                               𝑵 = 1,000
      𝒑   Rate Exp. trt Boundary         Valid                     Cov.   Exp. trt Boundary       Valid                     Cov.
                                                   Bias RMSE                                                 Bias RMSE
    (%)   ratio events       (%)           fits                    (%)     events       (%)         fits                    (%)
    Short exposure, lower variability: Beta(1, 30); mean 3.23%, SD 3.12%
      1     0.5      1.40       44.84 5,494 1.341          1.752   71.0       0.14       53.61    4,634 2.843       3.164   62.8
              1      2.76       38.56 6,123 0.778          1.361   79.5       0.28       52.43    4,751 2.157       2.576   73.0
              2      5.36       27.60 7,222 0.285          1.094   87.2       0.54       49.01    5,089 1.556       2.083   82.3
              7     16.57        4.67 9,531 −0.117         0.828   95.0       1.66       35.83    6,408 0.561       1.473   97.1
      5     0.5      7.13       36.83 6,276 0.629          1.178   79.6       0.71       47.63    5,224 1.760       2.100   66.2
              1     14.06       23.81 7,590 0.164          0.978   87.2       1.41       43.70    5,617 1.106       1.592   76.1
              2     27.38        9.10 9,071 −0.109         0.858   92.7       2.74       34.90    6,497 0.578       1.278   83.8
              7     84.60        0.00 10,000 −0.033        0.345   95.9       8.46       11.09    8,884 −0.043      0.995   93.9
     15     0.5     22.59       25.85 7,354 0.246          0.963   85.2       2.26       42.66    5,707 1.148       1.578   73.3
              1     44.56       10.47 8,919 −0.084         0.856   91.2       4.46       36.15    6,359 0.616       1.246   80.3
              2     86.75        0.80 9,915 −0.101         0.577   94.3       8.68       23.00    7,687 0.132       1.041   88.2
              7    268.41        0.00 10,000 −0.011        0.187   95.3      26.84        1.59    9,840 −0.101      0.698   95.2
    Short exposure, higher variability: Beta(0.1, 3); mean 3.23%, SD 8.73%
      1     0.5      1.40       37.47 6,251 0.440          1.177   85.4       0.14       61.67 3,833 1.952          2.258   68.8
              1      2.76       23.94 7,600 0.054          0.998   91.2       0.28       56.78 4,321 1.339          1.741   79.1
              2      5.36        8.30 9,168 −0.134         0.877   94.6       0.54       48.49 5,147 0.823          1.368   86.4
              7     16.58        0.04 9,996 −0.054         0.415   96.8       1.66       22.53 7,747 0.138          1.031   95.2
      5     0.5      7.13       15.17 8,477 −0.068         0.951   91.4       0.71       45.14 5,482 0.803          1.360   82.1
              1     14.06        2.89 9,709 −0.139         0.722   94.5       1.41       34.12 6,580 0.317          1.121   88.0
              2     27.38        0.03 9,997 −0.056         0.395   95.7       2.74       18.93 8,106 −0.004         0.998   92.7
              7     84.91        0.00 10,000 −0.007        0.170   95.1       8.49        0.78 9,922 −0.102         0.645   95.8
     15     0.5     22.59        2.88 9,710 −0.132         0.716   94.1       2.26       32.24 6,772 0.279          1.100   87.4
              1     44.56        0.03 9,997 −0.048         0.375   95.6       4.46       16.04 8,393 −0.047         0.968   91.9
              2     86.79        0.00 10,000 −0.018        0.204   95.6       8.68        3.87 9,612 −0.124         0.766   94.7
              7    271.40        0.00 10,000 −0.002        0.099   95.3      27.14        0.00 10,000 −0.023        0.333   96.1
    Longer exposure: Beta(2, 5); mean 28.57%, SD 15.97%
      1     0.5   13.89           8.58 9,139 −0.095        0.923   93.7       1.39       40.74 5,919 0.770          1.614 95.8
              1   24.41           0.83 9,916 −0.089        0.682   96.2       2.44       32.68 6,725 0.354          1.413 99.0
              2   39.28           0.00 9,999 −0.030        0.486   97.1       3.93       25.17 7,479 0.058          1.341 100.0
              7   69.60           0.10 9,990 0.045         0.464   96.9       6.96       33.57 6,636 −0.391         1.325 100.0
      5     0.5   70.91           0.08 9,991 −0.065        0.442   95.4       7.09       17.61 8,230 0.057          1.047 92.6
              1 124.57            0.00 10,000 −0.017       0.257   96.1      12.46        5.03 9,495 −0.093         0.935 95.2
              2 200.56            0.00 10,000 −0.006       0.197   95.5      20.06        0.54 9,946 −0.041         0.730 97.3
              7 356.63            0.00 10,000 0.008        0.193   95.3      35.66        2.13 9,786 0.073          0.687 98.4
     15     0.5 224.81            0.00 10,000 −0.017       0.222   95.6      22.48        4.28 9,568 −0.124         0.818 94.4
              1 394.69            0.00 10,000 −0.004       0.144   95.2      39.47        0.16 9,984 −0.062         0.530 96.3
              2 636.20            0.00 10,000 −0.004       0.113   95.2      63.62        0.00 10,000 −0.008        0.369 96.7
              7 1142.23           0.00 10,000 0.002        0.110   94.9     114.22        0.01 9,999 0.024          0.363 95.8

Each setting comprises 10,000 simulated datasets. Here 𝑝 is the marginal event probability (reported as a percentage), so the
expected number of subjects with an event is 𝑁 𝑝. For each combination of 𝑝, rate ratio and exposure distribution, 𝛼0 is determined
by numerical integration and root finding so that the event probability, averaged over the exposure distribution, equals 𝑝. Total
exposure is ℎ𝑖 = 1, with Pr(ℎ1𝑖 > 0) = 0.85. The reported exposure means and SDs describe the proportion of total exposure
under treatment, ℎ1𝑖 , conditional on ℎ1𝑖 > 0. Exp. trt events is the expected latent event count during treatment, 𝑁 𝜆1 𝐸 (ℎ1𝑖 ),
where the expectation includes subjects with zero treatment exposure. Boundary is the percentage of all 10,000 datasets with 𝜆ˆ 1 = 0
or 𝜆ˆ 0 = 0. Bias and RMSE (root mean squared error) summarize estimation of 𝛼1 = log 𝑅; Cov. is the percentage of 95% Wald
intervals containing 𝛼1 . These three measures are computed using only the valid fits. The largest Monte Carlo standard errors
across settings are approximately 0.02 for Bias, 0.5 percentage points for Boundary, and 0.8 percentage points for Cov.

                                                   Supplementary material                                                       9
Table S4. Binary simulation: Wald coverage and standard errors of 𝛼ˆ 1 with observed and
expected information in all 72 settings
                                             𝑵 = 10,000                                      𝑵 = 1,000
                            Cov. (%)        Mean SE         Median SE           Cov. (%)      Mean SE        Median SE
                 𝒑
                       𝑹 Obs. Exp.         Obs.    Exp.    Obs.    Exp.        Obs.   Exp.   Obs.    Exp.    Obs.    Exp.
               (%)
               Short exposure, lower variability: Beta(1, 30)
                  1 0.5    71.0   71.0     4.309   4.300   1.519   1.512       62.8   60.0   5.279   4.834   2.054   1.951
                      1    79.5   79.1     3.877   3.879   1.357   1.362       73.0   69.3   5.695   5.439   2.014   1.912
                      2    87.2   87.0     3.042   3.039   1.177   1.176       82.3   79.5   5.067   4.854   1.917   1.857
                      7    95.0   94.9     1.182   1.169   0.677   0.676       97.1   97.0   4.100   3.760   1.703   1.658
                  5 0.5    79.6   79.8     2.970   2.966   1.285   1.282       66.2   66.2   4.498   4.440   1.603   1.583
                      1    87.2   87.1     2.408   2.409   1.041   1.041       76.1   75.7   4.014   4.049   1.521   1.519
                      2    92.7   92.7     1.488   1.487   0.733   0.736       83.8   83.3   3.714   3.694   1.347   1.347
                      7    95.9   95.9     0.337   0.336   0.309   0.309       93.9   93.8   1.922   1.884   0.914   0.907
                 15 0.5    85.2   85.2     2.269   2.267   1.045   1.045       73.3   73.3   3.807   3.810   1.480   1.483
                      1    91.2   91.1     1.529   1.528   0.757   0.757       80.3   80.0   3.498   3.489   1.267   1.264
                      2    94.3   94.4     0.619   0.619   0.451   0.451       88.2   88.2   2.757   2.744   1.087   1.088
                      7    95.3   95.2     0.183   0.183   0.179   0.179       95.2   95.2   0.835   0.830   0.564   0.564
               Short exposure, higher variability: Beta(0.1, 3)
                  1 0.5    85.4   85.2     4.140   3.721   1.265   1.263       68.8   67.3   4.491   3.108   1.602   1.578
                      1    91.2   91.3     2.670   2.414   1.023   1.029       79.1   78.0   3.851   2.826   1.506   1.522
                      2    94.6   94.5     1.540   1.397   0.731   0.733       86.4   86.1   3.265   2.461   1.352   1.380
                      7    96.8   96.8     0.396   0.394   0.369   0.368       95.2   94.9   1.944   1.591   1.081   1.078
                  5 0.5    91.4   91.2     2.218   2.118   0.847   0.846       82.1   81.8   4.240   3.696   1.388   1.391
                      1    94.5   94.5     0.958   0.922   0.550   0.550       88.0   87.9   3.395   2.977   1.192   1.213
                      2    95.7   95.7     0.377   0.373   0.337   0.337       92.7   92.6   2.317   2.057   0.947   0.950
                      7    95.1   95.1     0.167   0.167   0.166   0.166       95.8   95.8   0.680   0.652   0.528   0.528
                 15 0.5    94.1   94.0     0.945   0.927   0.540   0.541       87.4   87.3   3.475   3.277   1.178   1.178
                      1    95.6   95.6     0.354   0.353   0.317   0.317       91.9   91.7   2.172   2.042   0.904   0.913
                      2    95.6   95.7     0.201   0.201   0.197   0.197       94.7   94.7   1.038   0.982   0.616   0.618
                      7    95.3   95.2     0.100   0.100   0.099   0.099       96.1   96.2   0.327   0.327   0.314   0.315
               Longer exposure: Beta(2, 5)
                  1 0.5    93.7   93.5     1.661   1.619   0.790   0.789       95.8 95.8 4.872 4.287 1.838 1.756
                      1    96.2   96.0     0.750   0.738   0.560   0.560       99.0 99.6 3.926 3.412 1.680 1.635
                      2    97.1   96.9     0.469   0.466   0.443   0.440      100.0 100.0 3.231 2.685 1.528 1.506
                      7    96.9   96.6     0.452   0.447   0.434   0.433      100.0 100.0 2.722 1.929 1.378 1.434
                  5 0.5    95.4   95.4     0.423   0.422   0.371   0.372       92.6 92.5 2.312 2.237 1.016 1.013
                      1    96.1   96.1     0.257   0.257   0.250   0.250       95.2 95.0 1.379 1.336 0.783 0.780
                      2    95.5   95.4     0.197   0.197   0.196   0.195       97.3 97.0 0.753 0.739 0.638 0.631
                      7    95.3   95.4     0.192   0.192   0.191   0.191       98.4 98.3 0.728 0.666 0.625 0.621
                 15 0.5    95.6   95.7     0.220   0.220   0.214   0.214       94.4 94.4 1.171 1.158 0.664 0.667
                      1    95.2   95.1     0.145   0.145   0.144   0.144       96.3 96.2 0.537 0.533 0.458 0.458
                      2    95.2   95.1     0.113   0.113   0.113   0.113       96.7 96.6 0.369 0.369 0.359 0.358
                      7    94.9   94.8     0.109   0.109   0.109   0.109       95.8 95.9 0.355 0.353 0.348 0.347

Each setting has 10,000 datasets, generated as described in Section 4.1 of the main paper; Table S3 gives the expected numbers of
events during treatment exposure. Both information matrices are evaluated at the same EMG estimates of the valid fits (Table S3);
both could be inverted in every valid fit. Obs., observed information; Exp., expected information; Cov., coverage of the 95% Wald
interval; SE, standard error of 𝛼ˆ 1 . The main results use observed information.


Boundary datasets
  For the complementary log-log model without covariates, the log-likelihood is concave in
(𝜆0 , 𝜆1 ):
                           ∑︁                      ∑︁
            ℓ(𝜆 0 , 𝜆1 ) =    log{1 − exp(−𝜇𝑖 )} −    𝜇𝑖 ,  𝜇𝑖 = 𝜆0 ℎ0𝑖 + 𝜆 1 ℎ1𝑖 .
                                𝑖: 𝑌𝑖 =1                                   𝑖: 𝑌𝑖 =0

10                                        W. Meng, J. E. Max and F. Vaida
Table S5. Binary simulation: estimates of 𝛼1 under the logit and log links, compared with the
generating log 𝑅, in all 72 settings
                                         𝑵 = 10,000                                         𝑵 = 1,000
                               Logit                     Log                      Logit                     Log
            𝒑                            Cov.                    Cov.                      Cov.                      Cov.
                  𝑹      Bias RMSE                Bias RMSE                Bias RMSE                 Bias RMSE
          (%)                            (%)                     (%)                       (%)                       (%)
          Short exposure, lower variability: Beta(1, 30)
             1   0.5 1.318       1.768   71.3    1.327   1.768   71.0     2.854    3.171    62.7 2.852       3.168   62.3
                   1 0.759       1.391   79.6    0.764   1.390   79.3     2.182    2.613    72.7 2.176       2.593   72.3
                   2 0.266       1.135   87.5    0.276   1.119   87.1     1.572    2.110    82.5 1.554       2.096   81.8
                   7 −0.120      0.839   95.1   −0.118   0.833   95.0     0.573    1.482    97.1 0.561       1.471   97.0
             5   0.5 0.566       1.221   80.9    0.626   1.244   79.0     1.738    2.109    67.0 1.763       2.111   65.5
                   1 0.111       1.041   87.8    0.175   1.024   86.5     1.081    1.609    76.8 1.110       1.605   75.2
                   2 −0.149      0.916   93.4   −0.094   0.886   92.0     0.562    1.304    84.4 0.569       1.309   83.1
                   7 −0.041      0.348   96.1   −0.025   0.336   95.7    −0.049    1.027    94.2 −0.049      1.008   93.6
            15   0.5 0.079       1.062   88.7    0.322   1.072   81.8     1.051    1.575    75.8 1.205       1.633   71.0
                   1 −0.229      0.970   93.7    0.019   0.886   87.4     0.549    1.244    82.9 0.648       1.305   78.1
                   2 −0.208      0.650   96.6   −0.003   0.556   91.2     0.068    1.073    89.9 0.177       1.066   86.2
                   7 −0.040      0.202   95.7    0.013   0.175   94.5    −0.130    0.748    95.8 −0.081      0.678   94.4
          Short exposure, higher variability: Beta(0.1, 3)
             1   0.5 0.444       1.193   85.4    0.448   1.198   85.1     1.956    2.271    69.0    1.944    2.250   68.6
                   1 0.060       1.002   91.3    0.065   0.998   91.0     1.344    1.755    79.3    1.334    1.730   78.8
                   2 −0.132      0.880   94.6   −0.129   0.875   94.5     0.830    1.384    86.6    0.813    1.366   86.2
                   7 −0.048      0.418   96.6   −0.061   0.412   96.8     0.149    1.040    95.0    0.126    1.021   95.2
             5   0.5 −0.102      0.971   92.3   −0.027   0.936   90.3     0.805    1.371    82.5    0.813    1.375   81.3
                   1 −0.167      0.737   95.2   −0.111   0.716   93.9     0.320    1.142    88.4    0.320    1.143   87.2
                   2 −0.069      0.407   96.2   −0.043   0.384   95.2     0.001    1.032    92.9   −0.001    0.991   92.3
                   7 0.022       0.178   94.5   −0.040   0.166   95.2    −0.071    0.662    95.5   −0.136    0.628   96.2
            15   0.5 −0.298      0.830   96.8    0.023   0.648   89.7     0.216    1.114    90.0    0.355    1.102   84.6
                   1 −0.150      0.434   97.8    0.045   0.345   91.5    −0.108    1.018    93.5    0.020    0.937   89.8
                   2 −0.063      0.228   96.4    0.018   0.187   94.1    −0.163    0.823    95.6   −0.095    0.728   93.5
                   7 0.074       0.134   89.3   −0.124   0.149   69.9     0.054    0.375    94.4   −0.151    0.315   97.3
          Longer exposure: Beta(2, 5)
             1   0.5 −0.106      0.949   93.9   −0.091   0.938   93.6     0.783    1.618 95.8       0.784    1.619 95.6
                   1 −0.094      0.689   96.3   −0.085   0.680   96.2     0.356    1.409 99.1       0.355    1.399 99.1
                   2 −0.030      0.489   97.1   −0.030   0.487   97.1     0.054    1.332 100.0      0.052    1.323 100.0
                   7 0.052       0.468   97.0    0.038   0.461   96.9    −0.414    1.324 100.0     −0.422    1.311 100.0
             5   0.5 −0.117      0.475   96.5   −0.016   0.418   93.9     0.036    1.064 93.2       0.081    1.049 92.1
                   1 −0.040      0.268   96.7    0.006   0.249   95.4    −0.116    0.975 95.4      −0.074    0.919 94.8
                   2 −0.008      0.203   95.5   −0.005   0.191   95.5    −0.044    0.761 97.4      −0.042    0.713 97.3
                   7 0.042       0.202   95.1   −0.028   0.189   94.8     0.102    0.690 98.6       0.034    0.655 98.2
            15   0.5 −0.173      0.307   96.2    0.125   0.231   85.3    −0.272    0.933 96.6       0.010    0.763 91.2
                   1 −0.078      0.177   94.2    0.063   0.145   91.0    −0.142    0.597 97.4       0.012    0.471 94.8
                   2 −0.011      0.124   95.2   −0.002   0.103   95.2    −0.015    0.405 96.9      −0.006    0.335 96.7
                   7 0.105       0.159   86.0   −0.112   0.150   78.7     0.130    0.412 95.4      −0.093    0.343 93.6

The datasets are those of Table S3, generated under the complementary log-log model. Fits use direct Fisher scoring with step
halving. Boundary maxima were classified separately under each link; the boundary percentages differed from those under the
complementary log-log link by at most 3.4 percentage points. Valid fits were 99.7% (logit) and 99.7% (log) of the remaining
datasets. Bias, RMSE and Cov. (coverage of the 95% Wald interval) compare 𝛼ˆ 1 with the generating complementary log-log value
log 𝑅; under the logit and log links, 𝛼1 is the log odds ratio and log risk ratio for unit exposures, a different quantity, so these
measures need not approach their nominal values as information increases.

                                                  Supplementary material                                                          11
Let 𝜆˜ 0 maximize ℓ(𝜆0 , 0) and put 𝜋˜ 𝑖 = 1 − exp(−𝜆˜ 0 ℎ0𝑖 ). The maximum lies on this edge if
                                                                   
                                 𝜕ℓ                ∑︁       𝑌𝑖
                                                 =    ℎ1𝑖        − 1 ≤ 0.
                                 𝜕𝜆 1 ( 𝜆˜ 0 ,0)    𝑖
                                                            𝜋˜ 𝑖
Interchanging control and treatment gives the check for 𝜆 0 = 0; edges assigning zero probability
to an observed event are excluded. Six datasets had no events and were classified separately from
boundary datasets; they are excluded from boundary percentages and valid-fit summaries.

Computation time
  Table S6 gives computation times for Section 4.4 of the main paper. All algorithms used the
same starting values and stopping rule: 𝐽 positive definite and 𝑠⊤ 𝐽 −1 𝑠/2 < 10−8 , checked after
every update (Proust-Lima et al., 2017).

Table S6. Computation time at a common accuracy, 250 datasets with finite MLEs in each of
four settings per model.
                                                                                    Median time     Range over
                     Algorithm                             Median time (IQR), s
                                                                                       ratio         settings
                     A. Binary model
                     Direct Fisher scoring                 0.013 (0.012–0.015)            1              –
                     EM, Newton–Raphson M-step             0.141 (0.089–0.392)          10.1         4.8–34.9
                     EM, Fisher scoring M-step             0.142 (0.090–0.397)          10.2         4.7–35.6
                     EMG, one Newton–Raphson step          0.113 (0.067–0.304)          8.0          3.6–26.8
                     EMG, one Fisher scoring step          0.109 (0.066–0.301)           7.7         3.6–26.6
                     EM → Fisher scoring                   0.091 (0.082–0.104)           7.0          4.4–7.9
                     EMG → Fisher scoring                  0.063 (0.058–0.068)           4.7          3.3–5.3
                     B. Count model
                     Direct Fisher scoring                 0.011 (0.009–0.012)            1              –
                     EM, iterated M-step                   0.108 (0.099–0.115)          10.3         9.9–11.1
                     EM, closed-form M-step                0.066 (0.061–0.072)           6.4          6.2–6.9
                     EMG                                   0.086 (0.079–0.092)          8.1          7.9–8.9
                     EM → Fisher scoring                   0.060 (0.058–0.062)          5.5          5.3–6.8
                     EMG → Fisher scoring                  0.077 (0.074–0.081)          7.2          6.7–8.7

Median time ratio: median over datasets of the time divided by that of direct Fisher scoring on the same dataset; range over settings:
smallest and largest of the four setting-specific medians. Binary settings: 𝑁 = 10,000, 𝑅 = 2, 𝑝 = 1% or 15%, Beta(0.1, 3) or
Beta(1, 30) treatment exposure; count settings: 𝑁 = 10,000, 𝑅 = 2, Beta(2, 2) treatment exposure for the 85% of subjects with
treatment exposure, and event rate under control 0.1, 0.5, 1 or 3. Every algorithm converged in all 1,000 datasets of each model, to
within 10 −7 of an independently computed maximum log-likelihood. Times include the stopping checks and the final covariance
matrix. Hybrids (→) use at most 25 EM or EMG iterations, then direct Fisher scoring. All algorithms had a limit of 20,000 updates
(direct Fisher scoring in the 72-setting simulation: 1,000). EM, expectation–maximization; EMG, EM gradient; IQR, interquartile
range.



                                                   S2.2.        Count outcome
Count model in the 72 settings
    Table S7 gives count model results for the 72 count settings of Section 4.3 of the main
paper. ForÍthe Poisson model  Í without covariates,
                                               Í the maximum on each edge has a closed form.
With 𝑇 = 𝑖 𝑊𝑖 > 0, 𝐻0 = 𝑖 ℎ0𝑖 and 𝐻1 = 𝑖 ℎ1𝑖 , the maximum lies on the edge 𝜆 1 = 0, with
𝜆ˆ 0 = 𝑇/𝐻0 , if every subject with 𝑊𝑖 > 0 has ℎ0𝑖 > 0 and
                                       𝐻0 ∑︁ 𝑊𝑖 ℎ1𝑖
                                                        ≤ 𝐻1 .
                                       𝑇 𝑖: 𝑊 >0 ℎ0𝑖
                                                            𝑖

12                            W. Meng, J. E. Max and F. Vaida
Interchanging control and treatment gives the check for 𝜆0 = 0. Boundary datasets were identified
with these checks; no dataset had zero events.

                                                  Supplementary material                                                            13
Table S7. Count simulation: estimation of 𝛼1 = log 𝑅 under the Poisson count model in 72
settings varying the mean count per subject
                                            𝑵 = 1,000                                                 𝑵 = 100
             Rate Exp. trt Boundary          Valid                     Cov.   Exp. trt Boundary        Valid                     Cov.
  𝑬 (𝑾𝒊 )                                              Bias RMSE                                                 Bias RMSE
             ratio events       (%)            fits                    (%)     events       (%)          fits                    (%)
  Short exposure, lower variability: Beta(1, 30); mean 3.23%, SD 3.12%
       0.3     0.5      4.17        39.38 6,062 0.823          1.395   76.2       0.42        49.12    5,078 2.042       2.397   63.8
                 1      8.23        30.50 6,950 0.323          1.109   84.7       0.82        45.08    5,487 1.390       1.863   73.8
                 2     16.01        14.63 8,537 −0.045         0.965   91.4       1.60        40.02    5,989 0.846       1.511   81.0
                 7     49.45         0.13 9,987 −0.066         0.483   95.8       4.94        18.86    8,108 0.073       1.145   93.6
         1     0.5     13.90        30.24 6,976 0.313          1.129   83.7       1.39        44.73    5,527 1.362       1.813   69.9
                 1     27.42        15.37 8,463 −0.015         0.939   89.9       2.74        39.42    6,058 0.759       1.366   79.5
                 2     53.38         2.64 9,736 −0.143         0.721   94.0       5.34        27.90    7,210 0.277       1.118   87.4
                 7    164.82         0.00 10,000 −0.015        0.226   95.7      16.48         4.45    9,555 −0.108      0.832   94.7
         3     0.5     41.70        18.78 8,122 0.005          0.996   87.9       4.17        39.55    6,045 0.831       1.408   76.2
                 1     82.26         4.37 9,563 −0.125         0.761   93.3       8.23        29.28    7,072 0.330       1.116   84.9
                 2    160.13         0.05 9,995 −0.055         0.385   94.8      16.01        15.23    8,477 −0.022      0.954   90.9
                 7    494.46         0.00 10,000 −0.006        0.128   95.1      49.45         0.25    9,975 −0.071      0.492   95.7
  Short exposure, higher variability: Beta(0.1, 3); mean 3.23%, SD 8.73%
       0.3     0.5      4.17        23.04 7,670 0.053          1.005   90.3       0.42        50.04    4,956 1.166       1.632   77.0
                 1      8.23         7.67 9,220 −0.137         0.862   93.6       0.82        41.63    5,799 0.618       1.264   84.8
                 2     16.01         0.66 9,934 −0.105         0.562   95.7       1.60        29.12    7,061 0.167       1.100   90.9
                 7     49.45         0.00 10,000 −0.015        0.222   95.3       4.94         5.47    9,447 −0.098      0.811   95.6
         1     0.5     13.90         6.62 9,332 −0.130         0.799   93.6       1.39        36.12    6,385 0.477       1.234   83.8
                 1     27.42         0.40 9,958 −0.090         0.516   95.1       2.74        23.43    7,653 0.099       1.019   90.2
                 2     53.38         0.00 10,000 −0.025        0.256   95.8       5.34        10.41    8,959 −0.089      0.875   93.6
                 7    164.82         0.00 10,000 −0.005        0.116   95.5      16.48         0.25    9,975 −0.068      0.483   96.1
         3     0.5     41.70         0.38 9,962 −0.091         0.500   95.4       4.17        23.07    7,693 0.096       1.035   89.1
                 1     82.26         0.00 10,000 −0.029        0.241   96.2       8.23         9.76    9,024 −0.114      0.869   93.1
                 2    160.13         0.00 10,000 −0.012        0.142   95.2      16.01         1.46    9,854 −0.114      0.616   95.5
                 7    494.46         0.00 10,000 −0.002        0.067   95.0      49.45         0.01    9,999 −0.021      0.243   95.6
  Longer exposure: Beta(2, 5); mean 28.57%, SD 15.97%
       0.3     0.5    41.46           0.81 9,919 −0.105        0.601   95.7       4.15        23.45 7,624 0.214          1.201   91.7
                 1    72.86           0.00 10,000 −0.036       0.353   96.4       7.29        11.40 8,844 0.001          1.066   96.1
                 2   117.24           0.00 10,000 −0.008       0.261   95.3      11.72         3.41 9,655 −0.029         0.961   98.6
                 7   207.56           0.00 10,000 0.015        0.256   95.3      20.76         8.04 9,186 −0.002         0.872   99.5
         1     0.5   138.21           0.00 10,000 −0.025       0.281   96.2      13.82         8.55 9,142 −0.093         0.930   93.4
                 1   242.86           0.00 10,000 −0.010       0.181   95.4      24.29         1.03 9,897 −0.099         0.699   96.0
                 2   390.80           0.00 10,000 −0.003       0.139   95.0      39.08         0.00 10,000 −0.030        0.488   97.2
                 7   691.86           0.00 10,000 0.006        0.137   95.2      69.19         0.15 9,985 0.046          0.484   97.0
         3     0.5   414.63           0.00 10,000 −0.009       0.153   95.6      41.46         0.85 9,915 −0.114         0.648   95.3
                 1   728.57           0.00 10,000 −0.004       0.101   95.5      72.86         0.00 10,000 −0.037        0.357   96.5
                 2 1,172.41           0.00 10,000 −0.002       0.079   95.5     117.24         0.00 10,000 −0.013        0.265   95.5
                 7 2,075.58           0.00 10,000 −0.001       0.079   94.7     207.56         0.00 10,000 0.017         0.257   95.4

Each setting comprises 10,000 simulated datasets. Component counts are generated as 𝑊0𝑖 ∼ Poisson(𝜆0 ℎ0𝑖 ) and
𝑊1𝑖 ∼ Poisson(𝜆1 ℎ1𝑖 ), where 𝜆0 and 𝜆1 are the event rates under control and treatment, and only 𝑊𝑖 = 𝑊0𝑖 + 𝑊1𝑖 is analyzed.
Here ℎ0𝑖 + ℎ1𝑖 = 1 and Pr(ℎ1𝑖 > 0) = 0.85; exposure means and SDs describe ℎ1𝑖 conditional on ℎ1𝑖 > 0. 𝐸 (𝑊𝑖 ) is the mean
count per subject and Exp. trt events is 𝑁 𝜆1 𝐸 (ℎ1𝑖 ); for a given exposure distribution, rate ratio and 𝐸 (𝑊𝑖 ), the setting with
𝑁 = 100 has one tenth of the expected events of the setting with 𝑁 = 1,000. Boundary is the percentage of all 10,000 datasets
whose likelihood is maximized at 𝜆ˆ 1 = 0 or 𝜆ˆ 0 = 0; these datasets were identified by the closed-form checks of Section S2.2. No
dataset had zero events. Estimates are obtained by direct Fisher scoring with step halving; valid fits are defined as in Section 4.1 of
the main paper. Bias, RMSE and Cov. (95% Wald intervals with observed-information standard errors) summarize estimation of
𝛼1 = log 𝑅 and are computed over valid fits. The largest Monte Carlo standard errors across settings are approximately 0.018 for
Bias, 0.50 percentage points for Boundary and 0.7 percentage points for Cov.

14                                         W. Meng, J. E. Max and F. Vaida
Quasi-Poisson analysis of overdispersed counts
  Table S8 gives results for the overdispersed counts of Section 4.3 of the main paper.

Table S8. Count simulation under overdispersion: Poisson and quasi-Poisson inference for 𝛼1 =
log 𝑅
                                                      Boundary                           Cov. Cov. Mean Pearson
               𝑬 (𝑾𝒊 )    Mechanism               𝝓                  Bias RMSE
                                                           (%)                        Poisson quasi   𝝓ˆ rej. (%)
               Short exposure, lower variability: Beta(1, 30); mean 3.23%, SD 3.12%
                      1   Poisson                 1         2.64   −0.143     0.721      94.0    94.0     1.00       5.1
                          Component gamma       1.5         5.79   −0.131     0.832      89.5    93.1     1.50     100.0
                          Component gamma         3        12.96   −0.075     0.953      80.0    91.1     2.99     100.0
                          Subject frailty       1.5         6.17   −0.144     0.839      89.2    93.0     1.50     100.0
                          Subject frailty         3        13.81   −0.054     0.946      78.5    90.9     2.99     100.0
                      3   Poisson                 1         0.05   −0.055     0.385      94.8    94.8     1.00       5.0
                          Component gamma       1.5         0.36   −0.084     0.493      91.6    95.0     1.50     100.0
                          Component gamma         3         2.53   −0.148     0.757      83.1    93.8     3.00     100.0
                          Subject frailty       1.5         0.37   −0.087     0.501      91.2    94.6     1.50     100.0
                          Subject frailty         3         2.76   −0.128     0.723      82.2    93.4     3.00     100.0
               Short exposure, higher variability: Beta(0.1, 3); mean 3.23%, SD 8.73%
                      1   Poisson                 1         0.00   −0.025     0.256      95.8    95.7     1.00       5.2
                          Component gamma       1.5         0.00   −0.045     0.330      91.0    95.9     1.50     100.0
                          Component gamma         3         0.16   −0.098     0.525      81.1    95.2     2.99     100.0
                          Subject frailty       1.5         0.01   −0.049     0.344      90.2    94.9     1.50     100.0
                          Subject frailty         3         0.50   −0.104     0.557      79.4    94.2     2.99     100.0
                      3   Poisson                 1         0.00   −0.012     0.142      95.2    95.2     1.00       5.3
                          Component gamma       1.5         0.00   −0.013     0.176      89.3    95.4     1.50     100.0
                          Component gamma         3         0.00   −0.028     0.254      75.2    95.9     2.99     100.0
                          Subject frailty       1.5         0.00   −0.013     0.181      88.5    94.3     1.50     100.0
                          Subject frailty         3         0.00   −0.035     0.284      70.5    94.0     2.99     100.0
               Longer exposure: Beta(2, 5); mean 28.57%, SD 15.97%
                      1   Poisson                 1         0.00   −0.003     0.139      95.0    94.8     1.00       5.1
                          Component gamma       1.5         0.00   −0.003     0.172      89.0    95.0     1.50     100.0
                          Component gamma         3         0.00   −0.005     0.242      75.5    95.5     2.99     100.0
                          Subject frailty       1.5         0.00   −0.003     0.173      89.2    95.0     1.50     100.0
                          Subject frailty         3         0.00   −0.008     0.245      74.6    95.3     2.98     100.0
                      3   Poisson                 1         0.00   −0.002     0.079      95.5    95.5     1.00       5.0
                          Component gamma       1.5         0.00   −0.001     0.099      88.6    95.0     1.50     100.0
                          Component gamma         3         0.00    0.001     0.138      74.5    95.0     3.00     100.0
                          Subject frailty       1.5         0.00   −0.002     0.097      89.8    95.4     1.50     100.0
                          Subject frailty         3         0.00   −0.003     0.140      74.2    94.7     3.00     100.0

Settings have 𝑁 = 1,000 and 𝑅 = 2; each row is based on 10,000 simulated datasets, and rows with 𝜙 = 1 repeat the corresponding
Poisson settings of Table S7. Component gamma: 𝑊𝑘𝑖 | 𝐺 𝑘𝑖 ∼ Poisson(𝐺 𝑘𝑖 ) with 𝐺 𝑘𝑖 ∼ Gamma of mean 𝜆 𝑘 ℎ 𝑘𝑖 and variance
( 𝜙 − 1)𝜆 𝑘 ℎ 𝑘𝑖 , so that Var(𝑊𝑖 | ℎ𝑖 ) = 𝜙𝜇𝑖 , the quasi-Poisson assumption. Subject frailty: 𝑊𝑘𝑖 | 𝑈𝑖 ∼ Poisson(𝑈𝑖 𝜆 𝑘 ℎ 𝑘𝑖 ) with
one 𝑈𝑖 ∼ Gamma of mean 1 and variance 1/𝑘 per subject, 𝑘 = 𝐸 (𝑊𝑖 )/( 𝜙 − 1), so that Var(𝑊𝑖 | ℎ𝑖 ) = 𝜇𝑖 + 𝜇𝑖2 /𝑘 and the
variance-to-mean ratio averages 𝜙 but differs between subjects. Subject frailty is a robustness check under a misspecified variance,
for which a single scale factor need not restore nominal coverage. All fits use the Poisson likelihood. Cov. Poisson uses
observed-information standard errors; Cov. quasi multiplies them by 𝜙ˆ 1/2 , with 𝜙ˆ = 𝑋 2 /( 𝑁 − 2) and 𝑋 2 the Pearson statistic at
the estimates; both use normal quantiles. Pearson rej. is the rejection rate of 𝑋 2 > 𝜒0.95,
                                                                                       2
                                                                                             𝑁 −2
                                                                                                  . Boundary is over all datasets and was
identified as in Table S7; the other columns are computed over valid fits. The largest Monte Carlo standard errors are approximately
0.010 for Bias and 0.5 percentage points for either coverage.

                                         Supplementary material                                             15
                                                References
Proust-Lima, C., Philipps, V. & Liquet, B. (2017). Estimation of extended mixed models using latent classes and
  latent processes: The R package lcmm. Journal of Statistical Software 78, 1–56.
