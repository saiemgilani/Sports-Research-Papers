<!-- source: library/preprints/arXiv/2026/2026 - Learning Latent Memory States from Longitudinal Athlete Monitoring Data - Lee.pdf -->
<!-- item: https://arxiv.org/abs/2608.06290 -->
<!-- authors: Dae-Jin Lee -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Learning Latent Memory States from Longitudinal Athlete Monitoring Data

                                                  Learning Latent Memory States from Longitudinal Athlete
                                                                                    Monitoring Data
                                                                                           Dae-Jin Lee∗

                                                                                          6 August 2026



                                                                                              Abstract
                                                       We propose a new unit of analysis for longitudinal data: the Latent Memory Table. The
                                                   scientific contribution is not the encoder. It is that table, treated as a reusable statistical
                                                   object on the same footing as a matrix of principal-component scores, a table of estimated
arXiv:2608.06290v1 [stat.CO] 6 Aug 2026




                                                   random effects, or a table of predicted probabilities. We estimate a statistical table that
                                                   summarizes recent longitudinal history and is intended to be stored, queried, analysed and
                                                   reused throughout the statistical workflow. A memory operator maps each masked windowed
                                                   history to a finite-dimensional state; collecting those states with uncertainty yields the Latent
                                                   Memory Table. Validation is organized around six properties—recoverability, personalization,
                                                   temporal coherence, interpretability, stability and reusability—summarized by a composite
                                                   quality index Q; the Transformer, the SoccerMon case study and the simulations exist to
                                                   argue that this table deserves that status. Classical exponentially weighted moving averages
                                                   and related short- and long-horizon scalar summaries arise as restricted, typically univariate
                                                   special cases of the same operator class. A simulation study with known memory mechanisms
                                                   shows that Q and rotation-invariant recovery scores discriminate genuine multivariate or
                                                   personalized memory from negative controls and from misspecified windows, whereas regime
                                                   classification accuracy alone does not. SoccerMon serves as an empirical case study: a
                                                   constructed Latent Memory Table attains Q ≈ 0.73 versus about 0.40 for classical and lagged
                                                   principal-component baselines, with incremental held-out value for some wellness targets and
                                                   Procrustes ensembles for row-wise reliability.

                                          Keywords: Latent Memory Table; unit of analysis; computational statistics; multivariate
                                          longitudinal data; validation theory; uncertainty quantification; athlete monitoring.
                                          MSC 2020: 62H25; 62M10; 62P10; 68T07.


                                          1       Introduction
                                          Longitudinal monitoring increasingly records irregular, multivariate, partially observed histories
                                          for each unit—subjects, patients, athletes or devices—and the statistical task is to retain what
                                          matters from recent history as a validated statistical object that later analyses can reuse. A
                                          common modelling reflex is to compress recent history into a few prespecified scalar summaries—for
                                          example exponentially weighted moving averages (EWMA) or other fixed-horizon smoothers—or
                                              ∗
                                              IE University, School of Science and Technology, Cardenal Zuñiga, S/N, 40003 Segovia, Spain. Email:
                                          Dae-Jin.Lee@ie.edu. ORCID: 0000-0002-8995-8535.


                                                                                                  1

to train end-to-end predictors of an application-dependent endpoint. Prespecified scalars are
typically univariate, discard cross-variable interactions and missingness structure, and cannot
adapt to the observed multivariate dependence. End-to-end predictors optimize short-term scores
while leaving underspecified the scientific object of interest: the validated Latent Memory Table.
   Elite athlete monitoring is a concrete instance of this problem: subjective self-reports (session
rating of perceived exertion, wellness) mix with sparse objective Global Positioning System (GPS)
and heart-rate signals (Gabbett, 2016; Hulin et al., 2016). We use it as a case study, not as the
boundary of the methodology.
   We reframe the problem around a memory operator

                             Mθ : HW → Rd ,           mi (t) = Mθ (Hi,t ),

mapping a masked history Hi,t over a window of length W to a fixed-dimensional latent memory
state mi (t). Collecting states with uncertainty yields the Latent Memory Table T = {m
                                                                                     b i (t), Σ
                                                                                              b i (t)}
(Figure 1): a rectangular object with columns for unit, date, coordinates and uncertainty.

     We propose a new unit of analysis for longitudinal data: the Latent Memory Table.
     The scientific contribution is not the encoder. It is the validated Latent Memory Table.
     We estimate a statistical table that summarizes recent longitudinal history.

Unlike a prediction score or a transient embedding, a Latent Memory Table is intended to be
stored, queried, analysed and reused throughout the statistical workflow—on the same footing
as a matrix of principal-component scores, estimated random effects, or a table of predicted
probabilities. Any sequence encoder (Transformer, long short-term memory network (LSTM),
linear map, PCA of lags) is only an estimator M
                                              cθ of the memory operator. Classical EWMA-
type smoothers belong to the same operator class as low-dimensional special cases (Section 3).
The Transformer, SoccerMon and the property system P are instruments in service of that
claim: a P-validated Latent Memory Table supports statistical operators—paths, anomaly scores,
neighbourhoods, clustering and covariate use—without retraining (Section 10; property P6 ), and
can add information beyond classical fixed scalar summaries when those are available. The
central question is therefore not whether a network classifies well, but whether the Latent Memory
Table deserves to be treated as a reusable unit of analysis, under known simulation mechanisms
and on an empirical case study (Sections 3, 8, 7). We formalize the memory operator, treat
classical fixed scalar summaries as special cases, and define usefulness via a property system
P = {P1 , . . . , P6 } and a composite quality index Q (Section 3). The simulation study asks
whether a constructed Latent Memory Table recovers known memory mechanisms—and fails
negative controls—on the same P/Q scale used empirically; SoccerMon is then an empirical
case study of multivariate longitudinal athlete monitoring, including an incremental-value check
against classical workload scalars when those are present. We do not claim encoder uniqueness,
universal optimality of W = 28, physiological truth, causality or endpoint prediction. Models
fitted later on rows of the Latent Memory Table—mixed-effects and other regression models,
survival or joint models, functional data analyses, time-series forecasting, clustering—are licensed
by P6 but are not primary analyses here; Section 10 only maps that operator family. Software is
outlined in Section 9.

                                                  2

2    Background and related work
Irregular multivariate panels with informative missingness arise in clinical monitoring and in elite
sport (Midoglu et al., 2024; Rossi et al., 2018; Che et al., 2018). Domain practice often collapses
recent history to EWMA-type scalars or rolling ratios with predetermined decay (Gabbett, 2016;
Hulin et al., 2016); those tools remain useful but are not a general memory representation. To
our knowledge there is no published multivariate Latent Memory Table for athlete monitoring
that is validated independently of a single endpoint.
    Medical informatics has developed encoders for sparse, irregular longitudinal data, including
recurrent models with missingness mechanisms (e.g. GRU-D, Che et al. 2018), multi-time attention
networks (Shukla and Marlin, 2021) and self-supervised Transformers for sparse clinical series
(Tipirneni and Reddy, 2022). Recent lines push the same machinery further toward endpoint tasks:
Transformer-augmented latent-variable survival models (Öğretir et al., 2025), Transformer–VAE
clustering of longitudinal electronic health records jointly with survival (Qiu et al., 2025) and
continuous-time longitudinal representation learning for disease progression (Zeghlache et al.,
2024). In each case the product is a predictor (or a task-tied latent) rather than an exported, multi-
purpose table. Closer in spirit, but still distinct, are latent spline models for intensively collected
ordinal digital-health series (Lunt et al., 2025) and classical alignment/prediction pipelines for
irregular repeated measurements (Eekhout et al., 2023). Those approaches address irregular
longitudinal structure without framing classical scalar summaries as restricted memory operators,
without a multi-property validation system for an exported Latent Memory Table, and without
separating estimation of that table from endpoint modelling.
    Mixed-effects, joint longitudinal–survival and functional data models provide the natural
setting in which a validated Latent Memory Table T can later enter as a time-varying covariate
or functional input (Tsiatis and Davidian, 2004; Rizopoulos, 2012; Ramsay and Silverman,
2005). We construct and P-validate T so those operators have a well-defined input; fitting a
particular endpoint model is left as subsequent work enabled by the table. Masked sequence
encoders for irregular panels are therefore well explored in computational medicine, whereas
the present reframing—the Latent Memory Table as reusable statistical object, with classical
summaries as special cases, property system P with composite Q, table-level uncertainty, and
mechanism-recovery simulation with negative control—is the methodological gap we address.


3    Latent memory states and a property system for validation
This section formalizes the Latent Memory Table motivated in Section 1. We introduce a memory
operator that maps a masked windowed history to a latent memory state, collect states into T ,
place classical scalar summaries as restricted special cases of the same operator class, and state a
property system P under which usefulness of T is assessed. Latent coordinates are identified only
up to rotation, so subsequent inference focuses on geometry and validated functionals rather than
on named axes.
    Let i ∈ {1, . . . , N } index athletes and t a discrete day. For window length W , the masked
history
                                                     t
                                Hi,t = (xi,s , δi,s ) s=t−W +1 ∈ HW


                                                  3

collects channel values xi,s and missingness masks δi,s .

Definition 3.1 (Memory operator and latent memory state). A memory operator is a map

                                             Mθ : HW → Rd .                                          (1)

The associated latent memory state is

                                         mi (t) = Mθ (Hi,t ) ∈ Rd .                                  (2)

Given data, an encoder yields an estimated operator M
                                                    cθ and

                                            b i (t) = M
                                            m         cθ (Hi,t ).                                    (3)

   The estimand T is defined relative to a history domain HW , dimension d, a training criterion
(up to its invariances) and the property system P (Section 3)—not as an arbitrary encoder feature
map or an injury score.

Remark 3.2 (Working summary, not formal sufficiency). We treat mi (t) as a working history
summary. Formal sufficiency would require a fully specified likelihood and target functional
(Tishby et al., 2000; Wainwright and Jordan, 2008); that claim is not made here.

Remark 3.3 (Rotation non-identifiability). If m
                                              b satisfies the training criterion, so typically
does Qm
      b for orthogonal Q. Individual coordinates are therefore not intrinsically identified
without constraints. Inference should focus on rotation-invariant or post-processed objects:
pairwise distances/cosines, neighbourhoods, subspaces, principal directions after training, variance
decompositions and predictive information for auxiliary targets on the Latent Memory Table.
Across random seeds we compare geometry after orthogonal Procrustes alignment (Gower, 1975)
rather than raw coordinates.

Definition 3.4 (Latent Memory Table). The Latent Memory Table is the collection
                                  n                                              o
                                                                                                     (4)
                                                      
                            T =       m        b i (t) : i = 1, . . . , N, t ∈ Ti ,
                                      b i (t), Σ

where mb i (t) is a Procrustes-aligned ensemble mean state and Σ
                                                               b i (t) is the corresponding empirical
covariance across training replicates (Section 7). Row-level reliability summaries (e.g. tr Σ  b i (t),
ensemble cosine similarity, mask sensitivity) belong to T . Methods are compared by the quality
of the Latent Memory Table T , not by the encoder that produced it.

    Operationally, the algorithm returns a rectangular export: one row per athlete–window with
identifiers, date, coordinates m            b d and a reliability summary such as tr(Σ
                               b 1, . . . , m                                        b i (t)) (Figure 1).
That export is the scientific product: a persistent unit of analysis, not a disposable embedding.
   Across domains, recent longitudinal exposure is often compressed into fixed scalar memory
summaries. The prototype is the EWMA of a univariate series xt , zt = λxt + (1 − λ)zt−1 with
predetermined decay λ ∈ (0, 1]. Short- and long-horizon rolling or EWMA summaries, and
ratios of two such horizons, are instances of the same class (Banister, 1991; Foster et al., 2001;
Gabbett, 2016; Hulin et al., 2016; Murray et al., 2017; Lolli et al., 2019; Windt and Gabbett,

                                                       4

     Latent Memory Table                                             a new unit of analysis for longitudinal data

     player_id   date               m1       m2          m3          ···     m32                tr(Σ̂)
     A01         2020-03-01        -0.18     0.41        0.90        ···     -0.82              2.41
     A01         2020-03-08        -0.11     0.38        1.12        ···     -0.71              2.18
     A01         2020-03-15         0.02     0.29        1.05        ···     -0.55              1.94
     A01         2020-03-22         0.15     0.22        0.88        ···     -0.48              2.07
     A02         2020-03-01         0.63    -0.17        0.21        ···     1.04               3.12
     A02         2020-03-08         0.58    -0.09        0.35        ···     0.91               2.86
     ···         ···                ···      ···         ···         ···      ···                ···

                        We propose a new unit of analysis for longitudinal data:
                                   the Latent Memory Table.
Figure 1: Schematic excerpt of the exported Latent Memory Table T : one row per athlete–window
with state coordinates and uncertainty. We propose a new unit of analysis for longitudinal data:
                      Like PCA scores or random effects: store · query · analyse · reuse.
the Latent Memory Table—meant to be stored, queried, analysed and reused, not an embedding.


2019); in the SoccerMon case study they appear as acute training load (ATL), chronic training
load (CTL) and the acute:chronic workload ratio (ACWR). We treat these objects as degenerate
memory operators: useful as fixed dashboards, yet typically univariate, misspecification-blind
and missingness-agnostic relative to a joint history Hi,t . The table T targets the complementary
object—a multivariate, missingness-aware learned summary—of which fixed scalars are special
cases (Proposition 3.1).
    Usefulness of T is membership in a finite property system

                                           P = {P1 , . . . , P6 },                                                   (5)

each Pj a formal requirement on Mθ (equivalently, on T ). Scores Sj (T ) ∈ [0, 1] are empirical
tests of those requirements, not the requirements themselves.

Definition 3.5 (Property system P). Let mi (t) = Mθ (Hi,t ) and let R denote a known longi-
tudinal regime label (here Team×Season). Write S for a similarity on Rd (cosine unless stated
otherwise). The properties are:

P1 . Recoverability. There exists a (possibly randomized) decoder ψ such that ψ(mi (t)) recovers
    Ri,t above chance; equivalently, I(mi (t); Ri,t ) > 0 at a nontrivial rate.

P2 . Personalization. Within-athlete similarity dominates cross-athlete similarity,

                           E S(mi (t), mi (t′ )) > E S(mi (t), mj (s)) ,
                                                                   
                                                                                      i ̸= j,

    after removing trivial adjacency induced by overlapping windows.

P3 . Temporal coherence. The lag profile
                                                                      
                                    ρm (h) = E cos{mi (t), mi (t + h)}

    is nonincreasing in h on the scale of the memory horizon, absent abrupt process changes.

P4 . Interpretability (alignment). There exist low-dimensional summaries u(mi (t)) (e.g. leading
    PCs) and interpretable constructs xi (t) (e.g. exposure or response channels) such that con-

                                                     5

    ditional independence fails: u(mi (t)) ̸⊥⊥ xi (t) | R (equivalently, residual association remains
    after conditioning on regime).

P5 . Stability. The geometry of T (pairwise similarities and recoverable subspaces) varies continu-
    ously in the operating choices (W, d, stride, mask, encoder) on a prespecified neighbourhood
    of the reported configuration.

P6 . Reusability. For a family of targets {Y (1) , . . . , Y (K) } not used to train Mθ , the fixed table
    retains incremental predictive information beyond a classical baseline for more than one Y (k) .

Definition 3.6 (P-validity). A table T is P-valid if it satisfies P1 , . . . , P6 in Definition 3.5, as
assessed by the tests in Table 1 and, where available, by simulation recovery of a known memory
process.

    Normalized scores Sj (T ) ∈ [0, 1] operationalize each test. The Latent Memory Table Quality

                                                        6
                                                   1X
                                         Q(T ) =      Sj (T )                                         (6)
                                                   6
                                                     j=1


is an equally weighted aggregate test statistic for P. Alternative weights are sensitivity analyses.
Q compares tables (learned, classical, PCA,. . . ), not architectures in isolation.

Proposition 3.1 (Classical summaries as degenerate cases of P). Fix a univariate load series
xt and λ ∈ (0, 1]. The EWMA recursion zt = λxt + (1 − λ)zt−1 induces a memory operator
MEWMA
 λ    : HW → R with d = 1, no cross-channel mixing and no mask dependence. Windowed or
dual-horizon EWMA summaries, and scalar ratios of two such memories, are instances of the
same class. Relative to P, these operators are degenerate:

 • P1 can hold only for regimes visible in the single channel x;

 • P2 reduces to path identity of a shared scalar smoother (no learned subject-specific geometry);

 • P4 –P6 cannot exploit multivariate missingness-aware history beyond what is already collapsed
    into zt (or a short/long pair);

 • P5 is exhausted by sensitivity in λ (or the two window lengths), not by a representation
    dimension or encoder class.

They sit inside the operator formalism but occupy a low-dimensional corner of P.



4     Estimation
The encoder below is only the computational means of constructing T .
    Each day is represented by the concatenation of standardized channel values and their
availability masks, together with sinusoidal positional encoding. We use a compact two-layer
Transformer encoder with mean pooling over observed days (padding masked) to produce mi (t) ∈
Rd . Operating choices are W = 28 (chronic-load horizon), stride 7, twelve value channels
plus twelve masks, and d = 32; full hyperparameters appear in Appendix A. Sensitivity to

                                                    6

                  Table 1: Property system P and corresponding empirical tests.
 Property              Formal content                             Empirical test

 P1 Recoverability     Regime information retained in mi (t)      Regime classification; subspace
                                                                  recovery in simulations

 P2 Personalization    Within-athlete > between-athlete           Cosine contrasts; subject-identity
                       similarity                                 classification; sim calibration

 P3 Temporal           Gradual lag decay of ρm (h)                Lagged cosine; persistence recovery in
 coherence                                                        simulations

 P4 Interpretability   Residual alignment with domain             Conditional associations with domain
                       constructs given R                         constructs

 P5 Stability          Geometry stable in (W, d, stride, . . .)   Sensitivity grid (partially reported)

 P6 Reusability        Multi-target information beyond            Fixed-representation multi-outcome
                       classical baselines                        prediction


d ∈ {16, 32, 64} is in Appendix F. Training uses AdamW (Loshchilov and Hutter, 2019) with
the auxiliary Team×Season criterion of Section 4; checkpoints are selected by held-out regime
accuracy.
    We train with an auxiliary Team×Season classification criterion: each window is labelled
by the crossed factor of club and season, yielding four classes {Team A–2020, Team A–2021,
Team B–2020, Team B–2021}, optimized by weighted cross-entropy. The criterion is not the
estimand: it only forces rows of T to retain regime information for testing P1 . Richer criteria
(reconstruction, contrastive personalization) are left for future work.
    Train/test splitting is player-grouped : all windows of held-out athletes form the test set, so
evaluation does not leak identity through overlapping windows of the same player. In the reported
run: 50 training athletes (4,216 windows) and 16 test athletes (1,261 windows), using the W = 28,
stride-7 scheme of Appendix A.

Remark 4.1 (Standardization). Channel standardization is fit on training athletes only and then
applied to all windows (training and held-out), preventing leakage of test-athlete scale information
into the estimator.


5    Empirical case study: SoccerMon
As an empirical case study of the methodology—not as its definitional domain—we analyse
anonymized monitoring from two professional football teams (Team A, Team B) across seasons
2020 and 2021 (Midoglu et al., 2024). SoccerMon combines two complementary data layers:

 • Subjective / self-reported streams (from the club wellness and training-load questionnaires):
    session-RPE and derived internal load, ATL, CTL and ACWR, together with daily wellness
    items (fatigue, soreness, sleep quality and duration, stress, mood, readiness), plus match-
    exposure, illness and injury event logs;

 • Objective / sensor streams: sparse GPS and heart-rate summaries recorded on instrumented
    sessions.

                                                      7

                        Table 2: Windows and athletes by Team×Season.
              Regime            Windows   Athletes   Mean observed days / window
              TeamA–2020           1323         27                               28.0
              TeamA–2021           1474         30                               28.0
              TeamB–2020           1350         31                               28.0
              TeamB–2021           1330         32                               28.0
              Total                5477         66                                 —


The operator is estimated on the joint multivariate history, so rows of T mix self-report and
device channels under a common missingness mask.

Remark 5.1 (Subjective measurement). Wellness and RPE are athlete self-reports with discrete
scales, possible reporting bias and intermittent non-response. Associations between principal
directions of m
              b i (t) and sleep, fatigue or readiness should therefore be read as alignment with
reported constructs, not as validation against laboratory physiology.

    Missingness is severe and systematic, and differs by data layer: GPS and HR are often available
only on instrumented sessions; subjective wellness is intermittently missing; internal-load coverage
is higher but not complete (Appendix B, Figure 13). Masks δi,s are therefore part of Hi,t .
    Calendar-aligned 28-day windows with stride 7 yield 5,477 windows from 66 athletes with
sufficient history (Table 2).


6    Validating the Latent Memory Table
Each row of T is an athlete–time pair (i, t) with coordinates m
                                                              b i (t) ∈ Rd . Because axes may rotate
(Remark 3.3), we validate table geometry—distances, neighbourhoods, trajectories, subspaces and
utility—against P (Definition 3.5), not raw column names. Team×Season classification is only
the auxiliary criterion used to estimate the operator. The subsections below follow the ladder
P1 –P4 .

Structure (P1 ). Twenty-eight-day histories should produce states with recoverable systematic
structure. On held-out athletes, regime recovery reaches Transformer accuracy 0.632, linear
classifier accuracy on fixed m 0.645 and kNN purity 0.651, against chance 0.25 (Table 3). A
linear classifier on fixed m matching (or exceeding) the neural classification head shows that the
information resides in the table rows, not only in the head. PCA of held-out states shows partial
regime separation with overlap and regime centroids (Figure 2); silhouette 0.090 confirms that
regimes are not cleanly clustered—as expected under shared sport physiology.

Personalization beyond regime (P2 ). The table should not be only a Team×Season code; it
should retain athlete-level heterogeneity. Coordinates are not interpreted individually; we compare
pairwise geometry. A three-way cosine comparison separates (i) same athlete, (ii) different athlete
/ same regime and (iii) different athlete / different regime, using pairs at least two window steps
apart to reduce mechanical overlap from stride-7 windows (Figure 3). Medians are approximately


                                                 8

       Table 3: Structure of the Latent Memory Table (Team×Season). Chance = 0.25.
                      Metric                                                Value
                      Transformer test accuracy                             0.632
                      Linear classifier on fixed m (player-grouped)         0.645
                      kNN regime purity (k = 15)                            0.651
                      Silhouette (Team×Season)                              0.090


                    Geometry of the latent-state table (held-out athletes)
               6

               4

               2
        PC2




               0

              −2
                                                                               TeamA–2020
                                                                               TeamA–2021
              −4                                                               TeamB–2020
                                                                               TeamB–2021
                         −6         −4         −2           0          2            4
                                                     PC1

Figure 2: Geometry of the table on held-out athletes: leading principal components (PC1–PC2)
coloured by Team×Season, with centroids and covariance ellipses.


0.62 (same athlete), 0.66 (same regime) and 0.05 (different regime). Cross-regime separation
is therefore the dominant pairwise signal under the present objective. Same-athlete similarity
remains far above cross-regime similarity, and subject-identity classification with a linear model
on fixed states reaches accuracy 0.241 versus chance ≈ 0.016 (Table 4), so individual signal is
present—but largely subordinate to regime geometry in pairwise cosine space. This motivates
richer personalization objectives and within-regime analyses below.

                          b i (t) should evolve as a temporally coherent state, not as an
Temporal coherence (P3 ). m
independent encoding of each window. The persistence function

                            ρbm (h) = mediani,t cos{m
                                                    b i (t), m
                                                             b i (t + h)}




                                                 9

                                           Table 4: Personalization and temporal coherence of table rows.
                                             Metric                                                           Value
                                             Same-athlete cosine (median; lag ≥ 2 steps)                      0.622
                                             Different-athlete, same-regime cosine                            0.661
                                             Different-athlete, different-regime cosine                       0.046
                                             Subject-identity linear classification accuracy                  0.241
                                             Subject-identity chance                                          0.016
                                             Adjacent-window cosine (median)                                  0.950
                                             Lag-3 window cosine (median)                                     0.881
                                             Persistence horizon (first lag with median < 0.90)              9 steps

                                                             Personalization geometry of the latent-state table
                                          1.00

                                          0.75

                                          0.50
          Cosine similarity of mî (t)




                                          0.25

                                          0.00

                                         −0.25

                                         −0.50

                                         −0.75

                                                      Same athlete            Different athlete         Different athlete
                                                      median 0.622             same regime              different regime
                                                                               median 0.661              median 0.046

Figure 3: Three-way personalization geometry. Same-athlete pairs exclude adjacent windows
(minimum lag of two steps).


decays smoothly with lag (Figure 4). Player-level bootstrap bands remain tight; the first lag
at which the median falls below 0.90 is h = 9 window steps (about nine weeks under stride 7).
Adjacent and lag-3 medians are 0.950 and 0.881. Part of adjacent similarity is mechanical
(overlapping days); the multi-lag decay and bootstrap uncertainty are the scientifically relevant
features. Individual PC trajectories illustrate that rows form paths rather than an unstructured
cloud (Figure 5). The plot is descriptive of state dynamics, not a prediction-accuracy display.
Using the same y-scale across Team×Season panels makes amplitude comparisons interpretable:
flatter curves indicate lower within-panel temporal variation (relative stability), whereas larger
oscillations indicate stronger temporal movement in that component. Ensemble bands summarize
estimation reliability along each path.

Interpretability of subspaces (P4 ). Principal directions of the table should align with
reported load and wellness constructs after conditioning on Team×Season. This is geometric
alignment with self-report summaries, not physiological mechanism. Leading associations include
sleep with PC2 (r = 0.558; within-regime partial r = 0.500) and CTL28/ATL/daily load with


                                                                               10

     Temporal persistence of the latent-state table (half-life ≈ 58.7 steps ≈ 411 days)
                                1.00

                                0.95
     Median cosine similarity



                                                                                                          horizon ≈ 9
                                0.90

                                0.85

                                0.80
                                           95% player bootstrap
                                                    ̂
                                           Median ρm(h)
                                           0.90 reference
                                0.75
                                       1       2         3     4     5       6      7     8           9        10
                                                         Lag (window steps; stride ≈ 7 days)

Figure 4: Temporal persistence ρbm (h) with 95% player-bootstrap bands and a 0.90 reference line.


     Table 5: Selected PC–summary associations (Pearson r and within-regime partial r).
                                                   PC     Summary              r   Partial r     n
                                                   PC2    Sleep quality    0.558     0.500     3388
                                                   PC3    CTL28            0.546     0.604     5050
                                                   PC3    ATL              0.543     0.599     5050
                                                   PC3    Daily load       0.537     0.592     5050
                                                   PC4    ACWR            −0.452    −0.536     5050
                                                   PC2    Stress           0.353     0.306     3388
                                                   PC2    Fatigue          0.287     0.238     3388
                                                   PC2    Soreness         0.238     0.234     3388


PC3 (r ≈ 0.54; partial r ≈ 0.59–0.60); ACWR loads on PC4 (Table 5). The same associations
are summarized as generalized additive mixed-model (GAMM) partial smooths fitted with the
R package mgcv (Wood, 2017) (Team×Season fixed effects and player random intercepts) in
Figure 6.


7    Statistical characterization of the table
Having checked P1 –P4 on geometry, we characterize how variance is shared across regimes and
athletes, whether T adds information beyond classical scalars (P6 ), how tables score under the
composite index Q, and how uncertain the estimated states are (P5 under initialization).

Variance decomposition. For the leading principal components (PC1–PC5) we decompose
sums of squares into Team×Season, player-within-regime and residual-within-player components
(Figure 7; Table 6). PC1–PC2 are largely regime-structured; PC3 and especially PC5 carry larger


                                                                          11

          Individual trajectories in the latent-state table (PC2–PC4) with uncertainty bands

                              TeamA 2020                                                                    TeamA 2021
    8                                                        PC2         8
    6                                                        PC3         6
                                                             PC4
    4                                                                    4
    2                                                                    2
    0                                                                    0
   −2                                                                  −2
   −4                                                                  −4

                3         5          7         9         1         1               1          3         5           7          9         1         1
             0-0       0-0        0-0       0-0       0-1       1-0             1-0        1-0       1-0         1-0        1-0       1-1       2-0
          202       202        202       202       202       202             202        202       202         202        202       202       202
                              TeamB 2020                                                                    TeamB 2021
    8                                                                    8
    6                                                                    6
    4                                                                    4
    2                                                                    2
    0                                                                    0
   −2                                                                  −2
   −4                                                                  −4

                3         5          7         9         1         1               1          3         5           7          9         1         1
             0-0       0-0        0-0       0-0       0-1       1-0             1-0        1-0       1-0         1-0        1-0       1-1       2-0
          202       202        202       202       202       202             202        202       202         202        202       202       202



Figure 5: Latent trajectories in PC2–PC4 for representative athletes from each Team×Season,
with ensemble uncertainty bands (B = 50 seeds). Panels use a common y-scale; visually flatter
PC curves therefore indicate lower within-panel temporal variation (relative stability), not a
plotting artifact.

        Table 6: Variance shares (sum-of-squares) and REML player ICC for leading PCs.
                        PC       Regime share           Player share            Residual          ICC (REML)
                          1                 0.438                  0.143               0.419                    0.302
                          2                 0.539                  0.114               0.348                    0.301
                          3                 0.164                  0.319               0.516                    0.473
                          4                 0.153                  0.185               0.662                    0.363
                          5                 0.004                  0.430               0.566                    0.393


player shares. Restricted maximum likelihood (REML) mixed models with Team×Season fixed
effects and player random intercepts yield intraclass correlation coefficients (ICCs) from about
0.30 (PC1–PC2) to 0.47 (PC3) (Table 6). We treat Team and Season as fixed (two levels each),
not as random populations.

Incremental value versus classical summaries (P6 ). When classical fixed summaries are
available in a given domain, a natural question is whether coordinates of T add information
beyond them. As a reusability check on the SoccerMon case study—not as a primary prediction
paper—we compare next-window fatigue, sleep quality and readiness under player-grouped holdout
using (i) classical load/wellness summaries excluding the outcome channel, (ii) the first five PCs of
b i (t) and (iii) both (Figure 8; Table 7). Combined models improve on classical alone for fatigue
m
(R2 0.51 → 0.57) and readiness (0.04 → 0.19); for sleep quality, latent PCs alone already exceed
classical (0.54 vs 0.29), with little further gain from combining. This is case-study evidence that


                                                                    12

                                                                                    mgcv GAMM partial smooths (Team×Season + player RE; raw x)
                                                                    PC2 ∼ Sleep quality                                                           PC3 ∼ CTL28                                                             PC4 ∼ ACWR
                                                             EDF=6.16; mgcv::bam                                                      EDF=6.15; mgcv::bam                                               0.2    EDF=5.94; mgcv::bam
                                     2                                                                                        2.0
 PC2 (mgcv partial effect)




                                                                                                 PC3 (mgcv partial effect)




                                                                                                                                                                           PC4 (mgcv partial effect)
                                                                                                                                                                                                        0.0
                                                                                                                              1.5
                                     1                                                                                                                                                                 −0.2
                                                                                                                              1.0
                                                                                                                                                                                                       −0.4
                                     0                                                                                        0.5
                                                                                                                                                                                                       −0.6
                                                                                                                              0.0
                             −1                                                                                                                                                                        −0.8
                                                                                                                             −0.5
                                                                                                                                                                                                       −1.0
                                                                                                                             −1.0                                                                      −1.2
                             −2
                                                             2.75 3.00 3.25 3.50 3.75 4.00                                           0      100     200 300      400                                          0.0        0.5       1.0     1.5
                                                                      Sleep quality                                                                  CTL28                                                                     ACWR


Figure 6: mgcv GAMM partial smooths for PC2–sleep, PC3–CTL28 and PC4–ACWR
(Team×Season fixed effects and player random intercept; bands are 95% pointwise intervals
for s(x); x on the raw physiological scale).

                                                                             Variance decomposition of the latent-state table
                                                                         ICC≈0.25         ICC≈0.25                                  ICC≈0.38          ICC≈0.22         ICC≈0.43
                                                             1.0
                             Share of total sum of squares




                                                             0.8

                                                             0.6                                                                                                                                                      Team×Season
                                                                                                                                                                                                                      Player (within regime)
                                                                                                                                                                                                                      Residual within player
                                                             0.4

                                                             0.2

                                                             0.0
                                                                           PC1             PC2                                       PC3                PC4             PC5

                                                                Figure 7: Variance decomposition of PC1–PC5 of the Latent Memory Table.


T can add longitudinal information beyond fixed scalar workload summaries for some targets; it
does not claim to replace those summaries, nor that every coordinate is needed in every model.

Latent Memory Table Quality. We score SoccerMon tables as tests of P (Figure 9; Table 8).
The learned ensemble table attains Q ≈ 0.73, versus ≈ 0.41 for concatenated classical summaries
and ≈ 0.39 for lagged PCA. Gains are concentrated in personalization, persistence, robustness
(ensemble similarity) and reusability; interpretability scores for classical summaries are partly
tautological because the same constructs enter both the table and the association library, so Q
should be read as a profile, not a single oracle ranking.

GAMM smooths and functional trajectories. Beyond Pearson associations, the same
mgcv GAMMs (Wood, 2017) with Team×Season fixed effects and player random intercepts yield
significant partial smooths for sleep→PC2, CTL28→PC3 and ACWR→PC4 (Figure 6; Table 9;

                                                                                                                                                   13

                                                  Table 7: Held-out R2 (player-grouped) for next-window wellness.
                                                          Outcome         Classical        Latent PCs   Combined
                                                          Fatigue          0.512             0.472       0.570
                                                          Sleep quality    0.286             0.539       0.544
                                                          Readiness        0.044            −0.078       0.192


                                                      Incremental value of the latent-state table vs classical summaries
                                                                                                                        classical
                                                0.6                                                                     latent_PCs
                                                                                                                        combined
        Held-out R 2 (player-grouped splits)




                                                0.4


                                                0.2


                                                0.0


                                               −0.2
                                                         fatigue                   sleep quality                   readiness

Figure 8: Incremental value of the Latent Memory Table versus classical summaries for next-
window wellness (mean ± 1.96 SE across player-grouped splits).


fitting details in Appendix C). No causal interpretation is claimed. Functional PCA of PC3 paths
(Appendix C, Figure 14) shows that the leading FPC explains ≈ 61% of between-player curve
variability, so rows of T behave as functional longitudinal objects.

Uncertainty of the Latent Memory Table (P5 ). The Latent Memory Table is a statistical
estimate rather than a deterministic embedding. Because coordinates are rotation non-identifiable
(Remark 3.3), we retrain an ensemble of B = 50 encoders (fixed split; seeds vary), align replicates
by orthogonal Procrustes analysis (Gower, 1975; Schönemann, 1966), and report m̄i (t), Σ      b i (t)
and row-wise reliability. Table 10 and Figure 10 summarize initialization stability; additional
diagnostics (coverage association, trajectory bands, heatmaps) are in Appendix D. Row-wise
b i (t) supports treating m
Σ                         b i (t) as a noisy covariate in models fitted on the Latent Memory Table.
Sensitivity to d is in Appendix F; a fuller grid over W , stride, mask and encoder class remains
open.


8    Simulation study
The empirical case study in Section 5 cannot by itself establish that the procedure recovers a
latent memory state: real-world mi (t) is unobserved. Simulations supply the complementary
half of the argument. With a known data-generating process we ask whether tables constructed


                                                                                      14

Table 8: Latent Memory Table Quality on SoccerMon (normalized property scores Sj and
composite Q).
                                          Table                             Q       Str.   Pers.    Persis.       Interp.   Rob.      Reuse
                                          Learned (ensemble)              0.734     0.38    0.62      0.95          1.00    0.85       0.60
                                          Classical summaries             0.407     0.33    0.00      0.55          1.00∗   0.55       0.02
                                          Lagged PCA                      0.386     0.28    0.33      0.72          0.34    0.60       0.04
                                                     ∗
                                                          Classical interpretability is inflated by overlapping feature libraries.

                                                    Latent Memory Table Quality: six-property profile
                              1.0    Q(learned)=0.734
                                     Q(classical)=0.407
                                     Q(pca)=0.386
                              0.8
 Property score Sj ∈ [0, 1]




                              0.6                                                                                                  learned transformer ensemble
                                                                                                                                   classical summaries
                                                                                                                                   pca lagged
                              0.4

                              0.2

                              0.0
                                          ure
                                    Struct Personalizat
                                                       ion        ence        bility obustness                  bility
                                                           Persist Interpreta        R                  Reusa


                                      Figure 9: Six-property quality profiles for learned, classical and PCA tables.


by the same pipeline recover properties of the true memory mechanism under P and Q, and
whether they fail when no stable memory is present. The intended message is methodological:
the framework works because it recovers known properties under distinct memory mechanisms, not
because it succeeds on a single observational panel.

Purpose and evaluation geometry. The design targets settings where the true memory is
multivariate, personalized or temporally richer than fixed scalar smoothers. We do not optimize for
regime classification accuracy as a success criterion. Because latent coordinates are rotation non-
identifiable, recovery is assessed via Procrustes correlation (Gower, 1975), canonical correlations,
pairwise-distance correlation and personalization/persistence functionals (Remark 3.3), on the
same P/Q scale used for SoccerMon.

Simulation design. Four blocks prioritize distinct mechanisms (full factorial deferred to larger
Monte Carlo):

1. Basic recovery (I): True lag weights short-exponential, delayed/gamma or biphasic; compare
                     oracle states, Transformer and linear encoders, PCA-lagged windows and classical EWMA-type
                     summaries.

2. Personalization versus regime (II): Vary subject-specific memory dispersion στ and whether
                     regimes shift exposures only or also memory parameters ψi .



                                                                                           15

Table 9: GAMM summaries for PCk,it = s(xit ) + αg(i,t) + bi (g: Team×Season regime; bi : player
random intercept).
                   Response    Smooth x         n      EDF              p         R2     σ
                                                                                         bb
                   PC2         Sleep         3388        6.16   < 10−16         0.817   1.15
                   PC3         CTL28         5050        6.15   < 10−16         0.610   0.61
                   PC4         ACWR          5050        5.94   < 10−16         0.506   0.43


Table 10: Ensemble uncertainty for the Latent Memory Table (B = 50 seeds; fixed player split;
Procrustes-aligned).
                      Quantity                                              Value
                      Test accuracy (mean ± SD)                        0.614 ± 0.013
                      Mean Procrustes correlation (to seed 0)              0.922
                      Median ensemble cosine similarity                    0.968
                      Median tr(Σb i (t))                                  2.18
                                          
                      Corr tr(Σ), coverage
                              b                                            0.563
                                            
                      Corr tr(Σ),
                              b mask sens.                                 0.527


3. Window misspecification (IV): True horizon W0 ∈ {14, 28} crossed with fitted W ∈ {7, 14, 28, 42},
   asking whether Q and recovery peak near the true memory length.

4. Negative control (V): No stable memory of exposures (scenario F): the ladder must not manu-
   facture strong state recovery or interpretability merely from successful regime classification.

   The DGP generates p AR(1) exposure channels with regime means and subject effects, then
forms the oracle memory
                                            p W
                                            X X 0 −1

                               m0ik (t) =              wkj (ℓ; ψi ) xij,t−ℓ .
                                            j=1 ℓ=0

Estimators see only masked windows of x; they never observe m0 except for oracle scoring.
Protocol, pseudocode and code: memory_reps/sim/ (PROTOCOL.md; drivers under scenario_A–
scenario_D).

Results on the P/Q scale. Pilot Monte Carlo runs (N = 40, T = 90, three replicates;
outputs/sim_nuclear/) are scored exactly as empirical tables. Table 11 summarizes mean Q
and selected property scores by block and estimator.
   Three patterns matter for the methodological claim. First, under genuine memory (blocks
I–II), learned and classical tables both retain regime structure, but Procrustes recovery of m0
remains imperfect for all non-oracle estimators: the simulation diagnoses partial recovery of
a known operator, not perfect reconstruction. Second, under the negative control (block V),
Transformer regime accuracy stays high (Sstructure ≈ 0.82) while interpretability/state-recovery
collapses (Sinterp ≈ 0.23, Procrustes ≈ 0.15), so Q ≈ 0.54. Structure alone does not certify a
memory table—precisely the distinction P was built to enforce. Third, under exponential memory
with true horizon W0 = 28, Transformer Q peaks at fitted W = 28 (0.61) relative to W = 7 (0.55)
and remains comparable at W = 42 (0.60) (Figure 11; Table 12). Window length is therefore an
empirical property of T under P, not a fixed convention carried over from a domain dashboard


                                                    16

                                                        Ensemble stability of the latent-state table
                                                Training variability                                                   Geometry stability after alignment
                                                                                                             1.0
                               0.6
    Held-out regime accuracy




                                                                                    Procrustes correlation
                               0.5                                                                           0.8
                               0.4                                                                           0.6
                               0.3
                                                                                                             0.4
                               0.2
                               0.1                                                                           0.2

                               0.0                                                                           0.0
                                     0     10       20       30        40      50                                  0       10         20        30       40   50
                                                   Ensemble seed                                                                Seed (aligned to seed 0)

Figure 10: Initialization stability: held-out accuracy across seeds and Procrustes correlation of
aligned state tables (B = 50).


Table 11: Simulation study (pilot Monte Carlo): mean Q and selected scores by block (three
replicates). Oracle sees m0 ; classical = EWMA-type summaries; PCA = lagged PCA.
                                         Block                     Estimator                                 Q     Sstr    Sinterp      Procrustes
                                         I recovery                Oracle                        0.71              0.11      1.00           1.00
                                                                   Transformer                   0.66              0.89      0.57           0.39
                                                                   Classical                     0.66              0.94      0.55           0.46
                                                                   PCA-lagged                    0.64              0.95      0.51           0.47
                                         II personalization        Oracle                        0.72              0.03      1.00           1.00
                                                                   Transformer                   0.59              0.77      0.56           0.40
                                                                   Classical                     0.61              0.81      0.57           0.47
                                         V negative control        Transformer                   0.54              0.82     0.23           0.15
                                                                   Classical                     0.57              0.86     0.30           0.16
                                                                   Oracle                        0.39              0.02     1.00∗          1.00∗
                  ∗
                          Oracle m0 is undefined under no memory; scores reflect the degenerate target used in scoring code.


or scalar smoother.
    Taken together, the simulations locate success on mechanism recovery: discrimination of
memory from non-memory, sensitivity to horizon misspecification, and partial reconstruction of
multivariate lag structure under the same property system used on SoccerMon. We also executed
a larger Monte Carlo (MC=200) to confirm the qualitative patterns above. For readability, the
main text reports the pilot Monte Carlo summaries; full MC summaries and reproducibility
materials are provided in the repository.


9             Software architecture and reproducible workflow
The provided codebase is structured around the exported Latent Memory Table, rather than
network parameters. Python is used to build windowed histories, estimate M
                                                                         cθ , and export
T = { (m        b i (t), Ri (t)) } as Parquet/Arrow files. Subsequent analyses—including computa-
       b i (t), Σ
tion of Q(T ), GAMMs, variance decompositions, and manuscript figures—are carried out in R,
eliminating the need to refit the encoder. That language split matches the scientific split between


                                                                                 17

  Table 12: Window misspecification (block IV): Transformer Q when true horizon W0 = 28.
                                            Fitted W     7                        14      28        42
                                            Q (mean)    0.55                     0.56   0.61       0.60

                              Why W = 28? Window sensitivity under a known memory horizon

                         Table quality vs window                                                  Property profile (W = 28 sims)
                                                                                                                          0


                   nominal W = 28                                                1.0     W=7           W = 28
        0.65                                                                             W = 14        W = 42

                                                                                 0.8




                                                             Property score Sj
        0.60
                                                                                 0.6
 Q()




        0.55
                                                                                 0.4
        0.50
                                                                                 0.2
        0.45                                                                     0.0
               7       14         21       28           42                              Recov.     Pers.        Temp.   Interp.   Stab.   Reuse
                            Fitted window length W

Figure 11: Simulation window sensitivity: quality profile versus fitted W under known true
memory horizon (pilot Monte Carlo).


estimating the operator and analysing the table. Source code, figure-reproduction scripts and repro-
ducibility instructions are available at https://github.com/idaejin/latent-memory-states
(Appendix E).


10         Reusability as statistical operators on T
Property P6 (Definition 3.5) requires that a fixed Latent Memory Table retain incremental
information for targets not used to train Mθ . Once T is P-validated, that requirement is naturally
read as a family of statistical operators on the Latent Memory Table—operators that freeze the
encoder and act on rows m  b i (t) (and, where available, Σ
                                                          b i (t)). Section 7 already instantiates one
such operator (lagged regression / incremental R2 ). Here we close the methodological frame by
listing the complementary operators that P licenses without committing to a domain endpoint.
     Formally, write A(T ) for an analysis map that returns paths, scores, neighbourhoods, partitions
or fitted models. Reusability asks that several A remain scientifically meaningful on one exported
Latent Memory Table. The five maps below are not a sports-science menu; they are the standard
longitudinal toolkit applied to a moderate-dimensional state table.
    The path operator treats t 7→ m
                                  b i (t) as a multivariate longitudinal path (Figure 5). Summaries
include location, displacement, occupation of regions and uncertainty bands from Σ         b i (t); the
persistence profile under P3 is the population counterpart. This is the functional-data view of T .
     The anomaly operator, relative to a reference set of past states for unit i,
                                                                                 ⊤ +
                                                                                                                                                  (7)
                                                                                                    
                                                   b i (t) − µ
                                          ai (t) = m         bi                    Γ i b i (t) − µ
                                                                                   b m           bi




                                                                      18

                      Athlete-specific latent cloud                                           Traffic-light coding of ai(t)
        2.0   Historical states
                                                                                    3.5
              Green band
        1.5   Amber band                                                            3.0
              Red band
        1.0   Current mi(t)                                                         2.5




                                                              Anomaly score ai(t)
        0.5                                                                         2.0
        0.0
 PC3




                                                                                    1.5
       −0.5
                                                                                    1.0
       −1.0
       −1.5                                                                         0.5
       −2.0                                                                         0.0
               −2           −1    0       1       2      3                                0   5         10       15           20
                                   PC2                                                               Window index t

Figure 12: Schematic anomaly operator ai (t) with quantile coding of the score’s own distribution.


 Table 13: Statistical operators on a P-validated Latent Memory Table (instantiations of P6 ).
 Operator                                Map on T                                                          Link
 Path                                    t 7→ m
                                              b i (t); projections; uncertainty bands                      P3 , P5 , P6
 Anomaly                                 Mahalanobis distance to own history;                              P2 , P 5 , P 6
                                         quantile coding
 Neighbourhood                           k-NN under cosine / Mahalanobis similarity                        P2 , P 3 , P 6
 Partition                               Clustering of rows or path summaries                              P1 , P2 , P6
 Covariate                               Mixed, survival/joint, FDA/FPCA, lagged                           P6 (primary)
                                         regression


is a Mahalanobis (or ridge/robust) unusualness score in the latent space (Figure 12). Quantile
coding of {ai (s)} is a display of the score’s empirical distribution, not a clinical threshold; low
reliability Ri (t) should down-weight ai (t).
   The neighbourhood operator uses k-nearest neighbours of m
                                                           b i (t) under cosine or Mahalanobis
similarity to implement case-based retrieval in the validated metric (Remark 3.3). Attached
covariates and short-horizon successors support nonparametric inspection without a new supervised
model per query.
   The partition operator clusters rows or path summaries and thereby induces a discrete
structure on T . Standard unsupervised diagnostics apply; the encoder is not retrained. Partitions
may later enter regressions as discrete covariates, bridging exploratory and confirmatory reuse.
   The covariate operator lets rows of T enter mixed-effects and other regression models, survival
or joint models (Tsiatis and Davidian, 2004; Rizopoulos, 2012), FDA/FPCA or lagged regressions
as time-varying predictors, optionally alongside classical fixed summaries Z. Nested comparisons
of Z versus Z plus m
                   b are the empirical content of P6 already reported for SoccerMon; the same
operator class applies whenever T is exported.
   Table 13 records the five operators and their links into P. In this reading, Section 10 is not
an appendix of applications: it is the operational content of reusability.




                                                             19

11      Discussion
This paper is not primarily about Transformers or athlete monitoring. That opening already
states the thesis: the Latent Memory Table is the unit of analysis; the encoder, P, the simulations
and SoccerMon exist only to argue that it deserves that status. Once T is P-validated, ordinary
statistical operators act on it without retraining (Section 10).
     Empirical and simulation results support that claim rather than redefine it. Relative to P, the
simulation study discriminates genuine memory from negative controls and shows window-sensitive
Q under known horizons; Procrustes recovery of m0 remains partial for non-oracle estimators.
On SoccerMon, the constructed Latent Memory Table is recoverable for Team×Season (P1 ),
temporally coherent over multi-week lags (P3 ), aligned with load/wellness constructs after regime
conditioning (P4 ), and partially informative beyond classical summaries for some next-window
targets (P6 ). Personalization beyond regime (P2 ) is modest under the present auxiliary criterion,
though subject-identity classification and some PC variance shares retain unit-level signal. The
Procrustes ensemble supplies row-wise reliability for Σ
                                                      b i (t) (P5 under initialization). The delivered
product remains the table T (unit, time, m            b d , uncertainty), admissible later as input to
                                         b 1, . . . , m
mixed-effects models, functional data analysis, survival and joint models, clustering or FPCA.
This paper does not fit those endpoint models as primary analyses.
     A natural objection is that one might simply train an end-to-end predictor of a favoured
clinical or operational label. We reject that as the primary scientific strategy for three reasons.
First, endpoint definitions are often contested and setting-specific; optimizing a table for one
label locks the analysis to that label. Second, outcome-specific supervision forces the encoder to
discard information irrelevant to the chosen endpoint but potentially relevant to others. Third, a
fixed Latent Memory Table preserves multi-purpose utility without retraining for each endpoint
(Tsiatis and Davidian, 2004; Rizopoulos, 2012). In short, T is a unit of analysis for longitudinal
memory—not a task-specific feature map or a disposable embedding; Section 10 closes the frame
by reading P6 as operators on the Latent Memory Table.
     Limitations remain. Team×Season labels mix coaching, calendars and measurement systems;
within-regime partial correlations mitigate but do not eliminate this regime confounding. A
large fraction of SoccerMon channels are self-reports (RPE, wellness), so reporting bias and scale
coarseness limit physiological claims even when GAMM smooths are significant (Remark 5.1).
Robustness to LSTM / linear baselines remains future work (Appendix F reports sensitivity to
latent dimension), and regime classification is only a minimal auxiliary criterion—contrastive or
reconstruction objectives may improve personalization. The empirical scale is modest (two teams,
66 athletes with windows), so external validity is untested. Finally, masks may encode device
protocols versus subjective non-response; disentangling informative versus protocol missingness
remains open.
     Taken together, classical fixed scalar summaries compress recent exposure into engineered
univariate memories, whereas the present framework estimates, validates and exports the Latent
Memory Table. Simulations locate validity in recovery of known memory mechanisms under P;
SoccerMon illustrates the same pipeline in one monitoring domain. Neither the architecture nor
the sport is the thesis: the thesis is that the Latent Memory Table deserves to be treated as a
reusable statistical object.


                                                 20

12     Conclusion
The Latent Memory Table (Figure 1) is the contribution; the encoder, the simulations and
SoccerMon exist to argue that it deserves that status. We validate T under the property system
P with composite quality Q. Classical fixed scalar summaries are degenerate special cases of the
same operator class; statistical operators on T (Section 10) are licensed without retraining once
P-validity holds.


Acknowledgements
This paper was partially funded by the SPHERES project (PID2023-153222OB-I00), granted by
MCIU/AEI/10.13039/501100011033 and by “FEDER, UE”. This is a preprint. Code and repro-
ducibility materials are archived at https://github.com/idaejin/latent-memory-states.


Declaration of generative AI and AI-assisted technologies in the
manuscript preparation process
During the preparation of this work, the author used Cursor (an AI-assisted coding and writing
environment) for drafting and editing manuscript text, assisting with analysis and simulation
code, and refining presentation. The author reviewed and edited the output as needed and takes
full responsibility for the content of the published article.


Data availability
Analysis code, manuscript sources and reproducibility instructions are archived at https://
github.com/idaejin/latent-memory-states (Section 9). Anonymized Latent Memory Tables
(Parquet/Arrow exports with states, uncertainty and reliability summaries) can be regenerated
with that code or obtained from the authors upon reasonable request. Raw SoccerMon sensor
streams are not redistributed here; the public SoccerMon release is described by Midoglu et
al. (2024), Scientific Data, https://doi.org/10.1038/s41597-024-03386-x (Zenodo: https:
//doi.org/10.5281/zenodo.10033832).


References
Che, Z., Purushotham, S., Cho, K., Sontag, D. and Liu, Y. (2018). Recurrent neural networks for
  multivariate time series with missing values. Scientific Reports, 8, 6085.

Banister, E. W. (1991). Modeling elite athletic performance. In MacDougall, J. D., Wenger, H. A.
  and Green, H. J. (eds), Physiological Testing of the High-Performance Athlete, 2nd ed., pp.
  403–424. Human Kinetics.

Foster, C., Florhaug, J. A., Franklin, J., Gottschall, L., Hrovatin, L. A., Parker, S., Doleshal, P.
  and Dodge, C. (2001). A new approach to monitoring exercise training. Journal of Strength
  and Conditioning Research, 15, 109–115.

                                                 21

Gabbett, T. J. (2016). The training–injury prevention paradox: should athletes be training
  smarter and harder? British Journal of Sports Medicine, 50, 273–280.

Gower, J. C. (1975). Generalized Procrustes analysis. Psychometrika, 40, 33–51.

Hulin, B. T., Gabbett, T. J., Lawson, D. W., Caputi, P. and Sampson, J. A. (2016). The
  acute:chronic workload ratio predicts injury. . . British Journal of Sports Medicine, 50, 231–236.

Lolli, L., Batterham, A. M., Hawkins, R., Kelly, D. M., Strudwick, A. J., Cook, G., Atkinson,
  G. and MacManus, A. M. (2019). Mathematical coupling causes spurious correlation in the
  acute:chronic workload ratio. British Journal of Sports Medicine, 53, 1518–1521.

Loshchilov, I. and Hutter, F. (2019). Decoupled weight decay regularization. In 7th International
  Conference on Learning Representations, New Orleans, 6–9 May 2019.

Murray, N. B., Gabbett, T. J., Townshend, A. D. and Blanch, P. (2017). Calculating acute:chronic
  workload ratios using exponentially weighted moving averages provides a more sensitive indicator
  of injury likelihood than rolling averages. British Journal of Sports Medicine, 51, 749–754.

Eekhout, I., van Buuren, S., Visser, B., Bink, M. C. A. M. and Huisman, A. (2023). Longitudinal
  individual predictions from irregular repeated measurements data. Scientific Reports, 13, 952.
  https://doi.org/10.1038/s41598-022-26933-1.

Lunt, M., Selby, D. A. and Dixon, W. G. (2025). Describing variability of intensively collected
  longitudinal ordinal data with latent spline models. Scientific Reports, 15, 34151. https:
  //doi.org/10.1038/s41598-025-13993-2.

Öğretir, M., Koskinen, M., Sinisalo, J., Renkonen, R. and Lähdesmäki, H. (2025). SeqRisk:
  Transformer-augmented latent variable model for robust survival prediction with longitudinal
  data. arXiv:2409.12709.

Qiu, J., Hu, Y., Li, L. et al. (2025). Deep representation learning for clustering longitudinal
  survival data from electronic health records. Nature Communications, 16, 2534. https://doi.
  org/10.1038/s41467-025-56625-z.

Ramsay, J. O. and Silverman, B. W. (2005). Functional Data Analysis, 2nd ed. Springer.

Rizopoulos, D. (2012). Joint Models for Longitudinal and Time-to-Event Data. CRC Press.

Rossi, A., Pappalardo, L., Cintia, P., Iaia, F. M., Fernández, J. and Medina, D. (2018). Effective
  injury forecasting in soccer with GPS training data and machine learning. PLOS ONE, 13,
  e0201264.

Schönemann, P. H. (1966). A generalized solution of the orthogonal Procrustes problem. Psy-
  chometrika, 31, 1–10.

Shukla, S. N. and Marlin, B. M. (2021). Multi-time attention networks for irregularly sampled
  time series. In ICLR.



                                                22

Midoglu, C., Kjæreng Winther, A., Boeker, M., Pettersen, S. A., Johansen, D., Riegler, M.,
  Halvorsen, P. and Hicks, S. (2024). A large-scale multivariate soccer athlete health, perfor-
  mance, and position monitoring dataset. Scientific Data, 11, 553. https://doi.org/10.1038/
  s41597-024-03386-x.

Tipirneni, S. and Reddy, C. K. (2022). Self-supervised transformer for sparse and irregularly
  sampled multivariate clinical time-series. ACM TKDD, 16, 1–17.

Tishby, N., Pereira, F. C. and Bialek, W. (2000). The information bottleneck method.
  arXiv:physics/0004057.

Tsiatis, A. A. and Davidian, M. (2004). Joint modeling of longitudinal and time-to-event data:
  an overview. Statistica Sinica, 14, 809–834.

Wainwright, M. J. and Jordan, M. I. (2008). Graphical models, exponential families, and variational
  inference. Foundations and Trends in Machine Learning, 1, 1–305.

Windt, J. and Gabbett, T. J. (2019). Is it all for naught? What does mathematical coupling
  really mean for acute:chronic workload ratios? British Journal of Sports Medicine, 53, 988–990.

Wood, S. N. (2017). Generalized Additive Models: An Introduction with R, 2nd ed. CRC Press.

Zeghlache, R., Conze, P.-H., El Habib Daho, M., Li, Y., Le Boité, H., Tadayoni, R., Massin, P.,
  Cochener, B., Rezaei, A., Brahim, I., Quellec, G. and Lamard, M. (2024). LaTiM: Longitudinal
  representation learning in continuous-time models to predict disease progression. In Linguraru,
  M. G. et al. (eds), Medical Image Computing and Computer Assisted Intervention – MICCAI
  2024, Lecture Notes in Computer Science, vol. 15005, pp. 404–414. Springer. https://doi.
  org/10.1007/978-3-031-72086-4_38.



A     Encoder hyperparameters

               Table 14: Encoder hyperparameters used in the SoccerMon study.
         Hyperparameter                                             Value
         Window length W                                        28 days
         Stride                                                  7 days
         Input channels (values + masks)                        12 + 12
         Latent dimension d                                         32
         Layers / heads                                            2/4
         Feed-forward width                                         64
         Dropout                                                    0.1
         Optimizer                                    AdamW (10−3 , weight decay 10−4 )
         Epochs (selected by held-out accuracy)                     20




                                                 23

                                          SoccerMon: highly unbalanced observation regimes

                     TeamA                                                                 TeamB
               1.0                                                                                                                                         Wellness
                                                                                                                                                           GPS
               0.8                                                                                                                                         HR
    Coverage




                                                                                Coverage
               0.6
               0.4
               0.2
               0.0
                     2020-01
                     2020-02
                     2020-03
                     2020-04
                     2020-05
                     2020-06
                     2020-07
                     2020-08
                     2020-09
                     2020-10
                     2020-11
                     2020-12
                     2021-01
                     2021-02
                     2021-03
                     2021-04
                     2021-05
                     2021-06
                     2021-07
                     2021-08
                     2021-09
                     2021-10
                     2021-11
                           2



                                                                                           2020-01
                                                                                           2020-02
                                                                                           2020-03
                                                                                           2020-04
                                                                                           2020-05
                                                                                           2020-06
                                                                                           2020-07
                                                                                           2020-08
                                                                                           2020-09
                                                                                           2020-10
                                                                                           2020-11
                                                                                           2020-12
                                                                                           2021-01
                                                                                           2021-02
                                                                                           2021-03
                                                                                           2021-04
                                                                                           2021-05
                                                                                           2021-06
                                                                                           2021-07
                                                                                           2021-08
                                                                                           2021-09
                                                                                           2021-10
                                                                                           2021-11
                                                                                                 2
                        1-1




                                                                                              1-1
                     202




                                                                                           202
Figure 13: Monthly observation coverage for subjective wellness versus objective GPS and HR by
team. Unbalanced regimes and source-specific missingness motivate explicit masks in Hi,t .


B              Missingness coverage

C              GAMM specification and functional PCA
We fit GAMMs with the R package mgcv (Wood, 2017):

                                     PCk,it = s(xit ) + αg(i,t) + bi + εit ,                         bi ∼ N (0, σb2 ),

where g(i, t) indexes the Team×Season regime of window (i, t) (four fixed-effect levels), s is a
thin-plate smooth with basis dimension k = 8, and bi is a player random intercept. Model R2
values in Table 9 include regime and player terms; partial-effect curves isolate s(x). Discrete
functional PCA of PC3 trajectories for athletes with dense coverage (Figure 14) yields a leading
FPC explaining ≈ 61% of between-player curve variability.

                                              Functional PCA of PC3 (load-related) trajectories


                      Mean PC3 trajectory                     FPCA effect on mean (±2 sd)                                       Player trajectory scores
                                                      5.0                                                               7.5
                                                      2.5                                                               5.0
         1
                                                                                                                        2.5
                                                                                                          FPC2 score




                                                      0.0
         0                                                                                                              0.0
                                                     −2.5                                                              −2.5
      −1                                             −5.0                                    +2 sd FPC1
                                                                                             -2 sd FPC1                −5.0
                                                                                             +2 sd FPC2                         TeamA
                                                     −7.5                                    -2 sd FPC2                −7.5     TeamB
               0.0    0.2     0.4 0.6 0.8      1.0          0.0   0.2     0.4 0.6 0.8               1.0                   −20           −10            0
                            Normalized time                             Normalized time                                                   FPC1 score


Figure 14: Functional PCA of PC3 (load-related) trajectories: mean curve, ±2 sd FPC effects
and player scores.




                                                                           24

D          Additional uncertainty diagnostics
With the B = 50 Procrustes ensemble, disagreement correlates positively with mask coverage
(r ≈ 0.56) and mask-perturbation sensitivity (r ≈ 0.53) (Figure 15): sparse windows tend toward a
more reproducible default encoding, whereas richly observed windows expose greater seed-to-seed
variability. This is reliability of the estimator, not physiological trustworthiness of sparse rows.
Trajectory bands (Figure 16) and a player–time heatmap of tr(Σ)      b (Figure 17) make row-wise
reliability visible for use of the Latent Memory Table.

                                                 State uncertainty versus observation coverage


                          r   =0.56                                                   r   =0.52                                                            r   =0.23
           15                                                    15                                                                 15

           10                                                    10                                                                 10
  tr(Σ̂)




                                                        tr(Σ̂)




                                                                                                                           tr(Σ̂)
            5                                                     5                                                                  5

            0                                                     0                                                                  0
                0.2     0.4     0.6     0.8                           0.0    0.2     0.4     0.6                   0.8                   0.0       0.2       0.4     0.6        0.8
                  Overall mask coverage                                         GPS coverage                                                             HR coverage


                      Figure 15: Row-wise state uncertainty versus observation coverage.


                Individual trajectories in the latent-state table (PC2–PC4) with uncertainty bands

                                      TeamA 2020                                                                                    TeamA 2021
           8                                                                PC2            8
           6                                                                PC3            6
                                                                            PC4
           4                                                                               4
           2                                                                               2
           0                                                                               0
       −2                                                                                 −2
       −4                                                                                 −4

                      3         5            7           9              1         1                  1         3               5               7          9            1         1
                   0-0       0-0          0-0         0-0            0-1       1-0                1-0       1-0             1-0             1-0        1-0          1-1       2-0
                202       202          202         202            202       202                202       202             202             202        202          202       202
                                      TeamB 2020                                                                                    TeamB 2021
           8                                                                               8
           6                                                                               6
           4                                                                               4
           2                                                                               2
           0                                                                               0
       −2                                                                                 −2
       −4                                                                                 −4

                      3         5            7           9              1         1                  1         3               5               7          9            1         1
                   0-0       0-0          0-0         0-0            0-1       1-0                1-0       1-0             1-0             1-0        1-0          1-1       2-0
                202       202          202         202            202       202                202       202             202             202        202          202       202



 Figure 16: Aligned PC trajectories with ensemble bands (m̄ ± 1.96 SD across B = 50 seeds).




                                                                                  25

                                Row-wise state uncertainty (tr Σ̂) over time
  62a99fb1692f
 611a091f2e93
                                                                                              14
  3af76f621f65
 4e663f14c3c3                                                                                 12
   da2abfa8ff3c
 5a6303f785c5
                                                                                              10
e795e4006952
  3383cae87fdf
                                                                                              8




                                                                                                  tr(Σ̂i(t))
e0490649079b
12700569908f
 f31e78de5857
                                                                                              6
08224c7e2e59
  0f3e8f35de07
1ebc7a828b95                                                                                  4
 5ecd497f3668
6a0dad3459c3                                                                                  2
118e820865d6
2200a107a013
                  -02




                  -12




                  -21




                  -30




                  -08




                  -17




                  -28




                  -06




                  -15




                  -24




                  -02
               -02




               -04




               -06




               -08




               -11




               -01




               -03




               -06




               -08




               -10




               -01
             20




             20




             20




             20




             20




             21




             21




             21




             21




             21




             22
          /20




          /20




          /20




          /20




          /20




          /20




          /20




          /20




          /20




          /20




          /20
       -27




       -06




       -15




       -24




       -02




       -11




       -22




       -31




       -09




       -18




       -27
    -01




    -04




    -06




    -08




    -11




    -01




    -03




    -05




    -08




    -10




    -12
  20




  20




  20




  20




  20




  21




  21




  21




  21




  21




  21
20




20




20




20




20




20




20




20




20




20




20
Figure 17: Heatmap of tr(Σ
                         b i (t)) over weeks for athletes with dense coverage (B = 50 ensemble).


E         Software details
Code and reproducibility notes are at https://github.com/idaejin/latent-memory-states.
The intended pipeline is raw histories → windows → operator estimation → T → validation →
analysis. Python handles estimation and export of the Latent Memory Table; R handles mixed
models, mgcv, FPCA, uncertainty summaries and graphics. Conceptual quality() returns the
six P scores and Q(T ); plot() produces diagnostics of T . Manuscript figures that diagnose T
are regenerated from the exported table and ensemble replicates. Primary scripts live under
memory_reps/; see docs/REPRODUCIBILITY.md in the repository.


F         Reproducibility and sensitivity
Channel standardization uses training athletes only (Remark 4.1). Figure 18 shows training
loss and held-out regime accuracy/macro-F1 over 20 epochs for the main estimator (d = 32).
Figure 19 and Table 15 report sensitivity to latent dimension under the same split and train-only
scaling: d = 16 and d = 32 perform similarly, while d = 64 is slightly worse on this panel.

Table 15: Sensitivity to latent dimension (player-grouped holdout; train-only standardization).
                                       d     Held-out accuracy
                                      16              0.630
                                      32              0.632
                                      64              0.608




                                                    26

                            Training curves (regime-supervised estimator)
             1.2
                                                                                                                    0.60
             1.1
                                                                                                                    0.55




                                                                                                                       Held-out metric
             1.0
                                                                                                     Train loss
Train loss




             0.9                                                                                     Test accuracy 0.50
                                                                                                     Test macro-F1
             0.8                                                                                                   0.45
             0.7                                                                                                    0.40
             0.6
                                                                                                                    0.35
                                                      2.5        5.0   7.5    10.0 12.5       15.0   17.5    20.0
                                                                               Epoch

             Figure 18: Training curves for the regime-supervised estimator (d = 32).




                                                           Sensitivity to latent dimension
                   Held-out Team×Season accuracy




                                                   0.630

                                                   0.625

                                                   0.620

                                                   0.615

                                                   0.610
                                                            16               32                                64
                                                                              Latent dimension d

              Figure 19: Held-out Team×Season accuracy versus latent dimension d.




                                                                                 27
