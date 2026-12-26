<!-- source: library/preprints/arXiv/2026/2026 - Chess on Ice Curling Tactical Decision-Making via Backward Induction and Deep Reinforcement Learning - Oberlin et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.02379 -->
<!-- authors: Patrick Oberlin, Matteo Cederle, Aren Karapetyan, Saverio Bolognani, Gian Antonio Susto, Florian Dörfler -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Chess on Ice: Curling Tactical Decision-Making via Backward Induction and Deep Reinforcement Learning

                                        PRE-PRINT UNDER REVIEW                                                                                                                                                         1




                                               Chess on Ice: Curling Tactical Decision-Making via Backward
                                                                  Induction and Deep Reinforcement Learning
                                                Patrick Oberlin, Student Member, IEEE, Matteo Cederle, Graduate Student Member, IEEE, Aren
                                         Karapetyan, Member, IEEE, Saverio Bolognani, Member, IEEE, Gian Antonio Susto, Senior Member, IEEE, and
                                                                           Florian Dörfler, Senior Member, IEEE



                                           Abstract—Curling is often referred to as “Chess on Ice”,
                                        owing to the tactical complexity of its decision-making process.                                      Athlete-in-the-loop training
                                                                                                                       The athlete plans their move.   The athlete plays their move.     The outcome is measured.
                                        Yet unlike chess, curling remains largely underexplored from a
                                        machine learning perspective, with prior work confined mainly
                                        to statistical approaches. We propose a reinforcement learning
                                        framework capable of quantitatively evaluating and comparing
                                        tactical options in curling. The game poses several modeling
                                        challenges: continuous state and action spaces, stochastic action
                                        outcomes reflecting player skill variability, and state transitions
                                                                                                                         The AI move is executed.        The AI move is simulated.     Adversarial move is computed.
                                        that are highly sensitive to small perturbations in the executed
                                        action. To address them, we employ the Deep Deterministic
arXiv:2608.02379v1 [cs.AI] 3 Aug 2026




                                        Policy Gradient actor-critic algorithm, adapted to exploit the
                                        finite-horizon structure of the game. Our experiments show
                                        that effective curling strategies can be acquired in a fully self-
                                        supervised manner, without any human-annotated data: on a
                                        reduced four-rock variant, the learned agent matches a hand-
                                        crafted expert heuristic in a regime where that heuristic is close
                                        to optimal, a parity we quantify against the intrinsic hammer                                           In-game decision support
                                        advantage of the variant. Beyond the resulting policy, the learned              The rink state is measured.    Strategic moves are computed.    The AI moves are displayed.
                                        critic provides a dense value estimate over the entire continuous
                                        action space, enabling the quantitative comparison of tactical
                                        alternatives for applications such as post-game performance
                                        analysis and decision support during athlete preparation.
                                           Index Terms—Curling, Game Strategy Optimization, Rein-
                                        forcement Learning, Learning in Games, Artificial Intelligence.                                The other team responds.     The athlete selects and plays a move.




                                                                I. I NTRODUCTION
                                               Ames, with their well-defined objectives and reward
                                        G      structures, serve as a natural testbed for reinforcement
                                        learning (RL) algorithms [1]–[4]. While the history of RL in
                                                                                                                   Fig. 1. Schematic depiction of possible applications for the proposed tool.
                                        games dates back to the 1950-s with the game of checkers [5],
                                        and spans several decades with multiple prominent applica-
                                        tions, such as backgammon [6], blackjack [7] and chess [8], it
                                        is the AlphaGo algorithm [9] that marked a true breakthrough,              broadly [11], [12] have further pushed RL to new frontiers,
                                        achieving remarkable results for the game of Go and chess                  with methods now being applied to physical agents and driving
                                        through a combination of tree-search and Deep Q-Learning                   growing interest in physical AI [13]. This setting comes with a
                                        methods. While initially restricted to discrete state and action           number of additional challenges that are not present in classi-
                                        spaces and deterministic transitions due to the nature of the              cal game-theoretic RL formulations with discrete state-action
                                        games, these methods have since been extended to continuous                spaces; examples include learning-based methods for real-
                                        settings, with video games [2], [3], [10] taking the center                world billiards [14], [15], table tennis [16], [17], badminton
                                        stage. Furthermore, recent advances in large language models,              [18], [19], robot soccer [20], and what is oftentimes referred
                                        computer vision, robotics, and artificial intelligence (AI) more           to as chess on ice: curling. Curling has been approached both
                                                                                                                   from a physical-execution standpoint, e.g., through a robotic
                                           Patrick Oberlin, Saverio Bolognani, and Florian Dörfler are with the   system achieving human-level performance against elite ath-
                                        Automatic Control Laboratory, ETH Zurich, Switzerland.
                                           Aren Karapetyan is with Belimo Automation AG, Hinwil, Switzerland.      letes [21], and from a tactical decision-making standpoint
                                           Matteo Cederle and Gian Antonio Susto are with the Department of        [22]–[24]. In this paper, we focus on the latter (whose rules
                                        Information Engineering, University of Padova, Italy.                      are briefly summarized in the colored box, and available at
                                           This work was supported by NCCR Automation, grant agreement
                                        51NF40 225155 from the Swiss National Science Foundation, and by the       [25]) and study how existing RL methods can leverage the
                                        Ing. Aldo Gini Foundation.                                                 particular structure of the game to overcome at least some of

PRE-PRINT UNDER REVIEW                                                                                                               2




    The Game of Curling                                             more general RL problem. To address the scalability of such
                                                                    methods, function approximations, often with deep neural
    Curling is a team sport played on ice, where two teams          networks, have been incorporated into value-based methods,
    of four players take turns sliding heavy granite rocks          such as the Deep Q-Networks (DQN) [2], though these re-
    towards concentric circles, collectively known as the           main inherently restricted to discrete actions. Policy gradi-
    house. The objective is to place one’s rocks closer to          ent methods [31]–[33] overcome this limitation by directly
    the center of the house, also called the button, than the       optimizing parameterized policies via gradient ascent in the
    opponent’s best rock.                                           policy space, providing a natural framework for continuous
    A full game of curling typically consists of eight or           control. Actor–critic algorithms [34] unify value-based and
    ten rounds, or ends. During each end, both teams                policy-based paradigms by coupling a learned value function
    alternately deliver eight rocks to the house, resulting         with a parameterized policy, improving variance properties and
    in a total of sixteen rocks played. Only after these            sample efficiency. Within this framework, deterministic policy
    sixteen rocks have been played, the score is counted as         gradient methods [35] exploit the structure of continuous
    follows. The team whose rock is closest to the button           action spaces by replacing stochastic policies with deter-
    scores a point for every rock that is in the house and          ministic ones, achieving a more efficient gradient estimate.
    closer to the button than the best rock of the opposing         Deep Deterministic Policy Gradient (DDPG) [36] extends this
    team. The other team scores 0 points. It is possible            idea using deep neural network approximators and off-policy
    (sometimes desired) that no rocks remain in the house.          learning, making it particularly suitable for high-dimensional,
    In this case, both teams score 0 points (blank end).            continuous control problems such as curling, where precise
    Throwing the last rock is an advantage as it allows             actuation is essential due to the nature of the game (see [37]
    to place the rocks favorably right before the score is          for a recent systematic review of DDPG-based methods).
    evaluated. This right is called hammer. If the team with           The characteristics of the game of curling outlined above,
    hammer scores, it loses this right for the following end.       combined with the demands they place on sequential decision-
    In case of a blank end or if the team without hammer            making under uncertainty, make it a compelling and rigorous
    scored, the hammer stays with the same team.                    benchmark for reinforcement learning research. In this work,
                                                                    we formalize curling within the classical RL framework and
                                                                    demonstrate that, with careful problem design, an actor-critic
                                                                    method can learn tactically meaningful policies from simu-
                                                                    lation alone, without recourse to human gameplay data. In
its associated challenges and learn tactically meaningful play      particular, we leverage the finite horizon nature of the game
from self-play alone. Crucially, unlike prior works [22]–[24],      and apply backward induction to reduce the computational
which rely on real gameplay datasets for training, our approach     complexity. We then solve each stage of the DDPG [36]
learns entirely from scratch without any pre-collected data.        algorithm to learn both a policy (actor) and a Q-function
   The reason why curling is often compared to chess is             (critic); this stage-wise decomposition is related to, though
its emphasis on planning, positioning, and anticipating the         distinct from, other recent adaptations of DDPG to episodic
opponent’s moves. Crucially, however, unlike chess, in curling      and finite-horizon settings, e.g., via terminal-value regulariza-
the states and actions are continuous, the transition function is   tion [38] or dedicated exploration and replay strategies for
non-deterministic, and the game ends after a fixed number of        sparse, terminal rewards [39]. By training the last stage first,
shots, and only then is the score evaluated. This allows tactical   we use it to evaluate the resulting state of the previous stage
planning in the game to unfold over multiple shots, with early      without simulating all future stages. To generate samples to
rocks deliberately placed as guards. These do not contribute        learn from, we use an adapted version of the Python-based
directly to scoring; instead, they protect later scoring attempts   simulation of curling developed by Michael Brunner [40].
by obstructing direct paths for takeout. This layered tactical         A distinctive feature of the resulting framework is that the
structure introduces additional depth, as players must rea-         learned critic assigns a value to every action available in
son about multiple future interactions under uncertainty. The       a given rink configuration, which is precisely the primitive
interplay between offensive play (e.g., placing rocks as or         required to compare tactical alternatives rather than merely
behind guards) and defensive responses (e.g., clearing guards)      to select one. Building on this capability, we envision the
requires teams to continuously update their strategy based on       proposed module being deployed in the three operational
the evolving layout of rocks and their risk tolerance.              modes illustrated in Figure 1. We stress that these describe
   Reinforcement learning addresses sequential decision-            intended applications of the framework, and delineate the
making problems typically formalized as Markov decision             scope of the tool we aim to build, rather than functionality
processes (MDPs), where the objective is to learn a policy          evaluated in the present paper, whose experimental scope is
that maximizes the expected cumulative reward [26], [27].           confined to simulation:
Classical approaches, such as dynamic programming [28] or              • Tactical training – The athlete competes against an AI-
temporal-difference methods including Q-learning [26], [29],              controlled opponent, alternately selecting tactical actions.
establish convergence guarantees in tabular settings but assume           The physical execution of the actions is simulated and is
discrete state–action spaces with a notable exception of the              not coupled to human motor performance. This mode is
linear quadratic regulator [30], that is a special case of the            aimed at developing tactical awareness across a variety of

PRE-PRINT UNDER REVIEW                                                                                                             3



    game situations. The AI is used both to suggest actions         from discovering truly optimal actions. We aim to overcome
    to the athlete and to generate the opponent’s responses.        this limitation in this work.
  • Athlete-in-the-loop training – On a real rink, the athlete         A concurrent work by Son et al. [43] independently pro-
    selects and physically executes tactical actions, thereby       poses a unified reinforcement learning framework for curling,
    jointly training tactical decision-making and technical ex-     formulating a single end as an episodic MDP and training a
    ecution. The outcome of each action is acquired through         policy via Soft Actor-Critic within a two-phase curriculum,
    sensing. The AI simulates the opposing team’s response,         using a self-play mechanism to train entirely within a custom
    which is then physically realized on the rink (e.g., by         simulator; the resulting agent’s shot patterns are subsequently
    repositioning rocks), thus closing the feedback loop be-        compared against real elite match records to assess their
    tween AI decision-making and physical execution. See            alignment with human play. Our work differs primarily in
    the upper panel of Figure 1.                                    the underlying algorithm: we adopt a deterministic actor-critic
  • In-game decision support – The AI system observes               method (DDPG) explicitly restructured to exploit the finite-
    the current state of the rink and provides recommended          horizon nature of curling via backward induction, solving each
    actions (or a ranked set of candidate actions) to the           stage of the game separately rather than optimizing the policy
    athlete. The athlete executes the selected action, after        end-to-end.
    which the opposing team responds with its own move.                After formulating the problem in Section II, we introduce
    See the lower panel of Figure 1.                                our RL methodology in detail in Section III. In Section IV,
                                                                    we show that the critic successfully approximates the gen-
   Interestingly, curling remains comparatively underexplored       eral shape of the Q-function, providing a solid foundation
from a tactical perspective. Most existing studies adopt either     for training effective policies. Our proposed method is then
a statistical approach, focusing on shot outcomes or player         evaluated on a simplified game variant against a heuristic
tendencies in isolation, or a strategic perspective, analyzing      baseline that encodes expert curling knowledge, and is shown
decisions at an end-to-end level. In contrast, relatively few       to match its performance despite being trained without any
models address the tactical decision-making processes that          domain knowledge or human-annotated data, demonstrating
govern the implementation of higher-level strategies. Further-      that meaningful curling tactics can be acquired in a fully self-
more, recent rule changes introduced in 2018 and 2023—most          supervised manner. Finally, Section V concludes the paper
notably the five-rock free guard zone—have rendered much            with a discussion of the key takeaways and an outlook on
of the earlier literature obsolete, thereby reinforcing the need    promising directions for future work.
for updated and systematic analyses. Most curling-related
literature focuses on statistical models for end-to-end strategy,       II. P ROBLEM FORMULATION AND PRELIMINARIES
particularly regarding whether blanking or scoring a single         A. Game-theoretic modeling of Curling
point in certain ends is preferred [22], [23]. Closer to our
approach, [24] propose a deep RL framework that combines               We formulate the game of curling as a two-player turn-based
kernel-regression Monte Carlo tree search with self-play re-        stochastic game, allowing us to leverage the advancements in
inforcement learning to handle the continuous action space          reinforcement learning and game theory to derive the optimal
of simulated curling, winning an international digital curling      or close-to-optimal policy in this setting. The stochasticity
competition; unlike our work, however, their method targets         stems from the imperfect execution of actions. In this section
individual shot execution rather than full tactical planning        we define the elements of this game and motivate their choice.
over an entire end, and does not exploit the finite-horizon            The game is abstracted on a turn-by-turn basis; that is, we
structure of the game. In [41], Wyss analyzed openings (the         measure the state of the game only after all rocks have come
first five rocks of an end) and how they are influenced by          to rest, thus ignoring the intra-shot sliding dynamics.
the score difference. In [40], different approaches for tactical       The state of the game sk ∈ S at stage k is defined as:
decision making are developed and compared. Similarly, [42]                               sk = (d, e, h, k, p⃗),
address the related problem of hammer-shot selection under a
continuous, stochastic action space via Delaunay triangulation,     where:
reporting performance exceeding that of Olympic-level curlers,       d ∈ Z is the score difference between the two teams. Since
though again restricted to isolated shot decisions rather than          only the relative score matters within a tournament or
full end-to-end tactical planning. Most of these approaches             game, the absolute score is irrelevant.
rely, however, on supervised learning techniques using expert         e ∈ N is the current end of the game.
evaluations to train, with [24] as a notable exception, relying      h ∈ {0, 1} denotes the team holding the hammer in the
instead on self-play reinforcement learning. Additionally, the          ongoing end. Conversely, h̄ = 1 − h denotes the team
continuous action space of curling was simplified to a softmax          going first.
output layer consisting of 305 possible calls. As pointed out        k ∈ {0, . . . , N } is the index of the next shot in the end,
in [40], this discretization is not sufficient when compared to         where k = N corresponds to the terminal state at which
a continuous decision-making entity, such as human players.             the score is evaluated. In classical curling, N = 16, while
Especially for a large number of rocks, there can be more than          other variants exist, such as mixed doubles with N = 10.
305 possible calls. Restricting the action space to a fixed set      p⃗ is the set of rocks currently in play, with |⃗p| ≤ N . Each
of predefined calls introduces bias and may prevent the agent           element is a triple (t, x, y), where t ∈ {0, 1} is a team

PRE-PRINT UNDER REVIEW                                                                                                                                           4




                                                                                                                                      ξmax


                                                                                                                                      ξ

                                                                                 τ
                                                                HOG LINE                   HOG LINE                             TEE LINE     BACK LINE


Fig. 2. Visualization of the action space of the game: τ is the hot-to-hog time; ξ ∈ [−ξmax , ξmax ] is the coordinate of the aiming point.



      indicator and (x, y) ∈ R2 are the spatial coordinates of                  capturing the variable precision observed even among top-level
      the rock.                                                                 players. The resulting noise at stage k is denoted as:
                                                                                                               Σ(ak ) = diag στ2 , σξ2 (ak ) ,
                                                                                                                                           
   The state is assumed to be fully observable at all times, in-                    wk ∼ N 0, Σ(ak ) ,
cluding in situations where it is not discernible by eye whether
                                                                                with all samples drawn independently across stages. The
a rock touches the house or centerline, which determines its
                                                                                chosen noise model corresponds to the precision of an average
protection status under the free guard and no-tick zones. In
                                                                                high-level player.
such cases, if the teams cannot agree, the rock’s status is
                                                                                   Notice that we have not modeled sweeping. This is barely
determined by an umpire.
                                                                                restrictive: sweeping is mainly an aid to correct small impre-
   The action taken by a player at stage k is denoted as ak ∈ A
                                                                                cisions in the initial speed and direction and to compensate
and defined as the tuple:
                                                                                for ice conditions. Therefore, sweeping can be accounted for
                                                                                in the overall precision of a player.
 ak = (τ, ξ, ω) ∈ A ⊆ R[t1 ,t2 ] × R[−ξmax ,ξmax ] × {cw, ccw},
                                                                                   As is standard in finite-horizon games [1], the intermediate
                                                                                stage rewards are set to zero:
where:
  τ ∈ [t1 , t2 ] is the time it takes the rock to travel between the                                   R(sk , ak ) = 0,          ∀ k < N,                      (1)
    two hoglines, which is the standard way to measure rock                     while the terminal reward is defined as:
    speed in curling as it is unaffected by sweeping and robust
                                                                                                              R(sN ) = score(sN ),                             (2)
    to measurement imprecision1 . Here, t1 is the minimum
    time corresponding to the fastest physically deliverable                    where score(·) evaluates the final rock configuration once all
    rock, and t2 is the maximum time such that the rock still                   N rocks have been delivered. By symmetry of the game,
    crosses the far hogline and remains in play.                                score(sN ) returns a positive value if the hammer team scores,
  ξ ∈ [−ξmax , ξmax ] is the x-coordinate of the aiming point,                  and a negative value if the non-hammer team scores.
    fixed at the teeline for consistency. The quantity ξmax                        Having defined the states, actions, and rewards in the
    denotes the maximum meaningful lateral offset at which                      context of curling, we are ready to formulate the policy
    a rock can be played, corresponding to the line from the                    optimization problem. The goal of team h is to find a policy
    hack passing through the corner of the playing area, as                     µh (·) that maximizes the expected cumulative reward, while
    illustrated in Figure 2.                                                    team h̄ seeks a policy µh̄ (·) that minimizes the same quantity.
  ω ∈ {cw, ccw} is the direction of the rock’s rotation about                   Defining the state transition kernel as:
    the vertical axis (clockwise or counterclockwise). This
                                                                                                           P (sk+1 | sk , ak , wk (ak )),
    rotation causes the rock to deviate laterally from a straight
    path as it travels, an effect known as curl, from which                     we can formulate the problem as follows. Find:
    the sport takes its name. The magnitude of the angular                                                 "N
                                                                                                            X
                                                                                                                                          #
    velocity is known to have negligible influence on the                            ∗
                                                                                   µh = arg max min Ewk         R(sk , ak ) s0 , µh , µh̄
                                                                                                      µh     µh̄
    trajectory and is therefore not actively varied by players;                                                          k=0
    only its sign is relevant.                                                                                         "N                                  #
                                                                                                                        X
   The action selected by the policy will be referred to as a call,                  µ∗h̄ = arg min max Ewk                    R(sk , ak ) s0 , µh , µh̄
                                                                                                µ    µ        h
representing the intended action prior to any noise. In practice,                                     h̄
                                                                                                                         k=0
the executed action deviates from the call due to player skill                  subject to:
and rink conditions. To model this imprecision, we add zero-
mean Gaussian noise to the initial speed and lateral direction of                    sk+1 ∼ P (sk+1 | sk , ak , wk (ak )), k = 0, . . . , N −1
the rock. The corresponding standard deviations στ and σξ (ak )                           
are modeled as a Gaussian Mixture Model following [40],                                   µh (sk ) if k ∈ Th ,
                                                                                          
                                                                                     ak = µh̄ (sk ) if k ∈ Th̄ ,
                                                                                          
                                                                                            ∅        if k = N,
                                                                                          
  1 Players are allowed to use a stopwatch on the ice for this purpose.

PRE-PRINT UNDER REVIEW                                                                                                             5



where the expectation is taken over the stochastic state tran-      by substituting the already-computed optimal policy at the
sitions induced by the action noise wk (ak ), N is the total        previous stage:
number of throws per end, and Th , Th̄ denote the index sets of                                                        
                                                                          Q(sN −2 , aN −2 ) = EwN −2 Q sN −1 , µ(sN −1 ) , (7)
throwing turns belonging to team h and team h̄, respectively.
This formulation casts the problem as a two-player zero-sum         and the optimal policy at stage N − 2 follows analogously:
stochastic game over a finite horizon. Due to the continuous
state and action spaces and the sensitivity of state transitions                  µ(sN −2 ) = arg max Q(sN −2 , a).              (8)
                                                                                                 a∈A
to small perturbations in the executed action, an exact solution
                                                                    This procedure generalizes recursively to all stages k ∈
is intractable, and we therefore resort to deep reinforcement
                                                                    {0, . . . , N − 1}:
learning to approximate the optimal policies.                                                                       
                                                                                  Q(sk , ak ) = Ewk Q sk+1 , µ(sk+1 ) ,
B. Reinforcement Learning Concepts                                                                                        (9)
                                                                                      µ(sk ) = arg max Q(sk , a),
                                                                                               a∈A
   Reinforcement learning (RL) [26] provides a framework
for learning decision-making strategies through interaction,        where sk+1 ∼ P (sk+1 | sk , ak , wk (ak )), and Q(sN , aN ) =
and extends naturally to competitive multi-agent settings. As       R(sN ). We note that neither of these equations admits a
formalized above, our problem is a two-player turn-based            closed-form solution, as the state transition distribution cap-
stochastic game, described by the tuple (S, A, P, r1 , r2 ), in     tures both complex rock collision dynamics and stochastic
which only one player acts at each step k according to its          action noise. Furthermore, the action-value function Q is
policy πi , while the other observes the state, and the rewards     not restricted to any specific functional form (e.g., linear or
satisfy r1 = −r2 . Both agents are trained simultaneously via       convex), which renders the arg max operation in Equation (9)
self-play [44]: each player learns its policy by interacting with   analytically intractable in general. Consequently, we adopt a
copies of itself, allowing strategies to co-evolve and adapt to     deep reinforcement learning approach to approximate both Q
the opponent’s behavior. For continuous action spaces, Deep         and µ at each stage through repeated interaction with the
Deterministic Policy Gradient (DDPG) [36] employs an actor–         environment.
critic architecture [45], where each agent learns a deterministic
policy µθi : S → A together with a critic estimating Qµi (s, a),    B. Training with Reinforcement Learning
and where experience replay and target networks are used to            As mentioned above, we adopt a deep reinforcement learn-
stabilize training.                                                 ing approach to tackle the optimization problem in Equation
                                                                    (9). Specifically, we implement the state-of-the-art DDPG al-
III. L EVERAGING BACKWARD I NDUCTION AND D EEP RL                   gorithm, adapted for our two-player zero-sum game, adopting
          FOR C URLING S TRATEGY L EARNING                          self-play [44], and training a separate agent for each stage.
A. Backward Induction                                                  DDPG is particularly well suited in our setting for several
                                                                    reasons. First, it naturally accommodates continuous action
   Since N < ∞ and, more specifically, fixed and small,
                                                                    spaces and benefits from the dense learning signal provided
we can exploit the finite-horizon structure of the game via
                                                                    by the critic, enabling stable and efficient policy updates.
backward induction. At the terminal state sN (i.e., after the
                                                                    Second, given its model-free nature, it eliminates the need
last rock has been played and all rocks have come to rest), no
                                                                    to explicitly model or invert the state transition dynamics—an
further actions are possible, i.e., aN = ∅, and the action value
                                                                    intractable task in our environment due to its complexity and
function reduces to:
                                                                    stochasticity. Additionally, it is worth motivating this choice
                     Q(sN , aN ) = R(sN ),                   (3)    explicitly against the stochastic actor-critic methods that are
                                                                    more commonly adopted in continuous control, and that have
where R(sN ) is the terminal reward defined in Equation (2).        recently been applied to curling in concurrent work [43].
Moving one step backward, the action-value function at stage        Algorithms such as Soft Actor-Critic maximize an entropy-
N − 1 is given by the Bellman operator [46]:                        regularized objective, deliberately maintaining a stochastic
                                                                    policy in order to improve exploration and robustness. In our
                                                         
 Q(sN −1 , aN −1 ) = R(sN −1 , aN −1 ) +EwN −1 Q(sN , aN ) .
                     |     {z       }                               setting this is a mismatch on two counts. First, the environment
                             =0
                                                          (4)       already injects substantial stochasticity through the execution
Since no intermediate reward is assigned when playing a rock,       noise wk , so that the mapping from a call to an outcome is
the first term vanishes and Equation (4) simplifies to:             far from deterministic; additional policy entropy is therefore
                                                                  largely redundant, and it biases the learned policy away from
             Q(sN −1 , aN −1 ) = EwN −1 Q(sN , aN ) .     (5)       the single action that an athlete should in fact be advised to
The optimal policy for the last rock is then obtained as:           attempt. Second, and more fundamentally, backward induction
                                                                    requires evaluating each stage at the specific action prescribed
              µ(sN −1 ) = arg max Q(sN −1 , a).              (6)    by the already-solved subsequent stage, as in Equation (9).
                             a∈A
                                                                    A deterministic policy µ(sk+1 ) makes this substitution exact,
Having solved the last stage, we can proceed backward to stage      whereas an entropy-regularized policy would require marginal-
N − 2. The corresponding action-value function is obtained          izing over the action distribution at every stage, reintroducing

PRE-PRINT UNDER REVIEW                                                                                                                        6



                                                                              Algorithm 1 Full-Game Training
                                                                              Require:
                                                                                actork , critick , ← Pre-trained actor and critic networks for
                                                                                each stage k
                                                                                Bk ← Empty memory buffer for each stage k
                                                                                {Mk }k=0,...,N −2 ← # of training iterations for each stage
                                                                                 2
                                                                                σexpl ← Exploration noise variance

                                                                                for start stage k0 = N − 2 to 0 do
                                                                                    i=0
                                                                                    while i ≤ Mk0 do
                                                                                        j ← k0
                                                                                        sj ← random position for stage k0
Fig. 3. Distribution of the rocks’ starting positions. The rocks have a 55%
chance to be in the house, 15% to be a center guard, 10% to be a corner                 repeat
                                                                                                                           2
guard, and a 20% chance to be placed uniformly in the playing area.                         aj ← actorj (sj ) + N (0, σexpl  )
                                                                                            Take action aj in the environment
                                                                                            Move to sj+1 ∼ P and observe rj
precisely the nested expectations that the backward decom-                                  Add (sj , aj , sj+1 , rj ) to Bj
position is designed to eliminate. A similar argument applies                               j =j+1
to twin-critic variants such as TD3: the terminal-only reward                               i=i+1
structure bounds the return within [−N/2, N/2], which limits                            until j = N
the scope for the value overestimation that those methods are                           for stage k ′ = k0 to N − 1 do
designed to correct.                                                                        Update actork′ , critick′ using buffer Bk′
   The overall training process is split into two phases: pre-                              and the DDPG algorithm [36]
training and fine-tuning. During pre-training, we randomly                              end for
sample at each iteration a state of the game2 with a suitable                       end while
generation strategy. Specifically, the rock positions are selected              end for
according to the distribution depicted in Figure 3, which has
been inspired from [40], and adapted here to create more
realistic scenarios for training, by mainly favoring positions in             method considered for comparison, and finally reports and
the house, close to the button, and center guards, preventing                 discusses the obtained results.
easy access to rocks close to the button.
   After this initial pre-training phase, the reinforcement learn-
ing agents are fine-tuned on more realistic game scenarios,                   A. Simulation setup
generated by the policies of the earlier stages. In particular,                  The results presented in this section have been obtained by
we generate random positions for the second-to-last stage,                    considering a reduced version of the curling game, mainly to
then take an action according to the corresponding policy,                    lighten the computational load required. In particular, we have
and use the resulting position to train the last stage. After                 considered a 4-rock variant of the game, meaning that each
several samples are generated in this way, and the agents                     team plays two rocks in a single end. The agents were trained
have been trained on the last two stages, we move on to                       on 1 million of transitions for each stage, including the fine-
stage N − 3, and the process continues iteratively: random                    tuning phase, where all stages were trained together. For our
positions for this stage are generated and the game is played                 experiments, we employed the simulator developed in [40].
until the end is over. The main advantage of this phase is that                  Both the actor and the critic are parameterized as neural
the networks are exposed to situations that are more realistic                networks with two hidden layers of equal width and ReLU
than those produced by purely random generation, as they                      activations. The proposed architecture assigns a dedicated
emerge from previously learned policies. Moreover, gradually                  DDPG agent to each game stage, with a hidden layer size
extending the game horizon improves the performance of later                  of 256 neurons. To assess the impact of model capacity and
stages, whose learned policies and value estimates are then                   architectural choices, we conduct an ablation study considering
used to train earlier stages. The full-game training (fine-tuning)            two additional hidden layer sizes — 64 and 128 neurons —
is summarized in Algorithm 1.                                                 as well as a simplified variant in which a single DDPG agent
                                                                              is shared across all stages, serving as a lightweight alternative
                  IV. E XPERIMENTAL RESULTS                                   to the full per-stage architecture. All configurations are then
                                                                              benchmarked against an expert heuristic baseline, formally
  This section presents the experimental evaluation of the
                                                                              defined in Algorithm 2. The baseline selects at each stage
proposed approach. It first describes the simulation setup
                                                                              the action that maximizes the immediate scoring outcome,
used to conduct the experiments, then introduces the baseline
                                                                              without any lookahead into future stages, and is therefore
  2 Positions with a randomly selected number of rocks for each team within   myopic by construction. While this makes it clearly suboptimal
the maximum possible number at the current stage.                             in the general case, it is a deliberately demanding point of

PRE-PRINT UNDER REVIEW                                                                                                                                      7




Fig. 4. Learned actor policy for the 4-rock minigame, in a configuration
offering an unobstructed path to the house. The game is tied in the last end,
with team red delivering the last rock and the blue shot rock lying at the
center of the house. The dashed red line indicates the trajectory of the action
selected by the policy, a direct takeout on the shot rock.

                                                                                  Fig. 5. Critic’s Q-function evaluation for the game state in Figure 4. Each
                                                                                  pixel represents the expected score for the corresponding action. The two
comparison in our simplified setting, where each team plays                       subplots correspond to clockwise (left) and counter-clockwise (right) handle
only two rocks per end. With so few shots available, the                          orientations. Red regions indicate takeout actions on the blue shot rock at
                                                                                  house center, while color intensity reflects expected score magnitude.
margin for long-term tactical planning is limited, and a well-
executed immediate scoring strategy already captures most
of the available tactical depth. The baseline should therefore                       1) Scenario evaluation 1: Figure 5 presents the critic’s
not be understood as a naive competitor, but as a compact                         evaluation of the game state shown in Figure 4, where the
encoding of expert curling knowledge that is close to optimal                     final rock of the game is about to be played by team red. The
at this horizon — a point we quantify below.                                      action space is discretized into pixels, with each pixel’s value
                                                                                  representing the corresponding Q-function estimate. The color
Algorithm 2 Expert heuristic baseline                                             scale indicates expected scoring outcomes: red (blue) denotes
  if own rock is in the best position then                                        actions favoring team red (blue), with color intensity reflecting
      Draw as close to it as possible                                             the magnitude of the expected score.
  else if opponent’s rock is in the best position then                               The critic visualization comprises two subplots, correspond-
      Hit that rock                                                               ing to the binary handle parameter ω ∈ {cw, ccw}. The
  else                                 ▷ No rock in the house                     left subplot displays Q-values for clockwise handles, which
      Draw to the button                                                          induce rightward trajectory deviation (relative to the velocity
  end if                                                                          vector). The right subplot shows counter-clockwise handle
                                                                                  values, which produce leftward deviation.
   Before evaluating the learned policies, it is instructive to                      The horizontal axis represents the directional component of
quantify how much room for improvement this simplified                            the action, while the vertical axis denotes hog-to-hog time.
variant actually leaves. To this end, we let the heuristic                        Hog-to-hog time spans the interval [6, 20.1] seconds, where
baseline play against itself over 100 simulated ends: the team                    6s represents the physical limit for elite player delivery speed
holding the hammer won 97% of them. In the 4-rock game,                           and 20.1s denotes the minimum speed required for a rock
the last-rock advantage is therefore close to decisive on its                     to remain in play after crossing the hogline. Consequently,
own, and win rates of approximately 97% with hammer and                           actions positioned higher in the plot correspond to faster
3% without constitute an effective ceiling against which any                      deliveries. The dashed green contour delineates actions that
policy must be measured. We report this reference alongside                       place the rock within or touching the house boundary (the min-
our results in Table I, and we return to its implications when                    imum requirement for scoring eligibility), assuming perfect
discussing them.                                                                  execution without noise. The dashed red trajectory in Figure
                                                                                  4 shows the intended path for a rock delivered at the policy’s
                                                                                  selected action, though action noise applied during execution
B. Results and discussion                                                         may cause deviation from this nominal trajectory.
    Performance is assessed through two complementary ap-                            Moreover, the two red regions in Figure 5 correspond to
proaches. First, the learned Q-function and policy are analyzed                   takeout actions on the shot rock. Their asymmetric shape
using two representative scenarios of curling games; this                         reflects the physics of rock trajectories: lateral deviation de-
is where the added value of the proposed method is most                           creases with delivery speed, requiring the aiming point to
apparent, as the critic provides a dense evaluation of the entire                 approach the target rock more directly. This effect diminishes
action space that a rule-based policy cannot offer. Second,                       at higher speeds as lateral deviation approaches zero, evident
we quantitatively compare our proposed method against the                         in the nearly vertical shape of the red region between 8s and
heuristic baseline across many simulated games, interpreting                      6s. The gradual transition from red to blue values reflects the
the outcome in light of the hammer-advantage reference quan-                      decreasing probability of successful contact with the blue rock.
tified in Section IV-A.                                                           Action noise acts as a smoothing factor on the Q-function,

PRE-PRINT UNDER REVIEW                                                                                                                                          8




                                                                                 Fig. 7. Learned actor policy for the same scenario as Figure 4, with the sole
                                                                                 difference that the second blue rock now sits as a guard blocking the direct
                                                                                 path to the shot rock. The dashed red line indicates the trajectory of the action
                                                                                 selected by the policy: a markedly slower delivery that curls around the guard.


Fig. 6. Monte Carlo reference estimate of the Q-function for the game state in
Figure 4, obtained by discretizing the action space and averaging the outcomes
of five simulated executions per action. The estimate provides a reference for
the structure of the Q-function rather than a pointwise ground truth.



which the critic’s network architecture captures effectively. For
counter-clockwise actions, a white region appears at the house
center, representing actions that may either position the shooter
closer to the current shot rock or execute a soft collision that
displaces it sufficiently for the shooter to become the new best
rock. However, action noise prevents consistent execution of
this outcome, yielding an expected value near zero.
   Finally, Figure 6 presents a Monte Carlo reference estimate
of the Q-function for the state in Figure 4, constructed by
discretizing the action space and simulating each action five                    Fig. 8. Critic’s Q-function evaluation for the game state in Figure 7. Each
times, with the mean outcome score assigned to each cell.                        pixel represents the expected score for the corresponding action. The two
We deliberately refrain from calling this a ground truth: five                   subplots correspond to clockwise (left) and counter-clockwise (right) handle
                                                                                 orientations. Red regions indicate takeout actions on the blue shot rock at
executions per cell are far too few to resolve the expectation                   house center, while color intensity reflects expected score magnitude.
over the action noise, and the speckled texture visible in
Figure 6 is therefore largely sampling variance rather than
genuine structure of Q. The comparison with Figure 5 should
accordingly be read qualitatively, in terms of which regions                     or when the red rock lies farther from center than the second
of the action space are identified as valuable, and not as a                     blue rock.
pointwise accuracy assessment.                                                      2) Scenario evaluation 2: Figure 7 presents a similar sce-
   Read in this way, the agreement is good: the learned critic                   nario with respect to Figure 4, with one critical modification:
recovers the position, curvature, and asymmetry of the primary                   the blue rock previously in the green ring now obstructs the
high-value band, which is expected given that takeout actions                    policy’s intended trajectory. The critic evaluation (Figure 8)
on the shot rock receive extensive exploration during training,                  shows the red takeout region has largely disappeared due
as they represent strong strategic options across many game                      to the blocked direct path. Only a small red area remains,
states. It is worth noting that the smoothness of the learned                    containing the actor’s selected action. We can notice that
critic is not merely an artifact of function approximation, but                  the policy now selects a significantly slower delivery than
also acts as a form of variance reduction: by generalizing                       previously. This reduced speed is necessary because the guard
across neighbouring actions, the network aggregates informa-                     blocks the direct trajectory. The rock must circumvent the
tion from far more than the five samples available to each                       guard, requiring lateral displacement after passing it – a
cell of the reference, so that in sparsely sampled regions its                   characteristic achievable only through slow deliveries, which
estimate of the expected score may in fact be closer to the                      exhibit increased sideways motion in the latter portion of their
true Q than the Monte Carlo reference itself.                                    trajectory. Given the action noise applied to the intended shot,
   Nevertheless, some regions adjacent to the main high-value                    successful contact with the center blue rock remains probable
band remain inadequately learned. For instance, the smaller                      across multiple executions.
high-value region to the left of the primary area corresponds                       The optimal outcome would displace the blue rock farther
to double-takeout actions removing both blue rocks. While                        from center than the existing red rock, while positioning
this action offers no advantage in the current configuration,                    the shooter closer to the displaced blue rock’s new location,
it could prove superior in alternative scenarios—for example,                    yielding a two-point score. Even if one objective fails, the
when a guard protects the blue shot rock from direct contact,                    strategy maintains reasonable probability of scoring one point.

PRE-PRINT UNDER REVIEW                                                                                                                  9



                            TABLE I                                    of four rocks per team, policies converged toward recognizable
W IN RATES OVER 100 SIMULATED ENDS PER CONDITION . T HE FIRST ROW      curling tactics, validating the potential of the approach.
REPORTS THE HAMMER - ADVANTAGE REFERENCE , OBTAINED BY LETTING
   THE HEURISTIC BASELINE PLAY AGAINST ITSELF ; THE SECOND ROW            Despite these advances, several limitations remain. The
   REPORTS OUR C URLING RL AGENT AGAINST THE SAME BASELINE .           model considers only single ends and does not account for
                                                                       longer-term planning across multiple ends, which is central
                            With Hammer     Without Hammer             to high-level curling strategy. A related limitation concerns
 Heuristic vs. heuristic        97%                3%                  evaluation: in the 4-rock variant studied here, the hammer
 Curling RL vs. heuristic      100%                2%                  advantage alone determines the outcome of 97% of the ends,
                                                                       so win rate saturates and cannot resolve differences between
                                                                       near-optimal policies. Assessing the benefit of long-horizon
                                                                       reasoning therefore requires longer ends, where the myopic
   3) Comparison against baseline: Table I summarizes the
                                                                       nature of the heuristic baseline is expected to become a gen-
performance of our best-performing Curling RL agent, evalu-
                                                                       uine handicap, or finer-grained metrics such as the expected
ated over 200 simulated ends against the heuristic baseline,
                                                                       number of points scored per end. Nonetheless, we believe that
100 with hammer and 100 without. The results must be
                                                                       this work provides a first step toward learning curling strategy
read against the hammer-advantage reference established in
                                                                       through reinforcement learning and simulation-based self-play.
Section IV-A. Holding the hammer, our agent wins 100% of
                                                                       It offers a potential tool for post-game analysis, on- and off-
the ends, compared to the 97% obtained by the heuristic itself
                                                                       ice tactical training or strategy exploration, and establishes a
in the same position; without the hammer, it steals 2% of the
                                                                       methodological foundation for future research in curling and
ends, compared to the heuristic’s 3%. Neither difference is
                                                                       similar domains. Promising directions for extension include
statistically significant at this sample size, so the two policies
                                                                       full-game tactical modeling, improvement of the exploration
are indistinguishable in terms of win rate. We stress that this
                                                                       techniques to better support athletes in evaluating risk-reward
should not be read as a failure to improve upon the baseline,
                                                                       decisions, and adapting the algorithm to the opponent’s skill
but rather as a property of the evaluation regime: at a horizon
                                                                       level during training.
of four rocks, the hammer advantage alone already accounts
for a 97% win rate, leaving essentially no headroom for any
policy to separate itself on this metric. What the comparison                                   R EFERENCES
does establish is that a policy trained entirely through self-          [1]   D. Silver et al., “Mastering the game of Go with-
play, without any domain knowledge and without human-                         out human knowledge,” Nature, vol. 550, no. 7676,
annotated data, attains the performance ceiling of a hand-                    pp. 354–359, 2017.
crafted heuristic in which expert curling knowledge is encoded          [2]   V. Mnih et al., “Playing Atari with deep reinforcement
explicitly. That this ceiling is not attained trivially is confirmed          learning,” arXiv:1312.5602 [cs.LG], 2013.
by the remaining configurations — smaller hidden layer sizes            [3]   Z. Li, Q. Ji, X. Ling, and Q. Liu, “A comprehensive
(64 and 128 neurons) and the single shared-agent variant                      review of multiagent reinforcement learning in video
— which, trained on the same amount of data, remained                         games,” IEEE Transactions on Games, vol. 17, no. 4,
consistently below both our agent and the heuristic reference.                pp. 873–892, Dec. 2025.
The win-rate metric thus saturates at the top of its range while        [4]   Y. Wang, Y. Wang, F. Tian, J. Ma, and Q. Jin, “In-
still discriminating among weaker policies, which indicates                   telligent games meeting with multi-agent deep rein-
that matching the reference is a non-trivial outcome rather than              forcement learning: A comprehensive review,” Artificial
an artifact of the metric, and that both model capacity and a                 Intelligence Review, vol. 58, no. 6, p. 165, 2025.
dedicated per-stage architecture contribute to achieving it.            [5]   A. L. Samuel, “Some studies in machine learning using
                                                                              the game of checkers,” IBM Journal of Research and
                                                                              Development, vol. 3, no. 3, pp. 210–229, 1959.
               V. C ONCLUSIONS AND OUTLOOK                              [6]   G. Tesauro, “TD-Gammon, a self-teaching backgam-
                                                                              mon program, achieves master-level play,” Neural Com-
   We study the game of curling from a strategical decision-
                                                                              putation, vol. 6, no. 2, pp. 215–219, 1994.
making point of view, and introduce a reinforcement learning-
                                                                        [7]   A. Pérez-Uribe and E. Sanchez, “Blackjack as a test
based AI module that can be utilized for tactical training,
                                                                              bed for learning strategies in neural networks,” in IEEE
athlete-in-the-loop training and in-game decision support. By
                                                                              International Joint Conference on Neural Networks
formulating the game as a finite-horizon, stochastic, and adver-
                                                                              Proceedings. IEEE World Congress on Computational
sarial decision process with continuous state and action spaces,
                                                                              Intelligence, vol. 3, 1998, pp. 2022–2027.
we demonstrate that tactical curling behavior can emerge
                                                                        [8]   M. Campbell, A. Hoane, and F. Hsu, “Deep blue,”
through simulation alone, without explicit domain knowledge.
                                                                              Artificial Intelligence, vol. 134, no. 1-2, pp. 57–83, Jan.
   The method operates by iteratively training policies for each              2002.
stage of the game, starting from the final rock and progressing         [9]   D. Silver et al., “Mastering the game of go with deep
backward. Earlier-stage actions are evaluated using value esti-               neural networks and tree search,” nature, vol. 529,
mates from later stages. The learned agents consistently exhibit              no. 7587, pp. 484–489, 2016.
context-aware behavior, adapting their decisions to the current
rock configuration and shot number. Particularly in short ends

PRE-PRINT UNDER REVIEW                                                                                                               10



[10]   R. Gallotta et al., “Large language models and games:         [27]   M. L. Puterman, Markov decision processes: discrete
       A survey and roadmap,” IEEE Transactions on Games,                   stochastic dynamic programming. John Wiley & Sons,
       2024.                                                                2014.
[11]   A. Vaswani et al., “Attention is all you need,” Advances      [28]   D. Bertsekas, Dynamic programming and optimal con-
       in neural information processing systems, vol. 30, 2017.             trol: Volume I. Athena scientific, 2012, vol. 4.
[12]   H. Naveed et al., “A comprehensive overview of large          [29]   C. J. Watkins and P. Dayan, “Q-learning,” Machine
       language models,” ACM Transactions on Intelligent                    Learning, vol. 8, no. 3, pp. 279–292, 1992.
       Systems and Technology, vol. 16, no. 5, pp. 1–72, 2025.       [30]   S. Bradtke, “Reinforcement learning applied to linear
[13]   P. Radanliev, D. De Roure, M. Van Kleek, O. Santos,                  quadratic regulation,” Advances in Neural Information
       and U. Ani, “Artificial intelligence in cyber physical               Processing Systems, vol. 5, 1992.
       systems,” AI & society, vol. 36, no. 3, pp. 783–796,          [31]   R. S. Sutton, D. McAllester, S. Singh, and Y. Mansour,
       2021.                                                                “Policy gradient methods for reinforcement learning
[14]   S. Haar, C. M. Van Assel, and A. A. Faisal, “Motor                   with function approximation,” Advances in Neural In-
       learning in real-world pool billiards,” Scientific Reports,          formation Processing Systems, vol. 12, 1999.
       vol. 10, no. 1, p. 20 046, 2020.                              [32]   S. M. Kakade, “A natural policy gradient,” Advances in
[15]   J. M. Schiøtt, V. S. Petersen, and D. P. Papadopoulos,               Neural Information Processing Systems, vol. 14, 2001.
       “Pix2pockets: Shot suggestions in 8-ball pool from a          [33]   J. Schulman, S. Levine, P. Abbeel, M. Jordan, and
       single image in the wild,” in Scandinavian Conference                P. Moritz, “Trust region policy optimization,” in Inter-
       on Image Analysis, Springer, 2025, pp. 415–429.                      national Conference on Machine Learning, 2015.
[16]   J. Tebbe, L. Krauch, Y. Gao, and A. Zell, “Sample-            [34]   V. Konda and J. Tsitsiklis, “Actor-critic algorithms,”
       efficient reinforcement learning in robotic table tennis,”           Advances in Neural Information Processing Systems,
       in IEEE International Conference on Robotics and                     vol. 12, 1999.
       Automation (ICRA), 2021.                                      [35]   D. Silver, G. Lever, N. Heess, T. Degris, D. Wier-
[17]   D. B. DAmbrosio et al., “Achieving human level com-                  stra, and M. Riedmiller, “Deterministic policy gradient
       petitive robot table tennis,” in 2025 IEEE International             algorithms,” in International Conference on Machine
       Conference on Robotics and Automation (ICRA), IEEE,                  Learning, 2014.
       2025, pp. 74–82.                                              [36]   T. P. Lillicrap et al., “Continuous control with deep rein-
[18]   K.-D. Wang, Y.-T. Chen, Y.-H. Lin, W.-Y. Wang, and                   forcement learning,” arXiv:1509.02971 [cs.LG], 2019.
       W.-C. Peng, “The coachai badminton environment:               [37]   E. H. Sumiea et al., “Deep deterministic policy gradient
       Bridging the gap between a reinforcement learning                    algorithm: A systematic review,” Heliyon, vol. 10, no. 9,
       environment and real-world badminton games,” in AAAI                 2024.
       Conference on Artificial Intelligence, vol. 38, 2024,         [38]   J. Guo, T. Gao, P. Zhang, J. Han, and J. Duan, “Deep
       pp. 23 844–23 846.                                                   reinforcement learning in finite-horizon to explore the
[19]   Y. Ma, A. Cramariuc, F. Farshidian, and M. Hut-                      most probable transition pathway,” Physica D: Nonlin-
       ter, “Learning coordinated badminton skills for legged               ear Phenomena, vol. 458, p. 133 955, 2024.
       manipulators,” Science robotics, vol. 10, no. 102,            [39]   E. Futuhi, S. Karimi, C. Gao, and M. Müller, “Etgl-
       eadu3922, 2025.                                                      ddpg: A deep deterministic policy gradient algorithm
[20]   M. Riedmiller, T. Gabel, R. Hafner, and S. Lange,                    for sparse reward continuous control,” arXiv preprint
       “Reinforcement learning for robot soccer,” Autonomous                arXiv:2410.05225, 2024.
       Robots, vol. 27, no. 1, pp. 55–73, 2009.                      [40]   M. Brunner, “Curling strategy analysis,” M.S. thesis,
[21]   D.-O. Won, K.-R. Müller, and S.-W. Lee, “An adaptive                University of Bern, 2024.
       deep reinforcement learning framework enables curling         [41]   B. Wyss, Openings and their relationship to scoreboard
       robots with human-like performance in real-world con-                variables in elite curling, 2025.
       ditions,” Science Robotics, vol. 5, no. 46, eabb9764,         [42]   Z. F. Ahmad, R. C. Holte, and M. Bowling, “Action
       2020.                                                                selection for hammer shots in curling.,” in IJCAI, 2016,
[22]   P. Brenzel, W. Shock, and H. Yang, An analysis of                    pp. 561–567.
       curling using a three-dimensional Markov model. 2018.         [43]   Y. Son, J. Park, and B. Jeon, “Training agents for strate-
[23]   D. Clement, “An analysis of curling strategy,” Journal               gic curling through a unified reinforcement learning
       of Quantitative Analysis in Sports, vol. 8, no. 3, 2012.             framework,” Mathematics, vol. 14, no. 3, p. 403, 2026.
[24]   K. Lee, S.-A. Kim, J. Choi, and S.-W. Lee, “Deep              [44]   D. Chakraborty and P. Stone, “Multiagent learning in
       reinforcement learning in continuous action spaces: A                the presence of memory-bounded agents,” Autonomous
       case study in the game of simulated curling,” in 35th                Agents and Multi-Agent Systems, vol. 28, no. 2, pp. 182–
       International Conference on Machine Learning, 2018.                  213, 2014.
[25]   World Curling Federation, Rules of curling, https : / /       [45]   V. R. Konda and J. N. Tsitsiklis, “Onactor-critic algo-
       worldcurling.org/rules/ [Accessed: 2026-07-17], 2025.                rithms,” SIAM Journal on Control and Optimization,
[26]   R. S. Sutton, A. G. Barto, et al., Reinforcement learning:           vol. 42, no. 4, pp. 1143–1166, 2003.
       An introduction. MIT press Cambridge, 1998, vol. 1.           [46]   R. Bellman, “A Markovian decision process,” Journal
                                                                            of Mathematics and Mechanics, pp. 679–684, 1957.


