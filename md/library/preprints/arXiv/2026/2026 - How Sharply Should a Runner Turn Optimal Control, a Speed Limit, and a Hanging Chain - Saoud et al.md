<!-- source: library/preprints/arXiv/2026/2026 - How Sharply Should a Runner Turn Optimal Control, a Speed Limit, and a Hanging Chain - Saoud et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.14869 -->
<!-- authors: Hassan Saoud, Wassim Daher -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-10; equations, tables and figures are NOT preserved - consult the PDF for those -->

# How Sharply Should a Runner Turn? Optimal Control, a Speed Limit, and a Hanging Chain

                                                       How Sharply Should a Runner Turn?
                                               Optimal Control, a Speed Limit, and a Hanging Chain
                                                                              Hassan Saoud∗                Wassim Daher†


                                                                                                Abstract
arXiv:2612.14869v1 [math.OC] 9 Dec 2026




                                                    A football player running at top speed must change direction. Should he keep his speed and curve,
                                                or slow down and turn faster? In our model his push is bounded, a drag slows him down, and his
                                                speed cannot exceed a top speed, so that his velocity obeys a sweeping process. Without drag, the best
                                                velocity path is a heavy chain in a circular cup whose wall is the speed limit. The chain can rest on
                                                the wall only up to 60 degrees, because a wall can push but cannot pull. A dual certificate turns this
                                                picture into a proof, and bending the chain off the wall proves the converse. A straight shortcut would
                                                wrongly suggest 70.5 degrees. Drag lowers the angle, and the same arguments tell how long a runner
                                                should keep his speed. Exercises, a teaching guide and a short code complete the article.


                                          Keywords: optimal control; state constraint; sweeping process; normal cone; dual certificate; hanging chain;
                                          running.
                                          AMS Subject Classifications: 49-01, 49K15, 34A60


                                          1.    Introduction
                                          Players in team sports change direction all the time. A defender who sees a through ball must turn and
                                          chase it, and a winger who loses the ball must turn back. At top speed the question is easy to ask. Should
                                          the player keep his speed and run along a curve, or slow down, turn faster, and accelerate again? To make
                                          the question precise, fix a direction and a time t. Which turn takes the runner furthest in that direction
                                          by the time t? Reaching the new direction as soon as possible is another question, with another answer
                                          (Exercise 10.4). Figure 1 shows both choices for a turn through 90◦ . The answer is not obvious. We will
                                          see that it depends on the angle, and on the time the player has.
                                          Mathematical models of running go back to Keller [16, 17]. He described a runner by a bounded propulsive
                                          force and a resistance proportional to the velocity, and computed optimal strategies for races on a straight
                                          line. In [1, 2], the authors refined this model with the energy of the runner, and in [3] the authors studied
                                          races on a curved track. Optimal pacing is also a classical topic in the teaching of physics [22].
                                          In the plane, the direction of the velocity matters as much as its size. In [9], the authors found the fastest
                                          path of a baserunner with a bounded acceleration and no speed limit: his velocity follows catenaries, the
                                          curves of hanging chains. In football, the regions that each player reaches first are the basis of dominant
                                          regions [26] and of pitch-control models [25]. Several motion models of players have been tested on
                                          tracking data. In [21], the authors tested the drag model of [13], and in [23], the authors tested a model
                                          with a constant acceleration and a speed limit.
                                          A real runner also has a top speed. At top speed he moves like the Dubins vehicle [11], a point that moves
                                             ∗
                                               Department of Mathematics and Natural Sciences, Gulf University for Science and Technology, P.O. Box 7207, Hawally
                                          32093, Kuwait. Email: saoud.h@gust.edu.kw.
                                             †
                                               Department of Mathematics and Natural Sciences, Gulf University for Science and Technology, P.O. Box 7207, Hawally
                                          32093, Kuwait.


                                                                                                    1
at constant speed along curves of bounded curvature. Its shortest paths join circular arcs and segments,
and in [15] the author recovered them from the maximum principle. In [6], the authors solved planar
turns with a bounded acceleration and no speed limit. Our runner can also slow down, and so trade speed
for curvature. The question is when the circular arc of the Dubins vehicle remains the best turn.
With a top speed, the turning problem becomes an optimal control problem with a state constraint,
a subject that is hard to illustrate in a course. We show that here the state constraint has a simple
mechanical meaning. The best velocity path is a heavy chain resting in a circular cup. The wall of the
cup is the speed limit, and the multiplier of the constraint is the push of the wall. The other multiplier,
the price of velocity, is the tension of the chain. It measures what a change of the initial velocity is worth
(Exercise 10.18). A chain lying on the wall from the bottom can rest there only up to 60◦ (Lemma 4.1).
A dual certificate, which we prove in full in a few lines, turns this picture into a proof (Theorem 4.3).
Conversely, bending the slide inwards shows that beyond 60◦ the runner gains by leaving the speed limit
(Proposition 4.4). A straight cut would suggest 70.5◦ instead, and the gap between the two numbers is
itself a lesson.
In this model, the answer to our question depends on the time the runner has. Suppose that his velocity
makes the angle φ with the target direction. Without drag, he should slide along the speed limit at every
horizon when φ ≤ 60◦ . When 60◦ < φ < 90◦ , he should slide only up to an explicit time, and then cut
inside. When φ ≥ 90◦ , he should leave the speed limit at once (Theorem 7.1). Drag lowers both angles,
to 23.1◦ and 31.8◦ for the player of our example. If the chance that the ball comes in the next moment
never changes, a runner who does not know when it arrives should keep his speed in sharper turns. With
other laws of arrival this can fail, even when the mean arrival time is the same (Exercise 10.22).
The results come from our research paper [24], and this article is written for teaching. Everything about
slides is proved in the article or in its supplementary material, an instructor’s guide. The certificate
(Theorem 4.3) and the 60◦ rule (Theorem 4.2) are proved here, and the sliding test at every horizon, with
drag (Theorem 7.1), in the guide. From [24] we cite the existence and uniqueness of motions, the window
and the existence of the time lost. We also cite the best motion once the slide fails, and the minimum
time to a far point. Section 9 suggests how to use the article in a course, and a short code computes every
number.

                                30
                                                                          target direction
                                25
                                                                                              after 6 s
                                20

                                15
                       metres




                                                                                 keep top speed and curve
                                                                                 cut inside (best) after 6 s
                                10
                                                                                                  3.1 m
                                5

                                0
                                         start at 8.5 m/s
                                     0               10           20            30               40
                                                    metres along the target direction

Figure 1: Two ways to turn through 90◦ at top speed, for the player of our example. Dots mark every
second. The best turn slows down first, and after 6 s it is 3.1 m further along the target direction.


The layout of the article is as follows. Sections 2 to 4 present the model, the chain and the 60◦ rule.

                                                                2
Sections 5 to 7 add the drag, the time lost in a turn and the answer at every horizon, and Section 8
turns to a race for the ball. Section 9 is a guide for teaching, and Section 10 contains the exercises. The
supplementary material is an instructor’s guide, with the solutions of all the exercises, the proofs for the
case with drag and two projects. Appendix A describes the code that comes with it.


2.    A Runner as a Sweeping Process
In this section we present the model of [24] and the change of viewpoint on which the article rests.
Throughout the article, a player has a position p ∈ R2 and a velocity v ∈ R2 . He pushes with a force per
unit mass u of size at most α > 0. A drag with coefficient β ≥ 0 slows him down, and his speed cannot
exceed a top speed s > 0. We write K = B(0, s) for the disc of admissible velocities, and V = α/β for
the speed at which the drag balances the full push (V = ∞ when β = 0). We assume throughout that
                                                      s < V,                                             (S)
since otherwise the top speed never matters. The plane is no restriction: a runner in space would gain
nothing from the third dimension (Exercise 10.7).
Definition 2.1 (The law of the runner). The velocity obeys
                                      v̇ + βv + NK (v) ∋ u,              |u| ≤ α,                        (1)
where NK (v) is the normal cone of K at v: it is {0} when |v| < s, and the ray {µv : µ ≥ 0} when |v| = s
(Exercise 10.2). The position follows ṗ = v.
The law (1) is a controlled sweeping process in the sense of Moreau [20]. Below top speed it is the
classical drag law v̇ = u − βv. At top speed, the normal cone cancels the outward part of the push, and
the velocity stays in K. The operator βI + NK is maximal monotone. Readers new to this notion only
need the following consequences.
Proposition 2.2 ([24, Theorem 3.1]). (i) For every measurable push with |u| ≤ α and every v0 ∈
    K, the law (1) has a unique Lipschitz solution with v(0) = v0 .
 (ii) A Lipschitz velocity path comes from some push exactly when it stays in K and |v̇ + βv| ≤ α almost
      everywhere.
(iii) If two velocity paths have the same push, then |v(t) − v ′ (t)| ≤ e−βt |v(0) − v ′ (0)|.
Part (i) follows from the theory of maximal monotone operators [7]. Parts (ii) and (iii) are Exercises 10.5
and 10.6. By (ii), we may describe a motion by its velocity alone. We call a Lipschitz velocity path
admissible when |v| ≤ s, and its effective push w = v̇ + βv satisfies |w| ≤ α almost everywhere. The
effective push is the push minus the reaction of the speed limit.
The key observation of the article is that the position is not needed. Fix a unit vector e, the direction of
the target. Integrating ṗ = v gives, for every motion and every t ≥ 0,
                                                            ∫︂ t
                                        ⟨e, p(t) − p0 ⟩ =          ⟨e, v(τ )⟩ dτ.
                                                             0

The progress along e is therefore the area under the component of the velocity along e. To go as far as
possible along e, a runner must keep his velocity as close to se as possible, for as long as possible. In the
rest of the article we study the path of the velocity inside K. We call the time t at which the progress is
measured the horizon, and we write J(t) for the largest progress along e at the horizon t.
At first the top speed does not matter. We write A(t) = (1 − e−βt )/β, and A(t) = t when β = 0.
Proposition 2.3 ([24, Theorem 3.2(c)]). Let β > 0 and |v0 | ≤ s, and put
                                                     1 V − |v0 |
                                              t∗ =     ln        .
                                                     β    V −s

                                                        3
For
 (︁
    0 ≤ t )︁≤ t∗ , the set of positions reachable at time t is the disc with centre p0 + A(t)v0 and radius
V t − A(t) .
This is Exercise 10.10. Before t∗ , no push can bring the speed above s, so the speed limit is invisible,
and the reach is the drag disc of [5, 13]. In our examples we use the player of [24], with s = 8.5 m/s,
α = 7 m/s2 and β = 0.7 s−1 , so that V = 10 m/s. For comparison we also use a runner without drag,
with s = 8 m/s and α = 4 m/s2 . From rest, the window of the first player is t∗ = 2.71 s.


3.    The Velocity Path Is a Hanging Chain
In this section the drag is zero, β = 0. By Proposition 2.2, the admissible velocity paths are∫︁ then the
paths in K that move with speed at most α. We look for the one that maximizes the progress 0t ⟨e, v⟩ dτ
along e at a fixed time t.
Think of the velocity path as a chain whose links are labelled by time. The link of the time τ sits at
v(τ ), at the distance ℓ = ατ from the first link along the chain, so the chain has length αt. Two links at
the distance dℓ along the chain are at most dℓ apart in the plane, because |v̇| ≤ α. They may be closer,
so the chain may fold or pile up, but it cannot stretch. We call such a chain relaxed. Give it the weight
1/α per unit length, and let gravity pull along e. The potential energy of the link of the time τ is then
−⟨e, v(τ )⟩ dτ , so the energy of the chain is minus the progress. Where the chain piles up at one point,
the velocity stays there: the runner runs straight.
Proposition 3.1 ([24, Corollary 5.5]). Let β = 0. Maximizing the progress along e at time t over
admissible velocity paths from v0 is the problem of finding the position of least energy of a relaxed heavy
chain. The chain has length αt and weight 1/α per unit length. It has one end at v0 , and lies in the cup
K under gravity in the direction e.
The proof is the description above. The next statement goes back to [9].
Proposition 3.2 ([9], [24, Corollary 5.5]). Where the chain does not touch the wall, it is a catenary
whose axis points along e, or a segment parallel to e.
Exercise 10.14 derives this shape for the free arcs of a motion that Theorem 4.3 certifies, and Exer-
cise 10.21(b) derives it from a first variation. Without the cup, this is the picture of [9]. The cup, that
is, the top speed, adds a wall on which the chain can rest. The next section asks where it can rest.

                                                                                                    (b)
                         (a)                                             1.0
                                            push of the wall / weight




                                                                         0.5
          gravity
                                                                         0.0
                               60 ±                                                beyond 60 ± the wall
                                                                        ¡0.5        would have to pull

                                                                        ¡1.0
                                                                               0           30           60           90
                                                                                   angle from the bottom (degrees)

Figure 2: (a) Without drag, the best velocity path is a heavy chain in a cup whose wall is the speed limit.
It rests on the wall near the bottom and hangs freely above. (b) The push of the wall on a chain lying on
it from the bottom, divided by the weight per unit length. It vanishes at 60◦ .


                                                                               4
4.    The 60◦ Rule
Section 3 turned the best velocity path into a heavy chain. In this section we ask where the chain can
rest on the wall, and we prove the 60◦ rule for a completed turn. We start with a computation of classical
statics.
Lemma 4.1 (A chain on the wall of a cup). A perfectly flexible uniform chain, of weight q per unit
length, lies on the inside of a smooth circle of radius s, from the bottom up to the angle θ1 . Gravity points
towards the bottom. Its bottom end carries no tension, and at θ1 it may continue or be held, the pull being
tangent to the circle. Then at the angle θ ∈ [0, θ1 ] its tension is T (θ) = qs(1 − cos θ), and the push of the
wall towards the centre, per unit length, is
                                            N (θ) = q(2 cos θ − 1).
Since a wall can push but not pull, this is possible only if θ1 ≤ 60◦ .
Proof. The proof balances the forces on a short piece of chain, first along the circle and then across it.
Step 1. At the angle θ from the bottom, the point of the circle is s(sin θ, − cos θ). The unit tangent is
t̂ = (cos θ, sin θ), the inward normal is n̂ = (− sin θ, cos θ), and dt̂/dℓ = n̂/s, where ℓ is the arc length.
Step 2. A short piece of chain is in equilibrium, so d(T t̂)/dℓ+q(0, −1)+N n̂ = 0. Since the wall is smooth,
it acts only along n̂. Moreover q(0, −1) = −q sin θ t̂ − q cos θ n̂.
Step 3. The tangential part gives dT /dℓ = q sin θ. With dℓ = s dθ and T (0) = 0, we obtain T (θ) =
qs(1 − cos θ).
Step 4. The normal part gives T /s − q cos θ + N = 0, so N = q cos θ − q(1 − cos θ) = q(2 cos θ − 1).
Step 5. Therefore N ≥ 0 on [0, θ1 ] exactly when cos θ1 ≥ 1/2, that is, θ1 ≤ 60◦ .                           ■
The push of the wall weakens as the chain rises. The tension pulls the chain inwards more and more,
while gravity presses it against the wall less and less. At 60◦ the two balance, and above it the wall would
have to pull. Figure 2(b) shows N .
Theorem 4.2 (The 60◦ rule). Let β = 0 and ω = α/s. Consider a runner at top speed whose velocity
makes the angle φ ∈ [0, 180◦ ) with e. Let him slide along the speed limit until his velocity points along e,
and then run straight. If φ ≤ 60◦ , this motion is the only one that goes furthest along e, for every horizon
t ≥ φ/ω. If φ > 60◦ , it is not optimal for these horizons.
Lemma 4.1 explains the number 60◦ . A runner who slides has a velocity path lying on the wall of the
cup, with its end piled at the bottom, where the velocity is se. The wall can carry this chain only up to
60◦ . We prove the first part of Theorem 4.2 below with a dual certificate, and the second part with a
first variation (Proposition 4.4). When φ > 60◦ , the best runner in fact first cuts inside, and so starts by
slowing down [24, Corollary 6.2].
The certificate works like a Lagrange multiplier. It uses two functions of time, the price of velocity λ and
the price of the speed limit η. When they satisfy three conditions, an integration by parts shows that no
motion makes more progress than the candidate.
Theorem 4.3 (Dual certificate). Let v ∗ be an admissible velocity path on [0, t] from v0 , with effective
push w∗ . Assume that a Lipschitz function λ : [0, t] → R2 and a bounded measurable function η : [0, t] →
R2 satisfy, at almost every time,
  (i) λ̇ = βλ − e + η, with λ(t) = 0,
 (ii) η ∈ NK (v ∗ ),
(iii) ⟨λ, w∗ ⟩ = α|λ|.
Then no admissible velocity path from v0 makes more progress along e at the horizon t than v ∗ . If, in
addition, η does not vanish at almost every time when λ does, then v ∗ is the only path that makes this
progress.

                                                      5
Proof. Let v be admissible from v0 , with effective push w = v̇ + βv. By (i), and since λ(t) = 0, an
integration by parts gives
                ∫︂ t                 ∫︂ t                                            ∫︂ t                 ∫︂ t
                       ⟨e, v⟩ dτ =          ⟨βλ + η − λ̇, v⟩ dτ = ⟨λ(0), v0 ⟩ +             ⟨λ, w⟩ dτ +          ⟨η, v⟩ dτ.   (2)
                 0                    0                                                0                   0

Now ⟨λ, w⟩ ≤ α|λ|, because |w| ≤ α. By (ii), η is zero or a nonnegative multiple of v ∗ , with |v ∗ | = s, so
⟨η, v⟩ ≤ s|η|.∫︁ For v = v ∗ both inequalities are equalities, by (iii) and (ii). So the progress of v is at most
⟨λ(0), v0 ⟩ + 0t (α|λ| + s|η|) dτ , which is the progress of v ∗ .
Suppose now that v is also a maximizer. Then both inequalities are equalities almost everywhere. Where
λ ̸= 0, this forces w = αλ/|λ| = w∗ . Where λ = 0, we have η ̸= 0, and ⟨η, v⟩ = s|η| forces v = sη/|η| = v ∗ .
Let d = v − v ∗ . On the first set d˙ = −βd almost everywhere. On the second set d = 0. At a point of this
set that is not isolated and where d is differentiable, d˙ is a limit of difference quotients between zeros of
d, so d˙ = 0. The isolated points are countable, so d˙ = 0 = −βd almost everywhere on the second set too.
Since d(0) = 0, we get d = 0.                                                                               ■
Proof of the first part of Theorem 4.2. Let φ ≤ 60◦ and t ≥ φ/ω. On the slide, the angle of the velocity
is θ = φ − ωτ . Let ν(θ) be the unit vector at the angle θ from e, and t̂(θ) the unit tangent in the direction
of the turn, so that v ∗ = sν(θ) and w∗ = v̇ ∗ = αt̂(θ). On the slide we take

                                               1 − cos θ
                                       λ=                t̂(θ),           η = (2 cos θ − 1) ν(θ),
                                                  ω
and on the straight run we take λ = 0 and η = e. Then λ is Lipschitz, vanishes at t, and is continuous at the
end of the slide. A direct differentiation gives λ̇ = −e + (2 cos θ − 1)ν(θ) on the slide (Exercise 10.16), and
λ̇ = 0 = −e + e on the straight run, so (i) holds. Condition (ii) holds because 2 cos θ − 1 ≥ 2 cos φ − 1 ≥ 0
on the slide, and v ∗ = se on the straight run. On the slide, w∗ is a nonnegative multiple of λ, so (iii)
holds. Finally λ = 0 only on the straight run and at one instant, and there η ̸= 0. By Theorem 4.3, the
slide is the only optimal motion.                                                                             ■

Why 60◦ , and not 70.5◦ .            To see that the slide fails beyond 60◦ , we bend it inwards.
Proposition 4.4 (Bending a slide without drag). Let β = 0, v0 = sν(φ) and t > 0, and let
ϑ = max(φ − ωt, 0) be the angle where the slide ends. For a smooth h ≥ 0 that vanishes near ϑ and near
φ, bend the slide to the curve (s − εh(θ)) ν(θ), and follow it with |v̇| = α. Use the time saved to slide on,
or to run straight if ϑ = 0. Then the progress at the horizon t changes by
                                                   ∫︂ φ
                                              εs
                                            −             h(θ) (2 cos θ − cos ϑ) dθ + O(ε2 ).                                 (3)
                                              α     ϑ

Proof. Write cε (θ) = (s − εh(θ))ν(θ).        Without )︁drag, time is arc length divided   by α. The bent curve
has the length element |c′ε | dθ = s − εh + O(ε2 ) dθ, so it saves the time (ε/α)           dθ + O(ε2 ). Along it,
                                     (︁                                                ∫︁
                                                                                          h
⟨e, cε ⟩|c′ε | = (s − εh)2 cos θ + O(ε2 ), so its progress changes by −(2εs/α) h cos θ dθ ∫︁+ O(ε2 ). The time
                                                                                 ∫︁

saved is spent near the angle ϑ, where ⟨e, v⟩ = s cos ϑ + O(ε), and it adds (εs/α) cos ϑ h dθ + O(ε2 ). The
sum is (3).                                                                                                     ■
Proof of the second part of Theorem 4.2. Let φ > 60◦ and t ≥ φ/ω, so that ϑ = 0. Take h ≥ 0, not zero,
supported in (60◦ , φ), where 2 cos θ − 1 < 0. By (3), the bent motion makes more progress than the slide
for small ε > 0.                                                                                       ■
The factor 2 cos θ − cos ϑ is the price of the speed limit in the certificate, and for ϑ = 0 it is the push of
the wall in Lemma 4.1. Where the wall would have to pull, bending the chain off the wall gains progress.
The bent motion still starts by sliding. So it shows that the slide is not optimal, but not what the best
motion does.


                                                                      6
A straight cut is a tempting alternative. Replacing the arc of angles [φ − ψ, φ] by its chord changes the
progress of a completed turn by
               s2 (︂                                              )︁)︂ s2 ψ 3
                     ψ − 2 sin ψ2 − 2 cos φ − ψ2 sin ψ2 1 − cos ψ2 =          (1 − 3 cos φ) + O(ψ 4 )
                                         (︁     )︁     (︁
               α                                                       24 α
(Exercise 10.21). Short straight cuts therefore detect the failure of the slide only beyond arccos(1/3) ≈
70.5◦ , although it fails from 60◦ on. A family of trial paths can detect an improvement and still miss the
point where optimality is lost. The best cuts bend towards se: their free parts are catenaries (Proposi-
tion 3.2).
Remark 4.5 (The certificate is the statics of the chain). On the slide, |λ| = s(1 − cos θ)/α is the
tension T of Lemma 4.1 for the chain of Section 3, of weight 1/α per unit length in a cup of radius s. The
size of η is α times the push N of the wall. Condition (i) is the balance of forces on the chain, λ(t) = 0
says that the free end carries no tension, and (ii) says that the wall can push but not pull. The price η is
not a force on the runner, however. Along the slide the effective push w∗ has size α and keeps the runner
at top speed by itself. A runner who pushes with w∗ needs no reaction from the speed limit. Still, η lies
in NK (v ∗ ), the normal cone that drives the law (1). So one normal cone carries both the reaction in the
law of motion and the multiplier of the optimization problem. In the chain picture, it is the wall.
Remark 4.6 (Certificate and maximum principle). Conditions (i)–(iii) are those of the maximum
principle for problems with state constraints, in the form where the constraint is adjoined directly [14].
Condition (i) is the adjoint equation, and η is the multiplier of the constraint |v| ≤ s. Condition (ii) says
that it acts only when the constraint is active, and with the right sign. Condition (iii) is the maximum
condition. In general the multiplier is a measure, and the conditions are only necessary. Here the dynamics
is linear and the constraints are convex, so they are also sufficient, as in the theorems of Mangasarian and
of Arrow and Kurz [4, 18]. This is why a certificate proves optimality.
The two prices deserve their names. As multipliers usually do, they measure the sensitivity
                                                                                 ∫︁ t
                                                                                            of the optimal
value. The price λ(0) bounds what a change of the initial velocity is worth, and 0 |η| dτ bounds what a
higher top speed is worth (Exercise 10.18).


5.    Drag Lowers the Threshold
The 60◦ rule concerns a runner without drag. In this section the drag is positive, β > 0. At top speed
the push must compensate the drag along the velocity, and only the rest can turn it. Precisely, at top
speed the effective push has the component βs along v (Exercise 10.3). Since its size is at most α, its
component across v is at most                  √︂
                                               a⊥ =      α 2 − β 2 s2 ,
and the velocity turns at the rate at most ω = a⊥ /s. We write k = βs/a⊥ for the drag ratio. It is the
ratio of the push spent against the drag to the push left for turning. We also write γ ∈ (0, 90◦ ] for the
angle with cos γ = βs/α. It is the angle between a velocity sν(θ) at top speed and the push that turns it
fastest. We call this push the sliding push, u∗ (θ) = βs ν(θ) + a⊥ t̂(θ), with ν and t̂ as in Section 4. Its size
is α.
Proposition 5.1 (The threshold with drag [24, Corollaries 5.4 and 6.2]). Consider a runner at
top speed whose velocity makes the angle φ ∈ [0, 90◦ ) with e. Let him slide along the speed limit until his
velocity points along e, and then run straight. This motion is the only way to go furthest along e at every
horizon t ≥ φ/ω if and only if φ ≤ φ∗ (k). Here
                                                       k2 + 1                k
                               φ∗ (k) = arccos √︁     2     2   2
                                                                  − arctan 2   .
                                                    (k + 2) + k           k +2
In particular φ∗ (0) = 60◦ .

                                                         7
The “if” part follows from Theorem 4.3, as for Theorem 4.2, and the “only if” part from Proposition 7.2
below. On the slide, the price of the speed limit is M (θ, 0) ν(θ) [24, Lemma 5.1], where

                            M (θ, ϑ) = (k 2 + 2) cos θ − k sin θ − (k 2 + 1) cos ϑ,                      (4)

and φ∗ (k) is the zero of M (·, 0) (Exercise 10.15). Without drag, M (θ, 0) = 2 cos θ − 1.
Example 5.2. For the player of our example, a⊥ = 3.6875 m/s2 , ω = 0.434 s−1 and k = 1.614, so that
φ∗ (k) = 23.06◦ and γ = 31.79◦ . The threshold falls as the drag ratio grows, and the open circles of
Figure 4 mark it for several values of k.
The drag lowers the threshold because a runner at top speed spends part of his push against the drag.
The part left for turning is smaller, so turning at top speed is slower, and cutting inside pays earlier.


6.    The Price of a Turn
In this section we measure a turn by the time it costs. A runner already at top speed along e gains st in
the time t, and nobody gains more.
Definition
       (︁
           6.1 (Time)︁
                          lost). The time lost by a motion whose progress at the horizon t is P (t) is
limt→∞ t − (︁P (t)/s . The
                       )︁
                             time lost in turning from the velocity v0 towards e is the least of these,
∆ = limt→∞ t − J(t)/s .
The limit exists, and J(t) = s(t − ∆) for all large t [24, Theorem 6.1], where ∆ is called the turning lag.
So in the long run the best runner trails a runner who was already at top speed along e by the distance
s∆.
Sliding through the angle φ at top speed, then running straight, loses (φ − sin φ)/ω [24, Corollary 5.4],
which is about φ3 /(6ω) for small angles (Exercise 10.8). By Proposition 5.1, this is ∆ exactly when
φ ≤ φ∗ .
Without a speed limit the answer is different. Consider the drag law alone, and a runner at the speed
V whose velocity
              (︁
                   makes
                       )︁
                          the angle φ with e. His reach at the time t is the disc with centre p0 + A(t)v0
and
  (︁
     radius)︁V t − A(t) (Exercise 10.10, with no window). Its support in the direction e is A(t)V cos φ +
V t − A(t) , while a runner already heading along e at the speed V covers V t. So the turn costs him the
time A(t)(1 − cos φ), and (1 − cos φ)/β in the long run. For small angles this is about φ2 /(2β).
So small turns cost the cube of the angle with a speed limit, and its square without. Figure 3(b) shows
this difference, and Figure 3(a) shows the time lost in a turn of any angle.
Example 6.2. For the player of our example, the best turn at top speed loses 0.02 s at 23◦ , 0.18 s at
45◦ and 0.95 s at 90◦ . It loses 1.84 s at 135◦ and 2.22 s for a reversal [24, Section 6.1]. The turn through
90◦ costs as much as a start from rest (Exercise 10.1): both lose 0.95 s, and they differ by less than
0.001 s. Keeping top speed would cost 1.32 s at 90◦ and 3.80 s at 135◦ . For the runner without drag of
Section 2, the best turn through 90◦ loses 1.137 s, against 1.142 s for keeping top speed. A reversal loses
4 s (Exercise 10.9). Cutting inside pays much more with drag than without.


7.    How Long Should a Runner Slide?
The 60◦ rule concerns a completed turn. A runner rarely has that much time, since a pass is often met
within a second. In this section we answer the question at every horizon. Throughout, v0 = sν(φ) is a
velocity at top speed, θt = max(φ − ωt, 0) is the angle reached by sliding for the time t, and M is the
function (4).
Theorem 7.1 (The sliding horizon). Let 0 < φ ≤ 180◦ and t > 0. At the horizon t, sliding, and then
running straight if the slide ends before t, is optimal exactly when M (φ, θt ) ≥ 0, and it is then the only


                                                      8
                          4                                                                     10¡1
                                   keep top speed                                                            (b)
                                   best turn
          time lost (s)   3                                                                     10¡2




                                                                                time lost (s)
                                                                                                10¡3
                          2
                                  23 ±
                                                                                                10¡4
                          1
                                                                                                10¡5               with speed limit (slope 3.00)
                                                                        (a)                                        without (slope 2.00)
                          0
                              0          45        90        135          180                          100                       101
                                         turning angle (degrees)                                               turning angle (degrees)

Figure 3: (a) The time lost in a turn at top speed, for the player of our example. Below 23◦ , keeping top
speed is the best turn. Figure 2 of [24] shows the time lost from other initial speeds. (b) Small turns: the
time lost grows like the cube of the angle with a speed limit, and like its square without one (drag law,
runner at the speed V ).


optimal motion. Hence the runner should slide at every horizon if φ ≤ φ∗ , exactly up to the horizon
                                                            1 (︂            (k 2 + 2) cos φ − k sin φ )︂
                                             tslide (φ) =        φ − arccos
                                                            ω                        k2 + 1
if φ∗ < φ < γ, and at no horizon if φ ≥ γ.
Idea of the proof. When M (φ, θt ) ≥ 0, the certificate of Section 4 still works. On the slide, the price of the
speed limit is M (θ, θt ) ν(θ), and Exercise 10.17 carries this out without drag. When M (φ, θt ) < 0, bending
the slide near its start gains progress, by Proposition 7.2 below. The full proof is in the supplementary
material.
In [24, Corollary 7.3], the converse is proved from the structure of all optimal motions. The first variation
used in the guide needs none of it.
The answer has three regimes. Small turns are made at top speed whatever the horizon. Turns between
φ∗ and γ start at top speed, but a runner with more than tslide (φ) to spare should cut inside. Beyond γ
the runner should leave the speed limit at once. He could still slide, since the sliding push βsν + a⊥ t̂ has
size exactly α at every heading. What changes at γ is the best push. A push αe straight at the target
gives the velocity the radial acceleration α cos φ − βs, which is negative beyond γ. There, the runner
can put his whole push towards the target without being held back by the speed limit. Without drag,
φ∗ = 60◦ and γ = 90◦ .
The converse rests on bending the slide, as in Section 4. With drag, the speed along a bent path is no
longer constant. The main step is to find how fast the runner can follow it.
Proposition 7.2 (Bending a slide). Let v0 = sν(φ), t > 0 and ϑ = θt . For a smooth h ≥ 0 that
vanishes near ϑ and near φ, bend the slide to the curve (s − εh(θ)) ν(θ), and follow it with an effective
push of size α. Use the time saved to slide on, or to run straight if ϑ = 0. Then the progress at the
horizon t changes by
                                    εs φ
                                        ∫︂
                                  −         h(θ) M (θ, ϑ) dθ + O(ε2 ).
                                    a⊥ ϑ
The proof follows that of Proposition 4.4, with one new step. A push of size α now fixes the time spent
per unit of angle along the bent curve, through a quadratic equation that is expanded in ε. The details

                                                                          9
are in the supplementary material.
Without drag, a⊥ = α and M (θ, ϑ) = 2 cos θ − cos ϑ, which gives Proposition 4.4. So one function, the
price of the speed limit, certifies the slide where it is nonnegative and shows how to beat it where it is
negative.
Proposition 7.2 decides when the slide is optimal, but not what the best motion does once it fails. In [24,
Theorem 7.2], we answer this question for every initial velocity and every horizon. The best motion is
unique. For short horizons, it is the full push αe, as long as this push keeps the speed within the limit.
For longer horizons, it has at most three parts: an arc inside the disc, a slide along the speed limit, and a
straight run at the velocity se. Without drag, the arc is a catenary or a segment (Proposition 3.2). The
longer the horizon, the closer to e the slide ends. One step of the proof is the comparison of Exercise 10.20.
Example 7.3. For the player of our example, φ∗ = 23.1◦ and γ = 31.8◦ . For a turn of 25◦ at top speed,
sliding is best only when the runner has at most tslide = 0.43 s, and for a turn of 30◦ at most 0.08 s. For
the runner without drag of Section 2, tslide equals 1.14 s at 65◦ , 0.56 s at 75◦ and 0.36 s at 80◦ . Just
after tslide the gain from cutting inside is tiny: 4 × 10−8 m at the horizon 1.5 tslide for the example player
turning by 25◦ . Figure 4 shows tslide for several drag ratios.


                                      1.0                                                k=0
                                                                                         k = 0:5
                                                                                         k=1
                                      0.8                                                k = 1:61 (example)
                       ! tslide (')




                                      0.6

                                      0.4

                                      0.2

                                      0.0
                                               20      30     40       50      60      70       80      90
                                            angle ' between the velocity and the target direction (degrees)

Figure 4: The horizon up to which a runner at top speed should slide, times ω, against the angle between
his velocity and the target direction. Each curve starts just above φ∗ (k), where tslide tends to φ∗ /ω (open
circle, a limit from above). At φ∗ itself and below, sliding is optimal at every horizon. Each curve ends
at γ(k), beyond which sliding is optimal at no horizon.


Theorem 7.1 assumes that the runner knows his horizon. If the ball arrives at an exponentially distributed
time, the threshold lies strictly between φ∗ and γ. It is closer to γ the sooner the ball is expected
(Exercise 10.22).
A runner at top speed should therefore first slide towards any direction less than 90◦ away, at least for
short horizons. In the pursuit–evasion game of [27], by contrast, the pursuer keeps a constant velocity
once he reaches top speed. The supplementary material compares the two answers.


8.    Who Reaches the Ball First
So far the runner chased a fixed direction. In this section he chases a moving ball, and we model a pass
as in [24]. The ball leaves b0 at the time 0 with the speed σ in the direction of the unit vector eb , and
friction κ > 0 slows it down:
                                                    σ (︁
                                        b(t) = b0 + 1 − e−κt eb .
                                                               )︁
                                                                                                        (5)
                                                    κ

                                                                      10
Definition(︁
             8.1 (First
                   )︁
                         touch [8, 24]). A player with reach radius r > 0 can touch the ball at the time
t when d b(t), R(t) ≤ r. Here R(t) is his reach, the set of his possible positions at the time t. His first
touch is the smallest such time.
Who wins a race for the ball depends on how each player is running, and a model that turns players
instantly can get it wrong. Consider two defenders and a pass along the line of e.
Example 8.2 (The farther defender). Let β = 0, let the ball (5) start at the origin with eb = e and
0 < σ ≤ s, and let both defenders have no delay. The near defender starts at −ae with the velocity −se,
running away from the ball. The far defender starts at −be with the velocity se, where r < a < b. Then
the far defender touches the ball first if b − a < 2s2 /α, and the near defender does if b − a > 2s2 /α. They
touch it at the same time if b − a = 2s2 /α.
Here is why. Let x(t) be the largest coordinate along e that a player can have at the time t, and
B(t) = (σ/κ)(1 − e−κt ) the coordinate of the ball. While x(t) < B(t) − r, every reachable point lies
more than r behind the ball, so the player cannot touch it. At the first time when x(t) = B(t) − r,
the point x(t)e is reachable by a motion along the axis, and it is at the distance r from the ball. So
the first touch is the first time when x(t) = B(t) − r. For the far defender, x(t) = −b + st. For the
near defender, ⟨e, v⟩ grows at the rate at most α and never exceeds s, so ⟨e, v(τ )⟩ ≤ min(−s + ατ, s),
and pushing straight back attains this bound. Hence x(t) = −a − st + αt2 /2 ≤ −a for t ≤ 2s/α, and
x(t) = −a + st − 2s2 /α afterwards. Since a > r and B ≥ 0, the near defender cannot touch the ball
before 2s/α. Let F (t) = st − B(t), which increases strictly from F (0) = 0 because σ ≤ s. Then the far
defender touches the ball when F (t) = b − r, and the near defender when F (t) = a − r + 2s2 /α. The
smaller threshold is reached first, and both are reached at the same time when b − a = 2s2 /α.
Only the first crossing matters. Later the whole reach of a player can pass the ball, and he can then no
longer touch it. Neither the friction nor the reach radius enters the criterion. The distance 2s2 /α is what
the near defender gives away by facing the wrong way, and it is large: 32 m for the runner without drag
of Section 2. With drag, the reversal of the example player costs 2.22 s (Example 6.2), about 19 m at top
speed. An arrival time that turns players instantly would always declare the near defender the winner.
Remark 8.3 (Pitch control is optimistic). Pitch-control models [25, 26] need the time a player takes
to reach a point X. A simple choice keeps the velocity during the reaction delay δ and then runs straight
at top speed. It gives δ + |X − c0 |/s, with c0 = p0 + δv0 . No motion does better at a point that the
player does not pass during his delay (Exercise 10.19). Far away, the true time is longer by the time lost
in turning towards X, up to an error of order 1/|X| [24, Theorem 8.3]. Near a player at rest, the true
time grows like the square root of the distance (Exercise 10.13).


9.    Using the Article in a Course
The article suits an advanced undergraduate or a first graduate course in optimal control, convex analysis
or mathematical modelling. The prerequisites are linear differential equations, the normal cone and the
support function of a disc, Lagrange multipliers, and the first variation of an integral. The proofs use
integration by parts for Lipschitz functions and one fact about their zero sets, proved in the text.
We suggest three lectures. The first covers Sections 2 and 3: the law of the runner, progress as an area, the
window and the chain, with Exercises 10.1–10.4, 10.7 and 10.10. The second covers Section 4: the statics
of the chain, the certificate, the bending argument and the trap of straight cuts, with Exercises 10.14,
10.16, 10.18 and 10.21. The third covers Sections 5–8: drag, the time lost, the sliding horizon and the race
for the ball, with Exercises 10.8, 10.11, 10.17, 10.12 and 10.13. A shorter course can stop after Section 4.
Exercise 10.22 suits a project for a strong student. It changes the question, and its answer uses all three
lectures.
The code turns the article into a computational project. Students can recompute the figures, change


                                                     11
the player, and compare the sliding horizon of Theorem 7.1 with a simulation of the turn. They can
also predict the outcome of Example 8.2 before reading the argument. A longer project confronts the
two laws of small turns of Section 6, the cube with a speed limit and the square without, with tracking
data [21, 23].
Two further projects suit strong students. In the first, drag enters the race of Example 8.2, and the speed
of the pass can then decide the winner. The second replaces the disc of velocities by an ellipse, which
separates the two sources of the 60◦ rule. Both are described in the supplementary material.


10.     Exercises
The exercises go from warm-up to challenge. Their solutions are in the supplementary material, an
instructor’s guide, and the code of Appendix A prints every number used below.

Warm-up.
Exercise 10.1 (A straight start). (a) Without drag, a runner starts from rest and pushes straight
along e. When does he reach top speed, and how much time has he lost at a time t ≥ s/α against a
runner already at top speed along e? (b) With drag, when does he reach top speed, and how much time
has he lost after that?
Exercise 10.2 (The normal cone of the speed disc). Show that NK (v) = {0} when |v| < s, and
NK (v) = {µv : µ ≥ 0} when |v| = s. What does the law (1) do with a push that points outwards at top
speed?
Exercise 10.3 (Turning at top speed). At top speed the velocity can only rotate. √︁        Show that the
effective push v̇+βv has the component βs along v, and that the fastest turning rate is ω = α2 − β 2 s2 /s,
reached by a push that needs no reaction.
Exercise 10.4 (Fastest alignment or most ground?). Let v0 = sν(φ) with 0 < φ ≤ 180◦ . (a)
Find the least time in which the runner can reach the velocity se, if he may slow down. Show that
the best velocity
            (︁
                   path )︁is the chord from v0 to se, also with drag, and that it takes the time Talign =
(2/β) arsinh k sin(φ/2) , or (2s/α) sin(φ/2) without drag. (b) Show that Talign < φ/ω. (c) Without drag
and for φ = 60◦ , compare the time lost by the chord, followed by the straight run, with the time lost by
the slide. Two coaches who agree on the dynamics can recommend different turns. Which question does
each one answer?

Core.
Exercise 10.5 (Top speed in a sweeping process). At top speed, write the reaction as n = µv/s
with µ ≥ 0. Using ⟨v, v̇⟩ = 0, show that |v̇ + βv|2 = |u|2 − 2µβs − µ2 ≤ α2 . Deduce Proposition 2.2(ii).
Exercise 10.6 (Two runners with the same push). Prove Proposition 2.2(iii).
Exercise 10.7 (A runner in space). Let positions and velocities lie in R3 , let K be the ball of radius
s centred at 0, and let the pushes have size at most α. Let Σ be a plane through 0 containing v0 and
e. (a) Show that the orthogonal projection onto Σ maps every admissible velocity path from v0 to an
admissible velocity path from v0 with the same progress along e. (b) Deduce that the third dimension
does not increase the best progress along e, and that a best motion in Σ is a best motion in R3 .
Exercise 10.8 (The price of a slide). Show that sliding through the angle φ at top speed, then running
straight, loses (φ − sin φ)/ω. Compute the time lost by the player of our example when he slides through
23◦ .
Exercise 10.9 (The reversal). Without drag, a runner at top speed must reverse. Show that ⟨e, v(τ )⟩ ≤
min(−s + ατ, s), deduce that pushing straight back is the best turn, and compute the time lost.


                                                    12
Exercise 10.10 (The drag disc and the window). For the drag law without speed (︁limit, show      )︁
                                                                                                     that
the positions reachable at the time t form the disc with centre p0 + A(t)v0 and radius V t − A(t) . Then
prove Proposition 2.3, and compute t∗ for the player of our example from rest and from 5 m/s.
                                                                                       (︁                       )︁
Exercise 10.11 (The sliding horizon). Without drag, show that tslide (φ) = φ − arccos(2 cos φ) /ω
for 60◦ < φ < 90◦ . Compute it for s = 8 m/s, α = 4 m/s2 and φ = 75◦ , and find its limits as φ → 60◦
and as φ → 90◦ .
Exercise 10.12 (First touch during the window). Let β > 0,⃓ let the player start⃓ without (︁delay, and
let t∗ be as in Proposition 2.3. Show that, if some t ≤ t∗ satisfies ⃓b(t) − p0 − A(t)v0 ⃓ ≤ r + V t − A(t) ,
                                                                                                           )︁

then the first such t is the first touch. A player at rest at the origin has the parameters of our example
and r = 1 m. He faces a pass from (−12, 5) m at 12 m/s along the first axis, with κ = 0.35 s−1 . Compute
his first touch, and that of a player who would reach top speed at once.
Exercise 10.13 (The time to reach a nearby point). Let β = 0, and let a runner start at rest at p.
Let X be a point at the distance d ≤ s2 /(2α) from p. (a) Show that he cannot reach X before the time
√︁
   2d/α, and that pushing straight towards X reaches it at this time. (b) Deduce that the minimum time
to reach X, as a function of the starting point p of a runner at rest, is not Lipschitz near X. (c) Can any
push change the distance from a runner at rest to X at a positive rate? Explain how the answer forces
the behaviour found in (b).

Advanced.
Exercise 10.14 (The free parts are catenaries). Let β = 0, and consider a motion certified by
Theorem 4.3. On an arc where it does not touch the wall, show that λ̇ = −e, and that the effective push
is αλ/|λ| wherever λ ̸= 0. Deduce that such an arc is a catenary with axis along e, or a segment parallel
to e.
Exercise 10.15 (The threshold with drag). For a slide ending along e, the price of the speed limit is
M (θ, 0) ν(θ), with M as in (4), for 0 ≤ θ < 90◦ [24, Lemma 5.1]. Show that M (·, 0) has exactly one zero
in (0, 90◦ ), positive before it and negative after, and that this zero is φ∗ (k). Check 23.06◦ for the player
of our example.
                                                                                            (︁             )︁
Exercise 10.16 (The price of velocity on a slide). Let β = 0. Show that λ = (1 − cos θ)/ω t̂(θ),
with θ = φ − ωτ , satisfies λ̇ = −e + (2 cos θ − 1) ν(θ).
Exercise
      (︁
           10.17 (Certify)︁
                             a short slide). Let β = 0 and t < φ/ω, so that θt = φ − ωt > 0. Show that
λ = (cos θt − cos θ)/ω t̂(θ) and η = (2 cos θ − cos θt ) ν(θ) satisfy the conditions of Theorem 4.3 when
2 cos φ ≥ cos θt . Deduce the first part of Theorem 7.1 without drag.
Exercise 10.18 (What the prices are worth). Let v ∗ be a motion from v0 that is certified by λ and
η as in Theorem 4.3 at the horizon t, and let J(v0 ) be its progress.
 (a) Show that the best progress J(v0′ ) from any v0′ ∈ K at the horizon t satisfies J(v0′ ) ≤ J(v0 ) +
     ⟨λ(0), v0′ − v0 ⟩. Deduce that if J is differentiable at a velocity v0 with |v0 | < s, its gradient there is
     λ(0).
 (b) A faster runner has the top speed s′ > s, and ∫︁the same α and β. Show that his best progress from
     v0 at the horizon t is at most J(v0 ) + (s′ − s) 0t |η| dτ .
 (c) ∫︁Let β = 0, v0 = sν(φ) with φ ≤ 60◦ , and t ≥ φ/ω. For the slide of Theorem 4.2, compute λ(0) and
        t                                                2          ◦
        0 |η| dτ . Evaluate them for s = 8 m/s, α = 4 m/s , φ = 45 and t = 6 s, and explain them to a
     coach.
 (d) Let β = 0 and φ ≤ 60◦ , and consider the short slide of Exercise 10.17. Show that H = ⟨e, v⟩ + α|λ|
     is constant along it, equal to s cos θt , and that the best progress grows with the horizon at the rate
     s cos θt . In the chain picture, what does the constancy of H say about the tension?
Exercise 10.19 (Pitch control is optimistic). Prove the lower bound of Remark 8.3, and explain why


                                                      13
it fails at a point that the player passes during his delay.
Exercise 10.20 (Same end, same time). Let two motions from v0 be optimal at their horizons t1 ≤ t2 ,
and let both end at the same velocity v̄ with |v̄| = s. Suppose that ⟨e, v⟩ < ⟨e, v̄⟩ along the second motion
before t2 . Show that t1 = t2 . Why is the last assumption needed?

Challenge.
Exercise 10.21    (The best
              ∫︁ (︁        )︁
                              turn is a shortest path). Let β = 0, so that ω = α/s. For a curve c in
K, let W (c) = c s − ⟨e, x⟩ dℓ(x) be its length weighted by the distance to the line ⟨e, x⟩ = s.
 (a) A motion moves its velocity along a curve c from v0 to se with |v̇| = α, and then keeps the velocity
     se. The curve has the length L, and the motion follows it in the time L/α ≤ t. Show that its
     progress at the time t is st − W (c)/α. So, among these motions, the best turn is a shortest path
     from v0 to se in K for W .
 (b) Show that the free parts of the shortest paths are catenaries.
 (c) Let v0 = sν(φ). Replace the arc of angles [φ − ψ, φ] of the slide by its chord, and derive the change
     of progress stated in Section 4. Why do short straight cuts pay only beyond arccos(1/3), while bent
     cuts pay beyond 60◦ ?
Exercise 10.22 (The runner who does not know when the ball arrives). A defender rarely knows
when the pass will come. Suppose that the ball arrives at a random time T with a finite mean, and that
the runner wants the largest expected progress along e at that time. He learns nothing before T , so he
chooses his motion in advance.
 (a) Show that the expected progress is 0∞ S(τ )⟨e, v(τ )⟩ dτ , where S(τ ) is the probability that the ball
                                            ∫︁

     has not arrived by the time τ . In the chain picture of Section 3, what does S change? What is S
     for a known horizon t?
 (b) From now on let T be exponential with mean 1/ρ, so that S(τ ) = e−ρτ . Show that Theorem 4.3
     holds for this objective on [0, ∞), with condition (i) replaced by λ̇ = βλ−e−ρτ e+η, when λ vanishes
     after some time and η is integrable.
 (c) Let β = 0, v0 = sν(φ) and ξ = ρ/ω. For the slide followed by the straight run, show that the price
     of the speed limit on the slide is η = e−ξφ Nξ (θ) ν(θ)/(1 + ξ 2 ), where

                                     Nξ (θ) = eξθ (2 + ξ 2 ) cos θ − ξ sin θ − 1.
                                                  (︁                       )︁


      Deduce that the slide is the only motion with the largest expected progress when φ ≤ φ∗ (ξ), the
      zero of Nξ in (0, 90◦ ).
 (d) Bend the slide as in Proposition 4.4, and run straight after it. Show that the expected progress
     changes by
                                     εs e−ξφ
                                              ∫︂ φ
                                   −               h(θ) Nξ (θ) dθ + O(ε2 ),
                                     α 1 + ξ2 0
      and deduce that the slide is not optimal when φ > φ∗ (ξ).
 (e) Show that φ∗ (ξ) increases from 60◦ to 90◦ as ξ grows. Compute it for the runner without drag of
     Section 2 when the ball arrives after 2 s on average, and explain the result to a coach.
  (f) With drag, show that (c) and (d) hold with Nξ replaced by

                      Nk,ξ (θ) = eξθ (2 + k 2 + ξ 2 ) cos θ − (k + ξ)(1 + kξ) sin θ − (1 + k 2 ),
                                    (︁                                              )︁


      and with α replaced by a⊥ in (d). Show that the threshold lies strictly between φ∗ (k) and γ. Which
      of the two angles does a ball that may come very late give, and which a ball that comes at once?



                                                       14
 (g) Exponential arrivals are special. Let β = 0, s = α = 1 and φ = 75◦ . Compare a known horizon 0.1
     with a random arrival at 0.05 with probability 39/40 and at 2.05 with probability 1/40, which has
     the same mean. Show that the slide is the only optimal motion in the first case, and that it is not
     optimal in the second. What does the mean arrival time decide, and what does it not?


11.     What the Full Theory Adds
This article presents part of the theory of [24] for teaching. In [24], we prove the certificate for any convex
sets of pushes and velocities, and we find the optimal motion from every velocity, in every direction and
at every horizon. Once the turn is complete, the reach grows by discs, like a wave front. We also find the
minimum time to far targets, whose Hamilton–Jacobi equation is the first integral H of Exercise 10.18(d),
extended to the drag. Finally, we use the reach to compare pressing and retreating after the ball is lost.
In a simplified example with exact data, the computed bounds favour pressing, but tracking errors of
realistic size leave the comparison undecided. For the sweeping process we refer the reader to [7, 20], and
to [10] for its minimum time. For optimal control with state constraints we refer to [12, 14, 19].
Our conclusions are statements about a simple model. Its push does not weaken with speed, turning costs
no grip, and its three parameters are not fitted to data. The 60◦ rule, the sliding horizon and the cube
law of small turns are predictions of the model that tracking data could test.


A.     Computing the Turns
A short Python code, with NumPy and SciPy, is provided as supplementary material. It computes the
threshold φ∗ (k) with a root finder, and the time lost by keeping top speed and by the best turn. It also
computes the window, the first touch of a pass and the sliding horizon tslide (φ), and it draws the figures.
The best turn through a large angle needs the optimal motions of [24]: an arc inside the disc, followed
by a slide. The code finds it by shooting. From a trial junction on the speed limit, it integrates the
motion and its price backwards in time. It then adjusts the angle and the time of the junction until
the backward motion reaches the initial velocity. The research code of [24] then checks the conditions of
Theorem 4.3 along the computed motion, and compares its progress with a direct discretization of the
problem. Further scripts check the other numbers of the article and of the guide.


Acknowledgments
The authors used Claude (Anthropic, Claude Opus 5.5) to help edit the text and to check the numerical
computations. Claude also helped to build the Python code that performs the computations. Every figure
is drawn by this code from computed values. No figure, image or data was generated by an AI tool. The
authors confirm the originality and accuracy of the content and take full responsibility for the paper. The
authors received no funding for this work.


References
 [1] A. Aftalion. How to run 100 meters. SIAM Journal on Applied Mathematics, 77(4):1320–1334, 2017.
 [2] A. Aftalion and J. F. Bonnans. Optimization of running strategies based on anaerobic energy and variations
     of velocity. SIAM Journal on Applied Mathematics, 74(5):1615–1636, 2014.
 [3] A. Aftalion and P. Martinon. Optimizing running a race on a curved track. PLOS ONE, 14(9):e0221572, 2019.
 [4] K. J. Arrow and M. Kurz. Public Investment, the Rate of Return, and Optimal Fiscal Policy. Johns Hopkins
     Press, Baltimore, 1970.




                                                      15
 [5] E. Bakolas. Optimal guidance of the isotropic rocket in the presence of wind. Journal of Optimization Theory
     and Applications, 162(3):954–974, 2014.
 [6] S. P. Bhat and A. Venkatraman. Optimal planar turns under acceleration constraints. IEEE Transactions on
     Automatic Control, 54(7):1654–1660, 2009.
 [7] H. Brézis. Opérateurs maximaux monotones et semi-groupes de contractions dans les espaces de Hilbert. North-
     Holland, Amsterdam, 1973.
 [8] M. Buzikov. Computing the minimum-time interception of a moving target. Journal of Optimization Theory
     and Applications, 202(2):975–995, 2024.
 [9] D. Carozza, S. Johnson, and F. Morgan. Baserunner’s optimal path. The Mathematical Intelligencer, 32(1):10–
     15, 2010.
[10] G. Colombo and M. Palladino. The minimum time function for the controlled Moreau’s sweeping process.
     SIAM Journal on Control and Optimization, 54:2036–2062, 2016.
[11] L. E. Dubins. On curves of minimal length with a constraint on average curvature, and with prescribed initial
     and terminal positions and tangents. American Journal of Mathematics, 79(3):497–516, 1957.
[12] H. Frankowska and B. Kaśkosz. A maximum principle for differential inclusion problems with state constraints.
     Systems & Control Letters, 11:189–194, 1988.
[13] A. Fujimura and K. Sugihara. Geometric analysis and quantitative evaluation of sport teamwork. Systems and
     Computers in Japan, 36:49–58, 2005.
[14] R. F. Hartl, S. P. Sethi, and R. G. Vickson. A survey of the maximum principles for optimal control problems
     with state constraints. SIAM Review, 37:181–218, 1995.
[15] H. H. Johnson. An application of the maximum principle to the geometry of plane curves. Proceedings of the
     American Mathematical Society, 44(2):432–435, 1974.
[16] J. B. Keller. A theory of competitive running. Physics Today, 26(9):43–47, 1973.
[17] J. B. Keller. Optimal velocity in a race. The American Mathematical Monthly, 81:474–480, 1974.
[18] O. L. Mangasarian. Sufficient conditions for the optimal control of nonlinear systems. SIAM Journal on
     Control, 4:139–152, 1966.
[19] H. Maurer. On optimal control problems with bounded state variables and control appearing linearly. SIAM
     Journal on Control and Optimization, 15:345–362, 1977.
[20] J. J. Moreau. Evolution problem associated with a moving convex set in a Hilbert space. Journal of Differential
     Equations, 26:347–374, 1977.
[21] T. Narizuka, K. Takizawa, and Y. Yamazaki. Validation of a motion model for soccer players’ sprint by means
     of tracking data. Scientific Reports, 13:865, 2023.
[22] J. Reardon. Optimal pacing for running 400- and 800-m track races. American Journal of Physics, 81(6):428,
     2013.
[23] M. Renkin, J. Bischofberger, E. Schikuta, and A. Baca. Validation and optimisation of player motion models
     in football. In Computational Science – ICCS 2022, Lecture Notes in Computer Science, pages 26–32, Cham,
     2022. Springer.
[24] H. Saoud and W. Daher. The reach of a runner with a speed limit: optimal turning, minimum time, and who
     reaches the ball first. arXiv preprint arXiv:2612.09696, 2026.
[25] W. Spearman, A. Basye, G. Dick, R. Hotovy, and P. Pop. Physics-based modeling of pass probabilities in
     soccer. In Proceedings of the 11th MIT Sloan Sports Analytics Conference, Boston, 2017.
[26] T. Taki, J. Hasegawa, and T. Fukumura. Development of motion analysis system for quantitative evaluation
     of teamwork in soccer games. In Proceedings of the 3rd IEEE International Conference on Image Processing,
     volume 3, pages 815–818, 1996.
[27] Z. Zhao, R. Yan, J. He, X. Guan, and X. Duan. Pursuit-evasion between a velocity-constrained double-
     integrator pursuer and a single-integrator evader. arXiv preprint arXiv:2508.01570, 2025.




                                                        16
