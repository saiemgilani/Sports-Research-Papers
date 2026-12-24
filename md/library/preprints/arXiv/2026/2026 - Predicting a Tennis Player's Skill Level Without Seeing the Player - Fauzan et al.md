<!-- source: library/preprints/arXiv/2026/2026 - Predicting a Tennis Player's Skill Level Without Seeing the Player - Fauzan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.38414 -->
<!-- authors: Mochamad Rizal Fauzan, Purit Hongjirakul, Doan Pham Thao Nhu, Yu-Ching Kuo, Jeslin Konthoujam -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-24; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Predicting a Tennis Player's Skill Level Without Seeing the Player

                                         FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                              1




                                                          Predicting a Tennis Player’s Skill Level
                                                                 Without Seeing the Player
                                                    Mochamad Rizal Fauzan                              Purit Hongjirakul                            Doan Pham Thao Nhu
                                                 National Taipei University of Technology      National Taipei University of Technology      National Taipei University of Technology
                                                             Taipei, Taiwan                                 Taipei, Taiwan                                Taipei, Taiwan
                                                        t114998415@ntut.edu.tw                         t114998411@ntut.edu.tw                        t114998401@ntut.edu.tw


                                                                                  Yu-Ching Kuo                                Jeslin Konthoujam
                                                                        National Taipei University of Technology      National Taipei University of Technology
arXiv:2612.38414v1 [cs.CV] 23 Dec 2026




                                                                                     Taipei, Taiwan                                Taipei, Taiwan
                                                                                tracy881209@gmail.com                         t114998405@ntut.edu.tw




                                            Abstract—THETIS is a public tennis dataset with 31 amateurs             the groups, tested on players it has not seen, and its accuracy
                                         and 24 experienced players, and its two groups invite experiments          is read as the accuracy of skill recognition.
                                         on recognising skill from video. We audit this use with five-fold             The difficulty is that a group label describes a person, not a
                                         cross-validation on unseen players. A logistic regression that sees
                                         only two narrow strips at the left and right edges of one frame,           performance. Everything that differs between the two groups
                                         downscaled to 64 by 48 pixels, predicts the group with 89.9%               can stand in for it: how people hold their body, how long they
                                         accuracy (majority class 56.4%) and gets 50 of the 55 players              take, which clothes they wear, and where and when they were
                                         right. A graph convolutional network on the player’s skeleton              recorded. Trained models are known to exploit such regularities
                                         reaches 79.7%, and the best of nine skeleton models 84.4%. The             when they are easier to learn than the intended concept [7],
                                         strips still give 92.8% when fitted and tested on the clips in which
                                         no detected person reaches them, and 86.9% within the main                 among them the background of an image [8], [9] and the scene
                                         recording hall. They give 19.8% on six stroke classes, below the           in which an action takes place [10], [11]. Splitting by subject,
                                         majority level of 25.0%. The group label is therefore entangled            the usual safeguard against leakage [12], [13], does not help
                                         with the recording conditions, and accuracy on it does not show            here: a property shared by all experienced players is as present
                                         that a model judges skill. On stroke recognition the graph network         in the held-out ones as in those used for training.
                                         reaches 79.4% and falls to 55.7% on a single frame, while a graph-
                                         free temporal network of similar size reaches 85.9%. Occlusion
                                                                                                                       We began with a skeleton-based pipeline that classified the
                                         shows that the arms in the middle of the swing carry the decision.         THETIS group of unseen players with about 80% accuracy.
                                         Finally, we report 12 pairs of video files with duplicated frames,         Before reading that number as skill, we asked what a model
                                         one of them filed under both an amateur and an experienced                 could achieve from the edges of the picture, away from the
                                         player. The study covers one dataset and, of its modalities, only          player. The answer is 89.9% (Fig. 1).
                                         the RGB videos.
                                           Index Terms—Dataset bias, shortcut learning, skill assessment,  A. Research Questions
                                         skeleton-based action recognition, tennis.                          This observation turns a modelling exercise into an audit of
                                                                                                           what THETIS can support. We study its RGB videos and ask
                                                                 I. Introduction                           four questions.
                                                                                                             • Q1: Can the group of an unseen player be predicted from
                                         C     OMPUTER vision is increasingly used to measure sport
                                               from video, for broadcast analysis, tactics and coach-
                                         ing [1]–[3]. In tennis, how a stroke is produced matters for
                                                                                                                information that has nothing to do with how that player
                                                                                                                moves, and if so, from what?
                                         both performance and injury [4], so a camera that could name        • Q2: How accurately do skeleton models of different
                                         a stroke and judge how well it was played would be useful to           families recognise the stroke and the group of unseen
                                         players who have no coach at hand. The first of these abilities        players?
                                         is action recognition. The second is skill assessment, and it is    • Q3: What do these models use: motion, the order of
                                         considerably harder to supervise, because someone has to say           frames, the skeleton graph, particular joints and particular
                                         how good each performance was.                                         moments?
                                            A tempting way around that cost is to use a dataset that         • Q4: How much do the figures depend on the read-out
                                         already contains two kinds of players. THETIS, a public                rule, on which players are held out, and on the integrity
                                         tennis dataset recorded with a Kinect, holds 12 kinds of shots         of the files?
                                         performed by 31 amateurs and 24 experienced players [5]. Its
                                         authors suggest that a system could evaluate the expertise of B. Contributions
                                         the players as well as recognise the shot [5], and later work has   The novelty of the study lies in the controls it applies and in
                                         classified the two groups [6]. A model is trained to separate what they show about a public dataset, not in a new network.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                           2




                                                                                                                                    (d) accuracy on unseen players
    (a) amateurs, hall (n = 31)        (b) experienced, hall (n = 16)      (c) experienced, room (n = 8)                                                 majority class
                                                                                                                                                         image borders
                                                                                                                                                         skeleton network
                                                                                                                              100   90




                                                                                                               accuracy (%)
                                                                                                                                            80                  79
                                                                                                                              75

                                                                                                                              50

                                                                                                                                                       20
                                                                                                                              25

                                                                                                                               0
                                                                                                                                     group (2)          stroke (6)


Fig. 1. The group label can be read from the edges of the picture. (a)–(c) First video frame, averaged over clips and then over subjects, for the three
combinations of group and recording place. The classifier sees only the pixels left and right of the black lines; the paler centre is withheld from it. (d) Five-fold
accuracy on unseen players of a logistic regression on those edge pixels, of the skeleton network, and of always predicting the majority class.

Its contributions are:                                                              A. Vision and Sensing in Racket Sports
   • A player-free control for a person-level label: a logistic                        Surveys cover computer vision in sport [1], [2] and human
     regression on two narrow border strips of one frame                            action recognition in sport in particular [3]. In racket sports,
     matches or exceeds, in predicting the THETIS group,                            much of the vision work follows the small, fast object: the ball
     every network we trained on the player’s skeleton. We                          in tennis and similar games [14], table-tennis events and ball
     check this against players and bystanders in the strips,                       position [15], and the three-dimensional flight of a badminton
     against the recording place, against chance and against the                    shuttle from one camera [16]. The stroke itself has been studied
     settings of the control, and we locate the image regions                       with body-worn inertial sensors, which give clean motion
     it reads.                                                                      signals at the price of instrumenting the player. Strokes have
   • A comparison of skeleton models of graph, convolutional,                       been detected and classified with several sensors [17] or with
     recurrent, attention and fully connected type on identical                     a small wearable unit [18], skill level has been discriminated
     subject-disjoint folds, inputs and training settings, over                     with a deep network on sensor data [19], and the field use
     585 training runs, with intervals that resample subjects.                      of such sensors has been reviewed [20]. Laboratory motion
   • An analysis of what the models use, through single-                            analysis with several cameras has related the movement of the
     frame, shuffled-order, no-velocity, permuted-label and                         upper limb in volleys to skill [21]. Video is cheaper than either,
     graph controls, occlusion of joints and time windows,                          and it is the setting of this paper.
     and examples of correct and failed predictions.
   • A record of pitfalls in the data and the protocol: 12 pairs
     of video files with duplicated frames, one of them filed                       B. Studies on THETIS
     under both groups, and the gain obtained by selecting the
     best epoch on the test fold.                                  THETIS was introduced with RGB, silhouette, depth and
                                                                 2D and 3D skeleton data of 12 tennis actions by 31 amateurs
   The claim is about what the group label supports, not about   and 24 experienced players [5]. Its authors reported baselines
the intentions of the dataset, which was released primarily for  under leave-one-person-out evaluation with space-time interest
action recognition. It also does not say that skill cannot be    points, 60.23% on depth and 54.40% on 3D skeletons [5].
measured from video, only that accuracy on this label is not     Varia et al. refined the noisy 3D skeletons and reported 93.65%
evidence of doing so.                                            with activity feature vectors under the same protocol [22]. On
                                                                 the RGB videos, Mora and Knottenbelt classified the actions
C. Organisation                                                  with image features and a three-layer recurrent network [23],
   Section II reviews the literature and states the gap this Cai et al. proposed a deep historical long short-term memory
study addresses. Section III describes the data and formulates and report five-fold results [24], Hovad et al. used SlowFast
the problem, Section IV presents the system and its controls, networks [25], and Gao and Ju merged the actions into six
and Section V the experimental setup. Section VI reports stroke classes and compared recurrent models with attention
quantitative and qualitative results, Section VII discusses them on pretrained image features [26]. Skeleton graph networks
with their limitations, and Section VIII concludes.              have been applied to four stroke classes of the dataset with
                                                                 player-independent splits [27]. Features from such pipelines
                                                                 have also been turned into language feedback for players [28].
                    II. Literature Review                          The group of the player has received less attention. Tsatiris
   Six lines of work bear on this study: vision and sensing in et al. predicted the level of experience with variance-based
racket sports, the studies that use THETIS, pose and skeleton- shape descriptors of the Kinect data and an action-specific
based recognition, skill assessment, dataset bias and evaluation nearest-neighbour classifier [6]. The level is described in a later
practice. The section ends with the gap between them.            paper on the same data as self-declared: experienced players

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                 3



had practised regularly or attended courses, and amateurs had        in new places when place and class were linked in training [9].
seldom or never played [22].                                         In video, scene context predicts actions [10], [66], sequences
   Table I summarises what we could establish. The figures are       with the human removed remain partly classifiable [11], and
not comparable with one another, because the input, the set of       actions performed out of their usual context expose models
classes and the split all differ, and several reports do not state   that relied on it [67]. Resampling has been proposed to remove
whether test players were also in the training set. Where the        such representation bias [68]. In medical imaging, models
split is random over videos, the other repetitions of a test clip    have relied on how a dataset was assembled instead of on the
can be in the training set.                                          pathology [69]. Documentation of how data were collected, as
                                                                     datasheets prescribe, helps a user foresee these problems [70].
C. Pose and Skeleton-Based Recognition
   Two-dimensional pose can be assembled bottom-up from F. Evaluation Practice
part detections [29], or estimated top-down for each detected      Clips of one person are not independent samples [71], and
person with a convolutional or transformer backbone [30]–[32]. splitting them by record instead of by subject overestimates
Lightweight designs target real-time and on-device use [33], accuracy [12]. Cross-validation on small samples has a large
[34], and RTMPose treats localisation as classification over variance that is hard to estimate [72], [73], several sources
coordinate bins [35]. These estimators are commonly trained on of variation matter when methods are compared [74], and
still images such as COCO [36]. Following a person through a choosing settings on the data used for reporting biases results
video needs an association step, for which simple and effective upwards [75], [76]. Leakage is a frequent cause of irrepro-
trackers exist [37], [38].                                       ducible findings [13], and careful re-evaluation has changed
   A skeleton sequence discards appearance, which makes the picture on established benchmarks [77], [78].
it attractive when the scene should not matter. Recognition
from joint coordinates has used recurrent units such as the
long short-term memory [39] and convolutions over joint co- G. Research Gap and Novelty
occurrence [40]. ST-GCN introduced graph convolutions [41]         Three gaps follow from this review. First, work on THETIS
over the skeleton combined with temporal convolutions [42]. Its has concentrated on recognising the action. Where the group
successors learn or refine the topology [43], [44], use directed of the player is predicted, the question is how well a given
graphs over joints and bones [45], mix several scales [46] descriptor does it; in what we could read of the studies in
or add an information-bottleneck objective [47], and two- Table I, we found no test of what the label can be predicted from
stream variants combine joint positions with bone vectors [43]. when the player is removed. Second, the bias literature examines
Other routes apply three-dimensional convolutions to pose mostly labels of objects and actions; a label of persons recorded
heatmaps [48], learn motion representations in advance [49] or in groups has the additional property that subject-disjoint
use self-attention [50]. These methods are usually compared on splitting cannot protect against it. Third, reports on THETIS
large benchmarks with tens of thousands of clips or more [51]– differ in classes and splits and often do not state whether test
[53]. Which family is preferable on a few thousand clips from players were seen in training, which leaves open how skeleton
55 people is a separate, practical question. Graph networks model families compare on unseen players. Table II relates
have also been used on three-dimensional tennis shots recorded each gap to what this paper does.
by others with optical motion capture [54].
                                                                                III. Data and Problem Formulation
D. Action Quality and Skill Assessment
                                                                A. THETIS as Recorded
   Action quality assessment predicts how well an action was
performed, from early work on pose and frequency features [55]     The dataset paper describes 12 tennis actions performed
to deep regression of judges’ scores for Olympic and diving     by  31 amateurs and 24 experienced players and recorded
events [56]–[59] and models of relations between joints [60].   with  a static Kinect placed in front of the player [5]. The
Skill has also been ranked between pairs of videos of the same  recordings  were made in two indoor places, amateurs saw each
task [61], [62], and fine-grained datasets annotate the phases  action demonstrated    by an instructor before performing it, and
of each action so that quality can be tied to them [63], [64].  the background    varies,  with other people moving behind the
All of these rest on a score or a ranking of performances. A    player [5].  The  paper   offers the data freely for research; the
group label assigned once to each person is weaker: it cannot   repository  carries no  separate  licence file. Subjects p1–p31 are
say that one swing was better than another, and it is perfectly the amateurs   and  p32–p55    the  experienced players.
tied to identity.                                                  The paper  does  not state which   subjects were recorded where.
                                                                From the images, all amateurs and 16 experienced players were
                                                                recorded in a sports hall, and the 8 experienced players p47–
E. Dataset Bias and Shortcut Learning                           p54 in a small room (Fig. 2). A two-cluster k-means of the
   Datasets carry signatures that a classifier can learn in border pixels of all clips recovers this list and disagrees on one
place of the task [65], and deep networks readily adopt such clip only, which turns out to be a duplicate (Section VI-E1).
shortcuts [7]. Object recognition can succeed to a surprising In the collected data, recording place and group are therefore
degree from backgrounds alone [8], and recognition degrades linked, whether or not the players differ.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                           4



                                                                   TABLE I
  Studies that report accuracy on THETIS, as far as their text or abstract could be read. “Unseen” says whether the report states that test
       players are absent from training. The figures use different inputs, classes and splits and must not be ranked against each other.

       Study                                Input                       Task           Evaluation                  Unseen   Reported accuracy
       Gourgari et al., 2013 [5]            depth; 3D skeleton          12 actions     leave one person out         yes     60.23% depth; 54.40% skeleton
       Tsatiris et al., 2017 [6]            Kinect shape descriptors    expertise      action-specific k-NN          –      not in abstract
       Mora and Knottenbelt, 2017 [23]      RGB features + LSTM         12 actions     leave one out, per [24]       –      47%, as cited by [24]
       Varia et al., 2018 [22]              refined 3D skeleton         12 actions     leave one person out         yes     93.65%
       Cai et al., 2018 [24]                RGB                         12 actions     five-fold                     –      74% (best)
       Hovad et al., 2024 [25]              RGB, SlowFast               12 actions     70/20/10 split                –      73.96%
       Gao and Ju, 2024 [26]                RGB features + GRU          6 strokes      1584/204/192 videos           –      82% (best model)
       Powroźnik et al., 2025 [27]          skeleton, graph network     4 strokes      player-independent splits    yes     above 90%
       This study                          RGB → 2D skeleton            6 strokes      five-fold by subject         yes     85.9% (temporal CNN)
       This study                          image borders only           group          five-fold by subject         yes     89.9%
       – : not stated in what we could read.


                                                                         TABLE II
                                           Gaps identified in the literature and how this study addresses them.

 Gap                                             What this study does                                                                Where

 No control for a group label that belongs       Predicts the group from image borders that exclude the player; checks bystanders,   Secs. IV-E, VI-A
 to persons                                      place, chance, settings and image regions
 Unclear which skeleton model family suits       Compares graph, convolutional, recurrent, attention and fully connected models      Secs. IV-D, VI-B
 this data size                                  on the same subject-disjoint folds, three seeds each
 Unclear what skeleton models rely on            Removes motion, order, graph edges, labels, joints and time windows one at a        Secs. VI-C, VI-D
                                                 time; shows successes and failures
 Read-out rule, fold choice and file integrity   Reads the same histories four ways, reports every fold and seed, hashes every       Secs. VI-E, VI-E1
 rarely reported                                 decoded frame



(a) amateurs, hall




 p5                                       p22                                        p28                                    p31
(b) experienced, hall




 p33                                      p37                                        p40                                    p43
(c) experienced, room




 p47                                      p50                                        p53                                    p54


Fig. 2. First frames of flat-forehand clips of four randomly drawn subjects for each combination of group and recording place. No amateur was recorded in the
room. Heads are pixelated by us.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                 5



                               TABLE III                             every frame, normalises the joint sequence and classifies it.
                               Notation.                             The border path keeps only the two edges of the first frame
                                                                     and classifies them with a linear model. The first path is what
      Symbol         Meaning
                                                                     one would build to recognise strokes and skill. The second is
      Vi , Ti        RGB video of clip i and its number of frames
      s(i)           subject who performs clip i
                                                                     a control that cannot see the player: whatever it achieves is
      yi , g i       stroke class and player group of clip i         owed to something else.
      Kt , ct        17 keypoints of frame t and their confidences
      pt,j , p′t,j   raw and normalised position of joint j
      ht , st        hip and shoulder midpoints                      B. From Video to Skeleton Sequence
      Xi             network input, 4×64×17                             People are detected with YOLOX-tiny [79] and their 17
      bi             border pixels of the first frame, 2880 values
      A, Â          skeleton adjacency and its normalised form      keypoints in the COCO layout [36] estimated with the small
      fθ             classifier with parameters θ                    model of RTMPose [34]. One person is followed through the
      Sk             held-out subjects of fold k = 1, . . . , 5      clip, starting from the largest box and continuing with the
      ak (e)         accuracy on fold k after epoch e
                                                                     nearest hip midpoint. Joints with confidence ct,j < 0.3 are
                                                                     interpolated in time. Each frame is then centred on the hips
                             TABLE IV
    The six stroke classes and the THETIS actions they contain.
                                                                     and scaled by the torso,
                                                                                                     pt,j − ht
       Class               THETIS actions                   Clips                         p′t,j =               ,               (1)
                                                                                                    ∥st − ht ∥2
       Backhand            one-handed, two-handed, slice     495
       Forehand            flat, open stance, slice          495     where ht and st are the hip and shoulder midpoints. This
       Serve               flat, kick, slice                 495     removes image position and apparent size, and also the travel
       Backhand volley     backhand volley                   165     of the body across the court. The sequence is resampled by
       Forehand volley     forehand volley                   165
       Smash               smash                             165     linear interpolation to 64 frames and joined with its frame-to-
                                                                     frame difference,
                                                                        X[:, t, j] = p′t,j , p′t,j − p′t−1,j , X ∈ R4×64×17 , (2)
                                                                                    [︁                      ]︁
   We use the RGB videos, three clips per subject and action:
1,980 clips, 36 per subject, 1,116 from amateurs and 864 from
experienced players, with 145,733 frames in total. The median with a zero difference in the first frame.
clip has 77 frames for amateurs and 66 for experienced players.
                                                                C. Spatio-Temporal Graph Network
B. Notation                                                           The reference classifier is a compact ST-GCN [42] of six
   Table III collects the symbols. Clip i is performed by subject  blocks.   Joints are the nodes of a graph whose edges A are
s(i), has stroke class yi ∈ {1, . . . , 6} and inherits the group  the bones    of the COCO skeleton with two additional nose-to-
gi = g(s(i)) ∈ {0, 1} of its subject, with 1 for experienced.      shoulder   links. Block l maps features F(l) ∈ RCl ×Tl ×17 by a
                                                                                                       (l)
The group is thus a function of the subject alone: it takes one 1×1 convolution with weights W and aggregation over the
value for all 36 clips of a person.                                graph,
                                                                         (l)             (l) )︁               1            1
                                                                       Ht = W(l) Ft Â,             Â = D− 2 (A + I)D− 2 , (3)
                                                                                 (︁
C. Tasks
                                                                   with D the degree matrix of A + I. Batch normalisation [80],
   The stroke task predicts yi in six classes, formed from the a rectifier, a temporal convolution of width nine over frames,
12 THETIS actions as in Table IV. The group task predicts gi . T , and a residual connection [81] follow,
A third setting, hall only, repeats the group task after removing                        (︂ (︁                             )︂
                                                                       F(l+1) = ReLU T ReLU(BN(H(l) )) + R(F(l) ) , (4)
                                                                                                                )︁
the 8 subjects recorded in the room from training and test
data, which leaves 47 subjects and 1,692 clips. It removes the
difference of place, but not differences of day, camera position where R is the identity or, when the shape changes, a 1×1
or bystanders inside the hall.                                     convolution; the first block has none. Temporal strides of two
                                                                   in blocks 3 and 5 reduce 64 frames to 16 (Table V). Global
                                                                   average pooling and a linear layer give the class scores, and a
D. Subject-Disjoint Folds                                          softmax the probabilities. One network is trained per task.
   The subjects are divided once into five sets S1 , . . . , S5 of
10 to 12 people, stratified by group (Table XVI). Fold k trains D. Comparison Models
on {i : s(i) ∈/ Sk } and tests on {i : s(i) ∈ Sk }, so no person
appears on both sides. All tasks, models and controls use these       Further skeleton models answer whether the graph, or a
same sets.                                                         particular   architecture, matters. All receive the information
                                                                   in (2) and are trained identically (Table VI). The bone stream
                                                                   feeds the same ST-GCN with bone vectors qt,j = p′t,j −p′t,π(j) ,
                           IV. Method
                                                                   where π(j) is the parent of joint j, and their differences; the
A. Overview                                                        two-stream model averages the class probabilities of the joint
   The system has two paths that receive the same clip (Fig. 3). and bone networks [43]. The graph-free models treat the values
The skeleton path detects the player, estimates the pose in of all joints in a frame as one vector: a temporal convolutional

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                                                                              6



                                                                                                                                                                                                                         stroke ŷs
                                                                                                                                                    residual links

                                                                                                                                                                                                  FC6




                                                                                                                                                                                      GAP
                                   YOLOX                                                                                                                                                                         BH FH BV FV SE SM




                                                                                                                                                                       128


                                                                                                                                                                              128
                                                     RTM




                                                                                                                                     32


                                                                                                                                             32


                                                                                                                                                      64


                                                                                                                                                               64
                                                                                                                                                                                                                            g
                                    -tiny            Pose-s                                                                                                                                                              group ŷ

                                                                                                                                                                                                  FC2
   RGB clip V                      detector and pose 17 joints (x, y, c) sequence X ∈ R4×64×17                                 skeleton network (6 ST-GC blocks)                                                      amateur      exper.
       first frame




                                                                                                                                                                                    border probe: no player

                                                              crop                     flatten                  standardise            logistic regression                          group ŷ b
                                                                                                               on train fold        σ(w⊤ b + w0 ), C=0.01
                                                                                                                                                                                                                      amateur      exper.

                                      64×48                      10 columns per side             b ∈ R2880




      Kt ∈ R17×2                            ct ∈ [0, 1]17                              F(l)                                1
                                                                                                              Â = D− 2 (A+I)D− 2
                                                                                                                                            1
                                                                                                                                                                     motion         single frame · shuffled frame order · no velocity

                                                                                                                                                                                    identity adjacency · learned offset · graph-free
                                                                                Conv 1×1                                                                             structure      networks (TCN, BiLSTM, Transformer, MLP)
   track one person; interpolate if ct,j < 0.3
                                                                                                                               fixed 17×17 COCO
                                                                                                                                   skeleton graph                    label          permuted labels, by clip (stroke) and by subject (group)
                                                                                        ×
      p′t,j = (pt,j − ht ) / ∥st − ht ∥
            hip centred, torso scaled                                                                                                                                player         refit on clips with no detected person in the strips

                                                                                BN, ReLU                   identity or 1×1
                                                                                                                                                                     place          hall-only subjects; parts of the strips
                         resample to 64 frames
                                                                             Conv 9×1, BN                              +                  ReLU
                                                                                                                                                                     split          subject-disjoint folds · four read-out rules

               concatenate p′t and p′t − p′t−1                                    spatial graph convolution, then
                                                                                temporal convolution (stride 1 or 2)                 F(l+1)                          data           frame hashing for duplicated videos


                        (a) skeleton preparation                               (b) spatio-temporal graph convolution (ST-GC) block                                                  (c) audit control suite



Fig. 3. System architecture. Top: the skeleton path, from RGB clip to stroke and group probabilities. Middle: the border probe, which receives only ten pixel
columns at each side of one downscaled frame. Images and bar heights belong to one slice forehand of a held-out amateur; the head is pixelated for display
only. Bottom: (a) preparation of the skeleton sequence, (b) one spatio-temporal graph convolution block, with the fixed normalised adjacency drawn as a matrix,
and (c) the controls of the audit, grouped by the property each one removes or tests.

                             TABLE V                                                                                           with C = 0.01, σ the logistic function, CE the cross-entropy
      Network layers. Output size is channels × frames × joints.                                                               and αg proportional to the inverse frequency of group g. It
                                                                                                                               receives no skeleton, no motion and, in most of the picture,
                     Stage                           Output size            Stride            Parameters
                                                                                                                               no player. The claim rests on that last point, so it is checked:
                     Input batch norm               4×64×17                     –                     136                      people are detected in the first frame, and the control is refitted
                     Block 1                       32×64×17                     1                   9,536
                     Block 2                       32×64×17                     1                  10,432                      and tested on only those clips in which no confident keypoint
                     Block 3                       64×32×17                     2                  41,536                      of any detected person, player or bystander, falls in the kept
                     Block 4                       64×32×17                     1                  41,344                      columns.
                     Block 5                      128×16×17                     2                 164,992
                     Block 6                      128×16×17                     1                 164,608                         2) Chance, Settings and Regions: The group labels are per-
                     Global average pool              128                       –                       0
                     Linear classifier                 6                        –                     774
                                                                                                                               muted among subjects 200 times, all clips of a subject keeping
                                                                                                                               one label, and the control is refitted each time. Widths of 4,
                     Total (stroke model)                                                         433,358
                                                                                                                               7, 10 and 13 columns are crossed with C ∈ {0.001, 0.01, 0.1}.
                                                                                                                               To see what is read, the control is restricted to the left or right
network, a bidirectional LSTM [39], a Transformer encoder [50]
                                                                                                                               strip, to the top, middle or bottom third, to greyscale, or to the
and a multilayer perceptron on the flattened clip. The sizes
                                                                                                                               mean colour of the strips alone.
were set once, at a similar order of magnitude, and none was
tuned.                                                                                                                            3) Non-Visual Cues: Further logistic regressions use the
                                                                                                                               number of frames of a clip; seven median 2D segment lengths
E. Audit Controls                                                                                                              in torso units, which describe body proportions and viewpoint
   Each control removes one source of information or tests                                                                     without motion; and nine hand-crafted motion features of the
one explanation. A high score under a control shows that the                                                                   original pipeline.
removed information was not needed.                                                                                               4) Motion and Structure: The single-frame model trains
   1) Image Borders: The first frame of a clip is downscaled to                                                                on one randomly drawn frame per clip, repeated in time, and
64×48 pixels, and only the ten columns at each side are kept,                                                                  averages the predictions of eight evenly spaced frames at test
giving bi ∈ R2880 : 48 × 20 pixels in three colours. Each value                                                                time. Shuffled frames permutes the frame order in training
is standardised with the mean and deviation of the training                                                                    and test, without velocity; it is compared with positions only,
fold, giving zi , and a logistic regression is fitted,                                                                         from which it differs only in order. No augmentation drops the
                          ∑︂                                                                                                   augmentation. With permuted labels the ST-GCN is trained on
      min 12 ∥w∥22 + C        αgi CE gi , σ(w⊤ zi + w0 ) , (5)
                                      (︁                )︁
         w,w0                                                                                                                  randomly reassigned labels and scored against them.
                                                 i

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                           7



                                                                   TABLE VI
Skeleton models. All read the same clips, use the same folds and are trained with the settings of Table VII; parameter counts and inference times
                                                                are in Table XV.

 Model                         Input per frame               Core                                                        How time is modelled
 ST-GCN                        joints, velocities            6 graph blocks, 32–128 channels, fixed Â                   convolution of width 9
 ST-GCN, learned offset        joints, velocities            as above with Â + B(l) , B(l) learned from zero            convolution of width 9
 ST-GCN, identity adjacency    joints, velocities            as above with I for Â: joints never mix                    convolution of width 9
 ST-GCN, bone stream           bone vectors and velocities   as ST-GCN                                                   convolution of width 9
 Two-stream ST-GCN             both of the above             mean of the two probability vectors                         as above
 Temporal CNN                  all joints as 68 channels     5 residual 1D convolution layers, 64–128 channels           convolution of width 9
 BiLSTM                        all joints as one vector      2 bidirectional layers, 96 units per direction              recurrence, mean over frames
 Transformer                   all joints as one vector      4 encoder layers, 96 dimensions, 4 heads, learned positions self-attention, mean over frames
 MLP                           flattened clip                2 hidden layers of 96 units, dropout 0.3                    one weight per frame and value

Algorithm 1 Audit of a person-level label                                                                   TABLE VII
Require: videos {Vi }, subjects s(i), labels g(s)                                 Settings shared by all networks, and those of the border probe.
 1: split the subjects into folds, stratified by g
 2: train the intended model; record accuracy a on unseen subjects                    Setting              Value
 3: keep only image regions that exclude the target person
 4: train a linear probe on them, same folds; record accuracy b                       Detector and pose    YOLOX-tiny, RTMPose-s; threshold 0.3
 5: refit on clips with no detected person in those regions                           Input                4 channels, 64 frames, 17 joints
 6: permute g among subjects for the chance distribution of b                         Optimiser            Adam, rate 10−3 , weight decay 10−4
 7: repeat within each recording place and across probe settings                      Schedule             cosine over 80 epochs, no restarts
 8: hash all frames; list files that share content                                    Batch size           32, incomplete batch dropped
 9: if b exceeds its chance distribution then                                         Loss                 cross-entropy, inverse class frequency
10:      report b next to a                                                           Temporal crop        85–100% of the clip
11:      do not read a as a property of the person’s behaviour                        Mirroring            probability 0.5
12: end if                                                                            Coordinate noise     σ = 0.02 torso lengths
                                                                                      Seeds                0, 1, 2 for every network and fold
                                                                                      Folds                5, by subject, split seed 42
  5) Files: Every frame of every RGB video is decoded and
hashed, and two files are listed when they share at least half                        Probe input          first frame at 64×48, 10 columns a side
                                                                                      Probe                logistic regression, C = 0.01, balanced
of their frames pixel for pixel.

F. Explaining Predictions                                                      B. Metrics
   For the ST-GCN and the temporal CNN of the first seed,                         The main measure is per-clip accuracy on the held-out
each held-out clip is evaluated again with one part removed,                   subjects, computed per fold and averaged over seeds; tables give
in the manner of occlusion analysis [82]. Occluding joint j                    the mean and standard deviation over the five folds. The latter
replaces its trajectory by the mean position of that joint in the              describes spread and is not an unbiased variance estimate [72].
training fold, and occluding a time window replaces one eighth                 For the classes we report balanced accuracy, the mean of the
of the clip by the mean pose of the clip. The importance of the                per-class recalls, and the macro F1 score, the mean over classes
part is the fall in the probability of the true class y, in points,            c of
                          [︁                 (−j) ]︁                                                            2 TPc
             Ij (i) = 100 fθ (Xi )y − fθ (Xi )y ,              (6)                               F1c =                        ,             (7)
                                                                                                         2 TPc + FPc + FNc
                                                      (−j)
averaged over the clips of a class, where Xi       is the input                with TP, FP and FN the true positives, false positives and false
with part j removed. For the border probe we show the mean                     negatives. For the group task we add the area under the ROC
absolute weight of each pixel over the five folds.                             curve (AUC) [87], computed over clips and, with the mean
                                                                               probability of each player’s clips, over players, and the number
G. Audit Procedure
                                                                               of players with most of their clips classified correctly.
  Algorithm 1 states the steps in a form that applies to any
dataset whose label belongs to persons.
                                                                               C. Statistical Procedure
                   V. Experimental Setup
                                                                                 Subjects and not clips are the independent units [71]. For
A. Implementation and Training                                                 two models u and v, the difference is computed per clip from
   All networks are trained from scratch in PyTorch [83] on one                the seed-averaged correctness ri ,
consumer graphics card (NVIDIA RTX 5080), with Adam [84],
                                                                                                                  N
a cosine learning-rate schedule [85] without restarts and a                                                    1 ∑︂ (︁ u
                                                                                                                      ri − riv ,
                                                                                                                              )︁
                                                                                                     ∆u,v =                                            (8)
cross-entropy loss weighted by inverse class frequency [86].                                                   N i=1
Augmentation crops 85–100% of the clip in time, mirrors the
skeleton, swapping left and right joints, and adds Gaussian                    and given a 95% percentile interval from 10,000 resamples of
noise to the coordinates. Table VII lists all settings. They come              subjects with replacement. An interval that excludes zero is
from the pipeline of the original repository and were used                     read as a difference; the intervals are not corrected for multiple
unchanged for every model; no model was tuned on any fold.                     comparisons. The logistic regressions are deterministic.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                   8



D. Read-Out Rules                                                     2) What the probe reads: Table X restricts the probe to
   The figure we report is the accuracy after the last epoch,      parts of its input, and Fig. 6 shows the size of its weights. No
ak (80), which uses no test information. Three other rules are     single region is needed: the left or right strip alone gives 91.1%
applied to the same stored histories: the mean of the last ten     or 90.9%, and the top third alone, mostly wall and ceiling,
epochs; the epoch chosen from the curves of the other four         gives 92.0%. Removing colour keeps 90.8%. The mean colour
folds; and the best epoch on the test fold itself, maxe ak (e),    of the strips alone, three numbers, gives only 51.9%, below
which the original pipeline had reported.                          the majority level. The probe therefore reads the spatial layout
                                                                   of the surroundings, such as where edges, lines and structures
                                                                   fall in the frame, rather than overall brightness or colour. In a
E. Reproducibility                                                 room with a fixed camera that layout identifies a setup, and
  The ancillary files hold the scripts, the accuracy of every      here the setups follow the groups.
run after every epoch, the class probabilities of every clip and      As a control on the control, the same pixels predict the stroke,
the list of duplicates. Table XVI in the appendix gives the        which every subject performs, with 19.8% against a majority
held-out subjects of each fold.                                    level of 25.0%. The borders carry information about who was
                                                                   recorded where, and none about which stroke is played.
                         VI. Results
  Table VIII holds all accuracies, and Fig. 4 shows them side      B. Q2: Skeleton Models on Unseen Players
by side. The results are presented by research question, with         Strokes. The ST-GCN recognises the six classes of unseen
qualitative examples and the computational cost at the end.        players with 79.4±6.4% accuracy (majority class 25.0%). Every
                                                                   graph-free model does better: the temporal CNN reaches 85.9%,
A. Q1: The Group Label Without the Player                          the Transformer 83.4%, the BiLSTM 83.2% and even the MLP
                                                                   82.8%, differences from the ST-GCN of +6.6 [+4.6, +8.8], +4.2
   The image borders predict the group of an unseen player
                                                                   [+2.1, +6.3], +4.0 [+2.0, +6.0] and +3.5 [+1.4, +5.7] points.
with 89.9±8.7% accuracy (95% interval over subjects 83.0–
                                                                   Among the graph networks, a learned offset on the adjacency
95.4%) and a balanced accuracy of 89.7%, against a majority
                                                                   reaches 83.6%, bone vectors alone give 79.5%, and averaging
level of 56.4%. Taking the majority of a subject’s clips, 50
                                                                   the joint and bone networks gives 82.4%. The temporal CNN
of 55 players are assigned correctly. This is higher than the
                                                                   is also ahead of the learned-offset network (+2.3 [+0.6, +3.9]),
accuracy of every network we trained on the player’s skeleton.
                                                                   the Transformer (+2.5 [+1.1, +3.9]), the BiLSTM (+2.7 [+1.5,
The lead over the ST-GCN is +10.1 points [+3.4, +16.7]; over
                                                                   +4.0]) and the MLP (+3.1 [+1.4, +4.8]). On this dataset the
the best skeleton network, the BiLSTM, it is +5.3 points [−2.4,
                                                                   best stroke model we have is a plain temporal convolutional
+12.9], an interval that includes zero. The safe statement is
                                                                   network. Table XI shows that the order holds class by class in
therefore that the borders match the best skeleton model: the
                                                                   most cases.
accuracy that these models reach on the group can be reached
                                                                      Errors. Fig. 7 and Table XII describe the ST-GCN. The two
without seeing the player. Table IX and Fig. 5 add the ranking
                                                                   volleys and the smash have the lowest F1 scores. The network
view. Over clips, the area under the ROC curve is 96.6% for
                                                                   labels 27.9% of backhand volleys backhand and 26.5% of
the borders and at most 90.6% for the networks. Over players
                                                                   forehand volleys forehand, and confuses smash with serve
the two are close, 97.0% against 96.2% for the ST-GCN, and
                                                                   (21.2% of smashes) more often than the reverse (10.5%). A
the networks place between 47 and 52 players correctly.
                                                                   volley differs from the ground stroke of the same side partly
   1) Four checks: People in the borders. A detected person,
                                                                   in position on court, which (1) removes; this agrees with the
the player or a bystander, reaches the ten columns of the first
                                                                   errors but was not tested in isolation. The same three classes
frame in 1,001 of 1,980 clips. Fitting and testing the control
                                                                   are the hardest for every model in Table XI; they also have a
on the other 979 clips alone gives 92.8%. With four columns
                                                                   third of the clips of the other classes.
a person reaches them in 679 clips, and the control on the
                                                                      Group. The ST-GCN reaches 79.7% (majority 56.4%). The
remaining 1,301 gives 93.1%. The accuracy does not rest on
                                                                   temporal CNN, BiLSTM, Transformer and MLP reach 83.7%,
the people that the detector can find.
                                                                   84.4%, 84.0% and 83.5%, each above the ST-GCN with an
   Chance. Over 200 random assignments of subjects to groups,
                                                                   interval that excludes zero. None reaches the 89.9% of the
the control averages 49.0% and never exceeds 68.1%.
                                                                   border probe. Within the hall the best network, the two-stream
   Settings. Over 12 combinations of width and regularisation,
                                                                   ST-GCN, reaches 83.3% against 86.9% for the probe (+3.6
accuracy lies between 88.3% and 91.8%.
                                                                   [−5.0, +12.5] points in favour of the probe).
   Recording place. The room alone cannot explain the re-
sult. Without the 8 room subjects the control still reaches
86.9±11.8% (majority 66.6%, permuted labels at most 74.4%),        C. Q3: What the Skeleton Models Use
so something in the picture separates the groups within the            1) Motion and order: Stroke recognition depends on motion:
sports hall as well. The data do not say what: day, camera         a single frame gives 55.7%, and shuffling the frame order
placement, lighting and the people present are candidates. In      changes accuracy by −8.8 points [−11.5, −6.1] against the
the all-subject setting the room experts are recognised from       same input in order. Dropping the velocity channel changes
the borders with 99.7% recall, hall experts with 84.2% and         little, since order remains, while dropping augmentation
amateurs with 90.1%.                                               changes accuracy by −6.1 points. With permuted labels the

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                                                  9



                                                                   TABLE VIII
Five-fold subject-disjoint accuracy (%) after the last epoch: mean ± standard deviation over folds, networks averaged over three seeds. ∆ is the
           difference in pooled per-clip accuracy from the first row, in points, with a 95% interval from 10,000 resamples of subjects.

                                                                             Stroke, 55 subjects                          Group, 55 subjects                         Group, hall only (47)
                      Model or input                               Accuracy                     ∆              Accuracy                 ∆                  Accuracy                         ∆
                      Graph networks (three seeds)
                      ST-GCN, fixed skeleton graph                 79.4 ± 6.4                –                79.7 ± 5.5               –                  79.8 ± 4.6                 –
                      Learned graph offset added                   83.6 ± 4.6         +4.4 [+2.6, +6.1]       83.1 ± 4.4        +3.5 [+0.9, +6.1]         80.4 ± 4.8          +0.6 [−1.9, +3.1]
                      Identity adjacency                           75.5 ± 4.4        −3.7 [−5.4, −2.0]        76.7 ± 6.5        −3.0 [−6.8, +0.6]         79.2 ± 5.3          −0.7 [−3.6, +2.3]
                      ST-GCN on bone vectors                       79.5 ± 5.3        +0.2 [−1.7, +2.1]        79.8 ± 5.0        +0.2 [−2.9, +3.1]         81.5 ± 5.3          +1.6 [−1.5, +4.8]
                      Two-stream ST-GCN (joint + bone)             82.4 ± 5.9         +3.1 [+2.0, +4.2]       82.2 ± 5.3        +2.5 [+0.5, +4.5]         83.3 ± 4.7          +3.5 [+1.1, +5.8]
                      Graph-free networks (three seeds)
                      Temporal CNN, no graph                       85.9 ± 4.1         +6.6 [+4.6, +8.8]       83.7 ± 4.5         +4.2 [+1.3, +7.0]        83.1 ± 4.9              +3.3 [+0.4, +6.2]
                      BiLSTM, two layers                           83.2 ± 5.5         +4.0 [+2.0, +6.0]       84.4 ± 5.9         +4.8 [+2.1, +7.6]        83.1 ± 5.5              +3.3 [+0.4, +6.1]
                      Temporal Transformer                         83.4 ± 5.7         +4.2 [+2.1, +6.3]       84.0 ± 3.9         +4.4 [+1.7, +7.2]        82.0 ± 5.8              +2.1 [−0.7, +5.1]
                      MLP on the flattened clip                    82.8 ± 4.4         +3.5 [+1.4, +5.7]       83.5 ± 3.1         +3.8 [+1.1, +6.5]        82.9 ± 3.0              +3.1 [+0.2, +6.1]
                      Ablations of the ST-GCN
                      Positions only (no velocity)                 78.8 ± 5.5        −0.5 [−1.9, +0.8]        79.1 ± 4.6        −0.6 [−2.2, +0.9]         80.3 ± 3.2              +0.5 [−1.6, +2.7]
                      No augmentation                              73.3 ± 8.5        −6.1 [−10.7, −2.1]       78.7 ± 6.1        −1.0 [−3.6, +1.4]         80.0 ± 6.4              +0.3 [−3.1, +3.5]
                      Controls on the input and the labels
                      Single frame                         55.7 ± 7.2            −23.5 [−27.5, −19.5]         75.4 ± 4.2        −4.2 [−8.1, −0.6]         76.0 ± 6.7          −4.0 [−8.1, −0.2]
                      Shuffled frames, positions only      70.0 ± 7.7             −9.3 [−12.3, −6.4]          75.6 ± 6.4        −4.0 [−7.4, −0.7]         77.4 ± 2.7          −2.3 [−5.6, +1.1]
                      Permuted labels                      16.1 ± 1.5                     –                   50.1 ± 4.0               –                  56.3 ± 4.1                 –
                      Logistic regression
                      Nine motion features                         48.8 ± 6.7    −30.6 [−34.5, −26.9]         70.7 ± 4.9       −9.0 [−15.7, −2.4]          77.8 ± 5.7        −2.4 [−7.6, +2.8]
                      Body proportions                             38.2 ± 2.1    −40.9 [−44.8, −36.8]         63.0 ± 8.9       −16.5 [−23.6, −9.8]         60.6 ± 6.3       −18.9 [−25.9, −12.1]
                      Clip length                                  24.2 ± 2.3    −55.0 [−58.5, −51.4]         65.6 ± 3.9       −14.1 [−21.7, −6.4]         67.2 ± 4.6       −12.8 [−21.0, −4.3]
                      Image borders, no player                     19.8 ± 4.0    −59.2 [−62.8, −55.5]         89.9 ± 8.7        +10.1 [+3.4, +16.7]       86.9 ± 11.8        +7.1 [−1.0, +15.3]
                      Majority class                                 25.0                                          56.4                                      66.6



                     stroke (6 classes)
               100                                                              86                   83
                             79         84                            82                  83                 83
                                                           79                                                         79         73
                                                 76                                                                                                  70
accuracy (%)




               75
                                                                                                                                         56
                                                                                                                                                                         49
               50                                                                                                                                                                    38
                                                                                                                                                                                                 24        20
               25                                                                                                                                            16


                0
                     group, 55 subjects                                                                                                                                                                    90
               100                                                                        84
                             80         83                 80         82        84                   84      83                  79
                                                 77                                                                   79                             76
                                                                                                                                         75
                                                                                                                                                                         71          63
accuracy (%)




               75                                                                                                                                                                                66
                                                                                                                                                             50
               50

               25

                0
                     group, hall only                                                                                                                                                                      87
               100
                                        80                 82         83        83        83         82      83                  80
                             80                  79                                                                   80                 76                              78
                                                                                                                                                     77
                                                                                                                                                                                                 67
accuracy (%)




               75                                                                                                                                                                    61
                                                                                                                                                             56

               50

               25

                0
                           ST-GCN   learned    identity   bone       two-    temporal     Bi-       Trans-   MLP          no     no     single   shuffled permuted motion           body         clip    image
                                       graph     adj.     stream    stream      CNN      LSTM       former          velocity augment.   frame    frames     labels     features     prop.       length   borders



Fig. 4. Accuracy of every model and input on unseen players after the last epoch: mean over folds, with one standard deviation over folds (bars) and the
individual seeds (dots). Hatched bars are controls that withhold motion, order, labels or the player. The dashed line is the majority class.

network falls to 16.1%, so the pipeline does not leak the labels.                                                 75.4% and shuffled frames 75.6%, close to the 79.7% of the
The group task behaves differently: a single frame already gives                                                  full model.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                               10



                                                                     TABLE IX
   Group task, all 55 subjects: pooled per-clip accuracy (Acc.), balanced accuracy (Bal.), area under the ROC curve over clips (AUC) and over
 players (Player AUC, mean probability per player), all in %, and players with more than half of their clips correct. Networks are averaged over
                                                                    three seeds.

                                                                 Model or input                         Acc.      Bal.   AUC       Player AUC      Players
                                                                 ST-GCN                                 79.7      79.2   86.4           96.2       50/55
                                                                 ST-GCN, bone                           79.8      79.0   86.6           94.8       47/55
                                                                 Two-stream ST-GCN                      82.2      81.5   88.7           95.9       50/55
                                                                 Temporal CNN                           83.8      83.7   90.5           96.2       50/55
                                                                 BiLSTM                                 84.5      84.5   90.6           96.1       51/55
                                                                 Transformer                            84.0      84.0   90.0           96.7       51/55
                                                                 MLP                                    83.5      83.2   88.9           96.5       52/55
                                                                 Single frame                           75.4      75.2   81.4           92.2       48/55
                                                                 Body proportions                       63.1      63.2   67.1           74.9       39/55
                                                                 Clip length                            65.6      65.8   70.9           84.3       42/55
                                                                 Image borders, no player               89.7      89.7   96.6           97.0       50/55

                                           (a) clips                                 (b) players
                         100
                                                                                                                                (a) all subjects                  (b) hall only
true positive rate (%)




                         80                                                                                                                                                                    0.20

                         60
                                                                                                                                                                                               0.15




                                                                                                                                                                                                  mean |weight|
                         40                                                                    image borders
                                                                                               temporal CNN                                                                                    0.10
                         20                                                                    ST-GCN
                                                                                               single frame
                                                                                               body prop.                                                                                      0.05
                          0

                               0      25      50       75      100    0         25       50        75       100                                                                                0.00
                                    false positive rate (%)                 false positive rate (%)

Fig. 5. ROC curves of the group task, (a) over clips and (b) over players,                                          Fig. 6. Mean absolute weight of the border probe per pixel over the five folds,
from held-out probabilities averaged over seeds. The image-border probe never                                       on the mean hall frame of the amateurs, (a) for all subjects and (b) for hall
sees the player.                                                                                                    subjects only. Only the two strips have weights.

                              TABLE X                                                                               not tested. In time, the middle of the clip matters most, where
Border probe restricted to part of its input: five-fold accuracy (%) on
                           the group task.
                                                                                                                    the swing happens, with a peak in eighth 4. Serves depend on
                                                                                                                    earlier moments than smashes, which is consistent with the
                                   Input                    Values        All    Hall only                          toss preceding the hit. For the two volleys no single joint or
                                   Both strips                2,880   89.9            86.9                          window matters much, which fits their low scores: the evidence
                                   Left strip                 1,440   91.1            88.7                          the network has for them is weak and spread out.
                                   Right strip                1,440   90.9            86.1                             The group model is lopsided. For experienced players,
                                   Top third                    960   92.0            89.0
                                   Middle third                 960   85.2            82.2                          occluding the wrists, the elbows or the middle of the clip lowers
                                   Bottom third                 960   90.2            84.8                          the probability of the correct group considerably, whereas for
                                   Greyscale                    960   90.8            84.3                          amateurs no part matters much and some occlusions help. The
                                   Mean colour only               3   51.9            57.7
                                                                                                                    network thus treats “amateur” as the default and looks for
                                                                                                                    particular arm movement to say “experienced”. That movement
   2) The skeleton graph: Within the ST-GCN, the skeleton                                                           may be skill, but the controls below show that it is not the
adjacency is better than none: replacing it with the identity                                                       only thing the group can be read from.
changes stroke accuracy by −3.7 points [−5.4, −2.0]. The                                                               4) Cues for the group that are not strokes: Body proportions
fixed graph is nevertheless restrictive, since a learned offset                                                     alone, which say nothing about any stroke, reach 63.0% on
changes it by +4.4 points [+2.6, +6.1].                                                                             the group task, and the number of frames alone 65.6%. Nine
   3) Joints and moments: Fig. 8 and Fig. 9 show how much the                                                       hand-crafted motion features reach 70.7%. Removing the room
probability of the true class falls when one joint or one eighth                                                    subjects does not lower the accuracy of the ST-GCN: on the
of the clip is occluded (Section IV-F); the models retrained                                                        hall subjects it is 79.8% when trained with everyone and 79.8%
for this analysis reach 80.6% on strokes and 78.7% on the                                                           when trained without the room (balanced accuracy over all
group. For strokes the arms decide. The left wrist matters most                                                     subjects 79.2%, over hall subjects only 78.5%). Skeletons
(17.7 points on average), followed by the other wrist and the                                                       are nevertheless not free of the place. The temporal CNN
elbows, and the temporal CNN agrees on the left wrist. In                                                           recognises the experienced players recorded in the room with
COCO labelling, left and right are those of the player; we did                                                      94.6% recall and those in the hall with 76.4%, and the
not record handedness, and whether the larger weight of one                                                         single-frame model with 83.8% and 68.9%; for the ST-GCN
wrist reflects technique or the reliability of its estimate was                                                     the two are closer (79.1% and 73.4%). The pose estimator

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                              11



                                                                      TABLE XI
                      Per-class F1 score (%) of the stroke networks at the last epoch, pooled over folds and averaged over seeds.

                              Class                        ST-GCN           Adaptive           Bone     Two-stream        TCN    BiLSTM     Transf.    MLP
                              Backhand                       81.6                87.6            83.4      85.4           89.5    86.4        87.0      85.5
                              Forehand                       80.4                87.0            81.5      84.3           88.3    85.0        86.6      86.6
                              Backhand volley                63.2                68.7            62.5      67.9           74.0    72.3        69.8      72.5
                              Forehand volley                63.7                67.7            62.3      67.0           70.5    68.6        74.4      70.6
                              Serve                          88.4                90.0            88.4      90.3           91.6    90.1        88.4      88.8
                              Smash                          72.4                72.5            66.9      72.1           76.8    71.9        70.4      67.7
                              Macro F1                       74.9                78.9            74.2      77.8           81.8    79.1        79.5      78.6


                                                   stroke                                                                              TABLE XII
                                                                                                         Per-class scores of the fixed-graph ST-GCN at the last epoch, pooled
          BH     85            5              9               1              0               0                           over folds and averaged over seeds.

                                                                                                                  Class                  Precision    Recall    F1     Clips
           FH    10            78             2              10              1               0
                                                                                                                  Stroke
                                                                                                                     Backhand             0.787       0.847    0.816    495
                 28            4              63              5              1               0
                                                                                                                     Forehand             0.829       0.780    0.804    495
       BH vol.
                                                                                                                     Backhand volley      0.638       0.626    0.632    165
true




                                                                                                                     Forehand volley      0.618       0.657    0.637    165
       FH vol.   4             26             3              66              0               0                       Serve                0.911       0.859    0.884    495
                                                                                                                     Smash                0.698       0.752    0.724    165
                                                                                                                     Macro average        0.747       0.753    0.749   1980
        Serve    2             1              0               0             86            11                      Group, all subjects
                                                                                                                     Amateur              0.813       0.831    0.822   1116
                                                                                                                     Experienced          0.775       0.753    0.764    864
        Smash    1             1              0               1             21            75                         Macro average        0.794       0.792    0.793   1980
                                                                                                                  Group, hall only
                                                                                                                     Amateur              0.863       0.826    0.844   1116
                 BH            FH           BH vol.        FH vol.         Serve         Smash
                                                                                                                     Experienced          0.688       0.745    0.716    576
                                                  predicted                                                          Macro average        0.775       0.785    0.780   1692
                          group, all                                      group, hall

                                                                                                        of each category, using the mean probabilities of the three
          Am.        83                17           Am.              83                 17
                                                                                                        seeds. They were not chosen by hand.
  true




                                                                                                           1) Strokes: Fig. 11 shows one success and one failure per
                                                                                                        class. The estimated skeletons follow the players closely in the
         Exp.        25                75           Exp.             25                 75
                                                                                                        hall and in the room, including during fast arm movement, so
                                                                                                        most failures are not obvious failures of pose estimation. The
                  Am.                  Exp.                       Am.                   Exp.
                                                                                                        errors are between strokes with similar arm paths: a backhand
                          predicted                                       predicted
                                                                                                        read as a backhand volley, a forehand as a forehand volley, one
Fig. 7. Confusion matrices of the ST-GCN pooled over folds and averaged                                 volley as the other, a forehand volley as a forehand, and serve
over seeds, in row percentages: strokes (top) and group (bottom, all subjects                           and smash for each other, both of which are overhead strokes.
and hall only). BH and FH are backhand and forehand, Am. and Exp. amateur                               The racket, which might separate several of these cases, is not
and experienced.
                                                                                                        part of the skeleton.
                                                                                                           2) Group: Fig. 12 sets the skeleton network beside the
itself behaves differently in the two places: its mean keypoint
                                                                                                        border probe on the same clips. The two can be confidently
confidence is 0.865 for the room recordings and 0.801 and
                                                                                                        right together, or disagree in either direction: the probe is
0.815 for experienced players and amateurs in the hall. The
                                                                                                        correct where the skeleton network assigns an amateur to the
eight room players may differ as players, or camera placement
                                                                                                        experienced group, and the reverse occurs as well. Both report
and estimation quality may show in the coordinates; these data
                                                                                                        high probabilities when wrong, so confidence does not tell the
cannot tell these apart.
                                                                                                        user which to believe. Nothing in the frames shows a viewer
   Fig. 10 shows the same from the side of the players. Of the
                                                                                                        how well the player performs from the background that the
55 players, 47 have most of their clips classified correctly by
                                                                                                        probe relies on.
all six network models shown in rows two to seven, and 3 by
none of them; for 2 of the latter the border probe is right. The
networks therefore agree closely on who is who, whatever their                                          E. Q4: Read-Out Rule, Held-Out Players and Files
architecture.                                                                                              Table XIII reads the same training histories in four ways.
                                                                                                        Choosing the best epoch on the test fold adds 1.4 points on
                                                                                                        strokes, 2.1 on the group task and 3.0 on hall only, compared
D. Qualitative Results                                                                                  with the last epoch. The two rules that do not look at the test
  The examples below were drawn at random, with a fixed                                                 fold stay within about a point of the last epoch. The original
seed, from the correct and from the failed held-out predictions                                         pipeline, whose stored results our re-implementation matches

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                                                                                     12




                                                                            (a) joint occluded                                                                                             (b) eighth of the clip occluded

    Backhand     0      -2      -2      -2      -1         0           -1          7         2        24          4          1      -1       0       -2        -3          -4       1      10      29    50   33   13     4      3
                                                                                                                                                                                                                                                40

    Forehand     2       2       2       1       1         2            2          7         2        28          7          0       0       0       -1        2           1        -1     -3      0     10   14   4      1      -2


    BH volley    -3     -3      -2      -1      -1        -1            4          2         2         8          -1         1       3       3        3        5           5        9      9       9     12   4    7      5      2              20


    FH volley    0       1       2       1       2        -1            2          -3        1         1          0          1       0       3        2        6           3        1      0       -4    -6   -6   1      1      1
                                                                                                                                                                                                                                                0
        Serve    0       1       1       2       1         1           -1          4         6        10         21          0       1       0        0        -1          0        2      7       12    6    6    2      1      1


       Smash     0      -2      -1      -2      -1         1            1         15         -1       19          -3         1       0       2        3        4           3        8      18      21    21   26   26     6      -2
                                                                                                                                                                                                                                                −20

      amateur    -1     -2      -2      -1      -1         0           -1          -5        -7        -6         -7        -1      -2      -1       -4        1           0        -3     -6      -10   -8   -2   -3     -2     -4

                                                                                                                                                                                                                                                −40
  experienced    0       1       0       1       0         0            2         12        14        15         16          4       4       6        8        3           2        7      15      25    27   7    1      1      5


                                                                                                                                                                                    1      2       3     4    5    6      7      8
                nose

                       l eye

                               r eye

                                       l ear

                                               r ear

                                                       l shoulder

                                                                    r shoulder

                                                                                 l elbow

                                                                                           r elbow




                                                                                                                                           l knee

                                                                                                                                                    r knee

                                                                                                                                                             l ankle

                                                                                                                                                                         r ankle
                                                                                                     l wrist

                                                                                                                r wrist

                                                                                                                           l hip

                                                                                                                                   r hip
Fig. 8. Fall in the probability of the true class, in points, when (a) one joint or (b) one eighth of the clip is occluded, for the ST-GCN, by class of the clip.
Rows above the line belong to the stroke model, rows below to the group model. Red means the part supports the correct decision, blue that removing it helps.

         Backhand                    Forehand                         BH volley                                FH volley                                                             TABLE XIV
                                                                                                                                                          Pairs of THETIS RGB files that share at least half of their decoded
                                                                                                                                                                                frames pixel for pixel.

                                                                                                                                                                       File                 File                        Frames        Subject
                                                                                                                                                                       p1_backhand_s1       p50_backhand_s1    80 / 82 different
                                                                                                                                                                       p47_backhand_s2      p47_backhand_s3    63 / 63   same
                                                                                                                                                                       p55_backhand2h_s2    p55_backhand2h_s3 74 / 74    same
                                                                                                                                                                       p55_bslice_s2        p55_bslice_s3      77 / 77   same
                                                                                                                                                                       p55_serflat_s2       p55_serflat_s3     78 / 78   same
                                                                                                                                                                       p8_serflat_s2        p8_serflat_s3      71 / 85   same
                                                                                                                                                                       p13_foreflat_s2      p13_foreflat_s3   109 / 109  same
           Serve                       Smash                             amateur                               experienced                                             p55_foreflat_s2      p55_foreflat_s3    70 / 70   same
                                                                                                                                                                       p4_foreopen_s2       p4_foreopen_s3     72 / 71   same
                                                                                                                                                                       p55_foreopen_s2      p55_foreopen_s3    65 / 65   same
                                                                                                                                                                       p55_fslice_s2        p55_fslice_s3      54 / 54   same
                                                                                                                                                                       p50_fvolley_s1       p50_fvolley_s2     45 / 45   same


                                                                                                                                                          1) Duplicate files: Among 1,980 RGB files with 145,733
                                                                                                                                                       frames, 12 pairs share their frames (Table XIV). In 11
                                                                                                                                                       pairs both files belong to one subject, usually as two
                                                                                                                                                       of the three repetitions. One pair crosses subjects and
                                                                                                                                                       groups: p1_backhand_s1, filed under an amateur, and
Fig. 9. The joint importances of Fig. 8(a) drawn on the mean skeleton. Larger                                                                          p50_backhand_s1, filed under an experienced player, show
and darker joints matter more.                                                                                                                         the same recording made in the room (Fig. 14). In the folds
                                                                                                                                                       used here both subjects are tested together, so no duplicate
                             TABLE XIII                                                                                                                links training and test data; under another split this one would.
 The same training histories of the fixed-graph ST-GCN read in four                                                                                    The duplicates were left in place.
    ways (%, three seeds, mean ± standard deviation over folds).

   Read-out rule                                                Stroke                        Group                       Hall only                    F. Computational Cost
   Last epoch (80)                 79.4 ± 6.4 79.7 ± 5.5 79.8 ± 4.6                                                                                       Table XV gives model sizes and inference times. Pose
   Mean of the last 10 epochs      79.3 ± 6.2 79.9 ± 5.7 79.5 ± 4.8
   Epoch chosen on the other folds 78.3 ± 6.2 79.4 ± 5.6 79.3 ± 4.0
                                                                                                                                                       estimation, at about 0.5 seconds per clip as run here with
   Best epoch on the test fold     80.8 ± 6.2 81.9 ± 5.7 82.8 ± 5.0                                                                                    three processes side by side, dominates the cost by orders of
                                                                                                                                                       magnitude; the classifiers that follow it take milliseconds. The
                                                                                                                                                       border probe needs one small frame and one inner product. A
to within one point, reported 81.7% and 82.4% with the best
                                                                                                                                                       control of this kind costs almost nothing compared with the
epoch, where its own last epoch reads 79.6% and 80.5%.
                                                                                                                                                       model it is meant to check.
   Which players are held out matters more. The seed-averaged
stroke accuracy of single folds runs from 68.4% to 83.8%, and
                                                                                                                                                                                           VII. Discussion
group accuracy from 75.2% to 89.3% (Table XVI). Averaged
over folds, seeds differ far less, with a standard deviation of 1.2                                                                                    A. Answers to the Questions
points on strokes and 0.4 on the group (Table XVII). Fig. 13                                                                                             Q1. Yes. Over all subjects, the edges of one small frame
shows that the curves level off well before the last epoch.                                                                                            predict the group of an unseen player as accurately as the

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                                                                                                                              13



                                                                         amateurs (hall)                                                                                                    experienced (hall)                                          experienced (room)
                                                                                                                                                                                                                                                                                               100
    image borders

        ST-GCN
                                                                                                                                                                                                                                                                                               80
      two-stream

   temporal CNN




                                                                                                                                                                                                                                                                                                    clips correct (%)
                                                                                                                                                                                                                                                                                               60
        BiLSTM

     Transformer
                                                                                                                                                                                                                                                                                               40
            MLP

     single frame
                                                                                                                                                                                                                                                                                               20
 body proportions

       clip length
                                                                                                                                                                                                                                                                                               0
                     1
                         2
                             3
                                 4
                                     5
                                         6
                                             7
                                                 8
                                                     9
                                                         10
                                                              11
                                                                   12
                                                                        13
                                                                             14
                                                                                  15
                                                                                       16
                                                                                            17
                                                                                                 18
                                                                                                      19
                                                                                                           20
                                                                                                                21
                                                                                                                     22
                                                                                                                          23
                                                                                                                               24
                                                                                                                                    25
                                                                                                                                         26
                                                                                                                                              27
                                                                                                                                                   28
                                                                                                                                                        29
                                                                                                                                                             30
                                                                                                                                                                  31
                                                                                                                                                                       32
                                                                                                                                                                            33
                                                                                                                                                                                 34
                                                                                                                                                                                      35
                                                                                                                                                                                           36
                                                                                                                                                                                                37
                                                                                                                                                                                                     38
                                                                                                                                                                                                          39
                                                                                                                                                                                                               40
                                                                                                                                                                                                                    41
                                                                                                                                                                                                                         42
                                                                                                                                                                                                                              43
                                                                                                                                                                                                                                   44
                                                                                                                                                                                                                                        45
                                                                                                                                                                                                                                             46
                                                                                                                                                                                                                                                  55
                                                                                                                                                                                                                                                       47
                                                                                                                                                                                                                                                            48
                                                                                                                                                                                                                                                                 49
                                                                                                                                                                                                                                                                      50
                                                                                                                                                                                                                                                                           51
                                                                                                                                                                                                                                                                                52
                                                                                                                                                                                                                                                                                     53
                                                                                                                                                                                                                                                                                          54
                                                                                                                           subject (THETIS number)


Fig. 10. Share of each player’s clips assigned to the correct group (blue: most correct, red: most wrong), by model or input. Vertical lines separate the three
combinations of group and recording place.

                              TABLE XV                                                                                                           For 2D skeletons the situation is less direct. The background
    Size and inference time on one RTX 5080. Times are medians in                                                                             is not an input, and removing the room subjects did not lower
milliseconds for one clip and for a batch of 256 clips; pose estimation is
     the measured extraction time divided by the number of clips.                                                                             the accuracy of the ST-GCN, although other skeleton models
                                                                                                                                              recognise the room players more readily than the hall players.
       Model                                         Parameters                   1 clip              256 clips                               But the groups also differ in recording sessions, in prior
       ST-GCN                                            433,358                   1.50                          6.5                          demonstration by an instructor [5] and possibly in age, build or
       ST-GCN, learned offset                            435,092                   1.55                          6.5                          clothing, none of which the dataset lets us separate from skill.
       Temporal CNN                                      432,142                   1.06                          1.0
       BiLSTM                                            351,502                   0.48                          1.2
                                                                                                                                              Our own earlier reading of about 80% as skill recognition is
       Transformer                                       312,814                   1.03                          1.6                          therefore withdrawn. What remains is that the network tells
       MLP                                               427,918                   0.25                          0.3                          the two THETIS groups apart.
       Pose estimation, per clip                                  –            459                                   –
       Border probe                                           2,881           <0.01                                  –
                                                                                                                                              C. Relation to Earlier Results
best skeleton model or better, also when no detected person         The stroke accuracies reported here are not comparable
is in them, and they do so by the layout of the surroundings. with the published ones in Table I: we use six merged classes
Within the sports hall the edges still reach 86.9%, although the of 2D skeletons with players held out, while others use 12
margins over the skeleton models there are not clearly different classes, other inputs or splits that do not state whether players
from zero. Q2. Skeleton models recognise the stroke of unseen repeat. Studies on the RGB videos that split by video rather
players with 79.4% to 85.9% accuracy, and on this amount than by player deserve particular care, since the scene and the
of data every graph-free model beats the fixed-graph network. person can then be shared between training and test data, and
Q3. Stroke recognition rests on the motion of the arms in the the dataset contains duplicated recordings. The finding that
middle of the clip. Group accuracy is largely available from a backgrounds carry class information agrees with what has been
single pose, and body proportions and clip length carry part reported for object and action datasets [8], [10], [66]. It differs
of it. Q4. Selecting the epoch on the test fold adds 1–3 points; in one respect: here the leak concerns a property of the person,
the choice of held-out players moves single folds by far more; so holding out people does not remove it.
and the files contain duplicates, one across the two groups.

                                                                                                                                              D. Why the Graph Network Is Not the Strongest
B. What the Group Label Can Support
                                                                                                                                                 The comparison is between particular models of particular
   A high accuracy on the THETIS group does not by itself                                                                                     sizes, trained with settings that were not tuned for any of
show that a model has learned anything about tennis. For                                                                                      them, and it should not be read as a ranking of architectures.
any input that contains the scene, such as the RGB frames, a                                                                                  Within this scope, the fixed adjacency restricts which joints
shortcut is available that matches or exceeds what the skeleton                                                                               a block can combine to neighbouring ones, while the graph-
offered in our experiments. We did not test the depth maps,                                                                                   free models mix all joints from the first layer, and a learned
the silhouettes or the Kinect skeletons of the dataset, and we                                                                                offset recovers part of the difference. With a few thousand clips
did not re-implement earlier studies of expertise on it [6], so                                                                               of 17 joints, a plain model over all coordinates is a strong
we make no claim about their results. They could be checked                                                                                   baseline that work on this dataset should include. Stronger
in the same way, by asking what the input shows when the                                                                                      graph networks with adaptive topology [43], [44], or pretrained
player is taken away.                                                                                                                         motion encoders [49], may well change the order.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                           14




                 true Backhand | predicted Backhand (76%) | p16                                  true Backhand | predicted BH volley (56%) | p42




                  true Forehand | predicted Forehand (98%) | p53                                 true Forehand | predicted FH volley (37%) | p22




                 true BH volley | predicted BH volley (95%) | p3                                 true BH volley | predicted FH volley (58%) | p12




                 true FH volley | predicted FH volley (92%) | p53                                true FH volley | predicted Forehand (84%) | p16




                    true Serve | predicted Serve (100%) | p34                                        true Serve | predicted Smash (91%) | p5




                     true Smash | predicted Smash (95%) | p6                                        true Smash | predicted Serve (98%) | p55




Fig. 11. Stroke predictions of the ST-GCN on unseen players: one correct (left, green) and one failed (right, red) example per class, five frames evenly spaced
through each clip with the estimated skeleton (orange and green: the two sides, blue: head and torso links). Heads are pixelated.

E. Recommendations                                                                  5) include a graph-free baseline next to graph networks.
   For users of THETIS:
   1) do not report the amateur and experienced groups as
      skill recognition without a control of the kind used here;                 For those who build such datasets: record the groups in the
   2) split by subject and publish the folds;                                    same places and sessions, in an interleaved order; store the
   3) remove or group the duplicated files;                                      place and date of every recording; and rate performances, not
   4) report the accuracy after a fixed number of epochs, or                     only people. A background-only model takes seconds to run
      select on data separate from the test players;                             and would have revealed this problem.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                                                      15




                       p31, amateur | skeleton: amateur (100%) | borders: amateur (100%)                       p9, amateur | skeleton: experienced (91%) | borders: amateur (98%)




                     p45, experienced | skeleton: experienced (75%) | borders: amateur (94%)                p53, experienced | skeleton: amateur (99%) | borders: experienced (100%)




Fig. 12. Group predictions on unseen players. Rows: amateur and experienced clips; left (green): the skeleton network is correct; right (red): it is wrong. Titles
give the prediction and probability of the skeleton network and of the border probe for the same clip.

                                                         stroke                                      p1_backhand_s1 (amateur)
               100

               80
accuracy (%)




               60
                                                                                                     p50_backhand_s1 (experienced)
               40                                                                   ST-GCN
                                                                                    single frame
               20
                                                                                    majority class
                0
                                                  group, all subjects
               100                                                                                   Fig. 14. The same recording filed under two people and both groups. Heads
                                                                                                     are pixelated.
accuracy (%)




               80
                                                                                                     validation. One fixed partition into folds was used, and the
                                                                                                     intervals are not corrected for the number of comparisons.
               60                                                                                    Occlusion describes the trained models, not tennis technique,
                                                                                                     and replacing a joint by a mean creates inputs that do not occur
               40                                                                                    naturally. Handedness is not recorded.
                                                   group, hall only
               100
                                                                                                     G. Ethics
accuracy (%)




               80                                                                                      THETIS was recorded to support research, and an audit of
                                                                                                     one of its uses does not diminish that purpose. The frames
               60                                                                                    shown here come from the public videos, with detected heads
                                                                                                     pixelated; they are included because the finding is about what
               40
                                                                                                     the pictures contain. A classifier of these groups should not
                       0        10       20       30       40       50       60       70       80    be used to rank players.
                                                         epoch
                                                                                                     H. Future Work
Fig. 13. Held-out accuracy during training, mean over folds and seeds, for the
ST-GCN (with one standard deviation over folds) and the single-frame control.
                                                                                                        A usable estimate of skill needs ratings of individual swings,
                                                                                                     as in action quality datasets [57], [64], collected so that rating
                                                                                                     and recording conditions are independent. Nearer steps are
F. Limitations
                                                                                                     to apply the same probe to the depth and silhouette data of
   The audit covers one dataset and, of its modalities, the RGB                                      THETIS and to other sport datasets with person-level labels,
videos. The room of each subject was assigned by looking                                             to repeat the model comparison on a larger benchmark, and to
at the images and confirmed by clustering, not taken from                                            add the racket to the skeleton, which the stroke errors suggest
records of the authors. The border probe uses the first frame;                                       would help.
the person check relies on a detector, which can miss a person,
and does not cover rackets or shadows. Why the groups differ                                                                       VIII. Conclusion
within the hall is unknown. The network settings come from                                             We audited the use of THETIS for recognising tennis strokes
a pipeline developed on a split whose subjects reappear in                                           and player groups from video, on unseen players. The group of
the folds, no model was tuned, and there is no nested cross-                                         a player can be predicted from the edges of one video frame

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                             16



with 89.9% accuracy, higher than the best of nine skeleton                         [6] G. Tsatiris, K. Karpouzis, and S. Kollias, “Variance-based shape
models (84.4%) although the margin over that model is not                              descriptors for determining the level of expertise of tennis players,”
                                                                                       in Proc. Int. Conf. Virtual Worlds and Games for Serious Applications
clearly different from zero; within the main hall alone it is                          (VS-Games), 2017, pp. 169–172, doi: 10.1109/vs-games.2017.8056591.
still 86.9%. The group is entangled with how and where the                         [7] R. Geirhos et al., “Shortcut Learning in Deep Neural Networks,”
data were recorded, so accuracy on it should not be reported                           arXiv:2004.07780, 2020.
                                                                                   [8] K. Xiao, L. Engstrom, A. Ilyas, and A. Madry, “Noise or Signal: The
as skill recognition without a control. Stroke recognition does                        Role of Image Backgrounds in Object Recognition,” arXiv:2006.09994,
not share the problem: it is uninformative from the borders,                           2020.
depends on the motion of the arms, and reaches 85.9% with                          [9] S. Beery, G. van Horn, and P. Perona, “Recognition in Terra Incognita,”
                                                                                       in Proc. ECCV, 2018, arXiv:1807.04975.
a small temporal network on skeletons, above the 79.4% of                         [10] J. Choi, C. Gao, J. C. E. Messou, and J.-B. Huang, “Why Can’t I Dance
the graph network. The files also contain duplicated recordings                        in the Mall? Learning to Mitigate Scene Bias in Action Recognition,” in
that a split by video would leak across. A model that sees only                        Proc. NeurIPS, 2019, arXiv:1912.05534.
                                                                                  [11] H. Kataoka, K. Hara, and Y. Satoh, “Human Action Recognition without
what should not matter is a cheap first test for any label that                        Human,” arXiv:1608.07876, 2016.
belongs to a person.                                                              [12] S. Saeb, L. Lonini, A. Jayaraman, D. C. Mohr, and K. P. Kording,
                                                                                       “The need to approximate the use-case in clinical machine learning,”
                                                                                       GigaScience, vol. 6, no. 5, 2017, doi: 10.1093/gigascience/gix019.
                   Data and Code Availability                                     [13] S. Kapoor and A. Narayanan, “Leakage and the Reproducibility Crisis
   The THETIS videos are distributed by their authors at                               in ML-based Science,” arXiv:2207.07048, 2022.
                                                                                  [14] Y.-C. Huang, I.-N. Liao, C.-H. Chen, T.-U. İk, and W.-C. Peng, “TrackNet:
https://github.com/THETIS-dataset/dataset (we used commit                              A Deep Learning Network for Tracking High-speed and Tiny Objects in
2c68a94) and are not redistributed here. The ancillary files of                        Sports Applications,” arXiv:1907.03698, 2019.
this paper contain the training, control and analysis scripts, the                [15] R. Voeikov, N. Falaleev, and R. Baikulov, “TTNet: Real-time temporal
                                                                                       and spatial video analysis of table tennis,” in Proc. CVPR Workshops,
accuracy of every run after every epoch, the class probabilities                       2020, arXiv:2004.09927.
of every clip after the last epoch, and the list of duplicate                     [16] P. Liu and J.-H. Wang, “MonoTrack: Shuttle trajectory reconstruction
files. The scripts import the pose-extraction, data-loading and                        from monocular badminton video,” in Proc. CVPR Workshops, 2022,
                                                                                       arXiv:2204.01899.
network modules of https://github.com/rizalfanex/SkillEye at                      [17] D. Connaghan, P. Kelly, N. E. O’Connor, M. Gaffney, M. Walsh, and
commit 1ed0b50.                                                                        C. O’Mathuna, “Multi-sensor classification of tennis strokes,” in Proc.
                                                                                       IEEE Sensors, 2011, pp. 1437–1440, doi: 10.1109/icsens.2011.6127084.
                                                                                  [18] M. Kos, J. Zenko, D. Vlaj, and I. Kramberger, “Tennis stroke detection
                         Appendix A                                                    and classification using miniature wearable IMU device,” in Proc. Int.
                  Held-Out Subjects and Seeds                                          Conf. Systems, Signals and Image Processing (IWSSIP), 2016, pp. 1–4,
                                                                                       doi: 10.1109/iwssip.2016.7502764.
  Table XVI lists the held-out subjects of each fold, produced                    [19] E. H. Aydin and O. Aydemir, “A Robust Deep Learning Framework
by the split function of the original pipeline with seed 42, and                       for Skill Level Discrimination in Tennis Strokes Using Bilateral IMU
Table XVII gives the results of each seed.                                             Measurements,” Sensors, vol. 26, no. 10, 2026, Art. no. 3273, doi:
                                                                                       10.3390/s26103273.
                                                                                  [20] V. Camomilla, E. Bergamini, S. Fantozzi, and G. Vannozzi, “Trends
                           Appendix B                                                  Supporting the In-Field Use of Wearable Inertial Sensors for Sport
                     Reproducing the Results                                           Performance Evaluation: A Systematic Review,” Sensors, vol. 18, no. 3,
                                                                                       2018, Art. no. 873, doi: 10.3390/s18030873.
   The steps run in this order: the pose estimates are extracted                  [21] K. Katsumi, H. Koda, and N. Kida, “Analysis of Upper-Limb Movement
from the RGB videos; the networks are trained for every fold,                          Characteristics in Tennis Volleys Based on Skill-Level Differences:
                                                                                       Kinematic Features of the Backhand Versus Forehand Volley,” Journal
task and seed; the linear probes and controls are fitted on the                        of Functional Morphology and Kinesiology, vol. 11, no. 2, 2026, Art.
same folds; the files are hashed; the saved models are probed                          no. 203, doi: 10.3390/jfmk11020203.
by occlusion; and one script writes every number, table and                       [22] C. Varia, G. Tsatiris, K. Karpouzis, and S. Kollias, “A Refined 3D Dataset
                                                                                       for the Analysis of Player Actions in Exertion Games,” in Proc. IEEE
figure of this paper from the stored outputs. The ancillary                            Conf. Computational Intelligence and Games (CIG), 2018, pp. 1–4, doi:
files contain these scripts and the per-run results, so that the                       10.1109/cig.2018.8490458.
tables can be rebuilt without retraining. Training depends on                     [23] S. V. Mora and W. J. Knottenbelt, “Deep Learning for Domain-Specific
                                                                                       Action Recognition in Tennis,” in Proc. CVPR Workshops, 2017, pp.
the graphics hardware in its last digits; the logistic regressions                     170–178, doi: 10.1109/cvprw.2017.27.
are deterministic.                                                                [24] J. Cai and X. Tang, “RGB Video Based Tennis Action Recognition Using
                                                                                       a Deep Historical Long Short-Term Memory,” arXiv:1808.00845, 2018.
                               References                                         [25] E. Hovad, T. Hougaard-Jensen, and L. K. H. Clemmensen, “Classification
                                                                                       of Tennis Actions Using Deep Learning,” arXiv:2402.02545, 2024.
 [1] G. Thomas, R. Gade, T. B. Moeslund, P. Carr, and A. Hilton, “Computer        [26] M. Gao and B. Ju, “Attention-enhanced gated recurrent unit for action
     vision for sports: Current applications and research topics,” Computer            recognition in tennis,” PeerJ Computer Science, vol. 10, 2024, Art. no.
     Vision and Image Understanding, vol. 159, 2017, pp. 3–18, doi: 10.1016/           e1804, doi: 10.7717/peerj-cs.1804.
     j.cviu.2017.04.011.                                                          [27] P. Powroznik, M. Skublewska-Paszkowska, K. Dziedzic, and M. Barszcz,
 [2] B. T. Naik, M. F. Hashmi, and N. D. Bokde, “A Comprehensive Review                “Feature Fusion Graph Consecutive-Attention Network for Skeleton-Based
     of Computer Vision in Sports: Open Issues, Future Trends and Research             Tennis Action Recognition,” Applied Sciences, vol. 15, no. 10, 2025,
     Directions,” Applied Sciences, vol. 12, no. 9, 2022, Art. no. 4429, doi:          Art. no. 5320, doi: 10.3390/app15105320.
     10.3390/app12094429.                                                         [28] A. Dashore, A. Anumala, E. Hui, and O. Yang, “Talking Tennis:
 [3] K. Host and M. Ivašić-Kos, “An overview of Human Action Recognition               Language Feedback from 3D Biomechanical Action Recognition,”
     in sports based on Computer Vision,” Heliyon, vol. 8, no. 6, 2022, Art.           arXiv:2510.03921, 2025.
     no. e09633, doi: 10.1016/j.heliyon.2022.e09633.                              [29] Z. Cao, G. Hidalgo, T. Simon, S.-E. Wei, and Y. Sheikh, “OpenPose:
 [4] B. Elliott, “Biomechanics and tennis,” British Journal of Sports Medicine,        Realtime Multi-Person 2D Pose Estimation using Part Affinity Fields,”
     vol. 40, no. 5, 2006, pp. 392–396, doi: 10.1136/bjsm.2005.023150.                 arXiv:1812.08008, 2018.
 [5] S. Gourgari, G. Goudelis, K. Karpouzis, and S. Kollias, “THETIS: Three       [30] B. Xiao, H. Wu, and Y. Wei, “Simple Baselines for Human Pose
     Dimensional Tennis Shots a Human Action Dataset,” in Proc. CVPR                   Estimation and Tracking,” in Proc. ECCV, 2018, arXiv:1804.06208.
     Workshops, 2013, pp. 676–681, doi: 10.1109/cvprw.2013.102.                   [31] K. Sun, B. Xiao, D. Liu, and J. Wang, “Deep High-Resolution Repre-

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER                                                                             17



                                                              TABLE XVI
Held-out subjects (THETIS numbering) of each fold and the accuracy (%) of the fixed-graph ST-GCN, three-seed mean. Hall only removes the
                                    eight subjects recorded in the room from training and test data.

                         Fold    Amateurs                    Experienced, hall     Experienced, room     Stroke        Group       Hall only
                          1      5, 7, 8, 10, 22, 23, 28     33, 42                49, 53, 54             68.4         75.2          77.0
                          2      2, 11, 16, 17, 27, 30       36, 37, 39, 46        52                     79.3         78.3          78.5
                          3      3, 6, 15, 19, 24, 25        34, 40, 45, 55        47                     81.7         77.4          76.1
                          4      13, 14, 18, 26, 29, 31      32, 41, 43, 44        48                     83.8         89.3          87.7
                          5      1, 4, 9, 12, 20, 21         35, 38                50, 51                 83.7         78.5          79.5


                                                                 TABLE XVII
                           Accuracy (%) of every network variant for each of the three seeds, mean over the five folds.

                                                                      Stroke                    Group             Group, hall only
                           Model or input                        0       1        2       0       1       2        0           1       2
                           ST-GCN, fixed skeleton graph        80.7    78.4      79.0   79.3    80.0    79.8      78.6    81.0       79.7
                           Learned graph offset added          83.8    83.6      83.6   83.7    81.7    83.8      79.4    81.2       80.8
                           Identity adjacency                  73.4    77.3      75.9   76.6    76.8    76.6      77.8    81.2       78.7
                           ST-GCN on bone vectors              79.2    79.8      79.5   80.7    79.1    79.6      81.1    82.3       81.1
                           Temporal CNN, no graph              86.1    85.4      86.1   83.9    83.6    83.7      82.5    83.1       83.7
                           BiLSTM, two layers                  83.8    82.9      82.9   84.1    84.6    84.5      82.7    83.1       83.4
                           Temporal Transformer                82.5    83.5      84.2   85.2    83.1    83.8      82.6    82.5       80.9
                           MLP on the flattened clip           83.4    82.6      82.4   84.5    83.2    82.8      83.0    83.2       82.6
                           Positions only (no velocity)        78.7    78.1      79.6   79.7    79.7    78.0      79.9    81.5       79.4
                           No augmentation                     72.2    73.8      74.1   79.7    77.5    79.0      79.4    80.6       80.2
                           Single frame                        55.7    54.4      57.1   75.5    75.2    75.5      76.3    76.1       75.5
                           Shuffled frames, positions only     69.6    70.1      70.2   75.4    76.2    75.2      78.1    76.8       77.4
                           Permuted labels                     14.3    14.8      19.1   52.4    50.2    47.6      51.7    61.2       55.8


     sentation Learning for Human Pose Estimation,” in Proc. CVPR, 2019,           [47] H.-G. Chi, M. H. Ha, S. Chi, S. W. Lee, Q. Huang, and K. Ramani,
     arXiv:1902.09212.                                                                  “InfoGCN: Representation Learning for Human Skeleton-based Action
[32] Y. Xu, J. Zhang, Q. Zhang, and D. Tao, “ViTPose: Simple Vision                     Recognition,” in Proc. CVPR, 2022, pp. 20154–20164, doi: 10.1109/
     Transformer Baselines for Human Pose Estimation,” in Proc. NeurIPS,                cvpr52688.2022.01955.
     2022, arXiv:2204.12484.                                                       [48] H. Duan, Y. Zhao, K. Chen, D. Lin, and B. Dai, “Revisiting Skeleton-
[33] V. Bazarevsky, I. Grishchenko, K. Raveendran, T. Zhu, F. Zhang, and                based Action Recognition,” in Proc. CVPR, 2022, arXiv:2104.13586.
     M. Grundmann, “BlazePose: On-device Real-time Body Pose tracking,”            [49] W. Zhu, X. Ma, Z. Liu, L. Liu, W. Wu, and Y. Wang, “MotionBERT:
     in CVPR Workshop on Computer Vision for Augmented and Virtual                      A Unified Perspective on Learning Human Motion Representations,” in
     Reality, 2020, arXiv:2006.10204.                                                   Proc. ICCV, 2023, arXiv:2210.06551.
[34] T. Jiang et al., “RTMPose: Real-Time Multi-Person Pose Estimation             [50] A. Vaswani et al., “Attention Is All You Need,” arXiv:1706.03762, 2017.
     based on MMPose,” arXiv:2303.07399, 2023.                                     [51] A. Shahroudy, J. Liu, T.-T. Ng, and G. Wang, “NTU RGB+D: A Large
[35] Y. Li et al., “SimCC: a Simple Coordinate Classification Perspective for           Scale Dataset for 3D Human Activity Analysis,” arXiv:1604.02808, 2016.
     Human Pose Estimation,” arXiv:2107.03332, 2021.                               [52] J. Liu, A. Shahroudy, M. Perez, G. Wang, L.-Y. Duan, and A. C. Kot,
[36] T.-Y. Lin et al., “Microsoft COCO: Common Objects in Context,”                     “NTU RGB+D 120: A Large-Scale Benchmark for 3D Human Activity
     arXiv:1405.0312, 2014.                                                             Understanding,” arXiv:1905.04757, 2019.
[37] A. Bewley, Z. Ge, L. Ott, F. Ramos, and B. Upcroft, “Simple Online            [53] W. Kay et al., “The Kinetics Human Action Video Dataset,”
     and Realtime Tracking,” in Proc. ICIP, 2016, arXiv:1602.00763.                     arXiv:1705.06950, 2017.
[38] Y. Zhang et al., “ByteTrack: Multi-Object Tracking by Associating Every       [54] M. Skublewska-Paszkowska, P. Powroznik, and E. Lukasik, “Learning
     Detection Box,” arXiv:2110.06864, 2021.                                            Three Dimensional Tennis Shots Using Graph Convolutional Networks,”
[39] S. Hochreiter and J. Schmidhuber, “Long Short-Term Memory,” Neural                 Sensors, vol. 20, no. 21, 2020, Art. no. 6094, doi: 10.3390/s20216094.
     Computation, vol. 9, no. 8, 1997, pp. 1735–1780, doi: 10.1162/neco.           [55] H. Pirsiavash, C. Vondrick, and A. Torralba, “Assessing the Quality
     1997.9.8.1735.                                                                     of Actions,” in Proc. ECCV, LNCS, 2014, pp. 556–571, doi: 10.1007/
[40] C. Li, Q. Zhong, D. Xie, and S. Pu, “Co-occurrence Feature Learning                978-3-319-10599-4_36.
     from Skeleton Data for Action Recognition and Detection with Hierar-          [56] P. Parmar and B. T. Morris, “Learning To Score Olympic Events,” in
     chical Aggregation,” in Proc. IJCAI, 2018, arXiv:1804.06055.                       Proc. CVPR Workshops, 2017, arXiv:1611.05125.
[41] T. N. Kipf and M. Welling, “Semi-Supervised Classification with Graph         [57] P. Parmar and B. T. Morris, “What and How Well You Performed? A
     Convolutional Networks,” in Proc. ICLR, 2017, arXiv:1609.02907.                    Multitask Learning Approach to Action Quality Assessment,” in Proc.
[42] S. Yan, Y. Xiong, and D. Lin, “Spatial Temporal Graph Convolutional                CVPR, 2019, arXiv:1904.04346.
     Networks for Skeleton-Based Action Recognition,” in Proc. AAAI, 2018,         [58] Y. Tang et al., “Uncertainty-aware Score Distribution Learning for Action
     arXiv:1801.07455.                                                                  Quality Assessment,” in Proc. CVPR, 2020, arXiv:2006.07665.
[43] L. Shi, Y. Zhang, J. Cheng, and H. Lu, “Two-Stream Adaptive Graph             [59] X. Yu, Y. Rao, W. Zhao, J. Lu, and J. Zhou, “Group-aware Contrastive
     Convolutional Networks for Skeleton-Based Action Recognition,” in Proc.            Regression for Action Quality Assessment,” in Proc. ICCV, 2021,
     CVPR, 2019, pp. 12026–12035, arXiv:1805.07694.                                     arXiv:2108.07797.
[44] Y. Chen, Z. Zhang, C. Yuan, B. Li, Y. Deng, and W. Hu, “Channel-
     wise Topology Refinement Graph Convolution for Skeleton-Based Action
     Recognition,” in Proc. ICCV, 2021, arXiv:2107.12213.
[45] L. Shi, Y. Zhang, J. Cheng, and H. Lu, “Skeleton-Based Action
     Recognition With Directed Graph Neural Networks,” in Proc. CVPR,
     2019, pp. 7904–7913, doi: 10.1109/cvpr.2019.00810.
[46] Z. Liu, H. Zhang, Z. Chen, Z. Wang, and W. Ouyang, “Disentangling and
     Unifying Graph Convolutions for Skeleton-Based Action Recognition,”
     in Proc. CVPR, 2020, arXiv:2003.14111.

FAUZAN et al.: PREDICTING A TENNIS PLAYER’S SKILL LEVEL WITHOUT SEEING THE PLAYER   18



[60] J.-H. Pan, J. Gao, and W.-S. Zheng, “Action Assessment by Joint Relation
     Graphs,” in Proc. ICCV, 2019, pp. 6330–6339, doi: 10.1109/iccv.2019.
     00643.
[61] H. Doughty, D. Damen, and W. Mayol-Cuevas, “Who’s Better? Who’s
     Best? Pairwise Deep Ranking for Skill Determination,” in Proc. CVPR,
     2018, arXiv:1703.09913.
[62] H. Doughty, W. Mayol-Cuevas, and D. Damen, “The Pros and Cons:
     Rank-aware Temporal Attention for Skill Determination in Long Videos,”
     in Proc. CVPR, 2019, arXiv:1812.05538.
[63] D. Shao, Y. Zhao, B. Dai, and D. Lin, “FineGym: A Hierarchical Video
     Dataset for Fine-grained Action Understanding,” in Proc. CVPR, 2020,
     arXiv:2004.06704.
[64] J. Xu, Y. Rao, X. Yu, G. Chen, J. Zhou, and J. Lu, “FineDiving: A
     Fine-grained Dataset for Procedure-aware Action Quality Assessment,”
     in Proc. CVPR, 2022, arXiv:2204.03646.
[65] A. Torralba and A. A. Efros, “Unbiased look at dataset bias,” in Proc.
     CVPR, 2011, pp. 1521–1528, doi: 10.1109/cvpr.2011.5995347.
[66] Y. Li, Y. Li, and N. Vasconcelos, “RESOUND: Towards Action
     Recognition Without Representation Bias,” in Proc. ECCV, LNCS, 2018,
     pp. 520–535, doi: 10.1007/978-3-030-01231-1_32.
[67] P. Weinzaepfel and G. Rogez, “Mimetics: Towards Understanding Human
     Actions Out of Context,” arXiv:1912.07249, 2019.
[68] Y. Li and N. Vasconcelos, “REPAIR: Removing Representation Bias by
     Dataset Resampling,” in Proc. CVPR, 2019, arXiv:1904.07911.
[69] A. J. DeGrave, J. D. Janizek, and S.-I. Lee, “AI for radiographic COVID-
     19 detection selects shortcuts over signal,” Nat. Mach. Intell., vol. 3, no.
     7, 2021, pp. 610–619, doi: 10.1038/s42256-021-00338-7.
[70] T. Gebru et al., “Datasheets for Datasets,” Commun. ACM, 2021,
     arXiv:1803.09010.
[71] S. H. Hurlbert, “Pseudoreplication and the Design of Ecological Field
     Experiments,” Ecological Monographs, vol. 54, no. 2, 1984, pp. 187–211,
     doi: 10.2307/1942661.
[72] Y. Bengio and Y. Grandvalet, “No Unbiased Estimator of the Variance of
     K-Fold Cross-Validation,” J. Mach. Learn. Res., vol. 5, pp. 1089–1105,
     2004.
[73] G. Varoquaux, “Cross-validation failure: small sample sizes lead to large
     error bars,” arXiv:1706.07581, 2017.
[74] X. Bouthillier et al., “Accounting for Variance in Machine Learning
     Benchmarks,” arXiv:2103.03098, 2021.
[75] G. C. Cawley and N. L. C. Talbot, “On Over-fitting in Model Selection
     and Subsequent Selection Bias in Performance Evaluation,” J. Mach.
     Learn. Res., vol. 11, pp. 2079–2107, 2010.
[76] S. Varma and R. Simon, “Bias in error estimation when using cross-
     validation for model selection,” BMC Bioinformatics, vol. 7, no. 1, 2006,
     doi: 10.1186/1471-2105-7-91.
[77] B. Recht, R. Roelofs, L. Schmidt, and V. Shankar, “Do ImageNet
     Classifiers Generalize to ImageNet?,” arXiv:1902.10811, 2019.
[78] K. Musgrave, S. Belongie, and S.-N. Lim, “A Metric Learning Reality
     Check,” arXiv:2003.08505, 2020.
[79] Z. Ge, S. Liu, F. Wang, Z. Li, and J. Sun, “YOLOX: Exceeding YOLO
     Series in 2021,” arXiv:2107.08430, 2021.
[80] S. Ioffe and C. Szegedy, “Batch Normalization: Accelerating Deep Net-
     work Training by Reducing Internal Covariate Shift,” arXiv:1502.03167,
     2015.
[81] K. He, X. Zhang, S. Ren, and J. Sun, “Deep Residual Learning for Image
     Recognition,” arXiv:1512.03385, 2015.
[82] M. D. Zeiler and R. Fergus, “Visualizing and Understanding Convolu-
     tional Networks,” arXiv:1311.2901, 2013.
[83] A. Paszke et al., “PyTorch: An Imperative Style, High-Performance Deep
     Learning Library,” in Proc. NeurIPS, 2019, arXiv:1912.01703.
[84] D. P. Kingma and J. Ba, “Adam: A Method for Stochastic Optimization,”
     in Proc. ICLR, 2015, arXiv:1412.6980.
[85] I. Loshchilov and F. Hutter, “SGDR: Stochastic Gradient Descent with
     Warm Restarts,” in Proc. ICLR, 2017, arXiv:1608.03983.
[86] Y. Cui, M. Jia, T.-Y. Lin, Y. Song, and S. Belongie, “Class-Balanced
     Loss Based on Effective Number of Samples,” arXiv:1901.05555, 2019.
[87] T. Fawcett, “An introduction to ROC analysis,” Pattern Recognition
     Letters, vol. 27, no. 8, 2006, pp. 861–874, doi: 10.1016/j.patrec.2005.10.
     010.

