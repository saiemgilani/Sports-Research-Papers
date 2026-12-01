<!-- source: library/preprints/arXiv/2026/2026 - BasketTactics Benchmarking Possession-Level Tactical Reasoning in Basketball - Jing et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.40744 -->
<!-- authors: Ya Jing, Yangdong Gao, Yuyang Wu, Yuancheng Sun, Shuochen Zhang, Shikun Feng, Lei Zheng, Guole Zhu, Jiacheng Yan, Delong Zhao, Yunhao Zhao, Yiheng Zhu, Lifang Wu, Ming He -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# BasketTactics: Benchmarking Possession-Level Tactical Reasoning in Basketball

                                         BasketTactics: Benchmarking Possession-Level Tactical Reasoning in Basketball

                                                      Ya Jing1,* , Yangdong Gao1,* , Yuyang Wu1,* , Yuancheng Sun2 , Shuochen Zhang3,4
                                                           Shikun Feng4,7 , Lei Zheng5 , Guole Zhu5 , Jiacheng Yan6 , Delong Zhao1
                                                                    Yunhao Zhao1 , Yiheng Zhu4,7,† , Lifang Wu1,† , Ming He1
                                                                                   1
                                                                                    Beijing University of Technology
                                                                              2
                                                                               Beijing Academy of Artificial Intelligence
arXiv:2611.40744v1 [cs.CV] 30 Nov 2026




                                                                           3
                                                                             Tianjin University 4 Zhongguancun Academy
                                                               5
                                                                 Beijing Sport University 6 North China University of Technology
                                                                         7
                                                                           Zhongguancun Institute of Artificial Intelligence


                                                                 Abstract                                    1. Introduction

                                         Understanding basketball tactics requires reasoning about           Recent advances in multimodal large language models
                                         how coordinated actions and defensive responses shape a             (MLLMs) have enabled models to describe and explain
                                         possession. Such reasoning also requires assessing tacti-           video content in response to natural-language queries [3, 33,
                                         cal execution separately from scoring outcomes, since a fa-         35]. In team sports, an important question is whether these
                                         vorable opportunity may end in a miss while a disrupted             models can explain how interactions among players shape
                                         play may still score. However, existing sports benchmarks           the development of a play. Such understanding could sup-
                                         provide limited assessment of these requirements and rarely         port coaching and game review by helping interpret player
                                         pair anticipation with retrospective analysis of the same           coordination, assess defensive responses, and identify op-
                                         possession. We introduce BasketTactics, a benchmark com-            portunities for tactical adjustment. Basketball provides a
                                         prising 1,968 basketball possessions and 39,954 question-           concrete setting for studying tactical reasoning because the
                                         answer pairs. Given video prefixes ending at task-specific          significance of a pass, screen, or off-ball movement de-
                                         observation cutoffs, models predict actions, tactics, and           pends on the positions, movements, and responses of multi-
                                         possession outcomes, identify participating players, and            ple players. These interactions unfold over a possession, as
                                         justify predictions using only observed evidence. Using             an initial setup develops through successive actions and ad-
                                         complete videos of the same possessions, models recon-              justments [6]. A complete offensive possession is therefore
                                         struct offensive and defensive execution, assess tactical ob-       a natural unit for evaluating tactical reasoning, as it cap-
                                         jective attainment separately from scoring outcomes, and            tures how individual actions and defensive responses create
                                         provide diagnoses and adjustment recommendations. Eval-             or limit scoring opportunities.
                                         uation of ten zero-shot multimodal large language models                Existing benchmarks already assess several capabilities
                                         and one fine-tuned variant reveals difficulties in anticipat-       relevant to this goal, including temporal reasoning, causal
                                         ing possession development and reconstructing offensive             reasoning [31], and the visual grounding of answers [32].
                                         and defensive execution. Error analysis identifies incom-           Sports-specific evaluations further examine professional ac-
                                         plete evidence in predictive explanations and visual percep-        tion understanding [14], rule application [29], and tacti-
                                         tion errors in retrospective reviews. BasketTactics advances        cal explanations [30]. Comprehensive sports benchmarks
                                         evaluation of tactical reasoning by connecting anticipation         also evaluate capability integration [22], with Basketball-
                                         with execution analysis beyond the final score.                     Bench [13] examining how event understanding is linked
                                                                                                             to player identification in possession-level clips. For tacti-
                                                                                                             cal analysis, TRACE [17] links tactical answers to tempo-
                                                                                                             rally ordered sequences of supporting strokes in tennis, and
                                             * Equal contribution. † Corresponding author.
                                                                                                             SportD [5] evaluates strategic action selection in soccer us-
                                         Ya Jing (jingya004@126.com), Yangdong Gao
                                         (gyd2389@163.com), Yuyang Wu (yuyang_wu2003@163.com),
                                                                                                             ing estimated action values. However, evaluations that pair
                                         Yiheng Zhu (zhuyiheng@zgci.ac.cn), Lifang Wu                        anticipation with retrospective analysis of the same basket-
                                         (lfwu@bjut.edu.cn).                                                 ball possession and assess tactical objective attainment sep-


                                                                                                         1
arately from scoring outcomes remain limited.                         formation, we supplement videos with chronological action
    Evaluating possession-level tactical reasoning requires           records, restricted to the observation cutoff for prediction.
clear observation boundaries and explicit criteria for judg-          These records improve initial prediction accuracy and ret-
ing execution. For prediction, task-specific observation cut-         rospective review scores across all evaluated configurations.
offs must occur before the queried events or results become           These findings demonstrate the diagnostic value of Basket-
observable. The subsequent continuation determines the                Tactics in revealing limitations in evidence use and execu-
reference answers, but supporting explanations must rely              tion reconstruction and assessing how additional factual in-
exclusively on the observed video prefix, including visi-             formation affects tactical reasoning performance.
ble positions, movements, and interactions. In retrospective              Our contributions are summarized as follows:
analysis, the full possession is available, but the final score       • We introduce BasketTactics, a possession-level basketball
alone does not establish whether tactical objectives were                benchmark pairing prediction and retrospective analysis
achieved. A screen may create an open shot that misses,                  of each possession to evaluate how models anticipate pos-
whereas a defensive rotation may force a contested attempt               session development and interpret tactical execution.
that nevertheless scores. Tactical review must therefore ex-          • We develop an evaluation framework linking predicted
amine how the preceding sequence of offensive and defen-                 events to their results, participants, and supporting vi-
sive interactions created or restricted opportunities, assess-           sual evidence, while distinguishing tactical objective at-
ing objective attainment separately from the final score.                tainment from scoring outcomes in retrospective reviews.
    We introduce BasketTactics, a benchmark that pairs pre-           • We evaluate a broad range of open-source and proprietary
dictive and retrospective tasks on the same basketball pos-              MLLMs, with error analysis and factual-context experi-
sessions, as illustrated in Figure 1. Built on possession-               ments revealing limitations in evidence use and execution
level videos from PL-NBA [34], it comprises 1,968 pos-                   reconstruction and assessing how additional action infor-
sessions and 39,954 question-answer pairs organized into                 mation supports prediction and retrospective analysis.
six task groups covering 21 question types. Action, tac-
tic, and outcome prediction evaluate how models antici-               2. Related Work
pate possession development from video prefixes ending at
                                                                      2.1. General Video Understanding Benchmarks
task-specific observation cutoffs. Each group connects the
predicted event and its result to participating players and           Video understanding benchmarks assess complementary as-
supporting explanations, extending evaluation beyond the              pects of perception, reasoning, and prediction. Broad eval-
correctness of the anticipated event alone. Bounding boxes            uations include temporal skills in MVBench [15] and di-
and frame-specific IDs for visible offensive players provide          verse domains and durations in Video-MME [7]. Tar-
explicit visual references for these event-participant asso-          geted benchmarks examine temporal and causal reasoning
ciations. The same possessions also support offensive re-             in NExT-QA [32], compositional spatiotemporal reasoning
view, defensive review, and outcome analysis using com-               in AGQA [10], and answer grounding in NExT-GQA [32].
plete videos. These tasks examine how models reconstruct              STAR [28] includes prediction and feasibility questions
tactical execution through player movements, coordination,            grounded in observed situations, while Ego4D [9] evalu-
and defensive adjustments, with tactical objective attain-            ates future actions and interactions from egocentric video.
ment and scoring opportunity quality assessed separately              BasketTactics studies these capabilities in coordinated bas-
from the scoring outcome. Outcome analysis extends the                ketball play, where interpreting an action depends on the
review to diagnoses and recommendations, requiring mod-               movements and responses of multiple players.
els to identify observable contributing factors and explain
the potential benefits and risks of proposed adjustments.             2.2. Sports Understanding Benchmarks
Together, these tasks support evaluation of both anticipa-            Sports benchmarks connect visual observations with do-
tion and retrospective understanding within a shared pos-             main knowledge about actions, rules, and game context.
session context, examining whether models can identify the            Sports-QA [14] examines relationships among professional
relevant players, explain their interactions, and assess what         actions, while SPORTU [29] and SportR [30] extend eval-
those interactions achieve.                                           uation to rule application and tactical interpretation. Un-
    We evaluate ten zero-shot MLLMs and one fine-tuned                derstanding extended play also requires integrating evi-
variant on BasketTactics. Models struggle to jointly pre-             dence across time and connecting different perceptual tasks.
dict events, their results, and participating players, and to         SportsTime [4] addresses temporal integration with step-
reconstruct offensive and defensive execution. Error anal-            wise evidence annotations, while SoccerBench [22] and
ysis identifies incomplete supporting evidence in predictive          BasketballBench [13] combine multiple tasks and modal-
explanations and dominant visual perception errors in sam-            ities. BasketballBench specifically links event recognition
pled retrospective reviews. To probe the role of factual in-          and localization to player identification in possession-level

                                                                  2
                                                                                                      Predictive QA            Example: Tactic Prediction                                   Input Video: 0–5.833 s
                                                                                                                          P5
                                      Player
                                                           O
                                    Grounding           Ta ffen                                        P3                       P1
                       Action
                                    & Identifi-       Po ctic sive
                                      cation            sse al       T
                       Result                               ssi Exe acti                                             P2
                                                               on    c c
                                                                  Ou utio s                                 P4
                                                                    tco n
             Action                                   Of               me                             0s
                                       n                ef
                                   t io n
              Type                                                                                                        5.833 s                                                Q3 + Q6
                                Ac ictio             Re nsiv                                          Q1 + Q4                               Q2 + Q5
                                                       vie e                                          Question: Which play is the           Question: What opportunity is        Question: Who is most likely to
                                  e d                     w                                           offense most likely to run next?      this play most likely to create?     receive the pass after the pick-
     Player                     Pr                                                                                                                                               and-roll?
   Grounding                                                                                          Answer: C. High pick-and-roll         Answer: D. The roller receives
   & Identifi-                                                                                        with a pass to the roller.            inside to attack or pass.            Answer: P2: Jonas Valančiūnas




                                                                               Possession Outcome
                                                                                Tactical Execution
     cation




                                                                                 Defensive Tactics
                                                                                                      Evidence: The big man is set to       Evidence: The defense must           Evidence: Valančiūnas is set to
                 Prediction




                                                                                                      screen on the ball handler’s          cover both the ball handler and      screen beside the ball handler




                                                                   Defensive
                                                                    Review
                   Tactic




  Tactical                                                                                            inside shoulder…                      screener, leaving a roll lane…       and can roll into the paint…
   Result
                                                                                                      Retrospective QA                                                                     Input the complete video


    Tactical
     Type                                                       sis
                                Ou                           aly
                              Pr tco m                   e An nts
           Player               ed                      m t me
                                   ict e            tco    s
         Grounding                    io n        Ou Adju
         & Identifi-                                &                sis                              0s                                                                                                        End
                                                                  aly nts
           cation Poin                                           An m e                                                                     Defensive Review                     Outcome Analysis & Adjustments
                   Posse &
                          ts                                  me ust ks                               Offensive Review
                          ssio                           utco l Adj Ris                               Question: Which offensive             Question: How did the defense        Question: What should the
                    S ta tu n         End-of-          O ica        s&
                           s                               t    fit                                   tactics created the shot, and         respond, and which actions           defense adjust, and what
                                     Possession        Tac ene                                        how did the possession end?           determined the outcome?              benefits and risks could follow?
                                                            B
                                       Event                                                          Answer: Perimeter passing, high       Answer: Perimeter matchups,          Answer: Assign the roller and
                                                                                                      pick-and-roll, interior passing       trapping tendency at the screen,     cutter earlier. This protects the
                                                                                                      and cutting. Zion cuts baseline       paint collapse. The baseline cut     rim but risks leaving the
                                                                                                      for a dunk...                         went untracked...                    perimeter open...

       Evaluated Models Families                                                                     Evaluation Protocol                                                       Evaluation Performance
                                                                    Q1-Q3                       Accuracy      Explanations & Reviews Two LLM Judges                                Visual Perception Error
          ChatGPT                    InternVL
                                                            Each Prediction Group (Action, Tactic, or Outcome)
          Gemini                     Video-R2                What Will Happen?       What Will the Result Be?                            Which Players?                  Missing                          Visual
                                                                                                                                                                           Key                           Hallucin-
                                                              Q1 · Multiple Choice                   Q2 · Multiple Choice               Q3 · IDs & Names               Information                        ation
          Claude                     GLM                           If correct                               If correct                       If ID sets match
                                                               Q4 · Explain Why                        Q5 · Explain Why                  Q6 · Explain Why
          Qwen                       VideoLLaMA                                                                                                                                Reasoning         Task & Domain
                                                             An incorrect option or ID mismatch ends the group.                                                                  Error         Understanding Error



Figure 1. Overview of BasketTactics, including its task taxonomy, representative QA pairs, and evaluation protocol. The benchmark
pairs action, tactic, and outcome prediction from video prefixes with full-possession retrospective analysis, assessing tactical objective
attainment separately from realized scoring outcomes.


clips. SPRINT [20] further considers future hazards and                                                              ment and realized scoring, examining offensive-defensive
their causes. BasketTactics organizes prediction and ret-                                                            execution across complete possessions to support diagnosis
rospective analysis around the same basketball possession,                                                           and adjustment recommendations.
connecting anticipated events and their participants with the
subsequent development of play.                                                                                      3. BasketTactics Benchmark
2.3. Tactical Analysis and Decision-Making                                                                           BasketTactics comprises 21 question types across six task
Tactical analysis studies how player interactions shape op-                                                          groups, as summarized in Figure 1. Action, tactic, and out-
portunities and inform decisions. Structured approaches                                                              come prediction each comprise six question types, while of-
support corner-kick prediction and positional adjustments                                                            fensive review, defensive review, and outcome analysis and
in TacticAI [26], style imitation in TacSIm [27], and trajec-                                                        adjustments each comprise one open-ended question type.
tory forecasting and conditional simulation in GenTac [23].
                                                                                                                     3.1. Task Formulation
Video-language evaluations link tactical answers to stroke
evidence in TRACE [17], and assess action choices using                                                              BasketTactics evaluates prediction and retrospective anal-
estimated strategic values in SportD [5]. These directions                                                           ysis at the possession level. Predictive tasks use a video
address tactical evidence and decision quality. In particu-                                                          prefix ending at a task-specific observation cutoff, together
lar, SportD [5] distinguishes action success probability from                                                        with the cutoff frame annotated with player bounding boxes
strategic value, showing that a higher success probability                                                           and frame-specific IDs. Retrospective tasks use the full
does not necessarily imply greater value. BasketTactics em-                                                          episode to analyze offensive and defensive execution and
phasizes the distinction between tactical objective attain-                                                          its relationship to the observed outcome.


                                                                                                                 3
Predictive Tasks. Each prediction group pairs three objec-             assigns bounding boxes and frame-specific IDs to visible
tive questions about a future event, its result, and partic-           offensive players in each cutoff frame, adding player names
ipating players with three corresponding explanation ques-             when they can be reliably identified from the source anno-
tions. Action prediction targets the next action and its result,       tations. Predictive QA generation (S3) constructs predic-
while tactic prediction targets the upcoming offensive tactic          tion questions and their corresponding explanation ques-
and its tactical result. Outcome prediction targets the fin-           tions. Reference answers are determined by subsequent
ishing action or terminal event and the resulting points and           events, while supporting explanations use only evidence
possession status. The event and result questions (Q1-Q2)              available at or before the cutoff. Full-possession QA gen-
are multiple-choice, while the participant question (Q3) re-           eration (S4) produces offensive and defensive reviews and
quires the supplied frame-specific player IDs, with player             outcome analyses, linking recommendations to observed
names requested as auxiliary outputs. Objective reference              execution and describing their potential benefits and risks.
answers are determined by the actual continuation. The ex-             Across both task families, the prompts require consideration
planation questions (Q4-Q6) ask models to justify the cor-             of the remaining shot-clock time when it is readable.
responding objective answers using only evidence available             Question Filtering. We remove player-association ques-
at or before the observation cutoff.                                   tions when the queried action already determines its execu-
Retrospective Tasks. Three open-ended questions exam-                  tor as the current ball handler, such as continuing a drive
ine offensive execution, defensive execution, and their rela-          or holding the ball to survey the court. These questions re-
tionship to the observed outcome. Offensive review iden-               duce to recognizing the observed ball handler and therefore
tifies the offensive tactics and reconstructs their execution          provide limited assessment of predictive player association.
through player movements, coordination, and adjustments.               Human Review. We use human review to correct errors
Defensive review identifies the defensive strategies and ex-           in visual grounding and tactical interpretation introduced
plains how positioning, rotations, and responses constrain             during model-assisted annotation. Our review team com-
the offense. Both reviews characterize the temporal pro-               prises ten basketball enthusiasts with at least five years
gression and spatial organization of play. The outcome                 of experience following the sport and two basketball ex-
analysis and adjustments task identifies observable factors            perts with competitive playing and coaching backgrounds,
contributing to the final outcome and asks what the side un-           respectively. All reviewers receive guideline training and
der review should retain or improve, including the potential           jointly review examples to align their judgments. The en-
benefits and risks of proposed adjustments. Together, these            thusiasts check whether questions and options are clear, an-
tasks distinguish tactical objective attainment and scoring            swers are correct and supported by video evidence, and se-
opportunity quality from the final scoring outcome. This               lected options agree with the answer content. They also ver-
distinction accommodates both possessions that score de-               ify basketball terminology, the alignment of player boxes
spite unsuccessful tactical execution and those that create            with IDs and names, and the completeness and format-
favorable opportunities but fail to score.                             ting of annotations. Errors are corrected in both QA pairs
                                                                       and player annotations. Uncertain cases are discussed af-
3.2. Benchmark Construction                                            ter re-examining the video evidence, with unresolved cases
BasketTactics combines model-assisted annotation, ques-                referred to the two experts for adjudication. The experts
tion filtering, and human review, as illustrated in Figure 2.          assess action identification, tactical interpretation, and the
Source Data and Selection. We build on PL-NBA [34],                    appropriateness of recommendations. Samples that remain
which provides possession-level videos and event anno-                 unreliable after expert review are discarded.
tations covering action categories, temporal boundaries,
                                                                       3.3. Benchmark Statistics
player names, and outcomes. We select clips with identifi-
able prediction targets and verifiable outcomes, and remove            BasketTactics contains 1,968 offensive possessions from
duplicates using source game and possession IDs. Our an-               45 games, with 39,954 QA pairs retained after filtering
notation unit is a possession-based offensive episode that             and review. Predictive tasks account for 34,050 QA pairs
includes offensive rebounds and subsequent attacks within              (85.22%), comprising 10,468 for action prediction, 11,794
the same possession. Episodes typically end when the of-               for tactic prediction, and 11,788 for outcome prediction.
fense scores, loses possession without scoring, or draws a             Retrospective tasks contribute the remaining 5,904 QA
foul. Subsequent free throws are excluded.                             pairs (14.78%), with 1,968 each for offensive review, de-
QA Generation. We generate QA pairs through four                       fensive review, and outcome analysis and adjustments.
stages. Prediction setup (S1) identifies task-specific targets            We partition the dataset by game into training, valida-
and selects observation cutoffs using event timestamps and             tion, and test sets containing 1,377, 197, and 394 pos-
video inspection, ensuring that the queried event or result            sessions, respectively. The corresponding QA counts are
has not yet been revealed. Offensive-player annotation (S2)            27,943, 3,995, and 8,016. All possessions and associated

                                                                   4
  Original Data                                                       Prompt-Guided QA Construction
                                                                        S1: Prediction Setup                         S2: Offensive Player Annotation
                                                                               • Action, tactic and outcome                  • Player bounding boxes
                                                                                  prediction                                 • Frame-specific player IDs
                                                                               • Video cutoff selection                      • Player names

                                                                        S3: Prediction QA Generation                 S4: Full-Possession QA Generation
     Time (s)          Action          Player          Result                  • Prediction questions and                   • Offensive and defensive review
                                                                                  answers                                   • Improvement recommendations
   11.00–11.67     PassBall Draymond Green Success
                                                                               • Supporting-evidence                        • Expected benefits or risks
   11.67–12.33     Dribble       Klay Thompson        Success                                                                          Predictive QA

   12.33–12.83      Layup        Klay Thompson        Fouled
                                                                                                                                     Retrospective QA


 Human Review & Correction                                                                Reviewer Discussion                         Expert Adjudication
                       Question Clarity & Answer Correctness Uncertain                           Unsolved
                       Video-Based Evidence Verification       Cases                              Cases
                       Player Box & Identity Verification
                       Basketball Terminology Accuracy                   Video Evidence Review                                    Validate Tactical Analyses
                       Annotation Completeness & Format Compliance     Discuss Tactical Judgments                                 Assess Recommendations


 Predictive QA                                                                     Retrospective QA
   Action Prediction            Tactic Prediction      Outcome Prediction              Offensive Review          Defensive Review           Outcome Analysis

 Question: What action is the ball handler on the right most                         Question: What plays did the offense run, how did it create a shot,
 likely to take over the next few moments?                                           and how did the possession end?
  A. Shield ball and read off-ball movement     C. Drive baseline toward the rim     Answer: Offensive tactics: perimeter ball movement, wing
                                                                                     facilitation, and a weak-side off-ball screen into a curl cut. Green
  B. Swing the ball to the top of the key       D. Dribble out and reset
                                                                                     holds the ball and waits as Klay Thompson curls around a weak-
  Evidence: The ball handler is holding the ball with both hands in                  side teammate into the paint. Thompson receives Green's pass,
  the right mid-range area, standing slightly side-on to…                            dribbles toward the rim and attempts a layup…


Figure 2. Data construction pipeline of BasketTactics. Model-assisted generation of predictive and retrospective QA pairs is followed by
human review and correction, with unresolved cases referred to experts for adjudication.

Table 1. Sports QA benchmarks comparison. Player ID denotes identification by name or jersey number. Temp., Pred., and Expl.
denote temporal reasoning, prediction, and supporting explanations. Tact. Rev. covers possession- or rally-level tactical analysis, with △
indicating question-specific analysis and O+D denoting separate offensive and defensive reviews. Exec. vs. Score distinguishes tactical
execution from scoring outcomes. Diag. & Adj. denotes diagnosis and adjustment recommendations.

Benchmark                   Sport           #QA      Player ID    Temp.     Causal       Pred.   Tactic ID   Tact. Rev.   Exec. vs. Score    Diag. & Adj.   Expl.
Sports-QA [14]           Multi-sport     94,073          ×          ✓         ✓           ×         ×           ×               ×                 ×            ×
SPORTU [29]              Multi-sport     12,948          ×          ✓         ✓           ×         ✓           ×               ×                 ×            ✓
SportR [30]              Multi-sport     23,915          ×          ✓         ✓           ×         ✓           ×               ×                 ×            ✓
SportsTime [4]           Multi-sport     14,326          ✓          ✓         ✓           ×         ✓           ×               ×                 ✓            ✓
TRACE [17]                Tennis         11,189          ×          ✓         ✓           ×         ✓           △               ×                 ×            ✓
SoccerBench [22]          Soccer          9,500          ✓          ✓         ✓           ×         ×           ×               ×                 ×            ×
BasketballBench [13]     Basketball       7,980          ✓          ✓         ×           ×         ×           ×               ×                 ×            ×
BasketTactics            Basketball      39,954          ✓          ✓         ✓           ✓         ✓          O+D              ✓                 ✓            ✓



QA pairs from each game remain within one split, ensuring                                supports diagnosis and adjustment recommendations.
no game overlap across splits.
                                                                                         3.4. Evaluation Protocol
   Table 1 compares the scale and task coverage of sports
QA benchmarks. BasketTactics combines player-linked                                      Predictive Evaluation. Each prediction group follows the
prediction and supporting explanations with full-possession                              sequence Q1, Q4, Q2, Q5, Q3, and Q6. A correct objec-
offensive and defensive reviews. It explicitly distinguishes                             tive answer triggers its corresponding explanation question
tactical objective attainment from scoring outcomes and                                  before evaluation proceeds to the next objective question.


                                                                                   5
Table 2. Predictive performance on BasketTactics. Q1-Q3 assess future events, their results, and participating players, respectively. Q1
reports accuracy, while Q2-Q3 report cumulative / conditional accuracy (%). Q4-Q6 (shaded) report conditional mean / coverage-weighted
explanation scores, with a maximum of 15. Bold indicates the best result for each metric.

                                                Action Prediction                                                        Tactic Prediction                                                     Outcome Prediction
Model
                           Objective (Acc. %)                   Subjective (Score)                  Objective (Acc. %)                       Subjective (Score)              Objective (Acc. %)                   Subjective (Score)

                     Q1        Q2            Q3            Q4          Q5            Q6       Q1        Q2            Q3            Q4              Q5            Q6   Q1        Q2            Q3            Q4           Q5           Q6

                                                                                                             Commercial Models

GPT-5.6-Luna        52.28 49.75 / 95.15 26.79 / 67.62 14.02 / 7.33 14.11 / 7.02 11.59 / 3.11 63.71 60.41 / 94.82 38.07 / 63.03 14.04 / 8.94 14.08 / 8.51 11.57 / 4.40 52.79 33.25 / 62.98 26.90 / 80.92 13.65 / 7.21 13.28 / 4.42 11.31 / 3.04
Gemini-3.8-Flash    50.51 46.45 / 91.96 23.02 / 63.54 13.70 / 6.92 13.71 / 6.37 12.51 / 2.88 58.88 52.28 / 88.79 36.29 / 69.42 13.53 / 7.96 13.54 / 7.08 11.62 / 4.22 57.11 36.04 / 63.11 29.70 / 82.39 13.18 / 7.53 12.94 / 4.66 12.17 / 3.61
Claude Sonnet 5     43.65 41.37 / 94.77 14.72 / 47.56 13.03 / 5.69 13.40 / 5.54 9.49 / 1.40 55.33 52.03 / 94.04 25.13 / 48.29 13.17 / 7.29 13.17 / 6.85 10.89 / 2.74 49.49 31.22 / 63.08 23.35 / 74.80 12.77 / 6.32 12.52 / 3.91 9.01 / 2.10
Qwen3.7-Plus        51.78 48.48 / 93.63 15.47 / 50.00 13.10 / 6.78 13.27 / 6.43 10.27 / 1.59 56.85 50.51 / 88.84 30.71 / 60.80 12.86 / 7.31 13.03 / 6.58 10.67 / 3.28 42.39 27.16 / 64.07 20.30 / 74.77 12.76 / 5.41 12.00 / 3.26 10.59 / 2.15

                                                                                                             Open-Source Models

InternVL3.5-8B   48.73 46.70 / 95.83 16.98 / 42.45 11.48 / 5.60 12.34 / 5.76 7.60 / 1.29 46.45 37.06 / 79.78 15.48 / 41.78 10.98 / 5.10 11.40 / 4.23 6.34 / 0.98 29.44 22.08 / 75.00 13.96 / 63.22 11.88 / 3.50 11.10 / 2.45       6.20 / 0.87
Video-R2         49.75 38.83 / 78.06 12.08 / 35.56 10.77 / 5.36 11.24 / 4.36 6.38 / 0.77 50.51 42.89 / 84.92 9.39 / 21.89 9.45 / 4.77 9.49 / 4.07 6.78 / 0.64 25.13 11.42 / 45.45 2.54 / 22.22 9.38 / 2.36 7.40 / 0.85             6.70 / 0.17
GLM-4.6V-Flash 51.78 46.95 / 90.69 14.34 / 29.69 11.59 / 6.00 11.71 / 5.50 8.79 / 1.26 32.99 28.17 / 85.38 10.66 / 37.84 11.10 / 3.66 10.90 / 3.07 8.10 / 0.86 17.26 8.63 / 50.00 5.33 / 61.76 10.16 / 1.75 8.62 / 0.74            7.00 / 0.37
VideoLLaMA3-7B 36.80 24.11 / 65.52 1.13 / 7.32 9.96 / 3.66 10.35 / 2.49 5.67 / 0.06 35.28 10.15 / 28.78 2.54 / 25.00 8.91 / 3.14 9.97 / 1.01 5.40 / 0.14 15.99 3.05 / 19.05 0.51 / 16.67 8.73 / 1.40 7.42 / 0.23                   5.50 / 0.03
Qwen3-VL-8B      38.58 34.52 / 89.47 7.17 / 28.79 11.29 / 4.36 12.51 / 4.32 7.53 / 0.54 44.67 37.56 / 84.09 17.01 / 45.27 10.94 / 4.89 11.57 / 4.35 8.52 / 1.45 40.61 31.22 / 76.88 22.59 / 72.36 11.62 / 4.72 9.79 / 3.06         7.93 / 1.79
Qwen3.5-9B       50.76 45.18 / 89.00 14.34 / 37.62 11.31 / 5.74 11.87 / 5.36 8.00 / 1.15 52.79 41.62 / 78.85 21.57 / 51.83 10.95 / 5.78 11.40 / 4.74 8.06 / 1.74 30.46 19.80 / 65.00 12.94 / 65.38 10.89 / 3.32 10.26 / 2.03       8.22 / 1.06
Qwen3.5-9B (SFT) 62.44 56.60 / 90.65 44.91 / 84.40 13.43 / 8.39 13.49 / 7.63 11.23 / 5.04 66.75 52.28 / 78.33 42.89 / 82.04 13.16 / 8.79 13.39 / 7.00 10.91 / 4.68 52.79 31.22 / 59.13 26.40 / 84.55 13.13 / 6.93 13.16 / 4.11     9.29 / 2.45




Table 3. Retrospective performance on BasketTactics. The three                                                              dimensions comprising (i) identification of the main tac-
retrospective task scores have a maximum of 20. Execution-Score                                                             tics or strategies together with the observed outcome, (ii)
is a supplementary six-class accuracy (%) from offensive reviews.                                                           factual accuracy of the sequence of play, (iii) coverage of
                                                                                                                            key mechanisms with accurate explanations, and (iv) con-
                                    Offensive Defensive Outcome Execution-
                                                                                                                            ceptual accuracy with clear use of basketball terminology.
Model                                Review    Review Analysis    Score
                                                                                                                            For outcome analysis and adjustments, the four dimensions
                                       Commercial Models                                                                    comprise (i) diagnostic accuracy for the side under review,
GPT-5.6-Luna                           11.41               13.14              12.81                36.80
                                                                                                                            (ii) factual support for the analysis, (iii) relevant, feasible
Gemini-3.8-Flash                       11.12               11.90              12.74                40.86                    recommendations with an assessment of potential benefits
Claude Sonnet 5                         9.14                9.93               9.84                35.03                    and risks, and (iv) conceptual accuracy with clear use of
Qwen3.7-Plus                            9.03               10.30               9.82                35.03                    basketball terminology.
                                                                                                                                Each judge assigns an integer score from 1 to 5 to each
                                      Open-Source Models                                                                    dimension. These scores are summed separately for each
InternVL3.5-8B                          7.85                8.85               7.49                31.47                    judge, yielding totals of 3-15 for prediction explanations
Video-R2                                6.52                6.41               7.20                26.90                    and 4-20 for retrospective answers. The final score for each
GLM-4.6V-Flash                          7.57                8.53               7.42                28.17                    answer is the arithmetic mean of the total scores assigned
VideoLLaMA3-7B                          7.07                7.24               7.22                19.54                    by the two judges. For each retrospective task, we report
Qwen3-VL-8B                             7.22                8.07               7.85                24.37                    the mean score across its answers. Prediction explanation
Qwen3.5-9B                              8.21                8.45               7.73                26.65                    scores are aggregated using the conditional and coverage-
Qwen3.5-9B (SFT)                        8.24               11.27              10.30                27.16                    weighted measures defined below. An analysis of agree-
                                                                                                                            ment between human raters and the LLM judges is provided
                                                                                                                            in the supplementary material.
An incorrect objective answer terminates the group. Q1 and                                                                  Score Aggregation. For objective questions, we report
Q2 are evaluated against the reference options, while Q3 re-                                                                conditional accuracy over reached questions and cumula-
quires an exact match between the predicted and reference                                                                   tive accuracy over all valid questions. For explanations, we
player-ID sets. Player names are evaluated separately as an                                                                 report the conditional mean over reached questions and a
auxiliary accuracy metric. Only ID correctness determines                                                                   coverage-weighted score computed as the sum of scores di-
whether evaluation proceeds from Q3 to Q6.                                                                                  vided by the total number of valid questions. Both cumula-
Explanation and Review Evaluation. GPT-6.1 Sol [19]                                                                         tive accuracy and coverage-weighted scores assign zero to
and Claude Opus 5-5 [1] independently evaluate prediction                                                                   valid questions skipped after an earlier error. All metrics
explanations and retrospective answers against task-specific                                                                are computed separately for each question type, excluding
reference answers using shared rubrics. Prediction expla-                                                                   questions removed during dataset construction. These met-
nations are scored on three dimensions comprising (i) fac-                                                                  rics capture both performance on reached questions and the
tual consistency with observations available at or before the                                                               effect of early termination.
cutoff, (ii) evidential support for the prediction, and (iii)                                                               Execution-Score. As a supplementary diagnostic metric,
conceptual accuracy with clear use of basketball terminol-                                                                  Execution-Score evaluates two judgments extracted from
ogy. Offensive and defensive reviews are scored on four                                                                     each offensive review. These concern whether the final of-


                                                                                                                     6
fensive phase actually uses an advantage created through            tuning Qwen3.5-9B improves Q1 accuracy and cumulative
teammate coordination and whether the possession results            Q3 accuracy across all three prediction groups. The fine-
in scoring, no scoring, or drawing a defensive foul. Their          tuned model achieves Q1 accuracies of 62.44% and 66.75%
combinations yield six classes, for which we report classifi-       for action and tactic prediction, respectively, surpassing all
cation accuracy against reference annotations.                      evaluated zero-shot models. However, cumulative Q3 ac-
                                                                    curacy remains below 45% for every model across all three
4. Experiment                                                       groups, indicating persistent difficulty in correctly predict-
                                                                    ing events, their results, and the associated players within
4.1. Experimental Setup                                             the same sequence.
Baseline models. We evaluate ten MLLMs on Bas-                      Retrospective Performance. Table 3 shows that commer-
ketTactics in a zero-shot setting using the same task-              cial models outperform zero-shot open-source models, but
specific prompt templates. Commercial models include                their rankings differ across evaluation criteria. GPT-5.6-
GPT-5.6-Luna [18], Gemini-3.8-Flash [8], Claude Sonnet              Luna leads all three retrospective scores, whereas Gemini-
5 [2], and Qwen3.7-Plus [21]. Open-source models in-                3.8-Flash achieves the highest Execution-Score of 40.86%.
clude InternVL3.5-8B [25], Video-R2 [16], GLM-4.6V-                 This ranking reversal suggests that Execution-Score pro-
Flash [11], VideoLLaMA3-7B [33], Qwen3-VL-8B [3],                   vides a complementary assessment of explicit execution
and Qwen3.5-9B [24]. We additionally evaluate a super-              and outcome judgments beyond the overall offensive review
vised fine-tuned version of Qwen3.5-9B [24] to examine the          score. Fine-tuning Qwen3.5-9B improves defensive review
effect of task-specific training on prediction and retrospec-       and outcome analysis by 2.82 and 2.57 points, respectively,
tive analysis.                                                      compared with only 0.03 points in offensive review. Its
Implementation Details. Videos are sampled at 2 frames              Execution-Score increases by just 0.51%. The gains from
per second, including the cutoff frame for each prediction          this fine-tuning setup are therefore concentrated in defen-
prefix and the final frame for each full-possession review.         sive review and outcome analysis, with only small changes
Within each prediction group, subsequent questions retain           in offensive review and Execution-Score.
earlier objective questions and model answers but exclude
generated explanations. Each prediction group and each ret-         4.3. Effect of Factual Context
rospective question is evaluated in a separate context.             Tactical analysis requires models to interpret player inter-
    We fine-tune Qwen3.5-9B [24] on the training split us-          actions from basic facts about who acts, when, and where.
ing LoRA [12] in the language backbone while updating               We examine whether explicitly providing these facts sup-
the visual merger. Training covers predictive tasks, their          ports prediction and retrospective analysis.
explanations, and retrospective tasks. For multiple-choice          Experimental Setting.          We supplement videos with
training questions, answer options are removed from the             chronological action records from PL-NBA [34], specify-
prompts, with the correct option text used as the supervi-          ing player names, basic actions, time intervals, and posi-
sion target. The judges in Section 3.4 receive text-only            tions or movements. Prediction records contain only in-
inputs comprising the question, model response, and ref-            formation available by the observation cutoff, with ongoing
erence answer. For prediction explanations, they receive            actions truncated at that point. Retrospective records cover
the corresponding objective question and answer, together           the complete possession, including action outcomes. No ex-
with the observation cutoff. Complete implementation set-           plicit tactical or coordination annotations are provided. We
tings, judging prompts, and auxiliary player-name accuracy          evaluate four commercial models alongside the zero-shot
results are provided in the supplementary material.                 and fine-tuned versions of Qwen3.5-9B under this setting.
                                                                    Results and Analysis. Tables 4 and 5 report results with
4.2. Main Results
                                                                    factual context, showing higher Q1 accuracies and ret-
Predictive Performance. Table 2 shows that jointly pre-             rospective scores across all evaluated configurations than
dicting future events, their results, and the participating         those in Tables 2 and 3. For zero-shot Qwen3.5-9B, out-
players remains challenging. The best zero-shot cumulative          come Q1 accuracy rises from 30.46% to 43.65%, while of-
Q3 accuracies are 26.79%, 38.07%, and 29.70% for action,            fensive review improves from 8.21 to 12.79. These changes
tactic, and outcome prediction, respectively. These accu-           suggest that explicit action records support both anticipation
racies reflect both preceding prediction errors and errors in       of subsequent events and interpretation of observed play.
player association. Explanation scores further illustrate the       Offensive review shows the largest retrospective gain for
effect of early termination. For action-related player ex-          every configuration, consistent with the value of temporal
planations (Q6), GPT-5.6-Luna obtains a conditional mean            action records for reconstructing offensive execution. How-
of 11.59 but a coverage-weighted score of 3.11, reflecting          ever, cumulative Q3 accuracy remains below 45% across all
the limited coverage of correct prediction sequences. Fine-         prediction groups, indicating that maintaining correct pre-

                                                                7
          Table 4. Predictive performance on BasketTactics with factual context from PL-NBA [34] restricted to the observation cutoff.

                                                 Action Prediction                                                           Tactic Prediction                                                                Outcome Prediction
Model
                           Objective (Acc. %)                           Subjective (Score)              Objective (Acc. %)                       Subjective (Score)                        Objective (Acc. %)                  Subjective (Score)

                     Q1        Q2              Q3                  Q4          Q5            Q6    Q1       Q2            Q3            Q4              Q5            Q6             Q1                  Q2   Q3          Q4          Q5            Q6

                                                                                                                 Commercial Models

GPT-5.6-Luna        55.58 55.08 / 99.09 27.55 / 58.87 14.34 / 7.97 14.24 / 7.84 13.75 / 3.79 66.24 62.94 / 95.02 43.65 / 69.35 14.16 / 9.38 13.67 / 8.61 14.02 / 6.12 61.17 38.83 / 63.49 33.50 / 86.27 14.29 / 8.74 13.56 / 5.27 13.92 / 4.66
Gemini-3.8-Flash    58.38 52.03 / 89.13 32.08 / 74.56 13.85 / 8.08 13.82 / 7.19 14.41 / 4.62 65.48 58.88 / 89.92 44.42 / 75.43 13.54 / 8.86 13.39 / 7.88 13.86 / 6.15 63.20 37.31 / 59.04 33.76 / 90.48 13.45 / 8.50 12.80 / 4.78 14.07 / 4.75
Claude Sonnet 5     52.79 50.00 / 94.71 15.85 / 39.25 13.89 / 7.34 13.84 / 6.92 12.90 / 2.05 59.39 55.58 / 93.59 28.43 / 51.14 13.50 / 8.02 13.32 / 7.40 13.35 / 3.79 61.93 36.29 / 58.61 27.92 / 76.92 13.73 / 8.50 13.16 / 4.78 13.57 / 3.79
Qwen3.7-Plus        55.08 53.30 / 96.77 20.00 / 53.00 13.85 / 7.63 13.61 / 7.26 13.42 / 2.68 64.47 57.36 / 88.98 33.76 / 58.85 13.45 / 8.67 12.59 / 7.22 13.41 / 4.53 48.98 30.96 / 63.21 23.86 / 77.05 13.66 / 6.69 12.80 / 3.96 13.44 / 3.21

                                                                                                                 Open-Source Models

Qwen3.5-9B       55.08 51.27 / 93.09 15.47 / 37.61 11.35 / 6.25 11.50 / 5.90 10.98 / 1.70 56.85 45.69 / 80.36 22.59 / 49.44 10.81 / 6.14 10.87 / 4.96 10.78 / 2.43 43.65 29.70 / 68.02 19.80 / 66.67 10.70 / 4.67 10.36 / 3.08 11.79 / 2.33
Qwen3.5-9B (SFT) 62.94 58.63 / 93.15 42.26 / 81.75 13.59 / 8.55 13.68 / 8.02 13.80 / 5.83 68.27 55.33 / 81.04 44.92 / 81.19 13.15 / 8.98 13.69 / 7.57 13.75 / 6.18 59.14 35.79 / 60.52 30.96 / 86.52 13.73 / 8.12 13.64 / 4.88 13.66 / 4.23



                                                 Visual                                                                                                                               Visual
                                            Perception Error                                                                                                                     Perception Error




  Missing Key                                                                                        Visual                      Missing Key                                                                                          Visual
  Information                                                                                     Hallucination                  Information                                                                                       Hallucination

                                                               5                                                                                                                                         5
                                                          10
                                                                                                                                                                                                    10
                                                        15
                                                                                                                                                                                               15
                                                      20
                                                    25                                                                                                                                    20
                                                  30                                                                                                                                  25
                                                35                                                                                                                                   30
                                              40
                                                                                                                                                                                 35
                                            45
                                                                                                                                                                                40
                                          50
                                        55                                                                                                                                  45
                                      60                                                                                                                                   50


                   Reasoning                                                   Task & Domain                                                        Reasoning                                                     Task & Domain
                     Error                                                   Understanding Error                                                      Error                                                     Understanding Error
                          Claude Sonnet 5                           GPT-5.6-Luna                   Gemini-3.8-Flash                    Qwen3.5-9B                          Qwen3.5-9B SFT                           Qwen3.7-Plus

                                  (a) Predictive Explanations                                                                                                         (b) Retrospective Answers


Figure 3. Distribution of primary error types across model configurations for (a) predictive explanations and (b) retrospective answers. Re-
sponses are manually annotated according to their primary error category. Missing key information is prevalent in predictive explanations,
whereas visual perception errors dominate retrospective answers.


Table 5. Retrospective performance on BasketTactics with factual                                                                4.4. Error Analysis
context from PL-NBA [34]. The context covers complete posses-
sions, including recorded action outcomes.                                                                                      To understand the errors underlying model performance, we
                                                                                                                                analyze 810 prediction explanations and 360 retrospective
                                    Offensive                  Defensive            Outcome          Execution-
Model                                Review                     Review              Analysis           Score
                                                                                                                                answers sampled from six model configurations. We manu-
                                                                                                                                ally categorize the primary error in each response as a visual
                                         Commercial Models
                                                                                                                                perception error, visual hallucination, task and domain un-
GPT-5.6-Luna                          17.99                        17.77               16.01            69.29                   derstanding error, reasoning error, or missing key informa-
Gemini-3.8-Flash                      16.98                        16.07               15.79            76.65                   tion. Detailed sampling procedures and annotation criteria
Claude Sonnet 5                       16.49                        15.20               14.53            74.11
                                                                                                                                are provided in the supplementary material.
Qwen3.7-Plus                          16.28                        14.75               13.80            72.84
                                        Open-Source Models
                                                                                                                                   Figure 3 shows distinct error profiles in the sampled re-
                                                                                                                                sponses. Missing key information is the largest category for
Qwen3.5-9B                            12.79                        10.26                8.81            62.69
                                                                                                                                four configurations in prediction explanations. This sug-
Qwen3.5-9B (SFT)                      15.73                        15.04               13.11            64.72
                                                                                                                                gests that models often provide plausible rationales without
                                                                                                                                covering the evidence needed to fully justify their predic-
                                                                                                                                tions, making completeness an important limitation beyond
                                                                                                                                factual correctness. For retrospective reviews, visual per-
                                                                                                                                ception errors dominate across all six configurations. Ac-
dictions through the participant question remains challeng-                                                                     cess to the complete possession therefore does not ensure
ing even with basic action facts.                                                                                               accurate reconstruction of player actions, spatial relations,


                                                                                                                        8
or event sequences. Claude Sonnet 5 has the highest pro-                   et al. Sportd: Can vlms physically strategize? arXiv preprint
portion of visual hallucinations among the six configura-                  arXiv:2607.14616, 2026. 1, 3
tions in the sampled retrospective responses, with this cate-          [6] Daniel Cervone, Alex D’Amour, Luke Bornn, and Kirk
gory ranking second only to visual perception errors within                Goldsberry. A multiresolution stochastic process model for
its error distribution. The supplementary material provides                predicting basketball possession outcomes. Journal of the
qualitative visualizations of successful and failed cases, il-             American Statistical Association, 111(514):585–599, 2016.
                                                                           1
lustrating representative model behaviors and error patterns.
                                                                       [7] Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li, Shuhuai
                                                                           Ren, Renrui Zhang, Zihan Wang, Chenyu Zhou, Yunhang
5. Conclusion                                                              Shen, Mengdan Zhang, et al. Video-mme: The first-ever
We introduce BasketTactics, a benchmark for evaluating                     comprehensive evaluation benchmark of multi-modal llms in
                                                                           video analysis. In CVPR, pages 24108–24118, 2025. 2
possession-level tactical reasoning in MLLMs. It pairs
                                                                       [8] Google. Gemini 3.8 flash. https : / / deepmind .
prediction under explicit observation cutoffs with full-
                                                                           google / models / model - cards / gemini - 3 - 8 -
possession offensive and defensive reviews, distinguishing                 flash/, 2026. 7
tactical objective attainment from realized scoring. Our
                                                                       [9] Kristen Grauman, Andrew Westbury, Eugene Byrne,
evaluation reveals difficulties in jointly predicting events               Zachary Chavis, Antonino Furnari, Rohit Girdhar, Jackson
and identifying their participants, providing complete sup-                Hamburger, Hao Jiang, Miao Liu, Xingyu Liu, et al. Ego4d:
porting evidence, and reconstructing tactical execution.                   Around the world in 3,000 hours of egocentric video. In
Providing factual context improves initial event prediction                CVPR, pages 18995–19012, 2022. 2
and retrospective analysis, with the largest retrospective            [10] Madeleine Grunde-McLaughlin, Ranjay Krishna, and Ma-
gains in offensive review. These findings identify evidence                neesh Agrawala. Agqa: A benchmark for compositional
use and execution reconstruction as important challenges                   spatio-temporal reasoning. In CVPR, pages 11287–11297,
for current models. We hope BasketTactics advances bas-                    2021. 2
ketball tactical reasoning in MLLMs, improving their abil-            [11] Wenyi Hong, Wenmeng Yu, Xiaotao Gu, Guo Wang, Guob-
ity to anticipate coordinated play, interpret offensive and de-            ing Gan, Haomiao Tang, Jiale Cheng, Ji Qi, Junhui Ji, Li-
fensive interactions, and assess tactical execution.                       hang Pan, et al. Glm-4.5 v and glm-4.1 v-thinking: Towards
                                                                           versatile multimodal reasoning with scalable reinforcement
                                                                           learning. arXiv preprint arXiv:2507.01006, 2025. 7
LLM Usage Statement                                                   [12] Edward J Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-
We use GPT-6 Astra to assist QA generation, with human                     Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen.
review and correction. GPT-6.1 Sol and Claude Opus 5-                      Lora: Low-rank adaptation of large language models. arXiv
5 score explanations and retrospective answers, and Codex                  preprint arXiv:2106.09685, 2021. 7
helps revise the manuscript. Authors take responsibility for          [13] Yirong Hu, Jiayuan Rao, Yu Zhang, Shangzhe Di, and
submitted content.                                                         Weidi Xie. Towards comprehensive basketball understand-
                                                                           ing. arXiv preprint arXiv:2608.23435, 2026. 1, 2, 5
References                                                            [14] Haopeng Li, Andong Deng, Jun Liu, Hossein Rahmani, Yu-
                                                                           lan Guo, Bernt Schiele, Mohammed Bennamoun, and Qi-
 [1] Anthropic.        System card:        Claude opus 5.5.                uhong Ke. Sports-qa: A large-scale video question answer-
     https : / / www - cdn . anthropic . com /                             ing benchmark for complex and professional sports. IJCV,
     fc1b44717c85dc068bc6ba5024219938094694bd/                             134(5):196, 2026. 1, 2, 5
     Claude%20Opus%205.5%20System%20Card.pdf,                         [15] Kunchang Li, Yali Wang, Yinan He, Yizhuo Li, Yi Wang,
     2026. 6                                                               Yi Liu, Zun Wang, Jilan Xu, Guo Chen, Ping Luo, et al.
 [2] Anthropic.          System card:          Claude sonnet               Mvbench: A comprehensive multi-modal video understand-
     5.          https : / / assets . claude . com /                       ing benchmark. In CVPR, pages 22195–22206, 2024. 2
     283ef97c476cf442c91d9a37d5b214242a55bb92.                        [16] Muhammad Maaz, Hanoona Rasheed, Fahad Shahbaz Khan,
     pdf, 2026. 7                                                          and Salman Khan. Video-r2: Reinforcing consistent and
 [3] Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui              grounded reasoning in multimodal language models. arXiv
     Chen, Zesen Cheng, Lianghao Deng, Wei Ding, Chang Gao,                preprint arXiv:2511.23478, 2025. 7
     Chunjiang Ge, et al. Qwen3-vl technical report. arXiv            [17] Yifan Mei, Qingling Shi, Changli Wu, Jiayuan Rao, Jiayi Ji,
     preprint arXiv:2511.21631, 2025. 1, 7                                 and Liujuan Cao. Tennisvar: A stroke-evidence-grounded
 [4] Siyu Cao, Lu Zhang, Ruizhe Zeng, and Zhi-yong Liu. To-                multimodal large language model for tactical reasoning in
     wards temporal compositional reasoning in long-form sports            tennis videos. arXiv preprint arXiv:2608.12920, 2026. 1, 3,
     videos. In ECCV, pages 61–78, 2026. 2, 5                              5
 [5] Jasin Cekinmez, Addison J Wu, Haotian Xia, Akshaya               [18] OpenAI.         Gpt-5.6 system card.           https : / /
     Bharadhwaj, Anay Putty, Anirudh Ravishankar, Jaewoong                 deploymentsafety . openai . com / gpt - 5 - 6,
     Lee, Jinglin Xiao, Kyumin Andrew Shim, Mishika Ahuja,                 2026. 7


                                                                  9
[19] OpenAI.       Gpt-6.1 sol system card.           https : / /         [34] Yunhao Zhao, Haoying Sun, Jiarui Li, Zhuming Wang, Ya
     deploymentsafety.openai.com/gpt-6-1-sol,                                  Jing, Xiangbo Shu, Lifang Wu, and Changwen Chen. Pl-nba:
     2026. 6                                                                   A possession-level universal basketball video dataset sup-
[20] Jiawei Qiu, Yichen Xu, Jianzhe Ma, Mingyang Yu, Wenbin                    porting multiple visual understanding tasks. arXiv preprint
     Zhu, Yang Han, Pinzheng Lv, and Wenxuan Wang. From                        arXiv:2608.19646, 2026. 2, 4, 7, 8
     sports to safety: Benchmarking proactive risk inference in           [35] Jinguo Zhu, Weiyun Wang, Zhe Chen, Zhaoyang Liu, Shen-
     mllms. arXiv preprint arXiv:2608.05560, 2026. 3                           glong Ye, Lixin Gu, Hao Tian, Yuchen Duan, Weijie Su,
[21] QwenCloud.         Qwen3.7-plus.         https : / / docs .               Jie Shao, et al. Internvl3: Exploring advanced training and
     qwencloud.com/models/qwen3-7-plus, 2026. 7                                test-time recipes for open-source multimodal models. arXiv
[22] Jiayuan Rao, Zifeng Li, Haoning Wu, Ya Zhang, Yanfeng                     preprint arXiv:2504.10479, 2025. 1
     Wang, and Weidi Xie. Multi-agent system for comprehensive
     soccer understanding. In ACM MM, pages 3654–3663, 2025.
     1, 2, 5
[23] Jiayuan Rao, Tianlin Gui, Haoning Wu, Yanfeng Wang, and
     Weidi Xie. Gentac: Generative modeling and forecasting of
     soccer tactics. arXiv preprint arXiv:2604.11786, 2026. 3
[24] Qwen Team. Qwen3.5: Towards native multimodal agents.
     https://huggingface.co/Qwen/Qwen3.5- 9B,
     2026. 7
[25] Weiyun Wang, Zhangwei Gao, Lixin Gu, Hengjun Pu, Long
     Cui, Xingguang Wei, Zhaoyang Liu, Linglin Jing, Shenglong
     Ye, Jie Shao, et al. Internvl3. 5: Advancing open-source
     multimodal models in versatility, reasoning, and efficiency.
     arXiv preprint arXiv:2508.18265, 2025. 7
[26] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad
     Tomašev, Laurel Prince, Michael Kaisers, Yoram Bachrach,
     Romuald Elie, Li Kevin Wenliang, Federico Piccinini, et al.
     Tacticai: an ai assistant for football tactics. Nature commu-
     nications, 15(1):1906, 2024. 3
[27] Peng Wen, Yuting Wang, and Qiurui Wang. Tacsim: A
     dataset and benchmark for football tactical style imitation.
     In CVPR, 2026. 3
[28] Bo Wu, Shoubin Yu, Zhenfang Chen, Joshua B Tenenbaum,
     and Chuang Gan. Star: A benchmark for situated reason-
     ing in real-world videos. arXiv preprint arXiv:2405.09711,
     2024. 2
[29] Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy,
     Yuqing Wang, Chi Lu, Christopher Lai, Yanjun He, Xun
     Shao, Zhuoqing Xie, et al. Sportu: A comprehensive
     sports understanding benchmark for multimodal large lan-
     guage models. In ICLR, pages 29892–29950, 2025. 1, 2,
     5
[30] Haotian Xia, Haonan Ge, Junbo Zou, Hyun Choi, Xuebin
     Zhang, Danny Suradja, Botao Rui, Ethan Tran, Wendy Jin,
     Zhen Ye, et al. Sportr: A benchmark for multimodal large
     language model reasoning in sports. In ICLR, pages 22777–
     22804, 2026. 1, 2, 5
[31] Junbin Xiao, Xindi Shang, Angela Yao, and Tat-Seng Chua.
     Next-qa: Next phase of question-answering to explaining
     temporal actions. In CVPR, pages 9772–9781, 2021. 1
[32] Junbin Xiao, Angela Yao, Yicong Li, and Tat-Seng Chua.
     Can i trust your answer? visually grounded video question
     answering. In CVPR, pages 13204–13214, 2024. 1, 2
[33] Boqiang Zhang, Kehan Li, Zesen Cheng, Zhiqiang Hu,
     Yuqian Yuan, Guanzheng Chen, Sicong Leng, Yuming Jiang,
     Hang Zhang, Xin Li, et al. Videollama 3: Frontier multi-
     modal foundation models for image and video understand-
     ing. arXiv preprint arXiv:2501.13106, 2025. 1, 7


                                                                     10
