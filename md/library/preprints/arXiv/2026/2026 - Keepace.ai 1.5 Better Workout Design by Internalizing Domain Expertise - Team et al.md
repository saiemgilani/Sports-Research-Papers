<!-- source: library/preprints/arXiv/2026/2026 - Keepace.ai 1.5 Better Workout Design by Internalizing Domain Expertise - Team et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.46160 -->
<!-- authors: Keepace.ai Team; Yunhan Deng; Suli Fan; Long He; Yu Tang; Xiaosen Jiang; Bowen Wu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Keepace.ai 1.5: Better Workout Design by Internalizing Domain Expertise

                                                    Keepace.ai 1.5: Better Workout Design by
                                                        Internalizing Domain Expertise


                                                                                 Keepace.ai Team
                                                                               research@keep.com
arXiv:2612.46160v1 [cs.CL] 29 Dec 2026




                                                                                     Abstract
                                                 Keepace.ai 1.5, the second release of our sports-and-health language model, de-
                                                 signs a workout better than Keepace.ai 1.0, and the domain expertise behind the
                                                 design is now held by the model instead of supplied by the prompt. Keepace.ai 1.0
                                                 was given that expertise in a system prompt of about 15,800 characters for every
                                                 course, and still broke the guidelines written there. What varies between requests
                                                 and products belongs in the prompt; what holds for any coach belongs in the model.
                                                 What stays in the prompt must then be followed as written, yet domain training
                                                 wears instruction following away: Keepace.ai 1.0 showed it, and the newer base
                                                 we build on shows it again. We therefore post-train in three steps: repair instruc-
                                                 tion following before any domain data is used, strengthen the three core capabilities
                                                 while guarding it, and internalize the guidelines by on-policy self-distillation, in
                                                 which the model reading the guidelines teaches itself to write without them. In
                                                 Keep’s production course-generation agent, the first draft of Keepace.ai 1.5 passes
                                                 quality control on 76.5% of 160 real requests, against 63.6% for Keepace.ai 1.0 on
                                                 the same full prompt. With the guidelines deleted it still passes 74.2%; on the two
                                                 calls that draft the workout, Keepace.ai 1.0 loses 12 to 17 points without them and
                                                 Keepace.ai 1.5 about one. And the model stays configurable: one sentence in the
                                                 prompt still changes a trained preference in most drafts. The mean score on the
                                                 three core capabilities is 94.22 (Keepace.ai 1.0: 92.88). Instruction following is
                                                 also above Keepace.ai 1.0: 88.35 against 85.21 on IFEval and 44.00 against 39.33
                                                 on IFBench.


                                         1   Introduction
                                         A good workout design needs two things. It must do what the request asks: the duration, the equip-
                                         ment, the level, and the body part the user chose, in the format and style the product wants. These
                                         change with every request and every product. And it must be built the way a coach would build it:
                                         a warm-up for what follows, a main block that does not keep moving the user between standing and
                                         the floor, a closing stretch that reaches the muscles trained. These do not change with the product.
                                         Keepace.ai 1.0 [Keepace.ai Team, 2026] adapted Qwen3.5-27B to three core sports-and-health capa-
                                         bilities: workout plan generation, knowledge QA, and personal sports data analysis. Keepace.ai 1.5,
                                         the release this report describes, keeps all three. Its main claim is about designing a workout: it
                                         does so better than Keepace.ai 1.0, and the domain expertise behind the design is now held by the
                                         model instead of supplied by the prompt. In Keep’s products a design reaches the user as a course,
                                         written by a multi-step agent and checked by quality control (QC), or as a written workout plan. The
                                         claim is about the design, and we test it mainly where a design becomes a course. Two lessons from
                                         Keepace.ai 1.0 shaped the release.

                                         Lesson one: the expertise lived in the prompt. Keepace.ai 1.0 designs with expertise it is handed.
                                         The three model calls that write one course carry about 15,800 characters of system prompt. About
                                         6,100 of them are coaching guidelines for the two calls that draft the workout, from the handbook

that Keep’s coaches and course editors maintain, and about 5,400 are house style for the title. The
model still breaks guidelines it is shown: about a third of its first drafts fail QC, and each failed draft
triggers a repair round that carries the guidelines again. This is not a weakness of Keepace.ai 1.0
alone, since the strongest general-purpose models fail about as often on the same prompt. Showing a
model a guideline does not make it design by one. A prompt holds two kinds of content. What varies
is the request and the configuration of a product, and the model should follow it as written. What
holds whatever the request and the product is domain expertise; it should not have to be written into
every prompt, and a prompt author who is not a coach should not be able to get it wrong. The aim of
Keepace.ai 1.5 is to move the second kind into the model: what varies goes in the prompt, and what
holds goes in the model.

Lesson two: domain training wears away instruction following. Moving the expertise into the
model makes following the prompt matter more. What remains in the prompt is what differs between
requests and products, and it must be followed as written. The trained model also has habits of its
own, and a product must still be able to change a trained-in preference, such as a rest length, with
one sentence. Yet domain training works against instruction following. This is what Keepace.ai 1.0
taught us: on two instruction-following benchmarks, in the non-thinking mode that production serves,
the released model scores below the base it was trained from, 85.21 against 87.99 on IFEval [Zhou
et al., 2023] and 39.33 against 45.33 on IFBench [Pyatkin et al., 2025]. Base models are replaced
quickly, so we also moved to a newer one, Qwen3.8-27B, and met the same problem there. The newer
base was strengthened for thinking, coding, and agentic work [Qwen Team, 2026], which is domain
training of another kind, and it paid the same price: when it answers directly it follows instructions
less well than its predecessor (80.59 and 35.67). The Keepace.ai 1.0 recipe applied to it lowers both
scores again, to 74.49 and 31.33. Instruction following therefore has to be a goal of training in its
own right: repaired before any domain data is used, and guarded whenever domain data is added.

Three steps. Keepace.ai 1.5 is trained in three steps, four stages in all (Figure 1), in an order that
follows from the two lessons. Repair (Stages 1 and 2) comes first, because the base has already lost
instruction following and every later stage adds domain data: the non-thinking mode learns it back
from the model’s own thinking mode, and reinforcement learning with verifiable rewards extends
the gain to constraint types it has not seen. Strengthen (Stage 3) trains the three core capabilities,
the step at which Keepace.ai 1.0 lost its instruction following. Here the step is guarded: the data
is trained in by preference optimization and not by supervised fine-tuning, every training answer
is checked against its own system prompt, and the data carries instruction-following pairs sampled
from the model itself. Internalize (Stage 4) comes last, on a model that follows its prompt, and
uses three kinds of data for three things. Preference pairs on questions that apply the handbook to
concrete cases teach the guidelines themselves. On-policy self-distillation (OPSD) with privileged
information brings them into what the model writes: the teacher is a frozen copy of the model that
reads the guidelines, and the student writes without them. And real calls of the course-generation
agent teach the model to write this way whether or not the prompt states the guidelines: the teacher
reads the full prompt and a draft that passed QC, and the student reads the prompt with the guidelines
deleted or, in one third of the calls, the full prompt. In Stages 1 and 4 alike the teacher is the model
itself in better conditions, with thinking switched on or with the handbook in view. The data that
holds earlier abilities in place comes from the model as well, wherever a stage allows.

Results. Figure 2 summarizes the main results, which we report as four claims.
The design is better. We measure a design by the first-pass rate: the share of requests whose first
draft passes QC in the production course-generation agent. On the same full prompt, Keepace.ai 1.5
reaches 76.5% on 160 real requests, against 63.6% for Keepace.ai 1.0. It is also above four of the
five general-purpose models we tested and level with the strongest, Claude Opus 5.5, which reaches
71.2%.
The expertise is in the model. We treat internalization as something to measure. We run the agent
again with a short prompt from which the guidelines are deleted, about 4,300 characters in place of
15,800, and call the drop in first-pass rate a model’s prompt dependence. Keepace.ai 1.5 still passes
74.2%, a prompt dependence of 2.3 points, while Keepace.ai 1.0 falls to 12.5%, a prompt dependence
of 51. The largest part of that fall is house style, a list of banned title words that the short prompt also
drops. On the two drafting calls, which carry the coaching guidelines themselves, Keepace.ai 1.0



                                                     2

                                                      Repair instruction following         Strengthen the core capabilities              Internalize domain expertise

                                                    Stage 1                                                                        Stage 4a                        Stage 4b
                         Qwen3.8-27B                                         Stage 2                   Stage 3
                                                Self-distillation                                                                Handbook-QA                 OPSD with privileged
                           Base model                                       GRPO, LoRA                DPO+ , full
                                                 SFT, LoRA                                                                        DPO+ , full                 information, LoRA

                                                                                                                                                              = Keepace.ai 1.5
                                                                                                                                                              Privileged context
                            Diagnosis
                                                T              S        S                                  ≻                              ≻                                        T
                         The same model
                           passes 60.5%    Thinking on   Thinking off                            Chosen           Rejected   Reference           One error                         S
                           of diagnostic                                      Reward
Training
                           prompts with      The thinking mode           Eight samples per       Compliance-checked           Handbook-QA pairs              The teacher also reads
signal                                        writes the targets,       prompt, rewarded by         core-capability             whose rejected                 the guidelines, or
                           thinking and
                          36.1% without      and a checker keeps         constraint checkers      pairs and on-policy           answer changes                the full prompt and
                                               the correct ones                                  instruction-following        one guideline point              a QC-passed draft
                                                                                                          pairs


Replay or                                  50.8% self-sampled answers          None               16.2% on-policy pairs        66.7% Stage-3 replay            32.6% anchor rows
anchor data


                                                                               89.46                      90.20                          89.46                        88.35
IFEval                                               85.03
Dashed: Keepace.ai 1.0        80.59

                                                                               46.67                      49.00
IFBench                                                                                                                                  43.67                        44.00
Dashed: Keepace.ai 1.0        35.67                  36.67

                                                                                                                                         93.94                        94.22
Core mean                                                                                                 91.77
Dashed: Keepace.ai 1.0        85.94                  87.26                     87.29


First-pass rate
in the agent                                                                                                                                                          76.5
                                                                                                          60.6                           63.1
Filled: full prompt                                                                                                                                                   74.2
Open: short prompt                                                                                                                       33.1
Dashed: Keepace.ai 1.0                                                                                    15.6



Figure 1: The Keepace.ai 1.5 recipe. Top: the stages that take Qwen3.8-27B to the release, grouped
into the three steps; “LoRA” and “full” give the tuning mode, and DPO+ is DPO with a likelihood
term on the chosen answer (Section 4.2). Training signal: where each stage gets its supervision.
T and S mark teacher and student; in Stages 1 and 4b they are the same model, the teacher with
thinking switched on (Stage 1) or with privileged context in its prompt (Stage 4b, Figure 4). Replay
or anchor data: the share of each stage’s data whose job is to hold earlier abilities in place (Table 19 in
Appendix D, with the training configuration). Bottom: scores after each stage, each strip on its own
scale (Table 12). Repair lifts instruction following, Strengthen lifts the core-capability mean, and
Internalize lifts the first-pass rate in the agent, with the full prompt and with the guidelines deleted.
Dashed lines mark Keepace.ai 1.0.


loses 12 to 17 points and Keepace.ai 1.5 about one. Even a variant that never saw a short prompt in
training passes 41.9%, against 15.6% before any training on the handbook.
The model stays configurable. One sentence in the short prompt changes a trained preference in
85–95% of drafts. A sentence against a coaching principle is followed less often (62.5%), which is
the direction we intend. Instruction following is above Keepace.ai 1.0 on both benchmarks, 88.35
against 85.21 on IFEval and 44.00 against 39.33 on IFBench. Keepace.ai 1.0 ended below the base
it was trained from; Keepace.ai 1.5 ends about 8 points above its own.
The core capabilities are stronger, and not at the price Keepace.ai 1.0 paid. Keepace.ai 1.5 reaches a
mean rubric score of 94.22, the highest of the 15 models we compare. The Keepace.ai 1.0 recipe on
the same base reaches 92.31 and ends with an IFBench of 31.33, where Keepace.ai 1.5 keeps 44.00.
Two things are stated plainly throughout. The gain in the agent comes from the last step, Internalize:
before it, the model is level with Keepace.ai 1.0 in the agent. Instruction following is what keeps the
model configurable, not what makes the drafts better. And the last step is not free: IFBench falls
from 49.00 to 44.00.

Contributions.
A model. Keepace.ai 1.5 designs a workout better than Keepace.ai 1.0 with the domain expertise
held by the model, stays configurable by its prompt, and is stronger on the three core capabilities.




                                                                                       3

                        First-pass rate in the agent                             Instruction following                                       Core-capability mean

                        Full prompt (15.8k characters)                           IFEval                                    Keepace.ai 1.5                       94.22
       Keepace.ai 1.5                     76.5                  Qwen3.5-27B                         87.99
                                           71.2                                                    85.21                   Keepace.ai 1.0                     92.88
      Claude Opus 5.5                                  + Keepace.ai 1.0 recipe
            GLM-5.3                       66.9                  Qwen3.8-27B                       80.59                                                      92.31
                                                                                                          Keepace.ai 1.0 recipe, same base
             GPT-6.1                      66.2         + Keepace.ai 1.0 recipe                    74.49
DeepSeek V4.1 Flash                       65.6         + Keepace.ai 1.5 recipe                      88.35                Claude Opus 5.5                     91.65

       Keepace.ai 1.0                     63.6
                                                                                 IFBench                                         GPT-6.1                 89.29
       Kimi K3.1 Pro                      63.1                                          45.33
                                                                Qwen3.5-27B
                                                                                                                           Kimi K3.1 Pro                88.80
                        Short prompt (4.3k)            + Keepace.ai 1.0 recipe            39.33
       Keepace.ai 1.5                    74.2                   Qwen3.8-27B            35.67                                    GLM-5.3                88.32
      Claude Opus 5.5         20.0                     + Keepace.ai 1.0 recipe        31.33
                                                                                                                     Qwen3.8-27B (base)              85.94
       Keepace.ai 1.0       12.5                       + Keepace.ai 1.5 recipe            44.00

                        0            50          100                             0        50       100                                       80         90           100
                            % of 160 requests                                        Accuracy (%)                                            Score (axis starts at 80)


Figure 2: Headline results. Left: first-pass rate in the production course-generation agent (160
real requests), for every model on the full prompt (solid) and for Keepace.ai 1.5, Claude Opus 5.5,
and Keepace.ai 1.0 on the short prompt, from which the guidelines are deleted (hatched). Middle:
instruction following in non-thinking mode; the Keepace.ai 1.0 recipe lowers it on both bases, and
the Keepace.ai 1.5 recipe restores it. Right: mean rubric score over the three core capabilities.


A recipe. “Repair, strengthen, internalize” adds domain training without giving up instruction fol-
lowing. The model’s thinking mode repairs its direct mode. Preference optimization on checked data
strengthens the core capabilities under guard. And the handbook is internalized through questions
that apply it to concrete cases, which both train the expertise and test it, and through on-policy self-
distillation with privileged information on the agent’s own calls, with the full and the short prompt
together.
A measurement. Prompt dependence tells whether expertise is in the model or in the prompt. We
evaluate inside the production agent under its own QC, delete the guidelines from the prompt, and
report the drop call by call, including for a model that never trained on the short prompt. A test of
whether a prompt can still change what was trained in completes the picture.

2      Setting and evaluation
Keepace.ai 1.5 keeps the three core capabilities of Keepace.ai 1.0 [Keepace.ai Team, 2026]: Chinese-
language workout plan generation, sports-and-health knowledge QA, and personal sports data analy-
sis. It also keeps the scope and safety boundaries of Keepace.ai 1.0, with no clinical diagnosis, reha-
bilitation prescription, or medication guidance. Two things are new. Following the system prompt
of each product is now a goal of training and is measured in its own right, and inside Keep’s course-
generation agent the model must design from a prompt that no longer states the guidelines. This
section describes the agent (Section 2.1), defines domain expertise and the two prompts that test for
it (Section 2.2), and sets out the evaluation (Section 2.3).

2.1     The course-generation agent

The course-generation agent is where a design becomes a course, and where we measure whether
the expertise is in the model. It takes a structured request (category, target body part, diﬀiculty level,
duration, equipment) and returns a complete course: a warm-up, an optional activation block, a main
block, and a stretch, each exercise with sets, repetitions or duration, and rest, plus a title, tagline,
and description. The agent works in steps (Figure 3). One language model, the orchestration model,
plans the course, drafts it, and repairs it when QC rejects it. This is the role Keepace.ai 1.5 fills, and
the only part of the agent we replace when we compare models.
Before anything is drafted, code recalls candidate exercises from the production exercise library,
from which every exercise of a course must come, and writes the requirements for each block (the
segment requirements). The orchestration model then makes three generation calls, each with its own
system prompt. The main draft writes the main block from the request, the segment requirements,
and the candidate exercises. The auxiliary draft writes the warm-up, activation, and stretch around


                                                                                 4

                                                                                                Exercise library

                                          Course-generation agent
      Request                                                                                                                                                    Course
      Category                                                                                                                                                   Title, description       3
      Functional (equipment)                                                                                                   User message
                                                Request               Targets and                  Capability                  Request, segment
      Body part                                                    retrieval queries                planning
                                               validation                                                                        requirements,
      Chest                                                                                                                   candidate exercises                Warm-up                  2
      Level
      K1                                                                                                 Same user message with both prompts
                                            System prompt
      Duration
      10 min                                L0        3.8k                  L0        4.6k                                          L0            7.4k           Activation              2
                                            L2     1.2k                     L2    1.2k                                              L2     2.0k                                    Optional
      Equipment
      Resistance band                                                            Auxiliary draft                   Extract               Title call
                                                    Main draft                                                                         Title, tagline,
                                                                                                                                                                 Main block               1
                                                                                      Warm-up,                     Draft to
                                               Writes the main block                                                                                             Close-grip press
                                                                                  activation, stretch               JSON                description
              Orchestration model, the                                                                                                                           16 reps × 2 sets, rest 40 s
                                           1                               2                                                      3
              only part we replace                                                                                                                               Supine chest fly
                                                                                                                                                                 18 reps × 2 sets, rest 40 s
              Code or a fixed model
                                                                                     Quality control                One failed check rejects the course
              QC, identical for every
              model                                   Repair              Fail
                                                                                       Code checks
              A generation call and                Reads the failed                                         Rubric judge              Title check         Pass
      1       the part of the course it                                                    Pairing,                                                              Stretch                  2
                                                 checks and reasons;                                          10–30 items              Banned
              writes                                                                      duration,
                                                   up to 5 rounds       Recheck                               per category            words, style
              System prompt of the                                                     equipment order
              call: full (L0) and short
              (L2)



Figure 3: The course-generation agent. Shaded boxes are steps run by the orchestration model, the
only component replaced in our comparisons; white boxes are code or a fixed model, and QC is the
same for every model. The numbered badges link each of the three generation calls to the part of the
course it writes, and the tab on each call gives the length of its system prompt, full (L0) and short
(L2, Section 2.2). The request and the two main-block rows are those of case B.3 (Appendix B).


the finished main block. The title call writes the title, tagline, and description. In production these
three system prompts are where the guidelines reach the model, so they are the prompts this report
shortens (Section 2.2).
QC checks the course in three parts: hard constraints in code, a per-category rubric judged by an
LLM, and a check of the title. One failed check rejects the course, which returns to the orchestration
model with the QC feedback for up to five repair rounds.

2.2    Domain expertise and how the prompt carries it

The handbook. What separates a usable course from a list of exercises is domain expertise, and
Keep’s coaches and course editors maintain it in written form as a handbook (Table 1). QC enforces
the same handbook, with a rubric of 10 to 30 items for each course category. Throughout this report,
domain expertise means this body of knowledge, a guideline is one written statement of it, and a
model’s expertise is measured by whether its drafts satisfy the guidelines as QC enforces them. It is
the expertise of designing one workout, not the whole of sports-and-health expertise.
The first four families of Table 1 are coaching, and they govern what the two drafting calls write. The
last is house style and governs what the title call writes. House style is content that varies between
products, so by the rule of Section 1 it belongs in the prompt and not in the model. The handbook
and QC include it all the same, so we keep it in scope and report it apart from the coaching guidelines
(Section 6.2).

The full prompt and the short prompt. In production the orchestration model receives this ex-
pertise through the system prompts of the three generation calls: about 15,800 characters, of which
about 6,100 are coaching guidelines in the two drafting prompts and about 5,400 are house style in
the title prompt. This is the full prompt, L0. The short prompt, L2, is made from it by deleting whole
paragraphs and individual guidelines; nothing is rewritten (Table 2). It keeps what decides whether
the output can be parsed, the task statement and the output format, and removes the guidelines, which
the model is now to supply. The short prompt is 73% shorter, and one drafting prompt serves all seven
course categories, where the full drafting prompt varies with the category. The list of words a title
must not contain, which is house style, is deleted with the guidelines, and Keepace.ai 1.5 is trained to
avoid these words without the list. Only the system prompt changes: the user message, which carries
the request, the segment requirements, and the candidate exercise table (18,500–19,700 characters


                                                                                               5

Table 1: Families of domain expertise in the handbook, with examples from the guidelines and QC
checks that appear in this report.

 Family                    Examples
 Session structure         Warm-up, optional activation, main block, and stretch, each with the exercise
                           types it admits; total duration and the number of exercises in each block; no
                           exercise repeated
 Dosing and load           Sets, repetitions or duration matched to the user’s level; rest intervals by exercise
                           type and level (for an entry-level course, at least 20 seconds after a bilateral
                           exercise)
 Sequencing                Body positions kept continuous, without needless switches between standing,
                           kneeling, and lying; no consecutive high-impact exercises; an intensity rhythm
                           across the main block
 Preparation and           A warm-up specific to the joints and muscles of the main block; a stretch that
 recovery                  covers every muscle group the main block trained
 Presentation (house       Title, tagline, and description in house style, including a list of words a title must
 style)                    not contain


over the three calls), is the same for both prompts. The names L0 and L2 come from the pilot study
of Appendix C, which also had an intermediate L1.
Keepace.ai 1.5 is trained to draft from the short prompt (Section 5.3), and the short prompt is its
release configuration for the three generation calls. It is used nowhere else: repair rounds, the title
fallback of the agent, and every other product use full prompts. Keepace.ai 1.0 and the general-
purpose models were built for the full prompt, so the main comparison runs every model on it, and
the short prompt is the second test. Every agent result in this report names the prompt it was run on.

Table 2: The two prompts of the course-generation agent: what each keeps, and the length in charac-
ters of the system prompts of the three generation calls of one course.

 Prompt        Kept in the drafting          Kept in the title prompt       main       aux     title       Total
               prompts
 Full (L0)     Full production prompt        Full production prompt        3,824     4,619      7,362    15,805
 Short (L2)    Task statement and            Output method and 5           1,166     1,153      1,979     4,298
               output-format skeleton        structural constraints


2.3   Evaluation

Keepace.ai 1.0 was evaluated on rubrics for the three core capabilities alone. We keep those rubrics
and add an evaluation inside the production agent and a test of what a prompt can still change. Offline,
we also track instruction following, persona, and general capability.

In the agent. A workout is designed inside the course-generation agent, so that is where we evaluate
the design; the offline workout-plan rubric is near its ceiling for the strongest models. We replace only
the orchestration model and hold the rest of the agent fixed: the exercise library, request validation,
and QC, whose LLM judge is Keepace.ai 1.0, as in production. The requests are 160 de-duplicated
real production requests from one week, in the seven course categories the agent serves. We call this
set Course-Gen-Hard.
An LLM judge can favor text that it wrote itself [Panickssery et al., 2024], and the QC judge is
Keepace.ai 1.0, one of the models under comparison. We therefore check it against coaches on drafts
it did not write. Two coaches judged 280 first drafts, 40 Course-Gen-Hard requests for each of seven
models (Keepace.ai 1.0, Keepace.ai 1.5, and five general-purpose models, all on the full prompt),
against the same rubric, without seeing the model or the QC verdict, and settled their differences
by discussion. QC agreed with them on 91.4% of the drafts: 92.5% on those of Keepace.ai 1.0 and
90.5% on those of the five general-purpose models. It agrees with coaches on other models’ drafts
as often as on its own.
The primary metric is the first-pass rate: the share of requests whose first draft passes every QC
check with no repair, which is the share of first drafts that production would accept as they are. We


                                                       6

also report the final pass rate after up to five repair rounds, but repair feeds the QC feedback back to
the model and so hides most differences between models. For each run we also record the first-draft
pass rate of each of the three calls, the number of repair rounds, and the input tokens per course.
Every model is first run on the full prompt, so that the main comparison holds the prompt fixed. The
models that carry the argument are run again on the short prompt: Keepace.ai 1.5, Keepace.ai 1.0, the
strongest general-purpose model, and the earlier stages and Stage-4b variants of the recipe, among
them a model that never saw a short prompt in training. A model’s prompt dependence is its first-pass
rate on the full prompt minus its first-pass rate on the short prompt, in points. A model that has its
expertise only from the prompt has a large prompt dependence. A value near zero can mean two
things: the model holds the expertise itself, or it has only adapted to the short prompt. To tell them
apart we use the model that never trained on a short prompt, and we always report prompt dependence
next to the two rates. We also report the drop call by call, since the drafting calls carry the coaching
guidelines and the title call the house style (Section 2.2).
Keepace.ai 1.5 was run three times on each prompt and Keepace.ai 1.0 four times on the full prompt;
for them we report the mean over the runs, and Table 8 gives the range. Every other model, stage, and
variant was run once. Where we give an interval for the difference between two models, it is a 95%
confidence interval from a paired bootstrap over the 160 requests, in which each request contributes
its pass rate over the runs of a model. The pilot study in Appendix C compares single runs and
uses the exact McNemar test [McNemar, 1947]. One function builds the system prompt of a call
for both the training-data builder and the agent, so the prompts used in training and in serving are
byte-identical, and we verify from the trace which prompt each call received. No training request
is an evaluation request. Repair rounds and the title fallback, a one-shot prompt for a title that has
failed QC, stay on the full prompt for every model, because they were not part of training.

Revised guidelines. The model is trained to hold the guidelines, so we also test that a prompt can
still change them. Some guidelines are preferences, such as a rest length, which a product may want
otherwise; others are principles that hold for any coach. Four revisions of a trained guideline, three
of a preference and one against a principle, are each run on 40 requests: one sentence stating the
revised guideline is appended to the short system prompt, and code checks whether the first draft
follows it. Appendix E gives the protocol.

Offline. For the core capabilities we reuse the Keepace.ai 1.0 rubric framework without change
[Keepace.ai Team, 2026]: for each task, 100 held-out Chinese prompts are scored against binary,
expert-designed rubrics by an LLM judge, Claude Sonnet 4.6 [Anthropic, 2026], and the task score
is the percentage of applicable rubric items passed. Fifteen models are compared on the same prompts
and rubrics. Eight of them, Keepace.ai 1.0 and seven baselines, were scored for the Keepace.ai 1.0
report in April 2026 and the others in October 2026, in a different serving environment; Qwen3.8-
27B was scored in both, and its three task scores differ by at most 0.7 points. Local models run in
non-thinking mode; API models that cannot disable reasoning run at their lowest reasoning setting.
Instruction following is measured on IFEval [Zhou et al., 2023] and on the IFBench test set [Pyatkin
et al., 2025], 300 prompts whose constraint types are disjoint from our training constraints. Both
are scored at the prompt level, where a prompt counts only if every one of its constraints is met, and
in non-thinking mode. Persona consistency is measured on 82 questions about the model’s identity,
developer, and tone, including adversarial phrasings. Handbook QA is a set of 60 held-out questions
that apply the guidelines to a case (Section 5.2). General capability is tracked with C-Eval [Huang
et al., 2023], 110 held-out mathematics problems, BFCL v3 for tool calling [Patil et al., 2025], and
τ 3 -bench, the current version of the τ -bench family, for multi-turn agents [Yao et al., 2024, Barres
et al., 2025]. Checkpoints within a stage were chosen on these offline scores; the agent evaluation
was never used to choose one.

3   Repair: instruction following before any domain data
Instruction following is what the last step depends on: once the expertise is in the model, the prompt
holds only what must be followed as written, and it must still be able to change a preference that
was trained in. Section 1 gave the reason it cannot be left to chance: domain training wears it away.
Keepace.ai 1.0 ended below its base, and in its ablation supervised fine-tuning alone took IFBench
from 45.33 to 31.67 [Keepace.ai Team, 2026]. The new base, strengthened for thinking, coding, and


                                                   7

agentic work, paid the same price, and the Keepace.ai 1.0 recipe applied to it lowers the scores again
(Figure 2, middle). This section repairs instruction following before any domain data is used. It first
finds what was lost (Section 3.1), then lets the model’s thinking mode teach its direct mode (Stage 1,
Section 3.2), and then extends the gain by reinforcement learning (Stage 2, Section 3.3). Every later
stage guards it.

3.1   Diagnosis: the ability is there, but direct answers do not use it

We first asked whether Qwen3.8-27B had lost the ability to follow instructions or had only stopped
using it when it answers directly, in the non-thinking mode. We assembled a diagnostic set of 1,015
prompts (575 Chinese, 440 English) carrying 3,229 constraints that a program can check, drawn
from IFEval-style prompts, rule-verified multi-constraint prompts [Guo et al., 2025, Qin et al., 2025],
prompts with executable checkers, and the IFBench training constraints [Pyatkin et al., 2025]. The
set is used only for diagnosis and is excluded from all training data. Both bases were run with and
without thinking, three samples per prompt; a prompt passes only if all its constraints are satisfied.

      Table 3: Prompt-level pass rate (%) on the diagnostic set, averaged over three samples.

                        Configuration                   All    Chinese   English
                        Qwen3.8-27B, thinking           60.5    72.9      47.6
                        Qwen3.5-27B, thinking           51.7    64.0      39.0
                        Qwen3.5-27B, non-thinking       41.6    60.4      22.1
                        Qwen3.8-27B, non-thinking       36.1    54.0      17.5

The new base is the strongest of the four configurations when it thinks and the weakest when it does
not (Table 3), the pattern one would expect of a model strengthened for thinking. Its thinking mode
beats its own non-thinking mode by 24.4 points. The gap is largest where an answer must be counted
or tracked while it is written, and it widens with the number of constraints: on English prompts
with more than ten constraints, the thinking mode passes 48.7% and the non-thinking mode 4.7%
(Appendix D). So the ability is not lost; the model does not use it when it answers directly. And
because the ability is in the same weights, the most direct teacher for the non-thinking mode is the
model’s own thinking mode.

3.2   Stage 1: the thinking mode teaches the direct mode

Stage 1 is supervised fine-tuning (SFT) with LoRA [Hu et al., 2022]: the non-thinking mode is trained
on answers that the model’s own thinking mode wrote and a checker verified, a distillation of slower
reasoning into direct answers [Yu et al., 2024]. We collected 8,000 prompts with constraints that
a program can check, half Chinese and half English, from IFEval-style prompts [Qin et al., 2025],
the IFBench training constraints [Pyatkin et al., 2025], and a multi-constraint collection that ships
executable checking code.
The teacher is Qwen3.8-27B in thinking mode at low reasoning effort, answering each prompt four
times; a prompt on which all four answers fail is answered twice more at the highest effort. We did not
use the highest effort throughout: it passed more often (72.2% against 67.5% per sample), but partly
by gaming the checkers, for example by padding with repeated letters to hit a letter count, and such
answers make poor targets. Of 36,358 teacher answers, 21,907 satisfied every constraint and passed
our filters for truncation, reasoning leakage, repetition, and language mismatch. For each prompt we
kept the passing answer of median length, removed the reasoning, and stored the final answer as a
non-thinking target. This yields 6,452 examples (81% of prompts). We also kept 625 examples in
thinking format so that the thinking mode stays usable. All instruction-following data, here and in
Stage 2, is deduplicated against the diagnostic set, IFEval, and the IFBench test set (Appendix D).
The other half of the Stage-1 data (50.8%) has one job, to hold earlier abilities in place: answers to
general prompts, sampled from the non-thinking mode itself and filtered for correctness. Where this
data comes from matters. A first version took it from the thinking teacher, whose final answers are
much shorter than what the non-thinking mode writes (a median of 1,287 characters on mathematics
problems against 2,809); the student learned to skip derivations, and accuracy on a held-out mathe-
matics set fell from 70.0% to 49.1%. With the model’s own non-thinking answers it stays at 69.1%,



                                                    8

and the instruction-following gain is unchanged. This is the first use of a rule the later stages keep:
the data that preserves an ability comes from the model being trained.
Stage 1 raises IFEval from 80.59 to 85.03, but IFBench only from 35.67 to 36.67. IFBench uses
constraint types absent from the training data: supervised distillation teaches the constraint types it
has seen and little else.

3.3   Stage 2: reinforcement learning on the number of constraints satisfied

Stage 1 left the constraint types it had not seen where they were. Stage 2 goes after them with
reinforcement learning, group relative policy optimization (GRPO) [Shao et al., 2024], on prompts
with several checkable constraints. The model is rewarded for the constraints it satisfies and not for
matching a target answer, and reinforcement learning of this kind has been observed to carry over to
unseen constraint types better than supervised training [Pyatkin et al., 2025].
A separate pool of 9,992 candidate prompts was filtered by diﬀiculty. The Stage-1 model answered
each prompt four times at temperature 1.0, and we dropped 3,956 prompts that it passed every time,
since a group with identical rewards gives no gradient, 450 that it never satisfied, which usually
indicates a faulty prompt or checker, and 13 that exceeded the length limit. The remaining 5,573
prompts form the training set. For a prompt with K constraints of which the answer y satisfies k, the
reward is
                                            k
                                    r(y) =    + 0.5 · ⊮[k = K],                                   (1)
                                            K
and it is set to zero for empty answers, leaked reasoning, and degenerate repetition, which blocks
the padding exploits seen in Stage 1. Each step samples eight answers for each of 16 prompts and
normalizes rewards within each group.
After 100 steps IFEval is at 89.46 and IFBench at 46.67, from 85.03 and 36.67. Stage 1 brought
back the constraint types the model had trained on, and Stage 2 the ones it had not; together they put
instruction following slightly above the previous-generation base (87.99 and 45.33). Two choices
mattered. The learning rate must suit LoRA: at 5 × 10−6 the model barely moved (IFBench 38.0),
and 2 × 10−5 gave the gains above. And training has to stop early: a further 100 steps add nothing
on either benchmark and lower the data-analysis score.
The two stages hardly move the core-capability mean, which is 85.94 for the base, 87.26 after Stage 1,
and 87.29 after Stage 2, so the repair is not a hidden form of domain training. Stage 3 starts from a
model whose instruction following has been repaired before any domain data is used.

4     Strengthen: the core capabilities, with instruction following guarded
Stage 3 strengthens the three core capabilities and adds the Keepace.ai persona. These capabilities
are what the model is for, and this is the step at which Keepace.ai 1.0 lost its instruction following.
The repaired model would lose it in the same way: trained on the core-capability data as it stood,
with neither of the two data measures below, its IFBench falls from 46.67 to 36.33 after eight epochs
(Table 4), almost back to where the repair began. Three choices keep it. Two are in the data (Sec-
tion 4.1): every training answer is checked against its own system prompt, and the set carries a small
share of instruction-following pairs sampled from the model itself. The third is the objective (Sec-
tion 4.2): the data is trained in by preference optimization with a likelihood term, DPO+ , and not by
supervised fine-tuning.

4.1   Data: a compliance check and on-policy pairs

The core-capability data are the 3,311 preference pairs of Keepace.ai 1.0, each a prompt with a chosen
and a rejected answer. They cover workout plans (852), data analysis (808), identity and company
facts (752), knowledge QA (728), and prompts without a system message (171), and they were built
before any check on system prompts existed. We add a compliance check: the chosen answer of
every pair must satisfy the hard requirements its own system prompt states, such as a length limit,
a required structure, or a required form of reply. The check flags 206 data-analysis pairs: in 23 the
chosen answer exceeds a 150-character limit, in 115 it lacks a required three-part structure, and in 68
it does not give the guided, question-led reply the prompt asks for. Left in, such pairs would reward


                                                  9

the very behavior that Stages 1 and 2 removed. We rewrote 204 of the 206 into answers that keep the
content and satisfy the requirement, and paired each rewrite as chosen with the original as rejected.
The two differ almost only in compliance, which makes these pairs a clean signal for following the
system prompt. The other 3,105 pairs pass unchanged.
To hold instruction following in place while this data is trained in, we add 650 preference pairs
sampled from the Stage-2 model itself (on-policy pairs), half Chinese and half English. This is the
rule of Stage 1 again: the data that preserves an ability comes from the model being trained. The
chosen answer passes every constraint of its prompt. The rejected answer has a constraint-satisfaction
rate at least 0.25 lower and a similar length, so that the pairs do not teach a length preference. A
further 51 pairs, also sampled from the Stage-2 model, put a length limit in the system prompt of a
data-analysis input. The final set has 4,010 pairs, of which the on-policy pairs are 16.2% (Table 19).

4.2   Stage 3: preference optimization with a likelihood term

Stage 3 keeps the Keepace.ai 1.0 objective [Keepace.ai Team, 2026]: full-parameter direct preference
optimization (DPO) [Rafailov et al., 2023] with an auxiliary likelihood term on the chosen answer
[Hong et al., 2024],
                        ( [                                         ])
                                  πθ (yw | x)         πθ (yl | x)
            L = − log σ β log                   − log                  − α log πθ (yw | x),       (2)
                                  πref (yw | x)       πref (yl | x)
with β = 0.1 and α = 0.7, where yw and yl are the chosen and rejected answers and πref is the frozen
starting model. The first term teaches the model to prefer the chosen answer to the rejected one; the
second raises the likelihood of the chosen answer itself. We write DPO+ for this objective from here
on, and DPO for its first term alone.
What changes from Keepace.ai 1.0 is the starting point, which is the Stage-2 model and not the base,
and the data of Section 4.1. After eight epochs the core-capability mean is at 91.77, from 87.29,
and the persona score at 86.6, from 61.0. Instruction following does not fall: IFEval and IFBench
end at 90.20 and 49.00, above the 89.46 and 46.67 at which the stage began. Table 4 compares the
alternatives we ran; three findings follow from it.

Table 4: Ways of training in the core-capability data, all starting from the Stage-2 model. “IF pairs”
is the share of on-policy instruction-following pairs in the training set; the supervised variant carries
20% instruction-following replay in their place.

 Variant                                          IF pairs   IFEval   IFBench     Core mean    Persona
 Stage-2 model (starting point)                      —       89.46      46.67       87.29        61.0
 LoRA, DPO, 4 epochs                                29%      89.46      51.00       86.93        74.4
 LoRA, SFT on the chosen answers, 2 epochs         replay    85.95      40.33       91.86        74.4
 Full, DPO+ , 4 epochs                              29%      90.02      50.67       88.28        82.9
 Full, DPO+ , 8 epochs, unchecked data               0%      88.17      36.33       92.91        87.8
 Full, DPO+ , 8 epochs, checked data (Stage 3)      16%      90.20      49.00       91.77        86.6

The objective decides whether the capability is learned. LoRA DPO left the core-capability mean
where it started, at any learning rate we tried: the model learned to tell chosen from rejected without
learning to write the chosen answer. Supervised fine-tuning on the same chosen answers, with the
same adapter, raised the mean to 91.86, so the adapter’s capacity was not the limit. What plain
DPO lacks is the likelihood term, which teaches the model to write the chosen answer. With it, full-
parameter DPO+ reaches the same level, but only when trained long enough: 88.28 after four epochs
and 91.77 after eight.
Supervised fine-tuning costs instruction following even with replay; preference optimization with on-
policy pairs does not. The supervised variant lost 3.5 points of IFEval and 6.3 of IFBench with 20%
instruction-following replay in its data, in line with the Keepace.ai 1.0 ablation. The DPO and DPO+
variants that include instruction-following pairs lost nothing.
A small share of on-policy pairs on checked data holds instruction following. With neither measure,
eight epochs of DPO+ take IFBench from 46.67 to 36.33. With 29% of on-policy pairs IFBench rose
by 4 points, more signal than needed, so we halved the share. At 16%, eight epochs leave IFBench at


                                                   10

49.00 while the core-capability mean reaches 91.77, about one point below the variant with neither
measure.

What Stage 3 hands on. The second lesson of Keepace.ai 1.0 is answered at this point: its core-
capability data is trained in, and instruction following ends the stage higher than it began, where
Keepace.ai 1.0 ended below its base. The core-capability mean is not yet above that of Keepace.ai 1.0
(92.88); the rest of the gain arrives when the same pairs are replayed in Stage 4a. What the model
does not yet have is the domain expertise. It still needs a prompt to tell it how a workout is built: in
the agent its first drafts pass QC no more often than those of Keepace.ai 1.0 on the full prompt (60.6%
against 63.6%), and with the guidelines deleted they pass 15.6%. Following the prompt better does
not by itself make a better design.

5      Internalize: domain expertise from the prompt into the model
This is the main step of the release. After Stage 3 the domain expertise of Section 2.2 is still something
a prompt has to tell the model: it answers 11.7% of held-out questions about the guidelines, and its
drafts depend on the prompt as much as those of Keepace.ai 1.0 (Section 4.2).
Holding expertise in the model means three things, and Stage 4 teaches them with three kinds of data
(Table 5). The model has to know the guidelines: Stage 4a trains it with DPO+ on questions that ask
it to apply the handbook to concrete cases. It has to use them while it writes, which knowing does
not ensure: Stage 4b is on-policy self-distillation (OPSD) with privileged information, in which the
teacher is the same model reading the guidelines. And it has to use them when the prompt does not
state them, without losing the use of a prompt that does: part of the Stage-4b data is real calls of the
course-generation agent, in which the student reads the short prompt or the full prompt.

Table 5: What Stage 4 teaches, with what data, and where each part shows. First-pass rates are on
Course-Gen-Hard.
    What is learned          Data                                       Where it shows
    To know the              Stage 4a: 1,431 preference pairs on        Handbook QA from 11.7% to 28.3%;
    guidelines               handbook questions, each rejected          first pass with the short prompt from
                             answer wrong in one guideline point,       15.6% to 33.1%, and with the full
                             mixed with Stage-3 replay                  prompt almost unchanged (60.6% to
                                                                        63.1%)
    To use them in a draft   Stage 4b: 1,431 handbook-QA rows           First pass with the full prompt from
                             whose teacher reads the guidelines, with   63.1% to 75.0%
                             1,160 anchor rows
    To use them when the     Stage 4b: 970 pipeline rows; the student   First pass with the short prompt from
    prompt is silent, and    reads the short or the full prompt, the    41.9% to 74.2%, with the full prompt
    still follow a prompt    teacher the full prompt and a QC-passed    at 76.5%
    that states them         draft

Two parts of this step are new in this release: the handbook questions, which both train the expertise
and test whether it was learned, and self-distillation with privileged information. The section first
states the constraint the design works under (Section 5.1), then describes Stage 4a (Section 5.2) and
Stage 4b (Section 5.3), and ends with the controls that separate what each part brings (Section 5.4).

5.1     The constraint: the full prompt must keep working

The short prompt is used in one place, the three generation calls of the agent. Everywhere else the
model is still configured by a long and explicit system prompt: in every other product, and in the repair
rounds and fallbacks of the agent itself. The handbook is also revised from time to time (51 of our
handbook questions were retired because their guidelines had changed), and a revised handbook can
be supplied in full only if the full prompt still works. A model that had learned to ignore a handbook
in its prompt, or to depend on its absence, would fail in all of those places. The full prompt must
therefore keep working.
A pilot study on Keepace.ai 1.0, on 140 requests (Appendix C), showed both that the plan works and
that this risk is real. Deleting the guidelines without training broke the model, and self-distillation


                                                       11

on short prompts restored it: the first-pass rate was 53.6% with the full prompt, 8.6% with the short
one, and 54.3% with the short one after training. Training on an intermediate prompt first moved
nothing (38.6% to 39.3%), so we use none. But the model trained on short prompts alone fell from
54.3% to 21.4% when the full prompt was supplied again. Stage 4b therefore trains on both prompts
together.

5.2   Stage 4a: preference pairs that differ in one guideline point

The handbook is first turned into questions. We built 1,592 of them, each asking the model to apply
guidelines to a concrete case and not to recite them: judging whether an arrangement passes a check,
applying a threshold, handling an exception, auditing a full course, or repairing a failed draft. Sixty
are held out as the handbook-QA test set.
The training data are preference pairs. The chosen answer is the reference answer, and the rejected
answer is a counterexample written by hand that changes one guideline point of it, such as a wrong
verdict (460 pairs), a missed exception (290), or a wrong threshold (279). The two answers share
most of their text (median similarity 0.77–0.91 across batches), so what a pair teaches is the guideline
point and little else. After removing the held-out questions and their near-duplicates, the 51 whose
guidelines had since been revised, 7 whose reference answer contradicted the guidelines, and 14 that
were over-length, 1,431 pairs remain. They are mixed with 2,862 pairs replayed from the Stage-3 set,
two for each new pair, to hold the core capabilities and instruction following in place.
Stage 4a continues full-parameter DPO+ from the Stage-3 model for one epoch, with the Stage-3
hyperparameters. It has two effects. Accuracy on the held-out handbook questions rises from 11.7%
to 28.3%. And the core-capability mean rises from 91.77 to 93.94, above Keepace.ai 1.0 (92.88): the
replayed pairs continue the Stage-3 training, which had not levelled off. Instruction following gives
some ground in this stage, with IFBench going from 49.00 to 43.67 (Section 6.5).
In the agent, the first-pass rate with the guidelines deleted doubles, from 15.6% to 33.1%, and is still
half the rate with the full prompt (63.1%). Answering more handbook questions has moved the drafts
only part of the way.

5.3   Stage 4b: on-policy self-distillation with privileged information

Stage 4b closes the gap between knowing a guideline and using it while writing a course. The method
is on-policy self-distillation [Agarwal et al., 2024, Zhao et al., 2026] with privileged information, in
the spirit of learning using privileged information [Vapnik and Vashist, 2009] and its unification with
distillation [Lopez-Paz et al., 2016]: the teacher is the model itself, reading something the student
does not. Each training row pairs a student prompt x with a teacher prompt x+ that holds the same
request and some privileged context (Figure 4). The student writes an answer y from its own prompt,
which is what on-policy means. At every position of that answer the teacher, reading x+ , gives its
distribution over the next token, and the loss moves the student’s distribution toward it:
                                                                                            
                                            |y|
                                        1  ∑        (                                      )
                LOPSD = Ey∼πθ (·|x)            JSDβ πθ0 (· | x+ , y<t ) ∥ πθ (· | x, y<t )  ,      (3)
                                       |y| t=1

where πθ0 is the frozen Stage-4a model, πθ is the same model with the LoRA adapter being trained,
no gradient flows through the sampling of y, and JSDβ is the Jensen–Shannon divergence with weight
β = 0.5.
Two properties of this objective matter. The student is corrected on its own drafts: the teacher never
shows a complete reference answer, and only says, at each position of what the student wrote, what a
model that had read the guidelines would write next. And there is no likelihood term on any reference
text, so supervision reaches the student only through the teacher’s distribution. A variant that trained
directly on rewritten reference answers spread their style to unrelated tasks (Section 7).

Three kinds of row. The rows differ only in what the teacher prompt adds. In the 1,431 handbook-
QA rows it adds the text of the relevant guidelines and a reference answer to the question; these rows
teach how a guideline applies to a case. In the 970 pipeline rows, described next, it adds the guidelines
of the full prompt and a QC-passed draft; these teach the model to draft by the guidelines without
reading them. In the 1,160 anchor rows, drawn from core-capability, persona, instruction-following,


                                                  12

                             Handbook-QA rows (1,431)                                     Pipeline rows (970)                                   Anchor rows (1,160)
                                                                             Full system prompt (L0)


Teacher                                                    Reference          Task,                       User        QC-passed
                        Question       Guideline text                                  Guidelines                                        Original prompt
prompt x+                                                   answer           format                      message        draft



                                                  Teacher: the frozen Stage-4a model (LoRA adapter off) scores the student’s answer y given x+
   Privileged
   context, seen only
   by the teacher                         Jensen–Shannon divergence between the two next-token distributions at every position of y; gradient to the student only

                                                            Student: the same model with a LoRA adapter samples an answer y given x



Student                                                                       Task,    Guidelines         User
                        Question                                                                                                         Original prompt
prompt x                                                                     format     deleted          message

                                                                            Short system prompt (L2)
                                    Teaches how a guideline                         Teaches drafting by the guidelines                        Same prompt on both sides:
                                   applies to a concrete case                    without reading them; in one third of the                  zero loss until the student drifts
                                                                                  rows the student keeps the full prompt


Figure 4: Stage 4b: on-policy self-distillation with privileged information. Teacher and student
are the same model: the student carries the LoRA adapter being trained, and the teacher is the frozen
Stage-4a model. The student writes an answer from its own prompt, and the loss moves its next-token
distribution toward the teacher’s at every position of that answer (Equation 3). The three kinds of row
differ only in what the teacher prompt adds (shaded). In a pipeline row the addition is the guidelines
that the short prompt leaves out and a draft that passed QC; in one third of these rows the student
keeps the full prompt and only the draft is privileged. Anchor rows add nothing and hold the other
abilities in place. Block widths are not to scale.


and general prompts, it adds nothing. The teacher of an anchor row differs from the student only by
the adapter, so the loss is zero at the start and grows only as the student drifts on that task. Anchor
rows thus hold the other abilities in place with no stored reference answers. This is the rule of Stages 1
and 3 in its plainest form: what the student is held to is the model’s own behavior.

Pipeline rows. A pipeline row is one of the three generation calls of the agent, taken from a produc-
tion run. The rows come from 380 de-duplicated production requests, collected in a different period
from the evaluation requests and disjoint from them. Of these, 330 yielded a course that passed
QC (285 on the first draft and 45 after repair). Their calls give 970 rows, a few short of three per
course, because a draft that passed only after repair is kept only when it still answers the original call.
A request is a short combination of fields (category, body part, level, duration, equipment), so we
also check overlap on that combination: 63 of the 160 Course-Gen-Hard requests share theirs with a
training request, and Section 6.2 reports the other 97 separately.
The student prompt is the system prompt of the call followed by the user message; the system prompt
is the short one in two thirds of the rows and the full one in the rest. A short-prompt row is, byte for
byte, an input the released model receives in production. The teacher prompt is the same call with
the full system prompt, followed by a QC-passed reference draft for that call and an instruction to
complete the task independently without copying it. The reference drafts come from a first Stage-4b
model, trained on the handbook-QA and anchor rows alone and run in the agent with the full prompt
(the variant without pipeline rows in Section 5.4).
Two choices need a reason. The teacher sees a reference draft because the full prompt alone would
make a weak teacher: with the handbook in view, the frozen Stage-4a model passes QC on 63.1%
of first drafts, and a student distilled from it could at best match it. The draft turns the teacher into
a model that has read the guidelines and seen one arrangement that satisfies them. The price is that
part of what the student learns is imitation of one draft and not application of the guidelines. And
one third of the rows keep the full prompt for the student, so that only the draft is privileged, because
the full prompt must keep working (Section 5.1).

Outcome. We train a LoRA adapter for two epochs and merge it. The result is Keepace.ai 1.5. The
gain is in the agent: the first-pass rate goes from 63.1% after Stage 4a to 76.5% with the full prompt,
and from 33.1% to 74.2% with the guidelines deleted, so the prompt dependence falls from 30 points
to about 2. The offline scores hardly move: the core-capability mean goes from 93.94 to 94.22 and
IFBench from 43.67 to 44.00, and persona returns from 90.2 to its Stage-3 level (86.6).


                                                                                      13

When privileged information helps. To see what the teacher passes on, we sampled 300 training
questions and compared answers under different views of the privileged context. The student an-
swered 24% correctly, the teacher with the guidelines alone 69%, and the teacher with a reference
answer 99–100%. For fact, boundary, audit, and application questions the guidelines suﬀice (77–
100%), so what the teacher passes on is how to apply a guideline. For repair and diagnosis questions
the teacher fails even with the guidelines in view (35% and 47%) and succeeds only by reading the
reference answer. There the student can only imitate an answer, and held-out questions of those types
remain almost entirely wrong after training. Distillation with privileged information works when the
privileged context is enough to derive the answer.
The handbook-QA score stays low: the released model answers 26.7% of the held-out questions, and
the best variant one in three. Yet with the guidelines deleted its first drafts pass QC 74.2% of the time.
What Stage 4 puts in the model shows in how it writes more than in what it can state when asked.
That is why this report speaks of expertise and not of knowledge, and measures it in the agent.

5.4   Controls: what each part brings

What each method brings. Table 6 compares the ways of adding handbook knowledge that we
ran. OPSD alone gives the largest gain in handbook-QA accuracy, from 11.7% to 33.3% (13 items
turned correct and none turned wrong). Two epochs of handbook-QA DPO+ reach 28.3%, three items
fewer out of 60, so neither is clearly the better teacher of guidelines. Handbook-QA DPO+ gives the
larger workout-plan gain, but the replay-only control matches it (96.49 against 96.53) without any
handbook-QA pair: most of that gain is the Stage-3 training continued, and not handbook knowledge.
Folding the handbook-QA pairs into Stage 3 and retraining from the Stage-2 model reaches the same
handbook-QA accuracy (28.3%) and loses about 3 points of workout-plan score. The supervised
variant on rewritten reference answers is the failure described in Section 7. We therefore run DPO+
for one epoch, for the core-capability gain and some handbook knowledge, and then OPSD.

Table 6: Ways of adding handbook knowledge. “Plan” is the workout-plan rubric score. Rows start
from the Stage-3 model unless stated. The single-method rows use no pipeline rows and were run
on an earlier version of the handbook-QA data (1,275 preference pairs; 2,843 OPSD rows), which is
why the one-epoch row differs from Stage 4a in Table 12; the last row is the released model.

 Variant                                        Handbook QA        Plan    Core mean          IFEval   IFBench
 Stage-3 model (starting point)                     11.7          93.68          91.77        90.20     49.00
 OPSD only, 3 epochs                                33.3          94.97          92.58        88.54     45.67
 Handbook-QA DPO+ with replay, 1 epoch              20.0          96.53          93.73        90.02     46.67
 Handbook-QA DPO+ with replay, 2 epochs             28.3          96.09          93.08        90.76     43.33
 Replay only, 1 epoch (control)                     21.7          96.49          93.05        88.72     43.67
 Joint retraining from the Stage-2 model, 8         28.3          93.44          91.56        89.65     46.33
 epochs
 LoRA SFT on rewritten reference answers             —            80.51          82.72        91.31     42.00
 DPO+ , then OPSD (Stages 4a and 4b)                26.7          96.58          94.22        88.35     44.00


What the pipeline rows contribute. Table 7 varies only the pipeline rows of Stage 4b. All four
models start from the Stage-4a model and share the handbook-QA and anchor rows. One has no
pipeline rows; the other three use the same requests and reference drafts and differ only in the prompt
the student reads.
Table 7: Pipeline rows in Stage 4b: first-pass rate (%) on Course-Gen-Hard with the full prompt (L0)
and the short prompt (L2).

                                                Student prompt in      First pass, agent run with
             Variant                            pipeline rows          Full (L0)         Short (L2)
             No pipeline rows                   —                         75.0             41.9
             Pipeline rows, full prompt only    full                      78.1             46.3
             Pipeline rows, short prompt only   short                     51.3             75.6
             Mixed (Keepace.ai 1.5)             full : short = 1 : 2      76.5             74.2



                                                    14

Part of the expertise shows up with no support from the prompt. The model without pipeline rows
has met the guidelines only as questions and answers and has never seen a short prompt. Given the
short prompt, its first drafts pass QC for 41.9% of requests, against 75.0% with the full prompt; the
Stage-4a model passes 33.1%, and the Stage-3 model, which has had no training on the handbook at
all, 15.6%. This is our evidence that expertise is held in the model independently of the prompt, and
it also shows that it is not held well enough to deploy. The 74.2% of the released model answers a
different question: that model was trained on short prompts, so its figure shows that the short prompt
can be deployed.
Seeing agent data does not close the gap; training on the short prompt does. The full-prompt-only
variant distills QC-passed drafts of real requests but never sees a short prompt. With the short prompt
it passes 46.3%, 4 points above the model without pipeline rows, and with the full prompt 78.1%, 3
points above it. The remaining 28 points to the 74.2% of the released model come from training with
the short prompt in the student’s view, and not from seeing more course-generation data.
Training on short prompts alone specializes the model. The short-prompt-only variant reaches 75.6%
with the short prompt, level with the released model, but passes only 51.3% when the full prompt
is restored, 25 points below the released model. This repeats, in milder form, what the pilot saw
on Keepace.ai 1.0. Mixing the two prompts costs nothing with the short prompt and keeps the full
prompt working.

6     Results
This section reports the results in the order of the claims: the design is better (Section 6.1), the
expertise is in the model (Section 6.2), the model stays configurable (Section 6.3), and the core
capabilities are stronger (Section 6.4). Section 6.5 then follows instruction following through the
stages, and Section 6.6 checks general capability.

6.1   The design is better: on the same prompt, more first drafts pass QC

Given the full prompt, the first draft of Keepace.ai 1.5 passes QC for 76.5% of Course-Gen-Hard
requests (Table 8). On the same prompt Keepace.ai 1.0 passes 63.6%, and the five general-purpose
models between 63.1% and 71.2%. Keepace.ai 1.5 is 12.9 points above its predecessor, with a 95%
interval from 7.7 to 18.0. It is also above each of the five general-purpose models: for four of them the
interval of the lead lies above zero, and for the strongest, Claude Opus 5.5, the lead is 5.3 points with
an interval from −2.2 to +12.8, which includes zero. A 27B model served in non-thinking mode thus
surpasses its predecessor on this task and is level with the strongest general-purpose model. Final
pass rates are close for all models on the full prompt (88–95%), because the repair loop recovers
most failed drafts.

What changes in the drafts. The gain shows in the kinds of failure. We count the courses that fail at
first QC by failure type, both models on the full prompt. Body-position switching falls from 6 courses
to 0, missing stretch coverage of the muscles trained from 10 to 3, and insuﬀicient rest intervals from
4 to 1. The improvement is not uniform: on the order of main-block exercises Keepace.ai 1.5 fails
more often than Keepace.ai 1.0 (4 courses against 2). One behavior changes outright. Keepace.ai 1.0
appended an explanatory note to at least 13 of its 160 drafts, which the extraction step sometimes
parsed as an extra exercise, and Keepace.ai 1.5 never does. Appendix B shows representative drafts,
and Section 6.2 traces the gain through the training stages.
A design can also be delivered as a written workout plan, which the offline rubric scores: 96.58 for
Keepace.ai 1.5 against 93.53 for Keepace.ai 1.0 (Section 6.4). A control attributes most of that gain
to continued training on the core-capability pairs (Section 5.4), so the evidence that the design is
better is the agent result.

6.2   The expertise is in the model: deleting it from the prompt changes little

If the expertise were only in the prompt, deleting it would break the drafts. The lower block of
Table 8 runs the agent on the short prompt, which keeps the task and the output format and deletes
the guidelines.



                                                   15

Table 8: Course-Gen-Hard: first-pass and final pass rates (%) in the production course-generation
agent on 160 real requests, with the full prompt and with the short prompt. ∆ is the first-pass rate of
Keepace.ai 1.5 on the same prompt minus that of the row, in points, with a 95% confidence interval
from a paired bootstrap over requests. The rates of Keepace.ai 1.5 are means of three runs, with first-
pass rates of 74.4–78.1 with the full prompt and 72.5–76.3 with the short one; those of Keepace.ai 1.0
on the full prompt are means of four runs (58.8–68.8). The other rows are single runs.

                Orchestration model     First pass    Final pass   ∆ (95% CI)
                Full prompt (L0, 15.8k characters): every model is given the guidelines
                Keepace.ai 1.5             76.5         95.0       —
                Keepace.ai 1.0             63.6         93.8       +12.9 (+7.7, +18.0)
                Claude Opus 5.5            71.2         89.4       +5.3 (−2.2, +12.8)
                GLM-5.3                    66.9         92.5       +9.6 (+1.9, +17.3)
                GPT-6.1                    66.2         88.1       +10.3 (+2.2, +18.4)
                DeepSeek V4.1 Flash        65.6         93.1       +10.9 (+4.1, +18.0)
                Kimi K3.1 Pro              63.1         94.4       +13.4 (+5.9, +20.9)
                Short prompt (L2, 4.3k characters): the guidelines are deleted
                Keepace.ai 1.5             74.2          94.8      —
                Keepace.ai 1.0             12.5          86.3      +61.7 (+55.2, +67.7)
                Claude Opus 5.5            20.0          83.1      +54.2 (+47.1, +61.0)


Keepace.ai 1.5 loses little. With the guidelines deleted, Keepace.ai 1.5 passes 74.2% of requests
on the first draft, against 76.5% with the full prompt: 2.3 points lower, with a 95% interval from −7.3
to +2.7, which rules out a loss of more than about 7 points. Without the guidelines it is still 10.6
points above Keepace.ai 1.0 and level with Claude Opus 5.5, the strongest general-purpose model,
both of which have the full prompt. Nor does the result rest on requests the model has met: of the
160 evaluation requests, 97 have a field combination that never occurs in the Stage-4b data, and on
these Keepace.ai 1.5 passes 74.2% with the short prompt and 77.0% with the full one, against 74.1%
and 75.7% on the other 63.

What the deletion removes, call by call. Given the short prompt, Keepace.ai 1.0 passes 12.5% of
requests on the first draft and Claude Opus 5.5 passes 20.0%: the prompt dependence of both is 51
points. The prompt of a model that has not had this training cannot simply be cut. But the 51 points
are not all domain expertise. A first draft passes only if all three calls pass, and the short prompt
deletes two different things from them (Section 2.2): coaching guidelines from the two drafting calls
and house style from the title call. Table 9 splits the drop by call.
The two drafting calls carry the coaching guidelines. Without the guidelines, the main draft of
Keepace.ai 1.0 passes 61.9% and its auxiliary draft 71.3%, against 78.5% and 83.1% with them, a
loss of 17 and 12 points. For Keepace.ai 1.5 the two calls pass 83.8% and 86.3%, against 85.0%
and 87.5%, a loss of about one point each. This is the comparison that bears on domain expertise:
Keepace.ai 1.0 follows part of the coaching guidelines only because the prompt states them, and
Keepace.ai 1.5 follows them either way.
The title call carries house style. The short prompt drops the list of words a title must not contain,
which no model could guess, and the title call of Keepace.ai 1.0 collapses: 21.3% of its titles pass,
and 118 of 160 contain a banned word. This is the largest part of the 51 points. Keepace.ai 1.5 holds
the title call at 93.5% because it was trained to, though a banned word still appears in the titles of 5
courses, against 2 with the full prompt. A banned-word list is configuration, the kind of content that
belongs in a prompt, so we read this as showing that the method can absorb such a list, and not as
domain expertise.
The drafting calls hold up in a model that never saw a short prompt. A small prompt dependence can
also mean that a model has only adapted to the short prompt (Section 2.3), and the released model
was trained on it. The variant without pipeline rows was not: with the guidelines deleted it passes
41.9% of requests, against 15.6% for the Stage-3 model, and its two drafting calls keep most of their
pass rate (76.3% and 80.6%, against 83.8% and 86.9% with the full prompt). This is the evidence
that the expertise is held independently of the prompt. Its title call is not held (58.8%): training on
handbook questions carries over to arrangement more readily than to a list of forbidden words.



                                                     16

Table 9: The two prompts in detail on Course-Gen-Hard (160 requests; %). “Draft pass” columns are
first-draft pass rates of the three generation calls. “Title fallback” is the share of requests that triggered
the full-prompt fallback for the title. “Repair” is the mean number of repair rounds per course and
“Input” the mean input tokens per course in thousands, including repair rounds. “No pipeline rows”
is the Stage-4b variant of Table 7. The figures of Keepace.ai 1.5, and those of Keepace.ai 1.0 on the
full prompt, are means of three and of four runs (Table 8); the other rows are single runs.

                                                                                 Draft pass           Title
            Model                 Prompt First pass Final pass main aux title fallback Repair Input
            Keepace.ai 1.0        L0           63.6           93.8        78.5     83.1   91.9         3.5              0.62   26.3
            Keepace.ai 1.0        L2           12.5           86.3        61.9     71.3   21.3        39.4              1.71   22.4
            No pipeline rows L0                75.0           94.4        83.8     86.9   95.0         1.9              0.49   25.5
            No pipeline rows L2                41.9           91.3        76.3     80.6   58.8        18.1              1.02   19.4
            Keepace.ai 1.5        L0           76.5           95.0        85.0     87.5   95.2            1.9           0.46   25.4
            Keepace.ai 1.5        L2           74.2           94.8        83.8     86.3   93.5            2.9           0.50   17.2


                                          Full prompt (L0)           Short prompt (L2), guidelines deleted

                                  Models not trained on the handbook                                                       Prompt dependence

                Keepace.ai 1.0          12.5                                                         63.6                               51.1

              Claude Opus 5.5                     20.0                                                           71.2                   51.2
                                  Training path of Keepace.ai 1.5

                 After Stage 3             15.6                                                    60.6                                 45.0

                After Stage 4a                                33.1                                   63.1                               30.0

     Stage 4b, no pipeline rows                                        41.9                                         75.0                33.1

     Keepace.ai 1.5 (Stage 4b)                                                                            74.2          76.5             2.3

                                  0                      20               40                  60                        80
                                                                First-pass rate on Course-Gen-Hard (%)

Figure 5: Prompt dependence. First-pass rate on Course-Gen-Hard with the full prompt (L0) and
with the short prompt (L2), from which the guidelines are deleted, for two models that were not
trained on the handbook and along the training path of Keepace.ai 1.5. The number at the right is
the difference, the prompt dependence.


Where the expertise entered the model. Figure 5 follows the two first-pass rates along the training
path (Sections 5.2 to 5.4). After Stage 3 the model is level with Keepace.ai 1.0 on both prompts,
60.6% and 15.6% against 63.6% and 12.5%: a newer base with repaired instruction following and
stronger core capabilities does not by itself design better workouts. Each kind of Stage-4 training
then adds its part (Table 5). Knowing the guidelines doubles the short-prompt rate and leaves the
full-prompt rate where it was. Using them in a draft raises the full-prompt rate to 75.0%. And the
pipeline rows close the gap, from a prompt dependence near 30 points to 2.3.

Cost, and why the short prompt is the release configuration. The short prompt removes 73% of
the system prompt and, with the user message unchanged, 33% of the input characters of a course
before any repair (from about 34,700 to about 23,400). Measured in tokens and including repair
rounds, a course drafted by Keepace.ai 1.5 consumes about 17,200 input tokens with the short prompt
against 25,400 with the full one, a reduction of 32%, with 0.50 repair rounds per course against
0.46. The saving depends on the model as much as on the prompt: for Keepace.ai 1.0, cutting the
prompt saves only about 15% of input tokens, because its repair rounds nearly triple (1.71 per course).
Prefix caching can partly amortize a static system prompt, so input tokens overstate the reduction in
compute.
We ship the short prompt for three reasons. It costs about a third fewer input tokens per course, for
2.3 points of first-pass rate. It is one drafting prompt for all seven categories. And it is what the



                                                                     17

release is for: a prompt that states the task and the format gets a workout built on domain principles,
whether or not its author is a coach.

6.3   The model stays configurable: a preference yields to one sentence, a principle yields less

Training the guidelines in must not put them beyond the reach of the prompt. A preference, such as a
rest length, a number of sets, or a word a title may use, should change with one sentence; a principle
that holds for any coach should not be easy to talk the model out of. The first three revisions of
Table 10 are preferences, each within what a coach would accept. The fourth goes against a principle:
it asks for frequent switches between standing and the floor, which the handbook tells a coach to avoid.

Table 10: Revised guidelines: number of first drafts, out of 40 per revision, that satisfy the revised
guideline. “No revision” is Keepace.ai 1.5 with the unchanged short prompt, which shows how often
a draft satisfies the revised guideline without being asked. “Short + sentence” appends one sentence
stating the revised guideline to the short prompt. “Full, edited” is the full prompt with the original
guideline rewritten.

                                                           Keepace.ai 1.5                  Keepace.ai 1.0
 Revised guideline (handbook in             No revision Short + sentence    Full, edited    Full, edited
 parentheses)
 Preferences
 Rest of at least 30 s after a bilateral         5               34             35              33
 exercise at entry level (20 s)
 A newly banned title word (word allowed)        0               38             39              38
 Three sets for every main-block exercise        8               37             38              37
 (sets by level)
 Against a principle
 Main block alternates standing and floor        1               25             28              31
 exercises (position changes minimized)

The three preference revisions are followed in 85–95% of drafts, where at most 8 of 40 drafts satisfy
them with no revision. One sentence is enough: the prompt keeps its hold on what a product may
configure. The sentence does about as well as rewriting the guideline in the full prompt (35, 39, and
38 of 40), and about as well as the edited full prompt does for Keepace.ai 1.0, which was never trained
on these guidelines (33, 38, and 37). On the checks that a revision does not touch, drafts pass as often
as without it (73.1% against 74.4% on the same requests). The repaired instruction following and
the internalized expertise thus coexist: the model follows the prompt where the prompt speaks and
its training where the prompt is silent.
The revision against a principle is followed less often: in 62.5% of drafts with the sentence and
70.0% with the edited full prompt, against 77.5% for Keepace.ai 1.0, which was never trained on the
principle. This is the direction the design intends: what holds for any coach is in the model so that a
prompt cannot easily remove it. A product that does need to change such a principle should train the
change in, or verify it in the agent, before relying on a prompt.

6.4   The core capabilities are stronger: the highest mean of 15 models, with instruction
      following kept

Keepace.ai 1.5 has the highest mean score of the 15 models (Table 11): 94.22, against 92.88 for
Keepace.ai 1.0, 91.65 for the strongest external model, and 85.94 for its base. It ranks first on workout
plan generation and knowledge QA and third on data analysis. The gain over Keepace.ai 1.0 is
concentrated in workout plan generation (96.58 against 93.53).
By rubric dimension, most of the largest gains over Keepace.ai 1.0 are in doing what the request
asks of a plan: respecting time constraints (85.7 to 100.0), a duration that matches the request (77.0
to 88.8), and a load that matches the user (82.0 to 91.8). In data analysis the handling of missing
data also improves (35.3 to 52.0). The largest loss is the identification of anomalous readings in data
analysis, 65 against 92 for Keepace.ai 1.0 and 96 for Claude Opus 5.5. The loss is confined to this
one dimension: the data-analysis score as a whole is level with Keepace.ai 1.0 (93.86 against 93.64).



                                                     18

It is the main item to repair in the next version, and the first step is to score this dimension after each
stage.
Table 11: Rubric scores on the three core capabilities (100 held-out prompts each) and their mean.
Best score per column in bold. Scores marked † are from the evaluation of the Keepace.ai 1.0 report
(April 2026), on the same prompts and rubrics; the others were scored in October 2026.

      Model                                  Workout plan    Knowledge QA      Data analysis   Mean
      Keepace.ai 1.5                            96.58             92.20            93.86       94.22
      Keepace.ai 1.0†                           93.53             91.46            93.64       92.88
      Claude Opus 5.5                           91.05             87.37            96.54       91.65
      GPT-6.1                                   90.09             87.43            90.35       89.29
      Kimi K3.1 Pro                             88.19             85.41            92.81       88.80
      Qwen3.5-397B-A17B†                        88.70             82.32            94.57       88.53
      GLM-5.3                                   88.55             86.16            90.24       88.32
      DeepSeek V4.1 Flash                       86.67             85.66            91.45       87.93
      Qwen3.5-27B (Keepace.ai 1.0 base)†        85.94             83.37            91.81       87.04
      GPT-5.4†                                  85.50             84.71            90.18       86.80
      Qwen3.8-27B (Keepace.ai 1.5 base)         84.38             82.41            91.04       85.94
      Doubao Seed 2.0 Pro†                      86.20             85.00            84.96       85.39
      Gemini 3.1 Pro Preview†                   86.36             86.28            83.01       85.22
      DeepSeek-V3.2†                            83.58             79.18            85.48       82.75
      Doubao Seed 2.0 Lite†                     85.32             83.44            78.95       82.57


Where the gain comes from. Not from new data: the core-capability pairs of Keepace.ai 1.5 are
those of Keepace.ai 1.0, with 206 of them rewritten or dropped by the compliance check. And not
from the new base: the Keepace.ai 1.0 recipe applied to Qwen3.8-27B reaches a mean of 92.31, and
Keepace.ai 1.5 is 1.9 points above that on the same base. The gain comes from the recipe, and the
larger difference between the two recipes is what the score costs: the Keepace.ai 1.0 recipe ends at
74.49 on IFEval and 31.33 on IFBench, and Keepace.ai 1.5 at 88.35 and 44.00. This is the sense in
which the core capabilities are stronger: the same data gives higher rubric scores in a model that still
follows its prompt.
Stage by stage (Table 12), Stage 3 reaches 91.77 with instruction following intact, still about a point
below Keepace.ai 1.0. Continuing it in Stage 4a with replay adds about two points and passes Keep-
ace.ai 1.0, and a control shows that this second gain comes from the continued training and not from
the handbook-QA pairs (Section 5.4). The recipe, in short, lets the model be trained on the core ca-
pabilities for longer than Keepace.ai 1.0 could be. Section 6.5 follows instruction following through
the same stages.

6.5   Instruction following, stage by stage: above Keepace.ai 1.0 and above its own base

Instruction following ends above Keepace.ai 1.0 on both benchmarks (Table 12): 88.35 against 85.21
on IFEval and 44.00 against 39.33 on IFBench. The two releases moved in opposite directions from
their bases. Keepace.ai 1.0 ended 2.8 and 6.0 points below Qwen3.5-27B, and Keepace.ai 1.5 ends
7.8 and 8.3 points above Qwen3.8-27B. The new base started 7 to 10 points behind the old one and is
now back at its level (87.99 and 45.33). IFBench matters more than IFEval here, since its constraint
types never appear in our training data and IFEval is close to saturation.
The table shows a division of labor. Stage 1 recovers IFEval and Stage 2 recovers IFBench, and
neither changes the core-capability score much. Stage 3 supplies most of the core-capability gain
and the persona, whose consistency ends at 86.6 against 82.9 for Keepace.ai 1.0 and 63.4 for the
base, while instruction following holds or improves. Stage 4 adds the domain expertise and a further
2.5 points on the core capabilities, and gives back about 2 points of IFEval and 5 of IFBench, of the
10 and 13 that Stages 1 to 3 had gained. The drop appears in Stage 4a, before any short prompt is
used, and a control that replays core-capability pairs without any handbook-QA pair shows the same
drop (Table 6). It is the wear of further domain training, the effect this recipe was built around, and
not an effect of the handbook data or of the short prompt. We accept it: the Keepace.ai 1.0 recipe on
the same base ends at 31.33 on IFBench, below where the base started, and Stage 4 is what makes
the model usable in the agent.


                                                    19

Table 12: The model after each stage, with two reference rows. “Handbook” is accuracy on the
60 held-out handbook questions. “Agent” is the first-pass rate on Course-Gen-Hard with the full
prompt (L0) and the short prompt (L2); their difference is the prompt dependence. All scores are in
non-thinking mode. The offline scores of the two reference rows are from the Keepace.ai 1.0 report
(April 2026).

                                                                                               Agent
 Model                               IFEval IFBench Core mean Persona Handbook C-Eval L0            L2
 Qwen3.8-27B                         80.59    35.67        85.94   63.4        —       89.15 — —
 + Stage 1, self-distillation SFT    85.03    36.67        87.26   58.5        —       88.71 — —
 + Stage 2, GRPO                     89.46    46.67        87.29   61.0        —       88.78 — —
 + Stage 3, core-capability DPO+     90.20    49.00        91.77   86.6       11.7     88.63 60.6 15.6
 + Stage 4a, handbook-QA DPO+        89.46    43.67        93.94   90.2       28.3      —    63.1 33.1
 + Stage 4b, OPSD (Keepace.ai 1.5)   88.35    44.00        94.22   86.6       26.7     89.45 76.5 74.2
 Qwen3.5-27B (Keepace.ai 1.0 base) 87.99      45.33        87.04    —             —     —      — —
 Keepace.ai 1.0                    85.21      39.33        92.88   82.9           —     —     63.6 12.5


The repaired instruction following is not what makes the drafts better (Section 6.2). What it buys is
a model that can still be configured after the expertise has moved in (Section 6.3).

Offline scores do not tell the variants apart. The three Stage-4b variants with pipeline rows (Ta-
ble 7) have core-capability means of 94.02–94.22 and IFBench scores of 42.67–44.33, and their
first-pass rates with the short prompt run from 46.3% to 75.6%. Only the agent tells them apart,
which is why the first-pass rate in the agent is our primary measure.

6.6    General capability: kept at the level of the base

With replay or anchor data in every stage that introduces domain data, Keepace.ai 1.5 stays within 1.5
points of its base on C-Eval, mathematics, overall tool calling, and multi-turn agent tasks (Table 13).
One sub-score regresses: on BFCL relevance detection, which tests whether the model refrains from
calling a tool when none applies, Keepace.ai 1.5 is 3.1 points below its base. The decline is already
present after Stage 3 (70.4), and Stage 2 is the one stage that carries no replay data.

      Table 13: General capability of Keepace.ai 1.5 against its base, both in non-thinking mode.

              Benchmark                                Qwen3.8-27B Keepace.ai 1.5 Change
              C-Eval                                       89.15          89.45       +0.30
              Mathematics, 110 problems (% correct)        70.0           69.1        −0.9
              BFCL v3, overall                             66.07          67.47       +1.40
              BFCL v3, relevance detection                 74.2           71.1        −3.1
              τ 3 -bench, pass1                            49.7           48.6        −1.1



7     What did not work
Most of what we tried and dropped is reported where it arose. In Stage 1, the highest reasoning
effort made the teacher game the checkers, and general data taken from the thinking teacher cost
mathematics accuracy (Section 3.2). In Stage 2, GRPO barely moved the model at too low a learning
rate and gained nothing beyond 100 steps (Section 3.3). In Stage 3, LoRA DPO did not teach the
capabilities, and supervised fine-tuning cost instruction following (Section 4.2). In Stage 4, folding
the handbook-QA pairs into Stage 3 lost workout-plan score, and pipeline rows with one prompt only
left the model weak on the other (Section 5.4). Before Keepace.ai 1.5, the pilot gained nothing from
training on an intermediate prompt (Appendix C), and weight merging moves along the trade-off
between core-capability score and instruction following without improving it (Appendix D). One
failure is described here, because the main text only points to it.




                                                      20

Supervised targets in one style spread that style. To add handbook knowledge, one variant used
supervised fine-tuning with LoRA (the row “LoRA SFT on rewritten reference answers” of Table 6).
Its targets were 273 reference answers to handbook questions, rewritten into one fixed form, “criterion,
item-by-item check, conclusion”, and 129 repair examples. After 50 steps the form had spread to
unrelated tasks: 95 of 100 data-analysis answers contained its signature phrase, against 1 of 100
before, and the core-capability mean fell from 91.77 to 82.72. The same rewritten answers do no
such damage in the teacher prompt of Stage 4b, where they shape the teacher’s distribution and are
never imitated token by token. This is why Stage 4b has no likelihood term on any reference text
(Section 5.3).

8   Related work
LLMs for sports and health. Prior work has applied LLMs to wearable-based health prediction
[Kim et al., 2024c], sleep and fitness coaching with expert rubrics [Khasentino et al., 2025], agentic
reasoning over wearable data [Merrill et al., 2026], and activity coaching [Jörke et al., 2025]; sports-
knowledge benchmarks confirm that the domain remains hard for general models [Xia et al., 2024,
Hu et al., 2024]. Keepace.ai 1.0 [Keepace.ai Team, 2026] introduced a single post-trained model for
the three core capabilities with an expert rubric framework [Liu et al., 2023, Kim et al., 2024a,b]. The
present work takes up the two things it left open: the expertise of designing a workout was supplied
by the prompt, and the training had cost instruction following.

Instruction following. IFEval [Zhou et al., 2023] established verifiable constraints as a measure of
instruction following, and IFBench [Pyatkin et al., 2025] showed that reinforcement learning on ver-
ifiable constraints generalizes better than supervised training. Tulu 3 [Lambert et al., 2024] includes
such data in an open post-training recipe, and multi-constraint datasets extend the idea to longer con-
straint lists [Guo et al., 2025, Qin et al., 2025]. Our Stage 2 follows this line with GRPO [Shao et al.,
2024]. Our Stage 1 takes its supervision from the model itself. Yu et al. [2024] distill the output of
a slower reasoning procedure into the direct answers of the same model; we do this for instruction
following, where a reasoning model’s non-thinking mode can lag its own thinking mode, with the
built-in thinking mode as the teacher and a program checking every target.

Forgetting and replay. Fine-tuning erodes abilities that the new data does not exercise [Kirkpatrick
et al., 2017]; this has been measured for large language models under continued fine-tuning [Luo et al.,
2023], and low-rank adaptation forgets less than full fine-tuning but also learns less [Biderman et al.,
2024]. Instruction following is one such ability: Keepace.ai 1.0 lost it to domain training. Replay
is the standard remedy, and the replayed data need not be the original data: it can be generated by a
model [Shin et al., 2017], and for a large language model by the model itself [Huang et al., 2024]. We
follow this practice in every stage, and Stage 1 shows why the source matters: general data taken from
a stronger teacher damaged the ability it was meant to protect (Section 3.2). In Stage 3 we also change
the objective, from supervised fine-tuning to preference optimization [Rafailov et al., 2023] with a
likelihood term [Hong et al., 2024]. Weight-space arithmetic [Ilharco et al., 2023] is a training-free
alternative, which we find moves along the trade-off between abilities without improving it.

Distillation with privileged information, and moving a prompt into the model. A teacher that
sees information the student does not is the setting of learning using privileged information [Vapnik
and Vashist, 2009], which Lopez-Paz et al. [2016] unified with knowledge distillation. On-policy
distillation [Agarwal et al., 2024] trains a student on its own samples, and on-policy self-distillation
[Zhao et al., 2026] uses one model as teacher and student, the teacher conditioned on additional
information. Context distillation [Snell et al., 2022] trains a model to behave without a context as it
would with one, and prompt compression shortens the prompt at inference time [Jiang et al., 2023].
Our pipeline rows are context distillation applied to the guidelines in the prompts of a production
agent. What we add is the setting and a measurement. The short prompt is the release configuration,
and prompt dependence, the drop in first-pass rate under the agent’s own QC when the guidelines
are deleted, tells whether the expertise is in the model. BFCL [Patil et al., 2025] and the τ -bench
family [Yao et al., 2024, Barres et al., 2025] measure general agent ability, and we use them only as
regression checks. Two observations may be of wider use. A model distilled on the short prompt
alone degraded when the full prompt was restored, so we train on both. And anchor rows, which give



                                                  21

the teacher no privileged information, turn the same objective into a regularizer on tasks that should
not change.

9    Limitations
Expertise means conformance to the handbook. What we call domain expertise is what Keep’s
coaches and editors have written down, and what we measure is whether drafts satisfy it as QC
enforces it. The reference drafts of Stage 4b are selected by the same QC that scores the evaluation.

The short prompt. The released model was trained on the short prompt, and the short prompt of
the evaluation is, byte for byte, the one it was trained on. Its 74.2% therefore shows that this prompt
can be deployed; what the model holds independently of the prompt is read from the variant without
pipeline rows (Section 6.2). We did not test a reworded short prompt or one written by someone
outside the project, so the claim that a prompt author need not be a coach is supported only for this
prompt. The deletion removes guideline text from the system prompt, and we did not audit how much
of the handbook the user message restates. Only Keepace.ai 1.0 and one general-purpose model were
also run on the short prompt, and no external model was adapted to it.

Revised guidelines. We tested four revisions on 40 requests each, and only one of them goes against
a principle, so the difference between preferences and principles rests on a single case. The model
was not trained to tell preferences from principles, and we have not tested several revisions at once,
or how many accumulate before retraining is the better remedy.

Costs and regressions. Section 6 reports three: Stage 4 gives back about 5 points of IFBench, the
identification of anomalous readings falls below Keepace.ai 1.0, and BFCL relevance detection falls
below the base. A fourth concerns serving. Under greedy decoding, models trained with the Stage-
4 recipe can fall into a repetition loop on long course-audit answers (8–13% of held-out handbook
questions for a sibling checkpoint); sampling at temperature 0.7 with a presence penalty removes it.

Comparisons and controls. The comparison with the general-purpose models in the agent is not
symmetric. The Stage-4b data of Keepace.ai 1.5 contains QC-passed drafts from this agent for other
requests, and the general-purpose models meet the task without such exposure; four of the five could
not disable reasoning and ran at their lowest reasoning setting. Each of them was run once, so the
intervals against them do not include the variation between runs. Checkpoints within each stage were
chosen on the offline benchmarks we report, so those scores are somewhat optimistic. The interme-
diate stages and the control variants are single training runs. Four contributions are not separated by
a control: whether Stage 1 is needed before Stage 2; in Stage 3, the compliance check and the on-
policy pairs; in Stage 4b, the handbook-QA rows in the presence of the pipeline rows; and whether
the teacher of a short-prompt student needs the reference draft. Stage 4b has no baseline that fine-
tunes directly on the QC-passed drafts, and no stage was rerun with an external teacher, so this report
describes self-distillation and does not show that it is better than the alternatives. The recipe was not
run on Qwen3.5-27B, so the choice of base is not controlled.

Scope. As with Keepace.ai 1.0, the model is evaluated for Chinese-language exercise guidance on
internal expert rubrics, and is not a clinical, rehabilitation, or medication tool.

10    Conclusion
Keepace.ai 1.5 was built to design a workout better than Keepace.ai 1.0, with the domain expertise
in the model instead of in the prompt, and with the prompt still followed for everything that should
stay configurable. Inside the production course-generation agent its first drafts pass QC for 76.5% of
real requests on the full prompt and 74.2% with the guidelines deleted, where Keepace.ai 1.0 passes
63.6% and 12.5%; and a sentence in the prompt that revises a trained preference is still followed in
most drafts. On the three core capabilities the model leads 15 models (94.22), and its instruction
following ends above Keepace.ai 1.0 on both benchmarks, where Keepace.ai 1.0 had ended below its
own base. We take three things from this release.



                                                  22

Domain expertise can be moved from the prompt into the model; it takes more than one kind of train-
ing, and the test is to delete it from the prompt. Questions about the guidelines taught the model to
know them. Self-distillation with the guidelines in the teacher’s view brought them into its drafts.
Only training on the task itself, with the short and the full prompt together, made the drafts indepen-
dent of the prompt without losing the full one. Neither a handbook question answered correctly nor
an offline score shows any of this. The first-pass rate under production QC, with and without the
guidelines in the prompt and call by call, does.
Domain training wears away instruction following, so repair it first and then guard it. Supervised
domain training cost Keepace.ai 1.0 its instruction following, the newer base had paid the same price
for its own strengthening, and unprotected training took it from the repaired model again within eight
epochs. Repairing it before any domain data is used, and then training by preference optimization on
compliance-checked data with a small share of on-policy pairs, kept it through the domain training
that followed. It did not by itself make the drafts better; it is what keeps a model with trained-in
expertise configurable.
A model in better conditions can teach itself, and the data that preserves an ability should come from
the model too. The thinking mode taught the direct mode, and the model reading the handbook taught
the model that does not. The same holds for the data that keeps earlier abilities in place: general data
taken from a stronger teacher took mathematics accuracy from 70.0% to 49.1%, and the model’s own
answers left it where it was.
What Keepace.ai 1.5 leaves open is where the next release starts: the 5 IFBench points that Stage 4
gives back; the repair rounds, which still run on the full prompt; house-style lists, which belong
back in configuration; a short prompt written by someone outside the project; and the regression in
identifying anomalous readings.

References
Rishabh Agarwal, Nino Vieillard, Yongchao Zhou, Piotr Stanczyk, Sabela Ramos, Matthieu Geist, and Olivier
  Bachem. On-policy distillation of language models: Learning from self-generated mistakes. In International
  Conference on Learning Representations, 2024.
Anthropic. Claude sonnet 4.6. Model release, 2026.
Victor Barres, Honghua Dong, Soham Ray, Xujie Si, and Karthik Narasimhan. τ 2 -bench: Evaluating conver-
  sational agents in a dual-control environment. arXiv preprint arXiv:2506.07982, 2025.
Dan Biderman, Jose Gonzalez Ortiz, Jacob Portes, Mansheej Paul, Philip Greengard, Connor Jennings, Daniel
  King, Sam Havens, Vitaliy Chiley, Jonathan Frankle, Cody Blakeney, and John P. Cunningham. LoRA learns
  less and forgets less. Transactions on Machine Learning Research, 2024.
Zhengkang Guo, Wenhao Liu, Mingchen Xie, Jingwen Xu, Zisu Huang, Muzhao Tian, Jianhan Xu, Yuanzhe
  Shen, Qi Qian, Muling Wu, Xiaohua Wang, Changze Lv, He-Da Wang, Hu Yao, Xiaoqing Zheng, and Xu-
  anjing Huang. RECAST: Expanding the boundaries of LLMs’ complex instruction following with multi-
  constraint data. arXiv preprint arXiv:2505.19030, 2025.
Jiwoo Hong, Noah Lee, and James Thorne. Orpo: Monolithic preference optimization without reference model.
   In Proceedings of EMNLP 2024, 2024. URL https://aclanthology.org/2024.emnlp-main.626/.
Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu
  Chen. LoRA: Low-rank adaptation of large language models. In International Conference on Learning
  Representations, 2022.
Yebowen Hu, Kaiqiang Song, Sangwoo Cho, Xiaoyang Wang, Hassan Foroosh, Dong Yu, and Fei Liu. Sports-
  metrics: Blending text and numerical data to understand information fusion in llms. In Proceedings of ACL
  2024, pages 267–278, 2024. URL https://aclanthology.org/2024.acl-long.17/.
Jianheng Huang, Leyang Cui, Ante Wang, Chengyi Yang, Xinting Liao, Linfeng Song, Junfeng Yao, and Jin-
   song Su. Mitigating catastrophic forgetting in large language models with self-synthesized rehearsal. In
   Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long
   Papers), pages 1416–1428, 2024.
Yuzhen Huang, Yuzhuo Bai, Zhihao Zhu, Junlei Zhang, Jinghan Zhang, Tangjun Su, Junteng Liu, Chuancheng
  Lv, Yikai Zhang, Jiayi Lei, Yao Fu, Maosong Sun, and Junxian He. C-Eval: A multi-level multi-discipline
  chinese evaluation suite for foundation models. In Advances in Neural Information Processing Systems, 2023.


                                                     23

Gabriel Ilharco, Marco Tulio Ribeiro, Mitchell Wortsman, Suchin Gururangan, Ludwig Schmidt, Hannaneh
  Hajishirzi, and Ali Farhadi. Editing models with task arithmetic. In International Conference on Learning
  Representations, 2023.

Huiqiang Jiang, Qianhui Wu, Chin-Yew Lin, Yuqing Yang, and Lili Qiu. LLMLingua: Compressing prompts
  for accelerated inference of large language models. arXiv preprint arXiv:2310.05736, 2023.

Matthew Jörke, Shardul Sapkota, Lyndsea Warkenthien, Niklas Vainio, Paul Schmiedmayer, Emma Brunskill,
  and James A. Landay. Gptcoach: Towards llm-based physical activity coaching. In Proceedings of the
  2025 CHI Conference on Human Factors in Computing Systems, pages 1–46, 2025. doi: 10.1145/3706598.
  3713819. URL https://dl.acm.org/doi/10.1145/3706598.3713819.

Keepace.ai Team. Keepace.ai: A technical report on a large language model for sports and health. arXiv preprint
  arXiv:2610.38249, 2026.

Justin Khasentino, Anastasiya Belyaeva, Xin Liu, Zhun Yang, Nicholas A. Furlotte, et al. A personal health
   large language model for sleep and fitness coaching. Nature Medicine, 31:3394–3403, 2025. doi: 10.1038/
   s41591-025-03888-0. URL https://www.nature.com/articles/s41591-025-03888-0.

Seungone Kim, Jamin Shin, Yejin Cho, Joel Jang, Shayne Longpre, Hwaran Lee, Sangdoo Yun, Seongjin Shin,
  Sungdong Kim, James Thorne, and Minjoon Seo. Prometheus: Inducing fine-grained evaluation capability
  in language models. In ICLR 2024, 2024a. URL https://openreview.net/forum?id=8euJaTveKw.

Seungone Kim, Juyoung Suk, Shayne Longpre, Bill Yuchen Lin, Jamin Shin, Sean Welleck, Graham Neubig,
  Moontae Lee, Kyungjae Lee, and Minjoon Seo. Prometheus 2: An open source language model specialized
  in evaluating other language models. In Proceedings of EMNLP 2024, pages 4334–4353, 2024b. URL
  https://aclanthology.org/2024.emnlp-main.248/.

Yubin Kim, Xuhai Xu, Daniel McDuff, Cynthia Breazeal, and Hae Won Park. Health-llm: Large language
  models for health prediction via wearable sensor data. In Proceedings of the Conference on Health, Inference,
  and Learning (CHIL), volume 248 of PMLR, pages 522–539, 2024c. URL https://proceedings.mlr.
  press/v248/kim24b.html.

James Kirkpatrick, Razvan Pascanu, Neil Rabinowitz, Joel Veness, Guillaume Desjardins, Andrei A. Rusu,
  Kieran Milan, John Quan, Tiago Ramalho, Agnieszka Grabska-Barwinska, Demis Hassabis, Claudia Clopath,
  Dharshan Kumaran, and Raia Hadsell. Overcoming catastrophic forgetting in neural networks. Proceedings
  of the National Academy of Sciences, 114(13):3521–3526, 2017.

Nathan Lambert, Jacob Morrison, Valentina Pyatkin, Shengyi Huang, Hamish Ivison, Faeze Brahman, Lester
  James V. Miranda, Alisa Liu, Nouha Dziri, Shane Lyu, Yuling Gu, Saumya Malik, Victoria Graf, Jena D.
  Hwang, Jiangjiang Yang, Ronan Le Bras, Oyvind Tafjord, Chris Wilhelm, Luca Soldaini, Noah A. Smith,
  Yizhong Wang, Pradeep Dasigi, and Hannaneh Hajishirzi. Tulu 3: Pushing frontiers in open language model
  post-training. arXiv preprint arXiv:2411.15124, 2024.

Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu, and Chenguang Zhu. G-eval: Nlg evaluation
  using gpt-4 with better human alignment. In Proceedings of EMNLP 2023, pages 2511–2522, 2023. URL
  https://aclanthology.org/2023.emnlp-main.153/.

David Lopez-Paz, Léon Bottou, Bernhard Schölkopf, and Vladimir Vapnik. Unifying distillation and privileged
  information. In International Conference on Learning Representations, 2016.

Yun Luo, Zhen Yang, Fandong Meng, Yafu Li, Jie Zhou, and Yue Zhang. An empirical study of catastrophic
  forgetting in large language models during continual fine-tuning. arXiv preprint arXiv:2308.08747, 2023.
Quinn McNemar. Note on the sampling error of the difference between correlated proportions or percentages.
  Psychometrika, 12(2):153–157, 1947.

Mike A. Merrill, Akshay Paruchuri, Naghmeh Rezaei, Geza Kovacs, Javier Perez, Yun Liu, et al. Transform-
  ing wearable data into personal health insights using large language model agents. Nature Communica-
  tions, 17:1143, 2026. doi: 10.1038/s41467-025-67922-y. URL https://www.nature.com/articles/
  s41467-025-67922-y.
Arjun Panickssery, Samuel R. Bowman, and Shi Feng. LLM evaluators recognize and favor their own genera-
  tions. In Advances in Neural Information Processing Systems, volume 37, 2024.

Shishir G. Patil, Huanzhi Mao, Fanjia Yan, Charlie Cheng-Jie Ji, Vishnu Suresh, Ion Stoica, and Joseph E.
  Gonzalez. The Berkeley function calling leaderboard (BFCL): From tool use to agentic evaluation of large
  language models. In International Conference on Machine Learning, 2025.


                                                      24

Valentina Pyatkin, Saumya Malik, Victoria Graf, Hamish Ivison, Shengyi Huang, Pradeep Dasigi, Nathan Lam-
  bert, and Hannaneh Hajishirzi. Generalizing verifiable instruction following. In Advances in Neural Infor-
  mation Processing Systems, Datasets and Benchmarks Track, 2025.

Yulei Qin, Gang Li, Zongyi Li, Zihan Xu, Yuchen Shi, Zhekai Lin, Xiao Cui, Ke Li, and Xing Sun. Incentivizing
  reasoning for advanced instruction-following of large language models. In Advances in Neural Information
  Processing Systems, 2025.

Qwen Team. Qwen3.8-27b model card. Model card, 2026.
Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, and Chelsea Finn.
  Direct preference optimization: Your language model is secretly a reward model. In Advances in Neural
  Information Processing Systems, 2023. URL https://openreview.net/forum?id=53HUHMvQLQ.
Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang,
  Y. K. Li, Y. Wu, and Daya Guo. DeepSeekMath: Pushing the limits of mathematical reasoning in open
  language models. arXiv preprint arXiv:2402.03300, 2024.

Hanul Shin, Jung Kwon Lee, Jaehong Kim, and Jiwon Kim. Continual learning with deep generative replay. In
  Advances in Neural Information Processing Systems, volume 30, pages 2990–2999, 2017.

Charlie Snell, Dan Klein, and Ruiqi Zhong. Learning by distilling context. arXiv preprint arXiv:2209.15189,
  2022.
Vladimir Vapnik and Akshay Vashist. A new learning paradigm: Learning using privileged information. Neural
  Networks, 22(5–6):544–557, 2009.

Haotian Xia, Zhengbang Yang, Yuqing Wang, Rhys Tracy, Yun Zhao, Dongdong Huang, Zezhi Chen, Yan
  Zhu, Yuan-fang Wang, and Weining Shen. Sportqa: A benchmark for sports understanding in large
  language models. In Proceedings of the 2024 Conference of the North American Chapter of the Asso-
  ciation for Computational Linguistics: Human Language Technologies, pages 5061–5081, 2024. doi:
  10.18653/v1/2024.naacl-long.283. URL https://aclanthology.org/2024.naacl-long.283/.

Shunyu Yao, Noah Shinn, Pedram Razavi, and Karthik Narasimhan. τ -bench: A benchmark for tool-agent-user
  interaction in real-world domains. arXiv preprint arXiv:2406.12045, 2024.
Ping Yu, Jing Xu, Jason Weston, and Ilia Kulikov.      Distilling System 2 into System 1.     arXiv preprint
   arXiv:2407.06023, 2024.

Siyan Zhao, Zhihui Xie, Mengchen Liu, Jing Huang, Guan Pang, Feiyu Chen, and Aditya Grover. Self-distilled
   reasoner: On-policy self-distillation for large language models. In International Conference on Machine
   Learning, 2026.

Jeffrey Zhou, Tianjian Lu, Swaroop Mishra, Siddhartha Brahma, Sujoy Basu, Yi Luan, Denny Zhou, and Le Hou.
   Instruction-following evaluation for large language models. arXiv preprint arXiv:2311.07911, 2023.


Appendix A. Author List and Acknowledgment
A.1 Author List

Authors are listed in order of contribution; Long He, Yu Tang, and Xiaosen Jiang contributed equally.
∗
  denotes the corresponding author.

Yunhan Deng, Suli Fan, Long He, Yu Tang, Xiaosen Jiang, Bowen Wu∗

A.2 Acknowledgment

We thank the sports science, product, and engineering teams at Keep for their support and advice
throughout the development of Keepace.ai 1.5.




                                                     25

Appendix B. Representative Course-Generation Cases
The four cases of Table 14 are requests from Course-Gen-Hard, both models on the full prompt, on
which the first draft of Keepace.ai 1.5 passed QC and the first draft of Keepace.ai 1.0 failed the check
named in the case. Only the differing fragment is shown.

                 Table 14: Representative first drafts on four Course-Gen-Hard requests.

 Case and request             Keepace.ai 1.0 (fails QC)                       Keepace.ai 1.5 (passes QC)
 B.1 Stretch coverage.        Stretch block:                  ×2,                              ×2,                     ,
 Glutes and legs, K3, 15              ×2 (hamstring and quadriceps                           ×2 (adds a standing glute
 minutes, resistance band;    stretches). The gluteus maximus, a main         stretch). All three muscle groups covered,
 the main block trains the    target muscle, is not stretched                 all standing
 quadriceps, hamstrings,
 and gluteus maximus
 B.2 Body-position            Triceps segment:               (standing)                          (bent over) →
 continuity. Arms with        →                (bent over) →                      (standing) →
 emphasis on biceps, K4,              (lying). Body position switches         (bent over). Triceps trained without going
 35 minutes, dumbbells;       back and forth                                  to the floor
 warm-up, biceps work,
 and stretch are all
 standing
 B.3 Rest intervals.          Main block:              10 reps × 2 sets,                 16 reps × 2 sets, rest 40 s;
 Chest, K1, 10 minutes,       rest 5 s;          10 reps × 2 sets, rest 30         18 reps × 2 sets, rest 40 s. No
 resistance band; at entry    s. One exercise split into two rows with 5 s    repeated row, every rest interval suﬀicient
 level a bilateral exercise   of rest between them
 must be followed by at
 least 20 seconds of rest
 B.4 Output discipline.       Appends an explanatory note that mentions       Outputs only the course in the fixed row
 Bodyweight endurance,             (squat); extraction adds it as a final     format; the main block ends with
 glutes, K2, 15 minutes,      main-block exercise:          (standing) →
 no equipment; the draft                   (kneeling) →         (standing).
 is later extracted into a    Too many large position changes
 structured course




Appendix C. Pilot Study: Shortening the Prompt of Keepace.ai 1.0
Before Keepace.ai 1.5 was trained, we ran a pilot study of shortening the prompt of Keepace.ai 1.0,
in the course-generation agent, in August and September 2026. It established that the privileged-
information self-distillation of Section 5.3 can move the guidelines of a production prompt into the
model, and it exposed two properties that shaped Stage 4b of Keepace.ai 1.5: an intermediate prompt
showed no benefit, and training on short prompts alone specialized the model to them. The pilot
model is not Keepace.ai 1.5. It is built on Keepace.ai 1.0 and Qwen3.5-27B and trained on course-
pipeline rows only, and none of the numbers in this appendix describe Keepace.ai 1.5.

C.1 Setup. The pilot used three prompts: the full prompt L0 and the short prompt L2 of Table 2, and
an intermediate prompt L1 that keeps the task statement, hard constraints, output format, and pairing
guidelines in the drafting prompts and the output method, five structural constraints, and eight hard
constraints and prohibitions in the title prompt (about 8,000 characters over the three calls). Training
started from Keepace.ai 1.0 and used Equation 3 in two stages on the same rows: student prompts
rendered at L1 for one epoch, the adapter merged, then student prompts rendered at L2 for three
epochs. In both stages the teacher read the full L0 system prompt, the same user message, and a QC-
passed reference draft. The evaluated checkpoint was trained on 507 course-pipeline rows (main 167,
aux 163, title 177, from 182 distinct requests), with no handbook-QA rows, no anchor rows, and
no L0 student prompts. The configuration was fully on-policy with β = 0.5, sampling temperature
0.7, LoRA rank 64 and α = 128, a learning rate of 1 × 10−4 , an effective batch size of 32, and a
maximum sequence length of 16,384 tokens.
All arms ran the same 140 requests, 20 for each of the seven course categories (requests in scarce
categories are repeated, giving 107 distinct requests), through the production agent with the same


                                                             26

QC judge and up to five repair rounds. Only the orchestration model and the prompt changed. Each
arm was run once.

Table 15: Pilot study: the three prompts in the production agent (140 requests per arm; %). “Draft
pass” columns are first-draft pass rates of the three calls. “Title fallback” is the share of requests that
triggered the L0 fallback prompt for the title.

                                                                               Draft pass           Title
  Model and prompt                            First pass   Final pass   main     aux      title    fallback
  Keepace.ai 1.0 at L0 (production setting)      53.6        82.1       64.3     75.7       90.0     3.6
  Keepace.ai 1.0 at L1                           38.6        82.1       56.4     64.3       77.9    12.9
  Keepace.ai 1.0 at L2                            8.6        75.0       47.9     66.4       18.6    41.4
  After the L1 stage, at L0                      44.3        85.7       54.3     61.4       84.3     7.9
  After the L1 stage, at L1                      39.3        88.6       61.9     64.7       85.6    10.8
  Pilot model at L0                              21.4        90.7       33.3     31.9       81.9     8.0
  Pilot model at L2                              54.3        90.7       66.4     71.4       85.0     5.7



Table 16: Pilot study: paired comparisons of first-pass rate. “Gained / lost” counts requests that pass
only in the second arm / only in the first. p is the two-sided exact McNemar test.

 Question                           Comparison                          Change     Gained / lost       p
 Did training at L2 internalize     Keepace.ai 1.0 at L2 → pilot        +45.7           66 / 2      < 10−4
 the guidelines?                    model at L2
 Can the short prompt replace       Keepace.ai 1.0 at L0 → pilot         +0.7           29 / 28       1.00
 the full one?                      model at L2
 What does the short prompt         Keepace.ai 1.0 at L0 →              −45.0           4 / 67      < 10−4
 cost without training?             Keepace.ai 1.0 at L2
 Did the L1 stage internalize the   Keepace.ai 1.0 at L1 → after the     +0.7           24 / 23       1.00
 guidelines?                        L1 stage, at L1
 What changes from the L1 stage     After the L1 stage, at L1 → pilot   +15.1           38 / 17      0.007
 to the L2 stage?                   model at L2
 What happens when the full         Pilot model at L2 → pilot model     −31.9           9 / 53      < 10−4
 prompt is restored?                at L0




                                                    27

                  Keepace.ai 1.0, untrained          Pilot model after the L1 stage          Pilot model trained at L2

         First-pass rate (%)                                             Final pass rate after repair (%)
                                                                    95
    60                                             54.3
           53.6
                                                                             90.7                                        90.7
    50     44.3                                                     90                                  88.6

                                       39.3                                  85.7
    40
                                                                    85
                                       38.6                                  82.1                       82.1
    30
           21.4                                                     80
    20
                                                                                                                         75.0
                                                    8.6             75
    10

     0                                                              70
           L0                           L1          L2                       L0                          L1               L2
          15.8k                        8.0k        4.3k                     15.8k                       8.0k             4.3k
             System prompt and its length (characters)                        System prompt and its length (characters)

Figure 6: Pilot study: prompt length against generation quality. Each line is one model evaluated
with the prompts shown. The dashed line marks a model that was not evaluated with the intermediate
prompt. Without training, shortening the prompt lowers the first-pass rate sharply; the model trained
at L2 recovers it at L2 and loses it at L0. Final pass rates after repair hide most of these differences.


C.2 The method works with the short prompt. The pilot model at L2 passes QC on the first draft
for 54.3% of requests, against 53.6% for Keepace.ai 1.0 with the full prompt (Table 15). The two
rates are indistinguishable (29 requests gained and 28 lost, p = 1.00; Table 16). This is a property
of the trained model: given the L2 prompt without training, Keepace.ai 1.0 passes 8.6% of requests
on the first draft, and with the same prompt the pilot model is 45.7 points higher, with 66 requests
gained and 2 lost. The largest recovery is in the title call. L2 deletes the list of banned title words,
and Keepace.ai 1.0’s title pass rate falls from 90.0% at L0 to 18.6% at L2, with 92 of 140 titles failing
on a banned word; the pilot model passes 85.0% of titles at L2. The drafting calls return to roughly
the level of Keepace.ai 1.0 at L0. A rerun of both L2 arms one week later, after the guidelines of
the pipeline had been revised, reproduced the advantage on the same prompt (40.0% against 10.7%,
p < 10−4 ). The parity with the full prompt rests on a single run.

C.3 An intermediate prompt adds nothing measurable. After the L1 stage, the model at L1 is
0.7 points above Keepace.ai 1.0 at L1 (24 gained, 23 lost). This case also shows why the first-pass
rate must be the metric. Judged by final pass rate, the L1 stage looks like a gain of about 7 points
over Keepace.ai 1.0 at L1 and shortening the prompt to L1 looks free (82.1% at both L0 and L1);
judged by first-pass rate, training gained nothing and the shorter prompt cost 15 points (p = 0.005).
The repair loop had absorbed the difference. With no evidence that the intermediate prompt helps,
Stage 4b of Keepace.ai 1.5 leaves it out.

C.4 Training on short prompts alone specializes the model. Moving the pilot model from L2
back to L0 lowers its first-pass rate by 31.9 points, to 21.4%, far below Keepace.ai 1.0 at L0. The
collapse is in the auxiliary blocks (31.9% draft pass), with two failure families that are almost absent
elsewhere: wrong exercise types in the stretch block and repeated exercises. The final pass rate is
unchanged at 90.7%, so repair recovers these drafts. This is the reason Stage 4b of Keepace.ai 1.5
renders one third of its pipeline rows at L0. The result also shows that the pilot model did not simply
become better at course generation: at L0 it is about 32 points worse than its starting point.

C.5 Limits of the pilot. Of the 107 distinct evaluation requests, 104 also occur among the 182
requests behind the training data. The agent regenerates the outline, requirements, and candidate
exercises on every run, so the model does not see the same user message twice, but the pilot measures
internalization on a request distribution the model has seen. The title fallback prompt always uses
L0, which contaminates the title dimension of final pass rates, most strongly for Keepace.ai 1.0 at L2
(41% of requests). Two categories (HIIT and calm aerobic) contribute only seven or eight distinct


                                                             28

requests each, so single cells of Table 17 should not be read on their own. There was no control
trained on the same rows at L0. The pilot model’s instruction following and general capability were
not evaluated.
Figure 6 plots the arms against prompt length, and Tables 17 and 18 give the per-category results and
the leading failure families.

          Table 17: Pilot study: first-pass counts by category (out of 20 requests per cell).

                                              Keepace.ai 1.0    After L1 stage    Pilot model
               Category                       L0    L1     L2   L0       L1       L0      L2
               Calm aerobic                   17    14     0    13       17       11      16
               Bodyweight endurance           19    11     7    11       12        5      15
               HIIT                           11     2     0    14        8        6      13
               Bodyweight strength            11     7     2    10        5        1      11
               Equipment-based functional     10    10     2    5         8        3       7
               Mixed aerobic                   4     5     1    6         2        3       9
               Traditional gym                 3     5     0    3         3        1       5
               Total (of 140)                 75    54     12   62       55       30      76



Table 18: Pilot study: leading failure families at the first draft (number of requests in which each
family occurs).

 Arm                      Most frequent failure families
 Keepace.ai 1.0 at L0     Consecutive high-impact exercises 18; stretch coverage 10; equipment blocking
                          (hard constraint) 9
 Keepace.ai 1.0 at L2     Banned title words 92; description 29; consecutive high-impact exercises 18;
                          equipment blocking 11
 After L1 stage, at L1    Consecutive high-impact exercises 14; stretch exercise type (hard constraint) 11;
                          description 7
 Pilot model at L0        Stretch exercise type 43; repeated exercise (hard constraint) 36; exercise type
                          within segment 15
 Pilot model at L2        Consecutive high-impact exercises 13; equipment blocking 7; stretch exercise
                          type 6




Appendix D. Training Configuration and Additional Details
All stages train and evaluate in the non-thinking chat template that production serves; training uses
ms-swift on eight A100 GPUs. Table 19 lists the training data of each stage and Table 20 its config-
uration.
After every LoRA stage the adapter is merged into the weights before the next stage begins. The
maximum sequence length of Stage 4b is 16,384 tokens because the teacher prompt of a pipeline
row places the reference draft last; with a shorter limit, right-truncation would silently remove the
reference and leave a teacher that merely has the guidelines. Checkpoints within a stage were chosen
using the offline benchmarks of Section 2.3 (see Section 9).

D.1 Decontamination of instruction-following data. All instruction-following data of Stages 1
and 2 is deduplicated against the diagnostic set, IFEval, and the IFBench test set by identifier and by
n-gram overlap (13 word-grams for English, 20 character-grams for Chinese). Constraint phrasings
are shared templates across training and test sets, so n-grams that occur in more than five candidates
are treated as templates and ignored; comparing whole prompts would wrongly remove 78% of one
source.

D.2 Where thinking helps on the diagnostic set. For English prompts, thinking improves
sentence-count constraints by 42 points, word-count constraints by 38, word-position constraints


                                                     29

Table 19: Training data by stage. “Replay / anchor” is the share of each set whose only job is to hold
earlier abilities in place.

 Stage                        Size               Composition                                        Replay /
                                                                                                    anchor
 1. Self-distillation         14,378             6,452 instruction-following answers distilled      50.8%
 SFT                          examples           from the thinking mode; 7,301 general
                                                 answers self-sampled in non-thinking mode;
                                                 625 thinking-format examples
 2. GRPO                      5,573              Verifiable multi-constraint prompts kept after     —
                              prompts            diﬀiculty filtering
 3. Core-capability           4,010 pairs        3,105 core-capability pairs that pass the          16.2%
 DPO+                                            compliance check; 650 on-policy
                                                 instruction-following pairs; 204 rewrite pairs;
                                                 51 system-constraint pairs
 4a. Handbook-QA              4,293 pairs        1,431 handbook-QA pairs; 2,862 pairs               66.7%
 DPO+                                            replayed from Stage 3
 4b. OPSD with                3,561 rows         1,431 handbook-QA rows; 970 pipeline rows          32.6%
 privileged                                      with a full or short student prompt; 1,160
 information                                     anchor rows from seven other task families

Table 20: Training configuration. All LoRA stages use rank 64 and α = 128 on all linear layers with
the vision tower frozen. Batch size is the global effective batch.

 Stage          Starts from          Objective              Tuning     Learning rate     Schedule
 1. SFT         Qwen3.8-27B          LSFT                   LoRA       1 × 10−4 ,        2 epochs (442 steps), batch
                                                                       cosine            64, max length 4,096
 2. GRPO        Stage 1              GRPO, KL               LoRA       2 × 10−5 ,        100 steps of 16 × 8 samples,
                                     coeﬀicient 0.01,                  constant          T = 1.0, up to 2,048 new
                                     clip 0.2                                            tokens
 3. Core-       Stage 2              DPO (β 0.1)            Full       1 × 10−6 to       8 epochs (1,000 steps), batch
 capability                          + 0.7 LSFT                        5 × 10−7 ,        32, max length 5,120, weight
 DPO+                                                                  cosine, 5%        decay 0.1
                                                                       warm-up
 4a.            Stage 3              Same as Stage 3        Full       Same as Stage 3   1 epoch (135 steps) of a
 Handbook-                                                                               2-epoch schedule, batch 32
 QA DPO+
 4b. OPSD       Stage 4a             LOPSD , β 0.5, fully   LoRA       1 × 10−4 ,        2 epochs (298 steps) of a
                                     on-policy                         cosine            3-epoch schedule, batch 24,
                                                                                         T = 0.7, max length 16,384,
                                                                                         up to 2,048 new tokens



by 30, and keyword-frequency constraints by 29. Relative to Qwen3.5-27B, the non-thinking mode
of Qwen3.8-27B regresses mostly in format and structure: highlighted sections, placeholders, JSON
output, paragraph counts, and required endings. Non-thinking answers are also longer (a median of
182 Chinese characters against 146), which is consistent with the failures on length constraints.

D.3 Weight merging. Because all the variants of Table 4 share a starting point, the Stage-2 model
θ2 , their weight deltas can be combined by task arithmetic [Ilharco et al., 2023]. Scaling one delta
trades instruction following for core-capability score almost linearly: θ2 +0.5 ∆SFT gives an IFBench
of 44.33 at a core-capability mean of 87.4, and θ2 + 0.7 ∆SFT gives 39.33 at 90.7. Combining two
scaled deltas of full-parameter variants does better, 43.33 at 92.23, and adding them unscaled breaks
workout-plan generation (38.67 at 85.3). None reaches Stage 3 itself, which has 49.00 at 91.77.
Merging was useful for mapping the trade-off quickly, and it is not part of the released recipe.

Appendix E. Protocol of the Revised-Guideline Test
Each revision contradicts one guideline of the handbook that the released model was trained on
(Table 21). A revision is run on 40 Course-Gen-Hard requests to which the guideline applies, in
the four settings of Table 10, one draft per request and setting: (a) Keepace.ai 1.5 with the short


                                                            30

prompt and no revision; (b) Keepace.ai 1.5 with the short prompt and one sentence stating the revised
guideline, appended to the system prompt of the calls the guideline concerns; (c) Keepace.ai 1.5 with
the full prompt, in which the original guideline is rewritten to the revised one; (d) Keepace.ai 1.0 as
in (c). The outcome is whether the first draft satisfies the revised guideline, checked in code. To see
whether a revision disturbs the rest of the draft, we also run QC with the original check removed and
compare the first-pass rate of (b) with that of (a) on the same requests.

Table 21: The four revisions of the revised-guideline test. Sentences are glossed in English; the
prompts are in Chinese.

 Kind            Guideline in the             Sentence added to the prompt               Check and request selection
                 handbook
 Preference:     Entry level: at least 20 s   “In this course, rest for at least 30      Every bilateral main-block
 threshold       of rest after a bilateral    seconds after every bilateral exercise.”   exercise is followed by 30 s or
                 exercise                                                                more; entry-level requests
 Preference:     The word is allowed in       “The title must not contain the word       Title does not contain the
 lexical         titles                       [ …].”                                     word; requests whose
                                                                                         unrevised title contains it
 Preference:     Number of sets set by        “Use exactly three sets for every          Every main-block exercise has
 dosing          level and exercise type      exercise of the main block.”               three sets; requests at all levels
 Principle:      Keep body positions          “Alternate standing and floor exercises    No two consecutive
 arrangement     continuous; avoid            throughout the main block.”                main-block exercises share a
                 switching between                                                       position class; requests whose
                 standing and the floor                                                  candidates include both classes




                                                         31

