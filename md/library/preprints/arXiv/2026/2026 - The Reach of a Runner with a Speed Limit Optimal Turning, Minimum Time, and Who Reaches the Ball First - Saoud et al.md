<!-- source: library/preprints/arXiv/2026/2026 - The Reach of a Runner with a Speed Limit Optimal Turning, Minimum Time, and Who Reaches the Ball First - Saoud et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.09696 -->
<!-- authors: Hassan Saoud, Wassim Daher -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-10; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Reach of a Runner with a Speed Limit: Optimal Turning, Minimum Time, and Who Reaches the Ball First

                                                        The Reach of a Runner with a Speed Limit:
                                                            Optimal Turning, Minimum Time,
                                                             and Who Reaches the Ball First
                                                                              Hassan Saoud∗                Wassim Daher†
arXiv:2612.09696v1 [math.OC] 6 Dec 2026




                                                                                                Abstract
                                                    We study the reachable sets of a controlled sweeping process that models a runner, motivated by a
                                                question from football: who reaches the ball first? The runner pushes with a bounded force, is slowed
                                                in proportion to his speed, and cannot exceed his top speed. We prove that, in every direction and
                                                at every time, exactly one motion goes furthest. Either he pushes straight that way, or he first runs
                                                below top speed to turn more sharply, then keeps top speed while turning. A dual certificate, whose
                                                multiplier is the price of the speed limit, proves this optimal. Without drag, the problem is that of a
                                                heavy chain resting in a round cup. The chain can rest on the wall only up to 60◦ , the largest turn a
                                                runner at top speed should complete without slowing down. With drag, a formula gives this angle. We
                                                also find how long a runner should keep top speed while turning and the minimum time after the turn.
                                                The uniform Petrov condition fails, yet the first touch is regular at a positive closing speed. Finally,
                                                we answer the football question with bounds that hold under tracking errors. For a simplified example
                                                with exact data, the computed bounds favour pressing the ball carrier over retreating.


                                          Keywords: Sweeping process; maximal monotone operator; reachable set; minimum time function; state constraint;
                                          dual certificate; catenary; football.
                                          AMS Subject Classifications: 49J15, 49K15, 34A60, 49L20, 93B03


                                          1.    Introduction
                                          Sweeping processes were introduced by Moreau [27]: a normal cone keeps the state in a set, which
                                          may move and sweep the state along. Controlled sweeping processes add a control to this inclusion.
                                          Their minimum time function is characterized by Hamilton–Jacobi inequalities in [15], and discontinuous
                                          perturbations are treated in [31]. These general results do not give formulas for specific systems. In this
                                          paper, we study the reachable sets and the minimum time function of a controlled sweeping process that
                                          models a runner, and we prove which motions are optimal. The question behind it comes from football:
                                          after a pass, which player reaches the ball first?
                                          To answer it, we describe, for every player and every time, his reach: the set of places he can be at that
                                          time, that is, his reachable set. His first touch is the first time at which the ball comes within playing
                                          distance of his reach. The same sets give the earliest time at which a player can be at a given point. Such
                                          arrival times define the dominant regions of [33], in which each point of the pitch belongs to the player
                                          who gets there first, and the pitch-control model of [32].
                                          In sports science, the velocity of a player follows a drag law: he pushes with a bounded force and is
                                            ∗
                                               Department of Mathematics and Natural Sciences, Gulf University for Science and Technology, P.O. Box 7207, Hawally
                                          32093, Kuwait. Email: saoud.h@gust.edu.kw.
                                             †
                                               Department of Mathematics and Natural Sciences, Gulf University for Science and Technology, P.O. Box 7207, Hawally
                                          32093, Kuwait.


                                                                                                    1
slowed in proportion to his speed. In one dimension, this is the law of motion of Keller’s theory of
running [23, 24]. It was refined with the energy of the runner in [1, 2], and extended to curved tracks
in [3]. Under the drag law the reach is a disc at every time, with an explicit centre and radius [19], so the
first touch reduces to comparing distances with radii. In control, the same law is known as the isotropic
rocket, and minimum-time interception for it was studied in [7, 11]. In [28, 30], the authors compared
motion models of this kind with tracking data.
Real players also have a top speed, which they reach in a few seconds and then hold. In [35], the authors
study a pursuit–evasion game in which a pursuer with a speed cap and no drag captures an evader in
minimum time. They give the discs of reach before saturation, and their Lemma 5 states that once the
pursuer reaches top speed, it keeps a constant velocity. We maximize instead the progress along a direction
in a given time. The two problems meet when the target moves along a known path, since the fastest
capture goes furthest along an outer normal of the reach at the capture point. Remark 8.7 gives simple
conditions under which the fastest capture then slides along the speed limit, so that its velocity does not
stay constant at top speed. In [6], minimum-time paths are computed with Euclidean bounds on speed
and acceleration, among controls made of at most two constant pushes. In [8], the authors characterize
the optimal planar turns of a particle with bounded acceleration and no speed limit, and prove their
optimality for small changes of heading. In [14], the authors consider bounded acceleration without speed
limit and without drag, and find that the velocity of the fastest runner moves along catenaries, as a
hanging cable does.
In our model, the velocity v of a player obeys
                            v̇ + βv + NK (v) ∋ u,     |u| ≤ α,      K = B(0, s),                         (1)
where u is the control, which we call the push, β ≥ 0 the drag, s the top speed and NK the normal cone
of the disc K. This is a controlled sweeping process with the fixed set K. Since the operator βI + NK
is maximal monotone, each push gives exactly one motion (Theorem 3.1). The normal cone keeps the
velocity in K: at top speed, it removes the part of the push that would increase the speed. So a player
at top speed can still turn or slow down, but pushing harder in his running direction does not make him
faster. If the top speed s is at least the drag speed V = α/β, the speed limit never comes into play, and
the reach is the disc of the drag law. We therefore study the case s < V , where the speed limit shapes
the reach. We work in the plane, which is no restriction, since in higher dimension the problem reduces
to a plane (Remark 7.5).
Our main result (Theorem 7.2) concerns every direction e and every horizon, that is, every time available
to the player. It shows that the motion that goes furthest along e is unique. It is either the constant
push or a turning motion. In a turning motion, the player first cuts inside the speed limit: he moves
below his top speed, where he can turn more sharply. He reaches top speed again at a junction, keeps
it while his direction turns, which we call the slide, and then runs straight. Before the turn is complete,
the final angle of the slide decreases continuously as the horizon grows. The key step is a comparison:
when two optimal motions from the same velocity end their slide at the same angle, they end it at the
same time. As a consequence, a runner at top speed who must turn should keep his top speed exactly
up to an explicit horizon. He should slow down at once when he must turn by more than the angle γ
with cos γ = βs/α (Corollary 7.3). The main result also gives the speed at which a player closes on the
ball, at every horizon. It is read off the final velocity of the motion that goes furthest towards the ball
(Corollary 7.4 and Theorem 8.1).
The other results prepare this one or use it. First, during an explicit window, the time during which a
player can push at full strength without reaching top speed, the reach is exactly the drag disc. Afterwards,
it lies between two discs with the same centre (Theorem 3.2). Second, a dual certificate of Mangasarian–
Arrow type [5, 25] proves a motion optimal (Theorem 4.1). We state it for any closed convex speed
set and any compact convex push set. Third, turning motions are optimal whenever the price of the
speed limit at the junction, that is, its Lagrange multiplier there, is nonnegative (Theorem 5.3). Without

                                                     2
drag, the problem is that of a heavy chain resting in a circular cup, and the interior arcs are catenaries
(Corollary 5.5). The chain can rest on the wall only up to 60◦ , which is also the largest turn that a
runner at top speed should complete without slowing down. With drag, this angle becomes an explicit
φ∗ (Corollaries 5.4 and 6.2). Experiments on changes of direction show a threshold of the same kind:
braking plays a limited role up to 45◦ and a prominent one from 60◦ [18]. These experiments measure
forces, not optimal motions.
Fourth, once the turn is complete, the optimal motion is a turning motion whose junction exists and is
unique for every initial velocity and every direction (Theorem 6.1). This gives the reach exactly after a
computable time T̄ , after which its boundary moves outwards at top speed (Corollary 6.3). It also gives
the turning lag, the time a player loses against one already running at top speed in the right direction.
Fifth, we prove the regularity of the first touch under a local Petrov condition, at every horizon. We
give a formula for the minimum time to far targets, computable by one-dimensional root finding and
quadrature. Its Hamilton–Jacobi equation is the first integral of the optimal motions (Section 8). Far
from the player, this minimum time exceeds the simplified arrival time of pitch-control models by the
turning lag (Remark 8.4). Finally, we give bounds on who reaches the ball first that remain valid under
tracking errors (Section 9). On a stylized example with exact data, the computed bounds favour pressing
the carrier over retreating. With tracking errors of realistic size, the comparison is unresolved.
To our knowledge, the following results are new: the main result and its consequences (Theorem 7.2,
Corollaries 7.3 and 7.4, and Theorem 8.1(c) outside the window); the threshold angle together with the
price of the speed limit (Lemma 5.1 and Corollaries 5.4 and 6.2); the synthesis after the turn (Theorem 6.1
and Corollary 6.3); and the minimum time to far targets with its regularity (Theorem 8.3). Theorems 3.2
and 4.1 and Propositions 8.5 and 9.3 collect known or elementary facts in the form we need. Compared
with [14], the speed limit is the wall of our cup, and the contact with this wall, the threshold angle
and the synthesis are what it adds. We use the theory of maximal monotone operators [9] for well-
posedness and convex duality for optimality. Junction conditions between interior and boundary arcs for
state constraints of first order go back to [26], and the maximum principle for state constraints [22] gives
necessary conditions. For controlled sweeping processes, necessary optimality conditions of Pontryagin
type were proved in [4], with the control acting on the perturbation. In [12], the authors obtain them
by discrete approximations, with controls in a nonconvex moving set as well as in the perturbation. In
our convex setting, the certificate replaces these conditions, and it gives global optimality and uniqueness
directly.
The layout of the paper is as follows. Section 2 fixes the model. Sections 3 to 5 are devoted to the window,
the dual certificate and the turning motions, Section 6 to the synthesis after the turn, and Section 7 to
the main result. Sections 8 and 9 treat the minimum time and who reaches the ball first, and Section 10
states the limits of our results. Appendix A contains the long proofs of Sections 6 and 7, and Appendix B
describes the computations.


2.    The Model
In this section we fix the model and the notation. Throughout the paper, a player is described by his
position p ∈ R2 and his velocity v ∈ R2 . He has five parameters: the top speed s > 0, the maximal push
α > 0, the drag β ≥ 0, the reaction delay δ ≥ 0 and the reach radius r > 0. The push α is the largest
acceleration he can produce from a standstill. The drag β says how quickly he slows down when he stops
pushing: after 1/β seconds he has lost about two thirds of his speed. The reach radius r is the distance at
which he can play the ball. We write V = α/β for the drag speed, which is the terminal speed under the
maximal push (V = ∞ if β = 0). We also write s̃ = min(s, V ) for the effective top speed, K = B(0, s),
and Aβ (τ ) = (1 − e−βτ )/β (A0 (τ ) = τ ). We write d(x, C) for the distance from a point x to a set C, dH
for the Hausdorff distance between sets, and B(c, ρ) for the closed disc with centre c and radius ρ.



                                                     3
Definition 2.1 (Motions). Let p0 ∈ R2 and v0 ∈ R2 with |v0 | ≤ s̃. A motion from (p0 , v0 ) is a pair (p, v)
with ṗ = v, p(0) = p0 , v(0) = v0 , such that v keeps the value v0 during the delay [0, δ] and solves (1) on
[δ, ∞) for a measurable push u with |u| ≤ α. The reach R(t) is the set of positions p(t) over all motions,
that is, the reachable set at time t.
During the delay, the push u = βv0 is admissible, since β|v0 | ≤ βs̃ ≤ α, and it keeps the velocity. So the
delay is part of the same law. A ball released at time tr from br in the direction eθ = (cos θ, sin θ) with
speed σ rolls with friction κ > 0:
                                           σ
                                b(t) = br + 1 − e−κ(t−tr ) eθ ,
                                                           
                                                                     t ≥ tr .                           (2)
                                           κ
The player can touch the ball at time t when d(b(t), R(t)) ≤ r, and his first touch is the smallest such
time.
For a unit vector e and t ≥ 0 we write
                                         nZ t                                                    o
                    J(v0 , e, t) = max          ⟨e, v(τ )⟩ dτ : v solves (1) on [0, t], v(0) = v0 ,         (3)
                                           0

the best progress along e in time t without delay. Since R(t) is convex and compact (Theorem 3.2(d)), it
is the intersection of its supporting half-planes, and for t ≥ δ
                                  max ⟨p, e⟩ = ⟨p0 + δv0 , e⟩ + J(v0 , e, t − δ).                           (4)
                                 p∈R(t)

Knowing J in every direction is therefore knowing the reach. Most of the paper studies J, and the delay
is dropped whenever it plays no role.


3.    The Motion Law and the Window
In this section we recall that (1) is well posed and describe its solutions by two constraints on the velocity.
We then prove that the reach is a disc during an explicit window and lies between two discs with the
same centre afterwards.
Theorem 3.1 (The motion law). (a) For every measurable push with |u| ≤ α and every v0 ∈ K, the
    inclusion (1) has a unique Lipschitz solution.
 (b) A Lipschitz velocity path is produced by some admissible push if and only if |v(t)| ≤ s for all t and
     |v̇ + βv| ≤ α almost everywhere.
 (c) Two velocity paths driven by the same push satisfy |v(t) − v ′ (t)| ≤ e−βt |v(0) − v ′ (0)|.
Proof. Part (a) holds because βI + NK is maximal monotone [9].
For (b), let v be a solution and n = u − βv − v̇ ∈ NK (v) its reaction. At a point where v is differentiable,
v(t ± h) ∈ K gives ±v̇ ∈ TK (v), hence ⟨n, v̇⟩ = 0. Below top speed n = 0 and v̇ + βv = u. At top speed
n = µv/s with µ ≥ 0 and ⟨v, v̇⟩ = 0, so ⟨u, v⟩/s = βs + µ and
                  |v̇ + βv|2 = |u − n|2 = |u|2 − 2µ(βs + µ) + µ2 = |u|2 − 2µβs − µ2 ≤ α2 .
Conversely, if v satisfies both constraints, the push u = v̇ + βv is admissible and u − βv − v̇ = 0 ∈ NK (v).
For (c), monotonicity of NK gives 21 dtd
                                         |v − v ′ |2 ≤ −β|v − v ′ |2 .                                     ■
By (b), we describe a motion by its velocity alone. We call a Lipschitz velocity admissible if |v| ≤ s and
|v̇ + βv| ≤ α, and its push is then u = v̇ + βv.
For t ≥ δ write τ = t − δ, c(t) = p0 + δv0 + Aβ (τ )v0 and ρ(t) = τ − Aβ (τ ), and for t ≤ δ put c(t) = p0 + tv0
and ρ(t) = 0. Both are continuous at δ. Define the window t∗ = ∞ if s ≥ V , and otherwise
                                1 V − |v0 |                               s − |v0 |
                         t∗ =     ln                 (β > 0),      t∗ =               (β = 0).
                                β    V −s                                    α

                                                             4
The centre c(t) is where the player would drift if he stopped pushing after his delay. The quantity ρ(t),
multiplied by a speed, is how far a push can carry him away from that drift. The window t∗ is how long
he can push at full strength in any direction without reaching top speed.
Theorem 3.2 (The window and the two discs).                          (a) For t ≤ δ, R(t) = {p0 + tv0 }.
 (b) For t ≥ δ, B c(t), s̃ρ(t) ⊂ R(t) ⊂ B c(t), V ρ(t) (with V ρ(t) = ατ 2 /2 when β = 0).
                                                            

 (c) For δ ≤ t ≤ δ + t∗ , R(t) = B c(t), V ρ(t) .
                                                    

 (d) R(t) is convex and compact, and dH R(t), R(t′ ) ≤ s|t − t′ |.
                                                                 

Proof. Compare with the drag law without cap, ẏ = w, ẇ+βw = u, started after the delay at (p0 +δv0 , v0 ).
By variation of constants, the velocity w(ξ) at the time ξ after the delay and the position y(τ ) at the
time t = δ + τ are
                                   Z ξ                                                Z τ
               w(ξ) = e−βξ v0 +          e−β(ξ−ζ) u(ζ) dζ,           y(τ ) = c(t) +         Aβ (τ − ζ)u(ζ) dζ.
                                    0                                                  0

Since the kernel Aβ ≥ 0 is scalar, the integrals obtained with |u| ≤ α fill exactly the disc of radius
α 0τ Aβ = V ρ(t), the bound being attained by constant pushes. By Theorem 3.1(b) the capped motions
  R

are the drag motions whose speed stays at most s. This gives the outer disc. Drag motions with |u| ≤ βs̃
have speed at most e−βξ |v0 | + s̃(1 − e−βξ ) ≤ s̃, so they are admissible, and they fill the disc of radius s̃ρ(t).
This gives the inner disc. Every drag motion with |u| ≤ α has speed at most e−βξ |v0 | + V (1 − e−βξ ) (at
most |v0 | + αξ if β = 0), which increases with ξ and stays at most s up to ξ = t∗ . On the window all drag
motions are admissible, which gives (c).
For (d), the admissible velocities form a convex set on which the position at time t depends affinely.
Compactness follows from the Arzelà–Ascoli theorem, since the constraints are closed under uniform con-
vergence. Indeed, if admissible velocities converge uniformly on [0, τ ], their derivatives converge weakly-*
in L∞ , and so do their pushes. A weak-* limit of functions with values in the closed convex disc B(0, α)
takes its values in this disc almost everywhere. Finally, restricting a motion, or continuing it at constant
velocity (with the admissible push βv), moves its position by at most s|t − t′ |.                          ■
Part (c) is the drag disc of [7, 19], which remains valid as long as the speed limit plays no role.
Proposition 3.3 (Sensitivity). For two initial states of the same player and t ≥ δ, the radii in Theo-
rem 3.2 do not depend on the initial state, and
                     dH R(t; p0 , v0 ), R(t; p′0 , v0′ ) ≤ |p0 − p′0 | + δ + Aβ (t − δ) |v0 − v0′ |,
                                                                                             

with equality inside both windows when the two differences point in the same direction.
Proof. Apply the same push from both states. By Theorem 3.1(c) the velocities differ by at most e−βξ |v0 −
v0′ | at the time ξ after the delay and by |v0 − v0′ | during it, and integrating gives the bound. Inside the
windows the two reaches are discs with the same radius, and the distance between their centres is the
right-hand side when the differences are parallel.                                                         ■
Remark 3.4 (A player at rest). If v0 = 0, the reach is invariant under rotations about p0 . Being
convex, it is a disc at every time. If s ≥ V , the window never ends, and its radius is V ρ(t) at every time.
If s < V , its radius is V ρ(t) up to δ + t1 , where t1 = β1 ln VV−s (t1 = s/α if β = 0) is the time to reach top
speed, and it then grows at the rate s. Indeed, the constant push towards any direction e reaches se at
t1 , and the speed never exceeds s.


4.    A Dual Certificate
After the window, we describe the reach through its support function (3), the value of a convex optimal
control problem with a state constraint. The following certificate is a sufficiency principle of Mangasarian–
Arrow type [5, 25] for such problems, in which the state constraint enters through the multiplier η. We

                                                             5
include its short proof, since we use the dual formula (5), the uniqueness statement and the weak duality
of Remark 4.2.
Theorem 4.1 (Dual certificate). Let K be closed and convex and U compact and convex, and call a
Lipschitz velocity admissible if v(τ ) ∈ K and v̇ + βv ∈ U almost everywhere. Let v ∗ be admissible on
[0, t], with v ∗ (0) = v0 and u∗ = v̇ ∗ + βv ∗ . Suppose there are a Lipschitz λ : [0, t] → R2 and a bounded
measurable η : [0, t] → R2 such that
 (a) λ(t) = 0 and λ̇ = βλ − e + η almost everywhere;
 (b) η(τ ) ∈ NK (v ∗ (τ )) almost everywhere;
 (c) ⟨λ, u∗ ⟩ = maxu∈U ⟨λ, u⟩ almost everywhere.
                       Rt
Then v ∗ maximizes      0 ⟨e, v⟩ dτ among admissible velocities from v0 , and with hU , hK the support functions
of U and K,                                                                  Z t
                                                                                                                  
                                          J(v0 , e, t) = ⟨λ(0), v0 ⟩ +                   hU (λ) + hK (η) dτ.                                 (5)
                                                                                 0
If moreover K = B(0, s), U = B(0, α), and η ̸= 0 almost everywhere on the set where λ = 0, then v ∗ is
the only maximizer.
Proof. For an admissible v write w = v − v ∗ and u = v̇ + βv. Since w(0) = 0 and λ(t) = 0, integration by
parts and (a) give
               Z t                              Z t                              Z t                                  Z t
                                  ∗
                     ⟨λ, u − u ⟩ dτ =                 ⟨λ, ẇ + βw⟩ dτ =                  ⟨βλ − λ̇, w⟩ dτ =                  ⟨e − η, w⟩ dτ,
                 0                                0                                  0                                 0

hence                       Z t                            Z t                               Z t
                                  ⟨e, v − v ∗ ⟩ dτ =             ⟨λ, u − u∗ ⟩ dτ +                 ⟨η, v − v ∗ ⟩ dτ ≤ 0,
                             0                              0                                 0
the first integrand being nonpositive by (c) and the second by (b). The same integration by parts applied
to v ∗ gives              Z           t              Z              Z            t                          t
                                          ⟨e, v ∗ ⟩ dτ = ⟨λ(0), v0 ⟩ +               ⟨λ, u∗ ⟩ dτ +              ⟨η, v ∗ ⟩ dτ,
                                  0                                          0                          0
and (c), (b) identify the last two integrands with hU (λ) and hK (η). If v is also optimal, both integrands
in the previous display vanish. For the disc U this forces u = αλ/|λ| = u∗ where λ ̸= 0. For the disc K, a
nonzero η ∈ NK (v ∗ ) is a positive multiple of v ∗ with |v ∗ | = s, and ⟨η, v − v ∗ ⟩ = 0 then forces v = v ∗ . So
ẇ + βw = 0 almost everywhere where λ ̸= 0, and w = 0, hence ẇ = 0 almost everywhere, where η ̸= 0.
These two sets cover [0, t] up to a null set, so ẇ = −βw almost everywhere and w ≡ 0.                            ■
In optimal control, λ is the adjoint variable, or costate, and η is the Lagrange multiplier of the state
constraint v ∈ K. In economics such multipliers are called shadow prices, andR we follow this usage: we
call λ the price of velocity and η the price of the speed limit. The integral 0t |η| dτ measures what a
higher top  speed is worth (Remark 4.2). Solved backwards from λ(t) = 0, the adjoint equation (a) gives
λ(τ ) = τt e−β(σ−τ ) (e − η(σ)) dσ. So one more unit of velocity at time τ helps the progress at every later
         R

moment, but less and less, because the drag slowly takes it away. When the player runs at top speed, part
of this extra speed is lost to the speed limit, and η measures that part. Condition (b) says that the speed
limit has a price only when the player runs at top speed. Together, (a) and (b) read λ̇ − βλ + e ∈ NK (v ∗ ),
with the same normal cone that drives the law (1). Condition (c) says that the player always pushes in
the direction in which velocity is worth most. For the disc U = B(0, α), this means u∗ = αλ/|λ| wherever
λ ̸= 0. The price of the speed limit is not a physical force: with the push u∗ = v̇ ∗ + βv ∗ , the reaction of
the speed limit in (1) is zero along v ∗ . In the chain picture of Corollary 5.5, η is the reaction of the wall.
No smoothness of K or U is used, so the certificate applies to polygons, ellipses and sets with corners. For
general sets, however, the admissible velocities of Theorem 4.1 need not be the motions of the law (1).
With β = 0, K = {v1 ≤ 0}, U = {(1, 0)} and v0 = 0, the law gives v ≡ 0, which is not admissible. For the
discs the two coincide by Theorem 3.1(b), and only the uniqueness statement uses their strict convexity.

                                                                         6
Remark 4.2 (Weak duality). The             first identity in theR proof holds for any admissible v from any initial
           ′                                               ′
                                       R                                 R
velocity v0 , with the same λ and η: ⟨e, v⟩ = ⟨λ(0), v0 ⟩+ ⟨λ, u⟩+ ⟨η, v⟩. Since ⟨λ, u⟩ ≤ RhU (λ) and ⟨η, v⟩ ≤
hK (η), every pair (λ, η) satisfying (a) gives the upper bound J(v0′ , e, t) ≤ ⟨λ(0), v0′ ⟩ + (hU (λ) + hK (η)).
For the pair of Theorem 4.1, the bound is attained at v0′ = v0 by (5), so λ(0) is a supergradient of J(·, e, t)
at v0 . The restriction of the pair to [τ, t] certifies the rest of v ∗ , so λ(τ ) is likewise a supergradient of
J(·, e, t − τ ) at v ∗ (τ ). For K = B(0, s), the same identity with the disc of radiusR s′ ≥ |v0 | in place of K
shows that replacing the top speed s by s′ changes J(v0 , e, t) by at most (s′ − s) 0t |η| dτ .


5.    Turning Motions
In this section we construct the turning motions, which are the candidates for the support function. With
Theorem 4.1, we prove that they are optimal whenever the price of the speed limit at the junction is
nonnegative. From now on K = B(0, s), U = B(0, α) and s < V . Take coordinates with e = (1, 0), and
write
                 q
                                            a⊥           βs
          a⊥ =       α 2 − β 2 s2 ,   ω=       ,   k=       ,   ν(θ) = (cos θ, sin θ),      t̂(θ) = (sin θ, − cos θ).
                                             s           a⊥
The sideways grip a⊥ is the push left for turning once the push needed to hold top speed against the drag
is spent. The rate ω is the fastest rate at which a player at top speed can rotate his velocity. The ratio k
compares the push spent against the drag with the grip, and k = 0 without drag. The push
                                                                                     βs
                       u∗ (θ) = βs ν(θ) + a⊥ t̂(θ) = α ν(θ − γ),           cos γ =      ,   γ ∈ (0, π/2],
                                                                                     α
holds top speed at the angle θ and rotates the velocity towards e at the rate ω. Finally, for 0 ≤ θend ≤
χ < π/2 put

                       cos θend − cos χ ∗
     λJ (χ, θend ) =                   u (χ),           M (χ, θend ) = (k 2 + 2) cos χ − k sin χ − (k 2 + 1) cos θend .
                             ω a⊥

Lemma 5.1 (The slide). The slide from sν(χ) is the motion v(τ ) = sν(θ(τ )) with θ(τ ) = χ − ωτ ; it is
admissible with push u∗ (θ). Along it, with 0 ≤ θend ≤ θ ≤ χ < π/2, the functions

                                           cos θend − cos θ ∗
                                      λ=                   u (θ),         m = M (θ, θend )
                                                 ωa⊥

satisfy λ̇ = βλ − e + m ν(θ), and λ = 0 at θ = θend . Moreover M (·, θend ) is decreasing on [0, π/2].
Proof. Since θ̇ = −ω, v̇ = a⊥ t̂ and v̇ + βv = u∗ , with |u∗ | = α. Write λ = g u∗ with g = (cos θend −
cos θ)/(ωa⊥ ), so that ġ = − sin θ/a⊥ and u̇∗ = ω(βs t̂ − a⊥ ν). Using e = cos θ ν + sin θ t̂ and ωs = a⊥ , the
t̂-components of λ̇ and of βλ − e + mν are both βga⊥ − sin θ, and equality of the ν-components amounts
to
                                    α2
          m = cos θ − k sin θ − g      = cos θ − k sin θ − (1 + k 2 )(cos θend − cos θ) = M (θ, θend ).
                                     s
Finally ∂θ M = −(k 2 + 2) sin θ − k cos θ < 0 on (0, π/2].                                                                 ■
Definition 5.2 (Turning motion). A turning motion with junction angle χ ∈ [0, π/2), junction time
τJ ∈ [0, t] and final angle θend ∈ [0, χ] consists of three pieces.
  (i) An interior arc on [0, τJ ], driven by the push αλ/|λ| with

                                           λ(τ ) = e−β(τJ −τ ) λJ (χ, θend ) + Aβ (τJ − τ ) e,                            (6)

      and reaching v(τJ ) = sν(χ).

                                                                7
 (ii) The slide from sν(χ), for the time (χ − θend )/ω.
(iii) If θend = 0, the straight run v = se up to time t; if θend > 0, the slide ends exactly at t.
By convention the constant push u = αe on [0, t], whose price is λ(τ ) = Aβ (t − τ )e, is also a turning
motion, without junction.
The interior arc is the cut inside: the player gives up top speed in order to turn faster. The number
M (χ, θend ) is the price of the speed limit at the junction, since η = M (θ, θend )ν(θ) along the slide
(Lemma 5.1). For the player, M ≥ 0 at the junction means that top speed is still worth having there, so
he should keep it and slide. If M were negative, he would gain by slowing down to turn more sharply. In
the language of state constraints [22, 26], the slide followed by the straight run is a boundary arc, and
the junction is its entry point.
Theorem 5.3 (Turning motions are optimal). (a) If a turning motion with a junction is admissi-
    ble, that is |v| ≤ s on its interior arc, and M (χ, θend ) ≥ 0, it is the only optimal motion, and
                                         Z τJ
                                                               s                             χ
                        J(v0 , e, t) =          ⟨e, v⟩ dτ +      sin χ − sin θend + s t − τJ −     .
                                          0                    ω                               ω +

 (b) Along it, H = ⟨e, v⟩ + α|λ| − β⟨λ, v⟩ is constant and equal to s cos θend .
 (c) The interior arc is explicit up to one elementary integral: with B(q) = (eβq − 1)/β (B(q) = q if
     β = 0) and λJ = λJ (χ, θend ), for 0 ≤ q ≤ τJ ,
                                                                      Z B(q)
                                                 βq
                                                                               λJ + b e      db    
                              v(τJ − q) = e               sν(χ) − α                                   .
                                                                       0       |λJ + b e| (1 + βb)2

 (d) The constant push is optimal exactly when it is admissible. Then J = Aβ (t)⟨v0 , e⟩ + V (t − Aβ (t))
     (t⟨v0 , e⟩ + αt2 /2 if β = 0), the support of the outer disc of Theorem 3.2; otherwise J is strictly
     smaller.
Proof. (a) Apply Theorem 4.1 with the following λ and η: on the interior arc, λ as in (6) and η = 0; on
the slide, λ and η = mν as in Lemma 5.1; on the straight run, λ = 0 and η = e. On the arc, λ̇ = βλ − e by
differentiation. At τJ , λ is continuous by the choice of λJ . Lemma 5.1 gives condition (a) on the slide, and
on the straight run 0 = β ·0−e+e. Condition (b) holds because η = 0 inside the disc, m ≥ M (χ, θend ) ≥ 0
on the slide by monotonicity of M , and η = e = v/s on the straight run. Condition (c) holds because
the push is αλ/|λ| on the arc and λ is a nonnegative multiple of u∗ on the slide. Finally ⟨λJ , e⟩ ≥ 0, so
⟨λ(τ ), e⟩ ≥ Aβ (τJ − τ ) > 0 for τ < τJ , and on the slide λ vanishes only at its end. On the straight run
η = e ̸= 0. Theorem 4.1 gives optimality and uniqueness, and the value is computed piece by piece.
(b) On the arc, with v̇ = αλ/|λ| − βv and λ̇ = βλ − e,

      Ḣ = ⟨e − βλ, v̇⟩ + ⟨αλ̂ − βv, λ̇⟩ = ⟨e − βλ, αλ̂ − βv⟩ − ⟨αλ̂ − βv, e − βλ⟩ = 0,                       λ̂ = λ/|λ|.

On the slide, v = sν(θ) and λ = g u∗ (θ). Since |u∗ | = α and ⟨u∗ , ν⟩ = βs, H = s cos θ + g(α2 − β 2 s2 ) =
s cos θ + s(cos θend − cos θ). On the straight run H = s. Since λ and v are continuous, H is constant.
(c) Variation of constants backwards from the junction gives v(τJ −q) = eβq sν(χ)−α 0q e−βr λ̂(τJ −r) dr ,
                                                                                                          R                 

and λ(τJ − r) = e−βr (λJ + B(r)e). The substitution b = B(r) gives the formula. The integrand is a
rational function of b and of the square root of a quadratic in b, so the integral is elementary.
(d) Without the cap the position is c(t) + 0t Aβ (t − τ )u(τ ) dτ (proof of Theorem 3.2), and Aβ > 0 on
                                                      R

(0, t], so u = αe almost everywhere is the only maximizer of ⟨e, ·⟩. If it is admissible it is optimal under
the cap. If not, every admissible motion has u ̸= αe on a set of positive measure, and its value is strictly
smaller than the uncapped maximum.                                                                        ■



                                                                8
Corollary 5.4 (Sliding at top speed). Let v0 = sν(φ) with 0 ≤ φ < π/2, and θend = max(φ − ωt, 0).
If M (φ, θend ) ≥ 0, the slide is the only optimal motion and
                                                  s                        φ
                                J(v0 , e, t) =      sin φ − sin θend + s t −     .
                                                  ω                          ω +
The condition holds for every horizon exactly when φ ≤ φ∗ (k), where

                                                        k2 + 1                k
                               φ∗ (k) = arccos p       2     2   2
                                                                   − arctan 2    ,
                                                     (k + 2) + k           k  +2

and then the time lost in turning is (φ − sin φ)/ω. In particular φ∗ (0) = π/3.
Proof. The slide is the turning motion with τJ = 0 and χ = φ, so Theorem 5.3(a) applies. Since
M (φ, θend ) increases as θend increases, the condition holds for everyphorizon exactly when M (φ, 0) ≥ 0,
that is (k 2 + 2) cos φ − k sin φ ≥ k 2 + 1. Writing the left-hand side as (k 2 + 2)2 + k 2 cos φ + arctan k2k+2
gives φ ≤ φ∗ (k). The time lost is t − J/s for t ≥ φ/ω.                                                        ■
With the parameters of the example player of Section 9 (s = 8.5 m/s, α = 7 m/s2 , β = 0.7 s−1 , so
k = 1.61), the threshold is 23.1◦ . The drag lowers the threshold because the push spent against it is not
available for turning.

5.1.    No Drag: A Hanging Chain in a Cup
Without drag, the turning motions have a mechanical interpretation, which also explains the threshold
angle φ∗ (0) = π/3.
Corollary 5.5 (The hanging chain). Let β = 0.
 (a) Maximizing 0t ⟨e, v⟩ dτ over |v| ≤ s, |v̇| ≤ α, v(0) = v0 is the problem of the equilibrium of a heavy
                   R

     chain of length αt, fixed at v0 , allowed to fold, lying in a circular cup of radius s, with gravity along
     e. Under this correspondence λ is the tension, the slide is the chain resting on the wall, m is the
     reaction of the wall, which can push but not pull, and the straight run is the folded end at the bottom
     of the cup. The condition λ(t) = 0 says that the free end carries no tension, and condition (c) of
     Theorem 4.1 says that the chain lies along its tension. So the conditions of Theorem 4.1 are the
     conditions of equilibrium of the chain, and the theorem says that a chain in equilibrium has the least
     energy. Theorem 5.3(b) reads α|λ| = s cos θend − ⟨e, v⟩: the tension grows linearly with height. A
     chain whose end is folded at the bottom can rest on the wall only up to 60◦ .
 (b) The interior arcs are catenaries with axis along e: with λJ = (λ1 , λ2 ) and λ2 ̸= 0,
                                           q                             h          λ1 + q           λ1 i
                v(τJ − q) = sν(χ) − α           (λ1 + q)2 + λ22 − |λJ |, λ2 arsinh          − arsinh       .
                                                                                      |λ2 |          |λ2 |

 (c) For a long horizon and v0 = sν(φ) with π/3 < φ < π, in units where s = α = 1 (times in units of
     s/α), the junction angle χ ∈ (0, π/3) of Theorem 6.1 solves
                                     h           1 − cos φ            1 i
                  sin φ = sin χ + a arcosh                 − arcosh       ,          a = (1 − cos χ) cos χ,
                                                     a              cos χ
                                     p
       the interior arc lasts τJ =       (1 − cos φ)2 − a2 − (1 − cos χ) sin χ, and the turning lag (7) is
                           h                q                                           i
         ∆ = χ − sin χ + 12 (1 − cos φ) (1 − cos φ)2 − a2 − (1 − cos χ)2 sin χ
                                                                                        1 − cos φ            1 
                                                                       + 12 a2 arcosh              − arcosh       .
                                                                                             a              cos χ


                                                            9
Proof. (a) Parametrize the chain by R
                                      arc length l =
                                                   R
                                                     ατ . Folding allowed means |dx/dl|
                                                                                      R
                                                                                           ≤ 1, which is
|v̇| ≤ α, and the potential energy − ⟨e, x⟩ dl = −α ⟨e, v⟩ dτ is minimal exactly when ⟨e, v⟩ is maximal.
The adjoint equation λ̇ = −e + mν is the balance of a piece of chain under its weight and the reaction of
the wall. With the end folded at the bottom (θend = 0), m = 2 cos θ − 1 on the wall by Lemma 5.1 with
k = 0, which vanishes at 60◦ .
(b) With β = 0, λ(τJ − q) = λJ + qe, and integrating αλ/|λ| gives the formula. Eliminating q gives a
hyperbolic cosine.
(c) With s = α = 1, ω = 1 and λJ = (1 − cos χ)t̂(χ), so |λJ | = 1 − cos χ and λ2 = −a. By (b), the
first component of v is 1 − |λ|, which equals cos √φ when |λ| = 1 − cos φ. This gives τJ , and the second
component gives the equation
                        R
                              for χ, using arsinh(  R2 − a2 /a) = arcosh(R/a). Since 1−⟨e, v⟩ = |λ| along
the whole motion, ∆ = |λ| dτ , which is an elementary integral on the arc and χ − sin χ on the slide. ■
Without the cup, the catenary and the hanging cable are those of [14].


6.    The Synthesis for Long Horizons
In this section we prove that, for long horizons, every optimal motion is a turning motion. By a reflection
in the line of e, we may take v0 in the closed upper half disc K + = {v ∈ K : v2 ≥ 0}. Angles are then
measured in [0, π] from e, and junction angles are nonnegative.
Theorem 6.1 (Optimal turning from every velocity). Let s < V . For every unit vector e and
every v0 ∈ K + there is exactly one turning motion with θend = 0 that is admissible and has χ ≤ φ∗ . Its
junction angle χ(v0 , e) and junction time τJ (v0 , e) depend continuously on (v0 , e), and for every horizon
t ≥ Tturn (v0 , e) := τJ + χ/ω it is the only optimal motion, with
                                                                    Z τJ
                                                               1                               χ − sin χ
                J(v0 , e, t) = s t − ∆(v0 , e) ,    ∆(v0 , e) =                s − ⟨e, v⟩ dτ +             .   (7)
                                                                s    0                              ω

Moreover T̄ := supv0 ,e Tturn (v0 , e) is finite.
The turning lag ∆(v0 , e) is the time the player loses against one who would be running at top speed along
e from the start. After Tturn , he runs straight along e at top speed.
The proof, given in Appendix A.2, builds the optimal motions backwards from the junction and shows
that these backward curves cover the upper half disc exactly once.
Corollary 6.2 (Sliding beyond the threshold). For v0 = sν(φ) with φ∗ < φ < π, the slide is not
optimal for long horizons: the optimal motion first cuts inside the speed limit, so that the player starts by
slowing down, and rejoins it at a junction angle χ < φ∗ . Hence, in Corollary 5.4, sliding is optimal for
every horizon if and only if φ ≤ φ∗ .
The proof, which uses the covering in Step 4 of the proof of Theorem 6.1, is given in Appendix A.3.
Corollary 6.3 (After the turn, the reach grows at top speed). For t ≥ δ + T̄ ,
                                                                          
                 R(t) = p : ⟨p − p0 − δv0 , e⟩ ≤ s t − δ − ∆(v0 , e) for every unit vector e ,

and R(t + h) = R(t) + B(0, sh) for every h ≥ 0.
Proof. By (4) and Theorem 6.1, the support function of R(t) is ⟨p0 + δv0 , e⟩ + s(t − δ − ∆(v0 , e)) for
t ≥ δ + T̄ , which gives the first formula. The support of R(t + h) is that of R(t) plus sh, which is the
support of B(0, sh).                                                                                   ■
The time T̄ can be bounded without computation.
Proposition 6.4 (A bound for T̄ ). Let s < V , and let q0 be the duration of the constant push from
−se to se, that is, q0 = β1 ln VV +s                                           ∗
                                  −s , and q0 = 2s/α if β = 0. Then T̄ ≤ q0 + φ /ω.


                                                        10
                                    (a) no drag: s = 8, ® = 4, ¯ = 0         (b) the example player: s = 8:5, ® = 7, ¯ = 0:7
                                                          ' ¤ = 60 ±

                                5                                                   5                              ' ¤ = 23 ±



                    v2 (m/s)




                                                                        v2 (m/s)
                                0                                                   0

                               ¡5                              e                   ¡5                          e


                                        ¡5        0       5        10                             0                10
                                               v1 (m/s)                                         v1 (m/s)


Figure 1: Optimal velocity paths for reaching furthest along e (to the right), for long horizons. Each blue
interior arc, travelled along the arrows, joins the speed limit (grey circle) on the red arc of angles up to
φ∗ . The player then slides to se and runs straight. Every velocity lies on exactly one path (Theorem 6.1).
(a) No drag: catenaries. (b) The example player: nearly straight arcs.


The proof is given in Appendix A.3.
For the example player this bound is 4.52 s, and without drag, with s = 8 m/s and α = 4 m/s2 , it is
6.09 s. On a fine grid of junction angles, the formula for T̄ in Step 5 of the proof of Theorem 6.1 gives
the lower estimates 3.61 s and 4.34 s.

6.1.   The Turning Lag
Figure 1 shows the optimal velocity paths and Figure 2 the turning lag. The values below were computed
with the method of Appendix B. From rest the lag does not depend on the direction: it is ∆0 = β1 −t1 Vs −1
with t1 as in Remark 3.4, and ∆0 = s/(2α) without drag. For the example player ∆0 = 0.95 s. At top
speed the lag is 0.02 s for a turn of 23◦ , 0.18 s for 45◦ , 0.95 s for 90◦ , 1.84 s for 135◦ and 2.22 s for a full
reversal. Sliding at top speed would cost 1.32 s at 90◦ . Without drag the lag at 90◦ grows from 1.00 s at
rest to 1.14 s at top speed, and the reversal costs 2s/α = 4 s.
Up to the threshold the lag (φ − sin φ)/ω is cubic in the angle, whereas the drag law without cap gives a
lag that is quadratic in the angle. This difference is a testable prediction of the model. Turning through
a right angle at top speed costs as much as starting from rest, to within 0.001 s, and so does turning from
half speed.


7.     Before the Turn Is Complete
Theorem 3.2 gives the reach exactly up to the window, and Theorem 6.1 after the turn is complete. In
between, the following holds.
Proposition 7.1 (Short and intermediate horizons). Let s < V , and let Dτ be the disc of radius
seβτ centred at −V (eβτ − 1)e (the disc of radius s centred at −ατ e if β = 0).
 (a) For t ≥ δ, the reach and the outer disc of Theorem 3.2 have the same support in the direction e if
     and only if v0 ∈ K ∩ Dt−δ .
 (b) If the constant push αe from v0 ∈ K reaches the speed limit at a time τ > 0, it does so at an angle
     χ ≤ γ from e. Hence M (χ, χ) ≥ 0, and the constant push stopped at τ is a turning motion with a
     junction at τ and a slide of zero length that satisfies the sign condition of Theorem 5.3.



                                                                        11
                                             (a) no drag: s = 8, ® = 4, ¯ = 0                                (b) the example player: s = 8:5, ® = 7, ¯ = 0:7
                                             jv0 j = 0 s
                                    4        jv0 j = 0:25 s




                turning lag ¢ (s)




                                                                                     turning lag ¢ (s)
                                             jv0 j = 0:5 s
                                                                                                         2
                                             jv0 j = 0:75 s
                                    3        jv0 j = 1 s

                                             slide only, jv0 j = s
                                    2                                                                    1
                                    1
                                    0                                                                    0
                                        0      30 60 90 120 150 180                                             0      30 60 90 120 150 180
                                            angle between v0 and e (degrees)                                        angle between v0 and e (degrees)

Figure 2: The turning lag ∆(v0 , e) against the angle between v0 and e, for five initial speeds. Dashed:
sliding at top speed, optimal only up to φ∗ (60◦ in (a), 23◦ in (b)).


 (c) For any v0 , e and t, every solution (χ, τJ ) of the two equations v(0) = v0 for the turning motion
     with θend = max(χ − ω(t − τJ ), 0), which satisfies M (χ, θend ) ≥ 0 and has an admissible interior arc,
     gives the only optimal motion for the horizon t, and hence J(v0 , e, t) and, by (4), the exact support
     of R(t + δ) in the direction e.
Proof. (a) By Theorem 5.3(d) the supports agree exactly when the constant push is admissible on [0, t−δ].
The constant push moves the velocity along the segment from v0 towards V e (in the direction e if β = 0),
reaching e−βτ v0 + V (1 − e−βτ )e at time τ . This segment stays in the convex set K exactly when its two
ends do, and the end at τ = t − δ lies in K exactly when v0 ∈ Dt−δ .
(b) Write x = e−βτ and vf = sν(χ) for the velocity at τ . Since vf − V (1 − x)e = xv0 and |v0 | ≤ s,
we get s2 − 2sV (1 − x) cos χ + V 2 (1 − x)2 ≤ s2 x2 , that is, after division by 1 − x > 0, 2sV cos χ ≥
s2 (1 + x) + V 2 (1 − x) ≥ 2s2 , because V > s. So cos χ ≥ s/V = cos γ. If β = 0, the same computation
gives cos χ ≥ ατ /(2s) > 0, and γ = π/2. Finally M (χ, χ) = cos χ − k sin χ ≥ 0 exactly when χ ≤ γ, since
tan γ = 1/k.
(c) This is Theorem 5.3(a), with the convention of Definition 5.2 when τJ = t and λJ = 0.                                                                      ■
Take the example player running at top speed, without delay. At t = 1, 2 and 3 s, part (a) holds in every
direction at least 47◦ , 70◦ and 109◦ away from his running direction, rounded up to the degree (Figure 3).
We now show that the equations of Proposition 7.1(c), together with the constant push, always have a
solution, so that the optimal motion is known at every horizon. Let Tfree be the last time up to which the
constant push αe from v0 keeps the velocity in K. It is finite because s < V .
Theorem 7.2 (Optimal turning at every horizon). Let s < V , let e be a unit vector and v0 ∈ K.
 (a) For every t > 0 the optimal motion is unique. It is the constant push if t ≤ Tfree . Otherwise it is a
     turning motion with an admissible interior arc and M (χ, θend ) ≥ 0.
 (b) Suppose that v0 is not on the line of e, and measure angles from e on the side of v0 . Then the
     constant push leaves K at a point sν(ϑ0 ) with 0 < ϑ0 ≤ γ, and Tfree < Tturn (v0 , e). As t increases
     from Tfree to Tturn (v0 , e), the final angle θend of the optimal motion decreases continuously and
     strictly from ϑ0 to 0.
The proof, given in Appendix A.4, repeats the backward construction of Theorem 6.1 for every final angle
of the slide.
Corollary 7.3 (How long a runner at top speed should slide). Let s < V and v0 = sν(φ) with
0 < φ ≤ π, and put θt = max(φ − ωt, 0). At the horizon t > 0, the slide, followed by the straight run if
it ends before t, is optimal exactly when M (φ, θt ) ≥ 0. Hence it is optimal at every horizon if φ ≤ φ∗ . If


                                                                                12
                                                             1s        2s      3s
                                                   8.5 m/s




                              reach after 1, 2 and 3 s            outer disc        simplified pitch control

Figure 3: The reach of the example player at top speed (8.5 m/s, to the right, no delay) after 1, 2 and
3 s. Thin dashed: the outer disc of Theorem 3.2. Red dashed: the disc of the simplified arrival time
(Remark 8.4). The front is at 8.5, 17 and 25.5 m instead of 8.9, 18.4 and 28.1 m. Behind him the reach
is the outer disc (Proposition 7.1(a)), and it ends 3.3 m ahead of his start after 1 s and 6.8 m behind it
after 3 s, against 8.5 and 25.5 m behind for the simplified disc. Each support value comes from a turning
motion checked against Theorem 5.3.


φ∗ < φ < γ, it is optimal exactly up to the horizon
                                              1            (k 2 + 2) cos φ − k sin φ 
                              tslide (φ) =       φ − arccos                             .
                                              ω                      k2 + 1
If φ ≥ γ, it is optimal at no horizon: the runner should leave the speed limit at once.
The proof uses the covering in Step 5 of the proof of Theorem 7.2, and it is given in Appendix A.5. For
the example player, γ = 31.8◦ . A runner at top speed who must turn by 25◦ should slide for horizons
up to tslide = 0.43 s, and one who must turn by 30◦ only up to 0.08 s. Just beyond tslide the gain from
cutting inside is small: at the horizon 1.5 tslide it is 4 × 10−8 m for a turn of 25◦ . Theorem 7.2 also gives
the rate at which the best progress grows with the horizon, which Section 8 uses for the first touch.
Corollary 7.4 (The rate of progress). Let s < V , v0 ∈ K and e a unit vector. For τ > 0, let vτ,e
be the velocity of the optimal motion for the direction e and the horizon τ . Its final value vτ,e (τ ) depends
continuously on (τ, e), and J(v0 , e, ·) is continuously differentiable on (0, ∞), with ∂J/∂τ (v0 , e, τ ) =
⟨e, vτ,e (τ )⟩. For a turning motion with a junction, this is the constant H = s cos θend of Theorem 5.3(b).
Proof. Fix τ > 0 and h > 0. Continuing the optimal motion for the horizon τ at the constant velocity
vτ,e (τ ), with the admissible push βvτ,e (τ ), gives J(v0 , e, τ + h) ≥ J(v0 , e, τ ) + h⟨e, vτ,e (τ )⟩. Restricting
the optimal motion for the horizon τ + h to [0, τ ] gives J(v0 , e, τ + h) ≤ J(v0 , e, τ ) + ττ +h ⟨e, vτ +h,e ⟩ dσ.
                                                                                                R

In particular, J moves by at most sh when the horizon moves by h, and by at most sτ |e − e′ | when e is
replaced by e′ , so it is continuous.
Let (τn , en ) → (τ, e), and extend each vτn ,en beyond τn by its final value, as above. These velocities
are admissible, bounded by s, and Lipschitz with constant α + βs. By the Arzelà–Ascoli theorem, a
subsequence converges uniformly on bounded intervals to an admissible w, since the constraints are
closed under uniformRconvergence (proof of Theorem 3.2(d)). The values J(v0 , en , τn ) converge both
to J(v0 , e, τ ) and to 0τ ⟨e, w⟩ dσ, so w is optimal on [0, τ ]. By Theorem 7.2(a), w = vτ,e there, and

                                                                  13
equicontinuity gives vτn ,en (τn ) → vτ,e (τ ). Since every subsequence has a further subsequence with this
limit, the whole sequence converges.
Dividing the two bounds by h and letting h → 0 gives the right derivative ⟨e, vτ,e (τ )⟩, because |vτ +h,e (σ)−
vτ +h,e (τ + h)| ≤ (α + βs)h for τ ≤ σ ≤ τ + h. The same two bounds between τ − h and τ give the left
derivative. Finally, along a turning motion with a junction H is constant, and λ vanishes at the end, so
H = ⟨e, vτ,e (τ )⟩.                                                                                           ■
If s ≥ V , the reach is the outer disc at every time (Theorem 3.2(c)), so J(v0 , e, τ ) = Aβ (τ )⟨v0 , e⟩ + V (τ −
Aβ (τ )). The same formula then holds with the final velocity e−βτ v0 + V (1 − e−βτ )e of the constant push.
Remark 7.5 (Motion in space). The plane is no restriction. Let positions and velocities take values in
RN with N ≥ 3, and let K and the set of pushes be the balls of radii s and α centred at 0. Theorem 3.1
and its proof hold unchanged. Let Σ be a plane through 0 that contains v0 and e. Since the orthogonal
projection projΣ is linear and does not increase lengths, it maps every admissible velocity v to an admissible
velocity projΣ v with projΣ v(0) = v0 and ⟨e, projΣ v⟩ = ⟨e, v⟩. Conversely, every admissible velocity in
Σ is admissible in RN . So J(v0 , e, τ ) is the same in RN as in Σ. The optimal motion is also the same,
and it is still unique. Indeed, if v is optimal in RN , then projΣ v is optimal in Σ, so projΣ v = vτ,e by
Theorem 7.2(a), or by the proof of Theorem 5.3(d) if s ≥ V . The part v ⊥ = v − vτ,e is orthogonal to Σ,
so |v|2 = |vτ,e |2 + |v ⊥ |2 and |v̇ + βv|2 = |v̇τ,e + βvτ,e |2 + |v̇ ⊥ + βv ⊥ |2 . On a constant push or an interior
arc, the push of vτ,e has the full size α, so v̇ ⊥ + βv ⊥ = 0 there, and v ⊥ = 0 since v ⊥ (0) = 0. After the
junction, |vτ,e | = s, so v ⊥ = 0 again.
Since J depends on e only through its angle with v0 , the support function (4) shows that the reach in RN
is a body of revolution. It is the reach in Σ turned about the line through p0 + δv0 along v0 , and a ball if
v0 = 0. In particular, Theorems 6.1, 7.2 and 8.3 and their corollaries hold in every dimension.


8.     The Minimum Time
The question in the title is a minimum time problem. Throughout this section, the state of a player
is x = (p, v), with v ∈ K. Since the normal cone of R2 × K at (p, v) is {0} × NK (v), the motion law
reads ẋ ∈ f (x, u) − NR2 ×K (x), with f (x, u) = (v, u − βv) and |u| ≤ α, a controlled Moreau sweeping
process with a constant convex set. The first touch of a ball is its minimum time to the moving target
S(t) = {(p, v) : |p − b(t)| ≤ r}, which constrains only the position:

                                      T = min{t ≥ tr : d(b(t), R(t)) ≤ r}.                                       (8)

This description of interception is also used in [10], with an algorithm that always converges to the first
time when the target moves along a Lipschitz path.
In [15], the authors study the minimum time of such processes. Their moving set is compact and uniformly
prox-regular, their dynamics are bounded and Lipschitz with convex values, and their target is fixed and
closed. They characterize it as the unique continuous solution of two Hamilton–Jacobi inequalities, and
prove it continuous under a Petrov-type condition whose coefficient may depend on the distance to the
target. Our setting is not covered by the standing hypotheses of [15] as stated, since the position is
unbounded and the target moves, and we do not use their results.

8.1.    Regularity of the First Touch
For a player and a ball path, let g(t) = d(b(t), R(t)) − r, so that the player can touch the ball at time t
exactly when g(t) ≤ 0.
Theorem 8.1 (First touch). (a) The function g is continuous, so the first touch T exists whenever
    the player can reach the ball at all, and T (with T = ∞ if he cannot) is lower semicontinuous in
    the initial state and in the parameters of the ball.

                                                         14
 (b) The first touches of the outer and inner discs of Theorem 3.2,

                                     T out = inf{t ≥ tr : |b(t) − c(t)| ≤ V ρ(t) + r},
                                      T in = inf{t ≥ tr : |b(t) − c(t)| ≤ s̃ρ(t) + r},

      with inf ∅ = ∞ and both radii equal to 0 for t ≤ δ, satisfy T out ≤ T ≤ T in , and T = T out whenever
      T out ≤ δ + t∗ .
 (c) Suppose tr < T and δ < T , and that b is continuously differentiable near T . Let e∗ be the unit
     vector from the point of R(T ) nearest to b(T ) towards b(T ), let v ∗ be the final velocity of the optimal
     motion for the direction e∗ and the horizon T − δ, and put Λ = ⟨v ∗ − ḃ(T ), e∗ ⟩. Then g ′ (T ) = −Λ,
     and Λ is the speed at which the motion that goes furthest along e∗ , the only one that reaches the
     touch point, closes on the ball along e∗ . If T ≤ δ + t∗ , then e∗ is the unit vector n from c(T ) to
     b(T ), this motion is the constant push in the direction n, and

                                     Λ = V 1 − e−β(T −δ) + e−β(T −δ) v0 − ḃ(T ), n
                                                            


      (Λ = α(T − δ) + ⟨v0 − ḃ(T ), n⟩ if β = 0). Suppose that Λ > 0 (a regular touch), and let Λ′ ∈ (0, Λ).
      Consider changes of the data that move the reach by at most ε1 and the ball by at most ε2 at every
      time of [tr , T + 1]. For ε1 + ε2 small enough, they change T by at most (ε1 + ε2 )/Λ′ .
 (d) Under the hypotheses of (c), suppose that g has a local minimum 0 at T (a grazing touch, for which
     Λ = 0). Then arbitrarily small changes of the data delete the touch, and T jumps.
Proof. (a) By Theorem 3.2(d) and the continuity of b, g is continuous. If data dn → d and T (dn ) →
T∞ < ∞, then g(T (dn ); dn ) ≤ 0 passes to the limit, because the reach depends continuously on the data
(Proposition 3.3). So T (d) ≤ T∞ , which is lower semicontinuity.
(b) For t ≤ δ both discs reduce to the point c(t), which is the reach by Theorem 3.2(a). So, at every time
t ≥ tr , the reach lies in the outer disc and contains the inner disc. Before T out the ball is outside the
outer disc enlarged by r, so outside the reach enlarged by r. At T in , if it is finite, the ball is inside the
inner disc enlarged by r. Up to δ + t∗ the outer disc is the reach. The infima are attained when finite,
since b, c and ρ are continuous.
(c) Since T > tr is the first touch, d(b(T ), R(T )) = r > 0. By (a) there is h0 > 0, with h0 < T − δ and
h0 < T − tr , such that b is continuously differentiable and b(t) ∈    / R(t) for |t − T | ≤ h0 . For such t, let p∗ (t)
be the point of R(t) nearest to b(t), and e (t) the unit vector from p∗ (t) towards b(t). With the support
                                                ∗

function hR(t) of R(t), d(b(t), R(t)) = max|e|=1 (⟨b(t), e⟩ − hR(t) (e)), and the maximum is attained only at
e∗ (t). Indeed, if e attains it, then hR(t) (e) ≥ ⟨p∗ (t), e⟩ gives ⟨b(t) − p∗ (t), e⟩ ≥ |b(t) − p∗ (t)|, so e = e∗ (t) by
the Cauchy–Schwarz inequality. By (4), g(t) = maxe G(t, e) with G(t, e) = ⟨b(t) − c0 , e⟩ − J(v0 , e, t − δ) − r
and c0 = p0 +δv0 . By Corollary 7.4 and the remark after it, ∂t G(t, e) = ⟨ḃ(t)−vt−δ,e (t−δ), e⟩ is continuous
in (t, e). Since the maximizer e∗ (t) is unique, it depends continuously on t, and Danskin’s theorem gives
g ′ (t) = ∂t G(t, e∗ (t)), which is continuous. At T this is −Λ. The point p∗ (T ) is the only point of R(T )
within r of b(T ), and it maximizes ⟨·, e∗ ⟩ on R(T ). So the motions that touch the ball at T are those that
go furthest along e∗ . There is only one, by Theorem 7.2(a) if s < V , and by the proof of Theorem 5.3(d),
which does not use s < V , if s ≥ V . If T ≤ δ + t∗ , the reach is the outer disc, so e∗ = n, and the constant
push in the direction n, with velocity e−βτ v0 + V (1 − e−βτ )n, is optimal (Theorem 5.3(d)). This gives the
formula.
If Λ > 0, continuity of g ′ gives g ′ ≤ −Λ′ on [T − h, T + h] for some h ≤ min(h0 , 1), and g ≥ µ > 0 on
[tr , T − h] for some µ. The distance from a point to a set is 1-Lipschitz in the point and, for the Hausdorff
distance, in the set. So the changes of the data change g by at most ε = ε1 + ε2 on [tr , T + 1], and if
ε < min(µ, Λ′ h) the first zero moves by at most ε/Λ′ . Proposition 3.3 gives ε1 for changes of the initial
state.


                                                           15
(d) By (c), g ′ (T ) = −Λ, so Λ = 0 at a local minimum. Let h0 and e∗ (t) be as in the proof of (c).
Translating the release point br by εe∗ (T ) translates the path of the ball, by (2). For |t − T | ≤ h0 , the
distance formula with e = e∗ (t) gives

                          d b(t) + εe∗ (T ), R(t) ≥ d b(t), R(t) + ε⟨e∗ (T ), e∗ (t)⟩.
                                                                          


Decrease h0 so that ⟨e∗ (T ), e∗ (t)⟩ ≥ 1/2 and g ≥ 0 for |t − T | ≤ h0 . The new gap is then at least ε/2
there, and at least µ − ε on [tr , T − h0 ], where µ > 0 is the minimum of g on this interval. For 0 < ε < µ,
the ball is not touched before T + h0 , so the first touch jumps by at least h0 .                          ■
The condition Λ > 0 is a nontangency condition between the path of the ball and the boundary of the
moving reach. The next proposition compares it with Petrov’s condition.
Proposition 8.2 (Petrov’s condition). (a) The uniform Petrov condition, which asks that at every
    boundary point of the target some push moves the state into the target at a positive rate, fails for
    this system wherever the velocity relative to the target is tangent to its boundary or points outwards.
 (b) The minimum time is in general not Lipschitz near theptarget: for example,
                                                                           √ without drag, from rest
     and at a distance d ≤ s2 /(2α) from a fixed point, T = 2d/α and Λ = 2αd.
Proof. (a) At a boundary point (p, v) of S(t), with outward unit normal n to the disc of radius r around
b(t), the rate of change of ⟨n, p − b(t)⟩ is ⟨n, v − ḃ(t)⟩. This rate does not depend on the push, because the
push acts only on the velocity. It is not negative when the relative velocity is tangent or points outwards.
(b) Without drag and from rest the window lasts s/α, and inside it the reach is the disc of radius αt2 /2
                                                                                   2
around the starting point.√ It first contains a point at distance d when αT /2 = d, and its radius then
grows at the rate αT = 2αd.                                                                                  ■
Therefore, the condition Λ > 0 is Petrov’s condition imposed only at the point where the fastest motion
arrives, which is all a first touch needs. The constant 1/Λ of Theorem 8.1(c) blows up at the target, in
agreement with (b).

8.2.    The Minimum Time after the Turn
Once the turn is complete, Corollary 6.3 reduces the minimum time to a maximization over directions.
Theorem 8.3 (The minimum time after the turn). Let s < V , let c0 = p0 + δv0 , let ∆ and T̄ be as
in Theorem 6.1, and for X ̸= c0 let eX be the direction of X − c0 .
 (a) For a fixed target point X with |X − p0 | ≥ s(δ + T̄ ), the minimum time to reach X is
                                                              ⟨X − c , e⟩               
                                                                       0
                                    T (X) = δ + max                            + ∆(v0 , e) .
                                                     |e|=1         s
                                                             
       Equivalently, T (X) = δ + T̄ + d X, R(δ + T̄ ) /s. If |X − p0 | > s(δ + T̄ ), the maximum is attained
       only at the unit vector from the point of R(δ + T̄ ) nearest to X towards X.
 (b) For a moving target with a continuous path b(t), t ≥ tr , where tr < δ + T̄ , if the target is not touched
     before δ + T̄ (for instance if |b(t) − p0 | > st + r for tr ≤ t < δ + T̄ ), the first touch is the first zero
     in [δ + T̄ , ∞) of the function of one variable
                                                                                
                               g(t) = max ⟨b(t) − c0 , e⟩ + s∆(v0 , e) − s(t − δ) − r.
                                      |e|=1


 (c) For X as in (a),
                                                  |X − c0 |                    sT̄ 2
                               0 ≤ T (X) − δ −              − ∆(v0 , eX ) ≤            .
                                                     s                      2|X − c0 |
       In particular T (X) = δ + |X − c0 |/s + ∆(v0 , eX ) + O(1/|X|) as |X| → ∞, uniformly in the direction
       of X.

                                                             16
 (d) In (b), suppose that d(b(t), R(t)) > r for tr ≤ t ≤ δ + T̄ , let T be the first touch, suppose that b
     is continuously differentiable near T , and let e∗ be the unit vector from the point of R(T ) nearest
     to b(T ) towards b(T ). Then g ′ (T ) = ⟨ḃ(T ), e∗ ⟩ − s. If Λ = s − ⟨ḃ(T ), e∗ ⟩ > 0, then for every
     Λ′ ∈ (0, Λ) changes of size ε1 in the initial position and ε2 in the path of the target change T by at
     most (ε1 + ε2 )/Λ′ , for ε1 + ε2 small enough.
Proof. (a) The speed is at most s, so R(t) ⊂ B(p0 , st) and X ∈     / R(t) for t < δ + T̄ . For t ≥ δ + T̄ ,
Corollary 6.3 shows that X ∈ R(t) exactly when t is at least the right-hand side MX of the formula.
Finally MX ≥ δ + T̄ : taking e = eX and using ∆ ≥ 0 and |v0 | ≤ s, MX ≥ δ + (|X − p0 | − δs)/s ≥ δ + T̄ .
Hence T (X) = MX . By Corollary 6.3, X ∈ R(t) for t ≥ δ + T̄ exactly when d(X, R(δ + T̄ )) ≤ s(t − δ − T̄ ),
which gives the second formula. If |X − p0 | > s(δ + T̄ ), then X ∈
                                                                  / R(δ + T̄ ), and the maximizing direction
is unique, as in the proof of Theorem 8.1(c).
                                                                                                   
(b) For a convex compact set C and a point y, d(y, C) = max 0, max|e|=1 (⟨y, e⟩ − hC (e)) . For t ≥ δ + T̄
the support function of R(t) is ⟨c0 , e⟩ + s(t − δ − ∆(v0 , e)), so d(b(t), R(t)) ≤ r exactly when g(t) ≤ 0.
Since d(b(t), R(t)) is continuous (Theorem 8.1(a)) and exceeds r before δ + T̄ , g(δ + T̄ ) ≥ 0, so the first
time t ≥ δ + T̄ with g(t) ≤ 0 is a zero of g.
(c) Taking e = eX in (a) gives the lower bound. For the upper bound, ∆(v0 , e) = T̄ − J(v0 , e, T̄ )/s by (7),
and J(v0 , ·, T̄ ) is the support function of the compact set of displacements in time T̄ , which lies in B(0, sT̄ ).
Hence ∆(v0 , e) ≤ ∆(v0 , eX ) + T̄ |e − eX |. With y = |e − eX | we have ⟨X − c0 , e⟩ = |X − c0 |(1 − y 2 /2), so
for every unit vector e

              ⟨X − c0 , e⟩               |X − c0 |                        |X − c0 | 2     sT̄ 2
                           + ∆(v0 , e) −           − ∆(v0 , eX ) ≤ T̄ y −          y ≤            ,
                  s                         s                                2s        2|X − c0 |

and (a) gives the upper bound. Since |X − c0 | ≥ |X| − |c0 |, the bound is O(1/|X|) uniformly in the
direction of X.
(d) The hypothesis gives T > δ + T̄ , and near T the function g of (b) is d(b(t), R(t)) − r, since b(t) ∈  / R(t)
there. For horizons T − δ ≥ T̄ , the optimal motion in every direction e ends at se (Theorem 6.1). So
v ∗ = se∗ in Theorem 8.1(c), which gives g ′ (T ) = ⟨ḃ(T ), e∗ ⟩ − s. A change of size ε1 in the initial position
translates the reach by ε1 , so Theorem 8.1(c) also gives the estimate.                                          ■
For the example player, Proposition 6.4 gives s(δ + T̄ ) ≤ 38.4 m without delay and 40.5 m with a delay
of 0.25 s. With the computed value T̄ = 3.61 s these distances are 30.7 m and 32.8 m. Take a point 40 m
away from the example player running at top speed, without delay, at 60◦ , 120◦ and 170◦ from his running
direction. The formula gives 5.1915, 6.3959 and 6.9141 s, against 4.71 s for a straight run (Appendix B).
Remark 8.4 (Arrival times in pitch control). The simplified arrival time used for instance in [16]
lets the player keep his velocity during his delay and then run straight to the point at top speed. In our
notation this time is δ + |X − c0 |/s. It is a lower bound for the minimum time to every point X that the
player does not pass during his delay. Indeed, his speed is at most s after the delay. The points where
it is at most t form the disc B(c0 , s(t − δ)) of Figure 3. By Theorem 8.3(c), the difference tends to the
turning lag ∆(v0 , eX ) of Section 6.1 as |X| → ∞. For the three points 40 m away considered above, the
simplified time of 4.71 s underestimates the minimum time by 0.49, 1.69 and 2.21 s.

8.3.    The Hamilton–Jacobi Equation
We now relate the minimum time of Theorem 8.3 to the first integral of Theorem 5.3(b).
Proposition 8.5 (The Hamilton–Jacobi equation is the first integral). Let s < V , fix e, and
write J(v0 ) = J(v0 , e, t) for a horizon t ≥ T̄ .
 (a) J is concave on K, and the price λ(0) at time zero of the optimal motion from v0 is a supergradient:
     J(v0′ ) ≤ J(v0 ) + ⟨λ(0), v0′ − v0 ⟩ for every v0′ ∈ K.


                                                         17
 (b) J is differentiable in the interior of K with gradient λ(0), and at the speed limit its derivative in
     every direction d pointing into K is ⟨λ(0), d⟩.
 (c) Let X be a fixed target point and T (p, v) the minimum time from the state (p, v), without delay, on
     the open set |X −p| > sT̄ . At every state of this set the maximizing direction e∗ in Theorem 8.3(a) is
     unique, and T is differentiable (at the speed limit, in the directions allowed by the sweeping process),
     with gradient (−e∗ /s, −λ(0)/s), where λ is the price for the direction e∗ , and
                                                                   
                                        min     ⟨∇p T, v⟩ + ⟨∇v T, w⟩ = −1,
                                       w∈W(v)

      where W(v) = {w : |w + βv| ≤ α, and ⟨w, v⟩ ≤ 0 if |v| = s} is the set of velocity derivatives that
      the sweeping process allows. This equation is the identity H = s of Theorem 5.3(b) at time zero.
Proof. (a) The pairs (initial velocity, admissible velocity) form a convex set and the objective is linear,
so J is concave. By     Remark 4.2, applied with the certificate (λ, η) of the optimal motion from v0 ,
   ′
J(v0 ) ≤ ⟨λ(0), v0 ⟩ + (hU (λ) + hK (η)), and the right-hand side is J(v0 ) + ⟨λ(0), v0′ − v0 ⟩ by (5).
                 ′
                      R

(b) By Theorem 6.1 the junction (χ, τJ ), hence λ(0) = e−βτJ λJ (χ, 0) + Aβ (τJ )e, depends continuously on
v0 . For v0 and v0 +εd in K, (a) at both points gives ε⟨λ(0; v0 +εd), d⟩ ≤ J(v0 +εd)−J(v0 ) ≤ ε⟨λ(0; v0 ), d⟩.
Dividing by ε and letting ε → 0 gives the derivative ⟨λ(0; v0 ), d⟩.
(c) By Theorem 8.3(a), T (p, v) = maxe F (p, v, e) with F = ⟨X − p, e⟩/s + ∆(v, e), and ∆(v, e) = t −
J(v, e, t)/s, so by (b) F has the derivative (−e/s, −λ(0; v, e)/s), continuous in (p, v, e). The maximizer is
unique on this set by Theorem 8.3(a), so Danskin’s theorem gives the derivative of T . For the equation, the
minimum over w equals −⟨e∗ , v⟩/s−maxw∈W(v) ⟨λ(0), w⟩/s. Inside the disc the maximum is α|λ|−β⟨λ, v⟩,
attained at w = αλ̂ − βv. At the speed limit, W(v) is the part of the disc B(−βv, α) where ⟨w, v⟩ ≤ 0,
because the projection of the outer cap onto the line ⟨w, v⟩ = 0 falls inside the chord. The same maximum
is attained there, because the optimal push points into K. It is tangent on a slide, and it points inwards
when an interior arc leaves the speed limit (Step 2 of the proof of Theorem 6.1 in Appendix A.2). Hence
the minimum is −(⟨e∗ , v⟩ + α|λ(0)| − β⟨λ(0), v⟩)/s = −H/s = −1.                                           ■
As in the classical link between the maximum principle and the Hamilton–Jacobi equation, the price of
velocity is −s times the velocity gradient of the minimum time. For the player, the equation says that,
whatever he does, the time he still needs falls by at most one second every second. At the kinks of T , where
several directions maximize, the inequalities of [15] remain to be checked. The formula is computable in
dimension four, so it gives an example for the general theory beyond those of [15, Section 8], a moving
interval and a planar set with a hole.
Remark 8.6 (Capture in finite time). Along a fastest motion, the time still needed decreases at rate
one. Indeed, let x(·) be optimal from x0 . Then T (x(τ )) = T (x0 ) − τ for 0 ≤ τ ≤ T (x0 ), since the rest of
an optimal motion is admissible and a faster motion from x(τ ) would give a faster one from x0 . So the
minimum time, computed here from the reach sets, is a Lyapunov function for capture in finite time.
Remark 8.7 (Interception after top speed). At the first touch, only the motion that goes furthest
along e∗ reaches the touch point (Theorem 8.1(c)). The same holds at the minimum time T to a far fixed
point X, with r = 0 and e∗ as in Theorem 8.3(a). Indeed, Theorem 8.3(a) and (7) give ⟨X − c0 , e∗ ⟩ =
J(v0 , e∗ , T − δ). So a motion that reaches X at the time T goes furthest along e∗ , and this motion is
unique (Theorem 6.1). Consider now an exact capture, at a time T > tr , of a target that moves along a
known path. The capture point lies on the boundary of the reach, and the fastest capture goes furthest
along every outer normal e∗ of the reach at this point. Such a normal need not be unique, since the reach
can have corners. For instance, for a runner at top speed the same slide is optimal for a range of directions
(Corollary 5.4). Let s < V , and suppose that the constant push αe∗ from v0 reaches top speed before the
time T , that is, T − δ > Tfree . Then this motion is a turning motion with a junction (Theorem 7.2(a)),
and if v0 is not on the line of e∗ , its slide has positive length. Indeed, a slide of zero length would give
λJ = 0, and the interior arc would be the constant push αe∗ , by (6). If the motion ended at the junction,

                                                     18
it would be this push, which keeps the velocity in K only up to Tfree < T − δ. Otherwise it would run
straight from se∗ , which this push reaches only from a velocity on the line of e∗ . In [35, Lemma 5], the
pursuer has no drag and captures in minimum time an evader running in a straight line, and once at top
speed it keeps a constant velocity. For a target that moves along a known path, a constant velocity after
top speed is therefore optimal only when the initial velocity is parallel to e∗ . For instance, take a player
without drag and without delay, with s = 8 m/s and α = 4 m/s2 , running at 4 m/s at a right angle to
the direction of a fixed point 50 m away. He reaches it in 7.354 s at best, after a slide of 0.65 s. The best
constant push followed by a constant velocity takes 7.435 s (Appendix B).


9.     Who Reaches the Ball First
In this section we use the reach to compare two decisions after the ball is lost: pressing the carrier,
or retreating into a compact block. Our team A has just lost the ball at time 0, and the opponent B
has it at the feet of the carrier. Each player has his own parameters si , αi , βi , δi , ri . The pitch is
Ω = [0, 105] × [0, 68], and our goal is at the centre of the line x = 0.

9.1.   The Race after a Pass
Until the release, our players follow a policy P : constant pushes towards chosen points, computed at time
0 from the observed positions and kept unchanged when these positions carry errors. The carrier keeps
his velocity with the ball at his feet. The pressure time Tpress (P ) is the first time one of our players is
within his reach radius of that ball. The carrier needs at least tmin to prepare a pass and waits at most
tmax , so the release time satisfies tmin ≤ tr ≤ tmax and tr < Tpress (P ). If no such time exists, the press
reaches him first. After the release the ball follows (2). Each of our players reacts after his delay, from his
state at tr . Each opponent starts from his state at time 0 with no delay, as if he knew the pass in advance,
which is the worst case for us. Our first touch is TA (θ, σ) = mini∈A min{t ≥ tr : d(b(t), Ri (t)) ≤ ri }. An
opponent j, other than the passer and onside at the release, completes the pass at a reception time t if
d(b(t), Rj (t)) ≤ rj , the ball is still on the pitch, and t + τm < TA (θ, σ). Here τm ≥ 0 is a safety margin.
Following Law 11 [34], a receiver in our half who is nearer to our goal line than both the ball and the
second-last of our players at the release is excluded. Our goalkeeper, who is not modelled, is taken as the
last player, so the second-last is our last outfield player. The position of the receiver at the release is only
known to lie in his reach, and the ball and our players carry errors. A reception is possible if the receiver
can be onside, and certain only if he is onside for all these positions. Teammates who are not the receiver
let the ball run.
A Lipschitz function ψ on Ω, with constant Lψ , measures how dangerous a reception point is for us. The
score of a policy is the most dangerous completed pass:
                                         
                           W (P ) = sup ψ(b(t)) : tr , (θ, σ), j and t as above .
Lower is better. With ψ(z) = −|z − cgoal |, where cgoal is the centre of our goal, −W (P ) is the closest to
our goal that the opponent can complete a pass.

9.2.   Certified Comparisons
Real data are uncertain. We assume the parameters of each player known, the initial positions known
within εp , the initial velocities within εv , and the friction of the ball within [κ− , κ+ ]. Let εi (t) be the
resulting bound on the Hausdorff distance between the true and the nominal reach of player i. It is
given by Proposition 3.3 and, for our players, whose state at the release comes from the first phase, by
Theorem 3.1(c). Let εb (t) be the same bound for the ball, including the error on the release point.
The tests below use the signed distance from a point y to a compact convex set C with support function
hC , sd(y, C) = max|e|=1 (⟨y, e⟩ − hC (e)). Outside C it is the distance, and inside C it is not positive,

                                                      19
so d(y, C) = max{0, sd(y, C)}, as in the proof of Theorem 8.3(b). In particular, for r > 0, d(y, C) ≤ r
exactly when sd(y, C) ≤ r. Like the distance, sd is 1-Lipschitz in y, and in C for the Hausdorff distance,
since |hC (e) − hC ′ (e)| ≤ dH (C, C ′ ) for every unit vector e.
Definition 9.1 (Possible and certain touches). Let d−                                 +  
                                                         i (t) ≤ sd b(t), Ri (t) ≤ di (t) be bounds
computed from the nominal data. Player i possibly touches at time t if d−
                                                                        i (t) ≤ ri + εi (t) + εb (t), and
certainly touches if d+
                      i (t) ≤ ri − ε i (t) − ε b (t).
The two discs of Theorem 3.2 give d−                            +                in         in
                                     i = |b − ci | − Vi ρi and di = |b − ci | − ρi , where ρi = Vi ρi inside the
             in
window and ρi = s̃i ρi after it. Indeed, the signed distance from y to B(c, ρ) is |y − c| − ρ, and it decreases
when the set grows. Proposition 9.3 below gives much sharper bounds.
Write TAearly and TAsure for our first possible and first certain touches. Similarly, Tpress
                                                                                         early and T sure are the
                                                                                                    press
first times at which the nominal distance between one of our players and the ball of the carrier falls below
r + ε and below r − ε. Here r is the reach radius of this player, and ε is the sum of his position error and
that of the carrier. A reception (j, t) is possible if j possibly touches at t, j can be onside at the release,
the ball can still be on the pitch, and t + τm < TAsure . It is certain if j certainly touches at t, every point
he can occupy at the release is onside, the ball is surely on the pitch, and t + τm < TAearly . Define

             W + (P ) = sup ψ(b(t)) + Lψ εb (t) : tmin ≤ tr ≤ tmax , tr < Tpress
                                                                           sure
                            
                                                                                 , (j, t) possible ,
             W − (P ) = sup ψ(b(t)) − Lψ εb (t) : tmin ≤ tr ≤ tmax , tr < Tpress
                                                                           early
                            
                                                                                 , (j, t) certain .

Theorem 9.2 (Certified comparison). For every situation compatible with the data, W − (P ) ≤
W (P ) ≤ W + (P ). Consequently, if W + (press) < W − (retreat), pressing is better in every such situa-
tion, and symmetrically for retreating; otherwise the comparison is unresolved.
Proof. The true reach of each player is within Hausdorff distance εi of the nominal one, and the true
ball within εb of the nominal one. The true signed distance between ball and reach is thus within
εi + εb of the nominal one, which lies between d−          +
                                                   i and di . Since ri > 0, a touch means that this signed
distance is at most ri . Hence a true touch is a possible touch and a certain touch is a true touch. In
particular, TAearly ≤ TA ≤ TAsure and Tpress
                                         early ≤ T            sure
                                                    press ≤ Tpress . The same inclusions decide the onside
status and whether the ball is in play. Therefore every certain reception with tr < Tpress   early is a true

completed pass, and every true completed pass is a possible reception with tr < Tpress   sure . Comparing

the values, with |ψ(btrue ) − ψ(b)| ≤ Lψ εb , gives the two inequalities, and the consequence follows from
W (press) ≤ W + (press) < W − (retreat) ≤ W (retreat).                                                    ■
After the window the two discs are (V − s̃)ρ apart, about 4 m after four seconds for the example player,
and this is too loose for long passes. The following bounds are almost as cheap.
Proposition 9.3 (Sharper bounds). Let t ≥ δ, τ = t − δ and cδ = p0 + δv0 . For a unit vector e put
y = ⟨e, v0 ⟩ and Y (q) = V − (V − y)e−βq , with Y (q) = y + αq if β = 0.
 (a) For every unit vector e,                                  Z τ
                                                                        
                                      hR(t) (e) ≤ ⟨cδ , e⟩ +         min Y (q), s dq,
                                                                0
      with
      Rτ
           equality when v0 = 0 or e = v0 /|v0 |. Consequently, for every point b, ⟨b − cδ , e⟩ −
       0 min{Y (q), s} dq is a lower bound for sd(b, R(t)), and so for d(b, R(t)).
 (b) Let s < V . For a unit vector e, consider the motion that pushes αe until it reaches top speed, then
     turns its velocity towards se along the circle |v| = s with the push βs ν(θ) ± a⊥ t̂(θ), the sign chosen
     to turn the shorter way, and then pushes βse. Its position at time t lies in R(t), and so does the
     convex hull of these positions and of the inner disc of Theorem 3.2 (of the outer disc inside the
     window).
If s ≥ V , the reach is the outer disc at every time by Theorem 3.2(c), and the bound in (a) is that disc.



                                                        20
                                                        
Proof. (a) Since |v| ≤ s, R(t) ⊂ R(t1 ) + B 0, s(t − t1 ) for every t1 ∈ [δ, t].R The outer disc of Theorem 3.2
contains R(t1 ), and
                 R τ1
                      its support function in the direction e is ⟨cδ , e⟩ + 0τ1 Y , where τ1 = t1 − δ. The
resulting bound 0 Y + s(τ − τ1 ) has derivative Y (τ1R) − s with respect to τ1 , and Y is nondecreasing
because y ≤ s̃ ≤ V , so its minimum over τ1 ∈ [0, τ ] is 0τ min{Y, s}. If v0 = 0 or e = v0 /|v0 |, the push αe
keeps the velocity equal to Y e until Y reaches s, if it does, and the push βse then keeps it at se. This
motion attains the bound. Finally, sd(b, R(t)) ≥ ⟨b, e⟩ − hR(t) (e) by definition, and d ≥ sd.
(b) The three pushes have norms α, (β 2 s2 + a2⊥ )1/2 = α and βs < α. During the turn u − βv = ±a⊥ t̂ is
tangent to the circle, so the velocity turns at the rate ω with no reaction and solves (1). Afterwards it
stays at se. The reach is convex by Theorem 3.2(d).                                                    ■
Everything in Proposition 9.3 is explicit. Top speed is reached at the root of a quadratic equation in
z = e−βq (in q if β = 0). The turn then lasts the angle between the velocity at that moment and e,
divided by ω. Part (a) is the outer disc corrected for the speed limit, and part (b) replaces the constant
velocities behind the inner disc by motions that use the full push. For the example player, the bound (a)
exceeds the support function by at most 0.018 m. The hull in (b) falls short of it by at most 0.005 m
(Appendix B).
Remark 9.4 (Computing the bounds). The lower bound W − may be evaluated on any finite set of
passes and reception times, since a certain reception there is a completed pass. The upper bound W +
needs every pass. Appendix B computes instead, on finitely many cells of passes, a number Wc (P ) with
         c                                                         c             −
W (P ) ≤ W (P ) for every situation compatible with the data. So W (press) < W (retreat) is enough to
show that pressing is better, and symmetrically.

9.3.   An Example
The example is stylized: it illustrates the method, not a tactical rule. Our five players start at (60, 46),
(55, 37), (44, 34), (32, 28) and (32, 40) with velocities (−1, 0), (−1, 1), 0, 0 and 0 m/s. The carrier starts
at (63, 45) with velocity (−1, −0.5) m/s, with the ball at the offset (−0.5, −0.5) m from him. The three
other opponents start at (53, 30), (68, 35) and (42, 40), all with velocity (−1, 0) m/s except the first, at
(−2, 0) m/s. All players have s = 8.5 m/s, α = 7 m/s2 , β = 0.7 s−1 (so V = 10 m/s and the cap binds)
and r = 1 m. Our reaction delay to the pass is 0.25 s, and our players start their plan at the loss. The
ball has κ = 0.35 s−1 , passes have speeds from 4 to 24 m/s in all directions, tmin = 0.5 s, tmax = 3 s and
τm = 0. Under pressing, our first player pushes towards the position of the ball at 0.7 s. The second
pushes towards the middle of the lane between the carrier and the opponent at (53, 30), and the third
towards the point 2 m on the goal side of that opponent. Under retreating, these three players push
towards (48, 40), (44, 33) and (38, 30). The danger is ψ(z) = −|z − cgoal |.
The first phase is in closed form. The velocity follows the drag law until top speed. It then turns along
the circle, and the tangent of half the angle between the velocity and the push decreases exponentially.
With exact data, pressing reaches the carrier between 0.833 and 0.835 s.
We computed the bound W    c of Remark 9.4 on cells of 0.02 s in release time, 1◦ in direction and 0.25 m/s
in speed. These cells were bisected up to five times where the value was below a target. We bounded W −
on the grid of passes released at 0.5, 0.52, . . . s. Reception times were taken every 0.01 s up to a flight of
6 s, with a bound for the tail. Every test was decided with a margin of 10−5 m against rounding errors
(Appendix B).
With the bounds of Proposition 9.3, the closest completed pass against the press lands between 33.00 and
33.72 m from our goal. Against the retreat it lands between 15.13 and 16.27 m: the opponent waits the
full 3 s and plays a long pass behind our block into the penalty area. Since 33.00 > 16.27, the computed
bounds favour pressing in this situation (Theorem 9.2, Remark 9.4 and Figure 4). This conclusion is
numerical: the margin against rounding errors is checked in Appendix B, not proved. The refinement is
not needed: on the unrefined cells the bounds of Proposition 9.3 already give 17.82 m against the press.


                                                      21
                            (a) pressing, release at 0.64 s                          (b) retreating, release at 3 s
                   closest certain reception: 33.7 m from our goal         closest certain reception: 16.3 m from our goal




                       our players and their runs until the release         ball at release              certain completion
                       receivers at t = 0                                   possible completion

Figure 4: Where the opponent can complete a pass, with exact data, at the release of the closest certain
reception: (a) against the press, at 0.64 s; (b) against the retreat, at 3 s. Dark: a receiver certainly gets
the ball first; light: possibly. Lines: the runs of our players until the release. Our goal is on the left.
Bounds of Proposition 9.3, for passes every 1◦ and 0.25 m/s.


The two discs of Theorem 3.2 do not settle the comparison there, because on long passes they leave open
whether our deepest players intercept.
With tracking errors εp = 0.25 m and εv = 0.3 m/s, and friction in [0.30, 0.40], the comparison is
unresolved, even with the sharper bounds. The position errors of the presser and of the carrier add up to
0.94 m when the press nominally arrives, almost the reach radius. So its arrival is not certain, and the
window may stay open. In addition, the range of friction moves a pass of 24 m/s by up to 3 m after three
seconds of flight. The opponent then possibly completes a pass within 5 m of our goal.
Errors only enlarge the possible receptions and shrink the certain ones. So no certain reception against the
retreat is closer than 15.13 m, and W  c (press) ≥ W − (retreat). Likewise, the certain reception at 16.27 m
against the retreat is still possible, while no certain reception against the press is closer than 33.00 m, so
c (retreat) ≥ W − (press).
W


10.     Conclusion
For a runner with a drag and a speed limit, maximal monotone operators and convex duality give the
unique optimal motion in each direction at every horizon. They also give formulas that reduce to one-
dimensional root finding and quadrature. On the stylized example of Section 9, with exact data, the
computed bounds favour pressing the carrier over retreating.
Our results have four limits. Before the turn is complete, the optimal motion is known through the final
angle of its slide, which is found numerically. The reach at these horizons therefore has no closed form.
The push set is a disc, so a player who is stronger in some directions is not covered. The comparison of
Section 9 is lost under tracking errors of realistic size on the arrival of the press and on the friction of the
ball. Finer computations would not restore it. Finally, the model has not been tested on tracking data.


Acknowledgements
The authors used Claude (Anthropic, Claude Opus 5.5) to help edit the text and to check the numerical
computations. Claude also helped to build the Python code that performs the computations. Every figure
is drawn by this code from computed values. No figure, image or data was generated by an AI tool. The
authors confirm the originality and accuracy of the content and take full responsibility for the paper.

                                                                      22
Disclosure statement
The authors report that there are no competing interests to declare.


Funding
The authors received no funding for this work.


Data availability statement
No data were collected or used in this study. The example of Section 9 uses positions and velocities chosen
for illustration, not tracking data. The Python code that computes every number and draws every figure
of the paper is provided as supplementary material.


A.     Proofs for Sections 6 and 7
This appendix contains the proofs of Theorems 6.1 and 7.2, and those of Corollaries 6.2 and 7.3 and
Proposition 6.4, which use the same construction. We begin with the contact of the backward arcs with
the speed limit.

A.1.    Backward Arcs and Their Contact with the Speed Limit
For 0 ≤ ϑ < γ and ϑ ≤ χ < π/2, let Γ = Γχ,ϑ (q) be the velocity q seconds before the junction on the
interior arc with junction angle χ and final angle ϑ, continued backwards for all q ≥ 0. With ′ = d/dq,
the pair (Γ, λ) solves the autonomous system
                                λ
                 Γ′ = βΓ − α       ,        λ′ = e − βλ,            Γ(0) = sν(χ),      λ(0) = λJ (χ, ϑ),    (9)
                               |λ|

and Theorem 5.3(c) gives it explicitly. By (6), λ(q) = e−βq λJ (χ, ϑ) + Aβ (q)e. Since ⟨λJ (χ, ϑ), e⟩ ≥ 0, as
in the proof of Theorem 5.3(a), ⟨λ(q), e⟩ ≥ Aβ (q) > 0, so λ ̸= 0 for q > 0. The computation in the proof
of Theorem 5.3(b), valid wherever λ ̸= 0, shows that the quantity H is constant along Γ, also after Γ
leaves K. It equals its value s cos ϑ at the junction. Put F = 12 (|Γ|2 − s2 ) and λ̂ = λ/|λ|.
Lemma A.1 (Contact with the speed limit). Suppose that Γ(q0 ) = sν(φ) with ϑ < φ < π, and that
λ(q0 ) ̸= 0 and λ̂(q0 ) = ν(φ − γ). Then F (q0 ) = F ′ (q0 ) = 0, |λ(q0 )| = αs(cos ϑ − cos φ)/a2⊥ , and

                                                             αs sin2 γ
                                            F ′′ (q0 ) = −             M (φ, ϑ).                           (10)
                                                              |λ(q0 )|

If moreover M (φ, ϑ) = 0, then

                                                         αsω sin2 γ
                                       F ′′′ (q0 ) = −              ∂φ M (φ, ϑ) > 0.                       (11)
                                                          |λ(q0 )|

In particular, if χ > ϑ, the backward arc enters the disc at the junction when M (χ, ϑ) > 0, and leaves it
at once when M (χ, ϑ) = 0.
Proof. At q0 , F = 0 since |Γ| = s, and F ′ = ⟨Γ, βΓ − αλ̂⟩ = βs2 − αs cos γ = 0. Moreover ⟨e, Γ⟩ = s cos φ
and ⟨λ, Γ⟩ = s|λ| cos γ. So H = s cos ϑ gives |λ|(α − βs cos γ) = s(cos ϑ − cos φ), and α − βs cos γ = a2⊥ /α.
Hence λ(q0 ) is the price at the angle φ of the slide with final angle ϑ (Lemma 5.1, whose identities
hold for every angle). Let (vsl , λsl ) be this slide in backward time, with vsl (q) = sν(φ + ω(q − q0 )). It
solves vsl′ = βvsl − αλ̂sl and λ′sl = e − βλsl − M vsl /s, with M = M (φ + ω(q − q0 ), ϑ), and |vsl | = s.

                                                               23
At q0 the two pairs agree, so Γ′ = vsl′ and λ′ − λ′sl = M (φ, ϑ)ν(φ). The derivative of λ 7→ λ/|λ| is
(I − λ̂λ̂⊤ )/|λ|, and ⟨λ̂, ν(φ)⟩ = cos γ. Hence Γ′′ − vsl′′ = −αM (φ, ϑ)(I − λ̂λ̂⊤ )ν(φ)/|λ| at q0 . Since |vsl |
is constant, F ′′ (q0 ) = ⟨Γ, Γ′′ − vsl′′ ⟩, which is (10). If M (φ, ϑ) = 0, the second derivatives agree too,
λ′′ − λ′′sl = ω ∂φ M (φ, ϑ) ν(φ), and the same computation gives (11). Its sign holds because M (·, ϑ) < 0
on [π/2, π), so φ < π/2, where ∂φ M < 0 by Lemma 5.1. Finally, at the junction q0 = 0 and φ = χ. If
χ > ϑ, then λJ (χ, ϑ) is a positive multiple of u∗ (χ), so λ̂(0) = ν(χ − γ), and the last statement follows
from (10) and (11) by Taylor’s formula.                                                                      ■

A.2.    Proof of Theorem 6.1
Proof of Theorem 6.1. The backward family. For χ ∈ [0, φ∗ ] let Γχ = Γχ,0 be the backward arc of
Appendix A.1 with final angle 0, so that (Γχ , λ) solves (9) with λ(0) = λJ (χ, 0). Let qχ = sup{q0 : |Γχ | ≤
s on [0, q0 ]} be its first exit time and Fχ = 21 (|Γχ |2 − s2 ). We use four facts.
(F1) For q > 0, λ ̸= 0 and its polar angle lies in [χ − γ, 0]. Indeed λJ (χ, 0) is a nonnegative
                                                                                               √ multiple of
ν(χ −  γ),  λ is a positive combination of it and of e, and  χ  ≤ φ∗ < γ because M (γ, 0) =      1 + k 2 (k −
√
  1 + k 2 ) < 0.
(F2) Contact formula. If Fχ (q1 ) = Fχ′ (q1 ) = 0, Γχ (q1 ) = sν(φ1 ) with 0 < φ1 < π, and λ/|λ| = ν(φ1 − γ)
at q1 , then
                                                        a2⊥ M (φ1 , 0)
                                     Fχ′′ (q1 ) = −                         .
                                                    (1 + k 2 )(1 − cos φ1 )
This is (10) with ϑ = 0, since sin2 γ = 1/(1 + k 2 ). At q1 = 0 it shows that Γχ enters the disc when
0 < χ < φ∗ .
(F3) At χ = φ∗ , M (φ∗ , 0) = 0, the second derivative vanishes, and (11) with ϑ = 0 and ω = a⊥ /s gives

                                                 a3⊥ k cos φ∗ + (k 2 + 2) sin φ∗
                                  Fφ′′′∗ (0) =                                   > 0,
                                                  s     (1 + k 2 )(1 − cos φ∗ )

so Γφ∗ leaves the disc at once.
(F4) Certified motions. For 0 ≤ q0 ≤ qχ , the turning motion from Γχ (q0 ) with junction χ after the time q0
is admissible and has M (χ, 0) ≥ 0, so by Theorem 5.3 it is the only optimal motion for every t ≥ q0 + χ/ω.
The same holds for the slides from sν(φ) with φ ≤ φ∗ (Corollary 5.4) and for the constant pushes along
the diameter of K in the direction e (the case χ = 0). Hence, for any common long horizon, two certified
motions that start from the same velocity coincide.
Step 1: the upper half. For χ ∈ (0, φ∗ ) and 0 < q ≤ qχ , the second coordinate of Γχ (q) is positive. It
is positive for small q > 0, since Γχ (0) = sν(χ) with χ > 0. Otherwise, at the first q where it vanishes,
Γχ (q) = ϱe with |ϱ| ≤ s. Then two different certified motions would start from ϱe: the push along the
diameter, and the motion along Γχ , which leaves the diameter.
Step 2: exits are transversal and beyond φ∗ . Let χ ∈ (0, φ∗ ). Then qχ > 0 by (F2). Also qχ < ∞: as
q → ∞, λ/|λ| → e, so inside the disc ⟨e, Γ′ ⟩ ≤ βs − α⟨e, λ/|λ|⟩ eventually stays below (βs − α)/2 < 0.
Suppose that |Γχ (q1 )| = s and Fχ′ (q1 ) = 0 for some q1 ∈ (0, qχ ], at an angle φ1 ∈ (0, π) (Step 1). Tangency
means ⟨Γ, βΓ − αλ/|λ|⟩ = 0, so λ/|λ| = ν(φ1 ± γ). By (F1), the angle φ1 + γ is excluded, so (F2) applies.
If φ1 ≤ φ∗ , the slide from sν(φ1 ) and the motion along Γχ from Γχ (q1 ) are two certified motions from the
same velocity. They differ because Γχ is strictly inside the disc just before the junction. This contradicts
(F4). If φ1 > φ∗ , then M (φ1 , 0) < 0, by Lemma 5.1 when φ1 ≤ π/2, and because every term of M is
negative when π/2 < φ1 < π. So Fχ′′ (q1 ) > 0 and Fχ > 0 just before q1 , which contradicts |Γχ | ≤ s on
[0, q1 ]. Hence there is no tangential contact on (0, qχ ]: |Γχ | < s on (0, qχ ), since an interior maximum of
Fχ would be a tangential contact, and Fχ′ (qχ ) > 0. The exit angle Φ(χ) of Γχ (qχ ) lies in (0, π) by Step 1,
and Φ(χ) ≤ φ∗ would again give two different certified motions from the exit point. So Φ(χ) ∈ (φ∗ , π).


                                                            24
Step 3: continuity and the two ends. All curves start on the circle, so continuity of the exit time needs
a uniform start. Fix a compact interval I ⊂ (0, φ∗ ). For χ ∈ I, M (χ, 0) is bounded below by a positive
constant, so Fχ′′ (0) ≤ −cI < 0 by (F2). Moreover, |λ(q)| ≥ ⟨λ(q), e⟩ ≥ e−βq ⟨λJ (χ, 0), e⟩ is bounded below
on [0, 1] uniformly in χ ∈ I, so the right-hand side of (9) is smooth there and |Fχ′′′ | ≤ CI on [0, 1]. Hence
Fχ (q) ≤ −cI q 2 /2 + CI q 3 /6 ≤ −cI q 2 /6 < 0 for 0 < q ≤ hI = min(1, 2cI /CI ) and every χ ∈ I: no curve
with χ ∈ I leaves the disc before hI . For χ0 ∈ I, the curve Γχ0 is strictly inside the disc on [hI , qχ0 − ξ]
for every small ξ > 0, with a margin, and it crosses the circle transversally at qχ0 by Step 2. Since
λJ (χ, 0) ̸= 0 and λ ̸= 0 for χ ∈ (0, φ∗ ], the right-hand side of (9) is smooth, and its solution depends
smoothly on χ, uniformly on [0, qχ0 + 1]. So the implicit function theorem at the transversal crossing
shows that qχ → qχ0 and Φ(χ) → Φ(χ0 ) as χ → χ0 . So qχ and Φ are continuous on (0, φ∗ ).
As χ → φ∗ , (F3) provides points of Γφ∗ outside the disc arbitrarily close to q = 0, so qχ → 0 and
Φ(χ) → φ∗ . As χ → 0, the junction price λJ (χ, 0) tends to 0, so for each q > 0 the direction λ/|λ| tends
to e, which is the direction for χ = 0. By the integral form of Theorem 5.3(c) and dominated convergence,
Γχ → Γ0 uniformly on bounded intervals, although the right-hand side of (9) is discontinuous at q = 0
when χ = 0. The curve Γ0 runs along the diameter, strictly inside on (0, q0 ), and crosses the circle
transversally at −se at q0 = β1 ln VV −s+s
                                           (q0 = 2s/α if β = 0). An early exit near se is excluded by
          ∗
Φ(χ) > φ , since |Γχ (q) − sν(χ)| ≤ (α + βs)q. Hence qχ → q0 and Φ(χ) → π.
Step 4: covering. Let Q = {(χ, q) : 0 ≤ χ ≤ φ∗ , 0 ≤ q ≤ qχ }, with qφ∗ = 0. By Step 3, Q is
a closed topological disc and G(χ, q) = Γχ (q) is continuous on it. The map G is injective. Indeed, if
G(χ, q) = G(χ′ , q ′ ), the two certified motions from that velocity coincide by (F4). In addition, q and χ
can be read from the motion as the first time after 0 at which it is at top speed (or 0 if it starts by sliding)
and the angle at that time. Moreover, G maps the side χ = 0 onto the diameter and the side q = 0 onto
the arc of angles [0, φ∗ ]. It maps the third side onto the arc [φ∗ , π], since Φ is continuous and injective
with limits π and φ∗ . So G(∂Q) = ∂K + . By invariance of domain G(int Q) is open. Since |Γχ | ≤ s on
[0, qχ ] and by Step 1, G(Q) ⊂ K + . The set G(int Q) is connected, disjoint from ∂K + by injectivity, and
meets int K + by Steps 1 and 2, so it lies in int K + . It also equals G(Q) ∩ int K + , which is closed in int K +
because G(Q) is compact. Hence G(int Q) = int K + , and G is a homeomorphism from Q onto K + .
Step 5: conclusion. Every v0 ∈ K + is G(χ, q) for exactly one (χ, q) ∈ Q, and the corresponding turning
motion, with τJ = q, is the one in the statement. Uniqueness among admissible turning motions with
χ ≤ φ∗ follows from (F4). Continuity in v0 holds because G is a homeomorphism, and continuity
in e by rotation. The value is Theorem 5.3(a) with θend = 0, rewritten as s(t − ∆). Finally T̄ =
max0≤χ≤φ∗ (qχ + χ/ω) is finite because qχ is continuous on [0, φ∗ ].                                 ■

A.3.       Proofs of Corollary 6.2 and Proposition 6.4
Proof of Corollary 6.2. By Step 4 of the proof of Theorem 6.1, sν(φ) is the exit point G(χ, qχ ) of a curve
with 0 ≤ χ < φ∗ and qχ > 0. By Theorem 6.1, the corresponding motion is the only optimal one. It is
strictly inside the disc on (0, qχ ).                                                                    ■
Proof of Proposition 6.4. By Theorem 6.1 and its proof, Tturn = τJ + χ/ω with 0 ≤ χ ≤ φ∗ and 0 ≤
τJ ≤ qχ , the exit time of the backward curve Γχ . The curve Γ0 is the constant push backwards from
se, so q0 is its exit time, and qφ∗ = 0. So it suffices to show that qχ < q0 for 0 < χ < φ∗ . Put
ℓ = |λJ (χ, 0)| = αs(1 − cos χ)/a2⊥ and ζ = γ − χ, so that λJ (χ, 0) = ℓ ν(−ζ). By Theorem 5.3(c),
                                                        Z B(q) 
       −βq                                                                     b + ℓ cos ζ             db
       e      Γχ,1 (q) − Γ0,1 (q) = −s(1 − cos χ) + α              1− q                                       2
                                                                                                                .
                                                         0                (b + ℓ cos ζ)2 + ℓ2 sin2 ζ (1 + βb)
                                            q
The integrand is nonnegative, and b − (b + ℓ cos ζ)2 + ℓ2 sin2 ζ is a primitive of the bracket, so the
integral is at most ℓ(1 − cos ζ). Since 1 − cos ζ ≤ 1 − cos γ ≤ sin2 γ = a2⊥ /α2 , the right-hand side is
at most −s(1 − cos χ) 1 − α2 (1 − cos ζ)/a2⊥ ≤ 0. Hence Γχ,1 ≤ Γ0,1 . If qχ ≥ q0 , then Γχ (q0 ) ∈ K and

                                                         25
Γχ,1 (q0 ) ≤ −s, so Γχ (q0 ) = −se. This contradicts Step 1 of the proof of Theorem 6.1, by which the second
coordinate of Γχ is positive on (0, qχ ].                                                                  ■

A.4.     Proof of Theorem 7.2
Proof of Theorem 7.2. By a reflection in the line of e, we take e = (1, 0) and v0 ∈ K + , and we measure
angles in [0, π] from e. For t ≤ Tfree the constant push is admissible, hence the only optimal motion by
Theorem 5.3(d). If v0 is on the line of e, the constant push moves on this line and reaches se at Tfree .
For t > Tfree , the turning motion with χ = 0, this push followed by the straight run, is the only optimal
motion by Theorem 5.3(a), since M (0, 0) = 1. Assume from now on that the second coordinate of v0 is
positive. For t ≥ Tturn , Theorem 6.1 applies. We repeat the backward construction of its proof for every
final angle.
Step 1: the threshold of a final angle. Let 0 ≤ ϑ < γ. The function M (·, ϑ) decreases on [0, π/2],
M (ϑ, ϑ) = cos ϑ − k sin ϑ > 0, and M (γ, ϑ) = (k 2 + 1)(cos γ − cos ϑ) < 0, because tan γ = 1/k. Let
φ∗ (ϑ) ∈ (ϑ, γ) be its zero. It depends continuously on ϑ, φ∗ (0) = φ∗ , and φ∗ (ϑ) → γ as ϑ → γ.
Step 2: slides that end at the same angle end at the same time. Let 0 ≤ ϑ < γ, and consider two turning
motions from the same initial velocity w ∈ K, with admissible interior arcs and M (χi , ϑ) ≥ 0. We stop
them at the end of their slide, that is, at the horizons ti = τJ,i + (χi − ϑ)/ω, where they reach sν(ϑ). Let
t1 ≤ t2 , where t1 = 0 is allowed and means w = sν(ϑ). For ϑ > 0 every turning motion with the final angle
ϑ is of this kind. For ϑ = 0 the condition matters: a slide to se followed by the straight run ends at se at
every later horizon. We claim that t1 = t2 , so that the two motions coincide by Theorem 5.3(a). Along
each of them, ⟨e, v⟩ < s cos ϑ before the end. On the slide this holds because the angle decreases to ϑ. On
an interior arc with χ > ϑ, the price (6) is a positive combination of e and of λJ , a nonnegative multiple
                                                                                 d
of ν(χ − γ). So the push makes an angle at most γ − χ with e, and dτ               ⟨e, v⟩ ≥ α cos(γ − χ) − βs > 0,
                                                                                              d
which gives ⟨e, v⟩ < s cos χ < s cos ϑ. If χ = ϑ, the arc is the constant push and dτ            ⟨e, v⟩ ≥ α − βs > 0.
Now extend the first motion beyond t1 by keeping the velocity sν(ϑ), with the push βsν(ϑ), which is
admissible since βs < α. This gives J(w, e, t2 ) ≥ J(w, e, t1 ) + (t2 − t1 )s cos ϑ. The second motion earns
at most J(w, e, t1 ) on [0, t1 ] and, if t1 < t2 , strictly less than (t2 − t1 )s cos ϑ on [t1 , t2 ]. This contradicts
its optimality, so t1 = t2 .
Step 3: backward arcs and their contact with the speed limit. For ϑ ≤ χ ≤ φ∗ (ϑ), let Γ = Γχ,ϑ be the
backward arc of Appendix A.1, and F = 21 (|Γ|2 − s2 ). If χ = ϑ, then λJ = 0, the push is αe, and Γ moves
away from V e on the line through V e and sν(ϑ) (on the horizontal line through sν(ϑ) if β = 0). We call
the part of this line inside K the chord of ϑ. Since ⟨λJ , e⟩ ≥ 0, the direction λ/|λ| depends continuously on
(ϑ, χ) for every q > 0, and by dominated convergence Γ depends continuously on (ϑ, χ, q). By Lemma A.1,
for ϑ < χ < φ∗ (ϑ) the backward arc enters the disc at the junction, and for χ = φ∗ (ϑ) it leaves it at once.
Step 4: exits. For ϑ < χ < φ∗ (ϑ), let qχ = sup{q : Γ([0, q]) ⊂ K}, which is positive by Step 3. It is
bounded uniformly: |λJ | is bounded and λ̂ → e as q → ∞, uniformly in (ϑ, χ), so there is q̄ such that
Γ′1 ≤ −(α − βs)/2 for q ≥ q̄ while Γ ∈ K, and then qχ ≤ q̄ + 4s/(α − βs). On (0, qχ ], Γ′1 < 0 and the
second coordinate of Γ is positive, as in Step 1 of the proof of Theorem 6.1. Hence every contact with the
circle is at an angle φ ∈ (χ, π). We show that no contact on (0, qχ ] is tangential. At a tangential contact
q0 ∈ (0, qχ ], F ′ (q0 ) = 0 gives ⟨ν(φ), λ̂⟩ = cos γ. The angle of λ̂ lies in [χ − γ, 0], and the other solution
ν(φ + γ) is excluded because φ + γ ∈ (γ, π + γ) and 2γ ≤ π. So λ̂ = ν(φ − γ), which gives φ ≤ γ, and
Step 3 applies. If φ ≤ φ∗ (ϑ), consider the slide from sν(φ) to sν(ϑ), and the motion from sν(φ) that
follows Γ forwards to the junction and then slides to ϑ. Both are turning motions with admissible interior
arcs and nonnegative M , stopped at the end of their slide at sν(ϑ). By Step 2, applied from the initial
velocity sν(φ), they coincide. This is impossible, since the second one is strictly inside K just before the
junction, by Step 3, while the slide stays at top speed. If φ > φ∗ (ϑ), then M (φ, ϑ) < 0, and Lemma A.1
gives F ′′ (q0 ) > 0, which is impossible since F ≤ 0 on [0, q0 ] and F (q0 ) = F ′ (q0 ) = 0. So Γ is strictly inside
K on (0, qχ ) and leaves it transversally at qχ , at an angle Φ(χ). The same comparison at the exit point

                                                          26
gives Φ(χ) > φ∗ (ϑ).
As in Step 3 of the proof of Theorem 6.1, qχ and Φ(χ) are continuous on (ϑ, φ∗ (ϑ)). Indeed, on compact
subintervals |λJ | is bounded below, F ′′ (0) is uniformly negative, and the exits are transversal. As χ →
φ∗ (ϑ), (11) and the continuity of Γ give qχ → 0 and Φ(χ) → φ∗ (ϑ). As χ → ϑ, Γ tends to the chord.
The chord enters K transversally at sν(ϑ), because cos ϑ > cos γ = s/V (cos ϑ > 0 if β = 0), and leaves
it transversally at its other end, at an angle φc (ϑ) > γ. Since Φ(χ) > φ∗ (ϑ) > ϑ and |Γ′ | ≤ α + βs in K,
the exit times stay away from 0, and every limit of them is the exit time of the chord. So qχ and Φ(χ)
tend to the exit time of the chord and to φc (ϑ).
Step 5: covering for a fixed final angle. Let Qϑ = {(χ, q) : ϑ ≤ χ ≤ φ∗ (ϑ), 0 ≤ q ≤ qχ }, where qϑ is the
exit time of the chord and qφ∗ (ϑ) = 0. By Step 4 it is a closed topological disc. Put Gϑ (χ, q) = Γχ,ϑ (q).
Each point of Qϑ gives a turning motion from Gϑ (χ, q), the interior arc followed by the slide to ϑ, with
an admissible interior arc and M (χ, ϑ) ≥ 0. Two points with the same image give the same motion, by
Step 2. The motion determines the point. Indeed, its interior arc is strictly inside K between its ends
(Step 4, and the chord meets the circle only at its ends). So q is the infimum of the times τ > 0 at which
the motion is at top speed, and sν(χ) is its velocity at the time q. So Gϑ is injective. It maps the side
q = 0 onto the arc of angles [ϑ, φ∗ (ϑ)] and the side χ = ϑ onto the chord. It maps the side of exits onto the
arc [φ∗ (ϑ), φc (ϑ)], since Φ is continuous and injective with the limits of Step 4. These three pieces bound
the closed circular segment Pϑ cut from K by the chord, on the side of these arcs. The set Gϑ (int Qϑ )
is connected, open by invariance of domain, and disjoint from ∂Pϑ by injectivity. It contains the points
Gϑ (χ, q) with ϑ < χ < φ∗ (ϑ) and small q > 0, which lie in Pϑ near the arc. So it lies in the interior of Pϑ ,
and it is closed there, since Gϑ (Qϑ ) is compact and Gϑ (∂Qϑ ) = ∂Pϑ . Hence it is the whole interior, and
Gϑ is a homeomorphism of Qϑ onto Pϑ , as in Step 4 of the proof of Theorem 6.1. For ϑ = 0 the chord is
the diameter and P0 = K + .
Step 6: nested segments. The line through V e and sν(ϑ) has the slope −s sin ϑ/(V − s cos ϑ), and the
derivative of s sin ϑ/(V − s cos ϑ) is s(V cos ϑ − s)/(V − s cos ϑ)2 > 0 for ϑ < γ, since V cos γ = s. Without
drag the chord is horizontal at the height s sin ϑ. So the segments Pϑ decrease as ϑ increases, from
P0 = K + to the point sν(γ), where the line is tangent to the circle. Since v0 is not on the line of e, there
is a unique ϑ0 ∈ (0, γ] such that v0 ∈ Pϑ exactly when ϑ ≤ ϑ0 . Moreover, v0 lies on the chord of ϑ0 , since
a point of the open arc of Pϑ0 stays in Pϑ for ϑ slightly larger. The constant push from v0 moves towards
V e on this chord, so it leaves K at sν(ϑ0 ) at the time Tfree .
Step 7: the horizon as a function of the final angle. For 0 ≤ ϑ ≤ ϑ0 with ϑ < γ, let (χ(ϑ), τJ (ϑ)) =
G−1
  ϑ (v0 ), and let tϑ = τJ (ϑ) + (χ(ϑ) − ϑ)/ω be the horizon at which the corresponding turning motion
ends at sν(ϑ). If ϑ0 = γ, then v0 = sν(γ), and we put tγ = 0. By Theorem 6.1, t0 = Tturn . For ϑ = ϑ0
the point v0 lies on the chord, the motion is the constant push, and tϑ0 = Tfree . The map ϑ 7→ tϑ is
continuous. Indeed, along a sequence ϑn → ϑ the points (χ(ϑn ), τJ (ϑn )) are bounded by Step 4. The arc
of every limit point stays in K and ends at v0 , and the condition M ≥ 0 passes to the limit. By Step 5,
the limit is therefore G−1
                         ϑ (v0 ). If ϑ = γ, the limit arc is tangent to the circle at sν(γ), so its duration is 0.
The map is also injective. Two final angles with the same horizon t > 0 would give two optimal motions
at this horizon, with different final velocities, against Theorem 5.3(a). The horizon 0 occurs only at ϑ0 ,
when v0 = sν(ϑ0 ). Finally t0 > Tfree . Otherwise the constant push would be optimal at the horizon Tturn .
However, its velocity at that time has the positive second coordinate e−βTturn (v0 )2 , while the optimal
motion of Theorem 6.1 ends at se. So ϑ 7→ tϑ is a decreasing homeomorphism of [0, ϑ0 ] onto [Tfree , Tturn ].
For Tfree ≤ t ≤ Tturn , the turning motion with the final angle ϑ such that tϑ = t is admissible and has
M (χ, ϑ) ≥ 0, so it is the only optimal motion. This proves (a) and (b).                                        ■

A.5.    Proof of Corollary 7.3
Proof of Corollary 7.3. If M (φ, θt ) ≥ 0, then φ < π/2, since θt < φ gives M (φ, θt ) < M (φ, φ) = cos φ −
k sin φ, and the slide is optimal by Corollary 5.4. Conversely, suppose that the slide is optimal at the


                                                       27
horizon t. If φ = π, then v0 is on the line of e. The only optimal motion is then the constant push along
this line, followed by the straight run (proof of Theorem 7.2), and it is not the slide. So φ < π. If θt > 0,
then t > Tfree . Indeed, for t ≤ Tfree the only optimal motion is the constant push (Theorem 7.2(a)), and
it is not the slide, whose push u∗ (θ) = αν(θ − γ) equals αe only when θ = γ. So, by Theorem 7.2(a), the
slide is a turning motion with the final angle θt , an admissible interior arc and M (χ, θt ) ≥ 0. Its interior
arc has length 0, since the slide stays at top speed. Indeed, an admissible interior arc of positive length
is strictly inside K just before the junction (Steps 3 and 4 of the proof of Theorem 7.2). So χ = φ, and
M (φ, θt ) ≥ 0. If θt = 0, the slide ends at se by the horizon t. A motion that is optimal at the horizon t
and ends at se stays optimal when it is continued by the straight run. Indeed, it then earns J(v0 , e, t) + sh
at the horizon t + h, while every motion earns at most J(v0 , e, t) on [0, t] and at most sh on [t, t + h]. So
the slide is optimal for long horizons, and Corollary 6.2 gives φ ≤ φ∗ , that is, M (φ, 0) ≥ 0. The three
cases follow, since M (φ, θ) increases with θ. If φ ≤ φ∗ , then M (φ, θt ) ≥ M (φ, 0) ≥ 0. If φ∗ < φ < γ, then
M (φ, 0) < 0 < M (φ, φ), and M (φ, θ) ≥ 0 exactly when θ is at least the arccosine in the formula, which
holds exactly when t ≤ tslide (φ). If φ ≥ γ, then M (φ, θt ) ≤ M (φ, φ) ≤ 0, with equality only if φ = γ and
t = 0.                                                                                                       ■


B.     Computations
The Python code that computes every number and draws every figure of the paper is provided as sup-
plementary material. All numerical values in Sections 5–8 were obtained in two independent ways. The
first is a direct discretization of (3). The velocity is sampled at 500 to 800 points, and the constraints
|v| ≤ s and |v̇ + βv| ≤ α are imposed with the trapezoidal rule. The resulting second-order cone program
is solved with the interior-point solver Clarabel [20] through CVXPY [17].
The second integrates the backward system (9) by the eighth-order Runge–Kutta method of Dormand and
Prince (code DOP853 [21]) at relative tolerance 10−12 . It solves the two equations v(0) = v0 for (χ, τJ )
by Powell’s hybrid method [29]. A solution is accepted only if the residual is below 10−9 , M (χ, θend ) ≥ 0,
and the interior arc stays in K. Such a solution satisfies the conditions of Theorem 5.3 up to the residual
of the shooting equations, so its optimality is checked, not proved. An interval Newton test near the
solution would make it a proof.
We took three players: s = 8, α = 4, β = 0; s = 9, α = 6, β = 0.5; and s = 8.5, α = 7, β = 0.7. For
each, 30 random initial velocities and horizons in [0.2, 5] s gave accepted solutions. Their values agree
with the cone programs to within 2 × 10−5 m, the discretization error of the latter. The 543 directions of
Figure 3 also gave accepted solutions. For Theorem 7.2(b), eight initial velocities of the example player,
six random and two at top speed, gave accepted solutions of Proposition 7.1(c) at 36 horizons between
Tfree and Tturn . Their final angles decreased with the horizon, and their values agreed with the cone
programs to within 3 × 10−5 m. The closed form of Corollary 5.5(c) agrees with the shooting to eight
digits. The third derivative in (F3) was compared with a computer-algebra expansion of (9) at 50 digits
for 10−6 ≤ k ≤ 104 . The code also checks the dual formula (5) and the first integral of Theorem 5.3(b). It
checks the derivatives in Corollary 7.4, Theorem 8.1(c) and Proposition 8.5 as well, all to within 3 × 10−7 .
The minimum times of Theorem 8.3, for fixed points and for a rolling ball, agree with bisection on cone
programs to four decimals. For Remark 8.7, the formula of Theorem 8.3(a) gives 7.3543 s, which bisection
on cone programs reproduces to four decimals. The best constant push followed by a constant velocity,
found by root finding over the direction of the push, takes 7.4354 s.
For the example of Section 9, we compared the closed form of the first phase with the catching-up
algorithm, introduced by Moreau [27] for sweeping processes. During this phase each push u is constant.
The version of [13] forthe maximal monotone operator βI + NK and the perturbation u is then vn+1 =
projK (1 − hβ)vn + hu , and its convergence as h → 0 is proved there. The closed form and the algorithm
agree to 0.002 m at h = 10−3 s and to 2 × 10−5 m at h = 10−5 s. The two bounds of Proposition 9.3 were
compared with cone programs for the example player. We used the initial velocities 0, (−1, 0), (−2, 0),

                                                      28
(4, 1) and (7.5, −2) m/s, the horizons 1, 3 and 5 s, and twelve equally spaced directions. The bound
(a) is never below the cone program, and exceeds it by 0.0009 m on average and 0.018 m at most. The
hull in (b) never exceeds it by more than 3 × 10−5 m, the accuracy of the cone programs. It falls short
by 0.0002 m on average and 0.0045 m at most. Without drag the bound (a) is looser. For s = 8 m/s,
α = 4 m/s2 , v0 = (7.5, −2) m/s, e = (0, 1) and t = 5 s it gives 27.50 m, while the exact support, computed
from the turning motions, is 26.65 m.
The bounds of Section 9 use three parts of the hull in (b), with 180 directions e. These are the segment
between the two endpoints of (b) that bracket the ball in angle, the hulls of the inner disc with each of
these endpoints, and the inner disc itself. They use (a) in the direction of the ball and after one Newton
step in the angle. Each choice gives a valid bound and affects only the sharpness.     The hull of the inner
disc and an endpoint p is used through the discs B (1 − µ)c + µp, (1 − µ)ρin , 0 ≤ µ ≤ 1, with µ near the
                                                                              

point of tangency.
The bound W   c of Remark 9.4 is computed on finitely many cells of passes. Let the release time, the
direction and the speed vary in a cell C of half-widths ht , hθ and hσ around (tc , θc , σc ). In the bounds
for C, σ stands for its largest speed σc + hσ . After a flight time τ , the ball of a pass of C is within
|vcar |ht + σAκ (τ )hθ + Aκ (τ )hσ of the ball of the centre pass. Here vcar is the velocity of the carrier, and
Aκ is defined as Aβ in Section 2. At the same flight time, the reach of an opponent moves by at most sht
(Theorem 3.2(d)). The state of one of our players at the release moves by at most sht in position and
(α + βs)ht in velocity, since |v̇| ≤ |u − βv|. Proposition 3.3 turns this into a shift of his reach. The offside
line at the release is set by the ball and by our last outfield player, and it moves by at most sht . The reach
of a receiver at the release moves by at most sht as well. A pass that none of our players certainly touches
before a flight time τmax is received, if at all, within (σ/κ)e−κτmax of its position at τmax . We add these
amounts to εb and εi and evaluate the tests of Definition 9.1 for the centre pass only. Receptions and
our first touches are compared at the same flight time. Let W     c (C) be the largest value ψ(b(t)) + Lψ εb (t)
over the possible receptions so obtained. Cells that contain no admissible pass are dropped, and W        c (P )
is the largest Wc (C) over the other cells. Then W (P ) ≤ W   c (P ). Indeed, at each flight time, the true ball
and reaches of every pass of C are within the enlarged errors of the nominal ones of the centre pass. So
the proof of Theorem 9.2, applied to the centre pass, shows that every completed pass of C is a possible
reception of the centre pass. This bounds W directly, and not W + , since the tests d±    i of the other passes
of C are never computed. They may differ from those of the centre pass by more than these amounts.
Reception times are sampled with a step h, and a sampled time tk stands for the interval [tk −h/2, tk +h/2].
In the possible touches we add σh/2 to the ball and sh/2 to each reach, which covers this interval. Here
σ is the speed of the pass, and σc + hσ for a cell. For a cell, the ball is enlarged by σh/2 in the test
that it is on the pitch and in the value ψ(b(t)) + Lψ εb (t) as well. A reception at tk counts as possible if
tk − h/2 + τm is before the first sampled time at which one of our players certainly touches the ball. A
reception in the same half step as our first certain touch is therefore counted, which can only enlarge Wc.
A certain reception at tk counts only if tk + τm is before our first sampled possible touch minus h/2, the
earliest time that this touch covers. If none of our players possibly touches the ball at a sampled time up
to τmax , our first touch comes after τmax + h/2, and a certain reception counts if tk + τm < τmax + h/2.
The computation is carried out in double precision, without interval arithmetic. Every test is decided
with a margin of 10−5 m in the direction that can only enlarge W  c and shrink W − . We evaluated the
same bounds in 80-bit extended precision, with the same choices of directions, endpoints and tangency
points. We took 400 random initial velocities (a quarter of them at top speed) and 64 horizons for each.
They differ from the double-precision values by at most 3 × 10−14 m, so the margin exceeds the rounding
errors by about nine orders of magnitude. Interval arithmetic would turn this check into a proof.


References
 [1] A. Aftalion. How to run 100 meters. SIAM Journal on Applied Mathematics, 77(4):1320–1334, 2017.


                                                      29
 [2] A. Aftalion and J. F. Bonnans. Optimization of running strategies based on anaerobic energy and variations
     of velocity. SIAM Journal on Applied Mathematics, 74(5):1615–1636, 2014.
 [3] A. Aftalion and P. Martinon. Optimizing running a race on a curved track. PLOS ONE, 14(9):e0221572, 2019.
 [4] C. E. Arroud and G. Colombo. A maximum principle for the controlled sweeping process. Set-Valued and
     Variational Analysis, 26:607–629, 2018.
 [5] K. J. Arrow and M. Kurz. Public Investment, the Rate of Return, and Optimal Fiscal Policy. Johns Hopkins
     Press, Baltimore, 1970.
 [6] V. M. Baez, H. Zhao, N. Abdurahiman, N. V. Navkar, and A. T. Becker. Minimum-time planar paths with up to
     two constant acceleration inputs and L2 velocity and acceleration constraints. arXiv preprint arXiv:2403.04602,
     2024.
 [7] E. Bakolas. Optimal guidance of the isotropic rocket in the presence of wind. Journal of Optimization Theory
     and Applications, 162(3):954–974, 2014.
 [8] S. P. Bhat and A. Venkatraman. Optimal planar turns under acceleration constraints. IEEE Transactions on
     Automatic Control, 54(7):1654–1660, 2009.
 [9] H. Brézis. Opérateurs maximaux monotones et semi-groupes de contractions dans les espaces de Hilbert. North-
     Holland, Amsterdam, 1973.
[10] M. Buzikov. Computing the minimum-time interception of a moving target. Journal of Optimization Theory
     and Applications, 202(2):975–995, 2024.
[11] M. E. Buzikov and A. M. Mayer. Minimum-time interception of a moving target by a material point in a
     viscous medium. Automatica, 167:111795, 2024.
[12] T. H. Cao and B. S. Mordukhovich. Optimal control of a nonconvex perturbed sweeping process. Journal of
     Differential Equations, 266:1003–1050, 2019.
[13] T. H. Cao and H. Saoud. Convergence and stability of a catching-up algorithm for differential inclusions with
     maximally monotone operators. arXiv preprint arXiv:2604.10774, 2026.
[14] D. Carozza, S. Johnson, and F. Morgan. Baserunner’s optimal path. The Mathematical Intelligencer, 32(1):10–
     15, 2010.
[15] G. Colombo and M. Palladino. The minimum time function for the controlled Moreau’s sweeping process.
     SIAM Journal on Control and Optimization, 54:2036–2062, 2016.
[16] M. F. da Silva, Á. Novillo, A. Aleta, R. López del Campo, R. Resta, Y. Moreno, and J. M. Buldú. The interplay
     between pitch control and top speed in soccer considering the stamina factor. Scientific Reports, 15:38799,
     2025.
[17] S. Diamond and S. Boyd. CVXPY: A Python-embedded modeling language for convex optimization. Journal
     of Machine Learning Research, 17(83):1–5, 2016.
[18] T. Dos’Santos, C. Thomas, P. Comfort, and P. A. Jones. The effect of angle and velocity on change of direction
     biomechanics: an angle-velocity trade-off. Sports Medicine, 48(10):2235–2253, 2018.
[19] A. Fujimura and K. Sugihara. Geometric analysis and quantitative evaluation of sport teamwork. Systems and
     Computers in Japan, 36:49–58, 2005.
[20] P. J. Goulart and Y. Chen. Clarabel: An interior-point solver for conic programs with quadratic objectives.
     Mathematical Programming Computation, 2026.
[21] E. Hairer, S. P. Nørsett, and G. Wanner. Solving Ordinary Differential Equations I: Nonstiff Problems, volume 8
     of Springer Series in Computational Mathematics. Springer, Berlin, second edition, 1993.
[22] R. F. Hartl, S. P. Sethi, and R. G. Vickson. A survey of the maximum principles for optimal control problems
     with state constraints. SIAM Review, 37:181–218, 1995.
[23] J. B. Keller. A theory of competitive running. Physics Today, 26(9):43–47, 1973.
[24] J. B. Keller. Optimal velocity in a race. The American Mathematical Monthly, 81:474–480, 1974.
[25] O. L. Mangasarian. Sufficient conditions for the optimal control of nonlinear systems. SIAM Journal on
     Control, 4:139–152, 1966.
[26] H. Maurer. On optimal control problems with bounded state variables and control appearing linearly. SIAM



                                                        30
    Journal on Control and Optimization, 15:345–362, 1977.
[27] J. J. Moreau. Evolution problem associated with a moving convex set in a Hilbert space. Journal of Differential
     Equations, 26:347–374, 1977.
[28] T. Narizuka, K. Takizawa, and Y. Yamazaki. Validation of a motion model for soccer players’ sprint by means
     of tracking data. Scientific Reports, 13:865, 2023.
[29] M. J. D. Powell. A hybrid method for nonlinear equations. In P. Rabinowitz, editor, Numerical Methods for
     Nonlinear Algebraic Equations, pages 87–114. Gordon and Breach, London, 1970.
[30] M. Renkin, J. Bischofberger, E. Schikuta, and A. Baca. Validation and optimisation of player motion models
     in football. In Computational Science – ICCS 2022, Lecture Notes in Computer Science, pages 26–32, Cham,
     2022. Springer.
[31] V. Ríos and P. Wolenski. The minimal time problem of a sweeping process with a discontinuous perturbation.
     Journal of Convex Analysis, 32:801–824, 2025.
[32] W. Spearman, A. Basye, G. Dick, R. Hotovy, and P. Pop. Physics-based modeling of pass probabilities in
     soccer. In Proceedings of the 11th MIT Sloan Sports Analytics Conference, Boston, 2017.
[33] T. Taki, J. Hasegawa, and T. Fukumura. Development of motion analysis system for quantitative evaluation
     of teamwork in soccer games. In Proceedings of the 3rd IEEE International Conference on Image Processing,
     volume 3, pages 815–818, 1996.
[34] The IFAB. Laws of the Game 2026/27. The International Football Association Board, Zurich, 2026. Law 11
     (Offside); in force from 1 July 2026.
[35] Z. Zhao, R. Yan, J. He, X. Guan, and X. Duan. Pursuit-evasion between a velocity-constrained double-
     integrator pursuer and a single-integrator evader. arXiv preprint arXiv:2508.01570, 2025.




                                                        31
