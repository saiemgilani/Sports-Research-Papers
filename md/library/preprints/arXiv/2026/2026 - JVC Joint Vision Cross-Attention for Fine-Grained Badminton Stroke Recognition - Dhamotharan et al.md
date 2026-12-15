<!-- source: library/preprints/arXiv/2026/2026 - JVC Joint Vision Cross-Attention for Fine-Grained Badminton Stroke Recognition - Dhamotharan et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.21588 -->
<!-- authors: Navneeth Dhamotharan, Bin Han -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-15; equations, tables and figures are NOT preserved - consult the PDF for those -->

# JVC: Joint Vision Cross-Attention for Fine-Grained Badminton Stroke Recognition

                                                JVC: Joint Vision Cross-Attention for
                                             Fine-Grained Badminton Stroke Recognition

                                                           Navneeth Dhamotharan1         and Bin Han1

                                                                      University of Washington
                                                                       {nd17,bh193}@uw.edu
arXiv:2612.21588v1 [cs.CV] 14 Dec 2026




                                               Abstract. Badminton is one of the fastest racket sports, making fine-
                                               grained stroke recognition challenging due to rapid motion, brief contact
                                               events, and subtle differences between visually similar strokes. Existing
                                               RGB–pose methods often combine appearance and skeleton features only
                                               after substantial spatial or temporal aggregation, limiting pose-guided
                                               access to local visual evidence. We propose JVC, a Joint Vision Cross-
                                               Attention model in which joint-aligned skeleton tokens query spatial vi-
                                               sual tokens frame by frame, allowing body-structured motion cues to
                                               guide visual feature selection. The fused representations are further re-
                                               fined through divided joint–time attention and aggregated using motion-
                                               aware temporal weighting. On FineBadminton-20K, JVC achieves 79.00%
                                               eight-class stroke-recognition accuracy, outperforming the strongest RGB–
                                               pose fusion baseline by 1.76 percentage points and the strongest badminton-
                                               specific baseline by 3.14 points. These results demonstrate the effective-
                                               ness of joint-conditioned visual fusion for badminton stroke recognition.

                                               Keywords: Fine-grained action recognition · Human motion · Sports
                                               vision · Cross-attention



                                         1   Introduction

                                         Computer vision has increasingly supported the analysis of sports videos, en-
                                         abled by larger annotated datasets and stronger models. Badminton, however,
                                         remains a particularly challenging setting for fine-grained action recognition.
                                         Strokes often share similar preparation and follow-through patterns, while their
                                         most discriminative differences occur during a brief interval. Accurate recogni-
                                         tion therefore requires jointly reasoning about body kinematics, temporal dy-
                                         namics, and local visual evidence around the player and racket [6, 7].
                                             Skeleton-based action recognition represents human motion through trajecto-
                                         ries of body joints. Graph convolutional networks, such as ST-GCN [12], model
                                         the spatial and temporal structure of the human skeleton, while transformer-
                                         based architectures such as SkateFormer [3] further decompose skeletal motion
                                         into specialized joint–temporal attention streams. Nevertheless, skeleton-only
                                         representations omit appearance cues that may be important when different
                                         strokes exhibit similar poses or when pose estimates are unreliable.
2         N. Dhamotharan, B.Han




Fig. 1: Representative examples of all 8 stroke classes in FineBadminton-20K. Yellow
skeletons are overlaid only for visualization; JVC receives the RGB frames and ex-
tracted skeleton coordinates as separate inputs.


    Existing RGB–pose models usually combine the two modalities through coarse
fusion techniques. Early-fusion methods concatenate pose features with per-
frame CNN embeddings before temporal modeling [4, 5]. Token-fusion meth-
ods insert a pose representation among visual patch tokens in a video trans-
former [1, 11]. Late-fusion methods encode RGB and skeleton inputs separately
and combine their clip-level representations [10]. These approaches incorporate
both modalities, but do not explicitly allow individual body joints to select
relevant local visual evidence before temporal aggregation. Badminton-specific
methods such as BST [2] and TemPose [7] effectively model structured pose,
shuttle trajectory, or court context, but remain primarily skeleton- and context-
driven rather than directly aligning joint motion with RGB appearance.
    We propose JVC, a Joint Vision Cross-Attention model for frame-level RGB–
skeleton fusion. JVC encodes skeleton motion using a four-stream SkateFormer-
style encoder [3] and extracts spatial visual tokens using a Conv3D backbone [10].
At each frame, skeleton joint tokens query visual patch tokens through cross-
attention, allowing body-structured motion cues to guide the selection of local
appearance features. On FineBadminton-20K [6], JVC achieves 79.00% stroke-
type accuracy, outperforming the strongest fusion baseline by 1.76 percentage
points and the strongest badminton-specific baseline by 3.14 percentage points.
Our main contributions are:
    – We introduce a joint-to-vision cross-attention method that uses individual
      skeleton joints to query aligned visual patches in each frame.
    – We develop a motion-weighted temporal readout that combines skeleton-
      motion pooling with temporal max pooling to emphasize discriminative mo-
      ments.
             Joint Vision Cross-Attention for Badminton Stroke Recognition       3

 – We conduct an evaluation against early-, token-, and late-fusion architectures
   as well as badminton-specific baselines, demonstrating the effectiveness of
   joint-conditioned visual fusion for fine-grained stroke recognition.


2   Related Work

Fine-grained badminton understanding. FineBadminton-20K [6] provides hit-
level annotations for fine-grained badminton video understanding across eight
stroke classes. The benchmark highlights the difficulty of distinguishing strokes
that share similar preparation and follow-through patterns, with discriminative
evidence often concentrated around a brief contact interval. Badminton-specific
models therefore commonly exploit structured motion and domain knowledge.
BST [2] combines skeleton features with shuttle trajectory and court position,
while TemPose [7] models temporal dynamics through joint and bone represen-
tations. These methods demonstrate the value of pose and badminton-specific
context, but do not directly align skeletal motion with local RGB appearance.

Skeleton-based action recognition. Skeleton-based action recognition represents
human motion through the spatial and temporal relationships among body
joints. ST-GCN [12] models the skeleton as a spatio-temporal graph, establish-
ing a widely used foundation for pose-based action recognition. More recent
transformer architectures, such as SkateFormer [3], organize attention into spe-
cialized skeletal-temporal branches that capture different combinations of joint
relationships and motion ranges. Such structured representations are well suited
to badminton, where subtle differences in arm, trunk, and foot movement can
distinguish visually similar strokes. Nevertheless, skeleton-only models omit ap-
pearance cues around the player, racket, and surrounding scene and remain
sensitive to pose-estimation errors.

RGB–pose fusion for action recognition. RGB video models, including spatio-
temporal convolutional networks [10] and video transformers such as TimeS-
former [1], learn appearance and motion directly from image sequences. Multi-
modal models commonly incorporate pose through early feature concatenation,
pose-token insertion, or late fusion of independently encoded clip representations.
Although these strategies combine RGB and skeletal information, they typically
fuse the modalities globally rather than allowing individual joint representations
to retrieve relevant spatial visual evidence.

Innovation. JVC addresses this limitation through frame-level joint-to-vision
cross-attention. Joint-aligned skeleton tokens serve as queries over spatial visual
tokens, enabling body-structured motion cues to guide visual feature selection
before temporal aggregation. This design connects structured skeleton modeling
with local RGB evidence for fine-grained badminton stroke recognition.
4             N. Dhamotharan, B.Han


     RGB clip C       Visual encoder Ev    Visual tokens         K, V=Zv                          Motion-           Classifier
    C ∈ RT ×H×W ×3         Conv3D            Zv ∈ RT ×Nv ×d                                       Weighted          Linear +
                                                                                                  Pooling            Softmax

                                                                           Joint-to-Vision
                                                                           Cross-Attention

    Skeleton clip S   Kinematic encoder Es       Joint tokens                                    Divided ST         ŷ ∈ R8
      S ∈ RT ×J×3            SkateFormer          Zs ∈ RT ×J×d    Q=Zs                           Transformer
                                                                                                                     8 stroke
                                                                                                                      classes




Fig. 2: Overview of JVC. The RGB clip \protect \mathbf  {C} and skeleton sequence \protect \mathbf  {S} are encoded
into spatial visual tokens \protect \mathbf  {Z}_v and joint-aligned skeleton tokens \protect \mathbf  {Z}_s , respectively. At
each frame, skeleton tokens query visual tokens through joint-to-vision cross-attention.
The resulting joint-conditioned features are refined by divided joint-time attention and
summarized using motion-weighted mean pooling and temporal max pooling for eight-
way stroke classification.



3       Method

This section describes the input representation, the proposed JVC architecture,
and the training protocol used for JVC and the fusion baselines.


3.1        Dataset and Input Representation

Each example is a hit-level clip from FineBadminton-20K [6]. We use the merged
English annotation list, which contains 20,757 clips across eight stroke classes.
The clips are partitioned into 14,503 training examples, 1,987 validation exam-
ples and 4,266 test examples. For each clip, we uniformly sample T=16 frames
and resize each RGB frame to H=W=224. The resulting RGB input is de-
noted by C ∈ RT ×H×W ×3 . We use MediaPipe [9] to extract J=33 body joints
from each frame. The corresponding skeleton sequence is S ∈ RT ×J×3 , where
each joint is represented by its three coordinate values. We use class-balanced
sampling during training to reduce the effect of class imbalance.


3.2        JVC Architecture

Figure 2 presents the JVC architecture. It consists of an RGB encoder, a skele-
ton encoder, frame-level joint-to-vision cross-attention, divided joint-time refine-
ment, and motion-aware temporal aggregation.

RGB and skeleton encoding. A spatio-temporal Conv3D encoder [10] maps the
RGB clip to Zv = Ev (C) ∈ RT ×Nv ×d , where N_v=8 denotes the number of spa-
tial visual tokens per frame and d=128 is the feature dimension. A SkateFormer-
style skeleton encoder [3] maps the skeleton sequence to Zs = Es (S) ∈ RT ×J×d .
Each element \protect \mathbf  {Z}_{s,t,j} is a joint-aligned skeleton token that represents joint j at
frame t, contextualized by the other joints and frames in the clip.
                   Joint Vision Cross-Attention for Badminton Stroke Recognition                                                                                                                                                                                                                                                                                                                                                           5

Joint-to-vision cross-attention. The central component of JVC uses the skeleton
tokens as queries over the spatial visual tokens. For each frame t, after 2×2
pooling of Zv,t to Nv′ =9, we compute

                            \begin {aligned} \mathbf {Q}_t = \mathbf {Z}_{s,t}\mathbf {W}_Q,\; \mathbf {K}_t = \mathbf {Z}_{v,t}\mathbf {W}_K,\; \mathbf {V}_t = \mathbf {Z}_{v,t}\mathbf {W}_V, \\ \mathbf {A}_t = \operatorname {softmax}_{N_v} \left (\frac {\mathbf {Q}_t\mathbf {K}_t^\top }{\sqrt {d}}\right ),\; \mathbf {Z}_{f,t} = \mathbf {Z}_{s,t} +\mathbf {A}_t\mathbf {V}_t . \end {aligned} \label {eq:cross_attention} 
                                                                                                                                                                                                                                                                                                                                                                                                                                          (1)


Here, \protect \mathbf  {A}_t \in \mathbb {R}^{J \times N_v} contains the attention weights from each skeleton joint to
the N_v visual locations in frame t. Consequently, Zf ∈ RT ×J×d contains one
joint-conditioned visual representation for each joint and frame.
    The output Zf ∈ RT ×J×d preserves the joint-token layout, with each joint
token enriched by frame-local visual evidence. We concatenate Z = [Zf ; Z̃v ] ∈
                   ′
RT ×(J+Nv )×d and refine Z with spatial multi-head self-attention over tokens,
then temporal over frames [1, 11].
    For readout, we average all tokens within each frame to get a per-frame vector
ht, and compute temporal motion weights from skeleton[︁ motion                                     ∑︁       magnitude,]︁
specifically st = maxj ∥∆jt,j ∥2 , w = softmaxt (s), and f =                                          t t t ∥ maxt ht
                                                                                                       w h
before linear classification.

3.3      Training Details
We train the model using cross-entropy loss for eight-way stroke classification.
Training uses a batch size of 4 with gradient accumulation over four steps, giv-
ing an effective batch size of 16. We optimize the model using AdamW [8] with
a base learning rate of 10^{-4} , separate learning-rate multipliers for the Conv3D
and skeleton encoders, cosine annealing with warm restarts, and label smoothing
of 0.1. Video augmentations include horizontal flipping, random affine transfor-
mations, color jitter, and random erasing. The JVC vision encoder is initialized
from the trained Conv3D baseline checkpoint.


4     Results
We report eight-class stroke-recognition accuracy on the FineBadminton-20K
test set. We summarize the results through three main takeaways.

4.1      (T1) JVC Achieves the Highest Test Accuracy
Table 1 compares JVC with RGB–pose fusion models and badminton-specific
structured-motion baselines. JVC achieves an accuracy of 79.00%, outperform-
ing the strongest fusion baseline, Conv3D, by 1.76 percentage points. It also ex-
ceeds CNN-LSTM and TimeSformer by 14.58 and 17.77 points, respectively. The
improvement over Conv3D provides the most direct comparison, as both meth-
ods use RGB and pose. These results indicate that frame-level joint-conditioned
visual fusion is more effective than the evaluated pose-conditioning strategy.
6       N. Dhamotharan, B.Han

Table 1: Test accuracy on FineBadminton-20K. JVC and the RGB–pose fusion
baselines share the same split, random seed, pose extractions, frame-sampling strategy,
and evaluation protocol. Re-implemented badminton-specific baselines follow their orig-
inal input conventions where applicable. ‡ denotes shuttle-trajectory or court-position
annotations beyond player skeletons.

                             Stroke            Acc. (%)
                             Serve                96.8
                             Clear                84.2
                             Smash                82.6
                             Net Shot             85.0
                             Lob                  79.5
                             Drive                63.3
                             Defensive Shot       73.5
                             Drop                 56.9



    JVC also obtains higher accuracy than the re-implemented badminton-specific
baselines. In particular, it exceeds BST by 3.14 percentage points, although BST
additionally uses shuttle-trajectory and court-position annotations. Conv3D al-
ready improves over BST by 1.38 points, and JVC provides a further 1.76-point
improvement over Conv3D. Together, these results show that RGB appearance
contributes information beyond structured skeleton motion and that JVC more
effectively combines the two modalities under the evaluated setting.
    Figure 3 presents representative predictions. Successful examples generally
contain distinctive body orientation and swing progression across the sampled
frames. Errors occur primarily between visually similar classes. For example,
smash and drop strokes can exhibit similar preparation and follow-through from
the broadcast viewpoint, while their most discriminative evidence may be con-
fined to a brief contact interval that is not well represented by uniform frame
sampling. These examples motivate the future directions discussed in Sec. 5.


4.2   (T2) Serve Recognition Dominates JVC Performance

Per-class test accuracy is highest on Serve (96.8%), with strong performance
on Clear (84.2%), Smash (82.6%), Net Shot (85.0%), and Lob (79.5%). Drive
(63.3%) and Defensive Shot (73.5%) remain the most challenging categories,
while Drop is the weakest overall at 56.9%. These results show that JVC han-
dles most strokes well, though subtle, data-scarce classes (Drop, Drive) remain
challenging even with task-specific modeling and pose features.


4.3   (T3) Zero-Shot Vision-Language Models Remain Near Chance

We additionally evaluate zero-shot vision-language models using the same sam-
pled frames, nine-class (incl. Other) label set, and prompt. For each model, we
              Joint Vision Cross-Attention for Badminton Stroke Recognition          7




Fig. 3: Representative JVC predictions. Each example shows four uniformly sam-
pled frames from one hit clip. Correct and incorrect predictions are indicated in green
and red, respectively. The examples illustrate successful recognition across multiple
stroke classes as well as confusions between visually similar strokes.


compare RGB-only input with pose-augmented input, which appends a per-
frame MediaPipe landmark sequence in text along with RGB frames. Chance
accuracy for this task is 11.11%.
   Qwen3-VL achieves 12.52% accuracy with RGB-only input and 13.27% with
pose-augmented input, an improvement of 0.75 percentage points. GPT-5.6 Luna
decreases from 16.57% to 14.51%, a decrease of 2.06 points. These results suggest
that pose augmented text alone are insufficient for zero-shot recognition of fine-
grained badminton strokes and that task-specific temporal modeling remains
important.


5    Limitations and Future Directions
Fine-grained badminton stroke recognition remains challenging because identity
depends on motion, contact, and differences in preparation and follow-through.
    Our results indicate that intersection between RGB and skeleton representa-
tions matters: frame-level joint-to-vision cross-attention outperforms the evalu-
ated fusion baselines, while zero-shot VLMs provide limited gains.
    Several limitations remain. First, JVC depends on estimated skeletons and is
prone to pose errors from rapid motion, occlusion, and low resolution. Second,
uniform sampling may miss the brief, discriminative contact interval. Third,
class imbalance may weaken performance on rare strokes. Finally, evaluation is
limited to a single dataset and test split.
    Future work could start with alternative pose estimators and datasets to test
generalization, alongside different RGB–skeleton fusion mechanisms and auxil-
iary supervision from shuttle paths and court position.
8       N. Dhamotharan, B.Han

References
 1. Bertasius, G., Wang, H., Torresani, L.: Is Space-Time Attention All You Need
    for Video Understanding? In: Meila, M., Zhang, T. (eds.) Proceedings of the 38th
    International Conference on Machine Learning. Proceedings of Machine Learning
    Research, vol. 139, pp. 813–824. PMLR (Jul 2021), https://proceedings.mlr.
    press/v139/bertasius21a.html
 2. Chang, J.Y.: BST: Badminton Stroke-type Transformer for Skeleton-based Action
    Recognition in Racket Sports. In: Proceedings of the IEEE/CVF Conference on
    Computer Vision and Pattern Recognition (CVPR) Workshops. pp. 9889–9898
    (Jun 2026)
 3. Do, J., Kim, M.: Skateformer: skeletal-temporal transformer for human action
    recognition. In: European Conference on Computer Vision. pp. 401–420. Springer
    (2025)
 4. Graves, A., Schmidhuber, J.: Framewise phoneme classification with bidirec-
    tional LSTM and other neural network architectures. Neural Networks 18(5),
    602–610 (2005). https://doi.org/10.1016/j.neunet.2005.06.042, https:
    //www.sciencedirect.com/science/article/pii/S0893608005001206
 5. He, K., Zhang, X., Ren, S., Sun, J.: Deep Residual Learning for Image Recognition
    (2015). https://doi.org/10.48550/ARXIV.1512.03385, https://arxiv.org/
    abs/1512.03385
 6. He, X., Liu, W., Ma, S., Liu, Q., Ma, C., Wu, J.: Finebadminton: A multi-level
    dataset for fine-grained badminton video understanding (2025), https://arxiv.
    org/abs/2508.07554
 7. Ibh, M., Grasshof, S., Witzner, D., Madeleine, P.: TemPose: a new skeleton-based
    transformer model designed for fine-grained motion recognition in badminton. In:
    2023 IEEE/CVF Conference on Computer Vision and Pattern Recognition Work-
    shops (CVPRW). pp. 5199–5208 (2023). https://doi.org/10.1109/CVPRW59228.
    2023.00548
 8. Loshchilov, I., Hutter, F.: Decoupled Weight Decay Regularization (2019), https:
    //arxiv.org/abs/1711.05101
 9. Lugaresi, C., Tang, J., Nash, H., McClanahan, C., Uboweja, E., Hays, M., Zhang,
    F., Chang, C.L., Yong, M.G., Lee, J., Chang, W.T., Hua, W., Georg, M., Grund-
    mann, M.: MediaPipe: A Framework for Building Perception Pipelines (2019),
    https://arxiv.org/abs/1906.08172
10. Tran, D., Wang, H., Torresani, L., Ray, J., LeCun, Y., Paluri, M.: A Closer Look
    at Spatiotemporal Convolutions for Action Recognition (2017). https://doi.org/
    10.48550/ARXIV.1711.11248, https://arxiv.org/abs/1711.11248
11. Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A.N.,
    Kaiser, Ł., Polosukhin, I.: Attention is All you Need. In: Guyon, I., Luxburg,
    U.V., Bengio, S., Wallach, H., Fergus, R., Vishwanathan, S., Garnett, R. (eds.)
    Advances in Neural Information Processing Systems. vol. 30. Curran Associates,
    Inc. (2017), https://proceedings.neurips.cc/paper_files/paper/2017/file/
    3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf
12. Yan, S., Xiong, Y., Lin, D.: Spatial temporal graph convolutional networks for
    skeleton-based action recognition (2018), https://arxiv.org/abs/1801.07455
