<!-- source: library/preprints/arXiv/2026/2026 - Diagnosing Performance in Invasion-Based Esports The Esports Performance Screening (EPS) Framework - Trotter et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.09156 -->
<!-- authors: Michael Trotter; Frauke Kubischta; Matthew Watson; Bastian Hougaard; Hendrik Knoche -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework

                                         Diagnosing Performance in Invasion-Based Esports: The
                                         Esports Performance Screening (EPS) Framework
                                         MICHAEL TROTTER∗ , Halmstad University, Sweden
                                         MATTHEW WATSON, German Sport University Cologne, Germany
                                         BASTIAN ILSØHOUGAARD, Aalborg University, Denmark
                                         FRAUKE KUBISCHTA, Halmstad University, Sweden
                                         HENDRIK KNOCHE, Aalborg University, Denmark
arXiv:2608.09156v3 [cs.HC] 21 Aug 2026




                                         Fig. 1. Conceptual architecture of the Esports Performance Screening (EPS) framework (1) including its
                                         application in diagnostic screening (2) and real-time screening (3).

                                         Coaching in esports continues to become more common, yet conceptual tools for coaches to analyse perfor-
                                         mance breakdowns in esports remain limited. Existing approaches lack a way to distinguish between mental
                                         errors (i.e., mistakes relate to strategy and tactics), and physical slips (i.e., motor execution). This paper intro-
                                         duces the Esports Performance Screening (EPS) framework, that integrates several frameworks and models
                                         from sport and computing science which can be used to analyse mental and motor performance in esports.
                                         The EPS framework organises performance into five interconnected levels: strategy, tactics, tasks, actions and
                                         operations. Across these levels, teams pursue forms of superiority that influence transitions between stability
                                         and instability during invasion-based esports competition. The framework supports two complementary
                                         modes of screening use: diagnostic during reflective review and real-time screening during live play. Through
                                         illustrative esports scenarios, we demonstrate how instability can originate at different hierarchical layers
                                         and how misattribution of failure can obscure underlying causes. The purpose of the EPS framework is to
                                         help coaches systematically diagnose performance breakdowns, and act as heuristics to aid gameplay analysis
                                         ∗ Corresponding author: michael.trotter@hh.se. The authors declare no conflicts of interest.


                                         Authors’ Contact Information: Michael Trotter, Department of Health and Sports, Halmstad University, Halmstad, Sweden,
                                         michael.trotter@hh.se; Matthew Watson, Department of Performance Psychology, German Sport University Cologne,
                                         Cologne, Germany, matthew.watson@stud.DSHS-Koeln.de; Bastian IlsøHougaard, Department of Architecture, Design and
                                         Media Technology, Aalborg University, Aalborg, Denmark, biho@create.aau.dk; Frauke Kubischta, Department of Health
                                         and Sports, Halmstad University, Halmstad, Sweden, frauke.kubischta@hh.se; Hendrik Knoche, Department of Architecture,
                                         Design and Media Technology, Aalborg University, Aalborg, Denmark, hk@create.aau.dk.

                                         2026. This is the author’s version of the work. It is posted here for your personal use. Not for redistribution. The definitive
                                         Version of Record is published at CHI Play under https://doi.org/10.1145/3831337
                                         CHI Play ’26, York, UK
                                         © 2026 Copyright held by the owner/author(s). .
                                         https://doi.org/10.1145/3831337


                                                                                                                , Vol. 1, No. 1, Article . Publication date: August 2026.

2                                                                                                Trotter et al.


during a match. The paper contributes a theoretically grounded, title-agnostic esports framework to support
systematic performance analysis and pedagogical development in invasion-based esports.
CCS Concepts: • Applied computing → Computer games; • Computing methodologies → Modeling
and simulation.
Additional Key Words and Phrases: esports; coaching; invasion games; principles of play; performance analysis
ACM Reference Format:
Michael Trotter, Matthew Watson, Bastian IlsøHougaard, Frauke Kubischta, and Hendrik Knoche. 2026.
Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework. In
Proceedings of The Annual Symposium on Computer-Human Interaction in Play (CHI Play ’26). ACM, New York,
NY, USA, 21 pages. https://doi.org/10.1145/3831337

1   Introduction
Esports has evolved from grassroots Local Area Network (LAN) events into a global competitive
industry attracting millions of spectators [16]. Coaching practice in esports has not kept pace with
this growth, particularly in under-resourced grassroots and educational environments [30, 31].
Interview studies with esports coaches indicate that coaching practice is shaped by informal expe-
rience and relies on improvised, ad-hoc approaches rather than the use of structured pedagogical
tools or frameworks to guide training and reflection [10, 23, 30]. Perhaps unsurprisingly, players
perceive a lack of clear reasoning and effectiveness behind the training activities conducted within
their team environments [1]. Although video on demand (VOD) and in-game statistics feature
prominently within esports training [1], it appears that these digital tools are rarely used to support
a broader systematic reflection on whether success or failure in playing was the result of poor
decision-making or failed execution (motor or cognitive) [11, 17]. The purpose of the Esports
Performance Screening (EPS) framework, is to provide a structured vocabulary and diagnostic logic
(tool) to help coaches diagnose performance breakdowns by systematically locating whether errors
originate at the strategic, tactical, task, action, or operational level of gameplay, and ultimately to
promote more effective learning within esports team training environments. Theoretical application
of the EPS framework is provided through hypothetical case examples based on League of Legends.
   Many of the most prominent esports titles share structural features with invasion games. Palmer
et al. [13] describe invasion games as “those in which the main objectives are to invade the
territory of an opponent to score and simultaneously prevent the opposition from doing so”. In
traditional sport, team invasion games involve players invading opposition territory to score a goal
while preventing the opponent from doing the same (Inns et al., 2023). Many esports have a very
similar design, where, for example, players must enter into an opponents territory to destroy an
objective (e.g., Multiplayer Online Battle Arenas (MOBA), plant an in game item on an opponent’s
territory (e.g., Counterstrike, Valorant) or score a goal (e.g., Rocket League, EA sports FC). These
similarities between invasion games and invasion-based esports create an opportunity to apply
established coaching practices from traditional invasion games to esports, with the aim of improving
performance.
   Performance in invasion-based esports is inherently multi-layered, including strategy, tactics
and operational skills [33]. In traditional team invasion games, players must concurrently per-
form athletic skills, and team-tactical strategies, which has led researchers to adopt increasingly
multi-factorial approaches to performance assessment [8]. A comparable layering is evident in
invasion-based esports. Players must coordinate perceptual and motor operations through digital
interfaces [21], execute game-specific actions, solve emerging tactical problems, and maintain align-
ment with broader team strategies [27]. Previous models of performance in gaming and esports
describe gaming as a problem-solving process involving a problem-solving mind, inductive skills,

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                  3


spatial imagination, eye-hand coordination, and social competencies [15]. Esports performance
models similarly identify tactical-cognitive abilities, sensorimotor coordination, and team tactics
as central performance components, while recognising that each esport has different goals, rules,
affordances, and control schemes [15]. With so many factors potentially influencing player per-
formance, errors could originate from different possible sources such as strategic misalignment,
tactical error, task-selection problem, action-level misjudgement, operational execution failure, or
some interaction between these layers.
   The multi-layered nature of performance in invasion-based esports creates a diagnostic problem
for coaches and analysts: the observable outcome of a play does not necessarily reveal the type
of error that produced it. Norman’s distinction between mistakes and slips provides a useful
vocabulary for this problem [17]. Mistakes occur when the player or team forms an inappropriate
goal, interpretation, or plan, whereas slips occur when the intention is appropriate but execution
fails [17]. Recent observational work in League of Legends coaching provides an esports-specific
parallel to this distinction. Lee et al. found that coaches identified and discussed physical slips,
such as mis-clicking or pressing the wrong key, as well as logical errors related to decision-making
and game understanding (i.e., broadly corresponding to what Norman would classify as mistakes).
However, physical slips were rare in the observed coaching data and were difficult for coaches
to detect without external aids such as screen recordings, whereas logical errors were the most
common form of coach input by both frequency and duration [12]. They further argue that esports
coaching may be overly concerned with logical errors, leaving physical slips difficult to identify
and correct through existing review practices [12]. This suggests that coaches require more than
outcome-based reviews; they require a framework that can distinguish whether a breakdown
originated in reasoning, coordination, action selection, or execution.
   Current esports training and coaching practices appear often to lack structured mechanisms for
diagnosing what should be improved [30]. In League of Legends, players report engaging in high
volumes of play, including solo queue, scrims, and VOD review, while also learning socially by
watching professional players, reviewing with peers, and emulating high-status role models [1].
However, this learning often occurs outside organised team environments and is shaped more by
subjective norms and rank-based expectations than by individual diagnostic needs [1]. Players
in Abbott et al.’s study described a standard pattern of training involving high volumes of games,
little variety, and limited planned rest or recovery, with full games and gameplay review forming
the primary means of practice [1]. This is problematic because some players perceived aspects of
training as inefficient or difficult to make productive, particularly when solo queue and scrims did
not allow repeated isolation of specific scenarios or deliberate correction of targeted weaknesses [1].
Coaching research reports a similar tension: League of Legends coaches often work through a
review-plan-do cycle shaped by pressure to win, yet their practice occurs in a context marked by
limited formal coach education, technological change, and short-term performance demands [30].
Although performance analysis, VOD review, and match statistics are increasingly used in esports,
existing work also cautions that performance indicators may shift across game updates and that
further research is needed to determine how such indicators can be translated into effective training
strategies (Novak et al., 2020). This suggests that esports coaching does not lack appropriate data;
rather, an approach to convert diagnosis and feedback into strategies for performance development
at different levels of performance.
   Existing theoretical and applied approaches offer useful but partial heuristics for organising and
communicating analysis and feedback across different levels of esports performance. Concepts from
invasion games (i.e., the tactical principles of soccer) help explain how teams create and defend
space, gain superiority over, and destabilise opponents [26]. In this paper, superiority refers to a
game-relevant advantage that players or teams create, preserve, exploit, or deny during play, such

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

4                                                                                            Trotter et al.


as advantages in numbers, position, information, resources, composition, mechanical execution, or
coordination. Activity-based approaches help distinguish between different levels of performance,
from activity level decisions to actions and operations [3]. The analysis of core tasks can clarify the
demands and constraints of specific game environments [7]. Models of stability and instability can
explain how teams attempt to maintain their own organisation while disrupting the organisation
of opponents [32]. However, these approaches have not been integrated into a practical framework
that allows coaches, players, and analysts to delineate between strategic, tactical, task, action, and
operational levels of analysis in invasion-based esports.
    Current work on invasion games demonstrates that tactical decision-making and skill execution
jointly shape performance, but instruments such as the Game Performance Assessment Instrument
and related tools still treat these components as separate dimensions rather than explicitly modelling
their interaction across levels of play [14, 19]. Systematic reviews of performance analysis in team
invasion sports similarly show a predominance of outcome-focused indicators and separated
analyses of game actions, team behaviours, and tactics, offering limited insight into how strategic
intentions, tactical patterns, and individual actions are integrated in practice [13]. In esports, recent
work has begun to conceptualise League of Legends as a complex team invasion sport and to
develop advanced performance and win-probability models, yet these approaches largely focus
on either macro strategy or individual contribution and do not connect strategic, tactical, and
operational behaviours into a single, coach-facing framework [9, 34]. Our framework directly
addresses this gap by explicitly modelling the interdependencies between strategic plans, in-game
tactical decisions, and subconscious operational behaviours in invasion-based esports, and by
translating these relationships into a practical tool for diagnosis and adaptive decision-making
during gameplay.
    This absence of a framework that stratifies performance across a continuum from strategic to
operational levels motivates our work. This paper directly addresses this gap and makes three
contributions. First, it introduces the EPS framework, an integrated conceptual model for analysing
invasion-based esports across strategic, tactical, task, action, and operational levels of performance.
Second, it defines superiorities as game-relevant advantages that players or teams create, preserve,
exploit, or deny during play, organised into mechanical, contextual, and player superiorities. Third,
it exemplifies the use of the EPS framework through theoretical illustrative League of Legends
scenarios, demonstrating how the model supports diagnostic analysis—in which coaches and players
identify the level at which performance strengths and weaknesses emerge—and real-time tactical
analysis—in which decisions, task execution, and player actions are interpreted in relation to how
teams create superiorities, maintain stability, and destabilise opponents during gameplay (see Fig.
1).



2   The Esports Performance Screening framework
The EPS framework (see Fig. 2) is designed to analyse performance across multiple interconnected
levels of decision-making and execution while accounting for how these processes unfold over
time. Its primary purpose is diagnostic: to enable practitioners to locate the most critical errors
in performance within a stratified hierarchy and to distinguish between slips of execution and
mistakes of reasoning. Fig. 1 illustrates the conceptual architecture of the EPS framework. At its
core, performance is understood as a dynamic interaction between player state and game state
(Panel 1). Decisions at different hierarchical levels alter the competitive system, and the evolving
game state in turn constrains subsequent decisions.


, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                  5


2.1   Framework Selection and Construction
The EPS framework, was developed as a conceptual synthesis rather than as an empirically validated
model. Its purpose is to integrate existing theoretical frameworks and models that explain different
but complementary layers of performance in invasion-based esports. Specifically, the model draws
on four bodies of work: the Principles of Play from soccer [26], the Core Tasks Framework from
video gaming [7], the Stability/Instability Exchange Model from interceptive sports coaching [32],
and a set of superiority categories derived from sport and esports performance analysis.
    The Principles of Play were included because they describe the strategic and tactical logic of
invasion games. In soccer, principles of play provide general organising ideas that guide team
behaviour in attack and defence, such as creating space, progressing toward the target, maintaining
defensive compactness, and preventing the opponent from advancing. Teoldo da Costa et al. frame
principles of play as a way of analysing tactical behaviour in relation to the functional demands of
the game [26]. In the EPS framework, the Principles of Play therefore are connected to the strategy
and tactics levels of the framework: they describe the broad strategic and tactical intentions that
teams pursue during gameplay.
    The Core Tasks Framework was included because it "outlines the basic motor and perceptual
tasks that games require in order to interact with game mechanics" [7]. Coaching in esports has
been overly concerned with logical errors [12], yet a player’s mastery of the specific in game
mechanics are also an important aspect of performance [24]. In the EPS framework, the Core Tasks
Framework describes the basic motor and perceptual tasks through which strategic and tactical
intentions are enacted.
    The superiority categories were created and included to make the framework analytically usable.
The superiority categories were developed through iterative discussion among the authors. Drawing
on the authors’ collective experience in esports, coaching, performance analysis, and game research.
Candidate superiorities were first identified from common patterns of advantage across invasion-
based esports. These categories were then grouped into three higher-level types: mechanical,
contextual, and player superiorities. Disagreements about category boundaries were resolved
through discussion, with attention to whether each proposed superiority could be clearly defined,
whether it could plausibly be gained or lost during play, and whether it contributed meaningfully
to the stability or instability of the game state. The resulting taxonomy was then stress-tested
against common situations from several invasion-based esports, including; bomb-site retakes in
Counter-Strike 2, offensive actions in StarCraft, and ganking or objective contests in League of
Legends. This process was used to examine whether each superiority category could describe
meaningful advantages across different titles and whether the categories could account for both
successful and unsuccessful transitions in play.
    The Stability/Instability Exchange Model was included because it provides a way to conceptualise
how coaches interpret dynamic changes in advantage during opposed play. Wharton’s model was
developed from expert coaches in interceptive sports and is intended to explain how coaches
filter, analyse, and comprehend environmental information during complex, unfolding action [32].
The model proposes that expert coaches perceive play as a reciprocal interaction of opposing
and affiliated forces, using conceptualisations and personalised analogies to identify the most
relevant streams of information. In practical terms, this means that coaches do not only observe
isolated actions; they interpret whether attacking and defensive structures are becoming more
stable or unstable. Wharton further argues that scoring opportunities are often crafted rather than
passively received, as teams manipulate an opponent’s structure to create signs of instability in
their defensive organisation [32]. In the EPS framework, the Stability/Instability Exchange Model
therefore provides the dynamic diagnostic layer: it explains how coaches and analysts may interpret


                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

6                                                                                                 Trotter et al.




Fig. 2. The Esports Performance Screening framework.Performance is conceptualised as a cyclical
interaction between player state and game state. The framework integrates five hierarchical levels (strategy,
tactics, tasks, actions and operations) and two temporal modes: diagnostic screening (retrospective traversal)
and real-time screening (live regulation under time pressure).


changes in the rapport of strength between opposing teams, based on how the teams strategies,
tactics and behaviours generate superiorities.
   The EPS framework operates temporally in two complementary modes. First, it supports Di-
agnostic Screening (Fig. 1, panel 2), a retrospective traversal of the hierarchy conducted during
performance review. This allows coaches and players to systematically identify whether instability
emerged from strategic misalignment, inappropriate tactical principle selection, task selection,
flawed action-level judgement, or operational execution failure. Second, it supports Real-Time
Screening (Fig. 1, panel 3), in which players regulate behaviour during live game-play by anchoring
their coordination of behaviour to shared tactical principles under time pressure. In both cases, the
same hierarchical structure governs analysis and regulation. Across all levels, teams pursue forms
of superiority that influence whether the competitive system tends toward stability or instability.
By formally articulating how hierarchical decisions and evolving game states interact over time,
the EPS framework provides a structured vocabulary and diagnostic logic that bridges reflective
review and in-game cognition.

2.2    Levels of the EPS framework for Analysing Invasion-Based Esports
At every level of the framework, teams pursue some form of superiority that improves their
own position or constrains the opponent. At the operations level, actions are realised through
automated perceptual and motor routines whose precision and efficiency can be examined using the
CTF [7]. At the action level, players make discrete behavioural selections and situational adaptations
in response to unfolding information. At the task level, these actions are organised around an

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                  7


immediate objective that must be achieved under current game conditions, specifying what must
be accomplished to preserve or generate superiority. At the tactical level, players develop or adapt
situation-specific plans that generate localised advantages, for example forcing rotations to gain
a numerical superiority or gaining a positional superiority by selecting specific avatar or unit
positioning. At the strategic level, teams establish long-term advantages that shape the conditions
of play, such as how they will prioritise unit or compositional scaling or control over key areas
of the map. The pursuit of superiorities thus offers a unifying principle across the hierarchy and
prepares the ground for the subsequent analysis of stability and instability in competitive play.

2.3   Integrating the Principles of Play and the Core Task Framework Across Framework
      Levels
In the invasion games framework the Principles of Play [6] provide higher-order organising
guidelines for collective behaviour, helping teams coordinate action in relation to teammates,
opponents, space, time and the ball. Within the EPS framework, PoP therefore inform the strategy
and tactics levels by describing the shared intentions that guide how teams organise and adapt
during play. By contrast, the Core Task Framework clarifies how these intentions are enacted
through the specific motor tasks which are preformed during the game. The CTF [7] distinguishes
the motor demands involved in gameplay, such as aiming, pointing, steering and activation (see
Table 1), allowing coaches to examine whether breakdowns arise from action selection, perceptual
judgement, or operational execution. The EPS framework connects these components so that
tactical intentions can be traced downward into specific task, action and operation demands, while
mechanical limitations can also be traced upward to understand how they constrain viable tactical
choices.
   The following sections first unpack the diagnostic hierarchy of the EPS framework by defining
each level of analysis in turn: operations, actions, tasks, tactics, and strategy. This diagnostic account
explains how coaches and analysts can locate performance breakdowns across the hierarchy, from
failures of execution through to failures of strategic alignment. After establishing these hierarchical
components, the paper then turns to the temporal dimension of the framework, explaining how the
same levels can inform real-time screening during live play when decisions must be made under
time pressure.

3     Diagnostic screening
3.1    Operations
The operations level represents the most granular level of esports performance, which consists of the
automated motor and perceptual processes that underlie specific actions. According to Hougaard &
Knoche, operations are the unconscious methods used to perform actions, which are determined by
immediate conditions rather than a conscious goal [7]. In the context of esports, a player does not
consciously decide to displace a mouse a specific distance or depress a specific key. Instead, these
are the automated motor sub-routines that are triggered to fulfill a higher-order intent. Errors at the
operations level are distinct from errors in decision-making as they represent a failure of execution
rather than a failure of logic. To operationalise this layer, we drew on mechanical inputs in the
CTF, specifically Activation, which Hougaard and Knoche define as the input-based triggering of
game functions [7]. Lee et al. [12] classify errors at this level as "physical slips" where a player
understands the correct course of action but fails to physically input the command [12]. Their
observational study found that elite coaches frequently overlook these operational errors in favour
of strategic feedback because they lack the diagnostic frameworks to identify micro-mechanical
failures. In Norman’s terms [17], these are slips: the intention and plan are appropriate, but the

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

8                                                                                             Trotter et al.


execution falters. By contrast, when the motor sequence is carried out correctly, but the underlying
goal or tactical plan is inappropriate, the error reflects what Norman defines as a mistake. Therefore,
recognising operations as a distinct level allows practitioners to distinguish between a "bad play"
caused by a lack of tactical knowledge and one caused due to insufficient skill.

3.2    Actions
The action level represents the conscious implementation of tactical decisions through complex
goal-directed units that combine mental prediction with motor execution. In the CTF, an action
is not merely a physical movement; it is a discrete functional unit composed of both mental
operations (perceiving and calculating) and motor operations (executing the movement) [7]. For
example, the action of "landing a skill-shot" requires the player to first mentally calculate the
target’s velocity and trajectory (Mental Operation) and then coordinate their hand to execute the
specific input (Motor Operation). This level is distinct from the operations level because it requires
conscious feedback loops; the player actively monitors the cursor’s position relative to the target
and adjusts in real-time. We adapt the CTF [7], which identifies six distinct motor tasks. While the
full framework includes “Drawing” and “Typing”, these are peripheral to the primary mechanics of
invasion-based esports. Therefore, the EPS framework focuses on the four interaction types central
to character control and combat: Pointing: Requires the player to continuously align a cursor with
a target with constant visual feedback (e.g., selecting a unit). Aiming: Imposes a higher cognitive
load as the player must predict a ballistic trajectory and collision point without immediate outcome
signification (e.g., a projectile taking time to travel). Steering: Involves the continuous mental
projection of a path to navigate an avatar through dynamic obstacles. Activation: The deliberate
triggering of a function (distinct from the unconscious operation of the button press) often coupled
with aiming or pointing. Hougaard and Knoche [7] highlight that "Aiming" specifically requires
the user to internalise the physics of the game world (e.g., projectile speed), making it a distinct
cognitive-motor skill from simple "Pointing." By distinguishing between the mental prediction and
the motor execution within these specific actions, coaches can diagnose whether a player failed
because they misread the game physics (an Action-level cognitive error) or because they lacked the
motor skills to effectively execute the action or task.

3.3    Tasks
The Task level represents a structured unit of gameplay organised around a specific task goal and
realised through coordinated actions. Within the CTF, a task is defined as a logical division of work
within an activity, composed of one or more actions directed toward achieving an objective under
particular conditions [7]. Unlike individual actions, which are discrete behavioural units, tasks
organise sequences of actions toward the accomplishment of a concrete situational objective. In the
EPS framework tasks are inherently conditional, they are shaped by environmental constraints and
opponent behaviour. In invasion games, these conditions are dynamic and adversarial, requiring
tasks to adapt continuously to shifting patterns of stability and instability [20]. For example, securing
a contested objective, stabilising after losing numerical superiority, or converting temporary
positional control into a durable advantage each represent task-level objectives. These are not
isolated, but multiple coordinated actions directed toward a shared outcome [7]. The task level
therefore structures gameplay into coherent, goal-directed segments that can be analysed and
evaluated independently of the specific tactical principles that later regulate their coordination.

3.4    Tactics
The Tactical level governs the selection and sequencing of the PoP that regulate collective organi-
sation during live gameplay. Drawing on the core tactical principles articulated by Teoldo da Costa

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                         9


Table 1. Adapted excerpt of Hougaard and Knoche’s core task list [7], showing the four most common motor
tasks in invasion games, with examples of their application in League of Legends.


 Task           Label        Definition                                 Task and Goal League of Legends Example
                Aiming       “Accurately pointing at a target (possibly Successfully aiming and landing an AoE attack
                motor        using a device) and/or predicting the col- at an opponent (task) to secure local numerical
                             lision between two objects, without out- superiority in that area (goal).
                             come signification.”
                Pointing     “Accurately pointing at an accessible tar- Swiftly clicking an opponent while they are still
                motor        get with feedback about current pointing within range of a direct attack (task), to apply
                             position.”                                 pressure (goal).
                Steering     “Moving or guiding an object along a tra- Steering through the jungle stealthily (task), to
                motor        jectory.”                                 secure the dragon objective (goal).
                Activation   “Initiating another mechanical system, Activating abilities in correct order and timing
                motor        function, or item.”                    (task), to maximize damage per second and in-
                                                                    crease tempo (goal).
        ...         ...                         ...                                             ...



et al. [26] and generalised in Table 2, this level provides the organising logic through which teams
coordinate their offensive and defensive structures and collective movement in response to evolving
game states. Whereas the task level specifies what must be achieved under current conditions, the
tactical level determines the collective principles guiding how that objective is pursued. Tactical
regulation operates under constrained time horizons and high contextual specificity [5]. In invasion-
games opponents offensive and defensive offensive decisions and behaviours can rapidly alter the
balance of stability and instability. At this level, the core PoP function as structured heuristics that
reduce decision complexity by anchoring collective behaviour to a coherent organising logic. For
example, selecting a defensive principle such as Delay or Balance shifts emphasis toward time
generation and spatial containment, whereas selecting an offensive principle such as Penetration
or Offensive Unity shifts emphasis toward structured advancement and coordinated pressure.

3.5     Strategy
The strategic level represents the highest-order dimension of performance, defining the team’s
overarching intentions and goals for the session, whether competitive or developmental. In the
context of the CTF, this level directs how players approach completing the activity, defined by
Hougaard and Knoche [7] as a coherent system of processes directed toward a specific motive. For
the purposes of the EPS framework, we adopt the term strategy for the highest level of analysis,
possible within a game activity in the CTF. We do so not only because strategy is more immediately
recognisable in applied esports coaching, but also because it better captures the temporally extended
and multi-layered nature of this level. Strategic concerns range from long-term organisational
and player-development goals, through season- and tournament-level planning, to match-specific
approaches to particular opponents. Although this paper focuses on match and training contexts,
we acknowledge that the strategic level in any given moment is shaped by these broader constraints
and objectives.
   In esports, the motive shapes the strategy and for example, in a competitive match, the motive is
victory, and the strategy defines the "win condition" (e.g., controlling map objectives). However, in
grassroots or educational settings, the motive may be skill acquisition. Here, the strategy serves a
pedagogical function (e.g., a coach instructing a team to play aggressively to practice engaging,
regardless of the match outcome). Strategic decisions thus establish the operational boundaries,

                                                                   , Vol. 1, No. 1, Article . Publication date: August 2026.

10                                                                                                    Trotter et al.


Table 2. Core principles of play linking defence-attack and/or attack-defence transitions adapted from Teoldo
da Costa et al.’s core tactical principles of play. We generalised their terminology to enhance applicability
across invasion games.


  Attack                                                    Defence

  Penetration                                               Delay
 – Destabilise the opponent’s defensive organisation;       – Decrease the space the initiating player has for
 – Directly attack an opposing player or the primary        offensive
 objective;                                                   action;
 – Create advantageous attacking situations in nu-          - Direct the progression of the initiating player;
 merical and                                                – Block or delay the opponent’s attack or counter-
   spatial terms.                                           attack;
                                                            – Provide more time for defensive organisation;
                                                            – Restrict progression options to other opponents;
                                                            – Prevent direct advancement into critical defensive
                                                            space;
                                                            – Prevent immediate execution of the primary ob-
                                                            jective.

  Offensive Coverage                                        Defensive Coverage
 – Support the initiating player by providing options – Act as a secondary obstacle to the initiating player
 to maintain                                          in case
   continuity of play;                                  delay is bypassed;
 – Decrease opponents’ pressure on the initiating – Provide support to the player performing delay to
 player;                                              reinforce
 – Create numerical superiority;                        blocking initiative.
 – Unbalance the opponent’s defensive organisation;
 – Ensure conservation of controlled resources or
 positional
   advantage.

  Width and Length                                          Balance
 – Use and enlarge the effective play-space of the          – Ensure defensive stability in the area of primary
 team;                                                      contest;
 – Expand distances between opponents’ positions;           – Support teammates performing Delay and Defen-
 – Make tracking or direct containment more difficult;      sive
 – Facilitate offensive actions;                              Coverage;
 – Move to a safer space;                                   – Block progression options;
 – Win time for a better decision;                          – Monitor and contain advancing opponents;
 – Seek safe options through defensive-positioned           – Pressure the initiating player;
 players                                                    – Re-establish control and relocate play away from
   to continue play.                                        objectives.

  Depth Mobility                                            Concentration
 – Disrupt opponent’s defensive organisation;               – Increase protection of the primary defensive ob-
 – Position suitably to pursue the primary objective;       jective;
 – Create in-depth movement options;                        – Direct offensive actions toward lower-risk areas;
 – Achieve controlled access to contested space.            – Increase defensive pressure in high-threat zones.




, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                 11


 Offensive Unity                                      Defensive Unity
 – Facilitate coordinated advancement;                – Enable the team to defend in unity;
 – Attack in unity;                                   – Ensure spatial stability and dynamic synchronisation;
 – Increase structural security;                      – Decrease the offensive amplitude of the opponent in
 – Enable coordinated involvement of multiple         width
 players;                                                and depth;
 – Maintain relational cohesion.                      – Establish guiding structural references outside the
                                                      primary
                                                         contest zone;
                                                      – Continuously rebalance defensive organisation;
                                                      – Obstruct progression options within contested areas;
                                                      – Enable subsequent defensive actions;
                                                      – Increase collective presence within high-threat zones.



the ’rules of engagement’ for the session, guiding which tactics are permissible and which are
counter-productive to the overarching goal. This distinction aligns with decision-making literature
in sport, where expert performance is characterised by the ability to form sophisticated mental
models prior to engagement [2]. These models act as a scaffold. For a professional team, the scaffold
ensures all players share a vision for winning [28]. For a novice team, the scaffold directs attention
to specific learning outcomes during training. For instance, in a scrim, a team might adopt a strategy
of "fighting for every dragon" to test their limits. If they lose the game but successfully execute the
fights, the "Activity" (development) was successful, even if the "Match" was lost. This highlights that
strategy is not a fixed pursuit of victory, but a flexible framework adapted to the specific context of
play. Consequently, the strategic level provides the necessary continuity across a match, ensuring
that tactical adaptations and motor actions remain aligned with the team’s ultimate objective;
whether that objective is related to competition or training.

4     Real-time Screening
4.1    Superiority in Esports
Superiorities are defined here as the game-relevant advantages that players or teams create, preserve,
exploit, or deny during play (Table 2). Within the EPS framework, superiorities provide the link
between hierarchical decision-making and the evolving state of the game. Strategic, tactical, task,
action, and operational decisions are not made in isolation; they are enacted to improve a team’s
own position, constrain the opponent’s options, or shift the game state toward greater stability for
one team and greater instability for the other.
   The concept of superiority in existing literature tends to discuss specific forms of advantage (i.e.,
numerical superiority [22, 29]), rather than providing a unified taxonomy of the different ways
in which superiority may be created during play. However, numerical superiority alone does not
adequately capture the range of advantages that matter in esports. In theory a team may lose a
fight despite having more players present if the opponent has stronger items, better positional
control, superior information, greater coordination, or a more favourable composition. Conversely,
a team may overcome a numerical disadvantage if it controls terrain, has better timing, possesses
more accurate information, or executes a coordinated transition more effectively.
   For this reason, the EPS framework distinguishes three broad categories of superiority: mechani-
cal, contextual, and player superiority (see table 3). Mechanical superiorities refer to advantages
embedded in the game system itself, including technical, informational, and economic advantages.
These include stronger equipment or abilities, access to more accurate or timely information, and

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

12                                                                                                        Trotter et al.


Table 3. Definitions of types and sub-types of superiorities in esports

 Superiority Subtype                   Definition
 Mechanical Quantitative               Possessing upgraded or higher-tier units, abilities, or equipment that confer
                                       a direct mechanical advantage.
                 Informational         Possessing more accurate or timely knowledge of the opponent’s location,
                                       composition, or intentions.
                 Economic              Access to greater in-game resources, such as gold, fuel, or currency. These
                                       resources translate into material advantages (i.e., more powerful units, earlier
                                       upgrades, or stronger loadouts).
 Contextual      Compositional         The effective arrangement of avatars, champions, classes, or units relative to
                                       the opponent’s lineup (synergies, counter-matchups, or role distribution that
                                       favour one side).
                 Numerical             Involves having more controllable entities or players engaged in a given
                                       encounter.
                 Positional            Control over space or terrain that offers tactical benefits (i.e., cover, high
                                       ground, flanking routes).
 Player          Perceptual            Capacity to process and act on multiple streams of in-game information
                                       simultaneously (i.e., situational awareness).
                 Qualitative           Differences in skill related to mechanical execution (i.e., actions per minute),
                                       tactical decision-making, and game sense & game knowledge.
                 Coordination          The ability to coordinate and execute strategies more effectively. This can
                                       also include surprising and deceiving the opponent, as well as understanding
                                       when to transition from offense to defense.


greater in-game resources such as gold, fuel, or currency. Contextual superiorities refer to advan-
tages generated by the current configuration of the game state, including compositional, numerical,
and positional advantages. These describe how avatars, units, players, and spatial relations create
favourable or unfavourable conditions for action. Player superiorities refer to advantages arising
from the capabilities of the players or team, including perceptual capacity, qualitative skill differ-
ences, and coordination. These describe how well players perceive, decide, execute, communicate,
and synchronise their actions under pressure.
   These categories are intended to be analytical rather than exhaustive or mutually exclusive.
In practice, superiorities often interact. For example, gaining economic superiority may lead to
technical superiority through upgraded items, which may then support positional superiority by
allowing a team to contest space more safely. Similarly, informational superiority may enable better
coordination, which may then create numerical superiority at a local point of contest. The purpose
of the taxonomy is therefore not to assign every event to a single fixed category, but to help coaches
and analysts describe how advantages emerge, combine, and decay over time.
   In the EPS framework, superiorities influence the stability or instability of the game state. When
a team holds sufficient superiorities to pursue its intended plan, the game state is relatively stable
for that team. When key superiorities are lost, denied, or misused, the team may be forced into
instability, requiring tactical adaptation, retreat, reset, or recovery. The analysis of superiorities
therefore helps explain not only whether a team is advantaged, but why that advantage exists,
where it is located in the hierarchy, and how it may be preserved or disrupted.

4.2    The Stability–Instability Cycle
Wharton’s Stability and Instability Exchange Model (see Fig. 3) describes play as an ongoing contest
over how “stable” each team’s situation is, and it cycles through two phases: offence and defence. In

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                 13




Fig. 3. The Stability–Instability Exchange Cycle. Adapted from Wharton [32]. Teams alternate between
offensive and defensive attempts to induce instability. Instability represents a state in which resources,
positioning, timing or coordination are insufficient to sustain the current plan without unacceptable risk.


the offensive phase, a team attempts to create instability in the opponent’s defensive organisation by
applying tactics that remove resources or reduce the opponent’s ability to respond (e.g., damaging
key structures, forcing rotations, or eliminating players or units) [32]. In the defensive phase, the
opponent attempts to absorb or blunt the attack so that the attacker’s plan becomes unstable and
can no longer be sustained, forcing a reset, a retreat, or a turnover. In this model, instability is
the state where a team’s current plan cannot be sustained without unacceptable risk, because the
opponent’s actions have degraded resources, positioning, timing, or coordination. When instability
occurs in either an offensive or defensive phase, teams have two possible options; collapse (i.e.,
losing decisively), or retreat/reset, where the team concedes the immediate contest by for instance
disengaging, giving up space or an objective to prevent collapse. Stability is the inverse: a state
in which the team retains sufficient resources, positioning, timing, and coordination to enact its
intended strategy and tactics with effective agency. A useful analogy is to think of stability like a
chair. Each loss of resources, position, timing, or coordination is like losing a leg: the chair may still
stand, but it becomes easier to tip. As legs are lost, the position becomes increasingly fragile, and
one additional error can trigger collapse (for example, conceding an objective, losing map control,
or suffering a decisive wipe).

5   The Framework in Practice: Diagnostic and Real-time Screening
During diagnostic screening, such as during post-game video review, the EPS framework is viewed
vertically, offering a diagnostic path up and down the hierarchy (i.e., strategy, tactics, tasks, actions
and operations) to pinpoint which layer would produce the most effective improvements to perfor-
mance. Diagnostic screening can only occur in situations where decision-making is not constrained
by time [5]. Conversely, real-time screening in which analysis occurs during live game-play, where
decisions are heavily constrained by time pressure. As a result of time pressure players are unlikely
to consciously traverse the full hierarchy. In practice, real-time screening operates primarily at the
tactical, task and action levels: players use PoP as heuristics to make rapid judgements about the
unfolding situation and to select and implement an appropriate tactic.

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

14                                                                                                Trotter et al.




Fig. 4. (Left) A typical League of Legends battle arena places each team’s base in opposite corners, requiring
players to navigate in either lanes or through jungle, where additional neutral objectives exists. (Right) A
simplified example of players’ view of the map, as they approach a neutral dragon encounter objective.

   To clarify how the proposed EPS framework can be applied in practice, the following section
presents two complementary examples drawn from a single completely hypothetical team, who is
aiming to improve their in-game rank in League of Legends, the most widely studied esports titles
in performance, coaching, teamwork, and communication research [4, 18, 25]. It is a five-versus-five
Multiplayer Online Battle Arena game in which each team controls unique player avatars, known
as champions, and attempts to destroy the opposing team’s central base structure, the Nexus.
The standard map contains three lanes, jungle areas between lanes, defensive structures such as
towers and inhibitors, and neutral objectives such as Dragon (see Fig. 4), Rift Herald, and Baron
Nashor. Players gain gold and experience by defeating minions, opposing champions, structures,
and neutral objectives, allowing their champions to become stronger over time. Because players are
distributed across the map with limited vision (similar to Fig. 4), teams must coordinate information,
positioning, timing, and objective control in order to create advantages and prevent ambushes.
These features make League of Legends a useful example of an invasion-based esport in which
teams continually contest space, resources, and strategic objectives.

5.1    The Background Story
Marcus is the coach of a semi-professional League of Legends team attempting to reach Challenger
tier (i.e., the highest possible rank category in League of Legends) in preparation for an upcoming
trial with a professional organisation. The team includes five highly motivated players who have
developed most of their skills through ranked play, amateur tournaments, online guides, VOD
reviews, and informal feedback from other players. Each player is individually capable, and several
have reached high ranks on their own. However, as a team, their performances remain inconsistent.
At times, they look organised and confident, moving together to secure objectives and pressure the
map. At other times, the same players appear disconnected, with small disagreements during play
quickly turning into lost tempo, poor positioning, and avoidable deaths.
   One of Marcus’s main challenges is that the team often disagrees about the source of its problems.
After a loss, the players usually identify the same key moment as decisive, but they rarely agree
on what went wrong. Kai, the team’s jungler, often argues that fights are lost because players
fail to execute mechanically, such as missing key abilities, mis-timing engages, or failing to use
summoner spells at the right moment. Elias, the mid laner, tends to see the problem differently.

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                 15


From his perspective, the team’s main weakness is decision-making, particularly around whether
to contest objectives, continue fighting, or disengage and reset. Sofia, the support player, frequently
points to communication and positioning, arguing that players make reasonable individual choices
but fail to act from the same tactical understanding.
   These disagreements become most visible around early- to mid-game dragon contests. In several
recent matches, the team successfully secured dragon(s) but failed to convert the objective into
a lasting advantage. In one game, two players immediately pushed forward into enemy territory
after the dragon was taken, while the remaining players recalled to spend gold and reset vision.
In another, the team hesitated after winning the objective (dragons), allowing the opponent to
regroup and regain control of the river. For Marcus, these moments suggest that the problem is
not simply whether the team wins or loses dragon(s). Rather, the deeper issue is how the players
interpret the situation immediately before and after the objective is taken.
   To address this, Marcus introduces the EPS framework into the team’s review process. His aim
is not to prove that one player’s interpretation is correct, but to give the team a shared language
for analysing performance. Instead of labelling a failed sequence as “bad mechanics” or “bad
decision-making”, the team begins to ask whether the breakdown occurred at the level of strategy,
tactics, tasks, actions, or operations. The first example shows how Marcus uses the framework
retrospectively during post-game review to analyse a dragon sequence that initially appeared
successful but ultimately destabilised the team. The second example shows how the same team later
uses this shared understanding during live play to regulate its decision-making in a similar situation.

5.2   Example Scenario 1: Diagnostic Screening
In one of the reviewed matches, Marcus and the team identified a mid-game dragon contest as the
moment where the rapport of strength shifted decisively. At first, the play appeared successful. The
team secured dragon, gained the associated team-wide buff (i.e., a game mechanic which provides
the team an advantage), and seemed to have created an opportunity to extend control over the map.
However, the sequence that followed produced the opposite effect. The team lost tempo, became
spatially fragmented, and gradually conceded map control back to the opponent.
   The initial review quickly revealed the same disagreement that had characterised the team’s
recent post-game discussions. Kai argued that the play broke down because of poor execution,
particularly the timing and use of champion abilities during and after the fight. Elias suggested that
the problem was decision-making, especially the choice to keep pressuring after the objective had
been secured. Sofia, meanwhile, pointed to a lack of shared communication about whether the team
should reset or continue forward. Rather than resolving this disagreement through opinion, Marcus
used the EPS framework to guide the review. The team deliberately moved through the hierarchy
of strategy, tactics, tasks, actions, and operations to determine where instability first emerged.
   At the strategic level, the team clarified their overarching direction at that stage of the match.
Their aim was to build economic advantages during the laning phase through efficient farming,
wave management, and resource collection, then convert those advantages into item progression
and objective control during the mid-game. Dragon was therefore not pursued as an isolated
gamble, but as part of a broader superiority sequence. Securing it would provide a team-wide
buff and allow the team to consolidate the advantages gained earlier in the match, provided that
sufficient stability was maintained after the fight. Upon review, the team concluded that contesting
dragon was strategically sound. The objective aligned with their longer-term aim of converting
early economic advantages into contextual and mechanical superiorities. No fundamental flaw was
identified at the strategic layer.
   Attention then shifted to the tactical layer, where Marcus located the critical destabilising
moment. The review showed that instability did not originate during the dragon contest itself, but

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

16                                                                                          Trotter et al.


immediately after its success. Having secured the objective, the team temporarily held contextual
superiority and entered a defence–attack transition. At this point, they had to decide whether
to consolidate the gains they had already made or extend pressure into the opponent’s territory.
Under such conditions, a principle such as depth or cover would have prioritised the protection
of damaged teammates, restoration of vision through wards, and preparation for a coordinated
offensive transition once the team had regained structure.
   Instead, the players enacted conflicting tactical principles. Two players advanced aggressively
into enemy territory, interpreting the dragon capture as a cue to enact penetration and extend the
advantage immediately. At the same time, other players disengaged and recalled to base, implicitly
adopting a stabilising logic closer to control and restraint. The absence of a shared principle of play
resulted in spatial fragmentation. The team’s temporary advantage was lost, and the isolated players
became vulnerable to counter-engagement. Instability was therefore reintroduced not through a
mechanical failure, but through a breakdown in tactical coherence during the transition phase.
   The team then examined the task layer. The immediate task after securing dragon was not simply
to “advance” or “retreat”, but to consolidate the gained superiorities while preserving structural
stability. This required the team to decide how their newly acquired contextual and mechanical
advantages could be stabilised under conditions of partial health depletion, reduced vision control,
and temporary positional advantage. Upon review, the team agreed that this task was appropriate.
The problem was not that the players misunderstood the broad task of consolidation. Rather, the
problem was that they translated this task into different tactical responses.
   At the action layer, the review focused on the specific goal-directed behaviours enacted after
dragon was secured. The team examined which players crossed into enemy territory, who began
pressuring the nearest tower, who initiated recall, and whether major abilities, including ultimates,
were used in ways that aligned with the team’s intended task. When considered in isolation, these
actions were not obviously irrational. The players who advanced appeared to interpret consolida-
tion as immediate territorial extension, while the players who recalled interpreted consolidation
as stabilisation and reset. In both cases, the actions made local sense. However, they were not
coordinated by a shared tactical principle.
   Operational execution was then examined as a distinct layer. This analysis focused on fine-
grained perceptual–motor performance, including skill-shot accuracy, champion control, and
micro-positioning during the actions that followed dragon. Missed abilities and imperfect micro-
positioning were observed across several players. However, these slips were similar to those that
had occurred earlier in the match without producing a decisive shift in advantage. No concentrated
mechanical breakdown was identified at the moment instability emerged.
   By comparing the layers of the hierarchy, Marcus and the team concluded that the weakest
structural link was located at the tactical layer. The strategic decision to contest dragon was
coherent, the immediate task of consolidation was appropriate, and the mechanical imperfections
were not decisive. Rather, instability emerged because players enacted conflicting Principles of Play
during the defence–attack transition after the dragon encounter. Some players attempted to extend
pressure through penetration, while others attempted to stabilise through reset and restraint. This
simultaneous enactment of incompatible tactical principles produced loss of cohesion, premature
extension, and vulnerability to counter-engagement.
   This example illustrates how diagnostic screening can help teams move beyond post-game
disagreement and identify where a performance breakdown most likely originated. Without the
EPS framework, the same sequence could plausibly be interpreted as a mechanical failure, a poor
decision, or a communication problem. By traversing the hierarchy, the team was able to distinguish
between slips at the operational level, locally coherent actions at the action layer, and the deeper
tactical incoherence that made those actions collectively unstable. The review therefore redirected

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                 17


training away from general claims about poor execution and toward clearer communication, shared
tactical language, and collective selection of Principles of Play during transition phases.

5.3    Example Scenario 2: Real-Time Screening
In a subsequent training match, a similar mid-game dragon situation emerged. Marcus’s team
successfully secured the objective, but the exchange came at a cost: two players were eliminated
before the fight concluded. The team had gained the dragon buff, but they had not gained numerical
superiority. In the previous match, this was precisely the kind of situation in which instability had
emerged during the defence–attack transition. This time, however, the players approached the
post-dragon phase with greater awareness of the need for tactical coherence.
   Following the earlier diagnostic review, Marcus had encouraged the team to use brief real-time
screening after major in-game events. The aim was not to move through the full EPS hierarchy
during live play, but to pause long enough to establish a shared tactical orientation. Immediately
after dragon was secured, a brief lull occurred. The opponent did not initiate an immediate counter-
engagement, and the surviving players had a short window to regulate their next move. The team
quickly communicated the relevant state of play: dragon secured, two teammates down, limited
vision beyond the river, and no immediate basis for a safe forward push. Although the dragon
buff provided a mechanical advantage, the team recognised that this advantage could be lost if the
surviving players again split between incompatible tactical principles.
   In light of the previous review, the team anchored its immediate decision to Offensive Unity
and Balance. Offensive Unity required the surviving players to maintain structural cohesion,
avoid spatial dispersion, and preserve collective integrity while the team was incomplete. Balance
required them to maintain defensive coverage across vulnerable zones rather than over-commit to
forward pressure. Together, these principles helped the team protect against counter-engagement
while preserving the mechanical and positional advantages gained from the dragon fight until the
eliminated players could re-spawn.
   These principles were communicated succinctly and functioned as shared regulatory anchors.
The surviving players withdrew to defensible positions, restored vision control where possible, and
avoided advancing into enemy territory despite the presence of the dragon buff. No attempt was
made to pressure towers or force an additional engagement while re-spawn timers were active.
The emphasis was not on maximising immediate gain, but on preventing self-generated instability.
   Once the two eliminated players re-spawned and rejoined the team, the tactical situation changed.
The team now had the numbers, structure, and dragon buff required to apply pressure more safely.
At this point, they collectively transitioned from Balance and Offensive Unity to Penetration,
advancing into contested space as a coordinated group. Unlike the previous match, no divergence
in tactical principle selection occurred. The shift from stabilising principles to an offensive principle
was sequenced deliberately and enacted coherently.
   In this instance, real-time screening operated as tactical-layer regulation under time pressure.
The team did not conduct a full diagnostic traversal of the EPS hierarchy. Instead, shared PoP
terminology enabled them to compress complex situational information into a rapid collective
decision. By doing so, they preserved the superiorities gained through the dragon fight and avoided
recreating the self-generated instability that had undermined their performance in the earlier
match.

6     Implications for Coaching, Analysis and Performance
The EPS framework has several proposed implications for coaching practice, analytic tool develop-
ment, and team communication. These implications should be understood as conceptual and applied
possibilities rather than empirically validated outcomes. The examples above illustrate how the

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

18                                                                                            Trotter et al.


framework may support more systematic review and decision-making, but future work is required
to test whether its use improves coaching effectiveness, player learning, or team performance in
real-world esports environments.
   For coaching practice, the EPS framework may provide a structure for organising VOD review
and avoiding unproductive micro-critique. Rather than treating every failed sequence as a collec-
tion of individual mistakes, coaches can use the hierarchy to distinguish whether a breakdown
originated at the level of strategy, tactics, tasks, actions, or operations. This distinction is important
because different errors require different interventions. A strategic problem may require changes
to match preparation or win-condition planning; a tactical problem may require clearer selection
and communication of Principles of Play; a task-level problem may require players to clarify the
immediate objective; an action-level problem may require work on situational judgement; and an
operational problem may require targeted mechanical practice. In this way, the EPS framework may
help coaches to better identify the most important error to target for the most effective training. As
such this could reduce the amount of time spent on VOD reviews and improve the speed in which
performance can be improved.
   For analytic and digital tools, the EPS framework may inform the design of replay systems and
visual dashboards. Gameplay events could be annotated according to their level in the hierarchy,
the principles of play involved, and the superiorities gained, lost, preserved, or denied. For example,
a replay tool might tag whether a failed objective contest involved a tactical mismatch between
intended and enacted PoP, a task-level ambiguity about whether to reset or continue pressure, or an
operational slip such as a missed input or poorly executed ability. Aggregated across matches, these
annotations could allow dashboards to show where breakdowns cluster, such as repeated tactical
incoherence during attack-defence transitions, recurrent operational slips during high-pressure
fights, or systematic failure to convert informational superiority into positional control. Such tools
would not replace coach interpretation, but could help direct attention toward recurring patterns
that are difficult to identify through unstructured review.
   For team communication, the EPS framework may offer a shared vocabulary that reduces cross-
talk during both review and live play. In many team environments, players may disagree because
they are analysing the same event at different levels of the EPS framework. One player may describe
a failed play as poor mechanics, another as a bad decision, and another as a communication problem.
The EPS framework provides a way to make these distinctions explicit. A coach or player can
state, for example, “this is a task-level issue, not a mechanics issue”, or “the action made sense
individually, but the tactical principle was not shared”. This language may support more precise
self-reflection by helping players locate their own contribution within the broader structure of team
performance. It may also support real-time coordination by allowing teams to compress complex
situational information into shared tactical anchors, such as stabilising through Balance before
transitioning collectively to Penetration.
   These implications suggest that the EPS framework may function as a bridge between theory
and practice. For coaches, it offers a way to structure review and set level-specific learning goals.
For analysts and tool developers, it offers a taxonomy for organising gameplay data and feedback.
For players and teams, it offers a shared language for reflecting on performance and coordinating
decisions under pressure. However, these applications remain proposed uses of the EPS framework.

7 Future Research
The integrated EPS framework presented in this paper offers a foundation for multi-level analysis of
invasion-based esports, but several areas warrant empirical and applied development. One priority
is to examine how PoP and the proposed forms of superiority manifest across different game
titles, competitive levels and player roles. Comparative studies could identify, which principles

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                 19


and superiorities are robust across contexts and which require game-specific calibration, thereby
testing the claim that the EPS framework is broadly applicable within invasion-based esports.
   A second priority is to evaluate the framework’s pedagogical utility in applied settings. This would
first involve examining where practitioners, such as coaches and educators can apply the EPS frame-
work effectively during training, review, and match preparation. Identifying any points of difficulty
would help clarify which aspects of the framework require simplification, adaptation, or additional
instructional support. Experimental or quasi-experimental studies could then compare training pro-
grammes that explicitly use the EPS framework with those that rely on existing informal methods,
with outcomes including decision-making processes, team coordination, tactical communication,
and self-regulatory behaviour. Qualitative work with coaches and players would complement these
designs by examining how practitioners actually use the EPS framework during review–plan–do
cycles, and how it affects communication, shared understanding, and role clarity in teams.
   Future research should also investigate how players internalise and transition between strategic,
tactical, action, and operational routines over time. Longitudinal and event-based methods could
be used to track how repeated exposure to the framework shapes attention, attribution patterns,
and the granularity of self-reflection, particularly under conditions of stress or high cognitive
load. Coupling the framework with multimodal behavioural data sources such as eye tracking,
keystroke logs, communication data, replay annotations, or physiological measures may deepen
understanding of how specific interaction patterns and superiorities emerge in real time.
   A further priority concerns the development of analytics and training tools based on the EPS
framework. Performance analysts and tool developers could use the EPS framework as a taxonomy
for organising data and feedback. Strategic calls, tactical choices, task demands, action patterns, and
operational events could be tagged according to their level in the hierarchy, the PoP involved, and
the superiorities gained or lost. Telemetry systems and replay tools that adopt such a structure could
help surface patterns that are otherwise difficult to see, such as systematic mismatches between
intended principles and realised superiorities, recurring tactical incoherence during transitions, or
operational slips that undermine otherwise sound tactics. Future research could therefore examine
whether framework-informed tagging systems improve the efficiency, accuracy, and usefulness of
post-game review, both for coaches and for players engaging in self-analysis.
   Finally, broader adoption and refinement of the framework are likely to benefit from co-design
approaches. Iterative development involving players, coaches, analysts, educators, and tool develop-
ers could be used to adapt terminology, visualisations, tagging systems, and training materials for
different competitive and educational contexts. Such work would help ensure that the EPS frame-
work remains usable in under-resourced environments while still supporting the more sophisticated
analytic needs of professional teams, performance analysts, and esports technology developers.

8   Conclusion
This paper has presented a conceptual integrated framework for analysing gameplay in invasion-
based esports that links strategic intentions to tactical choices, concrete in-game actions and
fine-grained mechanical execution. By integrating the Principles of Play and Core Task Framework
to the context of team-based digital competition and a structured account of superiorities and the
stability instability cycle, the EPS framework offers a coherent and comprehensive hierarchy for
describing how advantages are created, maintained and lost during play. It’s potential application
in practice has been illustrated through the two hypothetical case examples, the next step is to
apply the EPS framework in a real gaming team environment.
   The EPS framework contributes both analytically and pedagogically to the development of
coaching practice in esports and targeted player development specifically with focus on strategy
and tactical decision-making. Analytically, it provides a set of interconnected constructs that can

                                                              , Vol. 1, No. 1, Article . Publication date: August 2026.

20                                                                                                            Trotter et al.


be used to decompose performance breakdowns across levels, distinguishing failures of strategic
logic, tactical principle selection, action-level judgement and operational execution. Pedagogically,
it supports the design of coaching and learning environments in which players review, plan and
act using a shared structure, translating broad strategic goals into trainable behaviours and making
self-regulatory processes more explicit. The hypothetical applications demonstrate how the EPS
framework can inform clip review, practice planning and self-reflection in professional, grassroots
and scholastic settings.
   Although the EPS framework has been developed with invasion-based esports as its primary
target, the underlying logic of hierarchical decision-making, PoP and superiorities may have rele-
vance for other high-tempo digital environments where teams coordinate under uncertainty. Future
work should test the EPS framework’s applicability across genres, evaluate its impact in real-world
coaching and educational interventions and explore its potential to inform tools that visualise,
annotate and explain gameplay data. For now, the EPS framework provides a structured starting
point for researchers and practitioners (e.g., coaches and educators) who seek to connect theoretical
insight about decision-making and coordination with practical efforts to improve performance and
learning in esports.

References
 [1] Callum Abbott, Matthew Watson, and Phil Birch. 2023. Perceptions of Effective Training Practices in League of
     Legends: A Qualitative Exploration. Journal of Electronic Gaming and Esports 1, 1 (Jan. 2023), jege.2022–0011. doi:10.
     1123/jege.2022-0011
 [2] Andrew Abraham and Dave Collins. 2011. Taking the next Step: Ways Forward for Coaching Science. Quest (Grand
     Rapids, Mich.) 63, 4 (Nov. 2011), 366–384. doi:10.1080/00336297.2011.10483687
 [3] Gregory Z. Bedny and Steven Robert Harris. 2005. The Systemic-Structural Theory of Activity: Applications to the
     Study of Human Work. Mind, Culture, and Activity 12, 2 (May 2005), 128–147. doi:10.1207/s15327884mca1202_4
 [4] Kabir Bubna, Michael G. Trotter, and Matthew Watson. 2024. Esports Coaching: Applying a Constraints-Led Approach
     to Develop Team Coordination and Communication. Case Studies in Sport and Exercise Psychology 8, S1 (Jan. 2024),
     S1–9–S1–17. doi:10.1123/cssep.2023-0022
 [5] Martinus Buekers, Gilles Montagne, and Jorge Ibáñez-Gijón. 2020. Strategy and Tactics in Sports from an Ecological-
     Dynamical-Perspective: What Is in There for Coaches and Players? Movement & Sport Sciences - Science & Motricité
     106, 108 (2020), 1–11. doi:10.1051/sm/2019026
 [6] Filipe Manuel Clemente and Martins, Fernando Manuel Lourenço. 2014. A Systemic Overview of Football Game: The
     Principles behind the Game. Journal of Human Sport and Exercise 9, 2 (2014), 656–667. doi:10.14198/jhse.2014.92.05
 [7] Bastian Ilsø Hougaard and Hendrik Knoche. 2024. Aiming, Pointing, Steering: A Core Task Analysis Framework for
     Gameplay. Proceedings of the ACM on Human-Computer Interaction 8, CHI PLAY (Oct. 2024), 1–48. doi:10.1145/3677057
 [8] Joshua Inns, Emma L Petancevski, Andrew R Novak, and Job Fransen. 2023. Decision-Making Assessments in Youth
     Team Invasion Game Athletes: A Systematic Scoping Review. International Journal of Sports Science & Coaching 18, 6
     (Dec. 2023), 2360–2381. doi:10.1177/17479541231185779
 [9] Perttu Jalovaara. 2024. Win Probability Estimation for Strategic Decision-Making in Esports. Master’s thesis. Aalto
     University. https://sal.aalto.fi/publications/pdf-files/theses/mas/tjal24a_public.pdf
[10] Tero Juntunen. 2022. The Challenges of European Esports Coaching from the Coach’s Perspective. Bachelor’s Thesis.
     Jamk University of Applied Sciences, Jyväskylä.
[11] Erica Kleinman, Jason Xu, Johannes Pfau, and Magy Seif El-Nasr. 2024. "Trust the Process": An Exploratory Study of
     Process Visualizations for Self-Reflection in League of Legends. Proceedings of the ACM on Human-Computer Interaction
     8, CHI PLAY (Oct. 2024), 1–28. doi:10.1145/3677111
[12] Hanbyeol Lee, Erica Kleinman, Namsub Kim, Sangbeom Park, Casper Harteveld, and Byungjoo Lee. 2025. Crafting
     Champions: An Observation Study of Esports Coaching Processes. In Proceedings of the 2025 CHI Conference on Human
     Factors in Computing Systems. ACM, Yokohama Japan, 1–20. doi:10.1145/3706598.3713141
[13] Felicity Lord, David B Pyne, Marijke Welvaert, and Jocelyn K Mara. 2020. Methods of performance analysis in team
     invasion sports: A systematic review. Journal of Sports Sciences 38, 20 (2020), 2338–2349. doi:10.1080/02640414.2020.
     1785185
[14] Daniel Memmert and Stephen Harvey. 2008. The Game Performance Assessment Instrument (GPAI): Some Conceptual
     and Methodological Issues to Improve the Quality of Game Performance Assessment. Journal of Teaching in Physical
     Education 27, 2 (2008), 220–240.

, Vol. 1, No. 1, Article . Publication date: August 2026.

Diagnosing Performance in Invasion-Based Esports: The Esports Performance Screening (EPS) Framework                         21


[15] Eugen Nagorsky and Josef Wiemeyer. 2020. The Structure of Performance and Training in Esports. PLOS ONE 15, 8
     (Aug. 2020), e0237584. doi:10.1371/journal.pone.0237584
[16] Newzoo. 2022. Newzoo Free Global Esports Live Streaming Market Report. Technical Report. Newzoo.
[17] Don Norman. 2013. The Design of Everyday Things (revised and expanded edition ed.). Basic Books, New York.
[18] Andrew R Novak, Kyle Jm Bennett, Matthew A Pluss, and Job Fransen. 2020. Performance Analysis in Esports:
     Modelling Performance at the 2018 League of Legends World Championship. International Journal of Sports Science &
     Coaching 15, 5-6 (Dec. 2020), 809–817. doi:10.1177/1747954120932853
[19] Judith L. Oslin, Stephen A. Mitchell, and Linda L. Griffin. 1998. The Game Performance Assessment Instrument
     (GPAI): Development and Preliminary Validation. Journal of Teaching in Physical Education 17, 2 (1998), 231–243.
     doi:10.1123/jtpe.17.2.231
[20] Sam Palmer, Andrew R. Novak, Rhys Tribolet, Mark L. Watsford, and Job Fransen. 2023. Cooperative Networks in
     Team Invasion Games: A Systematic Mapping Review. International Journal of Sports Science & Coaching 18, 6 (Dec.
     2023), 2347–2359. doi:10.1177/17479541231177133
[21] Ethan J. Rogers, Michael G. Trotter, Daniel Johnson, Ben Desbrow, and Neil King. 2024. KovaaK’s Aim Trainer as a
     Reliable Metrics Platform for Assessing Shooting Proficiency in Esports Players: A Pilot Study. Frontiers in Sports and
     Active Living 6 (Feb. 2024), 1309991. doi:10.3389/fspor.2024.1309991
[22] Michael C. Rumpf, Johannes Jäger, Rhodri S. Lloyd, and Matthias Lochmann. 2026. Manipulating Player Numbers in
     Small-Sided Soccer Games: Effects on Numerical Superiority and Inferiority across Physiological, Physical, Technical,
     and Tactical Performance. Frontiers in Sports and Active Living 8 (April 2026), 1813770. doi:10.3389/fspor.2026.1813770
[23] Bader Sabtan, Shi Cao, and Naomi Paul. 2022. Current Practice and Challenges in Coaching Esports Players: An
     Interview Study with League of Legends Professional Team Coaches. Entertainment Computing 42 (May 2022), 100481.
     doi:10.1016/j.entcom.2022.100481
[24] Benjamin T. Sharpe, Nicolas Besombes, Matthew R. Welsh, and Phil D.J. Birch. 2023. Indexing Esport Performance.
     Journal of Electronic Gaming and Esports 1, 1 (Jan. 2023), jege.2022–0017. doi:10.1123/jege.2022-0017
[25] Evelyn T S Tan, Katja Rogers, Lennart E. Nacke, Anders Drachen, and Alex Wade. 2022. Communication Sequences
     Indicate Team Cohesion: A Mixed-Methods Study of Ad Hoc League of Legends Teams. Proceedings of the ACM on
     Human-Computer Interaction 6, CHI PLAY (Oct. 2022), 1–27. doi:10.1145/3549488
[26] Israel Teoldo da Costa, Júlio Manuel Garganta da Silva, Pablo Juan Greco, and Isabel Mesquita. 2009. Tactical Principles
     of Soccer: Concepts and Application. Motriz : revista de educação física. UNESP 15, 3 (2009), 657–668.
[27] Michael Trotter, Viktor Gredin, Erica Kleinmann, Gustaf Wadenholt, and Joar Svennson. 2026. Decision-Making and
     Strategic Thinking in Esports. In The Psychology of Esports Performance. Routledge, London, 75–95.
[28] Michael Trotter, Joar Svensson, and Evelyn Tan. 2025. Goal Systems and Regulatory Processes in Esports: A Pilot Study
     on League of Legends Players. Journal of Electronic Gaming and Esports 3, 1 (2025), jege.2024–0048. doi:10.1123/jege.2024-
     0048
[29] Luís Vilar, Pedro T. Esteves, Bruno Travassos, Pedro Passos, Carlos Lago-Peñas, and Keith Davids. 2014. Varying
     Numbers of Players in Small-Sided Soccer Games Modifies Action Opportunities during Training. International Journal
     of Sports Science & Coaching 9, 5 (Oct. 2014), 1007–1018. doi:10.1260/1747-9541.9.5.1007
[30] Matthew Watson, David Smith, Jack Fenton, Ismael Pedraza-Ramirez, Sylvain Laborde, and Colum Cronin. 2022.
     Introducing Esports Coaching to Sport Coaching (Not as Sport Coaching). Sports Coaching Review 14 (Sept. 2022),
     1–20. Issue 2. doi:10.1080/21640629.2022.2123960
[31] Matthew Watson, Michael G. Trotter, Sylvain Laborde, and Thomas M. Leeder. 2025. “I Don’t Believe Any Qualifications
     Are Required”: Exploring Global Stakeholders’ Perspectives towards the Developmental Experiences of Esports Coaches.
     Education Sciences 15, 7 (July 2025), 858. doi:10.3390/educsci15070858
[32] Donald Lee Wharton. 2014. Expertise in Coaching Interceptive Sports: A Grounded Theory Model. Ph. D. Dissertation.
     The University of Queensland. doi:10.14264/uql.2015.106
[33] Bang Xia, Huiwen Wang, and Ronggang Zhou. 2019. What Contributes to Success in MOBA Games? An Empirical
     Study of Defense of the Ancients 2. Games and Culture 14, 5 (July 2019), 498–522. doi:10.1177/1555412017710599
[34] Amy X. Zhang and Pavan Naidu. 2024. The SIDO Performance Model for League of Legends. arXiv:2403.04873 [cs.LG]
     Preprint.




                                                                      , Vol. 1, No. 1, Article . Publication date: August 2026.
