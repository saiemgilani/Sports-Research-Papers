<!-- source: library/preprints/arXiv/2026/2026 - The Goal Attractor A Model and Test for Match-Level End Asymmetry in Association Football - Fokou.pdf -->
<!-- item: https://arxiv.org/abs/2611.34969 -->
<!-- authors: Ernest Fokoué -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-11-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Goal Attractor: A Model and Test for Match-Level End Asymmetry in Association Football

                                                                The Goal Attractor:
                                                 A Model and Test for Match-Level End Asymmetry in
                                                                Association Football
                                                                                              Ernest Fokoué*
arXiv:2611.34969v1 [stat.AP] 15 Oct 2026




                                                                                                   Abstract
                                                  In most football matches one goal faces more shots than the other. We ask whether that asym-
                                                  metry exceeds what chance produces, and call the busier goal the Goal Attractor and the quieter
                                                  one the Goal Repeller. Public event data are recorded relative to each team’s attacking direction,
                                                  so the two physical ends are not observed directly; we recover them exactly from the rule that
                                                  teams change ends at half-time. We model each match’s split of goalmouth events between the
                                                  two ends as a beta-binomial with a latent end tilt, whose dispersion ρ measures the strength
                                                  of the attractor, and prove four properties: the end split is invariant to team strength and to
                                                  a constant home advantage, its null distribution is exactly binomial, the overdispersion ratio
                                                  is calibrated to ρ and the harmonic-mean event count, and a persistent end-linked component
                                                  is identified by a window covariance contrast. In 1,550 matches from five European leagues
                                                  (StatsBomb Open Data, 2015/16), the busier goal receives 59.8% of shots against 58.2% ex-
                                                  pected by chance; the overdispersion ratio is 1.40 (bootstrap 95% CI [1.31, 1.49], ρ̂ = 0.017), it
                                                  replicates in four leagues and holds with the score level. The dispersion is similar for shots
                                                  on target and clear chances (ρ̂ = 0.012–0.021) and not detectable for goals, which are too few
                                                  to test. A persistent end effect large enough to explain the excess is rejected; modest match-
                                                  specific variation in relative attacking intensity reproduces it. The asymmetry is small and not
                                                  usefully predictable within a match.
                                                  Keywords: end asymmetry; overdispersion; beta-binomial model; permutation inference; sports
                                                  analytics; shot data


                                           1     Introduction
                                           Watch enough football and one regularity is hard to miss: in a given match, one goal seems to
                                           live under siege while the other is left in relative peace, and the busy end is not always the same
                                           end. Counting shots at each end confirms that nearly every match has a busier goal, but that
                                           observation carries little information by itself, because chance alone splits a finite number of shots
                                           unevenly. The substantive question is whether the split is more uneven, across matches, than
                                           chance allows. We call the goal that faces more goalmouth action in a match the Goal Attractor and
                                           the other the Goal Repeller, and ask:
                                                  H0 : in every match, shots are allocated to the two ends as fair coin flips, conditional on
                                                  their number.
                                                  Ha : some matches have a genuine end tilt, so the split varies across matches by more
                                                  than chance.
                                               * School of Mathematics and Statistics, Rochester Institute of Technology.



                                                                                                       1
Three obstacles make this harder than it sounds. First, event data are recorded relative to each
team’s own attacking direction, so the physical ends of the ground are never observed. Second,
the attractor is defined within a match, so a test must be invariant to which team is stronger and
to how large home advantage is. Third, a rejection of H0 is not by itself evidence of a physical,
end-linked cause, and one needs to know what else could produce it. This paper addresses each
in turn. Section 2 shows how to recover the two ends exactly from the half-time swap, specifies
a latent-tilt model, and proves four properties of the resulting statistic. Section 3 applies the test
to 1,550 matches and examines the score state, the type of event counted, the independence of the
result from a persistent end effect, and its practical predictability. Section 4 discusses what is and
is not established.

1.1   Related work
Home advantage is among the most robust findings in sports science (Pollard 1986), and recent
work asks whether it is constant within a match. Price, Cai, Shen, and Hu (2022) used causal
inference on English Premier League data to quantify its size, and Qi, Cai, Hu, and Shen (2025)
estimate it as a time-varying, non-stationary causal process using expected-goals and event data.
These studies are relevant here for a precise reason: Proposition 1 below shows that the end split
responds to exactly one kind of variation, a change between the two halves in how far the home
team’s attacking rate exceeds the visitors’, and is silent about a constant home advantage. Spatial
shot-chart modelling in basketball (Reich, Hodges, Carlin, and Reich 2006; Yamada and Fujii 2026)
treats location asymmetry through hierarchical random effects, which is the modelling idea we
adapt, with the difference that football’s ends swap at half-time and so must be recovered rather
than read from fixed court geometry.


2     Setting, Model and Theory
2.1   Data
We use shot-event data from StatsBomb Open Data (StatsBomb 2024) for five European top-flight
leagues, all 2015/16: La Liga (379 usable matches, 9,152 shots), the Premier League (380 matches,
9,908 shots), Serie A (380, 9,998), Ligue 1 (377, 8,814) and Bundesliga, for which the open release
covers only 34 matches (840 shots), giving 1,550 matches and 38,712 shots in all. A match is usable
when both teams have recorded shots. The first four are complete seasons; Bundesliga is reported
for completeness and is underpowered. An independent dataset, the FA Women’s Super League
2020/21, is analysed in Section 3.6. Shots in extra time are excluded. For outcome-specific analyses
(Section 3.3) we also use each shot’s recorded outcome and StatsBomb’s expected-goals value
(statsbomb_xg).

2.2   Recovering the two ends
Let s( T, k ) be the number of events (shots, unless stated) taken by team T in period k ∈ {1, 2},
for home team H and away team A. Teams change ends at half-time, so the team that attacks one
physical goal in the first half attacks the other in the second. Hence the events directed at one
physical goal are those taken by H in period 1 and by A in period 2, and the events directed at the
other are the remainder:

                     EndP = s( H, 1) + s( A, 2),       EndS = s( A, 1) + s( H, 2).                 (1)


                                                   2
This is an exact partition of the match’s events by physical end, with the labelling fixed by con-
vention (P is the end the home team attacks first). The labelling carries no information about the
ground, which is why the method needs no stadium geometry. Figure 1 illustrates the idea and
Algorithm 1 gives the computation. The Goal Attractor of a match is the end with the larger count;
it can be either P or S.




                              End S                                  End P




                         few shots this match                  most shots this match




Figure 1: Schematic of the Goal Attractor. In this illustrative match one end (here End P) draws
most of the shots; the other (End S) is the Goal Repeller. Which physical end plays each role can
differ from match to match.

 Algorithm 1: End assignment for a single match
   Input: Event log for one match; home team H; away team A
   Output: EndP , EndS
 1 End P ← 0; EndS ← 0;
 2 foreach shot s in the match (periods 1 and 2) do
 3    if period(s) = 1 then
 4        if team(s) = H then
 5            EndP ← EndP + 1
 6        else
 7            EndS ← EndS + 1
 8     else
           // second half: the teams have swapped ends
 9         if team(s) = H then
10             EndS ← EndS + 1
11         else
12             EndP ← EndP + 1

13 return End P , EndS




                                                3
2.3   The Goal Attractor model
Let match i have ni = EndP,i + EndS,i events, and let Xi = EndP,i . We posit a latent end tilt
πi ∈ (0, 1), the probability that an event in match i falls at End P, with

                                                                                    1−ρ
                    Xi | πi ∼ Binomial(ni , πi ),       πi ∼ Beta( a, a),      a=       .                    (2)
                                                                                     2ρ

The tilt is symmetric about 1/2 because the labels P and S are arbitrary. Marginally Xi is beta-
binomial with mean ni /2 and intra-match dispersion ρ ∈ [0, 1], where ρ = 0 gives πi ≡ 1/2 and
H0 . The strength of the Goal Attractor is ρ, and since Var(πi ) = ρ/4 it has a direct reading: the
                                                                                                 √
attractor’s true share of events in match i is max(πi , 1 − πi ), whose average is about 12 + 0.4 ρ for
small ρ. For ρ = 0.0174 (the pooled estimate for shots, Section 3.1), the average true attractor share
is 55.3%, and the standard deviation of πi is 0.066.
Remark 1 (Chance alone creates a busier goal). Even with ρ = 0 one end almost always receives
more events, so the observed attractor share max( p̂i , 1 − p̂i ) is above 1/2 for every match with
a non-tied split. With roughly 25 shots per match its chance expectation is about 58%, not 50%.
The relevant comparison is therefore between the observed and chance-expected attractor share,
or equivalently between the observed and chance-expected variance of p̂i = Xi /ni , which is the
approach taken below.

2.4   Theory
Let Dk = s( H, k ) − s( A, k ) be the home-minus-away event differential in period k.

Proposition 1 (Structure of the end split). (a) For every match, EndP − EndS = D1 − D2 .
(b) Suppose that, given the match, the four counts s( H, 1), s( A, 1), s( H, 2), s( A, 2) are independent Pois-
son variables with means λ H1 , λ A1 , λ H2 , λ A2 . Put ∆k = λ Hk − λ Ak and Λ = λ H1 + λ A1 + λ H2 + λ A2 .
Then, conditional on n, EndP ∼ Binomial(n, π ) with

                                                    1 ∆1 − ∆2
                                             π=       +       .                                              (3)
                                                    2   2Λ
In particular π = 1/2 exactly when the home-minus-away rate difference is the same in the two halves,
whatever the teams’ strengths, whatever the size of a constant home advantage, and whatever the overall
tempo.

Proof. (a) Expand: [s( H, 1) + s( A, 2)] − [s( A, 1) + s( H, 2)] = [s( H, 1) − s( A, 1)] − [s( H, 2) − s( A, 2)].
(b) By independence and the superposition property of Poisson variables (Kingman 1993), EndP ∼
Poisson(λ H1 + λ A2 ) and EndS ∼ Poisson(λ A1 + λ H2 ) are independent. Conditional on their sum
n, EndP is binomial with success probability (λ H1 + λ A2 )/Λ. Writing λ H1 + λ A2 = 21 Λ + 12 (∆1 −
∆2 ) gives (3).

    Part (a) shows that the end contrast is the first-half minus second-half home-versus-away dif-
ferential; part (b) shows why this is not a home-advantage statistic: a home advantage that is the
same in both halves enters ∆1 and ∆2 equally and cancels. What the end split detects is any sys-
tematic difference between the halves in the relative attacking rates of the two sides. A physical
end effect (a goal that is busier for both teams, in both halves) is one such source, since it adds to ∆1
and subtracts from ∆2 . A half-specific change in relative intensity (tactics, substitutions, fatigue,
game state) is another, and Proposition 4 shows how the two can be partly separated.


                                                       4
Proposition 2 (Exact null distribution). If ∆1 = ∆2 in every match, then, conditional on (ni )iM
                                                                                               =1 , the
counts Xi are independent Binomial(ni , 1/2). Consequently the permutation test of Section 2.5, which
resamples Xi from this distribution, has exact level.

Proof. Immediate from Proposition 1(b) with π = 1/2 and independence across matches.

Proposition 3 (Calibration of the overdispersion ratio). Under the model (2), Var( Xi /ni ) = 4n1 i 1 +
                                                                                                   
         
(ni − 1)ρ . With Vobs the sample variance of p̂i and R = Vobs /V̄exp (Section 2.5),
                                                                                      −1
                              E[ R ] ≈ 1 + ρ ( n h − 1),       nh =       1
                                                                          M ∑i 1/ni          ,        (4)

up to terms of order 1/M, where nh is the harmonic-mean event count.
                                                                    1
Proof. The variance of a beta-binomial proportion with mean 1/2 is 4n [1 + (n − 1)ρ] (Johnson,
                                                                            1
Kemp, and Kotz 2005). Averaging over matches and dividing by V̄exp = M        ∑i 4n1 i gives 1 +
  1
      ∑ (ni −1)/ni
ρ M 1i             = 1 + ρ ( n h − 1).
      M ∑i 1/ni


    Equation (4) matters for interpretation: R depends on how many events are counted per match,
so the same end tilt produces a large R for shots (nh ≈ 24) and a small one for goals (nh ≈ 2).
Comparisons across event types should therefore be made in ρ̂, not in R.

Proposition 4 (A persistent end-linked component is identified). Split each half into an early and a
late window, giving four windows w ∈ {1a, 1b, 2a, 2b} and window differentials Dw = m + sw δ + ηw + ε w
with orientation signs s = (+1, +1, −1, −1). Here m is the match’s persistent home-versus-away level
(team strengths and home advantage), δ is a persistent end effect, ηw is a short-memory window shock,
and ε w is Poisson sampling noise, with δ independent of (m, η ) and ε uncorrelated across windows. Let
cw = Cov(η1a , η1b ) = Cov(η2a , η2b ) and c x = Cov(η1b , η2a ). Then

          T = 21 Cov( D1a , D1b ) + Cov( D2a , D2b ) − Cov( D1b , D2a ) = 2 Var(δ) + (cw − c x ),
                                                   
                                                                                                    (5)

and, with ∆ = D1 − D2 ,
                                     2 Var(δ) ≤ U := 18 Var(∆) − E[n] .
                                                                     
                                                                                                      (6)
If halftime does not strengthen the persistence of window shocks (cw ≥ c x ), then T is an upper bound on
2 Var(δ).

Proof. The terms Var(m) cancel in the difference defining T because m enters every window with
sign +1. The within-half covariance is Var(m) + Var(δ) + cw (the two windows share the sign
of δ), while the covariance across half-time is Var(m) − Var(δ) + c x (opposite signs), which gives
(5). Poisson noise contributes nothing to covariances between distinct windows. For (6): ∆ =
∑w sw Dw = 4δ + ∑w sw ηw + ∑w sw ε w because ∑w sw = 0, so Var(∆) = 16 Var(δ) + Var(∑w sw ηw ) +
E[n], the last term being the Poisson variance of a difference of counts. Dropping the non-negative
middle term gives 16 Var(δ) ≤ Var(∆) − E[n].

   Here U is the largest value of 2 Var(δ) compatible with the observed spread of ∆, that is, the
value it would take if all of the excess dispersion were a persistent end effect. Comparing T with
U therefore says how much of the excess such an effect can account for.




                                                           5
Remark 2 (Dispersion without any end effect). Suppose there is no end effect at all, but each team’s
attacking intensity in each half is multiplied
                                       √       by an independent Gamma factor with mean 1 and
variance κ (a coefficient of variation κ). Conditional on n, EndP is then overdispersed. In a
simulation with six expected shots per team-half, R = 1.27 at κ = 0.05 and R = 1.49 at κ = 0.10, so
the observed R = 1.40 corresponds to κ ≈ 0.08, a coefficient of variation of about 0.28 in a team’s
half-by-half intensity. Excess dispersion is thus what ordinary within-match variation in relative
attacking intensity produces, and the test cannot by itself attribute it to a physical end.

2.5    Inference
Let p̂i = Xi /ni and Vobs = Vari ( p̂i ). Under H0 and conditional on ni , Var( p̂i | ni ) = 0.25/ni
(Proposition 2), so the chance-expected variance is

                                                      1 M 0.25           Vobs
                                                      M i∑
                                            V̄exp =            ,    R=         .                 (7)
                                                         =1
                                                            ni           V̄exp

Significance uses a permutation test in the tradition of Good (2005): we draw B synthetic samples
x̃i ∼ Binomial(ni , 0.5) matched on each match’s observed ni and compute

                                                      1 B h (b)          i
                                                      B b∑
                                                p=          1 Vsim ≥ Vobs .                      (8)
                                                         =1

(Algorithm 2). Confidence intervals for R and ρ come from resampling matches with replace-
ment (Efron and Tibshirani 1993), and ρ̂ is the maximum-likelihood estimate of the beta-binomial
model (2) with mean fixed at 1/2. The test is applied to any count that can be assigned to ends by
Algorithm 1: all shots, shots on target, clear chances, or goals.
 Algorithm 2: Overdispersion permutation test
   Input: Pairs {( Xi , ni )}iM
                              =1 from Algorithm 1; number of permutations B
   Output: Overdispersion ratio R; permutation p-value
 1 foreach i = 1, . . . , M do
 2     p̂i ← Xi /ni
 3 Vobs ← Var( p̂1 , . . . , p̂ M );
            1   M
 4 V̄exp ← M ∑i =1 0.25/ni ;
 5 R ← Vobs /V̄exp ; count ← 0;
 6 for b = 1 to B do
 7      foreach i = 1, . . . , M do
 8         draw xi ∼ Binomial(ni , 0.5); p̃i ← xi /ni ;
          (b)
 9      Vsim ← Var( p̃1 , . . . , p̃ M );
                (b)
10      if Vsim ≥ Vobs then
11          count ← count + 1

12    p ← count/B;
13 return R, p



Persistent-end contrast. For Proposition 4 we split the first half at minute 23 and the second at
minute 68 (stoppage time falls in the late windows), compute Dw for each match, and estimate


                                                             6
T and U by their sample analogues, with bootstrap intervals from resampling matches (Algo-
rithm 3).
    Algorithm 3: Persistent-end contrast
      Input: Per-match window differentials D1a , D1b , D2a , D2b and shot totals ni ; bootstrap
              replicates S
      Output: T̂, Û with 95% bootstrap intervals
    1 for replicate = 0, 1, . . . , S (replicate 0 uses the data; others resample matches) do
    2     T̂ ← 12 [Cov
                   d ( D1a , D1b ) + Cov  d ( D2a , D2b )] − Cov
                                                               d ( D1b , D2a );
    3     ∆i ← D1a,i + D1b,i − D2a,i − D2b,i ; Û ← 8 [Var(∆) − n̄];
                                                           1 d

    4 return T̂, Û and percentile intervals



Power. To judge what a non-significant result can mean, Algorithm 4 simulates samples with the
sample’s own event counts and a hypothesised true ratio R⋆ , then applies Algorithm 2. Setting
sd2i = ( R⋆ − 1) · 0.25/ni makes the simulated ratio equal R⋆ in expectation.
    Algorithm 4: Power simulation
      Input: Event totals {ni }iM                           ⋆
                                   =1 ; hypothesised ratio R ; replicates S; permutations B
      Output: Estimated statistical power
    1 rejections ← 0;
    2 for s = 1 to S do
    3     foreach i =q1, . . . , M do
              sdi ← max ( R⋆ − 1) · 0.25/ni , 0 ; draw pi⋆ ∼ N (0.5, sd2i ), clipped to (0.01, 0.99);
                                                     
    4

    5         draw xi ∼ Binomial(ni , pi⋆ );
    6     run Algorithm 2 on {( xi , ni )} with B permutations to get p(s) ;
    7     if p(s) < 0.05 then
    8         rejections ← rejections + 1

    9 return rejections/S




3       Results
3.1     Primary test and cross-league replication
The busier goal receives 59.8% of shots against 58.2% expected by chance (Remark 1); the excess is
small in absolute terms but far outside chance variation (Table 1, Figure 2). The estimate replicates
independently in four leagues with no shared teams, venues or officials. By Proposition 3, the
pooled R = 1.40 with nh = 23.5 corresponds to ρ̂ = 0.0174 (bootstrap 95% CI [0.0135, 0.0210]),
that is, a typical attractor share of about 55% in the underlying tilt.

What a non-significant Bundesliga result means. Using the 34 matches’ own shot counts and
R⋆ = 1.40, Algorithm 4 (3,000 replicates) gives power 0.41: even if Bundesliga’s true effect equalled
the pooled one, it would be detected only about two times in five. The observed p = 0.21 is there-
fore consistent with underpowering alone.




                                                     7
  Sample                                                                      n       R      Bootstrap 95% CI          Perm. p   Attractor share (obs./chance)
  La Liga 2015/16                                                            379    1.492      [1.290, 1.698]          < 0.001              0.604 / 0.583
  Premier League 2015/16                                                     380    1.326      [1.135, 1.515]          < 0.001              0.592 / 0.580
  Serie A 2015/16                                                            380    1.545      [1.340, 1.751]          < 0.001              0.600 / 0.579
  Ligue 1 2015/16                                                            377    1.267      [1.100, 1.425]          < 0.001              0.595 / 0.584
  Bundesliga 2015/16*                                                         34    1.154      [0.698, 1.582]           0.21                0.593 / 0.582
  Pooled, five leagues                                                      1550    1.402      [1.312, 1.494]          < 0.001              0.598 / 0.582

Table 1: Overdispersion of the end split for shots. “Attractor share” is the mean over matches of
max( p̂i , 1 − p̂i ), observed and as expected under H0 (mean of 1,000 chance samples). *Bundesliga’s
open release covers only 34 matches; its estimate points the same way but is underpowered.
            Overdispersion ratio (obs. var / expected var)




                                                             1.75
                                                                     1.49                        1.54
                                                             1.50                                                                           1.40
                                                                                    1.33
                                                                                                                1.27
                                                             1.25                                                            1.15
                                                                                                                                      chance expectation
                                                             1.00
                                                             0.75
                                                             0.50
                                                             0.25
                                                             0.00
                                                                    La Liga          EPL        Serie A     Ligue 1       Bundesliga*Pooled, 5 leagues
                                                                    (n=379)        (n=380)     (n=380)      (n=377)         (n=34)       (n=1550)

Figure 2: Overdispersion ratio R for shots, five leagues and pooled. The dashed line marks the
chance expectation (R = 1). The muted bar is the underpowered Bundesliga sample.


3.2   Score state
A losing team pushes forward, which concentrates play near one goal; the end split could therefore
reflect score-chasing. Table 2 gives two controls: matches that are level at half-time (so no first-half
score effect), and counts restricted to shots taken while the score was exactly level, which removes
score-chasing at every moment of the match. Goals are tracked from shot outcomes; own goals
(about 1% of goals) are not.
    The effect survives both controls. It is smaller in matches level at half-time (R = 1.28) and
larger when only level-score shots are counted (R = 1.51), so live score-chasing does not generate
it. We also regressed the raw contrast ∆i = EndP,i − EndS,i on the match’s home-minus-away total
shot differential and its second-half-minus-first-half total shot differential, which are two natural
nuisance quantities; together they explain only R2 = 0.070 of the variance of ∆i .

3.3   Shots, shots on target, clear chances and goals
The question that motivates the paper concerns where dangerous play concentrates, so we repeat
the analysis for three stricter counts: shots on target (goals, saves, saves onto the post), clear
chances (shots with xG ≥ 0.1), and goals.

                                                                                                        8
                                                                                              Observed (n=379 matches)
                                120                                                           Simulated null (pure chance)

                                100
            Number of matches
                                80
                                60
                                40
                                20
                                 0
                                      0-.1   .1-.2   .2-.3    .3-.4   .4-.5   .5-.6   .6-.7      .7-.8   .8-.9    .9-1
                                                             Proportion of shots at End P

Figure 3: Distribution of the per-match share of shots at End P, La Liga 2015/16 (n = 379). Ob-
served matches (orange) show heavier tails than a chance simulation (gray).

                Sample                       All matches          Level at half-time           Shots while score level
                La Liga                      1.492 (379)        1.245 (146), p = 0.020          1.608 (272), p < 0.001
                Premier League               1.326 (380)        1.315 (177), p = 0.002          1.426 (293), p < 0.001
                Serie A                      1.545 (380)        1.224 (168), p = 0.021          1.704 (297), p < 0.001
                Ligue 1                      1.267 (377)        1.310 (167), p = 0.004          1.281 (293), p = 0.001
                Bundesliga*                   1.154 (34)         1.167 (14), p = 0.22            1.425 (24), p = 0.061
                Pooled                       1.402 (1550)       1.283 (672), p < 0.001         1.509 (1179), p < 0.001

Table 2: Overdispersion ratio R for shots (matches in parentheses) under two score-state controls.
Matches with fewer than six qualifying shots are dropped.


    The raw ratio falls from 1.40 for shots to 1.10 for shots on target and 1.12 for clear chances, and
is indistinguishable from 1 for goals (Table 3). This pattern is largely what Proposition 3 predicts
for a constant end tilt: because R = 1 + ρ(nh − 1), an unchanged ρ gives a smaller R when fewer
events are counted. The tilt itself is estimated at similar sizes for the three shot-based counts
(ρ̂ = 0.012 to 0.021, with overlapping intervals; Figure 4). For goals the evidence is uninformative
rather than negative: with 2.1 goals per match, the ratio expected under ρ = 0.0174 is only 1.018,
and the observed 0.993 (CI [0.955, 1.030]) is compatible both with that value and with none. Goals
are too sparse for this design to detect an effect of this size, and we make no claim about them
either way.

3.4   Is the excess dispersion a persistent end effect?
The Goal Attractor hypothesis in its strongest form says that the same physical goal stays busy for
the whole match. Proposition 4 turns this into a testable contrast. Using four windows per match
(minutes 0–23 and 23–45 of the first half; 45–68 and 68 onward in the second), the pooled estimates
are T̂ = 0.07 shots2 (bootstrap 95% CI [−0.47, 0.62]), against Û = 1.37 ([1.07, 1.69]), the value T
would take if the whole excess dispersion were a persistent end effect. The within-half covariance

                                                                      9
Count           Matches    Events       nh          R [95% CI]         R predicted at ρ̂ = 0.0174       p             ρ̂ [95% CI]
Shots              1550     38,712    23.5      1.402 [1.312, 1.494]              1.40              < 0.001     0.0174 [0.0135, 0.0210]
On target          1550     13,082     7.1      1.104 [1.023, 1.181]             1.107               0.002      0.0117 [0.0015, 0.0214]
Clear chances      1545      9,861     4.8      1.116 [1.050, 1.178]             1.066              < 0.001     0.0209 [0.0081, 0.0323]
Goals              1413      3,958     2.1      0.993 [0.955, 1.030]             1.018               0.63       0.0008 [0.0000, 0.0269]


Table 3: Pooled five-league results by type of event counted. The column “R predicted” applies
Proposition 3 with the shots estimate ρ̂ = 0.0174 and each count’s own harmonic-mean size nh .

                          All shots                                                                 nh = 23.5




                  Shots on target                                                                   nh = 7.1




                   Clear chances                                                                    nh = 4.8
                            ≥
                      (xG 0.1)



                             Goals                                                                  nh = 2.1

                                      0.00             0.01            0.02              0.03          0.04
                                             End-share dispersion ρ̂ (0 = chance); bars: bootstrap 95% CI



Figure 4: End-share dispersion ρ̂ by type of event counted, pooled over five leagues. Zero is
chance. Intervals are bootstrap 95%.


of adjacent windows (1.67) is almost identical to the covariance across half-time (1.61), so there
is no sign of the sign-flipped persistence a physical end effect would produce. The difference
T̂ − Û = −1.30 has bootstrap 95% interval [−1.75, −0.84], so a persistent end effect large enough
to explain the excess is rejected, and the upper√confidence limit for T is under half of Û. Under
the one-sided assumption cw ≥ c x , sd(δ) ≤ 0.62/2 ≈ 0.56 shots per window, small relative
to windows that carry about six shots. By Remark 2, a coefficient of variation of about 0.28 in a
team’s half-by-half intensity would produce the observed dispersion with no end effect at all.

3.5     Robustness
Threshold. The minimum of six shots per match is arbitrary; R is 1.402, 1.403 and 1.397 with minima
of 6, 10 and 15 shots (1,550, 1,549 and 1,508 matches; all p < 0.001).
    Parametric check. The beta-binomial maximum-likelihood estimate ρ̂ = 0.0174 (bootstrap 95%
CI [0.0135, 0.0210]) excludes zero without using the permutation construction, tying the finding
to a standard model class for overdispersed proportions (Cameron
                                                            √          and Trivedi 1998).
    Normal scores. Standardized proportions ( p̂i − 0.5)/ 0.25/ni have standard deviation 1.19
    √
(≈ 1.40) and heavier-than-normal tails (Figure 6).

3.6     An independent dataset
We applied the identical shot-based test to the FA Women’s Super League 2020/21 (130 usable
matches). The result is R = 1.16 (p = 0.094): not significant. With the sample’s own shot counts
and R⋆ = 1.40, Algorithm 4 gives power 0.84, so the sample could have detected an effect of


                                                                  10
                              Observed contrast T ̂




                          Value if a persistent end
              ff
             e ect explained all excess dispersion



                                                      −0.5        0.0      0.5      1.0       1.5
                                                         shots2 per window; bars: bootstrap 95% CI


Figure 5: Persistent-end contrast. Orange: the observed T̂. Gray: the value Û it would take if a
persistent end effect explained all excess dispersion. Pooled over four leagues plus Bundesliga
(n = 1550); intervals are bootstrap 95%.


the men’s-league size but not necessarily a smaller one. The data are compatible with a real but
smaller effect and with none, and one season does not allow more.

3.7   Two illustrative matches
At the same ground, Celta Vigo’s home matches against Real Sociedad and against Villarreal pro-
duced End P shares of 82% (18 shots to 4) and 18% (3 to 14). Both matches had the same attractor
share, 82%, but opposite labels, illustrating that the attractor can be either end and that its strength
can be large in a single match. These are extreme cases among 379 and are shown for illustration,
not as evidence.

3.8   Predictability within a match
A coach might act on a busy end in the opening minutes. We test how much of the pattern in a
half is predictable from an earlier part of the match. For each league, Table 4 gives the correlation
between the home-minus-away shot differential in minutes 0–23 and in the remainder of the first
half, and between the two halves.

           League               Within half (r, 0–23 vs. rest of half 1)     Across halves (D1 vs. D2 )
           La Liga                         0.172 (p < 0.001)                     0.149 (p = 0.004)
           Premier League                  0.105 (p = 0.041)                     0.303 (p < 0.001)
           Serie A                         0.165 (p = 0.001)                     0.271 (p < 0.001)
           Ligue 1                         −0.010 (p = 0.85)                     0.232 (p < 0.001)

      Table 4: Predictability of shot-differential patterns within a half versus across halves.

    Within-half correlations are weak (at most 0.17, and about zero in Ligue 1); in the Premier
League an early differential explains about 1% of the later one (r2 = 0.011). The positive across-
half correlations reflect persistent home-versus-away strength (m in Proposition 4), which cancels
from the end split.
    To turn this into a forecast, we use StatsBomb’s expected-goals value to define a clear chance
(xG ≥ 0.1) and predict each team’s second-half clear chances in La Liga with two nested Poisson


                                                             11
                                                           4
                                                                y = x (theoretical null)

                                                           3

                                                           2



                         Observed standardized quantiles
                                                           1

                                                           0

                                                           1

                                                           2

                                                           3

                                                                 3       2        1      0       1      2     3    4
                                                                      Theoretical quantiles (standard normal)

Figure 6: Q–Q plot of standardized proportions against standard normal quantiles, pooled (n =
1550). Tails bow away from the reference line in both directions, the signature of overdispersion.


regressions compared by 5-fold cross-validation: Model A uses the team’s leave-one-out season
rate and a home indicator, and Model B adds this match’s first-half clear chances and first-half xG.

                                                               Model A (pre-match information)            Model B (+ this match’s first half)
    Out-of-sample MAE                                                              1.242                                1.249
    Out-of-sample log-likelihood                                                  −1342.2                              −1340.8

Table 5: Cross-validated accuracy for second-half clear-chance counts, La Liga 2015/16 (n = 758
team-matches).

     Adding the match’s own first half does not improve out-of-sample accuracy. In the full-sample
fit the season rate ( β̂ = 0.301) and home indicator ( β̂ = 0.229) are strongly significant (p < 0.0001),
while first-half clear chances ( β̂ = 0.053, p = 0.088) and first-half xG ( β̂ = 0.031, p = 0.727) are
not; McFadden pseudo-R2 is 0.040.


4     Discussion and Limitations
What the evidence establishes is narrow and, we think, clear. In shot counts, the allocation of
events to the two physical ends varies across matches by more than chance allows (pooled R =
1.40; replicated in four leagues; robust to score state), so the Goal Attractor, read as a match-
level asymmetry in where goalmouth action falls, exceeds what coin-flip allocation predicts. The
effect is small: a typical underlying attractor share of about 55%, and an observed excess of 1.6
percentage points over the 58% that chance alone yields. The dispersion has similar size for shots
on target and clear chances, and goals are too sparse to test.


                                                                                           12
    What it does not establish is a persistent, end-linked mechanism. Proposition 1 shows the test
responds to any between-halves change in relative attacking rates, and Section 3.4 shows that a
persistent end effect of the size needed to explain the excess is rejected, while a modest amount
of half-by-half variation in team intensity (coefficient of variation near 0.28) reproduces it. We
therefore describe the finding as match-level end asymmetry beyond chance, without attributing
it to the ground, the weather, or any other fixed feature of the end. Such an attribution would
require data this study does not have, for example end identity linked to stadium geometry, wind,
sun or pitch condition, or tracking data.
    Several limitations apply. The data are one season per league from an open release, and Bun-
desliga is partial. The Poisson structure behind Proposition 1 is a modelling assumption, although
the permutation test needs only the exchangeability it implies under H0 . The window contrast
rests on stationary short-memory shocks, and its use as an upper bound requires cw ≥ c x . Own
goals are not tracked in the score-state analysis. The women’s league sample is too small to settle
whether the effect differs in size. Finally, the weak within-match predictability means the asym-
metry is not usable as an in-game signal; a monitoring tool would need a sequential statistic with
a measured false-alarm rate.


5   Conclusion
Nearly every football match has a busier goal, but only a small part of that is more than chance.
Across 1,550 matches in five leagues the end split of shots is overdispersed (R = 1.40, ρ̂ = 0.017),
replicates, survives score-state controls and appears with similar strength for shots on target and
clear chances. A persistent end-linked effect does not account for it, and the asymmetry is not
predictable enough within a match to act on. We provide the model, four properties of the statistic,
a test and a reproducible implementation, so that richer data on stadium geometry, weather and
tracking can be used to ask what makes a goal an attractor.


Data and Code Availability
All shot-event data are from StatsBomb Open Data (StatsBomb 2024), freely available at https://
github.com/statsbomb/open-data under StatsBomb’s public data license. A standalone Python
script implementing Algorithms 1–4 (data retrieval, end assignment, the permutation test, boot-
strap intervals, the beta-binomial fit, the outcome-specific analyses and the persistent-end con-
trast) is included as ancillary material and reproduces the tables in this paper from raw open data.


References

Cameron, A. Colin, and Pravin K. Trivedi. 1998. Regression Analysis of Count Data. Cambridge:
   Cambridge University Press.
Efron, Bradley, and Robert J. Tibshirani. 1993. An Introduction to the Bootstrap. New York:
    Chapman & Hall.
Good, Phillip I. 2005. Permutation, Parametric, and Bootstrap Tests of Hypotheses. 3rd ed. New York:
   Springer.



                                                 13
Johnson, Norman L., Adrienne W. Kemp, and Samuel Kotz. 2005. Univariate Discrete
    Distributions. 3rd ed. Hoboken, NJ: Wiley.
Kingman, J. F. C. 1993. Poisson Processes. Oxford: Oxford University Press.
Pollard, Richard. 1986. “Home Advantage in Soccer: A Retrospective Analysis.” Journal of Sports
     Sciences 4 (3): 237–48.
Price, Kelvin, Hengrui Cai, Weining Shen, and Guanyu Hu. 2022. “How Much Does Home Field
     Advantage Matter in Soccer Games? A Causal Inference Approach for English Premier
     League Analysis.” arXiv preprint, arXiv:2205.07193.
Qi, Minhao, Hengrui Cai, Guanyu Hu, and Weining Shen. 2025. “Time-Varying Home Field
    Advantage in Football: Learning from a Non-Stationary Causal Process.” arXiv preprint,
    arXiv:2506.11399.
Reich, Brian J., James S. Hodges, Bradley P. Carlin, and Adam M. Reich. 2006. “A Spatial
    Analysis of Basketball Shot Chart Data.” The American Statistician 60 (1): 3–12.
StatsBomb. 2024. StatsBomb Open Data [data set]. GitHub.
     https://github.com/statsbomb/open-data.
Yamada, Kazuhiro, and Keisuke Fujii. 2026. “STAMP: A Shot-Type-Aware Areal Multilevel
   Poisson Model for League-Wide Comparison of Basketball Shot Charts.” arXiv preprint,
   arXiv:2603.24015.




                                                14
