<!-- source: library/preprints/arXiv/2026/2026 - Hard Cases Need More Experts Boundary-Aware MoE for Action Quality Assessment - Yu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.19629 -->
<!-- authors: Guoqing Yu, Xianbing Zhao, Buzhou Tang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-15; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Hard Cases Need More Experts: Boundary-Aware MoE for Action Quality Assessment

                                                                           Hard Cases Need More Experts:
                                                                  Boundary-Aware MoE for Action Quality Assessment
                                                                              Guoqing Yu1 , Xianbing Zhao2∗ , Buzhou Tang1,3∗
                                                                                         1
                                                                                  Harbin Institute of Technology, Shenzhen
                                                                                            2
                                                                                              Jiangnan University
                                                                                         3
                                                                                           Peng Cheng Laboratory
                                                                 yuguoqing2025@163.com, zhaoxianbing_hitsz@163.com, tangbuzhou@hit.edu.cn

                                                                                                                                               (a) Pairwise Ranking Error across Score Gaps                                              (b) Regression Error by Boundary Difficulty
                                                                      Abstract
arXiv:2612.19629v1 [cs.CV] 12 Dec 2026




                                                                                                                                                                                                Regression error |pred − label|
                                                                                                                                                                                                                                           Slope = −0.064




                                                                                                               Pairwise rank error rate (%)
                                                                                                                                              40   37.9%                                                                          0.25
                                                                                                                                                                                                                                           Pearson r = −0.16
                                           Action Quality Assessment (AQA) aims to automatically eval-                                                                                                                            0.20
                                                                                                                                              30
                                           uate the quality of human actions and is widely used in                                                                                                                                0.15
                                                                                                                                                       19.6%
                                           competitive sports, medical rehabilitation, and skill training,                                    20
                                                                                                                                                                                                                                  0.10
                                           where relative quality relationships among samples are cru-
                                                                                                                                              10            7.7%                                                                  0.05
                                           cial. However, existing methods typically devote the same
                                                                                                                                                                   2.9%
                                           inference and training effort to all samples, without prior-                                        0
                                                                                                                                                                          1.1%
                                                                                                                                                                                                                                  0.00
                                           itizing samples with high ranking uncertainty. Given em-                                                0       10        20          30   40   50                                            0.0      0.1       0.2       0.3       0.4
                                                                                                                                                           Score gap (% of score)                                                                   Boundary difficulty
                                           pirical evidence that samples in dense regions of the qual-                                                                                                                                      (fraction of samples within margin)
                                           ity space exhibit more frequent pairwise ranking errors, we
                                           define these regions as ranking uncertainty boundaries and          Figure 1: Motivation evidence based on PAMFN predictions
                                           these samples as boundary samples. Although regression er-          on the FS1000 test set. (a) Ranking error rates are signifi-
                                           ror may seem an intuitive measure of sample difficulty, it is       cantly higher for close-score pairs, indicating that AQA rank-
                                           unreliable for identifying boundary samples, highlighting the
                                                                                                               ing uncertainty is dominated by samples with subtle quality
                                           need for explicit identification and prioritization. Accordingly,
                                           we propose Boundary-Aware Mixture of Experts (BAMoE),               differences. (b) The near-zero fitted slope and low Pearson
                                           which allocates more modeling capacity to boundary sam-             correlation coefficient indicate no clear linear relationship
                                           ples through a Boundary Difficulty Estimator (BDE) and a            between regression error and boundary difficulty.
                                           Difficulty-Conditioned Router (DCR). Specifically, BDE pre-
                                           dicts the boundary difficulty from coarse-grained temporal
                                           features, while DCR adaptively adjusts the number of effec-
                                                                                                               categories, AQA evaluates how well an action is performed
                                           tive experts through a temperature mechanism. This design
                                           assigns more effective experts to hard cases with high ranking      and therefore requires models to capture action semantics
                                           uncertainty, transforming expert collapse in mixture of experts     and fine-grained execution quality. In real AQA scenarios,
                                           training into controllable modeling capacity allocation. Fur-       models need not only to predict scores accurately but also
                                           thermore, we introduce Boundary-Prioritized Training (BPT),         to assess the relative quality ranking among samples pre-
                                           which combines boundary difficulty with regression error to         cisely. Samples with clearly different quality levels are usu-
                                           increase the training frequency of high-priority samples. Ex-       ally easy to rank, whereas close-score samples often differ
                                           periments on three benchmarks demonstrate that BAMoE out-           only in subtle aspects such as motion amplitude, stability,
                                           performs or matches state-of-the-art methods.                       rhythm, or completion details. To examine this issue, we
                                                                                                               analyze predictions from PAMFN (Zeng and Zheng 2024)
                                                                                                               on the FS1000 test set (Xia et al. 2023), with the results
                                                                 Introduction                                  shown in Figure 1. Figure 1(a) shows that pairs with smaller
                                         As a fundamental problem in computer vision and multime-              score gaps have higher ranking error rates, indicating that
                                         dia analysis, Action Quality Assessment (AQA) has garnered            the principal ranking uncertainty in AQA arises from sam-
                                         extensive attention in recent years (Parmar and Tran Morris           ples with subtle quality differences in dense regions of the
                                         2017; Parmar and Morris 2019; Xu et al. 2025c). It spans a            quality space. Therefore, we define samples located in these
                                         wide range of applications, from sports performance scoring           ranking uncertainty boundary regions as boundary samples
                                         (Xia et al. 2023), medical rehabilitation assessment (Capecci         and use the fraction of neighboring samples within a score
                                         et al. 2019), and artistic performance analysis (Chen 2025),          margin as their boundary difficulty. Figure 1(b) further shows
                                         to skill training feedback (Gao et al. 2014). Unlike action           that regression error does not exhibit a clear linear relation-
                                         recognition, which focuses primarily on identifying action            ship with ground-truth boundary difficulty, indicating that
                                                                                                               boundary samples cannot be reliably identified by regression
                                            ∗
                                              Corresponding author.                                            error. How to explicitly identify such samples and allocate
                                         Copyright © 2027, Association for the Advancement of Artificial       greater modeling capacity to them is therefore a key issue for
                                         Intelligence (www.aaai.org). All rights reserved.                     improving the fine-grained assessment capability of AQA.
   In recent years, numerous studies have sought to enhance        • Empirical analysis indicates that sample difficulty in AQA
AQA models through temporal modeling, modality fusion,               cannot be simply characterized by regression error and
and semantic assistance. Based on their modeling paradigms,          should instead be determined by boundary difficulty.
existing AQA methods can be broadly categorized into three           Based on this insight, BAMoE explicitly estimates bound-
groups: 1) Unimodal temporal modeling methods. These                 ary difficulty without additional annotations, providing an
approaches primarily rely on video features, enhancing ac-           appropriate reference for allocating modeling capacity.
tion quality representations through temporal parsing, graph       • We conduct several experiments and visualizations on
modeling, or contrastive learning (Pirsiavash, Vondrick, and         three standard AQA benchmarks, i.e., FS1000, Fis-V,
Torralba 2014; Xu et al. 2019; Yu et al. 2021; Bai et al. 2022;      and RG. The results show that BAMoE outperforms or
Liu et al. 2025). 2) Multimodal fusion methods. Video, opti-         matches state-of-the-art methods.
cal flow, and audio respectively provide appearance, motion,
and rhythm cues. Multimodal methods integrate this comple-
mentary information to improve long-video AQA capability                                Related Work
(Lee et al. 2021; Xia et al. 2023; Zeng and Zheng 2024; Xu
                                                                  Action Quality Assessment
et al. 2025c; Wang, Wang, and Chen 2025; Xu et al. 2026).
3) Semantics-enhanced methods. Recent works further in-           AQA aims to assess how well human actions are performed
troduce textual knowledge or quality-guided representations       and therefore requires finer-grained discrimination than ac-
to assist the model in understanding action standards (Xu         tion recognition. Early methods mainly rely on unimodal vi-
et al. 2025a; Gedamu et al. 2024; Xu et al. 2025b). Despite       sual cues and improve quality representation through tempo-
these advances, they still suffer from three critical limita-     ral modeling, score regression, or contrastive learning (Pirsi-
tions: i) they allocate the same inference and training effort    avash, Vondrick, and Torralba 2014; Parmar and Tran Morris
to all samples regardless of ranking difficulty, wasting ef-      2017; Parmar and Morris 2019; Xu et al. 2019; Yu et al. 2021;
fort on easy samples while providing insufficient effort for      Bai et al. 2022), while later works further introduce graph
hard samples; ii) they lack an explicit definition and identi-    structures, hierarchical reasoning, and adaptive spatiotem-
fication mechanism for hard samples, since regression error       poral modeling to capture action phases and local errors
alone cannot indicate whether a sample lies in a ranking un-      (Zhou et al. 2023, 2024; Liu et al. 2025). Recent multimodal
certainty boundaries; iii) some methods introduce additional      methods exploit video, optical flow, audio, or textual de-
annotations unavailable in the original datasets, such as tex-    scriptions to provide complementary cues for appearance,
tual knowledge, substantially increasing annotation costs.        motion, rhythm, and scoring criteria (Lee et al. 2021; Xia
   To address the above issues, we propose a novel Boundary-      et al. 2023; Wang, Wang, and Chen 2025; Zeng and Zheng
Aware Mixture of Experts (BAMoE) framework that enables           2024; Xu et al. 2025c; Du et al. 2023; Gedamu et al. 2024;
difficulty-adaptive AQA by incorporating boundary difficulty      Xu et al. 2025b). Despite these advances, most existing AQA
into both inference and training. First, a lightweight Bound-     pipelines still process all samples with a uniform capacity,
ary Difficulty Estimator (BDE) uses coarse-grained temporal       leaving boundary samples with high ranking uncertainty and
features to estimate the degree of each sample in the ranking     subtle quality differences insufficiently modeled.
uncertainty boundaries, thereby determining its boundary
difficulty. A Difficulty-Conditioned Router (DCR) then con-       Mixture of Experts
verts the predicted boundary difficulty into a softmax tem-       Mixture of Experts (MoE) improves model capacity and con-
perature: samples with low boundary difficulty are modeled        ditional computation by sparsely routing input features to one
predominantly by a few experts under low-entropy routing,         or more specialized experts (Jacobs et al. 1991). In multi-
whereas samples with high boundary difficulty are collabora-      modal learning, MoE is commonly used to model modality,
tively modeled by more effective experts under high-entropy       task, or scenario heterogeneity (Bao et al. 2022; Mustafa
routing. In this way, BAMoE transforms expert collapse in         et al. 2022; Zhong et al. 2024; Wu et al. 2024). Recent AQA
MoE into a controllable allocation of modeling capacity,          work also introduces expert mechanisms for modality com-
with boundary difficulty determining the number of effec-         pletion, or expert fusion (Xu et al. 2026). These methods
tive experts. During training, Boundary-Prioritized Training      address modality fusion or representation completion, with
(BPT) combines boundary difficulty with prediction error to       little emphasis on sample-level ranking uncertainty. Prior
determine sampling priority while maintaining basic cover-        work (Huang et al. 2024) suggests harder inputs may need
age of low-priority samples. Through the synergy of BDE,          more experts. Its router uses confidence thresholds to select
DCR, and BPT, BAMoE concentrates limited model capac-             a discrete set of experts without explicitly defining input dif-
ity and training budget on boundary samples that are more         ficulty. BAMoE instead continuously adjusts the number of
discriminatively valuable yet harder to distinguish.              effective experts by modulating the router temperature ac-
   The main contributions of this work are summarized as          cording to boundary difficulty. Unlike curriculum learning
follows:                                                          or hard example mining, which primarily adjusts training
                                                                  data according to predefined difficulty, loss, or confidence
 • We propose BAMoE, an adaptive AQA framework that               (Bengio et al. 2009; Kumar, Packer, and Koller 2010; Shri-
   unifies BDE, DCR, and BPT to allocate more modeling            vastava, Gupta, and Girshick 2016; Lin et al. 2017), BAMoE
   capacity to hard samples in dense quality regions with         links boundary difficulty to inference-time expert participa-
   high ranking uncertainty.                                      tion and training-time sampling priority.
    Flow     Video            Audio
                                        Easy / Non-boundary sample                    Hard / Boundary sample                      Ltask                    Score
                                              d̂ i low   low                            d̂ i high    high
                                                                                                                                           Scorer Head

     Projection & Concat                w1     w2    w3   w4           wK             w1     w2       w3    w4           wK       Refined-feature Fusion
                                                 ~1 effective expert                         more effective experts
     Positional Encoding                       Low temperature                             High temperature

    Temporal Enhancement
                                                    Boundary                  d̂ i         Difficulty-conditioned                  E       E       E        E ... E
                                      Lbde     Difficulty Estimator                                Router                              1       2       3      4        K
                                                                            Lalign
                                                                                                                                                                  Lexpert

Boundary-Prioritized Training                                                                                                                Mini-batches
                                                                                                   Priority level
                     prediction                                                                                                             (sampled by πi)
             +          error
                                                                                            High      Medium     Low
                                           (sampling priority score)                         1.0       0.5        0.2
      d̃ i               ẽi

Figure 2: Overall framework of BAMoE. BAMoE consists of multimodal temporal encoding, boundary-aware mixture of experts
(including BDE and DCR), and boundary-prioritized training (BPT). BDE estimates boundary difficulty from multimodal
temporal representation, DCR adjusts the entropy of expert weights through a temperature mechanism, and BPT increases the
sampling frequency of samples with high priority. Note that easy/non-boundary and hard/boundary samples in this work refer
to samples with relatively low and high boundary difficulty, respectively.


                                  Method                                             where Tall = 3T . A shared temporal enhancement module
This section introduces BAMoE. We first define the task and                          Es (·) then models cross-modal temporal dependencies:
the overall framework, and then present Temporal Encoding,
BDE, MoE, DCR, BPT, and the optimization objective.                                                          Ci = Es (Hi ) ∈ RTall ×D .                                 (4)
                                                                                     The resulting coarse-grained representation Ci contains
Problem Definition and Overall Framework                                             complementary appearance, motion, and rhythm cues.
Consider a dataset with N samples D = {(xi , yi )}N      i=1 ,
where xi is the i-th sample and yi ∈ R is its quality score.                         Boundary Difficulty Estimator
For multimodal AQA, we use video, optical flow, and audio
                                                                                     To explicitly estimate the degree to which the sample lies
modalities, denoted as m ∈ M = {v, f, a}. The temporally
                                                      T ×Cm                          in ranking uncertainty boundaries, we design BDE. It first
aligned backbone feature of modality m is Xm    i ∈ R        ,
                                                                                     applies mean pooling to obtain ci and predicts boundary
where T is the sequence length and Cm is the feature di-
                                                                                     difficulty through a MLP gd (·) and a sigmoid activation σ:
mension. The goal is to learn a scoring function F (·) that
predicts ŷi = F (xi ) while preserving both score accuracy                                ci = Pool(Ci ) ∈ RD ,              dˆi = σ (gd (ci )) ∈ [0, 1].              (5)
and relative quality relationships.
   The overall process can be written as
                                 (︁          )︁                                      A higher predicted boundary difficulty dˆi indicates a denser
                ŷi = F (xi ) = h Pool(Zi ) ,             (1)                        local score distribution, and greater ranking difficulty, and
where Zi is the representation after modeling and fusion,                            thus calls for stronger expert modeling.
Pool(·) is mean pooling, and h(·) is a lightweight MLP scorer                           To train BDE without additional manual annotations, we
head. The following modules define how Zi is constructed.                            construct derived auxiliary targets from the score distribution
                                                                                     of each training batch. Given a batch B with size B, the
Multimodal Temporal Encoding                                                         ground-truth boundary difficulty of sample i is
For each modality m ∈ M, a modality-specific projection                                                    1 ∑︂
layer ϕm (·) maps the input feature to a shared latent space:                                         di =        I (|yi − yj | < δ) ,           (6)
                                                                                                           B
                                      T ×D                                                                              j∈B
                 Hm            m
                    i = ϕm (Xi ) ∈ R        ,             (2)
where ϕm (·) is a lightweight MLP and D is the shared hidden                         where δ is a score margin. Thus, di measures the fraction of
dimension. We concatenate the projected modality features                            batch samples within the score margin and serves as ground-
and add sinusoidal positional encoding P ∈ RTall ×D :                                truth boundary difficulty without additional manual annota-
                           (︂            )︂                                          tions. Compared with binary categorization, di gives a con-
           Hi = Concat Hvi , Hfi , Hai + P,               (3)                        tinuous estimate of sample difficulty and better matches the
gradual nature of AQA ranking uncertainty. The BDE loss is            Traditional MoE may suffer from expert collapse as the
                                       )︂2                         router repeatedly favors a few experts, creating positive feed-
                        1 ∑︂ (︂ ˆ
                Lbde =         di − d i .             (7)          back that reduces the participation of others. Rather than pre-
                       B                                           venting this tendency, DCR harnesses it through temperature-
                             i∈B
                                                                   controlled soft routing. Although all experts participate in
Mixture of Experts                                                 the forward pass, easy samples produce concentrated routing
We construct K temporal experts {Ek }K                             weights, causing only a few experts to contribute substan-
                                             k=1 , whose total
number remains constant but effective counts vary with sam-        tially while the others receive negligible task-loss gradients
ple difficulty. Each expert is a Transformer encoder layer with    due to their extremely low routing weights and gradually
independent parameters and refines the same input Ci :             become inactive. In contrast, hard samples produce more
                                                                   uniform weights, allowing more experts to receive meaning-
            Ui,k = Ek (Ci ),       k = 1, 2, . . . , K,     (8)    ful gradients and develop. Consequently, DCR assigns fewer
                                                                   effective experts to easy samples and more to hard samples,
where Ui,k ∈ RTall ×D . Different experts can refine temporal      transforming uncontrolled expert collapse into adaptive ca-
features such as motion amplitude, stability, rhythm, and          pacity allocation.
completion details. We impose no explicit semantic roles              We use the reciprocal Simpson index, a common measure
on the experts, whose specialization is induced mainly by          in MoE, to quantify the number of experts that make actual
gradient allocation conditioned on samples.                        contributions (Simpson 1949; Hill 1973; Vahidi et al. 2026):
   To maintain the basic scoring capability of each expert,
we apply the shared scoring head h(·) to every expert output:                                1
                                                                            Neff (i) = ∑︁K         , Neff (i) ∈ [1, K].       (14)
                                                                                                2
                   ŷi,k = h (Pool(Ui,k )) ,                (9)                           k=1 wi,k
                                                                   It approaches 1 for a one-hot distribution and K for a uni-
where ŷi,k is the quality score predicted by the k-th expert.     form distribution, continuously measuring effective expert
We supervise all expert predictions with the expert loss           participation.
                                    K                                 The final refined fused representation is
                         1 ∑︂ ∑︂              2
            Lexpert =            (ŷi,k − yi ) .           (10)                                  K
                        BK                                                               Zi =
                                                                                                ∑︂
                                                                                                      wi,k Ui,k .               (15)
                             i∈B k=1
                                                                                                k=1
This auxiliary loss allows every expert to retain basic scoring
capability.                                                          To align boundary difficulty with expert participation, we
                                                                   define the routing weight entropy:
Difficulty-Conditioned Router                                                                    K
                                                                                                ∑︂
Traditional MoE routes each input to a fixed number of ex-                           Hi = −           wi,k log wi,k .           (16)
perts and therefore cannot adapt to continuously varying                                        k=1
boundary difficulty. In contrast, DCR adjusts the routing
                                                                   Here, Hi ∈ [0, log K] is the actual entropy. Since dˆi ∈
weights based on the difficulty predicted by BDE, allow-
ing samples with higher boundary difficulty to be jointly          [0, 1], dˆi log K is the target entropy representing routing fully
modeled by more effective experts. The router first generates      controlled by boundary difficulty. The alignment loss is
logits from the pooled representation and predicted difficulty:                               1 ∑︂ (︂                )︂2
                                                                                  Lalign =            Hi − dˆi log K .           (17)
                         (︂         )︂                                                       B
                  qi = r [ci ∥ dˆi ] ∈ RK ,               (11)                               i∈B
                                                                   This loss matches the actual and target entropies, strength-
where [·∥·] denotes concatenation and the MLP r(·) outputs         ening the control of boundary difficulty over expert weights.
K logits qi = [qi,1 , . . . , qi,K ]. Boundary difficulty deter-
mines the routing temperature:                                     Boundary-Prioritized Training
                                                                   To allocate more training resources to hard samples, we
               τi = τmin + dˆi (τmax − τmin ) ,            (12)    design BPT. BPT determines sampling priority according
where 0 < τmin < τmax , so greater difficulty produces a           to predicted boundary difficulty and absolute regression er-
higher temperature. The final routing weights are                  ror, whose normalized values are d˜i and ẽi . The sampling-
         [︃        (︃ )︃]︃                                         priority score si is defined as
                     qi             exp(qi,k /τi )
 wi,k = Softmax              = ∑︁K                    . (13)                           si = αd˜i + (1 − α)ẽi ,            (18)
                     τi    k       l=1 exp(qi,l /τi )
                                                                   where α ∈ [0, 1]. Samples satisfying si ≥ γh , γe ≤ si < γh ,
Temperature scales logit differences. For experts k and l,         and si < γe are assigned high, medium, and low priority,
wi,k /wi,l = exp((qi,k −qi,l )/τi ). Low temperatures amplify      with sampling weights πi = 1.0, 0.5, and 0.2, respectively. A
these differences among experts, producing sharp distribu-         weighted sampler draws samples with replacement, allowing
tions in which large logits dominate, while high temperatures      high-priority hard samples to appear more frequently. Sam-
compress the differences and make expert weights smoother          ples that remain unselected for a long period are restored to
and more uniform.                                                  a high weight after a certain period to avoid forgetting.
                       Sp.Corr. (↑)               MSE (↓)        gymnastics apparatus categories and provide multimodal
Methods
                     TES PCS Avg.           TES    PCS Avg.      data with fine-grained score annotations. Following stan-
MSCADC [CVPR19] 0.500       0.610   0.557   25.93 11.94 18.94    dard AQA practice, we report Spearman’s rank correlation
MS-LSTM [TCSVT19] 0.650     0.780   0.721   19.91 8.35 14.13     (Sp.Corr., higher is better) to measure ranking consistency
Action-Net [MM20]  0.694    0.700   0.697     -     -     -      and mean squared error (MSE, lower is better) to measure
M-BERT [ICLR21]    0.530    0.720   0.634   27.73 12.38 20.06    regression error, with averaged Sp.Corr. computed by Fisher
CoRe [ICCV21]      0.660    0.820   0.751   23.50 9.25 16.38     z transformation. Detailed descriptions of the datasets and
TPT [ECCV22]       0.570    0.760   0.676   27.50 11.25 19.38    evaluation metrics are provided in the appendix included in
GDLT∗ [CVPR22]     0.685    0.820   0.761   19.45 7.69 13.57     the supplementary material.
LUSD-Net [MM23]    0.679    0.823   0.760     -     -     -
MLP-Mixer [AAAI23] 0.680    0.820   0.759   19.57 7.96 13.77
SGN [TMM23]        0.700    0.830   0.773   19.05 7.96 13.51     Experimental Settings
CoFInAl∗ [IJCAI24] 0.716    0.843   0.788   20.88 8.13 14.51
PAMFN∗ [TIP24]     0.754    0.872   0.822   19.62 6.96 13.29     All experiments are implemented in PyTorch and run on
VATP-Net [TCSVT24] 0.702    0.863   0.796     -     -     -      NVIDIA V100 GPUs. In the order Fis-V/FS1000/RG, the
PHI [TIP25]        0.726    0.867   0.808     -     -     -      sequence lengths T are 145/130/70, the numbers of experts
ASGTN∗ [TCSVT25] 0.703      0.845   0.784   19.21 7.72 13.47     K are 8/4/8, and the initial learning rates are 8 × 10−4 /6 ×
QGVL [TMM25]       0.715    0.861   0.800   18.81 6.72 12.77     10−4 /1.1 × 10−4 . We set the score margin δ = 0.1 and tem-
BriMA† [CVPR26]    0.727    0.791   0.761   18.83 9.08 13.96     perature bounds (τmin , τmax ) = (0.05, 1.0) for all datasets.
MCMoE [AAAI26]     0.759    0.880   0.829   18.50 5.81 12.16     The balancing hyperparameters of loss function (λ1 , λ2 , λ3 )
BAMoE(Ours)        0.794    0.882   0.844   14.30 5.63 9.97
                                                                 are (0.1, 0.15, 0.1), (0.6, 0.1, 0.5), and (0.15, 0.3, 0.04) for
                                                                 Fis-V, FS1000, and RG, respectively. Models on all datasets
Table 1: Performance comparison with existing methods on         are trained for 100 epochs. Additional implementation details
Fis-V. Blue, bold, and underline denote the best, second-        are provided in the appendix included in the supplementary
best, and third-best results, respectively. ∗ denotes results    material.
reproduced with official code; † denotes BriMA results re-
produced after completing the incomplete official code; ‡
denotes officially reported MLAVL results obtained without       Performance Comparison
the self-annotated textual knowledge graph for a fair com-       To validate BAMoE, we compare it with three groups of
parison. The same notation applies to the following tables.      representative baselines:
                                                                 1) Unimodal temporal modeling: MSCADC (Parmar and
Optimization Objective                                           Morris 2019), MS-LSTM (Xu et al. 2019), Action-Net (Zeng
                                                                 et al. 2020), CoRe (Yu et al. 2021), TPT (Bai et al. 2022),
BAMoE combines the expert loss, BDE loss, and entropy-           GDLT (Xu, Zeng, and Zheng 2022), LUSD-Net (Ji et al.
alignment loss defined above and supervises the final predic-    2023), CoFInAl (Zhou et al. 2024), PHI (Zhou et al. 2025),
tion with the following task loss:                               and ASGTN (Liu et al. 2025).
                           1 ∑︂             2                    2) Multimodal fusion: M-BERT (Lee et al. 2021), MLP-
                  Ltask =        (ŷi − yi ) .           (19)
                          B                                      Mixer (Xia et al. 2023), PAMFN (Zeng and Zheng 2024),
                             i∈B
                                                                 BriMA (Zhou et al. 2026), and MCMoE (Xu et al. 2026).
The complete objective is                                        3) Semantic enhancement: SGN (Du et al. 2023), VATP-Net
    L = Ltask + λ1 Lexpert + λ2 Lbde + λ3 Lalign ,       (20)    (Gedamu et al. 2024), MLAVL (Xu et al. 2025a), and QGVL
                                                                 (Xu et al. 2025b).
where λ1 , λ2 , and λ3 are balancing hyperparameters. The
                                                                    Tables 1–3 show that BAMoE achieves the best average
four terms jointly support prediction of quality score, basic
                                                                 Sp.Corr. and average MSE on all three datasets. Three ob-
scoring capability of each expert, boundary-difficulty estima-
                                                                 servations can be drawn. i) Allocating more inference and
tion, and the alignment of expert participation with boundary
                                                                 training effort to hard samples effectively improves ranking
difficulty.
                                                                 consistency while also enhancing regression accuracy. ii) To-
                                                                 gether, BDE, DCR, and BPT form a coordinated mechanism
                      Experiments                                for difficulty estimation, expert routing, and training sam-
This section evaluates BAMoE through performance com-            pling. BDE predicts boundary difficulty, DCR adjusts the
parison, component ablation, and visualization analysis, fo-     effective expert count through temperature modulation, and
cusing on its overall performance, the contributions of key      BPT increases the sampling frequency of high-priority sam-
components, and the operating principles of its mechanisms.      ples. Benefiting from this mechanism, BAMoE outperforms
                                                                 the MoE-based MCMoE in both average Sp.Corr. and aver-
Datasets and Metrics                                             age MSE. iii) BAMoE achieves the best average performance
We evaluate BAMoE on three public AQA benchmarks,                under different AQA scenarios, indicating that BAMoE can
namely Fis-V (Xu et al. 2019), RG (Zeng and Zheng 2024),         adapt to different action types, scoring criteria, and sam-
and FS1000 (Xia et al. 2023). These datasets cover mul-          ple score distributions, while requiring no additional manual
tiple figure skating scoring criteria and multiple rhythmic      annotations.
                                               Sp.Corr. (↑)                                                  MSE (↓)
Methods
                           Ball       Clubs       Hoop      Ribbon            Avg.       Ball      Clubs      Hoop         Ribbon         Avg.
MS-LSTM [TCSVT19]          0.621      0.661          0.670      0.695         0.663      7.52       6.04          6.16      6.39          6.53
Action-Net [MM20]          0.684      0.737          0.733      0.754         0.728      9.55       6.36          5.56      8.15          7.41
GDLT∗ [CVPR22]             0.746      0.802          0.765      0.741         0.765      7.07       5.20          6.30      5.23          5.95
MLP-Mixer [AAAI23]         0.677      0.708          0.778      0.706         0.719      6.75       5.81          5.94      6.87          6.34
CoFInAl∗ [IJCAI24]         0.809      0.806          0.804      0.810         0.807      5.81       5.42          5.81      6.18          5.81
PAMFN∗ [TIP24]             0.757      0.825          0.836      0.846         0.819      6.14       5.25          3.69      6.63          5.43
VATP-Net [TCSVT24]         0.800      0.810          0.780      0.769         0.790        -          -             -         -             -
PHI [TIP25]                0.818      0.803          0.812      0.805         0.810        -          -             -         -             -
ASGTN∗ [TCSVT25]           0.792      0.825          0.784      0.793         0.799      7.07       5.25          6.37      5.49          6.05
MLAVL‡ [CVPR25]              -          -              -          -           0.802        -          -             -         -           5.07
QGVL [TMM25]               0.824      0.812          0.825      0.834         0.824      4.91       4.40          4.68      5.23          4.81
BriMA† [CVPR26]            0.779      0.729          0.835      0.777         0.783      4.54       5.40          4.63      5.65          5.06
MCMoE [AAAI26]             0.806      0.815          0.845      0.890         0.842      5.66       4.22          5.62      3.89          4.85
BAMoE(Ours)                0.817      0.795          0.849      0.901         0.846      5.38       5.19          4.76      3.50          4.71

                                   Table 2: Performance comparison with existing methods on RG.

                                             Sp.Corr. (↑)                                                   MSE (↓)
Methods
                     TES     PCS      SS      TR    PE        CO        IN    Avg.    TES   PCS     SS     TR    PE        CO       IN     Avg.
MSCADC [CVPR19] 0.770       0.700    0.690   0.690    0.710   0.680   0.710   0.708 148.02 15.47   0.51    0.57     0.78   0.55    0.60    23.79
MS-LSTM [TCSVT19] 0.860     0.800    0.770   0.780    0.760   0.790   0.780   0.794 94.55 11.03    0.45    0.49     0.76   0.43    0.47    15.45
M-BERT [ICLR21]    0.790    0.750    0.800   0.810    0.800   0.800   0.760   0.788 131.28 15.28   0.44    0.43     0.67   0.47    0.55    21.30
CoRe [ICCV21]      0.880    0.840    0.810   0.830    0.810   0.830   0.800   0.830 103.50 9.85    0.41    0.37     0.81   0.38    0.41    16.53
TPT [ECCV22]       0.880    0.830    0.820   0.820    0.810   0.820   0.810   0.829 80.00 8.88     0.34    0.37     0.63   0.34    0.39    12.99
GDLT∗ [CVPR22]     0.891    0.841    0.850   0.847    0.829   0.840   0.827   0.848 80.41 10.40    0.34    0.37     0.66   0.38    0.41    13.28
MLP-Mixer [AAAI23] 0.880    0.820    0.800   0.810    0.800   0.810   0.810   0.821 81.24 9.47     0.35    0.35     0.62   0.37    0.39    13.26
SGN [TMM23]        0.890    0.850    0.840   0.850    0.820   0.850   0.830   0.849 79.08 8.40     0.31    0.32     0.61   0.33    0.37    12.77
CoFInAl∗ [IJCAI24] 0.880    0.848    0.857   0.853    0.827   0.853   0.830   0.851 81.75 10.09    0.33    0.36     0.63   0.36    0.40    13.42
PAMFN∗ [TIP24]     0.880    0.875    0.872   0.877    0.857   0.866   0.861   0.870 84.36 7.96     0.29    0.30     0.56   0.33    0.34    13.45
ASGTN∗ [TCSVT25] 0.882      0.837    0.847   0.844    0.825   0.839   0.831   0.845 80.42 10.65    0.34    0.38     0.65   0.37    0.41    13.32
MLAVL‡ [CVPR25] 0.879       0.869      -       -        -       -       -       -    70.05 7.53      -       -        -      -       -       -
QGVL [TMM25]       0.890    0.880    0.870   0.870    0.860   0.870   0.850   0.871 78.55 7.15     0.28    0.30     0.59   0.31    0.33    12.50
BriMA† [CVPR26]    0.883    0.799    0.794   0.793    0.801   0.796   0.790   0.811 82.95 24.48    0.51    0.52     0.66   0.53    0.53    15.74
MCMoE [AAAI26]     0.900    0.872    0.876   0.882    0.872   0.886   0.874   0.881 71.69 7.43     0.26    0.26     0.52   0.26    0.29    11.53
BAMoE(Ours)        0.910    0.888    0.894   0.891    0.889   0.892   0.890   0.894 67.84 6.87     0.25    0.26     0.46   0.26    0.29    10.89

                               Table 3: Performance comparison with existing methods on FS1000.


Ablation Study                                                                frequency sampling of high-priority samples, respectively.
                                                                              Lexpert maintains the basic capability of each expert, while
To verify the contribution of each component, we conduct                      Lalign constrains the difficulty-dependent routing pattern.
ablation experiments on Fis-V, with results shown in Ta-
ble 4. Specifically, w/o BDE removes the BDE and fixes the
                                                                              Visualization Analysis
boundary difficulty dˆi to 0.5; w/o DCR replaces DCR with
a traditional soft router that does not use temperature; w/o                  To further verify the core mechanisms of BAMoE, we con-
MoE bypasses both the experts and router; and w/o BPT                         duct several visualization analyses.
replaces BPT with standard mini-batch sampling. The re-                          Figure 3 first visualizes the changes in effective expert
maining variants remove only the corresponding loss terms.                    count Neff during training for samples with different bound-
   Table 4 shows that all components contribute positively to                 ary difficulty. The blue bottom-3 curve gradually converges
BAMoE. Replacing DCR with a traditional soft router signif-                   to Neff ≈ 1, indicating nearly one-hot routing for these three
icantly degrades performance, showing that DCR’s regula-                      easiest samples. Although all experts participate in the for-
tion of expert participation through boundary difficulty and                  ward pass for these easy samples, exactly one expert has a
temperature is superior to traditional routing. The results                   routing weight close to 1, while the others have weights near
w/o BDE or Lbde indicate that BAMoE depends on reliable                       0, yielding Neff ≈ 1. The gray and red curves show simi-
boundary-difficulty estimation, which is the prerequisite and                 lar patterns, demonstrating that the soft-routing DCR effec-
foundation for the subsequent process. The results w/o MoE                    tively controls the number of contributing experts according
or BPT verifies the value of the MoE structure and high-                      to sample difficulty.
Variant              TES              PCS              Avg.
w/o BDE          0.699/17.74       0.832/7.40      0.774/12.57
w/o DCR          0.732/17.16       0.834/7.91      0.789/12.54
w/o MoE          0.689/18.96       0.847/6.78      0.780/12.87
w/o BPT          0.731/17.01       0.849/7.09      0.798/12.05
w/o Lexpert      0.757/15.72       0.848/7.33      0.807/11.53
w/o Lalign       0.731/17.93       0.861/6.90      0.806/12.42
w/o Lbde         0.731/16.78       0.837/8.05      0.790/12.42
BAMoE            0.794/14.30       0.882/5.63       0.844/9.97

Table 4: Ablation results on Fis-V. Each variant reports          Figure 4: Correlation between predicted and ground-truth
Sp.Corr./MSE.                                                     boundary difficulty on Fis-V. Note that the ground-truth
                                                                  boundary difficulty in the visualization is calculated based
                                                                  on all test set samples, which slightly differs from the batch
                                                                  built one used for supervising BDE.




                                                                  Figure 5: Case study on RG. Compared with low bound-
Figure 3: Effective expert count (Neff ) dynamics on Fis-V.       ary difficulty samples , high boundary difficulty samples lie
The red and blue curves show the average Neff for the three       in denser score regions, have greater ranking difficulty and
test samples with the highest and the three with the lowest       larger Neff . GT denotes the ground-truth quality score, BD
boundary difficulty, respectively, while the shaded regions       denotes the ground-truth boundary difficulty, and Pred. de-
indicate the corresponding ranges. The dashed gray curve          notes the quality score predicted by BAMoE.
shows the average Neff across all test samples.


    Figure 4 then shows the relationship between predicted                               Conclusion
boundary difficulty dˆi and ground-truth boundary difficulty
di , examining whether BDE can identify samples in rank-          This paper proposes Boundary-Aware Mixture of Experts
ing uncertainty boundaries and estimate their difficulty. The     (BAMoE) to explicitly identify and model boundary samples
positive linear trend and the Pearson correlation coefficient     that have higher ranking uncertainty in AQA. BAMoE pre-
indicate that BDE effectively predicts boundary difficulty        dicts boundary difficulty through BDE without requiring ad-
from coarse-grained temporal features.                            ditional manual annotations and uses DCR to convert it into
    Finally, Figure 5 visualizes two samples with low bound-      a softmax temperature, such that samples with high bound-
ary difficulty and two with high boundary difficulty from the     ary difficulty activate more effective experts to capture fine-
RG dataset. The ground-truth boundary difficulty represented      grained quality differences. Meanwhile, BPT increases the
by the density curve on the left shows that hard samples lie in   training frequency of high-priority samples while maintain-
denser score regions, exhibit greater ranking difficulty, and     ing the anti-forgetting of low-priority samples. Experimental
have larger Neff . In contrast, easy samples lie in relatively    results demonstrate that BAMoE achieves performance supe-
sparse regions and have lower Neff . Together, these visualiza-   rior or comparable to that of existing methods across diverse
tions show that BDE can estimate boundary difficulty and that     action types and scoring criteria. Component ablation and vi-
DCR translates this difficulty into dynamic, sample-adaptive      sualization analyses also validate the effectiveness of BDE,
expert allocation. Further analyses of DCR, pairwise ranking      DCR, and BPT, indicating that transforming expert collapse
comparison, hyperparameter sensitivity, and computational         into a boundary-aware capacity allocation can enhance rank-
cost are provided in the supplementary material.                  ing discrimination for hard cases in AQA.
                  Acknowledgments                                Ji, Y.; Ye, L.; Huang, H.; Mao, L.; Zhou, Y.; and Gao, L.
This study is partially supported by the National Natural Sci-   2023. Localization-assisted uncertainty score disentangle-
ence Foundation of China (62276082, 62676113), the Natu-         ment network for action quality assessment. In Proceedings
ral Science Foundation of Jiangsu Province (BK20261749),         of the 31st ACM International Conference on Multimedia,
the Shenzhen Science and Technology Research and Devel-          8590–8597.
opment Fund (KJZD20240903102802003), and the Guang-              Kumar, M. P.; Packer, B.; and Koller, D. 2010. Self-Paced
dong Provincial Key Laboratory of Artificial General Intelli-    Learning for Latent Variable Models. In Advances in Neural
gence and Large Models (2026B1212010005). The study is           Information Processing Systems, volume 23.
also supported by the Analysis and Testing Center at Harbin      Lee, S.; Yu, Y.; Kim, G.; Breuel, T.; Kautz, J.; and Song,
Institute of Technology, Shenzhen.                               Y. 2021. Parameter Efficient Multimodal Transformers for
                                                                 Video Representation Learning. In International Conference
                       References                                on Learning Representations.
Bai, Y.; Zhou, D.; Zhang, S.; Wang, J.; Ding, E.; Guan, Y.;      Lin, T.-Y.; Goyal, P.; Girshick, R.; He, K.; and Dollár, P. 2017.
Long, Y.; and Wang, J. 2022. Action Quality Assessment           Focal Loss for Dense Object Detection. In Proceedings of the
with Temporal Parsing Transformer. In Lecture Notes in           IEEE International Conference on Computer Vision, 2980–
Computer Science, 422–438.                                       2988.
Bao, H.; Wang, W.; Dong, L.; Liu, Q.; Mohammed, O. K.;           Liu, J.; Wang, H.; Zhou, W.; Stawarz, K.; Corcoran, P.; Chen,
Aggarwal, K.; Som, S.; Piao, S.; and Wei, F. 2022.               Y.; and Liu, H. 2025. Adaptive spatiotemporal graph trans-
Vlmo: Unified vision-language pre-training with mixture-         former network for action quality assessment. IEEE Trans-
of-modality-experts. Advances in neural information pro-         actions on Circuits and Systems for Video Technology.
cessing systems, 35: 32897–32912.                                Mustafa, B.; Riquelme, C.; Puigcerver, J.; Jenatton, R.; and
Bengio, Y.; Louradour, J.; Collobert, R.; and Weston, J. 2009.   Houlsby, N. 2022. Multimodal contrastive learning with
Curriculum Learning. In Proceedings of the 26th Annual           limoe: the language-image mixture of experts. Advances in
International Conference on Machine Learning, 41–48.             Neural Information Processing Systems, 35: 9564–9576.
Capecci, M.; Ceravolo, M. G.; Ferracuti, F.; Iarlori, S.; Mon-   Parmar, P.; and Morris, B. T. 2019. What and How Well You
teriu, A.; Romeo, L.; and Verdini, F. 2019. The kimore           Performed? A Multitask Learning Approach to Action Qual-
dataset: Kinematic assessment of movement and clinical           ity Assessment. In Proceedings of the IEEE/CVF Conference
scores for remote monitoring of physical rehabilitation. IEEE    on Computer Vision and Pattern Recognition (CVPR).
Transactions on neural systems and rehabilitation engineer-      Parmar, P.; and Tran Morris, B. 2017. Learning to score
ing, 27(7): 1436–1448.                                           olympic events. In Proceedings of the IEEE conference on
Chen, L. 2025. Visual language transformer framework for         computer vision and pattern recognition workshops, 20–28.
multimodal dance performance evaluation and progression          Pirsiavash, H.; Vondrick, C.; and Torralba, A. B. 2014. As-
monitoring. Scientific Reports, 15(1): 30649.                    sessing the Quality of Actions. In Lecture Notes in Computer
Du, Z.; He, D.; Wang, X.; and Wang, Q. 2023. Learning            Science, 556–571.
semantics-guided representations for scoring figure skating.     Shrivastava, A.; Gupta, A.; and Girshick, R. 2016. Training
IEEE Transactions on Multimedia, 26: 4987–4997.                  Region-Based Object Detectors with Online Hard Example
Gao, Y.; Vedula, S. S.; Reiley, C. E.; et al. 2014. The JHU-     Mining. In Proceedings of the IEEE Conference on Computer
ISI Gesture and Skill Assessment Working Set (JIGSAWS):          Vision and Pattern Recognition, 761–769.
A Surgical Activity Dataset for Human Motion Modeling.           Simpson, E. H. 1949. Measurement of diversity. Nature,
In Modeling and Monitoring of Computer Assisted Interven-        163(4148): 688.
tions (M2CAI) – MICCAI Workshop.                                 Vahidi, A.; Asadollahzadeh, H.; Akhavan Attar, N.; Moullet,
Gedamu, K.; Ji, Y.; Yang, Y.; Shao, J.; and Shen, H. T. 2024.    M.; Ly, K.; Yang, X.; and Lotfollahi, M. 2026. DirMoE:
Visual-semantic alignment temporal parsing for action qual-      Dirichlet-Routed Mixture of Experts. In The Fourteenth
ity assessment. IEEE Transactions on Circuits and Systems        International Conference on Learning Representations.
for Video Technology.                                            Wang, F.; Wang, Q.; and Chen, D. 2025. From Beats to
Hill, M. O. 1973. Diversity and evenness: a unifying notation    Scores: A Multi-Modal Framework for Comprehensive Fig-
and its consequences. Ecology, 54(2): 427–432.                   ure Skating Assessment. 2025 IEEE/CVF Conference on
Huang, Q.; An, Z.; Zhuang, N.; Tao, M.; Zhang, C.; Jin, Y.;      Computer Vision and Pattern Recognition Workshops.
Xu, K.; Chen, L.; Huang, S.; and Feng, Y. 2024. Harder Task      Wu, Q.; Ke, Z.; Zhou, Y.; Sun, X.; and Ji, R. 2024. Routing
Needs More Experts: Dynamic Routing in MoE Models. In            experts: Learning to route dynamic experts in multi-modal
Proc. of ACL 2024 (Volume 1: Long Papers), 12883–12895.          large language models. arXiv preprint arXiv:2407.14093.
Association for Computational Linguistics.                       Xia, J.; Zhuge, M.; Geng, T.; Fan, S.; Wei, Y.; He, Z.; and
Jacobs, R. A.; Jordan, M. I.; Nowlan, S. J.; and Hinton,         Zheng, F. 2023. Skating-mixer: Long-term sport audio-
G. E. 1991. Adaptive mixtures of local experts. Neural           visual modeling with mlps. In Proceedings of the AAAI
computation, 3(1): 79–87.                                        Conference on Artificial Intelligence, volume 37, 2901–2909.
Xu, A.; Zeng, L.-A.; and Zheng, W.-S. 2022. Likert scor-                                 Appendix
ing with grade decoupling for long-term action assessment.       Datasets
In Proceedings of the IEEE/CVF Conference on Computer
Vision and Pattern Recognition, 3232–3241.                       Fis-V. Fis-V (Xu et al. 2019) contains 500 international
                                                                 figure-skating competition videos, each approximately 2
Xu, C.; Fu, Y.; Zhang, B.; Chen, Z.; Jiang, Y.-G.; and Xue, X.   minutes and 50 seconds long after non-performance inter-
2019. Learning to score figure skating sport videos. IEEE        vals are removed. Following the standard split, 400 videos
transactions on circuits and systems for video technology,       are used for training and 100 for testing. Each performance
30(12): 4578–4590.                                               is annotated with a Total Element Score (TES) and a Pro-
Xu, H.; Ke, X.; Wu, H.; Xu, R.; Li, Y.; and Guo, W.              gram Component Score (PCS). TES emphasizes the exe-
2025a. Language-Guided Audio-Visual Learning for Long-           cution quality of technical elements, whereas PCS reflects
Term Sports Assessment. In 2025 IEEE/CVF Conference on           presentation, composition, and musical interpretation.
Computer Vision and Pattern Recognition (CVPR).                     Rhythmic Gymnastics. RG (Zeng et al. 2020) contains
Xu, H.; Wu, H.; Ke, X.; Li, Y.; Xu, R.; and Guo, W. 2025b.       1,000 rhythmic gymnastics performance videos from four
Quality-guided vision-language learning for long-term ac-        apparatus categories: ball, clubs, hoop, and ribbon. Each
tion quality assessment. IEEE Transactions on Multimedia.        category contains 200 training videos and 50 test videos.
Xu, H.; Wu, H.; Ke, X.; Wu, J.; Xu, R.; and Xu, J. 2026.         Each video lasts approximately 1 minute and 35 seconds
MCMoE: Completing Missing Modalities with Mixture of             after retaining the core routine. Compared with figure skat-
Experts for Incomplete Multimodal Action Quality Assess-         ing, RG exhibits rich variation in movement amplitude and
ment. In Proceedings of the AAAI Conference on Artificial        apparatus dynamics.
Intelligence, volume 40, 11241–11249.                               FS1000. FS1000 (Xia et al. 2023) contains 1,247 figure-
Xu, S.; Chen, P.; Liu, Y.; Wang, M.; Wang, S.; Yan, H.;          skating videos, with 1,000 for training and 247 for testing.
and Kwong, S. 2025c. Comprehensive action quality assess-        Each video typically has about 5,000 frames at 25 FPS. It
ment through multi-branch modeling. IEEE Transactions on         provides seven scoring criteria: Total Element Score (TES),
Multimedia.                                                      Program Component Score (PCS), Skating Skills (SS),
Yu, X.; Rao, Y.; Zhao, W.; Lu, J.; and Zhou, J. 2021. Group-     Transitions (TR), Performance (PE), Composition (CO),
aware contrastive regression for action quality assessment.      and Interpretation of Music (IN). These criteria test how
In Proceedings of the IEEE/CVF international conference          well AQA methods generalize across technical and artistic
on computer vision, 7919–7928.                                   scoring standards.
Zeng, L.-A.; Hong, F.-T.; Zheng, W.-S.; Yu, Q.-Z.; Zeng,         Data Preprocessing
W.; Wang, Y.-W.; and Lai, J.-H. 2020. Hybrid dynamic-
static context-aware attention network for action assessment     Label normalization. Score ranges vary across datasets,
in long videos. In Proceedings of the 28th ACM international     complicating regression training. Following previous stud-
conference on multimedia, 2526–2534.                             ies (Zeng et al. 2020; Xu, Zeng, and Zheng 2022; Zeng and
                                                                 Zheng 2024; Zhou et al. 2024; Xu et al. 2026), we use a
Zeng, L.-A.; and Zheng, W.-S. 2024. Multimodal action            scaling factor ξ to normalize all score labels to [0, 1]. This
quality assessment. IEEE Transactions on Image Processing,       normalization also gives the score margin used to define
33: 1600–1613.                                                   boundary difficulty a comparable numerical meaning across
Zhong, S.; Gao, S.; Huang, Z.; Wen, W.; Žitnik, M.; and          datasets and scoring criteria. For a raw score yiraw , the nor-
Zhou, P. 2024. Moextend: Tuning new experts for modality         malized label is yi = yiraw /ξ. In our implementation, ξ = 25
and task extension. In Proc. of ACL 2024 (Volume 4: Student      for all RG apparatus categories and ξ = 45 for both Fis-V
Research Workshop), 494–505.                                     scoring criteria. For FS1000, ξ = 130 and 60 for TES and
Zhou, K.; Li, C.; Pan, Q.; and Wang, L. 2026. Brima:             PCS, respectively, and ξ = 10 for SS/TR/PE/CO/IN. To
Bridged Modality Adaptation for Multi-Modal Continual Ac-        ensure fair comparison with other methods when reporting
tion Quality Assessment. In Proceedings of the IEEE/CVF          MSE, predictions ŷi and labels yi are mapped back to the
Conference on Computer Vision and Pattern Recognition,           original scale by multiplying them by ξ. Spearman correla-
38904–38914.                                                     tion is unaffected by this positive rescaling.
Zhou, K.; Li, J.; Cai, R.; Wang, L.; Zhang, X.; and Liang,
                                                                 Feature extraction. We follow the preprocessing protocol
X. 2024. CoFInAl: Enhancing Action Quality Assessment
                                                                 of prior multimodal AQA methods (Xia et al. 2023; Zeng
with Coarse-to-Fine Instruction Alignment. In International
                                                                 and Zheng 2024; Xu et al. 2026). For Fis-V and RG, each
Joint Conference on Artificial Intelligence (IJCAI).
                                                                 video and its optical flow are divided into non-overlapping
Zhou, K.; Ma, Y.; Shum, H. P.; and Liang, X. 2023. Hi-           32-frame segments, and the audio is partitioned into the cor-
erarchical graph convolutional networks for action quality       responding temporal intervals. Frozen VST, I3D, and AST
assessment. IEEE Transactions on Circuits and Systems for        backbones extract RGB, flow, and audio features of dimen-
Video Technology, 33(12): 7749–7763.                             sions 1024, 1024, and 768, respectively. For FS1000, the
Zhou, K.; Shum, H. P.; Li, F. W.; Zhang, X.; and Liang,          original data are divided into multiple 5-second multimodal
X. 2025. PHI: Bridging Domain Shift in Long-Term Action          segments with a 3-second overlap, and TimeSformer, I3D,
Quality Assessment via Progressive Hierarchical Instruction.     and AST process each multimodal segment to produce fea-
IEEE Transactions on Image Processing.                           tures of dimensions 768, 1024, and 768, respectively.
   To facilitate batch processing, we fix the sequence lengths   Hyperparameter       Value       TES        PCS         Avg.
of Fis-V, FS1000, and RG to 145, 130, and 70, respectively.
Sequences longer than the target length are cropped, whereas                          0.05       0.900       0.878      0.890
shorter sequences are padded with zero vectors at the end.                            0.10       0.910       0.888      0.900
Thus, all three modalities have a fixed temporal length before         δ              0.15       0.899       0.882      0.891
their modality-specific projections.                                                  0.20       0.903       0.874      0.889
                                                                                      0.25       0.900       0.881      0.891
More Implementation Details                                                             4        0.910       0.888      0.900
All modality features are projected to the shared dimension                             6        0.888       0.865      0.877
D = 128 before being processed by Es (·). The shared tem-              K                8        0.894       0.861      0.879
poral encoder Es (·) contains one Transformer Encoder layer                            10        0.897       0.875      0.886
with four attention heads. In the order Fis-V/FS1000/RG,                               12        0.897       0.869      0.884
the feed-forward dimensions of temporal expert Ek (·) are
384/384/128, the batch sizes are 16/16/8, and the thresholds                          0.01       0.905       0.883      0.895
of BPT (γh , γe ) applied to si are (0.75, 0.35), (0.7, 0.2),                         0.05       0.910       0.888      0.900
and (0.75, 0.2), respectively. BPT starts after a warm-up pe-         τmin            0.10       0.901       0.882      0.892
riod of W = 10 epochs. Its sampling weights are refreshed                             0.15       0.900       0.885      0.893
every R = 5 epochs, and the anti-forgetting interval is set                           0.20       0.904       0.885      0.895
to G = 10 epochs. The values of α for Fis-V/FS1000/RG
are 0.6/0.6/0.75, respectively. We use AdamW with cosine                              0.50       0.901       0.880      0.891
learning rate decay to a minimum learning rate of 5 × 10−6                            1.00       0.910       0.888      0.900
for all datasets.                                                     τmax            1.50       0.903       0.874      0.889
                                                                                      2.00       0.901       0.878      0.890
Metrics                                                                               2.50       0.903       0.876      0.890
Consistent with prior AQA work (Zeng and Zheng 2024; Xu                               0.55       0.899       0.883      0.891
et al. 2025b), we use mean squared error (MSE) and Spear-                             0.60       0.910       0.888      0.900
man’s rank correlation (Sp.Corr.) to evaluate model perfor-            α              0.65       0.902       0.877      0.890
mance. MSE reflects absolute prediction accuracy. In con-                             0.70       0.902       0.883      0.893
trast, Sp.Corr. measures consistency between the predicted                            0.75       0.904       0.878      0.892
and ground-truth quality rankings and is the most widely
used and practically valuable metric in AQA.                                            4        0.893       0.863      0.879
   For a set containing N samples, MSE is defined as                                    8        0.897       0.867      0.883
                                                                   Batch size          16        0.910       0.888      0.900
                              N
                      1 ∑︂             2                                               32        0.898       0.877      0.888
                MSE =       (ŷi − yi ) ,                 (1)
                      N i=1                                                            64        0.897       0.872      0.885

where ŷi and yi are the predicted and ground-truth scores of    Table A1: Hyperparameter sensitivity on FS1000. TES, PCS,
the i-th sample, respectively. A lower MSE indicates that the    and Avg. denote the corresponding Sp.Corr. results, and the
predicted scores are closer to the ground-truth scores.          best result in each group is bolded.
   Spearman’s rank correlation is defined as
                                ∑︁N
                               6 i=1 ri2                         Hyperparameter Sensitivity
                    ρ=1−                 ,                (2)
                             N (N 2 − 1)                         We evaluate hyperparameter sensitivity on FS1000. In each
where ri is the rank difference between the ground-truth and     experiment, only the specified hyperparameter is varied
predicted rankings of the i-th sample, and N is the number of    while all others remain at their default values. The re-
samples. A higher ρ indicates that the model more accurately     sults are reported in Table A1. The selected hyperparameter
preserves the relative quality order among samples.              set achieves the highest average correlation in each group.
  For results containing C scoring criteria, average MSE is      Within the search ranges, the average Sp.Corr. varies by at
computed by arithmetic averaging, while average Sp.Corr. is      most 0.011 for δ, 0.008 for τmin , 0.011 for τmax , and 0.010
computed using Fisher’s z transformation:                        for α, demonstrating stable performance and low sensitiv-
                        (︄                   )︄                  ity to these hyperparameters. The number of experts K has
                              C
                           1 ∑︂                                  a relatively larger effect because it directly determines the
             ρ̄ = tanh           arctanh(ρc ) ,           (3)    maximum model capacity. Nevertheless, the best result is
                           C c=1
                                                                 achieved at K = 4, indicating that simply increasing the
where ρc is the Spearman rank correlation for the c-th scoring   maximum model capacity does not necessarily improve per-
criterion or action category. Compared with directly comput-     formance. The key is to adaptively allocate the available ca-
ing the arithmetic mean of Sp.Corr., Fisher’s z transformation   pacity according to sample difficulty. The default batch size
reduces averaging bias in the high-correlation range.            of 16 achieves the highest Sp.Corr. on both TES and PCS.
Detailed Boundary-Prioritized Training                               Warm-up and updates. BPT is disabled during the ini-
To allocate more training resources to hard samples with high        tial W warm-up epochs, allowing the model to first ac-
ranking uncertainty, we propose Boundary-Prioritized Train-          quire basic quality regression and boundary difficulty es-
ing (BPT). BPT jointly considers the boundary difficulty and         timation capabilities. Starting from epoch W , the sampling
regression error to determine the sampling priority of each          weights are refreshed every R epochs. At each refresh, dˆi
training sample, and uses weighted resampling to increase            and ei for all samples are normalized, after which si and πi
the frequency of high-priority samples.                              are recomputed.
Regression error. Let the training set be D = {(xi , yi )}N  i=1 .
                                                                     Anti-forgetting. To prevent low-priority samples from re-
For sample i, the predicted quality score is ŷi and the pre-        maining unselected for a long period, we further introduce
dicted boundary difficulty is dˆi . Its absolute regression error    an anti-forgetting mechanism. Temporarily set πi = 1.0 for
is defined as                                                        any sample not selected for more than G epochs.
                                                                       This mechanism prioritizes the allocation of training re-
                        ei = |ŷi − yi |.                     (4)    sources to hard samples while maintaining the basic coverage
                                                                     range of low-priority samples.
Normalization. We normalize predicted boundary dif-
ficulty and absolute regression error separately using               Computational Cost
min–max normalization:
                                                                     Evaluation setup. We compare BAMoE with strong mul-
                          dˆi − minj dˆj                             timodal methods that have open source implementations
                d˜i =                         ,                      on Fis-V, including MLP-Mixer (Xia et al. 2023), PAMFN
                      maxj dˆj − minj dˆj + ϵ                        (Zeng and Zheng 2024), QGVL (Xu et al. 2025b), BriMA
                                                              (5)
                          ei − minj ej                               (Zhou et al. 2026), and MCMoE (Xu et al. 2026). All
                ẽi =                       .                        models follow the optimal settings in their original pa-
                      maxj ej − minj ej + ϵ
                                                                     pers, and FLOPs denote the computational cost of a
                                                                     single sample forward pass.
where ϵ = 10−8 avoids division by zero.
                                                                     Results. Among all compared multimodal models, BAMoE
Sampling priority. We then define the sampling-priority              has the fewest parameters, using 33.1% fewer than the
score of sample i as                                                 second-smallest model, BriMA. The computational cost of
                                                                     our model is 2.556 G FLOPs, comparable to QGVL, lower
                    si = αd˜i + (1 − α)ẽi ,                  (6)    than PAMFN and MCMoE, and 16.4× lower than MLP-
                                                                     Mixer. Together with the best average Sp.Corr., these results
where α ∈ [0, 1] balances boundary difficulty and regression         show that BAMoE achieves a favorable accuracy–efficiency
error. Boundary difficulty reflects the ranking uncertainty          trade-off without relying on traditional sparse MoE.
of the local quality region in which a sample lies, whereas
regression error reflects the model’s current prediction devi-
ation for that sample. Therefore, si jointly captures the sam-       Method           Modality   #Params     #FLOPs     Sp.Corr.
ple’s ranking difficulty and current learning state. A larger
                                                                     MLP-Mixer          V+A        4.87M      42.02G      0.759
si indicates that the sample should be selected with higher
priority in subsequent training.                                     PAMFN             V+A+F      17.96M      2.67G       0.822
Sampling weights. Using two thresholds γh and γe , we                QGVL               V+T       10.83M      2.50G       0.800
divide samples into high-, medium-, and low-priority groups          BriMA†            V+A+F       4.54M         –        0.761
and assign the corresponding sampling weights:
                                                                     MCMoE             V+A+F       9.39M      2.92G       0.829
                                                                     BAMoE (Ours)      V+A+F       3.04M      2.56G       0.844
                     ⎧
                     ⎨1.0, si ≥ γh ,
                 πi = 0.5, γe ≤ si < γh ,                     (7)
                     ⎩
                       0.2, si < γe .                                Table A2: Computational cost and performance comparison
                                                                     on Fis-V. V, T, A, and F denote the video, text, audio,
   These weights are used as relative sampling probabilities.        and optical-flow modality, respectively. The best results
The weighted sampler draws exactly N sample indices with             are bolded. † denotes that the official BriMA repository pro-
replacement in each epoch. Consequently, high-priority sam-          vides incomplete code, which we completed for evaluation.
ples may be selected multiple times within the same epoch            Because BriMA involves conditional modality completion
and thus receive a higher training frequency. Meanwhile,             and continual-learning mechanisms, its computational cost
the number of samples in each epoch remains equal to the             for a single-sample forward pass is difficult to assess
original training-set size, namely N . BPT therefore does not        accurately. We therefore do not report its FLOPs, and the
increase the training cost, but instead reallocates the fixed        parameter count obtained from our completed implementa-
training budget toward higher-priority samples.                      tion differs from that reported in the original paper.
                                              (a) Fis-V TES                                    (b) Fis-V PCS                                (c) FS1000 TES
                            0.8
Pred. boundary difficulty


                            0.6

                            0.4

                            0.2                               Pearson r=0.49                                  Pearson r=0.65                                Pearson r=0.79
                                                            Spearman ρ=0.41                                 Spearman ρ=0.56                               Spearman ρ=0.73
                            0.0
                               0.0           0.2            0.4                0.6 0.0   0.2         0.4           0.6         0.0      0.2               0.4            0.6

                                              (d) FS1000 PCS                                   (e) FS1000 SS                                (f) FS1000 TR
                            0.8
Pred. boundary difficulty




                            0.6

                            0.4

                            0.2                               Pearson r=0.70                                  Pearson r=0.72                                Pearson r=0.71
                                                            Spearman ρ=0.65                                 Spearman ρ=0.66                               Spearman ρ=0.64
                            0.0
                               0.0     0.2          0.4           0.6              0.0   0.2          0.4           0.6        0.0    0.2           0.4            0.6

                                              (g) FS1000 PE                                    (h) FS1000 CO                                (i) FS1000 IN
                            0.8
Pred. boundary difficulty




                            0.6

                            0.4

                            0.2                               Pearson r=0.67                                  Pearson r=0.73                                Pearson r=0.65
                                                            Spearman ρ=0.62                                 Spearman ρ=0.67                               Spearman ρ=0.56
                            0.0
                               0.0      0.2           0.4               0.6        0.0   0.2          0.4            0.6       0.0   0.2            0.4            0.6
                                       GT boundary difficulty                            GT boundary difficulty                      GT boundary difficulty

                            Figure A1: Boundary-difficulty estimation across nine scoring criteria on Fis-V and FS1000. For each criterion,
                            Spearman’s ρ measures the rank correlation between the predicted boundary difficulty dˆi and the ground-truth dif-
                            ficulty di , while Pearson’s r measures their linear correlation. As in the main-paper visualization, the ground-truth
                            difficulty shown here is computed over the complete test set and therefore differs slightly from the batch-based target
                            used to supervise BDE during training.


More Analysis                                                                                         Expert routing. Figure A2 divides samples into five equal-
We analyze boundary difficulty, expert routing, and pairwise                                          quantile groups according to predicted boundary difficulty,
ranking errors.                                                                                       with Q1 and Q5 denoting the easiest and hardest groups,
                                                                                                      respectively. Across all four scoring criteria, Neff rises
Boundary difficulty. Figure A1 extends the Fis-V analysis                                             steadily while the top-1 expert weight declines as boundary
in the main paper to all nine criteria of Fis-V and FS1000.                                           difficulty increases.
Every criterion exhibits a positive association between pre-
dicted and ground-truth boundary difficulty, with Pearson                                             Effective capacity. Together, these trends show how rout-
correlations ranging from 0.49 to 0.79 and Spearman corre-                                            ing changes as boundary difficulty increases. The routing
lations ranging from 0.41 to 0.73.                                                                    weight spreads across more experts, allowing more of them
                                                                                                      to contribute to the fused representation.
Scoring criteria. Although the correlation strength varies
across criteria, the consistent rank association covers both                                          Correlation with difficulty. On Fis-V, the Spearman cor-
technical scores (e.g., TES) and artistic or presentation-                                            relations between predicted difficulty and Neff are 0.978
oriented scores (e.g., PCS, CO, and IN). This result indi-                                            for TES and 0.989 for PCS. On FS1000, the correspond-
cates that, under diverse scoring semantics, BDE can ef-                                              ing correlations are 0.994 and 0.996. DCR therefore maps
fectively perceive ranking-uncertainty boundaries and esti-                                           the continuous BDE output to a continuous change in ef-
mate boundary difficulty, providing the foundation for the                                            fective capacity, assigning broader expert collaboration to
subsequent modules.                                                                                   harder samples without changing the total expert pool.
                                                                                        TES                     PCS

                                                      (a) Fis-V Neff                                                                 (b) Fis-V Top-1 Weight
                                                                                                             1.00




                                                                                              Top-1 weight
                           3
                                                                                                             0.75
        Neff




                           2                                                                                 0.50
                                                                          TES ρ=0.978
                                                                          PCS ρ=0.989                        0.25
                           1

                                                     (c) FS1000 Neff                                                             (d) FS1000 Top-1 Weight
                       3.0                                                                                   1.00




                                                                                              Top-1 weight
                       2.5
                                                                                                             0.75
Neff




                       2.0
                                                                                                             0.50
                       1.5                                                TES ρ=0.994
                                                                          PCS ρ=0.996
                       1.0                                                                                   0.25
                                Q1             Q2             Q3         Q4         Q5                               Q1          Q2             Q3             Q4     Q5
                               Easy                                                Hard                             Easy                                             Hard
                                                Pred. difficulty quantile                                                            Pred. difficulty quantile

Figure A2: Effective expert routing behavior on Fis-V                                              Expert allocation. The bottom row of Figure A2 shows how
and FS1000. The top and bottom rows report Fis-V and                                               the router handles the easiest FS1000 samples. The first quin-
FS1000, respectively. Along the horizontal axis, Q1 (easy)                                         tile (Q1) comprises the 20% of samples with the lowest
to Q5 (hard) denote boundary-difficulty levels from low to                                         predicted boundary difficulty. For the Total Element Score
high. The left column shows the change in effective expert                                         (TES), the red curves in panels (c) and (d) show that both the
count Neff , and the right column shows the change in top-1                                        effective expert count and the top-1 routing weight are close
routing weight. Red and blue curves denote TES and PCS,                                            to 1 in this group. A single expert thus receives nearly all
shaded regions indicate 95% confidence intervals, and ρ is the                                     the routing weight for these samples. The remaining experts
Spearman correlation between predicted difficulty and Neff .                                       contribute negligibly to the fused representation.


                                                    BAMoE (reference)                   w/o DCR                            w/o BDE               PAMFN

                                                      (a) Fis-V TES                                                                    (b) Fis-V PCS
Excess ranking error




                       6

                       4

                       2

                       0

                                      <0.10           0.10-            0.20-        >=0.40                           <0.10             0.10-           0.20-        >=0.40
                                                      0.20             0.40                                                            0.20            0.40
                                              Normalized score gap |yi − yj |                                                Normalized score gap |yi − yj |

Figure A3: Pairwise ranking error comparison on Fis-V. The                                         Ranking errors. Figure A3 compares excess ranking errors
vertical axis is each comparison method’s ranking error mi-                                        across score gaps. Compared with w/o DCR, w/o BDE, and
nus that of BAMoE in percentage points (pp). Positive values                                       PAMFN (Zeng and Zheng 2024), BAMoE shows clear ad-
indicate higher error than BAMoE, and the red zero line rep-                                       vantages for pairs with small score gaps, while the differ-
resents BAMoE. The horizontal axis groups pairs by their                                           ences become negligible as the score gap increases. Pairs
normalized score gap |yi − yj |. The shaded interval high-                                         with large score gaps are relatively easy to distinguish, leav-
lights pairs with |yi − yj | < δ, where δ = 0.10. Under our                                        ing little room for further improvement in ranking accuracy.
definition of boundary difficulty, these small score gaps cor-                                     These results support our focus on improving the ranking of
respond to the greatest ranking uncertainty.                                                       boundary samples.
