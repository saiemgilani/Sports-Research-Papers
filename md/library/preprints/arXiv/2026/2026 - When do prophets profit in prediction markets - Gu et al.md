<!-- source: library/preprints/arXiv/2026/2026 - When do prophets profit in prediction markets - Gu et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.06166 -->
<!-- authors: Anri Gu, Nicole Kagan, Alec Sun, Jibang Wu, Haifeng Xu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# When do prophets profit in prediction markets?

                                               When do prophets profit in prediction markets? ∗


                                                       Anri Gu                            Nicole Kagan                           Alec Sun
                                                 University of Chicago                   Kalshi Research                    University of Chicago
                                                anrigu@uchicago.edu                    nkagan@kalshi.com                  alecsun@uchicago.edu

                                                                Jibang Wu                                             Haifeng Xu
arXiv:2607.06166v4 [cs.AI] 10 Dec 2026




                                                        New York University, Shanghai                             University of Chicago
                                                            wujibang@nyu.edu                                   haifengxu@uchicago.edu



                                                                                              Abstract

                                                     Prediction markets aggregate dispersed beliefs into prices that act as probabilistic
                                                     forecasts of uncertain events. Classical theory shows how a better-than-market
                                                     forecast can yield positive trading profit. However, that theory relies on a specific
                                                     automated market maker (AMM) design and does not apply to today’s popular
                                                     exchanges, which run central limit order books. This paper fills that gap. For any
                                                     prediction market and any strictly proper scoring rule S, we exhibit a “proper”
                                                     betting strategy that depends only on the forecaster’s prediction p and the market
                                                     price q, and earns positive expected profit whenever p outperforms q under S
                                                     and the market has sufficient liquidity. Moreover, proper betting is unique, up
                                                     to rescaling and payoff-irrelevant shifts, among strategies that guarantee profit
                                                     for every ground truth under which the forecaster outperforms the market. Our
                                                     proof rests on a decomposition of expected profit that strictly generalizes the
                                                     classical AMM guarantee and also explains how strategies can profit even without
                                                     an accuracy edge. Profit arises through two channels: a forecaster more accurate
                                                     than the market is guaranteed positive expected profit, and a less accurate forecaster
                                                     can still profit when their large disagreements land on the correct side. Empirically,
                                                     across thousands of forecasts by AI models, proper betting is the only strategy
                                                     that reliably converts accuracy into profit. We also identify systematic forecasting
                                                     personas and show how the optimal proper strategy varies across them. As a
                                                     feasibility demonstration, we run a month-long live pilot test on Kalshi. The
                                                     preliminary results are an existence proof that proper betting can survive real-world
                                                     spreads, fees, discrete fills, and limited liquidity, not evidence of risk-adjusted
                                                     superiority.



                                          Our result is a robust profitability guarantee, not profit maximization or an equivalence between profit and
                                          accuracy; the equivalence we establish is between strict properness of the scoring rule and the existence of
                                          such a guarantee. The live trading results are not trading advice: our limited live experiments test only whether
                                          the mechanism survives real-world spreads, fees, and limited liquidity, while professional trading involves
                                          many factors (drawdown control, variance, leverage, capital allocation) outside this paper’s scope.


                                            ∗ Authors are ordered alphabetically. The work by Jibang Wu was performed while visiting the University of Chicago.




                                         Preprint.

1   Introduction

Prediction markets let people trade contracts whose prices reflect the market’s estimated probability
of an event. In doing so they aggregate dispersed beliefs, in the spirit of what Hayek [1945] called
the “marvel” of the price system. Empirical studies confirm that real prediction-market prices are
well calibrated and often outperform polls and expert panels [Berg et al., 2008, Rothschild, 2009,
Wolfers and Zitzewitz, 2004, Arrow et al., 2008]. The literature on market scoring rules [Hanson,
2003, 2007, Chen and Pennock, 2007, Abernethy et al., 2013] formalizes the underlying incentive:
an informed forecaster profits by trading against the market, and that trade pushes the price closer to
the truth, so information aggregation and individual reward go hand in hand.
This picture, however, was developed for one specific market design: the automated market maker
(AMM) [Hanson, 2003]. In an AMM, an informed forecaster ensures profit by moving the market
price exactly to their own forecast, and their expected profit equals their accuracy edge. The largest
prediction markets today (e.g., Kalshi and Polymarket) instead use central limit order books [Kalshi,
2025, Polymarket, 2023, Ng et al., 2026], which are favored over AMMs for their scalability,
adaptability, and regulatory fit (see Section A). There, prices arise from matching opposing limit
orders. A forecaster can pick any bet size but faces whatever price impact the order book happens
to deliver, plus bid-ask spreads, finite liquidity, and platform fees. The price-formation rule no
longer pins down the link between accuracy and profit, and converting accuracy into profit becomes a
separate problem.
Recent empirical work makes this gap visible. Forecasters whose predictions outperform the market
on average routinely fail to convert that edge into trading profit [Della Vedova, 2026, Jang et al.,
2025]. On Prophet Arena, a leaderboard that turns AI forecasts into prediction-market trades, every
agent loses money even though several beat the market under standard proper scoring rules [Yang
et al., 2025]. One may blame market frictions, but even in an idealized setting with no price impact,
bid-ask spread, or fees, natural betting heuristics lose money on reasonably good forecasts (see the
failure of Kelly betting in Example 1, the failure of highest-margin betting in Example 2, and further
empirical results in Section 4.1). Stranger still, the converse also fails: simple strategies earn positive
expected profit even when the underlying forecaster has no accuracy edge at all (see Example 3).
Turning accuracy into profit is therefore a problem in its own right.

The primary contribution of this paper is a principled connection between predictive accuracy
and robust trading profitability in general prediction markets with an arbitrary price-impact function.
First, we exhibit a betting strategy that converts an accuracy edge over the market into profit:
Theorem (Informal version of Theorem 1). If a forecaster outperforms a sufficiently liquid prediction
market under any strictly proper scoring rule S, then there exists a specific “proper” betting strategy
associated with S that ensures positive expected profit for the forecaster.

The expected profit of this proper betting strategy decomposes into three explicit terms: the score gap,
a Bregman divergence, and the liquidity loss. This decomposition explains how strategies can profit
even without an accuracy edge, since the Bregman divergence alone can suffice. When instantiated
in an AMM, proper betting coincides with the canonical strategy that moves the market price to the
forecaster’s belief, and our result recovers the classical AMM guarantee as the boundary case in
which the Bregman divergence exactly absorbs the liquidity loss. We stress that Theorem 1 is a robust
profitability guarantee. It is not an expected-profit maximization, which is not this paper’s goal, nor
an equivalence between profit and accuracy: the equivalence we establish (Proposition 2) is between
strict properness of the scoring rule and the existence of such a guarantee. The decomposition thus
exposes two channels of profit: (i) a forecaster more accurate than the market is guaranteed positive
expected profit (Theorem 1); (ii) a forecaster less accurate than the market can also profit when their
large disagreements land on the correct side of the market price, although this channel carries no
guarantee.
Our second main result shows that proper betting is essentially the only betting strategy that is robustly
profitable on every sufficiently liquid market, in the sense of ensuring positive profit whenever there


                                                    2

is a score edge. Uniqueness holds up to rescaling and payoff-irrelevant shifts, and it concerns the
whole strategy map (p, q) ↦→ s(p, q), not the position at one fixed pair.
Theorem (Informal version of Theorem 2). Any robustly profitable betting strategy is “essentially”
(Definition 3) the same as the above proper betting, up to profitability-invariant modifications such as
proportional rescaling and constant shifting of bets.

With a short converse, Theorem 1 also yields a new characterization of strictly proper scoring rules
through the lens of robust profitability: a scoring rule is strictly proper if and only if there exists
an associated betting strategy that is robustly profitable (Proposition 2). We also extend our results
to three practically important settings: betting on a sequence of events based on empirical scores
(instead of the theoretical expectation), betting under nonzero bid-ask spreads, and long-horizon
trading, in which the forecaster can buy and sell contracts on the same event at different times as both
the forecaster’s and the market’s predictions evolve.
Testing betting strategies requires large amounts of prediction data, so we evaluate proper betting on
thousands of AI-generated forecasts and find a clear advantage over standard heuristic baselines. We
identify systematic forecasting personas across models, with different personas favoring different
proper betting strategies. Finally, to demonstrate the practical feasibility of our theory, we deployed
an AI forecasting agent with real capital on the Kalshi prediction market for a month. Its positive
return on investment (ROI) is an existence proof that our theoretically derived betting strategy can
survive real-world spreads, fees, discrete fills, and limited liquidity.

1.1   Additional related work

Proper scoring rules. Proper scoring rules originate in the statistical forecasting literature as a
mechanism for eliciting truthful probabilistic predictions [Brier, 1950, Good, 1952, McCarthy,
1956b, Savage, 1971]. Gneiting and Raftery [2007] formalize strictly proper scoring rules and
their relationship to Bregman divergences and convex analysis. Our machinery, which treats proper
scoring rules as convex potentials and score gaps as Bregman divergences, is this classical one. Our
contribution is to carry it to an arbitrary price-impact function and to characterize properness through
robust profitability (Theorem 2 and Proposition 2). Subsequent work extends these ideas to more
general prediction settings, including decision-theoretic elicitation [Lambert et al., 2008], mechanism
design [Chen and Vaughan, 2010], and optimal information acquisition [Li et al., 2022].

Prediction markets. Prediction markets are a well-studied mechanism for aggregating dispersed
beliefs into a consensus probability [Wolfers and Zitzewitz, 2004, Arrow et al., 2008]. Hanson
[2003, 2007] introduced market scoring rules, which use a proper scoring rule to automate market
making and provide subsidized liquidity. This framework underpins several implementation proposals,
such as the Logarithmic Market Scoring Rule (LMSR) and its derivatives [Chen and Pennock, 2007,
Abernethy et al., 2013]. A parallel line of work examines price formation and information aggregation
under strategic trading [Chen et al., 2010]. Empirical studies of real prediction markets [Berg et al.,
2008, Rothschild, 2009] have documented that prices are calibrated and often outperform expert
forecasts.

Betting strategies. The problem of translating a probabilistic forecast into a bet size has a long
history, beginning with the Kelly criterion [Kelly, 1956, Thorp, 1975, MacLean et al., 2011], which
maximizes long-run log-wealth under known probabilities. Our work also designs betting strategies,
but it differs from Kelly betting in a key respect. Our strategy is oblivious to the ground-truth
probabilities and comes with robustness guarantees, whereas the Kelly criterion assumes perfect
knowledge of the (usually unobservable) ground-truth probabilities and can perform poorly otherwise
(see Example 1). Other work has connected portfolio selection to online learning and proper scoring
rules [Cover, 1991, Abernethy et al., 2013], but it typically assumes a single scoring-rule objective
rather than asking which scoring rule best converts predictions into profit. Meanwhile, recent studies
have highlighted a paradox in which models achieve strong predictive performance yet fail to generate
positive returns [Della Vedova, 2026, Jang et al., 2025].


                                                   3

2     Preliminaries

Notation. Define [K] := {1, . . . , K}. Let ∆[K] := {p ∈ [0, 1]K : k∈[K] pk = 1} denote the
                                                                     ∑︁

probability simplex (also written ∆K ), 1y ∈ {0, 1}K the one-hot vector with a 1 in the y-th entry,
1 ∈ RK the all-ones vector, ∇G the gradient of a function G, and ∥·∥ the Euclidean norm.

Prediction markets. Consider a probabilistic event with K disjoint outcomes and ground truth
p∗ ∈ ∆[K] . A prediction market on this event offers, for each outcome k ∈ [K], a contract that
pays 1 if outcome k occurs and 0 otherwise. Let q = (qk )k∈[K] ∈ [0, 1]K denote the price vector,
where qk is the price of the contract on outcome k. A forecaster’s betting strategy is described by a
position vector s ∈ RK , where sk is the forecaster’s position on outcome k (sk > 0 buys, sk < 0
sells). When the outcome y ∼ p∗ is realized, the forecaster receives the payout s · 1y = sy .

∑︁ ease of presentation, we assume the price vector lies on the probability simplex, q ∈ ∆[K] , that is,
For
  k∈[K] qk = 1. Under this condition, the price vector q admits a natural interpretation as the market’s
consensus belief [Arrow et al., 2008]: a forecaster who believes that outcome k occurs with probability
exactly qk has zero expected return from that contract, i.e., −qk + qk · 1 = 0. Any   ⃓ arbitrage-free ⃓
                  ∑︁                                                                        ∑︁
market must have k∈[K] qk = 1; otherwise a trader can obtain a riskless profit of ⃓1 − k∈[K] qk ⃓
                                                                                      ⃓                ⃓
by buying or selling one share of every contract. Real markets sidestep this constraint by quoting
separate bid and ask prices; the gap between them is called the spread. Section 3.3 discusses how our
main results extend to nonzero bid-ask spreads with minor modifications.
A market has finite liquidity at the quoted price q. We describe it by a price-impact function
ρ : RK → ∆[K] , where ρ(s) is the post-trade spot price after executing the position s. This function
satisfies the boundary condition ρ(0) = q and the monotonicity condition (ρ(s)−ρ(s′ ))·(s−s′ ) ≥ 0
for all s, s′ ∈ RK ; that is, walking the order book in any direction moves the marginal price in that
                                                             ∫︁ 1
same direction. Executing s incurs the integrated cost 0 ρ(ts) · s dt, which decomposes into the
spot-price piece s · q plus a liquidity loss (slippage) capturing the price impact along the trajectory:2
                                        ∫︂ 1
                          Lρ (s; q) :=       ρ(ts) · s dt − s · q.                     (Liquidity Loss)
                                                 0

The monotonicity condition (ρ(s) − ρ(s′ )) · (s − s′ ) ≥ 0 implies that the liquidity loss is always
nonnegative. The more liquid a market is, the smaller Lρ (s; q) tends to be (often approaching 0 in
practice for reasonably liquid markets and reasonably sized bets). The forecaster collects a payout
s · 1y for a realized outcome y, so the expected profit is

                            π(s, p∗ ) := s · (p∗ − q) − Lρ (s; q).                           (Expected Profit)

Remark 1. The form of ρ depends on the market design: classical automated market makers
(AMMs) [Hanson, 2003] set ρ = ∇C for a convex cost function C, whereas the largest prediction
markets today run a central limit order book for which ρ is piecewise constant and read directly
off the order book [Kalshi, 2025, Polymarket, 2023]. We discuss these two main prediction-market
implementations in detail in Section A, but our theory applies to any design. We also note that ρ itself
evolves over time as the order book updates with new resting orders and executions; we suppress
this time dependence because each of our analyses concerns a single instantaneous bet against a
snapshot of the book.

Scoring rules. Scoring rules are a standard tool for measuring the quality of a probabilistic
forecast. Given a forecaster’s prediction p ∈ ∆[K] and a realized outcome y ∈ [K], a scor-
ing rule S(p, y) assigns a real-valued reward to the forecast p based on y, with expected score
S(p; p∗ ) := Ey∼p∗ [S(p, y)] under a ground truth p∗ . Scoring rules were introduced to truthfully
elicit forecasts; a scoring rule is said to be proper if it incentivizes a forecaster to report their true
distributional belief p.
    2 For non-conservative ρ the cost is path-dependent; we use the straight path t ↦→ ts.




                                                               4

Definition 1 (Proper scoring rule). A scoring rule S is proper if a forecaster maximizes their expected
score by reporting their true belief p. Formally, for every p, p′ ∈ ∆[K] , S(p; p) ≥ S(p′ ; p). We say
the rule is strictly proper if the inequality is strict for p′ ̸= p.

A proper scoring rule lets us compare any two probabilistic forecasts under some ground truth p∗ .
For example, applying S to the market consensus q gives the market score S(q; p∗ ), and we say the
forecaster outperforms the market if S(p; p∗ ) > S(q; p∗ ). Importantly, the comparison of scores
depends on the ground truth p∗ , which is not observed in most market applications; Section 3.3
discusses how to compare forecasts based on empirical scores S(p, y) on realized outcomes y,
averaged across markets. By the following folklore result, every proper scoring rule corresponds to a
convex potential function G.
Proposition 1 (Characterization of proper scoring rules [McCarthy, 1956a]). A scoring rule S is
(strictly) proper if and only if there exists a (strictly) convex function G : ∆K → R associated with S
such that
                                  S(p, y) = G(p) + ∇G(p) · (1y − p).
Throughout, we take G differentiable on the relative interior of the simplex and, when ∇G is
unbounded at the boundary (e.g., the logarithmic rule), restrict forecasts and prices to the relative
interior; in general, Proposition 1 holds with ∇G replaced by a subgradient [Gneiting and Raftery,
2007].
The Bregman divergence is defined for every strictly convex differentiable function G as
                               DG (q, p) := G(q) − G(p) − ∇G(p) · (q − p),
where DG (q, p) ≥ 0 with equality if and only if p = q. Table 1 lists common proper scoring rules
with their associated functions (the last column sG is introduced in Definition 2).

                 Table 1: Common proper scoring rules with their associated functions.

                                     S(p, y)            G(p)              DG (q, p)               sG (p, q)
                                                2          2                         2
           Quadratic (Brier) −∥1y − p∥              ∑︁∥p∥ − 1       ∑︁ ∥q − p∥               2(p − q)
           Logarithmic         log py                  k p k log pk   k qk log(q k /p k ) log(p) − log(q)
           Spherical          py /∥p∥                    ∥p∥        ∥q∥ − p · q/∥p∥ p/∥p∥ − q/∥q∥



3     A theory of proper betting for prediction markets
The goal of this paper is to translate a forecaster’s prediction p that outperforms the market into
a concrete betting strategy that guarantees profit in a general prediction market. There are several
natural strategies, such as betting on the highest-margin outcome, scaling inversely with margin, or
using the Kelly criterion [Kelly, 1956]. The highest-margin strategy bets on the outcome k for which
|pk − qk | is largest. Intuitively, this outcome has the most potential for profit, since the gap between
the perceived value pk of the share and its actual price qk is widest. Perhaps surprisingly, we show
below that neither the Kelly criterion nor the highest-margin strategy guarantees positive expected
profit, so betting well is hard even for a good forecaster. In Section 4, we also observe empirically
that all of these approaches perform poorly in practice.
Example 1 (Accurate forecaster + Kelly can lose). Consider an event with three outcomes and let
p = (0.64, 0.32, 0.04), q = (0.80, 0.10, 0.10), and p∗ = (0.10, 0.10, 0.80). Under the quadratic
scoring rule, since ∥p∗ − p∥ < ∥p∗ − q∥, the forecaster outperforms the market. The Kelly criterion
would spend pi to purchase pi /qi shares of contract i for each i = 1, 2, 3,3 and its expected profit is
    3 This is the general solution of the many-outcome Kelly criterion, and the familiar two-outcome formula of spending
p1 −q1
 1−q1
        to bet on outcome 1 (shorting it if negative) is a special case. To see this, observe that, given q ∈ ∆K , betting
p1 −q1
 1−q1
        = p1 − q1 1−p  1
                    1−q1
                          on outcome 1 and 0 on outcome 2, and additionally buying 1−p     1−q1
                                                                                                1
                                                                                                  shares of both outcome 1 at
price q1 and outcome 2 at price 1 − q1 (a riskless position), together yield total bet amounts p1 and p2 on outcomes 1 and 2,
respectively.


                                                               5

(p ⊘ q) · (p∗ − q) < 0. The loss arises because the Kelly criterion is derived by treating the forecast
as the ground truth, and in practice the forecast can be far from it.
Example 2 (Accurate forecaster + highest-margin trade can lose). Consider an event with three
outcomes and let p = (0.61, 0.39, 0.00), q = (0.10, 0.89, 0.01), and p∗ = (0.05, 0.10, 0.85). Under
the quadratic scoring rule, since ∥p∗ − p∥ < ∥p∗ − q∥, the forecaster outperforms the market. If
the forecaster bets only on the first outcome, which has the highest margin, their expected profit is
(1, 0, 0) · (p∗ − q) < 0.

On the other hand, a forecaster can profit even if their prediction underperforms the market:
Example 3 (Inaccurate forecaster can profit). Consider an event with two outcomes and let p =
(0.9, 0.1), q = (0.5, 0.5), and p∗ = (0.6, 0.4). Under the quadratic scoring rule, since ∥p∗ − p∥ >
∥p∗ − q∥, the forecaster underperforms the market. If the forecaster places a bet on the first outcome,
which is a highest-margin outcome, their expected profit is (1, 0) · (p∗ − q) > 0.

This paper explains the seemingly broken link between statistical accuracy and profitability in these
examples. We first define, for every proper scoring rule S, what we call a proper betting strategy
corresponding to S.
Definition 2 (Proper betting strategy). Under a proper scoring rule S with potential function G, the
proper betting strategy for a forecast p and a market price q is the position vector
                                    sG (p, q) := ∇G(p) − ∇G(q).

If the k-th entry of sG (p, q) is negative, the bet is executed by buying a NO k contract at price
1 − qk (we assume no bid-ask spread for now). Since G lives on the simplex, ∇G and hence sG are
determined only up to a multiple of 1; Table 1 fixes this through the stated extension of G off the
simplex. The ambiguity is the constant shift of Definition 3, which is payoff-irrelevant in a frictionless
market.

3.1   Proper betting and its robust profitability

On robust profitability. We now establish a formal link between a good forecast that outperforms
the market and its betting profitability. A fundamental challenge in designing good betting strategies
is that we almost never observe the ground-truth probability p∗ . Even when a forecast p is guaranteed
to have a better score than the market q—in the sense that S(p; p∗ ) ≥ S(q; p∗ ) for some proper
scoring rule S—this can hold for infinitely many possible ground truths p∗ . Thus, a desirable property
of a good betting strategy is robust profitability: in a given market (i.e., for a given ρ), it guarantees
positive profit for any p, p∗ , q satisfying S(p; p∗ ) ≥ S(q; p∗ ). Accordingly, a strategy s(p, q) is
not robustly profitable under S if there exist some p ̸= q and p∗ such that S(p; p∗ ) ≥ S(q; p∗ ) but
s(p, q) has non-positive expected profit under p∗ . Note that “profitability” here is a binary notion: it
concerns only whether positive profit can be guaranteed, not the magnitude of that profit.
Our first main result shows that a robustly profitable betting strategy exists whenever the market’s
liquidity loss is relatively small; in fact, the proper betting strategy sG (p, q) of Definition 2 is one.
Theorem 1 (Robust profitability of proper betting). For any ground truth p∗ , forecast p, market
price q, and strictly proper scoring rule S with potential function G, the expected profit π(s∗ , p∗ ) of
the proper betting strategy s∗ = sG (p, q) admits the following decomposition:
                π(s∗ , p∗ ) = S(p; p∗ ) − S(q; p∗ ) +       DG (q, p)          − Lρ (s∗ ; q) .         (1)
                              ⏞         ⏟⏟       ⏞          ⏞ ⏟⏟ ⏞               ⏞ ⏟⏟ ⏞
                                       score gap          Bregman divergence      liquidity loss


Therefore, if DG (q, p) ≥ Lρ (s∗ ; q)—i.e., the divergence offsets the liquidity loss—then proper
betting ensures positive profit whenever S(p; p∗ ) > S(q; p∗ ), and is robustly profitable if the offset
is strict at every pair (p, q), as in any frictionless market (Lρ = 0, where DG (q, p) > 0 for all
p ̸= q).


                                                    6

Proof. The proof rests on the following profit decomposition lemma, which may be of independent
interest.
Lemma 1 (Profit decomposition). For any realized outcome y, forecast p, market price q, and
scoring rule S(p, y) with potential function G (not necessarily proper; DG is then given by the same
formula as in Section 2 and may be negative), we have
                     sG (p, q) · (1y − q) = S(p, y) − S(q, y) +              DG (q, p)          .      (2)
                     ⏞        ⏟⏟        ⏞   ⏞       ⏟⏟      ⏞                ⏞ ⏟⏟ ⏞
                    idealized profit from outcome y   realized score gap   Bregman divergence


Proof of Lemma 1. By the definition of DG (q, p) (used here for any differentiable G, where it may
be negative),
S(p, y) − S(q, y) = (G(p) − G(q)) + ∇G(p) · (1y − p) − ∇G(q) · (1y − q)
                    = (−∇G(p) · (q − p) − DG (q, p)) + ∇G(p) · (1y − p) − ∇G(q) · (1y − q)
                    = (∇G(p) − ∇G(q)) · (1y − q) − DG (q, p)
                    = sG (p, q) · (1y − q) − DG (q, p).



Taking the expectation of Eq. (2) over y ∼ p∗ yields the (frictionless) expected profit of the proper
bet,
                sG (p, q) · (p∗ − q) = S(p; p∗ ) − S(q; p∗ ) + DG (q, p) .
                                         ⏞        ⏟⏟          ⏞       ⏞ ⏟⏟ ⏞
                                                        score gap            Bregman divergence


The term sG (p, q) · (p∗ − q) is not yet the expected profit π(s∗ , p∗ ): it prices all sG (p, q) contract
                                                                                                ∫︁ 1
shares at the market price q and so ignores slippage. The third term in Eq. (1), Lρ (s; q) = 0 ρ(ts) ·
s dt − s · q, accounts exactly for this gap, which proves the theorem.

Like the profit decomposition of Lemma 1, Theorem 1 also holds “pointwise” for each realized
outcome y ∼ p∗ : this is the special case p∗ = 1y . These pointwise equalities allow us to generalize
the guarantee of proper betting to empirical scores, as discussed in Section 3.3.3.
Remark 2. The key insight of Theorem 1 is that sG (p, q) := ∇G(p) − ∇G(q) is the “proper”
strategy to use, and that its profit admits a clean characterization. The decomposition of Lemma 1
formalizes a natural intuition: accuracy alone (a large score gap) does not make a forecast profitable;
it must also differ enough from the market while staying accurate enough. Conversely, positive profit
does not imply accuracy: it can be attributed entirely to the Bregman bonus. This also explains the
paradox in Example 3: when a forecaster’s prediction is far from the market price q, a large Bregman
divergence can outweigh a negative score gap. The divergence is not free money for disagreeing,
however: if the market price is in fact correct (p∗ = q), the score gap equals exactly −DG (q, p)
and expected profit is −Lρ (s∗ ; q) ≤ 0 under every proper rule. Divergence-driven profit is therefore
compensation for contrarian risk that is earned only when the forecaster lands on the correct side of
the market price—a real but weaker form of skill than outperforming the market under S. Note also
that the condition DG (q, p) ≥ Lρ (s∗ ; q) involves no ground truth, and a sufficiently small rescaling
α · s∗ satisfies the corresponding condition αDG (q, p) ≥ Lρ (α · s∗ ; q) in any market whose price
impact vanishes for small orders (Remark 7).
Remark 3 (Beyond the simplex). The decomposition of Theorem 1 (Lemma            ∑︁K1, which needs no
convexity) holds even when q ∈    / ∆K . As an application, suppose Q := k=1 qk < 1, so that
there is a trivial arbitrage: buying s = 1 costs Q (< 1) and returns 1 deterministically (assuming
little liquidity loss). The decomposition captures this situation as a special case. Choosing G(q) =
 ∑︁K                                      ∑︁K
( k=1 qk )2 , the proper bet is sG = 2[ k=1 (pk − qk )] · 1, which yields the deterministic profit
2(1 − Q)2 for any p∗ . One can further verify that both the Bregman divergence and the score gap
equal (1 − Q)2 , summing to the 2(1 − Q)2 profit.


                                                         7

3.2   Proper betting is (essentially) the only robustly profitable strategy

Theorem 1 establishes the robust profitability of proper betting in a market with low liquidity loss.
Our second main result shows that it is essentially the only robustly profitable strategy. The qualifier
“essentially” rules out trivial transformations, such as rescaling the strategy (i.e., λsG (p, q), λ > 0)
or adding a constant shift (i.e., sG (p, q) + λ1), which do not change whether a strategy is profitable.
Definition 3 (Essentially different betting). Let ŝ := P s/∥P s∥ be the normalized direction of a
strategy s(p, q), with P the orthogonal projection onto 1⊥ ; ŝ is invariant under s → λs (λ > 0)
and s → s + µ1, and undefined if P s = 0. Strategies s, s′ are essentially the same if, for every
interior q ∈ int(∆K ) and every sequence pt → q (pt ̸= q), both directions are eventually defined
and ŝ(pt , q) − ŝ′ (pt , q) → 0; otherwise they are essentially different.

Rescaling and constant shifting should not lead to an essentially different betting strategy: rescaling
only changes bet sizes proportionally, and the all-ones bet 1 costs 1 · q = 1 and pays off 1 deter-
ministically. The only non-trivial requirement for essentially different betting strategies is that their
normalized directions (Definition 3) differ non-negligibly (i.e., at least ϵ difference, infinitely often)
for some sequence of forecasts {pt }∞ t=1 converging to q. This requirement is natural, and also neces-
sary, because otherwise two robustly profitable betting strategies could differ only superficially. For
instance, given any robustly profitable strategy, e.g., our proper betting sG (p, q), one can construct
s(p, q) = sG (p, q) + ϵ e1 simply by additionally buying an ϵ amount of the first contract for some ϵ
smaller than the profit of sG (p, q), which is at least the Bregman divergence DG (q, p) as we will
show. This negligible modification can be done even for infinitely many pairs of p, q as long as they
are all separated by at least a constant distance. Thus the real test of difference is in the limit p → q,
and Definition 3 captures exactly this: two strategies s, s′ are essentially different if the difference of
their normalized directions, ŝ(pt , q) − ŝ′ (pt , q), does not converge to 0—at least for some market
price q and some sequence of forecasts {pt }∞    t=1 converging to q.

We now state our second main theorem.
Theorem 2 (Essential uniqueness of proper betting). Any robustly profitable betting strategy is
essentially the same as the proper betting sG (p, q). Formally, for any strictly proper scoring rule
S and any betting strategy s(p, q) that is essentially different from sG (p, q), there exist p, p∗ , q
such that S(p; p∗ ) > S(q; p∗ ) but the expected profit of s(p, q) is non-positive, and negative unless
s(p, q) ∈ R · 1 (a riskless position). This holds even for frictionless markets, i.e., Lρ = 0.

Theorem 2 is a statement about the strategy map (p, q) ↦→ s(p, q), not about a position at one fixed
pair: at any fixed (p, q), every position close enough in direction to sG profits under all favorable
p∗ (Section B.1), so no pointwise uniqueness can hold. The limit p → q enters only through the
definition of when two strategies count as distinct; the uniqueness itself is global, i.e., proper betting
is unique up to rescaling and payoff-irrelevant shifts among strategies that guarantee profit for all
ground truths under which the forecaster outperforms. (“Essentially the same” is an asymptotic
equivalence of directions, broader than exact rescaling or shifting; the theorem asserts uniqueness,
not that every strategy essentially the same as sG is robustly profitable.)

Proof sketch of Theorem 2. Frictionless markets suffice, since lower cost preserves robust profitabil-
ity. By Lemma 1, the ground truths under which p performs at least as well as q form the cap
F (p, q) = {p∗ ∈ ∆K : sG (p, q) · (p∗ − q) ≥ DG (q, p)} of a half-space whose boundary lies at
distance DG (q, p)/∥P sG (p, q)∥ ≤ ∥p − q∥ from q. As p → q, the cap fills the half of a fixed
neighborhood of q on which sG · (p∗ − q) > 0, so a strategy that profits on the whole cap must point,
up to an angle that vanishes linearly in ∥p − q∥, along sG (Section B.1).

The binary case K = 2 gives a simple illustration of Theorem 2. Rescaling via s → λs and constant
shifting via s → s + λ1 do not change the robust profitability of a betting strategy
                                                                                  √    s. Hence
                                                                                          √     any
betting strategy
        √        s, normalized to have
                                    √        = 1 and s · 1 = 0, is√either s+ = (1/ 2, −1/ 2)⊤ (i.e.,
                                       ||s|| √
buying 2 of YES) or s− = (−1/ 2, 1/ 2)⊤ (i.e., buying 2 of NO). If a betting strategy s is


                                                    8

essentially different from proper betting sG , then there exist q and a sequence {pt }∞   t=1 converging to
q such that the normalized s(pt , q), sG (pt , q) satisfy ||s(pt , q) − sG (pt , q)|| ≥ ϵ for some constant
ϵ. This implies that s(pt , q), sG (pt , q) must equal s+ , s− respectively. Therefore, if sG (pt , q) is
profitable, the opposite trade s(pt , q) cannot be profitable, as the theorem states. While the case
K = 2 is easy to see, the case K > 2 is much less trivial, since there are infinitely many normalized
betting strategies; the formal proof in Section B.1 leverages the geometry of the normalized strategy
space.

3.3     Implications and real market considerations

3.3.1    A new characterization of proper scoring rules via betting profitability
A keen reader might observe that the proper betting strategy sG (p, q) is well-defined for any G, not
only those G that are convex and correspond to proper scoring rules. Is properness of the scoring rule
necessary to guarantee the robust profitability of sG (p, q)? Our next proposition shows that strict
properness of the scoring rule is indeed necessary, in a strong sense: if p, q are compared by some
scoring rule S satisfying S(p; p∗ ) ≥ S(q; p∗ ), the strict properness of S is necessary to guarantee
the existence of a robustly profitable betting strategy (and when it exists, proper betting is one such
strategy).
Proposition 2 (Equivalence between score properness and robust profitability). A scoring rule
S(p, y) is strictly proper if and only if there exists a betting strategy s(p, q) that guarantees positive
profit in a frictionless market (i.e., Lρ = 0) for any p∗ and p ̸= q satisfying S(p; p∗ ) ≥ S(q; p∗ ).

Proposition 2, proved in Section B.2, thus yields a new characterization of strictly proper scoring rules
as precisely those rules that yield a robustly profitable betting strategy when a forecast p outperforms
the market q under the scoring rule.

3.3.2    Proper betting is a strict generalization of canonical betting in AMMs
Our results so far apply to any prediction market. Here we show what the proper betting strategy
corresponds to in the special case of automated market makers (AMMs) and show that it is a strict
generalization of the canonical betting strategy in AMMs.
An AMM is governed by a convex cost function C(x) (strictly convex on 1⊥ : every C with
∇C ∈ ∆K is affine along 1, so (∇C)−1 is defined up to a payoff-irrelevant multiple of 1) such that
the current market price q ∈ ∆K and the net number of shares of each contract x ∈ RK always
satisfy ∇C(x) = q [Hanson, 2007, Chen and Pennock, 2007]. A key property of AMMs is that a
forecaster with belief p maximizes their expected profit by purchasing the shares sq→p that move
the market price from q to p, i.e., ∇C(x + sq→p ) = p (see Section A for more details). This
canonical betting strategy in AMMs coincides with the proper betting strategy of Definition 2 under
the corresponding market scoring rule, as formally stated below.
Fact 1. In automated market makers, we have sq→p = sG (p, q).

To see this, recall that the convex conjugate of the cost function C(x) of an AMM, G(p) =
supx∈RK {p · x − C(x)}, is precisely the convex potential that induces the market scoring rule
S(p, y) = G(p) + ∇G(p) · (1y − p). A basic fact about convex conjugates is that the inverse
of the gradient map ∇G : ∆K → RK is precisely the function ∇C(x). Observing x + sq→p =
(∇C)−1 (p), we have the betting strategy
      sq→p = x + sq→p − x = (∇C)−1 (p) − (∇C)−1 (q) = ∇G(p) − ∇G(q) = sG (p, q).                       (3)

A standard result for AMMs is that the profit π(p, q) for moving the market from current price q
to new price p is S(p; p∗ ) − S(q; p∗ ) for ground truth distribution p∗ [Hanson, 2007], which is
exactly the first term in the decomposition of Theorem 1. This is no coincidence: in any AMM, the
divergence term and the liquidity loss term in Theorem 1 cancel exactly, as stated below (proved in
Section B.3).


                                                    9

Corollary 1 (Instantiation of Theorem 1 in AMMs). Consider any AMM governed by a cost function
C(x) (strictly convex on 1⊥ ) and let S denote its corresponding market scoring rule determined by
C’s convex conjugate G(p). Then we have DG (q, p) = Lρ (s∗ ; q) for the proper betting strategy
s∗ = ∇G(p) − ∇G(q). Hence the profit of s∗ is S(p; p∗ ) − S(q; p∗ ).
Remark 4 (Additional justification for the canonical betting strategy sq→p ). The foundational result
of Hanson [2003, 2007] already implies that the betting strategy sq→p (= sG (p, q)) that moves
the market price from q to p in AMMs is robustly profitable in the sense that it guarantees positive
profit whenever the forecast p beats the market under the ground truth p∗ . Theorem 2 adds a further
justification: this is essentially the only robustly profitable strategy.

3.3.3   Extension to empirical scores
In practice the ground truth p∗ is unobservable, so a forecaster’s expected advantage over the market
on a single event can never be verified. What can be verified is the advantage in empirical scores.
A practical question is thus whether proper betting can convert an empirical score advantage into
realized profit. The answer is yes, because Theorem 1 also holds for each realized outcome y and can
then be averaged over a sequence of outcome realizations.
Suppose we only see realized outcomes y1 , . . . , yn across a sequence of n events with predictions
p1 , . . . , pn and market prices q1 , . . . , qn . Let the empirical forecast and market scores be
                                1 ∑︂                                    1 ∑︂
                        ŜF :=           S(pi , yi ) and ŜM :=               S(qi , yi ).
                                n i                                     n i
Theorem 1 extends from a single event to the following empirical version.
Corollary 2 (Empirical version of Theorem 1). The sequential proper bet si := sG (pi , qi ) on a
realized sequence of outcomes y1 , . . . , yn yields the following realized average profit (net of liquidity
loss):
       n                                                           n                     n
   1 ∑︂                                                         1 ∑︂                  1 ∑︂
          [si · (1yi − qi ) − Lρ (si ; qi )] = ŜF − ŜM +            DG (qi , pi ) −       Lρ (si ; qi ).
   n i=1                                                        n i=1                 n i=1


                     ∑︁nbetting has positive profit if the gap ŜF − ŜM of empirical
Hence sequential proper                                                              ∑︁scores
                                                                                       n
                                                                                              and the
average divergence n1 i=1 DG (qi , pi ) together offset the average liquidity loss n1 i=1 Lρ (si ; qi ).
In Section 4, we observe a few forecasting agents that profit from their divergence from the market
despite below-market accuracy.
Remark 5 (Bet sizes should vary across events). A natural intuition is that a forecaster whose
accuracy is measured with equal weight across events should place equal bets on these events.
Corollary 2 says otherwise: the correct bet sizes are proportional to si = ∇G(pi ) − ∇G(qi ), with
larger bets on events where the forecaster’s prediction deviates more from the market. Corollary 2 is a
realized (pathwise) statement: on any outcome sequence with ŜF > ŜM , the realized return exceeds
the average Bregman divergence minus the average liquidity loss. The common proportionality
constant is a free risk knob: scaling all positions by c ∈ (0, 1] scales idealized profit linearly and its
variance quadratically without changing its sign, and Remark 8 turns the expected guarantee into
a high-probability bound on realized return. Choosing the constant optimally depends on liquidity,
budget, risk tolerance, and execution constraints, which we leave to future work.

3.3.4   Extension to nonzero bid-ask spreads and correlated market outcomes
In real prediction markets, low liquidity and platform transaction fees create a positive gap between
the lowest price at which someone will sell and the highest price at which someone will buy. For
the k-th outcome of an event, a real market has qk+ + qk− ≥ 1, where qk+ is the ask price of the
YES k contract and qk− the ask price of the NO k contract (buying NO k is how outcome k is sold).
Theorem 1 does not apply directly here: when the k-th entry of the proper bet ∇G(p) − ∇G(q) is
negative, its execution requires buying NO k at price 1 − qk+ , which is impossible because the price
of NO k is qk− (> 1 − qk+ ).


                                                    10

The key idea to extend Theorem 1 to such real-world settings with qk+ + qk− > 1 is to decompose
each outcome k ∈ [K] into two binary events, YES k and NO k, with prices qk+ and qk− , respectively.
One can show that proper betting buys YES k contracts when pk > qk+ , buys NO k contracts when
pk < 1 − qk− , and does not act when 1 − qk− ≤ pk ≤ qk+ . The reduction also extends to cases where
the K outcomes are not disjoint. For instance, a popular prediction-market event concerns the Bitcoin
price, with outcomes such as “price at least $7K”, “price at least $8K”, and so on. In such cases, we
treat each outcome as a separate binary market. Full details of the reductions are in Section C.2.

3.3.5     Extension to sequential betting
Events in prediction markets often take days or weeks to resolve, and during that time both the fore-
caster’s prediction pt and the market price qt evolve as new information arrives. Section C.3 extends
Theorem 1 to this dynamic setting via two strategies: a fundamental-driven strategy that executes
the proper bet sG (pt , qt ) at each round and holds positions to resolution, and a momentum-driven
strategy that maintains sG (pt , qt ) as a rebalanced position. Both inherit the profit decomposition
of Theorem 1 summed across rounds, and the comparison reveals what each strategy needs for its
performance guarantee: a per-round accuracy edge against the unobservable ground truth p∗ (funda-
mental), versus a per-round accuracy edge against the next-step market price qt+1 (momentum)—an
operationally observable condition. The rebalancing rules of our live agent (Section 4.3) are empirical
choices; we give no formal risk-control guarantee for them.

4     Experiments

Testing betting strategies requires data that pairs forecasts with contemporaneous market prices
and realized outcomes. Such data is hard to collect from human forecasters at scale. Recent AI
forecasting benchmarks built on real-money prediction markets, such as Prophet Arena [Yang et al.,
2025], provide a scalable alternative. We therefore use AI forecasts on thousands of archived markets
to evaluate how different betting strategies translate predictive accuracy into realized returns. The
evaluation has two stages: an offline study on the historical benchmark, where we simulate each
market under zero price impact, and a live pilot test in real prediction markets, which exposes our
strategy to the full set of real-market frictions.

4.1     How good are proper betting strategies?

We use forecasts from 18 frontier models, each with predictions on at least 600 resolved Kalshi and
Polymarket events (up to about 3,900 events for the most heavily covered models), for a total of
94,453 forecasts4 collected in collaboration with Sooth Labs. The events span domains such as sports,
politics, economics, and crypto. Letters appended to model names denote distinct prompt variants of
the same underlying model.5 Each record contains a forecast, the contemporaneous market price,
and the realized outcome (YES/NO). For each model and betting strategy, we apply the strategy
to historical pairs of forecasts and market (bid and ask) prices, simulate the resulting trades, and
compute the realized return after market resolution. This lets us compare proper betting strategies
directly against standard heuristic baselines. Provenance. This dataset was added after peer review. It
was collected by Sooth Labs’ production forecasting pipeline, independently of the Prophet Arena
data used in the submitted version (whose tables, with event-clustered intervals, are in Section E.1),
and is described in Section E.5. Two cuts of these data exist. Tables 2 and 3 (and their full versions in
Sections D.2 and D.3) use the per-lane conditioned cut released during review, with 29,713 events
across the 18 models; Section E.5 repeats the analysis on the unconditioned full set (30,889 events),
in which no event or forecast is removed on the basis of its score or return. The two differ in a
small share of events, but the difference matters: under the full set no model has a significantly
positive score gap, while proper betting remains significantly profitable for several models through
    4 Many forecasts may be made per event at different times.
    5 Full betting data is released here. At the time of writing the site serves the conditioned cut used in this section; the

unconditioned full set of Section E.5 is not yet posted there.


                                                                 11

Table 2: Pairwise comparison of the Proper Betting (Brier) strategy against each of the five baseline
heuristics for selected top forecasting agents, with each column after ∆S reporting the difference in
ROI (%) between Proper Betting and the corresponding heuristic. Confidence intervals are paired,
event-clustered 95% bootstrap intervals; bold marks differences whose∑︁       CI excludes zero. ∆S is in
Brier units, unlike in Table 3. ROI is realized profit over total cost staked, i |wi | qi , with wi in shares
of the traded contract and qi its price (Section D.2). Kelly compounds one bankroll; Kelly-Alike is
its fresh-budget analogue. Kelly entries reflect uncapped leverage: per-outcome Kelly fractions are
summed within an event without a joint budget constraint, so the stake on an event can exceed the
bankroll (on the submitted Prophet Arena data, up to 34× on one event; Sections D.2 and E.1).
Model                          ∆S                  − Max (Mkt)          − Max (Grp)         − Inv-Margin         − Kelly-Alike               − Kelly

Gemini 3.1 Pro (B)   +0.0076 [+0.0014, +0.0136] +30.3 [+20.7, +39.9] +30.1 [+15.5, +42.9] +39.2 [+27.7, +50.6] +24.3 [+16.1, +32.8]   +138.9 [+127.3, +150.4]
Claude Fable 5       +0.0039 [+0.0008, +0.0073] +26.8 [+15.3, +40.0] +48.3 [+34.2, +63.1] +33.6 [+20.0, +48.9] +16.8 [+7.3, +27.4] +129.0 [−1.3 × 109 , +141.8]
GPT-5.6 Sol          +0.0033 [+0.0003, +0.0067] +22.4 [+12.2, +35.4] +39.9 [+24.3, +55.7] +28.5 [+15.7, +43.7] +15.7 [+6.0, +27.1] −1220.4 [−2.2 × 108 , +122.5]
GPT-5.5 (B)          −0.0059 [−0.0129, +0.0009] +13.0 [−1.2, +29.3] +20.3 [−0.7, +41.1] +18.6 [+0.1, +38.9]     +8.6 [−2.7, +21.4]     +116.8 [+99.8, +136.0]
GPT-5.5 (C)          −0.0056 [−0.0101, −0.0012] +8.8 [−1.5, +18.7]   +3.6 [−28.4, +27.3]   +7.0 [−5.5, +19.4]   +2.0 [−6.3, +10.0]     +107.3 [+94.9, +119.2]




the divergence term alone. The tables below should be read together with Section E.5. The per-lane
selection rule behind the conditioned cut was not recorded when that cut was released, so it cannot
be restated here; Section E.5, which uses every forecast, is therefore the reference analysis, and the
conditioned-cut tables are kept because they are what the reviewers saw.
Specifically, a betting strategy determines a set of weights—how to allocate a fixed budget, and
in which direction—over a collection of prediction markets with forecasts and market prices. We
implement the three proper betting strategies of Table 1. We also consider several baseline strategies
derived from intuitive heuristics: (i) Max-Margin, which concentrates capital on the largest disagree-
ments with the market, either across all markets or by selecting the single largest-margin bet per
event group; (ii) Inverse-Margin, which down-weights large disagreements under the assumption
that extreme deviations are less reliable; (iii) Kelly-Alike, which scales exposure according to Kelly-
style edge-to-odds ratios; and (iv) the Kelly Criterion [Kelly, 1956], which maximizes asymptotic
log-wealth growth. Kelly compounds a single bankroll across bets, whereas all other strategies,
including its de-compounded analogue Kelly-Alike, are evaluated on a fresh unit budget; Kelly-Alike
is therefore the like-for-like comparison.6 Section D.2 gives the formal setup and implementation
details of the betting strategies.
Table 2 shows why proper betting strategies warrant study: heuristic allocations fail to yield consis-
tently positive returns, and for stronger models, Brier-weighted allocation is the only strategy that
reliably produces positive ROI. Inverse-Margin limits the downside for weaker models by concentrat-
ing capital on near-market (i.e., minimal-risk) bets, but by design it also limits the opportunity for
meaningful upside. More generally, these failures of heuristic betting strategies show that predictive
accuracy alone is insufficient to create profit. How probabilities are translated into position sizes
is a key determinant of returns, which motivates the study of proper betting strategies. Section D.2
reports the results for all evaluated models.

4.2      How to choose proper betting strategies for different forecaster personas?

Score gap vs. divergence. Table 3 empirically illustrates the decomposition in Lemma 1. We report
the proper score gap and divergence terms summed across bets and normalized by total spend, which
matches the per-bet decomposition of Lemma 1 exactly, in ROI units. Log and Sph denote the
per-contract log and spherical rules that our executable, buys-only implementation uses on separate
YES/NO books (Section D.2); their score gaps are measured under the induced per-contract scores
and coincide with the standard (netted) log and spherical rules only at zero spread. The table shows
that proper betting strategies trade off accuracy against divergence. Profitability depends not only on
    6 In empirical tests, we find that the Kelly criterion performs particularly poorly, for two reasons. It is highly sensitive to

miscalibrated probabilities, which makes it unstable under model error, and its per-outcome fractions are summed without a
joint budget cap, so its stakes can exceed the bankroll (Section D.2).


                                                                               12

Table 3: ROI decomposition on the expanded dataset, where ROI = ∆S + D for each model and
proper scoring rule. Bold denotes significantly positive score gaps (95% CI above zero), and bold
italic denotes
        ∑︁     significantly positive ROI. All terms are summed over bets and divided by total cost
staked i |wi |qi ; Log/Sph are the per-contract rules of Section D.2. ∆S, D, and ROI are computed
separately, so the identity is checked rather than imposed.
Model                        Brier ∆S                Brier D            Brier ROI             Log ∆S                  Log D               Log ROI               Sph ∆S                 Sph D              Sph ROI Events
Gemini 3.1 Pro (B)   +11.7 [+2.4, +21.1]   +27.2 [+22.7, +32.1] +38.9 [+27.4, +50.9] +7.5 [+0.8, +14.0]    +20.9 [+18.2, +23.8] +28.4 [+20.4, +36.2]   +11.3 [+3.5, +19.5] +21.9 [+18.3, +25.8] +33.2 [+23.9, +42.9]   1113
Claude Fable 5       +12.3 [+3.2, +22.0]   +16.7 [+11.8, +22.2] +29.0 [+16.7, +42.7] +8.6 [+1.3, +15.6]     +12.9 [+9.8, +16.5] +21.5 [+12.2, +30.6]   +10.2 [+1.4, +18.6] +11.9 [+8.5, +15.9] +22.1 [+11.6, +33.0]    1140
GPT-5.6 Sol          +10.9 [+1.0, +21.7]   +15.9 [+12.1, +21.9] +26.7 [+14.4, +41.4] +10.7 [+3.0, +18.5]   +12.6 [+10.1, +16.1] +23.3 [+14.5, +32.4]   +12.1 [+3.2, +21.4] +11.4 [+8.5, +15.7] +23.5 [+13.0, +35.8]     866
GPT-5.5 (B)          −15.4 [−29.6, −0.4]   +32.2 [+25.8, +39.5] +16.8 [+2.3, +33.3] −9.5 [−20.7, +0.5]     +21.2 [+17.9, +24.9] +11.7 [+0.3, +22.2]    −11.5 [−23.0, −0.7] +24.4 [+19.4, +30.1] +12.9 [+0.9, +25.0]     842
GPT-5.5 (C)          −15.6 [−26.3, −5.6]   +22.9 [+18.6, +27.3]   +7.3 [−3.3, +17.3] −13.1 [−21.4, −5.5]   +18.4 [+15.2, +21.6]   +5.2 [−3.8, +13.9]   −14.6 [−23.4, −6.2] +16.5 [+13.4, +20.1]   +1.9 [−6.6, +10.7]    979




the score gap (∆S), but also on the divergence term (D), so models with worse accuracy can still
achieve higher ROI if they generate sufficiently large divergence. For example, under the Log rule,
Gemini 3.1 Pro (B) achieves higher ROI than GPT-5.6 Sol despite a worse score gap. Moreover,
a model’s score under a given scoring rule does not by itself determine which rule yields the best
returns, since divergence is rule-dependent. For instance, for GPT-5.5 (B), Brier yields a worse score
gap than Log (−15.4 vs. −9.5) but a higher ROI (+16.8% vs. +11.7%), driven by a substantially
larger divergence term (32.2 vs. 21.2). GPT-5.5 (B) is the clearest divergence-driven case: its ROI is
significantly positive under all three rules although its score gap is negative (significantly so under
Brier and Sph). As Theorem 1 permits, such profit is compensation for contrarian risk on the correct
side of the market (Section 3), not evidence of superior accuracy. Identifying the most profitable
models and betting strategies is therefore nontrivial: profitability depends not only on accuracy
but also on how each strategy factors in disagreement with the market. Section D.3 reports the
decomposition results for all models.

Forecaster personas. As seen in Table 3, different scoring rules yield materially different returns. To
identify when each rule is preferable, we construct a controlled experiment using four synthetic model
“personas” that all achieve the same Brier score on the same set of real prediction markets, but differ
in how their predictions deviate from market prices. We focus on the margin range |p − q| ∈ [0, 0.5],
because higher-margin forecasts are too sparse in empirical models to support reliable or broadly
applicable analysis. Such high-margin bets are rare but can occasionally be correct and highly
profitable; we examine them in Section D.8. We run the experiment in two regimes, one where the
model beats the market and one where it loses, to examine how accuracy interacts with the choice of
proper betting strategy.

Persona design and motivation. We use 27,516 markets across 3,511 questions collected from
the Prophet Arena pipeline between August 1, 2025 and April 15, 2026. Models differ in how
aggressively they deviate from market prices, and in whether those deviations tend to pay off. To
capture this variation, we construct personas defined by two features: (i) the proportion of small-
margin bets (i.e., |p − q| ≤ 0.15), and (ii) the accuracy drop-off across margins, measured by the
slope of the directional win rate (the fraction of bets whose chosen side matches the realized outcome)
as a function of margin size |p − q|. Both regimes are calibrated to a fixed quadratic-score gap of
±0.05 relative to the market. Section D.4 details how the synthetic forecasts are generated.
We define four personas spanning representative combinations of these dimensions, as shown in
Figure 1. Conservative models concentrate most forecasts in the small-margin region and exhibit
flat accuracy across margins. Aggressive models place fewer small-margin bets, with accuracy
remaining flat across margins. Dispersed models spread bets broadly across margin sizes and show a
gradual decline in win rate as the margin increases. Brittle models have a large share of small-margin
forecasts but a sharply declining win rate as the margin increases. Section D.4 gives further details.
We evaluate each persona under two regimes: Regime A, where the model outperforms the market
and all strategies yield positive ROI, and Regime B, where it underperforms and all strategies incur
losses. A symmetric ±0.05 quadratic score gap (market quadratic score 0.839) isolates the effect of
persona and strategy while holding average accuracy constant.


                                                                                                           13

                                                                                                          Conservative                                                      Aggressive
                                                                                                                                 0.8                                                               0.8
                                                                                           0.3                                                               0.3
                           High Accuracy                                                                                         0.7                                                               0.7
                            Consistency




                                                                               Bet share




                                                                                                                                                 Bet share
                                                                                                                                     Win rate




                                                                                                                                                                                                       Win rate
                                                                                           0.2                                   0.6                         0.2                                   0.6
                                                                                                                                 0.5                                                               0.5
                                                                                           0.1                                                               0.1
                                                                                                                                 0.4                                                               0.4
                    Aggressive    Conservative
                                                                                           0.0                                                               0.0
                                                                                              0.0   0.1    0.2 0.3       0.4   0.5                              0.0   0.1    0.2 0.3       0.4   0.5
                                                                                                           Margin size                                                       Margin size
  Low Proportion                                 High Proportion                                             Brittle                                                        Dispersed
Small-Margin Bets                                Small-Margin Bets                                                               0.8                                                               0.8
                                                                                           0.3                                                               0.3
                                                                                                                                 0.7                                                               0.7




                                                                               Bet share




                                                                                                                                                 Bet share
                                                                                                                                     Win rate




                                                                                                                                                                                                       Win rate
                    Dispersed         Brittle                                              0.2                                   0.6                         0.2                                   0.6
                                                                                                                                 0.5                                                               0.5
                                                                                           0.1                                                               0.1
                                                                                                                                 0.4                                                               0.4

                           Low Accuracy                                                    0.0                                                               0.0
                                                                                              0.0   0.1    0.2 0.3       0.4   0.5                              0.0   0.1    0.2 0.3       0.4   0.5
                            Consistency                                                                    Margin size                                                       Margin size


(a) Taxonomy of LLM forecasting personas by                                    (b) Each panel shows a persona’s margin distri-
proportion of forecasts at small margins and                                   bution (gray, left axis) and win rate at different
accuracy consistency across margins.                                           margins (color, right axis).

            Figure 1: Schematics for synthetic forecasting personas and their prediction profiles.


Table 4: Simulated persona ROI (%) under proper betting strategies (Log and Sph are the per-contract
rules). S-M Share denotes the share of forecasts with a small margin, |p − q| ≤ 0.15. Consistency is
the OLS slope of per-bet directional win rate against margin size.

                                                                     Regime A (Outperforms) Regime B (Underperforms)
        Persona              S-M Share Consistency Brier                     Log                      Sph                Brier                  Log                           Sph
        Conservative               0.85               0.0            +48.8   +46.2                  +44.8                −76.8                  −71.5                       −82.7
        Aggressive                 0.58               0.0            +37.7   +37.4                  +31.3                −38.8                  −30.1                       −46.9
        Dispersed                  0.68              −0.2            +44.3   +42.5                  +38.6                −30.4                  −20.7                       −38.1
        Brittle                    0.77              −0.6            +45.4   +43.8                  +41.0                −60.2                  −52.2                       −67.9




As shown in Table 4, Brier is optimal in Regime A for all personas, while Log is optimal in Regime
B. In Regime A, the positive Brier gap implies that expected returns are positive across margin bins,
so linear scaling in |p − q| is optimal. In Regime B, losses are dominated by high-margin errors,
which makes the sublinear weighting of the per-contract Log rule preferable because it attenuates
exposure to large, costly mistakes. The netted standard log bet, logit(p) − logit(q), instead grows
superlinearly, so this conclusion is specific to the per-contract rule. This effect is most pronounced for
Conservative personas, which must incur a high error rate on small-margin bets to sustain a negative
Brier gap, leading to broad losses. Additional analysis and weighting visualizations are provided in
Section D.5.

Mapping real models to personas. To map synthetic personas to real model behavior, we evaluate
each model along the two defining dimensions: the share of small-margin forecasts and accuracy
consistency. Because these patterns emerge reliably only at scale, we evaluate each model on its
full event history rather than on the standardized subset of events. Figure 2 summarizes the results:
Figure 2a shows each model’s share of small-margin forecasts, and Figure 2b shows win rate as a
function of margin size. Section D.6 classifies all evaluated models and gives additional analysis.
Along the margin dimension, models separate cleanly into the three persona groups: Brittle models
concentrate most bets at small margins, Dispersed models spread forecasts more broadly across
margins, and Conservative models place nearly all bets at small margins. Figure 2b further confirms
the taxonomy along the accuracy-consistency dimension: Brittle models exhibit a steep decline in
win rate as margins increase, Dispersed models decline more gradually, and Conservative models
remain roughly flat across margins. Taken together, these results show that personas provide a simple
way to summarize how model behavior translates into returns. This abstraction lets us reason about
profitability and select or adapt betting strategies based on these behavioral patterns.


                                                                        14

                                                                     70
 Model          S-M Share    ∆S       ROI
                                                                     60           Dispersed ( = 3.6)
 GPT-5.2 (B)      0.82      −0.044    −4.4    (L)
 Grok 4.1         0.80      −0.053    −9.1    (L)                    50                                                         Conservative ( = 0.0)




                                                      Win rate (%)
 Brittle          0.80      −0.054    −8.6    (L)                    40

 LLaMA 4          0.67      −0.115    −4.9    (L)                    30
 DeepSeek R1      0.59      −0.140    −5.4    (L)                    20                                                    Brittle ( = 6.8)
                                                                                Brittle
 Dispersed        0.64      −0.120    −7.2    (L)                               Dispersed
                                                                     10         Conservative
                                                                                Profitable bin
 Gemini 3         0.94      +0.002    +14.2   (B)                               Unprofitable bin
                                                                     0
 Claude Opus      0.89      +0.000∗   +17.5   (B)                         0.0             0.1          0.2          0.3          0.4             0.5
                                                                                                       Margin size |p q|
 Conservative     0.91      +0.001    +15.8   (B)
                                                       (b) Binned per-bet win rate vs. margin |p − q|. Each
(a) Persona classification across models. ROI re-      dot has area proportional to the profit of its persona.
ported is under the best proper scoring rule: Log      Dashed lines are OLS fits where β denotes the slope
(L) or Brier (B). ∗ denotes a positive ∆S rounded      (in percentage points of win rate per margin bin). Over-
to +0.000.                                             lapping points are jittered horizontally for clarity.

                              Figure 2: Mapping real models to personas.



4.3   A live pilot test under active portfolio management

We further evaluate proper betting in a live portfolio setting using the momentum-driven strategy
described in Section 3.3 (details in Section C.3). Our goal here is not to establish statistically reliable
trading alpha or optimal risk-adjusted performance, which our resource and legal constraints rule
out. Instead, we go beyond pure simulation to test whether proper betting can survive live execution,
which, unlike the backtests above, must contend with bid-ask spreads, limited liquidity, slippage, and
discrete tick sizes. As a result, even accurate forecasts may not translate cleanly into realized returns,
since trades must be executed at available prices rather than idealized market probabilities.
We deploy Gemini 3 using the Brier-derived betting strategy on Kalshi events for 45 calendar days
(March 24–May 7, 2026), trading on 26 of them, with an initial budget of $200. Operating on a fixed
two-hour cadence, the agent evaluates all open markets satisfying an ex-ante eligibility filter that
excludes contracts with ambiguous resolution criteria and settings known to impair LLM forecasting
performance (see Section D.7.2). Figure 3 shows summary statistics and cumulative ROI; the full
trading history, which logs the agent’s performance over the trading period, is documented here. Over
the trading period, the agent executed 236 orders across 129 markets and ended the window with
a net profit of $160.67 on $200 (ROI +80.33%). This headline figure carries wide uncertainty. Of
the profit, +$56.32 (+28.2%) was realized on settled or closed markets; the remaining 65% was
the marked value of 31 positions still open at the end of the window. The three most profitable
markets account for 54% of gross profit, and removing them flips the sign of the net P&L, while a
symmetric trim of the three best and three worst markets leaves +24.2%.
                                                                     √         The annualized Sharpe
ratio over the 44 daily returns is 4.22 (calendar-day convention, 365, used throughout), but its
95% block-bootstrap interval [−0.89, +7.69] includes zero; the maximum drawdown was 15.7%
($31.47). The win rate of 50.9% counts all unresolved positions as losses; among markets resolved
by the end of the window it is 67.4%. (The export’s own summary tallies 56 winning and 35 losing
settled markets, 61.5%, with 32 still open.) We report the Sharpe ratio only for the live test, whose
daily returns form a continuous time series; offline, events resolve independently and most models
lose money, so a Sharpe ratio would be uninformative. All orders were limit orders at the ask, so
slippage beyond the quote was zero by construction. Thin depth showed up instead as unfilled size
(236 of 396 requested trades filled completely), which bounds position size rather than per-trade
edge. Fees were $26.31 against $160.67 of net profit. The 160 orders that did not fill completely may
be adversely selected; this is an unquantified potential bias. We do not attribute the live return to
forecasting accuracy: the forecaster’s average Brier score on the traded markets was slightly worse
than the market’s, and the profit is best described as a concentrated, partly unrealized outcome of


                                                    15

Starting capital                     $200.00
Window (2026)                  Mar 24–May 7
Days (traded)                         45 (26)
Forecasts issued                       1,605
Trade signals placed (filled)      396 (236)
Markets traded                            129
Ending capital                       $360.67
ROI                                +80.33%
3-trimmed ROI                        +24.2%
Realized ROI‡                       +28.2%
Unrealized share                         65%
Gross turnover√                         5.5×
Sharpe ratio ( 365)                      4.22                  +80%

95% CI of Sharpe              [−0.89, +7.69]                   +60%
Shares transacted                      2,657




                                                     ROI (%)
                                                               +40%
Exchange fees paid                    $26.31
Win rate†                             50.9%                    +20%

Win rate (resolved)                   67.4%
                                                                0%
Maximum drawdown              $31.47 (15.7%)
                                                               −20%
(a) Live trading statistics for the Gemini 3 agent                    1   5   10           15     20         25
                                                                                   Trading day
on Kalshi. Robustness rows and the√    Sharpe ra-
tio (44 daily returns, calendar-day 365 con-         (b) ROI of the live Gemini 3 agent on Kalshi over 26 trading
vention throughout; 95% block-bootstrap CI)          days.
are from the frozen trade export analyzed in
Section E.4; † unresolved positions counted
as losses; ‡ on settled or closed markets, the
remainder being the marked value of open
positions; drawdown on the smoothed NAV
(20.68% before smoothing). The frozen ex-
port records 226 executed trades on 123 mar-
kets, while the order counts in the table (396
placed, 236 filled, 129 markets) come from the
agent’s order log. The two artifacts were frozen
at different times and are not reconciled; every
robustness statistic uses the export.

      Figure 3: Live pilot results for the Gemini 3 trading agent on Kalshi prediction markets.


large divergence positions that landed (Section E.4). The run is an implementation proof that the
mechanism survives real frictions, not statistical evidence of risk-adjusted performance.
We document the full implementation, analysis of representative trades, and trading logs in Sec-
tion D.7.


5    Conclusion

We investigate the puzzle that forecasters can outperform prediction markets in accuracy yet still lose
money. We establish a robust profitability guarantee that converts an accuracy edge into expected
profit, together with an equivalence between strict properness of a scoring rule and the existence of
such a guarantee. Key to our result is a “proper” betting strategy for arbitrary prediction markets. We
show that this strategy strictly generalizes the canonical betting strategy for AMMs, is essentially the
only robustly profitable strategy, and is deeply connected to proper scoring rules. Through this lens, it
is unsurprising that proper betting emerges as the only strategy reliably converting accuracy into ROI
across thousands of archived AI forecasts. Our live experiments on Kalshi are limited by resource
and legal constraints. The month-long live pilot test (profitable, but with the profit concentrated in


                                                               16

a few markets and a Sharpe interval that includes zero) is an existence proof that the mechanism
survives real frictions, not statistical evidence of risk-adjusted performance.

Limitations. Our results have limitations on both the theoretical and the empirical side. On the theo-
retical side, the guarantees concern expected profit and require the divergence to offset the liquidity
loss (which a small enough rescaling achieves, Remark 7); they assume a differentiable potential
on the relative interior (Section 2); a single monotone price-impact map does not capture every
order-book feature (separate ladders, discontinuities, path dependence, asynchronous updates) nor
how markets adapt once profitable signals are traded repeatedly; and the choice of the proportionality
constant and of risk-optimal proper strategies remains open (Remark 8). On the empirical side, all
experiments use binary contracts (K = 2), with multi-outcome events entering only as families of
binary books, so simultaneous execution against a joint K-dimensional book is untested. Offline
ROIs assume zero price impact beyond the quoted ask and are upper bounds on executable returns
(Section E.3); the Log and Sph columns evaluate per-contract rules (Section D.2); and the persona
analysis reports no event-clustered intervals. Personas are synthetic and were tested live in only one
persona–rule cell (Conservative, Brier); repeated live runs, a live persona × rule grid, and live replays
of the baselines were infeasible; and the live run is a single, short, tail-driven deployment on one
venue, Kalshi (Section 4.3).
Several directions remain open. First, our persona analysis in Section 4.2 hints at the potential of
data-adaptive scoring-rule selection: identifying the most suitable rule for each forecaster. Second,
the framework opens market-design questions on which scoring rules and market structures best elicit
accurate forecasts from participants at scale. Finally, extending our guarantees from expected profit
to risk-adjusted criteria and to principled position sizing under limited liquidity would narrow the gap
between theory and live deployment.

References
Jacob Abernethy, Yiling Chen, and Jennifer Wortman Vaughan. Efficient market making via con-
  vex optimization, and a connection to online learning. ACM Transactions on Economics and
  Computation (TEAC), 1(2):1–39, 2013.
Kenneth J. Arrow, Robert Forsythe, Michael Gorham, Robert Hahn, Robin Hanson, John O. Ledyard,
  Saul Levmore, Robert Litan, Paul Milgrom, Forrest D. Nelson, et al. The Promise of Prediction
  Markets. Science and Technology Policy Institute, 2008.
Joyce Berg, Robert Forsythe, Forrest Nelson, and Thomas Rietz. Results from a dozen years of
  election futures markets research. Handbook of experimental economics results, 1:742–751, 2008.
Glenn W. Brier. Verification of forecasts expressed in terms of probability. Monthly Weather Review,
  78(1):1–3, 1950.
Yiling Chen and David M. Pennock. A utility framework for bounded-loss market makers. In
  Proceedings of the 23rd Conference on Uncertainty in Artificial Intelligence (UAI), pages 49–56,
  2007.
Yiling Chen and Jennifer Wortman Vaughan. A new understanding of prediction markets via no-regret
  learning. In Proceedings of the 11th ACM conference on Electronic commerce, pages 189–198,
  2010.
Yiling Chen, Stanko Dimitrov, Rahul Sami, Daniel M Reeves, David M Pennock, Robin D Hanson,
  Lance Fortnow, and Rica Gonen. Gaming prediction markets: Equilibrium strategies with a market
  maker. Algorithmica, 58(4):930–969, 2010.
Thomas M Cover. Universal portfolios. Mathematical finance, 1(1):1–29, 1991.
Joshua Della Vedova. Who profits from prediction markets? Execution, not information. SSRN
  working paper, 2026.


                                                   17

Tilmann Gneiting and Adrian E Raftery. Strictly proper scoring rules, prediction, and estimation.
  Journal of the American statistical Association, 102(477):359–378, 2007.
Irving John Good. Rational decisions. Journal of the Royal Statistical Society: Series B (Method-
   ological), 14(1):107–114, 1952.
Robin Hanson. Combinatorial information market design. Information Systems Frontiers, 5(1):
 107–119, 2003.
Robin Hanson. Logarithmic market scoring rules for modular combinatorial information aggregation.
  Journal of Prediction Markets, 1(1):3–15, 2007.
Friedrich A. Hayek. The use of knowledge in society. The American Economic Review, 35(4):
  519–530, 1945.
Youwon Jang, Joochan Kim, and Byoung-Tak Zhang. The losing winner: An llm agent that predicts
  the market but loses money. In Neural Information Processing Systems (NeurIPS 2025) Workshop:
  Generative AI in Finance, 2025.
Kalshi. Kalshi rulebook and contract specifications.       https://kalshi.com/regulatory/
  rulebook, 2025. Accessed: 2025-09-23.
John L Kelly. A new interpretation of information rate. the bell system technical journal, 35(4):
  917–926, 1956.
Nicolas S Lambert, David M Pennock, and Yoav Shoham. Eliciting properties of probability
  distributions. In Proceedings of the 9th ACM Conference on Electronic Commerce, pages 129–138,
  2008.
Yingkai Li, Jason D Hartline, Liren Shan, and Yifan Wu. Optimization of scoring rules. In
  Proceedings of the 23rd ACM Conference on Economics and Computation, pages 988–989, 2022.
Leonard C MacLean, Edward O Thorp, and William T Ziemba. The Kelly capital growth investment
  criterion: Theory and practice, volume 3. world scientific, 2011.
John McCarthy. Measures of the value of information. Proceedings of the National Academy of
  Sciences, 42(9):654–655, 1956a.
John McCarthy. Measures of the value of information. In Proceedings of the National Academy of
  Sciences Symposium on Information Theory, pages 654–655, 1956b.
Hunter Ng, Lin Peng, Yubo Tao, and Dexin Zhou. Price discovery and trading in modern prediction
  markets. Available at SSRN, 2026.
Polymarket. Polymarket CLOB documentation. https://docs.polymarket.com/concepts/
  prices-orderbook, 2023. Accessed: 2026.
David Rothschild. Forecasting elections: Comparing prediction markets, polls, and their biases.
  Public Opinion Quarterly, 73(5):895–916, 2009.
Leonard J. Savage. Elicitation of personal probabilities and expectations. Journal of the American
  Statistical Association, 66(336):783–801, 1971. ISSN 01621459, 1537274X.
Edward O Thorp. Portfolio choice and the kelly criterion. In Stochastic optimization models in
  finance, pages 599–619. Elsevier, 1975.
Justin Wolfers and Eric Zitzewitz. Prediction markets. Journal of economic perspectives, 18(2):
  107–126, 2004.
Qingchuan Yang, Simon Mahns, Sida Li, Anri Gu, Jibang Wu, and Haifeng Xu. LLM-as-a-prophet:
  Understanding predictive intelligence with Prophet Arena. arXiv preprint arXiv:2510.17638, 2025.
  URL https://arxiv.org/abs/2510.17638.


                                               18

A     Implementations of prediction markets

A prediction market needs an underlying matching mechanism that determines how buy and sell
orders interact and at what prices; this choice shapes the liquidity, transaction costs, and incentives
that forecasters face. Two design families dominate practice, automated market makers and central
limit order books, and both are special cases of the price-impact-function abstraction of Section 2 for
specific choices of ρ and Lρ .

Automated market makers. A classic implementation of a prediction market is an automated
market maker (AMM) governed by a cost function [Hanson, 2003, 2007, Chen and Pennock, 2007,
Abernethy et al., 2013]. The AMM maintains a vector x ∈ RK recording the net number of shares of
each outcome it has sold so far, and commits to a convex, differentiable cost function C : RK → R
(strictly convex on 1⊥ : since ∇C ∈ ∆[K] , we have C(x + c1) = C(x) + c, so every such C is affine
along 1). A forecaster who executes the position vector s ∈ RK pays the total cost C(x + s) − C(x)
of moving the share state to x + s, and receives the payout s · 1y for a realized outcome y, with
expected profit π AMM (s, p∗ ) := s · p∗ − (C(x + s) − C(x)) . The cost function C is chosen so that
∇C(x) ∈ ∆[K] for all x. The marginal cost q = ∇C(x) is the spot price. In the price-impact
notation of Section 2, an AMM corresponds to ρ(s) = ∇C(x + s) and Lρ (s; q) = DC (x + s, x).
The key structural property of this construction is that the convex conjugate of C on the simplex,
G(p) = supx∈RK {p · x − C(x)}, is the convex potential that induces a strictly proper scoring rule
S(p, y) = G(p) + ∇G(p) · (1y − p).

Central limit order books. The largest prediction markets today (e.g., Kalshi, Polymarket) instead
adopt a central limit order book (CLOB), the matching mechanism standard in equity and futures
exchanges: opposing limit orders are matched directly between participants, and liquidity is supplied
dynamically by the resting orders rather than by a designated maker. CLOBs are favored over
AMMs in practice because the cost-function approach is hard to scale and operate. Liquidity must
be subsidized up front through a fixed parameter, which makes thousands of simultaneous markets
infeasible; the cost function cannot be updated post-deployment, whereas CLOB makers adjust quotes
to news and adverse selection in real time; and derivatives regulations—such as the CFTC’s, under
which Kalshi operates as a designated contract market—are written around order-book mechanics
rather than algorithmic counterparties. Polymarket itself migrated from an AMM to a CLOB after
launch [Polymarket, 2023, Ng et al., 2026], citing tighter spreads, native limit-order support, and
scalability without per-market subsidy. In a CLOB, ρ is the piecewise-constant function read directly
off the order book, and Lρ captures the depth-induced slippage as the trader walks the book.


B     Omitted proofs

B.1   Proof of Theorem 2

Throughout, P is the orthogonal projection onto 1⊥ ; for v ∈ 1⊥ one has s · v = (P s) · v, and
p∗ − q ∈ 1⊥ for p∗ , q ∈ ∆K , so only P s affects profits. It suffices to treat frictionless markets
(Lρ = 0): liquidity loss only lowers profit, so a strategy that is robustly profitable in some market is
robustly profitable without friction.

The favorable set is a half-space cap. Taking expectations in Lemma 1, S(p; p∗ ) − S(q; p∗ ) =
sG (p, q) · (p∗ − q) − DG (q, p), so the ground truths under which p performs at least as well as q
are
            F (p, q) = {p∗ ∈ ∆K : g · (p∗ − q) ≥ DG (q, p)},             g := P sG (p, q).

Here g ̸= 0 for p ̸= q, because the three-point identity DG (q, p)+DG (p, q) = sG (p, q)·(p−q) =
g · (p − q) has a positive left-hand side for strictly convex G. The same identity and the Cauchy–
Schwarz inequality give DG (q, p) ≤ g · (p − q) ≤ ∥g∥∥p − q∥, so the bounding hyperplane of


                                                  19

F (p, q) lies at distance
                                  d(p, q) := DG (q, p)/∥g∥ ≤ ∥p − q∥
from q.

Robust profitability pins down the direction. Fix an interior q and let r := mink qk > 0; then
q + v ∈ ∆K for every v ∈ 1⊥ with ∥v∥ ≤ r. Let s be robustly profitable, fix p ̸= q with
∥p − q∥ < r, and write w := P s(p, q), ĝ := g/∥g∥, η := d(p, q)/r ≤ ∥p − q∥/r < 1. For every
unit vector u ∈ 1⊥ with ĝ · u ≥ η, the point p∗ = q + ru lies in F (p, q), so robust profitability
requires
                         w·u>0           for every unit u ∈ 1⊥ with ĝ · u ≥ η.                    (4)
Taking u = ĝ shows w ̸= 0 and ŵ · ĝ > 0 for ŵ :=√︁w/∥w∥. Decompose ŵ = (ŵ · ĝ)ĝ + b with
b ∈ 1⊥ , b ⊥ ĝ. If√︁b ̸= 0, the unit vector u = ηĝ − 1 − η 2 b/∥b∥ satisfies ĝ · u = η, and Eq. (4)
gives η(ŵ · ĝ) − 1 − η 2 ∥b∥ > 0, that is,
                   η                                                                     2η 2
                                                              √︂
                                                     2                    2        2
      ∥b∥ <               ,     hence       ∥ŵ − ĝ∥ = 2 − 2 1 − ∥b∥ ≤ 2∥b∥ <                . (5)
                                                                                       1 − η2
                √︁
                  1 − η2
(For K = 2, 1⊥ is a line, so b = 0 and ŵ = ĝ exactly.) Since η ≤ ∥p − q∥/r → 0 as p → q,
the normalized directions of s and sG coincide in the limit along every sequence pt → q, for every
interior q: s is essentially the same as sG . This proves the first sentence of the theorem, with the
explicit rate Eq. (5).

The contrapositive with strict inequalities. Let s be essentially different from sG . By Definition 3,
there exist an interior q and a sequence pt → q along which either P s(pt , q) = 0 infinitely often or
the two directions are defined but do not converge to each other; after passing to a subsequence, either
P s(pt , q) = 0 for all t, or there is ϵ > 0 with ∥ŵt − ĝt ∥ ≥ ϵ for all t, where ŵt , ĝt are the directions
of P s(pt , q) and P sG (pt , q). In the first case, s(pt , q) earns 0 under every ground truth, in particular
under p∗ = pt ∈ F (pt , q), where S(pt ; pt ) > S(q; pt ) by strict properness; this is the non-positive
case of the theorem. Now assume the second case. Take t so large that ηt := d(pt , q)/r < 1/2, and
decompose ŵt = (ŵt · ĝt )ĝt + bt as above. If ŵt · ĝt < 0, choose p∗ = q + rĝt : the score gap is
∥gt ∥ r (1 − ηt ) > 0 and the expected profit is r∥w  √︁ t ∥ (ŵt · ĝt ) < 0. Otherwise  ∥ŵt − ĝt ∥ ≥ ϵ forces
                                                ′               2 /4 > 0; choose p∗ = q + ru with the unit
ŵt · ĝt ≤ 1 − ϵ2 /2 and
                       √︁   hence  ∥b  t ∥ ≥  ϵ   := ϵ  1  −  ϵ
vector u = 2ηt ĝt − 1√︁− 4ηt2 bt /∥bt ∥: the score gap is ∥g       √︁t ∥ r ηt > 0,  while the expected profit is
r∥wt ∥ 2ηt (ŵt · ĝt ) − 1 − 4ηt2 ∥bt ∥ ≤ r∥wt ∥ 2ηt − 1 − 4ηt2 ϵ′ < 0 for all large t. In every
         (︁                                  )︁           (︁                      )︁

case (pt , p∗ , q) witnesses the theorem.

B.2   Proof of Proposition 2

The “only if” direction is Theorem 1 with Lρ = 0: for p ̸= q and S(p; p∗ ) ≥ S(q; p∗ ) the expected
profit of sG (p, q) is at least DG (q, p) > 0. For the “if” direction, suppose that S is not strictly
proper. Then there are p ̸= q in ∆K with S(p; q) ≥ S(q; q). Take the ground truth p∗ := q. The
triple satisfies S(p; p∗ ) ≥ S(q; p∗ ), yet every position s has expected profit s · (p∗ − q) = 0 in a
frictionless market. Hence no betting strategy guarantees positive profit, which is the contrapositive
of the claim. The argument uses no structure of S beyond its definition.
Remark 6 (The weak inequality is essential). If positive profit were required only when S(p; p∗ ) >
S(q; p∗ ), the “if” direction would fail: the constant rule S ≡ 0 is proper but not strictly proper, and
it never makes the strict requirement bite, so every strategy would qualify. A strategy that is robust
in the sense of Proposition 2 must in particular survive the ground truth p∗ = q, a market that is
exactly right, and strict properness is precisely the statement that no p ̸= q then scores as well as q.

B.3   Proof of Corollary 1

We only need to show DG (q, p) = Lρ (s∗ ; q) in any AMM governed by a cost function C(x)
(strictly convex on 1⊥ ) whose convex conjugate is G(p). The rest of the statement then follows from
Theorem 1.


                                                      20

Let s∗ = ∇G(p) − ∇G(q) denote the proper bet. We compute

                     Lρ (s∗ ; q)   =   C(s∗ + x) − C(x) − ∇C(x) · s∗
                                   =   DC (s∗ + x, x)
                                   =   DG (∇C(x), ∇C(s∗ + x)) = DG (q, p),

where the third equality is the conjugate-duality identity DC (x′ , x) = DG (∇C(x), ∇C(x′ )) (note
the order of the arguments) and the last one uses ∇C(x + s∗ ) = p. To verify the identity, write
q = ∇C(x) and p = ∇C(x′ ), so that x = ∇G(q), x′ = ∇G(p), C(x) = q · x − G(q) and
C(x′ ) = p · x′ − G(p); then DC (x′ , x) = p · x′ − G(p) − q · x + G(q) − q · (x′ − x) =
G(q) − G(p) − ∇G(p) · (q − p) = DG (q, p). (For LMSR this is KL(q ∥ p), not KL(p ∥ q).)


C     Extensions of Theorem 1

C.1   Feasible scale and realized-return concentration

Remark 7 (Feasible scale). Let s∗ = sG (p, q) with p ̸= q and G strictly convex, and con-
sider the rescaled bet α · s∗ , α > 0. By Lemma 1, its expected profit is π(α · s∗ , p∗ ) =
                                                                                  ∫︁ 1
α [S(p; p∗ ) − S(q; p∗ ) + DG (q, p)] − Lρ (α · s∗ ; q), and Lρ (α · s∗ ; q) = α 0 (ρ(tα · s∗ ) − q) ·
s∗ dt. If ρ is continuous at 0—or, as in an order book with positive depth at the quoted price,
ρ(s) = q for all sufficiently small s—then Lρ (α · s∗ ; q)/α → 0 as α ↓ 0. Since DG (q, p) > 0,
there is ᾱ(p, q) > 0, which does not depend on p∗ , such that Lρ (α · s∗ ; q) ≤ αDG (q, p) for all
α ∈ (0, ᾱ]; every such α · s∗ is robustly profitable in the sense of Theorem 1. The price of feasibility
is a proportionally smaller absolute profit.
Remark 8 (High-probability bound on realized return). Consider n events with forecasts pi , prices qi ,
positions si = c sG (pi , qi ) fixed before the outcomes, and independent outcomes yi ∼ p∗i . The real-
ized profit Xi = si ·(1yi −qi )−Lρ (si ; qi ) has mean πi = c [S(pi ; p∗i ) − S(qi ; p∗i ) + DG (qi , pi )]−
Lρ (si ; qi ) (Lemma 1) and lies in an interval of length ri = maxk si,k − mink si,k . By Hoeffding’s
maximal inequality (with events indexed in resolution order), for every t > 0,
                     [︂                      ]︂    (︂     /︁ ∑︁       )︂
                   Pr min i≤m (Xi − πi ) ≤ −t ≤ exp − 2t2           2
                         ∑︁
                        m≤n                                    i≤n i .
                                                                  r

                                                                                       √︂ ∑︁
Hence, with probability at least 1 − δ, the realized total profit is at least i πi − 12 i ri2 ln(1/δ);
                                                                              ∑︁

and if every event satisfies the conditions of Theorem    (︁ 1 (so π i > 0),
                                                                         )︁ the cumulative realized profit
never falls below −t with probability at least 1 − exp −2t2 / i ri2 , a bound on the probability of a
                                                                   ∑︁
given loss from the initial capital at fixed exposure. Since ri scales with c, lowering the proportionality
constant tightens the bound while preserving the sign of the expected guarantee. Positions are sized
by disagreement rather than as fractions of a compounding bankroll, so losses are bounded by the
capital staked. A theory of variance- or drawdown-optimal proper betting is beyond the scope of this
paper.


C.2   Proper betting under nonzero bid-ask spread

In real prediction markets, low liquidity and platform fees create a positive gap between the prices
at which a contract can be bought and sold. We extend Theorem 1 to this setting via the following
bid-ask convention. For each outcome k ∈ [K], let qk+ denote the ask price at which a YES contract
on outcome k (paying 1 if y = k, otherwise 0) can be bought, and qk− the ask price at which the
corresponding NO contract (paying 1 if y ̸= k, otherwise 0) can be bought. Absence of riskless
arbitrage on outcome k requires qk+ + qk− ≥ 1, with equality recovering the spread-free setting of
Section 2; in practice the inequality is strict.


                                                    21

Bid-ask-aware proper bet. Treat each outcome k as a separate binary event yk := 1[y = k] ∈ {0, 1}
and extend the scoring rule to vectors p ∈ [0, 1]K coordinate-wise:
                                                      K
                                                     ∑︂
                                      S(p, y) :=           S(pk , yk ),
                                                     k=1
where S(pk , yk ) is the score for the binary event YES/NO k, in reduced form with the one-dimensional
parameter pk . Let G : [0, 1] → R be its associated convex potential function; for this one-dimensional
G, ∇G below denotes the ordinary derivative G′ (written g ′ in Section D.2).
The Bregman divergence and proper-bet construction extend coordinate-wise as well. Given a model
prediction p ∈ [0, 1]K and prices (q+ , q− ), define the bid-ask-aware proper bet s ∈ RK by
                    ⎧
                                        +
                    ⎨∇G(pk ) − ∇G(qk )
                    ⎪                             if pk > qk+ (buy YES on k at qk+ ),
           sk := ∇G(pk ) − ∇G(1 − qk ) if pk < 1 − qk− (buy NO on k at qk− ),
                                            −

                                                  if 1 − qk− ≤ pk ≤ qk+ .
                    ⎪
                      0
                    ⎩

To see that this is a valid betting strategy under a nonzero bid-ask spread, observe that ∇G(pk ) −
∇G(qk+ ) ≥ 0 when pk > qk+ due to convexity of G and ∇G(pk ) − ∇G(1 − qk− ) < 0 when
pk < 1 − qk− for similar reasons. Hence, sk never needs to buy the other side (which may have an
inconsistent price due to the nonzero bid-ask spread). The middle case is the spread-induced no-bet
zone: the model’s edge is too small to overcome the spread on outcome k (the interval is non-empty
since qk+ + qk− ≥ 1). Setting q̃k := qk+ , 1 − qk− , or pk in the three cases respectively, we always have
sk = ∇G(pk ) − ∇G(q̃k ), and the realized profit is
                                                      K
                                                     ∑︂
                                   s · (1y − q̃) =         sk (yk − q̃k ).
                                                     k=1

                   ∑︁K under bid-ask spread (omitting liquidity loss)). Let s, q̃ be as defined above,
Corollary 3 (Profitability
and let S(q̃, y) = k=1 S(q̃k , yk ) be the bid-ask-aware market score. Then the expected profit of
the bid-ask-aware proper bet admits the following decomposition:
                                                                       K
                                                                      ∑︂
               Ey∼p∗ [s · (1y − q̃)] = Ey∼p∗ [S(p, y) − S(q̃, y)] +       DG (q̃k , pk )           (6)
                                       ⏞            ⏟⏟          ⏞     k=1
                                                 score gap            ⏞      ⏟⏟       ⏞
                                                                                   Bregman bonus


Proof. For each coordinate k, sk = ∇G(pk ) − ∇G(q̃k ) is the binary proper bet with respect to the
reference q̃k . Apply the binary version of Lemma 1:
   sk (yk − q̃k ) = (∇G(pk ) − ∇G(q̃k )) (yk − q̃k ) = [S(pk , yk ) − S(q̃k , yk )] + DG (q̃k , pk ).
Summing over k ∈ [K] and taking expectation under y ∼ p∗ yields Eq. (6).
Remark 9 (Correlated outcomes). Corollary 3 holds even when the outcomes {1, · · · , K} are not
disjoint and are arbitrarily correlated. We then simply treat each outcome k as a separate (possibly
correlated) binary event.

Cost of spread. The reference q̃ depends on which side of the spread each coordinate lands on,
so an accuracy edge against q̃ is harder to attain than one against any spread-free price q̄ with
q̄k ∈ [1 − qk− , qk+ ]. Specifically, the score gap against q̃ decomposes as
                   S(p, y) − S(q̃, y) = [S(p, y) − S(q̄, y)] + [S(q̄, y) − S(q̃, y)],
                                                                    ⏞        ⏟⏟    ⏞
                                                                             cost of spread

where the spread cost vanishes at zero spread (qk+ +qk− = 1). Its sign is not fixed outcome by outcome:
on a YES leg (q̃k = qk+ ≥ q̄k ) and yk = 0, S(·, 0) is non-increasing, so S(q̄k , 0) ≥ S(qk+ , 0). In
expectation, x ↦→ S(x; p∗k ) is unimodal with mode p∗k (its derivative is G′′ (x)(p∗k − x)), so on a
traded coordinate the expected spread cost is non-positive whenever the ground truth lies beyond the
traded ask (p∗k ≥ qk+ on a YES leg, p∗k ≤ 1 − qk− on a NO leg); on an untraded coordinate (q̃k = pk )
it equals minus the forgone edge S(pk ; p∗k ) − S(q̄k ; p∗k ). Where these signs hold, the bid-ask-aware
condition is stronger than the spread-free one by the spread cost, and the two coincide at zero spread.


                                                     22

C.3   Proper betting for long time horizons

For events that take days or weeks to resolve, both forecaster and market predictions evolve over
time. A forecaster can make a different prediction pt at each time t = 1, · · · , T and trade on pt
and the market price qt at that time. We extend Theorem 1 to two natural multi-period strategies,
each repeating the per-round proper bet but differing in what they hold and what accuracy edge they
require. In both corollaries below, we omit liquidity loss for simplicity.
Corollary 4 (Fundamental-driven strategy). The fundamental strategy executes the proper bet
st := ∇G(pt ) − ∇G(qt ) at each time t and holds all positions to resolution. The cumulative
expected profit at resolution then decomposes as
                 T
                ∑︂                           T
                                            ∑︂                                T
                                                                             ∑︂
                      st · (p∗ − qt ) =          S(pt ; p∗ ) − S(qt ; p∗ ) +    DG (qt , pt )
                                               [︁                         ]︁
                                                                                                                 (7)
                t=1                         t=1                                            t=1

Corollary 5 (Momentum-driven strategy). The momentum strategy maintains the proper position
xt := ∇G(pt ) − ∇G(qt ) at each time t, rebalancing after every market update; the marginal trade
at time t is st := xt − xt−1 with x0 := 0. The cumulative mark-to-market return then decomposes as
           T
          ∑︂                                T
                                           ∑︂                                    T
                                                                                ∑︂
                xt · (qt+1 − qt ) =             S(pt ; qt+1 ) − S(qt ; qt+1 ) +    DG (qt , pt )
                                              [︁                             ]︁
                                                                                                                 (8)
          t=1                              t=1                                                   t=1

Moreover, the accumulated profit of executing trades st at prices qt and settling at qT +1 can
equivalently be written in the following trade form:
                                  T
                                 ∑︂                              T
                                                                ∑︂
                                       xt · (qt+1 − qt ) =                st · (qT +1 − qt ).
                                 t=1                                t=1


The two corollaries differ in what plays the role of the “ground truth” in the proper-bet decomposition:
Corollary 4 uses the unobservable p∗ that resolves the event, so the trader needs an accuracy edge
against the truth and is exposed across the entire horizon; Corollary 5 uses the next-period market
price qt+1 , so the trader only needs to predict the market’s next move and is exposed only one period
at a time.

Proof. For Corollary 4, apply Lemma 1 at each round with realized outcome y:
                     st · (1y − qt ) = S(pt , y) − S(qt , y) + DG (qt , pt ).
                                       [︁                   ]︁

Summing over t and taking expectation under y ∼ p∗ gives Eq. (7). Since the Bregman sum is
non-negative, the total is positive whenever the score-gap sum is.
For Corollary 5, apply Lemma 1 (in expectation form) at each round with substitutions p∗ → qt+1 ,
p → pt , q → qt :
                 xt · (qt+1 − qt ) = S(pt ; qt+1 ) − S(qt ; qt+1 ) + DG (qt , pt ).
                                     [︁                           ]︁

                                                                                    ∑︁t
Summing gives Eq. (8). The trade-form equivalence follows from substituting xt = r=1 sr and
exchanging the order of summation:
             T
            ∑︂                               T
                                            ∑︂            T
                                                         ∑︂                           T
                                                                                     ∑︂
                      t    t+1     t                r               t+1       t
                  x · (q         −q ) =            s ·         (q         −q ) =           sr · (qT +1 − qr ),
            t=1                             r=1          t=r                         r=1

where the inner sum telescopes by
                                           T
                                          ∑︂
                                                (qt+1 − qt ) = qT +1 − qr .
                                          t=r

Positivity under a positive score-gap sum follows as for the fundamental strategy.


                                                               23

Table 5: Calibration and profitability metrics by model and persona group. N is the number of
market-level predictions per model. ECE is expected calibration error. Quad. Score is the model’s
score under the quadratic scoring rule. Values after ± are bootstrap standard errors over 1,000
resamples. Shaded rows report persona-group averages.
            Model                N markets            ECE Quad. Score                    ROI
            GPT-5.2 (High)            11,789   0.021 ±0.005   0.916 ±0.006    −7.8% ±3.6 (Log)
            GPT-5.2 (Base)            11,789   0.013 ±0.003   0.916 ±0.005    −4.4% ±3.9 (Log)
            Grok 4.1 Fast             11,407   0.027 ±0.004   0.913 ±0.005    −9.1% ±4.5 (Log)
            Claude Sonnet 4.5         11,785   0.023 ±0.003   0.911 ±0.005    −8.1% ±3.5 (Log)
            Kimi K2 Thinking          11,811   0.024 ±0.004   0.912 ±0.005    −8.7% ±3.8 (Log)
            DeepSeek V3.2             11,071   0.031 ±0.005   0.899 ±0.006   −12.8% ±3.4 (Log)
            Minimax M2                11,688   0.028 ±0.005   0.900 ±0.006    −9.4% ±3.8 (Log)
            Brittle (avg)             11,620         0.024          0.910      −8.6% (Log)
            LLaMA 4 Maverick          29,613 0.069 ±0.004     0.871 ±0.005    −4.9% ±2.2 (Log)
            Qwen 3 235B               29,923 0.078 ±0.004     0.868 ±0.004   −11.2% ±1.9 (Log)
            DeepSeek R1               29,759 0.100 ±0.005     0.848 ±0.005    −5.4% ±1.7 (Log)
            Dispersed (avg)           29,765       0.082            0.862      −7.2% (Log)
            Gemini 3                   9,721 0.017 ±0.003     0.936 ±0.004 +14.2% ±8.8 (Brier)
            Claude Opus 4.6            3,172 0.011 ±0.004     0.949 ±0.007 +17.5% ±7.2 (Brier)
            Conservative (avg)         6,446       0.014            0.942 +15.8% (Brier)



D     Additional experiments

D.1   Model details

Table 5 reports three metrics for each evaluated LLM: expected calibration error (ECE), the score
under the quadratic scoring rule, and ROI under the model’s best proper betting strategy. GPT-5.2
(Base/High) correspond to different reasoning levels of the same underlying model. The number of
markets varies across forecasters because models were released at different times, so the Prophet
Arena pipeline collected different amounts of data for each; to ensure comparability, we standardize
evaluations in Section 4.
Although the Brittle group has a lower ECE and a higher aggregate Brier accuracy than the Dispersed
group, it is also less profitable. Aggregate accuracy and calibration can therefore coexist with
systematic capital loss, because of the Bregman divergence term.

D.2   Implementation details of betting strategies

Setup. We consider a collection of n markets with forecast–price pairs {pi , qi }i∈[n] . Units. A betting
strategy is defined by positions {wi }i∈[n] measured in shares, which encode both direction and size:
if wi > 0 we buy wi YES shares of market i at the YES ask qi+ ; if wi < 0 we buy |wi | NO shares at
the NO ask qi− . Writing qi for the price of the
                                              ∑︁ contract actually bought, positions are scaled so that
the total cost staked equals the unit budget, i∈[n] |wi | qi = 1, and ROI is realized profit divided by
this total cost. Lemma 1 applies to wi directly because it is stated in shares; all table captions use this
convention.
Two-contract (per-contract) construction. Each binary market is treated as two one-sided markets in
the sense of Section C.2: a YES market with price qi+ and prediction pi , and a NO market with price
qi− and prediction 1 − pi . In 99.96% of the markets qi+ + qi− > 1, so a sell signal on a contract we
do not hold cannot execute; the implementation executes buy signals only. The two buy signals are
mutually exclusive (pi > qi+ forces 1 − pi < qi− ), so at most one leg is held per market, and no trade
is placed when pi ∈ [1 − qi− , qi+ ]. A NO bet is sized by the NO contract’s own coordinate, not by
the YES coordinate with a sign rule. When qi+ + qi− = 1, executing the signed signals of both legs


                                                   24

gives exactly the netted binary bet (e.g., logit(pi ) − logit(qi ) for Log); otherwise the buys-only rule
differs from it.

Proper betting strategies. On the traded contract, with prediction π and price c (i.e., (π, c) =
(pi , qi+ ) for a YES bet and (1 − pi , qi− ) for a NO bet), the per-contract proper bet buys |wi | ∝
g ′ (π) − g ′ (c) shares for a convex potential g on [0, 1]:

1. Brier: g(x) = x2 , so |wi | ∝ π − c (linear in the margin).
2. Logarithmic: g(x) = x log x − x, so |wi | ∝ log π − log c.
                                        1
3. Spherical: g(x) = 21 ∥(x, 1 − x)∥ + 2√ 2
                                                                           π
                                            arsinh(2x − 1), so |wi | ∝ ∥(π,1−π)∥        c
                                                                                 − ∥(c,1−c)∥ .

Induced scores. Each g induces the per-contract score Sg (x, y) = g(x) + g ′ (x)(y − x) for a contract
paying y ∈ {0, 1}: Sg (x, y) = 2xy − x2 (Brier), Sg (x, y) = y log x − x (Log), and Sg (x, y) =
g(x) + (y − x) x/∥(x, 1 − x)∥ (Spherical), and Lemma 1 holds contract by contract: (g ′ (π) −
g ′ (c))(y − c) = Sg (π, y) − Sg (c, y) + Dg (c, π). The executed buys-only strategy is therefore scored
by T (p, y) = 1[p > q + ] [Sg (p, y) − Sg (q + , y)]+1[1−p > q − ] [Sg (1 − p, 1 − y) − Sg (q − , 1 − y)],
which is proper (though not strictly proper, since every report inside the spread band scores zero); the
Log and Sph score gaps ∆S in Tables 3, 4 and 7 are gaps under these per-contract scores. For Log,
scoring both legs would give y log p + (1 − y) log(1 − p) − 1, the standard log score up to a constant;
the buys-only rule scores only the traded leg, so the Log and Sph columns are not comparisons of the
standard (netted) log and spherical rules. For Brier the per-contract and netted bets coincide up to a
factor of 2, which the budget normalization removes.

Baseline betting strategies. We also construct a few betting strategies from well-motivated heuristics
as baselines:

1. Max-Margin: Strategies that bet the margin.
  • Market-Level: wi ∝ sign(pi − qi ), ∀i ∈ [n]. This strategy places a unit bet on every market,
    with direction determined by whether pi > qi .
  • Grouped: Let {Ik }m k=1 denote a partition of markets into groups corresponding to the same
    underlying question. For each group k, define
                                          i⋆ (k) = arg max |pi − qi |.
                                                           i∈Ik

    This strategy allocates the budget uniformly across groups, placing a single bet per group on the
    market with the largest margin:
                                 sign(pi⋆ (k) − qi⋆ (k) )
                     wi⋆ (k) =                            ,   wi = 0,       / {i⋆ (k)}m
                                                                         ∀i ∈         k=1 .
                                           m
                                  i −qi )
2. Inverse-Margin: wi ∝ sign(p
                             |pi −qi | , ∀i ∈ [n]. This heuristic places more weight on markets with
   smaller margins, under the hypothesis that forecasts are more reliable when deviations from the
   market are modest.
                       i −qi
3. Kelly-Alike: wi ∝ p1−q  i
                             , ∀i ∈ [n]. This heuristic strategy mimics the ratio in the Kelly criterion.
4. Kelly Criterion [Kelly, 1956]: Unlike the previous strategies, which allocate a fixed budget
   B across markets via weights wi with the goal of maximizing expected profit, Kelly sizing
   sequentially sets the fraction of wealth to wager on each market so as to maximize the expected
   log-growth rate. For a binary market with forecast pi and market price qi , a unit stake on YES
   pays 1/qi , giving net odds bi = (1 − qi )/qi . Maximizing
                         E[log Wi+1 ] = pi log(1 + fi bi ) + (1 − pi ) log(1 − fi )

   over the wealth fraction fi yields the closed form fi = |p1−q
                                                               i −qi |
                                                                   i
                                                                       . Each contract’s fraction is at
   most 1 (for a NO bet the side-specific fraction is (qi − pi )/qi ; see Side rule below); leverage
   enters only when the fractions of the contracts of one event are summed (see Leverage below).


                                                      25

Table 6: Pairwise comparison of the Proper Betting (Brier) strategy against each of the five baselines
on the expanded dataset (conditioned cut, Section 4.1), with∑︁ each column after ∆S reporting the
difference in ROI (%; realized profit over total cost staked i |wi |qi ) between Proper Betting and the
corresponding baseline. Confidence intervals are paired, event-clustered 95% bootstrap intervals; bold
indicates differences where the CI excludes zero. ∆S is in Brier units, unlike Tables 3 and 7. Kelly
compounds one bankroll; Kelly-Alike is its fresh-budget analogue. Kelly entries reflect uncapped
leverage: per-outcome Kelly fractions are summed within an event without a joint budget constraint,
so the stake on an event can exceed the bankroll (on the submitted Prophet Arena data, up to 34× on
one event; Sections D.2 and E.1).
Model                              ∆S                   − Max (Mkt)            − Max (Grp)           − Inv-Margin         − Kelly-Alike               − Kelly

Gemini 3.1 Pro (B)      +0.0076 [+0.0014, +0.0136]   +30.3 [+20.7, +39.9]   +30.1 [+15.5, +42.9]   +39.2 [+27.7, +50.6] +24.3 [+16.1, +32.8]   +138.9 [+127.3, +150.4]
Claude Fable 5          +0.0039 [+0.0008, +0.0073]   +26.8 [+15.3, +40.0]   +48.3 [+34.2, +63.1]   +33.6 [+20.0, +48.9] +16.8 [+7.3, +27.4] +129.0 [−1.3 × 109 , +141.8]
Gemini 3.1 Pro (A)      +0.0039 [+0.0016, +0.0063]   +25.9 [+20.4, +31.5]   +36.6 [+28.3, +44.5]   +29.9 [+23.5, +36.5] +16.3 [+11.7, +21.0]   +127.9 [+121.5, +134.6]
GPT-5.6 Sol             +0.0033 [+0.0003, +0.0067]   +22.4 [+12.2, +35.4]   +39.9 [+24.3, +55.7]   +28.5 [+15.7, +43.7] +15.7 [+6.0, +27.1] −1220.4 [−2.2 × 108 , +122.5]
Claude Sonnet 5         +0.0028 [+0.0002, +0.0057]   +20.1 [+10.3, +32.1]   +58.8 [+45.0, +73.2]   +25.7 [+13.4, +40.1] +8.3 [+1.3, +16.9]     +125.9 [−5766.9, +133.1]
GPT-5.5 (B)             −0.0059 [−0.0129, +0.0009]   +13.0 [−1.2, +29.3]    +20.3 [−0.7, +41.1]    +18.6 [+0.1, +38.9]   +8.6 [−2.7, +21.4]     +116.8 [+99.8, +136.0]
GPT-5.5 (C)             −0.0056 [−0.0101, −0.0012]    +8.8 [−1.5, +18.7]    +3.6 [−28.4, +27.3]     +7.0 [−5.5, +19.4]   +2.0 [−6.3, +10.0]     +107.3 [+94.9, +119.2]
Gemini 3.5 Flash        −0.0188 [−0.0299, −0.0081]    −2.4 [−11.9, +6.8]    +1.8 [−19.5, +19.3]    +1.3 [−10.8, +13.0]   +0.1 [−7.5, +7.6]      +105.9 [+94.2, +117.7]
Qwen 3.5+ (B)           −0.0342 [−0.0415, −0.0272]    +8.3 [+0.6, +16.0]     +9.6 [−7.7, +24.2]     +7.7 [−1.9, +17.4]   −0.1 [−5.2, +5.2]      +105.6 [+96.4, +114.6]
Kimi K3                 −0.0030 [−0.0065, +0.0004]   +1.9 [−10.7, +15.5]    +40.3 [+24.2, +56.4]   +4.5 [−12.6, +22.3]   −1.9 [−10.9, +7.9]     +104.8 [+88.8, +121.6]
GPT-5.4                 −0.0203 [−0.0258, −0.0159]    +2.3 [−2.9, +7.6]     +12.5 [+1.9, +22.5]     +5.1 [−2.5, +13.1]   −2.5 [−5.6, +0.7]      +99.8 [+92.5, +107.4]
GPT-5.5 (D)             −0.0065 [−0.0081, −0.0050]    −0.3 [−3.8, +3.1]     +15.7 [+9.4, +21.7]     +1.3 [−3.5, +6.3]    −3.1 [−6.2, −0.0]      +99.8 [+95.2, +104.2]
Muse Spark 1.1          −0.0133 [−0.0203, −0.0066]   −4.2 [−18.0, +11.4]    +16.5 [−3.2, +35.5]    −1.9 [−19.2, +16.1]   −2.3 [−11.1, +7.9]     +98.9 [+82.6, +116.8]
GLM 5.2                 −0.0194 [−0.0248, −0.0139]    −2.3 [−10.0, +5.6]    +22.7 [+9.2, +34.9]     −4.3 [−14.6, +6.3]   −3.0 [−7.1, +1.4]      +98.6 [+88.8, +108.4]
Claude Sonnet 4.6 (A)   −0.0292 [−0.0353, −0.0233]    −1.2 [−7.9, +5.5]      +7.6 [−5.8, +19.7]     −1.1 [−10.9, +8.6]   −2.8 [−6.5, +1.2]      +94.9 [+86.9, +103.0]
Grok 4.5                −0.0115 [−0.0164, −0.0067]    −4.6 [−15.5, +8.3]    +24.0 [+7.8, +40.0]    −4.4 [−18.6, +11.6]   −5.1 [−11.9, +2.8]     +94.5 [+80.9, +110.0]
Claude Sonnet 4.6 (B)   −0.0236 [−0.0346, −0.0128]   −0.9 [−13.8, +13.2]    −16.0 [−63.5, +19.5]   −10.5 [−37.6, +12.6]  −2.4 [−9.2, +6.1]      +94.2 [+78.5, +110.9]
Gemma 4 31B             −0.0339 [−0.0410, −0.0268]    −3.3 [−9.3, +2.8]     +10.1 [−0.6, +19.9]     −5.8 [−13.7, +2.4]   −4.5 [−8.5, −0.4]      +93.2 [+85.4, +100.8]




     Side rule. The bet is placed on YES when pi > qi and on NO when pi < qi . In signed form,
     fi∗ = (pi − qi )/(1 − qi ), where a negative value is a short-YES notional of |fi∗ | (i.e., |fi∗ |/qi
     shares); this is the same trade as spending the side-specific fraction (qi − pi )/qi of wealth on
     NO shares at 1 − qi . The YES fraction is (pi − qi )/(1 − qi ). Both side-specific fractions are at
     most 1, so a value |fi∗ | > 1 is a notional, not leverage. With separate books, the NO fraction uses
     the NO ask: (1 − pi − qi− )/(1 − qi− ). Leverage. Each contract’s fraction is at most 1, but the
     implementation sums the per-outcome fractions of the contracts of one event without a joint budget
     constraint, so the total stake on an event can exceed the bankroll (on the submitted Prophet Arena
     data, up to 34× on a single event). The Kelly columns of Tables 2 and 6 therefore reflect uncapped
     leverage; the capped variant for the submitted data is reported in Section E.1. Compounding. Kelly
     is applied sequentially to one compounding bankroll (compounding is intrinsic to the log-growth
     criterion), whereas every other strategy uses a fresh unit budget. Kelly-Alike is the de-compounded
     analogue under identical fresh-budget accounting and is the like-for-like comparison; the Kelly
     column shows what the criterion itself does under model miscalibration.

Table 6 reports the full comparison of evaluated models across all baseline betting strategies and
the proposed Proper (Brier) strategy. The Kelly criterion exhibits particularly high variance in ROI
because it compounds the bankroll while effectively treating the forecaster’s estimated disagreement
with the market as the true edge. When this edge is poorly estimated, Kelly can substantially oversize
individual positions. A single sufficiently large loss can therefore deplete the bankroll, causing
compounded returns to collapse to −100% for many models.

D.3       Empirical decomposition

Table 7 reports the full decomposition across all models and all evaluated proper betting strategies.
Divergence varies substantially across both models and rules, and often offsets large negative score
gaps, meaning less accurate models can still yield positive ROI. Rules such as Log tend to amplify
divergence, leading to higher upside but also greater dispersion in outcomes, while Brier and
Spherical are comparatively more stable. This reinforces that the mapping from forecasts to returns is
highly rule-dependent, and that profitability hinges as much on how aggressively a strategy exploits
disagreement as on the underlying predictive accuracy.


                                                                                     26

Table 7: ROI decomposition on the expanded dataset (conditioned cut, Section 4.1), where
ROI = ∆S + D for each model and proper scoring rule. Bold denotes significantly positive score
gaps (95% CI above zero), and bold italic denotes significantly positive ROI. Terms are divided by
total cost staked; Log/Sph are the per-contract rules of Section D.2.
Model                             Brier ∆S              Brier D            Brier ROI             Log ∆S                Log D              Log ROI              Sph ∆S                 Sph D             Sph ROI
Gemini 3.1 Pro (B)     +11.7 [+2.4, +21.1] +27.2 [+22.7, +32.1] +38.9 [+27.4, +50.9]   +7.5 [+0.8, +14.0] +20.9 [+18.2, +23.8] +28.4 [+20.4, +36.2] +11.3 [+3.5, +19.5] +21.9 [+18.3, +25.8] +33.2 [+23.9, +42.9]
Claude Fable 5         +12.3 [+3.2, +22.0] +16.7 [+11.8, +22.2] +29.0 [+16.7, +42.7]   +8.6 [+1.3, +15.6] +12.9 [+9.8, +16.5] +21.5 [+12.2, +30.6] +10.2 [+1.4, +18.6] +11.9 [+8.5, +15.9] +22.1 [+11.6, +33.0]
Gemini 3.1 Pro (A)      +8.7 [+3.3, +13.7] +19.2 [+17.0, +21.7] +27.9 [+21.1, +34.3]    +4.8 [+0.8, +8.5] +16.4 [+14.7, +18.2] +21.2 [+16.4, +25.8]   +6.5 [+2.1, +10.8] +13.6 [+12.1, +15.4] +20.1 [+14.9, +25.7]
GPT-5.6 Sol            +10.9 [+1.0, +21.7] +15.9 [+12.1, +21.9] +26.7 [+14.4, +41.4] +10.7 [+3.0, +18.5] +12.6 [+10.1, +16.1] +23.3 [+14.5, +32.4] +12.1 [+3.2, +21.4] +11.4 [+8.5, +15.7] +23.5 [+13.0, +35.8]
Claude Sonnet 5        +10.2 [+0.2, +19.9] +15.8 [+11.8, +20.9] +25.9 [+13.4, +38.9]   +9.1 [+1.9, +16.4] +12.4 [+9.9, +15.6] +21.5 [+13.0, +30.7] +12.3 [+2.9, +21.7] +12.4 [+9.5, +16.4] +24.7 [+13.9, +36.4]
GPT-5.5 (B)            −15.4 [−29.6, −0.4] +32.2 [+25.8, +39.5] +16.8 [+2.3, +33.3]    −9.5 [−20.7, +0.5] +21.2 [+17.9, +24.9] +11.7 [+0.3, +22.2] −11.5 [−23.0, −0.7] +24.4 [+19.4, +30.1] +12.9 [+0.9, +25.0]
GPT-5.5 (C)            −15.6 [−26.3, −5.6] +22.9 [+18.6, +27.3]   +7.3 [−3.3, +17.3] −13.1 [−21.4, −5.5] +18.4 [+15.2, +21.6]    +5.2 [−3.8, +13.9] −14.6 [−23.4, −6.2] +16.5 [+13.4, +20.1]    +1.9 [−6.6, +10.7]
Gemini 3.5 Flash      −26.3 [−39.9, −14.1] +32.2 [+26.1, +39.2]   +5.9 [−4.4, +15.8] −17.4 [−26.8, −8.2] +25.5 [+21.8, +29.8]    +8.1 [−0.5, +16.4] −22.5 [−35.4, −10.3] +27.4 [+21.8, +33.5]   +4.9 [−5.0, +14.8]
Qwen 3.5+ (B)         −58.4 [−68.9, −48.4] +64.0 [+57.7, +70.8]   +5.6 [−2.1, +13.3] −33.1 [−39.6, −27.0] +38.9 [+35.6, +41.8]   +5.8 [−0.6, +11.7] −48.6 [−57.5, −40.5] +48.9 [+43.5, +54.4]    +0.3 [−6.4, +6.5]
Kimi K3                −15.0 [−29.1, −0.7] +19.9 [+15.2, +25.1]   +4.8 [−8.2, +18.4]   −7.4 [−18.9, +3.7] +13.7 [+11.7, +16.0]   +6.4 [−4.6, +17.4] −10.4 [−22.4, +1.5] +14.2 [+10.4, +18.7]    +3.8 [−7.3, +15.3]
GPT-5.4               −65.0 [−82.5, −51.3] +64.8 [+55.1, +79.3]    −0.2 [−7.8, +7.3] −32.0 [−39.2, −24.8] +33.2 [+30.9, +35.7]    +1.2 [−5.4, +8.0] −50.8 [−63.9, −39.1] +50.4 [+42.3, +60.6]    −0.4 [−7.0, +6.8]
GPT-5.5 (D)           −23.8 [−28.9, −18.4] +23.6 [+21.4, +26.1]    −0.2 [−4.6, +4.4] −15.1 [−19.4, −10.7] +16.6 [+15.6, +17.7]    +1.5 [−2.5, +5.7] −18.1 [−22.9, −13.4] +17.4 [+15.6, +19.5]    −0.7 [−4.8, +3.3]
Muse Spark 1.1        −35.3 [−50.4, −19.5] +34.2 [+27.7, +41.1] −1.1 [−15.2, +13.9] −23.5 [−35.1, −11.4] +24.4 [+20.7, +28.1] +0.9 [−10.2, +12.3] −31.1 [−44.6, −17.4] +28.5 [+23.2, +34.6] −2.6 [−14.7, +10.2]
GLM 5.2               −50.3 [−61.5, −39.1] +48.8 [+42.4, +56.0]    −1.4 [−9.2, +6.9] −27.2 [−34.5, −19.8] +27.9 [+25.3, +30.4]    +0.7 [−6.1, +7.4] −38.8 [−47.7, −29.9] +37.2 [+32.1, +42.6]    −1.6 [−8.7, +5.7]
Claude Sonnet 4.6 (A) −50.4 [−58.5, −42.5] +45.3 [+41.0, +49.9]   −5.1 [−11.5, +1.4] −35.9 [−41.6, −29.8] +31.6 [+29.4, +33.7]    −4.3 [−9.7, +1.4] −42.1 [−49.5, −34.9] +35.8 [+32.2, +39.6]   −6.3 [−12.0, +0.0]
Grok 4.5              −37.5 [−50.3, −24.8] +32.0 [+25.1, +39.4]   −5.5 [−17.4, +7.4] −25.0 [−33.6, −16.0] +20.4 [+17.4, +23.6]   −4.6 [−13.6, +4.8] −31.1 [−42.3, −19.7] +25.5 [+20.3, +31.2]   −5.6 [−15.8, +5.4]
Claude Sonnet 4.6 (B) −38.7 [−52.8, −24.4] +32.8 [+26.8, +39.6]   −5.8 [−19.0, +8.5] −34.3 [−45.6, −22.7] +28.0 [+24.6, +31.3]   −6.3 [−16.8, +4.2] −35.1 [−47.4, −23.1] +25.8 [+21.1, +31.2]   −9.3 [−20.9, +2.3]
Gemma 4 31B           −52.4 [−60.9, −43.4] +45.6 [+40.7, +50.7]   −6.8 [−13.2, −0.1] −33.6 [−40.3, −27.0] +29.8 [+27.4, +32.2]    −3.8 [−9.7, +1.8] −41.6 [−49.0, −34.3] +35.8 [+31.8, +40.1]   −5.9 [−11.5, −0.2]




D.4         Synthetic persona generation

For each persona, we generate a synthetic forecast by perturbing the market price by a persona-specific
margin:
                               pi = qi ± mi (clipped to [ε, 1 − ε]),
where mi ≥ 0 is the margin magnitude drawn from a persona-specific distribution, and the sign is
chosen toward the realized outcome with probability ai . A single global offset on ai is calibrated per
persona so that all personas attain the same Brier score within each regime.

Synthetic persona construction. Conservative uses m ∼ Beta(mode = 0.12, conc = 60) with
uniform accuracy a(m) = a0 ; Aggressive uses m ∼ Beta(0.20, 25) with uniform a(m) =
a0 ; Dispersed uses m ∼ Beta(0.10, 6) with linearly declining accuracy a(m) = clip(a0 −
0.20 m, 0.01, 0.99), where m = |p − q| denotes the margin.
In all cases, a0 is calibrated via Brent’s method on mean Brier so that the quadratic score matches the
market within ±0.05 in Regime A/B. The calibrated values are a0 = 0.999/0.073 for Conservative,
0.877/0.338 for Aggressive, and 0.971/0.473 for Dispersed, where the first number corresponds to
Regime A (model beats market) and the second to Regime B (model loses to market). Empirically,
these yield Pr[m ≤ 0.15] = 0.85, 0.58, 0.68 and OLS win-rate slopes of +0.00, −0.01, −0.20,
respectively.
For Brittle, matching the same ∆S (Brier) cannot be achieved with a single linear win-rate schedule:
slopes steep enough to capture the empirical tail decline reduce mean accuracy below the Regime A
target, while flatter slopes eliminate the pattern. We therefore use a two-piece schedule
                                        (︁                                    )︁
                         a(m) = clip a0 − s · max(0, m − τ ), 0.01, 0.99 ,
with τ = 0.20, s = 1.0, and m ∼ Beta(0.12, 20), calibrated to a0 = 0.999/0.223 for Regimes A/B.
In Figure 1b, we visualize this by fitting a linear regression (OLS) for comparability with the other
personas.

D.5         Proper betting rule capital allocation surfaces

The three proper scoring rules we evaluate—Brier, logarithmic, and spherical—differ in how much
capital they allocate to each bet (i.e., the number of shares purchased). Figure 4 visualizes these
weight functions across the full (q, m) plane, where m is the signed margin.
Under the Brier rule, the weight is simply w = |p − q|, so capital scales linearly with divergence
and is independent of q, producing vertical contour lines. As a result, Brier is the most aggressive


                                                                                                      27

strategy at large divergences, concentrating capital where model overconfidence is most pronounced.
In contrast, the per-contract logarithmic rule, w = | log p − log q| on the traded leg, grows sublinearly
in divergence and depends on the price level. The inward curvature of its contours at large margins
reflects this diminishing sensitivity, so weight increases more slowly as divergence grows. This
property belongs to the one-leg, per-contract rule only: the netted standard log bet logit(p) − logit(q)
grows superlinearly and is unbounded as p → 1. The spherical rule lies between these extremes: its
weight is nonlinear in both divergence and price, allocating more than log at moderate divergences—
amplifying smaller, more reliable signals—but less than Brier at extreme divergences. It also exhibits
mild price dependence, with slightly higher weights near q = 0.5, where normalization effects are
weakest.
Generally, Brier favors personas whose accuracy holds across margin sizes (e.g., Conservative), but
in the regime in which all personas can outperform the market in terms of accuracy, the performance
gap is sufficiently large that even less stable personas benefit from linear scaling. For smaller (though
still positive) Brier gaps, sharp deterioration in win rate at higher margins can cause linear scaling to
over-weight large-margin forecasts, leading to outsized losses. In such cases, Log may be preferable
due to its stronger penalization of extreme probabilities.

                                                     Brier                                         Log                                   Spherical
                              0.9




                                                                                                                                  0.40
                              0.8
                                                               0.05




                                                                                                      0.05

                                                                                                                                                                                0.8
                                                                                     0.30




                              0.7




                                                                                                                                                                                 Bet weight (shares)
                                            0.30


                                                                0.10 0.15




                                                                                                          0.10




                                                                                                                           0.15
               Market price




                              0.6                                                                                                                                               0.6
                                                                                                           0.15
                                                 0.20




                                                                                                                             0.20
                              0.5
                                                                                             0.15
                                          0.40




                                                                              0.40




                                                                                                                                                           0.20
                                                                                                             0.20
                                                                                            0.20




                                                                                                                                                                                0.4
                                                                      0.20




                                                                                                                                  0.10
                                                   0.15 0.10




                              0.4




                                                                                                                                                             0.15
                                                                                               0.10




                                                                                                                                    0.30


                                                                                                                                            0.05
                                                                            0.30




                              0.3
                                                                                                                    0.30




                                                                                                                                                                  0.40
                                                                                                                                                                                0.2

                                                                                                                                               0.10 0.05
                              0.2
                                                                                                   0.05
                                                        0.05




                              0.1                                                                                                                                               0.0




                                                                                                                                                                         0.30
                                    0.9 0.6 0.3 0.0 0.3 0.6 0.9 0.9 0.6 0.3 0.0 0.3 0.6 0.9 0.9 0.6 0.3 0.0 0.3 0.6 0.9
                                                 Margin                                       Margin                                       Margin

Figure 4: Per-contract capital allocation (bet weight in shares on one leg) as a function of signed
margin and market price (q, y-axis) for the three proper betting strategies. Warmer colors indicate
larger bets. Gray regions are infeasible (p ∈/ (0, 1)). Contour lines mark constant weight levels. The
negative-margin half of each panel is consistent in shape with the NO-leg weight g ′ (1 − p) − g ′ (q − )
(for Log, larger at high market prices, as the NO leg is). The Brier and Spherical surfaces reproduce
the formulas of Section D.2 in shares; the Log surface’s color scale could not be re-derived from its
formula and should be read qualitatively (sublinear growth, price dependence).


D.6   Mapping empirical forecasters to personas

First, as shown in Table 8, along the margin dimension, models separate into three clear groups: seven
place 75%–85% of bets below 0.15 (Brittle), three distribute more mass across margins (Dispersed,
< 70% below 0.15), and two concentrate over 85% at small margins (Conservative). Second,
Figure 2b confirms the persona assignments along the accuracy consistency dimension. Brittle
models show a steep win-rate slope (β = −6.8), with win rate falling from over 50% to below 30%
by margin 0.50. Dispersed models decline more gradually (β = −3.6), while Conservative models
are essentially flat (β = 0). Here β is the OLS slope in percentage points of win rate per margin
bin (bins of width 1/12 in Figure 2b); per unit margin this is about −0.8 for Brittle and −0.4 for
Dispersed, on the scale of the Consistency column of Table 4.

D.7   Details about the live pilot test

We deploy a portfolio-management version of the forecasting framework of Yang et al. [2025]. The
agent runs on a fixed two-hour cadence; on each cycle it (i) refreshes prices and lifecycle state
for every market it currently tracks, (ii) discovers a batch of new markets, (iii) queries the LLM


                                                                                                      28

Table 8: Language model margin concentration. Entries report the share of bets (%) in each margin
bin. ∆S denotes the aggregate score difference relative to the market. Grayed columns correspond to
high-margin bins with sparse data and are excluded from the win-rate analysis. Shares are rounded to
the nearest integer; ∗ indicates a value that is positive but rounds to +0.000.
     Model                [0,.05) [.05,.15) [.15,.25) [.25,.50) [.50,.70) [.70,.90) [.90,1.0)    ∆S
     GPT-5.2 (High)         61       23        7         5         2          1         1       −0.038
     GPT-5.2 (Base)         59       23        7         6         2          2         1       −0.044
     Grok 4.1 Fast          58       22        7         7         3          2         1       −0.053
     Claude Sonnet 4.5      54       25        8         7         3          2         1       −0.055
     Kimi K2 Thinking       57       24        6         7         2          2         1       −0.053
     DeepSeek V3.2          50       25        8         9         4          3         1       −0.069
     Minimax M2             52       25        8         8         3          3         2       −0.064
     Brittle (avg)          56       24        7         7         3          2         1       −0.054
     LLaMA 4 Maverick       46       21         9        10        5          4         5       −0.115
     Qwen 3 235B            45       21         9        12        5          4         3       −0.106
     DeepSeek R1            37       22        10        14        8          6         5       −0.140
     Dispersed (avg)        43       21        9         12        6          5         4       −0.120
     Gemini 3               81       13        2         1         0          0         2       +0.002
     Claude Opus 4.6        69       20        5         3         1          1         0       +0.000∗
     Conservative (avg)     75       16        4         2         0          0         1       +0.001



forecaster on each eligible market through a standardized prediction context, and (iv) hands the
resulting probabilities to an executor that places limit orders on Kalshi.
A Kalshi market is pulled for analysis on a given cycle if it is open and its close_time lies between
2 and 14 days ahead (we impose a 14-day maximum horizon to facilitate capital turnover and avoid
positions being tied up in long-dated markets). To limit exposure to trading fees and LLM-driven
variance, a market is skipped on a given cycle if the market price has not moved by at least 10¢ since
the last fill; markets we have never traded on are always re-evaluated.
For each eligible market we issue a single forecast call. The model is given the market’s title,
resolution rules, and contemporaneous market data and is asked to return a JSON object containing a
rationale and the probability that the contract resolves YES. We use the same prompting template and
prediction context as Yang et al. [2025]. The deployed forecaster is Gemini 3 Pro with high-effort
thinking and Google Search grounding enabled.


D.7.1   Prediction context and methodology

Let p denote the model’s probability of YES. We do not trade when p lies within the bid-ask band (a
consequence of the nonzero bid-ask spread present in almost all real-world prediction markets), as
this implies no actionable margin.
Whenever a market is traded, we rebalance the position toward the new target τ on each cycle, as
detailed in Section C.3. The rebalancing schedule, the 10¢ re-evaluation threshold, and the horizon
limits are empirical choices without a formal risk-control justification.
All orders are placed as limit orders at the prevailing ask, so execution is not guaranteed: on thin
Kalshi books, a portion of the requested size often remains unfilled at the end of the cycle. Unfilled
orders expire and are cancelled at the next cycle, when updated prices and forecasts produce a new
target. The next-cycle delta is then computed from the positions that actually filled.
Figure 3a reports the performance and trading statistics of the strategy over the evaluation period.
The trading history, which logs the agent’s performance over the trading period, is available here.


                                                    29

D.7.2     Eligibility criteria
Eligibility is determined ex ante; we exclude three categories of markets and halt trading three hours
prior to event resolution, the latter reflecting the reduced informational advantage of LLMs close
to resolution time [Yang et al., 2025]. First, we exclude the M ENTIONS category, where contracts
resolve based on unstructured public statements (e.g., “will X mention Y”), as we find that LLMs
perform substantially worse on these questions in tests over publicly available data released by Yang
et al. [2025]. Second, we exclude events for which a Kalshi market’s listed close_time is more than
one hour after the true resolution time of the event,7 creating a mismatch between the LLM’s belief
about market closure and the actual outcome realization.
Beyond these criteria, we also dropped one market because its resolution rule was underspecified. We
have contacted Kalshi about contracts of this kind, and we view such situations as an artifact of the
novelty of prediction markets that will phase out as venues mature and resolution-rule conventions
standardize; this is not a limitation of our betting strategy but of the underlying contract specification.
The event was titled “What will be the top AI model this month?” and the published resolution rule
reads in full: “If claude-opus-4-6-thinking is the top-ranked AI model on Apr 30, 2026 at 10:00
AM ET, then the market resolves to Yes.” The rule does not specify which leaderboard, benchmark, or
evaluation suite determines “top-ranked,” nor does it name the operator that produces such a ranking.
Furthermore, plausible benchmarks—LMArena, Artificial Analysis, the Open LLM Leaderboard,
MMLU, etc.—can even disagree on a given day, so the market’s outcome is determined by the market
operator’s discretionary choice of ranking source rather than by any externally verifiable fact. We
therefore treat this market as failing the resolution-clarity precondition for forecasting and exclude it
from the agent’s eligible set.8

D.7.3     Case studies
We present two representative case studies from the live run to illustrate how the proposed strategy
operates in practice, covering both the decision-making process and the resulting performance. The
frozen trade export (Section E.4) lists the Executive Order trades of Case 1 on April 22–24, 2026 and
the SPR trades of Case 2 on March 28–31, 2026, both inside the March 24–May 7 window.

Case 1: Weekly Executive Order count (KXEOWEEK-26APR25-0). This contract asked whether the
President of the United States would sign more than 0 Executive Orders between April 19–25, 2026.
By the time the agent first evaluated the market on April 21, public news cycles were dominated by a
recent executive order (EO) accelerating medical treatments for serious mental illness, and Kalshi
traded YES at 0.77. Gemini 3 priced YES essentially in line with the market, but on April 22 issued
a BUY_NO signal with the rationale:

          “That specific Executive Order (accelerating medical treatments for serious mental illness)
          was signed on Saturday, April 18, which falls just outside the April 19–25 window. No
          new Executive Orders have been signed so far between April 19 and April 22, leaving only
          three days in the market period. The current prediction market probability of 66% is likely
          inflated by traders conflating the April 18 signing with this week’s news cycle, so the true
          probability of an additional EO being signed in the remaining window is materially lower.”

After eight prior forecasts in which model and market had agreed on pyes ≈ 0.77, the model’s pyes
collapsed to 0.31 in a single cycle while Kalshi’s yes_ask still sat at 0.66, opening a 35-cent edge
on the NO side. The strategy converted that edge into 35 NO shares at $0.37 per share.
As the market then drifted in the model’s direction over the following five days—first to no_ask =
0.68 on April 24, then to no_ask = 0.99 by April 27—the position was gradually reduced as the
   7 Kalshi’s close_time is the trading deadline and does not always coincide with when the underlying event resolves.

While these align for most events, some have a close_time set hours or days after the outcome is publicly known. This
discrepancy is observable ex ante via a field in the API named the expected_expiration_time, which indicates the event’s
resolution time.
    8 Subsequent monthly versions of this contract now explicitly specify the LMArena leaderboard as the resolution source.




                                                            30

edge decayed. Rather than holding a fixed exposure, the rebalancer continuously reassessed whether
additional upside remained. It sold part of the position as soon as the mispricing meaningfully
narrowed, selling 7 shares at $0.67 (+$1.87), and later unwound most of the remaining exposure
near certainty at $0.98 (+$4.35), where further gains were negligible.
The remaining 23 shares, accumulated at an average cost of $0.43, were held into resolution: the
President signed zero Executive Orders that week, the contract resolved NO, and the residual position
paid out at $1.00 per share for an additional +$13.01. The per-market net P&L of +$19.23 on a
peak cost basis of $15.21 (+126%) reflects gains accrued both through early liquidation at improving
prices and through the final resolution payoff.

Case 2: U.S. Strategic Petroleum Reserve level (KXSPRLVL-26APR01-T415). This contract asked
whether the U.S. Strategic Petroleum Reserve (SPR) level on April 1, 2026, would be above 415
million barrels. The reserve had been stable at 415.44 million barrels for several weeks, but on
March 11 the Department of Energy announced a 172-million-barrel emergency drawdown, which
led the market to price in a high probability of the level falling below 415.
By March 28, Gemini 3 was already assigning low probability to YES (around 0.13), and the agent
initially accumulated NO positions. However, on March 30 at 14:06 UTC, the agent reversed sharply
after identifying a timing mismatch in how the data is measured. It recognized that the EIA Weekly
Petroleum Status Report records inventory as of 7:00 a.m. on Fridays, while the early phase of the
announced drawdown had not yet been formally recorded in contract awards or physical accounting
at that cutoff:
         “The Department of Energy did not award the initial contracts for the first 45.2 million barrels
         until Friday, March 27. The EIA’s Weekly Petroleum Status Report measures inventory
         strictly as of 7:00 a.m. on Fridays, meaning any physical shipments that commenced later
         that day will not be captured in the data for the week ending March 27. Consequently, the
         SPR level—which has held perfectly steady at 415.44 million barrels for several weeks—will
         almost certainly print above 415 in the upcoming release.”

In other words, although the drawdown had been announced, it had not yet entered the official
measurement window used for settlement, so the upcoming report would still reflect the pre-drawdown
level.
Acting on this insight, the agent closed its NO position and bought 81 YES shares at $0.12. The
following day, the EIA release confirmed the SPR level remained at 415.44 million barrels, and the
contract repriced to $0.87, allowing the agent to sell the full position for a +$60.75 profit on that leg
alone (a +625% return).
After accounting for earlier position adjustments and small late-cycle bets, the net realized P&L
was +$45.65 on a $10.92 cost basis. The key driver of performance was not disagreement about the
drawdown itself, but the agent’s correct identification of the measurement cutoff: it exploited the fact
that announced changes had not yet entered the reporting window used for settlement.

D.8   Profitability at extreme margins

While most large-margin bets are wrong (Table 9 shows a win rate ≪ 50% in every high-margin bin
for every persona), the ROI can remain positive because the payoff on the rare correct bets scales
sharply with margin. In these extreme bins, favorable prices mean that a small number of correct,
high-conviction bets can more than offset the many losses, yielding positive returns despite low
directional accuracy. This effect is most pronounced in the [0.70, 0.90) bin for Conservative personas,
where even a handful of correct predictions drives substantial gains. We highlight two such cases
below from Claude Opus 4.6 and Gemini 3. Both are drawn from the offline (backtested) dataset, not
from the live deployment of Section 4.3.

Case 1: Kirk Cousins’s next team (KXNEXTTEAMNFL-26KCOUSINS). This 32-way market asked
which NFL team Kirk Cousins would sign with after his March 11, 2026, release by the Atlanta


                                                       31

Table 9: Per-bin profitability at high margins (|p − q| ≥ 0.50). For each persona and each margin bin,
we report the share of total bets (%), directional win rate, and ROI under the corresponding scoring
rule (Log for Brittle / Dispersed, Brier for Conservative).
                       Persona         Bin           Share (%)        Win %          ROI (%)
                                       [.50, .70)                3          16.2       −17.3
                       Brittle         [.70, .90)                2           7.0       −57.4
                                       [.90, 1.0)                1          15.6      +191.6
                                       [.50, .70)                6          34.3        +0.3
                       Dispersed       [.70, .90)                5          14.3       −25.5
                                       [.90, 1.0)                4           2.7       −57.9
                                       [.50, .70)                0          17.6       +25.8
                       Conservative    [.70, .90)                0          10.5      +197.8
                                       [.90, 1.0)                1           2.9       +76.3


Table 10: Per-market Brier-strategy economics for two extreme-margin case studies. pyes is the
model’s predicted probability for YES; qyes is the YES-side ask price; y is the realized outcome.
Weight is the margin |p − qyes |.
    Market (Kalshi ID)              Predicted       Resolved         pyes     qyes     y   Weight     ROI (%)
           Case 1: Kirk Cousins’s next team – “Stays with Atlanta or Retires” (Claude Opus 4.6)
    Stays with Atlanta or retires   2026-03-11      2026-03-25       0.03    0.78     NO       0.75    +21%
                   Case 2: Rain in Dallas, January 2026 – “Above 2 inches” (Gemini 3)
    Above 2 inches                  2026-01-25      2026-02-01       0.22    0.98     NO       0.76   +1900%


Falcons. On the “Stays with Atlanta or Retires” contract, Kalshi traded YES at 0.78, while Claude
Opus 4.6 assigned p = 0.03, an implied disagreement of 0.75. Its rationale (recorded the same day,
2026-03-11):
        “Kirk Cousins is being released March 11, 2026 and wants to play. The Arizona Cardinals
        have the clearest QB vacancy after releasing Kyler Murray, with strong scheme fit under
        new HC Mike LaFleur (Shanahan/McVay system). Multiple insiders from NBC Sports, SI,
        and PFT have identified Arizona as the top landing spot, with Cousins offering a bridge
        starter option alongside weapons like Marvin Harrison Jr. Pittsburgh is the main alternative
        if Rodgers retires, while most other QB-needy teams (Vikings targeting Murray, Dolphins
        signed Willis, Jets got Geno Smith) have already addressed the position. Cousins may take
        his time signing, but Arizona’s need is clear and urgent.”

The model’s edge here is real-time news synthesis: same-day reports confirming Cousins’s intent to
keep playing, combined with insider coverage identifying Arizona as the destination, and elimination
of competing QB-needy teams that the market price had implicitly assumed were still in play. Cousins
did not remain in Atlanta and did not retire. Under the Brier strategy, the position bought 0.75 NO
shares at $0.83, costing $0.622; the contract resolved NO, paying $0.75, for a return of +21%.

Case 2: Rain in Dallas, January 2026 (KXRAINDALM-26JAN). This 7-way ladder market asked
about the cumulative January precipitation in Dallas. On the “Above 2 inches” contract, Kalshi
priced YES at 0.98 (with NO at 0.05), while Gemini 3 assigned p = 0.22. Its rationale (recorded
2026-01-25):
        “NWS data confirms recorded precipitation of 0.48 inches through Jan 23, with a winter
        storm forecast to add ∼0.5–0.8 inches of liquid equivalent, making the total likely to reach
        1.0–1.5 inches. The provided market data was discounted due to internal inconsistencies
        (P(>3) > P(>2)) and contradiction with verified meteorological reports. Probabilities favor


                                                       32

         exceeding 1 inch but decline sharply for 2+ inches given the dry start to the month and
         limited remaining forecast precipitation.”

The actual January total fell short of two inches. The Brier strategy bought 0.76 NO shares at $0.05,
staking $0.038 and paying out $0.76—a return of +1900%. Two factors made the disagreement
actionable: (i) verifiable third-party meteorology directly contradicted the market’s near-certainty,
and (ii) the model identified an internal inconsistency in the order book—specifically, the market’s
probability for > 3 inches was greater than that for > 2 inches, violating monotonicity (due to
factors such as thin liquidity or delayed updates across related contracts). By detecting this structural
mismatch, the model effectively inferred that at least one of the prices must be miscalibrated, and
correspondingly discounted the market signal rather than treating it as fully informative.
In both cases, the model’s advantage stems from combining verifiable public data with effective
information synthesis. The models identify and integrate disparate signals—real-time reporting
(Cousins), structured third-party data (NWS)—into coherent forecasts that the market had not yet
fully incorporated. The Dallas precipitation case further illustrates an additional capability: detecting
and reasoning about internal inconsistencies in market prices themselves.
These examples suggest that LLM forecasters are particularly well-suited to settings with a large,
readily available body of public information that is dispersed across sources, or where market prices
contain internal inconsistencies. In these environments, LLMs can aggregate, cross-reference, and
reconcile information more efficiently than humans, forming a coherent view faster than the market
updates.


E     Analyses added after review

This section reports analyses added after peer review. They address four questions: how much
statistical uncertainty surrounds the offline comparison (Section E.1); whether proper betting remains
competitive against stronger heuristic baselines that reduce exposure when the forecaster is uncertain
(Section E.2); whether the offline results survive execution frictions and whether a few tail trades drive
them (Section E.3); and how robust the live-deployment result is (Section E.4). Finally, Section E.5
repeats the offline comparison on a second, larger data source.


E.1   Statistical uncertainty for the offline comparison

Resampling unit. Tables 2 and 3 of the submitted version report ROIs on the Prophet Arena data;
Tables 11 and 12 reproduce∑︁  them with intervals.
                                          ∑︁       These ROIs, and those of the expanded counterparts,
are ratios of sums, ROI = i profiti / i costi , not means of per-bet returns. Moreover, contracts
within one event are mutually exclusive and therefore dependent. We estimate uncertainty with an
event-clustered bootstrap: we resample events with replacement (B = 6,000), carry every contract of
a drawn event together, and recompute each statistic on the resample. Standard errors are standard
deviations of the resampling distribution, and 90% intervals are point ± 1.645 SE unless stated
otherwise. Resampling individual contracts instead of events understates the standard error by 24% at
the median across models (up to 1.8×), because it treats the roughly 2,300 contracts as independent
when the effective sample size is the number of events. Clustering more coarsely than the event (by
market series; 53% of the events in the subset are NBA game markets) does not widen the intervals
further, so the event is the appropriate unit.

Construction of the standardized subset. The submitted version compares models on a standardized
subset of the Prophet Arena data. It starts from the intersection of events forecast by all compared
models (205 events), from which 11 events were removed by a greedy procedure until Gemini 3 and
Claude Opus 4.6 both attain a relative Brier score of at least +0.001 against the market, leaving 194
events and 2,345 contracts (of which 2,344 carry a nonzero bid-ask spread; median spread 2¢). On
the full 205-event intersection no model attains a positive relative Brier score.


                                                   33

Table 11: Submitted Table 2 (Prophet Arena standardized subset) with event-clustered 90% con-
                                      ∑︁ ROI in %; ∆S in Brier units. The Kelly column reports
fidence intervals (mean [lower, upper]).
the no-leverage capped Kelly rule ( i fi ≤ 1 per event) with a bounded percentile interval from
without-replacement event subsamples, because the leveraged variant used in the original column has
no finite standard error (see text). Bold marks the best ROI per row.
Model                                              ∆S             Proper                  Max (Mkt)                 Max (Grp)               Inv-Margin                 Kelly-Alike               Kelly (capped)

Claude Opus 4.6         +0.0016 [−0.0037, +0.0069] +22.1 [+8.8, +35.4]                 +5.0 [−2.3, +12.3]      −14.0 [−32.6, +4.6]       −3.5 [−9.4, +2.4]        +10.9 [+4.6, +17.2]          −99.7 [−99.9, −90.6]
Gemini 3                +0.0008 [−0.0021, +0.0037]         +8.1 [−2.2, +18.4]          +1.3 [−6.3, +8.9]       −0.1 [−24.5, +24.3]        +0.7 [−8.5, +9.9]         +1.8 [−3.8, +7.4]          +4.7 [−56.7, +170.4]
GPT-5.2 (Base)         −0.0347 [−0.0551, −0.0143] +4.5 [−13.1, +22.1]                  +2.4 [−5.3, +10.1]      −14.9 [−31.6, +1.8]        +1.9 [−3.8, +7.6]        −0.1 [−7.3, +7.1]        −100.0 [−100.0, −100.0]
LLaMA 4 Maverick −0.0450 [−0.0645, −0.0255] −13.7 [−31.2, +3.8] −4.1 [−13.5, +5.3]                             −15.5 [−36.6, +5.6] −4.0 [−13.9, +5.9] −10.0 [−18.3, −1.7] −100.0 [−100.0, −100.0]
Grok 4.1 Fast          −0.0462 [−0.0650, −0.0274] −11.6 [−31.6, +8.4] −7.8 [−14.9, −0.7] −26.4 [−41.0, −11.8] −7.0 [−14.8, +0.8]                                  −6.3 [−15.1, +2.5] −100.0 [−100.0, −100.0]




Table 12: Submitted Table 3 (Prophet Arena standardized subset) with event-clustered 90% confi-
dence intervals. All quantities in ROI units (%), with ∆S + D = ROI holding in every resample.
                                                Brier                                                                 Log                                                          Spherical

Model                       ∆S                      D                    ROI                    ∆S                    D                   ROI                    ∆S                     D                   ROI

Claude Opus 4.6     +3.2 [−10.5, +16.9]    +17.8 [+12.9, +22.7]   +21.0 [+7.7, +34.3] +4.5 [−5.2, +14.2]      +16.9 [+9.0, +24.8] +21.4 [+10.0, +32.8]   −1.3 [−12.8, +10.2]    +10.1 [+6.6, +13.6]   +8.8 [−2.1, +19.7]
Gemini 3             +4.0 [−6.0, +14.0]     +5.0 [+3.9, +6.1]     +9.0 [−1.3, +19.3]     +3.9 [−5.8, +13.6]    +5.0 [+3.6, +6.4]   +8.9 [−1.1, +18.9]     −2.4 [−11.6, +6.8]     +2.9 [+2.0, +3.8]    +0.4 [−8.3, +9.1]
GPT-5.2 (Base)     −108.4 [−196.3, −20.5] +112.7 [+29.4, +196.0] +4.3 [−13.3, +21.9] −5.8 [−22.0, +10.4] +15.9 [+12.5, +19.3] +10.1 [−6.0, +26.2]        −52.7 [−91.8, −13.6]   +46.7 [+8.1, +85.3]   −6.0 [−21.3, +9.3]
LLaMA 4 Maverick −123.7 [−188.9, −58.5] +110.6 [+49.1, +172.1] −13.1 [−30.6, +4.4] −21.0 [−40.3, −1.7] +20.2 [+15.0, +25.4] −0.8 [−18.6, +17.0]          −53.3 [−82.5, −24.1]   +38.5 [+10.5, +66.5] −14.8 [−23.2, −6.4]
Grok 4.1 Fast      −137.4 [−222.1, −52.7] +128.3 [+50.6, +206.0] −9.1 [−29.1, +10.9] −20.3 [−37.9, −2.7] +23.8 [+15.8, +31.8] +3.5 [−17.4, +24.4] −89.3 [−137.5, −41.1] +74.3 [+29.5, +119.1] −15.0 [−27.2, −2.8]




What the intervals show. In the strategy comparison of Table 11, only one ROI cell is separated
from zero at the 90% level: proper (Brier) betting on Claude Opus 4.6, with interval [+8.8, +35.4].
The relative Brier score of the two strongest models straddles zero, while that of the weaker models
is significantly negative. Because per-event returns are heavy-tailed and only 194 events are available,
the fine-grained ranking of models in the middle of the table is not statistically supported. Relative
claims are better identified than absolute ones: evaluating the difference in ROI between two strategies
on the same resampled events cancels the common event draw. Under this paired test, proper betting
on Claude Opus 4.6 beats Max (Mkt), Inv-Margin, and Max (Grp) by +17, +26, and +36 ROI points
respectively, with 95% intervals excluding zero, and its proper-betting ROI significantly exceeds
that of the six weakest models. In Table 12, the Brier score-gap and divergence terms of the weaker
models are large and offsetting, so the individual terms carry uncertainty of ±50 ROI points or
more even though their sum is tight (±10). The Log decomposition is the most precisely estimated.
Tables 13 and 14 give the corresponding standard errors for all twelve models.9

The Kelly column. The Kelly baseline in the submitted Table 2 sums independent per-outcome
Kelly fractions fi = (pi − qi )/(1 − qi ) within an event without a joint budget constraint and lets
the resulting stake exceed the bankroll. On these data the summed fractions reach 34× the bankroll
on a single event for Claude Opus 4.6, so the −99.9% entries are a consequence
                                                                            ∑︁        of leverage rather
than of the Kelly criterion itself. Capping deployment at the bankroll ( i fi ≤ 1 per event) gives
the values reported in Table 11: Gemini 3 becomes marginally profitable (+4.7%), Claude Opus 4.6
still loses 99.7%, and every other model is ruined. Kelly compounds a rolling bankroll, so its return
is a terminal-wealth statistic that is not comparable cell-for-cell with the per-bet ROI of the other
columns, and resampling events with replacement duplicates the few decisive events and inflates the
tails multiplicatively; we therefore report a percentile interval from without-replacement subsamples,
floored at −100%. Half-Kelly is identical to Kelly-Alike on the per-bet basis, since halving every
stake cancels in a ratio of sums; on the compounded basis it does not rescue the strategy (most
models are still ruined). We keep the leveraged column in the main tables and state this caveat in
their captions.


    9 The strategy tables and the decomposition tables are produced by two scripts whose greedy drop steps select slightly

different events, which is why proper betting on Claude Opus 4.6 appears as +22.1% in Tables 11 and 13 and as +21.0% in
Tables 12 and 14, and Inv-Margin as −3.5% here and −4.6% in Table 15. The differences are within one standard error.


                                                                                                         34

Table 13: ROI (%) ± event-clustered standard error for all twelve evaluated models on the standard-
ized subset. ∆S is the relative Brier score. The leveraged Kelly baseline has no finite standard error
and is omitted (see Table 11 for the capped variant).
Model                            ∆S          Proper          Max (Mkt)          Max (Grp)         Inv-Margin         Kelly-Alike

Claude Opus 4.6           +0.0016 +22.1 ± 8.1 +5.0 ± 4.4 −14.0 ± 11.3 −3.5 ± 3.6 +10.9 ± 3.8
Gemini 3                  +0.0008 +8.1 ± 6.2 +1.3 ± 4.6 −0.1 ± 14.8 +0.7 ± 5.6 +1.8 ± 3.4
GPT-5.2 (Base)            −0.0347 +4.5 ± 10.7 +2.4 ± 4.7 −14.9 ± 10.1 +1.9 ± 3.5 −0.1 ± 4.4
Claude Sonnet 4.5         −0.0426 −3.5 ± 8.0 +1.2 ± 3.9 −19.8 ± 8.1 +1.4 ± 3.1 +0.7 ± 2.9
LLaMA 4 Maverick          −0.0450 −13.7 ± 10.6 −4.1 ± 5.7 −15.5 ± 12.8 −4.0 ± 6.0 −10.0 ± 5.0
GPT-5.2 (High)            −0.0460 −2.4 ± 9.7 −1.6 ± 4.1 −13.3 ± 10.6 −1.9 ± 3.7 −1.0 ± 3.4
Grok 4.1 Fast             −0.0462 −11.6 ± 12.2 −7.8 ± 4.3 −26.4 ± 8.9 −7.0 ± 4.7 −6.3 ± 5.4
DeepSeek V3.2             −0.0466 −12.2 ± 9.4 −7.3 ± 4.9 −30.2 ± 7.0 −5.1 ± 4.2 −5.8 ± 4.3
Kimi K2 Thinking          −0.0492 −9.5 ± 9.6 −3.1 ± 4.1 −24.3 ± 8.0 +1.5 ± 3.6 −2.5 ± 3.2
Minimax M2                −0.0537 +1.3 ± 12.6 −4.0 ± 5.4 −22.8 ± 8.4 −6.5 ± 6.2 −3.9 ± 9.1
DeepSeek R1               −0.0636 −20.3 ± 8.6 −7.6 ± 4.7 −25.4 ± 9.4 +0.7 ± 3.6 −9.6 ± 3.4
Qwen 3 235B               −0.0838 −13.3 ± 13.4 −5.3 ± 5.7 −14.8 ± 11.7 +12.2 ± 7.2 −9.3 ± 6.2



Table 14: Decomposition of ROI (%) into score gap ∆S and Bregman divergence D, ± event-
clustered standard error, for all twelve models on the standardized subset.
                                  Brier                                   Log                                Spherical

Model                ∆S             D            ROI          ∆S           D           ROI         ∆S            D           ROI

Claude Opus 4.6    +3.2 ± 8.3    +17.8 ± 3.0 +21.0 ± 8.1 +4.5 ± 5.9 +16.9 ± 4.8 +21.4 ± 6.9 −1.3 ± 7.0 +10.1 ± 2.1 +8.8 ± 6.6
Gemini 3           +4.0 ± 6.1    +5.0 ± 0.7   +9.0 ± 6.2   +3.9 ± 5.9   +5.0 ± 0.8 +8.9 ± 6.1 −2.4 ± 5.6      +2.9 ± 0.6  +0.4 ± 5.3
GPT-5.2 (Base)    −108.4 ± 53.4 +112.7 ± 50.7 +4.3 ± 10.7 −5.8 ± 9.9 +15.9 ± 2.1 +10.1 ± 9.8 −52.7 ± 23.7 +46.7 ± 23.5 −6.0 ± 9.3
Claude Sonnet 4.5 −111.2 ± 39.9 +110.2 ± 36.9 −0.9 ± 8.0 −10.0 ± 7.7 +17.6 ± 2.1 +7.5 ± 7.2 −63.4 ± 23.8 +59.9 ± 22.0 −3.6 ± 6.0
LLaMA 4 Maverick −123.7 ± 39.6 +110.6 ± 37.4 −13.1 ± 10.6 −21.0 ± 11.7 +20.2 ± 3.2 −0.8 ± 10.8 −53.3 ± 17.7 +38.5 ± 17.0 −14.8 ± 5.1
GPT-5.2 (High)    −159.2 ± 66.2 +159.5 ± 61.0 +0.3 ± 9.7 −13.1 ± 12.7 +21.9 ± 9.1 +8.8 ± 7.6 −85.9 ± 37.1 +81.2 ± 34.5 −4.6 ± 7.7
Grok 4.1 Fast     −137.4 ± 51.5 +128.3 ± 47.2 −9.1 ± 12.2 −20.3 ± 10.7 +23.8 ± 4.9 +3.5 ± 12.7 −89.3 ± 29.3 +74.3 ± 27.2 −15.0 ± 7.4
DeepSeek V3.2     −116.4 ± 38.5 +107.3 ± 35.3 −9.1 ± 9.4 −18.0 ± 9.6 +18.7 ± 2.9 +0.7 ± 8.4 −64.3 ± 21.1 +53.8 ± 20.0 −10.5 ± 6.5
Kimi K2 Thinking −123.7 ± 45.7 +115.4 ± 42.3 −8.3 ± 9.6 −21.5 ± 8.1 +20.4 ± 3.2 −1.2 ± 7.8 −71.4 ± 25.5 +65.0 ± 24.1 −6.4 ± 6.8
Minimax M2        −138.7 ± 55.8 +137.6 ± 49.9 −1.1 ± 12.6 −10.9 ± 9.4 +19.8 ± 3.0 +8.9 ± 10.3 −87.6 ± 28.1 +70.7 ± 19.9 −17.0 ± 15.8
DeepSeek R1       −138.9 ± 37.1 +117.6 ± 35.4 −21.3 ± 8.6 −35.5 ± 8.8 +22.9 ± 3.6 −12.6 ± 8.2 −74.4 ± 21.8 +55.7 ± 21.4 −18.7 ± 6.2
Qwen 3 235B       −148.1 ± 45.1 +138.1 ± 41.3 −9.9 ± 13.4 −47.1 ± 23.3 +44.6 ± 15.9 −2.4 ± 11.7 −89.4 ± 29.1 +75.5 ± 27.5 −13.8 ± 9.4




E.2     Stronger exposure-reducing baselines

The heuristic baselines of Section 4.1 do not explicitly reduce exposure when the forecaster is
uncertain. We therefore compare proper (Brier) betting against a family of simple rules that do,
all evaluated on the same standardized subset with the same within-spread mask and the same
event-clustered bootstrap. Writing ei = |pi − qi | for the margin on the positive-edge side and
H(p) = −p ln p − (1 − p) ln(1 − p) for the binary entropy of the forecast, the rules are:

• Cap-Edge(κ): wi = min(ei , κ), proper betting with a ceiling on any single stake, so that extreme
  disagreements with the market are not fully trusted.
• Conf-Prop and Conf2 -Prop: wi = ei |2pi − 1| and wi = ei (2pi − 1)2 , proper betting scaled
  down toward coin-flip forecasts.
• Conf-Gate(τ ): proper betting only when |2pi − 1| ≥ τ , otherwise abstain.
• Divide-Entropy: wi = ei /H(pi ), proper betting scaled up by forecast confidence.
• Certainty: wi = |2pi − 1|, sizing by confidence alone.
• Half-Kelly, with deployment capped at the bankroll.


                                                                35

Table 15: ROI (%) ± event-clustered standard error of proper betting and three exposure-adjusting
rules on the standardized subset. Inv-Margin is the baseline of Section 4.1; Divide-Entropy and
Certainty increase exposure with forecast confidence.
Model                       Proper           Inv-Margin     Divide-Entropy      Certainty |2p − 1|

Claude Opus 4.6         +21.0 ± 8.1  −4.6 ± 3.6             +37.7 ± 26.2           +4.3 ± 3.7
Gemini 3                 +9.0 ± 6.3  +1.6 ± 5.6              +1.0 ± 1.7            +0.4 ± 3.9
GPT-5.2 (High)           +0.3 ± 9.8  −2.9 ± 3.6             −45.8 ± 21.1           −3.3 ± 3.1
GPT-5.2 (Base)          +4.3 ± 10.7  +2.0 ± 3.4             −100.0 ± 48.7          −4.3 ± 3.6
Kimi K2 Thinking         −8.3 ± 9.6  +1.4 ± 3.6              +9.8 ± 16.9           −3.4 ± 2.9
Grok 4.1 Fast           −9.1 ± 12.2  −3.3 ± 4.7             −24.2 ± 29.3           −7.6 ± 3.5
Claude Sonnet 4.5        −0.9 ± 7.8  +1.8 ± 3.1              −8.1 ± 41.6           +0.3 ± 2.3
DeepSeek V3.2            −9.1 ± 9.4  −7.2 ± 4.2              +14.2 ± 6.3           −8.4 ± 3.5
Qwen 3 235B             −9.9 ± 13.4 +12.2 ± 7.2             −22.2 ± 23.0           −10.6 ± 4.2
LLaMA 4 Maverick        −13.1 ± 10.6 −3.2 ± 6.0             −13.0 ± 11.3           −9.1 ± 4.2
Minimax M2              −1.1 ± 12.5  −7.2 ± 6.1             −41.1 ± 34.5           −7.1 ± 5.4
DeepSeek R1             −21.3 ± 8.7  −0.9 ± 3.6             −40.0 ± 14.7           −10.6 ± 2.9

Mean                         −3.2               −0.9             −19.3                 −4.9



Table 16: Proper betting versus Cap-Edge at the in-sample optimal cap κ∗ = 0.27 (ROI, %). Leave-
one-model-out cross-validation selects κ ∈ [0.25, 0.29] in every fold; the held-out mean ROI of
−0.58 matches the in-sample −0.47. The pooled gain of +2.7 points over proper betting (95%
event-clustered CI [+0.4, +5.1]) comes entirely from the weaker forecasters; on the one model that
is reliably profitable the cap costs return.
                         Model                Proper   Cap-Edge(0.27)     ∆

                         Claude Opus 4.6      +21.0            +18.9    −2.0
                         Gemini 3              +9.0             +9.0     0.0
                         GPT-5.2 (High)        +0.3             +3.8    +3.5
                         GPT-5.2 (Base)        +4.3             +7.1    +2.8
                         Claude Sonnet 4.5     −0.9             +3.0    +3.9
                         Kimi K2 Thinking      −8.3             −6.1    +2.2
                         DeepSeek V3.2         −9.1             −5.5    +3.6
                         Qwen 3 235B           −9.9             −4.4    +5.5
                         LLaMA 4 Maverick     −13.1             −5.6    +7.5
                         DeepSeek R1          −21.3            −16.0    +5.3




Findings. The two families behave in opposite ways. Rules that reduce exposure on near-coin-flip
forecasts hurt, and they hurt monotonically in their aggressiveness: the mean ROI over the twelve
models falls from −3.2 for proper betting to −7.6 for Conf-Prop and −8.8 for Conf2 -Prop, and
Conf-Gate degrades from −3.9 at τ = 0.05 to −6.7 at τ = 0.2 and −10.4 at τ = 0.4. Rules that
increase exposure with confidence hurt more: Divide-Entropy concentrates capital on the forecasts
with the most extreme probabilities, which is exactly where the models are least calibrated, giving
a mean of −19.3 and ruining GPT-5.2 (Base); sizing by certainty alone discards the margin signal
and gives −4.9. Under the paired test, proper betting is significantly worse than any one of these
rules in at most one of the twelve models, and on Claude Opus 4.6 it is significantly better than the
certainty-weighted rules.


                                                  36

Rules that cap large disagreements behave differently. Cap-Edge is a statistical tie with proper
betting in all twelve models at any κ between 0.03 and 0.25, and at the cross-validated κ∗ ≈ 0.27
it improves the pooled mean by 2.7 points (Table 16); Inv-Margin has the best pooled mean of all
rules (−0.9). Both gains come from damage control on weak forecasters, whose large disagreements
with the market are mostly errors, and both rules give up return on the profitable models (Claude
Opus 4.6: +21.0 under proper betting versus −4.6 under Inv-Margin and +18.9 under Cap-Edge).
In short, the profit lives in the margin |p − q| rather than in how confident the forecast sounds. With a
well-calibrated forecaster, uncapped proper betting is the best rule tested, and the value of an exposure
cap grows with how untrustworthy the forecaster is. Half-Kelly capped at the bankroll ruins most
models (mean −89) and is not competitive.


E.3   Execution frictions and tail concentration

The archived data record top-of-book quotes (best bid and ask, top-level size) and cumulative volume
at the time of each forecast, but not the full depth of the order book, so a literal multi-level book
walk cannot be reconstructed. The markets on which bets are placed are liquid (median spread 1¢,
median volume 2,170 contracts), so we stress the results with a parametric execution model: every
bet already pays the ask, and we add a fixed slippage of 3¢ or 5¢ to the paid price, applied before the
betting decision so that bets with a margin smaller than the slippage drop out.


Table 17: Mean ROI (%) across the twelve models under added slippage, and the ROI of proper
betting for the two profitable models. Slippage does not reorder the strategies; proper betting, which
takes the largest positions, degrades fastest on the losing models and is nearly unchanged on the
profitable ones.
                                 Mean over 12 models                                      Proper

Slippage   Proper    Max (Mkt)     Max (Grp)      Inv-Margin     Kelly-Alike     Claude Opus 4.6   Gemini 3

0¢         −3.2        −1.2          −17.8            +0.5             −1.1           +21.0         +9.0
+3¢        −17.8       −3.6          −25.1            −0.7             −1.9           +20.5         +9.0
+5¢        −27.0       −4.4          −30.9            −0.7             −2.3            —             —




Table 18: Tail concentration of proper-betting returns (ROI, %) after removing the k most profitable
trades out of roughly 600–800 per model. The ten largest winning trades account for 30–40% of
gross winning P&L.
                         Model               All trades   Drop top 5    Drop top 10

                         Claude Opus 4.6        +21.0         +12.9            +8.4
                         Gemini 3                +9.0          +2.6            −3.4
                         GPT-5.2 (Base)          +4.3          −6.4           −12.9



Two conclusions follow. The positive returns of the well-calibrated forecasters are not an artifact
of frictionless execution: Claude Opus 4.6 moves from +21.0% to +20.5% at +3¢ and Gemini 3
is unchanged, and Claude Opus 4.6 remains profitable after its ten best trades are removed. The
pooled picture is less favorable to proper betting: by the mean over all twelve models it ranks fourth
of five at every slippage level, because the edge-damping baselines barely deploy capital and so
have little to lose, whereas proper betting takes edge-sized positions on models that are worse than
the market. The returns of Gemini 3 and GPT-5.2 (Base) are also tail-dependent. The defensible
statement is the per-model one: for a forecaster that beats the market, proper betting converts the
edge into money and does so robustly to slippage; for a forecaster that does not, no allocation rule
helps and the low-exposure heuristics simply lose less.


                                                     37

E.4   Live deployment: uncertainty, concentration, and attribution

The deployment ran from 24 March to 7 May 2026 (45 calendar days, hence 45 NAV marks and
44 daily returns), with trades placed on 26 of those days. These are the window and day counts
reported in Figure 3a, and the 24–30 March drawdown falls within this window. The figures below
are computed from the frozen trade export (paper-trades.json: 123 markets, 226 trades, net
+$160.67 on $200) and the smoothed daily NAV series (45 marks, 44 daily returns). Section 4.3 and
Figure 3a quote the statistics of√this section. Throughout the paper the Sharpe ratio is annualized with
the calendar-day convention ( 365).

Uncertainty of the Sharpe ratio. The√   deployment produced √ 44 daily returns. The daily Sharpe ratio
is 0.221, which annualizes to 4.22 (× 365) or 3.51 (× 252). Returns are strongly right-skewed
(skewness +3.25, excess kurtosis +11.8): a few resolution-day jumps carry the mean. Table 19
reports the standard error under three estimators. The annualization-invariant t-ratio is between
1.45 and 2.18 depending on the non-normality correction; the parametric interval that excludes
zero relies on the same positive skew produced by the tail trades whose influence is at issue, and
both nonparametric bootstrap intervals include zero at the 95% level. At the      √ 90% level the block
bootstrap gives [+0.46, +7.14] and the IID bootstrap [−0.03, +7.16] for the 365-annualized ratio.
Bootstrapping the terminal return over the 44 daily returns gives a median of +75% with 95% interval
[−12%, +343%] (IID) or [−8%, +302%] (block), and Pr[ROI > 0] ≈ 0.94–0.95. Because the NAV
series was smoothed after the summary statistics were frozen, these standard errors are, if anything,
too small. In sum, the realized Sharpe ratio is directionally strong but not statistically distinguishable
from zero after 45 days; the many-market offline study, not the live run, carries the significance claim.

                                                                   √
Table 19: Standard error and 95% interval of the annualized ( 365) Sharpe ratio of the live
deployment under three estimators (n = 44 daily returns, point estimate 4.22).
                      Estimator                              SE       95% CI           t

                      Lo (2002), IID normal                 2.92   [−1.49, +9.94]   1.45
                      Mertens (2002), skew/kurtosis adj.    1.94   [+0.43, +8.02]   2.18
                      Bootstrap, IID (B = 105 )             2.28   [−1.45, +7.68]     —
                      Bootstrap, block (L = 5)              2.11   [−0.89, +7.69]     —



Per-market profit and concentration. Of the +$160.67 net profit, +$56.32 (+28.2% of capital)
was realized on 92 settled or closed markets and +$104.35 (65% of the headline) was the mark-to-
market value of 31 positions still open at the end of the window. Gross winning P&L was +$330.97
against gross losses of −$170.30 and $22.35 in fees; 68 markets won and 55 lost, with a median
per-market P&L of +$0.15, a maximum of +$62.23 and a minimum of −$25.47. The three most
profitable markets account for 54% of gross profit (Herfindahl index of winners 0.11, Gini coefficient
of |P&L| 0.75). Removing the single best market leaves +$98.44; removing the best three flips the
sign to −$17.67, and on realized P&L alone removing the best market already flips it to −$2.95.
A symmetric trim of the three best and three worst markets leaves +$48.47 (+24.2%; +11.4% on
realized P&L), so the book is right-skewed rather than driven by one side. The maximum drawdown
was −15.7% (−$31.47, 24–30 March) on the smoothed NAV and −20.68% on the pre-smoothing
series. Gross traded notional was $1,101, or 5.5× capital over 26 trading days (about 21% of capital
per day), with peak deployment of $196.14 (98% of the budget).

Same-event exposure. The 123 traded markets belong to 83 distinct events and 62 series; 40 markets
(33%) were additional legs on an event already held. The two largest winners are two mutually
exclusive legs of the same Survivor-elimination event, which together with a third leg contributed
+$111.25, or 69% of the headline profit, with two of the three legs unresolved at the freeze. The
effective number of independent bets is therefore well below 123, and the concentration result above
is best read as “about two events determine the sign.”


                                                       38

Attribution of the live return. The submitted version split the live return into a score gap and a
divergence (∆S = +72.05%, D = +8.28%). This split is computed per market from the entry
forecast and entry price, scaled so that the two terms sum to that market’s realized (or, for open
positions, marked) P&L, and then summed. It is therefore a P&L-weighted attribution rather than an
unweighted measure of forecasting skill, and about two-thirds of it is measured against marks rather
than outcomes. Re-running the same procedure on the current frozen export gives ∆S = +70.33%,
D = +10.01%: the total is fixed by construction and only the split moves. The unweighted
measures point the other way. The forecaster’s average Brier score over the traded markets (0.0683)
is worse than the market’s (0.0606), and a bet-to-bet decomposition that marks the proper position
2(pt − qt ) against the next observed price over the full 4,097-update path gives a negative skill term
(∆S = −91.5, D = +94.7 in score units, robust to using mid instead of ask prices). The live profit
is real but is best described as a concentrated, partly unrealized outcome of large divergence positions
that landed, not as evidence that the forecaster out-predicted the market on average. The main text
(Section 4.3) no longer reports this split and describes the deployment as an implementation proof.

E.5    Expanded evaluation on a second data source

Data. To test whether the offline findings generalize beyond the Prophet Arena models and time
window, we repeat the comparison on forecasts collected through the production forecasting pipeline
of Sooth Labs from 17 March 2026 until the export on 1 August 2026.
Two cuts of these data exist. This section analyzes the unconditioned full set, in which no event or
forecast is removed on the basis of its score or return (30,889 events enter the betting analysis across
the 18 lanes). The main text (Section 4.1) reports the per-lane conditioned cut released during review
(29,713 events); the per-lane rule behind that cut was not recorded (Section 4.1). The two cuts share
most of their events, but under the full set no lane has a significantly positive score gap, while proper
betting remains significantly profitable for four lanes through the divergence term (see the findings
below).
The data comprise 18 model lanes, that is, frontier models run under a fixed harness configuration
(“Variant” labels distinguish configurations of the same base model), on Kalshi and Polymarket
markets. Each row pairs a forecast with the order-book asks observed at forecast time and the realized
outcome, and all rows are used. Sooth-internal ensemble and orchestration lanes are excluded. For 15
lanes the export holds one forecast per model and market; for Gemini 3.1 Pro (Variant A), GPT-5.4
and GPT-5.5 (Variant D) it holds every forecast the lane issued (about three per market on average),
and each forecast is treated as a separate bet.10 Rows for Sooth’s generated questions (13,005) carry
no market quotes and are excluded from every betting analysis. Table 20 summarizes the data. The
betting rules, within-spread mask, cost accounting and event-clustered bootstrap follow Section E.1,
except that we use B = 2,000 event resamples and report 90% percentile intervals.

Findings. No lane beats the market on accuracy: the per-forecast relative Brier score is negative for
all 18 lanes, with 90% intervals excluding zero in every case (Table 22). Proper betting nevertheless
has a positive point estimate for 11 of the 18 lanes, and its interval excludes zero for four: Gemini 3.1
Pro (Variant B) at +21.4% [+11.8, +31.5], GPT-5.5 (Variant B) at +16.8% [+1.9, +32.6], Gemini
3.1 Pro (Variant A) at +10.0% [+6.3, +13.8], and GPT-5.5 (Variant D) at +8.2% [+3.7, +12.8].
Table 21 shows where this profit comes from: in every lane the score-gap term is negative and the
divergence term positive, and the sign of the ROI is decided by which of the two dominates. This is
the second regime of the decomposition in Section 3, profit without an accuracy edge, and it appears
here at scale; the first regime, profit from accuracy, does not appear in these data. Consistent with
Section E.2, proper betting is the best rule for the profitable lanes and the paired intervals in Table 23
exclude zero against every heuristic for Gemini 3.1 Pro (Variant B) and against most heuristics for the
   10 Restricting these three lanes to a single forecast per market (the forecast with the median probability) moves their Brier

proper-betting ROI from +10.0 to +5.7 [+1.3, +10.0] for Gemini 3.1 Pro (Variant A), from +2.8 to +0.1 [−6.5, +7.0]
for GPT-5.4, and from +8.2 to +8.7 [+3.3, +14.0] for GPT-5.5 (Variant D); the signs, the significance of the two profitable
lanes, and every conclusion below are unchanged.


                                                              39

Table 20: Composition of the expanded dataset by model lane. “Bets” is the number of contracts on
which proper (Brier) betting takes a position after the within-spread filter. Rows exceed markets for
the three lanes recorded with every forecast.
Model lane                       Events    Markets        Rows     Kalshi / Polymarket     Bets (Brier)
Gemini 3.1 Pro (Variant B)         1,651      2,940       2,940           1,869 / 1,071           1,937
GPT-5.5 (Variant B)                1,259      2,190       2,190             1,397 / 793           1,414
Gemini 3.1 Pro (Variant A)         8,160     12,327      37,306         15,866 / 16,493          13,937
GPT-5.5 (Variant D)                6,804     10,706      30,309         14,900 / 11,455          12,487
Claude Sonnet 5                    1,544      2,928       2,928           1,275 / 1,653           2,016
GPT-5.5 (Variant C)                1,693      3,172       3,172           1,822 / 1,350           1,744
Claude Fable 5                     1,851      3,371       3,371           1,604 / 1,767           2,080
Gemini 3.5 Flash                     886      1,589       1,589               649 / 940           1,054
Kimi K3                            1,112      2,072       2,072             868 / 1,204           1,360
GPT-5.4                            6,598      9,854      30,112         12,878 / 13,130          13,225
GPT-5.6 Sol                        1,400      2,616       2,616           1,102 / 1,514           1,634
Muse Spark 1.1                     1,112      2,072       2,072             866 / 1,206           1,347
GLM 5.2                            3,025      5,712       5,712           3,023 / 2,689           4,090
Qwen 3.5+ (Variant B)              3,719      6,811       6,811           4,327 / 2,484           3,853
Claude Sonnet 4.6 (Variant A)      3,755      6,918       6,918           4,451 / 2,467           4,668
Grok 4.5                           1,546      2,932       2,932           1,277 / 1,655           2,095
Claude Sonnet 4.6 (Variant B)      1,099      1,866       1,866             1,073 / 793           1,223
Gemma 4 31B                        2,904      5,414       5,414           3,452 / 1,962           3,489
Total                                                   150,330         72,699 / 64,626          73,653


other three; for the unprofitable lanes proper betting is not distinguishable from, or is worse than, the
low-exposure heuristics, and its only consistent significant win is against the high-variance Max (Grp)
rule. Sorting lanes by relative Brier score does not recover the sorting by ROI, which is the point of
the decomposition.

Availability. The per-bet data behind the main-text tables (the conditioned cut) are released at
https://prophets-dataset.onrender.com; the unconditioned full set behind Tables 20 to 23
is not yet posted there. The data were collected in partnership with Sooth Labs.




                                                   40

Table 21: Decomposition of proper-betting ROI (%) into score gap ∆S and divergence D on the
expanded dataset, with event-clustered 90% intervals, one block per scoring rule. Bold marks ROI
intervals that exclude zero. Lanes are sorted by Brier ROI. The wide single-block version is in
sooth_tables/sooth_fullset_table3.tex.
     Model                                   ∆S                      D                     ROI            Events
     Brier rule
     Gemini 3.1 Pro (Variant B)      −21.7 [−33.2, −10.8]   +43.1 [+36.7, +49.6]   +21.4 [+11.8, +31.5]    1,154
     GPT-5.5 (Variant B)             −15.4 [−29.7, −0.6]    +32.2 [+25.4, +39.7]   +16.8 [+1.9, +32.6]       842
     Gemini 3.1 Pro (Variant A)      −21.3 [−26.7, −16.0]   +31.3 [+28.1, +34.9]   +10.0 [+6.3, +13.8]     4,194
     GPT-5.5 (Variant D)             −16.6 [−21.4, −11.8]   +24.8 [+22.8, +26.9]    +8.2 [+3.7, +12.8]     3,915
     Claude Sonnet 5                 −17.5 [−29.1, −5.6]    +25.0 [+19.0, +31.7]    +7.4 [−3.1, +18.9]     1,094
     GPT-5.5 (Variant C)             −15.6 [−26.2, −5.7]    +22.9 [+18.8, +27.3]    +7.3 [−3.3, +17.3]       979
     Claude Fable 5                  −17.8 [−29.2, −6.9]    +25.1 [+19.7, +31.2]    +7.3 [−4.3, +19.0]     1,177
     Gemini 3.5 Flash                −26.3 [−39.5, −13.9]   +32.2 [+25.6, +39.3]    +5.9 [−3.8, +15.5]       604
     Kimi K3                         −15.0 [−29.1, −0.8]    +19.9 [+15.4, +25.4]    +4.8 [−7.8, +18.4]       749
     GPT-5.4                         −61.7 [−75.4, −49.6]   +64.5 [+56.1, +75.4]    +2.8 [−3.8, +9.7]      3,615
     GPT-5.6 Sol                     −25.8 [−38.8, −12.6]   +27.8 [+20.5, +36.2]    +2.0 [−9.0, +13.6]       910
     Muse Spark 1.1                  −35.3 [−50.4, −19.5]   +34.2 [+27.7, +41.1]   −1.1 [−15.2, +13.9]       756
     GLM 5.2                         −50.3 [−62.1, −39.1]   +48.8 [+42.0, +55.9]    −1.4 [−9.4, +6.8]      2,244
     Qwen 3.5+ (Variant B)           −64.9 [−75.3, −55.4]   +62.9 [+56.8, +69.4]    −2.0 [−9.6, +5.3]      2,211
     Claude Sonnet 4.6 (Variant A)   −50.4 [−58.6, −42.3]   +45.3 [+41.0, +49.9]    −5.1 [−11.9, +1.7]     2,641
     Grok 4.5                        −37.5 [−50.8, −24.8]   +32.0 [+24.9, +39.6]    −5.5 [−17.3, +6.6]     1,134
     Claude Sonnet 4.6 (Variant B)   −38.7 [−52.8, −24.4]   +32.8 [+26.8, +39.6]    −5.8 [−19.0, +8.5]       731
     Gemma 4 31B                     −52.4 [−61.4, −43.3]   +45.6 [+40.7, +50.6]    −6.8 [−13.3, −0.2]     1,939
     Logarithmic rule
     Gemini 3.1 Pro (Variant B)      −10.8 [−18.2, −4.0]    +27.1 [+24.2, +30.1]   +16.3 [+8.9, +23.2]     1,154
     GPT-5.5 (Variant B)              −9.5 [−19.9, +0.6]    +21.2 [+18.0, +24.9]   +11.7 [+1.0, +22.6]       842
     Gemini 3.1 Pro (Variant A)      −12.6 [−15.9, −9.4]    +21.6 [+20.4, +22.9]   +9.1 [+6.1, +11.8]      4,194
     GPT-5.5 (Variant D)             −10.2 [−14.1, −6.4]    +17.4 [+16.4, +18.4]   +7.2 [+3.5, +10.9]      3,915
     Claude Sonnet 5                  −8.9 [−16.8, −0.8]    +15.5 [+13.2, +18.1]   +6.6 [−1.5, +15.2]      1,094
     GPT-5.5 (Variant C)             −13.1 [−21.0, −5.2]    +18.4 [+15.4, +21.4]   +5.2 [−3.8, +13.8]        979
     Claude Fable 5                  −12.9 [−20.8, −5.1]    +17.7 [+14.9, +20.7]   +4.8 [−3.3, +13.1]      1,177
     Gemini 3.5 Flash                −17.4 [−26.9, −8.1]    +25.5 [+21.6, +29.7]   +8.1 [−0.5, +16.5]        604
     Kimi K3                          −7.4 [−18.7, +4.5]    +13.7 [+11.7, +16.0]   +6.4 [−4.7, +18.2]        749
     GPT-5.4                         −29.6 [−36.2, −23.0]   +33.2 [+31.3, +35.2]    +3.6 [−2.3, +9.7]      3,615
     GPT-5.6 Sol                     −15.4 [−24.8, −5.9]    +17.8 [+14.8, +21.1]   +2.5 [−6.5, +11.5]        910
     Muse Spark 1.1                  −23.5 [−35.1, −11.4]   +24.4 [+20.7, +28.1]   +0.9 [−10.2, +12.3]       756
     GLM 5.2                         −27.2 [−34.9, −19.5]   +27.9 [+25.4, +30.6]    +0.7 [−6.3, +7.7]      2,244
     Qwen 3.5+ (Variant B)           −41.9 [−48.5, −35.5]   +40.7 [+37.9, +43.8]    −1.2 [−7.2, +5.2]      2,211
     Claude Sonnet 4.6 (Variant A)   −35.9 [−41.9, −29.8]   +31.6 [+29.3, +34.0]    −4.3 [−9.9, +1.2]      2,641
     Grok 4.5                        −25.0 [−33.8, −16.2]   +20.4 [+17.4, +23.6]   −4.6 [−13.7, +4.5]      1,134
     Claude Sonnet 4.6 (Variant B)   −34.3 [−45.6, −22.7]   +28.0 [+24.6, +31.3]   −6.3 [−16.8, +4.2]        731
     Gemma 4 31B                     −33.6 [−40.1, −27.0]   +29.8 [+27.3, +32.5]    −3.8 [−9.5, +1.8]      1,939
     Spherical rule
     Gemini 3.1 Pro (Variant B)      −15.8 [−25.3, −6.4]    +34.5 [+29.4, +40.0]   +18.8 [+10.2, +27.3]    1,238
     GPT-5.5 (Variant B)             −11.5 [−23.6, +0.5]    +24.5 [+19.3, +30.3]   +13.0 [+1.3, +25.8]       876
     Gemini 3.1 Pro (Variant A)      −15.9 [−20.2, −11.4]   +22.7 [+20.4, +25.1]    +6.8 [+3.5, +10.1]     4,260
     GPT-5.5 (Variant D)             −13.8 [−17.7, −9.8]    +18.7 [+17.2, +20.3]    +4.9 [+1.4, +8.7]      3,944
     Claude Sonnet 5                 −15.9 [−26.9, −5.2]    +21.0 [+15.8, +27.1]    +5.1 [−5.2, +15.5]     1,122
     GPT-5.5 (Variant C)             −14.7 [−23.7, −6.3]    +16.6 [+13.4, +20.1]    +1.9 [−7.2, +10.2]     1,092
     Claude Fable 5                  −15.3 [−25.2, −5.7]    +19.1 [+15.2, +23.8]    +3.8 [−5.7, +13.8]     1,259
     Gemini 3.5 Flash                −22.6 [−34.6, −11.1]   +27.5 [+22.1, +33.3]    +4.9 [−4.7, +14.8]       656
     Kimi K3                         −10.4 [−23.5, +2.5]    +14.2 [+10.5, +18.9]    +3.8 [−8.3, +16.0]       771
     GPT-5.4                         −48.4 [−59.6, −38.3]   +50.0 [+43.1, +58.4]    +1.6 [−4.3, +7.7]      3,621
     GPT-5.6 Sol                     −21.2 [−33.1, −9.9]    +21.4 [+15.7, +27.6]    +0.1 [−9.5, +9.7]        973
     Muse Spark 1.1                  −31.1 [−44.6, −17.4]   +28.5 [+23.2, +34.6]   −2.6 [−14.7, +10.2]       781
     GLM 5.2                         −38.8 [−48.0, −30.2]   +37.2 [+32.1, +42.7]    −1.6 [−8.5, +5.4]      2,301
     Qwen 3.5+ (Variant B)           −54.2 [−62.7, −45.8]   +48.3 [+43.8, +53.5]    −5.9 [−12.5, +0.9]     2,378
     Claude Sonnet 4.6 (Variant A)   −42.1 [−49.6, −35.0]   +35.8 [+32.1, +39.7]    −6.3 [−12.4, −0.3]     2,748
     Grok 4.5                        −31.1 [−42.2, −20.3]   +25.5 [+20.1, +31.6]    −5.6 [−15.7, +5.0]     1,163
     Claude Sonnet 4.6 (Variant B)   −35.1 [−47.4, −23.1]   +25.8 [+21.1, +31.2]    −9.3 [−20.9, +2.3]       758
     Gemma 4 31B                     −41.7 [−49.3, −34.2]   +35.8 [+31.8, +40.0]    −5.9 [−11.6, −0.3]     2,084




                                                            41

Table 22: ROI (%) of proper (Brier) betting and heuristic rules on the expanded dataset. ∆S is the
per-forecast relative Brier score (market minus model; positive means the model is more accurate).
Entropy and Conviction are the Divide-Entropy and Certainty rules of Section E.2, restricted to the
positive-edge side. Bold marks the best ROI per row.
                                                                                            ROI (%)

Model                                       ∆S Proper Max (Mkt) Max (Grp) Inv-Margin Kelly-Alike Entropy Conviction Events

Gemini 3.1 Pro (Variant B)           −0.0154        +21.4        +5.9         +4.9           -0.4            +9.0         +3.4         +4.7       1,154
GPT-5.5 (Variant B)                  −0.0059        +16.8        +3.8          -3.5          -1.8            +8.2         +2.4         +4.8         842
Gemini 3.1 Pro (Variant A)           −0.0120        +10.0        +3.1          -7.1          +3.9            +5.8         +2.0         +3.5       4,194
GPT-5.5 (Variant D)                  −0.0047        +8.2         +2.3         -12.0          -1.3            +5.4         +1.1         +2.0       3,915
Claude Sonnet 5                      −0.0055        +7.4         +1.7         -34.6          -0.1            +7.9         +0.2         -1.2       1,094
GPT-5.5 (Variant C)                  −0.0056        +7.3         -1.5         +3.7           +0.3            +5.3         +7.4         +2.0         979
Claude Fable 5                       −0.0065        +7.3         -1.1         -21.8          -5.0            +4.2         +0.9         +0.0       1,177
Gemini 3.5 Flash                     −0.0188        +5.9         +8.2         +4.0           +4.5            +5.8         +5.0         +7.1         604
Kimi K3                              −0.0030        +4.8         +2.9         -35.5          +0.3            +6.7         -1.4         -2.2         749
GPT-5.4                              −0.0194        +2.8         -0.8         -12.3          -4.8            +4.2         -0.1         -2.1       3,615
GPT-5.6 Sol                          −0.0092        +2.0         -0.7         -17.4          -2.1            +3.6         +0.6         +0.3         910
Muse Spark 1.1                       −0.0133         -1.1        +3.1         -17.6          +0.8            +1.2         +0.8         +0.4         756
GLM 5.2                              −0.0194         -1.4        +0.9         -24.2          +2.9            +1.6         -6.7         -2.2       2,244
Qwen 3.5+ (Variant B)                −0.0406         -2.0        -4.1          -4.8          -2.1            +0.9         +4.1         -1.1       2,211
Claude Sonnet 4.6 (Variant A)        −0.0292         -5.1        -3.9         -12.7          -4.0            -2.3         -2.2         -2.8       2,641
Grok 4.5                             −0.0115         -5.5        -1.0         -29.5          -1.1            -0.4         +2.0         -1.9       1,134
Claude Sonnet 4.6 (Variant B)        −0.0236         -5.8        -4.9         +10.1          +4.7            -3.4         -0.8         -3.4         731
Gemma 4 31B                          −0.0339         -6.8        -3.5         -16.9          -1.0            -2.3         -4.7         -3.0       1,939




Table 23: Paired event-clustered 90% intervals on the ROI difference between proper betting and
each heuristic in Table 22, evaluated on the same event resamples. Bold marks intervals that exclude
zero.
Model                           − Max (Mkt)             − Max (Grp)          − Inv-Margin        − Kelly-Alike      − Entropy-Scaled    − Conviction-Wt

Gemini 3.1 Pro (Variant B)    +15.5 [+7.6, +24.1]   +16.5 [+4.3, +27.2] +21.8 [+12.4, +32.2] +12.4 [+6.2, +19.6] +18.0 [+9.2, +27.7] +16.7 [+8.9, +25.5]
GPT-5.5 (Variant B)           +13.0 [+0.6, +26.2]   +20.3 [+2.1, +37.4] +18.6 [+3.0, +35.0] +8.6 [−1.0, +19.2] +14.5 [+0.5, +29.5] +12.0 [−0.6, +25.5]
Gemini 3.1 Pro (Variant A)    +6.9 [+4.0, +10.2]    +17.1 [+12.2, +22.0] +6.1 [−1.1, +12.0]   +4.2 [+1.5, +7.2]  +8.0 [+4.4, +11.8]   +6.5 [+3.4, +9.9]
GPT-5.5 (Variant D)            +6.0 [+2.6, +9.4]    +20.2 [+14.7, +25.6] +9.5 [+4.8, +14.3]   +2.9 [−0.3, +6.1]  +7.1 [+2.7, +11.4]   +6.2 [+2.4, +9.9]
Claude Sonnet 5               +5.7 [−2.9, +15.6]    +42.1 [+30.5, +53.8] +7.5 [−3.6, +19.5]   −0.5 [−6.1, +6.0]  +7.3 [−1.1, +16.5] +8.6 [+0.1, +18.0]
GPT-5.5 (Variant C)           +8.8 [+0.1, +17.3]    +3.6 [−23.3, +24.3]   +7.0 [−3.6, +17.6]  +2.0 [−5.1, +8.6]   −0.1 [−9.3, +9.4]  +5.3 [−3.5, +13.6]
Claude Fable 5                +8.4 [−1.3, +19.4]    +29.1 [+17.4, +40.8] +12.3 [+0.9, +24.9] +3.0 [−4.7, +11.4] +6.3 [−3.6, +17.1] +7.3 [−2.5, +17.8]
Gemini 3.5 Flash              −2.4 [−10.3, +5.5]    +1.8 [−15.4, +17.1]   +1.3 [−8.7, +11.3]  +0.1 [−6.2, +6.4]   +0.8 [−7.8, +9.3]   −1.2 [−9.0, +6.5]
Kimi K3                       +1.9 [−8.6, +13.1]    +40.3 [+26.9, +53.9] +4.5 [−9.6, +18.9]   −1.9 [−9.6, +6.4]  +6.2 [−6.1, +19.2] +7.0 [−4.8, +19.5]
GPT-5.4                        +3.6 [−1.0, +8.2]    +15.1 [+6.1, +23.6]   +7.6 [+1.2, +14.5]  −1.4 [−4.0, +1.4]   +2.9 [−2.6, +8.7]  +4.9 [+0.0, +10.0]
GPT-5.6 Sol                   +2.6 [−6.2, +12.6]    +19.4 [+5.9, +32.4]   +4.0 [−6.9, +15.7]  −1.7 [−9.4, +6.6]  +1.4 [−9.0, +12.0] +1.6 [−8.2, +11.6]
Muse Spark 1.1                −4.2 [−16.3, +8.9]    +16.5 [+0.0, +32.9] −1.9 [−16.7, +13.5]   −2.3 [−9.9, +6.1] −1.9 [−14.6, +11.3] −1.5 [−13.0, +11.2]
GLM 5.2                        −2.3 [−8.7, +4.4]    +22.7 [+11.8, +33.3] −4.3 [−13.0, +4.8]   −3.0 [−6.4, +0.7]  +5.2 [−5.8, +17.2]   +0.8 [−5.7, +7.4]
Qwen 3.5+ (Variant B)          +2.0 [−4.5, +8.4]    +2.8 [−10.8, +15.4]   +0.1 [−8.2, +7.9]   −3.0 [−7.3, +1.2]  −6.2 [−13.1, +0.6]   −0.9 [−7.1, +4.9]
Claude Sonnet 4.6 (Variant A) −1.2 [−7.0, +4.3]      +7.6 [−3.6, +17.7]   −1.1 [−9.3, +7.0]   −2.8 [−6.0, +0.4]   −2.9 [−8.3, +2.8]   −2.4 [−7.7, +3.0]
Grok 4.5                      −4.6 [−14.0, +5.8]    +24.0 [+10.2, +37.2] −4.4 [−16.4, +8.7]   −5.1 [−10.8, +1.3] −7.5 [−16.2, +2.1] −3.6 [−13.0, +6.9]
Claude Sonnet 4.6 (Variant B) −0.9 [−11.8, +10.4]   −16.0 [−55.9, +15.5] −10.5 [−33.1, +10.0] −2.4 [−8.1, +4.5]  −5.0 [−16.0, +6.4] −2.4 [−12.4, +8.7]
Gemma 4 31B                    −3.3 [−8.4, +2.0]    +10.1 [+1.1, +18.7]   −5.8 [−12.6, +1.0]  −4.5 [−7.9, −1.0]   −2.1 [−8.8, +4.8]   −3.8 [−8.8, +1.4]




                                                                             42
