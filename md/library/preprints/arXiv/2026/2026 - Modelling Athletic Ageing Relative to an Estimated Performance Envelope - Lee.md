<!-- source: library/preprints/arXiv/2026/2026 - Modelling Athletic Ageing Relative to an Estimated Performance Envelope - Lee.pdf -->
<!-- item: https://arxiv.org/abs/2608.06635 -->
<!-- authors: Dae-Jin Lee -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Modelling Athletic Ageing Relative to an Estimated Performance Envelope

                                           Modelling Athletic Ageing Relative to an Estimated Performance
                                                                      Envelope
                                                                                    Dae-Jin Lee
                                                                  School of Science and Technology, IE University
                                                                    Cardenal Zúñiga S/N, 40003 Segovia, Spain
                                                                               Dae-Jin.Lee@ie.edu
                                                                           ORCID: 0000-0002-8995-8535

                                                                                            Abstract
                                                    Athletic careers yield sparse, irregular longitudinal series: few seasons per athlete, incom-
                                                plete paths, and selection into continued play. Scientific interest often centres on proximity
                                                to peak attainable performance—a ceiling—rather than on the mean trajectory, and on how
arXiv:2608.06635v2 [stat.AP] 10 Aug 2026




                                                that proximity co-varies with the rate of decline. Standard tools address only pieces of this
                                                problem. Linear mixed models describe average ageing; functional principal components
                                                describe dominant modes of variation; shape-invariant models register curves about a mean
                                                template; growth charts estimate population centiles but stop short of individual latent tra-
                                                jectories. We develop RACE (Relative Aging Curves via Envelopes), a two-stage framework
                                                that estimates a population performance envelope as an age-conditional high centile and
                                                then models each athlete as a low-dimensional geometric transformation of that envelope.
                                                STAR (Shape Translation And Rotation) is the Stage 2 mixed model, with parameters for
                                                level, timing, and tempo. Envelope geometry determines which of these parameters are
                                                identifiable when careers are short: near-linear envelopes identify level and tempo only,
                                                whereas curved envelopes identify all three. Embedding STAR in a nonlinear mixed-effects
                                                hierarchy makes the level–tempo association a parameter of the random-effect covariance
                                                rather than a post-hoc correlation of separate fits. Simulations ask whether that association
                                                is recoverable under sparsity, how geometry governs identifiability, and how sensitive results
                                                are to envelope misspecification. Applied to Major League Baseball Statcast sprint speed
                                                and bolt rate, the analysis demonstrates how the proposed embedding separates athletic
                                                level and ageing tempo in Functional Ageing Space, and shows why timing is identifiable for
                                                bolt rate but not for sprint speed.
                                           Keywords: athletic ageing, envelope models, GAMLSS, nonlinear mixed-effects models, shape-
                                           invariant models, sparse longitudinal data

                                           Key Messages

                                            • Sparse athletic careers should be read relative to a performance envelope (ceiling), not
                                              only the mean trajectory.

                                            • Envelope geometry governs which individual ageing parameters—level, timing, tempo—
                                              are identifiable.

                                            • The statistical object of interest is each athlete’s coordinates in Functional Ageing Space
                                              (FAS); the relative longevity index is only a projection of tempo onto a familiar scale.



                                           1    Introduction
                                           How should one characterize individual athletic ageing when careers are short, observations
                                           are irregular, and the scientific target is proximity to peak attainable performance rather than

                                                                                               1

the mean? Professional running metrics illustrate the difficulty. Peak sprint speed and related
indicators reflect near-maximal capacity (Hawley et al., 2014; Tanaka and Seals, 2008; Allen
and Hopkins, 2015), yet each athlete contributes only a handful of seasons; selection and role
changes distort mean curves at older ages (Bradbury, 2009; Fair, 2008); and applied questions
ask how close an athlete sits to the age-specific ceiling and whether higher early level predicts
faster subsequent decline.
    Existing statistical tools answer related but different questions. Linear mixed models esti-
mate average trajectories and random intercepts or slopes; they do not encode ageing relative to
a shared nonlinear performance limit. Functional principal component analysis recovers domi-
nant modes of variation in sparse longitudinal data (Yao et al., 2005; Ramsay and Silverman,
2005), but the modes need not correspond to interpretable level, timing, and tempo relative
to a fixed reference. Shape-invariant nonlinear mixed-effects models register individual curves
about a mean template (Lindstrom and Bates, 1990; Kneip and Gasser, 1992; Kneip and Ram-
say, 2008); they do not take an upper-tail envelope as the reference, nor do they make explicit
how template geometry governs which individual parameters remain identifiable under spar-
sity. Growth-chart methodology and generalized additive models for location, scale and shape
(GAMLSS) centiles (Cole and Green, 1992; WHO Multicentre Growth Reference Study Group,
2006; Rigby and Stasinopoulos, 2005) estimate population reference curves FY−1     |x (τ ) but stop
short of hierarchical individual trajectories and of associations inside a random-effect covari-
ance. Quantile or expectile regressions and stochastic frontier models (Koenker, 2005; Newey
and Powell, 1987; Aigner et al., 1977) offer alternative ceilings, yet they do not by themselves
deliver a sparse-data Stage 2 geometry for level, timing, and tempo.
    The applied problem therefore forces a specific methodological structure. One needs (i) an
interpretable population performance envelope—a functional reference that answers “how good
is attainable at age x?”—and (ii) a low-dimensional model for how individuals deviate from
that envelope when only a few observations are available. We call the resulting two-stage
approach RACE (Relative Aging Curves via Envelopes). Stage 1 estimates the envelope as an
age-conditional high centile. Stage 2 models individuals relative to that envelope; STAR (Shape
Translation And Rotation) is the geometric mixed model used here, with level (α), timing (γ),
and tempo (δ). The envelope is not a preprocessing convenience: it is the statistical reference
object that defines the individual parameters and determines which of them can be learned
from short careers.
    Rather than ranking athletes by performance, we embed each longitudinal trajectory into a
two-dimensional Functional Ageing Space (FAS) defined by level (α) and tempo (δ), with timing
(γ) when the envelope is curved. The statistical object of interest is no longer the trajectory
itself, but its coordinates in that ageing space. The hierarchy of the method is deliberate:

   • RACE: two-stage framework relative to an envelope;

   • Stage 1: the population performance envelope;

   • Stage 2: STAR geometry and hierarchical covariance Σ;

   • STAR parameters (α, γ, δ): identifiable coordinates of individual ageing;

   • Functional Ageing Space (FAS): the identifiable STAR coordinates relative to the fitted
     envelope;

   • relative longevity index (RLI): a derived projection of tempo onto a familiar scale—not
     the methodology.

   Two statistical consequences follow directly from athletic sparsity. First, geometry governs
identifiability: under a near-linear envelope, timing and level are confounded, so the Stage 2



                                                2

model must reduce to level and tempo; under clear curvature, all three parameters are recov-
erable. Second, scientifically central associations—notably the correlation between level and
tempo—should be estimated as parameters of a hierarchical covariance Σ, not as sample corre-
lations of separate player-by-player fits, which are biased under short series.
    We demonstrate the framework on Major League Baseball Statcast sprint speed (continuous;
near-linear envelope) and bolt rate (unit-interval; curved envelope). The application is chosen
because the two metrics stress-test the geometric message under different likelihoods. Beyond
method recovery, the analysis maps athletes in FAS, documents a strong negative level–tempo
association inside Σ, and shows why timing is not identifiable for sprint speed but is for bolt
rate.
    Section 2 states the RACE framework, STAR, FAS, and identifiability. Section 3 situates
RACE relative to existing methodology. Section 4 describes hierarchical estimation. Section 5
reports simulations on correlation recovery, geometry and identifiability, and envelope misspeci-
fication. Section 6 presents the Statcast analysis. Section 7 discusses limitations and extensions.


2     The RACE framework
2.1   Envelope as the statistical reference
In athletic ageing the scientifically natural reference is often an upper functional limit: at each
age, how fast or how often do the best performers run? We take the population envelope to be
an age-conditional high centile,

                                 f (x) = FY−1
                                            |x (τ ),   τ ∈ (0, 1),                             (1)

with τ = 0.95 in the applications—written C95 for the age-conditional 95th centile—so that
roughly 5% of athlete-seasons exceed the ceiling at each age. Modelling deviations from f
answers a different question from modelling deviations from E(Y | x): the former concerns
capacity relative to what is attainable; the latter concerns average behaviour, which selection
into continued play can distort (Bradbury, 2009).
     We estimate (1) by GAMLSS (Rigby and Stasinopoulos, 2005; Rigby et al., 2019), fitting Y |
x ∼ D µ(x), σ(x), . . . with smooth age effects on the distributional parameters and extracting
the fitted quantile function. The target is a growth-chart centile in the LMS/WHO sense (Cole
and Green, 1992; WHO Multicentre Growth Reference Study Group, 2006): a population ceiling
against which sparse careers are later assessed. GAMLSS is the natural distributional-regression
engine for that object (Rigby and Stasinopoulos, 2005; Kneib, 2013).
     Four features matter for athletic envelopes and are not delivered together by a single semi-
parametric quantile fit: age-varying scale (and shape) that borrows strength in a thin upper
tail; family choice matched to support (positive continuous sprint; unit-interval bolt with op-
portunity weights); a monotone-decreasing mean constraint inside the observation model (pbm,
mono = "down"); and a coherent multi-centile fan from one fit (Figure 3). Quantile regression
targets the same F −1 (τ | x) more directly and is a sensitivity check; expectiles are a different
functional (Supplementary Material, Section E). We keep Stage 1 and Stage 2 separate for
the same reason growth charts are separate from individual assessment: Stage 1 estimates a
population ceiling, whereas folding STAR random effects into the centile fit would change that
estimand. Section E also reports P-spline edf and a player-cluster bootstrap that re-estimates
fˆ into Stage 2.




                                                  3

                 Table 1: STAR individual parameters and athletic interpretation.
Symbol                     Name                     Athletic interpretation
αi                         Level                    Vertical shift relative to the ceiling (αi < 0: below
                                                    peak attainable)
γi                         Timing                   Horizontal age shift (earlier/later ageing schedule)
δi                         Tempo                    Log time-scale: δi > 0 slows decline; δi < 0 accel-
                                                    erates it
Source: Structural mean (2); see also Figure 1.



2.2    STAR: geometric Stage 2 for sparse careers
Let fˆ denote the Stage 1 envelope, treated as fixed for estimation of individual parameters. For
athlete i at age xij , STAR specifies
                                                              
                                                  ˆ   x − γi
                                    yi (x) = αi + f              ,                            (2)
                                                      exp(δi )

with observation models matched to the metric: Gaussian errors for continuous sprint speed,
and a Simplex law for bolt rates in (0, 1) (Barndorff-Nielsen and Jørgensen, 1991),
                                             
                                       xij
              Sprint: yij = αi + fˆ             + εij , εij ∼ Normal(0, σε2 ),          (3)
                                     exp(δi )
                                                                               
                                                                    ˆ  xij − γi
                Bolt: Yij ∼ SIMPLEX(µij , σ), logit(µij ) = αi + f                ,     (4)
                                                                       exp(δi )

the latter weighted by competitive opportunities as in Stage 1. Equation (3) omits timing
because the sprint envelope is approximately linear (Section 2.3). The maps have direct athletic
readings (Table 1). When fˆ is locally linear with slope b < 0, the effective annual decline is
b∗i = be−δi . The envelope fˆ enters Stage 2 as a fine age grid with linear interpolation; careers
that push transformed ages outside the observed range use edge-slope extrapolation on a padded
grid (Supplementary Material).
Remark 1 (Interpretable reparameterization). Equation (2) is the structural mean used for
estimation; display need not use (α, γ, δ) alone. Under a locally linear envelope one may report
the equivalent deficit–slope form

                µi (x) = Li + Si (x − x0 ),       Li = fˆ(x0 ) + αi ,   Si = b e−δi = b∗i ,

so that Li is level at a reference age x0 and Si is absolute annual decline (e.g. ft/sec per year).
Equivalently, λi = eδi reads as calendar years per unit of envelope age (λi > 1: slower ageing).
For a curved envelope with peak age x⋆ of fˆ, the individual peak xpeak,i = γi + x⋆ eδi is often
clearer than raw (γi , δi ). These are one-to-one transforms of STAR parameters, not alternative
Stage 2 models; we keep (2) for fitting and geometry. A tempo display relative to µ̂δ appears
later as a derived projection (Section 6.4), not as part of the Stage 2 estimand.
     STAR is a shape-invariant nonlinear mixed-effects model in the sense of Lindstrom and Bates
(1990), with structural mean given by the envelope composed with the maps in (2), population
means as fixed effects, and individual deviations as random effects. Relative to classical shape-
invariant NLME about a mean curve, the template is an upper-tail performance envelope and
an explicit level shift is retained—both required by the athletic question.
     The STAR parameters define the Functional Ageing Space (FAS): each athlete is a point
(αi , δi ) when timing is fixed, or (αi , γi , δi ) when the envelope is curved. FAS is simply the


                                                      4

                           Population envelope f(x)                                                   α : Level shift
                           Upper performance ceiling                                                  Vertical displacement
                                                                                               100
                      90

        Performance                                                                             90




                                                                                 Performance
                      80                                                                        80

                                                                                                70

                      70                                                                        60

                                                                                                50
                            20            25            30          35    40                           20           25            30            35   40
                                                    Age (years)                                                               Age (years)

                                                                                                                         alpha > 0      alpha < 0


                           γ : Timing shift                                                           δ : Tempo of aging
                           Horizontal translation                                                     Time−scaling of the age axis
                                                                                                100
                      90

                      80
        Performance




                                                                               Performance
                                                                                                  0
                      70

                      60
                                                                                               −100
                      50


                            20           25             30          35    40                            20          25            30            35   40
                                                    Age (years)                                                               Age (years)

                                               gamma < 0      gamma > 0                                                   delta < 0     delta > 0




Figure 1: STAR transformations of a population envelope: level (α), timing (γ), and tempo
(δ). Solid: envelope; dashed/dotted: transformed individual trajectories.

identifiable random-effect space of a specific STAR model relative to a specific envelope—
analogous in role to a SITAR or latent growth space—not a claim of a universal ageing geometry.
Population structure in FAS is read from the hierarchical law of the random effects and from
the empirical distribution of BLUPs; displays such as density contours in Section 6.3 visualise
that object.

2.3   Identifiability and envelope geometry
Sparse careers cannot support an arbitrarily rich individual parameter vector. The geometry of
f decides what is recoverable.
Proposition 1 (Linear envelopes). If f (x) = a + bx with b ̸= 0, then
                                                          
                     α + f (x − γ)e−δ = α + a − bγe−δ + be−δ x.

Only an effective intercept and an effective slope are identified: α and γ are confounded. In
particular, timing is not separately recoverable from level.
Proposition 2 (Curved envelopes). Suppose f is twice continuously differentiable on an open
interval containing the transformed ages of interest, with f ′′ not identically zero there, and the
observation design places at least three distinct ages in that interval. Then, for known f and
for true δ in a neighbourhood of 0, (α, γ, δ) are locally identifiable from the structural mean (2)
at that value.
Proofs and regularity details appear in Supplementary Material, Section A. Proposition 1 is
an exact-linearity statement; Proposition 2 is a local injectivity statement near δ = 0. Neither
alone justifies the applied binary choice “near-linear ⇒ fix γ; curved ⇒ free γ” used for sprint
versus bolt. Two bridges are needed.

                                                                               5

     Table 2: Envelope geometry and identifiable STAR parameters under sparse careers.
Envelope geometry                             Identifiable parameters                       Example metric
Near-linear (practically)                     αi , δi (γi fixed)                            Sprint speed
Materially curved                             αi , γi , δi                                  Bolt rate
Source: Propositions 1–2 and the practical near-linearity diagnostic in Section 2.3; finite-sample support from
Simulation Question 2.


From exact to practical near-linearity. Real envelopes are never exactly linear. What
matters under sparse noisy careers is whether a timing shift is distinguishable from a level shift
at the residual scale. Write m(x; θ) = α + f ((x − γ)e−δ ) and let J(x) be the Jacobian of m
in (α, γ, δ) at δ = 0, γ = 0. For an exactly linear f , the first two columns of J are linearly
dependent at every x (Proposition 1). For a mildly curved f , they are formally independent,
but the smallest singular value of a stacked design J(x1 ), . . . , J(xn ) can still be tiny relative to
the observation noise. A simple operational check on the fitted Stage 1 C95 over ages 20–40 is
the residual root-mean-square of a linear fit to fˆ, together with the size of a one-year timing
perturbation relative to the Stage 2 residual scale. For sprint speed the linear approximation
leaves RMS residual ≈ 0.011 ft/sec against Stage 2 σ̂ ≈ 0.42, and a one-year timing shift
has signal-to-noise ratio ≈ 0.3 on a four-age probe design: timing is theoretically free once
f ′′ ̸≡ 0, but practically unrecoverable, so we fix γi = 0. Bolt rate’s C95 on the probability
scale is materially less linear (linear R2 ≈ 0.98 versus > 0.999 for sprint); Stage 2 on the logit-
STAR mean recovers a positive ω̂γ (Section 6.2). Details and the Jacobian construction are in
Supplementary Material, Section A.

From local to applied claims. Proposition 2 does not assert global identifiability over the
full (α, γ, δ) domain used in Table 4. The sprint/bolt contrast in the application is therefore
an empirical consequence of envelope geometry under the fitted Stage 2 models, not a corollary
of local injectivity alone. Simulation Question 2 (Section 5) supplies the missing bridge: under
exact linear truth, γi collapses to a fixed reference; under quadratic and Gompertz truth with
matched sparsity, γi is recovered. We treat the propositions as geometry diagnostics that justify
the Stage 2 parameterisation, and the simulation as the finite-sample warrant for reading Table 4
as more than a local statement.
     The practical message for athletic data is then summarized in Table 2 and Figure 2:
     Figure 2 is a schematic of Propositions 1–2, not a critique of the STAR formulation (2). Both
coloured curves in each panel are valid STAR maps; what changes is whether distinct parameter
triples produce distinct trajectories. Panel (a) shows why timing is not separately recoverable
under an exactly linear ceiling, and why a near -linear ceiling behaves the same way in practice
once noise swamps the weak curvature signal. That is why sprint Stage 2 fixes γi = 0 and retains
(αi , δi )—a deliberate reduction under Proposition 1 and the practical diagnostic above, not a
modelling failure. Panel (b) keeps (α, δ) fixed and varies only γ: under material curvature the
mistimed path cannot be absorbed by level or tempo, so all three parameters can be separated
when enough distinct ages are observed. The sprint–bolt contrast in the application is therefore
a geometric fact about the envelope, not merely a difference in ni , and not evidence against
STAR.
Remark 2 (Why this matters for ageing). Sprint speed declines nearly linearly over ages 20–40
at the residual scale of Stage 2, so asking for a separate “timing of ageing” parameter is not
an estimation failure—it is the content of Proposition 1 made operational. Bolt rate’s curved
ceiling makes timing meaningful (Proposition 2, with finite-sample support from Simulation
Question 2). Envelope shape is therefore part of the scientific model, not a tuning detail.



                                                      6

                    (a) Linear envelope: (α, γ) confounded                                          (b) Curved envelope: (α, γ, δ) separable

                                                                                                              envelope f (curved)
               27                  envelope f (linear)

                                                                                              0.5
               26
                                                                                                                                            mistimed γ
    Response




                                                                                   Response
                                                                                                                                            true (α, γ, δ)
                                                                                              0.4
               25

                                                     identical curves for a
                                                     continuum of (α, γ)                      0.3
               24




                     20           25            30               35           40                     20           25            30                35         40
                                          Age / covariate                                                                 Age / covariate



Figure 2: Geometry governs identifiability under sparse sampling. (a) Linear envelope (solid)
and a STAR individual curve (dashed). For linear f , a continuum of (α, γ) pairs yields the
same trajectory: level and timing are confounded, so only an effective intercept and slope are
identified. (b) Curved envelope (solid) and two STAR trajectories that share the same (α, δ):
the true timing γ (dashed) and a counterfactual mistimed γ (dash-dotted). The mistimed path
is not a defect of STAR; it is a didactic probe showing that, under curvature, a timing error is
visible in the mean curve, so (α, γ, δ) separate.


2.4                 Hierarchical associations in Functional Ageing Space
Athlete-level parameters are random effects from a multivariate normal (MVN), (αi , δi )⊤ ∼
MVN(µ, Σ) (or (αi , γi , δi )⊤ when timing is present), with random-effect standard deviations
ωα , ωδ (and ωγ when timing is present) and level–tempo correlation ραδ as parameters of Σ;
we reserve τ for the Stage 1 quantile level in (1) to avoid overloading the symbol. This is the
scientifically central association for athletic ageing: do higher-level athletes decline faster? Es-
timating ραδ inside the mixed model answers that question under sparsity; correlating separate
player fits does not (Section 5).


3              Relation to existing methodology
RACE is deliberately close to several established strands; the differences are forced by the
athletic problem. Classical shape-invariant models and curve registration (Lindstrom and Bates,
1990; Kneip and Gasser, 1992; Lawton et al., 1972; Kneip and Ramsay, 2008; Ramsay and Li,
1998) align individuals to a mean template; STAR keeps that geometric spirit but substitutes a
performance envelope and retains an explicit level shift so that “below ceiling” is a parameter,
with template geometry as an explicit design input (Propositions 1–2). LMS/GAMLSS centiles
(Cole and Green, 1992; Rigby and Stasinopoulos, 2005) supply Stage 1; RACE adds Stage 2
hierarchical trajectories and Σ, which growth charts alone do not deliver. Sparse FPCA (Yao
et al., 2005; James et al., 2000) reduces dimension well but does not, by itself, yield envelope-
relative level, timing, and tempo, nor a direct estimand for ραδ under a shared nonlinear ceiling.
    Quantile regression is the natural semiparametric competitor for the same centile esti-
mand (1); expectiles and stochastic frontiers (Koenker, 2005; Newey and Powell, 1987; Aigner
et al., 1977) are related but distinct ceilings. None replaces GAMLSS as the primary Stage 1
engine: they do not jointly deliver age-varying scale, metric-matched families, an in-model
monotone constraint, and a coherent multi-centile fan. We therefore keep GAMLSS as the
growth-chart reference and treat quantile/expectile curves as plug-in checks (Supplementary
Material, Section E; Discussion). A conventional random-intercept-and-slope model in age re-


                                                                                   7

mains a natural predictive baseline, yet it cannot encode tempo relative to a curved envelope
or estimate ceiling-relative level.


4     Estimation
Primary Stage 2 fits place a single multivariate normal on the random effects, keeping the
STAR mean relative to fˆ and the metric-specific observation model. The Stage 1 envelope is
treated as a plug-in, as in growth-chart assessment; Supplementary Material, Section E records
P-spline effective degrees of freedom and a player-cluster bootstrap that refits Stage 1 and
Stage 2 together for sprint. Population parameters (µ, Σ, σ) are estimated by maximizing a
Laplace approximation to the marginal likelihood with automatic differentiation in Template
Model Builder (Kristensen et al., 2016); athlete summaries are BLUPs shrunk toward that single
MVN. The computational engine is not the methodological contribution; it is used because the
structural mean is a numeric interpolant of fˆ and because bolt rate uses a weighted Simplex
likelihood outside stock Gaussian NLME interfaces (Pinheiro and Bates, 2000). This model is
the estimand for the population level–tempo association ραδ inside Σ and for coordinates in
Functional Ageing Space (Insights 1–2; Sections 6.2–6.3).


5     Simulation study
Athletic sparsity raises three central statistical questions for RACE/STAR: whether hierarchical
estimation recovers the level–tempo association under sparsity; how envelope geometry governs
identifiability; and how sensitive Stage 2 is to envelope misspecification. We address each with
a targeted experiment. Data are generated from known envelopes (linear, quadratic, Gompertz)
with random effects from an MVN at prescribed ραδ , ni ∈ {3, 5, 8} observations per individual,
and residual scales matched to the application. Full factorials and summary tables are in the
Supplementary Material (Section F).

5.1   Question 1: Can hierarchical estimation recover the level–tempo corre-
      lation under sparsity?
Yes—under a linear envelope matching the sprint geometry. The Laplace NLME recovers ραδ
across the sparsity grid, whereas post-hoc correlations of separate athlete fits are unreliable
under sparsity (wrong sign or near zero when the true association is moderate and positive).
For athletic ageing this means that a strong sample correlation of player-by-player fits is not
reliable evidence of a performance–longevity trade-off; the hierarchical estimand is. Summary
tables are in Supplementary Material, Section F.

5.2   Question 2: How does envelope geometry affect identifiability?
Proposition 2 is local near δ = 0; the applied sprint/bolt contrast is not. Simulation Question 2
closes that gap empirically. Under an exactly linear envelope, timing γi is not recoverable and
collapses toward a fixed reference, matching Proposition 1. Under quadratic and Gompertz
envelopes with the same sparsity grid, γi becomes recoverable (positive association with truth;
lower RMSE than under linear truth), so the finite-sample behaviour tracks the curved case
of Proposition 2 beyond the local neighbourhood used in the proof. The simulation therefore
warrants reading the application contrast (Section 6.2) as geometric rather than as an artefact
of sample size alone, while leaving a fully global analytic theorem for future work.




                                               8

      Table 3: Data summary for sprint speed and bolt rate (MLB Statcast, 2015–2021).
Characteristic                              Sprint speed                              Bolt rate
Envelope players (obs.)                 1,021 (3,521)                             427 (967)
Age range                                   20–40                                   20–40
Envelope                             GAMLSS C95 (BCCGo)                      GAMLSS C95 (Simplex)
STAR players (ni ≥ 3)                        610                                     141
Median ni (IQR)                            5 (3–6)                                 4 (3–5)
Stage 2 likelihood                        Gaussian                                 Simplex
STAR parameters                         (α, δ); γ = 0                              (α, γ, δ)
Source: MLB Statcast via Baseball Savant (Petti and Gilani, 2021; MLB, 2026b,a). Stage 1 family choice in
Appendix A. Median and IQR of seasons per athlete among Stage 2 players with ni ≥ 3 (ages 20–40).



5.3    Question 3: How sensitive is Stage 2 to envelope misspecification?
When data are generated from a curved envelope but Stage 2 is fit using a linear template
(or the reverse), timing estimates deteriorate and ρ̂αδ can be attenuated, while level remains
comparatively stable. Under quadratic-truth/linear-fit misspecification, γ̂i collapses toward the
fixed reference—as it must, since a linear working template cannot represent curvature—and
ρ̂αδ is attenuated relative to the correctly-specified fit, while µ̂α is comparatively robust. The
reverse case—curved fit to linear-truth data—similarly leaves level estimation close to nomi-
nal while timing becomes poorly determined (inflated standard errors rather than systematic
bias), because the true data contain no curvature to anchor γ. Using an envelope whose qual-
itative geometry matches the truth—linear versus clearly curved—matters more than modest
vertical shifts of a correctly shaped template. Quantitative attenuation and timing error under
misspecification are summarized in Supplementary Material, Section F.


6     Application: sparse athletic capacity trajectories
6.1    Data and design of the demonstration
We use MLB Statcast data for seasons 2015–2021 (Petti and Gilani, 2021; MLB, 2026b,a).
Two metrics are chosen to stress-test the geometric message under sparse careers (Table 3).
Sprint speed is peak running velocity (ft/sec) in a one-second window—a continuous measure
of peak anaerobic capacity whose upper envelope is nearly linear over ages 20–40. Bolt rate is
the proportion of competitive runs exceeding 30 ft/sec—a unit-interval outcome with a curved
envelope. Stage 1 uses monotone-decreasing P-splines for location and unrestricted P-splines
for scale. Family choice is Box–Cox Cole–Green (original) (BCCGo) for sprint and Simplex
for bolt, by the generalized Akaike information criterion (GAIC) among fits with a monotone-
decreasing C95 and near-nominal coverage (Appendix A); for bolt, Appendix Figure A1 shows
Simplex preferred to beta (BE) and generalized beta type I (GB1). Stage 2 uses a Gaussian
likelihood for sprint (relative to the BCCGo C95) and a Simplex likelihood for bolt (matching
the Stage 1 bolt family).
     Figure 3 is the Stage 1 reference object for everything that follows. Panel (a) shows age-
conditional centiles of sprint speed under BCCGo: the solid C95 is nearly linear and decreasing
over ages 20–40, so Stage 2 retains only (αi , δi ) with γi = 0 (Proposition 1). Panel (b) shows
the corresponding Simplex centiles for bolt rate: the solid C95 is clearly curved, so Stage 2 uses
the full (αi , γi , δi ) geometry (Proposition 2). Individual careers in Figure 4 and all later STAR
fits are read relative to these solid ceilings, not relative to the mean.




                                                   9

                             Sprint speed GAMLSS fan: BCCGo pbm(mono="down")                                                                                                      Bolt rate GAMLSS fan: SIMPLEX pbm(mono="down")
                             Light below median; darker C75−C95; dashed C50; thick C95 (coverage=95.0%)                                                                           Light below median; darker C75−C95; dashed C50; thick C95 (weighted coverage=94.4%)



                        30

                                                                                                                                                                            75%
Sprint speed (ft/sec)




                        28




                                                                                                                                                                Bolt rate
                                                                                                                                                                            50%
                        26



                                                                                                                                                                            25%
                        24




                        22
                                                                                                                                                                            0%

                                20                                          25                   30                   35                 40                                            20                  25                      30                  35                  40
                                                                                             Age (years)                                                                                                                       Age (years)

                                  Centile band                          Below median   C75     C80      C85     C90   C95        C50   C95                                             Centile band    Below median     C75      C80     C85    C90     C95        C50   C95




Figure 3: GAMLSS age-conditional centiles for (a) sprint speed (BCCGo) and (b) bolt rate
(Simplex). The solid curve is the RACE envelope (C95); lighter curves show lower centiles.
Family choice is justified in Appendix A.




                                                                  (a) Sprint speed                                                                                            (b) Bolt rate


                                                             30

                                                                                                                                                                75%
                                     Sprint speed (ft/sec)




                                                             28
                                                                                                                                                    Bolt rate




                                                                                                                                                                50%

                                                             26




                                                                                                                                                                25%
                                                             24




                                                             22
                                                                                                                                                                0%

                                                                   20                  25                  30               35                40                                  20                  25                  30                   35               40
                                                                                                      Age (years)                                                                                                     Age (years)




Figure 4: Individual trajectories on the Stage-1 sample (same axes as Figure 3): (a) sprint speed
(n = 1021 athletes); (b) bolt rate (n = 427). Fifteen careers with at least three observations
are highlighted.




                                                                                                                                                   10

Table 4: Population summaries from single-MVN STAR-NLME (Laplace) relative to the Stage 1
GAMLSS C95.
Characteristic                          Sprint speed                   Bolt rate
Players (ni ≥ 3)                                 610                                  141
Likelihood                                    Gaussian                              Simplex
Envelope                               GAMLSS C95 (BCCGo)                    GAMLSS C95 (Simplex)
µ̂α                                            −0.94                                  0.60
µ̂γ                                           0 (fixed)                               0.23
µ̂δ                                            −0.20                                 −0.46
ω̂α                                             2.13                                  3.10
ω̂δ                                             0.39                                  0.53
ρ̂αδ                                           −0.80                                 −0.84
σ̂ (residual)                                   0.42                            3.88 (Simplex)
Timing identifiable                     No (linear envelope)                          Yes
Level–tempo relationship                  Strong negative                       Strong negative
Source: Primary Stage 2 Laplace fits (TMB); Stage 1 envelopes as in Figure 3. Timing for sprint fixed per
Table 2.


6.2    Insight 1: envelope geometry explains timing
Sprint timing is fixed at zero because the envelope is practically near-linear at the Stage 2
residual scale (Section 2.3); bolt timing is identified (ω̂γ > 0) because the envelope is materially
curved. The formal propositions alone are exact-linear and local; the applied contrast rests on
the practical diagnostic in Section 2.3 and on Simulation Question 2. Table 4 summarizes the
contrast and the Stage 2 fits that populate Functional Ageing Space in the next subsection.
    Because the sprint envelope is approximately linear with slope b ≈ −0.14 ft/sec per year,
Proposition 1 requires γi = 0 and Stage 2 retains (αi , δi ) only. Bolt rate under the curved
envelope and Simplex model (4) retains the full (αi , γi , δi ) geometry; timing is nearly orthogonal
to level and tempo (ρ̂αγ ≈ ρ̂γδ ≈ 0). The Simplex dispersion σ̂S = 3.88 is not comparable in
units to the Gaussian sprint residual σ̂ε = 0.42. Illustrative individual fits appear in Figures 5–6.

6.3    Insight 2: Functional Ageing Space
With the identifiable coordinates fixed by envelope geometry, each athlete is a point in Func-
tional Ageing Space (FAS): level α (how close capacity sits to the envelope), tempo δ (how fast
that capacity declines relative to the mean schedule), and—for bolt—timing γ. The statistical
object of interest is no longer the trajectory itself, but these coordinates. The hierarchical asso-
ciation ρ̂αδ in Table 4 is a parameter of Σ, not an artefact of correlating separate fits; higher-level
athletes tend to have more negative tempo and thus steeper effective decline b∗i = be−δi when
the envelope is locally linear (Remark 1).
    Figure 7 is the primary applied display: the empirical distribution in FAS for athletes with
ni ≥ 5 and age span at least four years (sprint: 325; bolt: 53). Contours show kernel density
estimates of the empirical (α, δ) distribution of STAR BLUPs; dashed lines and the cross mark
Stage 2 means (µ̂α , µ̂δ ); labeled points occupy extreme regions of FAS, not a hand-picked “special
player” list. The density core is itself informative: the typical sprint career sits slightly below
the envelope (µ̂α = −0.94) and ages slightly faster than the δ = 0 schedule (µ̂δ = −0.20). High-
level/slow-tempo careers are rare under ρ̂αδ = −0.80; the descending ridge is that association
as estimated inside Σ. We do not identify a mechanism—biological trade-off, mean reversion,
differential exposure, or a feature of the parameterisation—without further analysis. Labeled
slow agers (e.g. Moustakas, Freeman, Brantley, Robertson) lie outside the population core on


                                                   11

                                                        Duda                                                  Inciarte                         Ramos
                                                      δ = − 0.58                                             δ = − 0.58                       δ = − 0.51


                          30

                          28

                          26

                          24

                          22

                                                       Mazara                                                  Smith                           Perez
                                                      δ = − 0.25                                             δ = − 0.24                       δ = − 0.22
  Sprint speed (ft/sec)




                          30

                          28

                          26

                          24

                          22

                                                       Semien                                                 Lowrie                           Turner
                                                      δ = − 0.09                                               δ=0                            δ = 0.01


                          30

                          28

                          26

                          24

                          22
                                20           25           30          35           40     20           25         30      35   40   20   25      30        35   40
                                                                                                            Age (years)
                               Single−MVN TMB (K = 1). Black: C95 envelope. No phenotype classification.




Figure 5: Sprint speed: STAR fits from the single-MVN model for nine athletes spanning the
(α, δ) cloud. Black: envelope; blue: fitted trajectory.




                                                                                                             12

                                              Wong                                                          Reyes                                Baez
                                          delta = -1.03                                                  delta = -0.69                       delta = -0.54
              1.00


              0.75


              0.50


              0.25


              0.00

                                             Hicks                                                         Broxton                            Stevenson
                                          delta = -0.48                                                  delta = -0.45                       delta = -0.44
              1.00


              0.75
  Bolt rate




              0.50


              0.25


              0.00

                                             Dyson                                                         Blanco                                Betts
                                          delta = -0.35                                                  delta = -0.33                       delta = -0.20
              1.00


              0.75


              0.50


              0.25


              0.00
                      20           25           30            35           40     20           25             30         35   40   20   25        30         35   40
                                                                                                         Age (years)
                     Single-MVN TMB Simplex (K = 1). Black: C95 envelope. No phenotype classification.




Figure 6: Bolt rate: STAR fits from the single-MVN Simplex model for nine athletes. Black:
C95; blue: fitted mean.




                                                                                                         13

                                               Sprint speed                                                                                                               Bolt rate

                                                M. Moustakas           D. Robertson                                                                                                       J. Iglesias
                                        0.5
                                                     F. Freeman                                                                                                            X. Bogaerts

                                                                  J. Abreu                                                                                                               R. Odor
                                                M. Brantley                                                                                                        0.0
                                                                                                                                                                           N. Ahmed
   Tempo (δ; larger = slower ageing )




                                                                                                                              Tempo (δ; larger = slower ageing )
                                                               N. Markakis

                                        0.0                                                                                                                                                                                  J. Altuve
                                                                                                                                                                                          M. Betts

                                                                                                                                                                   -0.4



                                        -0.5

                                                                                                                                                                   -0.8


                                                                                                       V. Robles
                                        -1.0

                                                                                                                   B. Holt                                         -1.2


                                               -6                 -3                   0                 3                                                            -5.0                    -2.5                     0.0               2.5
                                                                           Relative level (α, ft/s)                                                                                                     Relative level (α, logit)




Figure 7: Empirical distribution in Functional Ageing Space (FAS; design-restricted pool: ni ≥
5, age span ≥ 4). Contours show kernel density estimates of the empirical (α, δ) distribution;
dashed lines and cross: Stage 2 means (µ̂α , µ̂δ ); labeled points: careers in extreme regions of
FAS. Relative to those means the quadrants are high/low level × slow/fast tempo. Sprint and
bolt induce different cores and extremes; the descending ridge is ρ̂αδ < 0.


the high-δ flank; labeled high-level fast agers (e.g. Holt, Robles) lie outside it on the low-δ flank.
The bolt FAS cloud has a different core and different extremes (e.g. Altuve, Betts, Bogaerts,
Odor), so the two metrics induce distinct FAS distributions.
    Figures 8–9 show the unrestricted single-MVN BLUP clouds without the design restriction
used for the landscape; they are diagnostic companions to Figure 7, not the primary reading.

6.4                                      A derived tempo display: relative longevity
Functional Ageing Space is the methodological object; a one-dimensional display of tempo alone
is sometimes useful for communication. Define the relative longevity index

                                                                                                      RLIi = 100 · exp(δi − µ̂δ ),                                                                                                             (5)

so RLI = 100 is typical tempo, 120 about 20% slower decline, and 80 about 20% faster. RLI is a
monotone projection of the FAS tempo coordinate onto a familiar scale—a derived summary, not
a Stage 2 estimand and not the contribution of RACE/STAR. Figure 10 ranks that projection in
the same design-restricted pool used for Figure 7; the sprint and bolt top tens share no names,
consistent with distinct FAS embeddings across metrics.

6.5                                      Cross-metric reading of FAS
A final check concerns the 141 athletes observed on both metrics. Cross-metric concordance
of (α, δ) is only moderate for level and weak for tempo. Sprint speed measures near-maximal
capacity; bolt rate measures success on aggressive baserunning attempts. They are related but
distinct facets of running performance. What replicates is therefore the structural association
ραδ < 0 under each metric’s own envelope, not a shared ranking of athletes across metrics.
The performance–longevity message is about ageing relative to a chosen ceiling, not about a
universal athlete ordering.




                                                                                                                             14

                         0.4




                         0.0
            δ (tempo)




                        −0.4




                        −0.8




                                             −4                  −2                      0               2
                                                                         α (level)
                               Single−MVN TMB BLUPs (K = 1); rho = −0.80. No phenotype classification.



    Figure 8: Sprint speed: level versus tempo from single-MVN BLUPs ( ρ̂αδ = −0.80).




                         0.5




                         0.0
            δ (tempo)




                        −0.5




                        −1.0




                        −1.5



                                               −4                        0                        4
                                                                      α (level, logit)
                               Single−MVN TMB BLUPs (K = 1); rho = −0.84. No phenotype classification.



Figure 9: Bolt rate: level (logit scale) versus tempo from single-MVN BLUPs ( ρ̂αδ = −0.84).




                                                                       15

                      Sprint speed: top 10 by RLI                                                             Bolt rate: top 10 by RLI

     D. Robertson                                                                   208         J. Iglesias                                                              196

    M. Moustakas                                                         185                      R. Odor                                                          174

          J. Abreu                                                      179                    X. Bogaerts                                                         171

         M. Olson                                                       178                     N. Ahmed                                                         164

       F. Freeman                                                      174                        M. Betts                                           129

    N. Castellanos                                                 172                         J. Realmuto                                      120

       M. Brantley                                                 171                         Y. Moncada                                      117

      N. Markakis                                                 165                            M. Kepler                                     117

       O. Narvaez                                                163                             M. Taylor                                     116

         J. Aguilar                                              160                              J. Altuve                                    116

                      0         50            100          150                200                             0          50              100               150           200
                                     Relative longevity index (RLI)                                                           Relative longevity index (RLI)



Figure 10: Derived display: top ten by relative longevity index (5) in the same design-restricted
pool as Figure 7. RLI projects FAS tempo only. Dashed line: RLI = 100. Panels share no
names.

7     Discussion
The applied problem—sparse athletic careers read relative to peak attainable performance—
forces a two-stage structure: estimate a performance envelope, then model individuals as geo-
metric deviations from it within a mixed-effects hierarchy. RACE is that structure; STAR is the
Stage 2 geometry; Functional Ageing Space is the primary statistical object in which athletes
are represented. Envelope geometry determines which ageing parameters are identifiable; hier-
archical estimation puts the level–tempo association inside Σ; RLI is only a derived projection
of tempo.
    For athletic ageing the demonstration yields two concrete insights. First (Section 6.2), timing
is not a meaningful individual parameter for near-linear sprint envelopes but is for curved bolt
envelopes—a geometric fact, not a sample-size artefact. Second (Section 6.3), Functional Ageing
Space embeds careers as points in (α, δ)—with metric-specific cores and extremes and a strong
negative level–tempo association inside Σ—of which RLI is only a derived tempo projection.
Coordinates in FAS do not transfer cleanly across metrics (Section 6.5).
    Several limitations follow from the same applied setting.

Identifiability scope. Proposition 1 is exact linearity; Proposition 2 is local near δ = 0.
The applied near-linear/curved contrast in Table 4 therefore rests on the practical diagnostic
in Section 2.3 and Simulation Question 2, not on a global theorem for the full (α, γ, δ) domain.

Two-stage plug-in. Primary fits treat fˆ as fixed. A player-cluster bootstrap that re-estimates
the sprint envelope and Stage 2 (B = 199 successful replicates; Supplementary Material, Sec-
tion E) gives median ρ̂αδ ≈ −0.70 with percentile interval (−0.83, −0.11) around the primary
−0.80. The sign is stable under envelope re-estimation; the interval is wide because a minority of
resamples produce atypical high-centile envelopes that attenuate |ρ̂αδ | toward zero, so the boot-
strap median is a more representative summary of the bulk of the distribution than the right-tail
extreme. We report the Stage 1–Stage 2 bootstrap for sprint only: bolt uses a weighted Sim-
plex likelihood with three random effects on n = 141 athletes, and cluster-resampling both the
GAMLSS C95 and the 3-param Simplex NLME is substantially more fragile (non-convergence
and unstable high-centile fits) than the Gaussian 2-param sprint case, so we do not claim a
comparable bolt interval. Quantile/expectile plug-ins likewise leave ρ̂αδ negative while reshap-


                                                                                          16

ing the envelope; they do not displace GAMLSS as primary, and we do not claim geometry
invariance across engines. Joint Stage 1–Stage 2 estimation remains a natural extension.

FAS versus index. Figure 7 displays the empirical distribution in Functional Ageing Space.
Section 6.4 introduces RLI only as a derived projection onto δ; Figure 10 ranks that projection.
We do not interpret ρ̂αδ < 0 as an identified biological trade-off.

Selection. Selection into continued play is unmodelled. One plausible (untested) mechanism—
faster-tempo athletes exiting earlier—would attenuate |ρ̂αδ |, making −0.80 conservative rather
than inflated; the reverse retention mechanism would push the other way. Primary results are
single-MVN Laplace estimates.
    We expect the same envelope-plus-hierarchy pattern wherever sparse series should be read
relative to a capacity limit—growth, lung function, cognitive decline, rehabilitation, reliability
testing, ecology (Lu and Meeker, 1993; Meeker and Escobar, 1998)—with an analogous longevity
display when tempo is identifiable. Transfer requires a scientifically meaningful envelope; we
have not fit RACE/STAR outside athletic ageing. The contribution is the framework (envelope,
STAR, hierarchical Σ, interpretable transforms), not a Statcast leaderboard.
    Software for envelope estimation, STAR mixed models, and reproduction scripts is available
at https://github.com/idaejin/race-star-code (Lee, 2026).


8    Funding
This work was partially funded by the SPHERES project (PID2023-153222OB-I00), awarded
by MCIU/AEI/10.13039/501100011033 and by “ERDF A way of making Europe” (FEDER,
UE).


9    Acknowledgements
MLB Statcast data were obtained via Baseball Savant. The author thanks Major League
Baseball Advanced Media for making these data publicly available for research. AI-assisted
writing tools were used for manuscript editing and drafting support; the author remains solely
responsible for the scientific content, analyses, and interpretation.


10    Disclosure statement
The author reports there are no competing interests to declare.


11    Data Availability Statement
MLB Statcast data are publicly available through Baseball Savant. Analysis scripts, TMB tem-
plates, and reproduction materials are available at https://github.com/idaejin/race-star-code
(Lee, 2026). The Supplementary Material documents envelope derivatives and identifiabil-
ity (A), the Simplex PDF/CDF (B), Stage 2 hierarchical computation (C), computational
notes (D), envelope diagnostics including P-spline edf, a Stage 1–Stage 2 bootstrap, and quan-
tile/expectile ρ̂ checks (E), and simulation design with summary tables for the three main-text
questions (F). Stage 1 family choice (BCCGo, Simplex) is in the printed Appendix.




                                               17

                            Bolt C95: BE, GB1, SIMPLEX (mu pbm down; sigma pb free)
                            Primary = SIMPLEX (best GAIC among monotone−C95)




                      60%
      C95 bolt rate




                      40%




                      20%




                               20                         25                       30                       35                          40
                                                                             Age (years)

                                    SIMPLEX (GAIC=−411854; cov_w=94.4%)   GB1 (GAIC=−401441; cov_w=94.6%)   BE (GAIC=−362610; cov_w=92.3%)




Figure A1: Bolt-rate Stage 1 C95 under BE, GB1, and Simplex (common pbm mono-down
mean and free pb scale). Legend: GAIC and opportunity-weighted C95 coverage. All three
curves are monotone; Simplex minimizes GAIC and is primary.


A                Choice of GAMLSS families for Stage 1 envelopes
Stage 1 uses the same smoother skeleton for both metrics—mean pbm(Age, mono = "down"),
free scale pb(Age)—and selects the observation family by GAIC among fits with a monotone-
decreasing C95 (sports longevity) and near-nominal empirical coverage of that centile. The
common skeleton is itself part of the GAMLSS case: one distributional engine, one monotone
longevity constraint, and one scale smoother across metrics that would otherwise require in-
compatible Stage 1 recipes. Sprint (BCCGo) is treated first, then bolt (Simplex), matching the
order in Section 6.1.

A.1                   Sprint speed: BCCGo
Sprint speed is continuous and positive. We compared the Normal (NO) and BCCGo families
(Rigby and Stasinopoulos, 2005; Rigby et al., 2019). Both yield monotone C95 envelopes.
BCCGo has the better GAIC (12 112 versus 12 156 for NO; ∆GAIC ≈ 44) and empirical C95
coverage 95.0% (NO: 96.0%). BCCGo allows mild skewness and a Box–Cox power on the
positive support, which improves the upper-tail centile used as the RACE envelope (Figure 3a).
Stage 2 for sprint uses a Gaussian observation model on the STAR mean relative to this BCCGo
C95 (the envelope geometry, not the Stage 1 skewness parameters, is what Stage 2 inherits).

A.2                   Bolt rate: Simplex
Bolt rate lies in (0, 1) and is observed with opportunity weights equal to the number of compet-
itive runs, so Stage 1 requires a unit-interval GAMLSS family. Under the common smoother we
compared BE, GB1, and Simplex (SIMPLEX) (Barndorff-Nielsen and Jørgensen, 1991; Rigby
and Stasinopoulos, 2005; Rigby et al., 2019). Figure A1 overlays the three C95 curves. Selection
followed three ordered criteria: (i) monotone-decreasing C95 (no late-age rebound); (ii) mini-
mize GAIC among eligible families; (iii) prefer opportunity-weighted C95 coverage nearer 0.95
as a soft tie-break.


                                                                              18

     All three families pass (i). Criterion (ii) separates them decisively: Simplex attains GAIC =
−411 854, versus −401 441 for GB1 (∆GAIC ≈ 10 413) and −362 610 for BE (∆GAIC ≈ 49 244).
Weighted coverage is near nominal for Simplex (94.4%) and GB1 (94.6%) and slightly low for
BE (92.3%), so (iii) does not overturn the GAIC ranking. Visually, GB1 sits higher at young
ages (Cb95 (20) ≈ 0.72 versus 0.65 for Simplex and 0.54 for BE) and then drops more steeply; BE
lies below the others through mid career; Simplex tracks an intermediate path (0.65 at 20, 0.31
at 30, 0.12 at 40) that is both the best-supported likelihood and the ceiling used in Figure 3b.
Stage 2 therefore uses the same Simplex observation model as Stage 1.


                           SUPPLEMENTARY MATERIAL

Title:
   Supporting materials for “Modelling Athletic Ageing Relative to an Estimated Performance
   Envelope” by Dae-Jin Lee (full text appended after the references). Includes envelope deriva-
   tives and identifiability with a practical near-linearity diagnostic (A); Simplex PDF/CDF
   (B); Stage 2 hierarchical computation (C); computational notes (D); envelope diagnostics
   including P-spline edf, a Stage 1–Stage 2 bootstrap, and quantile/expectile ρ̂ checks (E);
   and simulation design with summary tables for the three main-text questions (F). Stage 1
   family choice (BCCGo, Simplex) is in the printed Appendix.

R and TMB code:
  Analysis scripts, TMB templates, and reproduction materials at https://github.com/
  idaejin/race-star-code (Lee, 2026).

Processed data:
  Deidentified athlete–season files for sprint speed and bolt rate used in Section 6 are included
  in that repository.


References
D. Aigner, C. A. K. Lovell, and P. Schmidt. Formulation and estimation of stochastic frontier
  production function models. Journal of Econometrics, 6(1):21–37, 1977.

S. V. Allen and W. G. Hopkins. Age of peak competitive performance of elite athletes: A
  systematic review. Sports Medicine, 45(10):1431–1441, 2015.

O. E. Barndorff-Nielsen and B. Jørgensen. Some parametric models on the simplex. Journal of
  Multivariate Analysis, 38(1):106–116, 1991. doi: 10.1016/0047-259X(91)90034-Y.

J. C. Bradbury. Peak athletic performance and ageing: Evidence from baseball. Journal of
  Sports Sciences, 27(6):599–610, 2009.

T. J. Cole and P. J. Green. Smoothing reference centile curves: The LMS method and penalized
  likelihood. Statistics in Medicine, 11(10):1305–1319, 1992.

R. C. Fair. Estimated age effects in athletic events and chess. Experimental Aging Research, 34
  (1):37–57, 2008.

J. A. Hawley, M. Hargreaves, M. J. Joyner, and J. R. Zierath. Integrative biology of exercise.
   Cell, 159(4):738–749, 2014.

G. M. James, T. J. Hastie, and C. A. Sugar. Principal component models for sparse functional
  data. Biometrika, 87(3):587–602, 2000.


                                               19

T. Kneib. Beyond mean regression. Statistical Modelling, 13(4):275–303, 2013. doi: 10.1177/
  1471082X13494159.

A. Kneip and T. Gasser. Statistical tools to analyze data representing a sample of curves. The
  Annals of Statistics, 20(3):1266–1305, 1992.

A. Kneip and J. O. Ramsay. Combining registration and fitting for functional models. Journal
  of the American Statistical Association, 103(483):1155–1165, 2008.

R. Koenker. Quantile Regression. Cambridge University Press, Cambridge, 2005.

K. Kristensen, A. Nielsen, C. W. Berg, H. Skaug, and B. M. Bell. TMB: Automatic differen-
  tiation and Laplace approximation. Journal of Statistical Software, 70(5):1–21, 2016. doi:
  10.18637/jss.v070.i05.

W. H. Lawton, E. A. Sylvestre, and M. S. Maggio. Self modeling nonlinear regression. Techno-
 metrics, 14(3):513–532, 1972.

D.-J. Lee. RACE/STAR paper analysis code. GitHub repository, 2026. Available at https:
  //github.com/idaejin/race-star-code.

M. J. Lindstrom and D. M. Bates. Nonlinear mixed effects models for repeated measures data.
 Biometrics, 46(3):673–687, 1990.

C. J. Lu and W. Q. Meeker. Using degradation measures to estimate a time-to-failure distribu-
  tion. Technometrics, 35(2):161–174, 1993.

W. Q. Meeker and L. A. Escobar. Statistical Methods for Reliability Data. Wiley, New York,
 1998.

MLB. Bolt (Statcast glossary). https://www.mlb.com/glossary/statcast/bolt, 2026a. Re-
 trieved January 30, 2026.

MLB. Sprint speed (SS) (Statcast glossary). https://www.mlb.com/glossary/statcast/
 sprint-speed/, 2026b. Retrieved January 30, 2026.

W. K. Newey and J. L. Powell. Asymmetric least squares estimation and testing. Econometrica,
 55(4):819–847, 1987.

B. Petti and S. Gilani. baseballr: Acquiring and analyzing baseball data. R package version
  1.4.0, 2021. Available at https://github.com/BillPetti/baseballr.

J. C. Pinheiro and D. M. Bates. Mixed-Effects Models in S and S-PLUS. Springer, New York,
   2000.

J. O. Ramsay and X. Li. Curve registration. Journal of the Royal Statistical Society: Series B,
   60(2):351–363, 1998.

J. O. Ramsay and B. W. Silverman. Functional Data Analysis. Springer, New York, 2 edition,
   2005.

R. A. Rigby and D. M. Stasinopoulos. Generalized additive models for location, scale and shape.
  Journal of the Royal Statistical Society: Series C (Applied Statistics), 54(3):507–554, 2005.

R. A. Rigby, M. D. Stasinopoulos, G. Z. Heller, and F. De Bastiani. Distributions for Modeling
  Location, Scale, and Shape: Using GAMLSS in R. Chapman and Hall/CRC, Boca Raton,
  FL, 2019. doi: 10.1201/9780429298547.


                                              20

H. Tanaka and D. R. Seals. Endurance exercise performance in masters athletes: Age-associated
  changes and underlying physiological mechanisms. The Journal of Physiology, 586(1):55–63,
  2008.

WHO Multicentre Growth Reference Study Group.              WHO child growth standards:
 Length/height-for-age, weight-for-age, weight-for-length, weight-for-height and body mass
 index-for-age: Methods and development. Technical report, World Health Organization,
 Geneva, 2006.

F. Yao, H.-G. Müller, and J.-L. Wang. Functional data analysis for sparse longitudinal data.
  Journal of the American Statistical Association, 100(470):577–590, 2005.




                                             21

                     Supplementary Material for
         “Modelling Athletic Ageing Relative to an Estimated
                       Performance Envelope”
                                          Dae-Jin Lee
                        School of Science and Technology, IE University
                          Cardenal Zúñiga S/N, 40003 Segovia, Spain
                                     Dae-Jin.Lee@ie.edu


                                                Abstract
          This supplement supports the main article. Section A derives envelope derivatives and
      proves the identifiability propositions, with a practical near-linearity diagnostic, a note on
      the local-only scope of Proposition 2, and interpretable STAR reparameterizations. Sec-
      tion B records the Simplex distribution used for bolt rate (PDF, CDF, and related quan-
      tities); Stage 1 family selection (BCCGo for sprint; Simplex for bolt) is in the main-text
      Appendix. Section C records Stage 2 optimization for the hierarchical single-MVN model.
      Section D gives computational notes. Section E records envelope diagnostics: the two-stage
      plug-in rationale, P-spline effective degrees of freedom, age-varying dispersion, a player-
      cluster bootstrap of Stage 1 into Stage 2 for sprint, and quantile/expectile Stage 1 checks that
      probe ρ̂αδ without claiming geometry invariance. Section F records the simulation design and
      summary tables for the three main-text questions (correlation recovery, geometry and timing,
      envelope misspecification). Primary results in the article are single-MVN Laplace NLME
      estimates. Analysis code is available at https://github.com/idaejin/race-star-code.

Keywords: athletic ageing, envelope models, GAMLSS, Simplex distribution, nonlinear mixed-
effects models, sparse longitudinal data



A     Derivatives and Identifiability
Individual trajectories follow                                     
                                                      x − γi
                                      yi (x) = αi + f                   .                                (1)
                                                      exp(δi )
Let ui (x) = (x − γi )/ exp(δi ). Then

                          dyi                            d2 yi
                              = e−δi f ′ (ui (x)),             = e−2δi f ′′ (ui (x)).
                          dx                             dx2
Thus δi > 0 attenuates decline (greater longevity) and δi < 0 amplifies it.

A.1     Proof of Proposition 1 (linear envelopes)
If f (x) = a + bx with b ̸= 0, then
                                                           
                                 yi (x) = αi + a − bγi e−δi + be−δi x.                                   (2)

The map (αi , γi , δi ) 7→ yi (·) depends on (αi , γi ) only through the linear combination αi −bγi e−δi .
Hence for fixed δi the level sets of observationally equivalent (αi , γi ) are lines, and timing is


                                                     1

not separately recoverable from level. Given b, one recovers δi = − log(di /b) from slope di . In
applications with near-linear envelopes we set γi = 0 and estimate (αi , δi ) only; the operational
near-linearity check is given below.
   The effective slope b∗i = be−δi is the annual rate of decline. For the empirical sprint-speed
GAMLSS C95, b ≈ −0.14 ft/sec per year (main text).

A.2    Proof sketch of Proposition 2 (curved envelopes)
Write m(x; θ) = α + f ((x − γ)e−δ ) with θ = (α, γ, δ) and known f ∈ C 2 . The Jacobian of m(·; θ)
with respect to θ, evaluated at points x1 , . . . , xn in an interval where f ′′ ̸≡ 0, has columns
                                                                        
                             1, −e−δ f ′ (u(x)), −e−δ (x − γ)f ′ (u(x)) .
When f ′ is non-constant (equivalently f ′′ ̸≡ 0) and at least three distinct ages are observed,
these columns are linearly independent in a neighbourhood of δ = 0, so the structural mean
map is locally injective and (α, γ, δ) are locally identifiable. For a quadratic peak f (x) =
k − c(x − x∗ )2 , the individual peak is at xpeak,i = γi + x∗ exp(δi ) with curvature scaled by
e−2δi , which separates timing from tempo. Bolt-rate envelopes under GAMLSS Simplex are
monotone on the probability scale; on the logit scale they retain enough curvature for (αi , γi , δi )
to be jointly identifiable in the application.
    This argument is deliberately local. It does not deliver a global inverse over the full domain
of (α, γ, δ) used in the application tables. Simulation Question 2 in the main text bridges the
gap: under exact linear truth, γ̂i collapses; under quadratic and Gompertz truth with matched
sparsity, γi is recovered. We therefore treat Proposition 2 as a geometry diagnostic and the
simulation as the finite-sample warrant for the applied claims.

A.3    Practical near-linearity diagnostic
Proposition 1 is exact. Applications replace “exactly linear” by a noise-relative diagnostic on
the fitted Stage 1 envelope fˆ over ages [20, 40]. Let rlin be the residual root-mean-square of the
ordinary linear fit of fˆ on age, and let σ be the Stage 2 residual scale. Stack the local Jacobian
of m(x; α, γ, δ) at (γ, δ) = (0, 0) on a sparse probe design x ∈ {22, 28, 34, 40}:
                                                                 
                                    J(x) = 1, −f ′ (x), −xf ′ (x) .
A one-year timing shift then has mean-level size ∥J·2 ∥2 on that design; the ratio ∥J·2 ∥2 /σ is
a signal-to-noise diagnostic for practical recovery of γ. For the primary sprint C95, rlin ≈
0.011 ft/sec, linear R2 > 0.999, and ∥J·2 ∥2 /σ̂ ≈ 0.3 with σ̂ ≈ 0.42: curvature is formally present
but swamped by noise, so Stage 2 fixes γi = 0. For bolt rate on the probability scale the linear
R2 drops to ≈ 0.98 and the C95 is visually curved; Stage 2 recovers τ̂γ > 0. The diagnostic op-
erationalises the paper’s “near-linear” language; it is not a sharp threshold theorem. Analogous
conditioning arguments for nonparametric components in structured additive regression (Kneib,
2013) motivate reporting such geometry checks alongside formal local-identifiability statements.

A.4    Interpretable reparameterizations
Equation (1) is the structural mean used for estimation. For reporting, one-to-one transforms
can be clearer without changing the model (main-text Remark on interpretable reparameteri-
zation). Under a locally linear envelope,
               µi (x) = Li + Si (x − x0 ),    Li = f (x0 ) + αi ,    Si = b e−δi = b∗i ,
so Li is level at a reference age and Si is absolute annual decline. Equivalently λi = eδi reads as
calendar years per unit of envelope age. For a curved envelope with peak x⋆ of f , the individual
peak xpeak,i = γi + x⋆ eδi is often clearer than raw (γi , δi ). These are display transforms of STAR
parameters, not alternative Stage 2 geometries.

                                                  2

B     The Simplex Distribution
Bolt rate Y ∈ (0, 1) is modeled with the univariate Simplex distribution of Barndorff-Nielsen
and Jørgensen (1991), as implemented in gamlss.dist (Rigby and Stasinopoulos, 2005; Rigby
et al., 2019). The family is a proper dispersion model on the unit interval with mean parameter
µ ∈ (0, 1) and dispersion/scale σ > 0. Selection of Stage 1 GAMLSS families (BCCGo for
sprint; Simplex for bolt) is documented in the main-text Appendix. This section records the
Simplex PDF/CDF used for bolt rate in both stages.

B.1    Probability density function
The PDF used in Stage 1 (GAMLSS) and Stage 2 (TMB) is
                                                                          !
                       2   3
                                     
                                   3 −1/2          1      (y − µ)2
    f (y | µ, σ) = 2πσ y (1 − y)             exp − 2                        ,                   0 < y < 1.   (3)
                                                  2σ y(1 − y) µ2 (1 − µ)2

Equivalently, writing the unit deviance
                                                          (y − µ)2
                                   d(y; µ) =                              ,
                                                     y(1 − y) µ2 (1 − µ)2
the density is the dispersion-model form
                                                               −1/2                       
                   f (y | µ, σ) = 2πσ 2 {y(1 − y)}3                    exp −d(y; µ)/(2σ 2 ) .

The log-density implemented in star bolt simplex.cpp matches (3) up to floating-point clip-
ping of y and µ away from {0, 1}. Default GAMLSS links are logit(µ) and log(σ).

B.2    Mean, variance function, and moments
Under (3), E(Y ) = µ. The unit variance function of the dispersion model is

                                            V (µ) = µ3 (1 − µ)3 ,

so that small-dispersion asymptotics give Var(Y ) ≈ σ 2 V (µ) = σ 2 µ3 (1 − µ)3 . There is no
closed-form expression for higher moments beyond this asymptotic variance; exact moments
are obtained by numerical integration against (3) when needed.

B.3    CDF, quantile function, and simulation
The CDF has no closed form. In gamlss.dist it is obtained by numerical quadrature of the
PDF,                              Z              q
                           F (q | µ, σ) =            f (y | µ, σ) dy,       0 < q < 1,                       (4)
                                             0
with the conventions F (q) = 0 for q ≤ 0 and (by truncation of the integrand support) the usual
unit-interval boundaries handled by the package. The quantile function F −1 (p | µ, σ) is the
numerical inverse of (4); Stage 1 bolt envelopes extract the age-conditional 95th centile via this
inverse (through centiles.pred / qSIMPLEX). Random draws use the inverse-CDF transform
U ∼ Unif(0, 1), Y = F −1 (U | µ, σ).

B.4    Role in RACE/STAR
At Stage 1, Yij | xij ∼ SIMPLEX(µ(xij ), σ(xij )) with opportunity weights equal to competitive
runs; the RACE envelope is the fitted 0.95 centile of this conditional law. At Stage 2 the same
PDF enters the player-level weighted log-likelihood with logit(µij ) = αi + fˆ (xij − γi )/ exp(δi )
and a global σ (TMB), matching the observation model of the Stage 1 family choice.

                                                           3

C     Stage 2 Optimization: TMB STAR-NLME
Stage 2 uses the same STAR mean relative to the Stage 1 envelope fˆ under two random-effect
laws that answer different applied questions (main-text Estimation section).

C.1    Envelope interpolant
The Stage 1 envelope is a numeric grid, not an analytic function. After fitting GAMLSS we
evaluate
                           fˆ(xg ) = FbY−1
                                         |xg (0.95), g = 1, . . . , G,
on a padded age grid (e.g. G = 301 points on [15, 45]) via centiles.pred. For bolt rate the
Stage 2 grid is stored on the logit scale so that STAR operates as a linear predictor before the
inverse logit. Stage 2 defines
                             fˆ(u) = approxfun({xg }, {fˆ(xg )})(u)
with linear interpolation inside the grid and edge-slope extrapolation outside. Transformed ages
uij = (xij − γi )/ exp(δi ) are evaluated at arbitrary points inside the TMB C++ template.

C.2    Hierarchical single-MVN model
The primary Stage 2 fit places a single multivariate normal on the random effects. Sprint
speed uses a Gaussian observation model with (αi , δi )⊤ ∼ MVN(µ, Σ), Σ parameterized by
(τα , τδ , ραδ ). Bolt rate uses a weighted Simplex likelihood with (αi , γi , δi )⊤ ∼ MVN(µ, Σ)
(unstructured correlation factor). In both cases the integrated likelihood is approximated by
Laplace’s method with automatic differentiation (Kristensen et al., 2016); optimization uses
nlminb. Population parameters (µ, Σ, σ) maximize the Laplace approximate marginal likeli-
hood; athlete summaries are BLUPs shrunk toward the single MVN.
     This model is the estimand for the population level–tempo association: ραδ is a parameter
of Σ. It supplies Insights 1–2 in the main text (sign and magnitude of ραδ ; which of α, γ, δ
are recovered under each envelope) and the coordinates that define Functional Ageing Space.
Implementation: star sprint.cpp, star bolt simplex.cpp, and the fitting scripts in the ac-
companying repository (Lee, 2026) (https://github.com/idaejin/race-star-code).


D     Computational Details
Analyses used R 4.4+ with gamlss, TMB, dplyr/readr, and ggplot2. Code and reproduction
scripts are at https://github.com/idaejin/race-star-code (Lee, 2026). Envelope estima-
tion is seconds. Compiling the TMB templates (star sprint.cpp, star bolt simplex.cpp) is
a one-time cost of about a minute. Fitting the global sprint NLME (n = 610) and bolt Simplex
NLME (n = 141) is typically under a minute each on an Apple M1 laptop after compilation.
Simulation factorials are several hours depending on the number of Monte Carlo replicates. The
player-cluster Stage 1–Stage 2 bootstrap (script 11 bootstrap envelope star.R) is reported
for sprint only (≈ 10 minutes for B = 200 on the same hardware when it completes without early
optimizer stalls); an analogous bolt bootstrap is not reported because the weighted Simplex,
three-random-effect fit is substantially more fragile under cluster resampling.


E     Additional Envelope Diagnostics
E.1   Why a two-stage plug-in?
Stage 1 estimates a population age-conditional high centile from pooled athlete-seasons—a
growth-chart object in the sense of LMS/GAMLSS (Cole and Green, 1992; Rigby and Stasinopou-

                                               4

Table 1: Stage 1 P-spline effective degrees of freedom and penalty weights for the primary
envelopes.
Metric               Family                µ edf (pbm)                σ edf (pb)                  λµ
Sprint              BCCGo                      2.71                      2.01                  9.6 × 106
Bolt                Simplex                    2.04                      2.09                  1.0 × 107
Source: Primary GAMLSS fits (gamlss); smoother skeleton as in the main-text Appendix. edf from the fitted
P-spline penalties.


los, 2005). Stage 2 then models sparse individual careers as low-dimensional geometric trans-
forms of that chart. The split is deliberate: the scientific target of Stage 1 is the attainable
ceiling at age x, not a random-effects mean entangled with individual (αi , γi , δi ). A single joint
additive predictor that folds STAR random effects into the same fit as the centile would redefine
f and change the estimand. Growth-reference practice is likewise two-stage (fit the chart, then
assess individuals relative to it). The cost is that primary Stage 2 fits treat fˆ as fixed; we
quantify the resulting sensitivity by a player-cluster bootstrap below rather than relying on a
delta-method approximation to a joint Hessian that the present pipeline does not deliver.

E.2      P-spline effective degrees of freedom
Both primary Stage 1 fits use the same smoother skeleton: monotone-decreasing P-splines for
location, pbm(Age, mono = "down"), and unrestricted P-splines for scale, pb(Age). Smoothing
parameters are chosen by the local maximum-likelihood / GAIC criterion internal to gamlss.
Table 1 reports the effective degrees of freedom (edf) and the fitted penalty weights λ for the
primary models. Location edf is low for both metrics (sprint ≈ 2.7; bolt ≈ 2.0), so the mean
smoother is nearly linear under the monotone constraint. That is consistent with the near-linear
sprint C95 in the main text. For bolt rate, the RACE envelope is the Simplex age-conditional
95th centile, not µ(x) itself: age-varying scale and the nonlinear quantile map can still produce
a clearly curved C95 even when the location edf is near two. Identifiability propositions in the
main text therefore concern the geometry of f = C   b95 , not the edf of µ alone.

E.3      Age-varying dispersion (sprint)
Under a Normal GAMLSS fit for sprint speed (same smoother skeleton), σ̂(25) ≈ 1.29, σ̂(30) ≈
1.39, and σ̂(35) ≈ 1.49 ft/sec, indicating increasing conditional dispersion with age.

E.4      Player-cluster bootstrap of Stage 1 plug-in (sprint)
To quantify sensitivity of Stage 2 summaries to Stage 1 uncertainty we resample athletes with
replacement (preserving within-athlete seasons), refit the GAMLSS C95, and refit the Laplace
STAR-NLME on the new envelope (script 11 bootstrap envelope star.R; B = 200, 199 suc-
cessful replicates). Figure 1 shows pointwise bootstrap bands for the sprint envelope; Figure 2
shows the bootstrap distribution of ρ̂αδ and µ̂δ . The primary point estimate ρ̂αδ = −0.80 sits
in the left tail of a still strongly negative bootstrap distribution (median ≈ −0.70; percentile
interval (−0.83, −0.11)). The upper endpoint near zero is driven by a minority of resamples
that yield atypical ceilings; the median better summarizes the bulk of the distribution. The sign
of the level–tempo association is therefore stable under envelope re-estimation, while the mag-
nitude is sensitive to which athletes define the ceiling—as expected for a high-centile plug-in.
We restrict this Stage 1–Stage 2 bootstrap to sprint speed. Bolt rate combines a weighted Sim-
plex Stage 1/Stage 2 pipeline with three random effects on a smaller athlete panel (n = 141);
cluster-resampling both layers is substantially more prone to non-convergence and unstable


                                                   5

                                        sprint C95 envelope with player cluster bootstrap band
                                        B = 200; shaded = 2.5 to 97.5% percentile band; solid = point estimate C95
       Sprint speed C95 (ft/sec)   31




                                   30




                                   29




                                   28




                                   27


                                          20                        25                   30                              35                  40
                                                                               Age (years)


Figure 1: Sprint speed: player-cluster bootstrap bands for the Stage 1 C95 envelope (B = 199
successful replicates) with the primary GAMLSS fit overlaid.

                                                             ^
                                   Bootstrap distribution of ρ                                                               ^
                                                                                                   Bootstrap distribution of µ
                                                               αδ                                                              δ

                             6
                                                                                               6



                             4
                                                                                               4
      Density




                                                                                     Density




                             2                                                                 2




                             0                                                                 0
                                                  −0.5                   0.0                            −0.3      −0.2        −0.1   0.0   0.1
                                                           ^
                                                           ρ                                                                  ^
                                                                                                                              µ
                                                             αδ                                                                 δ




Figure 2: Sprint speed: bootstrap distributions of ρ̂αδ and µ̂δ from refitting Stage 1 and Stage 2
on player-cluster resamples (B = 199). Vertical lines mark the primary point estimates.


upper-centile fits than the Gaussian two-parameter sprint case, so a comparable bolt interval
is not reported. Full joint Stage 1–Stage 2 estimation remains a natural extension; the sprint
bootstrap already answers the immediate applied question of whether the reported association
is an artefact of a single fixed fˆ.

E.5       Stage 1 engine checks (quantile and expectile)
The primary envelope is the GAMLSS age-conditional 95th centile: a growth-chart object esti-
mated by distributional regression, with age-varying scale, metric-matched families, an in-model
monotone mean, and a coherent multi-centile fan (main text, Section 2.1). Direct quantile re-
gression targets the same estimand FY−1   |x (τ ) without a full conditional distribution (Koenker,
2005); expectiles are a different functional (Newey and Powell, 1987) and enter only as a stress
probe. We fit B-spline quantile regression and asymmetric least-squares expectiles at τ = 0.95


                                                                                 6

                                 Stage−1 envelope engines (sprint, tau = 0.95)
                            31




                            30
    Sprint speed (ft/sec)




                            29




                            28




                            27
                                   20                       25                   30                     35
                                                                           Age (years)

                                     Expectile (free)   Expectile (mono)   GAMLSS C95 (mono)   Quantile (free)   Quantile (mono)




Figure 3: Sprint Stage 1 curves at τ = 0.95: primary GAMLSS C95 versus quantile and expectile
fits (free) and post-hoc monotone SCAM projections.


(bolt: opportunity-weighted), report the unconstrained curves, and—as a soft longevity reg-
ularizer only—optionally project each fitted curve onto a monotone-decreasing path from a
shape constrained additive model (SCAM; Pya and Wood, 2015) with basis bs=’mpd’. That
SCAM step is a post-hoc shape projection on the estimated curve (unique ages), not a joint
monotone quantile/expectile likelihood and not comparable to GAMLSS pbm(mono = "down")
inside the observation model. The contrast underscores why GAMLSS remains primary: com-
petitors either omit the conditional law (quantile) or estimate the wrong functional (expec-
tile), and neither embeds sports-longevity monotonicity in the Stage 1 likelihood. Script:
15 envelope engine robustness.R.
    Figures 3–4 overlay free and projected curves on the GAMLSS C95. Unconstrained quan-
tile fits are variable in the upper tail; monotone projections reshape them and need not track
GAMLSS—exactly the instability one expects when a thin upper tail is estimated without a
distributional scale model. Expectile paths are smoother and closer to GAMLSS for sprint, but
an expectile is still not a C95. Table 2 reports Stage 2 Laplace STAR-NLME fits that plug in the
monotone projections (sprint with γ fixed as in the primary analysis). The level–tempo associa-
tion stays strongly negative (sprint ρ̂αδ ∈ {−0.79, −0.79, −0.75}; bolt ∈ {−0.77, −0.70, −0.92}).
Envelope geometry, however, is partly engine-dependent: linear R2 of the Stage 1 curve over ages
20–40 is > 0.999 for GAMLSS sprint C95, about 0.988 for the expectile projection, and about
0.966 for the quantile projection. We therefore treat GAMLSS as the primary growth-chart
ceiling that justifies the linear/curved Stage 2 design, claim robustness of ρ̂αδ under alternative
plug-ins, and do not claim invariance of envelope shape across engines.




                                                                             7

                        Stage−1 envelope engines (bolt, tau = 0.95)


                  0.6



                  0.5
      Bolt rate




                  0.4



                  0.3



                  0.2



                          20                        25                     30                      35
                                                                  Age (years)

                            Expectile (free)   Expectile (mono)   GAMLSS C95 (mono)   Quantile (free)   Quantile (mono)




Figure 4: Bolt Stage 1 curves at τ = 0.95: primary GAMLSS C95 versus quantile and expectile
fits (free) and post-hoc monotone SCAM projections.

Table 2: Stage 2 Laplace STAR-NLME ρ̂αδ under the primary GAMLSS C95 and under mono-
tone SCAM projections of quantile/expectile curves (sensitivity plug-ins).
Metric                                  Stage 1 plug-in                                     ρ̂αδ                          µ̂δ
Sprint                                  GAMLSS C95 (primary)                              −0.79                      −0.21
Sprint                                  Quantile + SCAM projection                        −0.79                      −0.24
Sprint                                  Expectile + SCAM projection                       −0.75                      −0.11
Bolt                                    GAMLSS C95 (primary)                              −0.77                      −0.38
Bolt                                    Quantile + SCAM projection                        −0.70                      −0.74
Bolt                                    Expectile + SCAM projection                       −0.92                      −1.01
Source: Script 15 envelope engine robustness.R. Quantile (Koenker, 2005); expectile (Newey and Powell,
1987); SCAM projection (Pya and Wood, 2015). Primary GAMLSS C95 remains the scientific reference; SCAM
rows are post-hoc monotone projections, not peer Stage 1 engines.


F         Simulation details
F.1               Design
We simulate from known envelopes—linear, quadratic, and Gompertz—with individual param-
eters drawn from an MVN with known ραδ ∈ {−0.8, −0.4, 0, 0.4}. Sparsity is set to ni ∈ {3, 5, 8}
observations per individual and residual scales matched to the application. For each scenario we
compare: (a) Laplace STAR-NLME; (b) separate per-athlete STAR fits with post-hoc correla-
tion of (α̂i , δ̂i ); (c) a random-intercept-and-slope Gaussian mixed model on the raw scale. Monte
Carlo size is B = 50 replicates per cell (1,800 cells in the full factorial). Tables 3–5 summarize
the three main-text questions; replicate-level files ship with the reproduction archive.




                                                                    8

Table 3: Simulation Question 1 (linear envelope): Monte Carlo mean ρ̂αδ from hierarchical
STAR-NLME versus post-hoc correlation of separate fits (B = 50).
True ραδ                          ni                          Hierarchical                          Separate
−0.8                               3                             −0.80                                −0.83
−0.8                               5                             −0.79                                −0.82
−0.8                               8                             −0.80                                −0.81
−0.4                               3                             −0.36                                −0.65
−0.4                               5                             −0.37                                −0.55
−0.4                               8                             −0.39                                −0.49
 0.0                               3                              0.07                                −0.46
 0.0                               5                              0.05                                −0.28
 0.0                               8                              0.00                                −0.19
 0.4                               3                              0.52                                −0.31
 0.4                               5                              0.40                                −0.05
 0.4                               8                              0.40                                 0.12
Source: simulation results latest.csv; linear envelope cells only. Separate: Pearson correlation of per-athlete
STAR point estimates.


F.2    Question 1: correlation recovery
Table 3 reports Monte Carlo means of ρ̂αδ under a linear envelope (the geometry closest to the
sprint application). The hierarchical Laplace fit tracks the true association across the sparsity
grid. Post-hoc correlations of separate athlete fits are unreliable under sparsity: at ραδ = 0.4
they are near zero or wrong-signed for ni ≤ 5, while the hierarchical estimand remains close to
the truth. Under strongly curved envelopes (quadratic, Gompertz) recovery of ραδ is harder for
every method; those cells are in the archive and are not the primary support for the population
association claimed in the application.

F.3    Question 2: geometry and timing
Table 4 summarizes timing recovery at ραδ = −0.8. Under an exactly linear envelope, free
γi is not meaningfully recovered: RMSE is large and the correlation with truth is unavailable
(matching Proposition 1). Under quadratic and especially Gompertz envelopes, RMSE falls and
Cor(γ̂i , γi ) becomes positive, so finite-sample behaviour tracks the curved case of Proposition 2
beyond the local neighbourhood used in the proof.

F.4    Question 3: envelope misspecification
Table 5 contrasts a correctly specified Stage 2 template with a geometry-mismatched template
(linear truth fit with a curved working envelope, or curved truth fit with a linear working
envelope) at ραδ = −0.8 and ni = 5. Misspecification attenuates or distorts ρ̂αδ and inflates
timing error when curvature is present in the truth. Matching qualitative geometry—linear
versus clearly curved—matters more than modest vertical shifts of a correctly shaped template.


References
O. E. Barndorff-Nielsen and B. Jørgensen. Some parametric models on the simplex. Journal of
  Multivariate Analysis, 38(1):106–116, 1991. doi: 10.1016/0047-259X(91)90034-Y.

T. J. Cole and P. J. Green. Smoothing reference centile curves: The LMS method and penalized
  likelihood. Statistics in Medicine, 11(10):1305–1319, 1992.

                                                      9

Table 4: Simulation Question 2: timing recovery at ραδ = −0.8 (B = 50). Entries are Monte
Carlo means of RMSE(γ̂) and Cor(γ̂, γ).
Envelope                            ni                        RMSE(γ̂)                            Cor(γ̂, γ)
Linear                              3                             2.09                                —
Linear                              5                             3.24                                —
Linear                              8                             3.27                                —
Quadratic                           3                             2.87                               0.09
Quadratic                           5                             2.23                               0.22
Quadratic                           8                             1.77                               0.14
Gompertz                            3                             1.64                               0.43
Gompertz                            5                             1.38                               0.50
Gompertz                            8                             1.39                               0.50
Source: Same Monte Carlo as Table 3. Dashes: correlation not reported when timing is effectively unidentified
under the linear truth.


Table 5: Simulation Question 3: correctly specified versus geometry-misspecified Stage 2 at
ραδ = −0.8, ni = 5 (B = 50). Monte Carlo means.
Truth            ρ̂ (correct)       ρ̂ (misspec.)         RMSE(γ̂) (correct)         RMSE(γ̂) (misspec.)
Linear              −0.79                 0.03                   3.24                          —
Quadratic           −0.72                −0.97                   2.23                         5.10
Gompertz            −0.14                −0.97                   1.38                         4.88
Source: Same Monte Carlo. Misspecification swaps linear and curved working templates as in the simulation
script. Dashes: timing RMSE under the reverse misspecification not reported for the linear-truth cell in the
archived summary.


T. Kneib. Beyond mean regression. Statistical Modelling, 13(4):275–303, 2013. doi: 10.1177/
  1471082X13494159.

R. Koenker. Quantile Regression. Cambridge University Press, Cambridge, 2005.

K. Kristensen, A. Nielsen, C. W. Berg, H. Skaug, and B. M. Bell. TMB: Automatic differen-
  tiation and Laplace approximation. Journal of Statistical Software, 70(5):1–21, 2016. doi:
  10.18637/jss.v070.i05.

D.-J. Lee. RACE/STAR paper analysis code. GitHub repository, 2026. Available at https:
  //github.com/idaejin/race-star-code.

W. K. Newey and J. L. Powell. Asymmetric least squares estimation and testing. Econometrica,
 55(4):819–847, 1987.

N. Pya and S. N. Wood. Shape constrained additive models. Statistics and Computing, 25(3):
  543–559, 2015.

R. A. Rigby and D. M. Stasinopoulos. Generalized additive models for location, scale and shape.
  Journal of the Royal Statistical Society: Series C (Applied Statistics), 54(3):507–554, 2005.

R. A. Rigby, M. D. Stasinopoulos, G. Z. Heller, and F. De Bastiani. Distributions for Modeling
  Location, Scale, and Shape: Using GAMLSS in R. Chapman and Hall/CRC, Boca Raton,
  FL, 2019. doi: 10.1201/9780429298547.




                                                     10


