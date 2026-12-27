<!-- source: library/preprints/arXiv/2026/2026 - Generalized Fiducial Inference for Hybrid Discrete-Continuous Count Data Theory and Application - Thomas et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.38611 -->
<!-- authors: Kendall Thomas, Jan Hannig -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Generalized Fiducial Inference for Hybrid Discrete-Continuous Count Data: Theory and Application

                                           Submitted to the Annals of Applied Statistics




                                                      GENERALIZED FIDUCIAL INFERENCE FOR HYBRID
                                               DISCRETE–CONTINUOUS COUNT DATA: THEORY AND APPLICATION

                                                                               B Y K ENDALL T HOMAS1,a           AND JAN H ANNIG 1,b
                                                1 Department of Statistics and Operations Research, University of North Carolina at Chapel Hill, Chapel Hill, NC, US,
                                                                                       a ketho@unc.edu; b jan.hannig@unc.edu


                                                                            High-frequency athlete-tracking data can be summarized as quantile
                                                                      cubes (Thomas and Hannig, 2026): counts of time spent in bins of veloc-
                                                                      ity, acceleration, and movement angle. In our application, each athlete–match
                                                                      session has 100 such bins, with counts ranging from under a hundred to sev-
arXiv:2609.38611v2 [stat.ME] 19 Oct 2026




                                                                      eral thousand. Whether a bin’s negative binomial distribution is well approxi-
                                                                      mated by a normal distribution depends on its shape parameter, the product of
                                                                      its mean and dispersion, rather than on the count alone. We develop a hybrid
                                                                      generalized fiducial framework that uses exact negative binomial structural
                                                                      equations where the estimated shape is small and moment-matched normal
                                                                      approximations where it is large. This approach provides uncertainty quantifi-
                                                                      cation for hundreds of regression and dispersion parameters without specify-
                                                                      ing a prior distribution. Only the normal components contribute to the fiducial
                                                                      Jacobian, which has a closed-form block-diagonal structure, and we prove a
                                                                      Bernstein–von Mises theorem for the correctly specified hybrid model. Sim-
                                                                      ulations show near-nominal coverage, agreement with a flat-prior Bayesian
                                                                      analysis, and the importance of partitioning by estimated shape rather than
                                                                      by the mean or observed responses. In 216 sessions from 17 professional
                                                                      women’s soccer athletes, the estimated position effects concentrate at the ve-
                                                                      locity extremes, while the estimated age effects follow an acceleration gradi-
                                                                      ent. However, an athlete-level permutation check indicates that these patterns
                                                                      are not distinguishable from those obtained under athlete-label permutations.


                                              1. Introduction. Wearable tracking systems record an athlete’s movement many times
                                           per second throughout a soccer match, but comparing athletes or matches requires summaries
                                           of the resulting trajectories (Bourdon et al., 2017). Common summaries, such as total distance
                                           covered and time above a fixed speed, describe overall workload but not how movement
                                           is distributed across combinations of velocity, acceleration and direction (Snyder, Maung-
                                           Maung and Whitacre, 2024). Two athletes can therefore have nearly the same totals but very
                                           different movement profiles. Quantile cubes provide a distributional representation of these
                                           profiles (Thomas and Hannig, 2026a). Velocity, acceleration, and movement angle are each
                                           divided into bins at empirical quantiles, and the time spent in each combination is recorded.
                                           With five velocity bins, five acceleration bins, and four angle bins (oriented to forward, right,
                                           backward, and left), each athlete–match session can be represented as a d = 5 × 5 × 4 =
                                           100-dimensional vector of counts. Because the same cutoffs are used for all athlete–match
                                           sessions, the components have consistent interpretations across sessions. We analyze 216
                                           athlete–match sessions from 17 athletes on a professional women’s soccer team over one
                                           season, and ask how movement time is allocated across the velocity–acceleration–angle grid
                                           and how that allocation relates to athlete characteristics.
                                              The quantile-cube counts vary widely. Each marginal bin holds an equal share of the
                                           pooled movement time by construction, but the joint combinations do not: common move-
                                           ment states hold thousands of deciseconds (tenths of a second), while unusual combinations

                                              Keywords and phrases. generalized fiducial inference, Bernstein–von Mises theorem, multivariate count data,
                                           negative binomial regression, compositional data, sports analytics.

                                                                                                            1

2

of velocity, acceleration and angle hold hundreds. The counts are also overdispersed rela-
tive to a Poisson model, so we use a negative binomial (NB) model (Cameron and Trivedi,
2013, Sec. 4.2); see also Hilbe (2011, Ch. 7). Whether a NB distribution is far from normal
is governed by its shape parameter, the mean times the dispersion, which is small mainly in
sparsely occupied bins. In these bins, its discreteness, skewness and nonnegativity all affect
inference, and the exact distribution matters (Hilbe, 2017). Where the shape is large the dis-
tribution is close to normal, and a normal approximation with the same mean and variance
avoids the cost of repeatedly evaluating and inverting the NB distribution function during
fiducial sampling. We therefore use a hybrid representation, chosen separately for each bin
of each athlete–match session: the exact NB model where the estimated shape parameter is
small and the normal approximation where it is large.
    The number of parameters is a second challenge. Giving each movement bin its own re-
gression coefficients and dispersion parameter yields q = 500 parameters in our application,
100 of them dispersions. Generalized fiducial inference (GFI) provides a distribution on this
parameter space from the data-generating equations alone, with no prior to specify, which for
500 parameters, many of them weakly informed, is a real saving. By the Bernstein–von Mises
(BvM) theorem of Section 4, that distribution agrees to first order with a flat-prior Bayesian
analysis, and the simulations confirm the agreement at moderate sample sizes.
    Several existing approaches address related features of heterogeneous count data. Con-
tinuous distributions are commonly used to approximate large counts (Anders and Huber,
2010), while composite and working likelihoods give tractable inference when a full joint
model is hard to specify (Varin, Reid and Firth, 2011). Mixture, zero-inflated and hurdle
models handle other kinds of count heterogeneity, such as excess zeros and latent subpopula-
tions (Mullahy, 1986; Lambert, 1992; Risso et al., 2018; Feng, 2021). None of these methods
yields a generalized fiducial construction in which each observation is modeled either exactly
or by a continuous approximation, and the fiducial Jacobian and asymptotic behavior of such
a construction have not been studied.
    We therefore develop a hybrid generalized fiducial inference (HGFI) framework for mul-
tivariate count data with many components.1 GFI produces a data-dependent distribution on
the parameter space without a prior (Hannig, 2009; Hannig et al., 2016). It starts from a
structural equation Y = G(U, θ) that writes the data as a function of the parameter θ and
auxiliary variables U with a known distribution. Given the observed y, the equation is in-
verted: the auxiliary variables are drawn from their known distribution, and the parameter
values for which G(U, θ) reproduces y are kept. The generalized fiducial distribution (GFD)
is the limit of this procedure as the required agreement with y becomes exact. Under condi-
tions given in Hannig et al. (2016), the resulting density is
                                     r(θ | y) ∝ L(y | θ) J(θ, y),
where L is the likelihood and J is a Jacobian-type factor determined by the structural equa-
tion. Asymptotic normality and BvM results are available for broad classes of such proce-
dures (Hannig et al., 2016; Borgert and Hannig, 2026). We build on this theory to derive the
hybrid generalized fiducial density and establish its asymptotic behavior.
   The theory is stated for the oracle partition, a fixed partition determined by the true NB
shapes, under a correctly specified hybrid model with conditionally independent observa-
tions. It does not cover three features of our application: the dependence among movement
bins induced by a fixed total time, repeated sessions from the same athlete, and a partition

    1
     The asymptotic theory holds the number of components and the parameter dimension fixed while the number
of independent observations grows.

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                            3

estimated from the data, for which we compare candidate rules by simulation (Section 5.4).
Section 7.2 discusses all three.
   This paper makes four contributions. First, we derive the generalized fiducial density for
the mixed discrete–continuous model and show that, when the continuous structural equa-
tions have full column rank and are injective, it factors into the hybrid likelihood and a Ja-
cobian that comes only from the continuous components. Second, for the hybrid NB–normal
model with component-specific parameters, we show that this Jacobian is block diagonal
with closed-form blocks, so each component can be computed on its own. Third, for com-
ponents that are NB in every observation and so contribute no Jacobian, we give an exact
finite-sample representation of the discrete GFD and a Metropolis–Hastings (MH) sampler
that computes it at the application’s scale, where the single-site Gibbs sampler of Hannig,
Iyer and Wang (2007) does not mix (Section 2.1 and Section 8 of the Supplementary Mate-
rial (Thomas and Hannig, 2026b)). Fourth, building on Borgert and Hannig (2026), we prove
a BvM theorem for the parameters of components that have at least one normal observation,
under the model conditions stated in Section 4.
   The remainder of the paper is organized as follows. Section 2 sets up the hybrid NB–
normal model and its generalized fiducial formulation, including the discrete construction
for components that are NB in every observation. Section 3 derives the joint fiducial density
and the continuous Jacobian. Section 4 proves the BvM theorem. Section 5 presents the
simulation study, Section 6 applies the method to professional women’s soccer data, and
Section 7 concludes with limitations and extensions.

    2. The Hybrid Model. This section specifies the hybrid model and its structural-
equation representation. We call it a working model because it is the model under which
inference is carried out, not a claim about how the data were generated: the exact NB struc-
tural equation is kept for components with small NB shape, and a normal structural equation
with the same mean and variance replaces it where the shape is large. The two are combined
within a single generalized fiducial construction (Hannig et al., 2016).
    Let Zi = (Xi , ti ) denote the design pair for observation i ∈ {1, . . . , n}, where Xi ∈ RK
is a covariate vector and ti > 0 is a known exposure. Under the random-design formula-
tion used in the asymptotic theory, Z1 , . . . , Zn are independent and identically distributed
(i.i.d.) draws from a distribution Q. The response for observation i is the count vector yi =
(yi1 , . . . , yid )⊤ ∈ Nd0 . We collect responses and covariates into y ∈ Nn×d
                                                                             0     and X ∈ Rn×K .
For each observation i, let Di denote the set of components represented by the exact NB
model and Ci the set represented by the normal approximation, so that Di ∪ Ci = {1, . . . , d}
and Di ∩ Ci = ∅ (the oracle partition is defined below), giving the observation-level sample
space
                                                           
                                           Y            Y
                                             N0  ×       R .
                                    j∈Di            j∈Ci

   Conditional on the realized design and this partition, the working model treats response
vectors as independent across observations and scalar component responses as condition-
ally independent within each observation. It does not impose the fixed-sum constraint that
compositional count vectors satisfy (Aitchison, 1982), a limitation discussed in Section 7.2.
   Conditional on Zi , the component-specific NB working model arises from a Poisson–
Gamma hierarchy (Cameron and Trivedi, 2013, pp. 117–119):
                                                                                  
         Yij | λij ∼ Poisson(λij ),    λij ∼ Gamma shape = αij ti , rate = νj ,

4

with αij = exp(Xi⊤ βj ), component-specific regression coefficients βj ∈ RK and dispersion
νj > 0. Marginalizing over λij gives Yij ∼ NB rij , νj /(1 + νj ) with shape rij = αij ti ,
which equals µij νj , the mean times the dispersion, and
                             αij ti         2                           αij ti (νj + 1)              −1
                                                                                                        
    µij = Eθ [Yij | Zi ] =          ,      σij = Varθ (Yij | Zi ) =                     = µ ij 1 + νj     ,
                              νj                                               νj2
so smaller νj corresponds to greater overdispersion and the Poisson limit is recovered as
νj → ∞. The derivation is given in Section 1 of the Supplementary Material (Thomas and
Hannig, 2026b). We write
                   θ = (θ ⊤            ⊤ ⊤
                          1 , . . . , θd ) ,     θ j = (βj⊤ , νj )⊤ ,       q = d(K + 1).
The dispersion νj is shared across observations within component j but may vary across
components.
   The NB distribution is well approximated by a normal with the same mean and vari-
ance when its shape parameter is large. Unlike the Poisson distribution, it does not ap-
proach normality as its mean grows at fixed shape (Hilbe, 2011, p. 199). Its skewness is
(2 + νj )/{rij (1 + νj )}1/2 . In the overdispersed regime relevant here, where νj is small, this
                       1/2
is approximately 2/rij and is essentially free of the mean, whereas in the Poisson limit, as
                              −1/2
νj → ∞, it reduces to µij . The accuracy of the approximation is governed by rij rather
than by the mean, and Section 5.3 confirms this in terms of coverage. We therefore define
the partition from the true shape rij (θ 0 ) = exp(Xi⊤ βj,0 ) ti , which depends on the regression
coefficients and exposure but not on the dispersion: given a fixed threshold ω > 0,
                        Ci = {j : rij (θ 0 ) ≥ ω},        Di = {j : rij (θ 0 ) < ω}.
We refer to this as the oracle partition. Because rij = µij νj , a threshold c on the conditional
mean corresponds to a shape threshold ω = c νj,0 that varies with the component, so a mean
rule coincides with the shape rule only when the dispersion is common to all components.
   Under the random-design formulation the oracle partition is random through Zi . Condi-
tional on the realized design and θ 0 it is fixed, does not depend on the realized response,
and is not recomputed as the candidate parameter θ varies in the likelihood, score, Hessian,
Jacobian, or local asymptotic expansion. The partition is observation-specific: the same com-
ponent may belong to Di for one observation and to Ci for another. The component-specific
hybrid working model is
                                                          
                                    NB rij , νj /(1 + νj ) , j ∈ Di ,
                         Yij | Zi ∼
                                    N µ , σ 2 ,                j ∈ Ci .
                                           ij  ij

   The structural-equation representation follows Hannig et al. (2016). For a continuous con-
tribution,
             (C)
    Yij = Gij (UijC , θ j ) = µij (θ j ) + σij (θ j ) Φ−1 (UijC ),       UijC ∼ Uniform(0, 1), j ∈ Ci ,
where Φ is the standard normal distribution function. For a discrete contribution, we use the
inverse NB structural equation of the generalized fiducial construction for discrete distribu-
tions (Hannig, 2013; Hannig et al., 2016),
          (D)                 −1
                                                           
   Yij = Gij (UijD , θ j ) = FNB UijD ; rij , νj /(1 + νj ) , UijD ∼ Uniform(0, 1), j ∈ Di ,
         −1                                                                                  (D)
where FNB   is the generalized inverse of the NB distribution function, so that Gij (UijD , θ j ) =
yij if and only if FNB (yij − 1; θ j ) < UijD ≤ FNB (yij ; θ j ), with FNB (−1; θ j ) = 0. Collecting

                HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                            5

the auxiliary variables gives YC = GC (UC , θ) and YD = GD (UD , θ), where UC and UD
are independent vectors of i.i.d. Uniform(0, 1) variables, held fixed when the continuous
structural equations are differentiated with respect to θ .
   In practice θ 0 is unknown, so the oracle partition must be estimated, and an estimated
shape involves the dispersion. The essential requirement is that a component not be assigned
by its own realized response, which would let the response choose its own model and bias
the working likelihood. A rule based on an aggregate estimator whose sampling variability
vanishes converges instead to a fixed partition determined by the design alone, although not
necessarily to the oracle one. The asymptotic results of Section 4 are stated for the oracle
partition and do not account for the variability of an estimated rule. Section 5.4 compares
candidate rules by simulation and Section 6.2 describes the rule used in the application.

   2.1. Computing the Discrete Construction. For a component j with j ∈ Di for every
observation, θ j appears in no continuous structural equation and Theorem 2 below does not
apply. Such a component is handled by the discrete construction of Hannig (2013). Fix one,
suppress its index, and restrict θ to a bounded set Θ given in Section 8 of the Supplementary
Material (Thomas and Hannig, 2026b). Let U⋆ be a vector of n independent uniforms, drawn
independently of the data. For a value u of U⋆ , let Q(y, u) = {θ ∈ Θ : GD (u, θ) = y} be the
set of parameters that reproduce every observed count from u: each observation i restricts
θ to the values that reproduce yi from ui , and Q(y, u) is where all n restrictions hold at
once. For most u no such θ exists and the set is empty. When it is nonempty, it is a region
rather than a point, since each count is compatible with a range of parameter values. The
discrete GFD is the distribution of the point produced by the following procedure: draw U⋆ ,
keep it only if Q(y, U⋆ ) is nonempty, and pick one point from that set by a rule V (Hannig,
2013, eq. (2.2)). The rule V is a choice. For i.i.d. data discretized by a fixed finite partition,
Theorem 4.1 of Hannig (2013) shows that it is asymptotically immaterial. At fixed ν , each
observation with yi > 0 bounds Xi⊤ β from both sides and each with yi = 0 bounds it from
above only, so Q(y, u) is a family of polytopes in β , one for each feasible value of log ν . Our
rule V draws log ν uniformly on its feasible range and then β uniformly on the polytope at
that log ν . We write vu for the density of this selection.
   Let B(θ) = {u : GD (u, θ) = y} be the set of uniforms that reproduce y under θ . Then
                                                        (D)
θ ∈ Q(y, u) if and only if u ∈ B(θ), and since Gij (ui , θ) = yi exactly when ui lies in
                                        
the cell FNB (yi − 1; θ), FNB (yi ; θ) , B(θ) is a product of these cells, a box with volume
L(y | θ).

  L EMMA 1 (Discrete Generalized Fiducial Density). If V has a density vu on Q(y, u) for
almost every u with Q(y, u) ̸= ∅, the discrete GFD has density
                                              
               r(θ | y) ∝ L(y | θ) Eθ vU (θ) ,      U ∼ Uniform(B(θ)),
where r and vu are densities with respect to the same measure on Θ, and is the θ -margin of
p(θ, u) ∝ vu (θ) 1{u ∈ B(θ)}, whose u-margin is uniform on {u : Q(y, u) ̸= ∅}.

   The discrete GFD is thus the likelihood times a correction. The likelihood is the volume of
auxiliary values consistent with θ , as in Theorem 2. The correction Eθ [vU (θ)], the expected
reciprocal size of the consistent set, plays the part of the Jacobian. If it were constant in θ ,
the discrete GFD would equal the flat-prior posterior on (β, log ν). The proof is a change in
the order of integration (see Section 8 of the Supplementary Material (Thomas and Hannig,
2026b)). The joint density also yields a sampler. Updating one uniform at a time (Hannig,
Iyer and Wang, 2007) mixes too slowly to be usable at n = 216: each update is confined to
a set of diameter OP (n−1 ) (Hannig, 2013, eq. (B.5)), while the target has spread O(n−1/2 ).

6

We instead run MH on θ and the uniforms together, proposing a new θ and carrying each
uniform along at its relative position within its cell, an idea used in a binomial setting by
Murph, Hannig and Williams (2023, App. D). Both samplers agree with exact rejection draws
on a small problem. The MH sampler, its validation and its cost are given in Section 8 of the
Supplementary Material (Thomas and Hannig, 2026b).

   3. Derivation of the Fiducial Density. In this section we derive the joint generalized
fiducial density for the mixed discrete–continuous construction. We write r(θ | y) for the
density and reserve GFD for the distribution itself. In this section and Section 4 we assume
that every component is active: PQ (j ∈ Ci ) > 0 for every j ∈ {1, . . . , d}, so that each com-
ponent receives the normal approximation for a positive fraction of observations. Entirely
discrete components are handled by the construction of Section 2.1 and are excluded from d
and from q = d(K + 1). We refer to this as the active-component convention. It is what makes
the full-column-rank condition of Theorem 2 attainable: the K + 1 parameters of an entirely
discrete component would appear in no continuous structural equation, and the continuous
Jacobian matrix JC defined below would have a nontrivial null space.

   3.1. Joint Fiducial Density. Throughout this subsection we condition on the realized de-
sign Z = (Z1 , . . . , Zn ) and on the oracle partition determined at θ 0 , which is held fixed as θ
varies. Stacking the nd scalar responses with the normal-approximated ones first gives
                      
                        yC
              y=             ,     y C ∈ R nC ,      yD ∈ Nn0 D ,    nC + nD = nd,
                       yD
              P                      P
where nC = i |Ci | and nD = i |Di |, with the corresponding structural-equation repre-
sentation
                                                                  
                                  Y = GC (UC , θ), GD (UD , θ) ,
where UC and UD are the independent vectors of uniforms introduced in Section 2.

    T HEOREM 2 (Joint Generalized Fiducial Density).         Suppose that
(i) the design pairs Zi = (Xi , ti ), i = 1, . . . , n, satisfy Condition (A) of Section 4.1, and the
    parameter space Θ satisfies Condition (D);
(ii) conditional on Z and the oracle partition, the observation vectors Y1 , . . . , Yn are in-
    dependent under the hybrid working model of Section 2, and the scalar responses are
    conditionally independent within each observation;
(iii) the continuous structural-equation Jacobian
                                                ∂GC (uC , θ)
                                     JC (uC , θ) =
                                                     ∂θ
    has rank q almost surely in UC for every θ ∈ Θ, and its evaluation at the auxiliary values
    that reproduce the observed yC ,
                                JC (θ) := JC (uC , θ) uC =G−1 (yC ,θ) ,
                                                              C


   has full column rank q for every θ ∈ Θ; and
(iv) for every uC in UC (yC ) := {G−1                             ′             ′
                                    C (yC , θ) : θ ∈ Θ}, the map θ 7→ GC (uC , θ ) is injec-
   tive on Θ.
Then the generalized fiducial density of θ is
                             r(θ | y, Z) ∝ L(y | θ, Z) J(θ, yC , Z),

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           7

where L(y | θ, Z) is the conditional working likelihood of the hybrid model and
                                        q
                          J(θ, yC , Z) = det(n−1 JC (θ)⊤ JC (θ))
is the Jacobian induced by the continuous structural equations.

   R EMARK 1. The injectivity in (iv) does not follow from the rank condition in (iii). If the
design includes an intercept, shifting the intercept by c and multiplying νj by ec leaves every
µij unchanged, so when every continuous auxiliary variable sits at its median, Φ−1 (UijC ) = 0,
two different parameters produce the same YC . This configuration has probability zero, and
the requirement holds almost surely under the working model for every component with more
than 2(K + 1) normal-approximated observations, as shown in the remark in Section 3 of the
Supplementary Material (Thomas and Hannig, 2026b).

   P ROOF SKETCH . A full derivation appears in Section 3 of the Supplementary Material
(Thomas and Hannig, 2026b). Because the design distribution Q does not depend on θ , it
contributes to neither the likelihood ratio nor the Jacobian.
   For the discrete components, the responses lie on the integer lattice, where distinct points
are at least one unit apart, so a tolerance ϵ < 1 forces exact matching, GD (UD , θ) = yD .
The set of θ that satisfy this constraint depends on UD , so one cannot simply replace the
constraint by its probability at a fixed θ . The supplementary proof first uses injectivity (iv)
and compactness to rule out parameters far from the reference value that nonetheless pro-
duce a small continuous residual. It then uses the rank condition (iii) and a uniform Taylor
expansion to show that the conditioning event confines θ to an O(ϵ) neighborhood. Over that
neighborhood the discrete constraint is unchanged except when some UijD lies within O(ϵ)
of a cell boundary, an event of probability O(ϵ) that vanishes in the limit. Integrating the
constraint over UD at fixed θ then yields the discrete likelihood factor LD (yD | θ, Z) and no
Jacobian.
   For the continuous components, the rank condition and the regularity of the continuous
structural equations give the standard contribution LC (yC | θ, Z) J(θ, yC , Z), with J as in
the statement.
   Combining the two, using the independence of UC and UD and the conditional indepen-
dence of the responses,
     r(θ | y, Z) ∝ LD (yD | θ, Z) LC (yC | θ, Z) J(θ, yC , Z) = L(y | θ, Z) J(θ, yC , Z).



  The discrete observations therefore enter only through the likelihood, and the Jacobian
depends only on the continuous structural equations.

   3.2. Hybrid Likelihood. Conditional on the covariates, exposures and oracle partition,
and with the conditioning on Z suppressed from the notation, the working hybrid likelihood
is
                                                           
               Yn    Y                       Y
    L(y | θ) =          fNB (yij | θ j )    fN (yij | θ j ) = LD (yD | θ) LC (yC | θ),
                i=1   j∈Di                  j∈Ci

where fNB (· | θ j ) is the NB probability mass function (PMF) with shape rij and success
probability νj /(1 + νj ), as derived in Section 1 of the Supplementary Material (Thomas and
Hannig, 2026b), and fN (· | θ j ) is the normal density with mean µij and variance σij
                                                                                     2 , all as

8

in Section 2. Under the conditions of Theorem 2, substituting this decomposition into the
theorem gives
                           r(θ | y) ∝ LD (yD | θ) LC (yC | θ) J(θ, yC ).
The explicit NB and normal factors, and the working log-likelihood obtained from them, are
given in Section 2 of the Supplementary Material (Thomas and Hannig, 2026b), where they
are used to derive the score and Hessian. With the likelihood specified, what remains is the
Jacobian factor J(θ, yC ).

   3.3. Jacobian Structure. We now derive the explicit form of J(θ, yC ) under the condi-
tions of Theorem 2, with JC (θ) and J(θ, yC ) as defined there. Write ξij := Φ−1 (UijC ) ∼
N (0, 1), so that the continuous structural equation of Section 2 reads
                             Yij = µij (θ j ) + σij (θ j ) ξij ,          j ∈ Ci ,
with µij (θ j ) and σij (θ j ) as given there. Each continuous structural equation involves only
its own component’s parameter θ j = (βj⊤ , νj )⊤ , so the derivative of the (i, j) equation with
respect to θ j ′ is zero for j ′ ̸= j . This gives JC (θ) a block structure, which we describe next.

   P ROPOSITION 3 (Block-Diagonal Jacobian). Under the hybrid model of Section 2 and
the conditions of Theorem 2, order the continuous contributions by component. Then JC (θ)
is block diagonal with rectangular blocks,
                              JC (θ) = diag{J1 (θ), . . . , Jd (θ)},
where Jj (θ) is the nj × (K + 1) matrix of derivatives of the continuous equations of com-
                     C

ponent j with respect to θ j = (βj⊤ , νj )⊤ , and nC
                                                   j = |{i : j ∈ Ci }| is the number of observa-
tions in which component j is normal-approximated. The full-column-rank condition implies
rank{Jj (θ)} = K + 1, and hence nC j ≥ K + 1, for every active component.
                                 (β)   (ν)      C
    Define weight vectors wj , wj ∈ Rnj , indexed by the observations i with j ∈ Ci , by
                     (β)                                (ν)         νj µij + (νj + 2) yij
                   wij = 12 (yij + µij ),           wij = −                               .
                                                                        2νj (νj + 1)
Then                                           h                 i
                                       Jj (θ) = Wj(β) X (j) wj(ν) ,
          (β)              (β)                      C
where Wj = diag(wj ) and X (j) ∈ Rnj ×K is the submatrix of X with the rows i for
which j ∈ Ci .

 The proof is in Section 4 of the Supplementary Material (Thomas and Hannig, 2026b).
 The block structure factors the Jacobian over components:
           q                             Yd q
J(θ, yC ) = det(n−1 JC (θ)⊤ JC (θ)) =          det Vbj (θ),  Vbj (θ) := n−1 Jj (θ)⊤ Jj (θ).
                                                 j=1

Each factor depends only on θ j , which is what allows the Jacobian to be computed compo-
nent by component. The scaling by n−1 is the one under which Vbj (θ) has a finite limit: under
the conditions of Section 4, Vbj (θ) → Vj (θ) uniformly in probability on a neighborhood of
θ 0 , and so
                                                 Yd q
                           J(θ, yC ) → π(θ) :=         det Vj (θ),
                                                              j=1

the limiting Jacobian density that plays the role of a prior in the BvM theorem of Section 4.

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           9

   4. Asymptotic Justification. We establish a BvM theorem for the hybrid GFD of Sec-
tion 3.1 under the conditions of Theorem 2 and the active-component convention of Section 3.
We work within the framework of Borgert and Hannig (2026). The model conditions and the
verification of their five regularity conditions are given below and in Section 6 of the Supple-
mentary Material (Thomas and Hannig, 2026b).

  4.1. Model Conditions.
(A) (Design regularity) The design pairs (Xi , ti ) are i.i.d. draws from a common distribu-
   tion Q on RK × (0, ∞). The marginal distribution of Xi is supported on a compact set
   X ⊂ RK . In particular, there exists a constant C < ∞ such that ∥Xi ∥2 ≤ C almost surely.
   No independence between Xi and ti is required.
(B) (Bounded exposure) There exist constants 0 < tmin ≤ tmax < ∞ such that
                                    P (tmin ≤ ti ≤ tmax ) = 1.
(C) (Design richness) The following design nondegeneracy conditions hold:
   (i) The population second-moment matrix of the covariates is positive definite:
                                             E[Xi Xi⊤ ] ≻ 0.
   (ii) For each active component j , the design restricted to the observations in which it is
       normal-approximated is nondegenerate:
                                      h                  i
                                   E 1{j ∈ Ci }Xi Xi⊤ ≻ 0.

(D) (Compact valid parameter space and interior true parameter) The parameter space
   Θ is a compact subset of
                                       d
                                       Y                
                                             RK × (0, ∞) ,
                                       j=1

   has nonempty interior, and satisfies θ 0 ∈ int(Θ). Consequently, there exist constants 0 <
   νmin ≤ νmax < ∞ such that
                                        νmin ≤ νj ≤ νmax
   uniformly over θ ∈ Θ and j ∈ {1, . . . , d}.
(E) (Information positivity) The population Fisher information matrix
                                     Iθ0 := EQ [Ii (θ 0 | Zi )],
   where Ii (θ 0 | Zi ) is the observation-level conditional Fisher information derived in Sec-
   tion 2 of the Supplementary Material (Thomas and Hannig, 2026b), is positive definite.
Conditions (A), (B) and (D) bound the design, the exposures, the component means and
variances, and the dispersions uniformly, which the score, Hessian and Jacobian arguments
all require. Condition (C) supplies the design nondegeneracy needed for identifiability, with
(C)(ii) required only within the normal-approximated observations of active components.
Condition (E) ensures the limiting Fisher information is nonsingular. The convergence of the
averaged Fisher information and of the continuous-block Gram matrices Vbj (θ) is established
in Section 6 of the Supplementary Material (Thomas and Hannig, 2026b). The following
lemma records the uniform positive definiteness of their limits that the Jacobian analysis
requires.

10

   L EMMA 4. Under Conditions (A)–(E), for every active component j the limiting matrix
Vj (θ) of Section 3.3 is positive definite for every θ ∈ Θ, and
                                      inf λmin {Vj (θ)} > 0.
                                     θ∈Θ

     The proof is in Section 5 of the Supplementary Material (Thomas and Hannig, 2026b).

   4.2. Main Asymptotic Result. Under Conditions (A)–(E), the conditions of Theorem 2
and the active-component convention of Section 3, the five regularity conditions of Borgert
and Hannig (2026) hold for the hybrid working model. They concern the local asymptotic
normality of the model sequence, uniform convergence of the Jacobian to a limiting density,
positivity and continuity of that density, a global bound on the Jacobian, and the existence of
exponentially consistent tests. Their verification is in Section 6 of the Supplementary Material
(Thomas and Hannig, 2026b), and Lemma 4 supplies the positivity of the limiting Jacobian
density that the second and third conditions require. Theorem 3.1 of Borgert and Hannig
(2026) then gives the following.

  T HEOREM 5 (Bernstein–von Mises for the Hybrid Generalized Fiducial Distribution).
Assume Conditions (A)–(E) of Section 4.1, the conditions of Theorem 2 and the active-
component convention of Section 3. Let θ̄ be a draw from the GFD and let R√n(θ̄−θ0 )|y
                             √
denote the conditional law of n(θ̄ − θ 0 ) given y. Then
                                                                        (n)
                                                                        Pθ
                        R√n(θ̄−θ0 )|y − N Iθ−1
                                             0
                                               ∆n,θ0 , Iθ−1
                                                          0
                                                                          0
                                                                        −−−
                                                                          → 0,
                                                                   TV
                        Pn
where ∆n,θ0   = n−1/2     i=1 si (θ 0 ) is the central sequence of Assumption 1 of Section 6 of the
Supplementary Material (Thomas and Hannig, 2026b), si (θ 0 ) is the observation-level score
derived in Section 2 of the Supplementary Material (Thomas and Hannig, 2026b), and Iθ0 is
the population Fisher information of Condition (E).

     P ROOF. See Section 6 of the Supplementary Material (Thomas and Hannig, 2026b).

    The GFD is therefore asymptotically normal, centered at θ 0 + n−1/2 Iθ−1  0
                                                                                ∆n,θ0 , which is
the one-step approximation to the maximum likelihood estimate, with covariance n−1 Iθ−1       0
                                                                                                .
The limiting Jacobian π(θ) of Section 3.3 enters only as a prior would, and like a smooth
prior it disappears in the limit, so the GFD and the flat-prior posterior on (β, log ν) agree to
first order. Section 5 examines how close they are at finite n.

   5. Simulation Study. We assess the finite-sample behavior of the hybrid generalized
fiducial procedure by simulation, with three aims: to examine frequentist coverage as the
sample size grows, to compare the fiducial intervals with a flat-prior Bayesian comparator,
and to determine how the discrete–continuous partition should be formed in practice. Data
are generated from the exact NB model throughout, in three regimes defined by the true
NB shape: two in which some or all components are normal-approximated, so that coverage
reflects the effect of the approximation, and one in which every component is NB in every
observation and the discrete construction of Section 2.1 applies.

   5.1. Design. The simulation uses a single component (d = 1), so we write Yi for the
response and suppress the component index throughout this section. For each replication
we draw a √ fresh√design of size n: an intercept, one continuous covariate distributed as
Uniform(− 3, 3), chosen so that it has mean zero and variance one, two indicators for

                HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           11

a three-level categorical covariate with category probabilities (0.40, 0.30, 0.30), and an ex-
posure ti ∼ Uniform(60, 90). A fresh i.i.d. design in each replication matches the random-
design and bounded-support conditions of Section 4.1 and keeps the results from depending
on any one realized design. The true regression coefficients are β = (β0 , 0.10, 0.20, −0.15)
on the log scale, with dispersion
                                  ν = 0.05, and the response is drawn from Yi ∼ NB ri =
        ⊤
exp(Xi β) ti , ν/(1 + ν) .
   To cover the discrete–continuous spectrum we calibrate the intercept β0 to three regimes.
In the heavy and borderline regimes it fixes the population geometric-mean count, and in the
sparse regime the population geometric-mean NB shape ri . At ν = 0.05 the three regimes
have shapes 5, 25 and 150 and counts of about 100, 500 and 3000:
• Sparse (shape 5, µ ≈ 100): every observation is NB and the fit is the discrete construction
  of Section 2.1;
• Borderline (shape 25, µ ≈ 500): observations straddle the partition threshold, so a single
  fit mixes NB and normal components;
• Heavy (shape 150, µ ≈ 3000): every observation is normal-approximated.
When ν varies (Sections 5.3 and 5.4), the heavy and borderline regimes keep their count, so
their shape moves with ν , while the sparse regime keeps its shape. The regimes are named
for their counts, but the shape governs which representation is appropriate (Section 2). The
sparse regime’s shape of 5 is typical of the application’s entirely discrete bins.
   We use sample sizes n ∈ {50, 100, 200, 500} and R = 2000 replications per cell, giving a
Monte Carlo standard error of about 0.5% for an empirical coverage near 95%. As a compara-
tor we compute a flat-prior Bayesian posterior under the same working likelihood, by Stan in
the heavy and borderline regimes and by an independence sampler on the NB likelihood in
the sparse regime. The fiducial and flat-prior Stan models sample log ν . The fiducial model
multiplies the ν -column of the Jacobian by ν , which is the structural Jacobian in (β, log ν)
coordinates and supplies the change-of-variables factor, and the flat prior is flat on (β, log ν).
In the heavy and borderline regimes this comparison isolates the effect of the continuous Ja-
cobian, and in the sparse regime that of the factor Eθ [vU (θ)] of Lemma 1. Fits whose chains
had not converged after a refit are excluded: none in the coverage study, six of the 16,000
in Section 5.3, which would change no cell by more than 0.001, and the hybrid fits of Sec-
tion 5.4 described there. Every discrete fit is included (Sections 7 and 8 of the Supplementary
Material (Thomas and Hannig, 2026b)).
   Sections 5.2 and 5.3 fix ν within each design and form the partition by a mean threshold
τ = 500, which at fixed ν is the shape rule of Section 2 with ω = τ ν = 25. Section 5.4 lets ν
vary across designs, where the two rules differ, and compares partition rules.

   5.2. Coverage and Asymptotic Normality. Across all 60 combinations of regime, param-
eter and sample size, the empirical coverage of the 95% fiducial intervals lay between 0.93
and 0.96, averaging 0.946. Section 7 of the Supplementary Material (Thomas and Hannig,
2026b) gives the individual cells. Coverage was close to nominal in every regime: 0.947 in
the heavy regime, 0.942 in the borderline regime and 0.950 in the sparse regime. The regimes
differ by less than one percentage point, and the borderline regime, where a single fit mixes
NB and normal components, is calibrated as well as the two homogeneous regimes. The
flat-prior Bayesian comparator behaved almost identically, averaging 0.946 overall with the
same pattern across regimes. Fit to the same datasets, the two sets of 95% intervals matched
in median width to within 1.2% in every cell and within 0.6% at every sample size above 50
(Section 7 of the Supplementary Material (Thomas and Hannig, 2026b)).
√ Figure 1 displays the fiducial and flat-prior Bayesian distributions on the local scale h =
   n(θ − θ0 ). The two differ slightly at the smallest sample size and become increasingly
similar as n grows, both approaching the normal limit of Theorem 5. Figure 2 compares
empirical and nominal coverage levels, and Figure 3 compares interval lengths.

12




Fig
√ 1: Fiducial (red) and flat-prior Bayesian (blue) distributions on the local scale h =
   n(θ − θ0 ) in the borderline regime, for one simulated dataset at each of n = 20, 100 and
500 (rows). The value n = 20 lies below the coverage grid and is shown to make the small-
sample difference visible. Columns are the intercept, the continuous-covariate coefficient and
ν . The dashed curve is a normal density matched to the fiducial draws in mean and standard
deviation, so it checks shape rather than location or scale. The two distributions differ slightly
at n = 20, most visibly for ν , and are nearly indistinguishable by n = 500.


   5.3. Sensitivity to the Dispersion. Under a partition by the true mean, an observation as-
signed to the normal component when µi ≥ τ has shape at least τ ν , a bound that depends
on the dispersion (Section 2). The simulations above fix ν = 0.05, for which the shape at the
threshold is 25. To assess sensitivity to greater overdispersion, we repeat the heavy and bor-
derline regimes at ν = 0.02 and ν = 0.005, which give shapes of 10 and 2.5 at the threshold.
The sparse regime is omitted because it is calibrated to a fixed shape of 5 and is fit entirely by
the discrete construction at every ν , so the normal approximation whose sensitivity is being
tested never enters. All other settings are unchanged, and the regime intercepts are recali-
brated to hold the target mean counts fixed. In 39 borderline datasets with n ≤ 100, the mean
rule assigned fewer than K + 1 observations to the normal component (too few for the rank
condition of Theorem 2). As in Section 5.4, these are fit entirely by the discrete construction.
   Table 1 reports average empirical coverage of the 95% fiducial intervals across the five pa-
rameters, based on R = 1000 replications per cell, except the ν = 0.05 rows, which reproduce
the R = 2000 main experiment. The Monte Carlo standard error for a coverage probability
near 0.95 is about 0.007 (0.005 for the ν = 0.05 rows). At a fixed ν , the shapes of the normal-
assigned observations differ by regime: in the borderline regime they lie near the threshold,
whereas in the heavy regime their means, and therefore their shapes, are substantially larger.

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                         13




Fig 2: Empirical against nominal coverage for the fiducial (red) and flat-prior Bayesian (blue)
intervals in the borderline regime, for the intercept, the continuous-covariate coefficient and
dispersion parameter ν (columns) at n = 50 and 500 (rows). The dashed diagonal   p     is exact
calibration. The shaded region is a pointwise 95% Monte Carlo band, p ± 1.96 p(1 − p)/R
with R = 2000. Both methods track the diagonal, sitting marginally below it at intermediate
levels at n = 500 by about the width of the band.


   Coverage is close to nominal at ν = 0.02 and ν = 0.05 in both regimes. The lowest cover-
age for any single parameter in these settings is 0.925. At ν = 0.005, coverage in the border-
line regime falls by three to five percentage points, with averages from 0.900 to 0.919 and a
lowest single-parameter coverage of 0.872. The heavy regime is less affected, with averages
from 0.929 to 0.946. In these simulations, coverage is close to nominal when the median NB
shape among normal-assigned observations is about 10 or larger. Across those cells, fewer
than 0.1% of normal-assigned observations have shape below 7, and none below 6. Coverage
deteriorates when the median shape falls to 2.7, where shapes as small as 1.5 are assigned to
the normal component.
   Coverage in the borderline ν = 0.005 cell does not improve with n: the distribution of
assigned shapes does not change as n grows, so the normal branch stays misspecified while
the intervals contract. For the most affected parameter, the fiducial intervals are about 16%
too short at n = 50 and 22% too short at n = 500 relative to the repeated-sampling variability
under the NB model. The coverage failures are split about evenly between the two tails, indi-
cating underestimated uncertainty rather than directional bias. Section 6.2 relates the shapes
assigned to the normal component in the application to these results.

   5.4. Choice of Partition Rule. Assigning each observation by its own realized count, the
most obvious rule, fails badly: intercept coverage falls from about 0.92 at n = 50 to 0.71 at
n = 500 in the borderline regime, with a similar pattern for the dispersion and comparatively
stable slopes (Section 7 of the Supplementary Material (Thomas and Hannig, 2026b)). The
partition must not be formed from the realized response.

14




Fig 3: Distribution of 95% interval lengths for the fiducial (red) and flat-prior Bayesian
(blue) intervals, by regime (rows: sparse, borderline, heavy) and parameter (columns). In
every regime the two methods give intervals of essentially equal length, contracting at the
parametric rate as n grows. In the sparse regime the fiducial intervals are from the discrete
construction.


                                                                                 Sample size n
     Regime        ν        Normal-assigned shape: median (5th pct)      50      100      200      500
                   0.005                    2.7 (2.0)                   0.919    0.917   0.902    0.900
     Borderline    0.02                    10.9 (8.2)                   0.945    0.940   0.938    0.940
                   0.05                    27.3 (20.5)                  0.948    0.942   0.941    0.937
                   0.005                  15.0 (10.7)                   0.946 0.943 0.929 0.943
     Heavy         0.02                   59.8 (42.9)                   0.953 0.950 0.943 0.950
                   0.05                  149.7 (107.2)                  0.950 0.944 0.948 0.947
                                                  TABLE 1
    Average empirical coverage of 95% generalized fiducial intervals across the five parameters, by regime,
 dispersion and sample size. The shape column reports the median and fifth percentile of the NB shape among
observations assigned to the normal component. Coverage is close to nominal except in the borderline regime at
                              ν = 0.005, where the assigned shapes are smallest.


   Assigning by an aggregate estimate instead avoids response-dependent assignment. With
the pooled-rate estimate of the expected count,
                                                n
                                            ti X Yk
                                       bi =
                                       µ             ,
                                            n     tk
                                                         k=1

                HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                               15

the mean rule assigns observation i to the normal component when µ             bi ≥ τ . The shape rule
assigns it when µ  bi νb ≥ ω , where νb is the moment estimator implied by Var(Yi ) = µi (1+ν −1 ):
with m b i the fitted means from a Poisson regression of the counts on the covariates with a
               b = (n − K)−1 P (Yi − m
log ti offset, D                                                       b − 1). The lower-bound shape
                                                       b i and νb = 1/(D
                                               b i )2 /m
                                      i
rule assigns it when µ    bi νb exp(−1.645 sb) ≥ ω , where sb is a bootstrap standard error of the log
estimated shape, so that sampling error in νb can move an observation only toward the exact
NB component. Under every rule, a component that would retain fewer than K + 1 normal-
assigned observations is modeled entirely by the NB distribution, as the rank condition of
Theorem 2 requires.
   To compare the rules when the dispersion varies, as it does across the application’s bins,
we draw ν in each replication from a log-uniform distribution on [0.002, 0.07], a range cov-
ering the fitted dispersions in Section 6.2, and recalibrate the intercept to hold the regime’s
target fixed: the mean count in the heavy and borderline regimes, and the NB shape in the
sparse regime, whose mean therefore varies from about 70 to 2,500 while its shape stays at 5.
Each dataset is analyzed under the oracle shape rule, the mean rule with τ = 500, the shape
rule with ω = 10, and the lower-bound shape rule with ω = 10 and 200 bootstrap resamples,
with R = 1000 paired replications per cell. Entirely NB fits use the discrete construction, fit
once to each dataset and recorded against every rule that assigned nothing to the normal com-
ponent. Of the 48,000 rule–dataset fits, 25,999 assign at least one observation to the normal
component, and the 118 of these that had not converged after a refit (0.45%) are excluded.
Most are heavy-regime oracle fits, whose retention would lower those cells by up to 0.022,
and every other cell moves by less than 0.002 (Section 7 of the Supplementary Material
(Thomas and Hannig, 2026b)). The other 22,001 are entirely NB, and all are included. In the
sparse regime every non-converged hybrid fit is a mean-rule fit, so excluding them does not
account for the mean rule’s shortfall there.
   Table 2 reports average coverage across the five parameters. In the sparse regime every
observation has shape 5, below ω = 10, so the three shape-based rules assign almost nothing
to the normal component and coincide, and these fits are entirely NB. The mean rule instead
assigns nearly half, because a shape of 5 gives a mean above τ = 500 whenever ν ≲ 0.01,
and it under-covers at every sample size. The shortfall falls on the slope coefficients, and only
in the replications where an assignment occurs: their coverage there is about 0.91 at all four
sample sizes, against about 0.95 where nothing is assigned. A large mean does not license
the normal approximation when the shape is small.
   In the heavy regime the mean rule assigns every observation to the normal component, well
above the oracle, but coverage is unaffected, because large means keep the shape far above
the range where the normal approximation fails. In the borderline regime it assigns half again
as many observations as the oracle and under-covers at every sample size, with its lowest
single-parameter coverage falling to 0.897 at n = 500. The shortfall does not diminish with
n, consistent with Section 5.3. The shape rule matches the oracle to within 0.002 in every cell,
and the lower-bound rule to within 0.004 while assigning fewer observations to the normal
component. A partition by the mean is therefore harmless or harmful depending on the shape
it happens to select, whereas a partition by the shape tracks the oracle everywhere. We use
the lower-bound shape rule in the application.

   6. Application: Professional Women’s Soccer. This section describes the data, the fit-
ted model and its partition, the multiplicity adjustment, and the estimated effects.

   6.1. Data and Quantile Cube Construction. We apply the HGFI framework to GPS
tracking data, obtained under Institutional Review Board (IRB) 25-1234, from every match
of one season for a professional women’s soccer team. We kept the sessions in which an ath-
lete played at least 60 minutes of the match, and the athletes with at least three such sessions.

16

                                                                                   Sample size n
           Regime        Partition rule            Normal-assigned         50      100     200     500
                         Oracle shape                   0%                0.954    0.948   0.950   0.955
                         Mean, τ = 500                46–50%              0.940    0.934   0.937   0.939
           Sparse
                         Shape, ω = 10                0–0.5%              0.954    0.948   0.950   0.955
                         Lower-bound shape              0%                0.954    0.948   0.950   0.955
                         Oracle shape                 36–37%              0.944    0.952   0.945   0.948
                         Mean, τ = 500                54–55%              0.927    0.934   0.919   0.917
           Borderline
                         Shape, ω = 10                 37%                0.945    0.951   0.945   0.948
                         Lower-bound shape            26–34%              0.947    0.953   0.946   0.950
                         Oracle shape                84–87%           0.949 0.950 0.943 0.949
                         Mean, τ = 500                 100%           0.947 0.949 0.940 0.946
           Heavy
                         Shape, ω = 10               85–89%           0.949 0.950 0.943 0.951
                         Lower-bound shape           75–83%           0.953 0.950 0.944 0.949
                                                    TABLE 2
Average empirical coverage of 95% generalized fiducial intervals across the five parameters when the dispersion
   varies across replications (ν log-uniform on [0.002, 0.07]), by regime, partition rule and sample size, from
  R = 1000 paired replications per cell with Monte Carlo standard error about 0.007. The normal-assigned
    column gives the range, over sample sizes, of the average fraction of observations assigned to the normal
                                                   component.


                    Quantile (%)               0         20          40           60       80
                    Velocity (m/s)          0.0100     0.3475 0.9721 1.4704            2.5606
                    Acceleration (m/s2 )    0.0010     3.8354 6.0756 8.8336 13.1388
                                                     TABLE 3
      Lower edges of the five velocity and acceleration bins, the empirical quantiles of the pooled first- and
 second-half data across all sessions. The cutoffs are computed from match play alone but applied to the whole
 session, so the bins hold equal time on match play (to within 0.1 percentage points) but not on the analysis set.


This gave 17 athletes, 26 matches and 216 athlete–match sessions. Not every athlete played
in every included match.
   Each raw GPS record corresponds to one athlete in one match and contains ten observa-
tions per second: a timestamp with the athlete’s longitude and latitude. Following Thomas
and Hannig (2026a), each session was converted to a quantile cube with cutoffs computed
from the pooled match-play data of all sessions. Velocity and acceleration were each cut at
their empirical quintiles. The movement angle, the direction of the acceleration relative to
the direction of travel, was measured clockwise from a −41◦ baseline and cut at empirical
angle quartiles, so that the four sectors correspond to forward, right, backward and left, giv-
ing d = 5 × 5 × 4 = 100 movement bins. The response for session i is the vector yi ∈ N100   0
of decisecond counts in each bin, accumulated over the whole session: warm-up, both halves
and cool-down. Table 3 and Figure 4 show the cutoffs.
   The exposure ti is the time spent in prescribed activity in session i: playing time in the
match plus the durations of that session’s warm-up and cool-down. Warm-up and cool-down
together contribute a median of 47.4 minutes (interquartile range 38.9 to 57.1), giving a me-
dian exposure of 136 minutes (range 94 to 195). Exposure varies across athletes and sessions,
since some athletes begin their warm-up earlier or spend longer cooling down.
   The design matrix X ∈ R216×4 has an intercept, standardized age (Age_z, z-scored within
the sample, mean 27.3 years and standard deviation 2.1 years), and indicators for forward and
midfielder, with defender as the reference category. Ages ranged from 22.2 to 33.1 years,
recomputed at each match date, and the position groups were six defenders, four midfielders

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           17




Fig 4: Movement-angle sectors of          Fig 5: Age distribution by position group across
the quantile cube. The four bound-        the 216 athlete–match sessions. Boxes show the in-
aries are the empirical angle quartiles   terquartile range and median, whiskers extend to
(−41.0◦ , 40.5◦ , 138.1◦ , −138.6◦ ),     1.5× the interquartile range, and outliers are indi-
measured clockwise from a forward         vidual points. Forwards span a wider age range than
baseline, and the sectors they define     defenders and midfielders, motivating the inclusion
are the four directional bins (forward,   of both age and position in the design.
right, backward, left).


and seven forwards. Goalkeepers are not in the dataset because their tracking data were not
available. Figure 5 shows the age distribution by position.

    6.2. Model Specification and Partition. We fit the component-specific hybrid model of
Section 2 to the 216 sessions: each of the d = 100 bins has its own βj ∈ R4 and dispersion
νj , for 500 parameters in all. Observations are assigned by the lower-bound shape rule of
Section 5.4. For
             P bin j , the expected count is estimated by a pooled rate scaled by exposure,
bij = ti n−1 k Ykj /tk , and the dispersion νbj by the covariate-adjusted moment estimator.
µ
Because sessions are clustered within athletes, the uncertainty in the estimated shape is as-
sessed by resampling athletes rather than sessions: with sbj the standard deviation of the log
estimated shape over 400 athlete-level bootstrap resamples, observation i is assigned to the
normal component in bin j when
                           bij νbj exp(−1.645 sbj ) ≥ ω,
                           µ                                 ω = 10.
The bootstrap standard errors have a median of 0.16 (range 0.07 to 0.25), so the lower bound
is typically about 0.77 times the estimated shape. Section 5.3 found coverage near nominal
once the median assigned shape reached about 10, so requiring it of every assigned observa-
tion is conservative.
   Under this rule, 13,300 of the 21,600 observation–bin pairs (61.6%) are assigned to the
normal component (Figure 6). Twenty-six bins are modeled by the NB distribution for every
session and are fit by the discrete construction of Section 2.1. Thirty-eight are assigned to the
normal approximation for every session, and 36 are mixed, so the 74 active bins contribute
370 parameters to the results of Sections 3 and 4. Figure 7 displays the partition across
the movement grid. Because Figure 6 places substantial mass near the threshold, we refit
the model at ω = 7 and ω = 15 and compare, for each covariate, the number of bins with
a significant effect under the procedure of Section 6.3. The midfielder count is stable, the
forward count falls at ω = 15, and the age count rises with the threshold, from 13 at ω = 7

18




Fig 6: Distribution of the lower confidence bounds on the estimated NB shape,
bij νbj exp(−1.645 sbj ), across all 216 × 100 = 21,600 observation–bin pairs (log scale). The
µ
dashed line marks the partition threshold ω = 10: 8,295 pairs lie below it and 13,305 at or
above it. After the rank rule of Section 5.4 moves five of the latter to the NB component,
8,300 pairs are assigned to the exact NB component and 13,300 to the normal approxima-
tion.


and 18 at ω = 10 to 21 at ω = 15 (Section 9.2 of the Supplementary Material (Thomas and
Hannig, 2026b)).
    Every active bin has at least 11 normal-assigned rows (the median mixed bin has 163). We
checked the rank conditions of Theorem 2(iii) numerically at fitted values: in all 74 active
bins the design matrix restricted q  to the normal-assigned rows has full column rank K = 4
(smallest singular value of X / nC
                                 (j)
                                         j at least 0.27), and the evaluated structural Jacobian
Jj (θ) has full column rank K + 1 = 5 at the fiducial mean and at 400 fiducial draws per bin.
These checks hold at the fitted parameters, not uniformly over Θ as the theorem assumes.
Under Conditions (A)–(E), the evaluated Gram matrix is positive definite uniformly on a
neighborhood of θ 0 with probability tending to one, as shown in Section 6 of the Supple-
mentary Material (Thomas and Hannig, 2026b). This is what Theorem 5 uses.
    The fitted dispersions vary considerably across the grid, with fiducial medians from 0.0025
to 0.070 (overall median 0.028, interquartile range 0.011 to 0.041), so a common mean
threshold of τ = 500 would have imposed shape thresholds from 1.3 to 35. Under the shape
rule, the fitted NB shape among the 13,300 normal-assigned pairs has a median of 28.7, a
fifth percentile of 14.2 and a minimum of 11.2, so no normal-assigned pair has skewness
above about 0.60.
    Because the GFD factorizes across bins (Proposition 3), each bin is fit independently:
the 74 active bins by Hamiltonian Monte Carlo on the density of Theorem 2 (four chains
of 4,000 draws after 1,000 warmup, all R     b < 1.01), and the 26 entirely discrete bins by the
sampler of Section 2.1, with diagnostics in Section 8 of the Supplementary Material (Thomas
and Hannig, 2026b).

   6.3. Multiple Testing and a Calibration Check. Under the working model each bin is fit
separately, so for a given covariate the 100 per-bin effects are 100 simultaneous inferences
and call for a multiplicity adjustment. The bins are strongly dependent: 64% of the residual

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                         19




Fig 7: Partition of the 100 movement bins under the lower-bound shape rule (ω = 10), on the
velocity × acceleration grid with the four movement angles as triangles within each cell. Bins
are entirely NB (26), entirely normal (38) or mixed across observations (36). The entirely
discrete bins are the highest-acceleration quintile at every velocity below the highest, the
highest-velocity lowest-acceleration cell, and six angle sectors in the lowest-velocity column.
The mixed bins lie mainly along the highest- and lowest-velocity columns and in the low-
acceleration cells at intermediate velocity, surrounding a dense interior assigned entirely to
the normal approximation.


correlations between bin pairs, after regressing the log rates on the covariates, are positive,
and the effective number of independent bins by the method of Li and Ji (2005) is 16 of 100.
The working model does not represent this structure (Section 7.2).
   We pose the problem as one of sign determination, since a directional conclusion is what
each colored bin reports. For each bin–covariate pair we compute the fiducial sign-error prob-
ability
                     FEPjk = min{Pr (βjk > 0 | y), Pr (βjk < 0 | y)},
where Pr (· | y) is probability under the GFD: the fiducial probability of the sign opposite
to the estimated effect (Hannig et al., 2016). Where Theorem 5 applies, each tail probability
is asymptotically a calibrated one-sided p-value, so pjk = 2 FEPjk is asymptotically a cal-
ibrated two-sided p-value. We apply the Benjamini–Hochberg (BH) procedure (Benjamini
and Hochberg, 1995) to the 100 two-sided p-values at level 0.05 and attach the sign of the
fiducial mean to each rejection, which controls the directional false discovery rate (FDR) at
that level given calibrated p-values (Benjamini and Yekutieli, 2005). Theorem 5 supplies that
calibration asymptotically for the active bins under the working model, and Hannig (2013,
Theorem 4.1) for the entirely discrete bins under its assumptions. Neither covers the esti-
mated partition or athlete-level dependence, which the check below addresses. Throughout,
“significant” means significant under this model. The fiducial probabilities are computed di-
rectly from the fiducial draws, with no normal approximation, and Monte Carlo error in the

20

reported counts is small: a bootstrap over the draws gives a standard deviation of at most 0.9
bins, and each chain analyzed separately reproduces the counts to within four bins.
Calibration check. The nominal level presumes 216 independent sessions, but age and po-
sition vary almost entirely between the 17 athletes. We therefore reassigned the athletes’
position labels at random, every session of an athlete carrying its permuted label, refit all 100
bins, and repeated this 100 times. The same was done for age, reassigning athletes’ mean
ages while keeping each session’s within-athlete deviation (Section 9.1 of the Supplemen-
tary Material (Thomas and Hannig, 2026b)). With no position effect present, the procedure
declares a median of 31 forward and 27.5 midfielder bins significant, and with no age effect
a median of 28.5 age bins, against 23, 48 and 18 observed. Significance under the working
model is therefore not calibrated at the athlete level for these covariates: the relevant num-
ber of independent units is 17, not 216. The declared bins of Figure 8 are where the fitted
model places its largest and best-resolved contrasts among these 17 athletes, and Section 6.4
describes the estimated surfaces in those terms.

   6.4. Effects of Age and Position. For each covariate the fitted model yields a bin-specific
effect βjk with a full GFD, summarized by its fiducial mean and a 95% equal-tailed fiducial
interval. Because βjk enters through the log-linear link αij = exp(Xi⊤ βj ), a coefficient βjk
corresponds to a multiplicative change of eβjk in the expected count for bin j per unit change
in covariate k . For example, βjk = 0.10 corresponds to an e0.10 ≈ 1.105, or 10.5%, increase
in expected count. Because the 100 bins form a 5 × 5 × 4 grid over velocity, acceleration and
direction, we display each covariate’s estimated effects as a quantile cube (Figure 8), with
velocity and acceleration quintiles on the axes, the four movement angles as triangles within
each cell, and the bins significant under the working model after BH correction shown in
color.
   Under the working model, at the BH-corrected level, the standardized age effect is sig-
nificant in 18 of the 100 bins, the forward contrast (relative to defenders) in 23, and the
midfielder contrast in 48. The clearest feature of the estimated surfaces is the difference in
magnitude between age and position. The estimated age effects are modest, with |βjk | < 0.09
throughout the grid, the largest corresponding to an 8.5% change in expected count, whereas
the estimated position contrasts reach |βjk | ≈ 0.29 (midfielder, highest-velocity bins), more
than three times as large. In the fitted model, then, age is associated with a comparatively
fine-grained redistribution of movement intensity, and position with substantially larger dif-
ferences in the movement distribution.
   The estimated age surface follows an acceleration gradient. All six declared bins with
positive estimated age effects lie in the highest acceleration quintile, across the upper velocity
range (βjk up to 0.08), while all 12 with negative estimates lie at lower acceleration, most at
intermediate velocity (βjk as low as −0.07). Taken at face value, the fitted model places more
of an older athlete’s session time in the most demanding acceleration bins and less at lower
acceleration, at comparable velocities. The estimated position contrasts are concentrated at
the velocity extremes and show a more complex acceleration-dependent structure. Relative
to defenders, the estimated midfielder contrast is positive in both the lowest- and the highest-
velocity bins, largest in the highest-velocity bins (βjk ≈ 0.14 to 0.29) and smaller in the
lowest-velocity bins (βjk up to 0.21), with a band of negative estimates confined to the two
highest acceleration quintiles (Q4 and Q5) at low-to-mid velocity (βjk as low as −0.24). The
estimated forward contrast shows the same positive low- and high-velocity pattern (βjk up
to 0.14), together with a weaker band of negative estimates across the mid-velocity range
at intermediate acceleration (βjk as low as −0.09). Section 7.1 discusses the soccer-tactical
interpretation of these patterns and the comparison with existing studies.

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           21




                                            (a) Age




        (b) Midfielder vs. Defender                            (c) Forward vs. Defender

Fig 8: Fiducial mean covariate effects by movement bin from the application model, dis-
played as quantile cubes (velocity × acceleration quintiles, with the four movement angles
as triangles within each cell). Bins whose effect is significant under the working model at
directional FDR 0.05 are shown in color, and bins with no sign call are greyed. Section 6.3
shows that this criterion is not calibrated at the athlete level, so color marks where the fitted
model resolves its largest contrasts among the 17 athletes, not where an effect is established.


   6.5. A Smooth Basis-Function Extension. The per-bin model of Section 6.2 estimates
each covariate effect βjk independently across the 100 movement bins, ignoring the smooth
geometric structure of the velocity–acceleration–angle grid. We therefore consider an exten-
sion that borrows strength across neighboring bins by expressing the covariate effects as a
smooth function of a bin’s grid coordinates.
   With rij the NB shape of Section 2, so that µij = rij /νj , we place the smooth structure on
the linear predictor,
                                      
                                      rij
(1)                              log        = αj + X̃i⊤ γ ϕj ,
                                      ti

22

          Variant    Basis      Dispersion                  Parameter count                 Total
            1       M =5      bin-specific νj          2d + (K − 1)M = 200 + 15               215
            2       M =7      bin-specific νj          2d + (K − 1)M = 200 + 21               221
            3       M =5         smooth ν        d + (K − 1)M + M + 1 = 100 + 15 + 6          121
            4       M =7         smooth ν        d + (K − 1)M + M + 1 = 100 + 21 + 8          129
                                                  TABLE 4
 Basis-function model variants, with parameter counts for d = 100 movement bins and K − 1 = 3 covariates
 (standardized age, forward and midfielder indicators). The smooth-dispersion variants replace the d = 100
                      bin-specific dispersion parameters with M + 1 basis coefficients.


where αj is a free bin-specific intercept, X̃i ∈ RK−1 collects the non-intercept covariates
(K − 1 = 3 here, since αj absorbs the intercept), ϕj ∈ RM is a fixed vector of basis functions
evaluated at the grid coordinates of bin j , and γ ∈ R(K−1)×M is a shared coefficient matrix.
Equivalently, the effect of covariate k in bin j is
                                                  M
                                                  X
                                          βjk =         γkm ϕjm ,
                                                  m=1

so the covariate effects vary smoothly over the movement grid rather than being 100 unre-
stricted bin-specific coefficients. Because νj does not depend on the covariates, the induced
log mean rate is log(µij /ti ) = αj − log νj + X̃i⊤ γ ϕj , so βjk keeps the multiplicative inter-
pretation of Section 6.4.
Basis functions. Let vj , aj ∈ {1, . . . , 5} denote the velocity and acceleration quintiles of
bin j , centered as vjc = vj − 3 and acj = aj − 3, and let dLR        F B ∈ {−1, 0, 1} encode the
                                                                 j , dj
four movement directions (left/right and forward/backward). We consider a linear basis ϕj =
              j , dj , vj aj ) with M = 5, and a quadratic extension adding (vj ) and (aj ) with
(vjc , acj , dLR   FB   c c                                                    c 2        c 2

M = 7. The basis columns are scaled to comparable magnitude to improve conditioning. The
dispersion is modeled either as bin-specific (νj , as before) or as a smooth function of the same
basis, log νj = δ0 + ϕ⊤  j δ , giving the four variants of Table 4.

Fiducial density. Because the coefficient matrix γ is shared across bins, the structural-
equation Jacobian is no longer block diagonal across bins as in Proposition 3. It couples all
bins through γ , and the Jacobian factor is the determinant of the Gram matrix JC⊤ JC formed
from the parameter directions that appear in the continuous structural equations. Those direc-
tions are γ , which enters the continuous row of every normal-assigned observation, together
with the intercepts and dispersions of the bins that have at least one normal-assigned ob-
servation. The intercept and dispersion of each of the 26 entirely discrete bins appear in no
continuous row and, following the active-component convention of Section 3, are excluded
from the Jacobian. They enter the fiducial density through the NB likelihood alone, without
the correction Eθ [vU (θ)] of Lemma 1. This is the flat-prior treatment of those bins, and the
comparison in Section 8 of the Supplementary Material (Thomas and Hannig, 2026b) shows
that the omitted correction moves their fiducial means by about 0.02 posterior standard devi-
ations on average, and by at most 0.07 in any bin. The total parameter dimension ranges from
121 to 221 across the variants of Table 4. For the preferred variant it is 221, of which 169
enter the Jacobian. The model in (1) is thus a lower-dimensional constrained extension of
the component-specific hybrid model, and the mixed discrete–continuous argument of The-
orem 2 motivates the same likelihood-times-Jacobian construction for its active parameters,
with a dense rather than block-diagonal Gram matrix. The BvM verification of Section 4,
however, covers only the component-specific parameterization (Section 7.2).

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           23

Fitting and model selection. The basis models use the same observation-level partition as
the per-bin model of Section 6.2: an observation of a bin contributes a normal density and
a Jacobian row when it is assigned to the normal component, and an NB mass otherwise.
All four variants were fit by Hamiltonian Monte Carlo with identical settings and converged
(Rb ≤ 1.013, no divergent transitions). The quadratic basis (M = 7) is necessary. The linear
basis (M = 5) systematically over-smooths the position contrasts, shrinking effects below
the per-bin 95% interval in 17 to 19 (forward) and 34 to 35 (midfielder) bins, whereas the
quadratic basis reduces this to at most one. The age surface is smoother to begin with, with
at most three bins shrunk below the interval under the linear basis and at most two under the
quadratic basis. The dispersion model has little effect on the mean effects: the bin-specific and
smooth-dispersion surfaces agree with correlations of 0.95 to 1.00 across covariates under the
quadratic basis, and 0.87 to 1.00 under the linear basis. The smooth dispersion is, however,
a poor summary of the bin-specific estimates themselves, correlating 0.70 with the per-bin
dispersions under the quadratic basis against 1.00 for the bin-specific parameterization. We
therefore adopt variant 2 (quadratic basis, bin-specific dispersion).
Comparison with the per-bin model. Relative to the independent per-bin fits of Section 6.4,
the basis model yields substantially narrower intervals. The median 95% interval width
is roughly 0.27 times the corresponding per-bin width for every covariate, reflecting the
smoothness constraint imposed across the grid. The two estimated surfaces are highly cor-
related for the midfielder contrast (0.92) and age (0.84), and less strongly for the forward
contrast (0.62). The proportion of basis fiducial means falling within the per-bin 95% in-
tervals is 93% for age, 83% for midfielders and 75% for forwards. Where the two models
disagree, the pattern is consistent with smoothing: the basis surface rarely falls below the
per-bin lower bound (two bins for age, none for midfielders and one for forwards) but more
often exceeds the upper bound (5, 17 and 24 bins, respectively).
   The colored-bin counts are not directly comparable across the two analyses. Figure 8 uses
directional BH adjustment across the component-specific per-bin effects, whereas Figure 9
uses simultaneous fiducial bands across the basis-function surface, reflecting joint uncertainty
in that surface. The comparisons above concern the fitted surfaces and intervals themselves
and do not depend on either significance rule.

   7. Discussion. We have developed a HGFI framework for multivariate count data in
which each observation is partitioned into components with small NB shape, modeled ex-
actly through a NB structural equation, and components with large shape, modeled through
a normal approximation with the same mean and variance. The generalized fiducial den-
sity factors into the working likelihood and a Jacobian generated entirely by the continuous
structural equations, block diagonal across components, and the discrete construction of Sec-
tion 2.1 handles components that are NB for every observation. The simulation study found
empirical coverage close to nominal across the discrete, mixed and continuous regimes, and it
showed that the partition must not be formed from the realized response and should be based
on the NB shape rather than the conditional mean: when the dispersion varies, a partition by
an estimated mean under-covers in both the sparse and mixed regimes, whereas a partition
by an estimated shape matches the oracle. The same structure, discrete components enter-
ing through the likelihood alone and continuous components also generating the geometry,
applies to other settings that allocate constrained counts across components, including micro-
biome, genomic and ecological studies (Lindén and Mäntyniemi, 2011; Anders and Huber,
2010; Chen and Li, 2013; Combettes and Müller, 2021; de Valpine and Harmon-Threatt,
2013).
   Fiducial and flat-prior Bayesian intervals are essentially indistinguishable in length and
calibration once n is moderate, as Theorem 5 predicts. For the entirely discrete bins the dif-
ference is about 0.02 posterior standard deviations (Section 8 of the Supplementary Material

24




                                            (a) Age




        (b) Midfielder vs. Defender                           (c) Forward vs. Defender
                                                         P
Fig 9: Each panel shows the fiducial mean effect βjk = m γkm ϕjm for one covariate on the
velocity × acceleration grid, with the four movement-angle sectors shown as triangles within
each cell. Colors indicate the sign of effects whose 95% simultaneous fiducial bands under
the working-independence model exclude zero. Uncolored bins have bands that include zero.
These bands inherit the calibration limitation of Section 6.3. The bands are constructed from
the joint fiducial draws for each covariate surface using the maximum absolute studentized
deviation across all 100 bins. Their critical values range from 3.16 to 3.20, compared with
the pointwise value of 1.96. Position contrasts are relative to defenders, and the two position
panels share a common color scale.


(Thomas and Hannig, 2026b)). The construction’s contribution is a default rather than a dif-
ferent answer: the Jacobian is derived from the structural equations rather than chosen, and it
agrees with the flat prior to first order without an argument for that prior.

   7.1. Interpretation of the Application. Section 6.3 showed that the estimated surfaces
cannot be distinguished from label noise at the athlete level, so what follows is interpretation
of the fitted patterns, not a claim that they are established. Two stand out.

               HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                           25

   The age effect connects our analysis to the literature on athletic aging curves, which re-
lates age to average performance outcomes and traces a rise to a peak followed by decline
(Fair, 2008; Bradbury, 2009; Page, Barney and McGuire, 2013), with the peak in soccer at
roughly 25 to 27 years (Dendir, 2016). Our model asks instead whether age reshapes how
an athlete moves, holding position and exposure fixed, not only how well they perform. The
acceleration gradient of Section 6.4 speaks to that question, but our design is cross-sectional
across athletes rather than longitudinal within athletes, and age is confounded with role, se-
lection and survivorship in a single-season roster. The gradient is therefore consistent with,
but cannot establish, a within-athlete aging effect, and may instead reflect experience-driven
role selection. Separating these explanations would require multi-season, within-athlete data,
which also motivates the athlete-level random-effects extension of Section 7.3.
   The midfielder pattern of Section 6.4, with more time at both velocity extremes and less
in the highest-acceleration bins at low-to-mid velocity, may reflect a role that combines sus-
tained low-speed possession and positional play with high-speed transitions while involving
fewer maximal-acceleration bursts than defenders (Griffin et al., 2021; Panduro et al., 2022).
The forward pattern is consistent with an intensity profile that alternates sprinting with lower-
speed holding phases. These are interpretations of contrasts against a defender baseline, not
established tactical facts, and they concern the distribution of movement rather than the ag-
gregate distance and high-speed-running totals of prior work (Datson et al., 2017; Panduro
et al., 2022). Distributional changes of this kind may inform athlete monitoring and individ-
ualized training (Bourdon et al., 2017; Snyder, Maung-Maung and Whitacre, 2024; Thomas
and Hannig, 2026a) in women’s soccer, which remains underrepresented in this literature
(Ferraz et al., 2023).
   The two model formulations answer complementary questions. By borrowing strength
across neighboring bins, the smooth basis-function model yields substantially narrower in-
tervals under its smoothness constraint and provides a useful summary of broad positional
structure. The independent per-bin model remains preferable when localized effects are of
interest, including the band of negative effects at mid-range velocities that the basis-function
model attenuates. Reporting both helps avoid treating either the smoothed surface or the
noisier per-bin map as the single definitive representation.

    7.2. Limitations. The primary limitation is the independence assumption of the working
model. The GFD and the BvM theorem are established for the conditionally independent
hybrid model, in which the component responses are independent given the design and parti-
tion. The soccer counts, however, satisfy a fixed-sum constraint: each athlete–match session
allocates every decisecond of the observation window across the 100 bins, so conditional on
the window length each row of the conditional covariance matrix sums to zero. The working
model does not represent this cross-component dependence, our theory does not establish
robustness to it, and the application must accordingly be read as a working-model analy-
sis rather than as inference under a specified compositional probability model. The most
direct way to assess the cost of the approximation is to generate data with the relevant cross-
component dependence and compare the empirical coverage of the working-model fiducial
intervals with their nominal level (Section 7.3).
    A second departure concerns dependence across observations. The 216 sessions come
from only 17 athletes and 26 matches: an athlete’s movement profile is correlated across
their own sessions, and match conditions are shared within a match. This matters most for
the covariates that vary mainly between athletes rather than within them, age and position, for
which the reported intervals should be read as descriptive rather than as calibrated frequen-
tist statements. The permutation check of Section 6.3 quantifies this. A procedure calibrated
at the athlete level would need either athlete-level random effects (Section 7.3) or a refer-
ence distribution built from athlete-level resampling. Elite-athlete tracking studies often have

26

this structure, with many high-frequency sensor observations but few independent athletes,
teams or sessions, so finite-sample calibration remains a practical concern even where the
asymptotic theory provides a formal justification.
   Three limitations concern the scope of the theory. The first is the misspecification of the
normal branch under the NB data-generating process: the discrepancy between the working-
model information and the repeated-sampling variance is of order 1/rij and does not vanish
in n, so the routing threshold, not the sample size, controls calibration. Theorem 5 is there-
fore a statement about the working model, and Section 5.3 shows what happens when the
threshold is too low. The second is the plug-in partition of Sections 2 and 6.2: the asymptotic
results are stated for the oracle partition, and a formal treatment of the estimated one remains
open. One route would replace the hard threshold by a smooth transition between the two rep-
resentations, making the working likelihood a continuous function of the estimated partition
and avoiding the discontinuous assignments that complicate the asymptotic argument. Within
the GFI framework this requires a structural-equation formulation of the transition, since the
Jacobian is generated by the continuous structural equations rather than by the likelihood
alone.
   The third is the basis-function extension, which couples the bins through a shared coef-
ficient matrix and so falls outside the block-diagonal structure of Proposition 3. As noted
in Section 6.5, the mixed discrete–continuous argument of Theorem 2 motivates the same
likelihood-times-Jacobian construction there, but the asymptotic conditions of Section 4 were
verified only for the component-specific parameterization. The same extension would let the
intercept and dispersion of an entirely discrete bin in the coupled model be handled by the
discrete construction rather than the likelihood alone. The representation of Lemma 1 ex-
tends to parameters pinned only by discrete constraints once the remaining parameters are
fixed, and at fixed dispersion the consistent set for a bin’s intercept is an interval, the one-
dimensional case of the polytope in the per-bin construction, so the computation is cheap.
The corresponding density, however, has not been derived.
   A last limitation is computational. The discrete construction costs about three orders of
magnitude more than the corresponding Stan fit. The simulation study and the athlete-level
permutation check use it for every entirely discrete fit, the latter with shorter chains (Sec-
tion 9.1 of the Supplementary Material (Thomas and Hannig, 2026b)).

    7.3. Extensions and Future Directions. A central next step is to relax the working
model’s independence assumption. Athlete-tracking data exhibit several forms of depen-
dence: the movement bins are compositionally dependent because every decisecond of an
observation window is allocated to one bin, observations from the same athlete are corre-
lated across sessions, and adjacent time segments may be temporally dependent. Work on
GFI for linear mixed models provides a precedent for hierarchical structure (Cisewski and
Hannig, 2012), but extending these ideas to discrete, overdispersed count data is an open
problem. Natural next steps are hybrid NB models with athlete- and session-level random
effects (Martin et al., 2019; Ma, Dunton and Hedeker, 2025), explicit temporal dependence
across adjacent time segments, a compositional construction that imposes the fixed-sum con-
straint directly, and a high-dimensional regime in which the number of components grows
with the sample size.
    The hybrid construction itself suggests two further extensions. First, scalable and dis-
tributed computation for GFI (Lai, Hannig and Lee, 2021; Du et al., 2025) could support
fits with more components and observations than the componentwise scheme used here ac-
commodates. Second, because Theorem 2 depends on the discrete components only through
the working likelihood, the construction may be adapted to other discrete families, including
zero-inflated or hurdle components (Mullahy, 1986; Lambert, 1992; Risso et al., 2018; Feng,
2021), provided the continuous structural equations retain full column rank. This suggests
applications to count data with excess zeros or latent subpopulations.

                  HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                                        27

   Acknowledgments. The authors would like to extend their sincere thanks to the pro-
fessional women’s soccer team, coaching staff, and support personnel who facilitate data
collection and generously share their time and expertise.

  Funding. The work was supported in part by the National Science Foundation under
Grant Nos. DMS-2210337 and DMS-2515303, and by the United States–Israel Binational
Science Foundation (BSF), Jerusalem, under Grant No. 2024055.

                                   SUPPLEMENTARY MATERIAL
   Supplementary Material for “Generalized Fiducial Inference for Hybrid Discrete–
Continuous Count Data: Theory and Application”
Contains the distributional derivations for the NB working model; the score, Hessian, and
Fisher information for the hybrid model; the proofs of Theorem 2, Proposition 3, Lemma 4,
and Theorem 5, including verification of the five regularity conditions of Borgert and Hannig
(2026); the full coverage results of the simulation study; the proof of Lemma 1 together
with the sampler for the discrete generalized fiducial distribution, its validation against exact
draws, its comparison with the flat-prior posterior, and the diagnostics for the application’s
entirely discrete bins; and the athlete-level permutation check and threshold sensitivity for
the application.
   Code for the simulation study
Stan models and Python scripts for the simulation study of Section 5, with the result files from
which its tables and figures are rebuilt, together with the sampler for the discrete generalized
fiducial distribution of Section 2.1, the single-site Gibbs sampler, and the exact rejection ref-
erence used to validate them (Section 8 of the Supplementary Material (Thomas and Hannig,
2026b)). The GPS tracking data analyzed in Section 6 were collected under IRB 25-1234
subject to a data-sharing agreement that does not permit redistribution, so neither those data
nor the application-specific code are included.

                                              REFERENCES
A ITCHISON , J. (1982). The Statistical Analysis of Compositional Data. Journal of the Royal Statistical Society:
   Series B (Methodological) 44 139–177.
A NDERS , S. and H UBER , W. (2010). Differential Expression Analysis for Sequence Count Data. Genome Biology
   11 R106. https://doi.org/10.1186/gb-2010-11-10-r106
B ENJAMINI , Y. and H OCHBERG , Y. (1995). Controlling the False Discovery Rate: A Practical and Powerful
   Approach to Multiple Testing. Journal of the Royal Statistical Society: Series B (Methodological) 57 289–
   300.
B ENJAMINI , Y. and Y EKUTIELI , D. (2005). False Discovery Rate–Adjusted Multiple Confidence
   Intervals for Selected Parameters. Journal of the American Statistical Association 100 71–81.
   https://doi.org/10.1198/016214504000001907
B ORGERT, J. E. and H ANNIG , J. (2026). A Bernstein–von Mises Theorem for Generalized Fiducial Distributions.
   Bayesian Analysis. Advance publication. https://doi.org/10.1214/26-BA1618
B OURDON , P. C., C ARDINALE , M., M URRAY, A., G ASTIN , P., K ELLMANN , M., VARLEY, M. C., G AB -
   BETT, T. J., C OUTTS , A. J., B URGESS , D. J., G REGSON , W. and C ABLE , N. T. (2017). Monitoring Athlete
   Training Loads: Consensus Statement. International Journal of Sports Physiology and Performance 12 S2-
   161–S2-170. https://doi.org/10.1123/ijspp.2017-0208
B RADBURY, J. C. (2009). Peak Athletic Performance and Ageing: Evidence from Baseball. Journal of Sports
   Sciences 27 599–610. https://doi.org/10.1080/02640410802691348
C AMERON , A. C. and T RIVEDI , P. K. (2013). Regression Analysis of Count Data, 2 ed. Cambridge University
   Press, Cambridge.
C HEN , J. and L I , H. (2013). Variable Selection for Sparse Dirichlet-Multinomial Regression with an Applica-
   tion to Microbiome Data Analysis. The Annals of Applied Statistics 7 418–442. https://doi.org/10.1214/12-
   AOAS592

28

C ISEWSKI , J. and H ANNIG , J. (2012). Generalized Fiducial Inference for Normal Linear Mixed Models. The
     Annals of Statistics 40 2102–2127. https://doi.org/10.1214/12-AOS1030
C OMBETTES , P. L. and M ÜLLER , C. L. (2021). Regression Models for Compositional Data: General Log-
     Contrast Formulations, Proximal Optimization, and Microbiome Data Applications. Statistics in Biosciences
     13 217–242. https://doi.org/10.1007/s12561-020-09283-2
DATSON , N., D RUST, B., W ESTON , M., JARMAN , I. H., L ISBOA , P. J. and G REGSON , W. (2017). Match
     Physical Performance of Elite Female Soccer Players During International Competition. Journal of Strength
     and Conditioning Research 31 2379–2387. https://doi.org/10.1519/JSC.0000000000001575
DE VALPINE , P. and H ARMON -T HREATT, A. N. (2013). General Models for Resource Use or Other
     Compositional Count Data Using the Dirichlet-Multinomial Distribution. Ecology 94 2678–2687.
     https://doi.org/10.1890/12-0416.1
D ENDIR , S. (2016). When Do Soccer Players Peak? A Note. Journal of Sports Analytics 2 89–105.
     https://doi.org/10.3233/jsa-160021
D U , W., H ANNIG , J., L EE , T. C. M., S U , Y. and Z HANG , C. (2025). AutoGFI: Streamlined Generalized Fiducial
     Inference for Modern Inference Problems in Models with Additive Errors. Journal of Computational and
     Graphical Statistics 34 1214–1225. https://doi.org/10.1080/10618600.2024.2441165
FAIR , R. C. (2008). Estimated Age Effects in Baseball. Journal of Quantitative Analysis in Sports 4.
     https://doi.org/10.2202/1559-0410.1074
F ENG , C. X. (2021). A Comparison of Zero-Inflated and Hurdle Models for Modeling Zero-Inflated Count Data.
     Journal of Statistical Distributions and Applications 8 8. https://doi.org/10.1186/s40488-021-00121-4
F ERRAZ , A., D UARTE -M ENDES , P., S ARMENTO , H., VALENTE -D OS -S ANTOS , J. and T RAVASSOS , B.
     (2023). Tracking Devices and Physical Performance Analysis in Team Sports: A Comprehensive Frame-
     work for Research—Trends and Future Directions. Frontiers in Sports and Active Living 5 1284086.
     https://doi.org/10.3389/fspor.2023.1284086
G RIFFIN , J., N EWANS , T., H ORAN , S., K EOGH , J., A NDREATTA , M. and M INAHAN , C. (2021). Acceleration
     and High-Speed Running Profiles of Women’s International and Domestic Football Matches. Frontiers in
     Sports and Active Living 3 604605. https://doi.org/10.3389/fspor.2021.604605
H ANNIG , J. (2009). On Generalized Fiducial Inference. Statistica Sinica 19 491–544.
H ANNIG , J. (2013). Generalized Fiducial Inference via Discretization. Statistica Sinica 23 489–514.
H ANNIG , J., I YER , H. K. and WANG , C. M. (2007). Fiducial Approach to Uncertainty Assessment Accounting
     for Error Due to Instrument Resolution. Metrologia 44 476–483. https://doi.org/10.1088/0026-1394/44/6/006
H ANNIG , J., I YER , H., L AI , R. C. S. and L EE , T. C. M. (2016). Generalized Fiducial Infer-
     ence: A Review and New Results. Journal of the American Statistical Association 111 1346–1361.
     https://doi.org/10.1080/01621459.2016.1165102
H ILBE , J. M. (2011). Negative Binomial Regression, 2 ed. Cambridge University Press, Cambridge.
     https://doi.org/10.1017/CBO9780511973420
H ILBE , J. M. (2017). The Statistical Analysis of Count Data. Cultura y Educación 29 409–460.
     https://doi.org/10.1080/11356405.2017.1368162
L AI , R. C. S., H ANNIG , J. and L EE , T. C. M. (2021). Method G: Uncertainty Quantification for Distributed
     Data Problems Using Generalized Fiducial Inference. Journal of Computational and Graphical Statistics 30
     934–945. https://doi.org/10.1080/10618600.2021.1923514
L AMBERT, D. (1992). Zero-Inflated Poisson Regression, with an Application to Defects in Manufacturing. Tech-
     nometrics 34 1–14. https://doi.org/10.2307/1269547
L I , J. and J I , L. (2005). Adjusting Multiple Testing in Multilocus Analyses Using the Eigenvalues of a Correlation
     Matrix. Heredity 95 221–227. https://doi.org/10.1038/sj.hdy.6800717
L INDÉN , A. and M ÄNTYNIEMI , S. (2011). Using the Negative Binomial Distribution to Model Overdispersion
     in Ecological Count Data. Ecology 92 1414–1421. https://doi.org/10.1890/10-1831.1
M A , Q., D UNTON , G. F. and H EDEKER , D. (2025). Negative Binomial Mixed Effects Location-Scale Models
     for Intensive Longitudinal Count-Type Physical Activity Data Provided by Wearable Devices. Biometrics 81
     ujaf099. https://doi.org/10.1093/biomtc/ujaf099
M ARTIN , I., U H , H.-W., S UPALI , T., M ITREVA , M. and H OUWING -D UISTERMAAT, J. J. (2019). The Mixed
     Model for the Analysis of a Repeated-Measurement Multivariate Count Data. Statistics in Medicine 38 2248–
     2268. https://doi.org/10.1002/sim.8101
M ULLAHY, J. (1986). Specification and Testing of Some Modified Count Data Models. Journal of Econometrics
     33 341–365. https://doi.org/10.1016/0304-4076(86)90002-3
M URPH , A. C., H ANNIG , J. and W ILLIAMS , J. P. (2023). Introduction to Generalized Fiducial Inference. Also
     published in Handbook of Bayesian, Fiducial, and Frequentist Inference, CRC Press, 2024, pp. 276–299,
     doi:10.1201/9780429341731-13.

                 HYBRID GENERALIZED FIDUCIAL INFERENCE FOR COUNT DATA                                     29

PAGE , G. L., BARNEY, B. J. and M C G UIRE , A. T. (2013). Effect of Position, Usage Rate, and Per Game
   Minutes Played on NBA Player Production Curves. Journal of Quantitative Analysis in Sports 9 337–345.
   https://doi.org/10.1515/jqas-2012-0023
PANDURO , J., E RMIDIS , G., RØDDIK , L., V IGH -L ARSEN , J. F., M ADSEN , E. E., L ARSEN , M. N., P ET-
   TERSEN , S. A., K RUSTRUP, P. and R ANDERS , M. B. (2022). Physical Performance and Loading for Six
   Playing Positions in Elite Female Football: Full-Game, End-Game, and Peak Periods. Scandinavian Journal
   of Medicine & Science in Sports 32 115–126. https://doi.org/10.1111/sms.13877
R ISSO , D., P ERRAUDEAU , F., G RIBKOVA , S., D UDOIT, S. and V ERT, J.-P. (2018). A General and Flex-
   ible Method for Signal Extraction from Single-Cell RNA-Seq Data. Nature Communications 9 284.
   https://doi.org/10.1038/s41467-017-02554-5
S NYDER , B. J., M AUNG -M AUNG , C. and W HITACRE , C. (2024). Indicators of Fatigue During a Soccer
   Match Simulation Using GPS-Derived Workload Values: Which Metrics Are Most Useful? Sports 12 9.
   https://doi.org/10.3390/sports12010009
T HOMAS , K. L. and H ANNIG , J. (2026a). Movement Dynamics in Elite Female Soccer Athletes: The Quantile
   Cube Approach. Journal of Quantitative Analysis in Sports 22 245–262. https://doi.org/10.1515/jqas-2025-
   0014
T HOMAS , K. L. and H ANNIG , J. (2026b). Supplement to “Generalized Fiducial Inference for Hybrid Discrete–
   Continuous Count Data: Theory and Application”. Supplementary material.
VARIN , C., R EID , N. and F IRTH , D. (2011). An Overview of Composite Likelihood Methods. Statistica Sinica
   21 5–42.

Submitted to the Annals of Applied Statistics




          SUPPLEMENTARY MATERIAL FOR “GENERALIZED FIDUCIAL
        INFERENCE FOR HYBRID DISCRETE–CONTINUOUS COUNT DATA:
                      THEORY AND APPLICATION”

                                          B Y K ENDALL T HOMAS1 AND JAN H ANNIG1
     1 Department of Statistics and Operations Research, University of North Carolina at Chapel Hill, Chapel Hill, NC, US




   Throughout, section, theorem, table and figure numbers refer to the main paper unless
stated otherwise. Numbered items of this supplement are cited as “Section k of this supple-
ment,” “Table k of this supplement,” and so on.

     1. Distributional Derivations.

     Poisson–Gamma Mixture Yields a Negative Binomial. Consider the hierarchical model
                                          Y | λ ∼ Poisson(λ),                λ ∼ Gamma(αt, ν),
where the Gamma distribution is parameterized with shape αt > 0 and rate ν > 0, with prob-
ability mass function (PMF) and probability density function (PDF)
                                                λy e−λ                                  ν αt αt−1 −νλ
                 P(Y = y | λ) =                        ,   y ∈ N0 ,          f (λ) =         λ   e    ,   λ>0
                                                  y!                                   Γ(αt)
(Fisher, 1941). The marginal PMF of Y is obtained by integrating out λ:
                                 ∫︂ ∞
                     P(Y = y) =       P(Y = y | λ) f (λ) dλ
                                                            0
                                                                      ∫︂ ∞
                                                              ν αt
                                                       =                     λy+αt−1 e−(ν+1)λ dλ.
                                                           y! Γ(αt)    0
Recognizing
        ∫︁ ∞ the integral as a Gamma function (Keener, 2010, p. 21) with the standard scaling
identity 0 λs−1 e−ρλ dλ = Γ(s)/ρs , with s = y + αt and ρ = ν + 1, gives
                                             (︃      )︃αt (︃      )︃y
                                   Γ(y + αt)     ν             1
                       P(Y = y) =                                     .
                                    y! Γ(αt) ν + 1           ν +1
This is the negative binomial (NB) PMF with shape parameter r = αt and success probability
ν/(ν + 1):
                            (︃        )︃ (︃      )︃r (︃      )︃y
                               y+r−1          ν           1
                P(Y = y) =                                       ,  y ∈ N0 ,
                                 y          ν +1        ν +1
where, for potentially noninteger r > 0,
                              (︃         )︃
                                 y+r−1           Γ(y + r)
                                            :=              .
                                     y         Γ(r)Γ(y + 1)
This matches the parameterization adopted in Section 2.




                                                                       1

2

   Mean and Variance. Using the law of total expectation (Casella and Berger, 2002, The-
orem 4.4.3) and variance (Casella and Berger, 2002, Theorem 4.4.7),
                                                      αt
                      E[Y ] = Eλ [E[Y | λ]] = Eλ [λ] = ,
                                                      ν
                   Var(Y ) = Eλ [Var(Y | λ)] + Varλ (E[Y | λ])
                                                  αt αt αt(ν + 1)
                                = Eλ [λ] + Varλ [λ] =+ 2=              ,
                                                   ν    ν       ν2
where the Gamma mean and variance follow from Casella and Berger (2002, p. 624) with
shape αt and scale β = 1/ν , giving Eλ [λ] = αt · β = αt/ν and Varλ (λ) = αt · β 2 = αt/ν 2 .
The NB variance satisfies Var(Y ) = E[Y ] (1 + 1/ν), implying overdispersion relative to the
Poisson model.

   Skewness. The Poisson–Gamma
                     [︁       ]︁       mixture gives the moment generating function of Y di-
                           s
rectly: MY (s) = Eλ eλ(e −1) = Mλ (es − 1), using the Poisson and Gamma moment gener-
ating functions (Casella and Berger, 2002, pp. 622, 624), with Mλ (u) = {ν/(ν − u)}αt for
u < ν . The cumulant generating function is therefore KY (s) = −αt log{1 − (es − 1)/ν},
and differentiating three times at s = 0 gives the cumulants
                        αt            αt(ν + 1)            αt(ν + 1)(ν + 2)
                 κ1 = ,          κ2 =      2
                                                ,     κ3 =                  ,
                        ν                ν                       ν3
the first two of which agree with the mean and variance above. With r = αt, the skewness is
                           κ3 r(ν + 1)(ν + 2)/ν 3       ν +2
                        3/2
                            =              2 }3/2
                                                  =               ,
                       κ2      {r(ν + 1)/ν          {r(ν + 1)}1/2
the expression used in Section 2. As ν → 0 it tends to 2/r1/2 , and as ν → ∞ with r = µν it
tends to µ−1/2 , the Poisson value.

   2. Score, Hessian, and Fisher Information for the Hybrid Model. This section de-
rives the score, Hessian, and Fisher information for the hybrid working model. Condi-
tions (A)–(E) referenced throughout are those of Section 4.1. The working likelihood fac-
torizes into discrete and continuous parts, L(y | θ) = LD (yD | θ)LC (yC | θ), where αij =
exp(Xi⊤ βj ) and rij = αij ti . The NB factor is
                           n ∏︂
                          ∏︂                            (︃      )︃αij ti (︃        )︃yij
                                      Γ(yij + αij ti )     νj                 1
           LD (yD | θ) =                                                                 ,
                                    Γ(yij + 1)Γ(αij ti ) 1 + νj             1 + νj
                            i=1 j∈Di
and the normal factor is
                                        n ∏︂
                                                           {︄                }︄
                                       ∏︂        1      (yij − µij )2
                  LC (yC | θ) =          √︂       exp −        2                  .
                                i=1 j∈Ci
                                               2
                                            2πσij           2σij

Dropping terms that do not depend on θ , including − log Γ(yij + 1) for the NB contributions
and − 12 log(2π) for the normal contributions, the corresponding working log-likelihood is
                          n ∑︂ [︂
                         ∑︂
              ℓ(θ; y) =           log Γ(yij + αij ti ) − log Γ(αij ti )
                           i=1 j∈Di
                                                                                       ]︂
                                      + αij ti log νj − (αij ti + yij ) log(1 + νj )
                              n ∑︂
                                   [︄                             ]︄
                             ∑︂                     (yij − µij )2
                           +          − log σij −          2         .
                             i=1
                                                        2σij
                                  j∈Ci

                                                                                                     3

The score and Hessian below are obtained by differentiating ℓ. The parameter vector decom-
poses as
                            θ = (θ ⊤            ⊤ ⊤
                                   1 , . . . , θd ) ,      θ j = (βj⊤ , νj )⊤ ,
where each component-specific parameter vector has dimension K + 1.
   We first derive the quantities for a single component. To simplify notation, we suppress
the component index j throughout the component-specific derivations and write
                       ri = rij = exp(Xi⊤ βj )ti ,          β = βj ,       ν = νj ,
and
                                             θ = (β ⊤ , ν)⊤ .
Similarly, we write yi for yij and θ0 for the true value of the component-specific parameter
θ j,0 . Thus,
                            ri,0 = exp(Xi⊤ β0 )ti ,         θ0 = (β0⊤ , ν0 )⊤ .
In the final subsection, θ 0 denotes the full q -dimensional true parameter. All calculations
below apply identically to every component j ∈ {1, . . . , d}, and the full q -dimensional quan-
tities used in Section 6.1 are assembled in Section 2.3.
    Under Condition (A), the design pairs Zi = (Xi , ti ) are random and independent and iden-
tically distributed (i.i.d.). The score, Hessian, and observation-level Fisher information de-
rived in this section are conditional on the realized design pair Zi and the oracle partition
determined at θ 0 . When differentiating the working log-likelihood with respect to θ , the re-
alized covariates, exposures, and oracle partition are held fixed. Throughout the component-
specific derivations, conditional expectations and variances are written without explicitly dis-
playing this conditioning when no ambiguity arises.
    More precisely, the observation-level conditional Fisher information is
                              Ii (θ 0 | Zi ) := Eθ0 [−Hi (θ 0 ; Yi ) | Zi ] .
For notational simplicity, we write Ii (θ 0 ) for Ii (θ 0 | Zi ) throughout this section. Thus,
Ii (θ 0 ) is a random matrix through its dependence on Zi . The population information ap-
pearing in Condition (E) and the local asymptotic normality (LAN) limit is
                                       Iθ0 = EQ [Ii (θ 0 | Zi )] ,
where the outer expectation is with respect to the joint design distribution Q.

  2.1. Negative Binomial Component. For notational compactness, define
                                                              ν0
                      Ai,0 = ψ(yi + ri,0 ) − ψ(ri,0 ) + log        ,
                                                            1 + ν0

                            Ti,0 = ψ (1) (yi + ri,0 ) − ψ (1) (ri,0 ).
Here Ai,0 is the derivative of the NB log-likelihood with respect to ri at θ0 , and Ti,0 is its
second derivative. By the information identity (Casella and Berger, 2002, Lemma 7.3.11),
which applies because both working densities are smooth in θ , conditionally on Zi and on
the oracle assignment j ∈ Di ,
                                          Eθ0 [Ai,0 | Zi ] = 0,
and
                                                                  [︂                         ]︂
          −Eθ0 [Ti,0 | Zi ] = Ir(D)
                                 i ri
                                      (Zi ) = ψ (1)
                                                    (ri,0 ) − Eθ0    ψ (1)
                                                                           (Yi + r i,0 ) | Zi ≥ 0.

4

Score.
                                                   ⎛                  ⎞
                                                       ri,0 Ai,0 Xi
                               (D)                ⎜              ⎟
(1)                           si     (θ0 ; yi ) = ⎝ ri,0 − ν0 yi ⎠ ∈ RK+1
                                                       ν0 (1 + ν0 )
where the upper block is a K -vector and the lower block is a scalar.
Hessian.
                                         ⎛                 ⎞
                                             (D)     (D)
                   (D)
                                          [Hi ]ββ [Hi ]βν
(2)               Hi (θ0 ; yi ) = ⎝                        ⎠ ∈ R(K+1)×(K+1)
                                             (D)     (D)
                                           [Hi ]νβ [Hi ]νν
where
                                   (D)        (︁                    )︁
(3)                        [Hi                              2
                                         ]ββ = ri,0 Ai,0 + ri,0 Ti,0 Xi Xi⊤

                                   (D)               ri,0
(4)                        [Hi           ]βν =                Xi
                                                 ν0 (1 + ν0 )

                                   (D)               ri,0
(5)                        [Hi           ]νβ =               X⊤
                                                 ν0 (1 + ν0 ) i

                                   (D)             ri,0    ri,0 + yi
(6)                           [Hi        ]νν = −     2  +            .
                                                   ν0     (1 + ν0 )2
Fisher information. The conditional Fisher information is
                                           [︂                ]︂
                        (D)                     (D)
                      Ii (θ0 | Zi ) = Eθ0 −Hi (θ0 ; Yi ) | Zi ,

computed block by block using Eθ0 [Ai,0 | Zi ] = 0 and Eθ0 [Yi | Zi ] = ri,0 /ν0 :
                     ⎛ 2 (D)                          ri,0       ⎞
                      ri,0 Iri ri (Zi ) Xi Xi⊤ −              Xi
           (D)       ⎜                           ν0 (1 + ν0 ) ⎟        (K+1)×(K+1)
(7)      Ii (θ0 ) = ⎝           ri,0                  ri,0       ⎠∈R               .
                        −                Xi⊤
                           ν0 (1 + ν0 )          ν02 (1 + ν0 )

    2.2. Normal Component.
Score.
                      ⎛                       [︄                 ]︄           ⎞
                                             1 ν02 yi2 − ri,0
                                                          2
                         ⎜                                    − 1 Xi⎟
          (C)            ⎜                   2 ri,0 (1 + ν0 )       ⎟
(8)      si (θ0 ; yi ) = ⎜                                          ⎟ ∈ RK+1 ,
                         ⎝1      1        r 2 + 2r y − ν (ν + 2)y 2 ⎠
                                           i,0    i,0 i     0 0   i
                            −           +
                          ν0 2(1 + ν0 )          2ri,0 (1 + ν0 )2
where the upper block is a K -vector and the lower block is a scalar.
Hessian.
                                  ⎛                       ⎞
                                      (C)        (C)
                   (C)
                                   [H i   ]ββ [Hi    ] βν
(9)               Hi (θ0 ; yi ) = ⎝                       ⎠ ∈ R(K+1)×(K+1) ,
                                      (C)        (C)
                                    [Hi ]νβ [Hi ]νν

                                                                                                                5

where
                                                       [︃ 2 2        ]︃
                            (C)                  1       ν0 yi
(10)                     [Hi      ]ββ = −                      + ri,0 Xi Xi⊤
                                             2(1 + ν0 ) ri,0
                                                      [︃                      ]︃
                           (C)                1          ν0 (ν0 + 2)yi2
(11)                     [Hi ]βν =                                      + ri,0 Xi
                                          2(1 + ν0 )2         ri,0
                                                      [︃                      ]︃
                           (C)                1          ν0 (ν0 + 2)yi2
(12)                     [Hi ]νβ =                                      + ri,0 Xi⊤
                                          2(1 + ν0 )2         ri,0

                            (C)           1     1          (ri,0 + yi )2
(13)                     [Hi      ]νν = − 2 +         2
                                                        −                 .
                                         ν0 2(1 + ν0 )    ri,0 (1 + ν0 )3
Fisher information. The conditional Fisher information is
                                           [︂                ]︂
                        (C)                     (C)
                      Ii (θ0 | Zi ) = Eθ0 −Hi (θ0 ; Yi ) | Zi .

It is computed block by block using the conditional normal moments
                                      ri,0                                    ri,0 (1 + ν0 + ri,0 )
                  Eθ0 [Yi | Zi ] =            and       Eθ0 [Yi2 | Zi ] =                           ,
                                      ν0                                               ν02
which follow from
                                                       (︃                       )︃
                                                            ri,0 ri,0 (1 + ν0 )
                                    Yi | Zi ∼ N                 ,                  .
                                                            ν0         ν02
Writing
                              [︃              ]︃
                      1                ν0 + 2                              1 + ν0 + ri,0        2 − ν02
         ci,0 :=                ri,0 +           ,               vi,0 :=                  +                 ,
                 ν0 (1 + ν0 )             2                                 ν02 (1 + ν0 )   2ν02 (1 + ν0 )2
the conditional Fisher information is
                          ⎛[︃              ]︃               ⎞
                               ri,0      1        ⊤ −c X
                (C)                   +       X X
                                               i i    i,0 i
(14)          Ii (θ0 ) = ⎝ 1 + ν0 2                         ⎠ ∈ R(K+1)×(K+1) .
                                   −ci,0 Xi⊤         vi,0

    2.3. Full Hybrid Model. For the full d-component model, the component-specific quan-
tities derived above are assembled according to the observation-specific oracle partition. For
each observation i and component j , the contribution is normal if j ∈ Ci and NB if j ∈ Di .
The component index j , suppressed above, is restored here to assemble the full q -dimensional
quantities.
Score.
                                                      ⎛                  ⎞
                                                      si1 (θ 1,0 ; yi1 )
(15)
                                                    ⎜         ..         ⎟  q
                                   si (θ 0 ; yi ) = ⎝          .         ⎠∈R ,
                                                     sid (θ d,0 ; yid )
where, for each component j ,
                                                      ⎧
                                                      ⎨s(C) (θ j,0 ; yij ),     j ∈ Ci ,
                                                        i
(16)                           sij (θ j,0 ; yij ) =
                                                      ⎩s(D) (θ ; y ),           j ∈ Di .
                                                        i     j,0 ij

6

Hessian.
(17)             Hi (θ 0 ; yi ) = diag {Hi1 (θ 1,0 ; yi1 ), . . . , Hid (θ d,0 ; yid )} ∈ Rq×q ,
where
                                                   ⎧
                                                   ⎨H (C) (θ j,0 ; yij ),    j ∈ Ci ,
                                                     i
(18)                        Hij (θ j,0 ; yij ) =
                                                   ⎩H (D) (θ ; y ),          j ∈ Di .
                                                     i      j,0 ij

Fisher information. Conditional on the realized design pair Zi and the oracle partition, the
observation-level Fisher information is
(19)             Ii (θ 0 | Zi ) = diag {Ii1 (θ 1,0 | Zi ), . . . , Iid (θ d,0 | Zi )} ∈ Rq×q ,
where
                                                   ⎧
                                                   ⎨I (C) (θ j,0 | Zi ),     j ∈ Ci ,
                                                     i
(20)                        Iij (θ j,0 | Zi ) =
                                                   ⎩I (D) (θ | Z ),          j ∈ Di .
                                                     i      j,0 i

  Because the working log-likelihood is additive across components, the cross-component
derivatives vanish:
                                       ∂ 2 ℓi (θ; yi )
                                                       = 0,        j ̸= k.
                                        ∂θ j ∂θ ⊤ k
Consequently, the observation-level score is obtained by stacking the component-specific
scores, while the observation-level Hessian is block diagonal across components. The nega-
tive expected Hessian is therefore also block diagonal.
   By the information identity, each component-specific score has conditional mean zero and
conditional variance equal to the conditional information:
                                       Eθ0 [sij (θ j,0 ; Yij ) | Zi ] = 0
and
            Varθ0 [sij (θ j,0 ; Yij ) | Zi ] = −Eθ0 [Hij (θ j,0 ; Yij ) | Zi ] = Iij (θ j,0 | Zi ).
   Under the working conditional-independence model, the component responses are inde-
pendent conditional on Zi and the oracle partition. Because each component-specific score is
a function of the corresponding component response, for j ̸= k ,
                            Covθ0 [sij (θ j,0 ; Yij ), sik (θ k,0 ; Yik ) | Zi ] = 0.
Consequently,
                                         Eθ0 [si (θ 0 ; Yi ) | Zi ] = 0
and
                                 Varθ0 [si (θ 0 ; Yi ) | Zi ] = Ii (θ 0 | Zi ).
In particular,
                                Ii (θ 0 | Zi ) = −Eθ0 [Hi (θ 0 ; Yi ) | Zi ] .
   Taking expectations over the joint design distribution Q and using the law of total expec-
tation (Casella and Berger, 2002, Theorem 4.4.3) gives
                                           Eθ0 [si (θ 0 ; Yi )] = 0.

                                                                                                     7

Moreover, because the conditional score mean is zero, the law of total variance (Casella and
Berger, 2002, Theorem 4.4.7) gives
         Varθ0 [si (θ 0 ; Yi )] = EQ [Varθ0 (si (θ 0 ; Yi ) | Zi )] = EQ [Ii (θ 0 | Zi )] = Iθ0 .
Similarly,
                          −Eθ0 [Hi (θ 0 ; Yi )] = EQ [Ii (θ 0 | Zi )] = Iθ0 .
Thus, the population information appearing in Condition (E) is the design expectation of the
observation-level conditional information derived above.

   3. Proof of Theorem 2 (Joint Fiducial Density).

     R EMARK 1. The injectivity requirement in Theorem 2(iv) is an assumption rather than a
consequence of the rank condition in Theorem 2(iii), and it can fail. Writing ξij = Φ−1 (uC        ij )
as in Section 3.3, the continuous structural equation is µij (θ j ) + σij (θ j )ξij . When the design
includes an intercept, replacing (βj , νj ) by (βj + c e1 , νj ec ) leaves every µij unchanged, so
θ ′ ↦→ GC (uC , θ ′ ) is not injective at uC = 12 1, where ξ = 0 and the scale term drops out.
More generally, for any pair θ ̸= θ ′ there is a ξ at which the two structural equations agree,
so injectivity is a restriction on the auxiliary configurations the proof actually uses, namely
uC (θ) = G−1 C (yC , θ) for θ ∈ Θ.
    Substituting ξij = {yij − µij (θ)}/σij (θ) shows that injectivity fails at some uC (θ) only
if, for some pair θ ̸= θ ′ ,
                         {︁                  }︁
                     yij σij (θ) − σij (θ ′ ) = µij (θ ′ )σij (θ) − µij (θ)σij (θ ′ )
for every continuous i in the block. The set of yC satisfying this for some such pair is the
                                               C
image of a 2(K + 1)-parameter family in Rnj and therefore has Lebesgue measure zero
whenever nj > 2(K + 1). Under the continuous working model the requirement thus holds
             C

almost surely for every block with nC
                                    j > 2(K + 1), and for the observed data it holds outside
that null set.

   P ROOF. Throughout this proof, we condition on the realized design Z = (Z1 , . . . , Zn )
with Zi = (Xi , ti ), and on the oracle partition determined at θ 0 . The design distribution Q
does not depend on θ and therefore contributes no term to the conditional working likelihood
or to the fiducial Jacobian. For notational simplicity, the conditioning on Z and the oracle
partition is suppressed below.
   Let YD ⊂ Nn0 D be the support of the discrete component GD (U⋆D , θ). Because YD lies on
the integer lattice, any two distinct points y1 , y2 ∈ YD satisfy
                                           ∥y1 − y2 ∥2 ≥ 1.
Since we will take ϵ → 0, we assume the fiducial tolerance ϵ < 1 throughout.

1. Setup and Minimization Criteria. The generalized fiducial distribution (GFD) is charac-
terized by the random variable θ̄ , defined as the weak limit of the conditional estimator that
minimizes the L2 norm of the structural error (Hannig et al., 2016, Definition 1):
                    [︃                             ⃓                            ]︃
                                                   ⃓
                                          ⋆ ⋆
            θ̄ = lim arg min ∥y − G(U , θ )∥2 ⃓ min⃓                ⋆ ⋆
                                                         ∥y − G(U , θ )∥2 ≤ ϵ ,
                                                      ⋆
                  ϵ→0      θ⋆                              θ

where G(U⋆ , θ ⋆ ) is the data generating equation and U⋆ is an independent copy of the ran-
dom error vector (the fiducial sample).

8

   Because the oracle partition is determined at θ 0 , it is held fixed throughout the minimiza-
tion over θ . We partition the data vector and structural equations into continuous (C ) and
discrete (D ) components according to the oracle partition of Theorem 2:
                             (︃ )︃                     (︃              )︃
                               yC            ⋆            GC (U⋆C , θ)
                         y=          , G(U , θ) =                         ,
                               yD                         GD (U⋆D , θ)
where yC ∈ RnC corresponds to the normal approximation components and yD ∈ Nn0 D cor-
responds to the NB components.
   Since arg min ∥ · ∥2 ≡ arg min ∥ · ∥22 , we work with the squared objective S(θ ⋆ , U⋆ ) =
∥y − G(U⋆ , θ ⋆ )∥22 , which decomposes additively along the block structure:
               S(θ ⋆ , U⋆ ) = ∥yD − GD (U⋆D , θ ⋆ )∥22 + ∥yC − GC (U⋆C , θ ⋆ )∥22 .
                              ⏞       ⏟⏟            ⏞ ⏞          ⏟⏟            ⏞
                                    Discrete Term              Continuous Term

The conditioning event is then
                                     {︃                  }︃
                                             ⋆   ⋆     2
                                 Cϵ = min
                                        ⋆
                                          S(θ , U ) ≤ ϵ ,
                                         θ

which we analyze for radius ϵ < 1 in the subsequent sections. When the minimum is at-
tained, we use a measurable selection from the set of minimizers, with a fixed measurable
tie-breaking rule if the minimizer is not unique. Because the discrete inverse images are de-
fined by half-open inequalities, the infimum need not be attained for every realization of
the auxiliary variables. In that case, we use a measurable approximate minimizer θ ⋆ϵ (U⋆ )
satisfying
(21)               S(θ ⋆ϵ (U⋆ ), U⋆ ) ≤ inf S(θ, U⋆ ) + aϵ ,       aϵ = o(ϵ2 ).
                                       θ∈Θ

This
√︁ convention does not alter the limiting calculation, because replacing the radius ϵ by
   ϵ2 + aϵ = ϵ{1 + o(1)} changes neither the limiting conditional law nor its density. The
argument below also shows that configurations near the half-open boundaries of the discrete
inverse images are negligible in the limit, so the limiting conditional law is independent of
the treatment of those boundary configurations.

2. The Discrete Component. We analyze the conditioning event Cϵ = {minθ⋆ S(θ ⋆ , U⋆ ) ≤
ϵ2 } for the discrete components. Since the observed count data yD and the structural equation
output GD both reside on the integer lattice Nn0 D , the Euclidean distance between them is
discrete. The squared distance between any two distinct integer vectors is at least 1:
                    GD (U⋆D , θ ⋆ ) ̸= yD =⇒ ∥yD − GD (U⋆D , θ ⋆ )∥22 ≥ 1.
However, our conditioning event requires the total sum of squares to be less than ϵ2 . For a
radius ϵ < 1, this imposes a strict constraint on the discrete term, effectively forcing an exact
match:
             ∥yD − GD (U⋆D , θ ⋆ )∥22 ≤ ϵ2 < 1 =⇒ ∥yD − GD (U⋆D , θ ⋆ )∥22 = 0.
Consequently, the joint minimization in Cϵ reduces to a continuous minimization over the
feasible set of parameters consistent with the discrete data:
                         {︃                                                 }︃
                                                            ⋆     ⋆
                    Cϵ = ⋆        min
                                   ⋆   ⋆
                                             ∥y C −  G C (U C , θ   )∥2 ≤ ϵ    .
                           θ : GD (UD ,θ )=yD

The probability of the discrete match event, {GD (U⋆D , θ ⋆ ) = yD }, corresponds to the mea-
sure of the set of random errors U⋆D that generate the observed counts given parameters

                                                                                                 9

θ ⋆ . The discrete structural equation GD (·, θ ⋆ ) is the inverse cumulative distribution func-
tion (CDF) of the NB, so GD (u, θ ⋆ ) = y if and only if u ∈ (F (y − 1; θ ⋆ ), F (y; θ ⋆ )], an
interval whose length equals the PMF P (Y = y | θ ⋆ ). Thus, for a single discrete contri-
bution (i, j) with j ∈ Di , P {GD (Uij⋆ , θ ⋆ ) = yij } = P (Yij = yij | θ ⋆ ). Since the auxiliary
variables Uij⋆ are independent across contributions under the generalized fiducial inference
(GFI) construction of Hannig et al. (2016), the joint probability factors as the product likeli-
hood: PU⋆D (GD (U⋆D , θ ⋆ ) = yD ) = LD (yD | θ ⋆ ). Thus, for each fixed θ , integration over the
discrete auxiliary variables gives
                         ∫︂
                            1{GD (uD , θ) = yD } duD = LD (yD | θ).

Because the discrete exact-match probability does not shrink with ϵ, it contributes this like-
lihood factor but no ϵ-dependent geometric scaling. The shrinking-neighborhood argument,
and hence the fiducial Jacobian, is therefore determined entirely by the continuous structural
equations.

3. The Continuous Component.
   We next identify the contribution of the continuous structural equations. Because the dis-
crete feasible set {θ ⋆ ∈ Θ : GD (uD , θ ⋆ ) = yD } varies with uD , this calculation does not by
itself justify replacing the discrete constraint by its fixed-θ probability. Part 4 below shows
that the moving boundaries of that set are negligible in the limit, so that away from them the
feasibility indicator is constant in θ and the remaining shrinking-neighborhood calculation is
that of the continuous structural equation YC = GC (UC , θ) alone.
   Let q = d(K + 1) denote the full parameter dimension, and define the nC × q Jacobian
matrix
                                                 ∂GC (uC , θ)
                                   JC (uC , θ) =               .
                                                       ∂θ
   We verify Assumptions A.1–A.4 of Hannig et al. (2016, Appendix A) for the continuous
structural equation. For each continuous contribution (i, j), the structural equation is
                   (C)
                 Gij (uij , θ) = µij (θ) + σij (θ)Φ−1 (uij ),        uij ∈ (0, 1),
where
                                                                          √︁
                      exp(Xi⊤ βj )ti                      exp( 21 Xi⊤ βj ) ti (1 + νj )
            µij (θ) =                     and   σij (θ) =                               .
                          νj                                           νj
Verification of Assumption A.1. For νj > 0 and uij ∈ (0, 1), the functions µij (θ), σij (θ), and
Φ−1 (uij ) are continuously differentiable in their arguments. Consequently, GC (uC , θ) has
continuous partial derivatives with respect to every component of uC and θ .
Verification of Assumption A.2. For every observed yij ∈ R and admissible θ , the continuous
structural equation has the unique inverse
                                      (︃               )︃
                                         yij − µij (θ)
                              uij = Φ                     ∈ (0, 1),
                                            σij (θ)
because σij (θ) > 0. Thus, uC = G−1 C (yC , θ) is uniquely determined.
  Moreover, because each continuous structural equation depends only on its corresponding
auxiliary variable, the Jacobian with respect to uC is diagonal. Its diagonal entries are
                                 (C)
                              ∂Gij (uij , θ)          σij (θ)
                                                =                 > 0,
                                   ∂uij             ϕ{Φ−1 (uij )}

10

where ϕ is the standard normal density. Therefore,
                        (︃              )︃    ∏︂
                           ∂GC (uC , θ)                       σij (θ)
                    det                    =                              ̸= 0.
                             ∂uC                            ϕ{Φ−1 (uij )}
                                              (i,j): j∈Ci

Verification of Assumption A.3. By the first part of the full-column-rank condition in Theo-
rem 2, rank {JC (UC , θ)} = q almost surely for every θ ∈ Θ. The second part of the rank
condition gives rank{JC (θ)} = q for every θ ∈ Θ, where
                                                  ⃓
                            JC (θ) = JC (uC , θ)⃓uC =G−1 (yC ,θ) .
                                                              C


This evaluated-rank condition ensures that the generalized determinant appearing in the fidu-
cial density is strictly positive throughout Θ.
Verification of Assumption A.4. The entries of JC (uC , θ) are formed from derivatives of
µij (θ) and σij (θ) and are affine in Φ−1 (uij ). Since µij and σij are smooth for νj > 0,
and Φ−1 is continuously differentiable on (0, 1), the entries of JC (uC , θ) have continuous
partial derivatives with respect to every component of uC and θ . In particular, JC (uC , θ) is
continuous in (uC , θ).
   Assumptions A.1–A.4 of Hannig et al. (2016) are therefore satisfied. By part (iii) of The-
orem 1 of Hannig et al. (2016), the generalized fiducial contribution from the continuous
structural equations under the ℓ2 norm is
                                                       ⃓
                                                       ⃓
                            LC (yC | θ)D{JC (uC , θ)} ⃓⃓           ,
                                                            uC =G−1
                                                                 C (yC ,θ)
                √︁
where D(A) =         det(A⊤ A) is the generalized determinant of Hannig et al. (2016). Writing
                                                   ⃓
                                                   ⃓
                             JC (θ) := JC (uC , θ)⃓⃓             ,
                                                      uC =G−1
                                                           C (yC ,θ)


we obtain
                                                     √︂
                        rC (θ | yC ) ∝ LC (yC | θ)        det[JC (θ)⊤ JC (θ)].

Following the normalization used in Borgert and Hannig (2026), we place n−1 inside the
determinant. Since JC (θ)⊤ JC (θ) is a q × q matrix,
                 √︂                                  √︂
                         −1       ⊤            −q/2
                    det[n JC (θ) JC (θ)] = n            det[JC (θ)⊤ JC (θ)].

The factor n−q/2 is independent of θ and therefore does not affect the generalized fiducial
density up to proportionality. Consequently,
                                              √︂
                    rC (θ | yC ) ∝ LC (yC | θ) det[n−1 JC (θ)⊤ JC (θ)].


4. Moving Discrete Boundaries and Conclusion.
   The identity in Part 2 holds for each fixed θ . The generalized fiducial construction, how-
ever, conditions on Cϵ and lets ϵ ↓ 0, so the relevant object is the limiting law of a minimizer
over the discrete feasible set
                          ΘD (uD ) := {θ ⋆ ∈ Θ : GD (uD , θ ⋆ ) = yD } ,
which varies with uD . We now show that the moving boundaries of this set are negligible in
the limit, so that the discrete feasibility indicator may be evaluated at a fixed θ .

                                                                                                  11

  Let KD := {(i, j) : j ∈ Di }, so that |KD | = nD , and for k = (i, j) ∈ KD define the inverse-
CDF endpoints
                     ak (θ) := FNB (yij − 1; θ j ),           bk (θ) := FNB (yij ; θ j ).
The inverse-CDF characterization of Part 2 gives
(22)           GD (uD , θ) = yD     ⇐⇒        ak (θ) < uk ≤ bk (θ)           for every k ∈ KD .
   For the fixed observed sample, ak and bk are finite sums of NB masses, each smooth in
(rij , νj ) for rij > 0 and νj > 0, and are therefore continuously differentiable on the valid
parameter space. That space is convex, so the convex hull conv(Θ) is a compact subset of it,
and since KD is finite there exists B < ∞ with
                             sup      max {∥∇ak (θ)∥, ∥∇bk (θ)∥} ≤ B.
                           θ∈conv(Θ) k∈KD

Because the segment joining any θ, θ ′ ∈ Θ lies in conv(Θ), the mean value inequality gives
                      {︁                                      }︁
(23)            max |ak (θ ′ ) − ak (θ)|, |bk (θ ′ ) − bk (θ)| ≤ B∥θ ′ − θ∥
                    k∈KD
           ′
for all θ, θ ∈ Θ.
   We next bound the parameter displacement compatible with the conditioning event. For
θ ∈ Θ, write
                                       uC (θ) := G−1
                                                  C (yC , θ).

The evaluated inverse graph
                                            {︁(︁            )︁      }︁
                                    GC :=          uC (θ), θ : θ ∈ Θ
is compact, because Θ is compact and the explicit normal inverse established in Part 3 is
continuous.
   We first exclude parameter values that remain a fixed positive distance from θ . Define
                                         ⃦ (︁          )︁      ⃦
                          H(θ, θ ′ ) := ⃦GC uC (θ), θ ′ − yC ⃦2 .
          (︁        )︁
Since GC uC (θ), θ = yC , and the injectivity requirement of Theorem 2(iv) makes
                                              (︁          )︁
                                   θ ′ ↦−→ GC uC (θ), θ ′
injective on Θ, we have
                                   H(θ, θ ′ ) = 0         ⇐⇒      θ ′ = θ.
For every fixed δ > 0 the set
                                  {︁                                  }︁
                             Aδ := (θ, θ ′ ) ∈ Θ × Θ : ∥θ ′ − θ∥2 ≥ δ
is compact, and H is continuous and strictly positive on Aδ . Consequently
                                    ηδ :=      inf        H(θ, θ ′ ) > 0.
                                            (θ,θ ′ )∈Aδ
          ⃦ (︁           )︁       ⃦
Hence if ⃦GC uC (θ), θ ⋆ − yC ⃦2 ≤ ϵ with ϵ < ηδ , then necessarily ∥θ ⋆ − θ∥2 < δ . Uni-
formly in θ ∈ Θ, candidate parameters satisfying the continuous residual constraint therefore
cannot remain a fixed positive distance from θ as ϵ ↓ 0.
   By compactness of GC , continuity of JC , and the evaluated full-column-rank condition of
Theorem 2(iii),
                                           {︁ (︁          )︁}︁
                            c0 := inf σmin JC uC (θ), θ > 0.
                                     θ∈Θ

12

The explicit form of the continuous structural equation established in Part 3 is twice contin-
uously differentiable in θ on the valid parameter space. The set UC (yC ) = {uC (θ) : θ ∈ Θ}
is compact. Moreover, conv(Θ) is a compact subset of the valid parameter space: in par-
ticular, Condition (D) bounds every dispersion coordinate uniformly away from zero, and
this property is preserved under convex combinations. Hence, the second derivatives of
(uC , θ ′ ) ↦−→ GC (uC , θ ′ ) with respect to θ ′ are uniformly bounded on UC (yC ) × conv(Θ).
There therefore exists M < ∞ such that, for every θ, θ ′ ∈ Θ, Taylor’s theorem along the
segment joining θ and θ ′ gives
                (︁            )︁     (︁         )︁      (︁        )︁
              GC uC (θ), θ ′ − GC uC (θ), θ = JC uC (θ), θ (θ ′ − θ) + R(θ, θ ′ ),
where
                                                  M ′
                                ∥R(θ, θ ′ )∥2 ≤     ∥θ − θ∥22 .
                                                  2
Set δ0 := c0 /M . For ∥θ ′ − θ∥2 ≤ δ0 it follows that
     ⃦ (︁             )︁       (︁          )︁⃦
     ⃦GC uC (θ), θ ′ − GC uC (θ), θ ⃦ ≥ c0 ∥θ ′ − θ∥2 − M ∥θ ′ − θ∥22 ≥ c0 ∥θ ′ − θ∥2
                                              2                   2               2
              ′
whenever ∥θ − θ∥2 ≤ δ0 .
   Apply the global-separation argument with δ = δ0 . For every ϵ < ηδ0 , any θ ⋆ satisfying
                                    ⃦ (︁            )︁      ⃦
                                    ⃦GC uC (θ), θ ⋆ − yC ⃦ ≤ ϵ
                                                              2
                                                                      (︁       )︁
lies within δ0 of θ , so the local inequality applies to it. Since GC uC (θ), θ = yC ,
                          c0 ⋆               ⃦ (︁            )︁     ⃦
                            ∥θ − θ∥2 ≤ ⃦GC uC (θ), θ ⋆ − yC ⃦2 ≤ ϵ.
                          2
Therefore
                                                                  2
(24)                              ∥θ ⋆ − θ∥2 ≤ CΘ ϵ,      CΘ := ,
                                                                  c0
for all sufficiently small ϵ, uniformly in θ ∈ Θ.
   Under
       √︁ the approximate-minimizer convention (21), the effective continuous radius is at
most ϵ2 + aϵ = ϵ{1 + o(1)}, because aϵ = o(ϵ2 ). Hence, for all sufficiently small ϵ, the
same conclusion holds with any fixed constant larger than CΘ . Relabeling that constant as
CΘ , we retain (24).
   For each fixed θ ∈ Θ, define the discrete boundary layer
                      ⋃︂
(25)      Nϵ (θ) :=       [{uD : |uk − ak (θ)| ≤ BCΘ ϵ} ∪ {uD : |uk − bk (θ)| ≤ BCΘ ϵ}] .
                  k∈KD

Each of the two strips associated with a given k has Lebesgue measure at most 2BCΘ ϵ in
[0, 1]nD , so uniformly in θ ,
(26)                         Leb{Nϵ (θ)} ≤ 4nD BCΘ ϵ = O(ϵ).
   Suppose uD ∈  / Nϵ (θ) and let θ ′ be any parameter value compatible with the continuous
residual constraint. By (24), ∥θ ′ − θ∥2 ≤ CΘ ϵ, so (23) bounds the movement of every end-
point by
                     {︁                                     }︁
          max max |ak (θ ′ ) − ak (θ)|, |bk (θ ′ ) − bk (θ)| ≤ B ∥θ ′ − θ∥2 ≤ BCΘ ϵ.
         k∈KD

By the definition of the boundary layer in (25), uD ∈ / Nϵ (θ) means that every uk lies at
distance strictly greater than BCΘ ϵ from both ak (θ) and bk (θ). No endpoint can therefore
cross its auxiliary value as the parameter moves from θ to θ ′ , so each of the inequalities

                                                                                                13

ak (·) < uk ≤ bk (·) characterizing feasibility in (22) holds at θ ′ if and only if it holds at θ .
Hence
                        {︁                    }︁
(27)                   1 GD (uD , θ ′ ) = yD = 1 {GD (uD , θ) = yD } .
Away from the boundary layer, the discrete feasibility indicator is therefore constant over
every parameter displacement compatible with the continuous residual constraint.
    It remains to show that the boundary layer is negligible in the local calculation at a fixed
θ . Once (24) restricts the relevant parameter values to an O(ϵ) neighborhood of θ , the con-
tinuous shrinking-neighborhood contribution depends only on uC . Away from Nϵ (θ), the
discrete feasibility indicator is constant throughout that neighborhood by (27). Since UC
and UD are independent, the local continuous factor is the same whether uD belongs to the
boundary layer or its complement. The relative contribution of the boundary layer is therefore
bounded by
                               Leb{Nϵ (θ)}                  4nD BCΘ ϵ
(28)             ∫︂                                     ≤               = O(ϵ),
                                                            LD (yD | θ)
                             1{GD (uD , θ) = yD } duD
                   [0,1]nD

uniformly in θ ∈ Θ. Here LD (yD | θ) is a finite product of NB masses that is continuous
and strictly positive on the compact parameter space, and hence is bounded away from zero.
Thus the boundary layer makes no contribution to the limiting local conditional law.
   Combining (27) with the continuous contribution of Part 3, the limiting unnormalized joint
density in (θ, uD ) is
                               √︂
(29)               LC (yC | θ) det[JC (θ)⊤ JC (θ)] 1{GD (uD , θ) = yD } .
Integrating over the discrete auxiliary variables and using the identity of Part 2,
                      ∫︂
                              1{GD (uD , θ) = yD } duD = LD (yD | θ),
                        [0,1]nD

so that
                                                     √︂
                   r(θ | y) ∝ LD (yD | θ) LC (yC | θ) det[JC (θ)⊤ JC (θ)]
                                      √︂
                            = L(y | θ) det[JC (θ)⊤ JC (θ)].

Applying the normalization convention of Part 3, under which the factor n−q/2 is absorbed
into the proportionality constant,
                                                      √︂
(30)      r(θ | y) ∝ L(y | θ) J(θ, yC ),  J(θ, yC ) = det[n−1 JC (θ)⊤ JC (θ)].
   It remains to verify that the right-hand side is normalizable. By Condition (D), Θ is a
compact subset of the valid parameter space, has positive Lebesgue measure, and is bounded
away from the boundary νj = 0. For the fixed observed sample, L(y | θ) is continuous and
strictly positive on Θ, and J(θ, yC ) is continuous on Θ. The evaluated full-column-rank
condition gives J(θ, yC ) > 0 for every θ ∈ Θ. Consequently the integrand is continuous and
strictly positive on the compact set Θ, and hence
                                  ∫︂
                             0<       L(y | θ) J(θ, yC ) dθ < ∞.
                                     Θ

Therefore, after normalization, r(θ | y) is a proper probability density on Θ.

14

     4. Proof of Proposition 3 (Block-Diagonal Jacobian).

  P ROOF. For j ∈ Ci , differentiating the structural equation with respect to θ holds the
auxiliary variable UijC , and hence ξij , fixed. The structural equation for Yij depends on θ
only through the component-specific subvector θ j . Hence ∂Y∂θ k = 0 for k ̸= j . After ordering
                                                              ij


the continuous contributions by component, JC (θ) is therefore block diagonal.
   It remains to compute the partial derivatives within block Jj . Solving the structural equa-
tion Yij = µij + σij ξij for ξij gives the identity
(31)                                      σij ξij = Yij − µij .
Partial derivative with respect to βjk . Differentiating Yij = µij + σij ξij with respect to the
k -th regression coefficient yields
                                                                 √︁
                ∂Yij     Xik exp(Xi⊤ βj )ti Xik exp( 12 Xi⊤ βj ) ti (νj + 1)
                      =                       +                               ξij
                ∂βjk               νj                        2νj
                             (︁              )︁
                      = Xik µij + 12 σij ξij
                             (︁                  )︁
                      = Xik µij + 12 (Yij − µij )    by (31)
                                (︁       )︁
                      = 21 Xik Yij + µij .
                                         (β)
The scalar factor 21 (Yij + µij ) is wij of Proposition 3, and stacking across k = 1, . . . , K
                  (β)            (β)
gives the row wij Xi⊤ of Wj X (j) .
Partial derivative with respect to νj . Differentiating with respect to the dispersion parameter,
               ∂Yij       exp(Xi⊤ βj )ti         (︂         )︂ √      −(νj + 2)
                                                    1 ⊤
                    =−           2        +  exp    2 Xi βj      ti · 2 √︁      ξij
                ∂νj            νj                                    2νj νj + 1
                             µij    (νj + 2)
                        =−       −              σij ξij
                             νj    2νj (νj + 1)
                           µij      (νj + 2)
                        =−     −                  (Yij − µij ) by (31)
                           νj      2νj (νj + 1)
                                 1       (︁                     )︁
                        =−                  νj µij + (νj + 2)Yij ,
                           2νj (νj + 1)
            (ν)
which is wij of Proposition 3.

     5. Proof of Lemma 4 (Positive Definiteness of Vj ).

  P ROOF. Let C := {j : PQ (j ∈ Ci ) > 0} denote the set of active components under the
convention of Section 3. Fix j ∈ C and define the oracle continuous-selection indicator
                                             {︂                    }︂
                       IijC := 1{j ∈ Ci } = 1 exp(Xi⊤ βj,0 ) ti ≥ ω .

Because the oracle partition is determined at θ 0 , IijC is a measurable function of the joint
design Zi = (Xi , ti ) and is held fixed when θ varies.
  For a continuous contribution, define
                                               (︄ (β)      )︄
                                                 wij (θ)Xi
                                     gij (θ) =      (ν)       ,
                                                  wij (θ)

                                                                                                    15

where
          (β)     1                                     (ν)            νj µij (θ) + (νj + 2)Yij
         wij (θ) = {Yij + µij (θ)}             and    wij (θ) = −                               .
                  2                                                           2νj (νj + 1)
The population counterpart of the normalized Jacobian Gram matrix is
                                         [︂                  ]︂
                            Vj (θ) = Eθ0 IijC gij (θ)gij (θ)⊤ .

We first prove that Vj (θ) ≻ 0 for every fixed θ ∈ Θ and then establish a uniform lower bound
over Θ.

Conditional moments. Write
                          exp(Xi⊤ βj,0 )ti            2        exp(Xi⊤ βj,0 )ti (1 + νj,0 )
                µij,0 =                    ,         σij,0 =               2                ,
                              νj,0                                       νj,0
and, for a fixed candidate parameter θ ∈ Θ, write µij = µij (θ). On the event {IijC = 1}, the
true working model gives
                                                             2
                                      Yij | Zi ∼ N (µij,0 , σij,0 ).
Consequently,
                                     [︂       ⃓ ]︂ µ + µ
                                        (β)   ⃓      ij,0   ij
                                  Eθ0 wij (θ) ⃓ Zi =
                                                          2
and
                             [︃{︂     }︂2 ⃓⃓ ]︃ (µij,0 + µij )2 + σ 2
                                  (β)                              ij,0
(32)                      Eθ0 wij (θ) ⃓⃓ Zi =                           .
                                                          4

Block decomposition. For fixed θ ∈ Θ, write
                                       (︃                )︃
                                          Aj (θ) bj (θ)
                              Vj (θ) =                      .
                                          bj (θ)⊤ cj (θ)
The upper-left block is
                                          [︃ {︂       }︂2    ]︃
                                            C   (β)        ⊤
                              Aj (θ) = Eθ0 Iij wij (θ) Xi Xi .

By Conditions (A), (B), and (D), the quantities µij,0 , µij (θ) and σij,0
                                                                     2 are bounded above and

below by positive constants, uniformly over the design support and θ ∈ Θ. In particular, there
exists aj > 0 such that
                                    [︃{︂        }︂2 ⃓⃓ ]︃
                                         (β)
                                Eθ0 wij (θ) ⃓⃓ Zi ≥ aj

uniformly over θ ∈ Θ on {IijC = 1}. Therefore, for every v ∈ RK \ {0},
                                        [︃ {︂          }︂2         ]︃
                       ⊤                   C     (β)        ⊤    2
                      v Aj (θ)v = Eθ0 Iij wij (θ) (v Xi )
                                                 [︂          ]︂
                                       ≥ aj v ⊤ E IijC Xi Xi⊤ v > 0,

where the final inequality follows from Condition (C)(ii). Hence Aj (θ) ≻ 0 for every θ ∈ Θ.
Condition (C)(ii) also implies
                                       πjC := P (IijC = 1) > 0.

16

Schur complement. Define
                                          (β)                                  (ν)
                         Ui (θ) := IijC wij (θ)Xi ,           Wi (θ) := IijC wij (θ),

so that E[Ui (θ)Ui (θ)⊤ ] = Aj (θ), E[Ui (θ)Wi (θ)] = bj (θ), and E[Wi (θ)2 ] = cj (θ). Since
Aj (θ) ≻ 0, its Schur complement satisfies
(33)                                                   [︃ {︂                           }︂2 ]︃
                                                               (ν)           (β)
  Sj (θ) := cj (θ) − bj (θ)⊤ Aj (θ)−1 bj (θ) = minK Eθ0 IijC wij (θ) − γ ⊤ wij (θ)Xi          .
                                                       γ∈R

     For every θ ∈ Θ, the Jacobian weights satisfy
                             (ν)             νj + 2    (β)      µij (θ)
(34)                       wij (θ) = −                w (θ) +             ,
                                           νj (νj + 1) ij     νj (νj + 1)
                   (β)
as substituting wij (θ) = {Yij + µij (θ)}/2 into the right-hand side confirms.
   For fixed γ ∈ RK , define
                                                 (ν)                 (β)
                                   Ri (γ, θ) := wij (θ) − γ ⊤ wij (θ)Xi .
By (34),
                                                             (β)
(35)                               Ri (γ, θ) = δi (γ, θ)wij (θ) + di (θ),
where
                               νj + 2                                               µij (θ)
             δi (γ, θ) = −               − γ ⊤ Xi         and          di (θ) =               > 0.
                             νj (νj + 1)                                          νj (νj + 1)
Conditional on Zi , both δi (γ, θ) and di (θ) are deterministic. On {IijC = 1},
                 [︂      ⃓ ]︂ σ 2            [︂      ⃓ ]︂ µ + µ (θ)
                    (β)  ⃓     ij,0             (β)  ⃓         ij,0   ij
          Varθ0 wij (θ) ⃓ Zi =      ,    Eθ0 wij (θ) ⃓ Zi =              .
                                4                                   2
Therefore,
               [︁         ⃓ ]︁
                                           [︃{︂      }︂2 ⃓⃓ ]︃
                                                 (β)
           Eθ0 Ri (γ, θ) Zi = δi (γ, θ) Eθ0 wij (θ) ⃓⃓ Zi
                        2⃓             2

                                                                [︂       ⃓ ]︂
                                                                   (β)   ⃓
                                          + 2δi (γ, θ)di (θ) Eθ0 wij (θ) ⃓ Zi + di (θ)2 .

As a quadratic function of δi (γ, θ), its minimum over all real values of δ is
                                                    di (θ)2 σij,0
                                                             2
(36)                           mij (θ) =                          2         > 0.
                                            {µij,0 + µij (θ)}2 + σij,0

Consequently, for every γ ∈ RK ,
                         [︁         ⃓ ]︁
(37)                 Eθ0 Ri (γ, θ)2 ⃓ Zi ≥ mij (θ)                     on {IijC = 1}.
                                                            2 , ν and ν −1 are bounded above
  Conditions (A), (B), and (D) imply that µij,0 , µij (θ), σij,0 j     j
and below by positive constants, uniformly over the design support and θ ∈ Θ. Therefore the
expression in (36) is bounded uniformly away from zero: there exists mj > 0 such that
(38)                           inf mij (θ) ≥ mj > 0                almost surely.
                              θ∈Θ

                                                                                           17

Using the law of total expectation (Casella and Berger, 2002, Theorem 4.4.3) in (33), for
every γ ∈ RK and θ ∈ Θ,
                        [︁            ]︁    [︁     [︁         ⃓ ]︁]︁
                    Eθ IijC Ri (γ, θ)2 = E IijC Eθ Ri (γ, θ)2 ⃓ Zi
                        0                                 0


                                            ≥ mj P (IijC = 1) = mj πjC > 0.
Taking the minimum over γ gives
                            Sj (θ) ≥ mj πjC > 0        for every θ ∈ Θ.
Since Aj (θ) ≻ 0 and Sj (θ) > 0, the Schur-complement criterion gives Vj (θ) ≻ 0 for every
θ ∈ Θ.

Uniform positive definiteness. It remains to establish a uniform eigenvalue bound. For al-
most every (Yij , Xi , ti ), the map
                                      θ ↦−→ IijC gij (θ)gij (θ)⊤
is continuous on Θ. Conditions (A), (B), and (D) imply that the Jacobian weights are affine
in Yij with coefficients uniformly bounded over Θ, so for some finite constant Cg ,
                               ⃦                     ⃦
                               ⃦                     ⃦
                           sup ⃦IijC gij (θ)gij (θ)⊤ ⃦ ≤ Cg (1 + Yij2 ).
                            θ∈Θ                       F

On {IijC = 1}, Yij follows the normal component under θ 0 and has a finite second moment,
so the right-hand side is integrable. The dominated convergence theorem (Keener, 2010,
Theorem 2.5) therefore implies that θ ↦→ Vj (θ) is continuous on Θ.
   Since the smallest eigenvalue satisfies λmin {Vj (θ)} = min∥v∥=1 v ⊤ Vj (θ)v (Harville,
1997, Theorem 21.5.6), it is a continuous function of the entries of a symmetric matrix,
so
                                        θ ↦−→ λmin {Vj (θ)}
is continuous on Θ. We have shown it is strictly positive at every θ ∈ Θ, and compactness of
Θ therefore gives
                                       inf λmin {Vj (θ)} > 0.
                                      θ∈Θ
Because the set C of active components is finite, this bound may also be taken simultaneously
over all such components:
                                    min inf λmin {Vj (θ)} > 0.
                                    j∈C θ∈Θ




   6. Proof of Theorem 5 (Bernstein–von Mises Theorem). We verify the five regularity
conditions of Borgert and Hannig (2026) for the hybrid NB–normal model under Condi-
tions (A)–(E) of Section 4.1. Each assumption is stated in its general form before its verifi-
cation. The conclusion of Theorem 5 then follows by direct application of Theorem 3.1 of
Borgert and Hannig (2026).
   Throughout this section, Pθ denotes the joint random-design working model
                                  Pθ (dz, dy) = Q(dz)Pθ (dy | z),
where the design distribution Q does not depend on θ . Accordingly, the joint likelihood ratio
                                                                                       (n)
equals the conditional response likelihood ratio. We therefore use the same notation Pθ for
the joint model while writing likelihood contributions conditionally on the observed design.
All probabilities, expectations, and modes of convergence below refer to this joint model
unless conditioning is explicitly indicated.

18

   R EMARK 2. The assumptions of Borgert and Hannig (2026) are stated for densities with
respect to Lebesgue measure. For the hybrid model, the response coordinates are normal on
Ci and NB on Di , and the oracle partition is determined by the design point Zi . The natural
dominating measure for Yi is therefore the kernel Λz , which uses Lebesgue measure on the
coordinates j ∈ Ci and counting measure on the coordinates j ∈ Di , with the assignment
determined by z . The dominating measure for one joint observation Wi = (Zi , Yi ) is
                                      ΛW (dz, dy) := Q(dz) Λz (dy),
and the corresponding full-sample dominating measure is Λ⊗n     W . Because the oracle parti-
tion is fixed at θ 0 , the assignment map, and hence Λz , does not depend on θ . The relevant
arguments of Borgert and Hannig (2026) use only σ -finiteness and θ -independence of the
data-dominating measure, and therefore apply with Λ⊗n   W in place of Lebesgue measure.
   More generally, any finite or σ -finite, θ -independent measure equivalent to ΛW may serve
as the common dominating measure for one observation, with its n-fold product serving as
the full-sample dominating measure. Changing between two such measures multiplies every
model density by the same observation-dependent, parameter-independent factor and there-
fore changes neither likelihood ratios nor the generalized fiducial density up to proportional-
ity. We use this freedom in the verification of Assumption 4.
   Unless stated otherwise, all data densities below are understood with respect to Λ⊗nW . The
dominating measure for θ in Assumptions 2 and 4 is Lebesgue measure on Rq , as stated.

     6.1. Verification of Assumption 1 (Local asymptotic normality).

                                                                                            (n)
   A SSUMPTION 1 (Local asymptotic normality). The sequence of models √ {Pθ : θ ∈ Θ}
is locally asymptotically normal around θ 0 with norming matrices rn = n Iq , where q =
d(K + 1) is the total parameter dimension.

                                                                      (n)
   P ROOF. We show that for the sequence of models {Pθ : θ ∈ Θ}, there exists a positive
definite matrix Iθ0 and random vectors ∆n,θ0 converging weakly to N (0, Iθ0 ) such that for
every converging sequence hn → h,
                         (n)
                      dPθ0 +hn /√n                 1 ⊤
                log        (n)
                                      = h⊤
                                         n ∆n,θ 0 − h Iθ 0 h + oPθ(n) (1),         n → ∞.
                         dPθ0                      2               0



Setup. Let Wi = (Zi , Yi ), where Zi = (Xi , ti ). Under Condition (A), the design pairs Zi
are i.i.d. with distribution Q. Conditional on the design sequence and oracle partition, the
response vectors Y1 , . . . , Yn are independent across observations. Within each observation,
the component responses are also conditionally independent under the working model. There-
fore, the joint observations W1 , . . . , Wn are i.i.d. under Pθ .
   Because the design distribution Q does not depend on θ , its density cancels from the
                                     (n)
likelihood ratio. Consequently, Pθ0 -almost surely,
                                       (n)                (n)
                                     dPθ              dPθ ( · | Z)
                                       (n)
                                           (Z, Y) =       (n)
                                                                       (Y),
                                     dPθ0             dPθ0 ( · | Z)
and therefore
                                       (n)                      (n)
                                     dPθ                  dPθ ( · | Z)
                               log     (n)
                                           (Z, Y) = log         (n)
                                                                            (Y).
                                     dPθ0                 dPθ0 ( · | Z)

                                                                                                      19

Accordingly, the LAN expansion may be established using the conditional working log-
likelihood, while probabilities, expectations, and stochastic convergence are taken under the
joint random-design model.
   The
     √ oracle partition is determined at θ 0 and is held fixed under the local perturbation θ 0 +
hn / n. In particular, the partition is not redetermined as θ varies in the Taylor expansion.
   Let
                                   ∑︂ (C)                     ∑︂ (D)
                ℓi (θ; Yi , Zi ) =    ℓij (θ j ; Yij , Zi ) +   ℓij (θ j ; Yij , Zi )
                                    j∈Ci                            j∈Di

denote the conditional working log-likelihood contribution of observation i. The full working
log-likelihood is
                                                  n
                                                 ∑︂
                                      ℓn (θ) =         ℓi (θ; Yi , Zi ).
                                                 i=1

Because Q is parameter-free, the joint log-likelihood ratio is
                       (n)
                    dPθ0 +hn /√n      n [︃ (︃
                                     ∑︂                       )︃                    ]︃
                                                   hn
(39)          log            (n)
                                   =      ℓi θ 0 + √ ; Yi , Zi − ℓi (θ 0 ; Yi , Zi ) .
                       dPθ0                         n
                                     i=1

   Let si (θ 0 ) = ∇θ ℓi (θ 0 ; Yi , Zi ) and Hi (θ 0 ) = ∇2θ ℓi (θ 0 ; Yi , Zi ) denote the observation-
level score and Hessian derived in Section 2.
Taylor expansion.
          √         Because θ 0 is an interior point of Θ and hn → h, the perturbed parameter
θ 0 + hn / n lies in a fixed neighborhood of θ 0 for all sufficiently large n. Therefore, a
second-order Taylor expansion of each observation-level log-likelihood contribution gives:
        (︃                   )︃
               hn                                      1                 1 ⊤
(40) ℓi θ 0 +  √    ; Yi , Zi − ℓi (θ 0 ; Yi , Zi ) = √ h⊤  si (θ 0 ) +   h Hi (θ 0 )hn + Ri,n ,
                  n                                     n n             2n n
where Ri,n is the third order remainder. Summing over i = 1, . . . , n yields
                               (n)            [︄     n
                                                                 ]︄
                           dPθ0 +hn /√n          1 ∑︂
                                            ⊤
                       log         (n)
                                        = hn √          si (θ 0 )
                               dPθ0               n
                                                    i=1
                                          ⏞         ⏟⏟            ⏞
                                                            Term 1
                                                         n
                                                            [︄       ]︄
                                                  1 ⊤ 1 ∑︂
                                                 + hn       Hi (θ 0 ) hn
                                                  2   n
                                                        i=1
                                                  ⏞       ⏟⏟            ⏞
                                                                    Term 2
                                                      n
                                                     ∑︂
(41)                                             +         Ri,n .
                                                     i=1
                                                     ⏞ ⏟⏟ ⏞
                                                       Term 3

   We first establish that the expectation defining Iθ0 is finite, and then analyze each term.
Finiteness and convergence of the information. By Conditions (A), (B), and (D), the covari-
ates are bounded, the exposures are bounded above and away from zero, and the parameter
space is a compact subset of the valid parameter space. Consequently, there exist constants
0 < rmin < rmax < ∞ and 0 < νmin < νmax < ∞ such that, for every observation i and com-
ponent j , rij,0 = exp(Xi⊤ βj,0 )ti ∈ [rmin , rmax ] and νj,0 ∈ [νmin , νmax ] almost surely.

20
                                                         (C)
  For a normal contribution, every entry of Ii (θ j,0 | Zi ) in Equation (14) is bounded
because it is a continuous function of (rij,0 , νj,0 , Xi ) over a compact set.
  For a NB contribution, the only term requiring additional consideration satisfies
                           [︂                        ]︂
   0 ≤ ψ (1) (rij,0 ) − Eθ0 ψ (1) (Yij + rij,0 ) | Zi ≤ ψ (1) (rij,0 ) ≤ sup    ψ (1) (r) < ∞.
                                                                              r∈[rmin ,rmax ]

                             (D)
All remaining entries of Ii (θ j,0 | Zi ) in Equation (7) are bounded over the same compact
set.
   Because d and K are fixed, there exists MI < ∞ such that ∥Ii (θ 0 | Zi )∥F ≤ MI al-
most surely. Hence, EQ [∥Ii (θ 0 | Zi )∥F ] < ∞. Thus, the population information matrix
Iθ0 = EQ [Ii (θ 0 | Zi )] is finite. Condition (E) further ensures that Iθ0 ≻ 0.
   Because the design pairs Zi are i.i.d. and the oracle partition is a measurable function of
Zi at θ 0 , the conditional information matrices Ii (θ 0 | Zi ) are i.i.d.. Applying the strong law
of large numbers (Durrett, 2010, Theorem 2.4.1) entrywise gives
                              n
                          1 ∑︂                 a.s.
                               Ii (θ 0 | Zi ) −−→ EQ [Ii (θ 0 | Zi )] = Iθ0 .
                          n
                             i=1

Term 1. Now, define the central sequence
                                                          n
                                                 1 ∑︂
(42)                                   ∆n,θ0 := √     si (θ 0 ).
                                                  n
                                                         i=1

Term 1 in Equation (41) is therefore h⊤    n ∆n,θ 0 .
   By the conditional score identity in Section 2, Eθ0 [si (θ 0 ) | Zi ] = 0. The law of total expec-
tation therefore gives Eθ0 [si (θ 0 )] = 0. Similarly, the law of total variance and the conditional
information identity give
              Varθ0 [si (θ 0 )] = EQ [Varθ0 (si (θ 0 ) | Zi )] = EQ [Ii (θ 0 | Zi )] = Iθ0 .
   The central limit theorem requires only finite second moments, and Varθ0 [si (θ 0 )] = Iθ0
was shown finite above.
   Because the joint observations (Zi , Yi ) are i.i.d., the multivariate central limit theorem
(van der Vaart, 1998, Proposition 2.27) gives
                                                  d
(43)                                     ∆n,θ0 −→ N (0, Iθ0 ) .
     Since hn → h, Slutsky’s theorem (van der Vaart, 1998, Lemma 2.8(ii)) gives
                                   h⊤           ⊤
                                    n ∆n,θ 0 = h ∆n,θ 0 + oP (n) (1),
                                                                  θ0


and hence
                                                 (︂            )︂
                                             d
                                   h⊤ ∆
                                    n n,θ 0 −→ N    0, h⊤
                                                          Iθ0 h   .

Term 2. By the conditional information identity established in Section 2,
                                   Eθ0 [Hi (θ 0 ) | Zi ] = −Ii (θ 0 | Zi ).
Taking expectations over the joint design distribution Q gives
                            Eθ0 [Hi (θ 0 )] = −EQ [Ii (θ 0 | Zi )] = −Iθ0 .
Conditions (A), (B), and (D), together with the explicit Hessian expressions in Section 2, im-
ply Eθ0 [∥Hi (θ 0 )∥F ] < ∞. The normal Hessian entries are polynomials of degree at most two
in Yij with coefficients uniformly bounded over the compact design and parameter sets. The

                                                                                             21

NB Hessian entries involve terms growing at most linearly or logarithmically in Yij , together
with polygamma terms uniformly bounded for rij,0 ≥ rmin > 0. The required moments are
therefore finite.
   Because the joint observations Wi = (Zi , Yi ) are i.i.d., the weak law of large numbers
(van der Vaart, 1998, Proposition 2.16) applied entrywise gives
                            n
                         1 ∑︂               (n)
                                           Pθ 0
                                Hi (θ 0 ) −−− → Eθ0 [Hi (θ 0 )] = −Iθ0 .
                         n
                              i=1
Since hn → h, the continuous mapping theorem gives
                            [︄ n           ]︄
                       1 ⊤ 1 ∑︂                  (n)
                                                Pθ 0  1
(44)                     hn       Hi (θ 0 ) hn −−− → − h⊤ Iθ0 h.
                       2      n                       2
                                      i=1
Equivalently,
                           [︄ n           ]︄
                        1 ⊤ 1 ∑︂                 1
(45)                     h       Hi (θ 0 ) hn = − h⊤ Iθ0 h + oP (n) (1).
                        2 n n                    2             θ0
                                i=1
Term 3. Because θ 0 ∈ int(Θ) and hn → h, there exists a compact neighborhood N ⊂
int(Θ) of√θ 0 such that, for all sufficiently large n, the line segment joining θ 0 and
θ 0 + hn / n is contained in N .
   The oracle partition is held fixed in the Taylor expansion. On N , the normal and NB
log-likelihood contributions are three times continuously differentiable with respect to θ .
Moreover, Conditions (A), (B), and (D) imply that there exists a nonnegative random variable
Mi satisfying
                       ⃦                   ⃦
                   sup ⃦D3 ℓi (θ; Yi , Zi )⃦ ≤ Mi and Eθ [Mi ] < ∞.
                                                  op             0
                       θ∈N
    For the normal contributions, the third derivatives are bounded by polynomials of degree
at most two in the response, with coefficients uniformly bounded over N and the support
of the design. For the NB contributions, the third derivatives involve polygamma functions
evaluated at Yij + rij and rij , together with terms growing at most linearly or logarithmically
in Yij . Since rij is bounded away from zero and the NB response has moments of every finite
order uniformly over the compact parameter and design sets, the required integrable envelope
exists.
    By the multivariate Taylor theorem (Keener, 2010, Appendix A.5), the third-order remain-
der satisfies
                                                    ∥hn ∥3
                                        |Ri,n | ≤          Mi .
                                                    6n3/2
Because hn → h, the sequence {∥hn ∥} is bounded. Moreover, because Wi = (Zi , Yi ) are
i.i.d., the envelope variables Mi are also i.i.d., and the weak law of large numbers (van der
Vaart, 1998, Proposition 2.16) gives
                                      n
                                   1 ∑︂         (n)
                                              Pθ 0
                                         Mi −−−  → Eθ0 [Mi ] < ∞.
                                   n
                                      i=1
In particular,
                                             n
                                       1 ∑︂
                                            Mi = OP (n) (1).
                                       n           θ0
                                            i=1
Consequently,
                 ⃓        ⃓                    (︄ n    )︄
                 ⃓∑︂
                   n      ⃓ ∥h ∥3 ∑︂
                                   n
                                         ∥hn ∥3 1 ∑︂
                 ⃓        ⃓   n
(46)             ⃓   Ri,n ⃓ ≤        Mi = √          Mi = oP (n) (1).
                 ⃓        ⃓ 6n3/2         6 n n             θ0
                 i=1                   i=1                 i=1

22

Conclusion. Combining the Taylor expansion (41), the central-sequence convergence (43),
the quadratic-term expansion (45), and the remainder bound (46), we obtain
                              (n)
                           dPθ0 +hn /√n                1 ⊤
                     log        (n)
                                          = h⊤
                                             n ∆n,θ 0 − h Iθ 0 h + oPθ(n) (1),
                              dPθ0                     2               0



where
                                             n
                                      1 ∑︂            d
                             ∆n,θ0 = √     si (θ 0 ) −→ N (0, Iθ0 ) .
                                       n
                                            i=1

Condition (E) ensures that Iθ0 ≻ 0. Therefore, the sequence of joint random-design work-
               (n)
ing models
     √      {Pθ : θ ∈ Θ} is locally asymptotically normal at θ 0 , with norming matrices
rn = n Iq , central sequence ∆n,θ0 , and limiting information matrix Iθ0 . This verifies As-
sumption 1.

     6.2. Verification of Assumption 2 (Convergence of Jacobian function).

   A SSUMPTION 2 (Convergence of Jacobian√ function in the generalized fiducial density).
There exists a sequence Dn > 0 with Dn n → ∞, and a σ -finite measure, absolutely con-
tinuous with respect to the Lebesgue measure on ∥θ − θ 0 ∥ ≤ Dn , with density π such that as
n → ∞,
                                             |J(y, θ) − π(θ)| Pθ0
                                    sup                       −−→ 0.
                               θ:∥θ−θ 0 ∥≤Dn     J(y, θ)

     P ROOF. Because θ 0 ∈ int(Θ), choose a fixed D > 0 such that
                              BD := {θ ∈ Rq : ∥θ − θ 0 ∥ ≤ D} ⊆ Θ.
We verify √the assumption on this fixed ball by taking Dn ≡ D . This choice is admissible
because D n → ∞, and convergence on BD is stronger than the stated requirement. The
oracle partition is determined at θ 0 and held fixed throughout the proof.
   For each component j , define IijC := 1{j ∈ Ci } and
                                        (︄ (β)        )︄
                                           wij (θ)Xi
                              gij (θ) =       (ν)        ∈ RK+1 ,
                                            wij (θ)
where
            (β)        1                             (ν)               νj µij (θ) + (νj + 2)Yij
           wij (θ) =     {Yij + µij (θ)}     and   wij (θ) = −                                  .
                       2                                                      2νj (νj + 1)
Only observations for which IijC = 1 contribute rows to the continuous Jacobian block Jj .
Consequently,
                                                         n
                                                        ∑︂
                                  1                 1
(47)                   Vˆ︁j (θ) := Jj (θ)⊤ Jj (θ) =              IijC gij (θ)gij (θ)⊤ .
                                  n                 n
                                                           i=1

Its population counterpart under the true joint random-design model is
                                            [︂                 ]︂
(48)                         Vj (θ) := Eθ0 IijC gij (θ)gij (θ)⊤ .

                                                                                                23

By the block-diagonal structure established in Proposition 3,
                                           ∏︂d √︂
                                J(y, θ) =         det Vˆ︁j (θ).
                                              j=1

We define the candidate limiting density by
                                               d √︂
                                              ∏︂
(49)                                π(θ) :=           det Vj (θ).
                                              j=1

We verify the required uniform relative convergence in four steps.

Step 1: Uniform convergence of the Jacobian Gram matrices.
   For every component j , the map θ ↦−→ IijC gij (θ)gij (θ)⊤ is continuous on BD almost
surely. The oracle indicator IijC is fixed at θ 0 and therefore does not vary with θ .
   By Conditions (A), (B), and (D), the covariates and exposures are bounded and the pa-
rameter values range over a compact subset of the valid parameter space. Hence, uniformly
over θ ∈ BD , the quantities µij (θ), νj , and νj−1 are bounded. Since the Jacobian weights are
affine in Yij with uniformly bounded coefficients, there exists a constant Cg < ∞ such that
                                 ⃦                   ⃦
                                 ⃦                   ⃦
                          sup ⃦IijC gij (θ)gij (θ)⊤ ⃦ ≤ Cg (1 + Yij2 ).
                          θ∈BD                         F

On the event {IijC = 1}, the response follows the normal component of the working model
at θ 0 . Conditions
                 [︂ (A), (B), and
                               ]︂ (D) imply that its mean and variance are uniformly bounded.
Therefore, Eθ0 Iij (1 + Yij ) < ∞. Thus, the matrix-valued function in (47) is continuous
                    C        2

in θ and admits an integrable envelope uniformly over BD .
   Because the joint observations Wi = (Zi , Yi ) are i.i.d., and the class {IijC gij (θ)gij (θ)⊤ :
θ ∈ BD } has compact index set, is almost surely continuous in θ , and admits an integrable
envelope, it is Glivenko–Cantelli (van der Vaart, 1998, Example 19.8). Applied entrywise,
this gives
                            ⃦                ⃦
                            ⃦                ⃦ a.s.
(50)                   sup ⃦Vˆ︁j (θ) − Vj (θ)⃦ −−→ 0         for every j.
                       θ∈BD                     F

  Continuity of θ ↦−→ Vj (θ) on Θ, and hence on BD , was established in the proof of
Lemma 4.

Step 2: Uniform positive definiteness and determinant convergence.
  By Lemma 4, for every active component j there exists κj > 0 such that
(51)                               inf λmin {Vj (θ)} ≥ κj > 0.
                                  θ∈Θ

In particular, because BD ⊆ Θ,
                                   inf λmin {Vj (θ)} ≥ κj > 0.
                                 θ∈BD

  For symmetric matrices, Weyl’s inequality (Franklin, 2000, Chapter 6.7, Theorem 2) gives
                 ⃓    (︂       )︂              ⃓ ⃦                   ⃦
                 ⃓                             ⃓ ⃦                   ⃦
                 ⃓λmin Vˆ︁j (θ) − λmin (Vj (θ))⃓ ≤ ⃦Vˆ︁j (θ) − Vj (θ)⃦ .
                                                                           op

Since the operator norm is bounded by the Frobenius norm, (50) and (51) imply
                              {︃         (︂     )︂ κ }︃
                                            ˆ︁        j
(52)                      Pθ0 inf λmin Vj (θ) ≥          −→ 1.
                                 θ∈BD                2

24

Thus, with probability approaching one, Vˆ︁j (θ) is positive definite uniformly over BD . In
particular,
                              √︂                (︂ κ )︂(K+1)/2
                                                    j
(53)                      inf    det Vˆ︁j (θ) ≥                > 0.
                         θ∈BD                      2
  Because the determinant is a polynomial in the matrix entries, and the matrices Vˆ︁j (θ)
and Vj (θ) are uniformly bounded on BD with probability approaching one, (50) gives
                                     Pθ 0
supθ∈B | det Vˆ︁j (θ) − det Vj (θ)| −−→
         D
                                          0. Moreover, det Vj (θ) ≥ κK+1 and, on the event in
                                                                     j
(52), det Vˆ︁j (θ) ≥ (κj /2)
                          √
                             K+1 , so both determinants are bounded below by (κ /2)K+1 > 0,
                                                                               j
on which range x ↦−→ x is Lipschitz. Hence
                                        ⃓ √︁                 ⃓
                                        ⃓                    ⃓
                                        ⃓ det Vj (θ)         ⃓ Pθ 0
(54)                               sup ⃓⃓ √︂             − 1⃓⃓ −−→  0.
                                  θ∈BD ⃓    det Vˆ︁j (θ)     ⃓


Step 3: Convergence of the full Jacobian ratio.
   Let An denote the event that Vˆ︁j (θ) is positive definite uniformly over BD for every j . By
(52), Pθ0 (An ) → 1. Define
                                                 √︁
                                                    det Vj (θ)
                                   Rj,n (θ) := √︂                .
                                                    det Vˆ︁j (θ)
On An ,
                                                       ⃓                ⃓
                                      ⃓            ⃓ ⃓       d          ⃓
                    |J(y, θ) − π(θ)| ⃓⃓     π(θ) ⃓⃓ ⃓⃓      ∏︂          ⃓
                                    = ⃓1 −         ⃓ = ⃓1 −    Rj,n (θ)⃓⃓ .
                        J(y, θ)            J(y, θ)     ⃓                ⃓
                                                              j=1

Equation (54) gives
                                               Pθ
                                                0
                           sup |Rj,n (θ) − 1| −−→ 0       for every j.
                           θ∈BD

Since d is fixed, the product of d terms each converging uniformly to 1 also converges uni-
formly to 1. Combined with Pθ0 (An ) → 1, this gives
                                          |J(y, θ) − π(θ)| Pθ0
                                  sup                      −−→ 0.
                             θ:∥θ−θ 0 ∥≤D     J(y, θ)


Step 4: The limiting density π is well defined.
   By Lemma 4, each Vj (θ) is uniformly positive definite on Θ. Together with continuity of
θ ↦→ Vj (θ), this implies that the function π in (49) is continuous and strictly positive on Θ,
and hence on the compact set BD . It is therefore bounded and Lebesgue-integrable on BD ,
and hence defines a finite, and therefore σ -finite, measure absolutely continuous with respect
to Lebesgue measure. This verifies Assumption 2.

     6.3. Verification of Assumption 3 (Mass of limiting measure).

  A SSUMPTION 3 (Mass of limiting measure).           The limiting density π(θ) is continuous
and positive at θ 0 .

                                                                                              25

  P ROOF. Recall from (49) that
                                            d √︂
                                           ∏︂
                                  π(θ) =           det(Vj (θ)).
                                           j=1

Step 4 of the proof of Assumption 2 established that π is continuous and strictly positive on
BD . Since θ 0 ∈ BD , it follows in particular that π is continuous at θ 0 and π(θ 0 ) > 0, which
verifies Assumption 3.

  6.4. Verification of Assumption 4 (Likelihood splitting).

   A SSUMPTION 4 (Likelihood splitting). There exist finite measures Pθ1 , Pθ2 absolutely
continuous with respect to the Lebesgue measure having densities p1 (y, θ), p2 (y, θ), respec-
tively, such that
                                  p(y, θ) = p1 (y, θ)p2 (y, θ).
Moreover, there exists a finite measure on θ , absolutely continuous with respect to the
Lebesgue measure, with density γ(θ) so that for the same sequence Dn as in Assumption 2,
as n → ∞,
                        (︁                                    )︁
                    Pθ0 p2 (y, θ)J(y, θ)1{∥θ−θ0 ∥>Dn } ≤ γ(θ) → 1.

    P ROOF. Fix an arbitrary reference parameter θ † ∈ Θ and let H := Pθ† denote the distribu-
tion of one joint observation Wi = (Zi , Yi ) under that parameter. Conditional on the design,
the normal density is strictly positive on R and the NB probability mass function is strictly
positive on N0 . Because the oracle partition and the design distribution Q do not depend on
θ , it follows that
                    Pθ ≪ H         and      H ≪ Pθ           for every θ ∈ Θ.
We use H ⊗n as the dominating measure on the full sample space, which is permitted by
Remark 2. Define the full-data density
                                             (n)         n
                                                      ∏︂ dPθ
                                          dPθ
                           pn (w, θ) :=         (w) =        (wi ),
                                          dH ⊗n          dH
                                                        i=1

and set p1n (w, θ) := pn (w, θ) and p2n (w, θ) :≡ 1. Both are densities of finite measures with
                        1,(n)    (n)
respect to H ⊗n , and Pθ      = Pθ . It remains to exhibit the integrable envelope γ , for which
we need a bound on the normalized Jacobian that holds uniformly over Θ with probability
tending to one.

High-probability bound for the Jacobian. Recall that
                      d √︂
                     ∏︂                                 n
                                                     1 ∑︂ C
           J(y, θ) =       det Vˆ︁j (θ),  Vˆ︁j (θ) =      Iij gij (θ)gij (θ)⊤ .
                                                     n
                         j=1                                  i=1

Because ∥gij (θ)gij (θ)⊤ ∥F = ∥gij (θ)∥2 , and Conditions (A), (B), and (D) uniformly bound
the design, exposure, component means, dispersions, and inverse dispersions over θ ∈ Θ, the
constant Cg of Step 1 of the proof of Assumption 2 may be taken uniformly over all of Θ, so
that
                                sup ∥gij (θ)∥2 ≤ Cg (1 + Yij2 ).
                                θ∈Θ

26

Consequently,
                                                               n
                                                              ∑︂
                                                Cg
(55)                          sup tr Vˆ︁j (θ) ≤                     IijC (1 + Yij2 ).
                              θ∈Θ               n
                                                              i=1

On the event {IijC = 1}, the true working distribution of Yij is normal, with mean and variance
uniformly bounded under Conditions (A), (B), and (D). Hence
                                      [︁             ]︁
                           Lj := Eθ0 IijC (1 + Yij2 ) < ∞,
and Lj does not depend on i because the observations are i.i.d.. The strong law of large
numbers (Durrett, 2010, Theorem 2.4.1) gives
                                             n
                                   1 ∑︂ C                 a.s.
                                         Iij (1 + Yij2 ) −−→ Lj ,
                                   n
                                     i=1
                                                        ∑︁
so for each of the finitely many components j , n1 ni=1 IijC (1 + Yij2 ) ≤ Lj + 1 for all suffi-
ciently large n, almost surely. Setting MV := Cg maxj≤d (Lj + 1), which is finite because d
is fixed, and combining with (55), we obtain
                       (︃                                              )︃
                   (n)
(56)              Pθ0 sup tr Vˆ︁j (θ) ≤ MV for every j ∈ {1, . . . , d} −→ 1.
                        θ∈Θ

  Each Vˆ︁j (θ) is a positive semidefinite (K + 1) × (K + 1) matrix, so its eigenval-
ues λ1 , . . . , λK+1 are nonnegative. The arithmetic–geometric mean inequality (Casella and
Berger, 2002, Example 4.7.8) applied to these eigenvalues gives
                               K+1
                                        {︄      K+1
                                                       }︄K+1 {︄             }︄K+1
                               ∏︂            1 ∑︂               tr Vˆ︁j (θ)
                      ˆ︁
                  det Vj (θ) =     λl ≤             λl      =                     .
                                           K +1                  K +1
                           l=1                           l=1
Therefore, on the event in (56),
                                                 (︃          )︃d(K+1)/2
                                                       MV
                       sup J(y, θ) ≤                                        =: CJ < ∞,
                       θ∈Θ                            K +1
and consequently
                                        (︃                             )︃
                                (n)
(57)                           Pθ0           sup J(y, θ) ≤ CJ               −→ 1.
                                             θ∈Θ


Construction of the dominating density. Define γ(θ) := CJ 1Θ (θ). By Condition (D), Θ
is compact and therefore has finite Lebesgue measure, so
                              ∫︂
                                   γ(θ) dθ = CJ Leb(Θ) < ∞,
                                   Rq
and γ is the density of a finite measure absolutely continuous with respect to Lebesgue mea-
sure on the parameter space. Because p2n (w, θ) ≡ 1, on the event in (57) we have, for every
θ ∈ Θ,
                    p2n (w, θ)J(y, θ)1{∥θ−θ0 ∥>Dn } ≤ CJ 1Θ (θ) = γ(θ).
It follows that
             (n) (︁                                                   )︁
            Pθ0 p2n (w, θ)J(y, θ)1{∥θ−θ0 ∥>Dn } ≤ γ(θ) for every θ ∈ Θ −→ 1.
Thus, the required likelihood splitting and domination condition hold, which verifies As-
                       1,(n)    (n)
sumption 4. Because Pθ       = Pθ , the full-sample tests of the next subsection verify both
inequalities in Assumption 5.

                                                                                                            27

  6.5. Verification of Assumption 5 (Exponentially consistent tests).

   A SSUMPTION 5 (Exponentially consistent tests). For every ϵ > 0, there exists a sequence
of tests δn and constants c1 , c2 > 0 such that for ∥θ − θ 0 ∥ ≥ ϵ,
                                                         2                                              2
Pθ0 δn → 0    and    Pθ (1 − δn ) ≤ e−c1 n(∥θ−θ0 ∥ ∧1)             and    Pθ1 (1 − δn ) ≤ e−c2 n(∥θ−θ0 ∥ ∧1) ,
where Pθ1 is the measure with density p1 (y, θ) from Assumption 4.

  P ROOF. We use likelihood-ratio tests and exponential moment bounds based on the
Hellinger affinity. By the proof of Assumption 4,
                                                1,(n)        (n)
(58)                                         Pθ         = Pθ ,
so the tests may be constructed from all observations W1 , . . . , Wn , with Wi = (Zi , Yi ), and
                                                                                     1,(n)
the resulting type-I and type-II bounds under the full model apply identically to Pθ .
   Let pθ (w) denote a density of one joint observation Wi under the joint random-design
working model, with respect to the dominating measure ΛW of Remark 2. Because the de-
sign distribution Q does not depend on θ , likelihood ratios depend only on the conditional
response densities. In particular,
                                        pθ (z, y)   pθ (y | z)
                                                  =
                                        pθ0 (z, y) pθ0 (y | z)
wherever the ratio is defined.

Step 1: Identifiability of the joint working model.
    We first show that Pθ = Pθ0 implies θ = θ 0 . Because the design distribution Q is the
same under every parameter value, equality of the joint distributions implies equality of the
conditional response distributions for Q-almost every design value z = (x, t).
    Fix a component j . The oracle partition is determined at θ 0 and is held fixed as θ varies.
Consequently, for a given design value z , the same component family is used under θ and
θ 0 : either both conditional distributions are NB or both are normal.
    Under either component family, the conditional mean and variance are
                                                                                      (︃      )︃
                exp(x⊤ βj )t           2          exp(x⊤ βj )t(1 + νj )                    1
 µj (z; θ j ) =                and σj (z; θ j ) =                       = µj (z; θ j ) 1 +       .
                    νj                                     νj2                             νj
Equality of the conditional distributions implies equality of their first two moments. Hence,
for Q-almost every z ,
                    µj (z; θ j ) = µj (z; θ j,0 )   and      σj2 (z; θ j ) = σj2 (z; θ j,0 ).
Because the conditional means are strictly positive,
                               1    σj2 (z; θ j ) σj2 (z; θ j,0 )      1
                         1+       =              =                =1+      .
                               νj   µj (z; θ j ) µj (z; θ j,0 )       νj,0
Hence, νj = νj,0 , and equality of the conditional means then gives
                                    exp(x⊤ βj )t = exp(x⊤ βj,0 )t.
Since t > 0 almost surely, x⊤ (βj − βj,0 ) = 0 Q-almost surely. Therefore,
                    [︃{︂               }︂2 ]︃
                          ⊤
             0 = EQ Xi (βj − βj,0 )           = (βj − βj,0 )⊤ E[Xi Xi⊤ ](βj − βj,0 ).

28

Condition (C)(i) gives E[Xi Xi⊤ ] ≻ 0, and hence βj = βj,0 . Applying this argument to every
component j ∈ {1, . . . , d} gives θ = θ 0 . Thus, the joint working model is identifiable.

Step 2: Uniform separation in Hellinger affinity.
  For θ, θ ′ ∈ Θ, define the one-observation Hellinger affinity
                                         ∫︂ √︁
                           ρ(θ, θ ′ ) :=       pθ (w)pθ′ (w) dΛW (w).

Because the design distribution is common to all parameter values, this affinity may equiva-
lently be written as
                              ∫︂ [︃∫︂ √︁                             ]︃
                         ′
                   ρ(θ, θ ) =            pθ (y | z)pθ (y | z) dΛz (y) dQ(z).
                                                     ′




   The affinity satisfies 0 ≤ ρ(θ, θ ′ ) ≤ 1. Moreover, ρ(θ, θ ′ ) = 1 if and only if the two prob-
ability measures are equal. By identifiability, ρ(θ, θ 0 ) < 1 whenever θ ̸= θ 0 .
   The map θ ↦−→ ρ(θ, θ 0 ) is continuous on Θ. Fix a design value z and let θ m → θ . For
each component, the normal density and the NB probability mass function are continuous in
the parameter, so pθm (· | z) → pθ (· | z) pointwise (we suppress z in what follows), and each
integrates to one
                ∫︁ with respect to Λz . Scheffé’s √ lemma
                                                        √ (Billingsley, 1995, Theorem 16.12)
therefore gives |pθm − pθ | dΛz → 0. Since ( a − b)2 ≤ |a − b| for a, b ≥ 0, the Cauchy–
Schwarz inequality (Casella and Berger, 2002, Theorem 4.7.3) gives
           ⃓ ∫︂                  ∫︂                 ⃓ (︂ ∫︂           √           )︂1/2
           ⃓ √                       √              ⃓        √
           ⃓      pθm pθ0 dΛz −          pθ pθ0 dΛz ⃓ ≤     ( pθm − pθ )2 dΛz
                                                            (︂ ∫︂                     )︂1/2
                                                       ≤            |pθm − pθ | dΛz           −→ 0,

so the conditional affinity is continuous in θ for every z . It is bounded by one, so integrat-
ing over the common design distribution Q preserves continuity by dominated convergence
(Keener, 2010, Theorem 2.5) with the constant envelope.
   Fix ϵ > 0 and define the compact alternative
                                Θϵ := {θ ∈ Θ : ∥θ − θ 0 ∥ ≥ ϵ} .
Since Θ is compact, Θϵ is compact. By continuity and identifiability,
(59)                                 ρϵ := sup ρ(θ, θ 0 ) < 1.
                                           θ∈Θϵ


Step 3: Pairwise likelihood-ratio tests.
  Fix θ ′ ∈ Θϵ . Define the log-likelihood ratio based on the full sample of n observations by
                                                 n
                                                ∑︂          pθ′ (Wi )
                                     Tn,θ′ :=         log             .
                                                            pθ0 (Wi )
                                                i=1

Consider the likelihood-ratio test
                                      δn,θ′ := 1{Tn,θ′ ≥ 0}.
Under the null distribution, Markov’s inequality (van der Vaart, 1998, Example 2.6) gives
             (n) (︁        )︁    (n) (︁                )︁    (n) [︁           ]︁
           Pθ0 δn,θ′ = 1 = Pθ0 exp{Tn,θ′ /2} ≥ 1 ≤ Eθ0 exp{Tn,θ′ /2} .

                                                                                                                              29

Because the observations are i.i.d.,
                                                        n
                                                                       [︄{︃               }︃1/2 ]︄
                    (n) [︁          ]︁                 ∏︂                     pθ′ (Wi )
                   Eθ0 exp{Tn,θ′ /2} =                       Eθ0                                     = ρ(θ ′ , θ 0 )n .
                                                                              pθ0 (Wi )
                                                       i=1

It follows that
                                         (n) (︁            )︁
(60)                                 Pθ0          δn,θ′ = 1 ≤ ρ(θ ′ , θ 0 )n ≤ ρnϵ .
                           (n)
  Similarly, under Pθ′ , Markov’s inequality (van der Vaart, 1998, Example 2.6) applied to
exp{−Tn,θ′ /2} gives
                        (n) (︁      )︁     (n) (︁                      )︁
                      Pθ′ δn,θ′ = 0 ≤ Pθ′ exp{−Tn,θ′ /2} ≥ 1
                                           (n) [︁                  ]︁
                                       ≤ Eθ′ exp{−Tn,θ′ /2}
                                          n
                                                  [︄{︃           }︃ ]︄
                                         ∏︂            pθ0 (Wi ) 1/2
                                       =     Eθ′
                                                       pθ′ (Wi )
                                                                 i=1

                                                        = ρ(θ ′ , θ 0 )n
                                                        ≤ ρnϵ .
Thus, for every fixed θ ′ ∈ Θϵ , the likelihood-ratio test has exponentially decreasing type-I
and type-II errors. It remains to combine these pairwise tests into a single test that is uniform
over the composite alternative Θϵ .

Step 4: Uniformization over the composite alternative.
  For θ, θ ′ ∈ Θ, define the cross-affinity moment
                           [︄{︃            }︃1/2 ]︄ ∫︂      {︃         }︃
                  ′             p θ   (W )                     pθ0 (w) 1/2
           κ(θ, θ ) := Eθ           0
                                                   = pθ (w)                dΛW (w).
                                pθ′ (W )                       pθ′ (w)

At θ = θ ′ ,
                                                  ∫︂               {︃               }︃1/2
                                 ′       ′                              pθ0 (w)
                            κ(θ , θ ) =                pθ (w)
                                                         ′                                  dΛW (w)
                                                                        pθ′ (w)
                                                  ∫︂ √︁
                                             =            pθ0 (w)pθ′ (w) dΛW (w)

                                             = ρ(θ ′ , θ 0 )
                                             ≤ ρϵ
                                             < 1.
For every fixed θ ′ ∈ Θϵ , the map θ ↦−→ κ(θ, θ ′ ) is continuous in a neighborhood of θ ′ . Be-
cause pθ′ appears in the denominator, this requires an integrable envelope rather than point-
wise continuity alone. The oracle partition and the support of each component distribution are
fixed as θ varies, so, conditional on the design, the integrand factorizes across components
and it suffices to dominate each factor.
   For a normal contribution, the dependence on y is exp{−cij (θ)y 2 + O(|y|)}, where
                      1              1                       1                                        1               1
       cij (θ) =     2 (θ) + 4σ 2 (θ ) − 4σ 2 (θ ′ ) ,                           cij (θ ′ ) =     2 (θ ′ ) + 4σ 2 (θ ) > 0.
                   2σij        ij 0        ij                                                   4σij           ij 0

30

For a NB contribution, the dependence on y is bounded by a polynomial multiple of
                        [︄         {︃           }︃ ]︄y
                                      bj (θ 0 ) 1/2
                            bj (θ)                     ,  bj (θ) = (1 + νj )−1 ,
                                      bj (θ ′ )
                                     √︁
whose base at θ = θ ′ equals bj (θ 0 )bj (θ ′ ) < 1. The polynomial bound follows from the
corresponding ratios of Gamma functions.
   Both cij and the base of the geometric factor are continuous in θ . Moreover, Condi-
tions (A), (B), and (D) imply that the conditional means, variances, shape parameters, and
dispersions are bounded above and below by positive constants, uniformly over the compact
design and parameter sets. On a sufficiently small neighborhood of θ ′ , the normal factors are
therefore dominated by an integrable envelope of the form exp{−c0 y 2 + C0 |y|} with c0 > 0,
while the NB factors are dominated by a polynomial times a geometric sequence whose rate
is bounded strictly below one, uniformly in the design. Since the number of components is
fixed, the product of these componentwise envelopes is integrable. Integration with respect to
the design probability measure Q preserves this domination, and the dominated convergence
theorem (Keener, 2010, Theorem 2.5) therefore gives the required local continuity.
   Choose a constant ρ̄ satisfying ρϵ < ρ̄ < 1. For each θ ′ ∈ Θϵ , continuity of κ(θ, θ ′ ) and
the inequality κ(θ ′ , θ ′ ) ≤ ρϵ < ρ̄ imply that there exists an open neighborhood Uθ′ of θ ′ such
that
(61)                                    sup κ(θ, θ ′ ) ≤ ρ̄.
                                       θ∈Uθ′
               {︁                   }︁
The collection Uθ′ : θ ′ ∈ Θϵ is an open cover of the compact set Θϵ . Hence, there exist
finitely many centers θ (1) , . . . , θ (L) ∈ Θϵ such that
                                                     L
                                                    ⋃︂
                                         Θϵ ⊆            Uθ(ℓ) .
                                                ℓ=1

For each center θ (ℓ) , define
                                               n
                                              ∑︂          pθ(ℓ) (Wi )
                                    Tn,ℓ :=         log
                                                          pθ0 (Wi )
                                              i=1

and
                                      δn,ℓ := 1{Tn,ℓ ≥ 0}.
Define the composite test
                                        δn := max δn,ℓ .
                                                1≤ℓ≤L

Under the null, the union bound and (60) give
                                         L
                                        ∑︂
                         (n)                    (n)
(62)                   Pθ0 (δn = 1) ≤         Pθ0 (δn,ℓ = 1) ≤ Lρnϵ −→ 0.
                                        ℓ=1

Now fix θ ∈ Θϵ . Choose ℓ ∈ {1, . . . , L} such that θ ∈ Uθ(ℓ) . Since δn ≥ δn,ℓ ,
                         (n)              (n)                      (n)
                       Pθ (1 − δn ) ≤ Pθ (1 − δn,ℓ ) = Pθ (Tn,ℓ < 0) .

                                                                                             31

Applying Markov’s inequality (van der Vaart, 1998, Example 2.6) to exp{−Tn,ℓ /2} gives
                            (n)                        (n)
                        Pθ (Tn,ℓ < 0) ≤ Eθ [exp{−Tn,ℓ /2}]
                                         n
                                              [︄{︃             }︃ ]︄
                                        ∏︂         pθ0 (Wi ) 1/2
                                      =    Eθ
                                                   pθ(ℓ) (Wi )
                                                  i=1

                                               = κ(θ, θ (ℓ) )n
                                               ≤ ρ̄n ,
where the final inequality follows from (61). Consequently,
                                                 (n)
(63)                                    sup Pθ (1 − δn ) ≤ ρ̄n .
                                        θ∈Θϵ


Step 5: Exponential form of the bounds.
                                                   1,(n)                (n)
   By (58), the bounds established above apply to Pθ     as well as to Pθ . In particular, (62)
gives
                                           (n)
                                         Pθ0 δn ≤ Lρnϵ −→ 0,
and (63) gives, uniformly over θ ∈ Θϵ ,
                                  (n)                    1,(n)
(64)                          Pθ (1 − δn ) = Pθ                    (1 − δn ) ≤ ρ̄n .
  Let a := − log ρ̄ > 0, so that ρ̄n = exp(−an). Because ∥θ − θ 0 ∥2 ∧ 1 ≤ 1,
                                           {︁    (︁            )︁}︁
                         exp(−an) ≤ exp −an ∥θ − θ 0 ∥2 ∧ 1 .
Thus, taking c1 = c2 = a > 0, Equation (64) gives, for every θ ∈ Θϵ ,
                         (n)              {︁       (︁             )︁}︁
                       Pθ (1 − δn ) ≤ exp −c1 n ∥θ − θ 0 ∥2 ∧ 1
and
                         1,(n)                   {︁    (︁               )︁}︁
                       Pθ         (1 − δn ) ≤ exp −c2 n ∥θ − θ 0 ∥2 ∧ 1
                                                             (n)
uniformly over ∥θ − θ 0 ∥ ≥ ϵ. Together with Pθ0 δn −→ 0, this verifies Assumption 5.

   Conclusion. Assumptions 1–5 are the five regularity conditions of Theorem 3.1 of Borg-
ert and Hannig (2026), verified above under Conditions (A)–(E). √  That theorem therefore
applies to the hybrid working model with norming matrices rn = n Iq , central sequence
∆n,θ0 and information Iθ0 , which is the statement of Theorem 5.

   7. Simulation Study: Full Coverage Results. Section 5.2 summarizes the coverage
sweep by regime. Table 1 of this supplement gives the individual cells: empirical cover-
age of the 95% generalized fiducial intervals for each regime, parameter and sample size.
The flat-prior Bayesian comparator agrees closely enough that a second panel would be un-
informative: fit to the same datasets, the two differ by at most 0.004 in coverage and 1.2%
in median interval width in every cell. In the sparse regime the fiducial intervals are from the
discrete construction (Section 8.3 of this supplement).

32

                                                               Sample size n
                     Regime         Parameter           50      100      200      500
                                    Intercept         0.951    0.948     0.946   0.945
                                    β1 (continuous)   0.948    0.959     0.945   0.950
                                    β2 (group A)      0.952    0.955     0.942   0.958
                     Sparse
                                    β3 (group B)      0.952    0.949     0.949   0.954
                                    ν                 0.951    0.953     0.947   0.947
                                    Average           0.951    0.953     0.946   0.951
                                    Intercept         0.954    0.938     0.946   0.941
                                    β1 (continuous)   0.941    0.940     0.943   0.940
                                    β2 (group A)      0.949    0.951     0.943   0.936
                     Borderline
                                    β3 (group B)      0.949    0.952     0.935   0.931
                                    ν                 0.948    0.931     0.938   0.936
                                    Average           0.948    0.942     0.941   0.937
                                     Intercept         0.949 0.941 0.951 0.945
                                     β1 (continuous) 0.949 0.948 0.949 0.952
                                     β2 (group A)      0.951 0.942 0.946 0.946
                        Heavy
                                     β3 (group B)      0.949 0.951 0.942 0.948
                                     ν                 0.951 0.941 0.951 0.945
                                     Average           0.950 0.944 0.948 0.947
                                                   TABLE 1
  Empirical coverage of 95% generalized fiducial intervals by regime, parameter and sample size (R = 2000
 replications per cell, Monte Carlo standard error approximately 0.005). Regimes are ordered by count, as in
                                                   Table 2.


                                                         Sample size n
                              Parameter          50      100      200      500
                              Intercept        0.915 0.889 0.843 0.714
                              β1 (continuous)  0.949 0.944 0.949 0.941
                              β2 (group A)     0.952 0.944 0.955 0.945
                              β3 (group B)     0.954 0.947 0.952 0.941
                              ν                0.901 0.876 0.830 0.689
                                                  TABLE 2
 Empirical coverage of 95% generalized fiducial intervals in the borderline regime when each observation is
assigned by its own realized count (R = 2000 replications per cell, Monte Carlo standard error approximately
                                                   0.005).


Assignment by the realized count. Table 2 of this supplement repeats the borderline design
of Section 5.2 (ν = 0.05, R = 2000 replications per cell) with each observation assigned to
the normal component when its own count reaches τ = 500, rather than when its expected
count does. About 49% of observations are assigned to the normal component at every sample
size. Coverage of the intercept and the dispersion falls steadily with n, while the slopes stay
near nominal. Because assignment by the response selects the observations with positive
errors into the normal component, the working likelihood is biased, and the bias does not
shrink as the sample size grows. The three fits whose chains did not move on the first attempt
were refit, and all converged.
Convergence in the partition-rule comparison. Of the 25,999 hybrid fits behind Table 2,
those with Rˆ︁ > 1.05 or with no Rˆ︁ were refit with four chains and a longer warmup, and
the 118 that still had not converged were excluded. Ninety-one are oracle fits in the heavy
regime with ν ≤ 0.008, concentrated enough that retaining them would lower the heavy-

                                                                                              33

regime oracle cells by 0.005, 0.016, 0.016 and 0.022 at n = 50, 100, 200 and 500. Every
other cell moves by less than 0.002. The remaining 27 are 13 heavy-regime fits under the
other three rules, four borderline fits and the 10 sparse fits described below. The 22,001
entirely NB fits come from the 7,175 datasets on which at least one rule assigned nothing to
the normal component, and all are included. Of these, 62 had a log ν chain whose effective
sample size fell below 0.8 times that of the coefficients. In the sparse regime all 10 excluded
hybrid fits are mean-rule fits with ν ≤ 0.008 and every observation assigned to the normal
component.

   8. Computation of the Discrete Generalized Fiducial Distribution. This section sup-
ports Section 2.1. It proves Lemma 1 and describes the Metropolis–Hastings (MH) sampler
used for the 26 entirely discrete bins of the application in Section 6, together with its vali-
dation against exact draws from the definition. It then reports the diagnostics for those bins
and compares the discrete construction with the flat-prior posterior on (β, log ν), both in the
application and in the simulation study of Section 5.1. The code supplement contains the
MH sampler, the single-site Gibbs sampler used as a reference at small n, the exact rejection
sampler and the high-precision recomputation of the proposals the MH sampler could not
evaluate.

   8.1. Setting and Selection Rule. Fix an entirely discrete component and suppress its in-
dex, so θ = (β ⊤ , ν)⊤ , y ∈ Nn0 and u ∈ (0, 1)n . Write λ = log ν . Computations take place on
a bounded parameter set
                                   Θ = (−b, b)K × (λlo , λhi ),
with b = 100 and (λlo , λhi ) = (−10, 0) in the application and in every simulation cell of
Section 5.1. The bounds sit more than eight standard deviations from every fitted distribution,
and no chain state reached either bound of λ or any bound of β in any run. Both are checked
on every chain (Section 8.6 of this supplement). The validation problems of Section 8.4 of
this supplement are small enough that the fiducial distribution reaches lower dispersions, and
there (λlo , λhi ) = (−6, 6), stated with each table. With Q(y, u) = {θ ∈ Θ ∏︁: GD (u, θ) = y}
and B(θ) = {u : GD (u, θ) = y}, let S = {u : Q(y, u) ̸= ∅} and L(θ) = i fNB (yi | θ).
   At fixed ν , each observation constrains the linear predictor ηi = Xi⊤ β through
                        FNB (yi − 1; eηi ti , ν) < ui ≤ FNB (yi ; eηi ti , ν).
Since FNB (y; µ, ν) is decreasing in µ, this places ηi in a window
                                   ηilo (ui , λ) < ηi ≤ ηihi (ui , λ)
whose endpoints solve
                (︁       lo              )︁                 (︁      hi              )︁
           FNB yi − 1; eηi (ui ,λ) ti , ν = ui ,         FNB yi ; eηi (ui ,λ) ti , ν = ui ,
with ηilo (ui , λ) = −∞ when yi = 0. Hence
                         Q(y, u) = {(β, λ) : λ ∈ I(u), β ∈ Pu (λ)},
where Pu (λ) = {β : ηilo (ui , λ) < Xi⊤ β ≤ ηihi (ui , λ) ∀i, |βk | < b ∀k} is a convex polytope
and I(u) = {λ ∈ (λlo , λhi ) : Pu (λ) has nonempty interior}, which differs from the set where
Pu (λ) is merely nonempty only at endpoints of its pieces, a set of λ of measure zero. The
set I(u) is a union of disjoint open intervals, which we call its pieces, and |I(u)| denotes its
total length. The selection rule is
(65)            V :      λ ∼ Uniform(I(u)),              β | λ ∼ Uniform(Pu (λ)),
with density vu (β, λ) = {|I(u)| volK Pu (λ)}−1 on Q(y, u) with respect to dβ dλ.

34

     8.2. Proof of Lemma 1. The proof uses two facts.
(i) θ ∈ Q(y,∏︁
             u) (︁if and only if u ∈ B(θ), since]︁ each restates GD (u, θ) = y.
(ii) B(θ) = i FNB (yi − 1; θ), FNB (yi ; θ) has Lebesgue measure L(θ). In particular
    P (U⋆ ∈ S) ≥ L(θ) > 0 for every θ ∈ Θ, so the conditioning below is well defined.

     P ROOF. On Θ × [0, 1]n define
                                            vu (θ) 1{u ∈ B(θ)}
                                p(θ, u) =                      .
                                                P (U⋆ ∈ S)
We show that p is a probability density, that its u-marginal is uniform on S with conditionals
V (· | Q(y, u)), and hence that its θ -marginal is the discrete GFD.
   The u-marginal. By (i) the indicator equals 1{θ ∈ Q(y, u)}, so fixing u and integrating
over θ gives 1/P (U⋆ ∈ S) when u ∈ S , because vu is a probability density supported on
Q(y, u), and 0 otherwise. The u-marginal of p is therefore uniform on S , and p integrates to
one.
   The conditionals. Dividing p by that marginal shows that, given u ∈ S , the conditional
density of θ is vu , which is the selection rule V (· | Q(y, u)).
   Identification. The discrete GFD is by definition the law of V (Q(y, U⋆ )) given U⋆ ∈ S ,
which is exactly the law of θ under p. Its density is therefore the θ -marginal of p,
                                 ∫︂
                         1                                         L(θ)       [︁      ]︁
        r(θ | y) =       ⋆
                                     vu (θ) 1{u ∈ B(θ)} du =        ⋆
                                                                           Eθ vU (θ) ,
                     P (U ∈ S)                                  P (U ∈ S)
the last equality by (ii), with U ∼ Uniform(B(θ)).

   8.3. The Sampler. Lemma 1 exhibits r(θ | y) as the θ -marginal of a joint density on
Θ × S , which suggests sampling the pair. Sampling (θ, u) directly is awkward, because
a proposal that moves θ must move u with it: the support constraint u ∈ B(θ) ties the two
together, and the reverse move must recover the uniforms the forward move started from. The
difficulty disappears
                  (︁ if each uniform is recorded]︁ not by its value but by its position within its
cell: the interval FNB (yi − 1; θ), FNB (yi ; θ) in which ui must lie for θ to reproduce yi . Let
               ui = φθ (w)i = FNB (yi − 1; θ) + wi fNB (yi | θ),       wi ∈ (0, 1).
For fixed θ the map φθ     carries (0, 1)n onto B(θ) with Jacobian determinant L(θ), so the
density of (θ, w) is
                       q(θ, w) ∝ L(θ) vφθ (w) (θ)         on Θ × (0, 1)n ,
whose θ -marginal is r(θ | y): for fixed θ , w ∼ Uniform(0, 1)n makes U = φθ (w) uniform
on B(θ), so
                    ∫︂
                                                   [︁     ]︁
                           q(θ, w) dw ∝ L(θ) Eθ vU (θ) ∝ r(θ | y)
                       (0,1)n

by Lemma 1. The expectation is what the lemma identifies as the correction to the likelihood,
and the sampler never computes it: the chain samples (θ, w) jointly, and keeping only the
θ values integrates w out. In these coordinates, the support no longer depends on θ : w can
be held fixed while θ moves, every uniform following it, and the reverse move is the same
map run backwards. Algorithm 1 alternates a move of this kind with a refresh of a block
of w. Both are MH moves on (θ, w) with invariant distribution q , so the recorded θ values
converge in distribution to r(θ | y), up to the piece-location approximation discussed below.
No separate Jacobian term enters the acceptance ratios, because the Jacobian L(θ) of w ↦→ u
is already part of q . In the w-move the likelihood cancels and only v changes.

                                                                                                                35

Algorithm 1 Metropolis–Hastings sampler for the discrete GFD of (β, ν)
 1: Input: counts y, design rows X1 , . . . , Xn ∈ RK , exposures t1 , . . . , tn ; the maximum likelihood estimate
    θ̂ = (β̂, λ̂) and its inverse observed information Σ̂; the parameter set Θ; number of steps S; block size
    m = max(1, ⌊n/10⌋); scan spacing h
 2: Start: Set θ ← θ̂. Draw w ∼ Uniform(0, 1)n until q(θ, w) > 0. Set ζ ← log q(θ, w).
 3: for s = 1 to S do
        Move θ, keeping every ui at the same relative position in its cell.
 4:     Draw θ ′ ∼ g
 5:     if θ ′ ∈ Θ then
 6:          ζ ′ ← log q(θ ′ , w)
                                                  ′
 7:          Accept θ ′ with probability min{1, eζ −ζ g(θ)/g(θ ′ )}; on acceptance set θ ← θ ′ , ζ ← ζ ′
 8:     end if
        Move w, keeping θ fixed.
 9:     Choose m indices B ⊂ {1, . . . , n} uniformly at random, without replacement; set w′ ← w and redraw
    wi′ ∼ Uniform(0, 1) for i ∈ B
10:     ζ ′ ← log q(θ, w′ )
                                                ′
11:     Accept w′ with probability min{1, eζ −ζ }; on acceptance set w ← w′ , ζ ← ζ ′
12:     Record θ
13: end for
14: Output: the S recorded values of θ

15: procedure log q(θ, w)
16:    u ← φθ (w)                                                      ▷ the uniforms at these relative positions
17:    Find the pieces of I(u) and their total length |I(u)| ▷ return −∞ if λ lies in none of them or |I(u)| = 0
18:    Compute volK Pu (λ)                                                ▷ return −∞ if the computation fails
19:    return log L(θ) − log |I(u)| − log volK Pu (λ)
20: end procedure


   The θ -proposal is a multivariate t distribution with five degrees of freedom, centered at the
maximum likelihood estimate with scale matrix 1.32 times its estimated covariance, so that its
spread is 1.3 times the estimated standard deviations: g = t5 (θ̂, 1.32 Σ̂), drawn independently
of the current state. The center and scale place most proposals where the target has most
of its mass, since the target is close to N (θ̂, Σ̂) at moderate n in our runs (Section 8.5 of
this supplement). The heavy tails and the factor 1.3 make sure the proposal also reaches
wherever the target does. An independence sampler with a proposal narrower than its target
can get stuck in the tails (Mengersen and Tweedie, 1996). The θ -move was accepted at a
median rate of 0.52 in the simulations at n = 50 and 0.54 in the application at n = 216.
Locating pieces. To find the pieces of I(u), we test whether Pu (λ) has interior at a grid of
λ values spaced h apart across (λlo , λhi ), and also at the current λ, which is always feasible.
Each run of consecutive feasible test points is one piece, and its endpoints are found by a root
search between the last feasible point and the first infeasible one on either side. The piece
containing the current λ is therefore always found, however narrow. A second piece can be
missed only if it fits entirely between two grid points, and two pieces separated by a gap
narrower than h are read as one. The chain is exact for the target in which |I(u)| is the length
the scan finds. The only thing the scan can get wrong is a missed or a merged second piece.
Every run records the narrowest piece it found away from the current λ, to be compared with
h. The volume of Pu (λ) is computed with the box constraints |βk | < b included as faces.
These bind only when the design rows of the positive-count observations fail to span RK ,
which did not occur in any run reported here.
Numerical guards. A proposal whose log q cannot be evaluated, because λ is not located
in any piece or the volume cannot be computed, is rejected. Both failures happen only when
Pu (λ) is too thin for the solver, which is where vu is largest, so such a rejection could in

36

principle discard a proposal that should have been accepted. We therefore record, for each,
how large vu′ (θ ′ ) would have needed to be for acceptance, and check the rejections by re-
computing the cells, u′ , I(u′ ), the polytope volume and both likelihoods in 50-digit arith-
metic, which gives the acceptance probability each proposal truly had. In the validation, 1,272
of 256,000 θ -proposals were rejected this way and no w-proposal was. The least demand-
ing would have needed log vu′ (θ ′ ) ≥ 33.8. Recomputing all 147 that needed less than 100
gave true acceptance probabilities of at most 3 × 10−12 . The other 1,125 would have needed
log vu′ (θ ′ ) ≥ 100, against at most 20.7 at any state the chains held, so these proposals would
have been rejected in any case.
    Second pieces of I(u) arise when a second, widely separated dispersion regime is compat-
ible with every count. They are rare: in 4,000 exact draws of u at n = 4, none had a second
piece at a scan spacing of 0.005, the Gibbs chain met two in 20,000 sweeps and the MH
chains 12 in 256,000 states, and none was found in any simulation replication or application
bin. The scan spacing was h = 0.02 in the validation and h = 0.25 in the simulations and the
application. In a pilot of eight replications at each of n = 50 and n = 500, spacings of 0.05,
0.1 and 0.25 gave identical chains, as they must when no feasible set has a second piece.
    The single-site Gibbs sampler of Hannig, Iyer and Wang (2007), which updates one ui at
a time and then applies V , targets the same joint density and is the more efficient choice at
small n, where its effective sample size is a third to two thirds of the chain length. At n = 216
it is not, for the reason given in Section 2.1: on application bins its draws moved across less
than a tenth of a posterior standard deviation in several hundred sweeps.
Implementation. The samplers are written in Python with NumPy and SciPy (Harris et al.,
2020; Virtanen et al., 2020). The NB distribution function is evaluated through the regu-
larized incomplete beta function (scipy.special.betainc), and the cell endpoints in
rij implied by each ui are found by bisection on the log scale. Feasibility of Pu (λ) and a
point in its interior come from a Chebyshev-center (maximum-slack) linear program, solved
with HiGHS (Huangfu and Hall, 2018) through highspy. The pieces of I(u) are brack-
eted by the scan and each end is located by Brent’s method on the program’s slack. The
polytope volume is computed by vertex enumeration with Qhull (Barber, Dobkin and Huh-
danpaa, 1996), through scipy.spatial.HalfspaceIntersection, after whitening
by the Cholesky factor of Σ̂. The maximum likelihood estimate that centers the t proposal
is obtained by BFGS on the NB log-likelihood, and the 50-digit recomputations of rejected
proposals use mpmath (The mpmath development team, 2026). The Gibbs sampler draws β
by hit-and-run (Smith, 1984) and shares the linear-program and piece-location code with the
MH sampler. The reference sampler of Section 8.4 shares no code with either: it enumerates
the polygon’s vertices directly and draws β by area-weighted triangulation. Package versions
are listed in the code supplement.

   8.4. Validation. The reference is rejection sampling from the definition: draw U⋆ ∼
Uniform(0, 1)n , keep it if Q(y, U⋆ ) ̸= ∅, and apply V of (65), with λ uniform on the ex-
act feasible set and β uniform on the polytope by area-weighted triangulation. It shares no
code with the sampler, and it is feasible only for very small n, because the probability that a
uniform draw is consistent with the data falls rapidly with n: at n = 4, 13% of draws were
kept. A second reference run with independent seeds agrees with the first to within sam-
pling noise (offsets of at most 0.027 reference standard deviations, standard error 0.022, and
Kolmogorov–Smirnov (KS) distances of at most 0.024, against a 95% point of 0.030).
   Table 3 of this supplement compares the sampler and the Gibbs sampler with the reference
on a problem with a zero count, chosen so that the fiducial distribution sits about one refer-
ence standard deviation from the maximum likelihood estimate. Both samplers agree with the
reference to within sampling noise. The Gibbs offsets are within one standard error of zero

                                                                                                             37

                                                                   Parameter
              Sampler      Quantity                  β0                β1              log ν
              Reference    Mean (sd)           −0.96 (1.09)       0.46 (0.43)      −3.18 (1.58)
                           Offset (sd units)      −0.017             0.025             0.005
              Gibbs
                           KS distance             0.026             0.019             0.011
              MH           Offset (sd units)   0.019 (0.015) 0.025 (0.014) 0.041 (0.025)
                                                    TABLE 3
  Validation on n = 4, K = 2, y = (8, 27, 2, 0), log ν ∈ (−6, 6), b = 100. The reference row gives means and
standard deviations of 4,000 exact draws. Offsets are differences of means in reference standard deviations. The
Gibbs sampler gives 20,000 sweeps, and the first 20% are discarded. Its effective sample sizes are about 9,300,
 4,900 and 10,900, so the offsets it would show from sampling noise alone have standard errors of about 0.02,
and its KS distances have 95% points of 0.026, 0.029 and 0.025. The sampler of Section 8.3 of this supplement
 is pooled over 16 independent chains of 16,000 steps, with between-chain standard errors in parentheses. The
                              text explains why no KS distance is reported for it.


and its KS distances are at or below their 95% points, with β0 at the edge. The MH offsets
are within two between-chain standard errors of zero.
   At these sample sizes the sampler’s error is reported from independent chains with distinct
seeds rather than from effective sample sizes. A single chain at n = 4 occasionally remains
for hundreds of steps in states where I(u) is very short and vu correspondingly large, and
its effective sample size, estimated from the excursions the chain happened to take, then
understates its error. For the same reason a KS distance computed from one such chain is not
interpretable, and none is reported for the sampler. This behavior requires a single move to
change vu by a large fraction of its spread, which does not occur at n = 216 (Section 8.6 of
this supplement).

   8.5. Algorithmic Cost. The sampler’s cost per step grows roughly linearly in n, from
about 0.2 seconds at n = 50 to 1.9 seconds at n = 500 in the simulation study, and a fit takes
about three orders of magnitude longer than the corresponding Stan fit. In the sparse regime of
Section 5.1, a single chain per fit suffices: the effective sample size of log ν had median 0.99
times that of the coefficients. The 41 replications (0.51%) below 0.8 are included, since none
has a log ν effective sample size below 857 and excluding them would change no coverage
cell by more than 0.002. Fit to the same datasets, the discrete GFD and the flat-prior posterior
agree in coverage to within 0.004 and in median interval width to within 1.2% in every cell,
and the fiducial means sit below the posterior’s by 0.074, 0.049, 0.034 and 0.022 posterior
standard deviations for log ν at n = 50, 100, 200 and 500 (0.040 to 0.011 for β0 ), vanishing
at an observed rate of n−1/2 . No replication was capped or had an active box constraint, and
no state had a second piece of I(u).

    8.6. Application: Diagnostics and Comparison. The 26 entirely discrete bins have n =
216, K = 4, minimum counts 39–674, no zero counts, and positive-count design rows of
full rank, so the box never binds. Each was fit with two independent chains of 6,000 steps
(first 1,200 discarded), with (λlo , λhi ) = (−10, 0) and b = 100, giving about 2,000 effective
draws per coordinate per chain, with the effective sample size of log ν between 0.92 and 1.16
times that of the coefficients in every bin. Every scan of the feasible λ-set found a single
interval, and the draws of log ν span [−6.40, −2.77], so no chain approached a bound on λ.
Of the 312,000 θ -proposals across the 52 chains, 16 could not be evaluated and were rejected
by the guards, as was one w-proposal. For 14 of the 16, acceptance would have required
log vu′ (θ ′ ) at least 195 above the largest value the chain held. Recomputing the other two

38

                                       Intercept       Age    Forward     Midfielder      log ν
               Mean shift (sd units)    −0.013      +0.001        +0.008        +0.009 −0.023
               Standard error            0.004        0.004         0.004         0.004      0.004
               sd ratio (se 0.003)       1.000        1.003         1.001         1.002      1.004
                                                    TABLE 4
Fiducial minus flat-prior-posterior means in posterior standard deviations, pooled over 26 bins and two chains,
                 with standard errors, and the ratio of fiducial to posterior standard deviation.


in 50-digit arithmetic, as for the validation, gave acceptance probabilities of 5 × 10−71 for
one and 0.69 for the other, a proposal whose polytope was ordinary but which the solver
failed to evaluate. That chain therefore held its state for one of its 6,000 steps where it would
probably have moved. The difference of each coordinate’s mean between the two chains
matched that predicted from their effective sample sizes (root-mean-square ratio 1.07 over
the 130 comparisons), so the Monte Carlo errors reported from these chains are reliable.
   For the same bins we also fit the flat-prior posterior on (β, log ν), i.e. the NB likelihood
under Lebesgue measure on the unconstrained scale, which is the Stan model of the main
analysis with no continuous rows and hence no Jacobian term. By Lemma 1 this posterior
is the discrete GFD without the factor Eθ [vU (θ)], so the comparison measures that factor’s
effect. Table 4 of this supplement reports, pooled over the 26 bins and both chains, the shift of
the fiducial mean from the posterior mean in units of the posterior standard deviation and the
ratio of standard deviations. The shift is small, reproduced by both chains, and structured:
log ν moves down by about 0.02 standard deviations, the intercept by about 0.01, and the
position contrasts up by about 0.01. Widths are unchanged, and bin-to-bin variation of the
shift beyond Monte Carlo error is about 0.005 standard deviations. In individual bins the
log ν shift ranges from −0.063 to +0.006. Recomputing the sign declarations and effect
summaries of Sections 6.3–6.4 with the posterior draws in place of the fiducial draws for
these bins changes one Benjamini–Hochberg (BH) declaration (an age bin that the posterior
draws declare and the fiducial draws do not), and no reported effect changes by more than
0.004.

     9. Application Robustness Checks.

    9.1. Athlete-Level Permutation Check. For each of the 100 permutations of the athletes’
position labels, and separately of their mean ages, described in Section 6.3, the partition was
recomputed, all 100 bins were refit, and BH at level 0.05 was applied. The active bins were fit
by Hamiltonian Monte Carlo with shorter chains than the main analysis (four chains of 1,000
draws after 500 warmup), and the entirely discrete bins by the sampler of Section 8.3 of this
supplement with one chain of 3,000 steps. On the observed data these settings reproduce the
main analysis’s counts to within one bin. With the shorter chains, 85 of the 7,320 active-bin
fits under position permutations and 82 of 7,438 under age permutations had R   ˆ︁ > 1.05. They
are retained, and excluding them from the BH count changes no null median by more than
1.5 bins.
    Table 5 of this supplement gives the results. The observed counts are unremarkable against
these null distributions, and the largest estimated contrasts are likewise within the null range
(0.14 and 0.29 observed against null medians of 0.22 and 0.26 for forward and midfielder).
With three labels assigned to 17 athletes, any assignment yields bins in which the labeled
groups differ, and a model that counts 216 sessions resolves those differences as significant.

                                                                                                              39

        Permuted     Covariate     Observed     Null distribution (100 permutations)     #{null ≥ obs}
                                                Median       IQR     Max     Pr(≥ 1)
        Position     Forward              23         31    16–50       76        0.97                60
                     Midfielder           48       27.5    12–47       85        0.94                24
                     Age                  19       25.5    13–40       69        0.96                65
        Age          Age                  19       28.5 13–48           81         0.92             65
                     Forward              23         35 30–40           58         0.99             91
                     Midfielder           48         45 43–47           58         1.00             23
                                                    TABLE 5
  Number of bins declared significant under the working model (BH at level 0.05) when the athletes’ position
labels, or their mean ages, are permuted across the 17 athletes and the whole procedure is rerun. “Observed” is
  the count on the unpermuted data at the reduced sampler settings used for the permutations. Pr(≥ 1) is the
                            fraction of permutations with at least one significant bin.


   9.2. Sensitivity to the Partition Threshold. Figure 6 places substantial mass near ω = 10,
so we refit the per-bin model at ω = 7 and ω = 15. The number of entirely discrete bins is
16 and 50, against 26 at ω = 10. The numbers of bins with a significant age, forward and
midfielder effect under the working model (Section 6.3) are 13, 25 and 50 at ω = 7, and 21,
13 and 48 at ω = 15, against 18, 23 and 48 at ω = 10. The midfielder results are stable. The
forward count falls only at ω = 15, where half the bins become entirely discrete: six of the
ten bins it loses are mixed bins at ω = 10 that become entirely discrete at ω = 15. The age
count rises with the threshold: 13 of the 18 age bins declared at ω = 10 are declared at ω = 7,
and 17 of them at ω = 15, where four more are added.

                                               REFERENCES
BARBER , C. B., D OBKIN , D. P. and H UHDANPAA , H. (1996). The Quickhull algorithm for convex hulls. ACM
    Transactions on Mathematical Software 22 469–483.
B ILLINGSLEY, P. (1995). Probability and Measure, 3rd ed. John Wiley & Sons, New York.
B ORGERT, J. E. and H ANNIG , J. (2026). A Bernstein–von Mises Theorem for Generalized Fiducial Distributions.
    Bayesian Analysis. Advance publication. https://doi.org/10.1214/26-BA1618
C ASELLA , G. and B ERGER , R. L. (2002). Statistical Inference, 2 ed. Duxbury Press, Pacific Grove, CA.
D URRETT, R. (2010). Probability: Theory and Examples, 4 ed. Cambridge Series in Statistical and Probabilistic
    Mathematics. Cambridge University Press, Cambridge.
F ISHER , R. A. (1941). The Negative Binomial Distribution. Annals of Eugenics 11 182–187.
    https://doi.org/10.1111/j.1469-1809.1941.tb02284.x
F RANKLIN , J. N. (2000). Matrix Theory. Dover Publications, Mineola, NY.
H ANNIG , J., I YER , H. K. and WANG , C. M. (2007). Fiducial Approach to Uncertainty Assessment Accounting
    for Error Due to Instrument Resolution. Metrologia 44 476–483. https://doi.org/10.1088/0026-1394/44/6/006
H ANNIG , J., I YER , H., L AI , R. C. S. and L EE , T. C. M. (2016). Generalized Fiducial Infer-
    ence: A Review and New Results. Journal of the American Statistical Association 111 1346–1361.
    https://doi.org/10.1080/01621459.2016.1165102
H ARRIS , C. R. et al. (2020). Array programming with NumPy. Nature 585 357–362.
H ARVILLE , D. A. (1997). Matrix Algebra From a Statistician’s Perspective. Springer, New York.
H UANGFU , Q. and H ALL , J. A. J. (2018). Parallelizing the dual revised simplex method. Mathematical Pro-
    gramming Computation 10 119–142.
K EENER , R. W. (2010). Theoretical Statistics: Topics for a Core Course. Springer Texts in Statistics. Springer,
    New York.
M ENGERSEN , K. L. and T WEEDIE , R. L. (1996). Rates of Convergence of the Hastings and Metropolis Algo-
    rithms. The Annals of Statistics 24 101–121. https://doi.org/10.1214/aos/1033066201
T HE MPMATH DEVELOPMENT TEAM (2026). mpmath: a Python library for arbitrary-precision floating-point
    arithmetic (version 1.4). https://mpmath.org/.
S MITH , R. L. (1984). Efficient Monte Carlo procedures for generating points uniformly distributed over bounded
    regions. Operations Research 32 1296–1308.

40

VAN DER VAART, A. W. (1998). Asymptotic Statistics. Cambridge Series in Statistical and Probabilistic Mathe-
   matics. Cambridge University Press, Cambridge, UK. https://doi.org/10.1017/CBO9780511802256
V IRTANEN , P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. Nature Meth-
   ods 17 261–272.
