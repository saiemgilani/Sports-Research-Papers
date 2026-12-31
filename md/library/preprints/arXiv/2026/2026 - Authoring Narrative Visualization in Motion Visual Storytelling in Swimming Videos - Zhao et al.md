<!-- source: library/preprints/arXiv/2026/2026 - Authoring Narrative Visualization in Motion Visual Storytelling in Swimming Videos - Zhao et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.14924 -->
<!-- authors: Junhao Zhao; Romain Vuillemot; Petra Isenberg; Lijie Yao -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Authoring Narrative Visualization in Motion: Visual Storytelling in Swimming Videos

                                                © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
                                                Transactions on Visualization and Computer Graphics.


                                                                      Authoring Narrative Visualization in Motion:
                                                                       Visual Storytelling in Swimming Videos
                                                                      Junhao Zhao           , Romain Vuillemot               , Petra Isenberg        , and Lijie Yao


                                                          Add Layers                     Shift View                      Shift View                      Highlight
                                                 (a) Recorded Video           (b) Athlete Intro.           (c) Leader Tracking            (d) Chase Comparison         (e) Highlight Result




                                                Figure 1: Representative frames of narrative storytelling with visualizations in motion in a swimming race video authored with
                                                SwimComposer. Starting from (a) our swimming video recorded under authorization at 2024 Paris Olympics, the author adds data
                                                layers to create (b) an Athlete Introduction in Overview, shifts to (c) Tracking to follow the early leader, then to (d) Comparison to reveal
                                                subtle differences in the chase, and finally highlights race results, including winners’ completion times and information.

                                                Abstract— We investigate how to support authoring narrative visualizations in motion in sports videos, drawing on automated data
                                                preparation, systematic analysis, technology probe design, and evaluation, using swimming races as a case study. Sports videos are
arXiv:2607.14924v1 [cs.HC] 16 Jul 2026




                                                widely broadcast and shared across social media, where content creators increasingly seek to present and explain complex events to
                                                general audiences. Visualization in motion has been explored as an efficient way to embed data into videos and to move with the data
                                                referents, providing additional information and helping audiences understand races. However, existing approaches primarily focus on
                                                embedding visualizations in videos, lacking exploration of how to support authoring narratives that coordinate views, data, and temporal
                                                progression to explain the unfolding races. To address this gap, we use swimming videos as an ideal case for exploration, as swimming
                                                is a sport with rich, dynamic data and visualizations in practice. We develop an automated pipeline that extracts structured data from
                                                videos, derive narrative constructs through observational analysis of sports broadcasts, and design a technology probe that supports
                                                authoring using data prepared by our pipeline and narrative constructs derived from our observations. We evaluate our approach with
                                                experienced content creators and/or graphic designers to examine the benefits and challenges of authoring narrative visualizations in
                                                motion. All supplemental materials are described in the Supplemental Material Pointers section and are on OSF: osf.io/bq47n/.
                                                Index Terms—Visualization in motion, Storytelling, Technology probe, Visualization design




                                         1   I NTRODUCTION
                                         Sports videos are widely consumed, edited, and shared across social                 It is inherently difficult to design and prototype such visualizations [37],
                                         media due to the public’s interest in games and competitions. Content               even without initially considering storytelling elements, as they need to
                                         creators thus increasingly seek to present and explain sports events                stay coupled with moving data referents, encode dynamically updating
                                         to general audiences, not only as raw footage but also with related                 data, and remain suitable when the embedding context changes.
                                         data and visual effects that capture audiences’ attention, support their                Sports videos are particularly challenging for embedding visualiza-
                                         following of an event, and deepen their understanding. Recent work has              tions because they are inherently multimodal, combining video, speech,
                                         explored embedding visualizations, visual analytics, and visual effects             and textual elements. This diverse context adds difficulties to story-
                                         into videos across sports, including swimming [29, 37] and basket-                  telling, as each channel supports different aspects: video conveys raw
                                         ball [20, 39]. Regarding emphasizing the audience’s understanding of a              visual content, text provides additional information, such as metadata
                                         competition, researchers in the visualization community have explored               and results, and commentary tracks events over time. However, these
                                         how to augment videos with data-driven overlays guided by natural                   modalities remain loosely coordinated, resulting in fragmented nar-
                                         language commentary (NLP), including VisCommentator [41] for table                  rative structures. What remains underexplored is how to unify these
                                         tennis and Sporthesia [40] for racket-based sports. More generally, the             elements to tell data-driven stories through visual narratives in sports
                                         concept of “visualization in motion” [35] applies to all cases of em-               videos, shifting the authoring problem from simply embedding visual-
                                         bedded visualizations in sports videos when entire visualizations move              izations into video to coordinating data encodings, view changes, ani-
                                         across the screen, such as those attached to athletes or sports equipment.          mated transitions, and race events over time. Professional sports broad-
                                                                                                                             casts currently provide limited practical storytelling techniques: they
                                                                                                                             direct the audience’s attention by switching between different views,
                                         • Junhao Zhao and Lijie Yao are with Xi’an Jiaotong-Liverpool University.           emphasizing key moments through close-up shots [30], including audio
                                           E-mail: nemozjh@hotmail.com, yaolijie0219@gmail.com.                              commentary [41], and, for some sports such as swimming [29, 37], in-
                                         • Romain Vuillemot is with Université de Lyon, École Centrale de Lyon, CNRS,        jecting simple data text labels like speed to enable audiences to perceive
                                           UMR5205, LIRIS, F-69134, France. E-mail: romain.vuillemot@ec-lyon.fr.             information in an intuitive way. However, these practices primarily
                                         • Petra Isenberg is with Université Paris-Saclay, CNRS, Inria. E-mail:              rely on cinematic storytelling through camera work and scene editing,
                                           petra.isenberg@inria.fr.                                                          rather than on narratives that explicitly integrate data, views, and visual
                                         • Corresponding author: Lijie Yao.                                                  effects. Possible reasons include challenges in data preparation, which
                                         Manuscript received xx xxx. 202x; accepted xx xxx. 202x. Date of Publication        require both domain knowledge and processing skills, a lack of guid-
                                         xx xxx. 202x; date of current version xx xxx. 202x. For information on              ance for narrative visualizations in sports videos, and the absence of
                                         obtaining reprints of this article, please send e-mail to: reprints@ieee.org.       authoring tools, highlighting a clear research opportunity.
                                         Digital Object Identifier: xx.xxxx/TVCG.202x.xxxxxxx                                    We investigate how to support authoring narrative visualizations

                                                                                                                         1

in motion, using swimming as a case because of their rich dynamic                arise in design when reading a visualization is not the primary task. Re-
data, practical embedded visualizations (e.g., speed labels), and billions       searchers also examined mobile and wearable contexts. Islam et al. [11]
of global Olympic audience reach [10]. Previous investigation shows              outlined a dedicated research agenda on visualizations in motion for
that general audiences are interested in seeing more visualizations in           fitness trackers, while Grioui et al. [7, 8] conducted studies on the
swimming as they are very useful [37].                                           readability and design of micro-visualizations on smartwatches during
   To gather comprehensive tracking data rather than manual labeling,            movement. These works established the foundations of visualization
we developed an automatic multimodal data preparation pipeline                   in motion and explored questions related to perception and design. In
that produces structured, visualization-ready data from three easy-to-           contrast, our work uses visualization in motion in a storytelling context,
obtain inputs: a single race video, relevant commentary audio, and a             focusing on narrative authoring that unfolds over time.
competition name. To learn and be inspired by professional broadcasts
on how to organize narrative attention, we conducted an observational            2.3    Tools for Embedding Visualizations in Videos
analysis of broadcasts across swimming, basketball, and soccer. To               Authoring visualizations embedded in or synchronized with video re-
support content creators in authoring narrative visualizations in motion,        quires specific support beyond simple chart overlays. Existing work
we designed and implemented a technology probe [9], SwimComposer.                has explored this problem for both general-purpose data-video author-
Grounded in our structured data and observed narrative patterns, Swim-           ing and sports visualization. General-purpose data-video tools, such
Composer frames authoring as coordinating views, transitions, data               as DataClips [2], InfoMotion [31], and WonderFlow [32], support
layers, and pacing over time, enabling creators to compose story-driven          data-video creation through templates, structural analysis, or narration-
augmented race videos that explain a competition from start to finish            driven workflows. Other tools like Gemini [12, 13], AutoClips [25], and
rather than placing isolated overlays. To assess the benefits and under-         Roslingifier [27] focus on animated transitions and automation, while
stand the challenges of authoring narrative visualizations in motion,            more recent systems such as Data Player [24], Data Playwright [23],
we conducted an empirical evaluation with participants who are ex-               and Live Charts [38] incorporate intelligent assistance. These tools
perienced in content creation and graphic design. Our results show               advance data-video authoring, but they primarily focus on presentation-
that SwimComposer generally enables effective narrative authoring and            style videos, where the visualization is the main content, rather than
storytelling, with consistent authoring patterns, and remaining design           on embedding visualizations into existing video footage with moving
challenges. We end our paper with limitations, discussions and open              entities, camera changes, and unfolding events that are the main focus.
research challenges for narrative visualization in motion.                          Sports visualization research has explored coupling visualizations
                                                                                 with dynamic sports data in videos. For example, Stein et al. [28]
2     R ELATED W ORK                                                             linked soccer videos with movement data to support tactic analysis. Lin
We discuss here narrative and cinematic theory, which informs narrative          et al. [17,18] reflected on visualization research with sports experts and
techniques; visualization in motion, where our work lies; and tools for          further investigated immersive VR video analysis for high-performance
embedding visualizations in videos, related to our technology probe.             badminton coaching. Researchers also worked on helping general
                                                                                 audiences understand sports events. Chen et al. [41] proposed Vis-
2.1    Narrative Visualization and Data Videos                                   Commentator, embedding static and animated visualizations on static
                                                                                 table-tennis video frames to supplement commentary. They further
Cohn’s theory of visual narrative structure [6] noted that even simple           proposed Sporthesia [40], which extracted commentary data via NLP
image sequences can be interpreted differently, highlighting the role of         and overlaid corresponding visual designs again on static video frames.
narrative structure in organizing events into meaningful and commu-              Besides, Lee et al. [14] proposed Sportify, a visual question-answering
nicable forms. In visualization, narrative approaches similarly focus            system that embeds visualizations into basketball videos to help fans
on structuring information to guide audience understanding. Segel                understand tactics.
and Heer [22] proposed a design space, indicating that effective data               Apart from overlaying visualizations statically in videos, recent work
stories rely on ordering, emphasis, and transitions to communicate               has enabled visualizations to move with athletes in sports videos, which
meaning. Satyanarayan and Heer [21] further introduced Ellipsis to               is closer to our work. Lin et al. [20] designed Omnioculars, which at-
support authoring such narratives through data-driven stories. In data           taches visualizations to moving players in a simulated basketball game
videos, prior work further shows how cinematic techniques support                to improve the watching experience. Chen et al. [39] proposed iBall,
explanation. Amini et al. [1] highlighted camera framing and transi-             which embeds gaze-moderated visualizations in basketball videos and
tions; Cao et al. [4] identified narrative constructs such as emphasis           adapts the display according to the viewer’s gaze. Subsequently, Lin et
and sequencing; Li et al. [15] proposed GeoCamera to show how cam-               al. [19] proposed SportsBuddy to support authoring highlight basket-
era movements (e.g., pan, zoom, follow) can serve different narrative            ball clips through embedded visualizations and player tracking. More
purposes; and Shi et al. [26] characterized how animation and transi-            closely aligned with our swimming context, Yao et al. [37] proposed
tions support storytelling. More recently, Xu et al. [33, 34] investigated       SwimFlow, which enabled users to design, edit, and embed visualiza-
how transitions and temporal structure shape narrative flow, and pro-            tions in motion from a single view within swimming videos. Tang et
vided guidelines for creating openings and endings for data videos.              al. [29] examined when and for how long visualizations should appear
Together, these works suggest that narrative visualization in videos             in swimming videos and integrated their findings into SwimChrono.
relies on coordinating camera movement, transitions, emphasis, and                  Together, prior work has advanced data-video authoring, sports
temporal structure. We build on these insights in our technology probe           explanations, and the dynamic embedding of visualizations in sports
by exposing camera movement, transitions, and animation as authoring             videos. This line of work is closest to ours but mainly focuses on
operations for constructing narrative visualizations in motion.                  viewer engagement, highlighting, visualization embedding, or temporal
                                                                                 arrangements. Our work addresses a different authoring problem: full-
2.2    Visualization in Motion                                                   race storytelling for general audiences. We coordinate the visualization,
Yao et al. [35] defined “visualization in motion” as visual data repre-          moving entities, race events, views, and transitions over time, and shape
sentations used in contexts that exhibit relative motion between the             an entire competition into a coherent video narrative.
visualization and the viewer, demonstrating that people can read reli-
able information from visualizations at a fast speed and under irregular         3     A N AUTOMATIC M ULTIMODAL DATA P REPARATION P IPELINE
trajectories. Yao et al. [37] next explored embedding visualizations in          Our description begins with data preparation, which used to be the most
motion in a real-world swimming video. They investigated audiences’              labor-intensive step in our prior work on embedding visualizations into
data interests, proposed corresponding representations (we follow their          videos. Previously, we had to manually annotate data, such as athletes’
dedicated visualization designs for swimming data in this work), and             positions and event timestamps, or extract it using custom tools before
implemented an authoring tool. Yao et al. [36] then evaluated the user           aligning it across sources. This process was time-consuming, diffi-
experience of visualizations in motion, showing that many trade-offs             cult to reproduce, and hard to transfer across races. To address these

                                                                             2

        © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
        Transactions on Visualization and Computer Graphics.

                                                          Video Processing                                        Live Data:
                                                                                                                  Current Speed     Acceleration    Current Speed
      Recorded Video               Lane partitioning   Detection & Tracking       Live Data Extraction
                                                                                                                  Current Average Speed Time Diff to Swimmer

                                                                                                                   Distance Swam      Remaining Distance      Rank

                                                                                                                   Distance Diff to Leader         Elapsed Time

                                                                                                                  Time Diff to Record     Estimated Completion Time

                                                                                                                  Position Diff to Record     Speed Diff to Record
                                                          Audio Processing
 Audio Commentary                   Transcription        Name Normalization           Insight Extraction          Position Diff to Swimmer

                                                                                                                  Insights:
                                                                                                                   Leader Status     Chase Status    Tech Review

                                                                                                                  Lead Change       Record Watch     Result

                                                                                                                  Split Time    Final Time

                                                 Official Metadata Collecting                                     Athletes Information:
 Competition Name
                                                                                                                  Athlete Name      Country   Olympic Appearances
                               Official Source Linking     Data Retrieval       History Data Enrichment
                                                                                                                  Major Awards      Age

                                                                                                                  Records:
                                                                                                                  World Record      Olympic Record / Event Record

                                                                                                                  Personal Record


      Data Sources                     Automatic Multimodal Data Preparation Pipeline                                      Structured Data

Figure 2: Our automatic multimodal data preparation pipeline. Starting from a recorded race video, commentary audio, and a competition name, the
pipeline produces unified structured visualization data, including live data, event insights, athlete information, and records.



limitations, we designed an automatic multimodal data preparation               intervention. Existing systems often rely on manual labels or on super-
pipeline (Fig. 2). Our pipeline integrates video analysis, audio under-         vised models trained on a specific dataset. In contrast, we leverage the
standing, and metadata retrieval into a unified workflow, taking three          structural regularity of swimming videos with prompt-based segmenta-
easy-to-obtain inputs: a recorded race video, commentary audio, and a           tion and tracking, including three steps: lane-based spatial partitioning,
competition name. From these inputs, our pipeline produces structured           temporal segmentation and tracking, and live data extraction.
data organized into four temporally aligned groups: Live Data, Event            Lane Partitioning: In the bird’s-eye view, swimming lanes appear as
Insights, Athlete Information, and Records, ready for visualization. We         parallel and non-overlapping. As swimmers remain within their lanes,
describe our pipeline below, from data sources to video and audio pro-          each can be treated as an independent motion channel. We divide the
cessing and metadata retrieval. We release source code of our pipeline          frame into fixed lane regions and process them separately, simplifying
(see supp. material section for the pointer).                                   segmentation and reducing cross-lane interference.
3.1     Data Sources                                                            Detection and Tracking: Within each lane, we use SAM3 [5], a
                                                                                foundation model that supports prompt-based object localization and
To keep the input requirements minimal, we restrict our pipeline to             temporal tracking of the swimmer. As each region contains at most one
three simple data sources:                                                      swimmer after lane partitioning, a simple text prompt is sufficient to
Reordered Video: We used our own videos recorded under authoriza-               initialize the target, which is then propagated across frames to recover
tion at the 2024 Paris Olympic swimming races, combined from left-              positions. This reduces manual labeling and race-specific detector
and right-separated recordings by computer vision processing scripts            training, improving the adaptability of our pipeline across races.
from Yao et al. [37]. The resulting videos provide a bird’s-eye view (see       Live Data Extraction: From the segmented swimmer masks and
the example in “Recorded Video” under “Data Source” in Fig. 2) with             tracked positions, we derive lane-wise trajectories and compute time-
full context of the swimming pool and serve as input to our pipeline.           varying live data. Per frame, our pipeline records each swimmer’s
Audio Commentary: We collected commentary audio for the corre-                  horizontal position within their lane and computes instantaneous speed,
sponding race from official broadcasts when they are available. For             acceleration, and cumulative distance. By comparing positions across
races without official commentary tracks, we use commentary audio               lanes, our pipeline derives frame-level rankings and pairwise gaps.
from major media outlets, such as NBC Sports. This source captures              These per-frame metrics are smoothed over a short temporal window
event-level descriptions and insights of the race progression that are          to reduce noise from segmentation jitter.
often not explicit in the visual signal alone.                                     The result of video processing is a structured live data stream aligned
Competition Name: We used the competition name as a single com-                 with the race timeline. This stream serves as the dynamic foundation of
petition identifier, such as “Paris 2024 Men’s 50m Freestyle Final”, as         the live data layers in our technology probe and can be reused across
the entry point for metadata retrieval. This compact input is sufficient        races without lane-by-lane manual annotation.
to resolve the official event pages and retrieve both event-level and
athlete-level information without manual name collection.                       3.3     Audio Processing
   We use these inputs as they are widely available and provide comple-         Video-derived signals capture continuous motion but miss the narrative
mentary information: video for motion analysis, commentary for event            interpretations that commentators provide to audiences, such as leader
insights, and competition name for metadata. Together, they enable              introductions, close-ups, and takeovers. We therefore process commen-
data preparation without manual annotation.                                     tary audio to extract structured event insights through transcription,
                                                                                name normalization, and insight extraction, to supplement the video-
3.2     Video Processing                                                        derived data. For name normalization and insight extraction, we use an
Our goal for the video processing pipeline is to extract fine-grained,          LLM (GPT-5.4) with fixed prompts. We provide our prompts, output
time-varying performance data from race videos with minimal human               schemas, and validation scripts for both steps in the supp. material.

                                                                            3

Lead change         7 6.5%                                                       stage focuses on source resolution rather than field extraction: it maps a
 Lead status                                              28 25.9%               compact textual identifier to the correct Olympics and World Aquatics
Record watch       6 5.6%                                                        pages and establishes the source set for subsequent retrieval. AI at this
 Tech review                      14 13.0%                                       stage handles naming variations and keeps the input compact.
      Chase                                   21 19.4%                           Data Retrieval: After the target sources are resolved, the pipeline
      Result                                                  30 27.8%           performs structured extraction from the linked event pages. This stage
       Other 2 1.9%                                                              retrieves event-level fields, including athlete identities, lane assign-
                                                                                 ments, country information, result-related fields, and official record
Figure 3: Distribution of coded key moments across the proposed insight          markers such as the world and Olympic records. The extracted fields
types. 108 commentary units were coded as key moments across 15
                                                                                 are then normalized into a unified schema that can be used directly
races, and 106 of them (98.15%) were covered by our insight categories.
                                                                                 by the visualization system. This step provides the structured event
                                                                                 context for the target race. In addition, official split times and final
                                                                                 times are forwarded to the Insights group (Sec. 3.3), where they serve as
Transcription: We use WhisperX [3] to automatically transcribe the               timing-based narrative anchors alongside commentary-derived insights.
commentary audio. It segments speech into words and assigns each                 History Data Enrichment: Using the athlete identities from the previ-
word a start and end timestamp. This word-level temporal resolution is           ous stage, the pipeline retrieves athlete-level information from official
finer than sentence-level transcription and enables precise alignment            sources. These data include major awards, Olympic appearances, and
between commentary and race events in later stages.                              personal records, completing event-level metadata with athlete context
Name Normalization: Automatic transcription often produces in-                   useful for comparison-based visuals and narrative storytelling.
consistent spelling of athlete names due to accents, languages, and                 We restrict our pipeline to official sources, which provide stable
broadcast conditions. Using the official athlete roster retrieved by our         event-specific metadata and clearer provenance than open web search.
metadata pipeline, the LLM normalizes mentioned names to official                In this design, AI serves as the automation layer rather than a factual
athlete names. This step ensures that commentary reliably links to the           source: it parses the competition name, coordinates retrieval, and struc-
correct swimmers and is later synchronized with lane-level race data.            tures the output, while the facts remain grounded in official competition,
Insight Extraction: The LLM identifies any applicable predefined in-             event, and athlete pages. Because the same pipeline can be reused for
sight types for each normalized segment. These include lead change (a            new races with only a competition name as input, it also improves
change in the current leader), lead status (descriptions of who is leading       reproducibility. The final outputs are written into two structured groups
or maintaining an advantage), record watch (commentary about record              used later in our technology probe: Athlete Information and Records.
pace or record-breaking possibility), tech review (technical commentary
                                                                                 4     F ROM S PORTS B ROADCASTS TO N ARRATIVE S UPPORTS
on turns, underwater phases, or stroke execution), chase (close pursuit
between swimmers), and result (final outcome or placement). While                To understand how professional sports broadcasts narrate sports events
some of these events can be approximated from tracking data, they are            and to draw inspiration from professional practices, we analyzed three
primarily extracted from commentary as event-driven interpretations              widely watched broadcasts: the women’s 400 m freestyle swimming
that reflect how the race is narrated and perceived. These insights              final at the 2024 Paris Olympics (4 min), an NBA basketball game
capture moments that commentators emphasize to describe the race’s               between the San Antonio Spurs and the Charlotte Hornets (85 min), and
progression and highlight key moments (Fig. 3). We validated our                 a La Liga soccer match between Villarreal and Real Madrid (98 min).
insight design using commentary from 15 swimming races across five               We selected these broadcasts because they represent mature production
tournament series: the Olympic Games Paris 2024, the Olympic Games               practices across three widely followed sports and offer contrasting
Tokyo 2020, the World Aquatics Championships Doha 2024, the World                narrative conditions, from the lane-based swimming progression to the
Aquatics Championships Singapore 2025, and the Swimming World                    fast-paced basketball back-and-forth play to the broader soccer spatial
Cup 2025. The dataset covers both men’s and women’s events across                organization. Such diversity allows us to derive ideas for techniques
freestyle, butterfly, backstroke, breaststroke, and individual medley,           that can inform narrative authoring in swimming videos. We focus
with distances from 50 m to 800 m. We segmented the commentary                   on three aspects closely related to narrative authoring: camera views,
into short units and coded each as either a key moment or a non-key              transitions between views, and the treatment of key moments. Our
contextual comment. Only key-moment units were used for validation.              observations show how professional broadcasts shift narrative focus and
Of 136 units, 108 were key moments, and 106 were covered by our                  emphasize key moments. Rather than treating broadcasts as templates
proposed insight types, giving a coverage rate of 98.15%. This sug-              to reproduce, we use them as inspiration to derive narrative supports
gests that our insight design covers most commentator-emphasized race            for content creators in our probe. We report our concrete observations
events and is reliable enough for the insights layer in our system.              and counts from three broadcasts below (original data available in supp.
   The output of audio processing is a sequence of timestamped event             materials). Our findings are not intended to generalize to all broadcasts
insights. These insights do not reproduce commentary but abstract                per sport, but to illustrate patterns that can inform narrative authoring.
key narrative cues, often decomposing a single utterance into multiple           4.1    Transitions in Sports Broadcasts
structured insights. These insights are not meant to replace video-
derived signals but to complement them, serving as the foundation of             Since our goal is to identify patterns relevant to narrative authoring
the insights layer in our technology probe.                                      rather than build a detailed typology of broadcast cinematography, we
                                                                                 categorize views by the level of detail shown to audiences: overview
3.4   Official Metadata Collection                                               and focus-on. Across three broadcasts, we manually annotated 292 tran-
Traditional metadata collection often requires manual browsing of result         sitions and their timestamps (     50/292 from swimming,        108/292
pages, lane sheets, and athlete profiles. This process is tedious and can        from basketball, and       134/292 from soccer). Each transition starts
easily introduce inconsistencies across races. To reduce this burden,            when the broadcast moves from overview to focus-on and ends when
we built an AI-assisted metadata retrieval pipeline. Given a single              it returns to overview. We report our findings along three dimensions:
competition name, the pipeline resolves the target event, identifies             transition types, their usage, and functional moments.
the relevant official sources, extracts event-level metadata, and then           Transition Types and Their Prevalence: We identify three transition
enriches the result with athlete-level background and record data. The           types: hardcut, wipe, and zoom-in. Hardcut denotes a direct switch
pipeline has three stages: competition resolution and source linking,            between shots. Wipe replaces one shot with another through a moving
official event data retrieval, and athlete history and record enrichment.        boundary or animated broadcast graphic, such as a moving logo or
Official Source Linking: Given a competition name such as “Paris                 overlay that conceals the cut. Zoom-in indicates a camera movement
2024 Men’s 50m Freestyle Final”, the pipeline parses the name and                or reframing that brings a specific target closer into view. Across all
locates the corresponding official competition and event pages. This             collected broadcasts, hardcut was the most frequent transition type (

                                                                             4

       © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
       Transactions on Visualization and Computer Graphics.
218/292), followed by wipe (          66/292) and zoom-in (        8/292).          5     TOWARDS AUTHORING N ARRATIVE V IS IN M OTION :
This pattern varied by sport for our analyzed broadcasts: swimming                        A T ECHNOLOGY P ROBE — SwimComposer
used        42/50 hardcut,        8/50 zoom-in, and no wipe; basketball
                                                                                    Based on the structured data generated by our automated pipeline and
used       83/108 hardcut,       25/108 wipe, and no zoom-in; and soccer
                                                                                    the patterns observed in our broadcast analysis, we implemented Swim-
used        93/134 hardcut,       41/134 wipe, and no zoom-in.
                                                                                    Composer, a technology probe [9] for authoring narrative visualizations
Transition Use as Broadcast Status Cues: In these broadcasts, we ob-                in motion in swimming videos. Apart from supporting the embed-
served distinct transition patterns depending on whether the footage was            ding and direct manipulation of visual representations under motion,
live or a replay. In basketball and soccer, all hardcuts occurred in live           SwimComposer enables authors to construct narratives by embedding
footage, while almost all wipes (63/66) appeared in replays, suggesting             visualizations in motion in videos, coordinating between global and
that transition types may cue audiences to distinguish ongoing action               detailed views, tracking and comparing across swimmers, highlighting
from retrospective review. Swimming showed no such distinction: all                 key moments, and transitioning across narrative states. SwimComposer
50 transitions occurred within live footage, with no replay sequences               (Fig. 4) has four main parts (see Sec. 5.2). The videos we used in
observed. Such absence indicates that this swimming broadcast relied                SwimComposer are our own recordings authorized for the 2024 Paris
on within-live devices such as zoom-in to guide attention.                          Olympics, combined from left- and right-separated recording footage
Transition at Key Moments: Transitions were closely tied to key                     using the processing methods and scripts released by Yao et al. [37].
moments, though their prevalence varied across sports. In basketball,               Most visualization designs included in SwimComposer are from the
all transitions (108/108) were associated with at least one key moment,             dedicated swimming data representations proposed by Yao et al. [37].
most commonly 73/108 scoring, followed by 9/108 free throws, and                    For example, lines indicate world and Olympic records, while bar and
7/108 falls. In soccer, half of the collected transitions (67/134) aligned          speedometer/gauge charts represent speed-related information. For
with key events, including 23/67 falls, 9/67 out-of-bounds, 7/67 shots,             data not included in Yao et al.’s designs, we use text as the default
and 5/67 yellow cards. Swimming showed a distinct pattern: all zoom-                representation to keep the focus of our work on narrative authoring
ins (8/8) coincided with the emergence of the race leader, while only               rather than on proposing new graphical encodings. We developed the
5/42 hardcuts aligned with key events. This suggests that zoom-ins in               SwimComposer interface using web technologies, including JavaScript,
the swimming broadcast were not used as general-purpose transitions,                HTML, and CSS. The graphical implementation and motion rendering
but as focused narrative devices to emphasize leader-related moments.               were implemented using a GPU-accelerated PixiJS canvas overlaid on
                                                                                    the HTML video, enabling smooth, real-time rendering. The input
4.2   Narrative Structures in Broadcast Videos                                      to SwimComposer includes the structured race data generated by our
                                                                                    pipeline described in Sec. 3. At load time, SwimComposer ingests the
Across the three broadcasts, we observed consistent narrative structures            pipeline outputs and instantiates the default representation for each data
in how views, transitions, and key moments guide audience attention                 item. We next explain our design considerations of SwimComposer,
over time. We summarize these structures along three dimensions: view               followed by a description of its user interface. SwimComposer can be
types, connections between views, and emphasis methods:                             accessed at 43.163.231.237/.
Different Views: Although our collected entities do not quantify
view distribution, we consistently observed a recurrent alternation be-             5.1    Design Considerations
tween two complementary viewing modes across all three broadcasts:
                                                                                    Our broadcast analysis in Sec. 4 suggests that authoring narrative visual-
overview and focus-on. Overview maintains the competition’s overall
                                                                                    izations in motion requires different views to guide attention, transitions
state, preserving spatial context, progression, and relations among ath-
                                                                                    between views, and emphasizing key moments to unfold the race. We
letes, while focus-on directs attention to a specific athlete, action, or key
                                                                                    derive four design considerations for our technology probe:
event, such as a leading swimmer, a scorer, or a foul. This recurrence
shift suggests it may reflect a common narrative operation in broadcast              DC1 Accessible Data and Editable Representations: A major dif-
practice and indicates that narrative authoring in motion should support            ference between our work and professional broadcasts is that our nar-
both global and detailed views, as well as creators’ decisions about                ratives are driven not only by race progression but also explicitly by
when to move between them.                                                          data. While our pipeline from Sec. 3 produces rich structured data,
                                                                                    these data must be accessible and editable within the technology probe
View Connection: Hardcut was most often used during live play to                    to support narrative construction. This enables users to select, design,
connect views, while Wipe appeared mainly around replay or broadcast-               embed, and adapt data representations in video to better explain the
graphic segments in the two broadcasts of basketball and soccer, sig-               race. We organize the available data following the categories derived
naling a shift from live progression to retrospective review. In the                from our pipeline: live data, insights, athlete info, and records.
analyzed swimming broadcast, zoom-in served as a dedicated emphasis                  DC2 Different Views: Our broadcast analysis showed that narratives
method, directing audiences’ attention to a specific swimmer, typically             across all three broadcasts were organized through a consistent alter-
the leader or another athlete of immediate narrative interest. These                nation between global and detailed views. The global view maintains
findings show that transitions do more than connect views: different                the race’s overall state, while the detailed view focuses on specific
transition types signal how audience attention is being redirected.                 athletes or key moments. In swimming, however, race understanding
View Emphasis: Shifts between overview and focus-on often occurred                  additionally relies on comparing athletes across lanes to explain dis-
around key moments, such as scoring, fouls, stoppages, and replays                  tance differences, lead changes, and turns. We therefore include three
in basketball and soccer, and start (diving), turns, emerging leaders,              views in our technology probe: overview for all swimmers, tracking for
overtakes, and record-breaking in swimming. In swimming, we ob-                     individual athletes, and comparison for relating multiple swimmers.
served zoom-ins consistently co-occurred with leader-related events,                 DC3 Transitions between Views: According to our broadcast obser-
suggesting that certain transitions were reserved for narratively impor-            vations in Sec. 4, transitions, including hardcut, zoom-in, and wipe,
tant progression. This pattern shows that narrative authoring could                 are commonly used to shift views or emphasize moments. To provide
benefit from event-driven emphasis, enabling creators to identify key               greater flexibility, we also include dissolve, drawn from cinema to
moments and structure the timing and intensity of narrative attention.              convey temporal continuity, and animated pixel-level correspondences,
   In summary, based on our analyzed broadcasts, audiences’ atten-                  which we call smooth, to support gradual graphical change. Transition
tion is guided through three elements: alternating between two views                choices depend on view characteristics. For example, an overview can
(overview and focus-on), using transitions such as hardcut, wipe, and               transition to tracking via zoom-in, as the focus shifts from global con-
zoom-in for view shifting, and aligning these transitions with key mo-              text to a single swimmer. This is less suitable for comparison, which
ments. Our observations suggest that, in addition to data, authoring                requires more space to assess relative distances and lead changes. We
narrative visualization in motion also requires support for views, transi-          thus provide hardcut for both tracking and comparison; zoom-in, wipe,
tions, and events to unfold the race over time.                                     and dissolve for tracking, and smooth transitions for comparison.

                                                                                5

                                                b1                                                                     d1                      d2                    d3                    d4
                                                                              b5
                             Load video and data
       a1             b2                                                     Switch views

                                                                                                                  Configure settings

   Add a data layer




                                                                                                                            Tracking in follow mode                       Tracking in pan mode

       a2             Overview in standard highlight mode                                            b4
            a3                                                          b3
       a4
                                    c4                                             Export video
                            c2
                              c3
                                                       Temporal arrangement
                             c1
                                                                                                                        Comparison in overlay mode with historical data panel


Figure 4: The SwimComposer workspace, interactions, and example illustrations of different views. a Layer Library organizes race information into
four categories: a1 Live Data, a2 Insights, a3 Athlete Information, and a4 Records. b Narrative Viewing Panel has b1 a video selector and b3
play controls, b2 displays the race video with embedded data layers and provides b5 three view selectors: Overview, Tracking, and Comparison. It
additionally has b4 an export button for exporting final designs. c Narrative Timelines arrange the temporal composition of all narrative elements:
 c1 Layer Segments, c2 View Mode Segments, c3 Playback Speed, and c4 Preview. d Configuration Panels provide d1 Overview Settings
including highlight modes and transitions, d2 Tracking Settings including tracking modes, zoom level, transitions, and animation speed, d3 Compari-
son Settings including comparison mode, transitions, and animation speed, and d4 Layer Settings including representation selection, placement,
and design parameters. Users first load video and data . They can then add a data layer or switch views . They configure settings for narrative elements,
and adjust their temporal arrangement . Once complete, they export video . Overview in standard highlight mode illustrates highlighting swimmers in
lanes 2, 6, and 7. Tracking in follow mode and Tracking in pan mode show two tracking modes. Comparison in overlay mode with historical data panel
demonstrates the overlay effect, accompanied by selected data dashboards.



 DC4 Flexible Temporal Arrangement: Narrative explanation in                                    tracted by our pipeline from commentary audio and official race data.
sports videos depends on timing at multiple levels. For data, creators                          These include lead status, tech review, chase status, split times, and
need to determine not only what and how to show it, but also when                               race results. Rather than requiring creators to manually identify which
and for how long. For view transitions, they need to decide when to                             moments deserve emphasis, insights provide ready-to-use narrative
shift views and set an appropriate transition pace to maintain perceptual                       anchors ( DC1 ) that can be placed on the timeline to structure the story.
comfort. For the video, creators require standard play controls such                             a3 Athlete Information layers provide background and identity context
as fast-forward and slow-motion. We thus include a flexible temporal                            about each swimmer, including name, nationality, age, major achieve-
arrangement at three levels in our technology probe: animation speeds                           ments, and Olympic history. These layers help establish who is compet-
for transition pace; timelines for specifying and adjusting the timing                          ing and why a particular swimmer matters, supporting the introductory
and duration of each data element and view; and playing speed controls                          or contextual elements of the narrative.
for adjusting the speed of both the video and embedded visualizations.                           a4 Records layers display reference benchmarks: world/Olympic
                                                                                                records and personal bests. Shown alongside live data, they help audi-
5.2   SwimComposer Workspace                                                                    ences immediately see whether a swimmer is on pace to break a record
The SwimComposer workspace includes four parts: a layer library                                 or how the current race compares to historical performances.
 a that organizes our structured data categories, a narrative                                   Narrative Viewing Panel (Fig. 4 b ): This panel allows creators to
viewing panel b with video selection, play controls, and view                                   preview the race video with embedded data layers. It includes b1
mode selectors, a set of narrative timelines c for temporal                                     video selection, b2 a video canvas, b3 playback controls (play/pause
composition of all narrative elements, and a set of configuration                               and speed slider), b4 an export button (see Export for details), and
panels d that provide dedicated controls for each narrative element.                             b5 view mode selectors (i.e., Overview, Tracking, and Comparison;
Together, these components support creators in deciding what data,                              see Configuration Panels for details) to support switching between
when and how (most designs follow Yao et al. [37]; otherwise, we                                narrative views ( DC2 ). Creators can switch views at any point, with
use text by default) to present, which view to adopt, when and how to                           each change recorded as a timeline segment, making view shifts an
transition between views, and when and how each element appears and                             explicit part of the authored narrative.
disappears. Concrete illustrations are in Fig. 4.                                               Narrative Timelines (Fig. 4 c ): The set of timelines supports tempo-
Layer Library (Fig. 4 a ): To support data-driven authoring ( DC1 ),                            ral composition of all narrative elements, including data layers, views,
the layer library organizes all available race data generated from our                          and transitions ( DC3 , DC4 ), where all elements are represented as
pipeline into four categories below and exposes them as editable layers:                        editable segments for arrangement and adjustment:
 a1 Live Data layers represent continuously evolving performance                                 c1 Layer Segments: Each active layer appears as a timeline segment,
metrics computed from the race video, including speed, acceleration,                            supporting creators to control its visibility and split it into multiple
distance swum, current ranking, and gap relative to other swimmers or                           intervals. This enables information to appear at narratively appropriate
records. Each metric can be displayed using different visual represen-                          moments, rather than remain statically visible throughout the video.
tations. Creators can choose and adjust design parameters in the layer                           c2 View Mode Segments: View mode changes are also represented
configuration panel (see Configuration Panels for details).                                     as timeline segments, thereby structuring view shifts into temporal
 a2 Insights layers surface key narrative moments automatically ex-                             order. For example, a creator may begin a race with an overview,

                                                                                            6

       © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
       Transactions on Visualization and Computer Graphics.
switch to tracking to follow the leader in the middle, and then move to          a digital consent form; only those who consented proceeded to the
comparison to highlight tiny differences in the final meters.                    pre-questionnaire, which collected demographics, content-creation ex-
 c3 Playback Speed: The timeline allows creators to assign different             perience, video-editing experience, visualization/infographic literacy,
playback speeds (via speed slider in the narrative viewing panel) to dif-        and familiarity with swimming races. Participants were then introduced
ferent intervals. This supports pacing control by slowing key moments            to SwimComposer through a short video (available in supplemental
for emphasis and speeding up less eventful segments.                             materials), followed by hands-on training with a 2024 Paris Olympics
 c4 Preview: The video canvas updates in real time as creators scrub             men’s 50 m freestyle final video. During training, they explored Swim-
through or play the timeline, rendering all active layers, the current           Composer and could ask questions freely. Participants then completed
viewing mode, and any transitions at the corresponding point in time.            the main task: authoring a narrative video with SwimComposer based
This immediate visual feedback allows creators to evaluate their author-         on our recorded and combined footage of the 2024 Paris Olympic
ing decisions in context rather than working from an abstract script.            women’s 100 m butterfly final (1 min 2 s). They first had 3 minutes
Configuration Panels (Fig. 4 d ): The right side of the workspace                to preview, fast-forward, slow down, or navigate within the footage,
holds four configuration panels: Overview settings, Tracking settings,           followed by 5 min to draft and explain an authoring plan on paper while
Comparison settings, and Layer settings:                                         keeping access to the footage. They then had 15 minutes to create
 d1 Overview Settings control how swimmers are highlighted within                their video using SwimComposer. After the authoring task, participants
the global view, offering four styles with different narrative effects.          completed a post-questionnaire. They first orally described how their
Standard softly dims the surrounding lanes while keeping the full                final video differed from their initial plan. They then rated five state-
race context readable. Spotlight darkens the area outside the selected           ments on a 7-point Likert scale (1: strongly disagree; 7: strongly agree):
swimmer more strongly to concentrate the attention. Edge Bracket                 whether they could find the needed functions, found SwimComposer
emphasizes lane boundaries with bracket-like marks near the pool                 easy to use, felt SwimComposer supported their creative process, felt
edges, supporting moments such as turns or finishes. Blur Context                SwimComposer helped turn race data into a coherent video story, and
blurs the surrounding region while keeping the selected swimmer sharp.           were satisfied with their created content. Participants briefly explained
We provide hardcut and smooth transitions for highlighting.                      each rating. Finally, they orally answered open-ended questions about
 d2 Tracking Settings control how attention follows a selected swim-             their authoring process, including when they chose Overview, Tracking,
mer over time, including two modes, with a zoom slider provided                  or Comparison, how they applied Transition effects, and how they
for determining the tracking scope. Follow keeps the selected swim-              selected, showed, switched, or hid data. They were asked for general
mer centered, simulating a side-view tracking shot (see Fig. 4:                  comments (optional) before ending.
 Tracking in follow mode ), as if the camera were moving with the                   Depending on participants’ availability, sessions were conducted
swimmer. We used homography transformations to implement the                     either in person or remotely. In person, participants accessed Swim-
follow function, enabling flexible simulation from different viewpoints          Composer through a local server on our laptop (a MacBook Pro 14-inch
of our videos. The view simulation applies to embedded visualizations            with an Apple M1 Pro chip and 16 GB RAM); remotely, they used a
as well. Pan moves more gently while maintaining a wider and stable              public server on their own desktops or laptops. Based on our internal
view (see Fig. 4: Tracking in pan mode ). This panel provides four               tests and pilot study, each session took approximately 60 min.
transitions as well as animation speed for shifting between global and           6.2   Participants
detailed views ( DC3 , DC4 ): hardcut switches immediately to the new
view, zoom lens animates a continuous push-in, dissolve blends for a             We recruited participants through social media (e.g., WeChat, RedNote),
softer transition, and wipe introduces a broadcast-style effect.                 our institutional mailing list, and the authors’ networks, targeting in-
 d3 Comparison Settings control how multiple swimmers are selected               dividuals with experience in content creation (i.e., vloggers), video
and compared, including two layouts. Side-by-Side separates selected             editing (i.e., animators), or graphic design (i.e., designers); basic knowl-
swimmers into aligned strips for direct comparison. Overlay places               edge of visualization and swimming was considered a plus. Eligible
selected swimmers on a blurred background, preserving continuity                 participants were at least 18 years old, proficient in English, and did
with the original footage. This panel also provides transitions (hardcut         not have motion sickness. Participation was voluntary, and participants
and smooth) and animation duration for introducing comparison views              could withdraw at any time, with withdrawn data excluded from analy-
( DC3 , DC4 ). In addition, a History Data panel displays real-time data         sis. Each completed participant received a 12.5 € gift card, above the
dashboard(s) of selected live data metrics for the chosen swimmers,              local minimum legal hourly wage.
supporting inspection of gaps and trends.                                           We totally had 9 participants: 5/9 ♀ and 4/9 ♂, aged 18–54 3 5 0 1 0 0 1 .
 d4 Layer Settings control the design configuration of the selected data         Participants had diverse backgrounds in visualization, content creation,
layer. It includes options for representation, placement, appearance,            sports, and professional media production, with several combining
and layer-specific parameters. These settings determine how a layer is           multiple roles. We report their main professions here, with details in
shown, where it is placed, and which specific options it uses, such as           the supplemental materials:          4/9 participants identified as content
active lanes or reference targets.                                               creators or vloggers, including a sports influencer with over 50,000
                                                                                 followers (P5), a vlogger (P4), a visualization design professor (P9),
Export: After completion, creators can export their designs as a stan-
                                                                                 and an animation-design PhD student (P6).             6/9 had professional
dalone video (with optional data dashboard(s)) and/or a configuration
                                                                                 or trained backgrounds in graphic/visual design, video editing, or vi-
.json file. Our export captures all final settings, producing an aug-
                                                                                 sualization, including a professional video editor for national central
mented race video ready for sharing or further editing.
                                                                                 television (P8), a graphic designer with 5+ years of experience (P7),
6    E VALUATING N ARRATIVE AUTHORING IN M OTION :                               a final-year visualization PhD student (P2), and an undergraduate vi-
     A U SER S TUDY                                                              sualization thesis student (P1). P3 was a certified national master of
                                                                                 sports in swimming.         Almost all participants had content creation or
Rather than evaluating SwimComposer as a complete video-editing tool             video-editing experience: 6/9 had 5+ years (P2, P4, P6, P7, P8, P9), 2/9
in terms of usability, functionality, or production readiness, we evaluate       had 2–5 years (P1, P5), and 1/9 had <1 year (P3).           More than half
it as a technology probe to investigate the benefits and challenges of           used video-editing tools at least sometimes: 1/9 daily (P5), 2/9 always
authoring narrative visualizations in motion. We received ethics ap-             (P2, P6), 3/9 sometimes (P1, P4, P8), 2/9 rarely (P7, P9), and 1/9 never
proval for our study from our institution’s ethics review board (XJTLU,          (P3).       More than half had experience reading or creating visualiza-
№ ER-LRR-11000180720240828231725). We pre-registered our study                   tions/infographics: 4/9 regularly (P1, P2, P6, P9), 2/9 occasionally (P4,
on OSF (osf.io/zf7a9/).                                                          P8), and 3/9 little to none (P3, P5, P7).      Almost all participants were
6.1 Procedure, Main Task, and Apparatus                                          familiar with swimming: 7/9 had watched some Olympic swimming
                                                                                 races (P1, P4, P5, P6, P7, P8, P9), P3 watched almost all races, and P2
We prepared all the questionnaires (available in the supp. materials)
used in our study on LimeSurvey [16]. Participants first completed                  1 Age ranges: 18–24, 25–34, 35–44, 45–54, 55–64, and 65 or older.


                                                                             7

           1 = Strongly disagree       2       3       4   5           6   7 = Strongly agree            MED   AVG    SD
                                                                                                                                 P1
                                                                                                                                 P2
 Features Coverage                             4                   3                2           100.0%    6    5.78   0.79       P3
 Ease of Use 11.1%        1        1           3               3           1       77.8%                  5    5.11   1.37       P4
                                                                                                                                 P5
 Authoring Support                         3               3                   3                100.0%    6    6.00   0.82
                                                                                                                                 P6
 Visual Storytelling                               6                           3                100.0%    6    6.33   0.47
                                                                                                                                 P7
 Result Satisfaction                       3                   4                    2           100.0%    6    5.89   0.74       P8
                                                                                                                                 P9
                                                                                                                                      Overview   Tracking   Comparison   Live Data   Insights   Athletes Information   Records
Figure 5: Distributions of participant ratings on SwimComposer ’s feature
coverage, ease of use, authoring support, visual storytelling support, and
                                                                                                                                      Figure 6: Authoring patterns of views and data layers over time.
satisfaction with results on 7-point Likert scales, along with corresponding
medians (MED), means (AVG), and standard deviations (SD).

                                                                                                                                 final chase among the top three swimmers), and shifting their narra-
did not follow swimming races. Fewer participants (typically <3 per                                                              tive focus (× 3; e.g., P7 expanded the introduction from the Chinese
category; details in supp. materials) followed international, continental,                                                       swimmer to the leader, while P8 highlighted the American instead of
national, or regional swimming competitions.                                                                                     the planned Australian swimmer). Additionally, P8 wanted to include
                                                                                                                                 Personal Record data, with his own designed representation.
6.3       Data Collection and Analysis                                                                                           Features Coverage:         All 9 participants said the available data and
We collected participants’ demographic and background responses,                                                                 features were sufficient to produce coherent narrative videos. For exam-
Likert-scale ratings, oral responses to open-ended questions, their draft                                                        ple, P4 found the data comprehensive and supported authoring content
plan written/sketched on paper, and the videos authored with SwimCom-                                                            suitable for general audiences, and P9 said our core functions met ex-
poser. We audio-recorded and transcribed their open-ended responses                                                              pectations for sports broadcasting. While        5/9 participants reported
for analysis. For Likert-scale ratings, we counted the ratings for each                                                          missing some professional editing features, including overlay layers,
item and descriptive statistics, including median, average, standard                                                             masking, and more flexible layer stacking (P2), keyboard shortcuts and
deviation, and rating distribution per Likert item. For open-ended re-                                                           timestamp tick marks (P8). In addition, P3 described the interface as
sponses, one author initiated a codebook, coded the transcribed text                                                             crowded, and P7 needed to test labels to understand their functions. We
for each question independently, then discussed ambiguous cases with                                                             discuss the limitations on functionalities in Sec. 7.
another author. These two authors repeated this process until reaching                                                           Ease of Use:        5/9 participants reported that our technology probe
a final agreement. We conducted an observational analysis of all videos                                                          became reasonably usable after brief exploration. For example, P1
authored by our participants, from which we hope to understand the                                                               found the interface complex at first but became easier over time, while
patterns underlying the narrative process of visualizations in motion.                                                           P2 and P3 quickly understood and used the features. In contrast,
                                                                                                                                 2/9 participants (P4, P6) reported a high initial learning burden due
6.4       Results                                                                                                                to the number of features.          3/9 participants (P7–P9) noted mis-
We report results in two parts. The first includes quantitative data from                                                        matches with familiar video-editing interfaces, and preferred more
Likert-scale responses and participants’ narrative choices and processes                                                         direct timeline control. We further discuss the usabilities in Sec. 7.
recorded in their .json files. The second presents qualitative findings                                                          Authoring Support:        5/9 participants said that SwimComposer sup-
derived from coding and observational analysis.                                                                                  ported their authoring process by providing inspiration, particularly
Ratings on Likert Scales: Participants rated SwimComposer posi-                                                                  through Insights. P2 described Insights as effective in directing atten-
tively across all five 7-point Likert items (Fig. 5). Features coverage,                                                         tion and establishing an authoring starting point. P5 noted that some
authoring support, visual storytelling, and results satisfaction were con-                                                       features actively triggered new narrative directions during editing.
sistently rated above neutral, with high medians and averages and low                                                            4/9 participants said our features sufficiently support their authoring
variance. For ease of use, two participants rated it at or below neutral;                                                        process: For example, P1 said that SwimComposer supported her in-
reasons are discussed in the qualitative analysis.                                                                               tended race explanation, and P7 stated that it met most of her authoring
                                                                                                                                 needs.       2/9 participants (P4, P8) noted that authoring support was
Observed Authoring Patterns: We present participants’ authoring pat-
                                                                                                                                 contingent on overcoming an initial learning hurdle. As P4 explained,
terns of views and data layers over time in Fig. 6. We report transition
                                                                                                                                 SwimComposer became supportive after he understood the features.
patterns and concrete statistics for views and data layers below:
Views: On average, participants spent 46.6 s in Overview, 7.3 s in                                                               Visual Storytelling:      7/9 participants reported that the available data
Tracking, and 8.0 s in Comparison, confirming that the global view                                                               were sufficient, and multiple views supported the visual storytelling of
served as the main storytelling vehicle while the other two modes                                                                the race. P3 noted that the data clearly conveyed key aspects, e.g., speed,
functioned as emphatic devices for key moments.                                                                                  acceleration, turns, and gaps. P5 found that the visualizations made race
                                                                                                                                 information easier to present to viewers. P9 described the embedded
Transitions: Since Zoom Lens and Smooth were default settings, all 9                                                             visualizations, combined with view changes and lane comparisons,
participants used them. 2/9 participants used other transitions: P5 used                                                         helped structure the race narrative.        2/9 participants said that pre-
Wipe once, P8 used Hardcut twice, and no participant used Dissolve.                                                              structured data reduced the authoring burden from the original video. P2
Data Layers: Live data accounted for          61.1% of the total authored                                                        noted that SwimComposer paired data with appropriate visualizations,
layer duration, followed by athlete information           22.1%, records                                                         allowing her to focus on layout and style rather than manual analysis. P6
(9.2%), and insights (7.7%).                                                                                                     explained that, even without prior experience, SwimComposer helped
Rating Explanations’: We report participants’ explanations for their                                                             her create content that looked clear and professional.
ratings. Participants could express multiple opinions and comment on                                                             Result Satisfaction: All participants expressed overall satisfaction with
both the reasons for their ratings and any deductions. As such, the                                                              their final videos. Two participants explicitly compared their results
following results are based on coded open-ended responses and may                                                                with those achievable in professional video editing tools. P5 was quite
not directly match Likert-scale counts; totals may also exceed 9. We                                                             satisfied, noting that recreating the same visualizations in standard
present the findings in the order of the questions:                                                                              video editing tools would require substantially more time and effort.
Narrative Plan Changes:           6/9 participants adjusted their initial                                                        Similarly, P7 thought that SwimComposer produced better results than
plans when editing, while the remaining 3 mostly followed their orig-                                                            attempting to achieve the same effects in professional video editing
inal plans. Changes included adding data layers (× 4; e.g., P1 added                                                             tools. P4 was particularly satisfied, saying that the video clearly con-
Acceleration near the race end to convey sprint tension), adjusting tem-                                                         veyed the swimmer’s background, the first 50 m performance, and final
poral arrangement (× 5; e.g., P5 added more focus segments during the                                                            sprint in a way that general audiences could follow. Two participants

                                                                                                                             8

       © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
       Transactions on Visualization and Computer Graphics.
said they would like to further polish their videos.                             The embedding locations of visualizations in motion also need to be
Authoring Strategies: Below, we report participants’ answers to open-            continuously adjusted; otherwise, visualizations may detach from the
ended questions on their authoring strategies:                                   data referent or worse, convey misleading information. This creates
Views:        All participants used Overview to maintain global race             an inherent trade-off: richer controls may support more precise and
context. For example, P4 used it at the race start to help audiences             flexible storytelling, but would also increase learning cost and inter-
understand the race as a whole, while P8 found it essential for conveying        action burden. We observed this in layer control: Prior tools like
overall standings.         All participants used Tracking to focus on            SwimFlow [37] supported flexible layer stacking, but participants found
specific moments or swimmers: P1 used it near turns to closely follow            it hard to manage and preferred direct timeline control. We simpli-
leading swimmers, and P5 used it when front swimmers were close to               fied layer management in SwimComposer, yet experienced participants
each other.       All participants used Comparison to clarify the race           requested finer-grained control. A similar tension appears in visual rep-
end: P3 applied it near the race finish to compare leading swimmers and          resentation: although we provided dedicated swimming encodings [37],
highlight medal competition.         Two participants (P1, P8) mentioned         some participants wanted to design their own. However, designing
shifting between Overview and Tracking to control narrative focus.               readable visualizations in motion that evolve with moving referents
                                                                                 is difficult even for experienced designers, and becomes harder for
Transitions:       5/9 participants explicitly described Zoom Lens as
                                                                                 non-experts. Concrete guidelines are thus required to deal with such
effective for drawing attention to details at specific moments. For exam-
                                                                                 trade-offs, for example, which features should be prioritized, what level
ple, P4 found it visually appealing without introducing a strong sense
                                                                                 of manipulation granularity is appropriate, and which interaction tech-
of discontinuity.       4/9 participants responded positively to Smooth,
                                                                                 niques best support each authoring operation. These questions remain
describing it as supporting continuity; P2 found it more comfortable
                                                                                 open and are central to balancing functionality, usability, and narrative
and less abrupt than hardcuts.           Three participants (P6, P8, P9)
                                                                                 expressiveness when supporting visualizations in motion.
treated transitions as secondary to deciding what to show and when to
shift. As P9 explained, given the limited session time, his priority was         Shared Narrative Structures, Divergent Authoring Needs: Partic-
shaping the narrative rather than exploring transition styles.                   ipants with diverse backgrounds independently developed a similar
                                                                                 narrative structure: Overview served as the backbone, while Tracking
Data Layers:          7/9 participants followed a similar event-driven
                                                                                 and Comparison were used for key moments. Data layers followed a
strategy: they began with Athlete Information (e.g., athlete name, na-
                                                                                 similar event-driven progression, moving from athlete metadata to live
tionality) to establish context, transitioned to Live Data (e.g., current
                                                                                 race states, and finally to results. This consistency suggests that nar-
speed, rank, acceleration) during the race, and returned to Athlete In-
                                                                                 rative authoring for visualizations in motion may depend more on the
formation and result layers near the finish. For example, P3 started
                                                                                 event’s temporal logic than on participants’ backgrounds. Yet, partici-
with nationality and athlete name, showed current speed in the first
                                                                                 pants’ backgrounds shaped what they expected from SwimComposer.
half, highlighted acceleration before the turn, and referenced the gap to
                                                                                 Participants with video-editing experience treated it as an editing tool
the world record near the end. P8 kept rank visible for most of the race,
                                                                                 and expected professional workflow features, while those in visualiza-
saying the turn state was a key moment, and put the result at the end.
                                                                                 tion/design focused more on representation and narrative choices, and
     Two participants (P2, P6) adopted a more data-driven authoring
                                                                                 audience guidance. Notably, P3, the professional swimmer with no
strategy. P2 said she relied primarily on Insights, then adjusted the
                                                                                 editing/visualization background, strongly preferred text for its similar-
layout and style of other layers to emphasize selected moments.
                                                                                 ity to practical broadcasts. Thus, participants’ backgrounds determined
General Comments: We collected participants’ general comments for                how they treated and used our probe and the features they cared about.
both our technology probe and our study (optional questions):                    Open Challenges for Authoring Visualization in Motion: We work
To Our Technology Probe:           5/9 participants described SwimCom-           on swimming for its rich data and motion, near-linear trajectories that
poser as already strong. For example, P9 found it well designed for              support tracking [35], and the availability of videos [37]. We started
the specific use case of post-editing and replaying of race videos in            from a bird’s-eye view, using homographic transformations to simu-
sports broadcasting. P2 said that it substantially reduced the effort re-        late alternative viewpoints and panning to simulate camera movement,
quired for race analysis.      5/9 participants also provided suggestions,       allowing us to first study authoring visualizations in motion within a
mainly on usability and layout. P4 suggested a more intuitive feature            relatively stable spatial structure. Our setup reveals what remains diffi-
organization for broader users. P8 noted that although SwimComposer              cult. Real broadcast scenarios involve both moving athletes and moving
aligns well with swimming data, usability could be further improved.             cameras, where the solution is not simply to apply multi-homography
P2 additionally requested more visual representation options.                    transformations to visualizations in motion, as they need to be readable,
To Our Study:         3/9 participants (P2, P8, P9) said our study was           appropriately embedded, and properly associated with their referents.
overall great.      2/9 participants (P1, P8) reported no concerns.              For example, when an athlete temporarily leaves the camera view,
3/9 participants (P4, P7, P9) said practically, they would not make a            should the corresponding visualization disappear, remain as contextual
plan before editing. Specifically, P4 preferred planning while editing.          information, or move to an extended display space, i.e., cross-reality?
   Overall, participants rated SwimComposer positively with some                 When athletes overlap in some perspectives, for example, when the
reported learning cost and missing features, which we further discuss            camera points from the long side of the swimming pool, how should
in Sec. 7. Their authoring patterns were consistent: Overview served as          embedded visualizations avoid occlusion while preserving correct ref-
the main scaffold, complemented by Tracking and Comparison, while                erents? These questions point to broader challenges in dynamic layout,
data layers followed an event-driven progression from metadata to live           spatial embedding locations, and narrative continuity for visualizations
data and outcomes. Insights and structured data supported authoring by           in motion. To explore the extendability of our work, we additionally
providing entry points, inspiration, and reduced analysis effort.                authored a real Olympic running broadcast video with a moving camera,
                                                                                 using our data preparation pipeline presented in this paper and Swim-
7   D ISCUSSIONS AND L IMITATIONS                                                Composer features. We do not include the video here due to copyright
Robustness in Functionality, Usability, and Narrative Expressive-                restrictions, but provide it in our OSF repository (see supp. material).
ness: Although participants rated SwimComposer positively overall,
our results reveal a tension between ease of use and feature coverage.           8   C ONCLUSION
While SwimComposer is a technology probe, this tension is important
to discuss as it points to a broader design challenge for complete tools.        We investigated how to author narrative visualizations in motion in
Visualizations embedded in sports videos are not decorations; they               swimming videos. We proposed an automatic multimodal data prepa-
encode dynamic data, often update rapidly, and need to remain percep-            ration pipeline, conducted an observational analysis, implemented a
tually and semantically connected to their data referents. Authoring             technology probe to support the authoring process, and evaluated it
visualizations in motion thus requires more than conventional video              through an empirical study. We discussed and proposed open research
editing, including data-, design-, and motion-oriented controls [37].            opportunities for authoring visualizations in motion.

                                                                             9

S UPPLEMENTAL M ATERIAL P OINTERS                                                              https://www.olympics.com/ioc/news/around-5-billion-peo
                                                                                               ple-84-per-cent-of-the-potential-global-audience-follo
The pre-registration for our empirical study can be found at osf.io/
                                                                                               wed-the-olympic-games-paris-2024, 2024. Accessed: 2026-03-31.
zf7a9/. Respectively, we also share our (a) source code for our data
                                                                                               2
preparation pipeline presented in Sec. 3, including our implemented                       [11] A. Islam, L. Yao, A. Bezerianos, T. Blascheck, T. He, B. Lee et al. Re-
LLM skills with prompts, schemas, and validation scripts; (b) ob-                              flections on visualization in motion for fitness trackers. In MobileHCI
servational analysis materials, including original data and counts to                          Workshop on New Trends in HCI and Sports. Vancouver, Canada, Sept.
support Sec. 4; (c) source code for our technology probe SwimCom-                              2022. doi: 10.48550/arXiv.2409.06401 2
poser presented in Sec. 5; (d) empirical evaluation results presented in                  [12] Y. Kim and J. Heer. Gemini: A grammar and recommender system
Sec. 6, including our study draft, introductory video used in the study,                       for animated transitions in statistical graphics. IEEE Transactions on
participants’ final authored videos, participants’ original answers to                         Visualization and Computer Graphics, 27(2):485–494, 2021. doi: 10.
questionnaires and our analysis scripts, participants’ original answers                        1109/TVCG.2020.3030360 2
to open-ended questions and our codebook as well as scripts; (e) a                        [13] Y. Kim and J. Heer. Gemini2: Generating keyframe-oriented animated
demo authored from a real Olympic running race broadcast video with                            transitions between statistical graphics. In Proceedings of the IEEE Visu-
a moving camera by using our data preparation pipeline and authoring                           alization Conference, pp. 201–205, 2021. doi: 10.1109/VIS49827.2021.
with narrative features in SwimComposer; and (f) other materials such                          9623291 2
as ethics approval at osf.io/bq47n/.                                                      [14] C. Lee, T. Lin, H. Pfister, and C. Zhu-Tian. Sportify: Question answering
   SwimComposer can be accessed at 43.163.231.237/.                                            with embedded visualizations and personified narratives for sports video.
                                                                                               IEEE Transactions on Visualization and Computer Graphics, 31(1):12–22,
I MAGES / GRAPHS / PLOTS / TABLES / DATA LICENSE / COPYRIGHT                                   2025. doi: 10.1109/TVCG.2024.3456332 2
                                                                                          [15] W. Li, Z. Wang, Y. Wang, D. Weng, L. Xie, S. Chen et al. Geocamera:
As authors, we state that all of our own figures, graphs, plots, and data                      Telling stories in geographic visualizations with camera movements. In
tables in this article are and remain under our own personal copyright,                        Proceedings of the Conference on Human Factors in Computing Systems,
with the permission to be used here. We also make them available under                         art. no. 170, 15 pp. ACM, New York, NY, USA, 2023. doi: 10.1145/
the Creative Commons Attribution 4.0 International (c b CC BY 4.0)                             3544548.3581470 2
license and share them at osf.io/bq47n/.                                                  [16] LimeSurvey GmbH. LimeSurvey: Free online survey tool, 2026. Official
                                                                                               product page. Accessed March 30, 2026. 7
ACKNOWLEDGEMENTS                                                                          [17] T. Lin, A. Aouididi, C. Zhu-Tian, J. Beyer, H. Pfister, and J.-H. Wang.
                                                                                               VIRD: Immersive match video analysis for high-performance badminton
This work is partially supported by XJTLU RDF, grant № RDF-24-
                                                                                               coaching. IEEE Transactions on Visualization and Computer Graphics,
01-062; the Open Project Program of the State Key Laboratory of                                30(1):458–468, 2024. doi: 10.1109/TVCG.2023.3327161 2
CAD&CG (Grant № A2514), Zhejiang University; ANR, the French                              [18] T. Lin, Z. Chen, J. Beyer, Y. Wu, H. Pfister, and Y. Yang. The ball
National Research Agency, with the SPORTSVIZ project, grant №                                  is in our court: Conducting visualization research with sports experts.
ANR-24-CE33-4945. We used a large language model (ChatGPT) to                                  IEEE Computer Graphics and Applications, 43(1):84–90, 2023. doi: 10.
edit, enhance grammar, and improve clarity during the writing process.                         1109/MCG.2022.3222042 2
                                                                                          [19] T. Lin, R. Xiang, G. Liu, D. Tiwari, M.-C. Chiang, C. Ye et al. Sports-
R EFERENCES                                                                                    buddy: Designing and evaluating an AI-powered sports video storytelling
 [1] F. Amini, N. Henry Riche, B. Lee, C. Hurter, and P. Irani. Understanding                  tool through real-world deployment. In Proceedings of the Pacific Visu-
     data videos: Looking at narrative visualization through the cinematography                alization Conference, pp. 214–223, 2025. doi: 10.1109/PacificVis64226.
     lens. In Proceedings of the Conference on Human Factors in Computing                      2025.00027 2
     Systems, pp. 1459–1468. ACM, New York, NY, USA, 2015. doi: 10.                       [20] T. Lin, C. Zhu-Tian, Y. Yang, D. Chiappalupi, J. Beyer, and H. Pfister.
     1145/2702123.2702431 2                                                                    The quest for omnioculars: Embedded visualization for augmenting bas-
 [2] F. Amini, N. Henry Riche, B. Lee, A. Monroy-Hernandez, and P. Irani. Au-                  ketball game viewing experiences. IEEE Transactions on Visualization
     thoring data-driven videos with dataclips. IEEE Transactions on Visualiza-                and Computer Graphics, 29(1):962–972, 2023. doi: 10.1109/TVCG.2022.
     tion and Computer Graphics, 23(1):501–510, 2017. doi: 10.1109/TVCG.                       3209353 1, 2
     2016.2598647 2                                                                       [21] A. Satyanarayan and J. Heer. Authoring narrative visualizations with
 [3] M. Bain, J. Huh, T. Han, and A. Zisserman. Whisperx: Time-accurate                        ellipsis. Computer Graphics Forum, 33(3):361–370, 2014. doi: 10.1111/
     speech transcription of long-form audio. INTERSPEECH 2023, pp. 4489–                      cgf.12392 2
     4493, 2023. doi: 10.21437/interspeech.2023-78 4                                      [22] E. Segel and J. Heer. Narrative visualization: Telling stories with data.
 [4] R. Cao, S. Dey, A. Cunningham, J. Walsh, R. T. Smith, J. E. Zucco et                      IEEE Transactions on Visualization and Computer Graphics, 16(6):1139–
     al. Examining the use of narrative constructs in data videos. Visual                      1148, 2010. doi: 10.1109/TVCG.2010.179 2
     Informatics, 4(1):8–22, 2020. doi: 10.1016/j.visinf.2019.12.002 2                    [23] L. Shen, H. Li, Y. Wang, T. Luo, Y. Luo, and H. Qu. Data Playwright:
 [5] N. Carion, L. Gustafson, Y.-T. Hu, S. Debnath, R. Hu, D. Suris et al. Sam                 Authoring data videos with annotated narration. IEEE Transactions on
     3: Segment anything with concepts, 2025. doi: 10.48550/arXiv.2511.                        Visualization and Computer Graphics, 31(9):5884–5897, 2025. doi: 10.
     16719 3                                                                                   1109/TVCG.2024.3477926 2
 [6] N. Cohn. Visual narrative structure. Cognitive Science, 37(3):413–452,               [24] L. Shen, Y. Zhang, H. Zhang, and Y. Wang. Data Player: Automatic gener-
     2013. doi: 10.1111/cogs.12016 2                                                           ation of data videos with narration-animation interplay. IEEE Transactions
 [7] F. Grioui, Y. A. Amzir, N. Doerr, and T. Blascheck. Comparing pre-                        on Visualization and Computer Graphics, 30(1):109–119, 2024. doi: 10.
     attentive visual variables in a target identification task for glanceable                 1109/TVCG.2023.3327197 2
     visualizations. In Proceedings of the IEEE Visualization and Visual An-              [25] D. Shi, F. Sun, X. Xu, X. Lan, D. Gotz, and N. Cao. Autoclips: An auto-
     alytics Conference, pp. 371–375, 2025. doi: 10.1109/VIS60296.2025.                        matic approach to video generation from data facts. Computer Graphics
     00080 2                                                                                   Forum, 40(3):495–505, 2021. doi: 10.1111/cgf.14324 2
 [8] F. Grioui, T. Blascheck, L. Yao, and P. Isenberg. Micro visualizations               [26] Y. Shi, X. Lan, J. Li, Z. Li, and N. Cao. Communicating with motion: A
     on a smartwatch: Assessing reading performance while walking. In                          design space for animated visual narratives in data videos. In Proceedings
     Proceedings of the IEEE Visualization and Visual Analytics Conference,                    of the Conference on Human Factors in Computing Systems, art. no. 605,
     pp. 46–50, 2024. doi: 10.1109/VIS55277.2024.00017 2                                       13 pp. ACM, New York, NY, USA, 2021. doi: 10.1145/3411764.3445337
 [9] H. Hutchinson, W. Mackay, B. Westerlund, B. B. Bederson, A. Druin,                        2
     C. Plaisant et al. Technology probes: Inspiring design for and with families.        [27] M. Shin, J. Kim, Y. Han, L. Xie, M. Whitelaw, B. C. Kwon et al. Roslingi-
     In Proceedings of the Conference on Human Factors in Computing Sys-                       fier: Semi-automated storytelling for animated scatterplots. IEEE Trans-
     tems, pp. 17–24. ACM, New York, NY, USA, 2003. doi: 10.1145/642611.                       actions on Visualization and Computer Graphics, 29(6):2980–2995, 2023.
     642616 2, 5                                                                               doi: 10.1109/TVCG.2022.3146329 2
[10] International Olympic Committee. Around 5 billion people - 84 per cent               [28] M. Stein, H. Janetzko, A. Lamprecht, T. Breitkreutz, P. Zimmermann,
     of the potential global audience followed the olympic games paris 2024.                   B. Goldlücke et al. Bring it to the pitch: Combining video and movement

                                                                                     10

       © 2026 IEEE. This is the author’s version of the article that has been accepted by IEEE VIS 2026 and will be published in IEEE
       Transactions on Visualization and Computer Graphics.
      data to enhance team sport analysis. IEEE Transactions on Visualization
      and Computer Graphics, 24(1):13–22, 2018. doi: 10.1109/TVCG.2017.
      2745181 2
[29] J. Tang, L. Yao, L. Ying, R. Vuillemot, and P. Isenberg. Diving deep into
      time: Temporal arrangements for embedded visualization in swimming
     videos. IEEE Transactions on Visualization and Computer Graphics, pp.
     1–17, 2026. doi: 10.1109/TVCG.2026.3689361 1, 2
[30] T. Tang, J. Tang, J. Lai, L. Ying, Y. Wu, L. Yu et al. Smartshots: An
      optimization approach for generating videos with data visualizations em-
      bedded. ACM Transactions on Interactive Intelligent Systems, 12(1), art.
      no. 4, 21 pp., Mar. 2022. doi: 10.1145/3484506 1
[31] Y. Wang, Y. Gao, R. Huang, W. Cui, H. Zhang, and D. Zhang. Animated
      presentation of static infographics with infomotion. Computer Graphics
     Forum, 40(3):507–518, 2021. doi: 10.1111/cgf.14325 2
[32] Y. Wang, L. Shen, Z. You, X. Shu, B. Lee, J. Thompson et al. Wonderflow:
      Narration-centric design of animated data videos. IEEE Transactions on
     Visualization and Computer Graphics, 31(9):4638–4654, 2025. doi: 10.
     1109/TVCG.2024.3411575 2
[33] X. Xu, A. Wu, L. Yang, Z. Wei, R. Huang, D. Yip et al. Is it the end?
      Guidelines for cinematic endings in data videos. In Proceedings of the
     Conference on Human Factors in Computing Systems, art. no. 171, 16 pp.
     ACM, New York, NY, USA, 2023. doi: 10.1145/3544548.3580701 2
[34] X. Xu, L. Yang, D. Yip, M. Fan, Z. Wei, and H. Qu. From ‘wow’ to
     ‘why’: Guidelines for creating the opening of a data video with cinematic
      styles. In Proceedings of the Conference on Human Factors in Computing
     Systems, art. no. 599, 20 pp. ACM, New York, NY, USA, 2022. doi: 10.
     1145/3491102.3501896 2
[35] L. Yao, A. Bezerianos, R. Vuillemot, and P. Isenberg. Visualization in
      motion: A research agenda and two evaluations. IEEE Transactions on
     Visualization and Computer Graphics, 28(10):3546–3562, Oct. 2022. doi:
     10.1109/TVCG.2022.3184993 1, 2, 9
[36] L. Yao, F. Bucchieri, V. Mcarthur, A. Bezerianos, and P. Isenberg. User
      experience of visualizations in motion: A case study and design consid-
      erations. IEEE Transactions on Visualization and Computer Graphics,
      31(1):174–184, Jan. 2025. doi: 10.1109/tvcg.2024.3456319 2
[37] L. Yao, R. Vuillemot, A. Bezerianos, and P. Isenberg. Designing for
     visualization in motion: Embedding visualizations in swimming videos.
     IEEE Transactions on Visualization and Computer Graphics, 30(3):1821–
     1836, 2024. doi: 10.1109/TVCG.2023.3341990 1, 2, 3, 5, 6, 9
[38] L. Ying, Y. Wang, H. Li, S. Dou, H. Zhang, X. Jiang et al. Reviving static
      charts into live charts. IEEE Transactions on Visualization and Computer
     Graphics, 31(8):4314–4328, 2025. doi: 10.1109/TVCG.2024.3397004 2
[39] C. Zhu-Tian, Q. Yang, J. Shan, T. Lin, J. Beyer, H. Xia et al. iBall: Aug-
      menting basketball videos with gaze-moderated embedded visualizations.
      In Proceedings of the Conference on Human Factors in Computing Sys-
      tems, art. no. 841, 18 pp. ACM, New York, NY, USA, 2023. doi: 10.
     1145/3544548.3581266 1, 2
[40] C. Zhu-Tian, Q. Yang, X. Xie, J. Beyer, H. Xia, Y. Wu et al. Sporthesia:
     Augmenting sports videos using natural language. IEEE Transactions
      on Visualization and Computer Graphics, 29(1):918–928, 2023. doi: 10.
     1109/TVCG.2022.3209497 1, 2
[41] C. Zhu-Tian, S. Ye, X. Chu, H. Xia, H. Zhang, H. Qu et al. Augmenting
      sports videos with viscommentator. IEEE Transactions on Visualization
      and Computer Graphics, 28(1):824–834, 2022. doi: 10.1109/TVCG.2021.
      3114806 1, 2




                                                                                  11
