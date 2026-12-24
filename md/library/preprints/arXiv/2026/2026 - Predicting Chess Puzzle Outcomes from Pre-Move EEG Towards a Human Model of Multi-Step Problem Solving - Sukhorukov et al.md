<!-- source: library/preprints/arXiv/2026/2026 - Predicting Chess Puzzle Outcomes from Pre-Move EEG Towards a Human Model of Multi-Step Problem Solving - Sukhorukov et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.39227 -->
<!-- authors: Vladislav Sukhorukov, Gang Li -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-24; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Predicting Chess Puzzle Outcomes from Pre-Move EEG: Towards a Human Model of Multi-Step Problem Solving

                                         ARXIV PREPRINT                                                                                                                                1




                                           Predicting Chess Puzzle Outcomes from Pre-Move
                                             EEG: Towards a Human Model of Multi-Step
                                                           Problem Solving
                                                                                           Vladislav Sukhorukov             and Gang Li



                                            Abstract—Understanding and predicting human performance                     players. The result would be the development of chunk theory,
                                         during complex multi-step tasks remains a challenge for human-                 which suggests that the main advantage of expert players
arXiv:2612.39227v1 [cs.HC] 23 Dec 2026




                                         computer interaction. Chess provides a contained environment                   is their ability to rapidly recognize patterns due to a larger
                                         for investigating multi-step cognition, supported by prior the-
                                         ories of expertise and pattern recognition. Using pre-move                     long-term memory of the game. These patterns are in the
                                         EEG data from 21 participants completing 23 chess puzzles,                     form of “chunks” of different combinations of chess pieces.
                                         our research extends previous chess expertise classification by                More recently, both resting and task state magnetic resonance
                                         developing an EEG-based model predicting individual puzzle                     imaging (MRI) and electroencephalogram (EEG) were used to
                                         outcomes, whilst incorporating intermediate-level players who                  investigate differences between players of varying skill levels.
                                         blur separation boundaries, providing a more realistic analytical
                                         challenge. Two prediction models were developed: a Puzzle-                     MRI-based methods showed little difference in the overall
                                         agnostic model, achieving 70.7% accuracy, and a Puzzle-informed                brain structure of players. Instead, expert players exhibited
                                         model incorporating encoded puzzle features, achieving 73.5%.                  increased regional brain activation, notably in the fusiform
                                         The importance of specific EEG patterns was defined by the                     face area (FFA) [4]. Likewise, recent EEG studies [5], [6] have
                                         novel combination of minimum redundancy maximum relevance,                     demonstrated distinct activation patterns between expert and
                                         generalized linear mixed models (GLMM), and SHAP contribu-
                                         tion analysis. While GLMM identified F3 and F4 as individu-                    novice players at specific electrodes. Moreover, activations in
                                         ally significant, contribution-based analyses revealed a broader               the theta frequency band (4Hz to 8Hz) have been highlighted
                                         distribution of important features, with a strong preference for               by [7]–[9] to increase in higher-skilled players. Nevertheless,
                                         T7-alpha activity. Furthermore, our proposed Difference features,              there is no clear consensus regarding which electrodes and
                                         representing changes between resting and task states, consistently             frequency bands are more strongly associated with chess
                                         outperformed Task-only features. The identified EEG patterns
                                         were interpreted alongside established chess theories to create                performance. This absence stemming from the wide range of
                                         a two-stage human model of puzzle-solving success, providing                   electrode positions cited as significant by various studies.
                                         the foundation for a generalisable human model of multi-step                      Leveraging these previously identified differences as fea-
                                         cognition. Thereby, supporting future adaptive human-computer                  tures, prior studies have developed machine learning models
                                         interaction systems capable of anticipating errors, automatic                  to classify a participant’s chess skill level. These approaches
                                         skill assessment and neurofeedback-enhanced performance.
                                         Data and code are available at https://github.com/Vlversus/                    have demonstrated strong classification performance using a
                                         Predicting-Chess-Puzzle-Outcomes-from-Pre-Move-EEG.                            combination of eye-tracking and body posture features, achiev-
                                                                                                                        ing accuracies up to 90.0% [10] and using MRI-only feature
                                           Index Terms—Chess, Electroencephalography (EEG), SHAP
                                         Analysis, Machine Learning, Multi-step Cognition, Cognitive                    features achieving accuracies of 85.5% [11]. On the other
                                         Neuroscience, Human modelling                                                  hand, although EEG-based features have proven to be effective
                                                                                                                        in classification models for game-related tasks focusing on
                                                                                                                        reaction speed [12]–[14], there have yet to be comparable
                                                                   I. I NTRODUCTION
                                                                                                                        efforts for chess. Accordingly, the focus of our study is to

                                         D     URING its long existence, Chess has been the subject
                                               of much prior research, as it provides a contained
                                         environment for examining the multi-step thought process
                                                                                                                        address this gap in literature.


                                         and pattern recognition. One of the most common topics                         A. Motivation
                                         of examination is what separates experts from novice chess                        EEG has already showcased its classification power in
                                         players. Often credited as the first systematic investigation                  distinguishing experts and novices in other domains. This is
                                         into chess expertise, the study presented by Adriaan D. de                     driven by EEG’s unique ability to provide a middle ground
                                         Groot in [1] suggests that the key difference between expert                   between the accessibility of eye tracking and the theoretical
                                         and novice players is the ability to recall/reconstruct previous               depth of MRI-based methods. In addition, recent advances
                                         games rather than any cognitive superiority. This idea would                   have increased the portability of EEG [15], [16] and its
                                         be expanded upon by Eyal M. Reingold in [2], [3] using                         integration in virtual reality (VR) setups [17], [18]. Hence,
                                         eye tracking as a means of peering into the minds of chess                     we aim to apply EEG-based inference to chess, using it
                                                                                                                        as a medium to investigate pattern recognition, recall, and
                                           V. Sukhorukov and G. Li are with the University of Bath, Bath, UK (e-mail:
                                         vs814@bath.ac.uk; gl755@bath.ac.uk).                                           multi-step decision making. Thereby, building up a human
                                           Corresponding author: Gang Li.                                               model which can be used for advances in human-computer

ARXIV PREPRINT                                                                                                                       2



interaction. For example, the development of automatic skill           •   RQ2: Which EEG patterns represent the most important
assessment based on brain activity during sample tasks, mak-               difference across participants of varying skill level?
ing use of VR simulations, allowing for easier creation, control        The importance of individual features will be defined by the
and distribution. Recent studies have begun testing the feasi-       novel combination of a per-channel, per-frequency generalized
bility of skill classification on occupational tasks, including      linear mixed model (GLMM) significance analysis and a
air traffic control using eye tracking [19] and computer-aided       model post-hoc SHAP contribution analysis [23]. Afterwards,
design (CAD) modelling using EEG [20]. Moreover, portable            important individual feature would be compounded to form
EEG predictions can help anticipate errors in tasks, informing       representative EEG patterns.
behaviour and decision-making in real-time. Steps toward                • RQ3: Can EEG patterns be combined with established
this objective were taken by [21], [22], focusing on precise               theories of chess expertise to construct a human model
mouse/cursor-based movements. Overall, a greater understand-               of multi-step puzzle solving?
ing of deep thought patterns allows for the expansion of the
above topics into more complex real-world applications.              Answering this research question would require linking sig-
   The secondary aim of our research is to compare which of          nificant EEG patterns to prior ideas of visual span and chunk
the previously identified EEG differences/features are the most      theory using neuroscientific literature to form an applicable
significant. Therefore, by consolidating previous research, we       human model.
hope to further relate EEG differences to established ideas
such as chunk theory, providing a stronger foundation for                              II. L ITERATURE R EVIEW
future related work in chess. Moreover, this process can lead to     A. Investigations into Chess
a more generalizable framework, allowing consolidated EEG
findings from chess research to be more readily applied to              The question of what separates expert and novice chess
EEG investigations in other multi-step cognitive domains. This       players has a long history of academic investigation. One
process will be compounded by the use of a low-channel               of the earliest and most influential studies was conducted
device in data collection, further supporting integration with       by Adriaan D. de Groot [1]. The study consisted of two
consumer-level hardware.                                             experiments:
                                                                        • Participants were asked to think aloud when searching
B. Research Scope                                                          for the best move in a given chess position.
   Due to the wide scope presented by an entire chess game,             • Participants were asked to reconstruct a chess position
a common abstraction used in literature is ”N -Move Check-                 after viewing it for 5 seconds
mate” puzzles, in which participants are asked to perform a             The experiments found little difference in cognitive ability
checkmate of length N moves from the given position. The use         between experts and novices, with both groups exhibiting
of puzzles allows for efficient data collection and provides a       remarkably similar thought processes and search depth. The
clear goal for participants, particularly important for beginners.   primary difference was the expert’s ability to easily reconstruct
Meanwhile, preserving the potential for deep thought and             a chess position from memory. This finding later became the
recognition analysis. Furthermore, by controlling the value of       foundation for future theories on chess cognition. The study
N we can easily adjust the difficulty of the task, allowing for      did contain one significant limitation. It relied on the player’s
universal evaluation of all skill levels. Therefore, we aim to       ability to accurately describe their thought process. Therefore,
create a machine learning model which predicts puzzle out-           more rigorous method was needed to peer into the minds
come (defined as a binary 0/1 for the unsuccessful/successful        of chess players. Following Alfred L. Yarbus’ work on eye
solving of a puzzle) based on EEG signals recorded before            movements [24], eye tracking emerged as a powerful tool for
the participant attempts their first move. Note, although the        investigating cognitive processes.
prediction of puzzle outcome is not directly the classification         Applying eye tracking analysis to chess, the studies con-
of categorical skill, the metrics would be highly correlated.        ducted in [25], [26] concluded that chess experts tended to
Moreover, the use of puzzle outcome rather than hard skill           focus on more relevant areas of the board, in addition to
classes such as ”Novice” or ”Expert” allows for greater inter-       requiring fewer fixations. Reingold et al. [2], [3] expanded
polation, leaving room for intermediate players. This approach       these findings by analysing fixation patterns, gaze locations,
also relies less on skill bracket definitions, which are difficult   and scan paths across players of varying skill. The conclusions
to establish and distinguish in lower-end skill sets. Finally, by    from these studies led to the creation of chunk theory as an
focusing on per-task prediction rather than classification, our      explanation for the difference between players. Chunk theory
results support a wider range of potential future applications.      suggests that the main advantage of expert players is their
   Accordingly, we can define the following research ques-           ability to rapidly recognize patterns due to a larger long-
tions:                                                               term memory of the game. These patterns are in the form
   • RQ1: Can EEG signals anticipate success or failure in           of “chunks” of different combinations of pieces of chess.
     complex multi-step tasks, ahead of behavioural indica-          Furthermore, expert players displayed a larger visual span,
     tors?                                                           which is defined as the number of squares perceived per
This would be accomplished by the creation of a prediction           fixation. Allowing experts to process patterns on the board
model using interpretable feature extraction and evaluation          faster than novice players, who tend to fixate on individual
across numerous feature sets.                                        pieces. Therefore, the combination of memorized chunks and

ARXIV PREPRINT                                                                                                                     3



larger visual span allows experts to make more accurate moves       in the middle part of the collateral sulci. A year later, Merim
in shorter time frames.                                             Bilalić et al would examine the role of the fusiform face area
   The demonstrated link between eye movement and the               (FFA) in chess recognition [4]. The study found that FFA had
player’s thought process was applied in machine learning            higher activations in expert players in both random and real
models. Guntz et al. [10] used eye-tracking features alongside      chess positions, suggesting that FFA is not only responsible
emotion and body posture for chess skill classification. The        for face recognition but has a more general familiar structure
proposed Support Vector Machine (SVM) model achieved up             recognition property.
to 90% accuracy with all feature sets. However, when relying           Limei Song et al utilized resting-state fMRI to perform
solely on eye-tracking features, accuracy dropped to 62.0%.         hub analysis (examination of highly connected brain regions)
This was later improved by [27], who developed chess-specific       on chess players with varying skill levels [31]. The findings
eye-tracking features based on chunk theory, achieving 89.1%        confirmed a higher functional connectivity strength in the
accuracy for chess puzzle outcome classification. Highlighting      right posterior fusiform gyrus. Moreover, there was increased
the substantial improvement achievable through the incorpo-         connectivity between the right posterior fusiform gyrus and
ration of deeper theory-based features.                             both visuospatial attention and sensorimotor networks in ex-
   Although eye tracking features have shown their effec-           pert chess players. In later work, Limei Song et al [11]
tiveness, brain-related features stemming from structural and       presented research suggesting that chess experts demonstrate
activation differences could offer greater insight into the root    significantly increased functional connectivity in the anterior
cause of what separates expert and novice players. Acting as a      middle temporal gyrus (aMTG) and primary visual cortex
cause and combination of former surface level features such as      (V1), which offers an explanation for the larger visual span
emotion, body posture and eye movements. Furthermore, brain         of expert players. Using these distinctions, the researchers
activity offers an opportunity to evaluate whether established      were able to build a SVM-based classifier between expert and
theories, such as chunk theory and visual span, are reflected       novice players, achieving an accuracy of 85.5%.
in activation patterns within regions associated with long-term        2) EEG-based Difference: Besides MRI-related methods,
memory, pattern recognition, and visual processing.                 electroencephalogram (EEG) also showcased its capability
                                                                    in investigating chess player differences. Researchers in [5]
                                                                    conducted a study comparing task-state EEG signals between
B. Structural and activation differences of the brain               a beginner and an experienced group of players answering
   1) MRI-based Difference: To investigate the neural basis         yes/no questions about a given chess position. Each position
of chess expertise, researchers began using neuroimaging            had a total of 5 questions related to: (i) Object recognition,
techniques, particularly magnetic resonance imaging (MRI).          (ii) Check, (iii) Checkmate, (iv) Checkmate in one move
The authors of [28] explored the brain structural difference        and (v) Piece movement. Afterwards, they employed a low-
between expert chess players and a control group. Resting-          resolution brain electromagnetic tomography (Loreta) on EEG
state MRI combined with voxel-based morphometry identified          data to localize neuronal generators in a 3D map, allowing for
only two main structural differences. Firstly, chess players        accurate visualizations of brain activity. Note, only EEG data
have reduced gray matter volume and cortical thickness in           from the last two seconds before the participant’s answer was
the occipito temporal junction (OBJ). Secondly, chess players       used. The largest differences were observed in two main areas:
demonstrated increased mean diffusivity within two clusters of         1) Beginners showed high activity in F7, T7, P7, O1,
the left superior longitudinal fasciculus (LSF). These findings            O2, and T6, whereas experienced player’s activity was
are consistent with [29], who also reported reduced caudate                largely restricted to P7, O2 and Oz.
nucleus volume in expert players. However, these structural            2) Experienced players showed greater relative activity in
variations are highly dependent on other factors such as                   the left hemisphere (F3 and F7), while beginners showed
age and general cognitive engagement/use. Moreover, it is                  greater right hemisphere activity (F4 and F8).
uncertain if these differences come as a cause of better            Electrode positions are reported according to the updated 10-
performance or a consequence of extensive experience with           20 system [32].
the game. The latter interpretation is consistent with chunk           Santos Villafaina et al compared rapid (15-minute game)
theory, which attributes expertise to recall from accumulated       and lightning chess (1-minute game), finding increased pos-
long-term knowledge. Therefore, a greater and more concrete         terior theta power (4–8 Hz) under time pressure [7]. This
contrast between chess players could be displayed in brain          suggests that quick recognition of chess pieces as described by
activations rather than structural differences.                     chunk theory, and prompted by the time pressure, is linked to
   Combining task-state eye tracking and MRI brain activation       posterior theta activity. Moreover, frontal regions were shown
data, Merim Bilalić et al conducted a study involving partici-     to have increased activations when more time was given to
pants determining whether four bishops are present in a given       make a decision. The significance of theta power was also
chess position [30]. The chess positions were either randomly       noticed in [8] when investigating EEG signals of chess players
generated or taken from real games. The results showed that         with increasing opponent difficulty. The findings suggested
expert player’s advantage was limited to real chess positions.      that although the losing group had a higher average theta
MRI data showed that chess-specific object recognition was          power, the winning group portrayed a greater increase in theta
accompanied by bilateral activation of the OBJ, whereas chess-      power as difficulty increased. The greatest regional differences
specific pattern recognition was related to bilateral activations   between the winning and losing groups were present in C3,

ARXIV PREPRINT                                                                                                                    4



P7, P8, P4 and Pz. Similar conclusions were also made by [9],        Another direction for EEG-based inference was ex-
who examined the effects of a 12-week-long chess training         pert/novice classification in professional tasks such as 3D
session on participants’ EEG brain activations. Participants      modelling using computer-aided design (CAD) systems. The
were split into a normal chess training and time-limited chess    authors of [20] presented a novel approach to representing the
training groups. The results highlighted that chess training      information flow between electrodes. The approach calculated
increased the absolute and relative power index of theta and      normalized transfer entropy, measuring how much information
alpha waves in F3, Fz, F4, C3, Cz and C4 regions. Moreover,       signal y provides about the future of signal xn+1 beyond
these differences were more pronounced in the time-limited        the information in xn . From these signal relations, a graph
group. Collectively, these studies emphasize the link between     network was created presenting the flow of information, which
theta power and chess performance, specifically in difficult or   was used as features for a KNN model, reaching an accuracy
time-pressured environments. Santos Villafaina et al’s more       of 90.0%.
recent work of reviewed the difference between expert and            2) Gameplay Related Inference: More recently, EEG in-
novice players in endgame chess positions using a combination     ference was applied to games. The authors of [12] inves-
of task-state EEG and heart rate variability (HRV) [6]. The       tigated EEG-based classification for ”rock, paper, scissors”.
results found no difference between expert and novice players     Independent component analysis (ICA) was applied to the
in beta or theta bands, which could be due to the lack of time    EEG data to identify and correct blinking and motion artifacts.
pressure and the limited number of endgame puzzles tested         Afterwards, the data was split into 5 frequency bands of
(all of which had basic checkmate patterns). Instead, the study   1–4Hz, 4–8Hz, 8–12Hz, 12–16Hz, and 16–20Hz. For feature
suggested that expert players exhibit more alpha EEG power        extraction, common spatial pattern (CSP) was used due to its
spectrum in the occipital area (O1 and O2 electrodes) during      potential to distinguish different spatial patterns for different
endgames.                                                         decision-making responses and improve signal-to-noise ratio
   Taken together, structural and activation differences of the   as demonstrated by [37]. The best accuracy reached was
brain have demonstrated greater insight into the separation       46.0% using a decision tree model (DT). On the other hand,
of expert and novice players, alongside the effects of time       a multilayer perceptron (MLP) had the highest number of
pressure. Moreover, the aforementioned results provide some       participants for which statistically significant classifications
support for previous concepts of chunking theory and visual       can be made (31 out of 35).
span.                                                                An alternative feature extraction algorithm was presented in
   Overall, EEG bridges the gap between the accessible, af-       [38] called ”EEG Pretrained Transformer (EEGPT)”. EEGPT
fordable, and portable nature of eye tracking and the high        is a 10 million parameter pretrained transformer model aimed
precision of MRI-based approaches. However, unlike both           at achieving universal EEG feature extraction using a dual
MRI and eye-tracking, there have yet to be any attempts to        self-supervised learning method with local spatio-temporal
build prediction models based on EEG features for chess.          embedding. These embeddings linearly combine two com-
Furthermore, by sampling from the previously identified re-       ponents: (i) equally sized patches representing a time seg-
gional differences, a contribution analysis on the model can      ment for a specific channel and (ii) channel embeddings.
determine which features are most important. Nevertheless,        Training involves reconstructing masked patches using the
EEG-based inference has been successfully demonstrated in         embeddings. EEGPT managed to showcase impressive results
other domains.                                                    across multiple datasets, beating out previous approaches such
                                                                  as BENDR [39]. Combined with its pre-trained nature, it is
C. EEG-based Inference                                            very suitable for EEG chess applications, which often have
   1) Non-gameplay Related Inference: Parallel to the devel-      insufficient sized dataset for training neural networks from
opments in chess, EEG has been used in the creation of            scratch. However, due to the use of a neural network, the
machine learning models for a wide variety of applications.       interpretability of individual features is lost when compared
One direction was the prediction of epileptic seizures. Re-       to more classical approaches. Therefore, to sufficiently answer
searcher in [33] used EEG data captured 10 minutes before         the second research question, we limit our investigation to
a seizure, alongside heart and muscle-related sensors such        manual interpretable feature extraction methods. Allowing for
as electrocardiogram (ECG), photoplethysmograph (PPG) and         the use of generalized linear mixed model (GLMM) and SHAP
electromyography (EMG). The authors were able to produce          contribution analysis [23] for inference based on individual
a neural network demonstrating an impressive 0.85 R2 value        channels and frequencies.
for epileptic seizure prediction. The method was expanded            Match outcomes predictions were presented in [13] for
upon by [34] with the introduction of Fourier neural networks.    a competitive esports game ”Street Fighter”. The goal of
Consequently, achieving an accuracy of 99.0% with a zero          ”Street Fighter” is to battle against your opponent’s character
false positive rate, at the cost of slower computation time       using different combinations of inputs and timings. The study
in resource-constrained environments. Moreover, the classifi-     compares performance between traditional data metrics such
cation of depression using EEG data was proposed in [35].         as online ranking and EEG data. From the tested models, Light
The researchers achieved a 96.2% accuracy using a K-nearest       Gradient-Boosting Machine (LightGBM) [40] based on DT
neighbour model (KNN), which leveraged the Welch signal           performed the best, reaching an accuracy of 80.4% when only
processing technique for feature extraction consisting of a       using EEG data. This was reduced to 62.5% accuracy when
Reductionism and Relativism segments [36].                        using only traditional features. The combined performance

ARXIV PREPRINT                                                                                                                     5



only offered a small increase to a total of 80.8% accuracy.           2) Only intermediate to expert chess players were present
Hence, these results demonstrate the predictive power of EEG              in the study.
features over traditional methods. The most important channels        3) Only Random forest classifier was considered.
were found to be located in the parietal brain areas; C4, C2,         4) The participants were under time pressure during the
C1, P8 and C3, in particular the beta frequency (13–30 Hz).               chess puzzle, potentially affecting their cognitive state.
   In terms of expert and novice classification, [14] presents     Furthermore, although cognitive load could represent a singu-
up to 98.0% accuracy using a KNN model in a mobile game            lar factor in predicting chess puzzle outcome, it is far from
called ”Temple Run”. The objective of the game is to react         the only factor, as shown by prior literature. Additionally, the
as quickly as possible to oncoming obstacles to dodge them.        study does not evaluate the time domain of the EEG signal,
The authors utilized the ’EEG Emotiv Epoc system’ to aid           which has proven to be a significant distinction between skill
the removal of artifacts linked to muscle movements. The           levels. Nevertheless, the study represents a solid foundation
system uses the distribution of additional sensors around the      which our study aims to expand on.
face to triangulate muscle sources and classify which EEG
signals come as a result of those sources. To select the most      D. Closing Statement
important channels, a correlation-based feature selection was         In conclusion, many studies apply and highlight brain
performed on the averaged power of each channel over time,         activation differences between expert and novice chess players
showing AF3 and P7 to be the most significant. Afterwards,         using both MRI and EEG methods. In parallel, EEG-based
the Welch method was applied for feature extraction from           features have shown significant results in machine learning in-
the selected channels. Similar results were also achieved by       ference. However, despite these advances, our literature review
[41] for ”Temple run” using a Naive Bayes model. However,          demonstrates a gap in applying EEG-based prediction models
success in ”Temple Run” and ”Street Fighter” relies heavily on     for chess puzzle outcome, as summaries in Table I. Therefore,
reaction speed and precise muscle movements/timing. These          answering our research questions should present substantial
elements are not present in chess, which relies more on            novelty to the topic. Specifically, we aim to demonstrate the
multi-step depth analysis and memory recall. Therefore, the        feasibility of outcome prediction in complex multi-step envi-
dominant EEG channels in our study will likely greatly differ      ronments through the creation of richer, theory-driven EEG
from those above. Furthermore, this difference underpins the       features. Furthermore, by consolidating previously identified
novelty of chess predictions.                                      EEG channel and frequency-band differences, evaluating their
   Finally, researchers in [42] explored the use of a low-         relative importance using the novel combination of GLMM
channel EEG device in a chess environment alongside other          and SHAP contribution analysis, we aim to connect these
established cognitive paradigms (N-Back, Stroop, and Mental        findings to established chess theory and lay the foundation
Rotation). The chess environment consisted of 6 rounds of 30       for a human model of multi-step cognition.
puzzles, with varying difficulty, taken from ”Lichess.com”. A
total of 17 participants, with ’Elo’ rating varying from 1400 to                           III. M ETHODS
2200 (representing intermediate to expert level players), were     A. Data Collection
examined. The study presents an extensive method for pre-             1) Participants: A total of 21 participants (19 male, 2
processing data aimed at low channel devices (four channel         female) with an average age of 20.3 ± 1.2 were recruited. The
device, using only AF7 and AF8). The method involves               observed gender distribution is consistent with the substantial
collecting rest data before the start of the trial for each        male bias reported in the global chess population [45]. There-
participant. Afterwards, an Autoreject algorithm, proposed in      fore, not the result of deliberate recruitment bias. Following a
[43], is applied to the rest data. The algorithm is able to        within-participant design, each participant was asked to solve
identify and repair movement-related artifacts in the EEG data,    the same 23 hand-picked Chess puzzles. The participants’ skill
such as blinks and head tilts by interpolating from adjacent       level was grouped into 3 categories. Note, the study focuses
channels or removing segments entirely. The clean rest data        on puzzle outcome predictions rather than participants’ skill
is used to train an Artifact Subspace Reconstruction (ASR)         category classification. Therefore, the three categories were
model [44], which was then applied to the trial data. The ASR      never used in model training. Rather, they were only used for
model is able to enhance and restore the artifact-containing       recruitment purposes (ensuring a fair distribution of skill in
segments in trial data while also preserving valuable brain        the data) and additional post-hoc accuracy analysis.
signals. This method ensures quality data extraction for feature
                                                                      • Expert - An elo rating of 1900 or above. Total of 6
creation, even with limited channels. Using the data, the
                                                                        participants.
authors aimed to investigate cognitive load differences in
                                                                      • Intermediate - An elo rating of 1000 to 1900 and plays
different environments. For chess, ANOVA test was used to
                                                                        chess consistently. Total of 7 participants.
conclude a significant difference in workloads. However, using
                                                                      • Beginner - An elo rating of less than 1000 or only a
a Random Forest classifier (RF), the authors managed to only
                                                                        basic understanding of the game. Total of 8 participants.
achieve a 53.5% F1 score for chess workload classification.
This may be due to a combination of factors;                       The inclusion criteria for the study were: (i) basic under-
                                                                   standing of the rules of chess, (ii) comfortable wearing EEG
  1) The channels used were not explicitly related to chess        equipment, (iii) no prior diagnosis of any neurological disor-
     performance.                                                  ders. Figure 1 shows the number of puzzles solved for each

ARXIV PREPRINT                                                                                                                                    6



                                                              TABLE I
                        S UMMARY OF THE MOST RELEVANT MACHINE LEARNING RESULTS FOUND IN THE LITERATURE REVIEW

             Accuracy    Classifier     Data Type               Task                      Outcome                             Ref.

             90.0%       SVM            Eye Tracking, Emo-      Chess                     Skill Level Classification           [10]
                                        tion, Body posture
             89.1%       RF             Eye Tracking            Chess                     Puzzle Outcome Classification        [27]
             85.5%       SVM            MRI                     Chess                     Skill Level Classification           [11]
             90.0%       KNN            EEG                     CAD Software              Skill Level Classification           [20]
             46.0%       DT             EEG                     Rock-paper-scissors       Next Move Prediction                 [12]
             80.4%       LightGBM       EEG                     ”Street Fighter”          Match Outcome Prediction             [13]
             98.0%       KNN            EEG                     ”Temple Run”              Skill Level Classification           [14]
             53.5%       RF             EEG                     Chess                     WorkLoad Classification              [42]




                                                                            Fig. 2. Diagram showing the selected 8 channels (red) from the 10-
                                                                            20 electrode placement system (blue). Original template was created with
                                                                            BioRender.com

Fig. 1. Box-plots showing the number of correctly solved puzzles for each
skill category.                                                             would begin.
                                                                               Firstly, the participant was asked to sit in front of a computer
                                                                            screen. An EEG cap was then aligned and fitted on the
skill category. The Spearman correlation between categorical                participant’s head. If the cap did not fit or made the participant
skill and number of puzzles solved was 0.87, with a p-value                 uncomfortable, the participant was excluded from the study.
≈ 0.000.                                                                    The cap was then temporarily taken off and equipped with
   2) Experiment Setup: The EEG data was collected using                    the electrode holders. Conductive gel was placed at each of
a portable 8-channel EEG device ”Starstim 8” from Neuro-                    the 8 electrode positions and a cotton-tipped swab was used
electrics, sampling at 500Hz. The accompanying software,                    to gently part the hair. Conductive gel was then removed and
called ”NIC 2”, was used to set up the device and record                    reapplied to avoid contamination and air pockets. Afterwards,
the data. The positions of the 8 channels were placed in                    the electrode caps were placed onto the holders and the
accordance with the 10-20 system [32]. The channels were                    corresponding electrodes were locked onto the caps. Finally,
chosen based on highlighted channels in previous literature                 the two reference electrodes were attached to the gelled ear
representing the greatest difference between novice and expert              clip and placed firmly on the participant’s ear. Following the
chess players. Table II provides a detailed breakdown of                    EEG device setup, ”NIC 2” software was used to check the
the chosen channels; F3, F4, T7, P4, P7, P8, O1 and O2.                     signal quality of each electrode using the in-built quality index
The resulting channel layout is visualized in Figure 2. Note,               calculation [46]. If any electrodes showed a red quality index
locations of EEG electrodes are labelled as ”Approximate                    (0.8 - 1.0), the setup process was redone. The average quality
Areas” due to inherent variation in cap fitting per participant             index across all electrodes was 0.51 ± 0.22 at the start of the
and no direct mapping of the 10-20 system to precise brain                  trial and 0.50 ± 0.22 at the end of the trial.
structure. In addition, ”Starstim 8” uses two reference channels               Secondly, a rest EEG signal was recorded by having the
labelled CMS and DRL, which are placed on either side                       participants relax for a total of 3 minutes (1.5 minutes eyes
of a participant’s ear using an ear clip, for signal quality                open, 1.5 minutes eyes closed). Thirdly, the participants were
calculations.                                                               shown a total of 23 ”N -Move Checkmate” chess puzzles
   3) Experiment Procedure: Before the trial began, partic-                 obtained from a popular online chess platform Lichess.org.
ipants were given a verbal briefing to outline the steps of                 The puzzles required the participant to find the checkmate in a
the experiment. Additionally, a participant information sheet               given position, with the length of the checkmate sequence (N )
was given alongside a participant consent form. After the                   varying from 1 to 5 moves. An example of such a sequence
participant read through both documents, they were given time               can be seen in Figure 3. The puzzles were hand-picked to
to ask questions about the study. If they were happy to proceed             cover a wide range of strategies. These included: discovered
with the study, the consent form would be signed and the trial              check, sacrificing, underpromotion, forking, skewer, clearance

ARXIV PREPRINT                                                                                                                       7



                                                            TABLE II
                            D ESCRIPTION OF THE EEG CHANNELS USED AND THEIR ACCOMPANYING LITERATURE

            Channel              Approximate Area                                        Previous Literature

            F3                   Left frontal region – dorsolateral prefrontal cortex    [5], [7], [9]
                                 (DLPFC)
            F4                   Right frontal region – dorsolateral prefrontal cortex   [5], [7], [9]
                                 (DLPFC)
            T7                   Left temporal region – middle temporal cortex           [5], [11]
            P4                   Right parietal region – inferior parietal cortex        [8]
            P7                   Left temporoparietal region                             [5], [8]
            P8                   Right temporoparietal region                            [8]
            O1                   Left occipital region – visual cortex                   [5], [6], [11]
            O2                   Right occipital region – visual cortex                  [5], [6], [11]



and attraction. A detailed breakdown of the puzzles used is            B. Data Pre-processing
seen in Table IX in the Appendix. The first puzzle was used as            The data pre-processing pipeline used is an iteration upon
an example for the participants to get used to recognizing and         the one seen in [42], which demonstrated positive results in
moving the pieces. Furthermore, the last puzzle was removed            low-channel EEG devices. Firstly, the data collected from the
from the data pool due to no participants being able to solve it.      EEG device included a Top-Notch filter of 50Hz. In addition,
Likely due to it requiring a two move checkmate consisting of          a 0.2Hz to 45Hz Bandpass filter was applied using overlap-
a queen sacrifice followed by a knight underpromotion. Most            add FIR filtering. The order of the FIR filter, calculated as
high-level participants went for a safer 3 or 4 move checkmate         Length − 1, was set at 8250. Note, 0.2Hz was chosen as the
strategy which was classified as incorrect. Therefore, leaving         lower bound because a 0.1Hz cutoff produced artifacts during
a total of 21 puzzles suitable for data analysis. Note, the            the application of subsequent automated cleaning algorithms,
participants were informed that all puzzles would end in a             which typically use a 1Hz high-pass filter. A 1Hz lower
checkmate, but were not told how many moves a specific                 bound was avoided to prevent potential distortion of the delta
puzzle requires. A puzzle is only considered to be solved              frequency band (1-4Hz).
correctly if a participant finds the shortest checkmate sequence          Secondly, the data was split into rest and trial data (which
possible. A soft 1.5-minute time limit was given per puzzle            contained 21 individual puzzle trials, reduced from 23 as
(a text prompt notified participants when time elapsed and             previously mentioned). The partitioning was performed based
encouraged them to make their best move). After solving a              on the timesteps recorded by the automated Python script.
puzzle, participant were not told if their answer was correct          Note, the end of a puzzle is defined as the moment the first
or not. The timing of rest EEG signals recordings, displaying          move is attempted.
puzzles and recording participant move accuracy (0 for un-                Afterwards, the AutoReject algorithm [43] is applied to the
successful attempt, 1 for successful attempt) was done by an           rest data epoched at 3 seconds. The AutoReject algorithm
automated Python script.                                               aims to identify bad epochs, which are then either dropped
   Mock trials containing a subset of participants; two begin-         or interpolated. The identification of bad epochs is done by
ners, two intermediates and two expert players (5 male, 1              the combination of cross-validation and an evaluation metric
female) with an average age of 20.8 ± 1.1 were conducted.              to estimate the optimal peak-to-peak threshold. The threshold
The mock trials used 21 different ”One-move checkmate”                 is estimated on a per-channel basis. If a bad epoch only
puzzles with no time limit. This initial approach was changed          contains a few bad channels, interpolation is used to repair
due to the ”One-Move Checkmate” puzzles being too easy                 the epoch based on the remaining clean channels. The purpose
for intermediate and expert chess players. Furthermore, the            of applying Autoreject was to produce a clean sample of rest
”One-move checkmate” puzzles combined with infinite time               data which is representative of the trial data. Therefore, the
can be reduced to a simple mental trial-and-error exercise. As         max number of interpolated channels per epoch was decreased
a result, even novice level players managed upwards of 75%             to 2, to avoid significantly changing the signal structure and
success rate. Leading to the dataset to contain a success/failure      factoring in the limited number of channels available. The rest
balance of 0.83. Therefore, to prevent an extreme bias towards         of the parameters were kept as default (set by the official
1 (success), a time limit and ”N -Move Checkmate” puzzles              implementation presented in the paper). Figure 20 shows
were introduced.                                                       an example of a rejection log produced by Autoreject for
   Finally, after the trials had ended, the participants were          participants’ rest data.
thanked for their participation and given a debriefing sheet              The cleaned rest data is then fed to the Artifact Sub-
along with time to ask any further questions.                          space Reconstruction (ASR) model [44] as training data and
   The above experiment was reviewed by the Biomedical                 then applied to the trial data. ASR uses a sliding-window
Science Research Ethics Committee at the University of Bath            Principal Component Analysis to identify EEG time points
and was given a favourable opinion. The corresponding ethics           which contain high-variance signal components exceeding a
reference number is 13127-15470.                                       threshold relative to the covariance of the training dataset.

ARXIV PREPRINT                                                                                                                                                                            8




               1.Intial Position                                   2.First Move                 3.Second Move                                         4.Third Move, Checkmate




Fig. 3. The correct checkmate sequence for Puzzle 13. Green arrows represent participants’ moves (playing as black). Red arrows represent resulting computer
moves.



                                 0.2hz to 45hz                                        Clean Rest Data            Clean Trial Data
    Raw Data
                                 Bandpass Filter




                                                                                                  Feature Extraction

                                                                                        Split into 2s
                       Trial Data                  Rest Data                           Epochs with 1s           Simpson Intergral     Rest Features       Trial Features
                                                                                          Overlap



                                                                                         Multitaper
                                                                                     Frequency Domain            Log Transform      Difference Metric     Normalisation
                                                                                         Transfrom
                                            Apply AutoReject   Clean Rest Data


                                                                                                                 Compute Mean,
                                                                                         Split into               STD, Min and         Difference          Task-Only
                                                                                      Frequency Bands             Max per Trial         Features            Features
                                             Train Artifact
                                               Subspace
                                             Reconstruction
                                                                                                                                        Time              mRMR Top-40      Feature Sets
                                                                                                                                     Segmentation           Selection      Construction


                      Apply Artifact          Peak-to-Peak
                        Subspace              100uV Voltage    Clean Trial Data
                     Reconstruction             Threshold
                                                                                  Fig. 5. Flowchart visualising the feature extraction and selection process.

Fig. 4. Flowchart visualising the automated data cleaning process.
                                                                                  rather than per-participant, trials were rejected individually
                                                                                  rather than grouped together for a participant. Therefore, a
Each identified time point is then linearly reconstructed from                    trial would be rejected if it exceeded 40% data loss. The final
the retained signal subspace based on the correlation structure                   amount of data points (trials) kept was 383/441 (87%). Note,
observed in the training data. Typically, the threshold value                     this value includes the loss of 8 trials for participant 21 due
is constant for all participants. However, to preserve as much                    to a Lichess.com server host malfunction. The success/failure
usable data as possible, we introduce adaptive aggressiveness,                    balance of the resulting data set was 0.53 - a significant
which scales the threshold between a standard deviation cutoff                    improvement when compared to the puzzles used in the mock
of 3.5 and 6 based on the quality index given by the ”NIC 2”                      trials. For clarification, a perfect success/failure dataset (equal
software for a participant. The lower and upper bounds of 3.5                     number of solved and unsolved puzzles) would have a balance
and 6 were determined based on manual visual inspection of                        of 0.50. Figure 4 shows a flowchart summarizing the entire
a subset of trials and the recommended values in the official                     data cleaning process. The data pre-processing pipeline was
documentation [47]. Finally, a Peak-to-Peak 100µv Voltage                         implemented in Python using the following packages: Numpy,
threshold rejection is applied to the trial data epoched at 0.5                   Pandas, MNE, autoreject and meegkit.asr.
seconds. Figure 21 shows a before and after data cleaning
comparison of a section of EEG data taken from participant
3, puzzle 3. In this case, the artifact being removed has been                    C. Feature Extraction
caused by a loose T7 electrode (electrode pop artifact). The                         The feature extraction pipeline used aims to extend the
data loss for a trial is calculated as the percentage of post-                    general approach seen in [42] using chess-specific theory.
cleaning 0.5 second epochs sufficiently different from their                      Given an EEG sample, it is split into 2 second epochs with
pre-cleaning counterparts. Determined by a Pearson correla-                       a 1 second overlap. Each epoch was transformed into the
tion, where any epoch with a correlation coefficient of less                      frequency domain using Multitaper power spectral density
than 0.7 is classified as sufficiently different. This method of                  (PSD) estimation [49], [50]. The bandwidth was set to ±1Hz
calculating data loss is taken from [48], which evaluates ASR                     using adaptive weights to combine the tapered spectra into
and other automatic data cleaning methods. The average data                       PSD. The PSD was normalized by sampling rate and signal
loss across all trials was 12.01% with a standard deviation                       length. The data was then split into the following frequency
of ±24.74%. Due to the focus of the study being per-puzzle                        bands; δ: 1 - 4, θ: 4 - 8, α0 : 8 - 12, α1 : 12 - 16, β0 : 16

ARXIV PREPRINT                                                                                                                                       9



- 25, β1 : 25 - 30, γ0 : 30 - 36, γ1 : 36 - 45. The bands were                                                         Classifier Training
decided as a middle ground between the ones used in [42] and                          Puzzle Agnostic        Support Vector           Logisitic
                                                                      Feature Sets
[12], the latter showed strong prediction performance but did                             Model              Machines (SVM)        Regression (LR)

not include higher frequency bands. The use of overlapping
2 second epochs provided additional data for the Multita-           One-Hot Encoded
                                                                         Puzzle
                                                                                      Puzzle Informed         Gaussian Naive
                                                                                                                                     K-Nearest
                                                                                                                                     Neighbours
                                                                                          Model                Bayes (NB)
per transform, enabled a low bandwidth while minimizing               Information                                                     (KNN)


smoothing and keeping the 1 second fine-grain resolution of
                                                                                                                LightGBM           Random Forest
epochs. Therefore, increase the accuracy of our frequency band                                                   (LGBM)                (RF)

and future time segmentation analysis. Note, Welch power
spectral density estimation [36] was tested as an alternative,
but consistently underperformed when compared to Multitaper.                                                   Evaulation
                                                                                                                                       SHAP
                                                                                                                                    Contribution
                                                                                                                 Metrics
To find the overall power in a given frequency band, Simpson                                                                          Analysis


integral was applied, followed by a Log transform. Finally, the
mean, standard deviation (std), max and min are calculated          Fig. 6. Flowchart visualising the machine learning pipeline.
across all epochs of the EEG sample. This produced a total of
256 features (8 channels × 8 frequency bands × 4 metric).
                                                                    was applied to each feature individually and the results of the
   Using the feature extraction pipeline mentioned above, two
                                                                    optimization can be found in Section IV-B1.
types of features were designed:
                                                                       Due to the limited number of data points (383) when
  • Task-only Features - The feature extraction pipeline is         compared to the number of possible features, minimum re-
    applied to the trial data. Per-participant z-score normal-      dundancy - maximum relevance (mRMR) feature selection
    ization is then performed. Resulting features represent the     process was applied [55]. The mRMR algorithm selects fea-
    relative variation in a participant’s brain activity during a   tures based on their individual and combined predictive power,
    chess trial.                                                    factoring in relative redundancy. Therefore, aiming to capture
  • Difference Features - The feature extraction pipeline is        the most significant aspects of the data. The algorithm has
    applied to the trial and rest data. The difference between      shown positive results in [56], which utilized mRMR to
    trial features and the corresponding rest feature is cal-       select features for EEG mental workload classification. As a
    culated using; RMSE for a magnitude-only (unsigned)             compromise between the limited data points and feature vari-
    measure and a subtraction for a magnitude and direction         ety/dimensionality, the top 40 features were selected. Hence,
    (signed) measure. The resulting features represent the          five feature sets were created, each taking the Top-40 feature
    change in a participant’s brain activity from rest to           across both Trial-only and Difference in their respective time
    trial. Difference features aim to more closely capture          segment: Full features set (uses the entire trial duration), First
    the theoretical difference between expert and novice            features set (uses first X seconds), Last features set (uses last
    players mentioned in [1]–[3], through the investigation         Y seconds), Until features set (uses last T seconds until U
    of subconscious change in brain activity found in experts,      seconds) and All features set (uses all time segmentations).
    due to the recognition of a chess board.                        Note, the All features set would be used to test the significance
   In addition, time segmentation was introduced, aiming to         of features using GLMM and SHAP contribution analysis. The
capture time-domain importance. The following three types of        All features set can be seen in Section IV-B2.
time segments were proposed:                                           Figure 5 shows a flowchart summarizing the entire data
                                                                    feature extraction process. The feature extraction process
  • First X seconds - As theorized in [51], [52], the main          pipeline was implemented in Python using the following
    difference between expert and novice players is seen in         packages: Numpy, Pandas, MNE, Sklearn, lme4, rpy2
    the first few seconds of a chess puzzle, during board           and mrmr-selection.
    recognition.
  • Last Y seconds - Aims to analyse if EEG signals present         D. Machine Learning
    right before the chosen move is made, carry significance           Based on previous literature, six classifiers were tested: Lo-
    by representing participant assessment of the planned           gistic Regression, Support Vector Machines, Random Forest,
    moves, as seen in [5].                                          Gaussian Naive Bayes, K-Nearest Neighbour and LightGBM.
  • Last T seconds until U seconds - Aims to extend the
                                                                    The advantages and disadvantages of each classifier related
    above-mentioned time segment to include a further U             to EEG-based predictions can be found in Table X in the
    seconds prediction before the first move is made.               Appendix. In addition, two types of models were created;
   The values of X, Y , T and U were optimized to maximise             1) Puzzle Agnostic - A generalized model which only has
absolute log odds-ratio provided by a GLMM analysis. Odd-                  40 features, with no additional puzzle-related informa-
ratios are an unstandardised effect size measure recommended               tion.
for GLMM in [53]. The GLMM used a bound optimization by                2) Puzzle Informed - Combines the EEG feature set with
quadratic approximation (BOBYQA optimizer) [54] with the                   one-hot encoded puzzle information features. Therefore,
participant number as a random effect and puzzle difficulty                the model can adjust the weights/importance of features
(which can be found in Table IX) as a covariate. The GLMM                  depending on which puzzle it is predicting for.

ARXIV PREPRINT                                                                                                                          10



The training procedure for both Puzzle Agnostic and Puzzle
Informed models used a ”Leave one group out” method. Given
a feature set, the 383 data points are partitioned by participant
number. During each iteration, two participants are reserved
for the testing set (representing ≈ 11% of the data). The rest
of the data points are used as the training set. The classifiers
were then trained on the training set with hyperparameter
selection using a randomised parameter search from a pre-
determined grid. The results were evaluated using a nested
leave-one-out cross-validated accuracy on the training set.
Note, accuracy was selected as the optimisation metric due to
the equal importance of being able to predict both successful
and unsuccessful puzzle attempts. In addition to the dataset
                                                                    Fig. 7. Accuracies for Puzzle Agnostic and Informed model separated by
being well balanced. The resulting best classifier was then used    Skill level category
to predict the outcomes for the two participants in the testing
set. This process continued iteratively, until all participants
had been predicted for. The accuracy, precision, recall and                                    IV. R ESULTS
F1 metrics were then calculated relative to all participant         A. Prediction Analysis
predictions. Since the final results depended on which two
                                                                       1) Feature Sets: Table III contain the prediction results
participants were selected for the testing set in each iteration,
                                                                    across all five feature sets for the two model types. Overall, ev-
the process was repeated 10 times with the participant order
                                                                    ery feature set prediction accuracy exceeded their correspond-
randomly shuffled. Therefore, the final metrics are the aver-
                                                                    ing baseline, providing strong evidence for the possibility of
age and standard deviation across the 10 repeats. Although
                                                                    EEG-based chess prediction, even in the most challenging
computationally expensive, this approach ensures fair results
                                                                    settings, such as the Until features set. Moreover, Logistic
by preventing data leakage across participants and minimising
                                                                    regression was the dominant classifier across nearly every
overfitting.
                                                                    feature set and model combination. The best results using the
                                                                    All features set was an accuracy of 70.7 ± 0.9 % for Puzzle
   The prediction results across all feature sets can be seen in
                                                                    Agnostic model and 73.5 ± 1.3 % for Puzzle Informed model,
Section IV-A1. The baseline values for the Puzzle Agnostic
                                                                    both using LR. Note, Table IV showcase a further breakdown
model represent a classifier which predicts the most common
                                                                    of results using the All features set across every classifier.
class across the entire dataset (1/successful). The baseline
                                                                       2) Analysis across Skill Categories: For further analysis,
values for the Puzzle Informed represent a classifier which
                                                                    Figure 7 separates the prediction accuracies based on partici-
predicts the most common class for a specific puzzle. Overall,
                                                                    pant skill level categories defined during data gathering. The
the baseline values answer how well a specific model type
                                                                    with-in Category average represent the accuracy achieved by
can predict when ignoring all EEG data. Consequently, any
                                                                    predicting the most common class with-in a skill level. Note,
significant improvements over the baseline values come as the
                                                                    that the models never see any participant or ”skill level” labels,
direct result of the EEG features.
                                                                    just the EEG features and the puzzle outcome.
   Finally, SHAP (SHapley Additive exPlanations) contribu-
tion analysis [23] was performed on all three model types.          B. Feature Analysis
The purpose of SHAP is to assign a contribution value to each          1) Time Segmentation Tuning: Figure 8 compares the
feature, signifying its impact on the prediction of the model.      ”Full” features across different extraction methodologies.
Higher values imply a stronger effect, while the direction of       Showcasing the clear advantage of the difference-based ap-
the effect is given by the orientation of feature value spread.     proach, with a slight favour to Unsigned. In addition, Figures 9
Note, raw SHAP values can not be compared between Puzzle            - 11 showcase the results of time segmentation hyperparameter
Agnostic and Informed models, as they are calculated relative       tuning for the Task-only, Signed Difference and Unsigned
to the classifier. The classifiers used in SHAP contribution        Difference Features. Note, since the GLMM was applied
models were trained on all available data, not just the testing     individually for each feature, the median absolute log odds-
set, as preventing overfitting was not a concern. The SHAP          ratio of the top 40 out of 256 features was used. A cutoff of
sample dataset size was set to 50 as a compromise between           40 was decided upon based on the mRMR being able to select
speed and accuracy. In addition, SHAP contribution models           a maximum of 40 features from a single feature set. For the
were also run individually on each puzzle to examine potential      first X seconds, Task-only and Signed Difference performed
brain activation differences across varying puzzles.                best at X = 30, while Unsigned Difference preferred a
                                                                    shorter window of X = 16, outperforming both. In addition,
  Figure 6 shows a flowchart summarizing the entire ma-             both difference feature show local peaks at X = 2. For
chine learning pipeline. The machine learning pipeline was          the last Y seconds, all feature types favoured Y = 2, with
implemented in Python using the following packages: Numpy,          Signed Difference giving the strongest result. For the last T
Pandas, SKlearn, Lightgbm, SHAP                                     seconds until U seconds, both difference features peaked at

ARXIV PREPRINT                                                                                                                                                                           11



                                                                                                  TABLE III
                                                          P UZZLE AGNOSTIC AND P UZZLE I NFORMED MODEL PERFORMANCE ACROSS DIFFERENT FEATURE SETS

                                                                Feature Set          Best Classifier         Accuracy       Precision       Recall          F1-score
                                                                                                              Puzzle Agnostic Model
                                                                 No EEG                  Baseline             53.0 %         53.0 %        100.0 %         69.3 %
                                                                  Full                    KNN              63.6 ± 1.2 % 62.0 ± 0.7 %     81.0 ± 2.5 %   70.2 ± 1.3 %
                                                                  First                    LR              62.8 ± 1.3 %   64.6 ± 1.6 %   66.0 ± 1.7 %   65.3 ± 1.0 %
                                                                  Last                     NB              68.8 ± 0.8 % 68.7 ± 1.0 %     75.6 ± 1.2 %   72.0 ± 0.6 %
                                                                  Until                    LR              65.5 ± 1.2 %   66.8 ± 1.5 %   69.3 ± 1.7 %   68.0 ± 0.9 %
                                                                   All                     LR              70.7 ± 0.9 % 71.3 ± 1.0 %     74.9 ± 0.8 %   73.0 ± 0.8 %
                                                                                                              Puzzle Informed Model
                                                                 No EEG                  Baseline             65.0 %         67.3 %         66.0 %         66.7 %
                                                                  Full                     LR              65.6 ± 0.8 % 66.9 ± 0.8 %     69.5 ± 1.2 %   68.2 ± 0.8 %
                                                                  First                    LR              66.6 ± 0.7 %   67.6 ± 0.7 %   71.1 ± 1.3 %   69.3 ± 0.7 %
                                                                  Last                     NB              67.5 ± 0.9 % 68.0 ± 1.0 %     73.2 ± 0.8 %   70.5 ± 0.7 %
                                                                  Until                    LR              67.6 ± 2.1 %   69.3 ± 1.9 %   69.6 ± 2.8 %   69.5 ± 2.2 %
                                                                   All                     LR              73.5 ± 1.3 % 73.9 ± 1.5 %     77.4 ± 0.9 %   75.6 ± 1.0 %


                                                          TABLE IV
P UZZLE AGNOSTIC AND P UZZLE I NFORMED MODEL PERFORMANCE ACROSS ALL CLASSIFIERS ON A LL FEATURES SET. B EST METRICS ARE MARKED IN
                                                            BOLD .

                                                                              Model             Accuracy         Precision      Recall           F1-score
                                                                                                            Puzzle Agnostic Model
                                                                              Baseline            53.0 %          53.0 %       100.0 %           69.3 %
                                                                              LR               70.7 ± 0.9 %   71.3 ± 1.0 %   74.9 ± 0.8 %     73.0 ± 0.8 %
                                                                              SVM              67.6 ± 1.6 %   67.4 ± 1.5 %   75.5 ± 1.6 %     71.2 ± 1.4 %
                                                                              KNN              69.1 ± 1.2 %   65.9 ± 1.1 %   86.3 ± 1.6 %     74.7 ± 0.9 %
                                                                              NB               69.8 ± 0.6 %   69.3 ± 0.7 %   77.1 ± 0.9 %     73.0 ± 0.5 %
                                                                              RF               66.2 ± 0.6 %   67.8 ± 0.6 %   69.1 ± 1.0 %     68.4 ± 0.7 %
                                                                              LGBM             65.6 ± 1.2 %   66.5 ± 1.2 %   70.7 ± 1.9 %     68.5 ± 1.2 %
                                                                                                            Puzzle Informed Model
                                                                              Baseline            65.0 %          67.3 %        66.0 %           66.7 %
                                                                              LR               73.5 ± 1.3 %   73.9 ± 1.5 %   77.4 ± 0.9 %     75.6 ± 1.0 %
                                                                              SVM              70.8 ± 0.8 %   70.6 ± 0.8 %   77.1 ± 1.3 %     73.7 ± 0.8 %
                                                                              KNN              69.0 ± 0.9 %   66.4 ± 0.9 %   84.2 ± 1.4 %     74.2 ± 0.6 %
                                                                              NB               69.2 ± 1.1 %   69.8 ± 1.1 %   73.8 ± 1.2 %     71.8 ± 1.0 %
                                                                              RF               67.3 ± 1.8 %   68.6 ± 1.5 %   70.7 ± 2.3 %     69.6 ± 1.8 %
                                                                              LGBM             65.6 ± 1.2 %   66.5 ± 1.2 %   70.7 ± 1.9 %     68.5 ± 1.2 %



                                                      Comparison between Types of Full Feature Sets                       Difference. A total of 12/40 were deemed significant by the
                                       0.5
                                                                            0.465                        0.457            GLMM using a 0.05 significance level. Figure 12 showcases
   Median Top-40 Abs. Log Odd-ratios




                                       0.4                                                                                the distribution of selected channels chosen by the mRMR and
                                              0.301                                                                       found significant by the GLMM. Although, mRMR considered
                                       0.3
                                                                                                                          T7 the dominate channel, the GLMM preferred the F3 and F4
                                       0.2                                                                                electrodes. Other lesser GLMM significant channels include:
                                                                                                                          P8, O1, T7, P7. Likewise, Figure 13 showcases the distribution
                                       0.1                                                                                of frequency bands. The predominant frequencies were γ0 and
                                       0.0
                                                                                                                          γ1 with 3/5 and 3/8 feature significant respectively. Moreover,
                                             Task-only              Unsigned Difference             Signed Difference     a trend towards the extreme ends of the examined frequency
                                                                  Types of Full Feature Sets
                                                                                                                          spectrum is observed. Finally, Figure 14 presents a breakdown
                                                                                                                          between the time segmentations of Task-only and Difference
Fig. 8. Comparison between Types of Full Feature Sets
                                                                                                                          features. Difference features are substantially more prevalent
                                                                                                                          than Task-only features, with the last 2 seconds showing
                                                                                                                          the greatest difference in puzzle solving success, with 6/16
T = 2, U = 1, with Signed again outperforming Unsigned.                                                                   features significant.
Conversely, Task-only preferred a longer window (T = 10,                                                                     3) SHAP Contribution Analysis: SHAP contribution anal-
U = 1) and performed worst overall. Based on these results,                                                               ysis was carried out on the two model types trained on the
we use Unsigned Difference for “First X” features, and Signed                                                             All features set using their respective best classifiers. Figures
Difference for both “Last Y ” and “Last T seconds until U ”                                                               15 - 16 present the SHAP contribution summary plots for the
features.                                                                                                                 Puzzle Agnostic and Puzzle Informed models, respectively.
   2) Generalized Linear Mixed Model Analysis: A GLMM                                                                     The plots contain the top-K features of each model, according
was applied to the 40 features in the All features set. Tables V                                                          to their mean absolute SHAP value, whilst visualising feature
- VI contains the coefficient and Holm-correct p-value results.                                                           value spread. Note, K, was picked as the number of features
Out of the 40 mRMR features, 7 were task-only, and 33 were                                                                contributing 70% of the total SHAP value. For the Puzzle

                  ARXIV PREPRINT                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          12

                                                                                                              Time
                                                                                                                TimeSegmentation
                                                                                                                     SegmentationEvaluation
                                                                                                                                  EvaluationofofTask-only
                                                                                                                                                 Task-onlyFeatures
                                                                                                                                                           Features                                                                                                                                                                                                  Time
                                                                                                                                                                                                                                                                                                                                                                       TimeSegmentation
                                                                                                                                                                                                                                                                                                                                                                            SegmentationEvaluation
                                                                                                                                                                                                                                                                                                                                                                                         EvaluationofofSigned
                                                                                                                                                                                                                                                                                                                                                                                                        SignedDifference
                                                                                                                                                                                                                                                                                                                                                                                                               DifferenceFeatures
                                                                                                                                                                                                                                                                                                                                                                                                                          Features
                                                               First
                                                                 FirstX Xseconds
                                                                           seconds                                                                                            Last
                                                                                                                                                                               LastY Yseconds
                                                                                                                                                                                       seconds                                                                                     Last
                                                                                                                                                                                                                                                                                    LastT seconds beforeFirst
                                                                                                                                                                                                                                                                                                         UUseconds
                                                                                                                                                                                                                                                                                                              X Xseconds
                                                                                                                                                                                                                                                                                     3030 T seconds beforeFirst
                                                                                                                                                                                                                                                                                                              seconds
                                                                                                                                                                                                                                                                                                                   seconds                                                                                                                                  0.58
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          Last
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           LastY Yseconds
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   seconds                                                     Last
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                LastT seconds be
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 3030 T seconds b
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.58
                                                                                                                                                                                                                                                                                                            0.360.36                                                      0.31
                                                                                                                                                                                                                                                                                                                                                                            0.31
                                          0.230.23
                Median Top-40 Abs. Log Odd-ratios




                                                                                                                              Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                 Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                                                                                                     Median Top-40 Abs. Log Odd-ratios
                Median Top-40 Abs. Log Odd-ratios




                                                                                                                              Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                 Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                                                                                                     Median Top-40 Abs. Log Odd-ratios
                                                                                                                                                                                                                                                                                                                                                                                      Median
                                                                                                                                                                                                                                                                                                                                                                                      Median Top-40
                                                                                                                                                     0.36
                                                                                                                                                        0.36                                                                                                                                                                                                                                                                                                0.56
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.56
                                                                                                                                                                                                                                                                                            2525                                                                                                                                                                                                                                                                     2525
                                                                                                                                                                                                                                                                                                            0.340.34                                                      0.30
                                                                                                                                                                                                                                                                                                                                                                            0.30
                                          0.220.22                                                                                                                                                                                                                                                                                                                                                                                                          0.54
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.54




                                                                                                                                                                                                                                                                                                                                                                                             Top-40 Abs
                                                                                                                                                     0.34
                                                                                                                                                        0.34                                                                                                                                2020                                                                          0.29
                                                                                                                                                                                                                                                                                                                                                                            0.29                                                                                                                                                                                     2020
                                          0.210.21                                                                                                                                                                                                                                                          0.320.32                                                                                                                                        0.52
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.52




                                                                                                                                                                                                                                                                                             T time (s)




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              T time (s)
                                                                                                                                                                                                                                                                                            T time (s)




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              T time (s)
                                                                                                                                                                                                                                                                                                                                                                          0.28




                                                                                                                                                                                                                                                                                                                                                                                                    Abs Log
                                                                                                                                                     0.32                                                                                                                                                                                                                   0.28                                                                            0.50
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.50
                                          0.200.20                                                                                                      0.32                                                                                                                                1515                                                                                                                                                                                                                                                                     1515
                                                                                                                                                                                                                                                                                                            0.300.30




                                                                                                                                                                                                                                                                                                                                                                                                        Log Odd-ratios
                                                                                                                                                                                                                                                                                                                                                                          0.27
                                                                                                                                                                                                                                                                                                                                                                            0.27                                                                            0.48
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.48
                                          0.190.19




                                                                                                                                                                                                                                                                                                                                                                                                            Odd-ratios
                                                                                                                                                     0.30
                                                                                                                                                        0.30                                                                                                                                1010                                                                                                                                                                                                                                                                     1010
                                                                                                                                                                                                                                                                                                            0.280.28                                                      0.26
                                                                                                                                                                                                                                                                                                                                                                            0.26                                                                            0.46
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.46
                                          0.180.18
                                                                                                                                                     0.28
                                                                                                                                                        0.28                                                                                                                                   55                                                                         0.25                                                                              0.44
                                                                                                                                                                                                                                                                                                                                                                                                                                                               0.44                                                                                                    55
                                                                                                                                                                                                                                                                                                            0.260.26                                                        0.25
                                          0.170.17
                                                         5 5   10 10 15 15 20 20 25 25 3030                                                                             55    1010                               1515                                       2020   2525   3030                     11                                      25 25          3 315 20 20 25 25 3030
                                                                                                                                                                                                                                                                                                                                                    10 10 15                                                                                                                   55         1010                               1515      2020     2525   3030                11        2
tion Evaluation of Task-only XFeatures
                               Time
                               X Time(s)(s)                                                                                                                       Time Segmentation
                                                                                                                                                                                Time(s)(s) Evaluation of Signed
                                                                                                                                                                           Y YTime                                 Difference
                                                                                                                                                                                                             U Utime (s)(s) X Time
                                                                                                                                                                                                                  time            Features
                                                                                                                                                                                                                                   (s)(s)
                                                                                                                                                                                                                              X Time                                                                                                                                                                                                                                                                    Y YTime
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             Time(s)(s)                                                         U Utime
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     tim
         Last Y seconds                                                                            First
                                                                                     Last30 T seconds    X seconds
                                                                                                      before U seconds                                                                                                                                     0.58
                                                                                                                                                                                                                                                                             Last Y seconds                                                                    Last30 T seconds before U seconds
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         0.46
                                                                                  0.36                                                                                       0.31
                                                                 Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                       Median Top-40 Abs. Log Odd-ratios
                                                                                                                                                                                    Median Top-40 Abs Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                Median Top-40 Abs Log Odd-ratios
                                                                                                                                                                                                                                                           0.56
                                                                                                     25                                                                                                                                                                                                                                                                   25
                                                                                  0.34                                                                                       0.30                                                                                                                                                                                                                                                                                                        0.44
                                                                                                                                                                                                                                                           0.54
                                                                                                     20                                                                      0.29                                                                                                                                                                                         20
                                                                                  0.32                                                                                                                                                                     0.52




                                                                                                                                                                                                                                                                                                                                                             T time (s)
                                                                            T time (s)




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         0.42
                                                                                                                                                                             0.28                                                                          0.50
                                                                                                     15                                                                                                                                                                                                                                                                   15
                                                                                  0.30
                                                                                                                                                                             0.27                                                                          0.48                                                                                                                                                                                                                          0.40
                                                                                                     10                                                                                                                                                                                                                                                                   10
                                                                                  0.28                                                                                       0.26                                                                          0.46
                                                                                                     5                                                                                                                                                     0.44                                                                                                           5                                                                                                              0.38
                                                                                  0.26                                                                                       0.25
    5    10     15                                  20   25     30                                        1 5           10 2 15                                     20 3 25                  30                                                                       5      10                 15                   20                    25         30                       1                                                2                                              3
              Y Time (s)                                                                                                 X Time
                                                                                                                    U time (s) (s)                                                                                                                                                      Y Time (s)                                                                                                                        U time (s)

                  Fig. 9. Evaluation of Feature Time Segmentation of Task-only Features                                                                                                                                                                                                           Fig. 11.                                 Evaluation of Feature Time Segmentation of Signed Difference
                                                                                       TimeSegmentation
                                                                                      Time  SegmentationEvaluation
                                                                                                         EvaluationofofUnsigned
                                                                                                                        UnsignedDifference
                                                                                                                                  DifferenceFeatures
                                                                                                                                              Features
                                                                                                                                             Features
                                                                 FirstXXseconds
                                                               First     seconds                                                                                                LastY seconds
                                                                                                                                                                              Last    Y seconds                                                                                    Last
                                                                                                                                                                                                                                                                                 Last    T seconds
                                                                                                                                                                                                                                                                                      T seconds    before
                                                                                                                                                                                                                                                                                                before    U seconds
                                                                                                                                                                                                                                                                                                       U seconds
                                            0.450
                                          0.450
                                                                                                                                                        0.54
                                                                                                                                                     0.54                                                                                                                          30 30                                                                                                                                  EEG Channel Distribution
                                                                                                                                                                                                                                                                                                                                      10
                                       Odd-ratios




                                                                                                                              Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   mRMR Features
                                                                                                                                                                                                                                                                                                                                                                      0.430.43


                                                                                                                                                                                                                                                                                                                                                                               Median Top-40 Abs Log Odd-ratios
                                                                                                                                                                                                                                                                                                                                                                                                                                                                         1/9
                                   Log Odd-ratios




                                                                                                                              Median Top-40 Abs. Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                                               Median Top-40 Abs Log Odd-ratios
                                            0.425
                                          0.425                                                                                                         0.52
                                                                                                                                                     0.52                                                                                                                                                                                                                                                                                                                                                                          GLMM Significant
                                                                                                                                                                                                                                                                                         25 25                                        8
                                                                                                                                                                                                                                                                                                                                                                      0.420.42
                                            0.400
                                          0.400                                                                                                         0.50
                                                                                                                                                     0.50                                                                                                                                                                                            2/6
                                                                                                                                                                                                                                                                                                                      Feature Count




                                                                                                                                                                                                                                                                                                                                      6
                                                                                                                                                                                                                                                                                         20 20                                                                       0.410.41
                                                                                                                                                                                                                                                                                                                                                                    0/5                                                                                                                                            2/5
                              Abs. Log




                                            0.375
                                                                                                                                                                                                                                                                             T time (s)




                                          0.375
                                                                                                                                                                                                                                                                             T time (s)




                                                                                                                                                        0.48
                                                                                                                                                     0.48                                                                                                                                                                                                                                                                      3/4                                                 1/4                                                  0/4
                                                                                                                                                                                                                                                                                                                                      4                               0.400.40 3/3
                       Top-40 Abs.




                                            0.350
                                          0.350                                                                                                                                                                                                                                          15 15
                                                                                                                                                        0.46
                                                                                                                                                     0.46                                                                                                                                                                                                             0.390.39
                Median Top-40




                                                                                                                                                                                                                                                                                                                                      2
                                            0.325
                                          0.325
                                                                                                                                                        0.44
                                                                                                                                                     0.44                                                                                                                                10 10                                                                        0.380.38
                                                                                                                                                                                                                                                                                                                                      0
                                                                                                                                                                                                                                                                                                                                                     O1             O2                                     F3                   F4         T7                                      P7                               P8                  P4
                Median




                                            0.300
                                          0.300                                                                                                                                                                                                                                                                                                                                                                                  EEG Channel
                                                                                                                                                        0.42                                                                                                                                                                                                          0.370.37
                                                                                                                                                     0.42                                                                                                                                   5 5
                                            0.275
                                          0.275
                                                                                                                                                                                                                                                                                                                       0.360.36
                                                         55    1010                1515                   2020   2525    3030                                          5 5    10 10 15 15 20 20 25 25 30 30                                                                                        1 12. 2Distribution
                                                                                                                                                                                                                                                                                                1Fig.      2        3 3of GLMM significant features, from mRMR selection,
valuation of Unsigned Difference
                            X XTime   Features
                                 Time(s)
                                       (s)                                                                                                                                                 Y Time
                                                                                                                                                                                         Y Time (s)(s)                                                                                                    U time
                                                                                                                                                                                                                                                                                                  acrossUEEG
                                                                                                                                                                                                                                                                                                         time     (s)
                                                                                                                                                                                                                                                                                                              (s)channels
         Last Y seconds                                                              Last30 T seconds before U seconds
                                                                                                                                                                                                                                                                                                                                                                                                                         Frequency Band Distribution
                                                                                                                                                                                                                                                                                                                                      10
                                                                                                                                                                             0.43                                                                                                                                                                  mRMR Features
                                                                                                                                                                                    Median Top-40 Abs Log Odd-ratios




                                                                                                                                                                                                                                                                                                                                                   GLMM Significant
                                                                                                     25                                                                                                                                                                                                                               8                                                                                                                                                                                                 3/8
                                                                                                                                                                             0.42                                                                                                                                                                    2/7
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   2/6
                                                                                                                                                                                                                                                                                                                      Feature Count




                                                                                                                                                                                                                                                                                                                                      6
                                                                                                     20                                                                      0.41                                                                                                                                                                                                                                              1/5                                       0/5                                       3/5
                                                                                  T time (s)




                                                                                                                                                                                                                                                                                                                                      4
                                                                                                                                                                             0.40                                                                                                                                                                                   1/3
                                                                                                     15                                                                                                                                                                                                                               2
                                                                                                                                                                             0.39                                                                                                                                                                                                                         0/1

                                                                                                                                                                                                                                                                                                                                      0
                                                                                                     10                                                                      0.38                                                                                                                                                                                                                               0                1                                        0         1                                      0             1
                                                                                                                                                                                                                                                                                                                                                                                                                                Frequency Band
                                                                                                                                                                             0.37
                                                                                                      5
                                                                                                                                                                             0.36                                                                                                                 Fig. 13. Distribution of GLMM significant features, from mRMR selection,
    5    10      15                                 20   25     30                                        1               2                                            3                                                                                                                          across frequency bands
              Y Time (s)                                                                                            U time (s)

                  Fig. 10. Evaluation of Feature Time Segmentation of Unsigned Difference
                  Features
                                                                                                                                                                                                                                                                                                  17, 19 and 6 encodings. Figures 17 - 19 present EEG channel,
                                                                                                                                                                                                                                                                                                  frequency band and time segmentation distributions for the
                                                                                                                                                                                                                                                                                                  Top-K SHAP features across both model. Demonstrating a
                  Agnostic model, K = 22 (22/40, 55%) and for the Puzzle                                                                                                                                                                                                                          wider and more evenly distributed selection of channels and
                  Informed model, K = 29 (29/61, 48%). The cumulative SHAP                                                                                                                                                                                                                        frequency features compared to GLMM significance. Focusing
                  importance graphs can be seen in Figures 22 - 23 in the Ap-                                                                                                                                                                                                                     more on the T7 channel, while shifting frequency importance
                  pendix. The ”First 30 seconds of Task-only T7 α0 max” was                                                                                                                                                                                                                       from high gamma to the alpha-beta, 12-30Hz range. Moreover,
                  the most contributing feature in both models. Furthermore, the                                                                                                                                                                                                                  the overall dominance of Difference based features over Task-
                  Puzzle informed model gave significant contribution to Puzzle                                                                                                                                                                                                                   only persists.

ARXIV PREPRINT                                                                                                                                                                                     13



                           Task-only Features Time Segment Distribution       Difference Features Time Segment Distribution
                      18                                                                                                                                  TABLE VI
                      16                                                                                   6/16
                                                                                                                                  GLMM RESULTS FOR TASK - ONLY FEATURES BASED ON THE ”A LL
                      14
                      12
                                                                                                                                 FEATURES SET ” USING H OLM - CORRECTED p- VALUES . S IGNIFICANT
                                                                                               2/11
      Feature Count


                      10                                                                                                                   RESULTS (p ≤ 0.05) ARE MARKED IN BOLD .
                      8
                      6                                                          2/6

                      4                                           0/3                                                                 Feature Name          Coefficient (β)    Corrected p-value
                      2      1/2                                                                                     0/2
                                         0/1         1/1
                      0
                            FULL         f30          l2         l10u1          FULL           f16          l2      l2u1
                                                                                                                                                          Task-only Features
                                           Time segment                                          Time segment
                                                           mRMR Features    GLMM Significant                                          (Full) F3 α1 max              -0.418                0.039
                                                                                                                                      (Full) P4 δ max               -0.324                0.189
Fig. 14. Distribution of GLMM significant features, from mRMR selection,                                                              (f30) T7 α0 max                0.240                0.401
across time segmentations
                                                                                                                                      (l2) F3 γ0 mean               -0.416                0.039

                             TABLE V                                                                                                  (l10u1) F4 θ min              -0.366                0.087
   GLMM RESULTS FOR D IFFERENCE FEATURES BASED ON THE ”A LL                                                                           (l10u1) P4 β0 min             -0.320                0.189
   FEATURES SET ” USING H OLM - CORRECTED p- VALUES . S IGNIFICANT
                                                                                                                                      (l10u1) P8 β1 min             -0.340                0.152
             RESULTS (p ≤ 0.05) ARE MARKED IN BOLD .


                      Feature Name                           Coefficient (β)                   Corrected p-value
                                                       Difference Features
                      (Full) O1 γ1 max                                     -0.621                                 0.010
                      (Full) O1 γ0 max                                     -0.600                                 0.017
                      (Full) O1 γ1 mean                                    -0.456                                 0.235
                      (Full) O1 α1 std                                     -0.301                                 0.421
                      (Full) T7 α1 max                                     -0.533                                 0.114
                      (Full) T7 δ std                                      -0.116                                 0.549
                      (f16) F4 γ0 mean                                     -0.830                                 0.005
                      (f16) F4 β1 mean                                     -0.787                                 0.005
                      (f16) O2 β1 max                                      -0.434                                 0.182
                      (f16) O2 β0 mean                                     -0.324                                 0.405
                      (f16) P4 γ1 mean                                     -0.343                                 0.405
                      (f16) P7 β0 mean                                     -0.460                                 0.165
                      (f16) P7 β1 max                                      -0.435                                 0.194
                      (f16) P8 γ0 mean                                     -0.627                                 0.053
                      (f16) P8 γ1 mean                                     -0.564                                 0.065
                      (f16) T7 β1 min                                      -0.498                                 0.108
                      (f16) T7 α1 max                                       0.211                                 0.549
                      (l2) F3 θ min                                        -0.474                                 0.025
                      (l2) F4 γ1 min                                       -0.695                                 0.010
                      (l2) O1 γ0 mean                                      -0.418                                 0.194
                      (l2) O1 γ1 mean                                      -0.382                                 0.244
                      (l2) O2 θ min                                        -0.365                                 0.189
                      (l2) O2 β0 std                                        0.629                                 0.194
                      (l2) P4 γ1 min                                       -0.473                                 0.099
                      (l2) P7 γ1 min                                       -0.730                                 0.003
                      (l2) P7 δ min                                        -0.365                                 0.185
                      (l2) P8 δ min                                        -0.525                                 0.017
                      (l2) P8 δ mean                                       -0.548                                 0.025
                      (l2) T7 β1 min                                       -0.538                                 0.029       Fig. 15. SHAP Contribution Summary Plot for the Top-22 feature in the
                      (l2) T7 δ mean                                       -0.294                                 0.381       Puzzle Agnostic model using LR trained on the All features set. The mean
                      (l2) T7 δ min                                        -0.268                                 0.405       absolute SHAP value for each feature is shown after the ”:”.

                      (l2u1) O2 β0 std                                      0.629                                 0.194
                      (l2u1) T7 α1 max                                     -0.315                                 0.421
                                                                                                                              by the reduced sample pool. Hyperparameters used in above
                                                                                                                              classifiers for SHAP analysis can be seen in Table XII in the
                                                                                                                              Appendix.
   Finally, Table XIII, in the Appendix, shows the top-5
SHAP contributing features for each puzzle using the best                                                                                                 V. D ISCUSSION
performing, Logistic regression classifier. Due to reduced gen-
eralization requirements, only the top 5 features were selected                                                               A. Channel and Frequency Feature Evaluation
(rather than 70% of the total SHAP value). Further supported                                                                     GLMM highlighted the individual significance of the F3
by many puzzles had fewer than 5 features with measurable                                                                     and F4 channels, with lesser significance for O1, T7, P7,
contribution. Puzzles 4, 6, 8, 12, 13, 14, 17 and 18 had no mea-                                                              and P8, corroborating prior research [5]–[9], [11]. Moreover,
surable EEG feature contribution when trained on separately.                                                                  our study echoed [5] in linking high T7 activity in the final
For clarification, this does not imply that these puzzles fail to                                                             2 seconds to unsuccessful puzzle solves/novice players. By
benefit from EEG-based prediction in general. Rather, when                                                                    contrast, mRMR and especially SHAP analysis (which account
trained individually, their SHAP contributions were not strong                                                                for feature interactions, making them a more robust assessors
enough to overcome the increased class imbalance introduced                                                                   of complex neurological relations) revealed a much wider

ARXIV PREPRINT                                                                                                                                                                                                                                                                                    14



                                                                                                                                                                Task-only Features Time Segment Distribution                                   Difference Features Time Segment Distribution
                                                                                                                                                        18
                                                                                                                                                        16                                                                                                                    7/9/16

                                                                                                                                                        14
                                                                                                                                                        12                                                                                                 5/7/11




                                                                                                                                        Feature Count
                                                                                                                                                        10
                                                                                                                                                        8
                                                                                                                                                        6                                                                                    4/4/6

                                                                                                                                                        4                                                          3/3/3
                                                                                                                                                        2    2/2/2                                                                                                                        2/2/2
                                                                                                                                                                            1/1/1               0/0/1
                                                                                                                                                        0
                                                                                                                                                             FULL            f30                  l2               l10u1                     FULL           f16                  l2       l2u1
                                                                                                                                                                                   Time segment                                                                   Time segment
                                                                                                                                                                                   Puzzle Agnostic (Top-22 SHAP)           Puzzle Informed (Top-29 SHAP)      mRMR Features



                                                                                                                                      Fig. 19. Distribution of Top SHAP contributing features, from mRMR
                                                                                                                                      selection, across time segments, for both models.



                                                                                                                                      icant difference in theta or upper beta power. This discrepancy
                                                                                                                                      may stem from the lack of time pressure in our study, as
                                                                                                                                      well as our inclusion of intermediate-level players and focus
                                                                                                                                      on puzzle outcomes. Factors which may not be reflected in
                                                                                                                                      the theta band or explored in the aforementioned works. In
                                                                                                                                      contrast, our study identifies delta, alpha, and beta as the most
                                                                                                                                      important bands (with gamma showing individual importance
                                                                                                                                      in GLMM). These results mirror [57], which found increased
                                                                                                                                      power in these bands during high-attention tasks such as
                                                                                                                                      rapid number recall. However, for both delta and beta, our
                                                                                                                                      results showed a negative rather than a positive contribution.
                                                                                                                                      This can be partly explained by the association of high delta
                                                                                                                                      power with declarative memory [58], which governs conscious
Fig. 16. SHAP Contribution Summary Plot for the Top-20 feature in the                                                                 recall. Chess, by contrast, relies on the subconscious recall of
Puzzle Agnostic model using LR trained on the All features set. The mean                                                              previous games, as described by chunk theory [2], [3], which
absolute SHAP value for each feature is shown after the ”:”.
                                                                                                                                      would produce lower delta power.
                   10
                                                                 EEG Channel Distribution                                                The most pronounced result of this work is the superiority
                                                                                     6/7/9            Puzzle Agnostic (Top-22 SHAP)
                                                                                                      Puzzle Informed (Top-29 SHAP)   of Difference features over Task-only features, highlighted
                   8                                                                                  mRMR Features
                                                                                                                                      by their substantially higher selection in mRMR and their
                          2/2/6
   Feature Count




                   6
                                         3/4/5                                                         3/4/5                          subsequent importance in the GLMM and SHAP analyses.
                                                                     2/3/4                    3/3/4                   2/2/4
                   4
                                                        1/1/3
                                                                                                                                      Moreover, the preference for signed over unsigned differences
                   2                                                                                                                  reflects the significance of directional change over pure mag-
                   0                                                                                                                  nitude. Difference features align more closely with previous
                           O1             O2             F3           F4                 T7    P7        P8            P4
                                                                           EEG Channel                                                chess hypotheses [1]–[3] proposing a cognitive shift in experts
                                                                                                                                      upon observing a chess board. An outlier to this trend is
Fig. 17. Distribution of Top SHAP contributing features, from mRMR
selection, across EEG channels, for both models.                                                                                      that both models’ SHAP evaluations identified Task-only max
                                                                                                                                      alpha at T7 in the first 30 seconds as the most significant
                                                                Frequency Band Distribution                                           feature. However, we believe this reflects a wider T7-alpha
                   10
                        Puzzle Agnostic (Top-22 SHAP)                                                                                 pattern rather than a specific Task-only importance.
                        Puzzle Informed (Top-29 SHAP)                                                                 2/2/8
                   8    mRMR Features
                          5/6/7
                                                                                              4/4/6
                                                                                                                                         1) T7-alpha Pattern in Chess Puzzles: The T7-alpha pattern
   Feature Count




                   6
                                                                     4/4/5           4/4/5             1/3/5                          can be defined as a sharp increase within the first X seconds
                   4
                                         1/2/3                                                                                        (seen in the positive contribution of ”(TF) (f30) T7 α0 max”
                   2
                                                        1/1/1                                                                         and ”(DF) (f16) α1 max”), followed by a sharp decrease to
                   0
                                                          0            1                  0     1         0             1
                                                                                                                                      lower than resting-state levels (seen in negative contribution
                                                                       Frequency Band
                                                                                                                                      of ”(DF) (FULL) α1 max” and ”(DF) (l2u1) α1 max”). This
Fig. 18. Distribution of Top SHAP contributing features, from mRMR
                                                                                                                                      pattern accounts for a large portion of SHAP contribution in
selection, across frequency bands, for both models.                                                                                   determining puzzle-solving success.
                                                                                                                                         A neurological explanation can be inferred from the work of
                                                                                                                                      Benedek et al. [59], who asked participants to find anagrams of
range of important channels, particularly at T7. Conversely,                                                                          given words, a task that draws on prior knowledge and patterns
given its near-omission across all analyses, the P4 channel can                                                                       recognition, similarly to chunk theory in chess. They found
be eliminated from future predictions, simplifying the setup to                                                                       that alpha power increased during top-down tasks (where
7 channels.                                                                                                                           the word was masked after a few seconds) and decreased
   The theta band dominance reported by [7]–[9] was not                                                                               during bottom-up tasks (where the word remained visible
observed in our mRMR, GLMM, or SHAP analyses. Instead,                                                                                throughout). In a chess context, top-down thinking can be
our results align more closely with [6], which found no signif-                                                                       understood as the exclusive reliance on recall of previous

ARXIV PREPRINT                                                                                                                     15



games to identify patterns which are quickly assessed from          Puzzles 4, 6, 8, 12, 13, 14, 17, and 18 showed no measurable
the board using a large visual span [2]. Bottom-up thinking         EEG contribution when trained separately, as no single feature
involves scanning individual pieces and mental trial-and-error,     outweighed class imbalance (exaggerated by lower sample
a strategy often used by novice players requiring constant          sizes). This contrasts with [27], where eye-tracking predictors
conscious assessment of the board. The alpha decrease in            showed large accuracy gains from increased puzzle infor-
the final 2 seconds of the trial may thus reflect a bottom-         mation and puzzle-specific features. Therefore, EEG features
up process of internally visualising and checking the planned       may provide better abstraction and invariance to per-puzzle
moves. Players lacking sufficient past-game recall or large         differences over eye tracking, due to their increased cognitive
enough visual span would therefore not show the sharp alpha         depth. Conversely, Puzzles 6, 17 and 19 encodings have shown
increase, while players who are unsure of or fail to assess their   importance in the Puzzle Informed model. However, this is
planned moves would not show the sharp decrease. However,           caused by those puzzles having the highest data imbalances
these earlier alpha patterns were detected in the frontal lobe      among the rest, rather than strategical differences.
rather than at T7.                                                     The skill category analysis reveals that predictions for the
   In later work, Benedek et al. [60] studied idea generation       novice and expert classes nearly match the category average
and observed a similar rise-then-fall alpha pattern in the right    (i.e. how well we can predict whether a person will solve a
temporal region, though they also found a sharp alpha peak just     chess puzzle based solely on their skill level), demonstrating
before response, which our results did not replicate. Overall,      that the model has learnt to distinguish skill by the sole
further research is needed to determine the true shape and          proxy of puzzle-solving success, an important indicator of
significance of the T7-alpha pattern in chess, and whether it       model robustness, allowing for skill assessment on sample
reflects a genuine interaction between T7 activation and alpha      tasks without the need for pre-defined skill label. Additionally,
power, rather than alpha power alone overlapping with other         predictions for intermediates significantly improve upon the
cognitive functions.                                                within-category average and are comparable to other classes.
   2) Human Model of Puzzle Solving Success: Overall, we            This means the model’s accuracy is not only consistent across
can define a human model of puzzle solving success as a two-        varying skill levels but can also serve as a predictor of failure
stage process:                                                      for the intermediate players (beyond their inherent skill label),
   1) First 16/30 seconds - reflects initial board recognition      who otherwise have a near 50/50 chance of success. This
       and subsequent past game recall, consistent with Chunk       thereby allows for error prediction systems for learners during
       theory and prior chess skill classification works [51],      skill-acquisition in real-world environments.
       [52]. Moreover, initial board recognition is supported
       by a local significance peak within the first two seconds    C. Machine Learning Comparisons with Prior Work
       in Difference features.
   2) Last 2 seconds - involves subconscious checking and              Table VII compares our best Puzzle Agnostic and Informed
       internal visualisation of the planned moves, reflecting      prediction results against similar chess-related classification
       the results of [5] and further supported by a positive       tasks from prior literature using different feature types. Over-
       contribution of ”(DF) (l2) O2 β0 std” indicative of high     all, our results fall within the range reported in previous work,
       utilisation of the visual cortex.                            although direct comparison is limited by differences in tasks,
   The addition of this latter stage likely follows directly        participants and evaluation methods. Our accuracy is higher
from extending beyond skill-level classification to per-puzzle      than that reported by [42], which classified workload in chess
outcomes. While the first X seconds may be most indicative of       puzzles using EEG, despite our task (puzzle outcome predic-
skill level, it alone is an insufficient predictor of outcome, as   tion) arguably being more challenging. This difference may
novice players sometimes solve puzzles correctly and experts        be partly due to our introduction of EEG Difference features,
sometimes fail. Highlighting the need to additionally examine       combined with time segmentation at the specific EEG channels
pre-move brain activity to successfully model human multi-          shown in prior work to distinguish experts from novices.
step cognition.                                                     Nevertheless, our results slightly lag behind eye-tracking and
                                                                    MRI-based methods, which may be explained by two factors.
                                                                    First, prediction tasks are inherently more challenging than
B. Prediction Results Evaluation                                    classification tasks, and our inclusion of intermediate-level
   The LR classifier’s surprising dominance likely stemmed          players significantly blurs the separation boundaries between
from time segmentation being optimised via odds ratios from         classes, likely lowering accuracy but producing results more
the GLMM, which favours linear, independent features and            applicable to real-world scenarios. Second, our focus on in-
biases selection against non-linear models like RF and Light-       terpretability excludes neural network-based feature extraction
GBM. Moreover, LightGBM’s underperformance is likely due            and prediction, which could offer further performance gains.
to the relatively small dataset size, which causes overfitting      Moreover, when accounting for the larger class imbalance in
from excessive leaf-splitting.                                      the Puzzle Agnostic model, our EEG models show a larger
   The transition from Puzzle Agnostic to Informed mod-             accuracy increase over the baseline than [27] (+17.7% against
els yielded only a minimal accuracy gain (70.7% →                   +14.9%).
73.5%(+2.8%)). Furthermore, per-puzzle SHAP analysis                   Table VIII compares our best results against EEG-based
showed little variance in selected features across puzzles, and     inference in other domains from prior literature. Overall,

ARXIV PREPRINT                                                                                                                      16



                                                          TABLE VII
   C OMPARISON BETWEEN PRIOR MACHINE LEARNING INFERENCE IN LITERATURE AND OUR WORK , FOR CHESS AND SIMILAR MULTI - STEP GAMES .

        Accuracy      Classifier    Data Type                                   Task     Outcome                         Ref.
                                                               Classification
        90.0%         SVM           Eye Tracking, Emotion, Body posture         Chess    Skill Level Classification      [10]
        78.2%         LR            Eye Tracking                                Chess    Puzzle Outcome Classification   [27]
                                                                                         (Puzzle Agnostic)
        80.4%         RF            Eye Tracking                                Chess    Puzzle Outcome Classification   [27]
                                                                                         (Puzzle Informed)
        89.1%         RF            Eye Tracking                                Chess    Puzzle Outcome Classification   [27]
                                                                                         (Puzzle Driven)
        85.5%         SVM           MRI                                         Chess    Skill Level Classification      [11]
        53.5%         RF            EEG                                         Chess    WorkLoad Classification         [42]
                                                                Prediction
        70.7%         LR            EEG                                         Chess    Puzzle Outcome Prediction       Ours
                                                                                         (Puzzle Agnostic)
        73.5%         LR            EEG                                         Chess    Puzzle Outcome Prediction       Ours
                                                                                         (Puzzle Informed)


                                                          TABLE VIII
                   C OMPARISON BETWEEN EEG- BASED MACHINE LEARNING RESULTS ACHIEVED BY PRIOR WORKS AND OURS .

        Accuracy      Classifier    Data Type          Task                              Outcome                         Ref.
                                                               Classification
        90.0%         KNN           EEG                CAD Software                      Skill Level Classification      [20]
        98.0%         KNN           EEG                ”Temple Run”                      Skill Level Classification      [14]
        53.5%         RF            EEG                Chess                             WorkLoad Classification         [42]
                                                                Prediction
        46.0%         DT            EEG                Rock-paper-scissors               Next Move Prediction            [12]
        80.4%         LightGBM      EEG                ”Street Fighter”                  Match Outcome Prediction        [13]
        70.7%         LR            EEG                Chess                             Puzzle Outcome Prediction       Ours
                                                                                         (Puzzle Agnostic)
        73.5%         LR            EEG                Chess                             Puzzle Outcome Prediction       Ours
                                                                                         (Puzzle Informed)



there is a much wider spread of results, highly dependent              lost post-cleaning. To improve data collection and retention,
on domain, with ours placing in the middle range. Although             dry electrodes can be used to significantly reduce setup times
our prediction accuracy is lower than that presented in [13]           [61]. Moreover, data loss can be minimised through the use
for ”Street Fighter”, their methodology used 63 channels with          of live signal quality monitoring and the option to recalibrate
neural network-based feature extraction, which may limit con-          in between puzzles. Independent Component Analysis (ICA)
solidation and interpretability. Furthermore, chess represents         can be used as an effective way to remove artifacts [62], at
a unique multi-step cognitive environment without clearly              the cost of using an extra reference electrode.
defined advantages, such as reaction time in ”Street Fighter”             Another limitation was the abstraction of an entire chess
and ”Temple Run” or fine motor control in CAD software.                game to an N -step checkmate puzzle. Although it provides
Overall, our results are broadly in line with prior EEG-based          a contained environment with clear objectives, it may hinder
prediction literature, although such cross-domain comparisons          the analysis of more complex brain patterns, such as grand
should be interpreted with caution.                                    strategy formation. In addition, it produces bias towards chess
                                                                       endgame brain activity. Therefore, more general ”Find the best
                                                                       N moves” puzzles could provide a better abstraction in future
D. Limitations
                                                                       work, at the cost of removing the clarity of the objective,
   Beyond the purposeful interpretability and electrode consol-        crucial for novice/intermediate players. Finally, the binary
idation limitations, EEG data collection presented a significant       approach to puzzle outcomes fails to capture the difference
challenge. This was due to the long setup times for each               between reasonable moves and blunders, which may highlight
participant, causing a 1.5 minute soft time limit per puzzle.          the distinction between expert and novice players further.
Although the time limit was rarely reached, it could have still        Therefore, a chess engine can be used to rate moves made
introduced subtle subconscious pressure for the participants af-       by participants and calculate a score for each puzzle attempt.
fecting the EEG data. However, this did not result in increased        However, careful consideration is required when evaluating the
theta band activity. Furthermore, 13% of data collected was            sequence of multiple moves. Finally, additional experiments

ARXIV PREPRINT                                                                                                                                 17



with gender-balanced non-chess players need to be done to             novice and expert extremes. This also supports a shift towards
validate the proposed human model.                                    consumer-level hardware with greater potential for integration.
   Overall, although the latter three limitations leave room for         Secondly, using novel methods of defining feature im-
future improvement, they are common across chess-related              portance, mRMR, GLMM, and SHAP contribution analysis
literature and are not crucial for answering the research             demonstrated the superiority of Difference features (derived
questions.                                                            from comparing task- to rest-state EEG) over Task-only fea-
   Most importantly, a methodological flaw was identified after       tures. In addition, the T7-alpha pattern was revealed as the
the analysis was completed. The mRMR feature selection, as            main descriptor of puzzle solving success, lending strong
well as the GLMM-based tuning of the time segmentation                support to chunk theory and a larger visual span in expert
parameters (X, Y , T and U ), was performed on the full dataset       players. Further aided by the negative correlation with delta
prior to cross-validation. As a result, outcome information           frequencies, highlighting the subconscious nature of successful
from the test participants influenced which features were             puzzle solving.
selected, introducing data leakage. Hence, the reported predic-          Thirdly, the combination of the feature importance results
tion accuracies are optimistic in respect to unseen participants,     with prior cognition literature allowed for the creation of a hu-
representing an upper bound. When mRMR selection was                  man model of puzzle solving success. Rather than representing
instead repeated within each training fold, the accuracy of           puzzle solving as dependent on a single cognitive process, the
the Puzzle Agnostic model dropped from 70.7% to 58.4%.                proposed model distinguishes between an initial stage asso-
Nevertheless, the main contribution of this work is the two-          ciated with expertise allowing for long-term memory recall
stage human model of puzzle solving success rather than               driven search, and a final stage associated with subconscious
individual accuracies. The model is consistent with prior             evaluation of the planned move. This acts as the foundation
neurological findings, connecting prior chess cognition theory,       for a generalisable model of multi-step cognition, grounded in
and remains a valid foundation for future work.                       linking interpretable EEG features to established theories of
                                                                      chess cognition. To validate and expand upon this foundation,
E. Future Work                                                        further work should apply the model to other multi-step
                                                                      cognitive domains, such as driving, cooking, surgery, and air
   A primary direction for future work is improved feature
                                                                      traffic control, making use of virtual reality to create self-
extraction. The integration of time domain beyond time seg-
                                                                      contained, representative environments. This would allow the
mentation can eliminate the need for odd-ratio based tuning,
                                                                      generalisability of the model beyond chess to be assessed.
removing the linearity and independence bias. This can be
                                                                      Alternatively, the chess domain can be retained while focusing
done explicitly by the addition of Hjorth parameters [63] or
                                                                      on greater neurological interpretation through EEG source
implicitly by Short-Time Fourier [64] or Wavelet Transforms
                                                                      imaging using a wider range of electrodes. Moreover, future
[65] instead of Multitaper. Furthermore, the use of connectivity
                                                                      work could expand beyond checkmate puzzles to encompass
/ spatial features between channels remains untouched by this
                                                                      full games.
work. Moreover, a deeper investigation into Difference fea-
tures, especially on expressive difference metrics, could yield          Overall, our contributions aid the development of EEG-
improved results. Additionally, the presented machine learning        based error anticipation mechanisms to reduce human error.
pipeline can be expanded by performing feature selection              In addition, they support the creation of automated skill
during model creation using Recursive Feature Elimination             assessment based on brain activity in sample tasks, offering
(RFE) [66] or Univariate feature selection. Other classical           an additional metric of qualification within a field. Moreover,
models like Hidden Markov Models (HMM), which have                    neurofeedback intervention could aim to amplify specific
shown promising results in the EEG domain [67], can be                multi-step decision-making patterns in order to increase hu-
explored.                                                             man performance, pushing the field of multi-step EEG-based
   A second avenue involves deep learning approaches. Both            cognition forward.
for feature extraction, such as EEGPT [38] and in prediction
models, such as recurrent neural networks or transformers for                                      R EFERENCES
time domain incorporation. These methods would certainly im-
prove the accuracy of predictions, at the cost of interpretability.    [1] A. D. d. Groot, Thought and choice in chess, ser. Psychological studies
                                                                           ; 4. The Hague: Mouton, 1965.
                                                                       [2] E. Reingold, N. Charness, M. Pomplun, and D. Stampe, “Visual span
                       VI. C ONCLUSION                                     in expert chess players: Evidence from eye movements,” Psychological
   Despite the limitations, our study effectively examined the             science, vol. 12, pp. 48–55, 02 2001.
                                                                       [3] E. M. Reingold and N. Charness, “325Perception in chess: Evidence
feasibility of EEG-based prediction for chess puzzle outcome.              from eye movements,” in Cognitive Processes in Eye Guidance.
Providing significant contribution to the field of HCI consisting          Oxford University Press, 07 2005. [Online]. Available: https:
of 3 main points. Firstly, our results demonstrate EEG’s                   //doi.org/10.1093/acprof:oso/9780198566816.003.0014
                                                                       [4] M. Bilalić, R. Langner, R. Ulrich, and W. Grodd, “Many faces of
ability to predict per-task outcomes in complex multi-step                 expertise: Fusiform face area in chess experts and novices,” Journal
environments. This was achieved through the inclusion of                   of Neuroscience, vol. 31, no. 28, p. 10206 – 10214, 2011, cited by:
intermediate-level players and a consolidated set of EEG chan-             142; All Open Access, Bronze Open Access. [Online]. Available:
                                                                           https://www.scopus.com/inward/record.uri?eid=2-s2.0-79960418084&
nels, facilitating application to real-world scenarios, which              doi=10.1523%2fJNEUROSCI.5727-10.2011&partnerID=40&md5=
are likely to contain continuous skill levels rather than only             ee26ac1933bb1154db3142e5f5e8c5d1

ARXIV PREPRINT                                                                                                                                                18



 [5] F. T. Rocha, L. R. D. Silva, F. H. G. Cesar, G. A. Giraldi, and C. E.         [21] M. Spüler and C. Niethammer, “Error-related potentials during continu-
     Thomaz, “Chess experience and eeg brain cortical organisation: An                  ous feedback: using eeg to detect errors of different type and severity,”
     analysis using entropy, multivariate statistics and loreta sources,” in            Frontiers in Human Neuroscience, vol. 9, p. 155, 2015.
     2017 30th SIBGRAPI Conference on Graphics, Patterns and Images                [22] F. Iwane, A. Sobolewski, R. Chavarriaga, and J. del R. Millán, “Eeg
     (SIBGRAPI), 2017, pp. 185–192.                                                     error-related potentials encode magnitude of errors and individual
 [6] S. Villafaina, M. A. Castro, T. Pereira, A. Carvalho Santos, and                   perceptual thresholds,” iScience, vol. 26, no. 9, p. 107524, 2023.
     J. P. Fuentes-Garcı́a, “Neurophysiological and autonomic responses                 [Online]. Available: https://www.sciencedirect.com/science/article/pii/
     of high and low level chess players during difficult and easy                      S2589004223016012
     chess endgames – a quantitative eeg and hrv study,” Physiology                [23] S. M. Lundberg and S.-I. Lee, “A unified approach to interpreting model
     & Behavior, vol. 237, p. 113454, 2021. [Online]. Available:                        predictions,” arXiv preprint, 2017.
     https://www.sciencedirect.com/science/article/pii/S0031938421001463           [24] B. Tatler, N. Wade, H. Kwan, J. Findlay, and B. Velichkovsky, “Yarbus,
 [7] S. Villafaina, D. Collado-Mateo, R. Cano-Plasencia, N. Gusi, and                   eye movements, and vision,” i-Perception, vol. 1, pp. 7–27, 07 2010.
     J. P. Fuentes, “Electroencephalographic response of chess players             [25] N. Charness, E. M. Reingold, M. Pomplun, and D. M. Stampe, “The
     in decision-making processes under time pressure,” Physiology                      perceptual aspect of skilled performance in chess: evidence from eye
     & Behavior, vol. 198, pp. 140–143, 2019. [Online]. Available:                      movements,” Memory & Cognition, vol. 29, no. 8, pp. 1146–1152, Dec.
     https://www.sciencedirect.com/science/article/pii/S0031938418309351                2001.
 [8] J. P. Fuentes-Garcı́a, S. Villafaina, D. Collado-Mateo, R. Cano-Plasencia,    [26] H. Sheridan and E. M. Reingold, “Chess players’ eye movements reveal
     and N. Gusi, “Chess players increase the theta power spectrum when                 rapid recognition of complex visual patterns: Evidence from a chess-
     the difficulty of the opponent increases: An EEG study,” International             related visual search task,” Journal of Vision, vol. 17, no. 3, pp. 4–4,
     Journal of Environmental Research and Public Health, vol. 17, no. 1,               2017.
     p. 46, 2019.                                                                  [27] V. Sukhorukov, S. Gostilovich, and A.-H. Phan, “Effect of visual
 [9] V. Sari-Sarraf, J. Vakili, S. M. Tabatabaei, and A. Golizadeh, “The                attention on the outcome of a chess game,” Computers in Human
     effect of 12 weeks of chess-based training under time pressure on some             Behavior Reports, vol. 22, p. 100998, 2026. [Online]. Available:
     electroencephalographic and skill indices in chess players,” Journal               https://www.sciencedirect.com/science/article/pii/S2451958826000722
     of Sport and Exercise Physiology, vol. 16, no. 4, pp. 98–111, 2024.           [28] J. Hänggi, K. Brütsch, A. M. Siegel, and L. Jäncke, “The architecture
     [Online]. Available: https://joeppa.sbu.ac.ir/article 104177.html                  of the chess player’s brain,” Neuropsychologia, vol. 62, pp. 152–
[10] A. Guntz, R. Balzarini, D. Vaufreydaz, and J. L. Crowley, “Multimodal              162, 2014. [Online]. Available: https://www.sciencedirect.com/science/
     observation and classification of people engaged in problem solving:               article/pii/S0028393214002395
     Application to chess players,” Multimodal Technologies and Interaction,       [29] X. Duan, S. He, W. Liao, D. Liang, L. Qiu, L. Wei, Y. Li, C. Liu,
     vol. 2, no. 2, p. 11, 2018.                                                        Q. Gong, and H. Chen, “Reduced caudate volume and enhanced striatal-
[11] L. Song, H. Yang, M. Yang, D. Liu, Y. Ge, J. Long, and P. Dong, “Pro-              dmn integration in chess experts,” NeuroImage, vol. 60, no. 2, pp. 1280–
     fessional chess expertise modulates whole brain functional connectivity            1286, 2012.
     pattern homogeneity and couplings,” vol. 16, no. 2, pp. 587–595, Apr.         [30] M. Bilalić, R. Langner, M. Erb, and W. Grodd, “Mechanisms and neural
     2022, epub 2021-08-28.                                                             basis of object and pattern recognition: A study with chess experts,”
                                                                                        Journal of Experimental Psychology: General, vol. 139, no. 4, pp. 728–
[12] Z. He, L. Cui, S. Zhang, and G. He, “Predicting rock-paper-scissors
                                                                                        742, 2010.
     choices based on single-trial eeg signals,” Psych Journal, vol. 13, no. 1,
                                                                                   [31] L. Song, Q. Peng, S. Liu, and J. Wang, “Changed hub and functional
     pp. 19–30, Feb. 2024, epub 2023 Oct 31.
                                                                                        connectivity patterns of the posterior fusiform gyrus in chess experts,”
[13] S. Minami, H. Koyama, K. Watanabe, N. Saijo, and M. Kashino,
                                                                                        vol. 14, no. 3, pp. 797–805, Jun. 2020.
     “Prediction of esports competition outcomes using eeg data from expert
                                                                                   [32] G. H. Klem, H. Lüders, H. H. Jasper, and C. E. Elger, “The ten-twenty
     players,” Computers in Human Behavior, vol. 160, p. 108351, 2024.
                                                                                        electrode system of the international federation. the international
     [Online]. Available: https://www.sciencedirect.com/science/article/pii/
                                                                                        federation of clinical neurophysiology.” Electroencephalography and
     S074756322400219X
                                                                                        clinical neurophysiology. Supplement, vol. 52, pp. 3–6, 1999. [Online].
[14] T. Hafeez, S. M. Umar Saeed, A. Arsalan, S. M. Anwar, M. U. Ashraf,                Available: https://api.semanticscholar.org/CorpusID:27778550
     and K. Alsubhi, “Eeg in game user analysis: A framework for expertise         [33] R. M. Aileni, S. Pasca, and A. Florescu, “Eeg-brain activity
     classification during gameplay,” vol. 16, no. 6, p. e0246913.                      monitoring and predictive analysis of signals using artificial neural
[15] M. Zhang, B. Qian, J. Gao, S. Zhao, Y. Cui, Z. Luo, K. Shi, and E. Yin,            networks,” Sensors, vol. 20, no. 12, 2020. [Online]. Available:
     “Recent advances in portable dry electrode eeg: Architecture and                   https://www.mdpi.com/1424-8220/20/12/3346
     applications in brain-computer interfaces,” Sensors, vol. 25, no. 16, 2025.   [34] H. S. Khansari, M. Abbaszadeh, G. H. Joonaghany, H. Mohagerani,
     [Online]. Available: https://www.mdpi.com/1424-8220/25/16/5215                     and F. Faraji, “Epileptic seizure prediction using a combination of
[16] S. Armand Larsen, L. Klok, W. Lehn-Schiøler, R. Gatej, and                         deep learning, time–frequency fusion methods, and discrete wavelet
     S. Beniczky, “Low-cost portable eeg device for bridging the diagnostic             analysis,” Algorithms, vol. 18, no. 8, 2025. [Online]. Available:
     gap in resource-limited areas,” Epileptic Disorders, vol. 26, no. 5, pp.           https://www.mdpi.com/1999-4893/18/8/492
     694–700, 2024. [Online]. Available: https://onlinelibrary.wiley.com/doi/      [35] M. Changizi, S. Rashidi, and M. Zolfagharzadeh-Kermani, “Applying
     abs/10.1002/epd2.20266                                                             the parametric learning tactic along with the welch signal processing
[17] H. Li, H. Shin, L. Sentis, K.-C. Siu, J. del R. Millán, and                       technique in designing a depression recognition system using
     N. Lu, “Combining vr with electroencephalography as a frontier of                  electroencephalogram,” Biomedical Signal Processing and Control, vol.
     brain-computer interfaces,” Device, vol. 2, no. 6, p. 100425, 2024.                108, p. 107921, 2025. [Online]. Available: https://www.sciencedirect.
     [Online]. Available: https://www.sciencedirect.com/science/article/pii/            com/science/article/pii/S174680942500432X
     S2666998624002680                                                             [36] P. Welch, “The use of fast fourier transform for the estimation of power
[18] F. Chiossi, C. Ou, C. Gerhardt, F. Putze, and S. Mayer, “Designing                 spectra: A method based on time averaging over short, modified peri-
     and evaluating an adaptive virtual reality system using eeg frequencies            odograms,” IEEE Transactions on Audio and Electroacoustics, vol. 15,
     to balance internal and external attention states,” International                  no. 2, pp. 70–73, 1967.
     Journal of Human-Computer Studies, vol. 196, p. 103433, 2025.                 [37] B. Blankertz, R. Tomioka, S. Lemm, M. Kawanabe, and K.-r. Muller,
     [Online]. Available: https://www.sciencedirect.com/science/article/pii/            “Optimizing spatial filters for robust eeg single-trial analysis,” IEEE
     S1071581924002167                                                                  Signal Processing Magazine, vol. 25, no. 1, pp. 41–56, 2008.
[19] S. Lanini-Maggi, I. T. Ruginski, T. F. Shipley, C. Hurter, A. T.              [38] G. Wang, W. Liu, Y. He, C. Xu, L. Ma, and H. Li, “Eegpt: Pretrained
     Duchowski, B. B. Briesemeister, J. Lee, and S. I. Fabrikant, “Assessing            transformer for universal and reliable representation of eeg signals,”
     how visual search entropy and engagement predict performance in a                  in Advances in Neural Information Processing Systems, A. Globerson,
     multiple-objects tracking air traffic control task,” Computers in Human            L. Mackey, D. Belgrave, A. Fan, U. Paquet, J. Tomczak, and C. Zhang,
     Behavior Reports, vol. 4, p. 100127, 2021.                                         Eds., vol. 37. Curran Associates, Inc., 2024, pp. 39 249–39 280.
[20] M. Z. Baig and M. Kavakli, “Expertise classification using functional              [Online]. Available: https://proceedings.neurips.cc/paper files/paper/
     brain networks and normalized transfer entropy of eeg in design                    2024/file/4540d267eeec4e5dbd9dae9448f0b739-Paper-Conference.pdf
     applications,” in Proceedings of the 2019 11th International Conference       [39] D. Kostas, S. Aroca-Ouellette, and F. Rudzicz, “Bendr: using
     on Computer and Automation Engineering, ser. ICCAE 2019. New                       transformers and a contrastive self-supervised learning task to learn
     York, NY, USA: Association for Computing Machinery, 2019, p.                       from massive amounts of eeg data,” 2021. [Online]. Available:
     41–46. [Online]. Available: https://doi.org/10.1145/3313991.3314020                https://arxiv.org/abs/2101.12037

ARXIV PREPRINT                                                                                                                                               19



[40] G. Ke, Q. Meng, T. Finley, T. Wang, W. Chen, W. Ma, Q. Ye, and T.-Y.             and divergent thinking,” Neuropsychologia, vol. 49, pp. 3505–11, 09
     Liu, “Lightgbm: a highly efficient gradient boosting decision tree,” in          2011.
     Proceedings of the 31st International Conference on Neural Information      [60] D. Schwab, M. Benedek, I. Papousek, E. M. Weiss, and A. Fink,
     Processing Systems, ser. NIPS’17.        Red Hook, NY, USA: Curran               “The time-course of EEG alpha power changes in creative ideation,”
     Associates Inc., 2017, p. 3149–3157.                                             Frontiers in Human Neuroscience, vol. 8, p. 310, 2014. [Online].
[41] S. Anwar, S. M. Saeed, and M. Majid, “Classification of expert-novice            Available: https://doi.org/10.3389/fnhum.2014.00310
     level of mobile game players using electroencephalography,” 12 2016,        [61] N. M. Ehrhardt, C. Niehoff, A.-C. Oßwald, D. Antonenko, G. Lucchese,
     pp. 315–318.                                                                     and R. Fleischmann, “Comparison of dry and wet electroencephalogra-
[42] M. Russell, S. Youkeles, W. Xia, K. Zheng, A. Shah, and R. J. Jacob,             phy for the assessment of cognitive evoked potentials and sensor-level
     “Decoding chess puzzle play and standard cognitive tasks for bci: A              connectivity,” Frontiers in Neuroscience, vol. 18, 2024.
     low-cost eeg study,” arXiv preprint arXiv:2505.07592, 2025. [Online].       [62] J. Iriarte, E. Urrestarazu, M. Valencia, M. Alegre, A. Malanda, C. Viteri,
     Available: https://arxiv.org/html/2505.07592v1                                   and J. Artieda, “Independent component analysis as a tool to eliminate
[43] M. Jas, D. A. Engemann, Y. Bekhti, F. Raimondo, and A. Gramfort,                 artifacts in eeg: a quantitative study,” Journal of Clinical Neurophysiol-
     “Autoreject: Automated artifact rejection for meg and eeg data,”                 ogy, vol. 20, no. 4, pp. 249–257, 2003.
     NeuroImage, vol. 159, pp. 417–429, 2017. [Online]. Available:               [63] B. Hjorth, “Eeg analysis based on time domain properties,”
     https://www.sciencedirect.com/science/article/pii/S1053811917305013              Electroencephalography and Clinical Neurophysiology, vol. 29, no. 3,
[44] T. Mullen, C. Kothe, Y. M. Chi, A. Ojeda, T. Kerth, S. Makeig,                   pp. 306–310, 1970. [Online]. Available: https://www.sciencedirect.com/
     G. Cauwenberghs, and T.-P. Jung, “Real-time modeling and 3d visu-                science/article/pii/0013469470901434
     alization of source dynamics and connectivity using wearable eeg,” in       [64] J. Allen and L. Rabiner, “A unified approach to short-time fourier
     2013 35th Annual International Conference of the IEEE Engineering in             analysis and synthesis,” Proceedings of the IEEE, vol. 65, no. 11, pp.
     Medicine and Biology Society (EMBC), 2013, pp. 2184–2187.                        1558–1564, 1977.
[45] D. Smerdon, A. Boyd, D. Reizniece, and A. Sorokina, “Report:                [65] A. Grossmann and J. Morlet, “Decomposition of hardy functions
     2026 fide gender equality in chess index (geci),” FIDE and The                   into square integrable wavelets of constant shape,” SIAM Journal on
     University of Queensland, Tech. Rep., 2026. [Online]. Available:                 Mathematical Analysis, vol. 15, no. 4, pp. 723–736, 1984. [Online].
     https://doi.org/10.14264/9ec1c7e                                                 Available: https://doi.org/10.1137/0515056
[46] Neuroelectrics,        Neuroelectrics      ®       Enobio       Instruc-    [66] I. Guyon, J. Weston, S. Barnhill, and V. Vapnik, “Gene selection for
     tions      for     use.       imotions.com,     Oct      2022.      [On-         cancer classification using support vector machines,” Machine Learning,
     line]. Available: https://imotions.com/wp-content/uploads/2022/09/               vol. 46, no. 1–3, pp. 389–422, 2002.
     Enobio-user-manual-NE UM002 EN 4.0.pdf                                      [67] A. H. Song, L. Chlón, H. Soulat, J. Tauber, S. Subramanian, D. Ba,
[47] S. Blum, N. S. J. Jacobsen, M. G. Bleichner, and S. Debener, “A                  and M. J. Prerau, “Multitaper infinite hidden markov model for eeg,” in
     riemannian modification of artifact subspace reconstruction for eeg              Annual International Conference of the IEEE Engineering in Medicine
     artifact handling,” Frontiers in Human Neuroscience, vol. Volume 13              and Biology Society (EMBC), 2019, pp. 5803–5807.
     - 2019, 2019. [Online]. Available: https://www.frontiersin.org/journals/    [68] S. R. Gunn et al., “Support vector machines for classification and
     human-neuroscience/articles/10.3389/fnhum.2019.00141                             regression,” ISIS technical report, vol. 14, no. 1, pp. 5–16, 1998.
[48] D. Hazarika, K. N. Vishnu, R. Ransing, and C. N. Gupta, “Dynamical          [69] L. Breiman, “Random forests,” vol. 45, no. 1, pp. 5–32, 2001.
     embedding of single-channel electroencephalogram for artifact subspace      [70] T. Cover and P. Hart, “Nearest neighbor pattern classification,” IEEE
     reconstruction,” Sensors, vol. 24, no. 20, p. 6734, 2024.                        Transactions on Information Theory, vol. 13, no. 1, pp. 21–27, 1967.
[49] J. V. Candy, “Multipaper spectral estimation: An alternative to
     the welch periodogram approach,” Lawrence Livermore National
     Laboratory (LLNL), Livermore, CA (United States), Tech. Rep., 09
     2019. [Online]. Available: https://www.osti.gov/biblio/1560107
[50] D. B. Percival and A. T. Walden, “Spectral analysis for physical
     applications : multitaper and conventional univariate techniques,”
     Technometrics, vol. 38, pp. 294–294, 1996. [Online]. Available:
     https://api.semanticscholar.org/CorpusID:123118575
[51] P. J. Blignaut, T. R. Beelders, and C.-Y. So, “The visual span of
     chess players,” in Proceedings of the 2008 Symposium on Eye Tracking
     Research & Applications, ser. ETRA ’08. New York, NY, USA:
     Association for Computing Machinery, 2008, p. 165–171. [Online].
     Available: https://doi.org/10.1145/1344471.1344514
[52] A. Groot and F. Gobet, Perception and memory in chess: Heuristics of
     the professional eye. Van Gorcum & Co, 01 1996.
[53] J. Pek and D. Flora, “Reporting effect sizes in original psychological
     research: A discussion and tutorial,” Psychological Methods, vol. 23, pp.
     208–225, 03 2017.
[54] M. Powell, “The bobyqa algorithm for bound constrained optimization
     without derivatives,” Technical Report, Department of Applied Mathe-
     matics and Theoretical Physics, 01 2009.
[55] C. Ding and H. Peng, “Minimum redundancy feature selection from
     microarray gene expression data,” in Computational Systems Bioin-
     formatics. CSB2003. Proceedings of the 2003 IEEE Bioinformatics
     Conference. CSB2003, 2003, pp. 523–528.
[56] M. Safari, R. Shalbaf, S. Bagherzadeh, and A. Shalbaf, “Classification
     of mental workload using brain connectivity and machine learning on
     electroencephalogram data,” Scientific Reports, vol. 14, no. 1, p. 9153,
     2024.
[57] M. Matsuo, T. Higuchi, T. Ichibakase, H. Suyama, R. Takahara, and
     M. Nakamura, “Differences in electroencephalography power levels be-
     tween poor and good performance in attentional tasks,” Brain Sciences,
     vol. 14, no. 6, p. 527, 2024.
[58] K. Takahashi, B. Glinski, M. A. Salehinejad, A. Jamil, A. Y.-C. Chang,
     M.-F. Kuo, and M. A. Nitsche, “Induction and stabilization of delta
     frequency brain oscillations by phase-synchronized rtms and tacs,” Brain
     Stimulation, vol. 17, no. 5, pp. 1086–1097, 2024. [Online]. Available:
     https://www.sciencedirect.com/science/article/pii/S1935861X24001578
[59] M. Benedek, S. Bergner, T. Könen, A. Fink, and A. Neubauer, “Eeg
     alpha synchronization is related to top-down processing in convergent

ARXIV PREPRINT                                                                                                                                             20



                                                                      A PPENDIX A
                                                                    C HESS P UZZLES

                                                                TABLE IX
  I NFORMATION ABOUT EACH INDIVIDUAL CHESS PUZZLE . 1 MEANS THE PUZZLE WAS REMOVED FROM THE FINAL DATASET. P UZZLE DIFFICULT WAS
   TAKEN FROM THE OFFICIAL L ICHESS . COM RATING . 2 MEANS TO EXPLICIT PUZZLE DIFFICULTY RATING WAS GIVEN FOR THAT PUZZLE , THE VALUE
  SHOWN WAS INTERPOLATED BASED ON SIMILAR PUZZLES IN ITS CATEGORY. T HE S PEARMAN CORRELATION BETWEEN THE PERCENTAGE SOLVED IN
                         OUR STUDY AND L ICHESS . COM PUZZLE DIFFICULTY WAS −0.73 WITH A P - VALUE OF ≈ 0.000.


                                     Puzzle Number        Lichess ID     N Moves       Percentage Solved      Difficulty
                                           Test1             H3nsw            1               76%                1072
                                              1            jJoIEWAr           1               43%                1721
                                              2            T0t5Ft5u           1               52%                1659
                                              3           gm082G29            1               43%                1593
                                              4            sgNh3vno           1               62%                1408
                                              5             J9IXkrIe          1               43%                1812
                                              6           twPmwZnf            1               38%                1940
                                              7               n9xZe           2               76%                1317
                                              8              Dg1eK            2               71%                1383
                                              9              kQQCx            2               67%                1522
                                             10              a8A1x            2               57%                1732
                                             11              G2uIw            2               62%                1484
                                             12                tkIfx          3               43%                1564
                                             13             hMXTA             3               86%                1510
                                             14              wGDfT            4               55%                1340
                                             15              2eHYb            4               80%                1434
                                             16              5qFMq            4               50%                1447
                                             17            o8XJxezo           3               5%                20652
                                             18              E9Hod            5               45%                1475
                                             19               iZTfc           5               30%                1826
                                             20              r8YXR            5               55%                1384
                                             21             ORJOV             5               45%                1560
                                            221          zBmQC9mx             2               0%                21202


                                                                   A PPENDIX B
                                                            DATA C LEANING E XAMPLES




Fig. 20. Example of a rejection log produced by Autoreject for participant 1’s rest data. Green represents good/kept epochs. Blue represents interpolated/kept
epochs. Red represents bad/dropped epochs.

ARXIV PREPRINT                                                                                                                                             21



                               Before Cleaning                                                                 After Cleaning




                                     Epoch Number                                                                 Epoch Number


Fig. 21. A section of EEG data taken from participant 3, puzzle 3, before and after data cleaning.

                                                                       A PPENDIX C
                                                                 C LASSIFIER C OMPARISON

                                                                      TABLE X
                                            C OMPARISON OF CLASSIFIERS FOR EEG FEATURE - BASED PREDICTION

           Classifier                   Advantages                                           Disadvantages

           Logistic     Regression      Logistic Regression has strong inbuilt inference     The application of logistic regression is limited to a lin-
           (LR)                         by assigning coefficient values to each fea-         early separable feature space. In addition, multicollinear-
                                        ture. Furthermore, it uses the same structure as     ity of EEG features could negatively impact the co-
                                        GLMM, benefiting from its use in time segmen-        efficients chosen by the model, resulting in incorrect
                                        tation hyperparameter tuning.                        inference of importance. However, SHAP contribution
                                                                                             analysis aims to remedy this potential issue.
           Support Vector Ma-           SVMs perform well on high-dimensional data.          The suitability of SVMs to the data depends highly on
           chines (SVM) [68]            In addition, utilizing different kernel functions,   the kernel used. Moreover, SVM portray hypersensitivity
                                        SVMs can capture nonlinear relations in EEG.         to C and gamma hyperparameters, leading to overfitting.
           Random Forest (RF)           RF can handle non-linear relations in the data.      The performance of RF is very sensitive to the chosen
           [69]                         Moreover, the model is robust to outliers and        depth, often resulting in overfitting. Furthermore, RF
                                        noise, which is common in EEG features.              only allows for step functions. Therefore, extrapolating
                                                                                             a feature beyond its minimum or maximum keeps the
                                                                                             prediction fixed at a constant value.
           Gaussian         Naive       NB has shown to be effective on small datasets       The model assumes the independence of features, which
           Bayes (NB)                   while being able to handle high-dimensional          the EEG data of nearby electrodes violates. Furthermore,
                                        features                                             the model operates under the assumption that the data is
                                                                                             normally distributed. This is aided by the use of a log
                                                                                             transform in the feature extraction process.
           K-Nearest Neighbour          KNNs are non-parametric, which allows the            The performance of KNN is highly dependent on the
           (KNN) [70]                   capturing of complex patterns in EEG data.           choice of K. Moreover, KNNs struggle with extrapolation
                                        Furthermore, they provide strong interpretability    of data, which may be critical when processing outliers
                                        and potential for generalisation.                    in EEG data
           LightGBM [40]                LightGBM splits the tree leaf-wise, which has        The leaf-wise splitting approach, combined with smaller
                                        been shown to result in higher accuracy when         datasets, can cause the model to overfit.
                                        compared to other boosting methods.

ARXIV PREPRINT                                                                                                                     22



                                                             A PPENDIX D
                                                          H YPERPARAMETERS

                                                           TABLE XI
 B EST H YPERPARAMETER FOUND DURING GRID SEARCH FOR P UZZLE AGNOSTIC AND P UZZLE I NFORMED MODELS TRAINED ON ALL DATA AND USED
                                               FOR SHAP CONTRIBUTION ANALYSIS .


                                    Model Type        Classifier              Hyperparameters
                                  Puzzle Agnostic        LR        Solver: ’liblinear’, Penalty: ’l2’, C: 0.01
                                  Puzzle Informed        LR         Solver: ’saga’, Penalty: ’l2’, C: 0.01



                                                              TABLE XII
     B EST H YPERPARAMETER FOUND DURING GRID SEARCH FOR INDIVIDUALLY TRAINED PUZZLES USING A LR CLASSIFIER USED FOR SHAP
 CONTRIBUTION ANALYSIS . [1] P UZZLE 17 CONTAINED ONLY ONE SUCCESSFUL SOLVE SAMPLE , MAKING CV TRAINING IMPRACTICAL . T HEREFORE , A
                                           MOST COMMON CLASS PREDICTOR WAS USED INSTEAD .


                                         Puzzle Number                 Hyperparameters
                                                1             Solver: liblinear, Penalty: l2, C: 0.01
                                                2                Solver: saga, Penalty: l1, C: 10
                                                3             Solver: liblinear, Penalty: l2, C: 0.01
                                                4               Solver: saga, Penalty: l1, C: 0.01
                                                5                Solver: saga, Penalty: l2, C: 1
                                                6             Solver: liblinear, Penalty: l1, C: 0.01
                                                7                Solver: saga, Penalty: l2, C: 1
                                                8               Solver: saga, Penalty: l1, C: 0.01
                                                9                Solver: saga, Penalty: l2, C: 1
                                               10                Solver: saga, Penalty: l2, C: 1
                                               11              Solver: liblinear, Penalty: l2, C: 10
                                               12             Solver: liblinear, Penalty: l1, C: 0.01
                                               13               Solver: saga, Penalty: l1, C: 0.01
                                               14               Solver: saga, Penalty: l1, C: 0.1
                                               15                Solver: saga, Penalty: l1, C: 10
                                               16                Solver: saga, Penalty: l2, C: 1
                                              17[1]                      Training Skipped
                                               18             Solver: liblinear, Penalty: l1, C: 0.01
                                               19             Solver: liblinear, Penalty: l2, C: 0.01
                                               20                Solver: saga, Penalty: l1, C: 10
                                               21                Solver: saga, Penalty: l2, C: 1

ARXIV PREPRINT                                                                                                                                                                                                                                   23



                                                                                                   A PPENDIX E
                                                                                      C UMULATIVE SHAP CONTRIBUTION G RAPHS


                                                   SHAP Feature Importance: Individual & Cumulative Contribution (Agnostic)
                               5                                                                                                                                                                                      100


                               4                                                                                                                                                                                      80




                                                                                                                                                                                                                           Cumulative % of Total |SHAP|
Individual % of Total |SHAP|




                                                                                                                                   22 feats 70%
                               3                                                                                                                                                                                      60

                                                                                                    15 feats 50%
                               2                                                                                                                                                                                      40


                               1                                                                                                                                                                                      20


                               0                                                                                                                                                                                      0
                                     1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40
                                                                                                     Feature Rank (by |SHAP|)
                                                                                            Individual % of Total |SHAP|      Cumulative %

Fig. 22. Cumulative SHAP contribution across the 40 features of the Puzzle Agnostic model.



                                                  SHAP Feature Importance: Individual & Cumulative Contribution (Informed)
                                                                                                                                                                                                                      100
                               3.5

                               3.0                                                                                                                                                                                    80




                                                                                                                                                                                                                           Cumulative % of Total |SHAP|
Individual % of Total |SHAP|




                               2.5                                                                                     29 feats 70%
                                                                                                                                                                                                                      60
                               2.0
                                                                                           19 feats 50%
                               1.5                                                                                                                                                                                    40

                               1.0
                                                                                                                                                                                                                      20
                               0.5

                               0.0                                                                                                                                                                                    0
                                      1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61
                                                                                                      Feature Rank (by |SHAP|)
                                                                                            Individual % of Total |SHAP|       Cumulative %

Fig. 23. Cumulative SHAP contribution across the 61 features of the Puzzle Informed model.

ARXIV PREPRINT                                                                                                                        24



                                                              A PPENDIX F
                                             P ER -P UZZLE T RAINED SHAP C ONTRIBUTION

                                                               TABLE XIII
             T OP -5 SHAP C ONTRIBUTING FEATURES FOR EACH INDIVIDUALLY TRAINED PUZZLE USING LR TRAINED ON A LL FEATURE SET.

    Puzzle     Feature Name                 Mean Abs. SHAP Value
               (DF) (FULL) T7 δ std                        0.049
               (DF) (l2) T7 β1 min                         0.033
    1          (DF) (l2) F4 γ1 min                         0.030
               (DF) (f16) O2 β1 max                        0.029
               (DF) (l2) F3 θ min                          0.029
               (TF) (l2) F3 γ0 mean                        1.666         Puzzle   Feature Name                 Mean Abs. SHAP Value
               (DF) (l2) T7 β1 min                         1.035         12       No measurable contribution
    2          (DF) (l2) P7 γ1 min                         1.023
               (TF) (FULL) F3 α1 max                       0.738         13       No measurable contribution
               (DF) (l2u1) O2 β0 std                       0.558         14       No measurable contribution
               (DF) (f16) O2 β0 mean                       0.032                  (DF) (f16) T7 β1 min                        2.077
               (TF) (f30) T7 α0 max                        0.026                  (DF) (FULL) O1 γ1 mean                      0.936
    3          (DF) (FULL) O1 γ1 max                       0.026         15       (DF) (l2) O1 γ1 mean                        0.806
               (DF) (l2) O1 γ0 mean                        0.025                  (DF) (l2) P7 γ1 min                         0.658
               (TF) (FULL) F3 α1 max                       0.024                  (DF) (f16) O2 β0 mean                       0.463
    4          No measurable contribution                                         (DF) (l2u1) T7 α1 max                       0.850
               (DF) (f16) P7 β0 mean                       0.646                  (TF) (l10u1) P4 β0 min                      0.815
               (DF) (FULL) T7 δ std                        0.633         16       (DF) (l2) F3 θ min                          0.626
    5          (TF) (l10u1) P4 β0 min                      0.508                  (TF) (f30) T7 α0 max                        0.580
               (DF) (f16) F4 β1 mean                       0.489                  (DF) (l2) O2 θ min                          0.393
               (TF) (l10u1) F4 θ min                       0.388         17       No measurable contribution
    6          No measurable contribution                                18       No measurable contribution
               (DF) (f16) P8 γ0 mean                       0.481                  (DF) (l2) T7 δ min                          0.030
               (DF) (f16) T7 β1 min                        0.468                  (DF) (FULL) T7 α1 max                       0.030
    7          (DF) (f16) P8 γ1 mean                       0.428         19       (DF) (l2) F3 θ min                          0.028
               (DF) (f16) F4 β1 mean                       0.324                  (DF) (f16) T7 α1 max                        0.028
               (DF) (l2) P7 δ min                          0.242                  (DF) (l2) P8 δ min                          0.027
    8          No measurable contribution                                         (DF) (l2u1) T7 α1 max                       1.449
               (DF) (f16) P7 β0 mean                       0.824                  (TF) (FULL) F3 α1 max                       1.389
               (DF) (l2) P4 γ1 min                         0.429         20       (DF) (l2) P7 γ1 min                         1.324
    9          (TF) (FULL) P4 δ max                        0.392                  (DF) (l2u1) O2 β0 std                       0.753
               (TF) (l2) F3 γ0 mean                        0.371                  (DF) (l2) O2 β0 std                         0.753
               (TF) (FULL) F3 α1 max                       0.369                  (DF) (l2u1) T7 α1 max                       0.535
               (DF) (l2) P4 γ1 min                         0.435                  (DF) (FULL) O1 α1 std                       0.490
               (DF) (l2) P8 δ min                          0.415         21       (DF) (f16) T7 α1 max                        0.475
    10         (DF) (l2) T7 δ mean                         0.350                  (DF) (l2) P8 δ mean                         0.395
               (DF) (l2) P8 δ mean                         0.339                  (DF) (l2) P8 δ min                          0.375
               (DF) (f16) P7 β1 max                        0.323
               (DF) (f16) T7 β1 min                        1.115
               (DF) (l2) O2 β0 std                         0.904
    11         (DF) (l2u1) O2 β0 std                       0.904
               (DF) (l2) T7 β1 min                         0.788
               (DF) (l2) T7 δ mean                         0.701

