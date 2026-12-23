<!-- source: library/preprints/arXiv/2026/2026 - Scandalous Characterizing Knowing Error in Football Decisions - Mohammady.pdf -->
<!-- item: https://arxiv.org/abs/2612.37045 -->
<!-- authors: Meisam Mohammady -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Scandalous: Characterizing Knowing Error in Football Decisions

                                                    Scandalous: Characterizing Knowing Error
                                                              in Football Decisions
                                                     A modular certification framework with sharp conditional guarantees

                                                                                 Meisam Mohammady

                                                                                   29 November 2026
arXiv:2612.37045v1 [stat.AP] 30 Nov 2026




                                                                         Research manuscript, revised version 4.0



                                                                                         Abstract
                                                    Scandalous characterizes the probability that an incorrect officiating action was taken
                                                with knowledge of the required correct action. With mistake probability e > 0 and a
                                                same-scope actual-knowledge floor κ, the sharp lower bound on knowledge conditional on
                                                mistake is max{0, 1 − (1 − κ)/e}. Our Scandalous Certification Theorem composes valid
                                                verdict, reference-reliability and knowledge guarantees without assuming independence be-
                                                tween their validity events. A worked Arsenal–Manchester City case gives an exact condi-
                                                tional incident-score interval of [82.70, 92.70] under declared reviewer, phase and knowledge
                                                assumptions, and a separately reported public-evidence index. A three-season benchmark
                                                links all 1,140 Premier League fixtures to 159 public decision questions, 290 audience polls
                                                and 18 detailed cases with 42 attributed person–target records. The focal incident shares
                                                the highest strict commentary index with seven historical cases, illustrating both strong
                                                opposition and the limits of unanimity. Separate referee data yield AUC 0.832 and 24.8%
                                                error capture at a 10% audit budget. Four exact synthetic ablations isolate reference er-
                                                ror, probe validity, transport and observation dependence: valid procedures remain below
                                                their 5% false-certificate budget, whereas treating replicated records as independent raises
                                                false certificates from 1.59% to 26.42%. The evidence supports observable audit fidelity and
                                                conditional mathematical soundness; actual knowledge remains unmeasured in the public
                                                match records.

                                           Keywords: football officiating; crowdsourced judgments; partial identification; calibration;
                                           referee qualification; statistical auditing; video assistant referee.


                                           1    Introduction
                                           Spain’s quarter-final against co-host South Korea at the 2002 World Cup offers a motivating ex-
                                           ample. In Gwangju on 22 June, the match finished 0–0 after extra time; South Korea advanced
                                           5–3 on penalties.[1] Two Spanish scoring sequences were ruled out: a second-half free-kick se-
                                           quence for an alleged attacking infringement, and an extra-time cross after an assistant signalled
                                           that the ball had crossed the byline.[2, 3] The decisions prompted immediate controversy.[4] Yet
                                           the disputed flag does not by itself establish what the official knew at that moment, and the
                                           later header does not identify what would have happened without the whistle.[2] We use this
                                           episode to motivate a measurement problem, rather than as a finding of corruption.




                                                                                             1

 Box 1. Two questions for a disputed call
 Verdict: Was the action required of this official different from the action chosen?
 Knowledge: Did the official know that required action when making the choice?
 A replay, a second opinion, or a large panel may strengthen evidence about the verdict. To charac-
 terize knowing error, the analysis must also explain what supports the knowledge claim. Scandalous
 makes both parts explicit.

   This distinction is relevant whenever officials are expected to exercise expertise. A qualifi-
cation or appointment creates a professional expectation; an assessment of actual knowledge
asks whether that expectation was met in the audited context. Evidence of a wrong decision
and evidence of knowledge therefore play different roles. Combining them requires a model that
identifies the official, the required action, the decision time, and the information available for
that choice.

The central idea. Lack of knowledge can explain only as much error as the total probability
of lacking knowledge permits. If a decision population has a 20% mistake rate and at least 95%
actual knowledge, at most five percentage points of error can be assigned to lack of knowledge.
At least fifteen percentage points must then be knowing error: at least 75% of mistakes involve
knowledge. These are illustrative premises, not measurements of the 2002 match. Section 4
proves the result and constructs distributions attaining its endpoints.

The main result: the Scandalous Certification Theorem. The framework turns this
observation into a guarantee that can be checked component by component. A verdict module
supplies evidence about mistakes. A reference-reliability module accounts for fallible review-
ers. A knowledge module supplies an actual-knowledge restriction, with a stated allowance for
measurement error and differences between testing and live decisions. The Scandalous Cer-
tification Theorem (Theorem 5.1) propagates valid guarantees from these modules to a lower
bound on knowledge conditional on mistake. The module assumptions, their scope, and their
failure probabilities remain visible in the final certificate.
   The guarantee has two useful properties. First, the conditional bounds are sharp: they
describe every probability compatible with the supplied constraints. Second, their validity does
not require independence between knowledge and error, or independence between the modules’
validity events. The confidence guarantee still depends on valid input bounds. Certification is
therefore a mathematical implication accompanied by a measurement record; it is not a label
attached to an unverified probability.

What the paper contributes.           The paper develops three connected contributions:

  1. A precise target and sharp characterization. We define knowing error for a par-
     ticular role and time, distinguish knowledge from knowledge conditional on mistake, and
     identify the full set of compatible probabilities.

  2. A modular certificate with auditable premises. We connect verdict evidence, ref-
     erence uncertainty, knowledge measurements, and transport assumptions. Required pro-
     fessional standards yield a separate tradeoff between knowing error and a shortfall in
     knowledge.

  3. A case-led, reproducible evaluation. We work through Arsenal–Manchester City,
     then place its evidence profile alongside named expert views and audience polls from
     other matches. A complete three-season Premier League fixture frame keeps unobserved

                                                  2

      matches visible. Public referee experiments test verdict fidelity, and exact diagnostic
      ablations test the assumptions needed for reliable certification.

   The evaluation connects three forms of evidence. First, the focal case gives an exact,
assumption-conditional knowing-error interval and a separately labelled public-evidence index.
Second, the historical benchmark covers all 1,140 fixtures in the last three completed seasons,
2023/24–2025/26, and links the public decision and opinion records actually recovered. Third,
constructed populations with known latent states isolate four certification failure modes. No
real-match dataset labels actual knowledge; the paper therefore tests observable fidelity and the
mathematical validity of the complete procedure without conflating those targets.
   Two results illustrate why this separation is productive. In the clip experiment, the highest-
scoring 10% of ratings captures 24.8% of disagreements with a separate expert reference. In
an exact dependence stress, treating ten copies of each observation as independent raises false
positive certificates from 1.59% to 26.42%. The first finding supports efficient verdict auditing;
the second identifies a specific condition required for a trustworthy knowing-error guarantee.

Relation to existing work. Observer-error models estimate reviewer reliability and latent
labels under explicit measurement assumptions.[5, 6] Calibration and proper scoring rules eval-
uate whether numerical predictions have a justified probability interpretation.[7, 8] Football
research studies replay conditions, VAR outcomes, and probabilistic referee assessment.[9–11]
These lines of work inform the inputs to Scandalous. The joint-event bounds and probability
rules used here are classical; the research contribution is their explicit formulation for knowing-
error auditing and the conditions under which the resulting certificate is valid. Partial identifi-
cation provides the appropriate language when evidence determines an interval rather than one
latent probability.[12]

Reading the paper. Section 2 introduces the variables. Section 3 teaches the calculation
through the focal match and a three-appeal historical comparison. Sections 4 and 5 derive and
certify the general method. Sections 6 and 7 report the benchmark, cross-view comparisons
and targeted ablations. Appendix A develops all theoretical results in one connected sequence,
from non-identification to sharp bounds, measurement, composition, match comparison and
controlled testing.


2     Preliminaries
2.1   One role, one decision

The unit of analysis is a decision opportunity for a specified official at a specified time. Let Di
be the chosen action and Ti the correct action required of that role. The action must be within
the official’s authority and control. For example, a referee’s penalty decision and VAR’s decision
to recommend a review are different targets, governed by their respective procedures.[13, 14]
   Let Ki = 1 mean that the official actually knows the required correct action when choosing
Di . Define
                 Wi = 1{Di ̸= Ti },       Si = Wi Ki ,    Ui = Wi (1 − Ki ).              (1)
Thus Wi is an error, Si a knowing error, and Ui an error without that knowledge. If several
actions are acceptable, replace Ti by a prespecified set Ai and define Wi = 1{Di ∈
                                                                                 / Ai }.
  Knowledge concerns the required action, including the relevant role and procedural state.
Recognizing a physical fact alone may be insufficient. The published account of the September
2023 Luis Díaz incident, for example, describes correct identification of onside status alongside

                                                3

a misunderstanding of the original ruling.[15] The present target is knowingly incorrect action;
it does not specify a payment, motive, or beneficiary.


2.2   Mistake probability and knowledge given a mistake

Let Oi collect the chosen action, reviewer judgments, context, and available process evidence.
Two questions must be distinguished: how likely is a mistake, and, conditional on a mistake,
how likely is knowledge? Write

                    ei = Pr(Wi = 1 | Oi ),        θi = Pr(Ki = 1 | Wi = 1, Oi ).

The knowing-error probability and its score are

                                   si = Pr(Si = 1 | Oi ) = ei θi ,                            (2)
                                  Sci = 100si .                                               (3)

The first equality is the probability chain rule. It does not require error and knowledge to be
independent. For a binary no-call, Di = 0, the mistake component is the originally proposed
quantity Pr(Ti = 1 | Di = 0, Yi , Ci ).

               Table 1: The four probabilities used throughout the main argument.

Quantity            Question answered
e                   How likely is an incorrect action?
k = Pr(K = 1 | O)   How likely is actual knowledge under the same evidence?
θ                   Among mistakes, how likely is knowledge?
s = eθ              How likely is an action to be both wrong and knowing?



2.3   A shared scope for the probabilities

The same mathematics applies to a prespecified population of decisions or to an incident condi-
tional on its evidence. We suppress subscripts and conditioning when the scope is fixed. Every
input must retain that scope: the same role, action, decision stage, population, and information
set. A general qualification rate does not automatically remain valid after selecting difficult or
controversial incidents.
   An actual-knowledge floor k ≥ κ is a factual restriction to be supported or stated as an
assumption. A required standard κreq describes what an official is expected to know. The
method keeps these two meanings separate. It also keeps k separate from θ: conditioning
additionally on a mistake can change the probability of knowledge.


3     Worked cases: from a disputed call to a conditional certificate
3.1   Step 1: specify the action, the role and the whole phase

Arsenal drew 2–2 with Manchester City at the Emirates on 29 November 2026. At 90+6 minutes,
the final corner produced a handball claim: referee John Brooks awarded no penalty, and
VAR Darren England confirmed the decision without an on-field review (OFR). The published
explanation concerns hand contact and arm position.[16–18] Our first target is precise: was
denying City a penalty the wrong final on-field action? Whether VAR should have recommended
an OFR is a separate target.


                                                  4

   Table 2 locates the main recorded questions. The snapshot, closed at 19:35 CST on 29 Novem-
ber (01:35 UTC on 30 November), contains 22 named people and 53 person–proposition records;
36 are clear directional judgments. Repeated reports of one person’s opinion count once per
proposition. Qualified and unclear views remain visible. The full seven-event ledger, including
the lower-information leads at approximately 7 and 81 minutes, appears in Appendix H.

Table 2: Arsenal–Manchester City: recorded calls and attributed individual positions. “For” supports
the audit proposition; it does not establish its truth. Q = qualified; U = unclear; a dash means no coded
judgment. The collective Archivo VAR account is excluded.[17–20]

Clock    Recorded call     Audit proposition                                     For    Against   Q     U
9        Goal disallowed   The offside decision was wrong                           –         –    –    –
18       No dismissal      Timber warranted a direct red                            2         3    0    1
∼53      No further        Bruno warranted a direct red                             0         1    0    1
         sanction
83       Goal confirmed    Gabriel committed a goalkeeper foul                     3          2    2    0
83       Goal confirmed    Timber scored through handball                          1          2    0    1
90+6     No penalty        City should receive a penalty                          13          0    3    2
90+6     No OFR            VAR should recommend an OFR                             3          0    0    3

  The late phase contains a consequential counterclaim. Archivo VAR accepts punishable
handball in isolation but argues that Guéhi first fouled Raya, requiring an Arsenal free kick.[21]
This is an attributed interpretation, not an established preceding foul. It changes what must
be checked: an isolated handball judgment cannot settle the whole-phase penalty entitlement.
  Let D = 0 denote the no-penalty call, A the event that all other legal prerequisites permit a
penalty, and H punishable handball conditional on those prerequisites. With O collecting the
same evidence, including D = 0, define

               u = Pr(A | O),       h = Pr(H | A, O),         e = Pr(W = 1 | O) = uh.                  (4)

Thus u represents phase eligibility, including the absence of an earlier offence that defeats the
penalty claim. This is a chain-rule factorisation, not an independence assumption. A correct
no-penalty outcome could still have an incorrect explanation or restart; those require their own
targets.


3.2     Step 2: distinguish recorded agreement from a probability model

Three former officials—Darren Cann, Mark Halsey and Keith Hackett—clearly favour a penalty.
Only Cann and Halsey explicitly prescribe OFR; Joe Hart provides the third explicit OFR
position in the individual ledger. [22–25] Their statements therefore support distinct decision
questions. None establishes that its author assessed the preceding Guéhi–Raya contact.
   For a fixed set of clear, target-matched judgments, let q be the fraction disagreeing with the
recorded action. An observable evidence index is

                                  Scev
                                    κ,η (q) = 100 [q − η + κ − 1]+ .                                   (5)

Here κ and the downward allowance η are declared audit settings. Without a validated link
from q to the actual mistake probability, this is a numerical evidence profile, not a knowing-error
certificate. For example, the benchmark’s former-referee/pundit protocol retains 14 people on
the penalty question: 10 clearly favour a penalty, three are qualified, and one is unclear. The
clear subset gives q = 10/10 = 1 and Scev0.90,0 (1) = 90; neither number establishes certainty that



                                                   5

a penalty was due. Table 2 additionally retains journalists and match participants. Comparisons
use the same selection rule throughout (Section 7).
   To obtain a model-based h, additional assumptions must be stated. For the following cal-
culation only, treat the three former-official opinions as positive signals about the same H | A
proposition. Take prior Pr(H = 1 | A, O0 ) = 1/2, where O0 includes the no-call but precedes the
three signals. Assume symmetric sensitivity and specificity ρ = 0.70, conditional independence
given H, A, O0 , and no verdict-dependent publication selection. Bayes’ rule then gives

                                       0.703       343
                            h=         3       3
                                                 =     = 0.927027 . . . .                          (6)
                                   0.70 + 0.30     370
These are declared likelihood assumptions. Distinct names alone do not validate independence,
accuracy or whole-phase coverage.


3.3   Step 3: compute the exact conditional result

Now set u = 1 and assume the actual-knowledge floor Pr(K = 1 | O) ≥ κ = 0.90 for this official,
action and evidence. Then e = 343/370. Corollary 4.1 gives the following exact answer under
these assumptions.

 Box 2. The late incident: an exact sharp bound, conditional on the inputs

                                   [︃             ]︃
                                        3060 3430
                            Sc ∈            ,        = [82.7027 . . . , 92.7027 . . .]
                                         37   37


                                                              306
                            Pr(K = 1 | W = 1, O) ≥                = 89.2128 . . . %.
                                                              343

 The value 82.70 is the lowest compatible incident score under the stated reviewer, phase and knowl-
 edge assumptions. It is not a measured probability for the match. Every value in the displayed score
 interval is compatible with those assumptions; the mathematics does not choose a single point within
 it.

   The reason is tangible. A 90% knowledge floor permits at most 10% probability of lack-
ing knowledge. Even allocating all of that probability to mistakes leaves 92.7027% − 10% =
82.7027% for knowing error. The bound is attainable: assign probability 0.10 to unknowing
error, 306/370 to knowing error, and the remaining 27/370 to knowledgeable correct action.
This distribution has exactly 90% knowledge and the stipulated mistake probability. No error–
knowledge independence is used.


3.4   Step 4: test the assumptions and report a match profile

Figure 1 varies the two modules most directly challenged by the documentary record. One shared
signal replaces three conditionally independent signals; u = 0.5 leaves substantial uncertainty
about phase eligibility. These are specified alternative models, not universal extremes over all
dependence structures.
   If u is unrestricted, u = 0 remains possible and no positive penalty-error certificate follows.
If actual knowledge is unrestricted, K = 0 at every mistake remains possible. Appointment
to an important match establishes a professional expectation, not the numerical floor 0.90; a
required standard instead yields the knowing-error–qualification-shortfall relation in (10).


                                                          6

                                    A | Assumptions change the certificate                                                                        B | Whole-phase eligibility matters
                                                                                                                              100
                                                                                                                                                 3 independent signals
        3 signals; full phase                                                    82.70–92.70                                                     1 shared signal




                                                                                               Sharp lower Scandalous bound
                                                                                                                               80


 1 shared signal; full phase                                       60.00–70.00
                                                                                                                               60



 3 signals; phase weight 0.5                         36.35–46.35                                                               40


                                                                                                                               20
  1 signal; phase weight 0.5                   25.00–35.00


                                                                                                                                0
                                0     20        40        60       80        100                                                    0.0              0.2          0.4        0.6           0.8   1.0
                                       Conditional sharp Scandalous interval                                                                               Conditional phase eligibility u


Figure 1: How reviewer dependence and phase eligibility change the late-penalty certificate. All sce-
narios assume ρ = 0.70 and an actual-knowledge floor κ = 0.90. With full phase eligibility, replacing
three independent signals by one shared signal lowers the minimum from 82.7027 to 60. At u = 0.5, the
respective minima are 36.3514 and 25. The intervals are sharp under each specified model; they are not
confidence intervals or estimated match probabilities.


   For the game, the defensible reported output is the incident and role profile in Table 2, the
observable evidence indices, and the explicit conditional late-incident result. This incomplete
ledger cannot identify a full-match knowing-error score. Questions within the equaliser and
final corner overlap, and their scores cannot simply be summed or treated as independent.
Without validated verdict and knowledge restrictions, the actual late incident retains the un-
restricted identified set [0, 100]. Appendix H.4 records the model details. The audit examined
one published still; it did not independently review match video or official audio.


3.5       A second worked case: three appeals, two official roles

Everton’s 2–0 win over Nottingham Forest on 21 April 2024 provides a compact role check. All
three penalty appeals were denied without VAR intervention. The reported five-member Key
Match Incidents (KMI) panel votes give the evidence profile in Table 3. [26]

Table 3: Everton–Forest: reported votes against each official’s action and their evidence indices at
κ = 0.90, η = 0. Counts describe the panel’s judgments; they are not independent measurements of legal
truth. [26]

Clock        Appeal                                                                                                                       qref        qVAR           Ref. index          VAR index
24           Young–Reyna contact                                                                                                      0/5                  0/5                    0                0
44           Young handball                                                                                                           2/5                  0/5                   30                0
55           Young–Hudson-Odoi challenge                                                                                              5/5                  5/5                   90               90

   The middle row is instructive: two panel members opposed the on-field no-penalty call, while
all five supported VAR’s non-intervention. The final row identifies unanimous disagreement at
both stages. Webb’s published explanation supports leaving the first two calls unchanged and
acknowledges that the third should have prompted review. [27] The example demonstrates a
concrete benefit of the formulation: it retains the strength and target of disagreement rather
than collapsing three appeals into one match accusation. Its 0, 30 and 90 values are exact
calculations from reported panel judgments at declared settings. They become statements
about knowing error only when the corresponding verdict-reliability and knowledge modules
are justified.



                                                                                   7

4      Method: the sharp characterization
4.1      What follows from error and knowledge constraints?

Scandalous fixes a role-specific decision, assesses its mistake probability, and states what sup-
ports knowledge of the required action. The quantities e, k, and s must concern the same
role, decision stage, population, and conditioning information. For an incident selected after a
controversial call, a general qualification rate is not automatically a knowledge floor under that
selection. Once e > 0 and a justified floor k ≥ κ are supplied, consider

                           P(e, κ) = {P : Pr(W = 1) = e, Pr(K = 1) ≥ κ}.                                (7)

The method asks which knowing-error probabilities remain possible across this entire class,
regardless of which predictor or audit procedure supplied e.
Corollary 4.1 (Sharp knowing-error characterization). Under (7), the sharp intervals are

                                                      1−κ
                                           [︃    {︃             }︃   ]︃
                                       θ ∈ max 0, 1 −     ,1                                            (8)
                                                       e
                                       Sc ∈ [100 [e + κ − 1]+ , 100e].                                  (9)

Every value in either interval is attainable. No independence between error and knowledge is
required. At e = 0, Sc = 0 and θ is undefined.

Proof. An unknowing mistake requires lack of knowledge, so

                                 e = s + Pr(W = 1, K = 0) ≤ s + 1 − κ.

Combine this with 0 ≤ s ≤ e and divide by e for θ. For any allowed t, assign probabilities
et, e(1−t), 1−e, 0 to (W, K) = (1, 1), (1, 0), (0, 1), (0, 0). They sum to one, give k = 1−e+et ≥ κ,
and attain θ = t.


    Box 3. How much error can lack of knowledge explain?
    Suppose mistakes occur on 20% of opportunities and actual knowledge is present on at least 95%.
    Lack of knowledge can account for at most five percentage points of error. At least fifteen percentage
    points must therefore be knowing error:

                                       20% − 5%
                                  θ≥            = 75%,        Sc ∈ [15, 20].
                                         20%
    These are illustrative premises. The conclusion is unavoidable while they hold, and a compatible
    joint distribution attains the 75% endpoint.

   The lower bound is positive exactly when e > 1 − κ. A stronger justified knowledge floor
leaves less error attributable to lack of knowledge. Appendix A develops the general joint
bounds, measurement conditions, and complete proof chain.


4.2      When knowledge is a required standard

A professional requirement need not have been met. With required standard κreq and shortfall
d = [κreq − k]+ , the sharp statement is

                                         s + d ≥ [e + κreq − 1]+ .                                     (10)

                                                      8

Thus a 20% mistake rate and a 95% requirement force at least 15% knowing error plus knowledge
shortfall. A direct knowing-error bound needs an actual-knowledge restriction. The sum in (10)
is an accountability tradeoff, not a probability of a union of events. Proposition A.3 proves
sharpness.


4.3   An exact reported score and its interpretation

For a documented evidence statistic q ∈ [0, 1] and scenario parameters κ, η ∈ [0, 1], define the
evidence profile
                              Scev
                                 κ,η (q) = 100[q − η + κ − 1]+ .                            (11)
For example, q may be a reviewer-opposition fraction under a declared inclusion and weighting
protocol. The profile is exactly computable from those records and the chosen parameters;
without eligible records it is missing. Its interpretation as a lower bound on Sc = 100 Pr(W K =
1) requires e ≥ [q −η]+ and actual k ≥ κ on the same target law. With only a required standard,
it instead bounds 100(s + d). Proposition A.9 proves both implications.
   A raw vote fraction is not automatically a calibrated error probability, and its reference-error
budget must match the reference construction (Lemma A.10). An estimated input needs a
valid lower bound for certification. The case study reports its exact evidence profile with its
protocol; comparisons use the same construction and retain unscored matches as missing. A
model-based posterior is another possible output, with its additional likelihood assumptions
given in Appendix A.7.


5     The Scandalous Certification Theorem
The sharp characterization gives a mathematical implication. The certification step connects
that implication to valid guarantees from the measurement modules. Each module reports its
target, evidence, scope, and uncertainty.


5.1   Two measurement interfaces

Verdicts and reference reliability. Let Tˆ︁ be a reference verdict, Z = 1{D ̸= Tˆ︁}, and
z = Pr(Z = 1). If its error relative to the required action satisfies Pr(Tˆ︁ ̸= T ) ≤ ηU , then
|e − z| ≤ ηU because W = Z whenever the reference is correct. Valid bounds zL ≤ z ≤ zU give

                          eL = [zL − ηU ]+ ,     eU = min(1, zU + ηU ).                       (12)

Agreement with another fallible panel does not by itself establish ηU .         Theorem A.4 and
Lemma A.5 give the transfer conditions and sharpness constructions.

Knowledge probes and transport. Let p be success on matched probes and let g < 1
bound success without the defined knowledge. Total probability gives p ≤ kprobe + (1 − kprobe )g.
If ktarget ≥ kprobe − ∆, valid bounds p ≥ pL , g ≤ gU < 1, and 0 ≤ ∆ ≤ ∆U yield

                         pL − gU
                          [︃              ]︃
                    κL =         − ∆U ,             0 ≤ pL ≤ 1,   0 ≤ gU < 1.                 (13)
                          1 − gU     +

A binary question does not automatically imply g = 1/2. The transport allowance covers dif-
ferences between testing and the audited decisions, including role, available views, timing, and
difficulty. Lemma A.7 proves this interface; process evidence offers another route in Proposi-
tion A.8.

                                                9

5.2    The joint guarantee

The following theorem allows either interface to be replaced by another valid measurement
procedure. Let PrD describe repeated datasets under the validation design; e and k refer to a
fixed target population or stratum.
Theorem 5.1 (Scandalous Certification Theorem (SCT)). Suppose the procedure returns 0 ≤
eL ≤ eU ≤ 1 and κL ∈ [0, 1] satisfying, for 0 ≤ α ≤ 1,

                                         Pr{eL ≤ e ≤ eU , k ≥ κL } ≥ 1 − α.                                                                       (14)
                                          D

Then, with probability at least 1 − α, simultaneously

                                   Sc ∈ [100 [eL + κL − 1]+ , 100eU ],                                                                            (15)
                                                      1 − κL
                                        [︃     {︃             }︃ ]︃
                                    θ ∈ max 0, 1 −              ,1     if eL > 0.                                                                 (16)
                                                        eL
Each scalar interval is sharp relative to the summarized constraints. If module guarantees fail
                                                                          ∑︁
with probabilities at most αj , their joint failure probability is at most j αj , without requiring
independent module validity events.

Proof sketch. On the coverage event, apply Corollary 4.1 and monotonicity of its lower end-
points. The union bound combines module failure probabilities. Appendix A.6 proves endpoint
attainment and the full coverage statement.

  With the reference interface, the knowing-error lower bound becomes

                                                s ≥ [zL − ηU + κL − 1]+ .                                                                         (17)

A stipulated input supports a conditional result. Statistical confidence requires valid module
guarantees, including their sampling, dependence, selection, and transfer conditions.

  Scandalous Certification Theorem
  A Five hypothetical input guarantees                                                             B Larger transport gaps weaken the bound

  Module                                      Bound         Failure                             100%
                                                                                                                      Allowed values
                                                                      Knowledge given error θ




  Reference disagreement                      z ≥ 0.23          1%                                                         of θ
                                                                                                75%
  Reference error                             ε ≤ 0.03          1%
                                                                                                                       At 3% allowance:
  Probe success                               p ≥ 0.99          1%                                                     θ ≥ 75%
                                                                                                50%
  Unknowing probe success                     g ≤ 0.50          1%
  Transport gap                               Δ ≤ 0.03          1%
                                                                                                25%
                                                                                                            At 18%:
                                                                                                            bound reaches 0
                    eL = 20%          κL = 95%
                                                                                                 0%
                    θ ≥ 75%            Sc ≥ 15                                                     0%    3%     6%            12%         18%
                     Joint confidence ≥95%                                                                     Transport allowance ΔU
                                                                                                        Other input guarantees fixed; eL = 20%.
  Illustrative inputs. Confidence requires valid module guarantees; this is not a match estimate.


Figure 2: A hypothetical SCT certificate. Left: the five module guarantees give eL = 20%, κL = 95%,
θ ≥ 75%, and Sc ≥ 15. Five valid 1% failure budgets give at least 95% joint confidence. Right: a
larger transport allowance weakens the bound while other inputs stay fixed. Shading shows compatible
parameter values, not a sampling confidence band.

  Figure 2 separates the 75% parameter bound from the 95% coverage of the hypothetical
procedure. The public-record evaluations assess observable verdict and comparison modules; the

                                                                 10

synthetic ablations isolate failures under known constructed populations. Certification of actual
knowledge in live decisions additionally needs the applicable knowledge and transfer guarantees.
Match aggregation, missing coverage, and comparative rank bounds follow in Appendix A.8.


6      Evaluation design
The evaluation asks four specific questions: does the verdict module identify reference disagree-
ments; does the score preserve the correct role and decision stage; how stable are comparisons
across reviewers, references and missing coverage; and do the certification modules control false
conclusions when their latent targets are known? These questions require different data. We
retain their separate populations and denominators throughout.


6.1      A complete fixture frame, with measured evidence coverage

We define the historical superset as every Premier League fixture in the last three completed
seasons, 2023/24–2025/26: 380 per season and 1,140 in total. The dates and final scores agree
for all fixtures between the Openfootball schedule and a separately maintained Football-Data
CSV mirror. [28, 29] Each season has 20 teams, 380 distinct ordered pairings and 38 appearances
per team. The public decision register, audience archive and detailed cases are joined to this
frame by season, teams and date. Appendix B documents the sources and corrections.

    Box 4. A complete match list is not a complete decision audit
    Every fixture has a row. A numerical evidence index appears only when the specified source supplies
    the required judgments. An empty cell means unobserved, not an error-free match. Knowing-error
    probabilities require additional validated inputs and remain separately marked as unidentified.

   The historical register contains reported panel assessments recovered from contemporary
reporting and attributed compilations. It includes categorical judgments as well as numeric
vote splits; a categorical label is never converted into an invented unanimous vote. The full
weekly KMI publication introduced in 2026/27 is a different source regime. Its 296 published
questions from rounds 1–10 form a separate role-and-stage evaluation rather than being silently
appended to the historical denominator.[14]


6.2      One transparent index, several separately reported protocols

For descriptive comparisons we fix the scenario parameters κ = 0.90 and η = 0 and compute
Scev (q) = 100[q − 0.10]+ , as defined in Section 4. These settings standardize the arithmetic;
they do not establish 90% actual knowledge or a perfect reference. The underlying q and its
construction accompany every index.

Reported panel protocol. For a numeric five-member assessment, q is the fraction voting
that the specified action or reported VAR outcome was incorrect. These are discussed panel
judgments, not independent accuracy trials. Initial on-field and VAR outcome scores remain
separate. Multiple legal questions from one physical event first receive equal weight within
that event; the available-event fixture summary then weights events equally. It describes the
documented events, not every opportunity in the match.

Audience protocol. We extract all 153 published numeric polls in the preserved 2024/25
article and 137 in the historical 2025/26 Dutch edition, representing 128 and 116 fixtures

                                                    11

respectively.[30, 31] If the winning option opposes the final action, q is its percentage divided
by 100; otherwise q is one minus that fraction. The archive is selected by the publisher, and
respondents self-select. Poll denominators and closing times are unavailable, so we compute
descriptive fractions without binomial confidence intervals. One 2024/25 early-whistle question
is flagged separately from ordinary reviewable final-action questions. The 2025/26 snapshot
ends at round 35; later rounds are missing. No comparable preserved 2023/24 poll archive is
imputed. Available-poll fixture means retain their question counts.

Named expert and pundit protocol. Eighteen detailed cases, six per season, are linked
to official explanations and 42 attributed person–target records. The first two season samples
comprise all six cases in one published Mic’d Up episode each; the third comprises six selected
episode cases.[32, 33] The primary rule includes former referees and pundits, uses the final
on-field action, counts each named person once per case and target, and excludes qualified or
unclear stances from the strict denominator. Participants’ views are retained for a separate
sensitivity analysis. The focal match uses this same counting rule. Source-family reweighting
and retention of ambiguous opinions test robustness; they do not remove selection bias or
establish independence.
   An official explanation is a named reference, not automatically certain truth. Two cases retain
an acceptable range of final actions and are excluded from binary agreement calculations. Eleven
audience polls are manually cross-referenced to the detailed cases. The opinions precede their
associated Mic’d Up episode, but earlier official acknowledgements existed for some incidents;
temporal ordering does not establish blinding. Agreement with an official reference is evaluated
separately from the opinions that construct q, avoiding circular validation against the same
votes.

6.3   Experimental evidence for the verdict module

The elite-referee experiment of Spitz et al. [9] supplies 5,272 valid responses from 88 referees to
60 tackle clips. For one referee’s target action Dij = Yij , other reviewers supply
                              1 ∑︂
                   qij =               1{Yik ̸= Dij },   Wijref = 1{Dij ̸= Tiref }.           (18)
                           ni − 1 k̸=j

The target’s own vote is excluded, and a separate human expert reference evaluates the score.
We report AUC for ranking, Brier loss for numerical probability fit, and capture at a fixed
audit budget. Boundary ties receive label-blind fractional inclusion. Exact finite-pool panel
enumeration measures agreement and abstention as panel size changes. Playback conditions
are pooled; this is a laboratory audit analogue, not a fitted fan model.
   The international VAR cohort provides 9,094 paired initial and final decisions after the orig-
inal study’s reference-agreement exclusions.[10] It evaluates correction, persistence and intro-
duction of reference errors. Whole-clip and whole-match resampling preserve the corresponding
clusters; whole-referee resampling is a sensitivity analysis. These previously computed analyses
are retained with full methods in Appendix E and diagnostics in Appendix F.

6.4   Targeted ablations of certification validity

Real public records do not reveal latent knowledge. To test the mathematical interfaces without
pretending otherwise, we construct four populations with known s = 0 and enumerate every
possible binomial observation count. Each baseline uses one valid, one-sided 95% Clopper–
Pearson bound;[34] all other restrictions equal the deterministic population truths. Thus 5% is
the entire failure budget, rather than one of several uncounted budgets.

                                                   12

   Each ablation removes one required component: reference-error allowance, success without
knowledge on probes, probe-to-target transport allowance, or the correct independent sampling
unit. The outcome is the exact probability of reporting a positive knowing-error lower bound
when true s = 0. Appendix D gives the joint laws, thresholds, enumeration and indepen-
dent numerical checks. These are designed diagnostic experiments, not estimated misconduct
frequencies in football.


7       Results: case placement, fidelity and module validity
The results support three distinct conclusions. The public benchmark makes controversial de-
cisions comparable under explicit observation rules. Separate referee data demonstrate useful
verdict-auditing fidelity. Exact diagnostic experiments show that the complete certificate re-
spects its failure budget when its inputs are valid, and can fail badly when specific modules are
removed. None of these conclusions requires treating media agreement as observed knowledge.


7.1      Coverage of the three-season superset

The released benchmark contains all 1,140 fixtures, with 159 public decision questions
from 158 physical events in 148 matches. Fifty-eight questions have both reported vote splits;
57 remain in the clean paired-role comparison after excluding one category/vote conflict. The
register individually identifies 73 of 74 VAR-process errors in the three published season sum-
maries. The one unidentified case belongs to 2023/24. These process-error reports are not a
census of every correct and incorrect decision.[35–38]
  The audience layer adds 290 published polls across 244 fixtures; the 18 detailed cases
add attributed commentary and official explanations. The union covers 319 fixtures (28.0%).
Evidence is absent from these retrieved layers for 821 fixtures, and coverage within linked
matches is also incomplete. Table 4 and Figure 3 retain those denominators.

Table 4: Complete fixture frame and observed source coverage. “Questions / fixtures” and “polls /
fixtures” use separate units. The union includes the 18 detailed cases and is not the sum of the source
columns.

Season     Fixtures   Public questions / fixtures          Polls / fixtures                     Union
2023/24        380    32 / 27                              0/0                                      30
2024/25        380    61 / 58                              153 / 128                               149
2025/26        380    66 / 63                              137 / 116                               140
Total        1,140    159 / 148                            290 / 244                               319



7.2      Where does the focal Arsenal–City incident stand?

The strict named-expert/pundit protocol gives the late penalty question q = 10/10 = 1 and
Scev
  0.90,0 = 90. Fourteen of the 18 historical cases have at least one eligible strict view. The
focal incident is joint highest with seven of those 14 cases; there are eight tied cases after
adding the focal one. It is therefore a high-disagreement case in this documented comparison,
without being uniquely extreme. Figure 4 shows every case, its reviewer count, the available
audience index, and the institutional reference status.
  The seven historical ties include the Onana collision, the Ake/Akanji offside question, Lewis-
Skelly’s dismissal, Brooks’ contact on Cucurella, King’s disallowed goal, Van Dijk’s 2025 header
and Dalot’s challenge on Doku. Their strict denominators range from one to three named

                                                    13

                        A | Frame coverage is explicit                                                                       B | Sources have different coverage
                                                                                                               140    Public decision register
                                                                                                                                                        128
 2023/24       30/380                                                                                                 Audience polls
                                                                                                               120    Detailed cases                                       116




                                                                                         Matches represented
                                                                                                               100

                                149/380                                                                         80
 2024/25
                                                                                                                                                                    63
                                                                                                                                                 58
                                                                                                                60

                                                                                                                40
                                                                                                                     27
 2025/26                       140/380                                                                          20
                                                                                                                                    6                           6                  6
                                                                                                                             0
                                                                                                                 0
           0    50      100   150    200        250        300       350        400                                       2023/24                     2024/25            2025/26
                                    Matches
                                              Complete fixture frame
                                              At least one linked evidence source




Figure 3: The full match universe and its observed evidence layers. Panel A shows the union of linked
public records, polls and detailed cases against all 380 fixtures per season. Panel B keeps each source’s
coverage separate. Historical availability changes sharply across seasons; counts do not measure an
underlying change in officiating quality.


people. Equal index values therefore describe unanimity among the selected clear opinions, not
equal amounts of independent evidence.
   Keeping all 14 named expert/pundit positions, including three qualified and one unclear re-
sponse, gives a simple ambiguity envelope q ∈ [10/14, 1] and Scev ∈ [61.43, 90] if their unresolved
binary positions are unrestricted. This is not a sampling confidence interval. It shows exactly
how excluding ambiguous reactions affects the apparent unanimity. The assumption-conditional
knowing-error interval [82.70, 92.70] in Section 3 answers a different question: it follows from a
specified likelihood and knowledge floor, rather than from substituting an opinion fraction for
an error probability.


7.3        Cross-view fidelity and the effect of preserving ambiguity

Among 14 historical cases with strict expert/pundit opinions, two have an acceptable-range
institutional reference. On the remaining 12, the strict majority agrees with the published
final-action assessment in 11 of 12 cases. The exception is Brooks–Cucurella: Merson’s clear
red-card preference supplies the strict view, while Gallagher’s qualified support for yellow is
excluded. Including that qualified view produces a tie, so the method abstains instead of
manufacturing agreement. The original 12-case comparison then has 11 agreements and one
abstention.
   The 11 matched audience polls include the same two range cases. Of the nine with determi-
nate references, five audience majorities agree. These denominators differ from the expert
comparison. On the six determinate cases with both sources, agreement is 5/6 for the named
expert/pundit majority and 3/6 for the audience majority. These are small, selected,
partly dependent comparisons; they demonstrate observable cross-view checks, not a general
estimate that professional commentary is more accurate than public judgment.
   Two cases show why abstention is a substantive result. Webb’s discussion of Van Dijk’s
disallowed 2025 header accepts a reasonable interpretation, and his Dalot–Doku discussion
permits either initial card within the review threshold. [39, 40] Forcing both into “wrong final
decision” merely because the retrieved commentators disagree would validate the index against
its own input. The separate institutional view is retained as a range instead.
  Reference identity also matters. Webb endorsed the Havertz penalty overturn in September
2023; the reported KMI assessment opposed that intervention. [32, 37] This disagreement
concerns the intervention threshold. It does not justify changing the final-action label without

                                                                                    14

                                                                                                   n | reference

           C2301 Havertz penalty                                                                   1 | supported*

         C2302 Zaroury challenge                                                                   1 | supported

           C2303 Onana collision                                                                   3 | error

            C2304 Egan handball                                                                    0 | supported

          C2305 Van Dijk DOGSO                                                                     3 | supported

        C2306 Ake / Akanji offside                                                                 1 | error

              C2401 Jota penalty                                                                   0 | supported

     C2402 Lewis-Skelly challenge                                                                  2 | error

         C2403 Brooks / Cucurella                                                                  1 | supported

 C2404 Malen / Rogers obstruction                                                                  1 | supported

           C2405 Mbeumo retake                                                                     0 | supported

      C2406 Cook / Gakpo penalty                                                                   2 | supported

       C2501 King / Muniz contact                                                                  1 | error

          C2502 Pope / Gyokeres                                                                    0 | supported

       C2503 Van Dijk / Robertson                                                                  1 | range

           C2504 Rutter equaliser                                                                  1 | supported

              C2505 Dalot / Doku                                                                   3 | range

             C2506 Wilson / Raya                                                                   3 | supported

    Focal Arsenal–City late appeal                                                                 10 | unobserved

                                     0         20          40         60           80          100
                                                                      ev
                                         Descriptive evidence index Sc0.90, 0 (0–100 scale)

                                          Named expert / pundit          Published audience poll


Figure 4: Comparison under the same descriptive index formula and declared reviewer-class rule.
Filled circles are strict named expert/pundit views; open squares are separately recorded audience polls.
Blank markers mean no eligible observation. “Range” means the official explanation does not supply
a unique binary final-action reference. The focal diamond is outside the three-season frame and has
no retrospective adjudication in the snapshot. The asterisk at C2301 flags a separate institutional
disagreement about VAR intervention, not a reversed final-action label. Source identities, match dates
and all values are retained in the comparison ledger.




                                                     15

an explicit substantive judgment. The benchmark preserves the conflict rather than selecting
whichever reference makes the score look better.


7.4   Coverage, role and source ablations change the interpretation

The two audience archives have mean question-level evidence indices of 38.83 and 40.27, based
on 153 and 137 selected polls. Their majorities oppose the final action in 66/153 and 73/137
cases, respectively, with one exact tie in 2024/25. These figures describe the publisher’s selected
questions. Figure 7 in Appendix C shows the full distributions separately from panel-based
values.
   A coverage ablation exposes a large denominator effect. The equally weighted available-poll
fixture mean is 39.01 across 244 observed matches. Replacing every other fixture with zero
would report 8.35 across 1,140 matches. Under the index’s [0, 90] range and the assumption
that the same protocol could be applied to the missing fixtures, the sharp full-frame mean
envelope is instead [8.35, 79.09]. The zero-filled value is its most optimistic endpoint, not an
identified league average. This calculation concerns the observable index; the latent Scandalous
score has its own [0, 100] range.
   Role ablation is equally consequential. In the separate 296-row official KMI docket, 47
VAR-applicable questions oppose the original on-field action by majority. Seventeen were not
overturned; 12 of those 17 (70.6%) have a supported VAR outcome. A rule that assigned
every uncorrected on-field error to VAR would misattribute those 12 source assessments. The
retained paired breakdown is 29 supported overturns, one opposed overturn, 12 supported
non-overturns and five opposed non-overturns. Figure 11 in the appendix displays the full
comparison. These are panel judgments of duties, not measurements of what the officials knew.


7.5   Verdict evidence has measurable audit value

The laboratory referee data provide a larger test with a separately constructed reference. Across
5,272 held-out-target ratings, disagreement achieves AUC 0.8322 (95% whole-clip interval
0.7330–0.9216). At a 10% audit budget, it captures 24.76% of reference errors, with 94.69%
precision. Random review captures 10% in expectation. These results establish useful ranking
within this experiment; the score’s probability interpretation still needs calibration.

Table 5: Retained experimental comparisons for observable modules. The rows have different estimands
and should not be pooled. Full uncertainty and calibration results appear in Appendix F.

Comparison and metric                                                        Comparator      Result
Disagreement vs. constant: AUC                                                     0.5000     0.8322
Disagreement vs. best constant: Brier loss                                        0.23617    0.16185
Ranked vs. random 10% audit: error capture                                        10.00%     24.76%
Full panel vs. one random rater: agreement                                        61.77%     75.00%
Final vs. initial paired VAR decision: error                                     7.8953%    1.6714%

   Panel size offers a targeted fidelity check. The full panel agrees with the reference on 45 of 60
clips, a gain of 13.23 percentage points over one random valid rating under equal-clip weighting
(95% whole-clip interval 5.62–20.78). Yet 76 of 88 referees choose yellow on one clip whose
reference is red. Aggregation helps on average without making shared agreement infallible.
Exploratory held-out-clip recalibration changes Brier loss only from 0.16185 to 0.16021, lowers
AUC to 0.81673, and has a Brier-gain interval including zero. We retain the raw ranking rule
rather than claim a validated probability estimator from that small improvement.



                                                16

   The paired VAR cohort contains 577 corrected, 141 persistent and 11 introduced reference
errors among 9,094 decisions. The paired error reduction is 6.2239 percentage points (95%
whole-match interval 5.6911–6.7701). These transitions demonstrate the importance of decision
stage, not a randomized causal effect or a knowledge label.


7.6       Exact ablations establish why each certification module is needed

Figure 5 reports four constructed diagnostic experiments. Every population has true Scandalous
zero. The valid procedures produce false positive certificates with probabilities 4.36%, 4.93%,
1.80% and 1.59%, all below their complete 5% failure budget. Removing reference reliabil-
ity, probe-validity or transport allowances makes the corresponding false-certificate probability
approximately 100%. Treating ten identical records per independent unit as new independent
data raises it from 1.59% to 26.42%.

                                                Exact diagnostic stresses: true Scandalous is zero in every population

                                       4.36%
         Reference reliability
                                                                                                                                   ≈100%


                                        4.93%
 Success without knowledge
                                                                                                                                   ≈100%


                                     1.80%
   Probe-to-target transport
                                                                                                                                   ≈100%


                                     1.59%
      Independent audit units
                                                     26.42%

                                 0                  20                     40                        60                     80        100
                                                                    Probability of a false positive certificate (%)

                                                          5% nominal limit        Required module retained        Module removed



Figure 5: Targeted module ablations under known null populations. Open circles retain the required
module; crosses remove only the indicated component. The dotted line is the full 5% nominal failure
budget. Probabilities are exact finite-binomial sums, not Monte Carlo estimates; values near one are
rounded. These checks concern conditional certification validity, not measured intent in Premier League
matches.

   The first three ablations preserve the original confidence bound on the observable input. They
fail because the bridge from that observation to error or knowledge is wrong. The fourth fails
because the supposed sampling model is wrong. Accurate probability arithmetic cannot repair
either defect. Conversely, the retained-module results verify the theorem’s predicted coverage
under four explicit constructions. Appendix D records every configuration, exact threshold and
numerical check.

  Box 5. What the results establish together
  Theoretical soundness: the sharp identified set and the certification implication are proved, in-
  cluding attainability and confidence composition.
  Observable empirical fidelity: separate reviewer data support audit prioritisation; public match
  records expose role, stage, reference and coverage effects that a useful implementation must preserve.
  End-to-end knowledge validation: the present public datasets do not supply it. The exact
  stresses verify the procedure under known assumptions; a real-match knowing-error certificate still
  needs measured knowledge and reference guarantees for that target.




                                                                             17

7.7   What a sufficiently large audit can detect

The final evaluation is a hypothetical design calculation, separate from the observed football
results. Under the joint assumptions of no knowing error, an actual-knowledge floor κ, and ref-
erence error at most η, reference disagreement cannot exceed p0 = min{1, 1−κ+η}. Section A.9
gives the exact test for independent, identically distributed opportunities.
   For the illustrative inputs κ = 99% and a perfect reference, p0 = 1%. At a nominal 5%
level and n = 1000, the critical count is 16 disagreements; the exact power is 84.61% when the
alternative disagreement rate is 2%. If the allowed reference error rises to 1%, however, the null
ceiling also reaches 2%. That disagreement rate is then compatible with the null, and rejection
remains at most 5% regardless of sample size. More observations cannot resolve uncertainty
that the allowed error budgets already accommodate.
   Appendix F.7 gives the full power table, exact curves and knowledge/reference sensitivity
calculations. These are conditional properties of a specified audit design. They are not mea-
sured detection rates for intentional misconduct, and the football datasets do not establish the
assumed knowledge floor or reference-error budget.


8     Discussion
8.1   What the characterization adds

Scandalous asks how much error can still be explained by the permitted lack of knowledge.
Its sharp bound describes the entire compatible set, and the Scandalous Certification Theorem
states when uncertainty in measured inputs preserves that guarantee. This supplies a technical
accountability framework: the result can be traced to a particular target, reference, knowledge
claim, transport assumption and confidence budget.
   A zero lower endpoint means the supplied restrictions still permit all error to be unknowing. It
is not a zero estimate. A positive endpoint means every compatible model has at least that much
knowing error. A professional requirement alone gives a different but useful conclusion: some
combination of knowing error and failure to meet the knowledge requirement is unavoidable. It
does not turn an appointment into measured actual knowledge.
   The distinction from a generic predictor is thus precise. A predictor can supply the error com-
ponent, while this framework characterizes the latent joint event and the conditional knowledge
share under explicit restrictions. The underlying probability bounds are classical. The contri-
bution is their role-specific formulation, the measurement interfaces, uncertainty composition,
and reporting protocol. A common knowledge adjustment is nondecreasing in the error input;
it cannot create new ranking information beyond that input. Independent knowledge evidence
adds inferential meaning, not an automatic improvement in AUC.


8.2   What the expanded evaluation supports

The focal match teaches the full chain from a documented action to an exact conditional cal-
culation, while its contrary phase interpretation exposes a missing premise. The historical
benchmark then places its public-evidence profile among other cases without using incompati-
ble polls or panel votes to manufacture a league percentile. The complete fixture frame makes
missingness visible; the large zero-imputation effect shows why that choice matters.
   The strongest direct performance evidence concerns verdict auditing: useful ranking, in-
creased audit yield and improved finite-pool reference agreement. Public match records add
complementary evidence about role attribution, reference ambiguity, publication selection and


                                                18

changes after review. Exact null experiments isolate four ways a numerically correct calculation
can lose its guarantee. These analyses jointly support the framework’s theoretical soundness and
observable module fidelity. They leave empirical validation of actual knowledge as a separate
research task.
                           Table 6: How to read the different reported numbers.

Reported object                 Interpretation
Evidence index                  Exact arithmetic from a specified observation protocol and scenario
                                settings; a latent interpretation requires validated bridges.
Sharp identification interval   All compatible target probabilities under the stated constraints; no
                                sampling confidence is implied by sharpness.
SCT certificate                 A bound with coverage inherited from valid module guarantees and their
                                combined failure budget.
Cluster bootstrap interval      Variability under the stated resampling scheme; not an allowance for all
                                reference or knowledge errors.
Exact stress probability        Failure probability under a fully specified constructed population; not a
                                measured football misconduct rate.



8.3    A prospective study built around the theorem

A decisive next study should sample a prespecified class of decisions before seeing their contro-
versy level. Reviewers should record verdicts, confidence and abstentions before discussion, with
stable identifiers and viewing conditions. A separate adjudication procedure should preserve
genuine rule ambiguity and acceptable action sets. Held-out matches and reviewers are needed
when the intended deployment changes both populations.
   Knowledge measurement should address the action required of that official at that time.
Matched probes need a bound on success without knowledge and an explicit transfer allowance
to live decisions. Contemporaneous process records provide another possible route, provided the
claimed implication from a recorded signal to knowledge has a defensible false-positive budget
(Appendix A.5.2). Access to footage, a credential or a prestigious appointment is informative
context, but cannot silently replace those measurement conditions.
   The study should publish the complete opportunity frame, missingness, reference disagree-
ments, module calibration results and prespecified failure budgets. Repeated monitoring should
use the valid sequential methods in Appendix A.9. A full empirical claim should report the
interval and the evidence supporting each premise, alongside its conditional sensitivity alterna-
tives.


9     Conclusion
The central result is a sharp characterization of knowledge conditional on mistake, coupled to
a modular certification theorem. The revised case study shows the exact calculation and its
limits; the three-season benchmark establishes transparent comparative evidence; and targeted
ablations explain why each measurement component matters. The current data support useful
verdict auditing and conditional certification validity. A measured knowing-error conclusion for
a real match requires the same care in validating knowledge that the framework already requires
for verdicts and references.




                                                   19

Data, code, and manuscript provenance
This study is a secondary analysis of publicly accessible research data and official reports. No
new participants were recruited. The original investigators and data custodians are credited
in the references and source manifests. The accompanying project includes derived tables,
analysis scripts, precomputed vector figures, retrieval URLs, and checksums. Original video
assets, research workbooks, and complete panel narratives are not redistributed. The graphical
overview uses an AI-generated illustrative pitch scene with separately typeset mathematical
labels; it is not match evidence or a reconstruction of incident geometry. Public availability
is not represented as an unrestricted license for every source asset. Manuscript preparation
and computational assistance used OpenAI’s ChatGPT; the draft and its claims remain subject
to author review. No new ethics approval, institutional endorsement, or conflict-of-interest
declaration is inferred from the original studies.




                                              20

References
 [1] FIFA. 2002 FIFA World Cup Korea/Japan: Technical Report and Statistics. Technical
     report, Fédération Internationale de Football Association, 2002. URL
     https://www.ussoccerhistory.org/wp-content/uploads/2025/01/bw96axitsmtrojpaeugz-
     compressed.pdf. Match 59, Spain–Korea Republic. FIFA-authored report, mirrored by
     the Society for American Soccer History; accessed 29 November 2026.

 [2] Jesús Gallego. Helguera agarró a un defensa coreano. AS, June 2002. URL
     https://as.com/masdeporte/2002/06/25/polideportivo/1024978500_850215.html. 25
     June. Published interview with Gamal Al-Ghandour, originally aired on Cadena SER’s El
     Larguero; statements are the official’s account, not independent adjudication.

 [3] United Press International. FIFA admits officiating mistakes, June 2002. URL https:
     //www.upi.com/Archives/2002/06/23/FIFA-admits-officiating-mistakes/8271024804800/.
     23 June. Contemporary reporting of FIFA’s response; article text retrieved through the
     search index, while direct retrieval returned HTTP 403.

 [4] Amy Lawrence. Spain rage at referee. The Observer / The Guardian, June 2002. URL
     https://www.theguardian.com/football/2002/jun/23/worldcupfootball2002.sport9. 23
     June edition; web timestamp 22 June 2002, 23:40 EDT. Contemporary report from
     Gwangju.

 [5] A. P. Dawid and A. M. Skene. Maximum likelihood estimation of observer error-rates
     using the EM algorithm. Journal of the Royal Statistical Society. Series C (Applied
     Statistics), 28(1):20–28, 1979. doi: 10.2307/2346806. URL
     https://academic.oup.com/jrsssc/article/28/1/20/6953573.

 [6] Yuchen Zhang, Xi Chen, Dengyong Zhou, and Michael I. Jordan. Spectral methods meet
     EM: A provably optimal algorithm for crowdsourcing. Journal of Machine Learning
     Research, 17(102):1–44, 2016. URL https://jmlr.org/papers/v17/14-511.html.

 [7] Glenn W. Brier. Verification of forecasts expressed in terms of probability. Monthly
     Weather Review, 78(1):1–3, 1950. doi:
     10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2. URL
     https://journals.ametsoc.org/view/journals/mwre/78/1/1520-
     0493_1950_078_0001_vofeit_2_0_co_2.xml.

 [8] Chuan Guo, Geoff Pleiss, Yu Sun, and Kilian Q. Weinberger. On calibration of modern
     neural networks. In Doina Precup and Yee Whye Teh, editors, Proceedings of the 34th
     International Conference on Machine Learning, volume 70 of Proceedings of Machine
     Learning Research, pages 1321–1330. PMLR, 2017. URL
     https://proceedings.mlr.press/v70/guo17a.html.

 [9] Jochim Spitz, Pieter Moors, Johan Wagemans, and Werner F. Helsen. The impact of
     video speed on the decision-making process of sports officials. Cognitive Research:
     Principles and Implications, 3(1):16, 2018. doi: 10.1186/s41235-018-0105-8. URL
     https://link.springer.com/article/10.1186/s41235-018-0105-8. Article 16. Public data and
     analysis: https://osf.io/huprz/.

[10] Jochim Spitz, Johan Wagemans, Daniel Memmert, A. Mark Williams, and Werner F.
     Helsen. Video assistant referees (VAR): The impact of technology on decision making in
     association football referees. Journal of Sports Sciences, 39(2):147–153, 2021. doi:
     10.1080/02640414.2020.1809163. URL https://doi.org/10.1080/02640414.2020.1809163.
     Published online 14 August 2020. Public data: https://osf.io/c3agk/.

                                              21

[11] Anthony Costa Constantinou, Norman Elliott Fenton, and Liam Jackson Hunter Pollock.
     Bayesian networks for unbiased assessment of referee bias in Association Football.
     Psychology of Sport and Exercise, 15(5):538–547, 2014. doi:
     10.1016/j.psychsport.2014.05.009. URL
     https://www.sciencedirect.com/science/article/pii/S1469029214000776.

[12] Charles F. Manski. Partial Identification of Probability Distributions. Springer Series in
     Statistics. Springer, New York, 2003. ISBN 978-0-387-00454-9. doi: 10.1007/b97478.
     URL https://link.springer.com/book/10.1007/b97478.

[13] The International Football Association Board. Laws of the game 2026/27: Video
     Assistant Referee (VAR) protocol and Law 5, 2026. URL
     https://downloads.theifab.com/downloads/laws-of-the-game-202627-single-pages?l=en.
     Fixed 2026/27 edition; accessed 29 November 2026. Historical incidents require the
     applicable historical edition.

[14] Premier League. What is the Premier League’s Key Match Incidents (KMI) Panel?,
     August 2026. URL https://www.premierleague.com/en/news/4243568/what-is-the-
     premier-leagues-key-match-incidents-kmi-panel. Published 23 August 2026; accessed 29
     November 2026.

[15] Premier League. PGMOL release VAR audio from Spurs v Liverpool, October 2023.
     URL https://www.premierleague.com/en/news/3718057. Published 3 October 2023;
     includes the official PGMOL statement; accessed 29 November 2026.

[16] Premier League. Matchweek 12 referee appointments, 2026. URL
     https://www.premierleague.com/en/news/4768558. Primary record.

[17] Premier League. Arsenal–Manchester City: official match report, 2026. URL
     https://www.premierleague.com/en/news/4771130/report. Primary record.

[18] Premier League Match Centre. Final-corner penalty check: published explanation, 2026.
     URL https://x.com/PLMatchCentre/status/2127112846849003906. Primary record.

[19] BBC Sport. Analysis of the disputed Arsenal–Manchester City decisions, 2026. URL
     https://www.bbc.com/sport/football/articles/c9m2j7nxg8kmo. 29 November 2026.

[20] Premier League Match Centre. Equaliser: published goal-check explanation, 2026. URL
     https://x.com/PLMatchCentre/status/2127105749780230241. Primary record.

[21] Archivo VAR. Final-corner handball and preceding goalkeeper contact, 2026. URL
     https://x.com/ArchivoVAR/status/2127113410978455659. Collective analyst; original
     public post text verified through X oEmbed. Media not independently viewed.

[22] BBC Sport. Arsenal–Manchester City: live coverage, 2026. URL
     https://www.bbc.com/sport/football/live/cjr4gwnw4674t. Original live pages 1–5; Cann
     at 19:24 and 19:29 GMT.

[23] The Scottish Sun. Mark Halsey assessment of the late penalty incident, 2026. URL
     https://www.thescottishsun.co.uk/sport/17134386/arsenal-man-city-viktor-gyokeres-
     penalty-handball/. 29 November 2026.

[24] Football Insider. Keith Hackett assessment of the late penalty incident, 2026. URL
     https://www.footballinsider247.com/arsenal/ex-refs-chief-shares-two-word-response-
     after-re-analysing-viktor-gyokeres-footage-in-arsenal-vs-man-city. 29 November 2026.



                                               22

[25] Metro. Published referee explanation and Premier League Productions reactions, 2026.
     URL
     https://metro.co.uk/2026/11/29/var-said-deny-man-city-penalty-arsenal-29827401/. 29
     November 2026.
[26] The Times. Howard Webb tells Forest: You deserved one penalty against Everton, 2024.
     URL https://www.thetimes.co.uk/article/howard-webb-nottingham-forest-everton-
     penalty-qdg0xt2tw. 30 April 2024. Reported KMI panel votes; original panel report not
     retrieved.
[27] Premier League. Match Officials Mic’d Up: Webb analyses key incidents in MW30–35,
     2024. URL https://www.premierleague.com/en/news/3990215/match-officials-micd-up-
     webb-analyses-key-incidents-in-mw30-35. 30 April 2024. Primary transcript of Howard
     Webb’s explanations.
[28] Openfootball. football.json: English Premier League match data, 2023/24–2025/26.
     GitHub dataset, 2026. URL https://github.com/openfootball/football.json. Seasonal
     en.1.json snapshots retrieved through the GitHub contents API; CC0 1.0. Accessed 29
     November 2026.
[29] skthewimp. Football Club Elo: Premier League results from Football-Data.co.uk. GitHub
     repository and documented CSV mirror, 2026. URL
     https://github.com/skthewimp/football. README attributes seasonal E0.csv files to
     Football-Data.co.uk and a 25 May 2026 download. Mirror bytes were retrieved; original
     CSV bytes were not independently verified. Accessed 29 November 2026.
[30] Harry Edwards. How the 2024–25 Premier League table would look without VAR ‘errors’.
     Squawka, 2025. URL
     https://www.squawka.com/en/features/premier-league-var-errors-2024-25/. Rolling
     publisher feature containing self-selected audience poll percentages. Respondent counts
     and poll-closing timestamps were unavailable. Accessed 29 November 2026.
[31] Squawka. Stand Premier League 2025/2026 zonder VAR fouten, 2026. URL https:
     //www.squawka.com/nl/features/stand-premier-league-2025-2026-zonder-var-fouten/.
     Historical Dutch edition, translated by Dave Sneekes; retrieved body covers rounds 1–35.
     Displayed 2 December 2025 date is not a valid per-poll timestamp. Accessed 29 November
     2026.
[32] Premier League. Match Officials Mic’d Up Pt 1: Webb analyses key incidents from
     Matchweeks 1–4 in 2023/24, September 2023. URL
     https://www.premierleague.com/en/news/3673547. 5 September. Official transcript
     covering six incidents. Accessed 29 November 2026.
[33] Premier League. Match Officials Mic’d Up: Webb analyses key incidents in MW21–25,
     February 2025. URL https://www.premierleague.com/en/news/4249854. 18 February.
     Six incident sections are included despite the introduction’s count of five. Accessed 29
     November 2026.
[34] C. J. Clopper and E. S. Pearson. The use of confidence or fiducial limits illustrated in the
     case of the binomial. Biometrika, 26(4):404–413, 1934. doi: 10.1093/biomet/26.4.404.
[35] Dale Johnson. Every Premier League VAR error: Winners, losers and referee statistics,
     2024/25. ESPN; retrieved credited republication at EUCUP, 2025. URL
     https://www.eucup.com/1110933/. Original ESPN story 45340176. Original page was not
     fully retrievable; the republication supplies the selected season-error register. Accessed 29
     November 2026.

                                               23

[36] Dale Johnson. Every VAR error: How Arsenal escaped red cards and penalties. BBC
     Sport; retrieved credited republication at Adom Online, May 2026. URL https:
     //www.adomonline.com/every-var-error-how-arsenal-escaped-red-cards-and-penalties/.
     30 May. Original BBC article cvgzl2gmvrzo. The register preserves a printed VAR
     category/vote conflict and distinguishes legal questions from physical events. Accessed 29
     November 2026.

[37] Dale Johnson. With LaLiga in chaos, it is now clear and obvious VAR is broken
     everywhere. ESPN; retrieved credited republication at GHANAsoccernet, January 2024.
     URL https://ghanasoccernet.com/with-laliga-in-chaos-its-now-clear-and-obvious-var-is-
     broken-everywhere. Original ESPN story 39277523. Identifies two incorrect Premier
     League interventions after 20 rounds. Accessed 29 November 2026.

[38] Dale Johnson. Forest are enraged over extremely poor VAR decisions. But are they right?
     ESPN; retrieved republication at GHANAsoccernet, April 2024. URL
     https://ghanasoccernet.com/forest-are-enraged-over-extremely-poor-var-decisions-but-
     are-they-right. Republication dated 23 April; original ESPN story 39960844 dated 22
     April. Explicitly identifies the Burke and Souza handball interventions at Luton–Sheffield
     United as incorrect. Accessed 29 November 2026.

[39] Sky Sports. Liverpool disallowed goal vs Man City: Howard Webb says ‘not
     unreasonable’ to rule out Virgil van Dijk header, November 2025. URL
     https://www.skysports.com/football/news/13468639/liverpool-disallowed-goal-vs-man-
     city-howard-webb-says-not-unreasonable-to-rule-out-virgil-van-dijk-header. 11
     November. Official programme discussion and decision transcript. Accessed 29 November
     2026.

[40] Sky Sports. Diogo Dalot tackle on Jeremy Doku: PGMOL chief Howard Webb
     unconvinced Man Utd defender deserved red card, January 2026. URL
     https://www.skysports.com/football/news/13496673/diogo-dalot-tackle-on-jeremy-doku-
     pgmol-chief-howard-webb-unconvinced-man-utd-defender-deserved-red-card. 20 January.
     Official programme discussion and decision transcript. Accessed 29 November 2026.

[41] Wassily Hoeffding. Probability inequalities for sums of bounded random variables.
     Journal of the American Statistical Association, 58(301):13–30, 1963. doi:
     10.1080/01621459.1963.10500830. URL https://doi.org/10.1080/01621459.1963.10500830.

[42] Glenn Shafer, Alexander Shen, Nikolai Vereshchagin, and Vladimir Vovk. Test
     martingales, Bayes factors and p-values. Statistical Science, 26(1):84–101, 2011. doi:
     10.1214/10-STS347. URL https://arxiv.org/abs/0912.4269.

[43] The Times. Howard Webb tells Forest: You deserved one penalty against Everton, April
     2024. URL https://www.thetimes.co.uk/article/howard-webb-nottingham-forest-everton-
     penalty-qdg0xt2tw. 30 April. Reports referee and VAR panel votes for three penalty
     appeals. Retrieved through the search index; direct page opening was unavailable.
     Accessed 29 November 2026.

[44] Nick Mashiter. Forest should have had one penalty in Everton defeat: KMI Panel. BBC
     Sport; retrieved republication at NewsATW, April 2024. URL
     https://newsatw.com/nottingham-forest-should-have-had-one-penalty-in-everton-defeat-
     kmi-panel/. 30 April. Original BBC article crgyd4e8xeeo unavailable to direct retrieval.
     Search-index text includes the split and majority rationale, resolving the Young handball
     vote as three supporting the no-penalty call and two opposing it. Accessed 29 November
     2026.


                                               24

[45] Football-Data.co.uk. England football results and betting data archive, 2026. URL
     https://www.football-data.co.uk/englandm.php. Original publisher identified by the
     mirror; E0.csv seasons 2324, 2425, and 2526. Accessed 29 November 2026.

[46] Dale Johnson. Revealed: Every VAR and refereeing error so far in the Premier League
     season. ESPN; retrieved credited republication at The Sports Affiliate, January 2025.
     URL https://thesportsaffiliate.com/2025/01/13/revealed-every-var-and-refereeing-error-
     so-far-in-the-premier-league-season/. 13 January. Original ESPN story 43320888. Used
     for published vote splits on below-threshold on-field errors. Accessed 29 November 2026.

[47] RefCard. Methodology and historical Premier League club incident ledgers, 2026. URL
     https://therefcard.com/methodology. Secondary structured compilation of reported KMI
     judgments. Specific club-page URLs are preserved in the incident register. RefCard
     (therefcard.com), CC BY 4.0. Accessed 29 November 2026.

[48] Premier League. What is the Premier League’s Key Match Incidents (KMI) Panel?,
     August 2026. URL https://www.premierleague.com/en/news/4243568/what-is-the-
     premier-leagues-key-match-incidents-kmi-panel. 23 August. Describes 2026/27 weekly
     publication, collective review, and separate on-field and VAR questions. Accessed 29
     November 2026.

[49] RefCard. Licence and attribution, 2026. URL https://therefcard.com/license/.
     Compilation and derived figures licensed under CC BY 4.0; third-party journalistic
     wording and underlying feeds are excluded. Accessed 29 November 2026.

[50] Premier League. Premier League match round 1 – Key Match Incidents Panel outcomes,
     2026. URL https://resources.premierleague.pulselive.com/premierleague/document/2026/
     09/01/8dccf360-66f1-48c8-a8ea-d24e2f5ed3ae/2026-27-KMI-Panel-Matchweek-1.pdf.
     Official 2026/27 report. Article published 2026-09-02; accessed 29 November 2026.

[51] Premier League. Premier League match round 2 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/09/08/
     fb9baf79-2494-4e7a-b413-cdb8afb950ae/2026-27-KMI-Match-Round-2-decisions.pdf.
     Official 2026/27 report. Article published 2026-09-09; accessed 29 November 2026.

[52] Premier League. Premier League match round 3 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/09/15/
     97cb02ab-c91e-47b9-b425-a498cae9146c/2026-27-KMI-Match-Round-3-decisions.pdf.
     Official 2026/27 report. Article published 2026-09-16; accessed 29 November 2026.

[53] Premier League. Premier League match round 4 – Key Match Incidents Panel outcomes,
     2026. URL https:
     //resources.premierleague.pulselive.com/premierleague/document/2026/09/22/0df3c19a-
     ca6e-43f8-a9b3-7c26afb5ee0b/2026-27-KMI-Panel-Match-Round-4-decisions.pdf. Official
     2026/27 report. Article published 2026-09-23; accessed 29 November 2026.

[54] Premier League. Premier League match round 5 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/09/30/
     04796440-8d98-4d21-bd03-c57c8be43ae7/2026-27-KMI-Match-Round-5-decisions-a.pdf.
     Official 2026/27 report. Article published 2026-09-30; accessed 29 November 2026.



                                              25

[55] Premier League. Premier League match round 6 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/10/19/
     02e24efa-f88b-4400-83ad-b3dbdfa30004/2026-27-KMI-Match-Round-6-decisions.pdf.
     Official 2026/27 report. Article published 2026-10-21; accessed 29 November 2026.

[56] Premier League. Premier League match round 7 – Key Match Incidents Panel outcomes,
     2026. URL https://resources.premierleague.pulselive.com/premierleague/document/
     2026/10/27/21fd5fed-34a0-44b2-b0f1-4e09d1ab937a/2026-27-KMI-Match-Round-7.pdf.
     Official 2026/27 report. Article published 2026-10-28; accessed 29 November 2026.

[57] Premier League. Premier League match round 8 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/11/03/
     e73d1770-d562-4fdb-83f3-23fb576a2932/2026-27-KMI-Match-Round-8-decisions.pdf.
     Official 2026/27 report. Article published 2026-11-04; accessed 29 November 2026.

[58] Premier League. Premier League match round 9 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/11/10/
     1512901c-6615-403d-8d14-ed9e8395f30a/2026-27-KMI-Match-Round-9-decisions.pdf.
     Official 2026/27 report. Article published 2026-11-11; accessed 29 November 2026.

[59] Premier League. Premier League match round 10 – Key Match Incidents Panel outcomes,
     2026. URL
     https://resources.premierleague.pulselive.com/premierleague/document/2026/11/19/
     649d0b36-5c72-45d2-bf56-7edd061fef16/2026-27-KMI-Match-Round-10-decisions.pdf.
     Official 2026/27 report. Article published 2026-11-18; accessed 29 November 2026; current
     PDF path version dated 19 November 2026.

[60] Jan Held, Hani Itani, Anthony Cioppa, Silvio Giancola, Bernard Ghanem, and Marc
     Van Droogenbroeck. X-VARS: Introducing explainability in football refereeing with
     multi-modal large language models. In Proceedings of the IEEE/CVF Conference on
     Computer Vision and Pattern Recognition (CVPR) Workshops, pages 3267–3279, June
     2024. doi: 10.1109/CVPRW63382.2024.00332. URL
     https://openaccess.thecvf.com/content/CVPR2024W/CVsports/html/Held_X-
     VARS_Introducing_Explainability_in_Football_Refereeing_with_Multi-
     Modal_Large_Language_CVPRW_2024_paper.html. Author-released annotations:
     https://github.com/heldJan/X-VARS.

[61] Daniel Walker, Cara E. Staniforth, Jordan Thomas, Fallon Parker, Usman Khizar,
     Nathaniel J. Lawton, Tamryn Vermaak, and Jade L. Jukes. Psychology at the screen:
     Investigating the current VAR protocol. PLOS ONE, 21(4):e0345704, 2026. doi:
     10.1371/journal.pone.0345704. URL
     https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0345704. Public data:
     https://osf.io/zjrp7/.

[62] FIFA. The making of the Video Operation Room (VOR), September 2018. URL
     https://inside.fifa.com/en/innovation/news/making-of-the-vor. Published 30 September
     2018; accessed 29 November 2026. Aggregate tournament accuracy statement.

[63] TNT Sports. Arsenal–Manchester City: live commentary, 2026. URL
     https://www.tntsports.co.uk/football/premier-league/2026-2027/arsenal-manchester-
     city_mtc21883352/live-commentary.shtml. Match dated 29 November 2026.


                                             26

[64] Manchester City FC. City held to a point in thriller with Arsenal, 2026. URL
     https://www.mancity.com/news/mens/arsenal-v-city-november-29-premier-league-
     match-report-63931564. Primary record.

[65] Archivo VAR. Commentary on the Bruno–Doku incident, 2026. URL
     https://x.com/ArchivoVAR/status/2127117782169034870. Collective analyst; original
     public post text verified through X oEmbed. Media not independently viewed.

[66] Sky Sports. Arsenal 2–2 Manchester City: match report, 2026. URL
     https://www.skysports.com/football/arsenal-vs-man-city/report/559554. 29 November
     2026.

[67] Premier League. Premier League sets football principles for 2026/27 season, 2026. URL
     https://www.premierleague.com/en/news/4674118/premier-league-sets-football-
     principles-for-202627-season. Competition-specific season guidance.

[68] The International Football Association Board. Laws of the Game 2026/27: Video
     Assistant Referee protocol, 2026. URL
     https://www.theifab.com/laws/latest/video-assistant-referee-var-protocol/. Read with
     the Premier League adoption of optional changes.




                                            27

A      Theoretical foundations and certification
This appendix develops the framework in the order needed to use it. We first fix the decision
target and show why verdict observations alone cannot identify knowing error. Joint-probability
bounds then give the sharp characterization. Reference and knowledge measurements supply its
inputs; simultaneous coverage combines them into the Scandalous Certification Theorem. Fi-
nally, we distinguish exact model calculations from certified inference, derive match-comparison
bounds, and state the assumptions needed for statistical testing. Each proof appears immedi-
ately after its result.

                         Table 7: The proof chain behind the main framework.

Step                       Mathematical question and result
Define the target          What do verdict observations identify about K? Proposition A.1.
Sharp characterization     Which s and θ satisfy the marginal constraints? Theorem A.2 and
                           Corollary 4.1.
Measurement                How do reference error, probes, and process evidence constrain e and k?
                           Theorem A.4, Lemma A.7, and Proposition A.8.
Certification              How do valid input guarantees compose? Theorem 5.1, proved in
                           Subsection A.6.
Comparison                 What does a match score or a league rank mean under incomplete coverage?
                           Propositions A.11–A.13.
Testing                    When is a rejection probability controlled? Theorem A.14 and
                           Propositions A.15 and A.16.



A.1       Fix the target before interpreting observations

Fix the official, role, required action, decision time, and conditioning information described
in Section 2. Under that common law, write e = Pr(W = 1), k = Pr(K = 1), and s =
Pr(W = 1, K = 1). These may be population probabilities or probabilities conditional on one
incident’s evidence; all inputs must use the same interpretation. The action must be under the
official’s authority and control. A failure of communication, a mistaken procedural state, and a
knowingly incorrect chosen action are separate hypotheses under this definition. A reference or
reviewer judgment is an observation about the target; it is not automatically the target itself.
   The following result explains why a numerical knowledge restriction is a substantive part of
the framework, even if the verdict were known perfectly.

Proposition A.1 (Nonidentification without a knowledge measurement). Even if the true
actions T were observed without error, the joint distribution of actions, verdicts, and reviewer
responses does not identify s without a restriction connecting those observations to K. Holding
that observable distribution fixed, every s ∈ [0, e] is compatible with some latent knowledge
distribution. An independently justified floor k ≥ κ restricts this set to (20), but generally does
not reduce it to one point.

Proof of Proposition A.1. Fix any distribution of all observable quantities and even grant ob-
servation of T , hence of W . If e > 0, choose any s ∈ [0, e], let K | W = 1 be Bernoulli with
success probability s/e, and set K = 1 on W = 0. This changes no observable distribution while
giving Pr(W K = 1) = s and k = 1 − e + s. If e = 0, necessarily s = 0. When a floor k ≥ κ is
imposed, this construction admits exactly s ≥ [e + κ − 1]+ ; Theorem A.2 excludes all smaller
values. Additional reviewer responses do not remove this equivalence unless a measurement
restriction links them to the official’s knowledge state; empirical validation of that restriction
is a separate question.

                                                 28

    Nonidentification from observations alone does not prohibit a conditional point score. A spec-
ified model supplies the additional restrictions; the distinction is between a result conditional
on those restrictions and an empirically validated measurement of knowing error.
   The conditioning requirement is substantive. Suppose Pr(K = 1 | Q) = 0.99, T = 1 on
every opportunity, knowledgeable officials always choose D = 1, and the remaining officials
choose D = 0. Then s = 0, yet after selecting a no-call, Pr(T = 1 | D = 0, Q) = 1 and
Pr(K = 1 | D = 0, Q) = 0. A pre-decision qualification prior cannot be substituted for either
k = Pr(K = 1 | E) or θ = Pr(K = 1 | W = 1, E) after selection on the observed decision.
Incident-posterior bounds require both the error probability and the knowledge floor on the
same evidence.

A.2     From marginal constraints to the sharp characterization

The preceding equivalence is broken by an explicit restriction on knowledge. The complete
joint table makes the resulting identified set transparent. All probabilities and error allowances
below lie in [0, 1].
Theorem A.2 (Sharp qualification bounds). For known marginals e and k,
                                  [e + k − 1]+ ≤ s ≤ min(e, k).                              (19)
If only k ≥ κ is known, the sharp identified interval is
                                      s ∈ [[e + κ − 1]+ , e].                                (20)
No independence of W and K is assumed.

Proof. The full joint table of W and K is
                                           K=1      K=0
                                 W =1        s       e−s
                                 W =0      k − s 1 − e − k + s.
Its entries are nonnegative if and only if max(0, e + k − 1) ≤ s ≤ min(e, k). Every such table is
a valid probability distribution, proving both bounds and sharpness in (19). If k ≥ κ, the lower
bound is minimized at k = κ, while s = e is attained by setting k = 1. All intermediate values
are attainable: for any s ∈ [[e + κ − 1]+ , e], take k = 1 − e + s and use the table above. Thus
min(e, κ) would be an invalid upper endpoint when κ is only a lower bound.

A.2.1    Knowledge conditional on a mistake

For e > 0, the identity s = eθ converts the preceding joint-event bound into the main
conditional-knowledge result. The construction below establishes attainability as well as the
inequality.

Proof of sharpness in Corollary 4.1. The lower and upper bounds follow from the argument in
the main text. To show every value is attainable, fix any
                                                 1−κ
                                      [︃    {︃             }︃   ]︃
                                  t ∈ max 0, 1 −     ,1
                                                  e
and assign the following conditional probabilities:
                                         K=1 K=0
                                    W =1  et e(1 − t)
                                    W =0 1−e    0.

                                                 29

All entries are nonnegative and sum to one. They give Pr(W = 1 | E) = e, k = 1 − e + et ≥ κ,
and Pr(K = 1 | W = 1, E) = t. In particular, t = 1 attains the upper endpoint with k = 1.
Multiplication by 100e attains every score in (9). The construction is compatible with binary
decision targets: take D = 0 and T = W .
  For completeness, if k is known exactly rather than only lower bounded, division of the
conditional version of (19) by e > 0 gives the sharper interval
                                                                                                  [︄                                                                      }︃]︄
                                                                                             [e + k − 1]+          k
                                                                                                                                                                {︃
                                                                                          θ∈              , min 1,                                                               .
                                                                                                   e               e

The joint table in the proof of Theorem A.2 attains every value. When e = 0, s = 0 and the
conditioning event W = 1 has probability zero, so no value of θ is identified or needed.


                                     Qualification yields sharp bounds on knowing error
                                     θ ≥ max{0, 1 − (1 − κ)/e}                and      100[e + κ − 1]₊ ≤ Sc ≤ 100e


                                                   A. Knowledge among wrong decisions                                                                               B. Score interval at illustrative e = 0.9270
  Lower bound on knowledge given error (%)




                                             100                                                                                                              100

                                                                                                                                Scandalous interval (0–100)
                                             80                                                                                                               80


                                             60                                                                                                               60
                                                                                                                                                                                     κ = 0.90: [82.7, 92.7]


                                             40                                                                                                               40


                                             20                                                                                                               20
                                                                                       κ = 0.50           κ = 0.90                                                                                            Sharp lower endpoint
                                                                                       κ = 0.80           κ = 0.95                                                                                            Sharp upper endpoint
                                              0                                                                                                                0
                                               0.0         0.2        0.4          0.6              0.8           1.0                                           0.0          0.2        0.4        0.6          0.8                  1.0
                                                                     Error probability e                                                                                        Assumed actual-knowledge floor κ
                                     Exact conditional calculations. No independence between error and knowledge is required.
                                     The knowledge floor must apply to the same evidence as e; a required qualification standard alone is insufficient.




Figure 6: Exact conditional bounds. Left: the sharp lower bound on knowledge given error as the
stipulated mistake probability e varies for several actual-knowledge floors κ. Right: the sharp Scandalous
interval as κ varies at the illustrative fixed value e = 0.927027. The curves visualize Corollary 4.1; they
do not estimate either input from a match. All inputs must share the same role, decision stage, and
conditioning evidence.



A.3                                                A professional requirement gives an accountability frontier

An actual-knowledge floor and a required professional standard answer different questions. The
former restricts k directly. The latter permits a shortfall d = [κreq − k]+ and constrains the
combination of knowing error and that shortfall.

Proposition A.3 (Sharp frontier under a required standard). For a required standard κreq ∈
[0, 1],
                           s + [κreq − k]+ ≥ [e + κreq − 1]+ .
The lower bound is sharp. When its right side is positive, every allocation between knowing
error and shortfall along the lower frontier is attainable. The sum is an accountability quantity,
not a probability of a union of events.

Proof. For the normative result, put u = Pr(W = 1, K = 0). Then e = s + u and u ≤ 1 − k,
whence
                       e + κreq − 1 ≤ s + κreq − k ≤ s + [κreq − k]+ .

                                                                                                                        30

Taking the positive part is valid because the right side is nonnegative. For sharpness, let
c = e + κreq − 1 > 0. For each s ∈ [0, c], assign probabilities s, e − s, 1 − e, 0 to the cells
(1, 1), (1, 0), (0, 1), (0, 0), respectively. Then k = 1 − e + s and [κreq − k]+ = c − s, attaining
equality throughout the frontier. When c ≤ 0, set s = 0 and k = κreq in the joint table. Both
knowing error and knowledge shortfall are zero, again attaining the bound.


A.4    Verdict evidence: reference uncertainty and calibration

The characterization needs the probability of an incorrect required action. Public audits ordinar-
ily observe disagreement with a reference instead. The next result transfers such disagreement
through an explicit reference-error allowance, while preserving the distinction between actual
and required knowledge.
   Let Tˆ︁ denote a reference verdict, which may be supplied by a crowd or an expert panel, and
define
                   Z = 1{D ̸= Tˆ︁},     z = Pr(Z = 1),     ϵ = Pr(Tˆ︁ ̸= T ) ≤ η.          (21)
The budget η must concern reference correctness relative to T in the target population, not
merely agreement with another unvalidated panel. For an incident-posterior application, every
probability and budget in this subsection must instead hold conditional on the same E; a
marginal calibration guarantee does not automatically survive that conditioning.

Theorem A.4 (Sharp bounds with reference uncertainty). Under (21), |z − e| ≤ η. If k ≥ κ,
the sharp identified interval based only on z, η, and κ is
                                 [︂                                ]︂
                             s ∈ [z − η + κ − 1]+ , min(1, z + η) .                           (22)

For a normative knowledge standard, the sharp lower bound becomes

                              s + [κreq − k]+ ≥ [z − η + κreq − 1]+ .                         (23)

These statements allow arbitrary dependence between reference error, official error, and knowl-
edge.

Proof of Theorem A.4. Let E = 1{Tˆ︁ ̸= T }. Whenever E = 0, the two error indicators W =
1{D ̸= T } and Z = 1{D ̸= Tˆ︁} coincide. Consequently |W − Z| ≤ E pointwise and |e − z| ≤
E|W − Z| ≤ ϵ ≤ η. Substitution of e ≥ max(0, z − η) into Theorem A.2 and Proposition A.3
prove the lower bounds; the upper bound follows from s ≤ e ≤ min(1, z + η).
   The endpoints are attainable using binary actions, so the claim does not rely on asymptotics.
Fix D = 0, set T = W and Tˆ︁ = Z, and write e− = max(0, z − η). Couple W and Z so that W ≤
Z, Pr(W = 1) = e− , and Pr(Z = 1) = z. The reference error is then z − e− ≤ η. Choose the
sharp lower-endpoint joint distribution of W, K from Theorem A.2; it can be combined with the
prescribed W, Z distribution by drawing K conditionally on W . This attains [z − η + κ − 1]+ .
For the upper endpoint, write e+ = min(1, z + η), couple Z ≤ W with these marginals, and
set K = 1 everywhere. Then the reference error is e+ − z ≤ η and s = e+ . Mixtures of the
endpoint models preserve z, the reference-error budget, and the knowledge floor and attain every
intermediate s. Finally, combine the first coupling with the normative frontier construction in
Proposition A.3 to establish sharpness of (23).

  The argument applies to categorical actions as well, since only the implication Tˆ︁ = T ⇒ W =
Z is needed. An acceptable-action-set formulation must define reference error as disagreement
between the relevant sets before using the same implication.



                                                31

A.4.1    What establishes the reference-error allowance?

The previous theorem is useful only when its allowance has an appropriate interpretation.
Agreement with a second fallible panel is not, by itself, a bound relative to the required correct
action.

Lemma A.5 (Transfer from a calibration reference). Let R be a calibration reference and
suppose Pr(Tˆ︁ ̸= R) ≤ a and Pr(R ̸= T ) ≤ b on the same target population. Then

                                    Pr(Tˆ︁ ̸= T ) ≤ min(1, a + b).                             (24)

Without a bound on b, perfect agreement with R does not bound the reference’s error relative to
T below one.

Proof. If Tˆ︁ ̸= T , at least one of Tˆ︁ ̸= R or R ̸= T occurs. The union bound proves (24), without
independence. For the final assertion, take binary actions with R = Tˆ︁ = 1 − T everywhere.
Agreement with R is perfect and error relative to T is one.

  For m ≥ 1 iid calibration items with genuinely known target labels and u reference mistakes,
one-sided exact binomial inversion gives the upper bound
                                    ⎧
                                    ⎨F −1
                                       Beta(u+1,m−u) (1 − β),   u < m,
                             ηU =
                                    ⎩1,                         u = m,

with coverage at least 1 − β. The finite-sample statement follows by inverting the binomial
lower-tail tests; equivalently, ηU solves PrηU {Bin(m, ηU ) ≤ u} = β when u < m. If the labels
are merely a second panel’s judgments, this controls error against that panel; Lemma A.5 is
still needed to reach T . Distribution shift, selective item inclusion, and correlated calibration
items also require separate treatment.

Lemma A.6 (A conditional crowd-majority guarantee). For a binary target, suppose m ≥ 1
and the m reviewer correctness indicators are independent conditional on the target and modeled
incident context, with each correctness probability at least 1/2 + γ, where 0 ≤ γ ≤ 1/2. For a
panel size fixed before inspecting votes and a fixed tie rule, the majority reference satisfies

                               Pr(Tˆ︁ ̸= T | context) ≤ exp(−2mγ 2 ).                          (25)
                                                                         ∑︁
Proof. Let Aj indicate a correct response. The conditional mean of j Aj is at least m/2 + mγ,
whereas majority failure implies j Aj ≤ m/2. Hoeffding’s inequality for independent bounded
                                 ∑︁

variables gives (25); averaging over the target leaves the same bound [41].

   This is a repeated-sampling guarantee under reliability and independence assumptions, not a
posterior correctness probability for an observed unanimous vote. If every reviewer repeats one
shared erroneous judgment, adding reviewers does not reduce its error probability. Collective
discussion before voting is therefore not evidence for the independence assumption.


A.5     Knowledge evidence: measurement and transfer

The verdict module supplies a restriction on e. A separate measurement restriction must supply
the actual-knowledge floor. We give two interfaces: matched probes and contemporaneous
process evidence. Neither derives a numerical knowledge floor from an appointment alone.




                                                 32

A.5.1    Matched probes and transport to the audited decisions

Lemma A.7 (Knowledge from matched probes). Let A indicate a correct response on a matched
qualification probe, with p = Pr(A = 1) and kprobe = Pr(Kprobe = 1). If Pr(A = 1 | Kprobe =
0) ≤ g, with 0 ≤ g < 1, then
                                                 p−g
                                              [︃     ]︃
                                     kprobe ≥           .                              (26)
                                                 1−g +
If a justified transport condition is klive ≥ kprobe − ∆, with ∆ ≥ 0, then a valid probe-success
lower bound pL implies                      [︄[︃             ]︄
                                                 pL − g
                                                        ]︃
                                    klive ≥                −∆ .                             (27)
                                                  1−g +        +

Proof. By total probability and Pr(A = 1 | Kprobe = 1) ≤ 1, p ≤ kprobe + (1 − kprobe )g.
Rearranging and taking the positive part proves (26). Monotonicity in p and the transport
condition prove (27).
                                                                                    −1
   For a successes among m iid probes, a one-sided exact lower bound is pL = FBeta(a,m−a+1)    (β)
for a > 0, and pL = 0 for a = 0. This is again binomial test inversion. The assumption on g is
a substantive measurement restriction: a binary question alone does not imply g = 1/2, since
partial information and unequal base rates can make success without the defined knowledge
state more likely. If g is uncertain, use a simultaneously valid upper bound gU < 1; if no bound
below one is justified, this bridge supplies only the trivial floor zero. The transport gap ∆ must
cover differences in role, available footage, timing, pressure, and incident difficulty. Neither
a high score on a rules test nor appointment to a match identifies a numerical live-incident
knowledge floor without an appropriate measurement and transport argument. A stipulated
floor can still be used for a clearly conditional analysis.

A.5.2    Contemporaneous process evidence

This extension is a measurement design for future work. The empirical datasets in this paper
do not supply the knowledge labels needed to validate it. Fix the same target population or
conditioning information used for the official error. Let B = 1 mean that a predefined protocol
records positive evidence of knowledge. For example, the protocol may require an authenticated,
correctly attributed statement identifying the required next action at the relevant time. Let
q = Pr(B = 1). The indicator B is a measurement and is not equated with K.

Proposition A.8 (Knowledge and error from process evidence). Suppose the protocol has an
absolute false-positive allowance

                                     Pr(B = 1, K = 0) ≤ δ.                                   (28)

Then
                                          k ≥ [q − δ]+ .                                     (29)
If h = Pr(W = 1, B = 1) is also supplied, then

                                          s ≥ [h − δ]+ .                                     (30)

With reference disagreement Z and reference error at most η as in (21), write hZ = Pr(Z =
1, B = 1). Then
                                    s ≥ [hZ − η − δ]+ .                               (31)
No independence between these variables is required.


                                               33

Proof. Partitioning positive knowledge evidence gives

                      q = Pr(B = 1, K = 1) + Pr(B = 1, K = 0) ≤ k + δ,

which proves (29). Similarly,

              h = Pr(W = 1, B = 1, K = 1) + Pr(W = 1, B = 1, K = 0) ≤ s + δ.

If E = 1{Tˆ︁ ̸= T }, then |W B − ZB| ≤ E pointwise. Thus |h − hZ | ≤ η; substitution gives the
final bound. Nonnegativity justifies each positive part.

   The allowance δ concerns the joint event (B = 1, K = 0), not the conditional false-positive
probability Pr(B = 1 | K = 0) used in some measurement models. The latter, if bounded by
b < 1, instead gives k ≥ [(q − b)/(1 − b)]+ by the same argument as the matched-probe lemma.
The two budgets must not be interchanged. Neither budget is automatically observable when
actual knowledge is latent; its validation needs a defensible operational reference or explicit
measurement restrictions.
   If the measurement is calibrated in another setting, a further transport allowance is required.
A bound ktarget ≥ kcalibration − τ , together with simultaneous bounds q ≥ qL , δ ≤ δU , and
τ ≤ τU , yields ktarget ≥ [qL − δU − τU ]+ . For process evidence observed directly in the target
decisions, simultaneous bounds hZ ≥ hZ,L , η ≤ ηU , and δ ≤ δU give s ≥ [hZ,L − ηU − δU ]+ with
their joint coverage probability.
   The joint bound can improve the marginal knowledge-floor bound because h ≥ e + q − 1.
It uses information about whether positive knowledge evidence occurs on mistaken decisions.
The original Scandalous interval remains sharp relative to the summarized inputs (e, κ); it need
not remain sharp after richer joint observations are added. No sharpness claim for the full
process-evidence model is needed for the sound inequalities above.


A.6    Composition: the Scandalous Certification Theorem

We now connect the preceding results to the main framework. Suppose valid module guarantees
supply a lower and upper reference-disagreement bound zL ≤ z ≤ zU , a reference-error bound
ϵ ≤ ηU , a probe-success bound p ≥ pL , a success-without-knowledge allowance g ≤ gU < 1,
and a transport allowance ∆ ≤ ∆U , with 0 ≤ gU < 1 and ∆U ≥ 0. On the event where these
guarantees all hold, the previous results imply
                                                                    pL − g U
                                                                      [︃              ]︃
       eL = [zL − ηU ]+ ≤ e ≤ eU = min(1, zU + ηU ),       k ≥ κL =          − ∆U .
                                                                     1 − gU      +

A direct process-evidence floor may replace the probe expression. This is a modular interface:
the following proof uses the resulting bounds and their coverage, rather than requiring one
particular measurement design.

Complete proof of Theorem 5.1. Let G = {eL ≤ e ≤ eU , k ≥ κL }. On G, Theorem A.2 gives

                                100[eL + κL − 1]+ ≤ 100s ≤ 100eU .

When eL > 0, the function f (e, κ) = [1−(1−κ)/e]+ is nondecreasing in both arguments on e > 0,
0 ≤ κ ≤ 1. Corollary 4.1 therefore gives θ ≥ f (eL , κL ) on the same event. If PrD (G) ≥ 1 − α,
both conclusions hold simultaneously with at least that repeated-data coverage. This is an
unconditional guarantee for the stated reporting procedure, not a new conditional coverage
claim obtained by selecting only positive or newsworthy certificates.


                                               34

   For fixed realized bounds, the lower score endpoint is attained at e = eL using the lower-
extremal table above; if eL = 0, take W = 0 and K = 1. The upper endpoint is attained
at e = eU with K = 1. Mixtures of the endpoint laws preserve the summarized inequalities
and attain every intermediate score. For conditional knowledge, fix e = eL > 0 and use the
table in Subsection A.2.1 for each displayed value of θ. Thus each scalar interval is sharp.
Their Cartesian product need not be the exact joint identified set because s = eθ. Richer joint
measurements can impose additional restrictions.
  Finally, let Gj be the validity event for module j, with PrD (Gjc ) ≤ αj , and suppose ∩j Gj ⊆ G.
Then                                            (︂⋃︂ )︂ ∑︂
                                   Pr(G c ) ≤ Pr    Gjc ≤   αj .
                                  D           D
                                                  j           j
No independence between module validity events is used. An assumed structural restriction
without a statistical guarantee remains a condition on the result; it cannot be assigned a failure
budget merely by being listed.

A.6.1    Finite-sample inputs and the limits of composition

For an iid audit with x reference disagreements among n opportunities, one-sided exact inver-
                                           −1
sion gives zL = 0 if x = 0 and zL = FBeta(x,n−x+1)       (βz ) otherwise. If Pr(z ≥ zL ) ≥ 1 − βz ,
Pr(ϵ ≤ ηU ) ≥ 1 − βη , and Pr(k ≥ κL ) ≥ 1 − βk are valid for the same target population, the
union bound gives joint coverage at least 1 − βz − βη − βk . Theorem A.4 then proves (17)
at that coverage level, without requiring the three estimators to be independent. For testing
with random calibration-derived thresholds, a further conditional validity argument is required.
Independent calibration and audit samples provide a simple construction: condition on each
calibration output that covers its parameters, apply the level-α audit test there, and add the
calibration failure probabilities. Arbitrarily fitting budgets after observing the same audit out-
comes does not inherit this guarantee.

A.6.2    Which module precision matters?

The active lower bound is [eL + κL − 1]+ : uncertainty can absorb all error when eL ≤ 1 − κL .
Inside the positive, unclipped region of the probe-based certificate,
                     ∂κL      1           ∂κL    pL − 1                ∂κL
                         =        ,           =            ,               = −1.
                     ∂pL   1 − gU         ∂gU   (1 − gU )2             ∂∆U
These follow by differentiation. Likewise, before the positive-part boundary,
                                 ∂θL    1             ∂θL   1 − κL
                                     =    ,               =        .
                                 ∂κL   eL             ∂eL     e2L
Consequently, the same absolute uncertainty in knowledge matters more for conditional knowl-
edge when errors are rare. At eL = 0.20, increasing the transport allowance by one percentage
point lowers an active θL by five percentage points. These identities motivate separate ablations
of reference reliability, probe validity, and transport; they are mathematical sensitivities, not
empirical estimates of those modules.

A.7     Exact calculations under an explicit model or evidence protocol

The certificate identifies an interval. A point calculation requires either a fully specified prob-
ability model or a separately defined observable index. Keeping those outputs distinct lets a
case study report an exact computed number without claiming that public verdicts uniquely
determine latent knowledge.

                                                  35

A.7.1    The exact Bayesian identity

The knowledge component has an exact Bayesian characterization. Define, on the same observed
information,
                              ki = Pr(Ki = 1 | Oi ),
                                    ai = Pr(Wi = 1 | Ki = 1, Oi ),                                (32)
                                    bi = Pr(Wi = 1 | Ki = 0, Oi ).
Here ai describes error among knowledgeable decisions and bi describes error without knowledge.
Total probability and Bayes’ rule give

                       ei = ki ai + (1 − ki )bi = si + Pr(Ui = 1 | Oi ),                          (33)
                                   ki ai
                       θi =                     ,    si = ki ai = ei θi , ei > 0.                 (34)
                            ki ai + (1 − ki )bi
These identities require no independence of error and knowledge. If ki = 0 or 1, the conditional
error probability in the zero-probability knowledge stratum can be assigned arbitrarily because
its mixture weight is zero. If ei = 0, the score is zero and no value of θi is needed.
   The probability ki is conditional on the observed action, reviewer data, and process evidence
in Oi ; it is not automatically a pre-decision qualification prior. Nor does ki equal θi : conditioning
additionally on error changes the knowledge probability according to the two likelihoods ai , bi .
An appointment can inform a model for knowledge, but transferring a qualification prior to this
conditioning set requires an explicit update or transport assumption.
   Equations (2) and (34) support legitimate model-based probabilities when their inputs are
specified. Corollary 4.1 gives sharp bounds when only the error probability and an actual-
knowledge floor are supplied. Thus mathematical characterization can be exact while empirical
accuracy remains to be established: an assumed input supports a conditional result, and inde-
pendently calibrated inputs support a stronger empirical interpretation.
   For fixed positive a, b, differentiation of (34) gives ∂θ/∂k = ab/[ka + (1 − k)b]2 > 0. However,
k alone does not specify a and b. If a = 0 and e > 0, every error is unknowing; if b = 0 and
e > 0, every error is knowing. This is why the exact identity needs specified likelihoods, whereas
the sharp interval needs only marginal constraints.

A.7.2    A generative model for a conditional point score

A generative model can supply these posterior inputs and propagate their uncertainty. Suppose
that πi (t) = Pr(Ti = t | Ci ), ρi (k | t) = Pr(Ki = k | Ti = t, Ci ), and gi (d | t, k) = Pr(Di =
d | Ti = t, Ki = k, Ci ). Let Li (y | t) be a joint likelihood for reviewer judgments. Under the
explicit conditional-independence assumption Yi ⊥ (Ki , Di ) | (Ti , Ci ),

                        p(t, k, d, y | Ci ) = πi (t)ρi (k | t)gi (d | t, k)Li (y | t).            (35)

The posterior knowing-error probability is
                                    ∑︂
                                           πi (t)ρi (1 | t)gi (d | t, 1)Li (y | t)
                                    t̸=d
                             si = ∑︂                                                 .            (36)
                                           πi (t)ρi (k | t)gi (d | t, k)Li (y | t)
                                    t,k

Unknown parameters can be integrated over under stated priors or estimated with uncertainty.
This produces a posterior conditional on the model; including latent knowledge in the factor-
ization does not by itself establish that the observations identify its parameters or validate the
posterior empirically.

                                                        36

   One familiar binary reviewer model specifies sensitivity αj and specificity βj . Conditional
independence across reviewers then gives
                                                ∏︂ yj
                                 Li (y | 1) =        αj (1 − αj )1−yj ,                       (37)
                                                j
                                                ∏︂               1−yj
                                 Li (y | 0) =       (1 − βj )yj βj      .                     (38)
                                                j

Shared video conditions, discussion, incident difficulty, affiliation, and exposure to the official
ruling can invalidate these factorizations. The likelihood should then retain the relevant de-
pendence. Repeated identifiable reviewers and labeled calibration tasks can inform reliability,
but raw agreement cannot certify these assumptions [5, 6]. The empirical analyses in the main
body evaluate observable verdict and process components; the knowledge-sensitive results are
explicitly conditional scores or bounds, rather than empirically fitted knowledge probabilities.

A.7.3    An exact public-evidence index and its interpretation bridge

Let q ∈ [0, 1] be a fully specified statistic of the documented evidence, for example a weighted
fraction of eligible reviewers opposing a chosen action. Reviewer inclusion, handling of absten-
tions, provenance groups, and weights must be fixed by the reporting protocol. With no eligible
verdicts, q and the index are missing rather than zero. Define
                                 Scev
                                   κ,η (q) := 100[q − η + κ − 1]+ .                           (39)
This is an exact arithmetic function of the reported evidence and scenario parameters. The
superscript distinguishes it from the latent target Sc = 100s. The two quantities become linked
only under the following conditions.
Proposition A.9 (Interpretation of an evidence score). If the same target law satisfies e ≥
[q − η]+ and k ≥ κ, then Sc ≥ Scev
                                κ,η (q). If κreq is only a required standard, the corresponding
implication is
                             100{s + [κreq − k]+ } ≥ Scevκreq ,η (q).
Without the error and knowledge bridges, exact computation of the evidence index does not
identify or certify the latent knowing-error probability.

Proof. Theorem A.2 and monotonicity give s ≥ [e + κ − 1]+ ≥ [q − η + κ − 1]+ . Proposi-
tion A.3 gives the required-standard version. The final statement follows from Proposition A.1;
computing a deterministic function of the same observations cannot distinguish observationally
equivalent knowledge models.

   A vote fraction is a measured disagreement statistic, not automatically a probability that the
required action was wrong. If a reviewer is sampled at random according to the declared weights,
q is exactly disagreement against that randomized reference, conditional on the observed votes.
Its reference error relative to T remains a separate quantity and must be consistent with that
protocol.
Lemma A.10 (A reference-error check for a finite binary panel). Condition on the observed
binary votes, official action D, and reviewer weights. Draw a reviewer independently of T under
this conditioning, and use that reviewer’s vote as Tˆ︁. If q = Pr(Tˆ︁ ̸= D) and e = Pr(T ̸= D)
under this law, then
                     ϵ = Pr(Tˆ︁ ̸= T ) = q(1 − e) + (1 − q)e ≥ min(q, 1 − q).                 (40)
Thus an allowance η < min(q, 1 − q) is incompatible with this reference protocol; it cannot
support a certificate.

                                                    37

Proof. When T = D, the sampled vote is wrong with probability q; when T ̸= D, binary
actions make that probability 1 − q. The independent reviewer draw and total probability give
the equality. Its right side is a convex combination of q and 1 − q, proving the inequality.

   For example, an observed 80% opposition share makes the randomized reference’s error at
least 20%. A 3% allowance could concern a different, validated adjudication procedure, but
not that sampled-reviewer reference. If q instead estimates a population rate, a confidence
certificate substitutes a valid lower bound for that rate; it does not treat a plug-in estimate
as exact. A fitted probability model must be evaluated on held-out decisions and retain its
calibration uncertainty. These distinctions determine the label attached to a reported case-
study value.
   For example, multiplying a stipulated θ = 0.90 by a model error probability computes a point
score. Substituting an actual-knowledge floor k ≥ 0.90 into Corollary 4.1 computes an interval.
The two inputs are different, and one must not be silently substituted for the other.

What a common adjustment can add. For strata a with error rates ea and the same
justified floor κ, the lower bound La = [ea + κ − 1]+ is nondecreasing in ea . It can create
ties at zero but cannot reverse an ordering or provide new ranking information beyond the
error rate. A common positive multiplier on an incident score likewise preserves its ranking.
Qualification adds an identification interpretation; a change in ranking requires independently
justified differences in knowledge or reference assumptions across units. Such differences must
be aligned to the relevant population and conditioning set.

A.8    Match aggregation, comparison, and missing coverage
                                                                                     ∑︁
For prespecified nonnegative weights wi , the expected number of knowing errors is i si , and
                                ∑︁        ∑︁
a weighted expected fraction is i wi si / i wi . Neither equals the probability that a match
contains at least one knowing error; the latter requires a joint model of the events. Weights
should represent an independently defined audit objective, rather than be chosen after observing
a favored team’s outcomes.
   A practical output has three parts: an estimated verdict-error component with a stated
reference; a documented record of role and review process; and a knowing-error assessment
that states its knowledge assumptions. The third part may be a posterior under a specified
model, a sharp interval under weaker assumptions, or a sensitivity analysis across plausible
specifications. Conditional point scores are permissible when clearly labelled; they should be
accompanied by the assumptions and sensitivity that distinguish a model calculation from an
empirically validated estimate.
   To compare a focal case with other matches, the protocol must also match the role, decision
stage, opportunity class, reference construction, and scenario parameters. A media-based evi-
dence index and a committee-vote index are different measurements unless a calibration study
connects them to a common target. Scoring only published incidents defines a documented-
incident score; it does not establish a rate over all decision opportunities in that match.
Proposition A.11 (Aggregation with simultaneous incident bounds). For match g, let Ig be
its prespecified audit opportunities and let wgi ≥ 0, i∈Ig wgi = 1, be prespecified weights. If
                                                         ∑︁

simultaneously sgi ∈ [ℓgi , ugi ], then the weighted match score Mg = 100 i wgi sgi satisfies
                                                                         ∑︁

                                   ∑︂                              ∑︂
                       Lg := 100        wgi ℓgi ≤ Mg ≤ Ug := 100        wgi ugi .          (41)
                                   i                               i

No independence among incidents is needed. If the feasible marginal intervals are rectangular,
meaning that no additional cross-incident restrictions are imposed, both endpoints and every

                                                 38

intermediate score are attainable. A simultaneous coverage guarantee for the incident bounds
transfers to all reported match intervals on the same event.

Proof. Multiply the incident inequalities by the nonnegative weights and sum. For sharpness,
choose all lower endpoint marginal laws, then all upper endpoint laws; a product coupling is one
permissible witness when no additional joint restrictions are imposed. Mixtures of those joint
laws attain every value between the aggregate endpoints. This construction proves attainability;
it does not assume independence in the actual match. The coverage claim follows because the
aggregate inequalities hold throughout the input coverage event.
                                                                  ∑︁      ∑︁
   The expected number of knowing errors instead has bounds [ i ℓgi , i ugi ] without normal-
ization. Neither output is the probability of at least one knowing error. The latter depends
on the joint arrangement of the events; marginal evidence alone gives only bounds such as
maxi ℓgi ≤ Pr( i {Sgi = 1}) ≤ min(1, i ugi ).
              ⋃︁                    ∑︁


Proposition A.12 (Sharp minimum and maximum comparative ranks). Suppose G match
scores have simultaneously valid intervals [Lg , Ug ]. Define the descending rank with shared ranks
for ties by Rg = 1 + h̸=g 1{Mh > Mg }. Then
                    ∑︁


                   1 + #{h ̸= g : Lh > Ug } ≤ Rg ≤ 1 + #{h ̸= g : Uh > Lg }.                  (42)

If the score intervals impose no additional cross-match restrictions, the minimum and maximum
displayed ranks are each attainable. Intermediate integer ranks need not all be attainable, because
fixed ties may cause gaps.

Proof. If Lh > Ug , match h outranks g for every compatible pair of scores. If Uh ≤ Lg , it never
outranks g. This proves the bounds. Choose Mg = Ug and Mh = Lh for every other match to
attain the minimum; choose Mg = Lg and Mh = Uh to attain the maximum. Strict inequalities
in the definition correctly retain shared ranks for equal scores.

Proposition A.13 (A complete fixture frame with incomplete score coverage). Let a fixture
frame contain N matches, with scores known to lie in [0, B]. Suppose a subset A has intervals
[Lg , Ug ], while the other N − |A| matches have no score information. Then the full-frame mean
satisfies the sharp bounds
                                     N
                                                     g∈A Ug + B(N − |A|)
                                                  ∑︁
                       1 ∑︂       1 ∑︂
                             Lg ≤       Mg ≤                               ,                  (43)
                       N g∈A      N g=1                      N

under unrestricted missing scores and rectangular observed intervals. For a full-frame rank, use
[0, B] for each unobserved match in (42). A rank within A is not automatically a rank within
the complete fixture frame.

Proof. Sum the observed score intervals and the trivial intervals [0, B] for unobserved matches,
then divide by N . Choosing every unobserved score at zero or at B attains the respective mean
endpoint. The rank statement is Proposition A.12 on the full frame.

  For the latent Scandalous score, B = 100. For the evidence index with common κ, η, its
known range permits the tighter B = 100[κ−η]+ ; an average of such indices has the same upper
bound. Unpublished incidents and unscored fixtures must therefore remain missing, rather than
be assigned zero by default. Media coverage may itself depend on controversy, club, outcome,
and publication practices. Agreement with media views is an external descriptive comparison
only when the media records were not also used to construct the score or its reference.



                                                39

A.9     From a certificate to a controlled statistical test

Consider a fixed sample of n independent, identically distributed decision opportunities from
the specified audit population. This assumption is used for the following power calculation, not
asserted for the football datasets. Under the no-knowing-error null s = 0 together with the
externally justified bounds k ≥ κ and ϵ ≤ η,

                                      z ≤ p0 := min{1, 1 − κ + η}.                                (44)

The distinction between an assumed knowledge floor and a validated one remains essential:
without independent support for the calibration assumptions, a rejection concerns the conjunc-
tion of those assumptions and s = 0.

Theorem A.14 (Exact binomial test and conditional power). Let Xn = ni=1 Zi , fix 0 < α < 1,
                                                                              ∑︁

and define
            cn (p0 , α) = min {c ∈ {1, . . . , n + 1} : Pr{Bin(n, p0 ) ≥ c} ≤ α} .     (45)
Reject when Xn ≥ cn (p0 , α). Under the iid model and the joint null, the rejection probability is
at most α. At an iid alternative with reference-disagreement probability z, its exact power is

                                πn (z) = Pr{Bin(n, z) ≥ cn (p0 , α)}.                             (46)

For fixed n, power is nondecreasing in z and nonincreasing in the allowed null ceiling p0 . For
fixed 0 < p0 < 1, it converges to one when z > p0 and to zero when z < p0 . At z = p0 it is at
most α for every n.

   Thus, sufficiently many observations can detect a separation from a justified no-knowing-
error envelope. More data cannot create separation when the allowed knowledge and reference
uncertainty already accommodate the observed rate. The test is not a posterior probability of
wrongdoing and does not identify which particular decisions were knowing errors.

A.9.1    Proof and the role of independent opportunities

Proof of Theorem A.14. Under s = 0, W K = 0 almost surely, so W ≤ 1 − K. With E = 1{Tˆ︁ ̸=
T }, Z ≤ W + E ≤ 1 − K + E and hence z ≤ min(1, 1 − k + ϵ) ≤ p0 . The iid assumption implies
Xn ∼ Bin(n, z). To prove stochastic domination, take independent U1 , . . . , Un ∼ Uniform(0, 1)
and couple Bi (z) = 1{Ui ≤ z} and Bi (p0 ) = 1{Ui ≤ p0 }. For z ≤ p0 , their sums satisfy the
same inequality pointwise. Thus

                                 Pr(Xn ≥ cn ) ≤ Pr(Xn ≥ cn ) ≤ α.
                                  z                p0

Substitution of an alternative z gives (46). The same coupling proves monotonicity in z. Since
the binomial upper tail is nondecreasing in p0 , its smallest qualifying integer cutoff cn is non-
decreasing in p0 ; consequently power is nonincreasing in that ceiling at fixed z.
   For consistency with 0 < p0 < 1, the law of large numbers applied to Bin(n, p0 )/n implies
cn /n → p0 : for every fixed h > 0, its upper tail at p0 +h tends to zero, and its upper tail at p0 −h
tends to one, placing the quantile between them eventually. Applying the law of large numbers
at the alternative z proves the stated limits for z > p0 and z < p0 . At z = p0 , the finite-sample
level bound already applies. At the endpoints, p0 = 0 gives cn = 1 and πn (z) = 1 − (1 − z)n ;
p0 = 1 gives cn = n + 1 and zero power.

Proposition A.15 (A dependence-robust null envelope under conditional budgets). Let (Fi )i≥0
be an increasing filtration to which (Zi )i≥1 is adapted; in particular, σ(Z1 , . . . , Zi−1 ) ⊆ Fi−1 .


                                                  40

Suppose, under the no-knowing-error null, this history, including observed reference disagree-
ments and relevant predictable context, satisfies

                        Pr(Ki = 0 | Fi−1 ) ≤ 1 − κ,         Pr(Ei = 1 | Fi−1 ) ≤ η
                   ∑︁
for every i. Then i Zi is stochastically dominated by Bin(n, p0 ) even if the observed outcomes
are dependent. These conditional restrictions are stronger than marginal population bounds.

Proof. The pointwise argument above gives Pr(Zi = 1 | Fi−1 ) ≤ p0 . By the tower property, the
same bound holds conditional on Z1 , . . . , Zi−1 . Generate that binary process sequentially with
independent uniform innovations, setting Zi = 1{Ui ≤ qi (Z1 , . . . , Zi−1 )}, where each conditional
success probability qi ≤ p0 . This reproduces its joint distribution and gives the pathwise bound
Zi ≤ 1{Ui ≤ p0 }. Summing proves the claim.

   The weaker marginal statements do not suffice. A constructive counterexample uses n =
1000, p0 = 0.01, and the level-0.05 iid cutoff cn = 16. With probability 0.625, choose a uniformly
random subset of exactly sixteen opportunities and set Zi = Wi = 1 on that subset; otherwise
set every Zi = Wi = 0. Use a perfect reference and set Ki = 1 − Wi . Every marginal has
Pr(Ki = 1) = 0.99, and Si = 0 identically, but the iid test rejects with probability 0.625. This
is a mathematical dependence example, not a claim about observed football matches. It shows
why a large number of correlated rows cannot be treated as the same number of independent
audit units.

A.9.2    Optional monitoring under predictable bounds

Proposition A.16 (An anytime-valid construction). Let (Fi )i≥0 be an increasing filtration with
Zi measurable in Fi . Under a joint null satisfying E[Zi | Fi−1 ] ≤ bi , let bi ∈ [0, 1] and finite
λi ≥ 0 be predictable. Define
                                      n
                                     ∏︂      exp(λi Zi )
                             Mn =                              ,    M0 = 1.
                                     i=1
                                         1 − b i + bi exp(λi )


Then Mn is a nonnegative supermartingale and Pr(supn≥0 Mn ≥ 1/α) ≤ α.

Proof. Writing qi = E[Zi | Fi−1 ],

                E[exp(λi Zi ) | Fi−1 ] = 1 + qi {exp(λi ) − 1} ≤ 1 + bi {exp(λi ) − 1}.

Thus each multiplier has conditional expectation at most one. Let τ be the first threshold
crossing. For each fixed N , stopping at τ ∧ N preserves expectation at most one, while Mτ ∧N ≥
α−1 1{τ ≤ N }. Hence Pr(τ ≤ N ) ≤ α; monotone convergence of these events gives the result.
This is the standard test-supermartingale argument, included to make the optional-monitoring
assumptions explicit [42].

   Predictable bounds may be derived from history-conditional knowledge and reference budgets
via bi = min(1, 1−κi +ηi ). This construction permits repeated looks at one prespecified stream;
selecting many officials, teams, or incident subclasses requires an additional multiplicity strategy.
Neither Mn nor 1 − 1/Mn is automatically a Bayesian probability of scandal.




                                                     41

Connection back to the framework. The logical path is now complete. The observation
model defines a role-specific mistake target; reference and knowledge measurements constrain
its joint law; valid simultaneous guarantees yield SCT; and prespecified aggregation defines
what a case score and benchmark comparison mean. Exact model calculations, identified sets,
confidence certificates, and test power are different outputs of that same path. A theoreti-
cal guarantee follows from the stated constraints. Empirical fidelity requires evaluating the
measurement modules that make those constraints applicable to the decisions being audited.




                                             42

B     Benchmark provenance and evaluation protocol
This appendix specifies the new three-season public-record benchmark. Its research cut-off is 29
November 2026 in America/Chicago (30 November UTC); the completed-season population is
2023/24–2025/26. The 2026/27 Arsenal–Manchester City case and current-season official KMI
docket are separate evaluation populations. The released tables preserve the distinction between
a complete fixture universe, selected decision records, and observations about those decisions.

B.1    Population, units, and coverage

The fixture universe contains all 1,140 matches: 380 per season, 20 clubs per season, and 38
appearances per club. A decision question is one legal proposition evaluated for a specified actor
and stage. A physical event can generate several questions, and a match can contain several
events. Separate identifiers retain all three units. For example, the 2025/26 Bournemouth–
Brentford Kayode/Tavernier event generates a penalty question and a denial-of-an-obvious-
goalscoring-opportunity question. Thus that season has 66 recorded questions but 65 physical
events.
Table 8: Coverage of the historical KMI-report register. Audience and named-media records are separate
layers, with overlaps retained through explicit joins.

              Season    Fixtures   Questions    Events     Linked matches   Paired votes
              2023/24        380           32         32              27              3
              2024/25        380           61         61              58             30
              2025/26        380           66         65              63             25
              Total        1,140          159      158               148             58


   The 58 questions with both referee and VAR vote splits occur in 56 matches; three ques-
tions concern the same Everton–Nottingham Forest match. One additional question has only a
verified VAR split. A conflicting category/vote record, described below, leaves 57 clean paired
questions for analyses requiring unambiguous role attribution. Counts of questions must there-
fore not be read as counts of independent matches or independent assessments.
    Published full-season reports give 31, 18, and 25 VAR-process errors. We identify 30, 18, and
25 individually, respectively: 73 of 74 reported cases [35, 36]. The 2023/24 recovery contains all
25 reported missed interventions, four of five incorrect interventions, and one wrongly rejected
review. One incorrect intervention remains unidentified [37, 38]. Two other Everton–Forest
penalty questions supplement this register [43, 44]. The 2023/24 layer is not a complete on-
field-error census. The later season reports supply additional on-field and second-yellow errors,
but still do not enumerate every correct decision.

B.2    Source hierarchy and temporal scope

Openfootball supplies the canonical fixture data under CC0 [28]. Dates and scores were checked
against a GitHub mirror whose documentation identifies Football-Data.co.uk’s original seasonal
E0.csv files and a 25 May 2026 download [29, 45]. Direct retrieval of the original CSV bytes was
unavailable, so the cross-check is explicitly against the mirror. All 1,140 dates and scores agree.
Agreement establishes consistency between publishers, not independence of their upstream col-
lection. Referee assignments have one documentary source and are not independently verified
here.
   The older KMI judgments principally originate in Dale Johnson’s reporting. Where the
original ESPN or BBC page could not be retrieved fully, the record names the accessible credited

                                                 43

Table 9: What each source layer records. A separate source class is retained for every historical incident.

Layer                   Retrieved material                         Evidential role
Fixture publishers      Openfootball JSON; Football-Data           Match universe, dates, scores;
                        mirror CSV                                 mirror-only referee names.
Historical KMI          ESPN/BBC reporting, credited               Reported institutional judgments;
reports                 republications, RefCard compilation        selected historical coverage.
Official records        Premier League KMI explanation and         Process definitions and attributed
                        Mic’d Up transcripts                       retrospective assessments.
Public views            Publisher audience polls and named         Opinion about an identified target;
                        commentary                                 separate from institutional labels.


republication and its original source; neither is relabeled an official raw KMI release [35, 36,
46]. RefCard contributes a secondary structured compilation for 2023/24, supplemented by
contemporaneous reporting [37, 38, 47].
   The Premier League’s 2026/27 publication policy provides a broader weekly docket, including
upheld decisions [48]. Pooling that docket with the historical selected-error lists would change
the inclusion rule and manufacture a common decision denominator. Seasons and source layers
remain identified throughout the analysis.


B.3     Question coding, roles, and adjudication conflicts

The referee and VAR columns answer different questions. The former ordinarily evaluates the
original on-field call; the latter evaluates intervention or non-intervention under the applicable
remit and threshold. A final action after review is a third target. A rejected review can be
a process failure despite a correct recommendation by the VAR. Historical second-yellow and
early-whistle records also require their season-specific eligibility; a later rule change does not
retrospectively expand VAR’s remit.
    Numerical panel values are stored as correct:incorrect, totaling five when a split is available.
                 panel    incorrect /5 is a reported vote fraction for question i and role r. Its
The quantity qir       = vir
interpretation as a probability of error requires the paper’s separate measurement assumptions.
The panellists discuss clips collectively before voting [48]; five votes are not established to be
five independent trials. A categorical error label with an unpublished split remains categorical:
it is not assigned an invented 5–0 vote.
   Vote orientation is checked against the majority’s stated reasoning. For the Young handball
at 44 minutes in Everton–Forest, this gives 3:2 supporting the on-field no-penalty decision, with
VAR 5:0; the compressed phrase “split three–two” alone does not identify its direction [44].
   The correction log retains four consequential distinctions. First, the 2025/26 Manchester
United–Forest Mbeumo handball entry describes a correct VAR recommendation followed by
an incorrect referee rejection, but prints a VAR split of 1:4. Both are preserved, with a
category/vote-conflict flag; clean paired analyses exclude this row. Second, source score/date
discrepancies are resolved against the agreeing fixture publishers while preserving the source
values: Villa–Brentford 2024/25 is 3–1, Ipswich–Brighton is 16 January 2025, and City–Fulham
2023/24 is 5–1. Third, two questions about one event retain a shared event identifier. Fourth,
institutional disagreement is not removed: Webb publicly endorsed the September 2023 Havertz
penalty overturn, whereas the later reported KMI classification rejected it [32, 37]. The refer-
ence institution must therefore be specified when comparing a prediction with a verdict. This
is a disagreement about intervention: a threshold ruling alone does not identify an opposite
substantive final-action error label. The four categorical 2023/24 incorrect-intervention records
therefore leave the original-call majority unobserved where it is not separately reported.


                                                    44

B.4    Audience and named-commentary layers

The audience layer contains 290 published poll results: 153 from 128 fixtures in 2024/25 and
137 from 116 fixtures in 2025/26 [30, 31]. These are numeric polls recovered from two rolling
publisher features, not a sample of 290 independently selected league incidents. The 2025/26
historical Dutch edition retains rounds 1–35; rounds 36–38 are absent, and round 20 explicitly
has no selected polls. The English historical URL now redirects to a newer season. The Dutch
page’s displayed December 2025 date predates later included matches and cannot serve as a
poll-closing timestamp.
   For a published winning-option fraction pi , audience disagreement with the recorded final
action is pi if the options differ and 1 − pi if they agree. This normalization requires matching
the actual proposition: a penalty, a red card, a goal, or a restart. It does not infer whether VAR
was procedurally required to intervene. Respondent counts and closing times are unknown, so
percentages are not expanded into fictitious votes, binomial intervals, or claims of temporally
blinded validation. All percentage records retain source locators and fixture links; absent polls
remain absent.
   The detailed case layer contains 18 physical targets, six per completed season. For 2023/24
and 2024/25 it includes all six incidents in two specified Mic’d Up episodes [32, 33]; the six
2025/26 cases are purposively selected. This design includes supported as well as disputed
actions but is not random or season-exhaustive. Its 42 named person–target records retain
affiliation, source family, qualified wording, and publication timing. A person’s view of the
final action is distinct from their view of the intervention. Repeated reporting of one opinion
is not a new reviewer. Qualified or missing opinions are not coded as opposition; institutional
statements accepting a range of decisions retain an unlabeled binary-error field. Publication
before a reference episode establishes an ordering, not blinding to earlier acknowledgments or
appeals.


B.5    Missingness, joins, and released audit trail

 Box 6. A complete fixture frame is not a complete decision census
 Every fixture has a coverage row. No linked incident means that its public decision evidence is
 unobserved; it does not mean zero error or zero Scandalous. Even a linked match can have an
 incomplete decision denominator. Knowledge and intent remain unobserved for every historical
 register row.

   Joins use season and normalized home/away identities, followed by date and score checks;
a scoreline alone is not a match identifier. Stable question, event, and fixture IDs support
deduplication and keep each analysis’s unit explicit. Comparisons across audience, expert, and
institutional layers require an incident-level target match; sharing a fixture is insufficient. Cover-
age counts are reported before any score-based exclusion. Missing knowledge is not replaced by
professional qualification: a numerical knowing-error result still requires the stated knowledge
or ordinary-error-capacity certificate.
   The directory reproducibility/league_superset contains the fixture frame, coverage ta-
ble, combined question register, source catalog, correction flags, and frozen compact factual
inputs.




                                                 45

Four standard-library Python scripts rebuild these tables offline, in order:

python build_match_frame.py
python build_incident_records.py
python build_2324_records.py
python build_combined_records.py
   Validation checks 380 unique ordered pairings per season, club appearances, fixture joins,
unique identifiers, available five-vote totals, and SHA-256 input fingerprints. Separate manifests
distinguish the full source snapshots from the minimal redistributed inputs. Audience and case
directories contain their own extraction manifests, crosswalks, and codebooks; article prose and
original video are not redistributed.
   Openfootball’s CC0 license is included. The adapted RefCard compilation is credited as
RefCard (therefcard.com), CC BY 4.0 ; adaptations comprise normalization, joins, compact
event coding, and disclosed corrections [49]. That license does not sublicense the underlying
third-party reporting or feeds. Source URLs and attribution accompany the factual records,
without reproducing full articles or implying endorsement.




                                               46

C     Detailed benchmark comparisons and sensitivity results
This section makes the comparisons in the main text reproducible at the question and fixture
levels. All values follow from the released numeric ledgers and benchmark_analysis.py; no
knowledge label is added during this calculation.


C.1    Exact values for the 18 detailed cases

Table 10 provides dates, strict reviewer counts, and both available opinion indices. The case
names are printed in Figure 4; source IDs, targets, roles, publication dates and short paraphrases
appear in case_media/media_views.csv. The separate comparison_cases.csv records the
official reference, its speaker and whether it states a preferred decision or an acceptable range.
For C2501, Webb’s explicit verdict was recovered through an attributed report in The Standard,
with a primary episode pointer; the record does not claim a retrieved full primary transcript.

Table 10: Computed evidence indices, κ = 0.90, η = 0. “Expert” uses strict former-referee/pundit
final-action views, one per person and target; “audience” uses the published poll percentage. A dash
is missing evidence, not zero. “Range” is retained without a forced binary label. The C2301 asterisk
concerns disagreement between institutions over VAR intervention.

            Case     Match date   Strict n   Expert   Audience    Final-action reference
            C2301    2023-09-03          1      0.0           –   Supported*
            C2302    2023-08-11          1      0.0           –   Supported
            C2303    2023-08-14          3     90.0           –   Error
            C2304    2023-08-27          0        –           –   Supported
            C2305    2023-08-27          3     23.3           –   Supported
            C2306    2023-09-02          1     90.0           –   Error
            C2401    2025-02-16          0        –        11.1   Supported
            C2402    2025-01-25          2     90.0        63.3   Error
            C2403    2025-01-14          1     90.0        48.7   Supported
            C2404    2025-02-01          1      0.0        52.1   Supported
            C2405    2025-01-26          0        –        13.9   Supported
            C2406    2025-02-01          2      0.0        37.9   Supported
            C2501    2025-08-30          1     90.0        59.4   Error
            C2502    2025-09-28          0        –        51.8   Supported
            C2503    2025-11-09          1     90.0        65.9   Range
            C2504    2025-12-07          1      0.0        49.1   Supported
            C2505    2026-01-17          3     90.0        58.9   Range
            C2506    2026-05-10          3      0.0           –   Supported

   Only six determinate-reference cases have both a strict professional opinion and an audience
poll: C2402, C2403, C2404, C2406, C2501 and C2504. The 5/6 versus 3/6 agreement compar-
ison therefore uses precisely those six cases. The full expert comparison uses 12 determinate-
reference cases, while the full audience comparison uses nine. No uncertainty interval based
on independent random incidents is attached to these selected sets. Repeated commentators,
common programmes and shared footage create potential dependence.


C.2    Ablations of opinion inclusion and reference scope

The source-family sensitivity first averages strict views within each source_family and then
weights those means equally. It produces the same point indices as person weighting in all 14
scored historical cases. Most cases are unanimous; the mixed Van Dijk 2023 case has three
people in three retained source families. This invariance is a property of this small ledger and


                                                47

does not establish independence of its sources.
   Adding qualified directional professional views has two separate effects. Brooks–Cucurella
(C2403) becomes tied, and Pope–Gyokeres (C2502) becomes newly scored. The original 12
strict, determinate-reference cases consequently have 11 agreements and one abstention. The
expanded set has 13 numeric scores, one tie and 12 decided agreements. Reporting the latter
as an improvement from 11/12 to 12/12 without the change of cases would be misleading.
   Adding strict participant and manager opinions is also a different protocol. It changes the
King case from unanimous professional disagreement to a 2/3 opposition share and the Rutter
case from unanimous professional support to a tie. These opinions are preserved as evidence of
the participants’ positions, not treated as calibrated independent labels. The released compar-
ison file contains all alternative q values so that inclusion choices are inspectable.
   Acceptable-range institutional statements are never changed merely to agree with a majority
of commentators. Nor does a KMI disagreement about VAR’s intervention threshold auto-
matically reverse a final-action reference. For C2301, the official published endorsement and
reported panel objection remain a documented institutional process disagreement [32, 37]. A
separate referee, final-action, and VAR target is necessary before calculating agreement.

C.3                                       Distributions and available-fixture summaries

The public evidence indices have fixed settings and a range of [0, 90]. The audience archive
yields the descriptive results in Table 11. Unknown poll sample sizes prevent expansion of a
percentage into an invented voter count. A single fixture may contribute several publisher-
selected questions, so question means and fixture means answer different questions.
Table 11: Audience archive at the frozen snapshot. “Oppose” counts poll majorities against the final
action. Mean index weights published questions equally; it is not a mean across all league opportunities.

                                                                  Season          Polls       Fixtures    Oppose           Mean index
                                                                  2024/25           153           128              66                   38.83
                                                                  2025/26           137           116              73                   40.27


                                             A | Publisher-selected audience questions                                  B | 57 clean paired historical questions
                                1.0                                                                      1.0       Initial on-field assessment
                                            2024/25 (n=153)
                                            2025/26 (n=137)                                                        Reported VAR outcome
Empirical cumulative fraction




                                0.8                                                                      0.8


                                0.6                                                                      0.6


                                0.4                                                                      0.4


                                0.2                                                                      0.2


                                0.0                                                                      0.0
                                      0          20           40            60           80       100          0          20             40            60          80   100
                                                      Audience-question evidence index                                             Panel-question evidence index


Figure 7: Separate empirical distributions for separate protocols. Panel A contains all 153 and 137
published audience questions. Panel B contains the 57 historical questions with clean paired numeric
panel assessments. The latter is predominantly a reported-error register; it is not a representative
sample of all officiating decisions. No focal percentile is computed across these incompatible observation
protocols.

   The mean of the 244 available-poll fixture means is 39.0129, while their sum divided by all
1,140 fixtures is 8.3501. With 896 unobserved fixtures and maximum possible index 90, the

                                                                                                    48

sharp missing-score envelope is
                            9519.15 9519.15 + 896 × 90
                       [︃                             ]︃
                                   ,                   = [8.3501, 79.0870].
                             1140          1140
The observed-score sum here is 9519.15 to the displayed precision; the released computation
retains the underlying question averages. This is the application of Proposition A.13 to a
common potential measurement protocol. It does not identify the score of an unreported match.
   One audience question, SQ24_001, concerns Rogers scoring after an earlier whistle in Manch-
ester United–Villa. It is retained as the publisher’s recorded final-action question but flagged as
an unsuitable proxy for a VAR review opportunity. Removing it leaves 289 ordinary final-action
questions; its inclusion in the archive distribution is not an assertion that the goal could legally
be awarded after the whistle. The Wolves–Villa Malen question had a mistaken fixture heading
in the source; incident details and the published official episode resolve the match link. Two
other printed scorelines were corrected against both fixture datasets while retaining the source
strings. These flags are visible in the numeric release.


C.4    What the full-fixture CSV reports

benchmark_results/all_1140_fixtures.csv contains every match, source coverage counts,
available panel-role and audience indices, and the explicit knowledge-status field. Panel fixture
summaries first average questions within a physical event and then average available numeric
events; missing events are not assigned zero. The audience summary averages available pub-
lished polls within a fixture. Categorical panel records retain their categorical status when
numerical votes are absent.
   The latent Scandalous columns retain the unconstrained [0, 100] interval and an unidentified-
certificate status. A factual error judgment alone cannot supply actual knowledge; an exact
descriptive index alone cannot remove that missing input. Providing those columns distinguishes
a completed data join from a completed end-to-end empirical certificate. It also makes a future
update straightforward: new validated inputs can narrow intervals without changing the original
match frame or erasing provenance.




                                                 49

D     Targeted experiments on certification modules
These synthetic experiments isolate four measurement requirements of the Scandalous Certi-
fication Theorem. Every constructed population has s = Pr(W = 1, K = 1) = 0: all target
mistakes occur without knowledge. A positive reported score floor is therefore a false certificate.
The experiments assess coverage under specified models; they contain no football observations
or observed labels of an official’s knowledge.


D.1    Design and the meaning of 95% coverage

Write Ln (x) for the one-sided Clopper–Pearson lower bound[34] at α = 0.05: Ln (0) = 0 and
            −1
Ln (x) = FBeta(x,n−x+1) (0.05) for x > 0. Each baseline uses one stochastic bound. Its remaining
restrictions are deterministic truths of the constructed population, so 5% is the entire failure
budget. For the reported floor C = 100 [eL + κL − 1]+ , coverage here means Prdata {C ≤ Sc} =
1−Prdata {C > 0} ≥ 0.95. This is a separate repeated-sampling guarantee for each construction,
not a simultaneous 95% guarantee across all four, a posterior probability of innocence, or 95%
actual knowledge. The theoretical justification and confidence composition are in Appendix A.6;
the binomial-testing argument is in Theorem A.14.


D.2    Four compatible null populations

A: reference reliability. Set D = 0, T = W , and let E = 1{Tˆ︁ ̸= T }. Give (W, K, E) =
(1, 0, 0), (0, 1, 1), (0, 1, 0) probabilities 0.02, 0.08, 0.90, respectively. Then e = 0.02, k = 0.98,
ϵ = 0.08, and Z = W XOR E has probability z = 0.10. Observe X ∼ Bin(400, 0.10) and use
zL = L400 (X). The baseline takes eL = [zL − 0.08]+ and κL = 0.98; the ablation replaces eL
by zL . It removes only the reference-error allowance, leaving the valid confidence bound on
disagreement unchanged.

B: success without knowledge on probes. Take probe knowledge equal to target knowl-
edge. Give (W, K, A) = (0, 1, 1), (1, 0, 1), (1, 0, 0) probabilities 0.60, 0.28, 0.12, where A de-
notes a correct probe response. Thus e = 0.40, k = 0.60, p = Pr(A = 1) = 0.88, and
g = Pr(A = 1 | K = 0) = 0.70. For X ∼ Bin(400, 0.88), let pL = L400 (X) and fix eL = 0.40.
The baseline uses κL = [(pL − 0.70)/0.30]+ ; the ablation uses κL = pL . It incorrectly assumes
that a correct answer requires knowledge, although the probe-success bound remains valid.

C: probe-to-target transport. Give (Kprobe , Ktarget , W ) = (1, 1, 0), (1, 0, 1), (0, 0, 1) prob-
abilities 0.80, 0.18, 0.02. Knowledgeable probe responses are correct; unknowing responses are
correct with probability 0.50. Hence kprobe = 0.98, ktarget = 0.80, e = 0.20, p = 0.99, g = 0.50,
and the transport gap is ∆ = 0.18. For X ∼ Bin(400, 0.99), set pL = L400 (X) and eL = 0.20.
Compare the baseline κL = [2pL − 1 − 0.18]+ with the ablation κL = [2pL − 1]+ . Only the
transport allowance changes.

D: independent audit units. Draw 20 independent units Wj ∼ Bernoulli(0.05), set Kj =
1 − Wj , and use a perfect reference. Repeat each unit ten times, creating 200 records with only
20 independent outcomes. With Y = j Wj ∼ Bin(20, 0.05) and known κL = 0.95, the baseline
                                       ∑︁

uses eL = L20 (Y ); the ablation uses eL = L200 (10Y ). The target population and recorded
outcomes are identical; only the assumed sampling unit changes.




                                                 50

D.3     Exact results and reproducibility

Table 12: First independent-unit count giving a strictly positive floor, and its exact-model probability.
B and C ablated probabilities round to 100% but are strictly smaller. All true Scandalous scores are
zero.

                                            First positive count   False certificate (%)
                 Module                     Baseline     Ablated   Baseline      Ablated
                 A: reference reliability        51          14    4.364443    99.999976
                 B: probe success               363         257    4.932801        ≈ 100
                 C: transport                   400         371    1.795055        ≈ 100
                 D: audit units                   4           2    1.590153    26.416048

   All baseline false-certificate probabilities are at most 5%. Discreteness explains why C and D
are especially conservative. For B and C the ablated probabilities are 1−2.73855205×10−35 and
1 − 3.92943878 × 10−17 . Expected floors, in score points, are respectively 0.025802, 0.093734,
0.009114, 0.043688 under the baselines and 5.643643, 24.998081, 15.495359, 0.863363 under the
ablations. They diagnose the magnitude of false certification, not a new estimator of the true
score.
   The released script run_exact_stress.py enumerates all counts, producing 2,448 count–
variant rows; it uses(︁ no Monte Carlo sampling. For rational p = a/b, binomial masses have
integer numerators nx ax (b − a)n−x and common denominator bn . The strict positive event is
                        )︁

decided by exact tail inversion, Ln (x) > t ⇐⇒ Prt {Bin(n, t) ≥ x} < 0.05. Thus event proba-
bilities are exact rational sums; beta quantiles and expected floor values use double precision.
An independent survival-function calculation agrees within 3.34 × 10−16 , and the released check
verifies that each joint law sums to one with s = 0. The CSV and JSON outputs preserve pa-
rameters, thresholds, exact probability fractions, software versions, and the distinction between
exact enumeration and numerical quantiles.
   The ablations deliberately invalidate one premise of certification. Their large changes estab-
lish the consequence of that particular failure in these constructed populations, not its prevalence
in football. Establishing the corresponding premises for live decisions remains a measurement
task.


E     Evaluation protocols and data construction
This appendix supplies the data construction, scoring, resampling and panel-enumeration pro-
tocols used in Section 6. All analyses use downloaded public files and fixed source snapshots
retrieved on 29 November 2026 in America/Chicago time (30 November UTC). The three pri-
mary sources have different selection mechanisms and targets; their observations are not pooled
into one error rate.


E.1    Elite-referee clip judgments

The experiment of Spitz et al. [9] provides 5,280 scheduled ratings: 88 elite referees each eval-
uated 60 tackle clips, with 30 presented in real time and 30 in slow motion. Presentation
assignments were counterbalanced. The reference was formed by experienced observers with
adjudication of disagreements. They could replay clips and knew the original match decisions.
Thus the reference is a distinct human standard, not a physically verified truth label.
    We use the public OSF data. The canonical clip identifier is obtained with the authors’


                                                    51

join on clip_set, clip_nr, and the reference label. Participant number is unique only within
country, so reviewer identity combines country and participant number. The resulting panel
has exactly one scheduled response per person–clip combination. Eight verdicts are missing,
leaving 5,272 ratings. The analysis categories are no card (NC), yellow card (YC), and red card
(RC); the 60 references comprise 6 NC, 36 YC, and 18 RC.

Held-out-target-rating score. For each valid response Dij = Yij , let ni be the number of
valid ratings on clip i, and let all reviewer sums range over valid responses only. Remove that
response from the panel and calculate
                                    ni,Dij − 1
                         qij = 1 −             ,   Wijref = 1{Dij ̸= Tiref }.
                                      ni − 1
This is the count-based implementation of (18); ni,Dij is the number of valid responses choosing
the target action. Both the disagreement score and the panel-size calculations pool real-time
and slow-motion ratings. Their panels therefore mix presentation conditions; they are not
condition-matched reviews. The reference label is used to evaluate qij , not to construct it.
The clip-mapping join uses a reference field only as an identification key. This is a laboratory
analogue of auditing a target decision, because the released ratings do not include a categorical
actual match ruling.

Discrimination, calibration, and review budgets. We report AUC and the Brier score
N −1 ij (qij − Wijref )2 [7]. Reliability displays compare mean scores with observed reference
     ∑︁

disagreement in five fixed bins of width 0.2. For audit budgets, ratings are ordered by decreasing
q. If a budget cuts through a tied score group, we include the same fractional share of that
group’s positives and negatives. This is the expected result of random tie-breaking, not a claim
to identify which tied records would be selected. We report precision, recall, and lift relative to
the dataset’s reference-disagreement prevalence.
    The raw score has no fitted parameters. As a limited extension of the initial descriptive
pilot, we fit a two-parameter logistic recalibration on the other 59 clips and predict the held-
out clip. All target ratings from a clip are excluded from that calibration fit. A training-
fold prevalence provides a cross-fitted constant comparator. The specification is fixed before
calculating this extension, but the overall study is exploratory and was not preregistered. This
analysis tests calibration transfer across observed clips while retaining the same reviewer pool;
it is not external validation on a new competition.
   For the original raw-score AUC, we use 4,000 bootstrap resamples of complete clips. This
retains within-clip dependence and conditions on the observed reviewer pool. It does not account
for every source of uncertainty, notably the sampling of new reviewers, the reference’s fallibility,
or the selected-clip design. Fold-specific constants can exhibit an artificial pooled AUC because
training prevalence is mechanically related to held-out prevalence; Brier score is the useful
comparator for that baseline.

Panel-size fidelity. For each clip, let ni = (ni,N C , ni,Y C , ni,RC ). A random size-m panel
drawn without replacement has category counts v with
                                                 ∏︁ (︁nic )︁
                                                   c
                                                   (︁niv)︁c ,
                                                                ∑︂
                              Pr(v | ni , m) =                       vc = m.                         (47)
                                                       m        c
We enumerate this distribution exactly. A unique plurality produces a verdict; ties abstain.
With Vim denoting that verdict and ⊥ an abstention, define
                 I                                    I
              1 ∑︂                                 1 ∑︂                                    Fref (m)
 Fref (m) =         Pr(Vim = Tiref ),   C(m) =           Pr(Vim ̸= ⊥),    Fdecided (m) =            . (48)
              I i=1                                I i=1                                    C(m)

                                                       52

The conditional quantity is defined when C(m) > 0. We report reference matches per clip,
coverage, and conditional agreement among decided panels separately. Averaging is equally
weighted across clips. These are finite-population calculations from observed votes, not new
experimental panels or an independence model for football fans.


E.2    Paired international match decisions

The study of Spitz et al. [10] reports 9,732 checks in 2,195 matches across 13 national associations
during 2017 through mid-2018. It excludes 638 non-unanimous reference cases from correctness
calculations. We analyze Sheet3 of the public OSF workbook: 9,094 complete unique cases,
2,118 represented match IDs, and 251 numeric referee IDs. The fields INITIAL and FINAL
encode agreement with the committee reference, not the substantive action categories. No
direct knowledge or incentive variable is present.
   We reproduce the paired transition counts and event-weighted rates. For uncertainty under
a cluster-sampling model, 50,000 whole-match bootstrap draws preserve each initial/final pair
and recompute pooled ratios. A whole-referee resampling provides a sensitivity analysis. These
intervals describe sampling variation under the resampling assumptions, not selection bias or
error in committee judgments. The paired comparison is not a randomized causal estimate of
VAR’s total effect.


E.3    Official Premier League KMI reports

We extract all published decision rows from the full PDFs for rounds 1–10 of 2026/27 [14, 50–
59]. The dataset contains 296 decision-assessment rows from 94 represented matches. A single
physical incident can create multiple questions. There are 222 referee, 73 assistant-referee,
and one fourth-official rows. The article’s cumulative referee total of 223 incorporates that
fourth-official question.
   The PDFs explicitly label vote columns as correct/incorrect. We use those columns rather
than infer order from article prose. All 296 on-field pairs sum to five; all 291 present VAR
vote pairs also sum to five. Seven rows are VAR-inapplicable, including two with numerical
placeholders; those placeholders are excluded from applicable comparisons. Row counts were
independently reconciled against extracted text.
   The panel collectively discusses incidents before voting, and the list of incidents is selected
under the official KMI process [14]. We therefore use vote fractions descriptively, without
treating votes as independent accuracy trials. The reported overturn indicator is an outcome
change, not a complete record of reviews. The VAR outcome column can describe the overall
review result, so it is not automatically the correctness of a recommendation by an individual
VAR. We do not derive final substantive correctness from those fields alone.


E.4    Dated public-verdict case study

The Arsenal–Manchester City case uses a separate documentary snapshot through 29 November
2026, 19:35 CST (30 November, 01:35 UTC). The unit is one attributable person–proposition
pair, with repeated statements deduplicated and qualified or unclear positions retained. Named
individuals, match participants, official target decisions and one collective analyst remain dis-
tinct. This sample is not pooled with the referee experiment or used to estimate reviewer
accuracy. Section 3 applies the model; Appendix H supplies the event map, coding and obser-
vation limits. The conditional case calculations specify their assumptions separately from the
retrieved positions.



                                                53

E.5                                Additional sources and reproducibility

The author-linked SoccerNet-XFoul archive [60] provides actual free-text referee assessments.
The downloaded release contains 20,516 question–answer records across 3,621 action paths,
differing from the larger publication headline. It lacks stable reviewer identifiers and a separate
correctness reference, so it is catalogued rather than used for probability calibration. The
monitor-process dataset of Walker et al. [61] retains 233 overturns and 12 maintains, but does
not adjudicate correctness. FIFA’s 2018 summary supplies aggregate performance figures rather
than an incident-level knowledge label [62].
   The source manifests record URLs, file hashes, field mappings, and exclusions. The code pack-
age separates retrieval from statistical analysis and includes the precomputed figures required
for compilation. Details of missing values, scope discrepancies, and independent numerical
checks appear in Appendix G.


F                              Empirical diagnostics and secondary comparisons
This appendix retains the detailed audit yields, paired outcomes, official feedback, calibration,
panel-size and viewing-condition results underlying Section 7. All figures and estimates reuse
the audited saved results; the display revision does not refit models, resample observations, or
add data.

                                    A Audit capture                                                 B Panel agreement                                             C VAR process
                                        ↑ Higher is better                                            ↑ Higher is better                                              ↓ Lower is better
                              35                                                              100                                                            10
 Disagreements captured (%)




                                                   24.8%                                                                                                             7.895%
                                                                    Reference agreement (%)




                                                                                                                                  Reference error rate (%)


                              30
                                                                                               80               75.0%                                         8
                              25
                                                                                                      61.8%
                              20                                                               60                                                             6

                              15                                                               40                                                             4
                                        10.0%
                              10                                                                                                                                                1.671%
                                                                                               20                                                             2
                               5

                               0                                                                0                                                             0
                                       Random      Ranked                                            One rater Full panel                                             Initial    Final



                                   5,272 target ratings; 60 clips                                 60 clips; equal clip weights                                      9,094 match decisions
                                     Same 10% audit budget                                     Ties count as no reference match                                   2,118 represented matches


Figure 8: Retained empirical overview, with distinct populations and axes: audit capture in the referee
experiment; finite-pool panel agreement; and initial/final reference error in the VAR cohort. These
measure observable verdict and process components, not latent knowledge.



F.1                                Audit-budget curves and uncertainty

Of 5,272 valid target ratings, 2,016 disagree with the separate study reference and 3,256 agree,
giving a reference-disagreement prevalence of 38.24%. Excluding the target rating from its own
crowd score, raw disagreement achieves AUC 0.8322, with a 95% whole-clip bootstrap interval
of 0.7330–0.9216. Its Brier score is 0.16185, compared with 0.23617 for the best constant in the
same evaluation sample. The latter is a descriptive baseline, not an independently estimated
prospective prediction.

                                                                                                          54

                                             A Capture at each audit budget                                                             B Precision at each audit budget
                                      100%                                                                                       100%




                                                                                          Disagreement among audited ratings ↑
 Reference disagreements captured ↑



                                                                                                                                            94.7%
                                      80%                                                                                        80%
                                                                                                                                                79.4%

                                      60%                                                                                        60%

                                                    41.5%
                                      40%                                                                                        40%

                                                24.8%

                                      20%         95% clip interval                                                              20%
                                                  Ranked by crowd disagreement
                                                  Random audit (expectation)
                                       0%                                                                                         0%
                                         0%      20%    40%     60%     80%        100%                                             0%      20%     40%     60%     80%        100%
                                              Fraction of target ratings audited                                                          Fraction of target ratings audited


Figure 9: Audit utility of the raw crowd score. Left: the share of all reference disagreements captured
at each audit budget. Right: the proportion of audited target ratings that disagree with the reference.
Higher values are favorable on both vertical axes; the horizontal axis is a resource budget. The random-
audit curves are expectations. Shading gives the saved pointwise 95% whole-clip bootstrap intervals,
not simultaneous bands. Fractional boundary ties make the curve deterministic without using reference
labels to break ties. The units are experimental ratings, not independent match incidents or intentional
offenses.


   At a 10% audit budget, the highest-scoring ratings have 94.69% precision against the reference
and contain 24.76% of all reference-disagreeing ratings: a lift of 2.476 over random selection.
At a 20% budget, precision is 79.42%, capture is 41.54%, and lift is 2.077. Figure 9 retains the
complete budget curves. When a budget intersects a tied score, every member of the boundary
tie receives the same fractional inclusion weight; this is the expected yield of label-blind random
tie-breaking, rather than favorable selection within a tie.
   The whole-clip interval for top-10% capture is 19.97–29.49%, and that for precision is 83.89–
100%. The corresponding top-20% intervals are 32.60–53.32% and 69.22–91.09%. These inter-
vals condition on the observed reviewer pool and selected clips. They support prioritization
within this dataset, without estimating the yield of a representative match-investigation pro-
gram.


F.2                                     Paired VAR outcomes and cluster sensitivity

The international VAR cohort reproduces 141 incorrect-to-incorrect, 577 incorrect-to-correct,
11 correct-to-incorrect, and 8,365 correct-to-correct pairs. Initial reference error is 718/9094 =
7.8953%, and final reference error is 152/9094 = 1.6714%. The paired reduction is 6.2239
percentage points, with a whole-match bootstrap interval of 5.6911–6.7701 points. A whole-
referee sensitivity interval is 5.6887–6.7992 points.
   Of the 718 initial errors, 577 (80.36%) are corrected. Of 8,376 initially correct decisions, 11
(0.1313%) become incorrect. A single initial-error total therefore conceals both correction and
the distinction between persistent and introduced final errors. These are outcome transitions
relative to the study’s human reference. Attributing a knowing error to a particular official
requires the role, required action, and process evidence in the framework; the transitions alone
do not supply them.


                                                                                      55

 A Paired decision transitions                                   B Errors relative to the reference

                    Final wrong      Final correct
                     (n = 152)       (n = 8,942)                                                 7.895%


                     Persistent       Corrected        Initial
   Initial wrong
      (n = 718)       141               577
                    1.55% of all     6.34% of all

                                                                     1.671%
                    Introduced     Remained correct
  Initial correct                                       Final
    (n = 8,376)        11             8,365
                    0.12% of all     91.98% of all                                           Match clusters
                                                                                             Referee clusters

                                                                 0      2        4       6          8           10
                                                                         Reference error rate (%) ↓


Figure 10: Paired decisions before and after the VAR process. Left: complete transition counts, with
each percentage using all 9,094 retained decisions. Right: initial and final reference-error rates; lower
is better. The two intervals reuse the saved 95% percentile results from 50,000 whole-match draws
and 50,000 whole-referee sensitivity draws. The original study excluded disputed reference judgments.
These descriptive transitions are not randomized causal effects, measures of individual responsibility, or
knowledge labels.


F.3     Official process feedback and vote strength

Fifty of the 296 official KMI decision-assessment rows are opposed by the panel majority on
field. Three are VAR-inapplicable, leaving 47. Of these, 29 have an overturn and a supported
VAR outcome, one has an overturn and an opposed VAR outcome, 12 have no overturn and a
supported VAR outcome, and five have no overturn and an opposed VAR outcome.
   The 12 no-overturn/supported-VAR rows show why an audit must distinguish the original
call from the review duty. In the round-1 Brighton–Aston Villa question at 78:53, four panel
members oppose the initial no-penalty decision, while three support non-intervention [50]. In
the round-10 Arsenal–Hull question at 41:02, the narrative supports the review recommendation
but opposes the final outcome; the recorded overturn indicator is N [59]. A review can therefore
occur without an outcome change, and an assessment of the VAR outcome need not isolate the
recommendation’s correctness.
   Reported overturns are more frequent among unanimously opposed initial decisions: 23 of
28, compared with 4 of 10 at three opposing votes and 3 of 9 at four. In the referee-only
subset the corresponding fractions are 9/13, 4/10, and 2/8. This association is descriptive
and depends partly on role composition, incident type, and possible hindsight. It is not a
calibration experiment for panel truth and does not convert panel agreement into measured
official knowledge.


F.4     Discrimination and raw-score reliability

Figure 12 separates ranking performance from probability reliability. Observed reference dis-
agreement increases from 7.1% in the lowest raw-score bin to 93.1% in the highest, but proximity
to the reliability diagonal is a different property from high AUC. Table 13 preserves the exact
bin counts and rounded means.


                                                      56

                                   (a) Same initial-error pool                                                           (b) Consensus and outcome change

                                                                                                                                 All official roles




                                                                                  Reported overturn fraction
                                                                                                                   100%          Referee role only

                        Overturn          29                 1                                                      80%
                                                                                                                                                             23/28

                                                                                                                                                                  9/13

                                                                                                                    60%
                                                                                                                             4/10 4/10
                                                                                                                    40%                       3/9
   No overturn                            12                 5                                                      20%
                                                                                                                                                      2/8



                                                                                                                     0%
                                     Supported      Opposed                                                                   3 of 5      4 of 5        5 of 5
                                 Panel assessment of VAR outcome                                                                Votes against initial ruling


Figure 11: Separate on-field and VAR outcome judgments among 47 applicable questions judged
initially wrong by panel majority. Twelve supported non-overturns illustrate why an on-field error does
not imply a VAR error. The right panel retains the descriptive overturn fractions by vote strength;
review occurrence and outcome change are different process variables.

                                          A Discrimination                                                                     B Raw-score reliability
                        1.0                                                                                        1.0
                                                                                                                               Perfect-calibration benchmark
                                                                                 Observed reference disagreement




                                                                                                                               Raw score; 95% clip intervals
                        0.8                                                                                        0.8
 True-positive rate ↑




                        0.6                                                                                        0.6



                        0.4                                                                                        0.4



                        0.2                                                                                        0.2
                                                                AUC 0.832
                                            95% clip interval 0.733–0.922

                        0.0                                                                                        0.0
                           0.0      0.2       0.4      0.6        0.8      1.0                                        0.0      0.2        0.4          0.6      0.8      1.0
                                          False-positive rate ↓                                                              Mean other-rater disagreement


Figure 12: Discrimination and reliability of the crowd component on 5,272 experimental target ratings.
Each target is excluded from the votes used to score it and evaluated against the distinct study reference.
On the ROC axes, a higher true-positive rate and a lower false-positive rate are favorable; on the
reliability plot, closeness to the diagonal is favorable. The AUC interval and pointwise reliability bars
resample whole clips, conditional on the same reviewer pool. Neither reference agreement nor calibration
establishes objective truth or actual knowledge.

Table 13: Raw-score reliability in fixed bins. The final two columns are compared for calibration, so
neither has an independent higher-is-better interpretation.

                                   Other-rater disagreement        Ratings        Mean score                                   Reference disagreement
                                   0–20%                                1,064                                        13.4%                               7.1%
                                   20–40%                               1,594                                        30.2%                              22.5%
                                   40–60%                               1,260                                        48.6%                              40.6%
                                   60–80%                                 949                                        68.8%                              72.9%
                                   80–100%                                405                                        89.5%                              93.1%


                                                                                57

Table 14: Calibration extension. Arrows indicate the favorable direction; bold marks the best observed
value among comparable entries in each column, without asserting superiority under sampling uncer-
tainty. LOCO denotes leave one complete clip out.

                   Score                                         Brier loss ↓                    Pooled AUC ↑
                   Raw crowd disagreement                              0.16185                       0.83221
                   Best constant in the same sample                    0.23617                        0.50000
                   LOCO training-prevalence constant                   0.23755                             —
                   LOCO sigmoid                                       0.16021                         0.81673
The same-sample constant is a descriptive optimum on these outcomes. The LOCO constant is assessed by
Brier loss: its varying training prevalences make its pooled AUC a fold-composition artifact, so that AUC is not
interpreted as predictive skill.

                                     A Probability loss                                            B Ranking performance

                                                                                             0.9
 Same-sample constant                                          0.23617
                                                                                                      0.832
                                                                                                                   0.817

                                                                                             0.8




                                                                              Pooled AUC ↑
         LOCO constant                                         0.23755

                                                                                             0.7

      Raw disagreement                               0.16185
                                                                                             0.6



          LOCO sigmoid                              0.16021
                                                                                             0.5


                       0.00   0.05    0.10    0.15     0.20    0.25    0.30                         Raw score   LOCO sigmoid
                                          Brier loss ↓


Figure 13: Calibration has a loss–ranking tradeoff. The held-out-clip sigmoid reduces Brier loss only
slightly and lowers pooled AUC. The two constant comparators are displayed for probability loss. Arrows
mark the favorable direction; bold point labels mark the numerical best within each displayed metric.
Raw disagreement remains the audit-ranking rule and was not replaced after inspecting these results.


F.5     Leave-one-clip-out calibration

For held-out clip i, the two-parameter sigmoid fitted on the other 59 clips is
                                                                1
                                     pˆ︁−i (q) =                                             .                             (49)
                                                   1 + exp{−(a      b−i q)}
                                                             ˆ︁−i + ˆ︁

The specification has no feature selection or tuning. Table 14 shows its small Brier reduction
and lower pooled AUC. Every fitted slope is positive, between 6.479 and 7.672, so within-clip
rankings are preserved. Pooled rankings can still change because different calibrators shift scores
across clips; one common strictly increasing transformation would preserve AUC.
   The Brier reduction is 0.00163, approximately 1.01% of the raw loss. The saved clip-bootstrap
interval for that reduction is −0.01514 to 0.01683. Those replicates resample already fitted
cross-validation scores without refitting the models. The interval therefore measures conditional
variability of the observed losses, omitting additional training uncertainty; it is not a general
test of a superior calibration procedure.




                                                         58

                               A Agreement with the reference                                                   B Abstention from plurality ties

                         80%
                                                                                                          40%
                         75%




                                                                            Probability of abstention ↓
 Reference agreement ↑




                         70%
                                                                                                          30%
                         65%

                         60%
                                                                                                          20%
                         55%

                         50%
                                                                                                          10%
                                            Per clip (ties are no match)
                         45%                Conditional on a decision
                                            One random rater
                         40%                                                                              0%
                               1   2   3    5      9   15       31    61                                        1   2   3    5     9    15       31   61
                                       Panel size (log scale)                                                           Panel size (log scale)


Figure 14: Panel agreement and decision coverage answer different questions. Left: reference agreement
per clip, counting ties as no match, and agreement conditional on a decision; higher is favorable for
each stated denominator. Right: abstention caused by plurality ties; lower means greater coverage.
Probabilities are exact draws from the observed vote pools, with equal clip weighting. Panel composition,
reference error, and the selected-clip design remain fixed.


F.6                        Panel size, coverage, and shared disagreement

The complete panel matches the reference as a unique plurality on 45 of 60 clips (75.0%), com-
pared with 61.77% for a randomly selected valid individual rating under equal-clip weighting.
The paired gain is 13.23 percentage points, with a saved 95% whole-clip interval of 5.62–20.78
points, conditional on the same reviewer pool. Weighting individual ratings instead yields
61.76% agreement. Fourteen clips have a different unique plurality and one is tied; among the
59 decided clips, agreement is 76.27%.
   Exact finite-pool calculations give reference-match probabilities of 67.14%, 70.52%, and
74.12% for panel sizes 5, 9, and 31 when ties abstain. The resulting coverage tradeoff is mate-
rial: a two-reviewer panel decides only 57.29% of clips, even though agreement conditional on
a decision is 73.25%. Thus unconditional agreement and agreement among decided cases must
be reported separately. Figure 14 in the appendix displays both quantities and the abstention
rate.
   Figure 14 uses exact multivariate-hypergeometric calculations: each panel is drawn without
replacement from a clip’s observed votes, and results are averaged equally over clips. Ties
abstain. These are finite-pool summaries of the sampled elite referees, not predictions for an
unselected household or fan audience. The drop in unconditional reference agreement from
panel size one to two is explained by tie abstention, not a claim that extra information worsens
an individual’s judgment.
   In the consensus stress case, clip 38 receives 76 yellow-card, 11 red-card, and one no-card
vote, while the reference is red. Its 86.36% yellow-card consensus demonstrates that agreement
need not imply agreement with the reference, and does not prove the reference correct. Viewing
conditions also alter responses: among yellow-card-reference trials, 171 of 1,580 valid real-time
ratings are red (10.82%), compared with 311 of 1,583 slow-motion ratings (19.65%). These
pooled descriptive fractions retain their original valid-rating denominators.




                                                                           59

                                 (a) Clip 38: reference is red                                                      (b) Viewing speed and red verdicts




                                                                         Red verdict on yellow-reference clips
                                  76/88 favor yellow                                                             25.0%
                                                  76
 Number of referee votes



                           80
                                                                                                                                           19.6%
                                                                                                                 20.0%
                           60
                                                                                                                 15.0%
                                                                                                                         10.8%
                           40
                                                                                                                 10.0%

                           20                                                                                     5.0%
                                                              11
                                     1                                                                                   171/1580          311/1583
                            0                                                                                     0.0%
                                  No card       Yellow        Red                                                        Real time       Slow motion

Figure 15: Two limits to treating crowd consensus as certainty. Left: a strong plurality disagrees with
the human reference on clip 38. Right: red-card responses differ by presentation speed among yellow-
reference trials in the original counterbalanced experiment. Counts are valid ratings; the right panel is a
descriptive comparison, not an independently sampled match population. Neither panel measures actual
knowledge at the time of a real officiating decision.

Table 15: Exact power in a synthetic iid design with p0 = 0.01 and nominal level 5%. Percentages are
rejection probabilities, not estimated probabilities of intentional misconduct.

                                         n   Critical count   Null rejection                                      z = 1.5%    z = 2%     z = 3%
                                    500                  10          3.11%                                          22.23%     54.33%     93.31%
                                   1000                  16          4.79%                                          43.19%     84.61%     99.83%
                                   2000                  29          3.36%                                          59.80%     97.18%   > 99.99%
                                   5000                  63          4.16%                                          93.03%   > 99.99%   > 99.99%


F.7                             Conditional power and assumption sensitivity

F.7.1                            Synthetic design calculation

Figure 16 evaluates (46) exactly; there is no Monte Carlo error. The parameters κ = 0.99 and
η = 0 are hypothetical, giving p0 = 0.01 at nominal level α = 0.05. The alternative reference-
disagreement probabilities are 0.015, 0.020, and 0.030. One synthetic family realizing these
alternatives sets Pr(W = 1, K = 0) = 0.01, Pr(W = 1, K = 1) = z − 0.01, and uses a perfect
reference. This construction demonstrates logical feasibility; it supplies no evidence that real
officials or panels satisfy those parameters.
   At n = 1000, sixteen reference disagreements suffice for rejection in this specified design, and
power at z = 2% is 84.61%. This is a conditional detection-power statement, not an empirical
validation of intent. Match-level clustering, repeated reviewers, selected KMI inclusion, uncer-
tain qualification transport, and estimated reference accuracy require their own sampling and
calibration analysis before these sample sizes are used operationally.

F.7.2                            How strong must the knowledge and reference guarantees be?

The final reference-disagreement rate in the international study is 152/9094 = 0.0167143.
Figure 17 uses the rounded value z = 0.016714 only as a numerical anchor for the bound
[z − η + κ − 1]+ . It is not a knowing-error estimate for that study: its released outcome records

                                                                                  60

                                                  SYNTHETIC EXACT POWER | one-sided binomial test, nominal level 5%


                                                  A Different synthetic alternatives                    B Calibration changes the null
                                                  Knowledge floor 99%; error budget 0%                  Fixed z = 2%; knowledge floor 99%
                                           100%
 Probability of rejecting the joint null




                                           80%


                                           60%


                                           40%                                                                                         Allowed η = 0.00%
                                                                                                                                       Allowed η = 0.25%
                                                                                                                                       Allowed η = 0.50%
                                           20%                                  Alternative z = 1.5%                                   Allowed η = 1.00%
                                                                                Alternative z = 2.0%
                                                                                Alternative z = 3.0%
                                            0%
                                                     102                 103                 104           102                 103                104
                                                       Independent opportunities, n (log scale)              Independent opportunities, n (log scale)


Figure 16: Synthetic conditional power. Left: different iid reference-disagreement alternatives
under a 1% null ceiling. Right: holding z = 2% fixed, increasing the allowed reference-error budget
broadens the null; this panel does not inject simulated label errors. At η = 1% and κ = 99%, p0 = z = 2%,
so rejection remains at most 5% regardless of sample size. Sawtooth features arise because the integer
critical count changes discretely: exact power need not be monotone in n. The dashed horizontal line
marks 80% power.


do not establish the required role-specific attribution, actual knowledge, or reference-error bud-
get.
   For this fixed illustrative rate and a perfect reference, a floor of κ = 0.99 gives a lower bound
of 0.006714, or 0.6714 percentage points. Allowing a reference-error budget of η = 0.005 reduces
the bound to 0.001714, or 0.1714 points; allowing η = 0.01 reduces it to zero. Equivalently,
positivity requires κ > 1 − z + η. If κ is only a required standard, the same numbers bound the
sum of knowing error and qualification shortfall, not knowing error alone. Sampling uncertainty
would further replace the observed rate with an appropriate lower confidence bound.




                                                                                                   61

                                                     ASSUMPTION SENSITIVITY | fixed reference disagreement z = 1.6714%
                                                     Lower bound max(0, z − η + κ − 1); no sampling uncertainty included
                                              2.00
                                                                                                                                       1.6




                                                                                                                                             Knowing-error lower bound (percentage points)
                                              1.75
                                                                                                                                       1.4
       Allowed reference-label error, η (%)




                                                          Zero lower bound
                                              1.50
                                                                                                                                       1.2

                                              1.25
                                                                                                                                       1.0

                                              1.00
                                                                                                                                       0.8

                                              0.75                                                                                     0.6

                                              0.50                                                                                     0.4
                                                                                                   Positive only under
                                              0.25                                                 strong calibration assumptions      0.2


                                              0.00                                                                                     0.0
                                                 97.5            98.0           98.5            99.0           99.5            100.0
                                                                     Assumed actual-knowledge lower bound, κ (%)


Figure 17: Assumption sensitivity, not an intent estimate. For the illustrative fixed reference-
disagreement rate z = 0.016714, the surface shows [z − η + κ − 1]+ . The orange boundary is η = z+κ−1.
A positive value requires a knowledge floor above 98.3286% even at η = 0; each additional percentage
point of allowed reference error raises that threshold by one percentage point. The plot treats z as fixed
and includes no sampling uncertainty. Neither κ nor η is estimated from the football datasets.




                                                                                          62

G     Data audit and reproducibility details
G.1    Source normalization

For the clip experiment, the reference map has 120 set/number combinations but only 60 canon-
ical clips. Joining only on a raw clip number or treating each set/number pair as a different
event would produce incorrect panel sizes. The verified join produces 5,280 distinct person–
clip combinations. NC combines the original no-foul and foul-without-card reference categories.
Missing responses are excluded from valid-rating scores; reproduction of the original authors’
assigned-trial denominator is retained separately in the code.
   The international workbook has multiple sheets. The primary Sheet3 contains exactly 9,094
complete rows and reproduces the published correctness counts. Sheet2 is a long-form rep-
resentation of the same paired observations. Sheet1 contains 9,384 nonempty records and
293 entirely blank formatted rows. Its additional 290 observations are labeled FIFA (236),
Brazil (21), Qatar (16), CONMEBOL (9), and Turkey (8). These are outside the published
13-association scope and are not the 638 disputed cases excluded from correctness analysis.
They are not pooled into the primary analysis. One numeric referee identifier has capitalization
variants in the name string; clustering uses identifiers.
   For KMI reports, the extracted question counts by round are 29, 27, 28, 29, 27, 27, 27,
30, 40, and 32, totaling 296. Eleven match/time groups contain more than one question.
Seven records are marked VAR-inapplicable; two nevertheless have numerical vote placeholders.
The extraction retains source values, normalizes time separately, flags spelling or applicability
anomalies, and retains page and table-row provenance. A documented review without overturn
is flagged as positive evidence, without claiming that all reviews have been comprehensively
identified.


G.2    Independent computational verification

The paired VAR counts were checked against the original workbook, with source hashes un-
changed. The crowd AUC was recomputed after expanding all 5,272 valid ratings using the
average-rank identity, independently of the grouped weighted calculation. Brier scores and the
five-reviewer hypergeometric calculation were independently reproduced. Exact theory calcula-
tions are accompanied by scripts and diagnostic assertions. These checks verify the calculations
conditional on the source data; they do not establish that the references are objective truth.


G.3    Reproduction

The Overleaf project compiles from main.tex with pdfLaTeX and BibTeX using the supplied
figures. No network access, shell escape, Python execution, or raw-data download is required to
compile the manuscript. The reproducibility directory separately contains retrieval instruc-
tions, code, data dictionaries, and derived results. Original research inputs are fetched from
their public sources and verified against recorded hashes. The manuscript’s main figures are
vector PDF files, with PNG previews included in the reproduction outputs.
   The primary statistical scripts record deterministic seeds. The original crowd intervals use
4,000 whole-clip bootstrap draws with seed 20261129. The VAR analysis uses 50,000 cluster
draws with seed 20261130. Binomial power curves are analytical rather than Monte Carlo
estimates. Rebuilding the figures is separate from compiling the paper, so an Overleaf user can
edit the manuscript immediately without installing the analysis environment.




                                               63

G.4     Additional data access notes

The SoccerNet-XFoul annotation archive was publicly downloadable without accepting the sep-
arate video-access agreement; no video clips were downloaded for this study. Its release lacks
stable reviewer identities, and some experience fields contain invalid values. The monitor-process
file has 1,535 rows but 1,516 distinct match identifiers because its rows mix non-review matches
and individual review events. Its 245 retained consultation outcomes are 233 overturns and 12
maintains; five cases without an initial ruling were already excluded from the released analysis
file. Neither source supplies a latent-knowledge label.
   The publicly downloaded files are catalogued by hash and retrieval timestamp. Some times-
tamps are in UTC and therefore fall on 30 November, while the manuscript date is 29 November
in America/Chicago local time. Source records remain unchanged. No source is treated as a
FIFA misconduct database merely because its research context involves FIFA or IFAB.


H       Match-case evidence and conditional calculations
H.1     Event coverage and provenance

The case study retains seven candidate physical event clusters (Table 16). A cluster can contain
several legal questions; it is not a count of established mistakes. In particular, the two grounds
for challenging the equaliser and the stages of the final corner overlap. The early offside out-
come adverse to Arsenal is retained without asserting that it was erroneous. This remains an
incomplete opportunity inventory.

Table 16: Reported event clusters. Clock labels come from reports, not verified video timestamps.
Inclusion identifies a question for review, not a proved officiating error.

Clock     Event               Recorded outcome                   Question retained
∼7        Bruno–Fernández     Play continued                     Foul first; only then possible
                                                                 denial of an obvious goalscoring
                                                                 opportunity. Broadcaster lead
                                                                 only.[63]
9         Havertz finish      Disallowed for offside             Tzolis position in the buildup; no
                                                                 erroneous decision
                                                                 established.[17, 64]
18        Timber–Doku         No dismissal                       Contact, caution, direct red and
                                                                 VAR threshold are
                                                                 distinct.[19, 64]
∼53       Bruno–Doku          No further sanction reported       Direct-red interpretations conflict;
                                                                 a possible second caution is
                                                                 another question.[19, 65]
∼81       Dowman–Guéhi        No booking                         Possible caution reported; no
                                                                 established direct-red claim or
                                                                 VAR error.[63]
83        Timber equaliser    Goal confirmed                     Separate goalkeeper-foul and
                                                                 scorer-handball grounds.[20]
90+6      Final corner        No penalty or OFR                  Earlier Guéhi–Raya contact,
                                                                 isolated handball, correct restart
                                                                 and review duty.[18, 21]

   The match finished 2–2 at the Emirates on 29 November 2026. John Brooks was the referee
and Darren England the VAR. The final penalty check is officially labelled 90+6 minutes, often
reported as the 97th minute.[16–18] The documentary snapshot closes at 01:35 UTC on 30


                                                 64

November (19:35 CST on 29 November).
   The source package catalogues nine public clip pages. One published still was inspected;
no video or audio was independently reviewed. Documentary reports cannot establish the
complete viewing sequence, all available angles or what an official understood at a particular
time. Original articles, photographs and videos are not redistributed; the package contains
derived records, source links and provenance.


H.2    Person-level coding and dependence

The 22 people comprise three former officials, 12 pundits, three journalist analysts and four
match participants or managers. There are 53 unique person–proposition pairs across 13 propo-
sitions, including 36 clear directional records. The four additional Archivo VAR positions are
from one collective account with no verified named author for these posts. Public oEmbed
responses verify the account’s published text and date, not the accuracy of its interpretation or
the underlying media. [21, 65]
   The 13 clear penalty-support statements comprise three former officials, seven pundits, one
journalist analyst and two involved participants. All three former officials—Darren Cann, Mark
Halsey and Keith Hackett—favour a penalty. Cann and Halsey explicitly prescribe an on-field
review; Hackett does not specify that procedure. Hart supplies the third explicit OFR position
in the individual ledger.[22–25]
  Each person is counted at most once per proposition. Commentary, later podcast remarks
and syndicated repetitions from the same speaker do not add reviewers. The flat CSV omits
paraphrases duplicated in the JSON. Affiliation and expertise are descriptive fields, with no
numerical reliability weights. Shared broadcasts, discussion and common replays can create
dependence; selection into published coverage can favour controversy.
   In Figure 18, for supports the precise column proposition and against opposes it. Qualified
positions remain separate. A blank cell means not coded, not an abstention or a negative
verdict. Penalty comments were not mechanically copied into the isolated-handball column; its
two individual entries therefore do not count everyone who discussed arm contact. Nor does a
preferred on-field foul decision automatically establish an explicit OFR recommendation. These
conventions preserve the target-specific denominators in Table 2.
   The three former-official penalty opinions and the two explicit OFR recommendations among
them are separate records of the same people. [22–24] The target match officials’ decisions are
process observations, not additional independent truth votes. The account of a player describ-
ing his own intention concerns player conduct, not the referee’s knowledge. [66] Anonymous
submissions, unverified mirror-only claims, vague social reactions and comments about the ear-
lier Dortmund fixture are excluded. An attribution error in syndicated material was resolved
against original BBC entries identifying Cann.[22]


H.3    Distinct legal and procedural questions

The other incidents do not support a single verdict across the match. The equaliser has separate
goalkeeper-foul and scorer-handball questions; the clear goalkeeper-foul positions divide three
to two. Hair contact requires separate judgments about the act, sanction severity and VAR
intervention. For example, the 2026/27 provision for an incorrectly awarded second-yellow
dismissal does not authorise introducing an ordinary missed second caution.[67, 68] The event
map preserves these targets separately, and candidate clusters are not established errors.




                                               65

Table 17: Hypothetical sharp intervals with assumed ρ = 0.70 and k ≥ κ = 0.90. Each row specifies
its own model; the intervals are not confidence intervals or findings about the actual officials.

             Reviewer model                u   e = uh   Sc interval    Lower bound on θ
             Three independent signals   1.0   0.9270   [82.7, 92.7]             0.8921
             One shared signal           1.0   0.7000   [60.0, 70.0]             0.8571
             Three independent signals   0.5   0.4635   [36.4, 46.4]             0.7843
             One shared signal           0.5   0.3500   [25.0, 35.0]             0.7143


H.4    Illustrative reviewer assumptions

Using the on-field final-penalty target and phase factorisation in (4), the following calculations
show how specified assumptions affect the result. They are not fitted probabilities for the match.
   To illustrate sensitivity, suppose the three former-official statements can be recoded as posi-
tive signals about the same H | A proposition. Their preceding-foul coverage is unestablished,
so this is an additional assumption. Take a one-half prior after baseline information, including
D = 0, but before the three signals; assume symmetric reviewer accuracy ρ and observation
without verdict-dependent publication selection. Conditional independence of the three signals
then gives
                                                       ρ3
                                   hindependent = 3              .                            (50)
                                                  ρ + (1 − ρ)3
In a different model, all three repeat one shared signal with accuracy ρ, giving hshared = ρ. These
two specified models are not universal bounds over dependence structures. At the assumed
ρ = 0.70, they yield 0.927027 and 0.70. Neither reviewer accuracy, signal dependence nor phase
eligibility is estimated from the published reactions.


H.5    Conditional sharp intervals and identification

Knowledge can now enter through its own marginal rather than a chosen value of θ. Write
k = Pr(K = 1 | O) and suppose an actual-knowledge floor k ≥ κ holds under the same
conditioning. The conditional application of Corollary 4.1 gives
                                                               [︄                 ]︄
                      [︂                           ]︂        [uh + κ − 1]+
                 Sc ∈ 100 [uh + κ − 1]+ , 100uh ,         θ∈               , 1                  (51)
                                                                  uh

for uh > 0; when uh = 0, Sc = 0 and the error-conditional probability need not be defined.
Both intervals are sharp without assuming independence between error and knowledge. The
construction in Appendix A.2.1 applies under this conditioning.
   For example, setting u = 1, using the independent-signal illustration and assuming k ≥ 0.90
yields Sc ∈ [82.7, 92.7] and θ ≥ 0.8921. Table 17 changes only the stated assumptions. There is
no preferred row and no estimated game score.
   A marginal floor k ≥ 0.90 does not select a point within the identified interval. If qualification
supplies only a required standard, the lower bound applies to knowing error plus qualification
shortfall as in (10), not to knowing error alone. A qualification guarantee for a different popu-
lation also cannot be substituted for the conditional floor used here.
    Without these additional restrictions, the documentary record leaves the actual incident’s
knowing-error score identified only within [0, 100]. The useful observed result is the audit
priority and its unresolved propositions: assess the entire late phase, then distinguish the on-
field outcome from the VAR duty and the knowledge required for each.


                                                 66

H.5.1    Calculation details and nonidentification

Corollary 4.1 with e = uh gives Table 17; Appendix A.2.1 proves sharpness under the same
O. The likelihood ratio for three independent positive signals is [ρ/(1 − ρ)]3 , versus ρ/(1 − ρ)
for one shared signal. Equal prior odds yield the displayed h values. Distinct names establish
neither model.
   With unrestricted measurement and selection, the same published positions permit K = 0
at all errors (Sc = 0), or a required penalty known to the official (Sc = 100). Mixtures attain
every intermediate value. Hence the unrestricted case identified set is [0, 100]; this does not
imply equal plausibility, exoneration or proven misconduct.




                                               67

    Published verdicts: disagreement depends on the question
    Arsenal 2–2 Manchester City | 29 November 2026 | selected public reactions

                                     Late City   Late isolated    Late VAR       Earlier      83′ keeper     83′ scorer    18′ Timber    ~53′ Bruno
                                      penalty      handball        review       Raya foul         foul       handball     straight red   straight red

                                  FORMER OFFICIALS

                  Darren Cann           Y                            Y                                                         N

                  Mark Halsey           Y                            Y

                 Keith Hackett          Y                            ?

                                  PUNDITS

                  Gary Neville          Y                            ?                                                         Y              ?

              Jamie Carragher           Y

                    Roy Keane           ~                                                         ~

               Micah Richards           Y                                                         Y

                     Ian Wright         Y                                                         N

                  Conor Coady           Y

                   Shay Given                                                                     Y

                Paul Robinson           ~              Y                                          N               ?

                       Joe Hart         Y                            Y                            Y               Y

                 Theo Walcott           Y

            Peter Schmeichel            ~

            Freddie Ljungberg           ?                                                                                      ?

                                  JOURNALIST ANALYSTS

                 Dale Johnson           Y                                                                         N            N              N

                   Alex Howell                         Y

                 David Hytner                                                       ?

                                  INVOLVED PLAYERS / MANAGERS

               Elliot Anderson          Y                            ?

                 Enzo Maresca           Y                                                         ~                            Y

                Jurrien Timber                                                                                    N            N

                   Mikel Arteta         ?

                                  COLLECTIVE ANALYST

                   Archivo VAR          N              Y                            Y                                                         Y


                                       Not coded                         N: rejects proposition            ?: unclear
                                       Y: supports proposition           ~: qualified support


    Cells are attributed positions, not independent votes or probabilities. Columns within an incident overlap.



Figure 18: Source-coded positions on eight selected propositions, with the collective analyst separated
from named individuals. The complete ledger contains 13 propositions. Columns within a physical
incident overlap; rows need not be independent. Missing cells mean not coded. The display records
public judgments and does not estimate either legal truth or knowing error.




                                                                         68

I        Illustrated overview
Figure 19 presents the framework beside a selection of case-study decisions and attributed
feedback. The main text develops the same argument in reading order: define the target,
justify the inputs, and apply the certification theorem. The poster is retained here so that its
dense case detail does not interrupt that progression.


    SCANDALOUS
    Characterizing knowledge given a mistake
                                                                                                                                                          THE TECHNICAL CONTRIBUTION
                                                                                                                                  Evidence + knowledge constraints → sharp bounds


    INCIDENTS + OFFICIAL CALLS                                          Arsenal 2–2 Manchester City · 29 Nov 2026                                               COMMENTS + EXPERTS

         9′      Havertz finish                                      θ = P(K = 1 | W = 1, O)                                                                      EXPERT FEEDBACK · 90+6′

     Offside in buildup?                                         How likely is actual knowledge, given an incorrect decision?                                     Cann · Halsey · Hackett
                                                                                                                                                                  Penalty favored.
       REF Goal disallowed
                                                                                                                                                                  Cann + Halsey:
                                                                                                                                                                  On-field review favored.
        18′      Timber–Doku contact
     Direct-red question                                                                                                                                          PUBLISHED COMMENTS · 90+6′

       REF No dismissal                                                                                                                                           18 views incl. experts
                                                                                                                                                                  13 clear penalty support
                                                                                                                                                                  3 qualified · 2 unclear
       ~53′ Bruno–Doku contact
     Direct-red question
      REF No further sanction                                                                                                                                     CONTRARY ANALYSIS · PHASE
      reported
                                                                                                                                                                  Archivo VAR
                                                                                                                                                                  Collective analyst
      83′ Timber equaliser                                                                                                                                        An earlier Guéhi–Raya foul
     Keeper foul? Scorer handball?                                                                                                                                would change the restart.
       REF Goal awarded
       VAR Goal confirmed
                                                                                                                                                                  COMMENTS · 83′ KEEPER CONTACT

                                                                                                                                                                  Foul: Given · Richards · Hart
     90+6′ Late corner                                                                                                                                            No foul: Wright · Robinson
     Handball? Earlier foul?                                                                                                                                      Qualified: Keane · Maresca
       REF No penalty
       VAR No on-field review
                                                                    Illustrative montage · Satirical symbols · ~ denotes an approximate minute                     Selected, potentially dependent judgments
    Reported calls · Sources: paper case-study ledger
                                                                                                                                                                           Not calibrated probabilities

       SHARP CONDITIONAL CHARACTERIZATION                                                                                              INCIDENT SCORE
       If e = P(W = 1 | O) > 0 and k = P(K = 1 | O) ≥ κ,                                                                               Sc = 100 e θ
       max(0, 1 − (1 − κ)/e) ≤ θ ≤ 1                                                                                                   100 max(0, e + κ − 1) ≤ Sc ≤ 100e
       No independence between error and knowledge required


       WHEN KNOWLEDGE IS A REQUIRED STANDARD
                                                                                                 Sc/100 + d ≥ max(0, e + κreq − 1)
       d = max(0, κreq − k)                             knowledge shortfall
                                                                                                 A required standard constrains knowing error plus knowledge shortfall.

                                              W: incorrect decision · K: actual knowledge of the correct action · O: same evidence · Fix role, action and decision time




Figure 19: Illustrated overview of knowledge given a mistake. Timed decisions and attributed judg-
ments supply evidence for a role-specific error analysis; justified knowledge restrictions yield sharp condi-
tional bounds. A required standard instead constrains knowing error plus knowledge shortfall. Selected
public positions are neither independent votes nor calibrated probabilities. Section 3 and Appendix H
document the sources. The AI-generated pitch is an illustrative montage; the devil badges are satirical
symbols on anonymous figures, not findings about officials.




                                                                                                        69
