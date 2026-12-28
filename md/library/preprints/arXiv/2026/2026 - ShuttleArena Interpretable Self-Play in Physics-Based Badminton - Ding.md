<!-- source: library/preprints/arXiv/2026/2026 - ShuttleArena Interpretable Self-Play in Physics-Based Badminton - Ding.pdf -->
<!-- item: https://arxiv.org/abs/2608.25246 -->
<!-- authors: Peize Ding -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-28; equations, tables and figures are NOT preserved - consult the PDF for those -->

# ShuttleArena: Interpretable Self-Play in Physics-Based Badminton

                                                      ShuttleArena: Interpretable Self-Play in Physics-Based Badminton

                                                                                                         Peize Ding
                                                                                                   Columbia University
                                                                                                New York, NY 10027, USA
                                                                                                  pd2714@columbia.edu



                                                                     Abstract                                   rally winner scores a point. A smash, clear, lift, drive, or net
arXiv:2608.25246v1 [cs.LG] 26 Aug 2026




                                                                                                                shot is therefore not good in isolation. Its value is coupled
                                           Badminton is a compact but challenging domain for game
                                           AI: a player must choose a physically feasible shuttle trajec-       to the opponent’s location, velocity, reaction time, and the
                                           tory, anticipate the opponent’s interception, and recover to a       hitter’s post-shot recovery.
                                           court position whose value depends on the opponent’s next               Self-play is a natural training paradigm for such
                                           response. The central challenge is that shot selection and re-       opponent-relative decision making. It has a long history in
                                           covery are not separable: the best recovery depends on the           games, from TD-Gammon (Tesauro 1995) through AlphaGo
                                           shot-induced opponent response, while the value of the shot          and AlphaZero-style self-play (Silver et al. 2016, 2018).
                                           depends on whether the hitter can cover the reply. This pa-          Modern competitive systems commonly combine policy-
                                           per presents ShuttleArena, a physics-based singles badminton         gradient optimization such as PPO (Schulman et al. 2017),
                                           self-play environment that couples continuous shuttle flight,
                                           player interception, structured shot generation, and post-shot
                                                                                                                competitive or population-based training (Bansal et al. 2018;
                                           recovery. The policy uses role-conditioned outputs: a masked         Jaderberg et al. 2019), retrospective skill ratings (Elo 1978;
                                           interception choice on receiver turns and a factorized hitter        Herbrich, Minka, and Graepel 2006), and game-theoretic
                                           action over shot azimuth, shot elevation, shot speed, and re-        population views such as policy-space response oracles
                                           covery target, enabling interpretable tactical probes. Episodes      (Lanctot et al. 2017). However, racket-sport agents raise a
                                           are single rallies rather than full scored games, and training       distinct evaluation problem: aggregate handcrafted metrics,
                                           uses Proximal Policy Optimization (PPO) self-play against a          such as average shot speed, may saturate early or fluctuate,
                                           staged checkpoint opponent pool with sparse terminal rally-          while policy quality remains fundamentally relative to the
                                           outcome rewards and a factor-specific recovery update. Eval-         opponent population.
                                           uation with frozen checkpoint play, controlled tactical probes,
                                           recovery ablations, qualitative rollouts, and a human-data              This paper studies badminton self-play as a coupled shot-
                                           sanity check shows competitive improvement together with             and-recovery learning problem. The evaluation focuses not
                                           interpretable opponent-conditioned changes in shot geome-            only on final win rate, but also on how the learned policy
                                           try and recovery behavior. The learned policies produce rec-         changes under fixed tactical conditions. Agents are trained
                                           ognizable badminton-like structure while also reflecting the         in ShuttleArena with a structured action representation, then
                                           abstractions of the simulator, and the recovery intervention         evaluated through competitive, controlled, human-data san-
                                           shows that learned recovery behavior is competitively impor-         ity, and ablation probes over frozen checkpoints. Because
                                           tant. These results suggest that physics-based racket sports         the simulator uses badminton-inspired movement, intercep-
                                           are a useful testbed for interactive digital entertainment AI        tion, and high-drag shuttle-flight parameters, the emergent
                                           because they require agents to coordinate execution, position-
                                                                                                                shot-and-recovery patterns can be inspected as recognizable
                                           ing, and opponent-relative tactical value.
                                                                                                                badminton tactics without treating the environment as a fully
                                                                                                                calibrated physical replica. The primary game-AI contribu-
                                                                 Introduction                                   tion is ShuttleArena: an environment that makes the shot–
                                         Sports games are attractive domains for game AI. They com-             recovery–opponent-response coupling learnable and inter-
                                         bine continuous control, long-horizon consequences, oppo-              pretable. A structured policy exposes the coupled action fac-
                                         nent modeling, and visually interpretable behavior. Bad-               tors, and the implementation uses a lightweight recovery-
                                         minton is especially revealing: the agent’s immediate choice           head credit adjustment to support training. The central em-
                                         is a shuttle trajectory, but the tactical value of that trajectory     pirical claim is that competitive self-play improvement and
                                         depends on whether the opponent can intercept it, what re-             tactical interpretability should be measured together: the
                                         turn it induces, and whether the hitter recovers to a useful           win-rate matrix and rating curve show whether policies
                                         next position. For readers unfamiliar with the sport, singles          improve, controlled shot and recovery probes show what
                                         badminton is played by two opponents who alternate strik-              changed behaviorally, a human-data sanity check anchors
                                         ing a shuttlecock over a net, with at most one stroke per side.        the patterns against observed rallies, and recovery ablations
                                         A rally ends when the shuttle lands in bounds, is hit out, fails       test whether those behavioral changes matter competitively.
                                         to cross the net, or a player otherwise commits a fault; the              The paper makes six contributions:
 • ShuttleArena, a physics-based badminton rally environ-         PPO update can assign the recovery factor a separate advan-
    ment that couples shot execution, shuttle drag, receiver      tage signal while retaining the same actor-critic backbone.
    interception, terminal rally outcomes, and post-shot re-      The counterfactual part of this signal is related in spirit to
    covery.                                                       counterfactual baselines for credit assignment, particularly
 • A role-conditioned structured policy with a 20-way             Counterfactual Multi-Agent (COMA) policy gradients (Fo-
    masked interception head for receiver turns and a factor-     erster et al. 2018), but applies the comparison to one action
    ized hitter branch over shot azimuth, shot elevation, shot    factor rather than to one agent in a cooperative multi-agent
    speed, and recovery target, reducing the 11,000-way hit-      team.
    ter choice to 49 component logits and exposing the re-
    covery decision for controlled analysis.                      Structured and hybrid action spaces. Badminton ac-
 • A self-play training configuration using PPO, sparse ter-      tions are naturally structured: a high-level intent determines
    minal rally-outcome rewards, and a pure-recency stage         a trajectory family, while continuous or discretized param-
    followed by a broader linear-recency continuation.            eters determine direction, height, speed, and recovery lo-
 • An evaluation suite combining frozen round-robin win           cation. This resembles work on parameterized, branched,
    rates, Bradley–Terry/Elo-style ratings, controlled contact    and hybrid action spaces (Masson, Ranchod, and Konidaris
    probes, recovery evolution probes, human-data sanity          2016; Tavakoli, Pardo, and Kormushev 2018; Fan et al.
    comparison, recovery ablations, and qualitative rally roll-   2019). The ShuttleArena policy uses this structure not only
    outs.                                                         for scalability but also for analysis: individual action factors
 • Evidence, across the reported evaluations, of competitive      can be probed under fixed tactical states.
    improvement with non-monotonic, matchup-dependent
    dynamics, together with interpretable changes in shot and     Sports and badminton AI. Sports environments have
    recovery behavior.                                            become important RL benchmarks, including Google Re-
 • Human-comparison patterns that are plausible but not           search Football (Kurach et al. 2020) and multi-agent foot-
    identical to observed rallies, and ablation evidence for      ball self-play studies (Jaderberg et al. 2017). Badminton-
    learned recovery choices and the recovery-head update         specific AI work has focused on stroke forecasting, tactical
    used in training.                                             datasets, stroke influence analysis, shuttle trajectory recon-
   Together, these contributions establish ShuttleArena as a      struction, and data-driven environments (Wang et al. 2022b,
compact game-AI testbed in which strategic learning can           2023; Wang, Du, and Peng 2023; Wang et al. 2022a; Liu
be inspected directly. ShuttleArena makes learned behav-          and Wang 2022; Ibh, Graßhof, and Hansen 2024; Wang
ior visible through shot trajectories, recoveries, and rally      et al. 2024; Li et al. 2026). In particular, ShuttleSet pro-
outcomes; the structured policy exposes the agent’s tactical      vides a human-annotated stroke-level singles dataset for tac-
choices; and the evaluation suite links competitive improve-      tical analysis, while ShuttleSet22 frames stroke-level bad-
ment to opponent-relative changes in play.                        minton data as a benchmark for stroke forecasting (Wang
                                                                  et al. 2023; Wang, Du, and Peng 2023). These works pro-
                      Related Work                                vide valuable data-driven models and benchmarks. The
                                                                  CoachAI Badminton Environment, CoachAI+/RallyNetV2,
Reinforcement learning in games. Games have provided
                                                                  and ShuttleEnv are especially complementary to Shut-
central benchmarks for reinforcement learning, including
                                                                  tleArena (Wang et al. 2024; Peng et al. 2025; Li et al.
Atari through the Arcade Learning Environment (Bellemare
                                                                  2026). CoachAI+/RallyNetV2 operates at the stroke-event
et al. 2013; Mnih et al. 2015), OpenAI Gym (Brockman
                                                                  level, predicting discrete shot types, landing locations, and
et al. 2016), MuJoCo control (Todorov, Erez, and Tassa
                                                                  player movement from match data, while ShuttleArena ex-
2012), Obstacle Tower (Juliani et al. 2019), and multi-agent
                                                                  ecutes explicit three-dimensional shuttle trajectories and
libraries such as PettingZoo and OpenSpiel (Terry et al.
                                                                  trains policies through online self-play in a physics-based
2021; Lanctot et al. 2019). Self-play has produced strong
                                                                  environment. A head-to-head comparison with a released
agents in backgammon, Go, chess, shogi, Dota 2, StarCraft
                                                                  event-level policy would require a state/action adapter and
II, and multiplayer capture-the-flag settings (Tesauro 1995;
                                                                  an inverse-trajectory controller, so its outcome would con-
Silver et al. 2016, 2018; Berner et al. 2019; Vinyals et al.
                                                                  flate policy quality with the cross-environment mapping.
2019; Jaderberg et al. 2019). These systems demonstrate the
                                                                  We therefore do not claim that ShuttleArena outperforms
power of opponent-relative learning, but their internal deci-
                                                                  CoachAI+/RallyNetV2 or is superior for human-behavior
sion variables are often less directly interpretable than the
                                                                  imitation. The systems address complementary goals: Shut-
spatial shot and recovery decisions in racket sports.
                                                                  tleArena provides a physics-based platform in which shot
Policy-gradient and actor-critic methods. The imple-              execution and recovery can be separately probed and in-
mentation builds on policy-gradient and actor-critic ideas        tervened upon, whereas the data-driven systems empha-
(Sutton et al. 1999; Konda and Tsitsiklis 1999), PPO (Schul-      size human-match sequence modeling and strategy evalua-
man et al. 2017), trust-region and generalized advantage es-      tion from recorded rallies. The shuttlecock itself is a high-
timation (GAE) methods (Schulman et al. 2015a,b), and re-         drag projectile whose trajectory differs substantially from
liable open-source RL implementations (Raffin et al. 2021).       parabolic ball flight, motivating explicit drag modeling (Co-
Because the policy has explicit shot and recovery factors, the    hen et al. 2015; Collet 2026; Nokihara et al. 2023).
             ShuttleArena Environment                               contact height approaches the maximum hitting height. To
State and Court Geometry                                            avoid unrealistically perfect interceptions on shots that leave
                                                                    very little time to react, the simulator also includes a fast-
As summarized in Figure 1, ShuttleArena represents a sin-           reaction miss model: contacts with less than 0.1 s of flight
gles badminton rally on a two-dimensional court with three-         time are missed with probability 0.8; between 0.1 and 0.5
dimensional shuttle flight. At each policy decision, the cur-       s, this probability decreases linearly to zero, and it remains
rent agent observes player positions, shuttle/contact fea-          zero thereafter. A rally terminates when the shuttle is out,
tures, feasible interception information when receiving, and        cannot be legally intercepted, hits the ground, or reaches the
rally context. The policy acts in one of two roles at each          configured maximum rally length.
simulator step. As receiver, it selects a feasible interception
point for the incoming shot; following successful contact, it       Recovery
acts as hitter and selects the outgoing shot and recovery tar-
                                                                    After choosing a shot, the hitter also chooses a recovery tar-
get. The formulation is rally-level: one episode is one rally,
                                                                    get r on a 5 × 5 court grid. As in badminton, this choice is
the terminal reward is the winner of that rally, and the exper-
                                                                    made immediately after hitting the shuttle: the player must
iments do not simulate full 21-point games, match scoring,
                                                                    decide where to recover while the opponent prepares a re-
side changes, or service-state effects beyond the randomized
                                                                    turn. ShuttleArena moves the hitter toward this target while
rally initialization. The main simulator, action-space, train-
                                                                    the shuttle travels, making recovery important for reaching
ing, and evaluation settings for the analyzed run are summa-
                                                                    the next shot and keeping the rally going. The best recovery
rized in Table 1. The state includes the hitter and receiver po-
                                                                    is therefore not simply the geometric center of the court, but
sitions, shuttle contact height and velocity-related features,
                                                                    depends on the outgoing shot and on the opponent response
side/server information, and features describing reaction risk
                                                                    that the shot induces. ShuttleArena keeps recovery targets a
and feasible future interception. For the run analyzed in this
                                                                    margin away from the sidelines, net, and back boundary.
paper, the agent trained on the left side, the initial server was
randomized, and service x position was randomized.
                                                                        Structured Policy and Self-Play Training
Shuttle Physics, Shot Parameterization, and                         Policy Factorization
Interception                                                        A monolithic discrete hitter action over all shot and recov-
ShuttleArena models shuttle flight as a high-drag projec-           ery combinations would be large and hard to interpret. With
tile under gravity and drag-square dynamics. For the run            the discretization used here, the joint hitter space contains
analyzed here, the simulator uses separate horizontal and           11 × 8 × 5 × 25 = 11,000 combinations, whereas the hit-
vertical drag coefficients, kh = 0.20 and kv = 0.16,                ter branch predicts 11 + 8 + 5 + 25 = 49 component log-
with numerical integration step 0.01 s and maximum initial          its. A separate receiver head predicts 20 interception logits,
shuttle speed 100.0 m/s. The parameters are motivated by            masked to the feasible candidate set. The hitter action dis-
badminton physics and produce rapidly decelerating, non-            tribution is factorized according to the physical sequence of
parabolic trajectories that are physically plausible for a high-    the decision:
drag shuttle and more badminton-like than simple ballistic
                                                                    πhit (at | st ) = πϕ (ϕt | st )πθ (θt | st , ϕt )πv (vt | st , ϕt , θt )
motion. Appendix D compares simulated trajectories against
BWF (Badminton World Federation) and other reference                                  × πrec (rt | st , ϕt , θt , vt ).                  (2)
data across four shot families.                                     The first three factors define the shot geometry and speed,
   The policy controls this physics model through a velocity-       and the final factor chooses post-shot recovery. On receiver
oriented shot representation. A shot is parameterized by az-        turns, the same encoder instead produces the masked cat-
imuth ϕ, elevation or polar angle θ, and initial speed v:           egorical distribution πint (It | st , ain
                                                                                                            t , Mt ) over the candi-
                       ashot = (ϕ, θ, v).                    (1)    date interception points, where aint   is the incoming shot and
                                                                    Mt is its feasible-interception mask. The receiver and hit-
The trained run discretizes these factors into 11 azimuth           ter branches are selected on consecutive role-specific simu-
bins, 8 elevation bins, and 5 speed bins. ShuttleArena clips        lator steps rather than sampled as one joint action. This is
or projects invalid choices to feasible shot outcomes accord-       illustrated in Figure 1. This factorization matches the sport’s
ing to the simulator’s action-validity logic. The receiver at-      decision structure and allows individual components to be
tempts to intercept the shuttle subject to movement con-            visualized under fixed contact states. It also permits later ac-
straints, reaction time, acceleration, racket length, and maxi-     tion factors to use validity constraints that depend on ear-
mum hitting height. For learned agents, the receiver chooses        lier choices and the current shot geometry: after selecting
among the feasible members of up to 20 candidate inter-             a direction, the feasible elevation and speed ranges can be
ception points sampled along the incoming flight; move-             narrowed to values that keep the shuttle physically plausi-
ment toward the selected point is executed by a prescribed          ble and tactically meaningful from that contact state. This
acceleration-limited controller. The analyzed run uses an ac-       mirrors the sport’s shot-selection process, in which a player
celerated movement model with player speed 5.0 m/s, ac-             first chooses the intended direction and trajectory family,
celeration 8.0 m/s2 , racket length 1.6 m, maximum hitting          then refines the shot’s height, angle, and pace before re-
height 2.6 m, and reaction time 0.15 s. The racket reach is         covering for the next exchange. The discrete factorization is
height-dependent, so its horizontal component contracts as          chosen deliberately over continuous control in the analyzed
Figure 1: Overview of ShuttleArena, including the state, role-conditioned policy, rally transition, and evaluation pipeline. The
policy observes player positions, shuttle/contact features, feasible interception information, and rally context. On receiver turns
it selects a feasible interception candidate; after contact, on hitter turns it factorizes the outgoing action into shot azimuth,
elevation, speed, and recovery. The left panel compactly shows these consecutive decisions in one receive-and-return chain;
they are not sampled jointly in one simulator step. ShuttleArena advances the rally through shuttle physics and opponent
response, while PPO self-play trains against a checkpoint mixture and frozen checkpoints are evaluated by round-robin win-
rate and rating analyses.


experiments. Continuous launch and recovery parameters               continuation checkpoint, and heuristic opponents. The eval-
would make the action space more expressive, but the binned          uation section compares these regimes across five indepen-
representation improves training stability, keeps invalid-           dent seeds; the detailed matchup matrix retains one lineage
action handling tractable, and makes the learned strategy            to show matchup-specific structure. The configuration used
inspectable as a distribution over named shot and recovery           for the run in this paper is summarized in Table 1.
choices. The resulting tactical richness should therefore be
                                                                     Recovery-head credit assignment. The shot factors use
read as variation within this interpretable discretized control
                                                                     the standard PPO/GAE advantage, while the recovery fac-
interface, not as evidence that the same policy would be un-
                                                                     tor uses a recovery-specific PPO advantage augmented by
changed under a continuous-action formulation. The exper-
                                                                     Counterfactual Recovery Advantage (CRA). CRA compares
iments do not include a direct factorized-versus-monolithic
                                                                     the selected recovery with alternative recovery cells under
policy ablation, so we make no claim that factorization uni-
                                                                     the same shot and opponent-response context, giving the re-
versally improves competitive performance.
                                                                     covery head a targeted credit signal rather than assigning it
                                                                     only the scalar rally advantage. Appendix A gives the full
PPO Self-Play                                                        CRA formulation and ablation.
Training uses PPO with parallelized environments. The cur-
rent policy plays against opponents sampled from a check-                           Evaluation and Results
point pool. To reduce forgetting while keeping pressure              Self-play policies cannot be fully evaluated by a single scalar
from recent policies, opponent sampling is recency-biased.           metric. A policy can improve against the current pool while
A small probability of heuristic opponents is retained to an-        becoming worse against an older style, and a local metric
chor basic play and avoid collapse. The main training sched-         such as average shot speed can saturate before tactical be-
ule first runs to 3.0M self-play timesteps with pure recency-        havior stops changing. Accordingly, frozen checkpoints are
biased sampling from the continuation checkpoint pool.               evaluated using both competitive and controlled probes. The
Pure-recency evaluation tends to plateau near this point, con-       evaluation centers on two main questions: whether broader
sistent with over-emphasis on the newest opponents and pos-          opponent sampling changes apparent self-play dynamics,
sible overfitting to a narrow local style. The 3.0M–6.0M             and whether recovery is learned as a tactical action rather
continuation therefore uses a broader linear-recency sce-            than a cosmetic post-shot choice. A final sanity check com-
nario: most opponent samples are drawn from historical an-           pares aggregate rally, recovery, and landing statistics with
chors with linear recency weighting, while a smaller fraction        human singles rallies from ShuttleSet22 (Wang, Du, and
is reserved for recent continuation checkpoints, the newest          Peng 2023).
  Component                       Setting
  Simulator                       Singles court; 2D players; 3D shuttle flight with drag-square dynamics.
  Movement                        Speed 5.0 m/s; acceleration 8.0 m/s2 ; racket length 1.6 m; reaction time 0.15 s.
  Action space                    Receiver: up to 20 masked interception candidates. Hitter: 11 azimuth × 8 elevation × 5 speed; 5 × 5
                                  recovery grid.
  Training                        PPO self-play; 0–3.0M pure-recency stage followed by 3.0M–6.0M linear-recency continuation; 8
                                  parallel environments.
  Opponent pool                   Stage 1: 6 checkpoint opponents with pure recency-biased sampling and 0.05 heuristic opponent prob-
                                  ability. Stage 2: variety pool with 0.70 historical anchors sampled by linear recency, 0.15 recent con-
                                  tinuation checkpoints, 0.05 newest continuation checkpoint, and 0.10 heuristic opponents.
  Reward                          Sparse rally outcome; dense tactical shaping disabled.
  Recovery update                 Factor-specific PPO update; recovery advantage augmented by Counterfactual Recovery Advantage
                                  (CRA) with coefficient 0.05; 24 alternative recovery samples; one opponent-response sample.
  Evaluation                      Frozen checkpoint evaluation; fixed-pool / round-robin win rates; 200 rallies per cell.

Table 1: Key self-play configuration used for the models analyzed in this paper. Results are reported for checkpoints up to 6.0M
self-play timesteps.


                                                                       structure rather than a perfectly monotonic ordering. The
                                                                       matrix is therefore more informative than a single average
                                                                       score. This is expected in non-transitive self-play popula-
                                                                       tions (Lanctot et al. 2017): different checkpoints may rep-
                                                                       resent different tactical styles, and a policy can be strong
                                                                       against recent opponents while remaining vulnerable to an
                                                                       older style.
                                                                          To quantify the ranking of different checkpoints, the eval-
                                                                       uation also fits a fixed-pool Bradley–Terry/Elo-style rating
                                                                       curve. For two policies i and j with scalar ratings ρi and ρj ,
                                                                       the Bradley–Terry win probability is
                                                                                                         exp(ρi )
                                                                                      P (i ≻ j) =                       .         (3)
                                                                                                   exp(ρi ) + exp(ρj )
Figure 2: Competitive evaluation across frozen checkpoints.            The resulting ratings are used only as a retrospective sum-
(A) Illustrative single-lineage win-rate matrix where rows             mary of the win-rate matrix, not as a training reward. On
are evaluated checkpoints and columns are 30 fixed-pool                the conventional Elo scale, 50- and 100-point rating gaps
opponents sampled every 0.2M timesteps from 0.2M to                    correspond to expected win probabilities of about 57% and
6.0M; each cell uses 200 rallies. Off-diagonal patches show            64%, respectively, for the higher-rated policy, but this is
style-dependent matchups and possible non-transitivity. (B)            an effect-size interpretation rather than a confidence inter-
Five-seed cross-fit Bradley–Terry/Elo comparison of pure-              val. The Elo curves are therefore interpreted as pooled sum-
recency and pure+linear-recency training. Faint lines show             maries over many such cells rather than as precise claims
individual seeds, thick lines show the mean, shaded bands              about small adjacent-checkpoint differences; the analysis
show standard error, and the vertical line marks the 3.0M-             emphasizes large and persistent separations across the op-
step branch. The shared prefix and post-branch policies are            ponent pool. Figure 2B provides the regime-level compar-
connected through common fixed-pool opponents.                         ison across five independent seeds rather than relying on
                                                                       the illustrative lineage in panel A. The cross-fit Elo anal-
                                                                       ysis combines within-branch pairwise records with shared
Competitive Evaluation                                                 fixed-pool bridge records, placing both continuations on a
                                                                       connected scale through common opponents. Pure-recency
Frozen checkpoints are evaluated in round-robin matches                evaluation improves early but saturates around 3.0M steps,
against a fixed pool of opponents. The primary visualization           whereas the broader pure+linear-recency continuation con-
is a win-rate matrix in which rows are evaluated checkpoints           tinues to improve before saturating later, around 5–6M steps.
and columns are fixed-pool opponents. Each cell reports the            Individual seeds remain variable, but the aggregate separa-
row policy’s rally win rate over 200 rallies. For a single 200-        tion supports the conclusion that broader opponent sampling
rally cell, binomial uncertainty is still visible: near a 50%          delays apparent self-play saturation in this setup. The bound-
win rate, a normal 95% interval is roughly ±7 percentage               ary near 3.0M in the win-rate matrix is consistent with this
points.                                                                training-regime shift: after the switch, later policies—now
   Figure 2A shows an illustrative single-lineage round-               trained against a more varied opponent distribution rather
robin win-rate matrix. Later checkpoints usually dominate              than only the newest local opponent style—obtain high win
earlier checkpoints, but the matrix contains off-diagonal              rates against many earlier pure-recency checkpoints.
Controlled Contact Probes                                           sanity check on spatial and rally-level behavior, and it does
Badminton shot value is highly contextual: the same trajec-         not establish that ShuttleArena reproduces the full distribu-
tory can be attacking or vulnerable depending on contact            tion of professional match play.
state, opponent position and velocity, and the hitter’s recov-         Panel A shows that ShuttleArena rallies are shorter than
ery. The controlled-contact probe therefore fixes the local         the ShuttleSet22 rallies. Plausible contributors include sim-
tactical state and samples shot trajectories from checkpoints       plified player motion and interception, exact execution with-
across training. The panels below are representative scenar-        out human motor or perceptual noise and fatigue, simulator-
ios. Appendix F aggregates these probes across fixed tactical       specific tactical exploitation, randomized rally initialization
states.                                                             rather than full match context, and optimization for rally re-
   Figure 3 overlays sampled trajectories for low front-            ward rather than human imitation. Panel B shows that the
court contacts on both sides and a high left-backcourt con-         learned recovery targets are systematically closer to the front
tact against a midcourt opponent. Because the inputs are            court. Human players may also intend to recover forward
fixed, the changing trajectories reflect changes in the condi-      after short or attacking shots, but their actual recovery posi-
tional policy rather than changing state visitation. The shifts     tions are shaped by continuous transition into the next run-
are scenario-specific, not merely global changes in average         ning action and the opponent’s reply rather than by a single
speed or depth.                                                     discrete target; in the simulator, the selected recovery target
   Figure 4 shows the top-three shot modes for two fixed            is represented more directly. Panel C shows broadly simi-
backcourt states. When the opponent is displaced or mov-            lar landing structure across frontcourt, midcourt, and back-
ing away from the target side, fast deep trajectories become        court contacts, while also revealing sharper model concen-
high-probability options; when the opponent is already wait-        tration near the sidelines. This difference is consistent with
ing in the backcourt, softer and shorter alternatives receive       the machine-controlled policy being able to aim more pre-
more probability. The high-probability modes differ in direc-       cisely at narrow court regions. The frontcourt panel also
tion, depth, speed, and trajectory geometry, indicating that        shows fewer learned lifts from net contacts, which is tac-
the policy conditions on opponent state rather than repeat-         tically plausible because high lifts from the net can give the
ing a universal shot preference.                                    opponent an attacking opportunity. Overall, the comparison
                                                                    supports the qualitative interpretation that the learned pol-
Recovery Evolution Probes                                           icy discovers recognizable badminton-like placement and
                                                                    recovery patterns, while also reflecting the precision and ab-
Recovery is evaluated with the same fixed-context logic. The        straction of the simulated environment.
probe fixes a shot and a sampled opponent response, then vi-
sualizes the top recovery choices at different checkpoints un-                               Ablations
der that same shot-response context. This separates changes
in the recovery policy from changes in the distribution of          The main ablation is an evaluation-time intervention on re-
shots and rallies encountered during self-play.                     covery execution. For each checkpoint in each of five inde-
   Figure 5 shows that recovery choices change under fixed          pendent seeds, the learned shot policy is held fixed while
shot-response contexts. The learned policy does not simply          the recovery factor is evaluated either as the learned re-
return to court center; it discovers context-dependent targets,     covery policy or as a centered recovery override selected
such as following a short shot toward the net to cover the im-      from the same feasible recovery grid. The learned-recovery
mediate net reply. Thus the probe answers the second ques-          and centered-recovery variants are evaluated against shared
tion: recovery is an actively learned tactical decision, not        fixed opponent pools, and the resulting pairwise outcomes
an afterthought attached to shot selection. This is the role        are summarized by the same Bradley–Terry/Elo procedure
of CRA in training: it provides a targeted credit signal that       used above.
helps separate the recovery choice from the value of the shot          Figure 7 shows that learned recovery behavior is com-
itself.                                                             petitively important. At 6.0M steps, the learned-recovery
   In addition to the quantitative and controlled-probe evalu-      variant reaches approximately 1683 Elo on average, while
ations, full rally rollouts provide qualitative inspection of the   the centered-recovery variant reaches approximately 1429
learned behavior. Appendix B provides representative rally          Elo. Although the shot policy is held fixed at the inter-
rollouts.                                                           vention point, the centered target changes both immediate
                                                                    court coverage and the downstream state distribution. The
Human-Data Sanity Check                                             roughly 250-Elo gap therefore measures the total competi-
                                                                    tive consequence of the intervention; it is not a local causal
Figure 6 compares aggregate behavior from learned Shut-             decomposition in which future states are otherwise identi-
tleArena rollouts with human rallies from ShuttleSet22. The         cal. Appendix E tests the learned-policy conclusions under
ShuttleSet22 subset represents professional international           evaluation-time environment perturbations.
singles play from major BWF tournaments; after filtering to
non-flawed singles rallies, our subset contains 43,994 stroke
events from 4,055 rallies across 140 set files, drawn from                                  Discussion
source metadata covering 58 matches and 35 players. This            The experiments highlight why self-play agents in racket
comparison is not an imitation target, an external-policy           sports need both competitive and behavioral evaluation. The
comparison, or a calibrated realism score. It is a human-data       win-rate matrix exposes non-monotonic matchup structure
Figure 3: Controlled-contact trajectory samples across checkpoints. Each panel fixes a contact situation and overlays sampled
3D shuttle trajectories, with color indicating checkpoint step. The red star marks the fixed contact state, green markers show
sampled landing choices, and the blue square marks the opponent position. Holding the contact state fixed makes changes in
shot geometry and landing distribution visible across training.




Figure 4: Top-three shot trajectories for two fixed backcourt tactical states. The top row fixes a high left-backcourt contact while
the opponent is positioned in the right backcourt; the bottom row fixes a high central-backcourt contact while the opponent
starts in midcourt and moves laterally at 5 m/s, indicated by the blue arrow. Each panel shows one high-probability shot mode;
grayscale indicates action probability, the red marker shows the fixed contact location, the blue square shows the opponent
position, and the black cross marks the projected landing point. The high-probability modes differ in landing depth, cross-court
direction, speed, and trajectory geometry, showing how the policy conditions shot selection on opponent location and velocity.
Figure 5: Evolution of top recovery choices for fixed shot probes. The blue curve shows the fixed outgoing shot trajectory, the
blue dot marks hitter contact, the red star marks expected opponent contact, and the dashed red curve shows a likely opponent
response. Colored diamonds and triangles show the top and second recovery choices across checkpoints, revealing how recovery
targets adapt to the same controlled tactical situation during training.




Figure 6: Sanity comparison between ShuttleArena policy rollouts and human singles rallies from ShuttleSet22. (A) Rally-
length distributions across different seeds show that the learned policy produces shorter rallies than the human dataset. (B)
Recovery targets are shallower, especially after net/drop, lift/clear, and smash/drive groups. (C) Landing distributions by contact
zone are broadly similar in court regions, but the learned policy places more shots near sidelines and uses fewer net-contact
lifts.


that a single scalar score can hide, while the retrospective         or detailed racket contact mechanics. These choices keep
rating curve provides a pooled effect-size summary.                  self-play fast while making the shot–recovery coupling in-
   The controlled probes complement this view by fixing tac-         spectable, but they also mean that some tactical structure
tical inputs and making policy changes inspectable. Together         may reflect the chosen action parameterization and simpli-
with the centered-recovery ablation and CRA branch com-              fied opponent-response dynamics. The present results es-
parison (Appendix A), they show that recovery is coupled             tablish that this rally-level abstraction supports competitive
to shot choice and suggest that factor-specific credit assign-       self-play, interpretable tactical change, and useful recovery
ment can help this part of learning in the tested setup.             credit assignment; testing which patterns survive continuous
                                                                     control, richer player kinematics, multi-sample opponent re-
           Limitations and Future Work                               sponses, and calibration from human match trajectories is
                                                                     the next fidelity step. The human comparison is also limited
ShuttleArena intentionally abstracts badminton: players              in scope: it covers a filtered professional-singles population
move in two dimensions, shuttle flight is three-dimensional          and exposes a clear rally-length gap, but it does not vali-
but drag-based, shot and recovery choices are discretized,           date human-equivalent dynamics or generalization to recre-
interception dynamics are lightweight, and CRA uses a sin-           ational players, doubles, full scored matches, or populations
gle sampled opponent-response context. The model does                outside those tournaments.
not yet include full biomechanics, deceptive preparation, fa-
tigue, perception uncertainty, spin-dependent aerodynamics,            Several extensions follow naturally: style-controllable
                                                                       Appendix A: Counterfactual Recovery
                                                                                   Advantage
                                                                 CRA Algorithm
                                                                 A standard PPO update assigns the same scalar advantage to
                                                                 all components of an action. For badminton recovery, this is
                                                                 noisy: if a rally is won, the recovery target may receive posi-
                                                                 tive credit even when the win was caused by the shot itself; if
                                                                 a rally is lost, the recovery target may be blamed even when
                                                                 the selected shot was poor or the opponent response was
                                                                 unusually strong. The structured policy is therefore trained
                                                                 with a recovery-specific advantage for the recovery head.
                                                                 Counterfactual Recovery Advantage (CRA) starts from the
                                                                 sampled transition that actually occurred in the rollout and
                                                                 adds a comparison against alternative recoveries under the
Figure 7: Recovery-choice intervention across five indepen-      same shot and opponent-response context.
dent seeds. The shot policy is held fixed for each checkpoint,      Let ashot
                                                                          t    = (ϕt , θt , vt ) be the chosen shot, rt the selected
while the recovery factor is either the learned policy or a      recovery target, and st+1 the next observation after the simu-
centered override. Lines show mean Elo-style ratings and         lator advances the rally. The critic estimates the value before
shaded bands show standard error across seeds. The sep-          the contact:
aration measures the total competitive consequence of re-                                    vt = Vψ (st ).                      (4)
placing learned recovery, including the downstream state-        For nonterminal recovery transitions, the learning target is
distribution shift.                                              the critic value of the next observation. For terminal transi-
                                                                 tions with an explicit rally outcome, the learning target is the
                                                                 terminal reward:
agents, human-versus-computer play, doubles with partner                             
                                                                                       Rt ,        Rally terminates,
coverage and rotation, and calibration from human match                      ytrec =                                          (5)
trajectories, stroke annotations, and recovery patterns.                               Vψ (st+1 ), otherwise.
                                                                 The recovery-specific advantage used for the recovery head
                Reproducibility Notes                            is
                                                                                    Atrans     rec
                                                                                      rec,t = yt − vt .                 (6)
The analyzed run uses the self-play parameters in Table 1.          For the counterfactual term, the simulator also evaluates
Appendix C lists the detailed network and PPO hyperpa-           the selected recovery and 24 alternative recovery cells from
rameters. Key reproducibility details include the checkpoint-    the 5 × 5 recovery grid. Let ôt denote the sampled or ex-
pool sampling rule, sparse reward setting, disabled curricu-     pected opponent response conditioned on the selected shot.
lum, physics and movement constants, action discretization,      In the analyzed run, this response context is generated from
and factor-specific recovery PPO update with CRA coeffi-         one simulated opponent-response sample conditioned on the
cient 0.05, 24 alternative recovery samples, one opponent-       selected shot, and the same response context is reused when
response sample, and no distribution auxiliary. The Shut-        comparing recovery targets. This single-response implemen-
tleArena code and reproducibility materials are available at     tation keeps the counterfactual update inexpensive; using
https://github.com/pd2714/RL_badminton.                          multiple opponent-response samples could reduce estima-
                                                                 tor variance or bias in the recovery baseline and is a natural
                       Conclusion                                extension. For a candidate recovery target r, the simulator
                                                                 constructs the post-shot state xt (r; ashot
                                                                                                        t     , ôt ), and the critic
ShuttleArena is a physics-based badminton self-play en-          assigns it a score
vironment in which shot selection and post-shot recovery
                                                                                qrec (r) = Vψ xt (r; ashot
                                                                                                                  
are learned as coupled tactical decisions. Across frozen-                                             t    , ôt ) .             (7)
checkpoint evaluations, later policies improve substantially     The average score of the sampled alternative recovery tar-
while still showing non-monotonic, matchup-dependent dy-         gets is used as the baseline:
namics. Controlled probes show scenario-specific changes
in shot geometry and recovery choice, and ablations show                                    1 X
                                                                                   brec =            qrec (r′ ),        (8)
that recovery is a meaningful tactical action whose training                               |R′ | ′ ′
                                                                                                 r ∈R
can benefit from targeted credit assignment. The results sug-
gest that physics-based racket sports are a compact and inter-            ′
                                                                 where R contains the sampled alternatives and excludes the
pretable testbed for game AI, where self-play improvement        selected recovery. The CRA term is
can be studied through both win rates and visible tactical
change.                                                                              Acf
                                                                                      rec,t = qrec (rt ) − brec .                (9)
The advantage passed to the recovery PPO surrogate is
     Ãrec  trans        cf
       t = Arec,t + λcf Arec,t ,            λcf = 0.05.      (10)
This combined advantage is only applied to transitions in
which the policy selected a recovery factor. It is normalized
over active recovery transitions in the PPO minibatch.
   The shot factors still use the standard PPO/GAE advan-
tage At . The recovery factor instead uses Ãrec  t   inside a
clipped PPO surrogate:
                πrec (rt | st , ashot
                                 t    )
          ρrec
           t =   old (r | s , ashot )
                                        ,                    (11)
                πrec   t    t t
                     h     
         Lrec = −Et min ρrec        rec
                                t Ãt ,
                                                    i
                    clip(ρrec                rec
                          t , 1 − ϵ, 1 + ϵ)Ãt           .   (12)   Figure 8: CRA/no-CRA training ablation for the main lin-
                                                                    eages. Checkpoints from the CRA and no-CRA lineages are
The policy loss is the sum of the shot-factor PPO loss and          evaluated against a common mixed fixed pool with 200 ral-
this recovery-factor PPO loss, with the usual value and en-         lies per pair and summarized with one Bradley–Terry/Elo fit.
tropy terms. Thus the CRA term is not a separate supervised         Error bars show 95% bootstrap intervals obtained by resam-
loss; it changes the recovery advantage used inside the PPO         pling pair outcomes and refitting Elo. The CRA run is rated
recovery surrogate. Operationally, each PPO iteration sam-          higher after early training in this evaluation.
ples opponents from the configured checkpoint pool, rolls
out parallel rallies, computes standard PPO/GAE advantages
for the shot factors, computes Ãrec
                                   t   for hitter contacts with
                                                                    seeds, allowing visual comparison of shot execution, recov-
selected recovery targets, updates the shot and recovery fac-
                                                                    ery movement, interception timing, and failure modes.
tors with their corresponding PPO surrogates, and periodi-
cally inserts the current policy into the opponent pool.               Figure 9 shows example rallies rendered as stage-by-
                                                                    stage court snapshots. The examples illustrate the core Shut-
CRA Ablation                                                        tleArena loop: hitter contact, outgoing shuttle flight, receiver
                                                                    interception or miss, hitter recovery, and continuation or ter-
The CRA ablation compares two independently trained lin-            mination. The figure supports qualitative inspection rather
eages: the default run uses CRA with 24 alternative recovery        than statistical ranking. It shows that ShuttleArena produces
samples and coefficient 0.05, while the ablated run disables        readable rally sequences, illustrates behavioral differences
CRA by using zero alternative recovery samples and coef-            between early and late policies, and makes learned decisions
ficient 0. A cross-play experiment freezes checkpoints from         visible at the level of individual exchanges. For a direct com-
both lineages, evaluates them against a common mixed op-            parison, the 0.2M-step and 6.0M-step checkpoints are eval-
ponent pool drawn from both lineages, and fits one Elo scale        uated against the same 3.0M-step opponent. The first row
to all pairwise matches.                                            shows the 0.2M-step policy losing a rally after a loose drop
   Figure 8 shows that the CRA run is rated higher than the         shot. The early policy produces a readable exchange, but the
matched no-CRA run after early training; at 3.2M steps, the         drop leaves the shuttle attackable and exposes a poor tacti-
default run is about 1660 Elo versus about 1506 Elo without         cal choice rather than a controlled construction of the point.
CRA. This 154-Elo separation is based on all 200-rally cells        The remaining two rows show the 6.0M-step policy in both
against the shared pool, not on a single pairwise matchup. As       attacking and defensive situations. In the first 6.0M example,
a simple uncertainty check, the six common-opponent eval-           the agent uses a direct attacking pattern: it creates an open-
uation cells at 3.2M are bootstrapped; the CRA run remains          ing and finishes with a cross-court smash, a shot choice that
above the ablated run in 100% of 1,000 paired bootstrap             is qualitatively consistent with badminton tactics because it
resamples, with a 95% bootstrap interval of roughly 9–25            changes both depth and lateral direction at high speed. In
percentage points for the mean win-rate advantage. Overall,         the second 6.0M example, the agent uses a more extended
this earlier lineage-level comparison suggests that the CRA         sequence around the net. It plays a cross-court net drop, re-
recovery-head update can help in this setup.                        sponds to the opponent by lifting high, absorbs the oppo-
                                                                    nent’s smash, and then counterattacks by driving the shuttle
     Appendix B: Qualitative Rally Rollouts                         quickly into the opposite corner. This final transition is infor-
Qualitative rally visualizations complement the scalar com-         mative qualitatively: instead of treating defense as only pas-
petitive summaries and controlled tactical probes. They are         sive survival, the learned policy converts an opponent attack
not used as additional scores; instead, they provide a di-          into a fast counterattack, a pattern consistent with common
rect check that the learned policies produce coherent multi-        badminton tactics in which a player withstands pressure and
shot exchanges. Matched rollouts are rendered from frozen           then redirects the rally into the open court.
checkpoints against the same fixed opponent and initial                An illustrative video is available in the project GitHub
Figure 9: Example ShuttleArena rallies rendered as stage-by-stage court snapshots. Each panel shows the active players, shuttle,
outgoing flight path, intended intercept or landing point, and selected recovery target. The examples illustrate how ShuttleArena
couples shot execution, receiver interception, and post-shot recovery across multi-stage exchanges with different terminal out-
comes.
repository at https://github.com/pd2714/RL_badminton.              Collet (2026), which reports approximately exponential ve-
                                                                   locity decay, a velocity-halving distance near 3.35 m, and
  Appendix C: Detailed Training Parameters                         a roughly 0.44 s time-of-flight over 10 m for a 300 km/h
                                                                   smash. For drops and drives, public quantitative trajectory
Table 2 reports the network and PPO settings used for the          datasets are less standardized, so the checks use conservative
analyzed ShuttleArena self-play run. The policy and value          geometry and speed criteria: drops should land close to the
networks use a small two-layer MLP with a factorized hit-          net at low terminal speed, and drives should remain low and
ter branch and a separate masked receiver-interception head,       flat while clearing the net. The simulated examples satisfy
while the optimization settings follow a standard PPO con-         all baseline checks used to generate the figure: the clear/lift
figuration with clipped policy updates, generalized advan-         lands 0.74 m short of the far back line; the smash reaches
tage estimation, entropy regularization, and minibatch train-      10 m in 0.40 s and has speed ratio V (3.35m)/V0 = 0.51;
ing over parallel rollouts. These values are included to make      the drop lands 1.74 m past the net at 6.4 m/s; and the drive
the reported training runs easier to reproduce and to distin-      crosses the net at 1.80 m with maximum height 1.84 m.
guish algorithmic choices such as CRA and opponent-pool               Table 3 reports a simple robustness sweep over the drag
sampling from ordinary PPO hyperparameters.                        coefficients. Both coefficients are scaled together from 0.8
                                                                   to 1.2 times their nominal values while keeping the same
 Hyperparameter                 Value                              launch examples fixed. This is a deliberately strict perturba-
 Hidden layers                  Policy/value MLP [64, 64];         tion because the same policy-scale actions are reused with-
                                factorized hitter heads; sepa-     out retuning shot launches for each drag setting. As ex-
                                rate receiver head                 pected, clear depth is the most sensitive metric, because high
 Activation                     Tanh                               clears use most of the court length. The smash time-to-10
 Learning rate                  3 × 10−4                           m and drop landing depth change smoothly with drag, and
 PPO clip ϵ                     0.2                                the drive remains low across the sweep. The nominal set-
 Discount γ                     0.99                               ting is also physically interpretable: kh = 0.20 gives a hor-
 GAE λ                          0.95                               izontal speed-halving distance ln 2/kh = 3.47 m, close to
 Rollout length                 256 steps/env; 8 envs              the measured 3.35 m scale reported by Collet
 Batch / minibatch              2048 rollout transitions; mini-                                                  p(2026), while
                                batch 256
                                                                   kv = 0.16 gives a vertical terminal speed g/kv = 7.83
 PPO epochs                     10                                 m/s, close to published feather-shuttle terminal-speed val-
 Entropy coefficient            0.002                              ues.
 Value coefficient              0.5
 Optimizer                      Adam                                Appendix E: Evaluation-Time Environment
 Checkpoint cadence             2000 timesteps
 Random seed                    17                                                Robustness
                                                                   The main experiments use one nominal environment setting:
Table 2: Network and PPO hyperparameters for the primary           player speed 5.0 m/s, player acceleration 8.0 m/s2 , racket
analyzed self-play run. Values are from the run configura-         reach 1.6 m, reaction time 0.15 s, horizontal and vertical
tion or the Stable-Baselines3 defaults used when the training      drag coefficients kh = 0.20 and kv = 0.16, and a fast-
script does not override them.                                     reaction miss probability of 0.8 for shuttle flight times below
                                                                   0.1 s. The robustness sweep tests whether the main qualita-
                                                                   tive conclusions persist when these constants are perturbed
                                                                   at evaluation time. The policies remain frozen; only the sim-
  Appendix D: Shuttle Trajectory Validation                        ulator constants used during rollouts are changed. This is a
The main environment combines simplified two-                      conservative test under model mismatch, not a claim that the
dimensional player motion with three-dimensional                   same policy would be optimal after retraining in each per-
shuttle flight under drag-square dynamics. This section            turbed environment.
evaluates whether the chosen shuttle parameters produce               The sweep covers three conclusions from the main text.
badminton-like trajectories for representative shot families.      First, the late main-run policy at 6.0M steps is compared
The validation is limited to the shuttle-flight layer and is not   with the early 3.0M policy. Second, the 6.0M learned re-
intended as a full model of biomechanics or racket contact.        covery policy is compared with an evaluation-time centered-
The simulated trajectories are compared with external              recovery override that keeps the shot policy fixed but re-
reference quantities for high clears/lifts, drops, smashes,        places the recovery choice with the nearest feasible centered
and drives.                                                        target. Third, a CRA-trained checkpoint is compared with a
   Figure 10 compares simulated side-view trajectories to          matched no-CRA checkpoint; because the locally available
shot-specific reference bands. For the clear/lift, the reference   no-CRA lineage has anchors through 3.4M steps, this com-
is the BWF shuttle-speed test: a correct-speed shuttle, hit        parison uses the 3.4M checkpoint from each lineage. Each
with a full underhand stroke from the back boundary line,          cell in Table 4 averages 1000 side-balanced rallies, equiva-
should land 0.53–0.99 m short of the opposite back bound-          lent to five 200-rally evaluation pairs. The reported yes/no
ary line (Badminton World Federation 2026). For the smash,         entry indicates whether the first policy in the comparison
the reference is the measured high-speed-camera analysis of        wins more than half of its rallies; the parenthesized number
Figure 10: Shuttle trajectory validation for four canonical shot families. Each panel shows the side-view ShuttleArena trajectory
under the paper’s drag-square parameters (kh = 0.20, kv = 0.16). Shaded regions indicate external or canonical reference
bands: the BWF correct-speed clear/lift landing window, close-to-net drop landing, Collet’s smash flight-time and speed-decay
range, and a low drive net-crossing corridor. These checks are intended as plausibility validation of the shuttle-flight model, not
as detailed calibration of player biomechanics or racket contact.




                        k scale      kh      kv    Half-dist.    VT    Clear short   Drop land   Smash t10
                            0.8   0.160   0.128         4.33    8.75        -1.69         2.57       0.304
                            0.9   0.180   0.144         3.85    8.25        -0.36         2.13       0.347
                            1.0   0.200   0.160         3.47    7.83         0.74         1.74       0.398
                            1.1   0.220   0.176         3.15    7.47         1.67         1.39       0.459
                            1.2   0.240   0.192         2.89    7.15         2.46         1.08       0.532

Table 3: Drag-robustness sweep for the validation shots. The same four launch examples are reused while scaling both drag
coefficients.
p             “Half-dist.” is the implied horizontal speed-halving distance ln 2/kh ; VT is the implied vertical terminal speed
  g/kv . Clear shortfall is distance short of the far back line; negative values indicate that the fixed clear launch would travel
long under reduced drag.
is the corresponding win rate.                                    far from initialization, with mean Jensen–Shannon diver-
   The sweep preserves all three conclusions across the           gence reaching about 0.48 nats by 6.0M steps. This pattern
tested perturbations. The lower-drag late-versus-early com-       indicates that recovery does not collapse to a single default
parison is the closest cell, with win rate 0.540, suggesting      return-to-center target. The learned policy spreads probabil-
that this conclusion is directionally robust but that its mar-    ity across multiple context-dependent recovery cells while
gin can change under environment mismatch. The learned-           maintaining a distribution that is consistently different from
recovery comparison is more stable in this sweep, remain-         the initial policy.
ing between 0.738 and 0.805 across variants. Removing the            The averages in Figure 11 are across fixed tactical states,
fast-reaction miss mechanism does not reverse the conclu-         not across naturally occurring rally states and not across
sions: the late policy still strongly beats the early policy,     independent training seeds. For shots, each point averages
learned recovery remains better than centered recovery, and       the per-state metric over 27 fixed contact states. For recov-
the CRA-trained checkpoint has the higher rally win rate in       ery, each point averages the per-context metric over 81 fixed
the matched no-CRA comparison. Thus the main qualitative          shot-response contexts, obtained from three recovery-start
claims do not appear to depend on the exact default drag,         slices. The shaded bands are standard errors over these fixed
movement-speed, reaction-time, or fast-miss constants used        states or contexts. Thus the figure should be interpreted as
by the primary run.                                               an aggregate controlled-probe diagnostic: it shows how the
                                                                  learned conditional distributions change when the tactical
  Appendix F: Aggregate Probe Action-Space                        inputs are held fixed.
                 Coverage
                                                                                         References
The representative controlled-contact and recovery panels in      Badminton World Federation. 2026. Laws of Badminton. As
the main text show individual tactical situations. This section   amended and adopted by the BWF, 25 April 2026. Accessed
aggregates the same probe family across many fixed states         1 July 2026.
to characterize systematic changes in the conditional action
distributions. The analysis is computed from cached frozen-       Bansal, T.; Pachocki, J.; Sidor, S.; Sutskever, I.; and Mor-
checkpoint probe rollouts only; no additional training is per-    datch, I. 2018. Emergent Complexity via Multi-Agent Com-
formed.                                                           petition. In International Conference on Learning Represen-
   For the shot probes, each contact state in the controlled-     tations.
contact grid is fixed, and empirical categorical distribu-        Bellemare, M. G.; Naddaf, Y.; Veness, J.; and Bowling, M.
tions are estimated over shot type, landing zone, and the         2013. The Arcade Learning Environment: An Evaluation
joint shot-type–landing-zone choice at each checkpoint. For       Platform for General Agents. Journal of Artificial Intelli-
the recovery probes, a shot and the sampled opponent re-          gence Research, 47: 253–279.
sponse context are fixed, and the empirical distribution over     Berner, C.; Brockman, G.; Chan, B.; et al. 2019. Dota 2 with
recovery-grid cells is estimated. For each fixed state or con-    Large Scale Deep Reinforcement Learning. arXiv preprint
text, the analysis computes the entropy H of the empirical        arXiv:1912.06680.
categorical distribution, its effective support exp(H), and
                                                                  Brockman, G.; Cheung, V.; Pettersson, L.; Schneider, J.;
the Jensen–Shannon divergence from the corresponding 0-
                                                                  Schulman, J.; Tang, J.; and Zaremba, W. 2016. OpenAI
step distribution. Effective support should be read as the ap-
                                                                  Gym. arXiv preprint arXiv:1606.01540.
proximate number of equally used bins: a value near 1 is
nearly deterministic, a value near 2 indicates about two com-     Cohen, C.; Texier, B. D.; Quéré, D.; and Clanet, C. 2015.
parably used choices, and intermediate values indicate one        The Physics of Badminton. New Journal of Physics, 17(6):
dominant mode with secondary alternatives.                        063001.
   Figure 11 summarizes four aggregate statistics. The top-       Collet, E. 2026. Shuttlecock Velocity Decay after Smash and
left panel shows effective support for the joint shot-type–       Slice Shots in Badminton. arXiv preprint arXiv:2601.01412.
landing-zone distribution. It stays close to one or two bins,     Elo, A. E. 1978. The Rating of Chessplayers, Past and
indicating that the shot policy remains locally sparse un-        Present. New York: Arco.
der fixed contact states. The top-right panel shows Jensen–
                                                                  Fan, Z.; Su, R.; Zhang, W.; and Yu, Y. 2019. Hybrid
Shannon divergence from the initial checkpoint for the same
                                                                  Actor-Critic Reinforcement Learning in Parameterized Ac-
joint shot distribution. The nonzero divergence indicates
                                                                  tion Space. In Proceedings of the Twenty-Eighth Inter-
that self-play changes which sparse shot modes are pre-
                                                                  national Joint Conference on Artificial Intelligence, 2279–
ferred, rather than merely increasing random exploration.
                                                                  2285.
At the latest controlled-contact checkpoint, the mean joint
shot–landing Jensen–Shannon divergence is about 0.17 nats,        Foerster, J. N.; Farquhar, G.; Afouras, T.; Nardelli, N.; and
while the mean effective joint support remains near 1.3 bins.     Whiteson, S. 2018. Counterfactual Multi-Agent Policy Gra-
   The bottom-left panel shows effective support over             dients. Proceedings of the AAAI Conference on Artificial
recovery-grid cells. Unlike the shot support, recovery sup-       Intelligence, 32(1).
port grows more clearly, from about 1.69 effective cells at       Herbrich, R.; Minka, T.; and Graepel, T. 2006. TrueSkill:
initialization to about 2.15 cells by 6.0M steps. The bottom-     A Bayesian Skill Rating System. In Advances in Neural
right panel shows that the recovery-grid distribution remains     Information Processing Systems, volume 19.
          Variant                 Change                      Late beats early   Learned beats centered   CRA branch higher
          Default                 Original settings             Yes (0.865)           Yes (0.794)            Yes (0.721)
          Lower drag              kh , kv −20%                  Yes (0.540)           Yes (0.746)            Yes (0.780)
          Higher drag             kh , kv +20%                  Yes (0.781)           Yes (0.763)            Yes (0.860)
          Slower player           Speed −15%                    Yes (0.698)           Yes (0.805)            Yes (0.842)
          Faster player           Speed +15%                    Yes (0.868)           Yes (0.802)            Yes (0.673)
          Longer reaction         Reaction time +50 ms          Yes (0.603)           Yes (0.738)            Yes (0.714)
          No fast-reaction miss   Fast miss probability = 0     Yes (0.963)           Yes (0.754)            Yes (0.786)

Table 4: Evaluation-time environment robustness for the main learned-policy conclusions. Policies are frozen and only the
simulator constants are perturbed during evaluation. A “yes” means the first policy in the comparison exceeds a 0.5 rally win
rate over 1000 side-balanced rallies, equivalent to five 200-rally evaluation pairs.




Figure 11: Aggregate controlled-probe action-space coverage and distribution shift. Shot statistics average over 27 fixed contact
states from the controlled-contact grid; recovery statistics average over 81 fixed shot-response contexts from three recovery-start
slices. Shaded bands show standard error across fixed states or contexts. Effective support is exp(H) for the empirical cate-
gorical distribution, and distribution shift is Jensen–Shannon divergence from the initial checkpoint. The shot policy changes
substantially relative to initialization while remaining locally sparse, whereas recovery expands its effective grid support over
training and remains far from the initial distribution.
Ibh, M.; Graßhof, S.; and Hansen, D. W. 2024. A Stroke of        Schulman, J.; Levine, S.; Abbeel, P.; Jordan, M.; and Moritz,
Genius: Predicting the Next Move in Badminton. In Pro-           P. 2015a. Trust Region Policy Optimization. In Proceedings
ceedings of the IEEE/CVF Conference on Computer Vision           of the 32nd International Conference on Machine Learning,
and Pattern Recognition Workshops, 2820–2829.                    volume 37 of Proceedings of Machine Learning Research,
Jaderberg, M.; Czarnecki, W. M.; Dunning, I.; et al.             1889–1897. PMLR.
2019. Human-Level Performance in 3D Multiplayer Games            Schulman, J.; Moritz, P.; Levine, S.; Jordan, M.; and
with Population-Based Reinforcement Learning. Science,           Abbeel, P. 2015b. High-Dimensional Continuous Control
364(6443): 859–865.                                              Using Generalized Advantage Estimation. arXiv preprint
Jaderberg, M.; Dalibard, V.; Osindero, S.; et al. 2017. Pop-     arXiv:1506.02438.
ulation Based Training of Neural Networks. arXiv preprint
                                                                 Schulman, J.; Wolski, F.; Dhariwal, P.; Radford, A.; and
arXiv:1711.09846.
                                                                 Klimov, O. 2017. Proximal Policy Optimization Algorithms.
Juliani, A.; Khalifa, A.; Berges, V.-P.; Harper, J.; Teng, E.;   arXiv preprint arXiv:1707.06347.
Henry, H.; Crespi, A.; Togelius, J.; and Lange, D. 2019. Ob-
stacle Tower: A Generalization Challenge in Vision, Con-         Silver, D.; Huang, A.; Maddison, C. J.; et al. 2016. Master-
trol, and Planning. In Proceedings of the Twenty-Eighth          ing the Game of Go with Deep Neural Networks and Tree
International Joint Conference on Artificial Intelligence,       Search. Nature, 529(7587): 484–489.
2684–2691.                                                       Silver, D.; Hubert, T.; Schrittwieser, J.; et al. 2018. A Gen-
Konda, V. R.; and Tsitsiklis, J. N. 1999. Actor-Critic Al-       eral Reinforcement Learning Algorithm that Masters Chess,
gorithms. In Advances in Neural Information Processing           Shogi, and Go through Self-Play. Science, 362(6419):
Systems, volume 12, 1008–1014.                                   1140–1144.
Kurach, K.; Raichuk, A.; Stańczyk, P.; et al. 2020. Google      Sutton, R. S.; McAllester, D. A.; Singh, S. P.; and Mansour,
Research Football: A Novel Reinforcement Learning Envi-          Y. 1999. Policy Gradient Methods for Reinforcement Learn-
ronment. Proceedings of the AAAI Conference on Artificial        ing with Function Approximation. In Advances in Neural
Intelligence, 34(04): 4501–4510.                                 Information Processing Systems, volume 12, 1057–1063.
Lanctot, M.; Lockhart, E.; Lespiau, J.-B.; et al. 2019. Open-
                                                                 Tavakoli, A.; Pardo, F.; and Kormushev, P. 2018. Action
Spiel: A Framework for Reinforcement Learning in Games.
                                                                 Branching Architectures for Deep Reinforcement Learning.
arXiv preprint arXiv:1908.09453.
                                                                 Proceedings of the AAAI Conference on Artificial Intelli-
Lanctot, M.; Zambaldi, V.; Gruslys, A.; Lazaridou, A.;           gence, 32(1).
Tuyls, K.; Perolat, J.; Silver, D.; and Graepel, T. 2017. A
Unified Game-Theoretic Approach to Multiagent Reinforce-         Terry, J. K.; Black, B.; Grammel, N.; et al. 2021. Petting-
ment Learning. In Advances in Neural Information Process-        Zoo: Gym for Multi-Agent Reinforcement Learning. Ad-
ing Systems, volume 30.                                          vances in Neural Information Processing Systems Datasets
                                                                 and Benchmarks Track.
Li, A.; Gong, X.; Chen, B.; Lu, Y.; Ji, J.; Wang, Y.; Yang,
Y.; and Li, W. 2026. ShuttleEnv: An Interactive Data-Driven      Tesauro, G. 1995. Temporal Difference Learning and TD-
RL Environment for Badminton Strategy Modeling. arXiv            Gammon. Communications of the ACM, 38(3): 58–68.
preprint arXiv:2603.17324.                                       Todorov, E.; Erez, T.; and Tassa, Y. 2012. MuJoCo: A
Liu, P.; and Wang, J.-H. 2022. MonoTrack: Shuttle Tra-           Physics Engine for Model-Based Control. In IEEE/RSJ In-
jectory Reconstruction from Monocular Badminton Video.           ternational Conference on Intelligent Robots and Systems,
arXiv preprint arXiv:2204.01899.                                 5026–5033. IEEE.
Masson, W.; Ranchod, P.; and Konidaris, G. 2016. Rein-           Vinyals, O.; Babuschkin, I.; Czarnecki, W. M.; et al. 2019.
forcement Learning with Parameterized Actions. Proceed-          Grandmaster Level in StarCraft II Using Multi-Agent Rein-
ings of the AAAI Conference on Artificial Intelligence, 30(1).   forcement Learning. Nature, 575(7782): 350–354.
Mnih, V.; Kavukcuoglu, K.; Silver, D.; et al. 2015. Human-
Level Control through Deep Reinforcement Learning. Na-           Wang, K.-D.; Chen, Y.-T.; Lin, Y.-H.; Wang, W.-Y.; and
ture, 518(7540): 529–533.                                        Peng, W.-C. 2024. The CoachAI Badminton Environment:
                                                                 Bridging the Gap between a Reinforcement Learning Envi-
Nokihara, Y.; Hachiuma, R.; Hori, R.; and Saito, H. 2023.
                                                                 ronment and Real-World Badminton Games. Proceedings
Future Prediction of Shuttlecock Trajectory in Badminton
                                                                 of the AAAI Conference on Artificial Intelligence, 38(21):
Using Player’s Information. Journal of Imaging, 9(5): 99.
                                                                 23844–23846.
Peng, W.-C.; Wang, K.-D.; Chien, Y.-C.; Xie, B.-Z.; Chen,
Y.-A.; Tsai, C.-S.; Doong, S.-J.; and Hung, J.-C. 2025.          Wang, W.-Y.; Chan, T.-F.; Peng, W.-C.; Yang, H.-K.; Wang,
CoachAI+ Badminton Environment: Realistic Badminton              C.-C.; and Fan, Y.-C. 2022a. How Is the Stroke? Inferring
Game Simulator for Enhancing Player Performance. MIT             Shot Influence in Badminton Matches via Long Short-Term
Sloan Sports Analytics Conference Research Paper.                Dependencies. ACM Transactions on Intelligent Systems
Raffin, A.; Hill, A.; Gleave, A.; Kanervisto, A.; Ernestus,      and Technology, 14(1): 1–22.
M.; and Dormann, N. 2021. Stable-Baselines3: Reliable Re-        Wang, W.-Y.; Du, W.-W.; and Peng, W.-C. 2023. Shuttle-
inforcement Learning Implementations. Journal of Machine         Set22: Benchmarking Stroke Forecasting with Stroke-Level
Learning Research, 22(268): 1–8.                                 Badminton Dataset. CoRR, abs/2306.15664.
Wang, W.-Y.; Huang, Y.-C.; Ik, T.-U.; and Peng, W.-C.
2023. ShuttleSet: A Human-Annotated Stroke-Level Sin-
gles Dataset for Badminton Tactical Analysis. In Proceed-
ings of the 29th ACM SIGKDD Conference on Knowledge
Discovery and Data Mining, 5126–5136.
Wang, W.-Y.; Shuai, H.-H.; Chang, K.-S.; and Peng, W.-C.
2022b. ShuttleNet: Position-Aware Fusion of Rally Progress
and Player Styles for Stroke Forecasting in Badminton. Pro-
ceedings of the AAAI Conference on Artificial Intelligence,
36(4): 4219–4227.
