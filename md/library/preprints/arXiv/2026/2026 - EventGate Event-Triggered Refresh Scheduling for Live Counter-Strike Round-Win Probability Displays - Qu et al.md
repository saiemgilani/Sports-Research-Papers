<!-- source: library/preprints/arXiv/2026/2026 - EventGate Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays - Qu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.07298 -->
<!-- authors: Zhilei Qu, Yunchang Jiang, Beichen Ming, Enyi Yao -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-08; equations, tables and figures are NOT preserved - consult the PDF for those -->

# EventGate: Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays

                                        EventGate Preprint                                                                                                                       1




                                         EventGate: Event-Triggered Refresh Scheduling for
                                            Live Counter-Strike Round-Win Probability
                                                             Displays
                                                                             Zhilei Qu, Yunchang Jiang, Beichen Ming, and Enyi Yao



                                           Abstract—Live esports overlays carry the latest round-win             outcomes from individual game snapshots [1], [2], [5]–[9].
                                        probability forward between model calls. Fixed-period polling            In a live broadcast, viewers see the last predicted value until
                                        spends calls on quiet play and can still leave stale odds after a kill   the next refresh under the last-observation-carried-forward
arXiv:2612.07298v2 [cs.AI] 7 Dec 2026




                                        or bomb plant. We present E VENT G ATE, a causal scheduler that
                                        calls a frozen predictor to update the display when the scoreboard       (LOCF) convention [10]. Even with a trained predictor held
                                        changes. To avoid selection bias from scoring only at refresh            fixed, the broadcast pipeline must decide when to recompute
                                        times, we evaluate every policy on a common last-observation-            and publish that probability, a choice that has received far less
                                        carried-forward (LOCF) clock across more than 2.3 million                study.
                                        Counter-Strike states. Our latency experiments suggest ∆ ≲ T /2
                                        as a practical rule for the end-to-end trigger delay ∆ relative to          Live systems typically refresh on a fixed clock, calling the
                                        the polling period T . They also show that coalescing and fixed          predictor every few seconds or at every telemetry tick. A kill or
                                        trailing deferral outperform cooldowns during multi-kill bursts.         bomb plant between calls leaves viewers with pre-event odds
                                        On the Counter-Strike 2 holdout, scoreboard gating makes 43.4%           until the next poll. Shortening the interval reduces that wait,
                                        fewer calls and lowers displayed log loss by 0.00893 nats relative       but also makes minor positional changes move the win bar
                                        to 10-second polling. In a separate comparison, event gating
                                        with a team-level model lowers loss by 8.29 millinats against            and sends more updates to viewers. The additional inference
                                        polling a player-level model, 4.8× the 1.73-millinat gain from           load matters for commercial feeds and tournament dashboards
                                        upgrading the always-fresh predictor. Adding a uniform timeout,          serving hundreds or thousands of concurrent matches, partic-
                                        a cumulative team-health trigger, and low-clock polling removes          ularly when each call runs a wide attention or spatial model.
                                        80.5% of the 10-second timer’s staleness error and reaches the
                                        empirical cost–accuracy frontier without a secondary model.                 We propose E VENT G ATE, a causal refresh scheduler that
                                        On native 2 Hz Counter-Strike: Global Offensive (CS:GO) feeds,           uses a frozen predictor and triggers calls on observed elimi-
                                        scoreboard gating eliminates 95.3% of always-fresh calls, incurs         nations and bomb plants. Health changes and a quiet-period
                                        about 0.0032 nats more log loss than always-fresh inference, and         timeout can trigger additional calls when the scoreboard stays
                                        reduces the micro-jitter share from 88.8% to 10.4%. The lower
                                                                                                                 unchanged, while burst-aware debouncing controls the timing
                                        call rate yields an estimated 21.4× concurrent-match capacity at
                                        fixed inference throughput.                                              of closely spaced refreshes.
                                           Index Terms—Counter-Strike 2, esports analytics, event-               • We design E VENT G ATE (Section III), a causal refresh
                                        triggered sampling, last-observation-carried-forward evaluation,           policy that combines scoreboard event detection with quiet-
                                        live win-probability forecasting.                                          period timeouts, cumulative team-health triggers, and burst-
                                                                                                                   aware debouncing using a single frozen predictor.
                                                                 I. I NTRODUCTION                                • On the CS2 holdout, scoreboard gating makes 43.4% fewer

                                           A round of Counter-Strike 2 (CS2) or Counter-Strike:                    calls than 10-second polling while lowering displayed log
                                        Global Offensive (CS:GO) can spend much of its time in                     loss. Across professional CS2 and CS:GO evaluations, we
                                        cautious positioning before an opening kill, an exchange of                compare scheduling policies at fixed predictors and find
                                        eliminations, or a bomb plant changes the situation in seconds.            single-model extensions on the empirical cost–accuracy
                                        Five attacking Terrorists (Ts) face five defending Counter-                frontier (Section IV-B).
                                                                                                                 • On native 2 Hz CS:GO telemetry, measured crossovers
                                        Terrorists (CTs). The Ts win by eliminating all defenders
                                        or protecting a planted bomb until detonation. The CTs win                 suggest ∆ ≲ T /2 as a practical latency rule for competing
                                        by eliminating all attackers before a plant, holding them off              with period-T polling. Coalescing and fixed trailing deferral
                                        until the round clock expires, or defusing a planted bomb.                 outperform cooldowns during multi-kill bursts (Section IV-
                                        To track these shifts for viewers, live tournament broadcasts              C).
                                                                                                                 • We identify the post-event states that account for most
                                        and spectator overlays display a live estimate of the round-win
                                        probability p(t) ∈ (0, 1), the probability that the CTs win the            periodic staleness error and show that scoring only at each
                                        current round given the telemetry available at time t [1]–[4].             policy’s refresh ticks can reverse the comparison. In a sepa-
                                           Esports forecasting studies have largely compared how well              rate architecture comparison, the loss gap between an event-
                                        gradient-boosted trees, feed-forward networks, permutation-                gated team-level model and a periodically polled player-
                                        invariant set networks, and graph neural networks predict                  level model is 4.8× the gain from upgrading the always-
                                                                                                                   fresh predictor. We use measured inference throughput to
                                          Enyi Yao is the corresponding author.                                    estimate concurrent-match capacity (Sections IV-D–IV-E).
EventGate Preprint                                                                                                                   2



             II. BACKGROUND AND R ELATED W ORK                       event gating and periodic polling select different states for
A. Predicting Win Probability in Esports                             refresh. Scoring each policy only at its own refresh timestamps
                                                                     can reverse their ranking. We compare the probabilities that
   Hodge et al. formalized live win-probability forecasting for
                                                                     viewers see at every tick on a common LOCF clock.
professional Dota 2 broadcasts [4]. For the same task at round
scale in Counter-Strike, early models used team summaries
such as alive counts, health, equipment, and elapsed time.           C. Event-Driven Updates in Real-Time Systems
Xenopoulos et al. used gradient-boosted trees to value player           The choice of when to refresh also arises in remote estima-
actions through Win Probability Added (WPA), analyzed dif-           tion, where a receiver tracks a changing signal from intermit-
ferences between professional and amateur matchmaking, and           tent updates. For a Wiener process observed over a channel
built the ggViz system for probability-guided replay review [3],     with random delay, Sun et al. derived a threshold-based policy
[6], [11].                                                           that lowers mean-squared reconstruction error at the same
   Later studies incorporated individual player positions and        average sampling rate as periodic polling [18]. Delfani and
interactions. Xenopoulos and Silva used graph attention to           Pappas analyzed adaptive and event-driven sampling for real-
represent player interactions and released the Esports Tra-          time monitoring under communication constraints [19].
jectory and Action dataset (ESTA), a public 2 Hz CS:GO                  In a tactical esports broadcast, the displayed round-win
replay dataset whose standard benchmark samples one random           probability can stay nearly flat during positioning and jump
frame per round, where vector models led [5], [7]. In CS2,           when the scoreboard changes. We evaluate the resulting dis-
Szmida and Toka used temporal heterogeneous graph networks           play with binary log loss. Several scoreboard events can arrive
to attribute player credit [8]. Huang et al. compared classical,     in a sub-second exchange, so a scheduler must handle closely
sequence, and graph models on per-second Inferno snapshots,          spaced kills causally and preserve the effect of trade kills
where classical and graph models performed similarly [9].            on the next prediction. It must also limit small on-screen
Čech sampled kills, bomb plants, round starts, and quiet            fluctuations and fit the inference capacity available to serve
intervals at 10-second spacing to train XGBoost and feed-            thousands of simultaneous matches.
forward networks, which performed similarly [2]. Bishop’s
multi-map CS2RB benchmark compared team-level XGBoost                         III. E VENT G ATE D ESIGN M ETHODOLOGY
and multilayer perceptrons (MLPs) with permutation-invariant
player models (Deep Sets and Set Transformer) on a five-             A. System Overview and Display Formulation
second grid, with a small, consistent lead for the player models        Fig. 1 shows two ways to schedule inference on the same
[1].                                                                 live telemetry stream x(t) with the same frozen predictor f (x).
   These benchmarks compare predictors on sampled game               In the top lane, a wall-clock timer calls the predictor every T
states. We hold their published or replicated predictors fixed       seconds. In the bottom lane, E VENT G ATE uses a lightweight
to isolate the deployment decision of when to refresh the            scoreboard event check before inference. Ticks that bypass
displayed probability.                                               the predictor keep the last probability on the LOCF overlay.
                                                                     The Burst Debouncer controls when detected events call the
B. Evaluating Live Predictions Over Time                             predictor during sub-second exchanges, within the system’s
                                                                     latency budget.
   A live overlay communicates both the predicted outcome
                                                                        Consider a contiguous round segment observed at times-
and its probability. We evaluate those probabilities with strictly
                                                                     tamps t0 < t1 < . . . < tL−1 with fixed spacing ∆t (5.0
proper scoring rules, including natural-log loss and the Brier
                                                                     s on CS2RB and 0.5 s on native 2 Hz ESTA). The outcome
score [12], [13]. Classification accuracy discards confidence,
                                                                     y ∈ {0, 1} equals 1 for a CT win. At slot i, a call to the frozen
and the area under the receiver operating characteristic curve
                                                                     predictor gives the fresh probability pi = f (x(ti )) ∈ [0, 1].
(ROC-AUC) is invariant to strictly increasing transformations
                                                                     A causal policy π sets the binary call decision ci ∈ {0, 1}
of the scores. A model can therefore classify or rank states
                                                                     using only information available through ti , with a required
well while displaying poorly calibrated odds. Neural-network
                                                                     initialization call c0 = 1. The most recent call index τ (i)
studies distinguish calibration diagnostics such as expected
                                                                     determines both the LOCF display value and its age.
calibration error (ECE) from corrections such as temperature
                                                                                      (π)
scaling, and esports forecasts can drift in calibration as the                       pdisp (i) = pτ (i) ,
distribution of game states changes over time [14], [15].                                 τ (i) = max{j ≤ i : cj = 1},            (1)
   Live-sports studies motivate evaluating the entire displayed                          (π)
forecast path. Yeh et al. evaluated NBA forecasts with time-                       age         (i) = ti − tτ (i) .
indexed calibration surfaces and paired loss differences [16].         We score every schedule at the same live timestamps using
Brill et al. showed that serial dependence within matches            Brier score [12] and natural-log loss in nats (one millinat,
reduces the effective sample size and makes intervals that           or mnat, equals 10−3 nats). Following CS2RB [1], we clip
treat plays as independent too narrow, motivating match-             probabilities with ε = 10−6 .
level clustering [17]. Pipping-Gamón and Wyner examined
sequential calibration and the sensitivity of LOCF displays                      ℓ(p, y) = −[y ln p̃ + (1 − y) ln(1 − p̃)],
evaluated on a fixed clock in basketball and football [10].                              p̃ = clip(p, 10−6 , 1 − 10−6 ),          (2)
Several esports benchmarks score only selected states, but                     BS(p, y) = (p̃ − y) .      2
EventGate Preprint                                                                                                                                                                            3



                                  (a) Fixed-Period Polling                                                                                      Kill                      Plant
                                                                     poll every T                                           1                                                     Stale gap

     Live Telemetry x(t)                   Fixed Timer                                                     Frozen
                                           period T                                                        model f (x)     p
                  Kill   Plant
                                                                                                                                 Micro-jitter
                                                                                                                            0


                                  (b) E VENT G ATE (Ours)
   2–64 Hz                                                                                                                  1                          Synced (3 calls)
                                                          ei =1
                                   Event Gate ei                  Burst Debouncer                          Frozen
               Team HP & clock                                                                             model f (x)
                                    kills, plant, HP, H             window W (coalesce)                                    p

                                                                                                                            0
                                                                     Quiet bypass (70–95%): hold pτ (i)


             Telemetry                             Refresh Scheduling                                     Predictor                              Live LOCF Overlay
                                                      True p∗ (t)              Model call             Stale error        Quiet bypass


Fig. 1. Architecture and live overlay comparison between fixed-period polling (top) and E VENT G ATE (bottom). Both pipelines read the same telemetry stream
x(t) and invoke the same frozen predictor f (x). Periodic polling fires on a fixed clock T , producing quiet-period micro-jitter and shaded stale-error gaps
after kills and bomb plants. E VENT G ATE routes quiet ticks along a bypass path, debounces combat bursts over window W , and holds the previous probability
until the predictor is called again.

                                                             (π)
We also report displayed 10-bin ECE on pdisp , equal-round-                                      since the most recent player-level call exceeds δ. Algorithm 1
weighted log loss, and the micro-jitter share, defined as the                                    specifies both baselines for the empirical comparison of dis-
fraction of displayed updates with |∆p| < 0.02.                                                  play loss and call cost.

B. Scoreboard Event Gating and Lightweight Extensions                                            C. Pipeline Latency and Burst-Aware Debouncing
   The scoreboard indicator ei fires at segment start (e0 = 1),
                                                                                                    A scoreboard event and its on-screen refresh can be sepa-
when either team loses a player, and when the bomb is planted
                                                                                                 rated by telemetry ingestion, packet buffering, inference, and
(Algorithm 1, item 1). The scoreboard event check reads
                                                                                                 rendering. We represent this end-to-end lag by ∆ using the
the two alive counts and the bomb-plant flag without feature
                                                                                                 delayed policy πdel (∆) in Algorithm 1. The bottom row of
preprocessing or auxiliary inference. Fig. 2 puts three policies
                                                                                                 Fig. 2 illustrates a transition whose displayed probability stays
on the same 25-second segment, each with three model calls.
                                                                                                 stale during the delay. If event times are uniform within a
A 10-second timer leaves the pre-kill probability on screen
                                                                                                 polling interval, a period-T timer waits T /2 on average after
after the CT elimination at 5 s. The figure also shows a gate
                                                                                                 an event. We measure the crossover ∆∗T at which the delayed
delayed by 5 s. The on-time gate calls at the elimination and
                                                                                                 gate and the timer have equal displayed log loss.
the bomb plant at 20 s, leaving intermediate ticks unrefreshed.
                                                                                                    On feeds sampled at 2 Hz or faster, trigger delays also
   During a long standoff, accumulated damage or a dwindling
                                                                                                 matter when several eliminations arrive within one or two
clock can change the round outlook even if the alive counts and
                                                                                                 seconds. A broadcast graphics engine or a rate-limited odds
bomb status stay fixed. Algorithm 1 defines three extensions
                                                                                                 service may group such triggers within a debounce window W
that can be combined with scoreboard gating and use the same
                                                                                                 to avoid repeated refreshes. Algorithm 2 defines four causal
predictor.
                                                                                                 policies. Fig. 3 illustrates their output for W = 2.0 s over
1) The uniform quiet-period safety timeout πto (H) forces a                                      three kills in 1.5 s, from 5v5 through 4v5 and 4v4 to 4v3.
    refresh when H seconds have elapsed since the last refresh                                      In Fig. 3, leading-plus-trailing coalescing (πcoal ) refreshes
    (e.g., 20–30 s), capping display age with a single setting                                   immediately on the first kill and calls once more at t = W to
    across round phases.                                                                         incorporate the other two eliminations. Fixed-window trailing
2) The cumulative team-health (HP) drop trigger πhp (∆HP )                                       deferral (πtrail ) makes only the trailing call and accepts up
    tracks total surviving team health Hi = ct_hpi + t_hpi .                                     to W seconds of lag. Resetting trailing debounce (πtreset )
    It triggers when the drop since the last refresh reaches ∆HP                                 restarts the window on each kill, postponing the update until
    (e.g., 50 HP), capturing grenade and chip damage between                                     3.5 s in this exchange. Refractory cooldown (πcool ) ignores
    kills.                                                                                       both subsequent triggers without a trailing call, leaving the
3) The low-clock endgame trigger πend fires on entry into the                                    displayed 4v5 odds favoring the wrong team until another
    low-clock window, with 20 s left on the round clock before                                   trigger or the round ends.
    a plant or 15 s left on the bomb timer after a plant. It can
    also poll every 10 s while the window is active.
   We compare these rules with phase-aware dynamic timers                                        D. Continuous Display Evaluation and Causal Controls
πphase , which apply separate timeout caps in 5v5 openings,                                         We score the probabilities viewers see over the full LOCF
active combat, and low-clock endgames, and with two-model                                        display clock for every policy (Eqs. 1–2). Event gating tends
cascade gates πcasc (δ). The cascade runs a lightweight aggre-                                   to refresh immediately after uncertain transitions such as kills
gate predictor on every tick and calls the heavier player-level                                  and bomb plants, while periodic polling also samples calmer
predictor when the absolute change in aggregate probability                                      states, including rounds whose outcomes are closer to settled.
EventGate Preprint                                                                                                                                                                                                    4




                                                       0s                              5s                          10 s                         15 s                     20 s                       25 s
                                              5v5, pre-plant                      4v5, pre-plant               4v5, pre-plant           4v5, pre-plant            4v5, planted                 4v5, planted

                                                Segment start                 CT elimination                   Quiet interval           Quiet interval            Bomb plant                 Post-plant quiet

  10 s periodic timer                             Call p(0)                        Hold p(0)                    Call p(10)               Hold p(10)                Call p(20)                  Hold p(20)
  Phase 0; 3 calls                                 age 0 s                    stale transition                    age 0 s                   age 5 s                     age 0 s                   age 5 s
  2.5 s mean age

   EventGate (ours)                               Call p(0)                         Call p(5)                   Hold p(5)                Hold p(5)                 Call p(20)                  Hold p(20)
   0 s lag; 3 calls                                age 0 s                           age 0 s                      age 5 s                  age 10 s                     age 0 s                   age 5 s
   3.3 s mean age

  Delayed event                                   Call p(0)                        Hold p(0)                    Call p(10)               Hold p(10)               Hold p(10)                   Call p(25)
  5 s lag; 3 calls                                 age 0 s                    stale transition                    age 0 s                   age 5 s              stale transition                 age 0 s
  3.3 s mean age

                      EventGate call                    Periodic call                          Delayed call                     LOCF hold                  Stale transition                  Carry forward


Fig. 2. Illustrative 25-second Counter-Strike round segment under LOCF display evaluation. Shaded slots invoke the fixed predictor p(t); unshaded slots
carry the previous prediction forward. Red borders mark slots in which the display still shows a pre-event probability after an elimination or bomb plant.

Algorithm 1. Causal Grid-Level Refresh Policies in E VENT G ATE (Segment Indices i = 0, . . . , L − 1; Cadence ∆t)
1) Scoreboard event indicator. Set e0 =1. For i≥1, ei =1[ct_alivei <ct_alivei−1 ∨t_alivei <t_alivei−1 ∨(plantedi =1∧plantedi−1 =0)].
2) Periodic timer πper (T ). With step count m = T /∆t and validation-selected phase ϕ ∈ {0, . . . , m − 1}, set c0 = 1 and ci = 1[i ≡ ϕ (mod m)].
3) Event gate πevt and uniform timeout πto (H). Initialize c0 = 1, τ ← 0. For i ≥ 1, trigger ci = 1 if ei = 1 (or ti − tτ ≥ H for πto (H)); set τ ← i
   whenever ci = 1.
4) Delayed event πdel (∆). With lag d = ∆/∆t slots, set c0 = 1 and trigger ci = 1 when i ≥ d and ei−d = 1 (end-of-segment drops optionally restored
                                  wrap
   on earliest unused slots by πdel     ).
5) Health and clock triggers (πhp , πend , πrich ). Let Hi = ct_hpi + t_hpi . Cumulative HP-drop πhp (∆HP ) fires when ei = 1 or Hτ − Hi ≥ ∆HP
   (∆HP ∈ {30, 50, 75, 100}). Low-clock flag ui = 1[(plantedi = 0 ∧ elapsed_si ≥ 95) ∨ (plantedi = 1 ∧ time_since_planti ≥ 25)]
   triggers on entry (πend ) or polls every 10 s while ui = 1.
6) Phase-aware dynamic schedule (πphase ). Partition play into intact 5v5 opening (ct_alive = t_alive = 5∧planted = 0), active combat/post-plant,
   and low-clock endgame (ui = 1); fire when ei = 1 or ti − tτ hits phase cap Hopen ∈ {10, 15, 20} s, Hcombat ∈ {30, ∞} s, or Hend ∈ {10, ∞} s.
7) Lightweight cascade gate πcasc (δ). Evaluate validation-selected aggregate model fagg on every slot i to obtain pagg (i); invoke heavy player model
   fplayer at c0 = 1 and whenever |pagg (i) − pagg (τ )| > δ (plus ei = 1 for hybrid πcasc∨evt (δ)), with a separate threshold δ ∗ selected on validation
   data for each map.
8) Deployable equal-budget k-slot blocks. Partition i ≥ 1 into blocks Bb = {1 + bk, . . . , (b + 1)k}. On each complete block (|Bb | = k), event-or-deadline
   calls once at the earlier of the first observed event in the block and its validation-selected deadline d; periodic calls once at validation slot ϕ.


                   (a) Coalesce (πcoal )                                                 2 calls · 0 s lead                     (b) Fixed trailing (πtrail )                                     1 call · ≤ W lag

                     4v5    4v4             4v3                                                                                   4v5     4v4              4v3

                             window W = 2.0 s                                                           CT                                window W = 2.0 s
             0.8                                            flush to 4v3                                                  0.8                                             single flush
   pCT (t)




             0.5                                                                                                          0.5



             0.2                                                                                         T                0.2


                      0              1                 2                      3                   4                                0                   1            2                    3                 4

                   (c) Resetting trailing (πtreset )                                    1 call · 3.5 s stall                    (d) Cooldown (πcool )                                            1 call · 2 dropped


                                                                                                        CT                                cooldown W = 2.0 s
             0.8                                                                                                          0.8
                                                       restarted W = 2.0 s
   pCT (t)




             0.5                                                                                                          0.5
                                                           delayed to 3.5 s


             0.2                                                                                         T                0.2                                                 stuck < 0.5 (wrong leader)


                      0              1                 2                      3                   4                                0                   1            2                    3                 4
                                                   Time t (s)                                                                                                    Time t (s)
                                                            ∗
                                                   True p (t)                       Displayed pdisp (t)              Model call           Dropped event             Stale error


Fig. 3. Displayed CT win probability pdisp (t) and illustrative reference probability p∗ (t) across the four causal debounce filters (Algorithm 2, W = 2.0 s)
during a three-kill exchange (5v5 → 4v5 → 4v4 → 4v3 in 1.5 s). (a) Coalescing updates at t = 0 s and flushes to 4v3 at t = W . (b) Fixed trailing deferral
uses one call at t = W after a delay bounded by the window length. (c) Resetting trailing debounce restarts its timer on each kill, delaying sync to 3.5 s. (d)
Refractory cooldown drops the second and third kills, leaving the display stuck below 0.5 while CTs lead.


Scoring only at each policy’s own calls therefore compares                                                           We use two equal-budget controls to assess the value of
different parts of the round and can penalize the scheduler for                                                    event alignment while accounting for call counts, burstiness,
responding to events.                                                                                              and forecast age.
EventGate Preprint                                                                                                                                         5



Algorithm 2. Causal Debounce Filters on Native 2 Hz Telemetry (W ∈                                             TABLE I
{0.5, 1.0, 1.5, 2.0, 3.0, 5.0} s)                                                E VENT G ATE VS . VALIDATION -S ELECTED 10-S ECOND P ERIODIC T IMER
                                                                                                      ACROSS P RIMARY C OHORTS
1) Leading-plus-trailing coalescing πcoal (W ). On the first event ei = 1
   when idle, evaluate immediately (0 s leading lag) and open a busy window
   ending at tend = ti + W . Any events in (ti , tend ] set pending without     Cohort (matches)           Calls Saved ∆ LL (nats)                   95% CI
   calling the model; at tend (or segment end), if pending is true, run one     CS2RB later (1,536)              43.4%      −0.00893 [−0.00940, −0.00846]
   trailing flush and reset.                                                    CS2RB original (1,048)           43.6%      −0.00869 [−0.00927, −0.00810]
2) Fixed-window trailing deferral πtrail (W ). On the first event ei = 1 with   ESTA 2 Hz post-val. (58)         25.3%      −0.02110 [−0.02399, −0.01811]
   no active timer, schedule one evaluation at tfire = min(ti + W, tL−1 );      ESTA 2 Hz disjoint (211)         23.4%      −0.02079 [−0.02242, −0.01915]
   absorb subsequent events before tfire .
                                                                                Differences are E VENT G ATE minus 10 s timer in nats (negative favors
3) Resetting trailing debounce πtreset (W ). Identical to πtrail (W ), except
                                                                                E VENT G ATE). Calls Saved reports call reduction relative to 10 s polling.
   every event j arriving before tfire extends tfire ← min(tj + W, tL−1 ).
                                                                                The 58 post-validation matches are a chronological subset of the 211 disjoint
4) Refractory cooldown (drop) πcool (W ). Evaluate on ei = 1 only if ti −       matches. Full nine-cohort metrics appear in Table S3.
   tτ ≥ W ; drop all events inside W seconds of the last evaluation with no
   trailing flush.
                                                                                features. Deep Sets [21] and Set Transformer [22] addition-
                                                                                ally use 10 × 10 spatial player tokens. For CS2 model-size
• The retrospective exact-age yoked swap reassigns complete                     comparisons and native 2 Hz ESTA evaluation, we implement
  schedules among equal-length segments on the same map.                        Bishop’s predictors [1], Čech’s feed-forward network (FFN)
  This retains the schedule’s call count, spacing, and every bin                [2], and Xenopoulos and Silva’s token-only DeepSet [5].
  of the forecast-age histogram while breaking its alignment                    Repeated training of the 16 ESTA reference fits reproduces the
  with the original events. The swap uses completed segments.                   saved validation and test predictions exactly. Table S2 reports
• The deployable equal-budget k-slot block design assigns
                                                                                calibration, and Appendix A and Table A-I specify features
  one call per complete nonoverlapping block (Algorithm 1,                      and model settings.
  item 8). The event-or-deadline scheduler fires on the first
                                                                                     c) Study Design, Statistical Inference, and Hardware:
  observed event before its deadline and otherwise fires at the
                                                                                We specified five contrasts and their practical margins be-
  deadline. We compare it with validation-selected periodic
                                                                                fore evaluating later CS2RB matches. Forecast models, timer
  phases, age-matched placebos, and uniform random timing
                                                                                phases, and the thresholds for the separate cascade com-
  under the same per-block call budget.
                                                                                parison were selected on validation data. We use a paired
                                                                                bootstrap of whole HLTV matches, pooling losses and counts
         IV. E XPERIMENTAL R ESULTS AND A NALYSIS                               within each draw to retain within-match dependence [17].
A. Experimental Setup                                                           The primary display comparison uses 10,000 draws for its
                                                                                95% interval. The five prespecified contrasts use 20,000 draws
      a) Datasets and Chronological Splits: We report nine                      and Bonferroni-adjusted 99% intervals (Table S5). Following
evaluations on two public corpora of professional matches,                      CS2RB’s convention, we average per-seed log losses to repre-
CS2RB v1.0 (CS2, 2026) [1] and ESTA (CS:GO, 2021–                               sent deployment of one checkpoint. Section IV-D checks the
2022) [5]. Each split assigns whole HLTV matches to training,                   comparison under ensembling.
validation, or evaluation. Some evaluations reuse matches                          We benchmark inference on an idle Linux workstation with
at different scoring cadences (supplementary Table S1). The                     an AMD Ryzen 7 9800X3D CPU and an NVIDIA RTX 5070
primary CS2RB holdout comprises 1,536 later matches on six                      GPU. After warm-up, we time 10–300 runs per configuration.
active tournament maps, with 68,348 rounds and 1,192,077                        GPU timings include transfers in both directions.
five-second states. We also evaluate the original test split
(1,048 matches and 711,651 states on seven maps) and a local
Inferno refit (80 matches and 32,415 states).                                   B. Main Performance and Cost-Accuracy Frontier
   We retain live states with at least one CT alive and an                         Table I, Table II, and Fig. 4(a) compare call counts and loss
elapsed clock below 115 s before a plant or 40 s after a                        on CS2RB and native 2 Hz ESTA. All nine cohorts appear in
plant. Gaps and clock resets start a new segment. For the                       Table S3 and Fig. S1(b). Display loss rises as polling slows
trigger extensions, we join team health and time since the                      from 10 s to 20 s, while E VENT G ATE reaches the empirical
bomb plant by recording, round, and observation time in each                    cost–accuracy frontier.
of the 13 map files. ESTA’s native 2 Hz resolution (∆t = 0.5                       On the later CS2RB holdout, pure scoreboard gating makes
s) supports replication on a five-second grid and evaluation at                 43.4% fewer calls than 10-second polling (call ratio 0.5660)
native resolution. Its 211 out-of-sample matches contain 6,358                  and lowers displayed log loss by 0.00893 nats (Table I). It uses
rounds and 1,133,411 native frames, including a chronological                   70.4% fewer calls than always-fresh inference and removes
subset of 58 matches after the validation cutoff (1,815 rounds                  64.0% of the 10-second timer’s excess loss above always-fresh
and 325,032 frames).                                                            inference (Table II). Its forecasts are 11.7 s older on average
      b) Fixed Forecast Models: Each scheduling comparison                      than those from the 10-second timer (14.1 s vs. 2.4 s). Brier
evaluates a frozen predictor. For CS2RB we use published                        score falls by 0.00341, and equal-round-weighted log loss falls
predictions from all 336 checkpoints (seven maps, three                         by 0.01079 nats (Table S3).
training scales of 20%, 50%, and 100%, four architectures,                         All nine evaluations favor scoreboard gating in their dis-
and four seeds), together with publisher-tuned XGBoost and                      played log loss point estimates. The 95% confidence intervals
MLP models [1]. XGBoost [20] and MLP use 28 team-level                          for the two 27-match evaluations on five-second temporal test
EventGate Preprint                                                                                                                                                          6




                                                                                                                                         On time         5 s delay

                                                                               Event / timeout                 Anubis
      Excess display log loss (mnat)

                                       50                                      Periodic timer
                                                                               Cascade                        Ancient
                                       40         20 s                         HP trigger
                                                                               5v5 timer                       Mirage
                                       30                15 s                  5 s delay                        Nuke
                                                                               Age-yoked
                                                                               Fresh aggregate                  Dust2
                                       20
                                                                  10 s
                                                                                                              Inferno
                                       10                                                                                     −8.93
                                                                                                               Pooled
                                       0                                                                                                                         +6.00
                                            20        40           60          80              100                      −12      −8        −4        0        4         8
                                                 Heavy-model calls per 100 live states                                        Log-loss difference vs. 10 s timer (mnat)
                                                                   (a)                                                                             (b)

Fig. 4. Primary CS2RB later holdout results (1,536 matches; 1,192,077 five-second states). (a) Cost-accuracy Pareto frontier comparing fixed periodic timers,
single-model E VENT G ATE variants (event, HP, timeout), 5v5 phase timers, two-model cascade gating (which also executes the aggregate model on 100% of
snapshots), always-fresh aggregate display, 5 s delayed event signaling, and exact-age yoked controls. (b) Per-map 95% match-bootstrap CIs relative to the
10-second timer: on-time E VENT G ATE improves all 6/6 maps (−6.09 to −10.31 mnat), whereas a single 5-second delay reverses all 6/6 maps (+4.48 to
+7.95 mnat).


                             TABLE II                                                                    tive interval ([−2.69, −0.54] mnat) that crosses the practical
   R EPRESENTATIVE R EFRESH P OLICIES ON CS2RB L ATER H OLDOUT                                           threshold of −1.00 mnat (Table S5).
                 (1,192,077 F IVE -S ECOND S TATES )
                                                                                                            Health and clock triggers improve the single-model frontier
Refresh Policy                                                   Calls   Disp. LL   vs. 10 s     ECE     (Table II, Fig. 4(a), Table S8). A cumulative drop of at least 50
                                                                                                         HP captures grenade and chip damage between kills, lowering
Always-fresh (upper bound)                                      100.0%   0.45124     −13.96     0.0027
10 s periodic timer                                              52.3%   0.46519       0.00     0.0029   loss by 0.82 mnat on CS2RB and by 0.56–0.98 mnat on 2 Hz
20 s periodic timer                                              28.4%   0.48956     +24.37     0.0043   ESTA for roughly 3 percentage points more calls. Combining
E VENT G ATE (scoreboard)                                       29.6%    0.45627      −8.93     0.0043   it with scoreboard gating, a 30 s timeout, and 10 s low-clock
Event + 30 s timeout                                            34.8%    0.45470     −10.49     0.0035   polling reaches 0.45396 nats with calls on 39.7% of ticks
Event + HP ≥ 50 + 30 s timeout                                  37.3%    0.45419     −11.00     0.0037   and removes 80.5% of 10-second polling’s staleness error on
Event + HP + 10 s end. + 30 s to.                               39.7%    0.45396     −11.23     0.0036
                                                                                                         CS2RB. On the same holdout, a single 30 s timeout gives
Phase: 5v5 15 s poll + event                                    38.8%    0.45499     −10.20     0.0035
Cascade (rate-matched)†                                         29.7%    0.45574      −9.45     0.0059
                                                                                                         0.45470 nats with calls on 34.8% of ticks, improving on 15
Always-fresh aggregate†                                          0.0%    0.45296     −12.23     0.0057   s polling limited to intact 5v5 openings (0.45499 nats with
Calls report percentage of live states invoking the player-level model. “vs.                             calls on 38.8% of ticks). Extended quiet spans also occur in
10 s” is paired display log-loss difference in millinats (mnat). †Requires                               mid-round lurks and post-plant fakes.
running the aggregate model on 100% of live states. Complete policy sweep                                   On native 2 Hz ESTA, pure gating beats the validation-
in Table S8.
                                                                                                         matched cascade by 2.19 mnat on Set Transformer and 1.72
                                                                                                         mnat on Deep Sets. On CS2RB, the rate-matched cascade
grids cross zero (Table S3). On native 2 Hz CS:GO telemetry,                                             improves aggregate loss by 0.52 mnat over pure gating while
where triggers can fire on the 0.5 s grid, the gain over 10-                                             running the aggregate predictor on every tick. It incurs 4.56
second polling is 0.02079 nats across 211 disjoint matches                                               mnat more loss on scoreboard transitions and 3.63 mnat
and 0.02110 nats on the post-validation subset. Relative to 2                                            more post-plant, consistent with the aggregate gate under-
Hz always-fresh inference (0.46536 nats), scoreboard gating                                              reacting when a kill alters positioning (Fig. S1(a)). If aggregate
(0.46857 nats) eliminates 95.3% of calls with a loss increase                                            inference already runs on every tick, directly displaying its
of about 0.0032 nats. It also improves on 5-second polling by                                            always-fresh prediction beats pure cascade gating until the
8.43 mnat with 58.2% fewer calls (Table S7).                                                             cascade calls the heavier model on more than 44% of ticks
   On-time event gating lowers loss on every CS2RB holdout                                               (dotted line, Fig. 4(a)).
map by 6.09–10.31 mnat while cutting calls by 40.1%–47.2%
(Fig. 4(b), Table S4). A 5-second trigger delay reverses the
comparison on all six maps, increasing loss by 4.48–7.95 mnat                                            C. Real-Time Latency Budgets and Multi-Kill Debouncing
and by 6.00 mnat pooled. Restoring end-of-segment calls in                                                  We swept trigger delays ∆ from 0 to 10 s on native 2 Hz
a budget-preserving control still leaves a 5.80 mnat penalty,                                            ESTA to locate the crossovers suggested by the CS2RB delay
indicating that delay accounts for the reversal. The reversal                                            reversal in Fig. 4(b). Excess displayed log loss rises nearly
holds across maps on the original test split, and the Bonferroni-                                        linearly with delay (Fig. 5(a)). Pure E VENT G ATE matches
adjusted 99% intervals clear the practical thresholds for all                                            5-second polling at 2.32 s (95% CI [1.82, 2.75] s) and 10-
four prespecified scheduling contrasts. The fifth comparison,                                            second polling at 6.36 s ([5.79, 6.92] s). A 30-second quiet-
for the player model on matched quiet intervals, has a nega-                                             period timeout extends the respective crossovers to 2.72 s and
EventGate Preprint                                                                                                                                            7




                                                            Event gate                                          Leading + trailing     Cooldown
                                                            Gate + 30 s timeout                                 Fixed trailing         Resetting trailing
                                      35
     Excess display log loss (mnat)



                                      30
                                      25                                                           10 s timer

                                      20                                   6.36 s

                                      15
                                                                                                   5 s timer
                                      10
                                                   2.32 s                                                                                         W=0s
                                      5
                                      0
                                           0   2          4            6          8   10                0.06          0.07          0.08          0.09
                                                   End-to-end trigger latency (s)                               Model evaluations per second (Hz)
                                                                (a)                                                              (b)

Fig. 5. Native 2 Hz ESTA latency and debounce analysis (211 disjoint matches; 1,133,411 native 0.5 s frames; Set Transformer). (a) Excess display log loss
over 2 Hz always-fresh inference vs. end-to-end trigger latency ∆, locating bootstrapped crossover thresholds ∆∗5s = 2.32 s and ∆∗10s = 6.36 s against 5 s
and 10 s timers (shaded bands: 95% match-bootstrap CIs). (b) Cost-accuracy Pareto curves across debounce windows W ∈ [0, 5] s (open markers: W = 5 s):
coalescing limits excess loss at short windows. At 5 s, fixed trailing deferral uses fewer calls than refractory cooldown and yields lower loss, while resetting
the trailing timer saves the most calls at the highest loss.


7.25 s. The crossovers change little on the 58 post-validation                             D. Why EventGate Works: Staleness, Stability, and Controls
matches or with the hybrid Deep Sets and Čech FFN predictors                                   a) Resolving the Forecast-Age Paradox: Displayed loss
(Table S6).                                                                                depends on which game states a forecast is carried across. On
   The measured crossovers for pure gating span 0.46 T to                                  CS2RB, 10-second polling gives a mean forecast age of 2.4
0.64 T . This suggests ∆ ≲ T /2 as a practical latency target,                             s, versus 14.1 s for E VENT G ATE, yet the timer has higher
consistent with the mean wait of a period-T timer when events                              displayed log loss. Under polling, 52.3% of states are fresh
arrive uniformly within its interval. On CS2RB, five-second                                and incur zero excess loss, and 35.7% retain a prediction
archive slots already contribute roughly 2.5 s of mean lag                                 with an unchanged scoreboard, incurring 2.31 mnat of excess
under the same approximation. Adding one slot raises the esti-                             loss per state and accounting for 5.9% of total excess loss
mated mean lag to 7.5 s, beyond the 6.36 s crossover measured                              over always-fresh inference. The remaining 12.0% retain a
against 10-second polling on ESTA. This is consistent with the                             prediction after an elimination or plant. These states incur
reversal observed on all six CS2RB holdout maps.                                           109.62 mnat of excess loss per state, 47.5× the unchanged-
   On native 2 Hz ESTA, 20.3% of combat events are followed                                scoreboard rate, and contribute 94.1% of total excess loss (95%
by another within 1 s, 35.3% within 2 s, and 57.4% within                                  CI [93.6%, 94.7%], Fig. 6(a)). On native 2 Hz CS:GO, stale
5 s. Unthrottled gating averages 0.0937 calls/s, 95.3% below                               post-event states account for 96.1% of excess loss under 5-
always-fresh inference and 58.2% below 5-second polling.                                   second polling (a 160× per-state rate gap) and 97.6% under
Fig. 5(b) and Table S7 compare four ways to reduce calls                                   10-second polling. On CS2RB, the alive-count trigger alone
further. Unless a timer is named, call and loss changes below                              captures 98.3% of the gain over round-start-only scoring and
are relative to unthrottled gating.                                                        beats 10-second polling by 6.00 mnat. Adding bomb plants
                                                                                           lowers loss by a further 2.93 mnat for 2.1 percentage points
• Leading-plus-trailing coalescing responds to the opening
                                                                                           more calls.
  kill immediately and adds at most 1.01 mnat with a 1–2 s
                                                                                                b) Broadcast Visual Stability, Calibration, and Ensem-
  window. At W = 5 s it uses 13.4% fewer calls and retains
                                                                                           bling: On native 2 Hz ESTA, always-fresh inference averages
  a 14.47-mnat advantage over 10-second polling.
                                                                                           73.2 display updates per segment, with 88.8% of updates be-
• Fixed-window trailing deferral saves 11.8% of calls at W =
                                                                                           low the 0.02 micro-jitter threshold. Five-second polling yields
  1 s with 4.45 mnat of added loss. At W = 2 s it saves
                                                                                           a 56.1% micro-jitter share. E VENT G ATE lowers the share to
  20.3% with 7.94 mnat of added loss, retaining a 12.85-mnat
                                                                                           10.4%, an 8.5× reduction from always-fresh inference, with
  advantage over 10-second polling.
                                                                                           2.48 updates per segment on average and a mean jump of
• Refractory cooldown is Pareto-dominated for all tested
                                                                                           0.148 (Fig. 6(b)). On five-second CS2RB grids, the shares
  windows W ≥ 1 s. It drops triggers during a trade and can
                                                                                           are 54.2% for always-fresh inference, 40.6% for 10-second
  leave stale odds on screen. At W = 5 s the loss rises by
                                                                                           polling, 14.4% for scoreboard gating, and 19.4% for gating
  24.84 mnat, leaving it 4.04 mnat behind 10-second polling.
                                                                                           with a 30 s timeout. Displayed 10-bin ECE stays below
• Resetting trailing debounce postpones updates as a skirmish
                                                                                           0.45% for the scoreboard, health, and timeout policies. It
  continues. At W = 5 s it trails 10-second polling by 9.23
                                                                                           reaches 1.63% for loose cascade thresholds that suppress
  mnat.
                                                                                           gradual drift with the clock (Table II, Table S8). Averaging
These rankings hold with Deep Sets, on the 58 post-validation                              probabilities across four seeds lowers log loss by about 1.51
matches, and with a 30 s timeout.                                                          mnat, consistent with Jensen’s inequality, and preserves the
EventGate Preprint                                                                                                                                                                        8




                               Stale, changed        Fresh
                               Stale, quiet                                                                                                    CS2RB             ESTA, 2 Hz
                100




                                                                                      Excess display log loss (mnat)
                                                      5.9%                                                                                ESTA, 10 s

                80                                                                                                     20
                         52.3%
                                                                                                                                                       CS2, 10 s
    Share (%)




                60                                                                                                                                             ESTA, 5 s
                                                     94.1%                                                             10                 Gate, 14.4%
                40                                                                                                              Cascade
                         35.7%
                20
                                                                                                                       0           Gate, 10.4%
                         12.0%
                 0
                       Live states                Excess loss                                                               0         20         40          60             80      100
                                                                                                                                             Micro-jitter updates (%)
                                         (a)                                                                                                            (b)

Fig. 6. Staleness mechanism and broadcast visual stability. (a) Staleness decomposition under the 10-second periodic timer on CS2RB holdout: the 12.0% of
states left stale after a scoreboard change produce 94.1% of total excess loss at 47.5× the excess loss per quiet stale state. On native 2 Hz ESTA, post-event
states account for 96.1%–97.6% of excess loss. (b) Broadcast display stability plotting micro-jitter share (% of updates with |∆p| < 0.02) against excess
display log loss on CS2RB (blue) and native 2 Hz ESTA (teal): E VENT G ATE occupies the lower-left frontier with both minimal jitter and low excess loss.


0.00893 nats scheduling advantage to four decimal places.                                                    TABLE III
     c) Causal Controls and Refresh-Tick Selection Bias:                                 U NCONTENDED I NFERENCE L ATENCY AND E STIMATED
                                                                                     C ONCURRENT-M ATCH C APACITY AT 2 H Z (F ULL B ENCHMARK IN
Swapping complete schedules among equal-length segments                                                     TABLE S10)
on the same map preserves the call count (352,897) and
every five-second bin of the forecast-age histogram, yet raises                 Model (size)                                         HW, B               ms/st      Est. Fresh    Est. Gate
displayed log loss by 47.94 mnat (Fig. 7(a), Table S9, diamond                  XGBoost (120 tr.)                                    1 CPU, 1           0.0440         11,362       242,617
in Fig. 4(a)). Circularly rotating schedules raises loss by                     ST w64 (88K)                                         1 CPU, 1           0.1121          4,461        95,264
                                                                                ST w512 (4.3M)                                       1 CPU, 256         0.7187            696        14,854
67.57 mnat. In the causal control with one call per 15 s                        ST w1024 (17M)                                       1 CPU, 256         2.7153            184         3,932
block (351,931 three-slot blocks), event-or-deadline reaches                    FFN w1024 (2.2M)                                     GPU, 2048          0.0004      1,127,033    24,065,455
                                                                                ST w1024 (17M)                                       GPU, 2048          0.0251         19,905       425,029
0.48291 nats and beats the validation-selected periodic phase
2 (0.48802 nats) by 5.11 mnat (95% CI [4.38, 5.87] mnat), age-                  ST = Set Transformer; FFN = Čech FFN; CPU = 1 thread of AMD Ryzen
                                                                                7 9800X3D; GPU = NVIDIA RTX 5070 (including CUDA transfers). The
matched placebos by 9.35 mnat, and uniform random timing                        isolated scoreboard check averaged 14.4 ns on an unchanged state. Estimated
by 10.36 mnat. The comparison replicates for k ∈ {2, 3, 4}, on                  capacity equals measured throughput divided by mean call rate (2.00 Hz fresh
the CS2RB original test split, and on hybrid CS:GO telemetry.                   vs. 0.0937 Hz unthrottled 2 Hz gate; 21.4× gain).
   Scoring those same 351,931 calls only at each policy’s
refresh times changes the event-minus-periodic difference                          On the CS2RB holdout, an event-gated team-level predictor
from −5.11 to +28.42 mnat, a swing of 33.5 mnat between                         scores 0.45691 nats with 43.4% fewer calls than a player-
scoring protocols (Fig. 7(a), bottom). The original test split                  level Set Transformer polled every 10 seconds, which scores
also reverses, from −4.90 mnat on the common clock to                           0.46519 nats. The resulting 8.29-mnat loss reduction (interval
+28.33 mnat at refresh times. Event calls concentrate on high-                  7.64–8.95 mnat) is 4.8 times the 1.73-mnat reduction from
uncertainty moments after kills and plants, while periodic calls                switching from the team-level predictor to the player-level
more often reach nearly decided states. The common LOCF                         predictor when both run at every tick (Fig. 7(b), lower panel).
clock includes the loss viewers incur between calls.                            Under equal call budgets in three-slot blocks, event gating with
                                                                                the team-level predictor still lowers loss by 3.34 mnat relative
E. Model Invariance, Serving Throughput, and Generality                         to periodic calls to the player-level predictor.
      a) Architecture, Scale, and Capacity Invariance: Hold-                         b) Hardware Serving Throughput: Across 100,000
ing the predictor fixed within each comparison, event gating                    checks of the same three scoreboard fields (5v5, bomb un-
lowers displayed log loss in all 72 architecture–map–training-                  planted), the scoreboard event check averages 14.4 ns per
scale combinations on the CS2RB holdout (by 5.61–12.47                          check on one CPU thread. This check alone is more than
mnat) and all 84 combinations on the original test (Fig. 7(b)                   1,500× faster than width-64 Čech FFN inference and about
and Table S9). On the original test, it improves on a 10-second                 7,700× faster than width-64 Set Transformer inference. To
timer whose phase was selected with hindsight by 8.31–                          estimate concurrent-match capacity, we divide measured, un-
9.19 mnat across selected player-level and publisher-tuned                      contended inference throughput by the mean calls per second
XGBoost and multilayer perceptron models. The advantage                         per match (Table III and Table S10). At fixed throughput,
of on-time gating and the reversal with a 5-second delay both                   reducing the call rate from 2.00 to 0.0937 calls/s yields an es-
persist on the full Inferno split as model size increases 49-                   timated 21.4× as many concurrent matches. For the width-512
fold to 4.29 million parameters (Set Transformer w512), with                    Set Transformer on one CPU thread, that corresponds to 696
training horizons up to 80 epochs.                                              versus 14,854 matches. For the width-1,024 Set Transformer
EventGate Preprint                                                                                                                                         9




                                                                                                                    20% train         100% train
                                                                                                                    50% train
                                         0.48291
           Event-or-deadline
                                         0.48320                                               XGBoost
        Kill-only + deadline
                                                    0.48802                                        MLP
            Periodic, phase 2
                                                          0.49110                             Deep Sets
               Fixed, phase 0
                                                              0.49226                         Set Trans.
                Age-matched
                                                               0.49327
            Uniform random
                                                                                   Fresh player vs. agg.
                            0.480               0.488            0.496
                                         Display log loss (nats)                    Event agg. vs. timer
                                                                                        Set Trans. w128
               All live states             −5.11
                                                                                        Set Trans. w512

           Refresh ticks only                                 +28.42                          FFN w512

                                 −10     0      10     20    30                                               −12          −8          −4             0
                                       Log-loss difference (mnat)                                                   Log-loss difference (mnat)
                                                   (a)                                                                          (b)

Fig. 7. Causal controls, selection bias, and model invariance on CS2RB later holdout. (a) Complete 3-slot equal-budget block comparisons (one call per 15
s block; 351,931 blocks). The paired difference changes from −5.11 mnat on the common display clock to +28.42 mnat on policy-specific refresh ticks. (b)
All 72 fixed architecture × map × training-scale cells (−12.47 to −5.61 mnat; orange diamonds: architecture means), cross-architecture event-aggregate
vs. 10 s periodic-player comparison (−8.29 mnat, 4.8× the magnitude of the −1.73 mnat architecture gap under always-fresh inference), and Inferno width
scaling up to 4.29M parameters.


with 17 million parameters, it corresponds to 184 versus 3,932                common LOCF display clock captures the stale intervals that
matches.                                                                      policy-specific refresh times can miss. On native 2 Hz CS:GO,
   In the separate GPU throughput benchmark at batch size                     scoreboard gating eliminated 95.3% of always-fresh calls at a
2,048 and width 1,024, the Čech FFN processes 2,254,067                      cost of about 0.0032 nats. As trigger delay increased, gating
states/s and the Set Transformer processes 39,810 states/s                    matched the loss of five-second polling at 2.32 s and 10-second
(Table S10).                                                                  polling at 6.36 s. For these feeds, the crossovers support a
     c) Round-Phase Slices and Generality Beyond Counter-                     practical deployment target of roughly half the polling interval.
Strike: On the CS2RB holdout, the benefits of scoreboard                      Below that range, prioritizing scoreboard changes can improve
gating extend beyond the events that trigger calls (Fig. S1(a)).              the display even when predictions are older on average.
Across seven game-state slices, the largest reductions in
displayed log loss relative to 10-second polling occur on                                        DECLARATION OF AI USE
scoreboard transitions (55.03 mnat), in the final 10 s (20.03
mnat), after the plant (12.75 mnat), and in non-terminal mid-                   GPT 6.2 Astra was used to assist with language editing and
round states (6.62 mnat). During intact 5v5 openings and                      proofreading of figures and tables.
other quiet spells of at least 15 s, pure gating incurs a small
loss penalty while making no additional calls. A uniform 30                                                 R EFERENCES
s timeout halves that penalty while preserving the gain at
transitions.                                                                   [1] W. Bishop, “CS2RB: Aggregate and individual-player models for round-
                                                                                   win prediction in Counter-Strike 2,” v1.0, Sep. 2026. [Online]. Available:
   Games such as Dota 2 and League of Legends also combine                         GitHub Paper; Data Archive: doi:10.5281/zenodo.22970589
discrete events with gradual changes. Kills, towers, and neutral               [2] O. Čech, “Predicting round outcomes in Counter-Strike 2 using machine
bosses could serve as event triggers, while changes in gold or                     learning,” Bachelor’s thesis, Prague Univ. of Economics and Business
                                                                                   (VŠE), 2026. [Online]. Available: Thesis Record; Code Supplement:
experience could serve as cumulative triggers analogous to the                     InSIS Attachment 34593
team-health rule. A uniform timeout H could bound forecast                     [3] P. Xenopoulos, J. Rulff, and C. T. Silva, “ggViz: Accelerating large-
age during quiet periods. Whether these signals offer a similar                    scale esports game analysis,” Proc. ACM Hum.-Comput. Interact., vol.
                                                                                   6, no. CHI PLAY, Oct. 2022. [Online]. Available: https://arxiv.org/abs/
cost–accuracy trade-off requires evaluation in those games.                        2107.06495
                                                                               [4] V. J. Hodge, S. Devlin, N. Sephton, F. Block, P. I. Cowling, and A.
                                                                                   Drachen, “Win prediction in multi-player esports: Live professional
                            V. C ONCLUSION                                         match prediction,” IEEE Trans. Games, vol. 13, no. 4, pp. 368–379,
   On the CS2 holdout, the 12.0% of states left stale across a                     Dec. 2021. [Online]. Available: doi:10.1109/TG.2019.2948469
                                                                               [5] P. Xenopoulos and C. T. Silva, “ESTA: An esports trajectory and action
scoreboard change accounted for 94.1% of 10-second polling’s                       dataset,” arXiv preprint arXiv:2209.09861, 2022. [Online]. Available:
excess log loss over always-fresh inference. By refreshing                         https://arxiv.org/abs/2209.09861; Code: GitHub
at those changes, E VENT G ATE made 43.4% fewer calls and                      [6] P. Xenopoulos, H. Doraiswamy, and C. T. Silva, “Valuing player actions
                                                                                   in Counter-Strike: Global Offensive,” in Proc. IEEE Int. Conf. Big Data
lowered displayed log loss by 0.00893 nats despite having                          (Big Data), 2020, pp. 1283–1292. [Online]. Available: https://arxiv.org/
older forecasts on average. Scoring both policies on the                           abs/2011.01324
EventGate Preprint                                                                                                                                             10



 [7] P. Xenopoulos and C. T. Silva, “Graph neural networks to predict sports       [15] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On calibration of
     outcomes,” in Proc. IEEE Int. Conf. Big Data (Big Data), 2021, pp.                 modern neural networks,” in Proc. 34th Int. Conf. Mach. Learn. (ICML),
     1757–1763. [Online]. Available: https://arxiv.org/abs/2207.14124                   PMLR 70, 2017, pp. 1321–1330. [Online]. Available: PMLR v70
 [8] P. P. Szmida and L. Toka, “Evaluating player actions in professional          [16] C.-K. Yeh, G. Rice, and J. A. Dubin, “Evaluating real-time probabilistic
     Counter Strike using temporal heterogeneous graph neural networks,”                forecasts with application to National Basketball Association outcome
     in MIT Sloan Sports Analytics Conf., 2025. [Online]. Available: MIT                prediction,” The American Statistician, vol. 76, no. 3, pp. 214–223, 2022.
     Sloan Paper                                                                        [Online]. Available: doi:10.1080/00031305.2021.1967781
 [9] H. Huang, H. Lu, J. D. Pipping, and A. J. Wyner, “Where win probability       [17] R. S. Brill, R. Yurko, and A. J. Wyner, “Exploring the difficulty of
     comes from, and where it breaks,” Working Paper, 2026. [Online].                   estimating win probability: A simulation study,” J. Quant. Anal. Sports,
     Available: GitHub Preprint                                                         2026 (online 2025). [Online]. Available: doi:10.1515/jqas-2024-0130
[10] J. Pipping-Gamón and A. J. Wyner, “The blown lead paradox: A                  [18] Y. Sun, Y. Polyanskiy, and E. Uysal, “Sampling of the Wiener process for
     pathwise calibration benchmark for win probability forecasts,” arXiv               remote estimation over a channel with random delay,” IEEE Trans. Inf.
     preprint arXiv:2601.18774, 2026. [Online]. Available: https://arxiv.org/           Theory, vol. 66, no. 2, pp. 1118–1135, Feb. 2020. [Online]. Available:
     abs/2601.18774                                                                     doi:10.1109/TIT.2019.2937336
[11] P. Xenopoulos, W. R. Freeman, and C. T. Silva, “Analyzing the dif-            [19] E. Delfani and N. Pappas, “Adaptive predictive sampling and communi-
     ferences between professional and amateur esports through win prob-                cation for real-time monitoring,” arXiv preprint arXiv:2609.26493, 2026.
     ability,” in Proc. ACM Web Conf. (WWW ’22), 2022, pp. 3418–3427.                   [Online]. Available: https://arxiv.org/abs/2609.26493
     [Online]. Available: doi:10.1145/3485447.3512277                              [20] T. Chen and C. Guestrin, “XGBoost: A scalable tree boosting system,”
[12] G. W. Brier, “Verification of forecasts expressed in terms of probability,”        in Proc. 22nd ACM SIGKDD Int. Conf. Knowl. Discovery Data Mining
     Monthly Weather Review, vol. 78, no. 1, pp. 1–3, Jan. 1950. [Online].              (KDD), 2016, pp. 785–794. [Online]. Available: doi:10.1145/2939672.
     Available: doi:10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2                     2939785
[13] T. Gneiting and A. E. Raftery, “Strictly proper scoring rules, prediction,    [21] M. Zaheer, S. Kottur, S. Ravanbakhsh, B. Póczos, R. Salakhutdinov, and
     and estimation,” J. Amer. Statist. Assoc., vol. 102, no. 477, pp. 359–378,         A. J. Smola, “Deep Sets,” in Adv. Neural Inf. Process. Syst. (NeurIPS),
     Mar. 2007. [Online]. Available: doi:10.1198/016214506000001437                     vol. 30, 2017. [Online]. Available: https://arxiv.org/abs/1703.06114
[14] E. Choi, J. Kim, and W. Lee, “Rethinking evaluation metric for                [22] J. Lee, Y. Lee, J. Kim, A. R. Kosiorek, S. Choi, and Y. W. Teh, “Set
     probability estimation models using esports data,” arXiv preprint                  Transformer: A framework for attention-based permutation-invariant
     arXiv:2309.06248, 2023. [Online]. Available: https://arxiv.org/abs/2309.           neural networks,” in Proc. 36th Int. Conf. Mach. Learn. (ICML), PMLR
     06248                                                                              97, 2019, pp. 3744–3753. [Online]. Available: PMLR v97
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                 1




            Supplementary Appendix for
 EventGate: Event-Triggered Refresh Scheduling for
    Live Counter-Strike Round-Win Probability
                     Displays
                                       Zhilei Qu, Yunchang Jiang, Beichen Ming, and Enyi Yao



                                  Reference numbers, Figs. 1–7, and Algorithms 1–2 follow the main manuscript.


                                                               TABLE S1
                  S UMMARY OF E VALUATION C OHORTS ACROSS CS2 (5 S G RID ) AND CS:GO (5 S G RID AND NATIVE 2 H Z T IMELINE )

Cohort                     Game / Maps     Evaluation Window            Matches      Rounds     Scored States Clock & Evaluation Role
                                           (UTC)
CS2RB Later Holdout CS2 (6 maps)           2026-08-19 – 2026-09-25         1,536      68,348         1,192,077 All live 5 s states · Primary holdout
CS2RB Original Test CS2 (7 maps)           Chronological late 15%          1,048      40,679           711,651 All live 5 s states · Original test split
                                           (to 2026-08-18)
Local CS2 Inferno          CS2 (Inferno)   2026-07-19 – 2026-08-18             80       1,710           32,415 All live 5 s states · Local verification
Refit
CS:GO ESTA                 CS:GO (7        2022-03-11 – 2022-05-21              27       751       751 / 9,829 1-frame & hybrid clocks (13,941 grid
Temporal (5 s grid)        maps)                                                                               states)
CS:GO ESTA                 CS:GO (7        2021-01-20 – 2022-05-22             184      5,607   5,607 / 73,173 1-frame & hybrid clocks (109,599 grid
Additional (5 s grid)      maps)           (31 post-val)                                                       states)
CS:GO ESTA Native          CS:GO (7        2022-03-11 – 2022-05-22             58       1,815          325,032 All native 0.5 s frames · Latency &
2 Hz (Post-Val)            maps)           (post-val)                                                          debounce
CS:GO ESTA Native          CS:GO (7        2021-01-20 – 2022-05-22             211      6,358        1,133,411 All native 0.5 s frames · Primary 2 Hz
2 Hz (All Disjoint)        maps)           (27 test + 184 add.)                                                study
Notes: CS2RB matches count unique global HLTV match IDs across maps. ESTA models are trained on 124 matches and validated on 26 chronological
matches (cutoff 2022-03-10 15:00 UTC); the 211 match-disjoint native 2 Hz matches combine the 27 temporal test matches and 184 additional unused matches
(58 strictly post-validation).



                                                                 TABLE S2
         L OCAL BASELINE M ODEL V ERIFICATION ACROSS F IVE A RCHITECTURES AND T HREE NATIVE TASKS (R EFERENCE S IZE , 2-S EED M EAN )

Task & Test Split             Architecture (Input Family)        Log Loss      Temp-Cal. LL          Brier          AUC         Accuracy              ECE
                              XGBoost (Aggregate)                    0.46130         0.46137      0.15650          0.8483           0.7477           0.0228
CS2 Inferno 5 s Grid
(80 test matches · 32,415     Čech FFN (Aggregate)                  0.45233         0.45250      0.15339          0.8539           0.7484           0.0085
states)                       Deep Sets (Player + Agg.)              0.45210         0.45224      0.15354          0.8542           0.7483           0.0189
Prior: 0.6899                 Set Transformer (Player + Agg.)        0.45180         0.45208      0.15366          0.8553           0.7483           0.0207
                              ESTA DeepSet (Token-Only)              0.49789         0.49820      0.17077          0.8166           0.7141           0.0122
CS:GO ESTA                    XGBoost (Aggregate)                    0.45870         0.45916      0.15229          0.8588           0.7670           0.0271
1-Frame/Round                 Čech FFN (Aggregate)                  0.44743         0.44807      0.14901          0.8654           0.7730           0.0465
(27 test matches · 751        Deep Sets (Player + Agg.)              0.45498         0.45489      0.15154          0.8622           0.7823           0.0524
states)                       Set Transformer (Player + Agg.)        0.44963         0.44928      0.14914          0.8644           0.7743           0.0237
Prior: 0.6894                 ESTA DeepSet (Token-Only)              0.48685         0.48696      0.16276          0.8367           0.7423           0.0362
CS:GO ESTA                    XGBoost (Aggregate)                    0.48542         0.48421      0.16263          0.8417           0.7530           0.0241
Event/Interval                Čech FFN (Aggregate)                  0.47733         0.47662      0.15976          0.8469           0.7577           0.0204
(27 test matches · 9,829      Deep Sets (Player + Agg.)              0.48121         0.48034      0.16132          0.8435           0.7513           0.0209
states)                       Set Transformer (Player + Agg.)        0.48287         0.48200      0.16210          0.8422           0.7464           0.0197
Prior: 0.6929                 ESTA DeepSet (Token-Only)              0.48629         0.48581      0.16266          0.8399           0.7520           0.0162
Notes: Bold marks the lowest raw test log loss within each task. Temp-Cal. LL applies validation-fitted temperature scaling [15]. Token-only ESTA
DeepSet omits global clock and economy summaries on CS2 Inferno. Verification on CS2RB’s frozen 7-map original test archive reproduces Bishop’s pooled
player-minus-aggregate gap of −0.00174 nats (95% CI [−0.00241, −0.00109]).



  Enyi Yao is the corresponding author.
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                  2



                                                                      TABLE S3
            M AIN C ROSS -C OHORT C OMPARISON : E VENT G ATE (πevt ) VS . VALIDATION -S ELECTED 10-S ECOND P ERIODIC T IMER (πper (10 S ))

Evaluation Cohort         Matches         Queries Calls (Gate /       Call Ratio   Log Loss         Paired ∆ Log Loss      Brier ∆    Eq.-Rd ∆    Age s (G /
                                                          10 s)         (Saved) (Gate / 10 s)                (95% CI)                                     T)
CS2RB Later                     1,536   1,192,077        352,897 /       0.5660     0.45627 /           −0.00893           −0.00341    −0.01079     14.1 / 2.4
Holdout (6 maps, 5                                        623,453      (−43.4%)       0.46519      [−0.00940, −0.00846]
s)*
CS2RB Original Test             1,048     711,651         209,933 /      0.5641     0.45434 /           −0.00869           −0.00337    −0.01039     14.1 / 2.4
(7 maps, 5 s)                                              372,148     (−43.6%)       0.46303      [−0.00927, −0.00810]
Local CS2 Inferno                 80       32,415           8,782 /      0.5267     0.45823 /           −0.00674           −0.00257    −0.00891     15.7 / 2.4
Refit (1 map, 5 s)                                          16,675     (−47.3%)       0.46497      [−0.01001, −0.00354]
CS:GO ESTA                        27          751     4,186 / 7,696      0.5439     0.47777 /           −0.00215           −0.00015    −0.00215     15.7 / 4.3
Temporal, 1-Frame (5                                                   (−45.6%)       0.47993      [−0.01393, +0.01153]
s grid)
CS:GO ESTA                        27        9,829     4,186 / 7,309      0.5727     0.51958 /           −0.00370           −0.00165    −0.00573     17.4 / 3.8
Temporal, Hybrid (5 s                                                  (−42.7%)       0.52328      [−0.00863, +0.00082]
grid)
CS:GO ESTA                       184        5,607         36,768 /       0.5803     0.45347 /           −0.00928           −0.00367    −0.00928     16.0 / 4.4
Additional, 1-Frame (5                                     63,363      (−42.0%)       0.46274      [−0.01381, −0.00476]
s grid)†
CS:GO ESTA                       184       73,173         36,768 /       0.6084     0.49140 /           −0.00842           −0.00331    −0.00989     16.8 / 3.7
Additional, Hybrid (5                                      60,438      (−39.2%)       0.49982      [−0.01042, −0.00628]
s grid)†
CS:GO ESTA Native                 58      325,032         13,509 /       0.7467     0.46507 /           −0.02110                 —           —      17.1 / 4.5
2 Hz (post-val, 0.5 s)                                     18,092      (−25.3%)       0.48617      [−0.02399, −0.01811]
CS:GO ESTA Native                211    1,133,411         53,080 /       0.7657     0.46857 /           −0.02079                 —           —      16.8 / 4.5
2 Hz (all disjoint, 0.5                                    69,325      (−23.4%)       0.48937      [−0.02242, −0.01915]
s)†
Notes: * Holdout designated for the confirmatory comparisons. Validation-selected player model shown for every cohort; negative ∆ favors πevt ; 95% CIs
are 10,000-draw paired global-match bootstraps. † Match-disjoint out-of-sample CS:GO matches; the strictly chronological 58-match post-validation native 2
Hz row (−0.02110 nats) and 31-match 5 s post-validation subsets (−0.02073 1-frame; −0.00849 hybrid) also favor event gating and contain only matches
played after the validation cutoff. Brier and equal-round deltas are omitted (—) for the two native 2 Hz ESTA rows, whose continuous 0.5 s latency-sweep
pipeline tracks state-weighted natural-log loss.



                                                                TABLE S4
P ER -M AP CS2RB L ATER H OLDOUT B REAKDOWN : O N -T IME E VENT G ATE (πevt ) VS . 5-S ECOND D ELAYED S IGNAL (πdel (5 S )) AGAINST 10-S ECOND
                                                            P ERIODIC P OLLING

Map                Matches              Live States       Gate Call    Log Loss (Gate /   On-Time Gate ∆ (95% 5 s Delayed ∆ (95% CI) Age s (G / T)
                                                              Ratio               10 s)                    CI)
Ancient                   577              201,981           0.5829 0.44707 / 0.45733              −0.01026                  +0.00519               12.3 / 2.3
                                                                                                [−0.01123, −0.00926]      [+0.00411, +0.00625]
Anubis                    342              133,957           0.5391 0.46293 / 0.47324              −0.01031                  +0.00448               14.1 / 2.3
                                                                                                [−0.01179, −0.00883]      [+0.00294, +0.00600]
Dust2                     690              261,314           0.5542 0.45813 / 0.46659              −0.00846                  +0.00647               15.4 / 2.4
                                                                                                [−0.00948, −0.00747]      [+0.00541, +0.00751]
Inferno                   458              182,519           0.5280 0.46375 / 0.46984              −0.00609                  +0.00795               15.8 / 2.4
                                                                                                [−0.00741, −0.00475]      [+0.00651, +0.00937]
Mirage                    616              224,726           0.5991 0.45208 / 0.46210              −0.01001                  +0.00497               13.5 / 2.4
                                                                                                [−0.01100, −0.00903]      [+0.00388, +0.00606]
Nuke                      499              187,580           0.5807 0.45654 / 0.46515              −0.00861                  +0.00664               13.3 / 2.4
                                                                                                [−0.00972, −0.00753]      [+0.00539, +0.00785]
Pooled (6             1,536              1,192,077           0.5660 0.45627 / 0.46519              −0.00893                  +0.00600               14.1 / 2.4
maps)                                                                                           [−0.00940, −0.00846]      [+0.00551, +0.00651]
Notes: All maps use validation-selected player models and validation-selected 10-second timer phases (Table A-I). Negative ∆ favors the event policy; positive
∆ favors the 10-second periodic timer.
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                 3



                                                               TABLE S5
         F IVE P RESPECIFIED C OMPARISONS ON THE CS2RB L ATER H OLDOUT (B ONFERRONI 99% M ATCH -B OOTSTRAP CI S , FWER ≤ 0.05)

Comparison Specified Before Holdout Evaluation             Point Estimate                99% Match CI         Predeclared Margin Outcome
Event gate minus 10 s periodic timer (display log loss)            −0.00893         [−0.00953, −0.00831]           < −0.00100 nats Pass
Event gate to 10 s periodic timer call ratio                         0.5660              [0.5625, 0.5695]                < 0.6500 Pass
5 s delayed trigger minus 10 s periodic timer (reversal)           +0.00600         [+0.00535, +0.00666]            > 0.00000 nats Pass
Equal-budget 3-slot block: event minus periodic                    −0.00511         [−0.00610, −0.00412]           < −0.00100 nats Pass
Matched quiet-minus-changed player representation gap              −0.00163         [−0.00269, −0.00054]           < −0.00100 nats Below margin
We specified the five comparisons and their margins before evaluating the holdout and tested each at α = 0.01. The adjusted intervals for all four primary
refresh-scheduling contrasts clear their predeclared margins. The fifth prespecified contrast (testing an additional player-model margin during matched quiet
intervals) is wholly negative under 99% bounds ([−0.00269, −0.00054]) while overlapping the −0.00100 nats practical threshold.



                                                              TABLE S6
 E XACT B OOTSTRAPPED E VENT-T RIGGER L ATENCY C ROSSOVER T HRESHOLDS ∆∗ ON NATIVE 2 H Z ESTA T ELEMETRY (10,000 M ATCH -C LUSTERED
                                                               D RAWS )

Model & Task           Cohort & Query            Event Policy                 ∆=0 vs. 5 s    Crossover ∆∗5s (95%      ∆=0 vs. 10 s Crossover ∆∗10s (95%
                       Clock                                                      (mnat)                      CI)          (mnat)                    CI)
Set Transformer        All 211 matches (2 Hz     Pure event gate                    −8.43           2.32 s                  −20.79            6.36 s
(1-frame)              clock)                                                                        [1.82, 2.75] s                            [5.79, 6.92] s
Set Transformer        All 211 matches (2 Hz     Event + 30 s timeout               −9.65           2.72 s                  −22.02            7.25 s
(1-frame)              clock)                                                                        [2.45, 2.97] s                            [6.78, 7.74] s
Set Transformer        Post-val 58 matches       Pure event gate                    −8.92           2.26 s                  −21.10            6.35 s
(1-frame)              (strict)                                                                      [1.47, 3.09] s                            [5.25, 7.53] s
Set Transformer        Post-val 58 matches       Event + 30 s timeout              −10.50           2.83 s                  −22.68            7.35 s
(1-frame)              (strict)                                                                      [2.29, 3.42] s                            [6.39, 8.39] s
Set Transformer        Temporal test 27          Pure event gate                    −5.62           1.10 s                  −18.08            4.91 s
(1-frame)              matches                                                                       [0.32, 2.15] s                            [3.63, 6.94] s
Set Transformer        All 211m (native          Pure event gate                   −11.15           3.03 s                  −21.38            6.38 s
(1-frame)              1-frame clock)                                                                [1.57, 4.35] s                            [4.89, 7.79] s
Deep Sets (hybrid)     All 211 matches (2 Hz     Pure event gate                    −7.96           2.41 s                  −20.12            6.47 s
                       clock)                                                                        [1.96, 2.79] s                            [5.90, 7.00] s
Deep Sets (hybrid)     All 211 matches (2 Hz     Event + 30 s timeout               −8.64           2.65 s                  −20.80            7.21 s
                       clock)                                                                        [2.41, 2.89] s                            [6.74, 7.70] s
Deep Sets (hybrid)     Post-val 58 matches       Pure event gate                    −8.09           2.29 s                  −20.07            6.43 s
                       (strict)                                                                      [1.58, 2.81] s                            [5.37, 7.39] s
Deep Sets (hybrid)     All 211m (native          Pure event gate                   −34.39           2.06 s                  −46.23            6.29 s
                       hybrid clock)                                                                 [1.37, 2.51] s                            [5.22, 7.29] s
Čech FFN (1-frame,    All 211 matches (2 Hz Pure event gate                        −9.09           2.58 s                  −21.03            6.59 s
agg.)                  clock)                                                                        [2.08, 2.99] s                            [6.00, 7.16] s
Čech FFN (hybrid,     All 211 matches (2 Hz Pure event gate                        −8.61           2.37 s                  −21.22            6.56 s
agg.)                  clock)                                                                        [1.91, 2.76] s                            [5.99, 7.11] s
Notes: Crossover ∆∗T is the end-to-end event trigger latency (seconds) at which displayed log loss equals the validation-selected period-T periodic timer on
the identical scoring clock; all 10,000 bootstrap replicates produced finite roots (valid fraction = 1.000 across all rows).
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                 4



                                                              TABLE S7
     E MPIRICAL C OMPARISON OF F OUR C AUSAL D EBOUNCE A RCHITECTURES ON NATIVE 2 H Z ESTA (211 M ATCHES , 1,133,411 F RAMES , S ET
                                                     T RANSFORMER , T IMEOUT = 0)

Debounce Policy & Window W                    Total Calls     Rate (Hz) Calls vs. Gate        Display LL        ∆ vs. Unthrottled         ∆ vs. 10 s Timer
                                                                                                                          (mnat)                    (mnat)
Unthrottled 2 Hz gate (ref.)                       53,080        0.0937        0.0% (ref)         0.46857                0.00 (ref)          −20.79
                                                                                                                                            [−22.42, −19.15]
Coalesce (lead + trail), W = 1.0 s                 52,706        0.0930            −0.7%          0.46879           +0.22                    −20.58
                                                                                                                    [+0.12, +0.32]          [−22.20, −18.95]
Coalesce (lead + trail), W = 2.0 s                 51,064        0.0901            −3.8%          0.46958           +1.01                    −19.78
                                                                                                                    [+0.79, +1.24]          [−21.40, −18.14]
Coalesce (lead + trail), W = 5.0 s                 45,970        0.0811          −13.4%           0.47490           +6.32                    −14.47
                                                                                                                    [+5.79, +6.86]          [−16.10, −12.78]
Fixed-window trailing defer, W = 1.0 s             46,800        0.0826          −11.8%           0.47302           +4.45                    −16.35
                                                                                                                    [+4.02, +4.88]          [−17.96, −14.70]
Fixed-window trailing defer, W = 2.0 s             42,313        0.0747          −20.3%           0.47651           +7.94                    −12.85
                                                                                                                    [+7.37, +8.51]          [−14.43, −11.25]
Fixed-window trailing defer, W = 5.0 s             35,518        0.0627          −33.1%           0.48707           +18.49                    −2.30
                                                                                                                  [+17.65, +19.35]            [−3.90, −0.64]
Refractory cooldown (drop), W = 1.0 s              47,627        0.0840          −10.3%           0.47478           +6.21                    −14.59
                                                                                                                    [+4.99, +7.43]          [−16.67, −12.55]
Refractory cooldown (drop), W = 2.0 s              43,771        0.0772          −17.5%           0.48146           +12.89                    −7.91
                                                                                                                  [+11.18, +14.60]           [−10.35, −5.44]
Refractory cooldown (drop), W = 5.0 s              37,940        0.0669          −28.5%           0.49341           +24.84                    +4.04
                                                                                                                  [+22.78, +26.88]            [+1.48, +6.64]
Resetting trailing debounce, W = 2.0 s             40,355        0.0712          −24.0%           0.47972           +11.15                    −9.65
                                                                                                                  [+10.49, +11.82]           [−11.23, −8.03]
Resetting trailing debounce, W = 5.0 s             32,217        0.0568          −39.3%           0.49860           +30.03                    +9.23
                                                                                                                  [+28.78, +31.28]           [+7.41, +11.11]
Notes: Unthrottled 2 Hz fresh loss is 0.46536 nats (2.00 Hz); 5 s periodic is 0.47700 nats (0.2242 Hz); 10 s periodic is 0.48937 nats (0.1223 Hz). Refractory
cooldown (πcool ) is strictly dominated by fixed-window trailing deferral (πtrail ) at every window W ≥ 1.0 s and trails 10 s periodic polling at W = 5.0 s.
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                           5



                                                            TABLE S8
  E XTENDED C AUSAL BASELINES ON CS2RB L ATER H OLDOUT (1,192,077 S TATES ): H EALTH AND C LOCK T RIGGERS , P HASE -AWARE T IMERS , AND
                                                        C ASCADE G ATING

Refresh Policy                Family                 Heavy Agg. Calls Display LL         Excess vs. ∆ vs. Gate (mnat, 95% ∆ vs. 10 s Disp. ECE
                                                      Calls                                  Fresh                     CI)
Always-fresh player (5 s)     Upper bound          100.00%         0.0%      0.45124          +0.00           −5.03                −13.96      0.00270
                                                                                                               [−5.42, −4.64]
10 s periodic timer (val.     Periodic              52.30%         0.0%      0.46519        +13.96            +8.93              0.00 (ref)    0.00287
phase)                                                                                                         [+8.46, +9.40]
20 s periodic timer (val.     Periodic              28.35%         0.0%      0.48956        +38.33            +33.30               +24.37      0.00427
phase)                                                                                                       [+32.61, +33.97]
Scoreboard event gate         Core event            29.60%         0.0%      0.45627          +5.03                 0.00 (ref)      −8.93      0.00433
Event + 30 s uniform          Uniform timeout       34.84%         0.0%      0.45470          +3.47           −1.56                −10.49      0.00346
timeout                                                                                                        [−1.79, −1.33]
Event + 20 s uniform          Uniform timeout       40.11%         0.0%      0.45366          +2.43           −2.60                −11.53      0.00327
timeout                                                                                                        [−2.89, −2.31]
Event + 15 s uniform          Uniform timeout       46.51%         0.0%      0.45307          +1.83           −3.20                −12.13      0.00316
timeout                                                                                                        [−3.52, −2.88]
Event + 10 s uniform          Uniform timeout       59.45%         0.0%      0.45229          +1.05           −3.98                −12.90      0.00296
timeout                                                                                                        [−4.32, −3.62]
Event + cum. team HP drop     Health and clock      32.79%         0.0%      0.45545          +4.21           −0.82                  −9.74     0.00441
≥ 50                                                                                                           [−1.01, −0.63]
Event + low-clock endgame     Health and clock      31.74%         0.0%      0.45557          +4.33           −0.70                  −9.62     0.00421
entry                                                                                                          [−0.76, −0.64]
Event + HP ≥ 50 +             Health and clock      34.85%         0.0%      0.45483          +3.59           −1.44                −10.37      0.00431
endgame entry                                                                                                  [−1.63, −1.24]
Event + HP ≥ 50 + 30 s        Health and clock      37.25%         0.0%      0.45419          +2.96           −2.07                −11.00      0.00370
timeout                                                                                                        [−2.34, −1.81]
Event + HP ≥ 50 + 10 s        Health and clock      39.74%         0.0%      0.45396          +2.73           −2.30                −11.23      0.00358
end. + 30 s to.                                                                                                [−2.57, −2.04]
Phase: 5v5 15 s poll + event Phase-aware            38.80%         0.0%      0.45499          +3.76           −1.27                −10.20      0.00346
                                                                                                               [−1.52, −1.03]
Phase: 5v5 15 s + combat      Phase-aware           40.91%         0.0%      0.45417          +2.94           −2.09                −11.02      0.00320
30 s                                                                                                           [−2.38, −1.81]
Phase: 5v5 15 s + c. 30 s +   Phase-aware           44.94%         0.0%      0.45354          +2.30           −2.73                −11.66      0.00325
end. 10 s + HP ≥ 50                                                                                            [−3.03, −2.42]
Always-fresh aggregate (0%    100% agg. ref.          0.0%      100.0%       0.45296          +1.73           −3.30                −12.23      0.00571
heavy)                                                                                                         [−3.89, −2.71]
Cascade (val.-matched to      100% agg. +           29.69%      100.0%       0.45574          +4.51           −0.52                  −9.45     0.00587
gate rate)                    player                                                                           [−0.86, −0.19]
Cascade (val.-matched to      100% agg. +           34.54%      100.0%       0.45430          +3.07           −1.96                −10.89      0.00472
+30 s rate)                   player                                                                           [−2.30, −1.62]
Cascade (|∆pagg | > 0.02)     100% agg. +           44.31%      100.0%       0.45283          +1.59           −3.44                −12.37      0.00373
                              player                                                                           [−3.78, −3.09]
Hybrid: cascade (δ = 0.05)    100% agg. +           36.22%      100.0%       0.45317          +1.93           −3.10                −12.02      0.00388
∨ event                       player                                                                           [−3.38, −2.82]
Hybrid: cascade (δ = 0.03)    100% agg. +           41.87%      100.0%       0.45254          +1.31           −3.72                −12.65      0.00317
∨ event                       player                                                                           [−4.04, −3.41]
Notes: Heavy Calls and Agg. Calls report percentages of the 1,192,077 five-second snapshots on which the validation-selected player model and aggregate
model are invoked, respectively. Displayed ECE is 10-bin expected calibration error computed directly on LOCF displayed probabilities. Per-map cascade
thresholds selected on validation data δ ∗ appear in Table A-I.
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                            6



                                                                  TABLE S9
        R ESULTS FOR E XACT-AGE C ONTROLS , D EPLOYABLE E QUAL -B UDGET B LOCKS , S ELECTION B IAS , C ROSS -A RCHITECTURE C ONTRASTS ,
                                                 O RACLE -P HASE T ESTS , AND W IDTH S CALING

Analysis             Comparison (Left vs. Right)       Split              Queries       Calls (L / R)    Log Loss (L / R)          Paired ∆ (95% CI)
Exact-age control    Event gate vs. exact-age yoked    CS2RB             1,192,077    352,897 (equal)    0.45627 / 0.50420            −0.04794
                     swap                              Holdout                                                                     [−0.04906, −0.04683]
Exact-count          Event gate vs. circular segment   CS2RB             1,192,077    352,897 (equal)    0.45627 / 0.52383            −0.06757
control              rotation                          Holdout                                                                     [−0.06880, −0.06637]
Equal-budget         3-slot complete (15 s): event vs. CS2RB             1,055,793    351,931 (equal)    0.48291 / 0.48802            −0.00511
blocks               val. periodic                     Holdout                                                                     [−0.00587, −0.00438]
Equal-budget         3-slot complete (15 s): event vs. CS2RB             1,055,793    351,931 (equal)    0.48291 / 0.49226            −0.00935
blocks               age-matched placebo               Holdout                                                                     [−0.01010, −0.00863]
Equal-budget         2-slot complete (10 s): event vs. CS2RB             1,091,072    545,536 (equal)    0.46219 / 0.46545                     −0.00326
blocks               val. periodic                     Holdout
Equal-budget         4-slot complete (20 s): event vs. CS2RB             1,020,516    255,129 (equal)    0.50180 / 0.50683                     −0.00503
blocks               val. periodic                     Holdout
Equal-budget         3-slot complete (15 s): event vs. CS2RB Orig.        627,303     209,101 (equal)    0.48065 / 0.48555            −0.00490
blocks               val. periodic                                                                                                 [−0.00592, −0.00391]
Equal-budget         3-slot complete (15 s): event vs. CS:GO               62,754      29,838 (equal)    0.51323 / 0.51776            −0.00453
blocks               val. periodic                     Hybrid                                                                      [−0.00778, −0.00113]
                                                       (184m)
Selection bias       Scoring ONLY at 3-slot refresh    CS2RB              351,931     351,931 (equal)    0.45972 / 0.43131                     +0.02842
                     ticks (sign flip)                 Holdout
Selection bias       Scoring ONLY at 3-slot refresh    CS2RB Orig.        209,101     209,101 (equal)    0.45781 / 0.42948                     +0.02833
                     ticks (sign flip)
Cross-architecture   Event-gated aggregate vs. 10 s    CS2RB             1,192,077 352,897 / 623,453     0.45691 / 0.46519            −0.00829
                     periodic player                   Holdout                                                                     [−0.00895, −0.00764]
Cross-architecture   3-slot complete: event agg. vs.   CS2RB             1,055,793    351,931 (equal)    0.48468 / 0.48802            −0.00334
                     periodic player                   Holdout                                                                     [−0.00426, −0.00243]
Oracle-phase /       Selected player: gate vs.         CS2RB Orig.        711,651 209,933 / 381,066      0.45434 / 0.46266            −0.00832
tuned                test-oracle 10 s                                                                                              [−0.00891, −0.00771]
Oracle-phase /       Publisher-tuned XGBoost: gate     CS2RB Orig.        711,651 209,933 / 381,066      0.45493 / 0.46412            −0.00919
tuned                vs. oracle 10 s                                                                                               [−0.00969, −0.00868]
Oracle-phase /       Publisher-tuned MLP: gate vs.     CS2RB Orig.        711,651 209,933 / 383,535      0.45630 / 0.46462            −0.00831
tuned                oracle 10 s                                                                                                   [−0.00891, −0.00771]
Width scaling        Inferno Set Transformer w128      Inferno            182,519     49,526 / 93,802    0.46317 / 0.46932            −0.00615
                     (295K params)                     Holdout                                                                     [−0.00740, −0.00488]
Width scaling        Inferno Set Transformer w512      Inferno            182,519     49,526 / 98,388    0.46259 / 0.46944            −0.00685
                     (4.29M params)                    Holdout                                                                     [−0.00818, −0.00554]
Width scaling        Inferno Čech FFN w512 (558K      Inferno            182,519     49,526 / 93,802    0.46186 / 0.46885            −0.00699
                     params)                           Holdout                                                                     [−0.00829, −0.00569]
Notes: Negative ∆ favors the left-hand event schedule. Equal-budget rows spend one discretionary call per complete k-slot block; bootstrap CIs were pre-
specified for k = 3 complete blocks. Scaling runs evaluate seeds {7, 123} on full CS2RB Inferno (1,093 train / 458 holdout matches).
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                        7



                                                            TABLE S10
                 M EASURED CPU AND GPU I NFERENCE L ATENCY AND E STIMATED C ONCURRENT-M ATCH C APACITY ON 2 H Z F EEDS

Model Configuration (Size)      Hardware & Batch             Batch Med.       Per-State (ms)      Throughput         Est. Matches (2 Hz      Est. Matches (2 Hz
                                                                   (ms)                                 (st/s)                   Fresh)                   Gate)
XGBoost (ref., 120 trees)       1 CPU thread, B = 1                   0.044          0.0440                22,724                   11,362               242,617
Čech FFN (w64, 12.4K)          1 CPU thread, B = 1                   0.023          0.0228                43,861                   21,930               468,276
Deep Sets (w64, 33.3K)          1 CPU thread, B = 1                   0.030          0.0304                32,928                   16,464               351,558
Set Transformer (w64, 87.9K)    1 CPU thread, B = 1                   0.112          0.1121                 8,923                    4,461                95,264
Set Transformer (w512,          1 CPU thread, B = 256            183.998             0.7187                 1,391                      696                14,854
4.29M)
Set Transformer (w1024,         1 CPU thread, B = 256            695.111             2.7153                  368                       184                    3,932
17.0M)
Čech FFN (w1024, 2.16M)        RTX 5070 GPU, B =                     0.909          0.0004          2,254,067                   1,127,033             24,065,455
                                2,048
Set Transformer (w512,          RTX 5070 GPU, B =                 15.394             0.0075            133,038                      66,519              1,420,372
4.29M)                          2,048
Set Transformer (w1024,         RTX 5070 GPU, B =                 51.444             0.0251                39,810                   19,905               425,029
17.0M)                          2,048
Notes: Measured on idle AMD Ryzen 7 9800X3D CPU and NVIDIA RTX 5070 GPU (including H2D/D2H transfers on CUDA). In a loop of 100,000
comparisons on an unchanged 5v5 scoreboard with the bomb unplanted, the event check averaged 14.4 ns per iteration. We estimate concurrent-match
capacity by dividing steady-state throughput by the mean per-match call rate (2.00 Hz fresh vs. 0.0937 Hz unthrottled 2 Hz event gate, a 21.4× multiplier).




                                  Event gate          Phase + end10
                                  Gate + 30 s         Cascade                                                                  95% CI includes zero


     Changed (23.9%)                                                                    CS2RB holdout

                                                                                        CS2RB original
    Last 10 s (17.2%)
                                                                                          Local Inferno
    Low clock (7.7%)
                                                                                        ESTA test, 1-fr.

   Post-plant (17.1%)                                                                 ESTA test, hybrid

                                                                                        ESTA add., 1-fr.
     All states (100%)
                                                                                      ESTA add., hybrid
   Intact 5v5 (39.3%)
                                                                                         ESTA 2 Hz, 58
  Quiet ≥15 s (39.3%)                                                                   ESTA 2 Hz, 211

                         −60       −40          −20          0        10                                            −20          −10          0          10
                                  Log-loss difference (mnat)                                                              Log-loss difference (mnat)

                                                (a)                                                                                  (b)


Fig. S1. Slice heterogeneity across extended baselines and cross-cohort synthesis. (a) Game-state slice comparison on CS2RB holdout (paired ∆ log loss
vs. 10 s timer): uniform timeouts and phase+endgame schedules cut quiet-period drift while preserving full event-transition gains, whereas cascade gating
concedes +4.56 mnat relative to pure event gating on transitions and +3.63 mnat post-plant. (b) Cross-cohort forest plot spanning 5-second CS2/CS:GO grids
and native 2 Hz ESTA cohorts (58 strictly post-validation and 211 disjoint matches); hollow circles denote the 27-match 5 s splits.
EventGate Preprint, SUPPLEMENTARY APPENDIX                                                                                                                      8



                                A PPENDIX A. F EATURES , T RAINING S ETTINGS , AND R EFRESH P OLICIES
   Feature inventories. CS2RB provides 28 team-level aggregate features (ct_alive, t_alive, ct_hp, t_hp, elapsed_
s, planted, time_since_plant, site_a, site_b, team equipment/buy/pistol indicators, and minimum/mean bombsite
distances, spread, on-site counts, and vertical spread) plus 10 × 10 per-player tokens (side, 3D coordinates, yaw sine/cosine,
hp, alive, 2D velocity). ESTA uses 31 global features (24 round/economy/utility indicators plus 7 one-hot map indicators)
and 10 × 40 per-player tokens matching the official ESTA layout [5].
   Training hyperparameters. Local baseline and scaling fits share a 40-checkpoint cap (1 epoch/checkpoint for neural networks,
20 trees/checkpoint for XGBoost), early stopping patience 4 on validation log loss (minimum delta 10−4 ), seeds {7, 123}, and
task-matched batch sizes (2,048 on CS2; 32 on 1-frame ESTA; 512 on hybrid ESTA). XGBoost uses max_depth 7 (reference),
learning rate 0.05, subsample/colsample 0.9, and hist splitting. Čech FFN uses hidden layers [128, 64] (reference) up to
[1024, 512] (width 512) with BatchNorm, SiLU, Dropout 0.38435, and AdamW (lr = 0.001067, wd = 0.002419). Deep Sets
and Set Transformer use latent widths 64 (reference, 4 heads), 128, and 512 with Adam (lr = 10−3 , wd = 10−5 ).
   Selection of refresh parameters. Table A-I records all per-map CS2RB validation selections (100% training scale), including
periodic phases, 3-slot block deadlines, and matched cascade thresholds δ ∗ . On native 2 Hz ESTA (1-frame Set Transformer
and hybrid Deep Sets), we used validation matches to select the 5 s periodic phase at slot 4 (2.0 s offset), the 10 s periodic
phase at slot 14 (7.0 s offset), and the rate-matched cascade threshold at δ ∗ = 0.0600 for both models.

                                                              TABLE A-I
               CS2RB M ODELS AND R EFRESH PARAMETERS S ELECTED ON VALIDATION M ATCHES FOR E ACH M AP (100% T RAINING DATA )

Map              Selected Player             10 s Phase     15 s / 20 s Phase      k=3 Per. / Deadl. Selected Agg. (10 s)               Cascade          Cascade
                                                                                                                                            ∗
                                                                                                                                          δgate             ∗
                                                                                                                                                           δto30
Ancient          Set Transformer                phase 0                   0/3           slot 2 / slot 2 XGBoost (phase 0)                 0.0500           0.0375
Anubis           Deep Sets                      phase 0                   2/3           slot 2 / slot 2 MLP (phase 0)                     0.0650           0.0475
Dust2            Set Transformer                phase 1                   0/3           slot 2 / slot 2 XGBoost (phase 1)                 0.0500           0.0350
Inferno          Set Transformer                phase 1                   0/0           slot 2 / slot 2 XGBoost (phase 1)                 0.0550           0.0350
Mirage           Set Transformer                phase 1                   2/1           slot 2 / slot 2 XGBoost (phase 1)                 0.0500           0.0350
Nuke             Set Transformer                phase 1                   2/3           slot 2 / slot 2 XGBoost (phase 1)                 0.0450           0.0300
Overpass         Set Transformer                phase 1                   0/0           slot 2 / slot 2 MLP (phase 0)                     0.0650           0.0425
(orig. only)
Notes: All parameters were selected on chronological validation splits prior to evaluating test or holdout partitions. Ancient and Anubis selected 10 s phase 0
                                                                                                                          ∗
(calling on even slots 0, 2, 4, . . .) while the remaining maps selected phase 1 (0, 1, 3, 5, . . .). Cascade thresholds δgate      ∗
                                                                                                                               and δto30 match the validation call
rate of πevt and πto (30 s), respectively.
