<!-- source: library/preprints/arXiv/2026/2026 - Volatility in Prediction Markets A Structural Approach - Xi et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.08199 -->
<!-- authors: Weiye Xi, Ciamac C. Moallemi, Mallesh Pai, Shouqiao Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Volatility in Prediction Markets: A Structural Approach

                                                     Volatility in Prediction Markets: A Structural Approach∗

                                                      Weiye Xi†         Ciamac C. Moallemi‡               Mallesh Pai§         Shouqiao Wang¶




                                                                                               Abstract
arXiv:2607.08199v3 [q-fin.TR] 13 Oct 2026




                                                      Forward-looking volatility forecasts are central inputs to derivatives pricing, market making,
                                                  risk management, and volatility-linked trading strategies, with ARCH and GARCH models
                                                  serving as the canonical workhorses. Such models are natural in standard asset markets, where
                                                  prices are positive-valued stochastic processes and volatility is typically inferred from return
                                                  dynamics. Prediction markets have a different structure: prices are bounded probabilities,
                                                  payoffs are binary, and contracts resolve at known deadlines.
                                                      We develop and estimate a volatility model tailored to binary prediction markets. The model
                                                  combines two economic mechanisms: a Wright-Fisher deadline-resolution component, captur-
                                                  ing how remaining binary uncertainty is forced to resolve over time, and a Glosten-Milgrom
                                                  order-flow component, capturing volatility from informed trading as reflected in spreads and
                                                  volume. Using a large panel of Kalshi contracts, we show that these structural variables carry
                                                  substantial forecasting power. Plain ARCH/GARCH benchmarks are dominated by structural
                                                  specifications; scaling the structural variance by a GARCH multiplier gives the best overall fore-
                                                  casts.The two layers play distinct roles: the structural term sets the level of conditional variance,
                                                  while the GARCH recursion corrects the timing of interval violations.The model also provides
                                                  an interpretable measurement framework: volatility is highest near fifty-fifty prices, rises near
                                                  resolution, and varies across categories with the timing and discreteness of information arrival.
                                                  Economics contracts are closer to smooth deadline-resolution dynamics, while sports contracts
                                                  exhibit more event-concentrated, jump-like behavior. Across major categories, re-estimating the
                                                  model within each category does not improve out-of-sample performance, suggesting that the
                                                  pooled structural specification transfers beyond the headline result.

                                            JEL classification: G14, G17, C58, D84.


                                            1.    Introduction
                                            Prediction-market prices are increasingly used as real-time probability forecasts for economic, po-
                                            litical, weather, sports, and entertainment events. Exchange-traded platforms such as Kalshi and
                                            Polymarket have grown substantially in the past several years, with recent financial press coverage
                                            documenting rapid increases in trading volume [The Wall Street Journal, 2026]. Prediction-market
                                            prices are now routinely referenced as market-implied probabilities. However, a price is only a level
                                            forecast: it says what the market currently believes, not how likely that belief is to change. A
                                            contract trading at a given price may represent a stable consensus of genuine uncertainty, or it may
                                               ∗
                                                 CCM is supported by the Briger Family Digital Finance Lab at Columbia University. CCM is a research advisor
                                            for Paradigm and Uniswap Labs.
                                               †
                                                 Columbia University. wx2305@columbia.edu.
                                               ‡
                                                 Columbia University, Paradigm, and Uniswap Labs. ciamac@gsb.columbia.edu.
                                               §
                                                 Tempo Labs. mallesh.pai@gmail.com.
                                               ¶
                                                 Columbia University. shwang27@gsb.columbia.edu.


                                                                                                   1

sit immediately before an information event that is likely to move the price sharply. Distinguishing
these two cases requires a forward-looking model of conditional volatility, not a backward-looking
realized-volatility summary.
     Volatility forecasts matter because decisions depend on how much prices may move, not just
where they are now. Market makers, who offer to buy and sell contracts, use these forecasts to
choose their quoted prices and how much they are willing to trade: larger anticipated price move-
ments increase the risk of holding contracts between trades. Traders face a related problem when
deciding how large a position to take. The same position can produce small or large fluctuations
in profit and loss depending on price volatility, so a limit on acceptable risk translates into dif-
ferent position sizes as predicted volatility changes. These considerations matter even for traders
who agree on an event’s probability, because they may need to sell before the outcome is known.
Beyond trading, users who rely on prediction-market probabilities to make decisions need to as-
sess how much those probabilities might change over their decision horizon. Forecasting volatility
therefore supports both the operation of prediction markets and the use of their prices as forecasts.
     The prediction-market setting, however, is different from the standard asset-market setting.
ARCH and GARCH models are natural workhorses for volatility forecasting in ordinary financial
assets, where prices are positive-valued stochastic processes and volatility is typically inferred from
return dynamics [Engle, 1982, Bollerslev, 1986]. A prediction-market contract instead has a price
that is a bounded probability, a payoff that is binary, and a resolution date that is known in
advance. These features impose structure that the former models do not encode. Order-book
variables add further information, since spreads and trading activity reflect adverse selection and
informed trading.
     In this paper, we develop a structural volatility model tailored to this setting. Suppressing the
hourly index, the baseline specification writes conditional variance as the sum of two components:

                                       pt (1 − pt )                               s2t
                        h2t =                                 +K·         ν(Vt ) ·
                                            τt                            |    {z 4}
                                       |    {z    }
                                deadline-resolution channel         adverse-selection channel

The first term is a Wright-Fisher deadline-resolution (DR) component: it captures how remaining
binary uncertainty, pt (1−pt ), is released over the time left to resolution, τt . Here pt is the prediction-
market price. The second term is a Glosten-Milgrom adverse-selection (AS) component: it links
bid-ask spreads (st ) to trade-level adverse-selection variance and scales this variance by a monotone
transformation of trading activity (ν(Vt )). The parameter K governs the strength of the adverse-
selection channel. We refer to this model as DR-AS.
    Empirically, we construct an hourly panel of Kalshi binary contracts from August 2021 through
April 2026. For each contract-hour, we measure the market-implied probability, bid-ask spread,
trading volume, and time to resolution before the next-hour price is realized. Our headline ex-
ercise forecasts the one-hour-ahead volatility of the probability, that is, the conditional standard
deviation of the next-hour price change. Each month, we fit the models on all prior observations
and test them on that month’s contract-hours, yielding roughly 6.8 million out-of-sample forecasts.
Because conditional variance is not directly observed, we evaluate each volatility forecast through
the prediction interval it implies for the next-hour price. We score these intervals using the Winkler
interval score [Winkler, 1972], which penalizes intervals that are too wide as well as intervals that
miss the realized price, with interval endpoints calibrated from each model’s own out-of-sample
standardized innovations rather than a Gaussian multiplier. As a complementary loss on the vari-
ance forecast itself, we also report the QLIKE loss, both against squared price changes and against
an intraday realized-variance target.


                                                         2

    We compare DR-AS with a broad set of structural, dynamic, and hybrid specifications. Plain
ARCH/GARCH benchmarks lag the structural specifications: the pure deadline-resolution com-
ponent already improves substantially on those generic benchmarks, DR-AS with concave volume
scaling is the strongest structural specification, and GARCH × DR-AS, which scales DR-AS by a
GARCH(1,1) multiplier, is the best overall model. In headline numbers, the one-parameter struc-
tural specification outperforms a plain GARCH(1,1) by 15% on the volume-weighted interval score.
Under the QLIKE loss [Patton, 2011], a likelihood-based loss that is robust to noise in the volatility
proxy, the structural forecast assigns roughly twice the per-hour likelihood of plain GARCH to the
realized price changes. Relative to the Archak–Ipeirotis benchmark, the closest existing model,
DR-AS improves the interval score by 8% and assigns 14 times the per-hour likelihood to the re-
alized price changes, largely because the probit-Brownian shape lets the variance collapse near the
price boundaries; with GARCH dynamics on both sides, GARCH × DR-AS improves the interval
score by 9% and the likelihood ratio is 1.9.
    Another benefit of our model is that it decomposes conditional variance into interpretable
components. Volatility is highest near fifty-fifty prices, where binary outcome uncertainty p(1 − p)
peaks, and intensifies as resolution approaches, consistent with the 1/τ deadline-resolution scaling;
both patterns are visible in model-free univariate binning (Section 3.4). Spreads and volume are
weaker drivers in isolation, but jointly, through the order-flow term, they capture microstructure
volatility outside the deadline channel (Section 4).
    Finally, we show that the globally fitted GARCH × DR-AS specification is the best or statisti-
cally indistinguishable from the best volatility predictor in most major Kalshi categories, including
Sports, Politics, Economics, Elections, and Entertainment, which span the bulk of the panel. Al-
though categories differ in absolute volatility level and modeling difficulty, re-estimating parameters
within each category makes out-of-sample performance worse on most of the traded volume.
    The rest of the paper is organized as follows. Section 2 derives the structural model. Section 3
describes the Kalshi panel, the specifications, and the interval-score evaluation. Section 4 reports
the main forecast comparison, Section 5 examines category heterogeneity and portability, and
Section 6 concludes.

1.1.   Related Literature
Volatility forecasting. The conditional-volatility literature begins with ARCH and GARCH [En-
gle, 1982, Bollerslev, 1986] and extends through realized-volatility approaches such as Andersen
et al. [2003] and the heterogeneous autoregressive model of Corsi [2009], which we include as a
realized-volatility benchmark. These models are designed for financial return series and capture
persistence in conditional second moments. Our setting differs because the traded object is a
bounded probability that resolves to a binary payoff at a known deadline.
Market microstructure and information flow. Our order-flow component draws on the adverse-
selection view of bid-ask spreads in Glosten and Milgrom [1985]. Related work studies the infor-
mation content of trades [Easley and O’Hara, 1992, Hasbrouck, 1991]. The use of volume as an
information-arrival proxy is related to the mixture-of-distributions tradition [Tauchen and Pitts,
1983, Andersen and Bollerslev, 1998]. In our setting, these ideas enter a binary-contract volatility
model through the joint dependence of volatility on spreads and trading activity.
Prediction markets and binary prices. A large prediction-market literature studies when market
prices can be interpreted as probabilities or forecasts [Wolfers and Zitzewitz, 2004, Manski, 2006].
Hanson-style market scoring rules provide one mechanism-design foundation for information mar-
kets [Hanson, 2003]. Closest to our paper, Archak and Ipeirotis [2010] develop a structural volatility


                                                  3

model for binary prediction markets based on latent belief dynamics. We use their implied probit-
Brownian variance shape as a benchmark, but differ by using a Wright-Fisher/Bernoulli boundary
shape, adding a Glosten-Milgrom order-flow channel, allowing multiplicative ARCH/GARCH dy-
namics, and evaluating the specifications on a large Kalshi panel. More recently, Dalen [2025]
proposes a Black-Scholes-style kernel for prediction-market derivatives based on belief volatility
and jump-diffusion dynamics.


2.     A Structural Model for Prediction-Market Volatility
This section derives a structural volatility model for a binary prediction-market claim. The market
price is modeled as a posterior probability, and its one-step conditional variance is decomposed
into two information channels: a Wright-Fisher deadline-resolution channel and a Glosten-Milgrom
order-flow channel.
    Let (Ω, F, P) be a probability space with filtration (Ft )0≤t≤T . The YES claim pays Θ ∈ {0, 1} at
resolution time T , where Θ = 1 means that the YES event occurs. Interpreting P as the risk-neutral
distribution, the prediction-market price is the posterior probability of the YES state:
                                  pt = P(Θ = 1 | Ft ) = E[Θ | Ft ].
By the tower property, (pt )0≤t≤T is a bounded Ft -martingale, and terminal settlement reveals the
true state, so pT = Θ ∈ {0, 1}.
   We decompose market information into two observation channels: Ft = FtP ∨ FtQ . The P -
channel is the Wright-Fisher deadline-resolution channel, motivated below from weak public signals.
The Q-channel is the Glosten-Milgrom order-flow channel, derived below from informed trading
and bid-ask spreads. Both channels are signals about the same terminal state Θ. The next two
subsections develop their per-step conditional variances separately; the final subsection combines
them.

2.1.   Wright-Fisher Deadline-Resolution Channel
Let peu = P(Θ = 1 | FuP ) denote the market’s posterior probability of YES after observing the
public-information channel up to information time u. In Appendix A we present a structural
learning model in which the market observes a stream of weak binary public signals about the
eventual settlement state Θ. Standard generator-convergence arguments yield the diffusion limit
                                               q
                                      dpeu =                       eP ,
                                                   peu (1 − peu ) dB                              (1)
                                                                    u

which is the neutral Wright-Fisher diffusion in information time u. Here, (B     e P ) is a Brownian
                                                                                  u
motion.
    Two features make (1) a natural object for a prediction-market posterior. First, peu is a mar-
tingale on [0, 1], consistent with the requirement that the price
                                                              p be the conditional expectation of
a bounded payoff. Second, the diffusion coefficient σ(p) = p(1 − p) vanishes at 0 and 1, so the
boundary points are absorbing; the only possible limit points are 0 and 1, matching binary settle-
ment. Moreover, it is possible to establish via standard arguments that peu → pe∞ ∈ {0, 1}, i.e., the
process is absorbed eventually almost surely.
Deadline clock. The SDE (1) absorbs in {0, 1} eventually, but not necessarily by any particular cal-
endar time. To force terminal resolution at the deadline T , introduce the deterministic information
clock                          Z t
                                     dr             T −t                   1
                                                        
                        A(t) =            = − log          ,    A′ (t) =      ,
                                 0 T −  r             T                  T −t

                                                      4

which accelerates as resolution approaches and satisfies A(t) → ∞ as t ↑ T . Define the calendar-
time public posterior pPt = peA(t) . After the time change, pPt satisfies
                                               s
                                                   pPt (1 − pPt )
                                     dpPt =                       dWtP ,                            (2)
                                                       T −t

where (WtP ) is a calendar-time Brownian motion. Appendix A.3 establishes the calendar-time
variance-budget identity
                                         "Z                                #
                                            τ pP (1 − pP )
                                               s       s
                    Var[pPτ | FtP ] = E                         ds   FtP       ,   t ≤ τ ≤ T.       (3)
                                           t       T −s

The integrand pPs (1−pPs ) is remaining binary uncertainty and 1/(T −s) is the deadline information-
release rate. As τ ↑ T , the right-hand side converges to pPt (1 − pPt ), recovering Var[pPT | FtP ] =
Var[Θ | FtP ] = pPt (1 − pPt ); this formalizes the statement that the deadline clock spends exactly the
remaining binary uncertainty by time T .
Related models of prediction-market beliefs. Wright-Fisher and related belief-martingale diffu-
sions on [0, 1] have been used previously to model prediction-market prices and binary forecasts;
see, among others, Archak and Ipeirotis [2010], Restocchi et al. [2018], Dalen [2025].
Discretization. The rest of the paper works in discrete time on an hourly observation grid ti < ti+1
with step ∆i = ti+1 − ti and time to resolution τi = T − ti . Over such a step the variance budget
(3) integrates in closed form and gives the one-step conditional variance
                                                           pti (1 − pti )
                                  Var ∆pPi | FtPi =                         ∆i ,                    (4)
                                                                   τi

where ∆pPi = pPti+1 − pPti . The identity holds for every ∆i ≤ τi . Appendix A.3 gives the derivation.
This is the deadline-resolution variance component used throughout the rest of the paper. In the
empirical implementation, this public-channel expression is evaluated at the observed full-market
price pti ; this treats the current information from both channels as summarized by the common
market posterior while keeping the two variance contributions separate.

2.2.   Glosten-Milgrom Order-Flow Channel
The second channel captures private information revealed through order flow. Fix time t and write

                                           p = P(Θ = 1 | FtQ )

for the order-flow-channel posterior. An information-sensitive order-flow event arrives. The order is
either a buy order for the YES claim, denoted by B, or a sell order, denoted by S. With probability
α, the trader is informed and observes Θ; with probability 1 − α, the trader is uninformed. The
informed trader buys YES when Θ = 1 and sells YES when Θ = 0. The uninformed trader buys
or sells with probability 1/2 each. Therefore
                                          1+α                               1−α
                          P(B | Θ = 1) =      ,              P(B | Θ = 0) =     ,
                                           2                                 2
                                          1−α                               1+α
                           P(S | Θ = 1) =     ,              P(S | Θ = 0) =     .
                                           2                                 2



                                                         5

    The likelihood ratio of a buy order is (1 + α)/(1 − α) > 1, so a buy order is positive evidence
for the YES state. The unconditional buy probability is

                                              1+α           1−α   1 + α(2p − 1)
                          P(B | FtQ ) = p         + (1 − p)     =               .
                                               2             2          2
Bayes’ rule gives the posterior after a buy order:

                                                                       p(1 + α)
                                 p+ = P(Θ = 1 | B, FtQ ) =                        ,
                                                                    1 + α(2p − 1)

and after a sell order,
                                                                       p(1 − α)
                                 p− = P(Θ = 1 | S, FtQ ) =                        .
                                                                    1 − α(2p − 1)
   A competitive risk-neutral market maker breaks even conditional on order direction: quoting
ask price a = E[Θ | B, FtQ ] = p+ and bid price b = E[Θ | S, FtQ ] = p− . The spread is

                                                                  4αp(1 − p)
                                 s = a − b = p+ − p− =                           .
                                                                1 − α2 (2p − 1)2

The two possible posterior jumps are

                                     2αp(1 − p)                              2αp(1 − p)
                       p+ − p =                   ,            p− − p = −                 .
                                    1 + α(2p − 1)                           1 − α(2p − 1)

Because pafter = P(Θ = 1 | FtQ , B/S) is a posterior, it is a conditional martingale, and its one-event
conditional variance is

                          v Q (p, α) = Var(pafter − p | FtQ )
                                    = P(B | FtQ )(p+ − p)2 + P(S | FtQ )(p− − p)2
                                       4α2 p2 (1 − p)2
                                    =
                                      1 − α2 (2p − 1)2
                                      s2 h                i
                                    =     1 − α2 (2p − 1)2 .                                         (5)
                                      4
Equation (5) is the exact binary Glosten-Milgrom one-event posterior variance. It splits that
variance into two factors. The squared half-spread s2 /4 is read off the book. The correction
1 − α2 (2p − 1)2 carries the informed-trader share α, which is not observed; it lies in (0, 1] and equals
one at p = 1/2.
    To aggregate per-event variance to a per-step variance over the same hourly grid [ti , ti+1 ) used
in (4), let NtQ be the counting process of information-sensitive order-flow events, with arrival rate
λt defined by E[dNtQ | FtQ ] = λt dt. By (5), the variance rate of the channel is

                                                       s2t h                   i
                                 λt v Q (pt , αt ) =      λt 1 − αt2 (2pt − 1)2 ,
                                                       4
in which only the spread is observed. The arrival rate and the correction enter the variance rate
only through their product, so neither has to be identified separately. We model that product, an
effective arrival rate of information-sensitive order flow, as
                                          h                     i
                                        λt 1 − αt2 (2pt − 1)2 = Kν(Vt ),

                                                           6

where Vt is observed volume, ν(Vt ) maps measured volume into an event-arrival proxy, and K ≥ 0
is a scale parameter. Because the correction depends on p and α, K should be interpreted as
an average price-impact multiplier rather than as a structural estimate of the informed-trader
share. Treating the per-step state variables as locally constant on [ti , ti+1 ), the per-step conditional
variance is
                                                              s2ti
                                 Var ∆pQ i | F Q
                                               ti   ≈ K ν(Vti )      ∆i .                              (6)
                                                                 4
This reduced-form expression treats s2ti /4, the squared half-spread, as the adverse-selection price-
impact scale and lets K absorb the GM correction factor, trade aggregation, and the conversion
from volume to information-event intensity.

2.3.   Combining the Two Channels
Both channels update the same posterior. Collect the order-flow jumps into the pure-jump mar-
tingale
                                                             Q
                                                         Nt
                                                 JtQ =
                                                         X
                                                                 Yk ,
                                                         k=1

where Yk is the posterior jump at the k-th event, equal to p+ − p or p− − p evaluated just before
it. Evaluating both channels at the full-market price, the price follows the jump diffusion
                                           s
                                               pt− (1 − pt− )
                                   dpt =                      dWtP + dJtQ ,                           (7)
                                                   T −t

with W P the Brownian motion of (2). On the hourly grid, write the one-step price innovation as
the sum of the two channel innovations:

                                     εi = pti+1 − pti = ∆pPi + ∆pQ
                                                                 i ,

where ∆pPi and ∆pQ  i are the conditional martingale increments generated by the Wright-Fisher
deadline-resolution channel and the Glosten-Milgrom order-flow channel, respectively.
Variance decomposition. The per-step variances of the two channels in (4) and (6) add:
                                                    "                                 #
                                                 pti (1 − pti )            s2
                      Var(εi | Fti ) ≈ h2i (K) =                + K ν(Vti ) ti ∆i .                   (8)
                                                       τi                   4

Appendix B derives this decomposition. The two channels add because they never move the price
at the same instant. The deadline channel moves it continuously, while order flow moves it only
when an informative order arrives.
    The approximation in (8) evaluates spreads and activity at the forecast origin, since their path
over the coming hour is not observed. This predictor is the structural object taken to the data in the
rest of the paper. It combines a single deadline-resolution term, a single spread-scaled order-flow
term, and one nonnegative scale parameter K. The choice of activity proxy ν(·), the estimation of
K, and the design of the forecast evaluation are discussed in Section 3; the out-of-sample results
are in Section 4.
    Under the structural conditional-variance specification, the price innovation can be written in
standardized form as

                       εi = hi (K) zi ,    E[zi | Fti ] = 0,            Var(zi | Fti ) = 1,           (9)

                                                         7

so that hi (K) is the conditional scale of the price innovation and zi is a unit-variance standardized
shock. This decomposition does not impose a Gaussian distribution, or any other parametric
distribution, on zi ; under (7) the hourly innovation is a Gaussian increment plus a random
                                                                                          q    number
of order-flow jumps. Throughout, we refer to the conditional standard deviation hi = h2i (K), the
square root of the structural conditional variance, as the volatility of the one-step price innovation.


3.     Data and Forecast Evaluation
This section describes the empirical object and the forecast evaluation. We first construct an hourly
Kalshi panel and define the one-hour volatility target. We then summarize the model families in
the forecast comparison, describe the expanding-window estimation and the interval-score and
likelihood-based evaluation, and close with model-free stylized facts that corroborate the structural
variables of Section 2.

3.1.   Hourly forecasting panel
The data are contract-hour observations from Kalshi between August 2021 and April 2026. Each
observation is one listed yes/no claim during one calendar hour. Markets with several mutually
exclusive outcomes appear on Kalshi as separate binary claims, one per candidate outcome, so the
unit of observation is the claim-level contract rather than the broader event. For each contract-hour
we observe price information, trading volume, and the best bid and ask at the close of the hour.

Forecast-origin state. Let ti denote the close of hour i. The main price variable is the end-of-hour
mid-quote
                                         pti = 21 (bti + ati ),
where bti and ati are the best YES bid and ask at the close of hour ti , normalized to dollars in
[0, 1]. The quoted spread is sti = ati − bti , Vti is volume traded during the hour ending at ti ,
and τi = T − ti is time to resolution. These are all forecast-origin variables, observed before the
next-hour horizon [ti , ti+1 ). We use the mid-quote rather than the last trade because it reflects the
closing order book and is less exposed to bid–ask bounce or stale prints.

Forecast target. At the close of hour i, after observing the order book at ti , we forecast the signed
one-hour innovation
                                 εi = pti+1 − pti ,   ti+1 = ti + 1.                               (10)
The conditional scale of this innovation is the empirical object modeled by the structural variance
h2i (K) in (8), with ∆i = 1 on the hourly grid. The conditional variance itself is latent, so evaluation
requires a proxy. The primary proxy is the squared innovation ε2i ; as a second proxy, Section 3.3
also uses the intraday realized variance of the mid-quote over the same hour (ti , ti+1 ], built from
one-minute quotes.
Sample. We retain contracts with at least 48 hourly observations with a valid closing quote,
roughly two days of quoted hours, which removes very short-lived or sparsely quoted contracts.
We also exclude Kalshi’s multi-leg (KXMVE) markets, whose quoted bid and ask are frequently
placeholders at 0 and 1 rather than executable quotes; they make up the entire Exotics category and
0.8% of contract-hours. After the monthly split, the pooled out-of-sample panel contains 6,753,373
contract-hours from 41,348 contracts for structural specifications and 6,664,822 for specifications
with lagged ARCH/GARCH recursions, which drop the first hour of each contract to initialize the
recursion.


                                                   8

  Table 1: Specification families in the forecast comparison. Models are grouped by their economic role.

  Family                        Representative specification       Purpose
  Deadline resolution           p(1 − p)/τ                         Binary uncertainty and fixed-deadline
                                                                   structure only
  Archak–Ipeirotis benchmark    φ2 (Φ−1 (p))/τ                     Latent-belief binary-market volatility
  Archak and Ipeirotis [2010]                                      benchmark
  DR-AS                         p(1 − p)/τ + Kν(V )s2 /4           Adds spread-scaled order-flow variance
  Activity-scaled deadline      a(V ) p(1 − p)/τ                   Tests whether activity rescales the deadline
  resolution                                                       clock
  Plain ARCH/GARCH              ARCH(1), GARCH(1,1)                Generic volatility persistence without
                                                                   prediction-market state variables
  Realized-volatility           HAR-RV Corsi [2009]                Persistence in lagged intraday realized
  benchmark                                                        variance, no prediction-market state
                                                                   variables
  Multiplicative component      ARCH/GARCH × structural baseline   Residual clustering after conditioning on
  dynamics                                                         binary-market structure



3.2.    Model classes
We compare three broad classes of models, aiming to isolate what prediction-market structure adds.
The first class contains structural predictors, including deadline resolution alone, the binary-market
benchmark of Archak and Ipeirotis [2010], and DR-AS. The second contains plain ARCH/GARCH
models and a heterogeneous autoregressive model of realized variance (HAR-RV), which serve as
generic time-series benchmarks with no prediction-market state variables. These two benchmarks
are the standard tools a practitioner would apply to any price series without knowledge of the
contract. ARCH/GARCH is the canonical parametric model of conditional variance driven by
past squared innovations; HAR-RV is the standard forecasting benchmark once intraday data are
available, using realized variance over the previous hour, day, and week, and is typically hard to beat
in equity and foreign-exchange markets. Both condition only on the contract’s own price history,
so the gap between them and the structural specifications measures what the prediction-market
state variables (p, τ, s, V ) add over the best generic time-series approach. The third combines a
structural baseline with ARCH/GARCH dynamics in the multiplicative component form of Engle
and Rangel [2008] and Engle and Sokalska [2012], in which the structural term sets the level of
conditional variance and a unit-mean ARCH/GARCH component captures clustering around it,
asking whether volatility clustering remains after conditioning on price, time to resolution, spread,
and volume. Table 1 groups the main specification families by the economic question √     they address.
    For the DR-AS family we compare four activity proxies, ν(V ) ∈ {1, log(1 + V ), V , V }. The
constant proxy isolates the spread channel, the concave proxies allow the marginal effect of activity
to diminish with volume, and the linear proxy corresponds to volume being proportional to the
arrival rate of information-sensitive trades.
    √ the activity-scaled deadline resolution family, we use a(Vi ) = ν(Vi )/V̄ (V̄ > 0) with ν(V ) ∈
    For
{V, V , log(1 + V )}. This family asks whether trading activity primarily changes the speed of
the deadline clock rather than adding an adverse-selection component. A constant-activity version
would amount only to a fitted rescaling of the parameter-free deadline benchmark, so it is not
treated as a separate activity-scaled deadline specification.
    The plain dynamic benchmarks use lagged squared innovations but no prediction-market state
variables,
                          h2i = ω + αε2i−1   and      h2i = ω + αε2i−1 + βh2i−1 ,
and the HAR-RV benchmark [Corsi, 2009] regresses the variance on realized variance over the

                                                               9

previous hour, day, and week,
                                                   (h)          (d)          (w)
                                   h2i = b0 + bh RVi     + bd RVi     + bw RVi ,
          (h)
where RVi is the five-minute realized variance of the mid-quote over the hour ending at ti and
     (d)    (w)
RVi , RVi are its averages over the preceding 24 and 168 hours.
      For the multiplicative component family, a structural baseline Bi , such as the DR-AS variance
h2i (K) in (8), is scaled by a unit-mean ARCH/GARCH component,

                                                                                            ε2i−1
                 h2i = c Bi gi ,       gi = (1 − α − β) + αzi2 + βgi−1 ,           zi2 =          ,
                                                                                           c Bi−1

with g1 = 1 at each contract’s first observation and β = 0 for the ARCH(1) version. The stan-
dardized shock zi is the previous hour’s innovation divided by the previous hour’s structural scale,
so gi rises above one after a surprisingly large move and decays back toward one at rate α + β.
The structural term sets the state-dependent level of conditional variance, and the ARCH/GARCH
component captures clustering around that level. Plain ARCH/GARCH benchmarks correspond
to a constant baseline Bi .

3.3.   Estimation and forecast evaluation
Each specification produces, for every retained contract-hour i, a volatility forecast hi , equivalently
a conditional variance forecast h2i . We estimate all specifications in a monthly expanding-window
design: each calendar month from September 2021 through April 2026 serves once as the test
window, with all earlier observations used for training. This yields 56 out-of-sample test months.
A contract may appear in both a training window and a later test month, but no observation from
a test month is used to fit that month’s parameters.
    Parameters are estimated separately for each test month using forecast-origin volume weights.
The same weights are used in evaluation, so the reported scores emphasize contract-hours in which
more risk is traded. DR-AS has a single free parameter, the nonnegative order-flow scale K,
which we estimate by one-dimensional volume-weighted Gaussian quasi-maximum likelihood for
the standardized innovation in (9); the deadline-resolution and Archak–Ipeirotis predictors have no
free parameters.
    In the multiplicative specifications, the parameters (c, α, β), with c ≥ 0, α, β ≥ 0, and α+β < 1,
are estimated by volume-weighted quasi-maximum likelihood in each test month; the scale K inside
the structural baseline Bi is calibrated first from the structural fit and held fixed. Appendix C
provides the quasi-likelihood objective and the implementation details for the recursions and for
the HAR-RV benchmark.
Prediction intervals with calibrated quantiles. The conditional variance is latent, so we evaluate
a volatility forecast through the prediction interval it implies for the next-hour price. From the
forecast-origin scale hi , we form a nominal 95% interval around pti and clip it to the admissible
range [0, 1]:
                    Li = max{0, pti + q̂0.025 hi },  Ui = min{1, pti + q̂0.975 hi }.
The multipliers q̂0.025 and q̂0.975 are each model’s own volume-weighted empirical 2.5% and 97.5%
quantiles of the standardized innovation ui = εi /hi , computed on the out-of-sample forecasts of all
earlier test months. These quantiles minimize the expected interval score for a given scale forecast
[Gneiting and Raftery, 2007], and calibrating them for each model keeps the comparison free of
differences in tail shape.

                                                         10

    Writing p+i = pti+1 = pti + εi for the realized next-hour price, we score [Li , Ui ] with the Winkler
interval score [Winkler, 1972, Gneiting and Raftery, 2007],
                           2                        2 +
         ISi = (Ui − Li ) + (Li − p+      +                        +
                                   i ) I{pi < Li } + (pi − Ui ) I{pi > Ui },              η = 0.05.   (11)
                           η                        η
Lower scores are better. The width term rewards sharpness, while the penalty terms charge for
intervals that miss the realized price move. The score therefore penalizes both intervals that are
too wide and intervals that are too narrow to cover.
    The headline interval metric is the volume-weighted interval score with calibrated quantiles,
reported alongside volume-weighted coverage,
                                                                                     +
                                                                       i Vti I{Li ≤ pi ≤ Ui }
                               P                                    P
                                i Vti ISi
               VW-IS-EQ =       P         ,    VW-Cov-EQ =                     P                .     (12)
                                   i Vti                                         i Vti

Coverage is a calibration diagnostic rather than the ranking metric, since a model can obtain high
coverage by making intervals too wide. A useful model posts a low interval score while keeping
coverage near the nominal 95
QLIKE. As a complementary loss on the variance forecast itself, we use QLIKE [Patton, 2011],
                                                 ε2i
                           QLIKEi = log h̃2i +        ,      h̃2i = max{h2i , δ 2 },                  (13)
                                                 h̃2i
volume-weighted as in (12) to give VW-QLIKE. The floor δ, set to half a tick, keeps the loss
finite when a forecast variance collapses toward zero near the price boundaries. QLIKE is the loss
implied by the Gaussian quasi-likelihood. As a second proxy, we replace ε2i by the two-scale realized
variance of the mid-quote over (ti , ti+1 ] [Zhang et al., 2005], which averages five-minute realized
variances over offset subgrids and corrects them for microstructure noise at the one-minute scale,
giving VW-QLIKE-TSRV.

3.4.   Stylized facts
Before fitting the multivariate specifications, we ask whether the mechanisms in (8) are visible
directly in the data. We sort observations into bins by each candidate driver and compute the
volume-weighted root-mean-square next-hour innovation (VW-RMS) within each bin. Appendix D
gives the exact binning statistic and additional figures.
  Table 2: Model-free√driver-strength ratios. Each ratio is the maximum bin VW-RMS over the minimum.
  The table omits 1/ τ , a monotone re-expression of time to resolution rather than a separate primitive
  driver; the full eight-driver table is in Appendix D.

              Rank    Driver                  Ratio       Interpretation
                1     Time to resolution τ    22.6×       Deadline effect
                2     Time % to resolution    9.0×        Normalized time-to-resolution proxy
                3     Category                8.0×        Proxy for duration / market type
                4     Volume V                7.5×        Activity / information-flow proxy
                5     Open interest           3.8×        Participation proxy
                6     Price p                 3.5×        Boundary shape in p(1 − p)
                7     Spread s                2.2×        Adverse-selection / liquidity proxy

   Table 2 ranks the candidate drivers by the ratio of the largest bin VW-RMS to the smallest.
Time to resolution leads by a wide margin. Volatility rises sharply in the final hours, as the 1/τ

                                                     11

                                                      Time to resolution (hours) (bins = 13, N = 6,750,341, Max/Min VW-RMS = 22.6×)                                                                                                                                  Mid-quote price pt (bins = 18, N = 6,750,341, Max/Min VW-RMS = 3.5×)
                          0.7                                                                                                                     VW-RMS + 95% CI (ticker bootstrap)                                             0.6                                                                                                                       VW-RMS + 95% CI (ticker bootstrap)
                          0.6
                                                                                                                                                                                                                                 0.5
                          0.5
| t + 1| (mid-quote, $)




                                                                                                                                                                                                                                 0.4




                                                                                                                                                                                                       | t + 1| (mid-quote, $)
                          0.4
                                                                                                                                                                                                                                 0.3
                          0.3

                          0.2                                                                                                                                                                                                    0.2

                          0.1                                                                                                                                                                                                    0.1

                          0.0                                                                                                                                                                                                    0.0
                                      2)         4)          8)         16)      , 24
                                                                                     )
                                                                                            , 48
                                                                                                )
                                                                                                       , 96
                                                                                                           )          8)          36)          20)          000
                                                                                                                                                               )               0)             )
                                [1,        [2,         [4,        [8,         [16        [24        [48           , 16        8, 3         6, 7         0, 2               100
                                                                                                                                                                              0
                                                                                                                                                                                       000
                                                                                                                                                                                          ,                                                 )       )       )        )        )        )        )        )        )        )        )        )        )        )        )       )       )
                                                                                                                                                                                                                                        0.01 1, 0.03 3, 0.05 .05, 0.1 .1, 0.15 .15, 0.2 0.2, 0.3 0.3, 0.4 0.4, 0.5 0.5, 0.6 0.6, 0.7 0.7, 0.8 .8, 0.85 .85, 0.9 .9, 0.95 5, 0.97 7, 0.99 0.99, 1
                                                                                                                                                                                                                                                                                                                                                                                                 )
                                                                                                               [96         [16          [33          [72             00,            [10                                           [0,                                                    [        [        [        [        [        [                                                   [
                                                                                                                                                                  [20                                                                      [0.0    [0.0      [0       [0       [0                                                             [0       [0       [0     [0.9    [0.9


                      (a) Time to resolution in hours. Max/Min = 22.6×.                                                                                                                                                                                           (b) Price p. Max/Min = 3.5×.

                           Figure 1: Model-free binning diagnostics for the two primitive inputs of the deadline-resolution term.
                           Boxes are volume-weighted quartiles of |εi | within each bin; red markers are the volume-weighted RMS
                           next-hour innovation with 95% contract-cluster bootstrap confidence intervals.


 deadline clock implies, but is roughly flat for contracts more than a day from resolution, where a
 pure 1/τ clock would still predict a steady decline. There the deadline term is small relative to the
 order-flow term. Along the price axis, realized volatility peaks near 50 cents and falls toward the
 binary boundaries, matching the inverted-U of p(1 − p), as seen in Figure 1, although the boundary
 bins do not collapse to zero: near the boundaries the mid-quote is still revised through the thin side
 of the book even when little trading occurs. Category also has a large univariate contrast, but as
 we argue below, it is a composite proxy for market type and duration mix rather than a primitive
 state variable.
     Among the microstructure variables, volume is a strong and monotone driver, while spread is
 weak in isolation and not monotone. This does not contradict the order-flow channel, because
 DR-AS uses volume and spread jointly through ν(V )s2 /4. Section 4 separates the deadline and
 order-flow channels in the forecast comparison.


 4.                                        Main Results
 This section compares the out-of-sample forecasts from the model families in Section 3.2. Table 3
 reports VW-IS-EQ, VW-Cov-EQ, VW-QLIKE,1 and VW-QLIKE-TSRV for the main specifica-
 tions on the mid-quote panel. On VW-IS-EQ the point estimates form three economic tiers: the
 generic benchmarks perform worst, structural models perform substantially better, and multiplica-
 tive structural-dynamic
                √          models perform best. On the two QLIKE scores the tiers are less clean.
 DR-AS with V , log(1 + V ), or constant activity, and GARCH × DR-AS, beat every generic
 benchmark, but deadline resolution alone, the Archak–Ipeirotis benchmark, and several of their
 multiplicative versions score no better than plain ARCH(1). The√ lowest VW-IS-EQ, VW-QLIKE,
 and VW-QLIKE-TSRV are all attained by GARCH × DR-AS ( V ). Because several specifications
 are close in level, we use paired bootstrap comparisons below to assess whether the ranking is
 statistically separated rather than a point-estimate artifact.
 Pairwise ranking evidence. The entries in Table 3 are pooled point estimates. To assess the
 ranking claims, we compute paired bootstrap confidence intervals for score differences. For two
                            1
     Differences in VW-QLIKE can be read as likelihood ratios: QLIKE is twice the Gaussian negative log-likelihood
 up to a constant, so a gap ∆ between two models corresponds to a volume-weighted average per-hour quasi-likelihood
 ratio of exp(∆/2).




                                                                                                                                                                                                  12

 Table 3: Out-of-sample forecast comparison on the mid-quote panel, ranked by VW-IS-EQ within each
 block. Results are pooled across 56 expanding-window test months. Lower is better for VW-IS-EQ,
 VW-QLIKE, and VW-QLIKE-TSRV; VW-Cov-EQ is the volume-weighted coverage of the calibrated
 95% interval. Pairwise bootstrap comparisons for the ranking claims are reported in Table 4.

Specification                            VW-IS-EQ ↓ VW-Cov-EQ VW-QLIKE ↓ VW-QLIKE-TSRV ↓
Multiplicative component
                       √ dynamics
GARCH × DR-AS ( V )               √       0.5913         0.951         −4.232            −3.486
GARCH × activity-scaled deadline ( V )    0.5955         0.956         −3.493            −2.787
GARCH × deadline  √ resolution            0.6073         0.955         −4.029            −3.057
ARCH × DR-AS ( V )                        0.6172         0.939         −4.131            −3.264
ARCH × deadline resolution                0.6360         0.975         −2.452            −1.686
GARCH × Archak–Ipeirotis                  0.6467         0.970         −2.953            −1.695
ARCH × Archak–Ipeirotis                   0.6487         0.970         −2.589            −1.191
Structural√predictors
DR-AS ( V )                               0.6227         0.951         −3.873            −3.207
DR-AS (log(1 + V ))                       0.6246         0.956         −3.817            −3.337
DR-AS (constant activity)                 0.6259         0.958         −3.763            −3.317
DR-AS (linear V )                         0.6267         0.946         −3.702            −2.663
Activity-scaled deadline (log(1
                          √     + V ))    0.6366         0.957         −2.671            −1.372
Activity-scaled deadline ( V )            0.6390         0.959         −1.312             0.188
Deadline resolution only                  0.6457         0.968         −2.416             0.901
Archak–Ipeirotis benchmark                0.6795         0.969          1.464             6.338
Generic benchmarks
GARCH(1,1) plain                           0.7358        0.952         −2.407            −2.356
ARCH(1) plain                              0.7570        0.945         −2.638            −2.561
HAR-RV                                     0.6872        0.939         −3.079            −2.993




                                                13

specifications A and B and a score S, define

                       ∆B−A = S(B) − S(A),              S ∈ {VW-IS-EQ, VW-QLIKE},

computed on the common evaluation support. Positive values favor specification A. The boot-
strap resamples contract-level clusters with replacement and recomputes both scores on the same
resampled contracts in each draw. This paired design uses the fact that competing specifications
are evaluated on the same contract-hours, so much of the sampling variation is common across
specifications.
    Table 4 reports the comparisons that determine the headline ranking within the multiplicative
family (Panel A), the structural interpretation of the structural model (Panel B), and the three-
layer structure across families (Panel C). The purpose is not to attach economic meaning to every
lower-tier ordering, but to test whether the main ranking claims are separated from sampling
variation.
  Table 4: Pairwise bootstrap comparisons that determine the main ranking claims on the mid-quote
  panel. The reported difference is ∆B−A = S(B) − S(A), so positive values favor specification A.
  Confidence intervals are paired contract-cluster bootstrap intervals.

Specification A                   Specification B                   ∆B−A VW-IS-EQ [95% CI] ∆B−A VW-QLIKE [95% CI]
Panel A. Multiplicative
                  √ ranking              √
GARCH×DR-AS (√V )           ARCH×DR-AS ( V )                            0.026 [0.020, 0.032]            0.10 [0.06, 0.14]
GARCH×DR-AS (√V )           GARCH×deadline resolution                   0.016 [0.006, 0.026]            0.20 [0.16, 0.26]
GARCH×DR-AS (√V )           GARCH×Archak–Ipeirotis                      0.055 [0.043, 0.067]            1.28 [1.14, 1.45]
GARCH×DR-AS ( V )           ARCH×Archak–Ipeirotis                       0.057 [0.045, 0.070]            1.64 [1.52, 1.78]
Panel B.√Structural core
DR-AS ( V )                       Deadline resolution only              0.023 [0.006, 0.038]            1.46 [1.23, 1.73]
Deadline√resolution only          Archak–Ipeirotis benchmark            0.034 [0.030, 0.037]            3.88 [3.11, 4.82]
DR-AS ( V )                       Archak–Ipeirotis benchmark            0.057 [0.039, 0.072]            5.34 [4.49, 6.35]
Panel C.√Across families
DR-AS (√V )                       GARCH(1,1) plain                     0.119 [0.097, 0.140]             1.49 [1.27, 1.75]
DR-AS ( V )       √               HAR-RV√                              0.065 [0.045, 0.083]             0.79 [0.68, 0.92]
GARCH×DR-AS√( V )                 DR-AS (√V )                          0.025 [0.013, 0.040]             0.33 [0.28, 0.38]
ARCH×DR-AS ( √    V)              DR-AS ( V )                         −0.001 [−0.013, 0.014]            0.23 [0.19, 0.27]
GARCH×DR-AS (√V )                 GARCH(1,1) plain                     0.145 [0.129, 0.159]             1.82 [1.61, 2.08]
GARCH×DR-AS (√V )                 HAR-RV                               0.091 [0.077, 0.105]             1.13 [1.01, 1.25]
GARCH×DR-AS ( V )                 Archak–Ipeirotis benchmark           0.084 [0.071, 0.096]             5.70 [4.84, 6.73]

Notes: Differences are computed on the common evaluation support for each pair. They need not equal the
difference between rounded entries in Table 3. Panel C pairs a structural specification with a dynamic one; the
structural specification scores the first hour of each contract, which the dynamic recursions skip, so these pairs are
matched by contract rather than by hour.

                                               √
    Panel A shows that GARCH × DR-AS ( V ) is not merely the lowest point estimate. It is
statistically separated on both scores from the same DR-AS baseline with ARCH dynamics, from
GARCH scaling the deadline-resolution baseline, and from GARCH or ARCH scaling the Archak–
Ipeirotis benchmark.
             √         A model confidence set [Hansen et al., 2011] gives the same reading. GARCH
× DR-AS ( V ) is the only member of the 95% set on VW-QLIKE and belongs to the set on
VW-IS-EQ, which excludes every Archak-based and every plain dynamic model.
    Panel B shows the structural pattern in the structural horse race. First,
                                                                         √ adding the spread-flow
term to deadline resolution is not a point-estimate artifact: DR-AS ( V ) significantly improves

                                                          14

on deadline resolution alone on both scores. Second, the deadline-resolution shape improves on
the Archak–Ipeirotis benchmark, and the full DR-AS  √ specification is separated even more strongly
from Archak–Ipeirotis. We therefore treat DR-AS ( V ) as the stable structural core; the choice of
activity proxy within DR-AS is examined in Section 4.2.
    Panel C reports the cross-family comparisons behind the three-layer reading in Section 4.1. Each
layer is statistically separated from the one below on both scores, with one instructive exception.
Scaling DR-AS by an ARCH(1) multiplier produces no statistically detectable difference in the
interval score and improves VW-QLIKE modestly but significantly. One interpretation is that the
structural core already captures most of what a one-lag reaction to the last innovation can add. It
is the GARCH multiplier, with its persistent component, that adds a further significant gain on
both scores.

4.1.   Where the forecast gains come from
With the main ranking and its paired uncertainty established, we read Table 3 through three
comparisons: generic dynamics versus structural state variables, the two ingredients inside the
structural model, and multiplicative dynamics after conditioning on structure.
Structural variables versus generic dynamics. The central comparison is between plain GARCH(1,1)
and √ the structural DR-AS model. Plain GARCH(1,1) attains VW-IS-EQ = 0.736, while DR-
AS ( V ) attains 0.623, a 15% improvement. On VW-QLIKE the gap is 1.5, which means DR-AS
assigns 2.1 times the per-hour likelihood of plain GARCH to the realized price changes. The gap
is 0.88 on VW-QLIKE-TSRV, which scores the forecasts against the intraday realized variance
rather than the squared price change; all three differences are significant, so the ranking does not
depend on the variance proxy. The same holds against HAR-RV, the stronger of the two generic
benchmarks: DR-AS improves on it by 0.065 on VW-IS-EQ and assigns 1.5 times its per-hour
likelihood to the realized price changes. The generic benchmarks sit far outside the structural tiers
in Table 3, so this is not a marginal ranking. This gain comes from the forecast-origin state vari-
ables (p, τ, s, V ), not from a richer time-series recursion. The bulk of the forecasting improvement
therefore comes from contemporaneous prediction-market state variables rather than from return
persistence alone.
The two structural ingredients. Within the structural family, the progression from the Archak–
Ipeirotis benchmark to deadline resolution to DR-AS separates two design choices along this or-
dering. The Archak–Ipeirotis benchmark uses the probit-Brownian shape φ2 (Φ−1 (p)); deadline
resolution replaces it with the Wright–Fisher/Bernoulli shape p(1 − p); and DR-AS adds the order-
flow term Kν(V )s2 /4.
    Replacing the Archak–Ipeirotis price shape with p(1 − p) improves VW-IS-EQ from 0.680 to
0.646, a 5% reduction, and raises the per-hour likelihood by a factor of 7. Both shapes vanish at
the binary boundaries, but p(1 − p) is the variance of the binary payoff itself, whereas the probit-
Brownian shape lets the variance collapse much faster near the boundaries, where the realized
price still moves. Empirically, the simple binary-outcome shape fits the heterogeneous Kalshi panel
better than the probit-Brownian shape, and most of the likelihood gain comes from the boundary
regions.
    Adding the order-flow term further improves VW-IS-EQ from 0.646 to 0.623, a 4% reduction,
with a likelihood ratio of 2.1. This term enters through the squared half-spread and trading
activity: the spread measures the adverse-selection price-impact scale, while volume proxies for the
frequency of information-sensitive order flow. Thus the deadline channel captures smooth calendar-
time resolution of binary uncertainty, and the order-flow channel captures additional variance from
information entering through trading. The price shape is the larger of the two steps on every score;

                                                15

the order-flow term adds a smaller but significant further gain. Taken together, DR-AS improves
on the Archak–Ipeirotis benchmark by 8% on the interval score and assigns 14 times the per-hour
likelihood of that benchmark to the realized price changes.

                                                                                                                                                                                                                                                                                  plain GARCH(1,1)
                                                                                                                                                                                              1.2                                                                                 deadline resolution (DR)
                                        1.0




                                                                                                                                                      Within-bin VW-IS-EQ (lower is better)
                                                                                                                                                                                                                                                                                  DR-AS ( V)
Within-bin VW-IS-EQ (lower is better)




                                                                                                                                                                                                                                                                                  GARCH × DR-AS ( V)
                                                                                                                                                                                              1.0
                                        0.8
                                                                                                                                                                                              0.8

                                        0.6                                                                                                                                                   0.6

                                                                                                                                                                                              0.4
                                        0.4                                        plain GARCH(1,1)
                                                                                   deadline resolution (DR)                                                                                   0.2
                                                                                   DR-AS ( V)
                                        0.2                                        GARCH × DR-AS ( V)
                                                                                                                                                                                              0.0
      vol share                                                                                                                                             vol share

                                                 ) ) ) ) ) ) ) ) ) ) ) ) ) ) ) ) ) )                                                                                                                      2)         4)         8)         16) 6, 24) 4, 48) 8, 96) , 168) , 336) , 720) 2000) 0000) 00, )
                                            0.01 0.03 0.05 , 0.1 0.15 , 0.2 , 0.3 , 0.4 , 0.5 , 0.6 , 0.7 , 0.8 0.85 , 0.9 0.95 0.97 0.99 9, 1                                                      [1,        [2,        [4,        [8,      [1     [2     [4 [96 [168 [336 720, 00, 1 [100
                                        [0, [0.01, [0.03, [0.05 [0.1, [0.15 [0.2 [0.3 [0.4 [0.5 [0.6 [0.7 [0.8, [0.85 [0.9, [0.95, [0.97, [0.9                                                                                                                                       [ [20
                                                                                     Mid-quote pt                                                                                                                                               Time to resolution (hours)
                                                                         (a) By price pt .                                                                                                                                       (b) By time to resolution.

                              Figure 2: Within-bin out-of-sample VW-IS-EQ (lower is better) for plain GARCH, deadline resolution
                              alone, DR-AS, and GARCH × DR-AS, against price (left) and time to resolution (right). Error bars are
                              95% contract-cluster bootstrap confidence intervals; the bars below each panel show the volume share
                              of each bin.


State-space patterns. Figure 2 shows the forecast-score analogue of the model-free patterns in
Section 3.4. The gap between plain GARCH and the structural curves shows where binary-market
structure helps; the gap between deadline resolution and DR-AS shows where the order-flow term
adds information; and the gap between DR-AS and GARCH × DR-AS shows where the dynamic
layer adds.
    The price panel shows the clearest pattern. The structural advantage over plain GARCH is
largest near p = 1/2, where binary uncertainty is highest, and shrinks toward the boundaries,
where little uncertainty remains to be resolved and plain GARCH becomes competitive. This is
consistent with the p(1 − p) shape of the deadline-resolution variance.
    The time-to-resolution panel separates the two structural components. In the final two hours
before resolution, which carry a quarter of all volume, deadline resolution alone is the best of the
four specifications. Adding the order-flow term makes the forecast worse there, so the term is not
negligible in these hours; it adds variance on top of a deadline term that already accounts for the
resolution risk. Beyond a few hours the picture reverses. DR-AS improves on deadline resolution
at every horizon from four hours on, and the gap is largest between four hours and four days, where
deadline resolution alone falls behind even plain GARCH. There the deadline force is weak and
the order-flow term accounts for most of the forecast variance; unlike the deadline term, it does
not scale with 1/τ , so spreads and activity matter throughout the contract’s life. The GARCH
multiplier adds a roughly uniform further improvement beyond the final hours.
Multiplicative dynamics. Scaling DR-AS by a GARCH(1,1) multiplier lowers VW-IS-EQ from
0.623 to 0.591, a 5% reduction, and raises the per-hour likelihood by a factor of 1.18; both differences
are significant. Residual time-series predictability remains, but it is secondary. Relative to plain
GARCH, GARCH × DR-AS improves VW-IS-EQ by 20% and assigns 2.5 times the per-hour

                                                                                                                                                 16

likelihood of plain GARCH to the realized price changes. The structural baseline accounts for most
of that gain, with the GARCH layer providing the remainder. GARCH is therefore complementary
to the structural state variables, not a substitute for them. Every difference reported in this
subsection is also significant on VW-QLIKE-TSRV; the levels are in Table 3.

4.2.   Activity scaling within DR-AS
The remaining modeling choice within the DR-AS form is how measured activity enters the order-
flow channel. Table 3 reports the levels for the four activity proxies used
                                                                         √ in the structural DR-AS
specifications, and Table 5 the paired bootstrap differences relative to V .

  Table 5: Activity√scaling within the √
                                       structural DR-AS family: paired
                                                                   √ contract-cluster bootstrap differ-
  ences relative to V , ∆ = S(ν) − S( V ), so positive values favor V . Levels are reported in Table 3.

       ν(V ) proxy   ∆ VW-IS-EQ [95% CI]     ∆ VW-QLIKE [95% CI]        ∆ VW-QLIKE-TSRV [95% CI]
       log(1 + V )   0.002 [−0.003, 0.007]         0.06 [0.02, 0.11]       −0.13 [−0.19, −0.07]
       constant      0.003 [−0.002, 0.009]         0.11 [0.05, 0.20]       −0.11 [−0.18, −0.03]
       V             0.004 [−0.000, 0.008]         0.17 [0.11, 0.25]          0.55 [0.47, 0.63]

                                                                                     √
     On the interval score, none of the three alternatives differs significantly from V ; the differences
                                                                                                     √
are at most 0.004. The scores that evaluate the variance level separate them. On VW-QLIKE, V
is significantly better than each alternative;
                                       √       on the realized-variance target, log(1+V ) and constant
activity are significantly better than V , and linear V is the worst proxy on both. Concave activity
proxies therefore dominate linear
                                √ scaling, while the ranking among the concave proxies depends on
the variance proxy. We keep V as the headline proxy because it is significantly better on VW-
QLIKE and no worse on the interval score, at the cost of a significant deficit on the realized-variance
target.

4.3.   Independence of interval violations
A good interval forecast must do more than cover the realized price 95% of the time. In the
conditional-coverage framework of Christoffersen [1998], violations, the hours in which the realized
price falls outside the interval, should also be independent over time. If violations arrive in clusters,
the forecast has the average size of price moves right but fails to raise the interval when volatility
picks up and lower it when volatility subsides. A structural model without a time-series recursion
is exposed to exactly this failure.
    We test independence with a statistic adapted to a panel of many short contract series. Let
Iit ∈ {0, 1} indicate a violation of contract i’s interval at hour t, let Ei be the set of pairs of
consecutive observed hours of contract i, Li = |Ei |, and n11,i = (u,v)∈Ei Iiu Iiv the number of
                                                                       P

consecutive violation pairs. Conditional on the Ki violations of contract i over its Ni observed
hours, random placement of those violations yields µi = Li Ki (Ki − 1)/[Ni (Ni − 1)] such pairs, and

                                                      i (n11,i − µi )
                                                    P
                                         Crate =           P                                        (14)
                                                            i Li

is the excess number of consecutive violation pairs per transition, positive under clustering and neg-
ative under anti-clustering. Pooling the transitions of all contracts into Christoffersen’s likelihood-
ratio test would confound within-contract dependence with differences in violation rates across
contracts. A violation in the current hour mostly identifies a contract that violates often, which
raises the pooled probability of a violation in the next hour whether or not violations are serially

                                                      17

dependent. For plain GARCH, for example, the pooled probability of a violation is 0.007 after a
non-violation but 0.074 after a violation, yet Crate is essentially zero. Appendix E gives the deriva-
tion and the exact variance of (14), and also reports the pooled Christoffersen statistics for the
same specifications. Confidence intervals are event-cluster bootstrap intervals, because contracts
on the same underlying event may share shocks.

                                                    8                                                         structural
                                                                                                              × ARCH(1)
            (> 0 clustering, < 0 anti-clustering)

                                                                                                              × GARCH(1,1)
                                                    6

                                                    4
                        Crate × 1000




                                                    2

                                                    0

                                                    2

                                                    4
                                                    DR-AS ( V)   Deadline resolution       Archak Ipeirotis       none (plain)
                                                                               Structural term

  Figure 3: Violation clustering on the calibrated 95% intervals. Crate × 1000 for each structural term
  alone and scaled by the ARCH(1) and GARCH(1,1) multipliers, and for the plain dynamic benchmarks.
  Positive values indicate clustering, negative values anti-clustering. Error bars are 95% event-cluster
  bootstrap intervals.

    Figure 3 reports Crate for each structural term alone and scaled by the ARCH and GARCH
multipliers. The structural DR-AS forecast leaves clear clustering, Crate = +0.0042. The GARCH
multiplier reduces it to −0.0008, about one-fifth of the structural value in magnitude, with hour-
level coverage of 95.5%. This residual is slightly negative and statistically different from zero,
so the multiplier leaves a small amount of anti-clustering rather than exact independence. The
ARCH multiplier overshoots into anti-clustering of similar magnitude to the original clustering,
−0.0040. GARCH × deadline resolution (+0.0015) and GARCH × Archak–Ipeirotis (+0.0025)
remain significantly clustered. Plain GARCH has a Crate near zero only because its intervals cover
99% of hours.
    The structural term sets the level of conditional variance, and the GARCH multiplier helps to fix
the timing of departures from it. Only the combination of DR-AS and the GARCH multiplier comes
close to independence. With deadline resolution or the Archak–Ipeirotis shape as the structural
term, the same multiplier reduces the clustering but leaves it significantly positive.


5.    Category Heterogeneity and Model Portability
The pooled comparison in Section 4 treats the Kalshi panel as one forecasting target. This section
asks whether that result travels across categories, or instead reflects the large, liquid categories that
dominate the volume-weighted criterion. The answer has three parts. The promoted specifications
win or tie in most major categories, re-estimating them within a category does not improve their
forecasts, and categories differ sharply in difficulty and in the concentration of large price moves.



                                                                                  18

5.1.   Category composition
The per-category exercises below use the 11 categories with at least 400 contracts, enough for
category-level estimation and for contract-cluster inference. The remaining five named categories
are shown in Table 6 for sample-composition accounting but are too small for stable category-
specific fits.

  Table 6: Sample composition by Kalshi category, ordered by share of volume within each block. The
  dashed line separates the eleven major categories used in the per-category analysis from the five smaller
  categories. Volume totals are in millions of contracts. The final column reports the specification in
  Table 3 with the lowest VW-IS-EQ in each category under the global fit; DR is deadline resolution. A
  further 19,045 contract-hours carry no category label and are omitted.

 Category                 Contract-hours Share of obs Volume (M) Share of vol Best global spec
 Commodities                      48,781        0.7%            29        0.1%   GARCH×DR-AS
 Climate and Weather             120,464        1.8%            41        0.2%   GARCH×DR
 Companies                       147,990        2.2%            76        0.4%   GARCH×activity-scaled DR
 Science and Technology          175,103        2.6%           109        0.5%   GARCH×DR
 Mentions                        399,331        5.9%           193        0.9%   GARCH×Archak–Ipeirotis
 Crypto                          274,860        4.1%           264        1.2%   GARCH×DR
 Entertainment                   862,013       12.8%           616        2.9%   ARCH×DR-AS
 Economics                       467,961        6.9%           677        3.2%   ARCH×DR-AS
 Elections                       477,069        7.1%           741        3.5%   GARCH×DR-AS
 Politics                        954,658       14.2%         2,058        9.7%   GARCH×DR
 Sports                        2,680,489       39.8%        16,226       76.8%   GARCH×DR-AS
 Transportation                    3,441        0.1%             1        0.0%   GARCH×DR
 Social                            4,529        0.1%             1        0.0%   DR-AS
 World                            13,091        0.2%             4        0.0%   ARCH×DR-AS
 Health                           22,708        0.3%             6        0.0%   GARCH×DR
 Financials                       81,833        1.2%            74        0.4%   GARCH×DR


   The category distribution is highly concentrated. Sports alone accounts for 40% of contract-
hours and 77% of volume, and Sports and Politics together for 54% and 87%. The 11 major
categories account for 98% of contract-hours and 99.6% of volume, while the five smaller categories
together have 125,602 contract-hours and little weight in the volume-weighted criterion.

5.2.   Model portability across major categories
The final column of Table 6 shows that the category winners do not fragment into unrelated
models. Among the 11 major categories, the best specification retains the deadline-resolution
backbone p(1 − p)/τ in ten; the exception is Mentions, where GARCH × Archak–Ipeirotis is best.
The winners differ only in whether that backbone is augmented by the order-flow term Kν(V )s2 /4,
which appears in five of the eleven, by the activity rescaling, which appears in one, and by GARCH
or ARCH dynamics, which appear in all eleven. No major category is best served by a plain
ARCH/GARCH specification. Category heterogeneity therefore changes the preferred member of
the family, not the broad volatility architecture.
    Point-estimate winners are a coarse summary, because several specifications are close within
most categories. Table 7 therefore reports paired comparisons category by category, using the
bootstrap of Section 4 restricted to one category’s contracts, and Figure 4 shows the within-category
VW-IS-EQ of four representative specifications. The structural core transfers: DR-AS improves
significantly on the Archak–Ipeirotis benchmark and on deadline resolution alone on VW-QLIKE
in every major category. On VW-IS-EQ it improves significantly on each benchmark in eight of


                                                       19

Table 7: Per-category paired comparisons under the global fit. Each entry is ∆B−A = S(B) − S(A) for
the pair A versus B named in the column header, so positive values favor the paper’s specification A;
an asterisk marks a paired contract-cluster bootstrap 95% interval that excludes zero. DR is deadline
resolution alone and G abbreviates GARCH.

                                                          DR-AS vs Archak–Ipeirotis                        DR-AS vs DR                G×DR-AS vs plain G
     Category                                              ∆ EQ           ∆ QLIKE                       ∆ EQ         ∆ QLIKE ∆ EQ                     ∆ QLIKE
                                                                 ∗                  ∗                                            ∗            ∗
     Sports                  0.065                                           3.47                       0.019           0.44          0.143            2.00∗
     Politics                0.017                                          11.13∗                      0.026∗           5.57∗        0.081∗           0.59∗
     Elections               0.032∗                                         15.80∗                      0.050∗           7.89∗        0.214∗           2.00∗
     Economics               0.076∗                                          4.25∗                      0.067∗           2.71∗        0.166∗           1.84∗
     Entertainment           0.051∗                                         10.17∗                      0.046∗           2.57∗        0.216∗           1.66∗
     Crypto                 0.038∗                                           4.18∗                      0.021∗           2.53∗        0.272∗           2.18∗
     Mentions               −0.034∗                                         38.25∗                     −0.032∗           1.31∗        0.134∗           1.05∗
     Science and Technology 0.022∗                                          12.30∗                      0.034∗           4.14∗        0.270∗           1.64∗
     Companies               0.104∗                                         14.52∗                      0.104∗          10.58∗        0.241∗           1.47∗
     Climate and Weather    −0.033                                          8.35∗                       0.001           3.00∗         0.171∗           1.22∗
     Commodities            0.058∗                                           6.81∗                      0.045∗           3.40∗        0.252∗           1.01∗




                                      0.8
                                                                                                      Deadline resolution (DR)        DR-AS ( V)
                                      0.7                                                             GARCH × DR                      GARCH × DR-AS ( V)

                                      0.6
          VW-IS-EQ (lower = better)




                                      0.5

                                      0.4

                                      0.3

                                      0.2

                                      0.1

                                      0.0
                                            Spo
                                               rts       tics   ent   ics     ons          pto             tion
                                                                                                                s
                                                                                                                  olog
                                                                                                                       y
                                                                                                                              anie
                                                                                                                                   s
                                                                                                                                     ath
                                                                                                                                         er
                                                                                                                                            ditie
                                                                                                                                                  s
                                                     Poli rtainm conom Electi           Cry           Men Techn Comp nd We ommo
                                                             e      E
                                                         Ent                                             e an
                                                                                                              d
                                                                                                                              ate
                                                                                                                                  a     C
                                                                                              Sc   ei nc                 Clim

Figure 4: Within-category VW-IS-EQ (lower is better) under the global fit for four representative
specifications, deadline resolution alone, GARCH × deadline resolution, DR-AS, and GARCH × DR-
AS, across the 11 major categories, ordered by volume.




                                                                                        20

eleven categories, and the point estimate favors DR-AS in nine and ten categories respectively, with
Mentions the one significant reversal. The dynamic layer transfers: GARCH × DR-AS improves
significantly on plain GARCH on both scores in every major category. Its lead over the other
multiplicative specifications is less uniform; GARCH × deadline resolution is as good or better in
several mid-sized categories, so that advantage comes from the largest categories, Sports, Politics,
Elections, and Economics.

5.3.   Parameter portability
Model portability asks which specification works across categories. Parameter portability asks
whether a given specification needs separate category-level estimates. For each of the two promoted
specifications, the global fit estimates parameters on the pooled training panel and applies them
to every category in the test month; the per-category fit re-estimates the same specification within
each category. The expanding-window splits and metrics are otherwise identical, and both fits are
scored with interval quantiles calibrated on the category. Because this exercise is restricted to the
eleven major categories, score levels are not directly comparable to the pooled panel in Table 3.
We measure the effect of category-specific refitting by
                                          VW-IS-EQcatfit − VW-IS-EQglobal
                         ∆VW-IS-EQ =                                      ,
                                                 VW-IS-EQglobal
so ∆VW-IS-EQ is a relative change and positive values mean that per-category refitting worsens
the interval score.
  Table 8: Global fit versus per-category fit over the eleven major categories, volume-weighted.
  ∆VW-IS-EQ is the relative change in VW-IS-EQ (percent).

                               VW-IS-EQ VW-Cov-EQ VW-IS-EQ VW-Cov-EQ
       Specification                                                 ∆VW-IS-EQ
                                global    global   per-cat   per-cat
              √
       DR-AS ( V )  √             0.645        0.940         0.657        0.928         +1.8%
       GARCH×DR-AS ( V )          0.577        0.957         0.594        0.937         +3.0%


    Table 8 is a refitting exercise, not a new pooled horse race: it asks whether holding a specification
fixed and estimating it separately by category improves out-of-sample performance and results
showed it does not. Re-estimating the parameters raises VW-IS-EQ for both specifications. Volume-
weighted coverage falls below the nominal 95% for both models, with the largest drop in Politics.
At the category sample sizes available here, pooling therefore appears to be the more robust way
to estimate the structural family.
    Figure 5 repeats the comparison at the category level for GARCH × DR-AS. Refitting improves
the score in only two of the eleven major categories, Economics and Crypto, and worsens it in the
other nine, with the largest deterioration in Politics. The two largest categories by volume, Sports
and Politics, both fail to improve under refitting, so the volume-weighted comparison in Table 8
reflects this deterioration. Category-specific parameter estimates do not reliably improve on the
global fit.

5.4.   Smooth resolution and event-concentrated risk
Portability does not mean equal difficulty. The best global-fit VW-IS-EQ ranges from 0.12 in
Economics to 0.71 in Sports, a roughly sixfold difference. Figures 4 and 6 suggest that this spread
is tied to the category’s information environment, not to a need for unrelated model architectures.

                                                   21

                 Sports                                                                                                                      per-category fit better
                                                                                                                                40           per-category fit worse




                                                                                         VW-IS-EQ, per-category vs global (%)
              Mentions
          Commodities                                                                                                           30
   Climate and Weather
         Entertainment                                                                                                          20
            Companies
                Politics
                                                                                                                                10
                 Crypto
              Elections
                                                                                                                                 0
Science and Technology
                                                          per-category fit better
             Economics                                    per-category fit worse
                           0.1   0.2      0.3     0.4    0.5       0.6        0.7                                                           s to        s nt ts y                             s er      s s s
                                       VW-IS-EQ (lower = better)                                                                    no   mic Cryp panie inme Spor nolog ction eath ntion oditie Politic
                                                                                                                                                         a                 h           l e         e
                                                                                                                                Eco               m
                                                                                                                                                Co ntert               Tec           E d
                                                                                                                                                                                           an
                                                                                                                                                                                              W M m
                                                                                                                                                                                                     Co
                                                                                                                                                                                                        m
                                                                                                                                                   E
                                                                                                                                                                 e and               a te
                                                                                                                                                           e n c               l i m
                                                                                                                                                                             C
                                                                                                                                                       Sci

   (a) Global fit versus per-category fit, by category.                              (b) Relative change in VW-IS-EQ from global to per-
                                                                                     category fit.
                                                            √
  Figure 5: Per-category refitting of GARCH × DR-AS ( V ) across the 11 major categories. Panel (a):
  the open circle is the category-level VW-IS-EQ under the global fit; the arrow points to the per-category-
  fit value. Panel (b): the relative change ∆VW-IS-EQ; negative values (blue) indicate that per-category
  refitting improves the score, positive values (red) indicate that it worsens the score.


    Economics is the smooth-resolution endpoint. In Figure 4, the three specifications that add
the order-flow term, GARCH dynamics, or both have nearly identical VW-IS-EQ in Economics,
between 0.124 and 0.128, while deadline resolution alone is clearly worse at 0.195. Figure 6 shows the
corresponding large-move pattern. Economics is the only major category whose volume-weighted
share of large-move hours, 3.0%, is below its observation share, 4.9%. Trading volume is therefore
not concentrated in the large-move tail. This fits the category’s economic structure: Economics
contracts often resolve around scheduled macroeconomic releases such as CPI, employment, and
GDP, where the resolution date is fixed and much of the price movement is the gradual incorporation
of public information before the release.
    Sports is the event-concentrated endpoint. In Figure 4, the four specifications are again close to
each other, but at a much higher level, between 0.714 and 0.762. The order-flow term and GARCH
dynamics add only modest improvement over deadline resolution relative to the overall difficulty
of the category. Figure 6 shows why the volume-weighted score is so hard to reduce. Only 4.1%
of Sports hours fall in the large-move tail, but those hours carry 47.8% of Sports volume. Thus
nearly half of the volume-weighted Sports evaluation is concentrated in jump-like hours. Sports
contracts resolve around discrete game states and events such as goals, injuries, period breaks, and
substitutions, whose next-hour price impact is hard to anticipate from smooth forecast-origin state
variables. Section 5.5 separates the single-game markets that account for most of this concentration.
    The other major categories lie between these endpoints. Category heterogeneity therefore does
not overturn the structural-family result, but it shows where the smooth conditional-variance ap-
proximation is weakest. The model is closest to its intended setting in smooth-resolution categories
and most incomplete in event-concentrated markets, where an event clock or jump component for
public information would be a natural extension.




                                                                                    22

                                                                                                                               47.8%
                                Sports            4.1%
                                                                                            24.0%
                          Commodities                                   13.5%
                                                                            15.8%
                             Mentions                      7.6%
                                                                        13.0%
                   Climate and Weather                             10.4%
                                                                       12.8%
                           Companies                5.4%
                                                                      12.3%
                         Entertainment                6.4%
                                                              9.5%
                               Crypto                  6.2%
                                                       6.2%
                               Politics           3.9%
                                                    4.8%
                             Elections        2.4%
                                                    4.8%
                Science and Technology          3.2%
                            Economics          3.0%                                                         share of hours
                                                    4.9%                                                    volume-weighted share
                                          0                   10                    20              30            40                50
                                                                      Share of hours with | t + 1| $0.05 (%)

  Figure 6: Share of hourly observations with |εi | ≥ $0.05 across the 11 major categories; light bars are
  shares of hours and dark bars are volume-weighted shares.


5.5.   Sports: single-game and other markets
Single-game markets are contracts whose outcomes are determined by one game, match, fight, or
race, typically lasting one to four hours, including player props, half- or quarter-game markets,
and single-game parlays. Other Sports markets cover single-day sessions or longer events such as
championships, series, and season awards. Single-game prices move in bursts. A typical single-game
contract makes 54% of its total mid-quote movement in its three largest hourly moves, compared
with 31% for other Sports contracts. We label each Sports series as single-game or other by hand,
keep the global fits, and split only the test observations.

  Table 9: Single-game and other Sports markets under the global fit. Panel A reports sample composi-
  tion. Panel B reports VW-IS-EQ and VW-QLIKE; the last two rows report the paired contract-cluster
  bootstrap difference DR-AS minus GARCH × DR-AS, so positive values favor the GARCH layer, and
  its 95% interval.

Panel A. Sample                                     All                                     Single-game                              Other
Contracts                                         20,901                                         12,809                              8,092
Share of hours                                    100%                                           42.3%                               57.7%
Share of volume                                   100%                                           76.5%                               23.5%
Panel B. Forecast accuracy            IS-EQ                   QLIKE                      IS-EQ           QLIKE           IS-EQ               QLIKE
GARCH×DR-AS                               0.714               −3.462                     0.838           −2.676           0.322              −5.961
GARCH×DR                                  0.736               −3.184                     0.869           −2.434           0.313              −5.570
DR-AS                                     0.743               −3.167                     0.878           −2.430           0.302              −5.565
DR                                        0.762               −2.729                     0.884           −2.421           0.366              −3.730
Archak–Ipeirotis                          0.807               0.303                      0.936           0.808            0.389              −1.340
DR-AS − GARCH×DR-AS         0.023          0.273          0.037          0.236          −0.020           0.394
95% Confidence Interval [0.007, 0.042] [0.219, 0.322] [0.017, 0.062] [0.176, 0.292] [−0.040, −0.004] [0.281, 0.498]


   Table 9 shows that DR-AS has an interval score of 0.878 in single-game markets, almost three
times its 0.302 in other Sports markets. With 76.5% of Sports volume, single-game markets account

                                                                                23

                        VW-IS-EQ (lower is better)                                  VW-QLIKE (lower is better)
        1.0                                                        0
                      0.878 0.884
              0.838
        0.8                                                        1
                                                                   2
        0.6                                                               2.68     2.43    2.42
                                                                   3
        0.4                                                        4                                               3.73
                                                      0.366
                                        0.322 0.302
                                                                   5
        0.2                                                                                                 5.57
                                                                   6                                 5.96
        0.0                                                        7
                 Single-game               Other Sports                        Single-game             Other Sports
                                             GARCH × DR-AS             DR-AS          DR

  Figure 7: VW-IS-EQ (left) and VW-QLIKE (right) under the global fit for GARCH × DR-AS, DR-AS,
  and deadline resolution on single-game and other Sports markets. Lower is better for both metrics.


for about 90% of the pooled DR-AS score of 0.743. These markets also account for the concentration
of large moves documented in Section 5.4.
    The structural results of Section 4.1 carry over to other Sports markets. There DR-AS improves
on both deadline resolution and Archak–Ipeirotis on the interval score, and assigns 2.5 and 8.3 times
their per-hour likelihood to the realized price changes.
    The GARCH layer plays a different role in the two subsets. It raises the per-hour likelihood of
DR-AS in both, by 13% in single-game markets and 22% in other Sports markets, but it improves
the intervals only in single-game markets, lowering the interval score from 0.878 to 0.838 (Figure 7).
In other Sports markets, DR-AS alone already gives the best intervals, and adding GARCH makes
them slightly worse. This matches the division of labor in Section 4.3. The structural term sets the
level of conditional variance, and the GARCH multiplier corrects the timing of departures from it.
Timing matters most when information arrives in bursts, as it does during a game. When prices
move gradually toward a distant resolution, the structural level alone is enough.


6.    Conclusion
This paper builds the case that prediction-market volatility is shaped by features that ordinary
asset-price volatility models do not encode: binary payoffs, fixed resolution dates, bounded proba-
bility prices, and information-sensitive order flow. In the Kalshi panel, forecasts built from these
state variables substantially outperform plain ARCH/GARCH and HAR-RV benchmarks, while a
multiplicative GARCH layer provides a further but smaller improvement and reduces the clustering
of interval violations that the structural forecast leaves behind to a small residual. The main em-
pirical lesson is therefore that time-series persistence works best after conditioning on the structure
of the contract.
    Several extensions follow naturally. First, the arrival rate of informed order flow depends only
on trading volume; future work could let it respond to public information events as well, capturing
the fact that public information events and informed trading often arrive together. Second, public
information moves the price smoothly in the model, and only order flow moves it in jumps; event-
heavy markets such as single-game Sports markets suggest the value of adding a jump or event-clock
component for public information as well, especially around scheduled announcements, game states,


                                                              24

or other discrete information releases. These extensions would move the model from a parsimonious
structural forecasting rule toward a richer description of how beliefs evolve in real time.




                                               25

References
T. G. Andersen and T. Bollerslev. Deutsche mark-dollar volatility: intraday activity patterns,
 macroeconomic announcements, and longer run dependencies. Journal of Finance, 53(1):219–
 265, 1998.

T. G. Andersen, T. Bollerslev, F. X. Diebold, and P. Labys. Modeling and forecasting realized
 volatility. Econometrica, 71(2):579–625, 2003.

N. Archak and P. G. Ipeirotis. Modeling volatility in prediction markets. In ACM Conference on
 Electronic Commerce, pages 197–206, 2010.

T. Bollerslev. Generalized autoregressive conditional heteroskedasticity. Journal of Econometrics,
 31(3):307–327, 1986.

P. F. Christoffersen. Evaluating interval forecasts. International Economic Review, 39(4):841–862,
  1998.

F. Corsi. A simple approximate long-memory model of realized volatility. Journal of Financial
 Econometrics, 7(2):174–196, 2009.

Shaw Dalen. Toward black–scholes for prediction markets: A unified kernel and market-maker’s
 handbook, 2025.

D. Easley and M. O’Hara. Time and the process of security price adjustment. Journal of Finance,
 47(2):577–605, 1992.

R. F. Engle. Autoregressive conditional heteroscedasticity with estimates of the variance of united
 kingdom inflation. Econometrica, 50(4):987–1007, 1982.

R. F. Engle and J. G. Rangel. The spline-GARCH model for low-frequency volatility and its global
 macroeconomic causes. Review of Financial Studies, 21(3):1187–1222, 2008.

R. F. Engle and M. E. Sokalska. Forecasting intraday volatility in the US equity market: multi-
 plicative component GARCH. Journal of Financial Econometrics, 10(1):54–83, 2012.

Stewart N. Ethier and Thomas G. Kurtz. Markov Processes: Characterization and Convergence.
  Wiley Series in Probability and Mathematical Statistics. John Wiley & Sons, 1986.

Stewart N. Ethier and M. F. Norman. Error estimate for the diffusion approximation of the wright–
  fisher model. Proceedings of the National Academy of Sciences of the United States of America,
  74(11):5096–5098, 1977. doi: 10.1073/pnas.74.11.5096.

L. R. Glosten and P. R. Milgrom. Bid, ask and transaction prices in a specialist market with
  heterogeneously informed traders. Journal of Financial Economics, 14(1):71–100, 1985.

Tilmann Gneiting and Adrian E. Raftery. Strictly proper scoring rules, prediction, and estimation.
 Journal of the American Statistical Association, 102(477):359–378, 2007.

P. R. Hansen, A. Lunde, and J. M. Nason. The model confidence set. Econometrica, 79(2):453–497,
  2011.

R. Hanson. Combinatorial information market design. Information Systems Frontiers, 5(1):107–
 119, 2003.

                                                26

J. Hasbrouck. Measuring the information content of stock trades. Journal of Finance, 46(1):
  179–207, 1991.

S. Karlin and H. M. Taylor. A Second Course in Stochastic Processes. Academic Press, 1981.

C. F. Manski. Interpreting the predictions of prediction markets. Economics Letters, 91(3):425–429,
 2006.

A. J. Patton. Volatility forecast comparison using imperfect volatility proxies. Journal of Econo-
 metrics, 160(1):246–256, 2011.

V. Restocchi, F. McGroarty, E. Gerding, and J. E. V. Johnson. The stylized facts of prediction
 markets: Analysis of price changes. Physica A, 515:159–170, 2018.

G. E. Tauchen and M. Pitts. The price variability-volume relationship on speculative markets.
 Econometrica, 51(2):485–505, 1983.

The Wall Street Journal. Why almost everyone loses-except a few sharks-on polymarket and kalshi.
 The Wall Street Journal, May 2026.

R. L. Winkler. A decision-theoretic approach to interval estimation. Journal of the American
 Statistical Association, 67(337):187–191, 1972.

J. Wolfers and E. Zitzewitz. Prediction markets. Journal of Economic Perspectives, 18(2):107–126,
  2004.

L. Zhang, P. A. Mykland, and Y. Aït-Sahalia. A tale of two time scales: Determining integrated
  volatility with noisy high-frequency data. Journal of the American Statistical Association, 100
  (472):1394–1411, 2005.




                                                27

A.     Wright-Fisher Structural Learning Model
This appendix gives the structural learning model behind the Wright-Fisher deadline-resolution
channel of Section 2.1. Section A.1 sets up a primitive Bayesian learning chain in which the market
observes a stream of weak binary public signals about the eventual settlement state. Section A.2
shows that this chain converges weakly to the neutral Wright-Fisher diffusion as the signal strength
vanishes. Section A.3 establishes the calendar-time variance-budget identity used to justify the
deadline clock.

A.1.   Primitive Public-Signal Experiment and Bayesian Learning
We micro-found the Wright-Fisher channel in information time u. The object of learning is the
single terminal settlement state Θ, not a sequence of new binary outcomes. For t < T , the market
does not observe Θ directly. Instead, it observes pre-settlement public signals whose distributions
depend on that same terminal state. Thus

                                       peu = P(Θ = 1 | FuP )

is the market’s posterior probability that the final settlement will be YES after observing public
information up to information time u. When both channels are present, the same local calculation
is applied at the current full posterior pt = P(Θ = 1 | Ft ).
    Over a small information-time interval [u, u + ∆u], the market observes a binary public micro-
signal
                                            Xu+∆u ∈ {0, 1}.
Here X = 1 means that the newly arrived public information leans toward a YES settlement, and
X = 0 means that it leans toward a NO settlement. The variable Xu+∆u is not the settlement
outcome itself; it is an intermediate observation about the eventual settlement state. Public signal
innovations are assumed conditionally independent across disjoint small intervals given the current
information and the true state. Set               √
                                              δ = ∆u.
The primitive experiment is a mixture of a weak truth-aligned component and a consensus-baseline
component:
                 
                 Θ,   with probability δ,
       Xu+∆u =                                        Z | FuP ∼ Bernoulli(peu ),   Z ⊥ Θ | FuP .
                 Z,   with probability 1 − δ,

The first branch is a reduced-form representation of a public signal component aligned with the
eventual settlement state, not literal early settlement. The market observes only Xu+∆u , not the
branch from which it came. Equivalently,

                             P(Xu+∆u = 1 | Θ, FuP ) = (1 − δ)peu + δΘ.

Ordinary public information is interpreted relative to the current market consensus peu , but each
micro-signal has a small tilt toward the true state. If Θ = 1, then

                             P(X = 1 | Θ = 1, FuP ) = peu + δ(1 − peu ),

and if Θ = 0, then
                                P(X = 1 | Θ = 0, FuP ) = peu (1 − δ).

                                                 28

Hence
                      P(X = 1 | Θ = 1, FuP ) − P(X = 1 | Θ = 0, FuP ) = δ > 0.
The public signal is therefore genuinely truth-bearing: a YES-leaning signal is more likely when the
true state is YES, and a NO-leaning signal is more likely when the true state is NO. The adaptive
baseline is not a claim that the truth itself is drawn from Bernoulli(peu ); it is a statement about
how public news is read relative to the market’s current expectation.
Predictive distribution, Bayes update, and local moments. Before observing X, the market
averages over the two truth states. Using P(Θ = 1 | FuP ) = peu ,

                     P(X = 1 | FuP ) = peu [peu + δ(1 − peu )] + (1 − peu )[peu (1 − δ)]
                                       = peu .

Thus
                                     Xu+∆u | FuP ∼ Bernoulli(peu ).                               (15)
This is a predictive statement about the next public signal; the terminal state Θ is fixed, and peu is
the market’s posterior probability given current information.
   Bayes’ rule gives the posterior after a YES-leaning public signal:

                                    pe+                        P
                                      u+∆u = P(Θ = 1 | X = 1, Fu )
                                               peu [peu + δ(1 − peu )]
                                            =
                                                 P(X = 1 | FuP )
                                            = peu + δ(1 − peu ).

After a NO-leaning public signal,

                                    pe−                        P
                                      u+∆u = P(Θ = 1 | X = 0, Fu )
                                               peu (1 − peu )(1 − δ)
                                            =
                                                      1 − peu
                                            = peu (1 − δ).

Both cases can be written as the forecast-error update

                                    peu+∆u − peu = δ(Xu+∆u − peu ).                               (16)

The learning rate multiplying the forecast error is δ; the realized jump size still depends on peu
through the surprise X − peu .
   Using (15) and (16),

                          E[peu+∆u − peu | FuP ] = δ{E[Xu+∆u | FuP ] − peu } = 0,

                       Var(peu+∆u − peu | FuP ) = δ 2 Var(Xu+∆u | FuP )
                                                 = peu (1 − peu )∆u.

The public posterior is therefore a zero-drift martingale in information time, and its local variance
is proportional to remaining binary uncertainty. The variance peu (1 − peu ) is the predictive variance
of a truth-bearing public signal, not the result of drawing the terminal state from the current
posterior.


                                                     29

A.2.    Diffusion Limit
We now sketch the diffusion-limit argument by which the chain of Section A.1 converges weakly to
the neutral Wright-Fisher diffusion.
                           √         The arguments are standard.
     Set h = ∆u and δ = h, and consider the piecewise-constant interpolation of the chain in
Section A.1. Conditional on pekh = p, the chain has zero conditional drift (so pe is a martingale),
conditional second moment E[(pe(k+1)h − p)2 | pekh = p] = h p(1 − p), and bounded one-step jumps
                    √
|pe(k+1)h − pekh | ≤ h. The jump bound implies the Lindeberg condition, ruling out macroscopic
jumps in the limit. A Taylor expansion of any f ∈ C 2 ([0, 1]) then gives uniform convergence
of the discrete generator to Af (p) = 21 p(1 − p)f ′′ (p), the generator of the neutral Wright-Fisher
diffusion of population
                    p genetics [Karlin and Taylor, 1981, Ethier and Norman, 1977]. The diffusion
coefficient σ(p) = p(1 − p) vanishes at theR boundary, making 0 and 1 absorbing, and is 21 -Hölder
on [0, 1]; the Yamada-Watanabe condition 0+ du/u = ∞ then yields pathwise uniqueness, so the
martingale problem for A is well posed. Combined with compactness of the state space [0, 1], the
martingale-problem convergence theorem [Ethier and Kurtz, 1986, Ch. 4, Cor. 8.7] delivers

                                      pe h ⇒ pe               in D([0, ∞), [0, 1]),

where the limit pe is the neutral Wright-Fisher diffusion
                                          q
                                 dpeu =                        eP ,
                                               peu (1 − peu ) dB               peu ∈ [0, 1],
                                                                 u

with 0 and 1 absorbing.

A.3.    Calendar-Time Variance Budget
We now establish the variance-budget identity (3) used in Section 2.1 to justify the deadline clock.
Recall the calendar-time Wright-Fisher SDE
                                                       s
                                                             pPu (1 − pPu )
                                          dpPu =                            dWuP .
                                                                 T −u

   Fix t < T and let τ ∈ [t, T ). Applying Itô’s formula to (pPu )2 on [t, τ ] and substituting the SDE,
                                                     s
                                                                                     Z τ P
                                                                                        pu (1 − pPu )
                                         Z τ
                                                         pPu (1 − pPu )
                 (pPτ )2 − (pPt )2 = 2         pPu                      dWuP +                          du.   (17)
                                          t                  T −u                     t        T −u
   The stochastic integrand
                                                   s
                                                       pPu (1 − pPu )
                                 Hu = 2pPu                            ,         u ∈ [t, τ ],
                                                           T −u

is continuous and adapted. Since pPu ∈ [0, 1] and T − u ≥ T − τ > 0 on [t, τ ],
                             Z τ                      Z τ
                                                                4       4(τ − t)
                                               
                             E       Hu2 du        ≤               du =          < ∞.
                                 t                       t    T −τ       T −τ
       R·
Thus t Hu dWuP is an L2 martingale and has zero conditional mean given FtP . Taking E[· | FtP ]
on both sides of (17),
                                                                  "Z                              #
                         h                i                              τ pP (1 − pP )
                                                                            u       u
                       E (pPτ )2 FtP − (pPt )2 = E                                        du FtP .
                                                                     t       T −u

                                                                30

By the martingale property E[pPτ | FtP ] = pPt , the left-hand side equals Var[pPτ | FtP ], yielding the
general variance-budget identity
                                                              "Z                               #
                                                                   τ pP (1 − pP )
                                                                      u       u
                                Var[pPτ | FtP ] = E                                 du   FtP                                (18)
                                                               t            T −u

for every τ ∈ [t, T ), which is (3).
    It remains to pass τ ↑ T . The process pPτ is bounded in [0, 1] and absorbs at the boundary, so
pτ → pPT = Θ ∈ {0, 1}. Bounded convergence gives E[(pPτ )2 | FtP ] → E[Θ2 | FtP ] = E[Θ | FtP ] = pPt ,
 P

while conditional monotone convergence applies to the right-hand side of (18). We obtain the
terminal case                              "Z                       #
                                               T pP (1 − pP )
                                                  u       u
                       Var[pPT | FtP ] = E                    du FtP = pPt (1 − pPt ),
                                             t      T −u
which formalizes the statement that the deadline clock spends exactly the remaining binary uncer-
tainty by time T .
    The identity (3) can be integrated in closed form. Applying Itô’s formula to pPu (1 − pPu ) on [t, τ ]
and substituting the SDE,
                                                                    s
                                                                                                   Z τ P
                                                                                                      pu (1 − pPu )
                                             Z τ
                                                                        pPu (1 − pPu )
         pPτ (1 − pPτ ) − pPt (1 − pPt ) =            (1 − 2pPu )                      dWuP −                         du.   (19)
                                              t                             T −u                    t    T −u
                           p
Since |1 − 2p| ≤ 1 and p(1 − p) ≤ 1/2 on [0, 1], the stochastic integrand in (19) is bounded in
absolute value by (T − τ )−1/2 /2 on [t, τ ]. The stochastic integral is therefore an L2 martingale and
has zero conditional mean given FtP . Write
                                     h                              i
                         m(τ ) = E pPτ (1 − pPτ ) | FtP ,                     m(t) = pPt (1 − pPt ).

Taking E[· | FtP ] in (19) and using Fubini on the second integral,
                                                                     Z τ
                                                                             m(u)
                                         m(τ ) = m(t) −                           du.
                                                                        t    T −u
The right-hand side is differentiable in τ , so m solves m′ (τ ) = −m(τ )/(T − τ ) on [t, T ). Integrating
(log m)′ (τ ) = −1/(T − τ ) from t to τ gives log[m(τ )/m(t)] = log[(T − τ )/(T − t)], that is,
                                                                   T −τ
                                m(τ ) = pPt (1 − pPt )                  ,          t ≤ τ < T.                               (20)
                                                                   T −t
Remaining binary uncertainty therefore decays linearly in calendar time under the deadline clock.
  By (20) the integrand of the variance budget is constant in u,

                                    m(u)  pP (1 − pPt )
                                         = t            ,                      t ≤ u < T,
                                    T −u     T −t
so substituting into (3) with τ = t + ∆,

                                                                            pP (1 − pPt )
                                                         Z t+∆
                               h                  i                m(u)
                           Var pPt+∆ | FtP =                            du = t            ∆
                                                          t        T −u        T −t
for every ∆ ≤ T − t, which is the one-step variance (4) used in Section 2.1. Setting ∆ = T − t
recovers the terminal case above.

                                                                   31

B.    The Variance Decomposition
Write the price process (7) as pt = p0 + Mt + JtQ , where
                                                          s
                                                    Z t
                                                              pu− (1 − pu− )
                                      Mt =                                   dWuP
                                                     0            T −u

is a continuous local martingale and JtQ =
                                                           P
                                                        Y collects the order-flow jumps. Each jump
                                                  k≤NtQ k
                                                Q
satisfies E[Yk | FTk − ] = 0 and |Yk | ≤ 1, so J is a local martingale. Fix t andp∆ with t + ∆ < T .
For u ≤ t + ∆ the integrand of M is bounded by (T − t − ∆)−1/2 /2, since p(1 − p) ≤ 1/2, so
M is a square-integrable martingale on [0, t + ∆]. The price is bounded in [0, 1] and is therefore
square-integrable as well, and J Q = p − p0 − M is a difference of square-integrable martingales. For
a square-integrable martingale,

                              Var(pt+∆ − pt | Ft ) = E[⟨p⟩t+∆ − ⟨p⟩t | Ft ] .                                            (21)

    The quadratic covariation of a continuous local martingale with a purely discontinuous one is
identically zero,                              X
                                  [M, J Q ]t =   ∆Mu ∆JuQ = 0,
                                                              u≤t

because M has no jumps. Hence [p] = [M ] + [J Q ], and taking compensators, ⟨p⟩ = ⟨M ⟩ + ⟨J Q ⟩.
The continuous channel contributes
                                                           Z t
                                                                pu (1 − pu )
                                           ⟨M ⟩t =                           du,
                                                              0    T −u
and the jump channel contributes the arrival rate times the per-event variance,
                                                                                               s2u
                                    Z t                                      Z t
                             Q                      Q
                          ⟨J ⟩t =         λu v (pu− , αu ) du =                      Kν(Vu )       du,
                                      0                                          0             4
where the second equality substitutes v Q = (s2 /4)[1−α2 (2p−1)2 ] from (5) and the parametrization
of Section 2.2. Substituting into (21),
                                                "Z             (                                    )         #
                                                         t+∆       pu (1 − pu )          s2
                Var(pt+∆ − pt | Ft ) = E                                        + Kν(Vu ) u              du Ft .         (22)
                                                     t                T −u                4

The decomposition is exact and carries no cross term.
   Write n(u) = E[pu (1 − pu ) | Ft ]. Itô’s formula for the jump diffusion (7) gives, for t ≤ τ < T ,
                                          Z τ                               Z τ
                                                                                     pu (1 − pu )       X
          pτ (1 − pτ ) − pt (1 − pt ) =         (1 − 2pu− ) dpu −                                 du −       (∆pu )2 ,
                                           t                                 t          T −u           t<u≤τ

where the second integral is the second-order term along the continuous part and the sum collects
the jump terms,
                    pu (1 − pu ) − pu− (1 − pu− ) − (1 − 2pu− ) ∆pu = −(∆pu )2 .
The first integral is a martingale, and the compensator of the jump sum is tτ Kν(Vu )s2u /4 du by the
                                                                                                     R

parametrization of Section 2.2. Both integrands are nonnegative and bounded on [t, τ ], so taking
E[· | Ft ] and exchanging expectation and integration gives
                                               Z τ(                     "                      #)
                                                          n(u)            s2
                         n(τ ) = n(t) −                        + E Kν(Vu ) u Ft                     du.
                                                t         T −u             4

                                                                   32

Hence n is absolutely continuous and, for almost every u,
                                             "                       #
                     ′       n(u)            s2
                   n (u) = −      − E Kν(Vu ) u Ft ,                         n(t) = pt (1 − pt ).
                             T −u             4

Dividing by T − u gives
                                        ′                       "                #
                                 n(u)             1           s2
                             
                                             =−      E Kν(Vu ) u Ft ,
                                 T −u           T −u           4
so that                           "                                      "                    #   #
                                                                            s2
                                                        Z u
                                 pt (1 − pt )                   1
                  n(u) = (T − u)              −                    E Kν(Vr ) r Ft dr .
                                    T −t                 t    T −r           4
Because p is a bounded martingale, Var(pt+∆ − pt | Ft ) = n(t) − n(t + ∆). Substituting and writing
τt = T − t,
                                                                                      "                   #
                                 pt (1 − pt )                t+∆   1           s2
                                                                     Z
          Var(pt+∆ − pt | Ft ) =              ∆ + (τt − ∆)            E Kν(Vr ) r Ft dr.                      (23)
                                      τt                   t     T −r           4

As ∆ ↑ τt the factor τt − ∆ drives the second term to zero whenever the order-flow variance rate
stays bounded, and the variance tends to pt (1 − pt ), the full budget a martingale settling in {0, 1}
must spend. Order flow redistributes that budget towards the present without changing its total.
    The first term of (23) is the deadline term of (8). Spreads and activity over the coming hour
are not observed. Holding them at their forecast-origin values makes the second term

                     s2                 τt           s2       ∆                                    
              Kν(Vt ) t (τt − ∆) log        = Kν(Vt ) t ∆ 1 −     + O (∆/τt )2 ,
                      4              τt − ∆           4       2τt
of which (8) keeps the leading term. The two agree to first order when ∆ is short relative to τt ,
and separate in the final hours of a contract, where (8) overstates the order-flow contribution.


C.    Estimation and Dynamic Recursion Details
The main paper defines the forecasting target and the forecast evaluation. This appendix records
the additional implementation details needed to interpret the horse race: how fitted scales are
estimated, how the multiplicative ARCH/GARCH component is attached to a structural baseline,
how the benchmarks are fitted, and how the dynamic state is propagated through contracts.
Quasi-likelihood and fitted scales. For each test month m, fitted quantities are estimated using
only observations in the expanding training window preceding that month. For a specification with
parameter vector θ, the training criterion is the volume-weighted Gaussian quasi-likelihood
                                                             (                        )
                                                 X                          ε2
                            θbm ∈ arg min               Vi    log h2i (θ) + 2 i           .                   (24)
                                        θ       train
                                                                           hi (θ)
                                             i∈Tm

εi = pi+1 −pi is the one-hour price innovation. The Gaussian criterion is used only to fit conditional
second moments; the interval-score evaluation does not require Gaussian standardized innovations,
and the calibrated quantiles of Section 3.3 absorb any departure from normality. The same forecast-
origin volume weights are used in estimation and in the reported VW-IS-EQ and VW-QLIKE.
    The deadline resolution and Archak–Ipeirotis benchmark specifications are parameter-free: no
fitted scale is applied to either benchmark. DR-AS estimates only the nonnegative order-flow

                                                        33

scale K, so (24) is a one-dimensional problem. Activity-scaled deadline specifications estimate
the positive activity normalization V̄ in the same way. These scalar quantities are re-estimated
separately in each expanding-window training sample.
Multiplicative recursions. The multiplicative specifications scale a structural baseline Bi by a
unit-mean dynamic component gi :

                                                                            ε2i−1
                                            h2i = c Bi gi ,        zi2 =          ,   g1 = 1,
                                                                           c Bi−1
                        ARCH(1) × B :       gi = (1 − α) + αzi2 ,                                      (25)
                    GARCH(1,1) × B :        gi = (1 − α − β) + αzi2 + βgi−1 .                          (26)

The baseline Bi is the structural predictor named in the specification: pi (1 − pi )/τi for deadline
resolution, φ2 (Φ−1 (pi ))/τi for the Archak–Ipeirotis benchmark, and h2i (K) from (8) for DR-AS. The
specifications are fitted in two stages. First, the scale inside Bi (K for DR-AS, V̄ for activity-scaled
deadline resolution) is set to its estimate from the structural fit on the same training window and
held fixed. Second, (c, α, β) are estimated jointly by (24) with h2i = c Bi gi , subject to c ≥ 0, α, β ≥
0, and α + β < 1. The recursion is initialized at the first observation of each contract with g1 = 1,
equivalently z12 = 1, so that the first dynamic forecast equals c B1 . Because gi has unconditional
mean one, c Bi is the state-dependent unconditional variance and h2i stays proportional to the
structural baseline throughout: when the structural term is small, the dynamic adjustment is small
in absolute terms, and there is no additive floor that could dominate the forecast near the price
boundaries.
Benchmark recursions. The plain dynamic benchmarks use lagged squared innovations but no
prediction-market state variables,

             ARCH(1) : h2i = ω + αε2i−1 ,          GARCH(1,1) : h2i = ω + αε2i−1 + βh2i−1 ,            (27)

estimated by (24) with ω > 0, α, β ≥ 0, and α + β < 1; the recursion is initialized at the volume-
weighted mean squared innovation of the training window. The HAR-RV benchmark regresses the
variance on realized variance over the previous hour, day, and week,
                                                                       23                        167
                 (h)          (d)          (w)           (d)        1 X     (h)          (w)  1 X      (h)
h2i = b0 + bh RVi      + bd RVi     + bw RVi ,       RVi       =          RVi−k ,     RVi       =    RVi−k ,
                                                                   24 k=0                    168 k=0
                                                                                                       (28)
           (h)
where RVi is the sum of squared five-minute mid-quote changes over the hour (ti−1 , ti ], computed
from one-minute quotes strictly before the forecast origin, and the daily and weekly averages run
over the hours with realized-variance coverage. The coefficients (b0 , bh , bd , bw ) are estimated by (24)
with the slopes constrained to be nonnegative. When a shorter window has no one-minute coverage,
its regressor is replaced by the next longer window; hours with no realized-variance history receive
the volume-weighted mean squared innovation of the training window.
Contract-level recursion. Every recursion is run separately within each contract. Lagged innova-
tions are taken only from the same contract, and the recursion resets at contract boundaries. The
first dynamic observation in a contract is omitted because no valid lagged innovation is available,
which is why the dynamic evaluation panel is slightly smaller than the closed-form panel.
     For contracts that continue from the training window into a test month, the variance state is
carried forward sequentially using only information available before each forecast origin. Parameters
are fixed at the beginning of the test month, but the variance state updates as earlier within-contract


                                                      34

innovations become observable. Future test observations are never used to estimate that month’s
parameters.
Boundary conventions. All model families use common numerical conventions near binary bound-
aries and near expiration. These conventions are applied uniformly across specifications, so relative
performance is not driven by singularities in a particular formula.


D.    Additional Model-Free Binning Diagnostics
This appendix reports the full set of model-free binning diagnostics summarized in Section 3.4.
These diagnostics are descriptive. They do not estimate DR-AS, do not control for other state
variables, and are not used to rank forecasting models. Their purpose is to show how realized price
variation moves univariately with the main observable states. They are computed on the pooled
out-of-sample evaluation sample of Section 3.3, so the binned hours are exactly the hours scored
in the forecast comparison. For each driver X, observations are sorted into pre-specified bins, and
the plotted statistic is the volume-weighted root-mean-square next-hour innovation,
                                                     sP
                                                             Vti ε2i
                                     VW-RMSb =          Pi∈b         .                            (29)
                                                           i∈b Vti

The driver-strength ratio is the largest bin VW-RMS divided by the smallest. In the figures, boxes
are volume-weighted quartiles of |εi | within each bin, and the bands around VW-RMS are 95%
contract-cluster bootstrap intervals.

  Table 10: Complete model-free driver-strength ratios. Each ratio is the maximum bin VW-RMS divided
  by the minimum bin VW-RMS.

              Rank    Driver                 Ratio     Interpretation
                1       √ to resolution τ
                      Time                   22.6×     Deadline effect
                2     1/ τ                   22.6×     Re-expression of deadline scale
                3     Time % to resolution    9.0×     Normalized time-to-resolution proxy
                4     Category                8.0×     Proxy for duration / market type
                5     Volume V                7.5×     Activity / information-flow proxy
                6     Open interest           3.8×     Participation proxy
                7     Price p                 3.5×     Boundary shape in p(1 − p)
                8     Spread s                2.2×     Adverse-selection / liquidity proxy

                                                                                           √
    The first three rows are time to resolution and two monotone re-expressions of it, 1/ τ and the
elapsed share of the contract’s life; they should not be read as three separate drivers. For price, the
other primitive input of the deadline-resolution component, realized volatility peaks near 50 cents
and falls toward the binary boundaries, matching the inverted-U of p(1 − p); it ranks lower in the
table because its boundary bins do not collapse to zero, as the mid-quote is still revised through the
thin side of the book even when little trading occurs. Category is diagnostic rather than structural:
it summarizes differences in market type, contract duration, and trading environment.




                                                  35

                                                                        Mid-quote price pt (bins = 18, N = 6,750,341, Max/Min VW-RMS = 3.5×)                                                                                                                                                                             Time to resolution (hours) (bins = 13, N = 6,750,341, Max/Min VW-RMS = 22.6×)
                          0.6                                                                                                                                                                                                                                                          0.7                                                                                                                                                                              VW-RMS + 95% CI (ticker bootstrap)
                                                                                                                                                                                                       VW-RMS + 95% CI (ticker bootstrap)
                                                                                                                                                                                                                                                                                       0.6
                          0.5
                                                                                                                                                                                                                                                                                       0.5




                                                                                                                                                                                                                                                             | t + 1| (mid-quote, $)
                          0.4
| t + 1| (mid-quote, $)




                                                                                                                                                                                                                                                                                       0.4
                          0.3
                                                                                                                                                                                                                                                                                       0.3
                          0.2                                                                                                                                                                                                                                                          0.2

                          0.1                                                                                                                                                                                                                                                          0.1

                          0.0                                                                                                                                                                                                                                                          0.0
                                     )       )       )        )        )        )        )        )        )        )        )        )        )        )        )       )       )        )                                                                                                        2)            4)                8)                16)            , 24
                                                                                                                                                                                                                                                                                                                                                                        )
                                                                                                                                                                                                                                                                                                                                                                                      , 48
                                                                                                                                                                                                                                                                                                                                                                                          )
                                                                                                                                                                                                                                                                                                                                                                                                         , 96
                                                                                                                                                                                                                                                                                                                                                                                                             )                8)                  6)                   0)             00)                0   )           , )
                                 0.01 1, 0.03 3, 0.05 .05, 0.1 .1, 0.15 .15, 0.2 0.2, 0.3 0.3, 0.4 0.4, 0.5 0.5, 0.6 0.6, 0.7 0.7, 0.8 .8, 0.85 .85, 0.9 .9, 0.95 5, 0.97 7, 0.99 0.99, 1                                                                                                    [1,           [2,               [4,              [8,               [16                [24                [48                 , 16              8, 3
                                                                                                                                                                                                                                                                                                                                                                                                                                                3
                                                                                                                                                                                                                                                                                                                                                                                                                                                                6, 7
                                                                                                                                                                                                                                                                                                                                                                                                                                                                    2
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 0, 2
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     0                000           000
                           [0,                                                    [        [        [        [        [        [                                                   [                                                                                                                                                                                                                                [96               [16                  [33              [72                00,
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   1
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 [10
                                    [0.0    [0.0      [0       [0       [0                                                             [0       [0       [0     [0.9    [0.9                                                                                                                                                                                                                                                                                                              [20


                                                                                                                (a) Price p.                                                                                                                                                                                                 (b) Time to resolution in hours.
                                                                                  1/              (bins = 14, N = 6,750,341, Max/Min VW-RMS = 22.6×)
                          0.7                                                                                                                                                                          VW-RMS + 95% CI (ticker bootstrap)                                                                             Time % elapsed toward resolution (bins = 10, N = 6,750,341, Max/Min VW-RMS = 9.0×)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                        VW-RMS + 95% CI (ticker bootstrap)
                          0.6
                                                                                                                                                                                                                                                                                       0.4
                          0.5
| t + 1| (mid-quote, $)




                                                                                                                                                                                                                                                             | t + 1| (mid-quote, $)
                          0.4                                                                                                                                                                                                                                                          0.3
                          0.3
                                                                                                                                                                                                                                                                                       0.2
                          0.2

                          0.1                                                                                                                                                                                                                                                          0.1

                          0.0
                                       )
                                                                                                                                                                                                                                                                                       0.0
                                  0.01               4)           373
                                                                      )
                                                                                 546
                                                                                     )
                                                                                                772
                                                                                                    )           02)             4)             4)         0.25
                                                                                                                                                               )
                                                                                                                                                                          .354
                                                                                                                                                                               )          0.5)            07)         1)                       1.41
                                                                                                                                                                                                                                                    )
                            [0,                 .022        , 0.0          , 0.0           , 0.0           , 0.1           0.14           0.20        04,            5, 0             54,           , 0.7         07,                    [1,
                                           1, 0         224             373            546             772             02,            44,        [0.2           [0.2             [0.3          [0.5           [0.7                                                                                 0.1)          , 0.2
                                                                                                                                                                                                                                                                                                                         )
                                                                                                                                                                                                                                                                                                                                            , 0.3
                                                                                                                                                                                                                                                                                                                                                 )
                                                                                                                                                                                                                                                                                                                                                                    , 0.4
                                                                                                                                                                                                                                                                                                                                                                         )
                                                                                                                                                                                                                                                                                                                                                                                             , 0.5
                                                                                                                                                                                                                                                                                                                                                                                                  )
                                                                                                                                                                                                                                                                                                                                                                                                                   , 0.6
                                                                                                                                                                                                                                                                                                                                                                                                                          )
                                                                                                                                                                                                                                                                                                                                                                                                                                          , 0.7
                                                                                                                                                                                                                                                                                                                                                                                                                                                    )
                                                                                                                                                                                                                                                                                                                                                                                                                                                                      , 0.8
                                                                                                                                                                                                                                                                                                                                                                                                                                                                             )
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             , 0.9
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  )                   , 1)
                                      [0.0         [0.0            [0.0           [0.0            [0.0            [0.1           [0.1                                                                                                                                                        [0,             [0.1                       [0.2                    [0.3                     [0.4                  [0.5                   [0.6                        [0.7                   [0.8                     [0.9

                                                                                                                           √
                                                                                                                     (c) 1/ τ .                                                                                                                                                                                              (d) Time percent to resolution.

                           Figure 8: Deadline and time-to-resolution diagnostics. Price and time to resolution are the primitive
                           inputs of the deadline-resolution component. The inverse-square-root and time-percent panels are in-
                           cluded as alternative time-to-resolution scalings.

                                                                                Category (bins = 17, N = 6,750,341, Max/Min VW-RMS = 8.0×)
                                                                                                                                                                                                                                                                                                                               Volume V (contracts) (bins = 12, N = 6,750,341, Max/Min VW-RMS = 7.5×)
                                                                                                                                                                                                       VW-RMS + 95% CI (ticker bootstrap)
                          0.4                                                                                                                                                                                                                                                                                                                                                                                                                                           VW-RMS + 95% CI (ticker bootstrap)
                                                                                                                                                                                                                                                                                       0.5

                          0.3                                                                                                                                                                                                                                                          0.4
| t + 1| (mid-quote, $)




                                                                                                                                                                                                                                                             | t + 1| (mid-quote, $)




                                                                                                                                                                                                                                                                                       0.3
                          0.2

                                                                                                                                                                                                                                                                                       0.2
                          0.1
                                                                                                                                                                                                                                                                                       0.1

                          0.0
                                                                                                                                                                                                                                                                                       0.0
                                    rts            tics    ns    ics     ent                       pto         tion
                                                                                                                    s
                                                                                                                      olog
                                                                                                                           y     s          ls er     ities own                                                  lth       ld           ial      n
                                Spo            Poli Electio conom rtainm                        Cry                          anie ancia Weath
                                                                                                                                                   mod Unkn                                               Hea          Wor          Soc portatio
                                                                                                          Men Techn Comp           Fin and                                                                                                  s                                                      10)        , 30
                                                                                                                                                                                                                                                                                                                  )
                                                                                                                                                                                                                                                                                                                                , 10
                                                                                                                                                                                                                                                                                                                                    0)                   0 0)                00)               000
                                                                                                                                                                                                                                                                                                                                                                                                  )
                                                                                                                                                                                                                                                                                                                                                                                                                 000
                                                                                                                                                                                                                                                                                                                                                                                                                    0 )                 00)                  00)                000
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    0)               , 1M
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         )            , )
                                                             E
                                                                Ent
                                                                    e                                             d                            Com                                                                                    Tran                                                   [0,           [10               [30                     0, 3             0, 1
                                                                                                                                                                                                                                                                                                                                                                          0
                                                                                                                                                                                                                                                                                                                                                                                          00,
                                                                                                                                                                                                                                                                                                                                                                                              3                 1                    300                 100
                                                                                                                                                                                                                                                                                                                                                                                                                                                            0
                                                                                                                                                                                                                                                                                                                                                                                                                                                                            , 30
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               0                   [1M
                                                                                                             e an                       ate                                                                                                                                                                                                   [10                 [30               [10                     00,               000
                                                                                                                                                                                                                                                                                                                                                                                                                                 ,                ,                                         000
                                                                                                        ienc                       Clim                                                                                                                                                                                                                                                                [30              [10                    000                  000
                                                                                                                                                                                                                                                                                                                                                                                                                                                                       0                 [30
                                                                                                      Sc                                                                                                                                                                                                                                                                                                                                    [30                  [10


                                                                                                            (a) Category.                                                                                                                                                                                                                                             (b) Volume V .
                                                                              Open interest (bins = 12, N = 6,750,341, Max/Min VW-RMS = 3.8×)
                                                                                                                                                                                                       VW-RMS + 95% CI (ticker bootstrap)
                                                                                                                                                                                                                                                                                                                                   Bid-ask spread s ($) (bins = 11, N = 6,750,341, Max/Min VW-RMS = 2.2×)
                          0.4                                                                                                                                                                                                                                                                                                                                                                                                                                           VW-RMS + 95% CI (ticker bootstrap)
                                                                                                                                                                                                                                                                                       0.6
| t + 1| (mid-quote, $)




                          0.3                                                                                                                                                                                                                                                          0.5
                                                                                                                                                                                                                                                             | t + 1| (mid-quote, $)




                                                                                                                                                                                                                                                                                       0.4
                          0.2
                                                                                                                                                                                                                                                                                       0.3
                          0.1
                                                                                                                                                                                                                                                                                       0.2

                          0.0                                                                                                                                                                                                                                                          0.1
                                     10   0)           300)              000)              000)                 000)            00   0)             000
                                                                                                                                                          )                   0)                  M)          M)            10M
                                                                                                                                                                                                                                )                 )
                                 [0,               00,              0, 1              0, 3                 , 10            , 30                  100                    000              000
                                                                                                                                                                                             ,1             ,3                              M,                                         0.0
                                                 [1           [30                  0                  00                000                  ,                      , 30              0                 [1M            [3M,             [10
                                                                                [10               [30                [10                  000                 000
                                                                                                                                                                 0                 [30
                                                                                                                                     [30             [10                                                                                                                                       [0, 0.01)         [0.01, 0.02) [0.02, 0.03) [0.03, 0.04) [0.04, 0.05) [0.05, 0.07) [0.07, 0.1)                                                           [0.1, 0.15) [0.15, 0.25) [0.25, 0.5) [0.5, 1.0001)


                                                                                                  (c) Open interest.                                                                                                                                                                                                                                                    (d) Spread s.

                           Figure 9: Market-type, activity, participation, and spread diagnostics. Category and open interest are
                           descriptive controls rather than primitive inputs to DR-AS. Volume and spread are the two observable
                           inputs to the order-flow term, where they enter jointly through ν(V )s2 /4.


                                                                                                                                                                                                                                                        36

E.    Independence of Interval Violations
This appendix gives the statistic used in Section 4.3 and compares it with the pooled likelihood-
ratio test of Christoffersen [1998]. Let Iit ∈ {0, 1} be the violation indicator for contract i at hour
t, equal to one when the realized price falls outside the interval.
                                                                                                           P
A conditional statistic. For contract i, let Ni be the number of observed hours, Ki = t Iit the
number of violations, Ei the set of valid one-hour transitions (pairs of consecutive observed hours),
Li = |Ei |, and                                   X
                                         n11,i =       Iiu Iiv
                                                       (u,v)∈Ei

the number of consecutive violation pairs. We condition on (Ni , Ki , Ei ) and take as the null hy-
pothesis that the Ki violations are placed uniformly at random over the Ni observed hours. This
conditional null does not involve the contract’s violation rate, so heterogeneity in violation rates
across contracts cannot induce spurious dependence. Writing (x)r = x(x − 1) · · · (x − r + 1) and
pr,i = (Ki )r /(Ni )r , the probability that both ends of a valid transition are violations is p2,i , and

                                                                               Ki (Ki − 1)
                           µi = E0 [n11,i | Ni , Ki , Ei ] = Li p2,i = Li                  .                   (30)
                                                                               Ni (Ni − 1)
The statistic aggregates the excess over contracts,

                                                         i (n11,i − µi )
                                                      P
                                            Crate =        P               ,                                   (31)
                                                               i Li

the number of excess consecutive violation pairs per valid transition. It is the exact-conditional,
heterogeneity-robust analogue of the alternative in Christoffersen’s independence test; in the lan-
guage of spatial statistics it is a panel join-count statistic under a within-contract permutation
null.
    The conditional variance is also available in closed form. Two valid transitions that share an
hour are dependent. Let Mi be the number of unordered pairs of distinct valid transitions that
share one hour and Di = L2i − Mi the number of disjoint pairs. Then

         vi = Var0 (n11,i | Ni , Ki , Ei ) = Li (p2,i − p22,i ) + 2Mi (p3,i − p22,i ) + 2Di (p4,i − p22,i ),   (32)
                                                                      pP
and if contracts were independent, ZC = i (n11,i − µi )/
                                                P
                                                               i vi would be asymptotically standard
normal by a cross-sectional central limit theorem. A permutation test that re-draws the viola-
tion locations within each contract imposes the same conditional null and gives a finite-sample
benchmark for the tail probability; we report its z-statistic alongside the analytical one.
Inference unit. Contracts on the same underlying event may share shocks, so the independence
                   P
across i assumed by i vi understates the sampling variation. The confidence intervals in Section 4.3
therefore come from an event-cluster bootstrap that resamples events, with all their contracts, with
replacement. All statistics in that section are computed hour by hour without volume weights; a
volume-weighted version replaces n11,i − µi and Li by wi (n11,i − µi ) and wi Li for fixed contract
weights wi and leads to the same conclusions.
Pooled benchmark. Table 11 reports, for the specifications in Figure 3, the hour-level coverage,
Crate with its event-cluster interval and permutation z-statistic, and the pooled Christoffersen quan-
tities: the transition probabilities π
                                     b01 and π
                                             b11 estimated on the pooled transitions of all contracts,
and the likelihood-ratio statistic LRIND for their equality, referred to a χ2 (1) distribution as in
Christoffersen [1998]. The pooled statistic rejects independence for every specification but one,

                                                          37

  Table 11: Independence of interval violations on the calibrated 95% intervals: heterogeneity-adjusted
  statistic and pooled Christoffersen benchmark. Coverage is the unweighted share of hours covered. Crate
  is reported ×1000 with its 95% event-cluster bootstrap interval and the within-contract permutation
  z-statistic. π
               b01 and πb11 are the pooled probabilities of a violation after a non-violation and after a
  violation; LRIND is the pooled likelihood-ratio statistic for their equality (χ2 (1), 5% critical value 3.84).

        Specification                   Coverage Crate × 1000 [95% CI] perm. z       π
                                                                                     b01    π
                                                                                            b11    LRIND
                 √
        DR-AS ( V )   √                   0.919    +4.24 [+3.95, +4.50]     +96.9 0.050 0.221      66,653
        ARCH × DR-AS ( √V)                0.917    −3.99 [−4.31, −3.67]     −92.5 0.064 0.065         3.5
        GARCH × DR-AS ( V )               0.955    −0.76 [−0.85, −0.67]     −32.5 0.035 0.042         127
        Deadline resolution               0.933    +7.41 [+6.83, +7.94]    +184.2 0.032 0.353 168,297
        ARCH × deadline resolution        0.949    +2.80 [+2.49, +3.14]     +93.3 0.027 0.223 61,052
        GARCH × deadline resolution       0.957    +1.48 [+1.37, +1.61]     +64.9 0.030 0.115 15,496
        Archak–Ipeirotis                  0.943    +5.64 [+5.16, +6.13]    +161.4 0.026 0.329 134,943
        ARCH × Archak–Ipeirotis           0.938    +4.64 [+4.19, +5.11]    +127.3 0.031 0.285 104,175
        GARCH × Archak–Ipeirotis          0.959    +2.51 [+2.30, +2.74]    +102.7 0.024 0.184 41,744
        ARCH(1) plain                     0.986    −0.11 [−0.19, −0.02]      −6.0 0.011 0.122      14,556
        GARCH(1,1) plain                  0.991    +0.19 [+0.16, +0.24]     +21.8 0.007 0.074       5,270



with values in the thousands against a 5% critical value of 3.84, because with millions of transitions
even the spurious dependence created by heterogeneous violation rates, described in Section 4.3, is
overwhelmingly significant. Read as a ranking rather than as a test, the pooled gap π  b11 − πb01 tells
the same story as Crate . The two DR-AS combinations are the only specifications with a pooled
gap below 0.01, and within each ladder the gap falls from the structural forecast to the ARCH
and GARCH multipliers. The pooled statistic misses two things that Crate detects. It reads the
anti-clustering of ARCH × DR-AS as independence, the one case it does not reject, and it reads
the plain dynamic benchmarks as clustered, although their pooled gaps of 0.07 and 0.11 are entirely
heterogeneity.




                                                       38
