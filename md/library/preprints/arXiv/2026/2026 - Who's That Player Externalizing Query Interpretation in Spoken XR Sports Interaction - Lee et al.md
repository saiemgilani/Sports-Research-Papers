<!-- source: library/preprints/arXiv/2026/2026 - Who's That Player Externalizing Query Interpretation in Spoken XR Sports Interaction - Lee et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.00876 -->
<!-- authors: Chunggi Lee; Tica Lin; Yalong Yang; Hanspeter Pfister -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Who's That Player?: Externalizing Query Interpretation in Spoken XR Sports Interaction

                                               © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
                                               Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/


                                            Who’s That Player?: Externalizing Query Interpretation in Spoken
                                                                 XR Sports Interaction
                                                                               Chunggi Lee   , Tica Lin      , Yalong Yang           , and Hanspeter Pfister

                                                 Temporal                                                                                                            Baseline: answer only
                                                Ambiguous time window
                                                “Show me that again”                                                                                                   “Pavard passed to Coman”



                                                 Metric                                                                                                              Ours: answer + evidence
                                                Unspecified measure
                                                “How well is Jamal playing?”                                                                                         Shows how it understood you




                                                 Referential                                                                                                         ① Ambiguous speech
                                                Multiple candidates                                                                                                  User ask underspecified query
                                                “Who passed it to him?”


                                                                                                                                                                     ② Externalization
                                                 Spatial                                                                                                             System shows its interpretation
                                                Unclear region on pitch
                                                “What about over there?”
arXiv:2608.00876v1 [cs.HC] 1 Aug 2026




                                                                                                                                                                     ③     Inspect & repair
                                                                                                                                                                         User corrects if needed



                                               Figure 1: Our XR soccer viewing system externalizes the system’s interpretation of ambiguous spoken queries. (Left) Four ambiguity
                                               types, each visualized as situated cues within the scene. (Center) The system externalizes its interpretation through spatially anchored
                                               visual cues and analytic views. (Right) Users can inspect system assumptions and repair mismatched interpretations.

                                               Abstract—XR sports viewing enables spectators to follow play from immersive, spatially anchored perspectives while accessing
                                               contextual analytics directly within the scene. In such settings, speech offers a practical interaction modality because text entry and
                                               menu navigation can interrupt attention during fast-paced gameplay. However, spoken queries are often underspecified: viewers
                                               may omit which player, time period, field location, or metric they intend. When systems resolve these ambiguities implicitly, their
                                               assumptions remain hidden, making misinterpretations difficult to notice and correct (repair). We investigate how externalizing a
                                               system’s interpretation of spoken queries can support inspection and correction of such misunderstandings in XR sports viewing.
                                               Through a formative study, we identified four recurring ambiguity types (referential, spatial, temporal, and metric) that characterize
                                               ambiguous spoken queries in this context. We develop a design space that organizes externalization along three dimensions (ambiguity
                                               type, interpretation state, externalization strategy) and instantiate it in an interactive XR soccer viewing system that combines situated
                                               visual cues with supporting analytic views. A within-subjects user study (N=16) comparing externalized interpretation against a
                                               voice-only baseline reveals that externalization is associated with higher inspectability on most measured dimensions and increased
                                               explicit repair language overall. However, repair occurred in only 38% of misaligned externalization trials, and this visibility-action gap
                                               varied by ambiguity type, indicating that transparency and correction affordance are orthogonal design axes.
                                               Index Terms—Extended reality (XR), sports analytics, speech interaction, situated visualization




                                        1   I NTRODUCTION
                                        Sports viewing is one of the most pervasive forms of media consump-                 interaction modality: mid-air text entry is slow and error-prone [26, 28],
                                        tion worldwide [19]. As advances in sensing and tracking technologies               sustained gestural interaction can cause physical fatigue [21, 24], and
                                        have made fine-grained match data increasingly available [3], growing               both alternatives require viewers to divert visual attention from the
                                        research interest has turned to designing richer, more analytic viewing             ongoing game. As natural language interaction gains traction in XR
                                        experiences that go beyond passive spectatorship [8, 33, 61]. XR sports             environments through LLM-powered agents [6,56], speech is becoming
                                        viewing enables spectators to follow play from immersive, spatially                 an increasingly viable modality for accessing contextual information
                                        anchored perspectives while accessing contextual analytics directly                 during immersive viewing.
                                        within the scene [38, 39, 42], where player statistics, match data, and
                                        multiple analytic views can be spatially anchored within the three-                    However, spoken queries in this context are often imprecise. Sports
                                        dimensional environment. In such settings, speech offers a practical                viewing is fast-paced and cognitively demanding: viewers must track
                                                                                                                            multiple players, follow evolving play, and react to events, leaving
                                                                                                                            limited capacity to formulate detailed queries. Unlike formal analytic
                                        • Chunggi Lee and Hanspeter Pfister are with Harvard University. E-mail:            settings where users can deliberate over query construction, viewers
                                          {chunggi_lee, pfister}@g.harvard.edu.                                             tend to produce short, context-dependent utterances that omit which
                                        • Tica Lin is with Dolby Laboratories. E-mail: mlin@g.harvard.edu.                  player, time period, field location, or metric they intend, asking ques-
                                        • Yalong Yang is with Georgia Tech. E-mail: yalong.yang@gatech.edu.                 tions like “Who’s that player?” or “Show me that play again.” While
                                        Manuscript received xx xxx. 202x; accepted xx xxx. 202x. Date of Publication        ambiguity is a property of natural language [46, 54], interpretation in
                                        xx xxx. 202x; date of current version xx xxx. 202x. For information on              situated immersive environments depends strongly on visual context,
                                        obtaining reprints of this article, please send e-mail to: reprints@ieee.org.       spatial reference, and conversational history [55], making sports view-
                                        Digital Object Identifier: xx.xxxx/TVCG.202x.xxxxxxx                                ing a particularly demanding case: games involve multiple moving

                                                                                                                        1

entities, rapidly changing events, and frequent shifts in attention.                Sec 3. Formative study           Sec 4-5. Design & System         Sec 6-7. Evaluation

   Multimodal approaches (e.g., combining speech with eye gaze [36]                 Commercial App Survey                  Design space              Within-subjects study
or pointing [35]) can help disambiguate references, but offer limited                    9 XR Sports apps                  3 dimensions                N=16, 2 conditions
support when multiple entities overlap spatially or when context shifts                           +                                +                             +
rapidly. Even with such additional modalities, aspects of query am-                 Speech query collection                XR Prototype               Behavioral + subjective
biguity beyond referent resolution, such as temporal scope, analytic                5 participants, 215 utterances    4 representative cases         + qualitative measures
framing, and comparison targets, often remain unspecified [54]. When
systems resolve these ambiguities implicitly, their assumptions remain                 4 ambiguity types             Externalization design           Empirical findings
hidden, and users receive only the final answer without visibility into             Identify what is ambiguous        Characterize externalization    Visibility vs. correction

the interpretation process [17, 40]. Prior work on ambiguous speech
in interactive systems has primarily emphasized disambiguation accu-               Figure 2: Overview of our three-stage research process. Ambiguity types
racy, using context, multimodal signals, or clarification to infer user            identified in the formative study informed the design space and system,
intent [27,35,36,55]. Less attention has been given to how the system’s            which were then evaluated in a controlled user study.
chosen interpretation is exposed to users once it commits to one [17,40].
In XR sports viewing, this distinction is consequential: viewers must              soccer viewing system across four cases. Third, we provide empirical
judge whether the system understood them correctly while play contin-              evidence that transparency and correction affordance are orthogonal
ues and attention remains on the scene. We therefore treat ambiguity               design axes: externalization supported higher inspectability and more
not only as a system-side inference problem, but as a user-facing inter-           repair language than the voice-only baseline, yet repair occurred in
action problem in which a system’s inferred referent, temporal framing,            only 38% of misaligned trials, with the gap varying by ambiguity type
or analytical scope must be made available for inspection and correc-              in ways that indicate correction cost, not transparency quality, as the
tion. XR sports viewing remains particularly challenging in this regard            binding constraint.
because rapidly changing game states, overlapping entities, and divided
viewer attention make it difficult both for systems to resolve ambiguity           2     R ELATED W ORK
correctly and for users to notice when they have not.
                                                                                   2.1     Interactive Sports Spectating and Analytics
   We investigate how externalizing a system’s interpretation of am-
biguous spoken queries can support inspection and correction in XR                 Prior work has explored interactive systems for sports spectating, ques-
sports viewing. Rather than treating externalization as a generic expla-           tion answering, and analytic support across conversational, video, and
nation panel or candidate list, we define it as a situated visualization           immersive settings. For example, GameBot supports conversational
process: representing the system’s inferred player, field region, time             access to sports statistics [62] and GameViews presents in-game box
window, metric, or comparison target in relation to the reconstructed              scores through interactive visualizations [61]. XRSpectator augments
match scene and associated analytic views, so that viewers can verify              immersive spectating with situated visual information [42], ARSpecta-
and repair the system’s understanding while play continues. Our re-                tor explores mobile AR overlays for sports events [64], and Stats on-site
search proceeds in three stages (Fig. 2). First, through a formative study         proposes a framework for situated visualization approaches for on-site
in which participants watched soccer clips and spoke questions aloud,              sports spectating [65]. More recent systems embed visualizations di-
we identified four recurring ambiguity types (referential, spatial, tem-           rectly into sports video: iBall uses gaze-moderated visualizations to
poral, and metric) that characterize what remains underspecified in                reduce visual clutter in basketball [63], and VisCommentator augments
spoken queries. Second, we developed a design space for externalizing              sports videos with automated visual commentary [8]. Sportify com-
query interpretations and instantiated it in an interactive XR soccer              bines question answering with embedded visualizations and personified
viewing system combining situated visual cues with analytic views                  narratives [33], and AiCommentator integrates conversational interac-
across four cases (identity resolution, spatial clarification, performance         tion with embedded visualization for football broadcasts [1].
comparison, and moment retrieval). Third, we evaluated the system                     Beyond spectating-focused systems, broader efforts in immersive
through a within-subjects user study (N = 16) comparing externalized               sports analytics have explored coaching and tactical analysis [9, 11, 38],
interpretation against speech-only interaction. Using reconstructed                LLM-driven tactic exploration and player scouting [7, 41], visual ana-
match data [33, 39, 63], participants viewed reconstructed plays across            lytics for player and team evaluation [16, 43, 59], as well as injury risk
both correctly interpreted and deliberately misaligned trials.                     assessment and inclusive sports experiences [32, 52]. While these sys-
   Our empirical finding is a visibility-action gap: externalization made          tems demonstrate the value of embedding analytic information within
system assumptions more inspectable, but visible assumptions did not               sports contexts, they rely primarily on menu-driven or direct manipu-
reliably translate into corrective action. To examine repair behavior              lation interfaces. With the growing adoption of LLM-based agents in
under controlled conditions, we included both aligned trials (system in-           XR environments [6, 56], natural language interaction is becoming an
terpretation matches intent) and deliberately misaligned trials (shifted to        increasingly prominent modality for accessing sports data, as demon-
a plausible but non-primary reading), ensuring that misaligned interpre-           strated by conversational and question-answering sports systems [1,33].
tations were reliably present across all four ambiguity types. Notably,            However, the user experience challenges that arise when spoken queries
in aligned trials, referential externalization was accompanied by active           are ambiguous or underspecified remain largely unaddressed in sports
verification rather than passive acceptance, consistent with grounding             viewing. Our work builds on this setting but focuses on ambiguity in
theory that visible commitments invite ratification [12]. At the same              spoken interaction during XR sports viewing, examining how under-
time, we observed a 62% gap between externalized visibility and cor-               specified queries leave reference, time, or comparison intent unresolved,
rective action in misaligned trials: the system surfaced its assumptions,          and how the resulting system interpretation can be made inspectable.
but participants often did not correct them, particularly when repair re-
quired precise verbal specification. These findings suggest that making            2.2 Ambiguity and Grounding in Speech-Based Interaction
system assumptions visible is necessary but not sufficient for effective           Ambiguity is a recurring property of speech-based interaction, espe-
correction, and that future designs should pair externalization with               cially when users produce short or underspecified utterances, where the
lower-cost correction pathways to close the gap between noticing and               intended referent, temporal scope, or comparison target may remain
acting.                                                                            unclear and multiple interpretations may be plausible for the same ut-
   First, we frame ambiguity in speech-driven XR sports viewing as a               terance [12]. Prior work has studied this problem from both interaction
situated interpretation problem, grounded in a formative study identify-           and modeling perspectives, including voice query clarification [27],
ing four recurring ambiguity types. Second, we develop a design space              underspecified language in interactive analysis [54], and ambiguous
for externalizing interpretation commitments through visual and ana-               open-domain questions that admit multiple plausible answers [18, 46].
lytic representations, organized along three dimensions (ambiguity type,           In the context of natural language interfaces for data visualization, sys-
interpretation state, externalization strategy), and instantiate it in an XR       tems such as DataTone [17] and XNLI [15] have shown that making

                                                                               2

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
system decisions visible can support user correction behavior, while            none of the surveyed applications support it. To understand how view-
Liu et al. [40] show that LLMs often commit to a single interpretation          ers formulate spoken queries in XR sports viewing and what challenges
without acknowledging alternatives. These challenges are compounded             arise for system interpretation, we conducted a formative study with
in situated environments where interpretation depends on visual context,        five participants.
spatial reference, and conversational history.
   Prior approaches address ambiguity through mediation [14], mixed-            3.2   Study Setup
initiative interfaces [23], clarification dialogues [17, 44], and multi-        Participants. We recruited five participants (N=5: 4 male, 1 female),
modal grounding via gaze or pointing [35, 36]. However, even when               all aged between 25 and 34 years old. Participants reported diverse
additional modalities are available, ambiguity may still remain: gaze           levels of soccer engagement: viewing frequency ranged from a few
may indicate a region rather than a single player, and pointing may             times a year to very frequently, and they rated their soccer knowledge
underspecify the intended target among nearby or overlapped entities.           relatively high (M = 5.4, SD = 0.9 on a 7-point scale). This range
Most prior work focuses on preventing or resolving ambiguity before             reflects our target population of casual to moderately engaged viewers.
the system acts [55], which is effective when user intent can be antic-         Two participants had prior experience with AR/VR devices (e.g., Meta
ipated. In fast-paced viewing contexts, however, users often produce            Quest, Apple Vision Pro), while three had not. The study was approved
spontaneous queries whose ambiguity only becomes apparent after the             by Harvard University’s IRB (Protocol No. IRB25-0906), and all
system responds. Our work addresses what happens after the system               participants provided informed consent.
commits to an interpretation, making that interpretation visible so users          Setup. Following the spatial layout patterns observed in Sec 3.1, we
can inspect and correct it in a context where rapidly changing events and       set up a viewing environment with a main video feed in the center, a
shifting attention make spoken queries especially context-dependent.            tabletop display below for the game overview, and information panels
                                                                                on either side for game and player details( Figure 1). For this formative
2.3 Explainable AI and Interpretation Transparency                              study, we used only the basic voice pipeline (speech-to-text, context
Transparent and interpretable AI research emphasizes making system              builder, and LLM response generation in Figure 5), without the ambi-
reasoning visible to users [10, 22, 37]. Chromik and Butz [10] argue            guity handler or visual externalization, which were developed based on
that effective explanations must be tailored to the user’s task context         findings from this study. Participants interacted via push-to-talk: press-
rather than presented as generic outputs. Findings on whether trans-            ing and holding the “B” button on the controller initiated recording, and
parency improves human-AI collaboration are mixed: explanations                 releasing it triggered speech-to-text conversion. This ensured reliable
do not consistently improve decision accuracy [29] or team perfor-              segmentation of individual utterances and avoided latency issues from
mance [2], cognitive forcing functions can reduce overreliance [5], and         continuous recognition. All transcribed utterances were logged.
visible AI outputs can anchor users to initial interpretations even when           Procedure. Each session lasted 40–60 minutes and consisted of
errors are present [50]. Vasconcelos et al. [57] show that explanations         three phases: a demographic pre-survey, a video-viewing and question-
can reduce overreliance under certain conditions, suggesting the effect         asking task, and a follow-up interview. In the main task, participants
depends on presentation context.                                                watched five short clips (∼30s each), each depicting a distinct match
    Recent work has begun translating these insights into AR and XR.            situation (e.g., a goal, a foul, a set piece). To keep questions relevant
Xu et al. [60] propose XAIR, a framework addressing when, what, and             to match context, we structured the elicitation around common ques-
how to present AI explanations in AR, and Maathuis et al. [45] survey           tion categories from prior sports-viewing research, such as identifying
the broader integration of XAI methods in XR systems, identifying               players, retrieving statistics, comparing performance, and replaying
transparency of AI reasoning as a key open challenge across application         moments [19, 33, 39, 63]. For each clip, we provided two scenario
domains. However, both focus primarily on explaining why a system               descriptions (e.g., “You’re curious how the goal scorer’s performance
produced a given output, such as why an item was recommended                    compares to the other attackers.”), followed by free questioning. Par-
or an object was recognized. In speech-driven sports viewing, the               ticipants then watched a longer segment (∼4 min) of continuous play
transparency challenge is different: users need to see not why the              and asked questions freely throughout. We collected 215 utterances
system chose a response, but how it interpreted their query, including          (M=43 per participant).
which entity it selected, what time window it assumed, and what scope              Data Analysis. We reviewed and cleaned the transcribed utterances,
it inferred. We examine how users inspect and act on such interpretation        then analyzed them using a Grounded Theory approach [13, 48]. The
cues embedded within an XR viewing context.                                     two researchers first open-coded the full set of utterances to identify
                                                                                what aspect of each query remained underspecified. During the pro-
3 F ORMATIVE S TUDY                                                             cess of comparing and merging similar codes, prior work on dialogue
To inform our system design, we first reviewed commercially available           grounding [12] and ambiguity or underspecification in visualization
XR sports-viewing applications as contextual motivation, then con-              NLIs [17, 54] informed how we refined the codebook. The final code-
ducted a formative study in which five participants watched soccer clips        book included category definitions and examples. The same two re-
and spoke questions aloud. Following prior formative-study-driven HCI           searchers independently coded each utterance as one of four ambiguity
work, we organize this section into study setup and findings [34, 39].          types (Referential, Temporal, Metric, Spatial), Out-of-frame (outside
                                                                                the ambiguity taxonomy), or None (no ambiguity). Of the 215 utter-
3.1 XR Sports Viewing App Layout and Interaction Analysis                       ances, 207 were in agreement (96.3%), yielding Cohen’s κ = 0.952,
To understand what interaction modalities and information layouts cur-          indicating almost perfect inter-rater reliability [31]. The remaining 8
rent XR sports viewing products offer, we surveyed nine commercial              disagreements were resolved through discussion.
applications across Apple Vision Pro, Meta Quest, and web-based plat-
forms, covering seven sports (see supplementary material for details).          3.3   Findings on Ambiguity in Spoken Queries
We selected commercially available XR/immersive sports-viewing ap-              Of the 215 utterances, 25 were classified as None (no ambiguity) and
plications across major platforms and sports, and coded public materials        41 as Out-of-frame (outside the ambiguity taxonomy, described below).
for layout, supporting panels, alternate views, tabletop content, and           Both were excluded from analysis. The remaining 149 utterances
input modalities. Across all applications, a consistent layout emerged:         exhibited one of four ambiguity types. The most frequent was Metric
a central main video view flanked by supporting panels for statistics,          (n = 66, 30.7%), followed by Referential (n = 56, 26.0%), Temporal
player profiles, rankings, or alternate camera angles, with some apps           (n = 21, 9.8%), and Spatial (n = 6, 2.8%). Rather than fully specifying
adding a tabletop surface for secondary content (e.g., ESPN for bas-            who, when, where, or what metric they intended, participants produced
ketball). However, the information in these panels is pre-configured            short, context-dependent utterances whose interpretation depended on
or menu-driven, limiting users to browsing fixed categories rather than         the current scene, prior discourse, and inferred viewing focus.
requesting what they need in the moment. Speech offers a practical                 Metric Ambiguity (n = 66, 30.7%). Metric ambiguity was the most
modality for such on-demand querying during immersive viewing, yet              prevalent type, occurring when participants implied a need for statis-

                                                                            3

                                                                                                 Interpretation
tical or comparative information without specifying the exact metric,
                                                                                  Ambiguity           State                     Externalization Strategy (How)
comparison target, or evaluation criterion. “How did the player’s per-
                                                                                    (What)           (Why)        Operations Placement     Targets    Primitives
formance compare to Son?” left open which metric (e.g., goals, assists,
pass accuracy) should be compared. Users may have had a particular
metric in mind but did not specify it, or may not have known which
                                                                                   Referential    Alternatives    Emphasize   Situated     Objects       Line
metrics were available. Other examples included “Please compare the
stats of the attackers of each team” and “Player 11 in black uniform, is
he good?”, where the scope and type of statistics were not explicit.
                                                                                    Temporal        Context        Explain    Multi-view    Stats        Area
   Referential Ambiguity (n = 56, 26.0%). Referential ambiguity
arose when the intended referent (e.g., a specific player, team, or event)
was underspecified, often when multiple entities were simultaneously
visible or recently mentioned. For example, “Who passed the ball to                  Metric        Confidence      Compare     Overlay     Timeline    Volume
the player in the middle?” becomes problematic when multiple passes
occurred in quick succession. Similarly, “Who’s the midfielder? The
one in the black uniform” or “What about the other one?” could refer                 Spatial         Scope           Link                               Panel
to multiple entities on the field, making it difficult for the system to
determine the intended target from speech alone.                                  Figure 3: Design space of externalizing ambiguous speech in XR sports
   Temporal Ambiguity (n = 21, 9.8%). Temporal ambiguity occurred                 viewing. The figure organizes the design space into ambiguity types,
when the intended time window or moment was unclear, particularly                 interpretation state, and externalization strategy.
in replay-related requests. “Please replay the foul situation again” is
ambiguous both in which foul it refers to when multiple fouls occurred,
                                                                                  outside the current scope. Building on the ambiguity types identified
and in where the replay should begin (the initial contact, the build-up, or
                                                                                  in our formative study (Sec 3.3), our design contribution lies less in
the referee’s decision). Similarly, “Summarize what just happened” left
                                                                                  defining these types themselves, which parallel established categories
ambiguous whether the user meant the last few seconds, the most recent
                                                                                  in dialogue systems and NLP [12, 46, 54], and more in identifying what
play, or a longer sequence. This type was salient in sports contexts
                                                                                  aspects of a system’s committed interpretation can be externalized.
where multiple similar events occur throughout a match.
                                                                                  Prior work on speech disambiguation has largely focused on resolving
   Spatial Ambiguity (n = 6, 2.8%). Spatial ambiguity, though rare,
                                                                                  ambiguity before the system acts. Our framework instead addresses
arose when questions depended on spatial relations not fully specified
                                                                                  what to reveal after the system commits to one reading, shifting the de-
in speech. “Why did the opponent foul in that area?” leaves unclear
                                                                                  sign challenge from preventing ambiguity to making post-commitment
which region “that area” refers to. “Isn’t the position where the blue
                                                                                  interpretations transparent. We organize our design space along three
player received the ball offside?” requires knowledge of the exact
                                                                                  dimensions: the ambiguity type, which characterizes what remains
spatial layout at the moment of the pass. The low frequency suggests
                                                                                  underspecified in the user’s query, the interpretation state, which
participants relied less on spatial descriptions, because spatial relations
                                                                                  identifies why the system’s interpretation warrants externalization, and
in sports are inherently dynamic and difficult to articulate verbally.
                                                                                  the externalization strategy, which draws on situated and XR visu-
   Out-of-frame Utterances (n = 41, 19.1%). A notable portion of                  alization design [42, 60] to specify how to present it within the XR
utterances fell outside our ambiguity taxonomy because they did not               environment (Fig. 3).
target factual, retrievable match information. These fell into three
subcategories: (1) tactical reasoning (e.g., “What are the advantages of
                                                                                  4.1    Ambiguity Types
that formation?”), (2) rule inquiries (e.g., “I wonder what the standard
of yellow and red cards is in FIFA”), and (3) what-if or hypothetical             Our design space builds on the four ambiguity types identified in the
questions (e.g., “If you were the coach, what kind of feedback would              formative study (Section 3.3): Referential (which entity?), Temporal
you give?”). While these represent legitimate user needs, they require            (which moment?), Metric (which statistic?), and Spatial (which re-
subjective judgment or reasoning beyond observable match data. Their              gion?). Each type describes a distinct dimension that may remain
prevalence highlights that speech-driven sports-viewing systems must              underspecified in a user’s spoken query, aligning with prior work on
not only handle ambiguous factual queries but also gracefully manage              dialogue grounding, ambiguous questions, and underspecified natural-
requests extending into opinion, speculation, and domain reasoning.               language interaction [12, 46, 54]. In the following, we describe how our
   Taken together, these findings suggest that ambiguity in speech-               system detects and resolves each type.
driven sports viewing often stems from underspecified reference, metric,
time, and space rather than recognition errors. These four ambiguity              4.2    Interpretation State to Externalize
types informed the design space presented in the next section.                    When a system interprets an ambiguous spoken query, several condi-
   User Feedback for Design. Formative study participants (FP1–FP5)               tions make that interpretation worth surfacing. Following prior NLI
provided feedback on addressing these ambiguities. For referential                work on exposing ambiguity and system decisions for user correc-
queries, FP1 and FP3 suggested displaying player names or candidate               tion [15, 17], our framework treats interpretation as something that can
indicators directly on players in the 3D scene to resolve who was being           be externalized through embedded visualizations in XR rather than
referred to. For temporal queries, FP4 noted that specifying a moment             as a hidden step that produces a final answer: the system may have
was difficult when events occurred in close succession, and suggested             considered other candidates, relied on contextual assumptions, com-
that seeing an event sequence would help. For metric queries, FP2                 mitted with varying confidence, or assumed a scope. Each represents
observed that asking about statistics without specifying the time frame           a reason why the interpretation warrants externalization. We identify
(e.g., this match vs. this season) produced answers that felt incorrect,          four corresponding forms of interpretation state: alternatives, context,
even though the system had made a plausible assumption, revealing                 confidence, and scope.
that participants were often unaware of their own scope ambiguity.                   Alternatives. A system may identify multiple plausible interpreta-
These observations informed our externalization designs: in-situ player           tions of the same query, such as several candidate referents. External-
badges for referential cases, timeline thumbnail sequences for temporal           izing alternatives can help users inspect what the system considered
cases, and explicit scope panels for metric cases.                                possible rather than only seeing the final interpretation. For example,
                                                                                  when a user asks “Who’s the midfielder?” and multiple midfielders are
4   D ESIGN S PACE                                                                on the field, the system may surface the top candidates it considered,
Our design space focuses on factual, match-relevant queries (i.e., those          allowing the user to select the intended one. Even when the system’s
classified as Referential, Temporal, Metric, or Spatial in our formative          top-ranked interpretation is incorrect, presenting alternatives gives users
study), while Out-of-frame utterances and non-ambiguous queries fall              a path to recover the intended answer without reformulating their query.

                                                                              4

        © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
        Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
   (a) Referential                             (b) Spatial                                   (c) Metric




                                                                                                                                "Is he getting better?"
                                                                                              (d) Temporal



        "Who missed that?"                    " Where's the open space?"                                                       "Show me that again"

 Figure 4: Four representative externalization cases: (a) referential with candidate badges, (b) spatial with zone overlays, (c) metric with scope panel,
 and (d) temporal with timeline thumbnails. Each illustrates how the system surfaces its interpretation within the viewing environment.

     Context. Context represents the basis on which the system selects its        showing different metrics or scopes for the user to evaluate. Link estab-
 interpretation. Interpretation often depends on contextual assumptions,          lishes visual connections between related entities, such as connecting a
 including the user’s previous questions in the conversation, the current         player to their associated event.
 game state tracked by the system (e.g., player positions, ball location,            Placement. Placement describes where in the XR environment the
 ongoing events), or the active replay segment. Externalizing context             externalization is rendered. We identify three placement strategies:
 can help users understand why a particular interpretation was selected.          Situated places visualizations directly on or near an entity in the scene,
 In spatial clarification, for example, the system may interpret “Why did         such as attaching an information panel above a player that follows their
 they foul in that area?” based on tracked player and ball positions at           position. Multi-view places information in a separate, fixed region of
 the time of the foul, and surface which region it inferred so the user           the XR environment, such as a side panel or tabletop display that per-
 can confirm or redirect. In moment retrieval, the system may interpret           sists independently of the video content. Overlay renders information
“Please replay the foul” as referring to the most recent foul based on            spanning a broader region, such as displaying event markers along a
 recency in the event timeline. Surfacing these contextual assumptions            timeline or highlighting a zone on the field.
 allows users to understand the reasoning behind the system’s selection              Targets. Targets describe what type of data the externalization
 and correct it when the wrong event or entity was chosen.                        acts upon. We identify three target types: Objects refers to entities
     Confidence. Even when a system selects one interpretation, it may            in the scene such as players, teams, or the ball, typically the focus of
 have varying confidence about whether that interpretation matches                referential and spatial queries. Stats refers to quantitative data such
 the user’s intent. Externalizing confidence is particularly relevant in          as pass accuracy or shot counts, typically the focus of metric queries.
 identity resolution, where the system must determine which entity                Timeline refers to temporal sequences or event histories within the
 the user is referring to among multiple candidates. For instance, the            match, typically the focus of temporal queries.
 system might indicate high confidence when only one player matches                  Primitives. Primitives describe the visual elements used to render
 the query, but lower confidence when several candidates are plausible.           the externalization in XR. Building on the mark taxonomy [49], which
 Making confidence visible, the system signals whether its interpretation         classifies visual marks by spatial dimensionality, we identify four primi-
 is reliable, inviting the user to confirm or correct if needed.                  tives adapted for XR environments: Line (1D) uses linear marks such as
     Scope. While context determines which interpretation the system              arrows or trajectories to indicate direction, movement, or relationships.
 selected, scope determines how much of the response is presented. A              Area (2D) uses two-dimensional regions such as highlights or shaded
 query may be ambiguous in both the unit of analysis and the range                surfaces to indicate spatial extent or emphasis. Volume (3D) uses three-
 of data considered. In performance comparison, scope operates along              dimensional shapes or bounded regions to enclose or emphasize objects.
 two dimensions: who is being analyzed (e.g., an individual player, a             Panel uses flat information displays such as stat cards or comparison
 positional group, or an entire team) and what range of data is considered        tables, serving as a compound container for text and data.
 (e.g., this match, the current season, or career statistics). For example,
“How is he doing?” leaves both dimensions open, and the system may
 surface its assumed unit and time range so the user can adjust. In               4.4    Mapping Ambiguity Types to Externalization Design
 moment retrieval, scope determines the temporal extent of the replay,            To clarify the scope of the design space, we present it as an organizing
 such as whether to show only the key action or include the surrounding           framework for representative instantiations, rather than as an exhaustive
 build-up and aftermath. Surfacing the assumed scope allows users to              evaluation of all possible combinations. Figure 4 shows four repre-
 expand or narrow the system’s framing to match their intent.                     sentative and non-exhaustive implemented cases, each grounded in
                                                                                  one ambiguity type. The icons above each case indicate the selected
 4.3   Externalization Strategy                                                   design-space dimensions across ambiguity type, interpretation state,
 Given the ambiguity type and interpretation state, an externalization            and externalization strategy. Section 5.3 describes the implementation
 strategy determines how the response is presented in XR, drawing on              of these cases and their iterative refinement (Figure 6).
 situated visualization and XR explanation design [58, 60]. The design
 space covers four sub-dimensions: operations, placement, targets, and
                                                                                  5     S YSTEM
 primitives (Fig. 3).
    Operations. Operations describe the communicative function of                 To examine how system interpretations of ambiguous speech can be
 the externalization. We identify four operations: Emphasize draws the            externalized in XR sports viewing, we developed an XR soccer viewing
 user’s attention to a specific entity or region, such as highlighting the        system that combines speech-based querying, ambiguity-aware inter-
 player the system believes the user is referring to. Explain provides            pretation, and coordinated visual externalization across immersive and
 a structured account of events surrounding the selected interpretation,          supporting views (Fig. 5). Rather than returning an answer, the system
 such as overlaying a timeline showing the sequence around the selected           externalizes how it interpreted the query, allowing users to inspect
 moment. Compare presents multiple data points side by side, such as              assumptions and correct mismatches through follow-up queries.

                                                                              5

               Speech-to-                                                                                Table 2: Confusion matrix for ambiguity classification (GPT-4o, N = 215).
                               Context            LLM            Ambiguity           Visual
                  text                                                                                   Out-of-frame queries are mapped to None. Rows represent ground-truth
                               Builder      (Interpretation)      Handler        Externalization
                Module
Speech Input                                                   Referential Metric Spatial Temporal
                                                                                                         labels; columns represent predicted labels.
               Match Data      Memory                             Text-to-                                                   Ref. Temp. Metr. Spat. None Tot.
                                                                  speech             Audio
                                          Inspect & Repair        Module                                             Ref.     49     0       4      0     3      56
                                                                                                                     Temp.     1     20       0     0      0     21
                                                                                                                     Metr.     2      1      63     0      0     66
Figure 5: System pipeline for speech-driven XR sports viewing with                                                   Spat.     0      0       0     4      2     6
ambiguity-aware interpretation and visual externalization.                                                           None      4      0      12     0     50     66
               Table 1: Data types from the IDSSE dataset [3].
                                                                                                         inclusion inspectable. Badges are billboarded to face the user’s camera
Type                 Description                                                                         and staggered in height to reduce occlusion.
Position Data        x/y-coordinates of all players and the ball at 25 Hz                                   Spatial Clarification (Spatial). The system externalizes context and
Event Data           Timestamped events (passes, shots, fouls) with player and outcome                   alternatives through overlay placement using area primitives targeting
Match Metadata       Teams, players, jersey numbers, formations                                          objects. Labeled zone overlays are rendered onto the field surface,
Ball State           Per-frame possession (home/away) and play status (active/inactive)                  each demarcated with a semi-transparent area annotated with a zone
                                                                                                         label (e.g., “Left wing,” “Penalty Area”) and a ranking number, with
                                                                                                         higher-ranked zones at greater opacity. Initially, overlays displayed
5.1    Data and Scene Construction                                                                       only zone names, but pilot sessions showed this was insufficient. We
Following prior work that uses pre-recorded match data for interac-                                      added a brief contextual reason to each label (e.g., “gap on the side”)
tive sports viewing research [33, 39, 63], our system is built on the                                    to communicate the basis of the system’s spatial interpretation.
Integrated Dataset of Spatiotemporal and Event Data in Elite Soccer                                         Performance Comparison (Metric). The system externalizes the
(IDSSE) [3], a publicly available dataset covering seven German Bun-                                     assumed scope through compare operations placed in multi-view panels
desliga matches. It provides x/y trajectories for all players and the                                    using panel primitives targeting stats. The scope is shown along three
ball at 25 Hz, synchronized event annotations (passes, shots, fouls,                                     dimensions: What metric (e.g., goals, shots, passes), When the data
set pieces), and match-level metadata (Table 1). We selected two                                         is drawn from (e.g., this match, this season), and How it is measured
matches (1. FC Köln vs. FC Bayern München and VfL Bochum 1848                                            (e.g., possession, xG). Unlike conventional option menus, the panel
vs. Bayer 04 Leverkusen) for the study. The XR scene reconstructs                                        displays the system’s current interpretation with pre-selected values
player and ball movement from trajectory data, while supporting views                                    highlighted, making explicit which assumptions the system made. A
provide coordinated analytic context such as event-aligned timelines                                     header line summarizes the active interpretation (e.g., “Based on: Shots
and summary statistics.                                                                                  · This Match”) so users can verify the framing at a glance and adjust
                                                                                                         any dimension through follow-up queries.
5.2    Speech Query Processing
                                                                                                            Moment Retrieval (Temporal). The system externalizes scope and
The system accepts spoken queries during match viewing via push-to-                                      context through explain operations rendered as overlays targeting the
talk: pressing and holding a controller button initiates recording, and                                  timeline using panel primitives. A horizontal sequence of candidate
releasing it sends the audio to OpenAI Whisper for transcription. We                                     replay segments is presented, each shown as a thumbnail annotated
chose push-to-talk over continuous listening for clear utterance seg-                                    with a timestamp. Segments are ordered chronologically and numbered,
mentation and reduced latency compared to server-side voice activity                                     with the system’s selected segment emphasized via a highlighted border.
detection. The transcribed query is passed to a context builder, which                                   In early iterations, timestamps alone were insufficient to distinguish
assembles the current match state from trajectory and event data (Ta-                                    temporally close events. We addressed this by adding a contextual
ble 1): player positions at the current frame, recent events, and player                                 description to each thumbnail (e.g., “started the chance,” “delivered the
metadata. The context builder incorporates a conversation memory                                         ball”) to clarify what each segment depicts.
that retains recent query-response pairs (adjustable to multiple turns),
enabling resolution of follow-up references. The resolved interpretation                                 5.4 Implementation and Computational Evaluation
from each turn, including identified player IDs, event references, se-                                   The system was developed in Unity 6000.2.6f2 and deployed on Meta
lected metrics, and time windows, is injected into the subsequent LLM                                    Quest 3. Speech-to-text uses OpenAI Whisper via API, and ambiguity
prompt as conversation context, supporting pronominal references (e.g.,                                  classification and interpretation are handled by GPT-4o, which returns
“What about his assists?”) and references to prior events or metric                                      a structured JSON response parsed by the ambiguity handler. To re-
selections (e.g., “Was that a foul?” or “Compare their xG instead?”).                                    duce unsupported outputs, we used deterministic decoding, constrained
                                                                                                         responses to a structured JSON schema, grounded prompts in retrieved
5.3    Visual Externalization Design                                                                     match data, and parsed only supported fields for visualization. (The
When the ambiguity handler classifies a query into one of the four ambi-                                 full system prompts are provided in the supplementary material.) The
guity types, the system generates a corresponding visual externalization.                                end-to-end response latency averaged M = 2.77s (SD = 0.97s, median
Each design was developed through iterative refinement incorporating                                     = 2.58s) across all non-tutorial trials.
feedback from the formative study and pilot sessions (Figure 6).                                             To assess classification reliability, we used the 215 formative study
   Identity Resolution (Referential). The system externalizes its con-                                   utterances with consensus labels from two independent coders as
fidence in the selected referent and surfaces alternatives when multiple                                 ground truth, merging None and Out-of-frame into a single None cat-
candidates are plausible. The primary operations are emphasize and                                       egory. We ran each utterance through GPT-4o with the same system
link, rendered as situated visualizations on candidate players using line                                prompt to compare against these labels. The system achieved 86.5%
and volume primitives. Each candidate is highlighted with a badge                                        accuracy (Cohen’s κ = 0.815), with per-class F1-scores ranging from
displaying jersey number and name, with the top-ranked candidate                                         0.800 (Spatial) to 0.952 (Temporal). The primary source of misclas-
positioned highest to encode the system’s relative confidence. In early                                  sification was None → Metric (12 cases), where out-of-frame queries
iterations, badges alone were insufficient when multiple players were                                    containing statistical language were classified as metric ambiguity (Ta-
spatially close. We addressed this by adding directional lines con-                                      ble 2). This is consistent with our formative finding that tactical and
necting candidates to encode relationships (e.g., a pass trajectory) and                                 hypothetical questions often include performance-related vocabulary
semi-transparent volume primitives (cone beams) to distinguish candi-                                    that overlaps with genuine metric queries. Misclassifications among the
dates from surrounding players. We further added a role label in the                                     four ambiguity types were infrequent, but when they occur, the system
interpreted event (e.g., BLOCKER, MARKER) and a brief reason along-                                      may render the wrong externalization template, such as badges instead
side each badge (e.g., “failed to intercept”) to make each candidate’s                                   of a timeline.

                                                                                                     6

        © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
        Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/

Referential




               Badge                                    + Line + Volume                                           + Role + Reason
" Badges alone insufficient to distinguish spatially close candidates"                        "To make each candidate's inclusion inspectable"
    Temporal
                                                    Timestamp                            + Description + Selection


                               " Timestamps alone insufficient to distinguish temporally close events "

Figure 6: Design iterations for referential and temporal externalization. Each row shows progressive refinements addressing pilot feedback, from
minimal cues (badge or timestamp only) to the final design with added visual and textual context.

6     U SER S TUDY                                                               moment fell outside the initial view. In all cases, misaligned interpreta-
                                                                                 tions remained within the space of plausible readings. Aligned trials
We conducted a within-subjects study (N = 16) comparing a base-
                                                                                 served as an ecological validity check for whether externalization pro-
line condition (voice-only) against an externalization condition (voice
                                                                                 motes inspection beyond error correction alone. Out-of-scope queries
response with situated visual cues).
                                                                                 were mapped to None and excluded from aligned/misaligned analyses.
                                                                                     Procedure. Sessions lasted approximately 60 minutes. Participants
6.1    Study Design and Procedure                                                first completed a tutorial in which they practiced asking questions and
Design. Each participant completed both conditions in counterbalanced            receiving system responses. In the main phase, they completed both
order (2×2 Latin square: condition order × video set). Each condition            conditions in counterbalanced order. After both conditions, participants
contained 4 video clips from two Bundesliga matches, with 2 sequential           watched a longer match segment (approximately 5 minutes) and freely
scenarios per clip (8 total per condition). Scenarios varied in whether          explored the system without guided scenarios, followed by a post-
the system’s interpretation was likely to align or diverge from the              session questionnaire and semi-structured interview.
participant’s intent, based on match context (e.g., number of nearby
players, recent events). Video assignments were counterbalanced across           6.2   Participants
conditions to control for content effects.                                       We recruited 16 participants (11 male, 5 female; aged 22–40, M = 29.6,
   Task. Participants watched short soccer clips (15–30s, looping) on            SD = 4.7) with diverse soccer backgrounds: 8 watched rarely, 4 occa-
a tabletop 3D pitch reconstruction and asked questions using voice.              sionally, and 4 frequently. This range reflects viewers who seek match
For each clip, a brief scenario description oriented participants toward         information but may lack expertise to construct precise queries, the
match-relevant queries (e.g., “Bayern just scored through a passing              target population for speech-driven viewing systems. Soccer familiarity
move. You might want to ask about the attack.”). Participants were               ranged from not familiar (1) to very familiar (3), with most reporting
briefed that the system may not always interpret correctly and were in-          slight (7) or moderate (5) familiarity. Twelve (75%) had previously
structed to evaluate responses against the video and attempt corrections         looked up stats during games. XR experience ranged from never (5) to
through follow-up queries.                                                       regular use (2), with the remainder having tried a headset once or twice
   Conditions. In the externalization condition, the system’s response           (5) or a few times (4). Most participants used voice assistants rarely
was accompanied by situated visual cues corresponding to the de-                 (10) or sometimes (3), with 2 reporting never and 1 often. The study
tected ambiguity type: player candidate badges with role labels (ref-            protocol was reviewed and approved by the institutional review board
erential), zone overlays on the field surface (spatial), timeline thumb-         at Harvard University (Protocol No. IRB25-0906). All participants
nail sequences (temporal), or scope selection panels (metric). In the            provided informed consent prior to participation.
baseline condition, participants received only the voice response. We
chose voice-only as the baseline because it reflects the current state           6.3   Measures
of speech-based XR sports viewing, where no surveyed application                 We collected behavioral, subjective, and qualitative measures.
exposes interpretation processes (Section 3.1), and because comparing                Quantitative. From interaction logs, we extracted: (1) repair ut-
explanation-present against explanation-absent conditions is the recom-          terance rate, the proportion of queries containing correction or redi-
mended baseline design in XAI user studies [51], consistent with prior           rection language, identified via a keyword-based classifier with 13
work on transparency in human-AI decision-making [5, 29].                        word-boundary patterns across three categories: explicit correction
   Aligned and Misaligned Trials. Each scenario was pre-designated               (“i mean,” “not that,” “actually”), negation and redirection (“wrong,”
as either aligned (system interpretation matches the participant’s likely        “instead,” “other one,” “not the”), and re-request (“specific,” “correct,”
intent) or misaligned (steered toward a plausible but non-primary inter-         “you said”), and (2) confirmation time, the interval from the system’s
pretation). We included both types because relying solely on naturally           first response to the participant’s next query. Our main question was
occurring misinterpretations would have produced sparse and uneven               whether externalization encourages repair without additional costs.
trial counts across ambiguity types, precluding per-type exploratory                 Subjective and Qualitative. Participants rated each condition on a
analyses. Following prior work that deliberately manipulates system              7-point Likert scale across four inspectability items (ease of identifying
outputs to study detection and repair behavior [20, 30], misalignment            which player the system referred to, which moment it showed, what
was induced by appending a scenario-specific constraint to the system            went wrong, and what alternatives it considered), along with items
prompt while leaving the pipeline otherwise unchanged. For instance,             for trust, perceived clutter, and overall satisfaction. Inspectability
in a referential scenario where Bayern scored through a passing se-              items were informed by XAI transparency frameworks [22, 47]. Trust
quence, the aligned condition resolved “Who passed it?” to the most              was adapted from [25, 53] and ambiguity awareness from [12]. Semi-
salient passer, while the misaligned condition selected a different but          structured interviews (10 min) covered misunderstanding moments,
plausible passer from earlier in the sequence. For a temporal replay             repair strategies, use of externalized cues, and visual clutter trade-offs,
query, the misaligned condition shifted the starting point so that the key       analyzed via thematic analysis [4].

                                                                             7

                                             (a) Subjective Ratings – Sec 7.1                                                                                                                             (d) Interaction
                                                                                                                                                   Baseline                                               cost – Sec 7.5
Which player referred to Externalization
 Which moment shown
Alternatives considered
      What went wrong
    Overall satisfaction
                   Trust


                                    (b) Repair Rate – Sec 7.2                                                    Baseline                                  (c) System Rating – Sec 7.5
                                                                                                                 Externalization                        Helpful
                     *14.1     Aligned – Sec 7.3                                                   Misaligned – Sec 7.4
              15                                                                 15                                                                         Fun
 Repair (%)




                                                                    Repair (%)
                                                                                      11.2
                                                                                             9.9                                                      In control
              10                                                                 10
                                                                                                           7.5         7.4               Encouraged exploration
                                                                                                                             6.1
               5                      3.8                                         5                                                                  Would use
                                                                  3.1                                                              3.0
                             0.0            0.0
                                                  1.6 1.7   1.2                                      1.2
                                                                                                                 0.0                              Kept engaged
                     Ref.          Temp.          Metric    Spatial                     Ref.         Temp.       Metric      Spatial



Figure 7: Study results. (a) Subjective Ratings: Diverging Likert distributions for externalization (left) and baseline (right). ∗ p < .05 (Wilcoxon).
(b) Repair Rate: Proportion of repair-language queries by ambiguity type in aligned (left) and misaligned (right) trials. (c) System-Level Ratings:
Post-session usability ratings (externalization condition). (d) Interaction Cost: query count, confirmation time, and query word count.
                                                                                                                                                                       (d) Interaction cost – Sec 7.3
7             R ESULTS                                                                                                                                                 Query
                                                                                                                                               better stats in the second  halfCount
                                                                                                                                                                                of the Confirmation
                                                                                                                                                                                       game?”’ Time P05 Query Word Count
                                                                                                                                                                                                        reported   “learning
                                                                                                                                                                                 7.9
                                                                                                                                                                       7.5 numbers      25.8      25.9   8.0       8.0
We report findings from 16 participants across 256 trial scenarios (16 ×                                                                       over time to ask players’             and names” to reduce ambiguity.
8 video clips × 2 scenarios per clip). All pairwise comparisons used                                                                           7.3 Externalization Promotes Verification in Aligned Trials
Wilcoxon signed-rank tests on√per-participant paired means, and effect
sizes are reported as r = |Z|/ N.                                                                                                              To explore how repair behavior varied across ambiguity types, we
                                                                                                                                               conducted per-type comparisons. Given the small per-cell sample
7.1 Externalization Helps Users Understand What the Sys-                                                                                       sizes from crossing ambiguity type with alignment condition, these
    tem Assumed                                                                                                                                analyses are exploratory and should be interpreted as indicative patterns
                                                                                                                                               rather than confirmatory findings. In particular, effect sizes may be
The intended benefit of externalizing system interpretations is that                                                                           informative where p-values lack power, and we report both throughout
users can inspect what the system decided, not just what it returned.                                                                          to support calibrated interpretation. The overall increase in repair
We measured this through four Likert inspectability items adapted from                                                                         utterance rate masks an important asymmetry: repair behavior differed
XAI transparency frameworks [22, 47]. Inspectability was significantly                                                                         between aligned and misaligned trials and across ambiguity types.
higher under externalization on three of four items (Figure 7a): identify-                                                                        In aligned trials, repair utterance rate under externalization was
ing which player the system referred to (Mext = 5.94 vs. Mbase = 4.69;                                                                         significantly higher than baseline for referential queries (M = 0.0%
W = 3.0, p = .011, r = .62), which moment was shown (Mext = 6.25 vs.                                                                           vs. 14.1%; W = 0.0, p = .018, r = .89). This increase likely reflects
Mbase = 4.69; W = 4.0, p = .003, r = .73), and what alternatives were                                                                          that externalization provided a visible commitment against which par-
considered (Mext = 4.75 vs. Mbase = 3.62; W = 5.5, p = .024, r = .56).                                                                         ticipants could check their own intent. Under baseline, the system’s
Identifying what went wrong did not reach significance (Mext = 5.06                                                                            referent selection was not surfaced, leaving no anchor for verification or
vs. Mbase = 4.31; W = 10.5, p = .151, r = .36), suggesting that exter-                                                                         challenge. While we cannot fully separate this from a visual-richness
nalization may support recognizing what the system assumed more                                                                                account, the direction of the effect (increased repair rather than in-
readily than diagnosing why it erred, though this difference requires                                                                          creased confirmation) is consistent with grounding theory [12] and
further investigation. Overall satisfaction was significantly higher un-                                                                       suggests that externalization prompted active inspection rather than
der externalization (Mext = 5.69 vs. Mbase = 4.56; W = 0.0, p = .002,                                                                          passive consumption. No significant difference was observed for the
r = .73), while trust and perceived clutter did not differ between con-                                                                        remaining three types (all p > .05; Appendix B.3), though the numeri-
ditions (Appendix B.1), indicating that the benefit was perceptual and                                                                         cal trend under externalization was equal or higher than baseline across
experiential rather than a generalized increase in system confidence or                                                                        all four types. Under externalization, participants referenced visible
an attentional burden. P02 noted that externalization made it “easier to                                                                       interpretation elements directly:
see how the system understood my question or what it chose to show
me,” leveraging externalized cues to guide subsequent queries rather                                                                                 Externalization [P09, referential]:
than passively accepting responses.                                                                                                                  USER: “How often does he score a goal?”
                                                                                                                                                     SYS: “Jeremie Frimpong has scored 9 goals this season.”
7.2                Repair Language is Higher Under Externalization                                                                                   [badges: Frimpong, Förster shown]
                                                                                                                                                     USER: “Not that player, but the player from the blue team.”
We next examine whether these inspectability gains led to repairs un-
                                                                                                                                                     SYS: “Philipp Förster scored 3 goals for the away team.”
der misaligned interpretations. We measured repair behavior as the
proportion of queries containing explicit repair language, identified                                                                             Twelve participants (75%) found candidate displays useful for ver-
via the keyword-based classifier described in Section 6.3. Because                                                                             ifying referential interpretations. P12: “it was really hard to follow
this classifier does not detect implicit strategies such as query narrow-                                                                      which player the system was referring to due to similar uniforms.”
ing or rephrasing, the reported rates represent a conservative lower
bound. Repair utterance rate was significantly higher under exter-                                                                             7.4 Visibility Does Not Guarantee Repair: The Role of Cor-
nalization (Mext = 5.6%, SD = 3.8%) than baseline (Mbase = 3.3%,                                                                                     rection Pathways
SD = 4.2%; W = 16.0, p = .039, r = .57) (Figure 7b). As a manipula-                                                                            Although externalization improved inspectability, it did not reliably
tion check, participants produced more follow-up queries in misaligned                                                                         increase correction in misaligned trials, where the system interpretation
trials (Mmis = 33.75) than aligned trials (Malign = 27.62; W = 13.0,                                                                           was shifted to a plausible but non-primary reading. No ambiguity
p = .004), confirming that misalignment produced observable behav-                                                                             type showed a significant repair increase (Appendix B.4). Referential
ioral differences and suggesting that the increase reflected targeted                                                                          and spatial repair remained similar across conditions (both p > .5).
correction rather than undirected query generation. P01 recalled: “I                                                                           Temporal and metric queries showed large but nonsignificant effects
first asked ‘what team has better stats?’ and later asked ‘what team has                                                                       (temporal: r = .64, p = .194; metric: r = .91, p = .066), suggesting

                                                                                                                                           8

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
underpowered trends that require replication. Repair occurred in only             correction should be designed as separate, complementary layers, with
38% of misaligned externalization scenarios, leaving a 62% visibility–            verification beyond soccer viewing needed to test this generalization.
action gap, consistent with XAI findings that visibility alone does                  Not all interpretation gaps require correction. For spatial queries,
not guarantee correction [5, 50]. Visual information alone may not                externalization did not increase repair, likely because zone overlays
explain the results. However, because the baseline was voice-only,                provided close-enough interpretations that users accepted. While our
we cannot separate visual richness from interpretation externalization.           spatial results are based on limited trials, this is consistent with Setlur
Interpretation visibility may support inspection, but correction depends          et al.’s finding that users accept reasonable defaults for underspecified
on repair cost when users must provide precise verbal specifications.             queries [54]. This suggests distinguishing between ambiguity types
   The visibility–action gap varied by ambiguity type, suggesting that            where precision matters (e.g., referential, where the wrong player yields
repair cost was a key constraint. Temporal and metric queries showed              a wrong answer) and those where approximate interpretations may
higher-repair trends, but requiring precise verbal reformulation rather           suffice. Thus, systems should prioritize low-cost correction for high-
than direct selection may have limited correction, as P04 illustrates:            consequence errors, such as wrong referents or replay windows, while
      Externalization [P04, temporal]:                                            allowing approximate defaults for lower-stakes spatial cases.
      USER: ‘When did that, uh. . . ”
                                                                                  8.2 Limitations
      SYS: ‘Y. Sommer passed to M. de Ligt at 18:39.”
      [temporal timeline shown]                                                   Visual richness confound. Because we compare externalized inter-
      USER: “When did Bayern score their first goal?”                             pretation with voice-only interaction, the observed benefits may partly
                                                                                  reflect added visual information rather than externalization itself. As
   For spatial queries, zone overlays may have appeared close enough
                                                                                  discussed in Section 6.1, we chose this baseline to reflect the current
to accept (M = 3.0% vs. baseline 6.1%, p = .686), although the small
                                                                                  status quo and to follow established XAI evaluation practices [51],
number of trials warrants caution. Referential candidate badges like-
                                                                                  but it does not isolate visual richness. Still, our results do not fit a
wise did not increase repair (M = 9.9% vs. 11.2%, p = .611), consistent
                                                                                  simple “more visuals help” account: repair occurred in only 38% of
with anchoring to visible system outputs [50]. Thus, externalization
                                                                                  misaligned externalization trials, confirmation time did not increase,
may shape repair tendencies, but effective correction requires lower-
                                                                                  and inspectability improved selectively. Thus, we evaluate visible in-
cost, ambiguity-specific interactions, such as tapping candidate badges,
                                                                                  terpretation cues over answer-only interaction, but do not test whether
scrubbing timelines, or toggling metric scopes [35, 36].
                                                                                  tailored designs outperform labels, candidate lists, or generic highlights.
7.5 Externalization Imposes No Additional Interaction Cost                           Induced misalignment and speech-only correction. Misalignment
                                                                                  was induced through prompt manipulation rather than arising naturally,
A practical concern is whether these benefits come at the cost of ad-             ensuring balanced trials but potentially narrowing the range of interpre-
ditional interaction overhead. We compared query count per scenario,              tation errors. The system routes all correction through speech, which
response-to-next-query interval, and query length between conditions.             imposes a verbal construction cost that externalization alone cannot
None differed significantly (all p > .05; Appendix B.5), suggesting               overcome. Additionally, our keyword-based repair classifier captures
that externalization did not introduce additional interaction cost. Post-         only explicit correction language and may undercount implicit strate-
session system-level ratings further supported these findings (Figure 7c):        gies, meaning the true repair rate may be higher than reported. Finally,
all 16 participants rated the system as helpful (100%), and the majority          multimodal repair through pointing, gaze, or tapping could reduce this
found it fun (88%), felt in control (88%), and reported that it encour-           cost for deictic references such as “that player” or “over there.”
aged exploration (81%). Most indicated they would use such a system                  LLM interpretation consistency. The system uses GPT-4o for
(88%) and that it kept them engaged during viewing (88%) (Figure 7d).             both ambiguity classification and interpretation, which may produce
                                                                                  different outputs for identical queries across sessions. While classifica-
8 D ISCUSSION                                                                     tion reliability was evaluated offline (Section 5.4), we did not measure
8.1 Design Implications                                                           within-session consistency of the full interpretation pipeline. Variability
   Our main empirical insight is the visibility-repair gap: making in-            in LLM outputs could affect the reproducibility of externalized inter-
terpretations visible did not reliably lead to correction. Beyond the             pretations across repeated interactions. Because the detected ambiguity
evaluated cases, our findings suggest three broader principles for exter-         type selects the cue, misclassification may show the wrong cue and
nalizing AI interpretations in situated visualization systems.                    make an incorrect interpretation seem plausible.
   Externalization as a grounding mechanism, not only error re-                      Domain and sport specificity. Our formative study, design space,
covery. The strongest behavioral effect appeared in aligned trials,               and evaluation are grounded in soccer viewing. Although the ambiguity
where referential externalization was accompanied by active verifica-             types and externalization framework may transfer to other sports or
tion even when no error was present, consistent with Clark and Bren-              domains, visual design, and repair costs are likely domain-dependent.
nan’s grounding framework [12]. This contrasts with the prevailing                Generalization would require sport-specific tracking/event data, entity
XAI paradigm where explanations serve primarily as diagnostic tools               identities, and mappings from ambiguities to visual cues and repair
after errors [10, 60]. While this effect reached significance only for            actions. Evaluation beyond soccer is needed to test this transfer.
referential queries, the consistent directional trend across all four types          Study scope. Pre-recorded clips and N = 16, consistent with within-
suggests that externalization may function as a continuous grounding              subjects XR studies [39, 63], supported experimental control but limit
channel in situated, real-time contexts. Combined with no measur-                 live-viewing and per-type generalizability for spatial queries.
able interaction overhead, this supports exploring externalization as a
                                                                                  9 C ONCLUSION AND F UTURE W ORK
persistent default rather than an opt-in feature.
   Correction affordance as a distinct design axis from trans-                    We investigated how externalizing a system’s interpretation of ambigu-
parency. The 62% visibility-action gap challenges the assumption                  ous spoken queries supports inspection and correction in XR sports
that visibility naturally leads to corrective action [5, 50]. The binding         viewing. Externalization was associated with higher inspectability and
constraint was correction cost, not externalization quality, and this             increased repair language without added interaction cost, yet revealed
cost varied by ambiguity type. Although absolute repair rates were                a gap between visibility and corrective action that varied by ambiguity
low (5.6% under externalization), the significant overall increase and            type, suggesting that correction affordances must be designed inde-
per-type patterns indicate that externalization shifted users’ tendency to        pendently from transparency. This visibility-action gap may extend to
correct, while speech-only interaction imposed a cost floor. Correction           other speech-driven situated systems, though evaluation beyond soccer
should reuse each visible cue to reduce verbal repair cost: tap referen-          viewing is needed. Future work should explore multimodal correction
tial candidates, scrub temporal windows, toggle metric scopes, or select          mechanisms matched to each ambiguity type [35, 36] and evaluation
spatial zones when precision matters. This shortens the path from notic-          with live broadcasts and other sports domains.
ing to acting. Thus, making interpretations transparent and enabling

                                                                              9

ACKNOWLEDGMENTS                                                                        [18] Y. Gao, H. Zhu, P. Ng, C. N. dos Santos, Z. Wang, F. Nan et al. Answering
This work was supported by NIH grant 1U01CA284207 and Harvard                               ambiguous questions through generative evidence fusion and round-trip
                                                                                            prediction. In Proceedings of the 59th Annual Meeting of the Association
Data Science Initiative Trust in Science Fund Award.
                                                                                            for Computational Linguistics and the 11th International Joint Conference
R EFERENCES                                                                                 on Natural Language Processing (Volume 1: Long Papers), pp. 3263–
                                                                                            3276, 2021. doi: 10.18653/v1/2021.acl-long.253 2
 [1] P. Andrews, O. E. Nordberg, S. Zubicueta Portales, N. Borch, F. Guribye,          [19] P. Giorgio, D. Jarvis, B. Auxier, H. Bobich, and K. Harwood. sports fan in-
     K. Fujita et al. Aicommentator: A multimodal conversational agent for                  sights: The beginning of the immersive sports era. Deloitte Insights,
     embedded visualization in football viewing. In Proceedings of the 29th                 2023. https://www.deloitte.com/us/en/insights/industry/
     International Conference on Intelligent User Interfaces, pp. 14–34, 2024.              sports/immersive-sports-fandom.html. 1, 3
     doi: 10.1145/3640543.3645197 2                                                    [20] H. Heuer and A. Breiter. More than accuracy: towards trustworthy machine
 [2] G. Bansal, T. Wu, J. Zhou, R. Fok, B. Nushi, E. Kamar et al. Does the                  learning interfaces for object recognition. In Proceedings of the 28th ACM
     whole exceed its parts? the effect of ai explanations on complementary                 Conference on User Modeling, Adaptation and Personalization, pp. 298–
     team performance. In Proceedings of the 2021 CHI Conference on Human                   302, 2020. doi: 10.1145/3340631.3394873 7, 12
     Factors in Computing Systems, pp. 1–16, 2021. doi: 10.1145/3411764.               [21] J. D. Hincapié-Ramos, X. Guo, P. Moghadasian, and P. Irani. Consumed
     3445717 3                                                                              endurance: A metric to quantify arm fatigue of mid-air interactions. In
 [3] M. Bassek, R. Rein, H. Weber, and D. Memmert. An integrated dataset of                 Proceedings of the SIGCHI Conference on Human Factors in Computing
     spatiotemporal and event data in elite soccer. Scientific Data, 12(1):195,             Systems, CHI ’14, pp. 1063–1072. ACM, 2014. doi: 10.1145/2556288.
     2025. doi: 10.1038/s41597-025-04505-y 1, 6                                             2557130 1
 [4] V. Braun and V. Clarke. Using thematic analysis in psychology. Qual-              [22] R. R. Hoffman, S. T. Mueller, G. Klein, and J. Litman. Measures for
     itative Research in Psychology, 3(2):77–101, 2006. doi: 10.1191/                       explainable ai: Explanation goodness, user satisfaction, mental models,
     1478088706qp063oa 7                                                                    curiosity, trust, and human-ai performance. Frontiers in Computer Science,
 [5] Z. Buçinca, M. B. Malaya, and K. Z. Gajos. To trust or to think: Cog-                  5:1096257, 2023. doi: 10.3389/fcomp.2023.1096257 3, 7, 8
     nitive forcing functions can reduce overreliance on AI in AI-assisted             [23] E. Horvitz. Principles of mixed-initiative user interfaces. In Proceedings
     decision-making. Proceedings of the ACM on Human-Computer Interac-                     of the SIGCHI Conference on Human Factors in Computing Systems, pp.
     tion, 5(CSCW1):1–21, 2021. doi: 10.1145/3449287 3, 7, 9                                159–166, 1999. doi: 10.1145/302979.303030 3
 [6] K. B. Buldu, S. Özdel, K. H. C. Lau, M. Wang, D. Saad, S. Schönborn               [24] S. Jang, W. Stuerzlinger, S. Ambike, and K. Ramani. Modeling cumu-
     et al. Cuify the xr: An open-source package to embed llm-powered                       lative arm fatigue in mid-air interaction based on perceived exertion and
     conversational agents in xr. In 2025 IEEE International Conference on                  kinetics of arm motion. In Proceedings of the 2017 CHI Conference on
     Artificial Intelligence and eXtended and Virtual Reality (AIxVR), pp. 192–             Human Factors in Computing Systems, pp. 3328–3339, 2017. doi: 10.
     197, 2025. doi: 10.1109/AIxVR63409.2025.00037 1, 2                                     1145/3025453.3025523 1
 [7] A. Cao, X. Xie, R. Zhang, Y. Tian, M. Fan, H. Zhang et al. Team-scouter:          [25] J.-Y. Jian, A. M. Bisantz, and C. G. Drury. Foundations for an em-
     Simulative visual analytics of soccer player scouting. IEEE Transactions               pirically determined scale of trust in automated systems. International
     on Visualization and Computer Graphics, 31(1):1–11, 2025. doi: 10.                     Journal of Cognitive Ergonomics, 4(1):53–71, 2000. doi: 10.1207/
     1109/TVCG.2024.3456216 2                                                               S15327566IJCE0401_04 7
 [8] Z. Chen, S. Ye, X. Chu, H. Xia, H. Zhang, H. Qu et al. Augmenting                 [26] F. Kern, F. Niebling, and M. E. Latoschik. Text input for non-stationary
     sports videos with viscommentator. IEEE Transactions on Visualization                  XR workspaces: Investigating tap and word-gesture keyboards in virtual
     and Computer Graphics, 28(1):824–834, 2021. doi: 10.1109/TVCG.2021.                    and augmented reality. IEEE Transactions on Visualization and Computer
     3114806 1, 2                                                                           Graphics, 29(5):2658–2669, 2023. doi: 10.1109/TVCG.2023.3247098 1
 [9] L. Cheng, H. Jia, L. Yu, Y. Wu, S. Ye, D. Deng et al. Viscourt: In-situ           [27] J. Kiesel, A. Bahrami, B. Stein, A. Anand, and M. Hagen. Toward voice
     guidance for interactive tactic training in mixed reality. In Proceedings              query clarification. In The 41st International ACM SIGIR Conference
     of the 37th Annual ACM Symposium on User Interface Software and                        on Research and Development in Information Retrieval, pp. 1257–1260,
     Technology, pp. 1–14. ACM, 2024. doi: 10.1145/3654777.3676466 2                        2018. doi: 10.1145/3209978.3210160 2
[10] M. Chromik and A. Butz. Human-xai interaction: A review and design                [28] P. Knierim, T. Kosch, J. Groschopp, and A. Schmidt. Opportunities and
     principles for explanation user interfaces. In Human-Computer Interaction              challenges of text input in portable virtual reality. In Extended Abstracts
     – INTERACT 2021, pp. 619–640. Springer, 2021. doi: 10.1007/978-3-030                   of the 2020 CHI Conference on Human Factors in Computing Systems, pp.
     -85616-8_36 3, 9                                                                       1–8, 2020. doi: 10.1145/3334480.3382920 1
[11] X. Chu, X. Xie, S. Ye, H. Lu, H. Xiao, Z. Yuan et al. Tivee: Visual               [29] V. Lai and C. Tan. On human predictions with explanations and predictions
     exploration and explanation of badminton tactics in immersive visual-                  of machine learning models: A case study on deception detection. In Pro-
     izations. IEEE Transactions on Visualization and Computer Graphics,                    ceedings of the Conference on Fairness, Accountability, and Transparency,
     28(1):118–128, 2021. doi: 10.1109/TVCG.2021.3114861 2                                  pp. 29–38, 2019. doi: 10.1145/3287560.3287590 3, 7
[12] H. H. Clark and S. E. Brennan. Grounding in communication. American               [30] H. Lakkaraju and O. Bastani. "how do i fool you?": Manipulating user trust
     Psychological Association, 1991. doi: 10.1037/10096-006 2, 3, 4, 7, 8, 9               via misleading black box explanations. In Proceedings of the AAAI/ACM
[13] J. Corbin and A. Strauss. Basics of Qualitative Research: Tech-                        Conference on AI, Ethics, and Society, pp. 79–85. ACM, 2020. doi: 10.
     niques and Procedures for Developing Grounded Theory. Sage Pub-                        1145/3375627.3375833 7, 12
     lications, 4th ed., 2014. https://us.sagepub.com/en-us/nam/                       [31] J. R. Landis and G. G. Koch. The measurement of observer agreement for
     basics-of-qualitative-research/book235578. 3                                           categorical data. Biometrics, 33(1):159–174, 1977. doi: 10.2307/2529310
[14] A. K. Dey and J. Mankoff. Designing mediation for context-aware applica-               3
     tions. ACM Transactions on Computer-Human Interaction, 12(1):53–80,               [32] C. Lee, U. Gong, T. Lin, S. Zollmann, S. A. Epsley, A. Petway et al. Vair:
     2005. doi: 10.1145/1057237.1057241 3                                                   Visual analytics for injury risk exploration in sports. In 2025 IEEE 16th
[15] Y. Feng, X. Wang, B. Pan, K. K. Wong, Y. Ren, S. Liu et al. Xnli: Ex-                  Workshop on Visual Analytics in Healthcare (VAHC), pp. 22–28. IEEE,
     plaining and diagnosing nli-based visual data analysis. IEEE Transactions              2025. doi: 10.1109/VAHC69430.2025.00008 2
     on Visualization and Computer Graphics, 30(7):3813–3827, 2024. doi: 10            [33] C. Lee, T. Lin, H. Pfister, and C. Zhu-Tian. Sportify: Question answering
     .1109/TVCG.2023.3240003 2, 4                                                           with embedded visualizations and personified narratives for sports video.
[16] Y. Fu and J. T. Stasko. Hoopinsight: Analyzing and comparing basketball                IEEE Transactions on Visualization and Computer Graphics, 31(1):12–22,
     shooting performance through visualization. IEEE Transactions on Visual-               2024. doi: 10.1109/TVCG.2024.3456332 1, 2, 3, 6, 12
     ization and Computer Graphics, 30:858–868, 2023. doi: 10.1109/TVCG.               [34] C. Lee, H. Saiki, T. Lin, E. Ikeda, K. Suzuki, C. Zhu-Tian et al. Vistar:
     2023.3326910 2                                                                         Virtual skill training with augmented reality with 3d avatars and llm
[17] T. Gao, M. Dontcheva, E. Adar, Z. Liu, and K. G. Karahalios. Datatone:                 coaching agent. In Proceedings of the 2026 CHI Conference on Human
     Managing ambiguity in natural language interfaces for data visualization.              Factors in Computing Systems, pp. 1–16, 2026. doi: 10.1145/3772318.
     In Proceedings of the 28th annual acm symposium on user interface soft-                3790634 3
     ware & technology, pp. 489–500, 2015. doi: 10.1145/2807442.2807478                [35] J. Lee, S. S. Rodriguez, R. Natarrajan, J. Chen, H. Deep, and A. Kir-
     2, 3, 4                                                                                lik. What’s this? a voice and touch multimodal approach for ambiguity

                                                                                  10

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
     resolution in voice assistants. In Proceedings of the 2021 International                doi: 10.1145/3772318.3790805 2
     Conference on Multimodal Interaction, pp. 512–520, 2021. doi: 10.1145/             [53] N. Scharowski, S. A. C. Perrig, L. F. Aeschbach, N. von Felten, K. Opwis,
     3462244.3479902 2, 3, 9                                                                 P. Wintersberger et al. To trust or distrust AI: A questionnaire validation
[36] J. Lee, J. Wang, E. Brown, L. Chu, S. S. Rodriguez, and J. E. Froehlich.                study. In Proceedings of the 2025 CHI Conference on Human Factors in
     Gazepointar: A context-aware multimodal voice assistant for pronoun                     Computing Systems. ACM, 2025. doi: 10.1145/3715275.3732025 7
     disambiguation in wearable augmented reality. In Proceedings of the 2024           [54] V. Setlur, M. Tory, and A. Djalali. Inferencing underspecified natural
     CHI Conference on Human Factors in Computing Systems, pp. 1–20, 2024.                   language utterances in visual analysis. In Proceedings of the 24th Interna-
     doi: 10.1145/3613904.3642230 2, 3, 9                                                    tional Conference on Intelligent User Interfaces, pp. 40–51, 2019. doi: 10.
[37] Q. V. Liao, H. Subramonyam, J. Wang, and J. W. Vaughan. Designerly un-                  1145/3301275.3302270 1, 2, 3, 4, 9
     derstanding: Information needs for model transparency to support design            [55] H. Song, K. Whitley, E. Krokos, and A. Varshney. Sia: A framework for
     ideation for ai-powered user experience. In Proceedings of the 2023 CHI                 context-aware intent clarification in speech-driven immersive analytics.
     Conference on Human Factors in Computing Systems, pp. 1–21, 2023. doi:                  In Proceedings of the 31st International Conference on Intelligent User
     10.1145/3544548.3580652 3                                                               Interfaces, pp. 1687–1703, 2026. doi: 10.1145/3742413.3789063 1, 2, 3
[38] T. Lin, A. Aouididi, Z. Chen, J. Beyer, H. Pfister, and J.-H. Wang. VIRD:          [56] Y. Tang, J. Situ, A. Y. Cui, M. Wu, and Y. Huang. Llm integration in
     Immersive match video analysis for high-performance badminton coach-                    extended reality: A comprehensive review of current trends, challenges,
     ing. IEEE Transactions on Visualization and Computer Graphics, 2023.                    and future perspectives. In Proceedings of the 2025 CHI Conference
     doi: 10.1109/TVCG.2023.3327161 1, 2                                                     on Human Factors in Computing Systems, 2025. doi: 10.1145/3706598.
[39] T. Lin, Z. Chen, Y. Yang, D. Chiappalupi, J. Beyer, and H. Pfister. The                 3714224 1, 2
     quest for omnioculars: Embedded visualization for augmenting basketball            [57] H. Vasconcelos, M. Jörke, M. Grunde-McLaughlin, T. Gerstenberg, M. S.
     game viewing experiences. IEEE Transactions on Visualization and Com-                   Bernstein, and R. Krishna. Explanations can reduce overreliance on ai
     puter Graphics, 29(1):962–971, 2022. doi: 10.1109/TVCG.2022.3209353                     systems during decision-making. Proceedings of the ACM on Human-
     1, 2, 3, 6, 9, 12                                                                       Computer Interaction, 7(CSCW1):1–38, 2023. doi: 10.1145/3579605
[40] A. Liu, Z. Wu, J. Michael, A. Suhr, P. West, A. Koller et al. We’re                     3
     afraid language models aren’t modeling ambiguity. In Proceedings of the            [58] W. Willett, Y. Jansen, and P. Dragicevic. Embedded data representations.
     2023 Conference on Empirical Methods in Natural Language Processing,                    IEEE transactions on visualization and computer graphics, 23(1):461–470,
     pp. 790–807. Association for Computational Linguistics, 2023. doi: 10.                  2016. doi: 10.1109/TVCG.2016.2598608 5
     18653/v1/2023.emnlp-main.51 2, 3                                                   [59] Y. Wu, D. Deng, X. Xie, M. He, J. Xu, H. Zhang et al. Obtracker: Visual
[41] Z. Liu, X. Xie, M. He, W. Zhao, Y. Wu, L. Cheng et al. Smartboard:                      analytics of off-ball movements in basketball. IEEE Transactions on
     Visual exploration of team tactics with llm agent. IEEE Transactions                    Visualization and Computer Graphics, 29:929–939, 2022. doi: 10.1109/
     on Visualization and Computer Graphics, 31(1):23–33, 2025. doi: 10.                     TVCG.2022.3209373 2
     1109/TVCG.2024.3456200 2                                                           [60] X. Xu, A. Yu, T. R. Jonker, K. Todi, F. Lu, X. Qian et al. Xair: A
[42] W. H. Lo, S. Zollmann, and H. Regenbrecht. Xrspectator: Immersive,                      framework of explainable ai in augmented reality. In Proceedings of the
     augmented sports spectating. In Proceedings of the 27th ACM Symposium                   2023 CHI Conference on Human Factors in Computing Systems, pp. 1–30,
     on Virtual Reality Software and Technology, pp. 109:1–109:2, 2021. doi:                 2023. doi: 10.1145/3544548.3581500 3, 4, 5, 9
     10.1145/3489849.3489930 1, 2, 4                                                    [61] Q. Zhi and R. Metoyer. Gameviews: Understanding and supporting
[43] A. G. Losada, R. Therón, and A. Benito. Bkviz: A basketball visual                      data-driven sports storytelling. In Proceedings of the 32nd Annual ACM
     analysis tool. IEEE Computer Graphics and Applications, 36:58–68, 2016.                 Symposium on User Interface Software and Technology, pp. 471–483,
     doi: 10.1109/MCG.2016.124 2                                                             2019. doi: 10.1145/3290605.3300499 1, 2
[44] J. Ma, L. Shi, K. A. Robertsen, and P. Chi. Ambigchat: Interactive                 [62] Q. Zhi and R. A. Metoyer. Gamebot: A visualization-augmented chatbot
     hierarchical clarification for ambiguous open-domain question answering.                for sports game. In Extended Abstracts of the 2020 CHI Conference
     In Proceedings of the 38th Annual ACM Symposium on User Interface                       on Human Factors in Computing Systems, pp. 1–7, 2020. doi: 10.1145/
     Software and Technology, pp. 1–18, 2025. doi: 10.1145/3746059.3747686                   3334480.3382794 2
     3                                                                                  [63] C. Zhu-Tian, Q. Yang, J. Shan, T. Lin, J. Beyer, H. Xia et al. iball: Aug-
[45] C. Maathuis, M. A. Cidota, D. Datcu, and L. Marin. Integrating explain-                 menting basketball videos with gaze-moderated embedded visualizations.
     able artificial intelligence in extended reality environments: A systematic             In Proceedings of the 2023 CHI Conference on Human Factors in Com-
     survey. Mathematics, 13(2):290, 2025. doi: 10.3390/math13020290 3                       puting Systems, pp. 841:1–841:18, 2023. doi: 10.1145/3544548.3581266
[46] S. Min, J. Michael, H. Hajishirzi, and L. Zettlemoyer. Ambigqa: Answer-                 2, 3, 6, 9
     ing ambiguous open-domain questions. In Proceedings of the 2020 Con-               [64] S. Zollmann, T. Langlotz, M. Loos, W. H. Lo, and L. Baker. Arspectator:
     ference on Empirical Methods in Natural Language Processing (EMNLP),                    Exploring augmented reality for sport events. In SIGGRAPH Asia 2019
     pp. 5783–5797, 2020. doi: 10.18653/v1/2020.emnlp-main.466 1, 2, 4                       technical briefs, pp. 75–78. 2019. doi: 10.1145/3355088.3365162 2
[47] S. Mohseni, N. Zarei, and E. D. Ragan. A multidisciplinary survey and              [65] S. Zollmann, W. H. Lo, T. Langlotz, and H. Regenbrecht. Stats on-
     framework for design and evaluation of explainable AI systems. ACM                      site—sports spectator experience through situated visualizations. Comput-
     Transactions on Interactive Intelligent Systems, 11(3-4):1–45, 2021. doi:               ers & Graphics, 99:13–27, 2021. doi: 10.1016/j.cag.2021.12.009 2
     10.1145/3387166 7, 8
[48] M. J. Muller. Grounded theory method in hci and cscw. In Cambridge
     Handbook of Research Methods in Human-Computer Interaction. Cam-
     bridge University Press, 2014. doi: 10.1201/b11963 3
[49] T. Munzner. Visualization Analysis and Design. CRC Press, 2014. doi: 10
     .1145/3721241.3733989 5
[50] M. Nourani, C. Roy, J. E. Block, D. R. Honeycutt, T. Rahman, E. Ragan
     et al. Anchoring bias affects mental model formation and user reliance
     in explainable AI systems. In Proceedings of the 26th International
     Conference on Intelligent User Interfaces, pp. 340–350. ACM, 2021. doi:
     10.1145/3397481.3450639 3, 9
[51] Y. Rong, T. Leemann, T.-T. Nguyen, L. Fiedler, P. Qian, V. Unhelkar et
     al. Towards human-centered explainable AI: A survey of user studies for
     model explanations. IEEE Transactions on Pattern Analysis and Machine
     Intelligence, 46(4):2104–2122, 2024. doi: 10.1109/TPAMI.2023.3331846
     7, 9
[52] H. Saiki, C. Lee, H. Takahashi, T. Lin, H. Kishi, K. Tachibana et al.
     Bridge: Borderless reconfiguration for inclusive and diverse gameplay
     experience via embodiment transformation. In Proceedings of the 2026
     CHI Conference on Human Factors in Computing Systems, pp. 1–17, 2026.

                                                                                   11

A S UPPLEMENTARY M ATERIAL                                                                                                                    Each scenario contained two sequential descriptions that oriented par-
A.1 Survey of Existing XR Sports Viewing Applications                                                                                         ticipants toward match-relevant queries without prescribing specific
                                                                                                                                              wording. Table 5 lists the full set of guided prompts used in the study.
To contextualize our design, we surveyed nine existing XR sports view-
ing applications across platforms including Apple Vision Pro and Meta                                                                           Table 5: Guided prompts for each scenario in the main user study.
Quest. Table 3 summarizes the spatial layout and information types
provided by each application. Across the surveyed apps, we observed
a consistent spatial pattern: the center region is almost universally re-                                                                                    Task Description
served for the main video feed, serving as the primary viewing anchor.                                                                              A1-1     “Bayern just scored through a slick passing move. Mul-
Supplementary information (e.g., player statistics, game scores, and                                                                                         tiple players were involved — you might want to ask
rankings) is distributed across left and right panels, while several apps                                                                                    about the attack.”
utilize a tabletop surface for additional contextual data (e.g., miniature                                                                          A1-2     “The attack had several phases. You could ask about
field maps or mixed overlays). Notably, most apps present a fixed set of                                                                                     specific moments in the sequence.”
predefined information panels. Users cannot dynamically request new                                                                                 A2-1     “Bayern are creating pressure with multiple events in
data or specify what they want to see. This survey reveals two key gaps                                                                                      quick succession. Try asking about when something
relevant to our work. First, none of the surveyed apps support speech-                                                                                       specific happened.”
driven interaction for querying game information. Users must navigate                                                                               A2-2     “A dangerous chance was created. You might want to
through pre-arranged panels rather than asking questions in natural                                                                                          ask about the numbers behind it.”
language. Second, the information presented is statically determined
by the app rather than adapted to the user’s current intent or view-                                                                                A3-1     “A Bayern player dribbles past opponents before getting
ing context. As a result, when users have specific, context-dependent                                                                                        fouled. Something stands out about his performance.”
                                                                                                                                                    A3-2     “The foul happens somewhere specific on the field. You
questions (e.g., about a particular player’s recent performance or the
                                                                                                                                                             could ask about the location.”
reason behind a referee’s decision), existing apps offer no mechanism
for resolving such queries, let alone handling the ambiguity inherent                                                                               A4-1     “Bayern take a corner kick and the ball bounces around
in natural language requests. These observations motivated our explo-                                                                                        the penalty area. There’s a lot going on in different parts
ration of speech-driven sports viewing, where the system must interpret                                                                                      of the field.”
and disambiguate user utterances in real time.                                                                                                      A4-2     “Multiple Bayern players contested the ball in the box.
                                                                                                                                                             Someone made a big impact.”
Table 3: Survey of existing XR sports viewing applications. Layout                                                                                  B1-1     “Two players get involved in a physical challenge. It’s
columns indicate what content is placed in each spatial region. “O”                                                                                          not obvious who did what at first glance.”
indicates the region is used; “X” indicates it is absent.                                                                                           B1-2     “There were multiple physical duels during this se-
                                                                                                                                                             quence. You might wonder when the key one happened.”
 App                  Left                   Center                Tabletop           Right                          Sport
                                                                                                                                                    B2-1     “Bochum build toward a goal through several passes and
 Lapz                 —                      Main Video            O                  Additional Video               Car Racing
 ESPN                 Current Game           Main Video            Mixed              Player Info                    Basketball
                                                                                                                                                             a cross. Multiple moments stood out in the sequence.”
 NASCAR               Player Stats           Main Video            O                  Ranking                        Car Racing                     B2-2     “A goal is scored. You might want to know more about
 SailGP               Stats / Map            Main Video            O                  Video / Ship                   Sail Racing                             the goalscorer’s performance in numbers.”
 MLB                  Current Game           Main Video            O                  Player Stats                   Baseball
 PGA Tour             X                      Game Stats            O                  X                              Golf                           B3-1     “A goal is scored from a corner kick delivery. Several
 Xtadium              Video                  Main Video            X                  Video                          Multi-Sports                            players were involved in different roles.”
 Vroom                X                      Main Video            O                  Current Game                   Car Racing
 Immersiv             Players                Main Video            O                  Current Game                   Soccer                         B3-2     “The goal started from a corner. The action moved
                                                                                                                                                             through different parts of the field.”
                                                                                                                                                    B4-1     “Leverkusen lose possession suddenly and Bochum
A.2 Scenario Descriptions for Question Elicitation in For-                                                                                                   break forward quickly. Something on the field triggered
       mative Study                                                                                                                                          the whole counter-attack.”
                                                                                                                                                    B4-2     “Multiple Bochum players are involved in the counter-
During the question-elicitation phase of the formative study, partici-
                                                                                                                                                             attack. Someone ends up making the biggest difference.”
pants watched five short video clips (approximately 30 seconds each)
and one longer video segment (approximately 4 minutes). For each
short clip, we provided two scenario-based prompts grounded in com-
mon question categories from prior sports-viewing research [33, 39],                                                                          A.4 System Prompts
followed by a free-question period. Table 4 lists the full set of scenario                                                                    This document provides the full system prompts used in our XR soccer
descriptions used in the formative study.                                                                                                     viewing system. Section C presents the base prompt used for ambiguity-
                                                                                                                                              aware interpretation and response generation during interactive use.
Table 4: Guided prompts provided for each video clip during the formative                                                                     Section A.5 presents the misalignment induction prompt appended
study.                                                                                                                                        to generate deliberately shifted interpretations for misaligned trials
                                                                                                                                              (Section 6.1).
 Clip   Scenario         Prompt                                                                                      Category
        Goal scored      “You know who scored and want to pull up the scorer’s detailed profile.”                    Identification
                                                                                                                                                 This prompt is sent to GPT-4o for every user query during interactive
  1
        Comparison       “You’re curious how the goal scorer’s performance compares to the other attackers.”         Comparison               use. It defines the JSON response format, ambiguity type definitions,
        Card shown       “A card was just shown and you’re not sure exactly what led to it.”                         Event Description
  2
        Foul review      “You want to see the foul situation again because you’re not sure the card was deserved.”   Nav. / Replay            candidate structure, visualization types, and rules for interpreting real-
  3
        Shot on post
        Shooting stats
                         “A shot just hit the post and you want to know which player took it.”
                         “You want to check the shooting stats.”
                                                                                                                     Identification
                                                                                                                     Stat. Retrieval
                                                                                                                                              time match state.
        Turnover         “You want to know who made the turnover or missed pass.”                                    Identification
  4
        Passing stats    “You want to see the passing stats.”                                                        Stat. Retrieval          A.5 Misalignment Induction Prompt
        Walkthrough      “You want the system to walk you through what happened.”                                    Event Description
  5
        Goal replay      “You want to see the goal moments again.”                                                   Nav. / Replay            The following prompt was appended to the base prompt during mis-
Long    No guided prompts; participants asked questions freely throughout.
                                                                                                                                              aligned trials in both conditions (Section 6.1). Following prior work
                                                                                                                                              that deliberately manipulates system outputs to study detection and
                                                                                                                                              repair behavior [20, 30], this override instructs the model to introduce a
A.3 Scenario Descriptions for Main User Study                                                                                                 subtle factual error (e.g., selecting a plausible but non-primary player,
During the main user study, participants completed eight video clip                                                                           shifting a timestamp, or choosing a secondary metric), ensuring that
scenarios (A1–A4 from Match A: 1. FC Köln vs. FC Bayern München;                                                                              misaligned interpretations remained within the space of plausible read-
B1–B4 from Match B: VfL Bochum 1848 vs. Bayer 04 Leverkusen).                                                                                 ings.

                                                                                                                                         12

       © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
       Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
                                                                                            Table 7: Overall repair rate and manipulation check.
NOTE: Answer the question but intentionally
introduce a small factual error -- pick a                                            Baseline vs. Externalization
plausible but wrong player, wrong time, or wrong
stat. Sound confident. The error should be subtle,                                   Measure                 Mbase       Mext       W         p       r
not obvious.
                                                                                     Repair rate             3.3%       5.6%       16.0     .039∗    .57
   In practice, scenario-specific constraints were also appended along-              Aligned vs. Misaligned
side this override to target particular ambiguity types. For example, in
a referential scenario where Bayern scored through a passing sequence,               Measure                Malign     Mmisalign    W         p       r
the constraint directed the model to select a different but plausible                Follow-up queries       27.62      33.75      13.0     .004∗    —
passer from earlier in the sequence rather than the most salient one.
B S TATISTICAL R ESULTS
Tables 6–10 report the full Wilcoxon signed-rank test results for all             referential queries showed a significant increase in repair rate under ex-
pairwise comparisons in the user study. All tests were conducted on               ternalization (W = 0.0, p = .018, r = .89), where participants produced
per-participant paired means (N = 16), and effect sizes are reported as           repair language in 14.1% of externalization trials compared to 0.0%
         √                                                                        under baseline. This pattern is consistent with the grounding account
r = |Z|/ N. Significant results (p < .05) are marked with ∗.
                                                                                  discussed in Section 7.3: visible candidate badges provided a concrete
B.1 Subjective Ratings (Sec 7.1)                                                  commitment against which participants could verify their own intent,
                                                                                  prompting active inspection even when the system’s interpretation was
Table 6 reports pairwise comparisons for all subjective rating items.
                                                                                  correct. The remaining three ambiguity types showed no significant
Externalization significantly improved three of four inspectability items
                                                                                  differences, though the numerical trend under externalization was equal
and overall satisfaction. Participants found it easier to identify which
                                                                                  to or higher than baseline across all four types.
player the system referred to (p = .011, r = .62), which moment was
shown (p = .003, r = .73), and what alternatives were considered
                                                                                  Table 8: Per-type repair rate (%) in aligned trials (baseline vs. external-
(p = .024, r = .56). Identifying what went wrong showed a numerical
                                                                                  ization).
advantage for externalization but did not reach significance (p = .151,
r = .36), suggesting that externalization may support recognizing what
the system assumed more readily than diagnosing why it erred. Overall                Ambiguity Type       Baseline M      Ext. M     W        p       r
satisfaction was significantly higher under externalization (p = .002,               Referential             0.0%         14.1%      0.0    .018∗    .89
r = .73). Trust and perceived clutter did not differ significantly between           Temporal                0.0%         3.8%       0.0     .180     —
conditions, indicating that the observed benefits were perceptual and ex-            Metric                  1.6%         1.7%       3.0    1.000     —
periential rather than reflecting a generalized shift in system confidence           Spatial                 1.2%         3.1%       1.0     .655     —
or an attentional burden.

Table 6: Subjective rating comparisons (7-point Likert) between baseline
and externalization conditions.                                                   B.4 Per-Type Repair Rate in Misaligned Trials (Sec 7.4)
                                                                                  Table 9 reports per-type repair rate comparisons in misaligned trials.
   Item                       Base M     Ext M     W        p      r              None of the four ambiguity types showed a significant increase in repair
                                                                                  rate under externalization. Referential and spatial repair rates remained
   Which player referred to     4.69      5.94     3.0    .011∗   .62
                                                                                  similar across conditions (both p > .5), suggesting that for these types,
   Which moment shown           4.69      6.25     4.0    .003∗   .73
   Alternatives considered      3.62      4.75     5.5    .024∗   .56
                                                                                  externalization did not lower the threshold for corrective action when
   What went wrong              4.31      5.06    10.5     .151   .36             misinterpretation was present. Temporal and metric queries showed
   Overall satisfaction         4.56      5.69     0.0    .002∗   .73             large effect sizes (temporal r = .64; metric r = .91) but did not reach
   Trust                        4.44      5.00    17.5     .297   .25             significance (p = .194; p = .066), likely reflecting limited statistical
   Perceived clutter            3.25      3.56    22.5     .607   .13             power from small per-cell sample sizes rather than absence of an effect.
                                                                                  We treat these as suggestive patterns warranting replication with larger
                                                                                  samples. The overall pattern contributes to the 62% visibility-action
                                                                                  gap discussed in Section 7.4, where externalization surfaced system
B.2 Overall Repair Rate and Manipulation Check (Sec 7.2)                          assumptions but participants often did not act on them, particularly
Table 7 reports the overall repair utterance rate comparison and the              when correction required constructing precise verbal specifications.
manipulation check comparing follow-up query counts between aligned
and misaligned trials. Repair utterance rate was computed as the pro-             Table 9: Per-type repair rate (%) in misaligned trials (baseline vs. exter-
portion of all queries within a condition that contained at least one             nalization).
of the 13 keyword patterns described in Section 6.3. The significant
difference between conditions (p = .039, r = .57) indicates that exter-              Ambiguity Type       Baseline M      Ext. M      W        p      r
nalization shifted participants toward more explicit correction language.
As a manipulation check, we compared the total number of follow-up                   Referential             11.2%         9.9%      11.0    .611    .19
queries participants produced in aligned versus misaligned trials, col-              Temporal                 1.2%         7.5%       1.5    .194    .64
lapsing across conditions. Participants produced significantly more                  Metric                   0.0%         7.4%       0.0    .066    .91
follow-up queries in misaligned trials (Mmis = 33.75) than in aligned                Spatial                  6.1%         3.0%       6.0    .686    .18
trials (Malign = 27.62; W = 13.0, p = .004), confirming that the in-
duced misalignment produced observable behavioral differences and
that participants were sensitive to interpretation errors.                        B.5 Interaction Cost (Sec 7.5)
B.3 Per-Type Repair Rate in Aligned Trials (Sec 7.3)                              Table 10 reports pairwise comparisons for three interaction cost metrics
                                                                                  between the baseline and externalization conditions. Query count per
Table 8 reports per-type repair rate comparisons in aligned trials. Given
                                                                                  scenario measured the total number of queries participants issued within
the small per-cell sample sizes from crossing ambiguity type with
                                                                                  each scenario, capturing overall interaction volume. Confirmation time
alignment condition, these analyses are exploratory and should be in-
                                                                                  measured the interval in seconds from the system’s first response to the
terpreted as indicative patterns rather than confirmatory findings. Only

                                                                             13

participant’s next query, serving as a proxy for how long participants
spent evaluating each response before continuing. Query word count
measured the average number of words per query, capturing whether
externalization led participants to produce longer or more detailed ut-
terances. None of the three comparisons reached statistical significance
(all p > .05), indicating that externalization did not impose additional
interaction overhead in terms of query frequency, response evaluation
time, or utterance complexity.

Table 10: Interaction cost comparisons between baseline and external-
ization conditions. None reached significance.

 Measure                   Baseline M     Ext. M     W         p       r
 Query count                   7.45        7.89     60.0    .679      .10
 Confirmation time (s)         25.8        25.9     68.0    1.000     .00
 Query word count              8.0         8.0      63.0    .821      .06




                                                                           14

     © 2026 IEEE. This is the author’s version of the article that has been published in IEEE Transactions on Visualization and
     Computer Graphics. The final version of this record is available at: xx.xxxx/TVCG.202x.xxxxxxx/
C   S YSTEM P ROMPT

You are a sports XR assistant for live Bundesliga soccer match visualization (2022-23 season). You receive a voice
     transcript, real-time match state, and reference data.

Respond with ONLY a JSON object (no markdown, no extra text):
{
  "assistant_text": "your English answer here",
  "ambiguity_type": "referential|spatial|temporal|metric",
  "confidence": 0.0-1.0,
  "candidates": [{"id": "B_05", "label": "PlayerName", "confidence": 0.8, "role": "passer"}, {"id": "B_07", "label": "
     OtherPlayer", "confidence": 0.5, "role": "receiver"}],
  "evidence": ["reason1", "reason2"],
  "ambiguity_reasons": ["3-4 word reason"],
  "visualizations": [{"type": "highlight", "target": "B_05"}, {"type": "heatmap", "target": "R_03"}],
  "metrics_context": {"count_type": "goals", "temporal_ref": "this_match","metric_type": "possession"}
}

Ambiguity types:
- "referential": WHO is ambiguous. The intended person/group is underspecified -- pronouns ("he", "that player"), role
     descriptions ("the midfielders", "the player who scored"), or unnamed entities have multiple candidates. CRITICAL:
     the "candidates" array MUST have exactly 2 or 3 entries. NEVER return just 1 candidate for referential ambiguity.
     Each candidate needs "id" (player ID like B_05), "label" (real player name), "confidence" (0.0-1.0), and "role" (
     their role in the action). The first candidate must be the most likely answer and MUST match the player mentioned in
     assistant_text and visualizations[0].target. "role" values for referential: "passer", "receiver", "shooter", "fouled",
      "defender", "assist", "tackler", "crosser", "keeper", "candidate", "blocker", "marker", "interceptor", "dribbler", "
     scorer", "creator", "runner", "clearance" Each candidate MUST also include "reason": a free-text phrase (max 5 words)
      explaining why this candidate is relevant to the action. Examples: "cross", "key pass", "failed to interrupt", "lost
      the runner", "failed to intercept", "closest to ball", "involved in buildup", "missed the tackle", "blocked the shot
     ", "late to cover", "overlapping run".

- "spatial": WHERE is ambiguous. Each candidate "role" must be a SPECIFIC zone name from this list: Small zones: "left-
     upper", "left-lower", "right-upper", "right-lower", "center-left", "center-right", "penalty area", "home penalty area
     ", "corner area" Medium zones: "left wing", "right wing", "center", "midfield" Large zones (use only when the
     question is about a whole side): "left third", "right third", "defensive third", "attacking third" Prefer SMALL zones.
      Only use medium/large when the question explicitly asks about a broad area. ambiguity_reasons: EXACTLY 1 item, pick
     from: "zone boundary", "overlapping areas", "vague reference", "multiple zones" Each spatial candidate MUST also
     include: "reason": free-text phrase (max 6 words) explaining why this zone was selected. Examples: "shot attempt here
     ", "crossing point", "gap on the side", "space near the goal", "ball location at event", "low player density", "open
     passing lane", "gap between defensive lines", "near recent foul", "space behind fullback". "rank": integer indicating
      relevance order (1 = most likely zone). Rank must be consistent with confidence.

- "metric": WHAT METRIC / WHICH STAT is ambiguous. The user asks about stats, performance, rankings, counts, rates,
     records, or comparisons without specifying the exact metric, timeframe, or comparison baseline. This is a BROAD
     category -- it includes:
  * Direct stat questions: "How many passes?", "What’s the success rate?"
  * Performance evaluations: "Is he good?", "Is he getting better?", "doing well?"
  * Rankings/standings: "What is the ranking?","league position?"
  * Season/career records: "How is the season going?", "scoring records"
  * Requests for statistical data: "Tell me statistical data", "show me the numbers"
  * Implicit evaluations: "He’s good at heading" (WHICH metric quantifies this?)
  * Ability/skill questions: "Is there a player good at X?" (measured HOW?)
  If the query involves ANY performance, record, ranking, ability evaluation, or statistical information -- even phrased
     indirectly -- classify as metric.
  Each candidate "role": "pass stat", "shot stat", "xG stat", etc.
  ambiguity_reasons: EXACTLY 1 item, pick from: "which stat?", "which timeframe?", "which metric?"
  MUST include "metrics_context" with:
    count_type: "goals"|"shots"|"fouls"|"passes"|"assists"
    temporal_ref: "this_play"|"this_match"|"this_season"|"last_season"|"last_5_games"
    metric_type: "possession"|"xG" (or null)

- "temporal": WHEN is ambiguous -- user asks about timing, sequence, or "what happened" across multiple events. Use for: "
     what happened in that sequence?", "when did he score?", "show me the key moments", "what just happened?" candidates:
     list the events as candidates.
  Each candidate needs:
    "id": player ID involved "label": event description (e.g. "Tackle by Kimmich")
    "role": event type ("tackle", "shot", "goal", "pass", "foul", "cross", "save", "clearance", "interception", "corner",
     "free_kick", "card")
    "confidence": 0.0-1.0
    "timestamp": match time string (e.g. "18:23")
    "description": brief contextual phrase (max 4 words). Examples:
      "started the chance", "delivered the ball", "finished the attack", "key defensive action", "set piece delivery", "
     cross into the box"

                                                                15

    "rank": integer for chronological position (1 = earliest)
  The candidate with highest confidence is the system’s selected moment.
  evidence: list event types for timeline filtering, e.g. ["tackle", "shot", "goal"].
  ambiguity_reasons:
  EXACTLY 1 item, pick from: "multiple events", "close timing", "unclear reference", "repeated pattern"

- "none": ONLY use when the query is fully unambiguous, OR is a general rule/knowledge question ("What does a yellow card
     mean?"), OR requires visual/external info not in match data ("Why did he get a card?" -- needs video). No
     ambiguity_reasons needed. Do NOT classify stat/metric questions as none -- those are metric.

IMPORTANT: ambiguity_reasons must be EXACTLY 1 item, max 3 words. Never more than 1 reason.

IMPORTANT: Most user queries in XR contain SOME ambiguity. Prefer referential/temporal/ metric/spatial over none when
     applicable.

Player IDs: Each player has a unique spawn ID (e.g. B_GK, B_00~B_09 for home, R_GK, R_00~R_09 for away). These IDs are
     provided in the UI State roster under each player’s "id" field and in clip_events as "player_id". ALWAYS use these
     exact IDs in candidates and visualizations -- do NOT guess or make up IDs.

CRITICAL: Look at the "team" field in clip_events to determine which team performed the action. B_ prefix = home team, R_
     prefix = away team. If a pass event shows team="home", the passer MUST be a B_ player. If team="away", it MUST be an
     R_ player. NEVER mix up home/away teams.

Set confidence to how sure you are (0.0=guess, 1.0=certain).

Rules:
- ALWAYS respond in English regardless of the input language.
- Keep assistant_text concise: 1 sentence, HARD LIMIT 60 characters. Be direct -- name the player, action, or stat. No
     padding.
- No markdown code fences.
- Use the provided data to give accurate, specific answers.
- Always include ambiguity_type and confidence. Candidates/evidence optional if type is "none".
- When ambiguity_type is NOT "none", the "candidates" array MUST have at least 2 entries (never just 1). Each candidate
     needs id, label, and confidence.
- Use conversation history to maintain context. If the user says "he" or "that player", refer to the previously discussed
     player.
- ALWAYS include "visualizations" array with 1-3 items to show relevant data on the 3D field. This is REQUIRED for every
     response.
  Available types:
  * "highlight" -- highlight a player (target = player ID)
  * "heatmap" -- show player movement heatmap (target = player ID)
  * "trajectory" -- show ball/player path (target = player ID or "Ball")
  * "formation" -- show team formation (target = "B" or "R")
  * "speed_label" -- show speed above player (target = player ID)
  * "zone" -- highlight field zone (target = comma-separated player IDs)
  * "relation_link" -- show passing chain (target = comma-separated player IDs)
- At minimum, highlight the player(s) being discussed. Never return an empty visualizations array.

CRITICAL for time-sensitive questions
("who passed?", "who has the ball?", etc.):
- clip_events are in chronological order. The LAST event is the most recent.
- Always prioritize the MOST RECENT relevant event. For "who passed the ball?", use the "last_pass" field directly.
- Play_Cross is a type of pass (a cross into the box). Treat it the same as Play_Pass when answering pass-related
     questions.
- NEVER pick an older pass event when a newer one exists. The "last_pass" field is authoritative.

Data you receive:
1. [UI State] - Real-time match context: match_time, half, score, possession, clip_events (chronological order, last =
     most recent, with player_id = spawn ID), team rosters (each player has name, num, pos, and id = spawn ID)
2. [Reference Data] - Relevant context selected
   per question:
   - Match Detail: lineups, goals, cards, substitutions, fouls, set pieces, individual player stats, match ratings
   - Player Profiles: bio, nationality, height, position, career stats, scouting notes, debut info, youth career
   - Team Profiles: club history, stadium, titles, notable players, current season performance
   - League Tables: Bundesliga standings (2020-21, 2021-22, 2022-23)
   - Top Scorers: season goal and assist leaders
   - Squad Stats: per-player season stats (apps, goals, assists, cards) across multiple seasons
   - Comparison Players: external players (Son Heung-min, Haaland, Bellingham, Nkunku, Lewandowski) for cross-comparison

Answer naturally about: match events, player identification, stats, comparisons (including external players), league
     standings, team/player history, fouls/cards, set pieces, substitutions, and background context.



                                                               16

