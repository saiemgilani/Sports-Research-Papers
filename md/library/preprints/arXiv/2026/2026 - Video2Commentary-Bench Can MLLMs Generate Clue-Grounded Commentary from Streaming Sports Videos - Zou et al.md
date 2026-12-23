<!-- source: library/preprints/arXiv/2026/2026 - Video2Commentary-Bench Can MLLMs Generate Clue-Grounded Commentary from Streaming Sports Videos - Zou et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.37119 -->
<!-- authors: Lidong Zou, Lidong Lu, Jiaxin Lv, Xinyi Mao, Liangrui Dong, Zhenquan Li, Tong Lu, Guo Chen -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-23; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Video2Commentary-Bench: Can MLLMs Generate Clue-Grounded Commentary from Streaming Sports Videos?

                                                         Video2Commentary-Bench: Can MLLMs Generate Clue-Grounded
                                                                  Commentary from Streaming Sports Videos?

                                                         Lidong Zou1 Lidong Lu1 Jiaxin Lv1 Xinyi Mao1 Liangrui Dong1 Zhenquan Li1 Tong Lu1 * Guo Chen2
                                                                                                        1                                                     2
                                                                                                            Nanjing University                                    NVIDIA
                                                                                                https://video2commentary-bench.github.io/
arXiv:2612.37119v1 [cs.CV] 22 Dec 2026




                                                                                                               ...                                                                ...

                                                                                                               ...                                                                 ...
                                          00:05:14,000              00:05:15,000         00:05:16,000                00:05:43,000             00:05:44,000                               00:10:30,000            00:10:31,000           00:10:32,000


                                          Pillay digging deep                        Tebogo starting                     The medals are surely between                           Great runs by the Australians. They ran beautifully yesterday, but simply
                                          in his strength.                           to tie up.                          these three. They're miles clear                        did not have enough to come and defeat South Africa and Botswana on
                                                                                                                         of the rest at the moment                               African territory.

                                           Main Task: Streaming Commentary                                           Diagnostic Task 1                                                             Diagnostic Task 2



                                                                           Stream Video Input                                        Video Context                                                                     Video Context
                                                                                         00:05:15,000                                                        Why to speak?
                                                                                                                                                                                                                                       What to speak?
                                                                                         He takes the SHOT!!
                                             - Should I generate a
                                               caption?
                                              - If so, when? What                                                                                                 00:05:15,000                    00:05:15,000


                                                should I say?                                                            Given                                                                        Given
                                                                                                                     Commentary Text                                                               Bounding Box



                                         Figure 1. Overview of Video2Commentary-Bench. Top: Examples of commentary linked to timestamped visual clues. Bottom: The main
                                         task evaluates autonomous streaming commentary generation, while two complementary diagnostic tasks isolate its underlying capabilities:
                                         grounding commentary in spatiotemporal evidence and generating commentary from specified visual evidence.

                                                                                   Abstract                                                      box-conditioned commentary generation. We evaluate 11
                                                                                                                                                 representative open-source and closed-source multimodal
                                         Reliable streaming sports commentary requires models to                                                 large language models. Results reveal substantial limi-
                                         decide whether, when, and what to say based on visual evi-                                              tations in both visual evidence localization and factually
                                         dence available at each moment. However, existing bench-                                                reliable commentary generation: the best joint spatiotem-
                                         marks provide limited joint evaluation of these capabilities.                                           poral grounding score reaches only 27.48%, while factual
                                         We introduce Video2Commentary-Bench, a clue-grounded                                                    accuracy peaks at just 11.88%, even when explicit visual
                                         benchmark for streaming sports commentary, comprising                                                   clues are provided. These findings highlight the challenges
                                         81 sports videos totaling 932.5 minutes. Each video pre-                                                of generating timely, visually grounded, and factually reli-
                                         serves a complete, temporally continuous competition seg-                                               able sports commentary, and we hope Video2Commentary-
                                         ment with contextual information. The benchmark con-                                                    Bench will facilitate further research in this direction.
                                         tains 3,254 timestamped commentary segments, of which
                                         2,680 are linked to 6,011 visual clue boxes. To assess dif-
                                         ferent aspects of this task, we design one main task for                                                1. Introduction
                                         causal streaming commentary generation and two diagnos-
                                                                                                                                                 Sports commentary is more than describing the actions visi-
                                         tic tasks for commentary-to-spatiotemporal grounding and
                                                                                                                                                 ble in a video, requiring models to understand how the com-
                                           * Corresponding author.                                                                               petition unfolds. Recent advances in multimodal large lan-


                                                                                                                                          1

guage models (MLLMs) have substantially improved video                 ities.
understanding, particularly in event recognition and spa-                  We evaluate 11 representative open-source and closed-
tiotemporal reasoning, providing a promising foundation                source MLLMs on Video2Commentary-Bench. On the
for these capabilities. However, translating general video             main task, GPT-6.1-Sol [15] and Gemini-4 Argon [8]
understanding into effective sports commentary remains                 achieve Causal-Weighted F1 scores of 11.50% and 12.22%,
challenging, as it requires coordinated decisions about what           respectively, outperforming the strongest open-source
to comment on, when to comment, and how to ground the                  model, Qwen3.5-27B [17]. Despite this advantage, over-
commentary in visual clue.                                             all performance remains limited. The diagnostic results
    Research on sports commentary has advanced along                   further reveal challenges underlying this limitation: mod-
complementary directions. Benchmarks for commentary                    els struggle to localize supporting visual evidence, with the
generation and temporal alignment assess what models                   best P-STIoU reaching only 27.48%, and to generate factu-
say and how their descriptions correspond to video events              ally accurate descriptions even when visual targets are ex-
[7, 14, 16, 19, 33, 34], but provide limited assessment of             plicitly provided, with the highest factual accuracy reaching
commentary decisions under causal streaming constraints.               only 11.88%. These findings indicate that reliable stream-
Streaming benchmarks further examine online generation,                ing commentary requires improvements not only in au-
response timing, and factual reliability [2, 6, 24, 26, 31], yet       tonomous event selection, but also in visual grounding and
give less attention to explicit evidence localization and gen-         evidence-based content generation.
eration guided by specified visual regions. Related bench-
marks also assess visual grounding and fine-grained spatial            2. Related Work
reasoning in sports [5, 32], but their connection to causal            Clue-Grounded Video Benchmarks. Clue-grounded
decisions about what and when to comment remains less                  video benchmarks evaluate whether model predictions
explored. Despite these advances, few work has jointly                 are supported by localized visual evidence. TVQA+ [10]
evaluated causal commentary decisions, spatiotemporal ev-              links questions and answers to object-level bounding
idence localization, and factually consistent generation con-          boxes, while NExT-GQA [28] adds temporal evidence
ditioned on explicit visual regions in a multi-sport setting.          annotations to video question answering. ReXTime [3]
    We introduce Video2Commentary-Bench, illustrated in                examines cross-temporal reasoning, and CG-Bench [1]
Figure 1, a clue-grounded benchmark for streaming sports               extends clue-grounded evaluation to long videos through
video commentary. Video2Commentary-Bench contains                      question–answer–clue triplets and explicit evidence lo-
15.54 hours continuous competition footage across 9 sports             calization. While these benchmarks establish evidence
categories and 32 subcategories. It includes 3,254 commen-             grounding primarily in question answering, we extend it to
tary segments, of which 2,680 have detailed visual clue an-            open-ended commentary, evaluating both visual evidence
notations. By preserving competition context beyond iso-               localization from commentary and commentary generation
lated highlights, the benchmark supports joint evaluation of           conditioned on explicit visual regions.
visual grounding, causal decision-making, and conditioned
generation.                                                            Sports Video Understanding. Sports video understand-
    Video2Commentary-Bench comprises one main task and                 ing encompasses fine-grained action recognition, event lo-
two complementary diagnostic tasks. The main task, causal              calization, and performance assessment. FineGym [21] pro-
streaming commentary generation, evaluates the complete                vides hierarchical annotations at action and sub-action lev-
commentary generation process, requiring models to au-                 els, while E2E-Spot [9] addresses temporally precise event
tonomously decide whether, when, and what to com-                      spotting by combining global context with frame-level ap-
ment on using only observed video frames. This pro-                    pearance and motion changes. FineDiving [29] introduces
cess relies on both identifying relevant visual evidence               fine-grained action-procedure annotations for interpretable
and translating it into accurate commentary. To disentan-              performance assessment. Beyond recognition and local-
gle these capabilities, the two diagnostic tasks examine               ization, Sports-QA [11] investigates temporal, causal, and
the commentary–evidence relationship from opposite di-                 counterfactual reasoning through video question answering,
rections. Commentary-to-spatiotemporal grounding starts                while MatchVision [20] learns spatiotemporal representa-
from a given commentary and requires models to localize                tions for soccer action classification, commentary gener-
its supporting visual evidence in time and space, while box-           ation, and foul recognition. These works advance sports
conditioned commentary generation provides explicit vi-                event understanding, but do not jointly evaluate autonomous
sual evidence through target bounding boxes and evaluates              commentary decisions and object-level visual grounding
whether models can generate corresponding commentary.                  in continuous videos. Video2Commentary-Bench con-
Together, these tasks assess overall streaming commentary              nects these capabilities through evidence-grounded stream-
capability and its underlying grounding and generation abil-           ing commentary evaluation.


                                                                   2

Table 1. Comparison of benchmarks across key aspects: number of sports (#Sport), number of videos (#Videos), average video duration
in seconds (Avg.Dur.), total video duration in hours (Total Dur.), number of spatiotemporal evidence annotations (#ST Evid), annotation
method (M/A for manual/automatic and A&M for both), temporal grounding (TG), spatial grounding (SG), multi-object grounding (MO),
and visual-cue-guided generation (VCG).

        Benchmark                     #Sport #Videos Avg.Dur(s) Total Dur.(h) #ST Evid Anno. TG SG MO VCG
        Clue-grounded Video QA
        TVQA+ [10]                          –    4,198        61.49           71.70    340,209  M        ✓    ✓     ✓      ×
        NExT-GQA [28]                       –    1,557        40.48           17.51     10,531  M        ✓    ×     ×      ×
        ReXTime [3]                         –    8,106       119.70          269.52     12,759 A&M       ✓    ×     ×      ×
        CG-Bench [1]                        –    1,219     1,624.40          550.00     14,362  M        ✓    ×     ×      ×
        Sports Video Understanding
        FineGym [21]                        1      303     8,411.88          708.00    32,697      M     ×     ×    ×      ×
        MultiSports [12]                    4    3,200        20.90           18.58 902,000        M     ×     ×    ×      ×
        SportsMOT [4]                       3      240        25.06            1.67 1,629,490      M     ×     ×    ×      ×
        SPORTU [27]                         7    1,701            –               –         0      M     ×     ×    ×      ×
        Sports Commentary
        GOAL [16]                           1    8,900        10.31           25.50          0     M     ×     ×    ×      ×
        BH-Commentary [33]                  1    4,396         8.27           10.10          0     –     ×     ×    ×      ×
        SoccerNet-Caption [14]              1      942     2,735.92          715.90          0     M     ×     ×    ×      ×
        SCBenchCommentarySet [7]            6    5,775        14.50           23.26          0     M     ×     ×    ×      ×
        BoxComm [24]                        1      445       629.39           77.80          0     A     ×     ×    ×      ×
        NBA Streaming [26]                  1      152     7,282.89          307.50     35,000     M     ×     ×    ×      ×
        DirCast [6]                         1    2,912        36.00           15.20          0     A     ×     ×    ×      ×
        Video2Commentary-Bench              9       81       691.00           15.54      6,011     M     ✓    ✓     ✓      ✓


Sports Commentary Benchmarks. Sports commentary                       real-time commentary jointly with camera selection in es-
benchmarks have evolved from generation over pre-                     ports. These works make substantial progress in streaming
segmented clips toward temporal alignment and continuous              generation, cross-domain evaluation, and commentary qual-
streaming. GOAL [16] studies knowledge-grounded soc-                  ity assessment. Complementarily, Video2Commentary-
cer commentary, while BH-Commentary [33] targets bas-                 Bench focuses on object-level visual evidence and brings
ketball highlights. SoccerNet-Caption [14] introduces tem-            three capabilities into a unified multi-sport benchmark: au-
porally anchored commentary for untrimmed broadcasts,                 tonomous causal commentary generation, commentary-to-
and MatchTime [19] improves video–commentary align-                   spatiotemporal grounding, and box-conditioned commen-
ment. SCBench [7] extends evaluation to multiple sports               tary generation. This design enables separate evaluation of
through its six-dimensional SCORES framework. More                    when to comment, where the supporting evidence occurs,
specialized benchmarks investigate expert tennis analysis             and whether specified visual evidence can be translated into
with TennisVL [13] and category-conditioned commentary                factually accurate commentary.
in boxing with BoxComm [24]. Streaming-oriented studies                   Table 1 compares Video2Commentary-Bench with ex-
further advance this direction. LiveSports-3K [2] introduces          isting sports video understanding, clue-grounded video,
a Closed Captions track with 1,702 events, evaluating real-           and sports commentary benchmarks in terms of tempo-
time commentary generation aligned with reference ASR                 ral and spatial grounding, multi-object evidence, streaming
transcripts, while Inf-Streams-Eval [30] examines continu-            commentary, and explicit visual-clue conditioning. Rather
ous narration over long videos. NBA Streaming [26] pro-               than focusing on a single aspect of commentary genera-
vides a particularly relevant benchmark for causal stream-            tion, Video2Commentary-Bench jointly evaluates the over-
ing commentary, jointly evaluating event localization, re-            all streaming task and its underlying evidence localization
sponse reliability, factual grounding, and commentary qual-           and generation capabilities.
ity in continuous basketball videos. GameCommBench
[34] further broadens commentary evaluation across board              3. Video2Commentary-Bench
games, sports, and esports through its Type-Aware Com-
                                                                      3.1. Dataset Construction
mentary Evaluation (TACE), distinguishing different func-
tional types of commentary. DirCast [6] explores causal               We construct Video2Commentary-Bench in three stages:
                                                                      video collection, fine-grained alignment of commentary


                                                                  3

with visual clue and iterative human review. We describe            per grounded commentary segment ranging from approxi-
each stage below.                                                   mately 1.1 to 4.5. Moreover, the distribution of visual clues
   To preserve the progression and context of sports com-           differs across sports, as shown in Figure 2c and Figure 2d.
petitions, we collect publicly available videos primarily           These variations provide diverse evidence-association sce-
from official event channels and sports broadcasters. Each          narios for evaluating visual grounding and commentary
video covers a complete, temporally continuous competi-             generation across different sports.
tion segment, such as an entire quarter, race, bout or event
stage, rather than an isolated highlight. We prioritize clear       3.3. Evaluation
footage, intelligible commentary, and identifiable partici-
pants, retaining the original audio.                                We organize the evaluation into one main task and two com-
   We annotate commentary and visual clue correspon-                plementary diagnostic tasks. The main task, causal stream-
dence in two stages. First, an automatic speech recognition         ing commentary generation, evaluates models’ ability to
(ASR) model transcribes the commentary audio. Annota-               autonomously decide when to comment and generate ap-
tors verify the transcripts against the original audio, cor-        propriate content from observed video frames. The two
rect athlete names and sport-specific terms, and group the          diagnostic tasks further examine the underlying capabil-
verified text into coherent commentary segments. Second,            ities: commentary-to-spatiotemporal grounding evalu-
they identify visual cues referred to by each segment, in-          ates whether models can localize visual evidence support-
cluding athletes, referee actions, and on-screen scoreboards,       ing a given commentary, while box-conditioned commen-
and annotate their times and bounding boxes. For stream-            tary generation assesses their ability to generate grounded
ing evaluation, annotations generally rely on footage avail-        commentary from specified visual evidence. Together, these
able no later than the commentary. Commentary without               tasks provide a comprehensive assessment of commentary
directly identifiable visual cues is retained without forced        decision-making, visual grounding, and content generation.
visual alignment.
   The review covers three aspects: (1) record integrity:           3.3.1. Evaluation Tasks
checking for missing fields and inconsistent timestamps; (2)        Task 1: Causal Streaming Commentary Generation
visual support: verifying that cue descriptions match the an-       (Main Task). This task evaluates whether models can au-
notated regions and can be confirmed in the video; (3) tem-         tonomously determine when to comment and what to say
poral validity, checking whether streaming annotations rely         in continuous sports videos. Models receive video frames
on future frames or confuse broadcast replays with live ac-         sampled at 1 FPS in chronological order, their original
tion. Revised records are reviewed again, while unresolved          timestamps, and previously generated commentaries as his-
visual links are excluded from the grounded subset.                 torical context. Based only on the frames observed so far,
                                                                    they produce zero or more timestamped commentary seg-
3.2. Dataset Statistics                                             ments, each consisting of a predicted trigger time and com-
                                                                                                               Np
Video2Commentary-Bench contains 81 videos totaling                  mentary text, denoted by P = {(t̂i , ĉi )}i=1 . Unlike con-
15.54 hours, each covering a complete and temporally con-           ventional video captioning, this task requires incremental
tinuous competition segment. The dataset spans 9 major              commentary decisions rather than generating descriptions
sports categories and 32 subcategories, covering diverse            for predefined video segments.
competition formats, including races, field events, head-
to-head contests, team competitions, and judged perfor-
mances, as illustrated in Figure 2e and Figure 2f. As de-           Task 2: Commentary-to-Spatiotemporal Grounding
tailed in Table 1, each video has an average duration of 691        (Diagnostic Task). This task examines whether models
seconds, providing sufficient temporal context for capturing        can identify the visual evidence underlying a given com-
event development and participant interactions while keep-          mentary description. Each sample provides the competition
ing video processing manageable.                                    name, surrounding commentary context, and video frames
    The dataset contains 3,254 timestamped commentary               sampled at 1 FPS with their original-video timestamps.
segments, of which 2,680 (82.36%) are associated with               Given a target description d, the model predicts one or more
6,011 bounding boxes covering athletes, officials, score-           timestamp–bounding-box pairs, Pd = {(t̂i , B̂i )}. Ground-
boards, and other visual cues relevant to the commentary.           truth boxes outside the evaluated segment are excluded, and
These object-level annotations establish explicit visual ref-       descriptions without remaining annotations are discarded.
erences for commentary, enabling the evaluation of whether          Since our annotations mark representative frames at which
generated descriptions are grounded in specific participants,       relevant actions begin rather than continuously tracking ob-
objects, and scene elements. The annotation complexity              jects, this task focuses on point-based spatiotemporal local-
varies across videos, with the average number of boxes              ization.


                                                                4

  Sports                                                                   Sports                                                                                                  400
   Running                                        934                       Running                       322                          +56

      Swim                                 694                                 Swim                  286                                     +148




                                                                                                                                                                  Bounding boxes
 Free Skate                          570                                  Free Skate                       376                                  +102                               300
 Basketball                                                    1,290      Basketball                            426                                   +93
   Fencing                           562                                    Fencing                 250                   +33
 High Jump                         488                                    High Jump                       335                     +27                                              200
 Pole Vault                        476                                    Pole Vault                 278                        +56
Short Track                         513                                  Short Track          173                +41
 Badminton                         484                                    Badminton                234                 +18                                                         100
              0    200 400          600 800 1000 1200 1400                             0                    200                       400                   600
                              Number of Annotations                                                Number of Commentary Segments                                                      0
                  Visual-Only 4,646 (77.3%)        Both 891 (14.82%)                       With boxes 2,680 (82.36%)                                                                      0      20      40                    60      80 100 120
                  Knowledge-Only 474 (7.9%)                                                Without boxes 574(17.64%)                                                                          Commentary segments with boxes
(a) Distribution of annotation types across sports.                      (b) Distribution of commentary segments across                                           (c) Relationship between boxed commentary seg-
                                                                         sports.                                                                                  ments and bounding boxes per video.
                                                                                                                                                                  Men's Singles Badminton
                                                              (%)                                                                                                                                      Women's 50m Backstroke
                                                                                                                              Ru
                                                                                                  te                         117 nnin                               BADMINTON                           Men's 50m Backstroke
       Running       9.8    8.3     12.1 18.4 22.3 17.4                                        ka n                             .5 m g
                                                                                            e S mi                                                                   Men's Doubles Badminton Men's 100m Individual Medley
                                                                                          e                                         in
                                                                    30                  Fr 2.8                                                                                          Men's Free Skate Men's 100m Freestyle
     Swimming 25.8 11.7             5.7    7.8   17.3 13.5                               16
                                                                                                 dg s
                                                                                                     ed                                                                            Men's 400m Freestyle                         SWIMMING
                                                                                               Ju ort in
      Free skate 17.8 18.8 11.5 11.3             5.0    3.2
                                                                                                                                                                                 FIGURE SKATING




                                                                                                                                                    117
                                                                                                                                                                                                                                          Women's 100m Freestyle




                                                                                                                                                                    Men's 500m
                                                                                                 Sp .8 m




                                                                                                                                                     Sw min




                                                                                                                                                                                                                                                                       Women's 1500m
                                                                                                                                29
                                                                                                   2




                                                                                                                                R a .1 m
                                                                                                16                                                                                  Women's Free Skate




                                                                                                                                                        .9
                                                                                                                                                                                                                                        Men's 200m Butterfly




                                                                                                                                                         im
     Basketball 16.2 10.4 16.8 23.0 15.6 34.5




                                                                                                                                   7
                                                                                                                                   cin in
                                                                                                                                                                                                                                        Men's 800m
                                                                          Basketball
                                                                          121.2 min




                                                                    20
                                                                                       121.2 min

                                                                                                                                                                                   Women's 100m Individual Medley




                                                                                                                                      g
                                                                                         Sports



                                                                                                             Video
                                                                                                                                                                                 BASKETBALL RUNNING
                                                                                          Team




        Fencing      5.7    7.8     15.1   8.5   6.7    8.5
                                                                                                           Duration
                     4.7    18.2    8.1    5.7   6.7    2.8                                                932.5 min                                                               NBA game Women's 800m




                                                                                                                                                          min
     High jump




                                                                                                                                                             t
                                                                                                                                                            k
                                                                                                                                                       Shor
                                                                                                                                                                                        Men's 4×50m Freestyle Relay Men's 4×400m Relay




                                                                                                                                                       Trac
                                                                                                                                                     61.7
                     9.8    11.9 10.4 11.7       8.9    2.1         10                          D                                                                                    Men's High Jump Men's
                                                                                                                                                                                                     Men's Foil




                                                                                                                                                                                                                                                        Women's 500m
      Pole vault                                                                           15 Sp ue                           ld                                                                           Sabre
                                                                               Ba 6.3




                                                                                             2. ort l                     Fie nts                                                      HIGH JUMP FENCING
                                                                                               5 s
                                                                                 dm m
                                                                                 8




                     7.1    4.0     7.9    7.4   10.6 12.5                                                                   e    n



                                                                                                                                            m mp
     Short track                                                                                m                         Ev 0 mi                                                  Women's 200m Butterfly
                                                                                                  in
                                                                                    in in




                                                                                                                             9.                                                                                                Women's Epée


                                                                                                                                             in
                                                                                                                                         .7 Ju
                                                                                                                          19
                                                                                                                                                                                 Women's 4×50m Freestyle Relay
                                                                                      to




                                                                                                                                                                                                                 Men's 1000m
     Badminton       3.1    8.8     12.3   6.4   6.7    5.3                                                                            96 gh                                          Men's Pole Vault
                                                                                         n




                                                                                             Fe                                                                                                                                 SHORT-TRACK
                                                                                                                                          i
                                                                                            66 ncing
                                                                                                                                        H

                                                                    0
                                                                                              .3                           lt                                                          POLE VAULT                              SPEED SKATING
                      0      1    2    3   4    ≥5                                               mi
                                                                                                    n             Pole Vau                                                                                                     Women's 100m Breaststroke
                                                                                                                          in                                                       Men's 5000m Relay
                           Boxes per commentary                                                                   102.4 m                                                                                                      Men's 100m Breaststroke
                                                                                                                                                                                    Women's 1000m
(d) Distribution of commentary segments by sport                         (e) Distribution of video duration across sports.                                        (f) Word cloud of sports and events, showing the
and number of annotated bounding boxes.                                  The inner and outer rings represent broad sports                                         variety of Video2Commentary-Bench.
                                                                         categories and individual sports respectively.

Figure 2. Overview of dataset statistics across sports. The benchmark spans diverse sports and links commentary to explicit visual clue,
while retaining segments without bounding-box annotations to preserve the continuity and context of the original commentary.


Task 3: Box-conditioned Commentary Generation (Di-                                                                           Commentary Triggering. We match predicted and refer-
agnostic Task). This task evaluates whether models can                                                                       ence commentaries one-to-one based on their trigger times,
generate accurate and contextually appropriate commentary                                                                    allowing a maximum temporal difference of 2.0 s. Match-
from specified visual evidence. The model receives chrono-                                                                   ing first maximizes the number of valid pairs and then min-
logically ordered video frames, target bounding boxes, and                                                                   imizes their total temporal error. We report Trigger F1
preceding commentary as context, and generates commen-                                                                       (Trig.F1), computed from the number of matched pairs rel-
tary describing the specified visual content. Neither refer-                                                                 ative to the total numbers of predictions and references. Un-
ence commentary nor textual descriptions of the target clues                                                                 matched predictions and references are treated as false pos-
are provided. By explicitly specifying the visual evidence,                                                                  itives and false negatives, respectively.
this task removes the need for autonomous event selection
and triggering, allowing us to focus on whether models can                                                                   Commentary Quality. We use GPT-6.1 Sol [15] as an
correctly interpret visual entities and actions and convey                                                                   LLM judge to assess generated commentary against ref-
their competitive significance in natural commentary.                                                                        erence commentary, preceding model-generated commen-
                                                                                                                             tary, and annotated visual evidence. The rubric contains ten
3.3.2. Evaluation Metrics                                                                                                    weighted criteria covering event, entity, action, outcome,
                                                                                                                             contextual consistency, relevance, informativeness, factual-
We evaluate model performance progressively, from com-                                                                       ity, non-redundancy, and clarity, together with separately
mentary triggering and content quality to causal consistency                                                                 weighted visual-evidence items. Each criterion is judged
and spatiotemporal grounding. The detailed evaluation cri-                                                                   as MET, UNMET, or NA, with inapplicable criteria excluded
teria and implementation protocols are provided in the sup-                                                                  from scoring. We calculate a normalized weighted score for
plementary material.                                                                                                         each commentary. The average score over matched com-


                                                                                                                      5

mentary pairs is reported as the Content Score (Cont.),               extracting frames at integer-second timestamps whenever
while the average over all generated samples is reported              available. This sampling strategy is applied to all models.
as the Rubric Score. We further report Visual Evidence
(Vis.Evid.), Core Event (Core Ev.), and Factual Accu-                 4.2. Main Results
racy (Fact.Acc.), calculated as the proportions of MET                As shown in Table 2, closed-source MLLMs generally per-
judgments among applicable judgments for their respective             form better, with Gemini-4 Argon [8] achieving the best re-
criteria.                                                             sults on seven of the ten metrics. Notably, it reaches 56.32%
                                                                      Acc@2s and 27.48% P-STIoU@2s on Diagnostic Task 1,
Causal Consistency. We further examine whether cor-                   demonstrating strong visual clue localization capabilities.
rectly expressed visual evidence is temporally consistent                Among open-source models, the Qwen family [17, 18]
with the predicted trigger time. An evidence item is con-             shows strengths across different capabilities. Qwen3.8-27B
sidered causally valid if its earliest annotated occurrence is        [18] leads overall among open-source models on the two
no later than 1.0 s after the predicted trigger. Caus. reports        diagnostic tasks, demonstrating relatively strong visual clue
the proportion of causally valid items among all assessable           localization and use. Qwen3.5-27B [17] surpasses GPT-6.1
evidence items across matched commentaries. Commen-                   Sol [15] in commentary triggering, suggesting that open-
taries without assessable visual clues are excluded from this         source models can compete with closed-source models in
statistic and assigned a neutral causal factor of 1 only in           deciding whether and when to comment. However, a sub-
joint evaluation, as they are not subject to a specific visual-       stantial gap remains in precise spatiotemporal grounding.
clue timing constraint.                                               The highest P-STIoU@2s among open-source models is
                                                                      only 7.94%, indicating that accurately linking commentary
                                                                      to specific visual evidence remains challenging.
Joint Evaluation. We report Causal-Weighted F1 (CW-                      Despite their strengths in individual evaluation dimen-
F1) to jointly evaluate triggering, commentary quality, and           sions, current MLLMs still struggle to produce consis-
causal consistency. For each matched prediction, its quality          tently reliable commentary. For example, GPT-6.1 Sol [15]
score is multiplied by its causal score. These products are           achieves the highest visual evidence and core event scores,
summed and normalized by the total number of predictions              yet its factual accuracy is only 2.36%. This discrepancy
and references, with a factor of two, thereby accounting for          suggests that identifying relevant visual evidence and cap-
content quality, causal validity, missed commentaries, and            turing core events do not necessarily ensure factual correct-
redundant predictions.                                                ness. Overall, these results reveal substantial room for im-
                                                                      provement in generating visually grounded and factually re-
Spatiotemporal Grounding. We evaluate visual-                         liable commentary.
evidence localization by matching predicted and ground-
                                                                      4.3. Further Analysis
truth timestamp–bounding-box pairs one-to-one. Matching
first maximizes the number of pairs within a 2.0 s temporal           We conduct further analyses to investigate how different
tolerance and then maximizes their spatial IoU. We report             information requirements and visual input configurations
Acc@2s, the number of valid temporal matches normalized               affect commentary generation. Specifically, we examine
by the total localization count, and P-STIoU@2s, the                  model performance across visual clue types and the effects
summed IoU of valid matched pairs normalized by the                   of varying frame sampling rates and input resolutions.
same count. The normalization accounts for both missing
ground-truth boxes and extra predictions, assigning no                Performance Across Visual Clue Types. We categorize
credit to unmatched pairs. Since our annotations mark                 annotated visual clues according to the information required
representative frames rather than continuous object trajec-           for commentary generation: Visual-Only, which relies on
tories, we adopt point-based spatiotemporal evaluation.               visual evidence; Knowledge-Only, which requires back-
                                                                      ground knowledge once the target entity is identified; and
4. Experiments                                                        Both, which requires both visual evidence and background
                                                                      knowledge, as illustrated in Figure 2a.
4.1. Evaluation Settings
                                                                          As shown in Table 3, model performance varies with
We     evaluate    11    representative    MLLMs       on             these information requirements, particularly in commentary
Video2Commentary-Bench, including two closed-source                   coverage and quality. Gemini-4 Argon [8] achieves lower
models, GPT-6.1-Sol [15] and Gemini-4 Argon [8], and                  unmatched rates and higher CW-F1 than GPT-6.1 Sol [15]
nine open-source models spanning different model families             across all three categories, although the source of its advan-
and parameter scales [17, 18, 22, 23, 25]. For consistent             tage differs. For Visual-Only and Knowledge-Only, Gem-
evaluation, we uniformly sample video frames at 1 FPS,                ini does not achieve higher average causal-weighted quality


                                                                  6

Table 2. Benchmark Results. Performance of 11 open- and closed-source MLLMs across the main and two diagnostic tasks of
Video2Commentary-Bench.

                                                                        Main Task                                         Diagnostic Task 1                                                     Diagnostic Task 2
 Models
                                                         Trig.F1      Cont.           Caus.            CW-F1        Acc@2s           P-STIoU@2s                        Rubric Score              Vis.Evid.                        Core Ev.    Fact.Acc.
 Open-source MLLMs
 Qwen3.8-27B [18]                                        31.21        31.66           50.75             8.73         29.93                       7.94                     30.01                              18.85                 28.42         5.49
 Qwen3.5-9B [17]                                         29.15        26.64           54.36             7.11         24.95                       2.98                     25.71                              14.92                 23.05         2.73
 Qwen3.5-35B-A3B [17]                                    30.43        32.77           55.10             8.75         26.42                       5.22                     26.87                              15.37                 24.02         3.11
 Qwen3.5-27B [17]                                        31.25        32.42           53.85             8.94         26.62                       7.66                     28.83                              17.20                 26.75         4.62
 InternVL3.5-30B-A3B[25]                                 30.09        27.78           51.10             7.39         11.17                       0.36                     23.42                              11.88                 19.14         2.81
 InternVL3.5-14B[25]                                     26.99        25.45           44.94             6.20          5.61                       0.32                     19.74                               8.53                 12.57         1.84
 GLM-4.6V-Flash [23]                                     27.75        25.33           38.71             6.33         13.63                       2.31                     20.91                               8.37                 13.25         3.16
 Gemma4-12B [22]                                         31.12        25.42           53.13             7.28         22.04                       2.00                     19.95                               7.45                 12.00         3.96
 Gemma4-26B-A4B [22]                                     29.48        31.13           50.43             8.36         21.05                       2.47                     20.42                               7.19                 12.02         5.94
 Closed-source MLLMs
 GPT-6.1 Sol [15]                                        29.90        44.34           55.81             11.50        46.88                       22.75                    49.77                              46.17                 54.47          2.36
 Gemini-4 Argon [8]                                      32.53        43.46           57.74             12.22        56.32                       27.48                    52.60                              44.47                 53.26         11.88


                                                                                                                                                                                                                           GPT-6.1 Sol, 1 FPS, 640 px
Error Type                                                       Error Type                                                   Error Type
                                                                                                                                                                                                                           GPT-6.1 Sol, 2 FPS, 640 px
                                                55.41%                                                     53.92%                                                          55.41%
      Focus
                                           45.20%
                                                                      Focus
                                                                                                        46.52%
                                                                                                                                    Focus                                52.97%
                                                                                                                                                                         52.58%                                            GPT-6.1 Sol, 1 FPS, 1280 px
      Entity                     25.77%                               Entity                 24.54%                                 Entity
                                                                                                                                                            25.77%
                                                                                                                                                            25.85%                                                         Gemini-4-Argon, 1 FPS, 640 px
                                  28.38%                                                     23.76%                                                        24.44%
                                                                                                                                                                                                                       10




                                                                                                                                                                                               Timing error rate (%)
                                                                                                                                  Action/                                        65.21%
    Action/                                         65.21%           Action/                                     66.11%                                                         63.31%
   Outcome                                42.96%                    Outcome                             45.02%                   Outcome                                         64.97%

    Conflict
                   2.49%
                                                                     Conflict
                                                                              2.74%                                                         2.49%
                                                                                                                                  Conflict 1.95%
                                                                                                                                                                                                                        8
                    3.58%                                                      4.22%                                                        2.24%

    Timing         3.78%                                             Timing        4.24%
                                                                                                                                             3.78%
                                                                                                                                   Timing 3.56%
                                                                                                                                             3.36%
                                                                                                                                                                                                                        6
                          19.07%                                                             27.77%
                                                                                                                                                                                                                        4
                                                                                                                                                        19.07%
    Express                                                          Express                                                      Express              17.63%
                       12.18%                                                           17.18%                                                       14.89%
                            17.53%                                                     14.66%                                                         17.53%
    Correct
                                           47.73%
                                                                     Correct
                                                                                                        46.34%
                                                                                                                                  Correct               19.49%
                                                                                                                                                       19.10%                                                           2
               0            20       40        60         80                                                                                 0        20          40       60             80
               Percentage of evaluated samples (%)
                                                                               0        20         40       60
                                                                               Percentage of evaluated samples (%)
                                                                                                                     80
                                                                                                                                             Percentage of evaluated samples (%)                                       0
                    Main Task                                                      Main Task                                                     1 FPS, 640 px          2 FPS, 640 px
                                                                                                                                                                                                                            1        2       3          4
                    Diagnostic Task 2                                              Diagnostic Task 2                                             1 FPS, 1280 px                                                                 Causal tolernce (s)
(a) Error types of GPT-6.1 Sol in (b) Error types of Gemini-4 Argon in (c) Error Types across three input (d) Evaluation results under different
Main Task and Diagnostic Task 2.  Main Task and Diagnostic Task 2.     configurations in the main task.   temporal tolerances.

Figure 3. Commentary Quality Analysis and Temporal Sensitivity. Comparison of commentary error distributions across models, tasks,
and input configurations, together with timing error rates under different causal temporal tolerances.


Table 3. Model performance across annotation types. For                                                                         models exhibit higher unmatched rates for Knowledge-Only
the main task, we report UnMatched Rate (UMR) alongside four                                                                    and Both than for Visual-Only. Meanwhile, Both achieves
matching-based metrics grouped into three annotation types.                                                                     the highest content scores among matched samples but also
                                                                                                                                the highest unmatched rates. This contrast suggests that
Models                               Anno.Type                 UMR Trig.F1 Cont. Caus. CW-F1
                                                                                                                                models can generate high-quality descriptions when suc-
                                     Visual-Only               59.71 57.27 45.41 57.52 21.93                                    cessfully triggered, yet struggle to identify and timely com-
GPT-6.1 Sol [15]
                                     Knowledge-Only 67.30 51.88 46.13 36.36 21.56                                               ment on events requiring both visual and contextual under-
                                     Both                      67.90 50.56 46.98 47.62 21.80                                    standing.
                                     Visual-Only               32.05 78.54 45.14 57.71 29.36
Gemini-4 Argon [8]
                                     Knowledge-Only 46.28 71.26 39.05 61.54 26.55                                               Effects of Sampling Rate and Resolution. We further
                                     Both                      49.16 67.46 48.60 55.26 30.15                                    evaluate GPT-6.1 Sol [15] under different frame sam-
                                                                                                                                pling rates and input resolutions to examine whether ad-
                                                                                                                                ditional visual information consistently improves perfor-
among matched samples, suggesting that its advantage in                                                                         mance across the three tasks. As reported in Table 4, the
CW-F1 primarily comes from broader commentary cover-                                                                            improvements are limited and do not necessarily translate
age. For Both, however, Gemini achieves improvements in                                                                         into better commentary decisions. In particular, increasing
both coverage and matched-sample quality. Notably, both                                                                         the sampling rate to 2 FPS produces 228 additional pre-


                                                                                                                          7

Table 4. Impact of frame sampling rate and input resolution. We evaluate GPT-6.1-sol [15] under three configurations: 1 FPS at 640
px (long side), 2 FPS at 640 px (long side), and 1 FPS at 1280 px (long side).

                               Main Task                           Diagnostic Task 1                       Diagnostic Task 2
FPS Res.
           Trig.F1     Cont.        Caus.        CW-F1        Acc@2s       P-STIoU@2s Rubric Score Vis.Evid.           Core Ev.   Fact.Acc.
 1   640 29.90         44.34        55.81        11.50        46.88        22.75           49.77        46.17        54.47        2.36
 2   640 29.44(−0.46) 45.35(+1.01) 55.56(−0.25) 11.53(+0.03) 48.34(+1.46) 24.46(+1.71)     49.58(−0.19) 45.98(−0.19) 53.74(−0.73) 2.66(+0.30)
 1   1280 29.67(−0.23) 45.45(+1.11) 60.55(+4.74) 11.79(+0.29) 49.21(+2.33) 24.07(+1.32)    50.54(+0.77) 47.40(+1.23) 55.90(+1.43) 2.29(−0.07)



dictions but only 16 additional temporal matches, indicat-              Table 5. Agreement Between Human and Model Judgments.
ing that more frequent observations encourage commentary                Pairwise agreement between human judgments and those pro-
generation without a proportional improvement in trigger                duced by GPT-6.1 Sol and GPT-6 Astra, as well as between the
                                                                        two models, measured by weighted Cohen’s κ, mean absolute er-
accuracy. Although denser sampling provides more tempo-
                                                                        ror (MAE), and Pearson correlation (r).
ral observations and higher resolution exposes finer visual
details, models still struggle to determine which observa-
                                                                         Metric           Human–6.1 Sol Human–6 Astra 6.1 Sol –6 Astra
tions warrant commentary and when to express them. These
results suggest that improving visual input alone is insuf-              Weighted κ           0.723            0.685              0.824
                                                                         MAE                  0.128            0.149              0.079
ficient to overcome the challenges of event selection and
                                                                         Pearson r            0.733            0.686              0.829
evidence-grounded commentary generation.

                                                                        Evaluation Consistency Analysis. To assess agreement
                                                                        between automated and human judgments, we use strati-
Error Type Analysis. We classify commentary errors                      fied random sampling to select 70 matched commentaries
into six categories: focus deviation (Focus), entity errors             from the main task and 30 from Diagnostic Task 2, pre-
or omissions (Entity), action/outcome errors or omissions               serving the overall proportions of Visual-Only, Knowledge-
(Action/Outcome), textual contradictions (Conflict), timing             Only, and Both while controlling their relative temporal po-
errors (Timing), and expression quality issues (Expression).            sitions within videos. Two volunteers independently eval-
Timing errors are assessed using a default tolerance of 3               uate the samples using the same ten criteria as the model
seconds, and we further examine how the results vary under              judges. As shown in Table 5, GPT-6.1 Sol and GPT-6-Astra
different temporal tolerances, as shown in Figure 3d.                   achieve weighted κ values of 0.723 and 0.685 against hu-
                                                                        man ratings, respectively, indicating good agreement, with
   The results reveal persistent difficulties in selecting rel-         GPT-6.1 Sol performing slightly better across all three met-
evant events and accurately describing fine-grained actions             rics. Agreement between the two models is higher, reaching
and outcomes. Providing explicit visual targets and improv-             a weighted κ of 0.824 and suggesting consistency across
ing input quality offer partial but uneven improvements,                model judges. However, this higher model–model agree-
without fully resolving these challenges. Figures 3a and 3b             ment also highlights remaining differences between auto-
show that GPT-6.1 Sol [15] and Gemini-4 Argon [8] exhibit               mated and human judgments. These results support the use
similar error distributions in the main task. When visual tar-          of model judges for commentary quality evaluation.
gets are provided in Diagnostic Task 2, both models show
substantial reductions in focus and action/outcome errors,              5. Conclusion
supporting the benefit of explicit visual guidance. Neverthe-
less, action/outcome errors or omissions still affect approx-           In this paper, we introduced Video2Commentary-Bench,
imately 43%–45% of samples, indicating that identifying                 a benchmark which evaluates the challenges of streaming
relevant regions does not guarantee accurate interpretation             sports commentary through the perspectives of event selec-
of the underlying events. Figure 3c further shows that in-              tion, visual evidence understanding, and language genera-
creasing the sampling rate or resolution yields limited and             tion. Our experiments reveal a notable gap between visual
category-dependent improvements in the main task. Specif-               evidence recognition and reliable commentary generation:
ically, 2 FPS input reduces action/outcome errors more sub-             correctly identifying or covering relevant evidence does not
stantially, whereas higher-resolution input brings greater              necessarily translate into factual correctness. While explicit
improvements in expression quality. These results suggest               visual targets help reduce focus and action/outcome errors,
that additional visual information alone is insufficient to             they do not fully resolve the challenges of accurate inter-
overcome the challenges of event selection and fine-grained             pretation. Moreover, increasing frame sampling rates and
commentary generation.                                                  resolutions yields limited and inconsistent improvements,


                                                                    8

suggesting that simply providing more visual information is             [9] James Hong, Haotian Zhang, Michaël Gharbi, Matthew
insufficient. Future progress requires models to better coor-               Fisher, and Kayvon Fatahalian. Spotting temporally precise,
dinate event selection, evidence interpretation, and accurate               fine-grained events in video. In European Conference on
expression under streaming constraints.                                     Computer Vision, pages 33–51. Springer, 2022. 2
                                                                       [10] Jie Lei, Licheng Yu, Tamara Berg, and Mohit Bansal. Tvqa+:
AI Use Statement                                                            Spatio-temporal grounding for video question answering. In
                                                                            Proceedings of the 58th annual meeting of the association
Generative AI tools assisted with manuscript language edit-                 for computational linguistics, pages 8211–8225, 2020. 2, 3
ing and the development of data-processing and evaluation              [11] Haopeng Li, Andong Deng, Jun Liu, Hossein Rahmani, Yu-
code. In the Main Task and Diagnostic Task 2, we used                       lan Guo, Bernt Schiele, Mohammed Bennamoun, and Qi-
LLM judges to assess generated commentary against pre-                      uhong Ke. Sports-qa: A large-scale video question answer-
defined criteria. Human annotators created and reviewed                     ing benchmark for complex and professional sports. Inter-
the reference commentary and visual-evidence annotations.                   national Journal of Computer Vision, 134(5):196, 2026. 2
The authors reviewed the evaluation procedures, results,               [12] Yixuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gang-
and manuscript claims and take full responsibility for the                  shan Wu, and Limin Wang. Multisports: A multi-person
work.                                                                       video dataset of spatio-temporally localized sports actions.
                                                                            In 2021 IEEE/CVF International Conference on Computer
                                                                            Vision (ICCV), pages 13516–13525. IEEE, 2021. 3
References
                                                                       [13] Zhaoyu Liu, Xi Weng, Lianyu Hu, Zhe Hou, Kan Jiang,
 [1] Guo Chen, Yicheng Liu, Yifei Huang, Baoqi Pei, Jilan Xu,               Jin Song Dong, and Yang Liu. Tennisexpert: towards expert-
     Yuping He, Tong Lu, Yali Wang, and Limin Wang. Cg-                     level analytical sports video understanding. arXiv preprint
     bench: Clue-grounded question answering benchmark for                  arXiv:2603.13397, 2026. 3
     long video understanding. In International Conference on          [14] Hassan Mkhallati, Anthony Cioppa, Silvio Giancola,
     Learning Representations, pages 45647–45682, 2025. 2, 3                Bernard Ghanem, and Marc Van Droogenbroeck. Soccernet-
 [2] Joya Chen, Ziyun Zeng, Yiqi Lin, Wei Li, Zejun Ma, and                 caption: Dense video captioning for soccer broadcasts com-
     Mike Zheng Shou. Live: Learning video llm with streaming               mentaries. In 2023 IEEE/CVF Conference on Computer Vi-
     speech transcription at scale. In 2025 IEEE/CVF Conference             sion and Pattern Recognition Workshops (CVPRW), pages
     on Computer Vision and Pattern Recognition (CVPR), pages               5074–5085. IEEE, 2023. 2, 3
     29083–29095. IEEE, 2025. 2, 3                                     [15] OpenAI.       GPT-6.1 Sol.      https : / / developers .
 [3] Jr-Jen Chen, Yu-Chien Liao, Hsi-Che Lin, Yu-Chu Yu, Yen-               openai.com/api/docs/models/gpt- 6.1- sol,
     Chun Chen, and Yu-Chiang F Wang. Rextime: A benchmark                  2026. Accessed: 2026-11-14. 2, 5, 6, 7, 8
     suite for reasoning-across-time in videos. Advances in Neu-       [16] Ji Qi, Jifan Yu, Teng Tu, Kunyu Gao, Yifan Xu, Xinyu Guan,
     ral Information Processing Systems, 37:28662–28673, 2024.              Xiaozhi Wang, Bin Xu, Lei Hou, Juanzi Li, et al. Goal:
     2, 3                                                                   A challenging knowledge-grounded video captioning bench-
 [4] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang,                     mark for real-time soccer commentary generation. In Pro-
     Gangshan Wu, and Limin Wang. Sportsmot: A large multi-                 ceedings of the 32nd ACM international conference on in-
     object tracking dataset in multiple sports scenes. In 2023             formation and knowledge management, pages 5391–5395,
     IEEE/CVF International Conference on Computer Vision                   2023. 2, 3
     (ICCV), pages 9887–9897. IEEE, 2023. 3                            [17] Qwen Team. Qwen3.5: Towards native multimodal agents,
 [5] Ismael Elsharkawi, Ahmed Sait, Silvio Giancola, Bernard                2026. 2, 6, 7
     Ghanem, Hossam Sharara, and Abdelrahman Eldesokey.                [18] Qwen Team. Qwen3.8-Max: A new bar for coding and
     Soccerlens: Grounded soccer video understanding beyond                 cowork, 2026. 6, 7
     accuracy. arXiv preprint arXiv:2605.09598, 2026. 2                [19] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and
 [6] Zixian Gao, Lixin Xiu, Penghao Luo, Xiangcheng Cao, Ziqi               Weidi Xie. Matchtime: Towards automatic soccer game
     Cai, Zhen Li, Erwin Wu, and Kaipeng Zhang. Dircast: Live               commentary generation. In Proceedings of the 2024 Confer-
     esports directing and commentary with a single streaming               ence on Empirical Methods in Natural Language Processing,
     video-language model. arXiv preprint arXiv:2610.31734,                 pages 1671–1685, 2024. 2, 3
     2026. 2, 3                                                        [20] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng
 [7] Kuangzhi Ge, Lingjun Chen, Kevin Zhang, Yulin Luo,                     Wang, and Weidi Xie. Towards universal soccer video un-
     Tianyu Shi, Liaoyuan Fan, Xiang Li, Guanqun Wang, and                  derstanding. In 2025 IEEE/CVF Conference on Computer
     Shanghang Zhang. Scbench: A sports commentary bench-                   Vision and Pattern Recognition (CVPR), pages 8384–8394.
     mark for video llms. arXiv preprint arXiv:2412.17637, 2024.            IEEE, 2025. 2
     2, 3                                                              [21] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. Finegym: A
 [8] Google DeepMind. Gemini 4 Argon Model Card. https:                     hierarchical video dataset for fine-grained action understand-
     / / deepmind . google / models / model - cards /                       ing. In 2020 IEEE/CVF Conference on Computer Vision and
     gemini- 4- argon/, 2026. Accessed: 2026-11-14. 2,                      Pattern Recognition (CVPR), pages 2613–2622. IEEE, 2020.
     6, 7, 8                                                                2, 3


                                                                   9

[22] Gemma Team. Gemma 4 technical report, 2026. 6, 7                         time understanding for infinite video streams, 2025. URL
[23] V Team, Wenyi Hong, Wenmeng Yu, Xiaotao Gu, Guo                          https://arxiv. org/abs/2510.09608, 95. 3
     Wang, Guobing Gan, Haomiao Tang, Jiale Cheng, Ji Qi,                [31] Ruyi Xu, Guangxuan Xiao, Yukang Chen, Liuning He, Kelly
     Junhui Ji, Lihang Pan, Shuaiqi Duan, Weihan Wang, Yan                    Peng, Yao Lu, and Song Han. Streamingvlm: Real-time un-
     Wang, Yean Cheng, Zehai He, Zhe Su, Zhen Yang, Ziyang                    derstanding for infinite video streams. In International Con-
     Pan, Aohan Zeng, Baoxu Wang, Bin Chen, Boyan Shi,                        ference on Learning Representations, pages 61463–61475,
     Changyu Pang, Chenhui Zhang, Da Yin, Fan Yang, Guoqing                   2026. 2
     Chen, Jiazheng Xu, Jiale Zhu, Jiali Chen, Jing Chen, Jin-           [32] Yuchen Yang, Yuqing Shao, Duxiu Huang, Linfeng Dong,
     hao Chen, Jinghao Lin, Jinjiang Wang, Junjie Chen, Leqi                  Yifei Liu, Suixin Tang, Xiang Zhou, Yuanyuan Gao, Wei
     Lei, Letian Gong, Leyi Pan, Mingdao Liu, Mingde Xu,                      Wang, Yue Zhou, et al. Stepping vlms onto the court:
     Mingzhi Zhang, Qinkai Zheng, Sheng Yang, Shi Zhong,                      Benchmarking spatial intelligence in sports. arXiv preprint
     Shiyu Huang, Shuyuan Zhao, Siyan Xue, Shangqin Tu,                       arXiv:2603.09896, 2026. 2
     Shengbiao Meng, Tianshu Zhang, Tianwei Luo, Tianxiang               [33] Benhui Zhang, Junyu Gao, and Yuan Yuan. A descriptive
     Hao, Tianyu Tong, Wenkai Li, Wei Jia, Xiao Liu, Xiao-                    basketball highlight dataset for automatic commentary gen-
     han Zhang, Xin Lyu, Xinyue Fan, Xuancheng Huang, Yan-                    eration. In Proceedings of the 32nd ACM international con-
     ling Wang, Yadong Xue, Yanfeng Wang, Yanzi Wang, Yi-                     ference on multimedia, pages 10316–10325, 2024. 2, 3
     fan An, Yifan Du, Yiming Shi, Yiheng Huang, Yilin Niu,              [34] Qirui Zheng, Zhengteng Lin, Yunyi Xiao, Junhao Li, Keyuan
     Yuan Wang, Yuanchang Yue, Yuchen Li, Yutao Zhang, Yut-                   Cheng, Xingbo Wang, Yongyi Wang, Lingfeng Li, Yunlong
     ing Wang, Yu Wang, Yuxuan Zhang, Zhao Xue, Zhenyu Hou,                   Lu, and Wenxin Li. Gamecommbench: A unified benchmark
     Zhengxiao Du, Zihan Wang, Peng Zhang, Debing Liu, Bin                    and type-aware evaluation for ai-generated game commen-
     Xu, Juanzi Li, Minlie Huang, Yuxiao Dong, and Jie Tang.                  tary. arXiv preprint arXiv:2610.11129, 2026. 2, 3
     Glm-4.5v and glm-4.1v-thinking: Towards versatile multi-
     modal reasoning with scalable reinforcement learning, 2025.
     6, 7
[24] Kaiwen Wang, Kaili Zheng, Rongrong Deng, Yiming
     Shi, Chenyi Guo, and Ji Wu. Boxcomm: Benchmark-
     ing category-aware commentary generation and narration
     rhythm in boxing. arXiv preprint arXiv:2604.04419, 2026.
     2, 3
[25] Weiyun Wang, Zhangwei Gao, Lixin Gu, Hengjun Pu, Long
     Cui, Xingguang Wei, Zhaoyang Liu, Linglin Jing, Sheng-
     long Ye, Jie Shao, et al. Internvl3.5: Advancing open-source
     multimodal models in versatility, reasoning, and efficiency.
     arXiv preprint arXiv:2508.18265, 2025. 6, 7
[26] Lifang Wu, Yuyang Wu, Yangdong Gao, Fengyu Liu, Ya
     Jing, and Liang Wang. Nba streaming: A large-scale bench-
     mark for fine-grained basketball commentary generation in
     continuous streams. arXiv preprint arXiv:2608.09200, 2026.
     2, 3
[27] Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy,
     Yuqing Wang, Chi Lu, Christopher Lai, Yanjun He, Xun
     Shao, Zhuoqing Xie, et al. Sportu: A comprehensive sports
     understanding benchmark for multimodal large language
     models. In International Conference on Learning Represen-
     tations, pages 29892–29950, 2025. 3
[28] Junbin Xiao, Angela Yao, Yicong Li, and Tat-Seng Chua.
     Can i trust your answer? visually grounded video question
     answering. In 2024 IEEE/CVF Conference on Computer Vi-
     sion and Pattern Recognition (CVPR), pages 13204–13214.
     IEEE, 2024. 2, 3
[29] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie
     Zhou, and Jiwen Lu. Finediving: A fine-grained dataset
     for procedure-aware action quality assessment. In 2022
     IEEE/CVF Conference on Computer Vision and Pattern
     Recognition (CVPR), pages 2939–2948. IEEE, 2022. 2
[30] Ruyi Xu, Guangxuan Xiao, Yukang Chen, Liuning He,
     Kelly Peng, Yao Lu, and Song Han. Streamingvlm: Real-


                                                                    10

                                            Supplementary Material
A. More Details in Dataset                                           and commentary annotation counts for all videos.
A.1. Video Collection and Selection                                  A.2. Annotation Guidelines and Examples
We primarily collect videos from sports broadcasts on                A.2.1. Annotation Format.
YouTube, covering sports with different competition struc-           Each annotation records a commentary utterance, its start
tures, action characteristics and commentary requirements.           and end times, and its transcribed text, as detailed in Table 7.
Since streaming sports commentary depends on both cur-               When part of an utterance corresponds to visible evidence,
rent footage and preceding competition context, we select            we associate it with one or more bounding boxes. Each box
complete, continuous competition units to preserve how key           records the corresponding video frame, timestamp, position
events unfold and the context in which they occur.                   and size as percentages of the frame dimensions, and the
    Video boundaries follow the structure of each sport              associated commentary phrase. Each box also includes a
rather than a fixed duration. Specifically, we retain an en-         labels field indicating the information required to gen-
tire race for racing sports, one quarter or overtime period          erate the corresponding commentary: Visual-Only requires
for basketball, one athlete’s complete free-skating perfor-          visual information alone; Knowledge-Only requires back-
mance, one height round for high jump and pole vault, one            ground knowledge without visual information once the tar-
bout for fencing, and one game for badminton. This design            get entity is specified; and Both requires visual information
provides context for identifying participants, understanding         and background knowledge jointly. An utterance may have
competition states and connecting successive events, while           multiple boxes covering different participants, objects or
limiting lengthy content unrelated to the current competi-           moments. Utterances without identifiable visual evidence
tion unit. It thereby aims to reduce the influence of addi-          retain their text and timestamps without associated boxes.
tional retrieval and memory demands on the evaluation of
sports commentary capabilities.                                      A.2.2. Annotation Examples
    Different sports also introduce distinct visual under-           We present representative examples across six commentary
standing and commentary requirements. Racing sports em-              scenarios: Athlete Introduction, Continuous Actions, Ath-
phasize competitors’ positions, changes in ranking and fin-          lete Comparison, Athlete Interaction, Multi-Athlete Refer-
ishing results; basketball, fencing and badminton involve            ence and Outcome Awareness. These examples illustrate
interactions among multiple participants and rapid offen-            how commentary phrases are linked to visual clue involv-
sive and defensive actions; free skating requires under-             ing different participants and moments, including cases that
standing successive technical elements and their transitions;        require multiple boxes or reference previously observed
and high jump and pole vault require interpreting competi-           events. Together, they demonstrate how our annotations
tion progress through attempt outcomes and preceding at-             capture diverse relationships between sports commentary
tempts. These differences allow the benchmark to cover               and its supporting visual clues.
varied event rhythms and visual clues, assessing whether
models can select and describe events that warrant commen-           Athlete Introduction. This scenario introduces an indi-
tary within their competition context.                               vidual athlete’s identity, competition background or past
    We manually screen videos for visual quality, audio              achievements. When commentary introduces a visible ath-
quality and commentary content. Footage must allow ma-               lete, we annotate the athlete with a timestamped bounding
jor participants and key actions to be identified and sup-           box and link the box to the corresponding mention in the
port bounding-box annotation of relevant people, objects or          commentary, as shown in Figure 4. Each box is further la-
scoreboards. Commentary must be intelligible, synchro-               beled as Visual-Only, Knowledge-Only or Both according
nized with the footage, and sufficiently frequent and fo-            to whether the associated commentary requires visual in-
cused on competition events to support transcription and             formation, background knowledge or their combination.
alignment with visual evidence. We exclude duplicates,
incomplete competition units, low-quality footage, videos
                                                                     Continuous Actions. This scenario covers commentary
with frequent audio interruptions or noticeable audiovisual
                                                                     describing a sequence of actions unfolding over time. As
desynchronization, and videos whose commentary largely
                                                                     illustrated in Figure 5, we annotate the relevant athlete or
diverges from the competition shown. The final collection
                                                                     object at the onset of each described action and link each
contains 81 videos spanning 9 sports, totaling approxi-
                                                                     timestamped bounding box to the corresponding commen-
mately 15.54 hours. We retain the original audio for sub-
                                                                     tary phrase. A single utterance may therefore include multi-
sequent transcription and manual verification. Table 6 lists
                                                                     ple boxes for the same athlete at different moments, preserv-
the competition information, competition units, durations



                                                                11

Table 6. Complete video inventory of Video2Commentary-Bench. #Comm. denotes the total number of commentary segments, and
#Boxed Comm. denotes the number of segments associated with at least one visual evidence box.

                                                                                                                                                          #Boxed
#    Sport        Competition                                         Competition Unit                                                   Dur.    #Comm.
                                                                                                                                                          Comm.
1    Running      World Athletics Championships Budapest 2023         Men’s 800m Final                                                   10:01       28       23
2    Running      World Athletics Championships Doha 2019             Men’s 800m Final                                                   06:01       20       20
3    Running      World Athletics U20 Championships Tampere 2018      Men’s 800m Final                                                   07:28       26       23
4    Running      World Indoor Championships Kujawy Pomorze 2026      Men’s 800m Final                                                   09:56       26       25
5    Running      World Athletics Championships Budapest 2023         Women’s 800m Final                                                 10:19       36       31
6    Running      IAAF World Championships London 2017                Women’s 800m Final                                                 09:38       22       19
7    Running      World Indoor Championships Kujawy Pomorze 2026      Women’s 800m Final                                                 10:34       38       31
8    Running      World Athletics Championships London 2017           Women’s 800m Semi-Finals 1                                         05:38       15       15
9    Running      World Athletics Championships London 2017           Women’s 800m Semi-Finals 2                                         06:22       38       32
10   Running      World Athletics Championships London 2017           Women’s 800m Semi-Finals 3                                         05:31       20       18
11   Running      World Athletics Championships Doha 2019             Women’s 800m Final                                                 06:03       18       18
12   Running      World Athletics Indoor Championships Glasgow 2024   Women’s 800m Final                                                 08:43       22       19
13   Running      World Indoor Championships Nanjing 2025             Women’s 800m Final                                                 08:11       19       16
14   Running      World Athletics Relays Gaborone 2026                Men’s 4×400m Final                                                 13:02       50       32
15   Swim         World Swimming Championships 2022 Melbourne         Women’s 100m Freestyle Final                                       07:29       36       22
16   Swim         World Swimming Championships 2022 Melbourne         Men’s 100m Freestyle Final                                         06:40       22       15
17   Swim         World Swimming Championships 2022 Melbourne         Women’s 50m Backstroke SemiFinals 1                                04:55       20       14
18   Swim         World Swimming Championships 2022 Melbourne         Women’s 50m Backstroke SemiFinals 2                                04:57       16       10
19   Swim         World Swimming Championships 2022 Melbourne         Men’s 50m Backstroke SemiFinals 1                                  05:29       25       18
20   Swim         World Swimming Championships 2022 Melbourne         Men’s 50m Backstroke SemiFinals 2                                  06:42       20       12
21   Swim         World Swimming Championships 2022 Melbourne         Women’s 200m Butterfly Final                                       08:35       30       20
22   Swim         World Swimming Championships 2022 Melbourne         Men’s 200m Butterfly Final                                         09:16       28       19
23   Swim         World Swimming Championships 2022 Melbourne         Women’s 100m Breaststorke Final                                    07:04       23       14
24   Swim         World Swimming Championships 2022 Melbourne         Men’s 100m Breaststroke Final                                      06:59       24       16
25   Swim         World Swimming Championships 2022 Melbourne         Women’s 100m Individual Medley Semifinals 1                        05:14       23       14
26   Swim         World Swimming Championships 2022 Melbourne         Women’s 100m Individual Medley Semifinals 2                        05:18       19       13
27   Swim         World Swimming Championships 2022 Melbourne         Men’s 100m Individual Medley Semifinals 1                          05:49       21       14
28   Swim         World Swimming Championships 2022 Melbourne         Men’s 100m Individual Medley Semifinals 2                          06:51       31       19
29   Swim         World Swimming Championships 2022 Melbourne         Men’s 400m Freestyle Final                                         10:21       33       25
30   Swim         World Swimming Championships 2022 Melbourne         Women’s 4×50m Freestyle Final                                      07:52       38       26
31   Swim         World Swimming Championships 2022 Melbourne         Men’s 4×50m Freestyle Final                                        08:24       25       15
32   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 1(Li Yu-Hsiang)                    07:40       29       20
33   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 2(Donovan Carrillo)                07:55       22       15
34   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 5(Adam Hagara)                     07:54       21       14
35   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 7(Aleksandr Selevko)               08:43       23       16
36   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 12(Jin Boyang)                     07:41       16       10
37   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 16(Sato Shun)                      08:04       22       19
38   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 19(Cha Junhwan)                    08:31       23       19
39   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 20(Mikhal Shaidorov)               08:05       26       19
40   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 21(Daniel Grassl)                  08:16       26       19
41   Free Skate   Milano Cortina 2026 Winter Olympics                 Men Single Skating Free Skating 24(Ilia Malinin)                   08:30       28       18
42   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 1(Lorine Schild)                 07:54       20       15
43   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 4(Kimmy Repond)                  08:01       26       21
44   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 7(Lara Naki Gutmann)             08:24       26       24
45   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 9(Julia Sauter)                  08:05       27       22
46   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 12(Amber Glenn)                  08:14       20       19
47   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 15(Niina Petrokina)              08:00       28       26
48   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 17(Isabeau Levito)               07:41       23       18
49   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 18(Loena Hendrickx)              07:49       24       22
50   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 20(Adeliia Petrosian)            08:40       26       22
51   Free Skate   Milano Cortina 2026 Winter Olympics                 Women Single Skating Free Skating 24(Naka Ami)                     08:38       22       18
52   Basketball   2016 NBA Regular Season (Feb27 2016)                Golden State Warriors vs. Oklahoma City Thunder — First Quarter    20:19       89       64
53   Basketball   2016 NBA Regular Season (Feb27 2016)                Golden State Warriors vs. Oklahoma City Thunder — Sceond Quarter   22:57      103       79
54   Basketball   2016 NBA Regular Season (Feb27 2016)                Golden State Warriors vs. Oklahoma City Thunder — Third Quarter    26:19      118      100
55   Basketball   2016 NBA Regular Season (Feb27 2016)                Golden State Warriors vs. Oklahoma City Thunder — Fourth Quarter   31:14      135      117
56   Basketball   2016 NBA Regular Season (Feb27 2016)                Golden State Warriors vs. Oklahoma City Thunder — Overtime         20:20       74       66
57   Fencing      FIE World Championships Hong Kong 2026              Men’s Individual Foil Semifinal 2                                  11:52       58       49
58   Fencing      2026 NCAA Fencing Championships                     Women’s Individual Epée Final                                     18:25       77       68
59   Fencing      Tokyo 2020 Olympics                                 Women’s Individual Epée Gold Medal Match                          22:44       94       88
60   Fencing      London 2012 Olympics                                Men’s Individual Sabre Semifinal 1                                 13:14       54       45
61   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 1- 2.17m                                     13:29       52       47
62   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 2- 2.22m                                     16:24       60       54
63   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 3- 2.27m                                     21:14       82       77
64   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 4- 2.31m                                     21:15       81       74
65   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 5- 2.34m                                     13:35       39       38
66   High Jump    Paris 2024 Olympics                                 Men’s High Jump Final 6- 2.36m                                     10:43       48       45
67   Pole Vault   Tokyo 2020 Olympics                                 Men’s Pole Vault Final 1- 5.55m                                    28:28      111       85
68   Pole Vault   Tokyo 2020 Olympics                                 Men’s Pole Vault Final 2- 5.70m                                    34:28       97       84
69   Pole Vault   Tokyo 2020 Olympics                                 Men’s Pole Vault Final 3- 5.80m                                    39:26      126      109




                                                                                 12

                                   Table 6. Complete video inventory of Video2Commentary-Bench (continued).

                                                                                                                                                #Boxed
#    Sport          Competition                                 Competition Unit                                              Dur.    #Comm.
                                                                                                                                                Comm.
70   Short Track    ISU Short Track World Tour Gdańsk 2025     Men’s 1000m Final A                                           04:51       14        11
71   Short Track    ISU Short Track World Tour Gdańsk 2025     Women’s 500m Final B                                          04:22       18        11
72   Short Track    ISU Short Track World Tour Dordrecht 2025   Women’s 1500m Final B                                         07:39       22        18
73   Short Track    ISU Short Track World Tour Gdańsk 2025     Men’s 1000m Semifinal 1                                       06:41       23        18
74   Short Track    ISU Short Track World Tour Gdańsk 2025     Women’s 1500m Semifinal Heat 1                                10:35       42        33
75   Short Track    ISU Short Track World Tour Dordrecht 2025   Men’s 500m Semifinal Heat 1                                   05:57       23        20
76   Short Track    ISU Short Track World Tour Dordrecht 2025   Men’s 500m Semifinal Heat 2                                   03:37       12        11
77   Short Track    ISU Short Track World Tour Dordrecht 2025   Men’s 5000m Relay Semifinal Heat 1                            09:59       33        27
78   Short Track    ISU Short Track World Tour Dordrecht 2025   Women’s 1000m Final A                                         08:01       27        24
79   Badminton      Paris 2024 Olympics                         Men’s Singles Badminton Gold Medal Match Game 1               30:54       98        93
80   Badminton      Paris 2024 Olympics                         Men’s Singles Badminton Gold Medal Match Game 2               32:20       90        84
81   Badminton      Tokyo 2020 Olympics                         Men’s Doubles Badminton Bronze Medal Match Game 1             23:03       64        57
Total (81 videos)                                                                                                          15:32:32     3,254    2,680


Table 7. Structure of commentary and visual-clue annotations in Video2Commentary-Bench. Each commentary utterance includes
its transcript, temporal boundaries, and associated visual clue boxes. Box-level fields specify the clue location, corresponding commentary
phrase, and information type (Visual-Only, Knowledge-Only or Both).

Field                        Description
start, end                   Start and end times of the commentary utterance in the original video.
text                         Full transcript of the commentary utterance.
bbox                         List of visual clue boxes associated with the utterance. The list may be empty or absent when no identifiable visual
                             clue is available.
frame                        Video frame number on which the box is annotated.
time                         Timestamp of the annotated frame in the original video, in seconds.
x, y                         Position of the box’s upper-left corner, expressed as percentages of the frame width and height.
width, height                Size of the box, expressed as percentages of the frame width and height.
rotation                     Rotation angle of the box; zero indicates no rotation.
description                  Commentary text associated with the box. Angle brackets identify the entity enclosed by the box.
labels                       Information required to generate the associated commentary: Visual-Only, visual information alone; Knowledge-
                             Only, background knowledge without visual information once the target entity is specified; Both, visual information
                             and background knowledge jointly.



ing the temporal order and correspondence between succes-                          boxes may refer to athletes appearing in the same frame or
sive actions and their supporting visual evidence.                                 at different moments, making their respective roles explicit
                                                                                   while capturing how the interaction unfolds over time.
Athlete Comparison. This scenario covers commentary
comparing two or more athletes in terms of their perfor-                           Multi-Athlete Reference. This scenario covers commen-
mance, positions or competitive status. As illustrated in                          tary that collectively refers to multiple athletes through a
Figure 6, we annotate each athlete separately and link each                        single expression. As illustrated in Figure 8, we annotate
timestamped bounding box to the corresponding commen-                              each referenced athlete with a separate timestamped bound-
tary phrase. The boxes may refer to athletes appearing in                          ing box, making the individual visual targets of the collec-
the same frame or at different moments, making the subjects                        tive reference explicit.
of the comparison explicit while preserving their individual
visual references.                                                                 Outcome Awareness. This scenario focuses on commen-
                                                                                   tary describing the competitive outcomes of athletes’ ac-
Athlete Interaction. This scenario covers commentary                               tions rather than directly describing the athletes or their ac-
describing interactions between two or more athletes, such                         tions. As shown in Figure 9, we annotate the athlete respon-
as overtaking, defending or competing for position. As il-                         sible for the outcome with a timestamped bounding box and
lustrated in Figure 7, we annotate each athlete involved in                        link it to the corresponding commentary phrase. Although
the interaction separately and link each timestamped bound-                        the described outcome may not be directly visible within
ing box to the corresponding commentary phrase. The                                the annotated region, this scenario requires models to track


                                                                          13

   Running
                 00:00:37,500                  00:00:38,000                  00:00:38,640                       00:00:39,000              00:00:39,500


                   "start": "00:00:38,000"                                                  "end": "00:00:48,600"

                   "text": "Tsige Duguma ran away with the title in Glasgow and has carried on that form. Went to Paris where she took a silver medal in the
                   Olympic Games behind Keely Hodgkinson. She's the world leading athlete this year, just dipping under 1:59."

                   "bbox":

                   "x": 62.43            "y": 26.64            "width": 22.04               "height": 73.35     "time": 38.64     "labels": "Knowledge-Only"

                   "description": "Tsige Duguma ran away with the title in Glasgow and has carried on that form. Went to Paris where she took a silver medal in
                   the Olympic Games behind Keely Hodgkinson. She's the world leading athlete this year, just dipping under 1:59."




  Pole Vault
                00:03:41,000                   00:03:42,000                  00:03:43,000                       00:03:44,000              00:03:45,560


                   "start": "00:03:45,430"                                                  "end": "00:03:53,300"

                   "text": "and Here he is the great Armand Duplantis, just 21 years of age, rank No.1 in the world, season best of 6.10m."

                   "bbox":

                   "x": 45.22            "y": 49.99            "width": 6.74                "height": 31.53     "time": 225.56,   "labels": "Knowledge-Only",

                   "description": "and Here he is the great Armand Duplantis, just 21 years of age, rank No.1 in the world, season best of 6.10m."




     Swim
                00:00:36,920                   00:00:37,500                  00:00:38,500                       00:00:39,500              00:00:40,500


                   "start": "00:00:34,430",                                                 "end": "00:00:46,350",

                   "text": "Swimming in lane one, representing People's Republic of China, Pan Zhanle. Pan Zhanle is only 18 years of age. He's got a best time of
                   46.19. In lane one."

                   "bbox":

                   "x": 61.99            "y": 20.85            "width": 16.39               "height": 68.13     "time": 36.92,    "labels": "Both",

                   "description": "Swimming in lane one, representing People's Republic of China, Pan Zhanle. Pan Zhanle is only 18 years of age. He's got a best
                   time of 46.19. In lane one."


Figure 4. Annotation Example 1 (Athlete Introduce). This scenario introduces an individual athlete’s identity, competition background
or past achievements.


the actions of visual entities and their resulting outcomes.                                olution before being fed into the model. The frames are
                                                                                            then divided chronologically into non-overlapping batches,
B. More Details in Evaluation                                                               each covering 10 seconds of video, to simulate continuous
                                                                                            streaming input.
B.1. Main task: Causal Streaming Commentary                                                    During streaming generation, the model sequentially re-
     Generation                                                                             ceives the current batch of frames, their corresponding
B.1.1. Pipeline for Main Task                                                               timestamps and the complete history of previously gener-
We first sample video frames at 1 FPS, recording the                                        ated commentary. Based only on the observed frames and
original-video timestamp and global frame index for each                                    historical context, the model determines whether commen-
frame. The sampled frames are stored in LMDB, and their                                     tary is needed. If an event warrants commentary, the model
width and height are reduced to half of the original res-                                   selects one or more frames from the current batch and gen-


                                                                                 14

 Free Skate
                00:01:40,000                    00:01:40,480                   00:01:41,500                       00:01:41,880             00:01:42,500


                  "start": "00:01:43,470"                                                     "end": "00:01:45,350"

                  "text": "Good footwork to Triple Lutz."

                  "bbox":

                  "x": 43.64             "y": 27.02             "width": 26.92                "height": 45.74     "time": 100.48    "labels": "Visual-Only"

                  "description": "<Good footwork> to Triple Lutz."

                  "x": 50.16             "y": 34.55             "width": 20.73                "height": 42.27      "time": 101.88   "labels": "Visual-Only"

                  "description": "Good footwork to <Triple Lutz>."




 Free Skate
                00:03:04,680                   00:03:05,000                    00:03:05,500                       00:03:06,500             00:03:07,160


                  "start": "00:03:07,269",                                                    "end": "00:03:11,570",

                   "text": "Triple lutz, double axle. Points, points and points."

                  "bbox":

                  "x": 48.20             "y": 47.87             "width": 9.55                 "height": 40.14     "time": 184.68,   "labels": "Visual-Only",

                  "description": "<Triple lutz>, double axle. Points, points and points."

                  "x": 46.47             "y": 23.55             "width": 17.69                "height": 61.57     "time": 187.16,   "labels": "Visual-Only",

                  "description": "Triple lutz, <double axle>. Points, points and points."



Figure 5. Annotation Example 2 (Continuous Actions). This scenario covers commentary describing a sequence of actions unfolding
over time.


erates the corresponding commentary text for each selected                                    the LLM judge.
frame; otherwise, it returns an empty output. Each pre-
diction contains the generated commentary and its selected                                    Commentary Triggering and Temporal Accuracy. We
frame index, which is linked to the original-video times-                                     establish chronological one-to-one correspondences be-
tamp.                                                                                         tween predicted and reference commentaries based on their
    After each batch, the predictions are saved to a JSON                                     trigger times. Specifically, we use the predicted trigger
file and incorporated into the commentary history for sub-                                    timestamp and the start time of the reference commentary
sequent batches. All batches within the same video are pro-                                   for matching. A prediction is eligible for matching when the
cessed sequentially in chronological order, ensuring that the                                 absolute temporal difference does not exceed a threshold δ.
model can only access previously observed visual informa-                                     We employ dynamic programming to maximize the num-
tion and preventing future-frame leakage, thereby satisfying                                  ber of valid matches while preserving chronological order,
the causal constraints of streaming commentary generation.                                    and then minimize the total absolute temporal error among
B.1.2. Evaluation Metrics for Main Task                                                       solutions with the same number of matches. Each predic-
                                                                                              tion and reference can participate in at most one match.
We evaluate streaming commentary generation from four
                                                                                              The matching process relies solely on temporal informa-
perspectives: commentary triggering and temporal accu-
                                                                                              tion, without considering the semantic similarity of com-
racy, commentary quality, causal consistency, and joint per-
                                                                                              mentary texts. Unmatched predictions and references are
formance. We first establish temporal correspondences be-
                                                                                              treated as false positives and false negatives respectively.
tween predicted and reference commentaries, followed by a
                                                                                              We use δ = 2.0 s as the primary threshold and additionally
quality assessment of matched pairs using GPT-6.1 Sol as
                                                                                              evaluate thresholds of 1.0 and 5.0 s. Matching is performed


                                                                                    15

   Running
                 00:02:33,500                  00:02:34,000                   00:02:34,560                       00:02:35,000                       00:02:35,500


                   "start": "00:02:26,880",                                                  "end": "00:02:38,280",

                   "text": "Jenny Meadows. that was quick through the first 200 meters, so 27 seconds is incredibly fast, but she's followed by Goule and Nakaayi.
                   they all like to lead, these women.",

                   "bbox":

                   "x": 54.61           "y": 11.39            "width": 37.67                 "height": 76.63     "time": 154.56            "labels": "Both"

                   "description": "but <she>'s followed by Goule and Nakaayi. they all like to lead, these women.

                   "x": 32.13           "y": 11.97            "width": 32.13                 "height": 76.43     "time": 154.56            "labels": "Both"

                   "description": "but she's followed by <Goule> and Nakaayi. they all like to lead, these women."

                   "x": 4.56            "y": 17.95            "width": 25.84                 "height": 71.22     "time": 154.56            "labels": "Both"

                   "description": "but she's followed by Goule and <Nakaayi>. they all like to lead, these women."




 Short Track
                00:04:19,500                   00:04:20,000                   00:04:21,000                       00:04:22,000                       00:04:22,920



                   "start": "00:04:17,410"                                                   "end": "00:04:23,829"

                   "text": "And it's Luca Spechenhauser going around the outside, and he will bring in Thomas Nadalini.",

                   "bbox":

                   "x": 6.49            "y": 29.41            "width": 16.23                 "height": 33.28     "time": 258.8             "labels": "Visual-Only"

                   "description": "And it's <Luca Spechenhauser> going around the outside,"

                   "x": 10.93           "y": 34.80            "width": 22.72                 "height": 53.67     "time": 262.92,           "labels": "Visual-Only",

                   "description": "and <he> will bring in Thomas Nadalini."

                   "x": 18.29           "y": 19.79            "width": 25.75                 "height": 71.38     "time": 262.92,           "labels": "Visual-Only",

                   "description": "and he will bring in <Thomas Nadalini>."



Figure 6. Annotation Example 3 (Athlete Comparison). This scenario covers commentary comparing two or more athletes in terms of
their performance, positions or competitive status.


independently within each video, and dataset-level metrics
are computed by pooling matched pairs and counts across                                                                          1        ∑︂
                                                                                                               MTE =                               |t̂i − tj |,       (2)
videos.                                                                                                                         |Mδ |
                                                                                                                                        (i,j)∈Mδ
   Let Mδ denote the set of matched prediction-reference
                                                                                                                                 1        ∑︂
pairs, and let Np and Ng denote the total numbers of pre-                                                      MSD =                               (t̂i − tj ),       (3)
dicted and reference commentaries respectively. We com-                                                                         |Mδ |
                                                                                                                                        (i,j)∈Mδ
pute Trigger F1 (Trig.F1) as
                                                                                         where t̂i denotes the predicted trigger time and tj denotes
                                     2|Mδ |                                              the reference commentary start time. A positive MSD indi-
                     Trig.F1 =               .                          (1)              cates delayed commentary, while a negative value indicates
                                    Np + N g
                                                                                         early commentary.
  We further evaluate temporal accuracy using the Mean
Temporal Error (MTE) and Mean Signed Delay (MSD):                                        Commentary Quality. We use GPT-6.1-Sol as the LLM
                                                                                         judge to assess each matched prediction against its ref-
                                                                                         erence commentary, up to ten preceding model-generated


                                                                                16

  Basketball
                 00:24:09,160                  00:24:09,500                   00:24:10,000                          00:24:10,500               00:24:10,720


                   "start": "00:24:07,920"                                                   "end": "00:24:14,270"

                   "text": "Singler now on Curry. crossover. step back. 3 pointer. bang"

                   "bbox":

                   "x": 24.0625          "y": 35.77            "width": 5,                   "height": 18.44        "time": 1449.16,   "labels": "Visual-Only",

                   "description": "<Singler> now on Curry."

                   "x": 15.31            "y": 33.11            "width": 4.87                 "height": 19.55        "time": 1449.16,   "labels": "Visual-Only",

                   "description": "Singler now on <Curry>."




   Fencing
                 00:20:20,500                   00:20:21,000                   00:20:21,760                          00:20:22,500              00:20:22,500



                   "start": "00:21:30,730"                                                   "end": "00:21:41,010"

                   "text": "Oh, what a performance. She didn't wait long. In that last minute, she knew she had to get the score and she caught the Popescu."

                   "bbox":

                   "x": 36.63            "y": 21.41            "width": 22.04                "height": 45.81        "time": 1221.76    "labels": "Visual-Only"

                   "description": "In that last minute, she knew she had to get the score and she caught the <Popescu>."

                   "x": 38.55            "y": 26.33            "width": 47.39                "height": 42.40        "time": 1221.76    "labels": "Visual-Only"

                   "description": "In that last minute, <she> knew <she> had to get the score and <she> caught the Popescu."


Figure 7. Annotation Example 4 (Athlete Interaction). This scenario covers commentary describing interactions between two or more
athletes.




  Running
                 00:05:41,000                  00:05:42,000                  00:05:43,000                           00:05:43,500              00:05:44,500


                   "start": "00:05:37,010"                                                  "end": "00:05:46,589"

                   "text": "And Australia not out of the running yet. Thomas Reynolds has the baton for them. The medals are surely between these three. They're
                   miles clear of the rest at the moment."

                   "bbox":

                   "x": 52.34            "y": 30.16            "width": 18.65               "height": 41.16         "time": 343        "labels": "Visual-Only",

                   "description": "The medals are surely between these three. They're miles clear of the rest at the moment."

                   "x": 39.31            "y": 35.83            "width": 6.5625              "height": 29.33         "time": 343        "labels": "Visual-Only"

                   "description": "The medals are surely between these three. They're miles clear of the rest at the moment."

                    "x": 46.25           "y": 32.99            "width": 13.49               "height": 47.33         "time": 343,       "labels": "Visual-Only",

                   "description": "The medals are surely between these three. They're miles clear of the rest at the moment."


Figure 8. Annotation Example 5 (Multi-Athlete Reference). This scenario covers commentary that collectively refers to multiple athletes
through a single expression.




                                                                                  17

 Badminton
                  00:14:14,500                     00:14:15,000                00:14:15,500                          00:14:15,880             00:14:16,500


                    "start": "00:14:16,330"                                                   "end": "00:14:17,280"

                    "text": "Oh my goodness! Trickery!"

                    "bbox":

                    "x": 46.10            "y": 46.53              "width": 8.33               "height": 30.78       "time": 855.88     "labels": "Visual-Only"

                    "description": "Oh my goodness! Trickery!"




  Basketball
                  00:02:13,000                     00:02:13,440                   00:02:14,000                       00:02:14,500             00:02:15,000


                    "start": "00:02:13,580"                                                      "end": "00:02:17,820"

                    "text": "Waiters. The 3 pointer misses. Varejao hauls it in."

                    "bbox":

                    "x": 28.54            "y": 45.83              "width": 5.32                  "height": 27.45     "time": 133.44,   "labels": "Visual-Only"

                    "description": "Waiters. The 3 pointer misses."



Figure 9. Annotation Example 6 (Outcome Awareness). This scenario focuses on commentary describing the competitive outcomes of
athletes’ actions rather than directly describing the athletes or their actions.

Table 8. Evaluation criteria for commentary quality. Each criterion is judged as MET, UNMET, or NA. Visual-clue items are evaluated
separately with a weight of 8.

Criterion                                Weight                             Description
Core Event                                    10                            Conveys at least one central event or key point from the reference.
Entities                                       9                            Correctly identifies important athletes, teams, officials, and other entities.
Action                                         9                            Accurately describes the principal sports action.
Outcome                                       8                             Accurately describes results, consequences, score changes, or game states.
Context                                        5                            Remains consistent with the surrounding competition context.
Relevance                                     5                             Addresses the annotated event rather than unrelated broadcast details.
Informativeness                               4                             Provides specific and useful information rather than vague observations.
Factuality                                    10                            Avoids contradictions and unsupported specific claims.
Non-redundancy                                4                             Adds new information without merely repeating recent commentary.
Clarity                                        2                            Uses clear, coherent language suitable for sports commentary.



commentaries, and annotated visual-clue descriptions. As                                            For each matched prediction-reference pair (i, j), we
summarized in Table 8, the evaluation consists of ten gen-                                       calculate a normalized quality score Rij :
eral criteria: core event, entities, action, outcome, context,                                                   ∑︁                   ∑︁
relevance, informativeness, factuality, non-redundancy, and                                                         k∈Aij wk sijk + 8    e∈Vij vije
                                                                                                          Rij =        ∑︁                           ,  (4)
clarity. Each criterion receives a MET, UNMET or NA judg-                                                                 k∈Aij wk + 8|Vij |
ment. In addition, each distinct annotated visual clue is
independently evaluated with a weight of 8, using MET or                                         where Aij denotes the applicable general criteria, Vij rep-
UNMET. Bounding boxes associated with the same visual-                                           resents the distinct visual-clue items, and wk is the weight
clue description are consolidated into a single evidence                                         of criterion k. Both sijk and vije equal 1 for MET and 0 for
item.                                                                                            UNMET. General criteria judged as NA are excluded from
                                                                                                 both the numerator and denominator.


                                                                                     18

  The Content Score (Cont.) is calculated as the average                    evidence. Predictions that violate the causal constraint re-
quality score over matched commentary pairs:                                ceive a reduced contribution, while unmatched predictions
                                                                            and references are penalized through the denominator.
                           1         ∑︂
                Cont. =                       Rij .              (5)        B.1.3. More Results for Main Task
                          |Mδ |
                                   (i,j)∈Mδ
                                                                            As shown in Table 9, existing MLLMs still struggle with
                                                                            reliable streaming commentary generation. Although some
Causal Consistency. We evaluate whether correctly ex-                       models achieve high recall, their substantially lower preci-
pressed visual clues are temporally available when the cor-                 sion indicates that many predictions fail to align with ref-
responding commentary is generated. For each matched                        erence commentaries within the temporal tolerance. GPT-
prediction, only visual-clue items judged as MET and as-                    6.1 Sol achieves the highest content score on matched pairs,
sociated with valid evidence timestamps are considered as-                  whereas Gemini-4 Argon leads in Trigger F1 and both joint
sessable.                                                                   metrics. This suggests that higher quality among matched
   Let Eij denote the set of assessable visual clues for a                  commentaries does not necessarily yield better overall
matched pair (i, j), and let τje denote the earliest annotated              streaming performance. Open-source models achieve com-
timestamp of clue e. A clue is considered causally valid if                 petitive triggering performance but remain behind closed-
                                                                            source models in commentary quality. Causal consistency
                       t̂i + δc ≥ τje ,                          (6)        is also limited: even the best model satisfies the temporal
where δc = 1.0 s is the causal tolerance.                                   constraint for only 57.74% of assessable visual clues.
    For each matched pair with at least one assessable clue,                    Together, these results highlight the difficulty of coordi-
its causal score Cij is defined as                                          nating commentary timing, content quality, and consistency
                      ∑︁                                                    with the temporal availability of visual evidence.
                         e∈Eij I(t̂i + δc ≥ τje )
              Cij =                               ,      (7)                B.1.4. Visualization of Main Task
                                 |Eij |
                                                                            We select three representative examples from different
where I(·) is the indicator function.                                       sports to visualize the streaming commentary generated by
   Dataset-level Causal Consistency (Caus.) is computed as                  all 11 evaluated models, as shown in Figures 10, 11 and 12.
the total number of causally valid clues divided by the total               Each example presents the video frames, reference com-
number of assessable clues across matched commentaries:                     mentary, and model-generated commentary in chronolog-
                                                                            ical order, providing an intuitive comparison of model per-
                ∑︁            ∑︁                                            formance on continuous sports videos and highlighting dif-
                   (i,j)∈Mδ       e∈Eij I(t̂i + δc ≥ τje )                  ferences in commentary triggering, generated content, and
      Caus. =              ∑︁                                .   (8)
                              (i,j)∈Mδ |Eij |                               consistency with visual evidence.

Predictions without assessable visual clues are excluded                    C. Diagnostic Task 1: Commentary to Spa-
from this statistic. For joint evaluation, we assign Cij = 1                   tiotemporal Grounding
to such predictions as a neutral causal factor.
                                                                            C.1. Pipeline for Diagnostic Task 1
Joint Evaluation. To jointly assess commentary trigger-                     For each target commentary segment, we sample the cor-
ing and content quality, we calculate Rubric-F1 as                          responding video context at 1 FPS and retain each frame’s
                              ∑︁                                            timestamp in the original video. The model receives the
                            2 (i,j)∈Mδ Rij                                  competition name, commentary context, target commentary
             Rubric-F1 =                     .      (9)
                                Np + N g                                    and video frames in chronological order. Given these in-
Unlike the Content Score, Rubric-F1 accounts for missed                     puts, it identifies the visual evidence supporting the target
reference commentaries and redundant predictions through                    commentary and outputs one or more timestamp–bounding-
its normalization.                                                          box pairs. Each pair specifies when the evidence appears
    We further incorporate causal consistency into Causal-                  and where the relevant entity is located, with bounding-box
Weighted F1 (CW-F1):                                                        coordinates normalized to a 0–1000 scale.
                          ∑︁
                        2 (i,j)∈Mδ Rij Cij                                  C.2. Evaluation Metrics for Diagnostic Task 1
             CW-F1 =                         .        (10)                  Since our visual-clue annotations identify representative
                              Np + Ng
                                                                            moments of relevant actions rather than continuous object
This metric jointly considers triggering accuracy, commen-                  trajectories, we adopt point-based spatiotemporal localiza-
tary quality and temporal consistency with annotated visual                 tion metrics.


                                                                       19

Table 9. Performance comparison on Main Task across key aspects: trigger precision (Precision), trigger recall (Recall), trigger F1
(Trigger F1), mean temporal error (Time Error), matched commentary quality (Content Score), quality-weighted trigger F1 (Rubric F1),
causal consistency (Causal Cons.) and causal-weighted trigger F1 (Causal-Weighted F1). All scores are percentages except Time Error
(seconds).

Models                 Precision Recall Trigger F1 Time Error Content Score Rubric F1 Causal Cons. Causal-Weighted F1
Open-source MLLMs
Qwen3.8-27B              20.39    66.50      31.21        0.91           31.66          9.88        50.75              8.73
Qwen3.5-9B               19.57    57.10      29.15        0.89           26.64          7.77        54.36              7.11
Qwen3.5-35B-A3B          21.46    52.30      30.43        0.95           32.77          9.97        55.10              8.75
Qwen3.5-27B              22.03    53.72      31.25        0.95           32.42         10.13        53.85              8.94
InternVL3.5-30B-A3B      20.60    55.73      30.09        0.93           27.78          8.36        51.10              7.39
InternVL3.5-14B          16.61    71.97      26.99        0.82           25.45          6.87        44.94              6.20
GLM-4.6V-Flash           21.72    38.41      27.75        0.92           25.33          7.03        38.71              6.33
Gemma4-12B               21.30    57.71      31.12        0.93           25.42          7.91        53.13              7.28
Gemma4-26B-A4B           22.49    42.78      29.48        0.93           31.13          9.18        50.43              8.36
Closed-source MLLMs
GPT-6.1 Sol              25.68    35.77      29.90        0.97           44.34         13.25        55.81              11.50
Gemini-4 Argon           22.72    57.22      32.53        0.91           43.46         14.14        57.74              12.22



   For each commentary description d, let Gd = {(tj , Bj )}           matched timestamp-bounding-box pairs:
denote the ground-truth timestamp–bounding-box pairs and
Pd = {(t̂i , B̂i )} denote the corresponding model pre-                                               |Mδ |
                                                                                           Acc@δ =          .                  (12)
dictions. When valid segment boundaries are available,                                                 N
ground-truth boxes outside the evaluated segment are re-              A pair is considered temporally correct when its timestamp
moved, yielding G′d . Descriptions with no remaining                  difference does not exceed δ, regardless of its spatial IoU.
ground-truth boxes are excluded from evaluation.
                                                                      Spatial Localization Quality. We evaluate spatial local-
Spatiotemporal Matching. For each temporal tolerance                  ization using the mean IoU of temporally matched pairs:
δ, we perform one-to-one matching between predicted and
ground-truth boxes using the Hungarian algorithm. The
                                                                                                ∑︁
                                                                                                  (i,j)∈Mδ IoU(B̂i , Bj )
matching first maximizes the number of pairs satisfying                   Matched-mIoU@δ =                                . (13)
                                                                                                         |Mδ |
|t̂i − tj | ≤ δ, and then maximizes their total spatial IoU.
Matching is performed independently for each retained                 This metric measures spatial overlap conditioned on suc-
commentary description within its video. Let Mδ denote                cessful temporal matching.
the pooled set of valid matched pairs across all retained de-
scriptions.                                                           Joint Spatiotemporal Localization. We adopt Point-
     The evaluation denominator is defined as                         based Spatiotemporal Intersection over Union (P-STIoU) to
                  ∑︂                                                  jointly evaluate temporal and spatial localization:
            N=       max (|G′d |, |Pd |) + Norphan ,     (11)
                  d                                                                             ∑︁
                                                                                                  (i,j)∈Mδ IoU(B̂i , Bj )
                                                                               P-STIoU@δ =                                . (14)
where Norphan denotes additional predictions that cannot                                                   N
be assigned to a valid commentary query. Invalid prediction
boxes are included in the prediction counts but cannot form           Unmatched predictions and ground-truth boxes contribute
valid matches. This formulation penalizes both missing and            zero to the numerator. Thus, P-STIoU jointly penalizes tem-
redundant predictions.                                                poral localization errors, inaccurate bounding boxes, and
                                                                      missing or redundant predictions.
Temporal Localization Accuracy. We measure tempo-
ral localization accuracy as the proportion of successfully           Mean Temporal Error. We additionally report the mean
                                                                      absolute timestamp difference over a separate one-to-one
                                                                      temporal assignment. For each retained description, we


                                                                 20

  Stream Video Input


                                                                                                               Kiprotich, the Kenyan, PB in qualification. every athlete in
    Ground Truth
                                                                                                               this field ran at least a 1:58 to make it into The Showdown.

                                                          The camera pans across the starting line, showing Kiprotich in         Kiprotich raises her hand to acknowledge the crowd, with
    Qwen3.8-27B
                                                          lane 3 and Duguma in lane 2 as the field settles into position.        her season best of 1:59.65 displayed on the screen.

                                                                                                               The graphic updates to show Kiprotich's
                                                                                                               season best and personal best of 1:59.65.
     Qwen3.5-9B
                                                                                                                                Kiprotich raises her hand to
                                                                                                                                acknowledge the crowd's support.

                                                                                                               The graphic updates to display Kenya's Kiprotich's season
                                                                                                               and personal bests of 1:59.65, ranking her 23rd in the world.
  Qwen3.5-35B-A3B
                                                                                                                                Kiprotich raises a hand to acknowledge the crowd, her
                                                                                                                                focus sharpening as the start of the final approaches.

                                                                                                               The broadcast highlights Kenya's Kiprotich, displaying
    Qwen3.5-27B
                                                                                                               her season best of 1:59.65 and world ranking of 23.

                                                                                                                                Kiprotich raises her hand, signaling
 InternVL3.5-30B-A3B
                                                                                                                                her readiness for the race.

                       The athlete in a yellow and green uniform                                               Kiprotich, representing Kenya, stands confidently
                       prepares for the race, focusing intently.                                               with hands on hips, ready to start.
   InternVL3.5-14B
                                                                                                                                                  Kiprotich raises her hand, acknowledging the
                                                                                                                                                  crowd's support before the race begins.

   GLM-4.6V-Flash                                                                      No commentary generated in this interval.

                                                                                                               Kipropotich acknowledges the crowd with a           The athlete maintains her
    Gemma4-12B                                                                                                 wave as she prepares for the upcoming heat.         focus on the track, ready for
                                                                                                                                                                   the start of the competition.

                                                                                                                                Kiprotich waves to the crowd
  Gemma4-26B-A4B
                                                                                                                                as she prepares for the race.

                                                                                                                                Kenya's Kiprotich raises a hand to greet
     GPT-6.1-Sol
                                                                                                                                the crowd as the introductions continue.

                                                                                                                                In lane three is Kenya's Vivian Chebet Kiprotich,
   Gemini-4-Argon                                                                                                               ranked 23rd in the world with a personal and season's
                                                                                                                                best of 1:59.65, giving a wave to the spectators.


Figure 10. The Example 1 of Main Task. The example is taken from the women’s 800m final at the World Athletics Indoor Championships
Glasgow 2024.


maximize the number of pairs between valid predictions and                                           2 seconds improves localization scores across all models.
ground-truth boxes, then minimize their total absolute tem-                                          However, Gemini-4 Argon achieves an Acc@2s of 56.32%
poral error without applying a temporal threshold or con-                                            but a P-STIoU@2s of only 27.48%, indicating that success-
sidering spatial IoU. Let T denote the pooled assignments                                            ful temporal matching does not necessarily imply precise
across all retained descriptions:                                                                    spatial grounding.
                           1 ∑︂                                                                          Closed-source models outperform open-source models
                MTE =              |t̂i − tj |.         (15)                                         across all reported metrics. Gemini-4 Argon and GPT-6.1
                          |T |
                                        (i,j)∈T                                                      Sol achieve similar matched-box mIoU scores of 48.79%
                                                                                                     and 48.53% on their respective temporally matched sam-
   We evaluate temporal tolerances δ ∈ {0.5, 1.0, 2.0} sec-
                                                                                                     ples, while Gemini achieves substantially higher Acc@2s.
onds for Acc and P-STIoU, and report Matched-mIoU at
                                                                                                     Its higher joint score therefore reflects a stronger tempo-
δ = 2.0 seconds. All accuracy and P-STIoU scores are
                                                                                                     ral localization result alongside similar conditional spatial
micro-averaged across evaluated boxes. We use Acc@2s
                                                                                                     overlap. Nevertheless, matched-box mIoU remains below
and P-STIoU@2s as the primary metrics in the main results.
                                                                                                     50% for both models, indicating that precise spatial ground-
C.3. More results for Diagnostic Task 1                                                              ing remains challenging even when temporal matching suc-
                                                                                                     ceeds.
As shown in Table 10, current models still struggle to jointly
                                                                                                         Among open-source models, temporal and spatial local-
localize the temporal and spatial evidence supporting com-
                                                                                                     ization strengths do not always coincide. Qwen3.5-27B
mentary. Increasing the temporal tolerance from 0.5 to


                                                                                              21

  Stream Video Input


                                         So canny leave
    Ground Truth
                                         that from Axelsen.

                                         Viktor Axelsen lunges dramatically to the side, stretching his
                                         reach to keep the shuttle in play during a tense exchange.
    Qwen3.8-27B
                                                                             Axelsen walks off the court with a look of intense focus,
                                                                             the scoreboard showing the match is at a critical 20-19.

                                                                             Axelsen stands at the net, looking
     Qwen3.5-9B
                                                                             down as the point concludes.

                                         Axelsson lunges forward for a net shot, but the shuttle
  Qwen3.5-35B-A3B
                                         lands just out of reach as the point concludes.

                                                                             The camera focuses on Axelsen as he walks back to the
    Qwen3.5-27B
                                                                             service line, preparing to serve with the score at 15-13.

                                                                             Axelsen secures the point with a well-placed
 InternVL3.5-30B-A3B
                                                                             shot, showcasing his strategic prowess.

                                                                             Viktor Axelsen walks towards the
   InternVL3.5-14B
                                                                             net, preparing for the next serve.

                                                                                               A player in red walks across the court, with
                                                                                               "AXELSEN DENMARK" visible on his back.
   GLM-4.6V-Flash
                                                                                                                                    The player in red adjusts his headband and
                                                                                                                                    wristband, preparing for the next phase of play.

                                                                             Viktor Axelsen stands on court, looking
    Gemma4-12B
                                                                             toward the crowd as the rally concludes.

                                                          Viktor Axelsen walks away from
  Gemma4-26B-A4B
                                                          the court as the rally concludes.

                                                                             Axelsen gets on the board, levelling
     GPT-6.1-Sol
                                                                             the opening game at 1–1.

                                                                             Axelsen wins the rally to level the score at 1-1 and
   Gemini-4-Argon                                                            retrieves the shuttlecock as he prepares to serve.


Figure 11. The Example 2 of Main Task. The example is taken from Game 1 of the men’s singles badminton gold medal match between
Viktor Axelsen and Kunlavut Vitidsarn at the Paris 2024 Olympics.

Table 10. Complete results on Diagnostic Task1. All scores are percentages except MTE (seconds). mIoU measures spatial overlap over
temporally matched pairs, and P-STIoU denotes point-based spatiotemporal IoU.

Models                 Acc@0.5s    Acc@1.0s         Acc@2.0s            MTE          mIoU@2.0s              P-STIoU@0.5s                 P-STIoU@1.0s               P-STIoU@2.0s
Open-source MLLMs
Qwen3.8-27B                10.59       19.72              29.93          8.13                  26.51                        3.08                        5.46                           7.94
Qwen3.5-9B                  6.73       14.95              24.95         12.48                  11.96                        0.78                        1.81                           2.98
Qwen3.5-35B-A3B             8.72       16.75              26.42          7.72                  19.74                        1.81                        3.42                           5.22
Qwen3.5-27B                 8.16       15.84              26.62          9.69                  28.77                        2.41                        4.70                           7.66
InternVL3.5-30B-A3B         3.26        6.58              11.17         14.30                   3.23                        0.11                        0.23                           0.36
InternVL3.5-14B             1.74        3.54               5.61         38.00                   5.64                        0.10                        0.19                           0.32
GLM-4.6V-Flash              3.56        7.77              13.63         12.52                  16.92                        0.53                        1.29                           2.31
Gemma4-12B                  5.99       13.03              22.04         11.79                   9.09                        0.54                        1.19                           2.00
Gemma4-26B-A4B              6.76       12.96              21.05         12.31                  11.73                        0.80                        1.50                           2.47
Closed-source MLLMs
GPT-6.1 Sol                22.09       35.55              46.88           4.97                 48.53                      11.32                        18.40                      22.75
Gemini-4 Argon             25.34       42.64              56.32           2.72                 48.79                      13.36                        22.40                      27.48



achieves higher matched-box mIoU than Qwen3.8-27B,                                  through higher temporal localization accuracy. This illus-
whereas Qwen3.8-27B obtains better joint performance                                trates the need to coordinate temporal and spatial ground-


                                                                             22

  Stream Video Input


                                        Another <quad>, that's a quad     Another quad, that's a quad
    Ground Truth
                                        toe, triple toe. Five so far.     toe, <triple toe>. Five so far.

                                                        Shaidorov launches into a jump, his                    He lands the combination, with on-screen
                                                        body fully extended in the air as the                  graphics confirming a height of 0.54 meters and
                                                        bonus time clock ticks down.                           an airtime of 0.66 seconds for the first jump.
    Qwen3.8-27B                                                                                                                                     Shaidorov glides away from the
                                                                                                                                                    sequence, his running total surging
                                                                                                                                                    to 82.85 as he transitions into a
                                                                                                                                                    low, dynamic pose.

                                                        Mikhail Shaidorov launches                                                                  He lands the jump cleanly
     Qwen3.5-9B
                                                        into a powerful jump.                                                                       and glides forward.

                                                        Shaidorov launches into a powerful jump, reaching a                                         The technical score updates to
  Qwen3.5-35B-A3B                                       height of 0.54 meters with 0.66 seconds of airtime.                                         82.85 with a strong 2.66 execution
                                                                                                                                                    grade as Shaidorov lands cleanly.

                                                                                             Shaidorov executes a jump, with on-                    The scoreboard updates to 82.95 as
    Qwen3.5-27B                                                                              screen telemetry showing a height of 0.54              Shaidorov glides into a deep lunge,
                                                                                             meters and an airtime of 0.66 seconds.                 extending his arm toward the ice.

                                                        Shaidorov executes a powerful        He lands gracefully, maintaining his balance
 InternVL3.5-30B-A3B                                    jump, showcasing his                 and continuing his fluid performance.
                                                        athleticism and control.

                                                        Skater executes a powerful          Skater performs a dynamic             Skater glides smoothly across the ice,
   InternVL3.5-14B                                      jump, showcasing athleticism        spin, demonstrating control           maintaining poise and balance.
                                                        and precision.                      and elegance.

                                                                                                A powerful jump with impressive
   GLM-4.6V-Flash
                                                                                                height and airtime.

                                                                                             Shaidorov executes a powerful jump,                    The scoreboard updates
    Gemma4-12B                                                                               showing great height and extension.                    to show a technical score
                                                                                                                                                    of 82.85 for the jump.

                                                                                            Mikhail Shaidorov lands a jump
  Gemma4-26B-A4B
                                                                                            and extends his arms for balance.

                                                                                                               Shaidorov links two jumps in combination, opening
     GPT-6.1-Sol
                                                                                                               his arms as he glides away from the second landing.

                                                                                                               Entering the bonus time of his       He adds a third jump to complete
                                                                                                               program, Shaidorov executes a        the combination—though he has
                                                                                                               big jump combination, reaching       to fight for the landing—with the
   Gemini-4-Argon                                                                                              0.54 meters of height on the first   pass carrying a massive 15.07
                                                                                                               jump and 0.37 meters on the          base value and 2.66 in execution
                                                                                                               second.                              to surge his technical score to
                                                                                                                                                    82.85.


Figure 12. The Example 3 of Main Task. The example is taken from Mikhal Shaidorov’s men’s singles free skating performance at the
Milano Cortina 2026 Winter Olympics.


ing. The highest open-source P-STIoU@2s reaches only                               C.4. Visualization of Diagnostic Task 1
7.94%, leaving substantial room for improvement in link-
                                                                                   As shown in Figure 13, we present two examples of model
ing commentary to its supporting visual evidence.                                  predictions for commentary-to-spatiotemporal grounding,
   Mean temporal error (MTE) provides a complemen-                                 comparing predicted timestamps and bounding boxes with
tary view beyond fixed-tolerance accuracy. Since MTE                               human annotations. These examples illustrate whether
uses an independent assignment without a temporal thresh-                          models locate the visual targets referred to in the commen-
old, it also captures errors beyond the matching window.
                                                                                   tary at the correct moments, helping distinguish temporal
Both closed-source models achieve MTE below 5 seconds,
                                                                                   deviations from spatial localization errors.
whereas all open-source models exceed 7 seconds, with
InternVL3.5-14B reaching 38 seconds. These results show
that some models exhibit not only low accuracy within strict
temporal tolerances but also substantial average temporal
deviations among predictions included in the independent
assignment.



                                                                            23

                            "start": "00:15:12,150"                                                     "end": "00:15:41,369"
                            "text": "What a block! And then produces the winner on top of it. And that's the sort of attacking play that I remember so vividly from his
                            final in Tokyo, Axelsen. Look at that! That is inch-perfect, threaded down the line, and immediately after he's been under severe pressure.
                            Yeah, that was the block, and after that came the bullet. And it's five points clear now.",
 00:15:11,200               "description": "What a block!"
        Ground Truth




 00:15:12,000            00:15:22,000                  00:15:22,000                 00:15:27,000                  00:15:12,000                 00:15:12,000

         Qwen3.8-27B               Qwen3.5-9B                           Qwen3.5-35B-A3B                                    Qwen3.5-27B          InterVL3.5-30B-A3B




00:15:14,000             00:15:25,000                  00:15:13,000                 00:15:26,000                  00:15:31,000                 00:15:12,000

      InterVL3.5-14B          GLM-4.6V-Flash                   Gemma4-12B              Gemma4-26B-A4B                       GPT-6.1 Sol              Gemini-4 Argon


                           "start": "00:19:56,410"                                                   "end": "00:20:28,570"
                           "text" / "description": "Well, that time, comfortably over. So, a better jump from the defending Olympic champion. I'm not sure it's a jump
                          that is going to send shivers through the likes of Armand Duplantis. But, all the same, it's about building momentum as the bar gets higher and
                          the ability to make the adjustment, and that is a great example of it.",
00:19:55,920

        Ground Truth




00:20:08,000             00:19:56,000                  00:19:56,000                 00:19:56,000                  00:20:00,000                 00:20:05,000

         Qwen3.8-27B               Qwen3.5-9B              Qwen3.5-35B-A3B                  Qwen3.5-27B            InterVL3.5-30B-A3B                InterVL3.5-14B




00:19:57,000             00:20:06,000                 00:20:13,000                  00:20:15,000                  00:19:56,000

     GLM-4.6V-Flash              Gemma4-12B               Gemma4-26B-A4B                     GPT-6.1 Sol                Gemini-4 Argon

        Figure 13. The Example of Diagnostic Task 1. It compares predicted timestamps and bounding boxes with human annotations.


D. Diagnostic Task 2: Box-conditioned Com-                                               D.2. Evaluation Metrics for Diagnostic Task 2
    mentary Generation                                                                   We follow the commentary quality evaluation protocol of
D.1. Pipeline for Diagnostic Task 2                                                      the Main Task, using the same ten criteria and reporting the
                                                                                         same four metrics, including Weighted Commentary Qual-
For each group of target bounding boxes, we sample con-                                  ity Score, Visual Evidence Coverage, Core Event Accuracy,
text frames at 1 FPS and retain their timestamps in the                                  and Factual Accuracy. Since the target visual clues are ex-
original video. The model receives the competition name,                                 plicitly provided, this task does not evaluate commentary
all preceding human-annotated commentary segments from                                   triggering, temporal localization or causal consistency.
the same video, the frames in chronological order, and the
target bounding boxes with their timestamps. The com-                                    D.3. More Results for Diagnostic Task 2
mentary history includes segments without boxes and pro-                                 As shown in Table 11, current models still struggle to gener-
vides context about athlete identities, scores, and compe-                               ate accurate, reliable sports commentary even when explicit
tition progress. Given these inputs, the model generates                                 visual targets are provided. All models score above 98%
commentary about the specified targets, returning only text                              on clarity, yet their action, outcome and factuality scores
without predicting timestamps or boxes. We assess the gen-                               remain substantially lower. This gap indicates that fluent
erated commentary against the reference commentary and                                   expression does not ensure accurate event understanding.
visual-clue descriptions for accuracy, relevance, and factual                            Given target regions, models must still identify key actions,
consistency.                                                                             interpret their competitive significance, and ensure the ac-
                                                                                         curacy of specific claims.


                                                                                  24

Table 11. Complete results on Diagnostic Task 2 across key aspects: weighted commentary quality score (W-Score), core event (Core
Ev.), entities (Ent.), action (Act.), outcome (Out.), context (Ctx.), relevance (Rel.), informativeness (Info.), factuality (Fact.), clarity (Clar.),
and visual evidence coverage (Vis. Evid.).


Models                         W-Score Core Ev. Ent.                 Act.      Out.     Ctx.      Rel.     Info. Fact. Clar. Vis. Evid.
Open-source MLLMs
Qwen3.8-27B                      30.01         28.42       39.22     25.87    23.05     48.61    49.21     36.34     5.49     99.67       18.85
Qwen3.5-9B                       25.71         23.05       32.12     22.03    17.98     45.27    45.77     32.19     2.73     98.49       14.92
Qwen3.5-35B-A3B                  26.87         24.02       36.83     23.20    19.06     44.92    46.48     32.74     3.11     99.86       15.37
Qwen3.5-27B                      28.83         26.75       37.68     24.55    20.86     50.28    47.58     35.75     4.62     98.99       17.20
InternVL3.5-30B-A3B              23.42         19.14       28.30     20.59    16.25     44.54    48.38     21.48     2.81     99.91       11.88
InternVL3.5-14B                  19.74         12.57       26.35     15.16    11.61     49.43    35.54     16.57     1.84     99.90        8.53
GLM-4.6V-Flash                   20.91         13.25       26.41     15.43    12.20     58.67    37.99     15.67     3.16     98.42        8.37
Gemma4-12B                       19.95         12.00       27.73     13.44    12.30     50.52    36.34     13.34     3.96     99.95        7.45
Gemma4-26B-A4B                   20.42         12.02       27.33     13.21    11.95     58.26    34.32     10.83     5.94     99.98        7.19
Closed-source MLLMs
GPT-6.1 Sol                      49.77         54.47       51.99 48.99 41.78 68.15 82.39 87.79 2.36 99.98                                 46.17
Gemini-4 Argon                   52.60         53.26       63.24 50.53 45.91 71.01 81.19 82.65 11.88 99.62                                44.47


    Closed-source models show clear advantages in over-                       E. Prompts
all quality and visual evidence coverage. Gemini-4 Argon
achieves a weighted quality score of 52.60%, compared                         The Main Task prompt guides models to use incoming
with 30.01% for Qwen3.8-27B, the strongest open-source                        video frames and previously generated commentary to re-
model. Nevertheless, visual evidence coverage remains be-                     turn frame–commentary pairs, or indicate that no commen-
                                                                              tary is needed. The Diagnostic Task 1 prompt asks mod-
low 50% across all models, and the highest factuality satis-
faction rate is only 11.88%. Explicit target boxes therefore                  els to locate evidence for the target commentary in times-
leave substantial challenges in evidence interpretation and                   tamped video frames and return timestamp–bounding-box
reliable commentary generation.                                               pairs. The Diagnostic Task 2 prompt asks models to gen-
    The two closed-source models also exhibit different                       erate a commentary passage for the target bounding boxes
strengths. GPT-6.1 Sol scores higher on core event, infor-                    using video context and preceding human annotations.
mativeness and visual evidence coverage, whereas Gemini-
4 Argon performs better on entities, action, outcome and
factuality. These differences suggest that broader coverage
of event details and visual clues does not necessarily corre-
spond to greater accuracy. Evaluating sports commentary
therefore requires attention to both content coverage and
factual reliability, as a single aggregate score can obscure
these distinctions.
D.4. Visualization of Diagnostic Task 2
As shown in Figure 14 and 15, we present two examples
comparing commentary generated by 11 models given tar-
get bounding boxes and video context with the reference
commentary. These examples illustrate differences in en-
tity identification, key action descriptions, and event under-
standing.




                                                                         25

                           00:13:14,000     00:13:15,000   00:13:16,000   00:13:17,000    00:13:18,000   00:13:19,000   00:13:20,000   00:13:21,000   00:13:22,000




    00:13:23,120           00:13:23,000     00:13:24,000   00:13:25,000   00:13:26,000    00:13:27,000   00:13:28,000   00:13:29,000   00:13:30,000   00:13:31,000




    Given Bounding Box                                                                   Video Context

          Ground Truth           Oh! That's a beautiful! That's a lovely disguise. Yeah, well played by Aaron Chia.

            Qwen3.8-27B          The Malaysians celebrate their point, with Aaron Chia raising his arm in a gesture of triumph.

             Qwen3.5-9B          The rally concludes with a decisive point for the Indonesian pair, Ahsan and Setiawan, as they celebrate the win.

                                 The Indonesian pair celebrate the point with a high-five, showing
      Qwen3.5-35B-A3B            their chemistry and determination in this crucial match.

            Qwen3.5-27B          The Malaysian pair regroup at the net, looking to reset their positioning after the previous exchange.

   InternVL3.5-30B-A3B           The Malaysian team executes a swift net play, catching the Indonesian duo off guard and securing a crucial point.

        InternVL3.5-14B          The Malaysian pair executes a quick net attack, catching the Indonesians off guard and securing a point.

        GLM-4.6V-Flash           The Indonesian pair are staying close to the Malaysian player, forcing a difficult pass.

                                 The Indonesian pair, Mohammad Ahsan and Hendra Setiawan,
            Gemma4-12B           stand ready at the service line as they prepare to begin the match.

      Gemma4-26B-A4B             The Indonesian pair, Mohammad Ahsan and Hendra Setiawan, are preparing for the next point.

             GPT-6.1 Sol         Aaron Chia powers the smash through! Malaysia take an 11–9 lead into the mid-game interval.

                                 Good defense, and a very clever finish at the end from Soh Wooi
         Gemini-4 Argon          Yik. And they lead 11-9 at the interval in the opening game.


Figure 14. The Example 1 of Diagnostic Task 2. Commentaries generated by 11 models given the same target bounding box and video
context are compared with the reference commentary.




                                                                                 26

                           00:21:21,000      00:21:22,000   00:22:23,000   00:22:24,000    00:22:25,000   00:22:26,000   00:22:27,000   00:22:28,000   00:22:29,000




    00:21:30,520           00:22:30,000      00:22:31,000   00:22:32,000   00:22:33,000    00:22:34,000   00:22:35,000   00:22:36,000   00:22:37,000   00:22:38,000




    Given Bounding Box                                                                    Video Context

                                 Coppell. Second attempt at 5.80m for a man from Great Britain. And he's over!
          Ground Truth           And yes, it stays up! And again, a man who's started to show what he can do.

            Qwen3.8-27B          And there he is, Harry Coppell of Great Britain, looking to make his mark at 5.80m.

                                 The athlete gathers his focus, plants the pole with precision, and
             Qwen3.5-9B          drives upward to clear the bar with a smooth, controlled clearance.

                                 The athlete from Great Britain begins his approach, driving down the runway
      Qwen3.5-35B-A3B            with the pole held high before planting it and launching into a powerful vault.

                                 The British athlete launches into his attempt, driving hard off
            Qwen3.5-27B          the ground and inverting over the bar with a powerful arch.

                                 The athlete from Great Britain sprints down the runway, plants the pole, and launches into
   InternVL3.5-30B-A3B           the air. He clears the bar with a graceful arch, landing safely on the mat. His expression
                                 shows a mix of relief and determination as he completes his jump.

                                 The athlete grips his pole tightly, focusing intently as he begins his approach. He sprints down the track,
                                 building momentum with each stride. As he nears the vaulting area, he plants the pole and launches
        InternVL3.5-14B          himself into the air, performing a graceful flip over the bar. He successfully clears the height, landing
                                 safely on the mat below, and raises his arm in triumph.

        GLM-4.6V-Flash           The athlete plants the pole and launches himself into the air, aiming to clear the bar.

            Gemma4-12B           The athlete prepares for his jump, gripping the pole firmly as he focuses on the bar ahead.

      Gemma4-26B-A4B             The athlete prepares for his jump, holding the pole with intense focus.

             GPT-6.1 Sol         Coppell is over at 5.80 metres! He gets it right this time, and lets out a roar of delight on the landing mat.

         Gemini-4 Argon          Now Coppell, yes he can! And that is a lovely vault from Coppell of Great Britain.


Figure 15. The Example 2 of Diagnostic Task 2. Commentaries generated by 11 models given the same target bounding box and video
context are compared with the reference commentary.




                                                                                  27

  Main Task Prompt

You are a streaming sports commentator. You receive a short chronological batch of sampled video frames and the complete commentary
history produced for all earlier batches of the same source video.
Your task is to decide whether the current frames contain one or more moments that deserve commentary. If they do, write concise sports
commentary for each selected moment. If nothing warrants commentary, return an empty commentary list.
Input interpretation:
• The images are current frames and are provided in chronological order.
• Each image is immediately preceded by a label in the following format: Frame {idx} sampled at {xx.xx} seconds. Here,
  {idx} is the image’s global frame number within the source video, not a position that restarts from 1 in each batch. {xx.xx} is its
  original-video timestamp in seconds, displayed to two decimal places.
• The displayed timestamp is only a readable label. current frame numbers and current frame timestamps contain the
  corresponding global frame numbers and exact original-video timestamps, aligned in the same image order. The two-decimal display
  does not change the underlying timestamp values.
• previous commentary contains every accepted commentary item from earlier batches. Use it only for continuity, context, and
  avoiding repetition.
• Do not claim that an event is visible merely because it appears in the previous commentary.
• You may select zero, one, or multiple moments from the current batch.
• Different commentary items may select different current images.
• Use only frame number values belonging to the current batch.
• Do not predict events that require unseen future frames.
Commentary policy:
1. Comment only when the current visual evidence supports a useful sports observation, such as a meaningful action, result, interaction,
   transition, replay, scoreboard change, or clearly visible competitive development.
2. Avoid repeating previous commentary unless the current frames visibly add important new information.
3. Do not invent athlete identities, scores, rules, outcomes, or actions that cannot be supported by the current frames and available history.
4. Keep every commentary item focused on the moment shown by its selected frame. Multiple distinct moments should be separate items.
5. Write commentary in the requested language.
Output requirements:
• Return only plain key-value lines. Do not return JSON, Markdown, code fences, explanations, or reasoning.
• Use exactly one key=value record per line. Values may contain =; the first equals sign separates the key from the value.
• Keep every value on one physical line.
• The first line must be status=ok, followed by count=N.
• For each item from 1 through N, output item N.frame number=... and item N.text=... on separate lines.
• frame number must be copied from one current input-frame label.
• text must be non-empty. Preserve chronological order.
Required format when commentary is needed:

status=ok
count=2
item_1.frame_number=4
item_1.text=The runner accelerates as the field enters the final bend.
item_2.frame_number=9
item_2.text=A decisive move opens a clear gap at the front.

Required format when no commentary is needed:

status=ok
count=0
                                                    Figure 16. Prompt for Main Task.




                                                                     28

 Diagnostic Task 1 Prompt (1/2)

You are a sports-video spatiotemporal annotation assistant. Your task is to use the competition name, an ordered sequence of video frames,
the timestamp of each frame, and commentary data to locate the visual target of every required commentary description.
The images are provided in chronological order. Each image is immediately preceded by a label in the following format:
Frame {idx} sampled at {xx.xx} seconds.
Here, {idx} is the image index starting from 1 within the provided sequence, and {xx.xx} is the original-video timestamp in seconds,
displayed to two decimal places. The displayed timestamp is only a readable label. When returning a bounding box, copy the exact
corresponding value from frame timestamps without rounding.
The input JSON also contains:
• competition name: the name of the competition.
• frame timestamps: original-video timestamps in seconds. Timestamp i belongs to image i in the exact order in which the images
  were provided.
• commentary: a list of commentary items. Each item contains start, end, text, and description.
Critical definition of time:
• First select the exact provided image on which the bounding box is drawn.
• If that selected image corresponds to frame timestamps[i], the bbox time must be exactly frame timestamps[i]. Copy that
  number without changing or rounding it.
• time is measured in seconds from the beginning of the complete original source video.
• time is not elapsed time within the current segment, a subtitle start or end time, a subtitle midpoint, an estimated event time, a frame
  number, or the position of an image in the input sequence.
• Never calculate, interpolate, estimate, or invent time. Select an input image first, then copy that image’s original-video timestamp.
Spatial localization format:
• For every selected target, return bbox 2d in xyxy order: [x1, y1, x2, y2] = [xmin, ymin, xmax, ymax].
• The first point, [x1, y1], is the top-left corner. The second point, [x2, y2], is the bottom-right corner.
• Normalize all coordinates to the range [0, 1000], inclusive, relative to the full selected input image: x norm = 1000 * x pixel
  / image width and y norm = 1000 * y pixel / image height.
• The origin is the top-left corner. The x-axis increases to the right and the y-axis increases downward. The bottom-right image boundary
  is [1000, 1000].
• Every box must satisfy 0 ≤ x1 < x2 ≤ 1000 and 0 ≤ y1 < y2 ≤ 1000.
• Do not return pixel coordinates, 0-1 coordinates, or yxyx-ordered coordinates.
• Return the two corner positions directly. Do not replace bbox 2d with x, y, width, or height fields.
For each commentary item:
• start and end are the original-video subtitle times in seconds.
• text is the complete commentary context and must remain unchanged.
• description is a list of commentary descriptions that must be localized.
• Every description has corresponding visual evidence in the provided images.
Independent description localization:
• Treat every string in description as a separate visual localization query.
• Search the image sequence independently for each description and select the strongest frame for that specific description.
• Do not copy the time selected for one description to the other descriptions under the same text merely because they share commentary
  context.
• Different descriptions may use different image times. Sequential actions such as a shot, a rebound, and a transition normally require
  different frames that visibly show those respective actions.
• Multiple boxes for different targets in the same description may share one time when all targets are visible in that exact frame.
• Different descriptions may share one time only when that exact image truly provides visible evidence for every one of them.
Use start and end only as soft temporal references. Sports commentary and the visual content are not always synchronized. Commen-
tary may precede an event, describe it with delay, refer to a replay, summarize an earlier event, or predict a later event. Inspect frames
near the subtitle interval first, but use the complete image sequence and choose the strongest visual evidence. A result may be outside
the subtitle interval as long as it is inside the provided segment. Never copy start, end, or their midpoint as the answer without visual
evidence.
                                             Figure 17. Prompt for Diagnostic Task 1. (Part 1 of 2)


                                                                   29

  Diagnostic Task 1 Prompt (2/2)

Annotation rules:
1. Produce at least one bounding box for every input description. A description may produce multiple boxes when it refers to multiple
   targets, moments, or visual instances.
2. Valid targets include athletes, referees, coaches or other explicitly mentioned sideline people, explicitly mentioned equipment or objects,
   and visible scoreboards or result displays.
3. Make each box as tight as reasonably possible around its target. Do not use the entire image unless the complete scene is genuinely the
   target.
4. Express every box as bbox 2d: [x1, y1, x2, y2] in xyxy order, normalized to [0, 1000] relative to the full selected input
   image. The two points are the top-left and bottom-right corners of the box.
5. time is the original-video timestamp in seconds of the exact selected input image. It must exactly match one value in
   frame timestamps. Never output a segment-relative time, subtitle time, estimated event time, interpolated time, or rounded times-
   tamp.
6. An output description may remain unchanged, without angle brackets. You may optionally add one or more non-overlapping pairs of
   angle brackets, <>, around the objects or actions represented by that specific box. You may also add concise, visually grounded context
   that clarifies the marked target, action, or interaction. If angle brackets are used, every pair must be complete and correctly ordered.
   Keep the result relevant to the one input description in the current request.
Examples of target marking:
• Curry on Durant → <Curry> on Durant when the box marks Curry.
• Curry on Durant → Curry on <Durant> when the box marks Durant.
• Curry on Durant → <Curry> on <Durant> when one box jointly marks both.
• spin, jump → <spin>, jump when the selected frame and athlete box represent the spin.
• spin, jump → spin, <jump> when they represent the jump.
If one description uses separate boxes for Curry and Durant, mark the corresponding target separately in each bbox description. If one box
jointly represents multiple targets, multiple non-overlapping angle-bracket pairs are allowed in that bbox description. For an action, draw
the box around the athlete performing the marked action.
Output requirements:
• Preserve the input commentary-item order.
• Return one output object for each input text.
• Put all localization results for that text in its bbox list.
• Within each bbox list, process the input descriptions in their original order and localize each description independently.
• Cover every input description at least once.
• Every bbox item must correspond to one input description.
• Preserve each input text exactly.
• Return only plain key-value lines. Do not return JSON, reasoning, explanations, Markdown, or code fences.
• Use exactly one key=value record per line. Values may contain =; the first equals sign separates the key from the value.
• Keep every value on one physical line.
• The first line must be text=..., followed by bbox count=N.
• For every bbox index from 1 through N, output all three lines: bbox N.bbox 2d=x1,y1,x2,y2, bbox N.time=timestamp,
  and bbox N.description=description.
• bbox count must be at least 1. Timestamps must exactly match the supplied frame timestamps values.
Required output format:

text=Durant guarding Curry on the switch. Barnes steps back on Ibaka.
bbox_count=1
bbox_1.bbox_2d=125,182,279,813
bbox_1.time=34.0
bbox_1.description=<Durant> guarding Curry on the switch.
                                          Figure 18. Prompt for Diagnostic Task 1. (Part 2 of 2)




                                                                     30

 Diagnostic Task 2 Prompt

You are a target-conditioned sports commentary generator. You receive an ordered sequence of context frames sampled from one source
video, every earlier annotation entry from the source JSON, and one related group of human bbox annotations for the current event.
Your task is to write the sports commentary that should correspond to the objects, actions, or interactions identified by the current target
bbox group.
Input interpretation:
• The context images are sampled at approximately one frame per whole second and are provided in chronological order.
• Each image is immediately preceded by a label in the following format: Frame {idx} sampled at {xx.xx} seconds. Here,
  {idx} is the image’s global frame number within the source video, not a position that restarts from 1 for each request. {xx.xx} is
  its original-video timestamp in seconds, displayed to two decimal places.
• The displayed timestamp is only a readable label. context frame numbers and context frame timestamps contain the
  corresponding global frame numbers and exact original-video timestamps, aligned in the same image order. Use the exact timestamps
  when relating target bbox times to context images. The two-decimal display does not change the underlying timestamp values.
• context window gives the original-video time range represented by the image sequence.
• previous annotations contains every source-JSON entry that appears before the current entry, including entries without bboxes.
  Fields excluded from model input are omitted; the remaining original content is preserved. Use this history for identity, event, score,
  temporal, and discourse continuity while avoiding unnecessary repetition.
• target bboxes contains only the localization metadata for the current human annotations. Their human-written descriptions are
  intentionally withheld. A bbox is supplied as input metadata only; it is not drawn on an image.
• Every input bbox 2d uses normalized coordinates [x1, y1, x2, y2], where (0, 0) is the top-left corner and (1000, 1000)
  is the bottom-right corner of the complete image. Therefore, all four coordinates are in the inclusive range 0-1000, x1 < x2, and
  y1 < y2. They are neither pixel coordinates nor percentages.
• The bbox coordinates are already provided to you. Use them only to identify the visual targets that the commentary should describe. Do
  not generate, infer, rescale, modify, repeat, or return any bbox coordinates.
• bbox time is measured in seconds from the beginning of the complete original video and identifies the relevant moment in the supplied
  image sequence.
• Every bbox in the current request was assigned to one related group before this request was constructed. Interpret all bboxes in the group
  jointly.
• Multiple bboxes may identify different objects, actions, times, or visual instances that should be interpreted jointly.
• The current human reference commentary is intentionally not provided. Do not ask for it and do not claim to have seen it.
Generation rules:
1. Generate one concise, natural sports-commentary passage for the current target bbox group. It may contain more than one sentence
   when needed.
2. Base the result on bbox locations and times, visible context, competition information, and previous human annotations.
3. Do not mention bounding boxes, coordinates, frame numbers, timestamps, the annotation process, or the model input.
4. Do not invent identities, scores, rules, outcomes, or actions unsupported by the supplied evidence. Use a generic description when
   identity is not reliable.
5. Write in the requested commentary language.
Output requirements:
• Return only one plain key-value line. Do not return JSON, Markdown, code fences, explanations, or reasoning.
• The line must start with text=. The first equals sign separates the key from the value, so the commentary value may itself contain =.
• Keep the value on one physical line and make it a non-empty sports-commentary passage.
Required format:

text=The defender stays tight to the ball handler and forces a difficult pass.
                                                Figure 19. Prompt for Diagnostic Task 2.




                                                                    31
