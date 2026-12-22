<!-- source: library/preprints/arXiv/2026/2026 - An Energy-Based Model of Solo and Cooperative Cycling with Inverse Feasibility Analysis - Hinnen et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.27296 -->
<!-- authors: Zachary Hinnen, Alfredo Weitzenfeld -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# An Energy-Based Model of Solo and Cooperative Cycling with Inverse Feasibility Analysis

                                                An Energy-Based Model of Solo and
                                             Cooperative Cycling with Inverse Feasibility
arXiv:2612.27296v1 [eess.SY] 29 Oct 2026




                                                              Analysis
                                                           Zachary Hinnen, Alfredo Weitzenfeld
                                                     Email: zhinnen@usf.edu, aweitzenfeld@usf.edu

                                                                               Abstract
                                                    Competitive cycling performance depends strongly on how riders
                                                manage mechanical power under aerodynamic, gravitational, rolling-
                                                resistance, and physiological constraints. This paper presents an energy-
                                                based modeling framework for comparing solo and cooperative cycling
                                                by integrating wind-relative drag, terrain effects, drivetrain losses,
                                                drafting interactions, and cumulative mechanical energy expenditure.
                                                The framework is used in both a forward and inverse direction: the
                                                forward form estimates power and energy requirements under pre-
                                                scribed conditions, while the inverse form solves for speed, distance,
                                                or duration under fixed mechanical-energy budgets and physiological
                                                feasibility constraints. We evaluate solo and paceline configurations,
                                                examine deadline-constrained and energy-limited task scenarios, and
                                                compare model outputs against published laboratory and track-cycling
                                                benchmarks as literature-anchored magnitude checks rather than direct
                                                experimental validation. The results show that drafting and coordi-
                                                nated rider positioning can substantially reduce aerodynamic burden,
                                                shift total power demand, and expand the feasible speed–duration
                                                envelope under prescribed assumptions. Overall, the model provides a
                                                mechanically grounded framework for analyzing solo-versus-cooperative
                                                cycling energetics and establishes a basis for future extensions involving
                                                rider-specific pacing, rotations, and energy-aware multi-agent control.

                                           Keywords: cycling aerodynamics; drafting; energy drain model; critical
                                           power; inverse feasibility.

                                                                                    1
1     Introduction
Performance in competitive cycling is constrained by how effectively riders
regulate mechanical power under strong aerodynamic and physiological lim-
its. At racing speeds, aerodynamic losses dominate the resistive budget, so
comparatively small changes in posture, spacing, or local flow conditions can
produce meaningful shifts in the power required to sustain a given pace [1–5].
This sensitivity is particularly pronounced in cooperative disciplines such as
team pursuit, where required power can be redistributed across riders through
coordinated pull lengths, rider order, and drafting exposure [6, 7].
    A defining characteristic of road racing is the tension between isolated
and collective motion. Drafting and rotation strategies create an energy-
coupled setting in which tactical choices (e.g., cooperating in a paceline versus
committing to a solo move) alter both the instantaneous cost of locomotion
and the timing of fatigue accumulation [8–10]. More broadly, leadership
itself carries an energetic penalty in human groups, motivating repeated
role switching as a mechanism for sustaining group performance over time
[11]. Recent aerodynamic studies provide quantitative, position- and spacing-
dependent drag reductions under controlled conditions, enabling drafting to
be parameterized in a physically interpretable way rather than treated as an
abstract efficiency factor [12, 13].
    The same energy-conservation logic appears across biological collectives
and engineered formations, where individuals exploit wakes, flows, and coordi-
nated motion to reduce transport costs. Formation flight can yield measurable
energetic savings for followers [14], and theoretical and empirical work on
flocking highlights how collective order emerges from local interactions in
a fluid-mediated environment [15, 16]. Related optimization pressures are
evident in other competitive settings (e.g., pacing dynamics in horse racing)
[17] and in organismal evolution where energetic constraints shape viable
body sizes and life-history tradeoffs [18]. Motivated by these parallels, this
paper develops an energy-centric framework for comparing solo and coop-
erative cycling scenarios while keeping the discussion aligned with broader
multi-agent energy optimization themes [19–21].
    In this work, we make three modeling contributions. First, we formulate
a mechanical power model that integrates wind-relative aerodynamics, rolling
resistance, and gravitational load, with cooperative effects entering through a
drafting factor parameterized from reported drag fractions and spacing/yaw


                                       2
sensitivity [5, 12, 13]. Second, we build an inverse task-feasibility layer that
inverts these power/energy relations to answer race-relevant questions under
prescribed mechanical-energy budgets: the maximum constant speed for
completing a fixed distance, the maximum distance achievable over a fixed
time horizon, and budget-limited duration and range at a prescribed pace
under limited resources [22, 23]. Third, we compare the resulting power scaling
and inverse predictions against published race and laboratory benchmarks
as external consistency checks, with the goal of verifying that the computed
magnitudes remain within realistic cycling ranges [7, 24]. Beyond cycling,
these components provide a physics-grounded foundation for future extensions
in which energy-aware formation and role-allocation strategies are transferred
to other multi-agent platforms (e.g., robotic collectives) operating under
drag-dominated transport costs [21].


2    Literature Review
Research on competitive cycling has long emphasized aerodynamics as the
dominant determinant of performance and energy expenditure at racing
speeds. Early wind tunnel experiments established that aerodynamic drag
comprises the majority of resistive load once velocity rises above moderate
thresholds [1, 2]. Subsequent field and laboratory studies confirmed the
strong velocity dependence of aerodynamic losses and showed that reductions
in effective drag area through posture, equipment, and positioning yield
disproportionate performance gains [3–5]. More recent work combining wind
tunnel measurements with Computational Fluid Dynamics (CFD) has further
resolved rider–flow interactions in detail, reinforcing aerodynamics as the
primary driver of power demand under typical race conditions [12, 13].
    Drafting and cooperative formations amplify these aerodynamic advan-
tages by redistributing drag exposure across riders. Experimental studies
demonstrated that trailing riders experience substantial reductions in drag
and metabolic cost when positioned in the wake of others [1, 25]. Analytical
and simulation-based models refined these observations by incorporating rider
position, spacing, and formation geometry, showing that drafting benefit
decays with inter-rider distance and varies systematically across pacelines and
pelotons [8, 13, 26]. CFD and wind tunnel studies of closely spaced groups
further suggest that per-rider drag can approach roughly half of solo values
under favorable configurations, motivating cooperative race tactics grounded

                                       3
in aerodynamic workload sharing [12, 13].
    Building on these aerodynamic foundations, energy expenditure modeling
in cycling commonly uses force-based formulations that integrate aerodynamic
drag, rolling resistance, and gravitational effects to estimate power demand
across terrain and speed regimes [5, 27]. These models have been shown to
predict performance under controlled conditions and clarify how the relative
contribution of resistive forces shifts between flat and climbing scenarios [25].
As a result, pacing decisions can be translated into mechanical energy cost,
while drafting is naturally expressed as a reduction in effective aerodynamic
load [5, 8].
    Mechanical power estimates, however, are constrained by physiology:
riders exhibit a sustainable endurance intensity beyond which energetic cost
and fatigue increase nonlinearly, motivating extensions that incorporate
critical power, work capacity (W ′ ), and recovery dynamics [22]. Observations
from professional stage racing show that fatigue accumulates over time and
alters power profiles both within races and across successive stages [28]. In
track-cycling team pursuit, these constraints are explicitly operationalized by
models that manage the expenditure of work above critical power across pulls,
exchanges, and recovery intervals [7]. Beyond descriptive constraints, optimal
pacing has been formulated as a minimum-time optimal control problem
on hilly courses using individualized fatigue and recovery dynamics, with
switching structure and numerical solutions (e.g., dynamic programming) used
to compute near-optimal power/velocity trajectories [23]. Recent practitioner-
oriented work also proposes evidence-based W ′ -balance models that enable
real-time monitoring of W ′ during intermittent efforts and demonstrates how
these estimates can directly support pacing decisions in elite track cycling
contexts [29].
    To link aerodynamic interaction and physiological limits to competition
outcomes, researchers have developed computational and agent-based mod-
els of cycling that embed drafting, fatigue, and decision-making into race
dynamics. Early simulations demonstrated that cooperative and competi-
tive behaviors can emerge from simple rule sets when energy expenditure
and drafting are included [9]. Later models, including Ratamero’s MOPED
framework and related mathematical formulations, showed how peloton for-
mation, group sorting, and breakaway dynamics arise from heterogeneity in
rider capacity interacting with distance-dependent drafting benefit [26, 30].
Optimization-focused studies further examined when riders should cooperate
or attack, revealing trade-offs between drafting savings, fatigue accumulation,

                                       4
and remaining race distance [8, 31].
    In more structured settings, cooperative pacing has been treated as an
explicit optimization problem under athlete-specific constraints. Team pursuit
studies optimize team composition, rider ordering, and pacing to minimize
required power while respecting individual limits [6]. Recent analyses show
that optimal exchange timing depends strongly on each rider’s critical power
and W′ capacity, reinforcing fatigue-aware cooperation as a determining factor
in performance [32]. Empirical comparisons of solo versus tandem cycling
further indicate that aerodynamic coupling can be nonlinear, constraining
collective efficiency gains even when drafting is present [24]. Complementary
field instrumentation and sensing approaches improve estimation of real-
time power demand and aerodynamic variability under realistic conditions,
strengthening the link between model-based predictions and race environments
[33].
    Although cycling remains the motivating domain, energy-conservation
principles extend naturally to biological collectives and other drafting-based
sports, where individuals exploit wakes, flows, spacing, and role distribution
to reduce transport cost. Formation flight, flocking, peloton dynamics, and
vehicle platooning all demonstrate that collective motion can alter the en-
ergetic burden experienced by individual agents [34]. Related perspectives
emphasize that collective efficiency depends on system-level constraints and
role distribution, aligning with peloton-inspired interpretations that connect
capability thresholds to emergent group structure [35]. In adjacent applied
cycling contexts, electric and hybrid bicycle work further demonstrates that
sensing, routing, and learning-based energy management can trade off speed,
terrain variation, and resource constraints to reduce overall energy consump-
tion [33, 36]. Complementary decision-support approaches have also been
explored using deep reinforcement learning, where learned policies provide
targeted posture recommendations that improve speed with minimal added
physiological cost, illustrating how learning-based control can sit on top of
predictive cycling models [37].
    Energy-aware optimization in robotic collectives formalizes these same
principles by treating energy as a first-class constraint that shapes task
allocation, sensing, and formation control. In multi-robot coordination,
energy enters directly as a constrained objective: Notomista et al. cast
online task allocation as resilient constrained optimization that explicitly
minimizes energy while accommodating heterogeneity and feature failures
[38]. At the sensing layer, Yasin et al. reduce perception-related power

                                      5
draw through an “adaptive consciousness” scheme in which only a leader (or
small subset) actively senses and followers selectively enable sensors based
on shared state [39]. Similar budget-driven design appears in aerial swarms,
where Aznar et al. integrate pheromone-inspired motion with an analytical
energy model to predict deployment energy a priori and guide behavior
selection under autonomy limits [40], and in underwater swarm systems such as
CoCoRo that emphasize distributed cognition and state propagation to enable
scalable collective behavior under constrained resources [41]. At the formation
level, energy savings also reflect “share-the-lead” logic: truck platooning
studies show that periodic position changes can balance drag-induced fuel
consumption while limiting maneuver overhead [42], underwater inspection
swarms adapt formations based on battery state to prolong mission time [43],
and robust optimization over time can reduce costly formation switching [44].
Complementing these algorithmic approaches, aerodynamic formation design
work quantifies how spacing and layout choices deliver repeatable efficiency
gains [45]. Finally, numerical optimal-control methods provide a general
computational bridge between energy constraints and performance objectives:
direct transcription techniques such as Gauss pseudospectral collocation can
minimize completion time under fixed energy/power budgets by optimizing
the distribution of effort, and although demonstrated in cross-country skiing,
the same machinery transfers naturally to cycling time-trial pacing and inverse
energy-feasibility problems [46].


3     Mathematical Modeling: Energy Drain
      Model
To quantitatively compare solo and cooperative cycling dynamics, we formu-
late an Energy Drain Model as a structured mechanical-energy accounting
framework built from standard cycling power components. The model com-
bines aerodynamic drag, rolling resistance, gravitational load, drivetrain
correction, and cooperative drafting effects into a single forward power bal-
ance. This forward model is then paired with inverse feasibility calculations
that solve for speed, distance, or duration under prescribed mechanical-energy
budgets. Thus, the contribution is not the reinvention of the individual cycling
power terms, but their integration into a consistent solo-versus-cooperative
comparison framework with explicit inverse task-feasibility analysis. The


                                       6
model is constructed as a sequence of component expressions; to support
clarity and reproducibility, all physical, physiological, and control parameters
used throughout the model are summarized in Tables 1 and 2.

     Table 1: Symbol Definitions for the Energy Drain Model (Part I)

 Symbol Description
 ρ          Air density (kg/m3 )
 Cd A       Aerodynamic drag area of rider+bicycle (m2 )
 v          Rider ground speed (m/s) √︁
                                              2
 vrel       Apparent wind speed: v 2 + vwind      + 2vvwind cos ψ
 vwind      Ambient wind speed (m/s)
 m          Total mass of rider and bicycle (kg)
 g          Gravitational acceleration (m/s2 )
 θ          Road incline angle (rad)
 Crr        Coefficient of rolling resistance (dimensionless)
 ψ          Yaw angle between wind direction and travel direction
 d          Inter-rider gap (m)
 βi         Position-dependent drag fraction for rider i
 Ld         Characteristic drafting decay length (m)
 Φi (d, ψ) Effective aerodynamic drag multiplier for rider position
 n          Yaw-attenuation exponent
 Fdrag      Aerodynamic drag force (N)
 Fdrag,solo Solo drag force (N)
 Fdrag,i    Rider i drag force (N)
 Pdrag      Drag power demand (W)
 Paero      Aerodynamic power demand (W)
 Proll      Rolling-resistance power demand (W)
 Pgrav      Gravitational climbing power demand (W)
 Pmech      Total mechanical power demand before drivetrain losses
            (W)
 Ptotal     Total rider power requirement after drivetrain correction
            (W)
 ηdrive     Drivetrain efficiency (dimensionless)
 PCP        Critical Power (W)
 W′         Anaerobic work capacity (J or kJ)
Table 1 summarizes the symbols used in the Energy Drain Model, including aerodynamic,
mechanical, and drafting parameters.


                                         7
      Table 2: Symbol Definitions for the Energy Drain Model (Part II)

 Symbol      Description
 P (t)       Instantaneous power demand used in the CP/W ′ frame-
             work (W)
 E(T )       Cumulative mechanical energy expenditure up to time
             T (J)
 Dmax        Maximum distance under prescribed mechanical-energy
             budget
 tmax        Maximum feasible duration before exhaustion (s or h)
 Emax        Prescribed mechanical-energy budget for inverse calcu-
             lations (J or MJ)
 Θ           Fixed parameter set used in an inverse solve
 v⋆          Maximum constant speed under prescribed mechanical-
             energy budget (m/s or km/h)
 T⋆          Completion time at v ⋆ (s or h)
 Tmax        Maximum duration under prescribed speed and
             mechanical-energy budget (s or h)
Table 2 continues the symbol definitions used in the Energy Drain Model.


    Using these parameters, we define an energy drain formulation that cap-
tures the key differences between solo and cooperative cycling. In solo
configurations, riders experience the full aerodynamic drag and associated
power demand, whereas in drafting configurations the effective aerodynamic
term is adjusted by Φi based on rider position and spacing. The physiolog-
ical framework then provides a feasibility layer for interpreting whether a
mechanically possible demand is likely to be sustainable for a rider.

3.1      Aerodynamic Drag
Throughout the simulations, mechanical-energy feasibility is reported sepa-
rately from physiological feasibility: a scenario satisfying a prescribed energy
budget is not automatically interpreted as rider-sustainable. All governing
equations are based on well-established cycling physics and biomechanics,
including aerodynamic drag, rolling resistance, gravitational effects on inclined
terrain, and fatigue models drawn from prior experimental studies.




                                          8
3.1.1   Relative Wind Speed
Aerodynamic drag depends on the wind speed relative to the rider, not on
ground speed alone. Where an ambient wind of magnitude vwind acts at yaw
angle ψ relative to the direction of travel, the apparent wind speed is given
by the vector norm
                            √︂
                                    2
                     vrel = v 2 + vwind  + 2 v vwind cos ψ.                (1)
In the special case of still air (vwind = 0), Eq. (1) reduces to vrel = v.

3.1.2   Aerodynamic Drag Force
The aerodynamic drag force acting on a cyclist is modeled as
                                        1         2
                              Fdrag =     ρ Cd A vrel .                      (2)
                                        2
This quadratic drag formulation is standard for bluff bodies moving through air
and has been extensively validated in cycling biomechanics and performance
modeling [3, 5]. The parameters ρ and Cd A capture environmental and rider–
bicycle aerodynamic properties, while the dependence on velocity squared
reflects inertial air resistance. Importantly, drag depends on the relative wind
speed vrel rather than ground speed, requiring explicit treatment of wind
effects [12, 21].

3.1.3   Aerodynamic Power
The instantaneous power required to overcome aerodynamic drag is
                                             1         2
                        Pdrag = Fdrag v =      ρ Cd A vrel v,                (3)
                                             2
This expression follows directly from the definition of mechanical power as
force multiplied by velocity and represents the rate at which work must be
performed against air resistance. In still air (vrel = v), the equation reduces
to the familiar cubic relationship Pdrag ∝ v 3 , which has been experimentally
validated in cycling power models [5]. The strong velocity dependence of
aerodynamic losses causes drag to dominate total power demand at moderate
to high speeds, making even small reductions in effective drag area dispropor-
tionately beneficial [3]. Because drag depends on apparent wind speed rather

                                         9
than ground speed, environmental wind conditions directly influence power
requirements, reinforcing the advantage of drafting and cooperative riding
strategies [1, 12].

3.2     Drafting Effects
3.2.1   Position-Based Drafting Reduction
The aerodynamic drag experienced by a rider within a formation depends
strongly on their position relative to the lead rider. We model this effect as

                              Fdrag,i = βi Fdrag,solo ,                        (4)

where Fdrag,solo is the drag force the rider would experience when riding alone
at the same speed, and βi ∈ (0, 1] is a position-dependent drag reduction
factor. By definition, β1 ≈ 1 for the lead rider, while trailing riders experience
progressively smaller values of βi . Wind-tunnel and field studies consistently
report substantial drag reductions for sheltered riders, with typical reductions
of 20–40% depending on position within a paceline or group [1, 13]. This
formulation provides a compact, discrete approximation of drafting benefit
that is well suited to modeling structured formations such as pacelines and
team time trials.

3.2.2   Composite Drafting Factor
To capture the combined influence of rider position, inter-rider spacing, and
wind direction, we define the composite drafting factor:

                     Φi (d, ψ) = 1 − (1 − βi ) e−d/Ld cosn ψ                   (5)

where d is the wheel-to-wheel inter-rider gap (m), Ld = 1.0 m is the character-
istic wake-decay length, ψ is the yaw angle, and n = 2 is the yaw-attenuation
exponent [13].
    Equation (5) satisfies three physical requirements: as d → 0, Φi → βi ,
recovering the empirically tested drag fraction; as d → ∞, Φi → 1.00,
representing full solo drag; and the cosn ψ factor attenuates drafting benefit
under crosswind conditions, reducing maximum benefit by less than 1% at
ψ = 5◦ and by 25% at ψ = 30◦ [12, 13]. When d is small and ψ ≈ 0, Φi ≈ βi
and Eq. (5) reduces to Eq. (4); the full form is used whenever gap or crosswind
variability must be represented.

                                         10
Table 3: Composite drafting factor Φi (d, ψ) for ψ = 5◦ , Ld = 1.0 m, n = 2.
Values approach the empirical βi at close contact and converge to 1.00 as gap
increases. Φ1 = 1.00 at all gaps by definition.

        Gap d (m)        Position 2               Position 3             Position 4
           0.2              0.838                   0.756                    0.675
           0.5              0.880                   0.819                    0.759
           1.0              0.927                   0.891                    0.854
           2.0              0.973                   0.960                    0.946
           5.0              0.999                   0.998                    0.997


3.3      Mechanical Power Requirements
Aerodynamic power typically dominates at moderate to high speeds on
flat terrain, while gravitational and rolling resistance contributions become
increasingly important on inclines or at lower speeds [3, 5]. Separating
these contributions allows cooperative effects such as drafting to be applied
selectively to the components they physically influence.

3.3.1    Full Instantaneous Mechanical Power
All resistive contributions are combined in the full mechanical power balance:
                                           2
          Pmech (t) = Φi (d, ψ) · 12 ρCd Avrel v + mgv sin θ + Crr mgv cos θ             (6)
                      ⏞          ⏟⏟            ⏞ ⏞ ⏟⏟ ⏞ ⏞           ⏟⏟     ⏞
                          aerodynamic term          gravitational   rolling resistance


The aerodynamic term is the only component scaled by Φi ; gravitational and
rolling-resistance terms remain unchanged regardless of group configuration,
consistent with validated cycling power models [5]. Solo and cooperative
scenarios are therefore compared by modifying only the drafting factor while
holding terrain-dependent terms fixed.

3.4      Physiological Constraints: Critical Power
         Framework
While the preceding sections define the mechanical power required to sustain a
given speed under aerodynamic, drafting, and terrain effects, mechanical feasi-
bility alone does not ensure physiological sustainability. Human power output

                                             11
is constrained by metabolic limits that restrict both the magnitude and dura-
tion of exertion. To capture these constraints in a physiologically grounded
manner, we adopt the Critical Power (CP) framework, which separates sustain-
able and unsustainable exercise intensities based on experimentally validated
fatigue thresholds [22, 28].

3.4.1   Instantaneous Power Demand
The interface between the mechanical and physiological models is defined by
                               P (t) = Ptotal (t),                          (7)
where Ptotal (t) is the total mechanical power requirement computed from
aerodynamic drag, rolling resistance, gravitational load, drafting effects,
and drivetrain efficiency. This definition ensures that physiological limits act
directly on the same power signal governing motion, rather than on an abstract
fatigue variable. As a result, environmental conditions and cooperative effects
influence physiological strain exclusively through their impact on required
mechanical power [5, 27].

3.4.2   Anaerobic Work Capacity Depletion
Physiological fatigue is modeled through depletion of the finite anaerobic
work capacity W ′ , governed by
                             {︄
                               −(P (t) − PCP ), P (t) > PCP ,
                  Ẇ ′ (t) =                                           (8)
                               0,               P (t) ≤ PCP ,
where PCP denotes the rider’s Critical Power. When power demand exceeds
PCP , the surplus is drawn from W ′ , leading to progressive exhaustion. This
formulation reflects the well-established hyperbolic power–duration relation-
ship observed in endurance physiology and replaces phenomenological fatigue
multipliers with a finite-capacity mechanism [22, 25]. Drafting and terrain
effects influence W ′ depletion indirectly by modulating P (t).

3.4.3   Time to Exhaustion Above Critical Power
For constant power output above Critical Power, the maximum sustainable
duration is given by
                                      W′
                            tmax =         .                        (9)
                                   P − PCP

                                       12
This expression quantifies the trade-off between exertion intensity and dura-
tion, with higher power surpluses leading to faster exhaustion. In the context
of cooperative cycling, this equation characterizes the limited duration of front
pulls, attacks, or breakaway efforts, and explains why riders must periodically
return to drafting positions to recover [8, 9].

3.4.4   Sustainable Speed Condition
Long-term sustainable motion is constrained by the inequality

                           Ptotal (v, θ, ψ, N ) ≤ PCP ,                     (10)

which implicitly defines the maximum sustainable speed under given terrain,
wind, and group configurations. Because Ptotal depends on drafting through
Φi (d, ψ), cooperative riding allows riders to sustain higher speeds while re-
maining below their physiological threshold. This condition formalizes the
energetic benefit of drafting and provides a natural boundary between steady
endurance riding and fatigue-driven transient efforts [1, 13].

3.5     Cumulative Energy and Distance
The preceding sections define the instantaneous mechanical power required
to sustain a given motion under aerodynamic, drafting, and terrain effects,
subject to physiological feasibility constraints. To evaluate strategies over
extended time horizons, such as solo pacing versus cooperative riding, we
introduce a cumulative energetic accounting that integrates instantaneous
power demand over time.

3.5.1   Cumulative Energy Expenditure
Cumulative energy expenditure up to time T is defined as
                                ∫︂ T
                        E(T ) =      Ptotal (τ ) dτ,                        (11)
                                      0

where Ptotal (t) is the total power output requirement of the rider obtained from
the mechanical power model. The integration bounds [0, T ] represent the full
duration of the considered effort, with T corresponding either to a prescribed
race segment duration or to the physiologically determined exhaustion time.


                                          13
Equation (11) therefore accumulates all instantaneous power demands over
the interval of motion, converting a time-varying power profile into a total
energetic cost that can be directly compared across different pacing, drafting,
or cooperative strategies. While energy accumulates whenever power is
produced, the maximum attainable value of T is governed by physiological
feasibility, as determined by the rider’s ability to sustain the required power
output over time.

3.5.2   Maximum Distance Before Exhaustion
The maximum distance traversable before exhaustion is defined as
                                 ∫︂ tmax
                        Dmax =           v(t) dt,                             (12)
                                        0

where v(t) denotes the rider’s ground speed and tmax is the maximum feasible
duration over which the prescribed speed profile can be maintained. The
upper integration limit tmax is not fixed, but is determined by the rider’s ability
to sustain the required mechanical power demand over time. Equation (12)
therefore converts a feasible motion in time to a spatial performance measure,
allowing direct comparison of how different pacing or cooperative strategies
translate into achievable distance before exhaustion. Under constant-speed
conditions, this expression reduces to Dmax = v tmax , while in general it
accommodates variable-speed profiles arising from terrain, drafting transitions,
or control policies.
    Together, Eqs. (11) and (12) complete the energy model by linking in-
stantaneous mechanical demands and physiological feasibility to race-scale
performance outcomes. Drafting and cooperative riding reduce aerodynamic
power demand, thereby lowering the rate of energy accumulation and shift-
ing operating points toward sub-threshold regimes. This dual effect both
decreases total energy expenditure and increases feasible duration, providing
a quantitative explanation for the performance advantages of cooperative
cycling strategies observed in pelotons and team time trials.




                                        14
4      Empirical Parameterization
4.1     Drafting Efficiency Parameterization
At elite racing speeds, aerodynamic drag dominates total mechanical power
demand, making drafting the primary mechanism for reducing energy expen-
diture. While the analytical model represents drafting through the effective
multiplier Φi (d, ψ), empirical studies consistently report position-dependent
reductions in aerodynamic drag that fall within well-defined ranges. Repre-
sentative drag fractions for elite cyclists are summarized in Table 4.

    Table 4: Representative Aerodynamic Drag Fractions for Elite Cyclists

     Rider Position    βi (Range)     Approx. Aero Power Reduction
       1 (Leader)          1.00                    0%
           2           0.75 – 0.85              15 – 25%
           3           0.65 – 0.75              25 – 35%
           4           0.55 – 0.65              35 – 45%
       5+ (Inner)      0.50 – 0.60              40 – 50%

The ranges reflect measurements reported across field experiments, wind-
tunnel tests, and computational fluid dynamics analyses. Early field studies by
Kyle demonstrated aerodynamic power savings of approximately 20–40% for
riders positioned behind a leader, depending on formation density and speed
[1]. More recent wind-tunnel and CFD studies by Blocken et al. quantified
position-specific drag ratios in team time-trial formations, reporting drag
fractions approaching 0.50–0.60 for riders embedded deeper within the group
[13]. These results consistently show diminishing marginal benefit beyond the
first several riders, as wake sheltering saturates. Figure 1 presents a schematic
four-rider paceline showing how aerodynamic exposure changes with rider
position.




                                       15
Figure 1: Conceptual aerodynamic interpretation of four riders in a single
paceline. The streamline coloring is schematic: warmer colors denote more
disturbed, higher-drag flow and cooler colors denote smoother, more sheltered
flow. This figure provides the physical intuition behind the position-dependent
drafting fractions used later in the model.

4.1.1   Spacing and Yaw Sensitivity
In the proposed formulation, inter-rider spacing d and yaw angle ψ enter the
model through Φi (d, ψ) (Eq. 5), which modulates the effective aerodynamic
drag experienced by a sheltered rider. These quantities do not introduce
additional force components; instead, they parameterize how rapidly drafting
benefits diminish as riders separate longitudinally or as crosswind conditions
disrupt wake alignment. Their influence propagates directly into the aerody-
namic portion of the mechanical power requirement and, by extension, into
total power demand.




                                      16
Table 5: Empirical Spacing and Yaw Values Used to Instantiate Drafting
Sensitivity

                      Parameter          Value / Range
               Inter-rider spacing d (m)    0.15 – 1.0
                Extended spacing d (m)      1.0 – 5.0
                  Yaw angle ψ (deg)          0◦ – 5 ◦
               Wake decay length Ld (m)        O(1)

    The spacing ranges in Table 5 represent different drafting regimes. Elite
riders commonly maintain wheel-to-wheel gaps of approximately 0.1–0.3 m,
where aerodynamic sheltering is near maximum. To account for realistic
fluctuations caused by speed variation, fatigue, and rider positioning, the
model uses a broader effective drafting range of 0.15–1.0 m. Experimental and
computational studies show that drag reduction decreases substantially with
increasing separation, motivating an extended spacing interval of 1.0–5.0 m
to capture the transition from effective wake sheltering to isolated riding.
    Yaw angles of 0◦ –5◦ represent mild crosswind conditions that reduce
drafting effectiveness. The model therefore treats yaw as a modifier that
decreases achievable drag savings as flow alignment deteriorates.


5       Simulations and Results
5.1     Power and Energy Evaluation
To demonstrate how the model quantifies energy differences between solo and
cooperative riding, an illustrative steady-state example comparing a single
cyclist to a four-rider paceline is presented under nontrivial environmental
conditions. All cases share identical wind and terrain conditions, with co-
operative effects entering exclusively through the aerodynamic term via the
drafting factor.

5.1.1    Simulation Assumptions.
We consider a steady segment with mild climb and mild crosswind. Rep-
resentative parameters are: ρ = 1.225 kg/m3 , Cd A = 0.30 m2 , m = 75 kg,
Crr = 0.004, g = 9.81 m/s2 , ηdrive = 0.97. The road incline is set to θ = 0.03
(approximately 3% grade). A wind of magnitude vwind = 3 m/s is assumed at

                                      17
yaw angle ψ = 5◦ relative to the rider heading. The target ground speed is
fixed at v = 12.5 m/s (45 km/h). For the four-rider paceline, drag fractions
are instantiated as β1 = 1.00, β2 = 0.80, β3 = 0.70, and β4 = 0.60.

5.1.2   Relative Wind Speed and Yaw-Attenuated Drafting.
Aerodynamic drag depends on the apparent wind speed computed via Eq. (1):
              √︁
        vrel = (12.5)2 + (3.0)2 + 2(12.5)(3.0) cos 5◦ = 15.491 m s

Yaw attenuation enters through Φi (d, ψ) (Eq. 5) via the cosn ψ factor. At
ψ = 5◦ , cos2 (5◦ ) = 0.992, so yaw reduces maximum drafting benefit by less
than 1% in this example — justifying the previous practice of absorbing mild
yaw into the βi values. The corrected formulation handles this continuously
and consistently for all yaw angles.

5.1.3   Baseline Aerodynamic, Rolling, and Gravitational Power.
The aerodynamic power required for a solo rider under wind is
                 1      2      1
     Paero,solo = ρCd Avrel v = (1.225)(0.30)(15.492 )(12.5) = 551.4 W.
                 2             2
Rolling resistance contributes

     Proll = Crr mgv cos θ = (0.004)(75)(9.81)(12.5) cos(0.03) = 36.8 W,

and climbing power contributes

         Pgrav = mgv sin θ = (75)(9.81)(12.5) sin(0.03) = 275.6 W.

The mechanical and drivetrain-corrected total power follow as
                                                           Pmech
              Pmech = Paero + Proll + Pgrav ,   Ptotal =          .
                                                           ηdrive

Why baseline power is high under wind and grade. The baseline
segment is intentionally a high-demand condition: a 3% incline (θ = 0.03) and
mild crosswind/headwind (vwind = 3 m s, ψ = 5◦ ) evaluated at v = 45 km h.
Under these assumptions, vrel = 15.491 m s, giving Paero,solo = 551.2 W while
the incline contributes Pgrav = 275.9 W; rolling resistance is comparatively

                                       18
small (Proll = 36.8 W) [5]. Importantly, drafting scales only the aerodynamic
component, so even deep drafting positions cannot reduce Pgrav or Proll .
   Using CP = 380 W and W ′ = 20,000 J from [7], all configurations in this
scenario exceed CP substantially. The W ′ -limited durations are: Solo 0.65 min,
Pos. 2 0.84 min, Pos. 3 0.98 min, Pos. 4 1.18 min, rotation-avg 0.87 min. This
scenario therefore represents a short high-intensity segment only — it is not
a valid basis for multi-hour predictions [12, 13].

5.1.4      Configuration Cases
Case A: Solo Rider. With no drafting, the aerodynamic term remains
unmodified:

                   Pmech,solo = 551.4 + 36.8 + 275.6 = 863.8 W,

yielding
                                             863.8
                             Ptotal,solo =         = 890.5 W.
                                              0.97

Case B: Four-Rider Paceline with Fixed Positions. Drafting scales
only the aerodynamic component. For rider i,
                                                          Paero,i + Proll + Pgrav
             Paero,i = βi Paero,solo ,       Ptotal,i =                           .
                                                                   ηdrive
Substituting the representative drag fractions yields

                           (1.00)(551.4) + 36.8 + 275.6
                Ptotal,1 =                              = 890.5 W,
                                       0.97
                           (0.80)(551.4) + 36.8 + 275.6
                Ptotal,2 =                              = 776.8 W,
                                       0.97
                           (0.70)(551.4) + 36.8 + 275.6
                Ptotal,3 =                              = 720.0 W,
                                       0.97
                           (0.60)(551.4) + 36.8 + 275.6
                Ptotal,4 =                              = 663.1 W.
                                       0.97
Because rolling and gravitational terms are unaffected by drafting, the mag-
nitude of savings is governed primarily by the aerodynamic fraction of the
total power demand, which increases under stronger wind.


                                               19
Case C: Four-Rider Paceline with Constant Rotation. If riders
rotate such that each spends an equal fraction of time in each position, the
time-averaged power per rider becomes
                    4
                1 ∑︂            1
    P total =         Ptotal,i = (890.5 + 776.8 + 720.0 + 663.1) = 762.6 W.
                4 i=1           4

This illustrates that cooperative benefit grows as aerodynamic power occupies
a larger share of the total demand (e.g., under wind), while climbing segments
reduce the relative impact of drafting because Pgrav is unaffected by wake
sheltering. Accordingly, the configuration powers in Sec. 5.1.4 (solo: 890.5 W;
Pos 4: 663.1 W at 45 km/h under wind and 3% grade) should be interpreted
as a high-load segment rather than a typical steady-state racing demand.
For comparison, published 4-km track team pursuit data report that lead
riders typically sustain approximately 550–650 W at ∼ 60 km/h, while mean
team power across all positions is approximately 425–460 W [7]. These
magnitudes align most closely with the deeper drafting and rotation-averaged
requirements in our race-realistic track calibration (Sec. 5.1.5), whereas the
wind+grade baseline remains more demanding due to the added gravitational
term and increased vrel .

5.1.5   Race-Realistic Segment Calibration
To check whether the mechanical model produces race-scale magnitudes, we
compare model-predicted positional power demands in a four-rider formation
to published track team pursuit power profiles.

Calibration setting and model evaluation. We evaluate a track-like
segment (flat, negligible wind) so that θ = 0 and vrel = v. All parameters
match the baseline model: ρ = 1.225 kg/m3 , Cd A = 0.30 m2 , m = 75 kg,
Crr = 0.004, g = 9.81 m/s2 , and ηdrive = 0.97. Drafting is instantiated via
β1 = 1.00, β2 = 0.80, β3 = 0.70, β4 = 0.60, with rotation-average β̄ = 0.775.
At a representative track speed v = 14.5 m/s (52.2 km/h), model power is
computed as
              βi Paero,solo + Proll                 1
 Ptotal,i =                         ,   Paero,solo = ρCd Av 3 ,   Proll = Crr mgv.
                     ηdrive                         2



                                           20
Table 6: Model–Literature Comparison: Track Team Pursuit Powers and
Laboratory Power Benchmarks

 Quantity             Literature (INT)               Literature (NAT/REG)
 Mean power (W)              501                             463–471
 Lead rider power (W)        658                             609–613
 Position 2 power (W)        446                             422–423
 Position 3 power (W)        405                             370–372
 Position 4 power (W)        426                             381–392
                             Literature values from [7].

 Quantity            Solo (mean ± SD)                  Tandem (mean ± SD)
 Max power (1 s)        895 ± 203 (W)                      830 ± 268 (W)
 Mean power (30 s)      634 ± 151 (W)                      607 ± 162 (W)
 Mean power (10 min)     282 ± 80 (W)                      257 ± 66 (W)
                            Laboratory values from [24].

           Quantity                     Model (This Work)
           Mean power (rotation avg, W)        492
           Lead rider power (Pos 1, W)         622
           Position 2 power (W)                505
           Position 3 power (W)                448
           Position 4 power (W)                391

Table 6 description: The top block reports race-scale team pursuit power de-
mands by position for international (INT) and national/regional (NAT/REG)
squads [7]. The middle block reports laboratory solo/tandem power bench-
marks (short-duration maximal output and 10-min mean pacing) in trained
cyclists unfamiliar with tandem riding [24]. The bottom block reports model-
predicted powers computed under flat/no-wind conditions at 52.2 km/h using
the unified mechanical power formulation and the same position-based draft-
ing fractions β1 –β4 . The model fractions represent aerodynamic sheltering
assumptions applied only to the aerodynamic portion of the power balance,
whereas the literature values are race-averaged power outputs observed during
dynamic cooperative events. The model should be interpreted as a controlled
aerodynamic comparison, while the literature values reflect the combined
effects of drafting, pacing, rider exchanges, recovery ability, and event-specific
coordination.


                                        21
Figure 2: Track team pursuit power by position. The figure visualizes the same
race-scale comparisons reported in Table 6 by plotting model-predicted powers
against the published international (INT) and national/regional (NAT/REG)
ranges for mean power, lead-rider power, and sheltered positions. The direct
position-based format makes it clear that the model is closest to the INT
mean and lead-rider values, while the deeper drafting positions approach the
broader NAT/REG range.

Power comparison discussion. Table 6 shows that the model reproduces
track-scale power magnitudes most closely relative to the INT team pursuit
values. The model’s leader power (622 W) is within ∼ 6% of the INT lead value
(658 W), and the rotation-average power (492 W) is within ∼ 2% of the INT
mean (501 W), confirming the model captures the correct overall race-scale
demand under track-appropriate conditions. At the intermediate sheltered
positions the model is somewhat higher than NAT/REG values, which is
expected: β2 , β3 , and β4 are steady-state aerodynamic fractions applied at
a single constant speed, producing a monotonic power reduction, whereas
published pursuit values are whole-race means shaped by rider exchanges,
relief phases, and athlete-specific pacing. Positions 3 and 4 in the literature
are therefore not determined by aerodynamic shelter alone, and the deeper-


                                      22
position values should not be expected to align on a one-to-one basis. The
primary validation evidence is the agreement at the mean and lead-rider
level; the intermediate positions are bounded consistency checks that remain
physically plausible.
    The laboratory benchmark from [24] provides an independent check on
the model’s absolute power scale rather than its drafting efficiency. The
reported 30-s mean powers (∼ 607–634 W) and 1-s peak powers (∼ 830–
895 W) are consistent with the upper-end demands the model produces under
high-load conditions. The 10-min tandem results show lower mean power
with no change in gross efficiency, indicating that coordination costs reduce
cooperative output below the aerodynamic ceiling the model captures. The
tandem data therefore represents a lower bound on cooperative performance,
not a direct drafting-efficiency comparison.

5.1.6   Time-Constrained Completion
All time-constrained results below use the same simulation assumptions and
parameter values as the preceding worked-through example (mild climb, mild
crosswind, and the same instantiated drafting fractions β1 –β4 ). In contrast
to the constant-speed cases, we now fix the task distance and vary only the
completion time T (i.e., the deadline). For a fixed distance D and deadline T ,
the required average speed is v = D/T , and the required energy is computed
from Ereq = Ptotal (v) T .

Race Parameters. Task distance D = 160.9 km (100 miles). Deadlines
set to T ∈ {5.0, 5.5, 6.0} h under steady-segment assumptions (θ = 0.03,
vwind = 3 m s, ψ = 5◦ ). Corresponding average speeds are v = D/T ∈
{32.2, 29.3, 26.8} km h.




                                      23
  Table 7: Deadline feasibility for a 100-mile task with Ereq = Ptotal × T .

   Deadline      Config.              v (km h)      Ptotal (W)    Ereq (MJ)
                 Solo / Pos. 1           32.2          472            8.49
                 Position 2              32.2          423            7.62
      5.0 h      Position 3              32.2          399            7.19
                 Position 4              32.2          375            6.75
                 Rotation avg.           32.2          417            7.51
                 Solo / Pos. 1          29.3           400           7.92
                 Position 2             29.3           362           7.17
      5.5 h      Position 3             29.3           343           6.79
                 Position 4             29.3           324           6.41
                 Rotation avg.          29.3           357           7.07
                 Solo / Pos. 1           26.8          346            7.47
                 Position 2              26.8          315            6.81
      6.0 h      Position 3              26.8          300            6.48
                 Position 4              26.8          284            6.14
                 Rotation avg.           26.8          311            6.73
   Bold 5.5 h row highlights the selected comparison scenario used in the discussion.


Deadline feasibility summary. Table 7 shows that deadline tightness deter-
mines whether drafting is a performance advantage or a physiological necessity.
At the 6.0 h deadline (v = 26.8 km h), all configurations including the solo
rider fall below CP , so the task is physiologically sustainable regardless of
formation. At 5.5 h (v = 29.3 km h), the solo rider reaches 105% of CP
and exhausts W ′ in approximately 17 minutes, making the task infeasible
alone, while Positions 2–4 and the rotation average all remain sub-CP and
indefinitely sustainable. At 5.0 h (v = 32.2 km h), only Position 4 clears the
threshold; all other configurations are W ′ -limited within 4-17 minutes. The
5.5 h deadline is therefore the critical operating point in this scenario: it is
the speed at which cooperative riding converts a physiologically infeasible
solo effort into a sustainable team one, which is the clearest quantitative
expression of the drafting benefit the model produces.




                                          24
5.2     Energy-Constrained Inverse Scenarios
5.2.1   Inverse Formulation and Definitions
To complement the forward mapping from parameters to power/energy, we
also perform inverse calculations in which an energy budget is prescribed and
parameters such as speed, time, or distance are solved for. These inversions use
the same drivetrain-corrected power demand Ptotal (·) defined in the
                                                                  ∫︁ t mechanical
formulation, and the same cumulative energy definition E(t) = 0 Ptotal (τ ) dτ .

Constant-parameter shorthand. We use Θ to denote the set of parame-
ters held fixed during a given inverse solve, including aerodynamic, terrain,
wind, and formation quantities. In particular,
        Θ△{ρ, Cd A, m, Crr , g, ηdrive , θ, vwind , ψ, Φdraft (i, d, N, ψ)}.   (13)
Ptotal (v; Θ) is interpreted as the total rider power required at ground speed v
under fixed conditions Θ.

Energy for a constant-speed segment. For a steady segment traveled
at constant speed v over distance D, the duration is T =∫︁D/v and Ptotal (v; Θ)
                                                               t
is constant over the segment. Substituting into E(t) = 0 Ptotal (τ ) dτ gives
                  ∫︂ T
                                                                         D
     E(D, v; Θ) =      Ptotal (v; Θ) dt = Ptotal (v; Θ) T = Ptotal (v; Θ) . (14)
                    0                                                    v
Equation (14) is the core relation used to invert energy constraints into speed,
time, or distance.

Inverse-A: Maximum speed to complete a fixed distance under
energy budget Given a target distance D and available energy Emax , the
maximum constant speed v ⋆ is given by
                                               D
                            Ptotal (v ⋆ ; Θ)      = Emax .                     (15)
                                               v⋆
by defining a scalar as f (v) = 0 and using one-dimensional root finding over
an interval [vmin , vmax ]. Once v ⋆ is obtained, the fastest completion time
follows directly from kinematics:
                                               D
                                     T⋆ =         .                            (16)
                                               v⋆
                                          25
Inverse-B: Maximum distance under energy budget at prescribed
speed Given a constant speed v and energy budget Emax , rearranging (14)
yields the maximum achievable distance
                                               Emax v
                          Dmax (v; Θ) =                    .               (17)
                                             Ptotal (v; Θ)
The corresponding maximum duration at that speed is
                                      Dmax      Emax
                      Tmax (v; Θ) =        =               .               (18)
                                       v     Ptotal (v; Θ)

Inverse-C: Speed and distance over a fixed time horizon If a time
horizon T is specified (e.g., a segment or pull duration), the energy constraint
becomes
                              Emax = Ptotal (v ⋆ ; Θ) T,                    (19)
which can again be solved for v ⋆ by one-dimensional root finding. The
achievable distance is then
                              D⋆ = v ⋆ T.                          (20)

                     Table 8: Inverse-Solution Symbols

             Symbol          Definition                     Scenario
               v⋆        Max budgeted speed               Fixed D or T
               T⋆            Time at v ⋆                    Fixed D
              Tmax      Max budgeted duration                Fixed v
              Dmax      Max budgeted distance             Fixed v or T

Table 8 summarizes the inverse quantities used in the prescribed mechanical-
energy-budget scenarios. Here, “budgeted” means determined by the imposed
mechanical-energy constraint Emax under the fixed assumptions Θ, not neces-
sarily by full physiological sustainability.

5.2.2   Fixed-Distance: Energy-Budget-Limited Completion Speed
The mechanical energy budget Emax is derived directly from the Critical Power
framework rather than assigned arbitrarily. For a sub-threshold sustained
effort at fraction α of CP over duration T :
                       Emax = α CP · T,            α ∈ (0, 1)

                                        26
Table 9: Physiologically grounded Emax values used across the inverse sce-
narios. Each budget represents externally delivered mechanical work derived
from a prescribed fraction of CP = 380 W sustained over the corresponding
duration. The 3.6 MJ long-endurance value is used for the fixed-distance and
fixed-time scenarios; 2.0 MJ is used for the fixed-speed table.

    Scenario                      α            T        P̄ (W)      Emax (MJ)
    1.5 h criterium             0.90          1.5 h      342           1.847
    3.0 h road race             0.82          3.0 h      312           3.365
    Long endurance              0.66          4.0 h      250           3.600


    The budgets in Table 9 span high-intensity criterium efforts through
long-endurance scenarios and represent externally delivered mechanical work
rather than metabolic energy expenditure. Because gross mechanical efficiency
imperfectly converts metabolic input to external work, the corresponding
metabolic expenditure is substantially larger than the mechanical budget and
is not reported here. The inverse scenarios should therefore be interpreted as
mechanically and physiologically bounded workload cases under prescribed
fractions of CP , not as direct fueling-rate estimates. The long-endurance value
of 3.6 MJ is used for Scenario A below, as it best represents the sustained
demand of a 100-mile fixed-distance task.

Scenario A. Given a fixed task distance D, the maximum constant speed
v ⋆ satisfying the energy constraint Ptotal (v ⋆ ; Θ) · D/v ⋆ = Emax is solved numer-
ically, with the corresponding completion time T ⋆ = D/v ⋆ . All configurations
are evaluated under flat, no-wind conditions so that the aerodynamic term
is the sole source of variation between rider positions, isolating the drafting
effect cleanly.




                                         27
Table 10: Energy-limited completion speed under Emax = 3.6 MJ, flat, no
wind. All 100-mile entries are sub-CP . At 75 miles the required speed rises
sufficiently that deeper drafting positions exceed CP and become W ′ -limited;
those entries represent attainable speeds under intermittent pacing only.

  Distance    Config.         v ⋆ (km h)     T ⋆ (h)   P (W)      CP status
              Solo / Pos. 1      36.4         4.42      226    Sub-CP (60%)
              Position 2         40.7         3.96      253    Sub-CP (67%)
   100 mi     Position 3         43.5         3.70      270    Sub-CP (71%)
              Position 4         47.0         3.43      292    Sub-CP (77%)
              Rotation avg.      41.3         3.90      257    Sub-CP (68%)
              Solo / Pos. 1      42.8         2.82      355    Sub-CP (93%)
              Position 2         47.9         2.52      397      W ′ 20 min
    75 mi     Position 3         51.2         2.36      424      W ′ 8 min
              Position 4         55.3         2.18      458      W ′ 4 min
              Rotation avg.      48.6         2.48      403      W ′ 15 min


    At 100 miles, all configurations remain comfortably below CP , with mean
powers ranging from 226 W for the solo rider (60% of CP ) to 292 W for
Position 4 (77% of CP ). The drafting benefit manifests entirely as a speed
advantage at identical mechanical cost: Position 4 completes the distance
29% faster than the solo rider (3.43 h vs. 4.42 h), and the rotation-average
case sits 14% faster (3.90 h), reflecting the time-averaged benefit of shared
lead duty. At 75 miles the required speeds are higher, and the CP boundary
becomes binding for most cooperative configurations. The solo configuration
remains sub-CP at 93% of CP, while the rotation-average case sits slightly
above threshold and is therefore W’-limited to approximately 15 minutes at
the reported power. Positions 2–4 also exceed CP and should be interpreted
as upper-bound speed estimates under intermittent-effort pacing rather than
steady-state predictions.

5.2.3   Fixed-Time: Maximum Achievable Distance
Scenario B. For a fixed horizon T , we solve for the maximum constant
speed v ⋆ that satisfies the energy constraint over the full duration and report
Dmax = v ⋆ T . Under Emax = 3.6 MJ (flat, no wind):



                                        28
Table 11: Maximum achievable distance, Emax = 3.6 MJ, flat/no-wind. All
entries sub-CP . Drafting extends range by 17–18% at each time horizon.

        Time     Config.               v ⋆ (km h)      Dmax (km)         P (W)
                 Solo / Pos. 1            41.9            125.6            333
                 Position 2               45.0            134.9            333
        3.0 h    Position 3               46.9            140.8            333
                 Position 4               49.3            147.9            333
                 Rotation avg.            45.4            136.3            333
                 Solo / Pos. 1            39.6            138.6            286
                 Position 2               42.5            148.9            286
        3.5 h    Position 3               44.4            155.3            286
                 Position 4               46.6            163.1            286
                 Rotation avg.            43.0            150.4            286
                 Solo / Pos. 1            37.7            150.9            250
                 Position 2               40.5            162.0            250
        4.0 h    Position 3               42.3            169.0            250
                 Position 4               44.4            177.4            250
                 Rotation avg.            40.9            163.7            250
     All entries sub-CP . P = Emax /T is identical within each time horizon.


    Table 11 illustrates a structural property of the Inverse-B problem: because
P = Emax /T is fixed by the budget and time horizon alone, all configurations
operate at the same mean power within a given row. Drafting does not reduce
the power a rider must produce over the allotted time — it reduces the
aerodynamic resistance at any given speed, so the rider can travel further
with the same output. At 3.0 h, Position 4 extends range by 17.8% relative
to the solo rider (147.9 km vs. 125.6 km), and the rotation-average case sits
8.5% above solo, reflecting the energy savings of shared lead duty. The range
gap between configurations widens slightly at shorter time horizons because
the admissible speed is higher, increasing the aerodynamic share of total
demand and amplifying the benefit of reduced drag. All entries across all
time horizons remain sub-CP , confirming that Emax = 3.6 MJ represents a
physiologically sustainable long-endurance budget.

5.2.4    Fixed-Speed: Budget-Limited Duration and Distance
Scenario C. Under Emax = 2.0 MJ (flat, no wind):

                                          29
Table 12: Budget-limited duration and distance with Emax = 2.0 MJ under
flat, no-wind conditions.

      Speed      Config.            P (W)        Tmax (h)     Dmax (km)
                 Solo / Pos. 1       293.6         1.89           75.7
                 Position 2          241.6         2.30           92.0
      40 km h
                 Position 3          215.6         2.58          103.1
                 Position 4          189.6         2.93          117.2
                 Solo / Pos. 1       407.9         0.20           9.0
                 Position 2          333.9         1.66          74.9
      45 km h
                 Position 3          296.9         1.87          84.2
                 Position 4          259.9         2.14          96.2
                 Solo / Pos. 1       549.7         0.03           1.6
                 Position 2          448.2         0.08           4.1
      50 km h
                 Position 3          397.4         0.32          16.0
                 Position 4          346.7         1.60          80.1


     Table 12 shows distinct operating regimes across the three fixed speeds.
At 40 km h, all configurations are energy-limited and sub-CP ; drafting simply
extends how long the budget lasts, with Position 4 sustaining effort for 2.93 h
and covering 117.2 km against the solo rider’s 1.89 h and 75.7 km — a 55%
range advantage. At 45 km h, the solo rider crosses the CP threshold: W ′ is
exhausted in 12 minutes and the task collapses to 9.0 km, while Positions 2–4
remain energy-limited and cover 75–96 km. This is the clearest demonstra-
tion in the paper of drafting as a physiological enabler rather than a mere
efficiency gain. At 50 km h, only Position 4 remains energy-limited; all other
configurations are W ′ -limited within minutes and the results should be read
as sprint-effort capacity rather than endurance predictions.

5.3    Inverse Feasibility Benchmark Against 4-km Team
       Pursuit Data
This section applies the inverse-A mapping to a 4-km team pursuit task as
a literature-anchored magnitude check. The same flat/no-wind mechanical
model, rotation-average drafting fraction β̄ = 0.775, and inverse formulation
from Section 5.2 are used without modification. No additional multipliers or
penalty terms are introduced.

                                      30
Worked verification. For a fixed distance D = 4000 m under flat track
conditions (θ = 0, vwind = 0), the energy budget is derived directly from
the published event data as E = Pmean × T = 501 W × 229.9 s = 115.2 kJ
[7]. The metabolic cross-check gives 115.2 kJ ÷ 0.235 = 490 kJ metabolic,
equivalent to approximately 29 g of carbohydrate for a four-minute maximal
effort, consistent with published physiology for short maximal events [27].
Applying the inverse-A mapping with Emax = 115 kJ yields a predicted speed
of 47.7 km h and a completion time of approximately 5.04 min.

Literature comparison. Table 13 reports the published finishing times,
mean powers, lead-rider powers, per-rider energy budgets, and literature
speeds for three competition levels [7].

Table 13: 4-km team pursuit literature anchors [7]. Per-rider energy E =
Pmean × T .

       Level   T (min:s)   Pmean (W)    Plead (W)   E (kJ)   vlit (km h)
       INT      3:49.9        501           658     115.2       62.6
       NAT      3:56.7        471           609     111.5       60.8
       REG      4:05.4        463           613     113.6       58.7


    Track pursuit riders use specialist equipment and aerodynamic positions
that produce substantially lower drag than the road-position Cd A = 0.30 m2
used throughout this paper. To separate aerodynamic specification error from
model error, a pursuit-appropriate Cd A is inferred for each level from the
reported lead-rider power and finishing speed. The lead rider is used as the
reference because they operate at full solo drag, making their power output
the cleanest available signal for a Cd A estimate. The inferred values and
corresponding inverse-predicted speeds under both aerodynamic assumptions
                                      ⋆
are reported in Tables 14 and 15. v0.30   denotes the inverse-predicted speed
                             ⋆
using the road-aero value; vcal denotes the speed using the inferred pursuit
Cd A.




                                       31
Table 14: Inferred pursuit Cd A values from lead-rider power and finishing
speed.

                      Level   Cd Ainf (m2 )   vlit (km h)
                      INT        0.182           62.6
                      NAT        0.183           60.8
                      REG        0.206           58.7

   The inferred values of 0.182–0.206 m2 are consistent with the lower-drag
postures and time-trial equipment typical of elite track pursuit, and are
meaningfully smaller than the road-position value.

Table 15: Inverse-A predicted speeds under road-aero and pursuit-calibrated
Cd A assumptions.

                      Level    ⋆
                              v0.30 (km h)     ⋆ (km h)
                                              vcal
                      INT         47.7           61.2
                      NAT         46.8           59.9
                      REG         47.3           57.1




Figure 3: 4-km pursuit magnitude check in completion-time/speed space
under two aerodynamic assumptions.

                                     32
    Figure 3 plots these results in completion-time/speed space. Under the
road-aero assumption the model predicts 46.8–47.7 km h, well below the
literature speeds of 58.7–62.6 km h. When pursuit-calibrated Cd A values
are substituted, predicted speeds shift to 57.1–61.2 km h, confirming that
aerodynamic specification is the primary source of the baseline discrepancy
rather than the inverse formulation itself. Residual differences reflect the
steady-state assumption; the published data include non-constant pacing,
rider exchanges, and a standing-start acceleration phase. The kinetic energy
associated with reaching cruise speed accounts for approximately 9–10% of
the per-rider event budget (Ekin = 12 mv 2 : 11.34 kJ for INT, 10.70 kJ for NAT,
9.97 kJ for REG), so the inverse model is best understood as a steady-state
equivalent comparison against Esteady = Eevent − 21 mvcruise
                                                        2
                                                             rather than the full
event energy.

Leave-one-out magnitude check. To avoid calibrating and checking
against the same data, a leave-one-out procedure is applied: for each held-out
level, Cd A is estimated as the mean of the two remaining inferred values and
used to predict the held-out speed.

Table 16: Leave-one-out magnitude check. Residual errors of ±2–4 km h are
consistent with the steady-state assumption and the exclusion of dynamic
pacing effects.

        Level    Cd A from others (m2 )     v ⋆ (km h)   vlit (km h)   Error
         INT             0.1945               59.23         62.6       −3.37
         NAT             0.1940               58.23         60.8       −2.57
         REG             0.1825               60.67         58.7       +1.97


    Predictions remain within 3.4 km h of the literature values across all three
held-out levels, suggesting the model produces physically plausible speed
estimates at pursuit scale when race-appropriate aerodynamics are specified.




                                       33
6     Discussion and Future Work
6.1    Summary of Findings and Practical Value
This work presented a mechanical and energy-based framework for cycling
performance that captures how power demand and cumulative energy usage
arise from the combined effects of aerodynamics, rolling resistance, gravi-
tational loading, wind, and cooperative riding behavior. By treating these
factors as interacting rather than isolated, the model provides a more faith-
ful representation of real racing conditions and supports direct comparison
between solo and cooperative cycling within one consistent mathematical
structure. Importantly, the same framework can be used both in the forward
direction (to estimate power and energy expenditure) and in the inverse direc-
tion (to solve for budget-limited distance, time, or speed under a prescribed
mechanical-energy constraint).
    A key outcome of this approach is that it produces physically plausible
power magnitudes under realistic environmental and group conditions. The
literature-anchored magnitude checks showed that the leader and rotation-
average powers produced by the model are consistent with published 4-km
team pursuit values, where international teams report mean powers near 500 W
and lead-rider powers on the order of 600–650 W, with national/regional
teams somewhat lower [7]. Likewise, the short-duration power levels generated
by the model under aggressive or high-load conditions fall within the same
general range as laboratory tests in which trained cyclists produced 30-s mean
powers above 600 W and 1-s peak powers approaching 900 W under solo
conditions [24]. These comparisons do not make every modeled scenario a
direct race prediction, but they do show that the framework remains well
scaled relative to observed cycling performance.
    Beyond corroborating output magnitudes, the framework clarifies why
cooperative riding is so effective. Drafting reduces the aerodynamic share
of total power demand, and when this reduction is paired with coordinated
positioning and role rotation, riders can sustain higher speeds while slowing
individual energy depletion. The simulations further reveal the physiological
threshold effect of drafting: at the 5.5 h/100-mile benchmark on mixed terrain,
the solo rider requires 400 W (105% of CP ) and exhausts W ′ in approximately
17 minutes, making the task physiologically infeasible alone, while the rotation-
average rider requires only 357 W (94% of CP ) and can sustain the effort
indefinitely. Cooperative riding therefore does not merely reduce energy cost —

                                       34
at this operating point it is the mechanism that makes the task physiologically
possible at all.
    The addition of the inverse layer gives the framework a more practical
role. Rather than only estimating what a rider or group expends, it also
determines what is mechanically admissible under specified assumptions and
prescribed mechanical-energy budgets. This makes it possible to evaluate
maximum constant speed for completing a fixed distance, maximum distance
attainable over a fixed time horizon, and budget-limited duration and range at
a prescribed pace. In that sense, the model moves beyond descriptive analysis
and toward task-feasibility evaluation under explicit mechanical constraints.

6.2    Extensions Within Cycling
Because drafting is parameterized in terms of rider position, spacing, group
size, and environmental exposure, the framework also establishes a foundation
for deeper study of drafting dynamics themselves. It can be extended to
analyze optimal formations, pull strategies, rotation frequency, and transient
events such as breakaways, chases, and regrouping behavior.
    Future work can also broaden the race objective itself. Instead of assuming
a single goal such as minimizing time over a fixed distance, later formulations
could consider cases in which all four riders must finish, only one rider must
finish, or some subset must be preserved for later efforts. More complex
objectives could also include prioritizing stage-race success, maximizing point
accumulation, or balancing multiple sub-goals within one event. This would
make the framework more relevant to real competition, where riders and
teams rarely optimize for only one isolated outcome.
    A further extension concerns the geometric representation of rider inter-
action. Wheel-to-wheel distance, lateral offset, track curvature, and rider
heading could all be treated more continuously, rather than through only
discrete position-based assumptions. In such a formulation, riders who fall
out of energetically favorable positions could receive a performance penalty,
while unsafe spacing or near-collision states could also be penalized. This
would allow the framework to account not only for energy efficiency, but also
for stability, safety, and tactical structure.




                                      35
6.3    Robotics and Learning Perspective
The framework extends naturally into a robotics and learning-based setting
in which riders, or more generally agents, are treated as energy-constrained
decision makers. In this view, agents could be assigned different power
capacities, recovery characteristics, and drafting efficiencies, allowing the
system to optimize workload allocation as well as overall energy use. This is
especially relevant because real cycling teams are heterogeneous: stronger and
weaker riders do not contribute equally, and their roles may change depending
on the objective.
    From a robotics perspective, the model could serve as the basis for learning
policies that determine rotation timing, drafting proximity, and rider ordering,
with penalties for non-optimal positioning or collision risk making it naturally
compatible with multi-agent formation control. Time-varying conditions
such as rotation frequency, recovery intervals, and elevation change could be
incorporated explicitly, embedding the framework into a training environment
where agents adapt spacing and role-switching in response to wind, grade,
and remaining energy budget. In that sense, the cycling model may also
serve as a structured benchmark for cooperative, energy-aware behavior in
drag-dominated multi-agent systems.


7     Conclusion
This work developed a framework for analyzing solo and team cycling through
the combined lenses of mechanics, energy expenditure, and physiological
constraints. The results show that drafting and coordinated role rotation
provide clear energetic advantages, that these advantages can be captured
within a forward-and-inverse modeling structure, and that the resulting power
magnitudes remain consistent with published race and laboratory benchmarks.
By linking physical power demand to budget-limited task outcomes under
prescribed assumptions, the framework moves beyond descriptive cycling
analysis and toward a modeling perspective that is useful for both sport and
engineered multi-agent systems. The significance of this work is not only that
it explains the energetic value of cooperative riding in cycling, but also that it
provides a foundation for studying how coordinated behavior can be designed,
learned, and optimized in broader energy-constrained collective systems.



                                       36
References
 [1] C. R. Kyle, “Reduction of wind resistance and power output of racing
     cyclists and runners traveling in groups,” Ergonomics, vol. 22, no. 4, pp.
     387–397, 1979.
 [2] C. R. Kyle and E. R. Burke, “Improving the racing bicycle,” Mechanical
     Engineering, vol. 106, no. 9, pp. 34–45, 1984.
 [3] A. J. Lukes, S. B. Chin, and C. J. Haake, “The understanding and
     development of cycling aerodynamics,” Sports Engineering, vol. 8, no. 2,
     pp. 59–74, 2005.
 [4] G. Grappe, R. Candau, A. Belli, and J.-D. Rouillon, “Aerodynamic drag
     in field cycling with special reference to the obree position,” Ergonomics,
     vol. 40, no. 12, pp. 1299–1311, 1997.
 [5] J. C. Martin, D. L. Milliken, J. E. Cobb, K. L. McFadden, and A. R.
     Coggan, “Validation of a mathematical model for road cycling power,”
     Journal of Applied Biomechanics, vol. 14, no. 3, pp. 276–291, 1998.
 [6] L. Heimans, W. R. Dijkshoorn, M. J. M. Hoozemans, and J. J. de Kon-
     ing, “Optimizing the team for required power during track-cycling team
     pursuit,” International Journal of Sports Physiology and Performance,
     vol. 12, no. 10, pp. 1385–1391, Nov. 2017, epub 2017 Dec 19.
 [7] C. F. Pugh, C. M. Beaven, R. A. Ferguson, M. W. Driller, C. D. Palmer,
     and C. D. Paton, “Critical power, work capacity, and recovery characteris-
     tics of team-pursuit cyclists,” International Journal of Sports Physiology
     and Performance, vol. 17, no. 11, pp. 1606–1613, Sep. 2022.
 [8] T. Olds, “The mathematics of breaking away and chasing in cycling,”
     European Journal of Applied Physiology, vol. 77, no. 6, pp. 492–497, 1998.
 [9] R. Hoenigman, E. Bradley, and A. Lim, “Cooperation in bike racing—
     when to work together and when to go it alone,” Complexity, vol. 17,
     no. 2, pp. 39–44, 2011.
[10] H. Trenchard, “The peloton superorganism and protocooperative be-
     havior,” Applied Mathematics and Computation, vol. 276, pp. 251–271,
     2016.

                                      37
[11] C. Piyapong, L. J. Morrell, D. P. Croft, J. R. G. Dyer, C. C. Ioannou,
     and J. Krause, “A cost of leadership in human groups,” Ethology, vol.
     113, no. 9, pp. 821–824, 2007.

[12] M. Belloli, S. Giappino, F. Robustelli, and C. Somaschini, “Drafting
     effect in cycling: investigation by wind tunnel tests,” in Proceedings of
     the 11th Conference of the International Sports Engineering Association,
     2016.

[13] B. Blocken, Y. Toparlar, T. van Druenen, T. Andrianne, and J. Mar-
     chal, “Aerodynamic drag in cycling team time trials,” Journal of Wind
     Engineering and Industrial Aerodynamics, vol. 182, pp. 128–145, 2018.

[14] F. R. Hainsworth and J. P. Badgerow, “Energy savings through formation
     flight?” Science, vol. 213, no. 4507, pp. 450–452, 1981.

[15] J. Toner, Y. Tu, and S. Ramaswamy, “Hydrodynamics and phases of
     flocks,” Annals of Physics, vol. 318, no. 1, pp. 170–244, 2005.

[16] J. Toner and Y. Tu, “Flocks, herds, and schools: A quantitative theory
     of flocking,” Physical Review E, vol. 58, no. 4, pp. 4828–4858, 1998.

[17] A. J. Spence, C. A. Hitchens, R. J. L. Comber, P. R. Barnard, A. S. C.
     Smith, J. R. Maidment, and J. S. S. Cobb, “Pacing strategies during
     high-speed locomotion: Gait changes and bursts in walking and trotting
     races,” Biology Letters, vol. 8, pp. 678–681, 2012.

[18] J. H. Brown, P. A. Marquet, and M. L. Taper, “Evolution of body
     size: Consequences of an energetic definition of fitness,” The American
     Naturalist, vol. 142, no. 4, pp. 573–584, 1993.

[19] S. Barh, L. Kumar, and R. Dey, “Fuel efficiency in automated vehicle
     platooning: A survey,” arXiv preprint arXiv:2508.10891, 2025.

[20] M. Carabin, J. Hubert, and S. Nouira, “Energy optimization in robotics:
     A review,” Robotics, vol. 6, no. 4, p. 39, 2017.

[21] H. Fouad and G. Beltrame, “Multi-robot energy autonomy with wind and
     constrained resources,” in Proceedings of the IEEE/RSJ International
     Conference on Intelligent Robots and Systems, 2021.


                                     38
[22] D. C. Poole, M. Burnley, A. Vanhatalo, H. B. Rossiter, and A. M. Jones,
    “Critical power: An important fatigue threshold in exercise physiology,”
     Medicine and Science in Sports and Exercise, vol. 48, no. 11, pp. 2320–
     2334, 2016.

[23] F. Ashtiani, V. S. M. Sreedhara, A. Vahidi, R. Hutchison, and G. M.
     Mocko, “Optimal pacing of a cyclist in a time trial based on individualized
     models of fatigue and recovery,” IEEE Transactions on Control Systems
     Technology, vol. 31, no. 1, pp. 317–332, 2023.

[24] A. Smit, J. Boschker, S. van der Zwaard, I. Janssen, T. W. J. Janssen,
     and M. J. Hofmijster, “Solo versus tandem cycling performance: The
     whole is less than the sum of the parts,” European Journal of Sport
     Science, vol. 25, no. 9, p. e70032, Sep. 2025.

[25] S. D. McCole, K. Claney, J.-C. Conte, R. Anderson, and J. M. Hagberg,
    “Energy expenditure during bicycling,” Journal of Applied Physiology,
     vol. 68, no. 2, pp. 748–753, 1990.

[26] E. M. Ratamero, “Moped: An agent-based model for peloton dynamics
     in competitive cycling,” in Proceedings of the International Conference
     on Sports Science Research and Technology Support, 2013, pp. 134–143.

[27] A. E. Jeukendrup and J. Martin, “Improving cycling performance: how
     should we spend our time and money,” Sports Medicine, vol. 31, no. 7,
     pp. 559–569, 2001.

[28] S. Vogt et al., “Power output during stage racing in professional road
     cycling,” Medicine and Science in Sports and Exercise, vol. 38, no. 1, pp.
     147–151, 2006.

[29] M. V. Dyck, M. Ghijs, J. Vancompernolle, J. Boone, and K. Caen,
    “Application of an innovative W’ model in practice: Optimizing the
     pacing strategy in elite track cycling,” Journal of Science and Cycling,
     vol. 13, no. 2, p. 85, 2024.

[30] H. Trenchard, E. Ratamero, A. Richardson, and M. Perc, “A deceler-
     ation model of bicycle peloton dynamics and group sorting,” Applied
     Mathematics and Computation, vol. 251, pp. 24–34, 2015.



                                      39
[31] I. M. Griffiths, P. J. Aston, and A. L. Noon, “A mathematical model for
     optimal breakaways in cycling,” Sports Engineering, vol. 21, no. 4, pp.
     393–405, 2018.

[32] C. F. Pugh, M. C. Beaven, R. A. Ferguson, M. W. Driller, C. D. Palmer,
     and C. D. Paton, “Critical power and w’ recovery characteristics of
     team pursuit cyclists,” International Journal of Sports Physiology and
     Performance, 2023.

[33] D. H. D. L. Iglesia, G. Villarubia, J. F. D. Paz, and J. Bajo, “Multi-sensor
     information fusion for optimizing electric bicycle routes using a swarm
     intelligence algorithm,” Sensors, 2017.

[34] F. Beaumont, L. Kaminski, and D. T. Martin, “Systematic review of
     drafting across mass-start sports,” J. Biomech., vol. 184, p. 112641, 2025.

[35] H. Trenchard and M. Perc, “Equivalences in biological and economical
     systems: Peloton dynamics and the rebound effect,” PLOS ONE, vol. 11,
     no. 5, p. e0155395, 2016.

[36] L. T. Hieu and O. T. Lim, “Deep learning application in
     fuel cell electric bicycle to optimize bicycle performance and
     energy consumption under the effect of key input parameters.”
     Applied Energy, vol. 369, p. 123588, 2024. [Online]. Available:
     https://www.sciencedirect.com/science/article/pii/S0306261924009711

[37] G. Demosthenous, M. Kyriakou, and V. Vassiliades, “Deep reinforcement
     learning for improving competitive cycling performance,” Expert Systems
     with Applications, vol. 203, p. 117311, 2022.

[38] G. Notomista, S. Mayya, Y. Emam, C. Kroninger, A. Bohannon,
     S. Hutchinson, and M. Egerstedt, “A resilient and energy-aware task
     allocation framework for heterogeneous multirobot systems,” IEEE Trans-
     actions on Robotics, vol. 38, no. 1, pp. 159–175, 2022.

[39] J. N. Yasin, H. Mahboob, M.-H. Haghbayan, M. M. Yasin, and J. Plosila,
    “Energy-efficient navigation of an autonomous swarm with adaptive con-
     sciousness,” Remote Sensing, vol. 13, no. 6, p. 1059, 2021.




                                       40
[40] F. Aznar, M. Pujol, R. Rizo, F. A. Pujol, and C. Rizo, “Energy-efficient
     swarm behavior for indoor uav ad-hoc network deployment,” Symmetry,
     vol. 10, p. 632, 2018.

[41] T. Schmickl, R. Thenius, C. Möslinger, J. Timmis, A. Tyrrell, M. Read,
     J. Hilder, J. Halloy, C. Stefanini, L. Manfredi, A. Campo, T. Dipper,
     D. Sutantyo, and S. Kernbach, “Cocoro – the self-aware underwater
     swarm,” in Proc. 5th IEEE Conf. Self-Adaptive and Self-Organizing
     Systems Workshops (SASOW), 2011, pp. 120–126.

[42] I. Srisomboon and S. Lee, “Efficient position change algorithms for
     prolonging driving range of a truck platoon,” Applied Sciences, vol. 11,
     no. 22, p. 10516, 2021.

[43] A. Amory, B. Meyer, C. Osterloh, T. Tosik, and E. Maehle, “Towards
     fault-tolerant and energy-efficient swarms of underwater robots,” in 2013
     IEEE International Symposium on Parallel & Distributed Processing,
     Workshops and Phd Forum, 2013, pp. 1550–1553.

[44] Z. Dong, X. Liang, D. Liu, C. Yu, and W. Li, “Dynamic formation
     optimisation for energy saving of a fleet of unmanned surface vehicles
     based on robust optimisation over time strategy,” Ocean Engineering,
     vol. 301, p. 117382, 2024.

[45] N. Qiao, T. Ma, X. Wang, J. Wang, J. Fu, and P. Xue, “An approach
     for formation design and flight performance prediction based on aerody-
     namic formation unit: Energy-saving considerations,” Chinese Journal
     of Aeronautics, vol. 37, pp. 77–91, 2024.

[46] X. Ni, J. Liu, S. Zhang, and P. Ke, “Numerical optimization of pacing
     strategy in cross-country skiing based on gauss pseudo-spectral method,”
     Scientific Reports, vol. 12, p. 20457, 2022.




                                     41
