<!-- source: library/preprints/arXiv/2026/2026 - CricRAG Retrieval Augmented Vision-Language Models for Personalized Cricket Coaching - Singh et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.26056 -->
<!-- authors: Agamdeep Singh; Sujit PB; Mayank Vatsa -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# CricRAG: Retrieval Augmented Vision-Language Models for Personalized Cricket Coaching

                 CricRAG: Retrieval Augmented Vision-Language Models for
                              Personalized Cricket Coaching
                                       Agamdeep Singh1 , Sujit PB1 , Mayank Vatsa2
                                                      1
                                                   IISER Bhopal, 2 IIT Jodhpur
                                         {agamdeep20, sujit}@iiserb.ac.in, mvatsa@iitj.ac.in



                            Abstract
  Vision-Language Models (VLMs) offer promising capabil-
  ities for automated sports coaching but face a fundamental
  limitation: they implicitly compare against professional stan-
  dards, making their feedback impractical for developing play-
  ers. We present CricRAG, a retrieval-augmented framework
  that aligns VLMs with skill-appropriate benchmarks for per-
  sonalized cricket coaching. Our key insight is that by retriev-
  ing similar-but-better techniques as reference points, we can
  guide VLMs to provide developmentally appropriate feed-
  back that mirrors human coaching practices. We contribute:
  (1) a labelled dataset of 288 cricket technique videos span-
  ning multiple skill levels, (2) an efficient motion retrieval
  pipeline using contrastive learning that achieves 78% top-3        Figure 1: Visualization of motion embeddings and frame
  retrieval accuracy, (3) a frame sampling technique that re-        selection approaches. Left: 2D t-SNE projection of frame
  duces inference costs, and (4) a retrieval-augmented approach      embeddings colored by temporal order, showing trajectory
  that significantly improves feedback alignment with coaching       of a cricket shot. Right: Selected key frames using our
  principles, achieving up to 94% agreement with professional        HMM-based approach that identifies semantically meaning-
  assessments compared to 67% without retrieval context.             ful phases (stance, execution, follow-through) from the con-
                                                                     tinuous motion sequence.
                        Introduction
Sports coaching fundamentally shapes athletic develop-                  We introduce CricRAG, a retrieval-augmented framework
ment, yet access remains heavily constrained by geogra-              that bridges this gap by explicitly providing VLMs with
phy and economics. This disparity is particularly acute in           level-appropriate reference points. Our key insight is that
cricket-passionate nations like India, where aspiring players        by retrieving similar but slightly better-executed techniques
lack professional guidance. While Vision-Language Models             as benchmarks, we can guide VLMs to generate feedback
(VLMs) show potential for democratizing coaching through             that suggests achievable improvements rather than unreal-
automated feedback, their direct application faces a critical        istic comparisons to professional standards. This approach
challenge: they evaluate technique against an implicit pro-          enables a curriculum-based learning experience that better
fessional standard embedded in their pretraining data.               mirrors human coaching practices while leveraging the pow-
   This bias towards professional execution creates a fun-           erful visual understanding capabilities of VLMs.
damental mismatch with effective coaching practices. Hu-                Our technical contributions include:
man coaches employ curriculum-based approaches, provid-
ing feedback calibrated to a player’s development stage and           • A novel annotated dataset of 288 cricket technique
suggesting incremental improvements. VLMs, in contrast,                 videos spanning four fundamental shots.
often generate feedback that is both too critical and impracti-       • A retrieval pipeline combining motion embedding and
cally ambitious for developing players. This limitation stems           contrastive learning, with 78% top-3 retrieval accuracy.
from two factors: (1) VLMs lack explicit benchmarks for
different skill levels, and (2) they struggle with in-context         • A frame sampling optimization using Gaussian Hidden
learning for visual tasks (Jiang et al. 2024), making it diffi-         Markov Models that reduces VLM inference costs while
cult to align their feedback with coaching principles.                  maintaining feedback quality (Figure 1)
                                                                      • Evaluation demonstrating that retrieval-augmented align-
Copyright © 2025, Association for the Advancement of Artificial         ment significantly improves VLM coaching feedback
Intelligence (www.aaai.org). All rights reserved.

Figure 2: CricRAG’s pipeline for personalized cricket coaching: The input video is processed through parallel streams: (1) An
embedding model projects frames into a learned technique space for similarity-based retrieval of appropriate reference videos,
(2) A frame sampler identifies key technique phases to optimize VLM inference, and (3) The retrieved reference frames and
sampled query frames are combined with attribute-specific prompts to generate level-appropriate coaching feedback.


                      Related Work                                based analysis with curriculum-aware feedback generation
                                                                  through retrieval-augmented VLM alignment.
Sports analysis through computer vision has evolved from
basic pose estimation (Cao et al. 2017) to sophisticated mo-
tion analysis (Zhang, Black, and Tang 2021). In cricket, ex-      CricRAG Dataset
isting work has focused primarily on professional-level ap-       Existing sports datasets often focus on action recognition,
plications like shot classification (Paramanik, Joseph, and       judging or pose estimation, lacking the granular feedback
Kumar 2024) and detection (Datta et al. 2024). While these        crucial for coaching (Parmar and Tran Morris 2019), (Zhou
advances demonstrate the potential of automated analy-            et al. 2023). There is no dataset on cricket technique. Cricket
sis, they typically target high-level performance assessment      techniques present unique challenges due to the complexity
rather than developmental coaching. Our work specifically         of motion sequences and the need for skill-level appropri-
addresses the needs of developing players by introducing          ate feedback. We create the novel CricRAG dataset. The Cr-
level-appropriate benchmarking and feedback generation.           icRAG dataset encompasses four fundamental cricket tech-
   Recent advances in VLMs have enabled sophisticated             niques: front-foot defence, back-foot defence, straight drive,
visual understanding and instruction generation (Alayrac          and miscellaneous shots. Each video spans 1.5-2.5 seconds,
et al. 2022). However, their application to sports coaching       captured at standard smartphone frame rates (25-60 fps),
presents unique challenges, particularly in providing contex-     providing sufficient temporal resolution to analyze critical
tually appropriate feedback (Lu et al. 2023). VLMs strug-         technique components. Professional coaches provided bi-
gle with in-context learning for visual tasks, often failing to   nary labels for three critical attributes: Stance, Weight Trans-
adapt their assessment criteria based on skill level or learn-    fer, Shot Quality. The CricRAG dataset distribution and de-
ing context. CricRAG addresses these limitations through          tails is provided in supplementary materials. The dataset is
explicit retrieval-based alignment with coaching principles.      available upon request via email to the authors.
   Retrieval-Augmented Generation (RAG) has emerged as
a powerful approach for enhancing language model perfor-                                    Method
mance through external knowledge integration (Lewis et al.
2020). While RAG has been extended to multimodal appli-           CricRAG operates through three components (Figure 2):
cations (Zhao et al. 2023), its use in motion analysis and        Motion embedding and retrieval for identifying appropri-
sports coaching remains unexplored.                               ate benchmark videos, Frame sampling optimization for effi-
                                                                  cient VLM inference, and VLM alignment through retrieved
   Traditional approaches to automated sports coaching have
                                                                  exemplars for personalized feedback
often relied on complex sensor setups or professional mo-
tion capture systems, limiting their accessibility. Recent
work has begun exploring more practical solutions using           Motion Embedding and Retrieval
standard video input, but these systems typically lack the        Retrieving similar cricket techniques requires a robust em-
adaptability needed for developmental coaching. CricRAG           bedding pipeline that captures both spatial pose informa-
bridges this gap by combining the accessibility of video-         tion and temporal motion dynamics. Our approach combines

three key components: pose estimation, motion encoding,
and similarity learning.
   First, we extract frame-level pose information using Al-
phaPose (Fang et al. 2022):
                     pt = AlphaP ose(It )                  (1)
where pt represents the pose keypoints for frame t and It
is the input image. AlphaPose provides reliable keypoint de-
tection across varying recording conditions.
   Next, we encode the temporal dynamics using Motion-
BERT (Zhu et al. 2023), which creates view-invariant and
body-invariant representations of human motion:
               e = M otionBERT (p1 , ..., pT )             (2)
where e ∈ R8704 captures the complete motion sequence.
MotionBERT’s pretrained representations are particularly
effective at capturing the subtle weight transfers and balance
shifts crucial for cricket technique analysis.
   Finally, we learn technique-specific embeddings through
a MLP projection head which transforms the motion fea-
tures into a compact 512-dimensional space optimized for          Figure 3: Demonstration of VLM alignment through
technique retrieval. We train this projection using supervised    teacher-student frame comparison. Top: Retrieved reference
contrastive loss:                                                 (”teacher”) frames showing proper technique execution.
        X −1 X                       exp(zi · zp/τ )              Middle: Student frames being evaluated. Bottom: Struc-
  L=                       log P                           (3)    tured prompting approach that guides the VLM to focus
            |P (i)|              a ∈ A(i) exp(zi · za /τ )
      i∈I         p∈P (i)                                         on specific technical attributes (stance, weight transfer, shot
where zi is the projection of the anchor video i’s motion em-     quality) while using the reference frames as an appropriate
bedding, zp is the projection of a positive example from set      benchmark.
P (i) containing same-technique videos, za is the projection
of videos from set A(i) containing all other videos, and tem-
perature τ controls embedding separation. |P (i)| denotes the     VLM Alignment Through Retrieval
number of positive examples for anchor i. This loss encour-       We formulate VLM alignment as a guided feedback task
ages videos of the same technique to cluster while push-          where F = V LM (Context = Ir1 , Ir2 , Ir3 , Query =
ing different techniques apart, enabling effective retrieval of   Iq1 , Iq2 , Iq3 , A), where Iri are frames from the retrieved ref-
similar but slightly better executions for coaching feedback.     erence, Iqi are query frames, A specifies attributes to evalu-
                                                                  ate, and F is the generated feedback. The frames contribute
Frame Sampling                                                    to teacher alignment and benchmarking, and the text prompt
Frame sampling optimization is crucial for practical de-          aligns the VLM towards the attributes we want to analyze,
ployment of smartphone-captured cricket technique analy-          as shown in Figure 3.
sis. Three key challenges motivate this need: (1) VLM infer-
ence costs scale linearly with frame count (2.70−4.00 per
1000 images), (2) Vision transformers struggle with long se-                                 Results
quences(Kim et al. 2024), leading to diluted attention across     Retrieval Performance
similar frames, and (3) Most VLMs have strict input limi-
tations on images per query. Through empirical validation         Table 1 shows retrieval accuracy across MLP configura-
with cricket coaches, we confirmed that 3-5 well-chosen           tions. The single-layer 512-dimensional configuration sig-
frames capture the essential information for technique as-        nificantly outperforms alternatives, achieving 65% top-1 and
sessment, corresponding to the three key phases in cricket        78% top-3 accuracy.
batting: stance (initial positioning), execution (bat-ball con-
tact), and follow-through (shot completion). We employ a                Hidden Dim       Projection Dim      Top-1     Top-3
Gaussian Hidden Markov Model trained using the Expecta-                 2048,                 1024            0.61      0.67
tion Maximization algorithm (implemented via hmmlearn)                  1024                   256            0.63      0.69
to identify these phases from the frame embeddings, which               1024                   512            0.65      0.78
are first reduced to 50 dimensions using PCA. The model
discovers natural groupings in the motion sequence through          Table 1: Retrieval accuracy across MLP configurations.
unsupervised learning, and we select representative frames
from each identified phase using median frame selection to           While our top-k accuracy provides a useful proxy for re-
ensure temporal coherence. This approach ensures robust           trieval performance, it has limitations for cricket techniques
frame selection while avoiding boundary transitions where         that exist on a continuum rather than as discrete classes.
phase assignments might be ambiguous.                             A shot combining elements of multiple techniques (e.g., a

Figure 4: t-SNE visualization comparing motion embeddings before (left) and after (right) contrastive learning with our MLP
projection head. The projected space demonstrates improved clustering while preserving the continuous nature of cricket tech-
niques. Training samples (dots) and test samples (X) show how techniques naturally blend.


drive with defensive characteristics) could retrieve a seman-     is agreement between VLM and human feedback, averaged
tically similar shot labeled with a different class, leading to   across all attributes and techniques.
artificial penalization under this metric. Figure 4 shows the
projected embeddings, notice how drive shots (green) main-         Model                No Context     With Context       ∆
tain proximity to both defensive techniques, reflecting how        Qwen2.5-7B              52%             68%          +16%
real cricket shots often combine multiple elements. We pro-        Claude Sonnet 3.5       67%            94%           +27%
vide further discussion and results on other metrics in the        GPT-4V                  71%             88%          +17%
supplementary materials. This reflects a broader challenge
in evaluating retrieval systems for continuous action spaces.     Table 2: VLM feedback accuracy with and without retrieval
                                                                  context.
Frame Sampling Analysis
Our HMM-based frame selection approach effectively iden-             Table 2 shows results from this evaluation process. The
tifies key technical phases in cricket shots (Figure 1).          dramatic improvement in feedback alignment with retrieval
Through empirical testing, we found that using 3 hidden           context (+27% for Claude Sonnet 3.5) demonstrates the
states naturally aligns with the stance, execution, and follow-   effectiveness of our approach in guiding VLMs toward
through phases of cricket techniques. The PCA reduction           human-like coaching assessments. We provide the prompt
to 50 dimensions balances computational efficiency with           structure and discussion on performance on individual mod-
preservation of motion characteristics. While our initial ex-     els in the supplementary materials.
periments suggest the effectiveness of this semantic ap-
proach over time-based sampling methods, comprehensive                       Conclusion and Future Work
quantitative evaluation comparing different sampling strate-
gies remains an important direction for future work.              This paper introduces CricRAG, a retrieval-augmented
                                                                  framework that aligns Vision-Language Models with human
VLM Performance                                                   coaching practices for personalized cricket instruction. We
                                                                  demonstrate that our approach significantly improves coach-
We use a 80/20 split between for the RAG dataset (used for        ing feedback quality across multiple VLMs, with Claude
retrieval) and test set. For each test video, we use feedback     3.5 achieving 94% agreement with human assessments com-
from both, VLM and human coaches on our three key at-             pared to 67% without retrieval context. Several directions
tributes (stance, weight transfer, and shot quality).             remain for future work. Extending to dynamic sports like
   To quantify alignment between VLM and human feed-              tennis will require multi-view analysis. Transitioning from
back, we employ a separate LLM-as-a-judge using the               text to voice-based interaction could improve real-world us-
framework in (Kim et al. 2024). The judge analyzes the se-        ability. These limitations notwithstanding, CricRAG demon-
mantic similarity between VLM and human feedback for              strates how retrieval-augmented approaches can effectively
each attribute and classifies wether they are in agreement.       bridge the gap between AI capabilities and human teaching
We measure accuracy as the proportion of cases where there        practices.

                        References                                Assessment. IEEE Transactions on Circuits and Systems for
Alayrac, J.-B.; Donahue, J.; Luc, P.; Miech, A.; Barr, I.; Has-   Video Technology.
son, Y.; Lenc, K.; Mensch, A.; Kay, K.; Carreira, J.; et al.      Zhu, W.; Ma, X.; Liu, Z.; Liu, L.; Wu, W.; and Wang,
2022. Flamingo: a visual language model for few-shot learn-       Y. 2023. MotionBERT: A Unified Perspective on Learn-
ing. Advances in Neural Information Processing Systems,           ing Human Motion Representations. In Proceedings of the
35: 23716–23736.                                                  IEEE/CVF International Conference on Computer Vision.
Cao, Z.; Simon, T.; Wei, S.-E.; and Sheikh, Y. 2017. Re-
altime multi-person 2d pose estimation using part affinity                      Supplementary Materials
fields. In Proceedings of the IEEE conference on computer         CricRAG Dataset
vision and pattern recognition, 7291–7299.
                                                                  The CricRAG dataset consists of 288 cricket technique
Datta, K. S.; Naidu, G. N.; Dasari, R.; and Jayakumar, T.         videos spanning four fundamental cricket shots, with com-
2024. Advancements in Cricket Shot Detection: Integrating         prehensive annotations from professional coaches. The
Human Pose Estimation and Deep Learning for Automated             dataset is available upon request via email to the authors.
Analysis. In 2024 15th International Conference on Com-              Each video in the dataset:
puting Communication and Networking Technologies (ICC-
CNT), 1–7. IEEE.                                                   • Spans 1.5-2.5 seconds at standard smartphone frame
                                                                      rates (25-60 fps)
Fang, H.-S.; Li, J.; Tang, H.; Xu, C.; Zhu, H.; Xiu, Y.; Li,
                                                                   • Features a single cricket shot execution
Y.-L.; and Lu, C. 2022. AlphaPose: Whole-Body Regional
Multi-Person Pose Estimation and Tracking in Real-Time.            • Is annotated by experienced cricket experts for three
IEEE Transactions on Pattern Analysis and Machine Intelli-            key attributes, Stance, Weight transfer effectiveness, and
gence.                                                                Overall shot quality.
Jiang, Y.; Irvin, J. A.; Wang, J. H.; Chaudhry, M. A.; Chen,       • Includes binary labels (good/bad) for each attribute
J. H.; and Ng, A. Y. 2024. Many-Shot In-Context Learning             Table 3 shows the distribution of cricket techniques in our
in Multimodal Foundation Models. In ICML 2024 Workshop            dataset. The higher proportion of drive shots reflects their
on In-Context Learning.                                           fundamental importance in batting technique development.
Kim, W.; Choi, C.; Lee, W.; and Rhee, W. 2024. An image           Table 4 presents the attribute-wise quality distribution across
grid can be worth a video: Zero-shot video question answer-       techniques, revealing interesting patterns in technique exe-
ing using a vlm. arXiv preprint arXiv:2403.18406.                 cution and assessment.
Lewis, P.; Perez, E.; Piktus, A.; Petroni, F.; Karpukhin, V.;     Table 3: Dataset composition showing the distribution of
Goyal, N.; Küttler, H.; Lewis, M.; Yih, W.-t.; Rocktäschel,     cricket techniques. Our dataset contains a balanced mix of
T.; et al. 2020.         Retrieval-augmented generation for       fundamental cricket shots, with drives being the most com-
knowledge-intensive nlp tasks. Advances in Neural Infor-          mon due to their importance in batting technique.
mation Processing Systems, 33: 9459–9474.
Lu, Y.; Redstone, J.; Marcus, M.; and Lake, B. M. 2023.                    Technique              Count    Percentage
What makes for good visual instructions? Grounding vi-                     Drive                   112       38.9%
sual language models in human teaching. arXiv preprint                     Backfoot Defence         77       26.7%
arXiv:2305.14167.                                                          Frontfoot Defence       53        18.4%
Paramanik, B.; Joseph, A.; and Kumar, R. 2024. Cricket                     Miscellaneous           46        16.0%
Shot Classification with Deep Learning: Insights for Coach-                Total                   288       100%
ing and Spectator Experience Enhancement. In 2024 Inter-
national Conference on Trends in Quantum Computing and
Emerging Business Technologies, 1–6.                              Table 4: Attribute distribution across cricket techniques. For
                                                                  each technique class, we show the percentage of videos rated
Parmar, P.; and Tran Morris, B. 2019. What and How Well           as good for each attribute. Stance shows the most variation
You Performed? A Multitask Learning Approach to Action            across techniques, suggesting it is a key discriminating fac-
Quality Assessment. In Proceedings of the IEEE Conference         tor in technique assessment.
on Computer Vision and Pattern Recognition, 304–313.
Zhang, Y.; Black, M. J.; and Tang, S. 2021. We are more than           2*Technique               Attributes (% Good)
our joints: Predicting how 3d bodies move. Proceedings of                                    Stance Weight        Shot
the IEEE/CVF Conference on Computer Vision and Pattern                                                 Transfer Quality
Recognition, 3372–3382.                                                Drive                 55.4%      87.5%    58.4%
Zhao, R.; Chen, H.; Wang, W.; Jiao, F.; Do, X. L.; Qin, C.;            Backfoot Defence      53.2%      88.3%    64.8%
Ding, B.; Guo, X.; Li, M.; Li, X.; et al. 2023. Retrieving             Frontfoot Defence     62.3%      81.1%    66.7%
multimodal information for augmented generation: A sur-                Miscellaneous         34.8%      81.4%    52.5%
vey. arXiv preprint arXiv:2303.10868.
Zhou, K.; Ma, Y.; Shum, H. P. H.; and Liang, X. 2023. Hier-          Figure 5 shows representative frames from our dataset,
archical Graph Convolutional Networks for Action Quality          illustrating the variety of techniques and execution styles

captured. These frames demonstrate the three key phases of          • Achieved approximately 50% accuracy on single video
cricket shots that our frame sampling approach aims to iden-          assessment
tify: stance, execution, and follow-through.                        • Consistently rated comparison videos as worse than ref-
                                                                      erence videos, even when passed identical videos.
                                                                     Claude 3.5 Sonnet:
                                                                    • Without context: Good videos often rated average
                                                                    • With context: Successfully used reference videos as
                                                                      grounding standard
                                                                     GPT-4V:
                                                                    • Good assessment of good technique videos without
                                                                      benchmarking
Figure 5: Representative frames from our cricket technique          • Less accurate on poor technique videos without reference
dataset. Each video in our dataset is annotated with stance
quality, weight transfer effectiveness, and overall shot qual-      • Significantly improved assessment accuracy when given
ity rating.                                                           reference frames

                                                                   Prompt Structures
Embedding Space Analysis                                           We used two types of prompts in our evaluation: standalone
                                                                   assessment and reference-based comparison. Below we de-
To validate the effectiveness of our MLP projection head,          tail the structure of each:
we analyze the average distances of technique embeddings
to their respective cluster centers before and after projection:   Standalone Assessment      For evaluating a single video
                                                                   without reference:
Table 5: Average distances to cluster centers in original vs       PROMPT = {
projected embedding spaces. The reduction in distances af-           role: "user",
ter projection indicates successful clustering of similar tech-      content: [
niques while maintaining semantic relationships.                       {text: "Here are given three frames
                                                                       of a person hitting a cricket shot.
 Technique               Original Space     Projected Space            Comment on their stance, weight
 Back-foot Defence            9.245              5.095                  transfer and overall shot quality."},
 Drive                       9.410               5.103                 {image: frame1},
 Front-foot Defence          14.186              3.772                 {image: frame2},
 Miscellaneous                8.542              5.843                 {image: frame3}
                                                                     ]
   The reduction in cluster distances across all techniques        }
demonstrates the projection head’s ability to create a more
                                                                   Reference-Based Assessment       For comparing technique
organized embedding space. Notably, front-foot defence
                                                                   against a reference video:
shows the most significant improvement (from 14.186 to
3.772), suggesting particularly effective clustering for this      PROMPT = {
technique. The relatively consistent projected distances for         role: "user",
back-foot defence and drives (5.095 and 5.103 respectively)          content: [
aligns with the intuition that these techniques often share            {text: "Here are three frames of a
similar motion characteristics. The slightly higher distance            person hitting a cricket shot."},
for miscellaneous shots (5.843) is expected given the greater          {image: ref_frame1},
variance in this category. This analysis complements the re-           {image: ref_frame2},
trieval accuracy metrics presented in the main paper by pro-           {image: ref_frame3},
viding direct evidence of improved embedding organization.             {text: "Here are three more frames.
                                                                        Taking the earlier video as reference,
VLM Evaluation Details                                                  comment on this person’s stance,
We evaluated three Vision-Language Models (VLMs) on                     weight transfer and overall shot
cricket technique assessment: Qwen-VL-7B, Claude 3.5                    quality."},
Sonnet, and GPT-4V. Each model was tested on their abil-               // Query frames
ity to assess cricket shots with and without reference videos.         {image: query_frame1},
Here we provide some qualitative observations from the ex-             {image: query_frame2},
periments.                                                             {image: query_frame3}
   Qwen-VL-7B:                                                       ]
                                                                   }
 • Configuration: bfloat16, max pixels: 720×1080, 1.0 fps

