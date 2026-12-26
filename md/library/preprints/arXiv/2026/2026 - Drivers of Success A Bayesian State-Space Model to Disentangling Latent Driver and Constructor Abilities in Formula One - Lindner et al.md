<!-- source: library/preprints/arXiv/2026/2026 - Drivers of Success A Bayesian State-Space Model to Disentangling Latent Driver and Constructor Abilities in Formula One - Lindner et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.04629 -->
<!-- authors: Tim Lindner, Rui Jorge Almeida, Nalan Baştürk, Stephan Smeekes -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Drivers of Success: A Bayesian State-Space Model to Disentangling Latent Driver and Constructor Abilities in Formula One

                                          Drivers of Success: A Bayesian State-Space Model
                                           to Disentangling Latent Driver and Constructor
                                                       Abilities in Formula One
                                          Tim Lindner1 , Rui Jorge Almeida1, 2 , Nalan Baştürk1 , and Stephan
                                                                      Smeekes1
                                            1
                                                Department of Quantitative Economics, Maastricht University
arXiv:2608.04629v1 [econ.EM] 5 Aug 2026




                                             2
                                                Department of Data Analytics and Digitalisation, Maastricht
                                                                        University

                                                                             August 6, 2026


                                                                                  Abstract
                                                     Formula One outcomes reflect the joint contributions of drivers and con-
                                                 structors, but these contributions are unobserved and vary over time. We
                                                 propose a Bayesian state-space model that disentangles dynamic driver and
                                                 constructor abilities using two observed outcomes: fastest qualifying lap
                                                 times and race rankings. Both outcomes depend jointly on latent driver and
                                                 constructor states that evolve at the Grand Prix level, while the race equa-
                                                 tion additionally accounts for starting-grid position. The decomposition is
                                                 supported by constraints that center the driver and constructor abilities at
                                                 zero, together with variation in driver–constructor assignments over time.
                                                 Bayesian inference is performed using the No-U-Turn sampler under weakly
                                                 informative priors that treat driver and constructor abilities symmetrically.
                                                 Applying the model to the Formula One hybrid era from 2014 to 2021,
                                                 we find substantial heterogeneity in both driver and constructor abilities.
                                                 Driver abilities are generally more stable over time, whereas constructor
                                                 abilities exhibit greater variation and, for many driver–constructor combi-
                                                 nations, contribute more strongly to observed performance.

                                            Keywords: Bayesian statistics; Dynamic model; Latent-variable model; State-space
                                          model; Sports statistics; Formula One



                                                                                      1

1     Introduction
Formula One performance is jointly determined by a driver and the constructor for which
the driver competes. Qualifying times and race rankings are observed, but the respective
contributions of driver and constructor ability are not. Separating these contributions
is complicated by their time-varying nature, changes in driver–constructor assignments,
and the different measurement scales of the observed outcomes. We develop a Bayesian
state-space model that jointly analyzes these outcomes and decomposes their shared
dynamic predictor into driver and constructor abilities.
    The qualifying and race outcomes are heterogeneous outcome types, by which we
mean that they are defined on different measurement scales and modeled using outcome-
specific sampling distributions. A major methodological contribution of this paper is
to model these two outcomes jointly. Mixed-outcome models commonly connect con-
tinuous, binary, ordinal, or count responses through shared latent variables, allowing
information to be combined across outcomes while retaining an appropriate sampling
distribution for each response (Moustaki and Knott, 2000; Dunson, 2000; Gueorguieva
and Agresti, 2001; Bhat, 2015). Most foundational models in this literature are static,
although longitudinal extensions allow serial dependence between repeated mixed out-
comes (for example, Seedorff et al., 2023). Bayesian state-space and dynamic generalized
linear models separately provide general frameworks in which latent states or regression
coefficients evolve over time (West et al., 1985; Gamerman, 1998; Chan and Strachan,
2023). The proposed model brings these ideas together by linking a continuous outcome
and a ranking outcome through the same dynamic latent states.
    A related literature develops dynamic models for paired-comparison and ranking
outcomes. Dynamic extensions of the Bradley-Terry and Plackett-Luce models allow
latent worth parameters to evolve through exponential weighting, stochastic time-series
processes, or autoregressive latent scores (Cattelan et al., 2013; Henderson and Kirrane,
2018; Holý and Zouhar, 2022; Iacopini et al., 2026). These models accommodate re-
peated paired comparisons, permutations, or partial rankings, but their latent structure
is generally organized around the evolving worth of the ranked entities. In Formula
One, Henderson and Kirrane (2018) use time-weighted Plackett-Luce models to forecast
race results, while Yamauchi (2021) estimates dynamic driver and constructor ratings
from race rankings in separate models. These approaches do not use a continuous out-
come jointly with the ranking outcome to estimate an additive decomposition of shared
performance.


                                           2

   The structured decomposition of performance into driver and constructor compo-
nents is closely related to two-way worker-firm models in econometrics. Beginning with
Abowd et al. (1999), this literature decomposes wages into substantively labelled worker
and firm effects and uses worker mobility across firms to separate their contributions.
Correlated-random-effects and empirical-Bayes approaches additionally use prior struc-
ture and the observed bipartite assignment graph to improve the estimation of two-way
effects under limited mobility (Bonhomme et al., 2023; Cheng et al., 2025). Time-varying
extensions allow firm effects to change over time (Engbom et al., 2023). These mod-
els provide an important analogue to the driver–constructor assignment structure, but
they generally analyze a single continuous outcome and provide fewer examples in which
both labelled effect systems follow separate stochastic evolution equations within a joint
state-space model.
   Some contributions in Formula One statistics also separate driver and constructor ef-
fects (Eichenberger and Stadelmann, 2009; Bell et al., 2016; van Kesteren and Bergkamp,
2023). These models generally focus on a single observed outcome or impose more lim-
ited temporal structures. The present paper connects this decomposition problem with
the mixed-outcome, dynamic-ranking, and state-space literatures.
   In this paper, we propose a Bayesian state-space model for two Formula One out-
comes: standardized fastest qualifying lap times and race finishing positions. Qualifying
time is a continuous outcome, whereas a race result is a partial ranking outcome, rep-
resented by a permutation of the drivers who finish the race. The two outcomes jointly
depend on a shared dynamic predictor that is decomposed additively into driver and con-
structor abilities. Both sets of abilities evolve at the Grand Prix level, and the observed
contractual assignment determines which constructor ability enters the performance of
each driver. Given that qualifying outcomes determine the starting-grid of a race, we
additionally include grid position in the race equation.
   Identification of the dynamic decomposition is an essential part of the model. The
continuous qualifying equation and the ranking likelihood provide complementary infor-
mation about the shared latent predictor. Separate sum-to-zero constraints are imposed
on the driver and constructor abilities, so that each set of abilities is centered at zero
at every Grand Prix. Variation in observed driver–constructor assignments supplies the
information needed to separate the two components, provided that the assignment struc-
ture connects the constructors through driver changes. This combination of likelihood
information, parameter restrictions, prior specification, and observed assignment design
identifies the decomposition. The dependence of identification on comparison and assign-


                                            3

ment structures is also central in two-way-effects and covariate-assisted ranking models
(Cheng et al., 2025; Dong et al., 2026).
    The model is tailored to the characteristics of Formula One competition. Qualifying
times measure one-lap performance, whereas race rankings reflect sustained performance
under evolving conditions. We model fastest qualifying lap times to obtain a granular
measure of one-lap performance and finishing positions because race finishing times can
be distorted by pace management and other strategic considerations. We use the same
driver and constructor states in both equations because the objective is to estimate
holistic abilities shared across qualifying and race performance, rather than outcome-
specific ability measures.
    Bayesian inference for the Formula One hybrid era from 2014 to 2021 is performed
using the No-U-Turn sampler under weakly informative priors that treat driver and con-
structor states symmetrically. The posterior estimates indicate that driver abilities are
generally more stable than constructor abilities over the analyzed period. Constructor
abilities exhibit greater variation and, for several driver–constructor combinations, make
a larger relative contribution to the shared performance predictor.
    The remainder of this paper is structured as follows. Section 2 introduces the Formula
One outcomes and presents the dynamic latent-variable model. Section 3 discusses
identification, prior specification, and posterior inference. Section 4 applies the model
to the Formula One hybrid era, and Section 5 concludes.



2     A Dynamic driver–constructor Decomposition
      Model
Formula One Grand Prix weekends consist of a qualifying session and a race. Qualifying
performance determines the starting-grid for the race, and each driver competes using a
car developed and operated by the constructor with which the driver is contracted. For-
mula One constructors represent distinct sources of performance variation because they
develop their own cars and differ in their technical, operational, and financial resources
(van Kesteren and Bergkamp, 2023). driver–constructor assignments may also change
over time.
    The proposed model combines two heterogeneous outcome types: a continuous qual-
ifying outcome and a partial ranking race outcome. Each outcome is modeled using an
outcome-specific sampling distribution, while both depend on the same evolving latent


                                            4

driver and constructor abilities. Mixed-outcome latent-variable models similarly connect
outcomes defined on different measurement scales through shared unobserved quantities
(Moustaki and Knott, 2000; Dunson, 2000; Gueorguieva and Agresti, 2001; Bhat, 2015).
In the present setting, this principle is extended dynamically: both outcomes depend
on a shared latent performance variable that evolves over time. This variable is then
decomposed into separate dynamic driver and constructor abilities.
      We consider two observed outcomes: the qualifying time qd,t and race rank rd,t of
driver d = 1, . . . , D at Grand Prix t = 1, . . . , T . Their observation equations are:
                                                              
       (d)                    (q)       (q)    (q) iid
  if id,t = 1 :    qd,t = µd,t + ϵd,t ;       ϵd,t ∼ N 0, σ (q) ,                                  (1)
                            Ut                                                                  
     (r)                                                         (r)    (r)      (r) iid
                            X
                                                                                ϵd,t ∼ G 0, σ (r) , (2)
                                                      
 if fd,t = 1 :     rd,t =           u × 1 pd,t = p(u)t ; pd,t = µd,t + ϵd,t ;
                            u=1

             (q)     (r)
where µd,t and µd,t denote the outcome-specific performance predictors for qualifying
                                                  (q)       (r)
and the race, respectively. The terms ϵd,t and ϵd,t are outcome-specific disturbances, and
(d)                                                                               (r)
id,t = 1 indicates that driver d participates in Grand Prix t, while fd,t = 1 indicates that
the driver finishes the race. Thus, the qualifying equation is defined for participating
drivers, whereas the race-ranking equation is defined for race finishers. Furthermore,
the qualifying time is constructed from the fastest lap to measure the driver’s one-lap
performance potential.
      In equations (1) and (2), superscripts distinguish the four indicators used in the
             (d)     (k)
model: id,t and ik,t indicate whether driver d participates and whether constructor k
                                                                                      (q)   (r)
is represented in Grand Prix t, respectively. On the other hand, fd,t and fd,t indicate
whether driver d records a qualifying time and finishes the race, respectively. The
dynamics of abilities for participating and non-participating drivers and for represented
and non-represented constructors are introduced separately in the state equations.
      Let qed,t denote the raw qualifying time. For drivers who record a valid qualifying lap,
qed,t is the fastest lap time achieved across Q1, Q2, and Q3. A driver may participate
in qualifying without recording a valid lap time, for example because of a crash or
mechanical problem. In this case, the driver’s raw qualifying time is imputed at 107
percent of the fastest recorded time:

                              (d)              (q)
                           if id,t = 1 and fd,t = 0 :       qed,t = 1.07 min (e
                                                                              qt) ,                (3)

where q
      et is the vector of qualifying lap times for participating drivers at Grand Prix t and


                                                        5

min(·) denotes the minimum computed after excluding missing values. This treatment is
motivated by the Formula One 107 percent rule, under which a driver whose best Q1 lap
exceeds 107 percent of the fastest Q1 time, or who fails to set a time, may not start the
race unless admitted by the stewards under exceptional circumstances (de l’Automobile,
2021, Art. 36.2).
   Raw qualifying lap times are not directly comparable across Grand Prix weekends
because circuits, weather conditions, and other event-specific circumstances differ. We
therefore transform the lap times into within-qualifying standard scores:

                                  (d)                    qed,t − ¯qet
                               if id,t = 1 :    qd,t =                ,                  (4)
                                                             sqe,t

where ¯qet and sqe,t denote the mean and standard deviation, respectively, of the ob-
served and imputed raw qualifying times at Grand Prix t. We subsequently refer to
the standardized outcome qd,t as the qualifying time, which is the outcome variable in
equation (1).
   The race outcome is the official partial ranking of the drivers who finish race t. The
observed race rank rd,t denotes the position assigned to driver d within this ranking. We
note that the observed race rank can be different than the driver’s on-track finishing
position because penalties or disqualifications may alter the official race classification.
   We exclude drivers who do not finish the race from the ranking likelihood. The
           (r)
indicator fd,t equals one if driver d finishes race t and zero otherwise. The race model
therefore describes the ranking of drivers conditional on finishing. The number of drivers
included in the partial ranking at race t is:

                                               D
                                                      (r)
                                               X
                                        Ut =         fd,t .                              (5)
                                               d=1

   The qualifying outcome is thus a continuous scalar, while the race outcome is a par-
tial ranking represented by a permutation of the drivers included in the race likelihood.
Equations (1)-(2) connect the two observed outcomes to outcome-specific latent perfor-
                                                               (q)
mance predictors. The qualifying time depends on µd,t , while the race rank is induced
                                                                          (r)
by the latent race performance pd,t with systematic component µd,t . The indicator func-
tion 1(·) takes the value of one when its argument is true and zero otherwise, and p(u)t
denotes the uth order statistic of the latent race performances after excluding missing
values. Under the sign convention used here, a lower value of either latent performance
predictor corresponds to a better expected outcome.

                                                6

    We use a Normal distribution for standardized qualifying times. This provides a
parsimonious model for a continuous outcome recorded under the comparatively con-
trolled conditions of a qualifying session. The race outcome requires a distribution over
rankings rather than independent distributions for the individual observed ranks. Un-
der the Gumbel specification for latent race performances, the race likelihood can be
represented analytically using a Plackett-Luce model, as developed in Section 3 (Glick-
man and Hennessy, 2015). Dynamic Bradley-Terry and Plackett-Luce models similarly
represent changing competitive performance through the time-variation in latent states
(Cattelan et al., 2013; Henderson and Kirrane, 2018; Holý and Zouhar, 2022; Iacopini
et al., 2026).
    The Normal and Gumbel specifications therefore perform different roles: the former
defines the distribution of the continuous qualifying outcome, and the latter induces a
probability distribution over the observed race ranking. The model does not require
the heterogeneous outcomes to share a sampling distribution; instead, they are linked
through the shared latent components.
    Both outcome-specific performance predictors share a common additive decomposi-
tion into driver and constructor abilities. Let ad,t denote the ability of driver d at Grand
Prix t, and let ck,t denote the ability of constructor k = 1, . . . , K. The qualifying and
race performance predictors are:

                                                 K
                     (d)          (q)
                                                 X
                 if id,t = 1 :   µd,t = ad,t +         ck,t 1(zd,t = k),                          (6)
                                                 k=1
                                                       K
                                                                                !
                     (r)          (r)
                                                       X
                 if fd,t = 1 :   µd,t = β1   ad,t +          ck,t 1(zd,t = k)       + β2 gd,t ,   (7)
                                                       k=1

where zd,t ∈ 1, . . . , K identifies the constructor with which driver d is contracted at
Grand Prix t.
    The constructor component entering a driver’s performance predictor is therefore
determined by an observed assignment. When a driver changes constructors, the as-
signment variable zd,t changes accordingly. Additive decompositions into individual and
organizational components connected through observed assignments are familiar from
two-way worker-firm models (Abowd et al., 1999; Bonhomme et al., 2023; Cheng et al.,
2025). The proposed model differs by allowing both component systems to evolve over
time and by using them jointly to generate a continuous outcome and a partial ranking
outcome.


                                                   7

   The shared driver–constructor component enters the qualifying predictor directly.
In the race equation, its contribution is scaled by β1 , while β2 captures the association
between the driver’s starting-grid position gd,t and latent race performance. Because
the grid is determined by qualifying, the race equation describes the contribution of
driver and constructor abilities to the race ranking conditional on starting position. The
coefficients β1 and β2 jointly determine the relative contributions of the shared ability
component and grid position to latent race performance.
   We impose the same driver and constructor states in the qualifying and race equa-
tions rather than introducing outcome-specific abilities. This is an important restriction:
driver and constructor abilities are interpreted as shared characteristics that affect both
one-lap qualifying performance and sustained race performance, although the two out-
comes have different observation equations.
   Conditional on the driver and constructor abilities and, for the race outcome, grid
position, we assume that the qualifying and race errors are independent. The errors
represent the remaining outcome-specific variation not explained by the modeled latent
states and observed grid position.
   Driver and constructor abilities vary over Grand Prix weekends. We model their
evolution using separate random-walk state equations:

                     (d)                            (a)     (a) iid
                  if id,t = 1 :   ad,t = ad,t−1 + ϵd,t ;   ϵd,t ∼ N (0, σ (a) );
                                                                                       (8)
                     (d)
                  if id,t = 0 :   ad,t = ad,t−1 ,
                     (k)                            (c)     (c) iid
                  if ik,t = 1 :   ck,t = ck,t−1 + ϵk,t ;   ϵk,t ∼ N (0, σ (c) );
                                                                                       (9)
                     (k)
                  if ik,t = 0 :   ck,t = ck,t−1 ,
                                                   
                                       iid
                                  ad,0 ∼ N ā, ς (a) ,                                (10)
                                                   
                                       iid
                                  ck,0 ∼ N c̄, ς (c) ,                                (11)

where the ability of driver d remains constant when the driver does not participate in
Grand Prix t. The same mechanism applies to a constructor that does not participate.
   Random-walk dynamics allow driver and constructor abilities to change gradually
without imposing mean reversion or a deterministic time profile. Stochastic state evo-
lution is standard in Bayesian dynamic generalized linear and state-space models (West
et al., 1985; Gamerman, 1998; Chan and Strachan, 2023). Existing dynamic ranking
models also allow entity-specific latent states to vary over time, but generally evolve a
single class of states associated with the ranked entities. Here, driver and constructor


                                                8

abilities form two separately evolving states linked by the observed assignment structure.
The assumptions of uncorrelated innovations in the state equations can be relaxed. In
Section 3, we introduce correlated driver innovations and correlated constructor innova-
tions that impose the restrictions required for the dynamic decomposition.
    Equations (1)-(11) jointly define the proposed state-space model. The observation
equations combine a continuous qualifying outcome and a partial ranking race outcome
using outcome-specific sampling distributions. Both outcomes depend on shared driver
and constructor states, while the observed assignment zd,t determines which constructor
state enters each driver’s predictor. The two state variables evolve separately over Grand
Prix weekends. Relative to static mixed-outcome models, the shared latent components
are dynamic; relative to dynamic ranking models, the ranking is analyzed jointly with
a continuous outcome. In many latent-factor models, the relationship between latent
factors and observed outcomes is estimated through factor loadings. In the proposed
model, the relevant driver and constructor components are instead determined by the
observed driver–constructor assignments. The identification restrictions required to sep-
arate these components are developed in the following section.



3     Identification and Bayesian Inference
Identification in the proposed model involves several related requirements. Dynamic
latent-state models require restrictions that determine the locations and scales of the
states. The partial ranking likelihood introduces additional invariances because rank-
ings depend on relative rather than absolute latent performances. Finally, the additive
decomposition of the shared predictor into separately evolving driver and constructor
abilities creates a further identification problem. We address these requirements us-
ing the joint-outcome likelihood, parameter restrictions implemented through the prior
specification, and variation in observed driver–constructor assignments.
    The model in equations (1)–(11) implies the following decomposition of the joint log
likelihood:
                                                           T X
                                                             D
                                                                                                !
                                                                                         
                                                                         (d) (q)
                                                           X
     ℓ Q, R | A, C, I (d) , σ (q) , F (r) , β, σ (r) =         ℓ qd,t | id,t , µd,t , σ (q)
                                                           t=1 d=1
                                                                                                    (12)
                                                           T                          
                                                                              (r)
                                                           X
                                                         +   ℓ r t | f (r) , µt , σ (r) ,
                                                           t=1




                                                     9

where Q = {q1,1 , . . . , qD,T } and R = {r 1 , . . . , r T } are the set of all observed outcomes;
              (d)   (d)                                             (r)
I (d) = {i1,1 , . . . , iD,T } and F (r) = {f 1 , . . . , f T } are the set of assignment indicators;
and A = {a1,1 . . . , aD,T } and C = {c1,1 . . . , cK,T } are the set of latent state variables.
    The first part in (12) corresponds to the qualifying observation equation and can be
written in more detail as:
                                                                               
                          (d)                      (q)                  (q)
                    if id,t = 1 :        ℓ qd,t | µd,t , σ (q) = log N µd,t , σ(q) ;
                                                                                                     (13)
                          (d)
                    if id,t = 0 :        ℓ (qd,t ) = 0.

The second part of the joint log likelihood corresponds to the race observation equation.
The two likelihood contributions use outcome-specific sampling distributions but de-
pend on the same evolving driver and constructor abilities. The joint-outcome structure
therefore allows both the continuous qualifying outcomes and the partial race rankings
to inform the shared latent states.
    The Gumbel distribution in equation (2) also provides a convenient random-utility
representation of the race ranking. When its scale parameter σ (r) is fixed at one, the
Plackett-Luce model provides an analytical solution for the race log likelihood (Glickman
and Hennessy, 2015):

                                                      t −1
                                                       UX                    Ut                
                                         (r)                     (r)                       (r)
                                                                             X
                                (r)
                     ℓ rt | f         , µt         =           µ̈u,t − log           exp µ̈u′ ,t ,   (14)
                                                        u=1                  u′ =u

where
                                          D
                                 (r)                   (r)
                                          X
                                µ̈u,t =            µd,t 1 (rd,t = Ut + 1 − u) ,                      (15)
                                          d=1

        (r)                                                         (r)
with µd,t set to some arbitrary quantity if fd,t equals zero. Recall that a lower per-
                    (r)
formance value µd,t corresponds to a better outcome. Hence, for a given race, equa-
tion (14) factors the race likelihood into the probability that the driver finishing last
is outperformed by all others, the probability that the driver finishing second-to-last is
outperformed by everyone except the driver finishing last, and so on.
    Fixing the Gumbel scale at one normalizes the scale of the latent race performances.
Consequently, the coefficients β1 and β2 determine the magnitude of the shared ability
and grid-position contributions relative to the residual variation implied by the ranking
model. We refer to this unexplained outcome-specific variation as the chance component.
This term does not denote pure luck; it collects variation in the observed outcomes that



                                                               10

is not explained by the modeled abilities and observed grid position.
    The race likelihood in equation (14) identifies relative rather than absolute latent race
                                                                                             (r)
performances. Adding the same arbitrary quantity to all race performance variables µd,t
leads to the same likelihood. The ranking likelihood therefore does not determine the
location of the latent performances. The joint modeling of qualifying times and race
rankings provides additional information on the shared driver and constructor states.
Because the continuous qualifying equation depends on the same abilities as the race
equation, the joint-outcome likelihood restricts common shifts in the shared latent com-
ponents that could not be determined from the ranking likelihood alone. The fixed
Gumbel scale and the restrictions introduced in this section complete the location and
scale normalization required for the ranking component.
    The additive decomposition of the performance predictors creates an additional iden-
tification problem. Adding an arbitrary quantity to all driver abilities and subtracting
the same quantity from all constructor abilities leaves both qualifying and race perfor-
mance predictors unchanged. The joint likelihood therefore cannot distinguish between
these parameter values without further restrictions. This difficulty is additional to the
identification requirements arising from the dynamic states and partial ranking likeli-
hood. The proposed model must identify not only evolving latent performance, but also
its decomposition into two separately evolving states.
    We address the above-mentioned invariance by imposing sum-to-zero restrictions
on the driver and constructor abilities at every Grand Prix, as well as on their initial
abilities:
                            D
                            X               K
                                            X              D
                                                           X              K
                                                                          X
                                  ad,t =          ck,t =         ad,0 +         ck,0 = 0.   (16)
                            d=1             k=1            d=1            k=1

Similar linear constraints are used to identify ability parameters in dynamic ranking
models through prior distributions. In particular, we introduce negative correlations in
the variance-covariance matrices of the driver and constructor innovations (Glickman
and Hennessy, 2015):
                                                                
              (a)
                      
                                  (a)
                                            1(a)           1
             ϵt = π       σ (a) ϵ̆t
                               ;       0,   ϵ̆t ∼ N  I Vt − J Vt      ,                     (17)
                                          1 − 1/Vt         Vt
                                                                   
              (c)
                   
                     (c) (c)
                             
                                 (c)         1                1
             ϵt = π σ ϵ̆t ; ϵ̆t ∼ N 0,               I Wt −     J Wt    ,                   (18)
                                         1 − 1/Wt           Wt

where π (·) assigns the unscaled innovations to the respective drivers or constructors
who participate at Grand Prix t. Vt and Wt are the numbers of participating drivers


                                                           11

and constructors at Grand Prix t, and I and J denote the identity matrix and matrix
of ones. The matrices I Vt − V1t J Vt and I Wt − W1t J Wt introduce the negative innovation
correlations required to preserve the zero sums, while the divisions to 1 − 1/Vt and
1 − 1/Wt enforce standard Normal marginal variances. The parameters σ (a) and σ (c)
scale the driver and constructor innovations.
   The same construction is implemented for the initial abilities:
                                                               
                        (a)                       1           1
                 a0 = ς ă0 ; ă0 ∼ N 0,                 ID − JD    ,                   (19)
                                              1 − 1/D        D
                                                              
                                                 1           1
                 c0 = ς (c) c̆0 ; c̆0 ∼ N 0,           IK − JK     .                    (20)
                                             1 − 1/K         K

   The sum-to-zero restrictions determine the relative locations of the driver and con-
structor states, but the observed driver–constructor assignments must also contain suf-
ficient information to separate the two components. Drivers contracted to the same
constructor share the same constructor ability at a given Grand Prix, while retain-
ing different driver abilities. Therefore, differences between teammates are informative
about the driver component. When a driver changes constructor, the same driver state
becomes associated with a different constructor state, helping to distinguish persistent
driver performance from constructor performance over time.
   Separating driver and constructor abilities requires variation in the observed driver–
constructor assignments. In particular, some drivers must compete for different con-
structors over the sample, creating the variation needed to distinguish changes in driver
ability from changes in constructor ability. Such switches need not occur frequently or
between every pair of constructors. This role of mobility in identifying two-way effects
is closely related to the worker-firm literature (Abowd et al., 1999; Bonhomme et al.,
2023; Cheng et al., 2025).
   The sum-to-zero restrictions are also natural in the context of Formula One. Both
standardized qualifying times and race rankings contain information about relative per-
formance. Joint shifts in all driver abilities or all constructor abilities therefore have no
direct interpretation in the observed outcomes. Under the Grand Prix-specific centered
parameterization, a driver ability of zero corresponds to the average relative driver ability
among the competitors represented at time t, and a constructor ability of zero corre-
sponds to the corresponding average relative constructor ability. The abilities should
therefore be interpreted as deviations from the relevant Grand Prix-specific averages
rather than as absolute measures of performance.


                                             12

    The grid variable gd,t is the driver’s starting position demeaned within race t. De-
meaning places grid position on a relative scale, accounts for fluctuations in the number
of drivers on the grid, and makes its interpretation compatible with the centered driver
and constructor abilities. A value below zero indicates a starting position better than
the average grid position at that race. Similarly, the zero-mean random walks prevent
arbitrary shifts in the average driver and constructor abilities over time. This common
relative scale facilitates interpretation of the states and allows the contributions of driver
and constructor abilities to be compared using posterior summaries.
    The joint prior for the model in equations (1)–(11) is given by:
                        (a) (c)                                                        
                      p Ĕ , Ĕ , ă0 , c̆0 , σ (a) , σ (c) , ς (a) , ς (c) , σ (q) , β̆ .                      (21)

                                                                                    (a)            (c)
The prior distributions for the unscaled ability innovations Ĕ                           and Ĕ         , as well as
for the unscaled initial abilities ă0 and c̆0 , have already been introduced as part of the
identification restrictions.
    For the standard deviations of the driver and constructor ability innovations and
initial abilities, we use the standardization of the qualifying times to determine an ap-
propriate prior scale:
                                σ (a) , σ (c) , ς (a) , ς (c) ∼ N(0,∞) (0, 1) .                                 (22)

These truncated standard Normal priors shrink the state innovation and initial-state
scales toward zero while allowing substantial variation relative to the standardized qual-
ifying outcome. Expected performance is therefore primarily determined by the latent
abilities, while fluctuations around that expected performance are represented by the
outcome-specific residual components.
    The priors assign the same marginal distributions to the corresponding driver and
constructor scale parameters. They are therefore symmetric at the component-scale
level. This symmetry avoids imposing an explicit prior ordering between driver and
constructor variability.
    Next, we propose a standard Normal prior on the qualifying standard deviation:

                                         σ (q) ∼ N(0,∞) (0, 1) .                                                (23)

This prior allows the continuous qualifying outcomes to fluctuate around their expected
values on the standardized outcome scale. The parameter σ (q) measures residual quali-
fying variation not explained by the shared driver and constructor abilities.


                                                      13

    Lastly, the race performance coefficients β1 and β2 share the same truncated Normal
prior:
                             β = κβ̆,    β̆ ∼ N(0,∞) (0, I 2 ) ,                      (24)

where the choice of κ defines the tightness of the distribution. The truncation ensures
positive effects of the combined abilities and grid positions on the latent race perfor-
mances under the sign convention used in the model. Assigning the same marginal prior
to both coefficients treats the shared ability component and demeaned grid position
symmetrically at the coefficient level. Since the Gumbel scale is fixed at one, the magni-
tudes of β1 and β2 determine the contribution of the systematic race predictor relative
to the residual variation implied by the ranking likelihood. Setting κ to five permits the
race ranking to be strongly associated with either the shared ability component or grid
position while retaining regularization of extreme coefficient values.
    The priors in (21) are weakly informative in the sense that they provide mild regu-
larization on scales defined relative to the standardized qualifying outcomes. Still, their
influence should be assessed relative to the likelihood and the induced prior predictive
behavior of the model.
    The model is estimated using Stan’s No-U-Turn Sampler (NUTS) (Hoffman et al.,
2014), a Hamiltonian Monte Carlo algorithm suitable for high-dimensional and differen-
tiable posterior distributions. The model combines a non-Gaussian ranking likelihood,
dynamic latent states, and correlated Gaussian constructions that impose the identifi-
cation restrictions. NUTS permits joint posterior inference for the latent abilities, state
innovation scales, observation parameters, and race coefficients while retaining the full
posterior uncertainty.
    We use NUTS rather than a standard Kalman filter because the partial ranking
observation equation is not linear and Gaussian. Variational inference could provide
a computationally faster approximation, but common variational families may under-
estimate posterior uncertainty or inadequately represent complex posterior dependence
(Blei et al., 2017; Lichter et al., 2024). For the present application, we therefore use
MCMC inference as the primary estimation method.




                                            14

4        Empirical Application: The Formula One Hy-
         brid Era
We apply the model introduced in Sections 2–3 to qualifying and race outcomes from
the Formula One hybrid era, spanning eight seasons from 2014 to 2021. This period was
the most recent fully completed regulatory era at the outset of the project. An era refers
to a period during which the principal technical regulations remain broadly comparable
across seasons, for example with respect to engine specifications (Bhambwani, 2023).
The sample contains 160 Grand Prix weekends across 30 circuits, involving 51 drivers
and 12 constructors after accounting for constructor rebrandings.


4.1      Data and identifying variation
The observed driver–constructor assignments provide the variation required to separate
the two dynamic ability components. At a given Grand Prix, drivers contracted to
the same constructor share a constructor state but have separate driver states. Across
Grand Prix weekends, driver movements between constructors associate the same driver
with different constructor states. These teammate comparisons and assignment changes
jointly provide information about the driver–constructor decomposition.
    Figures 1 and 2 present the observed qualifying times and race ranks for Vettel,
Verstappen, and Leclerc. All three drivers changed constructors during the hybrid era,
as indicated by the vertical lines.
    The observed qualifying times and race ranks vary substantially over the Grand
Prix weekends. Some changes occur gradually while a driver remains with the same
constructor, while other changes coincide with a constructor change. For Vettel, both
outcomes generally deteriorate after his move from Ferrari to Aston Martin. Verstap-
pen’s outcomes improve sharply after moving from Toro Rosso to Red Bull and continue
to improve during his time with Red Bull. Leclerc’s qualifying times and race ranks also
improve following his move from Sauber to Ferrari.
    These patterns illustrate the empirical difficulty addressed by the model. Abrupt
changes around driver movements may contain information about constructor ability,
while gradual changes within an assignment may reflect changes in the driver, con-
structor, or both. These descriptive results are not sufficient to determine the relevant
decomposition, particularly because driver and constructor abilities evolve simultane-
ously.


                                           15

          Figure 1: Qualifying times for Vettel, Verstappen, and Leclerc
The y-axes show standardized fastest qualifying lap times and the x-axes show Grand
Prix weekends. The vertical red lines indicate constructor changes. Lower values corre-
spond to better qualifying outcomes.




             Figure 2: Race ranks for Vettel, Verstappen, and Leclerc
The y-axes show official race ranks and the x-axes show Grand Prix weekends. The
vertical red lines indicate constructor changes. Lower values correspond to better race
outcomes.




                                          16

4.2     Posterior computation
We estimate the model using the NUTS algorithm. The results are based on four MCMC
chains, each consisting of 2000 warm-up iterations and 2000 sampling iterations. Conver-
gence is assessed using chain-specific and parameter-specific diagnostics recommended
for Stan.
   At the chain level, we monitor divergent transitions, maximum-treedepth exceedances,
and the Bayesian fraction of missing information (BFMI). Divergent transitions indi-
cate that the sampler has not explored part of the posterior density, while maximum-
treedepth exceedances indicate potential computational inefficiency. BFMI values below
0.3 indicate potentially poor exploration of the marginal energy distribution.
    At the parameter level, we evaluate the potential scale-reduction factor, R,
                                                                              b and
the bulk and tail effective sample sizes. We require R
                                                     b values below 1.01 and effective
sample sizes of at least 400. The estimation does not lead to divergent transitions or
maximum-treedepth exceedances, all BFMI values exceed 0.3, and the parameter-specific
diagnostics satisfy the above-mentioned criteria.


4.3     Dynamic driver–constructor decomposition
The principal empirical output of the model is the decomposition of shared Formula One
performance into separately evolving driver and constructor abilities. Figure 3 illustrates
this decomposition for Mercedes during the 2021 season. Hamilton and Bottas were both
contracted to Mercedes, so their qualifying and race outcomes depend on separate driver
states but the same constructor state.
   The top panel of Figure 3 compares the observed outcomes with their posterior
summaries. Hamilton generally achieves better qualifying times and race ranks than
Bottas, and this difference is also reflected in the fitted outcomes. The credible in-
tervals remain relatively wide for individual Grand Prix weekends, particularly for the
race rankings. The bottom panel presents the corresponding decomposition. Hamilton’s
posterior mean ability is generally better than Bottas’s, although the credible intervals
indicate substantial uncertainty about the magnitude of this difference. Both driver abil-
ities evolve relatively gradually during the season. Hamilton’s ability improves slightly,
whereas Bottas’s ability deteriorates slightly.
   The Mercedes constructor ability exhibits larger within-season movements than ei-
ther driver trajectory. Because Hamilton and Bottas share this state, common move-
ments in their qualifying and race outcomes provide information about the constructor


                                            17

                         (a) Race ranks and qualifying times




                         (b) Driver and constructor abilities

 Figure 3: Dynamic decomposition of Mercedes performance in the 2021 season
The x-axes show Grand Prix weekends. In panel a), the first row presents observed
race ranks in grey and posterior medians in pink, including middle 90 percent credible
intervals, for races finished by Hamilton and Bottas. The second row presents observed
standardized qualifying times in grey and posterior means in pink, including middle 90
percent credible intervals. Panel b) presents the posterior mean abilities of Hamilton,
Bottas, and Mercedes, including middle 90 percent credible intervals. Lower values
correspond to better ability.




                                          18

component, while persistent differences between them provide information about the
separate driver components. The model therefore does not attribute every change in an
individual driver’s outcomes to that driver alone.
   For much of the season, the Mercedes constructor component also has a larger abso-
lute posterior mean than either driver component. Within this example, the constructor
therefore makes a substantial contribution to the shared performance predictor. We note
that these comparisons are conditional on the model, the relative zero-centered scale,
and the posterior uncertainty surrounding all three states.


4.4     Abilities across the hybrid era
Figures 4 and 5 extend the decomposition to selected drivers and constructors across the
full hybrid era. The selected trajectories indicate that driver abilities are generally more
stable than constructor abilities. This pattern is consistent with the Mercedes example
but is not imposed by the symmetric component-scale priors. The model nevertheless
allows drivers to improve or deteriorate gradually. Verstappen provides the clearest
example of sustained improvement during the hybrid era, while Hamilton’s posterior
mean ability also improves more moderately over time.
   Constructor abilities exhibit more pronounced changes within and across seasons.
Mercedes begins the hybrid era with a particularly strong constructor state, while Red
Bull gradually improves its performance. Ferrari’s constructor ability deteriorates during
the middle of the sample before becoming more stable toward the end of the period. The
figures therefore illustrate two different forms of dynamic variation. Driver trajectories
tend to move gradually, whereas constructor trajectories contain larger and sometimes
more abrupt changes. This does not by itself establish that constructors always con-
tribute more to performance. Relative contribution depends on the posterior levels,
dispersion, and evolution of both components for each driver–constructor assignment.
For several combinations, however, the assigned constructor component has a larger
absolute contribution to the shared predictor than the corresponding driver component.


4.5     Posterior predictive assessment
We next assess whether the proposed model can reproduce the two heterogeneous out-
come types. For continuous qualifying outcomes, uncertainty can be summarized using
posterior means and credible intervals. Such pointwise summaries are less informative
for race rankings because the ranks within each race are jointly constrained: assigning

                                            19

                  Figure 4: Driver abilities during the hybrid era
The y-axes show posterior mean driver abilities, including middle 90 percent credible
intervals. Lower values correspond to better ability. The x-axes show Grand Prix week-
ends from the first to the last Grand Prix entered by each driver during the hybrid era.
The vertical grey lines mark the first Grand Prix of each season.




                                          20

               Figure 5: Constructor abilities during the hybrid era
The y-axes show posterior mean constructor abilities, including middle 90 percent cred-
ible intervals. Lower values correspond to better ability. The x-axes show Grand Prix
weekends from the first to the last Grand Prix entered by each constructor during the
hybrid era. The vertical grey lines mark the first Grand Prix of each season.




                                          21

one driver to a particular rank necessarily changes the ranks available to the remain-
ing drivers. We therefore use complete replicated outcome sequences drawn from the
posterior predictive distribution.
   Figure 6 compares Verstappen’s observed race ranks with eight replicated race se-
quences. In this figure, each panel represents one realization of the ranking process over
the season. Variation across the panels reflects posterior predictive variability, which
combines uncertainty about the model parameters and latent states with outcome-
specific residual variation. The posterior predictive draws generally characterize the
Verstappen–Red Bull pairing as a leading competitor, with most replicated outcomes
concentrated near the top of the field. The observed sequence is nevertheless more dom-
inant: Verstappen ranks within the top two in all but one of the included races, whereas
several replicated sequences contain more outcomes around fifth place or below.
   The differences among the replicated panels show that the model implies substan-
tial predictive variability for individual race outcomes. They also reveal a systematic
feature of the fit: although the model places Verstappen and Red Bull among the lead-
ing competitors, it tends to understate the frequency with which this pairing occupies
the very top ranks. This leading driver–constructor pairing between Verstappen and
Red Bull during the 2021 season enables the assessment of the model near the top of
the race-ranking distribution. Corresponding checks for Alonso in the 2021 Alpine and
Mazepin in the 2021 Haas are presented in Appendix A, allowing the model’s behavior
to be compared in a different part of the race-ranking distribution.
   Figure 7 aggregates the ranks across the 2021 season, and presents the Grand Prix-
level comparison. This comparison provides additional information since a replicated
rank does not need to match the observed rank at the same race, even if the obtained
seasonal ranking distribution is similar. The aggregated display confirms the conclusion
from the Grand Prix-level assessment. The replicated distributions place substantial
probability on leading ranks, but they contain more outcomes around fifth place or below
than the observed distribution. The model therefore reproduces Verstappen’s general
position near the front of the field but does not fully reproduce the concentration of his
observed outcomes in the top two positions.
   Figures 8 and 9 present the corresponding checks for qualifying times. The repli-
cated qualifying sequences exhibit substantial Grand Prix-level variation, but the ob-
served qualifying outcomes do not stand out systematically from the posterior predic-
tive draws. The agreement is particularly clear in the aggregated display, where the
replicated seasonal distributions are similar to the observed distribution.


                                           22

Figure 6: Grand Prix-level race posterior predictive assessment for Verstappen in
the 2021 Red Bull
The top-left panel shows the observed race ranks. Each remaining panel shows one com-
plete replicated sequence drawn from the posterior predictive distribution after thinning
to eight draws. Each bar represents Verstappen’s race rank at the corresponding Grand
Prix.




                                           23

Figure 7: Aggregated race posterior predictive assessment for Verstappen in the
2021 Red Bull
The top-left histogram shows the observed distribution of race ranks. Each remaining
histogram shows one replicated seasonal distribution drawn from the posterior predictive
distribution after thinning to eight draws. Each bar represents the number of races in
which Verstappen obtained the corresponding rank.




                                          24

Figure 8: Grand Prix-level qualifying posterior predictive assessment for Verstap-
pen in the 2021 Red Bull
The top-left panel shows the observed standardized qualifying times. Each remaining
panel shows one complete replicated sequence drawn from the posterior predictive distri-
bution after thinning to eight draws. Each bar represents Verstappen’s qualifying time
at the corresponding Grand Prix.




                                          25

Figure 9: Aggregated qualifying posterior predictive assessment for Verstappen in
the 2021 Red Bull
The top-left histogram shows the observed distribution of standardized qualifying times.
Each remaining histogram shows one replicated seasonal distribution drawn from the
posterior predictive distribution after thinning to eight draws.




                                          26

    For the selected pairing, the model therefore reproduces the continuous qualifying
outcome more closely than the upper tail of the race-ranking outcome. The difference
may be related to the distinct observation models: qualifying times are modeled using a
Normal distribution, whereas the race outcome is generated through a Gumbel random-
utility representation and the resulting Plackett-Luce likelihood. The results reported
in Appendix A indicate whether the same discrepancy is present for middle- and lower-
performing pairings.


4.6        Uncertainty in the latent abilities
Figure 10 summarizes uncertainty in the estimated driver and constructor states using
their posterior standard deviations over time. Posterior uncertainty for both driver and
constructor abilities is generally higher near the beginning and end of the sample and
lower in the middle. This pattern follows from smoothing in a state-space model: states
in the interior of the sample are informed by observations both before and after the
corresponding Grand Prix, whereas states near the boundaries have less information on
one side. The posterior standard deviations of constructor abilities are generally higher
than those of driver abilities. This indicates that the constructor states are estimated
less precisely under the current model and data. The reported posterior uncertainty
partly reflects variation in constructor ability, but it also depends on the effective num-
ber of observations, the assignment structure, and uncertainty in the remaining model
parameters.
    The application illustrates the three principal features of the proposed model. The
continuous qualifying outcome and partial race ranking jointly inform shared latent
states; these states are decomposed into separately evolving driver and constructor abil-
ities; and the resulting trajectories permit their contributions to be compared over time.
The posterior predictive assessment indicates that the model reproduces qualifying out-
comes reasonably well in the examined cases, while the race-ranking component has
greater difficulty reproducing the sustained dominance of a leading driver–constructor
pairing.



5     Conclusion
We propose a Bayesian state-space model that decomposes observed Formula One out-
comes into dynamic driver and constructor abilities. The model jointly analyzes two


                                            27

        Figure 10: Posterior uncertainty in driver and constructor abilities
Each non-bold line shows the posterior standard deviation of an individual driver’s ability
on the left or constructor’s ability on the right. The bold lines represent the average
posterior standard deviation across participating drivers or constructors at each Grand
Prix. Nonparticipating drivers and constructors are excluded from the corresponding
averages.


heterogeneous outcome types: standardized qualifying times, modeled as continuous
outcomes, and race results, modeled as partial rankings. Both outcomes depend on the
same dynamic driver and constructor states, while retaining outcome-specific sampling
distributions.
   The proposed model provides a dynamic decomposition of shared latent performance.
Driver and constructor abilities are represented by two separately evolving states, and
the observed contractual assignments determine which constructor ability enters each
driver’s performance predictor. Identification of this decomposition combines informa-
tion from the joint-outcome likelihood, sum-to-zero restrictions implemented through the
prior specification, and variation in driver–constructor assignments over time. The as-
signment structure is particularly important because teammate comparisons and driver
movements between constructors provide information for separating the two latent com-
ponents.
   We apply the model to qualifying and race outcomes from the Formula One hybrid
era between 2014 and 2021. The posterior estimates indicate that driver abilities are
generally more stable over time, although some drivers exhibit sustained improvement
or deterioration. Constructor abilities show larger movements within and across sea-



                                            28

sons and, for several driver–constructor combinations, make a larger contribution to the
shared performance predictor. The decomposition also separates persistent differences
between teammates from changes that are shared by drivers contracted to the same
constructor. The posterior predictive assessment reproduces the qualifying outcomes
relatively well in the examined cases, while the race-ranking model generates greater
variability and does not fully reproduce the sustained dominance of a leading driver–
constructor pairing.
   The model combines elements from mixed-outcome latent-variable models, dynamic
ranking models, and assignment-based two-way decompositions within a common Bayesian
state-space framework. Although the model is developed for Formula One, the same
structure may be useful in other settings where heterogeneous longitudinal outcomes
depend jointly on separately evolving individual and group effects and where group
memberships change over time. Examples include organizational outcomes and other
team-based competitions in which the contributions of individuals and the groups to
which they are assigned are both of substantive interest.



References
Abowd, J. M., F. Kramarz, and D. N. Margolis (1999). High wage workers and high
  wage firms. Econometrica 67 (2), 251–333.

Bell, A., J. Smith, C. E. Sabel, and K. Jones (2016). Formula for success: Multilevel
  modelling of Formula One Driver and Constructor performance, 1950–2014. Journal
  of Quantitative Analysis in Sports 12 (2), 99–112.

Bhambwani, R. N. (2023). The Evolution of Formula 1 Engines: From Water Pumps to
  Hybrids.

Bhat, C. R. (2015). A new generalized heterogeneous data model (GHDM) to jointly
  model mixed types of dependent variables. Transportation Research Part B: Method-
  ological 79, 50–77.

Blei, D. M., A. Kucukelbir, and J. D. McAuliffe (2017). Variational inference: A review
  for statisticians. Journal of the American statistical Association 112 (518), 859–877.

Bonhomme, S., K. Holzheu, T. Lamadon, E. Manresa, M. Mogstad, and B. Setzler



                                          29

  (2023). How much should we trust estimates of firm effects and worker sorting?
  Journal of Labor Economics 41 (2), 291–322.

Cattelan, M., C. Varin, and D. Firth (2013). Dynamic Bradley–Terry modelling of
  sports tournaments. Journal of the Royal Statistical Society: Series C (Applied Statis-
  tics) 62 (1), 135–150.

Chan, J. C. and R. W. Strachan (2023). Bayesian state space models in macroecono-
  metrics. Journal of Economic Surveys 37 (1), 58–75.

Cheng, X., S. C. Ho, and F. Schorfheide (2025, July). Optimal estimation of two-
  way effects under limited mobility. NBER Working Paper 34014, National Bureau of
  Economic Research.

de l’Automobile, F. I. (2021). 2021 Formula One sporting regulations. Issue 11, 12 July
  2021, Article 36.2. Accessed 27 July 2026.

Dong, P., R. Han, B. Jiang, and Y. Xu (2026). Statistical ranking with dynamic covari-
  ates. Journal of the Royal Statistical Society: Series B (Statistical Methodology) 88 (1),
  221–238.

Dunson, D. B. (2000). Bayesian latent variable models for clustered mixed outcomes.
  Journal of the Royal Statistical Society: Series B (Statistical Methodology) 62 (2),
  355–366.

Eichenberger, R. and D. Stadelmann (2009). Who is the best Formula 1 driver? an
  economic approach to evaluating talent. Economic Analysis and Policy 39 (3), 389–
  406.

Engbom, N., C. Moser, and J. Sauermann (2023). Firm pay dynamics. Journal of
  Econometrics 233 (2), 396–423.

Gamerman, D. (1998). Markov chain monte carlo for dynamic generalised linear models.
  Biometrika 85 (1), 215–227.

Glickman, M. E. and J. Hennessy (2015). A stochastic rank ordered logit model for rating
  multi-competitor games and sports. Journal of Quantitative Analysis in Sports 11 (3),
  131–144.



                                            30

Gueorguieva, R. V. and A. Agresti (2001). A correlated probit model for joint modeling
  of clustered binary and continuous responses. Journal of the American Statistical
  Association 96 (455), 1102–1112.

Henderson, D. A. and L. J. Kirrane (2018). A comparison of truncated and time-weighted
  Plackett–Luce models for probabilistic forecasting of Formula One results. Bayesian
  Analysis 13 (2), 335–358.

Hoffman, M. D., A. Gelman, et al. (2014). The No-U-Turn sampler: adaptively setting
  path lengths in Hamiltonian Monte Carlo. J. Mach. Learn. Res. 15 (1), 1593–1623.

Holý, V. and J. Zouhar (2022). Modelling time-varying rankings with autoregressive
  and score-driven dynamics. Journal of the Royal Statistical Society: Series C (Applied
  Statistics) 71 (5), 1427–1450.

Iacopini, M., E. O’Neill, and L. Rossini (2026). Static and dynamic BART for rank-order
  data. Journal of Business & Economic Statistics. Published online.

Lichter, J., P. F. Wiemann, and T. Kneib (2024). Variational inference: uncertainty
  quantification in additive models. AStA Advances in Statistical Analysis 108 (2), 279–
  331.

Moustaki, I. and M. Knott (2000). Generalized latent trait models. Psychometrika 65 (3),
  391–411.

Seedorff, N., G. Brown, B. Scorza, and C. A. Petersen (2023). Joint bayesian longi-
  tudinal models for mixed outcome types and associated model selection techniques.
  Computational Statistics 38 (4), 1735–1769.

van Kesteren, E. and T. Bergkamp (2023). Bayesian Analysis of Formula One Race Re-
  sults: Disentangling Driver Skill and Constructor Advantage. Journal of Quantitative
  Analysis in Sports 19 (4), 273–293.

West, M., P. J. Harrison, and H. S. Migon (1985). Dynamic generalized linear models
  and bayesian forecasting. Journal of the American Statistical Association 80 (389),
  73–83.

Yamauchi, S. (2021). Dynamic Plackett–Luce model for ranked data: Application to the
  rating of Formula One drivers. Working paper, version dated February 14, 2021.


                                          31

A      Posterior predictive checks
In this appendix, we present additional posterior predictive checks for Alonso in the 2021
Alpine (medium competitor) and for Mazepin in the 2021 Haas (bottom competitor):




            Figure A.1: Race PPC for Alonso (Alpine) in 2021 season




                                           32

Figure A.2: Aggregated Race PPC for Alonso (Alpine) in 2021 season




   Figure A.3: Qualifying PPC for Alonso (Alpine) in 2021 season


                                33

Figure A.4: Aggregated Qualifying PPC for Alonso (Alpine) in 2021 season




                                  34

     Figure A.5: Race PPC for Mazepin (Haas) in 2021 season




Figure A.6: Aggregated Race PPC for Mazepin (Haas) in 2021 season

                               35

     Figure A.7: Qualifying PPC for Mazepin (Haas) in 2021 season




Figure A.8: Aggregated Qualifying PPC for Mazepin (Haas) in 2021 season

                                  36


