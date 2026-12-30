<!-- source: library/preprints/arXiv/2026/2026 - Audio for Sports Highlight Detection A Comparative Empirical Study - Xu et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.17923 -->
<!-- authors: Hao Xu; Meenakshi Sarkar; Vishnu Raj; David Gunawan -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Audio for Sports Highlight Detection: A Comparative Empirical Study

                                          Audio for Sports Highlight Detection: A Comparative Empirical
                                                                      Study
                                                                                 Hao Xu∗                                                            Meenakshi Sarkar
                                                                      Deakin University                                                          Dolby Laboratories Inc.
                                                                    Melbourne, Australia                                                            Bangalore, India
                                                              august.xu@research.deakin.edu.au                                                 meenakshi.sarkar@dolby.com

                                                                                Vishnu Raj                                                            David Gunawan
                                                                      Dolby Laboratories Inc.                                                      Dolby Laboratories Inc.
                                                                         Bangalore, India                                                            Sydney, Australia
arXiv:2609.17923v1 [cs.CV] 15 Sep 2026




                                                                      vishnu.raj@dolby.com                                                          dguna@dolby.com

                                         Abstract                                                                                ACM Reference Format:
                                         Sports highlight detection aims to identify the most exciting and                       Hao Xu, Meenakshi Sarkar, Vishnu Raj, and David Gunawan. 2026. Audio
                                                                                                                                 for Sports Highlight Detection: A Comparative Empirical Study. In 9th
                                         meaningful moments from long sports videos. While existing meth-
                                                                                                                                 Int. Workshop on Multimedia Content Analysis in Sports (MMSports ’26),
                                         ods often emphasize visual or visual-language representations,                          November 10–14, 2026, Rio de Janeiro, Brazil. ACM, New York, NY, USA,
                                         sports videos contain rich audio cues, including commentator speech,                    9 pages. https://doi.org/10.1145/3841455.3841533
                                         crowd reactions, whistles, ball impacts, and referee calls. In this
                                         work, we revisit the role of audio in sports highlight detection and
                                         ask a simple question: how far can audio alone go? We construct
                                         lightweight audio-only baselines using pretrained audio representa-                     1   Introduction
                                         tions and compare them with visual-only and audio-visual methods                        Sport is one of the largest and most influential media industries
                                         on the SV-Highlights benchmark. Surprisingly, our audio-only GRU                        worldwide, with broadcasting forming a central component of
                                         baseline achieves strong performance and outperforms several exist-                     its commercial and cultural value [32]. Beyond live broadcasting,
                                         ing audio-visual methods under our supervised evaluation setting.                       sports highlights have become an increasingly important format
                                         Furthermore, a simple audio-visual fusion baseline achieves the best                    for content consumption, allowing viewers to quickly access the
                                         performance across all metrics, indicating that audio and visual cues                   most exciting and meaningful moments without watching an en-
                                         provide complementary information. To better understand the con-                        tire match or event [8, 17], meanwhile enabling many downstream
                                         tribution of audio, we conduct source-separated analysis and show                       tasks including video summarization, recommendation, editing and
                                         that vocal/commentary audio is more informative than background-                        browsing [1].
                                         only audio, while their combination performs best. We also analyze                         Sports highlight detection is an important problem in video un-
                                         interpretable audio cues and find that highlight clips exhibit higher                   derstanding. Unlike generic video classification, highlight detection
                                         RMS loudness, peak loudness, and mid-frequency energy than non-                         requires models to identify not only what happens in a video, but
                                         highlight clips, although substantial distribution overlap indicates                    also whether an event is sufficiently important, exciting, or conse-
                                         that loudness alone is insufficient. Our findings suggest that audio                    quential to be considered as a highlight [7]. This requires temporal
                                         is an underexplored but highly informative modality for sports                          understanding beyond isolated frames or short clips, since the dif-
                                         highlight detection and should be treated as a primary signal rather                    ference between a routine play and a highlight-worthy moment
                                         than merely an auxiliary cue.                                                           often depends on the surrounding context, game state, audience
                                                                                                                                 reaction, and event progression.
                                         CCS Concepts                                                                               Compared with general video highlight detection, sports videos
                                         • Computing methodologies → Computer vision.                                            contain rich and highly informative audio cues. Sounds such as
                                                                                                                                 ball impacts, whistles, crowd cheering, commentator speech, ref-
                                         Keywords                                                                                eree calls, and audience reactions often provide direct evidence
                                                                                                                                 of important game moments. These cues are intuitively useful for
                                         Video Understanding, Highlight Detection, Sports Videos
                                                                                                                                 understanding sports events. However, many existing highlight de-
                                                                                                                                 tection methods still rely predominantly on visual representations
                                         ∗ Also with Dolby Laboratories Inc..
                                                                                                                                 [1, 12, 20, 23, 24, 30], while audio is either ignored, treated as an
                                                                                                                                 auxiliary signal, or fused in a relatively simple manner.
                                                                                                                                    This motivates a natural question: how far can audio alone go in
                                                                                                                                 sports highlight detection? Interestingly, before the television broad-
                                         This work is licensed under a Creative Commons Attribution 4.0 International License.   casting era, sports were widely consumed through radio, where
                                         MMSports ’26, Rio de Janeiro, Brazil                                                    audiences followed and enjoyed games using audio-only descrip-
                                         © 2026 Copyright held by the owner/author(s).
                                         ACM ISBN 979-8-4007-2944-7/2026/11                                                      tions and reactions as shown in Figure 1. This suggests that audio
                                         https://doi.org/10.1145/3841455.3841533                                                 may carry substantially more semantic and affective information

MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                 Hao Xu, Meenakshi Sarkar, Vishnu Raj, and David Gunawan


                                                                        a video [30]. The joint formulation of MR and HD was popular-
                                                                        ized by QVHighlights [18], which introduced Moment-DETR, a
                                                                        DETR-based framework that retrieves query-relevant moments
                                                                        while simultaneously assigning highlight scores to video clips.
                                                                           Following this formulation, many recent works have adopted
                                                                        DETR-style architectures [3] for joint MR&HD. QD-DETR [24]
                                                                        introduces a query-dependent video representation module, mak-
                                                                        ing moment localization more explicitly conditioned on the user
                                                                        query. MH-DETR [33] incorporates pooling operations into the
                                                                        encoder and introduces cross-modal interaction modules for joint
                                                                        MR&HD. TR-DETR [30] argues that previous methods mainly focus
                                                                        on improving multimodal feature discrimination and interaction
Figure 1: Motivation for studying audio in sports highlight             under a multi-task learning framework, while overlooking the re-
detection. Both audio-only and visual perception can convey             ciprocal relationship between MR and HD. It therefore proposes a
sufficient event and affective information for audiences to             task-reciprocal Transformer to better exploit the mutual benefits
recognize and respond to important sports moments. This                 between the two tasks. MS-DETR [23] further introduces a motion-
motivates our investigation of how effectively audio alone              semantic disentangled encoder that explicitly separates temporal
can support highlight detection.                                        motion and spatial semantic information, enabling more refined in-
                                                                        teraction with text queries. More recently, SG-DETR [12] proposes
                                                                        saliency-guided attention for cross-modal interaction, where local
                                                                        saliency scores are used to guide cross-modal attention.
than is typically assumed in current video highlight detection sys-        Despite their strong performance, most existing MR&HD meth-
tems.                                                                   ods primarily focus on visual-language alignment. Audio, when
   In this paper, we revisit the role of audio in sports highlight      available, is often omitted, treated as a secondary modality, or in-
detection. Instead of treating audio as a secondary modality, we        corporated through simple feature concatenation. As a result, the
systematically investigate whether audio-only temporal modelling        effectiveness of audio for highlight detection remains relatively
can identify sports highlights and how it compares with visual and      underexplored, especially in sports videos where audio cues are
audio-visual approaches. Our study shows that audio-only models         often highly informative.
using pretrained audio representations and lightweight temporal            Audio-Visual Highlight Detection. Beyond joint MR&HD,
modelling are surprisingly competitive with existing audio-visual       several works have studied highlight detection more directly. JAV [1]
methods. Furthermore, simple audio-visual temporal fusion fur-          is one of the earlier methods to investigate the interaction between
ther improves performance, indicating that audio provides strong        visual and audio modalities for highlight detection. It introduces uni-
highlight-relevant cues that remain underutilized in current ap-        modal self-attention and bimodal attention mechanisms to jointly
proaches.                                                               learn from visual and audio information. UMT [21] extends this
   In summary, this paper makes the following contributions:            line of work by considering the reliability of different modalities.
                                                                        Since visual, audio, and textual modalities may be missing or noisy
     • We revisit the role of audio in sports highlight detection and
                                                                        in real-world scenarios, UMT proposes a unified multimodal Trans-
       show that audio-only temporal modelling is surprisingly
                                                                        former to handle different modality combinations and reliability
       competitive with existing audio-visual highlight detection
                                                                        conditions.
       methods.
                                                                           Several recent works further investigate highlight detection in
     • We introduce simple but strong audio-only and audio-visual
                                                                        more practical or domain-specific settings. Della et al. [7] specifi-
       temporal baselines using pretrained audio and visual repre-
                                                                        cally target sports video highlight detection, where audio is first con-
       sentations.
                                                                        verted into mel-spectrogram representations and then processed
     • We conduct source-separated audio analysis to examine the
                                                                        using 2D convolutional layers. TTA [16] addresses the distribu-
       respective contributions of vocal/commentary cues and back-
                                                                        tion shift between training and inference videos by introducing
       ground sounds, including crowd reactions, whistles, and im-
                                                                        test-time adaptation, allowing the model to adapt to the specific
       pacts.
                                                                        characteristics of each video during inference.
     • We demonstrate that temporal modelling is critical for audio-
                                                                           In addition to supervised approaches, unsupervised highlight
       based highlight detection, with recurrent temporal models
                                                                        detection has also been explored [2, 15, 19]. These methods suggest
       consistently outperforming clip-independent baselines.
                                                                        that highlight clips often share common feature patterns that can be
                                                                        identified even without explicit supervision. More recently, several
2    Related Work                                                       works have attempted to address video temporal grounding and
Moment Retrieval and Highlight Detection. Highlight detec-              highlight-related tasks using large language models or large video-
tion (HD) and moment retrieval (MR) are increasingly studied to-        language models in zero-shot or weakly supervised settings [13, 14,
gether in video understanding. MR aims to localize a temporal           17, 27].
moment in a video given a natural-language query, whereas HD
focuses on estimating the saliency or importance of each clip within

Audio for Sports Highlight Detection: A Comparative Empirical Study                          MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil


   Overall, existing methods have made substantial progress in           3.1    Problem Formulation
visual-language moment retrieval and multimodal highlight de-            Given an untrimmed sports video, we divide it into a sequence of
tection. However, the role of audio itself remains insufficiently        𝑇 temporal clips,
examined. In particular, it is still unclear how far audio-only models                           V = {𝑣𝑡 }𝑇𝑡=1 .                      (1)
can go for sports highlight detection, and whether audio should
be treated as a primary signal rather than merely an auxiliary           Each clip is associated with a binary highlight label 𝑦𝑡 ∈ {0, 1},
modality. In this work, we revisit this question by systematically       where 𝑦𝑡 = 1 indicates that the clip belongs to a highlight segment.
evaluating audio-only temporal models, comparing them with vi-              For each clip, we extract pretrained visual and audio representa-
sual and audio-visual baselines, and analyzing the contribution of       tions. The visual and audio feature sequences are denoted as
different audio sources such as vocal/commentary and background                           X𝑣 = {x𝑡𝑣 }𝑇𝑡=1,          X𝑎 = {x𝑡𝑎 }𝑇𝑡=1 .              (2)
sounds.
                                                                         Depending on the experimental setting, the model receives visual
   Dataset. Existing video highlight detection benchmarks pri-
                                                                         features, audio features, or both, and predicts a clip-level saliency
marily focus on general-domain content. Representative datasets
                                                                         score
include YouTube Highlights [31], TVSum [29], and QV-Highlights
[18], which jointly supports moment retrieval and highlight detec-                           𝑠ˆ𝑡 = 𝑓 (x𝑡 ),   𝑠ˆ𝑡 ∈ [0, 1].                 (3)
tion. These benchmarks are largely composed of diverse YouTube
videos covering everyday activities and a broad range of topics,         3.2    Evaluating Audio as a Standalone Modality
rather than being specifically designed for sports highlight detec-      To answer RQ1, we evaluate whether audio alone contains suf-
tion.                                                                    ficient information for sports highlight detection. Each video is
   In contrast, sports video understanding has attracted increasing      represented only by its pretrained audio feature sequence
attention in recent years, leading to the development of numer-                                        X𝑎 = {x𝑡𝑎 }𝑇𝑡=1,                            (4)
ous sports-specific datasets. Among them, SoccerNet [10] is one
of the most widely used benchmarks and has subsequently been             extracted using the Audio Spectrogram Transformer (AST) [11]. No
extended to support a variety of tasks, including action spotting,       visual information is provided to the model.
replay grounding, video summarization, and other forms of soccer            We consider two controlled variants. The first is a clip-independent
video analysis [4, 6, 9, 26, 28].                                        MLP:
   SoccerHigh [8] is a sports highlight detection dataset constructed                            𝑠ˆ𝑡 = 𝜎 (MLP(x𝑡𝑎 )),                       (5)
from SoccerNet and contains 237 soccer matches. Its highlight an-        which measures how much highlight-relevant information is con-
notations are derived from official highlight compilations published     tained within an individual audio clip.
on the official YouTube channels of the corresponding leagues.              The second introduces temporal modelling as shown in Figure 2:
However, the dataset is limited to a single sport, which restricts                                                 
its ability to support the study of highlight characteristics across                           h𝑎1:𝑇 = GRU 𝜙𝑎 (X𝑎 ) ,                  (6)
different sports.                                                        followed by
   More recently, SV-Highlights [17] was introduced as a large-
                                                                                                                     
                                                                                                    𝑠ˆ𝑡 = 𝜎 MLP(h𝑡𝑎 ) ,                            (7)
scale multi-sport highlight detection benchmark. It contains 320
                                                                         where 𝜙𝑎 (·) is a learnable projection layer.
videos across eight sports: American football, baseball, basketball,
                                                                            The comparison between MLP and GRU directly addresses RQ2.
ice hockey, racing, rugby, soccer, and volleyball, with 40 videos per
                                                                         The MLP treats clips independently, while the GRU can capture
sport. Each video has an average duration of approximately two
                                                                         temporal acoustic progression, such as commentator build-up, sud-
hours, providing a challenging benchmark for highlight detection
                                                                         den crowd reactions, whistles, impacts, and post-event excitement.
in long-form and diverse sports videos.
                                                                         A substantial improvement from MLP to GRU would indicate that
                                                                         audio-based highlight detection relies not only on isolated acoustic
3    Empirical Study Design                                              cues, but also on their temporal evolution.
Our empirical study is organized around the following research
questions:                                                               3.3    Audio-Visual Complementarity Test
                                                                         To answer RQ4, we examine whether audio contributes information
    (1) RQ1: How effective is audio alone for sports highlight de-       beyond visual features. This experiment is not intended to intro-
        tection?                                                         duce a novel fusion architecture; instead, it serves as a controlled
    (2) RQ2: How important is temporal modelling for exploiting          complementarity test.
        highlight-relevant audio cues?                                      Given visual and audio feature sequences
    (3) RQ3: Which components of sports audio, including vocal
        and background signals, contribute to highlight detection?                        X𝑣 = {x𝑡𝑣 }𝑇𝑡=1,          X𝑎 = {x𝑡𝑎 }𝑇𝑡=1,               (8)
    (4) RQ4: Does audio provide complementary information be-            we first project both modalities into a shared hidden space:
        yond visual features?
                                                                                            z𝑡𝑣 = 𝜙 𝑣 (x𝑡𝑣 ),       z𝑡𝑎 = 𝜙𝑎 (x𝑡𝑎 ).               (9)
  To answer these questions, we construct controlled visual-only,
                                                                         The projected features are concatenated:
audio-only, and audio-visual baselines, compare clip-independent
and temporal models, and conduct source-separated audio analysis.                                      z𝑡𝑣𝑎 = [z𝑡𝑣 ; z𝑡𝑎 ],                       (10)

MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                          Hao Xu, Meenakshi Sarkar, Vishnu Raj, and David Gunawan




                                              Figure 2: Architecture overview of the Audio GRU baseline.


and the fused sequence is processed by a GRU:                                Table 1: Modality ablation on SV-Highlights. We compare
                                                                             visual-only, audio-only, and audio-visual fusion baselines.
                              𝑣𝑎         𝑣𝑎
                             h1:𝑇 = GRU(z1:𝑇 ).                     (11)
                                                                               Model          Input       mAP           Hit@1          Hit@K            IoU
The final saliency score is
                                                                               Vision (MLP)    V       19.98 ± 0.65   35.59 ± 2.11   24.19 ± 0.98   14.07 ± 0.61
                                                                              Vision (GRU)    V       37.99 ± 0.39   79.57 ± 4.21   39.68 ± 0.58   25.48 ± 0.38
                             𝑠ˆ𝑡 = 𝜎 MLP(h𝑡𝑣𝑎 ) .                   (12)
                                                                               Audio (MLP)     A       33.55 ± 1.14   76.96 ± 3.96   36.43 ± 1.07   22.68 ± 0.81
   If the fused model outperforms both the visual-only and audio-              Audio (GRU)     A       41.79 ± 0.68   86.90 ± 3.35   42.37 ± 0.62   27.49 ± 0.51
only models, this provides evidence that audio is not merely a                 Fusion (GRU)   V+A     46.92 ± 0.71    91.09 ± 1.91   46.07 ± 0.57   30.67 ± 0.43
substitute for vision, but contributes complementary highlight-
relevant information.
                                                                             3.5     Interpretable Audio Cue Analysis
3.4     Source-Separated Audio Analysis Protocol                             In addition to model-based evaluation, we analyze interpretable
To answer RQ3, we investigate which components of sports audio               acoustic properties of highlight and non-highlight clips. For each 2-
contribute most strongly to highlight detection. Sports audio is a           second clip, we compute RMS loudness, peak loudness, and frequency-
mixture of commentator speech, crowd reactions, whistles, impacts,           band energy statistics. RMS loudness measures average signal inten-
background music, and environmental sounds. To separate these                sity, peak loudness captures the strongest instantaneous response,
components approximately, we use Demucs [5] to decompose each                and frequency-band energy examines whether highlight-related
audio track into a vocal stream and a background stream.                     differences are concentrated in specific spectral regions.
   The vocal stream primarily contains commentator speech and                   This analysis is not used during model training. Instead, it serves
verbal reactions, while the background stream primarily contains             as a diagnostic tool for examining whether highlight clips exhibit
crowd noise, whistles, impacts, and stadium ambience. Because                measurable acoustic differences from non-highlight clips. At the
source separation is imperfect, residual leakage between streams             same time, overlap between the resulting distributions allows us to
may remain; therefore, the results should be interpreted as evidence         assess whether simple acoustic thresholding is sufficient or whether
about dominant audio components rather than perfectly isolated               richer learned and temporal representations are required.
semantic categories.
   We evaluate three settings:                                               4     Experiments
                                                                             This section reports the results of our empirical study on the role
                        X𝑎vocal,      X𝑎bg,       X𝑎mix,            (13)
                                                                             of audio in sports highlight detection. We first describe the dataset,
where X𝑎vocal and X𝑎bg denote features extracted from the separated          evaluation protocol, and implementation details. We then orga-
streams, and X𝑎mix denotes features extracted from the original audio        nize the analysis around four research questions we mentioned in
mixture.                                                                     section 3.
   The same MLP and GRU models are trained under all three
settings. This controlled comparison allows us to assess whether             4.1     Dataset and Evaluation Metrics
highlight-relevant information is concentrated in speech-related             We evaluate all models on SV-Highlights [17], a benchmark for
cues, non-vocal event sounds, or their combination.                          highlight detection in extremely long sports videos. The original

Audio for Sports Highlight Detection: A Comparative Empirical Study                                      MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil


    Table 2: Comparison with existing methods on SV-Highlights. We report mean and standard deviation over three runs.


                   Model                              Input              mAP            Hit@1              Hit@K                   IoU
                   JAV [1]                             V+A            32.03 ± 0.49   71.20 ± 5.47       34.82 ± 0.39         21.48 ± 0.27
                   TTA [16]                            V+A            32.37 ± 1.32   71.20 ± 9.45       35.62 ± 1.23         22.09 ± 0.91
                   UMT [21]                            V+A            21.08 ± 5.28   49.27 ± 15.74      24.54 ± 5.90         14.35 ± 3.80
                   QD-DETR [24]                        V+A            35.42 ± 0.58   58.62 ± 6.07       38.28 ± 1.01         24.25 ± 0.77
                   MS-DETR [23]                        V+A            36.43 ± 1.62   64.39 ± 2.47       39.26 ± 1.47         25.03 ± 1.13
                   TR-DETR [30]                        V+A            37.77 ± 0.25   74.36 ± 3.78       40.02 ± 0.12         25.63 ± 0.11
                   SG-DETR [12]                        V+A            29.54 ± 1.15   60.19 ± 6.08       33.15 ± 1.01         20.25 ± 0.70
                   UniVTG [20]                          V             18.87 ± 0.66   31.38 ± 6.99       22.87 ± 0.73         13.15 ± 0.42
                   Audio baseline (MLP)                 A             33.55 ± 1.14   76.96 ± 3.96       36.43 ± 1.07         22.68 ± 0.81
                   Audio baseline (GRU)                 A             41.79 ± 0.68   86.90 ± 3.35       42.37 ± 0.62         27.49 ± 0.51
                   Fusion baseline (GRU)               V+A            46.92 ± 0.71   91.09 ± 1.91       46.07 ± 0.57         30.67 ± 0.43


dataset contains 320 videos across eight sports: American football,                  the audio obtained from the available trimmed videos cannot be tem-
baseball, basketball, ice hockey, racing, rugby, soccer, and volleyball,             porally aligned with the SoccerHigh annotations. This mismatch
with 40 videos per sport. Each video has an average duration of                      prevents a valid and reproducible evaluation on the dataset.
approximately two hours.
   Due to YouTube availability restrictions, three soccer videos
could not be downloaded, and the original videos could not be
redistributed by the dataset authors. We therefore conduct our
experiments on the remaining 317 videos. Following the dataset                       4.2    Implementation Details
protocol, each video is divided into non-overlapping 2-second clips.                 SV-Highlights does not provide an official train/validation/test split.
Each clip is assigned a binary label, where 1 indicates that the clip                Since our study requires supervised training, we construct video-
belongs to a highlight segment and 0 otherwise. The ground-truth                     level splits. We first allocate 80% of the videos to training and 20%
annotations are derived from the corresponding official highlight                    to testing, and then use 20% of the training set for validation. All
videos.                                                                              splits are performed at the video level to prevent clips from the
   We follow the SV-Highlights [17] evaluation protocol and re-                      same video appearing in different subsets.
port mean average precision (mAP), Hit@1, Hit@K, and temporal                           All models are trained for 30 epochs on an NVIDIA A100-SXM4-
Intersection-over-Union (IoU). mAP evaluates the overall ranking                     40GB GPU. We use AdamW [22] with an initial learning rate of
quality of clip-level saliency predictions. Hit@1 indicates whether                  1 × 10−4 , weight decay of 1 × 10−4 , and a cosine learning-rate
the highest-ranked predicted clip corresponds to a ground-truth                      scheduler. Binary cross-entropy is used as the primary training
highlight. For Hit@K, 𝐾 is defined independently for each video as                   objective.
the number of ground-truth highlight clips in that video. Specifi-                      Each video is represented using pretrained clip-level features ex-
cally,                                                                               tracted from non-overlapping 2-second segments. We use CLIP [25]
                                                                                     for visual representation, AST [11] for audio representation. All
                               |P𝐾 ∩ G|                                              feature extractors remain frozen, and only the highlight prediction
                   Hit@K =              ,         𝐾 = |G| ,                 (14)
                                  |G|                                                models are optimized.
                                                                                        During inference, the model outputs clip-level logits, which are
where P𝐾 denotes the set of the top-𝐾 highest-scoring predicted                      converted into saliency probabilities using a sigmoid function. A
clips and G denotes the set of ground-truth highlight clips. Hit@K                   clip is classified as a highlight when its predicted probability is
therefore measures the proportion of ground-truth highlight clips                    greater than or equal to 0.5; otherwise, it is classified as a non-
recovered when the number of selected predictions is matched to                      highlight clip.
the number of ground-truth highlights. IoU measures the temporal                        To account for randomness in data splitting and model train-
overlap between predicted and ground-truth highlight regions.                        ing, we repeat all experiments using three random seeds (42, 2026,
   Although SoccerHigh [8] is closely related to our task, we were                   and 3020). For each seed, all methods, including the compared
unable to include it in our experiments because the required untrimmed               baselines, are retrained and evaluated on the same video-level
SoccerNet videos were not publicly accessible. The currently down-                   train/validation/test split using the same modality-specific features,
loadable SoccerNet videos are temporally trimmed, whereas Soccer-                    training budget, and metric implementation. For text-query-based
High provides highlight annotations and pre-extracted visual fea-                    methods, we use the fixed query, “Find the highlight moments in
tures based on the original untrimmed matches. Since our method                      this sports video.” We report the mean and standard deviation across
additionally requires audio features extracted from the raw videos,                  the three runs.

MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                     Hao Xu, Meenakshi Sarkar, Vishnu Raj, and David Gunawan


Table 3: Source-separated audio analysis on SV-Highlights. We compare vocal-only, background-only, and original combined
audio settings.

                   Model                          Audio Input          mAP           Hit@1           Hit@K               IoU
                   Audio baseline (MLP)           Vocal Only        29.83 ± 0.83   73.30 ± 0.24    33.53 ± 0.68      20.44 ± 0.49
                   Audio baseline (GRU)           Vocal Only        37.39 ± 0.95   83.78 ± 3.54    38.99 ± 0.34      24.67 ± 0.28
                   Audio baseline (MLP)           Background Only   26.67 ± 1.32   61.27 ± 7.29    29.95 ± 1.36      18.01 ± 0.95
                   Audio baseline (GRU)           Background Only   33.52 ± 0.17   68.03 ± 8.81    35.68 ± 0.41      22.28 ± 0.32
                   Audio baseline (MLP)           Combined          33.55 ± 1.14   76.96 ± 3.96    36.43 ± 1.07     22.68 ± 0.81
                   Audio baseline (GRU)           Combined          41.79 ± 0.68   86.90 ± 3.35    42.37 ± 0.62     27.49 ± 0.51


4.3     How Effective Is Audio Alone?                                        4.5    Which Audio Components Contribute Most?
Table 2 compares the audio-only models with existing highlight               4.5.1 Source-Separated Audio. To investigate which components
detection approaches on SV-Highlight [17]. Under our supervised              of sports audio are most informative, we compare vocal-only, back-
evaluation protocol, the audio-only GRU achieves 41.79 mAP, 86.90            ground only, and original mixed audio in Table 3.
Hit@1, 42.37 Hit@K, and 27.49 IoU. It outperforms all compared                   Vocal-only audio consistently outperforms background-only au-
existing methods in mAP, including several methods that use both             dio. With the GRU model, vocal-only audio reaches 37.39 mAP,
visual and audio inputs.                                                     compared with 33.52 mAP for background-only audio. The same
   This result is notable because the audio-only model has no access         trend is observed with the MLP, where vocal-only and background-
to player appearance, object motion, scene context, or other visual          only audio achieve 29.83 and 26.67 mAP, respectively.
information. Its performance indicates that sports audio contains                This suggests that commentary and speech-related reactions
substantial highlight-relevant evidence, including commentator               carry particularly useful information. Commentators often describe
reactions, audience responses, whistles, impacts, and other event-           decisive events, change their speaking intensity, and react emotion-
associated sounds. The audio-only MLP also achieves 33.55 mAP,               ally to important moments. However, the source-separated result
showing that individual audio clips already contain useful saliency          should not be interpreted as proving that semantic speech under-
cues even without explicit temporal modelling.                               standing alone explains the performance, since source separation
   These findings answer RQ1: audio is not merely an auxiliary               is imperfect and residual cross-stream information may remain.
signal for sports highlight detection. It can serve as a strong stan-            Background-only audio nevertheless remains informative. The
dalone modality and, when temporally modelled, can compete with              background GRU achieves 33.52 mAP and 22.28 IoU, showing that
or outperform substantially more complex multimodal systems.                 crowd reactions, whistles, ball impacts, and environmental sounds
                                                                             provide useful saliency cues even without commentary.
                                                                                 The original mixed audio performs best, with the GRU reaching
                                                                             41.79 mAP. It improves over vocal-only audio by 4.40 mAP and
                                                                             background-only audio by 8.27 mAP. This indicates that vocal and
4.4     How Important Is Temporal Modelling?                                 non-vocal audio provide complementary information rather than
We evaluate the importance of temporal context by comparing                  redundant evidence.
clip-independent MLP models with GRU-based temporal models in
Table 1.                                                                     4.5.2 Interpretable Acoustic Cues. We further analyse the acoustic
   For audio, introducing a GRU improves mAP from 33.55 to 41.79,            properties of highlight and non-highlight clips using four inter-
Hit@1 from 76.96 to 86.90, Hit@K from 36.43 to 42.37, and IoU from           pretable descriptors: RMS loudness, peak loudness, low-mid fre-
22.68 to 27.49. The improvement is substantial across all metrics. A         quency energy, and high-mid frequency energy.
similar trend is observed for vision, where the GRU improves mAP                Highlight clips are louder on average than non-highlight clips.
from 19.98 to 37.99.                                                         The mean RMS loudness is −26.925 dB for highlight clips and
   These results show that highlight detection depends strongly on           −28.435 dB for non-highlight clips, corresponding to a difference of
temporal progression rather than isolated clip-level evidence. Sports        approximately 1.51 dB. Similarly, the mean peak loudness is −9.016
highlights are often preceded and followed by structured acoustic            dB for highlight clips and −10.138 dB for non-highlight clips, giving
patterns, such as commentator build-up, rising crowd excitement,             a difference of approximately 1.12 dB.
a sudden impact or whistle, and post-event celebration. The GRU                 Highlight clips also exhibit greater spectral energy in both anal-
can capture this evolution, whereas the MLP evaluates each clip              ysed frequency ranges. The mean low-mid frequency energy is
independently.                                                               approximately 0.76 dB higher for highlight clips, while the mean
   The results therefore answer RQ2: temporal modelling is critical          high-mid frequency energy is approximately 2.05 dB higher. These
for exploiting both audio and visual information, and it is especially       frequency bands may capture a combination of commentary, crowd
important for audio, where highlight cues frequently unfold over             reactions, whistles, ball impacts, and other sharp event-related
multiple adjacent clips.                                                     sounds.

Audio for Sports Highlight Detection: A Comparative Empirical Study                                   MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil


   Despite these average differences, the highlight and non-highlight     Table 4: Sport-specific temporal prediction behaviour at a de-
distributions overlap substantially across all four descriptors. This     cision threshold of 0.5. GT denotes the ground-truth positive
indicates that simple acoustic statistics are informative at the pop-     ratio, and PPR denotes the predicted positive ratio. Over-
ulation level but are insufficient for reliable highlight detection       prediction is the ratio between PPR and GT, while Region Ra-
through fixed thresholding. The strong performance of the AST-            tio is the ratio between the numbers of predicted and ground-
GRU model is therefore unlikely to arise from loudness alone. In-         truth highlight regions. The overall results are computed
stead, it likely benefits from richer pretrained audio representations    across the complete test set. Best results are shown in bold,
together with temporal modelling across neighbouring clips.               and second-best results are underlined.
   Together with the source-separation results, this analysis ad-
dresses RQ3: highlight-relevant information is distributed across           Sport           Model            GT (%)        PPR (%)     Over-pred.   Region Ratio
both vocal and background audio and is reflected in a combination                           MS-DETR           10.27           28.41       2.77          3.01
of semantic, affective, and low-level acoustic cues.                                        Vision GRU        10.27           30.26       2.95          2.34
                                                                            NFL
                                                                                            Audio GRU         10.27           25.62       2.50          1.83
                                                                                            Fusion GRU        10.27           26.99       2.63          2.17
                                                                                            MS-DETR           4.33            19.95       4.61          2.62
4.6     Does Audio Complement Visual                                                        Vision GRU        4.33            26.06       6.02          2.17
                                                                            Baseball
        Information?                                                                        Audio GRU         4.33            17.01       3.93          1.14
                                                                                            Fusion GRU        4.33            21.72       5.02          1.84
To determine whether audio provides information beyond vision,
                                                                                            MS-DETR           10.04           32.93       3.28          2.38
we compare visual-only, audio-only, and audio-visual models in                              Vision GRU        10.04           27.19       2.71          2.22
                                                                            Basketball
Table 1.                                                                                    Audio GRU         10.04           27.40       2.73          1.50
    The audio-only GRU outperforms the visual-only GRU by 3.80                              Fusion GRU        10.04           32.97       3.28          1.88

mAP, achieving 41.79 compared with 37.99. More importantly, the                             MS-DETR           7.97            22.71       2.85          3.31
                                                                                            Vision GRU        7.97            23.44       2.94          2.50
simple audio-visual fusion GRU achieves the strongest results across        Ice hockey
                                                                                            Audio GRU         7.97            29.70       3.72          2.34
all metrics: 46.92 mAP, 91.09 Hit@1, 46.07 Hit@K, and 30.67 IoU.                            Fusion GRU        7.97            22.18       2.78          2.20
    Fusion improves mAP by 5.13 points over the audio-only GRU                              MS-DETR           8.02            16.44       2.05          4.47
and by 8.93 points over the visual-only GRU. Similar improvements                           Vision GRU        8.02            17.30       2.16          2.81
                                                                            Race
                                                                                            Audio GRU         8.02            17.06       2.13          2.14
are observed for IoU, where fusion exceeds audio-only and vision-                           Fusion GRU        8.02            19.92       2.48          2.79
only by 3.18 and 5.19 points, respectively.                                                 MS-DETR           6.11            13.29       2.18          2.84
    These results demonstrate that audio and visual features cap-                           Vision GRU        6.11            21.78       3.57          2.53
                                                                            Rugby
ture complementary aspects of sports highlights. Visual features                            Audio GRU         6.11            11.25       1.84          1.34
                                                                                            Fusion GRU        6.11            11.26       1.84          1.71
provide information about player actions, motion, scene context,
                                                                                            MS-DETR           6.41            13.92       2.17          2.94
and game structure, while audio captures commentary, audience                               Vision GRU        6.41            30.58       4.78          3.05
response, whistles, impacts, and post-event reactions. The improve-         Soccer
                                                                                            Audio GRU         6.41            18.38       2.87          2.39
ment achieved through simple concatenation suggests that existing                           Fusion GRU        6.41            16.79       2.62          2.03
highlight detection systems may not fully exploit the available                             MS-DETR           8.07            31.63       3.92          4.57
                                                                                            Vision GRU        8.07            36.32       4.50          4.05
audio information.                                                          Volleyball
                                                                                            Audio GRU         8.07            28.02       3.47          3.12
    The results answer RQ4: audio is valuable not only as a stan-                           Fusion GRU        8.07            37.40       4.64          3.84
dalone modality, but also as a complementary source of evidence                             MS-DETR           7.53            22.41       2.98          3.10
that improves visual highlight detection.                                   Overall
                                                                                            Vision GRU        7.53            26.50       3.52          2.57
                                                                                            Audio GRU         7.53            21.58       2.87          1.84
                                                                                            Fusion GRU        7.53            23.71       3.15          2.24

5     Discussion & Limitations
Our results consistently show that audio carries substantial highlight-
relevant information. The audio-only temporal baseline outper-            decisive actions, audience or commentator reactions, and post-event
forms several existing audio-visual methods under our evaluation          responses.
setting, while the source-separation experiments show that both
vocal and background signals contribute useful cues. Vocal audio is          Over-prediction and limited temporal coherence. Although the
generally more informative, reflecting the semantic and affective         evaluated models achieve strong ranking-based performance, their
value of commentary, whereas crowd reactions, whistles, impacts,          thresholded clip-level predictions remain temporally over-active.
and other non-vocal sounds provide complementary evidence. The            Table 4 reports the predicted positive ratio (PPR), over-prediction
strongest results are obtained from the original combined audio,          ratio (OPR), and region-count ratio (RCR) at a decision threshold
                                                                                                                   + , 𝑁 + , and 𝑁 denote the
                                                                          of 0.5, both overall and by sport. Let 𝑁 pred
indicating that these sources are most effective when used together.                                                     gt
   The comparison between clip-independent MLPs and GRU-based             number of predicted highlight clips, ground-truth highlight clips,
models further demonstrates the importance of temporal modelling.         and total clips, respectively. We define
Across both audio and visual modalities, incorporating temporal                            +                                                             +
context produces substantial performance gains. This suggests that
                                                                                         𝑁 pred                       𝑁 gt+                    PPR   𝑁 pred
                                                                             PPR =                ,      GTPR =               ,       OPR =        =        .
highlight detection depends not only on isolated salient clips, but                       𝑁                            𝑁                      GTPR    𝑁 gt+
also on the progression of events over time, including anticipation,                                                                                        (15)

MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                   Hao Xu, Meenakshi Sarkar, Vishnu Raj, and David Gunawan


Thus, OPR = 1 indicates that the predicted and annotated highlight        continuity-aware objectives, structured temporal decoding, sport-
durations are equal, whereas OPR > 1 indicates over-prediction. To        adaptive calibration, and the suppression of repeated or weakly
characterize temporal fragmentation, we convert both predictions          supported saliency peaks.
and annotations into binary temporal sequences and define a high-            Our study has several additional limitations. The evaluated base-
light region as a maximal contiguous sequence of positive clips. Let      lines are intentionally simple because our aim is to revisit the role
   reg       reg
𝑁 pred and 𝑁 gt denote the numbers of predicted and ground-truth          of audio rather than propose a complex architecture. Stronger au-
highlight regions, respectively. The region-count ratio is defined as     dio models could incorporate speech transcription, commentary
                                                                          semantics, explicit audio event detection, or audio-language mod-
                                            reg
                                                                          els. Similarly, our concatenation-based fusion could be extended
                                         𝑁 pred                           through reliability-aware fusion, temporal-offset modelling, and
                                RCR =       reg .                 (16)    adaptive audio-visual weighting, particularly because modality reli-
                                         𝑁 gt
                                                                          ability may vary across sports. Finally, SV-Highlights has no official
                                                                          train/validation/test split, so our supervised evaluation relies on
An RCR > 1 therefore indicates that the prediction contains more          constructed video-level splits; standardized splits would improve
temporal highlight regions than the annotation, which is consistent       reproducibility and comparability.
with increased temporal fragmentation.                                       Overall, the strong audio-only and audio-visual results demon-
   Across the complete test set, the ground-truth positive ratio          strate that audio should be treated as a primary source of infor-
is 7.53%, whereas the models predict 21.58%–26.50% of clips as            mation for sports highlight detection. At the same time, the ob-
highlights, corresponding to over-prediction ratios of 2.87–3.52.         served sport-dependent over-prediction and fragmentation show
This behaviour occurs across all sports but varies considerably in        that stronger region-level temporal modelling, adaptive multimodal
severity. Baseball exhibits particularly high over-prediction, with       fusion, and sport-aware calibration remain necessary for producing
the ratio reaching 6.02 for the visual GRU, partly because only 4.33%     reliable highlight summaries.
of its clips are annotated as highlights. Volleyball also produces
consistently high ratios of 3.47–4.64. By contrast, the least over-       6   Conclusion
active models for rugby, race, and soccer predict approximately           This paper presented a controlled empirical study of audio for sports
1.84–2.17 times the annotated highlight duration. This variation          highlight detection. We showed that a lightweight audio-only GRU
suggests that a fixed decision threshold does not transfer uniformly      is highly competitive with existing multimodal methods, while sim-
across sports with different highlight frequencies and temporal           ple audio-visual fusion achieves the strongest overall performance.
structures.                                                               Source-separated and acoustic analyses further indicate that com-
   The predictions are also frequently fragmented. Overall, MS-           mentary, crowd response, impact sounds, and other acoustic cues
DETR has the highest region-count ratio at 3.10, indicating that          provide complementary forms of highlight-relevant information.
it predicts more than three times as many temporal regions as                These findings suggest that audio should be treated as a primary
are annotated, while the audio GRU has the lowest ratio at 1.84.          modality in sports highlight detection rather than merely as an
The audio GRU produces the lowest RCR in seven of the eight               auxiliary signal. Future work should focus on semantic commentary
sports, including baseball (1.14), rugby (1.34), and basketball (1.50);   understanding, temporally coherent region prediction, audio-visual
the exception is ice hockey, where the fusion GRU achieves the            alignment, and more adaptive multimodal fusion.
lowest RCR at 2.20. Nevertheless, even the least fragmented models
generally produce more highlight regions than are annotated.
   Over-prediction and fragmentation capture distinct temporal be-
haviours. For example, MS-DETR has a relatively low over-prediction
ratio of 2.05 on race videos but a region-count ratio of 4.47, indi-
cating that its predicted highlight duration is distributed across a
substantially larger number of temporal regions. Conversely, the
audio GRU generally produces fewer and more temporally coher-
ent regions, although it still predicts substantially more highlight
content than the ground truth. These behaviours are not captured
by ranking-based metrics such as mAP and Hit@1.
   The observed over-activation may have two explanations. Mod-
els may respond to salient but non-highlight events, such as excited
commentary, crowd reactions, whistles, replays, or near-miss ac-
tions. Alternatively, because the annotations represent editorially
selected summaries rather than exhaustive records of salient events,
some apparent false positives may correspond to meaningful but
unannotated moments. Regardless, the results demonstrate that
strong clip-level ranking performance does not necessarily trans-
late into temporally compact and coherent highlight summaries.
Future work could therefore investigate region-level prediction,

Audio for Sports Highlight Detection: A Comparative Empirical Study                                                 MMSports ’26, November 10–14, 2026, Rio de Janeiro, Brazil


References                                                                                      V.2 (Republic of Korea) (KDD ’26). Association for Computing Machinery, New
 [1] Taivanbat Badamdorj, Mrigank Rochan, Yang Wang, and Li Cheng. 2021. Joint                  York, NY, USA, 9254–9265. doi:10.1145/3770855.3817564
     visual and audio learning for video highlight detection. In Proceedings of the        [18] Jie Lei, Tamara L Berg, and Mohit Bansal. 2021. Detecting moments and highlights
     IEEE/CVF International Conference on Computer Vision. 8127–8137.                           in videos via natural language queries. Advances in Neural Information Processing
 [2] Taivanbat Badamdorj, Mrigank Rochan, Yang Wang, and Li Cheng. 2022. Con-                   Systems 34 (2021), 11846–11858.
     trastive learning for unsupervised video highlight detection. In Proceedings of the   [19] Tingtian Li, Zixun Sun, and Xinyu Xiao. 2024. Unsupervised modality-
     IEEE/CVF Conference on Computer Vision and Pattern Recognition. 14042–14052.               transferable video highlight detection with representation activation sequence
 [3] Nicolas Carion, Francisco Massa, Gabriel Synnaeve, Nicolas Usunier, Alexan-                learning. IEEE Transactions on Image Processing 33 (2024), 1911–1922.
     der Kirillov, and Sergey Zagoruyko. 2020. End-to-end object detection with            [20] Kevin Qinghong Lin, Pengchuan Zhang, Joya Chen, Shraman Pramanick, Difei
     transformers. In European conference on computer vision. Springer, 213–229.                Gao, Alex Jinpeng Wang, Rui Yan, and Mike Zheng Shou. 2023. Univtg: To-
 [4] Anthony Cioppa, Adrien Deliege, Silvio Giancola, Bernard Ghanem, and Marc                  wards unified video-language temporal grounding. In Proceedings of the IEEE/CVF
     Van Droogenbroeck. 2022. Scaling up SoccerNet with multi-view spatial localiza-            international conference on computer vision. 2794–2804.
     tion and re-identification. Scientific data 9, 1 (2022), 355.                         [21] Ye Liu, Siyuan Li, Yang Wu, Chang-Wen Chen, Ying Shan, and Xiaohu Qie. 2022.
 [5] Alexandre Défossez, Nicolas Usunier, Léon Bottou, and Francis Bach. 2019. Music            Umt: Unified multi-modal transformers for joint video moment retrieval and
     source separation in the waveform domain. arXiv preprint arXiv:1911.13254                  highlight detection. In Proceedings of the IEEE/CVF conference on computer vision
     (2019).                                                                                    and pattern recognition. 3042–3051.
 [6] Adrien Deliege, Anthony Cioppa, Silvio Giancola, Meisam J Seikavandi, Jacob V         [22] Ilya Loshchilov and Frank Hutter. 2017. Decoupled weight decay regularization.
     Dueholm, Kamal Nasrollahi, Bernard Ghanem, Thomas B Moeslund, and Marc                     arXiv preprint arXiv:1711.05101 (2017).
     Van Droogenbroeck. 2021. Soccernet-v2: A dataset and benchmarks for holis-            [23] Hongxu Ma, Guanshuo Wang, Fufu Yu, Qiong Jia, and Shouhong Ding. 2025.
     tic understanding of broadcast soccer videos. In Proceedings of the IEEE/CVF               Ms-detr: Towards effective video moment retrieval and highlight detection by
                                                                                                joint motion-semantic learning. In Proceedings of the 33rd ACM International
     conference on computer vision and pattern recognition. 4508–4519.
                                                                                                Conference on Multimedia. 4514–4523.
 [7] Francesco Della Santa and Morgana Lalli. 2025. Automated detection of sport
                                                                                           [24] WonJun Moon, Sangeek Hyun, SangUk Park, Dongchan Park, and Jae-Pil Heo.
     highlights from audio and video sources. arXiv preprint arXiv:2501.16100 (2025).
                                                                                                2023. Query-dependent video representation for moment retrieval and highlight
 [8] Artur Díaz-Juan, Coloma Ballester, and Gloria Haro. 2025. SoccerHigh: a bench-
                                                                                                detection. In Proceedings of the IEEE/CVF conference on computer vision and pattern
     mark dataset for automatic soccer video summarization. In Proceedings of the 8th
                                                                                                recognition. 23023–23033.
     International ACM Workshop on Multimedia Content Analysis in Sports. 121–130.
                                                                                           [25] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh,
 [9] Xin Gao, Xusheng Liu, Taotao Yang, Guilin Deng, Hao Peng, Qiaosong Zhang,
                                                                                                Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark,
     Hai Li, and Junhui Liu. 2020. Automatic key moment extraction and highlights
                                                                                                et al. 2021. Learning transferable visual models from natural language supervision.
     generation based on comprehensive soccer video understanding. In 2020 IEEE
                                                                                                In International conference on machine learning. PmLR, 8748–8763.
     international conference on multimedia & expo workshops (ICMEW). IEEE, 1–6.
                                                                                           [26] Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yanfeng Wang, and Weidi
[10] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and Bernard Ghanem. 2018.
                                                                                                Xie. 2025. Towards universal soccer video understanding. In Proceedings of the
     Soccernet: A scalable dataset for action spotting in soccer videos. In Proceedings
                                                                                                Computer Vision and Pattern Recognition Conference. 8384–8394.
     of the IEEE conference on computer vision and pattern recognition workshops. 1711–
                                                                                           [27] Shuhuai Ren, Linli Yao, Shicheng Li, Xu Sun, and Lu Hou. 2024. Timechat: A
     1721.
                                                                                                time-sensitive multimodal large language model for long video understanding. In
[11] Yuan Gong, Yu-An Chung, and James Glass. 2021. Ast: Audio spectrogram
                                                                                                Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition.
     transformer. arXiv preprint arXiv:2104.01778 (2021).
                                                                                                14313–14323.
[12] Aleksandr Gordeev, Vladimir Dokholyan, Irina Tolstykh, and Maksim Kuprashe-
                                                                                           [28] Mehdi Houshmand Sarkhoosh, Sushant Gautam, Cise Midoglu, Saeed Shafiee
     vich. 2026. Saliency-guided detr for moment retrieval and highlight detection.
                                                                                                Sabet, Thomas Torjusen, and Pål Halvorsen. 2024. The soccersum dataset for
     In Proceedings of the IEEE/CVF Winter Conference on Applications of Computer
                                                                                                automated detection, segmentation, and tracking of objects on the soccer pitch.
     Vision. 907–916.
                                                                                                In Proceedings of the 15th ACM Multimedia Systems Conference. 353–359.
[13] Yongxin Guo, Jingyu Liu, Mingda Li, Dingxin Cheng, Xiaoying Tang, Dianbo Sui,
                                                                                           [29] Yale Song, Jordi Vallmitjana, Amanda Stent, and Alejandro Jaimes. 2015. Tvsum:
     Qingbin Liu, Xi Chen, and Kevin Zhao. 2025. Vtg-llm: Integrating timestamp
                                                                                                Summarizing web videos using titles. In Proceedings of the IEEE conference on
     knowledge into video llms for enhanced video temporal grounding. In Proceedings
                                                                                                computer vision and pattern recognition. 5179–5187.
     of the AAAI Conference on Artificial Intelligence, Vol. 39. 3302–3310.
                                                                                           [30] Hao Sun, Mingyao Zhou, Wenjing Chen, and Wei Xie. 2024. Tr-detr: Task-
[14] Yongxin Guo, Jingyu Liu, Mingda Li, Qingbin Liu, Xi Chen, and Xiaoying Tang.
                                                                                                reciprocal transformer for joint moment retrieval and highlight detection. In
     2024. Trace: Temporal grounding video llm via causal event modeling. arXiv
                                                                                                Proceedings of the AAAI Conference on Artificial Intelligence, Vol. 38. 4998–5007.
     preprint arXiv:2410.05643 (2024).
                                                                                           [31] Min Sun, Ali Farhadi, and Steve Seitz. 2014. Ranking domain-specific highlights
[15] Zahidul Islam, Sujoy Paul, and Mrigank Rochan. 2025. Unsupervised video high-
                                                                                                by analyzing edited videos. In European conference on computer vision. Springer,
     light detection by learning from audio and visual recurrence. In 2025 IEEE/CVF
                                                                                                787–802.
     Winter Conference on Applications of Computer Vision (WACV). IEEE, 8702–8711.
                                                                                           [32] Hao Xu, Arbind Agrahari Baniya, Sam Well, Mohamed Reda Bouadjenek, Richard
[16] Zahidul Islam, Sujoy Paul, and Mrigank Rochan. 2026. Test-Time Adaptation for
                                                                                                Dazeley, and Sunil Aryal. 2025. Deep Learning for Sports Video Event Detection:
     Video Highlight Detection Using Meta-Auxiliary Learning and Cross-Modality
                                                                                                Tasks, Datasets, Methods, and Challenges. arXiv:2505.03991 [cs.CV] https:
     Hallucinations. In Proceedings of the IEEE/CVF Winter Conference on Applications
                                                                                                //arxiv.org/abs/2505.03991
     of Computer Vision. 6893–6902.
                                                                                           [33] Yifang Xu, Yunzhuo Sun, Benxiang Zhai, Youyao Jia, and Sidan Du. 2024. Mh-detr:
[17] Donggyu Lee, Youngbin Ki, Jeonghun Kang, and Taehwan Kim. 2026. SVHigh-
                                                                                                Video moment and highlight detection with cross-modal transformer. In 2024
     lights: Towards Extremely Long Sport Video Highlight Detection. In Proceedings
                                                                                                International joint conference on neural networks (IJCNN). IEEE, 1–8.
     of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining

