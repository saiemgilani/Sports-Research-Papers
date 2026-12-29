<!-- source: library/preprints/arXiv/2026/2026 - SportsGrounder Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning - Li et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.07932 -->
<!-- authors: Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, Gaoang Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning

                                               SportsGrounder: Proposal-Aided Interleaved Grounding for
                                                           Dense Sports Video Reasoning
                                                                   Yizhi Li                                            Jiawei Jiang                                Guanhong Wang
                                                         Zhejiang University                                  Beijing Jiaotong University                        Zhejiang University
                                                          Hangzhou, China                                           Beijing, China                                Hangzhou, China
                                                       yizhi.24@intl.zju.edu.cn                               byjiaweijiang@gmail.com                         guanhongwang@zju.edu.cn

                                                                                          Yingcai Wu                                       Gaoang Wang∗
                                                                                      Zhejiang University                                Zhejiang University
                                                                                       Hangzhou, China                                    Hangzhou, China
arXiv:2608.07932v2 [cs.CV] 20 Aug 2026




                                                                                       ycwu@zju.edu.cn                               gaoangwang@intl.zju.edu.cn

                                         Abstract                                                                                Keywords
                                         Sports video analysis is crucial for athletic analytics and broadcast-                  Video Question Answering, Dense Sports Video Reasoning, Visual
                                         ing enhancement. Dense sports video reasoning, however, demands                         Grounding, Multimodal Learning
                                         a fine-grained understanding of numerous small-scale, highly in-                        ACM Reference Format:
                                         teractive, and visually homogeneous entities (e.g., players sharing                     Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang. 2026.
                                         identical uniforms, the ball) across long temporal contexts. Current                    SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports
                                         Large Multimodal Models (LMMs) inherently struggle with such                            Video Reasoning. In Proceedings of the 34th ACM International Conference
                                         dense visual complexities. Due to the lack of fine-grained visual                       on Multimedia (MM ’26), November 10–14, 2026, Rio de Janeiro, Brazil. ACM,
                                         details, these models often over-rely on textual priors to guess an-                    New York, NY, USA, 10 pages. https://doi.org/10.1145/3767308.3836263
                                         swers, especially when distinguishing visually similar actions and
                                         players. To address this, we propose SportsGrounder, a framework                        1    Introduction
                                         that leverages an open-vocabulary visual expert to aid interleaved                      Sports video understanding is of great significance for athletic ana-
                                         grounding specifically for dense sports video reasoning. To achieve                     lytics, tactical coaching, and broadcasting enhancement, driving a
                                         precise spatial localization, we extract domain-guided object pro-                      major paradigm shift from coarse-grained event classification to
                                         posals and introduce an Interleaved Grounding Fusion (IGF) mech-                        highly granular, deductive video reasoning [2, 7, 45, 48]. In pro-
                                         anism. The IGF frame-by-frame integrates explicit bounding box                          fessional sports broadcasts, dense video reasoning requires a fine-
                                         coordinates and implicit visual semantics with global grid features.                    grained understanding of numerous small-scale, visually similar
                                         This design preserves strict temporal alignment and prevents se-                        entities (e.g., players of the same team, referees, the ball) and their
                                         quence length explosion. Furthermore, we design an Action-Aware                         rapid, complex interactions over extended temporal horizons. While
                                         Supervision (AAS) module that directly regularizes the model’s hid-                     the recent advancement of Large Multimodal Models (LMMs) has
                                         den states, forcing the network to learn accurate motion represen-                      significantly improved general Video Question Answering (VQA)
                                         tations rather than relying on language bias. Optimized with Mixed                      [6, 24, 54], directly applying existing LMMs to dense sports scenar-
                                         Preference Optimization (MPO) to better distinguish deceptive dis-                      ios reveals critical limitations, as evidenced by their sub-optimal
                                         tractors, our extensive experiments on newly curated dense sports                       performance on emerging multi-agent and rule-grounded bench-
                                         VQA datasets (derived from SoccerNet and FineSports) demonstrate                        marks [16, 22, 32, 46].
                                         that SportsGrounder significantly improves fine-grained reasoning                          Recently, Large Multimodal Models (LMMs) have demonstrated
                                         and achieves state-of-the-art accuracy.                                                 remarkable capabilities in general video understanding and open-
                                                                                                                                 ended visual question answering. By leveraging powerful Large
                                         CCS Concepts                                                                            Language Models (LLMs) alongside robust visual encoders, these
                                         • Computing methodologies → Activity recognition and un-                                architectures can seamlessly process interleaved vision-language
                                         derstanding; Knowledge representation and reasoning.                                    inputs, enabling impressive zero-shot reasoning and rich semantic
                                                                                                                                 comprehension across diverse domains.
                                                                                                                                    However, several challenges remain when applying these general-
                                         ∗ Corresponding author.                                                                 purpose LMMs to dense, highly dynamic scenarios such as profes-
                                                                                                                                 sional sports broadcasts. (1) Severe loss of fine-grained spatial details.
                                                                                                                                 Most contemporary LMMs rely on standard Vision Transformers
                                                                                                                                 (ViTs) to extract holistic grid features. The inherent patch-based
                                                                                                                                 processing and global pooling operations easily discard the sub-
                                         This work is licensed under a Creative Commons Attribution 4.0 International License.   tle movements and complex spatial geometries of small, distant,
                                         MM ’26, Rio de Janeiro, Brazil                                                          and visually homogeneous entities (e.g., players sharing identical
                                         © 2026 Copyright held by the owner/author(s).
                                         ACM ISBN 979-8-4007-2213-4/2026/11                                                      uniforms), which are crucial for accurate sports reasoning [4, 11].
                                         https://doi.org/10.1145/3767308.3836263                                                 Achieving pixel-level spatio-temporal alignment is paramount, yet

MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                  Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang


                                                                           By optimizing over sets of preferred and dispreferred responses,
                                                                           MPO refines the decision boundary to successfully distinguish the
                                                                           hard-negative options commonly found in sports VQA, overcoming
                                                                           the inherent limitations of standard pairwise preference learning
                                                                           [9, 13, 35, 41, 56].
                                                                              In summary, our main contributions are as follows:
Figure 1: Core challenges in fine-grained dense sports broad-                    • We introduce SportsGrounder, the first proposal-aided rea-
cast video grounding. (Left) Crowded Entities: Multiple play-                      soning framework specifically designed for dense sports
ers with similar appearances in close proximity; (Middle)                          VQA, which successfully mitigates the over-reliance on lan-
Small Objects: Crucial entities like the ball occupy very few                      guage priors by integrating an open-vocabulary visual ex-
pixels in broadcast views; (Right) Action Ambiguity: Visu-                         pert.
ally similar initial states (e.g., a kicking motion) can lead to                 • We propose the Interleaved Grounding Fusion (IGF) mech-
distinct fine-grained actions like passing or dribbling.                           anism, which frame-by-frame combines explicit spatial an-
                                                                                   chors with global contexts, maintaining temporal alignment
                                                                                   while keeping the sequence length highly efficient.
existing architectures struggle to perceive micro-level motion dy-               • We design an Action-Aware Supervision (AAS) module and
namics without dedicated structural interventions [18, 25, 39, 52].                utilize the MPO strategy to explicitly regularize the represen-
(2) Systemic over-reliance on language priors. Because the extracted               tation space, driving the model to focus on accurate motion
micro-level visual evidence is often blurry, occluded, or ambigu-                  dynamics against deceptive distractors.
ous, models tend to ignore the visual input and guess the answers                • Extensive experiments on our newly curated dense sports
based on dataset biases or textual cues [23, 29]. This modality bias               VQA datasets (based on SoccerNet and FineSports) demon-
is deeply problematic in the sports domain where actions share                     strate that SportsGrounder achieves state-of-the-art perfor-
similar macro-level semantics; an LMM might hallucinate a “shot”                   mance and significantly improves fine-grained reasoning
instead of a “pass” simply due to linguistic likelihood, failing rudi-             capabilities.
mentary counterfactual stress tests and exposing a brittle temporal
comprehension [12, 19, 36, 51]. (3) Inefficient and destructive integra-
tion of visual grounding. To provide precise localization and resolve
                                                                           2 Related Work
this representation bottleneck, some methods introduce external            2.1 Large Multimodal Models for Dense Video
object detectors [8, 33, 47]. Yet, naively appending hundreds of               Reasoning
object tokens or textual bounding boxes at the end of the global
                                                                           Recent Large Multimodal Models (LMMs) have made significant
visual sequence destroys the inherent temporal structure of the
                                                                           strides in general video understanding [5, 6, 17, 42, 58], yet dense
video [40, 43]. Moreover, this concatenation quadratically increases
                                                                           scenes with visually similar, small-scale entities expose a persis-
the sequence length, leading to an unacceptable self-attention com-
                                                                           tent failure mode: without reliable visual evidence, models tend to
putational overhead that cripples inference speeds in long-context
                                                                           bypass genuine visual reasoning and instead exploit statistical lan-
scenarios [26, 49, 57].
                                                                           guage priors to guess answers [34]. The Video-MME benchmark [6]
    To directly address these challenges, we propose SportsGrounder,
                                                                           systematically characterizes this gap between coarse-grained and
to the best of our knowledge, the first framework that leverages
                                                                           fine-grained performance. SlowFocus [27] partially addresses it
proposal-aided interleaved grounding for dense sports video rea-
                                                                           by identifying query-relevant segments and performing dense lo-
soning. Recognizing the inefficiency of using all object proposals in
                                                                           cal sampling, while LLaVA-ST [15] introduces Language-Aligned
a crowded broadcast frame, we utilize an open-vocabulary visual ex-
                                                                           Positional Embedding and a Spatial-Temporal Packer for joint spa-
pert (OV-DINO [38]) combined with a domain-specific vocabulary
                                                                           tial and temporal localization. MotionBench [11] further reveals
to select only the top-𝐾 most relevant entities. To fuse these object-
                                                                           that state-of-the-art VLMs fall below 60% accuracy on fine-grained
level details without destroying the temporal sequence, we propose
                                                                           motion perception tasks, motivating Through-Encoder fusion for
the Interleaved Grounding Fusion (IGF) mechanism. Instead of
                                                                           motion-level understanding. Grounded-VideoLLM [39] sharpens
globally concatenating tokens, IGF integrates explicit bounding
                                                                           moment localization by introducing discrete temporal tokens and a
box coordinates and implicit semantic features with the global grid
                                                                           dedicated temporal stream. Despite these advances, none of these
features frame by frame, akin to recent advancements in grounded
                                                                           works target the specific failure mode of dense sports video, where
chain-of-thought processing [20]. This simple yet effective design
                                                                           the language bias problem is especially acute due to the high visual
preserves temporal alignment and successfully avoids sequence
                                                                           similarity between action categories and players. This limitation
length explosion. To ensure the model focuses on actual visual
                                                                           directly motivates our Action-Aware Supervision and object-centric
movements rather than exploiting language bias, we introduce
                                                                           branch.
an Action-Aware Supervision (AAS) module. Drawing inspiration
from recent verifiable action regularizers [31, 50], AAS provides ex-
plicit supervision on the terminal hidden states of the LMM during
                                                                           2.2     Open-Vocabulary Detection and Grounding
action-related queries, forcing the visual projectors to learn accu-               for Video LMMs
rate, bias-resistant motion representations. Finally, the entire model     Integrating explicit spatial grounding into LMMs requires both a
is trained with a Mixed Preference Optimization (MPO) strategy.            capable open-vocabulary detector and an efficient fusion strategy.

SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning                            MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil


OV-DINO introduces language-aware selective fusion for accu-                            the dynamic scene, we propose a proposal-aided representation
rate zero-shot detection [38], while Video-GroundingDINO gener-                         strategy that disentangles the holistic background context from the
ates continuous spatio-temporal tubes for open-vocabulary video                         fine-grained foreground entities.
grounding [44]. At finer granularities, RGA3 accepts arbitrary
                                                                                           Global Grid Context. For the global branch, we utilize a pre-
visual prompts via Spatial-Temporal Overlay Modules [37], and
                                                                                        trained Vision Transformer Φvit [42] to extract the dense grid fea-
VideoGLaMM achieves pixel-level grounded video conversations [25].
                                                                                        tures. By removing the global pooling layer, we preserve the dense
For action-centric understanding, ActionVOS segments state-changing
                                                                                        grid representations. For the 𝑡-th frame 𝐼𝑡 , the global feature map
objects using action-guided focal loss [28], and Kwon et al. refine
                                                                                        is obtained as:
this via question-conditioned keyframe selection [14]. Beyond Bare
Queries constructs on-the-fly 3D scene graphs for multi-hop deduc-                                           Z𝑡vit = Φvit (𝐼𝑡 ) ∈ R𝑁 ×𝑑vit                (1)
tive reasoning [21]. On the preference optimization side, DPO [30]                      where 𝑁 is the number of patch tokens and 𝑑 vit is the hidden dimen-
establishes the foundational framework for aligning model outputs                       sion of the ViT. This branch ensures the model retains a holistic
with relative preference signals, and the MPO framework [41] ex-                        understanding of the field layout, crowd context, and overall scene
tends this to multimodal reasoning by jointly optimizing preference,                    structure.
quality, and generative objectives. Our framework draws on these
two lines of work, combining an OV-DINO-based grounding mod-                               Language-Aware Object Grounding. To explicitly capture fine-
ule with MPO training to calibrate the model’s decision boundary                        grained entities, we introduce an object-centric branch powered by
against hard-negative distractors common in sports VQA.                                 OV-DINO [38], a state-of-the-art open-vocabulary detector equipped
                                                                                        with a Language-Aware Selective Fusion (LASF) module. In its na-
                                                                                        tive configuration, the model decodes a dense set of selective fusion
2.3     Sports Video Analytics
                                                                                        queries Qsf ∈ R𝑀 ×𝑑dino , where 𝑀 = 900 and 𝑑 dino is the hidden
Sports video analytics provides a demanding evaluation setting for                      dimension. However, directly interleaving 𝑀 queries per frame
multi-agent tracking and rule-based logical deduction. The Soccer-                      would computationally overwhelm the LMM’s context window.
Net benchmark suite [3] has driven progress in complex tasks such                          To distill critical visual semantics, we propose a Domain-Guided
as game state reconstruction [7], and X-VARS introduces explain-                        Top-𝐾 Selection mechanism. We define a sport-specific semantic
ability into sports officiating by aligning natural language rules                      vocabulary Vsports and map it into text embeddings E𝑡 ∈ R𝐶 ×𝑑dino ,
with multi-view visual evidence [10]. Foundation models like Soc-                       where 𝐶 is the number of target categories. Following the alignment
cerMaster [48] have emerged to unify diverse soccer understanding                       mechanics of OV-DINO, we compute the cross-modality similarity
tasks, while SoccerBench assesses knowledge-driven multi-agent                          score matrix S:
reasoning across comprehensive soccer scenarios [31]. SportR fur-
                                                                                                                S = F𝑐 (Qsf ) ⊗ E𝑡⊤ ∈ R𝑀 ×𝐶                (2)
ther mandates explicit visual grounding by requiring models to
output precise bounding boxes for rule infractions [45]. For fine-                      where F𝑐 is the linear projection for class embeddings, and ⊗ de-
grained perception, FineSports provides hierarchical, multi-person                      notes standard matrix multiplication. By evaluating the maximum
annotations to evaluate models on high-speed, obstructed interac-                       confidence scores across the Vsports categories in S, we filter the 𝑀
tions [47]. However, existing benchmarks either lack systematic                         proposals and strictly retain only the top-𝐾 queries (𝐾 ≪ 𝑀) that
evaluation of language bias or do not assess fine-grained action                        exhibit the highest alignment with our core sports elements. The fil-
disambiguation under dense entity conditions. In this work, we                          tered semantic object features for frame 𝐼𝑡 are concisely represented
primarily evaluate on SoccerNet and conduct generalization exper-                       as Z𝑡sem ∈ R𝐾 ×𝑑dino .
iments on FineSports to validate the robustness of our framework.                          Simultaneously, recognizing that dense sports reasoning neces-
                                                                                        sitates rigorous geometric precision, we extract the explicit nor-
3     Methodology                                                                       malized bounding box coordinates b𝑡 ∈ R𝐾 ×4 associated with these
                                                                                        selected queries. This dual extraction yields a hybrid representation
To address the inherent challenge of fine-grained spatio-temporal
                                                                                        for each entity, comprising both implicit high-dimensional vectors
reasoning in dense sports scenarios, we introduce SportsGrounder,
                                                                                        and explicit spatial anchors.
a Large Multimodal Model (LMM). As illustrated in Figure 2, our ar-
chitecture seamlessly integrates an open-vocabulary visual expert
with a powerful LMM backbone to achieve precise visual grounding
                                                                                        3.2    Interleaved Grounding Fusion (IGF)
without overwhelming the sequence length. The overall framework                         To map the disparate visual representations into the unified latent
consists of three core components: (1) Proposal-Aided Representa-                       space of the large language model (𝑑 llm ), we employ two distinct
tion; (2) Interleaved Grounding Fusion (IGF); and (3) Action-Aware                      MLP projectors, Pvit and Pdino . The global grid context is projected
Supervision (AAS). To ensure optimal adaptation and prevent cata-                       as:
strophic forgetting, SportsGrounder is trained via a progressive cur-                                       Z̃𝑡vit = Pvit (Z𝑡vit ) ∈ R𝑁 ×𝑑llm              (3)
riculum comprising representation alignment, parameter-efficient                           For the object-centric branch, we construct a Hybrid Entity Token
fine-tuning (PEFT), and Mixed Preference Optimization (MPO).                            sequence. Specifically, for the 𝑘-th selected entity in frame 𝐼𝑡 , we
                                                                                        first tokenize its explicit bounding box b𝑡,𝑘 = [𝑥 1, 𝑦1, 𝑥 2, 𝑦2 ] and
3.1     Proposal-Aided Representation                                                   map it through the LLM’s text embedding layer Φemb to obtain a
                                                                                        discrete textual embedding E𝑡,𝑘box ∈ R𝐿box ×𝑑 llm , where 𝐿
Given a video instance V, we uniformly sample 𝑇 frames, denoted                                                                                     box denotes
as {𝐼 1, 𝐼 2, . . . , 𝐼𝑇 }. To capture a comprehensive understanding of                 the average token length of the coordinate string.

MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                        Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang




Figure 2: The overall architecture of SportsGrounder. Given a dense sports video and a text prompt, the framework first
employs a proposal-aided representation strategy. A Vision Transformer captures the global grid context, while a pre-trained
open-vocabulary detector (OV-DINO) leverages a text encoder to explicitly select and ground key domain-specific entities. These
global and local representations are then chronologically combined frame-by-frame via the Interleaved Grounding Fusion
(IGF) mechanism to preserve strict temporal correspondence. The fused visual tokens and text instructions are processed by
the InternVL3.5 backbone. From the final hidden state, the model generates the final VQA response and simultaneously routes
features to an auxiliary Action-Aware Supervision (AAS) head for dynamic motion regularization.


  Subsequently, we project its corresponding semantic visual em-                  compact hybrid representation, the resultant sequence length is sig-
           sem (a 1×𝑑                  sem
bedding Z𝑡,𝑘          dino slice from Z𝑡 ) via Pdino , yielding a spatial-        nificantly constrained. This interleaved topology effectively circum-
aware semantic vector Pdino (Z𝑡,𝑘 ) ∈ R1×𝑑llm . By concatenating the
                                   sem                                            vents the quadratic explosion of the self-attention matrix associated
explicit coordinate tokens with the implicit visual vector, the joint             with naive fusion O ((𝑇 (𝑁 + 𝐾 · 𝐿box )) 2 ), ensuring that the LMM
object representation for all 𝐾 entities in frame 𝐼𝑡 is formulated as:            simultaneously accesses the macro-environment and geometrically-
                                                                                  anchored micro-entities at each timestamp with profound compu-
                      𝐾 
                                                                                  tational efficiency.
                      Ê                         
            obj
          Z̃𝑡     =          box
                            E𝑡,𝑘           sem
                                 ⊕ Pdino (Z𝑡,𝑘 ) ∈ R𝐾 (𝐿box +1) ×𝑑llm      (4)
                      𝑘=1

where ⊕ denotes concatenation along the token sequence dimen-                     3.3    Action-Aware Supervision (AAS) Mechanism
           É𝐾
sion, and      𝑘=1 indicates the sequential concatenation of these
                                                                                  Optimizing the LMM solely via standard auto-regressive text gen-
hybrid representations across all 𝐾 selected objects.                             eration loss often leads the model to over-rely on language priors,
   Traditional methods tend to append all tokens at the end of the                neglecting the complex motion dynamics present in dense sports
sequence, but this disrupts temporal correspondence and weakens                   videos. To enforce rigorous spatio-temporal reasoning and ensure
local cross-attention. To fix this, we propose Interleaved Grounding              the model grounds its predictions in actual visual evidence, we
Fusion (IGF), which chronologically interleaves global contexts and               introduce an auxiliary Action-Aware Supervision (AAS) branch.
hybrid object tokens on a frame-by-frame basis:                                      Let Htext be the token embeddings of the prompt instruction
          h
                    obj                  obj
                                             i                                    (containing Q and C). The complete input sequence to the LMM is
   Hvis = Z̃vit                   vit
             1 ⊕ Z̃1 ⊕ · · · ⊕ Z̃𝑇 ⊕ Z̃𝑇       ∈ R𝑇 (𝑁 +𝐾 (𝐿box +1) ) ×𝑑llm       H𝑖𝑛 = [Hvis ⊕ Htext ]. After the causal forward pass, we obtain the
                                                                            (5)   sequence of hidden states E ∈ R𝐿×𝑑llm .
   By drastically distilling the redundant object queries via the                    We extract the final hidden state hEOS corresponding to the
vocabulary-guided selection (𝐾 ≪ 900) and mapping them into a                     end-of-sequence token. Given that standard attention mechanisms

SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning                             MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil


propagate prior context forward, hEOS encapsulates the global se-                       log-likelihood of the ground-truth text tokens Y = {𝑦1, 𝑦2, . . . , 𝑦𝐿 }:
mantic aggregation of the entire video-text input. We map this state                                                 𝐿
                                                                                                                    ∑︁
to the action semantic space to predict the discrete action category                               min Lalign = −          log 𝑃 (𝑦 𝑗 | Hvis (𝜃 dino ), 𝑦 < 𝑗 )    (8)
𝑦ˆact :                                                                                            𝜃 dino
                                                                                                                     𝑗=1

                  (𝑖 )                 (𝑖 )                                             where Hvis (𝜃 dino ) explicitly denotes that the interleaved visual se-
                𝑝 act  = Softmax(Wact hEOS  + bact ) ∈ R𝐶                  (6)
                                                                                        quence is dynamically updated solely through the gradients back-
                                                                                        propagated to Pdino . This strict partial optimization ensures that
where 𝑖 denotes the sample index within a batch, Wact ∈ R𝐶 ×𝑑llm
                                                                                        the nascent object queries seamlessly align towards the established
is the action projection head, and 𝐶 is the number of predefined
                                                                                        manifold of the LLM without perturbing the robust grid represen-
action classes.
                                                                                        tations.
   While causal attention mechanisms can naturally heavily weigh
the adjacent textual inputs at the terminal tokens, the explicit back-                      Stage 2: Parameter-Efficient Supervised Fine-Tuning (PEFT). Fol-
propagation of Lact directly through hEOS mitigates this tendency.                      lowing the initial alignment, performing full-parameter fine-tuning
This direct gradient flow compels the terminal state to actively ag-                    on the massive LMM backbone is computationally prohibitive and
gregate vital spatio-temporal dynamics from the preceding visual                        prone to catastrophic forgetting. Therefore, we freeze the dense
sequence Hvis , preventing the model from relying solely on the                         pre-trained weights of the LMM (Φllm ) and employ Low-Rank Adap-
textual context.                                                                        tation (LoRA). Specifically, for the pre-trained weight matrices W0 ,
                                                                                        we inject trainable low-rank decomposition matrices such that the
     Task-Conditional Dynamic Masking. Dense sports VQA datasets                        forward pass becomes W = W0 + BA, where B and A contain the
inherently comprise a heterogeneous mixture of tasks, encompass-                        LoRA parameters 𝜃 LoRA .
ing not only action recognition but also spatial reasoning and object                       Concurrently, both the global and object visual projectors (Pvit
localization. Enforcing action supervision on non-action queries                        and Pdino ) are fully unfrozen to undergo end-to-end task-specific
would inevitably lead to negative transfer and distort spatial feature                  optimization. Thus, the active learnable parameter set is strictly
representations. To circumvent this, we propose a task-conditional                      confined to ΘSFT = {𝜃 LoRA, 𝜃 Pvit , 𝜃 Pdino }. Given the interleaved mul-
dynamic masking mechanism. We define an indicator function                              timodal context prefix X = [Hvis ⊕ Htext ] and the target answer
 (𝑖 )
Iact  ∈ {0, 1} derived a priori from the dataset’s meta-annotations,                    sequence Yans = {𝑦1, . . . , 𝑦𝐿ans }, the auto-regressive generation loss
          (𝑖 )                                                                          is formulated as:
where Iact     = 1 if the ground-truth task category of the 𝑖-th query
pertains to action semantics, and 0 otherwise. The masked AAS                                                         𝐿
                                                                                                                      ∑︁ans

loss over a mini-batch of size 𝐵 is formulated as:                                                       Lvqa = −           log 𝑃ΘSFT (𝑦𝑡 | X, 𝑦 <𝑡 )          (9)
                                                                                                                    𝑡 =1

                            1
                                     𝐵
                                    ∑︁
                                         (𝑖 )
                                               𝐶
                                              ∑︁
                                                   (𝑖 )        (𝑖 )
                                                                                        The joint objective seamlessly integrates our proposed masked AAS
          Lact = − Í        (𝑖 )
                                        Iact      𝑦act,𝑐 log(𝑝 act,𝑐 )     (7)          mechanism to regularize the motion representation:
                       𝐵
                       𝑖=1 Iact + 𝜖 𝑖=1       𝑐=1
                                                                                                                 LSFT = Lvqa + 𝜆Lact                              (10)
       (𝑖 )
where 𝑦act  is the ground-truth action label for the 𝑖-th sample, and                      Stage 3: Mixed Preference Optimization (MPO). To rigidly cali-
𝜖 is a small smoothing constant to prevent zero-division. To ensure                     brate the decision boundary against visually deceptive distractors
numerical stability and consistent gradient flow during training,                       in sports scenarios, we leverage the Mixed Preference Optimiza-
we implement a balanced task-sampling strategy during mini-batch                        tion (MPO) framework natively introduced by our base model,
construction, ensuring that each batch contains a minimum pro-                          InternVL3.5 [42]. Rather than formulating a novel alignment para-
                                        Í (𝑖 )
portion of action-related queries where Iact   > 0.                                     digm, we adopt this established protocol to ensure that the LMM
   By employing this sparse supervisory signal, the LMM acts as                         comprehensively learns the relative preference, absolute response
a task-aware router: it activates the fine-grained action classifi-                     quality, and fundamental generative structure simultaneously.
cation head exclusively when motion dynamics are interrogated,                             For a given context X, we construct preference pairs comprising
while preserving unbiased spatio-temporal representations for pure                      the ground-truth reasoning process 𝑦𝑐 ∈ Y𝑝 (positive set) and
localization tasks.                                                                     a hard-negative response 𝑦𝑟 ∈ Y𝑛 (negative set). Following the
                                                                                        official InternVL3.5 specification, the total optimization objective is
3.4     Three-Stage Training Curriculum                                                 a weighted combination:
To ensure stable convergence and optimal feature alignment, the                                               LMPO = L𝑝 + 𝛼 L𝑞 + 𝛽L𝑔                              (11)
framework is optimized via a progressive three-stage curriculum.                        Specifically, L𝑝 acts as the preference loss (e.g., DPO) which strictly
                                                                                        updates the active LoRA parameters 𝜃 𝐿𝑜𝑅𝐴 to optimize the relative
   Stage 1: Asymmetric Representation Alignment. To prevent cata-                       margin:
strophic forgetting of the pre-trained generalized visual capabilities,
                                                                                                                         (𝑦𝑐 | X)               (𝑦𝑟 | X)
                                                                                                                                                        
                                                                                                                𝜋𝜃                       𝜋𝜃
we adopt an asymmetric freezing strategy. We freeze the visual en-                        L𝑝 = − log 𝜎 𝜏 log LoRA                 − 𝜏 log LoRA             (12)
coders (Φvit , Φdino ), the large language model, and the pre-trained                                             𝜋 ref (𝑦𝑐 | X)          𝜋ref (𝑦𝑟 | X)
global connector Pvit . We exclusively optimize the parameters of                       where 𝜋ref is the frozen reference model initialized directly from
the newly initialized object projector, denoted as 𝜃 dino , using image-                the Stage 2 checkpoint. Concurrently, L𝑞 explicitly evaluates the
text pairs. The objective is to minimize the auto-regressive negative                   absolute quality of the response, and L𝑔 enforces auto-regressive

MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang


                                                                          multiple-choice QA pairs designed to holistically probe dense sports
                                                                          reasoning. Rather than isolating distinct tasks, our generation strat-
                                                                          egy seamlessly integrates spatial comprehension and action recog-
                                                                          nition. For FineSports, the questions evaluate multifaceted capabil-
                                                                          ities such as actor grounding, dense disambiguation, shooting state
                                                                          analysis, and interaction role identification. Figure 4 provides con-
                                                                          crete qualitative examples of these sub-tasks, illustrating how the
                                                                          model must accurately distinguish subtle action states amidst heavy
                                                                          occlusion. Similarly, for SoccerNet, the generation engine covers
                                                                          team comparison, player identity, topological location, and action
                                                                          classification. To ensure linguistic diversity and robust grounding,
                                                                          the prompts utilize varied referring expressions to localize the tar-
                                                                          get subject, such as referencing a player’s jersey number, relative
                                                                          on-field position, or distinctive jersey color. Crucially, to prevent
                                                                          the LMM from exploiting textual shortcuts, we strictly exclude any
                                                                          explicit (𝑥, 𝑦) bounding box coordinates from the questions in our
                                                                          evaluation sets. This constraint compels the model to genuinely
                                                                          align visual entities with the text rather than trivially matching
                                                                          spatial strings. To illustrate the overall linguistic complexity of our
Figure 3: Word cloud visualization of the generated question-
                                                                          evaluation benchmark, Figure 3 visualizes the word cloud distribu-
answer pairs from the FineSports dataset, highlighting the
                                                                          tion of the generated QA pairs from the FineSports dataset.
diverse tactical and action-oriented vocabulary required for
dense sports reasoning.                                                      Implementation Details. We instantiate SportsGrounder using
                                                                          InternVL3.5-2B [42] as our base Large Multimodal Model. For the
                                                                          visual representation extraction, the global branch employs the
generation constraints on the positive samples to prevent format          default ViT encoder, while the object-centric local branch utilizes
collapse during alignment.                                                a pre-trained OV-DINO to extract top-𝐾 semantic object tokens.
                                                                          For the object-centric local branch, we empirically set the top-𝐾
4 Experiments                                                             selection hyperparameter to 𝐾 = 15. This value strikes an optimal
                                                                          balance between exhaustively capturing all active players in dense
4.1 Experimental Settings                                                 clusters and mitigating the computational overhead caused by ir-
   Datasets and Annotations. To rigorously evaluate our proposed          relevant background noise (e.g., spectators). Crucially, both visual
framework, we conduct extensive experiments on two distinct,              encoders are kept strictly frozen throughout the entire training
densely annotated sports video datasets: SoccerNet (soccer) [3]           process to preserve their robust foundational representations. Our
and FineSports (basketball) [47]. For SoccerNet, we clip short seg-       progressive curriculum is efficiently structured into three stages. In
ments around annotated timestamps and uniformly sample sparse             Stage 1, since the default ViT connector Pvit is already well-aligned
keyframes; for FineSports, we directly use the pre-extracted com-         in InternVL3.5, we keep it frozen alongside the LLM. We solely ini-
plete sequences (containing up to 8 frames per clip) to maximally         tialize and pre-train the newly introduced object-centric projector
preserve motion dynamics. Standard Video QA benchmarks often              (Pdino , implemented as a two-layer MLP) for 1 epoch to align the
lack the fine-grained interactions present in professional sports.        OV-DINO features with the LLM’s embedding space. Subsequently,
Therefore, we specifically selected these two datasets because they       the model undergoes 3 epochs of joint Supervised Fine-Tuning (SFT)
provide comprehensive multi-modal annotations, including precise          in Stage 2, followed by 1 epoch of Mixed Preference Optimization
action labels, spatial bounding boxes, and fine-grained entity at-        (MPO) in Stage 3. During Stage 2 and 3 training, we preserve the
tributes (e.g., player jersey numbers). Crucially, the action labels      pre-trained weights of the LLM backbone and apply Low-Rank
serve a dual purpose: they act as the foundation for constructing         Adaptation (LoRA) for parameter-efficient optimization, while fully
our action recognition QA pairs and define the ground-truth la-           updating both visual projectors (Pvit and Pdino ). For the multi-task
bel space for our Action-Aware Supervision (AAS) module. For              loss formulation, we empirically set the action supervision weight
SoccerNet, which encompasses 17 distinct action categories (e.g.,         𝜆 = 0.1 to prevent the auxiliary objective from dominating the
Goal, Substitution, Penalty), we generated a total of 26k QA pairs,       primary text generation. In the MPO phase, we strictly adhere to
split into 25k for training and 1k for testing. Conversely, FineS-        the default preference optimization recipe provided by InternVL3.5.
ports features 24 basketball-specific action labels (e.g., DribbleMove,   Specifically, we set the DPO divergence margin 𝛽 = 0.1 and opti-
NoDribbleJumper, Post-Up). Based on these, we generated 24k QA            mize all parameters using the AdamW optimizer coupled with a
pairs (23k for training and 1k for testing). Due to the fundamental       cosine learning rate decay schedule.
divergence in action taxonomies and visual scenes, the models for
SoccerNet and FineSports are trained independently.                           Baselines and Evaluation Protocol. The evaluation metric across
                                                                          all experiments is the top-1 accuracy (%) on the 4-choice QA tasks.
  QA Construction Strategy. Leveraging the rich metadata from             To ensure a rigorous and equitable comparison, we benchmark
both datasets, we programmatically construct diverse 4-option             SportsGrounder against recent state-of-the-art VLMs under two

SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning                                        MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil



                            Task 1: Dense Disambiguation                                                          Task 2: Shooting State Analysis
                                               Type: Dense Disambiguation                         # 23
                     # 23
                                                                                                           # 35       Type: Action                               Type: State
                                               Q: During the highly crowded
                                               "Offensive-Rebound" play in the paint                                  Recognition                                Analysis
                                               area, which specific player successfully
              # 48
                      # 34                     executed the action?                       Q: Focus on a player wearing a white         Q: Analyze the shooting motion of a
                                                  [ ] A: #55 Blue Jersey                  jersey number 35. What precise action is     player wearing a white jersey number
                                                  [ ] B: #34 White Jersey                 being performed?                             11.What precise shot state?
                                                  [ ] C: #34 Blue Jersey                  [ ] A: FreeThrow [ ] B: DriveShot            [ ] A: ToBasket [ ] B: DriversLeft
                                                  [ ] D: #23 White Jersey                 [ ] C: TotoJumper [ ] D: DribbleJumper       [ ] C: DriveShot [ ] D: DribbleJumper


             Task 3: Spatial Reasoning & Action Anticipation                                      Task 4: Actor Grounding & Action Recognition
                                                         # 12
                                                                                                                                        # 11
      # 30
                               Type: Spatial      # 11
                                                            # 34         Type: Action                                 Type: Action                               Type: Actor
                               Reasoning                                 Anticipation                                 Recognition                                Grounding

  Q: Track the driving direction of the        Q: Based on white #11’s body mechanics,     Q: Analyze white #11’s shooting              Q: Amidst the dynamic play, who is the
  player in the white #11 jersey               what’s his next move?                       motion. What’s the shot type?                'ToShootersLeft' target/executor?
 [ ] A: DrivesRight [ ] B: DriveBaseline       [ ] A: Fallback [ ] B: Pass                [ ] A: DriveShot [ ] B: DriveBaseline        [ ] #11 Blue Jersey [ ] #11 white Jersey
 [ ] C: DrivesLeft [ ] D: DrivesStraight       [ ] C: Other      [ ] D: ToBasket          [ ] C: DrivesLeft [ ] D: DrivesStraight      [ ] #5 Blue Jersey [ ] #5 white Jersey



Figure 4: Qualitative examples from our curated FineSports QA dataset. The benchmark encompasses diverse fine-grained
tasks, such as dense disambiguation, shooting state analysis, spatial reasoning, and actor grounding, requiring the model to
possess robust spatio-temporal comprehension and accurate entity localization in highly cluttered scenes.


settings: (1) Parameter-Efficient SFT, where baselines are fine-tuned                       blurred numbers on distant, fast-moving players heavily relies on
directly on our sports datasets using their default global visual                           brute-force Optical Character Recognition (OCR) capacities, which
inputs; and (2) Prompt Injection, a stronger baseline where we ex-                          scale strongly with parameter size. Consequently, the 4B-parameter
plicitly format the OV-DINO bounding box coordinates as textual                             MiniCPM-V naturally dominates the OCR-heavy Jersey category.
prompts and inject them into the baselines’ input context. This                                Despite this expected gap in OCR, SportsGrounder explicitly
allows us to accurately isolate the architectural superiority of our                        overcomes the fundamental spatial and temporal bottlenecks. By
Interleaved Grounding Fusion (IGF) mechanism against merely                                 achieving 51.8% Overall accuracy on SoccerNet, our 2B-parameter
providing spatial hints.                                                                    framework comprehensively outperforms all baselines, including
                                                                                            the 4B MiniCPM-V. This demonstrates that dedicated Interleaved
4.2          Main Results                                                                   Grounding Fusion (IGF) is a far more efficient solution for complex,
Table 1 presents the quantitative comparison of SportsGrounder                              relationship-heavy topologies (Spatial Reas., Dense Disambig.) than
against various recent state-of-the-art VLMs on the SoccerNet and                           sheer parameter scaling.
FineSports datasets. To provide a comprehensive evaluation, we                                  Effectiveness against Prompt Injection. While explicit bounding
decompose the overall reasoning performance into fine-grained sub-                          box coordinate injection naturally inflates straightforward localiza-
tasks based on their unique cognitive demands. To ensure a strictly                         tion tasks (e.g., Actor Grounding surges significantly), it acts as a
fair evaluation, our SportsGrounder is built upon the InternVL3.5-                          double-edged sword. In dense spatial scenarios like Dense Disam-
2B backbone [42]. Similarly, all competitive baselines, including                           biguation, pure numbers fail to capture visual topologies, yielding
Qwen3-VL-2B-Instruct [1], VideoLLaMA3-2B [55], and the larger                               diminishing returns. Crucially, overloading the context window
MiniCPM-V 4.0 [53], are fine-tuned on our curated datasets us-                              with text-based geometry consistently distracts the LLM’s temporal
ing Low-Rank Adaptation (LoRA) rather than full-parameter fine-                             attention, leading to a persistent drop in Action prediction across
tuning.                                                                                     all baselines. Our framework fundamentally avoids this text-based
   Superiority over Standard SFT. As shown in Table 1, breaking                             distraction by weaving spatial clues as native visual tokens, thereby
down the Overall performance reveals extreme capability variance                            establishing consistent state-of-the-art performance in both overall
across different cognitive dimensions. For tasks demanding rela-                            and sub-task accuracies.
tively coarse visual discrimination, such as Team Comparison (distin-
guishing contrasting jersey colors), most baselines perform decently                        4.3          Ablation Studies
(reaching over 60% accuracy). Conversely, fine-grained action recog-                        To systematically validate the contribution of our core designs, we
nition exhibits severe degradation (hovering around 32%-41%) due                            perform ablation studies on the SoccerNet dataset. We investigate
to the domain gap of unseen athletic motions. Even more challeng-                           the impact of the Action-Aware Supervision (AAS) module and the
ing is the Jersey Number query on SoccerNet, where typical 2B                               Mixed Preference Optimization (MPO) training stage. The results
models plunge below 33% accuracy. This plunge is logical: spotting                          are summarized in Table 2.

MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                           Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang


Table 1: Main results on SoccerNet and FineSports datasets. All results are reported as Accuracy (%) on 4-option multiple-choice
questions. “Size” denotes the number of parameters of the LLM backbone. “Prompt Injection” denotes explicitly feeding
bounding box coordinates into the LLM context as text. Best results are in bold.

                                                                      SoccerNet                                            FineSports
  Method                                   Size
                                                   Overall    Action     Team     Jersey    Spatial   Overall     Action     Ground.      Disamb.     Spatial
  Standard SFT Baselines (w/ LoRA)
  VideoLLaMA3-2B                            2B         38.6    32.5      55.2      24.5      40.0       40.2        33.8       45.2         41.5        44.1
  Qwen3-VL-2B-Instruct                      2B         42.3    36.4      59.8      29.3      43.0       43.5        37.9       48.6         44.2        47.6
  InternVL3.5-2B                            2B         43.7    37.8      61.4      31.1      43.8       44.8        38.5       49.9         45.5        48.3
  MiniCPM-V 4.0                             4B         47.5    41.2      64.1      37.8      46.8       48.2        42.6       53.4         48.7        51.5
  Prompt Injection Baselines (w/ Expert BBoxes as Text)
  VideoLLaMA3-2B + BBox                     2B         39.4    32.1      57.6     26.2       41.1       41.6        33.3       49.5         43.8        45.3
  Qwen3-VL-2B-Instruct + BBox               2B         43.8    36.0      62.3     30.8       44.3       45.3        37.5       52.8         46.9        48.5
  InternVL3.5-2B + BBox                     2B         45.2    37.3      63.8     32.5       45.0       46.6        38.2       54.2         48.1        49.5
  MiniCPM-V 4.0 + BBox                      4B         49.1    40.8      66.5     40.3       48.2       50.4        42.1       57.8         51.5        53.0
  SportsGrounder (Ours)                     2B         51.8    42.5      71.2      33.4      54.2       53.6       43.2        59.2         53.1        54.2

Table 2: Ablation study of SportsGrounder on the SoccerNet dataset. “Baseline (IGF only)” indicates the model utilizes the
Interleaved Grounding Fusion but is evaluated after Stage 2 standard SFT without the auxiliary AAS loss. Best results are in
bold.

                                                                                                         SoccerNet Acc. (%)
                 Model Variant                     w/ AAS Loss        w/ MPO (Stage 3)
                                                                                            Overall     Action     Team      Jersey    Spatial
                 Baseline (IGF only)                      ✗                  ✗                 47.2       38.4      66.5      32.1       48.6
                 + Action Supervision                     ✓                  ✗                 48.9       40.8      68.2      32.3       49.5
                 + Preference Opt.                        ✗                  ✓                 49.6       39.1      69.4      32.8       53.0
                 SportsGrounder (Full)                    ✓                  ✓                51.8       42.5       71.2      33.4       54.2


   Impact of Action-Aware Supervision (AAS). Removing the AAS                       5      Conclusion
branch yields the Baseline variant, which optimizes the LMM solely                  In this paper, we introduced SportsGrounder, a novel Large Mul-
via text generation. Benefiting from the IGF architecture, this base-               timodal Model explicitly tailored for fine-grained spatio-temporal
line already secures a solid Overall accuracy of 47.2% (outperform-                 reasoning in dense sports video question-answering. To overcome
ing standard InternVL3.5). However, its Action recognition remains                  the inherent limitations of holistic visual encoders in cluttered
suppressed at 38.4%. Activating Lact compels the network’s termi-                   and highly dynamic scenes, we proposed a proposal-aided repre-
nal state to learn distinct motion dynamics, which independently                    sentation architecture that synergizes global grid contexts with
drives a targeted +2.4% surge in Action accuracy while exerting a                   explicit, object-centric features from a pre-trained open-vocabulary
mild positive regularization effect on the overall visual representa-               detector. By chronologically weaving these representations via
tion (Overall rises to 48.9%).                                                      the proposed Interleaved Grounding Fusion (IGF) mechanism, our
                                                                                    framework preserves strict temporal alignment without succumb-
                                                                                    ing to sequence length explosion. Furthermore, the introduction of
                                                                                    the Action-Aware Supervision (AAS) module effectively mitigates
    Impact of the Progressive Training Curriculum. Evaluating the                   language priors, compelling the LMM to ground its predictions
base model before Stage 3 reveals vulnerability when distinguishing                 in actual motion dynamics. Extensive experiments on the Soccer-
visually similar distractors. The introduction of Stage 3 MPO explic-               Net and FineSports benchmarks demonstrate that our progressive
itly calibrates the decision boundaries against hard-negative choices.              three-stage optimization paradigm establishes a new state-of-the-
As evidenced in Table 2, preference optimization profoundly bene-                   art. Notably, our visual-level feature integration proves significantly
fits relational tasks, significantly boosting Spatial Reasoning (+4.4%              superior to conventional textual prompt injection techniques. We
on the baseline) and Team Comparison, pushing the Overall accuracy                  believe SportsGrounder provides a robust and scalable new par-
up to 49.6%. Integrating both AAS and MPO achieves compounding                      adigm for object-centric multimodal understanding in complex,
gains, propelling the fully equipped SportsGrounder to the optimal                  real-world environments.
51.8% Overall performance.

SportsGrounder: Proposal-Aided Interleaved Grounding for Dense Sports Video Reasoning                                  MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil


Acknowledgments                                                                              Answering Benchmark for Complex and Professional Sports. arXiv preprint
                                                                                             arXiv:2401.01505 (2024).
This work was supported by the Zhejiang Provincial Natural Sci-                         [17] Yixuan Li, Changli Tang, Jimin Zhuang, Yudong Yang, Guangzhi Sun, Wei Li,
ence Foundation of China (No. LZ24F030005), Fundamental Re-                                  Zejun Ma, and Chao Zhang. 2025. Improving LLM Video Understanding with
                                                                                             16 Frames Per Second. In Proceedings of the 42nd International Conference on
search Funds for the Central Universities (No. 226-2025-00167),                              Machine Learning (ICML), Vol. 267. 35942–35956.
National Natural Science Foundation of China (No. 62576308), and                        [18] Zeqian Li, Shangzhe Di, Zhonghua Zhai, Weilin Huang, Yanfeng Wang, and Weidi
Research Fund for International Scientists of National Natural Sci-                          Xie. 2025. Universal Video Temporal Grounding with Generative Multi-modal
                                                                                             Large Language Models. In Advances in Neural Information Processing Systems
ence Foundation of China (72350710798).                                                      (NeurIPS).
                                                                                        [19] Zhaohe Liao, Jiangtong Li, Siyu Sun, Qingyang Liu, Fengshun Xiao, Tianjiao
References                                                                                   Li, Qiang Zhang, Guang Chen, Li Niu, Changjun Jiang, and Liqing Zhang. 2025.
                                                                                             Divide and Conquer: Exploring Language-centric Tree Reasoning for Video
 [1] Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng,             Question-Answering. In Proceedings of the 42nd International Conference on Ma-
     Lianghao Deng, Wei Ding, Chang Gao, Chunjiang Ge, et al. 2025. Qwen3-vl                 chine Learning (ICML), Vol. 267. 37511–37527.
     technical report. arXiv preprint arXiv:2511.21631 (2025).                          [20] Xiongkun Linghu, Jiangyong Huang, Ziyu Zhu, Baoxiong Jia, and Siyuan Huang.
 [2] Haodong Chen, Haojian Huang, Xinxiang Yin, and Dian Shao. 2025. FineQuest:              2026. SceneCOT: Eliciting Grounded Chain-of-Thought Reasoning in 3D Scenes.
     Adaptive Knowledge-Assisted Sports Video Understanding via Agent-of-                    In Proceedings of the International Conference on Learning Representations (ICLR).
     Thoughts Reasoning. In Proceedings of the 33rd ACM International Conference on     [21] Sergey Linok, Tatiana Zemskova, Svetlana Ladanova, Roman Titkov, Dmitry A.
     Multimedia.                                                                             Yudin, Maxim Monastyrny, and Aleksei Valenkov. 2025. Beyond Bare Queries:
 [3] Anthony Cioppa, Adrien Deliège, Silvio Giancola, Bernard Ghanem, and Marc               Open-Vocabulary Object Grounding with 3D Scene Graph. In Proceedings of the
     Van Droogenbroeck. 2022. Scaling up SoccerNet with multi-view spatial localiza-         IEEE International Conference on Robotics and Automation (ICRA). 13582–13589.
     tion and re-identification. Scientific Data 9, 1 (2022), 355.                      [22] Zhaoyu Liu, Kan Jiang, Murong Ma, Zhe Hou, Yun Lin, and Jin Song Dong. 2025.
 [4] Andong Deng, Tongjia Chen, Shoubin Yu, Taojiannan Yang, Lincoln Spencer,                F3Set: Towards Analyzing Fast, Frequent, and Fine-grained Events from Videos.
     Yapeng Tian, Ajmal Saeed Mian, Mohit Bansal, and Chen Chen. 2025. Motion-               In Proceedings of the International Conference on Learning Representations (ICLR).
     Grounded Video Reasoning: Understanding and Perceiving Motion at Pixel Level.      [23] Olga Loginova, Oleksandr Bezrukov, Ravi Shekhar, and Alexey Kravets. 2025.
     In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recog-         Addressing Blind Guessing: Calibration of Selection Bias in Multiple-Choice
     nition (CVPR). 8625–8636.                                                               Question Answering by Video Language Models. In Proceedings of the 63rd Annual
 [5] Kaituo Feng, Kaixiong Gong, Bohao Li, Zonghao Guo, Yibing Wang, Tianshuo                Meeting of the Association for Computational Linguistics (ACL). 3216–3246.
     Peng, Junfei Wu, Xiaoying Zhang, Benyou Wang, and Xiangyu Yue. 2025. Video-        [24] Ziyang Luo, Haoning Wu, Dongxu Li, Jing Ma, Mohan Kankanhalli, and Junnan
     R1: Reinforcing Video Reasoning in MLLMs. In Advances in Neural Information             Li. 2025. VideoAutoArena: An Automated Arena for Evaluating Large Multimodal
     Processing Systems (NeurIPS).                                                           Models in Video Analysis through User Simulation. In Proceedings of the IEEE/CVF
 [6] Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li, Shuhuai Ren, Renrui Zhang, Zihan           Conference on Computer Vision and Pattern Recognition (CVPR). 8461–8474.
     Wang, Chenyu Zhou, Yunhang Shen, Mengdan Zhang, Peixian Chen, Yanwei Li,           [25] Shehan Munasinghe, Hanan Gani, Wenqi Zhu, Jiale Cao, Eric P. Xing, Fahad Shah-
     Shaohui Lin, Sirui Zhao, Ke Li, Tong Xu, Xiawu Zheng, Enhong Chen, Caifeng              baz Khan, and Salman Khan. 2025. VideoGLaMM: A Large Multimodal Model for
     Shan, Ran He, and Xing Sun. 2025. Video-MME: The First-Ever Comprehensive               Pixel-Level Visual Grounding in Videos. In Proceedings of the IEEE/CVF Conference
     Evaluation Benchmark of Multi-modal LLMs in Video Analysis. In Proceedings              on Computer Vision and Pattern Recognition (CVPR). 19036–19046.
     of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).      [26] Trong-Thuan Nguyen, Pha Nguyen, Jackson Cothren, Alper Yilmaz, and Khoa
     24108–24118.                                                                            Luu. 2025. HyperGLM: HyperGraph for Video Scene Graph Generation and
 [7] Silvio Giancola, Anthony Cioppa, Marc Gutiérrez-Pérez, Jan Held, Carlos Hi-             Anticipation. In Proceedings of the IEEE/CVF Conference on Computer Vision and
     nojosa, Victor Joos, Arnaud Leduc, Floriane Magera, Karen Sanchez, Vladimir             Pattern Recognition (CVPR). 29150–29160.
     Somers, et al. 2025. SoccerNet 2025 Challenges Results. arXiv preprint             [27] Ming Nie, Dan Ding, Chunwei Wang, Yuanfan Guo, Jianhua Han, Hang Xu, and
     arXiv:2508.19182 (2025).                                                                Li Zhang. 2024. SlowFocus: Enhancing Fine-grained Temporal Understanding
 [8] Sitong Gong, Yunzhi Zhuge, Lu Zhang, Zongxin Yang, Pingping Zhang, and                  in Video LLM. In Advances in Neural Information Processing Systems (NeurIPS),
     Huchuan Lu. 2025. The Devil is in Temporal Token: High Quality Video Reasoning          Vol. 37.
     Segmentation. In Proceedings of the IEEE/CVF Conference on Computer Vision and     [28] Liangyang Ouyang, Ruicong Liu, Yifei Huang, Ryosuke Furuta, and Yoichi Sato.
     Pattern Recognition (CVPR). 29183–29192.                                                2024. ActionVOS: Actions as Prompts for Video Object Segmentation. In Proceed-
 [9] Taneesh Gupta, Rahul Madhavan, Xuchao Zhang, Nagarajan Natarajan, Chetan                ings of the European Conference on Computer Vision (ECCV). 216–235.
     Bansal, and Saravan Rajmohan. 2026. Multi-Preference Optimization: Generaliz-      [29] J. Park, K. J. Jang, B. Alasaly, S. Mopidevi, A. Zolensky, E. Eaton, I. Lee, and K.
     ing DPO via Set-Level Contrasts. In Proceedings of the International Conference         Johnson. 2025. Assessing Modality Bias in Video Question Answering Bench-
     on Learning Representations (ICLR).                                                     marks with Multimodal Large Language Models. In Proceedings of the AAAI
[10] Jan Held, Hani Itani, Anthony Cioppa, Silvio Giancola, Bernard Ghanem, and              Conference on Artificial Intelligence, Vol. 39. 19821–19829.
     Marc Van Droogenbroeck. 2024. X-VARS: Introducing Explainability in Foot-          [30] Rafael Rafailov, Archit Sharma, Eric Mitchell, Christopher D. Manning, Stefano
     ball Refereeing with Multi-Modal Large Language Models. In Proceedings of               Ermon, and Chelsea Finn. 2023. Direct Preference Optimization: Your Language
     the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops            Model is Secretly a Reward Model. In Advances in Neural Information Processing
     (CVPRW). 3267–3279.                                                                     Systems (NeurIPS), Vol. 36. 53728–53741.
[11] Wenyi Hong, Yean Cheng, Zhuoyi Yang, Weihan Wang, Lefan Wang, Xiaotao Gu,          [31] Jiayuan Rao, Zifeng Li, Haoning Wu, Ya Zhang, Yanfeng Wang, and Weidi Xie.
     Shiyu Huang, Yuxiao Dong, and Jie Tang. 2025. MotionBench: Benchmarking                 2025. Multi-Agent System for Comprehensive Soccer Understanding. In Proceed-
     and Improving Fine-grained Video Motion Understanding for Vision Language               ings of the ACM Multimedia Conference (ACM MM).
     Models. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern   [32] Mohammadreza Salehi, Jae Sung Park, Tanush Yadav, Aditya Kusupati, Ranjay
     Recognition (CVPR). 8450–8460.                                                          Krishna, Yejin Choi, Hannaneh Hajishirzi, and Ali Farhadi. 2024. ActionAtlas: A
[12] Phillip Howard, Kathleen C. Fraser, Anahita Bhiwandiwalla, and Svetlana Kir-            VideoQA Benchmark for Domain-specialized Action Recognition. In Advances in
     itchenko. 2025. Uncovering Bias in Large Vision-Language Models at Scale with           Neural Information Processing Systems (NeurIPS), Vol. 37. 137372–137402.
     Counterfactuals. In Proceedings of the Conference of the North American Chapter    [33] Xi Tang, Jihao Qiu, Lingxi Xie, Yunjie Tian, Jianbin Jiao, and Qixiang Ye. 2025.
     of the Association for Computational Linguistics (NAACL). 5946–5991.                    Adaptive Keyframe Sampling for Long Video Understanding. In Proceedings of
[13] Zhenpeng Huang, Jiaqi Li, Zihan Jia, Xinhao Li, Desen Meng, Lingxue Song,               the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).
     Xi Chen, Liang Li, and Limin Wang. 2025. LongVPO: From Anchored Cues to                 29118–29128.
     Self-Reasoning for Long-Form Video Preference Optimization. In Advances in         [34] Shengbang Tong, Ellis Brown, Penghao Wu, Sanghyun Woo, Manoj Middepogu,
     Neural Information Processing Systems (NeurIPS).                                        Sai Charitha Akula, Jihan Yang, Shusheng Yang, Adithya Iyer, Xichen Pan, Austin
[14] Minchan Kwon, Hyounguk Shon, and Junmo Kim. 2026. Learning Question-                    Wang, Rob Fergus, Yann LeCun, and Saining Xie. 2024. Cambrian-1: A Fully
     Aware Keyframe Selection with Synthetic Supervision for Video Question An-              Open, Vision-Centric Exploration of Multimodal LLMs. In Advances in Neural
     swering. arXiv preprint arXiv:2603.14953 (2026).                                        Information Processing Systems (NeurIPS), Vol. 37.
[15] Hongyu Li, Jinyu Chen, Ziyu Wei, Shaofei Huang, Tianrui Hui, Jialin Gao, Xi-       [35] Thanh-Dat Truong, Huu-Thien Tran, Jackson Cothren, Bhiksha Raj, and Khoa
     aoming Wei, and Si Liu. 2025. LLaVA-ST: A Multimodal Large Language Model               Luu. 2026. 𝜙 -DPO: Fairness Direct Preference Optimization Approach to Con-
     for Fine-Grained Spatial-Temporal Understanding. In Proceedings of the IEEE/CVF         tinual Learning in Large Multimodal Models. In Proceedings of the IEEE/CVF
     Conference on Computer Vision and Pattern Recognition (CVPR). 8592–8603.                Conference on Computer Vision and Pattern Recognition (CVPR).
[16] Haopeng Li, Andong Deng, Qiuhong Ke, Jun Liu, Hossein Rahmani, Yulan Guo,          [36] Sethuraman T V, Savya Khosla, et al. 2026. Stress Tests REVEAL Fragile Temporal
     Bernt Schiele, and Chen Chen. 2024. Sports-QA: A Large-Scale Video Question             and Visual Grounding in Video-Language Models. arXiv preprint arXiv:2602.11244

MM ’26, November 10–14, 2026, Rio de Janeiro, Brazil                                               Yizhi Li, Jiawei Jiang, Guanhong Wang, Yingcai Wu, and Gaoang Wang


     (2026).                                                                                Understanding. In Proceedings of the IEEE/CVF Conference on Computer Vision
[37] Haochen Wang, Qirui Chen, Cilin Yan, Jiayin Cai, Xiaolong Jiang, Yao Hu, Weidi         and Pattern Recognition (CVPR). 21773–21782.
     Xie, and Stratis Gavves. 2025. Object-centric Video Question Answering with       [48] Haolin Yang, Jiayuan Rao, Haoning Wu, and Weidi Xie. 2026. SoccerMaster:
     Visual Grounding and Referring. In Proceedings of the IEEE/CVF International           A Vision Foundation Model for Soccer Understanding. In Proceedings of the
     Conference on Computer Vision (ICCV). 22274–22284.                                     IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).
[38] Hao Wang, Pengzhen Ren, Zequn Jie, Xiao Dong, Chengjian Feng, Yinlong Qian,       [49] Jihan Yang, Shusheng Yang, Anjali W. Gupta, Rilyn Han, Li Fei-Fei, and Saining
     Lin Ma, Dongmei Jiang, Yaowei Wang, Xiangyuan Lan, and Xiaodan Liang. 2024.            Xie. 2025. Thinking in Space: How Multimodal Large Language Models See,
     OV-DINO: Unified Open-Vocabulary Detection with Language-Aware Selective               Remember, and Recall Spaces. In Proceedings of the IEEE/CVF Conference on
     Fusion. arXiv preprint arXiv:2407.07844 (2024).                                        Computer Vision and Pattern Recognition (CVPR). 10632–10643.
[39] Haibo Wang, Zhiyang Xu, Yu Cheng, Shizhe Diao, Yufan Zhou, Yixin Cao, Qifan       [50] Rui Yang, Qianhui Wu, Zhaoyang Wang, Hanyang Chen, Ke Yang, Hao Cheng,
     Wang, Weifeng Ge, and Lifu Huang. 2025. Grounded-VideoLLM: Sharpening                  Huaxiu Yao, Baolin Peng, Huan Zhang, Jianfeng Gao, and Tong Zhang. 2026.
     Fine-grained Temporal Grounding in Video Large Language Models. In Findings            GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware
     of the Association for Computational Linguistics: EMNLP.                               Supervision and Partially Verifiable RL. arXiv preprint arXiv:2602.22190 (2026).
[40] Junjie Wang, Zhihao Yuan, Shuyi Jiang, Jiaqi Mao, Chun-Mei Feng, Shuguang         [51] Xianming Yang, Qi Li, Chengdong Qian, Haitao Wang, Yonghui Wu, and Wei
     Cui, Na Zhao, and Zhen Li. 2026. Scene-R1: Video-Grounded Large Language               Wang. 2026. Bias Correction and Explainability Framework for Large Language
     Models for 3D Scene Reasoning without 3D Annotations. In Proceedings of the            Models: A Knowledge-Driven Approach. Big Data and Cognitive Computing
     International Conference on Learning Representations (ICLR).                           (2026).
[41] Weiyun Wang, Zhe Chen, Wenhai Wang, Yue Cao, Yangzhou Liu, Zhangwei Gao,          [52] Zuhao Yang, Yingchen Yu, Yunqing Zhao, Shijian Lu, and Song Bai. 2025. TimeEx-
     Jinguo Zhu, Xizhou Zhu, Lewei Lu, Yu Qiao, and Jifeng Dai. 2024. Enhancing the         pert: An Expert-Guided Video LLM for Video Temporal Grounding. In Proceedings
     Reasoning Ability of Multimodal Large Language Models via Mixed Preference             of the IEEE/CVF International Conference on Computer Vision (ICCV). 24286–24296.
     Optimization. arXiv preprint arXiv:2411.10442 (2024).                             [53] Yuan Yao, Tianyu Yu, Ao Zhang, Chongyi Wang, Junbo Cui, Hongji Zhu, Tianchi
[42] Weiyun Wang, Lixin Gu, Hengjun Pu, Long Cui, Xingguang Wei, Zhaoyang                   Cai, Haoyu Li, Weilin Zhao, Zhihui He, et al. 2025. MiniCPM-V: A GPT-4V Level
     Liu, Linglin Jing, Shenglong Ye, Jie Shao, et al. 2025. InternVL3.5: Advancing         MLLM on Your Phone. Nat Commun 16, 5509 (2025) (2025).
     Open-Source Multimodal Models in Versatility, Reasoning, and Efficiency. arXiv    [54] Jinhui Ye, Zihan Wang, Haosen Sun, Keshigeyan Chandrasegaran, Zane Durante,
     preprint arXiv:2508.18265 (2025).                                                      Cristobal Eyzaguirre, Yonatan Bisk, Juan Carlos Niebles, Ehsan Adeli, Li Fei-Fei,
[43] Yuxuan Wang, Yiqi Song, Cihang Xie, Yang Liu, and Zilong Zheng. 2025. VideoL-          Jiajun Wu, and Manling Li. 2025. Re-thinking Temporal Search for Long-Form
     LaMB: Long Streaming Video Understanding with Recurrent Memory Bridges. In             Video Understanding. In Proceedings of the IEEE/CVF Conference on Computer
     Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV).        Vision and Pattern Recognition (CVPR). 8579–8591.
     24170–24181.                                                                      [55] Boqiang Zhang, Kehan Li, Zesen Cheng, Zhiqiang Hu, Yuqian Yuan, Guanzheng
[44] Syed Talal Wasim, Muzammal Naseer, Salman Khan, Ming-Hsuan Yang, and                   Chen, Sicong Leng, Yuming Jiang, Hang Zhang, Xin Li, et al. 2025. Videollama
     Fahad Shahbaz Khan. 2024. Video-GroundingDINO: Towards Open-Vocabulary                 3: Frontier multimodal foundation models for image and video understanding.
     Spatio-Temporal Video Grounding. In Proceedings of the IEEE/CVF Conference on          arXiv preprint arXiv:2501.13106 (2025).
     Computer Vision and Pattern Recognition (CVPR). 18909–18918.                      [56] Ruohong Zhang, Liangke Gui, Zhiqing Sun, Yihao Feng, Keyang Xu, Yuanhan
[45] Haotian Xia, Haonan Ge, Junbo Zou, Hyun Woo Choi, Xuebin Zhang, Danny                  Zhang, Di Fu, Chunyuan Li, Alexander G. Hauptmann, Yonatan Bisk, and Yiming
     Suradja, Botao Rui, Ethan Tran, Wendy Jin, Zhen Ye, Xiyang Lin, Christopher            Yang. 2025. Direct Preference Optimization of Video Large Multimodal Models
     Lai, Shengjie Zhang, Junwen Miao, Shichao Chen, Rhys Tracy, Vicente Ordonez,           from Language Model Reward. In Proceedings of the Conference of the North
     Weining Shen, and Hanjie Chen. 2026. SportR: A Benchmark for Multimodal                American Chapter of the Association for Computational Linguistics (NAACL). 694–
     Large Language Model Reasoning in Sports. In Proceedings of the International          717.
     Conference on Learning Representations (ICLR).                                    [57] Hanyu Zhou and Gim Hee Lee. 2026. LLaVA-4D: A General Large Multimodal
[46] Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy, Yuqing Wang, Chi Lu,               Model for 4D Scene Understanding. In Proceedings of the International Conference
     Christopher Lai, Yanjun He, Xun Shao, Zhuoqing Xie, Yuan fang Wang, Weining            on Learning Representations (ICLR).
     Shen, and Hanjie Chen. 2025. SPORTU: A Comprehensive Sports Understand-           [58] Orr Zohar, Xiaohan Wang, Yann Dubois, Nikhil Mehta, Tong Xiao, Philippe
     ing Benchmark for Multimodal Large Language Models. In Proceedings of the              Hansen-Estruch, Licheng Yu, Xiaofang Wang, Felix Juefei-Xu, Ning Zhang, Ser-
     International Conference on Learning Representations (ICLR).                           ena Yeung-Levy, and Xide Xia. 2025. Apollo: An Exploration of Video Under-
[47] Jinglin Xu, Guohao Zhao, Sibo Yin, Wenhao Zhou, and Yuxin Peng. 2024. FineS-           standing in Large Multimodal Models. In Proceedings of the IEEE/CVF Conference
     ports: A Multi-person Hierarchical Sports Video Dataset for Fine-grained Action        on Computer Vision and Pattern Recognition (CVPR). 18891–18901.

