<!-- source: library/preprints/arXiv/2026/2026 - BasketEvent Understanding Who Did What and When in Basketball Videos - Zhang et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.21267 -->
<!-- authors: Yu Zhang, Jiayuan Rao, Haoning Wu, Weidi Xie -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# BasketEvent: Understanding Who Did What and When in Basketball Videos

      ZHANG ET AL.: BASKETEVENT                                                                                                        1



      BasketEvent: Understanding Who Did What
      and When in Basketball Videos
      Yu Zhang                                                                          School of Artificial Intelligence,
      zhangyu2021@sjtu.edu.cn                                                           Shanghai Jiao Tong University
      Jiayuan Rao                                                                       Shanghai, China
      jy_rao@sjtu.edu.cn
      Haoning Wu
      haoningwu3639@gmail.com
      Weidi Xie
      weidi@sjtu.edu.cn
arXiv:2607.21267v1 [cs.AI] 23 Jul 2026




                                                                                 Abstract
                                              Comprehensive basketball video understanding requires resolving not only what event
                                         occurs, but also who is responsible and when the key evidence appears. However, exist-
                                         ing methods typically treat spatial perception and semantic recognition as isolated tasks,
                                         failing to ground events to individual players or pinpoint their temporal boundaries within
                                         complex collective dynamics. To bridge this gap, we introduce BasketEvent, a player-
                                         centric basketball event understanding dataset curated from real NBA broadcasts. In
                                         BasketEvent, event labels are grounded to the responsible players, and a manually an-
                                         notated subset of 1,000 samples with precise event intervals is provided to evaluate tem-
                                         poral evidence localization. Based on this data, we propose PlayNet, a player-centric
                                         reasoning framework that maps basketball videos to player-level event predictions with
                                         temporal evidence. Concretely, PlayNet tracks key entities, associates player identities,
                                         and reasons about events by modeling player-player, player-ball, and global court inter-
                                         actions, while aggregating sparse temporal evidence via gated pooling. Extensive experi-
                                         ments demonstrate that PlayNet significantly outperforms representative video-level and
                                         crop-based baselines, proving the superiority of player-centric modeling for fine-grained
                                         sports video understanding. Our data, code, and models will be made publicly available.


      1                                  Introduction
      Sports videos provide a rich setting for studying fine-grained video understanding. They
      capture complex human motion, dense multi-agent interactions, object dynamics, spatial
      structure, and rapid decision-making within a shared competitive environment. Unlike many
      everyday action-recognition benchmarks, where a short clip can often be described by a
      single actor performing a coarse action, sports events emerge from the coordinated behavior
      of multiple players, the motion of the ball, the geometry of the playing field, and the temporal
      evolution of tactics and intent [7, 8, 11, 14, 16, 25, 32, 33, 34, 38, 50].
          Basketball is a particularly challenging instance of this problem. In a typical broad-
      cast clip, ten visually similar players move rapidly across the court, frequently occlude one
     © 2026. The copyright of this document resides with its authors.
     It may be distributed unchanged freely in print or electronic forms.

2                                                            ZHANG ET AL.: BASKETEVENT


                              PlayNet           Q1:Who?         Q2:What?        Q3:When?
                                     TimeS                    𝑀𝑖𝑠𝑠 𝑆ℎ𝑜𝑡     3.40 − 5.08𝑠
                                    former                     𝑅𝑒𝑏𝑜𝑢𝑛𝑑      4.04 − 5.72𝑠
                            SAM3
                                                              𝑀𝑎𝑑𝑒 𝑆ℎ𝑜𝑡     4.72 − 6.40𝑠
                                                                  𝑆𝑡𝑒𝑎𝑙     5.40 − 7.08𝑠
                                      ROI

                            Qwen      Agg
                                                  𝑀𝑖𝑡𝑐ℎ𝑒𝑙𝑙      𝑀𝑎𝑑𝑒 𝑆ℎ𝑜𝑡      4.72 − 6.40𝑠




                    1.36𝑠           3.04𝑠            4.72𝑠        6.04𝑠

                     𝐴𝑙𝑙𝑒𝑛 𝐴𝑠𝑠𝑖𝑠𝑡                𝑀𝑖𝑡𝑐ℎ𝑒𝑙𝑙 𝑀𝑎𝑑𝑒 𝑆ℎ𝑜𝑡


Figure 1: Overview of the proposed task and pipeline. Given an input basketball video,
our framework answers three player-centric questions: who performs the event, what event
occurs, and when the key evidence appears.

another, exchange possession within fractions of a second, and appear under fast camera mo-
tion and changing viewpoints. Moreover, the decisive evidence for an event is often subtle
and brief: a shot may be determined by the release and ball trajectory; a steal by a mo-
mentary hand-ball interaction; a foul by transient body contact; and a rebound by spatial
position and possession change. Thus, recognizing that an event occurs is only a partial so-
lution. A basketball understanding system must jointly answer three coupled questions: who
is responsible, what event occurs, and when the decisive evidence appears.
     Existing basketball video understanding remains fragmented. One line of work studies
spatial perception, including player detection, tracking, and identity association in broadcast
videos [10, 46]; another focuses on semantic recognition, such as group activity recogni-
tion, event classification, action localization, and identity-aware captioning [22, 48, 49].
Although these tasks provide important foundations, they are typically formulated indepen-
dently: perception-centric methods recover where players are, but not what role each player
plays in an event, while recognition-centric methods infer what happened, but often only at
the clip level. Consequently, existing benchmarks [44, 45] largely evaluate whether mod-
els can recognize basketball events, rather than whether they can explain them through the
responsible players and decisive moments.
     In this work, we introduce a player-centric formulation for basketball video understand-
ing: given a broadcast clip, the goal is to determine who did what and when. This formulation
shifts the unit of understanding from the video clip to the player-event instance, explicitly
grounding event labels to responsible players and localizing the temporal intervals in which
the decisive evidence occurs.
     To support this task, we construct BasketEvent, a player-centric basketball event under-
standing dataset curated from real NBA broadcasts. We leverage the NBA API [40] to collect
play-by-play records and retrieve the corresponding event-centered broadcast clips from the
Internet. We then design an automatic annotation pipeline that transforms video-level play
metadata into player-level event annotations by associating each event with its responsible
athlete. This yields videos annotated with player-grounded event labels, enabling models to
infer not only what happened but also who caused it. To evaluate temporal grounding, we
further manually annotate 1K player-level samples with precise event intervals.
     Building on the dataset, we propose PlayNet, a player-centric reasoning framework

ZHANG ET AL.: BASKETEVENT                                                                    3

for temporally grounded basketball event understanding. Given an input broadcast video,
PlayNet first obtains player and ball trajectories across frames and associates player tracks
with identities. It then extracts trajectory-guided visual tokens, incorporates global court
context, and models player-player as well as player-ball relations around each candidate ath-
lete. Finally, a gated evidence aggregation module pools sparse but discriminative temporal
cues to jointly predict player-level events and localize their supporting intervals.
    Extensive experiments show that player-centric reasoning provides a more faithful rep-
resentation of basketball gameplay than conventional video-level or crop-based event recog-
nition. By grounding events in both players and time, PlayNet enables more fine-grained,
interpretable, and temporally precise basketball video understanding.
    In summary, our contributions are: (i) we introduce a player-centric formulation for bas-
ketball video understanding that jointly addresses who is responsible, what event occurs, and
when the decisive evidence appears; (ii) we construct BasketEvent, a player-centric basket-
ball dataset from real NBA broadcasts, with event labels grounded to responsible players
and a manually annotated subset with 1K samples for temporal localization evaluation; (iii)
we propose PlayNet, a player-centric reasoning framework that combines trajectory-guided
visual representations, global court context, and multi-agent interaction modeling for tempo-
rally grounded player-level event prediction; (iv) we conduct extensive experiments showing
that player-centric modeling yields more detailed and interpretable basketball video under-
standing than conventional video-level or crop-based event recognition.


2    Related Work
Sports video datasets have evolved from coarse video-level recognition to fine-grained
spatio-temporal and semantic understanding. In soccer, SoccerNet and its extensions [11,
14, 31] lead the way in long-form event spotting, temporal localization, and commentary
generation. For individual sports, FineGym [37] and FineDiving [47] focus on procedure-
aware understanding with fine-grained temporal action structures. In basketball, existing
datasets [23, 46, 48, 49] primarily target group activity recognition, spatio-temporal ac-
tion localization, and identity-aware captioning. However, these benchmarks typically pro-
vide video-level labels but still lack fine-grained, player-level event annotations. Our work
bridges this gap by constructing a player-centric basketball benchmark that grounds complex
events to the responsible players, enabling fine-grained, player-level event understanding.
Sports video understanding has advanced significantly across diverse tasks such as event
spotting [6, 11, 13, 14], action quality assessment [29, 51], player tracking [9, 10, 36], tac-
tical analysis [35, 42], and commentary generation [27, 30, 31, 52]. However, most existing
methods primarily focus on identifying what event occurs and when it happens, while the
underlying player-centric structure of team sports remains underexplored. This limitation is
particularly acute in basketball, where understanding an event inherently requires identifying
the responsible player and reasoning about his interactions with teammates, opponents, and
the ball. To address this, our work focuses on player-centric basketball event understanding,
aiming to simultaneously recognize the event category, identify the responsible player, and
localize the supporting temporal evidence.
Player-centric interaction modeling has emerged as a crucial paradigm in multi-person
action understanding, showing that recognizing an actor’s behavior requires going beyond
isolated appearance cues. While early group activity recognition methods aggregate indi-

4                                                             ZHANG ET AL.: BASKETEVENT


                                                       Structured Info                   Event Videos
      NBA API
                                                    𝑮𝒂𝒎𝒆 𝒊𝒅   𝑬𝒗𝒆𝒏𝒕 𝑻𝒚𝒑𝒆


                                                     𝑪𝒍𝒐𝒄𝒌    𝑫𝒆𝒔𝒄𝒓𝒊𝒑𝒕𝒊𝒐𝒏


                                                    𝑷𝒍𝒂𝒚𝒆𝒓      𝑻𝒆𝒂𝒎


                                      2515   1973
            Event Types            2632              12774                  Dataset Sample
                                                                    Game:0022500003
                                2832                                Video:08d29700
       𝑴𝒊𝒔𝒔 𝑺𝒉𝒐𝒕    𝑴𝒂𝒅𝒆 𝑺𝒉𝒐𝒕
                                                                    Events:
                                                                    Missed Shot – Ball – [4.92, 7.0]
       𝑭𝒓𝒆𝒆 𝑻𝒉𝒓𝒐𝒘     𝑭𝒐𝒖𝒍      3725                                Rebound – Hukporti – [6.68-8.28]
       𝑻𝒖𝒓𝒏𝒐𝒗𝒆𝒓     𝑱𝒖𝒎𝒑 𝑩𝒂𝒍𝒍
                                 3789                               Game:0022500003
       𝑹𝒆𝒃𝒐𝒖𝒏𝒅        𝑺𝒕𝒆𝒂𝒍                                         Video:08d29700
         𝑩𝒍𝒐𝒄𝒌       𝑨𝒔𝒔𝒊𝒔𝒕                           11001         Events:
                                  3876                              Made Shot– Mobley – [3.6, 5.84]
                                     6546


Figure 2: Overview of BasketEvent. We collect event-centered basketball videos from
NBA play-by-play records, extract and normalize structured event data into 10 representative
classes, and construct player-grounded samples with event labels and temporal annotations.

vidual representations [1, 20] or learns relations among actors through relational represen-
tations or actor relation graphs [18, 19, 43], recent approaches incorporate broader scene
context and higher-order relations [26, 28, 39]. Furthermore, object-centric video mod-
els show that explicit object representations are critical for resolving human-object inter-
actions (HOI) [17, 21]. This is particularly relevant to basketball, where key events (e.g.,
assists, steals, and rebounds) are inherently defined by the coordinated dynamics between
the target player, surrounding players, and the ball. To leverage these insights, our method
constructs explicit player and ball tokens, progressively modeling global-player interaction,
player-ball interaction, and temporal evidence for player-centric event recognition.


3     Dataset
This section describes the construction of BasketEvent. Sec. 3.1 details how we collect
broadcast videos and transform official play-by-play records into player-grounded event an-
notations. Sec. 3.2 summarizes the resulting dataset statistics and compares BasketEvent
with existing benchmarks. Sec. 3.3 introduces a temporally annotated subset, built from
the test split, for evaluating evidence localization. Together, these components make Bas-
ketEvent a benchmark for fine-grained basketball video understanding in which events are
not only recognized, but also grounded to the responsible players.


3.1     Dataset Construction
As shown in Fig. 2, BasketEvent is constructed through a scalable annotation pipeline that
aligns official NBA play-by-play records with broadcast video and converts game logs into
player-level events. The pipeline consists of two stages: event-centered video collection and
player-grounded label construction.

ZHANG ET AL.: BASKETEVENT                                                                     5

Data collection. We collect official play-by-play records from real NBA games using the
NBA API [40]. Each record provides structured game metadata, including the game ID,
game clock, event type, textual description, and participating players. Using the game ID
and game clock as temporal anchors, we locate the corresponding broadcast footage and
crop it into an event-centered video clip. This process produces an initial set of video-event
pairs, where each clip is aligned with a specific play in the official game log.
Player-grounded event construction. The play-by-play data contain complementary sources
of supervision: structured event fields and natural-language descriptions. We first extract six
event categories directly from the structured fields: Missed Shot, Made Shot, Free Throw,
Foul, Turnover, and Rebound. These events are explicitly recorded by the official game log
and are associated with an event player, which provides a direct mapping from event type to
corresponding athlete.
    Structured fields alone, however, do not fully capture interaction-dependent basketball
events. For example, assists, blocks, steals, and jump balls are often expressed through
the textual description of a play rather than as the primary event type. We therefore parse
the descriptions with deterministic linguistic templates to recover four additional categories:
Assist, Block, Steal, and Jump Ball. For instance, the description “Jump Ball Holmgren
vs. Adams: Tip to Thompson” identifies a jump-ball event involving Holmgren and Adams;
we accordingly assign the Jump Ball label to both participating players. Similarly, assisted
shots, blocked attempts, and stolen possessions are parsed to identify the corresponding
assisting, blocking, or stealing player. After normalization, BasketEvent contains a set Y of
10 player-grounded event categories: Missed Shot, Made Shot, Free Throw, Foul, Turnover,
Rebound, Assist, Block, Steal, and Jump Ball, covering the major semantic units needed to
describe basketball plays, together with a Background class for players who are not involved
in any of the target events within the corresponding clip. As a result, all the event categories
are in Y + = Y ∪ {Background}.
    Finally, because basketball events are temporally coupled, multiple player-event anno-
tations may correspond to the same visual segment. A made field goal may co-occur with
an assist; a missed shot may be immediately followed by a rebound; and a turnover may be
paired with a steal. Rather than treating these as independent clips, we merge overlapping
segments and attach all valid player-event pairs to the unified video. The resulting sam-
ples are therefore multi-event and player-grounded, providing supervision that reflects the
compositional nature of real basketball plays.


3.2    Data Statistics
We summarize the scale, annotation structure, and data split of BasketEvent, and compare
it with representative basketball and sports video benchmarks to clarify its position among
existing resources.
Comparison with existing datasets. As shown in Tab. 1, BasketEvent contains 35k broad-
cast videos (90.6 hours), and provides 51k player-level event samples. Beyond scale, the
key distinction of BasketEvent lies in its supervision granularity. Most existing basketball
or sports video datasets focus on either video-level semantic labels or isolated perception an-
notations, such as player detection, tracking, or identity association. In contrast, BasketEvent
unifies event semantics with player grounding by providing player-level event labels together
with player and ball trajectories. This design supports a more demanding evaluation proto-
col: models must recognize what happened, associate the event with the responsible athlete,

6                                                             ZHANG ET AL.: BASKETEVENT
Table 1: Dataset comparison. We compare BasketEvent with representative datasets from
soccer, basketball, and gymnastics in terms of dataset scale and annotation granularity. Here,
#Videos denotes the number of video clips or video segments contained in each dataset,
while #Samples denotes the number of annotated instances provided by the dataset. De-
pending on the dataset, a sample may correspond to an event annotation, an action instance,
a caption, or a player-level label. In our player-centric basketball event recognition task, each
sample refers to one annotated event instance grounded to a target player. “–” indicates that
the statistic is not explicitly reported.

    Dataset                    Domain       #Videos    Duration     #Samples     Granularity
    SoccerNet [14]              Soccer        1k         764h          6k           Video
    SoccerNet-v2 [11]           Soccer        1k         764h         300k          Video
    SoccerNet-Caption [27]      Soccer       0.9k       715.9h        36k           Video
    MatchTime [31]              Soccer       0.9k       715.9h        36k           Video
    SoccerReplay-1988 [34]      Soccer       150k       3,323h        150k          Video
    MultiSportsS [23]           Soccer       0.8k       5.02h         12k           Player
    NBA [49]                  Basketball       9k           –          9k           Video
    MultiSportsB [23]         Basketball      0.8k       4.28h         9k           Player
    FineSports [48]           Basketball      10k        32.6h        16k           Player
    NBA-Identity [46]         Basketball       9k         8.9h         9k           Video
    BH-Commentary [52]        Basketball      4.3k       10.1h        4.3k          Video
    FineGym [37]             Gymnastics         –        708h         32k           Action
    MultiSportsA [23]        Gymnastics       0.8k       6.82h        8.7k          Player
    BasketEvent (Ours)       Basketball       35k        90.6h         51k         Player


and reason over player-player and player-ball interactions within the same play.
Data split. To avoid near-duplicate clips across splits and to evaluate generalization to un-
seen games, we partition BasketEvent at the game level rather than the clip level. The train-
ing split contains 189 games, 30,725 videos, and 45,683 player-level samples, while the test
split contains 37 games, 4,206 videos, and 5,980 player-level samples. In total, BasketEvent
spans 226 games, 34,931 videos, and 51,663 player-level samples.


3.3     Temporal Evaluation Subset
Player-grounded event labels specify who performs an event, but they do not by themselves
indicate when the visual evidence occurs. To evaluate this temporal grounding ability, we
construct a manually annotated temporal evaluation subset from the test split of BasketEvent.
This setting is important for basketball, where many events are defined by short-lived cues:
a shooting release, a hand-ball deflection, body contact, or the instant of possession change
may last only a few frames. However, existing basketball benchmarks rarely provide tempo-
ral boundaries for such fine-grained event evidence within broadcast clips.
    To ensure that temporal localization is evaluated under the same generalization setting
as event recognition, we sample all temporally annotated examples exclusively from unseen
test games. For each of the ten event categories, we randomly select 100 player-level sam-
ples from the test split and manually annotate the start and end timestamps of the target

ZHANG ET AL.: BASKETEVENT                                                                        7

event. This results in 1,000 temporally annotated player-level samples. The subset enables a
joint evaluation of whether a model can identify the responsible player, recognize the event
category, and localize the temporal interval containing the supporting visual evidence.


4     Method
Here, we start by presenting PlayNet, a player-centric framework for temporally grounded
basketball event understanding. Sec. 4.1 first formalizes the task and defines the player-
level output space. Sec. 4.2–Sec. 4.4 then describe the main components of PlayNet: player
and ball grounding, trajectory-guided visual representation, and interaction-aware evidence
aggregation. Finally, Sec. 4.5 presents the training objective, and inference procedure.

4.1    Problem Formulation
Given a broadcast basketball video, our goal is to infer structured what-who-when event
tuples: what event occurs, who is responsible for the event, and when the supporting visual
evidence appears. Formally, let V = {I1 , I2 , . . . , IT } denote an input video with T frames, we
formulate basketball event understanding as a player-centric structured prediction problem.
For each video V , the model predicts a set of event instances:

                             {ak }Kk=1 = Φ(V),      ak = (uk , yk , τk ) ,                     (1)

where uk denotes the responsible player identity, yk ∈ Y + denotes the event category, and
τk = [sk , ek ] specifies the temporal interval containing the decisive visual evidence corre-
sponding to yk . Unlike conventional video-level classification, this formulation permits mul-
tiple events in the same clip and requires each event to be grounded to a specific player.
    PlayNet solves this problem by converting the video of a play into a set of player trajec-
tories with grounded identity. In such play, each player would be classified with an event
category. The model first extracts trajectory-guided player and ball tokens through a video
backbone, then enriches each token with global court context and relational information from
other entities. Finally, a gated cross-clip aggregation module produces both a player-level
event prediction and a coarse temporal evidence score over clips.

4.2    Identity-grounded Entity Trajectories
Firstly, PlayNet convert anonymous visual entities in the video into structured and identity-
grounded trajectories, with each trajectory associated with an identity from real-game roster.
PlayNet uses players and the ball as the atomic entities for reasoning. We first track all
visible on-court players and the ball throughout the video. Let

                                  B = {Bi }Ni=1 ,   Bi = {bti }t=1
                                                               T


denote the set of N player trajectories, where bti is the bounding box of player i in frame t.
Similarly, the ball trajectory is denoted as :

                                          O = {ot }t=1
                                                   T
                                                       .

We obtain these trajectories with T × (N + 1) bounding boxes from the video using SAM3[4]
with textual prompts for “basketball player on the court” and “basketball”.

8                                                                                                            ZHANG ET AL.: BASKETEVENT


                                                            Global Feature Map      𝑲, 𝑽
                                                                                                   G-P Cross Attention       Gated Clip Weight
                                              Video                  𝑭𝒎
                                            Backbone                                  𝑸                                                                            12.4%

                                                              𝑀×𝑇 ×𝐷×𝐻×𝑊
                                                                                                   P-P Self Attention          8.8%
                                                                                                                                      9.5%
                                                                                                                                             8.8%
                                                                                                                                                     9.5%
                                                                                                                                                                                  𝜶𝒊
                                                                                                                                                            8.6%

      Video Input V                                                                                                                                                        5.8%
                                                                                                                                                                                  2.7%


                      SAM3                        𝑭𝒎                                                Temporal Pooling     …
                                                                                                                                                     5.8s   6.6s   7.3s    8.0s    8.7s
                                                                                                                               3.7s   4.4s   5.1s



      Trajectories                                              Local Tokens   𝒁𝒎                  C-C Self Attention
                                            ROI Align                   ···
                                                                 𝑁+1 ×𝑀×𝑇 ×𝐷                       Gated Clip Pooling                        Classifier
                                             Bbox
        𝑏𝑖𝑡 = (𝑥1 , 𝑦1 , 𝑥2 , 𝑦2 )         Embedding
                        𝑪𝒓𝒐𝒑
                                                                                                   ……                            ……
                                                   Player Recognition
                                                            Jersey Number: 27
                                                                                           𝑷𝒂𝒓𝒔𝒆
                                                                                                                         Background
                                                                                                                              Miss Shot
                                                                                                                                                1.3%
                                                                                                                                                     6.3%
                                                                                                                                                                          𝒍𝒊
                                     Qwen2.5-VL             Jersey Color: Black                                              Made Shot                                            85.8%
                                                            Player Name: Murray                                          Free Throw          0.6%
                                                                                                                                  Foul              1.0%
                                                                                                                              Turnover         0.7%

      𝐺𝑇 𝐷𝑒𝑠𝑐𝑟𝑖𝑝𝑡𝑖𝑜𝑛: “𝑀𝑢𝑟𝑟𝑎𝑦 4′ 𝐷𝑟𝑖𝑣𝑖𝑛𝑔 𝐹𝑖𝑛𝑔𝑒𝑟 𝑅𝑜𝑙𝑙 𝐿𝑎𝑦𝑢𝑝 (10 𝑃𝑇𝑆)”                               ……                            ……                     Player Logits




Figure 3: Architecture of the proposed PlayNet. PlayNet converts a basketball video
into identity-grounded player and ball trajectories, extracts trajectory-guided entity tokens
from dense backbone features, and models global context, player-player, and cross-clip in-
teractions. Gated clip pooling produces a player-level representation for event classification,
while the learned clip weights provide coarse temporal evidence for the predicted event.

    To associate each player trajectory with a roster identity, we uniformly sample frames
from the video, crop the corresponding player regions, and let Qwen2.5-VL[2] predicts jer-
sey color and number with the game roster as context. After that, each trajectory Bi is
assigned with an identity ui . Thus, each visual player token is linked to a real player identity.


4.3    Trajectory-guided Visual Encoding
To enable PlayNet to know what does every player do in a play, each player trajectory will
be further associated with an event label. Given the identity-grounded player trajectories and
the ball trajectory, we then extract visual tokens for each player and the ball as illustrated in
Fig. 3. We divide the input video into M temporal clips {Xm }M m=1 , each containing L sampled
frames. A TimeSformer backbone fθ encodes each clip into a spatio-temporal feature map:

                                                        Fm = fθ (Xm ),               Fm ∈ RL×H×W ×D ,                                                                                     (2)

where D is the feature dimension and H × W is the spatial resolution. For the l th frame in
the mth clip, we use ROIAlign[15] to extract the feature of ith entity, denoted as rm,i
                                                                                    l , from

the backbone feature map according to the corresponding player or ball boundng box:

                                                          l
                                                         rm,i = ROIAlign(Fml , blm,i ) ∈ RD .                                                                                             (3)

In order to better consider the spatial and semantic information, we add two embeddings to
the feature map of each entity: (i) As for entity with bounding box b ∈ {blm,i , blm,o }, geometric
embedding egeo = φbox (b) encodes its normalized box coordinates, center location, size,
aspect ratio, area, and temporal displacement. (ii) Type embedding etype ∈ {eplayer , eball }
is also considered to indicate the type of entity. Therefore, each entity feature could be

ZHANG ET AL.: BASKETEVENT                                                                         9

represented as follows for player and ball:
                                                          
                        zlm,i = rm,i
                                 l
                                     + φbox blm,i + eplayer ,           i ∈ [1, N]
                                                                                              (4)
                       zlm,o = rm,o
                                 l
                                     + φbox blm,o + eball .

resulting the frame-level entity tokens Zml as:

                             Zml = [zlm,1 , . . . , zlm,N , zlm,o ] ∈ R(N+1)×D .                (5)

4.4    Interaction-aware Evidence Aggregation
After trajectory-guided visual encoding, each clip is represented by dense visual features
and structured entity tokens. Specifically, we obtain a feature map F ∈ RM×L×H×W ×D and
entity tokens Z ∈ RM×L×(N+1)×D , including N player tokens and one ball token. We then
progressively aggregate these tokens into a final representation hi ∈ RD , i ∈ [1, N] for each
player, which is used for player-level event classification. Meanwhile, PlayNet also produces
clip-level evidence weights αm,i for temporal grounding. The above process is performed in
5 stages: (i) global-to-entity context attention, (ii) intra-frame entity interaction, (iii) within-
clip temporal pooling, (iv) cross-clip evidence aggregation, and (v) event classification.
Global-to-entity context attention. Since local ROI tokens may miss court layout and
surrounding play context, we allow each entity token to attend to the global feature map.
Given the dense feature maps F ∈ RM×L×H×W ×D , we flatten the spatial dimensions and
obtain scene tokens G ∈ RM×L×HW ×D . For each frame, the player and ball tokens attend to
the corresponding scene tokens:

                  Z̃ = CrossAttn(Q = Z, K = G,V = G) ∈ RM×L×(N+1)×D ,                           (6)

where the attention is applied independently for each clip and frame. This operation injects
court-level and scene-level information into the entity tokens.
Intra-frame entity interaction. After injecting global scene context, we further model
interactions among players and the ball within each frame. Given the context-enhanced
entity tokens Z̃, we apply self-attention over the N + 1 entity tokens in each frame:

                               Z̄ = SelfAttn(Z̃) ∈ RM×L×(N+1)×D ,                               (7)

where the attention is performed independently for each clip and frame along the entity di-
mension, allowing each player token to incorporate information from teammates, opponents,
and the ball. Here, the ball token participates in the interaction reasoning as an auxiliary en-
tity, while the player tokens remain the main event candidates for later classification.
Within-clip temporal pooling. Similar as before, the ball token is not directly classified as
an event instance. Only player tokens are pooled into player-level clip representations. For
the ith player, we aggregate its relation-enhanced frame tokens cm,i within a clip:

                             cm,i = TemporalPool({z̄lm,i }Ll=1 ) ∈ RD .                         (8)

Cross-clip evidence aggregation. Furthermore, we obtain clip-level player representations
C ∈ RM×N×D by aggregating features of segmented clips, where M is the number of clips

10                                                                ZHANG ET AL.: BASKETEVENT

and N is the number of tracked players. We then aggregate information across clips to
capture video-level temporal context. This allows each player representation to incorporate
evidence from different temporal segments before the final event prediction. We first apply
self-attention along the clip dimension:

                                 Ĉ = ClipAttn(C) ∈ RM×N×D .                                    (9)

Through these features, we compute a normalized weight αm,i over clips for each player,
indicating the temporal segment of evidence, denoted as:

                                              exp(ψ(ĉm,i ))
                                  αm,i =    M
                                                                   ,                           (10)
                                           ∑m′ =1 exp(ψ(ĉm′ ,i ))

where ψ(·) is a lightweight MLP. The learned weights αm,i serve two purposes: First, they
allow the classifier to focus on several clips instead of treating all clips equally. Second, they
provide coarse temporal grounding by indicating which clip contributes most to the predicted
event for each player. Finally, the video-level representation of the ith player is obtained by
gated clip pooling:
                                            M
                                     hi = ∑ αm,i p̂m,i ∈ RD .                                  (11)
                                           m=1

By stacking all player representations, we derive the player representation H = [h1 , . . . , hN ] ∈
RN×D with the information of other entities, frames and surrounding video clips.
Event classification. In each play, we classify the players into different event category from
Y + using the player representation H = [h1 , . . . , hN ]. The final representation hi of the ith
player is fed into a shared classifier Φcls :

                               li = Φcls (hi ),   πi = Softmax(li ),                           (12)

where πi is the predicted probability over ten event classes and background.


4.5    Training and Inference
During training, our goal is to optimize the player-level training loss Lplayer , which is a
weighted cross-entropy loss with label smoothing and bootstrapped targets:

                                           1 N
                             Lplayer = −     ∑ wyi ∑+ qi,c log πi,c ,                          (13)
                                           N i=1  c∈Y

where wyi is the class weight and the background class is down-weighted to reduce dom-
ination by non-event players. Let qsmooth
                                     i      be the label-smoothed target, sg(·) denote stop-
gradient, and β control the contribution of the hard label, the bootstrapped target is

                                 qi = β qsmooth
                                         i      + (1 − β )sg(πi ).                             (14)

At inference time, similarly, each player trajectory is classified as

                                        ŷi = arg max πi,c .                                   (15)
                                                  c∈Y +

ZHANG ET AL.: BASKETEVENT                                                                    11

For each player detected at beginning, the associated roster identity ui gives the ‘who’ pre-
diction, and ŷi gives the ‘what’ prediction. The temporal evidence is decoded from the
highest-weighted clip:
                             m̂i = arg max αm,i , τ̂i = [sm̂i , em̂i ]                   (16)
                                           m

where [sm , em ] is the temporal extent of clip m. The final output is:

                                  Â(V) = {(ui , ŷi , τ̂i |ŷi ̸= bg}.                    (17)


5     Experiments
This section presents the experimental evaluation of PlayNet on BasketEvent. We first
introduce the implementation details in Sec. 5.1, followed by the evaluation metrics in Sec-
tion 5.2. We then describe the compared methods in Sec. 5.3, and finally, we discuss the
quantitative results, ablation studies, and qualitative analysis from Sec. 5.4 to Sec. 5.6.


5.1    Implementation Details
In PlayNet, each input video is partitioned into M = 12 clips, with T = 8 frames sampled
per clip and resized to 224 × 224. We initialize our backbone using a TimeSformer [3]
model pretrained on Kinetics-400 [5]. After generating patch tokens (patch size of 16 × 16),
we discard the class token and reshape the remaining tokens into a 14 × 14 spatio-temporal
feature map. We then apply ROIAlign [15] with an output size of 1 × 1 on this feature map
to extract player and ball tokens. We train PlayNetfor 10 epochs using the AdamW [24]
optimizer with a learning rate of 5 × 10−5 , a batch size of 8, and a weight decay of 0.05.
For the training loss, we set the bootstrapping coefficient β to 0.8 and assign the background
class a weight of 0.1 in the weighted cross-entropy loss.


5.2    Evaluation Metrics
We evaluate basketball event understanding on the BasketEventtest set from two perspec-
tives: player-level event recognition and temporal evidence localization.
Player-level event recognition. Ground-truth labels for each test video are represented as a
set of player-event pairs. The model takes the video as input and outputs a list of predicted
player-event pairs, and a prediction is considered correct only when both the event category
and the responsible player match the ground truth. To assess retrieval performance, we report
Recall@1, Recall@3, and Recall@5 (Rec@1/3/5), which measure the fraction of ground-
truth pairs successfully retrieved within the top-K predictions. This evaluates the model’s
ability to identify active participants and their corresponding actions without being distracted
by background players. Additionally, we report the macro F1-score across event categories
to evaluate recognition quality under class imbalance.
Temporal evidence localization. As described in Sec. 3.3, we construct a temporal evalu-
ation subset of 1,000 player-level samples, with 100 samples for each event category. Each
sample is manually annotated with the start and end timestamps of the target event. During
inference, the model produces clip-level gate weights for each player-level prediction, and
we select the clip with the highest gate weight as the predicted temporal segment.

12                                                                      ZHANG ET AL.: BASKETEVENT

    For the i-th sample, [ŝi , êi ] and [si , ei ] denote the predicted and ground-truth event inter-
vals, respectively; where ŝi and êi are the predicted start and end timestamps, while si and
ei are the ground-truth ones. To measure temporal overlap, we employ a modified temporal
IoU (mIoU), defined as the intersection length divided by the shorter segment length:

                                               |[ŝi , êi ] ∩ [si , ei ]|
                                   mIoUi =
                                              min (êi − ŝi , ei − si )
    We further define Hit@θ to evaluate whether the model correctly localizes the temporal
evidence of an event. A sample is counted as a hit if and only if the event category is correctly
predicted and the temporal overlap exceeds a threshold θ :

                                       1 Nt
                           Hit@θ =        ∑ I(ŷi = yi ) · I(mIoUi > θ ),
                                       Nt i=1

where Nt = 1000 is the number of annotated samples, ŷi and yi denote the predicted and
ground-truth event labels, and θ is the overlap threshold. We report Hit@0.3 and Hit@0.5
to measure the localization accuracy of correctly recognized events.


5.3    Baselines
We compare PlayNet with three representative video classification backbones: R3D [41],
SlowFast [12], and TimeSformer [3]. To adapt these models to player-centric event under-
standing, we construct crop-based baselines using the same automatically generated player
and ball tracks. Specifically, for each player, we crop the corresponding player regions
across original frames to form a player-centric video sequence, which is resized and fed into
the backbone for event category prediction. The prediction scores of all players are then
used to form ranked player-event pairs, which are evaluated with the same recognition met-
rics as PlayNet . For R3D [41] and TimeSformer [3], we sample 64 frames at 4 FPS from
each player-centric sequence, applying padding or truncation where necessary to maintain a
uniform length. For SlowFast [12], we sample 32 frames at 3 FPS to match its input spec-
ifications. All compared methods are trained with the same player-level event labels. Note
that since these crop-based baselines do not produce clip-level temporal evidence, we only
report temporal localization metrics for our PlayNet.


5.4    Quantitative Results
We present quantitative comparisons on BasketEvent in Tab. 2. Among the crop-based base-
lines, SlowFast [12] achieves the highest F1-score and Rec@1, whereas TimeSformer [3]
excels on Rec@3 and Rec@5. While these results indicate that isolated crops provide useful
local cues, their performance remains constrained when events inherently depend on global
court context, player-player relations, and player-ball interactions. In contrast, PlayNet con-
sistently outperforms all baselines across all recognition metrics, boosting F1-score from
0.46 to 0.68 and Rec@1 from 0.45 to 0.70 over the strongest competitor. These gains under-
score the necessity of modeling the global play structure to accurately identify both the re-
sponsible player and the corresponding event. Furthermore, PlayNet achieves 0.42 Hit@0.3
and 0.38 Hit@0.5 on the temporal subset, demonstrating that its clip-level gates successfully
capture meaningful, coarse-grained temporal evidence for event localization.

ZHANG ET AL.: BASKETEVENT                                                                          13
Table 2: Quantitative results on the test set of our BasketEvent. Rec@1/3/5 and F1-score
are macro-averaged over event categories. Hit@0.3/0.5 evaluate coarse temporal evidence
localization. The best results are marked in red, and the second-best results are underlined.

  Method             F1-score      Rec@1          Rec@3      Rec@5     Hit@0.3           Hit@0.5
  R3D                   0.412         0.386       0.717      0.870           –              –
  SlowFast              0.456         0.445       0.746      0.901           –              –
  TimeSformer           0.329         0.322       0.791      0.918           –              –
  PlayNet               0.682         0.701       0.890      0.954      0.424             0.380

Table 3: Ablation study of different components in PlayNet. Rec denotes recall. The
best results are marked in red, and the second-best results are underlined.

 Method        Global    P-P    Clip SA   Ball    F1-score   Rec@1   Rec@3       Rec@5    Hit@0.3
 ROI+Gate        –        –       –           –    0.520     0.522   0.812       0.932     0.474
 w/o Global      –        ✓       ✓           ✓    0.662     0.673   0.875       0.952     0.451
 w/o P-P         ✓        –       ✓           ✓    0.560     0.565   0.824       0.941     0.363
 w/o Clip SA     ✓        ✓       –           ✓    0.601     0.620   0.860       0.951     0.588
 w/o Ball        ✓        ✓       ✓           –    0.558     0.571   0.831       0.939     0.323
 PlayNet         ✓        ✓       ✓           ✓    0.682     0.701   0.890       0.954     0.424



5.5   Ablation Studies
We conduct ablation studies from two perspectives to analyze PlayNet. First, we perform
component-wise ablations to evaluate the individual contributions of global context, player-
player interactions, cross-clip self-attention, and ball dynamics. Second, we investigate the
impact of temporal resolution and coverage by varying the sampling configuration, specifi-
cally the frame rate and the number of temporal clips.
Component ablation. As shown in Tab. 3, our full model achieves the best recognition per-
formance, yielding 0.68 F1-score, 0.70 Rec@1, 0.89 Rec@3, and 0.95 Rec@5. Compared
to the baseline (ROI+Gate), which directly aggregates ROI features without interaction rea-
soning, PlayNet improves F1-score from 0.52 to 0.68 and Rec@1 from 0.52 to 0.70. This
indicates that player-centric event understanding requires structured reasoning over the entire
play rather than relying solely on local player appearance. Furthermore, removing player-
player interactions or ball dynamics leads to significant performance drops, confirming that
basketball events are inherently defined by synergistic interactions among players and the
ball. Excluding global context also degrades performance, suggesting that court-level scene
context provides complementary cues. Interestingly, for temporal localization, the trend
slightly diverges from recognition: the “w/o Clip SA” variant obtains the highest Hit@0.3,
whereas the full model dominates recognition metrics. This discrepancy suggests that event
classification and temporal evidence localization represent related but distinct objectives.
Sampling ablation. As presented in Tab. 4, we investigate the impact of sampling frame
rate (FPS) and the number of clips M. With M = 12 fixed, FPS=4 yields the best overall
recognition performance (0.68 F1-score and 0.70 Rec@1). Lower frame rates suffer from
insufficient motion details, whereas a higher rate (FPS=8) offers marginal gains on high-

14                                                         ZHANG ET AL.: BASKETEVENT
Table 4: Hyperparameter ablation of PlayNet. “Frames” denotes the number of sampled
frames per clip. The best results are marked in red, and the second-best are underlined.

    Setting   FPS    M    Frames     F1-score    Rec@1      Rec@3     Rec@5      Hit@0.3
                    FPS Ablation: fixing M = 12 and clip duration as 2s
    FPS=1      1     12       2       0.611       0.653      0.870     0.944       0.537
    FPS=2      2     12       4       0.543       0.554      0.813     0.923       0.289
    FPS=4      4     12       8       0.682       0.701      0.890     0.954       0.424
    FPS=8      8     12      16       0.642       0.657      0.887     0.958       0.394
               Clip Number Ablation: fixing FPS=4 and clip duration as 2s
    M=4        4      4      8        0.513       0.517      0.760     0.895       0.222
    M=8        4      8      8        0.577       0.605      0.836     0.928       0.384
    M = 12     4     12      8        0.682       0.701      0.890     0.954       0.424
    M = 16     4     16      8        0.637       0.654      0.882     0.951       0.421

recall metrics at the cost of a slightly lower F1-score. This suggests that FPS=4 optimally
balances temporal resolution and frame redundancy. On the other hand, when fixing FPS=4,
increasing M from 4 to 12 consistently boosts performance, demonstrating that a broader
temporal span helps the model capture sparse event evidence. However, further increasing
M to 16 leads to a little lower performance across all metrics compared with M = 12. This
suggests that after the full video has been covered, additional clips mainly introduce redun-
dant or highly overlapping temporal context, which may distract top-ranked player-event
predictions. Consequently, FPS = 4 and M = 12 strike the best trade-off between recognition
accuracy and temporal localization.


5.6     Qualitative Results
Fig. 4 shows qualitative examples of PlayNet on BasketEvent. Each example contains sam-
pled video frames and the corresponding player-grounded event predictions. The results
demonstrate that PlayNet can identify the responsible player, recognize the event category,
and provide coarse temporal evidence through gated clip weights. In the first two examples,
PlayNet correctly predicts both single-event and multi-event cases, including the responsi-
ble players, event categories, and approximate temporal segments. The last two examples
illustrate failure cases, where the model may confuse the responsible player or localize the
event to an incorrect temporal segment. These cases suggest that player-centric basketball
understanding remains challenging when multiple players are spatially close or when the
discriminative event evidence is temporally brief.


6      Conclusion
In this paper, we focus on player-centric basketball event understanding, a challenging task
that moves beyond conventional video-level classification to resolve “who did what and
when”. To support this task, we introduce BasketEvent, a player-centric basketball event

ZHANG ET AL.: BASKETEVENT                                                                                  15

                                                                        𝑊ℎ𝑜       𝑊ℎ𝑎𝑡        𝑊ℎ𝑒𝑛

                                                                 GT:    Murray    Made Shot   6.60-8.24s

                                                             PlayNet:   Murray    Made Shot   6.44-9.12s

                                                                        𝑊ℎ𝑜       𝑊ℎ𝑎𝑡        𝑊ℎ𝑒𝑛
                                                                 GT:    Towns     Made Shot   6.56-8.40s
                                                                        Brunson   Assist      4.44-5.32s
                                                             PlayNet:   Towns     Made Shot   5.68-7.46s
                                                                        Brunson   Assist      3.80-5.48s

                                                                        𝑊ℎ𝑜       𝑊ℎ𝑎𝑡        𝑊ℎ𝑒𝑛
                                                                 GT:    Brunson   Assist      0.88-1.88s
                                                                        Anunoby   Made Shot   3.38-5.48s
                                                             PlayNet:   Tyson     Made Shot   3.00-4.68s
                                                                        Anunoby   Made Shot   6.56-8.24s
                                                                        𝑊ℎ𝑜       𝑊ℎ𝑎𝑡        𝑊ℎ𝑒𝑛
                                                                 GT:    Tyson     Foul        4.56-6.80s
                                                             PlayNet:   Tyson     Foul        0.00-1.68s
                                                                        Brunson   Foul        0.00-1.68s




Figure 4: Qualitative results of PlayNet. Each example shows sampled video frames
and the corresponding player-grounded event predictions in terms of who, what, and when.
Ground-truth annotations are shown in black. For PlayNet predictions, correct predictions
are highlighted in green, while incorrect predictions are highlighted in red.

understanding dataset that grounds event labels to responsible players and provides a manu-
ally annotated subset for evaluating temporal evidence localization. Based on this data, we
propose PlayNet, a player-centric reasoning framework that tracks players and the ball, asso-
ciates visual trajectories with player identities, and predicts player-level events by modeling
global court context, player-player interactions, player-ball relations, and sparse temporal
evidence across clips. Our experiments demonstrate that PlayNetsignificantly outperforms
representative video-level and crop-based baselines; furthermore, temporal evaluations con-
firm that our clip-level gates successfully capture meaningful, coarse-grained evidence for
event localization. Overall, our task formulation, benchmark, and framework lay a solid
foundation for structured, fine-grained basketball video understanding.


References
 [1] Timur Bagautdinov, Alexandre Alahi, François Fleuret, Pascal Fua, and Silvio
     Savarese. Social scene understanding: End-to-end multi-person action localization and
     collective activity recognition. In Proceedings of the IEEE Conference on Computer
     Vision and Pattern Recognition, 2017.

 [2] Shuai Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, Sibo Song, Kai Dang,
     Peng Wang, Shijie Wang, Jun Tang, Humen Zhong, Yuanzhi Zhu, Mingkun Yang,
     Zhaohai Li, Jianqiang Wan, Pengfei Wang, Wei Ding, Zheren Fu, Yiheng Xu, Jiabo
     Ye, Xi Zhang, Tianbao Xie, Zesen Cheng, Hang Zhang, Zhibo Yang, Haiyang Xu, and
     Junyang Lin. Qwen2.5-vl technical report. arXiv preprint arXiv:2502.13923, 2025.

 [3] Gedas Bertasius, Heng Wang, and Lorenzo Torresani. Is space-time attention all you
     need for video understanding? In Proceedings of the International Conference on
     Machine Learning, 2021.

16                                                          ZHANG ET AL.: BASKETEVENT

 [4] Nicolas Carion, Laura Gustafson, Yuan-Ting Hu, Shoubhik Debnath, Ronghang Hu,
     Didac Suris, Chaitanya Ryali, Kalyan Vasudev Alwala, Haitham Khedr, Andrew
     Huang, et al. Sam 3: Segment anything with concepts. In Proceedings of the In-
     ternational Conference on Learning Representations, 2026.

 [5] Joao Carreira and Andrew Zisserman. Quo vadis, action recognition? a new model and
     the kinetics dataset. In Proceedings of the IEEE Conference on Computer Vision and
     Pattern Recognition, 2017.

 [6] Anthony Cioppa, Adrien Deliege, Silvio Giancola, Bernard Ghanem, Marc Van
     Droogenbroeck, Rikke Gade, and Thomas B Moeslund. A context-aware loss func-
     tion for action spotting in soccer videos. In Proceedings of the IEEE Conference on
     Computer Vision and Pattern Recognition, 2020.

 [7] Anthony Cioppa, Adrien Deliege, Floriane Magera, Silvio Giancola, Olivier Barnich,
     Bernard Ghanem, and Marc Van Droogenbroeck. Camera calibration and player lo-
     calization in soccernet-v2 and investigation of their representations for action spotting.
     In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition
     Workshops, 2021.

 [8] Anthony Cioppa, Adrien Deliege, Silvio Giancola, Bernard Ghanem, and Marc
     Van Droogenbroeck. Scaling up soccernet with multi-view spatial localization and
     re-identification. Scientific Data, 2022.

 [9] Anthony Cioppa, Silvio Giancola, Adrien Deliege, Le Kang, Xin Zhou, Zhiyu Cheng,
     Bernard Ghanem, and Marc Van Droogenbroeck. Soccernet-tracking: Multiple object
     tracking dataset and benchmark in soccer videos. In Proceedings of the IEEE Confer-
     ence on Computer Vision and Pattern Recognition, 2022.

[10] Yutao Cui, Chenkai Zeng, Xiaoyu Zhao, Yichun Yang, Gangshan Wu, and Limin Wang.
     Sportsmot: A large multi-object tracking dataset in multiple sports scenes. In Proceed-
     ings of the International Conference on Computer Vision, 2023.

[11] Adrien Deliege, Anthony Cioppa, Silvio Giancola, Meisam J Seikavandi, Jacob V
     Dueholm, Kamal Nasrollahi, Bernard Ghanem, Thomas B Moeslund, and Marc
     Van Droogenbroeck. Soccernet-v2: A dataset and benchmarks for holistic understand-
     ing of broadcast soccer videos. In Proceedings of the IEEE Conference on Computer
     Vision and Pattern Recognition Workshops, 2021.

[12] Christoph Feichtenhofer, Haoqi Fan, Jitendra Malik, and Kaiming He. Slowfast net-
     works for video recognition. In Proceedings of the International Conference on Com-
     puter Vision, 2019.

[13] Silvio Giancola and Bernard Ghanem. Temporally-aware feature pooling for action
     spotting in soccer broadcasts. In Proceedings of the IEEE Conference on Computer
     Vision and Pattern Recognition, 2021.

[14] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and Bernard Ghanem. Soccernet:
     A scalable dataset for action spotting in soccer videos. In Proceedings of the IEEE
     Conference on Computer Vision and Pattern Recognition Workshops, 2018.

ZHANG ET AL.: BASKETEVENT                                                                 17

[15] Kaiming He, Georgia Gkioxari, Piotr Dollár, and Ross Girshick. Mask r-cnn. In Pro-
     ceedings of the International Conference on Computer Vision, 2017.
[16] Jan Held, Anthony Cioppa, Silvio Giancola, Abdullah Hamdi, Bernard Ghanem, and
     Marc Van Droogenbroeck. Vars: Video assistant referee system for automated soc-
     cer decision making from multiple views. In Proceedings of the IEEE Conference on
     Computer Vision and Pattern Recognition Workshops, 2023.
[17] Roei Herzig, Elad Ben-Avraham, Karttikeya Mangalam, Amir Bar, Gal Chechik, Anna
     Rohrbach, Trevor Darrell, and Amir Globerson. Object-region video transformers. In
     Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition,
     2022.
[18] Guyue Hu, Bo Cui, Yuan He, and Shan Yu. Progressive relation learning for group
     activity recognition. In Proceedings of the IEEE Conference on Computer Vision and
     Pattern Recognition, 2020.

[19] Mostafa S Ibrahim and Greg Mori. Hierarchical relational networks for group activity
     recognition and retrieval. In Proceedings of the European Conference on Computer
     Vision, 2018.
[20] Mostafa S Ibrahim, Srikanth Muralidharan, Zhiwei Deng, Arash Vahdat, and Greg
     Mori. A hierarchical deep temporal model for group activity recognition. In Pro-
     ceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2016.
[21] Xunsong Li, Pengzhan Sun, Yangcen Liu, Lixin Duan, and Wen Li. Simultaneous
     detection and interaction reasoning for object-centric action recognition. IEEE Trans-
     actions on Multimedia, 2025.

[22] Yixuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gangshan Wu, and Limin Wang.
     Multisports: A multi-person video dataset of spatio-temporally localized sports actions.
     In Proceedings of the International Conference on Computer Vision, 2021.
[23] Yixuan Li, Lei Chen, Runyu He, Zhenzhi Wang, Gangshan Wu, and Limin Wang.
     Multisports: A multi-person video dataset of spatio-temporally localized sports actions.
     In Proceedings of the International Conference on Computer Vision, 2021.
[24] Ilya Loshchilov and Frank Hutter. Decoupled weight decay regularization. Proceedings
     of the International Conference on Learning Representations, 2017.
[25] Floriane Magera, Thomas Hoyoux, Olivier Barnich, and Marc Van Droogenbroeck. A
     universal protocol to benchmark camera calibration for sports. In Proceedings of the
     IEEE Conference on Computer Vision and Pattern Recognition Workshops, 2024.
[26] Vittorio Mazzia, Simone Angarano, Francesco Salvetti, Federico Angelini, and Mar-
     cello Chiaberge. Action transformer: A self-attention model for short-time pose-based
     human action recognition. Pattern Recognition, 2022.

[27] Hassan Mkhallati, Anthony Cioppa, Silvio Giancola, Bernard Ghanem, and Marc
     Van Droogenbroeck. Soccernet-caption: Dense video captioning for soccer broad-
     casts commentaries. In Proceedings of the IEEE Conference on Computer Vision and
     Pattern Recognition, 2023.

18                                                         ZHANG ET AL.: BASKETEVENT

[28] Junting Pan, Siyu Chen, Mike Zheng Shou, Yu Liu, Jing Shao, and Hongsheng Li.
     Actor-context-actor relation network for spatio-temporal action localization. In Pro-
     ceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2021.

[29] Paritosh Parmar and Brendan Tran Morris. What and how well you performed? a
     multitask learning approach to action quality assessment. In Proceedings of the IEEE
     Conference on Computer Vision and Pattern Recognition, 2019.

[30] Ji Qi, Jifan Yu, Teng Tu, Kunyu Gao, Yifan Xu, Xinyu Guan, Xiaozhi Wang, Bin Xu,
     Lei Hou, Juanzi Li, et al. Goal: A challenging knowledge-grounded video captioning
     benchmark for real-time soccer commentary generation. In Proceedings of the ACM
     International Conference on Information and Knowledge Management, 2023.

[31] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and Weidi Xie. Matchtime:
     Towards automatic soccer game commentary generation. In Proceedings of the Con-
     ference on Empirical Methods in Natural Language Processing, 2024.

[32] Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang, and Weidi Xie. Matchtime:
     Towards automatic soccer game commentary generation. In Proceedings of the Con-
     ference on Empirical Methods in Natural Language Processing, 2024.

[33] Jiayuan Rao, Zifeng Li, Haoning Wu, Ya Zhang, Yanfeng Wang, and Weidi Xie. Multi-
     agent system for comprehensive soccer understanding. In ACM Multimedia, 2025.

[34] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng Wang, and Weidi Xie. To-
     wards universal soccer video understanding. In Proceedings of the IEEE Conference
     on Computer Vision and Pattern Recognition, 2025.

[35] Jiayuan Rao, Tianlin Gui, Haoning Wu, Yanfeng Wang, and Weidi Xie. Gentac: Gen-
     erative modeling and forecasting of soccer tactics. arXiv preprint arXiv:2604.11786,
     2026.

[36] Atom Scott, Ikuma Uchida, Ning Ding, Rikuhei Umemoto, Rory Bunker, Ren
     Kobayashi, Takeshi Koyama, Masaki Onishi, Yoshinari Kameda, and Keisuke Fujii.
     Teamtrack: A dataset for multi-sport multi-object tracking in full-pitch videos. In Pro-
     ceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2024.

[37] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. Finegym: A hierarchical video dataset
     for fine-grained action understanding. In Proceedings of the IEEE Conference on Com-
     puter Vision and Pattern Recognition, 2020.

[38] Vladimir Somers, Victor Joos, Anthony Cioppa, Silvio Giancola, Seyed Abolfazl
     Ghasemzadeh, Floriane Magera, Baptiste Standaert, Amir M Mansourian, Xin Zhou,
     Shohreh Kasaei, et al. Soccernet game state reconstruction: End-to-end athlete tracking
     and identification on a minimap. In Proceedings of the IEEE Conference on Computer
     Vision and Pattern Recognition Workshops, 2024.

[39] Chen Sun, Abhinav Shrivastava, Carl Vondrick, Kevin Murphy, Rahul Sukthankar, and
     Cordelia Schmid. Actor-centric relation network. In Proceedings of the European
     Conference on Computer Vision, 2018.

ZHANG ET AL.: BASKETEVENT                                                                  19

[40] Swar. nba_api: An API Client Package to Access the APIs of NBA.com. https:
     //github.com/swar/nba_api, 2026. Accessed: 2026-05-29.
[41] Du Tran, Lubomir Bourdev, Rob Fergus, Lorenzo Torresani, and Manohar Paluri.
     Learning spatiotemporal features with 3d convolutional networks. In Proceedings of
     the International Conference on Computer Vision, 2015.
[42] Zhe Wang, Petar Veličković, Daniel Hennes, Nenad Tomašev, Laurel Prince, Michael
     Kaisers, Yoram Bachrach, Romuald Elie, Li Kevin Wenliang, Federico Piccinini, et al.
     Tacticai: an ai assistant for football tactics. Nature Communications, 2024.

[43] Jianchao Wu, Limin Wang, Li Wang, Jie Guo, and Gangshan Wu. Learning actor
     relation graphs for group activity recognition. In Proceedings of the IEEE Conference
     on Computer Vision and Pattern Recognition, 2019.
[44] Zeyu Xi, Ge Shi, Xuefen Li, Junchi Yan, Zun Li, Lifang Wu, Zilin Liu, and Liang
     Wang. A simple yet effective knowledge guided method for entity-aware video cap-
     tioning on a basketball benchmark. Neurocomputing, 2025.
[45] Zeyu Xi, Ge Shi, Haoying Sun, Bowen Zhang, Shuyi Li, and Lifang Wu. Eika: Explicit
     & implicit knowledge-augmented network for entity-aware sports video captioning.
     Expert Systems with Applications, 2025.

[46] Zeyu Xi, Haoying Sun, Yaofei Wu, Junchi Yan, Haoran Zhang, Lifang Wu, Liang
     Wang, and Changwen Chen. Player-centric multimodal prompt generation for large
     language model based identity-aware basketball video captioning. In Proceedings of
     the International Conference on Computer Vision, 2025.
[47] Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen, Jie Zhou, and Jiwen Lu. Fine-
     diving: A fine-grained dataset for procedure-aware action quality assessment. In Pro-
     ceedings of the IEEE Conference on Computer Vision and Pattern Recognition, 2022.
[48] Jinglin Xu, Guohao Zhao, Sibo Yin, Wenhao Zhou, and Yuxin Peng. Finesports: A
     multi-person hierarchical sports video dataset for fine-grained action understanding.
     In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition,
     2024.

[49] Rui Yan, Lingxi Xie, Jinhui Tang, Xiangbo Shu, and Qi Tian. Social adaptive mod-
     ule for weakly-supervised group activity recognition. In Proceedings of the European
     Conference on Computer Vision, 2020.
[50] Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie. Soccermaster: A vision foun-
     dation model for soccer understanding. In Proceedings of the IEEE Conference on
     Computer Vision and Pattern Recognition, 2026.
[51] Xumin Yu, Yongming Rao, Wenliang Zhao, Jiwen Lu, and Jie Zhou. Group-aware
     contrastive regression for action quality assessment. In Proceedings of the International
     Conference on Computer Vision, 2021.

[52] Benhui Zhang, Junyu Gao, and Yuan Yuan. A descriptive basketball highlight dataset
     for automatic commentary generation. In ACM Multimedia, 2024.
