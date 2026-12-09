<!-- source: library/preprints/arXiv/2026/2026 - Win Martingales and the Delayed Halftime Principle - Backhoff-Veraguas et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.13313 -->
<!-- authors: Julio Backhoff-Veraguas, Mathias Beiglböck, Gary Liu, Xin Zhang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-09; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Win Martingales and the Delayed Halftime Principle

                                                 WIN MARTINGALES AND THE DELAYED HALFTIME
                                                                 PRINCIPLE


                                                    J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


                                                   Abstract. Aldous’s halftime principle suggests that the halftime win probabil-
                                                   ity in an initially even, high-scoring contest should be approximately uniform.
arXiv:2612.13313v1 [math.PR] 8 Dec 2026




                                                   The Bass martingale is a Gaussian benchmark win martingale and realizes this
                                                   principle exactly.
                                                       In contrast, prediction-market data across different competitions show
                                                   more concentrated adjusted win probabilities at halftime, suggesting a delayed
                                                   effective halftime. As a possible explanation, we consider a quadratic stochastic
                                                   game in which trailing teams increase their scoring effort while leaders play
                                                   more conservatively. Its feedback equilibrium produces an Ornstein–Uhlenbeck
                                                   score difference. The resulting win martingale is a delayed Bass martingale:
                                                   the Bass benchmark run on a deterministic clock that lags behind game time.
                                                   For a fixed initial win probability, the mean-reversion rate is its only shape
                                                   parameter and determines this delay.
                                                       Calibrated delayed Bass martingales fit these marginal distributions surpris-
                                                   ingly well. In the NBA, WNBA, NCAA men’s and women’s basketball, NFL
                                                   and NHL, effective halftime lies near two-thirds of regulation time. Adjusted
                                                   market probabilities at the fitted times are close to uniform.




                                                                                1. Introduction
                                          1.1. Overview. A binary prediction contract pays one unit if a specified team
                                          wins. As the game unfolds, its price records a changing assessment of the winner.
                                          This makes live sports markets a useful setting in which to compare martingale
                                          models with market quotes. We investigate how well simple win martingales (i.e.,
                                          martingales that are either 0 or 1 at a terminal time) describe the evolution of
                                          winning probabilities in six competitions spanning basketball, American football
                                          and ice hockey.
                                             Aldous [1] suggests a particularly simple benchmark: in an initially even contest,
                                          the halftime winning probability should be approximately uniform on (0, 1). A Brow-
                                          nian score with constant drift and volatility gives rise to the Bass win martingale,
                                          which satisfies the halftime principle exactly. Across the above-mentioned competi-
                                          tions, market data suggest a different pattern. At halftime, adjusted win probabilities
                                          are more concentrated than the Bass benchmark predicts; an approximately uniform
                                          law appears later in the game.
                                             Leading teams have an incentive to slow the game down and play more safely,
                                          while trailing teams try to play faster and more aggressively. We capture this
                                          behaviour in a linear-quadratic stochastic game: each team controls its scoring effort
                                          and pays a quadratic cost for it. In the equilibrium we construct, leaders moderate
                                          their scoring effort while trailing teams increase it. A symmetric specification
                                          gives a constant-coefficient Ornstein–Uhlenbeck (OU) score process. The resulting

                                             Key words and phrases. delayed Bass martingales, prediction markets, mean reversion, stochastic
                                          games, Gaussian martingales, halftime principle.
                                             Funding. JB gratefully acknowledges financial support from FWF through P36835. MB
                                          gratefully acknowledges financial support from FWF through P34743, P35197, and FW506064 and
                                          from OeNB through AB1898311. XZ gratefully acknowledges financial support from NSF grant
                                          DMS-2508556.
                                                                                          1
2                     J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


associated win martingale, which we call a delayed Bass martingale, is a Bass win
martingale run on a slower deterministic clock. Mean reversion weakens the effect of
early scoring on the final result, so the uniform distribution predicted for halftime
appears only later in the game. Once the starting value is fixed by the pregame
price, this family has a single parameter ρ. It determines both the delay and, for
equally strong teams, how fast a lead shrinks on average. Figure 1 illustrates the
empirical pattern: across the six competitions, adjusted market probabilities are
close to uniform at a later time, near two-thirds of regulation.

                             NBA                                 WNBA                              NCAA men
                    t * = 65.6%, n = 695                 t * = 63.8%, n = 323               t * = 64.6%, n = 2, 103
          1.5
          1.0
          0.5
          0.0
Density




                        NCAA women                                NFL                                 NHL
                   t * = 66.1%, n = 1, 139               t * = 67.2%, n = 212                t * = 61.4%, n = 768
          1.5
          1.0
          0.5
          0.0
             0.0             0.5             1.0   0.0           0.5            1.0   0.0             0.5             1.0
                                                   Adjusted probability U


                   Figure 1. Market probabilities at effective halftime, adjusted for
                   the pregame probability as in (1.6). The dashed line is the uniform
                   density.

1.2. Setup. Time is normalized to [0, 1]. We write Φ and φ for the standard
normal distribution function and density, with Φ−1 (0) = −∞ and Φ−1 (1) = ∞. An
adapted score-difference process X = (Xt )0≤t≤1 , viewed from team I, determines
the win-probability and probit coordinates
                        Mt := P(X1 > 0 | Ft ),                Zt := Φ−1 (Mt ),              0 ≤ t ≤ 1.
Write p = M0 ∈ (0, 1) and z = Φ−1 (p) = Z0 . Throughout, p and z also denote the
initial values of the win-probability and probit processes of the models below, such
as M 0 , M ρ and Z 0 , Z ρ .
   A win probability moves significantly when the game is close and hardly at all
when one team is far ahead: near 0 and 1 a path looks calm, near 1/2 it looks volatile.
The probit coordinate stretches the scale near 0 and 1 and undoes exactly this effect:
in the Gaussian models below, Z fluctuates equally strongly at every level. This also
makes win martingales with different initial values easy to compare: changing p only
shifts the probit process by a deterministic function, and Var(Zt | Z0 = Φ−1 (p)) is
independent of p.
                                    DELAYED BASS MARTINGALES                                                3


1.3. The Bass martingale. Let W be a Brownian motion with respect to (Ft ).
For teams playing at constant scoring rates, the diffusion benchmark is a Brownian
score X 0 . The superscript (0 here, ρ below) labels the model; we use it for the score
X, the win probability M and the probit Z alike. With X00 = 0, σ > 0 and µ/σ = z,
for t ∈ [0, 1), these coordinates satisfy
                                                                           z + Wt
(1.1) dXt0 = µ dt + σ dWt , Mt0 = P(X10 > 0 | Ft ) = Φ(Zt0 ), Zt0 = √              .
                                                                             1−t
At the terminal time, M10 = 1{z+W1 >0} . This is the Bass martingale started at p
and finishing in the Bernoulli law with parameter p (see Bass [12]), which we will
                                                                                 0
simply call Bass martingale throughout. When p = 1/2, (1.1) shows that M1/2         is
                         p
uniform, since W1/2 / 1/2 is standard normal.
                                                    −1
   For two initial values p1 and p2 , write z√j =Φ     (pj ). Using the same Brownian
                 0         0
path gives Zt (p2 ) − Zt (p1 ) = (z2 − z1 )/ 1 − t. Thus the random fluctuations
are
√ identical,       while the separation is deterministic. The rescaled probit paths
  1 − t Zt0 (pj ) = zj + Wt are exactly parallel; Figure 2 compares these coordinates.

              Win probability                        Probit                           Rescaled probit
                   Mt0                                Zt0                                √ 1 − t Z0
                                                                                                  t
   1.0                                  9

                                                                            0.8
                                        6

   0.5                                  3                                   0.0


                                        0                                  −0.8

   0.0
         0          1/2         1           0             1/2       1             0         1/2         1
                                                Game time t
                                                p = 1/4          p = 3/4



             Figure 2. Two Bass martingales driven by the same Brownian
             path, with initial values 1/4 and 3/4. The √
                                                        raw probit separation
             varies with time; after multiplication by 1 − t, the paths are
             vertical translates. The paths are simulated illustrations, shown
             before time one.

1.4. Delayed Bass martingales. Teams adjust their risk-taking as the score
changes. A trailing team pursues scoring opportunities more aggressively, accepting
greater exposure to its opponent, while a leading team protects its advantage by
playing more conservatively. These responses tend to counteract an existing lead.
The feedback equilibrium in Section 4 formalizes this adjustment and leads to the
score equation
(1.2)              dXtρ = (µ − ρXtρ ) dt + σ dBt ,              X0ρ = 0,      ρ, σ > 0.
Here B is a Brownian motion with respect to (Ft ), µ is the strength difference
between the two teams, and ρ, the rate of mean reversion, measures how strongly a
lead is pulled back.
   We denote its win martingale by M ρ and call it a delayed Bass martingale.
Importantly, for fixed initial price p, ρ is the only shape parameter of the law of M ρ :
the terminal Gaussian law shows that the initial condition M0ρ = p, that is, Z0ρ = z,
4           J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


uniquely determines the ratio
                                        r
                                 µ               ρ
(1.3)                              =z                   .
                                 σ          2 tanh(ρ/2)
Dividing (1.2) by σ shows that, for fixed ρ, scores with the same ratio µ/σ and
Brownian driver differ only by a positive scale factor. They therefore induce the
same win martingale. In applications, p is the last market price before the start of
the game, and σ, estimated from score data, converts a lead in points or score into
a model probability.
1.5. A deterministic time change. As its name suggests, the delayed Bass
martingale is a time-changed version of the Bass martingale. The clock is easiest to
see by comparing the variances of the probit processes.
   Irrespective of the initial probability p, these variances are
                       s                    e2ρt − 1
           Var(Zs0 ) =    ,     Var(Ztρ ) = 2ρ        ,         0 ≤ s, t < 1.
                     1−s                   e − e2ρt
Matching these variances defines the deterministic clock
                                      e2ρt − 1
(1.4)                      qρ (t) :=           ,    0 ≤ t ≤ 1,
                                       e2ρ − 1
so Var(Ztρ ) = Var(Zq0ρ (t) ). Early scoring shocks are discounted by subsequent mean
reversion, so the clock runs behind game time: qρ (t) < t between the endpoints.
Figure 3 illustrates this lag.
Theorem 1.1. The process Mqρ−1 (s) 0≤s≤1 is a Bass martingale.
                                           
                                   ρ

  The Brownian motion that drives the time-changed process is not B itself; it is
constructed in Section 3.
1.6. Delayed halftime. Since qρ (t) < t, the representation already suggests a
delayed halftime principle. In probit coordinates, the effective halftime is the unique
time t∗ at which Var(Ztρ∗ ) = 1, the Bass probit variance at ordinary halftime. Thus
                                               1 log cosh ρ
(1.5)                      t∗ = qρ−1 (1/2) =     +          .
                                               2     2ρ
                                                           √                    √
Corollary 1.2. Given p ∈ (0, 1) and z = Φ−1 (p), Ztρ∗ ∼ N ( 2 z, 1), so Φ(Ztρ∗ − 2 z)
is uniform on (0, 1). The unadjusted Mtρ∗ is uniform exactly when p = 1/2, or
                                                  ρ
equivalently z = 0. Moreover, t∗ > 1/2 and Var(Z1/2   ) = e−ρ .
    To pool games with different initial probabilities, we center each probit coordinate
at its effective-halftime mean. For an observed market price Pti and pregame price
pi , write z i = Φ−1 (pi ) and define the adjusted price Uti by
                                                    √
                                Uti = Φ Φ−1 (Pti ) − 2 z i .
                                                          
(1.6)
For a delayed Bass martingale this transform is uniform at t∗ for every initial
probability p.
1.7. Evidence across competitions. We first fit an OU score model using scores
and pregame quotes from 1,367 NBA games. The estimated mean-reversion rate
determines effective halftime through (1.5); the full-sample fit gives t∗ ≈ 0.6504, or
31.22 of the 48 regulation minutes. Figure 4 compares adjusted market prices in 904
games at ordinary halftime and near the effective halftime predicted from score fits
on other games. The prices are concentrated around the centre at ordinary halftime,
but their adjusted distribution is approximately uniform at the predicted later time.
   We then use a different approach for all six competitions: we estimate effective
halftime directly from market prices, as the time when the variance of the adjusted
                                                            DELAYED BASS MARTINGALES                                            5



                                             1
                                                           Bass clock q0(t) = t
                                                           Delayed clock, ρ = 0.65




                          Bass time qρ(t)   1/2




                                             0
                                                  0                                   1/2      t*                 1
                                                                             Game time t



                    Figure 3. The delayed Bass clock for ρ = 0.65. The clock reaches
                    1/2 at effective halftime t∗ ≈ 0.6522, later than the Bass benchmark
                    q0 (t) = t. The dotted guides compare the two times.

probit reaches one. We fit this time on training games and assess the distribution on
other games. The full-sample estimates range from 61.4% to 67.2% of regulation time.
Across the 5,240 games used for the comparison at both times, the adjusted probit
variance in each competition rises from 0.552–0.696 at ordinary halftime to 0.953–
1.087 near its fitted effective halftime, and the adjusted prices become approximately
uniform. Thus both approaches place effective halftime near two-thirds of regulation.
   Both comparisons use market prices as probability forecasts. Outcome-based
calibration checks provide supporting evidence for this interpretation in the sample
with 0.2 < p < 0.8 (Section 5.7). This is consistent with earlier evidence on the
calibration of prediction-market prices [13, 28, 33].


                        Ordinary halftime (24 min)                                          Predicted halftime (about 31 min)


          1.5
Density




          1.0


          0.5


          0.0
                0         .25                         .5          .75             1     0           .25    .5         .75       1
                                                               Adjusted win probability U

                              Uniform density                       Observed quotes            Model median and 95% range


                    Figure 4. Adjusted NBA prices at ordinary and score-predicted
                    effective halftime, for the same 904 games. Bars show observed
                    densities; points and whiskers show model medians and pointwise
                    95% simulation ranges. The dashed line is the uniform density.
                    Price rounding, endpoint limits and quote timing mean the ranges
                    need not be centred on one. See Section 5.3 for details.

1.8. Outline of the paper. The rest of the paper is organized as follows. Section 2
relates the construction to previous work. Sections 3 and 4 establish the information
clock and the stochastic-game equilibrium. Section 5 gives the NBA score calibration
6          J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


and extends the empirical comparison to all six competitions. Section 6 concludes
the paper.

                         2. Relation to the literature
2.1. Gaussian scores and the halftime principle. The Brownian score model
has a direct precedent in Stern [31], who derives win probabilities from the current
score and remaining time and compares the model with NBA results. Aldous [1]
formulates the halftime price principle and gives its elementary probabilistic proof:
independent, identically distributed, symmetric continuous score differences in the
two halves produce a uniform halftime win probability. The condition that a contest
is initially even does not suffice by itself. Our starting point is that, in market data,
the uniform distribution appears only later in the game, not at halftime.
    Motivated by NBA win-probability forecasts, Gelman [17] independently notes
uniform halftime histograms for an initially even Brownian score model. Gel-
man’s histograms are based on simulated model probabilities, whereas the delay
documented here appears in market prices.
    Archak and Ipeirotis [3] derive Gaussian conditional-probability dynamics from
latent ability diffusions, allow deterministic volatility to change the clock, and
compare their volatility predictions with InTrade data. Their model also gives a
uniform price distribution at variance-weighted halftime for an initially even contest.
In our model, the clock comes instead from mean reversion of the score, which we
derive from a stochastic game, and we compare the resulting delayed halftime across
competitions. For the NBA we can in addition fit the model to scores and pregame
prices alone and then test it against later market prices.
    The associated conditional-probability process is the Bernoulli case of the con-
struction of Bass [12]. The term Bass martingale is used in recent work on mul-
tidimensional existence [9], the Bass functional and its gradient flow [5, 10], and
geometric analogues [4]. Replacing the Brownian score by an OU score only changes
the deterministic weights with which the noise enters the final score. If time is mea-
sured by the fraction of the final-score variance revealed so far, the win martingale
becomes a Bass martingale. Other Gaussian score models can lead to the same
time change, so the law of the win martingale alone cannot tell how the scores are
actually generated.
2.2. Bounded Gaussian martingales and dynamic interpolation. A particu-
larly close connection is with the Φ-martingale of Jeanblanc and Vrins [19], developed
for bounded financial quantities, including conditional survival probabilities. Their
homogeneous process has diffusion coefficient φ(Φ−1 (m)), up to a constant scale.
Our clock representation yields
(2.1)
                                                  qρ′ (t)        2ρ
   dMtρ = γρ (t)φ Φ−1 (Mtρ ) dBt , γρ (t)2 =
                              
                                                           = 2ρ(1−t)    ,     t < 1.
                                                1 − qρ (t)  e        −1
Thus delayed Bass martingales belong to this known Gaussian bounded-martingale
family. The homogeneous Φ-martingale is obtained by using time s = − log(1−qρ (t)).
What is new here is the interpretation of this time change: it comes from mean
reversion of the score, and it can be compared with game time in data.
   Bass also has an optimal-transport interpretation. Stretched Brownian motion
is introduced in [8] through the martingale Benamou–Brenier problem. For a
deterministic initial value, its optimizer is the Bass martingale with the prescribed
terminal law. This optimization problem singles out one martingale connecting the
initial and the terminal law. Our score dynamics instead determine the speed at
                            DELAYED BASS MARTINGALES                                   7


which a given Bass martingale is run; the optimality of the Bass martingale says
nothing about its time changes.
   Entropy gives another selection principle. The classical Schrödinger problem min-
imizes relative entropy subject to endpoint constraints; see Léonard [24]. In the win-
martingale setting, Aldous’s maximum-entropy problem is solved in [6, 7] through
                                                                              √
specific relative entropy. The optimizer has diffusion coefficient sin(πm)/(π 1 − t),
which differs from (2.1) in its dependence on the current probability. Our clock is
derived from score dynamics; we do not claim that it is optimal for any entropy cri-
terion. These comparisons show that two modeling choices can be made separately:
the shape of the win martingale and the speed at which it is run.
2.3. Strategic play and the interpretation of prices. Score-dependent tactics
have independent support in sports modeling. Goldman and Rao [18] study how the
value of risk changes with the lead and time remaining, and compare the implied
shot-selection incentives with NBA play. Our game is simpler: teams control only
the drift of the score difference, not its volatility. Since payoffs are quadratic in the
lead and in effort, the equilibrium strategies are affine functions of the current score,
as is standard for linear-quadratic differential games [11]. The game shows which
preferences lead to a mean-reverting score. It does not show that teams actually
have these preferences, and it does not solve the game in which each team only
maximizes its probability of winning.
   The distinction between model probabilities and traded prices is equally relevant.
Wolfers and Zitzewitz [34] give conditions under which binary contract prices reflect
traders’ mean beliefs and explain the roles of risk preferences and belief heterogeneity.
Here M ρ is a conditional probability under the score model. Treating an observed
price as M ρ therefore requires assumptions about how the market prices the contract
and what information it has; in particular, the probabilities implied by prices need
not be the actual probabilities of the outcomes. We use market prices to test the
score model; whether the model predicts actual winners well is a separate question.
2.4. Dynamic forecasts and prediction-market evidence. Yeh, Rice, and Du-
bin [35] develop tools for evaluating continuously updated NBA forecasts, including
calibration and comparative predictive skill. Such tools measure forecasts against
actual results, whereas we compare a score model with market prices.
   Earlier, Page [27] documents exaggerated late-game comeback probabilities in
sports prediction markets.
   Recent work also studies the response of Kalshi prices to evolving game states.
Angelini and De Angelis [2] compare minute-by-minute prices with an out-of-sample
probability benchmark; they find that prices at first react only partly to new
information and then drift. Lee, Lee, and Lee [23] study trade-level responses to
scoring events in NBA and NFL contracts. They report short-horizon underreaction
and no robust net profit for their tested rule under conservative trading costs. They
study how fast prices react to news. We instead study, in six competitions, when
the distribution of prices reaches its halftime form, and, for the NBA, whether mean
reversion of the score explains this timing.

                            3. The information clock
Proof of Theorem 1.1. The unique solution to (1.2) is given by
                          Z t                 Z t
(3.1)             Xtρ = µ     e−ρ(t−u) du + σ     e−ρ(t−u) dBu .
                              0                    0
8           J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


To compute the conditional probability that X1ρ > 0, split the integrals at time t:
                                                     Z 1
                                   µ
(3.2)       X1ρ = e−ρ(1−t) Xtρ + (1 − e−ρ(1−t) ) + σ      e−ρ(1−u) dBu ,
                                   ρ                   t
where the last term is independent of Ft and Gaussian distributed with mean zero
               2   −2ρ(1−t)
and variance σ (1−e2ρ       )
                              . Consequently,
                                                      σ 2 (1 − e−2ρ(1−t) )
                                                                          
                                       µ
        X1ρ | Ft ∼ N e−ρ(1−t) Xtρ + (1 − e−ρ(1−t) ),                         ,
                                       ρ                       2ρ
and thus
                                   −ρ(1−t) ρ
                                            Xt + (µ/ρ)(1 − e−ρ(1−t) )
                                                                      
        ρ        ρ                   e
(3.3) Mt = P(X1 > 0 | Ft ) = Φ            p                             ,      t < 1.
                                         σ (1 − e−2ρ(1−t) )/(2ρ)
    Defining m := E[X1ρ ] = µ(1 − e−ρ )/ρ, s2 := Var(X1ρ ) = σ 2 (1 − e−2ρ )/(2ρ),
                                    Z t
                   Wqρ (t) := (σ/s)     e−ρ(1−u) dBu , t ∈ [0, 1],
                                               0
by direct computation, we get a compact formula
                                            q         
                       ρ
(3.4)               Mt = Φ (m/s + Wqρ (t) )/ 1 − qρ (t) .

  The process Ws is a martingale w.r.t. the filtration Gs := Fqρ−1 (s) , and ⟨W ⟩s = s.
Hence, (Ws ) is a Brownian motion with respect to (Gs ). Therefore, after time
change,                                            √
                      Mqρ−1 (s) = Φ (m/s + Ws )/ 1 − s
                                                           
                                  ρ

is equal in law to the Bass martingale M 0 with µ/σ = m/s as defined in (1.1).
                                                                                                    □
Proof of Corollary 1.2. According to (3.4), Ztρ = (m/s + Wqρ (t) )/
                                                                                     p
                                                                                      1 − qρ (t), and
hence
                                                               
                                           m/s         qρ (t)
(3.5)                   Ztρ ∼ N       p             ,            ,         t < 1.
                                          1 − qρ (t) 1 − qρ (t)
                                                                √
At qρ (t∗ ) = 1/2, Ztρ∗ is Gaussian distributed with mean 2 m/s and variance 1.
                   √
Hence Φ(Ztρ∗ − 2 m/s) is uniformly distributed on (0, 1). Since m/s = z, the
unadjusted Mtρ∗ = Φ(Ztρ∗ ) is uniform on (0, 1) if and only if Ztρ∗ ∼ N (0, 1), that is,
if and only if z = 0, or equivalently p = 1/2.
    Solving qρ (t∗ ) = 1/2 gives (1.5). Since qρ is strictly convex with qρ (0) = 0 and
qρ (1) = 1, we have qρ (1/2) < 1/2, hence t∗ > 1/2. Finally, qρ (1/2) = 1/(1 + eρ ), so
                    ρ
(3.5) gives Var(Z1/2   ) = e−ρ .                                                      □
   The decomposition of X1ρ (3.2) in the proof of Theorem 1.1 also identifies the
time change in (1.4) and the probit variance as
                        Var(E[X1ρ | Ft ])                              qρ (t)
             qρ (t) =                     ,          Var(Ztρ ) =                ,   t < 1.
                           Var(X1ρ )                                 1 − qρ (t)
Thus qρ (t) is the fraction of the variance of the final score that is explained by the
information available at time t. The score-to-probability map used √      in calibration is
(3.3). At ρ = 0, we have q0 (t) = t and Mt0 = Φ((Xt0 + µ(1 − t))/(σ 1 − t)).
                                                         ρ
   For initially even games, the concentration of M1/2       is directly visible. If G is
                                           √
standard normal and 0 < v < 1, then |Φ( v G) − 1/2| ≤ |Φ(G) − 1/2|. Therefore for
                                                      ρ
any ρ > 0 and a ∈ (1/2, 1), according to (3.5), P(M1/2     ∈ [1 − a, a]) ≥ Leb([1 − a, a]).
                          ρ
So the distribution of M1/2 is more concentrated than the uniform distribution over
                                DELAYED BASS MARTINGALES                                    9


[0, 1]. More generally, for z = 0 and 0 < t < 1, change of variables gives the density
of the distribution of Mtρ
                 s                                        
                   1 − qρ (t)              1        −1
                                                          2
        ft (m) =              exp    1−            Φ (m)       ,    0 < m < 1.
                     qρ (t)              2qρ (t)
  The parameter ρ also controls the decay of leading scores. With x̄ = µ/ρ, the
analogue of (3.2) on [t, t + h] gives
                               ρ
                            E[Xt+h − x̄ | Ft ] = e−ρh (Xtρ − x̄).
For equal teams, the conditional expected lead after time h is e−ρh Xtρ . The effective
halftime t∗ in (1.5) is a strictly increasing function of ρ, which increases from 1/2
as ρ ↓ 0 to 1 as ρ → ∞. Thus any t∗ in (1/2, 1) determines a unique positive ρ.

                   4. A stochastic game for score dynamics
   In this section, we show that our dynamic model of score difference (1.2) can be
interpreted as an equilibrium of a linear-quadratic stochastic game.
   Suppose that (Xt )t∈[0,1] , the difference in score in favor of team I, follows the
dynamics
(4.1)      dXt = (µ + uI (t, Xt ) − uII (t, Xt )) dt + σ dBt ,            X0 = x0 ∈ R.
Here µ ∈ R is the difference in strength between the two teams. The controls uI
and uII are real-valued measurable functions on [0, 1] × R representing the efforts of
teams I and II, respectively.
   For i ∈ {I, II}, let θi , Θi , ψi , Ψi , ri be positive coefficients. Team I aims to
maximize the expected utility
                          Z 1                                                    
                                      ψI         rI                          ΨI 2
       JI (uI , uII ) = E      θI Xt − Xt2 − (uI (t, Xt ))2 dt + ΘI X1 −       X1 ,
                            0          2         2                           2
while team II aims to maximize
                       Z 1                                                          
        I    II                       ψII 2 rII II              2              ΨII 2
  JII (u , u ) = E          −θII Xt −     X −       (u (t, Xt )) dt − ΘII X1 −    X .
                          0            2 t        2                             2 1
Here, θi and Θi describe how each team’s utility depends on the score difference,
while ri is the coefficient for the quadratic cost of control. In particular, ψi , Ψi > 0
mean that the further a team is ahead, the less incentive it has to extend its lead.
This is the main reason for the mean-reverting behavior.
Definition 4.1.       (i) A pair of measurable functions (uI , uII ) is admissible if
       there exists a unique strong solution to (4.1).
  (ii) A pair of admissible controls (uI∗ , uII∗ ) is said to be an equilibrium if
                     JI (uI∗ , uII∗ ) > −∞,           JII (uI∗ , uII∗ ) > −∞,
        and for any admissible Markov controls (uI , uII∗ ), (uI∗ , uII ),
              JI (uI∗ , uII∗ ) ≥ JI (uI , uII∗ ),   JII (uI∗ , uII∗ ) ≥ JII (uI∗ , uII ).
   It is well known that equilibria of linear-quadratic stochastic games are charac-
terized by Riccati equations. For completeness, we provide a concise argument. The
coupled Riccati equations are
                          pI (t)2    2pI (t)pII (t)
               ṗI (t) =           +                 − ψI ,             pI (1) = ΨI ,
                             rI           rII
(4.2)
                          pII (t)2    2pI (t)pII (t)
               ṗII (t) =          +                 − ψII ,           pII (1) = ΨII .
                             rII            rI
10           J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


The existence of solution to (4.2) follows from Freiling, Jank, and Abou-Kandil
[16, Section II], and the uniqueness follows from [32, Theorem 2.2]. With these
continuous coefficients, the following linear system also has a unique solution on
[0, 1].
                                                                       
                       pI (t) pII (t)                             qII (t)
         q̇I (t) =           +            qI (t) + pI (t) µ +               − θI ,     qI (1) = ΘI ,
                         rI       rII                              rII
(4.3)                                                                   
                       pI (t) pII (t)                               qI (t)
        q̇II (t) =           +            qII (t) + pII (t) µ +              + θII , qII (1) = −ΘII .
                         rI       rII                                 rI
The resulting equilibrium Markov controls are
                             qI (t) − pI (t)Xt∗                            pII (t)Xt∗ − qII (t)
(4.4)        uI∗ (t, Xt∗ ) =                     ,      uII∗ (t, Xt∗ ) =                        .
                                      rI                                           rII
Consequently, the equilibrium score difference satisfies
                                                                             
                   ∗          qI (t) qII (t)          pI (t) pII (t)          ∗
(4.5)          dXt = µ +              +          −           +             Xt dt + σ dBt .
                                 rI       rII           rI        rII
Proposition 4.2. The Markov controls (uI∗ , uII∗ ) defined in (4.4) form an equilib-
rium.
Corollary 4.3. Take r > 0, Θ > r|µ|, and set coefficients
                                                     rρ                      3rρ2
                 rI = rII = r,        ΨI = ΨII =        ,      ψI = ψII =         ,
                                                      2                       4
                                      ρ                      ρ
               ΘI = ΘII = Θ,            (Θ + rµ),
                                       θI =            θII = (Θ − rµ).
                                      2                      2
Then the equilibrium score difference (4.5) satisfies (1.2).
Proof of Proposition 4.2. We only prove the inequality JI (uI∗ , uII∗ ) ≥ JI (uI , uII∗ ).
The other one can be proved similarly. Let us take
                     σ2                                 qI (t)2
                                            
                                     qII (t)
             ċ(t) =    pI (t) − µ +           qI (t) −         , c(1) = 0,
                     2                rII                2rI
and the value function for team I when team II adopts the strategy uII∗
                                      1
                          V (t, x) = − pI (t)x2 + qI (t)x + c(t).
                                      2
The Riccati and linear equations (4.2), (4.3) imply that, for every a ∈ R,
                  σ2                                                    ψI   rI
                     Vxx (t, x) + µ + a − uII∗ (t, x) Vx (t, x) + θI x − x2 − a2
                                                     
    ∂t V (t, x) +
                  2                                                     2    2
          rI       I∗
                            2
     = − a − u (t, x) .
           2
Moreover, V (1, x) = ΘI x − Ψ2I x2 .
  Take an arbitrary admissible pair (uI , uII∗ ), with state dynamics
                      dXt = (µ + uI (t, Xt ) − uII∗ (t, Xt )) dt + σ dBt .
Then by direct computation
                         θ2   Θ2
       JI (uI , uII∗ ) = I + I
                        2ψ   2ΨI
                 "Z ( I            2              )                   2 #
                      1                                       
                        ψI       θI     rI I              Ψ I       Θ I
           −E               Xt −       + u (t, Xt )2 dt +      X1 −          .
                    0    2       ψI     2                 2         ΨI
                                  DELAYED BASS MARTINGALES                                       11


There is nothing to prove if JI (uI , uII∗ ) = −∞. If it is finite, each nonnegative term
inside the expectation is integrable. By elementary inequalities, we obtain
                         Z 1
                      E      (Xt2 + uI (t, Xt )2 ) dt + EX12 < ∞.
                              0
  Therefore by Itô’s formula, V (t, Xt ) is a semimartingale with an integrable drift
and a square-integrable martingale term. Taking expectations therefore yields
                                  Z 1                                          Z 1
                                                       σ2
E[V (1, X1 )] = V (0, x0 ) + E        ∂t V (t, Xt ) +      Vxx (t, Xt ) dt + E     Vx (t, Xt ) dXt ,
                                   0                    2                       0
and hence
                                           Z 1
                                      rI                                   2
      JI (uI , uII∗ ) = V (0, x0 ) − E          uI (t, Xt ) − uI∗ (t, Xt ) dt ≤ V (0, x0 ),
                                      2     0
with equality for uI = uI∗ . This completes the proof.                                           □
   We omit the direct proof of Corollary 4.3.

                           5. Calibration and empirical fit
    We examine the delayed halftime prediction in two methods. We first fit the
NBA score model using scores and Kalshi pregame market quotes, and then ask
whether its implied win probabilities agree with later market prices. In particular,
we check whether the adjusted market prices are approximately uniform at the
effective halftime predicted by this score fit. We then compare all six competitions
by estimating effective halftime directly from the variance of market prices on the
probit scale. This second approach uses market observations from training samples
to select the effective halftime, and observations from testing samples to assess the
distribution at that time. The NBA results allow us to compare the two approaches.
Both approaches use Kalshi prices as proxies for win probabilities: the score-based
fit uses pregame quotes, whereas the market-based approach also uses prices during
play. We assess the calibration of these prices against game outcomes in Section 5.7.
5.1. NBA data and validation design. The NBA sample contains 1,367 games
played on 224 dates, from 15 April 2025 to 19 April 2026. We obtain scores from the
versioned dataset of Moore [25] and historical one-minute candlesticks from Kalshi
[20]. From the official play-by-play, we retrieve the score at the start of regulation
and at the end of each of its 48 minutes of playing time, giving 49 score observations
per game. These candlesticks instead cover one minute of wall-clock time: their
clock continues to run during stoppages. All prices refer to a home-team win. For
each candlestick, we use the midpoint of the bid and ask at its end. We take the last
valid midpoint strictly before tip-off as pi . To compare prices with the model, we
associate each quote Pti with elapsed playing time and the recorded score difference
(t, Xtρ,i ) at that moment.
    To compare the NBA score models, we divide the sample into five folds, placing
all games on a given date in the same fold so that training and evaluation do not
share a day’s games. Using only information available before play, we balance the
groups by initial favourite strength, calendar month and season type (regular season,
preseason, playoffs or play-in tournament). We fit each model on four folds and
evaluate it on the remaining fold, repeating this procedure so that each game is
evaluated once. For the comparison of distributions at the two times, 904 games have
an accepted quote at both ordinary halftime and their effective halftime predicted
by the training fit.
12          J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


5.2. Calibration by pregame quote and score difference. We measure time
as a fraction of the 48-minute regulation game and let Xtρ,i be the home score
minus the away score, with X0ρ,i = 0. The OU score model has drift µi − ρXtρ,i and
diffusion coefficient σ. Within each fit, all games share the same ρ and σ, while
their strength parameters µi can differ.
   A single game’s score path provides limited information about its own underlying
drift. We therefore use Kalshi’s pregame quote as an external estimate of the
teams’ initial relative strength. For game i, write Mtρ,i for the model-implied win
probability at time t. We use the pregame quote as the starting value, so that
M0ρ,i = pi .
                    Rh
   Define dr (h) = 0 e−ru du for r ≥ 0, with d0 (h) = h. According to (1.3), the
condition M0ρ,i = pi then gives
                                              p
                                i      −1 i     d2ρ (1)
(5.1)                          µ = σΦ (p )              .
                                               dρ (1)
Thus µi is determined by ρ, σ and the pregame quote pi , rather than being an
additional free parameter. We estimate the two common parameters ρ, σ from the
one-minute score changes. For the normalized interval ∆ = 1/48, the OU model
gives the exact transition law
                   ρ,i
                       | Xtρ,i ∼ N e−ρ∆ Xtρ,i + µi dρ (∆), σ 2 d2ρ (∆) .
                                                                      
(5.2)            Xt+∆
We minimize the sum of the negative log densities in (5.2) over the 48 one-minute
transitions within each training game and then across training games,
                                            ρ,i               ρ,i            2
            XX  47 
                     1         2
                                          X(k+1)∆  − e−ρ∆ Xk∆     − µi dρ (∆) 
      min              log(2πσ d2ρ (∆)) +                                       ,
    ρ≥0,σ>0
             i
                     2                               2σ 2 d2ρ (∆)
               k=0

where µ is a function of pi , ρ, σ as in (5.1). We fit the Brownian benchmark by
        i

the same procedure with ρ = 0. In this calibration we only use pregame quotes
and score differences. In what follows, we use “OU” to refer to the score model; its
associated win-probability process is the delayed Bass martingale.
   The full-sample estimates give ρ = 0.6412 and σ = 18.4027, so the fitted score
process has positive mean reversion. By (1.5), its effective halftime is t∗ ≈ 0.6504,
corresponding to 31.22 of the 48 regulation minutes. Across the five training fits,
ρ ranges from 0.6167 to 0.6852 and effective halftime from 30.97 to 31.65 minutes,
indicating that these estimates are stable across the folds. Sections 5.3 and 5.4
examine whether this score fit also describes the adjusted market-price distribution
at effective halftime and agrees with market prices throughout play.
5.3. The delayed halftime distribution. We now check whether adjusted market
prices are approximately uniform near the effective halftime predicted by the score
model, and compare them with prices at ordinary halftime. Each game uses the fit
from the other four folds, so games in the same fold share fitted parameters and
t∗ . To account for their different
                           √        pregame  probabilities, we use the adjustment in
(1.6), Uti = Φ Φ−1 (Pti ) − 2 Φ−1 (pi ) , where Pti is the observed home-team market
                                       

midpoint. Under the model, the adjusted probability is uniform at effective halftime
for every initial probability.
    The results show that, at ordinary halftime, the adjusted prices are more con-
centrated than the uniform distribution: their variance is 0.0550, below 1/12, and
their Kolmogorov–Smirnov (KS) distance from the uniform distribution is 0.0993.
Near t∗ , the distribution is much closer to the uniform distribution, with variance
0.0798 and KS distance 0.0263. The remaining variance shortfall may partly reflect
                                                              DELAYED BASS MARTINGALES                           13


price rounding, so we next compare the observations with a model reference that
accounts for how prices are recorded.
    In NBA samples, Kalshi bid and ask prices are quoted in one-cent increments.
Their midpoints therefore lie on a 0.005 grid, with observed endpoints 0.005 and 0.995.
Rounding and these limits change the distribution after the nonlinear adjustment in
(1.6). The effect depends on the initial probability and can be substantial near an
endpoint, making some tail values of the adjusted price harder to attain. Therefore,
we simulate model-implied probabilities for each game at its actual quote time,
round and cap them in the same way, and apply the same halftime adjustment. This
gives a simulated reference that accounts for price rounding and the small shifts in
quote timing.
    Across 4,000 simulated samples, the variance of the adjusted prices has median
0.0790 and central 95% range [0.0744, 0.0836], which contains the variance of 0.0798
observed in the market data. At effective halftime, all ten observed bin densities also
lie within their respective pointwise 95% simulation ranges (Figure 4, right panel).
These results support the predicted delayed-halftime pattern in NBA market prices.
5.4. Fit beyond a single marginal. We next examine whether the OU-implied
probabilities agree with Kalshi prices throughout play, rather than only near effective
halftime. We measure agreement by the market mean absolute error (MAE), the
average absolute difference between model probabilities and observed market prices,
expressed in percentage points (pp). We compare the Brownian and OU baselines
on the same testing samples. To compute MAE, we first average over a game’s valid
quotes during active play between minutes 1 and 47, then average across games.
The OU model reduces the market MAE from 2.95 pp for the Brownian model to
2.02 pp, a reduction of 31.45% (Figure 5).

                                                                                                       BM
             Mean absolute price difference (pp)




                                                   3.25
                                                                                                       OU
                                                   3.00

                                                   2.75

                                                   2.50

                                                   2.25

                                                   2.00

                                                   1.75

                                                   1.50
                                                          0     12              24                36        48
                                                                     Elapsed regulation minutes



        Figure 5. Mean absolute gaps between market prices and Brown-
        ian/OU model probabilities, by four-minute interval. Each game
        receives equal weight within an interval.

   Quote rounding, trading noise and reaction delays may contribute to the remaining
gap. Prices may also reflect possession or unexpected events omitted from the score
model. Therefore, the MAE need not arise entirely from systematic shortcomings of
the OU specification.
5.5. Market-price calibration across competitions. We next ask whether the
delayed halftime pattern extends beyond the NBA. We compare NBA and WNBA
basketball, NCAA men’s and women’s basketball, NFL American football and NHL
ice hockey. In total, the matched sample contains 13,323 games played between
April 2025 and November 2026. Kalshi coverage is incomplete and differs across
14          J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


competitions, so these samples do not cover the same calendar period or complete
seasons. Prices come from Kalshi [21]. Scores come from Moore [25] for the NBA,
from SportsDataverse [30] for the WNBA and NCAA, from nflverse [26] for the
NFL and from ESPN [15] for the NHL.
    In each competition, we observe prices in the same way as in the NBA comparison.
To read the price at a given time, such as t = 1/2 or t = t∗ , we take the latest valid
candlestick completed during active play strictly before that time, and require it to
be no more than half a regulation minute old. All six competitions use five folds,
placing all games on a date in the same fold, and the effective halftime used for a
game is fitted on the other four folds.
    We retain the notation Pti and pi for market and pregame prices. For this market-
based fit, all six competitions use the pregame-quote restriction 0.2 < p < 0.8,
supported by the calibration checks in Section 5.7. This restriction also reduces the
effect of rounding near zero and one, as discussed in Section 5.3.
    Here we estimate effective halftime directly from market prices, rather than from
                                                                                   √ a
score-model fit. With z i = Φ−1 (pi ), define the adjusted probit Rti = Φ−1 (Pti )− 2 z i ,
so that Uti = Φ(Rti ) as in (1.6). In the delayed Bass model, Rti∗ is standard normal
regardless of the initial probability. Separately for each competition, we therefore
estimate t∗ as the time when the sample variance of R across the training games
reaches one.
    To locate this time, we compute the training-sample variance on a grid from 25%
to 90% of regulation, in steps of 0.625 percentage points. Both sampling noise and
changes in the available games make the empirical variance curve locally noisy and
non-monotonic. We therefore fit a nondecreasing curve by isotonic regression. The
first point at which this fitted curve reaches one, with linear interpolation between
neighbouring grid points, defines t∗ .
    Matching the variance of R to 1 does not imply that R is standard normal, or
equivalently that U is uniform. As additional checks on the validation games, we
therefore examine the mean of R and compare the distribution of U with the uniform
law using the KS distance.
5.6. Validation across competitions. Table 1 reports the resulting sample sizes
and fitted effective halftimes. Of 13,323 matched games, 8,998 satisfy the pregame-
quote restriction. Among these, 5,240 have valid prices both at ordinary halftime
and at their fitted effective halftime.

 Competition      Matched games      Initial range   Both times   t∗ (%)   Fold range (%)
 NBA                         1,367          1,052           695     65.6        64.9–66.0
 WNBA                          627            475           323     63.8        61.9–64.6
 NCAA men                    5,205          3,220         2,103     64.6        64.2–64.9
 NCAA women                  4,019          2,196         1,139     66.1        64.6–67.0
 NFL                           400            350           212     67.2        66.1–69.0
 NHL                         1,705          1,705           768     61.4        59.8–61.7
         Table 1. Common samples and effective halftimes. Initial range
         means 0.2 < p < 0.8. Both times counts games with a valid quote
         at ordinary halftime and at their fitted effective halftime. All counts
         refer to games. The t∗ column gives the full-sample variance fit;
         fold ranges summarize the five training fits.


   Figure 6 compares, for these games, the distribution of the adjusted price U at
ordinary halftime, t = 1/2, and at the fitted effective halftime, t = t∗ . At t = 1/2,
the adjusted prices are more concentrated than a uniform distribution in all six
                                                                    DELAYED BASS MARTINGALES                                                       15


                                                      NBA                                  WNBA                                 NCAA men
                                             t * = 65.6%, n = 695                  t * = 63.8%, n = 323                  t * = 64.6%, n = 2, 103
                                   1.0




                                   0.5
 Empirical distribution function




                                   0.0



                                                 NCAA women                                 NFL                                    NHL
                                            t * = 66.1%, n = 1, 139                t * = 67.2%, n = 212                   t * = 61.4%, n = 768
                                   1.0




                                   0.5




                                   0.0
                                      0.0             0.5             1.0    0.0             0.5            1.0    0.0             0.5             1.0
                                                                            Adjusted probability U

                                                         50% of regulation            Training-fitted t *         Uniform benchmark



                                         Figure 6. A delayed halftime pattern across six competitions.
                                         For the same games, each panel shows the empirical distribution
                                         function of the adjusted price U at ordinary halftime and at the
                                         effective halftime t∗ , fitted on the other four folds. The diagonal is
                                         the uniform reference.

competitions: the variance of the adjusted probit R lies between 0.552 and 0.696,
well below one (Table 2). The fitted effective halftimes are later than 1/2. In the
four basketball competitions they lie near two-thirds of regulation: 65.6% in the
NBA, 63.8% in the WNBA, 64.6% in NCAA men’s basketball and 66.1% in NCAA
women’s basketball, or approximately 31.5, 25.5, 25.8 and 26.4 minutes. The NFL
and NHL show a similar delay, at 67.2% and 61.4% of regulation. At t = t∗ , the
adjusted prices are broadly flat (Figures 1 and 6): the variance of R lies between
0.953 and 1.087, its mean is close to zero, and the KS distance of U from uniform is
smaller than at t = 1/2 in every competition.

                                                                   Var(R)                       R                 KS distance of U
                                         Competition           t = 0.5 t = t∗            t = 0.5 t = t∗           t = 0.5   t = t∗
                                         NBA                     0.553        1.037       -0.022      -0.014      0.0844        0.0166
                                         WNBA                    0.566        1.087        0.052       0.059      0.0996        0.0361
                                         NCAA men                0.585        0.984       -0.030      -0.028      0.0841        0.0170
                                         NCAA women              0.577        1.019       -0.007       0.020      0.0837        0.0185
                                         NFL                     0.552        0.953       -0.015      -0.018      0.1028        0.0341
                                         NHL                     0.696        0.980       -0.066      -0.054      0.0688        0.0455
                                         Table 2. Diagnostics on the same validation games at both times.
                                         Variances are computed with Bessel’s correction; the mean columns
                                         give sample averages. KS denotes distance from the continuous
                                         uniform law.
16         J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


   Because the NBA is included in both approaches, we can check whether the two
estimates of its effective halftime are consistent. The score-based fit, which does
not use any prices after the start of a game, predicts an effective halftime of 31.22
minutes, or about 65.0% of regulation; the market-variance fit places it at 65.6%.
The two estimates are close, which provides indirect support for using market prices
as informative probability proxies in this comparison.
5.7. Do Kalshi prices calibrate win probabilities? At the start of this section,
we assumed that Kalshi prices are accurate win probabilities: the score-based
approach for the NBA uses the pregame price p, and the market-based approach
across competitions uses prices throughout the game. We now test this assumption
against the actual results of the games.
   For each of the 13,323 games described in Section 5.5, let Y be the payout of the
home team’s contract. A necessary condition for an accurate price P is E[Y | P ] = P ;
prices with this property are called calibrated. We therefore fit the probit regression
                            E[Y | P ] = Φ α + β Φ−1 (P )
                                                         
(5.3)
by maximum likelihood [14]. Calibrated prices correspond to α = 0 and β = 1. A
slope β > 1 means that prices are too close to one-half, and β < 1 means that they
are too extreme. We test (α, β) = (0, 1) with a Wald test based on robust standard
errors; when several prices from the same game are pooled, the standard errors are
clustered by game.

         Competition      Games    Mean p    Home wins       β̂ (s.e.)   p-value
         NBA               1,367     0.556        0.557   1.01 (0.06)      0.98
         WNBA                627     0.549        0.558   0.91 (0.09)      0.52
         NCAA men          5,205     0.653        0.651   1.02 (0.03)      0.75
         NCAA women        4,019     0.600        0.602   1.02 (0.03)      0.64
         NFL                 400     0.554        0.530   0.96 (0.13)      0.53
         NHL               1,705     0.538        0.531   0.96 (0.13)      0.83
         All              13,323     0.604        0.604   1.01 (0.02)      0.76
         0.2 < p < 0.8     8,998     0.537        0.536   0.92 (0.03)      0.07
        Table 3. Pregame prices and results. Mean p: mean pregame
        price of the home team; home wins: mean payout of the home
        contract. β̂: slope in (5.3) with robust standard error; p-value:
        Wald test of (α, β) = (0, 1).


   Table 3 reports, for each competition and for all games pooled, the number of
games, the mean pregame price of the home team, the frequency of home wins, and
the estimated slope with the p-value of the Wald test. In every competition, the
mean price and the frequency of home wins differ by less than 2.5 percentage points,
and the test does not reject calibration. Pooled over all games, the mean price
is 0.604, the home team wins 60.4% of the games, and β̂ = 1.01 (0.02). Pregame
prices, at t = 0, are therefore accurate probability forecasts in this sense.
   For prices during the game, we use 25%, 50% and 75% of regulation and each
competition’s effective halftime t∗ from Table 1. The results are presented in Table 4.
Over all games, the slope exceeds one at every time and the test rejects calibration
at the 5% level. The deviation comes from games with a clear pregame favourite, in
which prices during the game are too close to one-half. This is the favourite–longshot
bias documented for betting and prediction markets [13, 28, 29]. When we restrict
the initial strength difference to 0.2 < p < 0.8, the slopes lie between 1.00 and
1.03 and no test rejects; stacking the four times (26,897 prices from 8,901 games)
                            DELAYED BASS MARTINGALES                                  17


                           All games                        0.2 < p < 0.8
         Time    Prices      β̂ (s.e.)   p-value   Prices       β̂ (s.e.)   p-value
         25%      9,453   1.06 (0.02)       0.02   6,508    1.00 (0.03)       0.56
         50%     10,077   1.08 (0.02)    < 0.001   7,041    1.01 (0.02)       0.71
         t∗       9,389   1.06 (0.02)      0.006   6,636    1.02 (0.02)       0.66
         75%      9,389   1.06 (0.02)      0.001   6,712    1.03 (0.02)       0.30
        Table 4. Prices during the game, pooled over the six competitions.
        Time: fraction of regulation; t∗ is each competition’s effective
        halftime (Table 1). Prices: games with a usable price at that time.


gives β̂ = 1.02 (0.02). This justifies restricting the cross-competition comparison in
Sections 5.5 and 5.6 to games with 0.2 < p < 0.8.
   These results agree with earlier evidence that prediction-market prices are good
probability forecasts shortly before settlement, including on Kalshi [13, 28]. For
further evidence on the accuracy and calibration of prediction markets, see Wolfers
and Zitzewitz [33] and Le [22].

                                   6. Conclusion
    We have introduced delayed Bass martingales to describe a systematic departure
from Aldous’s halftime principle. When the score difference is mean reverting,
its win martingale follows the Bass martingale with a deterministic time change.
Effective halftime occurs when half of the final-score variance has been revealed,
and the adjusted win probability is then exactly uniformly distributed. A quadratic
stochastic game provides one mechanism for these dynamics: in the constructed
equilibrium, trailing teams increase their scoring effort while leaders moderate it.
    The empirical evidence supports this delayed-halftime prediction. In the NBA,
a model fitted to scores and pregame quotes predicts effective halftime near 31
minutes, where adjusted market prices are approximately uniform, and gives a closer
fit to prices throughout play than the Brownian benchmark. The market-based
comparison across six competitions provides further support: adjusted prices become
approximately uniform near two-thirds of regulation time. These results support
delayed Bass martingales as a parsimonious benchmark model for the evolution of
win probabilities in sports games.

                                     References
 [1] Aldous, D. J. (2013). Using prediction market data to illustrate undergraduate
     probability. The American Mathematical Monthly, 120, 583–593. doi:10.4169/
     amer.math.monthly.120.07.583.
 [2] Angelini, G., & De Angelis, L. (2026). When do markets fully process public
     information? Evidence from real-time prediction markets. arXiv preprint.
     arXiv:2606.07811v1.
 [3] Archak, N., & Ipeirotis, P. G. (2009). Modeling volatility in prediction markets.
     In Proceedings of the 10th ACM Conference on Electronic Commerce (pp. 275–
     284). New York, NY: Association for Computing Machinery. doi:10.1145/
     1566374.1566414.
 [4] Backhoff, J., Loeper, G., & Obłój, J. (2025). Geometric martingale Benamou–
     Brenier transport and geometric Bass martingales. Proceedings of the American
     Mathematical Society, 153 (11), 4945–4960. doi:10.1090/proc/17252.
18         J. BACKHOFF-VERAGUAS, M. BEIGLBÖCK, G. LIU, AND X. ZHANG


 [5] Backhoff, J., Pammer, G., & Schachermayer, W. (2025). The L2 gradient
     flow of the Bass functional in martingale optimal transport. Mathematics and
     Financial Economics, 19, 665–686. doi:10.1007/s11579-025-00395-1.
 [6] Backhoff, J., Wang, Z., & Zhang, X. (2024). Exciting games and Monge–Ampère
     equations. arXiv preprint. arXiv:2412.01995.
 [7] Backhoff-Veraguas, J., & Beiglböck, M. (2024). The most exciting game. Elec-
     tronic Communications in Probability, 29, paper no. 6, 1–12. doi:10.1214/
     24-ECP574.
 [8] Backhoff-Veraguas, J., Beiglböck, M., Huesmann, M., & Källblad, S. (2020).
     Martingale Benamou–Brenier: A probabilistic perspective. The Annals of
     Probability, 48, 2258–2289. doi:10.1214/20-AOP1422.
 [9] Backhoff-Veraguas, J., Beiglböck, M., Schachermayer, W., & Tschiderer, B.
     (2026). Existence of Bass martingales and the martingale Benamou–Brenier
     problem in Rd . The Annals of Probability, 54 (5), 2216–2263. doi:10.1214/
     25-AOP1800.
[10] Backhoff-Veraguas, J., Schachermayer, W., & Tschiderer, B. (2025). The Bass
     functional of martingale transport. The Annals of Applied Probability, 35 (6),
     4282–4301. doi:10.1214/25-AAP2221.
[11] Başar, T., & Olsder, G. J. (1999). Dynamic noncooperative game theory (2nd
     ed., Classics in Applied Mathematics, Vol. 23). Philadelphia, PA: Society for
     Industrial and Applied Mathematics. doi:10.1137/1.9781611971132.
[12] Bass, R. F. (1983). Skorokhod imbedding via stochastic integrals. In J. Azéma &
     M. Yor (Eds.), Séminaire de Probabilités XVII 1981/82 (Lecture Notes in Math-
     ematics, Vol. 986, pp. 221–224). Berlin: Springer. doi:10.1007/BFb0068318.
[13] Bürgi, C., Deng, W., & Whelan, K. (2025). Makers and takers: The economics
     of the Kalshi prediction market (UCD Centre for Economic Research Working
     Paper WP25/19; also CESifo Working Paper No. 12122). Dublin: University
     College Dublin. Working paper.
[14] Cox, D. R. (1958). Two further applications of a model for binary regression.
     Biometrika, 45, 562–565. doi:10.2307/2333203.
[15] ESPN. (2026). NHL game summaries and scoreboards [Public data feeds].
     Archived November 4, 2026. Example archived game-summary endpoint.
[16] Freiling, G., Jank, G., & Abou-Kandil, H. (1996). On global existence of
     solutions to coupled matrix Riccati equations in closed-loop Nash games. IEEE
     Transactions on Automatic Control, 41 (2), 264–269. doi:10.1109/9.481532.
[17] Gelman, A. (2026, June 16). The New York Knicks and the martingale property
     of calibrated probability forecasts (with some simulation and R code). Statistical
     Modeling, Causal Inference, and Social Science [Blog post]. Post and discussion.
[18] Goldman, M., & Rao, J. M. (2013). Live by the three, die by the three? The
     price of risk in the NBA. Paper presented at the 7th Annual MIT Sloan Sports
     Analytics Conference, Boston, MA, March 1–2. Conference paper.
[19] Jeanblanc, M., & Vrins, F. (2018). Conic martingales from stochastic integrals.
     Mathematical Finance, 28, 516–535. doi:10.1111/mafi.12147.
[20] Kalshi. (2026a). Historical market candlesticks [Data set and API documenta-
     tion]. Retrieved October 15, 2026, from Historical-candlestick endpoint docu-
     mentation.
[21] Kalshi. (2026b). Game-winner markets and historical market candlesticks [Data
     and API documentation]. Cross-competition collection archived November 4,
     2026. Historical-candlestick endpoint documentation.
[22] Le, N. A. (2026). Decomposing crowd wisdom: Domain-specific calibration
     dynamics in prediction markets. arXiv preprint. arXiv:2602.19520v2.
                            DELAYED BASS MARTINGALES                                19


[23] Lee, S., Lee, Y., & Lee, J. (2026). Underreaction, salience, and hot-hand
     beliefs in sports prediction markets: Evidence from Kalshi NBA and NFL
     event contracts. Journal of Behavioral and Experimental Finance, 52, 101259.
     doi:10.1016/j.jbef.2026.101259.
[24] Léonard, C. (2014). A survey of the Schrödinger problem and some of its con-
     nections with optimal transport. Discrete and Continuous Dynamical Systems,
     34, 1533–1574. doi:10.3934/dcds.2014.34.1533.
[25] Moore, E. A. (2026). NBA dataset: Box scores and stats (1947–today) (Version
     515) [Data set]. Kaggle. Retrieved October 15, 2026, from Dataset page.
[26] nflverse. (2026). 2025 and 2026 play-by-play data [Data set]. Archived November
     4, 2026. Versioned play-by-play releases, nflreadr loader documentation.
[27] Page, L. (2012). ‘It ain’t over till it’s over.’ Yogi Berra bias on prediction
     markets. Applied Economics, 44, 81–92. doi:10.1080/00036846.2010.498578.
[28] Page, L., & Clemen, R. T. (2013). Do prediction markets produce well-calibrated
     probability forecasts? The Economic Journal, 123 (568), 491–513. doi:10.1111/
     j.1468-0297.2012.02561.x.
[29] Snowberg, E., & Wolfers, J. (2010). Explaining the favorite-long shot bias: Is
     it risk-love or misperceptions? Journal of Political Economy, 118 (4), 723–746.
     doi:10.1086/655844.
[30] SportsDataverse. (2026). ESPN WNBA and men’s and women’s college bas-
     ketball play-by-play releases [Data sets]. Archived November 4, 2026. WNBA
     releases, NCAA men’s releases, NCAA women’s releases.
[31] Stern, H. S. (1994). A Brownian motion model for the progress of sports
     scores. Journal of the American Statistical Association, 89, 1128–1134. doi:
     10.1080/01621459.1994.10476851.
[32] Teschl, G. (2012). Ordinary differential equations and dynamical systems (Grad-
     uate Studies in Mathematics, Vol. 140). Providence, RI: American Mathematical
     Society. doi:10.1090/gsm/140.
[33] Wolfers, J., & Zitzewitz, E. (2004). Prediction markets. Journal of Economic
     Perspectives, 18 (2), 107–126. doi:10.1257/0895330041371321.
[34] Wolfers, J., & Zitzewitz, E. (2006). Interpreting prediction market prices as
     probabilities (NBER Working Paper No. 12200). Cambridge, MA: National
     Bureau of Economic Research. doi:10.3386/w12200.
[35] Yeh, C.-K., Rice, G., & Dubin, J. A. (2022). Evaluating real-time probabilistic
     forecasts with application to National Basketball Association outcome pre-
     diction. The American Statistician, 76, 214–223. doi:10.1080/00031305.2021.
     1967781.
  (J. Backhoff-Veraguas and M. Beiglböck) Faculty of Mathematics, University of Vienna,
Oskar-Morgenstern-Platz 1, 1090 Vienna, Austria
  Email address, J. Backhoff-Veraguas: julio.backhoff@univie.ac.at
  Email address, M. Beiglböck: mathias.beiglboeck@univie.ac.at

  (G. Liu) Georgia Institute of Technology, GA, USA
  Email address: gliu361@gatech.edu

   (X. Zhang) Department of Finance and Risk Engineering, Tandon School of Engineer-
ing, New York University, Brooklyn, NY, USA
   Email address: xz1662@nyu.edu
