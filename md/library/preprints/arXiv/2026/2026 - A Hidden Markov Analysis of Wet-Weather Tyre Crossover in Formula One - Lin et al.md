<!-- source: library/preprints/arXiv/2026/2026 - A Hidden Markov Analysis of Wet-Weather Tyre Crossover in Formula One - Lin et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.14538 -->
<!-- authors: Bo-Yi Lin, Michka Sharpe -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A Hidden Markov Analysis of Wet-Weather Tyre Crossover in Formula One

                                                                   A Hidden Markov Analysis of Wet-Weather
                                                                        Tyre Crossover in Formula One
                                                                                         Bo-Yi Lin1,2 , Michka Sharpe2
                                                                                                  1 Cranfield University
                                                                                                     2 CodeF(x) LLC

                                                                                              Email: boki1027uk@gmail.com

                                                                                                       Abstract
                                                    Detecting a wet-weather regime and deciding when to replace slick tyres are distinct tasks. This study examines
                                                    their relationship through a retrospective analysis of the 2024 British Grand Prix. A three-state hidden Markov
                                                    model (HMM) represents normalized lap time and precipitation, while an entry rule requires both a high filtered
arXiv:2611.14538v1 [stat.AP] 14 Oct 2026




                                                    Wet-state probability and sufficient pace deterioration. The analysis includes 642 car-laps and 33 complete
                                                    lap-bin observations within the available precipitation record. Each completed-lap signal takes effect on the
                                                    following lap. The combined rule enters on lap 27, matching the team-weighted modal reference; removing the
                                                    pace or state condition advances entry to laps 25 and 20, respectively. The combined entry is retained in all 10
                                                    team-exclusion refits, but refitting a specification with larger off-diagonal transition probabilities produces
                                                    entry on lap 20. These comparisons illustrate how state inference can contextualize a performance criterion
                                                    while exposing dependence on model assumptions. Because estimation and rule development use the same
                                                    event, the correspondence establishes neither prospective accuracy nor a race-time advantage.
                                           Keywords Formula One, hidden Markov model, precipitation, race strategy, tyre crossover.

                                           1   Introduction                                                        2   Data and Evaluation Design
                                           Wet-weather tyre selection requires a judgement about rela-             2.1 Observation window and preprocessing
                                           tive performance under changing track conditions. Rainfall              The supplied 2024 British Grand Prix export contains 960
                                           provides environmental information, but the point at which              car-laps from 19 drivers. Lap timing, tyre compounds, pit
                                           intermediate tyres become preferable to slicks also depends on          events, and accuracy indicators are derived from FastF1 [13].
                                           their response to those conditions. Pirelli describes a general         The external precipitation column is identified as five-minute
                                           crossover near 110–112% of normal slick lap time [1]. This              accumulation in millimetres, consistent with the provider’s
                                           guidance motivates a performance criterion; rainfall alone              parameter definition [14]. The original request, spatial coordi-
                                           does not identify the crossover, and a temporary slowdown               nates, and measurement or model provenance are unavailable,
                                           need not imply a persistent change.                                     so the precipitation series cannot be treated as a verified track-
                                              Race-strategy research addresses this decision within                side measurement. FastF1’s binary rainfall flag supplies a
                                           broader models of tyre use, pit stops, and competition. Discrete-       separate reporting reference and is not an HMM input.
                                           event and Monte Carlo simulations represent race dynamics and              The observation window runs from race start to the fi-
                                           stochastic disturbances [2, 3]. Optimal-control and dynamic-            nal recorded precipitation sample. Precipitation is matched
                                           programming formulations address tyre management and stop               backward to individual lap completions with a maximum age
                                           timing [4, 5], while game-theoretic models include competi-             of 300 s; measured zero rainfall remains valid. A car-lap
                                           tors’ responses [6]. Supervised and reinforcement-learning              is retained only if both its completion time and its original
                                           approaches also select actions within race simulations [7, 8].          numbered-bin median completion time lie within the observa-
                                           More directly, recurrent-network simulations have examined              tion window. This gives laps 1–34, 642 car-laps, and 565 clean
                                           alternative wet-weather pit-stop timings [9]. These approaches          pace observations. Clean laps exclude the opening lap, pit-in
                                           evaluate actions through an assumed or estimated performance            and pit-out laps, deleted or generated laps, inaccurate records,
                                           model. A related empirical question is whether evidence of a            and missing lap times. Exact alignment timestamps and input
                                           changing regime and evidence of pace deterioration support              checksums are retained in the reproducibility manifest.
                                           the same entry time.
                                              Hidden Markov models provide a standard representation of            2.2 Pace reference and lap-bin observations
                                           sequential observations generated by unobserved states [10,11].         For driver 𝑖, the dry reference 𝑏 𝑖 is the median of the three
                                           State inference and action selection remain separate problems           fastest clean slick laps completed before the first positive
                                           under partial observability [12]: a high probability of a wet           precipitation report, with measured precipitation equal to zero.
                                           regime does not itself quantify the benefit of changing tyres.          This calibration pool contains 236 car-laps. The reference is
                                           Here, we compare an HMM-and-pace rule with matched rules                held fixed throughout evaluation. Normalized lap time and its
                                           that remove either condition to reconstruct initial slick-to-           grid aggregate are
                                           intermediate entry within the precipitation record, and assess
                                           sensitivity to estimation and decision assumptions.                                           𝐿 𝑖,𝑡
                                                                                                                             𝑞 𝑖,𝑡 = 100       ,   𝑔𝑡 = median𝑖 ∈𝐶𝑡 𝑞 𝑖,𝑡 ,     (1)
                                                                                                                                          𝑏𝑖
                                                                                                                   where 𝐿 𝑖,𝑡 is lap time and 𝐶𝑡 contains drivers with clean obser-
                                                                                                                   vations in numbered lap bin 𝑡. Thus, 𝑞 𝑖,𝑡 = 110 denotes a lap

                                                                                                               1

Wet-Weather Tyre Crossover                                                                                                          Lin and Sharpe


                                                      Five-minute precipitation            FastF1 rainfall flag


                                      0.15                                                                                        True
       Precipitation (mm per 5 min)




                                                                                                                                          FastF1 rainfall flag
                                      0.10



                                      0.05


                                                                                                                                  False
                                      0.00
                                             0   10         20                    30                40              50
                                                                 Race elapsed time (min)



Figure 1. Five-minute precipitation (blue points, left axis) and FastF1’s rainfall flag (grey dashed step, right axis) over elapsed race time. The
flag trace ends at its last report.


time 10% above that driver’s dry reference. The precipitation                     3    Hidden Markov Model and Entry Rule
input 𝑟 𝑡 is the median of backward-matched values across re-
tained car-laps in the bin. The HMM observes x𝑡 = (𝑔𝑡 , 𝑟 𝑡 ) ⊤ ;                 3.1 State model and estimation
excluding the opening bin leaves 33 consecutive complete                          Let 𝑧 𝑡 ∈ {𝐷, 𝑀, 𝑊 } denote Dry, Damp, and Wet statistical
observations.                                                                     regimes. Each feature is standardized using its mean and
   The aggregate 𝑔𝑡 includes all observed tyre classes. It                        standard deviation over the fitted window. The emission model
therefore describes realized grid performance and may change                      is
when drivers change tyres, even at the same underlying track                                         x̃𝑡 | 𝑧 𝑡 = 𝑘 ∼ N ( 𝝁 𝑘 , 𝚺 𝑘 ).       (2)
condition. Applying the published slick-lap guidance to this                      The initial distribution and transition matrix are fixed:
aggregate is an operational extension, not a direct estimate of
slick–intermediate performance equality. A supplementary                                             𝝅 = (0.98, 0.019, 0.001),
comparison restricts the pace condition to clean slick laps                                              "
                                                                                                           0.92 0.08     0
                                                                                                                            #
while retaining the same HMM.                                                                                                                                    (3)
                                                                                                     A = 0.10 0.80 0.10 .
2.3 Reference entry and action timing                                                                       0    0.12 0.88
The observed reference is the first intermediate-tyre lap of a                    Here, 𝐴 𝑗 𝑘 = 𝑃(𝑧 𝑡 = 𝑘 | 𝑧 𝑡 −1 = 𝑗). The matrix imposes
team-weighted consensus. Each active team contributes one                         persistent, adjacent-regime transitions and excludes direct Dry–
vote when its available drivers agree on tyre class; split teams                  Wet changes within one step. These are modelling assumptions,
do not vote. The unique modal class defines the consensus,                        not estimated transition frequencies or physical constraints on
and ties yield no reference label. This summarizes observed                       rainfall. The three-state specification allows an intermediate
choices rather than assuming that they minimize race time.                        regime between near-baseline and higher-rain, slower-pace
   Evaluation begins after the calibration period, on laps 15–34.                 observations.
A signal formed from completed bin 𝑡 changes the recommen-                           Emission means and full covariance matrices are fitted by
dation on bin 𝑡 + 1. This convention distinguishes evidence                       expectation–maximization [16], using a modified covariance
from its effective action, but aggregation by numbered lap                        update in hmmlearn [17]. The model has 15 fitted emission
does not reproduce the asynchronous information available to                      parameters. Three deterministic marginal-quantile initializa-
each driver at a real pit decision. In addition, the HMM pa-                      tions are compared, and the highest-likelihood admissible fit is
rameters are estimated retrospectively. The analysis therefore                    retained without team-consensus labels. Admissibility requires
compares reconstructed entry times rather than claiming an                        convergence, a monotonic likelihood, and increasing marginal
online evaluation free of future information [15].                                pace and precipitation means in the fixed Dry–Damp–Wet
                                                                                  state order. Each covariance update enforces 𝚺 𝑘 ⪰ 𝜖I with
                                                                                  𝜖 = 10−3 in standardized coordinates; covariance priors are
                                                                                  zero. Dry, Damp, and Wet label these fitted distributions
                                                                                  rather than independently verified surface-water or grip states.
                                                                                  Table 1 reports marginal parameters on original scales; full
                                                                                  covariance estimates and initialization diagnostics accompany
                                                                                  the supplement.


                                                                             2

Wet-Weather Tyre Crossover                                                                                                        Lin and Sharpe


Table 1. Estimated emission parameters on original scales                    Table 2. Entry timing on the common evaluation window
       State      𝜇𝑔 (%)     𝜇𝑟 (mm)     𝜎𝑔 (pp)    𝜎𝑟 (mm)                             Method               Signal    Entry    Δ𝑇
       Dry        100.27        0.000       0.18       0.002                            Non-dry HMM              15       16    -11
       Damp       102.95        0.033       3.65       0.019                            HMM + pace               26       27     +0
       Wet        110.83        0.107       4.80       0.015                            Wet-state HMM            24       25     -2
                                                                                        Pace only (110%)         19       20     -7
𝑔: normalized lap time; 𝑟: five-minute precipitation accumulation;                      Always slick             —        —      —
pp: percentage points of normalized lap time. The fitted covariance
matrices are full; 𝜎 denotes marginal standard deviation.                    Signal: completed bin supplying the decision. Entry: next effective
                                                                             bin. Δ𝑇: entry minus the observed consensus entry, lap 27,
                                                                             measured in laps. A dash denotes no entry.
3.2 Filtered state evidence and entry criterion
Conditional on fitted parameters 𝜃,      ˆ the filtered probability is
                             ˆ with recursion                                Model sensitivity crosses covariance floors of 10−4 , 10−3 ,
𝛼𝑡 (𝑘) = 𝑃(𝑧 𝑡 = 𝑘 | x2:𝑡 ; 𝜃),
                                      Í                                      and 10−2 with off-diagonal transition-probability multipliers
                           𝑓 𝑘 ( x̃𝑡 ) 𝑗 𝐴 𝑗 𝑘 𝛼𝑡 −1 ( 𝑗)                    𝜅 ∈ {0.5, 1, 1.5}. For 𝑗 ≠ 𝑘, 𝐴 (𝜅  )
                                                                                                              𝑗 𝑘 = 𝜅 𝐴 𝑗 𝑘 , and each diagonal
             𝛼𝑡 (𝑘) = Í                Í                    ,      (4)
                          ℓ 𝑓ℓ ( x̃𝑡 )    𝑗 𝐴 𝑗ℓ 𝛼𝑡 −1 ( 𝑗)                  is adjusted to retain a unit row sum. The graph and initial
                                                                             probabilities remain fixed, and each specification is refitted. A
where 𝑓 𝑘 is the Gaussian emission density. At the first complete            further check uses clean slick-lap medians for the pace condi-
bin, 𝛼2 (𝑘) ∝ 𝜋 𝑘 𝑓 𝑘 ( x̃2 ). The recursion preserves structural            tion. All are within-event sensitivity analyses, not independent
zeros and uses observations up to the current bin. However, 𝜃ˆ               race replications.
and the standardization parameters use the complete window,
so these probabilities remain retrospective estimates.
  For a post-calibration bin, define the qualifying indicator
                                                                             4   Results
                                                                             4.1 Regime evidence and pace deterioration
               𝑢 𝑡 = 1{𝑟 𝑡 > 0, 𝛼𝑡 (𝑊) ≥ 𝜏, 𝑔𝑡 ≥ 𝛾}.              (5)
                                                                             The precipitation record became positive before the FastF1
Before evaluation or when required evidence is missing, 𝑢 𝑡 = 0.             rainfall flag (Fig. 1). Differences in sampling and spatial
The signal and effective entry times are                                     provenance preclude interpreting this as a validated lead in
                           ( 𝑚−1
                                 Ö
                                               )                             track-wetness detection. The model instead combined precip-
              𝑇signal = min 𝑡 :      𝑢 𝑡 −ℎ = 1 ,                            itation with observed pace. Its Dry, Damp, and Wet mean
                                 ℎ=0
                                                             (6)             normalized lap times were approximately 100.3%, 103.0%,
                                                                             and 110.8%, respectively (Table 1).
                 𝑇entry = 𝑇signal + 1.
                                                                                The two components supported different entry signals
The 𝑚 bins must be consecutive; a missing bin resets confir-                 (Fig. 2). The Wet posterior first exceeded 0.5 on lap 24,
mation. No qualifying sequence means no entry. Recommen-                     when the grid median was 101.4%, resulting in posterior-only
dations remain slick before 𝑇entry and intermediate thereafter,              entry on lap 25. The pace condition withheld combined entry
restricting the task to the initial entry.                                   until the lap-26 median reached 111.9%. That signal used 11
   The default uses 𝜏 = 0.5, 𝛾 = 110, and 𝑚 = 1, with 𝛾 in the               clean car-laps and produced effective entry on lap 27, coincid-
percentage units of Eq. (1). The explicit pace condition requires            ing with the observed consensus (Table 2). The pace-only rule
a specified level of deterioration even when precipitation                   had already signalled after the lap-19 slowdown, producing
dominates state assignment. Because pace also enters the                     entry on lap 20. The non-dry comparator entered on lap 16.
emissions, the conditions use shared observations. The rule                     The combined rule excluded both early component signals in
and model specification were developed while inspecting this                 this event. Agreement across the 20 evaluated bins follows from
event. They are not preregistered or independently validated                 a single matched entry and is not an independent predictive
decision settings.                                                           success rate. Clean-bin support also varied during the pit cycle,
                                                                             falling to two car-laps on lap 27; the trajectory should therefore
3.3 Comparisons and sensitivity analysis                                     be read with its changing observational support.
Matched component comparisons remove either 𝑔𝑡 ≥ 𝛾
(posterior-only) or 𝛼𝑡 (𝑊) ≥ 𝜏 (pace-only), retaining posi-                  4.2 Dependence on estimation and decision assumptions
tive precipitation, confirmation length, and next-bin action                 The selected emission fit converged monotonically in seven
timing. A non-dry comparator uses 𝛼𝑡 (𝑀) + 𝛼𝑡 (𝑊) ≥ 0.5                      iterations. On the standardized feature scale, two starts reached
without a pace condition. An always-slick comparator makes                   a log likelihood of 26.899, whereas the remaining start reached
no entry. Each method retains the intermediate recommen-                     3.838. The lower-likelihood fit produced posterior-only entry
dation after entry. The primary descriptive measure is entry                 two laps later, while combined entry was unchanged. Thus,
error, Δ𝑇 = 𝑇entry − 𝑇reference .                                            an individual initialization would have changed the apparent
   Decision sensitivity crosses seven posterior thresholds from              component comparison. Complete fits and regularization
0.40 to 0.95, pace thresholds of 110%, 111%, and 112%, and                   diagnostics are reported in Supplementary Section S1.
one- or two-bin confirmation, holding the fitted HMM fixed.                     With one-bin confirmation, all tested posterior thresholds
Team-exclusion analyses remove each team’s pace observa-                     retained lap-27 entry at pace thresholds of 110% and 111%;
tions and refit standardization and emissions from all three                 112% moved entry to lap 28. Two-bin confirmation gave entry
initializations, keeping weather and the lap-bin clock fixed.                on lap 28 at 110–111%, but on lap 34 at 112%, because a

                                                                         3

Wet-Weather Tyre Crossover                                                                                                                              Lin and Sharpe


                                                                                                                                            Median           IQR
                                                       a   Observed grid-median pace


               Normalized lap time
                                                 120

               (% of dry baseline)
                                                 110



                                                 100


                                                                                                                             Dry            Damp              Wet
                                                       b Filtered HMM state probabilities
                                                 1.0
                          Filtered probability




                                                 0.5



                                                 0.0


                                                                                                                                    Slick             Intermediate
                                                       c   Effective tyre choices

          Team consensus

            HMM + pace

            Posterior only

                 Pace only

                                                                     5              10          15              20             25                30             34
                                                                                                     Race lap


Figure 2. Pace, state evidence, and effective tyre recommendations. (a) Median normalized lap time with shaded within-bin interquartile range
across clean car-laps; reference lines mark 110% and 112%. (b) Retrospective filtered state probabilities with a 0.5 reference line. (c) Team
consensus and entry rules. The vertical dashed line marks evaluation from lap 15.


temporary pace recovery interrupted the qualifying sequence.                                    5    Discussion
All 10 team-exclusion refits retained combined entry on lap 27.
The slick-only pace condition also gave lap-27 entry, although                                  Under the default model, the initial slowdown preceded the
evidence was available in only 13 of the 20 evaluation bins.                                    Wet-state signal, which emerged after pace had returned near
The remaining 7 bins lacked a complete slick-only signal and                                    the dry reference. Combined entry required renewed pace
were not imputed.                                                                               deterioration. Under the specification with larger off-diagonal
   Changing the transition specification and refitting the emis-                                transition probabilities and refitted emissions, Wet-state evi-
sions materially altered the entry. At 𝜅 = 0.5 and 𝜅 = 1, all                                   dence accompanied the initial slowdown, and combined entry
three covariance floors retained combined entry on lap 27 and                                   advanced. This separates regime inference from a performance
posterior-only entry on lap 25. At 𝜅 = 1.5, both rules entered                                  threshold while showing that their timing correspondence is
on lap 20 for all floors. Hence, stability across the decision                                  conditional on model assumptions.
grid and team exclusions did not extend to the assumed regime-                                     The entry rule could supply a trigger for a strategy model.
transition probabilities. The nine model specifications and                                     Race-strategy studies evaluate tyre choices and pit-stop timing
complete decision sensitivities are reported in Supplementary                                   using performance and race-dynamics models [2, 5, 6]. Our
Section S2. Near-saturated fitted probabilities also limit the                                  observations do not identify counterfactual tyre pace, pit traffic,
interpretation of posterior-threshold stability as evidence of                                  or rivals’ responses, so agreement with team choices does not
calibration.                                                                                    establish a race-time saving. Evaluating an alternative action
                                                                                                requires a validated action-dependent simulator or off-policy
                                                                                                identification assumptions [18].


                                                                                            4

Wet-Weather Tyre Crossover                                                                                                             Lin and Sharpe


    The main inferential constraint is estimation and rule de-                     race strategy decisions in circuit motorsport,” Appl. Sci., vol. 10,
velopment on one event. Fifteen emission parameters are                            no. 21, 2020, Art. no. 7805, doi: 10.3390/app10217805.
fitted to 33 bins, which reuse only 11 distinct precipitation                  [8] D. Thomas et al., “Race strategy reinforcement learning: Op-
timestamps. Near-zero dry precipitation and the covariance                         timising pitstop strategy with emergent tactics in Formula
bound contribute to sharply separated probabilities; Gaussian                      One,” Mach. Learn., vol. 115, no. 6, 2026, Art. no. 146, doi:
emissions are a phenomenological approximation for non-                            10.1007/s10994-026-07081-3.
negative precipitation, not a physical rainfall model. Team                    [9] V. Mistry and W. A. P. Smith, “AutoF1: An RNN-based
exclusions reuse the same rain sequence and event develop-                         approach to simulating strategic decision-making in Formula 1,”
ment, assessing dependence on pace contributors rather than                        in Proc. 2025 IEEE 28th Int. Conf. Intell. Transp. Syst. (ITSC).
generalization across races. Available weather metadata also                       IEEE, 2025, pp. 4583–4590, doi: 10.1109/ITSC60802.2025.1
prevent independent verification of track-level exposure.                          1423678.
    Pace introduces a second constraint. Fixed dry references do
                                                                              [10] L. E. Baum and T. Petrie, “Statistical inference for probabilistic
not remove fuel, tyre wear, traffic, or changing tyre composition,
                                                                                   functions of finite state Markov chains,” Ann. Math. Statist.,
and the clean sample becomes small during pit cycles. Bayesian                     vol. 37, no. 6, pp. 1554–1563, 1966, doi: 10.1214/aoms/11776
state-space tyre models explicitly separate latent pace from                       99147.
fuel effects [19]; comparable decomposition is absent here.
Because tyre choices affect pace observations, the team-choice                [11] L. R. Rabiner, “A tutorial on hidden Markov models and selected
reference is not independent of the HMM inputs and does not                        applications in speech recognition,” Proc. IEEE, vol. 77, no. 2,
                                                                                   pp. 257–286, Feb. 1989, doi: 10.1109/5.18626.
measure track grip. Out-of-sample assessment is needed [20].
For this task, a prospective evaluation could fix model and                   [12] L. P. Kaelbling, M. L. Littman, and A. R. Cassandra, “Planning
rule settings using separate development events, then test entry                   and acting in partially observable stochastic domains,” Artif.
timing with per-car availability timestamps. A complementary                       Intell., vol. 101, no. 1–2, pp. 99–134, 1998, doi: 10.1016/S000
tyre-performance model would be required to test whether the                       4-3702(98)00023-X.
resulting entry improves race outcomes.                                       [13] P. Schaefer, “FastF1 (version 3.8.3),” 2026, software.
                                                                                   Accessed: Oct. 12, 2026. [Online]. Available: https:
6      Conclusion                                                                  //github.com/theOehrly/Fast-F1/releases/tag/v3.8.3
                                                                              [14] Meteomatics, “Precipitation API parameters,” documentation.
Under the default specification, an HMM-and-pace criterion                         Accessed: Oct. 12, 2026. [Online]. Available: https:
reconstructed the observed intermediate entry, whereas either                      //www.meteomatics.com/en/api/available-parameters/weathe
component acted earlier. The transition sensitivity shows that                     r-parameter/precipitation/
this correspondence depends on the state model. Independent-
event evaluation and a model of tyre-change consequences are                  [15] S. Kaufman, S. Rosset, C. Perlich, and O. Stitelman, “Leakage
required to assess prospective strategy value.                                     in data mining: Formulation, detection, and avoidance,” ACM
                                                                                   Trans. Knowl. Discov. Data, vol. 6, no. 4, pp. 1–21, 2012, Art.
                                                                                   no. 15, doi: 10.1145/2382577.2382579.
References
                                                                              [16] A. P. Dempster, N. M. Laird, and D. B. Rubin, “Maximum
    [1] Pirelli, “When it’s time to change from slick to wet tyres                 likelihood from incomplete data via the EM algorithm,” J. Roy.
        in Formula 1,” 2020, Accessed: Oct. 12, 2026. [Online].                    Statist. Soc. Ser. B (Methodol.), vol. 39, no. 1, pp. 1–22, 1977,
        Available: https://www.pirelli.com/global/en-ww/race/racin                 doi: 10.1111/j.2517-6161.1977.tb01600.x.
        gspot/formula-1/when-it-s-time-to-change-from-slick-to-w              [17] D. Cournapeau, F. Pedregosa, G. Varoquaux, S. Lebedev,
        et-tyres-in-formula-1-52943/                                               A. Lee, and M. Danielson, “hmmlearn (version 0.3.3),” 2024,
    [2] J. Bekker and W. Lotz, “Planning Formula One race strategies               software. Accessed: Oct. 12, 2026. [Online]. Available:
        using discrete-event simulation,” J. Oper. Res. Soc., vol. 60,             https://hmmlearn.readthedocs.io/en/0.3.3/
        no. 7, pp. 952–961, 2009, doi: 10.1057/palgrave.jors.2602626.         [18] N. Jiang and L. Li, “Doubly robust off-policy value
    [3] A. Heilmeier, M. Graf, J. Betz, and M. Lienkamp, “Application              evaluation for reinforcement learning,” in Proc. 33rd Int.
        of Monte Carlo methods to consider probabilistic effects in                Conf. Mach. Learn. (ICML), ser. Proc. Mach. Learn. Res.,
        a race simulation for circuit motorsport,” Appl. Sci., vol. 10,            vol. 48. PMLR, 2016, pp. 652–661. [Online]. Available:
        no. 12, 2020, Art. no. 4229, doi: 10.3390/app10124229.                     https://proceedings.mlr.press/v48/jiang16.html
    [4] W. J. West and D. J. N. Limebeer, “Optimal tyre management            [19] C. Cappello and A. Hoegh, “A state-space approach to modeling
        of a Formula One car,” IFAC-PapersOnLine, vol. 53, no. 2, pp.              tire degradation in Formula 1 racing,” J. Sports Anal., vol. 12,
        14 456–14 461, 2020, doi: 10.1016/j.ifacol.2020.12.1446.                   pp. 1–13, 2026, doi: 10.1177/22150218261446170.
    [5] O. F. Carrasco Heine and C. Thraves, “On the optimization             [20] L. J. Tashman, “Out-of-sample tests of forecasting accuracy:
        of pit stop strategies via dynamic programming,” Central                   An analysis and review,” Int. J. Forecast., vol. 16, no. 4, pp.
        Eur. J. Oper. Res., vol. 31, no. 1, pp. 239–268, 2023, doi:                437–450, 2000, doi: 10.1016/S0169-2070(00)00065-0.
        10.1007/s10100-022-00806-4.
    [6] F. Aguad and C. Thraves, “Optimizing pit stop strategies
        in Formula 1 with dynamic programming and game theory,”
        Eur. J. Oper. Res., vol. 319, no. 3, pp. 908–919, 2024, doi:
        10.1016/j.ejor.2024.07.011.
    [7] A. Heilmeier, A. Thomaser, M. Graf, and J. Betz, “Virtual
        strategy engineer: Using artificial neural networks for making

                                                                          5

                                                Supplementary Material
                 A Hidden Markov Analysis of Wet-Weather Tyre Crossover in Formula One

                                                     Bo-Yi Lin1,2 , Michka Sharpe2
                                                              1 Cranfield University
                                                                 2 CodeF(x) LLC

                                                          Email: boki1027uk@gmail.com

S1. Observations and estimation                                                 Table S2. Entry laps across posterior thresholds 0.40–0.95.
The window retained 642 car-laps from 19 drivers through lap                                   Pace threshold 𝛾 (%)    𝑚=1      𝑚=2
34, including 565 clean observations. Clean laps used 11 of                                    110                         27       28
12 precipitation timestamps; reuse across bins does not add                                    111                         27       28
independent weather measurements. Fixed driver references                                      112                         28       34
used the three fastest eligible slick laps from the 236 pre-rain,
zero-precipitation calibration laps. Evaluation covered laps
15–34; pit-in and pit-out laps informed tyre occupancy but not
                                                                                   The structural grid crossed covariance floors 𝜖 ∈
pace.
                                                                                {10−4 , 10−3 , 10−2 } with transition multipliers 𝜅 ∈
   The hidden Markov model (HMM) fitted 15 emission pa-
rameters to 33 consecutive complete bins of standardized pace                   {0.5, 1, 1.5}. Off-diagonal probabilities became 𝐴 (𝜅 )
                                                                                                                                   𝑗𝑘 = 𝜅 𝐴 𝑗𝑘;
and precipitation, with fixed initial and transition probabili-                 diagonals retained unit row sums. Structural zeros and initial
ties. Each start allowed 250 iterations with tolerance 10−4 ,                   probabilities were fixed. All 27 fits from three starts con-
zero covariance prior and eigenvalue floor 𝜖 = 10−3 in stan-                    verged with admissible marginal orderings. Increasing 𝜅 to
dardized coordinates. Admissible fits required monotonic                        1.5 advanced both entries to lap 20 (Table S3), showing depen-
convergence and increasing pace and precipitation means in                      dence on transition assumptions. Likelihoods across different
Dry–Damp–Wet order.                                                             regularization constraints were not used to rank validated
                                                                                models.
Table S1. Initialization fits; log likelihoods use standardized features.
                                                                                Table S3. Entry laps after transition and covariance refits. Combined:
    Initialization quantiles    Iterations    Final log likelihood              HMM and pace; posterior-only: Wet-state rule. Reference: lap 27.
    0.15 / 0.50 / 0.85                  12               3.838471                          𝜅             𝜖    Combined     Posterior-only
    0.25 / 0.50 / 0.75                   7              26.898697
    0.10 / 0.30 / 0.80                   6              26.898697                          0.5       0.0001           27              25
                                                                                           0.5       0.0010           27              25
                                                                                           0.5       0.0100           27              25
   All three starts converged (Table S1). The quartile start had                           1.0       0.0001           27              25
the highest tested likelihood, without guaranteeing a global                               1.0       0.0010           27              25
optimum. Combined entry was lap 27 for every start; posterior-                             1.0       0.0100           27              25
only entry was lap 27 for the lower-likelihood fit and lap 25                              1.5       0.0001           20              20
otherwise.                                                                                 1.5       0.0010           20              20
   In original (𝑔, 𝑟) coordinates, the symmetric covariance                                1.5       0.0100           20              20
entries (Σ𝑔𝑔 , Σ𝑔𝑟 , Σ𝑟𝑟 ) were (0.0324095, 0, 2.30376 × 10−6 )
for Dry, (13.3559, 0.0543428, 3.55649 × 10−4 ) for Damp and
(23.0672, 0.0148745, 2.38675 × 10−4 ) for Wet. The Dry co-                      S3. Slick-only evidence and timing checks
variance reached the floor in both standardized directions; its
zero precipitation mean challenges the Gaussian approximation.                  Replacing only the pace condition with clean slick-lap me-
State probabilities lack independent grip calibration.                          dians retained entry on lap 27. Evidence was available in
                                                                                13 of 20 evaluation bins; the remaining 7 were not imputed.
S2. Decision and model sensitivity                                              Recommendations remained intermediate after entry.
                                                                                   Signals from bin 𝑡 applied at 𝑡 + 1; missing evidence or
Seven posterior thresholds (0.40, 0.50, 0.60, 0.70, 0.80, 0.90,                 bin gaps reset confirmation, and internal missing HMM emis-
0.95), three pace thresholds and one- or two-bin confirmation                   sions were rejected. Numerical checks covered likelihood
gave 42 settings. Entry depended on pace and confirmation,                      selection, covariance bounds, state ordering, probability nor-
but not posterior threshold (Table S2). At 112%, pace recovery                  malization and forbidden transitions. Fixed-parameter filtering
interrupted two-bin confirmation, delaying entry to lap 34.                     was checked for future-observation dependence; full-window
Only two clean car-laps supported the lap-27 pace estimate.                     parameter estimation nevertheless makes inference retrospec-
   Removing each team’s pace observations and refitting scal-                   tive.
ing and emissions from three starts gave 30 convergent fits.
Weather and bin-completion times remained fixed. All 10
refits retained combined entry on lap 27 and posterior-only
entry on lap 25. These perturbations share one event.

                                                                            1

Supplementary Material                                                                                                         Lin and Sharpe




S4. Individual tyre trajectories
Figure S1 shows retained tyre observations by team; gaps indicate missing observations. On lap 27, four teams voted intermediate
and three voted slick; three split teams abstained. This is a modal observed choice, not unanimity or evidence of a race-time-optimal
action.

                                                                           Slick              Intermediate


                         Alpine    OCO
                                   ALO
                 Aston Martin
                                   STR
                                   LEC
                         Ferrari
                                    SAI
                                   HUL
                          Haas
                                   MAG
                                   BOT
                  Kick Sauber
                                   ZHO
                                   NOR
                     McLaren
                                    PIA
                                   HAM
                     Mercedes
                                   RUS
                                    RIC
                            RB
                                   TSU
                                   PER
                     Red Bull
                                   VER
                                   ALB
                     Williams
                                   SAR

                                                     5            10               15              20        25           30          34
                                                                                        Race lap


Figure S1. Observed tyre classes through lap 34, grouped by team. The dashed line marks reference entry on lap 27; blank intervals indicate
missing observations.




                                                                    2


