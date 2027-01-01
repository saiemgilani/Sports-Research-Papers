<!-- source: library/preprints/arXiv/2026/2026 - Evaluating the Participation of Proactive Scouting Agents in Real-time Human Team Meetings - Schumann et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.28009 -->
<!-- authors: Hans Schumann; Miles Bader; Louis Rosenberg; Ganesh Mani -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Evaluating the Participation of Proactive Scouting Agents in Real-time Human Team Meetings

     Evaluating the Participation of Proactive Scouting
       Agents in Real-time Human Team Meetings
        Hans Schumann                          Miles Bader                    Louis Rosenberg                     Ganesh Mani
         Unanimous AI                         Unanimous AI                     Unanimous AI                 Carnegie Mellon University
       San Francisco, CA                      Palo Alto, CA                   Pismo Beach, CA                     Pittsburgh, PA
      Hans@unanimous.ai                    Miles@unanimous.ai            ORCID: 0000-0002-2170-7414         ganeshm@andrew.cmu.edu



    Abstract— An open research question is whether the addition          that supports human teams engaged in real-time discussions [4,
of conversational AI agents to real-time discussions among human         5]. These agents are intended to participate conversationally
teams enhances group performance. This study tested the value of         during group meetings in which a human team works to
adding proactive scouting agents to teams engaged in collaborative       collaboratively solve problems, make assessments, generate
forecasting tasks. These agents were designed to (i) monitor the         forecasts, or reach decisions [6]. To participate effectively in
groupwise discussion in real-time, (ii) identify critical information    groupwise human meetings, co-agents are designed to track
gaps in the group deliberation, (iii) autonomously find and retrieve     ongoing conversations in real-time and selectively provide
relevant information, and (iv) express the acquired content into
                                                                         relevant, missing pieces of information (e.g., supporting or
the conversation using emulated groupwise human etiquette. In a
                                                                         opposing evidence or context) that are likely to bolster the
controlled set of trials, small human teams of 4 or 5 members were
tasked with collaboratively predicting the outcome of 34 Major
                                                                         unfolding deliberation. The objective of each co-agent is to
League Baseball (MLB) games, either by forecasting the winning           ensure that a human team is well-informed about the issues
team or by predicting the total number of runs scored. In half the       under discussion.
trials, the groups were assisted by proactive scouting agents. The           As defined, co-agents can be reactive or proactive, meaning
other half were human-only deliberations. When tasked with               they can (i) exclusively respond to a direct request for
predicting the winning team, the addition of proactive scouting          information from one or more members of the team or, (ii)
agents to the group discussion significantly increased forecasting
                                                                         autonomously identify knowledge gaps in the ongoing group
accuracy, reducing the predictive mean-absolute error by 25%
                                                                         discussion, and search for responsive information without being
(p=0.006) and improving raw predictive accuracy from 60.0% to
76.4% (p=0.050). When predicting the total number of runs scored         asked. Co-agents that proactively search for content are
across both teams, the addition of proactive scouting agents             sometimes referred to as scout agents or scouting agents [4-7].
yielded no statistical change in group performance. It should be         In addition, researchers have proposed proactive co-agents that
noted that the human participants in this study were significantly       perform other groupwise collaborative functions, for example,
worse at predicting the number of runs scored. This may have led         helping a human team brainstorm by contributing creative ideas
to random outcomes in those forecasting trials. Still, the results of    during a real-time conversation [8,9]. This leads to the example
this study demonstrate that deploying proactive scouting agents          taxonomy for Contributor Agents as shown in Fig. 1 below.
can significantly boost forecasting accuracy during real-time team
deliberations when participants possess baseline forecasting skill.

    Keywords— hyper-communication, conversational forecasting,
AI agents, collective intelligence, conversational swarm intelligence,
proactive agents, Hyperchat AI, human-AI teaming, co-agents

                          I.   INTRODUCTION
    It is well established that team-based forecasting among
human stakeholders outperforms individual forecasters in many
traditional business tasks [1]. The accuracy amplification can be
attributed to various sources, including the “wisdom of crowds”
effect in which aggregating independent inputs across members
reduces estimation errors [2]. In addition, deliberation among
cross-functional teams has been shown to increase accuracy by
                                                                            Figure 1: Taxonomy of Contributor Agents (Co-agents)
synthesizing insights across diverse disciplines [3]. While many
studies have been conducted among human forecasting teams of                 The first study of interactive AI agents designed to support
various sizes and compositions, few research efforts have tested         conversational human teams during group forecasting tasks was
multi-human teams supported by conversational AI agents. The             published in 2024 [10]. In these experiments, conducted by
present study explores the use of proactive conversational               researchers at Carnegie Mellon University and Unanimous AI,
“scouting agents” deployed among human forecasting teams.                small groups of human participants were given a sports-based
   As context, researchers proposed a new type of AI agent in            forecasting task in which they had to collaboratively select
2023 called a “Conversational Contributor Agent” (or co-agent)           Major League Baseball (MLB) players for a team roster in a real



Preprint (Sept 7, 2026)
Fantasy Baseball contest through conversational discussion. A         infers gaps in reasoning, missing information, weak evidence, or
reactive co-agent referred to in that study as an “Infobot” was       incorrect claims, and anticipates needs before they are asked.
included in half of the experimental trials. It was pre-loaded with
up-to-date baseball statistics that human participants could              Architecturally, each local room hosts a dedicated co-agent
query by simply asking the Infobot a question. In this way, each      that repeatedly ingests updated blocks of groupwise dialog from
small group could discuss and debate their Fantasy Team roster        the conversation it is monitoring. A dispatch loop wakes on new
and any question that a team member asked to the Infobot would        activity; an LLM triage stage then scores the recent exchange for
be part of the ongoing conversation, so all members were              informational urgency and research need—asking, in effect,
informed at the same time, providing a common context [10].           whether the group has voiced a specific factual uncertainty,
                                                                      made a claim that conflicts with known evidence, left a gap that
     The results of the study suggested a positive impact when        additional information would help fill, and so on. Higher
adding reactive co-agents to a group deliberation. For example,       urgency is reserved for targeted lookups (a concrete uncertainty
the study found that the inclusion of reactive co-agents resulted     or a direct ask of the agent); while ordinary topic enrichment,
in more balanced discussions among the human team members             such as facts that deepen understanding of the issues being
(i.e., it was less likely for a small subset of participants to       discussed or options being weighed without answering a
dominate the dialog). Statistically, this was measured as             pinpointed ask, can wait for a suitable opportunity to interject.
significantly lower variance in member contribution (p=0.039)
when Infobots were present. In addition, post-session surveys             Knowing what informational content might help is not the
indicated that 85% of participants agreed that the decisions their    same as knowing when to speak. Group deliberation among
group reached were stronger due to the information provided by        human teams is a complex dynamic. The system driving co-
the conversational Infobots (with only 4% disagreeing).               agents therefore requires “groupwise etiquette” that feels natural
                                                                      to human teams. This is achieved by coupling triage to inter-
     Although encouraging, the above study had several noted          contribution timing (ICT) gates that weigh informational
limitations. First and foremost, it only explored the use of          urgency against elapsed conversation since the agent last spoke.
reactive co-agents (i.e., contributor agents that waited for one or   Immediate, high-urgency needs may enter sooner (someone asks
more participants to ask for information before providing any         a question); when needs are milder, the co-agent holds back and
responsive content). In addition, these agents had access to only     may gather additional information that can later deepen a line of
a pre-loaded store of curated MLB statistics, which limited their     reasoning or open a productive tangent. Proactive interjections
ability to answer questions during groupwise discussions. To          are thus gated by group etiquette as well as informational value.
better assess the potential of participatory agents in real-time
human meetings, it is important to evaluate proactive co-agents           When conditions warrant, a sourcing stage turns the recent
that actively track the human discussion in real-time, recognize      groupwise dialog and any triage notes into web search aimed at
significant knowledge gaps within the groupwise discourse, and        several concise, sourced facts—often from complementary
proactively search for information that fill those gaps. We refer     angles—and merging them into the knowledge base.
to these as “proactive scouting co-agents” because they are (i)       Composition then draws from that stored knowledge base and is
able to jump into the group discussion without being asked and        deliberately interlocutory rather than encyclopedic. The result is
(ii) can actively scout the open internet for responsive content.     a compact message in natural dialog that helps the group
                                                                      deliberate, not a dump of everything known. Attribution is
    In addition, the prior study did not sufficiently assess the      attached so participants know the source of the content.
impact of co-agents on forecasting accuracy. To address these
shortcomings, a new study was designed and conducted, as
detailed in the following sections. In this study, small groups of
human sports fans were tasked with collaboratively predicting
the outcome of Major League Baseball games through real-time
conversational deliberation. We compare our treatment, small
groups containing a proactive co-agent, against the control of
human-only groups of equivalent size, randomly assigning the
treatment to half of the groups in each forecasting question.
             II. PROACTIVE CONTRIBUTOR AGENTS
    Proactive contributor agents are designed to identify and fill
informational and logical gaps during group deliberations by
sourcing and expressing facts, reasoning, and evidence related
to the issues being discussed without requiring any human team
member to explicitly ask for assistance. By autonomously
providing relevant information as natural dialog within an
ongoing group discussion, the human participants neither
operate without that information nor are forced to break the
conversational flow to search for it themselves. To enable these            Figure 2: Contributor Agent intelligence framework
benefits, proactive scouting co-agent must behave as an
informationally savvy interlocutor that monitors the dialog and
    The result is a constantly vigilant agentic research engine        teams vs. the Las Vegas consensus line). For each forecasting
that proactively and constructively participates in real-time          trial, each small group of participants were asked to discuss and
human groupwise discussions, mitigates information barriers            debate an upcoming game and collaboratively converging on a
within the conversation, equalizes information discrepancies           group forecast. The two question formats were:
among participants, and increases the rigor of the deliberation
                                                                          1.   Who wins and why: Team A (Pitcher A) @Team B (Pitcher B)
without relying on participants to develop their own search
queries.                                                                       Options: [Team A by 3+, Team A by 1-2, Team B by 1-2, Team
                                                                               B by 3+]
                         III.   METHODS
                                                                          2.   Does this game go Under or Over X runs and why: Team A
    A study of proactive Contributor Agents was conducted by                   (Pitcher A) @Team B (Pitcher B)
forecasting 34 Major League Baseball games over 3 weeks of
                                                                               Options: [Under by 2+, Under by 1, Over by 1, Over by 2+]
the MLB season in August, collected over five separate “game
day” sessions, each with questions spanning two different types            For each of 5 game days, a selection of games were picked
of forecasts – (i) predicting team winners and (ii) predicting total   to fit some specifications. A/B Teams questions were picked to
number of runs scored. The trials were conducted using a chat-         have some games with large favorites and some games that were
based communication platform called Thinkscape® that can               toss-ups. Similarly, Over/Under games were selected to have an
divide any population into small parallel subgroups, and               even spread of games with high, low, and medium total
selectively add supportive AI agents to each subgroup that             benchmarks, ranging from 7 to 11 runs.
participates with human subgroups in real-time discussion.
                                                                          Questions lasted 4 minutes and 30 seconds, with support for
    Participants were sourced randomly from a panel provider           each answer being measured in real-time for each participant
(Prolific) and screened for suitability based on self-identification   based on their chat contributions. The analytics engine inside
as a “baseball fan”. In each session, that day’s participant pool      Thinkscape® tracked each participant’s real-time sentiment
(24-32 participants, varied by game day due to fluctuations in         toward each answer option and mapped the group’s collective
availability from the panel provider) was randomly divided into        position as a weighted average onto a continuous forecast scale
groups of 4-5. For each question, half the rooms were randomly         from −2 to +2 (e.g., −2 = full support for “Team A by 3+” or
assigned to the co-agent treatment condition and the other half        “Under by 2+”; +2 = full support for “Team B by 3+” or “Over
served as a control, with human-only group conversations. The          by 2+”). We refer to this group-level interpolated value as the
conversational contributor agent, displayed in each treatment          group’s Average Answer, denoted 𝑎𝑖 .
room with the name “(Co)agent Scout”, was proactive: able to
contribute without an explicit request from a human participant,           To evaluate the effect of the co-agent on each group’s
and had unrestricted scouting abilities with which to (i) identify     collective intelligence, we operationalize the predictive accuracy
knowledge gaps in an ongoing discussion, (ii)search the open           of the group as the error margin between their average answer
internet for relevant and constructive information, and (iii) share    as defined above against the actual outcome, with lower error
the sourced information as natural conversational contributions        meaning better forecasts. To limit sensitivity to extreme
delivered with appropriate groupwise etiquette. It should be           margins, realized outcomes were mapped to the same five
noted that Scout could also respond to requests for information        ordinal bins, 𝑐𝑖∗ ∈ {−2, −1, 0, +1, +2} , according to which
from any of the human members of the conversation and/or               multiple-choice option was correct (e.g., a home-team win by
respond to follow-up questions to any participant regarding            two runs → +1; home team loss by three runs → −2 ). Zeros
provided information.                                                  were used only for Over/Under items that finished exactly on the
                                                                       benchmark total.
    To ensure equal exposure to forecasting trials with and
without the use of co-agents, and to ensure order randomization             Forecast error was partially binned: 𝑎𝑖 remained continuous
across the study, the subset of rooms with co-agents were flipped      so as to detect small differences in group predictions that would
after every question. In addition, the human groups were re-           otherwise fall in the same bin, while 𝑐𝑖∗ was binned, as the values
randomized after sets of questions were asked, each set having         were discrete so no precision is lost by binning. Squared error
equal numbers of one treatment and control. Thus, questions had        was (𝑎𝑖 − 𝑐𝑖∗ )2 . For mixed-model analysis we used 𝑌𝑖 =∣ 𝑎𝑖 −
carefully-balanced repeated measures: multiple treatment and           𝑐𝑖∗ ∣, the square root of squared error, which reduces right-skew
control observations were collected for each question, allowing        to better satisfy the normality and homoscedasticity assumptions
the analysis to control for variation in prediction difficulty         of the linear mixed model while letting coefficients be read as
between forecasting questions, which helps account for noisy           marginal changes in absolute forecast error on the [−2, 2] scale.
outcomes (“upsets”). And: across the pairs of questions, we                To measure co-agent effects on group forecasting accuracy,
collected observations of both treatment and control from each         we fit linear mixed-effects models with contributor status as a
random room, which helps account for different groups’                 fixed effect and crossed random intercepts for
baseline predictive skills and prior knowledge from one room to        question 𝑞(𝑖) (game-to-game predictability) and session-scoped
another.                                                               room 𝑟(𝑖) (group baseline knowledge). This structure matches
    During each session, groups collaboratively forecasted a set       the crossover design: multiple treatment and control rooms
of MLB games scheduled for play that evening. Half of the trials       forecast each game, and each room contributed observations in
were A/B Teams forecasts (i.e., which team would win, Team A           both conditions before re-randomization. Models used
or Team B, and by how many runs) and half were Over/Under              outcome 𝑌𝑖 =∣ 𝑎𝑖 − 𝑐𝑖∗ ∣ (defined above), were estimated by
forecasts (i.e., how many total runs would be scored by both
REML, and contributor effects were evaluated with two-sided
Wald tests.
                                                                             To assess whether the co-agent effect differed significantly
    Primary     analyses fit     separate models              for A/B    between question types, we fit a Co-agents × Question Type
Teams and Over/Under questions, reflecting the                distinct   interaction model on the full sample (Table 2). The co-agent
forecasting tasks in the design:                                         effect on A/B Teams (reference level) was directionally negative
                                                                         but did not reach conventional significance in this combined
               𝑌𝑖 = 𝛽0 + 𝛽1 𝐶𝑖 + 𝛼𝑞(𝑖) + 𝜔𝑟(𝑖) + 𝜀𝑖                      model (𝛽1 = −0.22, 𝑝 = .073). The interaction term was closer
fit to each question-type subset, where 𝐶𝑖 = 1 for co-agent              but still short of the significance threshold (𝛽3 = 0.33, 95%
rooms and 𝐶𝑖 = 0 for human-only control (reference); 𝛽1 is the           CI [−0.01, 0.68], 𝑝 = .059), consistent with a larger benefit on
co-agent effect within that question type.                               A/B Teams than on Over/Under. The implied Over/Under effect
                                                                         (𝛽1 + 𝛽3 = 0.11) matched the stratified Over/Under estimate
    A Co-agent × Question Type interaction model was fit on              and was non-significant. Together, these results indicate that co-
the full sample to assess whether the co-agent effect differed by        agent benefits were concentrated in A/B Teams forecasting,
question type:                                                           aligning with the primary stratified analyses in Table 1. 𝛽2
    𝑌𝑖 = 𝛽0 + 𝛽1 𝐶𝑖 + 𝛽2 𝑂𝑖 + 𝛽3 𝐶𝑖 𝑂𝑖 + 𝛼𝑞(𝑖) + 𝜔𝑟(𝑖) + 𝜀𝑖 ,            Further Analyses: Co-agents were designed to participate
where 𝑂𝑖 = 1 for Over/Under and 𝑂𝑖 = 0 for A/B Teams                     conversationally in group discussions at rates similar to human
(reference); 𝛽1 is the co-agent effect on A/B Teams and 𝛽1 +             team members. That said, the outcome is not deterministic but
𝛽3 on Over/Under.                                                        depends also on the identification of knowledge gaps within
                                                                         each ongoing discussion. The actual contribution rates of the
    In all models, 𝑖 indexes think-tank-by-question                      humans and co-agents are shown in Table 3. The humans spoke
observations; 𝑞(𝑖) and 𝑟(𝑖) map observation 𝑖 to its question            slightly more, but it was fairly close, confirming that co-agents
and room; 𝛼𝑞(𝑖) and 𝜔𝑟(𝑖) are the corresponding random                   successfully mimicked human engagement. Additionally, the
intercepts; and 𝜀𝑖 is the residual error.                                human contribution rates did not vary in any significant way
                                                                         whether or not a co-agent was present in the group.
                 IV.    RESULTS AND DISCUSSION
                                                                             Because of the distribution in co-agent groups with 4 to 5
    Table 1 summarizes co-agent effects from separate linear             humans and one co-agent, despite the similar contribution rates
mixed models fit to each question type (outcome: absolute                on a per user basis, co-agents only accounted for 18% of the total
partially binned forecast error, 𝑌𝑖 =∣ 𝑎𝑖 − 𝑐𝑖∗ ∣ ). Co-agent            conversation.
groups    showed significantly lower error on A/B
Teams questions (𝛽1 = −0.22, 95% CI [−0.37, −0.06], 𝑝 =                               Table 3: Human vs Co-agent Participation
.006). This corresponds to a 25% reduction in mean absolute               Room Type      User Type     Messages per         Total
error when proactive scouting co-agents were present in the                                            minute per user      messages
group forecasting conversation. On Over/Under questions, the
estimated effect was not statistically significant ( 𝛽1 = 0.11 ,          Co-agent       Co-agent      0.59                 310 (18%)
95% CI [−0.20, 0.42] , 𝑝 = .481), indicating no reliable co-              Co-agent       Human         0.66                 1456 (82%)
agent impact on that question type.
                                                                          Human-         Co-agent      n/a                  n/a
      Table 1: Model Effects of Co-agents on Prediction Error
                                                                          only
 Question         Co-agent             95% CI              p-value
                                                                          Human-         Human         0.66                 1448
 Type             Effect (𝛽1 )
                                                                          only
 A/B Teams           -0.218            [-0.373,-0.062]     .006

                                                                             While the proactive co-agents spoke less than the human
 Over/Under          +0.110            [-0.196, 0.416]     .481          participants on average, they provided a great deal of context to
                                                                         their fellow participants in the decision making process.
                                                                         Consider Figure 3 depicting a snapshot of conversation among
                                                                         the members of Subgroup 7. As shown, the group is debating
                                                                         whether the San Francisco Giants (Webb pitching) or Boston
            Table 2: Model Effects of Interaction Model                  Red Sox (Gray pitching) will win and by how much. The local
        Term                  Effect         95% CI          p-value     co-agent (i) observes the ongoing debate in real-time, (ii)
                                                                         identifies the need for information that could help group choose
    Co-agent (𝛽1 )            -0.224     [-0.470, 0.021]     .073        between these two teams, (iii) proactively searches online for
                                                                         responsive content, (iv) finds information sourced from MLB
 Question Type (𝛽2 )      0.495          [-0.067, 1.057]     .084        Reference that provides sound reasoning why San Francisco
                                                                         could be a good pick, and (v) expresses that content as natural
 Co-agent x Question          0.33         [-0.01, 0.68]      .059       dialog within the ongoing groupwise discussion. This all
     Type (𝛽3 )                                                          happens autonomously in real-time, meshing seamlessly with
                                                                         the ongoing discourse.
    While the group seems skeptical of San Francisco because          forecasts. Despite those forecasts being inherently easier, as
of their weak pitching, co-agent provided context that Webb has       shown by the expected accuracy based on Vegas odds, we see
been a good pitcher in recent outings. This caused a slight shift     that both group types overperformed the expected accuracy on
in belief to only slightly favor Boston, and ultimately predict the   A/B Teams forecasts, and underperformed on Over/Under
Red Sox to win by 1 to 2 runs. In this game on August 21, the         forecasts. Moreover, co-agent groups were statistically
Red Sox won by 2 runs.                                                significantly more accurate than the Vegas odds expect
                                                                      (p=0.002), and approaching significance in comparison to the
                                                                      human-only groups (p=0.050). This is additional strong
                                                                      evidence that co-agents improve the forecasting ability of small
                                                                      groups on questions similar to the A/B Teams questions in this
                                                                      study.
                                                                          The difference in accuracy between the A/B Teams and
                                                                      Over/Under forecasts is very interesting, as the difference is
                                                                      significant with or without the use of co-agents. Based on the
                                                                      human-only group accuracies, we can confidently infer that the
                                                                      baseline knowledge of the recruited sports fans used in this study
                                                                      was substantially lower for Over/Under questions than the A/B
                                                                      questions. This is likely because A/B sports betting is far more
                                                                      popular than Over/Under betting among members of the general
                                                                      public[11]. This leads us to the hypothesis that co-agents can
                                                                      significantly improve accuracy on forecasts where participants
         Figure 3: Group Conversation Snapshot with Co-agent          have sufficient baseline knowledge and understanding, but are
                                                                      potentially ineffective when the collaborating participants are
    It’s important to note that the proactive co-agents in this       inexperienced at the forecasting task and largely guessing.
study were not designed to offer an opinion that could sway the
decision for the humans, but rather provide factual evidence              Following each gameday session, participants were given a
and/or reasoning that could help the human members make a             short online survey that asked them to reflect on the forecasting
more informed and better reasoned decision.                           experience, with and without the use of proactive contributor
                                                                      agents. A total of 116 surveys were completed in which the
    In addition to the mixed-effects model measuring precise          following six binary questions were asked:
error in predictive accuracy, the raw accuracy of picks could also
be measured. Table 4 shows the accuracy of the human-only and            1.   When present, were the co-agents helpful to the forecasting
                                                                              process?
co-agent individual groups on whether or not the side of the
average answer was correct. For games in which the average               2.   When present, did the co-agents help the group arrive at
answer was too close to 0, no pick was recorded, and appears as               satisfactory predictions?
a tie in the table below. A tie was also recorded for Over/Under         3.   Did the co-agents provide useful information?
forecast games in which the total number of runs scored equaled
the benchmark.                                                           4.   Were the co-agent’s contributions timely?

       Table 4: Raw accuracy of Co-agent and Human-only groups           5.   Do you think business teams will want to include co-agents as
                                                                              part of their forecasting processes?
 Question         Room         Record      Accuracy       95%
                                                                         6.   When do you think your groups made their smartest forecasts
 Type             Type         (W-L-T)     (exp. acc.)    CI                  today, with or without co-agents?
 A/B Teams        Co-agent     42-13-3     76.4%          (63.0%,
                                                                          Fig. 4 shows the proportion of “Yes” responses to each
                  Support                  (56.2%)        86.8%)
                                                                      question and a 95% Confidence Interval for the true proportion
 A/B Teams        Human-       33-22-3     60.0%          (45.9%,     of human participants who would agree with the statement under
                  only                     (55.1%)        73.0%)      similar conditions. Statistical significance at the 5% level was
 Over/Under       Co-agent     21-30-8     41.2%          (27.6%,     observed for all six questions, showing that the proactive co-
                  Support                  (50.6%)        55.8%)      agents were perceived as valuable to discussion. Over 80% of
                                                                      respondents agreed that co-agents provided useful and timely
 Over/Under       Human-       22-27-10    44.9%          (30.7%,     contributions to conversation and helped the group reach better
                  only                     (52.8%)        59.8%)      forecasts. Additionally, 89% of respondents indicated that
 All              Co-agent     63-43-11    59.4%          (49.5%,     enterprise teams will want to use co-agents in forecasting tasks.
                  Support                  (53.5%)        68.9%)
                                                                          And finally, 77% of respondents believed their predictions
 All              Human-       59-43-13    52.9%          (42.8%,     were better with the co-agent than without. These subjective
                  only                     (53.6%)        62.8%)      results support the quantitative findings above. Specifically,
                                                                      forecasting teams not only improved their predictive accuracy
                                                                      objectively, but also reported statistically significant subjective
   Both the co-agent and human-only groups were more                  impressions that co-agents drove smarter forecasts than without.
accurate on the A/B Teams forecasts than the Over/Under
                                                                             groups to 76.4% in co-agent-supported groups (p=0.050).
                                                                             Furthermore, the co-agent groups performed significantly
                                                                             better than the expected accuracy based on the documented
                                                                             Vegas odds for each MLB game (p=0.002).
                                                                      III. Limitations in Over/Under Predictions: The participation
                                                                           of co-agents did not provide a statistically significant impact
                                                                           forecasting accuracy when tested in Over/Under questions.
                                                                           For these questions, the human participants had low raw
                                                                           accuracy (45%), suggesting they were largely guessing at the
                                                                           outcome. The lack of sufficient baseline skill on the task at
                                                                           hand likely limited the potential impact that co-agents could
                                                                           have on this particular task. For such situations, it may have
                                                                           been desirable for the co-agent to provide higher-level
     Figure 4: Subjective Impressions of Co-agent Effectiveness            support, suggesting forecasting strategies for Over/Under in
                                                                           addition to providing raw informational assets.
All six questions were found to have statistically significantly
                                                                      IV. Human Acceptance of Agentic Team Members: In
higher than 50% agreement (p<0.001), demonstrating that co-
                                                                          addition to finding the contributions of the proactive agents
agents are seen as beneficial to team forecasting by human
                                                                          as timely and useful, post-session surveys indicated that 77%
participants.
                                                                          of participants felt that the presence of co-agents made their
                       V.     CONCLUSIONS                                 forecasts stronger.
    This study assessed the impact of proactive "scouting" co-         Ultimately, this empirical study provides strong evidence that
agents on groupwise conversational forecasting among small             proactive scouting agents can significantly boost human
human teams. These conversational agents were designed to: (i)         forecasting accuracy and augment collective intelligence during
autonomously monitor ongoing discussions among human                   real-time group meetings. In addition, subjective feedback from
teams in real-time, (ii) identify informational gaps in the group      the participants indicated overwhelmingly positive reactions to
deliberation, (iii) search for responsive content that is likely to    the participation of co-agents, However, this improvement is
address the gap and thus ensure the team is better informed on         highly dependent on baseline competence; proactive co-agents
issues relevant to the forecast, and (iv) interject the acquired       are most effective at enhancing human decision-making when
information as natural dialog within the groupwise conversation,       both the human participants and the agents already possess a
expressed within timing that conforms to human groupwise               solid foundation of domain knowledge and baseline forecasting
etiquette. The findings demonstrate that proactive co-agents can       skill. With respect to future research, the difference in
constructively participate within groupwise deliberations among        performance between A/B Teams and Over/Under forecasts
small human teams without disrupting conversation flow or              raises interesting questions. Future studies of co-agents on
disturbing group dynamics.                                             different fields of forecasting questions can help uncover the
                                                                       effects of co-agents and where they can help teams make smarter
    Specifically, the co-agents, when added to human teams of          decisions. With co-agents searching the internet in real-time to
four members, accounted for 18% of the total conversation              converse in real-time by providing reasoning, improvements
while human participation rates remained unchanged with or             could also be made to better analyze resources used and make
without co-agents. In addition, post-session surveys (N=116)           effective suggestions.
revealed that 82% of human participants reported that the
contributions of the co-agents “were timely” within the                                           ACKNOWLEDGEMENTS
conversation and 88% of participants reported that the
                                                                       This study was conducted using the Thinkscape® platform and
contributions “contained useful information.” This suggests that
                                                                       the (Co)agents™ infrastructure from Unanimous AI.
co-agents were perceived as well integrated into the discussion
as digital co-workers that provided value.                                                              REFERENCES
    Regarding predictive performance in the conversational             [1]    R. Fildes and P. Goodwin, "Against your better judgment? How
forecasting task, the study yielded the following key outcomes                organizations can improve their use of management judgment in
                                                                              forecasting," Interfaces, vol. 37, no. 6, pp. 570–576, Nov.–Dec. 2007, doi:
regarding the impact of scouting co-agents:                                   10.1287/inte.1070.0309.
I. Significant Improvement in Winner Predictions: Across               [2]    Woolley, A. W., Chabris, C. F., Pentland, A., Hashmi, N., & Malone, T.
   58 groupwise forecasts of the winning team (A/B Teams),                    W. (2010). "Evidence for a Collective Intelligence Factor in the
                                                                              Performance of Human Groups." Science, 330(6004), 686–688.
   the presence of a scouting co-agent significantly increased
                                                                       [3]    J. Surowiecki, The Wisdom of Crowds. New York, NY, USA:
   forecasting accuracy, reducing the mean absolute error by                  Doubleday, 2004.
   25% (p=0.006). This demonstrates that proactive scouting
                                                                       [4]    L. Rosenberg, ‘Collective Superintelligence: Enabling Real-Time
   agents can significantly assist human forecasting teams                    Conversational Deliberations among Humans and AI Agents at
   during real-time groupwise deliberations.                                  Unprecedented Scale’. In Foundations and Frontiers in Decision Science,
                                                                              edited by Dakshina Ranjan Kisku. Rijeka: IntechOpen, 2025.
II. Increased Raw Accuracy: For these A/B Team forecasts,                     https://doi.org/10.5772/intechopen.1010201
    raw predictive accuracy jumped from 60.0% in human-only
[5]   US Patent Doc 20250141820. Methods and systems for AI-facilitated            [10] L. Rosenberg, H. Schumann, C. Dishop, G. Willcox, A. Woolley, and G.
      conversations among synchronous and asynchronous human participants               Mani. "Conversational swarms of humans and AI agents enable hybrid
[6]   US Patent Doc 20250016124. Methods and systems for enabling large-                collaborative decision-making." In 2024 IEEE 15th Annual Ubiquitous
      scale conversational deliberations among human groups and ai-powered              Computing, Electronics & Mobile Communication Conf. (UEMCON),
      conversational agents.                                                            pp. 257-263. IEEE, 2024 10.1109/UEMCON62879.2024.10754763
[7]   Kim J, Choi J, Chay W, Kyung D, Kwon Y, Jo Y, Choi E. Propersim:             [11] "Types of sports bets explained: Complete guide to all betting types,"
      Developing proactive and personalized ai assistants through user-assistant        Topend Sports, Dec. 2025. [Accessed: Sep. 6, 2026]. [Online]. Available:
      simulation. InInternational Conference on Learning Representations 2026           https://www.topendsports.com/betting-guides/betting-types.htm.
      Apr 20 (Vol. 2026, pp. 110843-110873).
[8]   I. Dai, L.M., van Swol. Who performs better? Exploring the role of
      generative AI in creativity and brainstorming. Computers in Human
      Behavior: Artificial Humans. March 20, 2026.
[9]   L. B. Rosenberg, G. Willcox, and H. Schumann (2024) "Systems and
      methods for optimized group brainstorming among human groups and AI
      agents," WIPO Patent WO2026085485A1
