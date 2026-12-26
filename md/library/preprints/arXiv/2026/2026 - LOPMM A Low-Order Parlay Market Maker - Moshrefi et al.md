<!-- source: library/preprints/arXiv/2026/2026 - LOPMM A Low-Order Parlay Market Maker - Moshrefi et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.18299 -->
<!-- authors: Niusha Moshrefi, Ranvir Rana, Pramod Viswanath -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# LOPMM: A Low-Order Parlay Market Maker

                                            LOPMM: A Low-Order Parlay Market Maker

                                                  Niusha Moshrefi1 , Ranvir Rana2 , and Pramod Viswanath1
                                                            1
                                                                Princeton University, Princeton, NJ, USA
                                                                  {niusha,pramodv}@princeton.edu
                                                                   2
                                                                     Kaleidoscope Blockchain, USA
                                                                      ranvirranaiitb@gmail.com
arXiv:2607.18299v3 [cs.GT] 5 Oct 2026




                                              Abstract. Parlays - joint contracts on the simultaneous resolution of
                                              several events - are among the most heavily traded products in betting
                                              markets, but prediction markets have struggled to offer them natively.
                                              The family of parlays over M binary events is exponentially large, and the
                                              mechanisms that could price it either cannot be computed at that scale
                                              or need to pay for the same information multiple times. We start from
                                              an empirical observation that reframes the obstacle. On Kalshi order
                                              flow, most of the trades are placed on low-order parlays. For example,
                                              on Kalshi 7 days of traded parlay data, 87.03% of the trades have at
                                              most 13 legs and 95.13% have at most 20, with trade counts bounded by
                                              geometrical decay in increasing leg numbers. Given this concentration,
                                              and the structural correlation between parlays that share legs, current
                                              designs waste most of either their computation or their subsidy.
                                              We propose Low-Order Parlay Market Maker (LOPMM), which keeps a
                                              separate book for each combination of legs to stay tractable, then shares
                                              information from lower-order parlays into the higher-order ones contain-
                                              ing them to reduce the market maker’s loss. We formalize the observed
                                              concentration as a low-order flow condition. Empirically, LOPMM sub-
                                              stantially reduces the cost of supporting parlay trading. On synthetic
                                              low-order flow, its losses remain close to that of running the base mar-
                                              kets alone. On a replay of 83 Kalshi NBA games, independent parlay
                                              books lose $174,050 in aggregate while LOPMM earns $31 under the
                                              same liquidity parameter. Its computational cost depends on the order
                                              (m) of the requested parlay rather than the number (M) of base events,
                                              requiring Θ(4m ) work per quote and Θ(5m ) per full trade. We comple-
                                              ment these empirical results with theoretical guarantees under informed
                                              honest-reporting flow. LOPMMs worst-case loss is bounded by O(M 2 )
                                              under low-order flow, while its expected loss is bounded by O(M ) under
                                              local dependence. These results characterize when information sharing
                                              can make low-order parlay markets substantially cheaper to operate than
                                              independent LMSR books.


                                        1    Introduction
                                        Parlays - joint contracts whose payoff is contingent on the simultaneous resolu-
                                        tion of several underlying events - are among the most heavily traded products
                                        in modern betting markets. In traditional sportsbooks they account for a large

2      N. Moshrefi et al.

share of activity: roughly 27% of all money wagered across Illinois, New Jer-
sey, and Colorado through October 2024 [3]. The same appetite has migrated
to prediction markets. After Kalshi introduced bundled multi-event positions in
late September 2025, parlay volume rose from under 3% to roughly 22% of total
exchange volume in about six months [20].
    Prediction markets, however, do not price parlays natively. Because federal
regulation bars these exchanges from taking a side of any trade, both Kalshi
and Polymarket clear parlays through a request-for-quote model in which third-
party market makers supply the opposing position [20,9]; neither operates an
information market over the combinatorial family of parlays. The difficulty is
structural: any specific combination of legs attracts few traders, so each parlay
is an inherently thin market [2].

An empirical observation. Thin as each parlay is, the family of parlays is not
traded uniformly. Using three datasets collected from Kalshi, we find that parlays
with more legs receive proportionally fewer trades (§3), and the literature reports
the same effect in traditional sportsbooks. The largest dataset is a 7-day snapshot
of trades across all Kalshi markets: 11.4 million parlay trades on 5.76 million
parlay markets. Trade counts decay geometrically in the number of legs, with
ratio 0.86, and 99% of trades have at most 43 legs. In short, the information
that a parlay market must absorb decays rapidly in the number of legs, while
the number of possible parlays grows exponentially in the number M of base
events.

Where the existing designs waste their effort. Thin markets are exactly the
regime for which the logarithmic market scoring rule (LMSR) was designed,
so that makes it the natural mechanism for pricing parlays [12,13]. However,
two inefficiencies keep it off the real-world implementation on exchanges. The
combinatorial construction runs a single LMSR over the 2M joint outcomes of
the M base events, pricing every parlay coherently for a subsidy of b ln(2M ) =
bM ln 2, linear in M and the same as the cost of the M base markets alone. Its
waste is computational: pricing is #P-hard even when traders are restricted
to conjunctions of two events, as is computing the cost of a transaction [4]. To
quote the two-leg parlay that 95.7% of the flow asks for, the operator must
sum over all 2M joint states, exponential work spent almost entirely on parlays
nobody trades. The tractable escape is to give each parlay its own book, and
then the waste moves to the subsidy. Parlays on the same set of base markets
are mechanically correlated. Separate books buy the same information once per
book that contains it, so the worst-case subsidy scales with the number of books
rather than with the amount of information. Using 2M − 1 LMSR markets for
the combinatorial space exposes the market maker to an exponentially growing
worst-case loss in the number of base markets.

Our approach: concentrate. The observation and the two costs above point to
the design that concentrates liquidity and computation where the information
and trading activity is: on low-order parlays. We propose the Low-Order Parlay

                                                              LOPMM: A Low-Order Parlay Market Maker                           3


                              ind (mean)
                    800       base (floor, mean)                             order 3                        ABC
                              cM 2 + d bound (c = 0.431, d = 114)
                              LOPAMM (mean, min max)
operator net loss
                    600
                                                                             order 2         AB             AC        BC
                    400

                    200
                                                                             order 1   A                     B             C


                      0                                                                    incoming trade

                          2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20
                                    number of base events M                            traded market        updated   unchanged


(a) Market maker loss vs. M on the same syn-
thetic low-order flow (40 seeds). LOPMM tracks (b) Hierarchical parameterization
the cost of the base markets alone and stays un- (M = 3). A trade on A propagates
der its O(M 2 ) envelope; the independent base- to every parlay containing it.
line separates within a handful of legs.


Market Maker (LOPMM). Rather than pricing each leg-set in isolation, LOPMM
stores one parameter block per parlay and lets every book read the blocks of the
lower-order parlays its legs contain, a hierarchical parameterization illustrated in
Figure 1b for three base events. The book on (A,B), for example, trades against
the sum of the blocks for (A), for (B), and a residual block specific to the pair. A
trade on (A) therefore changes the state subsequently read by every supported
parlay containing (A), allowing lower-order information to propagate through
the hierarchy rather than leaving each book fully isolated.
    We first evaluate this design empirically. On synthetic low-order flow, LOPMM’s
loss remains close to the cost of running the base markets alone. Replaying the
recorded Kalshi trade sequences of 83 games through both designs, indepen-
dent books lose $174,050 in aggregate while LOPMM earns $31 under the same
liquidity parameter, with LOPMM losing less in 64 of the 83 games. The com-
putational cost of quoting and executing an order-m parlay depends on m, not
the total number (M ) of base events. We then characterize theoretically when
these gains can be guaranteed. Under informed honest-reporting flow and low-
order flow, LOPMM yields an O(M 2 ) worst-case loss bound, while under local
dependence the expected loss is O(M ).

Our contributions. We make four contributions: (i) an empirical character-
ization of parlay order flow: using Kalshi trade data, we show that parlay
trading is concentrated in low-order markets, with trade counts decaying in leg
count, and that this pattern holds game by game and across other market cate-
gories; we formalize this observation as a low-order flow condition on informed
trading (Assumption 1); (ii) a market maker tailored to low-order flow: we
propose LOPMM, which propagates lower-order information through a hierarchi-
cal parameterization to the higher-order books containing it, without requiring
complex optimization; (iii) empirical evidence of low market-maker loss:

4       N. Moshrefi et al.

on both synthetic flow and replayed Kalshi trades, LOPMM keeps the cost of
supporting parlay markets close to that of operating the base markets alone and
substantially below independent books; and (iv) loss guarantees and efficient
computation under structured flow: under the informed-truthful flow set-
ting analyzed in the paper, we establish an O(M 2 ) worst-case loss bound under
low-order flow and an O(M ) expected-loss bound under local dependence, while
quoting an order-m parlay costs Θ(4m ) and executing a full trade costs Θ(5m ),
independent of M (Table 2).

Related work. A single LMSR over the 2M joint outcomes prices every parlay
coherently for a subsidy of bM ln 2 [12,13], but pricing is #P-hard even for two-
event conjunctions [4]. Prior work restores tractability by assuming structure
in the distribution. Restricted betting languages [6,5,11], Bayesian-network rep-
resentations of prices [18,21,15], or approximate pricing via sampling [23] and
convex relaxation [1,10,14]. Dudı́k et al. [10] place these between two poles; the
intractable combinatorial market and the industry practice of independent se-
curities that share no information. For parlays specifically, ParlayMarket [19]
fits one pairwise Ising model over all M events and prices every parlay by belief
propagation, bounding the expected loss to O(M 2 ).
     Rather than assume structure in the distribution, we exploit the structure we
measure in the flow. We observe that trades concentrate at low order, so sharing
information upward from low-order books recovers a polynomial subsidy.


2     Model and Preliminaries

2.1   LMSR, cost, and the loss–divergence identity

Fix a market with finite outcome set Ω, |Ω| = n, run by a logarithmic market
scoring rule (LMSR) with liquidity b > 0 [12,13]. The state is a share vector
q ∈ RΩ , with cost function and prices
                           X                                  eqω /b
            C(q) = b log         eqω /b ,       πω (q) = P        qω′ /b
                                                                         = ∂qω C(q).    (1)
                           ω∈Ω                                ω′ e


A move q → q ′ costs C(q ′ ) − C(q) and issues shares q ′ − q; hence revenue is path
independent. Any trade sequence from q0 to q nets the operator C(q) − C(q0 ).
   The book opens at an arbitrary state q0 quoting prices π 0 := π(q0 ). If out-
come ω realizes, the operator’s loss is payout minus revenue, L(q0 → q; ω) =
 qω − q0,ω − C(q) − C(q0 ) = b log πωπ(q)
                              
                                           0  , where the last step uses (1). The
                                           ω
operator’s loss averaged over outcomes under the closing prices is a Kullback–
Leibler divergence, an instance of the Bregman-divergence form of cost-function
market makers [7,1]:
       X                                    X                πω (q)
                                                                    = b KL π(q) π 0 .
                                                                                   
            πω (q) L(q0 → q; ω) = b             πω (q) log      0
                                                                                        (2)
        ω                                   ω
                                                              πω

                              LOPMM: A Low-Order Parlay Market Maker            5

2.2   Parlays as a combinatorial hierarchy
Let [M ] = {1, . . . , M } index M binary base events. Consider a nonempty leg-set
S ⊆ [M ] of order |S| with outcome set ΩS = {0, 1}S (|ΩS | = 2|S| ), a parlay
LMSR is an LMSR book with 2|S| outcomes, quoting a bet that the legs in S
land on a pattern ω S ∈ ΩS .
   The parlay structure is a union of parlay LMSRs,    one per leg-set. Covering
every k-leg combination of base markets takes M     k   such markets, so on top of
                                                             PM
the M base (k = 1) markets the full hierarchy comprises k=1 M
                                                                           M
                                                                     k = 2    −1
LMSR markets, indexed by the non-empty leg-sets S ⊆ [M ]. Run independently,
these 2M − 1 markets can quote mutually contradictory prices.

2.3   Latent distribution
We posit a latent ground-truth distribution P ⋆ ∈ ∆({0, 1}M ) over the atoms,
capturing both the marginal probabilities of the base events and their depen-
dence. For a non-empty leg-set S ⊆ [M ], its marginal is the distribution τS⋆ ∈
∆(ΩS ) induced on the outcomes of S by marginalizing P ⋆ :
                                X
                   τS⋆ (ω S ) =      P ⋆ (z),    ω S ∈ ΩS .                  (3)
                               z: z|S =ω S


3     Low-order Flow
We confirm that higher-leg parlays receive proportionally fewer trades using
three datasets collected from Kalshi. First, the NBA same-game parlay trades of
the 2026 season from April to June, second, a 12-hour snapshot of every parlay
trade across all Kalshi categories, third, a 7-day snapshot of the same.
    The literature reports the same effect. On Kalshi cross-game NBA parlays,
trade counts fall monotonically from 2 to 11 legs [16]. In New Jersey sportsbooks
in 2020, 2-leg parlays are the most common and counts fall with each added
leg [17]. In US sportsbook accounts tracked by Juice Reel, only 10% of parlays
reach 10 legs or more [8,22]. Every source shows the same pattern. Trade counts
peak at two or at most a few legs and decay roughly geometrically beyond that
point.
    Next, we define the low-order flow formally and show it holds on the data.
Assumption 1 (Low-order flow). Let Nm be the number of trades on leg-
sets of order m, counting repeated trades on the same leg-set. There are constants
ρ < 1, k, and ν such that
                                                                          
             m−2                                                           M
   Nm ≤ ρ        N2 (3 ≤ m ≤ k),         Nm = 0 (m > k),         N2 ≤ ν        .
                                                                           2
                                                                               (4)
    For each dataset we report the three constants of Assumption 1. The effective
order k is the smallest order such that parlays of at most k legs account for 99%
of trades. The decay ρ is the smallest value for which Nm ≤ ρ m−2 N2 holds at
every order 3 ≤ m ≤ k.

6      N. Moshrefi et al.


                                                                           99% of trades ( 43 legs)
                                        106




             Trades at that leg count
                                        105

                                               geometric fit, = 0.86
                                        104


                                              2 5      10    15        20 25 30 35            40      45   50
                                                                        Legs per parlay

Fig. 2: Parlay trades by leg count across all Kalshi, September 16–23, 2026 (log
scale, so geometric decay appears as a straight line). The 0.7% of trades with
more than 50 legs are listed in Table 6.



NBA same-game parlays. Our corpus is the NBA same-game parlay market
trades on Kalshi from April to June 2026, a span of roughly nine weeks. Across
this period 92 games carried traded parlays, with 29,781 trades in 7,372 distinct
parlay markets, over 2,907 base markets. (per-order counts in Table 4). Two-leg
parlays account for 95.7% of trades. Its constants are k = 7, ρ = 0.32, and
ν = 6.7 × 10−3 .



All Kalshi parlays. The two all-category snapshots cover politics, sports, weather,
and every other Kalshi category, and parlays may combine legs from different
events. The 12-hour snapshot has 438,015 parlay trades over 152,432 parlay
markets on M = 5,251 base markets. Its constants are k = 19, ρ = 0.80, and
ν = 9.2 × 10−3 (Table 5). The 7-day snapshot has 11.4 million parlay trades over
5.76 million parlay markets on M = 191,806 traded base markets. Its decay is
slower: k = 43, ρ = 0.86, and ν = 9.9 × 10−5 (Figure 2, Table 6). Parlays of up
to 388 legs occur, but only 0.1% of trades have more than 90 legs.



Time window. Base markets have finite lives. Once a market resolves, it can no
longer be traded or used as a parlay leg. Over a long window, most pairs of base
markets are never open at the same time, so extending the window inflates M
with markets that cannot be combined into a parlay. For this reason, we measure
all-category flow over at most seven days. In fact, LOPMM can be defined on
top of a much smaller M in practice. Different sports leagues or independent
market categories can have separate LOPMM structures on top.
    Appendix D provides more details on the supporting data.

                                   LOPMM: A Low-Order Parlay Market Maker                         7

4     A Low-Order Parlay Market Maker (LOPMM)
In this section, we introduce LOPMM, a tractable market design for parlays
that works best under a low-order trade flow. LOPMM is a union of many
LMSR books that share information.

4.1   LOPMM’s hierarchical parameterization
Stored parameters. LOPMM stores one parameter per leg combination and its
pattern assignment. For each non-empty S ⊆ [M ] and pattern ω S ∈ ΩS we store
               (S)              ({k})     ({k})
a parameter rωS ∈ R, writing qω       := rω     for singletons. A trade routed to
 (S)
rωS injects information at order |S| alone. The number of these parameters is
                                         M    
                               (S)
                                         X  M k
                             {rω   } =          2 = 3M − 1,                                      (5)
                                 S
                                             k
                                         k=1

exactly the count of possible parlay contracts. The parameters are what the
operator subsidizes.

Contracts and per-market quotes. For each non-empty S ⊆ [M ], market S ranges
over its 2|S| outcomes ω S ∈ ΩS . Its share count for an outcome is the aggregate
of its own parameter and every consistent lower-order parameter,
                                         X (T )
                             Q(S)
                               ωS =           rωS |T ,                        (6)
                                                ∅̸=T ⊆S

where ω S |T restricts ω S to T . Market S’s quote is then read off by the LMSR
rule on these aggregates,
                                                                              (S)

              (S)    (S)
                                       X        (S)
                                               Qω′ /b        (S)           eQωS /b
          C         (Q     ) = b log       e     S      ,   πω S
                                                                   =                (S)
                                                                                             .   (7)
                                                                       P       Q      ′ /b
                                   ω ′S ∈ΩS                                   e ωS
                                                                       ω ′S

Prices sum to one within each market, and a base market (|S| = 1) collapses to
the ordinary binary LMSR. The price a contract carries is this per-market quote
  (S)
πωS . A contract pays out a dollar for outcome resolving to its pattern.
    Figure 3 shows the aggregation (6). The share count the triple market trades
                                                     ({1,2,3})
against on outcome 010 stacks its own parameter r010           on the lower-order
                                                                   ({1})     ({1,2})
parameters consistent with 010, so a low-order parameter such as q0      or r01
is reused by every higher-order market whose legs contain it.

4.2   LOPMM’s trade mechanics
A trade begins when an arriving trader hands the operator a target marginal
belief τSnew ∈ ∆(ΩS ) on a single leg-set S. The operator realizes this belief on
the trader’s behalf as a family of LMSR trades, one per affected market.

8               N. Moshrefi et al.

       ({1})         ({1})
     Q0         =   q0




     ({1,2})         ({1})            ({2})                              ({1,2})
    Q01         =   q0          +    q1                  +              r01




    ({1,2,3})        ({1})            ({2})          ({3})               ({1,2})           ({1,3})           ({2,3})        ({1,2,3})
Q010            =   q0          +    q1         +   q0           +      r01        +      r00        +   r10           +   r010



                             Order 1 (singletons)            Order 2 (pairs)              Order 3 (triple)


Fig. 3: The dashed guides mark parameters reused across markets: a low-order
parameter appears in the share count of every higher-order market whose legs
contain it.


Definition 1 (Full-trade and sub-trades). A full-trade is the operator’s re-
sponse to a trader’s target belief. It consists of a collection of sub-trades, at
most one for each market S ′ ⊆ S whose stored parameter the operator moves,
where the sub-trade on market S ′ updates the single order-|S ′ | parameter block
   ′
r(S ) and is priced by that market’s cost (7).

Routing sub-trades. The operator issues a sub-trade on every leg-set S ′ ⊆ S,
matching each such book’s marginal to the trader’s belief, and leaves all other
parameters untouched. The sub-trades are executed bottom-up, in ascending
order of |S ′ |, from the base markets up to S itself. Processing books in this
order, every parameter on a strictly smaller leg-set is already fixed when book
                                                         ′
S ′ is reached, so the operator sets the single block r(S ) to drive book S ′ ’s quote
                                                ′
to the target marginal. Writing the order-|S | target in share units,
                                              gS ′ (ω S ′ ) := b log τSnew
                                                                        ′  (ω S ′ ),                                              (8)
with τSnew
        ′  the marginal of τSnew on S ′ , the operator sets
                       (S ′ )
                                                 X (T )
                      rω S′
                              ←− gS ′ (ω S ′ ) −     rω ′ |T ,                                                                    (9)
                                                                                            S
                                                                              ∅̸=T ⊊S ′
           ′
so r(S ) absorbs exactly the order-|S ′ | structure of the target marginal that the
lower-order books already in place do not supply. The recursion is well posed
because its right-hand side depends only on strictly smaller leg-sets, already
fixed by the ascending order.

Buy-only realization. The target (8) and route (9) determine r(S) up to an
additive constant that shifts shares uniformly on every book S ′ ⊇ S without
changing prices. Processing books in ascending order of |S|, the operator raises
this constant until every outcome’s share differential is nonnegative, making
each sub-trade a buy. These gauge shifts preserve the operator’s net loss after
resolution, which depends only on price ratios by (2.1).
    To better understand the mechanism, we execute a pair trade step by step
in markets with M = 3, illustrated in Appendix B.

                                                                    LOPMM: A Low-Order Parlay Market Maker                                                    9


                              ind (mean)                                                             400                           gap>0 in 64/83 games
                              base (floor, mean)                                                                                  corpus gap = +174,081
                    800                                                                                                   9 points off-scale (up to 82,507)
                              cM 2 + d bound (c = 0.431, d = 114)




                                                                               loss gap ind LOPAMM
                                                                                (>0 LOPAMM better)
                              LOPAMM (mean, min max)                                                 200
operator net loss
                    600
                                                                                                       0
                    400
                                                                                                     200
                    200
                                                                                                     400
                      0
                          2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20                                 50   100    150      200     250         300
                                    number of base events M                                                       number of base markets M

(a) Market maker net loss versus number                                       (b) Per-game loss gap against base-
of base events M .                                                            market count M ; positive means LOPMM
                                                                              loses less.


5                     Results
Our evaluation pursues two main goals. First, we show in simulations on syn-
thetic low-order trade flow that LOPMM’s loss grows linearly with M ; we check
robustness to the flow parameters through one-at-a-time sweeps, and we verify
that the trader’s portfolio and odds are not hurt under the new design. Sec-
ond, we replay historical Kalshi order flow through LOPMM and show that the
results survive under realistic trade sequences.

5.1                       Loss scaling with M
Setup. We generate an opening belief P 0 and a latent truth process P (t) in canon-
ical coordinates (refer to Appendix C.1 for definition on log-linear parameters).
At each timestamp t, the latent process receives an update in a θ-coordinate.
A trader’s information is modeled by selecting the leg set S whose natural pa-
rameters have just moved, and marginalizing onto S to determine the resulting
trade on S. Then, an operator takes the full-trade and executes it on the market
following the mechanics stated in § 4.2.
    This is to make sure the latent distribution has high order changes. In the case
of lower independence, LOPMM achieves an even lower loss, matching the lower
bound of cost of running M base markets for fully independent base markets.

Market maker loss. Figure 4a reports operator loss against M . We compare
LOPMM against two references. First one, what we call the independent baseline,
which runs one LMSR per leg-set, but there is no hierarchy in the parametriza-
tion; every LMSR is stand-alone (ind ). Second one, a base-market-only execution
that accepts only base market requests and discards the parlay trades (base).
LOPMM’s mean loss grows as O(M ) across the sweep, tracking the base-market
cost, while the independent design separates from both within a handful of legs.
    The low-order flow is governed by the two parameters of Assumption 1, set
to k = 6, ρ = 0.8, with liquidity b = 10, and Bθ = 5 that is the bound on the

10                              N. Moshrefi et al.


                    250                                                                                                                     3000
                                                                                    200
operator net loss   200                                                                                                                     2500




                                                                operator net loss




                                                                                                                        operator net loss
                                                                                    150                                                     2000
                    150               ind
                                      base                                                                                                  1500
                                      LOPAMM (mean, min max)                        100
                    100                                                                                                                     1000
                     50                                                              50
                                                                                                                                             500
                      0                                                               0                                                        0
                          0.4       0.6       0.8         1.0                             1   2        3        4   5                              2   4               6       8
                                                                                                  B (magnitude)                                            k (order)


Fig. 5: Robustness of loss scaling to the three flow parameters of Assumption 1,
sweeping one at a time about the operating point (k = 6, ρ = 0.8, Bθ = 5) at
fixed M = 10 and b = 10.


Table 1: Market maker incremental parlay loss by order, for ind and LOPMM
on replayed Kalshi flow.
    |S|                                              2                                3               4             5                              6          7            8       all
    ind loss   16,670.9 33,324.9 51,664.4 43,646.1 21,870.1 6,130.5 743.4 174,050
    LOPMM loss   −24.9    −27.2       2.9     18.6      1.5   −2.0    0.1    −31



magnitude of the information received in higher orders. For each M we run 40
seeds and report the mean net loss. The whiskers span the full min–max range
over seeds, confirming a worst-case quadratic bound empirically. The mean itself
is markedly flatter, showing a linear growth.

Robustness. Figure 5 sweeps each of the three low-order flow parameters about
the operating point, holding the rest fixed, repeating each point for 40 seeds.
Across all three, LOPMM tracks the base-market floor closer while the indepen-
dent design sits far above. The magnitude parameter Bθ drives loss upward for
every design, as it adds displacement the operator must finance. It has a milder
effect on LOPMM compared to the independent design. The decay ρ moves
LOPMM only weakly, confirming that the mechanism does not rely on a sharp
decay to stay cheap. The order cap k is the sharpest separator. The baseline
explodes as k grows.

Traders’ expected gain Next, we confirm that traders received fair odds under
LOPMM against the independent-LMSR pricing. We hold the environment fixed
and compare, trade for trade, the deal a trader realizes under both designs. We
instantiate a low-order trade flow using same parameters as loss experiment and
set M = 15 base events and k = 6 averaged over 100 latent-belief seeds. Both
designs see the identical flow. For each trader under each design we record the
premium paid and the contracts acquired on every touched book, and score them
against the terminal joint to obtain an expected payout v̄. The trader’s effective
price is peff = v̄/π. Our paired unit is the per-trader ratio q = pLOPMM
                                                                    eff     /pind
                                                                              eff ,

                               LOPMM: A Low-Order Parlay Market Maker            11

stratified by order |S|; q ≈ 1 means the two designs price the same trade equiv-
alently.
    Table 3 in Appendix C.2 reports q by order. LOPMM’s saving is a redistri-
bution of the odds.

5.2   Loss on real order flow
Setup. Our final experiment replays actual NBA same-game parlay order flow
from Kalshi. We use 83 games carrying a meaningful number of traded parlays,
spanning M ∈ [42, 315] base markets per game and parlay orders up to 8 legs.
For each game we take the time-ordered tape of every parlay trade together
with the base trades on those legs that appear in some parlay, and we settle at
the realized game outcomes. A leg resolves per the official result and a parlay’s
conjunction resolves to 1 iff every leg matches its stated side.
    The recorded Kalshi trade flow gives executed prices for each trade. A base
trade at price p targets the leg quote at distribution [1 − p, p]. A parlay trade on
leg-set S at price p defines a single target distribution τS over S’s 2|S| outcomes.
The reference is the product of the current base-leg quotes, with the traded
conjunction pinned to p and the remaining outcomes rescaled proportionally.
This one τS is projected onto every sub-market S ′ ⊆ S and fed to both designs,
so they face identical inputs and differ only in how a quote is represented. Each
trade is then executed by the same bottom-up, buys-only sweep used in the
synthetic experiments, at a common liquidity b = 10. We report the incremental
parlay loss: total loss minus the loss of the base-markets-only book, i.e. the cost
of offering the parlay product at all. Parlays with more than 8 legs are dropped
for computation efficiency, which removes 185 of 29,046 parlay trades (0.6%).

Results. Table 1 resolves the incremental loss by parlay order. Across the corpus
the independent books lose $174,050, whereas LOPMM’s loss is within $28 of
zero at every order and sums to −$31. Offering the full parlay book therefore
costs LOPMM essentially nothing relative to the base-markets-only floor, while
the same product costs the independent design an order of magnitude more than
the floor itself.
    Figure 4b plots the per-game loss gap against the number of base markets M ,
where a positive gap means LOPMM loses less on that game. The gap is positive
in 64 of 83 games and does not shrink as M grows (Pearson r = −0.05, p =
0.64). Moreover, the comparison is strongly asymmetric. The 64 games favouring
LOPMM contribute +$175,134, while the 19 games favouring the independent
books contribute only −$1,053 in total.

6     Analysis: Computation and Loss
In this section, we compare three designs on the same M base events. The
single joint LMSR over the 2M atoms z ∈ {0, 1}M [12], the independent LMSR
books, and LOPMM. The two quantities we care about are the operator’s loss
at resolution and the arithmetic needed to quote or execute an order-m parlay.

12       N. Moshrefi et al.

6.1     Accounting
Opening state. Without losing generality, we assume LOPMM opens every block
at zero, r(S) ≡ 0 for all S, so every book opens at the uniform quote πS0 = uS :=
2−|S| (for an informative opening, one could replace log 2|S| by log(1/πS0 (ω ⋆S ))
throughout.)
                                                                                 ′
Paid and unpaid moves. A sub-trade on book S ′ changes only the block r(S ) ,
         ′
by ∆r(S ) ∈ RΩS′ , and is priced by book S ′ ’s cost (7) at the state of that book
when the sweep reaches it, i.e. with the lower-order sub-trades of the same full-
                                                                           ′     ′
trade already propagated into its aggregates (6). The trader pays C (S ) (Q(S ) +
     ′          ′      ′                      ′
                                            (S )
∆r(S ) ) − C (S ) (Q(S ) ) and receives ∆rω contracts on each pattern ω ∈ ΩS ′ .
                                 ′
We call this a paid move on S . A change of Q(S) caused by a sub-trade on some
T ⊊ S is an unpaid move on S; no contracts are issued and nothing is paid.
At resolution the base events land on an atom z ⋆ ∈ {0, 1}M ; book S pays $1
per contract on the pattern ω ⋆S := z ⋆ |S , and the operator’s loss is payout minus
revenue.
   Write TS for the time-ordered set of paid moves on book S, nS for the
number P   of full-trades whose leg-set is exactly S, and, as in Assumption 1,
                                              −,t +,t
Nm =        |S|=m nS . For t ∈ TS write πS , πS       for the quote of book S im-
mediately before and after it.
   For higher-order books we need the size of a single paid move.
Assumption 2 (Bounded displacement). There is a constant B such that
for every paid move t on every book S and every ω ∈ ΩS , log πS+,t (ω)−log πS−,t (ω) ≤
B.
     If every quote the operator posts, before and after each sub-trade, lies in
[ϵ, 1 − ϵ] (tick ϵ; one cent on Kalshi), then Assumption 2 holds with B = log 1−ϵ
                                                                               ϵ .
B depends neither on M nor on the order of the book.

6.2     Worst-case loss
Theorem 1 (Worst-case loss). Under the low-order assumption 1 and bounded
displacement 2, a flow from partially informed and honest traders who report τS⋆
on S, the worst case loss for the operator is bounded by O(M 2 ).
      The proof is in Appendix A.2

6.3     Honest, informed flow on a fixed truth
Throughout this subsection the latent truth P ⋆ is fixed and every arriving trader
is partially informed and honest, so, on S reports τS⋆ . Let D be the set of traded
leg-sets and cov := {T ̸= ∅ : T ⊆ S for some S ∈ D} the leg-sets covered by the
flow; covm and cov≥2 denote the covered sets of order m and of order at least
two. Define the truth blocks recursively over the subset lattice,
                                            X ↓(V )
                   ↓(T )
                  rω     := b log τT⋆ (ω) −   rω|V ,       ω ∈ ΩT ,             (10)
                                        ∅̸=V ⊊T

                                   LOPMM: A Low-Order Parlay Market Maker                         13

and the extrapolated quote of book T as the LMSR quote formed from the truth
blocks of its proper subsets alone,
                    X              
                              ↓(V )
    πT↓ (ω) ∝ exp 1b         rω|V ,      ↓
                                        π{i} = u1 ,   ↓
                                                    π{i,j} = τi⋆ ⊗ τj⋆ . (11)
                       ∅̸=V ⊊T


πT↓ is what book T quotes when every lower-order book is at its truth and the
order-|T | block is still zero; it depends on P ⋆ only. Both objects are defined up
to a uniform shift of each block, which by Proposition 3 affects nothing.

Theorem 2 (Exact loss on honest, informed flow). Under the standing
assumptions of this subsection and any arrival order:

(a) (Path independence.) For every resolution z ⋆ ,
                           X                                X                τT⋆ (z ⋆ |T )
              L(z ⋆ ) =            b log 2 τi⋆ (zi⋆ ) +
                                                     
                                                                     b log                   ,   (12)
                          i∈cov1                          T ∈cov≥2           πT↓ (z ⋆ |T )

    which depends on the flow only through cov.
(b) (Worst case.) L(z ⋆ ) ≤ bM log 2+b T ∈cov≥2 βT , where βT := maxω log τT⋆ (ω)/πT↓ (ω) ≤
                                      P                                                  

    B under Assumption 2.
(c) (Expected loss.) With z ⋆ ∼ P ⋆ ,

                                                                     KL τT⋆ ∥ πT↓ .
                             X                              X
                                     KL(τi⋆ ∥ u1 ) + b
                                                                                 
                EL = b                                                                           (13)
                           i∈cov1                         T ∈cov≥2


   The proof is in Appendix A.3.
   Theorem 2 is the precise sense in which LOPMM “shares information”. A
book of order m is charged only for the part of τT⋆ that its lower-order books do
not already imply.

Corollary 1 (Worst case on informed and honest reporting flow). Un-
der the standing assumptions of this subsection, Assumption 2, and under low-
order flow, the worst case loss for informed and honest reporting flow is bounded
by O(M 2 ).

    The proof is in Appendix A.4.
    In expectation the charge per covered set is an information quantity. A hy-
pothesis on the truth is that the dependence among base events is local, so that
no leg carries more than a bounded amount of incremental interaction informa-
tion. Same-game parlays are the motivating case, since legs of different games
are independent and a game has boundedly many legs.

Assumption 3 (Local Xdependence).↓  There is a constant κ such that for
every leg i ∈ [M ],     KL τT⋆ ∥ πT ≤ κ.
                   T ∈cov≥2 : T ∋i

14     N. Moshrefi et al.

Theorem 3 (Expected loss). Under the assumptions of Theorem 2 and As-
sumption 3, for every informed and honest reporting flow,

                        E L ≤ bM log 2 + 21 b κ M = O(M ).                            (14)

Proof. Start from (13). Each base term is KL(τi⋆ ∥u1 ) ≤ log 2 and there are at
most M of them. Every T ∈ cov≥2 contains at least two legs, so
                                    1 X                                        1
                  KL(τT⋆ ∥πT↓ ) ≤                            KL(τT⋆ ∥πT↓ ) ≤
         X                                      X
                                                                                 κM
                                    2                                          2
       T ∈cov≥2                     i∈[M ] T ∈cov≥2 : T ∋i

by Assumption 3. Multiply by b and add.
   Theorem 3 does not need Assumption 1. In expectation, a traded pair of
independent legs costs nothing, and traded pairs of dependent legs are limited
by the truth, not by the flow.

Proposition 1 (Comparison with the joint and independent designs).
Let P ⋆ be fixed and the flow informed and honest reporting as above.
  (i) Joint LMSR. For any flow whose terminal joint quote is P ⋆ , Ljoint =
      b log(2M
              P ⋆ (z ⋆ )) ≤ bM log 2 and ELjoint = b KL(P ⋆ ∥uM ) = b M log 2 −
      H(P ⋆ ) .
 (ii) Independent books. Lind = S∈D b log 2|S| τS⋆ (z ⋆ |S ) and ELind = b S∈D KL(τS⋆ ∥uS ).
                                    P                                     P

Proof. (i) One LMSR with uniform opening; (2.1) and (2). (ii) Each independent
book is one LMSR whose first trade moves it from uS to τS⋆ and whose later trades
are no-ops.

6.4   Computation
Proposition 2 (Arithmetic per quote and per trade). Let S have order
m.
   (i) Quoting book S requires the 2m aggregates (6), each a sum of at most 2m −1
       stored entries, followed by one softmax: Θ(4m ) operations, or Θ(2m νS )
       with νS the number of non-zero blocks r(T ) , T ⊆ S.
  (ii) A full-trade on S marginalises the target onto every S ′ ⊆ S (O(2m )
       each,
       Pm O(4
                   m
                  ) jin total)mand performs one quote-and-update
                                                      Pm m j           on each S ′ :
               m                                                         m
          j=1 j Θ(4 ) = Θ(5 ) operations, touching       j=1 j 2 = 3 −1 stored
       entries.
 (iii) Neither cost depends on M . With a sparse store the state size is T ∈cov 2|T | ≤
                                                                         P
                |S|
                    rather than the dense 3M − 1 of (5).
       P
          S∈D 3

By contrast, the joint LMSR needs Θ(2M ) operations per quote or trade when
the 2M atoms are stored explicitly, and its prices are #P-hard in succinct form
even for two-event conjunctions [4]; an independent book of order m costs Θ(2m )
per quote or trade.

                              LOPMM: A Low-Order Parlay Market Maker            15


                 Table 2: The three designs comparison table.
                                     joint LMSR independent books    LOPMM
                                           M        P       |S|    P          |T |
state size                                2           S∈D 2           T ∈cov 2
                                            M            m
quote / trade, order m                  Θ(2 )         Θ(2 )       Θ(4 ) / Θ(5m )
                                                                     m

loss, low-order flow for LOPMM          O(M )        O(M 2 )          O(M 2 )
                                                          2
expected loss, informed, honest flow    O(M )        O(M )            O(M )



Proof. (i) and (ii)
                P count the terms of (6), P
                                           (7) and
                                                  (9) over the subsets processed
                     m j      m                 m j       m
by the sweep;      j j 4 = 5    − 1 and      j j 2 = 3      − 1 by the binomial
theorem. (iii) follows from Theorem 2(a) and the routing rule, which touch only
covered blocks.




7   Conclusion

The parlay family is exponentially large, but the observed flow through it is con-
centrated at low orders. LOPMM exploits this structure by coupling low-order
books through a shared hierarchical parameterization, concentrating computa-
tion and liquidity where trading actually occurs. Our experiments suggest that
this substantially reduces the additional cost of supporting parlay markets rela-
tive to independent books, while retaining computation that depends on parlay
order rather than the size of the global market. The analysis complements these
results by identifying structured-flow settings in which the market maker’s loss
remains controlled: under informed-truthful low-order flow, worst case loss is
O(M 2 ), and under local dependence the expected loss is O(M ).


Future work. The current guarantees rely on assumptions about the informa-
tion and behavior represented in the trading flow. Extending the mechanism
and its analysis to strategic traders, and identifying the additional structure
needed for incentive compatibility, is therefore an important direction. In par-
ticular, LOPMM is stateful, so without long-horizon incentive compatibility,
individually valid trades can interact through the evolving state to create cyclic
strategies that repeatedly extract value from the operator. Characterizing and
preventing such loop attacks is therefore important for deployment beyond the
informed-truthful setting. Assumption 1 is grounded empirically. We measure
the low-order structure directly rather than positing it. Deriving this structure
endogenously would make the guarantees more self-contained. Another natural
extension is a fee mechanism layered on the hierarchical parameterization, de-
signed to preserve the desirable loss properties while allowing the operator to
extract a margin.

16      N. Moshrefi et al.

References
 1. Abernethy, J., Chen, Y., Vaughan, J.W.: Efficient market making via convex op-
    timization, and a connection to online learning. ACM Transactions on Economics
    and Computation 1(2), 1–39 (2013). https://doi.org/10.1145/2465769.2465771
 2. Ball Is Life: Kalshi parlay in 2026: How to parlay on kalshi and combine bets
    (2026), combos depend on sufficient liquidity in every underlying market and may
    fail to execute. https://ballislife.com/prediction-markets/kalshi/parlay/,
    accessed 2026-06-02
 3. CardPlayer: Parlay betting boosting sportsbook revenue (2025), report-
    ing Wall Street Journal data; IL/NJ/CO parlays ≈27% of money wa-
    gered, 2024 through October. https://www.cardplayer.com/poker-news/
    29769-parlay-betting-boosting-sportsbook-revenue, accessed 2026-06-02
 4. Chen, Y., Fortnow, L., Lambert, N., Pennock, D.M., Wortman, J.: Complexity of
    combinatorial market makers. In: Proceedings of the 9th ACM Conference on Elec-
    tronic Commerce (EC). pp. 190–199 (2008). https://doi.org/10.1145/1386790.
    1386822
 5. Chen, Y., Fortnow, L., Nikolova, E., Pennock, D.M.: Betting on permutations.
    In: Proceedings of the 8th ACM Conference on Electronic Commerce (EC). pp.
    326–335 (2007)
 6. Chen, Y., Goel, S., Pennock, D.M.: Pricing combinatorial markets for tournaments.
    In: Proceedings of the 40th Annual ACM Symposium on Theory of Computing
    (STOC). pp. 305–314 (2008). https://doi.org/10.1145/1374376.1374421
 7. Chen, Y., Pennock, D.M.: A utility framework for bounded-loss market makers.
    arXiv preprint arXiv:1206.5252 (2012)
 8. Covers:        Sports       betting’s      parlay       craze     has      some-
    how           gotten          crazier.       https://www.covers.com/industry/
    sports-betting-parlay-mix-increase-profitability-growth-april-2024
    (Apr 2024), reporting Citizens JMP Securities analysis of Juice Reel data
 9. Covers: Prediction market combos explained (2026), polymarket offers no native
    combo builder. https://www.covers.com/betting/prediction-sites/guides/
    prediction-market-combos-explained, accessed 2026-06-02
10. Dudı́k, M., Lahaie, S., Pennock, D.M.: A tractable combinatorial market maker
    using constraint generation. In: Proceedings of the 13th ACM Conference on Elec-
    tronic Commerce (EC). pp. 459–476 (2012). https://doi.org/10.1145/2229012.
    2229047
11. Guo, M., Pennock, D.M.: Combinatorial prediction markets for event hierarchies.
    In: Proceedings of the 8th International Conference on Autonomous Agents and
    Multiagent Systems (AAMAS). pp. 201–208 (2009)
12. Hanson, R.: Combinatorial information market design. Information Systems Fron-
    tiers 5(1), 107–119 (2003). https://doi.org/10.1023/A:1022058209073
13. Hanson, R.: Logarithmic market scoring rules for modular combinatorial informa-
    tion aggregation. The Journal of Prediction Markets 1(1), 3–15 (2007)
14. Kroer, C., Dudı́k, M., Lahaie, S., Balakrishnan, S.: Arbitrage-free combinato-
    rial market making via integer programming. In: Proceedings of the 2016 ACM
    Conference on Economics and Computation (EC). pp. 161–178 (2016). https:
    //doi.org/10.1145/2940716.2940767
15. Laskey, K.B., Sun, W., Hanson, R., Twardy, C., Matsumoto, S., Goldfedder, B.:
    Graphical model market maker for combinatorial prediction markets. Journal of
    Artificial Intelligence Research 63, 421–460 (2018)

                                 LOPMM: A Low-Order Parlay Market Maker                17

16. Moshrefi, N.: Prices, probabilities, and parlays: Systematic bias in sports prediction
    markets (2026)
17. Nower, L., Stanmyre, J.F., Cho, S.R., Peters, E.: Sports wagering in new jersey:
    Calendar year 2020. report to the New Jersey Division of Gaming Enforcement.
    Tech. rep., Rutgers University Center for Gambling Studies (2023), revised De-
    cember 2023
18. Pennock, D.M., Xia, L.: Price updating in combinatorial prediction markets with
    Bayesian networks. In: Proceedings of the 27th Conference on Uncertainty in Ar-
    tificial Intelligence (UAI). pp. 581–588 (2011)
19. Rana, R., Nadkarni, V., Moshrefi, N., Viswanath, P.: ParlayMarket: Automated
    market making for parlay-style joint contracts. arXiv preprint arXiv:2603.22596
    (2026)
20. Sportico: Kalshi has earned $35 million from parlays while argu-
    ing it’s not a sportsbook (2026), parlays 3%→22% of Kalshi ex-
    change volume; RFQ model with third-party institutional market
    makers.              https://www.sportico.com/business/sports-betting/2026/
    kalshi-parlays-retail-bettor-losses-rfq-1234894471/,                accessed    2026-
    06-02
21. Sun, W., Hanson, R., Laskey, K.B., Twardy, C.: Probability and asset updating
    using Bayesian networks for combinatorial prediction markets. In: Proceedings of
    the 28th Conference on Uncertainty in Artificial Intelligence (UAI) (2012)
22. Whelan, K.: The parlay puzzle: Expected utility and multi-leg betting. Working
    Paper WP26/10, University College Dublin, School of Economics (2026)
23. Xia, L., Pennock, D.M.: An efficient Monte-Carlo algorithm for pricing combi-
    natorial prediction markets for tournaments. In: Proceedings of the 22nd Inter-
    national Joint Conference on Artificial Intelligence (IJCAI). pp. 452–457 (2011).
    https://doi.org/10.5591/978-1-57735-516-8/IJCAI11-083


A     Proofs

A.1    Proposition and lemma used in other proofs

Proposition 3 (Loss identity; gauge neutrality). Fix z ⋆ . A paid move t
on book S costs the operator

           (S),t
                                                                  π +,t (ω ⋆ )
 ℓt = ∆rω⋆         − C (S) (Q(S) + ∆r(S),t ) − C (S) (Q(S) ) = b log S−,t S⋆ , (15)
             S
                                                                    πS (ω S )

and the operator’s total loss is
                                            X       X
                              L(z ⋆ ) =                    ℓt .                      (16)
                                          ∅̸=S⊆[M ] t∈TS


Adding a constant c to ∆r(S),t (the buy-only gauge of §4.2) changes neither ℓt
nor any quote.

Proof. Only paid moves issue contracts or collect payment, so the payout is
P P          (S),t
  S   t∈TS ∆rω ⋆   and the revenue is the sum of the payments; subtracting
                   S

18        N. Moshrefi et al.

termwise gives the first equality in (15) and (16). For the second, with Q = Q(S)
and ∆ = ∆r(S),t , (7) gives
                                              (Qω′ +∆ω′ )/b                                                 (Qω′ +∆ω′ )/b
                                                                          π + (ω ⋆ )
                                     P                                                               P
                                        ′ e                                                           ′ e
C (S) (Q+∆)−C (S) (Q) = b log          ωP
                                                              ,   b log              = ∆ω⋆ −b log    ωP
                                                                                                                            .
                                            ω′   eQω′ /b                  π − (ω ⋆ )                     ω′ e
                                                                                                                Qω′ /b


Replacing ∆ by ∆ + c adds c to ∆ω⋆ and c to the cost difference, so ℓt is
                                             ′′
unchanged; a uniform shift of r(S) shifts Q(S ) uniformly for every S ′′ ⊇ S,
which the softmax in (7) ignores.
                                                                               
Lemma 1 (Base books). For |S| = 1 and any flow, t∈TS ℓt = b log 2 πSfin (ω ⋆S ) ≤
                                                   P
b log 2, independently of N1 .
                                                                                                 ′
Proof. Q(S) = r(S) changes only in paid moves, so consecutive πS+,t and πS−,t
coincide and (15) telescopes from πS0 = 12 to πSfin .

Lemma 2 (One paid move). Under Assumption 2, ℓt ≤ bB for every paid
move t.

Proof. Apply Assumption 2 at ω = ω ⋆S in (15).

Lemma 3 (Counting paid moves). A full-trade on a leg-set of order m issues
              on each of its 2m −1 non-empty subsets, m of which are base books.
one sub-trade P
Hence |TS | = S ′′ ⊇S nS ′′ and
                          X                 X
                                  |TS | =         Nm (2m − m − 1).                           (17)
                          |S|≥2             m≥2


     Under Assumption 1, Nm ≤ ρm−2 N2 for 2 ≤ m ≤ k and Nm = 0 for m > k,
so

     X                                      k
                                            X                                   k−2
                                                                                X
          |TS | ≤ cρ,k N2 ,       cρ,k :=         ρm−2 (2m − m − 1) ≤ 4               (2ρ)j . (18)
  |S|≥2                                     m=2                                 j=0


Proof. The first two claims restate the routing rule of §4.2; (17) sums them over
S ′′ . Then, substitute Nm ≤ ρm−2 N2 into (17).


A.2       Worst case loss

Theorem 1 (Worst-case loss). Under the low-order assumption 1 and bounded
displacement 2, a flow from partially informed and honest traders who report τS⋆
on S, the worst case loss for the operator is bounded by O(M 2 ).

Proof. For every resolution z ⋆ , split (16) into base books and the rest. At most
M base books are ever touched, and each contributes at most b log 2 by Lemma 1,
whatever N1 . Every paid move on a book of order at least two contributes at

                                   LOPMM: A Low-Order Parlay Market Maker                         19

most bB by Lemma 2, and there are m≥2 Nm (2m − m − 1) of them by (17),
                                  P
so we have                           X
             L(z ⋆ ) ≤ bM log 2 + bB   Nm (2m − m − 1).           (19)
                                                m≥2

Under the low-order assumption1 and bounded displacement 2, (18) bounds the
count by cρ,k N2 , and N2 ≤ ν M    1   2
                              2 ≤ 2 νM . Therefore, we get

 L(z ⋆ ) ≤ bM log 2 + bB cρ,k N2 ≤ bM log 2 + 21 bB cρ,k ν M 2 = O(M 2 ). (20)




A.3    Exact Loss on honest, informed flow

Lemma 4 (One-shot block updates). Under the standing assumptions of
§6.3 and any arrival order, each block r(T ) with T ∈ cov moves, up to uniform
shifts, exactly once, at the first full-trade whose leg-set contains T . At that mo-
ment every r(V ) with V ⊊ T equals r↓(V ) up to a uniform shift, and afterwards
r(T ) ≡ r↓(T ) . Blocks with T ∈
                               / cov never move, and every other paid move is a
uniform shift.

Proof. We show, by induction on |T | and within an order by time, that whenever
a sub-trade on T is executed the new block satisfies r(T ) ≡ r↓(T ) (equality
up to a uniform shift). A sub-trade on T occurs inside a full-trade on some
S ⊇ T whose target is τS⋆ ; since all traders report marginals of the same P ⋆ ,
the order-|T | target in (8) is gT = b log τT⋆ . The sweep is bottom-up, so every
V ⊊ T has been processed earlier in the same full-trade, and by the inductive
hypothesisP  r(V ) ≡ r↓(V ) at that moment. The routing rule (9) then gives r(T ) ←
b log τT − V ⊊T r(V ) ≡ r↓(T ) by (10); for |T | = 1 the sum is empty. If T had
        ⋆

been set before, its old value was ≡ r↓(T ) as well, so the move is a uniform shift,
which by Proposition 3 changes no quote and costs nothing. If T is set for the
first time, r(T ),old = 0 and by (6) the pre-move quote of book T is exactly πT↓ . A
block r(T ) is touched only by sub-trades on T , which occur only inside full-trades
on supersets of T , so blocks outside cov never move.

Theorem 2 (Exact loss on honest, informed flow). Under the standing
assumptions of this subsection and any arrival order:

(a) (Path independence.) For every resolution z ⋆ ,
                           X                                X                τT⋆ (z ⋆ |T )
              L(z ⋆ ) =            b log 2 τi⋆ (zi⋆ ) +
                                                     
                                                                     b log                   ,   (12)
                          i∈cov1                          T ∈cov≥2           πT↓ (z ⋆ |T )

    which depends on the flow only through cov.
(b) (Worst case.) L(z ⋆ ) ≤ bM log 2+b T ∈cov≥2 βT , where βT := maxω log τT⋆ (ω)/πT↓ (ω) ≤
                                      P                                                  

    B under Assumption 2.

20      N. Moshrefi et al.

(c) (Expected loss.) With z ⋆ ∼ P ⋆ ,

                                                                 KL τT⋆ ∥ πT↓ .
                         X                               X
                               KL(τi⋆ ∥ u1 ) + b
                                                                             
               EL = b                                                                 (13)
                             i∈cov1                   T ∈cov≥2

Proof. (a) By Lemma 4, the only paid moves with nonzero cost are the first
move of each block r(T ) , T ∈ cov; uniform shifts cost nothing by Proposi-
tion 3. For |T | ≥ 2 the move takes book T from πT↓ to τT⋆ , so by (15) it costs
b log(τT⋆ (z ⋆ |T )/πT↓ (z ⋆ |T )). For |T | = 1 Lemma 1 applies with π{i}
                                                                        fin
                                                                            = τi⋆ . Substi-
tuting into (16) gives (12).
    (b) Bound each base term by b log 2 (at most M of them) and each higher-
order term by bβT ; βT ≤ B is Assumption 2 applied to the single non-trivial
move on T . If τT⋆ = πT↓ the routing yields ∆r(T ) constant, hence βT = 0.
    (c) Under z ⋆ ∼ P ⋆ the pattern z ⋆ |T has law τT⋆ by (3), so the expectation of
                                                                      ↓
each term of (12) is b times the KL divergence. For a pair, π{i,j}          = τi⋆ ⊗ τj⋆ by
                    ⋆
(11), and KL(τij      ∥τi⋆ ⊗ τj⋆ ) = I ⋆ (i; j).

A.4    Worst case Loss on honest, informed flow
Corollary 1 (Worst case on informed and honest reporting flow). Un-
der the standing assumptions of this subsection, Assumption 2, and under low-
order flow, the worst case loss for informed and honest reporting flow is bounded
by O(M 2 ).
Proof. Under the standing assumptions of this subsection, Assumption 2, and
any arrival order, combine Theorem 2(b) with the count of subsets of order at
least two of each S ∈ D, so we get
                                                X
  L(z ⋆ ) ≤ bM log 2 + bB |cov≥2 |, |cov≥2 | ≤      |Dm | (2m − m − 1), (21)
                                                         m≥2

and under low-order flow (Assumption 1) the right-hand side is at most cρ,k N2 ≤
1        2                               2
2 cρ,k νM , since |Dm | ≤ Nm ; so L = O(M ).


B     Worked Example: a pair trade with M = 3
Take M = 3, b = 1, and a fresh book (r(S) ≡ 0 for all S), so every market quotes
uniformly. A trader targets the pair S = {1, 2} with
                      new
                     τ{1,2} (00, 01, 10, 11) = (0.1, 0.2, 0.2, 0.5),
                         new    new
whose leg marginals are τ{1} = τ{2} = (0.3, 0.7). The full-trade has three sub-
trades, executed bottom-up.
                     ({k})       new
Order 1. By (9), qω      = log τ{k}   (ω) + ck for k = 1, 2. The smallest buy-only
gauge is ck = − log 0.3, giving q ({k}) = (0, log 37 ) ≈ (0, 0.847). Each base market
now quotes (0.3, 0.7) at cost log 10                   5
                                    3 − log 2 = log 3 ≈ 0.511.

                                        LOPMM: A Low-Order Parlay Market Maker                                21

                                                                    ({1,2})          new              ({1})
Order 2. With the singletons fixed, (9) gives rω1 ω2                          = log τ{1,2} (ω1 ω2 ) − qω1     −
 ({2})
qω2 + c12 . The buy-only gauge sets c12 = log 35
                                              3 , so

                   r({1,2}) = log 76 , 0, 0, log 15
                                                    
                                                 14 ≈ (0.154, 0, 0, 0.069).
                                      ({1,2})
The aggregate (6) is then eQ        = ( 76 , 37 , 73 , 35
                                                       6 ) ∝ (0.1, 0.2, 0.2, 0.5), so the pair
market quotes the target exactly. This sub-trade costs log 70                    100
                                                                       6 − log 9 ≈ 0.049,
and the full-trade costs ≈ 1.07 in total.
    After these three trades, all other blocks remain zero, yet their markets
reprice because Q(S) aggregates every consistent lower-order block. The state
of all blocks and their quotes after the trade execution are in Figure 6.


                                                              (S)
Market S Stored block r(S)             Aggregate eQ                           Quote π (S)

{1}         (0, log 73 )               (1, 73 )                               (0.3, 0.7)
{2}         (0,   log 73 )             (1,   7
                                             3
                                               )                              (0.3, 0.7)
{3}         (0, 0)                     (1, 1)                                 (0.5, 0.5)

{1, 2}      (log 76 , 0, 0, log 14
                                15
                                   ) ( 76 , 73 , 73 , 35
                                                      6
                                                         )                    (0.1, 0.2, 0.2, 0.5)
{1, 3}      (0, 0, 0, 0)               (1, 1, 73 , 73 )                       (0.15, 0.15, 0.35, 0.35)
                                                   7
{2, 3}      (0, 0, 0, 0)               (1, 1,      3
                                                     , 73 )                   (0.15, 0.15, 0.35, 0.35)

{1, 2, 3}   0                          ( 67 , 76 , 73 , 37 , 73 , 73 , 35
                                                                       6
                                                                          , 35
                                                                             6
                                                                               ) (0.05, 0.05, 0.1, 0.1, 0.1, 0.1, 0.25, 0.25)

Fig. 6: State of all seven markets after the pair trade. Outcomes are listed in
binary order (0, 1; 00, 01, 10, 11; 000, . . . , 111). Shaded rows are the blocks moved
by the three sub-trades.




C        Experiments and Empirical Results
C.1      Log-linear parameters
For U ⊆ S, let 1U ∈ ΩS be the pattern in which exactly the legs in U land. Any
strictly positive πS ∈ ∆(ΩS ) has a unique log-linear form with one coordinate
per non-empty T ⊆ S,
                                            X
              log πS (1U ) = log πS (1∅ ) +    θT [πS ],   U ⊆ S,          (22)
                                                              ∅̸=T ⊆U

inverted by Möbius inversion on the subset lattice,
                                X
                     θT [πS ] =     (−1)|T |−|U | log πS (1U ).                                             (23)
                                             U ⊆T

Here θ{i} [πS ] is the log-odds of leg i conditional on the other legs of S not
landing, and θT [πS ] for |T | ≥ 2 is the interaction among the legs of T , zero for
all |T | ≥ 2 exactly when πS is a product distribution.

22     N. Moshrefi et al.


Table 3: Paired per-trader price ratio q = pLOPMM
                                            eff   /pind
                                                    eff by parlay order, 100
seeds.
                            |S| mean q     95% CI         in ±10%
                             1   1.000   [1.000, 1.000]    100%
                             2   0.994   [0.990, 0.998]     77%
                             3   0.981   [0.976, 0.986]     62%
                             4   0.971   [0.964, 0.977]     56%
                             5   0.961   [0.954, 0.969]     55%
                             6   0.938   [0.931, 0.946]     52%
                        pool 0.978 [0.976, 0.980]          68%



C.2   Trader-side Prices

Refer to Table 3.


D     Supplementary Flow Data
Tables 4, 5 and 6 give the full leg-count breakdowns of the three Kalshi datasets.
“Cum.” is the cumulative share of parlay trades up to and including that row.

                           LOPMM: A Low-Order Parlay Market Maker        23




Table 4: Traded NBA same-game parlays on Kalshi by leg count (April to June
2026, M = 2, 907 base markets).
                        legs markets trades cum. (%)
                          2    6,250 28,505     95.7
                          3      372    409     97.1
                          4      176    210     97.8
                          5      140    168     98.4
                          6      109    114     98.7
                          7       85     89     99.0
                          8       59     76     99.3
                          9       35     35     99.4
                         10       44     53     99.6
                         11       24     26     99.7
                         12       20     20     99.7
                         13       13     13     99.8
                         14        9     19     99.9
                         15        8     16     99.9
                         16       10     10     99.9
                         17        2      2     99.9
                         18        3      3    100.0
                         19        5      5    100.0
                         20        1      1    100.0
                         21        4      4    100.0
                         24        1      1    100.0
                         25        1      1    100.0
                         32        1      1    100.0
                         all   7,372 29,781

24     N. Moshrefi et al.




Table 5: All traded parlays on Kalshi on June 16, 2026 (12 hours), by leg count
(M = 5,251 base markets).
                            legs markets trades cum. (%)
                               2   13,637 126,381    28.9
                               3   24,088 92,702     50.0
                               4   25,747 70,716     66.2
                               5   19,930 35,695     74.3
                               6   15,936 26,705     80.4
                               7   11,235 17,202     84.3
                               8    9,311 13,952     87.5
                               9    6,454 9,121      89.6
                              10    5,746 8,866      91.6
                              11    4,137 9,422      93.8
                              12    3,300 5,027      94.9
                              13    2,439 3,743      95.8
                              14    2,083 2,948      96.5
                              15    2,122 6,610      98.0
                              16    1,102 1,588      98.3
                              17      957 1,324      98.6
                              18      760 1,033      98.9
                              19      546     700    99.0
                              20      575     912    99.2
                              21      422     573    99.4
                            22+     1,905 2,795     100.0
                             all 152,432 438,015

                                  LOPMM: A Low-Order Parlay Market Maker         25




Table 6: All traded parlays on Kalshi, September 16–23, 2026, by leg count
(M = 191,806 traded base markets). Orders above 50 are binned.
         legs   markets      trades cum. (%)      legs markets trades cum. (%)
           2    433,523   1,823,930     16.0        28   14,689 20,304    97.6
           3    620,882   1,541,252     29.5        29   12,816 17,530    97.8
           4    666,595   1,334,216     41.1        30   12,819 18,278    97.9
           5    577,760   1,037,221     50.2        31   10,340 14,000    98.0
           6    561,479     979,270     58.8        32    9,208 18,739    98.2
           7    405,273     683,807     64.8        33    8,063 10,734    98.3
           8    375,084     613,300     70.1        34    7,166 10,336    98.4
           9    310,587     582,962     75.2        35    6,709 8,765     98.5
          10    294,773     521,054     79.8        36    6,105 9,027     98.5
          11    213,723     316,941     82.6        37    5,451 9,988     98.6
          12    190,051     274,370     85.0        38    5,033 7,262     98.7
          13    158,554     235,138     87.0        39    4,682 10,488    98.8
          14    140,932     236,263     89.1        40    4,915 7,315     98.8
          15    121,565     208,543     90.9        41    3,870 6,742     98.9
          16     92,807     142,685     92.2        42    3,628 6,623     99.0
          17     73,679      97,533     93.0        43    3,388 4,776     99.0
          18     63,293      87,703     93.8        44    3,074 4,203     99.0
          19     52,307      76,451     94.5        45    2,956 4,231     99.1
          20     52,748      77,124     95.1        46    2,632 5,362     99.1
          21     38,864      53,616     95.6        47    2,386 3,428     99.2
          22     33,888      53,992     96.1        48    2,323 4,077     99.2
          23     28,723      40,409     96.4        49    2,173 4,255     99.2
          24     25,448      33,565     96.7        50    2,420 3,633     99.3
          25     22,803      32,645     97.0    51–100   31,418 83,116   100.0
          26     18,846      24,713     97.2   101–200      831 1,239    100.0
          27     16,582      22,271     97.4   201–388       34    236   100.0
          all 5,759,898 11,425,661     100.0


