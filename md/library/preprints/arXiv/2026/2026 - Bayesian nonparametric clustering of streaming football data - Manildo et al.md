<!-- source: library/preprints/arXiv/2026/2026 - Bayesian nonparametric clustering of streaming football data - Manildo et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.03880 -->
<!-- authors: Paolo Manildo, Amerigo Novaro -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-03; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Bayesian nonparametric clustering of streaming football data

                                              Bayesian nonparametric clustering of streaming football data
                                                                           Paolo Manildo∗1 and Amerigo Novaro†1
                                                             1
                                                                 Department of Statistical Sciences, University of Padua, Italy
arXiv:2612.03880v1 [stat.CO] 2 Dec 2026




                                                                                             Abstract

                                                        Location and frequency of ball passes during football matches can be used to characterize
                                                    teams’ playing style, which we model using a Bayesian nonparametric framework for clus-
                                                    tering of spatial count data. Each team performance is synthesized through a spline basis
                                                    reconstruction of the latent random field underlying the number of passes across the pitch,
                                                    and the set of coefficients for each team performance is modeled using a Dirichlet process
                                                    mixture model. The recursive updating property of the Bayesian posterior distribution is
                                                    exploited to manage a stream of data, allowing new observations to be either assigned to
                                                    existing clusters or to form new ones. A mean field variational Bayes algorithm is developed
                                                    for computational efficiency. The method is illustrated through a simulation study and ap-
                                                    plied to football data. The resulting clusters are used to characterize diverse playing styles
                                                    and to understand which characteristics of a specific team are related to them.

                                          Keywords: Dirichlet Process Mixture Model; Football Analytics; Spatial Count Data; Stream-
                                          ing Data; Variational Inference.


                                          1        Introduction
                                          Football analytics has become increasingly relevant for clubs, analysts and journalists, and it
                                          focuses on monitoring data about the evolution of matches and teams. The growing availabil-
                                          ity of information on live event and tracking data favored the development of more detailed
                                          methodologies to describe matches, and some metrics, such as expected goals (Rathke, 2017),
                                          have entered the common vocabulary of football discussion. Moreover, football has undergone
                                          a continuous tactical evolution and analyzing performance data from both the team itself and
                                          its opponents can help identify strengths and weaknesses and guide adjustments to the team’s
                                          playing style.
                                              A simple and informative way to describe a team’s playing style is to monitor where and
                                          how often it passes the ball. Two teams with the same number of passes may display very
                                          different approaches: one may favor wing play, concentrating touches near the sidelines, while
                                          another, closer to the so-called tiki-taka style, may occupy the pitch more uniformly, with a
                                          predominance of central play. The total number of passes can also be indicative of playing style,
                                          as a low number of passes may reflect limited ball possession, with a preference for direct play
                                              ∗
                                                  paolo.manildo@phd.unipd.it
                                              †
                                                  amerigo.novaro@phd.unipd.it


                                                                                                  1
and counterattacks. These features also depend on the opponent: a mid-table team is more
likely to control the game against weaker sides, whereas the dynamic may reverse against top
teams.
    Bayesian statistics has been exploited in sports analysis for handling complex data and
incorporating prior information (Santos-Fernandez et al., 2019). For football analytics it has
been used in modeling frameworks for tracking data (Schiavon and Canale, 2021), for treating
data about on-ball events (Decroos et al., 2020) and for monitoring player abilities (Whitaker
et al., 2021). Focusing on the analysis of the style of playing, match information has been treated
as passing networks (López Peña and Touchette, 2013; Gyarmati et al., 2014; Diquigiovanni and
Scarpa, 2019), or considering the precise location and the spatial patterns of tracking and event
data (Bialkowski et al., 2014; Amezouwui et al., 2025). However, there is no strict definition of
the playing styles based on event data. There is no pre-specified number of groups and some
teams could also adopt different styles over an entire match (or an entire season). For this
reason, a clustering procedure with a given number of clusters provides a single partition of a
collection of matches and could be limiting to describe the different playing styles. Moreover,
the styles of playing can evolve over time, with innovative tactical approaches adopted going
forward in a season. In this paper, we evaluate the style of playing based on the passes made
by a team during the match and we consider them as the realization of a latent random field
over the pitch. More precisely, the frequency and the location of the passes describe how and
where the teams are having the possession of the ball. This idea of spatial models approximated
through the location of events is considered similarly for basketball in Miller et al. (2014), where
they evaluate the shooting intensities.
    In the present work, we approximate the style of play on the field through a spline basis
expansion, so that each team performance can be summarized by a vector of coefficients. This
procedure transforms an otherwise high-dimensional problem into a lower-dimensional, more
tractable one. Next, to capture the heterogeneity in the diverse playing styles, we model these
coefficients through a Dirichlet process mixture (Ferguson, 1973; Antoniak, 1974; Escobar and
West, 1995). In this way, we do not impose a priori a precise number of playing styles, but
infer it from the data. Furthermore, having assigned to each team performance a probability
distribution over the inferred playing styles, rather than just a cluster assignment, is useful in
situations where performances share features of more than one style.
    Sports performance data are continuously available and arrive in a steady stream, as matches
in modern football are played weekly, if not daily, when considering both European competitions
and senior international fixtures. Therefore, the statistical methodology should be suited to
quickly handling new data to be evaluated against existing clusters and should allow for the
creation of new clusters if atypical matches with new characteristics appear. To this end, we
exploit a recursive updating idea of the Bayesian posterior, consistent with streaming variational
approaches (Broderick et al., 2013; Lin, 2013) and with recent sequential methods for football
data (Nipoti and Schiavon, 2025). Thus, we develop a mean field variational inference algorithm
(Blei and Jordan, 2006) that makes the procedure fast enough for routine use.
    Our contribution is both methodological and applied. From a methodological point of view,
we propose a method for the streaming clustering of spatial count data, exploiting a functional
representation of the latent intensity, with a Bayesian nonparametric mixture and a fast vari-


                                                 2
ational updating scheme. From an applied point of view, we characterize the different styles
of playing across heterogeneous competitions in recent years, including both club and national
team matches as well as matches of both men and women, proposing a method that can be
updated for incoming matches. The paper is organized as follows. Section 2 describes the
data, and Section 3 presents the model and the variational streaming algorithm, with detailed
computations reported in the Supplementary Material. Section 4 reports a simulation study,
Section 5 presents the application to football data, and Section 6 concludes with a discussion
and directions for future work.


2    Data
The purpose of this work is to evaluate a team’s spatial arrangement and playing characteristics
in individual matches; to this end, passing information is used as a proxy for such behavior.
The data used in this study are publicly available from StatsBomb (2025) Open Data and
were accessed and processed using the R package StatsBombR (Yam, 2020), which provides an
interface to retrieve detailed event data for football matches. More precisely, these datasets
consist of objects containing instantaneous and spatially localized information: for each match,
data are available on multiple events occurring throughout the whole match, including the exact
moment at which each event occurred and the exact location on the pitch where it took place.
Since we aggregate the passes over the match, we ignore the information about the timing of
the single events. The dataset includes 3424 matches, including both club and international
competitions and involving both men’s and women’s matches. However, StatsBomb Open Data
do not form a random sample of matches, since seasons, competitions and teams are selected by
the provider and some teams are recorded more frequently. This limitation should be considered
when interpreting the results of the clustering.
     To study how teams tactically approach a match, we discretized the football pitch into a grid
of Nr × Nc cells, with Nr = 18 and Nc = 20 (18 along the width and 20 along the length of the
pitch), so that each cell covers an area of approximately 3.8 × 5.2 meters on a standard pitch of
105 × 68 meters. Within each cell, passing information is summarized by raw counts. The grid
resolution was chosen to be fine enough to preserve the spatial information of each match. That
is, our data consist of, for each grid cell, the number of passes originating from that specific cell
during the whole match. All passes are considered (including also the set pieces) and the pitch
is oriented so that every team attacks from left to right. Since teams switch sides at halftime,
the grid was inverted after the first half to ensure a consistent interpretation of the data. Hence,
each match provides two statistical observations, one for each team. As an illustrative example,
in Figure 1 we show a graphical representation of two statistical units, obtained through the
operations just described, which correspond to a Serie A 2021/2022 match between Juventus
and Udinese. One can observe how the grid reflects a general spatial organization on the pitch,
displaying a C-shaped structure: more centrally concentrated play in the defensive phase and a
progressive spread toward the wings when advancing into the opponent’s half. The two heatmaps
also reveal differences both in terms of volume (Udinese shows a lower average number of passes
per cell) and in terms of positioning (given a similar overall shape, Juventus exhibits a denser
semicircular pattern shifted more toward the right side).


                                                 3
     Udinese vs Juventus                         Juventus vs Udinese

                                                                                         n° passes
                                                                                                 8
                                                                                                 7
                                                                                                 6
                                                                                                 5
                                                                                                 4
                                                                                                 3
                                                                                                 2
                                                                                                 1
                                                                                                 0




Figure 1: Heatmaps of the passes of Juventus (home team, left) and Udinese (away team, right)
in their Serie A 2021/2022 match. In both panels, each team attacks from left to right and the
horizontal axis corresponds to the length of the pitch.

   By also examining other heatmaps, an exploratory analysis reveals that, in general, two main
aspects characterize a team’s tactical approach:

    1. the position of passes: how much the usual structure is shifted toward the opponent’s
       half, how dense the wings are compared to the center, and how play is built from the
       defense (e.g., how quickly the ball is moved to the flanks);

    2. the frequency of passes: a lower volume may indicate reduced ball possession and a
       playing style more oriented toward long balls and counterattacks.

Additional contextual features that could also be included are available in the StatsBombR
datasets, such as the type of competition (club or international), the country in which the
match is played, the gender of the players or the relevant football season. We have not included
these aspects in our model, which remains an unsupervised learning algorithm, described in
Section 3. However, we have used them in Section 5 to post-process the model’s output and
derive insights into the evolution of teams’ playing styles, national peculiarities and the features
related to a more defensive approach rather than a tactical plan based on ball possession.


3     Methodology
Let Yi , for i = 1, . . . , n, be Nr × Nc count matrices obtained by discretizing a spatial point
process over a spatial domain D. The entry Yi,(r,c) represents the number of events recorded
during observation i in the grid cell located at row r and column c. We represent each Yi in
vector form using the vectorization operator vec(Yi ), which forms a statistical unit, supported
on the high-dimensional space NNr Nc . Such vectors often show significant discrepancies between
neighboring cells, caused by fluctuations in the exact event location and by the discretization of
the domain. For this reason, the data are first pre-processed through a smoothing procedure,
which summarizes each observation through a vector of spline coefficients bi ∈ RKs Kt , with
Ks × Kt ≪ Nr × Nc . Then, a Bayesian nonparametric model (for a review, see Hjort et al.,
2010) is fitted to the coefficients b1 , . . . , bn to get a clustering of the observations. Inference
is based on a variational approximation of the posterior, which is extended to treat streaming
data.

                                                  4
3.1   Smoothing of the latent field
Let Dr,c denote the cell at row r and column c resulting from the discretization of D. Assuming
that events occur independently within each cell and that simultaneous events have probability
zero, the count Yi,(r,c) is assumed to follow a Poisson distribution:

                                                  Z                    !
                                Yi,(r,c) ∼ Pois           λi (s, t) ds dt ,
                                                  Dr,c


where λi (s, t) denotes a latent intensity field. The integral of this intensity over Dr,c can be
approximated by             Z
                                 λi (s, t) ds dt ≈ |Dr,c | exp {xi (sr , tc )} ,
                              Dr,c

where xi (s, t) = log λi (s, t) is the latent log-intensity field, |Dr,c | denotes the area of the cell
at row r and column c, and (sr , tc ) denotes the coordinates of its center. We project each log-
intensity field onto a tensor product spline subspace (for a reference, see Ramsay and Silverman,
1997)
                              xi (s, t) = Φs (s)⊤ Bi Φt (t), i = 1, . . . , n
                                        1×Ks Ks ×Kt Kt ×1

where Φs (s) and Φt (t) are vectors of spline basis functions evaluated at s and t respectively.
Note that, since |Dr,c | is constant across cells, the term log |Dr,c | can be absorbed into the
intercept.
    To simplify notation, we denote by Φs and Φt the matrices whose columns contain the spline
basis vectors evaluated at the cell centers s1 , . . . , sNr and t1 , . . . , tNc , respectively.
    We denote by ⊗ the Kronecker product and let bi = vec(Bi ) represent the vectorized spline
coefficient matrix. Accordingly, we fit the following generalized linear model to each observation:
                                                                
                      vec(Yi ) ∼ Pois exp{(Φ⊤    ⊤
                                            t ⊗ Φs ) bi } ,            i = 1, . . . , n.

    A Gaussian prior distribution for each bi is used to smooth the bivariate functions by penaliz-
ing local differences in their latent fields. For each observation, the optimal degree of smoothing
is obtained via Generalized Cross Validation (Craven and Wahba, 1978). In this way, the num-
ber of basis functions can be chosen to be sufficiently large, since the degree of smoothing is
controlled by the selected penalty. Such a specification can be seen as a discretized version of a
log-Gaussian Cox process for the event locations (Diggle, 2013), which is a standard approxima-
tion for inference on point processes. Moreover, our choice allows us to work on a common grid
and, consequently, each observation is described by the same set of features. This is useful for
the subsequent clustering step, which uses as input the estimates of the coefficients. To avoid
the typical problems arising in high-dimensional clustering (Chandra et al., 2023), we advocate
using moderate values of Ks and Kt .
    Figure 2 illustrates how smoothing works using the Sampdoria vs. Napoli match (Serie A
2015/2016) as an example, with Ks = 8 and Kt = 8. On the left, the raw count matrix obtained
from discretization into 18 × 20 cells is reported, while on the right its smoothed counterpart is
shown. For this particular match, one can see that Sampdoria explored only limited areas of the
pitch, including, as expected, their own corners and the opponent’s penalty area. The number


                                                      5
     Sampdoria vs Napoli

                                                                                        n° passes
                                                                                                8
                                                                                                7
                                                                                                6
                                                                                                5
                                                                                                4
                                                                                                3
                                                                                                2
                                                                                                1
                                                                                                0




Figure 2: Example of smoothing of a single observation: passes of Sampdoria (home team) in
the match against Napoli (Serie A 2015/2016), both considering raw counts (left) and smoothed
version (right). Sampdoria attacks from left to right and both panels share the color scale.


of passes does not appear particularly high, and the highest pass counts are concentrated just
before the halfway line, indicating a generally more defensive approach to the game.
    Such an approach is convenient because, in addition to reducing the dimensionality from 360
to 64, the compact support property of spline bases (Ramsay and Silverman, 1997) preserves the
interpretation of each coefficient as the local contribution to the log pass rate around a specific
area of the pitch, and allows a smooth representation of the phenomenon using a weighted
combination of them. To understand the meaning of the field and to highlight why different
playing styles can be encoded through different distributions of the coefficients of specific bases,
we show in Figure 3 three of the 64 tensor product basis functions. We focus on three splines
related to the central part of the pitch with respect to the vertical axis, at three different levels
along the horizontal one. Each plot shows the expected number of passes associated with a given
basis, obtained by assigning value 1 to the corresponding coefficient in bi and 0 to all others. To
facilitate interpretation, the color palette has been rescaled so that minimum values are shown
in white and maximum values in dark green.
    Table 1 summarizes the empirical mean of the corresponding coefficients for some teams,
along with other descriptive characteristics, such as the number of observations in the dataset
for each team, the number of home matches and the range of years covered. The teams in
Table 1 were selected as heterogeneous examples in terms of level, while splines 19, 27 and 43
are the basis functions shown in Figure 3. Teams with higher mean values for spline 43, such as
Barcelona and Paris Saint-Germain, tend to play further forward, while Bristol City WFC and


  Spline 19                         Spline 27                         Spline 43




Figure 3: Example of three tensor-product spline bases representing different areas of the football
pitch, corresponding to splines 19, 27 and 43 in Table 1.


                                                 6
Table 1: Characteristics of some teams in the dataset, including the number of observations, the
range of recorded years, and the mean coefficients of certain splines corresponding to specific
areas of the pitch.
      Team                    Spline 19     Spline 27     Spline 43     Obs.    Home     Years
      All teams                   0.580         0.795         0.105     6848    3424   1958–2025
      Paris Saint-Germain         1.035         1.593         0.576       95      51   2015–2023
      Barcelona                   0.791         1.418         0.847      530     268   1973–2021
      Tottenham Hotspur           0.536         0.676         0.018       41      21   2003–2021
      Sampdoria                   0.627         0.901         0.189       38      19   2015–2016
      OGC Nice                    1.038         1.331        −0.018       42      21   2015–2023
      Bristol City WFC            0.290         0.185        −0.236       56      27   2018–2021
      Getafe                      0.428         0.533        −0.082       61      30   2004–2021


Getafe tend to play more in defense. Other teams, such as Sampdoria and Tottenham Hotspur,
occupy intermediate positions. Such results are consistent with what we would expect from
these teams during the corresponding periods.

3.2   Dirichlet process mixture
The processed data are the coordinates of each observation in the spline basis representation of
the log-intensity. To simplify the notation, we write bi for the estimated coefficients obtained
from the smoothing, and we denote by p = Ks × Kt their dimension. The vectorized coefficients
are assumed to be exchangeable realizations of multivariate random variables such that, for each
of them, the following assumption holds

                             bi | µi , Σi ∼ Np (µi , Σi ), i = 1, . . . , n ,

where (µi )ni=1 and (Σi )ni=1 are sequences of random vectors and matrices, respectively. The
latent parameters are assumed to be independently drawn from a random probability measure
(Kingman, 1967)
                                  (µ1 , Σ1 ), . . . , (µn , Σn ) | F ∼ F,

to which a Dirichlet process prior (Ferguson, 1973) is assigned

                                           F ∼ DP(α, G).

Since F is almost surely discrete, it induces a clustering of the coefficients, which we interpret as
different styles of playing. Because the log-intensity surface over the grid is a linear transforma-
tion of the coefficients, distinct coefficient vectors necessarily yield distinct heatmaps. Moreover,
the unconstrained covariance structure allows the Gaussian kernel to retain its clustering prop-
erties in the functional space as well. The concentration parameter, α > 0, is assumed to be a
realization from a Gamma(α0 , β0 ) random variable, with shape α0 and rate β0 , while the base-
line distribution, G, is a normal-inverse-Wishart distribution, which factorizes into a normal




                                                    7
distribution for µ conditional on Σ and an inverse-Wishart distribution for Σ

                                                     Σ
                                                          
                   G(dµ, dΣ) = Np           dµ; µ0 ,           × Inv-Wishart(dΣ; ν0 , Ψ0 ).
                                                     λ0

The hyperparameters were chosen to guarantee an a priori diffuse behavior and, for the inverse-
Wishart, uniform marginal priors on the correlations. In particular

                   α0 = β0 = λ0 = 0.01,             µ0 = 0p ,           ν0 = p + 1,       Ψ0 = Ip .      (1)

    Related Bayesian nonparametric approaches for functional data include the work of Scarpa
and Dunson (2014), which adopts a Gaussian process baseline distribution. We instead opt for
a spline basis representation to simplify computation and improve scalability. Our approach is
similar in spirit to that of Rigon (2023); however, the variational approximation we propose can
be recursively updated as new data become available.

3.3     Variational approximation
Due to the intractability of its normalizing constant, no closed-form solution is available for
the posterior distribution. Furthermore, the high dimensionality of the problem and the label-
switching issue that characterizes mixture models make sampling-based inference computation-
ally demanding (Celeux et al., 2000; Marin et al., 2005). Moreover, since we are considering data
that arrive as a stream, Markov chain Monte Carlo methods would require a new run each time
new data become available. Therefore, a mean field variational Bayes approximation (MFVB,
Ormerod and Wand, 2010) of the posterior distribution is considered, following the approach of
Blei and Jordan (2006) for Dirichlet process mixtures.
    We use π and q to denote both distributions and density functions associated with a common
sample space of both observed and unobserved quantities. We write the model in its stick-
breaking representation (Sethuraman, 1994) as an infinite mixture
                                                                        ∞
                   π(bi | µ∗1 , Σ∗1 , π1 , µ∗2 , Σ∗2 , π2 , . . . ) =         πk Np (bi ; µ∗k , Σ∗k ),
                                                                        X

                                                                        k=1

where
                                  πk = Vk           (1 − Vh )        , k = 1, 2, . . .
                                               Y

                                              h<k


                                                               iid
                             (µ∗1 , Σ∗1 ), (µ∗2 , Σ∗2 ), . . . ∼ G(µ0 , λ0 , ν0 , Ψ0 )
                                                               iid
                                               V1 , V2 , . . . ∼ Beta(1, α).

Here, Vk+1 represents the fraction of the remaining probability mass that is assigned to the
(k + 1)-th mixture component after having distributed it to the previous k components. The
construction of the mixing weights {πk }k≥1 is better understood by noting that, since they are
constrained to sum to one, they can be thought of as portions of a unit length stick. First,
the stick is broken at V1 and the corresponding probability mass is assigned to π1 . Then, the
remaining part of it is broken once more, this time at V2 of its current length, which is 1 − V1 ,


                                                           8
assigning V2 (1 − V1 ) probability mass to π2 . The procedure goes on forever, but the weights’
distribution stochastically decreases as k increases, concentrating closer and closer to zero a
priori.
    As is common in practice, we truncate the stick-breaking representation at a large number
T of mixture components, so that the resulting approximation error is negligible (Ishwaran and
James, 2002). Having cast the model into a finite mixture, we let Z1 , . . . , Zn be a collection of
random variables such that Zi = k if and only if (µi , Σi ) = (µ∗k , Σ∗k ). This allows us to simplify
the model specification as follows:

                          bi |zi , µ∗zi , Σ∗zi ∼ Np (µ∗zi , Σ∗zi ),          i = 1, . . . , n.

   The posterior density, which we denote by

                                                              π(Z, V, µ∗ , Σ∗ , α, b)
                          π(Z, V, µ∗ , Σ∗ , α | b) =                                  ,
                                                                      π(b)

is then approximated using an almost fully factorized MFVB algorithm. In particular, denoting
by θ = (Z, V, µ∗ , Σ∗ , α) the vector of unknowns, π(θ | b) is approximated within the family of
variational densities that admit the following factorization

                                                        n              T
                      q(Z, V, µ∗ , Σ∗ , α) = q(α)             q(Zi )         q(Vk ) q(µ∗k , Σ∗k ),
                                                        Y              Y

                                                        i=1            k=1

where the dependence between µ∗k and Σ∗k is retained. Since the approximation truncates the
number of mixture components to T < ∞, to guarantee that the stick-breaking representation
holds, it is necessary to set
                                    q(VT ) = δ1 (VT ),

that is to say that all the remaining probability mass after the (T − 1)-th break of the unit stick
goes into the T -th group. Each variational density in the factorization is chosen to maximize
the evidence lower bound (ELBO), defined as

                                               π(θ, b)
                                Z
                     ELBO =         q(θ) log           dθ = Eq [log π(θ, b)] + H(q),                 (2)
                                                q(θ)

where Eq [·] denotes expectation with respect to the joint variational distribution q and H(q) is
the entropy associated with it. As is well known in the literature (Ormerod and Wand, 2010),
maximizing the ELBO is equivalent to minimizing the Kullback-Leibler divergence of the vari-
ational approximation from the posterior distribution π(θ | b). We defer to the Supplementary
Material the derivation of an iterative algorithm that converges to a local maximum of (2).

3.4   Streaming update of the posterior
In modern football, new matches are played every week. For this reason, as in many other
settings where data arrive sequentially, it is inconvenient to use a static model that must be
rebuilt every time new data arrive; for practical purposes, one would like a tool that allows
a simple update whenever information on new matches becomes available. One option to ad-


                                                         9
dress this issue is to leverage the recursive updating property that characterizes the Bayesian
framework, where it is always possible to incorporate previous results through the prior while
obtaining a coherent final result. In particular, let D1 , . . . , Dt be exchangeable batches of data
(e.g., football matches played on different days or weeks), conditionally independent given the
model parameters θ. The posterior density of θ can be updated recursively as

                                                     π(Dt | θ) π(θ | D1 , . . . , Dt−1 )
                         π(θ | D1 , . . . , Dt ) =                                       .
                                                        π(Dt | D1 , . . . , Dt−1 )

Here the MFVB approach is used to approximate the posterior at each time step, in a similar
manner to what is done in Broderick et al. (2013). At time t, when the t-th batch arrives, the
posterior density of θ is approximated using as prior the variational approximation obtained at
the previous step

         π(θ | D1 , . . . , Dt ) ∝ π(Dt | θ) π(θ | D1 , . . . , Dt−1 ) ≈ π(Dt | θ) qt−1 (θ) ≈ qt (θ).

Unlike the exact update, errors introduced at each step can accumulate over time. For our
model, this procedure corresponds to using the variational distributions of Vk and (µ∗k , Σ∗k ), for
each k = 1, . . . , T , obtained from the previous batch as priors for the new one. Components
that are not occupied maintain variational distributions close to the original prior, allowing the
creation of new clusters.
     Since the Dirichlet process concentration parameter α controls the rate at which the number
of clusters grows with the sample size (Antoniak, 1974), we have chosen to learn it from the
data as well through a hyperprior assignment. However, this was employed only for the first
batch of data, given that in the following data the prior belief about the process concentration
is already captured by the first batch approximated posterior. For this reason, a large D1 was
chosen in order to get a good estimate of data heterogeneity.
     It is important to notice that the dimension of θ increases with t. In particular, let
θt = (η, ξt ) denote the vector of parameters at time t. The η component represents the cluster
parameters, its dimension is therefore constant through time, although many of its elements
activate only when the corresponding mixture components are associated with a sufficient num-
ber of matches. The second component, ξt , instead, changes with t and represents the set of
unit-specific unknowns, in this case the auxiliary variables Zt . While the updating of the η part,
although approximated, is taken into account by the iterative approach, the updating of ξl for
l < t is not. Similar to Kalman filtering (Kalman, 1960), at each iteration an approximation
of π(ξt |D1 , . . . , Dt ) is obtained but when new data arrive the model provides no information
about π(ξt |D1 , . . . , Dt+h ) for any h > 0. Nonetheless, as a post-processing step that requires
little additional time, one could always derive the variational approximation for any given ξt at
time t + h by simply using the corresponding variational densities of η obtained at time t + h.
We defer such technical details to the Supplementary Material.
     From an applied perspective, this recursive procedure can help assess whether there have been
changes in playing style in more recent times. Once the first batches of data have been collected
and clustering has been performed on a substantial number of observations, the emergence of
new clusters is expected to be rare, since under the Dirichlet process the probability of identifying



                                                         10
a new cluster decreases when the number of observations grows. New clusters may still arise
from matches with particularly anomalous heatmaps, which typically form very small groups,
or from novel playing styles. At the team level, a team may adopt a specific playing style in
a given season, only to undergo a change in style due, for example, to a change of coach that
drastically modifies its approach to matches.


4    Simulation study
To illustrate the behavior of our proposed method, we consider a simulated example. We gen-
erate 1000 observations from a bivariate mixture of five Gaussian distributions, with different
weights, means, and covariance matrices. We create five batches of size 200, each containing
observations from at most two of the original groups, and fit the model of Section 3.2 using our
sequential MFVB algorithm, truncating the number of possible mixture components at T = 30.
In this way, we evaluate the ability of the method both to allocate new observations to existing
clusters and to identify new clusters. Furthermore, to evaluate the accuracy of the approxi-
mation, we consider two comparisons. First, we use the single-batch MFVB algorithm, which
considers the entire dataset at once. Then, we use MCMC to fit the same model, thereby avoid-
ing the approximation errors arising from both the truncation and the variational approximation.
We defer additional details about the simulation study to the Supplementary Material.
    Figure 4 depicts the model fits obtained by the three methods. The histograms of the
marginal distributions are overlaid with green lines representing draws of the nonparametric
density function from either the posterior or its variational approximations. The red lines
instead represent the expected density. While the point estimates of the three methods seem
to agree, the uncertainty quantified by MCMC is clearly greater than that of both variational
approximations, as the variation in the nonparametric marginal densities is larger. This is a
well-known limitation of variational approximations (Giordano et al., 2015), for which there is
always a trade-off between scalability and accuracy.
    Figure 4 also shows the data scatter plot overlaid with expected bivariate density contours,
with each point drawn in a different color according to its point estimate of cluster membership.
The variational methods assign each observation to the cluster with the highest variational
allocation probability, while the MCMC method, to avoid the difficulties arising from the label-
switching phenomenon, constructs its point estimate by minimizing the variation of information
loss function (Meilă, 2007), which is invariant to label permutations.
    All methods correctly identify the five mixture components, with highly accurate allocation
of cluster memberships. The allocations vary only slightly across the three methods for some
observations lying at the intersection of the different regions of attraction of the five mixture
components.


5    Clustering of football performances
In this section we discuss the results obtained by running our algorithm on the dataset described
in Section 2. The data consisted of 6848 multivariate statistical units (two per match), a small
portion of which refers to historical matches played several decades ago. The observations


                                               11
     Sequential                                      Single−batch
       MFVB                                             MFVB




                               MCMC fit




Figure 4: Model fit on simulated data using either MCMC or variational inference. Colors indi-
cate the estimated clusters; red lines represent the expected marginal densities, green lines show
100 draws from the inferred distribution, and contour lines depict the reconstructed bivariate
density.


were partitioned into 10 batches and processed sequentially. The first batch contained 2000
observations, while the remaining ones were partitioned into nine batches of approximately
equal size. The order of the observations was randomized, to avoid temporal or team effects and
to regard the batches as exchangeable, as assumed in Section 3. The evolution of playing styles
over the years is investigated in a second phase, using the available information for each match.
    The model adequately reconstructs the data distribution, at least as far as the marginal and
bivariate distributions are concerned, as assessed by comparing fitted and empirical distributions
of the coefficients. This is not surprising given that density estimation is one of the main goals of
nonparametric models. In Figure 5 we show the different structures of the 18 clusters detected.
The size of each group is reported on the top left of its plot; such a quantity was also used,
in decreasing order, to relabel the clusters. As can be seen, the three largest ones identify the
majority of the heatmaps. In particular, Table 2 shows their exact proportion, highlighting
how more than 95% of the observations are assigned to these. The subsequent ones contain
few observations (between six and 48 performances), while the last ones are clusters with some
atypical matches, with only one or two observations.
    The analysis of the variational distributions across batches shows that they evolve coherently


                  Table 2: Percentage of observations in the five largest clusters.
                     Cluster 1      Cluster 2    Cluster 3   Cluster 4    Cluster 5
                        53.5              28.9     13.9             0.7      0.5



                                                    12
3662                 1978                950                  45                  33




 32                   31                  25                  22                  15




 13                   13                  11                   7                   6




  2                   2                   1




Figure 5: Mean bivariate functions regulating the number of passes in each cluster, in decreasing
order of size (reported on the top left of each plot).


when new data arrive, yielding consistently distinct expected passing patterns on the field. New
observations are either allocated to the most likely existing cluster, without substantially altering
its characteristics, or to a new cluster, creating new active components of the model, which evolve
coherently as well with the arrival of new data. This feature allows clusters to identify specific
football behaviors, whose interpretation is preserved as new data are processed.

5.1    Interpretation of the clusters
Looking at Figure 5, one can see which main characteristics are captured by the different mixture
components. In the following, we describe these clusters qualitatively, naming them according
to pass volume and the areas of the pitch where passes concentrate. In particular, the largest
cluster presents the lowest pass volume, with a shaded “C”-shaped heatmap, concentrated on
the defensive side of the field. This playing style identifies defensive performances, in which
teams prefer to play in their own half, with low ball possession. Such a tactical plan is likely
associated with a high number of long balls and counter-attacks. This playing style can be
expected in performances by weaker teams or, more generally, in matches played against a
stronger opponent, which makes it difficult to take control of the game.
    The second cluster presents an intermediate number of passes, and the “C”-shape moves
towards the offensive half of the field, indicating a more balanced approach to the match. Such
an approach is typical of mid-table teams, which often employ a stabler tactical plan. However,
strong or weak teams may also present a similar heatmap, mainly when they play against
opponents of the same level. Clusters 3 to 7 and cluster 9 show an accentuation of this shift to
an even more offensive playing style, characterized by a larger number of passes that occur more
in the opponent’s half. Such playing styles are typical of dominant performances, where there
is a large gap between the two teams’ levels. Among them, cluster 7 shows a dense network of
passes in the midfield recalling tiki-taka, while other clusters represent specific playing styles,


                                                 13
Table 3: Percentage of observations in the first three clusters, for all teams and for selected
teams.
                  Team                    Cluster 1 Cluster 2 Cluster 3
                    All teams                    53.5        28.9         13.9
                    Paris Saint-Germain           1.1        29.5         51.6
                    Barcelona                     6.0        32.1         44.3
                    Tottenham Hotspur            34.1        46.3         17.1
                    OGC Nice                     28.6        50.0         19.0
                    Sampdoria                    34.2        50.0         15.8
                    Bristol City WFC             87.5        12.5          0.0
                    Getafe                       88.5        8.2           3.3
                    Opponents of Arsenal         73.7        14.5          7.9


such as cluster 13, which avoids the central part of the pitch and concentrates play on the wings.
The last clusters, with fewer than 12 observations each, present atypical expected playing styles,
with very few passes occurring either in the team’s own penalty area or on the wings, without
passing through the center of the field. The last cluster presents an even more peculiar behavior,
with very few passes, occurring mainly on the right-hand side of the field.
    To assess whether the playing styles captured by the clusters are meaningful, we looked at
the distribution of cluster memberships for each team. In particular, in Table 3 we report, for
some teams, the proportions of observations allocated to the three largest clusters. The marginal
distribution over all teams, reported in the first row, is never close to the team-specific ones. This
result is coherent with the different levels and playing styles of the clubs. Paris Saint-Germain
and Barcelona, for example, have won most of their domestic matches in recent years, tending
to take control of possession. The model recognizes this feature, since only a small portion of
their observations is allocated to the first cluster, the defensive one, while around half of their
matches are associated with the third cluster, which represents a more offensive playing style.
Several matches of these two teams are allocated to the following clusters, representing the most
dominant and aggressive approaches to the match, even though they contain less than 4% of
all observations. This deviation from the overall proportions supports the initial intuition that
teams exhibit heterogeneous behavior, reflecting differences in their competitive levels.
    To verify this characteristic also for teams that are not usually at the top of the standings,
we consider mid-table teams from different leagues, such as Tottenham Hotspur, OGC Nice and
Sampdoria. These clubs are usually in the middle of their tables, and their playing styles may
vary depending on the opponent. The proportions from Table 3 confirm these considerations:
half of the observations of these teams are allocated to the second cluster, which we interpreted
as an intermediate approach to the game, but a large part of their performances is allocated
both to defensive clusters (around 30% in the first cluster), which is likely to occur when playing
against top clubs, and to offensive ones (around 15% in the third cluster), presumably when
playing against clubs in the relegation zone. Furthermore, clubs such as Getafe and Bristol City
WFC often fight to avoid relegation, and their proportions in Table 3 confirm a propensity for
defensive approaches, since over 85% of their observations are allocated to the first cluster, while
very few performances are identified as offensive.
    These considerations highlight the potential role of the opponent in the distribution of per-

                                                 14
Table 4: Barcelona’s cluster membership proportions for the intermediate cluster (Cl. 2), the
main offensive cluster (Cl. 3) and the other offensive clusters, 4 to 7 and 9 (Off.), by season.
Each season is indicated by its initial year.
              2009 2010 2011 2012 2013 2014 2015 2016 2017 2018 2019 2020
       Cl. 2 0.40 0.48 0.49 0.34 0.29 0.49 0.21 0.15 0.31 0.26 0.09 0.06
       Cl. 3 0.37 0.36 0.38 0.50 0.35 0.41 0.58 0.47 0.53 0.50 0.55 0.69
        Off. 0.14 0.09 0.14 0.16 0.29 0.10 0.16 0.21 0.11 0.12 0.30 0.17


formances. This is confirmed, for example, by the last row of Table 3, which concerns matches
played against Arsenal, a top club against which we would expect a defensive style to be com-
mon, since Arsenal tends to be dominant in most games it plays. Our model captures this
feature, since almost 74% of these observations are assigned to the defensive cluster, whereas
the proportions assigned to the second and third clusters are lower than the marginal ones. The
same feature was also observed when considering the opponents of other teams, both top-level
clubs and teams fighting against relegation.
    Another aspect of interest concerns the observations that our model associates with relatively
small clusters. For example, our algorithm identifies only one singleton (cluster 18), which
contains one of the few matches recorded from Major League Soccer (MLS), the top men’s
professional league in the United States and Canada, whose playing style may differ from the
European one. In this specific case, the heatmap is atypical, with a band-shaped distribution
concentrated on the right wing. This anomalous behavior explains why the algorithm creates
a new cluster to separate this specific performance from the other playing styles. Furthermore,
this match was not included in the first batch of data, which shows the ability of the algorithm
to create new clusters dynamically, recognizing when a new observation diverges from those
already classified.
    Clusters of intermediate size also yield interesting information. For instance, clusters 14
and 15 contain several matches from the FA Women’s Super League, suggesting a particular
playing style in women’s matches. As another example, cluster 7, which is associated with the
possession-based style described above, similar to tiki-taka, contains 31 observations, many of
which come from Barcelona or from national teams. Finally, cluster 10, with 15 observations,
characterizes a particular playing style concentrated on the wings and includes matches from
lower divisions.

5.2   Post-processing analysis
Another interesting aspect that our algorithm allows us to extract from the data, as a post-
processing step, concerns the evolution of teams’ playing styles over time. Some clubs may
have been at the top of their leagues in some years, losing their status in more recent seasons.
However, the dataset considered presents a sparse temporal structure for many teams. The
only team observed consistently over many seasons is Barcelona, with a total of 526 matches
played from 2004 onwards. For this reason, in Table 4, we report, for each season between
2009 and 2020, the proportion of Barcelona’s matches assigned to the intermediate cluster 2, to
the offensive cluster 3, or to the other offensive clusters. Our algorithm assigns an increasing


                                               15
proportion of Barcelona’s matches to the third cluster over time, to the detriment of the second
one. In particular, between 2009 and 2014, when Barcelona’s playing style was mainly based
on ball possession in the midfield, the offensive cluster 3 has a proportion similar to that of the
intermediate cluster 2, whereas from 2015 onwards the allocation to cluster 3 is clearly larger.
This reflects a change in Barcelona’s playing style towards a more direct approach in recent
years, with more passes on the wings and in the opponent’s half, and with the proportion of
matches assigned to cluster 3 reaching its peak at 69% in the 2020/2021 season.
    The cluster-induced representation of playing styles was paired with information about the
teams’ nationality to assess whether there are differences in their way of approaching the game.
To do so, we consider three classes of playing style: defensive, given by cluster 1, intermediate,
given by cluster 2, and offensive, given by clusters 3 to 7. The remaining clusters, which are small
and characterized by atypical behaviors, are excluded from this analysis. For teams from the
most frequent nations in the dataset, namely Italy, Spain, Germany, France, England and the
United States, we compute the proportions of observations in these three classes, normalized so
that they sum to one. The result is, for each team, a vector of coordinates in the two-dimensional
simplex
                          ∆2 = {(x1 , x2 , x3 ) ∈ [0, 1]3 : x1 + x2 + x3 = 1},

whose coordinates represent the team’s propensity to adopt the corresponding playing style. In
Figure 6, such vectors are depicted for each nation in a two-dimensional representation of the
simplex, namely a triangle (ternary plot) in which each axis corresponds to one of the three
playing-style classes and each point indicates a club. To facilitate the graphical interpretation
of the main differences, we have also added contours corresponding to the 95% level, based
on the Mahalanobis distance computed in the isometric log-ratio transformed coordinate space
(Hartmann et al., 2023). France and England show a similar pattern. Spain is also quite similar,
with a stronger concentration of clubs with a low proportion of offensive matches. Germany and
Italy appear different from these nations, since the former presents less variability in the offensive
class, while the latter shows a strong heterogeneity in the intermediate class. For the United
States we have a smaller number of observations, which leads to a sparser distribution, with
some teams showing a propensity to approach the match with an offensive style.


6    Discussion
With the present work, we have modeled the playing style of matches played by different teams
in various seasons through an infinite mixture model, inducing a soft clustering of the data,
automatically selecting the number of clusters and allowing it to grow as new data arrive.
Inference was carried out via a sequential variational approximation of the posterior distribution,
which avoids refitting the model as new data arrive and updates the features of the previous
mixture components, each representing a playing style. The resulting algorithm is fast, allowing
new matchdays to be classified as either consistent with previous playing styles or anomalous.
The same procedure can also be applied to other spatial count data that are observed over a
fixed domain and arrive sequentially.
    Our analysis confirmed what was hypothesized in the first sections, namely that football



                                                 16
                              England                                                       France                                                   Germany


                                   100                                                          100                                                        100
                         20




                                                                                       20




                                                                                                                                                    20
                                         80                                                           80                                                         80




                                               Int




                                                                                                            Int




                                                                                                                                                                       Int
                    40




                                                                                  40




                                                                                                                                               40
              ive




                                                                            ive




                                                                                                                                         ive
                                                   erm




                                                                                                                erm




                                                                                                                                                                           erm
                                              60                                                           60                                                         60
            ns




                                                                          ns




                                                                                                                                       ns
                                                      ed




                                                                                                                   ed




                                                                                                                                                                              ed
          fe




                                                                        fe




                                                                                                                                     fe
       De




                                                                     De




                                                                                                                                  De
                                                         iat




                                                                                                                      iat




                                                                                                                                                                                 iat
            60




                                                                          60




                                                                                                                                       60
                                                          e




                                                                                                                       e




                                                                                                                                                                                  e
                                                     40                                                           40                                                         40
       80




                                                                     80




                                                                                                                                  80
                                                           20                                                           20                                                         20
  10




                                                                10




                                                                                                                             10
   0




                                                                0




                                                                                                                             0
             20


                         40


                                  60


                                              80


                                                           0




                                                                           20


                                                                                       40


                                                                                               60


                                                                                                           80


                                                                                                                        0




                                                                                                                                        20


                                                                                                                                                    40


                                                                                                                                                           60


                                                                                                                                                                      80


                                                                                                                                                                                   0
                                                          10




                                                                                                                       10




                                                                                                                                                                                  10
                          Offensive                                                     Offensive                                                    Offensive

                               Italy                                                        Spain                                                        USA


                                   100                                                          100                                                        100
                         20




                                                                                       20




                                                                                                                                                    20
                                         80                                                           80                                                         80
                                               Int




                                                                                                            Int




                                                                                                                                                                       Int
                    40




                                                                                  40




                                                                                                                                               40
               e




                                                                             e




                                                                                                                                          e
                                                   erm




                                                                                                                erm




                                                                                                                                                                           erm
            siv




                                                                          siv




                                                                                                                                       siv
                                              60                                                           60                                                         60
        fen




                                                                      fen




                                                                                                                                   fen
                                                     ed




                                                                                                                  ed




                                                                                                                                                                             ed
       De




                                                                     De




                                                                                                                                  De
                                                       iat




                                                                                                                    iat




                                                                                                                                                                               iat
            60




                                                                          60




                                                                                                                                       60
                                                          e




                                                                                                                       e




                                                                                                                                                                                  e
                                                     40                                                           40                                                         40
       80




                                                                     80




                                                                                                                                  80
                                                           20                                                           20                                                         20
  10




                                                                10




                                                                                                                             10
   0




                                                                0




                                                                                                                             0
             20


                         40


                                  60


                                              80


                                                            0




                                                                           20


                                                                                       40


                                                                                               60


                                                                                                           80


                                                                                                                         0




                                                                                                                                        20


                                                                                                                                                    40


                                                                                                                                                           60


                                                                                                                                                                      80


                                                                                                                                                                                    0
                                                          10




                                                                                                                       10




                                                                                                                                                                                  10
                          Offensive                                                     Offensive                                                    Offensive




Figure 6: Distribution of clubs across the three playing-style classes (defensive, intermediate,
offensive), by nation.


matches can be grouped into a small number of clusters that collect almost all the observations.
Such clusters represent different playing styles that can be summarized as defensive, intermedi-
ate, and offensive. The data show a strong connection between these clusters and the level of
the teams and of their opponents, as well as their characteristics. Furthermore, the analysis of
less frequent clusters revealed other recurring patterns that are coherent with the behavior of
specific teams, or that suggest some similarity between them. For example, women’s matches
tend to be allocated to specific clusters and this could be related to a difference in playing style
between men’s and women’s matches.
    A feature not considered in this work was the dependence between the playing styles of two
teams facing each other. A possible approach to account for it is to jointly model the coefficients
of both teams in each match with a Gaussian kernel with unstructured covariance. We leave
to future work ways to account for this dependence; another approach would be to impose a
specific covariance structure that keeps the parameter space manageable, allowing for the direct
modeling of the dependence without losing the scalability of the updating procedure.
    Another aspect not considered here is the inclusion of other descriptive features in the mod-
eling phase, such as the ranking of the teams or the final results of the match, which are expected
to influence the course of the game. This could be useful, for example, to discover differences
between matches of teams of the same level, distinguishing balanced matches, with a similar
number of passes for both clubs, from unbalanced ones. Moreover, the dataset is heterogeneous
and is not a random sample of the matches, and this has consequences for the relative frequencies


                                                                                             17
of the clusters. It includes different leagues, seasons, genders and competitive levels. However,
this information is considered only in the post-processing step and these analyses do not allow
us to disentangle the effects of these factors on the playing style.
    From a methodological point of view, updating the variational approximation one batch
at a time is not equivalent to a single fit of the model on all the data. In this way, errors
may accumulate over time. Moreover, the order of the matches was randomized to preserve
exchangeability. It would be interesting to relax this assumption. A final potential extension
concerns the smoothing phase, which we treated as a pre-processing step and did not include
in the model. In particular, the degree of smoothing is selected separately for each observation,
so that the coefficients of different matches are estimated with different penalties, which may
partly affect the clustering. A fully generative model would propagate the uncertainty of the
smoothing step to the clustering and would allow cluster-specific smoothing that could reveal
further interesting features.


Acknowledgements
The authors acknowledge the opportunity to present and discuss a preliminary version of this
work during the PhD course Statistical Models at the University of Padova.


References
K. Amezouwui, B. Gelein, M. Marbac, and A. Sorel. Model-based clustering of football
  event sequences: a marked spatio-temporal point process mixture approach. arXiv preprint
  arXiv:2511.14297, 2025.

C. E. Antoniak. Mixtures of Dirichlet processes with applications to Bayesian nonparametric
  problems. The Annals of Statistics, 2:1152–1174, 1974.

A. Bialkowski, P. Lucey, P. Carr, Y. Yue, S. Sridharan, and I. Matthews. Large-scale analy-
  sis of soccer matches using spatiotemporal tracking data. In Proceedings of the 2014 IEEE
  International Conference on Data Mining, pages 725–730, 2014.

D. M. Blei and M. I. Jordan. Variational inference for Dirichlet process mixtures. Bayesian
  Analysis, 1:121–143, 2006.

T. Broderick, N. Boyd, A. Wibisono, A. C. Wilson, and M. I. Jordan. Streaming variational
  Bayes. In Advances in Neural Information Processing Systems, volume 26, 2013.

G. Celeux, M. Hurn, and C. P. Robert. Computational and inferential difficulties with mixture
  posterior distributions. Journal of the American Statistical Association, 95:957–970, 2000.

N. K. Chandra, A. Canale, and D. B. Dunson. Escaping the curse of dimensionality in Bayesian
  model-based clustering. Journal of Machine Learning Research, 24:1–42, 2023.

P. Craven and G. Wahba. Smoothing noisy data with spline functions: estimating the correct
  degree of smoothing by the method of generalized cross-validation. Numerische Mathematik,
  31:377–403, 1978.

                                               18
D. B. Dahl and S. Newcomb. Sequentially allocated merge-split samplers for conjugate Bayesian
  nonparametric models. Journal of Statistical Computation and Simulation, 92:1487–1511,
  2022.

D. B. Dahl, D. J. Johnson, and P. Müller. Search algorithms and loss functions for Bayesian
  clustering. Journal of Computational and Graphical Statistics, 31:1189–1201, 2022.

T. Decroos, M. Van Roy, and J. Davis. SoccerMix: representing soccer actions with mixture
  models. In Machine Learning and Knowledge Discovery in Databases: European Conference,
  ECML PKDD 2020, pages 459–474, Cham, 2020. Springer.

P. J. Diggle. Statistical Analysis of Spatial and Spatio-Temporal Point Patterns, volume 128 of
  Monographs on Statistics and Applied Probability. CRC Press, Boca Raton, 3rd edition, 2013.

J. Diquigiovanni and B. Scarpa. Analysis of association football playing styles: an innovative
   method to cluster networks. Statistical Modelling, 19:28–54, 2019.

M. D. Escobar and M. West. Bayesian density estimation and inference using mixtures. Journal
 of the American Statistical Association, 90:577–588, 1995.

T. S. Ferguson. A Bayesian analysis of some nonparametric problems. The Annals of Statistics,
  1:209–230, 1973.

R. J. Giordano, T. Broderick, and M. I. Jordan. Linear response methods for accurate covariance
  estimates from mean field variational Bayes. In Advances in Neural Information Processing
  Systems, volume 28, 2015.

M. Gupta and S. Srivastava. Parametric Bayesian estimation of differential entropy and relative
 entropy. Entropy, 12:818–843, 2010.

L. Gyarmati, H. Kwak, and P. Rodriguez. Searching for a unique style in soccer. arXiv preprint
  arXiv:1409.0308, 2014.

K. Hartmann, J. Krois, and A. Rudolph. Statistics and geodata analysis using R (SOGA-R).
  Department of Earth Sciences, Freie Universität Berlin, 2023.

N. L. Hjort, C. Holmes, P. Müller, and S. G. Walker, editors. Bayesian Nonparametrics. Cam-
  bridge University Press, Cambridge, 2010.

H. Ishwaran and L. F. James. Approximate Dirichlet process computing in finite normal mix-
  tures: smoothing and prior information. Journal of Computational and Graphical Statistics,
  11:508–532, 2002.

R. E. Kalman. A new approach to linear filtering and prediction problems. Journal of Basic
  Engineering, 82:35–45, 1960.

J. F. C. Kingman. Completely random measures. Pacific Journal of Mathematics, 21:59–78,
   1967.

D. Lin. Online learning of nonparametric mixture models via sequential variational approxima-
  tion. In Advances in Neural Information Processing Systems, volume 26, 2013.

                                              19
J. López Peña and H. Touchette. A network theory analysis of football strategies. In C. Clanet,
   editor, Sports Physics: Proceedings of the 2012 Euromech Physics of Sports Conference, pages
   517–528, Palaiseau, 2013. Éditions de l’École Polytechnique.

J.-M. Marin, K. Mengersen, and C. P. Robert. Bayesian modelling and inference on mixtures
   of distributions. In D. K. Dey and C. R. Rao, editors, Handbook of Statistics, Volume 25:
   Bayesian Thinking: Modeling and Computation, pages 459–507. Elsevier, Amsterdam, 2005.

M. Meilă. Comparing clusterings—an information based distance. Journal of Multivariate
 Analysis, 98:873–895, 2007.

A. Miller, L. Bornn, R. Adams, and K. Goldsberry. Factorized point process intensities: a
  spatial analysis of professional basketball. In Proceedings of the 31st International Conference
  on Machine Learning, pages 235–243, 2014.

B. Nipoti and L. Schiavon. Expected goals under a Bayesian viewpoint: uncertainty quantifica-
  tion and online learning. Journal of Quantitative Analysis in Sports, 21:37–50, 2025.

J. T. Ormerod and M. P. Wand. Explaining variational approximations. The American Statis-
   tician, 64:140–153, 2010.

J. O. Ramsay and B. W. Silverman. Functional Data Analysis. Springer, New York, 1997.

A. Rathke. An examination of expected goals and shot efficiency in soccer. Journal of Human
  Sport and Exercise, 12:514–529, 2017.

T. Rigon. An enriched mixture model for functional clustering. Applied Stochastic Models in
  Business and Industry, 39:232–250, 2023.

E. Santos-Fernandez, P. Wu, and K. L. Mengersen. Bayesian statistics meets sports: a compre-
  hensive review. Journal of Quantitative Analysis in Sports, 15:289–312, 2019.

B. Scarpa and D. B. Dunson. Enriched stick-breaking processes for functional data. Journal of
  the American Statistical Association, 109:647–660, 2014.

L. Schiavon and A. Canale. Bayesian regularized regression of football tracking data through
  structured factor models. In C. Perna, N. Salvati, and F. Schirripa Spagnolo, editors, Book
  of Short Papers SIS 2021, pages 514–520. Pearson, 2021.

J. Sethuraman. A constructive definition of Dirichlet priors. Statistica Sinica, 4:639–650, 1994.

StatsBomb. StatsBomb open data. https://github.com/statsbomb/open-data, 2025.

G. A. Whitaker, R. Silva, D. Edwards, and I. Kosmidis. A Bayesian approach for determin-
  ing player abilities in football. Journal of the Royal Statistical Society: Series C (Applied
  Statistics), 70:174–201, 2021.

D. Yam. StatsBombR: Cleans and pulls StatsBomb data from the API. https://github.com/
  statsbomb/StatsBombR. R package, 2020.



                                               20
                                  Supplementary Material

S1     Inferential procedure
Model density
The posterior density of the model defined in the main paper reads

                                 β0α0 α0 −1 −β0 α
   π(Z, V, µ∗ , Σ∗ , α | b) ∝          α   e
                                Γ(α0 )
                                                                n I(Zi =k)
                                                                P
                                ∞ 
                                Y            1                    i=1


                                k=1
                                       (2π) |Σ∗k |1/2
                                           p/2

                                                       n
                                                    1X
                                                                                                  
                                      exp       −         I(Zi = k)(bi − µ∗k )⊤ Σ∗−1      ∗
                                                                                 k (bi − µk )
                                                    2 i=1
                                                     p/2                  λ0 ∗n                            o
                                      (2π)−p/2 λ0 |Σ∗k |−1/2 exp −           (µk − µ0 )⊤ Σ∗−1  (µ∗
                                                                                                    − µ 0 )
                                                                           2               k     k

                                          |Ψ0 |ν0 /2                           n 1                 o
                                                            ∗ −(ν0 +p+1)/2                   ∗−1
                                                         |Σ   |            exp   −   tr(Ψ 0 Σ    )
                                      2ν0 p/2 Γp (ν0 /2)    k
                                                                                   2         k
                                       Pn                               Pn
                                                  I(Zi =k)                        I(Zi >k)
                                      Vk    i=1
                                                             (1 − Vk )    i=1


                                      Γ(α + 1)
                                               (1 − Vk )α−1 .
                                        Γ(α)

Variational approximation
The variational problem searches for the probability distribution q that minimizes the Kullback-
Leibler divergence with respect to the true posterior

                                                                               q(θ)
                                                           Z                            
                          KL (q ∥ π(θ | b)) =                  q(θ) log                      dθ.
                                                                              π(θ | b)

This is equivalent to maximizing the evidence lower bound (ELBO), which is defined as q(θ)
                                                                                                         R

log{π(θ, b)/q(θ)} dθ. When an MFVB approach is employed, the choice of the functional form
of the q-s arises naturally because, when optimized with respect to qh (θh ), the ELBO can always
be rewritten as
                                      Z
            ELBO(θh ; θ−h , b) =           qh (θh ) Eθ−h [log π(θ, b)] dθh + H(qh (θh )) + const,

where const indicates all the additive terms that depend neither on θh nor on qh and H(qh )
denotes the entropy of qh . The term Eθ−h [log π(θ, b)] can be seen as the logarithm of another
joint density that depends only on θh and b:

                                                    exp{Eθ−h [log π(θ, b)]}
                           π̃(θh , b) = R                                        ,
                                                  exp{Eθ−h [log π(θ, b)]} dθh db

so the ELBO, as a function only of qh (θh ), can be rewritten as

                                                                         π̃(θh , b)
                                                     Z
                     ELBO(θh ; θ−h , b) =                qh (θh ) log               dθh + const.
                                                                          qh (θh )

                                                               21
Clearly, taking
                                  qh (θh ) = π̃(θh | b)
                                           π̃(θh , b)
                                          =
                                             π̃(b)
                                               exp{Eθ−h [log π(θ, b)]}
                                          =R
                                             exp{Eθ−h [log π(θ, b)]} dθh
makes the localized ELBO reach its maximum

                                                                    π̃(θ  , b)
                                                                            
                                                                               π̃(b)
                                                 Z
                                                                       h
                     ELBO(θh ; θ−h , b) =            π̃(θh | b) log            dθh
                                                                       π̃(θh , b)
                                                                           
                                                             Z
                                               = log π̃(b)       π̃(θh | b) dθh

                                               = log π̃(b),

which is the maximum, since for any qh the localized ELBO equals log π̃(b) − KL qh ∥ π̃(θh | b)
                                                                                                      

and the Kullback-Leibler divergence is non-negative. Therefore, it also maximizes the original
ELBO with respect to qh (θh ). This is true for all the h-indexed variational densities induced by
the factorization. The only problem is that the shape of qh depends on the expected values with
respect to the other variational densities. These quantities are still unknown, but an iterative
algorithm that updates each qh using the most recent values of the other variational distributions
can be employed. Convergence of the algorithm can be assessed by monitoring the convergence
of the global ELBO to a local maximum, which for the model presented in the main paper reads,
up to additive constants,

            ELBO = (α0 − 1)Eq(α) [log α] − β0 Eq(α) [α]+
                        T
                                  1h                h                          ii
                                    λ0 Eq(µ∗k ,Σ∗k ) (µ∗k − µ0 )⊤ Σ∗−1 ∗
                                                                   k (µk − µ0 ) +
                        X
                              −
                        k=1
                                  2
                                       n
                                    1h X
                               −         E       [I(Zi = k)]
                                    2 i=1 q(Zi )
                                                                                             i
                                     Eq(µ∗k ,Σ∗k ) (bi − µ∗k )⊤ Σ∗−1      ∗           ∗
                                                                 k (bi − µk ) + log |Σk | −
                                                

                               1                                     1
                                 (ν0 + p + 2) Eq(Σ∗k ) [log |Σ∗k |] − Eq(Σ∗k ) [tr(Ψ0 Σ∗−1
                                                                                       k )]+
                               2                                     2
                         −1
                        TX
                              Eq(α) [log α] + Eq(α) [α − 1] Eq(Vk ) [log(1 − Vk )]+
                        k=1
                               n
                                     Eq(Zi ) [I(Zi = k)] Eq(Vk ) [log Vk ]
                               X

                               i=1

                                      + Eq(Zi ) [I(Zi > k)] Eq(Vk ) [log(1 − Vk )]+
                        n                      −1
                                              TX                   T
                              H(q(Zi )) +           H(q(Vk )) +         H(q(µ∗k , Σ∗k )) + H(q(α)).
                        X                                          X

                        i=1                   k=1                 k=1


Variational distribution derivation for the first batch of data
Here we present the derivation of each variational distribution. With an abuse of notation, q
will indicate both the variational distribution and density for a model’s parameter.


                                                       22
• For k = 1, . . . , T the variational density for the mean and covariance parameters of the
  k-th component of the mixture reads

                                (
                                          h ν +p+1             1
                                             0
          q(µ∗k , Σ∗k ) ∝ exp   E−µ∗k ,Σ∗k −       log |Σ∗k | − tr(Ψ0 Σ∗−1 )
                                               2               2       k
                                                                                                 )
                                                1            λ0 ∗          ⊤ ∗−1
                                                                                                i
                                            − log |Σk | − (µk − µ0 ) Σk (µk − µ0 )
                                                         ∗                            ∗
                                                2             2
                               (
                                          h Pn I(Z = k)
                                                        i
                          × exp E−µ∗k ,Σ∗k − i=1               log |Σ∗k |
                                                      2
                                                    n
                                                                                                )
                                                1X                                             i
                                            −          I(Zi = k)(bi − µ∗k )⊤ Σ∗−1  (bi − µ∗k )
                                                2 i=1                           k

                              ( P                                            )
                                     n
                                     i=1 P(Zi = k) + ν0 + p + 2
                                                                  
                        = exp −                                     log |Σk |
                                                                          ∗
                                                  2
                               (       "       n
                                  1           X
                          × exp − tr Ψ0 +          P(Zi = k)(bi − ỹk + ỹk − µ∗k )
                                  2           i=1

                                                       (bi − ỹk + ỹk − µ∗k )⊤
                                                                                         #          )
                                                        + λ0 (µ∗k − µ0 )(µ∗k − µ0 )⊤         Σ∗−1
                                                                                              k


             Pn
                   P(Zi =k)bi
  where ỹk = Pi=1
                n             . Using a decomposition similar to the scalar case and leveraging
                         P(Zi =k)
                   i=1
  the following property
                 n
                 X
                        P(Zi = k)(µ∗k − ỹk )(µ∗k − ỹk )⊤ + λ0 (µ∗k − µ0 )(µ∗k − µ0 )⊤ =
                  i=1
                                n
                                                             !  Pn
                                                                        P(Zi = k)ỹk + λ0 µ0
                                X                                                            
                                        P(Zi = k) + λ0            µ∗k −
                                                                   i=1
                                                                    Pn
                               i=1                                     i=1 P(Zi = k) + λ0
                                          Pn                               ⊤
                                                   P(Zi = k)ỹk + λ0 µ0
                                  
                                      ∗        i=1
                                    µk − Pn
                                                  i=1 P(Zi = k) + λ0
                                 Pn
                                        P(Z  i  =  k)λ0
                              + Pn i=1                    (ỹk − µ0 )(ỹk − µ0 )⊤ ,
                                   i=1 P(Z i =   k) + λ 0


  a final form is obtained as
                                                                                       n
                                      i=1 P(Zi = k)bi + λ0 µ0
                                    Pn
           q(µ∗k , Σ∗k ) = G                                                    λ0 +         P(Zi = k),
                                                                                       X
                                                              ,
                                        i=1 P(Zi = k) + λ0
                                      Pn
                                    |           {z          }                          i=1
                                                                                |            {z         }
                                                       µ̃k
                                                                                             λ̃k

                                           n
                                    ν0 +         P(Zi = k),
                                           X

                                           i=1
                                    |            {z           }
                                                 ν̃k


                                                 i=1 P(Zi = k)λ0
                                               Pn                                          !
                                                                                         ⊤
                                    Ψ0 + Sk + Pn                  (ỹk − µ0 )(ỹk − µ0 )
                                               i=1 P(Zi = k) + λ0
                                    |                      {z                            }
                                                                          Ψ̃k



                                                             23
       where                                     n
                                       Sk =            P(Zi = k)(bi − ỹk )(bi − ỹk )⊤ .
                                                 X

                                                 i=1

   • For k = 1, . . . , T − 1, the optimal density for the probability sticks of the stick-breaking
     representation reads
                             (         " n                                     n
                                                                                                   !                   #)
                                        X                                      X
               q(Vk ) ∝ exp E−Vk             I(Zi = k) log Vk +          α+          I(Zi > k) − 1 log(1 − Vk )             .
                                       i=1                                     i=1


       Therefore, the corresponding variational distributions are
                                                                                                      
                                                                                       
                                               n
                                                X                         Xn            
                            q(Vk ) ∼ Beta  1 +   P(Zi = k) , Eq(α) [α] +     P(Zi > k)  .
                                                                                       
                                                                                       
                                           | i=1 {z      } |
                                                                          i=1
                                                                          {z          }
                                                            α̃k                         β̃k


   • For i = 1, . . . , n
                                             (          "
                                                              1
                       P(Zi = k) ∝ exp E−Zi −                    log |Σ∗k | + (bi − µ∗k )⊤ Σ∗−1 (bi − µ∗k )
                                                                                                            
                                                              2                             k
                                                                                         #)
                                                                       X
                                                            + log Vk +       log(1 − Vh )
                                                                        h<k

                                          1                h                                           i
                                                                     ∗               ∗ ⊤ ∗−1          ∗
                                          − 2 Eq(µ∗k ,Σ∗k ) log |Σk | + (bi − µk ) Σk (bi − µk ) 
                                                                                                        
                                     exp                          X
                                          + Eq(Vk ) [log Vk ] +
                                                                      Eq(Vh ) [log(1 − Vh )]            
                                                                                                         
                                                                  h<k
              q(Zi = k) = π̃ik =            1                  h                                             i .
                                            − Eq(µ∗′ ,Σ∗′ ) log |Σ∗k′ | + (bi − µ∗k′ )⊤ Σ∗−1  k
                                                                                                          ∗
                                                                                                 ′ (bi − µk′ ) 
                                 PT           2        k    k
                                                                                                               
                                   ′
                                  k =1
                                       exp                            X
                                            + Eq(Vk′ ) [log Vk′ ] +
                                                                          Eq(Vh ) [log(1 − Vh )]              
                                                                                                               
                                                                              h<k′


   • For the concentration parameter α, the optimal density is given by

                                                                                         −1
                                                                                        TX
                                   (         "                                  "                            ##)
                    q(α) ∝ exp E−α (α0 + T − 2) log α − α β0 −                                log(1 − Vk )         .
                                                                                        k=1

       Therefore, the corresponding variational distribution reads
                                                                                                       

                                                         TX−1
                                                                                    
                                                                                    
                        q(α) ∼ Gamma  α0 + T − 1 , β0 −      Eq(Vk ) [log(1 − Vk )]  .
                                                                                    
                                     |    {z   }                                    
                                          α̃0            k=1                        
                                                    |             {z               }
                                                                                       β̃0


                                                                    −1
    The parameters {(µ̃k , λ̃k , ν̃k , Ψ̃k )}Tk=1 , {(α̃k , β̃k )}Tk=1 , {π̃ik }i=1,...,n ,k=1,...,T , α̃0 and β̃0 are
called variational parameters. In order to derive their closed-form expressions, it is useful to
state some analytic results. Most of them can be found in Gupta and Srivastava (2010).




                                                                  24
   • If X ∼ Np (µ, Σ), then

                                       E[(X − a)⊤ (X − a)] = (µ − a)⊤ (µ − a) + tr(Σ)


   • If X ∼ Beta(a, b), then

                                                            E[log X] = ψ(a) − ψ(a + b)
                                                  E[log(1 − X)] = ψ(b) − ψ(a + b)


   • If X ∼ Gamma(a, b), then

                                                                    a
                                                              E[X] =
                                                                    b
                                                        E[log(X)] = ψ(a) − log(b)


   • If Σ ∼ Inv-Wishart(a, Ψ), then

                                            E[Σ−1 ] = aΨ−1
                                                                       p
                                                                    a−p+j
                                                                                              
                                       E[log |Σ|] = log |Ψ| −                                        − p log 2
                                                                       X
                                                                  ψ
                                                              j=1
                                                                      2


where ψ(x) is the digamma function. Another useful rule is the law of iterated expectation,
which helps in computing the expectations with respect to q(µ∗k , Σ∗k ) since
                                                                       h                         i
                                           Eµ,Σ [f (µ, Σ)] = EΣ Eµ|Σ [f (µ, Σ)|Σ] ;

for (µ, Σ) distributed according to G(µ0 , λ0 , ν0 , Ψ0 ), this yields

                                                                                    1
                  h                                 i                                                         
                                  ⊤   −1                                   −1
             E (x − µ) Σ                   (x − µ) = EΣ tr Σ                           Σ + (x − µ0 )(x − µ0 )⊤
                                                                                    λ0
                                                          p                 h    i
                                                        =    + (x − µ0 )⊤ E Σ−1 (x − µ0 )
                                                          λ0
                                                          p
                                                        =    + (x − µ0 )⊤ ν0 Ψ−1
                                                                              0 (x − µ0 ).
                                                          λ0

    As a consequence of these results, closed expressions for the variational parameters at each
iteration are available.
          Pn
               P(Zi =k)bi +λ0 µ0
   • µ̃k = P
           i=1
             n
                            P(Zi =k)+λ0
                                                 , k = 1, . . . , T
                      i=1


   • λ̃k = λ0 +             i=1 P(Zi = k)         , k = 1, . . . , T
                      Pn


   • ν̃k = ν0 +         i=1 P(Zi = k)            , k = 1, . . . , T
                      Pn

                     Pn
                           P(Zi =k)λ0
   • Ψ̃k = Ψ0 + Sk + Pni=1            (ỹk − µ0 )(ỹk − µ0 )⊤
                                            P(Zi =k)+λ0
                                                                                            , k = 1, . . . , T
                                      i=1

   • α̃k = 1 +         i=1 P(Zi = k)            , k = 1, . . . , T − 1
                      Pn


   • β̃k = α̃β̃ 0 +                   i=1 P(Zi = h)         , k = 1, . . . , T − 1
                      P           Pn
              0
                            h>k


                                                                      25
  •                                                            p
                                             1h                       ν̃k − p + j
                                                                                                                                 
                                                              X                                  p
                                           −    log | Ψ̃  | −     ψ                 − p log 2 +
                                         
                                                                                                                                   
                                                                                                                                    
                                                        k
                                             2                             2
                                                                                                                                   
                                                                                                λ̃
                                                                                                                                   
                                                                                                   k
                                                                                                                                   
                                         
                                         
                                                             j=1                                                                   
                                                                                                                                    
                                                                                                                                    
                                  exp
                                                                                  i
                                                     + (bi − µ̃k )⊤ ν̃k Ψ̃−1
                                                                           k (bi − µ̃k )                        
                                         
                                                                                                               
                                                                                  X                           
                                                      + ψ(α̃k ) − ψ(α̃k + β̃k ) +       ψ(β̃h ) − ψ(α̃h + β̃h ) 
                                         
                                                                                                               
                                                                                                                
                                         
                                                                                                               
                                                                                                               
                                                                                               h<k
                 π̃ik =                                                p
                                                  1h                          ν̃k′ − p + j
                                                                                                                                     
                                                                      X                                   p
                                                −    log | Ψ̃     | −     ψ                  − p log 2 +
                                                                                                                                       
                                                                ′
                                                             k
                                                                                                                                        
                                                  2                                 2
                                                                                                                                       
                                                                                                         λ̃
                                                                                                                                       
                                                                                                            k′
                                                                                                                                       
                                              
                                              
                                                                     j=1                                                               
                                                                                                                                        
                                                                                                                                        
                          PT
                              k′ =1 exp
                                                                                            i
                                                           + (bi − µ̃k′ )⊤ ν̃k′ Ψ̃−1
                                                                                   k′ (bi − µ̃k )
                                                                                               ′
                                                                                                                          
                                              
                                                                                                                         
                                                                                            X                           
                                                            + ψ(α̃k′ ) − ψ(α̃k′ + β̃k′ ) +        ψ(β̃h ) − ψ(α̃h + β̃h ) 
                                              
                                                                                                                         
                                                                                                                          
                                              
                                                                                                                         
                                                                                                                         
                                                                                                     h<k′

        for i = 1, . . . , n and k = 1, . . . , T , with the convention ψ(α̃T ) − ψ(α̃T + β̃T ) = 0, since
        VT = 1.

  • α̃0 = α0 + T − 1
                     PT −1 h                                             i
  • β̃0 = β0 −            k=1     ψ(β̃k ) − ψ(α̃k + β̃k )

Variational distribution derivation for the streaming batch scenario
                                                                                                                               
                                      (t−1)       (t−1)          (t−1)    −1 (t−1)               (t−1)      (t−1)
Denote by η (t−1) = {µ̃k      , λ̃k  , ν̃k  , Ψ̃k  }Tk=1 , {α̃k , β̃k  }Tk=1  the variational pa-
rameters at time t − 1 related to the atoms and stick-lengths variational densities, which con-
stitute the priors for the model at time t, characterized by the following density

                          T
                                                                !Pn I(Zi =k)
                                        1                         i=1
       π(θ (t) , Dt ) ∝
                          Y

                          k=1
                                  (2π) |Σ∗k |1/2
                                      p/2

                                               n
                                            1X
                                              (                                                                             )
                                      exp −       I(Zi = k)(bi − µ∗k )⊤ Σ∗−1      ∗
                                                                         k (bi − µk )
                                            2 i=1
                                                        (t−1) p/2
                                      (2π)−p/2 (λ̃k               )      |Σ∗k |−1/2
                                                       (t−1)
                                              n       λ̃k                     (t−1) ⊤                           (t−1)
                                                                                                                            o
                                      exp −                       (µ∗k − µ̃k          ) Σ∗−1 ∗
                                                                                         k (µk − µ̃k                    )
                                                            2
                                               (t−1) ν̃ (t−1) /2                               n 1
                                           |Ψ̃k     |k                       (t−1)
                                                                       ∗ −(ν̃k                           (t−1) ∗−1
                                                                                                                     o
                                                                     |Σ  |         +p+1)/2
                                                                                           exp  −   tr(Ψ̃     Σ    )
                                         (t−1)
                                      2ν̃k p/2 Γp (ν̃k
                                                          (t−1)
                                                                 /2)
                                                                       k
                                                                                                  2      k     k

                                         (t−1)     Pn                                                 Pn
                                        α̃        +             I(Zi =k)−1                 (t−1)
                                                                                                                I(Zi >k)−1
                                      Vk k              i=1
                                                                              (1 − Vk )β̃k           +    i=1                   .

The variational approximation of the posterior is

                                                                 T                        −1
                                                                                         TY               n
                                      π(θ (t) | Dt ) ≈                 qt (µ∗k , Σ∗k )         qt (Vk )         q(Zi )
                                                                 Y                                        Y

                                                                 k=1                     k=1              i=1

with
                                  (t)     (t)     (t)           (t)
  • qt (µ∗k , Σ∗k ) = G(µ̃k , λ̃k , ν̃k , Ψ̃k ) for k = 1, . . . , T
                                (t)     (t)
  • qt (Vk ) = Beta(α̃k , β̃k ) for k = 1, . . . , T − 1


                                                                              26
  • q(Zi ) derived as for the first batch, with the only difference that the new data yield different
    values of b1 , . . . , bn , possibly with a different sample size n.
      Note that this formula can also be employed with different variational parameters obtained
      at subsequent iterations, allowing old cluster memberships to be adjusted in light of new
      data.

The variational parameters at a generic time t > 1 are updated by the following equations
             Pn                     (t−1) (t−1)
      (t)             P(Zi =k)bi +λ̃k   µ̃k
  • µ̃k =       i=1
                  Pn                 (t−1)            , k = 1, . . . , T
                      i=1
                          P(Zi =k)+λ̃k

       (t)    (t−1)
  • λ̃k = λ̃k         +     i=1 P(Zi = k)           , k = 1, . . . , T
                           Pn

       (t)    (t−1)
  • ν̃k = ν̃k         +     i=1 P(Zi = k)           , k = 1, . . . , T
                           Pn

                         Pn              (t−1)
      (t)   (t−1)              P(Zi =k)λ̃k               (t−1)           (t−1) ⊤
  • Ψ̃k = Ψ̃k     + Sk + Pni=1            (t−1) (ỹk − µ̃k     )(ỹk − µ̃k    )       , k = 1, . . . , T
                                        i=1
                                              P(Zi =k)+λ̃k

       (t)    (t−1)
  • α̃k = α̃k          +       i=1 P(Zi = k)         , k = 1, . . . , T − 1
                           Pn

       (t)    (t−1)
  • β̃k = β̃k         +             i=1 P(Zi = h)            , k = 1, . . . , T − 1
                           P      Pn
                            h>k

  • π̃ik as for the first batch, but with the new data and the current values of the variational
    parameters.


S2     Additional details on the simulation study
This section provides additional details on the simulation study described in Section 4 of the
main manuscript.
     The dataset consists of 1000 observations simulated from a finite mixture of five bivariate
Gaussian distributions. The component means are independently sampled from a bivariate
Gaussian distribution, N2 (0, 42 I2 ), while the component covariance matrices are sampled from
a Wishart distribution, W2 (2, 0.2I2 ). The mixing proportions are drawn from a Dirichlet dis-
tribution, Dir5 (10, . . . , 10). The observations are then ordered according to their component
membership, resulting in five groups of sizes 278, 291, 172, 117, and 142, respectively. Con-
sequently, dividing the ordered dataset into five batches of equal size ensures that each batch
contains observations from at most two mixture components. Moreover, the chosen ordering
ensures that the second component encountered is always a previously unobserved component.
     We fit the proposed sequential MFVB algorithm using the same hyperparameter specification
as in Equation (1) of the main manuscript, truncating the number of mixture components
at T = 30. For comparison, we also fit the MFVB approximation using the entire dataset
simultaneously. Convergence is assessed by monitoring the ELBO traces across batches. Figure
S1 displays the first differences of the ELBO within each batch. The first difference is omitted
from each plot because its magnitude is typically much larger than that of the subsequent
differences. Convergence is declared when the relative error between subsequent ELBO values
falls below 10−5 . In Figure S2, we display the variational distributions of the allocation variables
Z1 , . . . , Z1000 obtained using the two MFVB procedures. The white stripes in the left-hand plot
indicate the boundaries between consecutive batches.

                                                               27
                                                1° Batch                                                            2° Batch                               3° Batch
              25                                                                                                                            200

              20                                                           75
                                                                                                                                            150
              15
                                                                           50
                                                                                                                                            100
              10
                                                                           25                                                                50
                     5

                     0                                                      0                                                                 0
∆ELBO




                                                4° Batch                                                            5° Batch                               Single fit
                                                                          400
              60
                                                                                                                                            150
                                                                          300
              40
                                                                                                                                            100
                                                                          200

              20
                                                                          100                                                                50


                     0                                                      0                                                                 0
                         0           25            50          75   100         0        25                            50        75   100         0   25      50        75          100
                                                                                                                   Iteration



Figure S1: First differences of the ELBO across iterations. The first five panels correspond to
the five batches of the sequential MFVB algorithm, while the last panel reports the results for
the MFVB fit using the entire dataset simultaneously.


    A small discrepancy between the two methods can be observed towards the end of the third
batch, where only the last observations are assigned differently. These observations belong to a
mixture component whose distribution has tails overlapping with those of a component identified
in the first batch. Since the number of observations from this new component is still relatively
small, the sequential algorithm does not gather sufficient evidence to identify it as a separate
cluster and instead assigns these observations to the previously identified component. This does
not occur in the subsequent batch, where the availability of additional observations provides
stronger evidence for the existence of a new component, allowing the algorithm to identify it
correctly. Figure 4 of the main manuscript compares the fits obtained using the two variational
methods with that obtained from an MCMC run. The latter is based on 2000 iterations of the
NUSAMS(0, 5, 1) algorithm of Dahl and Newcomb (2022), with the first 1000 iterations discarded



                     Iterative fit in batches                                                                    Single fit




                                                                                                                                                                         Allocation
                                                                                                                                                                         probability
  Statistical Unit




                                                                                              Statistical Unit




                                                                                                                                                                             1.00

                                                                                                                                                                             0.75

                                                                                                                                                                             0.50

                                                                                                                                                                             0.25

                                                                                                                                                                             0.00




                         1 2 3 4 5                                                  30                               1 2 3 4 5                                     30
                                                           Group                                                                            Group



Figure S2: Variational allocation probabilities under the sequential and single-batch MFVB
procedures. White stripes in the left panel indicate batch boundaries.

                                                                                                                  28
Table S1: Confusion matrices for the sequential MFVB, single-batch MFVB, and MCMC ap-
proaches. Rows correspond to the true mixture components, while columns indicate the esti-
mated cluster assignments.
         Sequential MFVB                Single-batch MFVB                     MCMC
   278      0     0     0     0   269      0     5     0     4    268     0     6     0      4
     0    291     0     0     0     0    282     0     5     4      0   283     0     4      4
    25      6   141     0     0     0      0   172     0     0      0     0   172     0      0
     0      5     0   112     0     0      2     0   115     0      0     2     0   115      0
    11      0     0     0   131     1      0     0     0   141      0     0     0     0    142


as burn-in. Averaging over different replications, variational methods required approximately
0.04 seconds to fit the model, while MCMC required 1.20 seconds. All experiments were run on
Fedora Linux 39.
    The posterior point estimate of the partition is obtained by applying the algorithm of Dahl
et al. (2022) to the MCMC draws of the cluster allocations, thereby identifying the partition that
minimizes the posterior expected variation of information (VI) loss (Meilă, 2007). For the two
variational approaches, the point estimates of the partition are instead obtained by maximizing
the variational distributions of the allocation variables.
    Table S1 reports the confusion matrices for the three approaches, using the original mixture
component memberships as the ground truth. The estimated cluster labels are reordered to
ensure correspondence with the true component labels.




                                               29
