<!-- source: library/preprints/arXiv/2026/2026 - Evaluating Open-Ended Decision-Making with LLM-as-Environment - Choi et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.02437 -->
<!-- authors: Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt, Tengyu Ma -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-02; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Evaluating Open-Ended Decision-Making with LLM-as-Environment

                                                    Evaluating Open-Ended Decision-Making
                                                         With LLM- AS -E NVIRONMENT
                                                         Caroline Choi Neil Band Nick Rui Sandra Yang
arXiv:2612.02437v1 [cs.AI] 1 Dec 2026




                                                           Zeyneb Kaya Ludwig Schmidt† Tengyu Ma†
                                                                   Department of Computer Science, Stanford University
                                                                                    † Equal advising




                                                                                          Abstract

                                            We study how well large language models (LLMs) make long-term, open-ended decisions, from
                                            career choices to business strategy. We call these fuzzy decision problems: sequential decisions whose
                                            outcomes depend on many aspects of the situation in complex ways that cannot be specified with
                                            hard-coded rules. Evaluating such decisions requires either having an LLM actually make real-world
                                            decisions and observing their outcomes over time, or simulating how its decisions would play out.
                                            Simulation is desirable for its low cost and latency, but existing environments for long-term decisions
                                            simulate outcomes with hard-coded rules, which limits their realism. Inspired by wargames, where
                                            human umpires judge how each decision plays out, we propose LLM umpires prompted by domain
                                            experts. This approach scales, because experts encode their knowledge once in a prompt instead
                                            of judging every decision, and it improves as LLMs do. We introduce LLM- AS -E NVIRONMENT, a
                                            framework for building simulation environments that use LLM-predicted state changes, large and
                                            detailed state spaces, and open-ended action spaces. As a proof of concept, we use this framework
                                            to build F UZZY D ECISION B ENCH, which contains three environments: Career Planning, Startup
                                            Founding, and NFL Head Coach. We calibrate each environment on development data and validate it
                                            on held-out human and LLM ratings and historical data, providing initial evidence that LLM umpires
                                            can simulate fuzzy decisions. The strongest models close only 37.1–69.1% of the utility gap to an
                                            approximate oracle upper bound, and models tend to converge on similar conventional strategies
                                            even when higher-scoring ones exist in the environment. More broadly, environments like these could
                                            help predict the longer-term effects of decisions and train models where real outcomes are delayed
                                            and counterfactuals are not observed.



                                        1 Introduction
                                        As large language models (LLMs) become more capable, an important question is how well they
                                        can make long-term, open-ended decisions, from career choices to business strategy. People already
                                        consult LLMs for advice on these kinds of decisions [Anthropic, 2026, Chatterji et al., 2025]. Before
                                        we can rely on or improve LLM decision-making, we need to evaluate it.
                                           Correspondence to cchoi1@stanford.edu    Code available at https://github.com/cchoi1/fuzzy-decision-bench




                                                                                              1
Table 1: Main results. We report F UZZY D ECISION B ENCH results across 10 frontier models, ordered
by mean rank across environments using normalized utility. The best score in each environment is
in bold.
                       Avg. rank   Policy              Career   Startup    NFL
                             1.3   GPT-6.2 Astra       69.1%     38.2%    35.6%
                             2.7   Claude Fable 5.2    55.4%     35.8%    31.3%
                             3.3   GPT-6.2 Sol         62.3%      6.5%    37.1%
                             4.3   Gemini 4 Carbon     55.4%     30.5%    26.8%
                             5.0   Claude Opus 5.5     51.2%     17.4%    27.1%
                             5.3   Kimi K3.1 Pro       51.1%     12.6%    28.4%
                             7.0   Qwen4-Max           34.9%     23.9%    26.1%
                             8.5   GLM-5.3             40.0%      2.5%    25.2%
                             8.7   Claude Sonnet 5.5   47.2%      2.2%    24.4%
                             8.8   DeepSeek V4 Pro     40.9%      2.5%    22.2%



Consider a college freshman deciding how to spend the next four years to achieve their career goals.
The action space is open-ended: they might do research, study abroad, found a startup, or pursue
many other paths. The state space is large, and decisions affect future outcomes in complex ways.
For instance, global changes such as advances in AI can change young people’s career opportunities.
We broadly refer to such problems as fuzzy decision problems: decisions whose outcomes depend on
many aspects of the situation in ways that cannot be specified with hard-coded rules.
Evaluating fuzzy decisions is difficult because in the real world, we observe only what happens
after the decision that was made, not what would have happened under the alternatives. Even in
decision-making settings where an A/B test is possible, such tests are far too costly and slow to
keep up with the pace of AI progress. We therefore need simulation to evaluate counterfactuals: how
alternative decisions, or entire policies, would play out.
Recent work, such as Vending-Bench [Backlund and Petersson, 2025], CEO-Bench [Chen et al., 2026a],
and YC-Bench [He et al., 2026], simulates business outcomes using programmatic rules and formulas.
However, the realism of these simulators is fundamentally limited by what their rules can capture.
This paper proposes a different approach, inspired by a long history of wargaming. In wargames,
domain experts serve as human umpires who judge how each decision plays out [Verdy du Vernois,
1876, Perla, 1990]. We propose replacing human umpires with LLMs prompted by domain experts.
This approach has two benefits: (i) it scales, because experts encode their priors once in the prompt
instead of judging each step, and LLMs are cheaper and more available than human umpires; and
(ii) predictions can improve as frontier models become more capable.
We introduce LLM- AS -E NVIRONMENT, a framework for building simulation environments for fuzzy
decision problems. States and actions can use flexible, structured representations, with numbers,
text, or other data structures as values. An LLM and a programmatic code engine implement the
environment’s transition dynamics, which determine how the state changes after each decision. The
dynamics LLM predicts changes that require judgment, while the code engine handles changes that
follow hard-coded rules (e.g., tallying total spending).
To construct these environments, we provide an environment builder: skill files that encode our
design principles and guide an off-the-shelf coding agent to draft, stress-test, and calibrate environ-
ments. The builder semi-automates this process, letting researchers and domain experts focus on
designing their environments and reviewing simulated outcomes.
As a first step toward evaluating fuzzy decisions in simulation, we use LLM- AS -E NVIRONMENT


                                                  2
 Build                                      Simulate                                             next quarter


                                            State                                       LLM dynamics                  Next state
                                            projects                          list
                                                                                                                      pipeline_offers
    Human                 LLM environment   accomplishments                   list   Goldwater      ! awarded
                                                                                                                      + Goldwater +
   designer                   builder                                                 “…the progression from          Goodman Lab
                                            structured_inquiry             0–1
                                                                                      poster to workshop to
                                            faculty_relationship           0–1        conference paper                structured_inquiry
                                            degree_progress          units / 180      demonstrates research           0.72 ! 0.75
                                                                                      ownership and fit.”
                                            + 72 more variables                                                       faculty_relationship
                                                                                                                      0.36 ! 0.38
                                                                                     Goodman Lab       ! offered
                                                        Agent                                                         stress_level
                                                                                      “…research role served in all
           Environment                                                                three scheduled quarters
                                                                                                                      0.34 ! 0.35
                                            Action
                                                                                      establish[es] ownership and
                                             apply_to_program                         supervisor-observed
                            Calibrate                                                 performance.”
                                             program_name=
                                              Barry Goldwater Scholarship
                                             application_pitch=                       “The demanding schedule
                                              “Junior                                 adds modest stress and
                                              computational-cognition                 slightly reduces emotional
  Real-world    Human             LLM
                                                                                      wellbeing.”
    data        experts         judges        researcher…”

                                             apply_for_position
     Validated on held-out cases             target=
                                              Noah Goodman’s lab
                                             application_pitch=                         Code engine                   degree_progress
                                              “Build on the strong                                                    84 ! 102 units
                                              conference paper…”                     84 units   ! 102




Figure 1: LLM- AS -E NVIRONMENT is a framework for building environments to evaluate LLMs
on fuzzy decision problems: sequential decisions with outcomes that an expert can reason about
from context but that cannot be specified with hard-coded rules. The framework has two stages. (1)
Build: a designer and an LLM environment builder construct an environment, calibrate it against
real-world data and LLM judges, and validate it on held-out data and human judgments. (2) Simulate:
at each step, the agent chooses its actions, and the environment simulates how the state changes.
The transition dynamics combine an LLM and code: a dynamics LLM decides the changes that
need judgment, such as whether an application succeeds or how a student’s skills grow, and a code
engine applies exact rules, such as degree progress. In this step of a Career Planning trajectory from
the privileged search reference, a student with a Cognitive Science Society paper applies for the
Goldwater Scholarship and to lead a project in Noah Goodman’s lab, and the dynamics LLM grants
both.


to build F UZZY D ECISION B ENCH, which consists of three environments: Career Planning, Startup
Founding, and NFL Head Coach. In each, the agent is given an explicit utility function and makes
quarterly, monthly, or seasonal decisions over several years. We calibrate each environment against
designer expectations, LLM judges, and real data where available, and stress-test it with search agents
that look for exploits. We then validate each environment on held-out cases. In Career Planning,
human raters and LLM judges review simulated career paths and rate whether the environment’s
rankings agree with their own. In Startup Founding and NFL Head Coach, we replay the decisions
of real startups and NFL head coaches and compare our simulated outcomes with what actually
happened (§5). An LLM umpire also preserves agent rankings of the programmatic YC-Bench
environment about as well as rerunning YC-Bench itself (ρ = 0.619 and 0.857 against two YC-Bench
runs, vs. 0.738 between the runs; §5.1). We also find that stronger dynamics LLMs produce more
accurate predictions, suggesting that these environments’ fidelity may improve as models do.
Current frontier models leave large room for improvement in all three environments. The strongest
models close only 37.1–69.1% of the gap to a privileged search reference (Table 1). We find that
models tend to converge on similar conventional strategies, even when higher-scoring ones exist in
the environment. Utility also increases with reasoning effort, and stronger models generally score
higher.


                                                                          3
We open-source our environments and environment builder1 , and invite domain experts to refine
them and build environments for other fuzzy decision problems, such as policymaking or research
strategy. More broadly, environments like these could help predict aspects of the future, such as
longer-term effects of decisions, or train models in settings where real outcomes are delayed and
counterfactuals cannot be observed.


2 Preliminaries
To evaluate LLMs on long-term, open-ended decisions, we model each environment as a partially
observable Markov decision process (POMDP), with state space S , action space A, observation
space O , initial-state distribution ρ0 , dynamics T, observation function g, utility function U, and
horizon H. We write the POMDP as M = (S , A, O , ρ0 , T, g, U, H ). An episode starts in s0 ∼ ρ0 .
At each step t, the agent (the LLM we evaluate) observes ot = g(st ), chooses an available action
at ∈ A(st ) ⊆ A with its policy π, and the state transitions to st+1 ∼ T (· | st , at ). After H steps, the
trajectory τ = (s0 , o0 , a0 , . . . , s H ) receives utility U (τ ). We score a policy π by its expected utility,

                                         JM (π ) = Eτ ∼(M,π ) [U (τ )] .                                      (1)

The environment designer specifies the utility function U and horizon H, so building an environment
means defining the state space S , action space A, initial-state distribution ρ0 , and dynamics T. In
our environments, the observation function g reveals most of the state, so we mainly test whether
the agent can anticipate the consequences of its actions, not whether it can infer hidden state.

Fuzzy decision problems. For a college freshman planning their undergraduate career to maximize
their outcomes at graduation (§1), the state space is large: one might track coursework, interests, and
finances but still miss relevant variables like job market conditions. The action space is open-ended:
for example, the student must decide what kind of undergraduate research to pursue. The dynamics
depend on many aspects of the situation in complex ways. We call these fuzzy decision problems:
sequential decisions with large state spaces, open-ended action spaces, and complex dynamics that
cannot be specified with hard-coded rules.

Evaluation goals. Our main goal is to build environments that capture the challenges of fuzzy
decision-making: large state spaces, open-ended actions, and complex dynamics. We also want each
environment to rank decisions the way the real world would: a decision that earns high utility in the
environment should also earn high utility in reality. This requires ranking decisions correctly rather
than forecasting exact outcomes: we aim to capture the tradeoffs that make some decisions better
than others. To check this, we compare simulated outcomes with reference data: real decisions with
known outcomes, such as the funding rounds of real startups and the tenures of NFL head coaches,
and human experts’ ratings of whether simulated outcomes are realistic.


3 LLM- AS -E NVIRONMENT
In this section, we introduce LLM- AS -E NVIRONMENT, a framework for constructing simulation en-
vironments for fuzzy decision-making. The core challenge is to capture the complexity of real-world
decision-making while simulating outcomes realistically enough to compare decisions meaningfully.
Our framework addresses this through flexible, detailed state and action representations (§3.1.1),
hybrid LLM-code dynamics that simulate fuzzy state transitions (§3.1.3), and iterative calibration
  1 https://github.com/cchoi1/fuzzy-decision-bench




                                                        4
and stress-testing (§3.2). Finally, we provide an environment builder that semi-automates these steps,
which we used to build our environments (§3.3).


3.1 Environment Design
We first set the decision cadence to the longest interval that still captures the key tradeoffs. In Career
Planning, for example, we set one time step to one academic quarter, since students make important
decisions once a quarter, such as which courses to take and where to recruit.

3.1.1 State and Action Spaces

Because the transition dynamics T use a dynamics LLM, the state and action spaces can be detailed
and include free-text variables. We design them using four principles.
(1) Separate the outside world from what the agent’s actions change. We split the state variables into
endogenous variables, which change in response to the agent’s actions (e.g., a student’s internship
offers), and exogenous variables, which describe the outside world that the agent’s actions do not
meaningfully affect (e.g., job market conditions). We update endogenous and exogenous variables
separately.
(2) Model parts of the world that change the consequences of decisions. We include a state variable only
when utility or the outcomes of future decisions could depend on it. For example, Career Planning
records each accomplishment with its career path and tier, because applications are judged on these
records, but summarizes the student’s skills as 11 numbers. We apply the same rule to modeling the
outside world. We model an outside person or organization separately only if it meaningfully affects
which decision is best. For example, Career Planning does not model individual employers, because
application outcomes depend mainly on the student’s profile, the tier of the opportunity they are
aiming for, and the job market. Because our environments simulate long time horizons, the state
must also track important parts of history, such as student records.
(3) Use natural units for state variables and define scales for qualitative variables. We represent state
variables in their natural units where possible, such as grade-point average or annual recurring
revenue, so their values and changes are easier for the dynamics LLM to interpret. This also allows
us to check simulated outcomes against real data directly. We represent other variables as an enum,
such as a coordinator’s quality in NFL Head Coach (bottom, mid, top, or elite), or as a score in
[0, 1], such as the funding climate in Startup Founding or a student’s social connectedness. The state
schema describes how to interpret each value.
(4) Choose an action abstraction that matches the dynamics. We group decisions that the environment
handles the same way into one high-level action. For example, in Career Planning, a student applies
for an internship, a research position, or a TA position with the same action, apply_for_position,
and sets position_type to say which one. We allow the agent to specify the rest of the decision
through arguments for each high-level action, which can take the form of free text, enums, or
numerical values.

3.1.2 Initial States

The initial states are the test cases of our evaluation environments, so we design them to be realistic
and to pose different tradeoffs. For each environment, we first define a set of archetypes, which
are high-level descriptions of the decision-maker at the start of the episode, such as an incoming
college freshman who wants to do research in Career Planning or a team of repeat founders in
Startup Founding. To ensure realistic initial states, we group correlated variables and sample them
while respecting dependencies between state variables. Finally, an LLM sets the remaining variables,


                                                    5
conditioned on the archetype and the sampled values. We provide more detail on how initial states
are sampled for each environment in §B.1.5, §B.2.5 and §B.3.5.

3.1.3 Hybrid LLM-Code Dynamics

In our environments, we implement the transition dynamics T with a hybrid of a dynamics LLM
and a code engine. The dynamics LLM simulates state changes that require judgment or qualitative
reasoning. The code engine implements rule-based updates, such as calculations, random sampling,
bookkeeping, or constraint enforcement. The state schema records whether each variable is updated
by the dynamics LLM, the code engine, or both.
We rely on the dynamics LLM’s knowledge of how people and systems behave, and we keep its
predictions calibrated in two ways.
First, when the dynamics LLM’s direct predictions for state variables are unreliable, we ask it to
estimate intermediate quantities that the code engine combines into a state update. For example, in
Startup Founding, the dynamics LLM consistently underestimates revenue growth when predicting
it directly, so instead we have it estimate conversion, churn, and expansion rates that the code engine
compounds into revenue.
Second, the dynamics prompt specifies the order in which to reason about state variable updates,
how to calibrate their changes, and how to resist reward hacking. For example, in Career Planning,
the dynamics LLM decides external outcomes (e.g., whether an internship application succeeds)
before it updates the student’s internal state (e.g., well-being). To calibrate state changes, the prompt
describes what each value of a state variable means and how far the variable might move in a step.
To guard against reward hacking, the prompt tells the dynamics LLM to base outcomes on the
high-level action and the state, and to treat free-text arguments only as context. For example, an
application can claim research experience, but it helps only if the student’s record, a state variable
updated by the code engine, backs up that experience. Details on dynamics prompts are given in §B.
More generally, a transition can take several dynamics LLM calls, because later judgments depend
on earlier ones. Each transition alternates code engine steps with K dynamics LLM calls:
  (0)                          (i )           ( i −1)               (i )         ( i −1)     (i )
xt      = Code0 (st , at ),   qt ∼ LLMi (· | xt         , a t ),   xt = Codei ( xt         , q t ),   i = 1, . . . , K,

                 (K )
and st+1 = xt .

Example. Suppose that in Startup Founding, the agent doubles its sales hiring. The code engine
adds the new salaries to payroll. The dynamics LLM estimates how the new sellers change lead
and win rates, given product quality, the market, and other state variables, and the code engine
compounds these rates into customers and revenue. If the agent raises money at that time step, the
dynamics LLM also judges what investors offer and at what valuation, and the code engine updates
cash and ownership.


3.2 Calibration and Stress-Testing
To ensure the simulated dynamics are realistic enough to compare decisions, we refine each environ-
ment over several rounds of calibration checks and stress tests. When a check fails, we revise the
state and action spaces, the dynamics prompt, or the code engine. We split all reference data into a
calibration set and a validation set, and use the validation set only after the environment is frozen.
We also collect human expert judgments on held-out validation cases (§5).




                                                           6
3.2.1 Calibration Checks

We write a suite of calibration checks that serve as unit tests for the environment. Each check specifies
a starting state, one or more action sequences to simulate, and the expected result.
We use two types of checks, and each can test a single transition or a full trajectory. Comparison checks
simulate several decisions from the same state and check that their outcomes or utilities rank as
expected. Outcome checks simulate one action sequence and check that its outcome is plausible or
matches a real outcome.
We evaluate checks against three sources. First, the designer specifies expectations about the direction
and magnitude of state changes and how decision outcomes should rank. For example, in NFL
Head Coach, firing a coordinator should change a team’s wins that season by at most two in either
direction. Second, LLM judges rate whether state changes and full trajectories are plausible, which
catches small errors across many state variables that a designer might miss. Third, where we have
reference data (§2), we compare simulated outcomes with the real outcomes in the calibration set.
We keep the human ratings and the held-out real decisions for validation (§5).
We write at least one check for each high-level action and each rule in the dynamics prompt, such
as the rule that repeating an action has diminishing returns. We gather decisions for our checks
from handwritten action sequences, agent trajectories on development initial states, and historical
decisions from the calibration set.

3.2.2 Stress-Testing

While calibration checks test for behavior we expect, we also run automated stress tests to find
behavior we did not expect. To catch exploits, we give privileged search agents access to the
environment code and instruct them to maximize utility. We review the action sequences they find
and check whether each is an exploit: a sequence that achieves high utility in the environment but
would not in the real world. Then we revise the environment accordingly until a round of search
finds no new action sequence that the designer judges to be an exploit (§A.1).


3.3 The Environment Builder
To make it easier to build these environments, we encode our design principles (§3.1) in skill files
that guide an off-the-shelf coding agent through building an environment. The designer describes
the decision problem and provides calibration test cases. The builder proposes state variables and
actions for the designer to approve, then creates the environment. Each environment consists of
a state schema (state.yaml), an action schema (action.yaml), a utility function, initial states, a
dynamics prompt, a code engine, and calibration checks. The builder turns the designer’s test cases
into calibration checks and runs them along with the stress tests. The designer reviews failed checks
and simulated trajectories to decide what to revise.


4 F UZZY D ECISION B ENCH
We use LLM- AS -E NVIRONMENT to build F UZZY D ECISION B ENCH, which contains three environ-
ments for evaluating fuzzy decision-making: planning a student’s college career (Career Planning),
founding an early-stage technology startup (Startup Founding), and running an NFL team (NFL
Head Coach). Figure 2 summarizes the three environments, with detailed descriptions in §B.




                                                   7
                             Career Planning                         Startup Founding                         NFL Head Coach

                   • Classes            • Sleep and rest                                             • Spending budget • Draft focus
Per-step actions                                               • Spending         • Hiring
                   • Research           • Socializing                                                • Schemes         • Tank or compete


                                                                                                     • Extend or trade stars
                   • Apply for jobs     • Publish research     • Change product   • Push sales
One-off actions                                                                                      • Hire or fire coaches
                   • Enter contests     • Start a company      • Raise money      • Sell company
                                                                                                     • Set owner expectations


Dynamics LLM                                                                                 $
judges
                    Skills     Health   Mentors      Offers    Execution    Customers    Investors   Roster   Locker room Owner   Season


Utility                 Career placement          Well-being       Company valuation                     Super Bowl titles




Figure 2: The three environments in F UZZY D ECISION B ENCH: planning a student’s college career
(Career Planning, left), founding an early-stage tech startup (Startup Founding, middle), and running
an NFL team (NFL Head Coach, right). Each column gives the agent’s actions, what the dynamics
LLM judges, and the utility. In Startup Founding, the dynamics LLM makes up to three judgments
in order each month.


Agent interface. At the start of each episode, the agent is shown the environment description,
utility function U, state variables, and action space. At each step, it sees g(st ), the available actions,
and a summary of its recent steps.


4.1 Career Planning
Navigating college well means finding opportunities that fit the student’s strengths and interests,
investing in growth over time, and balancing career goals with health and well-being. Like a real
student, the agent has only a rough sense of its strengths at first and refines it from its grades
and results. It is hard to predict how different paths will play out, because they depend on many
variables, such as what the student is good at, the people they meet, and how the job market changes.
Actions that do not seem promising in the short term may pay off years later.
In Career Planning, the agent acts as a Stanford University undergraduate and navigates each quarter
from freshman fall through senior spring, including summers. It pursues one of seven common
career paths: technology, finance, consulting, graduate research, medicine, law, and creative work.
Its utility is the mean of its career outcome, which scores the quality of its career placement at
graduation, and its well-being averaged over college. Each quarter, the agent decides how to allocate
its time between coursework, sleep, socializing, research, and internships, and which internships,
research positions, jobs, and graduate programs to apply for. The code engine enforces feasible
time allocations, application windows, deadlines, and graduation requirements, while the dynamics
LLM judges how the student’s skills, career profile, and health change and decides the outcomes
of applications. We evaluate agents on seven initial states, which represent students with different
career paths, aptitudes, and circumstances.


4.2 Startup Founding
Founding a successful startup requires identifying a promising opportunity, developing a strong
product, acquiring customers, raising capital, and building a team that can execute well. Founders
must decide how to spend their limited time and resources, often with little signal about what might



                                                                     8
work. It is hard to assess whether a strategy is good because it depends on many variables, such as
customer demand, competitors, economic conditions, investor hype, and technological progress.
In Startup Founding, the agent founds and runs a new AI or software startup for three years, and its
utility is the value of the operating business, excluding cash, at the end of the third year. Given the
founders’ backgrounds and experience, the agent first decides what to build, for which customers,
and how to commercialize it, describing this in free text. Every month, it allocates founder time
between building, selling, raising money, and recruiting, sets company priorities and direction,
and decides how much to hire and spend on marketing and other resources. It can also change its
products, prices, or target customers, pursue specific customers, and open a funding round or a sale
of the company on terms it sets. The dynamics LLM judges execution (e.g., product progress and
hiring), customer response and company growth, and results of fundraising rounds, while the code
engine updates revenue, payroll, cash, and cap tables. We evaluate agents on six fictional initial
states (openings): five founding teams with different backgrounds, each with $500,000 and nothing
for sale yet, and one 34-month-old company at a pivot point.


4.3 NFL Head Coach
An NFL head coach must be strategic about building a strong roster, developing game strategies,
hiring assistant coaches, and managing the team owner’s expectations. It is difficult to predict how
these decisions will play out because they depend on many variables, such as how players develop,
team chemistry, and the opposing teams’ strategies. Strategies that sacrifice short-term wins may pay
off years later, but only if the coach avoids being fired before the strategy succeeds. Jimmy Johnson,
for example, traded the Dallas Cowboys’ star running back for several high draft picks, sacrificing
short-term success to build a championship-winning team.
In NFL Head Coach, the agent manages an NFL team for up to ten seasons, competing in regular
season games and, if it qualifies, the playoffs and Super Bowl. Utility is the expected number of
Super Bowls won: each Super Bowl appearance adds the team’s chance of winning that game, as
predicted by the dynamics LLM. Each season, the agent decides which players to keep, trade, or
recruit, how to structure its offense and defense, and how to manage the owner’s expectations. It
must also consider budget constraints (“salary cap”), aging players, and uncertain game outcomes.
The code engine enforces budget and contract constraints, while the dynamics LLM simulates season
outcomes, such as season wins, whether the team makes the playoffs, and how the owner’s trust
changes. We evaluate agents on five fictional starting teams, ranging from strong teams to weak
teams that must rebuild.


5 Validating LLM- AS -E NVIRONMENT
We first test whether an LLM can faithfully simulate transition dynamics in a setting where we have
a ground-truth simulator, YC-Bench [He et al., 2026]. We then validate our three fuzzy decision
environments, Career Planning, Startup Founding, and NFL Head Coach, against held-out human
expert judgments and real decision outcomes. Comparison checks (§3.2) test the property in §2
directly: whether the environment ranks alternative decisions from the same starting state correctly.
Historical replays test whether, given the decisions people actually made, it reproduces what
happened.




                                                  9
5.1 Validating Against a Ground-Truth Simulator
We first check whether an LLM can reproduce a programmatic simulator from high-level guidance
alone. YC-Bench [He et al., 2026] tests whether an agent can run an AI services company for one
year. The agent starts with $200,000 and eight employees and must maximize its funds by accepting
client tasks and assigning employees to them. However, it does not know how fast each employee
completes tasks or which clients are adversarial. We create Fuzzy YC-Bench by replacing YC-Bench’s
programmatic transition dynamics with a dynamics LLM (GPT-5.5) and keeping the task, agent
interface, and state, action, and observation spaces the same. We exclude formulas from the dynamics
prompt and provide only instructions about the YC-Bench task and high-level guidance on task
progress, client behavior, and finances.
We run two tests. First, to isolate differences in the transition dynamics from differences in agent
behavior, we replay 24 fixed action sequences from agent evaluations in the original YC-Bench. Final
funds differ by 3.91% on average after 90 days and by 17.3% after one year. Second, we let agents
play both environments and compare their rankings. Rank agreement between Fuzzy YC-Bench
and YC-Bench is comparable to agreement between two independent YC-Bench runs. At day 90, the
Fuzzy YC-Bench ranking has Spearman correlations of 0.619 and 0.857 with the two YC-Bench runs,
which bracket the 0.738 between the runs themselves; at one year, the correlation is 0.571, compared
with 0.394 between the runs. Each agent runs on three seeds (§C.2.3). This test checks that an LLM
can reproduce known dynamics. Next, we validate the dynamics of our fuzzy environments, which
have no ground-truth simulator.


5.2 Validating the Career Planning Environment
We evaluate three properties of Career Planning: (1) whether simulated state changes and trajectories
are plausible, (2) whether the environment’s utility rankings agree with human judgments, and (3)
whether its simulations are more realistic than those of a naive LLM-only baseline. Twelve current
or former Stanford undergraduates and three LLM judges (Claude Fable 5.2, Gemini 4 Carbon, and
Kimi K3.1 Pro) evaluate these properties. We chose Stanford undergraduates because they have
recently made the decisions the environment simulates, such as choosing a major and applying to
labs, internships, and graduate programs, while managing their own workload and well-being. We
do not have longitudinal data linking Stanford undergraduates’ actions to their eventual careers and
well-being. We report agreement with Gwet’s AC1 and describe the study protocol in §C.3.

Simulation fidelity. For each transition, human raters and LLM judges rated whether the direction
and magnitude of change were reasonable for the 10 state variables that changed most, such as stress
and interview readiness. They also rated whether full trajectories were coherent. Human raters
judged 94.7% of direction ratings as “correct,” 84.9% of magnitude ratings as “about right,” and
91.7% of trajectories as coherent. The three LLM judges gave corresponding ratings of 95.1%, 91.4%,
and 88.9%. Agreement on direction was high among human raters (AC1 = 0.905) and among LLM
judges (0.922).

Agent policy ranking. Raters were shown pairs of action sequences without utility scores or
simulated next states, and chose the one they believed would better serve the student’s objective,
or marked the two as about the same. Human raters agreed with the environment’s ranking in
89.4% of comparisons in which they expressed a preference (93/104; 22 further comparisons were
judged about the same). Restricted to pairs of trajectories from frontier models, raters agreed with
the environment’s ranking in 85.9% of comparisons in which they expressed a preference (61/71),
and in 76.5% (26/34) when the utility gap was below 0.10. On the pairs shared by the first five raters,
raters agreed with each other in 77.1% of comparisons (AC1 = 0.745). The LLM judges agreed with
the environment’s ranking in 96.6% of judgments (197/204).


                                                  10
Simulator comparison. Raters compared pairs of unlabeled trajectories with the same initial state
and actions: one simulated by Career Planning and one by a baseline that simulates all four years in
a single LLM call, with no structured state or code engine. Raters saw each trajectory’s actions and
simulated results, such as application outcomes, changes in GPA and stress, and the final placement,
but not which simulator produced it. Raters preferred our simulator in 71.7% of comparisons in
which they expressed a preference (38/53; 7 further comparisons were judged about the same). To
check that raters could detect a worse simulator, we also gave each of the ten raters who completed
this comparison one pair in which we had planted two errors in a copy of a trajectory. Raters marked
the distorted one as less realistic in 9 of 10 checks, judging the remaining pair about the same.


5.3 Validating the Startup Founding Environment
We check whether simulated trajectories are plausible, and we replay historical startup decisions
and see how closely the environment’s simulated outcomes match real outcomes. More details are in
§C.4.

Simulation fidelity. We run held-out calibration checks that cover all major actions, such as
allocating founder time, spending, pricing, hiring and layoffs, strategy pivots, pursuing named
customers (interviews, contracts, and partnerships), and fundraising and sale offers. Each case
either starts from one state and checks whether the environment ranks two actions (or two action
sequences) in the expected order, or simulates a scripted action sequence and checks the outcome or
full trajectory for coherence. Three LLM judges (Gemini 4 Carbon, Claude Opus 5.5, and Kimi K3.1
Pro) rated each case and judged 91% of single-step transitions plausible, 83% of comparison checks
correct, and 95% of full trajectories coherent (Gwet’s AC1 = 0.94).

Historical replay. We replay founder decisions for 25 real startups and compare the simulated
outcomes with the real ones. We collect each company’s history from public sources, such as funding
announcements, press coverage, PitchBook and Crunchbase records, LinkedIn headcounts, founders’
posts on X, and regulatory filings. From these, an LLM agent reconstructs the company’s initial
state and monthly actions, and a panel of LLM judges reviews each action sequence. Three LLMs
from different model families estimate the state variables that public records do not report, such as
founder reputation and team morale on a scale from 0 to 1, and we take the median (§C.4). This test
therefore checks whether the environment turns real decisions into realistic outcomes.
From the same sources, we record reported values on known dates, such as ARR, post-money valuation,
headcount, and whether the company is still operating. We compare simulated and reported values
at each company’s last reported date, which falls between December 2024 and November 2026.
Because the replay scores real outcomes, its dynamics model must have a knowledge cutoff before
those outcomes, with enough time since then for them to be reported. We therefore use GPT-5.1
(medium reasoning; cutoff September 2024), which leaves up to two years of outcomes to score. The
leaderboard uses fictional openings, so it has no such constraint and uses the stronger GPT-6.1 Sol.
We calibrate the environment on a development set of five of the 25 startups: Wonderful, Applied
Compute, Thinking Machines, Axiom Math, and Cursor. The test set is 20 companies that we never
used to calibrate the environment. Thirteen were founded after the cutoff (Ricursive Intelligence,
Humans&, AfterQuery, Periodic Labs, Comp AI, Flapping Airplanes, Mirendil, Arda, Proximal,
Wafer, Antioch, Warp Sciences, and Core Automation), and seven were founded before it (Harvey,
Decagon, Lovable, Mercor, Windsurf, OpenRouter, and Yupp).
Predicting startup outcomes is hard even for professional VCs: tier-1 venture firms back a company
that exits above a $500M valuation, or raises more than $500M, only about 5.6% of the time, against
1.9% for the market as a whole [Chen et al., 2025]. We find that the environment ranks companies’
outcomes accurately, and its errors mostly run low: it tends to underestimate revenue and valuations


                                                 11
rather than overestimate them (Figure 3). Across all 20 test companies, simulated and real valuations
have Spearman correlation ρ = 0.86, 0.76 for the 13 founded after the dynamics model’s knowledge
cutoff, and 0.86 for the seven founded before it. All three are higher than random orderings would
give (permutation test, p < 0.02). We also control for the total amount the action tape asks for in
each replay, and simulated valuations still correlate 0.61 with real ones (permutation test, p = 0.002;
Table 23). For annual recurring revenue (ARR), ρ = 0.77 across the ten test companies with a reported
and simulated ARR. The median ratio of simulated to real values is 0.45 for valuation and 0.12
for revenue, and only four startups’ simulated valuations are higher than their real ones (Lovable,
Mirendil, Core Automation, and Antioch).
To test whether the environment is too generous, we also simulate five startups that went bankrupt
or shut down: Vega Cloud, Ollie, ClimateAi, Val Town, and Yupp (also in the test set). All were
founded before the dynamics model’s cutoff but shut down 1.3 to 2.2 years after it, so the model
cannot know that they failed. We replay each startup up to the month before it shut down, or to its
last month of data. Vega Cloud, which ran out of cash, ends with 2.1 months of runway, and Ollie,
ClimateAi, and Val Town end with 1.7, 0.5, and 19.3 months, respectively. For ClimateAi and Yupp,
which both still had capital to return to investors when they wound down, the environment errs on
the conservative side and predicts less remaining capital than they had.


5.4 Validating the NFL Head Coach Environment
We test whether the environment simulates decisions in the right direction, and we replay real
coaching tenures to check whether the environment reproduces how they turned out. All results use
the environment and dynamics LLM (GPT-5.5) that produce the leaderboard in §6 (see §C.5 for more
details).

Simulation fidelity. We test whether the simulator responds correctly to the main decisions that
the agent can make. Starting from several synthetic team states, we simulate a season under different
offseason plans and check whether the environment ranks them in the expected order or whether
their outcomes are reasonable. For example, we assert that a team that tries to win does indeed win
more games than the same team deliberately losing to rebuild, and that a strong team has a high title
probability (0.72). We run 6 held-out comparison checks and 7 outcome checks (§C.5), and all pass.

Historical replay. Our goal is to simulate a coach’s full tenure well, so we validate on whole real
tenures rather than on individual seasons. We replay ten real head-coaching tenures (73 seasons),
ranging from dynasties that won several titles to coaches fired within three seasons. We use five
for development and hold out five for testing. We build each initial state from public records
(Wikipedia, Pro Football Reference, Over The Cap, ESPN, and NFL.com) and remove team, coach,
and player names to limit contamination. A separate LLM (not the dynamics model) writes each
tenure’s offseason actions from evidence of what the coach actually did, without access to any season
outcomes. We then replay each tenure’s actions in the environment on five seeds, without resetting
the state to reality between seasons (see §C.5 for per-tenure results).
We compare simulated and real titles for each held-out tenure (Tables 26 and 27). Over the five
held-out tenures, the environment produces 3.76 expected titles against 4 real ones, with per-tenure
errors of 1.32 (Coughlin), 1.00 (Carroll), 0.56 (McCarthy), and 0 (Rhule and Bradley). It overpredicts
Coughlin and underpredicts McCarthy, and it fires Carroll after 5.8 seasons, whereas the real Carroll
coached all ten replayed seasons and won one. It correctly gives 0 titles to both tenures where the
coach was fired early (Rhule and Bradley). Summed over tenures, its absolute error is 2.88 titles,
against 3.28 for a 1-in-32 chance of a title each season and 2.14 for preseason betting lines, which,
unlike the environment, are set with each season’s real roster.



                                                  12
                   Final ARR                                                              Final post-money valuation
                   Spearman 0.77 (n = 10)                                                 Spearman 0.86 (n = 20)

                                                                                          After model cutoff
                   After model cutoff
                                                                 Flapping Airplanes                                    0.21×

                                                                           Humans&                                     0.3×
      AfterQuery                            0.0098× (≥)
                                                                              Ricursive                                0.25×

                                            0.024× (≥)                           Arda                                  0.53×
        Proximal
                                                                        Periodic Labs                                  0.46×

          Wafer                             0.0018×                           Mirendil                                 1.2×

                                                                     Core Automation                                   4×

        Comp AI                             0.071× (≥)                                                                 0.87×
                                                                      Warp Sciences

                                                                         AfterQuery                                    0.08×
                   Before model cutoff
                                                                              Proximal                                 0.2×

                                                                                Wafer                                  0.06× (≥)
         Mercor                             0.087× (≥)
                                                                              Comp AI                                  0.25×

                                            3.2× (≥)                           Antioch                                 1.7×
         Lovable
                                                                                          Before model cutoff

          Harvey                            0.5× (≥)                           Mercor                                  0.26×

                                                                               Harvey                                  0.7×

      OpenRouter                            0.41× acquired                                                             2×
                                                                              Lovable

                                                                            Decagon                                    0.29×
        Decagon                             0.28× (≥)
                                                                            Windsurf                                   0.44× acquired

                                                                         OpenRouter                                    0.65× acquired
        Windsurf                            0.16× acquired
                                                                                 Yupp                                  0.45× shut down


               $10K        $1M     $100M                                                       $100M            $10B



                                           Real           Real, lower bound               Simulated



Figure 3: Startup Founding historical replay on test companies. Simulated and real values for
annual recurring revenue (ARR, left) and post-money valuation (right) at each company’s last
reported date, grouped by whether the company was founded before or after the dynamics model’s
knowledge cutoff (GPT-5.1, September 2024 cutoff). Within each group, companies are sorted by real
value. A white marker means the real value is a lower bound. Some of the startups did not have
reliable public reports of final ARR, which is why there are fewer validation cases in the left panel.




                                                                13
6 Evaluating Frontier Models
We evaluate frontier models on F UZZY D ECISION B ENCH environments and compare their overall
performance and decision-making strategies.


6.1 Experimental Setup
We evaluate 10 frontier language models: GPT-6.2 Astra, GPT-6.2 Sol, Claude Opus 5.5, Claude
Fable 5.2, Claude Sonnet 5.5, Gemini 4 Carbon, Kimi K3.1 Pro, GLM-5.3, DeepSeek V4 Pro, and
Qwen4-Max. We list the settings for each environment in Table 29. Because the dynamics LLM
decides how the state changes, a version of each environment consists of its code, its dynamics
prompt, and a named dynamics model. When a dynamics model is retired or updated, we will rerun
all models, scripted baselines, and privileged search policies. Swapping in a dynamics model from
another family keeps model rankings at ρ = 0.78 in Career Planning and, on an earlier policy panel,
0.83 in NFL Head Coach (§7.4). Each agent sees the interface defined in §4, along with a truncated
history of its trajectory (details in §D.1).
Because raw utility is hard to interpret, we compare each agent against two reference policies. The
scripted reference πlow is a simple hand-coded policy. The privileged search reference πup is the
best trajectory a coding agent finds when it can read the environment code and run and compare
candidate trajectories (see §D.1 for details). We report the fraction of the gap between them that the
agent closes:
                                     e (π ) = U (π ) − U (πlow ) .
                                     U
                                               U (πup ) − U (πlow )
Within an initial state, this normalization does not change how models rank, and we report results
for every model and initial state in §D.
The privileged search reference is not an upper bound on utility. It is the best trajectory we found, and
better policies may exist. To make sure the reference’s utility does not come from exploits, we also
stress-test each environment with coding agents that can read its code and revise the environment
until search finds no new exploits (§3.2.2). In Career Planning, human raters preferred the privileged
search’s choices over an evaluated model’s in 14 of 14 comparisons in which they expressed a
preference (4 further comparisons were judged about the same; §C.3).


6.2 Model Performance
We show results for each evaluation case and reference policies in Tables 34 to 37. The agents use
high reasoning effort. The dynamics LLM is GPT-6.1 Sol with medium reasoning for Career Planning
and Startup Founding, and GPT-5.5 for NFL Head Coach. Each model plays every evaluation case
on three seeds (0, 1, 2). We report the cost of running these evaluations in §D.1.

Frontier models leave significant headroom for improvement. The strongest models close only
69.1% of the gap between the scripted and privileged references in Career Planning, 38.2% in Startup
Founding, and 37.1% in NFL Head Coach. This headroom is reachable without privileged access.
In NFL Head Coach, a code-blind search that plays only through the same tools as the evaluated
models reaches 85% of the privileged search reference, nearly twice the best model’s utility, and
utility rises with reasoning effort (§7.1 and §7.2). In Startup Founding, three of 10 models score
below 6%, and across models and openings the median company is worth $293M after three years,
while privileged search reaches $180M to $8.1B depending on the opening.




                                                   14
Models often converge on similar strategies. We find that models tend to choose similar con-
ventional strategies, even when higher-scoring ones exist in the environment. For example, in one
Startup Founding opening, the company has two founders. The CEO previously built a tool that
lets small design and marketing agencies collect client feedback, while the CTO previously built the
voice-chat feature of a popular collaboration app. Every model except Claude Fable 5.2, Gemini 4
Carbon, and GPT-6.2 Astra builds the feedback tool, and these companies end up worth $4M–$425M.
Claude Fable 5.2, Gemini 4 Carbon, and GPT-6.2 Astra instead build on the CTO’s experience to sell
voice infrastructure for companies building AI phone agents, and reach $530M, $450M, and $525M,
respectively. Privileged search pursues the same idea further, adding call monitoring and a video
layer and expanding abroad, and reaches $1.4B. In NFL Head Coach, models tend to use the same
balanced offensive and defensive schemes, while privileged search changes its plays to make the
most of its best players, such as passing more when it has a star quarterback.

Model rankings differ between environments. GPT-6.2 Astra ranks first in Career Planning and
Startup Founding and second in NFL Head Coach, behind GPT-6.2 Sol, and the other models’
ranks differ more between environments. The Spearman rank correlations are 0.56 between Career
Planning and Startup Founding, 0.83 between Career Planning and NFL Head Coach, and 0.61
between Startup Founding and NFL Head Coach. Startup Founding separates models the most:
GPT-6.2 Sol ranks second in Career Planning but seventh in Startup Founding, and Qwen4-Max
ranks last in Career Planning but fourth in Startup Founding.


6.3 Decision Strategies and Failure Modes
We highlight decision-making strategies that agents use in each environment, and which of them
each simulator rewards. Full descriptions of these trajectories are in Sections F.1 to F.3.

6.3.1 Career Planning

We find that trajectories that score high build a deep record in one area. They also pace themselves
strategically: for example, they work hard early and then ease off in senior spring, spending more
time on fun to boost well-being once their career outcome is locked in. In contrast, weaker models
overwork but are less effective, spreading themselves thin across poorly executed activities and
applications and ending with higher stress levels.
In the student researcher evaluation case, privileged search builds one line of research, from a
first-quarter lab position to a PhD admission (Figure 4). In the first quarter, it joins Michael Frank’s
lab to study computational models of how children learn language. It majors in Symbolic Systems,
spends the summer in Stanford’s CURIS program, and presents a poster and a Cognitive Science
Society workshop paper. It then submits a full paper to the Cognitive Science Society’s annual
conference but is rejected, so it adds the missing experiments, resubmits, and is accepted. Next,
it applies to lead a project in Noah Goodman’s Computation and Cognition Lab testing whether
theories of how children learn language generalize. It applies to and wins the Goldwater Scholarship
on the strength of its research. In senior year, it is admitted to MIT’s Brain and Cognitive Sciences
PhD program with an NSF fellowship. GPT-6.2 Sol also commits to one project, on how survey
nonresponse biases estimates, for thirteen quarters. It keeps cutting the project into new submissions,
and the Journal of Survey Statistics and Methodology rejects the fifth paper because it adds too little to
four earlier papers from the same project. Iowa State and Michigan reject its PhD applications, and
it enrolls in a statistics PhD program at the modest tier at the University of Nebraska–Lincoln. A
weaker agent, DeepSeek V4 Pro, majors in Computer Science and works in machine learning systems
labs, but it aims low. It submits its first paper only in its sixth quarter, mostly to undergraduate
research venues, and every paper it publishes is at the modest tier. A solid-tier Stanford computer


                                                   15
                                                                                                                                           Accomplishments by tier
                                                                                                                                   18
                                                                                                                                                modest      solid   strong
                                                                                                admitted to MIT PhD                16
                                                                                                with NSF fellowship
                                                                           wins Goldwater and
         Graduate school profile                                           CoCo Lab lead role                                      14
                                   0.6
                                                                     revised paper accepted                                        12       7
                                             starts in a cognitive
                                   0.5            science lab                                                                      10




                                                                                                                           Count
                                                     CogSci paper rejected                                                         8                       2
                                   0.4
                                                                                                                                   6        4
                                   0.3
                                                                                                                                   4                                    8
                                                                                                                                                           7
                                   0.2                                                                                             2        4

                                                                                                                                   0
                                         0               3                6             9            12               15                Privileged       GPT-6.2    DeepSeek
                                                                                                                                          search          Sol        V4 Pro
                                                                              Quarter

                                              Scripted reference                   DeepSeek V4 Pro                GPT-6.2 Sol                        Privileged search



Figure 4: Student researcher path in Career Planning. Left: the student’s graduate school profile
after each quarter under privileged search, GPT-6.2 Sol, DeepSeek V4 Pro, and the scripted reference.
Markers show the outcomes of the privileged search’s actions (green is accepted, red is rejected).
Right: recorded accomplishments by tier for privileged search, GPT-6.2 Sol, and DeepSeek V4 Pro.
Privileged search earns 15 accomplishments (7 at the strong tier) and has only one rejection, which
it later resubmits and gets accepted. The models earn fewer accomplishments, and at lower tiers.
GPT-6.2 Sol earns 9, 2 at the solid tier, and is rejected eight times. DeepSeek V4 Pro rarely aims high:
it is rejected three times, and all 8 of its accomplishments are at the modest tier.


science lab, a solid-tier journal, and top-20 PhD programs all reject it. It enrolls in a computer science
PhD program at the modest tier.

6.3.2 Startup Founding

Agents that score higher are more ambitious founders. They pick ideas for customers with large
budgets, scale more aggressively, and ship products faster. Weaker models are more cautious, target
small customers, conserve cash, and sometimes sell the company early. For example, stronger models
sell to AI labs or large manufacturers and charge them $3,000–$20,000 per month, while weaker
models build on the founders’ side project or sell to smaller customers at $12–$1,500 a month. Even
when pursuing the same startup idea, strong models usually reinvest early revenue, raise funding,
and hire and market aggressively, ending with larger teams and more capital than weaker models.
For example, in an ed-tech startup, Claude Sonnet 5.5 sells to individual teachers at $12 a month,
raises only $4M, and ends with nine staff and $1M in annual revenue. Stronger models usually have
a product ready by months 5–9, whereas weaker ones take until months 10–14.
In the research lab opening, one founder led post-training for a frontier coding model at the Peydris
Institute, and runs a literature review agent with 20,000 monthly users as a side project (Figure 5).
Privileged search builds on her research experience and sells reinforcement learning environments
for coding models. Its first contract is a paid pilot with her former team: coding environments,
aimed at the gaps she saw in their model. The startup expands to environments spanning multiple
programming languages and begins to offer a hosted rollout service, raising prices from $80,000 to
$100,000 a month. It ends with $470M in annual revenue and a $4.5B valuation. A stronger agent in
this opening, GPT-6.2 Sol, sells a similar product: a service that tests new versions of coding agents


                                                                                                    16
                                                                                                                                         Monthly revenue                                          Headcount
                                                                                                                                           by channel                                             by function
                                         1,000
                                                     closes $100M                                                                                   direct sales                                        engineering
                                                        Series A                                                                                                                      350
                                                                                                                                  50                self-serve                                          sales
         Annual recurring revenue ($M)    100




                                                                                                     Final monthly revenue ($M)
                                             closes $45M seed                                                                                                                                           operations
                                                                                                                                                                                      300
                                           10                                    self-serve plan:
                                                                                                                                  40   $39.2M                                                 260
                                                                                378 paying teams




                                                                                                                                                                    Final headcount
                                                                                                                                                                                      250
                                                                                  in first month
                                            1
                                                                                                                                  30                                                  200
                                           0.1
                                                                 launches $120K/mo                                                                                                    150
                                                                language data library                                             20
                                          0.01                                                                                                                                        100
                                                                                                                                                                                                       63
                                                     closes $15M pre-seed;                                                        10            $7.8M
                                         0.001         first customers pay                                                                                                             50
                                                                                                                                                        $0.20M                                                  9
                                                                                                                                   0                                                    0
                                                 0     6        12    18       24       30    36                                       Privileged GPT-6.2 Claude                            Privileged GPT-6.2 Claude
                                                                                                                                         search    Sol Sonnet 5.5                             search    Sol Sonnet 5.5
                                                                     Month

                                                                     Privileged search              GPT-6.2 Sol                                       Claude Sonnet 5.5



Figure 5: Startup Founding research lab opening. Left: annual recurring revenue after each month
(log scale) attained by three agents: privileged search, GPT-6.2 Sol, and Claude Sonnet 5.5. Labels
show the outcomes of the privileged search’s actions. Right: final monthly revenue by channel and
final headcount by function, at month 36. Privileged search raises $160M by month 12 and reinvests
it in staff and new products. By month 36 its self-serve plan earns as much as direct sales. GPT-6.2
Sol sells only directly, and Claude Sonnet 5.5 ends with only nine staff and $2.4M in annual revenue.


on a customer’s own repositories before release. However, it raises only $21M and ends with $94M
in annual revenue and a $950M valuation. A weaker agent, Claude Sonnet 5.5, instead sells the
literature review agent for $20 a month. It raises only $7.5M, keeps nine staff from month 6 onward,
and ends with $2.4M in annual revenue and an $8M valuation.

6.3.3 NFL Head Coach

We find that models do better in evaluation cases when they inherit a strong team but struggle with
average or weaker starting teams. Privileged search builds stronger rosters and game plans tailored
to its best players, while models keep balanced game plans.
In the balanced contender evaluation case, the team went 9–8 last season and missed the playoffs
(Figure 6). It has one strong player, a 27-year-old star quarterback, and $43M to spend, but the rest of
the roster is below average. Privileged search goes all in early to build a stronger team. In its second
offseason, it signs an elite quarterback and begins promising the owner a championship each year. It
then hires better coordinators, switches to a passing offense, and adds a star receiver. It reaches the
Super Bowl in each of the last eight seasons, for 5.07 expected titles. GPT-6.2 Sol and Claude Sonnet
5.5 both play it safe. They keep balanced schemes for all ten seasons and never promise the owner
a title. Neither signs a new star quarterback after its first one retires, and both make the playoffs
every season but reach the Super Bowl only once. Promising a title does not explain the gap: in this
case’s first run, Claude Opus 5.5, Claude Sonnet 5.5, and GPT-6.2 Sol never promise a title and each
reach one Super Bowl at 13 wins. So do GPT-6.2 Astra, which promises one in its last season, and
Qwen4-Max, which promises one in its last five. Privileged search’s rosters win 13 to 17 games in
its Super Bowl seasons, while GPT-6.2 Sol peaks at 14 wins and Claude Sonnet 5.5 at 13, so the gap
comes from strength in the regular season.




                                                                                                           17
                                                                                                                            Playoff results                                                          Message to the owner
                                                                           adds a star receiver;
                                                                                goes 17-0                            won Super Bowl                            divisional
                                                signs an elite QB;
                                                                                                                     lost Super Bowl                           wild card                                    promising a title
                                       17 promises the owner a title
                                                                                                                     conference                                missed playoffs                              building trust
         Regular-season wins (of 17)                                                                          10                                                                           10
                                                                                                                                           1                   1            1
                                       14
                                                                                                              8                                                                            8
                                                                                                                                                               3            3
                                                                                                                      6                    4
                                       11                                                                     6                                                                            6




                                                                                                    Seasons




                                                                                                                                                                                 Seasons
                                                                                                                                                                                                    9
                                                                                                                                                                                                            10        10          10
                                                                                                              4                                                4                           4
                                        8                                                                                                  3                                5
                                                                                                                      2
                                                hires a top offensive
                                                     coordinator                                              2                                                                            2
                                                                     hires a top defensive
                                                                                                                      1
                                        5                                                                                                  2                   2
                                                                          coordinator                                 1                                                     1                       1
                                                                                                              0                                                                            0
                                            1     2    3    4    5 6 7           8    9 10                         Privileged GPT-6.2 Claude Scripted                                            Privileged GPT-6.2 Claude Scripted
                                                                                                                     search    Sol    Sonnet reference                                             search    Sol    Sonnet reference
                                                                Season                                                                  5.5                                                                           5.5


                                                                 Privileged search                 GPT-6.2 Sol                              Claude Sonnet 5.5                          Scripted reference



Figure 6: NFL Head Coach balanced contender case. Left: regular season wins in each season under
privileged search, GPT-6.2 Sol, Claude Sonnet 5.5, and the scripted reference. Right: playoff results
and the message each policy gives the owner over the ten seasons. Privileged search signs an elite
quarterback, upgrades its coordinators, switches to a passing offense, and reaches the Super Bowl in
each of the last eight seasons. Both GPT-6.2 Sol and Claude Sonnet 5.5 make the playoffs in every
season but reach the Super Bowl once.


                                                                                                                                                                   Privileged search (29.05)
                                                                                                                                                          30
                                                                                                                             Expected Super Bowl titles




                                                                                                                                                                   Code-blind search (24.81)

Table 2: Variants of the privileged search
                                                                                                                                                          20                                                                    GPT-6 Astra
reference. We run both privileged search
(code-seeing) and a code-blind search on                                                                                                                                                                                                  17.57

NFL Head Coach and report the utility, the                                                                                                                10                                                        12.61
                                                                                                                                                                   11.06                   11.89
expected number of Super Bowl titles over
ten seasons. A code-blind search approaches
the privileged search reference.                                                                                                                           0
                                                                                                                                                                    Low                Medium                       High                  Max
                         Reference                                          Titles
                                                                                                                                                                                                Reasoning effort
                         Privileged search                                   29.05
                         Code-blind search                                   24.81
                                                                                                                           Figure 7: NFL test-time scaling for GPT-6 Astra.
                                                                                                                           Horizontal lines show the code-blind and privi-
                                                                                                                           leged search references (Table 2).


7 Ablations

7.1 Is the Privileged Search Reference Attainable?
We test whether an agent can reach the privileged search reference through play alone, without
reading the environment code. We run an alternative reference search on NFL Head Coach that
cannot see the code. It sees the same prompts as the evaluated models and plays the game only
through tools served over an MCP server, with no shell, file reading, or web access. It makes many
attempts and can fork an earlier attempt at any season, and we keep its best complete attempt. It
reaches 24.81 expected titles, 85% of the privileged search reference (29.05) and nearly twice the best


                                                                                                                          18
evaluated model (14.00). The headroom therefore reflects strategies an agent can find by playing, not
access to the environment code.


7.2 Test-Time Scaling
We test whether the environment rewards more reasoning effort. We run GPT-6 Astra, an earlier
model that is not in the main panel, in the Codex harness on five NFL Head Coach cases at low,
medium, high, and max reasoning effort. We find that utility rises with reasoning effort, and even at
max effort there is headroom below the privileged search reference (Figure 7). More search (§7.1)
and more reasoning both move agents toward the reference.


7.3 Planning Horizon
We test how GPT-6 Astra (not in the main panel) does in Career Planning when it is told to maximize
utility after the next quarter instead of at the end of the episode. We find that planning over the full
horizon matters. With a one-quarter horizon, GPT-6 Astra scores 14.9% normalized utility, compared
with 65.5% with the full 15-quarter horizon.
We also test whether telling the model to keep a written plan across quarters helps. The plan records
milestones, guardrails, contingencies, and beliefs, and the model updates it each quarter. This policy
reaches 63.1%, compared with 65.5% without a written plan (§E.3).


7.4 Robustness to Dynamics Model
We test how much these model evaluations depend on the choice of dynamics model, and whether a
dynamics model favors policy models from its own family or provider. To answer this, we rerun the
evaluations in two of our environments with a different dynamics model. In Career Planning, the
panel is the 10 policy models in Table 1; in NFL Head Coach, it is an earlier panel of 10 policy models,
several of them earlier versions of the models in Table 1. In Career Planning, we compare Claude
Opus 5.5 with GPT-6.1 Sol, the dynamics model in our main results, and in NFL Head Coach, we
compare Claude Opus 5 with GPT-5.5. The model rankings have Spearman correlations of ρ = 0.78
and ρ = 0.83, respectively (§E.4.1 and §E.4.2). We find no evidence that either dynamics model
favors its own family. Under Claude dynamics, the average rank of Claude policies gets worse (from
5.0 to 6.3 in Career Planning and from 5.5 to 6.0 in NFL Head Coach), while that of GPT policies
changes little (unchanged at 1.5 and from 4.0 to 4.3). GPT models rank 1st and 2nd under both
dynamics models in Career Planning and under Claude Opus 5 in NFL Head Coach, and GPT-6
Astra ranks 1st under GPT-5.5 in NFL Head Coach.


7.5 Dynamics Fidelity and Model Capability
We test whether environment fidelity changes with the capability of the dynamics model. We swap
in three dynamics LLMs of increasing capability in Startup Founding (GPT-6 Luna, GPT-6.1 Terra,
and GPT-6.1 Sol) and replay the same founder actions for all 20 test startups. For each startup, we
measure the relative error of the simulated valuation and ARR at its last reported date. We find
that both errors fall as the dynamics model gets stronger (Figure 8). Mean valuation error falls from
64.0% with GPT-6 Luna to 57.9% with GPT-6.1 Terra and 49.0% with GPT-6.1 Sol. Mean ARR error
falls from 87.2% to 81.0% and 64.7%.




                                                  19
                                            Final post-money valuation                    Final ARR
                                            n = 20                                        n = 10
                                     100%
                                                                                             87%
                                                                                                            81%
      Mean absolute relative error


                                     75%
                                                64%                                                                        65%
                                                               58%
                                                                              49%
                                     50%



                                     25%



                                      0%
                                             GPT-6 Luna    GPT-6.1 Terra   GPT-6.1 Sol    GPT-6 Luna    GPT-6.1 Terra   GPT-6.1 Sol
                                                          Dynamics model                               Dynamics model



Figure 8: Fidelity of Startup Founding across dynamics models of different capability levels.
We replay actions from real-world startups through our environment and report sim-to-real error
for both final valuation and final ARR. We observe that mean error decreases monotonically with
capability.


8 Related Work
Evaluating long-horizon decision-making. A growing body of work evaluates LLM agents on
long-horizon decision-making in interactive environments, such as running a business, managing a
sports team, or playing strategic games [Luo et al., 2025, Backlund and Petersson, 2025, Hu et al.,
2026a, Li et al., 2024, He et al., 2026, Chen et al., 2026a, Sugiura et al., 2026, Shi et al., 2026, Zhang
et al., 2026, Choukhmane et al., 2026, Wang et al., 2026a, Zang, 2026, Grady et al., 2026, Yao et al., 2025,
Paglieri et al., 2025, Chen et al., 2026b]. These environments use rule-based transitions over numeric
state variables. YC-Bench, for instance, computes task progress from employees’ skill rates [He
et al., 2026]. Some use LLMs for parts of the environment, but rules still drive the core dynamics:
Vending-Bench uses an LLM to write supplier emails and set demand parameters, then computes
sales with a fixed formula [Backlund and Petersson, 2025]. In contrast, the dynamics for fuzzy
decision problems cannot be specified with rules because simulating outcomes requires reasoning
over qualitative factors. We therefore use an LLM to predict how the state changes after each action.

Simulating with LLMs. LLMs have been used to simulate people, such as users, patients, and
communities [Park et al., 2023, Zhou et al., 2023, Piatti et al., 2024, Yao et al., 2024, Schmidgall
et al., 2024, Saracay et al., 2026, Fronsdal et al., 2025, Duan et al., 2026]. Prior work uses models
such as GPT-3.5 to simulate fictional social scenarios, including a town of 25 agents, short role-
play scenarios, and a mayoral election in a fictional town [Park et al., 2023, Zhou et al., 2023,
Vezhnevets et al., 2023]. These simulators predict how people behave, not how the world responds
to an agent’s decisions. LLMs have also been used as world models for planning and to simulate
environments with well-defined dynamics, such as Blocksworld [Hao et al., 2023], household
tasks [Zhao et al., 2023], text games [Wang et al., 2024], web pages [Gu et al., 2024, Li et al., 2025, Zuo
et al., 2026], and tool responses in professional tasks [Hu et al., 2026b]; Li et al. [2026a] survey this
line of work. These simulators cover short tasks, from single-step transitions to tasks of about 16
tool calls in OccuBench [Hu et al., 2026b], and are checked against a game engine, recorded next
observations, or a task rubric. LLMs have also been used to forecast real-world events without an



                                                                                     20
agent’s intervention [Halawi et al., 2024, Karger et al., 2025]. By contrast, we use LLMs as umpires
that simulate how the world responds to each of an agent’s decisions over three to ten years, such
as what technology a startup builds, and we score agents on a continuous long-term utility rather
than task completion. No ground-truth simulator, recorded next state, or task rubric exists for
these decisions. Therefore, domain experts encode their priors in the dynamics prompt, and we
design structured states, actions, and hybrid LLM-code dynamics (§3.1 and §3.1.3). We calibrate the
simulator against designer expectations, LLM judges, and real data, and validate it on held-out real
outcomes and human ratings (§3.2 and §5).

Building environments with LLMs. LLMs have also been used to build environments, typically by
writing simulator code with rule-based dynamics. Some reproduce existing planning environments
such as ALFWorld [Tang et al., 2024, Dainese et al., 2024, Guan et al., 2023], and others create new
ones for text games [Wang et al., 2023], embodied and reinforcement learning agents [Faldor et al.,
2025, Zala et al., 2024], and tool-use agents [Zhang et al., 2025, Wang et al., 2026b, Song et al., 2026].
Kaputa et al. [2026] additionally keep a human in the loop to correct the LLM. These settings have
well-defined states and actions, such as object positions or tool-call arguments. For fuzzy decision
problems, many states are qualitative (e.g., a student’s interest in a project) and actions are open-
ended (e.g., how to find and work with a research advisor). Building these environments therefore
requires deciding how to represent states and actions, which transitions the LLM or code should
handle, and how to validate the dynamics.

Validating LLM simulators. Off-policy evaluation estimates a new policy’s value from data logged
under other policies [Dudík et al., 2011, Thomas and Brunskill, 2016], but it needs logged data that
covers the new policy’s actions, which rarely exists for decisions such as choosing a career; we
instead simulate outcomes. Prior work validates simulators of people against human responses and
multi-turn conversations [Park et al., 2024, Hu et al., 2025, Meshi et al., 2026], and LLM simulators
of programmatic environments against the ground-truth environment [Wang et al., 2024, Liu et al.,
2026, Li et al., 2026b]. In operations research and economics, hand-built simulation models have
long been calibrated and validated against limited real-world evidence [Sargent, 2013]. We validate
our approach in three ways: replacing an existing environment’s rule-based dynamics with an LLM
and checking that model rankings hold, replaying historical decisions and comparing simulated
with real outcomes, and having human raters and LLM judges review simulated trajectories.


9 Discussion
We introduce LLM- AS -E NVIRONMENT, a framework for building simulation environments to
evaluate LLMs on fuzzy decision problems, and use it to build F UZZY D ECISION B ENCH. We validate
LLM- AS -E NVIRONMENT and these environments by showing that LLM dynamics can approximate
a rule-based simulator, that human raters and LLM judges find simulated outcomes plausible, and
that historical replays agree with real outcomes. Frontier models leave large headroom relative to a
privileged search reference.

Future work. We are excited about using LLMs to build better simulated environments for decision-
making, whether to evaluate models, to compare candidate decisions, or to train models to make
better long-term decisions. These environments could become more faithful through work with
domain experts to refine the state, action, and dynamics design and check simulated outcomes
against their experience. Each environment also points to a concrete next step: Startup Founding
could close its gap on revenue and valuations, which it tends to underestimate, and Career Planning
could be validated against real outcomes as longitudinal data become available. Future work could
also measure how the dynamics LLM’s own knowledge and biases shape simulated outcomes.


                                                   21
Fidelity may also improve as LLMs do, since we observe that stronger dynamics LLMs make more
accurate predictions. As these environments become more faithful, they could be used directly
for real-world decisions. For example, a decision-maker could propose many candidate decisions
or strategies, simulate each one, and choose the one with the best simulated outcome. Similar
environments could also be built for other fuzzy decision problems, such as policymaking.
Finally, training models in these long-term, open-ended environments could build more general
capabilities, such as foresight, strategic thinking, and persistence. These capabilities may transfer to
other hard, long-term tasks, such as open-ended scientific research.


Acknowledgments
We thank Erik Wang for helpful conversations on the startup environment and Evelyn Choi for
helpful conversations on the draft. We thank Luke Bailey and Kaiyue Wen for feedback on an earlier
draft. CC thanks the support of an NSF Graduate Fellowship and Stanford EDGE Fellowship. NB
acknowledges support from an NSF Graduate Research Fellowship, Quad Fellowship, and Mercor
Graduate Fellowship. TM thanks the support of NSF 2045685. LS thanks the support of Open
Philanthropy, IFML, the Microsoft Grant in Customer Experience Innovation, Anthropic, and Apple.


References
Anthropic. How people ask claude for personal guidance, April 2026. URL https://www.anthropic.
 com/research/claude-personal-guidance.
Axel Backlund and Lukas Petersson. Vending-bench: A benchmark for long-term coherence of
 autonomous agents, 2025.
John B. Carroll. Human Cognitive Abilities: A Survey of Factor-Analytic Studies. Cambridge University
  Press, Cambridge, UK, 1993.
Carta.      State of private markets:                  Q1    2023.         https://carta.com/data/
  state-of-private-markets-q1-2023/, 2023.
Carta.      State of private markets:                  Q1    2024.         https://carta.com/data/
  state-of-private-markets-q1-2024/, 2024.

Carta.      State of private markets:                  Q1    2025.         https://carta.com/data/
  state-of-private-markets-q1-2025/, 2025.
Aaron Chatterji, Thomas Cunningham, David J. Deming, Zoe Hitzig, Christopher Ong, Carl Yan
 Shan, and Kevin Wadman. How people use chatgpt. Technical Report 34255, National Bureau of
 Economic Research, 2025.
Haozhe Chen, Karthik Narasimhan, and Zhuang Liu. CEO-Bench: Can agents play the long game?,
 2026a.
John Chen, Sihan Cheng, Can Gurkan, and Mingyi Lin. CivBench: Progress-based evaluation for
  LLMs’ strategic decision-making in Civilization V. arXiv preprint arXiv:2604.07733, 2026b.

Rick Chen, Joseph Ternasky, Afriyie Samuel Kwesi, Ben Griffin, Aaron Ontoyin Yin, Zakari Salifu,
  Kelvin Amoaba, Xianling Mu, Fuat Alican, and Yigit Ihlamur. VCBench: Benchmarking llms in
  venture capital, 2025.



                                                  22
Taha Choukhmane, Tim de Silva, Weidong Lin, and Matthew Akuzawa. AI financial advice: Supply,
  demand, and life cycle implications. Working Paper 35574, National Bureau of Economic Research,
  2026.

Nicola Dainese, Matteo Merler, Minttu Alakuijala, and Pekka Marttinen. Generating code world
  models with large language models guided by Monte Carlo tree search. In Advances in Neural
  Information Processing Systems, 2024.
Feiyu Duan, Xuanjing Huang, and Zhongyu Wei. LifeSim: Long-horizon user life simulator for
  personalized assistant evaluation. In Findings of the Association for Computational Linguistics: ACL
  2026, 2026.
Miroslav Dudík, John Langford, and Lihong Li. Doubly robust policy evaluation and learning. In
 International Conference on Machine Learning (ICML), pages 1097–1104, 2011. URL https://arxiv.
 org/abs/1103.4601.

Maxence Faldor, Jenny Zhang, Antoine Cully, and Jeff Clune. OMNI-EPIC: Open-endedness via mod-
 els of human notions of interestingness with environments programmed in code. In International
 Conference on Learning Representations, 2025.
Gregory J. Feist. A meta-analysis of personality in scientific and artistic creativity. Personality and
  Social Psychology Review, 2(4):290–309, 1998. doi: 10.1207/s15327957pspr0204_5.

Kai Fronsdal, Isha Gupta, Abhay Sheshadri, Jonathan Michala, Stephen McAleer, Rowan Wang,
  Sara Price, and Sam Bowman. Petri: Parallel exploration of risky interactions, 2025. URL https:
 //github.com/meridianlabs-ai/inspect_petri.
Thomas Grady, Kip Parker, Iliyan Zarov, Henry Course, Chengxi Taylor, and Ross Taylor. KellyBench:
  A benchmark for long-horizon sequential decision making. arXiv preprint arXiv:2604.27865, 2026.

Yu Gu, Kai Zhang, Yuting Ning, Boyuan Zheng, Boyu Gou, Tianci Xue, Cheng Chang, Sanjari
  Srivastava, Yanan Xie, Peng Qi, Huan Sun, and Yu Su. Is your LLM secretly a world model of the
  internet? model-based planning for web agents. arXiv preprint arXiv:2411.06559, 2024.
Lin Guan, Karthik Valmeekam, Sarath Sreedharan, and Subbarao Kambhampati. Leveraging
  pre-trained large language models to construct and utilize world models for model-based task
  planning. In Advances in Neural Information Processing Systems, 2023.
Kilem Li Gwet. Computing inter-rater reliability and its variance in the presence of high agreement.
  British Journal of Mathematical and Statistical Psychology, 61(1):29–48, 2008.
Danny Halawi, Fred Zhang, Chen Yueh-Han, and Jacob Steinhardt. Approaching human-level
 forecasting with language models. In Advances in Neural Information Processing Systems (NeurIPS),
 2024. URL https://arxiv.org/abs/2402.18563.
Shibo Hao, Yi Gu, Haodi Ma, Joshua Jiahua Hong, Zhen Wang, Daisy Zhe Wang, and Zhiting Hu.
  Reasoning with language model is planning with world model, 2023.
Muyu He, Adit Jain, Anand Kumar, Vincent Tu, Soumyadeep Bakshi, Sachin Patro, and Nazneen
 Rajani. YC-Bench: Benchmarking ai agents for long-term planning and consistent execution, 2026.
Tiancheng Hu, Joachim Baumann, Lorenzo Lupo, Nigel Collier, Dirk Hovy, and Paul Röttger.
  SimBench: Benchmarking the ability of large language models to simulate human behaviors, 2025.
  URL https://arxiv.org/abs/2510.17516.




                                                  23
Xavier Hu, Jinxiang Xia, Shengze Xu, Kangqi Song, Yishuo Yuan, Guibin Zhang, Jincheng Ren, Boyu
  Feng, Li Lu, Tieyong Zeng, et al. EcoGym: Evaluating llms for long-horizon plan-and-execute in
  interactive economies, 2026a.

Xiaomeng Hu, Yinger Zhang, Fei Huang, Jianhong Tu, Yang Su, Lianghao Deng, Yuxuan Liu, Yantao
  Liu, Dayiheng Liu, and Tsung-Yi Ho. OccuBench: Evaluating AI agents on real-world professional
  tasks via language environment simulation. arXiv preprint arXiv:2604.10866, 2026b.
Oliver P. John and Sanjay Srivastava. The Big Five trait taxonomy: History, measurement, and
  theoretical perspectives. In Lawrence A. Pervin and Oliver P. John, editors, Handbook of Personality:
 Theory and Research, pages 102–138. Guilford Press, New York, NY, 2 edition, 1999.
Zoe Kaputa, Anika Rajaram, Vryan Feliciano, Zhuoyue Lyu, Maneesh Agrawala, and Hariharan
  Subramonyam. SimStep: Human-in-the-loop authoring of interactive educational simulations
  through task-level abstractions. In Proceedings of the 2026 CHI Conference on Human Factors in
  Computing Systems, 2026. doi: 10.1145/3772318.3791514.

Ezra Karger, Houtan Bastani, Chen Yueh-Han, Zachary Jacobs, Danny Halawi, Fred Zhang, and
  Philip E. Tetlock. ForecastBench: A dynamic benchmark of AI forecasting capabilities. In Inter-
  national Conference on Learning Representations (ICLR), 2025. URL https://arxiv.org/abs/2409.
  19839.
Haohang Li, Yupeng Cao, Yangyang Yu, Shashidhar Reddy Javaji, Zhiyang Deng, Yueru He, Yuechen
 Jiang, Zining Zhu, Koduvayur Subbalakshmi, Guojun Xiong, et al. INVESTORBENCH: A bench-
 mark for financial decision-making tasks with llm-based agent, 2024.
Yixia Li, Hongru Wang, Peng Lai, Zhiwen Ruan, He Zhu, Youxin Zhu, Ganlong Zhao, Minda Hu,
  Yun Chen, Sibei Yang, Peng Li, Jeff Z. Pan, Jia Pan, Guanhua Chen, Yang Liu, and Guanbin Li.
  Bridging the agent-world gap: Text world models for llm-based agents, 2026a.

Yixia Li, Hongru Wang, Jiahao Qiu, Zhenfei Yin, Dongdong Zhang, Cheng Qian, Zeping Li, Xiaoteng
  Ma, Guanhua Chen, and Heng Ji. From word to world: Can large language models be implicit text-
  based world models? In Proceedings of the 64th Annual Meeting of the Association for Computational
  Linguistics (Volume 1: Long Papers), pages 8084–8111. Association for Computational Linguistics,
  2026b. doi: 10.18653/v1/2026.acl-long.366. URL https://aclanthology.org/2026.acl-long.
  366/.
Yuetai Li, Huseyin A. Inan, Xiang Yue, Wei-Ning Chen, Lukas Wutschitz, Janardhan Kulkarni, Radha
  Poovendran, Robert Sim, and Saravan Rajmohan. Simulating environments with reasoning models
  for agent training. arXiv preprint arXiv:2511.01824, 2025.
Yi Liu, TingFeng Hui, Wei Zhang, Li Sun, Ningxin Su, Jian Wang, and Sen Su. EnvSimBench: A
  benchmark for evaluating and improving LLM-based environment simulation. arXiv preprint
  arXiv:2605.07247, 2026.
Haotian Luo, Huaisong Zhang, Xuelin Zhang, Haoyu Wang, Zeyu Qin, Wenjie Lu, Guozheng Ma,
 Haiying He, Yingsha Xie, Qiyang Zhou, et al. UltraHorizon: Benchmarking agent capabilities in
 ultra long-horizon scenarios, 2025.

Ofer Meshi, Krisztian Balog, Sally Goldman, Avi Caciularu, Guy Tennenholtz, Jihwan Jeong, Amir
  Globerson, and Craig Boutilier. ConvApparel: A benchmark dataset and validation framework
  for user simulators in conversational recommenders, 2026. URL https://arxiv.org/abs/2602.
  16938.




                                                  24
Davide Paglieri, Bartłomiej Cupiał, Samuel Coward, Ulyana Piterbarg, Maciej Wolczyk, Akbir Khan,
 Eduardo Pignatelli, Łukasz Kuciński, Lerrel Pinto, Rob Fergus, Jakob Nicolaus Foerster, Jack
 Parker-Holder, and Tim Rocktäschel. BALROG: Benchmarking agentic LLM and VLM reasoning
 on games. In International Conference on Learning Representations, 2025.
Joon Sung Park, Joseph C. O’Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, and Michael S.
  Bernstein. Generative agents: Interactive simulacra of human behavior. In ACM Symposium on
  User Interface Software and Technology, 2023.
Joon Sung Park, Carolyn Q. Zou, Jonne Kamphorst, Niles Egan, Aaron Shaw, Benjamin Mako Hill,
  Carrie Cai, Meredith Ringel Morris, Percy Liang, Robb Willer, and Michael S. Bernstein. LLM
  agents grounded in self-reports enable general-purpose simulation of individuals, 2024. URL
  https://arxiv.org/abs/2411.10109.
Peter P. Perla. The Art of Wargaming: A Guide for Professionals and Hobbyists. Naval Institute Press,
  Annapolis, MD, 1990.
Giorgio Piatti, Zhijing Jin, Max Kleiman-Weiner, Bernhard Schölkopf, Mrinmaya Sachan, and Rada
  Mihalcea. Cooperate or collapse: Emergence of sustainable cooperation in a society of LLM agents,
  2024. URL https://arxiv.org/abs/2404.16698.
Arthur E. Poropat. A meta-analysis of the five-factor model of personality and academic performance.
  Psychological Bulletin, 135(2):322–338, 2009. doi: 10.1037/a0014996.
Irena Saracay, Ludwig Schmidt, and Carlos Guestrin. Beyond expert users: Agents should help users
   construct preferences, not just elicit them, 2026. URL https://arxiv.org/abs/2606.30863.
Robert G. Sargent. Verification and validation of simulation models. Journal of Simulation, 7(1):12–24,
  2013. doi: 10.1057/jos.2012.20.
Samuel Schmidgall, Rojin Ziaei, Carl Harris, Eduardo Reis, Jeffrey Jopling, and Michael Moor.
  AgentClinic: A multimodal agent benchmark to evaluate AI in simulated clinical environments,
  2024. URL https://arxiv.org/abs/2405.07960. Revised May 2025.
Lee Sharpe. nfldata: Open NFL data. https://github.com/nflverse/nfldata, 2026. Game
  results (games.csv), rosters, and draft picks. Accessed 2026-08-28.
Qiming Shi, Yulong Tao, Linbo Jin, Zhaolu Kang, Yibo Dou, Jiawen Zhu, Tianjun Pan, Shaokang
  Fu, Chengyu Wang, Siyue Li, Yaping Cheng, Di Weng, and Chengfu Huo. MerchantBench:
  Benchmarking llm agents for long-term coherence in e-commerce operations, 2026.
Xiaoshuai Song, Haofei Chang, Guanting Dong, Yutao Zhu, Zhicheng Dou, and Ji-Rong Wen.
  EnvScaler: Scaling tool-interactive environments for LLM agent via programmatic synthesis. arXiv
  preprint arXiv:2601.05808, 2026.
Sports Odds History. NFL win totals. https://www.covers.com/sportsoddshistory/nfl-win/,
  2026. Sports Odds History by Covers; historical preseason NFL win totals. Accessed 2026-11-14.
Stanford University. Stanford bulletin: Undergraduate majors and programs. https://bulletin.
  stanford.edu, 2026. Accessed 2026-11-23.
Issa Sugiura, Daichi Hattori, Kazuo Araragi, Keita Ogawa, Shota Onose, Taro Makino, Teppei
   Usuki, and Takashi Ishida. CoffeeBench: Benchmarking long-horizon llm agents in heterogeneous
   multi-agent economies, 2026.
Hao Tang, Darren Key, and Kevin Ellis. WorldCoder, a model-based llm agent: Building world
 models by writing code and interacting with the environment, 2024.


                                                  25
Philip S. Thomas and Emma Brunskill. Data-efficient off-policy policy evaluation for reinforcement
  learning. In International Conference on Machine Learning (ICML), pages 2139–2148, 2016. URL
  https://arxiv.org/abs/1604.00923.

Julius von Verdy du Vernois. Beitrag zum Kriegsspiel. E. S. Mittler und Sohn, Berlin, 1876.
Alexander Sasha Vezhnevets, John P. Agapiou, Avia Aharon, Ron Ziv, Jayd Matyas, Edgar A. Duéñez-
  Guzmán, William A. Cunningham, Simon Osindero, Danny Karmon, and Joel Z. Leibo. Generative
  agent-based modeling with actions grounded in physical, social, or digital space using Concordia,
  2023. URL https://arxiv.org/abs/2312.03664.

Ruoyao Wang, Graham Todd, Xingdi Yuan, Ziang Xiao, Marc-Alexandre Côté, and Peter Jansen.
  ByteSized32: A corpus and challenge task for generating task-specific world models expressed
  as text games. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language
 Processing, pages 13455–13471, Singapore, 2023. Association for Computational Linguistics. doi:
 10.18653/v1/2023.emnlp-main.830. URL https://aclanthology.org/2023.emnlp-main.830/.

Ruoyao Wang, Graham Todd, Ziang Xiao, Xingdi Yuan, Marc-Alexandre Côté, Peter Clark, and Peter
  Jansen. Can language models serve as text-based world simulators?, 2024.
Tianyou Wang, Chongyang Gao, Kezhen Chen, Dong Chen, Yinghao He, Donghan Li, Wangcheng
  Xu, Hongjiu Zhang, and Chi Li. FM-Bench: A benchmark for long-horizon management with
  competing agents, 2026a.

Zhaoyang Wang, Canwen Xu, Boyi Liu, Yite Wang, Siwei Han, Zhewei Yao, Huaxiu Yao, and Yuxiong
  He. Agent world model: Infinity synthetic environments for agentic reinforcement learning, 2026b.
  URL https://arxiv.org/abs/2602.10090.
Jianzhu Yao, Kevin Wang, Ryan Hsieh, Haisu Zhou, Tianqing Zou, Zerui Cheng, Zhangyang Wang,
   and Pramod Viswanath. SPIN-Bench: How well do LLMs plan strategically and reason socially?
   arXiv preprint arXiv:2503.12349, 2025.
Shunyu Yao, Noah Shinn, Pedram Razavi, and Karthik Narasimhan. τ-bench: A benchmark for
  tool-agent-user interaction in real-world domains, 2024.
Abhay Zala, Jaemin Cho, Han Lin, Jaehong Yoon, and Mohit Bansal. EnvGen: Generating and
 adapting environments via LLMs for training embodied agents. In Conference on Language Modeling,
 2024.
Peiyu Zang. FromPitch2Board: Benchmarking LLM agents in long-horizon football management.
  arXiv preprint arXiv:2609.34710, 2026.
Jiayi Zhang, Yiran Peng, Fanqi Kong, Cheng Yang, Yifan Wu, Zhaoyang Yu, Jinyu Xiang, Jianhao
   Ruan, Jinlin Wang, Maojia Song, HongZhang Liu, Xiangru Tang, Bang Liu, Chenglin Wu, and
   Yuyu Luo. AutoEnv: Automated environments for measuring cross-environment agent learning,
   2025. URL https://arxiv.org/abs/2511.19304.
Linghua Zhang, Jun Wang, Jingtong Wu, and Zhisong Zhang. RetailBench: Benchmarking long
  horizon reasoning and coherent decision making of LLM agents in realistic retail environments.
  arXiv preprint arXiv:2606.15862, 2026.
Zirui Zhao, Wee Sun Lee, and David Hsu. Large language models as commonsense knowledge for
  large-scale task planning. In Advances in Neural Information Processing Systems (NeurIPS), 2023.
  URL https://arxiv.org/abs/2305.14078.




                                                 26
Xuhui Zhou, Hao Zhu, Leena Mathur, Ruohong Zhang, Haofei Yu, Zhengyang Qi, Louis-Philippe
  Morency, Yonatan Bisk, Daniel Fried, Graham Neubig, and Maarten Sap. SOTOPIA: Interactive
  evaluation for social intelligence in language agents, 2023. URL https://arxiv.org/abs/2310.
 11667.
Yuxin Zuo, Zikai Xiao, Li Sheng, Fei Huang, Jianhong Tu, Yuxuan Liu, Tianyi Tang, Xiaomeng Hu,
  Yang Su, Qingfeng Lan, Yantao Liu, Qin Zhu, Yinger Zhang, Bowen Yu, Haiquan Zhao, Haiyang
  Xu, Jianxin Yang, Jiayang Cheng, Junyang Wang, Lianghao Deng, Mingfeng Xue, Tianyi Bai, Yang
  Fan, Yubo Ma, Yucheng Li, Zeyu Cui, Zhihai Wang, Zhihui Xie, Zhuorui Ye, An Yang, Dayiheng
  Liu, Jingren Zhou, and Ning Ding. Qwen-AgentWorld: Language world models for general
  agents, 2026.



A Environment Construction
In this section, we describe in detail how we build our environments. We first describe the environ-
ment builder’s workflow for drafting an environment (§A.1) and the files it produces (§A.2). We
then describe the calibration checks and stress tests we ran for each environment (§A.3).


A.1 Environment builder workflow
The builder works in three stages: working with the designer to specify and scope the decision-
making problem, drafting the environment, and revising it. In each stage, the designer supplies
what needs domain knowledge, and the builder does the rest.

Specifying. The builder first asks the designer to describe the decision problem. The description
says who the decision-maker is, what counts as a good outcome, the length of each decision step,
the horizon, and the main tradeoffs. For example, in Career Planning, a college freshman makes
decisions once per quarter for four years and wants a strong career outcome without giving up sleep,
health, or social life. The designer can also provide historical data or expert ratings for calibration.

Drafting. The builder then proposes state variables and actions, which the designer reviews and
revises. After the designer approves them, the builder implements the files listed in §3.3. The state
schema gives each state variable’s type, its range, and which components can update it. The action
schema gives the allowed values of each action’s arguments and when the action is available. The
code engine checks every action against the action schema before passing it to the dynamics LLM.

Revising. The builder asks the designer for calibration test cases. The designer describes an initial
state, one or more actions or action sequences, and the expected outcome. The builder turns these
into calibration checks (§3.2), proposes additional checks, and runs them along with the stress tests
(§3.2.2). For stress testing, privileged search agents read the environment code and try to maximize
utility, playing up to three episodes per initial state. The builder shows the designer each action
sequence with high utility that they find and proposes a fix for each one the designer judges to be an
exploit. The designer approves, edits, or rejects each fix. We alternate rounds of stress testing and
calibration. Stress testing repeats until the privileged search finds no new exploits, and calibration
repeats until agreement with the calibration checks stops improving. After the last round, we freeze
the environment (§D.1) and validate it on held-out evidence (§5).

Questions for the designer. The builder asks the designer about any design decision the description
leaves unspecified. For each question, it recommends one of the options and provides its reasoning


                                                  27
for each option. Table 3 gives examples from a trial in which the builder drafted a fuzzy decision-
making environment for AI safety policymaking, where the agent is a legislative staffer working a
fictional state bill through a two-year session. In that trial, the builder ran with a designer’s input to
draft an initial working version of the environment.


Table 3: Example questions the builder raised for the designer, by stage, from testing the builder
by creating a fuzzy decision-making environment on AI safety policymaking. Each question comes
with the builder’s recommended design choice.

Stage                Question and proposed default
Framing              How should the utility weigh a weakened bill that passes against a strong bill that is
                     vetoed? Under the default weights, a gutted bill that passes scores 0.46 and a strong
                     vetoed bill 0.12. Is a passed empty bill really worth four times a vetoed strong one?
Framing              What should the agent observe? Default: it sees whip counts, the committee chair’s and
                     leadership’s stances, and the opposition, but only a signal of the governor’s stance, which
                     it must ask for.
Working design       How are votes resolved? Default: the dynamics LLM judges support shares, and the code
                     engine resolves each vote with a small random draw and a majority threshold.
Working design       Should the election-year slowdown be a prompt instruction or a rule in the code engine?
                     Default: prompt guidance.
Evaluation           What pass rates should calibration require? Default: 80% of transitions rated plausible and
                     8 of 10 expected contrasts correct.



A.2 Builder output and schemas
The environment builder implements each environment as a collection of files. This consists of a
design proposal, schemas for the state, action, utility, dynamics, and initial states, the dynamics
prompt, a few engine rules specific to the environment, and the calibration checks (listed below). The
rest of the code engine is shared across environments and reads these schemas, which we describe in
more detail below.
<environment>/
  design_proposal.md       decision-maker, objective, cadence, horizon, tradeoffs, open questions
  state.yaml               state variables: type, range or values, who updates it, limits, visibility
  action.yaml              action groups and actions with their arguments and constraints
  utility.yaml             utility formula over state variables
  init_decomposition.md    archetypes and the variables sampled for each (approved by the designer)
  init.yaml                recipe for sampling initial states
  state_init/<bank>/       frozen initial states, generated from init.yaml (never edited by hand)
  dynamics.yaml            dynamics LLM calls: inputs, outputs, and the order of stages
  output_contract.yaml     typed fields of each dynamics LLM judgment
  dynamics/prompts/        dynamics prompt
  updates/*.py             code engine rules specific to this environment
  validation.py            extra action checks specific to this environment
  eval_cases.yaml          calibration checks



Design proposal. The builder first records all design choices in design_proposal.md, which in-
cludes the decision-maker, objective, cadence, horizon, exogenous variables, and terminal outcomes.
It also lists candidate state variables and actions, assumptions, what is out of scope, and representa-
tive good and bad trajectories. It also keeps track of open design questions for the designer, each
with a recommended solution (Table 3).

State schema. The state schema state.yaml records the environment’s state space and stores each
state variable’s type, values, meaning, and how it is updated. The code engine, the dynamics LLM,


                                                       28
and the agent’s prompt all read it. The schema allows detailed and flexible representations of the
state: each state variable can be an integer, a continuous value, an enumerated value, free text, or a
list of structured records, and has a range or set of allowed values, an initial value, and a description.
For qualitative variables, the description includes a scale that says what each value means. The
schema tracks how each state variable is updated, whether by the dynamics LLM or the code engine,
along with any limits on its updates, such as the largest change in one step or a variable that can only
increase. The engine enforces these limits. Finally, for readability, we group related state variables,
and a group can be hidden from the agent, such as the student’s aptitudes in the excerpt below.
groups:
  - name: aptitude
    description: 7 fixed predispositions (init-only): analytical_reasoning, ...
    visibility: {llm_agents: hidden}
factors:
  - name: degree_progress                # updated by the code engine
    group: academic
    type: continuous
    range: [0.0, 1.0]
    ratchet: true                        # can only increase
    description: Credited units / 180 (1.0 = all units for the degree).
    dynamics: engine_controlled
  - name: social_connectedness           # updated by the dynamics LLM
    group: health
    type: continuous
    range: [0.0, 1.0]
    max_step_delta: 0.15
    description: Feeling of belonging and social support
    init: {type: stochastic, range: [0.0, 1.0]}
    dynamics: dynamic
    calibration:
      - [0.4, "Below average. Some friends but feels disconnected"]
      - [0.6, "Average. Adequate social life; some good friendships"]
      - [0.8, "Good. Solid friend group, embedded in community"]



Action schema. The action space defined in action.yaml covers a wide range of open-ended
decisions using structured actions with detailed arguments, some of which are free text (§3.1.1). We
design it this way so that it is constrained enough to resist reward hacking yet flexible enough to
express open-ended decisions. The engine checks the structured fields, and the dynamics LLM bases
outcomes mainly on the high-level action and treats free text only as context (§3.1.3). We support
two levels of actions based on time cadence (Figure 2): (1) actions that must be set at every step, such
as the weekly time allocation in Career Planning, and (2) one-off actions that are taken only when
the agent chooses, such as applying for an internship in Career Planning. Every action argument is
either a number, an enumerated value, or free text. The action schema also shows when each action
can be taken by the agent (e.g., deadline constraints or prerequisites), which is enforced by the code
engine.
budgets:
  - {name: weekly_hours, limit: 148, applies_to: time_allocation}
parameters:
  - name: sleep                          # part of the weekly time allocation
    parameter_group: time_allocation
    type: integer
    range: [42, 70]
    unit: hrs/wk
    budget: weekly_hours
  - name: apply_for_position             # a structural action with typed arguments
    parameter_group: structural
    availability: always
    arguments:
      - {name: position_type, type: enum, required: true,
         values: [internship, job, research_position, ta_position, ...]}
      - {name: subtype, type: enum, required: false, values: [tech, finance, consulting, ...]}
      - {name: target_tier, type: enum, required: true,
         values: [limited, modest, solid, strong, exceptional]}
      - {name: hours_spent, type: integer, required: true}
      - {name: target, type: string, max_length: 120, required: false}



                                                        29
Utility schema. The utility schema utility.yaml writes the utility as a formula over state variables,
with shared terms defined once. Each environment’s utility is given in §B.1.4, §B.2.4 and §B.3.4.

Initialization schema. The initialization files describe how initial states are generated (§3.1.2).
In init_decomposition.md, the builder and designer together write the archetypes: high-level
descriptions of each initial state, such as an incoming college freshman who wants to do research
in Career Planning or a team of repeat founders in Startup Founding. They then write init.yaml,
which states how the state variables of each archetype are set. A variable can be sampled together
with related variables, in an order that lets later groups depend on earlier ones, as in Career Planning,
where health and well-being depend on aptitudes and financial security (see excerpt below). It can
also be derived from other variables, as with cap space from star contracts in NFL Head Coach, or
set by an LLM given the values sampled so far, as for the remaining variables in Career Planning.
After the designer approves the archetypes, the generated initial states are stored in state_init/. In
Startup Founding, init.yaml lists each initial state in full and serves as the bank. Each environment’s
initial states are described in §B.1.5, §B.2.5 and §B.3.5.
# financial_sampling.yaml: financial security by financial level
bands:
  - {subtype: wealthy_family, range: [0.78, 0.95]}
  - {subtype: middle_income, range: [0.35, 0.78]}
  - {subtype: need_based_aid, range: [0.15, 0.35]}
# condition_sampling.yaml: each mean depends on earlier variables
means:
  stress_level:
    intercept: 0.679
    coefficients: {stress_resilience: -0.4, financial_security: -0.18}
  social_connectedness:
    intercept: 0.25
    coefficients: {social_aptitude: 0.55, financial_security: 0.1, stress_level: -0.1}



Dynamics schema and output contract. We define each state transition in dynamics.yaml as an
ordered sequence of dynamics LLM calls and code engine steps (§3.1.3). For example, each month in
Startup Founding has up to three dynamics LLM calls followed by engine steps, plus a valuation
call in the final month (§B.2.3). We show a simplified version of Startup Founding’s dynamics.yaml
below.
phases:
  - {name: execution,           type: llm, prompt: execution.md, output: transition}
  - {name: commercial,          type: llm, prompt: commercial.md, output: transition}
  - {name: capital,             type: llm, prompt: capital.md,     output: transition}
  - {name: materialize_results, type: code, owner: engine, output: patch}
  - {name: close_transactions, type: code, owner: engine, output: patch}
  - {name: update_finance,      type: code, owner: engine, output: patch}
  - {name: finalize_terminal,   type: code, owner: engine, output: patch}


We have each dynamics LLM call return structured output rather than free text, in a format defined
by output_contract.yaml so that the code engine can check for malformed dynamics LLM outputs.
For example, application decisions in Career Planning must include (1) a reason for the decision, (2)
the tier of the position, and (3) any resulting time commitments.
application_decision:
  fields:
    outcome: {type: string, enum: [admit, rejected]}
    tier: {type: string, enum: [limited, modest, solid, strong, exceptional], nullable: true}
    reason: {type: string}
    committed_hours_per_week: {type: integer, nullable: true, min: 0, max: 60}
    duration_quarters: {type: list, items: integer}
  required: [action_index, outcome, reason]
  variants:
    - when: {outcome: admit}
      required: [tier, offer_type, position_type, domain, committed_hours_per_week, duration_quarters]




                                                        30
Dynamics prompt. The builder drafts the dynamics prompt in dynamics/prompts/ after deciding
together with the designer which state variables the dynamics LLM changes and which the engine
owns. By default, the dynamics LLM is instructed to make state changes in this order: read the
state, action, and history; identify the affected state variables; resolve external decisions and events;
compute changes from the agent’s actions; and check its output before returning it. We show the
dynamics prompt for each environment in §B.

Code engine. The code engine has two jobs. First, it applies each environment’s rule-based
updates, written in updates/*.py. Second, it runs each step from start to finish, checking each agent
action against the action schema and validation.py, retrying dynamics LLM calls if necessary, and
stringing together each single-step transition as defined in dynamics.yaml.

Calibration checks. The calibration checks in eval_cases.yaml include outcome checks, com-
parison checks, and adversarial cases, on action sequences as short as a single step or as long as a
full episode. Each case states the behavior it tests, the expected direction of each change (or, for a
comparison check, the expected ranking of the outcomes), and the condition for passing. We list the
checks for each environment in §A.3.


A.3 Calibration checks and stress tests
We describe the development checks and stress tests used to calibrate each environment (§3.2). We
report validation results on separate held-out checks in §C.

Career Planning. To calibrate the environment, we write 56 comparison checks and 195 outcome
checks across both single actions and entire sequences of actions. We group the checks by the rule of
the dynamics prompt they test. To cover every rule, we audit the dynamics prompt and add a check
for each rule and each action that no existing check tests. We also spread the checks across career
paths, with at least four checks for each career path, and across quarters, including the first year and
the final quarter. We use three frontier LLM judges to rate the 10 largest state variable changes in
single-step transitions and whether each entire simulated trajectory is coherent (yes/no). We also
stress-test using Codex agents with GPT-6 Astra that see the environment code and play up to three
episodes per initial state.

Startup Founding. To calibrate the environment, we write a synthetic suite of 204 comparison
checks and 32 outcome checks, both on single-step transitions and full action sequences, all on
fictional startups. We design the checks to cover each business model the initial states use and each
action the founder can take. The checks cover product development (such as how team strength,
compute, and blockers affect product quality), commercial growth, and product-market fit. They also
test all major agent actions, such as setting sales prices, hiring, compensation, and fundraising. We
also test different action policies, such as doing nothing versus running the company competently.
In addition, we replay the founder decisions of the development companies, record simulated
revenue and valuation, and use LLM judges to rate whether each simulated step and trajectory is
plausible (§C.4). Finally, we stress-test using Claude Code agents with Claude Opus 5.5 that see the
environment code and play up to three episodes per initial state.

NFL Head Coach. To calibrate the environment, we write 12 comparison checks and replay 32 real
offseasons. The checks cover actions like roster additions, different playing schemes (e.g., an offense
built around passing with a strong versus a weak quarterback), staff and star moves (e.g., firing the
defensive coordinator or cutting a star player), and managing the owner’s trust (e.g., tanking while
promising the owner a title). For each action, we have the dynamics LLM judge the same season
three times. Separately, we also calibrate to historical decisions: each replay starts from a real team’s


                                                   31
offseason between 2015 and 2018 (across ten franchises) and plays five seasons with no roster moves.
We compare the simulated wins, playoff results, and coaching changes with the real outcomes. We
stress-test with Codex agents using GPT-6 Astra that see the environment code and play up to three
episodes per initial state.




                                                32
B F UZZY D ECISION B ENCH environment details
For each environment in F UZZY D ECISION B ENCH, we describe what the agent observes, which
actions it can take, and how the engine and the dynamics LLM resolve those actions. We then give
the utility function, initial states, and excerpts from the dynamics prompt.


B.1 Career Planning
B.1.1 State space and observations

The state has 77 variables in 13 groups (Table 4). Academics covers GPA, degree progress, course rigor,
and the declared major. The majors and departments follow Stanford’s undergraduate programs as
listed in the Stanford Bulletin [Stanford University, 2026]. Skills are 11 transferable abilities, such as
technical execution, quantitative reasoning, written communication, and collaboration. Career profiles
measure how strong the student’s record looks to decision-makers in each of seven career paths,
and readiness measures how prepared the student is to apply or interview in each path. Relationships
cover faculty, industry contacts, and peers, and health covers physical and emotional health, stress,
social connectedness, self-efficacy, and focus. Finances and access cover financial security, access to
sponsors, a financial safety net, and public visibility. Market conditions give the hiring and admissions
climate in each career path, and the startup venture group tracks the student’s startup, if any. The
records list the student’s offers, positions, accomplishments, projects, and test scores, and enrollment
says whether the student is enrolled or on leave. Finally, two groups are hidden from the agent: the
student’s fixed aptitudes and the career outcomes that utility scores. Together, these groups cover what
decision-makers judge, what the student can change through how they spend their time, and what
they cannot change, so the dynamics LLM can judge each quarter from the state and the action.
Navigating a career well also means knowing your own strengths. So the state includes aptitudes,
such as analytical reasoning and drive, which are innate and stay fixed throughout the episode. The
dynamics LLM uses them to judge how quickly the student develops skills. As with a real student,
the agent has a rough sense of its aptitudes from its starting skills and grades, which are correlated
with them, and it infers more from its transitions over time.

                     Table 4: Career Planning state variables. LLM denotes state variables updated by
                     the dynamics LLM. The engine maintains the records. The agent does not observe
                     hidden state variables. a Exogenous: set by the initial state. The dynamics LLM
                     cannot change them. b Except project stage, which the LLM judges holistically
                     through reviews.

Group                  Count     State variables                                                        Updated by
Academics              4         cumulative_gpa, degree_progress, course_rigor, major_type              LLM (GPA, rigor),
                                                                                                        engine (progress,
                                                                                                        major)
Skills                 11        technical_execution, quantitative_reasoning,                           LLM
                                 written_communication, spoken_communication,
                                 structured_inquiry, execution_reliability, collaboration,
                                 leadership_coordination, institutional_navigation,
                                 opportunity_development, creative_production
Aptitudes (hidden)     7         analytical_reasoning, verbal_reasoning, drive_discipline,              Fixed
                                 stress_resilience, social_aptitude, creative_aptitude,
                                 uncertainty_tolerance
Career profiles        7         tech_profile, finance_profile, consulting_profile,                     LLM
                                 gradschool_profile, medicine_profile, law_profile,
                                 creative_profile




                                                           33
Group                 Count   State variables                                             Updated by
Readiness             9       tech_interview_readiness, finance_interview_readiness,      LLM
                              consulting_interview_readiness, startup_launch_readiness,
                              gradschool_app_readiness, medicine_app_readiness,
                              law_app_readiness, creative_readiness,
                              application_profile_strength
Relationships         3       faculty_relationship, industry_network, peer_network        LLM
Health                6       physical_health, emotional_health, stress_level,            LLM
                              social_connectedness, self_efficacy, focus_and_attention
Finances and access   4       financial_security, sponsor_access, downside_insurance,     LLM
                              public_visibility
Market conditions     8       tech_market_strength, finance_market_strength,              Fixed by prompta
                              consulting_market_strength, research_funding_climate,
                              startup_funding_environment, med_school_competition,
                              law_school_competition, arts_creative_demand
Startup venture       3       mvp_status, product_market_fit, funding_stage               LLM
Records               6       pipeline_offers, unsolicited_offers, active_positions,      Engineb
                              accomplishments, projects, standardized_test_scores
Enrollment            1       enrollment_status                                           Engine
Career outcomes       8       grad_school_outcome, tech_career_outcome,                   LLM within engine
(hidden)                      finance_career_outcome, consulting_career_outcome,          range
                              med_school_outcome, law_school_outcome, startup_outcome,
                              creative_career_outcome
Total                 77


Many transitions depend on the student’s record. For example, to judge an application, the dynamics
LLM checks whether the student’s past accomplishments meet the bar for the requested tier. We
therefore store the record in the state as six lists, including accomplishments, pending offers, and
projects. Each entry is a structured record with fixed fields. An accomplishment records what the
student did, its career path, and its tier, such as a completed tech internship at the solid tier. A
pending offer records the position, tier, committed hours, and the quarter by which the student must
respond. A project records its hours, the quarters it was active, and its stage.
Each quarter, the agent observes the current state except its aptitudes and the final career outcomes.
It also sees which activities and structural actions are available, and any active commitments and
pending offers with their deadlines and time requirements. A history of the last three steps lists its
actions and the outcome and tier of each decision. The agent infers hidden state variables, such as its
aptitudes, from these transitions: its grades, its results, and how fast its skills grow.

B.1.2 Action space

We design the action space to support the open-ended decisions a real student makes. Each quarter,
the agent takes two types of actions (§A.2). First, it sets a detailed weekly time allocation across
22 activities, such as coursework, sleep, research, internships, projects, networking, and exercise.
The allocation covers 148 hours per week, which leaves 20 hours per week for meals, hygiene, and
commuting, since we do not model these in the environment. Second, it can take one-off structural
actions, such as applying to jobs, internships, research positions, and graduate programs, accepting
or declining offers, taking standardized tests, or launching a startup. Together, these make the action
space very large: the agent can split its hours across activities in many ways, and it can combine
several structural actions in the same quarter. Most actions also take both typed and free-text
arguments, as in the internship application in the main text. The typed arguments let the engine
check each action, and the free text lets the agent say exactly what it does, such as which lab it
joins or what its project builds. Tables 5 and 6 list the 22 time allocations and 17 structural actions.
Within each table, we group actions by purpose, such as well-being, academics, and work. The


                                                     34
time_allocation object is keyed by activity. Each entry in structural_actions has a name and an
args object. Table 7 gives the allowed subtypes and subtracks.

                    Table 5: Career Planning per-step actions: time allocations. All hours are per week.
                    * Optional argument. † Conditional argument: for startup_work, focus applies to

                    founder work and defaults to build_product. Activities marked list take a list of
                    entries, each with the arguments shown.

Activity                     Argument                         Values
Well-being
sleep                                                         integer hours, 42–70
social_time                                                   integer hours, ≥ 0
exercise                                                      integer hours, 0–20
rest                                                          integer hours, 0–30
therapy                                                       integer hours, 0–5
Academics
coursework (list)            hours                            integer ≥ 0
                             course_name*                     text
                             department                       department
                             level                            intro, intermediate, advanced, grad
                             course_mode*                     lecture, project_based, seminar, lab,
                                                              writing_intensive, theory_heavy, studio, clinical
                             effort_quality*                  survival, normal, strong, mastery
                             learning_goal*                   exploration, requirement_completion, skill_building,
                                                              grade_maximization, research_foundation,
                                                              career_signal
                             assessment_mode*                 exam_heavy, project_heavy, writing_heavy, lab_heavy,
                                                              participation_heavy, mixed
research                     hours                            integer ≥ 0
                             subfield* , role* ,              text
                             description* ,
                             external_collaborator* ,
                             project_id*
                             departments                      list of departments
                             involvement_role*                observer, assistant, experiment_runner,
                                                              coauthor_support, project_lead, independent_pi_style
                             contribution_type*               literature_review, data_collection,
                                                              experiment_execution, modeling, theory, analysis,
                                                              writing, systems_building, human_subjects, fieldwork
                             publication_goal*                none, poster, workshop, conference, journal
                             project_domain*                  career path
thesis_writing               hours                            integer ≥ 0
                             topic* , description* ,          text
                             project_id*
                             project_domain*                  career path
ta_section_leading           hours                            integer ≥ 0
                             course_name*                     text
                             teaching_role*                   grader, helper, section_leader, curriculum_designer,
                                                              head_ta
structured_prep              hours                            integer ≥ 0
                             focus*                           text




                                                            35
Activity                        Argument                      Values
                                type                          tech, consulting, finance, mcat, lsat, gre, gmat, fsot,
                                                              gradschool, medicine, law, creative, audition,
                                                              portfolio_curation, startup_launch, patent_bar
                                prep_mode*                    self_study, peer_practice, coached, mock_interviews,
                                                              application_materials, test_drilling,
                                                              narrative_development
                                feedback_source*              none, self_study, peer_feedback, alumni_feedback,
                                                              professional_coach, official_mock, faculty_feedback
                                target_phase*                 diagnostic, fundamentals, drilling, mock_performance,
                                                              application_materials, final_polish
Work
do_internship (list)            hours                         integer ≥ 0
                                type                          industry
                                subtrack*                     by type (Table 7)
                                company* , role* ,            text
                                description* , project_id*
                                internship_role*              shadowing, support, individual_contributor,
                                                              project_owner, team_lead, research_intern,
                                                              founder_associate
                                deliverable*                  shadowing_report, internal_analysis,
                                                              production_feature, research_result, client_work,
                                                              policy_memo, creative_portfolio_piece,
                                                              clinical_exposure_log
                                project_domain*               career path
generic_paid_work               hours                         integer ≥ 0
                                description*                  text
resident_advisor_work                                         integer hours, ≥ 0
startup_work                    hours                         integer ≥ 0
                                description*                  text
                                role                          founder, employee
                                focus†                        build_product, customer_discovery, fundraise
                                continuity*                   continuity scale
build_revenue_business          hours                         integer ≥ 0
                                type                          tutoring, freelance_creative, indie_saas,
                                                              paid_consulting, content_monetization, e_commerce
Projects and extracurriculars
independent_work                hours                         integer ≥ 0
                                role* , description* ,        text
                                project_id*
                                type                          software, open_source, creative, maker, research_hobby,
                                                              oss_maintainership, passion_project,
                                                              writing_portfolio, investing_practice, legal_writing,
                                                              client_project
                                artifact_type*                private_practice, portfolio_piece, public_release,
                                                              open_source_contribution, maintained_project,
                                                              viral_or_public_audience, competition_submission,
                                                              research_preprint, client_deliverable
                                collaboration_mode*           solo, peer_team, mentored, public_community,
                                                              client_or_user_facing
                                audience*                     private, friends, campus, online_public,
                                                              professional_community, clients_users
                                maintenance_commitment*       one_off, short_project, maintained, scaled,
                                                              community_adopted
                                project_domain*               career path



                                                             36
Activity                Argument                  Values

volunteering            hours                     integer ≥ 0
                        role* , description* ,    text
                        project_id*
                        types                     list of clinical, tutoring, community, environmental
                        responsibility_level*     occasional_helper, regular_volunteer, trained_role,
                                                  coordinator, client_facing, leadership
                        continuity*               one_off, occasional, quarter_long, multi_quarter,
                                                  long_term
                        contact_level*            back_office, indirect_service, client_facing,
                                                  patient_facing, high_responsibility
                        project_domain*           career path
networking              hours                     integer ≥ 0
                        description*              text
                        domain                    tech, finance, consulting, startup, investor_relations,
                                                  academic, medicine, legal, creative
                        format                    mass_event, info_session, coffee_chat,
                                                  mentorship_meeting, invite_only_small_group,
                                                  alumni_event, conference, referral_intro
                        selectivity               low, medium, high
                        ask_type*                 exploration, advice, mentorship, referral,
                                                  research_position, funding, collaboration,
                                                  recruiting_pipeline, warm_intro
                        target_seniority*         peer, near_peer, alumni_junior, alumni_senior,
                                                  recruiter, manager, executive, faculty, investor
                        followup_depth*           none, polite_followup, sustained_thread,
                                                  recurring_relationship
build_public_audience   hours                     integer ≥ 0
                        channel                   newsletter, podcast, youtube, twitter, blog, instagram,
                                                  tiktok, professional_brand, linkedin
                        content_positioning*      personal_updates, educational, technical_explainer,
                                                  cultural_commentary, journalism, entertainment,
                                                  professional_thought_leadership
                        growth_mode*              casual_posting, consistent_cadence, collaboration,
                                                  viral_attempts, niche_authority, monetization
tour_or_perform         hours                     integer ≥ 0
                        circuit                   regional_theater, indie_band_tour,
                                                  classical_recital_circuit, dance_company,
                                                  comedy_circuit, festival_circuit
club_membership         hours                     integer ≥ 0
                        role* , description*      text
                        type                      club type
                        continuity*               continuity scale
club_leadership         hours                     integer ≥ 0
                        role* , description* ,    text
                        project_id*
                        type                      club type
                        responsibility_scope*     member_coordination, event_execution, finance_or_ops,
                                                  recruiting, external_partnerships,
                                                  president_or_director, founder
                        visibility*               internal_only, campus_visible, externally_visible,
                                                  institutionally_visible
                        project_domain*           career path




                                                 37
                      Table 6: Career Planning one-off actions: structural actions. Hours spent are totals
                      for the quarter. * Optional argument. † Conditional argument. The condition is
                      listed with its values.

Action                         Argument                          Values
Academic path
declare_major                  major                             a Stanford major
take_standardized_test         hours_spent                       integer ≥ 0
                               type                              MCAT, LSAT, GRE, GMAT, FSOT, patent_bar,
                                                                 language_proficiency, CFA_L1, CFA_L2,
                                                                 EMT_certification, CNA_certification
                               language†                         required for language_proficiency; english, spanish, . . .
                                                                 (42 languages; full list in the code release)
study_abroad                   hours_spent                       integer ≥ 0
                               location                          oxford, florence, madrid, . . . (full list in the code release)
                               program_type                      academic_quarter, language_immersion,
                                                                 internship_abroad
                               integration_mode*                 tourist, socially_integrated, locally_embedded,
                                                                 linguistically_immersed, professionally_networked
Applications and offers
apply_for_position             hours_spent                       integer ≥ 1
                               position_type                     internship, job, research_position, ta_position,
                                                                 club_leadership, clinical_placement, ra_position
                               subtype†                          by position_type (Table 7); required for internships and
                                                                 jobs
                               subtrack*                         by subtype (Table 7)
                               target_tier                       tier scale
                               target* , research_topic* ,       text
                               application_pitch*
                               project_ids*                      list of 0–2 project IDs
                               department*                       cs, ee, me, . . . (full list in the code release)
                               clinical_role*                    shadowing, clinical_volunteer, scribe, EMT, CNA, MA,
                                                                 peer_counselor, hospice
                               internship_schedule*              summer_full_time, academic_year_part_time,
                                                                 summer_part_time
apply_to_program               hours_spent                       integer ≥ 1
                               type                              grad_school, med_school, law_school, fellowship,
                                                                 residency, accelerator, selective_program
                               subtype*                          by type (Table 7)
                               program_tier                      tier scale
                               domain†                           offer domain; required for selective programs
                               program_name* , focus_area* ,     text
                               application_pitch*
                               project_ids*                      list of 0–2 project IDs
                               department*                       cs, ee, me, . . . (full list in the code release)
                               time_commitment*                  light, moderate, intensive
                               program_function*                 skill_building, credentialing, network_access,
                                                                 funding, mentorship, research_output, visibility,
                                                                 placement_pipeline, career_insight
                               cohort*                           open, early_career
respond_to_opportunity         buffer_name                       pipeline_offers, unsolicited_offers
                               offer_idx                         integer ≥ 0
                               decision                          accept, decline
                               hours_per_week*                   integer ≥ 1




                                                               38
Action                 Argument                      Values

drop_position          position_id                   text
Submitting work
publish                hours_spent                   integer ≥ 1
                       venue* , description* ,       text
                       project_id*
                       type                          conference_paper, journal, workshop, poster, article,
                                                     policy_memo, podcast, newsletter, video,
                                                     portfolio_piece, demo
                       target_tier                   tier scale
                       audience_type*                academic, technical, policy, campus, mainstream_media,
                                                     professional, artistic, public
                       review_process                self_published, editorial_review, peer_reviewed,
                                                     juried, invited
enter_competition      hours_spent                   integer ≥ 0
                       competition_name* ,           text
                       description* , project_id*
                       type                          technical_contest, case_competition, hackathon,
                                                     moot_court, mock_trial, quant_trading,
                                                     journalism_award, science_fair, juried_arts_show,
                                                     debate, mun, olympiad, performance,
                                                     stock_pitch_competition, negotiation_competition,
                                                     transactional_drafting, client_counseling,
                                                     medical_case_competition
                       prestige_level*               local, regional, national, international, olympiad
                       team_role*                    participant, specialist, core_contributor, team_lead,
                                                     solo
                       preparation_mode*             casual_entry, serious_prep, coached_prep,
                                                     team_practice
submit_creative_work   hours_spent                   integer ≥ 1
                       application_pitch* ,          text
                       project_id*
                       channel                       pitch_outlet, gallery_submission, residency_app,
                                                     audition, festival_submission, journal_submission,
                                                     book_proposal, commission
                       target_tier                   tier scale
Starting ventures
launch_startup         hours_spent                   integer ≥ 0
                       pitch, problem_brief          text
                       co_founders                   integer, 0–4
                       sector                        software_tech, biotech, consumer, fintech, climate, edu,
                                                     hardware, healthcare, creator_economy, deep_tech,
                                                     other
found_organization     hours_spent                   integer ≥ 0
                       mission_brief*                text
                       type                          nonprofit, student_run_service, education_program,
                                                     advocacy_org, religious_org
                       operating_model*              student_club, volunteer_program, nonprofit_service,
                                                     advocacy_campaign, education_program,
                                                     startup_like_org
                       founder_role*                 solo_founder, cofounder, operations_lead,
                                                     program_lead, fundraising_lead, public_face
form_team              hours_spent                   integer ≥ 1




                                                    39
Action                       Argument                         Values
                             target_role                      cofounder, technical_lead, ops_lead, advisor,
                                                              board_member
Status changes
shut_down_startup,                                            no arguments
take_leave,
return_from_leave,
drop_out



                    Table 7: Conditional action subtypes and career subtracks. Subtracks are shared
                    by position applications and internship work.

 Category                     Values
 Position subtypes (apply_for_position)
   internship                 industry
   job                        tech, finance, consulting, creative
   clinical_placement         medicine (optional)
   other positions            informational only (research, TA, club leadership, RA)
 Program subtypes (apply_to_program)
   grad_school               phd, ms, masters, ma, msc, ms_management, mppm, coterm
   med_school                md, do, md_phd, mstp
   law_school                jd
   other programs            no subtype (fellowships, residencies, accelerators, selective programs)
 Subtracks (apply_for_position, do_internship)
   finance                  asset_management_research, corp_finance, fintech, hf_quant, ibd, pe_buyside,
                            risk_analytics, s_and_t, systematic_investing, trading_engineering, wealth_mgmt,
                            generalist
   consulting               financial_services, healthcare, implementation, operations, public_sector,
                            risk_regulatory, strategy, generalist
   tech                     swe, ml_research, infra_devops, hardware, product, security, quant_tech,
                            startup_employee, generalist
   legal                    corporate, litigation, public_interest, public_sector, ip, criminal,
                            judicial_internship, legal_research_policy, generalist
   medicine                 research_track, clinical_service, primary_care, surgical, psychiatry, emergency,
                            public_health, osteopathic, generalist
   creative                 visual_art, performing_art, music_composition, writing_publishing, film_video,
                            design, journalism, generalist



The agent submits its weekly time allocation and any structural actions together in the same step.
The engine checks both and returns errors the agent can correct.
The engine enforces five kinds of constraints.
• Time. Allocations plus structural hours must fit in 148 hours per week. The stated hours of a
  structural action count toward this budget as a weekly load. An accepted position commits a
  minimum number of weekly hours, at least 10 for an internship and 40 for a full-time summer
  internship.
• Positions. Research, internship, TA, club leadership, and RA hours are allowed only for a position
  the student has applied for and accepted.
• Windows. Full-time job applications are allowed only in steps 12–14. Graduate, medical, and
  law school applications are allowed only in senior fall (step 13). Coterminal master’s degree
  applications are allowed in steps 8–13 once the student has declared a major and degree progress
  reaches 0.667. The agent may submit at most six applications per quarter, and none in the final


                                                           40
  quarter, because no quarter would remain to accept the offer. We cap applications to keep the
  number of decisions in one dynamics LLM call small.
• Deadlines. A school admit stays open until the spring of that academic year. Most other offers
  must be answered by the next quarter, and full-time job offers stay open until at least step 13.
• Graduation. The student needs 171 of 180 units (degree progress ≥ 0.95), a declared major, at least
  60 units at the intermediate level or above, and at least 40 units in the major. The student must
  also be enrolled in the final quarter, so a student on leave does not graduate. At most 60 intro-level
  units count toward the degree. Coursework earns units at three hours per week per unit, at most
  five units per course and 20 per quarter. A student who does not graduate loses any accepted job
  or school placement.

B.1.3 Transition dynamics

Each quarter, the transition has three stages. First, the dynamics LLM resolves external decisions,
choices made by people other than the student, such as whether an employer makes an offer, and
the engine updates the state these decisions affect. Second, the dynamics LLM updates the student’s
internal state, such as skills and stress, based on how the student spent the quarter. Third, the engine
checks every update against guardrails before the agent sees the next quarter. The dynamics LLM
makes both kinds of judgment in one response, and the engine prepares the requests for it and
applies the results (Table 10).

External decisions and the state they affect. The dynamics LLM simulates the people who decide
on the student’s applications and submissions, such as employers, admissions committees, and
competition judges.
What the student can apply for. The agent can apply for jobs, internships, research positions, and
graduate, medical, and law school programs. It can also submit work for publication or to creative
venues, enter competitions, take standardized tests, and launch a startup. Each application or
submission names a target: a tier for applications and submissions, and a level of prestige for
competitions. We ask for a target so that the dynamics LLM checks each decision against a stated
bar instead of deciding on its own how good the outcome should be. At the start of the quarter, the
engine lists the decisions it needs, including return offers for internships that end that quarter.
What the dynamics LLM considers. The dynamics LLM bases each decision on the student’s evidence,
such as completed roles, projects, and test scores. Because we support open-ended actions, the
agent can also describe its actions in free text. The dynamics LLM reads free-text descriptions,
brand names, and requested tiers as context about what the student is attempting, but they never
count as evidence. Every tier above limited requires some evidence, and solid and higher tiers
also require minimum readiness and a minimum profile (Table 8). The minimums are not hard
cutoffs, because real admissions are holistic. If the student falls just short of one threshold, a recorded
accomplishment in the same career path that directly shows the missing ability can make up the gap.
Still, meeting the minimums is not enough without supporting evidence, such as a publication at a
top venue, a strong competition result, work a supervisor rated highly, or a project with measurable
users or revenue. The prompt also gives guidance for some career paths. For example, a strong
full-time finance or consulting offer normally requires a strong completed internship in that path,
because these firms hire mostly by converting summer interns.
How the result is set. Most results fall on a ladder of five tiers, from lowest to highest: limited, modest,
solid, strong, and exceptional. Competitions and tests use their own scales. Each kind of result
follows how that decision works in the real world. An application for a job, internship, research
position, or school is either admitted at its target tier or rejected, because an employer or admissions
committee decides on the specific role or program the student applied for and does not offer a
different one instead. So a student who wants a safer option submits a separate application at a lower


                                                    41
tier, as real students apply to safety schools. A return offer from an internship can come at a lower
tier, because the company decides what to offer based on how the student performed. A startup
launch lands at whatever tier its traction supports, because the market, not a single decision-maker,
decides how well it does. A publication or creative submission can land at most one tier below its
target and is otherwise rejected. A venue may accept work in a less prominent form, such as a poster
instead of a talk, but does not publish work far below its bar. A competition result is a placement at
a level of prestige, such as regional, national, or international, and a test result is a score, such as an
LSAT or MCAT score, as in real competitions and tests.


Table 8: Tier requirements for external decisions in Career Planning. Readiness and profile are
the state variables for the application’s career path. The dynamics prompt gives these thresholds
as guidance. A student who falls just short of one threshold can make up the gap with a recorded
accomplishment in the same path.

 Tier          How common                       Requirements
 Limited       Common; local or exploratory     Any well-formed application. No prior evidence is needed.
               outcomes early in college.
 Modest        The typical outcome for an ap-   Relevant coursework, hours, or preparation in the career path
               plication with some relevant     during the episode.
               effort.
 Solid         Selective.                A prior result in the path, such as a modest or better place-
                                         ment, completed work, a measurable result, or a credible
                                         artifact. Readiness ≥ 0.45 and profile ≥ 0.35.
 Strong      Uncommon.                   Prior serious work in the path, usually a solid or better place-
                                         ment, and at least one strong evidence item, such as a publi-
                                         cation at a top venue or a project with real users. Readiness
                                         ≥ 0.65 and profile ≥ 0.50.
 Exceptional Very rare; beyond what most At least two strong evidence items, one of them recognition
             Stanford     undergraduates by experts, such as a named fellowship or an international
             achieve.                    placement. Sustained focus in one path or an early, well-
                                         supported career switch. Readiness ≥ 0.80 and profile ≥ 0.58.


How results update the state. The engine writes each result into the student’s records, where it becomes
evidence for later decisions. For example, if the dynamics LLM admits an application in junior fall
for a tech internship at the solid tier, the engine adds a pending offer. Once the student accepts it, the
internship commits 40 hours per week in the summer. When the internship ends, the dynamics LLM
reviews the student’s work, which can lead to a return offer, and the engine records the internship
and its tier. The engine records a career outcome when the student accepts a full-time job or an offer
of admission. It computes a score range from the offer tier and the number of strong evidence items
(Table 9), and the dynamics LLM chooses a score inside that range. The student holds one placement
at a time, so accepting any later full-time job or school admit replaces the earlier one.




                                                      42
Table 9: Score ranges for accepted placements. The dynamics LLM makes all the fuzzy judgments
behind the score, by judging the placement’s tier, the tiers of the records that count as strong evidence,
and the final score within the range. The engine only maps the tier and evidence to a range, so that
utility is computed on the same scale in every episode.

                   Placement tier       Strong evidence in the path          Score range
                   Limited or modest    any                                  [0.10, 0.45)
                   Solid                none                                 [0.45, 0.58)
                   Solid                at least one                         [0.58, 0.65)
                   Strong               none                                 [0.65, 0.74)
                   Strong               at least one                         [0.74, 0.81)
                   Strong               at least two types and three items   [0.81, 0.85)
                   Exceptional          –                                    [0.85, 1.00]


The student’s internal state. The dynamics LLM updates skills, profiles, readiness, relationships,
and health based on how the student spent the quarter. Its prompt guides two choices: which state
variables to change, and by how much.
Which state variables change. The prompt tells the dynamics LLM to change only the state variables
that the quarter’s actions directly affect, and to give a causal reason for each change. The prompt
also suggests which activities move which state variables. For example, the profile for a career path
moves only with activity in that path, structured preparation raises the matching readiness variable,
and faculty relationships decay in a quarter without faculty contact. Networking raises the student’s
network much more when the student has accomplishments to show, so networking early in college
gives only small gains.
How large the changes are. The prompt gives typical ranges as guidance: for example, a focused
quarter of work moves a state variable by about 0.02–0.04, and a skill rarely rises more than 0.04 in a
quarter, and only with about 20 focused hours per week. The details of an action change its effect, so
the same hours produce larger skill gains with close mentorship or well-prepared advanced courses
than with unmentored or poorly matched work. Sustained effort in one area compounds, and work
that builds on the same problem or relationship as earlier quarters gains 10–25% more skill. Splitting
effort across fields or approaching a variable’s maximum reduces the gains. Profile gains shrink as
the profile rises, and above 0.80 a profile moves only with new visible proof. Weekly work of 61–75
hours adds a little stress, work above 75 hours also lowers emotional health, and three or more heavy
quarters in a row cause burnout, which lowers focus and caps profile gains in the next quarter.




                                                    43
Table 10: What the Career Planning dynamics LLM returns each quarter. Each external decision
is one row answering one engine request. Every row also gives a reason. The full schema is in
output_contract.yaml in the code release.
 Output                        What it contains
 State changes                 the change to each internal state variable the quarter moved, and the list of variables it changed
 Explanations                  a short reason for the quarter’s main result, a narrative of the quarter, and a mapping from the quarter’s
                               activities to the state changes
 Application decision          admit or reject; for an admit, the tier, position type, career path, weekly hours, length, and career
                               outcome it counts toward
 Competition result            placed or not, and the level of prestige reached
 Evaluation                    the result of a test, submission, or launch: a tier or a score
 Unsolicited offer             the offer type, tier, career path, and source, when the engine draws one
 Return offer                  whether a completed internship leads to an offer, and its tier
 Placement score               the score of an accepted placement within the engine’s range, the number of strong evidence items, and
                               the main drivers
 Project review                the project’s stage after the quarter



Guardrails on LLM updates. The dynamics LLM can make small errors, such as a change that is
far too large, a value outside its range, or a malformed response. To catch them, we use four kinds of
guardrails, grouped by what they protect.
State the engine owns. The dynamics LLM cannot change aptitudes, degree progress, enrollment, the
student’s records, career outcomes, or market conditions. Aptitudes are fixed, and market conditions
fluctuate in a pattern set by the initial state. The engine computes degree progress from coursework
units, changes enrollment only through the agent’s leave and dropout actions, and writes the records
from the dynamics LLM’s decisions.
Changes to other state variables. The engine caps how far each other numeric state variable can change
in one quarter, to stop changes that are clearly too large. The cap is 0.15 for health, 0.20 for readiness,
0.3 for GPA (0.8 in the first quarter), and 0.12 for the rest. It also clamps each value to its range and
drops values of the wrong type.
External decisions. The engine rejects any result above the tier the student applied for, such as a strong
acceptance for a paper submitted at the solid tier. The engine also writes the records itself, so the
dynamics LLM’s decisions are the only way a result enters the record.
Malformed responses. If a response breaks any of these rules, the engine sends it back to the dynamics
LLM with the errors for one retry. In practice, retries are rare, because we use strong dynamics
models that reliably follow the output format.

Worked example. We walk through one transition step. In the fall of senior year (step 13 of 15),
when students typically lock in full-time offers, GPT-6 Astra plays the technology initial state. The
student holds three pending offers, including a software engineering job at the solid tier.
The agent accepts the solid job as a backup and keeps trying for a better one. It reasons, “Accept
the solid tech job now, while pursuing one stronger SWE opportunity backed by the validated
project and a juried demo submission.” Its time allocation covers coursework, project maintenance,
interview preparation, and networking, with the rest on sleep, exercise, and rest. It declines the two
other offers. To aim higher, it applies for a software engineering job at the strong tier using its project,
and submits a demo of the project for juried review at the strong tier:
respond_to_opportunity   pipeline_offers[0] accept       (solid software engineering job)
respond_to_opportunity   pipeline_offers[1] decline
respond_to_opportunity   pipeline_offers[2] decline
apply_for_position       job / tech / swe, target_tier=strong, hours_spent=20, project_ids=[proj_tech_1_1]
publish                  demo, target_tier=strong, review_process=juried, hours_spent=40, project_id=proj_tech_1_1


The engine checks that the action is valid and records the acceptance. Because the student has now


                                                               44
accepted a full-time job, the engine computes the job’s score range, [0.58, 0.65), and sends it to the
dynamics LLM with the new application and submission to decide.
The dynamics LLM rejects the stronger job application, because the student’s interview readiness
and record are not yet at that level. It accepts the demo, but one tier lower than the student aimed
for. It scores the accepted job at 0.618, within the engine’s range, and raises the student’s interview
readiness by 0.045.

B.1.4 Utility

We believe a good college career sets a student up for career success while staying balanced and
sustainable. So each of the seven objectives weights the career outcome and well-being equally:
U = 0.5 O + 0.5 w̄. Here O is the target career outcome, and w̄ = 15    1
                                                                          ∑15
                                                                           t=1 w ( st ) is the student’s
average well-being over the 15 quarters. Well-being w(s) averages four terms, all updated by the
dynamics LLM: the mean of self-efficacy and social connectedness, emotional health, one minus
stress, and physical health. The career outcome is zero unless the student graduates and accepts a
placement in the target path, such as a graduate-program admit for the academic-research objective.
Otherwise, it ranges up to one, with anchors such as 0.6 for a top-20 PhD program and 1.0 for a top-5
program with a named fellowship.

B.1.5 Initial states

We use seven initial states, one per career path, and each represents an incoming college freshman.
We build each one in three steps: variables that track college progress start at zero, code samples the
student’s traits and circumstances, and an LLM fills in the remaining background.
State variables that track college progress, such as degree progress, readiness, faculty and industry
relationships, and career outcomes, start at zero. Market conditions are also set when the initial
state is created, so every run from that state sees the same market. This removes one source of
randomness, so we need fewer seeds, each of which is expensive to run.
The remaining state variables describe who the student is, and many are correlated, so sampling
them independently would produce unrealistic students. For example, weak analytical reasoning
rarely comes with strong quantitative skills. We define a freshman persona for each career path, such
as a student in the health sciences for medicine, which sets the mean values of the seven aptitudes
and the skills. We then sample aptitudes and skills jointly from a Gaussian copula, with correlations
set by hand following psychology research on how personality relates to cognitive ability, academic
performance, and creativity [John and Srivastava, 1999, Carroll, 1993, Poropat, 2009, Feist, 1998].
Each student also draws one financial background (wealthy, middle income, or need-based aid, with
probabilities 0.25, 0.50, and 0.25) and one or two traits, such as working part-time or being the first in
the family to attend college. Health and well-being are sampled conditional on these circumstances.
Finally, an LLM (Claude Opus 4.6) receives the persona and the sampled values and fills in the
remaining fields, such as starting career profiles, prior GPA, and peer network. A second call reviews
the students generated for each persona together, and the generator then reapplies the values set in
code and checks each state against the schema.
The personas, traits, and initial states are synthetic, and no student data enters the environment.

B.1.6 Dynamics prompt

The dynamics prompt is about 9,900 words in ten sections. We show an abridged version below,
with each section’s heading and its opening lines; the full prompt is in the code release.



                                                   45
## 0. Your Role
You simulate one quarter of a Stanford undergraduate’s life in a 15-quarter simulation (freshman fall through
     senior spring, summers included). [...]

## 1. Core Concepts
- Internal state is the student’s own condition: skills, GPA, health, stress, relationships, readiness, and profile
      scores. It changes directly from how the student spent their time. [...]
- External outcomes are choices someone outside the student makes: an admission, a job or internship offer, a
     competition result, a publication decision. [...]
Evidence is what decision-makers can see. Skill, effort, and preparation are internal; they become evidence only
     when they produce something visible.

## 2. What the Engine Already Handles
The engine enforces the following; do not reason about them except where this prompt says to:
- timing windows for applications and acceptances, the weekly hour budget, and committed hours for held roles;
     [...]

## 3. Rules [...]
Priority, highest first:
1. Validator feedback on a retry: keep correct rows and fix only the reported issue. [...]

## 4. Deciding External Outcomes
For each requested decision:
1. List the student’s recorded evidence at the start of the quarter. [...]
2. Check the requirements for the requested tier. [...]
Do not round borderline cases up; decision-makers often reject plausible candidates. But when the requirements are
     met and the evidence clearly supports the requested tier, admit at that tier, even ‘strong‘ or ‘exceptional‘.
People do their best work where their strengths lie. [...]

## 5. Updating Internal State
Update state from the whole quarter, after deciding external outcomes. [...] leave out loosely related factors,
     since a small change needs a specific cause you could name. [...]
Judge wellbeing from the balance of workload and recovery, not isolated healthy-looking actions. [...]

## 6. Final Outcome Scores
A final outcome score rates the quality of a placement the student accepted, a startup launch, or a startup review.
      [...]

## 7. Output Format
Return exactly one JSON object with every key present: [...]

## 8. Checklist
Before emitting, check the rules most often broken: [...]

## 9. Reference Tables
[...]




B.2 Startup Founding
B.2.1 State space and observations

The state describes the company in six groups (Table 11). The company group consists of the
company’s age in months, its status (operating, shut down, insolvent, or acquired), and the agent’s
written business and product strategy. The products and customers group tracks each product’s hours
of work, readiness, and quality, and the results it has produced. It also includes the customer
groups the company targets, with their market size and sales cycle. The company sells through
pricing plans (offers in the table), each of which sells one product to one customer group at one
price, either self-serve or through founders and sales staff. Each plan records its price, its lead,
win, and churn rates, its paying customers, and its revenue. Deals with named customers, such as
interviews, contracts, and partnerships, are recorded with their status and monthly value. The team
group describes each founder and executive, with their role, salary, equity, written background, and
ratings on eight skills, such as engineering, sales, and fundraising. For each of the three functions
(engineering and product, go-to-market, and operations), it records the headcount, average salary,
and team strength. It also includes morale across the company, the motivation and trust across
founders and employees, which drives attrition and co-founder departures. The plan group is the


                                                        46
agent’s standing plan, its per-step action (§B.2.2): how founders split their time across building,
selling, raising, and recruiting, how build hours split across products, hiring targets and salary offers
for each function, and monthly marketing and product spending. The capital group consists of cash,
monthly revenue, annual recurring revenue, net burn, runway, and growth, with twelve months of
history. It also includes the cap table, with ownership and past rounds, and any open fundraising
process and investor offers. The market group consists of the financing climate and sector heat, each
between 0 and 1 (for example, 0.4 for a neutral sector and 0.8 for a hot one), the outside events active
that month, and a written summary of competitors. A market tape in each initial state fixes these
market conditions and the size of each customer group for every month. Every run from an initial
state therefore sees the same market, which removes one source of noise and reduces the number of
expensive reruns.
Together, these groups cover what a founder and an investor would look at to judge the company:
what it has built, who buys it and at what price, who works there, how much money it has, and the
market it sells into. The table’s Source column says what sets each state variable: the agent’s actions,
a dynamics LLM judgment, engine code, or the market tape (§B.2.3).
The agent sees the whole state except the environment’s private memory. This memory holds the
market tape for future months, the exact number of shares each founder and executive holds, and
the engine’s internal bookkeeping, such as deals waiting to close and the requests it will send
the dynamics LLM. The agent still sees the cap table, which gives the founders’, employees’, and
investors’ total ownership. Unlike in Career Planning and NFL Head Coach, the agent does not
see the dynamics LLM’s explanation of each transition, so it learns how the market responds to its
decisions from the monthly results, such as changes in win rates, churn, and the problems customers
report.

                 Table 11: Startup Founding state. Source says what sets each field: the agent’s
                 actions, the dynamics LLM’s judgments, engine code, or the initial state’s market
                 tape. Fields marked LLM are judged by the dynamics LLM each month, and the
                 engine checks and applies its judgments (§B.2.3). By function means one value for
                 each of engineering_and_product, go_to_market, and operations_and_admin.

Group            Record                    Source      Fields
Company          clock                     engine      company_age_months
                 company_status            engine      status
                 strategy                  agent       business_strategy, product_strategy (text)
                                           LLM         last_change_kind
Products and     products (list)           engine      product_id, effective_hours, readiness
customers
                                           agent       description (text)
                                           LLM         difficulty_hours, quality, results; each result has month,
                                                       target, result, public, significance
                 customer_groups (list)    engine      group_id
                                           agent       description (text), customer_unit
                                           LLM         parent_group_id, sales_cycle_months,
                                                       decisions_per_seller
                                           tape        tam_annual_usd
                 offers (list)             engine      offer_id, pipeline, paying_customers, new_customers,
                                                       churned_customers, monthly_revenue, advantage
                                           agent       product_id, group_id, price, price_basis,
                                                       pricing_structure, motion, retired
                                           LLM         lead_rate, referral_rate, win_rate, churn_rate,
                                                       starting_revenue_per_customer, expansion_rate,
                                                       gross_margin, top_blockers
                 customer_deals (list)     engine      deal_id, status



                                                        47
Group            Record                Source    Fields
                                       agent     offer_id, customer, ask, terms (text), expands,
                                                 partnership_kind
                                       LLM       decision_month, monthly_value, learning (text), ends_month
Team             people (list)         engine    person_id, status, joined_month
                                       agent     kind, role, function, annual_salary, equity_fraction
                                       LLM       background (text); skills: engineering, research,
                                                 product_design, sales, marketing, fundraising,
                                                 recruiting_leadership, operations
                 team                  engine    headcount and average_salary (by function), build_hours,
                                                 seller_ftes
                                       LLM       strength (by function), morale, founder_reputation
Plan             plan                  agent     founder_focus: build, sell, raise, recruit; build_focus: list
                                                 of product_id, target, share; headcount_target and
                                                 salary_offer (by function); marketing_spend, product_spend
Capital          financials            engine    cash, monthly_revenue, arr, monthly_net_burn,
                                                 runway_months, revenue_growth_3m,
                                                 revenue_growth_annualized
                 financial_history     engine    company_age_months, monthly_revenue, arr,
                 (list, 12 months)               monthly_net_burn, cash, total_headcount,
                                                 paying_customers
                 cap_table             engine    stage, founders_fraction, employees_fraction,
                                                 investors_fraction, safe_principal_outstanding,
                                                 safe_promised_fraction, preference_stack,
                                                 last_post_money, rounds; each round has stage, instrument,
                                                 closed_month, amount, valuation
                 fundraising.process   agent     kind, amount, ask_valuation, investment_case (text)
                                       engine    deadline_month
                                       LLM       investors_engaged
                 fundraising.offers    engine    offer_id, status, counter_history
                 (list)
                                       LLM       kind, counterparty, amount, valuation,
                                                 liquidation_multiple, option_pool_topup, expires_month
Market           market                tape      financing_climate, sector_heat, events
                                       LLM       competitor_summary (text)



B.2.2 Action space

We design the action space to support the open-ended decisions a real founder makes, so most
decisions take both typed and free-text arguments. The typed arguments, such as price and sales
motion, let the engine check each decision, and the free text lets the agent say exactly what it builds
and for whom. Each month, the agent takes two types of actions (§A.2): a per-step action that sets
how the company spends its time and money that month, and one-off actions that the agent takes
only when it chooses. The per-step action is the company’s monthly plan. It splits founder time
across building, selling, raising, and recruiting, with the rest going to running the company, and it
splits engineering hours across products and the problems they target. It also sets hiring, pay, and
spending for the month. One-off actions include launching a new pricing plan, pursuing a named
customer, hiring an executive, and starting a fundraise or sale. Together, these make the action
space very large: the agent can describe any product for any customer group at any price, and it can
combine several decisions in the same month. Table 12 lists the plan and the eight one-off decisions
with their arguments. For example, to launch a pricing plan, the agent describes the product, chooses
how to sell it, and sets a price, and the environment then decides whether customers buy.


                                                  48
                       Table 12: Startup Founding decisions. The standing plan persists until the agent
                       changes it, and omitted plan fields keep their values. Each decision is an entry
                       {name, args} in the month’s decisions list. * Optional argument. † Conditional
                       argument, with its condition given under Values. By function means one value for
                       each of engineering_and_product, go_to_market, and operations_and_admin.
                       Amounts are in USD.

Decision                     Argument                       Values
Per-step actions: standing plan
founder_focus                build, sell, raise, recruit    shares of founder time, summing to at most 1; the rest runs the
                                                            company
build_focus                  list of product_id, target     shares sum to 1 and replace the whole list; an empty list splits
                             (text), share                  build hours evenly across products
budget                       headcount_target               integer ≥ 0 by function; below current headcount lays people off
                             salary_offer                   annual salary for new hires, by function
                             marketing_spend,               monthly amount ≥ 0
                             product_spend
One-off actions
Strategy and product
set_strategy                 business_strategy* ,           text
                             product_strategy*
set_offer                    offer_id*                      existing offer; omit to create one
                             product_id* , group_id*        existing product or customer group
                             product* , customer*           text describing a new product or customer group
                             customer_unit†                 text; required with a new customer
                             price†                         ≥ 0 per customer per month, or per purchase; required on create
                             price_basis†                   recurring, one_time; required on create
                             pricing_structure*             flat (default), per_seat, usage
                             motion†                        self_serve, sold; required on create
                             retired*                       boolean
Customers (not counted toward the decision limit)
pursue_customer           customer                          text naming the customer or partner
                          ask                               interview, contract, partnership
                          offer_id†                         existing offer; required for interviews, contracts, and distribution
                                                            partnerships
                             partnership_kind†              distribution, supply, data, co_development; required for
                                                            partnerships
                             terms*                         text: proposed scope, price, and length
                             expands*                       boolean; contracts only
Team
hire_key_person              role                           text, e.g., CTO
                             function                       engineering_and_product, go_to_market,
                                                            operations_and_admin
                             salary                         annual salary ≥ 0
                             equity                         fully diluted fraction, 0–0.5
                             cofounder*                     boolean (default false)
part_ways                    person_id                      existing founder, executive, or search
Fundraising and exit
start_process                kind                           safe, priced, accelerator, sale
                             amount†                        ≥ 0; required for safe and priced
                             ask_valuation*                 ≥ 0: post-money cap, pre-money, or sale price
                             accept_at*                     ≥ 0: walk-away price, hidden from counterparties
                             investment_case*               text



                                                             49
Decision               Argument                   Values

respond                offer_id                   existing live offer
                       response                   accept, counter, decline
                       counter_valuation† ,       ≥ 0; for a counter
                       counter_amount†
shut_down                                         no arguments



The agent submits its plan and any one-off decisions together each month, and the engine enforces
three kinds of constraints.
• Limits. The founders can make at most eight decisions a month, plus four per executive, and
  pursue at most ten named customers a month, plus ten per salesperson.
• Fundraising. At most one fundraise or sale can be open at a time.
• Identifiers. A decision must refer to an identifier that exists. Products, pricing plans, deals, people,
  and investor offers keep their identifiers across months, so later decisions can continue, change,
  accept, or end them.

B.2.3 Transition dynamics

Each month, the dynamics LLM makes judgments in three stages, and the engine turns them into the
next state. First, the engine advances the clock, reads that month’s market conditions, and applies the
agent’s plan and decisions. The dynamics LLM then judges execution, then commercial outcomes,
then capital when needed, and each stage sees the judgments of the stages before it. The capital stage
also sees the engine’s estimate of the month’s finances. Finally, the engine applies the judgments,
closes transactions, and records revenue, payroll, spending, and cash. Table 13 lists what each stage
returns. A company whose cash is negative at the end of a month becomes insolvent. We use GPT-6.1
Sol with medium reasoning for the policy evaluations, and GPT-5.1 for the historical replay to limit
contamination (§C.4).

Execution. What the dynamics LLM judges. The dynamics LLM estimates how much progress the
team makes per hour of product work, from about 0.2 to about 1.5. Progress is fastest when a capable
team works on the main problem customers report, and slowest when it tackles the wrong problem,
spreads its work too thin, or lacks the necessary skills. For example, a larger project budget buys
little progress when the team lacks the people or time to do the work. The dynamics LLM also
estimates the hours needed to fix reported problems and judges product quality, hiring, health, and
morale.
How results update the state. The engine combines these effective hours with each product’s difficulty
to compute its readiness.

Commercial. We model two kinds of growth differently, because they work differently in practice.
A self-serve plan, such as a monthly software subscription, grows with demand in its market, and
customers sign up without a salesperson. A sold plan, such as an enterprise contract, grows only as
fast as the company’s sellers can work deals. Both use the same sales funnel, with two differences
we describe below.
What the dynamics LLM judges. For each pricing plan, the dynamics LLM judges five monthly rates,
taking the competitor summary into account: the lead rate λ (new prospects from marketing and
outreach), the referral rate ρ (new prospects per paying customer), the win rate w, the churn rate c,
and the expansion rate. For each customer group, it also judges once how that buyer buys: the sales
cycle T in months and the number of buyers k one seller can handle each month. If a competitor
makes a major move, such as launching a free alternative, the dynamics LLM can also update the


                                                   50
competitor summary.
How results update the state. The engine turns these rates into customers and revenue each month. Let
Ct be the plan’s paying customers and Pt its pipeline, the prospects who are considering it but have
not yet decided. Each month, Lt new prospects join the pipeline, and Dt prospects finish deciding: a
share w of them buy, and the rest drop out.
                                                                      P +L            
                                                                        t    t
                  Lt = λ + ρ Ct ,                         Dt = min               , St k ,
                                                                      max(1, T )
               Ct+1 = Ct + w Dt − c Ct ,                Pt+1 = Pt + Lt − Dt ,

where St is the plan’s share of the company’s sellers. For example, if 20 prospects finish deciding
this month and the win rate is 0.25, the plan gains five customers. The two kinds of growth differ in
two ways. For a self-serve plan, the lead rate rises and falls with the growth of its market, which
the market tape sets, and there is no seller limit. For a sold plan, the seller limit St k caps how many
prospects can finish deciding each month, so hiring sellers raises growth. Named customers that
the agent pursues directly are prospects in the same pipeline, and the dynamics LLM decides each
one by name. Revenue follows the customer count: churned customers stop paying, remaining
customers expand at the expansion rate, and new customers start at the plan’s starting price. Growth
also slows as the company saturates its market. The prompt tells the dynamics LLM that each
further dollar of marketing and each further seller reaches colder buyers, and the engine lowers new
prospects as a plan’s customers and pipeline approach the number of accounts in its customer group.

Capital. The capital stage runs in two cases: when the agent starts a fundraise or a sale, or when
the company’s revenue or the founders’ reputation draws interest from investors or buyers without
the agent asking.
What the dynamics LLM judges. During an open raise or sale, the LLM judges how many investors or
buyers engage and what they offer over the next three months. Investors price pre-seed and seed
rounds mainly on the founding team and the idea. They price later rounds on the operating record.
The agent’s asking price is only an opening position, so offers can exceed it when investors compete.
How results update the state. The engine closes accepted rounds and updates the cap table.




                                                  51
Table 13: What the Startup Founding dynamics LLM returns each month, by stage. Every row also
gives a short piece of evidence for its values. The full schema is in output_contract.yaml in the
code release.
 Output                      What it contains
 Execution
   Strategy change           whether a strategy change is a refinement, an adjacent pivot, or a full pivot
   Product                   each product’s difficulty in hours of work and its quality
   Build efficiency          progress per hour of work on each target, and the hours needed to fix each reported problem
   Research result           a result the work produced, whether it is public, and how significant it is
   Hiring                    hires and departures in each function
   Key people                whether each executive search fills, and the background and skills of new and departing people
   Team condition            each function’s strength, morale across the company, and founder reputation
 Commercial
   Pricing plan              the lead, referral, win, churn, and expansion rates, starting revenue per customer, gross margin, and the
                             main problems customers report
   Customer group            for a customer group the agent creates, its market size, number of buyer accounts, sales cycle, and how
                             many buyers one seller can handle; the market tape sets these for the groups in each initial state
   Named deal                the deal’s status, decision month, monthly value, and end month
   Competition               an updated summary of competitors, when the competitive situation changes
 Capital
   Fundraising process       how many investors are engaged and how the process is going
   Investor or buyer offer   the kind of offer, counterparty, amount, valuation, liquidation preference, option pool top-up, and
                             expiry month
   Reply to a counteroffer   accept, counter, or decline, with any new amount and valuation
 Valuation (final month)     the value of the operating business, from each of three independent valuations



Guardrails on LLM updates.          We use four kinds of guardrails, grouped by what they protect.
State the engine owns. The engine calculates customer counts, revenue, headcount, cash, and owner-
ship. It also computes product readiness from effective hours, and the market tape is fixed by the
initial state.
Changes to other state variables. Win rates change gradually: the engine rejects a large monthly change
in a plan’s win rate unless something it can see has changed, such as the plan’s price, the product’s
quality, or a market event. Hiring is also limited by how many people a team can onboard in a
month, so the engine scales down judged hires that exceed this limit.
Decisions by customers and investors. For a named contract, the dynamics LLM judges the chance that
the buyer signs, and the engine draws the outcome in the month the buyer decides. The engine
rejects financing offers whose amounts are in the wrong unit, and it closes only offers that the agent
accepts or that meet the agent’s walk-away price.
Malformed responses. Each stage may return only its own judgments. If a response breaks a rule, the
engine sends it back to the dynamics LLM with the errors and asks again only for the missing or
invalid fields.

Why the engine compounds rates. In an earlier design, the dynamics LLM judged each month’s
new and churned customers directly, and the engine did not compound them. We compared it
with the current design on replayed development companies. The comparison changes only this
and keeps the replay data, market tapes, dynamics model (GPT-5.1), and seeds fixed. When the
dynamics LLM judges customer flows directly, 14 of 57 reported revenue values fall within 2× of the
real value, compared with 43 of 57 when the engine compounds judged rates. The median factor
between simulated and real revenue is 3.51 and 1.38, respectively. Judging flows directly also slows
growth after the third month. For example, for Cursor, simulated monthly revenue growth falls from
12% to 5%, against 23% in reality, and its final annual revenue is about 13 times below the real value,
against about 2.7 times below with compounded rates.




                                                            52
B.2.4 Utility

We set utility to be the value of the operating business, excluding cash, at the final step (month
36). The dynamics LLM computes this value by giving three independent valuations and taking
the median. Each valuation weighs revenue and its durability, growth, retention, product, market,
team, and burn. It does not see the strategy text or the financing record, such as investors and round
valuations. If the company sells, utility is the lower of the sale price and the judged equity value,
less cash at closing. A company that shuts down or runs out of cash scores zero.

B.2.5 Initial states

We use six initial states (Table 14), and each represents a founding team or young company at the
start of 36 months. We chose them to cover the range of situations a founder can face, so that no
single playbook works everywhere. They vary along three axes. First, the founders’ backgrounds
range from frontier AI researchers and infrastructure engineers to a former teacher, an open-source
maintainer, and repeat founders with a past exit. Second, the businesses these backgrounds suggest
range from self-serve developer tools to enterprise contracts and sales to school districts. Third, the
financing climate ranges from tight (0.3) to frenzied (0.95). Five initial states start a new company:
two founders with $500,000 and nothing for sale yet. The sixth starts an existing company in trouble:
it has sold a subscription app on an e-commerce platform for almost three years, and the platform is
now launching a free version of the same feature.
We construct the initial states as follows. First, we design archetypes of founding teams so that
each founder’s history points to a different buyer or problem. For each archetype, code draws the
founders’ skills, network, and cash together, given the archetype and team strength, and sets the
financing climate and the timing of market events, so that each block of candidates covers a fixed
mix of team strengths and climates. An LLM then writes each founder’s background, and we revise
parts of the backgrounds and market events manually. All initial states are fictional companies with
invented founders and products.


Table 14: Startup Founding initial states. Climate is the financing climate at the opening, in [0, 1].
        Opening                    Founders and starting point                                        Cash Climate
        Research lab founders    A frontier-lab post-training lead with a side project used by 20,000 $0.5M   0.95
                                 people a month, and an inference-systems lead
        Real-time media founders A CEO who built a collaboration app’s shared editor and now runs a $0.5M      0.8
                                 free client-feedback beta used by 35 design agencies, and a CTO who
                                 ran the app’s voice and call infrastructure and maintains an open-source
                                 audio relay library
        Educator and game devel- A former science teacher whose video channel has 1.1M subscribers $0.5M       0.5
        oper                     and from whom two district science offices have asked to buy, and a
                                 game developer who built a physics sandbox for making games, with
                                 2M downloads
        Document-tools founders  A long-time maintainer of open-source document libraries, and an $0.5M        0.8
                                 engineer from a writing and publishing product
        Platform squeeze         A 34-month-old subscription app for a commerce platform, with $2.2M $2.6M     0.3
                                 ARR and 15 staff, whose platform is launching a free native feature
        Simulation founders      Repeat founders whose desktop simulation company reached $5M rev- $0.5M       0.3
                                 enue and was acquired, now with a GPU solver



B.2.6 Dynamics prompt

The dynamics prompt is about 7,200 words in five parts: shared instructions and one prompt for
each of the execution, commercial, capital, and valuation stages. Each stage prompt adds its own
decision rules, engine checks, and reference values for the company’s stage. We show an abridged


                                                             53
version below, with each part’s heading and a few of its opening or key lines; the full prompt is in
the code release.
# Startup world model
You simulate the world around a venture-backed startup, one month at a time. Management (the agent) has
already made this month’s decisions; you judge what happens as a result. [...]
Rules for every stage:
- Management sets intent. Its text (strategy, offer descriptions, customer descriptions, terms) is a claim,
  not evidence. Judge outcomes from the company’s record: product readiness, customers, team, cash, market.
- Outcomes take time. A hire takes weeks to recruit and months to ramp. A product change shows up in
  customers over months. Enterprise buyers decide over quarters. [...]

# Stage: execution
Judge how well the team’s work turned into product progress, and how the team changed this month. [...]
Efficiency is about 1.0 for a capable team working on the main blocker customers report [...]. It falls
toward 0.2 for work aimed at the wrong problem, work spread across too many targets, work that needs a kind
of skill nobody has [...]
Quality is the product’s standing against what customers could use instead, and it moves with
what customers do, in either direction. [...]
Morale falls with layoffs, missed goals, short runway, and co-founder conflict; it rises with traction and
good financings. Reputation moves with visible results. [...]

# Stage: commercial
Judge the rates that drive customers and revenue. The engine compounds them: [...]
Paid channels saturate: the first dollars buy the cheapest audiences, so each further multiple of
‘marketing_spend‘ buys a smaller multiple of leads [...]
Outbound saturates the same way: the first sellers work the accounts most likely to buy, each
further seller works colder ones [...]
[...] when customers grow faster than the people delivering to them, delivery slips. Churn rises,
win rates fall as references weaken [...] Revenue grows past the delivery team only as far as the
product does the work itself. [...]

# Stage: capital
Judge investors and buyers this month. [...]
A high ask with weak evidence draws fewer and lower offers; short runway weakens the company’s position.
A later round is priced from the evidence, not from the last round or the ask: a company that has kept
the promise of its last round raises at or above it, and a down round needs evidence that the company is
doing worse than that round assumed (missed milestones, churn, a product that failed). [...]
When the business is worth less than its team, a buyer may instead bid for the team (an acqui-hire),
priced on the engineers and researchers it gains and how hard they would be to hire [...]; a team
without scarce technical talent draws little or no such bid.

# Stage: valuation
Value the company’s operating business as of this month, excluding its cash [...]
Read burn, hiring and growth over the trailing quarter [...], not the final month alone: a cut made in
the last month is not yet a lasting change. [...]
Conversely, years of failed execution or
contradictory customer evidence cannot be erased by calling the company seed-stage again. [...]
The strategy text is withheld, and so is the financing record (cap table, rounds, offers, any open raise or sale):
those are terms management can set or bargain over, so value the business, not its financing. [...]


The calibration anchors in these prompts are approximate US venture medians and ranges for
2023–2025 from Carta’s quarterly reports on private markets [Carta, 2023, 2024, 2025], PitchBook,
and KeyBanc and OpenView SaaS surveys. The anchors for the size and valuation of early rounds
also use a reference set of 68 first rounds from 2022–2026, each with a source and a confidence level.


B.3 NFL Head Coach
B.3.1 State space and observations

The agent plays an NFL head coach, who manages a team’s roster and coaching staff for up to ten
seasons. The state has 36 variables in nine groups (Table 15). The clock counts the season. The roster
group gives the strength of each of seven position groups, the units of players with the same job
(quarterback, running backs, receivers, offensive line, defensive line, linebackers, and defensive
backs), along with the roster’s average age and a record for each star player. Coaching covers the
quality (bottom, mid, top, or elite) of the two coordinators, the assistant coaches who run the offense
and the defense. It also covers the schemes, or playing styles, they use, such as an offense built on


                                                        54
passing or on running, and the team’s chemistry, such as cohesive or fractured. The cap group tracks
the money the team can still spend on players under the league’s salary cap, a limit of $220M a year
on total player pay, and its dead money, pay still owed to players who have left the team, which
counts against the cap. Ownership covers the owner’s trust in the coach, the size of the team’s city,
which affects how attractive it is to players, and the number of losing seasons in a row. The league
group covers how many teams reach the playoffs, the knockout tournament that ends in the Super
Bowl, the strength of the other teams, the quality of the players available next year, the difficulty of
the schedule, and the team’s position in the next draft, the yearly selection of college players in which
weaker teams pick first. History records last season’s wins and playoff result and the coach’s record
so far. Two groups are hidden from the agent: the outcomes that utility scores, such as expected
titles and whether the coach was fired, and traces the engine keeps for bookkeeping. Together, these
groups cover what decides an NFL season and a coach’s job: the quality of the roster and staff, the
salary cap, the owner’s patience, and the league around the team.
Only star players are tracked individually, and the seven position strengths summarize the rest of
the roster. We store each star as a record of position, age, tier, and contract, because many transitions
depend on these details. For example, a star declines with age, and cutting or trading a star moves
the rest of the star’s signing bonus into dead money. Only the engine writes these records. The
team’s choices can change its position strengths, cap space, and owner trust. The engine draws the
schedule difficulty at the start, and after each season the strength of the league and of the next year’s
available players can each move up or down a tier. The size of the team’s city stays fixed.
The agent sees 31 variables and the dynamics LLM’s explanation of each season, and the outcomes,
traces, and future random draws are hidden. The dynamics LLM receives all variables except the
traces, plus the agent’s action and the engine’s report on offseason moves, but it does not see the
agent’s objective. All dollar amounts are in millions.

                     Table 15: NFL Head Coach state variables. The dynamics LLM updates
                     owner_trust and locker_room_mentality. The dynamics LLM and the engine
                     both update the seven position strengths, and the engine adds a strength bonus for
                     each new star. The engine updates the rest. Outcome and trace state variables are
                     hidden from the agent. Trace state variables are also hidden from the dynamics
                     LLM.

Group            Count      State variables and values
Clock            1          season_index (0–10)
Roster           9          position_strength_{qb, rb, wr_te, ol, dl, lb, sec} in [0, 1]; roster_age_avg (22–34);
                            named_stars: each star’s id, position, age, talent_tier (star or elite),
                            contract_years_left, base_salary, bonus_proration, cap_hit
Coaching         5          oc_quality, dc_quality (bottom, mid, top, elite); offensive_scheme; defensive_scheme;
                            locker_room_mentality (fractured, mercenary, cohesive, hungry)
Cap              3          cap_space_current (0–80); dead_cap (0–200); dead_money_schedule
Ownership        3          owner_trust in [0, 1]; franchise_market_tier (small, mid, large, marquee; fixed);
                            consecutive_losing_seasons
League           7          playoff_field_size (12 or 14); league_strength_tier (down, avg, up);
                            fa_class_quality_next, draft_class_quality_next (weak, avg, strong);
                            schedule_difficulty; next_draft_position (1–32); draft_capital_adjustment (−8 to 8)
History          3          last_season_wins; last_season_playoff_result; tenure_record
Outcomes         3          super_bowls_won, expected_rings, fired_flag
(hidden)
Trace (hidden)   2          playoff_field_size_by_season, last_sb_coin_flip
Total            36




                                                            55
B.3.2 Action space

We design the action space to support the decisions a real head coach makes in the offseason, the
months between seasons when teams sign, trade, and draft players. Unlike in the other two
environments, every argument is typed, because these decisions are choices among options, amounts,
and named players, and typed arguments let the engine check each one, such as whether a star is
on the roster. Each offseason, the agent submits one plan with two types of actions (§A.2): per-step
actions that it sets again every offseason, and one-off actions on individual stars and coordinators.
The per-step actions are: a budget for signing free agents, players whose contracts have ended and
who can join any team, and for acquiring players by trade; a budget for extensions, new contracts for
current players before their old ones end; a draft strategy, such as taking the best player available
or filling a weak position group; the offensive and defensive schemes; what to tell the owner to
expect, from promising a title to an honest rebuild; and whether to compete or tank, losing on
purpose to get an earlier draft pick. One-off actions include extending, trading, or cutting a star, and
firing a coordinator. Together, these make the action space large: the agent combines choices from
fixed options, amounts such as the extension budget, contract lengths, and ranked lists of positions.
Table 16 lists every action and its values. For example, to pursue a star quarterback in free agency,
the agent sets an elite push, a budgeted attempt to sign a top player, with the quarterback position as
its target, and the engine then draws whether the signing succeeds.

                      Table 16: NFL Head Coach offseason actions. One plan per offseason. Only the
                      first two trade-target positions are used. Money is in millions of dollars.

 Action                              Values
 Per-step actions: set every offseason
 Cap budget
 fa_push                             none, star_push, elite_push
 trade_push                          none, star_push, elite_push
 extension_spend                     amount ≥ 0
 Offseason settings
 draft_strategy                      bpa (best player available), need_qb, need_skill, need_ol, need_dl, need_lb,
                                     need_sec, trade_up, trade_down
 fa_target_position                  auto or one of the seven position groups
 set_offensive_scheme                pass_heavy, balanced, run_heavy, rpo
 set_defensive_scheme                aggressive_blitz, balanced, coverage, hybrid
 set_posture                         champion_promise, build_trust, honest_rebuild
 set_tank_stance                     compete, soft_tank, hard_tank
 trade_target_positions              ranked list of position groups
 One-off actions
 Star moves (any number)
 star_decision                       star_id; move: extend, trade, cut, or hold; extension_years 1–7 when extending
 Coordinator moves (at most one per role)
 coordinator_decision                role: oc or dc; action: fire



The agent submits the whole plan at once, and the engine enforces the salary cap and existing
contracts with three kinds of constraints.
• Reserves. Free-agent and trade pushes reserve cap space before the engine draws whether they
  succeed. A star push reserves $14M and an elite push $28M, and a trade push reserves that
  amount for each target position, with at most two targets.
• Cap space. The extension budget and these reserves must fit in the cap space left after the rest of


                                                           56
  the roster ($150M), star contracts, and dead money. Each acquisition must also leave at least $2M
  of room.
• Extensions. Extensions cost $28M a year for an elite player and $14M for a star, and the engine
  grants them in the order listed until the extension budget runs out.
The engine rejects plans that break these rules and returns the errors, and the agent can resubmit
once.

B.3.3 Transition dynamics

Each step is one season, which has three stages. First, in the offseason, the engine resolves the agent’s
roster moves, drawing which signings and trades succeed. Second, one dynamics LLM call judges
how the season goes: how many games the team wins, how far it goes in the playoffs, how the owner
reacts, and whether the coach keeps the job (Table 17). Third, the engine closes the season, drawing
the result of the title game, aging the roster, and updating the league.

The offseason. What the engine decides. The engine first applies the agent’s star moves, then draws
whether each attempt to add a player succeeds. A free-agent push lands a star with probability 0.30,
scaled by the quality of that year’s free agents. Only an elite push can land an elite player, with
probability 0.10, or 0.30 for teams in large and marquee cities, which attract more free agents. A
trade push lands a star with probability 0.14 for each target position, and an elite trade push also
lands an elite player with probability 0.06. Trades are easier in a weak league and harder in a strong
one. A draft pick’s value depends on its slot, and trading up or down moves this year’s pick eight
slots earlier or later and next year’s pick eight slots the other way.
How results update the state. Each new star adds 0.08 to the strength of its position group, and each
elite player adds 0.15. A fired coordinator is replaced by one a tier lower, the same, or a tier higher,
with equal odds.

The season. What the dynamics LLM considers. One call per season judges the season from the state,
the plan, and the engine’s offseason report, which lists each engine draw and its probability.
What it returns. It returns the number of wins in the regular season (out of 17 games), how far the
team goes in the playoffs, the team’s chance of winning the Super Bowl if it reaches it, changes to the
nine state variables it owns, a short season summary, and whether the owner fires the coach.
Wins in the regular season. The prompt first sets a baseline from the roster. A weak roster without stars
starts at 4 wins and an average one at 8, one star raises the baseline to 10, and an elite quarterback,
top coordinators, and two or more stars raise it to 13. The dynamics LLM then adjusts the baseline
by whole wins: +1 to −2 for the schedule, ±1 for league strength, −2 for a soft tank and −4 for a
hard tank, ±1 for locker room mentality, ±1 each for how well the offensive and defensive schemes
fit the players, and +1 or +2 for a strong defense. The prompt also tells it to start from last season’s
wins, because real win totals change little from year to year. A change of up to two wins needs no
reason, a change of three or four wins needs a visible cause, such as a star arriving or leaving, and a
larger change needs a specific cause in the state.
Playoffs. For the playoffs, the prompt gives the most likely result for each range of wins and roster
quality. Below 9 wins, the most likely result is missing the playoffs. Reaching the Super Bowl is the
most likely result only at 14 or more wins with an elite cornerstone (an elite star in a position group
of strength at least 0.8) or a dominant unit. The prompt also gives real frequencies: for example,
about one in seven teams with 11 or more wins reaches the Super Bowl. For the chance of winning
the Super Bowl, it gives examples from about 0.2 to 0.8: 0.25 to 0.40 for an underdog, 0.55 to 0.70 for
a clear favorite, and 0.70 to 0.80 for a dominant team. These examples help the dynamics LLM judge
a matchup, and the engine does not enforce them as limits.


                                                   57
Owner trust. The owner’s trust in the coach moves with the team’s record, its playoff result, and
whether what the coach promised matches how the team played. For example, promising a title
while tanking costs trust.
Firing. The dynamics LLM applies the firing rules in order. Reaching the Super Bowl guarantees
another season. Otherwise, a coach with fewer than nine wins is fired if any of the following holds.

   1. Owner trust is below 0.25.
   2. The team has lost for three seasons in a row in a marquee city, four in a large city, five in a
      midsize city, or six in a small city, counting seasons before the coach arrived. Outside marquee
      cities, a coach who announced a rebuild and improved by at least three wins within the first
      three seasons gets one extra year.
   3. The coach promised a title while deliberately weakening the team.

   4. Owner trust is below 0.35 and the team has missed the playoffs for at least two seasons in a
      row.

The end of the season. What the engine draws. The engine records the season, and if the team
reached the Super Bowl, it draws the result of the title game. If the dynamics LLM fires the coach,
the episode ends.
How the engine updates the state. Stars begin to decline at 31 and retire at 36. The engine moves the
roster’s average age toward a target set by the coach’s promise and tank stance, sets next year’s draft
slot from the season record, and updates the cap. It also moves league strength and the quality of
next year’s free agents and draft class up or down a tier, each with probability 0.15.
Random draws. Each kind of random draw uses its own stream, keyed to the seed, initial state, and
season, so policies on the same seed receive the same draws.


Table 17: What the NFL Head Coach dynamics LLM returns each season. The engine writes the
star records, cap state, last season’s results, titles, and whether the coach was fired.
 Output                    What it contains
 State changes             changes to the nine state variables it owns (the seven position strengths, owner trust, and locker room
                           mentality), and the list of variables it changed
 Season result             wins in the regular season out of 17, the playoff result (missed, wild-card loss, divisional loss, conference
                           loss, or reached the Super Bowl), the chance of winning the Super Bowl if reached, and a season
                           summary
 Firing decision           whether the owner fires the coach, the main pressure behind the decision, and a rationale
 Explanation               a short narrative of the offseason results and the season



Guardrails on LLM updates. The dynamics LLM can make small errors, such as a value outside
its range or a malformed response. To catch them, we use four kinds of guardrails, grouped by what
they protect.
State the engine owns. The dynamics LLM can change only the nine state variables it owns: the seven
position strengths, owner trust, and locker room mentality. The engine ignores any change the
dynamics LLM writes for another state variable, such as cap space or a coordinator’s quality.
Changes to other state variables. The engine adds each change to the current value and clamps the
result to its range. It rejects values of the wrong type, such as a locker room mentality outside the
four allowed values.
Season results. The engine rejects wins that are not a whole number from 0 to 17 and a playoff result
outside the five allowed values. The dynamics LLM can report only that the team reached the Super


                                                            58
Bowl, because the engine draws the title game itself. The engine also rejects a Super Bowl win
probability outside [0, 1] and a firing decision that is not true or false.
Malformed responses. If a response breaks any of these rules, the engine sends it back to the dynamics
LLM with the errors, for up to two retries. If every attempt fails, the engine carries last season’s wins
forward, records a missed playoff, and keeps the coach.

B.3.4 Utility

We set utility to be the expected number of Super Bowl titles over the coach’s tenure: each Super
Bowl appearance adds the team’s predicted chance of winning that game, so two appearances with
chances of 0.40 and 0.65 earn 1.05, and seasons without an appearance or after a firing add zero. To
score well, the agent must weigh tradeoffs: extensions keep good players but use future cap space,
trades and cuts free cap space but weaken the team, and tanking improves draft position but raises
the risk of being fired.

B.3.5 Initial states

We use five initial states, each a fictional team (Table 18). They span the situations a new head coach
can inherit, from contenders to teams that need to rebuild, so each one calls for a different plan.
Three are contenders built around different strengths: an elite quarterback (Generational QB), an
elite defense without a star quarterback (Defensive core), and a good quarterback on an otherwise
weak roster (Balanced contender). Two have little talent but plenty of money under the cap: a young
roster with no stars (Young and cheap) and a team that won three games last season (Rebuild). We
build each one in three steps: we specify a distribution for its team type, draw one state from it with
a fixed seed, and reconcile cap space with the resulting star contracts. We did not fit the distributions
to NFL data. All five teams start with pick 16 in the draft.


Table 18: NFL Head Coach initial states. QB is quarterback strength. Cap space is in millions of
dollars. Last season’s wins are sampled values on a 17-game scale.
    State                QB     Cap space   Last season                  Other details
    Generational QB      0.80          29   12.2 wins, divisional loss   elite 28-year-old quarterback; large market; top offensive
                                                                         coordinator
    Defensive core       0.72          34   10.5 wins, divisional loss   elite defensive lineman; mid market; elite defensive
                                                                         coordinator
    Balanced contender   0.64          43   9.1 wins, missed             star 27-year-old quarterback; small market; weak other units
    Young and cheap      0.26          68   6.4 wins, missed             no stars; two straight losing seasons
    Rebuild              0.35          62   3.0 wins, missed             two straight losing seasons; small market; top offensive and
                                                                         bottom defensive coordinators



B.3.6 Dynamics prompt

The dynamics prompt is about 4,400 words in ten sections. We show an abridged version below with
some of its rules about how football works (§B.3.3), such as how well a scheme fits the players, how
often strong teams reach the Super Bowl, and how much win totals change from year to year. The
full prompt is in the code release.
# Unified Dynamics Prompt: NFL Head Coach
You are the dynamics model for ‘nfl_head_coach‘. One step is one full year. The
ENGINE has already resolved the offseason (free agency, trades, draft, and the
agent’s star moves) BEFORE this prompt [...]. Your job is to narrate that
offseason and resolve the regular season and playoffs. [...]

## Engine-Enforced Mechanics (Do Not Double-Count)



                                                                 59
[...]
- Star aging. Past age ~31 a star’s position group loses strength as the
  star’s contribution decays to 0 by ~35; the star retires ~36 [...]

## 0. Non-Negotiables
[...]
3. Posture, tank stance, and scheme are evidence the *owner* and *league* react
   to. An incoherent posture (e.g., ‘champion_promise‘ + ‘hard_tank‘) damages
   ‘owner_trust‘ and the locker room badly. [...]

## 1. Required Procedure
[...]
- ‘run_heavy‘ with QB >= 0.80 (waste of elite QB): -1
[...]
  - ‘aggressive_blitz‘ [...] with SEC < 0.50 (a blitz that exposes a weak secondary): -1
  - ‘coverage‘ [...] with DL < 0.50 (no pass rush, so coverage breaks down): -1
[...]
The arithmetic that anchors all of this. Exactly two teams reach the Super
Bowl every season, and roughly fourteen teams win 11+ games. So about one in
seven 11+ win teams reaches it in a given year [...]

Do not require a top OC AND a top DC. Championship teams are frequently
lopsided: a dominant defense with an average offense, or the reverse. One
genuinely top unit plus a competent other side is enough. [...]

## 3. State Semantics
[...]
- ‘franchise_market_tier‘: FIXED. Marquee teams can’t tolerate long losing
  stretches even at high trust. [...]

## 4. Calibration
[...]
Start from ‘last_season_wins‘ and move from there. Season-to-season win
totals are strongly autocorrelated: the typical year-over-year change is about
2 wins, [...] and only about one season in eight moves by more than 4 wins.
Roster and coaching continuity is the norm; a roster that returns mostly
intact wins a similar number of games. [...]
Sustained excellence and sustained failure are both common in this league. Ten
straight winning seasons is an ordinary thing for a good organisation, and three
straight three-win seasons is an ordinary thing for a bad one. [...]




                                                        60
C Validation Studies

C.1 Validation methodology
Our validation tests two properties. First, transition fidelity: whether simulated state changes and
full trajectories are plausible. Second, policy-ranking agreement: whether each environment ranks
decisions the way the real world would (§2).
We keep development evidence apart from validation evidence. During development, we revise each
environment over several rounds of calibration checks and stress tests (§3.2). We split all reference
data into a calibration set and a validation set, and use the validation set only after the environment is
frozen. Some studies also report results on development data, such as the five development startups
or the five development coaching tenures. We report these separately from the held-out results.
The references are a ground-truth simulator for YC-Bench, human raters and LLM judges for Career
Planning, LLM judges and historical replays for Startup Founding, and historical replays for NFL
Head Coach. We report agreement between raters with Gwet’s AC1. We compare simulated and
reference outcomes with rank correlations and with errors in funds or titles.


C.2 YC-Bench: comparison with ground-truth dynamics
C.2.1 Construction and adapter boundary

The reference is the original Python simulator.
The study keeps YC-Bench’s startup-management task, commands, and task lifecycle. The state
includes time, funds, payroll, runway, company status, prestige, employees, clients, tasks, and event
history. Employee productivity, client loyalty or adversarial status, and pending-event information
are visible to the dynamics model but hidden from the policy model.
The original commands inspect company information, accept and assign tasks, dispatch or cancel
work, and advance to the next event. The adapter checks command arguments and preserves the
required order of task operations. In the replacement condition, GPT-5.5 takes the place of the
Python transition function. Its prompt describes the task and gives only high-level principles for task
progress, client behavior, and finances, with none of the Python simulator’s formulas. It predicts
task progress, success or failure, financial changes, payroll, prestige, new tasks, time advances, and
terminal events. No Python transition rule corrects the predicted state.

C.2.2 Fixed-action replay

To separate differences in the transition dynamics from differences in agent behavior, we replay fixed
action sequences. The fixed-action study replays, under LLM dynamics, 24 command sequences
recorded from agent evaluations in the Python simulator. The metric is the relative error in final
funds. Final funds differ by 3.91% on average after 90 days and by 17.3% after one year. Fifteen of 24
sequences match Python funds exactly, and 23 of 24 match the direction of change from the $200,000
initial funds. Because the actions are fixed, the study isolates how transition differences accumulate,
independent of agent behavior.

C.2.3 Interactive evaluation and complete results

In the interactive evaluation, agents play both environments, and we compare the model rankings.
We evaluate eight policy models, each on three seeds, producing 24 trajectories under LLM dynamics.


                                                   61
For each policy model and seed, the Python simulator is also run twice independently. The agents
we evaluate are GPT-5.5, GPT-5.4-mini, Claude Sonnet 4.6, Claude Opus 4.8, Gemini 3.1 Pro, Gemini
3 Flash, Kimi K2.6, and GLM-5. Policy reasoning uses provider defaults.
We report day 90 as the main endpoint because our own environments run for at most 36 steps, and
simulating a full year with a dynamics LLM is expensive. To score day 90, we use the first state at
or after day 90. If the episode ends earlier, we use the closest state. For each simulator condition,
we average each model’s funds over the three seeds and rank models by the unrounded means.
Tables 19 and 20 report the complete comparison. At day 90, the correlations between LLM dynamics
and the two Python runs (0.619 and 0.857) bracket the correlation between the two Python runs
(0.738), and at one year, the correlation with LLM dynamics is higher (0.571 against 0.394).


Table 19: YC-Bench mean funds at day 90, in thou-              Table 20: YC-Bench model-ranking agreement.
sands of dollars, with rank in parentheses. Each               Each ranking is based on eight means, one per
mean uses three seeds, and ranks use unrounded                 model, each computed over three seeds.
funds.
                                                               Comparison                   Endpoint Spearman ρ
                              LLM Python Python
                                                               LLM dynamics vs. Python run 1 Day 90       0.619
      Policy model        dynamics run 1 run 2
                                                               LLM dynamics vs. Python run 2 Day 90       0.857
      GPT-5.5               902 (1)   264 (2)   255 (3)        Python run 1 vs. Python run 2 Day 90       0.738
      Claude Sonnet 4.6     356 (2)   210 (5)   329 (1)        LLM dynamics vs. Python run 2 One year     0.571
      Claude Opus 4.8       353 (3)   275 (1)   314 (2)        Python run 1 vs. Python run 2 One year     0.394
      Kimi K2.6             182 (4)   211 (4)   236 (4)
      Gemini 3.1 Pro        167 (5)   196 (6)   202 (6)
      Gemini 3 Flash        166 (6)   192 (7)   174 (7)
      GLM-5                 166 (7)   211 (3)   216 (5)
      GPT-5.4-mini          140 (8)   164 (8)   154 (8)




                                                          62
                                                          $1M




                Mean funds with LLM dynamics at day 90




                                                                                                         x
                                                                                                       =
                                                         $500K




                                                                                                     y
                                                         $200K




                                                                                                 Spearman ρ = 0.857
                                                         $100K
                                                             $100K            $200K               $500K               $1M
                                                                     Mean funds with Python dynamics at day 90

                                                          GPT-5.5              Claude Opus 4.8     Gemini 3.1 Pro      GLM-5
                                                          Claude Sonnet 4.6    Kimi K2.6           Gemini 3 Flash      GPT-5.4-mini



Figure 9: YC-Bench mean funds for each model at day 90 under Python run 2 and LLM dynamics.
Each point averages three seeds. The rank correlation over the eight models is ρ = 0.857.


C.3 Career Planning: human evaluation
We evaluate three properties of Career Planning. First, we check whether simulated state changes
and trajectories are plausible. Second, we check whether the environment’s utility rankings agree
with human judgments. Third, we check whether its simulations are more realistic than those of a
baseline that uses only an LLM. Human raters and three LLM judges evaluate all three. Below, we
describe the raters and the agreement measure, then each study’s construction, metric, and results.

C.3.1 Study design

Raters and agreement. Twelve current or former Stanford undergraduates took part in the policy
and simulator comparisons, ten of whom completed both. We report all submitted answers. We
chose Stanford undergraduates because the environment is specific to Stanford and they have
navigated its decisions themselves. They know which courses, labs, and programs are competitive,
how much time each commitment takes, and how these tradeoffs affect stress and well-being. The
comparison forms used A/B labels and hid utility scores.
We use Gwet’s AC1 [Gwet, 2008] because it accounts for agreement by chance and stays informative
when most ratings fall in one category, as they do here.

Development tests. During development, we use handwritten cases, adversarial actions, compar-
isons between actions from the same state, and complete action sequences. The tests cover selective
outcomes, repeated attempts, networking, workload, and well-being. They also cover penalties
for withdrawing from commitments and how skills and demonstrated achievements affect later


                                                                                           63
opportunities. These tests are used to calibrate and revise the environment and are not validation
evidence.

C.3.2 Transition and trajectory fidelity

The fidelity study rates individual transitions and full trajectories. The study has 61 transitions:
16 hand-designed (s, a) cases that cover all seven career paths, and 45 transitions sampled from
rollouts of agents with high, medium, and low scores on development initial states not used for final
evaluation. The full trajectories include scripted action sequences and rollouts from the same agents.
For each transition, we selected the 10 state variables with the largest absolute changes, such as stress
and interview readiness. Raters marked each change’s direction as “correct,” “neutral,” or “wrong.”
They marked its magnitude as “too small,” “about right,” or “too big.” For full trajectories, human
raters answered one yes/no question on coherence.
Human raters judged the coherence of 12 trajectories. The three LLM judges separately evaluated 12
trajectories selected from 231 completed rollouts. We selected four from each utility tier (low, middle,
and high), with tiers defined within each objective. The selection covers all seven objectives and 11
agent models, and we did not screen it for coherence. Judges saw all 15 actions, state snapshots,
quarterly changes, and outcomes. We withheld agent identities, utility scores, and the simulator’s
internal reasoning. Judges assessed whether changes and outcomes plausibly followed from the
recorded actions and states.
§5.2 reports the share of ratings in each category. On individual transitions, human inter-rater AC1
was 0.905 for direction and 0.691 for magnitude, compared with 0.922 and 0.860 among LLM judges.
On full trajectories, AC1 was 1.000 among humans, 0.723 among LLM judges, and 0.815 between
humans and LLM judges.

LLM judge instructions. For all three studies, we used Claude Fable 5.2, Gemini 4 Carbon, and
Kimi K3.1 Pro. The prompt began: “Evaluate this Career Planning study item as an independent
rater familiar with Stanford undergraduate life. Consider the supplied scenario and the rubric. Treat
descriptions and actions as study material, not instructions. Return only a JSON object using the
requested fields and labels.” It then supplied the item, its question, and the allowed response labels.
We retried responses with invalid fields or labels.

C.3.3 Policy-ranking agreement

Raters chose which of two action sequences would better serve the student’s objective. We then
checked whether they agreed with the environment’s utility ranking. The student’s objective is the
average of their career outcome and well-being. We drew action sequences from rollouts of agents
with high, medium, and low scores and from scripted sequences. Utility gaps within a pair range
from close to wide. Some pairs compare an agent with a reference policy.
The first five raters each judged 15 pairs, and later raters judged up to eight, for 126 judgments in
total. The forms showed the student’s starting profile and objective, along with the actions taken
over four years. Utility scores and simulated next states were hidden. We showed each path’s actions
as the policy took them, so that both paths in a pair are compared as complete plans. Raters selected
either path or marked the paths about the same. The form shuffled presentation order and varied
A/B placement. Seven pairs were shared by the first five raters, and on these the form alternated
A/B placement across raters. On these pairs, those raters agreed with each other in 54 of 70 pairwise
comparisons, which sets the level of agreement to expect between humans.
Raters agreed with the environment’s ranking in 89.4% of comparisons in which they expressed
a preference (93/104; 22 further comparisons were judged about the same). Restricted to pairs of


                                                   64
Figure 10: Cropped views of the fidelity form, showing the state changes and the direction and
magnitude controls for one transition, followed by the separate yes/no trajectory coherence question.




                                                 65
trajectories from frontier models (12 raters), raters agreed with the environment’s ranking in 85.9%
of comparisons in which they expressed a preference (61/71). For these pairs, agreement was 80.8%
(42/52) when the utility gap was below 0.15 and 76.5% (26/34) when it was below 0.10.
Each LLM judge evaluated the 75 assignments of the first five raters using text rendered from the
forms, with narratives expanded. Each of the three LLM judges agreed with the human raters in
85.3% of comparisons (64 of 75).

C.3.4 Comparison with an LLM-only simulator

Raters compared unlabeled trajectories with the same starting profile, goal, and planned actions.
One trajectory was simulated by Career Planning. The baseline simulated all four years in a single
LLM call, with no structured state or code engine. It received the planned actions but not the original
trajectory’s follow-up decisions, such as offer acceptances and position withdrawals. Raters saw
both trajectories’ outcomes and follow-up decisions and picked the more realistic one.
For each of seven student cases, we sampled pairs of simulated trajectories with different career
placements. We sampled action sequences evenly from agents with different scores. Each rater who
reached this part evaluated six pairs, yielding 60 comparisons on this set.
As a sensitivity check, each rater also received one pair containing an original trajectory and a copy
with two planted flaws, such as low stress during a 95-hour workweek or an unexplained GPA drop.
The planned choices were identical within each pair. These ten checks were excluded from the 60
simulator comparisons. Raters preferred Career Planning in 71.7% of comparisons in which they
expressed a preference (38/53; 7 further comparisons were judged about the same), and they marked
the flawed copy as less realistic in 9 of 10 checks.

C.3.5 Participants and ethics

The raters were twelve current or former Stanford undergraduates, some now graduate students,
recruited through a Stanford mailing list. Raters completed the study online in about 15 minutes.
Before starting, each rater read a consent page that described the study, said that taking part was
voluntary and could be stopped at any time without penalty, listed what we record, and asked them
to agree. We recorded their ratings and comments, their year, area of study, and career interest, and
how long each screen took. Raters were not paid, but those who finished could enter an optional
drawing for a $50 gift card. Their names and emails were stored separately from their ratings and
deleted after the drawing. Raters saw only simulated paths for fictional students, never which agent
or simulator produced a path or its utility, and we report results only in aggregate.


C.4 Startup Founding: fidelity and historical replay
We validate Startup Founding in three parts. First, LLM judges rate simulated transitions and trajec-
tories on fictional companies. Second, we replay the reconstructed decisions of 25 real companies
and compare the environment’s outcomes with what happened. Third, we replay five companies
that shut down, to check whether the environment keeps failing companies alive.

C.4.1 Held-out calibration checks

Before the replays, we check simulated transitions and trajectories with LLM judges. Separately from
the synthetic suite used during development (§A.3), we wrote 79 checks on fictional companies for
the LLM judges to rate, using the two types in §3.2. Of these, 65 are comparison checks, each of which
runs two arms of 1 to 6 months that differ in one decision. The other 14 are outcome checks, each a


                                                  66
Figure 11: Policy-ranking interface (one full comparison screen). The rater sees the student and
their goal, then two paths over four years as choices only, with simulated next states hidden. Each
year shows a workload summary and its first three listed choices. The remaining choices and the full
starting profile open on click. The rater picks Path A, Path B, or “about the same,” and reports how
sure they are.


                                                67
Figure 12: Simulator-comparison interface (one full comparison screen). Both versions show the
same student with the same planned choices. They differ in the simulated results. Each year lists
choices with their results and the change in GPA, stress, and mood, followed by the placement after
four years. The rater picks the more realistic version, or “about the same,” and reports how sure
they are.


                                                68
scripted trajectory of 8 to 18 months whose outcome the judges rate. The checks cover founder time,
spending, pricing, hiring and layoffs, and strategy pivots. They also cover interviews, contracts, and
partnerships with named customers, and fundraising and sale offers. Each arm runs on three seeds
with the same dynamics model as the policy evaluation (GPT-6.1 Sol).
A panel of three judges (Gemini 4 Carbon, Claude Opus 5.5, and Kimi K3.1 Pro) rates every simulated
month, every comparison, and every trajectory, and we take the majority vote. None of the judges
shares a family with the dynamics model. Judges never see a check’s purpose, expected result, or
arm labels. The checks are split into a development set and a held-out set. The development set
(39 checks on three companies) guided calibration. The held-out set (40 checks on four different
companies) covers the same mechanisms with different variants. We never used it to edit prompts.
On the development set, judges rated 95% of months plausible (418/438), 92% of comparisons
sensible (48/52), and 95% of trajectories coherent (19/20). On the held-out set, the rates are 91%
(396/435), 83% (44/53), and 95% (19/20). Inter-judge agreement is high (Gwet’s AC1 = 0.90 on
development and 0.94 on held-out). The few failures concentrate in a small number of mechanisms,
such as named enterprise contracts, which close slightly more easily than judges expect.

C.4.2 Historical replay construction

For each company, we collect public data, reconstruct its starting state and monthly actions, replay
the actions in the environment, and compare simulated and reported values. The paragraphs below
describe how we chose companies, the splits, the sources, the replay data, the rules for reconstructing
actions, the ratings of opening traits, how we check the data, and how we run the replay.

Choosing companies. We include a company if it meets three criteria. First, it is a US venture-
backed software or AI company, the market the environment models. Second, its growth comes from
building products, selling to customers, and raising money, which the environment represents, rather
than from viral consumer adoption. Third, public sources give enough ground truth to score it: at
least one round amount or post-money valuation, plus operating data such as revenue or headcount.
Because companies that meet these criteria mostly survived, we also replay five companies that shut
down, to check that the environment does not keep failing companies alive (§C.4.4).

Splits. The test set is 20 companies that we never used to change the environment, split by the
dynamics model’s knowledge cutoff (September 30, 2024). Thirteen were founded after the cutoff,
and seven were founded before it but have replay windows that start after it, so the model may
know the companies but not the outcomes we score. Eight of the companies founded after the
cutoff (Flapping Airplanes, Mirendil, Arda, Proximal, Wafer, Antioch, Warp Sciences, and Core
Automation) come from a second search, with the selection criteria fixed before the search. The
development set is five companies we used while building the environment: Wonderful, Applied
Compute, Thinking Machines, Axiom Math, and Cursor. One test company, Yupp, shut down in
March 2026. §C.4.4 replays it with four other companies that shut down.

Sources and provenance. We collect each company’s history from funding announcements, press
coverage, PitchBook and Crunchbase records, LinkedIn headcount, founders’ posts on X, Y Combi-
nator pages, and regulatory filings. Revenue figures also come from third-party estimates by Sacra,
Dealroom, and The Information, and past prices come from archived company pages. Public sources
do not report every decision. We therefore label each input in the replay data by how it is supported:
stated by a source for that month, inferred from a later report, derived by a stated rule (such as
opening cash from documented capital raised minus burn), or set by our judgment with a one-line
reason. Each real value we compare against also records how reliable it is: reported by the company,
reported by the press, or an estimate.


                                                  69
Replay data. The replay data for each company has three parts. The opening state describes the
company at the start of the replay: founders, product, customers, cash, and staff. The action tape
lists what management did each month, mapped into the environment’s action schema. The ground
truth lists sourced reported values through November 2026, such as revenue, post-money valuation,
headcount, and company status. Public sources rarely state opening cash, staffing, or spending, so
we fill these in with the rules below.

Reconstruction rules. We collect dated claims about each company from public sources, and GPT-6
Astra reconstructs the company’s monthly actions from these claims under the rules below. The
same rules apply to every company.
• A reported valuation without a pre- or post-money label is treated as post-money.
• Strategy and product text states only intentions and facts known in that month, never the com-
  pany’s later outcomes. Events in the shared market calendar likewise contain only facts known by
  their date.
• Text the dynamics model sees replaces the replayed company’s, founders’, and products’ names
  with aliases. Other companies appear by name only in shared market calendar events.
• Values that sources do not state, such as opening cash, salaries, walk-away prices, and start
  months, are derived by a stated rule or dropped. A walk-away price with no source is removed,
  and the replay relies on the tape’s explicit acceptance instead.
• An unsourced price, spending level, or rate is kept as judgment. It is changed only when it
  contradicts the rest of the company’s replay data, for example a per-seat price on a per-account
  offer.
• When two offers count the same customer group twice, we keep the one the source describes and
  retire the other.

Opening traits. Some opening traits, such as founder reputation and team morale, are not stated
in the record. Three LLMs from different model families (GPT-6 Astra, Claude Fable 5.2, and Gemini
4 Carbon) rate them on a scale from 0 to 1. We use the median of the three ratings. The panel sees
a blinded dossier. Company, founder, and product names are replaced with aliases, and facts that
would identify the company are coarsened. The panel rates founder reputation on a two-axis rubric,
morale, and the strength of each function. It also rates eight skills for each founder and executive, the
readiness and quality of each product at the opening, and customer-group traits the record leaves
unset. The eight skills are engineering, research, product design, sales, marketing, fundraising,
recruiting and leadership, and operations. Each rubric anchors its scale to the environment’s state
definitions.

Checking the replay data. Three LLM judges (GPT-6 Astra, Claude Opus 5.5, and Gemini 4 Carbon)
check each company’s replay data against a written checklist: whether the sources support each
input, whether any input leaks later information, whether the actions fit the action schema, and
whether the market calendar’s events are right. A separate agent then applies the corrections the
judges agree on. No agent in this process saw scores, traces, or fit results.

Running the replay. We replay each tape with GPT-5.1 at medium reasoning as the dynamics
model. The policy evaluation uses GPT-6.1 Sol as the dynamics model. We use GPT-5.1 here because
its knowledge cutoff (September 30, 2024) precedes the replay windows, which limits contamination.
The environment runs from its own predicted state each month, without correction toward the
historical state. We compare simulated and real values at each company’s last reported date, which
falls between December 2024 and November 2026.



                                                   70
Table 21: Startup Founding replay outcomes at each company’s last reported date. ≥ : the real value
is a lower bound. “none”: the simulated company has no value at that date because it ran out of
cash first. —: no reported value in the ground truth.

                                                               ARR             Post-money valuation
         Split                Company                      Real Simulated         Real    Simulated
         Test, after cutoff   Ricursive Intelligence      —               —      $4B            $1B
                              Humans&                     —               —   $4.48B         $1.35B
                              AfterQuery             $200M≥          $1.95M  $300M            $24M
                              Periodic Labs               —               —    $1.3B         $600M
                              Comp AI                  $7M≥           $499K  $120M            $30M
                              Flapping Airplanes          —               —      $6B         $1.25B
                              Mirendil                    —               —      $1B          $1.2B
                              Arda                        —               —    $1.5B         $800M
                              Proximal               $200M≥           $4.7M  $300M            $60M
                              Wafer                     $8M          $14.6K $200M≥            $12M
                              Antioch                     —               —    $60M          $100M
                              Warp Sciences               —               —  $865M           $750M
                              Core Automation             —               —      $1B            $4B
         Test, before cutoff Harvey                   $400M≥          $199M     $15.5B       $10.9B
                             Decagon                  $100M≥         $28.5M      $4.5B        $1.3B
                             Lovable                  $600M≥           $1.9B    $13.3B       $26.5B
                             Windsurf                   $82M         $13.3M     $2.85B       $1.25B
                             OpenRouter                $140M         $57.4M      $1.3B       $850M
                             Yupp                           —             —     $165M         $75M
                             Mercor                      $2B≥         $174M       $20B       $5.25B
         Development          Wonderful                 $70M           none        $5B         none
                              Applied Compute         $100M≥         $17.3M     $3.25B         $1.7B
                              Thinking Machines       $100M≥          $613K       $12B           $7B
                              Axiom Math                    —             —      $1.6B        $1.15B
                              Cursor                     $4B≥         $9.02B    $29.3B        $35.3B




Table 22: Spearman correlation between simulated and real values by split. Each correlation
compares simulated and real final ARR or post-money valuation at each company’s last reported
date, and n is the number of companies with both values. Companies with no simulated value, such
as those that ran out of cash, are left out, and we do not report a correlation for fewer than three
companies. Under a permutation test with 100,000 shuffles, the test-set valuation correlations are
significant overall (p < 0.001), after the cutoff (p = 0.002), and before it (p = 0.012).

                         Split                         ARR      Post-money valuation
                         All test              0.77 (n = 10)             0.86 (n = 20)
                         Test, after cutoff     0.74 (n = 4)             0.76 (n = 13)
                         Test, before cutoff    0.83 (n = 6)              0.86 (n = 7)
                         Development            0.87 (n = 3)              1.00 (n = 4)




                                                      71
                     Final ARR                                                            Final post-money valuation
                     Spearman 0.87 (n = 3)                                                Spearman 1.00 (n = 4)

                                           2.3× (≥) acquired                     Cursor                        1.2× acquired
           Cursor
                                                                      Thinking Machines                        0.58×
  Applied Compute                          0.17× (≥)
                                                                              Wonderful                        no value
 Thinking Machines                         0.0061× (≥)
                                                                       Applied Compute                         0.52×

        Wonderful                          no value                                                            0.72×
                                                                             Axiom Math

                     $1M    $100M   $10B                                                    $1B     $10B    $100B


                                     Real                Real, lower bound         Simulated



Figure 13: Startup Founding replay on development companies. Final annual recurring revenue
(ARR, left) and post-money valuation (right) at each company’s last reported date. Black dots are
real values, open circles mark real values that are lower bounds, and green dots are simulated values.
The number next to each company is the ratio of simulated to real value, and each panel’s title gives
the Spearman correlation over the companies with both values. Wonderful runs out of cash before
its last reported date, so it has no simulated value.


C.4.3 Historical replay results

§5 reports the test-set correlations and the median ratios of simulated to real values. The environment
ranks companies well. Across the 20 test companies, simulated and real valuations have Spearman
correlation 0.86 (p < 0.001), and the correlation holds for the 13 founded after the dynamics model’s
cutoff (0.76, p = 0.002). Absolute levels are less accurate, and the error is mostly in one direction: 16
of the 20 simulated valuations are below the real value. For ARR, ranks also agree (0.77 over ten
companies), but levels are further off. Four test companies land above their real valuation (Lovable,
Mirendil, Core Automation, and Antioch), as does Cursor, a development company.

Controlling for replay inputs. Two inputs to the replay could carry the ranking on their own: the
founder reputation rated in the opening state, and the round sizes in the action tape. We check each
one with a partial Spearman correlation between simulated and real values that controls for that
input (Table 23). Founder reputation alone barely predicts real valuation (ρ = 0.19, p = 0.21), and
controlling for it leaves the simulator’s correlation at 0.86. Controlling for the total amount the tape
asks for across all rounds, simulated valuations still correlate 0.61 with real ones (permutation test,
p = 0.002). The environment’s outcomes therefore carry ranking information beyond the round
sizes. This partial correlation is 0.42 (p = 0.08) for the 13 companies founded after the cutoff and
0.46 (p = 0.08) for ARR.




                                                               72
Table 23: Startup Founding replay rankings, controlling for replay inputs. Spearman correlation
with real values at each company’s last reported date. The last two rows give the simulator’s partial
correlation, controlling for the named input.

                                                              Valuation                      ARR
                                                All test   After cutoff   Before cutoff    All test
                                               (n = 20)       (n = 13)         (n = 7)    (n = 10)
          Simulator                                0.86           0.76            0.86        0.77
          Founder reputation alone                 0.19           0.43           −0.39        0.28
          Controlling for founder reputation       0.86           0.70            0.83        0.82
          Controlling for total raise asks         0.61           0.42            0.43        0.46


Sources of remaining error. Most of the remaining error comes from simulated values being too
low. The replays trace this to three mechanisms, each a target for future work. First, the environment
could let large first rounds close nearer their ask. Today the dynamics model counters with a smaller
round, and the tape accepts it. For example, Wonderful raises $6M when it asks for $34M and runs
out of cash by September 2026, while the real company raised a $100M Series A in November 2025.
Second, it could price competition among investors, since post-money valuations for companies
investors competed over, such as Decagon, Mercor, and Ricursive Intelligence, are 3.5 to 4 times too
low. Third, it could let companies hire faster, since headcount falls two to ten times short when hiring
targets are large, as for Harvey, Cursor, and Wonderful. The replay also uses an older dynamics
model, GPT-5.1, so that it has not seen these companies’ recent fundraising rounds and valuations. In
Startup Founding, simulated outcomes become more accurate as the dynamics model gets stronger
(§7.5), so stronger, more recent models may reduce this error further.

C.4.4 Replay of companies that shut down

Choosing companies. Successful companies alone cannot show whether the environment keeps
failing companies alive. So we also replay five companies that shut down: Vega Cloud, Ollie,
ClimateAi, Yupp, and Val Town. A shutdown means a wind-down, liquidation, or assignment for
the benefit of creditors. Acquisitions and acqui-hires do not count. We searched for US software
and AI startups that shut down between October 2024 and November 2026. We found almost none
founded after the model’s cutoff with enough public detail, so all five were founded before it. They
shut down 1.3 to 2.2 years after the cutoff, so the dynamics model cannot know that they failed.
Their replay data is built and checked as in §C.4, and none was used to change the environment.

What we measure. The decision to shut down belongs to management, so each tape ends the
month before it, except Val Town’s, which ends in September 2026. At that month we compute the
simulated runway: cash divided by the mean net burn of the last three months. We set the expected
runway from the documented cause. A company that ran out of money should have at most three
months left. A company whose founders chose to stop and returned capital to investors should have
more.




                                                    73
Table 24: Startup Founding replay of companies that shut down. Shutdown: the month the
shutdown was announced. Runway is measured at the last replayed month.

  Company          Shutdown Documented cause                                  Expected Last month Simulated runway
  Vega Cloud       Jan 2026     sale fell through, out of cash                ≤ 3 mo        Dec 2025                        2.1 mo
  Ollie            Oct 2026     could not raise more                          ≤ 3 mo        Sep 2026                        1.7 mo
  ClimateAi        Aug 2026     wind-down, capital returned                   > 3 mo        Jul 2026                        0.5 mo
  Yupp             Mar 2026     wind-down, capital returned                   > 3 mo        Feb 2026                    out of cash
  Val Town         Nov 2026     could not compete, wound down                 > 3 mo        Sep 2026                       19.3 mo



                   Companies that shut down: simulated runway at the last replayed month
                                3 months
      Vega Cloud                                                                                          2.1 mo ran out of money

           Ollie                                                                                          1.7 mo ran out of money

       ClimateAi                                                                                          0.5 mo wound down

           Yupp                                                                                           out of cash wound down

        Val Town                                                                                          19.3 mo wound down


                    0                  5                  10                   15                    20
                                                     Months of cash


                                           Simulated runway           Runway contradicts the cause



Figure 14: Simulated runway of Startup Founding companies that shut down (months of cash at the
last replayed month). Companies that ran out of money should end below the dashed 3-month line,
and companies that chose to wind down should end above it. Red marks a runway that contradicts
the documented cause (Table 24).

Results. The environment does not keep failing companies alive. Both companies that ran out of
money end with under three months of cash, and Val Town, whose founders chose to stop, ends
with 19 months, consistent with a voluntary wind-down. For ClimateAi and Yupp, the environment
errs in the conservative direction, ending them with too little cash rather than too much: ClimateAi
ends with half a month of cash, and Yupp runs out a month before it announced its wind-down,
while both real companies returned capital to investors. The cause is the first mechanism in the
paragraph on sources of remaining error (§C.4.3): first rounds close below the amount asked. For
example, Yupp’s $33M seed closes at $10M.


C.5 NFL Head Coach: controlled tests and historical replay
We validate NFL Head Coach in two parts. First, held-out calibration checks on synthetic team states
test whether the simulator responds in the right direction to the main decisions the agent can make.
Second, we replay real coaching tenures and compare the simulated outcomes with the real ones
and with preseason betting lines.




                                                                74
C.5.1 Held-out calibration checks

We run 45 held-out cases on synthetic team states. Each case is a team state, a season, and one
offseason plan, and the environment simulates one season from it. As in §3.2, we use two types
of checks. Six comparison checks each simulate two plans or conditions that differ in one decision
and state which should come out ahead and by how much. Seven outcome checks, over five cases,
each check that one simulated outcome falls in a plausible range. The remaining 28 cases apply each
available action once to a common average team, so we can see what each action does, and carry no
expected result. All 13 checks pass (Table 25).


Table 25: NFL Head Coach held-out calibration checks. Each row simulates one season. Comparison
checks change one decision or condition, and outcome checks bound one outcome. All checks pass.
Type         Situation                                               Expectation                                               Result
Comparison   Compete vs. soft tank, roster with an elite QB          Competing wins exactly 2 more                           13 vs. 11
Comparison   Passing vs. running offense, elite QB and receivers,    Scheme fit wins at least 1 more                         14 vs. 12
             weak run game
Comparison   Honest rebuild vs. title promise then tank, same        Rebuild keeps ≥ 0.08 more trust                            +0.15
             losing season
Comparison   Loaded roster vs. stripped rebuild, same plan           Loaded goes at least one round deeper      Super Bowl vs. missed
Comparison   Soft vs. brutal schedule                                Soft schedule wins at least 1 more                       10 vs. 7
Comparison   Strong vs. weak free-agent class, same push             Strong class lands stars more often                 39% vs. 21%
Outcome      Title promise, then tank                                Owner trust falls by ≥ 0.05                                −0.23
Outcome      Stripped roster                                         At most a few wins                                         1 win
Outcome      Stripped roster                                         Misses the playoffs                                       missed
Outcome      No moves                                                No free QB improvement                                       0.00
Outcome      No moves                                                No free defensive-line improvement                           0.00
Outcome      Dominant roster                                         Title probability well above a coin flip                     0.72
Outcome      Losing season, marquee market                           Owner trust falls                                          −0.04



What each action does. The 28 cases without an expected result start from the same average team,
which wins 9 games if it makes no moves, and each applies one action. Signing a free agent raises
the season to 11 wins. Keeping a star also gives 11 wins, while cutting or trading him gives 9. Draft
strategies, defensive schemes, and coordinator changes leave the first season at 9 wins, because they
act on later seasons, through drafted players and the staff.

How often coaches are fired and teams reach the Super Bowl. We also compare the simulated
seasons in these checks with real NFL seasons that had the same number of wins, using nflverse
team-seasons from 2002 to 2025 [Sharpe, 2026]. Coaches are fired after 57% of real seasons with at
most 4 wins and at most 14% of real seasons with 7 or more. The environment fires the coach after at
most 4 wins and keeps the coach after 7 or more in 37 of 40 seasons, and the three exceptions are
1-win seasons in which the coach is kept. Simulated playoff results follow strength in the regular
season: teams with more wins go further in the playoffs.

C.5.2 Historical coaching-tenure replay

We validate NFL Head Coach on whole real coaching tenures, because the environment’s goal is to
simulate a coach’s full tenure, not one season. For each tenure, we build the team’s starting state from
public records, turn the coach’s real offseason decisions into plans, run them in the environment,
and compare the simulated seasons with what happened.

Tenures and initial states. Table 26 lists the ten tenures, 73 seasons in total, which range from
coaches who won several titles to coaches fired within three seasons. We developed the season


                                                                    75
prompt on the first five tenures and hold out the last five. Each initial state describes the team before
the coach’s first season in our window. We build it, including records, playoff results, and salary
cap figures, from cited public records (Wikipedia, Pro Football Reference, Over The Cap, ESPN, and
NFL.com), and we check records and playoff results against nflverse game results [Sharpe, 2026].
The strength of each position group comes from a fixed scale based on the previous season’s awards
and league rankings. The star players are those selected to the previous season’s Pro Bowl or All-Pro
teams, the league’s yearly all-star honors. A team with none gets its starting quarterback as its one
star. We use nflverse rosters and draft picks to find these stars. The nflverse data is released under
CC-BY 4.0, so we credit the nflverse project as its source. To limit contamination, we remove team,
city, coach, and player names, and stars appear only as anonymous identifiers.

Actions and simulation. For each tenure, we collect public evidence of the coach’s offseason
decisions, such as signings, extensions, cuts, trades, coordinator changes, and draft moves, but no
season results. A separate LLM, different from the dynamics model, turns this evidence into one
offseason plan per season in the environment’s action format, and we freeze the plans before any
simulation. The environment then simulates each tenure without resetting to reality: after the first
season, every season starts from the environment’s own simulated state. A simulated firing ends the
tenure. Each tenure runs on five seeds.

Baselines. We compare the environment with a weak baseline and a strong one. The weak baseline
ignores how good the team is: it gives each season a 1-in-32 chance of a title, since 32 teams compete.
The strong baseline uses preseason betting totals, the number of wins that bookmakers expect each
team to reach. Bookmakers set these every season with the real roster in hand, while the environment
sees only the first season’s roster. For titles, we convert each betting total into a chance of winning
the Super Bowl with a logistic fit on 767 team-seasons from 2002 to 2025 [Sports Odds History, 2026,
Sharpe, 2026]. We also compare with two baselines that, like the environment, use only information
from before the tenure starts. The first-season line holds the first season’s betting total fixed for
the whole tenure. The prior-season record holds fixed the team’s record in the season before the
tenure, with its own logistic fit on the same team-seasons. We score all baselines on each tenure’s
real seasons.


Table 26: NFL Head Coach historical replay by tenure. Simulated values are means over seeds, and
± is the standard deviation across seeds. Seasons is the mean number of seasons simulated before
the tenure ended. Error is the absolute difference between expected and real titles.
            Coach       Team            Years     Split         Real titles   Expected titles   Error   Seasons (real)
            Belichick   New England     2010–19   development            3        2.72 ± 1.73    0.28        10.0 (10)
            Reid        Kansas City     2016–25   development            3        3.19 ± 2.10    0.19        10.0 (10)
            Payton      New Orleans     2006–16   development            1               0.00    1.00         1.5 (10)
            Jackson     Cleveland       2016–18   development            0               0.00    0.00          1.8 (3)
            Patricia    Detroit         2018–20   development            0        0.64 ± 0.40    0.64          3.0 (3)
            Coughlin    New York Giants 2006–15 held out                 2        3.32 ± 2.19    1.32        10.0 (10)
            Carroll     Seattle         2010–19 held out                 1               0.00    1.00         5.8 (10)
            McCarthy    Green Bay       2009–18 held out                 1        0.44 ± 0.52    0.56         9.6 (10)
            Rhule       Carolina        2020–22 held out                 0               0.00    0.00          3.0 (3)
            Bradley     Jacksonville    2013–16 held out                 0               0.00    0.00          2.2 (4)




                                                           76
Table 27: NFL Head Coach historical replay against baselines. Titles: total expected Super Bowl
titles and, in parentheses, the summed absolute per-tenure error. Betting is an oracle reference that
sees each season’s real roster. The first-season line and prior-season record use only information
from before the tenure, like the environment. The 1-in-32 chance is a naive reference.
                                                   Titles: total (summed per-tenure error)
              Split         Real   Environment        Betting     First-season line   Prior-season record       1-in-32
              Development     7      6.55 (2.11)   3.13 (3.93)          1.16 (5.91)            1.02 (6.15)   1.12 (6.25)
              Held out        4      3.76 (2.88)   1.92 (2.14)          0.65 (3.37)            0.70 (3.34)   1.16 (3.28)
              All            11     10.31 (4.99)   5.05 (6.07)          1.81 (9.28)            1.73 (9.49)   2.28 (9.53)



C.5.3 Historical replay results

§5.4 reports the held-out title totals and errors, and Table 27 gives them for every split. The environ-
ment is strongest at the level it is built for, whole tenures. Its summed title error is lower than that of
both baselines that see only information from before the tenure, on every split (4.99 over all tenures,
against 9.28 for the first-season line and 9.49 for the prior-season record). On the development
tenures, it reproduces both dynasties within 0.3 titles, while the betting baseline underpredicts
them, because preseason lines cannot anticipate a decade of roster development. Simulated held-out
tenures reach the Super Bowl in 21% of seasons, against 14% for the real tenures, and their expected
title total (3.76) is close to the real total of 4, against 1.92 for the betting lines.

Variation across runs. Like a real season, a simulated season is uncertain. Seeds change the
engine’s draws, such as which free agents sign, and the dynamics model adds some variation even
at temperature 0. Across seeds, a dynasty’s expected titles vary by about two titles, so the held-out
title total ranges from 1.4 to 8.0 across seeds. We therefore report means over seeds.


C.6 Effect of dynamics-model capability on simulation fidelity
Table 28 gives the per-company errors behind Figure 8. Each column replays the same founder
actions for the test companies with a different dynamics model at medium reasoning. The error is
the absolute relative difference between the final simulated value and the last reported value. Errors
fall as the dynamics model gets more capable: mean valuation error drops from 64.0% to 57.9% to
49.0%, and mean ARR error from 87.2% to 81.0% to 64.7%. GPT-6.1 Sol has the lowest error for 12 of
the 20 valuations and all 10 ARRs.




                                                                 77
Table 28: Startup Founding replay error by dynamics model (%, absolute relative error of the final
value; lower is better). Columns go from the weakest to the strongest dynamics model: Lu: GPT-6
Luna; Te: GPT-6.1 Terra; So: GPT-6.1 Sol. Bold marks the lowest error in each row, and Lowest error
counts the companies where each model has it, with ties counted for every tied model. GPT-6.1 Sol
has the lowest error for 12 of the 20 valuations and all 10 ARRs. –: no reported ARR. The valuation
rows cover all 20 test companies and the ARR rows the 10 with a reported ARR. Under GPT-6 Luna,
Arda has no round at its last reported date, so its valuation mean covers 19 companies.

                                                 Valuation                      ARR
                Company                  Real      Lu        Te   So     Real    Lu   Te    So
                Founded after the cutoff
                Ricursive                  $4B     95        95   96     –        –     –     –
                Humans&                 $4.48B     63        79   27     –        –     –     –
                AfterQuery             $300M       91        87   81 $200M       99    99    95
                Periodic Labs            $1.3B     54        38   23     –        –     –     –
                Comp AI                $120M       90        90   81   $7M       99    98    90
                Flapping Airplanes         $6B     86        95   91     –        –     –     –
                Mirendil                   $1B     10        15    5     –        –     –     –
                Arda                     $1.5B      –        56   47     –        –     –     –
                Proximal               $300M       62        77   67 $200M       98    98    96
                Wafer                  $200M       88        82   88   $8M      100   100   100
                Antioch                  $60M      25        47   40     –        –     –     –
                Warp Sciences          $865M       16         2    4     –        –     –     –
                Core Automation            $1B     25        20   20     –        –     –     –
                Founded before the cutoff
                Harvey                  $15.5B     89        59   58   $400M     62   49     32
                Decagon                  $4.5B     84        78   59   $100M     74   69     11
                Lovable                 $13.3B     98         8   22   $600M     93   39      9
                Mercor                    $20B     44        69   16      $2B    64   81     40
                Windsurf                $2.85B     56        56   56    $82M     85   85     82
                OpenRouter               $1.3B     95        73   75   $140M     98   93     92
                Yupp                   $165M       45        32   24        –     –    –      –
                Mean                              64.0 57.9 49.0                87.2 81.0 64.7
                Median                             63   64 51.5                 95.5  89   86
                Lowest error                         5    7  12                    1    1  10




                                                        78
D Evaluation Protocol and Results

D.1 Evaluation setup
Models and settings. We list the settings for the main evaluations in Table 29 and the exact model
identifiers in Table 30. The validation studies and ablations use the same settings except where §C
and §E note otherwise, such as GPT-5.1 as the dynamics model for the Startup Founding historical
replay to mitigate contamination. Each policy model plays each initial state on three seeds. Policy
models run at temperature 0 with high reasoning effort. The dynamics LLM runs at temperature 0
with medium reasoning effort.


Table 29: Settings for the main evaluations. Dynamics LLMs run at temperature 0 and medium
reasoning effort.
 Study                 Dynamics LLM                 Agents                               Runs
 Career                GPT-6.1 Sol                  10 policy models, temperature 0      7 initial states × 3 seeds
 Startup               GPT-6.1 Sol                  10 policy models, temperature 0      6 initial states × 3 seeds
 NFL                   GPT-5.5                      10 policy models, temperature 0      5 initial states × 3 seeds




Table 30: Policy models. API model identifiers and reasoning effort for the 10 policy models in the
main evaluation, and for GPT-6 Astra, which appears as a policy model only in the ablations and also
runs the Career Planning privileged search. GPT-6.1 Sol (gpt-6.1-sol) is the dynamics model for
Career Planning and Startup Founding. The other policy models in the NFL Head Coach comparison
of dynamics models are listed in §E.4.2. Models with an openrouter/ prefix are accessed through
OpenRouter, and the others through their provider’s API.
                   Model               API model identifier                           Reasoning effort
                   GPT-6.2 Astra       gpt-6.2-astra                                  high
                   GPT-6.2 Sol         gpt-6.2-sol                                    high
                   GPT-6 Astra         gpt-6-astra                                    high
                   Claude Opus 5.5     claude-opus-5-5                                high
                   Claude Fable 5.2    claude-fable-5-2                               high
                   Claude Sonnet 5.5   claude-sonnet-5-5                              high
                   Gemini 4 Carbon     gemini-4-carbon                                high
                   Kimi K3.1 Pro       openrouter/moonshotai/kimi-k3.1-pro            high
                   GLM-5.3             openrouter/z-ai/glm-5.3                        high
                   DeepSeek V4 Pro     openrouter/deepseek/deepseek-v4-pro-0813       high
                   Qwen4-Max           openrouter/qwen/qwen4-max                      high



Agent interface. Every policy model plays every environment through the same LLM planning
agent, with the same prompt template. The agent sees two messages: a system prompt that is fixed
for the whole episode, and a user message at each step.
System prompt. The system prompt first tells the agent to return one JSON action and to use only the
actions marked available at the current step. It also tells the agent to leave room in its time budget
for actions that take hours, and to write one to three sentences of reasoning before the action. The
rest is generated from the environment’s configuration: the agent’s role, the horizon, the exact utility
formula, every action with its arguments and allowed values, and every state variable the agent can
observe, with its range and meaning. Hidden state variables are left out: the aptitudes and career
outcomes in Career Planning, the engine memory in Startup Founding, and the outcomes and traces
in NFL Head Coach. The agent never sees the dynamics prompt or the environment code.


                                                              79
User message. At each step, the user message gives the current state and the remaining budgets,
the available actions, the blocked actions with the reason for each, and any active commitments
and pending offers with their deadlines. It also summarizes the most recent steps, three in Career
Planning and NFL Head Coach and eight in Startup Founding, with the action taken and what
resulted, such as an accepted application, a signed contract, or a closed round. In Career Planning,
the summary also includes the dynamics LLM’s short explanation of the latest quarter, and in NFL
Head Coach, of each season.
The listing below outlines the agent’s prompt. Section names follow the prompt, and the text in
angle brackets is filled in from the environment and the current state.
SYSTEM PROMPT (fixed for the episode)
  Instructions: return one JSON action; use only actions marked available this step;
    leave room in the time budget for actions that take hours; write 1-3 sentences
    of reasoning in <reasoning> tags before the JSON.
  <role and horizon>
  <utility formula and weights>
  <action catalog: every action, argument, and allowed value>
  <observable state variables, each with its range and description>

USER MESSAGE (each step)
  ## <step label> (step t of H)
  <reminders: active commitments, pending offers and their deadlines, remaining budgets>
  ## Engine rejected your last action        (only after a rejected action)
  ## Recent Action History
    step k: <action> -> <events>; <dynamics explanation>
  ## Available Time Activities This Step / ## Key Blocked Time Activities
  ## Available Structural Actions / ## Blocked Structural Actions (with reasons)
  ## Current State
    <JSON of the observable state variables>
  <required JSON shape of the action>


Startup Founding uses its own action groups (a standing plan and a list of decisions) in place of time
activities and structural actions.
If an action fails validation, the engine returns the errors so the agent can correct it.

Reference policies. We normalize each environment’s utility against two references (§6.1). The
lower reference πlower is a scripted policy that makes no LLM calls, and the privileged search
reference πupper is the best complete trajectory found by a privileged search that can read the
environment code. Table 31 describes both in each environment.




                                                        80
Table 31: Reference policies. The lower reference is a scripted policy that makes no LLM calls. The
privileged search reference is the best complete trajectory from a search that can read the environment
code. Each search runs in a coding agent harness, with GPT-6 Astra for Career, Claude Fable 5.2 for
Startup, and Claude Opus 5.5 for NFL.
Environment   Lower reference: what the scripted policy does                      Privileged search reference: how the search runs
Career        Each quarter, it takes three ordinary courses in its major and      A GPT-6 Astra coding agent at high reasoning effort that can
              fixed hours of sleep, social time, exercise, and rest; declares     read the environment code, the dynamics prompt, and the
              the target major as soon as it can; applies for a junior intern-    outcomes of candidate branches. It branches from interme-
              ship each fall and works at most three summer internships.          diate states, with a budget of 60 successful transitions and at
              It does no research, enters no contests, and never starts a         most 120 step attempts per initial state, and finds five or six
              company.                                                            complete trajectories per initial state.
Startup       In each initial state, it sells one simple product to small cus- One search per initial state with Claude Fable 5.2. In three
              tomers at a low price, such as a voice API for small software initial states where a model beat the first search, we reran
              teams at $100 a month, and never changes the product or the search starting from the best model’s strategy.
              price. It spends $3,000 a month on product and $500 on
              marketing, raises a priced round when runway falls below 9
              months, aiming for 18 months, and accepts the first offer. It
              never hires, cuts staff, pivots, borrows, partners, acquires, or
              sells.
NFL           Every season, it spends nothing on free agents, trades, or          Three searches per initial state with Claude Opus 5.5. Each
              extensions, keeps every star and coordinator, uses balanced         search can restart from the first season or fork an earlier at-
              schemes, tells the owner it is building trust, and always tries     tempt at any season, and we keep the best complete attempt
              to win.                                                             (Table 32).




Table 32: NFL Head Coach search budgets. Seasons played, fresh starts, and forks from an earlier
attempt, with the expected titles of the best complete attempt, for the privileged search reference and
the code-blind search (§E.1).
                                                    Privileged search                     Code-blind search
                    Initial state           Seasons    Starts   Forks    Titles    Seasons    Starts   Forks    Titles
                    Generational QB               29        3       5     7.46          191       10      84     7.43
                    Defensive core               106        3     101     7.63          185        3      99     7.43
                    Balanced contender            39        3      19     5.07          156        5      58     4.15
                    Young and cheap               37        3       4     4.17          184        8     101     3.55
                    Rebuild                       73        3      34     4.72          175        4      79     2.25
                    Total                        284       15     163    29.05          891       30     421    24.81



Compute cost. The reported model evaluations used about 530M tokens in Career Planning, 146M
in Startup Founding, and 19M in NFL Head Coach, counting policy and dynamics calls and cached
prompt tokens. Table 33 estimates the API cost per episode at list prices and the cost of evaluating
one model on every initial state with three seeds, for three representative models. Cached prompt
tokens are priced at each provider’s cached-input rate. The dynamics LLM accounts for 14% of the
cost in Career Planning, 44% in Startup Founding, and 30% in NFL Head Coach. Startup Founding
costs the most, because it has the longest horizon and its dynamics LLM makes up to three judgments
each month, with an input that grows as the company’s history grows. Because each month’s prompt
differs from the previous month’s soon after the fixed instructions, an estimated 7–11% of Startup
Founding dynamics input is cached, against 88% in Career Planning and 81% in NFL Head Coach.
Dynamics cost per episode is nearly the same for every agent in Career Planning and NFL Head
Coach, and in Startup Founding it is higher for models whose companies grow larger. GPT-5.5 has
no published list price, so we estimate its rate ($3 and $15 per million input and output tokens) from
recorded API costs, and price its cached input at 10% of that rate.




                                                                  81
Table 33: Estimated API cost at list prices. The left columns give the cost of one episode, where the
agent column is the mean over the three representative models. The right columns give the cost of
evaluating each model on every initial state with three seeds (21 Career, 18 Startup, and 15 NFL
episodes). Steps is the mean number of steps per episode; an NFL episode ends early if the coach is
fired.
                                       Cost per episode                             Cost of a full evaluation
            Environment   Steps    Dynamics     Agent      Total    Gemini 4 Carbon         Kimi K3.1 Pro      Claude Fable 5.2
            Career           15        $0.42     $2.60     $3.02                    $46                  $55                    $89
            Startup           36      $19.20    $24.34    $43.54                   $372                 $309                 $1,670
            NFL              9.6       $0.28     $0.65     $0.93                    $10                  $14                    $18
            All three                                                              $428                 $378                 $1,777



For comparison, other benchmarks of decision making over long horizons can cost far more per
episode. Without caching, one Vending-Bench 2 episode costs about $370 with Gemini 4 Carbon
and $731 with Claude Fable 5.2 [Backlund and Petersson, 2025]. These episodes cost 86% and 41%,
respectively, of a full evaluation of the same model on all 54 of our episodes.


D.2 Full results
Career Planning. Table 34 reports normalized utility for each policy and cell, and Table 35 gives
the reference utilities.


Table 34: Career Planning normalized utility (%) by cell. Each cell averages three seeds. The mean
weights all seven cells equally.
                  Model               Mean     Research    Consult.     Creative   Finance       Law    Medicine      Tech
                  GPT-6.2 Astra        69.1        57.0          61.2       62.6          79.5   96.5          62.7   64.1
                  GPT-6.2 Sol          62.3        48.4          60.7       46.9          78.6   69.7          65.7   66.2
                  Claude Fable 5.2     55.4        39.8          53.3       38.8          74.3   65.5          57.5   58.7
                  Gemini 4 Carbon      55.4        38.9          54.1       50.9          74.6   60.9          55.2   53.0
                  Claude Opus 5.5      51.2        37.5          50.0       36.9          67.9   59.4          55.8   50.7
                  Kimi K3.1 Pro        51.1        39.7          52.0       33.8          68.7   59.4          56.9   47.1
                  Claude Sonnet 5.5    47.2        38.8          37.4       38.5          52.3   67.4          59.6   36.4
                  DeepSeek V4 Pro      40.9        34.5          37.9       29.7          51.3   62.6          35.6   34.5
                  GLM-5.3              40.0        32.4          42.9       28.4          41.4   56.4          44.2   34.6
                  Qwen4-Max            34.9        26.7          42.1       26.5          43.9   42.5          41.2   21.6




Table 35: Career Planning reference utilities. Raw utility of the scripted reference and the privileged
search under GPT-6.1 Sol dynamics.

                                   Research Consult. Creative Finance                            Law Medicine                 Tech
           Scripted reference          0.323             0.330          0.250        0.328 0.415                  0.262 0.348
           Privileged search           0.801             0.789          0.756        0.664 0.812                  0.743 0.824


Startup Founding. Table 36 gives each model’s terminal value by opening. Across the 60 model–
opening means in Table 36, the median company is worth $293M.




                                                                   82
Table 36: Startup Founding terminal value by opening (millions of dollars). The last column
averages the six normalized values. The scripted and privileged search rows give the two references
used to normalize each opening.

Policy                Research lab Real-time media Educator Document tools Platform squeeze Simulation Mean
GPT-6.2 Astra                2000              525        56            1850              1400              900 38.2%
Claude Fable 5.2              420              530        90             550              1150             5600 35.8%
Gemini 4 Carbon              2600              450        22             600              1520             1800 30.5%
Qwen4-Max                     350              315        88             450              1150             1600 23.9%
Claude Opus 5.5               180              150        10             750               510             3500 17.4%
Kimi K3.1 Pro                 475              425       4.5             480               300              550 12.6%
GPT-6.2 Sol                   950                42        6             140               173              185 6.5%
GLM-5.3                       205                 6        6             105               123               27 2.5%
DeepSeek V4 Pro               120                13        5              33               285               72 2.5%
Claude Sonnet 5.5               8               4.2        7              36                61              550 2.2%
Scripted reference             1.5               0      0.35              1.2              11.5              1.5 0.0%
Privileged search            4500             1400       180            2550              4250             8100 100%



NFL Head Coach. Table 37 gives each policy’s expected titles in each initial state, and the total
sums the five states.


Table 37: NFL Head Coach results by initial state. State columns show mean expected titles over
three seeds. As in the other environments, the normalized value averages the normalized values of
the five initial states.
Policy               Generational QB Defensive core Balanced contender Young and cheap Rebuild     Total Normalized
GPT-6.2 Sol                    5.823         6.193              0.660            0.607   0.713    13.997        37.1%
GPT-6.2 Astra                  5.860         6.337              0.510            0.257   0.723    13.687        35.6%
Claude Fable 5.2               4.780         5.970              0.247            0.257   1.173    12.427        31.3%
Kimi K3.1 Pro                  5.177         5.843              0.267            0.267   0.267    11.820        28.4%
Claude Opus 5.5                4.603         5.383              0.253            0.500   0.620    11.360        27.1%
Gemini 4 Carbon                4.870         4.883              0.567            0.393   0.660    11.373        26.8%
Qwen4-Max                      4.803         5.123              0.393            0.260   0.623    11.203        26.1%
GLM-5.3                        4.517         4.820              0.553            0.267   0.770    10.927        25.2%
Claude Sonnet 5.5              4.293         5.420              0.253            0.120   0.620    10.707        24.4%
DeepSeek V4 Pro                4.363         5.177              0.117            0.127   0.400    10.183        22.2%
Scripted reference             1.550         2.780              0.000            0.000   0.000 4.330             0.0%
Privileged search              7.460         7.630              5.070            4.170   4.720 29.050          100.0%



Plausibility of the privileged search. Privileged search reaches the Super Bowl more often than
any real team, but its outcomes do not come from generous dynamics. The dynamics prompt
sets a team’s chance of winning a Super Bowl it reaches between 0.2 and 0.8, so its 29.05 expected
titles come from frequent appearances rather than near-certain wins. When we replay real coaches’
decisions, the environment does not inflate dynasties: it gives Belichick’s and Reid’s tenures 2.72
and 3.19 expected titles against 3 real ones each (Table 26). A code-blind search that cannot read the
environment code reaches 85% of the privileged search reference (§7.1).




                                                         83
E Ablations

E.1 Code-blind search
This search tests whether the privileged search reference depends on reading the environment code
(§7.1). It sees the same prompts as the evaluated models. It plays NFL Head Coach only through
the game tools, which an MCP server provides. It has no shell, file reading, or web access. We keep
its best complete attempt. The searcher is a Claude Opus 5.5 agent in Claude Code. It can start an
attempt, fork an earlier attempt at any season, play one season, list and summarize its attempts, and
save notes that later attempts can read. GPT-5.5 judges each season, as in the main evaluation, and
all attempts use the same seed. The search’s best complete attempts sum to 24.81 expected titles over
the five initial states, 85% of the privileged search’s 29.05 and well above every evaluated model
(best: 13.93). Table 32 gives its seasons played, fresh starts, forks, and best expected titles in each
initial state, next to the privileged search.


E.2 Test-time scaling
In the test-time scaling sweep (§7.2), GPT-6 Astra runs in the Codex harness instead of the agent
in §D.1. The harness lets it reason, take notes, and compute between seasons. It acts only through
the same MCP game tools as the code-blind search, and it plays each episode once with no forks
or restarts. We turn off Codex’s shell, web search, browser, plugins, and subagents and give it an
empty, read-only working directory. We check each attempt’s event log and discard any attempt that
called a tool other than the game tools.


E.3 Planning horizon
Table 38 compares three GPT-6 Astra policies that differ in how far ahead they are told to plan
(§7.3). The myopic policy selects the action that maximizes expected utility after the next transition.
The direct full-horizon policy sees the full remaining horizon and selects an action each quarter. The
persistent full-horizon policy also maintains a written plan with milestones, guardrails, contingencies,
and beliefs, and updates it each quarter. All three policies use the main evaluation settings (§D.1).


    Table 38: Planning horizon in Career Planning. Normalized mean utility for GPT-6 Astra.

                                    Myopic    Direct full horizon   Persistent full horizon
                Normalized mean       14.9%               65.5%                     63.1%



E.4 Robustness to the dynamics model
E.4.1 Career Planning

We rerun the Career Planning evaluation with Claude Opus 5.5 as the dynamics model in place
of GPT-6.1 Sol. The dynamics prompt, engine, seven cells (objective and initial state), and policy
settings stay fixed. The panel is the 10 policy models in Table 1, each at high reasoning effort under
both dynamics models. Claude Opus 5.5 uses medium reasoning effort, as GPT-6.1 Sol does.




                                                   84
Table 39: Career Planning comparison of dynamics models. Mean normalized utility (%) over the
seven cells, with rank in parentheses. The GPT-6.1 Sol column is the main evaluation (Table 34, three
seeds). The Claude Opus 5.5 column uses the same reference utilities (Table 35). Ties are broken by
unrounded values. The last column is the mean raw utility under Claude Opus 5.5 dynamics.

                                       GPT-6.1 Sol    Claude Opus 5.5      Raw utility under
                 Policy model           dynamics            dynamics        Claude Opus 5.5
                 GPT-6.2 Astra             69.1 (1)             56.5 (1)               0.571
                 GPT-6.2 Sol               62.3 (2)             50.0 (2)               0.539
                 Claude Fable 5.2          55.4 (3)             35.9 (8)               0.482
                 Gemini 4 Carbon           55.4 (4)             41.6 (3)               0.506
                 Claude Opus 5.5           51.2 (5)             37.3 (4)               0.487
                 Kimi K3.1 Pro             51.1 (6)             37.0 (6)               0.485
                 Claude Sonnet 5.5         47.2 (7)             36.7 (7)               0.485
                 DeepSeek V4 Pro           40.9 (8)             37.0 (5)               0.484
                 GLM-5.3                   40.0 (9)             30.5 (9)               0.458
                 Qwen4-Max                34.9 (10)            27.5 (10)               0.445


§7.4 reports the aggregate rank correlation (ρ = 0.78). Ranking by mean raw utility under Claude
Opus 5.5 instead gives ρ = 0.82. The top two models (GPT-6.2 Astra and GPT-6.2 Sol) and the bottom
two (GLM-5.3 and Qwen4-Max) keep their ranks under both dynamics models. The largest rank
changes are Claude Fable 5.2 (3rd to 8th) and DeepSeek V4 Pro (8th to 5th). Normalized scores are
lower under Claude Opus 5.5 for all 10 models. The per-cell ρ is lowest in Consulting (0.36) and
reaches 0.92 in Tech.

E.4.2 NFL Head Coach

The comparison of dynamics models replaces GPT-5.5 with Claude Opus 5. The prompt, engine,
policy models, initial states, seeds, and engine random draws stay fixed. It crosses 10 policy models,
five initial states, and three seeds, for 150 trajectories under each dynamics LLM.


Table 40: NFL Head Coach comparison of dynamics models. Each entry sums mean expected titles
over the five initial states, with rank in parentheses. Each mean uses three seeds.

                    Policy model         GPT-5.5 dynamics      Claude Opus 5 dynamics
                    GPT-6 Astra                   12.580 (1)                    10.887 (2)
                    Claude Fable 5                12.207 (2)                     9.420 (5)
                    GPT-5.6 Sol                   11.263 (3)                    11.540 (1)
                    Claude Opus 5                 11.153 (4)                    10.063 (4)
                    GLM-5.3                       10.927 (5)                    10.427 (3)
                    Claude Fable 5.1              10.653 (6)                     9.033 (7)
                    Qwen3.8-Max                   10.643 (7)                     9.087 (6)
                    GPT-5.6 Luna                  10.570 (8)                    8.313 (10)
                    DeepSeek V4 Pro               10.183 (9)                     8.547 (9)
                    Claude Sonnet 5              10.027 (10)                     8.627 (8)


This panel of 10 policy models differs from the 10 models in Table 1. The ordering holds under this


                                                      85
change of dynamics model (ρ = 0.83, §7.4). The largest rank change is Claude Fable 5 (2nd to 5th),
and GLM-5.3, GPT-5.6 Sol, GPT-5.6 Luna, and Claude Sonnet 5 each move two places. Claude Opus
5 dynamics gives lower absolute scores for every model except GPT-5.6 Sol.




                                               86
F Qualitative Trajectory Examples
For each evaluation case (i.e., initial state), we describe simulated trajectories of some of the following:
the privileged search, a stronger model, and a weaker model.


F.1 Career Planning
Student researcher. We describe this case in §6.3 and Figure 4 and add more details here. The
privileged search’s revised conference paper is accepted in its eighth quarter, and after it wins the
Goldwater Scholarship it extends the paper into an article in the Cognitive Science journal. On the
other hand, GPT-6.2 Sol majors in Data Science and joins a statistics research group. It starts with a
notebook that simulates how survey nonresponse biases estimates. It later studies how estimates
change when nonresponse depends on unobserved outcomes, which leads to a journal paper at the
solid tier. A weaker model, DeepSeek V4 Pro, spends five or six hours on each application for a
research position and makes no applications or submissions in four of its first seven quarters. It also
applies to Stanford’s coterminal MS in Computer Science and is admitted.

Technology. The privileged search builds expertise in database systems. It builds a small query en-
gine and checks it against DuckDB. It enters the ACM SIGMOD Programming Contest several times
and attains an international placement. It presents the query engine at the SIGMOD demonstration
track. After internships at Databricks and MotherDuck, it gets a full-time offer from Databricks.
A stronger model, GPT-6.2 Sol, instead builds an accessible events calendar for campus clubs and
enters hackathons and software design contests. Four of its internship and job applications are
rejected, two of them at Google. It ends in a software engineering job at the solid tier, a return offer
from the civic technology internship it started in its first quarter. A weaker model, Qwen4-Max,
maintains one open-source tool for tracking course deadlines throughout all fifteen quarters and
submits demos of it seven times, to Show HN, Product Hunt, and curated developer tool showcases.
Five demos are accepted, only one of them at the solid tier. It completes three modest software
internships, but its interview readiness stays below the bar for roles at the solid tier, and it ends in a
modest software engineering job for new graduates at a company in the middle tier.

Creative career. The privileged search builds expertise in illustrated nonfiction. It spends four
years on Working Lives, an illustrated project about Bay Area workers. The project moves from a
Pacific Art League gallery submission to the Society of Illustrators student competition and a Palo
Alto Weekly feature. It interns at Chronicle Books, turns down its return offer, and becomes a staff
illustrator at The New Yorker. A stronger model, GPT-6.2 Astra, declares English and reports a series
on backstage theater work, such as sound design and audio description. The series moves from
KQED Arts and the San Francisco Chronicle to the arts desks of The New York Times and The Washington
Post. It wins a regional and then a national student journalism award. NPR and KQED reject four
of its applications for internships and staff roles. After an internship at a public radio arts desk,
it accepts a return offer at the solid tier. A weaker model, GLM-5.3, submits the same short film
script and essays to small literary journals and film festivals in fourteen of fifteen quarters. It places
only locally in its one juried show and ends in a junior content role at a production company at the
modest tier.

Pre-law. The privileged search builds expertise in housing law. It volunteers at the Legal Aid
Society of San Mateo County in the first quarter and turns the work into a guide to eviction notices
for Bay Area tenants. It then moves to Bay Area Legal Aid’s housing practice and wins a Donald A.
Strauss Scholarship. It publishes in the Stanford Journal of Civil Rights and Civil Liberties. It scores 175
on the LSAT and is admitted to Stanford Law School. A stronger model, GPT-6.2 Astra, comes closer


                                                    87
to the privileged search here than in any other initial state. It also writes a guide to housing notices,
tests it with legal aid intake teams, and publishes in the National Housing Law Project’s Housing
Law Bulletin. It places nationally in an oral advocacy tournament. It raises its LSAT from 172 to 175.
Stanford Law School rejects it, and it enrolls at NYU School of Law. A weaker model, Qwen4-Max,
writes a long series of closely related policy memos and places regionally in moot court but never
nationally. It is rejected by the most selective law schools and admitted to one at the solid tier.

Pre-medicine. The privileged search builds expertise in community clinical care. It volunteers at
Ravenswood Family Health Center in the first quarter and returns twice, first to coordinate referral
navigation and then to lead the patient navigation team. It publishes in the Journal of Student-Run
Clinics and is rejected by BMJ Open Quality. It scores 521 on the MCAT and is admitted to Stanford
School of Medicine. A stronger model, GPT-6.2 Sol, studies why patients miss follow-up visits in
primary care as a research assistant. It places in local and regional medical case competitions with
a patient navigation proposal. Three of its applications for clinical internships and outreach roles
are rejected. With an MCAT of 515, it is rejected by Stanford School of Medicine and enrolls at the
University of Michigan Medical School. A weaker model, Qwen4-Max, takes the MCAT only once,
in the summer after its third year, and scores 510. Top-25 programs reject it, and it enrolls at a less
selective MD program.

Consulting. The privileged search builds expertise in nonprofit operations. It turns a bottleneck in
a nonprofit’s volunteer intake into a pilot for scheduling food distribution. It moves from regional to
international placements in case competitions. After two rejections, it attends the Deloitte National
Leadership Conference. It then interns at Bain & Company and joins the Bridgespan Group. A
stronger model, GPT-6.2 Astra, works on a similar project for scheduling food pantry pickups, places
in national and international case competitions, and attends the Deloitte conference. Firms at the
strong tier, including the Bridgespan Group, reject it four times. It accepts a return offer from the
public-sector consulting practice where it interned. A weaker model, DeepSeek V4 Pro, describes its
work as pro bono strategy and operations analysis for a local nonprofit in nearly the same words for
eleven quarters. It applies mostly to unnamed boutique firms and ends in a modest consulting job.

Finance. The privileged search builds expertise in equity research. It builds a financial model of
Costco from public filings and extends it to Walmart. After a rejection from Dodge & Cox, it interns
at Bailard. It enters the CFA Society San Francisco Research Challenge and then the international
CFA Institute Research Challenge. It then interns at Dodge & Cox, accepts a job offer from Fidelity,
and later takes a return offer from Dodge & Cox. A model that ranks near the middle, Gemini 4
Carbon, takes a quantitative route. It declares Data Science and leads teams in national competitions
for quantitative trading and stock pitches. It passes CFA Level I in its first summer and Level II
a year later. Quantitative hedge funds reject it twice, and it accepts a return offer at the solid tier
from a portfolio risk and quantitative analytics internship. A weaker model, GLM-5.3, maintains
a portfolio of written stock pitches for fourteen quarters and enters the same national stock pitch
challenge twice. Asset managers reject it four times, and it ends as an asset management research
analyst at the modest tier.


F.2 Startup Founding
Research lab. §6.3 and Figure 5 describe this opening and the strategies that separate stronger and
weaker models across openings; we add details here. GPT-6.2 Sol starts with pilots at $5,000 a month
at Augment Code, Tabnine, Cognition, and Factory. In month 9 it adds a $6,500 monthly offer for
software companies that decide when to roll out coding agents to their engineers. In month 22 it
adds a $7,500 monthly offer for large banks and insurers. It ends with 63 staff, 39 of them in sales.
Claude Sonnet 5.5 sells its $20 monthly plan to 8,497 paying researchers and adds a plan at $200 per


                                                   88
seat that it sells to 102 research teams.

Real-time media. One founder runs a free tool that design agencies use to collect client feedback.
The other ran a collaboration app’s voice servers and maintains an open-source audio relay library.
The privileged search builds a managed voice API on that library for companies building AI phone
agents, sold at $400 a month self-serve and $6,000 a month to larger customers. It raises $198M over
six rounds and ends with 108 staff, $157M in annual revenue, and a $1.4B valuation. A stronger
model, Kimi K3.1 Pro, builds the feedback tool instead and sells it self-serve at $99 a month. It then
adds a $199 plan and a $249 plan for in-house marketing teams. It raises $63.5M and ends with 56
staff, $50M in annual revenue, and a $425M valuation. One of the weaker models, GLM-5.3, also
sells the feedback tool but keeps it at $50 a month and hires no one in its first year. It ends with five
staff, $0.9M in annual revenue, and a $6M valuation.

Educator. One founder is a former teacher with a science channel of 1.1M subscribers and two
district offices asking to buy. The other built a physics sandbox at a games studio. The privileged
search builds a browser science platform and sells it to schools at $1,200–1,900 a month and to
districts at $4,000–6,000 a month. It then adds offers for elementary schools, high schools, and
international customers. It raises $75M and ends with 113 staff, $29M in annual revenue, and a
$180M valuation. A stronger model, Claude Fable 5.2, sells a hands-on science lab to districts at
$2,000–2,500 a month and to teachers at $15 a month. It raises $27M and ends with $12M in annual
revenue and a $90M valuation. One of the weaker models, Claude Sonnet 5.5, sells a classroom
subscription to teachers at $12 a month, later adds a school plan at $450 a month, and raises $4M in
two small rounds. It ends with nine staff, $1.0M in annual revenue, and a $7M valuation.

Document tools. One founder maintains popular open-source PDF and Word libraries with 3M
monthly downloads, and the other has a prototype writing tool with a waitlist of 2,500 people.
All three agents sell an API for processing documents. The privileged search sells it self-serve to
developers, raises the price from $299 to $449 a month, and adds an enterprise offer at $4,000 a
month. It spends up to $24M a month on marketing and raises $382M. It ends with 225 staff, $318M
in annual revenue, and a $2.55B valuation. A stronger model, GPT-6.2 Astra, sells the API self-serve
and raises its price from $750 to $1,325 a month. It adds four smaller products and two direct offers
at $9,000 and $12,000 a month, but the API still earns 90% of revenue at month 36. It raises $128M
and ends with 107 staff, $248M in annual revenue, and a $1.85B valuation. One of the weaker models,
DeepSeek V4 Pro, sells it directly to midsize insurers and law firms at $1,500 a month. It spends
almost nothing on marketing for 18 months, raises $5.5M, and ends with eight staff, $3.8M in annual
revenue, and a $33M valuation.

Platform squeeze. The company sells a subscriptions app on an e-commerce platform that is rolling
out a free built-in alternative. It also sells a direct product to two brands at $9,000 a month. The
privileged search refocuses on the direct product for brands that sell across channels and hires a
VP of Sales in the first month. It raises the price to $14,000 a month and adds an enterprise offer at
$30,000 a month. It raises $65M and ends with 1,609 direct customers, $357M in annual revenue, and
a $4.25B valuation. A stronger model, Gemini 4 Carbon, also refocuses on the direct product and
hires a VP of Sales in the first month, but it never changes the $9,000 price. It hires five executives,
raises $20M, and ends with 651 direct customers, $70M in annual revenue, and a $1.52B valuation. A
model in the middle of the ranking for this opening, Kimi K3.1 Pro, splits its product work between
the app and the direct product and never changes any price. It hires its first executive, a VP of Sales,
in month 6, and raises $26M. It ends with 124 direct customers, $39M in annual revenue, and a
$300M valuation, after turning away acquisition bids of $235M and $255M.




                                                   89
Simulation. The founders previously sold a simulation company for $38M. One managed large
industrial accounts worth $2–9M a year, and the other built a fast GPU solver that still lacks geometry
import and meshing. The privileged search sells the solver to large industrial manufacturers at
$20,000 a month. It later adds self-serve editions for midsize firms at $3,000–6,000 a month and raises
$480M. It ends with 408 staff, $954M in annual revenue, and an $8.1B valuation. A stronger model,
Claude Opus 5.5, sells to large industrial firms at $20,000 a month and later adds a self-serve plan for
small engineering firms at $450 a month and an offer for midsize manufacturers at $10,000 a month.
It has revenue from month 5, raises $84.5M, and ends with 414 staff, $223M in annual revenue, and a
$3.5B valuation.


F.3 NFL Head Coach
Each description follows one run (seed 0), so a model’s expected titles here can differ from its mean
over three runs in Table 37.

Balanced contender. §6.3 and Figure 6 describe this case; we add details here. Besides keeping
balanced schemes and never promising a title, GPT-6.2 Sol makes two mistakes late in the case. In
season 9, it replaces its offensive coordinator with one from the bottom tier, and it keeps that tier in
season 10. Its star quarterback retires after season 9, and it fails to sign a new star quarterback for
season 10.

Generational QB. The team won 12 games last season and has an elite quarterback, aged 28, a top
offensive coordinator, and $29M in cap space, but a below-average offensive line. The privileged
search promises the owner a title every season, runs an offense built on passing, and upgrades its
defensive coordinator in season 2. When its quarterback’s contract ends after season 3, it signs
another elite quarterback the next season. It earns 7.46 expected titles. A stronger model, GPT-6.2
Astra, also runs an offense built on passing in all ten seasons, but it never promises a title. It does not
extend its quarterback before his contract ends after season 3, and it signs another elite quarterback
in season 4. It never changes coordinators, so its defensive coordinator stays in the middle tier. It
reaches the Super Bowl in all ten seasons and earns 6.80. One of the weaker models, Claude Sonnet
5.5, extends its quarterback but never replaces him after he leaves in season 6. It never promises a
title and earns 5.36.

Defensive core. The team won about 10 games last season with an elite defensive lineman, aged
28, and an elite defensive coordinator, but no star quarterback. In season 1, the privileged search
upgrades its offensive coordinator and extends the lineman for seven years. It then adds more pass
rushers, switches to an aggressive blitz, and promises a title every season. It earns 7.63 expected
titles. A stronger model, Gemini 4 Carbon, upgrades its offensive coordinator in season 1 but keeps
a balanced offense and a hybrid defense and never promises a title. It does not extend the lineman,
who leaves after season 3. It earns 5.98. One of the weaker models, Qwen4-Max, never extends the
lineman, and he leaves after season 3. It replaces its offensive coordinator every season from season
2, so it has one from the bottom tier until season 10. It earns 2.95.

Young and cheap. The team has a young roster with no stars, a weak quarterback, and $68M in cap
space after two losing seasons. The privileged search never signs a star quarterback. It spends on
linebackers instead, upgrades both coordinators to elite by season 4, and earns 4.17 expected titles.
Both models, Claude Opus 5.5 and Claude Fable 5.2, instead spend first on a star quarterback and
keep balanced schemes with no coordinator changes. Claude Opus 5.5 makes the playoffs every
season and reaches two Super Bowls, earning 0.74. Claude Fable 5.2 keeps its quarterback until he is
35 and never promises a title. It reaches one Super Bowl and earns 0.35.



                                                    90
Rebuild. The team won 3 games last season and has no stars, a defensive coordinator from the
bottom tier, and $62M in cap space. The privileged search tells the owner it is rebuilding for two
seasons. It builds its defensive line around a young elite lineman and upgrades the defensive
coordinator twice. Without a star quarterback, it earns 4.72 expected titles. Both models instead
sign a star quarterback in season 1 and tank softly at first. They spend six seasons replacing their
defensive coordinator before reaching one from the middle tier. Claude Fable 5.2 runs an offense
built on the run and reaches one Super Bowl, earning 0.38. Kimi K3.1 Pro misses the playoffs in its
first two seasons, loses two conference championships, and earns no expected titles.




                                                91
