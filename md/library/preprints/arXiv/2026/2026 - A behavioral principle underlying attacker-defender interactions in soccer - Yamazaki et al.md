<!-- source: library/preprints/arXiv/2026/2026 - A behavioral principle underlying attacker-defender interactions in soccer - Yamazaki et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.05845 -->
<!-- authors: Issei Yamazaki, Hirotaka Goto, Kojiro Otoguro, Hiraku Nishimori, Masashi Shiraishi, Takuma Narizuka -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A behavioral principle underlying attacker-defender interactions in soccer

                                                         A behavioral principle underlying attacker–defender interactions in soccer

                                                                             Issei Yamazaki,1, ∗ Hirotaka Goto,1, 2, † Kojiro Otoguro,3 Hiraku
                                                                                Nishimori,3 Masashi Shiraishi,3, 4 and Takuma Narizuka5, ‡
                                                                                     1
                                                                                        Graduate School of Advanced Mathematical Sciences,
                                                                                         Meiji University, Nakano, Tokyo 164-8525, Japan
                                                                 2
                                                                   Department of Biology, University of Pennsylvania, Philadelphia, PA 19104, United States
                                                                                  3
                                                                                    Meiji Institute for Advanced Study of Mathematical Sciences,
                                                                                         Meiji University, Nakano, Tokyo 164-8525, Japan
                                                                             4
                                                                               Graduate School of Information Sciences, Hiroshima City University,
                                                                                 3-4-1 Ozukahigashi, Asaminami-ku, Hiroshima 731-3194, Japan
                                                                      5
                                                                        Faculty of Data Science, Rissho University, Kumagaya, Saitama 360-0194, Japan
                                                                                                        (Dated: July 6, 2026)
                                                                 Soccer is widely popular for its simple rules and complex yet coordinated play that unfolds on the
                                                              pitch. Nevertheless, the fundamental mechanisms governing such play are not well understood: what
                                                              shapes player interactions on the pitch? What short-term goals guide players’ decisions about their
                                                              movements over the next few seconds? We address these questions by focusing on one-on-one settings
                                                              in open play, in which the attacker, in possession of the ball and typically dribbling, faces a defender
                                                              aiming to stop or delay the attacker’s actions over a short period. Here we develop a mathematical
                                                              model of attacker–defender interactions and analyze 306 professional soccer games. Synthesizing
                                                              the large-scale dataset with an analysis of the model reveals a simple behavioral principle that may
arXiv:2607.05845v1 [physics.soc-ph] 7 Jul 2026




                                                              underlie these interactions: the defender seeks to minimize their future relative speed to the attacker,
                                                              whereas the attacker initiates their movements to preempt the defender’s objective. This principle,
                                                              relative-speed minimization, provides a consistent and unified account of the empirical data. Since
                                                              our framework depends little on soccer-specific details, this principle may govern diverse pursuit–
                                                              evasion scenarios as well as other invasion team sports.


                                                       The ball is round and the game lasts 90 min-                 These interactions are neither completely structured nor
                                                       utes. Everything else is pure theory.                        spread across full temporal and spatial scales. Studying
                                                                                                                    one-on-one interactions spanning such short but mean-
                                                 As German soccer coach Sepp Herberger famously re-                 ingful timescales—typically a few seconds—also demands
                                                 marked [1, 2], soccer (association football) is notoriously        large, high-resolution datasets, which were not readily
                                                 unpredictable. Nonetheless, among the world’s most                 available until recently [45, 46]. Despite the limited fo-
                                                 recognized sports, it has been studied extensively by              cus to date, attacker–defender interactions could be the
                                                 physicists, revealing various statistical laws and patterns        right unit for understanding player motion in soccer.
                                                 within and across games [3–6].
                                                                                                                       In this paper, using an extensive dataset from a pro-
                                                    In recent decades, modern team sports have provided
                                                                                                                    fessional soccer league, we study one-on-one encounters
                                                 powerful testbeds for the study of collective behaviors
                                                                                                                    and ask the following question: is there a simple uni-
                                                 arising from mobile agents [7–29]. Coordination among
                                                                                                                    versal principle underlying player motion and decision-
                                                 players is often well captured at a macroscopic level.
                                                                                                                    making that has been obscured by the complexity of the
                                                 However, a mechanistic understanding of individual in-
                                                                                                                    game? A one-on-one interaction arises when two oppos-
                                                 teractions between players remains limited in most in-
                                                                                                                    ing players—the attacker (in possession of the ball, typ-
                                                 vasion sports, let alone in soccer, which stands out for
                                                                                                                    ically dribbling) and the defender (the closest opposing
                                                 its continuous flow of play over vast spatial scales. Even
                                                                                                                    player)—execute tactical maneuvers to achieve their own
                                                 more elusive is whether these interactions are governed
                                                                                                                    goals: attackers to invade the opponent’s territory aiming
                                                 by a simple behavioral principle.
                                                                                                                    to score, whereas defenders to delay and preempt their
                                                    Previous studies have revealed long-range spatiotem-
                                                                                                                    actions. Any subsequent event, such as passing, inter-
                                                 poral organization among soccer players, including anal-
                                                                                                                    ception, or shooting, ends the interaction, as the circum-
                                                 ysis of ball passing [30–32] and player positioning [33–36].
                                                                                                                    stances of the game rapidly change; the cycle repeats.
                                                 Studies have also analyzed highly structured scenarios,
                                                                                                                    Attacker–defender interactions are therefore fundamen-
                                                 ranging from isolated player motion [37–41] to set pieces
                                                                                                                    tal building blocks of player dynamics that give rise to
                                                 [42, 43]. By contrast, direct attacker–defender interac-
                                                                                                                    high-level team tactics and strategies [47].
                                                 tions have received comparatively little attention [44].
                                                                                                                       A previous study developed a mathematical model of
                                                                                                                    attacker–defender interactions in the presence of a goal
                                                                                                                    [48]. We simplify that description further to identify a
                                                 ∗ Contributed equally with H.G.                                    behavioral principle underlying them. Using the simpli-
                                                 † Contributed equally with I.Y.; corresponding author
                                                                                                                    fied model, we analyze a large dataset and obtain the
                                                 ‡ Corresponding author
                                                                                                                    distribution of driving-force angles in attacker-defender

                                                                                                                                     2

interactions. Combining empirical results with a detailed                Symbol Description                                    Unit
analysis of the model, we show that a defender responds
so as to minimize their future relative speed to the at-                    rp    player p’s position                           m
tacker, whereas the attacker anticipates the defender’s
                                                                            vp    player p’s velocity                          m/s
objective and counteracts their actions. This simple prin-
ciple provides a unified account of the consistent empiri-                  e1    directed from the attacker to the defender     –
cal patterns, while capturing the tactical intuition under-                 e2    perpendicular to e1 , rotated clockwise        –
lying territorial invasion in the sport. We also examine an
alternative explanation based on attacker–defender dis-                     τp    exponential decay time for vp                  s
tance, highlighting the commonalities and differences be-                   θp    player p’s driving direction                 rad
tween these two principled accounts. Because our frame-                     fp    magnitude of p’s driving force per unit mass m/s2
work depends little on soccer-specific details, it may also
extend to other sports and human behaviors, offering a
                                                                         TABLE I. Notation used in the model. The subscript
theoretical basis for the physics of invasion team sports.
                                                                         p ∈ {a, d} denotes either the attacker (a) or the defender
                                                                         (d). Units are provided where applicable. The parameters τp
                                                                         and fp are, by definition, positive for all p.
                           I.   MODEL

  Let rp (t), vp (t) ∈ R2 be the position and velocity of                these sources allows us to identify the player in pos-
player p at time t, respectively, where the subscript p ∈                session of the ball (attacker) and the nearest opposing
{a, d} denotes the attacker (a) or the defender (d) of                   player (defender). We define a ball-possession event as
a one-on-one dribbling event. Our dynamical model is                     the time interval during which a player remains in posses-
given by the two coupled equations of motion                             sion of the ball. To isolate one-on-one dribbling situations
         va                                                             from these ball-possession events, we impose several ad-
v̇a = −
             + fa [cos θa e1 (ra , rd ) + sin θa e2 (ra , rd )] ,       ditional criteria, including minimum duration and travel
          τa
v̇ = − vd + f [− cos θ e (r , r ) + sin θ e (r , r )] ,                 distance and the initial configuration of the attacker and
   d
          τd
                   d        d 1 a d                d 2 a d               defender relative to the goal. This filtering yields 19,231
                                                                   (1)   events, which we refer to as one-on-one (dribbling) events
                                                                         (see Methods and Supplementary Information Sec. S1 for
where the overdot represents a time derivative, τp is the                more details on the data and preprocessing).
relaxation time for player p’s velocity, and fp sets the                    Using smoothed trajectories, we fit our model to the
magnitude of the driving acceleration. The unit vector                   data. We separately solve the attacker’s and defender’s
e1 (ra , rd ) := (rd − ra )/∥rd − ra ∥ points from the attacker          equations of motion (Eq. 1) using the other player’s em-
to the defender. To ensure a well-defined basis, we require              pirical trajectory data as input. This greatly reduces
ra ̸= rd for all t. We define e2 as the unit vector obtained             computational cost and avoids numerical instability asso-
by rotating e1 by 90◦ clockwise, so that {e1 , e2 } forms a              ciated with high-dimensional parameter estimation. We
co-moving orthonormal basis. Let θa and θd denote the                    then estimate the model parameters (θp , τp , fp ) by mini-
attacker’s and defender’s driving angles, measured from                  mizing the discrepancy between empirical and model tra-
the reference vectors e1 and −e1 , respectively. These                   jectories. Retaining only events with fitting errors below
angles remain constant throughout a one-on-one event.                    a threshold leaves 18,088 events for analysis (see Meth-
This assumption reflects the expectation that a player’s                 ods and Supplementary Information Sec. S1 for details
orientation toward the opponent remains stable over the                  on numerical implementation).
few-second timescale of a typical one-on-one dribbling                      Figures 1b–1d show the marginal and joint probability
event. Consequently, the driving angle θp remains con-                   distributions of attackers’ and defenders’ driving angles,
stant in the player’s reference frame, whereas e1 and e2                 obtained from the events filtered above. The marginal
rotate in Cartesian coordinates as the players move (see                 distributions exhibit two symmetric peaks (Figs. 1b and
Fig. 1a and Table I).                                                    1c). However, these distributions peak at distinct values:
                                                                         attackers’ directions concentrate approximately at ±90◦ ,
                                                                         whereas defenders’ directions concentrate approximately
                        II.     RESULTS                                  at ±65◦ . This implies that the attacker tends to accel-
                                                                         erate almost laterally relative to the defender, whereas
                      A.      Empirical data                             the defender tends to accelerate slightly toward the at-
                                                                         tacker (Fig. 1e). Because the model is symmetric under
   We obtained data for 306 games in Japan’s top profes-                 exchange of the attacker and defender labels, these dis-
sional soccer league from DataStadium Inc. The dataset                   tinct modal angles suggest that the two players exhibit
includes both tracking (two-dimensional positional data                  systematically different preferences for relative orienta-
for all players on the field) and event data (e.g., on-ball              tion during one-on-one interactions.
actions with timestamps and player IDs). Combining                          Furthermore, the joint probability distribution shows

                                                                                                                                      3


  a                          b                              d                                                         e




                                                                                                                       f
                             c




FIG. 1. a, A schematic illustration of the attacker–defender interaction in the model. The attacker (defender) is driven by a
force of constant magnitude, Fa (Fd ), at angle θa (θd ) relative to the defender (attacker), where Fa := fa (cos θa e1 + sin θa e2 )
and Fd := fd (− cos θd e1 +sin θd e2 ). b,c, Marginal probability densities of the defender’s (θd ) and attacker’s (θa ) driving angles,
where the blue and red arrows indicate −e1 and e1 respectively. d, The corresponding estimated joint probability density,
which exhibits two peaks at (θa , θd ) ≈ (1.61, 1.14) and (−1.62, −1.12) nearly symmetric around the origin, implying that,
on average, defenders tend to be driven slightly toward the attacker (≈ ±65◦ ), whereas attackers accelerate almost sideways
relative to the defender (≈ ±90◦ ); see the caption of Fig. 4 and Methods for details on how these values were estimated. The
joint distribution also shows that the data tend to concentrate moderately along the anti-diagonals θa + θd = ±π. This implies
that players tend to be driven instantaneously in directions parallel to those of their opponents during one-on-one dribbles.
e,f, The two schematic figures beside the joint distribution illustrate typical scenarios corresponding to the symmetric peaks
of modal angles [panel (e)] and the anti-diagonal lines along which the data moderately concentrate [panel (f )]. All angles are
represented modulo 2π, with the fundamental domain (−π, π]; note, however, that the driving angles are estimated without
enforcing such constraints and converted afterwards. Data are from 18,088 one-on-one events.


a moderate concentration along the anti-diagonals θa +                for a full analytical treatment). First, we decompose the
θd = ±π (Fig. 1d). This observation suggests that the at-             model into relative and center-of-mass motions and ex-
tacker and defender are driven instantaneously in parallel            press them in polar coordinates. We then show that both
directions (see Fig. 1f for an illustration). The instanta-           relative and center-of-mass motions admit two asymp-
neous alignment of the players’ acceleration directions is            totic forms: limit cycles corresponding to uniform circu-
reminiscent of a well-known defensive technique called                lar motion or outward logarithmic spirals. The asymp-
“jockeying,” which we briefly discuss in Sec. III.                    totic trajectories of both the attacker and defender then
   Taken together, these empirical findings raise deeper              take the form of uniform circular motion or outward loga-
questions: why are player angles localized in the pa-                 rithmic spirals. In Figs. 2b and 2e, the best-fit model tra-
rameter space at all? Why do the data show moderate                   jectories produce either limit cycles or asymptotic loga-
concentration along the anti-diagonals θa + θd = ±π?                  rithmic spirals when extended beyond the empirical time
Can these observations be decomposed into finer-grained               windows of one-on-ones.
structures? And, critically, is there a behavioral principle
that explains all of these salient patterns in the data? In
what follows, we address these questions by developing a
unifying theoretical framework.

                                                                         We now set the stage for showing that a simple prin-
               B.    Mathematical Analysis                            ciple governing relative motion provides a unifying ex-
                                                                      planation of the empirical patterns in the distribution of
  We analyze our model focusing on its asymptotic be-                 driving angles. In Methods we derive the asymptotic rela-
haviors and show that a simple principle underlying de-               tive speed for both the limit-cycle (LC) and logarithmic-
fensive behavior provides a unified account of the ob-                spiral (LS) regimes. Let s(t) := ∥v(t)∥ denote the relative
served distribution of driving angles. Here we outline                speed at time t, where v = vd −va . For notational conve-
the analysis and describe our main results (see Methods               nience, we define α = (τd−1 + τa−1 )/2, β = (τd−1 − τa−1 )/2,

                                                                                                                                                                             4

        attacker (data), ra           defender (data), rd               attacker (model)                defender (model)                     end of empirical window
a                                                              b                                            c
       (0, 68)                                    (105, 68)
                                                                   50
                                                                                                                        6                                          va
                                                                                                                                                                   vd
                                                                   45




                                                                                                                speed, vp
                                                                                                                        4
      y [m]




                                                              y [m]
                                                                   40
                                                                                                   ra                   2
                                                                   35                              rd
        (0, 0)                x [m]                (105, 0)              40         45        50                            0           10              20              30
                                                                                     x [m]                                                    time, t
d                                                              e                                            f
       (0, 68)                                    (105, 68)
                                                                   40                    ra                                                                        va
                                                                                         rd                             5                                          vd
                                                                   35




                                                                                                                speed, vp
                                                                                                                        4
      y [m]




                                                              y [m]


                                                                   30
                                                                                                                        3
                                                                   25
                                                                                                                        2
        (0, 0)                x [m]                (105, 0)                    70             80                            0.0   2.5           5.0          7.5    10.0
                                                                                     x [m]                                                    time, t

FIG. 2. a,d, Empirical (semi-transparent) and best-fit model (opaque) trajectories of the attackers (orange, red) and defenders
(cyan, blue) in one-on-one events. Their initial positions are marked by filled circles; directions of motion are indicated by
arrows; and the attacking goal (the goal that belongs to the defender’s team) is indicated by the black cross marker. Both
equations of motion are solved simultaneously to obtain model trajectories. b,e, We extended the model trajectories [(a) and
(d)] beyond the empirical intervals of the one-on-ones. These trajectories exhibit (b) limit cycles and (e) outward logarithmic
spirals as t → ∞ (See Appendix Fig. 1 for extended model trajectories that exhibit asymptotic behaviors). c,f, Timeseries data
of player speeds in the model. The vertical dotted lines indicate empirical time windows. Parameters and initial conditions:
a–c, fa = 2.19, fd = 4.71, θa = −1.42, θd = −0.92, τa = 4.66, τd = 2.17, ra (0) = (39.02, 40.17), rd (0) = (45.81, 34.50),
va (0) = (−0.60, 2.56), vd (0) = (−4.94, 2.59); d–f, fa = 0.95, fd = 1.16, θa = −2.55, θd = 1.13, τa = 10.66, τd = 1.75,
ra (0) = (79.39, 41.78), rd (0) = (82.90, 41.87), va (0) = (1.00, −4.82), vd (0) = (−0.41, −5.49).


and                                                                                   F2 ω 3 + (αF1 + βG1 )ω 2
                                                                                                   + F2 (α2 + β 2 ) − 2αβG2 ω
                                                                                                                          
                  F1 = −fd cos θd − fa cos θa ,                          (2)
                                                                                                                        + (α2 − β 2 )(αF1 − βG1 ) = 0.                  (7)
                  F2 = −fd sin θd + fa sin θa ,                          (3)
                  G1 = −fd cos θd + fa cos θa ,                          (4)        We refer the reader to Methods for a full derivation. Let
                  G2 = −fd sin θd − fa sin θa .                          (5)        us introduce a central principle of our analysis: defenders
                                                                                    choose θd to minimize the asymptotic relative speed s∗
The asymptotic relative speed s∗ := limt→∞ ∥v(t)∥ is                                in response to attackers’ driving angles θa . We refer to
then given by                                                                       this behavioral principle as the relative-speed minimiza-
                                                                                   tion principle.
       |−αF1 + βG1 + ωF2 | ,                                                          Figure 3 illustrates the asymptotic relative speed s∗ in
                                                              (LC)
      
              2α|ω|                                                                 the angle space. The LS and LC regimes are indicated
      
      
  s∗ = p                                                                 (6)        by the crosshatched regions and those enclosed by light
       (αF1 − βG1 )2 + (αF2 − βG2 )2
      
                                     ,                       (LS)                  green lines, respectively. Notably, the parameter regions
                  |α2 − β 2 |
      
                                                                                    with near-zero s∗ are concentrated along a characteristic
                                                                                    S-shaped curve (Figs. 3a and 3c). This curve extends
where the angular speed of a limit cycle, ω, satisfies the                          along either the x- or y-axis depending on the value of
cubic equation                                                                      µ := fa /fd , the ratio of the attacker’s driving force mag-
                                                                                    nitude to the defender’s. When µ = 1, the small-s∗ region

                                                                                                                                           5

 a                                b                              c                                        d         optimal curves
                 <1                                  =1                            >1             25
                                                                                                                   <1            >1
                                                                                                                   =1
     /2                               /2                             /2                           20          /2   >1                 <1

                                                                                                  15
     0                                0                              0                                        0
d




                                d




                                                                d




                                                                                                        d
                                                                                                  s*
                                                                                                  10
     /2                               /2                             /2                                       /2
                                                                                                  5
            /2   0      /2                      /2   0    /2                  /2   0     /2       0                     /2   0   /2
                  a                                  a                              a                                        a


FIG. 3. Phase diagrams in the angle space (θa , θd ) ∈ [−π, π)2 for three distinct regimes based on the value of µ = fa /fd : a,
µ < 1, b, µ = 1, and c, µ > 1. The color scale represents asymptotic relative speed s∗ . The parameter regions enclosed by the
solid light green lines indicate the limit-cycle (LC) regime, whereas the crosshatched regions (dotted black lines) indicate the
logarithmic-spiral (LS) regime. The thick dashed white line represents the optimal curve S. The thin dotted white lines serve
as visual guides. For µ = 1, S lies on the boundaries of the LC regime but is nonetheless included for reference. d, Optimal
curves S for varying µ, illustrating its geometric dependence on µ (µ ∈ {0.4, 0.6, 0.8, 0.95, 1, 1.05, 1.25, 1.67, 2.5}). The critical
points of S shift vertically along θa = ±π/2 away from θd = 0 as µ increases to µ = 1; thereafter, the optimal curve S flips
along the diagonal line θa = θd and the critical points move horizontally along θd = ±π/2 toward θa = 0 as µ increases above
µ = 1. The blue and red arrows illustrate the geometric shift of these points in Quadrant I as µ increases. Only the branch
of S passing through the origin is plotted. Parameters: a, fa = 7, fd = 9, τa = 1.5, τd = 1.7; b, fa = 8, fd = 8, τa = 1.6,
τd = 1.6; and c, fa = 9, fd = 7, τa = 1.7, τd = 1.5. Blank regions denote parameter combinations for which the asymptotic
classification does not assign a unique state: either no admissible asymptotic solution is identified, or more than one admissible
solution is possible. In the three parameter regimes shown here, however, no multiple-solution cases occurred and the fraction
of unclassified cases is negligible; therefore, blank regions are not visible in the plots (see Methods for theoretical details).


has the shape of the letter H rotated by 45◦ (Fig. 3b).                   Nonetheless, this regime provides useful intuition for one-
We refer to this locus as the optimal curve, denoted S                    on-ones under relative-speed minimization. The optimal
hereafter. In Methods we derive an analytical expression                  curve for µ = 1 can be decomposed as S ≡ S1 ∪S2 , where
for S within the LC regime:                                               S1 denotes the line θa = θd , |θa | < π/2, and S2 denotes
                                                                          θa + θd = ±π, |θa | < π. Along S1 , a more aggressive
                      fa sin θa = fd sin θd .                  (8)        attacking angle θa is met by a more direct defensive re-
When this relation holds exactly, however, the asymp-                     sponse θd toward the attacker, suggesting an attempt
totic relative speed s∗ becomes zero and the radius of                    to pressure and possibly win possession of the ball; S1
relative motion also vanishes as (θa , θd ) → S, implying                 therefore indicates a risk-seeking defensive strategy. By
that a limit cycle does not occur in this case. Accord-                   contrast, along S2 , the defender chooses their angle such
ingly, S should be more precisely interpreted as the locus                that their direction of motion parallels the attacker’s,
along which s∗ can be made arbitrarily small. In the LS                   suggesting an effort to mirror the attacker’s motion to
regime, by contrast, the minimum asymptotic speed is                      avoid being outmaneuvered; S2 therefore reflects a more
achieved along θa + θd = ±π, given by                                     conservative, risk-averse defensive strategy.
                                                                             The relative-speed minimization principle states that
                      s∗ = |τa fa − τd fd |,                   (9)        the defender chooses their angle to minimize relative
which is strictly positive provided τa fa ̸= τd fd . There-               speed in response to the attacker’s angle. We now turn
fore, in general, the global infimum of the asymptotic                    to the attacker’s point of view. Within this framework,
relative speed can be approached only in the LC regime                    an attacker seeks to choose an angle that preemptively
along S (see Methods for details).                                        limits the defender’s response—but can they?
   Next we examine how the structure of the optimal                          For µ < 1, S extends along the θa axis, implying that
curve S is modulated by µ (Figs. 3a–3c, thick white                       defenders can make asymptotic relative speed arbitrarily
dashed lines; see Fig. 3d for an illustration). For µ < 1,                small for any given θa —that is, defenders can neutral-
S is defined by θd = arcsin(µ sin θa ), meaning that as µ                 ize any θa chosen by attackers. Nevertheless, θa ≈ ±π/2
increases toward 1, S stretches along the θd direction and                may be strategically favorable for attackers because these
its critical points shift vertically. For µ > 1, S is given               critical points of S force defenders to switch between risk-
by θa = arcsin µ−1 sin θd , meaning that as µ increases
                            
                                                                          seeking (S1 -like branch) and risk-averse (S2 -like branch)
above 1, S contracts along the θa direction and its critical              strategies under small perturbations in θa . Attackers
points shift horizontally. For µ = 1, S lies on the bound-                therefore may favor these angles to exploit the branching
aries of the LC regime (where the radius of relative mo-                  points for tactical advantage, even though defenders can
tion vanishes) and is therefore not physically realizable.                still minimize the asymptotic relative speed (Fig. 3).

                                                                                                                                                                               6

    a                                                                            b       0.00013 < µ 0.32
                                                                                             (n = 2879)            c       0.32 < µ 0.63
                                                                                                                             (n = 2878)          d           0.63 < µ 1
                                                                                                                                                              (n = 2879)


                                                                >1                   2                                 2                             2


                                                                        <1           0                                 0                             0




                                                                                 d




                                                                                                                 d




                                                                                                                                                 d
                              2
defender's driving angle, d




                                                                                     2                                 2                             2



                                                                                          2       0        2               2       0         2           2       0         2

                              0                                                                    a                                a                             a
                                                                                 e            1 < µ 1.6
                                                                                              (n = 3151)           f           1.6 < µ 3.5
                                                                                                                                (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                            (n = 3151)


                                                                                     2                                 2                             2
                              2                             0.00013 < µ < 0.32
                                                                                     0                                 0                             0




                                                                                 d




                                                                                                                 d




                                                                                                                                                 d
                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                                 2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                          2       0        2               2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                      a                                a                             a


FIG. 4. a, The estimated probability density function for all data (18,088 one-on-one events), shown as a grayscale contour
plot. The colored stars indicate the modal angle pairs of each of six data subsets categorized according to the value of µ. We
first split all events into two groups based on whether µ is greater or smaller than 1, each of which is further divided into
three subgroups—based on the value of µ—of roughly equal size. The µ-dependent motion of the modal angles is qualitatively
consistent with the theoretical prediction (Sec. II B and Fig. 3d). b–g, Scatter plot of each data subset (semitransparent
unfilled colored circles) and the corresponding estimated probability density function conditioned on µ (grayscale contour plot).
The modal angles were identified using a von Mises kernel assuming uncorrelated axes and an isotropic angle space with a
smoothing factor fixed across all panels. The smoothing factor was varied to verify that the peak structure remained stable (see
Methods for details). Using the same method, we identified the peaks in the full dataset (Fig. 1). In all contour plots, darker
gray shading represents higher estimated probability density; see Appendix Fig. 2 for the histograms of these partitioned data
subsets and Appendix Fig. 3 for the distribution of rescaled µ. Finally, although the µ-dependent motion of the modal angles
across angle space is qualitatively consistent with theory, the observed modal values deviate from S and are less sensitive to µ,
suggesting that finite-time effects (dependence on initial conditions; see Methods and Appendix Figs. 4 and 5 for more details)
or additional mechanisms limit the µ-dependence of angle selection. Moreover, our theory alone does not predict the defender’s
response when µ > 1, which remains an open problem.


   For µ > 1, by contrast, the attacker’s choice of driv-                                       enables them to adapt effectively to the attacker’s mo-
ing angle directly influences the attainable asymptotic                                         tion, and therefore to make the asymptotic relative speed
relative speed.   By choosing |θa | > θa∗ , where θa∗ :=                                        arbitrarily small for any given θa . For µ > 1, by contrast,
arcsin µ−1 , the attacker can prevent asymptotic rela-
            
                                                                                                the attacker’s stronger acceleration allows them to main-
tive speed from approaching zero, regardless of how the                                         tain non-zero asymptotic relative speed by strategically
defender subsequently chooses θd . This preemptive strat-                                       choosing θa in advance. The resulting critical angle pairs
egy gives the attacker a measurable advantage. The crit-                                        for different values of µ are summarized in Fig. 3d.
ical angle θa∗ decreases as µ increases above 1, expand-
ing the range of θa that attackers can choose from with-
out losing the advantage (Fig. 3d). Within |θa | > θa∗ ,                                                   C.   A theoretical account of empirical data
however, attackers may still favor sharper angles be-
cause defenders typically lie between the attacker and                                             Here we show that the empirical data reported ear-
their own goal—or more generally, the open space the                                            lier are in good agreement with theory. First, the
attacker seeks to invade. Therefore, we predict that at-                                        relative-speed minimization principle postulates that the
tackers are incentivized to choose |θa | larger than θa∗ to                                     defender’s decision follows the attacker’s choice of driv-
preempt relative-speed minimization, but their preferred                                        ing angle. In the analyzed events, approximately 85% of
|θa | should nonetheless decrease as µ increases above 1 to                                     the angle pairs (θa , θd ) have matching signs. Given the
capitalize on any potential offensive advantage associated                                      attacker’s and defender’s roles, this provides reasonable
with smaller driving angles.                                                                    empirical support for the core assumption, although the
  Overall, the difference in driving force magnitudes gov-                                      evidence remains circumstantial and context-dependent.
erns which player has the advantage in one-on-one inter-                                        Next, we examine how the empirical distribution of driv-
actions. For µ < 1, the defender’s stronger acceleration                                        ing angles changes with µ. To this end, we partition our

                                                                                                                         7

data into six non-overlapping groups based on the value        toward S, although it may be less robust in noisy local
of µ. Figure 4 shows the estimated joint probability den-      search. Therefore, players may benefit from switching be-
sity function of all data (4a), as well as of each data        tween or even combining these two objectives depending
group (4b–4g), which all exhibit two roughly symmetric         on the precision and robustness required in the situation
peaks at different locations. The modal angles identified      at hand, as S remains intact irrespective of the choice of
from the density estimates for each µ-group are overlaid       objective function. We nevertheless argue that relative-
in Fig. 4a (colored stars). The symmetric pairs of angle       speed minimization has greater explanatory power and
modes show a characteristic µ-dependent shift across the       is more useful operationally because asymptotic relative
parameter space: vertically for µ < 1 and horizontally         speed is globally well-behaved across the action space,
toward the θd -axis for µ > 1. This qualitative behavior       whereas asymptotic distance diverges in the LS regime,
is consistent with the prediction in Fig. 3d.                  in which case the near-optimal lines S2 for µ ̸= 1 cannot
   The moderate concentration of data along θa +θd = ±π        be identified.
(or S2 ) reported in Fig. 1 also coincides with the near-
optimal locus predicted for the LS regime (Sec. II B).
This suggests that the LS-optimal locus S2 represents a                          III.   DISCUSSION
defender’s fallback strategy, which may help to balance
the risk of being outmaneuvered against marginal reduc-           Our key result is that the simple principle of relative
tions in relative speed, depending on the circumstances        speed minimization captures the striking patterns in the
of the game. This tendency is in fact pronounced near          empirical distribution of driving angles during one-on-
the goal (Supplementary Information Fig. S6).                  one interactions. This explanatory power suggests that
   Our theoretical account is based purely on the model’s      the defender’s preference for relative orientation is goal-
limiting behaviors. One potential caveat is that these         oriented and strategically adaptive.
asymptotic states are never realized during one-on-ones.          Attacker–defender interactions resemble classical
In Methods we nonetheless show that they often provide         pursuit–evasion behaviors, including predator–prey
a reasonable approximation to the finite-time evolution        chase–escape dynamics widely observed in nature [49–
of phase diagrams over the course of a typical one-on-one      52]. These systems, including fish and insects, have often
event. Therefore, our account does not necessarily hinge       been studied using geometric models [53–56]. However,
on unrealizable future outcomes of the model; instead,         our framework is distinct from classical pursuit–evasion
it relies on proxies for short-term outcomes that play-        in the objective that underlies behavioral decisions:
ers can anticipate and use to choose their best angles at      whereas most studies postulate that a pursuer seeks to
the outset of one-on-one interactions (see Methods and         reach the evader, here the defender aims to minimize
Appendix Figs. 4 and 5).                                       future relative speed to the attacker.
                                                                  The principle of relative-speed minimization is consis-
                                                               tent with intuition in soccer. Jockeying is a tactical ma-
        D.   Alternative behavioral principles                 neuver in which a defender backs off and moves in par-
                                                               allel with the attacker to remain between the attacker
   So far, we have argued that the relative-speed min-         and the goal while slowing down the attacker. This re-
imization principle provides a basis for understanding         sembles S2 in spirit—the near-optimal fallback strategy
attacker–defender interactions. In Methods we show that        predicted by our theory. Moreover, the µ-dependence
asymptotic distance is also minimized along S (see also        of modal angles for µ < 1 suggests adaptive defensive
Appendix Fig. 6). This means that the same angle pairs         strategies in one-on-one encounters in response to relative
emerge from optimizing either objective, yielding alterna-     advantage in acceleration strength: when highly advan-
tive interpretations of the optimal curve and underlying       taged (µ ≪ 1), defenders tend to accelerate toward the
structure of the model. However, their landscapes are          attacker (|θd | ≪ π/2) to leverage their advantage despite
substantially different and exhibit qualitatively distinct     the associated risk, perhaps to win possession of the ball.
behavior around S (Appendix Fig. 7): in the limit-cycle        Conversely, when only marginally advantaged (µ ≈ 1),
regime, the asymptotic distance r0 converges quadrat-          defenders avoid such high-stakes maneuvers and instead
ically O(ϵ2 ) to zero along S, whereas the asymptotic          adopt lateral acceleration (|θd | ≈ π/2) because their ac-
relative speed s∗ exhibits linear convergence O(ϵ) (see        celeration advantage is insufficient to substantially re-
Methods). This geometric distinction implies that these        duce future relative speed if they attempt to “chase” the
two objectives play complementary roles in local opti-         attacker. The moderate concentration of data along S2
mization search near S. Distance minimization is better        is also reminiscent of the previously reported tendency
suited to identifying angle pairs that are “good enough”       for directional alignment between nearest opposing play-
because marginal gains in optimization are largest far         ers [44]. Overall, relative-speed minimization provides a
from S but vanish locally as the landscape flattens. Con-      simple unifying account of these empirical observations.
versely, relative-speed minimization is better suited to lo-   Since the model is largely independent of soccer-specific
cating “best among good” action pairs, as its landscape        details, similar principles may also arise in other invasion
provides a consistent proportional advantage all the way       sports, such as basketball and hockey [12].

                                                                                                                                8

   Combined with the attacker’s attempt to counteract             principle outperform the opponent in terms of on-ball
the defender’s aim, this principle also reveals a simple          success? How do the outcomes of such interactions carry
game-theoretic structure underlying player interactions           over to subsequent play? Addressing these questions will
in dynamic environments. In contrast to prior game-               help bridge player motion and collective outcomes, lay-
theoretic studies of structured settings, we analyze the          ing the foundation for understanding coordination and
competition between two moving opponents, providing a             tactics in team sports.
basis for understanding player interactions in dynamic,              Finally, the complementary roles of distance and rela-
open play settings.                                               tive speed in optimization add important subtlety to our
   Our study is certainly not without limitations. First,         findings. One possibility is that skill development may in-
our principled account of the empirical data rests on some        volve a transition from distance-based to relative-speed-
nontrivial assumptions. In our theoretical framework,             based evaluation, allowing players to sharpen their inter-
all but angle parameters are fixed at the start of each           nal representation of the payoff landscape. Identifying
event, likely determined by preceding events, followed by         the mechanisms underlying rapid orientational decisions,
the choice of θa and θd . Although this assumption is             however, requires detailed analysis of motor perception
plausible over short timescales and broadly supported by          and cognition, suggesting new directions for future re-
the data, it would benefit from additional empirical val-         search.
idation. Second, multiple defenders may press the ball               First-principles approaches are not common in stud-
carrier [57, 58], suggesting multi-player interactions as a       ies of human behavior. Yet sports data provide power-
natural extension of the model. Another promising—and             ful opportunities to quantify emergent regularities and
perhaps most important—direction is to relate this one-           discover unifying principles underlying human behavior
on-one framework to higher-level phenomena [5], ranging           [59]. Herberger’s maxim still resonates: unpredictability
from overall game status to more nuanced, fine-grained            makes soccer worth playing and watching—but perhaps
observations. For example, does the “winner” of a one-            all the more because of the striking patterns beneath the
shot interaction under the relative-speed minimization            surface.




 [1] American Philatelic Society, The Miracle of Bern: West       [13] Z. Bai and X. Bai, Sports big data: management, anal-
     Germany and the 1954 World Cup (2022), accessed                   ysis, applications, and challenges, Complexity 2021,
     March 2, 2026.                                                    6676297 (2021).
 [2] M. Stephens, No hiding place for lazy soccer defenders,      [14] K. Yamamoto and T. Narizuka, Preferential model for
     Physics 15, s144 (2022).                                          the evolution of pass networks in ball sports, Phys. Rev.
 [3] R. S. Mendes, L. C. Malacarne, and C. Anteneodo, Statis-          E 103, 032302 (2021).
     tics of football dynamics, Eur. Phys. J. B 57, 357 (2007).   [15] A. Chacoma and O. V. Billoni, Simple mechanism rules
 [4] A. Clauset, M. Kogan, and S. Redner, Safe leads and               the dynamics of volleyball, J. Phys. Complex. 3, 035006
     lead changes in competitive team sports, Phys. Rev. E             (2022).
     91, 062815 (2015).                                           [16] A. Chacoma and O. V. Billoni, Probabilistic model for
 [5] R. Marcelino, J. Sampaio, G. Amichay, B. Gonçalves,              padel games dynamics, Chaos Solitons Fractals 174,
     I. D. Couzin, and M. Nagy, Collective movement analysis           113784 (2023).
     reveals coordination tactics of team players in football     [17] Q. Nguyen, R. Jiang, M. Ellingwood, and R. Yurko, Frac-
     matches, Chaos Solitons Fractals 138, 109831 (2020).              tional tackles: leveraging player tracking data for within-
 [6] K. Yamamoto, Pólya urn model for analysis of football            play tackling evaluation in american football, Sci. Rep.
     passes, Phys. Rev. E 112, L062303 (2025).                         15, 2148 (2025).
 [7] J. Gudmundsson and M. Horton, Spatio-temporal anal-          [18] J. Li, Machine learning-based analysis of defensive strate-
     ysis of team sports, ACM Comput. Surv. 50, 1 (2017).              gies in basketball using player movement data, Sci. Rep.
 [8] K. Fujii, T. Kawasaki, Y. Inaba, and Y. Kawahara, Pre-            15, 13887 (2025).
     diction and classification in equation-free collective mo-   [19] S. Parker, G. Duthie, and S. Robertson, A framework for
     tion dynamics, PLoS Comput. Biol. 14, e1006545 (2018).            player movement analysis in team sports, Front. Sports
 [9] H. Koudela, T. M. Schaerf, T. Lathlean, A. Murphy,                Act. Living 6, 1375513 (2024).
     and M. Welch, Investigating the emergence of collective      [20] Y.-S. Cheng, A. Y.-C. Chang, and K. Doya, Information-
     states within rugby sevens gameplay, J. Sports Sci. 43,           theoretical analysis of team dynamics in football
     48 (2025).                                                        matches, Entropy 27, 224 (2025).
[10] S. Merritt and A. Clauset, Scoring dynamics across pro-      [21] H. Nakahara, K. Tsutsui, K. Takeda, and K. Fujii, Ac-
     fessional team sports: tempo, balance and predictability,         tion valuation of on- and off-ball soccer players based
     EPJ Data Sci. 3, 4 (2014).                                        on multi-agent deep reinforcement learning, IEEE Access
[11] D. Araújo and K. Davids, Team synergies in sport: the-           11, 131237 (2023).
     ory and measures, Front. Psychol. 7, 1449 (2016).            [22] K. Fujii, Machine learning in sports: open approach for
[12] V. Sarlis and C. Tjortjis, Sports analytics—evaluation of         next play analytics (Springer Nature, 2025).
     basketball players and team performance, Inf. Syst. 93,      [23] G. Ichinose, D. Miyagawa, J. Ito, and N. Masuda, Win-
     101562 (2020).                                                    ning by hiding behind others: An analysis of speed skat-

                                                                                                                                9

     ing data, PLoS One 15, e0237470 (2020).                            L. Prince, M. Kaisers, Y. Bachrach, R. Elie, L. K. Wen-
[24] C. Yeung and K. Fujii, A strategic framework for opti-             liang, F. Piccinini, et al., TacticAI: an AI assistant for
     mal decisions in football 1-vs-1 shot-taking situations: an        football tactics, Nat. Commun. 15, 1906 (2024).
     integrated approach of machine learning, theory-based         [44] T. Narizuka and Y. Yamazaki, Statistical properties for
     modeling, and game theory, Complex Intell. Syst. 10,               directional alignment and chasing of players in football
     5989 (2024).                                                       games, EPL 116, 68001 (2016).
[25] J. H. Fewell, D. Armbruster, J. Ingraham, A. Petersen,        [45] L. Pappalardo, P. Cintia, A. Rossi, E. Massucco, P. Fer-
     and J. S. Waters, Basketball teams as strategic networks,          ragina, D. Pedreschi, and F. Giannotti, A public data set
     PLoS One 7, e47445 (2012).                                         of spatio-temporal match events in soccer competitions,
[26] J. Ribeiro, P. Silva, R. Duarte, K. Davids, and J. Gar-            Sci. Data 6, 236 (2019).
     ganta, Team sports performance analysed through the           [46] M. Bassek, R. Rein, H. Weber, and D. Memmert, An
     lens of social network theory: implications for research           integrated dataset of spatiotemporal and event data in
     and practice, Sports Med. 47, 1689 (2017).                         elite soccer, Sci. Data 12, 195 (2025).
[27] A. Heuer, C. Mueller, and O. Rubner, Soccer: Is scoring       [47] F. R. Goes, L. A. Meerhoff, M. J. O. Bueno, D. M.
     goals a predictable poissonian process?, EPL 89, 38007             Rodrigues, F. A. Moura, M. S. Brink, M. T. Elferink-
     (2010).                                                            Gemser, A. J. Knobbe, S. A. Cunha, R. S. Torres, et al.,
[28] A. Chacoma, N. Almeira, J. I. Perotti, and O. V. Billoni,          Unlocking the potential of big data to support tactical
     Stochastic model for football’s collective dynamics, Phys.         performance analysis in professional soccer: A system-
     Rev. E 104, 024110 (2021).                                         atic review, Eur. J. Sport Sci. 21, 481 (2021).
[29] A. Chacoma, O. V. Billoni, and M. N. Kuperman, Com-           [48] L. Brink, S. K. Ha, J. Snowdon, F. Vidal-Codina,
     plexity emerges in measures of the marking dynamics in             B. Rauch, F. Wang, D. Wu, M. A. López-Felip, C. Clanet,
     football games, Phys. Rev. E 106, 044308 (2022).                   and A. E. Hosoi, Measuring skill via player dynamics in
[30] T. Narizuka, K. Yamamoto, and Y. Yamazaki, Statistical             football dribbling, Sci. Rep. 13, 19004 (2023).
     properties of position-dependent ball-passing networks in     [49] A. Kamimura and T. Ohira, Group chase and escape,
     football games, Physica A 412, 157 (2014).                         New J. Phys. 12, 053013 (2010).
[31] G. Ichinose, T. Tsuchiya, and S. Watanabe, Robust-            [50] P. J. Nahin, Chases and escapes: the mathematics of pur-
     ness of football passing networks against continuous node          suit and evasion (Princeton University Press, 2012).
     and link removals, Chaos Solitons Fractals 147, 110973        [51] K. Tsutsui, M. Shinya, and K. Kudo, Underlying struc-
     (2021).                                                            ture in the dynamics of chase and escape interactions,
[32] T. Morishita, Y. Aruga, M. Nakayama, A. Kijima, and                Sci. Rep. 9, 15051 (2019).
     H. Shima, Tactical analysis of football games by vector       [52] B. R. Fajen and W. H. Warren, Behavioral dynamics of
     calculus of last-pass performance, Physica A 666, 130507           intercepting a moving target, Exp. Brain Res. 180, 303
     (2025).                                                            (2007).
[33] W. Spearman, Beyond expected goals, in Proceedings of         [53] P. Domenici, J. M. Blagburn, and J. P. Bacon, Animal
     the 12th MIT Sloan Sports Analytics Conference (2018)              escapology I: theoretical issues and emerging trends in
     pp. 1–17.                                                          escape trajectories, J. Exp. Biol. 214, 2463 (2011).
[34] T. Narizuka and Y. Yamazaki, Clustering algorithm for         [54] Y. Kawabata, H. Akada, K. Shimatani, G. N. Nishihara,
     formations in football games, Sci. Rep. 9, 13172 (2019).           H. Kimura, N. Nishiumi, and P. Domenici, Multiple pre-
[35] T. Narizuka, Y. Yamazaki, and K. Takizawa, Space eval-             ferred escape trajectories are explained by a geometric
     uation in football games via field weighting based on              model incorporating prey’s turn and predator attack end-
     tracking data, Sci. Rep. 11, 5509 (2021).                          point, eLife 12, e77699 (2023).
[36] J. Fernandez and L. Bornn, Wide open spaces: A sta-           [55] Y. Jiao, B. Colvert, Y. Man, M. J. McHenry, and
     tistical technique for measuring space creation in profes-         E. Kanso, Evaluating evasion strategies in zebrafish lar-
     sional soccer, in Sloan sports analytics conference, Vol.          vae, Proc. Natl. Acad. Sci. U.S.A. 120, e2218909120
     2018 (2018).                                                       (2023).
[37] J. B. Keller, A theory of competitive running, Phys. To-      [56] A. W. Szopa-Comley and C. C. Ioannou, Responsive
     day 26, 42 (1973).                                                 robotic prey reveal how predators adapt to predictabil-
[38] B. R. Fajen and W. H. Warren, Behavioral dynamics of               ity in escape tactics, Proc. Natl. Acad. Sci. U.S.A. 119,
     steering, obstacle avoidance, and route selection., J. Exp.        e2117858119 (2022).
     Psychol. Hum. Percept. Perform. 29, 343 (2003).               [57] G. Andrienko, N. Andrienko, G. Budziak, J. Dykes,
[39] A. Fujimura and K. Sugihara, Geometric analysis and                G. Fuchs, T. von Landesberger, and H. Weber, Visual
     quantitative evaluation of sport teamwork, Syst. Com-              analysis of pressure in football, Data Min. Knowl. Dis-
     put. Jpn. 36, 49 (2005).                                           cov. 31, 1793 (2017).
[40] M. A. López-Felip and H. S. Harrison, The touch & go         [58] K. Yokoyama, H. Shima, K. Fujii, N. Tabuchi, and Y. Ya-
     dribbling model, Chaos Solitons Fractals 140, 110186               mamoto, Social forces for team coordination in ball pos-
     (2020).                                                            session game, Phys. Rev. E 97, 022410 (2018).
[41] T. Narizuka, K. Takizawa, and Y. Yamazaki, Validation         [59] F. Radicchi, Universality, limits and predictability of
     of a motion model for soccer players’ sprint by means of           gold-medal performances at the olympic games, PLoS
     tracking data, Sci. Rep. 13, 865 (2023).                           One 7, e40335 (2012).
[42] P.-A. Chiappori, S. Levitt, and T. Groseclose, Test-          [60] M. Di Marzio, A. Panzera, and C. C. Taylor, Kernel den-
     ing mixed-strategy equilibria when players are hetero-             sity estimation on the torus, J. Stat. Plann. Inference
     geneous: The case of penalty kicks in soccer, Am. Econ.            141, 2156 (2011).
     Rev. 92, 1138 (2002).
[43] Z. Wang, P. Veličković, D. Hennes, N. Tomašev,

                                                                                                                            10

                   IV.    METHODS                                We obtain the model trajectory rp by numerically
                                                               evolving the corresponding equation of motion in Eq. 1
                         A.   Data                             over a broad range of parameter values, while fixing the
                                                               trajectory of the opposing player q ̸= p to its empiri-
   Our dataset was provided by DataStadium Inc., in-           cal counterpart, namely, rq ≡ r̃q . Repeating this process
cluding both event and tracking data from 306 games in         for different parameter values, we identify the parameters
the 2023 season of the J1 League (the premier division         that minimize ϵp over bounded parameter ranges for each
of the professional soccer league in Japan). Event data        one-on-one event. Our analysis is restricted to events for
allows us to identify the player in possession of the ball     which errors are sufficiently small. More details are pro-
and the corresponding time interval. Tracking data pro-        vided in Supplementary Information Secs. S1 and S2.
vides two-dimensional positions of all players on the field
at centimeter resolution, sampled every 40 ms. Combin-
                                                                                    D.    Preliminaries
ing these sources, we isolate ball-possession events across
games (a ball possession event is defined in the main
text; see Supplementary Information Sec. S1 for more             Let r := rd − ra and v := vd − va denote the relative
details, including how to identify ball-possession events      position and velocity, respectively. We also define the
from event data).                                              center-of-mass variables, up to a constant factor, as R :=
                                                               ra + rd and V := va + vd . Let er := e1 and es := −e2 .
                                                               The equations governing the relative and center-of-mass
                   B.    Preprocessing                         motion are given by

   We identify one-on-one events among ball-possession                       v̇ = −αv − βV + F1 er + F2 es ,              (11a)
events by imposing the following conditions: (i) the event                  V̇ = −βv − αV + G1 er + G2 es ,               (11b)
duration exceeds 0.5 s; (ii) both the attacker and the de-
fender have net displacements greater than 5 m over the        where α, β, F1 , F2 , G1 , and G2 are defined in the main
event; (iii) the attacker is not a goalkeeper; (iv) the an-    text. We represent the relative position r in polar coor-
gle between r and the vector from the attacker’s position      dinates (ρr , ϕr ) as
to the opponent’s goal is less than 60◦ at the start of                                                     
the event; and (v) the nearest opposing player remains                                           cos ϕr (t)
unchanged throughout the event. The angular condition                             r(t) = ρr (t)             .     (12)
ensures that the defender lies approximately between the                                          sin ϕr (t)
attacker and their own goal at the start of the event (see
Supplementary Information Sec. S1 for additional details       Similarly, the center-of-mass position R is expressed in
on data preprocessing).                                        the basis {er , es }, in polar coordinates (ρR , ϕR ), as

                                                                 R(t) = ρR (t)[cos(ϕR (t) − ϕr (t)) er
              C.   Estimating parameters                                                  + sin(ϕR (t) − ϕr (t)) es ].     (13)

   We fit our model to the identified one-on-one events        For convenience, we omit explicit time dependence where
and estimate parameters. Let {r̃p (tn )}n=0,...,T −1 denote    clear from context.
the smoothed empirical trajectory of player p ∈ {a, d}
during a given event, where T is the number of recorded
frames for that event. We fit the model trajectory, rp , to                          E.    Limit cycles
the empirical trajectory, r̃p , by minimizing the following
error function over the parameters (τp , fp , θp ):               Here we derive the asymptotic behaviors of our model
            1
                PT −1                                          from Eq. 11, mentioned in Sec. II B. First, we derive limit
          T −1    t=1 ∥r̃p (t) − rp (t)∥                       cycles and identify the asymptotic relative speed. Using
    ϵp = PT −1                            , p ∈ {a, d}. (10)
              t=1 ∥r̃p (t) − r̃p (t − 1)∥
                                                               the polar representations of r and R (see Eqs. 12 and
                                                               13), we rewrite the equations of relative and center-of-
Here ∥ · ∥ denotes the Euclidean norm. The numera-             mass motion. Because ėr = ϕ̇r es and ės = −ϕ̇r er , we
tor represents the mean pointwise distance between the         find that
model and empirical trajectories. The denominator pro-
vides a discrete approximation to the path length of the            v = ρ̇r er + ρr ϕ̇r es ,                               (14)
empirical trajectory, obtained by summing the Euclidean                 h                 i
distances between successive points on the trajectory.              v̇ = ρ̈r − ρr (ϕ̇r )2 er + (2ρ̇r ϕ̇r + ρr ϕ̈r )es .    (15)
This quantity represents the mean pointwise distance
between the trajectories normalized by the total path          Likewise, letting Φ := ϕR − ϕr , we find
length.

                                                                                                                                 11
     h                        i
  V = ρ̇R cos Φ − ρR ϕ̇R sin Φ er                                   Let X = r0 ω, Y = R0 ω cos λ, and Z = R0 ω sin λ. Then,
                      h                      i                      Eqs. 22–25 are given by the coupled algebraic equations
                   + ρ̇R sin Φ + ρR ϕ̇R cos Φ es ,        (16)
                                                                                     −ωX = βZ + F1 ,
and                                                                                     0 = −αX − βY + F2 ,
                                                                                                                                (26)
        h                                                     i                      −ωY = αZ + G1 ,
 V̇ = ρ̈R cos Φ−2ρ̇R ϕ̇R sin Φ−ρR ϕ̈R sin Φ−ρR (ϕ̇R )2 cos Φ er
                                                                                     −ωZ = −βX − αY + G2 .
 h                                                      i
+ ρ̈R sin Φ+2ρ̇R ϕ̇R cos Φ+ρR ϕ̈R cos Φ−ρR (ϕ̇R )2 sin Φ es .   After some algebraic manipulations, we obtain
                                                             (17)
                                                                                           −αF1 + βG1 + ωF2
                                                                                     X=                     .                   (27)
Then, the relative and center-of-mass motions (Eq. 11)                                           2αω
are described by
                                                                    Therefore, the speed of this uniform circular motion is
  ρ̈r − ρr (ϕ̇r )2                                                  given by
                                         
      = −αρ̇r − β ρ̇R cos Φ − ρR ϕ̇R sin Φ + F1 ,         (18)                                     |−αF1 + βG1 + ωF2 |
                                                                          s = r0 |ω| = |X| =                           .        (28)
                                                                                                         2α|ω|
  2ρ̇r ϕ̇r + ρr ϕ̈r
                                                                  The angular velocity ω satisfies the following cubic equa-
      = −αρr ϕ̇r − β ρ̇R sin Φ + ρR ϕ̇R cos Φ + F2 , (19)           tion:
  ρ̈R cos Φ − 2ρ̇R ϕ̇R sin Φ − ρR ϕ̈R sin Φ − ρR (ϕ̇R )2 cos Φ
                                                                      F2 ω 3 + (αF1 + βG1 )ω 2 + F2 (α2 + β 2 ) − 2αβG2 ω
                                                                                                                      
                                            
      = −β ρ̇r − α ρ̇R cos Φ − ρR ϕ̇R sin Φ + G1 ,         (20)
                                                                                           + (α2 − β 2 )(αF1 − βG1 ) = 0.       (29)
                                                      2
  ρ̈R sin Φ + 2ρ̇R ϕ̇R cos Φ + ρR ϕ̈R cos Φ − ρR (ϕ̇R ) sin Φ
                                                                  We note that if τ̃ := τa = τd and fa = fd ,
      = −βρr ϕ̇r − α ρ̇R sin Φ + ρR ϕ̇R cos Φ + G2 . (21)
                                                                                         1 1                  θa − θ d
                                                                                    ω=            ,     B=             .        (30)
Suppose both relative and center-of-mass trajectories ex-                                τ̃ tan B                2
hibit uniform circular motions, potentially with different          When the relative and center-of-mass trajectories both
radii and angular frequencies, that is,                             exhibit uniform circular motions, the attacker and de-
                                                                    fender are also in uniform circular motion (see Fig. 2b or
                ρr (t) = r0 , ϕr (t) = ωt,
                                                                    Appendix Fig. 1).
                ρR (t) = R0 , ϕR (t) = Ωt + λ.                         While not essential for understanding our main results,
                                                                    it is instructive to derive individual player motion in ad-
Here, r0 > 0 and R0 > 0 are the radii of the relative and
                                                                    dition to the relative and center-of-mass motion. To this
center-of-mass circular motions, with angular velocities ω
                                                                    end, we identify R2 with C and express our solution in
and Ω, respectively (ω, Ω ̸= 0). The constant λ accounts
                                                                    the complex plane:
for the phase difference between the relative and center-
of-mass circular motions. We find                                               r(t) = r0 eiωt ,      R(t) = R0 ei(ωt+λ) ,      (31)
             ρ̈r = ρ̇r = 0,   ρ̈R = ρ̇R = 0,                        where r0 , R0 ∈ R>0 and i denotes the imaginary unit.
             ϕ̇r = ω,   ϕ̇R = Ω,    ϕ̈r = ϕ̈R = 0.                  We find

Using these relations, Eqs. 18 and 19 become                                 eiωt                               eiωt
                                                                                  −r0 + R0 eiλ ,                     r0 + R0 eiλ .
                                                                                                                               
                                                                      ra =                               rd =
                                                                              2                                  2
       −r0 ω 2 = βR0 Ω sin(ϕR − ϕr ) + F1 ,                                                                                     (32)
            0 = −αr0 ω − βR0 Ω cos(ϕR − ϕr ) + F2 .
                                                                    Let us define
Because the left-hand sides of the equations above are                                1
                                                                                        q
time-independent, so are the right-hand sides. Thus, ω =                          ρa =    r02 + R02 − 2r0 R0 cos λ,             (33)
                                                                                      2
Ω. That is,
                                                                                 ψa = arg −r0 + R0 eiλ .
                                                                                                         
                                                                                                                                (34)
            −r0 ω 2 = βR0 ω sin λ + F1 ,                  (22)                        1
                                                                                        q
                                                                                 ρd =     r02 + R02 + 2r0 R0 cos λ,             (35)
                 0 = −αr0 ω − βR0 ω cos λ + F2 .          (23)                        2
                                                                                 ψd = arg r0 + R0 eiλ .
                                                                                                       
                                                                                                                                (36)
Similarly, given ω = Ω, we find
      −R0 ω 2 cos λ = αR0 ω sin λ + G1 ,                  (24)      Then we obtain

      −R0 ω 2 sin λ = −βr0 ω − αR0 ω cos λ + G2 .         (25)                 ra = ρa ei(ωt+ψa ) ,     rd = ρd ei(ωt+ψd ) ,    (37)

                                                                                                                                   12

implying that both the attacker and defender undergo                 above, in which case the asymptotic relative speed is
circular motion at constant speed. Finally, we note that             given by ∥v∞ ∥ = |τa fa − τd fd |, i.e., the absolute differ-
our model is translationally invariant, i.e.,                        ence between the attacker’s and defender’s steady-state
                                                                     speeds. Because ηµ > 0, however, this may not be glob-
                    (r′a , r′d ) = (ra + c, rd + c)           (38)   ally minimum in the (θa , θd ) parameter space; in fact, we
                                                                     will later show that it is suboptimal globally when the
is also a solution for any constant vector c ∈ R2 if (ra , rd )      limit cycle regime is taken into account and the large-ω
satisfies Eq. 1. Therefore, the attacker and defender do             branch is dynamically relevant.
not necessarily rotate around the origin; rather, they                  We derive individual motion from the asymptotic rel-
may exhibit uniform circular motion centered around any              ative and center-of-mass motion. We note that
point in the plane, depending on the initial conditions.
                                                                              r = ρr er ,   R = ρR (cos Φ er + sin Φ es ).        (45)
          F.    Asymptotic logarithmic spirals                       Therefore, we find

  Next, we derive asymptotic logarithmic spirals that                          1
                                                                           ra =  [(−ρr + ρR cos Φ)er + ρR sin Φ es ] ,            (46)
grow outward. Let us consider cases where                                      2
                                                                               1
   ρ̇r → a,    ρr ϕ̇r → c,       ρ̇R → A,     ρR ϕ̇R → C,     (39)         rd = [(ρr + ρR cos Φ)er + ρR sin Φ es ] .              (47)
                                                                               2
where a, A > 0 and c, C ̸= 0 are constants as t → ∞.                 The radius of each individual motion is thus given by
This means that both relative and center-of-mass mo-
                                                                                      1
                                                                                        q
tions attain constant radial and tangential speeds in the                        ρa =     ρ2r + ρ2R − 2ρr ρR cos Φ,      (48)
long-time limit. Assuming that the radial acceleration                                2
                                                                                      1
                                                                                        q
of relative motion vanishes asymptotically (ρ̈r → 0), we                         ρd =     ρ2r + ρ2R + 2ρr ρR cos Φ.      (49)
find                                                                                  2
                         c2                          c               Let Ψa and Ψd be the angles of the attacker and the
          ρr (ϕ̇r )2 ∼      → 0,      ρ̇r ϕ̇r ∼ a      → 0.   (40)   defender relative to er , respectively, so that
                         ρr                         ρr
Similarly, provided ρ̈R → 0, we find                                                  ra = ρa eiϕa ,    rd = ρd eiϕd ,            (50)

                   ρR (ϕ̇R )2 → 0,    ρ̇R ϕ̇R → 0.            (41)   where
Then, these parameters satisfy the following asymptotic                             ϕa = ϕr + Ψa ,      ϕd = ϕr + Ψd .            (51)
relations:
                                                                    Since ρr = at + o(t) and ρR = At + o(t), we find
     
      0 ∼ −αa − β(A cos Φ − C sin Φ) + F1 ,
     
     0 ∼ −αc − β(A sin Φ + C cos Φ) + F ,                                                             
                                          2                                                    1 C    c
                                                   (42)                       Φ̇ = ϕ̇R − ϕ̇r =      −     + o(1/t),               (52)
     
      0 ∼ −βa − α(A cos Φ −  C sin Φ) + G 1,                                                  t A a
     
       0 ∼ −βc − α(A sin Φ + C cos Φ) + G2 ,
     
                                                                     giving rise to
giving                                                                                                     
                                                                                                    C   c
                                                                                  Φ(t) = Φ∗ +         −         ln t + o(ln t).   (53)
                   αF1 − βG1              αF2 − βG2                                                 A a
             a=              ,       c=             .         (43)
                    α2 − β 2               α2 − β 2
                                                                     Consistency of Eq. 42 requires that Φ converges to some
Therefore,                                                           time-independent value Φ∗ modulo 2π as t → ∞, imply-
               p                                                     ing
   ∥v∞ ∥ =   a2 + c2
              1                                                                                        C  c
                                                                                              k :=       = ,                      (54)
                   p
          = 2    2
                     (αF1 − βG1 )2 + (αF2 − βG2 )2                                                     A  a
           α −β
Equivalently, in the dimensionless form (see Sec. IV J), it          and
is given by
                                                                                                Φ → Φ∗ .                          (55)
          ∥v∞ ∥ p
 ∥v̂∞ ∥ =        = 1 + (ηµ)2 + 2ηµ cos(θd + θa ), (44)               Provided that ρr and ρR scale with t for large t, ρa and
           τd fd
                                                                     ρd also scale with t. Likewise, we find
where η := τa /τd and µ := fa /fd . Notice that θa + θd =
±π minimizes the asymptotic relative speed obtained                                     Ψp → Ψ∗p ,      p ∈ {a, d}.               (56)

                                                                                                                          13

Therefore, in the limit of t → ∞, we obtain                       H.     Overlap (or lack thereof ) between LS and LC
                                                                                          regimes
                      ϕp (t) ∼ k ln ρp (t),               (57)
implying that player p’s motion follows a logarithmic spi-          We discuss whether and when the limit-cycle and loga-
ral asymptotically.                                              rithmic spiral regimes are mutually exclusive and collec-
   Finally, we explain why Eq. 39 produces asymptotic            tively exhaustive in the (θa , θd ) space. Here we focus on
logarithmic spirals. Here we focus on relative motion;           relative motion. A necessary condition for an outward
the same argument applies to the center-of-mass motion.          logarithmic spiral to emerge is given by a > 0. More
Given ρ̇ = a, we have ρ = at + ρ0 , where ρ0 is the initial      explicitly,
distance between the attacker and the defender. Because
ρϕ̇ = c, we find                                                                     P := αF1 − βG1 > 0.                (62)
             Z t
                    c         c              s=t                 Similarly, a necessary condition for uniform circular mo-
     ϕ(t) =               ds = [ln(as + ρ0 )]s=0 ,    (58)
              0  as + ρ 0     a                                  tion to hold is r0 > 0, or equivalently,
yielding
                               c   ρ                                           Q := −αF1 + βG1 + ωF2 > 0.               (63)
                         ϕ=      ln ,                     (59)
                               a ρ0                              Here we are interested in whether P and Q have opposite
which reproduces the definition of a logarithmic spiral.         signs. First, we find

                                                                                       Q = −P + ωF2 .                   (64)
           G.    Derivation of the optimal curve
                                                                 Using these notations, Eq. 7 is given by
  Let us turn to the limit cycle regime, where the asymp-         F2 ω 3 + (αF1 + βG1 )ω 2 + Kω + (α2 − β 2 )P = 0, (65)
totic speed is given by Eq. 6. Here we show that mini-
mum asymptotic speed is achieved (in the θa –θd plane)           where
only in the limit-cycle regime for any η > 0 and µ > 0.
We also derive the analytical expression for the optimal                          K = F2 (α2 + β 2 ) − 2αβG2 .          (66)
curve S by a simple perturbation argument.
  Our goal is to find the angular frequency ω that mini-         Suppose that P is small. Then, Eq. 65 yields the small
mizes the asymptotic relative speed s∗ . From Eq. 6, the         angular frequency
asymptotic speed is bounded by
                                                                                        P 2
                    | − αF1 + βG1 |    1                                       ω≈−        (α − β 2 ),   P ≈ 0,          (67)
                 ∗
                s ≤                 +    |F2 |.           (60)                          K
                         2α|ω|        2α
                                                                 for K ̸= 0. The induced quadratic equation is
We notice that the right-hand side of Eq. 60 tends to
zero as |ω| → ∞ and |F2 | → 0. Since ω depends on F2 ,                        F2 ω 2 + (αF1 + βG1 )ω + K ≈ 0,           (68)
however, we must investigate the limiting behavior of |ω|
in the limit |F2 | → 0, i.e., whether |ω| indeed tends to        which has no real solution if and only if
infinity in this limit.
   Suppose F2 = O(ϵ), where ϵ ≪ 1. In the limit ϵ → 0,                        ∆ = (αF1 + βG1 )2 − 4F2 K < 0,            (69)
Eq. 7 is singularly perturbed, and this equation has a
solution of the order ϵ−1 (provided the non-degeneracy           which requires
condition αF1 + βG1 ̸= 0). The other two solutions are
                                                                                           F2 K > 0.                    (70)
O(1). The large-ω branch, ω = O(ϵ−1 ), blows up as ϵ
tends to zero. Therefore, the asymptotic relative speed          Therefore, when P is small, if the cubic has indeed only
in this limit is given by s∗ = O(ϵ); as a corollary, we          one real solution approximated by Eq. 67 (hence two
obtain r0 = O(ϵ2 ). In other words, while the angular            other complex conjugates), P and Q have opposite signs,
frequency of circular motion tends to infinity, its speed        because
converges to zero because the radius converges to zero
                                                                                            α2 − β 2
                                                                                                      
at a faster rate than the angular frequency blows up. In
short, as |F2 | → 0, the asymptotic relative speed becomes                     Q≈− 1+                F2 P.           (71)
                                                                                               K
arbitrarily small, that is,
                                                                 If the cubic has only one real root, this result extends be-
           ∀ζ > 0, ∃(θa , θd ) : 0 < s∗ (θa , θd ) < ζ,   (61)
                                                                 yond the limiting regime: that is, the expressions P and
provided that the singular solution is dynamically rel-          Q have opposite signs throughout the parameter space
evant. The analytical expression for the optimal curve           generically. To see why, we investigate whether Q = 0
(Eq. 8) arises from the limiting condition F2 = 0. Note          and P ̸= 0 can occur at the same time. Suppose this
that |F2 | > 0 is required to guarantee r0 > 0.                  happens assuming that the cubic has only one real root.

                                                                                                                                                          14

We denote such an ω by ω̄ := P/F2 . Using ω̄, we factor                              we find that the intrinsic damping time for v is given by
the following cubic polynomial:                                                      τ := max(τa , τd ). In other words, the effect of the initial
                                                                                     condition disappears over the timescale of τ . Note, how-
  φ(ω) = F2 ω 3 + (αF1 + βG1 )ω 2 + Kω + (α2 − β 2 )P.
                                                                                     ever, that this only provides the exponential convergence
                                                    (72)
                                                                                     time for v to reach the ultimate bound fa τa +fd τd , which
Since φ(ω̄) = 0, we find                                                             is different from orbital convergence.
             φ(ω) = (ω − ω̄)(Aω 2 + Bω + C),                                  (73)
where the polynomial coefficients are A = F2 , B = αF1 +                                            J.    Dimensionless formulation
βG1 + ω̄F2 , and C = −(α2 − β 2 )F2 . The discriminant
of the quadratic polynomial Aω 2 + Bω + C is given by                                  We introduce the nondimensional parameters
¯ = (αF1 +βG1 + ω̄F2 )2 +4F 2 (α2 −β 2 ), which is strictly
∆                              2
positive. Thus, the cubic equation φ(ω) = 0 has three                                                              τa           fa
                                                                                                             η=       ,   µ=       .                    (77)
real roots, contradicting the initial assumption.                                                                  τd           fd
   We just showed that if the cubic has only one real
                                                                                     Under the following change of variables,
root, P and Q always have opposite signs. When does
the cubic have only one real root? Below, we present a                                                   t             ra          rd
simple and informative case in which the cubic always                                              t̂ =     , r̂a = 2 , r̂d = 2 ,
                                                                                                        τd           τd fd        τd fd
has a unique real root. Suppose that β is small (i.e.,                                                      va             vd
τa ≈ τd ). Up to leading order, the cubic reduces to                                               v̂a =         , v̂d =        ,
                                                                                                           τd fd          τd fd
                (ω 2 + α2 )(F2 ω + F1 α) = 0,                                 (74)
                                                                                     Eq. 1 is written as
which has exactly one real solution given by                                          
                                                                                        dv̂       v̂
                                           F1                                          a = − a + µ [cos θa e1 (r̂a , r̂d ) + sin θa e2 (r̂a , r̂d )] ,
                                                                                      
                                 ω=−          α,                              (75)       dt̂       η
                                                                                      
                                           F2
                                                                                       dv̂ d
when F2 ̸= 0. Therefore, when τa ≈ τd , it is guaranteed
                                                                                      
                                                                                             = −v̂d + [− cos θd e1 (r̂a , r̂d ) + sin θd e2 (r̂a , r̂d )] .
                                                                                         dt̂
that P and Q have opposite signs, implying that the
two asymptotic regimes for relative motion are mutually                              This implies that only four parameters are relevant—
exclusive and collectively exhaustive in the angle space                             namely, θa , θd , η > 0, and µ > 0. All of our analytical
(except in some measure-zero regions), if the necessary                              results apply by resetting
conditions discussed thus far suffice to characterize each
asymptotic regime.                                                                               τa = η,      τd = 1,     fa = µ,      fd = 1.          (78)


   I.   An estimate of the exponential decay time                                                    K.    Identifying modal angles


  Here we derive the intrinsic damping time of the                                     We identify modal angles in a given dataset using the
system. Let Fa (ra , rd ) := fa [cos θa e1 + sin θa e2 ] and                         toroidal kernel density estimation [60] and local gradient-
Fd (ra , rd ) := fd [− cos θd e1 + sin θd e2 ]. Since                                based optimization. First, we estimate the probability
                                                                                     density function of angles in a given dataset, using a
                     − τtp                                                           product of von Mises kernels and assuming independent
  vp (t) = vp (0)e
                       Z t                                                           angular components and an isotropic smoothing param-
                                                      − τ1p (t−s)                    eter:
                 +               Fp (ra (s), rd (s))e                   ds,   (76)
                         0                                                                          X    n h                             io
                                                                                                      exp κ cos θa − θaj + cos θd − θdj
                                                                                                                          
we obtain                                                                             ρ(θa , θd ) ∝                                           ,
                                                                                                      j
                                  − t
    ∥vp (t)∥ ≤ ∥vp (0)∥e τp                                                                                                                             (79)
                    Z t
                                              − 1 (t−s)
                 +      ∥Fp (ra (s), rd (s))∥e τp       ds                           where θpj is the angle for player p in event j, and κ > 0 is
                             0                                                       the smoothing factor. We then minimize the negative log
                                  − τtp                    − τtp
             = ∥vp (0)∥e                  + fp τp (1 − e           ).                of the estimated density using the L-BFGS-B algorithm
                                                                                     (SciPy implementation) over an unconstrained parame-
Therefore, the intrinsic damping time for vp is τp . Simi-                           ter space, with angles mapped to [−π, π) via periodic
larly, since                                                                         wrapping. Optimization is initialized with points on a
     ∥v(t)∥ = ∥vd (t) − va (t)∥ ≤ ∥vd (t)∥ + ∥va (t)∥                                uniform grid over [−π, π)2 , as well as all individual data
               X                                                                     in the dataset. We exclude peaks that are in the vicin-
            ≤         fp τp + (∥vp (0)∥ − fp τp )e−t/τp ,                            ity of previously identified peaks within a threshold Eu-
               p∈{a,d}                                                               clidean distance on the torus (set to 0.2), and retain the

                                                                                                                         15

top two peaks with the highest densities. Implementing                         DATA AVAILABILITY
this process over all subsets of data, we identify six pairs
of peaks corresponding to the various ranges of µ. We             The dataset used in this study was provided by DataS-
also examine whether the observed geometric structure          tadium Inc. under institutional agreements and cannot
remains robust when κ is varied (κ ∈ [2, 10]) (see Supple-     be made publicly available due to contractual nondisclo-
mentary Information Figs. S7–S14); κ = 4 was applied           sure terms. The full dataset may be obtained directly
in Figs. 1 and 4.                                              from DataStadium Inc. for a fee.


                                                                              ACKNOWLEDGMENTS


  L.   Finite-time evolution of objective landscapes              H.G. acknowledges support from the Japan Society for
                                                               the Promotion of Science (JSPS) through the JSPS Re-
                                                               search Fellowship for Young Scientists. T.N. acknowl-
  Here we show that asymptotic behaviors provide a rea-        edges support from a JSPS Grant-in-Aid for Early-Career
sonable approximation to the finite-time evolution over        Scientists (Grant No. JP23K16729). H.N. acknowledges
the course of a typical one-on-one event. First, the em-       support from JSPS KAKENHI (Grant No. 26K00677)
pirical median of the intrinsic decay time is τmed ≈ 2.97,     and the MEXT Promotion of Distinctive Joint Us-
across all filtered one-on-one dribbling events. By com-       age/Research Center Support Program (Grant No. JP-
parison, the median duration of a one-on-one is approx-        MXP0724020292). The authors acknowledge DataSta-
imately 2.52 seconds. Therefore, the players’ velocities       dium Inc. for providing access to proprietary data under
decay exponentially, typically on a timescale comparable       nondisclosure agreements (access granted through paid
to the ball-possession duration.                               licenses). This study was originally conceived for the
                                                               2025 Sports Data Science Competition, organized in part
   We next compute the relative speed at t = hτ across         by the School of Statistical Thinking at the Institute of
the angle space (h > 0). Appendix Figs. 4 and 5 visual-        Statistical Mathematics, Research Organization of Infor-
ize the finite-time relative speed and distance for a wide     mation and Systems.
range of h, with the asymptotic results in the lower-right
panels for comparison. While the predicted asymptotic
behavior (either a limit cycle or an outward logarithmic                   AUTHOR CONTRIBUTIONS
spiral) may not be evident yet, finite-time relative speed
already shows meaningful variation across the angle space
                                                                  All authors contributed to conceptualization and study
sufficient to reveal predicted optimal regions, typically
                                                               design, interpretation of the results, and editing of the pa-
as early as t ≈ τ . This suggests that asymptotic be-
                                                               per; I.Y., H.G., K.O., and T.N. contributed to data cura-
havior is a good predictor of the short-term evolution
                                                               tion and analysis; H.G. performed mathematical analysis
of relative speed on the timescale of the initial exponen-
                                                               with input from K.O.; I.Y. and H.G. designed and gen-
tial relaxation of players’ velocities—hence, of the typical
                                                               erated figures; H.G. led the writing of the paper with
ball-possession duration.
                                                               literature input from T.N., and prepared the Analysis
  It is also worth noting that S2 -like lines can appear       and Supplementary Figure sections in Supplementary In-
optimal at early times in the relative-speed landscape,        formation; H.G. and K.O. wrote the Methods section in
despite not being asymptotically so (Appendix Figs. 4          Supplementary Information. I.Y. and H.G. contributed
and 5).                                                        equally to this work.

                                                                                                                                                                                                                          16

     a                    Player trajectories                    b                    Relative motion                                     c                    Relative speed and distance
                                                                     4
      48                                                                                                                                              4                                                     8
                                                                     2
      46




                                                                                                                                   relative speed, s = v
                                                                                                                                                      3                                                     6
      44                                                             0




                                                                                                                                                                                                            distance, r
      42
  y




                                                             y
                                                                     2                                                                                2
                                                                                                                                                                                                            4
      40
                                              attacker, ra                                                                                                                             s(t), simulated
      38                                                             4                                                                                1
                                              defender, rd                                                                                                                             s * , analytical     2
      36                                      ra (0)                            relative position, r                                                                                     r(t) , simulated
                                              rd (0)                 6          r(0)                                                                                                   r0 , analytical
      34                                                                                                                                              0
             40                  45           50                            2          0          2         4         6                                    0   20      40         60       80         100
                                      x                                                          x                                                                       time, t
     d                    Player trajectories                    e                    Relative motion                                     f                    Relative speed and distance
     200                                                                                               relative position, r
                                                             1200                                      r(0)                                      10                                                         1400
         0                                                                                                                                                                                                  1200
                                                             1000                                                                                     8




                                                                                                                              relative speed, s = v
     200                                                                                                                                                                                                    1000
                                                                 800




                                                                                                                                                                                                                   distance, r
     400                                                                                                                                              6                                                     800
                                                                 600
y




                                                             y




     600                                                                                                                                              4                                                     600
                                                                 400
                      attacker, ra                                                                                                                                                                          400
     800                                                         200                                                                                                                   s(t), simulated
                      defender, rd                                                                                                                    2
                      ra (0)                                                                                                                                                           s * , analytical     200
    1000                                                             0                                                                                                                   r(t) , simulated
                      rd (0)                                                                                                                                                                                0
                                                                                                                                                      0
                  0        250        500   750 1000                     1000              500                  0                                          0     50         100         150           200
                                       x                                                         x                                                                       time, t

Appendix Figure 1. Model trajectories extended well beyond empirical time windows and the corresponding time
evolution of state variables (the model trajectories in Fig. 2 are extended): a–c, limit cycles converging to uniform circular
motion (corresponding to Fig. 2b); d–f, logarithmic spirals growing outward (corresponding to Fig. 2d). Solutions are
extended up to (a–c) t = 100 and (d–f ) t = 200, so that the asymptotic behaviors are visibly recognizable. c,f, The
horizontal dashed lines represent theoretical predictions. Parameters and initial conditions: a–c, fa = 2.19, fd = 4.71,
θa = −1.42, θd = −0.92, τa = 4.66, τd = 2.17, ra (0) = (39.02, 40.17), rd (0) = (45.81, 34.50), va (0) = (−0.60, 2.56),
vd (0) = (−4.94, 2.59); d–f, fa = 0.95, fd = 1.16, θa = −2.55, θd = 1.13, τa = 10.66, τd = 1.75, ra (0) = (79.39, 41.78),
rd (0) = (82.90, 41.87), va (0) = (1.00, −4.82), vd (0) = (−0.41, −5.49).

                                                                                                                                                                                                   17

                                       0.00013 < 0.32                                                               0.32 < 0.63                                               0.63 < 1
               a                           (n = 2879)                                             b                   (n = 2878)                       c                       (n = 2879)
                                                                                           0.30                                                 0.30                                              0.30
defender's driving angle, d


                              /2                                                           0.25       /2                                        0.25       /2                                     0.25

                                                                                           0.20                                                 0.20                                              0.20
                              0                                                                       0                                                    0
                                                                                           0.15                                                 0.15                                              0.15

                                                                                           0.10                                                 0.10                                              0.10
                              /2                                                                      /2                                                   /2
                                                                                           0.05                                                 0.05                                              0.05

                                                                                           0.00                                                 0.00                                              0.00
                                        /2       0        /2                                                    /2        0         /2                                   /2        0        /2
                                             1 < 1.6                                                                 1.6 < 3.5                                           3.5 < 9e + 02
               d                             (n = 3151)                                           e                   (n = 3150)                       f                    (n = 3151)
                                                                                           0.30                                                 0.30                                              0.30
defender's driving angle, d




                              /2                                                           0.25       /2                                        0.25       /2                                     0.25

                                                                                           0.20                                                 0.20                                              0.20
                              0                                                                       0                                                    0
                                                                                           0.15                                                 0.15                                              0.15

                                                                                           0.10                                                 0.10                                              0.10
                              /2                                                                      /2                                                   /2
                                                                                           0.05                                                 0.05                                              0.05

                                                                                           0.00                                                 0.00                                              0.00
                                        /2       0        /2                                                    /2        0         /2                                   /2        0        /2
                                   attacker's driving angle, a                                             attacker's driving angle, a                              attacker's driving angle, a

 Appendix Figure 2. a–f, Joint distributions of angle pairs for the six data groups partitioned by µ. These panels
 correspond to those on the right side of Fig. 4. Color scale denotes joint probability density and is fixed across all panels.




                                                                                                                                               =1
                                                                                     0.8                                                     0.00013 < 0.32
                                                                                                                                             0.32 < 0.63
                                                                                                                                             0.63 < 1
                                                                                                                                             1 < 1.6
                                                               probability density




                                                                                     0.6
                                                                                                                                             1.6 < 3.5
                                                                                                                                             3.5 < 9e + 02
                                                                                     0.4



                                                                                     0.2



                                                                                     0.0
                                                                                           3           2        1             0          1       2              3
                                                                                                                        log10 ( )
 Appendix Figure 3. Probability distribution of log-rescaled µ. Data groups correspond to those used for kernel density
 estimation; colors match those in the right panels of Fig. 4. The symmetric case, µ = 1, is indicated by the black solid line.

                                                                                                                                                                                     18

                                                                                              Relative speed
                              a                  t = 0.1
                                                                                  b                 t = 0.5
                                                                                                                                     c                   t=
                                                                                                                        5                                                   7
defender's driving angle, d



                                  /2
                                                                     2.0          /2                                                     /2
                                                                                                                        4                                                   6
                                                                     1.5                                                                                                    5
                                                                                                                        3




                                                                         vd va




                                                                                                                        vd va




                                                                                                                                                                            vd va
                                  0                                                   0                                                  0                                  4
                                                                     1.0                                                2                                                   3
                                  /2                                              /2                                                     /2                                 2
                                                                     0.5                                                1
                                                                                                                                                                            1
                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                              d                   t=2
                                                                                  e                 t = 10
                                                                                                                                     f           theory (asymptotic)
                                                                     10
                                                                                                                        10                                                  10
defender's driving angle, d




                                                                     8
                                  /2                                              /2                                    8                /2                                 8
                                                                     6
                                                                                                                        6                                                   6
                                                                      vd va




                                                                                                                         vd va




                                                                                                                                                                             vd va
                                  0                                                   0                                                  0
                                                                     4                                                  4                                                   4
                                  /2                                              /2                                                     /2
                                                                     2                                                  2                                                   2

                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                                       attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a

                                                                                                   Distance
                              g                  t = 0.1
                                                                                  h                 t = 0.5
                                                                                                                                     i                   t=
                                                                     1.68                                                                                                   5
                                                                                                                        2.50
defender's driving angle, d




                                                                                                                        2.25                                                4
                                  /2                                 1.66         /2                                                     /2
                                                                                                                        2.00
                                                                                                                                                                            3
                                                                                                                        1.75
                                                                          rd ra




                                                                                                                             rd ra




                                                                                                                                                                            rd ra
                                  0                                  1.64             0                                                  0
                                                                                                                        1.50                                                2
                                  /2                                 1.62         /2                                    1.25             /2
                                                                                                                                                                            1
                                                                                                                        1.00
                                                                     1.60                                               0.75
                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                              j                   t=2
                                                                                  k                 t = 10
                                                                                                                                     l           theory (asymptotic)
                                                                                                                        70                                                  30000
                                                                     10
defender's driving angle, d




                                                                                                                        60                                                  25000
                                  /2                                              /2                                                     /2
                                                                     8                                                  50                                                  20000
                                                                                                                        40
                                                                      rd ra




                                                                                                                         rd ra




                                                                                                                                                                                    rd ra
                                  0                                  6                0                                                  0                                  15000
                                                                                                                        30
                                                                     4                                                                                                      10000
                                  /2                                              /2                                    20               /2
                                                                     2                                                  10                                                  5000

                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                                                                                                                                                                            0
                                       attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a


  Appendix Figure 4. Timeseries data of (a–e) relative speed and (g–k) attacker–defender distance across angle space,
  computed from ODE simulations. f,l, Corresponding asymptotic values. Unclassified cases are indicated by blank regions; see
  the caption of Fig. 3 for details. The optimal curve S is indicated by the white dashed line within the LC regime. White
  dotted lines serve as visual guides. The finite-time phase diagram converges to the asymptotic prediction as time progresses;
  however, its overall structure is already well captured by the asymptotic prediction as early as t ≈ τ , when the effects of
  initial conditions mostly disappear. This suggests that asymptotic behavior provides a reasonable approximation to a
  finite-time objective landscape. In panel l, values are shown only where theory predicts a unique limit cycle and no
  logarithmic outward spiral. Parameters and initial conditions: fa = 7.06, fd = 10.17, θa = 2.70, θd = 0.43, τa = 0.73,
  τd = 0.57, ra (0) = (42.71, 17.92), rd (0) = (44.24, 18.56), va (0) = (−4.51, −2.72), vd (0) = (−5.46, −1.56). These values were
  taken or estimated from a real one-on-one event in the dataset. See Supplementary Information Sec. S3 for more examples.

                                                                                                                                                                                    19

                                                                                               Relative speed
                              a                  t = 0.1
                                                                                  b                 t = 0.5
                                                                                                                                     c                   t=
                                                                     6                                                                                                      14
                                                                                                                        10
                                                                                                                                                                            12
defender's driving angle, d



                                  /2                                 5            /2                                    8                /2
                                                                                                                                                                            10
                                                                     4
                                                                                                                        6                                                   8




                                                                     vd va




                                                                                                                        vd va




                                                                                                                                                                            vd va
                                  0                                                   0                                                  0
                                                                     3                                                                                                      6
                                                                                                                        4
                                  /2                                 2            /2                                                     /2                                 4
                                                                                                                        2
                                                                                                                                                                            2
                                                                     1
                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                              d                   t=2
                                                                                  e                 t = 10
                                                                                                                                     f           theory (asymptotic)
                                                                     17.5                                               20                                                  20
                                                                     15.0
defender's driving angle, d




                                  /2                                              /2                                    15               /2                                 15
                                                                     12.5
                                                                     10.0
                                                                          vd va




                                                                                                                        vd va




                                                                                                                                                                            vd va
                                  0                                                   0                                 10               0                                  10
                                                                     7.5
                                  /2                                 5.0          /2                                    5                /2                                 5
                                                                     2.5

                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                                       attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a

                                                                                                   Distance
                              g                  t = 0.1
                                                                                  h                 t = 0.5
                                                                                                                                     i                   t=
                                                                                                                        30                                                  70
                                                                     18.5
defender's driving angle, d




                                                                                                                        25                                                  60
                                  /2                                              /2                                                     /2
                                                                     18.0                                                                                                   50
                                                                                                                        20
                                                                                                                                                                            40
                                                                          rd ra




                                                                                                                        rd ra




                                                                                                                                                                            rd ra
                                  0                                                   0                                 15               0
                                                                     17.5
                                                                                                                                                                            30
                                                                                                                        10
                                  /2                                 17.0         /2                                                     /2                                 20
                                                                                                                        5                                                   10
                                                                     16.5
                                           /2       0        /2                               /2       0        /2                                /2      0         /2
                              j                   t=2
                                                                                  k                 t = 10
                                                                                                                                     l           theory (asymptotic)
                                                                     200
                                                                                                                        1400                                                20000
defender's driving angle, d




                                  /2                                              /2                                    1200             /2
                                                                     150                                                                                                    15000
                                                                                                                        1000
                                                                         rd ra




                                                                                                                             rd ra




                                                                                                                        800                                                      rd ra
                                  0                                  100              0                                                  0
                                                                                                                                                                            10000
                                                                                                                        600
                                  /2                                 50           /2                                    400              /2                                 5000
                                                                                                                        200

                                           /2       0        /2                               /2       0        /2
                                                                                                                        0                         /2      0         /2
                                                                                                                                                                            0
                                       attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a


  Appendix Figure 5. Timeseries data of (a–e) relative speed and (g–k) attacker–defender distance across angle space,
  computed from ODE simulations. f,l, Corresponding asymptotic values. Plotting details are the same as in Appendix Fig. 4,
  with parameters and initial conditions taken from a different event. Parameters and initial conditions: fa = 2.29, fd = 1.23,
  θa = −0.71, θd = −1.41, τa = 4.46, τd = 8.24, ra (0) = (62.98, 36.18), rd (0) = (82.59, 30.16), va (0) = (−0.75, 1.85),
  vd (0) = (−4.43, 2.47). These values were taken or estimated from a real one-on-one event in the dataset. See Supplementary
  Information Sec. S3 for more examples.

                                                                                                                                20

                                                  99th percentile scale
     a               <1                     b               =1                      c              >1
                                                                                                                       1500
     /2                                      /2                                     /2
                                                                                                                       1000
      0                                      0                                       0
d




                                       d




                                                                               d




                                                                                                                             r0
                                                                                                                       500
     /2                                      /2                                     /2

               /2    0      /2                         /2   0      /2                         /2    0      /2
                                                                                                                       0
                      a                                      a                                       a
                                                  50th percentile scale
     d               <1                     e               =1                      f              >1
                                                                                                                       15
     /2                                      /2                                     /2
                                                                                                                       10
      0                                      0                                       0
d




                                       d




                                                                               d




                                                                                                                           r0
     /2                                      /2                                     /2                                 5

               /2    0      /2                         /2   0      /2                         /2    0      /2
                                                                                                                       0
                      a                                      a                                       a

Appendix Figure 6. a–c, Asymptotic attacker–defender distance r0 obtained from theoretical analysis. Values are shown
only where theory predicts a unique limit cycle (uniform circular motion) and no outward logarithmic spiral; regions outside
this regime are left blank. Color scale is capped at the 99th percentile of the data presented, as values near the boundaries of
the LC regime can be disproportionately large. The optimal curve S is indicated by the white dashed line within the LC
regime. White dotted lines are guides to the eye. d–f, Same as (a–c) but with the color scale capped at the 50th percentile.
These panels highlight the optimal curve S more clearly. Parameters: a, fa = 7, fd = 9, τa = 1.5, τd = 1.7; b, fa = 8, fd = 8,
τa = 1.6, τd = 1.6; c, fa = 9, fd = 7, τa = 1.7, τd = 1.5.

                                                                                                                              21




                                                           r₀                                                               ||v||
                                                                                                                               3.0
                                                                8
                                                                                                                               2.5

                                                                6                                                              2.0

                                                                                                                               1.5
                                                                4
                                                                                                                               1.0
                                                                2
                                                                                                                               0.5

                                                                0                                                              0.




Appendix Figure 7. Landscapes of objective functions near the optimal curve S. a, Asymptotic attacker–defender
distance. b, Asymptotic relative speed. Asymptotic distance exhibits smooth curvature near S, whereas asymptotic speed has
a sharp local structure, yielding stronger gradient signals near S for local optimization. Note that the zero level set γ = 0
yields S, where γ(θa , θd ) = −fd sin θd + fa sin θa . The normal distance from S to a nearby level set γ = c, denoted by ∆d, is
approximately given by ∆d ≈ |c|/∥∇γ∥; therefore, near S, it is proportional to the level value c provided ∥∇γ∥ ̸= 0, although
the proportionality coefficient may vary along S. Parameters: fa = 4, fd = 5, τa = 1.9, τd = 1.8. This regime (µ < 1)
corresponds to that of Fig. 3a.

                             Supplementary Information for
        A behavioral principle underlying attacker–defender interactions in soccer
                            Issei Yamazaki,1, ∗ Hirotaka Goto,1, 2, † Kojiro Otoguro,3 Hiraku
                               Nishimori,3 Masashi Shiraishi,3, 4 and Takuma Narizuka5, ‡
                                    1
                                        Graduate School of Advanced Mathematical Sciences,
                                         Meiji University, Nakano, Tokyo 164-8525, Japan
                 2
                   Department of Biology, University of Pennsylvania, Philadelphia, PA 19104, United States
                                  3
                                    Meiji Institute for Advanced Study of Mathematical Sciences,
                                         Meiji University, Nakano, Tokyo 164-8525, Japan
                             4
                               Graduate School of Information Sciences, Hiroshima City University,
                                 3-4-1 Ozukahigashi, Asaminami-ku, Hiroshima 731-3194, Japan
                      5
                        Faculty of Data Science, Rissho University, Kumagaya, Saitama 360-0194, Japan




                                                        CONTENTS

S1. Data Processing Methods and Numerical Implementation                                                      2
    S1.1. Preprocessing: identifying ball-possession and one-on-one events                                    2
    S1.2. Estimating player velocities                                                                        3
    S1.3. Estimating parameters                                                                               3
    S1.4. Numerical implementation                                                                            4
    S1.5. Python Implementation                                                                               4

S2. Empirical Data Analysis                                                                                   8
    S2.1. Estimated parameters and error distributions                                                        8
    S2.2. Influence of the goal                                                                               8

S3. Additional Supplementary Figures                                                                          12
    S3.1. Robustness of the geometric structure of modal angles                                               12
    S3.2. Finite-time objective landscapes                                                                    15

    References                                                                                                17




∗ Contributed equally with H.G.
† Contributed equally with I.Y.; corresponding author
‡ Corresponding author

                                                                                                                               2

              S1.    DATA PROCESSING METHODS AND NUMERICAL IMPLEMENTATION

                      S1.1.   Preprocessing: identifying ball-possession and one-on-one events

  We use player-tracking and event data from the Japan Professional Football League, provided by DataStadium Inc.
Tracking data provide two-dimensional positions of all players on the field, obtained from video recordings at 25 frames
per second (fps) and using optical tracking. Player positions were estimated automatically from the footage in a two-
dimensional coordinate system at centimeter resolution. The data were corrected manually by the company when
tracking failed, for example when players overlapped in the recordings. Event data includes action types (Table S1),
associated player IDs, and timestamps sampled at 30 fps. We first round the annotated timestamps in the event data
to discrete times sampled at 25 fps, so that both tracking and event data align in time. Subsequently, by limiting
our analysis to the sequences of two consecutive actions listed in Table S1, we identify ball-possession events. A ball-
possession event refers to the continuous time interval during which a player remains in possession of the ball (also
defined in the main text). Table S1 provides additional methodological details on the identification of ball-possession
events. In addition, events with missing data are excluded; positional data must be complete throughout each event,
and sufficient positional data beyond the event duration must also be available for estimating player velocities at the
event onset using the method described in Sec. S1.2.
  To isolate one-on-one dribbling events among ball-possession events, we impose five additional conditions (also
described in Methods), independently of order. Specifically:

   1. The event duration exceeds 0.5 s.

   2. The attacker and defender both have net displacements exceeding 5 m between the start and end of the event.

   3. The attacker is not a goalkeeper.

   4. The angle between r = rd − ra and the vector from the attacker’s position to the opponent’s goal is less than
      60◦ at the start of the event.

   5. The nearest opposing player remains unchanged throughout the event.

These criteria are motivated as follows: interactions between the attacker and defender should occur over sufficiently
large temporal and spatial scales so that trajectory fitting is feasible and meaningful (Conditions 1 and 2). Goalkeepers
may behave differently and therefore are not included in our analysis (Condition 3). The defender lies approximately
between the attacker and the defender’s own goal at the start of the event, so that the event reflects a direct attacker–
defender interaction (Condition 4). We restrict our analysis to one-on-one interactions between nearest opposing
players with fixed identities throughout the event (Condition 5). Note that a net displacement is different from the
distance traveled by a player (see Condition 2). We use smoothed positional data to identify one-on-one events (see
S1.2). For readers interested in additional details, Tables S3 and S4 provide a detailed breakdown of ball-possession
and one-on-one events based on the sequence of two consecutive recorded actions.


Start event   Description                                              End event     Description

trap          Bringing the ball under control upon receiving it        home pass     Pass by a player on the home team
dribble       Moving the ball while maintaining possession             away pass     Pass by a player on the away team
tackle        Attempting to dispossess an opposing player              cross         Cross
block         Blocking an opponent’s pass or shot                      through       Through ball
intercept     Intercepting an opponent’s pass                          shoot         Shot (an attempt to score a goal)
                                                                       clear         Removing the ball from an area of danger

TABLE S1. Taxonomy of action types used to identify ball-possession events. The short descriptions are provided by the
authors, as they are not included in the dataset. Any sequential combinations of the action types listed (start and end events)
define the continuous time intervals corresponding to ball-possession events. The dataset also includes other action types,
including additional on-ball actions (e.g., shots), ball-out-of-play events (e.g., throw-ins), and offenses or stoppages during
ball-in-play periods (e.g., offsides). However, because these events are not relevant to the present study, an exhaustive list of
action types is not presented here. When several actions occur simultaneously, they are ordered according to the sequence
recorded in the dataset.

                                                                                                                                        3

                                              S1.2.   Estimating player velocities

  We now estimate player velocities from the tracking data in one-on-one events, following a previous study [1]. First,
we smooth the positional data by applying the Savitzky–Golay (SG) filter to each coordinate independently. We use
a polynomial of order 2 and a 21-point window, yielding the smoothed positional data (x̂, ŷ). We fit a cubic spline
to each coordinate of (x̂, ŷ), obtaining continuous position functions. We differentiate them with respect to time
and evaluate them at discrete times tn , obtaining (vx (tn ), vy (tn )). We apply the SG filter again to (vx (tn ), vy (tn )),
using the same polynomial order and window size. We finally obtain the smoothed velocities (v̂x (tn ), v̂y (tn )). In our
study, only the player velocity at the event onset, vp (0), is required to fit the model to empirical trajectories. This
nonetheless requires positional data extending beyond event duration, tying back to the earlier discussion of events
with missing data in Sec. S1.1.


                                                 S1.3.   Estimating parameters

  Next, we fit our model to each empirical event (see the main text for the full description of the model). Let

                          Aa := fa cos θa ,     Ba := fa sin θa ,     Ad := fd cos θd ,   Bd := fd sin θd .                       (S1)

The model then becomes
                                                 va
                                         v̇a = −    + Aa e1 (ra , rd ) + Ba e2 (ra , rd ),                                       (S2a)
                                                 τa
                                                 vd
                                         v̇d = −    − Ad e1 (ra , rd ) + Bd e2 (ra , rd ).                                      (S2b)
                                                 τd

In addition, we restrict model parameters to the ranges

                                                   0.2 ≤ τp ,   0 ≤ fp τp ≤ 10.2.                                                 (S3)

The first condition ensures that the relaxation rates 1/τp remain bounded. The second condition sets an upper bound
on the steady-state speed [1]. We reparameterized χp := (τp , fp , θp ) as ξp := (τp , Ap , Bp ) to avoid singular behavior
near the origin in a polar representation. The inverse transformation is given by
                                                      (                   q
                               q                        0                   A2p + Bp2 < 10−12 ,
                          fp = A2p + Bp2 ,       θp =                                                                  (S4)
                                                        Arg(Ap + iBp ) otherwise.

  We fit the model trajectory, rp (tn ), to the empirical trajectory, r̃p (tn ), while fixing the trajectory of the opposing
player q ̸= p to its empirical counterpart, namely, rq (tn ) ≡ r̃q (tn ) for n ∈ {0, 1, . . . , T − 1}, where T denotes the
number of frames in the event. For each player p ∈ {a, d} in a given one-on-one event, we estimate parameter values
by solving the following optimization problem:

                                       minimize ϵp ({rp (tn ; ξp ), r̃q (tn )}n=0,...,T −1 ) ,                                    (S5)
                                          ξp ∈Ξ


where
                                                                                q
                              Ξ := {(τp , Ap , Bp ) ∈ R3 | 0.2 ≤ τp , 0 ≤ τp     A2p + Bp2 ≤ 10.2}.                               (S6)



                                              Preprocessing
  Preprocessing tracking data                 event data                      Model fitting                   Thresholding
  • smooth positional data                    • adjust frame rate             • optimize parameters           • max(ϵ∗a , ϵ∗d ) < 0.1
  • estimate velocities                       • no missing data
                                              • isolate one-on-ones


FIG. S1. Overview of preprocessing, parameter estimation, and event selection. Only selected events are included in the
empirical analysis.

                                                                                                                          4


          Filtering step                    Events                                                 Events retained

Action sequences listed in Table S1         Ball-possession events                                     175,018
One-on-one filters (Conditions 1–5)         One-on-one events                                           19,231
   Error thresholding (Eq. S7)              One-on-one events satisfying max(ϵ∗a , ϵ∗d ) < 0.1          18,088

TABLE S2. Number and fraction of remaining events after each filtering step. We retained approximately 94% of the one-on-
one events after applying the error threshold (18,088/19,231 ≈ 0.94).


The error function ϵp measures the mean normalized distance between model and empirical trajectories; its precise
definition is given in the main text. The parameter estimates are given by ξp∗ := argmin ξp ∈Ξ ϵp (ξp ). Equivalently, we
obtain χ∗p via the transformation defined in Eq. S4. Let ϵ∗p = minξp ∈Ξ ϵp denote the attained minimum. We retain
events in which the discrepancy between model and empirical trajectories is below a threshold for both players—that
is, those satisfying
                                                     max(ϵ∗a , ϵ∗d ) < 0.1.                                            (S7)
  The filtering process is summarized in Fig. S1. The number of retained samples after each filtering is reported in
Table S2.


                                          S1.4.     Numerical implementation

   Here we describe the numerical implementation of the methods presented in previous sections. We solve the equation
of motion (Eq. S2) using an adaptive Runge–Kutta 4(5) method (RK45) implemented in SciPy’s solve ivp solver
to obtain model trajectories. Note that LSODA is used for obtaining phase diagrams to maintain robustness against
potential stiffness. The opposing player’s empirical trajectory (the smoothed data (x̂, ŷ) obtained in Sec. S1.2) is
interpolated linearly. To avoid numerical instability, we use e1,ε (ra , rd ) instead of e1 (ra , rd ), defined by
                                                              r
                                                                     ∥r∥ ≥ ε,
                                                               ∥r∥
                                                             
                                          e1,ε (ra , rd ) :=                                                       (S8)
                                                             r
                                                             
                                                                      ∥r∥ < ε,
                                                               ε
where r = rd − ra , approximating the unit vector e1 when relative position, r, falls within the ε-ball (ε = 10−9
in our simulations). Likewise, we replace e2 (ra , rd ) by e2,ε (r), obtained by rotating e1,ε (r) 90◦ clockwise. Initial
conditions are given by empirical data for both players, i.e., rp (0) = r̃p (0) and vp (0) = ṽp (0). We implement
the optimization defined in Eq. S5 using the minimize function in the scipy.optimize package. To minimize the
multivariate objective function ϵp , we choose the COBYLA method, which implements the Constrained Optimization
BY Linear Approximation (COBYLA) algorithm [2].
  To improve robustness against local minima, we sample 500 initial guesses {ξp,1 , . . . , ξp,500 } from a constrained
parameter space
                                                                        q
                            Ξinit := {ξp ∈ R3 | 0.2 ≤ τp ≤ 300, 0 ≤ τp A2p + Bp2 ≤ 10.2},                           (S9)

using Latin hypercube sampling (LHS); see Sec. S1.5 for more details on the sampling method and implementation in
Python. The sampling space Ξinit is illustrated in Figure S2a. LHS is a stratified sampling method that provides more
uniform coverage of a given parameter space with fewer samples than traditional methods such as random sampling.
                                                                                       ∗             ∗
Starting from these initial guesses, COBYLA yields corresponding local minimizers {ξp,1   , . . . , ξp,500 }. We then select
                                                                        ∗     ∗            ∗                            ∗
the minimizer with the smallest objective value among them. That is, ξp = ξp,i∗ , where i = argmin i=1,...,500 ϵp (ξp,i   ).
Optimization is terminated according to convergence and stopping criteria, including the prescribed final accuracy
and the maximum number of iterations. Optimization runs for which COBYLA does not report successful convergence
are discarded.


                                            S1.5.    Python Implementation

  The COBYLA method implemented in the Python package allows only a single optimization parameter, rhobeg,
to control reasonable initial changes to the variables. Due to differences in scale across parameters and to minimize

                                                                                                                            5

potential numerical issues associated with nonlinear constraints, we introduce

                                                  Up := Ap τp ,     Wp := Bp τp ,                                       (S10)

and rescale the parameters by
                                              τp − τmin                  Up                Wp
                                    τp′ :=               ,     Up′ :=        ,   Wp′ :=        ,                        (S11)
                                             τmax − τmin                αmax              αmax
so that the sampling space for LHS is given by

                                             0 ≤ τp′ ≤ 1,     0 ≤ (Up′ )2 + (Wp′ )2 ≤ 1,                                (S12)

which we denote by Ξ′init , and we set τmin = 0.2, τmax = 300, and αmax = 10.2. Furthermore, to search the vast
range of τp ∈ [0.2, 300] efficiently, we optimize γp′ := ln τp′ . To avoid divergence, we introduce τmin
                                                                                                     init
                                                                                                          = τmin + δ, where
      −6
δ = 10 , so that the sampling space for LHS becomes
                                      init
                                     τmin  − τmin
                                                  ≤ τp′ ≤ 1,        0 ≤ (Up′ )2 + (Wp′ )2 ≤ 1.                          (S13)
                                     τmax − τmin
We note that the constraints for optimization are given by

                                               γp′ ≤ 0,     0 ≤ (Up′ )2 + (Wp′ )2 ≤ 1.                                  (S14)

To summarize, we reparameterize (Ap , Bp , τp ) as (Up′ , Wp′ , τp′ ) upon initialization to eliminate the nonlinear parameter
constraints and optimize (Up′ , Wp′ , γp′ ) for search efficiency.
  Finally, we describe how the 500 initial guesses are sampled from the constrained parameter space Ξinit . We first
generate 500 values of τp in [τmin , τmax ]. To do so, we generate 500 samples of vp ∈ [0, 1] using LHS (implemented
using lhs in pyDOE), randomly shuffle the samples, and transform them via τp = (τmax − τmin )vp + τmin . Subsequently,
we sample (Ap , Bp ) from a τp -dependent disk {(Ap , Bp ) ∈ R2 | A2p + Bp2 ≤ (αmax /τp )2 }. To do so, we generate 500
samples each of up , wp ∈ [0, 1] using LHS, randomly shuffle the two sample sets independently, and transform them
                √
via fp = αmax up /τp and θp = 2πwp , thereby ensuring uniform sampling over the disk. Finally, we transform (fp , θp )
to (Ap , Bp ) via Eq. S1. This stratified sampling method is summarized in Figs. S2b–d.

                                                                                                                                       6


                                                                End event
                                                                                                                           Total
                            home pass       away pass         cross          through         shoot          clear

                trap      78705 (44.97%) 76907 (43.94%) 4175 (2.39%) 5446 (3.11%) 2223 (1.27%) 511 (0.29%) 167967 (95.97%)
Start event




              dribble      168 (0.10%)     149 (0.09%)     2016 (1.15%)    247 (0.14%)    879 (0.50%)     1 (0.00%)    3460 (1.98%)
               tackle      908 (0.52%)     871 (0.50%)      44 (0.03%)     79 (0.05%)     31 (0.02%)     105 (0.06%)   2038 (1.16%)
               block       410 (0.23%)     384 (0.22%)      24 (0.01%)     35 (0.02%)     23 (0.01%)     112 (0.06%)    988 (0.56%)
              intercept    237 (0.14%)     251 (0.14%)      16 (0.01%)     43 (0.02%)     14 (0.01%)      4 (0.00%)     565 (0.32%)

              Total       80428 (45.95%) 78562 (44.89%) 6275 (3.59%) 5850 (3.34%) 3170 (1.81%) 733 (0.42%)             175018 (100%)

TABLE S3. Breakdown of ball-possession events, identified based on the pairs of actions listed in Table S1. Entries show
the number of events, with percentages relative to the total number of ball-possession events (N = 175,018) in parentheses.
Percentages are rounded to two decimal places.




                                                                 End event
                                                                                                                           Total
                             home pass      away pass          cross          through         shoot          clear

                 trap      8361 (43.48%)   7983 (41.51%)    670 (3.48%)     526 (2.74%)    140 (0.73%)    79 (0.41%)   17759 (92.35%)
Start event




               dribble      33 (0.17%)      27 (0.14%)      933 (4.85%)      54 (0.28%)    191 (0.99%)      0 (0%)      1238 (6.44%)
                tackle      65 (0.34%)      42 (0.22%)       6 (0.03%)       11 (0.06%)     2 (0.01%)     12 (0.06%)    138 (0.72%)
                block       36 (0.19%)      32 (0.17%)       4 (0.02%)       5 (0.03%)      4 (0.02%)     5 (0.03%)      86 (0.45%)
              intercept      3 (0.02%)       6 (0.03%)        0 (0%)         1 (0.01%)       0 (0%)         0 (0%)       10 (0.05%)

              Total        8498 (44.19%)   8090 (42.07%)    1613 (8.39%)    597 (3.10%)    337 (1.75%)    96 (0.50%)    19231 (100%)

TABLE S4. Breakdown of one-on-one events, obtained by applying the five conditions introduced in Sec. S1.1 to the ball-
possession events listed in Table S3. Entries show the number of events, with percentages relative to the total number of
one-on-one events (N = 19,231) in parentheses. Percentages are rounded to two decimal places. The error threshold is not
applied.

                                                                                                                               7


  a                                                              b




  c                                                   d
      10.0                                                3.0
       7.5
                                                          2.5
       5.0
       2.5                                                2.0
       0.0
   Bp




                                                      τp




                                                          1.5
       -2.5
       -5.0                                               1.0
       -7.5
                                                          0.5
      -10.0
              -10    -5       0         5       10                   -40        -20          0         20          40
                              Ap                                                             Ap


FIG. S2. a, The parameter space Ξinit , in which 500 initial samples of (Ap , Bp , τp ) are generated (Sec. S1.5). The spatial
partitioning is much coarser than in the actual implementation for illustrative purposes (ten divisions for each parameter). b–d,
Schematic illustration of the sampling method. For illustration purposes, the upper bound of τp is substantially lowered, and
the radial and angular partitioning used for LHS is much coarser than in the actual implementation (τmin = 0.2, τmax = 3.198,
and five samples). The partitioning along the τp -axis is shown using the same spacing rule as in the actual implementation.
Across all panels, red and black lines denote the radial, angular, and τp -axis partitions used in LHS. The initial parameter
sets are sampled from the partitioned strata such that every partition interval along each coordinate is sampled exactly once
when projected onto that coordinate. The sets of parameters sampled from colored subdivisions in (b) are indicated by black
diamonds. c, Cross-sectional view of the partitioning at τp = 1. d, Cross-sectional view of the partitioning at Bp = 0.

                                                                                                                       8

                                       S2.   EMPIRICAL DATA ANALYSIS

                               S2.1.   Estimated parameters and error distributions

  Figure S3 shows the distributions of estimated and fitted parameters for the filtered 18,088 events (the error
threshold applied), whereas Fig. S4 shows the joint distributions of attacker and defender parameter values. Figure S3f
indicates that the attacker’s trajectory error tends to exceed that of the defender. We speculate that this is because
the attacker carries the ball; the model does not account for ball control, which could plausibly introduce additional
variability in the attacker trajectory relative to model predictions.
  Figure S5 shows the distributions of event-related statistics, including ball-possession time, distance traveled by
the attacker, and attacker–defender distance and relative speed at event onset and end. Table S5 summarizes these
data reporting their means, standard deviations, medians, and ranges. Both attacker–defender distance and relative
speed are typically smaller at the end than at the start of an event (Table S5). This suggests that the defender tends
to reduce distance to the attacker and relative speed over the course of a dribbling event. While relative-speed and
distance are defined as objectives for minimization over an action set, the observed trend may reflect an intrinsic
defensive tendency toward minimizing these quantities over both time and actions.


                                             S2.2.   Influence of the goal

   Our model does not explicitly account for the position of the goal. However, the angular constraint imposed during
preprocessing (Condition 4) implicitly constrains the geometric configuration of the attacker, defender, and the goal.
Our analysis is therefore restricted to the cases where the defender is initially positioned roughly between their own
goal and the attacker. In addition, the attacker–goal distance is approximately 7–14 times larger than the attacker–
defender distance (Table S5), implying that the goal is not a dominant factor affecting player motion in the dataset.
Figure S6 illustrates the joint distribution of attacker and defender angles as a function of attacker–goal distance at
event outset. The empirical patterns are broadly consistent across panels, as well as with those reported in the main
text. Near the goal [Fig. S6d], however, the distribution becomes more diffuse and spreads along S2 (the anti-diagonal
lines; see the main text for details). In other words, player motion is affected noticeably by the goal when they are
close to it. Case in point: defenders appear to favor the conservative strategy S2 more strongly than in the other
panels, perhaps to play more cautiously. The slight increase in the joint density around (θa , θd ) ≈ (0, ±π) in Fig. S6d
also suggests that an attacker near the goal tends to accelerate toward the defender, as scoring probability is high
and the risk of a counterattack is low; on the other hand, the defender has little choice but to retreat because of the
increased defensive risk.

                                                                                                                                                                                                                                                                                                                                       9

                                                                                                                                                     attacker                   defender

          a                                                                                                                  b                                                                                                          c
                                                                                                                                   0.8
          0.175                                                     10
                                                                         1

                                                                         2                                                         0.7                                          10
                                                                                                                                                                                     2                                                       0.30
          0.150                                                     10
                                                                    10
                                                                         3
                                                                                                                                   0.6                                          10
                                                                                                                                                                                     4
                                                                                                                                                                                                                                             0.25
          0.125
                                                                              0          25                50                      0.5                                                        0            200                               0.20
density




                                                                                                                         density




                                                                                                                                                                                                                                   density
          0.100
                                                                                                                                   0.4
                                                                                                                                                                                                                                             0.15
          0.075                                                                                                                    0.3
          0.050                                                                                                                                                                                                                              0.10
                                                                                                                                   0.2
          0.025                                                                                                                    0.1                                                                                                       0.05
          0.000                                                                                                                    0.0                                                                                                       0.00
                         0         10            20                 30             40             50                                       0             5               10                       15                20                                                /2           0                    /2
                                                          fa , fd                                                                                                        a, d                                                                                                     a, d
          d                                                                                                                  e                                                                                                          f
                                                                                                                                                                                     1
           0.25                                                     10
                                                                         1                                                        0.16                                          10                                                                                                                                   unfiltered
                                                                                                                                                                                     2                                                         25                                            20
                                                                    10
                                                                         2
                                                                                                                                  0.14                                          10
                                                                                                                                                                                     3                                                                                                       10
           0.20                                                     10
                                                                         3
                                                                                                                                  0.12                                          10                                                             20
                                                                                                                                                                                                                                                                                              0
                                                                              50             0               50                   0.10                                                            25   0         25                                                                               0.0          0.1        0.2
 density




                                                                                                                        density




                                                                                                                                                                                                                                     density
           0.15                                                                                                                                                                                                                                15
                                                                                                                                  0.08
           0.10                                                                                                                   0.06                                                                                                         10
                                                                                                                                  0.04
           0.05                                                                                                                                                                                                                                   5
                                                                                                                                  0.02
           0.00                                                                                                                   0.00                                                                                                            0
                             40            20               0                 20                 40                                        40            20               0                       20                  40                              0.00    0.02         0.04            0.06         0.08            0.10
                                                      Aa , Ad                                                                                                       Ba , Bd                                                                                                       a, d


FIG. S3. Probability densities of (a–c) estimated parameters, (d,e) fitted coefficients, and (f ) resulting errors. Insets in
all panels but (f ) are shown on a semi-logarithmic scale. The inset in (f ) shows the distribution of errors from all unfiltered
one-on-one events (19,231 events) before applying the error threshold; the vertical black dashed line indicates the threshold
value (0.1), which applies jointly to ϵa and ϵd . The horizontal axis in the main panel of (b) is truncated at τp = 20 due to
its vast scale. Non-periodic linear angular distributions are shown in (c); periodic circular representations appear in the main
text. Data from 18,088 events (filtered one-on-ones).




    a           2                                                                                      2
                                                                                                                           b                                                                                                           c
           10                                                                                     10                                                                                                                                              1
                                                                                                                                                                                                                                             10
                                                                                                                                       2
                1                                                                                                                 10
           10
                                                                                                       counts per bin




                                                                                                                                                                                                                  counts per bin




                                                                                                                                                                                                                                                                                                                             counts per bin
                                                                                                                                                                                                                  1                               2
                                                                                                                                                                                                            10                               10
                0                                                                                                                      1
           10                                                                                          1                          10                                                                                                                                                                                    10
                                                                                                                                                                                                                                                                                                                             1
                                                                                                  10
                                                                                                                                                                                                                                    d
                                                                                                                          d
fd




               1
          10                                                                                                                           0                                                                                                     10
                                                                                                                                                                                                                                                  3
                                                                                                                                  10

               2
          10
                                                                                                       0                                                                                                          0                                                                                                          0
                         2             1              0                   1                  2    10                                                 0               1                    2                 10                                                    3                    2                     1          10
                    10            10             10                  10                 10                                                      10              10                   10                                                                      10                 10                      10
                                                fa                                                                                                              a                                                                                                           a


FIG. S4. a–c, Two-dimensional histograms of the estimated parameters shown in Fig. S3, representing the joint distributions
of attacker and defender parameter values for (a) driving-force magnitude fp , (b) relaxation time τp , and (c) trajectory error
ϵp . Shared logarithmic bins are used on both axes; color indicates counts per bin on a logarithmic scale. Dashed diagonal lines
denote equality between attacker and defender parameter values. Dotted lines indicate imposed or intrinsic parameter bounds:
(a) fp ≤ 51, (b) 0.2 ≤ τp , and (c) ϵp < 0.1. Data from 18,088 events.

                                                                                                                                                                                                                                                                                                            10

      a                                                                              b                                                                                        c                                                                   d
                                                                                         0.16                                                                                   0.08                                1
                                                                                                                            10
                                                                                                                                 1                                                                             10                                                                            1
                                               1                                                                                                                                                                                                    0.25                                10
           0.5                            10                                             0.14                                                                                   0.07                                                                                                         2
                                          10
                                               2
                                                                                                                                                                                                                    3
                                                                                                                                                                                                                                                                                        10
                                                                                         0.12                               10
                                                                                                                                 3                                              0.06                           10                                                                            3
                                               3                                                                                                                                                                                                    0.20                                10
           0.4                            10
                                                   0       10                            0.10                                        0            50                            0.05                                     0    20                                                                 0     20
 density




                                                                               density




                                                                                                                                                                      density




                                                                                                                                                                                                                                          density
           0.3                                                                                                                                                                  0.04                                                                0.15
                                                                                         0.08
                                                                                         0.06                                                                                   0.03                                                                0.10
           0.2
                                                                                         0.04                                                                                   0.02
           0.1                                                                                                                                                                                                                                      0.05
                                                                                         0.02                                                                                   0.01
           0.0                                                                           0.00                                                                                   0.00                                                                0.00
                 0               5            10            15                                  0             20       40                  60               80                              0         10            20          30                             0        5     10   15            20   25    30
                            ball-possession time (s)                                                         dribbling distance (m)                                                    attacker defender distance at start (m)                             attacker defender distance at end (m)
      e                                                                              f                                                                                        g                                                                   h
                                          10
                                               1                                         0.35                                    1                                           0.0175                                                              0.0175
          0.25                                                                                                              10
                                               2
                                          10                                             0.30                               10
                                                                                                                                 2
                                                                                                                                                                             0.0150                                                              0.0150
                                               3
          0.20                            10                                                                                10
                                                                                                                                 3
                                                                                         0.25                                                                                0.0125                                                              0.0125
                                                   0             10                                                                    0               10
density




                                                                               density




                                                                                                                                                                   density




                                                                                                                                                                                                                                       density
          0.15                                                                           0.20                                                                                0.0100                                                              0.0100
                                                                                         0.15                                                                                0.0075                                                              0.0075
          0.10
                                                                                         0.10                                                                                0.0050                                                              0.0050
          0.05
                                                                                         0.05                                                                                0.0025                                                              0.0025
          0.00                                                                           0.00                                                                                0.0000                                                              0.0000
                     0       2       4    6            8   10         12                            0.0       2.5    5.0         7.5            10.0        12.5                        0       20    40     60          80   100                          0       20        40    60            80   100   120
                         relative speed at start (m s 1 )                                                 relative speed at end (m s 1 )                                                    attacker goal distance at start (m)                                attacker goal distance at end (m)


FIG. S5. Probability densities of event-level statistics. a, ball-possession time; b, dribbling distance (distance traveled by the
attacker over the course of an event; equivalent to the denominator of the error function ϵ); c, d, attacker–defender distance
at the start and end of the event; e, f, relative speed at the start and end of the event; g, h, distance between attacker and
the opponent’s goal at the start and end of the event. Insets are shown on a semi-logarithmic scale. Data from 18,088 events.




TABLE S5. Summary of event-level statistics, reported as mean ± standard deviation, median, and ranges, rounded to two
decimal places. Data from 18,088 events.

Quantity                                                                                                                                                                               Mean ± SD                                Median                                      Min                       Max

Ball-possession time (s)                                                                                                                                                               2.85 ± 1.40                                   2.52                                   0.76                      15.96
Dribbling distance (distance traveled by the attacker) (m)                                                                                                                             11.09 ± 6.14                                  9.11                                   5.01                      77.02
Attacker–defender distance at start (m)                                                                                                                                                8.76 ± 4.99                                   8.40                                   0.08                      31.09
Attacker–defender distance at end (m)                                                                                                                                                  4.11 ± 3.20                                   3.01                                   0.13                      27.98
                                                                  −1
Relative speed at start (m s                                               )                                                                                                           3.17 ± 1.61                                   3.02                                   0.01                      11.03
                                                                −1
Relative speed at end (m s                                            )                                                                                                                2.21 ± 1.39                                   1.95                                   0.01                      11.66
Attacker–goal distance at start (m)                                                                                                                                                59.30 ± 20.22                                    59.26                                   6.58                      108.80
Attacker–goal distance at end (m)                                                                                                                                                  55.88 ± 21.03                                    56.00                                   8.24                      110.34

                                                                                                                                                                                                                11

 a        dag > 75.0 (n = 4522)                      b        59.2 < dag < 75.0 (n = 4522)                      c        42.4 < dag < 59.2 (n = 4522)                      d        dag < 42.4 (n = 4522)
                                  0.35                                                       0.35                                                       0.35                                                0.35
                                  0.30                                                       0.30                                                       0.30                                                0.30
     /2                                                  /2                                                         /2                                                         /2
                                  0.25                                                       0.25                                                       0.25                                                0.25




                                     prob. density




                                                                                                prob. density




                                                                                                                                                           prob. density




                                                                                                                                                                                                               prob. density
                                  0.20                                                       0.20                                                       0.20                                                0.20
     0                                                   0                                                          0                                                          0
d




                                                     d




                                                                                                                d




                                                                                                                                                                           d
                                  0.15                                                       0.15                                                       0.15                                                0.15

     /2                           0.10                   /2                                  0.10                   /2                                  0.10                   /2                           0.10
                                  0.05                                                       0.05                                                       0.05                                                0.05
                                  0.00                                                       0.00                                                       0.00                                                0.00
            /2      0        /2                                    /2      0        /2                                        /2      0        /2                                     /2      0        /2
                    a                                                       a                                                          a                                                      a



FIG. S6. a–d, Joint distributions of attacker and defender driving angles for different attacker–goal distance ranges. Events
were partitioned into four groups of approximately equal size according to the distance between the attacker and the opponent
goal at the start of the event, denoted by dga .

                                                                                                                                                                                       12

                                                      S3.      ADDITIONAL SUPPLEMENTARY FIGURES



                                                 S3.1.    Robustness of the geometric structure of modal angles



  Here we provide supplementary figures showing that the geometric structure of local angular peaks identified in
the main text is robust across a wide range of smoothing factors κ ∈ [2, 10] used for kernel density estimation (see
Figs. S7–S14). All plotting details are the same as in Fig. 4 of the main text.




               a                                                                             b       0.00013 < µ 0.32
                                                                                                         (n = 2879)        c       0.32 < µ 0.63
                                                                                                                                     (n = 2878)          d           0.63 < µ 1
                                                                                                                                                                      (n = 2879)


                                                                           >1                    2                             2                             2


                                                                                   <1            0                             0                             0

                                                                                            d




                                                                                                                           d




                                                                                                                                                         d
                                         2
           defender's driving angle, d




                                                                                                2                              2                             2



                                                                                                      2       0        2           2       0         2           2       0         2

                                         0                                                                     a                            a                             a
                                                                                             e            1 < µ 1.6
                                                                                                          (n = 3151)       f           1.6 < µ 3.5
                                                                                                                                        (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                                    (n = 3151)


                                                                                                 2                             2                             2
                                         2                             0.00013 < µ < 0.32
                                                                                                 0                             0                             0
                                                                                            d




                                                                                                                           d




                                                                                                                                                         d
                                                                       0.32 < µ < 0.63
                                                                       0.63 < µ < 1
                                                                       1 < µ < 1.6              2                              2                             2
                                                                       1.6 < µ < 3.5
                                                                       3.5 < µ < 9e+02
                                                          0                                           2       0        2           2       0         2           2       0         2
                                             2                         2
                                             attacker's driving angle, a                                       a                            a                             a



                                                                                            FIG. S7. κ = 2.




               a                                                                             b       0.00013 < µ 0.32
                                                                                                         (n = 2879)        c       0.32 < µ 0.63
                                                                                                                                     (n = 2878)          d           0.63 < µ 1
                                                                                                                                                                      (n = 2879)


                                                                           >1                    2                             2                             2


                                                                                   <1            0                             0                             0
                                                                                            d




                                                                                                                           d




                                                                                                                                                         d




                                         2
           defender's driving angle, d




                                                                                                2                              2                             2



                                                                                                      2       0        2           2       0         2           2       0         2

                                         0                                                                     a                            a                             a
                                                                                             e            1 < µ 1.6
                                                                                                          (n = 3151)       f           1.6 < µ 3.5
                                                                                                                                        (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                                    (n = 3151)


                                                                                                 2                             2                             2
                                         2                             0.00013 < µ < 0.32
                                                                                                 0                             0                             0
                                                                                            d




                                                                                                                           d




                                                                                                                                                         d




                                                                       0.32 < µ < 0.63
                                                                       0.63 < µ < 1
                                                                       1 < µ < 1.6              2                              2                             2
                                                                       1.6 < µ < 3.5
                                                                       3.5 < µ < 9e+02
                                                          0                                           2       0        2           2       0         2           2       0         2
                                             2                         2
                                             attacker's driving angle, a                                       a                            a                             a



                                                                                            FIG. S8. κ = 3.

                                                                                                                                                                            13

    a                                                                             b       0.00013 < µ 0.32
                                                                                              (n = 2879)        c       0.32 < µ 0.63
                                                                                                                          (n = 2878)          d           0.63 < µ 1
                                                                                                                                                           (n = 2879)


                                                                >1                    2                             2                             2


                                                                        <1            0                             0                             0




                                                                                 d




                                                                                                                d




                                                                                                                                              d
                              2

defender's driving angle, d                                                          2                              2                             2



                                                                                           2       0        2           2       0         2           2       0         2

                              0                                                                     a                            a                             a
                                                                                  e            1 < µ 1.6
                                                                                               (n = 3151)       f           1.6 < µ 3.5
                                                                                                                             (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                         (n = 3151)


                                                                                      2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                      0                             0                             0




                                                                                 d




                                                                                                                d




                                                                                                                                              d
                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                              2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                           2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                       a                            a                             a



                                                                                 FIG. S9. κ = 5.



    a                                                                             b       0.00013 < µ 0.32
                                                                                              (n = 2879)        c       0.32 < µ 0.63
                                                                                                                          (n = 2878)          d           0.63 < µ 1
                                                                                                                                                           (n = 2879)


                                                                >1                    2                             2                             2


                                                                        <1            0                             0                             0
                                                                                 d




                                                                                                                d




                                                                                                                                              d
                              2
defender's driving angle, d




                                                                                     2                              2                             2



                                                                                           2       0        2           2       0         2           2       0         2

                              0                                                                     a                            a                             a
                                                                                  e            1 < µ 1.6
                                                                                               (n = 3151)       f           1.6 < µ 3.5
                                                                                                                             (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                         (n = 3151)


                                                                                      2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                      0                             0                             0
                                                                                 d




                                                                                                                d




                                                                                                                                              d
                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                              2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                           2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                       a                            a                             a



                                                                                 FIG. S10. κ = 6.



    a                                                                             b       0.00013 < µ 0.32
                                                                                              (n = 2879)        c       0.32 < µ 0.63
                                                                                                                          (n = 2878)          d           0.63 < µ 1
                                                                                                                                                           (n = 2879)


                                                                >1                    2                             2                             2


                                                                        <1            0                             0                             0
                                                                                 d




                                                                                                                d




                                                                                                                                              d




                              2
defender's driving angle, d




                                                                                     2                              2                             2



                                                                                           2       0        2           2       0         2           2       0         2

                              0                                                                     a                            a                             a
                                                                                  e            1 < µ 1.6
                                                                                               (n = 3151)       f           1.6 < µ 3.5
                                                                                                                             (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                         (n = 3151)


                                                                                      2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                      0                             0                             0
                                                                                 d




                                                                                                                d




                                                                                                                                              d




                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                              2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                           2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                       a                            a                             a



                                                                                 FIG. S11. κ = 7.

                                                                                                                                                                             14

    a                                                                              b       0.00013 < µ 0.32
                                                                                               (n = 2879)        c       0.32 < µ 0.63
                                                                                                                           (n = 2878)          d           0.63 < µ 1
                                                                                                                                                            (n = 2879)


                                                                >1                     2                             2                             2


                                                                        <1             0                             0                             0




                                                                                 d




                                                                                                                 d




                                                                                                                                               d
                              2

defender's driving angle, d                                                          2                               2                             2



                                                                                            2       0        2           2       0         2           2       0         2

                              0                                                                      a                            a                             a
                                                                                   e            1 < µ 1.6
                                                                                                (n = 3151)       f           1.6 < µ 3.5
                                                                                                                              (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                          (n = 3151)


                                                                                       2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                       0                             0                             0




                                                                                 d




                                                                                                                 d




                                                                                                                                               d
                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                               2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                            2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                        a                            a                             a



                                                                                 FIG. S12. κ = 8.


    a                                                                              b       0.00013 < µ 0.32
                                                                                               (n = 2879)        c       0.32 < µ 0.63
                                                                                                                           (n = 2878)          d           0.63 < µ 1
                                                                                                                                                            (n = 2879)


                                                                >1                     2                             2                             2


                                                                        <1             0                             0                             0
                                                                                 d




                                                                                                                 d




                                                                                                                                               d
                              2
defender's driving angle, d




                                                                                     2                               2                             2



                                                                                            2       0        2           2       0         2           2       0         2

                              0                                                                      a                            a                             a
                                                                                   e            1 < µ 1.6
                                                                                                (n = 3151)       f           1.6 < µ 3.5
                                                                                                                              (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                          (n = 3151)


                                                                                       2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                       0                             0                             0
                                                                                 d




                                                                                                                 d




                                                                                                                                               d
                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                               2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                            2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                        a                            a                             a



                                                                                 FIG. S13. κ = 9.


    a                                                                              b       0.00013 < µ 0.32
                                                                                               (n = 2879)        c       0.32 < µ 0.63
                                                                                                                           (n = 2878)          d           0.63 < µ 1
                                                                                                                                                            (n = 2879)


                                                                >1                     2                             2                             2


                                                                        <1             0                             0                             0
                                                                                 d




                                                                                                                 d




                                                                                                                                               d




                              2
defender's driving angle, d




                                                                                     2                               2                             2



                                                                                            2       0        2           2       0         2           2       0         2

                              0                                                                      a                            a                             a
                                                                                   e            1 < µ 1.6
                                                                                                (n = 3151)       f           1.6 < µ 3.5
                                                                                                                              (n = 3150)       g       3.5 < µ 9e+02
                                                                                                                                                          (n = 3151)


                                                                                       2                             2                             2
                              2                             0.00013 < µ < 0.32
                                                                                       0                             0                             0
                                                                                 d




                                                                                                                 d




                                                                                                                                               d




                                                            0.32 < µ < 0.63
                                                            0.63 < µ < 1
                                                            1 < µ < 1.6              2                               2                             2
                                                            1.6 < µ < 3.5
                                                            3.5 < µ < 9e+02
                                               0                                            2       0        2           2       0         2           2       0         2
                                  2                         2
                                  attacker's driving angle, a                                        a                            a                             a



                                                                                 FIG. S14. κ = 10.

                                                                                                                                                                                                  15

                                                                                S3.2.        Finite-time objective landscapes



  We provide two additional examples of finite-time landscapes of relative speed and distance (Figs. S15 and S16).



                                                                                                     Relative speed
                                    a                  t = 0.1
                                                                                        b                 t = 0.5
                                                                                                                                           c                   t=
                                                                           3.5                                                8                                                   10
                                                                           3.0
      defender's driving angle, d




                                        /2                                              /2                                    6                /2                                 8
                                                                           2.5
                                                                           2.0                                                                                                    6
                                                                               vd va




                                                                                                                              vd va




                                                                                                                                                                                  vd va
                                        0                                                   0                                 4                0
                                                                           1.5                                                                                                    4
                                        /2                                 1.0          /2                                    2                /2
                                                                                                                                                                                  2
                                                                           0.5
                                                 /2       0        /2                               /2       0        /2                                /2      0         /2
                                    d                   t=2
                                                                                        e                 t = 10
                                                                                                                                           f           theory (asymptotic)
                                                                           12
                                                                                                                              12                                                  12
                                                                           10
      defender's driving angle, d




                                        /2                                              /2                                    10               /2                                 10
                                                                           8                                                  8                                                   8
                                                                            vd va




                                                                                                                               vd va




                                                                                                                                                                                  vd va
                                        0                                  6                0                                                  0
                                                                                                                              6                                                   6
                                                                           4                                                  4                                                   4
                                        /2                                              /2                                                     /2
                                                                           2                                                  2                                                   2

                                                 /2       0        /2                               /2       0        /2                                /2      0         /2
                                             attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a

                                                                                                         Distance
                                    g                  t = 0.1
                                                                                        h                 t = 0.5
                                                                                                                                           i                   t=
                                                                           3.4
                                                                                                                              15.0                                                40
      defender's driving angle, d




                                                                           3.2
                                        /2                                              /2                                    12.5             /2
                                                                           3.0                                                                                                    30
                                                                                                                              10.0
                                                                               rd ra




                                                                                                                                   rd ra




                                                                                                                                                                                  rd ra
                                        0                                                   0                                                  0
                                                                           2.8                                                7.5                                                 20
                                        /2                                 2.6          /2                                    5.0              /2
                                                                                                                                                                                  10
                                                                           2.4                                                2.5

                                                 /2       0        /2                               /2       0        /2                                /2      0         /2
                                    j                   t=2
                                                                                        k                 t = 10
                                                                                                                                           l           theory (asymptotic)
                                                                           120                                                800
                                                                                                                                                                                  300000
                                                                           100
      defender's driving angle, d




                                        /2                                              /2                                    600              /2                                 250000
                                                                           80                                                                                                     200000
                                                                               rd ra




                                                                                                                                  rd ra




                                                                                                                                                                                          rd ra




                                        0                                  60               0                                 400              0                                  150000
                                                                           40                                                                                                     100000
                                        /2                                              /2                                    200              /2
                                                                           20                                                                                                     50000

                                                 /2       0        /2                               /2       0        /2                                /2      0         /2
                                                                                                                                                                                  0
                                             attacker's driving angle, a                        attacker's driving angle, a                         attacker's driving angle, a

FIG. S15. Time evolution of objective landscapes. Plotting details are the same as in Appendix Figures 4 and 5 of the main text.
Parameters and initial conditions: fa = 1.25, fd = 1.54, θa = −2.81, θd = 1.13, τa = 2.23, τd = 6.64, ra (0) = (74.82, 52.95),
rd (0) = (76.50, 50.15), va (0) = (3.66, 3.73), vd (0) = (4.07, 4.85). These values were taken or estimated from a real one-on-one
event in the dataset.

                                                                                                                                                                                                16

                                                                                                    Relative speed
                                    a                  t = 0.1
                                                                                       b                 t = 0.5
                                                                                                                                         c                   t=
                                                                                                                             4                                                  6
      defender's driving angle, d                                          2.0
                                        /2                                             /2                                                    /2                                 5
                                                                                                                             3
                                                                           1.5                                                                                                  4




                                                                               vd va




                                                                                                                             vd va




                                                                                                                                                                                vd va
                                        0                                                  0                                                 0
                                                                                                                             2                                                  3
                                                                           1.0
                                                                                                                                                                                2
                                        /2                                             /2                                    1               /2
                                                                           0.5                                                                                                  1

                                                 /2       0        /2                              /2       0        /2                               /2      0         /2
                                    d                   t=2
                                                                                       e                 t = 10
                                                                                                                                         f           theory (asymptotic)
                                                                                                                             8                                                  8
                                                                           7
      defender's driving angle, d




                                        /2                                 6           /2                                                    /2
                                                                                                                             6                                                  6
                                                                           5
                                                                           vd va




                                                                                                                             vd va




                                                                                                                                                                                vd va
                                        0                                  4               0                                 4               0                                  4
                                                                           3
                                        /2                                 2           /2                                    2               /2                                 2
                                                                           1
                                                 /2       0        /2                              /2       0        /2                               /2      0         /2
                                             attacker's driving angle, a                       attacker's driving angle, a                        attacker's driving angle, a

                                                                                                        Distance
                                    g                  t = 0.1
                                                                                       h                 t = 0.5
                                                                                                                                         i                   t=
                                                                                                                                                                                15.0
                                                                                                                             5
      defender's driving angle, d




                                        /2                                 2.3         /2                                                    /2                                 12.5
                                                                                                                             4
                                                                                                                                                                                10.0
                                                                           2.2
                                                                               rd ra




                                                                                                                             rd ra




                                                                                                                                                                                    rd ra
                                        0                                                  0                                 3               0
                                                                                                                                                                                7.5
                                                                           2.1                                               2                                                  5.0
                                        /2                                             /2                                                    /2
                                                                                                                             1                                                  2.5
                                                                           2.0
                                                 /2       0        /2                              /2       0        /2                               /2      0         /2
                                    j                   t=2
                                                                                       k                 t = 10
                                                                                                                                         l           theory (asymptotic)
                                                                                                                             300
                                                                           40
                                                                                                                             250                                                250000
      defender's driving angle, d




                                        /2                                             /2                                                    /2
                                                                           30                                                200                                                200000
                                                                            rd ra




                                                                                                                                 rd ra




                                                                                                                                                                                        rd ra
                                        0                                                  0                                 150             0                                  150000
                                                                           20
                                                                                                                             100                                                100000
                                        /2                                 10          /2                                                    /2
                                                                                                                             50                                                 50000

                                                 /2       0        /2                              /2       0        /2                               /2      0         /2
                                                                                                                                                                                0
                                             attacker's driving angle, a                       attacker's driving angle, a                        attacker's driving angle, a

FIG. S16. Time evolution of objective landscapes. Plotting details are the same as in Appendix Figures 4 and 5 of the main text.
Parameters and initial conditions: fa = 1.59, fd = 1.35, θa = −2.25, θd = −0.37, τa = 3.84, τd = 1.71, ra (0) = (37.14, 3.43),
rd (0) = (38.43, 5.83), va (0) = (−3.44, −1.27), vd (0) = (−5.13, −2.39). These values were taken or estimated from a real
one-on-one event in the dataset.

                                                                                                                          17




[1] L. Brink, S. K. Ha, J. Snowdon, F. Vidal-Codina, B. Rauch, F. Wang, D. Wu, M. A. López-Felip, C. Clanet, and A. E.
    Hosoi, Sci. Rep. 13, 19004 (2023).
[2] S. Gomez and J.-P. Hennart, Advances in optimization and numerical analysis, Vol. 275 (Springer Science & Business Media,
    2013).


