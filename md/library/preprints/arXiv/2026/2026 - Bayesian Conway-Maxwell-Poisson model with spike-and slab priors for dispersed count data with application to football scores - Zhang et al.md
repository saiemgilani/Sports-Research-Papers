<!-- source: library/preprints/arXiv/2026/2026 - Bayesian Conway-Maxwell-Poisson model with spike-and slab priors for dispersed count data with application to football scores - Zhang et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.18009 -->
<!-- authors: Nick Zhang, Riccardo Rastelli, Nial Friel -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Bayesian Conway-Maxwell-Poisson model with spike-and slab priors for dispersed count data with application to football scores

                                                                                                                                      De Gruyter Journal YYYY; aop



                                           Research Article

                                           Nick Zhang*, Riccardo Rastelli, and Nial Friel

                                           Bayesian Conway-Maxwell-Poisson model
                                           with spike-and-slab priors for dispersed
                                           count data with application to football
                                           scores
                                           https://doi.org/10.1515/sample-YYYY-XXXX
                                           Received Month DD, YYYY; revised Month DD, YYYY; accepted Month DD, YYYY

                                           Abstract: Statistical modelling for goals scored in football is typically achieved using the Poisson distribution
                                           and its variants. Here we propose a Bayesian framework for modelling under- and over-dispersion in count
                                           data by combining the Conway-Maxwell-Poisson (CMP) likelihood with a spike-and-slab (SAS) prior on
arXiv:2607.18009v1 [stat.ME] 20 Jul 2026




                                           unit-specific dispersion parameters. The proposed methodology generalizes Poisson-based count data models
                                           by treating equidispersion as an explicit baseline, and offering probabilistic quantification of departures
                                           from this regime, while simultaneously estimating their magnitude. Posterior inference is performed through
                                           a tailored Metropolis-within-Gibbs sampler that handles the doubly-intractable likelihood and provides
                                           efficient posterior exploration. The new method is examined using simulated data to confirm its ability to
                                           capture non-equidispersion, and applied to English Premier League (EPL) data. Dispersion is modeled at the
                                           team level and linked to goal-scoring behaviour, and allows for thresholding mechanisms to distinguish teams
                                           based on their posterior probability of non-equidispersion. The results reveal heterogeneities in team-specific
                                           dispersion in the EPL, and demonstrate improvements in both model fit and predictive performance with
                                           respect to the standard Poisson model.

                                           Keywords: Conway-Maxwell-Poisson distribution, doubly-intractable likelihood, Bayesian methodology,
                                           spike-and-slab priors, dispersed count data


                                           1 Introduction
                                           Football outcomes modelling is commonly divided into result-based approaches, typically through some
                                           categorical distribution, or goal-based approaches, based on discrete distributions for count data (Egidi and
                                           Torelli, 2021), which will be the focus of the current work. Some of the key assumptions underlying this
                                           class of models are the distributional form of the likelihood, the specification of the model’s parameters,
                                           and the dependence structure of the two scores in a match.
                                               In the vast majority of the literature, goal-based approaches assume an underlying Poisson distribution,
                                           a natural choice whenever modelling low-count discrete events such as football goals. Its usage can be
                                           traced back to Moroney (1951), who first proposes its application for football score analysis. One of the
                                           assumptions of the Poisson likelihood is the equidispersion of the observations, whereby the mean and
                                           variance are equal. The Negative Binomial distribution, which allows for overdispersion, has been studied
                                           in the literature to address this assumption (e.g. Pollard, 1985), although the gain in model fit is usually
                                           very minor at high levels of aggregation of goals. Similar conclusions are reached through the Weibull count


                                           *Corresponding author: Nick Zhang, University College Dublin, Department of Mathematics and Statistics, Dublin,
                                           Ireland, e-mail: nick.zhang@ucdconnect.ie
                                           Riccardo Rastelli, Nial Friel, University College Dublin, Department of Mathematics and Statistics, Dublin, Ireland
                                           Nial Friel, Insight Centre for Data Analytics, University College Dublin, Dublin, Ireland

2        N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



model of Boshnakov et al. (2017), which is able to account for both over- and under-dispersion, where no
significant dispersion is identified when aggregating over home and away goals. In this paper, we study a
more granular aggregation of goals: by examining the frequencies of goals scored by each team throughout
a season, we find substantial differences in the overall dispersion in scoring behaviour. To address this,
we consider the Conway-Maxwell-Poisson (CMP) distribution (Conway and Maxwell, 1962) which is able
to flexibly model over- and under-dispersion, and has been receiving increasing attention in the recent
statistical modelling literature. A novelty of our work is that we employ a spike-and-slab (SAS) prior
(George and McCulloch, 1993) over the dispersion parameters in the CMP distribution, motivated by the
heterogeneities between the teams in the overall magnitude and direction of non-equidispersion, defined as
departures from equidispersion. Our specification distinguishes between two regimes of the data-generating
process: an equidispersed Poisson distribution and a non-equidispersed CMP distribution. The resulting
SAS framework yields interpretable posterior probabilities of each team’s membership in either regime,
enabling a clear classification through a thresholding rule.
     As for the model’s parameters, we build upon the seminal work by Maher (1982), widely recognized as
the first one to model the scoring rate of the Poisson likelihood as functions of latent variables representing
the offensive and defensive capabilities of the two teams represented in each match. A home advantage is
often included in order to account for the higher number of goals scored by the home team. This type of
specification provides interpretable parameters, and remains to this day a foundation for countless statistical
models in football (Ridall et al., 2025; Whitaker et al., 2021) and other sports such as basketball (Ruiz and
Perez-Cruz, 2014).
     Regarding the dependence structure of the two scorelines, Maher (1982) employs two conditionally
independent Poisson distributions for the two scores in the match, with dependence arising indirectly through
the team-specific parameters. Dixon and Coles (1997) extend this framework with a focus on its predictive
capabilities, and introduce a correction parameter that captures direct dependency between the two scores.
Subsequent research has also explored relaxing the independence assumption, with alternative approaches
such as the bivariate Poisson model (Karlis and Ntzoufras, 2003) and the Skellam-based goal-difference
model (Karlis and Ntzoufras, 2009). On the other hand, Baio and Blangiardo (2010) adopt a Bayesian
hierarchical framework and assume again conditional independence, with the argument that dependence is
introduced by the mixing of the variables at the higher level of the hierarchy. Following the arguments of
Egidi et al. (2018), who note that the correlation in seasonal leagues is small or absent (McHale and Scarf,
2011), we also relax the dependence assumption, allowing for a simpler formulation of the likelihood, and
focusing on the interpretation and comparison of the CMP distribution with respect to the Poisson baseline.
     In this context, our contribution to the existing literature lies in modelling departures from equidispersion
in a robust and interpretable manner, while maintaining or improving predictive performance. Indeed, we
show that football teams display systematic heterogeneity in their scoring behaviour that is not captured
by the standard Poisson regression model’s parameters. In the literature, the usage of the CMP distribution
to model association football goals was first introduced by Piancastelli et al. (2023), as an example of a
more general framework concerning multivariate CMP constructions through the Sarmanov method. A
more direct application of the CMP distribution to a football model is recently studied by Florez et al.
(2025), where the authors generalize the classical Poisson framework by adopting the CMP distribution with
game-specific correlation random effect of the scores. Our proposed specification differs from this model in
some key aspects. First, we adopt a more parsimonious parameterisation of the model, which enhances
interpretability of the team-specific latent parameters and reduces the risk of over-parameterisation when
each season is analysed independently. This modelling choice is motivated by the substantial variability
between seasons in team composition and coaching staff, which may lead to notable changes in latent
team characteristics, whereas Florez et al. (2025) aggregate data across multiple seasons and primarily
focus on inference related to the home advantage effect in the context of the COVID-19 period. Second,
whereas (Florez et al., 2025) model dependence via correlation random effects, our applications to out-of-
sample predictive tasks motivate a specification that avoids additional dependence structures that may not
generalize well to unobserved matches. Finally, we explicitly model team-specific dispersion effects linked
to goal-scoring behaviour through a SAS prior, and introduce a thresholding mechanism to distinguish

                                            N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors    3


between non-equidispersion and equidispersion, which can be particularly relevant in seasonal analyses,
where the limited amount of observations can pose challenges to parameter identifiability.
    The proposed approach is implemented within a Bayesian framework with a tailored Metropolis-within-
Gibbs sampler for efficient posterior exploration in the presence of SAS priors and correlated parameters.
We apply the model on data from the last 5 seasons of the English Premier League (EPL), analysed
independently, and demonstrate the improved model fit and out-of-sample predictive results of the CMP
model with respect to the Poisson baseline. In each season, several teams are shown to depart from the
equidispersed setting, with a propensity for over-dispersion in the EPL.
    This paper is organized as follows. Section 2 details the CMP distribution, SAS priors and our newly
developed model; Section 3 describes details of the MCMC algorithm employed for parameter inference;
Section 4 showcases the results of the model on various simulated data settings; Section 5 provides an
example of the results on the 2023/24 season of the EPL, before extending the results to the last 5 years;
Section 6 contains a discussion on future work and concluding remarks.



2 The Conway-Maxwell Poisson Spike-and-Slab Model
2.1 The Conway-Maxwell Poisson Distribution

The Conway-Maxwell-Poisson (CMP) is a discrete distribution on the non-negative integers, and can be
seen as a two-parameter generalisation of the Poisson distribution (Conway and Maxwell, 1962), allowing
for greater flexibility by controlling for phenomena of non-equidispersion in the observations. Using the
parameterisation of Guikema and Goffelt (2008), the probability mass function for a COM-Poisson random
variable 𝑌 with parameters 𝜇 > 0 and 𝜈 ≥ 0 is defined over 𝑦 ∈ N0 as:
                                             (︂ 𝑦 )︂𝜈
                                               𝜇           1          𝑞𝑓 (𝑦 | 𝜇, 𝜈)
                              𝑓 (𝑦 | 𝜇, 𝜈) =          ∑︀∞ (︀ 𝜇𝑥 )︀𝜈 =               ,                  (1)
                                               𝑦!       𝑥=0
                                                                       𝒵𝑓 (𝜇, 𝜈)
                                                                𝑥!

where the function is commonly decomposed in two parts: an unnormalized likelihood denoted 𝑞𝑓 (𝑦 | 𝜇, 𝜈) =
                                                                             ∑︀∞
(𝜇𝑦 /𝑦!)𝜈 , and an intractable normalizing constant denoted 𝒵𝑓 (𝜇, 𝜈) = 𝑥=0 (𝜇𝑥 /𝑥!)𝜈 , independent of 𝑦.
The use of this distribution in statistical modelling has gained significant traction only in the recent decades,
following the publication of the seminal article by (Shmueli et al., 2005). This surge in interest can be
largely attributed to the resolution of the challenges posed by the intractable normalizing constant, thanks
to advancements in computing power and the development of statistical methods, particularly within the
Bayesian framework.
     The mode of 𝑓 is ⌊𝜇⌋, whereas its moments are generally unavailable in closed form, but their
                                                                                                          1
approximations can be obtained through the asymptotic representation of 𝒵𝑓 (𝜇, 𝜈) as E(𝑌 ) ≈ 𝜇 + 2𝜈          − 12
                  𝜇
and 𝑉 𝑎𝑟(𝑌 ) ≈ 𝜈 . The 𝜈 parameter of the COM-Poisson controls for the dispersion of the distribution.
When 𝜈 = 1, we retrieve the (equidispersed) Poisson distribution as a special case:
                                            ∞
                                            ∑︁ 𝜇𝑦                                𝑒−𝜇 𝜇𝑦
                              𝒵𝑓 (𝜇, 1) =              = 𝑒𝜇 ,   𝑓 (𝑦 | 𝜇, 1) =          .                      (2)
                                                  𝑦!                               𝑦!
                                            𝑦=0

When 𝜈 < 1, the ratio will be smaller indicating heavier tails of the distribution, which is said to be
overdispersed (variance higher than expectation), while the opposite is true when 𝜈 > 1, resulting in an
underdispersed distribution (variance lower than expectation).



2.2 Spike-and-Slab Priors

Spike-and-slab (SAS) priors are a class of Bayesian mixture priors that combine two distinct components: a
spike, typically concentrated at a specific value, and a slab, a diffuse distribution that allows parameters

4        N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



to vary over a wider range. This construction was originally developed in the context of variable selection
of regression models, where the spike is centred at zero to represent exclusion of a predictor and the slab
allows for non-zero effects of included predictors.
     The framework was initially developed by Mitchell and Beauchamp (1988), and the method was further
extended in seminal work by George and McCulloch (1993) and Ishwaran and Rao (2005). Formally, for a
generic parameter 𝜃, a typical SAS construction is:

                                     𝜃 | 𝑍 ∼ (1 − 𝑍) 𝛿0 (𝜃) + 𝑍 𝑓diffuse (𝜃),
                                                     ⏟ ⏞        ⏟     ⏞
                                                       spike          slab

where 𝛿0 (·) is the Dirac measure which concentrates the mass at 0, and 𝑍 is a latent binary indicator
that selects between the spike (point mass at 0) and the slab (a diffuse distribution such as the Normal),
typically modelled through a Bernoulli distribution. This type of specification with point mass mixture prior
is typically defined as a discrete construction, as opposed to a continuous one which employs a concentrated
continuous distribution over the spike prior (Tadesse and Vannucci, 2021).
     While SAS priors are typically used for variable selection in regressions, the framework can be extended
to an alternative perspective, where the spike represents a baseline or reference regime, while the slab allows
for deviations from that baseline in either direction. Similar perspectives have been discussed in the SAS
literature, for instance by Castillo and Roquain (2020) connecting it to multiple hypothesis testing, or by
Rouder et al. (2018) as a Bayes factor approach. Posterior inference under such prior aims at simultaneously
estimating both the magnitude of deviation from the baseline and the posterior mixing probabilities of the
two regimes.



2.3 Conway-Maxwell-Poisson Goal Model

Our work extends the Poisson Goal model by generalizing the underlying likelihood with the CMP
distribution. In particular, we propose team-specific dispersion parameters 𝜈, which affect the likelihood
according to the attacking team. In a match between teams 𝑖 and 𝑗, denote with 𝑦𝑖,𝑗  𝐻 the score of team 𝑖
                              𝐴 the score of team 𝑗 (playing away). The likelihoods are modelled as follows:
(playing at home), and with 𝑦𝑗,𝑖

                                     𝐻
                                    𝑦𝑖,𝑗 | 𝜇𝐻                       𝐻
                                            𝑖,𝑗 , 𝜈𝑖 ∼ COM-Poisson(𝜇𝑖,𝑗 , 𝜈𝑖 ),
                                     𝐴
                                    𝑦𝑗,𝑖 | 𝜇𝐴                       𝐴
                                            𝑗,𝑖 , 𝜈𝑗 ∼ COM-Poisson(𝜇𝑗,𝑖 , 𝜈𝑗 ),                            (3)

where the dispersion parameters 𝜈𝑖 , 𝜈𝑗 refer to the scores of team 𝑖 and 𝑗 respectively, and the centring
parameters 𝜇𝐻       𝐴
             𝑖,𝑗 , 𝜇𝑗,𝑖 are as in the original log-linear parameterisation of Maher (1982):

                                            𝑙𝑜𝑔(𝜇𝐻
                                                 𝑖,𝑗 ) = 𝛼𝑖 + 𝛽𝑗 + 𝛾,
                                            𝑙𝑜𝑔(𝜇𝐴
                                                 𝑗,𝑖 ) = 𝛼𝑗 + 𝛽𝑖 ,                                         (4)

where 𝛼𝑖 , 𝛽𝑖 refer respectively to the (log) attack and defence parameters of team 𝑖. The distinction between
home and away teams is made relevant by the 𝛾 parameter, representing the (log) home advantage, which
is assumed identical across all teams in a given league consistently with the majority of the literature, e.g.
Dixon and Coles (1997), Baio and Blangiardo (2010), and further motivated by the smaller sample sizes in
seasonal league analysis.
     As previously mentioned in the introduction, some teams exhibit clear departures from equidispersion
in their goal-scoring behaviour, whereas others appear to be well described by the equidispersed Poisson
likelihood. Recall from Eq.[1-2] that whenever 𝜈 = 1, the CMP likelihood reduces to the (equidispersed)
Poisson distribution as a special case. In light of this, we model the team-specific dispersion 𝜈𝑖 using a
SAS prior, introducing a binary indicator 𝑍𝑖 that determines the dispersion regime for team 𝑖. Specifically,
when 𝑍𝑖 = 0, the spike component enforces 𝜈𝑖 = 1, corresponding to equidispersion, while when 𝑍𝑖 = 1, the
slab component assigns a diffuse prior mass around 𝜈𝑖 = 1, allowing for both over- and under-dispersion.

                                           N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors    5


Furthermore, we introduce an auxiliary parameter 𝜂𝑖 ∈ R that represents the log-state of the dispersion
parameter 𝜈𝑖 ∈ R+ , in order to enable unconstrained updates in the MCMC routine.
    Let 𝑁 be the number of teams in the league. The priors on the team-specific dispersion parameters are
specified hierarchically for 𝑖 = 1, ..., 𝑁 as follows:

                                   𝜋(𝑍𝑖 | 𝑝𝑖 ) ∼ Bernoulli(𝑝𝑖 ),
                                         𝜋(𝑝𝑖 ) ∼ Beta(𝑎, 𝑏),             𝑎, 𝑏 > 0,
                                         𝜋(𝜂𝑖 ) ∼ Normal(0, 𝜎𝜂2 ),         𝜎𝜂 > 0,
                                            𝜈𝑖 := exp(𝑍𝑖 𝜂𝑖 ),                                                (5)

leading to the following behaviour for 𝜈𝑖 :
                                                  {︃
                                                    1,           if 𝑍𝑖 = 0,
                                           𝜈𝑖 =
                                                    exp(𝜂𝑖 ),    if 𝑍𝑖 = 1.

This parameterisation induces a spike-and-slab mixture prior on 𝜈𝑖 :

                              (𝜈𝑖 | 𝑍𝑖 ) ∼ (1 − 𝑍𝑖 )𝛿1 (𝜈𝑖 ) + 𝑍𝑖 LogNormal(0, 𝜎𝜂2 ),

where 𝛿1 (·) is the Dirac measure concentrating all mass at 1, and the log-normal density is induced by
𝜈𝑖 = exp(𝜂𝑖 ) when 𝑍𝑖 = 1, since 𝜂𝑖 is a priori normally distributed. To complete the model specification, we
assign priors 𝜋(·) over all the remaining parameters:

                              𝜋(𝛾) ∼ Normal(0, 𝜎𝛾2 ),           𝜎𝛾 > 0,
                                                 2
                             𝜋(𝛼𝑖 ) ∼ Normal(0, 𝜎𝛼 ),           𝜎𝛼 > 0,    𝑖 = 1, . . . , 𝑁,
                                                 2
                             𝜋(𝛽𝑖 ) ∼ Normal(0, 𝜎𝛽 ),           𝜎𝛽 > 0,    𝑖 = 1, . . . , 𝑁.

Finally, hyperparameter values are set as

                                                         𝑎, 𝑏 = 1,
                                                  𝜎𝛾 , 𝜎𝛼 , 𝜎𝛽 = 10,
                                                          𝜎𝜂 = 1.

The resulting priors on 𝛾, 𝛼𝑖 and 𝛽𝑖 are weakly informative, placing minimal constraints on their magnitudes.
The slab prior for 𝜂𝑖 is specified with a moderate scale to ensure most of the prior mass in plausible
parameter values while maintaining clear separation from the spike at zero.



3 Posterior Inference
The joint target posterior distribution of interest is:

           𝑃 (𝛼, 𝛽, 𝛾, 𝜂, 𝑍, 𝑝 | 𝑌 ) ∝
              𝑁 ∏︁
              ∏︁
                             𝐻
                                 | 𝜇𝐻                 𝐴      𝐴
                   [︀                                                  ]︀
                     𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗    𝑖,𝑗 , 𝜈𝑖 )𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗 | 𝜇𝑖,𝑗 , 𝜈𝑖 ) 𝜋(𝛼)𝜋(𝛽)𝜋(𝛾)𝜋(𝜂)𝜋(𝑍 | 𝑝)𝜋(𝑝),
              𝑖=1 𝑗̸=𝑖

where the posterior factorisation (up to proportionality) is implied by the conditional independencies among
parameters, as encoded in the graphical model of Figure 1. We exploit this factorisation to perform Gibbs
sampling, iteratively sampling each parameter from its full conditional distribution. For the parameters
that appear directly in the likelihood function, the full conditional is not available in closed form, since the
normalizing constant renders the likelihood intractable (as noted in Section 2.1). In the following section,
we describe a sampling strategy that circumvents the need to evaluate this constant.

6         N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors




                                                              𝛾              2 , 𝜎2 , 𝜎2
                                                                            𝜎𝛼
                                         𝑎, 𝑏                                     𝛽    𝛾




                                          𝑝𝑖            𝑍𝑖           𝛼𝑖                         𝛽𝑗




                                          𝜂𝑖                                𝜇𝐻
                                                                             𝑖,𝑗     𝜇𝐴
                                                                                      𝑖,𝑗

                         𝜎𝜂2
                                                         𝜈𝑖 = exp(𝑍𝑖 𝜂𝑖 )

                                                        𝜈𝑖                         𝐻/𝐴
                                                                              𝑦𝑖,𝑗
                                        𝑖 = 1, ..., 𝑁                                          𝑗 ̸= 𝑖

Fig. 1: Graphical model illustrating the parameter dependency structure of the observed data 𝑌 .



3.1 Doubly-intractable Likelihood

Denote 𝜃 = (𝜇, 𝜈) the set of parameters of the COM-Poisson for notational simplicity. As is usual in the
Bayesian framework, we are interested in studying the posterior distribution of the parameters 𝜃, given a
sequence of observations 𝑦 = 𝑦1 , ..., 𝑦𝑛 :

                                                     𝑓 (𝑦|𝜃)𝑝(𝜃)          𝑞𝑓 (𝑦|𝜃)𝑝(𝜃)
                                  𝑝(𝜃|𝑦) = ∫︀                      =       ∫︀             .
                                                     𝑓 (𝑦|𝜃)𝑝(𝜃)𝑑𝜃   𝒵𝑓 (𝜃) 𝑓 (𝑦|𝜃)𝑝(𝜃)𝑑𝜃

     The posterior 𝑝(𝜃|𝑦) is said to be doubly-intractable because of the two intractable terms: the first is
                                       ∫︀
the usual posterior model evidence 𝑓 (𝑦|𝜃)𝑝(𝜃)𝑑𝜃, and the second is the intractable normalising constant
of the CMP likelihood 𝒵𝑓 . Simulation methods such as Markov Chain Monte Carlo (MCMC) are one of the
ways to circumvent the first intractability, by generating samples of the parameters which asymptotically
converge to the posterior distribution. The classic Metropolis-Hastings (MH) algorithm generates a proposal
𝜃 * from the current set of parameters 𝜃 through a proposal distribution 𝑘(𝜃 * | 𝜃), and accepts the proposed
values as the next set of parameters in the chain with probability 𝑎(𝜃, 𝜃 * ):
                                                                                     *
                                                                          ⎧                                ⎫
                            {︂
                                𝑓 (𝑦 |  𝜃 * ) 𝑘(𝜃 | 𝜃 * ) 𝜋(𝜃 * )
                                                                  }︂      ⎨ 𝑞𝑓 (𝑦|𝜃* ) 𝑘(𝜃 | 𝜃 * ) 𝜋(𝜃 * ) ⎬
                                                                              𝒵   (𝜃 )
           𝑎(𝜃, 𝜃 * ) = min 1,                                       = min 1, 𝑞 𝑓(𝑦|𝜃)                       ,
                                𝑓 (𝑦 | 𝜃) 𝑘(𝜃 * | 𝜃) 𝜋(𝜃)                 ⎩    𝑓       𝑘(𝜃 * | 𝜃) 𝜋(𝜃) ⎭
                                                                                      𝒵𝑓 (𝜃)

which, for our case, is intractable due the presence of the (sequence) of normalizing constant(s) 𝒵𝑓 . To
tackle this problem, we follow the approach of Benson and Friel (2021) to sample parameter values for the
CMP distribution, which is centred around the Exchange algorithm (Møller et al., 2006; Murray et al., 2012).
This method augments the posterior distribution with auxiliary variables simulated from the likelihood
under the proposed parameters, 𝑦 ′ ∼ 𝑓 (· | 𝜃 * ). The acceptance ratio in the augmented posterior becomes:
                               *      ′
                   ⎧                                        ⎫
                   ⎨ 𝑞𝑓 (𝑦|𝜃* ) 𝑞𝑓 (𝑦 |𝜃) 𝑘(𝜃|𝜃 * ) 𝑝(𝜃 * ) ⎬      {︂
                                                                       𝑞𝑓 (𝑦|𝜃 * ) 𝑞𝑓 (𝑦 ′ |𝜃) 𝑘(𝜃|𝜃 * ) 𝑝(𝜃 * )
                                                                                                                 }︂
          *              𝒵𝑓 (𝜃 )  𝒵𝑓 (𝜃)
   𝑎(𝜃, 𝜃 ) = min 1, 𝑞 (𝑦|𝜃) 𝑞 (𝑦′ |𝜃* )                      = min 1,                                              ,
                   ⎩      𝑓      𝑓
                                        * 𝑘(𝜃 * |𝜃) 𝑝(𝜃) ⎭              𝑞𝑓 (𝑦|𝜃) 𝑞𝑓 (𝑦 ′ |𝜃 * ) 𝑘(𝜃 * |𝜃) 𝑝(𝜃)
                               𝒵𝑓 (𝜃)      𝒵𝑓 (𝜃 )

where the evaluation of the auxiliary draws causes the normalizing constants 𝒵𝑓 to cancel out, thus allowing
full tractability of the ratio. Further details are provided in A.1, and the exact draws from the likelihood
can be efficiently obtained through a Rejection sampler in A.2.
     Furthermore, Benson and Friel (2021) also describe a procedure for constructing an unbiased estimator
for the CMP likelihood, which is useful for likelihood-based model evaluation tasks, such as the computation

                                           N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors    7


of information criteria. They propose a method to create an estimate of the intractable likelihood by
leveraging the number of draws 𝑁𝑟 that are required to obtain 𝑟 acceptances in the rejection sampler. In
fact, this value may be seen as a measure of how closely the envelope matches the target distribution. More
specifics on the estimator can be found in Appendix A.3.



3.2 Identifiability of the Attack and Defence Parameters

In order to implement the models, we need to estimate the team-specific parameters for each of the 𝑁
teams. This is done in the literature through MLE or Bayesian approaches, by finding the optimal solution
for the set of equations given by the scoring rate parameters in Eq.[4], for all given pairs 𝑖, 𝑗. Crucially,
this set of equations is not identifiable since we can add and subtract the same constant to each attack
and defence parameter, resulting in infinitely many equivalent solutions of the optimisation problem. In
order to identify a unique solution to the problem, following e.g. Baio and Blangiardo (2010), we impose a
sum-to-zero constraint, where we fix the respective sums of parameters for all teams to be equal to 0:
                                            𝑁
                                           ∑︁                𝑁
                                                            ∑︁
                                                  𝛼𝑖 = 0,          𝛽𝑖 = 0.                                    (6)
                                            𝑖=1              𝑖=1

To improve the mixing and exploration of the parameter space in our MCMC routine, we update each
team’s parameters individually. In order to enforce the constraint in Eq.[6] while preserving symmetry in
the proposal distribution, we work within a 𝑁 − 1 hyperplane with the unconstrained updates:

                  𝛼𝑖* ∼ 𝑘(𝛼𝑖* | 𝛼𝑖 ) = Normal(𝛼𝑖 , 𝑠2𝛼 ),
                                                               𝑠𝛼 , 𝑠𝛽 > 0 ,   𝑖 = 1, . . . , 𝑁 − 1,          (7)
                  𝛽𝑖* ∼ 𝑘(𝛽𝑖* | 𝛽𝑖 ) = Normal(𝛽𝑖 , 𝑠2𝛽 ),

where we use the notation 𝑠 to denote the standard deviation of the proposal distributions, and satisfy the
constraint by imposing, at each proposal of 𝛼𝑖* and 𝛽𝑖* , the sum-to-zero constraint on a pre-determined
parameter:
                        ⎛              ⎞                                ⎛              ⎞
                               −1                                                    −1
                  *
                         ⎜ * 𝑁∑︁     ⎟                                  *
                                                                               ⎜ * 𝑁∑︁     ⎟
                 𝛼𝑁 := − ⎜𝛼
                         ⎝ 𝑖 +    𝛼𝑗 ⎟
                                     ⎠,                                𝛽𝑁 := − ⎜𝛽
                                                                               ⎝ 𝑖 +    𝛽𝑗 ⎟
                                                                                           ⎠,                 (8)
                                    𝑗=1                                                  𝑗=1
                                    𝑗̸=𝑖                                                 𝑗̸=𝑖

where, without loss of generality and for simplicity of exposition, we set the constrained team to be the last
one with index 𝑁 . Note that changing which team is constrained did not result in meaningful changes of
posterior estimates in our experiments.



3.3 Correlated 𝛼𝑖 and 𝜂𝑖 Updates

Within the region of the parameter space that is reasonable for our application, the optimal CMP parameters
(𝜇, 𝜈) are positively correlated, as evidenced by the geometry of the log-likelihood contours shown in Figure 2.
In our modelling context, this translates to a correlation between 𝛼𝑖 and 𝜂𝑖 for each team 𝑖. To capture this
dependence efficiently in the MCMC, we couple the proposal of these two parameters through a bivariate
Gaussian distribution with positive correlation coefficient 𝜌, common for all teams 𝑖 = 1, ..., 𝑁 , and accept
or reject these two parameters jointly. In practice, the proposal for 𝑖 = 1, ..., 𝑁 − 1 are as follows:
                                                         (︂[︂ ]︂      [︂ 2                ]︂)︂
                           * *                               𝛼𝑖           𝑠𝛼     𝜌 𝑠 𝛼 𝑠𝜂
                       𝑘(𝛼𝑖 , 𝜂𝑖 | 𝛼𝑖 , 𝜂𝑖 ) = MV-Normal         ,Σ =                          .            (9)
                                                             𝜂𝑖         𝜌 𝑠 𝛼 𝑠𝜂   𝑠2𝜂

For the constrained parameter 𝛼𝑁 , the proposal parameter 𝛼𝑁    * is deterministic given the other updates
                                                               *
(Eq.[8]). We can generate an induced conditional proposal for 𝜂𝑁 from the same joint proposal density as in

8         N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors




Fig. 2: Log-likelihood contour of a CMP distribution for varying values of its parameters, based on observations generated
from a CMP(𝜇 = 2, 𝜈 = 0.5) (over-dispersed, left plot) and (𝜇 = 1, 𝜈 = 2) (under-dispersed, right plot). Darker levels
indicate higher log-likelihood, and black dot indicates true parameters and max log-likelihood.


                      * , 𝜂 * } through the conditional distribution of a bivariate Normal distribution:
Eq.[9] for the pair {𝛼𝑁    𝑁
                                              *
                                    Δ𝛼𝑁 = 𝛼𝑁    − 𝛼𝑁 ,
                                                   (︂                        )︂
                                  *    *                  𝑠𝜂
                               𝑘(𝜂𝑁 | 𝛼𝑁 ) ∼ Normal 𝜂𝑁 + 𝜌 Δ𝛼𝑁 , (1 − 𝜌2 )𝑠2𝜂 .                                        (10)
                                                          𝑠𝛼
Lastly, proposal standard deviations and correlation coefficient for our application are selected as follows:

                                     𝑠𝛼 , 𝑠𝛽 = 0.10,      𝑠𝛾 = 0.08,        𝑠𝜂 = 0.4,
                                                            𝜌 = 0.85,

where these values were chosen to obtain optimal acceptance rates according to the MH literature, e.g.,
(Roberts et al., 1997; Neal and Roberts, 2006).



3.4 Metropolis-within-Gibbs Algorithm
We now combine all the elements described in the previous sections into a Metropolis-within-Gibbs sampler
(MWGS). The closed form full conditional for 𝑝 is sampled directly, while parameters present directly in
the likelihood are handled via MH updates using the exchange algorithm. The parameter 𝜈 is not included
in the MWGS algorithm since it is deterministically retrieved through the 𝑍 and 𝜂 parameters (Eq.[5]); at
each iteration t of the algorithm, the state space is represented by 𝜃 (𝑡) = {𝛼(𝑡) , 𝛽 (𝑡) , 𝛾 (𝑡) , 𝜂 (𝑡) , 𝑍 (𝑡) , 𝑝(𝑡) }.
    In the MCMC routine, we update the parameters for each team 𝑖 individually: this improves mixing
and allows for more efficient posterior exploration. To facilitate notation in the algorithm description, we
introduce compact representations of some relevant quantities as follows. The notation 𝜑−𝑖 indicates the
vector {𝜑 ∖ 𝜑𝑖 }, i.e. the full set of parameters excluding the one indexed by 𝑖. We write 𝑌𝑖,· = {𝑦𝑖,𝑗      𝐻 , 𝑦𝐴 }
                                                                                                                    𝑖,𝑗 𝑗̸=𝑖
to denote the set of all the goals scored by team 𝑖 against all the other teams, both at home or away.
Conversely, we use the notation 𝑌·,𝑖 = {𝑦𝑗,𝑖   𝐻 , 𝑦𝐴 }
                                                    𝑗,𝑖 𝑗̸=𝑖 to indicate the set of all goals conceded by team 𝑖.
Furthermore, iteration indices 𝑡 are suppressed. An asterisk denotes a proposed value, 𝜑*𝑖 , while the absence
of an asterisk denotes the current (i.e., most recently accepted) value, 𝜑𝑖 .

                                                N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors                9


    In the following, we include the main computational steps of the MCMC algorithm, for a full detailed
report with full conditionals refer to Appendix B.
– For the latent assignments 𝑍𝑖 , the full conditional is not available in closed form given the intractability
    of the likelihood discussed in Section 3.1. We apply a MH step with Exchange and propose 𝑍𝑖* by binary
    flip of the current state, i.e. 𝑍𝑖* = 1 − 𝑍𝑖 . Denote the current state space with 𝜃, and the state space
    with the proposal 𝑍 * as 𝜃 * . Draw auxiliary data 𝑌𝑖,·      ′ = {𝑦 𝐻 ′ , 𝑦 𝐴′ }                 *
                                                                          𝑖,𝑗   𝑖,𝑗 𝑗̸=𝑖 ∼ CMP(𝜃 ), and compute the
    acceptance ratio from 𝑍𝑖 to 𝑍𝑖 : *


                                                                     𝐻 ′ 𝐴′
                                  {︃ ∏︀                                                               }︃
                                                 𝐻      𝐴      *
                                         𝑗̸=𝑖 𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃 )𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃) 𝑓Bern (𝑍𝑖 | 𝑝𝑖 )
                                                                                             *
                       𝐴𝑍 = min 1, ∏︀            𝐻      𝐴          𝐻 ′ 𝐴′         * 𝑓
                                                                                                        ,      (11)
                                         𝑗̸=𝑖 𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃)𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃 ) Bern
                                                                                           (𝑍𝑖 | 𝑝𝑖 )

    where the proposal densities 𝑘(· | ·), the normalizing constants 𝒵(𝜃), 𝒵(𝜃 * ) and priors on 𝑝𝑖 cancel out
    and are directly omitted. With probability 𝐴𝑍 , accept the proposal 𝑍𝑖* and set 𝑍𝑖 := 𝑍𝑖* . Note that if
    proposing 𝑍𝑖* = 0, the auxiliary draws corresponds to samples from a Poisson distribution.

–   For the hierarchical assignment probabilities 𝑝, we can directly perform a Gibbs update by drawing 𝑝𝑖
    independently across 𝑖:
                                                        𝑁
                                                        ∏︁
                                      𝑝|𝑍 ∼                     Beta(𝛼𝑝 + 𝑍𝑖 , 𝛽𝑝 + 1 − 𝑍𝑖 ) .                                (12)
                                                        𝑖=1

–   The latent dispersion 𝜂𝑖 and attack 𝛼𝑖 parameters are positively correlated and as such are updated
    jointly, as explained in Section 3.3. Additionally, the change in 𝛼𝑖 induces a deterministic change in 𝛼𝑁
    from the constraint in Eq.[8], influencing the terms 𝑌𝑁 · of the likelihood. To reflect this change in 𝛼𝑁 ,
    𝜂𝑁 is jointly proposed. We employ a MH step with positively correlated bivariate proposal distribution
    centred at the previous state according to Eq. [9] to generate {𝛼𝑖* , 𝜂𝑖* }, and the corresponding induced
    proposal from Eq.[10] to retrieve {𝛼𝑁 * , 𝜂 * }. Denote the current state space with 𝜃, and the state space
                                               𝑁
    with the proposal {𝛼𝑖 , 𝛼𝑁 , 𝜂𝑖 , 𝜂𝑁 } as 𝜃 * . Draw auxiliary data 𝑌𝑖,·
                           *   *   *   *                                    ′ , 𝑌 ′ ∼ CMP(𝜃 * ). The resulting
                                                                                  𝑁,·
                                                                        *
    parameters are accepted with probability 𝑎({𝛼𝑖 , 𝛼𝑁 , 𝜂𝑖 , 𝜂𝑁 }, {𝛼𝑖 , 𝛼𝑁* , 𝜂 * , 𝜂 * }) equal to:
                                                                                  𝑖     𝑁
                             {︂ ∏︀        𝐻    𝐴     *   𝐻′  𝐴′
                                     𝑗̸=𝑖
                                            𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃 ) 𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃) 𝑓𝒩 (𝛼*𝑖 | 0, 𝜎𝛼
                                                                                                 2
                                                                                                   ) 𝑓𝒩 (𝜂𝑖* | 0, 𝜎𝜂2 )
                  𝐴𝛼,𝜂 = min 1, ∏︀                                      ′       ′
                                               𝐻 , 𝑦 𝐴 | 𝜃) 𝑞(𝑦 𝐻 , 𝑦 𝐴 | 𝜃 * ) 𝑓 (𝛼 | 0, 𝜎 2 ) 𝑓 (𝜂 | 0, 𝜎 2 )
                                     𝑗̸=𝑖
                                            𝑞(𝑦𝑖,𝑗  𝑖,𝑗        𝑖,𝑗   𝑖,𝑗         𝒩  𝑖      𝛽     𝒩  𝑖      𝜂

                                                                                  𝐻′     𝐴′
                                                  ∏︀        𝐻      𝐴
                                                                       | 𝜃 * ) 𝑞(𝑦𝑁,𝑗
                                                                                                                     }︂
                                                    𝑗̸=𝑁
                                                         𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗                , 𝑦𝑁,𝑗 | 𝜃) 𝑓𝒩 (𝜂 * | 0, 𝜎𝜂2 )
                                                                                                       𝑁
                                                × ∏︀        𝐻      𝐴             𝐻′     𝐴′     *                 2
                                                                                                                        ,     (13)
                                                         𝑗̸=𝑁
                                                                𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗 | 𝜃) 𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗 | 𝜃 ) 𝑓𝒩 (𝜂𝑁 | 0, 𝜎𝜂 )

    where we omit the symmetric proposal kernels 𝑘(· | ·) and the normalizing constants 𝒵(𝜃), 𝒵(𝜃 * ) as
                                                    * are not included given their change is deterministic.
    they cancel out. The prior evaluations of 𝛼𝑁 , 𝛼𝑁

–   For the defence parameters 𝛽𝑖 , the observations of interest will be the goals conceded by team 𝑖, 𝑌·,𝑖 .
    Similarly to the attack case, changes to 𝛽𝑖 induce changes to 𝛽𝑁 . We generate a proposal defence
    parameter 𝛽𝑖* and the induced change in 𝛽𝑁  * according to Eqs.[7-8]. Define the current state space

    with 𝜃, and with 𝜃 the state space with the proposal parameters {𝛽𝑖* , 𝛽𝑁
                      *                                                      * }, and sample auxiliary data

    𝑌·,𝑖 , 𝑌·,𝑁 ∼ CMP(𝜃 ). The resulting acceptance probability of transitioning from {𝛽𝑖 , 𝛽𝑁 } to {𝛽𝑖* , 𝛽𝑁
       ′     ′         *                                                                                    * }

    is:
                               {︂ ∏︀        𝐻   𝐴   *     𝐻′  𝐴′
                                              𝑗̸=𝑖
                                                     𝑞(𝑦𝑗,𝑖 , 𝑦𝑗,𝑖 | 𝜃 ) 𝑞(𝑦𝑗,𝑖 , 𝑦𝑗,𝑖 | 𝜃) 𝑓𝒩 (𝛽𝑖* | 0, 𝜎𝛽2 )
                        𝐴𝛽 = min 1, ∏︀                                              ′   ′
                                                        𝐻 , 𝑦 𝐴 | 𝜃) 𝑞(𝑦 𝐻 , 𝑦 𝐴 | 𝜃 * ) 𝑓 (𝛽 | 0, 𝜎 2 )
                                              𝑗̸=𝑖
                                                     𝑞(𝑦𝑗,𝑖  𝑗,𝑖        𝑗,𝑖   𝑗,𝑖         𝒩  𝑖      𝛽
                                                                  ∏︀                                       ′       ′
                                                                                 𝐻      𝐴
                                                                                            | 𝜃 * ) 𝑞(𝑦𝑗,𝑁
                                                                                                       𝐻      𝐴          }︂
                                                                       𝑗̸=𝑁
                                                                              𝑞(𝑦𝑗,𝑁 , 𝑦𝑗,𝑁                , 𝑦𝑗,𝑁 | 𝜃)
                                                              × ∏︀                                     ′       ′
                                                                                 𝐻 , 𝑦 𝐴 | 𝜃) 𝑞(𝑦 𝐻 , 𝑦 𝐴 | 𝜃 * )
                                                                                                                              (14)
                                                                       𝑗̸=𝑁
                                                                              𝑞(𝑦𝑗,𝑁  𝑗,𝑁        𝑗,𝑁   𝑗,𝑁


    where we omit the symmetric proposal kernels 𝑘(· | ·), and the normalizing constants 𝒵(𝜃), 𝒵(𝜃 * ) as
    they cancel out.

10           N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



–    Lastly, for the home coefficient 𝛾, we only need to consider the goals scored by the home teams,
     𝑌 𝐻 = {𝑦𝑖,𝑗
               𝐻 }𝑁
                  𝑖=1,𝑗̸=𝑖 , and an analogous intractability arises. We proceed in a similar fashion, with a
     Gaussian proposal:

                                                    𝛾 * ∼ 𝑘(𝛾 * | 𝛾) = Normal(𝛾, 𝑠2𝛾 ).                          (15)
                                                                                                           ′
     We denote the current state space with 𝜃, and the proposal state space by 𝜃 * . Sample 𝑌 𝐻 ∼ CMP(𝜃 * ),
     and evaluate the transition probability from 𝛾 to 𝛾 * :
                                                                   𝐻′
                                  {︃ ∏︀𝑁 ∏︀                                                 }︃
                                                        𝐻     *                  *       2
                                        𝑖=1    𝑗̸=𝑖 𝑞(𝑦𝑖,𝑗 | 𝜃 )𝑞(𝑦𝑖,𝑗 | 𝜃) 𝑓𝒩 (𝛾 | 0, 𝜎𝛾 )
                       𝐴𝛾 = min 1, ∏︀𝑁 ∏︀                                               2
                                                                                               .      (16)
                                                    𝑞(𝑦 𝐻 | 𝜃)𝑞(𝑦 𝐻 | 𝜃 * ) 𝑓𝒩 (𝛾 | 0, 𝜎𝛾 )
                                                                    ′
                                                     𝑖=1    𝑗̸=𝑖    𝑖,𝑗          𝑖,𝑗


Algorithm [1] succinctly summarizes the computational steps highlighted in this section to obtain samples
from the CMP-SAS model. Note that we can retrieve a slab-only CMP model (CMP-Full) by enforcing
𝑍𝑖 = 1 for all 𝑖, and the Poisson model by setting 𝑍𝑖 = 0 for all 𝑖.


    Algorithm 1: MWGS for the CMP-SAS Model
Input: Data 𝑌 , n. of teams 𝑁 , iterations 𝑇 , starting values {𝛼(1) , 𝛽 (1) , 𝛾 (1) , 𝜂 (1) , 𝑍 (1) , 𝑝(1) }.
for 𝑡 in 2, . . . , 𝑇 do
     for 𝑖 in 1, . . . , 𝑁 do
         Propose 𝑍𝑖* = 1 − 𝑍𝑖 ,
                                   ′ ∼ CMP(𝜃 * ),
           sample auxiliary data 𝑌𝑖,·
           set 𝑍𝑖 := 𝑍𝑖* with probability 𝐴𝑍 computed from Eq.[11];

          Sample 𝑝𝑖 using the conjugate full conditional Eq.[12].
     end
     for 𝑖 in 1, . . . , 𝑁 − 1 do
         Generate proposals 𝛼𝑖* , 𝜂𝑖* with Eq.[9], compute 𝛼𝑁
                                                            * and sample 𝜂 * using Eqs.[8-10],
                                                                          𝑁
                                   ′ , 𝑌 ′ ∼ 𝐶𝑀 𝑃 (𝜃 * ),
           sample auxiliary data 𝑌𝑖,·   𝑁,·
           set {𝛼𝑖 , 𝛼𝑁 , 𝜂𝑖 , 𝜂𝑁 } := {𝛼𝑖* , 𝛼𝑁
                                               * , 𝜂 * , 𝜂 * } with probability 𝐴
                                                    𝑖     𝑁                       𝛼,𝜂 from Eq.[13];

          Generate proposals 𝛽𝑖* , 𝛽𝑁
                                    * through Eqs.[7-8],

                                   ′ , 𝑌 ′ ∼ 𝐶𝑀 𝑃 (𝜃 * ),
           sample auxiliary data 𝑌·,𝑖   ·,𝑁
           set {𝛽𝑖 , 𝛽𝑁 } := {𝛽𝑖* , 𝛽𝑁
                                     * } with probability 𝐴 from Eq.[14];
                                                           𝛽

     end
     Generate proposal 𝛾 * with Eq.[15],
                                          ′
      sample auxiliary data 𝑌 𝐻 ∼ 𝐶𝑀 𝑃 (𝜃 * ),
      set 𝛾 := 𝛾 * with probability 𝐴𝛾 from Eq.[16];

     Set {𝛼(𝑡) , 𝛽 (𝑡) , 𝛾 (𝑡) , 𝜂 (𝑡) , 𝑍 (𝑡) , 𝑝(𝑡) } := {𝛼, 𝛽, 𝛾, 𝜂, 𝑍, 𝑝}.
end
return {𝛼(𝑡) , 𝛽 (𝑡) , 𝛾 (𝑡) , 𝜂 (𝑡) , 𝑍 (𝑡) , 𝑝(𝑡) }𝑇𝑡=1

                                        N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors    11


3.5 Model Evaluation

3.5.1 WAIC

Many measurement methods are available in the literature to compare model fit. To estimate the predictive
accuracy of our in-sample experiments, we will be employing the Widely Applicable Information Criterion
(WAIC) (Watanabe, 2010), as it is a fully Bayesian method that leverages the whole posterior distribution,
as opposed to other metrics such as the Deviance Information Criterion (DIC) (Spiegelhalter et al., 2002),
which is less preferable when the posterior distribution is not well summarized by its mean (Gelman et al.,
2014). This is precisely our case, given the multi-modal nature of the dispersion parameters 𝜈𝑖 arising from
the spike-and-slab construction. The WAIC is computed from the log point-wise predictive density (lppd)
and a penalisation term that accounts for the model complexity:
                                              𝑛
                                                     (︃ 𝑆                   )︃
                                             ∑︁        1 ∑︁
                                      lppd =     log         𝑓 (𝑦𝑘 | 𝜃 (𝑠) ) ,
                                                       𝑆
                                             𝑘=1           𝑠=1
                                              𝑛
                                             ∑︁        [︀  (︀         )︀]︀
                                   𝑝WAIC =         Var𝜃 log 𝑓 (𝑦𝑘 | 𝜃) ,
                                             𝑘=1

                                   WAIC = −2(lppd − 𝑝WAIC ),                                               (17)

where the predictive densities are computed for 𝑆 samples from the posterior, and averaged over the number
of observations 𝑛. In order to compute the point-wise log-likelihood, we can leverage an unbiased estimator
of the likelihood, previously mentioned in Section 3.1 and detailed in Appendix A.3.



3.5.2 Posterior Predictive

Aside from information criteria, which estimate the expected predictive performances of the models, the
out-of-sample observations are directly computable and are arguably of larger interest in the context of
football. As usual in the Bayesian framework, prediction of new observations 𝑦˜ may be performed directly
through the posterior predictive distribution:
                                        ∫︁                ∫︁
                               𝑦 | 𝑦) = 𝑝(˜
                             𝑝(˜            𝑦 , 𝜃 | 𝑦)𝑑𝜃 = 𝑝(𝜃 | 𝑦)𝑝(˜
                                                                     𝑦 | 𝜃)𝑑𝜃,
                                        Θ                    Θ

where the integral is estimated by averaging over 𝑆 posterior samples. To evaluate the out-of-sample
predictive distributions, we estimate the parameters using only the data up to a certain point of the season.
     In particular, starting from half of the season, we predict the following week worth of games, which in a
typical football league of 20 teams corresponds to 10 matches, where each team plays one game (usually in
the same day or weekend). We then infer the parameters with the addition of these new games and repeat
this cycle until the end of the season. In a league of 𝑁 = 20 teams, we start predicting after 190 games,
resulting in a total of 19 training sessions.
     In order to evaluate and compare the different models’ predictive performance, several metrics are
potentially available, and the literature is not in agreement in which is the most appropriate. In their
paper, Constantinou and Fenton (2012) argue that the Rank Probability Score (RPS), introduced by Epstein
(1969), is the most appropriate for the three-way probabilistic forecasts of football outcomes. More recently,
Wheatcroft (2021) argues against the examples used by Constantinou and Fenton (2012), claiming that the
settings used were overly simplistic. Instead, the author advocates for the use of a local scoring rule instead,
the ignorance score:

                                            IGN = − log2 (𝑓˜(𝑦 * )),                                       (18)

12        N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



where 𝑦 * represents the actual observed outcome. According to the author, both metrics are proper in
retrieving the correct optimal predictive model, although the Ignorance score is claimed to be more efficient.
Without entering into the details of this discourse, we use the IGN score for predictive comparison, and
note that results using the RPS lead to similar conclusions on the predictive performance comparisons.



4 Simulation Studies
To investigate the performance of the proposed CMP model with spike-and-slab prior (CMP-SAS), we
conduct a set of simulation studies to assess both its parameter recovery capabilities and its comparative
performance with respect to the baseline Poisson model and an alternative CMP model without the
spike-and-slab indicators (CMP-Full). In the first section, we investigate how well the CMP model captures
the underlying dispersion structure by generating data under different levels of non-equidispersion. In the
second section, we assess the overall model fit by comparing the CMP models against the baseline Poisson
model using the Widely Applicable Information Criterion (WAIC).



4.1 Dispersion Recovery

In this subsection, we examine how well the CMP-SAS model can recover the underlying dispersion
parameters when data are generated from the model itself. The settings we use are designed to challenge
the model’s capacity to identify departures from equidispersion and to assess the accuracy and consistency
of parameter estimates. In particular, we analyse the scenarios where the true dispersions are over-dispersed
𝜈𝑖𝑡𝑟𝑢𝑒 < 1 and under-dispersed 𝜈𝑖𝑡𝑟𝑢𝑒 > 1. To this end, we generate synthetic leagues that mimic realistic
parameters of football leagues with 𝑁 = 20 teams, each containing 10 equidispersed teams (𝜈𝑖𝑡𝑟𝑢𝑒 = 1), and
10 non-equidispersed teams (𝜈𝑖𝑡𝑟𝑢𝑒 = 𝑘 =  ̸ 1), with 0.2 ≤ 𝑘 ≤ 4, reflecting a wide range of dispersions. For
each value of the true dispersion 𝑘, we replicate 5 synthetic leagues with different random seeds.
     Figure 3 summarises the distribution of posterior probabilities 𝑃 (𝑍𝑖 = 1 | 𝑌 ), for each set of simulations
under varying 𝑘. Each boxplot is formed by 50 posterior means of the respective latent indicators 𝑍𝑖 , and are
split according to the true dispersion of the data-generating process. For each value of 𝑘, the equidispersed
groups are shown as a baseline or control group. We can see from the plot that the posterior probabilities of
𝑍𝑖 for the equidispersed teams are concentrated around a baseline of ≈ 0.25. This value reflects our flat prior
choices on 𝑝𝑖 and 𝜂𝑖 , the variability arising from small sample sizes, and the fact that the slab is centred
around the value of the spike distribution, all which contribute in preventing the posterior from collapsing
completely to zero even for equidispersed data. For the non-equidispersed distributions, the behaviour of 𝑍𝑖
as a function of 𝑘 is quite clear: we obtain almost perfect recovery (𝑃 (𝑍𝑖 = 1) ≈ 1) as 𝜈true departs from
1, whereas they converge to the baseline as 𝜈true → 1. Note that the indicators do not converge to 1 in
the underdispersed examples since we are considering only a smaller subset of the parameter space, which
theoretically extends up to ∞.
     Looking at a second diagnostic tool of our simulation study, we evaluate the model’s ability to correctly
identify dispersed units based on their posterior estimates. Specifically, we classify unit i as dispersed
whenever E[𝑃 (𝑍𝑖 = 1 | 𝑌 )] > 0.5, i.e. the majority of the posterior samples select 𝑖 to be CMP-distributed.
This classification rule allows us to evaluate model performance in terms of true positives (TP), when
dispersed units are correctly identified (i.e., their indicator probability exceeds the threshold of 0.5), and
false positives (FP), when equidispersed units are incorrectly classified as dispersed under the same criterion.
Table 1 summarises the TP and FP over the varying values of 𝑘. We expect the FP rate to be relatively stable
across the simulations, given that it should not be influenced by the value of 𝑘 from which the dispersed
data are generated with. Indeed, there does not seem to be big structural deviations from the average of
≈ 10%. The presence of these false positives is not necessarily alarming either, as they naturally arise from
the randomness of the data generation process over finite sample sizes. Finally, the TP classification is

                                              N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors                 13


almost perfect for extremely over-dispersed settings (𝜈𝑖true ≤ 0.3), and performs very well up to 𝜈𝑖true ≤ 0.6,
after which we observe a sharp decline in TP rate. This is mirrored for the under-dispersed simulations,
where the classification is extremely good for (𝜈𝑖true ≥ 3.2), whereas the classification precision is greatly
reduced at the value of 𝜈𝑖true = 1.6.


𝜈𝑖true   0.2    0.3     0.4     0.5    0.6     0.7     0.8     0.9    1.2     1.6     2.0     2.4     2.8       3.2    3.6    4.0

FP       0.12   0.16   0.12    0.10    0.10    0.16   0.12    0.16    0.06    0.14   0.04    0.12    0.10       0.12   0.12   0.06
TP       1.00   0.94   0.90    0.58    0.48    0.22   0.14    0.04    0.18    0.42   0.52    0.84    0.84       0.94   0.94   0.98
Tab. 1: True Positive (TP) and False Positive (FP) rates of dispersion classification across varying 𝜈𝑖true .




4.2 Model Fit
Aside from dispersion recovery, we can assess and compare overall model fit capabilities of the CMP model
with respect to the Poisson baseline. In particular, we want to evaluate the performance of both the proposed
CMP-SAS model and the CMP-Full model against the Poisson model, under three simulation settings of
extreme, medium, and minimal levels of non-equidispersion. These settings are chosen to be representative
of varying data-generating scenarios, in order to showcase differences in model fit between the three models.
For each of the settings, we generate three initialisations with different random seeds, and compute/estimate
the WAIC according to Eq.[17], and summarise the model fit results in Table 2.
     In the extremely dispersed settings (𝜈𝑖true ∈ {0.3, 4}), expectedly, both CMP models vastly outperform
the Poisson baseline, with minimal differences between the two. On the other hand, in the least dispersed
simulations (𝜈𝑖true ∈ {0.9, 1.2}), the Poisson likelihood is shown to be the most appropriate, although the
CMP-SAS model maintains very close performances in all simulations, displaying the robustness of the




Fig. 3: Boxplot distribution of the posterior indicator probabilities 𝑃 (𝑍𝑖 = 1 | 𝑌 ), under varying 𝜈𝑖𝑡𝑟𝑢𝑒 (top of each sub-
plot). Observations are split in the dispersion groups of the data-generating mechanism. Threshold of 0.5 is highlighted in
a red dashed line.

14            N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



spike-and-slab specification to equidispersed settings, whereas the fully CMP model shows a more noticeable
decay in WAIC. Lastly, for the mildly dispersed settings (𝜈𝑖true ∈ {0.6, 2}), the CMP-SAS model outperforms
the other two models in consideration under all the replications of the simulations, showcasing a consistent
improvement in model fit with respect to the other two models.
    Overall, the SAS specification is able to capture the presence of non-equidispersion, while maintaining
robustness in potentially ambiguous cases of equidispersed data. Our simulations show that the CMP-SAS
is more flexible than both the Poisson and CMP, as it provides competitive results when the model is
misspecified, while excelling on the more challenging settings of mildly dispersed data.


     𝜈𝑖true                      0.3                                 0.6                                0.9
 Replicate            1           2           3           1           2           3           1           2           3
 Poisson           2836.5      2789.2      2873.0     2263.9       2393.0      2354.2      2131.3      2189.9      2157.1
 CMP-SAS           2640.5      2619.6      2656.6     2242.3       2374.9      2325.9      2130.5      2190.8      2159.9
 CMP-Full          2646.4      2615.3      2657.7     2244.3       2375.2      2329.3      2133.7      2208.8      2176.0

     𝜈𝑖true                       4                                   2                                 1.2
 Replicate            1           2           3           1           2           3           1           2           3
 Poisson           1838.5      1841.3      1861.5     1918.9       1914.9      1939.3      2060.3      2055.1      2109.8
 CMP-SAS           1752.4      1754.5      1783.2     1914.2       1899.1      1931.0      2066.5      2054.3      2115.8
 CMP-Full          1749.9      1751.5      1781.0     1920.3       1908.1      1937.3      2081.2      2067.8      2125.2
Tab. 2: Computed WAIC over simulated data (𝑛 = 760 for each simulated league), under different underlying generating
true dispersion 𝜈𝑖true . Generating dispersion are chosen to represent extreme, mild, and negligible non-equidispersion. For
each value of dispersion, three different random replications are shown. WAIC is computed for the three models under
consideration, where the best model’s result for each simulation is highlighted in bold.



5 Application
In this section, we illustrate the application of the CMP models to real football data from the English
Premier League (EPL, or PL). In particular, we apply the methods to each season individually, as football
teams drastically change in composition and technical staff between each season. To showcase the proposed
model’s properties and practical relevance, we first present the parameter inference results for the 2023/24
season in Section 5.1, the results on model fit and out-of-sample predictive performance in Section 5.2, and
then extend the analysis on the last 5 seasons of the EPL in Section 5.3.
    As highlighted in Figure 4, the empirical distributions of the aggregate goal frequencies for each
team across a season display differences in overall shape, reflecting varying degrees and directions of non-
equidispersion. This serves as the primary motivation behind our modelling choice of tying the dispersion
parameter to the scoring team, while also permitting additional inferential interpretation of this parameter
with respect to team strategy.
    The 2023/24 EPL season was characterised by a closely contested title race and a historically high
scoring rate. Across all 380 matches, the season produced a record 1,246 goals, corresponding to an average
of approximately 3.28 goals per match, the highest total the league ever registered. Manchester City won
the league, finishing marginally ahead of Arsenal and Liverpool, where these top-three teams distanced
themselves considerably from the rest of the competition; at the lower end of the table, the bottom 3 teams in
Luton, Burnley and Sheffield performed very poorly both offensively and defensively, recording substantially
lower goal differences than the other teams, see Appendix C for final results and statistics of the season. The
high overall scoring rate and the pronounced heterogeneity in team-level goal statistics potentially suggest
a departure from the equidispersion assumption: while most teams are relatively well-modelled by the

                                            N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors           15


Poisson likelihood, we find that 4 teams are significantly non-equidispersed according to the classification
rule introduced in Section 4.1.




Fig. 4: Aggregated histograms for the scores of each team in the Premier League season 2023/24. Solid blue and dashed
purple lines represent the empirical mean and variance, respectively. The histograms are color coded in orange to indicate
empirical underdispersion and in green to denote empirical overdispersion.



5.1 Parameters Inference and Interpretation

We fit a standard Poisson as in Maher (1982), our proposed CMP-SAS, and the slab-only CMP-Full
model, using the MWGS algorithm detailed in Section 3.4. Each model is run for 250, 000 iterations,
conservatively discarding 50, 000 samples as burn-in. We begin the posterior analysis by examining the
dispersion parameters, which constitute the primary innovation of the CMP-SAS model with respect to
the Poisson distribution. Figure 5 summarises the results for the dispersion in the SAS model. Specifically,
sub-plot (A) shows the posterior log-distribution of the dispersion coefficient 𝜈𝑖 for each team 𝑖, conditional
on the indicator 𝑍𝑖 = 1, corresponding to the slab part of the distribution. Sub-plot (B) shows the posterior
slab probability 𝑃 (𝑍𝑖 = 1 | 𝑌 ), representing the probability that team 𝑖 follows a CMP distribution rather
than a Poisson distribution. Values approaching 1 indicate strong evidence in favor of the CMP distribution,
whereas values toward 0 suggest that the baseline Poisson distribution is appropriate. Team goals consistent
with a Poisson-generating process exhibit a posterior probability of approximately 0.25, as observed in the
simulation studies (Section 4.1).
     These probabilities allow for classification of teams based on their dispersion using a thresholding
approach: for example, selecting a threshold of 0.5 would be an intuitive and natural choice, as it implies
that more than 50% of the posterior distribution for that team supports the CMP model. This threshold
identifies 3 over-dispersed teams in Fulham, Brighton and Wolves, and 1 under-dispersed team in Nottingham
Forest for the 2023/24 season of the PL. In practice, however, a slightly lower threshold of 0.4 may also be
appropriate, as teams above this threshold still exhibit notable levels of non-equidispersion. With this lower
threshold, three additional teams (Liverpool, Bournemouth and Chelsea) would be included, each showing
some evidence of non-equidispersion.
     Figure 6 provides a visual representation of the team-specific mean attack and defence parameters
for the 20 teams of the season, where the origin represents the average of the league. A positive attack
coefficient indicates above-average offensive capabilities, while a negative defence coefficient represents

16          N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors




Fig. 5: (A) Log-posterior dispersion distribution, conditional on 𝑍𝑖 = 1, for the 20 teams of the 2023/24 season of the PL.
(B) posterior slab probability for each team 𝑖. Densities are color-coded if 𝑃 (𝑍𝑖 = 1 | 𝑌 ) > 0.5, in green (overdispersed)
and orange (underdispersed).



above-average defensive strength. A cluster of three teams formed by Manchester City, Arsenal, and
Liverpool distance themselves from the rest in the bottom-right region of the plot, reflecting their status
as the three dominant teams of the season. The addition of the dispersion parameter introduces some
changes to the team-specific attack parameters, given its correlation with the dispersion in our formulation
(Section 3.3). This difference can be quite noticeable for some of the teams, in particular to the ones that are
pronouncedly non-equidispersed. The most extreme case is seen in Fulham, which had a middle-of-the-pack
mean attack parameter of approximately −0.1 in the Poisson model, which turned to the worst attack in the
league by far, with a value of approximately −1.8 in the CMP-SAS model. This is caused by the extremely
overdispersed parameter for the team, as highlighted from the previous figure, with a posterior mean of
0.356. The main interpretation of this behaviour is that Fulham has a very high variance in their scoring
behaviour, managing to score a high number of goals in many matches, but were not consistently doing so
against the teams with weaker defence. Indeed, Figure 4 shows that this team exhibits a high frequency of
scoreless matches, while also recording a substantial number of matches with three or more goals scored. A
similar behaviour can be noted for the other overdispersed teams, Brighton and Wolves, although to a lesser
extent. Conversely, the underdispersed teams have higher attack parameters with respect to the Poisson
baseline, reflecting the tendency of these teams to score a consistent number of goals, closer to the mode of
the distribution. In football, this trait could be explained by a conservative way of playing to secure wins,
once the team secures a lead. For instance, Liverpool was one of the strongest teams in the league, averaging
more than 2 goals per match, but ended up never scoring more than 4 goals throughout the entire season.
    Table 3 provides an overview of the posterior means for all the parameters of interest for the Poisson
baseline and the proposed CMP-SAS model. Overall, the point estimates of the defence parameters are highly
similar across models, which is expected given that our defence specification is unchanged from the Poisson
model. Consistently with the findings discussed above, the attack parameter estimates under the CMP–SAS
model can exhibit substantial differences relative to the Poisson baseline. Moreover, their interpretation can
no longer be made in isolation, but must instead be considered jointly with the corresponding dispersion
parameters. In general, teams exhibiting over-dispersion have lower estimated attack parameters relative to
the Poisson model, whereas for under-dispersed teams, they display higher attack estimates.

                                              N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors        17




Fig. 6: Median posterior estimates for the attack and defense parameters of the 20 teams of the Premier League season
2023/24, for the Poisson model (left) and the CMP-SAS model (right). Points are color-coded for teams 𝑖 that have
𝑃 (𝑍𝑖 > 0.5 | 𝑌 ) for ease of confrontation.




                                   Poisson                                             CMP-SAS
Team                       𝛼Pois
                            𝑖                    𝛽𝑖Pois            𝛼SAS
                                                                    𝑖                   𝛽𝑖SAS           𝜈𝑖         𝑍𝑖 = 1
Nott’m Forest          −0.223(0.150)          0.117(0.127)      0.054(0.182)        0.121(0.127)    1.395(0.572)    0.53
Liverpool               0.390(0.110)         −0.420(0.168)      0.559(0.123)       −0.399(0.165)    1.261(0.423)    0.46
Bournemouth            −0.113(0.141)          0.123(0.125)      0.116(0.189)        0.121(0.125)    1.241(0.447)    0.44
Brentford              −0.069(0.140)          0.093(0.129)      0.110(0.177)        0.084(0.126)    1.059(0.255)    0.30
Burnley                −0.426(0.167)          0.280(0.118)     −0.237(0.304)        0.273(0.114)    1.025(0.275)    0.33
Man City                0.500(0.106)         −0.642(0.185)      0.624(0.126)       −0.607(0.178)    1.005(0.161)    0.24
Luton                  −0.137(0.147)          0.388(0.113)      0.025(0.214)        0.375(0.110)    0.999(0.214)    0.29
Newcastle               0.396(0.112)          0.065(0.133)      0.522(0.140)        0.068(0.130)    0.986(0.157)    0.25
Aston Villa             0.272(0.119)          0.041(0.135)      0.393(0.203)        0.037(0.130)    0.985(0.168)    0.25
Crystal Palace         −0.056(0.140)         −0.035(0.138)      0.089(0.205)       −0.033(0.132)    0.973(0.189)    0.28
Man United             −0.055(0.139)         −0.037(0.137)      0.059(0.374)       −0.037(0.134)    0.968(0.208)    0.29
West Ham                0.017(0.134)          0.243(0.121)      0.132(0.311)        0.232(0.118)    0.963(0.207)    0.29
Arsenal                 0.440(0.107)         −0.852(0.205)      0.549(0.149)       −0.793(0.200)    0.962(0.161)    0.27
Everton                −0.479(0.169)         −0.203(0.148)     −0.343(0.384)       −0.196(0.142)    0.958(0.242)    0.33
Tottenham               0.241(0.120)          0.035(0.132)      0.333(0.300)        0.031(0.134)    0.952(0.195)    0.29
Sheffield United       −0.602(0.186)          0.589(0.104)     −0.606(0.736)        0.568(0.102)    0.919(0.318)    0.40
Chelsea                 0.285(0.118)          0.074(0.133)      0.252(0.424)        0.070(0.130)    0.819(0.265)    0.46
Wolves                 −0.200(0.148)          0.087(0.129)     −0.475(0.948)        0.074(0.127)    0.766(0.314)    0.51
Brighton               −0.092(0.141)          0.037(0.130)     −0.325(0.681)        0.028(0.131)    0.729(0.305)    0.58
Fulham                 −0.090(0.142)          0.017(0.134)     −1.831(1.501)       −0.018(0.130)    0.323(0.239)    0.94


                                        Home-Poisson                       Home-CMP-SAS

                                         0.474(0.041)                          0.379(0.065)
Tab. 3: Posterior estimated means (standard deviation) of the parameters for the 2023/24 season of the Premier League,
for the Poisson and the CMP-SAS models.

18         N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors



5.2 Model Evaluation

Aside from inference, one of the key goals of football modelling is prediction, which will be the focus of the
rest of this chapter. In the following, we are interested in evaluating the better fit of the CMP likelihood,
but also compare the usefulness of the spike-and-slab construction by including a fully CMP model in
the comparison. We carry out evaluations both in-sample, by using all the data in a given season, and
out-of-sample, by using only partial data and predicting future games.



5.2.1 In-sample

Using all the data in each season, we infer the parameters and compute the WAIC Eq.[17] using 𝑆 = 5, 000
samples from the posterior for each model. Table 6 shows the computed WAIC for season 2023/24 of the
PL, together with their decomposition into the expected log predictive density and the effective complexity
penalty. According to the WAIC, the CMP-SAS performs overall better, followed by the fully-CMP model,
and lastly the Poisson baseline. In particular, the CMP–SAS model achieves higher log-predictive density
than both alternatives, at the cost of only a moderate increase in model complexity.


                                       Model         lppd     pWAIC    WAIC

                                       Poisson      -1159.8    40.4   2400.3
                                       CMP-SAS      -1141.7    43.3   2370.0
                                       CMP-Full     -1143.7    49.3   2386.1
Tab. 4: WAIC breakdown for in-sample models computed on data from the Premier League season 23/24.




5.2.2 Out-of-sample

As previewed in Section 3.5.2, we compute the out-of-sample predictive forecasts by estimating the parameters
using all the matches up to that game-day. Figure 7 provides an example of the posterior probabilities of a
particular match of the EPL season 2023/24 between Manchester United and Fulham. In this example, the
CMP-SAS model assigns a slightly higher probability of 4.68% to the actual result of 1 − 2 with respect to
the Poisson model, which predicts a probability of 4.22%. From these, it is also straightforward to obtain the
probabilities of the possible outcomes of the matches of home win, draw, and away win, which we denote as
{𝑝𝐻 , 𝑝𝐷 , 𝑝𝐴 }, respectively. Indeed, the anti-diagonal of the matrix sums to 𝑝𝐷 , and it splits the matrix into
two triangular matrices which sum to 𝑝𝐻 and 𝑝𝐴 . In the given example, the estimates for {𝑝𝐻 , 𝑝𝐷 , 𝑝𝐴 } are
{0.541, 0.263, 0.196} for the Poisson model and {0.497, 0.233, 0.270} for the CMP-SAS model, a difference of
about 8% of predicting the correct result of an away win. This large difference between the two predictions
is given by the high degree of over-dispersion in Fulham’s goals.
     Furthermore, we aim to exploit the goal-count forecasts in greater detail. To this end, for each match
we consider predictions for three types of outcomes:
– Match Outcome - the usual three-way forecast of the final result of a match, {home win, draw, away
     win};
– Over-Under - which represents the two-way final tally of total goals being over or under a certain
     threshold of goals, the most common of which is 2.5;
– Goal-Difference (GD) - which represents the difference in goals at the end of a match GD =
     Home Goals − Away Goals, i.e a positive GD indicates a home win, while a negative GD indicates an
     away win, and 0 indicates a draw.

                                           N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors          19




Fig. 7: Exact result probabilities for each outcome from the Poisson (left) and CMP-SAS (right) model posterior simu-
lation of the match between Manchester United and Fulham in the PL 2023/24 season. Observed outcome of 1-2 high-
lighted.



These three types of result forecasting are also among the most popular categories in betting markets.
In particular, Over-Under and Goal-Difference are particularly relevant for the CMP models as these are
specifically designed to better capture the number of goals in a match, and not just the final result.
    Table 5 contains the out-of-sample average IGN scores for the 3 models under consideration, for the
season 2023/24 of the Premier League. Under all three markets in consideration, the CMP-SAS model
is performing better than the Poisson baseline, with the most notable differences in the Over-Under 2.5
forecasts. In this case, the fully CMP model is performing worse than the Poisson baseline in both Outcome
and GD forecasts.


                              IGN          Outcome      Over-Under 2.5    Goal Difference

                              Poisson        1.327           0.974             2.940
                              CMP-SAS        1.326           0.929             2.937
                              CMP-Full       1.330           0.925             2.948
Tab. 5: Average Ignorance Score over second half of the league (𝑛 = 190), for the out-of-sample forecasts for the three
models in the PL season 2023/24. Lowest score is in bold.




5.3 Analysis of 5 Seasons

We now extend our analysis to the last 5 seasons of the Premier League. Figure 8 shows the log-dispersion
posterior summaries for the teams that go above the threshold 𝑃 (𝑍𝑖 | 𝑌 ) > 0.5 for each season. Over the
time period considered, there were 3 dispersed teams per season, with the exception of season 2023/24
which contained 4. The majority of them display overdispersion, which is perhaps consistent with the EPL
being one of the football leagues with the highest average number of goals. Liverpool is represented in 3 out
of 5 years as non-equidispersed, albeit changing in the direction of dispersion, possibly indicating changes
of playstyle or strategy between these seasons. The rest of the teams do not seem to show continuity in
non-equidispersion across seasons, with the exception of Nottingham Forest, which is underdispersed for two
years in a row, from season 2022/23 to 2023/24.
    Turning to the model comparison, the WAIC provides clear evidence in favor of the CMP-SAS
specification. As shown in Table 6, the CMP-SAS model achieves improved fit across all seasons in the

20         N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors




Fig. 8: Posterior dispersions boxplots 𝑃 (𝜈𝑖 | 𝑌 ) for the teams such that 𝑃 (𝑍𝑖 = 1 | 𝑌 ) ≥ 0.5, for the 5 seasons of the
Premier League from 2020/21 up to 2024/25.



period considered. This consistently lower WAIC indicates that Premier League scoring data exhibit
meaningful departures from equidispersion, thereby motivating the use of CMP-based models over the
conventional Poisson formulation.

Tab. 6: WAIC for in-sample models computed on data from the Premier League seasons from 2020/21 to 2024/25.

                          WAIC          2020/21    2021/22     2022/23     2023/24     2024/25

                          Poisson       2296.4      2242.2      2286.1      2400.3      2312.8
                          CMP-SAS       2280.5      2236.4      2277.9      2370.0      2293.1
                          CMP-Full      2290.1      2246.2      2287.5      2386.1      2305.6



     We next evaluate out-of-sample predictive performance using the average Ignorance Scores (IGN) Eq.
[18] computed on the second half of each of the five seasons under study (190 games). Results are summarised
in Table 7, where overall, the CMP-based models deliver modest but systematic improvements over the
Poisson benchmark. Although the magnitude of these improvements varies across seasons and forecast types,
the CMP-SAS model consistently outperforms the Poisson model in every season considered, suggesting that
the gains in within-sample fit translate effectively to out-of-sample predictive performance, with no clear
evidence of substantial overfitting. In contrast, the fully CMP specification does not exhibit the same level of
consistency: it underperforms relative to the Poisson benchmark in some seasons and forecast markets, while
in cases where it performs better, the gains are generally comparable to those achieved by the CMP-SAS
model. These results further support the value of the SAS formulation, preserving the flexibility afforded by
the CMP likelihood, while offering benefits in terms of parameter inference, interpretability, and robustness
to equidispersion.

                                          N. Zhang et al., A Bayesian CMP model with Spike-and-slab priors          21


                      Season              2020/21    2021/22    2022/23     2023/24    2024/25

                      Match Outcome

                      Pois                 1.497      1.403       1.401      1.327      1.415
                      CMP-SAS              1.480      1.399       1.401      1.326      1.397
                      CMP-Full             1.481      1.396       1.404      1.330      1.391

                      Over-Under 2.5

                      Pois                 1.019      1.063       0.961      0.974      1.025
                      CMP-SAS              0.998      1.056       0.960      0.929      1.004
                      CMP-Full             0.997      1.064       0.967      0.925      1.011

                      Goal Difference
                      Pois                 2.801      2.948       2.878      2.940      2.858
                      CMP-SAS              2.796      2.936       2.861      2.937      2.845
                      CMP-Full             2.806      2.932       2.866      2.948      2.846
Tab. 7: Out-of-sample average Ignorance scores for the second half of each league (𝑛 = 190), for the seasons from
2020/21 up to 2024/25, for the three models under consideration and for three types of market forecasting.




6 Discussion and Conclusions
In this work, we have implemented a generalisation of the conditionally independent Poisson goal model
(Maher, 1982) through the Conway-Maxwell-Poisson likelihood. In particular, we include a flexible spike-and-
slab prior specification over the dispersion parameters, capturing simultaneously the probability of departure
from equidispersion and the level of dispersion in goal-scoring for each team. Model inference is carried out
in a Bayesian framework through a Metropolis-within-Gibbs sampler, leveraging the methods developed by
Benson and Friel (2021) to overcome the intractability of the CMP likelihood. The main contribution of
this novel framework lies in the ability to correctly separate heterogeneities in the dispersion behaviour
of the data. Indeed, we show that it is effective in capturing both over-dispersion and under-dispersion,
while remaining robust to equidispersed settings. Dispersion retrieval capabilities are confirmed through an
extensive set of simulation studies under varying levels of non-equidispersion. The methodology is then
applied to real data from the English Premier League, showcasing its practical applications through new
interpretations of latent characteristics behind goal-scoring behaviour of football teams. In particular, we
show that some teams can display high variance in their offensive capabilities, explaining their inconsistent
scoring patterns throughout a given season. Conversely, other teams are found to be under-dispersed, with
the interpretation that they record a relatively stable number of goals, close to their average. It is worthy
to note that these patterns are not directly related to the overall skill of each team, as non-equidispersion
occurs across teams with diverse final standings within each season.
    The proposed model complements the existing literature on dispersed count data, by demonstrating
how the CMP likelihood with SAS priors can be leveraged for interpretable, unit-specific inference on
non-equidispersion. Our results show that explicitly accounting for dispersion leads to effective and consistent
improvements for in-sample model fit and predictive performance in Premier League scoring data with
respect to the Poisson baseline. It also generalises well to out-of-sample predictive tasks, out-performing
the comparison models across three types of match-level forecasts. While these differences might not be
substantial on average, they can be meaningful in the context of specific teams, where accounting for
dispersion could generate more accurate odds for specific matches. This suggests potential applicability to
betting contexts, although further refinements could be applied. In particular, the model under-predicts
draws, which is likely attributable to the conditional independence assumption between the two match
scores. Additionally, the current parameter estimation treats all historical matches equally, whereas a
weighting scheme that emphasises recent results may better reflect temporal variation in team performance.

22         REFERENCES



Both of these enhancements are applied to the original Poisson framework by Dixon and Coles (1997), and
are expected to improve predictive performance in the CMP setting as well.
    The introduced CMP-SAS model offers an attractive balance between flexibility, robustness to equidis-
persion, and interpretability, enabling probabilistic identification of dispersion while retaining a clear
connection to the underlying count data-generating process. Beyond football, the proposed framework
provides a general and extensible approach for modelling count data in settings where both over- and
under-dispersion may arise. This work illustrates how spike-and-slab constructions can be combined with
the CMP likelihood to make principled, unit-level inferences on dispersion in complex and heterogeneous
count data models.

Code and reproducibility: Historical data of football matches are obtained from https://www.football-
data.co.uk/. All the code to reproduce the figures, tables and analyses in this paper are openly available at
the following github repository: https://github.com/nzhang98/compoisson_goal

Funding: This publication has emanated from research conducted with the financial support of Taighde
Éireann – Research Ireland under Grant number 18/𝐶𝑅𝑇 /6049. The Insight Centre for Data Analytics is
supported by Science Foundation Ireland under Grant Number 12/𝑅𝐶/2289_𝑃 2.



References
Baio, G. and M. Blangiardo (2010). “Bayesian hierarchical model for the prediction of football results.” Journal of Applied
     Statistics, 37(2): pp. 253–264. doi: https://doi.org/10.1080/02664760903456848.
Benson, A. and N. Friel (2021). “Bayesian Inference, Model Selection and Likelihood Estimation using Fast Rejection
     Sampling: The Conway-Maxwell-Poisson Distribution.” Bayesian Analysis, 16(3): pp. 905 –931. doi: 10.1214/20-
     BA1230.
Boshnakov, G., T. Kharrat, and I. G. McHale (2017). “A bivariate Weibull count model for forecasting association football
     scores.” International Journal of Forecasting, 33(2): pp. 458–466. doi: 10.1016/j.ijforecast.2016.11.006.
Castillo, I. and É. Roquain (2020). “On spike and slab empirical Bayes multiple testing.” The Annals of Statistics, 48(5):
     pp. 2548–2574. doi: 10.1214/19-AOS1897.
Constantinou, A. C. and N. E. Fenton (2012). “Solving the problem of inadequate scoring rules for assessing probabilistic
     football forecast models.” Journal of Quantitative Analysis in Sports, 8(1): pp. 1–14. doi: https://doi.org/10.1515/
     1559-0410.1418.
Conway, R. W. and W. L. Maxwell (1962). “A queuing model with state dependent service rates.” Journal of Industrial
     Engineering, 12: pp. 132–136.
Dixon, M. J. and S. G. Coles (1997). “Modelling association football scores and inefficiencies in the football betting
     market.” Journal of the Royal Statistical Society: Series C (Applied Statistics), 46(2): pp. 265–280. doi: https://doi.
     org/10.1111/1467-9876.00065.
Egidi, L. and N. Torelli (2021). “Comparing goal-based and result-based approaches in modelling football outcomes.”
     Social Indicators Research, 156(2): pp. 801–813. doi: https://doi.org/10.1007/s11205-020-02293-z.
Egidi, L., F. Pauli, and N. Torelli (2018). “Combining historical data and bookmakers’ odds in modelling football scores.”
     International Journal of Forecasting, 34(4): pp. 691–707. doi: 10.1016/j.ijforecast.2018.01.001.
Epstein, E. S. (1969). “A scoring system for probability forecasts of ranked categories.” Journal of Applied Meteorology,
     8(6): pp. 985–987. doi: https://doi.org/10.1175/1520-0450(1969)008<0985:ASSFPF>2.0.CO;2.
Florez, M., M. Guindani, and M. Vannucci (2025). “Bayesian Bivariate Conway–Maxwell–Poisson Regression Model for
     Correlated Count Data in Sports.” Journal of Quantitative Analysis in Sports, 21(1): pp. 51–71. doi: https://doi.org/
     10.1515/jqas-2024-0072.
Gelman, A., J. Hwang, and A. Vehtari (2014). “Understanding predictive information criteria for Bayesian models.” Statis-
     tics and Computing, 24(6): pp. 997–1016. doi: https://doi.org/10.1007/s11222-013-9416-2.
George, E. I. and R. E. McCulloch (1993). “Variable selection via Gibbs sampling.” Journal of the American Statistical
     Association, 88(423): pp. 881–889. doi: https://doi.org/10.1080/01621459.1993.10476353.
Guikema, S. D. and J. P. Goffelt (2008). “A flexible count data regression model for risk analysis.” Risk Analysis, 28(1):
     pp. 213–223. doi: 10.1111/j.1539-6924.2008.01014.x.
Ishwaran, H. and J. S. Rao (2005). “Spike and slab variable selection: Frequentist and Bayesian strategies.” The Annals of
     Statistics, 33(2): pp. 730–773. doi: https://doi.org/10.1214/009053604000001147.

                                                                                                  REFERENCES              23


Karlis, D. and I. Ntzoufras (2003). “Analysis of sports data by using bivariate Poisson models.” Journal of the Royal
     Statistical Society: Series D (The Statistician), 52(3): pp. 381–393. doi: 10.1111/1467-9884.00366.
Karlis, D. and I. Ntzoufras (2009). “Bayesian modelling of football outcomes: Using the Skellam’s distribution for the goal
     difference.” IMA Journal of Management Mathematics, 20(2): pp. 133–145. doi: 10.1093/imaman/dpn026.
Maher, M. J. (1982). “Modelling association football scores.” Statistica Neerlandica, 36(3): pp. 109–118. doi: 10.1111/j.
     1467-9574.1982.tb00782.x.
McHale, I. G. and P. A. Scarf (2011). “Modelling the dependence of goals scored by opposing teams in international soccer
     matches.” Statistical Modelling, 11(3): pp. 219–236. doi: 10.1177/1471082X1001100303.
Mitchell, T. J. and J. J. Beauchamp (1988). “Bayesian variable selection in linear regression.” Journal of the American
     Statistical Association, 83(404): pp. 1023–1032. doi: 10.1080/01621459.1988.10478694.
Møller, J., A. N. Pettitt, R. Reeves, and K. K. Berthelsen (2006). “An efficient Markov chain Monte Carlo method for
     distributions with intractable normalising constants.” Biometrika, 93(2): pp. 451–458. doi: 10.1093/biomet/93.2.451.
Moroney, M. (1951). Facts from Figures. Mathematics and Statistics. Harmondsworth, UK: Penguin Books.
Murray, I., Z. Ghahramani, and D. J. C. MacKay (2012). MCMC for doubly-intractable distributions. arXiv: 1206.6848
     [stat.CO].
Neal, P. J. and G. O. Roberts (2006). “Optimal scaling for partially updating MCMC algorithms.” The Annals of Applied
     Probability, 16(2): pp. 475–515. doi: 10.1214/105051605000000791.
Piancastelli, L. S. C., N. Friel, W. Barreto-Souza, and H. Ombao (2023). “Multivariate Conway-Maxwell-Poisson Dis-
     tribution: Sarmanov Method and Doubly Intractable Bayesian Inference.” Journal of Computational and Graphical
     Statistics, 32(2): pp. 483–500. doi: 10.1080/10618600.2022.2116443.
Pollard, R. (1985). “Goal-Scoring and the Negative Binomial Distribution.” The Mathematical Gazette, 69(447): pp. 45–47.
     doi: 10.2307/3616453.
Ridall, P. G., A. C. Titman, and A. N. Pettitt (2025). “Bayesian state-space models for the modelling and prediction of
     the results of English Premier League football.” Journal of the Royal Statistical Society: Series C (Applied Statistics),
     74(3): pp. 717–742. doi: 10.1093/jrsssc/qlae075.
Roberts, G. O., A. Gelman, and W. R. Gilks (1997). “Weak convergence and optimal scaling of random walk Metropolis
     algorithms.” The Annals of Applied Probability, 7(1): pp. 110–120. doi: 10.1214/aoap/1034625254.
Rouder, J. N., J. M. Haaf, and J. Vandekerckhove (2018). “Bayesian inference for psychology, part IV: parameter estima-
     tion and Bayes factors.” Psychonomic Bulletin & Review, 25(1): pp. 102–113. doi: 10.3758/s13423-017-1420-7.
Ruiz, F. J. R. and F. Perez-Cruz (2014). “A generative model for predicting outcomes in college basketball.” Journal of
     Quantitative Analysis in Sports, 10(1): pp. 39–52. doi: 10.1515/jqas-2013-0098.
Shmueli, G., T. P. Minka, J. B. Kadane, S. Borle, and P. Boatwright (2005). “A useful distribution for fitting discrete
     data: Revival of the Conway–Maxwell–Poisson distribution.” Journal of the Royal Statistical Society: Series C (Applied
     Statistics), 54(1): pp. 127–142. doi: 10.1111/j.1467-9876.2005.00474.x.
Spiegelhalter, D. J., N. G. Best, B. P. Carlin, and A. Van Der Linde (2002). “Bayesian measures of model complexity and
     fit.” Journal of the Royal Statistical Society: Series B (Statistical Methodology), 64(4): pp. 583–639. doi: 10.1111/
     1467-9868.00353.
Tadesse, M. and M. Vannucci (Dec. 2021). Handbook of Bayesian Variable Selection. doi: 10.1201/9781003089018.
Watanabe, S. (2010). “Asymptotic equivalence of Bayes cross validation and widely applicable information criterion in
     singular learning theory.” Journal of Machine Learning Research, 11: pp. 3571–3594. doi: 10.48550/arxiv.1004.2316.
Wheatcroft, E. (2021). “Evaluating probabilistic forecasts of football matches: the case against the ranked probability
     score.” Journal of Quantitative Analysis in Sports, 17(4): pp. 273–287. doi: 10.1515/jqas-2019-0089.
Whitaker, G. A., R. Silva, D. Edwards, and I. Kosmidis (2021). “A Bayesian Approach for Determining Player Abilities in
     Football.” Journal of the Royal Statistical Society: Series C (Applied Statistics), 70(1): pp. 139–164. doi: 10.1111/
     rssc.12463.

24        REFERENCES




A - MCMC Strategy for the CMP likelihood
  (Benson and Friel, 2021)
A.1 Exchange MCMC

This method, proposed by (Murray et al., 2012), based on a previous work by (Møller et al., 2006),
is an ingenious solution that circumvents the need to evaluate the full likelihood of doubly-intractable
posterior distributions. The main idea involves augmenting the posterior distribution with auxiliary data 𝑦 ′ ,
independent of 𝑦, by changing the proposal distribution in the following convenient form:

                      ℎ(𝑦 ′ , 𝜃 * |𝑦, 𝜃) = ℎ(𝑦 ′ |𝜃 * , 𝜃, 𝑦)𝑘(𝜃 * |𝑦, 𝜃) = ℎ(𝑦 ′ |𝜃 * )𝑘(𝜃 * |𝜃),
                                                                                               𝑞𝑓 (𝑦 ′ |𝜃 * )
                                                                             ℎ(𝑦 ′ |𝜃 * ) :=                  .
                                                                                                𝒵𝑓 (𝜃 * )

This causes the exchange acceptance ratio of the augmented posterior to simplify in the following manner:
                                                      *
                                          ⎧                                        ⎫
                                          ⎨ 𝑞𝑓 (𝑦|𝜃* ) ℎ(𝑦 ′ , 𝜃|𝑦, 𝜃 * ) 𝑝(𝜃 * ) ⎬
                                                 𝒵 (𝜃 )
                       𝛼𝐸𝑋 (𝜃, 𝜃 * ) = min 1, 𝑞 𝑓(𝑦|𝜃)
                                          ⎩       𝑓       ℎ(𝑦 ′ , 𝜃 * |𝑦, 𝜃) 𝑝(𝜃) ⎭
                                                 𝒵𝑓 (𝜃)
                                                      *          ′
                                          ⎧                                           ⎫
                                          ⎨ 𝑞𝑓 (𝑦|𝜃* ) 𝑞𝑓 (𝑦 |𝜃) 𝑘(𝜃|𝜃 * ) 𝑝(𝜃 * ) ⎬
                                                 𝒵 (𝜃 )     𝒵 (𝜃)
                                     = min 1, 𝑞 𝑓(𝑦|𝜃) 𝑞 (𝑦𝑓 ′ |𝜃* )
                                                  𝑓        𝑓               *     𝑝(𝜃) ⎭
                                                           𝒵𝑓 (𝜃 * ) 𝑘(𝜃 |𝜃)
                                          ⎩
                                                 𝒵𝑓 (𝜃)

                                               𝑞𝑓 (𝑦|𝜃 * ) 𝑞𝑓 (𝑦 ′ |𝜃) 𝑘(𝜃|𝜃 * ) 𝑝(𝜃 * )
                                          {︂                                             }︂
                                     = min 1,                                               ,
                                                𝑞𝑓 (𝑦|𝜃) 𝑞𝑓 (𝑦 ′ |𝜃 * ) 𝑘(𝜃 * |𝜃) 𝑝(𝜃)

which is fully tractable, and crucially, the marginal for 𝜃 in the augmented posterior, under suitable
conditions, is the original target posterior distribution. Among these conditions is that we require exact
samples from the likelihood 𝑓 (𝑦|·) at each proposed state 𝜃, 𝜃 * . Benson and Friel (2021) describe the steps
to obtain these samples through a rejection sampler.



A.2 Rejection Sampler

Denote the target density as:
                                                                𝑞𝑓 (𝑦|𝜃)
                                                    𝑓 (𝑦|𝜃) =            .
                                                                 𝒵𝑓 (𝜃)
To generate draws from 𝑓 (𝑦|𝜃), we consider an envelope distribution 𝑔(𝑦|𝛾) parametrised by 𝛾 ∈ Γ. Assume
that the envelope density can be written in similar form as:
                                                               ∫︁
                                        𝑞𝑔 (𝑦|𝛾)
                               𝑔(𝑦|𝛾) =          ,   𝒵𝑔 (𝛾) = 𝑞𝑔 (𝑦|𝛾) 𝑑𝑥,
                                         𝒵𝑔 (𝛾)
                                                                             𝑦

where the normalizing constant 𝒵𝑔 (𝛾) may be tractable or intractable. Conditions on 𝑔 are that it dominates
the support of 𝑓 and there is a positive enveloping constant 𝑀 that satisfies 𝑀 𝑔(𝑦|𝛾) > 𝑓 (𝑦|𝜃) for all 𝑦.
The optimal 𝑀 is found as:
                                {︂         }︂                 {︂           }︂
                                   𝑓 (𝑦|𝜃)      1/𝒵𝑓 (𝜃)         𝑞𝑓 (𝑦|𝜃)       𝒵𝑔 (𝛾)
                    𝑀𝑓 /𝑔 = sup               =           sup                 =        𝐵 .              (19)
                              𝑦    𝑔(𝑦|𝛾)       1/𝒵 𝑔 (𝛾)  𝑥     𝑞 𝑔 (𝑦|𝛾)      𝒵𝑓 (𝜃) 𝑓 /𝑔

The tractable acceptance probability of a sample 𝑦 * from the rejection sampler is then as follows:
                                     𝑓 (𝑦 * |𝜃)                𝑞𝑓 (𝑦 * |𝜃)/𝒵𝑓 (𝜃)         𝑞𝑓 (𝑦 * |𝜃)
           𝛼𝑅𝑒𝑗 (𝑦 * ) = (︁                        = (︁                               =                   .       (20)
                                                                                        𝐵𝑓 /𝑔 𝑞𝑔 (𝑦 * |𝛾)
                                             )︁                       )︁
                              𝒵𝑔 (𝛾)            *       𝒵𝑔 (𝛾)              *
                              𝒵𝑓 (𝜃) 𝐵𝑓 /𝑔 𝑔(𝑦 |𝛾)      𝒵𝑓 (𝜃) 𝐵𝑓 /𝑔 𝑞𝑔 (𝑦 |𝛾)/𝒵𝑔 (𝛾)

                                                                                                      REFERENCES    25


For the COM-Poisson, following the method developed by (Benson and Friel, 2021), we need to choose
two envelope distributions for when 𝜈 < 1 (overdispersion) and for when 𝜈 ≥ 1 (underdispersion). For the
former case, we use a geometric envelope, while for the latter case we employ a Poisson envelope:
                                        {︃
                                          𝑔(𝑦|𝛾 = 𝑝) = 𝑝(1 − 𝑝)𝑦 , if 𝜈 < 1,
                               𝑔(𝑦|𝛾) =                   𝑦
                                          𝑔(𝑦|𝛾 = 𝜇) = 𝑒𝜇𝜇 𝑦! ,     if 𝜈 ≥ 1,

with associated tractable enveloping bounds:
                                ⎧                  (︁ ⌊︁            ⌋︁)︁
                                                              𝜇
                                ⎪                    𝜈
                                ⎪                        (1−𝑝)  1/𝜈
                                  1        (︁ ⌊︁ 𝜇
                                ⎪
                                ⎪
                                ⎪
                                ⎨𝑝                         ⌋︁)︁                       ,   if 𝜈 < 1,
                                                    𝜇
                                              𝜈                 (︁ ⌊︁          ⌋︁ )︁𝜈
                       𝐵𝑓 /𝑔 =       (1−𝑝)
                                                (1−𝑝)1/𝜈
                                                                  𝜈      𝜇
                                                                                 !
                                                                                                                   (21)
                                ⎪
                                ⎪                                     (1−𝑝)1/𝜈
                                ⎪
                                ⎪ (︁  ⌊𝜇⌋
                                          )︁ 𝜈−1
                                ⎩ 𝜇
                                ⎪
                                                 ,                                        if 𝜈 ≥ 1.
                                     ⌊𝜇⌋!

Details about the justification and proof of the bounds for these two envelopes can be found in Theorem
3.1 of Benson and Friel (2021). Although the rejection sampler is valid for any choice of 𝑝 ∈ (0, 1], the
choice of the parameter 𝑝 in the geometric envelope is made as to maximise the acceptance rate. Although
the computation of the optimal 𝑝 is not available in closed form, a good choice for it is chosen in Benson
and Friel (2021) in order to match the first moment of the geometric distribution to the first moment
approximations of the CMP distribution, obtaining:
                                      1−𝑝      1   1            2𝜈
                                          =𝜇+    −   ⇐⇒ 𝑝 =
                                       𝑝      2𝜈   2        2𝜇𝜈 + 𝜈 + 1




  Algorithm 2: Sampler for COM-Poisson(𝜇, 𝜈) random variables
Input: Parameters 𝜃 = (𝜇, 𝜈)
START
if 𝜈 ≥ 1 then
    Sample 𝑦 ′ ∼ Poisson(𝜇)
                [𝜈≥1]
    Compute 𝐵𝑓 /𝑔 using Eq.[21]
                                                 ′
                                             (𝜇𝑦 /𝑦 ′ !)𝜈
    Set acceptance ratio as 𝛼rej =                           according to Eq.[20]
                                          𝐵𝑓 /𝑔 (𝜇𝑦′ /𝑦 ′ !)
                                           [𝜈≥1]


end
if 𝜈 ≤ 1 then
                   2𝜈
    Compute 𝑝 = 2𝜇𝜈+1+𝜈 and sample 𝑦 ′ ∼ Geometric(𝑝)
                  [𝜈≤1]
    Compute 𝐵𝑓 /𝑔         using Eq.[21]
                                                 ′
                                             (𝜇𝑦 /𝑦 ′ !)𝜈
    Set acceptance ratio as 𝛼rej =                          according to Eq.[20]
                                          𝐵𝑓 /𝑔 𝑝(1−𝑝)𝑦′
                                           [𝜈≤1]


end
Generate 𝑢 ∼ Uniform(0, 1)
if 𝑢 ≤ 𝛼rej then
    return 𝑦 ′
else
    GO TO START
end

26         REFERENCES



A.3 Unbiased estimator for intractable likelihood

Using Eq.[19], we can rewrite the normalizing constant of the likelihood as:

                                                      1        1 𝑀𝑓 /𝑔
                                                           =              ,                                             (22)
                                                    𝒵𝑓 (𝜃)   𝒵𝑔 (𝛾) 𝐵𝑓 /𝑔

where all the terms on the right-hand side are known (with the weak assumption that 𝒵𝑔 (𝛾) is known)
except the intractable bound 𝑀𝑓 /𝑔 , which can be estimated by running the rejection sampling at the given
parameter 𝜃 and record the number of draws 𝑛𝑟 required to obtain 𝑟 acceptances. The unbiased estimate
for the bound based on 𝑟 is given as:
                                                 ̂︁(𝑟) = 𝑛𝑟 .
                                                 𝑀 𝑓 /𝑔  𝑟
We can now replace the intractable bound in Eq.[22] with its estimate, and obtain an unbiased estimator
for the complete intractable likelihood of the form as:

                                                                   𝑛          ̂︁(𝑟)
                                                                     𝑞𝑓 (𝑦|𝜃) 𝑀 𝑓 /𝑔
                                                                  ∏︁
                                            𝑓^(𝑟) (𝑦1:𝑛 |𝜃1 ) =                        .
                                                                        𝒵𝑔 (𝛾) 𝐵𝑓 /𝑔
                                                                  𝑖=1

For a more detailed description of the method, refer to Section 3.3 of (Benson and Friel, 2021).



B - Full conditionals for the CMP-SAS model
–    For the latent assignments 𝑍, the posterior factorises as follows:

             𝑃 (𝑍 | 𝑌 , 𝛼, 𝛽, 𝛾, 𝜂, 𝑝)
                      𝑁
                      ∏︁
                  =         𝑃 (𝑍𝑖 | 𝑌 , 𝛼, 𝛽, 𝛾, 𝜂, 𝑍−𝑖 , 𝑝)
                      𝑖=1
                      𝑁
                      ∏︁
                  ∝         𝑃 (𝑌𝑖,· | 𝛼𝑖 , 𝛽−𝑖 , 𝛾, 𝜂𝑖 , 𝑍𝑖 )𝜋(𝑍𝑖 | 𝑝𝑖 )𝜋(𝑝𝑖 )
                      𝑖=1
                      𝑁 ∏︁
                      ∏︁
                                     𝐻
                                         | 𝜇𝐻                 𝐴      𝐴
                           [︀                                                  ]︀
                  =          𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗    𝑖,𝑗 , 𝜈𝑖 )𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗 | 𝜇𝑖,𝑗 , 𝜈𝑖 ) 𝑓Bern (𝑍𝑖 | 𝑝𝑖 )𝑓Beta (𝑝𝑖 | 𝑎𝑝 , 𝑏𝑝 )
                      𝑖=1 𝑗̸=𝑖

     where the conditional assignments 𝑍𝑖 depend only on 𝑌𝑖,· , i.e. the observations concerning the scores of
     team 𝑖, and as such is independent of the other assignments 𝑍−𝑖 and 𝜂−𝑖 .

–    For the hierarchical assignment probabilities 𝑝, the full conditional factorises as
                                                      𝑁
                                                      ∏︁                                         𝑁
                                                                                                 ∏︁
                    𝑃 (𝑝 | 𝑌 , 𝛼, 𝛽, 𝛾, 𝑍, 𝜂) =             𝑃 (𝑝𝑖 | 𝑌 , 𝛼, 𝛽, 𝛾, 𝑝−𝑖 , 𝑍, 𝜂) =         𝑃 (𝑝𝑖 | 𝑍𝑖 ).
                                                      𝑖=1                                        𝑖=1

     Accordingly, the Gibbs update is performed by drawing 𝑝𝑖 independently across 𝑖:
                                                      𝑁
                                                      ∏︁
                                          𝑝|𝑍 ∼             Beta(𝛼𝑝 + 𝑍𝑖 , 𝛽𝑝 + 1 − 𝑍𝑖 ) .
                                                      𝑖=1

–    The latent dispersion 𝜂𝑖 and attack 𝛼𝑖 parameters are positively correlated and updated jointly, as
     explained in Section 3.3. Observations of interest are the the scores of team 𝑖, 𝑌𝑖· . Additionally, the
     change in 𝛼𝑖 induces a deterministic change in 𝛼𝑁 from the constraint [8], influencing the terms 𝑌𝑁 · of

                                                                                                                 REFERENCES    27


    the likelihood. To reflect this change in 𝛼𝑁 , 𝜂𝑁 is jointly proposed, and the resulting full conditional
    for 𝑖 = 1, . . . , 𝑁 − 1 is:

                  𝑃 (𝛼𝑖 , 𝜂𝑖 , 𝜂𝑁 | 𝑌 , 𝛼−{𝑖,𝑁 } , 𝛽, 𝛾, 𝑝, 𝑍, 𝜂−{𝑖,𝑁 } )
                   ∝ 𝑃 (𝑌𝑖· | 𝛼𝑖 , 𝛽−𝑖 , 𝛾, 𝑍𝑖 , 𝜂𝑖 )𝜋(𝛼𝑖 )𝜋(𝜂𝑖 )𝑃 (𝑌𝑁 · | 𝛼𝑁 , 𝛽−𝑁 , 𝛾, 𝑍𝑁 , 𝜂𝑁 )𝜋(𝜂𝑁 )
                     ∏︁ [︀
                                    𝐻
                                         | 𝜇𝐻                 𝐴      𝐴                       2               2
                                                                               ]︀
                   =      𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗       𝑖,𝑗 , 𝜈𝑖 )𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗 | 𝜇𝑖,𝑗 , 𝜈𝑖 ) 𝑓𝒩 (𝛼𝑖 | 0, 𝜎𝛼 )𝑓𝒩 (𝜂𝑖 | 0, 𝜎𝜂 )
                      𝑗̸=𝑖
                          ∏︁ [︀
                                       𝐻
                                           | 𝜇𝐻                 𝐴      𝐴                       2
                                                                                 ]︀
                      ×        𝑓𝐶𝑀 𝑃 (𝑦𝑁,𝑗    𝑁,𝑗 , 𝜈𝑁 )𝑓𝐶𝑀 𝑃 (𝑦𝑁,𝑗 | 𝜇𝑁,𝑗 , 𝜈𝑁 ) 𝑓𝒩 (𝜂𝑁 | 0, 𝜎𝜂 ),
                          𝑗̸=𝑁

    which is not tractable given the normalizing constants in 𝑓𝐶𝑀 𝑃 . We employ a MH step with pos-
    itively correlated bivariate proposal distribution centred at the previous state according to Eq. [9]
    to generate {𝛼𝑖* , 𝜂𝑖* }, and the corresponding induced proposal from Eq.[10] to retrieve {𝛼𝑁   * , 𝜂 * }. De-
                                                                                                          𝑁
    note the current state space with 𝜃, and the state space with the proposal {𝛼𝑖* , 𝛼𝑁    * , 𝜂 * , 𝜂 * } as 𝜃 * .
                                                                                                 𝑖     𝑁
    Draw auxiliary data 𝑌𝑖,·      ′ , 𝑌 ′ ∼ CMP(𝜃 * ). The resulting parameters are accepted with probability
                                       𝑁,·
                              *
    𝑎({𝛼𝑖 , 𝛼𝑁 , 𝜂𝑖 , 𝜂𝑁 }, {𝛼𝑖 , 𝛼𝑁* , 𝜂 * , 𝜂 * }) equal to:
                                     {︂ 𝑖∏︀ 𝑁         𝐻  𝐴     * 𝐻′ 𝐴′
                                            𝑗̸=𝑖
                                                   𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃 )𝑞(𝑦𝑖,𝑗 , 𝑦𝑖,𝑗 | 𝜃) 𝑓𝒩 (𝛼*𝑖 | 0, 𝜎𝛼
                                                                                                       2
                                                                                                         )𝑓𝒩 (𝜂𝑖* | 0, 𝜎𝜂2 )
                     𝐴𝛼,𝜂 = min 1, ∏︀                                      ′    ′
                                                      𝐻 , 𝑦 𝐴 | 𝜃)𝑞(𝑦 𝐻 , 𝑦 𝐴 | 𝜃 * ) 𝑓 (𝛼 | 0, 𝜎 2 )𝑓 (𝜂 | 0, 𝜎 2 )
                                            𝑗̸=𝑖
                                                   𝑞(𝑦𝑖,𝑗  𝑖,𝑗       𝑖,𝑗   𝑖,𝑗         𝒩  𝑖      𝛽 𝒩     𝑖      𝜂

                                                                         𝐻′     𝐴′
                                          ∏︀        𝐻      𝐴
                                                               | 𝜃 * )𝑞(𝑦𝑁,𝑗
                                                                                                            }︂
                                            𝑗̸=𝑁
                                                 𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗               , 𝑦𝑁,𝑗 | 𝜃) 𝑓𝒩 (𝜂 * | 0, 𝜎𝜂2 )
                                                                                              𝑁
                                        × ∏︀        𝐻      𝐴            𝐻′     𝐴′                       2
                                                                                                               ,
                                                                                      *
                                                       𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗 | 𝜃)𝑞(𝑦𝑁,𝑗 , 𝑦𝑁,𝑗 | 𝜃 ) 𝑓𝒩 (𝜂𝑁 | 0, 𝜎𝜂 )
                                               𝑗̸=𝑁


     where we omit the symmetric proposal kernels 𝑘(· | ·) and the normalizing constant 𝒵(𝜃), 𝒵(𝜃 * ) as
    they cancel out.
–   For the defence parameters 𝛽𝑖 , the observations of interest will be the goals conceded by team 𝑖, 𝑌·,𝑖 .
    Similarly to the attack case, changes to 𝛽𝑖 induce changes to 𝛽𝑁 . The full conditionals for 𝑖 = 1, . . . , 𝑁 −1
    is:

                   𝑃 (𝛽𝑖 | 𝑌 , 𝛼, 𝛽−𝑖 , 𝛾, 𝜂, 𝑍, 𝑝)
                          ∝ 𝑃 (𝑌·,𝑖 | 𝛼−𝑖 , 𝛽𝑖 , 𝛾, 𝑍−𝑖 , 𝜂−𝑖 )𝜋(𝛽𝑖 )𝑃 (𝑌·,𝑁 | 𝛼−𝑁 , 𝛽𝑁 , 𝛾, 𝑍−𝑁 , 𝜂−𝑁 )
                            ∏︁ [︀
                                           𝐻
                                               | 𝜇𝐻                  𝐴      𝐴                       2
                                                                                      ]︀
                          =      𝑓𝐶𝑀 𝑃 (𝑦𝑗,𝑖       𝑗,𝑖 , 𝜈𝑗 )𝑓𝐶𝑀 𝑃 (𝑦𝑗,𝑖 | 𝜇𝑗,𝑖 , 𝜈𝑗 ) 𝑓𝒩 (𝛽𝑖 | 0, 𝜎𝛽 )
                             𝑗̸=𝑖
                                 ∏︁ [︀
                                                 𝐻
                                                     | 𝜇𝐻                 𝐴      𝐴
                                                                                           ]︀
                             ×           𝑓𝐶𝑀 𝑃 (𝑦𝑗,𝑁    𝑗,𝑁 , 𝜈𝑗 )𝑓𝐶𝑀 𝑃 (𝑦𝑗,𝑁 | 𝜇𝑗,𝑁 , 𝜈𝑗 ) ,
                                 𝑗̸=𝑁

    which is likewise intractable. We generate a proposal defence parameter 𝛽𝑖* and the induced change
        * according to Eqs.[7-8]. Define the current state space with 𝜃, and with 𝜃 * the state space with
    in 𝛽𝑁
    the proposal parameters {𝛽𝑖* , 𝛽𝑁
                                    * }, and sample auxiliary data 𝑌 ′ , 𝑌 ′
                                                                                      ·,𝑖
                                                                                                        *
                                                                                             ·,𝑁 ∼ CMP(𝜃 ). The resulting
    acceptance probability of transitioning from {𝛽𝑖 , 𝛽𝑁 } to {𝛽𝑖 , 𝛽𝑁 } is: *    *
                               {︂ ∏︀                               𝐻′     𝐴′
                                      𝑗̸=𝑖
                                              𝐻
                                           𝑞(𝑦𝑗,𝑖    𝐴
                                                  , 𝑦𝑗,𝑖 | 𝜃 * )𝑞(𝑦𝑗,𝑖 , 𝑦𝑗,𝑖 | 𝜃) 𝑓𝒩 (𝛽𝑖* | 0, 𝜎𝛽2 )
                       𝐴𝛽 = min 1, ∏︀         𝐻      𝐴            𝐻 ′    𝐴′                      2
                                                                                *
                                                      𝑞(𝑦𝑗,𝑖 , 𝑦𝑗,𝑖 | 𝜃)𝑞(𝑦𝑗,𝑖 , 𝑦𝑗,𝑖 | 𝜃 ) 𝑓𝒩 (𝛽𝑖 | 0, 𝜎𝛽 )
                                               𝑗̸=𝑖
                                                                            𝐻′     𝐴′
                                            ∏︀         𝐻      𝐴
                                                                  | 𝜃 * )𝑞(𝑦𝑗,𝑁                  *
                                                                                                              }︂
                                               𝑗̸=𝑁
                                                    𝑞(𝑦𝑗,𝑁 , 𝑦𝑗,𝑁               , 𝑦𝑗,𝑁 | 𝜃) 𝑓𝒩 (𝛽𝑁 | 0, 𝜎𝛽2 )
                                          × ∏︀         𝐻      𝐴            𝐻′     𝐴′                      2
                                                                                         *
                                                          𝑞(𝑦𝑗,𝑁 , 𝑦𝑗,𝑁 | 𝜃)𝑞(𝑦𝑗,𝑁 , 𝑦𝑗,𝑁 | 𝜃 ) 𝑓𝒩 (𝛽𝑁 | 0, 𝜎𝛽 )
                                                   𝑗̸=𝑁


    where we omit the symmetric proposal kernels 𝑘(· | ·) the normalizing constant 𝒵(𝜃), 𝒵(𝜃 * ) as they
    cancel out.
–   Lastly, for the home coefficient 𝛾, the full conditional is retrieved as:

                                 𝑃 (𝛾 |𝑌 , 𝛼, 𝛽, 𝜂, 𝑍, 𝑝) ∝ 𝑃 (𝑌 𝐻 | 𝛼, 𝛽, 𝛾, 𝑍, 𝜂)𝜋(𝛾)
                                              𝑁 ∏︁
                                              ∏︁
                                                             𝐻
                                                                 | 𝜇𝐻                        2
                                                   [︀                         ]︀
                                          =          𝑓𝐶𝑀 𝑃 (𝑦𝑖,𝑗    𝑖,𝑗 , 𝜈𝑖 ) × 𝑓𝒩 (𝛾 | 0, 𝜎𝛾 ),
                                              𝑖=1 𝑗̸=𝑖

28         REFERENCES



     where we only need to consider the goals scored by the home teams, 𝑌 𝐻 = {𝑦𝑖,𝑗     𝐻 }𝑁
                                                                                           𝑖=1,𝑗̸=𝑖 , and is
     analogously intractable. We proceed in a similar fashion, with a Gaussian proposal:

                                          𝛾 * ∼ 𝑘(𝛾 * | 𝛾) = Normal(𝛾, 𝑠2𝛾 ).
                                                                                                    ′
     We denote the current state space with 𝜃, and the proposal state space by 𝜃 * . Sample 𝑌 𝐻 ∼ CMP(𝜃 * ),
     and evaluate the transition probability from 𝛾 to 𝛾 * :
                                                                   𝐻′
                                  {︃ ∏︀𝑁 ∏︀                                                 }︃
                                                        𝐻     *                  *       2
                                        𝑖=1    𝑗̸=𝑖 𝑞(𝑦𝑖,𝑗 | 𝜃 )𝑞(𝑦𝑖,𝑗 | 𝜃) 𝑓𝒩 (𝛾 | 0, 𝜎𝛾 )
                       𝐴𝛾 = min 1, ∏︀𝑁 ∏︀                                               2
                                                                                               .
                                                    𝑞(𝑦 𝐻 | 𝜃)𝑞(𝑦 𝐻 | 𝜃 * ) 𝑓𝒩 (𝛾 | 0, 𝜎𝛾 )
                                                                    ′
                                          𝑖=1    𝑗̸=𝑖     𝑖,𝑗            𝑖,𝑗




C Premier League Season 2023/24

Tab. 8: - Summary of 2023/24 Premier League season. Acronyms read Goals For (GF), Goals Against (GA), Goals Differ-
ence (GD = GF-GA).

                     Team                 Wins    Draws         Losses    GF   GA    GD    Points

                     Manchester City       28        7            3       96    34   +62    91
                     Arsenal               28        5            5       91    29   +62    89
                     Liverpool             24       10            4       86    41   +45    82
                     Aston Villa           20        8           10       76    61   +15    68
                     Tottenham             20        6           12       74    61   +13    66
                     Chelsea               18        9           11       77    63   +14    63
                     Newcastle United      18        6           14       85    62   +23    60
                     Manchester United     18        6           14       57    58    -1    60
                     West Ham United       14       10           14       60    74   -14    52
                     Crystal Palace        13       10           15       57    58    -1    49
                     Brighton              12       12           14       55    62    -7    48
                     Bournemouth           13        9           16       54    67   -13    48
                     Fulham                13        8           17       55    61    -6    47
                     Wolves                13        7           18       50    65   -15    46
                     Everton               13        9           16       40    51   -11    40
                     Brentford             10        9           19       56    65    -9    39
                     Nott’m Forest          9        9           20       49    67   -18    32
                     Luton Town             6        8           24       52   85    -33    26
                     Burnley                5        9           24       41    78   -37    24
                     Sheffield United       3        7           28       35   104   -69    16


