<!-- source: library/preprints/arXiv/2026/2026 - Reading the Court A Nonparametric Framework for Testing and Localizing Differences in Shot Patterns - Yen et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.29394 -->
<!-- authors: Yi-Syuan Yen, Guanyu Hu, Thomas C. M. Lee -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Reading the Court: A Nonparametric Framework for Testing and Localizing Differences in Shot Patterns

                                             Reading the Court: A Nonparametric Framework for
                                             Testing and Localizing Differences in Shot Patterns
                                                                         Yi-Syuan Yen1 Guanyu Hu2 Thomas C. M. Lee1
                                           1 Department of Statistics and Data Science, University of California, Davis, e-mail: yyen@ucdavis.edu; tcmlee@ucdavis.edu

                                                         2 Department of Statistics and Probability, Michigan State University, e-mail: huguanyu@msu.edu


                                                       Abstract: In modern basketball analytics, aggregate box-score metrics and predefined court zones
                                                       routinely obscure where and how players’ shooting patterns differ, limiting actionable insights for
arXiv:2612.29394v1 [stat.ME] 17 Dec 2026




                                                       scouting, lineup construction, and player development. Addressing this requires a statistical framework
                                                       that both tests whether two spatial point processes share the same underlying distribution and pin-
                                                       points where they diverge. We propose NESTS (Nonparametric Evidence-combining Spatial Test with
                                                       Sharpened intensities), a unified testing and localization framework for comparing two spatial point
                                                       processes. NESTS first estimates each intensity surface using our proposed Nearest-neighbor Sharp-
                                                       ened Kernel Intensity Estimator (NSKIE), a bias-reduced nonparametric estimator. It then applies a
                                                       permutation-based combination test that integrates complementary discrepancy measures, including
                                                       the grey-scale Delta metric and a depth-based Kolmogorov-Smirnov statistic in polar coordinates, to
                                                       capture distinct spatial variations. This framework offers two primary advantages: synthesizing com-
                                                       plementary metrics yields higher statistical power than competing methods while maintaining Type
                                                       I error control, and the discrepancy measures naturally produce interpretable visual maps localizing
                                                       differences at a data-driven resolution. Simulation studies across diverse intensity surfaces confirm
                                                       valid Type I error control and consistent power gains. Finally, an application to NBA shot-chart data
                                                       demonstrates NESTS’s ability to detect subtle shooting differences and identify the court regions
                                                       where they are most pronounced.

                                                       Keywords and phrases: data sharpening, hypothesis testing, NESTS, NSKIE, sports analytics.



                                           1. Introduction

                                           Quantitative analysis now plays a central role in professional sports, where increasingly detailed data have
                                           transformed the study of player performance, team strategy, and decision making (Kubatko et al., 2007;
                                           Albert et al., 2017). Recent developments in high-resolution tracking and event data (Santos-Fernandez
                                           et al., 2022; Bassek et al., 2025; Yeung, Sit and Fujii, 2025; Grieshop et al., 2025; Iwashita et al., 2026;
                                           Yamada and Fujii, 2025; Nguyen and Yurko, 2026; Yamada and Fujii, 2026) have substantially expanded
                                           the range of questions that can be studied. Across many sports, optical tracking systems, sensor-based
                                           technologies, and manually or automatically coded event streams now record the locations, movements, and
                                           actions of athletes, teams, and game objects at fine spatial and temporal scales. These data capture not only
                                           what events occur, such as shots, passes, tackles, rebounds, or turnovers, but also the context in which they
                                           occur, including player positioning, movement speed, spacing, defensive pressure, and tactical structure. As
                                           a result, modern sports data increasingly combine spatial, temporal, and contextual information, making
                                           it possible to study how opportunities are created, how opponents respond, and how individual actions
                                           contribute to collective performance. Basketball provides a leading example of this broader development.
                                           In the NBA, shot chart data record the location and outcome of each field goal attempt, offering detailed
                                           information on offensive behavior. These data have been widely used to study shot selection, spatial variation
                                           in shooting efficiency, and the ways in which teams may adjust training plans or defensive schemes. More
                                           recent player-tracking and event data further enrich this information by describing the movements of offensive
                                           and defensive players before, during, and after a shot attempt. Such data make it possible to examine not
                                           only where shots are taken, but also how they are created, how defenders influence shot quality, and how
                                           spacing, off-ball movement, screens, and passing sequences shape offensive opportunities. They also motivate
                                           more refined statistical questions. For example, one may ask whether a player’s made and missed shots arise
                                           from the same spatial mechanism, or whether shot attempts are concentrated in regions where shooting
                                           efficiency is relatively high. Addressing questions of this type requires statistical methods that can compare
                                           spatial patterns associated with different shot outcomes. A substantial body of literature has examined
                                           basketball shot chart data from both modeling and exploratory perspectives (see, e.g., Reich et al., 2006;
                                                                                                         1
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              2


Miller et al., 2014; Shortridge, Goldsberry and Adams, 2014; Gómez Ruano, Alarcón López and Ortega Toro,
2015; Erčulj and Štrumbelj, 2015; Jiao, Hu and Yan, 2021a; Hu, Yang and Xue, 2021; Hu et al., 2023). Much
of this work has focused on estimating shot intensity surfaces, modeling shooting efficiency, or identifying
latent player groupings based on spatial shooting profiles. More recent developments have broadened the
methodological scope of this literature. For example, flexible tree-based methods have been used to study
field goal attempt selection through Bayesian additive regression trees, with related advances improving
the scalability of such smoothing procedures (Yee, Ghosh and Deshpande, 2024; Cao, Yang and Hu, 2025).
In addition, log-Gaussian Cox process models with spatially varying coefficients have been developed to
characterize how covariate effects on shot attempts vary across the court (Cao et al., 2025). Taken together,
these studies have substantially advanced the modeling of basketball shot behavior. However, they remain
focused primarily on estimation, representation, and prediction of spatial shooting patterns rather than on
formal comparison of the spatial point processes underlying different shot outcomes.
    Spatial point process methodology provides a natural framework for representing shot attempts as random
events on the court (Diggle, 2013). More broadly, the spatial statistics literature offers a wide range of
methods for studying first-order structure through intensity functions and second-order structure through
pair correlation and related summaries (see, e.g., Illian et al., 2008; Diggle, 2013; Guan, 2006; Guan and Shen,
2010; Baddeley, 2017; Geng, Shi and Hu, 2021; Jiao, Hu and Yan, 2021b). In basketball applications, shot
intensity surfaces have been used to characterize player shooting preferences (Miller et al., 2014; Yin et al.,
2022), to identify latent player groupings (Hu, Yang and Xue, 2021; Yin, Hu and Shen, 2023), and to jointly
study shot frequency and shot success through marked point process models (Jiao, Hu and Yan, 2021a).
Despite these advances, formal testing procedures for comparing two spatial point processes remain much
less developed. As a result, while existing methods can describe and model shot patterns effectively, they
provide more limited tools for determining whether two observed shooting processes differ in a statistically
meaningful way.
    The limited development of testing methodology for spatial point processes reflects genuine technical
difficulty rather than lack of interest. Hypothesis testing is inherently more challenging than estimation
because a point process is an infinite-dimensional object, and differences between two processes may arise in
multiple forms, including global differences in intensity, local departures within specific court regions, and
differences in interaction structure. A useful test must therefore reduce complex spatial information to a
statistic that is both sensitive to scientifically meaningful alternatives and computationally feasible. These
difficulties are especially pronounced for shot chart data, where sample sizes vary across players, spatial
patterns are highly heterogeneous, and the most important differences are often local rather than global.
Two players, or two shot outcomes for the same player, may exhibit similar overall intensity patterns while
differing substantially in strategically important regions such as the corner three or the mid-range elbow.
Although descriptive methods may reveal such features visually, they do not provide formal inference on
whether the observed discrepancies are statistically meaningful.
    Recent work has begun to address this gap. A depth-based two-sample test for planar point patterns based
on a two-dimensional Kolmogorov–Smirnov statistic was proposed (Qi, Hu and Wu, 2024). That approach
applies statistical depth to polar-coordinate representations of shot locations in order to better capture
center-outward structure. These developments show that formal inference for shot pattern data is possible,
but they also highlight the current limits of the available methodology. In particular, there remains a need
for testing procedures that are computationally efficient, sensitive to localized differences, and interpretable
in basketball applications.
    This article makes two interconnected contributions to statistical methodology and the application of spa-
tial point processes to basketball analytics. From a methodological perspective, we develop a nonparametric
framework for comparing spatial point processes that integrates computationally efficient intensity esti-
mation, complementary discrepancy measures, and permutation-based hypothesis testing. From an applied
perspective, we provide an interpretable approach for identifying spatial differences in basketball shoot-
ing patterns, with implications for evaluating player performance, understanding shot selection, and in-
forming tactical decisions. Motivated by comparisons of made and missed field goal attempts, we propose
NESTS (Nonparametric Evidence-combining Spatial Test with Sharpened intensities), a framework built on
a computationally efficient, bias-reduced intensity estimator. Classical variable-bandwidth kernel estimators
adapt smoothing locally through observation-specific bandwidths (Abramson, 1982), while diffusion-based
smoothers preserve the study domain and avoid conventional edge correction (Baddeley et al., 2022). Log-
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              3


Gaussian Cox process models fitted using integrated nested Laplace approximation have also been applied
to NBA shot data (Hu, Yang and Xue, 2021). Building on this literature, we extend the data-sharpening
kernel density estimator of Choi and Hall (1999) by incorporating nearest-neighbor sharpening and a data-
driven bandwidth selection procedure. This estimation strategy provides a flexible foundation for capturing
heterogeneous and localized spatial patterns while maintaining computational efficiency.
   Our primary methodological contribution is a nonparametric permutation-based combination test that
integrates complementary measures of spatial discrepancy to improve sensitivity to different alternatives
while controlling Type I error. Specifically, NESTS combines the grey-scale Delta metric (Wilson, Baddeley
and Owens, 1997), originally developed for image comparison, with a depth-based Kolmogorov–Smirnov
statistic constructed in polar coordinates. The Delta metric characterizes structural differences between
estimated intensity surfaces, whereas the depth-based statistic captures complementary differences in the
spatial distributions of observed point patterns. By combining these measures within a permutation testing
framework, NESTS provides a unified approach for detecting spatial differences that may be difficult to
identify using a single discrepancy measure. Beyond global hypothesis testing, the estimated intensity surfaces
and associated discrepancy measures also facilitate visualization and localization of spatial differences. Thus,
the proposed framework contributes both a formal inferential procedure and an interpretable representation
of the spatial features underlying the detected discrepancies.
   Our main application contribution is to extend basketball shot chart analysis beyond descriptive visualiza-
tion toward formal statistical comparison and spatially informed interpretation of player shooting behavior.
Existing approaches provide valuable summaries of shooting frequency and efficiency, but coaches and an-
alysts are often interested not only in whether shooting patterns differ, but also in where those differences
occur and how they may inform basketball decisions. By comparing the spatial distributions of made and
missed field goal attempts, NESTS helps identify court regions that contribute most strongly to differences
in shooting outcomes. For example, discrepancies concentrated near the basket may suggest differences asso-
ciated with finishing performance or defensive pressure in the paint, whereas differences along the perimeter
may provide insights into shooting tendencies, shot selection, or offensive spacing. More broadly, comparing
shooting frequency and efficiency across court regions may help reveal areas that are frequently targeted de-
spite relatively low shooting success, as well as regions in which players exhibit comparative strengths. These
spatially resolved findings can support player evaluation, individualized training, tactical planning, and per-
sonnel decisions, providing practical insights that are not available from aggregate shooting percentages or
global hypothesis tests alone.
   In summary, this work advances spatial point process analysis by connecting nonparametric estimation,
permutation-based inference, and interpretable spatial comparison within a unified framework. Methodolog-
ically, NESTS addresses the challenges of detecting complex and localized differences between spatial point
processes through a combination of bias-reduced intensity estimation and complementary test statistics. From
an application perspective, it provides a systematic approach for examining differences in basketball shooting
patterns and translating spatial statistical evidence into interpretable insights for sports analytics. Although
motivated by basketball, the proposed framework is applicable to other settings in which researchers seek
to determine whether two spatial point processes differ and to identify the spatial regions in which those
differences are most pronounced.
   Sections 2 and 3 describe the motivating NBA dataset and the proposed methodology, respectively. Sec-
tions 4 and 5 report simulation results and empirical analyses, respectively, and Section 6 concludes with
a discussion and possible extensions. The Appendix establishes the theoretical properties and computa-
tional efficiency of NSKIE (Appendices A–H) and reports additional simulation results (Appendices I–K).
The code that reproduces all simulations and analyses, with a description of the NBA data, is available at
https://github.com/USERNAME/NESTS.


2. Motivating Data and Questions

NESTS is motivated by NBA shot-chart data from NBA Savant (https://wcehoops.com/nba-savant):
shot records of 191 players in the 2017–2018 regular season. For the season comparison in Section 5.3,
the shot records of the 2016–2017 and 2017–2018 regular seasons were obtained from NBA Stats (https:
//www.nba.com/stats). Each field goal attempt is recorded by its location on the offensive half-court,
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                               4


0 ≤ x ≤ 47 feet and −25 ≤ y ≤ 25 feet, and a binary outcome indicating whether the shot was made or
missed. The top row of Figure 1 shows the field goal attempts of three players.
    Where a player shoots from shapes decisions throughout a basketball organization. A front office weighing
a trade needs to know whether a scorer’s spatial profile fills a genuine roster need; a coach, which court regions
a player converts efficiently and which are wasted possessions; an opposing scout, which areas to concede
and which to contest; and a player development staff, whether a player’s misses cluster in identifiable spots
that practice time could target. In each case, the object of interest is not a single efficiency number but a
spatial comparison between where a player makes and where he misses shots.
    Practitioners currently answer these questions in one of two ways, each with a serious drawback. Overall
field goal percentages discard location, and zone-level percentages impose conventional rather than data-
driven boundaries (the restricted area, the paint, mid-range, corner three, above-the-break three): differences
within a zone or across a boundary are averaged away, and testing each zone separately introduces a mul-
tiplicity problem that is rarely handled. Eyeballing raw shot charts offers no measure of uncertainty: made
and missed attempts overlap heavily, shot volumes vary enormously from player to player, and an apparent
cluster of misses may be nothing more than chance. Analysts therefore cannot tell a genuine spatial difference
from noise, nor compare a high-volume star with a role player on a common footing.
    The questions described above all reduce to a fundamental problem in modern sports analytics: comparing
the spatial point processes underlying shot attempts. While aggregate box-score metrics and coarse shooting
splits remain ubiquitous in basketball evaluation, they routinely obscure the spatial structure that drives
tactical decision-making, roster construction, and player development. We formulate four core questions
here—each corresponding to a high-stakes analytical task—and use them to organize both the methodological
development and the empirical analysis of this paper.
Q1 (Location-dependent success). Do a player’s made and missed shots arise from the same spatial
    mechanism, or is scoring efficiency genuinely location-dependent? If makes and misses are spatially
    separated in a statistically detectable way, then overall field goal percentage masks the specific regions
    where a player excels or struggles. Identifying those high- and low-efficiency pockets is foundational
    to sports analytics: it directly informs shot-selection optimization, defensive coverage schemes, and
    targeted skill-development programs.
Q2 (Player comparison). Do players who share a listed position generate made shots from similar re-
    gions of the court, and can players with different positional labels or public reputations exhibit nearly
    identical spatial profiles? Traditional box-score summaries and nominal positions frequently fail to cap-
    ture functional similarity. Resolving this question is critical for modern front-office and coaching work-
    flows—including lineup construction, spacing optimization, play design, and opponent scouting—where
    a player’s true spatial role matters far more than their listed position.
Q3 (Player development). When a player’s shooting performance improves from one season to the next,
    does that gain reflect higher conversion efficiency from the same spots on the floor, or a structural shift
    in where attempts are taken? Distinguishing between mechanical improvement and shot-diet evolution
    is a central challenge in player evaluation and longitudinal tracking. Because these two mechanisms
    imply very different coaching interventions and contract-valuation projections, aggregate season-to-
    season percentages are insufficient on their own.
Q4 (Localizing differences). Beyond a global yes-or-no testing decision, precisely where on the court do
    two shot processes diverge? In applied sports analytics, an abstract global verdict rarely translates into
    actionable strategy. Coaches, analysts, and scouts require a court-level map pinpointing the regions
    where discrepancies are most pronounced, resolved at a spatial scale governed by the data rather than
    by arbitrary, conventional zone boundaries.
   Figure 1 illustrates these ideas for three players from different positions. The raw shot charts (top row)
reveal broad differences in shooting behavior but are hard to interpret formally, because made and missed
attempts often overlap and important discrepancies may be subtle. The NSKIE local intensity differences
(second and third rows) show that made and missed shot patterns can differ in highly localized areas, such as
near the rim, along the three-point line or in specific mid-range regions, information that managers, coaches
and players can use for personnel evaluation, game planning and individual development.
   Together, Q1–Q4 define what a statistical method must offer to deliver actionable insights in sports
analytics: (i) formal inference, a hypothesis test with controlled Type I error of whether two intensity
                                   Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                     5




Fig 1. Spatial Point Patterns for Three Players in each column. The grid displays field goal attempts (top row), made shot
intensity (middle row), and miss shot intensity (bottom row). Intensities are estimated by NSKIE.



surfaces genuinely differ, so that strategic decisions are not driven by small-sample noise; (ii) localization
of differences at a data-driven spatial resolution, without predefined court zones; (iii) robustness to sample
size, so that comparisons remain valid and fair across players with widely varying shot volumes; and (iv)
interpretability, through intuitive visual summaries that translate directly into basketball terms for coaches,
analysts and players.
   NESTS is designed to meet these requirements: it estimates the intensity surface of each shot process and
formally tests whether the two surfaces differ, addressing (i) and (iii), and uses the grey-scale ∆ metric to
locate and visualize the largest discrepancies, addressing (ii) and (iv). Section 5 revisits Q1–Q4 in turn.


3. Methodology

Figure 2a outlines NESTS, which tests the null hypothesis that two observed spatial point patterns arise
from identical underlying spatial point processes. Its three components are the Nearest-Neighbor Sharpened
Kernel Intensity Estimator (NSKIE), the grey-scale Delta metric ∆g , and a nonparametric combination
permutation test that combines two grey-scale Delta statistics with the depth-based Kolmogorov–Smirnov
statistic. Figure 2b shows how to use NSKIE and ∆g to visualize local differences between the processes. The
following subsections describe each component and establish the framework’s mathematical foundations.

3.1. Spatial Point Pattern

Field goal attempts on an NBA half-court form a spatial point pattern s = {s1 , . . . , sn }, where si = (xi , yi )′
and W ⊂ R2 is the bounded observation window. An inhomogeneous Poisson process (IPP) models the
random shot count and locations through an intensity function λ that can vary across the court.
   To focus on relative shot selection, we condition on the observed shot count n, since shot volume can be
influenced by playing time and team role. Conditional on n, the shot locations are independent draws from
the density
                                                    λ(u)
                                        f (u) = ∫︁          ,  u ∈ W.
                                                  W
                                                    λ(v) dv
Section 3.2 develops robust methods for estimating and comparing intensity surfaces.
                                                         Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                                                              6


 A Observed point patterns                                  B Pool and relabel the points                              Made Point Pattern

    Made shots (PP1 )           Missed shots (PP2 )                Pool all points and randomly shuffle labels                                                         0.034
                                                                                                                                       NSKIE                     0.0023
                                                               Pooled points                  Permuted labels                                                    5
                                                                 PP1 ∪PP2                      PPb1 (n1 points)                                                  4
                          vs




                                                                                                                                                             Delta
                                                                                               PPb2 (n2 points)                                                  3
                                                                                                                       Missed Point Pattern
                                                                                                                                                                 2
                                                                     Repeat for b = 1, . . . , B, preserving
        Observed labeling corresponds to b = 0                                                                                                                   1
                                                                         the original sample sizes                                     NSKIE
                                                                                                                                                                 0
                                                                                                                                                                   0.00 0.04   0.08
 C Recompute for every relabeling                                         D Tippett’s minimum-p test                                                                     Density
For each b, repeat the following for PPb1 and PPb2 :                     Compute a permutation p-value for each
                                                                         statistic:                                                       LeBron James at            LeBron James at
                         NSKIE                        Statistics                                                       Intensity
                                                                                                                                           density 0.0023             density 0.034
                                                                                                                           1.13e-01
         Sharpen          KDE                                                                                                               Made    Missed                 Made
 PPb1                                                                       plinear,b       plog,b        pDKSP,b          8.36e-02
                                                      ∆ linear                                                             5.45e-02
                                                                                                                           1.15e-02
                                                                            mb = min{plinear,b , plog,b , pDKSP,b }
 PPb2                                                  ∆ log                                                               9.22e-03
                                                                         Permutation-calibrated global p-value:            6.92e-03
                                                                                                                           4.61e-03
                   Original + Sharpened                                    p = #{b = 0, . . . , B : mb ≤ m0 }/(B +1)       2.31e-03
                                                       TDKSP                                                               4.87e-141

                                            (a) NESTS workflow                                                                         (b) Visualize the differences

Fig 2. Workflow. (a) NESTS testing framework. (b) Visualization of differences in intensity maps. PP: point pattern. The
example uses LeBron James’ made and missed shot charts.



3.2. Nearest-neighbor Sharpened Kernel Intensity Estimator (NSKIE)

Detecting localized spatial differences and testing reliably between point processes require an intensity es-
timator with low bias and low computational cost. The kernel intensity estimator (KIE) suits the spatially
complex NBA data because it needs no parametric assumptions and applies to many types of point processes.
However, KIE underestimates peak intensities, a serious limitation for NBA data, which have sharp gradients
along the three-point line and near the restricted area. We therefore introduce NSKIE, a modification of KIE
that reduces bias while keeping its flexibility and efficiency.
                                                        ∫︁      Unless otherwise specified, this section estimates
the normalized intensity function f , which satisfies W f (u) du = 1.
   The classic KIE has the form
                                          n
                                       1 ∑︂
                               fˆ(x) =       KH (x, Xi ),                      where KH (x, Xi ) = |H|−1/2 K{H −1/2 (x − Xi )}.
                                       n i=1

With the bandwidth matrix H = diag(h2 , h2 ), Wand and Jones (1995) show that Bias(fˆ) = O(h2 ) and
Var(fˆ) = O{(nh2 )−1 }. One source of this bias is that the KIE underestimates local maxima and overestimates
local minima of f .
   Our proposed NSKIE generalizes the sharpened KIE of Choi and Hall (1999): instead of using all data
points in the sharpening step, it uses only the k nearest points.
Definition 1 √(Nearest-neighbor Sharpened Kernel Intensity Estimator). Let H = h2 I2 and Hs = h2s I2 ,
where hs = h/ 2 and I2 is the 2 × 2 identity matrix.
  The nearest-neighbor sharpened kernel intensity estimator (NSKIE) is
                                                                                 n
                                                                              1 ∑︂
                                                                       fˆns =       KH {x, ψ̂nn (Xi )},
                                                                              n i=1

where                                                                               ∑︁k
                                                                                        j=1 (X(j) − x)KHs (x, X(j) )
                                                          ψ̂nn (x) = x +                  ∑︁k                        .
                                                                                             j=1 KHs (x, X(j) )

Here, X(j) denotes the jth nearest observation to x in Euclidean distance. For k = n, NSKIE reduces to the
full-data sharpened kernel estimator of Choi and Hall (1999).
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              7


Theorem 1 (Bias, variance, and MISE). Under the regularity conditions (A1)–(A5) of Appendix A, for
every fixed closed rectangle D in the interior of the whole region, the following statements give, respectively,
the fourth-order bias expansion, the uniform pointwise variance bound, and the MISE upper bound:

                        sup | E fˆns (x) − f (x) − h4 Bf (x)| = o(h4 ),                                     (3)
                        x∈D

                                          sup Var{fˆns (x)} = O (nh2 )−1 ,
                                                               (︁       )︁
                                                                                                            (4)
                                          x∈D
                                                                  (︃                 )︃
                                                                           1    1
                                              MISED (fˆns ) ≤ CD h8 +        +          .                   (5)
                                                                        nh2    n2 h6
Here fi = ∂i f , and CD denotes a finite positive constant that may depend on f . The fourth-order bias
coefficient in (3) is
                                                 {︃                }︃      2      {︃              }︃
                            1          1              ∆f (x)          1 ∑︂           fi (x)fj (x)
                  Bf (x) = − ∆2 f (x) + ∇ ·                  ∇f (x) +         ∂ij                    .      (6)
                            4          8               f (x)          8 i,j=1            f (x)

Corollary 1.1 (Asymptotic improvement over an optimized conventional KDE). In addition to (A1)–(A5),
assume                                 ∫︂
                                          {∆f (x)}2 dx > 0.                                      (7)
                                                D

For fˆ︁aK (x) = n−1 i Ka (x − Xi ) and a deterministic bandwidth a → 0, na2 → ∞,
                   ∑︁

                                       a4
                                          ∫︂                  ∫︂          (︃          )︃
                                                           1                       1
                      MISED (fˆ︁aK ) =       (∆f )2 dx +         f dx + o    a4
                                                                                +        .                  (8)
                                       4 D               4πna2 D                  na2

Minimizing these two positive leading terms yields a∗ ≍ n−1/6 and MISED (fˆ︁aK∗ ) ≍ n−2/3 . For h ≍ n−1/10
satisfying (A5),
                                     MISED (fˆns )
                                                   = O(n−2/15 ) −→ 0.                                  (9)
                                     MISED (fˆ︁K )  a∗

  Figure 3 (left) illustrates the bias-reduction mechanism of data sharpening in one dimension, which extends
naturally to two dimensions. The theoretical proofs and computational complexity analysis are provided in
Appendices A–H.
  To mitigate edge effects, we can apply an edge correction to NSKIE using an approach similar to that of
Gelfand et al. (2010):
                                        n
                                     1 ∑︂ KH {x, ψ̂nn (Xi )}
                                                                       ∫︂
                        fˆns
                          edge
                               (x) =                         ,  e(x) =     KH (x, v) dv.
                                     n i=1       e(x)                    W

   Finally, we modify the least-squares cross-validation method (LSCV) of Wand and Jones (1995) to select
a data-driven bandwidth matrix H.

3.3. Grey-scale Delta Metric

The grey-scale Delta metric of Wilson, Baddeley and Owens (1997), denoted ∆g , provides a robust framework
for quantifying structural differences between grey-scale images. Within the NESTS framework, ∆g is used
to measure discrepancies between two estimated intensity maps. This application is particularly suitable
because both grey-scale images and intensity maps represent pixel data over a positive, continuous value
range, allowing the metric to capture spatial and intensity variations that standard pixel-wise comparisons
may overlook.
   Let V ⊂ R2 denote the pixel raster containing NV pixels, and let f : V → Z, where Z ⊂ R+ contains NZ
intensity levels, denote the image function assigning each pixel v ∈ V an intensity f (v). The subgraph of f
is defined as
                                    Γf = {(v, z) : v ∈ V, z ∈ Z, z ≤ f (v)}.
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                               8


  The distance from a point (v, z) ∈ V × Z to the subgraph Γf is
                                          (︃                                               )︃
                      d∗ (v, z), Γf = min inf                                   ′
                        (︁         )︁           {︁    [︁                           ]︁}︁
                                             ′
                                                  max   d(v, Vz ′ (f )), |z − z   |     , c   ,
                                                   z ∈Z

where d is the distance transform and Vz′ (f ) = {v : f (v) ≥ z ′ } is the binary image obtained by thresholding
f at level z ′ . Figure 3 (right) illustrates this distance.
Definition 2 (Grey-scale Delta). Let A and G be two grey-scale images with image functions fA (·) and
fG (·), respectively. For 1 ≤ p < ∞,
                                   {︄                                                  }︄1/p
                                        1   ∑︂ ∑︂
                                                    ∗                 ∗              p
                       ∆g (A, G) =                |d ((v, z), ΓA ) − d ((v, z), ΓG )|        .
                                      NV NZ
                                               v∈V z∈Z

   The parameters c and p jointly control the tradeoff between misclassification error and localization error :
the former concerns incorrectly classified pixels, while the latter measures the spatial displacement of discrep-
ancies. The bounding constant c limits the influence of large distances, whereas the exponent p determines
how discrepancies are aggregated. Smaller values of p place relatively greater emphasis on misclassification
error, while larger values assign more weight to localization error.
   For each intensity level z ∈ Z, define the level-z contribution
                                        {︂ 1 ∑︂ ⃓                                      ⃓ }︂1/p
                        ∆g (z; A, G) =             ⃓d∗ ((v, z), ΓA ) − d∗ ((v, z), ΓG )⃓p      ,
                                          NV
                                                v∈V

so that ∆g (A, G) = {NZ−1 z∈Z ∆g (z; A, G)p }1/p . The level z ∗ with the largest contributions identifies where
                          ∑︁

the two surfaces differ most, and we display the sets {u : fˆ1 (u) ≥ z ∗ } and {u : fˆ2 (u) ≥ z ∗ } on the court to
visualize local differences.
   In practice, we choose Z = {jM/NZ }N    j=1 , where M is the larger maximum intensity of the two maps and
                                             Z


NZ is sufficiently large. With this choice, the intensity levels are equally spaced between 0 and M , and each
level contributes equally to the metric. We henceforth refer to this version as the linear-scale Delta, denoted
∆Linear
  g     . Although ∆Linear
                      g      captures overall discrepancies between two intensity maps, its uniform spacing may
overlook differences in low-intensity regions. In particular, differences occurring below the lowest threshold
M/NZ are not captured, while discrepancies affecting only a few low-intensity levels receive relatively little
weight.
   To address this limitation, we introduce a log-scale Delta, denoted ∆Log  g , to complement ∆g
                                                                                                   Linear
                                                                                                          within
NESTS. The log-scale Delta follows the same formulation as Definition 2 but uses intensity levels that are
equally spaced on the logarithmic scale. Specifically, we define Z = {ℓ1 , . . . , ℓNZ }, where
                                 {︃                                  }︃
                                             j−1
                        ℓj = exp log ε′ +           (log M − log ε′ ) ,     j = 1, . . . , NZ ,
                                           NZ − 1
with ε′ = min{ε, M/2} and ε > 0 chosen to be sufficiently small.
   Compared with linear spacing, logarithmic spacing places more intensity levels in the lower-intensity
range, increasing the contribution of discrepancies in these regions. However, this also results in fewer levels
near the maximum intensity, potentially reducing sensitivity to differences in high-intensity regions. The
linear-scale and log-scale Delta metrics are therefore complementary: ∆Linear
                                                                          g      emphasizes discrepancies in
                                 Log
higher-intensity regions, while ∆g provides greater sensitivity to differences in lower-intensity regions. By
incorporating both metrics, NESTS can capture spatial discrepancies across a wider range of intensity levels.

3.4. Depth-based Kolmogorov–Smirnov (DKSP)

NESTS also incorporates the depth-based Kolmogorov–Smirnov statistic on polar coordinates (DKSP) of
Qi, Hu and Wu (2024), which applies a two-dimensional Kolmogorov–Smirnov (KS) statistic to depth-
transformed polar coordinates. Unlike the grey-scale Delta metric, which compares estimated intensity sur-
faces, DKSP is computed directly from the observed point patterns and therefore provides a complementary
measure of spatial discrepancy.
                                    Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                       9




       Fig 3. Left: data sharpening (red circles: observed data; blue circles: sharpened data). Right: grey-scale Delta.



   Let sj = {sj1 , . . . , sjnj }, j = 1, 2, be two observed point patterns with sji = (xji , yji ). Each location is
transformed into polar coordinates (rji , θji ) with the basket as the reference point, so that rji is the distance
from the basket and θji the shooting angle. Using the pooled sample of size N = n1 + n2 , the radial and
angular coordinates are replaced by their one-dimensional halfspace depths,
                                                       N
                                                 {︂ 1 ∑︂                     N
                                                                          1 ∑︂           }︂
                                 Dr (r) = min              I(ri ≤ r),           I(ri ≥ r) ,
                                                   N i=1                  N i=1

with Dθ defined analogously, giving the depth vectors dji = {Dr (rji ), Dθ (θji )}. Let Dj be the depth vectors
of pattern j, let Qk (d), k = 1, . . . , 4, be the four quadrants defined by a depth vector d, and let Pˆ︁j {Qk (d)} =
 −1 ∑︁nj
nj     i=1 I{dji ∈ Qk (d)}. The DKSP statistic averages the largest quadrant discrepancies evaluated at the
points of each sample:
                                  ω1 + ω 2                      ⃓                             ⃓
                       TDKSP =             ,       ωj = max max ⃓Pˆ︁1 {Qk (d)} − Pˆ︁2 {Qk (d)}⃓.
                                     2                   d∈Dj k=1,...,4

Larger values of TDKSP indicate greater differences between the two patterns in shooting distance and
direction, which intensity-based comparisons may not fully capture. Within NESTS, TDKSP is combined
with the two grey-scale Delta statistics, computed on linearly and logarithmically spaced intensity levels, by
the nonparametric combination permutation test of Section 3.5.

3.5. Nonparametric Combination Permutation Test on Spatial Point Patterns

To test whether two observed spatial point patterns differ, NESTS combines several measures of spatial
discrepancy through a nonparametric combination (NPC) permutation test. Let s1 = {s11 , . . . , s1n1 } and
s2 = {s21 , . . . , s2n2 }, with sji ∈ R2 , be two point patterns in the observation window W with normalized
intensity functions f1 and f2 . We test H0 : f1 (u) = f2 (u) for all u ∈ W against the alternative that they differ
for some u ∈ W . Conditioning on the sample sizes n1 and n2 focuses the test on the spatial distributions of
the patterns rather than their numbers of points, so patterns of unequal size can be compared.
   NESTS uses three complementary statistics, each larger when the patterns differ more: the linear- and log-
scale grey-scale Deltas, ∆Linearg     and ∆Log
                                             g , which compare NSKIE intensity surfaces and emphasize different
intensity ranges, and the depth-based Kolmogorov–Smirnov statistic TDKSP , which compares the depth-
transformed coordinates of the points directly.
   Significance is assessed by permutation: under H0 , with independent observations from a common spatial
density, the sample labels are exchangeable given the pooled points and the sample sizes. We pool the
patterns into z = s1 ∪ s2 of N = n1 + n2 points and permute z at random B times, each time splitting it into
patterns of sizes n1 and n2 . So that observed and permuted patterns are treated alike, the NSKIE bandwidth
is selected from the pooled data, adjusted for each sample size and held fixed across permutations.
                                                                                                          (b)
   For the observed patterns (b = 0) and each permuted pair (b = 1, . . . , B), we compute TLinear =
            (b)    (b)     (b)           (b)  (b)       (b)             (b) (b)
∆Linear
  g     (fˆ︁1 , fˆ︁2 ), TLog = ∆Logg (f1 , f2 ) and TDKSP = TDKSP (s1 , s2 ), and the permutation p-value of
                                        ˆ︁   ˆ︁
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                    10

Algorithm 1 NESTS: Nonparametric Evidence-combining Spatial Test with Sharpened intensities
  Input: Two point patterns s1 , s2 with sample sizes n1 , n2 ; number of nearest neighbors k1 and k2 for each point
                                    patterns; number of permutations B; significance level α.
                       Result: Combined permutation p-value pNESTS and hypothesis-testing decision.
 1: Pool the two patterns: z = s1 ∪ s2 , N = n1 + n2 .
                                                                       1/10
 2: Estimate the NSKIE bandwidth h from z. Set hj = h (N/(nj ))             , j = 1, 2.
 3: for b = 1, . . . , B do
                                                     (b)     (b)
 4:    Randomly permute z and split it into s1 and s2 of sizes n1 and n2 .
 5: end for
 6: for b = 0, . . . , B do
                       (b)              (b)                 (b)    (b)   (b)
 7:    Compute fˆ︁j = NSKIE(sj ; hj ; kj ), j = 1, 2; TLinear , TLog , TDKSP .
 8: end for
 9: for b = 0, . . . , B do
10:    for v ∈ {Linear, Log, DKSP} do
                               B
             (b)         1 ∑︂
11:        pv =                   I{Tv(r) ≥ Tv(b) }.
                      B + 1 r=0
12:    end for
         (b)               (b)      (b)   (b)
13:    TNPC = min{pLinear , pLog , pDKSP }.
14: end for
                           B
                    1 ∑︂           (b)        (0)
15: pNESTS =                   I{TNPC ≤ TNPC }. Reject H0 if pNESTS ≤ α.
                 B+1
                     b=0




each statistic v ∈ {Linear, Log, DKSP} for labeling b,
                                                      B
                                                 1 ∑︂ {︂ (r)         }︂
                                        p(b)
                                         v =             I Tv ≥ Tv(b) .
                                               B + 1 r=0

                                                                                          (b)           (b)     (b)        (b)
The three p-values are combined by Tippett’s minimum-p method (Tippett, 1931), TNPC = min{pLinear , pLog , pDKSP },
which suits statistics sensitive to different types of discrepancy, since a strong departure in any one of them
can lead to rejection. Because the statistics may be dependent, the minimum p-value is not itself the fi-
nal p-value; its significance is evaluated against the joint permutation distribution, which preserves their
dependence (Pesarin and Salmaso, 2010):
                                                        B
                                                 1 ∑︂ {︂ (b)   (0)
                                                                   }︂
                                    pNESTS =         I TNPC ≤ TNPC .
                                                B+1
                                                       b=0

We reject H0 when pNESTS ≤ α. Under exchangeability, this controls the Type I error while accounting for
the dependence among the three statistics. Algorithm 1 summarizes the procedure.

4. Simulation

This section addresses two primary objectives. First, we evaluate whether NSKIE outperforms compet-
ing intensity estimators; an ideal candidate for identifying local variations and for implementation within
the testing framework should simultaneously exhibit low bias and computational efficiency. Second, we as-
sess the performance of the NESTS framework, where an effective test is characterized by high statistical
power—demonstrating sensitivity to subtle variations between spatial point processes—while remaining ro-
bust to stochastic noise so as to maintain a controlled Type I error rate.
    The spatial point processes employed in this section are derived from the NBA dataset detailed in Section
2. To estimate the point processes from the observed point patterns of Andre Drummond (AD), Bryn
Forbes (BF), and Wayne Ellington (WE), we employed both Kernel Intensity Estimation (KIE) and Log-
Gaussian Cox Processes via Integrated Nested Laplace Approximation (LGCP). The resulting intensity maps,
illustrated in Figure 4, serve as the true intensity surfaces for all subsequent point pattern simulations. Each
simulated point pattern is generated independently from the corresponding intensity.
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              11




Fig 4. Intensity maps for Andre Drummond (AD), Bryn Forbes (BF), and Wayne Ellington (WE) with KIE (top) and LGCP
(bottom) estimation methods.



4.1. Intensity Estimation

We generated 1000 realizations (each with 600 observations) from each of the six intensity maps in Figure 4
and estimated each by six estimators: (1) classic KIE; (2) sharpened KIE (SKIE) (Choi and Hall, 1999);
(3) the proposed NSKIE, with k chosen as in Section 4.3; (4) variable KIE (VKIE) (Abramson, 1982); (5)
the log-Gaussian Cox process fitted by the integrated nested Laplace approximation (LGCP) (Hu, Yang and
Xue, 2021); and (6) diffusion smoothing (Baddeley et al., 2022). Accuracy is measured by the integrated
squared error (ISE) {fˆ(x) − f (x)}2 dx, the integrated absolute error (IAE) |fˆ(x) − f (x)| dx and the
                     ∫︁                                                         ∫︁

Kullback–Leibler divergence (KL) f (x) log{f (x)/fˆ(x)} dx.
                                   ∫︁

   To compare estimator performance, we utilize an evaluation ratio defined as the measure of the KIE
model divided by that of the alternative model. As illustrated in Figure 5, NSKIE demonstrates superior
performance in terms of ISE. The IAE and KL ratios are shown in Figure A1 in Appendix I. In contrast, no
single model emerges as superior across all cases for the IAE. Regarding KL, LGCP and VKIE significantly
outperform other models in player AD intensity maps. Overall, NSKIE surpasses both KIE and SKIE in
nearly every scenario. Based on the simulation studies, we choose NSKIE as our estimator in NESTS.

4.2. Testing

To examine the type I error rate and the power of the test, we consider different scenarios to evaluate different
testing frameworks. We compare NESTS to three testing methods in Qi, Hu and Wu (2024):
  1. Two-dimensional Kolmogorov-Smirnov (KS) test
  2. Two-dimensional KS test on polar coordinate system
  3. Depth-based two-dimensional KS test on polar coordinate system
Let SAD , SBF , SW E be the point processes of player AD, BF and WE in Figure 4. Also, for all the tests, we
set the significance level to be 5%, and each simulated point pattern consists of 500 observations.

4.2.1. Type I Error

To evaluate the Type I error rate, we tested the null hypotheses H0 : SAD = SAD′ , H0 : SBF = SBF ′ , and
H0 : SW E = SW E ′ using realizations generated from the same underlying distributions. For each intensity
                                   Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                               12




        Fig 5. Comparison of Intensity Estimators: ISE ratio. (Numbers adjacent to the boxplots are the means.)

                                                          Table 1
                                                      Type I error rate.

                                                  AD               BF             WE
                                  Methods
                                              KIE LGCP KIE LGCP KIE LGCP
                                  NESTS       0.060   0.043   0.023   0.060   0.033   0.033
                                  KS          0.060   0.063   0.080   0.050   0.067   0.053
                                  KSP         0.057   0.063   0.073   0.050   0.063   0.090
                                  DKSP        0.047   0.040   0.053   0.073   0.080   0.067



map, we generated 600 random realizations and paired them without replacement to perform 300 independent
tests per player. As shown in Table 1, no test consistently outperforms the others across all scenarios, but
all yield empirical Type I error rates relatively close to the nominal significance level.


4.2.2. Power of Test - Two Different Players

To evaluate the methods’ ability to distinguish substantially different spatial patterns, we tested the null
hypotheses H0 : SAD = SBF and H0 : SBF = SW E . For each hypothesis, we generated 100 random
realizations from each intensity map. All testing methods rejected the null hypotheses in every test.




                  (a) Variation                                                   (b) Translation

                                  Fig 6. Modification of Intensity Maps in Section 4.2.3.
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                             13

                                                       Table 2
                           Rejection rates: variation and translation of the intensity map.

                                  H0 : SAD = SAD1      H0 : SAD = SAD2      H0 : SBF = SBF1
                        Methods
                                  KIE       LGCP       KIE      LGCP        KIE      LGCP
                        NESTS     0.06      0.05       0.92      0.84       0.09      0.05
                        KS        0.03      0.05       0.99      1.00       0.05      0.04
                        KSP       0.07      0.05       0.99      0.97       0.09      0.07
                        DKSP      0.08      0.09       1.00      0.86       0.08      0.05
                                  H0 : SW E = SW E1 H0 : SW E = SW E2 H0 : SW E = SW E3
                        Methods
                                  KIE       LGCP       KIE      LGCP        KIE      LGCP
                        NESTS     0.94      0.73       0.47      0.26       0.11      0.10
                        KS        0.49      0.42       0.23      0.13       0.13      0.04
                        KSP       0.53      0.42       0.28      0.14       0.13      0.05
                        DKSP      0.38      0.36       0.19      0.11       0.07      0.09
                                  H0 : SW E = SW E4 H0 : SW E = SW E5 H0 : SW E = SW E6
                        Methods
                                  KIE       LGCP       KIE      LGCP        KIE      LGCP
                        NESTS     0.73      0.98       1.00      1.00       1.00      1.00
                        KS        0.49      0.53       0.94      0.96       1.00      1.00
                        KSP       0.89      0.98       1.00      1.00       1.00      1.00
                        DKSP      0.85      1.00       1.00      1.00       1.00      1.00



4.2.3. Power of Test - Variation and Translation on the Intensity Map

To evaluate the power of the tests regarding subtle variations in point processes, we modified the intensity
maps of SAD , SBF , and SW E in Figure 4. The modified intensity maps are shown in Figure 6 and the
modified regions are circled in red. Figure 6a decreases the intensity near the restricted area of SAD , lowers
the intensity near the corner of SBF , and reduces SW E ’s central regions by 80%, 50%, and 25%. Figure 6b
moves the intensities of SW E at the three-point areas to test the impact of translation. For each scenario, we
independently generate 100 pairs of point patterns from the original and modified intensity maps, respectively,
and calculate the empirical rejection rate over these 100 tests.
   Table 2 reports the empirical rejection rates under both KIE- and LGCP-generated point patterns. No
method consistently dominates across all scenarios. NESTS achieves comparable power for SAD and SBF
but generally outperforms the competing methods in detecting localized intensity reductions in SW E . For
spatial translations, its performance remains competitive, although KSP and DKSP achieve higher power in
some cases. Overall, NESTS demonstrates strong sensitivity to localized intensity changes while maintaining
competitive performance across different spatial alternatives.

4.2.4. Power of the Test - Perturbation on the Intensity Map

To assess the sensitivity of the tests to subtle spatial differences, we introduced random perturbations to the
original intensity maps of SAD , SBF , and SW E . The null hypothesis is that the original and perturbed point
processes share the same underlying spatial distribution. Two types of nonnegative noise ϵ were considered:
   • Half-Gaussian distribution (H-Gau): ϵ ∼ |N (0, σ 2 )|
   • Lognormal distribution (LogN): log(ϵ) ∼ N (−3.5, σ 2 )
   We varied σ 2 to investigate the performance of each method under different levels of perturbation. Table 3
reports the empirical rejection rates for the LGCP-generated point patterns, and Table A2 in Appendix J
reports them for the KIE-generated point patterns. NESTS consistently achieves the highest rejection rates
across all scenarios, with particularly substantial improvements for SBF and SW E under small perturbations.
Although the power of the competing methods generally increases with the noise variance, NESTS maintains
superior or comparable performance throughout, demonstrating its strong sensitivity to subtle changes in
spatial intensity patterns.
   Overall, the simulation results demonstrate that NESTS maintains empirical Type I error rates close to the
nominal significance level while exhibiting strong power across a range of spatial alternatives. Its performance
                                   Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                    14

                                                       Table 3
Rejection rates under perturbations of the LGCP maps. Each cell reports AD | BF | WE. The results for the KIE maps are in
                                                       Table A2.
                            Map     σ2         KS          KSP          DKSP          NESTS
                                  0.001    .58|.16|.10   .71|.30|.12   .66|.22|.25   .97|.65|.61
                                  0.01      1|.79|.38     1|.96|.76     1|.80|.97       1|1|1
                            LGCP
                            H-Gau 0.025     1|.99|.71      1|1|.98       1|.97|1        1|1|1
                                  0.05       1|1|.94        1|1|1         1|1|1         1|1|1
                                  0.075      1|1|.99        1|1|1         1|1|1         1|1|1
                                    0.05   .84|.23|.11 .93|.26|.15 .89|.26|.36       .99|.76|.68
                                    0.5    .98|.31|.16 .98|.40|.22 .98|.37|.51        1|.90|.88
                            LGCP
                            LogN    1       1|.38|.20   1|.57|.32   1|.50|.74         1|.99|.95
                                    1.25    1|.48|.17   1|.68|.48   1|.49|.80         1|.99|.97
                                    2       1|.73|.33   1|.90|.75   1|.79|.99           1|1|1



is competitive in detecting localized intensity changes and spatial translations, and it consistently outperforms
the competing methods under random perturbations. These findings highlight NESTS’s effectiveness in
detecting subtle differences between spatial point processes.


4.3. Sensitivity Analysis

NESTS depends on the number of nearest neighbors k in NSKIE, the bandwidth h and the number of
permutations B. In the preceding analyses, h is the LSCV bandwidth of Section 3.2, k = 0.1n for the
two WE maps and the AD LGCP map and k = 0.5n for the other three maps and the NBA application,
and B = 499. Appendix K varies each choice. NSKIE improves on KIE in mean ISE for every map and
every k from 0.1n to n; k matters mainly for strongly concentrated patterns such as AD, where the best k
differs between the KIE and LGCP maps, which supports our defaults. Across k ∈ {0.1n, 0.5n, 0.95n} and
bandwidths from 0.75ĥ to 1.25ĥ, the empirical Type I error rates of NESTS stay close to 0.05 and power is
insensitive to k; a larger bandwidth adds power mainly for broad, moderate intensity changes. For B ≥ 299,
the rejection rates differ by at most 0.04, whereas B = 99 is conservative and loses power, so B = 499 gives
results indistinguishable from B = 699.

5. Applications to NBA Shot Patterns

We return to the four questions of Section 2. Sections 5.1–5.3 answer Q1–Q3 with NESTS at the 0.05 level
with 499 permutations, and each answers Q4 by mapping where the two shot patterns differ most, using
NSKIE and the grey-scale Delta metric as in Figure 2b. Because NESTS conditions on the observed numbers
of shots, it compares where shots occur rather than how many, so players with very different shot volumes
can be compared directly.


5.1. Location-dependent success

For each player, let SMade and SMiss denote the point processes of made and missed shots; we test H0 :
SMade = SMiss . Of the 191 players, 82.2% have p-values below 0.01, 11.0% between 0.01 and 0.05, and
6.8% above 0.05, so H0 is rejected for 93.2%. For most players, makes and misses are therefore not random
outcomes superimposed on a single shot map, and the overall field goal percentage averages over regions of
markedly different efficiency. Conclusions about individual players should account for multiplicity (Section 6).
   Elite scorers are no exception: H0 is rejected for all five 2017–2018 All-NBA First Team players, with
NESTS p-values from 0.002 to 0.006 (panel titles of Figure 7). Location-specific training and shot-selection
guidance therefore remain relevant to them, and defenses can aim to keep them away from the regions where
their made shots concentrate.
   Figure 7 shows where their made and missed shots differ. For every player, the restricted area is a high-
intensity region for both (grey): even elite finishers miss many shots at the rim. Missed-only regions lie
                                   Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                      15




Fig 7. Made versus missed shots of the 2017–2018 All-NBA First Team players; panel titles give the NESTS and DKSP
p-values. Each court shows the regions where only the made-shot NSKIE surface (blue), only the missed-shot surface (orange),
or both surfaces (grey) exceed the intensity level at which the grey-scale Delta between the two level sets is largest.




 Fig 8. Made versus missed shots of three players rejected by NESTS but not by DKSP, 2017–2018, shown as in Figure 7.



mostly beyond the arc, above the break for Harden and Durant and on one wing for James; James and Davis
also have missed-only regions in the paint just outside the restricted area. Only Lillard has a made-only
region beyond the arc, on one wing, consistent with his reputation as a long-range shooter. For a defense,
the missed-only regions may suggest where to steer each player.
   We also applied the DKSP test of Qi, Hu and Wu (2024) to the same 191 players. At the 0.05 level, DKSP
rejects H0 for 85.3% of players, and the two tests disagree for 17 players, 16 of whom are rejected by NESTS
only; Figure 8 shows three of them. Nicolas Batum made 70% of his attempts at the rim; his made shots
dominate the restricted area and his misses the three-point arc (NESTS p = 0.006, DKSP p = 0.099). Marc
Gasol, a center who took 31% of his attempts from three, shows the same contrast, with DKSP just short
of significance (NESTS p = 0.006, DKSP p = 0.056). Dirk Nowitzki took only 5% of his attempts at the rim
and most of the rest from the mid-range and beyond the arc; his made shots are relatively denser at the rim
and near the free-throw line, the spot of his one-legged fadeaway, and his misses beyond the arc at the top
of the key (NESTS p = 0.018, DKSP p = 0.442). In all three cases the contrast is between shots near the
basket and from long range, which NESTS detects and DKSP misses.


5.2. Player comparison

To address Q2, we test whether the made shots of two players arise from the same point process, for players
at the same and at different positions in 2017–2018 (Table 4). The point guards Damian Lillard and Ben
Simmons differ (p = 0.002): a shared position does not imply scoring from the same regions, since one player
may create offense from the perimeter and another through drives and paint touches. The shooting guards
Victor Oladipo and Lance Stephenson, who differ in awards and reputation, show no evidence of a difference
(p = 0.774); a non-rejection does not establish equality, but the data give no evidence that they score from
different regions. The small forwards LeBron James and Paul George differ (p = 0.002): 62% of James’s
made field goals came at the rim, whereas 42% of George’s came from three.
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                     16

                                                      Table 4
  NESTS p-values for pairwise comparisons of made-shot patterns, 2017–2018. Awards: a All-NBA First Team, b All-NBA
                               Third Team, c Most Improved Player, d Rookie of the Year.

                            Player 1                 Player 2                   p-value
                            Same position
                            Damian Lillard (PG)a     Ben Simmons (PG)d            0.002
                            Victor Oladipo (SG)c     Lance Stephenson (SG)        0.774
                            LeBron James (SF)a       Paul George (SF)b            0.002
                            Different positions
                            Chris Paul (PG)          Serge Ibaka (PF)             0.138
                            Courtney Lee (SG)        Otto Porter Jr. (SF)         0.300
                            LeBron James (SF)        Stephen Curry (PG)           0.002


   Positional labels can also hide similarity. Chris Paul, a point guard known for his mid-range game, and
Serge Ibaka, a pick-and-pop power forward, each made about a quarter of their field goals in the mid-range,
and NESTS does not distinguish their made shots (p = 0.138); nor does it distinguish the shooting guard
Courtney Lee and the small forward Otto Porter Jr., who have almost the same zone profile (p = 0.300).
These pairs come from a screen of 20 cross-position pairs of well-known players with similar binned made-
shot maps, of which NESTS rejected H0 for 16. By contrast, James and Curry differ clearly (p = 0.002):
Curry made 49% of his field goals from three and James 17%.
   Figure 9a shows where the made shots differ for the three rejected pairs. All three share the restricted
area (grey), so the differences lie away from the basket. Lillard’s made-only regions run along the whole
three-point arc and well beyond it, whereas Simmons’s fill the lane and the paint outside the restricted area:
the rookie scored by driving and posting up and made no three-pointers all season. George’s and Curry’s
made-only regions trace the arc, above the break and in the corners, while James’s stand out only in a thin
ring around the rim. For the pairs that NESTS does not separate, Figure 9b shows the made-shot point
patterns. Oladipo and Stephenson both score from a dense cluster at the rim with scattered shots in the
lane and the mid-range, Stephenson making about half as many shots; Paul and Ibaka spread their makes
along the arc and through the mid-range; and Lee and Porter combine finishes at the rim with threes from
the wings and both corners. None of these findings is visible from positional labels or box scores, and they
bear on lineup fit, play design and scouting.


5.3. Player development

Q3 asks whether improvement reflects greater efficiency from the same locations or a change in where shots
                                  t          t
are taken. For each player, let SMade  and SMiss   denote the made and missed shot processes in season t. We
            2017−2018    2016−2017             2017−2018     2016−2017
test H0 : SMade       = SMade       and H0 : SMiss       = SMiss       for Victor Oladipo, the 2017–2018 Most
Improved Player, and two established stars, LeBron James and Stephen Curry. NESTS rejects H0 for five
of the six comparisons, the exception being Curry’s missed shots (p = 0.246); the p-values are shown in the
panel titles of Figure 10. For Oladipo and James, both the made and the missed shot patterns changed,
so their improvement was not merely more shots over an unchanged pattern. This matters for coaching:
relocated attempts call for sustaining those shot-selection decisions, whereas efficiency gains call for different
training priorities.
    Figure 10 shows where the two seasons differ. Oladipo’s 2016–2017 shots reached both corners, the spot-
up threes of a secondary scorer; in 2017–2018 the corners disappear from both maps, and his new regions
lie at the top of the key, where a primary ball handler pulls up off the dribble. For James and Curry, the
made-shot maps show mainly a ring around the rim and a few perimeter patches: a wing three and a baseline
jumper reached only by James’s 2016–2017 shots, and wing threes above the break reached only by Curry’s
2017–2018 shots. James’s missed shots differ mainly along one wing beyond the arc, where the regions of the
two seasons overlap and shift slightly, and Curry’s missed shots look alike in both seasons (last two panels).
Season comparisons thus show how players change.
                                     Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                        17




                             (a) Pairs with p ≤ 0.05: level sets of the made-shot NSKIE surfaces




                            (b) Pairs with p > 0.05: made-shot point patterns, first player on top

Fig 9. Made shots of the six pairs in Table 4. (a) For the three pairs with p ≤ 0.05, each court shows the regions where only
the first player’s NSKIE surface (blue), only the second player’s surface (orange), or both surfaces (grey) exceed the intensity
level at which the grey-scale Delta between the two level sets is largest. (b) For the three pairs with p > 0.05, each column is
one comparison.




Fig 10. Shots in 2017–2018 versus 2016–2017 for Victor Oladipo, LeBron James and Stephen Curry: made shots (top) and
missed shots (bottom). Each level-set map shows the regions where the intensity level at which the grey-scale Delta between the
two level sets is largest. The last two panels show Stephen Curry’s missed shots in 2016–2017 (orange) and 2017–2018 (blue),
for which p = 0.246. Panel titles give the NESTS p-values.
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                            18


5.4. Summary

The NBA applications answer the four questions posed in Section 2. For Q1, made and missed shots differ
in location for 93% of the 191 players, so shooting success depends on where a shot is taken for nearly every
player. For Q2, players at the same position need not share scoring regions (Lillard and Simmons), and players
at different positions may (Paul and Ibaka). For Q3, both the made and the missed shot patterns of the Most
Improved Player, Oladipo, changed between seasons, whereas NESTS finds no evidence of a change in Curry’s
missed shots. For Q4, the level-set maps locate each difference on the court. These analyses illustrate the
dual role of the proposed method: NESTS provides a formal test of whether two spatial point patterns differ,
and the same nonparametric intensity estimates and grey-scale Delta that drive the test show where they
differ. Together they turn a single p-value into interpretable guidance for shot selection, defensive planning
and player evaluation.

6. Discussion

We proposed NESTS, a nonparametric testing framework that combines NSKIE (intensity estimation),
the grey-scale Delta metric (image-based discrepancy measurement), and simulation-based testing to assess
whether two spatial point processes share the same underlying spatial structure. The simulation studies and
NBA application demonstrate that the proposed procedure is effective at detecting differences in spatial
patterns, particularly when those differences are localized. Beyond yielding a formal test, the framework
provides visual summaries that help interpret where the processes differ.
    Several extensions merit further study. First, in applications involving many players, seasons, or pairwise
comparisons, multiple testing becomes an important consideration; incorporating error-rate control, such
as false discovery rate adjustment, would make the method better suited to large-scale screening problems.
Second, the current framework is cross-sectional and does not account for temporal dependence; extending
it to longitudinal settings would enable analysis of how spatial patterns evolve over time, for example across
seasons or over the course of player development. Third, although the current procedure highlights local
discrepancies through intensity maps and contour comparisons, it does not yet provide formal local inference;
developing spatial confidence envelopes or related uncertainty measures would strengthen interpretation by
identifying where differences are most pronounced and how reliably they are estimated.
    Although the motivating application is NBA shot chart data, the framework applies more broadly to
spatial event data in sports, such as shot locations in soccer or serve and return placement in tennis. More
generally, the proposed approach may be useful whenever the goal is to determine whether two spatial point
processes differ and to identify the regions where those differences are concentrated.


Funding

The work of Lee was partially supported by the National Science Foundation under grants DMS-2210388
and DMS-2515304 GFI. The work of Hu was partially supported by the National Science Foundation under
grant SES-2619578.

References

Abramson, I. S. (1982). On bandwidth variation in kernel estimates-a square root law. The Annals of
 Statistics 10 1217–1223.
Albert, J., Glickman, M. E., Swartz, T. B. and Koning, R. H. (2017). Handbook of Statistical Methods
 and Analyses in Sports. CRC Press.
Baddeley, A. (2017). Local composite likelihood for spatial point processes. Spatial Statistics 22 261–295.
Baddeley, A., Davies, T. M., Rakshit, S., Nair, G. and McSwiggan, G. (2022). Diffusion smoothing
 for spatial point patterns. Statistical Science 37 123–142.
Bassek, M., Rein, R., Weber, H. and Memmert, D. (2025). An integrated dataset of spatiotemporal
 and event data in elite soccer. Scientific Data 12 195.
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              19


Cao, J., Yang, H. C. and Hu, G. (2025). How do the professional players select their shot locations? An
  analysis of Field Goal Attempts via Bayesian Additive Regression Trees. arXiv preprint arXiv:2503.07789.
Cao, J., Cai, Q., Waller, L. A., Hickson, D. A., Hu, G. and Kang, J. (2025). What Influences the
  Field Goal Attempts of Professional Players? Analysis of Basketball Shot Charts via Log Gaussian Cox
  Processes with Spatially Varying Coefficients. arXiv preprint arXiv:2503.02137.
Choi, E. and Hall, P. (1999). Miscellanea. Data sharpening as a prelude to density estimation. Biometrika
  86 941–947.
Diggle, P. J. (2013). Statistical Analysis of Spatial and Spatio-Temporal Point Patterns. CRC Press.
Erčulj, F. and Štrumbelj, E. (2015). Basketball shot types and shot success in different levels of com-
  petitive basketball. PLoS ONE 10 0128885.
Gelfand, A. E., Diggle, P., Guttorp, P. and Fuentes, M. (2010). Handbook of spatial statistics. CRC
  Press.
Geng, J., Shi, W. and Hu, G. (2021). Bayesian nonparametric nonhomogeneous Poisson process with
  applications to USGS earthquake data. Spatial Statistics 41 100495.
Gómez Ruano, M. Á., Alarcón López, F. and Ortega Toro, E. (2015). Analysis of shooting effec-
  tiveness in elite basketball according to match status. Revista de psicologı́a del deporte 24 37–41.
Grieshop, N., Feng, Y., Hu, G. and Schweinberger, M. (2025). A Continuous-Time Stochastic Process
  for High-Resolution Network Data in Sports. Statistica Sinica 35 1899–1916.
Guan, Y. (2006). A composite likelihood approach in fitting spatial point process models. Journal of the
  American Statistical Association 101 1502–1512.
Guan, Y. and Shen, Y. (2010). A weighted estimating equation approach for inhomogeneous spatial point
  processes. Biometrika 97 867–880.
Hu, G., Yang, H. C. and Xue, Y. (2021). Bayesian group learning for shot selection of professional
  basketball players. Stat 10 324.
Hu, G., Yang, H. C., Xue, Y. and Dey, D. K. (2023). Zero-inflated Poisson model with clustered
  regression coefficients: Application to heterogeneity learning of field goal attempts of professional basketball
  players. Canadian Journal of Statistics 51 157–172.
Illian, J., Penttinen, A., Stoyan, H. and Stoyan, D. (2008). Statistical Analysis and Modelling of
  Spatial Point Patterns. John Wiley & Sons.
Iwashita, S., Jeannot, T., Eberhard, B., Miller, J., Kono, R., Yeung, C. and Fujii, K. (2026).
  Right Move, Right Time: Multi-Sport Space Evaluation Platform for Ultimate Frisbee, Basketball, and
  Soccer. arXiv preprint arXiv:2603.06585.
Jiao, J., Hu, G. and Yan, J. (2021a). A Bayesian marked spatial point processes model for basketball shot
  chart. Journal of Quantitative Analysis in Sports 17 77–90.
Jiao, J., Hu, G. and Yan, J. (2021b). Heterogeneity pursuit for spatial point pattern with application to
  tree locations: A Bayesian semiparametric recourse. Environmetrics 32 2694.
Kubatko, J., Oliver, D., Pelton, K. and Rosenbaum, D. T. (2007). A starting point for analyzing
  basketball statistics. Journal of Quantitative Analysis in Sports 3.
Miller, A., Bornn, L., Adams, R. and Goldsberry, K. (2014). Factorized point process intensities: A
  spatial analysis of professional basketball. In International Conference on Machine Learning 235–243.
Nguyen, Q. and Yurko, R. (2026). Bayesian multilevel step-and-turn models for evaluating player move-
  ment in American football. arXiv preprint arXiv:2603.17866.
Pesarin, F. and Salmaso, L. (2010). Permutation Tests for Complex Data: Theory, Applications and
  Software. Chichester: John Wiley & Sons.
Qi, K., Hu, G. and Wu, W. (2024). Are made and missed different? An analysis of field goal attempts
  of professional basketball players via depth based testing procedure. The Annals of Applied Statistics 18
  2615–2634.
Reich, B. J., Hodges, J. S., Carlin, B. P. and Reich, A. M. (2006). A Spatial Analysis of Basketball
  Shot Chart Data. The American Statistician 60 3–12.
Santos-Fernandez, E., Denti, F., Mengersen, K. and Mira, A. (2022). The role of intrinsic dimension
  in high-resolution player tracking data—Insights in basketball. The Annals of Applied Statistics 16 326–
  348.
Shortridge, A., Goldsberry, K. and Adams, M. (2014). Creating space to shoot: quantifying spatial
  relative field goal efficiency in basketball. Journal of Quantitative Analysis in Sports 10 303–313.
                              Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                           20


Tippett, L. H. C. (1931). The Methods of Statistics. London: Williams and Norgate.
Wand, M. P. and Jones, M. C. (1995). Kernel smoothing. CRC Press.
Wilson, D. L., Baddeley, A. J. and Owens, R. A. (1997). A new metric for grey-scale image comparison.
  International Journal of Computer Vision 24 5–17.
Yamada, K. and Fujii, K. (2025). Two clusterings to capture basketball players’ shooting tendencies using
  tracking data: Clustering of shooting styles and the shots themselves. International Journal of Computer
  Science in Sport 24 35–55.
Yamada, K. and Fujii, K. (2026). STAMP: A shot-type-aware areal multilevel Poisson model for league-
  wide comparison of basketball shot charts. arXiv preprint arXiv:2603.24015.
Yee, R., Ghosh, S. and Deshpande, S. K. (2024). Scalable piecewise smoothing with BART. arXiv
  preprint arXiv:2411.07984.
Yeung, C., Sit, T. and Fujii, K. (2025). Transformer-based neural marked spatio temporal point process
  model for analyzing football match events. Applied Intelligence 55 335.
Yin, F., Hu, G. and Shen, W. (2023). Analysis of professional basketball field goal attempts via a Bayesian
  matrix clustering approach. Journal of Computational and Graphical Statistics 32 49–60.
Yin, F., Jiao, J., Yan, J. and Hu, G. (2022). Bayesian nonparametric learning for point processes with
  spatial homogeneity: A spatial analysis of NBA shot locations. In International Conference on Machine
  Learning 25523–25551. PMLR.
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                 21


                     Appendix to
“Reading the Court: A Nonparametric Framework for
 Testing and Localizing Differences in Shot Patterns”
                          Yi-Syuan Yen, Guanyu Hu and Thomas C. M. Lee

   This appendix has two goals: (i) to establish the bias, variance, and mean integrated squared error (MISE)
properties of the nearest-neighbor sharpened kernel intensity estimator (NSKIE), and (ii) to assess the
computational efficiency. Appendix A defines the estimator and assumptions, and Appendix B states the
statistical results and their comparison with conventional kernel density estimation. Appendix C establishes
concentration of the empirical pilot and shows that nearest-neighbor sharpening approximates full-data
sharpening; this approximation is the link from the subsequent full-data analysis to NSKIE itself. Appendix
D uses a population (oracle) sharpening transformation to derive the fourth-order bias mechanism and
its variance bound. Appendix E then controls the additional error and dependence caused by estimating
the sharpening map from the same observations. Appendix F combines the above lemmas to prove the
main results for NSKIE. Appendix G analyzes the computational efficiency, while Appendix H considers
evaluation-point edge correction on fixed interior regions. Appendix I gives the IAE and KL results of the
intensity estimation study, Appendix J the perturbation tests on the KIE maps, and Appendix K the figure
and tables of the sensitivity analysis.


Contents

A   Estimator, notation, and assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       22
B   Main theorem and the comparison to KDE . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .           23
C   High-probability localization and nearest-neighbor approximation . . . . . . . . . . . . . . . . . . .         24
D   Population sharpening transformation and fourth-order bias . . . . . . . . . . . . . . . . . . . . . .         27
E   The common empirical pilot and a two-index V-statistic . . . . . . . . . . . . . . . . . . . . . . . .         28
F   Proofs of the main assertions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    31
G   Computational efficiency of NSKIE . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      33
H   Evaluation-point correction and exact scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      34
I   Additional results of the intensity estimation study . . . . . . . . . . . . . . . . . . . . . . . . . . .     35
J   Additional results of the perturbation tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     35
K   Additional results of the sensitivity analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   35
    K.1 Number of nearest neighbors in NSKIE . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .           36
    K.2 Bandwidth and number of nearest neighbors in NESTS . . . . . . . . . . . . . . . . . . . . .               37
    K.3 Number of permutations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       37
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                22


Appendix A: Estimator, notation, and assumptions

Let W = [0, L1 ] × [0, L2 ] ⊂ R2 be a fixed rectangle area, and let X1 , . . . , Xn be independent with common
probability density f supported on W . (For a point process, this is the normalized intensity model.) For
a > 0, set
                               Ka (v) = (2πa2 )−1 exp{−∥v∥2 /(2a2 )},       v ∈ R2 .                       (A.1)

      √ i, define Nk (i) to contain i and the k − 1 closest indices j ̸= i to Xi in Euclidean distance. Define
For each
b = h/ 2,                       ∑︁
                                  j∈Nk (i) (Xj − Xi )Kb (Xi − Xj )
                       dˆ︁i,k =     ∑︁                               ,        Zˆ︁i,k = Xi + dˆ︁i,k ,
                                       j∈Nk (i) Kb (Xi − Xj )
                                                           n
                                                                                                         (A.2)
                                              S         1 ∑︂
                                           fˆ︁h,k (x) =       Kh (x − Zˆ︁i,k ).
                                                        n i=1

The nearest-neighbor displacement dˆ︁i,k is a kernel-weighted average. In particular, k = n is the full-data
sharpening method.
   For later use, define the population Gaussian-smoothed density and its empirical full-data counterpart,
respectively, by
                                            ∫︂                                            n
                                                                                       1 ∑︂
               gb (y) = E{Kb (y − X1 )} =         Kb (y − z)f (z) dz,     gˆ︁b (y) =         Kb (y − Xj ).
                                             W                                         n j=1

Their smoothed score fields are sb (y) = ∇ log gb (y) and sˆ︁b (y) = ∇ log gˆ︁b (y). The Gaussian pilots use all ob-
servations; the nearest-neighbor restriction in (A.2) is applied   when computing the sharpening displacement.
   For a fixed interior rectangle D ⋐ int(W ), let ∥q∥22,D = D q(x)2 dx and define the mean integrated squared
                                                             ∫︁

error (MISE) by MISED (fˆ︁) = E ∥fˆ︁ − f ∥22,D . We use ∂i , ∂ij , ∇, and ∆ = ∂11 + ∂22 for differentiation. The
notation D ⋐ U means that the closure of D is a compact subset of the interior of U ; ∂W denotes the
boundary of W .
   We impose the following assumptions:
(A1) Sampling. The observations X1 , . . . , Xn are independent and identically distributed with density f .
(A2) Kernel. Both the final estimate and the sharpening pilot use the symmetric bivariate Gaussian kernel
    Ka in (A.1).
(A3) Density regularity. The density f admits a C 8 extension to an open neighborhood of W , where C 8
    denotes the class of functions with continuous partial derivatives up to order eight. Furthermore, there
    exist constants 0 < cf ≤ Cf < ∞ such that

                                                 cf ≤ f (y) ≤ Cf ,      y ∈ W.

    The smooth-extension condition does not require the zero extension of f —obtained by setting f (y) = 0
    outside W —to be continuous across the boundary ∂W .
(A4) Bandwidth. The bandwidth h = hn ↓ 0 is deterministic, and nh8 / log n → ∞.
(A5) Nearest-neighbor approximation. The neighborhood size satisfies 1 ≤ k = kn ≤ n and k/(nh2 log n) →
    ∞.
The smoothness condition (A3) implies that the Hessian entries of f are continuous and square-integrable on
the bounded window W . Likewise, (A4) implies the classical bandwidth requirements h → 0 and nh2 → ∞.
   Condition (A5) is sufficient, but not necessary, for negligibly small error from restricting the Gaussian
pilot to the k nearest observations. It permits k/n → 0: for example, h = n−1/10 and k = ⌈n9/10 ⌉ satisfy
(A4)–(A5). Because k ≤ n, (A5) also implies h2 log n → 0. A fixed positive fraction k = ⌈ρn⌉, 0 < ρ ≤ 1, is
covered when (A4) holds and h2 log n → 0; in particular, this is the case for h ≍ n−1/10 .
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                   23

                                                        Table A1
                          Principal notation used in the statistical and computational analysis.

Symbol                             Meaning
W, ∂W, D, U0 , U1                  Observation rectangle, its boundary, fixed interior evaluation rectangle, and nested
                                   interior neighborhoods D ⋐ U0 ⋐ U1 ⋐ int(W ).
Xi , f, n                          Independent observations, their common density, and the sample size. √
Ka , h, b                          Bivariate Gaussian kernel at scale a; final and pilot bandwidths, b = h/ 2.
k, Nk (i)                          Number of neighbors and the k nearest indices to Xi , including i.
dˆ︁i,k , Zˆ︁i,k                    Nearest-neighbor sharpening displacement and resulting location Xi + dˆ︁i,k .
   S
fh,k
 ˆ︁                                Proposed nearest-neighbor sharpened kernel estimator in (A.2).
gb , gˆ︁b                          Population Gaussian-smoothed density and the pilot density.
sb , sˆ︁b                          Population and empirical smoothed scores, ∇ log gb and ∇ log gˆ︁b .
t                                  Auxiliary displacement scale, introduced at the start of Appendix C.
dˆ︁all , fˆ︁S,h
            all
                                   Full-data sharpening displacement and associated empirical sharpened estimator.
Tb , pb , fˆ︁hor                   Population sharpening map (oracle transformation), density of transported obser-
                                   vations, and oracle sharpened estimator (Appendix D).
χ, Qh                              Smooth interior cutoff and Gaussian-envelope function (Appendix C).
Gn,A , Tn,A                        High-probability events controlling the pilot and nearest-neighbor approximation.
qb , δi , ri                       Centered score kernel, empirical score error, and ratio remainder (Appendix E).
Ah , Vn , Gh                       Two-index V-statistic kernel, the V-statistic, and its first projection (Appendix E).
Bf , fi , ∆                        Fourth-order bias coefficient; fi = ∂i f and the Laplacian ∂11 + ∂22 .
∥ · ∥2,D , MISED                   L2 (D) norm and mean integrated squared error over D.
TNS , Tall                         Operation counts for exact nearest-neighbor sharpening and direct full-data sharp-
                                   ening (Appendix G).
        V
eh , fˆ︁S,h,k ,Φ                   Evaluation-point correction factor, corrected estimator, and standard normal cdf
                                   (Appendix H).


Appendix B: Main theorem and the comparison to KDE

This section states the interior fourth-order bias expansion, uniform pointwise variance bound, and MISE
bound for NSKIE (Theorem B.1). It then compares the resulting rate with that of an optimized conventional
Gaussian kernel density estimator (KDE) (Corollary B.1). The proofs appear in Appendices C–F.
Theorem B.1 (Interior bias, variance, and MISE). Under (A1)–(A5), for every fixed closed rectangle D ⋐
int(W ), the following statements give, respectively, the fourth-order bias expansion, the uniform pointwise
variance bound, and the MISE upper bound:
                                    S
                         sup | E fˆ︁h,k (x) − f (x) − h4 Bf (x)| = o(h4 ),                                        (B.1)
                        x∈D
                                                      S
                                                          (x)} = O (nh2 )−1 ,
                                                                  (︁       )︁
                                           sup Var{fˆ︁h,k                                                         (B.2)
                                           x∈D
                                                                     (︃                 )︃
                                                           S                  1    1
                                               MISED (fˆ︁h,k ) ≤ CD h8 +        +          .                      (B.3)
                                                                           nh2    n2 h6

Here fi = ∂i f , and CD denotes a finite positive constant that may depend on f . The fourth-order bias
coefficient in (B.1) is
                                                   {︃                }︃      2      {︃              }︃
                              1          1              ∆f (x)          1 ∑︂           fi (x)fj (x)
                    Bf (x) = − ∆2 f (x) + ∇ ·                  ∇f (x) +         ∂ij                    .          (B.4)
                              4          8               f (x)          8 i,j=1            f (x)

Remark (Bandwidth rate from the MISE bound). Consider the leading-term proxy Jn (h) = C1 h8 +
C2 /(nh2 ) for fixed C1 , C2 > 0. Solving Jn′ (h) = 8C1 h7 −2C2 /(nh3 ) = 0 yields h = (C2 /(4C1 n))1/10 ≍ n−1/10 .
At this rate, h8 ≍ (nh2 )−1 ≍ n−4/5 , while (n2 h6 )−1 = O(n−7/5 ) = o(n−4/5 ); hence the MISE bound is
O(n−4/5 ).
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                  24


Corollary B.1 (Asymptotic improvement over an optimized conventional KDE). In addition to (A1)–(A5),
assume                                 ∫︂
                                          {∆f (x)}2 dx > 0.                                    (B.5)
                                                  D

For fˆ︁aK (x) = n−1 i Ka (x − Xi ) and a deterministic bandwidth a → 0, na2 → ∞,
                   ∑︁

                                       a4
                                          ∫︂                  ∫︂          (︃          )︃
                                                           1                       1
                      MISED (fˆ︁aK ) =       (∆f )2 dx +         f dx + o    a4
                                                                                +        .                       (B.6)
                                       4 D               4πna2 D                  na2

Minimizing these two positive leading terms yields a∗ ≍ n−1/6 and MISED (fˆ︁aK∗ ) ≍ n−2/3 . For h ≍ n−1/10
satisfying (A5),
                                              S
                                    MISED (fˆ︁h,k )
                                                    = O(n−2/15 ) −→ 0.                               (B.7)
                                    MISED (fˆ︁K )     a∗


Appendix C: High-probability localization and nearest-neighbor approximation

This section establishes two tools for connecting NSKIE to full-data Gaussian sharpening. Lemma C.1
controls the empirical pilot denominator and sharpening displacements with high probability; Lemma C.2
shows that omitting observations outside the k nearest neighbors has a negligible effect, simultaneously over
all sample indices. These results allow Appendices D–F to analyze the full-data estimator before transferring
the conclusions to NSKIE.
    Set t = b2 = h2 /2. The full-data sharpening displacement at y is
                                           ∑︁n
                                   all       j=1 (Xj − y)Kb (y − Xj )
                                  d (y) =
                                  ˆ︁           ∑︁n                    = tˆ︁
                                                                         sb (y),
                                                  j=1 Kb (y − Xj )

where the last identity follows by differentiating the Gaussian kernel.
Lemma C.1 (Pilot concentration and bounded shifts). Under (A1)–(A4), for each fixed A > 0, an event
Gn,A with Pr(Gcn,A ) = O(n−A ) exists such that simultaneously
                                                            ∑︁n
                                                      n−1     j=1 ∥Xj − y∥Kb (y − Xj )
                       inf gˆ︁b (y) ≥ c0 ,     sup                                               ≤ C0 b,         (C.1)
                      y∈W                      y∈W                      gˆ︁b (y)

where c0 , C0 > 0 are independent of n. Consequently the full-pilot displacement satisfies supy∈W ∥dˆ︁all (y)∥ ≤
C0 b, and the oracle displacement tsb (y) also has norm at most C0 b. On each compact interior U1 , sb and its
derivatives through the orders used below are uniformly bounded.
Proof. Write
                                                                                    n
                                                                                   ∑︂
                Mb (y) = E{∥X − y∥Kb (y − X)},               ˆ︂b (y) = n−1
                                                             M                           ∥Xj − y∥Kb (y − Xj ).
                                                                                   j=1

For all sufficiently small b and all y ∈ W , a Gaussian ball of radius b centered at y has an intersection with
the rectangle of area at least cb2 . Since f ≥ cf on W , there is a fixed c1 > 0 with

                                        inf gb (y) ≥ c1 ,         sup Mb (y) ≤ Cb.
                                       y∈W                        y∈W


The second bound follows by integrating ∥u∥Kb (u) over R2 . Uniformly in y, z ∈ W , elementary Gaussian
differentiation gives

                               |Kb (y − z)| ≤ Cb−2 ,          ∥∇y Kb (y − z)∥ ≤ Cb−3 ,
                                                                                                                 (C.2)
                      ∥y − z∥Kb (y − z) ≤ Cb−1 ,             Lipy {∥y − z∥Kb (y − z)} ≤ Cb−2 .
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                              25


Moreover, supy Var{Kb (y − X)} ≤ Cb−2 and supy Var{∥y − X∥Kb (y − X)} ≤ C. Bernstein’s inequality
therefore implies, for fixed 0 < ε < c1 /4 and suitably large constant C2 ,
                                                  2
                   gb (y) − gb (y)| > ε} ≤ 2e−cnb ,
           sup Pr{|ˆ︁                                               ˆ︂b (y) − Mb (y)| > C2 b} ≤ 2e−cnb2 .
                                                            sup Pr{|M
           y∈W                                              y∈W


Indeed the first exponent is bounded below by cnε2 /(b−2 + b−2 ε) and the second by cnb2 /(1 + b−1 b). Choose
a rectangular net of mesh c∗ b3 , where c∗ depends only on the fixed thresholds. It contains O(b−6 ) points.
The Lipschitz bounds in (C.2), valid also for the expectations, allow the bounds at the net points to extend
to all y ∈ W , after decreasing the thresholds by a fixed factor. Hence
                              {︃                                }︃
                                                      ˆ︂b > C3 b ≤ Cb−6 exp(−cnb2 ).
                           Pr inf gˆ︁b < c1 /2 or sup M                                                 (C.3)
                                W                 W

Under (A4), nb2 / log n → ∞ and b−1 = O(n1/8 ); thus (C.3) is O(n−A ) for every fixed A. On its complement,
M    gb ≤ 2C3 b/c1 . This is the norm of the empirical mean-shift displacement bounded above by an absolute
ˆ︂b /ˆ︁
weighted first moment. The oracle bound follows from Mb /gb ≤ Cb. Finally, on a fixed interior rectangle, the
zero-extension convolution gb differs in each derivative up to order six from the convolution with a smooth
                             2
extension of f by O(e−c/b ). The latter admits the ordinary heat-kernel expansion, so all derivatives of sb
used below are uniformly bounded.
Lemma C.2 (Approximation by k-nearest-neighbor sharpening). Under (A1)–(A5), define the full-data
sharpened estimator by
                                           n
                              all       1 ∑︂
                                              Kh x − Xi − dˆ︁all (Xi ) .
                                                (︁                    )︁
                           fˆ︁S,h (x) =
                                        n i=1
For every fixed A > 0, there is an event Tn,A such that
                          c
                      Pr(Tn,A ) = O(n−A ),        max ∥dˆ︁i,k − dˆ︁all (Xi )∥ ≤ n−A         on Tn,A .       (C.4)
                                                 1≤i≤n

                           S            all
Moreover, with ∆n (x) = fˆ︁h,k (x) − fˆ︁S,h (x), for every fixed interior rectangle D ⋐ int(W ),

                                                   sup E |∆n (x)|2 = O(n−A ),                               (C.5)
                                                      x∈D
                                                   ∫︂
                                           2
                                    E ∥∆n ∥2,D = E    |∆n (x)|2 dx = O(n−A ).                               (C.6)
                                                      D

Thus the two estimators are arbitrarily close at polynomial rates in pointwise and integrated mean-square
difference.
Proof. Fix A > 0 and choose B > A+2. We construct an event on which the maximal displacement difference
is at most n−B and whose complement has probability O(n−B ). The stronger exponent B will absorb the
bandwidth factors in the mean-square bounds.
   Step√1: All observations within a Gaussian-tail radius are retained. Choose a fixed L > 2B + 2 and set
rn = b L log n. By (A5) and k ≤ n, we have b2 log n → 0, hence rn → 0. For each i, put
                                                ∑︂
                                     Ni (rn ) =    1{∥Xj − Xi ∥ < rn }.
                                                  j̸=i

Conditional on Xi = y, the count is binomial with mean

                      µi (y) = (n − 1) Pr{∥X − y∥ < rn } ≤ Cnrn2 = Cnb2 L log n = o(k),

uniformly in y ∈ W , by (A3) and (A5). For all sufficiently large n, the binomial Chernoff bound yields
                                                                                    )︃k
                                                                    eCnb2 L log n
                                                               (︃
                           sup Pr{Ni (rn ) ≥ k | Xi = y} ≤                                ≤ 2−k .
                          y∈W                                            k
                                    Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                       26


By (A4)–(A5), nb2 → ∞ and k/(nb2 log n) → ∞, so k/ log n → ∞. A union bound therefore shows that the
event
                          n
                         ⋂︂
                    Rn =    {Ni (rn ) < k} satisfies Pr(Rnc ) ≤ n2−k = O(n−B ).
                                i=1

On Rn , every index j with ∥Xj − Xi ∥ < rn belongs to Nk (i); this includes i by the definition of the
neighborhood.
   Step 2: The omitted Gaussian-weighted sums are negligible. Define the full-data and truncated sums using
the same normalization,
                           n
                      1 ∑︂                                           1    ∑︂
               Di =         Kb (Xi − Xj ),                  Di,k =                  Kb (Xi − Xj ),
                      n j=1                                          n
                                                                         j∈Nk (i)
                           n
                      1 ∑︂                                           1    ∑︂
               Mi =         (Xj − Xi )Kb (Xi − Xj ),       Mi,k =               (Xj − Xi )Kb (Xi − Xj ).
                      n j=1                                          n
                                                                         j∈Nk (i)

Write RW = diam(W ). Every omitted index has ∥Xj − Xi ∥ ≥ rn on Rn , so the Gaussian-tail bound gives,
simultaneously for all i,
                                                       2     2
                          0 ≤ Di − Di,k ≤ (2πb2 )−1 e−rn /(2b ) = Cb−2 n−L/2 ,
                                                                                                (C.7)
                           ∥Mi − Mi,k ∥ ≤ RW (Di − Di,k ) ≤ CRW b−2 n−L/2 .
Let Gn,B be the event of Lemma C.1, so that Pr(Gcn,B ) = O(n−B ) and Di = gˆ︁b (Xi ) ≥ c0 . Assumption (A4)
implies b−2 = O(n1/4 ), and our choice of L ensures that b−2 n−L/2 = o(1). Consequently, on Rn ∩ Gn,B , for
all sufficiently large n,
                                     Di,k ≥ c0 /2,    ∥Mi ∥ ≤ RW Di .
Using the identity
                                      Mi,k   Mi   Mi,k − Mi   Mi (Di − Di,k )
                                           −    =           +                 ,
                                      Di,k   Di     Di,k          Di Di,k
we obtain
                                      max ∥dˆ︁i,k − dˆ︁all (Xi )∥ ≤ Cb−2 n−L/2 ≤ n−B
                                          i

for all sufficiently large n. Thus EB := Rn ∩ Gn,B satisfies
                              c
                          Pr(EB ) = O(n−B ),         max ∥dˆ︁i,k − dˆ︁all (Xi )∥ ≤ n−B      on EB .
                                                       i

Taking Tn,A = EB proves (C.4).
   Step 3: Pointwise and integrated mean-square differences. For the bivariate Gaussian kernel, scaling and
the mean-value theorem give

                                      ∥∇Kh ∥∞ ≤ Ch−3 ,        ∥∇Kh ∥2,R2 ≤ Ch−2 ,

and hence, for arbitrary u, v ∈ R2 ,

                                    sup |Kh (x − u) − Kh (x − v)| ≤ Ch−3 ∥u − v∥,
                                      x
                                    ∥Kh (· − u) − Kh (· − v)∥2,R2 ≤ Ch−2 ∥u − v∥.

Applying these inequalities term by term to the two estimators, on EB we have

                               sup |∆n (x)| ≤ Ch−3 n−B ,         ∥∆n ∥2,D ≤ Ch−2 n−B .
                                x

On the complementary event, both estimators remain averages of nonnegative translated Gaussian kernels.
Thus, deterministically,

                     sup |∆n (x)| ≤ 2∥Kh ∥∞ ≤ Ch−2 ,            ∥∆n ∥2,D ≤ 2∥Kh ∥2,R2 ≤ Ch−1 .
                      x
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                           27

                                    c
Splitting expectations over EB and EB gives

                                   sup E |∆n (x)|2 ≤ C h−6 n−2B + h−4 n−B ,
                                                      (︁                 )︁
                                   x∈D                                                                   (C.8)
                                       E ∥∆n ∥22,D ≤ C h−4 n−2B + h−2 n−B .
                                                      (︁                 )︁


Finally, (A4) implies h−q = O(nq/8 ) for each fixed q > 0. Thus the right-hand sides in (C.8) are bounded by
C(n3/4−2B +n1/2−B ) and C(n1/2−2B +n1/4−B ), respectively. Since B > A+2, both are O(n−A ), establishing
(C.5) and (C.6).


Appendix D: Population sharpening transformation and fourth-order bias

We first analyze an idealized (oracle) sharpening transformation based on the unknown population Gaussian-
smoothed density gb . Because this population-based transformation is deterministic, the transformed obser-
vations remain independent under (A1). This allows us to establish the fourth-order bias expansion and
variance bound without the additional dependence introduced by estimating the sharpening map. Appendix
E then accounts for this dependence in the empirical sharpening estimator. With t = b2 and sb = ∇ log gb ,
define
                                                                   n
                                                                1 ∑︂
                           Tb (y) = y + tsb (y),   fˆ︁hor (x) =       Kh {x − Tb (Xi )}.              (D.1)
                                                                n i=1
To control boundary effects in the theoretical analysis, let D be a fixed closed rectangle contained in the
interior of W . Choose open rectangles U0 and U1 such that

                                               D ⋐ U0 ⋐ U1 ⋐ int(W ),

where ⋐ denotes compact containment.
Lemma D.1 (Oracle pointwise expansion and variance). Under (A1)–(A4), uniformly for x ∈ D,

                                       E fˆ︁hor (x) = f (x) + h4 Bf (x) + O(h6 ),                        (D.2)
                                    Var{fˆ︁or (x)} ≤ C/(nh2 ),
                                           h                                                             (D.3)

with Bf in (B.4).
Proof. Put t = b2 = h2 /2 and fix nested convex rectangles D ⋐ U0 ⋐ U1 ⋐ int(W ). Extend f to a
compactly supported C 8 function agreeing with it near U 1 . Gaussian tails make the difference between the
corresponding convolutions, with any of the derivatives used below, O(e−c/t ) on U1 . The Gaussian heat
expansion consequently gives
                                  2
                ⃦                       ⃦                    ⃦               ⃦
                ⃦gb − f − t ∆f − t ∆2 f ⃦            3                 t
                                                                                      ≤ Ct2 .
                ⃦                       ⃦                    ⃦               ⃦
                                                 ≤ Ct ,      ⃦gb − f − ∆f ⃦
                ⃦         2       8     ⃦ 2
                                         C (U1 )
                                                             ⃦         2     ⃦ 4
                                                                              C (U1 )


For u = ∇ log f and v = 12 ∇(∆f /f ), positivity of f and (A3) therefore imply

                    Tb (y) = y + tu(y) + t2 v(y) + OC 3 (U1 ) (t3 ),   ∥DTb − I∥C 0 (U1 ) ≤ Ct.          (D.4)

Here OC j (U ) (tq ) means a uniform O(tq ) bound on all spatial derivatives through order j on U . Convexity
and ∥DTb − I∥ < 1/2 imply injectivity on U1 . Because supU1 ∥Tb − id∥ = O(t) and U 0 ⊂ U1 , the contraction
y ↦→ z − {Tb (y) − y} on a fixed ball around each z ∈ U 0 provides an inverse St on a neighborhood of U 0 .
The inverse-function derivative identities and (A3) give ∥St ∥C 4 ≤ C there. With w = Du u − v, substitution
     (2)                                                 (2)
of St (z) = z − tu(z) + t2 w(z) into (D.4) yields ∥Tb ◦ St − id∥C 3 (U0 ) ≤ Ct3 . Composing with St , and using
                4
its uniform C bound, proves

                           St (z) = z − tu(z) + t2 {Du(z)u(z) − v(z)} + OC 3 (U0 ) (t3 ).                (D.5)
                                    Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                               28


   By Lemma C.1, supy∈W ∥Tb (y) − y∥ ≤ Cb; hence, for sufficiently small b, every preimage in W of a point
in U0 lies in U1 . The density pb of Tb (X1 ) thus satisfies pb (z) = f {St (z)} det DSt (z) on U0 . From (D.5),
Taylor expansion in C 2 (U0 ) gives

                               f (St ) = f − t∇f T u + t2 {∇f T w + 21 uT D2 f u} + OC 2 (t3 ),
                            det DSt = 1 − t div u + t2 {div w + det Du} + OC 2 (t3 ).

The determinant identity uses dimension two; both remainders are uniform by the C 3 inverse expansion and
(A3). Multiplying and collecting derivatives yields
                                      ⎧                                     ⎫
                                                           2
                                      ⎨               1  ∑︂                 ⎬
              pb = f − t div(f u) + t2 − div(f v) +           ∂ij (f ui uj ) + OC 2 (U0 ) (t3 )
                                      ⎩               2 i,j=1               ⎭
                                  ⎡                                                     ⎤
                                                                   2
                               t2 ⎣
                                                {︃         }︃ ∑︂           {︃        }︃
                                                   ∆f                         f i fj
                 = f − t∆f +       −∆2 f + div        ∇f +            ∂ij               ⎦ + OC 2 (U0 ) (t3 ).
                                2                   f           i,j=1
                                                                                f

In the first line the coefficient identity follows directly from w = Du u − v; equivalently, it follows by testing
the pushforward against a smooth compactly supported function and integrating by parts.
                                                                          2
   For x ∈ D, the contribution to (Kh ∗ pb )(x) from U0c is O(h−2 e−c/h ). Gaussian convolution of the local
expansion, using t = h2 /2 and the bounded derivatives ensured by (A3), gives

                                                h2          h4              th2 2
               (Kh ∗ pb )(x) = f (x) − t∆f (x) + ∆f (x) + ∆2 f (x) −             ∆ f (x)
                                      ⎡          2           8               2      ⎤
                                                                  2
                                   t2 ⎣
                                                   {︃      }︃ ∑︂         {︃      }︃
                                                      ∆f                    f  f
                                                                             i j ⎦
                               +       −∆2 f + div       ∇f +        ∂ij              (x) + O(h6 ).
                                   2                   f       i,j=1
                                                                              f

The h2 terms cancel, and the h4 coefficient is precisely Bf in (B.4), proving (D.2) since (Kh ∗pb )(x) = E fˆ︁hor (x).
Finally, ∥Tb (y) − y∥ ≤ Cb and Gaussian tail bounds imply E Kh {x − Tb (X1 )}2 ≤ Ch−2 uniformly on D. The
oracle summands are independent, proving (D.3).


Appendix E: The common empirical pilot and a two-index V-statistic

This section accounts for the additional randomness and dependence caused by estimating the sharpening
map from the same observations used in the final kernel estimator. Lemma E.1 controls the empirical score
error while accounting for each observation’s contribution to its own pilot estimate; Lemma E.2 bounds the
leading two-index V-statistic dependence term; and Lemma E.3 controls the remaining Taylor and ratio
errors. Together they connect the oracle calculation of Appendix D to the empirical full-data estimator used
in Appendix F.
   Define the centered score kernel
                                 ∇Kb (y − z) − sb (y)Kb (y − z)
                   qb (y, z) =                                  ,        EZ qb (y, Z) = 0      (y ∈ W ),        (E.1)
                                             gb (y)

where Z ∼ f . For each i, define δi = sˆ︁b (Xi ) − sb (Xi ); all Gaussian pilot denominators are strictly positive.
The conditional moment bounds below are needed only for Xi ∈ U1 .
  Let a smooth cutoff function χ ∈ Cc∞ (U1 ) satisfying χ = 1 on U0 and 0 ≤ χ ≤ 1.
Lemma E.1 (Conditional moment bounds for score estimation errors). Under (A1)–(A4), the following
decomposition of the empirical score error is
                             n                                                            n
                          1 ∑︂                                  gˆ︁b (Xi ) − gb (Xi ) 1 ∑︂
                   δi =         qb (Xi , Xj ) + ri ,   ri = −                        ·       qb (Xi , Xj ).     (E.2)
                          n j=1                                        gˆ︁b (Xi )      n j=1
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                 29


For any fixed A > 0, let 1Gn,A denote the indicator of the high-probability event Gn,A from Lemma C.1: it
equals 1 when this event occurs and 0 otherwise. On Gn,A , the empirical pilot gˆ︁b is bounded away from zero
on W . Uniformly for y ∈ U1 , conditional on Xi = y, the following moment bounds hold:
                                                    C                                      C
                      E[∥δi ∥4 1Gn,A | Xi = y] ≤         ,   E[∥ri ∥2 1Gn,A | Xi = y] ≤         .               (E.3)
                                                   n2 b8                                  n2 b6
Proof. Abbreviate g = gb (y), s = sb (y), gˆ︁ = gˆ︁b (y) and Q = n−1 j qb (y, Xj ). Direct algebra gives sˆ︁b (y)−s =
                                                                       ∑︁
(g/ˆ︁
    g)Q, which yields (E.2). Uniformly on U1 , g is bounded below and s is bounded. Gaussian changes of
variables give
                                E ∥qb (y, Z)∥2 ≤ Cb−4 ,        E ∥qb (y, Z)∥4 ≤ Cb−10 ,
                                                                                                                 (E.4)
                                E Kb (y − Z)2 ≤ Cb−2 ,          E Kb (y − Z)4 ≤ Cb−6 .
Conditional on Xi = y, write Q = n−1 qb (y, y) + n−1 j̸=i qb (y, Xj ). By (A1), the j ̸= i terms are
                                                                  ∑︁
conditionally independent and centered. The first term corresponds to the observation Xi contributing
to its own pilot estimate; once Xi = y is fixed, this self-observation term is deterministic and satisfies
∥qb (y, y)∥ = ∥sb (y)∥Kb (0)/gb (y) ≤ Cb−2 , since ∇Kb (0) = 0. Expanding fourth moments (or applying Rosen-
thal’s inequality coordinatewise) yields
                                                       (︃                      )︃
                                    4                      1       1        1        C
                            E[∥Q∥ | Xi = y] ≤ C            2 8
                                                               + 3 10 + 4 8 ≤ 2 8 ,                              (E.5)
                                                          n b    n b       n b     n b

using nb2 → ∞. Likewise, putting Z = gˆ︁b (y) − gb (y) and retaining the self-observation {Kb (0) − gb (y)}/n,
E(|Z|4 | Xi = y) ≤ C/(n2 b4 ). On Gn,A , gˆ︁ ≥ c0 , so ∥δi ∥ ≤ C∥Q∥ and ∥ri ∥ ≤ C|Z|∥Q∥. Hölder’s inequality,
(E.5), and the fourth moment of Z prove (E.3).
   Let Y ∼ f be an independent draw. For x ∈ D and y, z ∈ W , define

                      Ah (x; y, z) = −t χ(y)∇Kh {x − Tb (y)}T qb (y, z),                                        (E.6)
                                          n
                                      1 ∑︂
                           Vn (x) = 2        Ah (x; Xi , Xj ),  Gh (x, z) = EY Ah (x; Y, z).                    (E.7)
                                     n i,j=1

Lemma E.2 (Pointwise Hoeffding bounds for the dependence term). Under (A1)–(A4), uniformly in x ∈ D,
                                     (︃             )︃
                                         1      1                        C
                       E Vn (x)2 ≤ C        +          ,  | E Vn (x)| ≤     .                  (E.8)
                                        nh2   n2 h4                     nh2

The same bounds hold for the integrated squared norm and ∥ E Vn ∥2,D , respectively, with changed constants.
Proof. Fix x ∈ D and abbreviate A(y, z) = Ah (x; y, z). By (E.1), EZ A(y, Z) = 0 for every y ∈ W : outside
supp χ, the kernel A vanishes. Hence E A(X1 , X2 ) = 0. Put a(y) = χ(y)f (y)/gb (y) and G(z) = EY A(Y, z).
Integration by parts in y is legitimate without boundary terms because a has compact support in U1 ; it
yields                              ∫︂
                          G(z) = t divy [a(y)∇Kh {x − Tb (y)}]Kb (y − z) dy
                                       ∫︂                                                            (E.9)
                                   + t a(y)∇Kh {x − Tb (y)}T sb (y)Kb (y − z) dy.

All derivatives of a and Tb that appear here are bounded on the fixed support of χ, and ∥Tb (y) − y∥ ≤ Cb.
                                      2  2                              2 2
The bounds ∥∇Kh (v)∥ ≤ Ch−3 e−c∥v∥ /h and ∥D2 Kh (v)∥ ≤ Ch−4 e−c∥v∥ /h imply
                                         ∫︂
                                                    2 2                        ′     2  2
                 |G(z)| ≤ Ct(h + h ) e−c∥x−y∥ /h Kb (y − z) dy ≤ Ch−2 e−c ∥x−z∥ /h .
                               −4    −3


                                                                  √
The last inequality follows from Gaussian convolution with b = h/ 2. As f ≤ Cf ,
                                             ∫︂
                                                     ′     2  2
                            E G(X1 )2 ≤ Ch−4     e−2c ∥x−z∥ /h f (z) dz ≤ Ch−2 .                               (E.10)
                                                    W
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                             30


Likewise, conditional on X1 = y, (E.4) gives
                                                      ∫︂
                        E A(X1 , X2 )2 ≤ Ct2 b−4         χ(y)2 ∥∇Kh {x − Tb (y)}∥2 f (y) dy
                                                      W
                                                         ∫︂                                               (E.11)
                                                                    2  2
                                                 2 −4 −6
                                             ≤ Ct b h       e−c∥x−y∥ /h dy ≤ Ch−4 .

The diagonal obeys the same estimate: since qb (y, y) = −sb (y)Kb (0)/gb (y) on supp χ,

                               E A(X1 , X1 )2 ≤ Ch−4 ,             | E A(X1 , X1 )| ≤ Ch−2 .

We now give an explicit first-projection (Hoeffding) decomposition. Since E G(X1 ) = 0, define

                     H(y, z) = A(y, z) − G(z),             EZ H(y, Z) = 0,              EY H(Y, z) = 0.

The first equality of conditional expectations uses EZ A(y, Z) = E G(Z) = 0, and the second uses the
definition of G. For the off-diagonal sum,
                                                                   n
                               1 ∑︂               n − 1 ∑︂          1 ∑︂
                      Vn◦ :=     2
                                    A(Xi , Xj ) =    2
                                                           G(Xj ) + 2    H(Xi , Xj ).                     (E.12)
                               n                   n j=1           n
                                  i̸=j                                                  i̸=j

The first term has mean zero and second moment at most E G(X1 )2 /n. The kernel H is degenerate in both
arguments. Accordingly, the expectation of H(Xi , Xj )H(Xℓ , Xm ) vanishes when the ordered pairs (i, j) and
(ℓ, m) have disjoint indices or share exactly one index: condition on the shared observation and integrate out
the two unshared independent observations. For i ̸= j, the only possibly nonzero cases are therefore (i, j) =
(ℓ, m) and (i, j) = (m, ℓ). By Cauchy–Schwarz and E H(X1 , X2 )2 ≤ 2 E A(X1 , X2 )2 + 2 E G(X1 )2 ≤ Ch−4 ,
                           ⎧                      ⎫2
                           ⎨ 1 ∑︂                 ⎬    2n(n − 1)                  C
                         E          H(X  i , Xj )    ≤           E H(X1 , X2 )2 ≤ 2 4 .
                           ⎩ n2                   ⎭       n4                     n h
                                 i̸=j

It follows from (u + v)2 ≤ 2(u2 + v 2 ) that
                                                             (︃                )︃
                                                                   1     1
                                              E(Vn◦ )2 ≤ C           2
                                                                       + 2 4        .
                                                                  nh    n h

For the diagonal term Vn△ = n−2
                                        ∑︁
                                         i A(Xi , Xi ), Jensen’s inequality (without assuming independence from
Vn◦ ) gives
                                     1                    C                     C
                          E(Vn△ )2 ≤   2
                                         E A(X1 , X1 )2 ≤ 2 4 ,    | E Vn△ | ≤     .
                                     n                   n h                   nh2
Since Vn = Vn◦ + Vn△ and E Vn◦ = 0, the two bounds in (E.8) follow. Finally, Tonelli’s theorem integrates the
pointwise second-moment bound over the fixed rectangle D; the mean bound likewise yields ∥ E Vn ∥2,D ≤
CD /(nh2 ).
Lemma E.3 (Taylor and ratio remainders). Assume (A1)–(A4) and h2 log n → 0. For every x ∈ D,
                                    all
                                 fˆ︁S,h (x) = fˆ︁hor (x) + Vn (x) + E1,n (x) + E2,n (x),                  (E.13)

where E1,n is the linear score-ratio remainder and E2,n contains both the quadratic kernel Taylor remainder
and the localization remainder, as defined below. For each fixed M > 0 and ℓ = 1, 2,
                                                         ∫︂
                                    CM                                       CM,D
               sup E |Eℓ,n (x)|2 ≤ 2 6 + o(n−M ),      E     |Eℓ,n (x)|2 dx ≤ 2 6 + o(n−M ).         (E.14)
               x∈D                 n h                     D                 n h
Proof. Fix D ⋐ U0 ⋐ U1 ⋐ int(W ) and χ ∈ Cc∞ (U1 ) with 0 ≤ χ ≤ 1 and χ = 1 on U0 . Write di = tˆ︁
                                                                                                sb (Xi ),
d◦i = tsb (Xi ), and δi = sˆ︁b (Xi ) − sb (Xi ). Define
                                  n
                               1 ∑︂
                                     [1 − χ(Xi )] Kh (x − Xi − di ) − Kh (x − Xi − d◦i ) .
                                                 {︁                                     }︁
                      Rn (x) =
                               n i=1
                                 Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                            31


Taylor’s formula, together with δi = n−1 j qb (Xi , Xj ) + ri from Lemma E.1, gives the exact identity (E.13),
                                           ∑︁
where
                             t ∑︂
                E1,n (x) = −       χ(Xi )∇Kh {x − Tb (Xi )}T ri ,
                             n i
                                         ∫︂ 1
                           t2 ∑︂
                E2,n (x) =        χ(Xi )      (1 − v)δiT D2 Kh {x − Tb (Xi ) − vtδi }δi dv + Rn (x).
                           n i             0

Fix M > 0, choose B > M + 2, and let G =        √ Gn,B be the event in Lemma C.1. On G, uniformly for
y ∈ W , ∥tˆ︁
          sb (y)∥ + ∥tsb (y)∥ ≤ Cb. Since b = h/ 2, the Gaussian derivative estimates imply, with Qh (w) =
exp{−c∥w∥2 /h2 },
                                    ∥∇Kh {x − Tb (y)}∥ ≤ Ch−3 Qh (x − y),
                               sup ∥D2 Kh {x − Tb (y) − vtδi }∥ ≤ Ch−4 Qh (x − y)
                              0≤v≤1

when y = Xi ∈ supp χ, uniformly for x ∈ D. Moreover, supx∈D U1 Qh (x−y)2 dy ≤ Ch2 . Using |n−1 i ai |2 ≤
                                                           ∫︁                                 ∑︁

n−1 i |ai |2 and the conditional moment bounds of Lemma E.1, we obtain, uniformly for x ∈ D,
   ∑︁

                                                                                      C
                                      E{|E1,n (x)|2 1G } ≤ Ct2 h−6 h2 (n2 b6 )−1 ≤           ,
                                                                                     n2 h6
                                                                                      C
                            E{|E2,n (x) − Rn (x)|2 1G } ≤ Ct4 h−8 h2 (n2 b8 )−1 ≤            .
                                                                                     n2 h6
Because dist(D, W \ U0 ) > 0 and 1 − χ vanishes on U0 , on G,
                                                                        2
                                            sup |Rn (x)| ≤ Ch−2 e−c/h .
                                            x∈D

                                                       2
The condition h2 log n → 0 ensures that h−4 e−2c/h = o(n−M ) for every fixed M > 0. Consequently,

                                                                  C
                                      sup E{|E2,n (x)|2 1G } ≤         + o(n−M ).
                                     x∈D                         n2 h6

It remains to control Gc . Let L = diam(W ). Since the empirical and population shifts are Gaussian-
weighted averages of vectors in W − y, ∥tˆ︁ sb (y)∥, ∥tsb (y)∥ ≤ L for every sample and y ∈ W . Thus ∥δi ∥ ≤
2L/t ≤ Cb−2 . The deterministic bounds inf W gb ≥ c0 > 0 and supW ∥sb ∥ ≤ Cb−1 , from Lemma C.1, give
supy,z∈W ∥qb (y, z)∥ ≤ Cb−3 ; hence ∥ri ∥ ≤ Cb−3 by the exact score decomposition. Using the global Gaussian
derivative and kernel envelopes in the formulas above gives

                               sup |E1,n (x)| ≤ Ch−4 ,       sup |E2,n (x)| ≤ Ch−4
                               x∈D                           x∈D

on every sample outcome. Therefore, for ℓ = 1, 2,

                       sup E{|Eℓ,n (x)|2 1Gc } ≤ Ch−8 Pr(Gc ) = O(h−8 n−B ) = o(n−M ),
                      x∈D

since (A4) implies h−8 = O(n) and B > M + 2. Combining the two events proves the pointwise bound in
(E.14); its integrated version follows from Tonelli’s theorem and |D| < ∞.

Appendix F: Proofs of the main assertions

                                                                                     all
Proof of Theorem B.1. We first establish the bias, variance, and MISE bounds for fˆ︁S,h  . Its representation in
terms of the empirical score facilitates the analysis through Lemmas D.1, 5.2, and 5.3. We then use Lemma
C.2 to transfer these results to NSKIE.
   Bias expansion (B.1). Taking expectations in the decomposition (E.13) from Lemma E.3, the oracle
expansion (D.2) in Lemma D.1 gives E fˆ︁hor (x) = f (x) + h4 Bf (x) + O(h6 ) uniformly on D. By Lemma E.2,
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                            32


| E Vn (x)| ≤ C/(nh2 ), while Cauchy–Schwarz and Lemma E.3 imply | E Eℓ,n (x)| ≤ C/(nh3 ) + o(n−M ) for
ℓ = 1, 2, with the exceptional-event exponent chosen sufficiently large. Thus
                                                            (︃                )︃
                                                                    1      1
                             all                4              6
                    sup | E fS,h (x) − f (x) − h Bf (x)| ≤ C h +
                            ˆ︁                                         +         + o(n−M ).      (F.1)
                    x∈D                                           nh2     nh3

Under (A4), h → 0 and nh8 / log n → ∞. In particular, nh6 → ∞ and nh7 → ∞, so every term on the
right-hand side is o(h4 ). This proves the full-data version of (B.1).
   Variance bound (B.2). Centering the four terms in (E.13) and using the squared-sum inequality, we obtain
                                                                                2
                                                                               ∑︂
                              all
                       Var{fˆ︁S,h (x)} ≤ 4 Var{fˆ︁hor (x)} + C E Vn (x)2 + C         E Eℓ,n (x)2 .
                                                                               ℓ=1

The oracle variance bound (D.3) of Lemma D.1, the two-index V-statistic bound (E.8) of Lemma E.2, and
the remainder bound (E.14) of Lemma E.3 therefore give, uniformly for x ∈ D,
                                               {︃             }︃
                                                   1      1
                                  all
                                                                 = O (nh2 )−1 ,
                                                                    (︁       )︁
                           Var{fˆ︁S,h (x)} ≤ C       2
                                                       +  2 6
                                                  nh     n h

since (n2 h6 )−1 /(nh2 )−1 = (nh4 )−1 → 0 under (A4). This proves the full-data version of (B.2).
   MISE upper bound (B.3). By the decomposition (E.13), the oracle bias and variance bounds of Lemma
D.1, and the second-moment bounds of Lemmas E.2 and 5.3, the inequality (a+b+c+d)2 ≤ 4(a2 +b2 +c2 +d2 )
gives, uniformly on D,
                                                     (︃                          )︃
                                 all            2       8    1      1        1
                             E{fS,h (x) − f (x)} ≤ C h +
                                ˆ︁                              + 2 4+ 2 6                        (F.2)
                                                            nh2    n h      n h
                                                     (︃                 )︃
                                                             1      1
                                                  ≤ C h8 +      + 2 6 .                           (F.3)
                                                            nh2    n h
Tonelli’s theorem and the fixed finite area of D give
                                    ∫︂                             (︃            )︃
                             all           all             2          8  1    1
                   MISED (fS,h ) =
                            ˆ︁          E{fS,h (x) − f (x)} dx ≤ CD h +
                                          ˆ︁                                + 2 6 .
                                      D                                 nh2  n h

This establishes the full-data version of (B.3).
                                        S           all
   Transfer to NSKIE. Set ∆n (x) = fˆ︁h,k  (x) − fˆ︁S,h (x). Under (A1)–(A5), Lemma C.2 establishes, for each
fixed M > 0, a sufficiently strong nearest-neighbor approximation such that

                            sup E |∆n (x)|2 = o(n−M ),         E ∥∆n ∥22,D = o(n−M ).
                            x∈D

By Cauchy–Schwarz, supx∈D | E ∆n (x)| ≤ {supx∈D E |∆n (x)|2 }1/2 ; thus the approximation does not affect
the h4 bias coefficient. Likewise, the inequalities
                                       S                   all
                                Var{fˆ︁h,k (x)} ≤ 2 Var{fˆ︁S,h (x)} + 2 E |∆n (x)|2 ,
                                          S                   all
                                MISED (fˆ︁h,k ) ≤ 2 MISED (fˆ︁S,h ) + 2 E ∥∆n ∥22,D
                                                                                                S
transfer the corresponding variance and MISE bounds. Hence (B.1), (B.2), and (B.3) hold for fˆ︁h,k .
   Fourth-order bias coefficient (B.4). The explicit formula for Bf was derived in Lemma D.1, by expanding
the density under the population sharpening transformation and then applying Gaussian convolution. This
completes the proof.
Proof of Corollary B.1. For the classical Gaussian KDE expansion, for x ∈ D the Gaussian convolution
expansion is E fˆ︁aK (x)−f (x)∫︁= (a2 /2)∆f (x)+O(a4 ) uniformly. Independence gives Var{fˆ︁aK (x)} = n−1 {(Ka2 ∗
f )(x) − (Ka ∗ f )(x)2 }, and R2 Ka (v)2 dv = (4πa2 )−1 . Integrating over D establishes (B.6). Under (B.5), the
coefficients of a4 and (na2 )−1 are strictly positive. Balancing these terms yields a∗ ≍ n−1/6 and rate n−2/3 .
Theorem B.1 supplies the numerator O(n−4/5 ), giving (B.7).
                               Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                             33


Appendix G: Computational efficiency of NSKIE

We compare the computational cost of NSKIE with direct full-data Gaussian sharpening, following the data-
sharpening framework of Choi and Hall (1999). The comparison concerns the cost of constructing the n
sharpened observations; evaluation of the final KDE is considered separately.
                               all
   The full-data estimator fˆ︁S,h  uses all n observations to compute each sharpening displacement, requiring
     2
Θ(n ) kernel interactions under direct all-pairs computation. NSKIE uses only the k nearest neighbors. The
following result accounts for the cost of identifying these neighbors exactly.
   Let TNS (n, k) denote the number of elementary operations required to construct the n sharpened observa-
tions using the exact grid-based NSKIE algorithm described below, and let Tall (n) denote the corresponding
cost of direct all-pairs full-data Gaussian sharpening. Both costs are measured under a unit-cost arithmetic
and comparison model in which distance, kernel-weight, coordinate, and cell-index calculations take con-
stant time; exact selection of the k nearest candidates is performed in linear time. The comparison is for the
sharpening stage, before evaluation of the final KDE.
Theorem G.1 (Computational complexity of NSKIE). Under (A1)–(A3), suppose
                                             k                 k
                                                 → ∞,            → 0.                                   (G.1)
                                           log n               n
There exists an exact implementation of NSKIE using O(n) auxiliary storage whose expected sharpening
complexity satisfies
                                    E TNS (n, k) = O(n log n + nk).                            (G.2)
By comparison, direct full-data Gaussian sharpening requires
                                              Tall (n) = Θ(n2 ).                                        (G.3)
Consequently,                                          (︃              )︃
                                     E TNS (n, k)           log n k
                                                  =O             +          → 0.                        (G.4)
                                       Tall (n)               n    n
Proof. √︁
        Let cf and Cf be√︁    the density bounds in (A3). Partition W into square grid cells of side length
rn = A k/n, where A ≥ 16/(πcf ) is fixed. Sorting observations by cell index takes O(n log n) operations
and O(n) auxiliary storage. The grid can be stored as an indexed list of occupied cells, avoiding allocation
of a dense array.
   For each Xi , retrieve the observations in its cell and the eight adjacent cells. The expected number of
candidates, conditional on Xi = x, is at most 1 + 9Cf (n − 1)rn2 = O(k) uniformly in x ∈ W . Moreover,
because rn → 0 and a radius-rn disk centered at any x ∈ W has intersection with W of area at least πrn2 /4,
uniformly for x ∈ W ,
                                                                  πcf rn2   4k
                                    Pr{∥Xj − x∥ < rn | Xi = x} ≥          ≥
                                                                    4       n
for j ̸= i and all sufficiently large n. Thus, conditional on Xi = x, the number of other observations within
distance rn is binomial with mean at least 3k. A Chernoff bound gives
                                    sup Pr{Mi < k − 1 | Xi = x} ≤ e−ck
                                    x∈W

for some c > 0.
   Whenever Mi ≥ k − 1, all the required neighbors lie among the retrieved candidates and can be selected
in O(k) expected work (and O(Ni ) worst-case work for Ni candidates) using linear-time order-statistic
selection followed by a scan, including deterministic tie-breaking. Otherwise, a full scan and linear-time
selection among all n observations are performed. Including Xi explicitly, this procedure returns the exact
k nearest neighbors on every sample outcome.
   The expected work per observation is therefore O(k +ne−ck ). Summing over all observations and including
preprocessing gives
                                 E TNS (n, k) ≤ C{n log n + nk + n2 e−ck }.
Since k/ log n → ∞, the last term is o(n), proving (G.2). Direct full-data sharpening evaluates n Gaussian-
weighted interactions for each of the n observations, giving (G.3). Equation (G.4) follows immediately.
                                Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                           34


Remark (Sharpening cost versus total cost). Theorem G.1 counts the construction of the sharpened ob-
servations. If the resulting Gaussian KDE is evaluated by direct summation at m locations, that common
second stage requires Θ(nm) further kernel evaluations for both NSKIE and full-data sharpening. Thus the
expected complete cost of NSKIE is O(n log n + nk + nm), compared with Θ(n2 + nm) for direct full-data
sharpening and evaluation. In particular, the ratio of these total costs tends to zero when k = o(n) and
m = o(n) under the hypotheses of the theorem; for m ≍ n, direct evaluation remains quadratic for both
methods.
Remark (Fixed-fraction neighborhoods). If k = ⌈cn⌉ for a fixed 0 < c < 1, then (A5) holds whenever
h2 log n → 0. In particular, for h ≍ n−1/10 , NSKIE retains the O(n−4/5 ) MISE bound and the statistical
equivalence to full-data sharpening established by Lemma C.2. However, the nk Gaussian-weighted interac-
tions require Θ(n2 ) operations under direct summation. Thus, a fixed-fraction neighborhood can reduce the
number of kernel interactions but does not improve the quadratic asymptotic complexity of direct full-data
sharpening.

Appendix H: Evaluation-point correction and exact scope

We show that an evaluation-point boundary correction preserves the interior asymptotic properties of NSKIE.
The correction is applied only to the final density estimate, leaving the sharpening displacements unchanged.
  Let Φ denote the standard normal cumulative distribution function. Define
                                                          2 {︃ (︃          )︃   (︂ x )︂}︃
                                                                   Lj − xj
                                 ∫︂
                                                                                    j
                                                         ∏︂
                        eh (x) =     Kh (x − y) dy =          Φ               −Φ −        ,
                                   W                     j=1
                                                                       h           h
                                                                                                        (H.1)
                                                             fˆ︁S (x)
                                                 V             h,k
                                              fˆ︁S,h,k (x) =          .
                                                               eh (x)

Fix D ⋐ int(W ) and let δD = dist(D, ∂W ) > 0. Gaussian tail bounds imply

                                                                   δ2
                                                                (︃    )︃
                                ηh := sup |eh (x)−1 − 1| ≤ C exp − D2
                                      x∈D                          2h

for sufficiently small h. In particular, ηh = o(hm ) for every fixed m > 0.
   Since f and Bf are bounded on D, Theorem B.1 gives
                                  V
                       sup | E fˆ︁S,h,k (x) − f (x) − h4 Bf (x)|
                       x∈D
                                                 S
                          ≤ (1 + ηh ) sup | E fˆ︁h,k (x) − f (x) − h4 Bf (x)| + Cηh = o(h4 ).
                                      x∈D

Moreover, since eh (x) is deterministic,
                                           V
                                    Var{fˆ︁S,h,k (x)} = eh (x)−2 Var{fˆ︁h,k
                                                                        S
                                                                            (x)},

so the uniform variance bound remains O((nh2 )−1 ).
   Finally, using
                                   V
                                fˆ︁S,h,k − f = e−1 ˆ︁S            −1
                                                h (fh,k − f ) + (eh − 1)f

and the squared-sum inequality yields
                                                                                 ∫︂
                                  V
                        MISED (fˆ︁S,h,k ) ≤ 2(1 + ηh )2 MISED (fˆ︁h,k
                                                                  S
                                                                      ) + 2ηh2        f (x)2 dx
                                                                                  D
                                                (︃                    )︃
                                                   8     1      1
                                          ≤ CD h +          + 2 6 .
                                                        nh2  n h

Thus, all conclusions of Theorem B.1 remain valid for the evaluation-point-corrected estimator on D. These
results do not extend uniformly to the boundary ∂W or to corrections applied during sharpening.
                                  Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                   35


Appendix I: Additional results of the intensity estimation study

Figure A1 completes the comparison of intensity estimators in Section 4.1, whose Figure 5 shows the ISE
ratio. It shows the IAE and KL ratios, each defined as the measure of KIE divided by that of the alternative
estimator, over the same realizations.




Fig A1. Comparison of intensity estimators: IAE ratio (top two rows) and KL ratio (bottom two rows). Numbers adjacent to
the boxplots are the means.




Appendix J: Additional results of the perturbation tests

Table A2 reports the rejection rates of the tests under perturbations of the KIE maps; Table 3 reports those
for the LGCP maps. The noise distributions and the values of σ 2 are the same.


Appendix K: Additional results of the sensitivity analysis

This appendix gives the details of the sensitivity analysis summarized in Section 4.3. NESTS depends on three
parameters: the number of nearest neighbors k in NSKIE, the bandwidth h, and the number of permutations
B. In the main analyses, h is selected by the LSCV of Section 3.2, k is fixed for each intensity map (k = 0.1n
for the two WE maps and the AD LGCP map, and k = 0.5n for the other three maps), and B = 499; the
NBA application uses k = 0.5n. Scenario names and maps follow the testing simulations of Section 4.
                                                                               Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                                                                              36

                                                       Table A2
Rejection rates under perturbations of the KIE maps. Each cell reports AD | BF | WE; the best rate in each row and player is
                                                         in bold.
                                                                    Map          σ2                 KS                KSP               DKSP                   NESTS
                                                                          0.001             .70|.17|.08            .75|.19|.11        .66|.16|.26             .99|.94|.80
                                                                          0.01               1|.70|.37              1|.92|.75          1|.76|.95                 1|1|1
                                                                    KIE
                                                                    H-Gau 0.025              1|.95|.68               1|1|.96            1|.97|1                  1|1|1
                                                                          0.05                1|1|.90                 1|1|1              1|1|1                   1|1|1
                                                                          0.075               1|1|.97                 1|1|1              1|1|1                   1|1|1
                                                                                 0.05       .86|.13|.13 .92|.19|.16 .81|.21|.35                               1|.99|.89
                                                                                 0.5        .97|.27|.09 .99|.37|.17 .88|.29|.48                                1|1|.95
                                                                    KIE
                                                                    LogN         1           1|.39|.23   1|.50|.34   1|.43|.62                                  1|1|1
                                                                                 1.25        1|.46|.20   1|.66|.38   1|.57|.81                                  1|1|1
                                                                                 2           1|.77|.35   1|.91|.71   1|.77|.98                                  1|1|1



K.1. Number of nearest neighbors in NSKIE

For each intensity map in Figure 4, we generated 1000 patterns of n = 600 points and estimated each by
NSKIE with k ∈ {0.1n, 0.25n, 0.5n, 0.75n, 0.95n, n}, reselecting the LSCV bandwidth for each k. Figure A2
shows the ratio ISE(KIE)/ISE(NSKIE), where values above one favor NSKIE. The mean ratio exceeds one for
every map and every k, so NSKIE improves on KIE on average regardless of k. The choice of k is immaterial
for BF, and for WE the smallest k gives a slightly lower ISE. For AD, the mean ratio on the KIE map rises
from 1.240 at k = 0.1n to 1.742 at k = 0.5n and 1.745 for k ≥ 0.75n, whereas on the LGCP map it falls
from 1.653 at k = 0.1n to 1.225 for k ≥ 0.75n.
   Restricting sharpening to k neighbors matters only where more than k points lie within the effective range
of the pilot kernel: mainly near the basket for AD, and hardly for the flatter BF and WE patterns. There, a
smaller k shortens the sharpening shift. The full shift corrects the underestimated peak of the smooth KIE
map, whereas on the LGCP map, which varies on smaller scales, sharpening reduces bias less relative to the
variance it adds, so a shorter shift is preferable. Thus k matters mainly for strongly concentrated patterns:
k ≥ 0.5n is never more than 0.003 below full sharpening in mean ratio, and a small k can be markedly better
(AD, LGCP map). These results support our default values of k.

                                                    AD, KIE map                                                          BF, KIE map                                                 WE, KIE map
                                                        1.745                                                                 2.217                                                              1.189
                                 n                                                             n                                                                  n
                                                        1.745                                                                 2.217                                                              1.189
                              0.95n                                                         0.95n                                                              0.95n
                                                        1.745                                                                 2.217                                                              1.189
                              0.75n                                                         0.75n                                                              0.75n
                                                        1.742                                                                 2.217                                                              1.189
                               0.5n                                                          0.5n                                                               0.5n
Number of Nearest Neighbors




                                                     1.612                                                                    2.217                                                              1.189
                              0.25n                                                         0.25n                                                              0.25n
                                                1.240                                                                         2.217                                                              1.202
                               0.1n                                                          0.1n                                                               0.1n

                                      0.5    1.0     1.5     2.0     2.5       3.0    3.5           0.5     1.0      1.5    2.0   2.5       3.0         3.5                  0.8     1.0          1.2           1.4         1.6

                                                AD, LGCP map                                                         BF, LGCP map                                                   WE, LGCP map
                                        1.225                                                                      1.451                                                                                1.019
                                 n                                                             n                                                                  n
                                        1.225                                                                      1.451                                                                                1.019
                              0.95n                                                         0.95n                                                              0.95n
                                        1.225                                                                      1.451                                                                                1.019
                              0.75n                                                         0.75n                                                              0.75n
                                        1.238                                                                      1.451                                                                                1.019
                               0.5n                                                          0.5n                                                               0.5n
                                            1.514                                                                  1.451                                                                                1.019
                              0.25n                                                         0.25n                                                              0.25n
                                             1.653                                                                 1.451                                                                                1.021
                               0.1n                                                          0.1n                                                               0.1n

                                        1           2           3          4          5                   0.5      1.0      1.5       2.0         2.5                  0.6    0.7   0.8    0.9     1.0      1.1       1.2    1.3

                                                                                                                ISE(KIE) / ISE(NSKIE)


Fig A2. ISE Ratio over 1000 realizations from each intensity map, for numbers of nearest neighbors k. Numbers above the
boxes are means; the largest mean in each panel is shown in red, and the red line marks the largest median.
                                    Y. Yen, G. Hu and T. C. M. Lee/Reading the Court                                               37


K.2. Bandwidth and number of nearest neighbors in NESTS

We ran NESTS with B = 299, k ∈ {0.1n, 0.5n, 0.95n} and bandwidths 0.75 ĥ(k), ĥ(k) and 1.25 ĥ(k), where
ĥ(k) is the pooled LSCV bandwidth for that k, under H0 on the three players’ LGCP maps (200 tests each)
and under four alternatives with intermediate power (100 tests each): AD2 , WE2 and WE4 on the KIE
maps (Table 2) and the log-normal perturbation with σ 2 = 0.05 of the WE LGCP map (Table 3). Table A3
reports the rejection rates. The empirical Type I error rates stay close to 0.05, and power is insensitive to k.
The bandwidth multiplier changes power by at most 0.05, except for WE2 , a 50% reduction of WE’s central
region, where power increases with the bandwidth for every k: for a moderate change over a broad region,
extra smoothing reduces the variability of the estimated surfaces faster than it attenuates their difference.
We therefore retain ĥ for the NBA application.
                                                        Table A3
                          Rejection rates of NESTS at level 0.05 for different k and the bandwidth.

                                                            k = 0.1n                   k = 0.5n               k = 0.95n
          Scenario                        Map      0.75ĥ      ĥ      1.25ĥ 0.75ĥ      ĥ      1.25ĥ 0.75ĥ      ĥ   1.25ĥ
          Type I error
            AD                            LGCP 0.050 0.050 0.045 0.050 0.060 0.050 0.050 0.055 0.055
            BF                            LGCP 0.040 0.030 0.030 0.045 0.030 0.025 0.045 0.030 0.025
            WE                            LGCP 0.045 0.045 0.035 0.045 0.045 0.035 0.045 0.045 0.035
          Power
            Variation, AD2                KIE      0.91       0.92     0.93    0.93      0.92     0.92    0.93    0.92    0.92
            Variation, WE2                KIE      0.29       0.38     0.49    0.31      0.40     0.47    0.31    0.40    0.47
            Translation, WE4              KIE      0.72       0.73     0.75    0.74      0.74     0.77    0.74    0.74    0.77
            LogN noise, WE, σ 2 = 0.05    LGCP     0.69       0.68     0.73    0.71      0.72     0.71    0.71    0.72    0.71




K.3. Number of permutations

With the LSCV bandwidth, k = 0.1n for WE and k = 0.5n for the other maps, we varied B ∈ {99, 299, 499, 699}.
Table A4 reports the Type I error on the LGCP maps (300 tests per player) and the power for six alternatives
(100 tests each). For B ≥ 299, the rejection rates differ by at most 0.04 in every scenario, and the empirical
Type I error rates (0.033 to 0.063) are close to 0.05. With B = 99, the test is conservative (Type I error
rates 0.013 to 0.030) and loses power, for example 0.85 against 0.92 for AD2 . Hence B = 299 suffices, and
B = 499, used in the main simulations, gives results indistinguishable from B = 699.
                                                         Table A4
                      Rejection rates of NESTS at level 0.05 for different numbers of permutations B.

                     Scenario                          Map           B = 99     B = 299         B = 499    B = 699
                     Type I error
                       AD                              LGCP            0.013     0.040            0.043      0.037
                       BF                              LGCP            0.023     0.063            0.060      0.060
                       WE                              LGCP            0.030     0.033            0.033      0.033
                     Power
                       Variation, AD1                  KIE             0.02       0.06            0.06       0.06
                       Variation, AD2                  KIE             0.85       0.90            0.92       0.92
                       Variation, WE2                  KIE             0.44       0.48            0.46       0.45
                       Translation, WE4                KIE             0.71       0.74            0.73       0.72
                       H-Gau noise, WE, σ 2 = 0.001    LGCP            0.54       0.61            0.61       0.57
                       LogN noise, WE, σ 2 = 0.5       LGCP            0.81       0.87            0.87       0.85


   In summary, NESTS controls its Type I error rate under every setting considered, and its power is
insensitive to k and, for B ≥ 299, to B. The LSCV bandwidth gives power close to the best multiplier for
most alternatives, and a larger bandwidth would add power for broad, moderate intensity changes.
