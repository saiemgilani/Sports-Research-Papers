<!-- source: library/preprints/arXiv/2026/2026 - Optimal Program Design in Elite Figure Skating - Vasiliev.pdf -->
<!-- item: https://arxiv.org/abs/2612.31417 -->
<!-- authors: Gleb Vasiliev -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Optimal Program Design in Elite Figure Skating

                                                        Optimal Program Design in Elite Figure Skating
                                                                                October 29, 2026

                                                                                    Gleb Vasiliev1
                                           HSE University, Laboratory of Sports Studies, 11 Pokrovsky Boulevard, Moscow, Russian Federation
arXiv:2612.31417v1 [math.OC] 2 Nov 2026




                                          Abstract

                                          Choosing the technical content of a figure skating program requires making decisions
                                          about both elements and their order. I propose a framework that combines predictions
                                          from historical competition protocols with mixed-integer linear programming. For each
                                          skater and event, candidate elements are drawn from the preceding two years, and the
                                          main model selects a complete program satisfying the encoded International Skating
                                          Union composition rules. The analysis covers 13,876 complete programs from 2018 to
                                          2024. In a holdout of 2,500 programs allowing changes in content and order, optimized
                                          layouts score 8.25 points higher on average when both layouts are evaluated with the main
                                          model. Positive estimated differences remain under a difficulty limit based on the skater’s
                                          highest recent total base value, and element selection is stable under the tested changes in
                                          predicted scores. A dynamic extension allows for carryover after severe execution errors
                                          and accumulated load under supplied element load profiles. Calibration supports a small
                                          association between earlier errors and later execution, while the additional load penalty
                                          is zero in all eight examined profiles. This framework provides program alternatives for
                                          assessment by coaches and choreographers.
                                          Keywords: OR in sports, figure skating, program design, mixed-integer linear
                                          programming, performance prediction, decision support
                                          JEL Classification: C61, Z20




                                                Email address: gleb@torosresearch.com (Gleb Vasiliev)
                                            1
                                                ORCID: https://orcid.org/0000-0003-3529-8102.

1. Introduction

   Competitive performance depends on the actions selected, their order, and their
execution. This matters when a plan must be chosen in advance, its parts compete for
limited capacity, and the most difficult plan may not be the one that performs best. In
judged sports with formal content rules, athletes and coaches choose a set of actions
before the competition and arrange them to obtain the highest value while accounting for
execution uncertainty.
    Major competitions illustrate both sides of this decision. In elite figure skating, the
competition consists of two segments: the short program and the free skate. At the
2021 World Championships, Alexandra Trusova entered the free skate in twelfth place,
attempted five quadruple jumps, fell twice, but nevertheless won the free skate with 152.38
points and moved to third overall (Capelazzi, 2021; Slater, 2021). Ilia Malinin provides
an equally useful contrast across competitions. Six landed quadruple jumps contributed
to his record free skate and a world title in 2024 (Graham, 2024), whereas at the 2026
Winter Olympics, another exceptionally difficult program broke down after its opening
elements. Malinin placed fifteenth in the free skate and dropped from first after the short
program to eighth overall (Graham, 2026).
   These episodes can be studied systematically because the International Skating Union
(ISU) assigns values to technical elements and defines how they can be assembled into
a complete technical layout. Compared with the short program, the free skate gives
athletes and coaches greater freedom in selecting and arranging technical content. Each
recognized element has a published base value, while its realized technical value also
depends on execution, technical calls, repetition and combination rules, and, for eligible
jumps, second-half placement (International Skating Union, 2024). At the same time, a
well-balanced singles free skate program contains a defined mix of jumps, spins, a step
sequence, and a choreographic sequence. Program difficulty, reliability, and element order
must therefore be considered together when choosing a program for a particular skater.
    This paper asks which complete technical layout is best for a stated objective, given
the content a skater has previously demonstrated, the scoring information contained in
historical protocols, and an explicit set of composition rules. To answer this question, I
combine element-level prediction with mixed-integer linear programming to identify the
highest-scoring feasible layout.
    For each athlete and event, the candidate set contains previously demonstrated elements,
including combinations and sequences previously performed as complete elements. The
main optimization model selects and places these elements subject to ISU composition
constraints and maximizes expected technical score, while the dynamic model uses the
same feasible set but allows the route into an element to matter through carryover after
earlier severe execution errors and, when external parameters are supplied, accumulated
physical load.
   In the holdout sample, the main model identifies an average gap of 8.25 expected
technical points between the optimized and observed layouts across 2,500 programs, as


                                             2

well as 4.73 points in the smaller comparison with 115 programs submitted before the
segment. Positive gains also remain when layouts are selected using nominal base values
alone and when the optimized program cannot exceed the skater’s highest recent program
difficulty. The dynamic model produces relatively minor changes to the selected technical
content.
    The next section positions the paper within routine construction, data-driven operations
research, judged performance, and execution under load and pressure. I then describe the
scoring system, data, prediction, and optimization models before turning to the results
and their practical limits.


2. Related Literature

   Operations research has a long history in sport, including scheduling, tactics, fore-
casting, selection, and resource allocation (Wright, 2009). Routine construction is closest
to the present problem. Koppel and Yu (2022) model skill selection and sequencing
across seventeen Olympic events, including figure skating, and show that computational
complexity depends on scoring rules and composition constraints. It turns out that
optimal routine construction in figure skating is solvable in polynomial time under their
assumptions.
    Following the same line of thought, I propose a routine construction framework where
candidate elements come from athletes’ historical performances, a predictive model assigns
expected values to those elements, and a mixed-integer linear program selects a complete
routine. This design belongs to a broader operations research tradition in which predictions
enter an explicit decision problem (Mišić & Perakis, 2020). Sports applications provide
direct precedents. Previous works combine athletes’ performance estimates with mixed-
integer linear programming to construct fantasy sports teams (Beal et al., 2020; Becker &
Sun, 2016; Bonomo et al., 2014; Papageorgiou et al., 2025; Stolyarov & Vasiliev, 2017).
Bailey and Nowak (2018) use mixed-integer programming to assign athletes to track
and field events under participation constraints and alternative opponent scenarios. The
closest strategic analogue comes from cycling. Boillet et al. (2024) combine athlete-specific
physiological and mechanical models to optimize rider order and power in team pursuit
cycling, and Cooper et al. (2026) document the use of athlete information, forecasting,
and mixed-integer optimization in USA Cycling’s Olympic preparation. Across these
studies, estimates of feasible actions become inputs to a complete constrained decision.
    Figure-skating scoring rules provide a well-defined set of constraints for the optimization.
Under the ISU system, the Technical Element Score (TES) sums the scores of the identified
technical elements. Each element score, in turn, combines the base value credited after
technical panel decisions with the panel Grade of Execution (GOE), whereas the Program
Component Score (PCS) evaluates the performance more broadly (International Skating
Union, 2024). In this paper, I mainly focus on TES as it is directly connected to the
technical layout decision. While a redesigned program has no observed component score
and would require a separate model, empirical figure skating work shows that TES and


                                               3

PCS are related: Cheng and Gonzalez (2022) report a strong association between the two
score components. Nevertheless, judging remains relevant even within TES. Previous works
document effects associated with national affiliation, reputation, group membership, and
starting order (Bruine de Bruin, 2005; Findlay & Ste-Marie, 2004; Litman & Stratmann,
2018; Zitzewitz, 2006, 2014). Since the prediction target comprises points awarded in
competition, these regularities may also enter the estimated element values.
    Research on technical execution in figure skating examines why the points awarded for
an element deviate from its published base value. Hirosawa et al. (2022) link kinematic
characteristics of the double Axel to GOE. Extending the analysis across two World
Championships, Hirosawa (2026) finds that simple kinematic measurements retain ex-
planatory value, although some previously proposed indicators do not. Biomechanical
studies also show how technical demands change with jump difficulty. Comparing triple
and quadruple toe loops, D. King et al. (2004) find that quadruples involve faster rotation
and a tighter body position maintained for longer than triples. D. L. King (2005) further
explains how bringing the arms and legs closer to the rotation axis increases rotational
velocity. Recent evidence among youth skaters associates more difficult Axel-type jumps
with changes in propulsion mechanics and greater lower-limb muscle activation (Koga
et al., 2025). Repeated-jump testing among national team pairs documents declining
power and changes in technique (Sands et al., 2012). At the program level, elite skaters
performed simulated competitive programs at approximately 89% of maximal oxygen
uptake and reached substantial blood lactate concentrations (Kjaer & Larsson, 1992).
These findings support an ordinal distinction between less and more demanding elements
and motivate representing load as an accumulated state. A common numerical load scale
and universal recovery rate remain unidentified; the optimization therefore may treat its
load parameters as conditional inputs and examine their sensitivity to alternative profiles.
    Competition evidence also suggests that salient reference points can affect skaters’
effort choices (Chikish, 2026). In addition, it appears that elite skaters and choreographers
reconcile technical requirements with the artistic construction of the program (Ji, 2022).
    While the order of elements matters at least because late jumps receive a second-half
bonus, earlier content may also affect the physical or psychological state in which later
elements are attempted. Evidence from individual sports including alpine skiing, archery,
biathlon, darts, and tennis shows that performance under pressure varies with context
and task (Bucciol & Castagnetti, 2020; Bühren et al., 2024; Cohen-Zada et al., 2017;
Harb-Wu & Krumer, 2019; Li & Zhao, 2024; Ötting et al., 2020). Min (2022) analyzes 127
international figure skating competitions and connects pressure situations with execution
mistakes, although the focus of the study is the gender differences in competitive pressure
environments. While Min’s analysis does not consider persistence of mistakes within a
program, all these findings provide a reason to explore whether a serious error is followed
by weaker execution of later elements, with choking being one potential explanation for
the estimated pattern.
   Taken together, existing studies have examined the complexity of routine construction,
judged scores, technical execution, physiological demand, and performance under pressure.


                                             4

This paper combines predicted element values with a rule-constrained optimization model
and examines whether carryover from earlier severe errors and supplied load profiles
change the recommended program.


3. Scoring System

    Senior singles free skating is governed by a detailed scoring system. This section
focuses on the scores and composition rules that shape the technical layout selected before
the competition (International Skating Union, 2024). The description below refers to
the rules used during the period represented in the 2018 to 2024 sample. During this
period, a complete senior free skate offered twelve technical positions under the seven-jump
structure. Later rule changes fall outside the analysis.
   The total segment score combines the Technical Element Score (TES) and Program
Component Score (PCS), after deductions for falls, time violations, and other infractions.
TES is the sum of the credited scores of the technical elements, whereas PCS evaluates
the program as a whole. This paper concentrates on TES. An unperformed redesigned
layout has no observed PCS, thus optimized and observed layouts are compared in TES
points.
    Each technical element has a base value (BV) listed in the applicable Scale of Values
(SOV) (International Skating Union, 2018, 2019, 2022). For jumps, BV depends on the
jump type and number of rotations; for spins and step sequences, it also depends on the
level assigned by the technical panel. Each judge awards a GOE on a scale from -5 to
+5, and the SOV converts each grade into an element-specific numerical value. With
five or more judges, the highest and lowest numerical values are discarded; with fewer
than five, all values are retained. The remaining values are averaged and rounded to two
decimal places. This trimmed mean is the panel GOE reported in the protocol, which is
added to the protocol BV to obtain the element score. A jump combination or sequence
is scored as one element: the base values of its component jumps are combined, while its
numerical GOE values are determined by the most difficult jump (International Skating
Union, 2024).
    The technical panel identifies the performed element and its level where applicable.
It also records decisions concerning rotation, take-off edge, repetitions, sequences, and
validity. An under-rotated or downgraded jump, an edge call, a repetition, or an invalid
element can change the identity of an element or protocol BV. Some errors must also be
reflected in the GOEs awarded by the judges. These calls remain distinct from the judges’
evaluation of execution, although both contribute to the final element score.
   Under the rules represented in the sample, a well-balanced senior singles free skate
program contained a maximum of seven jump elements, including at least one Axel-type
jump, as well as a maximum of three spins, one step sequence, and one choreographic
sequence (International Skating Union, 2024). The three spins had to include a spin
combination, a flying spin or a spin with a flying entrance, and a spin with only one
position. One spin could satisfy more than one of these requirements, but all selected


                                             5

spins had to have different characters, as identified by their abbreviations. Although,
strictly speaking, these regulations provide upper and lower bounds, athletes typically
fill all twelve technical positions to maximize their scores. Therefore, the corresponding
constraints should enter the model as equalities.
    A jump element may be a solo jump, a jump combination, or a jump sequence. A free
skate could contain up to three jump combinations, or two jump combinations and one
jump sequence. Further, one combination or sequence could contain as many as three
jumps, while the other two could contain no more than two jumps each. The definition
and valuation of a jump sequence changed during the sample period. Through 2021/22, a
sequence contained exactly two jumps, the second of which was Axel-type, and received
80% of the jumps’ combined value. From 2022/23 onward, a sequence could contain two
or three jumps, with the second and/or third jump Axel-type, and received full BV. The
analysis applies the rule used in the season of each event.
    Jump repetitions were also restricted. Any double jump, including the double Axel,
could appear no more than twice in the program. Among triple and quadruple jumps,
only two jump types could be performed twice, and only one of those repeated types could
be a quadruple. No triple or quadruple jump could be attempted more than twice. A
repeated triple or quadruple received full value when at least one occurrence formed part
of a combination or sequence. If both occurrences were solo jumps, the second received
70% of its listed value. Therefore, repeating a jump changed both the remaining repetition
capacity and the available combination structures.
    As for the non-jump elements, the scoring is more straightforward: the technical panel
assigned levels to spins and the step sequence, with higher levels receiving higher BV,
while the choreographic sequence was not leveled and had a fixed BV. Further, judges
awarded GOE for each of these five elements.
    Eligible jumps beginning in the second half of the program received a factor of 1.1 on
base value; the panel GOE was not multiplied. The second half began at the midpoint of
the required program time, and the factor applied only to the final three jump elements that
began in that half. Each factored BV was rounded to two decimal places (International
Skating Union, 2024).
    The scoring consequence of one choice can therefore depend on choices made elsewhere
in the program. The next section expresses these relationships as optimization constraints.


4. Methods

4.1. Data
    The data come from SkatingScores (https://skatingscores.com/), a well-known
figure skating statistics website containing parsed protocols from major senior national
and international events. Each row in the raw data records the athlete and event, date,
executed element and order, base value, GOE information, element score, special marks,
reported segment score, and available deductions. Additionally, I use the official ISU


                                             6

website (https://www.isu.org/) to encode rules, extract season-specific base values for
the elements, and also download available official planned program content files.
    I restrict the sample to senior singles free skates held from 1 August 2018 to 8 June
2024. This produces 166,512 element observations from 13,876 athlete-event programs
performed by 2,342 skaters. Using 19 August 2023 as the holdout boundary assigns
11,125 programs to the pre-holdout period and 2,751 to the holdout. Prior demonstrated
content supports joint recomposition and reordering for 2,500 holdout programs, which
form the primary comparison. Another 241 holdout programs yield solutions with fixed
composition, whereas 10 observed programs are ineligible according to the ISU rules.
Planned content produces 115 complete comparisons.

4.2. Data Preprocessing
   For each element from the raw protocol, I create a normalized element code by removing
scoring marks that do not define the element. Further, I construct indicators for jumps,
Axel jumps, jump combinations, jump sequences, three-jump combinations, spins, step
sequences, choreographic sequences, spin characters, repeat marks, and sequence marks.
    Recorded base values may already include the second-half factor of 1.1 or the reductions
applied to repeated solo jumps. I use season-specific SOV tables to remove these factors
before prediction and reapply them exactly once during optimization; the effects of
technical calls are retained. Protocols mark jumps receiving the bonus but do not report
the elapsed times of each element. I therefore use the first marked jump as the positional
boundary; when no jump is marked, I set the boundary at position seven. Finally, planned
content sheets omit levels for spins and step sequences as these are assigned by the
technical panel during the performance. I infer missing levels from the athlete’s highest
level observed before the event. When no earlier athlete observation is available, I use the
value determined for the same season and element family.

4.3. Predictive execution models
   The optimizer combines the nominal base value (BV) with a prediction of execution
and technical call effects. The combined adjustment used as the prediction target is
therefore calculated as the element score minus its recorded BV, plus the difference
between its credited BV (with bonus and repeated-solo factors removed) and its season-
specific nominal BV. Protocol GOE corresponds to the first term, whereas the second
term captures changes in value related to technical calls. Therefore, the adjustment equals
GOE when the credited and nominal values coincide.
    For eligible element i at position j, the model predicts the adjustment (aˆ︁ij ) from the
information available strictly before the event: namely, athlete history, event context,
element type, observed jump structure and rotation counts, program position, start order,
and previous execution history.
    Bonus and repetition rules require a separate estimate of the BV affected by technical
calls. An auxiliary regression uses the same predictors to estimate credited BV minus
nominal BV, with the recorded bonus and repetition factors removed. Adding its prediction

                                             7

to nominal BV of an element i (BVi ) gives predicted credited BV, denoted by BV  ˆ︃ and
                                                                                    ij
bounded between zero and BVi . Bonus and repetition factors act only on BV ij . In
                                                                                 ˆ︃

addition, I apply the official rounding operations to the predicted credited BV.
   Next, a binary classifier predicts a severe execution error, defined as an element with
an untrimmed mean individual GOE of -2 or lower. The classifier uses the same set of
predictors, and the resulting probabilities are recalibrated by a logistic regression fitted to
the expanding window predictions and corresponding outcomes in the training sample.
    To account for a potential nonlinear association between the target variable and
predictors, I implement all three predictive components using XGBoost (Chen & Guestrin,
2016). Each model has 200 trees, six predictors at each split, a minimum node size of 10,
a maximum depth of 5, and a learning rate of 0.05. Estimation follows a chronological
validation design with an expanding window. First, I divide the training sample into
six blocks by event date. The first block seeds the initial fit, and each of the following
five blocks is predicted using only earlier events. The procedure is repeated for the two
regressions and the classifier. Finally, I refit each model once to the complete training
sample and apply it to the holdout.

4.4. Candidate generation
   For each athlete and event e, I define a set of candidate elements Ae in the following
way. When prior history exists, this set contains elements demonstrated by the skater
during the preceding 730 days according to the protocols (either cleanly executed or
technically called; Table A1 in Appendix reports sensitivity to this window). Jump
combinations and sequences must have appeared as complete elements to be included in
the set. Each candidate element is then paired with every potential program position.
The optimizer chooses among these element-position options.
    If there is no prior history because the event is the skater’s first appearance in the data
or the previously observed elements do not form a legal free skate program, the twelve
elements from the current event define the composition, and only their order is optimized.

4.5. Main model
    The main model maximizes expected technical score (1) subject to the constraints
(2)-(17). The objective is
                              ∑︂ ∑︂                              ∑︂ ∑︂
                      max                (BVi + aˆ︁ij )xij +                dij wij
                              i∈Ae j∈P                           i∈Ae j∈P
                                     ∑︂      ∑︂                   ∑︂     ∑︂                  (1)
                              −                    rij zij +                    cij uij ,
                                  i∈Asolo,3+ j∈P               i∈Asolo,3+ j∈P
                                     e                            e


where P = {1, . . . , 12} is the set of all element positions, Asolo,3+
                                                                  e      ⊆ Ae is the subset of
available elements that are solo triple or quadruple jumps, xij is the binary decision variable
that equals 1 if element i is assigned to position j in the program, and 0 otherwise. The
binary variables wij , zij , and uij activate the jump bonus, repeated solo reduction, and their
joint effect, respectively. Their defining constraints appear below. Their corresponding

                                                    8

                                                                                 ˆ︃ , 2) −
coefficients are defined as follows: the rounded bonus increment dij = round(1.1BV  ij
BV ij and repeated solo jump reduction rij = BV ij − round(0.7BV ij , 2), where round(v, 2)
ˆ︃                                              ˆ︃              ˆ︃

denotes rounding to two decimal places. The interaction term

           cij = round{1.1 round(0.7BV
                                    ˆ︃ , 2), 2}
                                       ij                  − round(0.7BV
                                                                      ˆ︃ , 2) − d
                                                                         ij       ij


makes the predicted credited BV of a late repeated solo jump reflect both factors and
their rounding.
   I denote the complete main-model objective above by M ainScore(x, w, z, u).

4.5.1. Position constraints
   For each position, exactly one element is selected:
                                    ∑︂
                                          xij = 1,      j ∈ P.                         (2)
                                   i∈Ae


4.5.2. Program structure constraints
   Let Ji , Si , Qi , and Ci indicate that element i is, respectively, a jump, spin, step
sequence, or choreographic sequence. For the complete composition-and-order problem, all
seven jump and three spin slots are filled, together with one step and one choreographic
sequence:                 ∑︂ ∑︂                  ∑︂ ∑︂
                                 Ji xij = 7,             Si xij = 3,
                        i∈Ae j∈P                       i∈Ae j∈P
                        ∑︂ ∑︂                          ∑︂ ∑︂                           (3)
                                  Qi xij = 1,                     Ci xij = 1.
                       i∈Ae j∈P                       i∈Ae j∈P

   In a fixed-composition reorder, these four equalities are replaced by exact element
counts. If mei is the observed number of occurrences of element i in event e, then
                     ∑︂
                           xij = mei       for every observed element i.               (4)
                     j∈P


4.5.3. Jump constraints
    Let Axi indicate that element i contains an Axel jump. Every program must contain
at least one such element:
                                    ∑︂ ∑︂
                                           Axi xij ≥ 1.                           (5)
                                       i∈Ae j∈P

   Let Ki , Ri , and Ti indicate, respectively, a combination or sequence, a jump sequence,
and a three-jump combination or sequence. According to the rules, their limits are
                                        ∑︂ ∑︂
                                                  Ki xij ≤ 3,
                                       i∈Ae j∈P
                                        ∑︂ ∑︂
                                                  Ri xij ≤ 1,                          (6)
                                       i∈Ae j∈P
                                         ∑︂ ∑︂
                                                  Ti xij ≤ 1.
                                       i∈Ae j∈P


                                                  9

    Combination and sequence legality is enforced during prior repertoire generation
using the event-season rules, including the rules regarding Axel-type jumps. An Euler
is admitted only as the middle jump of a three-jump combination. The following Euler
restriction applies across the complete program:
                                        ∑︂ ∑︂
                                                   Ei xij ≤ 1,                         (7)
                                       i∈Ae j∈P


where Ei indicates that element i contains an Euler construction.
   The next set of inequalities restricts the difficult jumps. Let nit be the number of
occurrences of jump type t in element i, and let T2+ contain the double, triple, and
quadruple jump types. No such jump type may occur more than twice in the program:
                             ∑︂ ∑︂
                                        nit xij ≤ 2,            t ∈ T2+ .              (8)
                             i∈Ae j∈P


   Repetition of triple and quadruple jumps is subject to additional limits. Denote by T3+
the set of triple and quadruple jump types, and let T4 ⊆ T3+ contain only the quadruple
types. The binary variable ht permits a second occurrence of jump type t:
                           ∑︂ ∑︂
                                      nit xij ≤ 1 + ht ,           t ∈ T3+ .           (9)
                          i∈Ae j∈P


At most two triple or quadruple types may receive this permission, and at most one of
them may be a quadruple:
                                 ∑︂                      ∑︂
                                       ht ≤ 2,                  ht ≤ 1.              (10)
                              t∈T3+                      t∈T4


   These constraints govern whether repetition is legal. A separate set of constraints
applies the scoring reduction that arises when both occurrences of a repeated triple or
quadruple are solo jumps. For each t ∈ T3+ , let Asolo
                                                   t   ⊆ Ae contain the available solo
jumps of type t. The binary variable zij marks element i at position j as the later solo
occurrence:
                                              ∑︂     ∑︂
                         zij ≤ xij ,    zij ≤            xi ′ k .                   (11)
                                                     i′ ∈Asolo
                                                          t
                                                               k∈P:k<j

The first inequality requires the marked element to be selected, while the second ensures
that an earlier selected solo jump is of the same type. To make these work, one should
also introduce constraints such that no occurrence is marked when the type appears at
most once as a solo jump, while exactly one is marked when it appears twice:
                                  ∑︂     ∑︂              ∑︂      ∑︂
                             2                 zij ≤                  xij ,
                                 i∈Asolo
                                    t
                                         j∈P            i∈Asolo
                                                           t
                                                                j∈P
                             ∑︂       ∑︂            ∑︂      ∑︂                       (12)
                                           xij −                 zij ≤ 1.
                            i∈Asolo
                               t
                                    j∈P            i∈Asolo
                                                      t
                                                           j∈P




                                                   10

   Because a jump type can occur at most twice, these constraints help place the 70%
reduction on the later occurrence when both are solo.

4.5.4. Spin, step, and choreographic sequence constraints
   Let CSi , F Si , and OSi indicate a combination spin, flying spin, and one-position spin.
The three-spin equality (3) is supplemented by
                                       ∑︂ ∑︂
                                                  CSi xij ≥ 1,
                                       i∈Ae j∈P
                                        ∑︂ ∑︂
                                                  F Si xij ≥ 1,                        (13)
                                       i∈Ae j∈P
                                       ∑︂ ∑︂
                                                  OSi xij ≥ 1.
                                       i∈Ae j∈P


    Note that the category indicators can overlap: a flying combination spin counts
toward both the flying and combination requirements. For each full spin abbreviation g
(determined after removing its level set by the technical panel), let Age ⊆ Ae contain the
available spins with that abbreviation. Uniqueness is then imposed as
                         ∑︂ ∑︂
                                    xij ≤ 1       for every spin type g.               (14)
                        i∈Age j∈P


4.5.5. Second half bonus and repeated solo jumps
    The second half bonus applies only to jumps that begin after the bonus boundary
inferred from protocol marks and belong to the final three jump elements in the program.
                                        ∑︁    ∑︁
To identify the latter, denote by Nj = i∈Ae k∈P:k>j Ji xik the number of selected jumps
after position j. Since a program contains at most seven jump elements, M = 7 is a valid
upper bound. The binary variable bj equals 1 when no more than two selected jumps
remain after position j, thus identifying the corresponding positions:

                         Nj + M bj ≤ 2 + M,                Nj + M bj ≥ 3.              (15)

   The fixed indicator ℓij equals one when element i is a jump and position j lies at or
beyond the program-specific bonus boundary. A selected element therefore receives the
bonus when xij , bj , and ℓij all equal one. The variable wij records this condition:

                          wij ≤ xij ,         wij ≤ bj ,       wij ≤ ℓij ,
                                                                                       (16)
                       wij ≥ xij + bj + ℓij − 2,             i ∈ Ae , j ∈ P.

   When a repeated solo triple or quadruple also receives the bonus, uij records the
simultaneous application of the bonus and the 70% repeated-jump reduction:

                     uij ≤ wij ,       uij ≤ zij ,         uij ≥ wij + zij − 1,
                                                                                       (17)
                                     i ∈ Asolo,3+
                                          e       ,        j ∈ P.


                                                  11

    Therefore, the model awards the bonus only to eligible jumps in the second half and
among the program’s final three jump elements. The additional variable uij preserves the
official order of valuation and rounding when the bonus and repeated solo reduction apply
together. The second occurrence of a solo jump receives the rounded 70% value, and a
late repeated solo receives the 1.1 factor on that reduced value.

4.6. Dynamic model: carryover after severe errors and accumulated load
   Element positions enter the technical adjustment prediction model, but position alone
does not describe the route into that position. To address this issue, the dynamic model
adds two decaying states. The first one records exposure to earlier severe execution errors.
The second one permits accumulated physical demand to enter the computation given a
specified set of element loads.
   Let Fij ∈ [0, 1] be the predicted probability of a severe execution error for element i at
position j. Denote by Gj the expected severe-failure exposure immediately before that
position. The state evolves as follows:

                                            G1 = 0,
                               ⎛                    ⎞
                                       ∑︂                                               (18)
                     Gj+1 = ρ ⎝Gj +          Fij xij ⎠ ,    j = 1, . . . , 11.
                                      i∈Ae

    In Equation (18), ρ ∈ [0, 1) governs how much error exposure carries over between
successive elements. The exposure from position j is first discounted on entry to position
j + 1, using the same convention in calibration and optimization. I evaluate a grid from 0
to 0.95 in increments of 0.05, estimate the residual relationship on the earlier 80% of the
calibration period, and choose the value with the lowest RMSE in the latest 20%.
    Physical load requires a different treatment because the result books contain neither
                                                          (v)
physiological measurements nor common load scales. Let Li ≥ 0 denote the load assigned
                                          (v)
to element i under profile v, and let Hj be the accumulated load immediately before
position j:

                                             (v)
                                         H1 = 0,
                              ⎛                         ⎞
                    (v)        (v)  ∑︂ (v)                                              (19)
                   Hj+1 = ρv ⎝Hj +      Li xij ⎠ ,            j = 1, . . . , 11.
                                   i∈Ae

   Here, v indexes a pre-specified load profile, and ρv ∈ [0, 1) is its decay between
successive elements. In Equation (19), the load of an element first reaches the next
element after one decay step and then declines unless later elements add to the state. The
same twelve elements can therefore produce different cumulative exposure under different
element ordering.
   For supplied parameters, the dynamic model maximizes the objective in Equation (20)
subject to constraints (2)-(17):



                                               12

                                                    ∑︂              ∑︂     (v)
                   max M ainScore(x, w, z, u) − γ         Gj − λv         Hj .          (20)
                                                    j∈P             j∈P

   Here, γ ≥ 0 is the calibrated TES penalty per unit of expected failure exposure, and
λv ≥ 0 converts one unit of accumulated load under profile v into TES points. Conditional
on the element loads, decay, and conversion coefficient, the optimization is exact.
   I estimate γ using residuals produced during chronological validation of the technical
adjustment model. Let rej denote the prediction residual for position j in a training
program e from one of the five predicted blocks. After selecting ρ, I calculate Gej from
severe failures at earlier positions and estimate the OLS regression

                                   rej = α + βGej + εej ,

where α is the intercept, β measures the association between exposure to earlier severe
errors and the current residual, and εej is the remaining error. A negative βˆ︁ means
that greater exposure to earlier severe errors is associated with a lower score relative to
prediction. I therefore first set γ to max(0, −β).
                                               ˆ︁ This estimate is slightly reduced when

few elements in the calibration data followed an earlier severe failure event . It would
be reduced further if the mean implied penalty across validation programs exceeded 5
points or its 95th percentile exceeded 10 points. Neither threshold is exceeded, so the
latter adjustment does not change the reported coefficient (Appendix Table A2).
    For severe failures, calibration uses observed executed programs. However, the protocols
cannot identify the load profile, decay, and conversion coefficient separately. Thus, I
test whether residuals support a negative load association under the eight fixed profiles
(Appendix Table A3). Each profile is evaluated in three specifications using the same
training and validation samples: carryover from severe errors alone, accumulated load
alone, and both mechanisms together. The decay for severe errors remains fixed at its
selected value, whereas load decay is evaluated separately for the load-only and joint
specifications. The penalty coefficients are constrained to be nonnegative, so either state
may not increase the predicted score. I also examine a more flexible specification with
separate load coefficients for jumps of different difficulty, the additional load assigned to
Axels, spins, steps, and choreography.

4.7. Evaluation design
    Both models are MILPs. I solve the main model for all the programs in the dataset and
evaluate the dynamic model on the holdout. Optimized and observed layouts are scored
on the same expected technical scale combining nominal BV and predicted technical
adjustment, with the second-half bonus and repetition reduction calculated from predicted
credited BV. The primary outcome is the estimated gain under the model, namely, the
difference between the optimized expected technical score and the expected score of the
observed layout.
   In addition, I calculate the same difference against submitted planned layouts when


                                             13

they are available. Dynamic model comparisons use the estimated coefficients for the
accumulated load and severe errors. The selected layouts are also scored on the main-model
scale.
   As a secondary descriptive comparison, I also subtract the recorded TES from the
optimized expected score. This difference combines a model expectation with actual
day-specific execution, technical calls, falls, and downgrades.

4.8. Robustness checks
   To examine how execution prediction and athlete history change the recommended
program, the analysis compares three optimization problems. Candidate elements and
composition rules remain fixed, but each objective assigns a different score to placing an
element in a given position. Official BV, including the second-half bonus and repetition
reduction, defines the first objective. The second adds population-level predictions based
on element and competition characteristics but excludes the athlete’s performance history.
Finally, the main model incorporates that history into the predictions.
    Each optimization produces a recommended program. For comparison, all three
recommendations are scored using predictions of the main model. Since the main model
selects the program that maximizes these predictions, it necessarily obtains the highest
score on this scale (apart from solver tolerance). Therefore, these differences show how
additional scoring information changes program selection.
    Next, optimization may favor candidates whose predicted values are unusually high
because of estimation error (Smith & Winkler, 2006). To assess whether sampling variation
materially changes the recommendations, I construct 12 perturbations by drawing with
replacement from the calibration events that precede the holdout. For every combination
of element family and program position, the change in the mean cross-fitted technical-
adjustment residual is added to the corresponding predicted adjustment. Element families
distinguish triple and quadruple solo jumps and combinations, lower-rotation jumps, spins,
and step or choreographic sequences.
    The perturbation procedure uses a subset of the primary 2,500-program holdout. To
cover the full range of results, I divide these programs into five equal groups by their
original main model delta and three event categories: major international events, national
or local events identified from their names, and other events. Selecting 15 programs
at random from each of the 15 combinations gives a sample of 225, and every sampled
program is re-optimized under each of the 12 perturbations. For each solution, I record
whether its element composition and exact order match the original recommendation;
scoring it with the original predictions from the score model gives the score loss relative
to the original optimum.
   Further, the BV optimization introduced above can also be evaluated without predicted
execution. In the comparison of all three objectives, I score its recommended layout with
predictions from the main model. I also compare the same layout with the observed
program on the BV scale, applying official BV, the bonus for the second half, and the
reduction for a repeated solo jump. This comparison shows how many nominal BV points

                                            14

the optimized composition and order add relative to the observed program.
    Finally, recombining elements from several competitions could produce a program more
difficult than any complete program the skater recently performed. I therefore impose an
additional limit on difficulty and run the optimization again with this additional constraint;
the prediction models remain unchanged. Let He contain the skater’s complete programs
in the same window of 730 days before event e that is used for candidate construction.
The constraint for each event is


                          BV Scoree (x, w, z, u) ≤ max ActualBVp ,
                                                    p∈He

where p indexes a complete prior program in He , BV Scoree is the selected program’s
nominal BV total, including bonus and repetition factors computed from nominal BV,
and ActualBVp is the credited base-value total of program p. I score the constrained
recommendation on the main model scale. Comparing it with the observed program gives
the estimated gain that remains under the limit, while comparing it with the unconstrained
recommendation shows how much expected score is sacrificed to satisfy the cap.


5. Results

5.1. Descriptive statistics
   The sample runs from 1 August 2018 to 8 June 2024. Men account for 5,549 programs
and women for 8,327. Program difficulty varies substantially: nominal BV rises from 36.08
points at the 10th percentile to 68.50 at the 90th (Table 1). Mean TES is close to mean
nominal BV, although the difference between the two ranges from -8.71 to 8.57 between
the same percentiles. A typical program contains two jump combinations or sequences
and five triple attempts. At the same time, quadruple jumps remain uncommon in the
sample, with a median of zero and a 90th percentile of one attempt.

Table 1: Descriptive statistics

Variable                                 n      Mean         SD    Median         p10       p90

Segment score                        13,876    105.53      30.63    102.85      67.91     146.78
TES                                  13,876     51.39      16.86     49.73      31.01      74.01
Nominal program BV                   13,876     51.81      12.58     51.24      36.08      68.50
TES minus nominal program BV         13,876     -0.42       7.05     -0.90      -8.71       8.57
Mean individual GOE                  13,876      0.05       0.44     -0.02      -0.43       0.63
Jump combinations or sequences       13,876      2.34       0.75      2.00       1.00       3.00
Triple jump attempts                 13,876      4.80       2.02      5.00       2.00       7.00
Quadruple jump attempts              13,876      0.29       0.78      0.00       0.00       1.00
Notes: Scores and BV are in points; jump counts are per program. Mean individual GOE averages the
untrimmed means of the judges’ GOEs across elements.




                                               15

5.2. Predictive models
    Table 2 reports the goodness-of-fit characteristics of the three models used in the
optimization. The predictive models perform similarly in the expanding windows and the
holdout. For technical adjustment, R2 rises from 0.351 to 0.365 and MAE falls from 0.686
to 0.654. The model therefore transfers to later competitions without a loss of accuracy,
although an RMSE of about one point per element leaves substantial uncertainty around
individual predictions. Among the predictors, the skater’s prior technical adjustment
for the same element accounts for 34.02% of the gain importance. Total and maximum
jump rotations together account for another 23.86%, while no other predictor exceeds
10% (Appendix Table A4).
    The credited BV adjustment model has a lower explanatory power, with a holdout
  2
R of 0.224, and a holdout MAE of 0.227 points. The severe execution error model has
a holdout AUC of 0.862 with the mean holdout predicted probability of 17.9%, which
is close to the observed frequency of 18.4%. Appendix Table A2 reports its probability
calibration and the estimated carryover after earlier severe execution errors.

Table 2: Prediction performance

                                Panel A. Continuous outcomes
Outcome                  Data                       Observations     RMSE              MAE             R2

Technical adjustment     Expanding window valida-        111,240         1.093         0.686        0.351
                         tion
Technical adjustment     Holdout                          33,012         1.035         0.654        0.365
Credited BV adjust-      Expanding window valida-        111,240         0.541         0.255        0.209
ment                     tion
Credited BV adjust-      Holdout                          33,012         0.502         0.227        0.224
ment

                                Panel B. Severe execution errors
Evaluation                                Observations             AUC           Log loss      Brier score

Expanding window validation                    111,240         0.864               0.325            0.105
Holdout                                         33,012         0.862               0.333            0.107
Notes: Observations are individual elements. RMSE and MAE are in points.



5.3. Candidate sets and optimization results
    Joint element selection and ordering is feasible for all 11,415 programs with a candidate
set capable of forming a legal program, including 2,500 in the holdout. Where the historical
content cannot support composition choice, the analysis holds the observed list of elements
fixed and optimizes its order. This produces another 2,259 feasible solutions; 202 observed
element lists violate at least one rule and cannot be made feasible by reordering elements.
Overall, 2,741 of the 2,751 holdout programs produce a feasible solution (Table 3); all
2,500 primary problems are solved to optimality under both the main and dynamic models
(Table 3).


                                               16

    The central result is that in the primary holdout, optimized layouts have expected
technical scores that are, on average, 8.25 points higher than those of the observed layouts
(Table 3). The standard deviation of 6.48 points reveals considerable variation across
programs. Including programs for which only the order can change lowers the holdout
mean from 8.25 to 7.70 points (Table 3). Across all 13,674 feasible programs, including
those used for estimation, the mean difference is 6.66 points. Reordering alone yields
smaller differences, averaging 1.97 points for programs without prior history. These results
show that just rearranging existing content can increase expected technical scores, although
comparing these groups does not isolate the additional benefit of element selection.

Table 3: Optimization results across samples and models

Sample and optimization               Model     Programs   Feasible     Mean        SD Median       Positive
                                                                      (points) (points) (points)      differ-
                                                                                                   ence (%)

Holdout: element selection and        main         2,500     2,500       8.25     6.48      7.31      94.6%
order
Holdout: element selection and        dynamic      2,500     2,500       8.54     6.39      7.56      95.4%
order
Holdout: all programs                 main         2,751     2,741       7.70     6.44      6.56      95.0%
Full sample: all programs             main        13,876    13,674       6.66     6.25      5.22      94.1%
Full sample: element selection and    main        11,415    11,415       7.59     6.44      6.59      92.9%
order
Full sample: order only, no history   main         2,437     2,235       1.97     0.78      1.94    100.0%
Full sample: order only, historical   main            24        24       1.11     0.81      0.89    100.0%
candidate set infeasible
Notes: Differences are optimized minus observed scores, evaluated with the model in each row. Main
and dynamic scores use different objectives. For the 2,500 optimizations allowing changes in content and
order, dynamic recommendations score 0.083 points below the main optimum on average when evaluated
with the main model. The models select the same elements, including repetitions, in 91.1% of cases and
the same exact order in 1.04%. Summary statistics use feasible programs.

    Protocol residuals support a small carryover effect after severe execution errors. The
selected specification reduces RMSE from 1.0732 to 1.0683 (Appendix Table A2). None of
the eight tested load profiles produces an extra negative association between accumulated
load and later execution. With the penalty constrained to be nonnegative, its estimate is
zero both with and without carryover after severe execution errors (Appendix Table A3).
Therefore, under the profiles considered, adding accumulated load leaves validation RMSE
unchanged.
    The dynamic model yields a mean difference of 8.54 points relative to the observed
layouts, using scores that incorporate carryover after severe execution errors (Table 3).
When both recommendations are evaluated with the main model, the dynamic recommen-
dation scores 0.083 points below the main optimum on average. Both models select the
same elements in 91.1% of the programs, while the exact order agrees in 1.04%. Therefore,
accounting for carryover changes ordering much more often than content, with little loss
in expected technical score under the main model.




                                                   17

5.4. Robustness checks
    Programs selected using nominal BV alone retain most of the main model’s estimated
gain: 6.81 versus 8.25 points when both recommendations are evaluated with the main
model (Table 4). After varying the predicted adjustments using residual shifts obtained by
resampling calibration events, the selected elements remain unchanged in 95.7% of cases,
while the exact order is preserved in only 0.04% (Appendix Table A5). These alternative
orders lose only 0.147 points on average under the original predictions, suggesting that
element selection is relatively insensitive to the tested changes in predicted scores.

Table 4: Optimization results using base values and predicted technical scores

Score used for selection                        Programs    Mean differ-      SD      Median Positive dif-
                                                           ence (points) (points)   difference ference (%)
                                                                                     (points)

Nominal BV only                                    2,500           6.81      6.24        5.96      90.4%
Expected technical score without athlete           2,500           7.72      6.46        6.77      93.2%
history
Expected technical score with athlete history      2,500           8.25      6.48        7.31      94.6%
(main model)
Notes: Every recommended program is evaluated with the main model; differences are recommended
minus observed scores.

    When both layouts are scored using nominal BV, second half bonuses, and reductions
for repeated solo jumps, the optimized layouts score 8.73 points higher on average (Table 5).
Note that these are the same program recommendations as in the 6.81-point comparison
in Table 4; only the evaluation changes, with no predicted adjustments included. Next, if
the optimized difficulty is limited to that of the skater’s hardest recent complete program,
the mean difference under the main model is 5.20 points and is positive in 83.5% of
feasible comparisons. Thus, a positive average difference remains even when combining
previously demonstrated elements cannot raise total nominal BV above that recent limit.
Additionally, the mean difference is 7.02 points among the 537 holdout programs for
which all observed elements appear in the candidate set (Table 5). In the remaining 1,963
programs, at least one observed element is absent from the candidate set, and thus the
comparison involves an observed program that could not be selected by the algorithm.
    The gains also vary with competitive level. Skaters with recent top six free-skate
finishes at major events have a mean estimated gain of 10.36, compared with 7.99 for
the remaining skaters (Appendix Table A6). However, when programs are grouped by
the recorded TES, the mean gain is lower in the highest tercile (7.73 points) than in the
lowest (8.81 points).
   Finally, the observed program may also differ from what the skater intended to perform.
The 115 submitted plans provide a reference for comparing the recommendations with
the intended content. Layouts generated by the main model exceed these plans by 4.73
points on average, in contrast with 8.25 points against observed holdout layouts (Table 5).
Estimated differences are positive in 93.9% of the comparisons with submitted plans,
suggesting that, at least for this subsample, the result cannot be explained solely by

                                                    18

deviations from planned content on competition day.

Table 5: Optimization results using BV scoring, a difficulty limit, and alternative reference
programs

Comparison                   Evaluation of both    Programs      Mean dif-      SD      Median      Positive
                             layouts                               ference (points)   difference      differ-
                                                                  (points)             (points)    ence (%)

Selection using BV        BV, bonuses, repeti-           2,500        8.73    7.03         7.87       94.4%
                          tion reductions
Main model with recent    Main model predic-             2,477        5.20    6.18         4.35       83.5%
difficulty limit          tions
Main model: all observed  Main model predic-              537         7.02    5.18         5.73     100.0%
elements available        tions
Main model: some observed Main model predic-             1,963        8.59    6.75         7.72       93.1%
elements unavailable      tions
Main model: submitted     Main model predic-              115         4.73    4.78         2.98       93.9%
plans as the reference    tions
Notes: Differences are optimized minus reference scores; references are observed programs in the first four
rows and submitted plans in the last. The BV row evaluates the programs selected using BV in Table 4
without execution predictions. The difficulty limit caps nominal BV, including bonus and repetition
factors, at the skater’s highest credited BV total in a complete program during the preceding 730 days.



5.5. Case studies
    Two programs illustrate two possible routes to a higher expected technical score:
through a higher BV or through all contributing factors (Table 6). For Adam Siao Him Fa
at the 2024 European Championships, the main model changes two elements and reorders
six. As a result, an 8.10-point increase in BV and a better bonus placement outweigh
a 1.00-point decline in predicted technical adjustment. Using his submitted plan as the
reference gives an estimate of 4.85 points, compared with 7.79 for the observed layout.
This is consistent with changes in content contributing to the larger difference.
   Tatsuya Tsuboi’s program at the 2022 MK John Wilson Trophy undergoes a broader
redesign under the main model. Six elements change and five are repositioned, while BV,
predicted technical adjustment, and bonus placement all contribute positively (5.40, 2.02,
and 1.02 points, respectively; see Table 6). Together, the cases show that the estimated
gains can arise from changes in content and order in different proportions.




                                                    19

Table 6: Score decomposition and layout changes in two cases

Case and refer-    Reference Optimized Difference     BV       Technical Bonus   Elements      Elements
ence                   score     score                       adjustment           changed   repositioned

Siao Him Fa:          100.47    108.27       7.79     8.10        -1.00   0.69         2              6
observed
Siao Him Fa:          103.41    108.27       4.85     5.10        -1.11   0.86         2              6
submitted
Tsuboi: observed       74.47     82.91       8.44     5.40         2.02   1.02         6              5
Notes: The cases are Adam Siao Him Fa at the 2024 European Championships and Tatsuya Tsuboi at
the 2022 MK John Wilson Trophy. Scores are expected technical scores from the main model. Differences
are optimized minus reference scores. Calculations use unrounded scores.


6. Discussion

    Program construction in figure skating offers several ways to increase the expected
technical score: changing the elements and combinations by choosing from the known
repertoire, rearranging them, and also learning new, more difficult moves. The main
model considers the first two options together. Its estimated difference of 8.25 points is
substantial: for perspective, consecutive finishers among the 24 finalists in men’s singles at
the 2026 Olympics were separated by 3.88 points on average, while fourth-placed Junhwan
Cha missed the bronze medal by just 0.98 points (International Skating Union, 2026).
Nevertheless, the practical meaning of the estimated gain depends on the content available
to the skater and the feasibility of the proposed order.
    This study develops the empirical formulation of the routine construction problem
examined by Koppel and Yu (2022). Their analysis assumes that athletes perform each
available skill with a known, fixed execution deduction. Here, historical performances
provide the demonstrated repertoire and estimates of technical adjustments that vary across
athletes and elements along with their positions. Furthermore, the dynamic formulation
also permits earlier content to affect later element scores. The main contribution of the
paper is the optimization framework that selects and orders elements to form a complete
program, maximizing expected technical score under the composition rules. Coaches
and choreographers can assess these recommendations using actual data from practice
sessions and their knowledge of the athlete. Where alternative orders have similar expected
technical scores, musical phrasing, preferred transitions, and recovery needs can guide the
eventual choice.

6.1. Limitations, further research, and practical implementation
    The principal limitation is that redesigned programs have not been performed. Chrono-
logical evaluation tests prediction on later observed performances, while in optimization
comparison, one has to score alternative layouts using the fitted model. Changing an
element’s position also changes the surrounding program, which may affect execution
in ways that the predictors do not capture. A skater’s condition and confidence at a
particular competition may affect both element placement and execution, but these factors


                                                 20

are not directly recorded in the protocols. Therefore, testing redesigned programs would
help establish how well the estimated position effects transfer to new layouts.
    Next, the limitation is that the main model assigns a predicted score to each element
and position without conditioning on the other elements selected for that program. While
the dynamic model represents specified influences of earlier content and errors, other
interactions remain unmodeled, which leaves room for further improvement.
    Also, prediction errors can affect both the selected layout and its estimated gain. The
technical adjustment model explains approximately one third of the observed variation
and has an RMSE close to one point per element. Considerable variation therefore
remains unexplained. I assess the implications for program choice through the sensitivity
analysis, which shows that element selection is stable under the tested changes in predicted
scores. Still, improving predictive quality remains an important direction for further
research, potentially through information on current training form and alternative model
specifications. One possible approach to addressing the consequences of prediction errors
for program choice is Smart “Predict, then Optimize”, which incorporates the optimization
problem into predictor training (Elmachtoub & Grigas, 2021). Applying this approach
would require accounting for the limited information in competition protocols, which
record execution only for the elements and positions actually performed.
    Past performances may also provide an incomplete picture of skaters’ current capabili-
ties. For instance, an element attempted months earlier may no longer be available because
of injury, loss of confidence, lack of conditioning, or changes in technique. Conversely,
newly learned elements may not yet appear in competition protocols. The window of 730
days balances recency and coverage, but the useful horizon can differ between skaters.
   Even when the selected content suits the skater’s current capabilities, the total segment
score also depends on PCS and separate deductions, which remain outside the objective.
The predicted technical adjustment includes both panel GOE and changes in credited BV
caused by technical calls. Extending the objective to the full segment score would require
predictions for PCS and deductions, while distinguishing these additional outcomes from
the effect of errors already captured in TES.
   Choreography imposes further complications. An optimal layout can satisfy the
encoded technical rules yet be difficult to connect or perform to the intended music; it
may also reduce PCS. Moreover, the suitability of the layout for a specific athlete may
depend on the skaters’ embodiment of artistry (Ji, 2022). Separate linear constraints
could therefore exclude impractical transitions or reserve positions for musical structure
and recovery.
   Speaking about TES, bonus eligibility introduces a further timing limitation: it depends
on elapsed time, which the model approximates with a positional boundary inferred from
protocol marks. This boundary stays fixed when the program is rearranged, but a different
order may change whether a jump begins in the second half. Planned element timing data
would allow bonus eligibility and recovery intervals to be evaluated in elapsed time.
   The dynamic model takes into account the path into an element, which the position


                                            21

alone cannot describe. Earlier severe execution errors are associated with a small reduction
in later performance compared with the main model’s predictions. Choking under pressure
is one possible mechanism: a mistake may disrupt concentration or confidence (Baumeister
& Showers, 1986). The protocols contain no direct measure of psychological pressure, and
the threshold used to define a severe execution error is based on the mean of the individual
GOEs. The modest improvement in validation metrics supports retaining carryover as an
extension whose psychological interpretation requires further investigation.
    Across the eight specified load profiles, the estimated nonnegative penalty is zero, and
adding load leaves validation RMSE unchanged. The result persists when load is calibrated
without severe error carryover; therefore, the competition between the two states does not
by itself explain the zero coefficient. Note that these findings only concern the profiles and
calibration considered, and several features of the data could contribute to the positive
unrestricted load associations. First, coaches choose which demanding elements a skater
attempts and where they appear, so more demanding observed programs may also be
performed by skaters in better current condition. Second, element position and athlete
history may also absorb some average deterioration, leaving limited extra variation for the
load state. These are potential explanations, and the present analysis cannot determine
their relative importance. However, direct measurements could help refine the element
loads. Physiological assessment in figure skating includes measurements of heart rate and
blood lactate (Vescovi & VanHeest, 2018). Repeated recording, combined with element
timings and ratings of perceived exertion, could inform the loads for individual skaters.
Collected psychological data could also help distinguish physical fatigue from responses to
earlier errors.
    Cycling applications point to the importance of connecting optimization with athlete
measurements and coaching practice (Boillet et al., 2024; Cooper et al., 2026). A similar
collaboration in figure skating would allow coaching staff to select recommendations for
training and compare them with existing programs over repeated performances. The
practical implementation can involve restricting or extending candidate sets and order
of elements, accounting for injuries, transitions, spin placement, music, and available
recovery time by imposing additional constraints and modifying the objective function.
The expected scores for newly learned elements can be assessed through repeated attempts
during practice sessions. Preparation time may further restrict the changes that are
practical before a competition. The model could limit the number of elements replaced or
repositioned relative to the skater’s current program. Such limits would allow coaches
to compare modest program revisions with more extensive redesigns, and a set of extra
constraints could account for the time needed to rehearse new elements or transitions and
adapt choreography.
   Competition circumstances may also justify a different objective. For instance, a skater
protecting a lead after the short program may place more weight on avoiding a poor score,
while one needing an exceptional performance may accept more risk. Such choices can be
supported by changing an objective function or adding additional constraints. However,
objectives based on ranking or medal probabilities would require incorporating estimates


                                             22

of rivals’ performances into the modeling framework.
   Finally, the results apply to the senior singles sample and its historical scoring rules.
Therefore, future applications must update both rule constraints and score conversion
when the rules change (International Skating Union, 2024). The same argument applies
when using the model for juniors or other disciplines. Other judged sports such as
gymnastics, diving, freestyle skiing, and snowboarding also involve selecting technical
content and order under composition rules. Applying the approach in these cases would
require different scoring constraints and execution estimates, with attention to each sport’s
judging and opportunities to change the plan during performance.


7. Conclusion

   This paper presents a framework for selecting and ordering technical elements of a
complete free skate using information from a skater’s past performances. Across the
programs examined, changes in content and order produce substantial differences in
expected technical score within the demonstrated repertoire. In the dynamic model,
severe error carryover often changes the preferred order while leaving the selected content
unchanged.
    The resulting layouts provide concrete alternatives to consider before time is committed
to preparation and rehearsal. As information from training and additional practical
constraints become available, the same framework could support program choices more
closely tailored to the athlete’s current capabilities and the demands of a particular
competition.


Funding

   Support from the Basic Research Program of HSE University is gratefully acknowledged
(HSE-BR-2025-082).


Declaration of generative AI and AI-assisted technologies in the writing process

    GPT-5.6 Sol was used to assist throughout manuscript preparation. After using this
tool, the author reviewed and edited the content as needed and takes full responsibility
for the content of this work.


References

Bailey, M. D., & Nowak, M. (2018). MeetOpt: A multi-event coaching decision support
       system. Decision Support Systems, 112, 60–75. https://www.sciencedirect.
       com/science/article/pii/S0167923618301040
Baumeister, R. F., & Showers, C. J. (1986). A review of paradoxical performance effects:
       Choking under pressure in sports and mental tests. European Journal of Social
       Psychology, 16 (4), 361–383. https://doi.org/10.1002/ejsp.2420160405

                                             23

Beal, R., Norman, T. J., & Ramchurn, S. D. (2020). Optimising daily fantasy sports
        teams with artificial intelligence. International Journal of Computer Science in
        Sport, 19 (2), 21–35. https://doi.org/10.2478/ijcss-2020-0008
Becker, A., & Sun, X. A. (2016). An analytical approach for fantasy football draft and
        lineup management. Journal of Quantitative Analysis in Sports, 12 (1), 17–30.
        https://doi.org/10.1515/jqas-2013-0009
Boillet, A., Noble, M., Sachet, I., Messonnier, L. A., & Cohen, C. (2024). Individualized
        optimal strategy in team pursuit for track cycling. Scientific Reports, 14 (1), 25308.
        https://doi.org/10.1038/s41598-024-75963-4
Bonomo, F., Durán, G., & Marenco, J. (2014). Mathematical programming as a tool
        for virtual soccer coaches: A case study of a fantasy sport game. International
       Transactions in Operational Research, 21 (3), 399–414. https://doi.org/10.
        1111/itor.12068
Bruine de Bruin, W. (2005). Save the last dance for me: Unwanted serial position effects
        in jury evaluations. Acta Psychologica, 118 (3), 245–260. https://doi.org/10.
        1016/j.actpsy.2004.08.005
Bucciol, A., & Castagnetti, A. (2020). Choking under pressure in archery. Journal of
        Behavioral and Experimental Economics, 89, 101581. https://doi.org/10.1016/
        j.socec.2020.101581
Bühren, C., Gschwend, M., & Krumer, A. (2024). Expectations, gender, and choking
        under pressure: Evidence from alpine skiing. Journal of Economic Psychology, 100,
        102692. https://doi.org/10.1016/j.joep.2023.102692
Capelazzi, G. (2021). Karen Chen finishes in fourth place at the 2021 World Championships
       – Figure Skaters Online. https : / / figureskatersonline . com / news / 2021 /
        03 / 27 / karen - chen - finishes - in - fourth - place - at - the - 2021 - world -
        championships/
Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. Proceedings
       of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and
        Data Mining, 785–794. https://doi.org/10.1145/2939672.2939785
Cheng, D., & Gonzalez, J. (2022). Technical and program component scores frozen together:
        Difficulty bias and outcome prediction in international figure skating. Maths and
        Sports, 4 (1). https://janeway.uncpress.org/ms/article/id/1220/
Chikish, Y. (2026). Multiple reference points and economic decisions: Evidence from
        figure skating data. International Journal of Sport Finance, 21 (1), 53–70. https:
        //doi.org/10.1177/15586235251413038
Cohen-Zada, D., Krumer, A., Rosenboim, M., & Shapir, O. M. (2017). Choking under
        pressure and gender: Evidence from professional tennis. Journal of Economic
        Psychology, 61, 176–190. https://doi.org/10.1016/j.joep.2017.04.005
Cooper, R., Golich, L., Griffin, C., Hailstone, J., Miller, J., & Sutton, G. (2026). Project
        4:05: Optimizing USA Cycling’s women’s team pursuit gold. INFORMS Journal
       on Applied Analytics, 56 (1), 5–22. https://doi.org/10.1287/inte.2025.0283
Elmachtoub, A. N., & Grigas, P. (2021). Smart “Predict, then Optimize”. Management
        Science, 68 (1), 9–26. https://doi.org/10.1287/mnsc.2020.3922


                                             24

Findlay, L. C., & Ste-Marie, D. M. (2004). A reputation bias in figure skating judging.
        Journal of Sport and Exercise Psychology, 26 (1), 154–166. https://journals.
        humankinetics.com/view/journals/jsep/26/1/article-p154.xml
Graham, B. A. (2024). US prodigy Ilia Malinin drills six quads to win first world figure
        skating title. The Guardian. https://www.theguardian.com/sport/2024/mar/
        23/ilia-malinin-figure-skating-world-championships
Graham, B. A. (2026). Anatomy of an upset: How Ilia Malinin lost Olympic figure skating
        gold. The Guardian. https://www.theguardian.com/sport/2026/feb/14/ilia-
        malinin-analyis-figure-skating-upset-scoring
Harb-Wu, K., & Krumer, A. (2019). Choking under pressure in front of a supportive
        audience: Evidence from professional biathlon. Journal of Economic Behavior &
        Organization, 166, 246–262. https://doi.org/10.1016/j.jebo.2019.09.001
Hirosawa, S. (2026). Can machine learning robustly predict grade of execution in figure
        skating jumps from kinematic features across competitions : A case study of
        ladies’ double Axel at the World Championships. Journal of Big Data. https:
        //doi.org/10.1186/s40537-026-01469-7
Hirosawa, S., Watanabe, M., & Aoki, Y. (2022). Determinant analysis and developing
        evaluation indicators of grade of execution score of double Axel jump in figure
        skating. Journal of Sports Sciences, 40 (4), 470–481. https://doi.org/10.1080/
        02640414.2021.1997407
International Skating Union. (2018). Single & pair skating: Scale of values, levels of
        difficulty and guidelines for marking grade of execution, season 2018/19 (ISU
        Communication No. 2186).
International Skating Union. (2019). Single & pair skating: Scale of values, season 2019/20
        (ISU Communication No. 2253).
International Skating Union. (2022). Single & pair skating: Scale of values, season
        2022/23 (ISU Communication No. 2475). https : / / isu - d8g8b4b7ece7aphs .
        a03 . azurefd . net / isudamcontainer / CMS / isucommunications / pdf /
        2475SPSOV2022231731577372.pdf
International Skating Union. (2024). Special regulations & technical rules, single & pair
        skating and ice dance.
International Skating Union. (2026). Olympic Winter Games 2026 - men single skating.
        https://results.isu.org/results/season2526/owg2026/CAT001RS.htm
Ji, Z. (2022). Gliding on the edge of the iron cage: Performing rationality and artistry in
        the sport of figure skating. American Journal of Cultural Sociology, 10 (4), 657–675.
        https://doi.org/10.1057/s41290-022-00178-x
King, D., Smith, S., Higginson, B., Muncasy, B., & Scheirman, G. (2004). Figure skating:
        Characteristics of triple and quadruple toe-loops performed during the Salt Lake
        City 2002 Winter Olympics. Sports Biomechanics, 3 (1), 109–123. https://doi.
        org/10.1080/14763140408522833
King, D. L. (2005). Performing triple and quadruple figure skating jumps: Implications
        for training. Canadian Journal of Applied Physiology, 30 (6), 743–753. https :
        //doi.org/10.1139/h05-153


                                            25

Kjaer, M., & Larsson, B. (1992). Physiological profile and incidence of injuries among elite
        figure skaters. Journal of Sports Sciences, 10, 29–36. https://www.tandfonline.
        com/doi/abs/10.1080/02640419208729904
Koga, A., Bai, X., Jia, Y., & Liu, J. (2025). Lower limb biomechanical differences between
        jumps with different number of rotations in youth figure skaters. Frontiers in
        Bioengineering and Biotechnology, 13, 1606817. https://www.frontiersin.org/
        journals / bioengineering - and - biotechnology / articles / 10 . 3389 / fbioe .
        2025.1606817/full
Koppel, J., & Yu, Y. W. (2022). Skiing is easy, gymnastics is hard: Complexity of
        routine construction in Olympic sports. In P. Fraigniaud & Y. Uno (Eds.), 11th
        International Conference on Fun with Algorithms (FUN 2022) (17:1–17:20, Vol. 226).
        Schloss Dagstuhl – Leibniz-Zentrum für Informatik. https://doi.org/10.4230/
        LIPICS.FUN.2022.17
Li, C., & Zhao, Y. (2024). Gender differences in skilled performance under failure com-
        petitive environments: Evidence from elite archers. Frontiers in Psychology, 15,
        1468978. https://doi.org/10.3389/fpsyg.2024.1468978
Litman, C., & Stratmann, T. (2018). Judging on thin ice: The effects of group membership
        on evaluation. Oxford Economic Papers, 70 (3), 763–783. https://doi.org/10.
        1093/oep/gpx054
Min, J. (2022). Effects of mixed-gender competition: Choking under pressure in a dynamic
        tournament. International Journal of Environmental Research and Public Health,
       19 (8), 4925. https://doi.org/10.3390/ijerph19084925
Mišić, V. V., & Perakis, G. (2020). Data analytics in operations management: A review.
        Manufacturing & Service Operations Management, 22 (1), 158–169. https://doi.
        org/10.1287/msom.2019.0805
Ötting, M., Deutscher, C., Schneemann, S., Langrock, R., Gehrmann, S., & Scholten,
        H. (2020). Performance under pressure in skill tasks: An analysis of professional
        darts. PLOS ONE, 15 (2), e0228870. https://doi.org/10.1371/journal.pone.
        0228870
Papageorgiou, G., Sarlis, V., & Tjortjis, C. (2025). An innovative method for accurate
        NBA player performance forecasting and line-up optimization in daily fantasy
        sports. International Journal of Data Science and Analytics, 20 (2), 1215–1238.
        https://doi.org/10.1007/s41060-024-00523-y
Sands, W. A., Kimmel, W. L., McNeal, J. R., Murray, S. R., & Stone, M. H. (2012). A
        comparison of pairs figure skaters in repeated jumps. Journal of Sports Science
       & Medicine, 11 (1), 102–108. https : / / pmc . ncbi . nlm . nih . gov / articles /
        PMC3737852/
Slater, P. (2021, March). Anna Shcherbakova takes world title in FSR sweep. https:
        //www.goldenskate.com/2021-worlds-ladies-free-skate/
Smith, J. E., & Winkler, R. L. (2006). The optimizer’s curse: Skepticism and postdecision
        surprise in decision analysis. Management Science, 52 (3), 311–322. https://doi.
        org/10.1287/mnsc.1050.0451



                                            26

Stolyarov, A., & Vasiliev, G. (2017). Predict to succeed: Optimal sequential fantasy
       football squad formation using machine learning tools.
Vescovi, J. D., & VanHeest, J. L. (2018). Physiology and physiological assessment of
       figure skating. In The science of figure skating (pp. 1–12). Routledge. https :
       / / www . taylorfrancis . com / chapters / edit / 10 . 4324 / 9781315387741 - 1 /
       physiology- physiological- assessment- figure- skating- jason- vescovi-
       jaci-vanheest
Wright, M. B. (2009). 50 years of OR in sport. Journal of the Operational Research Society,
       60 (sup1), S161–S168. https://doi.org/10.1057/jors.2008.170
Zitzewitz, E. (2006). Nationalism in winter sports judging and its lessons for organizational
       decision making. Journal of Economics & Management Strategy, 15 (1), 67–99.
       https://doi.org/10.1111/j.1530-9134.2006.00092.x
Zitzewitz, E. (2014). Does transparency reduce favoritism and corruption? evidence from
       the reform of figure skating judging. Journal of Sports Economics, 15 (1), 3–30.
       https://doi.org/10/f5np5g




                                            27

Appendix

Table A1: Candidate elements and coverage under alternative historical windows

Historical window          No prior el-      Mean can-           Median       Mean cov-    Complete
                           ements (%)          didates        candidates      erage (%) coverage (%)

365 days                           20.7            15.35              17            60.8            10.5
730 days                           17.6            18.57              20            65.5            14.7
All prior history                  16.9            21.40              21            67.4            17.8
Notes: All windows use 13,876 programs. Candidates are distinct elements from earlier appearances.
Coverage is the share of distinct observed elements available historically, averaged across programs. The
main window is 730 days.


Table A2: Probability calibration and carryover after severe execution errors

Quantity                                                                                       Estimate

Probability calibration intercept                                                                 0.0944
Probability calibration slope                                                                     1.0195
Mean predicted probability in the holdout (%)                                                       17.9
Observed severe error frequency in the holdout (%)                                                  18.4
Selected carryover decay ρ                                                                          0.80
Validation RMSE, intercept only                                                                   1.0732
Validation RMSE, carryover model                                                                  1.0683
Carryover coefficient before correction (β)
                                         ˆ︁                                                      -0.1667
Final carryover penalty coefficient γ                                                             0.1662
Mean implied penalty per validation program                                                       1.0780
95th percentile of the implied program penalty                                                    2.5438
Notes: Severe errors have an untrimmed mean individual GOE of -2 or lower. RMSE and penalties are
in points. RMSE uses temporal validation; the association and penalty are estimated using all training
residuals. The correction multiplies the magnitude of the negative coefficient by nG /(nG + 250) = 0.9965,
where nG counts observations following earlier errors (71,362 elements). The mean implied program
penalty is below 5 points and its 95th percentile is below 10 points, so γ is not further reduced.




                                                   28

Table A3: Element load profiles and calibration results

                                      Panel A. Jump load profiles

Profile                                  Single      Double           Triple   Quadruple          Additional
                                                                                                   Axel load

Moderate jump differences                  0.45           0.70         1.00          1.20                0.10
Rotation based                             0.33           0.67         1.00          1.33                0.17
Large jump differences                     0.25           0.55         1.00          1.60                0.25
Lower nonjump loads                        0.33           0.67         1.00          1.33                0.17
Higher nonjump loads                       0.33           0.67         1.00          1.33                0.17
Small jump differences                     0.70           0.85         1.00          1.15                0.05
Higher quadruple load                      0.20           0.45         1.00          2.00                0.30
Nearly equal loads                         0.85           0.90         1.00          1.10                0.05

          Panel B. Other element loads and their association with prediction errors

Profile                                   Spin    Step sequence         Choreographic           Load associa-
                                                                             sequence         tion coefficient

Moderate jump differences                 0.40              0.55                  0.45                  0.063
Rotation based                            0.50              0.75                  0.55                  0.060
Large jump differences                    0.65              1.00                  0.75                  0.057
Lower nonjump loads                       0.20              0.30                  0.25                  0.069
Higher nonjump loads                      0.80              1.20                  1.00                  0.049
Small jump differences                    0.55              0.75                  0.60                  0.052
Higher quadruple load                     0.45              0.70                  0.55                  0.063
Nearly equal loads                        0.90              1.00                  0.90                  0.042

                        Panel C. Estimated penalties and validation error

Model used for calibration                                Carryover     Load penalty λv Validation RMSE
                                                          penalty γ

Severe error carryover                                       0.1610                      -             1.0683
Accumulated load                                                  -                      0             1.0732
Severe error carryover and accumulated                       0.1610                      0             1.0683
load
Notes: Loads are relative to a non-Axel triple jump (one unit). For Axel jumps, the additional Axel load
is added to the load for the corresponding rotation category; combinations and sequences sum the loads
of their jumps. Panel B reports the association between accumulated load and score prediction errors,
accounting for carryover from earlier severe errors. Coefficients may be positive or negative. Panel C
uses coefficients fitted on earlier calibration data; Table A2 reports the final coefficient using all training
residuals.




                                                     29

Table A4: Predictor importance in the technical adjustment model

Predictor                                                                             XGBoost gain
                                                                                     importance (%)

Prior technical adjustment for the same element                                                 34.02
Total jump rotation                                                                             12.53
Maximum jump rotation                                                                           11.33
Prior best segment score                                                                         9.37
Number of jumps in the element                                                                   7.68
Double or easier jump indicator                                                                  4.74
Prior mean rank                                                                                  3.72
Jump indicator                                                                                   3.25
Start order                                                                                      2.46
Jump combination indicator                                                                       2.28
Quadruple jump indicator                                                                         2.13
Program position                                                                                 1.99
Triple jump indicator                                                                            1.72
Axel jump indicator                                                                              1.10
Gender indicator                                                                                 0.73
Jump sequence indicator                                                                          0.54
Choreographic sequence indicator                                                                 0.29
Spin indicator                                                                                   0.12
Step sequence indicator                                                                          0.01




Table A5: Stability of program recommendations

Quantity                                                                                      Result

Unchanged element selection (%)                                                                  95.7
Unchanged exact order (%)                                                                        0.04
Mean score loss (points)                                                                        0.147
Median score loss (points)                                                                      0.072
90th percentile of score loss (points)                                                          0.355
Notes: Percentages show how often the original element selection or exact order is preserved across
the 2,700 recommendations obtained after varying the predicted adjustments. Score loss is the original
recommendation’s score minus the alternative recommendation’s score, both evaluated with the original
main model predictions.




                                                  30

Table A6: Differences in expected technical score by sample and skater group

                                        Panel A. Full sample

Sample or group                        Programs        Feasible      Mean        SD    Median     Positive
                                                                                                    differ-
                                                                                                 ence (%)

All programs                                13,876      13,674        6.66      6.25      5.22        94.1
Recent top six at major-event free           1,072       1,072       10.10      7.33      8.51        99.4
skates
Other skaters                               12,804      12,602        6.37      6.06      4.97        93.6

             Panel B. Holdout programs allowing changes in content and order

Sample or group                               Programs            Mean         SD      Median     Positive
                                                                                                    differ-
                                                                                                 ence (%)

All programs                                         2,500         8.25       6.48       7.31         94.6
Recent top six at major-event free skates              279        10.36       7.21       9.29         99.6
Other skaters                                        2,221         7.99       6.33       7.10         93.9
Major international events                             156         9.07       5.83       7.83         99.4
Highest third of recorded TES                          833         7.73       6.58       6.46         94.5
Lowest third of recorded TES                           833         8.81       6.86       8.13         93.0

                              Panel C. Selected skaters, full sample

Skater                                        Programs            Mean         SD      Median     Positive
                                                                                                    differ-
                                                                                                 ence (%)

Ilia Malinin                                           21          7.91      10.52       4.90        85.7
Anna Shcherbakova                                      19          9.74       7.43       9.91        94.7
Alexandra Trusova                                      21         13.13       8.38      12.49       100.0
Adam Siao Him Fa                                       38         11.82       7.20      11.92       100.0
Yuzuru Hanyu                                           13          9.19       8.58      11.75        92.3
Nathan Chen                                            20         11.09       9.58       9.63        95.0
Notes: Differences are optimized minus observed scores under the main model, in points. Recent top
six status requires an earlier senior individual top six finish in the free skate at the Olympics, World
Championships, European Championships, Four Continents, or Grand Prix Final within 730 days. These
events, along with the World Team Trophy, form the major international events group.




                                                      31
