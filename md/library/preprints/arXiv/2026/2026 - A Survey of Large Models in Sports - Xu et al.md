<!-- source: library/preprints/arXiv/2026/2026 - A Survey of Large Models in Sports - Xu et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.14377 -->
<!-- authors: Yichen Xu; Jianzhe Ma; Chuhan Wang; Zhonghao Cao; Liangyu Chen; Wenxuan Wang; Qin Jin -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A Survey of Large Models in Sports

                                                                                A Survey of Large Models in Sports
                                                          Yichen Xu1 * Jianzhe Ma1 * Chuhan Wang2 Zhonghao Cao3
                                                                   Liangyu Chen1 Wenxuan Wang1† Qin Jin1†
                                                                 1
                                                                   Renmin University of China 2 Sichuan University
                                                                3
                                                                  Beijing University of Posts and Telecommunications
                                                     {xu_yichen, majianzhe, liangyuchen, wangwenxuan, qjin}@ruc.edu.cn
                                                           wangchuhan51@stu.scu.edu.cn caozhonghao@bupt.edu.cn

                                                                   Abstract                            video analysis (Naik et al., 2022). As shown in
                                                                                                       Figure 1, the transition to the era of large mod-
                                                 Sports have witnessed growing global enthu-           els—underpinned by the rapid evolution of Large
                                                 siasm in recent years, serving as a vital force
                                                                                                       Language Models (LLMs) and Multimodal Large
                                                 for physical health, cultural exchange, social
                                                 connection, and economic growth. The rapid            Language Models (MLLMs) like GPT-4 (Achiam
                                                 advancement of large models, particularly (mul-       et al., 2023) and Gemini (Team et al., 2023)—has
                                                 timodal) large language models (M)LLMs, has           brought new opportunities and challenges to the
arXiv:2608.14377v1 [cs.CL] 14 Aug 2026




                                                 demonstrated transformative potential to re-          sports domain. With linguistic intelligence at their
                                                 shape sports understanding, analysis, and in-         core, these models not only generate language ef-
                                                 teraction across diverse domains. This paper          fectively but also process multiple data modalities,
                                                 presents a comprehensive survey of large mod-         enabling broader applications in sports. Tasks that
                                                 els in sports, including (i) an overview of tasks
                                                                                                       were previously difficult—such as designing ath-
                                                 and applications across different participant
                                                 groups; (ii) a detailed analysis of sports-related    lete training plans (Skerik et al., 2018), developing
                                                 datasets and benchmarks; and (iii) a critical dis-    coaching strategies (Bunker and Susnjak, 2022),
                                                 cussion of current challenges and future direc-       and generating sports game summarization (Huang
                                                 tions. Our goal is to establish a foundation for      et al., 2020)—have been greatly enhanced by large
                                                 advancing research and practical development          models. Moreover, leveraging their vast knowledge
                                                 of large-model-driven sports intelligence. An         bases, these models can generate more comprehen-
                                                 open-source GitHub repository is maintained
                                                                                                       sive and personalized content (Lin et al., 2024c).
                                                 at: https://github.com/Road2Redemption
                                                 /Awesome_Large_Models_In_Sports1.                     The number of papers on large models in sports has
                                                                                                       grown rapidly, from just 1 in 2020 to 78 in 2024,
                                         1       Introduction                                          and continues to increase in 2025 (see Figure 4 in
                                                                                                       the Appendix).
                                         In recent years, the global enthusiasm for sports has            A growing body of review literature has exam-
                                         continued to rise, with more and more people ac-              ined the use of AI and deep learning in sports (Zhou
                                         tively participating in it, and the sports industry has       et al., 2025a; Zhao et al., 2025). The most relevant
                                         also flourished. To further drive this development,           work on large models includes studies on their ap-
                                         modern sports increasingly rely on massive data               plications to exercise recommendations (Lai et al.,
                                         support (Hutchins, 2016), while the introduction              2025), sports science and medicine (Connor and
                                         of Artificial Intelligence (AI) has greatly acceler-          O’Neill, 2023; Naughton et al., 2024), and the
                                         ated this trend (Zhou et al., 2025a). A pivotal pillar        sports industry (Wang et al., 2024c), along with
                                         of this transformation is the ability to process and          surveys of datasets for language and multimodal
                                         generate sports-related language, which serves as             models (Xia et al., 2024b). However, these studies
                                         a vital bridge translating raw athletic data into ac-         are still limited in scope, lacking comprehensive
                                         tionable insights for participants and fans alike.            coverage of the diverse sports-related tasks and
                                            Early interdisciplinary research in sports and AI          datasets where large models can be applied.
                                         focused on natural language processing and com-                  To ensure a comprehensive and rigorous survey,
                                         puter vision, with applications in tasks such as              we adopted a systematic snowballing methodol-
                                         sports data processing (Cossich et al., 2023) and             ogy (Wohlin, 2014), adhering to the PRISMA state-
                                             * These authors contributed equally.                      ment (Page et al., 2021). Starting from the afore-
                                             †
                                                 Qin Jin and Wenxuan Wang are corresponding authors.   mentioned review papers, we performed iterative

        Action Spotting and                                    Sports Academic             Sports Commentary
                                        Sports Refereeing
           Recognition                                             Writing                     Generation
       Sports Action Quality                                                                 Sports Highlight
                                 Coaches &                  Researchers      Fans &
           Assessment                          Referees                                        Generation
                                 Educators                                   Media
                                                                                               Sports News
         Sports Tactics and
                                                                                                Generation
            Strategies
                                                                                           Sports Narratives and
          Game and Player                                                                      Storytelling
       Performance Prediction
                                                                                             Public Opinion
                                                                                            Analysis in Sports
         Sports Education
                                                                                            Sports Models and
                                Athletes & Trainers              The Sports Industry             Systems
       Exercise and Training
               Plans                                                                         Sports Management
       Sports Psychology and
              Behavior                        Large Models                                     Sports Tourism

          Sports Injury and
           Rehabilitation
                                                In Sports                                 Sports Talent Scouting


Figure 1: Large models have shown powerful applications across 6 sports stakeholder groups: athletes and trainers,
coaches and educators, referees, researchers, fans and social media, and the sports industry, enabling diverse tasks.

forward and backward searches to capture the lat-           erhage and Schoenfeld, 2021). Recent AI coaches
est advancements in the era of large models (Jan            powered by LLMs significantly facilitate the gener-
2020–July 2025). This process resulted in a final           ation of personalized training plans across a wide
collection of 241 core academic papers address-             spectrum of health conditions and fitness goals,
ing large models in sports. The detailed selection          ranging from general weight management (Saraç
methodology is provided in the Appendix A.                  et al., 2025) to chronic disease guidance (Onan
   We first systematically categorize and summa-            et al., 2025). As shown in Table 1, in the YourSkat-
rize existing applications of large models in sports        ingCoach dataset (Chen et al., 2024c), a fine-tuned
across 6 key groups (§2). Then, we review and con-          T5 model (Raffel et al., 2020) achieves a BLEU-4
duct an in-depth analysis of the relevant datasets          score of 0.27, while a vanilla Transformer (Vaswani
and benchmarks in sports (§3). Subsequently, we             et al., 2017) trained from scratch only reaches
discuss the current challenges in this field and, fi-       0.04 (Yeh et al., 2023). This highlights that LLMs
nally, outline the potential future directions (§4).        leverage pre-trained knowledge to address sports
                                                            data scarcity and excel at open-ended generation,
2     Large Model Applications in Sports                    outperforming traditional rule-based or smaller
                                                            deep learning models. Additionally, strategies like
The fast growth of large models has brought big             Retrieval-Augmented Generation (RAG) (Zhang
chances for their use in sports. As shown in Fig-           et al., 2025b) and agentic paradigms (Vahdati et al.,
ure 2, we categorize these applications into a tax-         2025) have been explored to enhance reliability
onomy with 6 stakeholder groups and 19 specific             and personalization. Common evaluation metrics
tasks. In this section, beyond merely listing exist-        include BLEU-4, METEOR, and ROUGE-L.
ing literature, we conduct a detailed analysis of           Sports Injury and Rehabilitation. Large mod-
the impact of large models on each task, focusing           els assist athletes and trainers throughout the en-
on defining the task, analyzing technical paradigms,        tire lifecycle of sports injury management, span-
and summarizing common evaluation metrics. For              ning prevention, diagnosis, and rehabilitation, with
comprehensive reviews of specific works associ-             applications expanding from providing preven-
ated with each task, see Appendix B.                        tive advice (Zhu et al., 2025) to aiding clinical
                                                            decision-making for surgical treatments (Saglam
2.1    Applications for Athletes and Trainers
                                                            et al., 2025). While LLMs possess the interdis-
Exercise and Training Plans. Large models help              ciplinary knowledge required for orthopedics and
athletes and trainers create exercise prescriptions,        rehabilitation (McBee et al., 2024), most current
translating sports science into practice to improve         applications rely on the direct deployment of pre-
performance (Phillips and Kennedy, 2012; Wack-              trained large models for Question Answering (QA)

                                      Exercise and Training Plans              E.g., GPTCoach (2025), ExpertAF (2025), MAAIG (2023)
                  Athletes and
                                      Sports Injury and Rehabilitation         E.g., PanelGPT (2023; 2024), GaLore (Zhu et al., 2025)
                  Trainers (§2.1)
                                      Sports Psychology and Behavior           E.g., cMABxLLM (2025a), Multisport YODA (2025), PHIA (2026)

                                      Action Spotting and Recognition          E.g., SV3.3B (2025), F-16 (2025e), ActionAtlas(2024), F³Set(2025)

                                      Sports Action Quality Assessment         E.g., FitnessAgent (2025b), LLM-FMS (Xing et al., 2025)

                  Coaches and         Sports Tactics and Strategies            E.g., TacticalGPT (2023), Smartboard (2024c), TacticExpert (2025)
                  Educators (§2.2)
                                      Game and Player Performance              E.g., RallyTemPose (Ibh et al., 2024), AI4Handball (Felice, 2024)
                                      Prediction

                                      Sports Education                         E.g., Sports Management (2023), Sports Science (2025), PE (2023)

                  Referees(§2.3)      Sports Refereeing                        E.g., X-VARS (Held et al., 2024, 2025)
Applications
and Tasks(§2)                         Sports Commentary Generation             E.g., MatchVoice (2024), AiCommentator (2024b), LiveCC (2025b)

                                      Sports Highlight Generation              E.g., DIAMOND (2025), SportSummarizer (Davids et al., 2025)

                                      Sports News Generation                   E.g., KES (2022), SNIL (2024a), BADGE (Chiang et al., 2024)
                  Fans and
                  Media (§2.4)
                                      Sports Narratives and Storytelling       E.g., Sportify (2024), SoccerSum (2024a), SportsBuddy (2025)

                                      Public Opinion Analysis in Sports        E.g., Aspect-Based Analysis (2025a), Few-Shot Pipeline (2024)

                                      Sports Models and Systems                E.g., Megan (2024), BleacherBot (2025), FineQuest (2025a)

                  Researchers(§2.5)   Sports Academic Writing                  E.g., Manuscript Generation (2023), Sample-Size Calculation(2023)

                                      Sports Management                        E.g., Finance (2024), Database (2024), Facilities Site (2025)
                  The Sports
                                      Sports Talent Scouting                   E.g., LLM+RAG(2025), Footyintel(2025), TwelveGPT Scout(2024)
                  Industry (§2.6)
                                      Sports Tourism                           E.g., AI-Powered ChatGPT (2025), Esports Tourism (2025)


                Figure 2: Taxonomy of applications, tasks, and approaches of large models in sports.

and classification. Deep technical integration re-                         ditional methods relied on specific deep learn-
mains limited, with only early exploration of effi-                        ing architectures trained from scratch, whereas
cient fine-tuning methods like GaLore (Zhao et al.,                        recent MLLMs leverage pre-training alignment
2024) to tailor models for sports medicine (Zhu                            for enhanced semantic understanding. As shown
et al., 2025). This indicates the field is in its in-                      in Table 1, on the SoccerNet-v2 action spot-
fancy, lacking unified evaluation metrics.                                 ting benchmark (Deliege et al., 2021), fine-tuned
Sports Psychology and Behavior. Sports psychol-                            Soccer-CLIP achieves a state-of-the-art 75.7% t-
ogy enhances athletes’ training performance and                            AmAP (Shin et al., 2025), slightly surpassing
mental well-being through behavioral interventions.                        specialized Transformers (73.1%) (Denize et al.,
Recent LLM applications range from general cog-                            2024) and highlighting the importance of pre-
nitive assessment (Zuccolotto, 2025) to targeted                           training methods. In contrast, relying solely on
interventions for specific behavioral issues (Ma-                          language-centric LLMs through textual commen-
sur et al., 2025). Recent advances move beyond                             tary prompts yields significantly lower results
text generation by integrating multimodal physio-                          (60.8%) (Chakraborty et al., 2025), underscor-
logical data from wearable sensors—such as heart                           ing the necessity of fine-grained visual alignment
rate and IMU signals—to deliver personalized in-                           rather than merely injecting textualized visual in-
terventions (Imran et al., 2024; Merrill et al., 2026).                    formation. Common metrics include mAP, top-1
However, task definitions remain ambiguous, and                            accuracy, and F1 score.
the area lacks standardized benchmarks, requiring
further exploration.                                                       Sports Action Quality Assessment. Sports Ac-
                                                                           tion Quality Assessment (AQA) quantifies the ex-
2.2   Applications for Coaches and Educators                               ecution of athletic movements for coaching and
Action Spotting and Recognition. Action spot-                              officiating (Zhou et al., 2024; Zhao et al., 2025).
ting and recognition in sports involves temporally                         Methodologies have evolved from simple regres-
localizing and classifying fine-grained player move-                       sion to fine-tuning MLLMs for personalized eval-
ments or events to provide reliable match facts for                        uation (Dibenedetto et al., 2025) and developing
downstream analytics (Zhao et al., 2025). Tra-                             unified agents (Tang et al., 2025b). On the FineFS

 Dataset                            Model                         Architecture                  Paradigm            Metric       Performance
                                                        Exercise and Training Plans
                                MAAIG (2023)                  T5 (pretrained) (2020)             fine-tuning                        0.27
 YourSkatingCoach (2024c)                                                                                           BLEU-4
                              Transformer (2017)               vanilla Transformer           train from scratch                     0.04
                                                      Action Spotting and Recognition
                             Soccer-CLIP (2025)                   CLIP (2021)                    fine-tuning                        75.7
 SoccerNet-v2 (2021)         COMEDIAN (2024)              spatiotemporal Transformer         train from scratch     t-AmAP          73.1
                             Llama 3.1-8B (2024)        LLM w/ textual commentary (2025)           few-shot                         60.8
                                                      Sports Action Quality Assessment
                            Beats-to-Scores (2025a)   Video-Audio (V-A) fusion Transformer   train from scratch                     0.88
 FineFS (2023)                InternVL2 (2024d)          InternViT + MLP + InternLM2             fine-tuning      Spearman’s ρ      0.86
                             Qwen2-VL (2024a)                 ViT + MLP + Qwen2                  fine-tuning                        0.75
                                                      Sports Commentary Generation
                              MatchVoice (2024)        ViT + Aggregator & MLP + Llama 3          fine-tuning                        38.42
                            SoccerComment (2025d)            MLLM + memory unit                  fine-tuning                        36.58
 SoccerNet-Caption (2023)                                                                                            CIDEr
                              SN-Caption (2023)           encoder-decoder Transformer        train from scratch                     23.74
                             Video-LLaMA (2023)        V-A encoder + Q-Former + LLaMA             zero-shot                         3.44


            Table 1: Quantitative comparison of modeling paradigms across 4 representative sports tasks.

benchmark (Ji et al., 2023) (see Table 1), special-                      Methodologies have advanced from BERT-based
ized small-scale Transformers currently outperform                       specific action forecasting (Ibh et al., 2024) to
general MLLMs (0.88 versus 0.86 Spearman’s ρ)                            LLM-driven approaches that integrate diverse data
by explicitly aligning audio-visual features (Wang                       sources for more holistic and interpretable predic-
et al., 2025a). This indicates that high-precision                       tions (Bhatnagar and Bhatnagar, 2025). Common
scoring still depends on domain-specific traditional                     metrics include accuracy and F1 score.
structural designs. Moreover, architectural choices                      Sports Education. Recent applications of large
within MLLMs remain pivotal, as seen in models                           models in sports education have demonstrated their
like InternVL2 (Chen et al., 2024d) and Qwen2-                           versatility for educators and teachers. Current re-
VL (Wang et al., 2024a); model design and training                       search primarily uses general-purpose LLMs to
details can lead to noticeably different performance                     generate and analyze pedagogical data and con-
on this task. Common metrics include Spearman’s                          tent (Zhang and Liu, 2024; Gao et al., 2025b). How-
rank correlation, mean square error, and accuracy.                       ever, a gap exists in high-level applications. Pro-
Sports Tactics and Strategies. Sports tactics and                        fessional athlete guidance, in particular, demands
strategy analysis models on-field interactions to ex-                    deep domain-specific expertise that general mod-
tract actionable strategic patterns using large mod-                     els often lack, presenting a promising direction for
els (Caron and Müller, 2023). Current method-                            exploration.
ologies employ large model-based frameworks for
tactical analysis and visualization (processing struc-                   2.3     Applications for Referees
tured and unstructured data) (Janssens et al., 2024;                     Sports Refereeing. Large models improve sports
Michielssen et al., 2024), and tactical exploration                      refereeing by supporting decision-making and en-
and design (Liu et al., 2024c). Technically, current                     hancing fairness and transparency. Key tasks
research mainly relies on prompt engineering with                        include QA, captioning, and action recognition.
pre-trained large models, rather than extensive post-                    For example, X-VARS (Held et al., 2024) uses
training, due to the scarcity of high-quality tactical                   QLoRA (Dettmers et al., 2023) fine-tuning on
datasets. This limits the depth of tactical discovery                    MLLMs to accurately understand video content
to the capabilities of the frozen base model, indicat-                   while following soccer rules, representing the first
ing that the field is still nascent and requires future                  step toward explainable LLMs for refereeing.
exploration to address these data and methodologi-
cal constraints.                                                         2.4     Applications for Fans and Social Media
Game and Player Performance Prediction.                                  Sports Commentary Generation. Sports com-
Game and player performance prediction utilizes                          mentary generation creates natural-language narra-
historical, contextual, and multimodal data to                           tives that integrate factual event descriptions, tac-
forecast match outcomes and individual behav-                            tical analysis, and emotionally resonant insights,
iors, thereby providing valuable insights for strate-                    setting it apart from standard video captioning (Ge
gic planning and preparation (Xia et al., 2024b).                        et al., 2024). Recent methods have advanced

from end-to-end fine-tuning of MLLMs for bet-            ized narratives for social media (Sarkhoosh et al.,
ter temporal alignment and coherence (Rao et al.,        2024a; Lin et al., 2025). While LLMs excel at
2024; Wang and Yoshinaga, 2024) to agentic frame-        crafting narratives, they often struggle with the in-
works that dynamically adapt by prompting LLMs           tricacies of specific sports domains. To address this,
with key events and tracking data (Andrews et al.,       meticulous prompt engineering is crucial to prevent
2024b; Vijayakumar et al., 2025). As shown               factual inaccuracies and enhance personalization
in Table 1, in this semantic-rich task, adapted          and engagement. Additionally, the field urgently
MLLM architectures like MatchVoice (CIDEr:               needs unified evaluation metrics to effectively as-
38.42) (Rao et al., 2024) decisively outperform tra-     sess narrative quality.
ditional encoder-decoder models (23.74) (Mkhal-          Public Opinion Analysis in Sports. Public opin-
lati et al., 2023) due to temporal aggregators that      ion and sentiment analysis in sports involves de-
handle long-form narratives. Conversely, the near-       tecting, classifying, and measuring public attitudes
failure of zero-shot Video-LLaMA (3.44) (Zhang           toward sporting events or related issues. How-
et al., 2023) confirms that practical utility requires   ever, achieving high accuracy in sports sentiment
domain-specific fine-tuning or RAG (Li et al.,           analysis is challenging due to the complexity of
2025d) to bridge the linguistic gap between raw          sport-specific contexts. Recent works have em-
visual signals and professional terminology. Key         ployed strategies such as fine-tuning on sports cor-
metrics include METEOR, ROUGE-L, and CIDEr.              pora (Qian et al., 2025a) and inference-time tech-
Sports Highlight Generation. Sports highlight            niques like in-context learning and CoT prompt-
generation aims to automatically identify and com-       ing (Rauchegger et al., 2024). Yet, current research
pile significant match moments into concise sum-         is mostly limited to small-scale analyses. Scaling
maries for social media. Existing approaches typi-       these approaches to larger datasets is a crucial fu-
cally employ hybrid frameworks combining com-            ture direction to establish the generalizability and
puter vision and LLMs to perform sub-tasks like          practical significance of the findings. Common
key frame extraction, event localization, video clip-    evaluation metrics include accuracy and F1 score.
ping, and captioning (Lee et al., 2020; Midoglu          Sports Models and Systems. Unlike task-specific
et al., 2024). However, the field faces ambiguous        research, work on sports models and systems tar-
definitions and variance in practical applications,      gets general-purpose infrastructures. These in-
requiring future research to clarify task boundaries     clude: (1) sports-related chatbots and models that
and standardize protocols.                               utilize dialogue state tracking (Song et al., 2025b),
Sports News Generation. Sports news genera-              domain-specific fine-tuning (Rao et al., 2025b), and
tion automatically produces factual match reports        multi-agent frameworks to coordinate specialized
in a standard journalistic style, summarizing key        reasoning (Rao et al., 2025a) and knowledge graph
outcomes, events, and statistics. Existing tech-         integration (Chen et al., 2025a); and (2) search
niques primarily rely on comprehensive frame-            engines and retrieval systems that employ RAG
works powered by large models. Recent advances           architectures and offline query understanding to
include knowledge retrieval (Wang et al., 2022), in-     ground LLM outputs in verified sports facts (Karat
context learning (Cheng et al., 2024a), and Chain-       et al., 2025; Strand et al., 2024b) and facilitate fine-
of-Thought (CoT) prompting (Chiang et al., 2024)         grained video retrieval (Gupta et al., 2025).
to enhance quality. Notably, specialized meth-
ods like Tree-of-Report address table-to-text chal-      2.5   Applications for Researchers
lenges, ensuring accurate conversion of structured       Sports Academic Writing. Sports academic writ-
data into coherent narratives (Chiang et al., 2025).     ing entails crafting and refining scholarly content
Common metrics include ROUGE-L, F1 score, and            in fields like sports science and medicine. The ad-
LLM-based metrics.                                       vent of LLMs like ChatGPT has revolutionized this
Sports Narratives and Storytelling. Sports nar-          area, shifting the writing process from traditional
ratives and storytelling aim to create long-form,        manual methods to AI-assisted collaboration. Cur-
multimodal stories that combine match events with        rent LLMs excel at generating structured text, such
contextual details to engage fans. Current work          as research outlines and abstract summaries (Latzel
typically inputs keyframe information, commenta-         and Glauner, 2024). However, their reliability for
tor narration, and other relevant data into LLMs to      scientific accuracy is undermined by model halluci-
generate engaging tactical analyses and personal-        nations, which often compromise factual integrity

and calculation precision (Methnani et al., 2023;        Benchmark              Sports     Modal   # Video # QA
Dergaa et al., 2023). Thus, while these models           BIG-bench-SU (2023) SC, BK, etc.     text       -   986
can be efficient writing partners, their outputs need    SportQA (2024a)      TN, AF, etc.    text       -  70592
                                                         SPORTU (2025)        BB, IH, etc. video, text 1701 12948
thorough human verification and cautious use.            Sports-3K-QA (2025b) 49 Sports video, text 412      1174
                                                         FSBench (2025a)          FS       video, text 783   4000
2.6    Applications for the Sports Industry              FBBench (2025b)         BM        video, text 2563 2563
                                                         Gym-QA (2025a)           GY       video, text 6031 27469
Sports Management. Large models are gaining
                                                         Diving-QA (2025a)        DV       video, text ∼100 1055
traction in sports management, covering areas like       Sports-QA (2026a)   GY, VB, etc. video, text 5967 94073
financial, database, and facility management. Un-
like traditional tools, large models excel at process-   Table 2: Overview of specialized sports understanding
ing both structured and unstructured data, such as       benchmarks related to large models. Sports abbrevia-
PDF reports and long interview transcripts (Mer-         tions are listed in Table 6.
ilehto, 2024; Haghparast et al., 2025). However,         of large models in various sports contexts, cover-
empirical research in this domain is still limited       ing the 6 stakeholder groups and 19 tasks outlined
and requires further exploration.                        in Section 2. These datasets offer detailed anno-
Sports Talent Scouting. Sports talent scouting           tations and evaluation metrics, facilitating model
is vital for clubs to identify, evaluate, and predict    training, fine-tuning, and performance assessment.
player potential, thus building successful teams.        They bridge the gap between the general capabil-
Large models, capable of processing vast data,           ities of large models and real-world sports appli-
can make this process more objective and data-           cations, enabling customized system development,
driven (Mateus et al., 2024). Recent research has        reproducible evaluation, and advancing research on
used RAG to search unstructured data, speeding up        model deployment. Further details are provided in
football talent scouting (Raskar et al., 2025; Mar-      the Appendix C.1, and Tables 3 and 4.
tire and Ragazzi, 2025). Yet, there is still much        Sports Understanding Datasets. Sports are fast-
room to define and expand this task to other sports.     paced, diverse, and strategically complex, pre-
Sports Tourism. Sports tourism integrates travel         senting unique challenges for large models (Xia
services with athletic activities and major events,      et al., 2024a). To enhance models’ comprehension
enriching the experiences of fans and participants.      and reasoning in sports contexts, researchers have
In this realm, large models play key roles, such as      developed sports understanding datasets. These
analyzing tourism trends and enhancing commu-            datasets fall into two main categories: (1) datasets
nity engagement (Yenisoy and Silik, 2025). This          specifically for sports understanding, with Table 2
shift transforms traditional, static travel planning     providing an overview of relevant benchmarks; and
into a dynamic, real-time interactive experience.        (2) general video understanding datasets contain-
Nevertheless, current models encounter several           ing sports content, covering tasks like video cap-
challenges, including privacy and data security con-     tioning (Wang et al., 2024b), multi-view under-
cerns, as well as managing fan expectations and          standing (Grauman et al., 2024), and fine-grained
trust (Memon et al., 2025). Tackling these issues        analysis (Liu et al., 2024b). More details are in the
will be essential for future advancements.               Appendix C.2 and Table 5.
3     Datasets for Large Models in Sports                3.2   Comprehensive Analysis
In this section, we first categorize the landscape of    Dataset Distribution by Sport Type. As illus-
sports datasets for large models into two main types     trated in Figure 3a, the availability of datasets is no-
based on their design objectives: task-specific          tably skewed toward popular invasion team sports
datasets and sports understanding datasets. We           (e.g., soccer leading with 74 datasets), racket and
then conduct a comprehensive multi-dimensional           table sports, and bat-and-ball sports. Conversely,
analysis of their dataset distributions across vari-     individual disciplines such as cycling and boxing
ous facets to identify key trends and research gaps.     remain underrepresented with only a single dataset
More details are provided in the Appendix C.             each, highlighting a significant coverage imbal-
                                                         ance. Furthermore, the prevalence of fitness-related
3.1    Landscape and Categorization                      datasets (21) and the emergence of esports datasets
Task-Specific Datasets. Task-specific datasets           (3) reflect the growing scholarly interest in these
are created to support the practical applications        evolving domains.

80
     74                                                                                                    CMT           HLG
                                               Invasion Team Sports                                        20%           4%
                                                                                                                               NSG
70                                                                                                                                            NAR 3%
                                               Racket & Table Sports                 REF 2%                                    6%
                                                                                                                                                                    Text       Video                  Industry
                                               Artistic/Judged Sports              EDU 1%                                                      OPI 2%
60
                                               Bat-and-Ball Sports
                                                                                                                                                                    Audio      Image
                                                                                              AQA                                                                   Skeleton   IMU                    Researcher
50                                             Net/Wall (non-racket)                           4%
                                               Aquatics                                       PRD                Total
                                                                                              4%                                                                                                         Referee
40                                             Athletics                                                          160                  MOD
                                               Combat Sports                                  TAC                                      18%
30                                                                                            5%                                                              Fan
          25                                   Cycling
20
                                               Climbing                                             ACT
                                                                                                    9%                                                                                   Coach
               12
                    10 9
10                         7   7   7   7   6                                                                                            WRI 1%
                                               5   4   4                                                           PLA
                                                           2   2   1   1   1   1                                                       MAN 3%                                        Athlete
                                                                                                                   13%
0                                                                                             PSY 2%                                 TSC 3%
                                                                                                  INJ 3%                                                150                    100               50                0

               (a) Analysis of sports types                                         (b) Analysis of application distribution                              (c) Analysis of modality composition
          Figure 3: Data analysis from 3 different perspectives. Sports and tasks abbreviations are listed in Table 6.

Dataset Distribution by Application. Analysis of                                                                     oriented datasets (21.5%), such as action recog-
the 6 stakeholder groups (Figure 3b) reveals that                                                                    nition and game prediction, benefit from large mod-
data representation is robust for athletes, coaches,                                                                 els’ ability to capture spatio-temporal contexts—a
and fans, aligning with the commercial popular-                                                                      notable improvement over traditional methods’ han-
ity of these segments. Tasks such as sports com-                                                                     dling of complex multimodal inputs. Conversely,
mentary generation, exercise prescription, and ac-                                                                   generative tasks dominate the landscape (78.5%),
tion recognition have garnered substantial attention.                                                                spanning from descriptive applications like com-
In contrast, data for referees, sports researchers,                                                                  mentary generation to reasoning-intensive tactical
and the sports industry remain scarce, with referee-                                                                 synthesis. This transition underscores a paradigm
relevant datasets accounting for a mere 2%. This                                                                     shift in sports AI: moving beyond simple categori-
disparity underscores an urgent need to develop spe-                                                                 cal labeling toward open-ended synthesis and logi-
cialized datasets to bridge these application gaps.                                                                  cal reasoning facilitated by large models.
Dataset Distribution by Modality. In the era of
large-scale models, video and text remain the dom-                                                                   4         Discussion
inant modalities (Figure 3c), while audio-centric                                                                    In the preceding sections, we have examined the
studies are beginning to demonstrate their signif-                                                                   landscape of large models in sports and their emerg-
icance (Xie et al., 2025). However, specialized                                                                      ing capabilities across a range of stakeholders.
modalities such as IMU sensor data and skeletal                                                                      Building upon these insights, this discussion dis-
poses are relatively rare and primarily confined to                                                                  tills the key barriers to practical deployment and
athlete-focused motion analysis. Expanding the di-                                                                   outlines promising directions for future research.
versity of these less common modalities is essential
to strengthening the cross-modal reasoning capa-                                                                     4.1        Challenges
bilities of MLLMs in complex sports scenarios.
                                                                                                                     Despite rapid progress, existing large models in
Dataset Distribution by Annotation Source.                                                                           sports still encounter 4 fundamental challenges that
Based on Table 5, we categorized the datasets by                                                                     hinder robust and trustworthy real-world adoption.
their annotation origin (automatic, manual, and                                                                      Bias, Fairness, and Privacy. Current sports
expert). While manual annotation remains the stan-                                                                   datasets are heavily skewed toward a small set
dard to minimize noise, a critical deficit exists in                                                                 of popular sports such as soccer and basket-
expert-level labels. This is particularly evident                                                                    ball (Deliege et al., 2021; Xi et al., 2025b), leaving
in general datasets, where expert annotation ac-                                                                     many less popular sports largely underrepresented.
counts for only 6%, compared to 41% in special-                                                                      Moreover, existing research disproportionately fo-
ized sports understanding benchmarks. This lack                                                                      cuses on data from elite, mainstream competitions,
of high-quality, professional-grade labels poses a                                                                   while settings such as the Paralympics, youth de-
key bottleneck for the fine-tuning and reliability of                                                                velopment programs, and school sports remain un-
models intended for elite-level sports analysis.                                                                     derexplored. Current datasets and models also pre-
Dataset Distribution by Modeling Paradigm.                                                                           dominantly focus on men’s sports, while women’s
Sports datasets can be categorized based on                                                                          leagues and competitions remain substantially un-
their supported tasks, falling into two paradigms:                                                                   derrepresented (Biester, 2025). These biases may
discriminative and generative. Discriminative-                                                                       lead to unfair model behaviors and limit generaliza-

tion across diverse sporting contexts (Dergaa et al.,     by integrating advanced technical safeguards into
2023; Papini et al., 2025a).                              model development. Key directions include imple-
Real-Time and High-FPS Understanding. Sports              menting rigorous data balancing and cleaning (Bai
applications such as live officiating and broadcast       et al., 2022) alongside sport-specific alignment via
commentary are highly latency-sensitive, yet cur-         Reinforcement Learning from Human Feedback
rent Video LLMs still incur substantial inference         (RLHF) to minimize bias (Yu et al., 2024; Gallegos
overhead (You et al., 2025), limiting their use in        et al., 2024).
time-critical workflows. Moreover, long-video un-         Streaming and Long Video Mechanisms. Fu-
derstanding remains difficult: sports broadcasts          ture work should better handle sports’ temporal
often last for hours and demand sustained tempo-          demands. For low latency, explore streaming infer-
ral reasoning over extended contexts (Zou et al.,         ence with more efficient KV-cache and attention
2024). Finally, most generic video pipelines are          mechanisms (Chen et al., 2024a; Ding et al., 2025;
not designed for high-frame-rate inputs. In sports,       Xu et al., 2026). For long matches, adapt long-
decisive cues (e.g., ball contact, offside timing, foul   video modeling via memory, parallelism, and to-
initiation) can unfold within milliseconds; aggres-       ken compression, or architectures like Mamba (Ren
sive temporal downsampling removes these fine-            et al., 2024; You et al., 2025; Chen et al., 2025c;
grained dynamics, degrading event localization and        Wang et al., 2025d). For high-FPS events, develop
rule-level judgments (Li et al., 2025e).                  vision backbones that support dense frames without
Hallucination and Interpretability. In practical          losing fine-grained dynamics (Li et al., 2025e).
sports workflows, stakeholders require explana-           Knowledge Grounding and Tool Use. Future
tions that directly support decisions, rather than        work should improve factual reliability via ex-
descriptive summaries. For example, coaches and           plicit retrieval from structured knowledge (e.g.,
analysts need to identify actionable causes and de-       RAG) (Strand et al., 2024a; Sepasdar et al., 2024b),
tailed explanations, which remains challenging for        grounding claims in visual evidence (Xia et al.,
current black-box models (Mersha et al., 2024).           2026), and producing explicit rationales (Held
Meanwhile, hallucinations in sports often invent          et al., 2024). Tool-enabled models that query live
key events, actors, or causal links, producing plausi-    databases, rule engines, or match-tracking APIs
ble narratives that can directly mislead downstream       can further make outputs verifiable and logically
decisions. Such errors are especially harmful in          consistent (Rao et al., 2025a).
high-stakes settings as they can quickly erode user       In-the-Wild Evaluation and Edge Deployment.
trust (Qiu, 2024; Held et al., 2024).                     Future work should prioritize practical deployment
Practicability and Real-World Deployment. Re-             by developing ecologically valid, workflow- and
cent research still falls short of real sports work-      latency-aware in-the-wild benchmarks that stress-
flows in terms of ecological validity. Although           test models under real sports conditions (Wang
models can perform well on curated clips, they            et al., 2024d; Bandraupalli et al., 2025). In parallel,
often break down in the wild due to heavy occlu-          enabling on-device inference requires efficiency
sion, shifting camera viewpoints, and low-quality         advances such as quantization (Zhu et al., 2024b;
footage common in sports scenarios (Niu et al.,           Lin et al., 2024b), knowledge distillation (Xu et al.,
2025). At the same time, real-world deployment            2024a), and mobile (M)LLMs (Lu et al., 2024;
remains largely underexplored: practical setups           Van Nguyen et al., 2025) to support local analysis
such as deploying models on the sidelines or on           on wearables or mobile platforms.
edge devices like wearables and drone cameras
remain challenging and are rarely validated in real-      5   Conclusion
world settings (Koh et al., 2021; Bandraupalli et al.,
2025).                                                    This survey reviews the emerging landscape of
                                                          large models in sports, establishing a structured
4.2   Future Directions                                   taxonomy that spans 6 stakeholder groups. We pro-
Building on the challenges discussed above, we            vide a deep analysis of relevant datasets, and high-
outline 4 future directions to advance large models       light fundamental challenges. By consolidating
in sports toward robust real-world use.                   these disparate research efforts, we aim to estab-
Trustworthy Sport AI. Future research should              lish a solid framework for future exploration. We
address these ethical and reliability challenges          hope this work serves as a foundation for advancing

large-model-driven sports intelligence and provides            physical therapy and rehabilitation. Saudi Journal of
a practical resource for research and development.             Sports Medicine, 23(2):61–62.

                                                             Samir Akrimi, Leon Schwensfeier, Peter Düking,
Limitations                                                    Thorsten Kreutz, and Christian Brinkmann. 2025.
                                                               Chatgpt-4o-generated exercise plans for patients with
Although this survey strives to provide a compre-              type 2 diabetes mellitus—assessment of their safety
hensive overview of large models in sports, several            and other quality criteria by coaching experts. Sports,
limitations remain. Firstly, given the rapid devel-            13(4):92.
opment of this field, our survey may not be able to
                                                             Nash Anderson, Daniel L Belavy, Stephen M Perle,
timely reflect the latest progress before and after the        Sharief Hendricks, Luiz Hespanhol, Evert Verhagen,
survey. Secondly, our literature selection primar-             and Aamir R Memon. 2023. Ai did not write this
ily follows standard protocols focused on English-             manuscript, or did it? can we trick the ai text detector
language publications. This may naturally limit the            into generated texts? the potential future of chat-
                                                               gpt and ai in sports & exercise medicine manuscript
coverage of domestic research in other regions or
                                                               generation.
studies published in other languages. Thirdly, our
analysis objectively reflects the current research           Peter Andrews, Oda Elise Nordberg, Njål Borch, Frode
imbalance in the field, which is heavily skewed                Guribye, and Morten Fjeld. 2024a. Designing for
                                                               automated sports commentary systems. In Proceed-
toward a few dominant sports. Consequently, this               ings of the 2024 ACM International Conference on
leads to a lack of in-depth coverage for underrep-             Interactive Media Experiences, pages 75–93.
resented or niche sporting scenarios in our survey.
Fourthly, as some studies span multiple application          Peter Andrews, Oda Elise Nordberg, Stephanie Zu-
                                                               bicueta Portales, Njål Borch, Frode Guribye,
domains, minor overlaps are inevitable; we catego-             Kazuyuki Fujita, and Morten Fjeld. 2024b. Aicom-
rize each work based on its primary research focus             mentator: A multimodal conversational agent for
while cross-referencing related sections when ap-              embedded visualization in football viewing. In Pro-
propriate. Finally, our analysis primarily centers             ceedings of the 29th International Conference on
                                                               Intelligent User Interfaces, pages 14–34.
on academic research, and the discussion of com-
mercial systems or industrial applications remains           Davide Anguita, Alessandro Ghio, Luca Oneto, Xavier
limited. Despite these limitations, this survey pro-           Parra, Jorge Luis Reyes-Ortiz, and 1 others. 2013. A
vides a valuable and timely overview of the field,             public domain dataset for human activity recognition
                                                               using smartphones. In Esann, volume 3, pages 3–4.
offering a solid reference for subsequent research
and development.                                             Anthropic. 2024. Claude 3 opus model card. https:
                                                               //www.anthropic.com/claude-3-model-card.
Acknowledgments                                                Accessed: October 5, 2025.

We thank all reviewers for their insightful com-             Anthropic. 2025. Claude 3.5 sonnet. https://ww
ments and suggestions. This work was partially                 w.anthropic.com/news/claude-3-5-sonnet.
                                                               Accessed: October 5, 2025.
supported by the Beijing Natural Science Founda-
tion (No. L233008).                                          Metin Argan and Halime Dinç. 2025. Investigating the
                                                              factors influencing adoption intentions of chatgpt for
                                                              sport events. SPORMETRE Beden Eğitimi ve Spor
References                                                    Bilimleri Dergisi, 23(2):77–97.

Marah Abdin, Jyoti Aneja, Hany Awadalla, Ahmed               Kumar Ashutosh, Tushar Nagarajan, Georgios Pavlakos,
 Awadallah, Ammar Ahmad Awan, Nguyen Bach,                     Kris Kitani, and Kristen Grauman. 2025. Expertaf:
 Amit Bahree, Arash Bakhtiari, Jianmin Bao, Harkirat           Expert actionable feedback from video. In Proceed-
 Behl, and 1 others. 2024. Phi-3 technical report: A           ings of the Computer Vision and Pattern Recognition
 highly capable language model locally on your phone.          Conference, pages 13582–13594.
 arXiv preprint arXiv:2404.14219.
                                                             Yuntao Bai, Saurav Kadavath, Sandipan Kundu,
Josh Achiam, Steven Adler, Sandhini Agarwal, Lama              Amanda Askell, Jackson Kernion, Andy Jones, Anna
  Ahmad, Ilge Akkaya, Florencia Leoni Aleman,                  Chen, Anna Goldie, Azalia Mirhoseini, Cameron
  Diogo Almeida, Janko Altenschmidt, Sam Altman,               McKinnon, and 1 others. 2022. Constitutional ai:
  Shyamal Anadkat, and 1 others. 2023. Gpt-4 techni-           Harmlessness from ai feedback. arXiv preprint
  cal report. arXiv preprint arXiv:2303.08774.                 arXiv:2212.08073.

Mohammad Ahsan. 2023. Chatbot generative pre-                Kar-Weng Ban, John See, Junaidi Abdullah, and
 trained transformer and artificial intelligence in sports     Yuen Peng Loh. 2022. Badmintondb: A badminton

  dataset for player-specific match analysis and predic-   Rory Bunker and Teo Susnjak. 2022. The application
  tion. In Proceedings of the 5th international ACM          of machine learning techniques for predicting match
  workshop on multimedia content analysis in sports,         results in team sport: A review. Journal of Artificial
  pages 47–54.                                               Intelligence Research, 73:1285–1322.
Srihari Bandraupalli, Mihir Gajera, Ali Asgar Saifee,      Kanat CANUZAKOV, Ciparkül ABDIRAHMANOVA,
   and Anupam Parwar. 2025. Vlms-in-the-wild: Bridg-         Bilal DEMİRHAN, and 1 others. 2025. Digital
   ing the gap between academic benchmarks and enter-        coaches: an alternative to expert coaches for men’s
   prise reality. In 2025 5th International Conference       fitness goals.
   on AI-ML-Systems (AIMLSystems), pages 299–311.
   IEEE.                                                   Matthew Caron and Oliver Müller. 2023. Tacticalgpt:
                                                            uncovering the potential of llms for predicting tacti-
Sameena Banu and 1 others. 2025. Survey paper on ai         cal decisions in professional football. In StatsBomb
  based sports highlight generation for social media.       Conference, pages 1–11.
  Journal of Scientific Research and Technology, pages
  30–38.                                                   Timothy Gustavo Cavazzotto, Diego Bessa Dantas, and
                                                             Marcos Roberto Queiroga. 2024. Chatgpt and ex-
Aaron Baughman, Eduardo Morales, Rahul Agarwal,              ercise prescription: Human vs. machine or human
  Gozde Akay, Rogerio Feris, Tony Johnson, Stephen           plus machine? Journal of Sport and Health Science,
  Hammer, and Leonid Karlinsky. 2024. Large scale            13(5):661–662.
  generative ai text applied to sports and music. In
  Proceedings of the 30th ACM SIGKDD Conference            Ritabrata Chakraborty, Rajatsubhra Chakraborty, Avi-
  on Knowledge Discovery and Data Mining, pages              jit Dasgupta, and Sandeep Chaurasia. 2025. Do we
  4784–4792.                                                 need large vlms for spotting soccer actions? In The
                                                             14th International Joint Conference on Natural Lan-
Mohit Bhatnagar and Manya Bhatnagar. 2025. Analyz-
                                                             guage Processing and The 4th Conference of the Asia-
 ing key factors influencing ipl cricket scores using
                                                             Pacific Chapter of the Association for Computational
 explainability and multimodal data. Journal of Quan-
                                                             Linguistics, pages 59–65.
 titative Analysis in Sports, 21(3):253–267.
Laura Biester. 2025. Sports and women’s sports: Gen-       S Chan Chang, R Walmsley, J Gershuny, T Harms,
  der bias in text generation with olympic data. In          E Thomas, K Milton, P Kelly, C Foster, A Wong,
  Proceedings of the 2025 Conference of the Nations of       N Gray, and 1 others. 2021. Capture-24: Activity
  the Americas Chapter of the Association for Compu-         tracker dataset for human activity recognition.
  tational Linguistics: Human Language Technologies
                                                           Shu-Hao Chang, Su-Yen Chen, and Chin-Han Chang.
  (Volume 2: Short Papers), pages 195–205.
                                                             2025. Exploring opportunities and challenges toward
Sidney Black, Stella Biderman, Eric Hallahan, Quentin        chatgpt for inclusion in sport education. Journal
  Anthony, Leo Gao, Laurence Golding, Horace He,             of Hospitality, Leisure, Sport & Tourism Education,
   Connor Leahy, Kyle McDonell, Jason Phang, and             37:100572.
  1 others. 2022. Gpt-neox-20b: An open-source au-
   toregressive language model. In Proceedings of Big-     Haodong Chen, Haojian Huang, Xinxiang Yin, and
  Science Episode# 5–Workshop on Challenges & Per-           Dian Shao. 2025a. Finequest: Adaptive knowledge-
   spectives in Creating Large Language Models, pages        assisted sports video understanding via agent-of-
   95–136.                                                   thoughts reasoning. In Proceedings of the 33rd ACM
                                                             International Conference on Multimedia, pages 2909–
Chris Brogly, Saif Rjaibi, Charlotte Liang, Erica Lam,       2918.
  Edward Wang, Sarah Paleczny, Adam Levitan, and
  Michael D Cusimano. 2025. Evaluation of the              Joya Chen, Zhaoyang Lv, Shiwei Wu, Kevin Qinghong
  phi-3-mini slm for identification of texts related to      Lin, Chenan Song, Difei Gao, Jia-Wei Liu, Ziteng
  medicine, health, and sports injuries. In 2025 IEEE        Gao, Dongxing Mao, and Mike Zheng Shou. 2024a.
  4th International Conference on Computing and Ma-          Videollm-online: Online video large language
  chine Intelligence (ICMI), pages 1–5. IEEE.                model for streaming video. In Proceedings of the
                                                             IEEE/CVF Conference on Computer Vision and Pat-
Tom Brown, Benjamin Mann, Nick Ryder, Melanie                tern Recognition, pages 18407–18418.
  Subbiah, Jared D Kaplan, Prafulla Dhariwal, Arvind
  Neelakantan, Pranav Shyam, Girish Sastry, Amanda         Joya Chen, Zhaoyang Lv, Shiwei Wu, Kevin Qinghong
  Askell, and 1 others. 2020. Language models are            Lin, Chenan Song, Difei Gao, Jia-Wei Liu, Ziteng
  few-shot learners. Advances in neural information          Gao, Dongxing Mao, and Mike Zheng Shou. 2024b.
  processing systems, 33:1877–1901.                          Videollm-online: Online video large language
                                                             model for streaming video. In Proceedings of the
Enya Bullard, Nibraas Khan, and Nilanjan Sarkar. 2025.       IEEE/CVF Conference on Computer Vision and Pat-
  Enhancing athletic performance through ai: An it-          tern Recognition, pages 18407–18418.
  erative prompt engineering approach for llm-based
  coaching feedback. In International Conference           Joya Chen, Ziyun Zeng, Yiqi Lin, Wei Li, Zejun Ma,
  on Human-Computer Interaction, pages 251–255.              and Mike Zheng Shou. 2025b. Livecc: Learning
  Springer.                                                  video llm with streaming speech transcription at scale.

  In Proceedings of the Computer Vision and Pattern        Wei-Lin Chiang, Zhuohan Li, Ziqing Lin, Ying Sheng,
  Recognition Conference, pages 29083–29095.                 Zhanghao Wu, Hao Zhang, Lianmin Zheng, Siyuan
                                                             Zhuang, Yonghao Zhuang, Joseph E Gonzalez, and
Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan,           1 others. 2023. Vicuna: An open-source chatbot
 Henrique Ponde De Oliveira Pinto, Jared Kaplan,             impressing gpt-4 with 90%* chatgpt quality. See
 Harri Edwards, Yuri Burda, Nicholas Joseph, Greg            https://vicuna. lmsys. org (accessed 14 April 2023),
 Brockman, and 1 others. 2021. Evaluating large              2(3):6.
 language models trained on code. arXiv preprint
 arXiv:2107.03374.                                         Mark Connor and Michael O’Neill. 2023. Large lan-
                                                            guage models in sport science & medicine: Oppor-
Wei-Yi Chen, Yi-Ling Lin, Yu-An Su, Wei-Hsin Yeh,           tunities, risks and considerations. arXiv preprint
 and Lun-Wei Ku. 2024c. Yourskatingcoach: A figure          arXiv:2305.03851.
 skating video benchmark for fine-grained element
 analysis. arXiv preprint arXiv:2410.20427.                Alec Cook and Oktay Karakuş. 2024.             Llm-
                                                             commentator: Novel fine-tuning strategies of large
Yukang Chen, Fuzhao Xue, Dacheng Li, Qinghao                 language models for automatic commentary gener-
  Hu, Ligeng Zhu, Xiuyu Li, Yunhao Fang, Haotian             ation using football event data. Knowledge-Based
  Tang, Shang Yang, Zhijian Liu, and 1 others. 2025c.        Systems, 300:112219.
  Longvila: Scaling long-context visual language mod-      Justin Cosentino, Anastasiya Belyaeva, Xin Liu, Zhun
  els for long videos. In The Thirteenth International       Yang, Yun Liu, Shyam A Tailor, Tim Althoff, John B
  Conference on Learning Representations.                     Hernandez, Yossi Matias, Greg Corrado, and 1 oth-
                                                              ers. 2024. Towards a personal health large language
Zhe Chen, Jiannan Wu, Wenhai Wang, Weijie Su, Guo             model. In Advancements In Medical Foundation
  Chen, Sen Xing, Muyan Zhong, Qinglong Zhang,               Models: Explainability, Robustness, Security, and
  Xizhou Zhu, Lewei Lu, and 1 others. 2024d. Internvl:       Beyond.
  Scaling up vision foundation models and aligning
  for generic visual-linguistic tasks. In Proceedings of   Victor RA Cossich, Dave Carlgren, Robert John Holash,
  the IEEE/CVF conference on computer vision and             and Larry Katz. 2023. Technological breakthroughs
  pattern recognition, pages 24185–24198.                    in sport: Current practice and future potential of arti-
                                                             ficial intelligence, virtual reality, augmented reality,
Kunming Cheng, Qiang Guo, Yongbin He, Yanqiu Lu,             and modern data visualization in performance analy-
  Ruijie Xie, Cheng Li, and Haiyang Wu. 2023. Ar-            sis. Applied Sciences, 13(23):12965.
  tificial intelligence in sports medicine: could gpt-4
  make human doctors obsolete? Annals of Biomedical        Bin Cui, Wei Jiao, Shuying Gui, Yang Li, and Qun
  Engineering, 51(8):1658–1662.                              Fang. 2025. Innovating physical education with arti-
                                                             ficial intelligence: a potential approach. Frontiers in
Liqi Cheng, Dazhen Deng, Xiao Xie, Rihong Qiu, Min-          Psychology, 16:1490966.
  gliang Xu, and Yingcai Wu. 2024a. Snil: generating
  sports news from insights with large language models.    D Minola Davids, A Arul Edwin Raj, and C Seldev
  IEEE Transactions on Visualization and Computer            Christopher. 2025. Sportsummarizer: A unified
  Graphics.                                                  multimodal fusion transformer for context-aware
                                                             sports video summarization. Neurocomputing, page
Zesen Cheng, Sicong Leng, Hang Zhang, Yifei Xin, Xin         131011.
  Li, Guanzheng Chen, Yongxin Zhu, Wenqi Zhang,            Adrien Deliege, Anthony Cioppa, Silvio Giancola,
  Ziyang Luo, Deli Zhao, and 1 others. 2024b. Vide-          Meisam J Seikavandi, Jacob V Dueholm, Kamal Nas-
  ollama 2: Advancing spatial-temporal modeling and          rollahi, Bernard Ghanem, Thomas B Moeslund, and
  audio understanding in video-llms. arXiv preprint          Marc Van Droogenbroeck. 2021. Soccernet-v2: A
  arXiv:2406.07476.                                          dataset and benchmarks for holistic understanding
                                                             of broadcast soccer videos. In Proceedings of the
Zixu Cheng, Jian Hu, Ziquan Liu, Chenyang Si, Wei            IEEE/CVF conference on computer vision and pat-
  Li, and Shaogang Gong. 2025. V-star: Benchmark-            tern recognition, pages 4508–4519.
  ing video-llms on video spatio-temporal reasoning.
  arXiv preprint arXiv:2503.11495.                         Julien Denize, Mykola Liashuha, Jaonary Rabarisoa,
                                                              Astrid Orcesi, and Romain Hérault. 2024. Come-
Shang-Hsuan Chiang, Lin-Wei Chao, Kuang-Da Wang,              dian: Self-supervised learning and knowledge dis-
  Chih-Chuan Wang, and Wen-Chih Peng. 2024.                   tillation for action spotting using transformers. In
  Badge: Badminton report generation and evaluation           Proceedings of the IEEE/CVF Winter Conference on
  with llm. arXiv preprint arXiv:2406.18116.                  applications of computer vision, pages 530–540.
Shang-Hsuan Chiang, Tsan-Tsung Yang, Kuang-Da              Ismail Dergaa, Karim Chamari, Piotr Zmijewski, and
  Wang, Wei-Yao Wang, An-Zi Yen, and Wen-Chih                Helmi Ben Saad. 2023. From human writing to ar-
  Peng. 2025. Tree-of-report: Table-to-text generation       tificial intelligence generated text: examining the
  for sports game reports with tree-structured prompt-       prospects and potential threats of chatgpt in academic
  ing. In ACL 2025 Student Research Workshop.                writing. Biology of sport, 40(2):615–622.

Ismail Dergaa, Helmi Ben Saad, Abdelfatteh El Omri,           D’Hooghe, and Cesar de Cesar Netto. 2023. Arti-
  Jordan Glenn, Cain Clark, Jad Washif, Noomen Guel-          ficial intelligence and chatgpt in orthopaedics and
  mami, Omar Hammouda, Ramzi Al-Horani, Luis                  sports medicine. Journal of Experimental Or-
  Reynoso-Sánchez, and 1 others. 2024. Using artifi-          thopaedics, 10(1):74.
  cial intelligence for exercise prescription in person-
  alised health promotion: A critical evaluation of ope-    Lewis A Fazackerley, Dimitri Perrin, and Geoffrey M
  nai’s gpt-4 model. Biology of Sport, 41(2):221–241.         Minett. 2025. Harnessing generative ai in exercise
                                                              and sports science education: enhancing real-world
Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, and             learning and overcoming traditional barriers in data
  Luke Zettlemoyer. 2023. Qlora: Efficient finetuning         analysis.
  of quantized llms. Advances in neural information
  processing systems, 36:10088–10115.                       Florian Felice. 2024. Ai for handball: predicting and
                                                              explaining the 2024 olympic games tournament with
Jacob Devlin, Ming-Wei Chang, Kenton Lee, and                 deep learning and large language models. arXiv
   Kristina Toutanova. 2019. Bert: Pre-training of deep       preprint arXiv:2407.15987.
   bidirectional transformers for language understand-
   ing. In Proceedings of the 2019 conference of the        Emilio Ferrara. 2024. Large language models for
  North American chapter of the association for com-          wearable sensor-based human activity recognition,
   putational linguistics: human language technologies,       health monitoring, and behavioral modeling: A sur-
   volume 1 (long and short papers), pages 4171–4186.         vey of early trends, datasets, and challenges. Sensors,
                                                              24(15):5045.
Gaetano Dibenedetto, Elio Musacchio, Marco Polig-
  nano, and Pasquale Lops. 2025. Fine-tuning large          Chaoyou Fu, Yuhan Dai, Yongdong Luo, Lei Li,
  multimodal models for fitness action quality assess-        Shuhuai Ren, Renrui Zhang, Zihan Wang, Chenyu
  ment. In Adjunct Proceedings of the 33rd ACM Con-           Zhou, Yunhang Shen, Mengdan Zhang, and 1 oth-
  ference on User Modeling, Adaptation and Personal-          ers. 2025. Video-mme: The first-ever comprehensive
  ization, pages 39–44.                                       evaluation benchmark of multi-modal llms in video
                                                              analysis. In Proceedings of the Computer Vision
Carlo Dindorf, Jonas Dully, Eva Bartaguiz, Tessa              and Pattern Recognition Conference, pages 24108–
  Menges, Claudia Reidick, Johann-Nikolaus Seibert,           24118.
  and Michael Fröhlich. 2025. Characteristics and
  perceived suitability of artificial intelligence-driven   Isabel O Gallegos, Ryan A Rossi, Joe Barrow,
  sports coaches: a pilot study on psychological and           Md Mehrab Tanjim, Sungchul Kim, Franck Dernon-
  perceptual factors. Frontiers in Sports and Active           court, Tong Yu, Ruiyi Zhang, and Nesreen K Ahmed.
  Living, 7:1548980.                                           2024. Bias and fairness in large language models:
Xin Ding, Hao Wu, Yifan Yang, Shiqi Jiang, Qianxi              A survey. Computational Linguistics, 50(3):1097–
  Zhang, Donglin Bai, Zhibo Chen, and Ting Cao.                1179.
  2025. Streammind: Unlocking full frame rate stream-       Rong Gao, Xin Liu, Zhuozhao Hu, Bohao Xing,
  ing video dialogue through event-gated cognition. In        Baiqiang Xia, Zitong Yu, and Heikki Kälviäinen.
  Proceedings of the IEEE/CVF International Confer-           2025a. Fsbench: A figure skating benchmark for
  ence on Computer Vision, pages 13448–13459.                 advancing artistic sports understanding. In Proceed-
Alexey Dosovitskiy, Lucas Beyer, Alexander                    ings of the Computer Vision and Pattern Recognition
  Kolesnikov, Dirk Weissenborn, Xiaohua Zhai,                 Conference, pages 13595–13605.
  Thomas Unterthiner, Mostafa Dehghani, Matthias
  Minderer, Georg Heigold, Sylvain Gelly, and 1 others.     Xian Gao, Jiacheng Ruan, Jingsheng Gao, Mingye
  2021. An image is worth 16x16 words: Transformers           Xie, Zongyun Zhang, Ting Liu, and Yuzhuo Fu.
  for image recognition at scale. In International            2025b. From motion signals to insights: A unified
  Conference on Learning Representations.                     framework for student behavior analysis and feed-
                                                              back in physical education classes. arXiv preprint
Peter Düking, Billy Sperlich, Laura Voigt, Bas                arXiv:2503.06525.
  Van Hooren, Michele Zanini, and Christoph Zinner.
  2024. Chatgpt generated training plans for runners        Sushant Gautam, Cise Midoglu, Saeed Shafiee Sabet,
  are not rated optimal by coaching experts, but in-          Dinesh Baniya Kshatri, and Pål Halvorsen. 2022.
  crease in quality with additional input information.        Soccer game summarization using audio commen-
  Journal of sports science & medicine, 23(1):56.             tary, metadata, and captions. In Proceedings of the
                                                              1st Workshop on User-centric Narrative Summariza-
Erkan Erol and Halime Arıkan. 2024. Does chatgpt pro-         tion of Long Videos, pages 13–22.
  vide comprehensive and accurate information regard-
  ing the effects, types and programming of core ex-        Sushant Gautam, Cise Midoglu, Vajira L Thambawita,
  ercises? Turkish Journal of Kinesiology, 10(3):178–         Michael A Riegler, Pal Halvorsen, and Mubarak
  182.                                                        Shah. 2025. Soccerchat: Integrating multimodal data
                                                              for enhanced soccer game understanding. In 2025
Aly M Fayed, Nacime Salomao Barbachan Mansur, Ke-             International Conference on Content-Based Multime-
  pler Alencar de Carvalho, Andrew Behrens, Pieter            dia Indexing (CBMI), pages 1–8. IEEE.

Kuangzhi Ge, Lingjun Chen, Kevin Zhang, Yulin Luo,         Yuxin Han. 2025. Intent-aware personalized feedback
  Tianyu Shi, Liaoyuan Fan, Xiang Li, Guanqun Wang,          generation from coach-athlete dialogues in sports
  and Shanghang Zhang. 2024. Scbench: A sports com-          training. Journal of King Saud University Computer
  mentary benchmark for video llms. arXiv preprint           and Information Sciences, 37(6):1–17.
  arXiv:2412.17637.
                                                           Muhammad Hasnain, Bilal Mehboob, and Shahid Imran.
Neşe Genç. 2023. Artificial intelligence in physical       2023. The role of chatgpt in sports trauma: A mini
  education and sports: New horizons with chatgpt.          review on strengths and limits of open ai application.
  Akdeniz Spor Bilimleri Dergisi, 6(1-Cumhuriyet’in         Discover Artificial Intelligence, 3(1):40.
  100. Yılı Özel Sayısı):17–32.
                                                           Tim Havers, Lukas Masur, Eduard Isenmann, Stephan
Silvio Giancola, Mohieddine Amine, Tarek Dghaily,            Geisler, Christoph Zinner, Billy Sperlich, and Pe-
   and Bernard Ghanem. 2018. Soccernet: A scalable           ter Düking. 2025. Reproducibility and quality of
   dataset for action spotting in soccer videos. In Pro-     hypertrophy-related training plans generated by gpt-
   ceedings of the IEEE conference on computer vi-           4 and google gemini as evaluated by coaching experts.
   sion and pattern recognition workshops, pages 1711–       Biology of Sport, 42(2):289–329.
   1721.                                                   Xuehai He, Weixi Feng, Kaizhi Zheng, Yujie Lu, Wan-
                                                             rong Zhu, Jiachen Li, Yue Fan, Jianfeng Wang, Linjie
Team GLM, Aohan Zeng, Bin Xu, Bowen Wang, Chen-              Li, Zhengyuan Yang, and 1 others. 2025a. Mmworld:
  hui Zhang, Da Yin, Dan Zhang, Diego Rojas, Guanyu          Towards multi-discipline multi-faceted world model
  Feng, Hanlin Zhao, and 1 others. 2024. Chatglm: A          evaluation in videos. In The Thirteenth International
  family of large language models from glm-130b to           Conference on Learning Representations.
  glm-4 all tools. arXiv preprint arXiv:2406.12793.
                                                           Xusheng He, Wei Liu, Shanshan Ma, Qian Liu, Cheng-
Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri,          hao Ma, and Jianlong Wu. 2025b. Finebadminton: A
  Abhinav Pandey, Abhishek Kadian, Ahmad Al-                 multi-level dataset for fine-grained badminton video
  Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten,         understanding. In Proceedings of the 33rd ACM In-
  Alex Vaughan, and 1 others. 2024. The llama 3 herd         ternational Conference on Multimedia, pages 12776–
  of models. arXiv preprint arXiv:2407.21783.                12783.

Kristen Grauman, Andrew Westbury, Lorenzo Torresani,       Yuping He, Yifei Huang, Guo Chen, Baoqi Pei, Jilan Xu,
  Kris Kitani, Jitendra Malik, Triantafyllos Afouras,        Tong Lu, and Jiangmiao Pang. 2025c. Egoexobench:
  Kumar Ashutosh, Vijay Baiyya, Siddhant Bansal,             A benchmark for first-and third-person view video
  Bikram Boote, and 1 others. 2024. Ego-exo4d: Un-           understanding in mllms. In The Thirty-ninth Annual
  derstanding skilled human activity from first-and          Conference on Neural Information Processing Sys-
  third-person perspectives. In Proceedings of the           tems Datasets and Benchmarks Track.
  IEEE/CVF Conference on Computer Vision and Pat-
  tern Recognition, pages 19383–19400.                     Narayan Hegde, Madhurima Vardhan, Deepak Nathani,
                                                             Emily Rosenzweig, Cathy Speed, Alan Karthike-
Animesh Gupta, Jay Parmar, Ishan Rajendrakumar               salingam, and Martin Seneviratne. 2024. Infusing
  Dave, and Mubarak Shah. 2025. From play to replay:         behavior science into large language models for activ-
  Composed video retrieval for temporally fine-grained       ity coaching. PLOS Digital Health, 3(4):e0000431.
  videos. In The Thirty-ninth Annual Conference on         Jan Held, Anthony Cioppa, Silvio Giancola, Elaf Almah-
  Neural Information Processing Systems Datasets and          moud, Katherine M Collins, Umang Bhatt, Bernard
  Benchmarks Track.                                           Ghanem, and Marc Van Droogenbroeck. 2025. En-
                                                              hancing football refereeing with {AI}:{VARS} and
Mehran Haghparast, Mohamad Soltan Hoseini, and                {X-VARS} for assisted decision-making. In Math-
 Davood Nasr Esfahani. 2024. A financial manage-              Sport Conference.
 ment maturity model in sports organizations: A novel
 approach using artificial intelligence. Journal of New    Jan Held, Anthony Cioppa, Silvio Giancola, Abdullah
 Studies in Sport Management.                                Hamdi, Bernard Ghanem, and Marc Van Droogen-
                                                             broeck. 2023. Vars: Video assistant referee system
Mehran Haghparast, Mohammad Soltan Hoseini, and              for automated soccer decision making from multiple
 Davood Nasr Esfahani. 2025. Foresight in sports             views. In Proceedings of the IEEE/CVF Conference
 businesses: Exploring emerging scenarios based on           on Computer Vision and Pattern Recognition, pages
 ai-language models and financial management strate-         5086–5097.
 gies. Sports Business Journal.
                                                           Jan Held, Hani Itani, Anthony Cioppa, Silvio Giancola,
Hassan Tarek Hakam, Robert Prill, Lisa Korte, Bruno           Bernard Ghanem, and Marc Van Droogenbroeck.
  Lovreković, Marko Ostojić, Nikolai Ramadanov, and         2024. X-vars: Introducing explainability in foot-
  Felix Muehlensiepen. 2024. Human-written vs ai-             ball refereeing with multi-modal large language mod-
  generated texts in orthopedic academic literature:          els. In Proceedings of the IEEE/CVF Conference
  comparative qualitative analysis. JMIR formative            on Computer Vision and Pattern Recognition, pages
  research, 8:e52164.                                         3267–3279.

Jack Hong, Shilin Yan, Jiayin Cai, Xiaolong Jiang, Yao        in badminton. In Proceedings of the IEEE/CVF Con-
   Hu, and Weidi Xie. 2026. Worldsense: Evaluating            ference on Computer Vision and Pattern Recognition,
   real-world omnimodal understanding for multimodal          pages 3376–3385.
   LLMs. In The Fourteenth International Conference
   on Learning Representations.                             Sheikh Asif Imran, Mohammad Nur Hossain Khan, Sub-
                                                              rata Biswas, and Bashima Islam. 2024. Llasa: Large
Wenyi Hong, Yean Cheng, Zhuoyi Yang, Weihan Wang,             multimodal agent for human activity analysis through
  Lefan Wang, Xiaotao Gu, Shiyu Huang, Yuxiao                 wearable sensors. arXiv preprint arXiv:2406.14498,
  Dong, and Jie Tang. 2025. Motionbench: Bench-               3(4).
  marking and improving fine-grained video motion
  understanding for vision language models. In Pro-         Bram Janssens, Matthias Bogaert, and Steven Verstockt.
  ceedings of the Computer Vision and Pattern Recog-          2024. Large language models on race commentary:
  nition Conference, pages 8450–8460.                         Towards granular data in cycling analytics. In Inter-
                                                              national Workshop on Machine Learning and Data
Shiyu Hu, Xuchen Li, Xuzhao Li, Jing Zhang,                   Mining for Sports Analytics, pages 14–25. Springer.
  Yipei Wang, Xin Zhao, and Kang Hao Cheong.
  2024a. Fiova: A multi-annotator benchmark for             Pedro Calciolari Jardim, Leonardo Mauro Pereira
  human-aligned video captioning. arXiv preprint              Moraes, and Cristina Dutra Aguiar. 2023. Qas-
  arXiv:2410.15270.                                           ports: A question answering dataset about sports.
                                                              In Dataset Showcase Workshop (DSW), pages 1–12.
Yebowen Hu, Kaiqiang Song, Sangwoo Cho, Xiaoyang              SBC.
  Wang, Hassan Foroosh, Dong Yu, and Fei Liu. 2024b.
  Can large language models do analytical reasoning?        Sijie Ji, Xinzhe Zheng, and Chenshu Wu. 2024. Hargpt:
  arXiv preprint arXiv:2403.04031.                             Are llms zero-shot human activity recognizers? In
                                                               2024 IEEE International Workshop on Foundation
Yebowen Hu, Kaiqiang Song, Sangwoo Cho, Xiaoyang               Models for Cyber-Physical Systems & Internet of
  Wang, Hassan Foroosh, Dong Yu, and Fei Liu. 2024c.           Things (FMSys), pages 38–43. IEEE.
  SportsMetrics: Blending text and numerical data to
  understand information fusion in LLMs. In Proceed-        Yanli Ji, Lingfeng Ye, Huili Huang, Lijing Mao, Yang
  ings of the 62nd Annual Meeting of the Association          Zhou, and Lingling Gao. 2023. Localization-assisted
  for Computational Linguistics (Volume 1: Long Pa-           uncertainty score disentanglement network for action
  pers), pages 267–278, Bangkok, Thailand. Associa-           quality assessment. In Proceedings of the 31st ACM
  tion for Computational Linguistics.                         International Conference on Multimedia, pages 8590–
                                                              8597.
Yebowen Hu, Kaiqiang Song, Sangwoo Cho, Xiaoyang
  Wang, Wenlin Yao, Hassan Foroosh, Dong Yu, and            Albert Q. Jiang, Alexandre Sablayrolles, Arthur Men-
  Fei Liu. 2024d. When reasoning meets information            sch, Chris Bamford, Devendra Singh Chaplot, Diego
  aggregation: A case study with sports narratives. In        de las Casas, Florian Bressand, Gianna Lengyel, Guil-
  Proceedings of the 2024 conference on empirical             laume Lample, Lucile Saulnier, Lélio Renard Lavaud,
  methods in natural language processing, pages 4293–         Marie-Anne Lachaux, Pierre Stock, Teven Le Scao,
  4308.                                                       Thibaut Lavril, Thomas Wang, Timothée Lacroix,
                                                              and William El Sayed. 2023. Mistral 7b. Preprint,
Kuan-Hao Huang, Chen Li, and Kai-Wei Chang. 2020.             arXiv:2310.06825.
  Generating sports news from live commentary: A
  chinese dataset for sports game summarization. In         Dongzhi Jiang, Renrui Zhang, Ziyu Guo, Yanmin Wu,
  Proceedings of the 1st Conference of the Asia-Pacific       Pengshuo Qiu, Pan Lu, Zehui Chen, Guanglu Song,
  Chapter of the Association for Computational Lin-           Peng Gao, Yu Liu, and 1 others. 2025a. Mmsearch:
  guistics and the 10th International Joint Conference        Unveiling the potential of large models as multi-
  on Natural Language Processing, pages 609–615.              modal search engines. In The Thirteenth Interna-
                                                              tional Conference on Learning Representations.
Hudl. 2024. Wyscout: Football data and analytics plat-
  form. https://wyscout.com. Accessed: October              Tiancheng Jiang, Henry Wang, Md Sirajus Salekin,
  5, 2025.                                                    Parmida Atighehchian, and Shinan Zhang. 2025b.
                                                              Domain adaptation of vlm for soccer video under-
Aaron Hurst, Adam Lerer, Adam P Goucher, Adam                 standing. In Proceedings of the Computer Vision and
  Perelman, Aditya Ramesh, Aidan Clark, AJ Ostrow,            Pattern Recognition Conference, pages 6111–6121.
  Akila Welihinda, Alan Hayes, Alec Radford, and 1
  others. 2024. Gpt-4o system card. arXiv preprint          Matthew Jörke, Shardul Sapkota, Lyndsea Warkenthien,
  arXiv:2410.21276.                                           Niklas Vainio, Paul Schmiedmayer, Emma Brunskill,
                                                              and James A Landay. 2025. Gptcoach: Towards llm-
Brett Hutchins. 2016. Tales of the digital sublime: Trac-     based physical activity coaching. In Proceedings
  ing the relationship between big data and professional      of the 2025 CHI Conference on Human Factors in
  sport. Convergence, 22(5):494–509.                         Computing Systems, pages 1–46.
Magnus Ibh, Stella Graßhof, and Dan Witzner Hansen.         Jeonghun Kang, Soonmok Kwon, Joonseok Lee, and
 2024. A stroke of genius: Predicting the next move           Byung-Hak Kim. 2025. Diamond: An llm-driven

  agent for context-aware baseball highlight summa-        Xiangxun Lai, Jiacheng Chen, Yue Lai, Shengqi Huang,
  rization. In Proceedings of the 1st Workshop for Re-       Yongdong Cai, Zhifeng Sun, Xueding Wang, Kai-
  search on Agent Language Models (REALM 2025),              jiang Pan, Qi Gao, and Caihua Huang. 2025. Us-
  pages 386–400.                                             ing large language models to enhance exercise rec-
                                                             ommendations and physical activity in clinical and
Ankith Karat, Atishay Tibrewal, Nishka Kotian, Manan         healthy populations: Scoping review. JMIR Medical
  Dang, Ravindra Valluri, Antony Ravi Teja Mari-             Informatics, 13(1):e59309.
  neni, Sarthak Sahni, Rhea Sundaresan, Ankit Kumar,
  Aditya Mehndiratta, and 1 others. 2025. A system         Richard Latzel and Patrick Glauner. 2024. Artificial
  for triggering sports instant answers on search en-        intelligence in sport scientific creation and writing
  gines. In Proceedings of the 48th International ACM        process. In Artificial Intelligence in Sports, Move-
  SIGIR Conference on Research and Development in            ment, and Health, pages 15–29. Springer.
  Information Retrieval, pages 4304–4308.
                                                           Oscar Lederman, Alessandro Llana, James Murray,
Antti Kauppinen. 2024. Proactive autonomous assign-          Robert Stanton, Ritesh Chugh, Darren Haywood,
  ments as pedagogical responses to the rise of artifi-      Amanda Burdett, Geoff Warman, Joanne Walker, and
  cial intelligence solutions in sport management teach-     Nicolas H Hart. 2025. Promises and perils of genera-
  ing practice. Sport Management Education Journal,          tive artificial intelligence: a narrative review inform-
  19(1):54–58.                                               ing its ethical and practical applications in clinical
                                                             exercise physiology. BMC Sports Science, Medicine
Margaret C Keiper, Gil Fried, Joshua Lupinek, and            and Rehabilitation, 17(1):131.
 Heidi Nordstrom. 2023. Artificial intelligence in
 sport management education: Playing the ai game           Chunggi Lee, Tica Lin, Hanspeter Pfister, and Chen
 with chatgpt. Journal of Hospitality, Leisure, Sport        Zhu-Tian. 2024. Sportify: question answering with
 & Tourism Education, 33:100456.                             embedded visualizations and personified narratives
                                                             for sports video. IEEE Transactions on Visualization
Kyusik Kim, Hyungwoo Song, Jeongwoo Ryu,                     and Computer Graphics.
  Changhoon Oh, and Bongwon Suh. 2025. Bleacher-
  bot: Ai agent as a sports co-viewing partner. In         Jeongeun Lee, Youngjae Yu, and Dongha Lee. 2025.
  Proceedings of the 2025 CHI Conference on Human            Hippo-video: Simulating watch histories with large
  Factors in Computing Systems, pages 1–31.                  language models for history-driven video highlight-
                                                             ing. In Second Conference on Language Modeling.
Kangbeen Ko, Minwoo Oh, Minwoo Seong, and Se-
  ungJun Kim. 2025. Legolas: Learning & enhancing          Younghyun Lee, Hyunjo Jung, Cheoljong Yang, and
  golf skills through llm-augmented system. In Pro-          Joonsoo Lee. 2020. Highlight-video generation sys-
  ceedings of the Extended Abstracts of the CHI Con-         tem for baseball games. In 2020 IEEE International
  ference on Human Factors in Computing Systems,             Conference on Consumer Electronics-Asia (ICCE-
  pages 1–10.                                                Asia), pages 1–4. IEEE.
Sai Varun Kodathala, Yashwanth Reddy Vutukoori, and        Bo Li, Yuanhan Zhang, Dong Guo, Renrui Zhang, Feng
  Rakesh Vunnam. 2025. Sv3. 3b: A sports video               Li, Hao Zhang, Kaichen Zhang, Peiyuan Zhang,
  understanding model for action recognition. arXiv          Yanwei Li, Ziwei Liu, and 1 others. 2025a. Llava-
  preprint arXiv:2507.17844.                                 onevision: Easy visual task transfer. Transactions on
                                                             Machine Learning Research.
Pang Wei Koh, Shiori Sagawa, Henrik Mark-
  lund, Sang Michael Xie, Marvin Zhang, Akshay             Chaoyu Li, Sid Padmanabhuni, Maryam S Cheema,
  Balsubramani, Weihua Hu, Michihiro Yasunaga,               Hasti Seifi, and Pooyan Fazli. 2025b. Videoa11y:
  Richard Lanas Phillips, Irena Gao, and 1 others.           Method and dataset for accessible video description.
  2021. Wilds: A benchmark of in-the-wild distribu-          In Proceedings of the 2025 CHI Conference on Hu-
  tion shifts. In International conference on machine        man Factors in Computing Systems, pages 1–29.
  learning, pages 5637–5664. PMLR.
                                                           Feng Li, Renrui Zhang, Hao Zhang, Yuanhan Zhang,
Fanheng Kong, Jingyuan Zhang, Hongzhi Zhang, Shi             Bo Li, Wei Li, Zejun Ma, and Chunyuan Li. 2024a.
  Feng, Daling Wang, Linhao Yu, Xingguang Ji,                Llava-interleave: Tackling multi-image, video, and
  Yu Tian, V. W., and Fuzheng Zhang. 2025a. TUNA:            3d in large multimodal models. In The Thirteenth In-
  Comprehensive fine-grained temporal understanding          ternational Conference on Learning Representations.
  evaluation on dense dynamic videos. In Proceedings
  of the 63rd Annual Meeting of the Association for        Guanchong Li, Hansen Li, Yuqin Su, Yun Li, Sijia Jiang,
  Computational Linguistics (Volume 1: Long Papers),         and Guodong Zhang. 2025c. Gpt-4 as a virtual fitness
  pages 1810–1839, Vienna, Austria. Association for          coach: a case study assessing its effectiveness in
  Computational Linguistics.                                 providing weight loss and fitness guidance. BMC
                                                             Public Health, 25(1):2466.
Fanqi Kong, Weiqin Zu, Xinyu Chen, Yaodong Yang,
  Song-Chun Zhu, and Xue Feng. 2025b. Siv-bench: A         Haopeng Li, Andong Deng, Jun Liu, Hossein Rahmani,
  video benchmark for social interaction understanding       Yulan Guo, Bernt Schiele, Mohammed Bennamoun,
  and reasoning. arXiv preprint arXiv:2506.05425.            and Qiuhong Ke. 2026a. Sports-qa: A large-scale

  video question answering benchmark for complex          Xudong Lin, Ali Zare, Shiyuan Huang, Ming-Hsuan
  and professional sports. International Journal of         Yang, Shih-Fu Chang, and Li Zhang. 2024c. Person-
  Computer Vision, 134(5):196.                              alized video comment generation. In Findings of the
                                                            Association for Computational Linguistics: EMNLP
Junnan Li, Dongxu Li, Caiming Xiong, and Steven             2024, pages 16806–16820.
  Hoi. 2022. Blip: Bootstrapping language-image pre-
  training for unified vision-language understanding      Xu Lingrui, Liu Mandi, and Zhang Lei. 2025. Tactic-
  and generation. In International conference on ma-        expert: Spatial-temporal graph language model for
  chine learning, pages 12888–12900. PMLR.                  basketball tactics. arXiv preprint arXiv:2503.10722.

                                                          Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang,
Xiang Li, Yangfan He, Shuaishuai Zu, Zhengyang Li,          Bochao Wu, Chengda Lu, Chenggang Zhao, Chengqi
  Tianyu Shi, Yiting Xie, and Kevin Zhang. 2025d.           Deng, Chenyu Zhang, Chong Ruan, and 1 others.
  Multi-modal large language model with rag strate-         2024a. Deepseek-v3 technical report. arXiv preprint
  gies in soccer commentary generation. In 2025             arXiv:2412.19437.
  IEEE/CVF Winter Conference on Applications of
  Computer Vision (WACV), pages 6197–6206. IEEE.          Haotian Liu, Chunyuan Li, Qingyang Wu, and Yong Jae
                                                            Lee. 2023. Visual instruction tuning. Advances in
Xuchen Li, Xuzhao Li, Shiyu Hu, Kaiqi Huang, and            neural information processing systems, 36:34892–
  Wentao Zhang. 2026b. Causalstep: A benchmark              34916.
  for explicit stepwise causal reasoning in videos. In
  Proceedings of the AAAI Conference on Artificial        Ye Liu, Zongyang Ma, Zhongang Qi, Yang Wu, Ying
  Intelligence, volume 40, pages 6530–6538.                 Shan, and Chang W Chen. 2024b. Et bench: Towards
                                                            open-ended event-level video-language understand-
Yixuan Li, Changli Tang, Jimin Zhuang, Yudong Yang,         ing. Advances in Neural Information Processing
  Guangzhi Sun, Wei Li, Zejun MA, and Chao Zhang.           Systems, 37:32076–32110.
  2025e. Improving llm video understanding with 16
  frames per second. In Forty-second International        Yinhan Liu, Myle Ott, Naman Goyal, Jingfei Du, Man-
  Conference on Machine Learning.                           dar Joshi, Danqi Chen, Omer Levy, Mike Lewis,
                                                            Luke Zettlemoyer, and Veselin Stoyanov. 2019.
                                                            Roberta: A robustly optimized bert pretraining ap-
Yunxin Li, Xinyu Chen, Baotian Hu, Longyue Wang,
                                                            proach. arXiv preprint arXiv:1907.11692.
  Haoyuan Shi, and Min Zhang. 2024b. Videovista:
  A versatile benchmark for video understanding and       Zhaoyu Liu, Kan Jiang, Murong Ma, Zhe Hou, Yun
  reasoning. arXiv preprint arXiv:2406.11303.               Lin, and Jin Song Dong. 2025. F3 set: Towards
                                                            analyzing fast, frequent, and fine-grained events from
Zong-Ying Li, Yen-Hua Lai, Chi-Yu Lin, Chien-Hsing          videos. In The Thirteenth International Conference
  Chou, and Ping-Hsuan Han. 2025f. Visualizing ex-          on Learning Representations.
  ercise data from combat exergame for exploring the
  insight from personal informatics with large language   Ziao Liu, Xiao Xie, Moqi He, Wenshuo Zhao, Yihong
  models. In Proceedings of the Extended Abstracts of       Wu, Liqi Cheng, Hui Zhang, and Yingcai Wu. 2024c.
  the CHI Conference on Human Factors in Computing          Smartboard: Visual exploration of team tactics with
  Systems, pages 1–8.                                       llm agent. IEEE Transactions on Visualization and
                                                            Computer Graphics.
Bin Lin, Yang Ye, Bin Zhu, Jiaxi Cui, Munan Ning,
  Peng Jin, and Li Yuan. 2024a. Video-llava: Learning     S. LLC. 2025. Sportvu. https://www.stats.com/sp
  united visual representation by alignment before pro-      ortvu-basketball/. Accessed: October 5, 2025.
  jection. In Proceedings of the 2024 Conference on
  Empirical Methods in Natural Language Processing,       Nizar Lotfi and Mohamed Madani. 2024. Evaluating
  pages 5971–5984.                                          the qualitative and quantitative performance of gen-
                                                            erative ai on knowledge in sports medicine: The case
                                                            of gpt. In General Aspects of Applying Generative AI
Ji Lin, Jiaming Tang, Haotian Tang, Shang Yang, Wei-
                                                            in Higher Education: Opportunities and Challenges,
   Ming Chen, Wei-Chen Wang, Guangxuan Xiao,
                                                            pages 103–119. Springer.
   Xingyu Dang, Chuang Gan, and Song Han. 2024b.
   Awq: Activation-aware weight quantization for on-      C. Love. 2015. Bbc football commentary data – web-
   device llm compression and acceleration. Proceed-         scraping. https://sciolisticramblings.word
   ings of machine learning and systems, 6:87–100.           press.com/2015/08/24/bbc-football-comment
                                                             ary-data-webscraping/. Accessed: October 5,
Tica Lin, Ruxun Xiang, Gardenia Liu, Divyanshu Ti-           2025.
  wari, Meng-Chia Chiang, Chenjiayi Ye, Hanspeter
  Pfister, and Chen Zhu-Tian. 2025. Sportsbuddy: De-      Zhenyan Lu, Xiang Li, Dongqi Cai, Rongjie Yi, Fang-
  signing and evaluating an ai-powered sports video         ming Liu, Xiwen Zhang, Nicholas D Lane, and
  storytelling tool through real-world deployment. In       Mengwei Xu. 2024. Small language models: Sur-
  2025 IEEE 18th Pacific Visualization Conference           vey, measurements, and insights. arXiv preprint
  (PacificVis), pages 214–223. IEEE.                        arXiv:2409.15790.

Ji Ma, Jiale Wu, Haoyu Wang, Yanze Zhang, Xiao Xie,         Salman Bashir Memon, Jawaid Ahmed Qureshi, and
   Zheng Zhou, Hui Zhang, Jiachen Wang, and Ying-             Samar Batool Shah. 2025. Ai-powered chatgpt
   cai Wu. 2025a. T3set: A multimodal dataset with            in sports tourism: Benefits, challenges, and future
   targeted suggestions for llm-based virtual coach in        prospects. Redefining Tourism With AI and the Meta-
   table tennis training. In Proceedings of the 31st ACM      verse, pages 163–188.
   SIGKDD Conference on Knowledge Discovery and
   Data Mining V. 2, pages 5686–5697.                       Juhani Merilehto. 2024. From pdfs to structured data:
                                                              Utilizing llm analysis in sports database management.
Wenlong Ma, Yang Liu, Qing Yi, Xutao Liu, Wei Xing,           arXiv preprint arXiv:2410.17619.
  Rongji Zhao, Huan Liu, and Rongzhi Li. 2025b. Ta-
  ble tennis coaching system based on a multimodal          Mike A Merrill, Akshay Paruchuri, Naghmeh Rezaei,
  large language model with a table tennis knowledge          Geza Kovacs, Javier Perez, Yun Liu, Erik Schenck,
  base. PloS one, 20(2):e0317839.                             Nova Hammerquist, Jake Sunshine, Shyam Tailor,
                                                              and 1 others. 2026. Transforming wearable data into
Muhammad Maaz, Hanoona Rasheed, Salman Khan,                  personal health insights using large language model
 and Fahad Khan. 2024. Video-chatgpt: Towards                 agents. Nature Communications.
 detailed video understanding via large vision and
 language models. In Proceedings of the 62nd An-            Melkamu Mersha, Khang Lam, Joseph Wood, Ali K
 nual Meeting of the Association for Computational           Alshami, and Jugal Kalita. 2024. Explainable arti-
 Linguistics (Volume 1: Long Papers), pages 12585–           ficial intelligence: A survey of needs, techniques,
 12602.                                                      applications, and future direction. Neurocomputing,
                                                             599:128111.
Surbhi Madan, Shreya Ghosh, Lownish Rai Sookha,
  MA Ganaie, Ramanathan Subramanian, Abhinav                Jabeur Methnani, Imed Latiri, Ismail Dergaa, Karim
  Dhall, and Tom Gedeon. 2025. Mip-gaf: A mllm-               Chamari, and Helmi Ben Saad. 2023. Chatgpt
  annotated benchmark for most important person lo-           for sample-size calculation in sports medicine and
  calization and group context understanding. In 2025         exercise sciences: A cautionary note. Interna-
  IEEE/CVF Winter Conference on Applications of               tional Journal of Sports Physiology and Performance,
  Computer Vision (WACV), pages 1467–1476. IEEE.              18(10):1219–1223.

Felice Antonio Martire and Davide Ragazzi. 2025.            Senne Michielssen, Adam Maloof, Joe Haumacher,
  Leveraging llms and rag for enhanced football talent        Alexander Dreger, Kyle Bonicki, and Karl Hallgren.
  scouting. In International Conference on Advanced           2024. Using large language models to generate base-
  Information Systems Engineering, pages 298–309.             ball spray charts in the absence of numerical data.
  Springer.                                                   Proceedings of the Institution of Mechanical Engi-
                                                              neers, Part P: Journal of Sports Engineering and
Ramon Carlo Masagca. 2025. The ai coach: A 5-week             Technology, page 17543371241257734.
  ai-generated calisthenics training program on health-
  related physical fitness components of untrained col-     Cise Midoglu, Saeed Shafiee Sabet, Mehdi Housh-
  legiate students. Journal of Human Sport and Exer-          mand Sarkhoosh, Mohammad Majidi, Sushant Gau-
  cise, 20(1):39–56.                                          tam, Håkon Maric Solberg, Tomas Kupka, and Pål
                                                              Halvorsen. 2024. Ai-based sports highlight gener-
Lukas Masur, Matthew Driller, Haresh Suppiah, Manuel          ation for social media. In Proceedings of the 3rd
  Matzka, Billy Sperlich, and Peter Düking. 2025. As-         Mile-High Video Conference, pages 7–13.
  sessment of recommendations provided to athletes
  regarding sleep education by gpt-4o and google gem-       Hassan Mkhallati, Anthony Cioppa, Silvio Giancola,
  ini: Comparative evaluation study. JMIR Formative           Bernard Ghanem, and Marc Van Droogenbroeck.
  Research, 9(1):e71358.                                      2023. Soccernet-caption: Dense video captioning
                                                              for soccer broadcasts commentaries. In Proceedings
Nuno Mateus, Eduardo Abade, Diogo Coutinho,                   of the IEEE/CVF Conference on Computer Vision
  Miguel-Ángel Gómez, Carlos Lago Peñas, and Jaime            and Pattern Recognition, pages 5074–5085.
  Sampaio. 2024. Empowering the sports scientist with
  artificial intelligence in training, performance, and     Yuichiro Mori, Chikara Tanaka, Aru Maekawa, Satoshi
  health management. Sensors, 25(1):139.                      Kosugi, Tatsuya Ishigaki, Kotaro Funakoshi, Hiroya
                                                              Takamura, and Manabu Okumura. 2025. Live foot-
Joseph C McBee, Daniel Y Han, Li Liu, Leah Ma, Don-           ball commentary system providing background infor-
   ald A Adjeroh, Dong Xu, and Gangqing Hu. 2023.             mation. In Proceedings of the 63rd Annual Meeting
   Interdisciplinary inquiry via panelgpt: application to     of the Association for Computational Linguistics (Vol-
   explore chatbot application in sports rehabilitation.      ume 3: System Demonstrations), pages 394–404.
   medRxiv.
                                                            Carmina Liana Musat, Claudiu Mereuta, Aurel Ne-
Joseph C McBee, Daniel Y Han, Li Liu, Leah Ma, Don-           chita, Dana Tutunaru, Andreea Elena Voipan, Daniel
   ald A Adjeroh, Dong Xu, and Gangqing Hu. 2024.             Voipan, Elena Mereuta, Tudor Vladimir Gurau,
  Assessing chatgpt’s competency in addressing inter-         Gabriela Gurău, and Luiza Camelia Nechita. 2024.
   disciplinary inquiries on chatbot uses in sports reha-     Diagnostic applications of ai in sports: a comprehen-
   bilitation: simulation study. JMIR Medical Educa-          sive review of injury risk prediction methods. Diag-
   tion, 10(1):e51157.                                        nostics, 14(22):2516.

Arsha Nagrani, Sachit Menon, Ahmet Iscen, Shyamal          Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida,
  Buch, Ramin Mehran, Nilpa Jha, Anja Hauth, Yukun           Carroll Wainwright, Pamela Mishkin, Chong Zhang,
  Zhu, Carl Vondrick, Mikhail Sirotenko, and 1 others.       Sandhini Agarwal, Katarina Slama, Alex Ray, and 1
  2025. Minerva: Evaluating complex video reasoning.         others. 2022. Training language models to follow in-
  In Proceedings of the IEEE/CVF International Con-          structions with human feedback. Advances in neural
  ference on Computer Vision, pages 23968–23978.             information processing systems, 35:27730–27744.

Arsha Nagrani, Mingda Zhang, Ramin Mehran, Rachel          Nadav Oved, Amir Feder, and Roi Reichart. 2020. Pre-
  Hornung, Nitesh Bharadwaj Gundavarapu, Nilpa Jha,          dicting in-game actions from interviews of nba play-
  Austin Myers, Xingyi Zhou, Boqing Gong, Cordelia           ers. Computational Linguistics, 46(3):667–712.
  Schmid, and 1 others. 2024. Neptune: The long orbit
  to benchmarking long video understanding. arXiv          Matthew J Page, Joanne E McKenzie, Patrick M
  preprint arXiv:2412.09582.                                Bossuyt, Isabelle Boutron, Tammy C Hoffmann, Cyn-
                                                            thia D Mulrow, Larissa Shamseer, Jennifer M Tet-
Banoth Thulasya Naik, Mohammad Farukh Hashmi,               zlaff, Elie A Akl, Sue E Brennan, and 1 others. 2021.
  and Neeraj Dhanraj Bokde. 2022. A comprehensive           The prisma 2020 statement: an updated guideline for
  review of computer vision in sports: Open issues, fu-     reporting systematic reviews. bmj, 372.
  ture trends and research directions. Applied Sciences,
  12(9):4429.                                              Leonard Sydrick Pajo, Rey Rabuya, Arvin Andacao,
                                                             Arianne Michael Sim Tuano, and Joseph Lobo. 2025.
National Strength and Conditioning Association               A 10-week large language model-generated (llm) ver-
  (NSCA). 2025. Certified strength and condition-            sus human-made volleyball training program on the
  ing specialist (cscs) exam description. https:             jumping performance of collegiate volleyball athletes.
  //www.nsca.com/certification/cscs/cert                     Journal of Physical Education, 36:e3611.
  ified-strength-and-conditioning-specialis
  t-exam-description. Accessed: October 5, 2025.           Natalie M Papini, Megan Meyer, Nikole D Squires,
                                                             and Dawn Clifford. 2025a. Balancing act: Genera-
Mitchell Naughton, Paul M Salmon, Heidi R Compton,           tive ai tools and scope of practice in health coach-
  and Scott McLean. 2024. Challenges and opportuni-          ing. American Journal of Health Promotion, page
  ties of artificial intelligence implementation within      08901171251340383.
  sports science and sports medicine teams. Frontiers
  in Sports and Active Living, 6:1332427.
                                                           Natalie M Papini, Megan Meyer, Nikole D Squires,
                                                             and Dawn Clifford. 2025b. Balancing act: Genera-
Junbo Niu, Yifei Li, Ziyang Miao, Chunjiang Ge, Yuan-
                                                             tive ai tools and scope of practice in health coach-
  hang Zhou, Qihao He, Xiaoyi Dong, Haodong Duan,
                                                             ing. American Journal of Health Promotion, page
  Shuangrui Ding, Rui Qian, and 1 others. 2025. Ovo-
                                                             08901171251340383.
  bench: How far is your video-llms from real-world
  online video understanding? In Proceedings of the
  Computer Vision and Pattern Recognition Confer-          Paritosh Parmar, Amol Gharat, and Helge Rhodin. 2022.
  ence, pages 18902–18913.                                   Domain knowledge-informed self-supervised repre-
                                                             sentations for workout form assessment. In Euro-
Naoki Nonaka, Ryo Fujihira, Toshiki Koshiba, Akira           pean Conference on Computer Vision, pages 105–
  Maeda, and Jun Seita. 2024. Rugby scene classifi-          123. Springer.
  cation enhanced by vision language model. In Pro-
  ceedings of the IEEE/CVF Conference on Computer          S. Patel. 2022. An api client package to access the apis
  Vision and Pattern Recognition, pages 3256–3266.            for nba.com. https://github.com/swar/nba_ap
                                                              i. Accessed: October 5, 2023.
Alex Oliver and Jane Guiller. 2025. Generative ai in
  sport and exercise psychology: exploring opportuni-      Roman V Pavlovich, Evgeniya A Tsybulko, Kon-
  ties and overcoming challenges. Sport and Exercise         stantin N Zhigunov, Aleksandr V Khelvas, Alek-
  Psychology Review, 19(2):36–45.                            sandr A Gilya-Zetinov, and Illya V Tykhonov. 2023.
                                                             Soccer artificial intelligence commentary service on
Dilara Onan, Halime Arıkan, İrem Can, Şahan Güven,         the base of video analytic and large language models.
  Levent Işıkay, and Aynur Ozge. 2025. Examining the        In 2023 31st Telecommunications Forum (TELFOR),
  ability of artificial intelligence with chatgpt-4.0 to     pages 1–4. IEEE.
  create an exercise program: Case scenario examples"
  lumbar disc herniation, chronic migraine, and urge       B. Petti and S. Gilani. 2021. baseballr: The sports
  urinary incontinence". Turkish Journal of Kinesiol-        dataverse’s r package for baseball data. https://
  ogy, 11(1):28–44.                                          billpetti.github.io/baseballr/. Accessed:
                                                             October 5, 2025.
OpenAI. 2024. Gpt-4v(ision) system card. https:
  //cdn.openai.com/papers/GPTV_System_Ca                   Edward M Phillips and Mary A Kennedy. 2012. The
  rd.pdf?utm_source=chatgpt.com. Accessed:                   exercise prescription: a tool to improve physical ac-
  October 6, 2025.                                           tivity. Pm&r, 4(11):818–825.

Pakpoom Philuek, Sarawut Kusump, Thanakan Sathian-              transformer. Journal of machine learning research,
  poonsook, Charee Jansupom, Pongtawat Sawanyaw-                21(140):1–67.
  isuth, Kittisak Sawanyawisuth, and Austtasit
  Chainarong. 2025. The effects of chat gpt gener-            Jiayuan Rao, Zifeng Li, Haoning Wu, Ya Zhang, Yan-
  ated exercise program in healthy overweight young              feng Wang, and Weidi Xie. 2025a. Multi-agent sys-
  adults: A pilot study. Journal of Human Sport and              tem for comprehensive soccer understanding. In Pro-
  Exercise, 20(1):169–179.                                       ceedings of the 33rd ACM International Conference
                                                                 on Multimedia, pages 3654–3663.
M Yagnasri Priya, Samrudhi S Kamble, Sanjivani P
  Shendre, Swetha Sridhar, and 1 others. 2024. Megan-         Jiayuan Rao, Haoning Wu, Hao Jiang, Ya Zhang, Yan-
  a sports chatbot using openai apis and django frame-           feng Wang, and Weidi Xie. 2025b. Towards universal
 work with python. In 2024 IEEE 9th International                soccer video understanding. In Proceedings of the
 Conference for Convergence in Technology (I2CT),                Computer Vision and Pattern Recognition Confer-
  pages 1–8. IEEE.                                               ence, pages 8384–8394.
Luca Puce, Nicola Luigi Bragazzi, Antonio Curra, and          Jiayuan Rao, Haoning Wu, Chang Liu, Yanfeng Wang,
  Carlo Trompetto. 2025. Harnessing generative artifi-           and Weidi Xie. 2024. Matchtime: Towards automatic
  cial intelligence for exercise and training prescription:      soccer game commentary generation. In Proceedings
  Applications and implications in sports and physical           of the 2024 Conference on Empirical Methods in
  activity—a systematic literature review. Applied Sci-          Natural Language Processing, pages 1671–1685.
  ences (2076-3417), 15(7).
Luca Puce, Halil İbrahim Ceylan, Carlo Trompetto, Fil-       Sandeep Raskar, Manas Thosar, Atharva Dandge, and
  ippo Cotellessa, Cristina Schenone, Lucio Marinelli,          Pranav Fale. 2025. Footyintel: Creating an ai scout
  Piotr Zmijewski, Nicola Bragazzi, and Laura Mori.             for better talent recognition. International Journal of
  2024. Optimizing athletic performance through ad-             Environmental Sciences, pages 99–106.
  vanced nutrition strategies: can ai and digital plat-
  forms have a role in ultraendurance sports? Biology         Christoph Rauchegger, Sonja Mei Wang, and Pieter
  of Sport, 41(4):305–313.                                      Delobelle. 2024. Onelove beyond the field-a few-
                                                                shot pipeline for topic and sentiment analysis during
Ratish Puduppully, Li Dong, and Mirella Lapata. 2019.           the fifa world cup in qatar. In Proceedings of the
  Data-to-text generation with entity modeling. In Pro-         20th Conference on Natural Language Processing
  ceedings of the 57th Annual Meeting of the Asso-              (KONVENS 2024), pages 349–357.
  ciation for Computational Linguistics, pages 2023–
  2035.                                                       Shuhuai Ren, Linli Yao, Shicheng Li, Xu Sun, and
                                                                Lu Hou. 2024. Timechat: A time-sensitive multi-
Tyreal Yizhou Qian, Weizhe Li, Hua Gong, Chad                   modal large language model for long video under-
  Seifried, and Chenglong Xu. 2025a. Experience is              standing. In Proceedings of the IEEE/CVF Confer-
  all you need: a large language model application of           ence on Computer Vision and Pattern Recognition,
  fine-tuned gpt-3.5 and roberta for aspect-based sen-          pages 14313–14323.
  timent analysis of college football stadium reviews.
  Sport Management Review, 28(1):1–25.                        Weiming Ren, Huan Yang, Jie Min, Cong Wei, and
                                                               Wenhu Chen. 2025. Vista: Enhancing long-duration
Tyreal Yizhou Qian, Bo Yu, Weizhe Li, and Cheng-               and high-resolution video understanding by video
  long Xu. 2025b. Esports’ debut as a medal event at           spatiotemporal augmentation. In Proceedings of the
  2023 asian games: Exploring public perceptions with          Computer Vision and Pattern Recognition Confer-
  bertopic and gpt-4 topic fine-tuning. In 58th Hawaii         ence, pages 3804–3814.
  International Conference on System Sciences, HICSS
  2025, pages 4303–4312. IEEE Computer Society.               Rizia Rocha-Silva, Braulio Evangelista de Lima,
Yepeng Qiu. 2024. The impact of llm hallucinations              Thalles Guilarducci Costa, Naiane Silva Morais,
  on motor skill learning: A case study in badminton.           Geovana Jose, Douglas Farias Cordeiro, Alexan-
  IEEE Access.                                                  dre Aparecido de Almeida, Glauber Menezes Lopim,
                                                                Ricardo Borges Viana, Bolivar Saldanha Sousa, and
Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya              1 others. 2025. Can people with epilepsy trust ai chat-
  Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sas-            bots for information on physical exercise? Epilepsy
  try, Amanda Askell, Pamela Mishkin, Jack Clark, and           & Behavior, 163:110193.
  1 others. 2021. Learning transferable visual models
  from natural language supervision. In International         Rizia Rocha-Silva, Bráulio Evangelista de Lima, Geo-
  conference on machine learning, pages 8748–8763.              vana José, Douglas Farias Cordeiro, Ricardo Borges
  PmLR.                                                         Viana, Marília Santos Andrade, Rodrigo Luiz
                                                                Vancini, Thomas Rosemann, Katja Weiss, Beat
Colin Raffel, Noam Shazeer, Adam Roberts, Katherine             Knechtle, and 1 others. 2024. The potential of large
  Lee, Sharan Narang, Michael Matena, Yanqi Zhou,               language model chatbots for application to epilepsy:
  Wei Li, and Peter J Liu. 2020. Exploring the lim-             let’s talk about physical exercise. Epilepsy & Behav-
  its of transfer learning with a unified text-to-text          ior Reports, 27:100692.

Sönmez Saglam, Veysel Uludag, Zekeriya Okan Karad-           Husnain Sattar, Muhammad Shamil Umar, Eeman Ijaz,
  uman, Mehmet Arıcan, Mücahid Osman Yücel, and                and Muhammad Umair Arshad. 2023. Multi-modal
  Raşit Emin Dalaslan. 2025. Comparative evaluation           architecture for cricket highlights generation: Using
  of artificial intelligence models gpt-4 and gpt-3.5 in       computer vision and large language model. In 2023
  clinical decision-making in sports surgery and phys-         17th International Conference on Open Source Sys-
  iotherapy: a cross-sectional study. BMC Medical              tems and Technologies (ICOSST), pages 1–6. IEEE.
  Informatics and Decision Making, 25(1):163.
                                                             Alexander Schilling, James Anurathan, Johannes
Mohammadreza Reza Salehi, Jae Sung Park, Aditya                Mühlberger, Felix Gerschner, Manfred Rössle, An-
 Kusupati, Ranjay Krishna, Yejin Choi, Hanna Ha-               dreas Theissler, and Marco Klaiber. 2024. Querying
 jishirzi, and Ali Farhadi. 2024. Actionatlas: A               football matches for event data: Towards using large
 videoqa benchmark for domain-specialized action               language models. In International Sports Analytics
 recognition. Advances in Neural Information Pro-              Conference and Exhibition, pages 216–227. Springer.
 cessing Systems, 37:137372–137402.
                                                             A. Secareanu. 2023. Football events. https://www.ka
Elham Salimi Beni, Mina Mostahfezian, Majid Khor-               ggle.com/datasets/secareanualin/football
  vash, and Davood Nasr Esfahani. 2025. Comprehen-             -events. Accessed: October 5, 2025.
  sive site selection model for sports facilities in iran:
  Leveraging ai language models. Sport Management            Tatsuki Seino, Naoki Saito, Takahiro Ogawa, Satoshi
  Journal.                                                     Asamizu, and Miki Haseyama. 2025. Expert com-
                                                               ment generation considering sports skill level using
N Md Sameer, K Jayavardhan, and Oviya Ramalakshmi              a large multimodal model with video and spatial-
  Iyyappan. 2025. Enhanced cricket commentary using            temporal motion features. Sensors, 25(2):447.
  ai vision and multilingual translation. In 2025 IEEE
  International Conference on Emerging Technologies          Zahra Sepasdar, Sushant Gautam, Cise Mi-
  and Applications (MPSec ICETA), pages 1–6. IEEE.             doglu, Michael A Riegler, and Pål Halvorsen.
                                                               2024a. Enhancing structured-data retrieval with
Victor Sanh, Lysandre Debut, Julien Chaumond, and              graphrag: Soccer data case study. arXiv preprint
  Thomas Wolf. 2019. Distilbert, a distilled version           arXiv:2409.17580.
  of bert: smaller, faster, cheaper and lighter. arXiv
  preprint arXiv:1910.01108.                                 Zahra Sepasdar, Sushant Gautam, Cise Midoglu,
                                                               Michael A Riegler, and Pål Halvorsen. 2024b.
Hakan Saraç, İsmet Tarık Ulusoy, Janset Alpay, Hasan          Soccer-graphrag: Applications of graphrag in soc-
  Ödemiş, and Mustafa Söğüt. 2025. Evaluating the            cer. In International Workshop on Graph-Based
  potential role of ai chatbots in designing personalized      Approaches in Information Retrieval, pages 1–10.
  exercise programs for weight management. Inter-              Springer.
  national Journal of Human–Computer Interaction,
  pages 1–8.                                                 Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. 2020.
                                                               Finegym: A hierarchical video dataset for fine-
Noah Sarfati, Ido Yerushalmy, Michael Chertok, and             grained action understanding. In Proceedings of the
  Yosi Keller. 2023. Generating factually consistent           IEEE/CVF conference on computer vision and pat-
  sport highlights narrations. In Proceedings of the           tern recognition, pages 2616–2625.
  6th International Workshop on Multimedia Content
  Analysis in Sports, pages 15–22.                           Yoonho Shin, Sanghoon Park, Youngsub Han, Byoung-
                                                               Ki Jeon, Soonyoung Lee, and Byung Jun Kang. 2025.
Soham Sarkar, Tadisetty Sai Yashwanth, and Ani-                Soccer-clip: Vision language model for soccer action
  mesh Giri. 2024. Advancing cricket narratives: Ai-           spotting. IEEE Access, 13:44354–44365.
  enhanced advanced journaling in the ipl using lan-
  guage models. In 2024 IEEE International Confer-           Tomas Skerik, Lukas Chrpa, Wolfgang Faber, and
  ence on Electronics, Computing and Communication             Mauro Vallati. 2018. Automated training plan gener-
  Technologies (CONECCT), pages 1–6. IEEE.                     ation for athletes. In 2018 IEEE international confer-
                                                               ence on systems, man, and cybernetics (SMC), pages
Mehdi Houshmand Sarkhoosh, Sushant Gautam, Cise                3865–3870. IEEE.
 Midoglu, Saeed Shafiee Sabet, and Pål Halvorsen.
 2024a. Multimodal ai-based summarization and sto-           Thomas PJ Solomon and Matthew J Laye. 2025. The
 rytelling for soccer on social media. In Proceed-             sports nutrition knowledge of large language model
 ings of the 15th ACM multimedia systems conference,           (llm) artificial intelligence (ai) chatbots: An as-
 pages 485–491.                                                sessment of accuracy, completeness, clarity, qual-
                                                               ity of evidence, and test-retest reliability. PloS one,
Mehdi Houshmand Sarkhoosh, Sushant Gautam, Cise                20(6):e0325982.
 Midoglu, Saeed Shafiee Sabet, Thomas Torjusen, and
 Pål Halvorsen. 2024b. The soccersum dataset for             Haochen Song, Dominik Hofer, Rania Islambouli, Laura
 automated detection, segmentation, and tracking of            Hawkins, Ananya Bhattacharjee, Meredith Franklin,
 objects on the soccer pitch. In Proceedings of the            and Joseph Jay Williams. 2025a. Investigating the
 15th ACM Multimedia Systems Conference, pages                 relationship between physical activity and tailored
 353–359.                                                      behavior change messaging: Connecting contextual

  bandit with large language models. arXiv preprint         Gemini Team, Rohan Anil, Sebastian Borgeaud, Jean-
  arXiv:2506.07275.                                           Baptiste Alayrac, Jiahui Yu, Radu Soricut, Johan
                                                              Schalkwyk, Andrew M Dai, Anja Hauth, Katie Mil-
Sangmin Song, Juhyoung Park, Juhwan Choi, Junho               lican, and 1 others. 2023. Gemini: a family of
  Lee, Kyohoon Jin, and YoungBin Kim. 2025b.                  highly capable multimodal models. arXiv preprint
  Korean football in-game conversation state track-           arXiv:2312.11805.
  ing dataset for dialogue and turn level evaluation.
  Engineering Applications of Artificial Intelligence,      Mistral AI Team. 2024. Mistral-large-instruct-2411:
  139:109572.                                                 A 123b parameter dense language model. https:
                                                             //huggingface.co/mistralai/Mistral-Large
SportDevs. 2025. Handball api. https://sportdevs.            -Instruct-2411. Accessed: October 5, 2025.
  com/handball. Accessed: October 5, 2025.                  Qwen Team and 1 others. 2024. Qwen2 technical report.
                                                              arXiv preprint arXiv:2407.10671, 2:3.
Sportsvision. 2025. Nsva subset: Basketball video-text
  dataset. https://huggingface.co/datasets/sp               Charlton Teo. 2025. Enhancing sports strategy with
  ortsvision/nsva_subset. Hugging Face.                       video analytics and data mining: Assessing the effec-
                                                              tiveness of multimodal llms in tennis video analysis.
Gina Sprint. 2024. Social networks and large language         arXiv preprint arXiv:2507.02904.
  models for division i basketball game winner predic-
  tion. IEEE Access, 12:84774–84784.                        Romal Thoppilan, Daniel De Freitas, Jamie Hall, Noam
                                                              Shazeer, Apoorv Kulshreshtha, Heng-Tze Cheng,
Aarohi Srivastava, Abhinav Rastogi, Abhishek Rao,             Alicia Jin, Taylor Bos, Leslie Baker, Yu Du, and
  Abu Awal Shoeb, Abubakar Abid, Adam Fisch,                  1 others. 2022. Lamda: Language models for dialog
  Adam R Brown, Adam Santoro, Aditya Gupta, Adri              applications. arXiv preprint arXiv:2201.08239.
  Garriga-Alonso, and 1 others. 2023. Beyond the
                                                            Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier
  imitation game: Quantifying and extrapolating the
                                                              Martinet, Marie-Anne Lachaux, Timothée Lacroix,
  capabilities of language models. Transactions on
                                                              Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal
  machine learning research.
                                                              Azhar, and 1 others. 2023a. Llama: Open and ef-
                                                              ficient foundation language models. arXiv preprint
Aleksander Theo Strand, Sushant Gautam, Cise Mi-
                                                              arXiv:2302.13971.
  doglu, and Pål Halvorsen. 2024a. Soccer information
  retrieval via natural queries using soccerrag. In 2024    Hugo Touvron, Louis Martin, Kevin Stone, Peter Al-
  International Conference on Content-Based Multime-          bert, Amjad Almahairi, Yasmine Babaei, Nikolay
  dia Indexing (CBMI), pages 1–5. IEEE.                       Bashlykov, Soumya Batra, Prajjwal Bhargava, Shruti
                                                              Bhosale, and 1 others. 2023b. Llama 2: Open foun-
Aleksander Theo Strand, Sushant Gautam, Cise Mi-              dation and fine-tuned chat models. arXiv preprint
  doglu, and Pål Halvorsen. 2024b. Soccerrag: Multi-          arXiv:2307.09288.
  modal soccer information retrieval via natural queries.
  In 2024 International Conference on Content-Based         Eren Unlu. 2023. Footgpt: A large language model
  Multimedia Indexing (CBMI), pages 1–7. IEEE.                development experiment on a minimal setting. arXiv
                                                              preprint arXiv:2308.08610.
Attila Szabo. 2023. Chatgpt is a breakthrough in science
  and education but fails a test in sports and exercise     Monica Vahdati, Kamran Gholizadeh HamlAbadi,
  psychology. Baltic Journal of Sport and Health Sci-        Fedwa Laamarti, and Abdulmotaleb El Saddik. 2025.
  ences, 1(128):25–40.                                       A multi-agent digital twin framework for ai-driven
                                                             fitness coaching. In Proceedings of the 2025 ACM
Changli Tang, Yixuan Li, Yudong Yang, Jimin Zhuang,          International Conference on Interactive Media Expe-
  Guangzhi Sun, Wei Li, Zejun Ma, and Chao Zhang.            riences, pages 380–385.
  2025a. video-salmonn 2: Captioning-enhanced               Chien Van Nguyen, Xuan Shen, Ryan Aponte, Yu Xia,
  audio-visual large language models. arXiv preprint          Samyadeep Basu, Zhengmian Hu, Jian Chen, Mihir
  arXiv:2506.15220.                                           Parmar, Sasidhar Kunapuli, Joe Barrow, and 1 oth-
                                                              ers. 2025. A survey on small language models. In
Changli Tang, Yixuan Li, Yudong Yang, Jimin Zhuang,           Proceedings of the 15th International Conference on
  Guangzhi Sun, Wei Li, Zujun Ma, and Chao Zhang.             Recent Advances in Natural Language Processing-
  2024. Enhancing multimodal llm for detailed and ac-         Natural Language Processing in the Generative AI
  curate video captioning using multi-round preference        Era, pages 807–821.
  optimization. arXiv preprint arXiv:2410.06682.
                                                            Corneel Vandelanotte, Stewart Trost, Danya Hodgetts,
Zhenhui Tang, Jiahao Li, Ping Guo, Bowen Tian,                Tasadduq Imam, Mamunur Rashid, Quyen G To,
  Qingjun Xing, Xuyang Xing, and Peng Wang. 2025b.            and Carol Maher. 2023. Increasing physical activity
  Fitnessagent: A unified agent framework for open-set        using an just-in-time adaptive digital assistant sup-
  and personalized fitness evaluation. In 2025 IEEE In-       ported by machine learning: a novel approach for
  ternational Conference on Robotics and Automation           hyper-personalised mhealth interventions. Journal of
  (ICRA), pages 12437–12444. IEEE.                            Biomedical Informatics, 144:104435.

Madhurima Vardhan, Narayan Hegde, Srujana Merugu,           Wei-Yao Wang, Yung-Chang Huang, Tsi-Ui Ik, and
 Shantanu Prabhat, Deepak Nathani, Martin Senevi-            Wen-Chih Peng. 2023. Shuttleset: A human-
 ratne, Nur Muhammad, Pranay Reddy, Sriram                   annotated stroke-level singles dataset for badminton
 Lakshminarasimhan, Rahul Singh, and 1 others.               tactical analysis. In Proceedings of the 29th ACM
 2022. Walking with pace-personalized and auto-              SIGKDD Conference on Knowledge Discovery and
 mated coaching engine. In Proceedings of the 30th           Data Mining, pages 5126–5136.
 ACM Conference on User Modeling, Adaptation and
 Personalization, pages 57–68.                              Weihan Wang, Zehai He, Wenyi Hong, Yean Cheng, Xi-
                                                              aohan Zhang, Ji Qi, Ming Ding, Xiaotao Gu, Shiyu
Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob              Huang, Bin Xu, and 1 others. 2025c. Lvbench: An
  Uszkoreit, Llion Jones, Aidan N Gomez, Łukasz               extreme long video understanding benchmark. In
  Kaiser, and Illia Polosukhin. 2017. Attention is all        Proceedings of the IEEE/CVF International Confer-
  you need. Advances in neural information processing         ence on Computer Vision, pages 22958–22967.
  systems, 30.                                              Xidong Wang, Dingjie Song, Shunian Chen, Junying
                                                              Chen, Zhenyang Cai, Chen Zhang, Lichao Sun, and
Adarsh Vijayakumar, Amal Toms, and Senthil Vadivu.            Benyou Wang. 2025d. LongLLaVA: Scaling multi-
  2025. Player tracking-integrated soccer game com-           modal LLMs to 1000 images efficiently via a hy-
  mentary generation. IJSAT-International Journal on          brid architecture. In Findings of the Association
  Science and Technology, 16(2).                              for Computational Linguistics: EMNLP 2025, pages
                                                              21419–21436, Suzhou, China. Association for Com-
Felix Wachholz, Stefano Manno, Daniel Schlachter,             putational Linguistics.
  Nicole Gamper, and Martin Schnitzer. 2025. Accep-
  tance and trust in ai-generated exercise plans among      Yi Wang, Yinan He, Yizhuo Li, Kunchang Li, Jiashuo
  recreational athletes and quality evaluation by experi-     Yu, Xin Ma, Xinhao Li, Guo Chen, Xinyuan Chen,
  enced coaches: a pilot study. BMC Research Notes,           Yaohui Wang, and 1 others. 2024b. Internvid: A
  18(1):112.                                                   large-scale video-text dataset for multimodal under-
                                                               standing and generation. In The Twelfth International
Henning Wackerhage and Brad J Schoenfeld. 2021. Per-          Conference on Learning Representations.
  sonalized, evidence-informed training plans and exer-
  cise prescriptions for performance, fitness and health.   Youze Wang, Zijun Chen, Ruoyu Chen, Shishen Gu,
  Sports Medicine, 51(9):1805–1813.                           Wenbo Hu, Jiayang Liu, Yinpeng Dong, Hang Su,
                                                              Jun Zhu, Meng Wang, and 1 others. 2026. Bench-
Fengshun Wang, Qiurui Wang, and Dan Chen. 2025a.              marking trustworthiness in multimodal llms for video
  From beats to scores: A multi-modal framework for           understanding. In Proceedings of the AAAI Con-
  comprehensive figure skating assessment. In Pro-            ference on Artificial Intelligence, volume 40, pages
  ceedings of the Computer Vision and Pattern Recog-          37979–37987.
  nition Conference, pages 5905–5914.                       Yuping Wang and Xinyan Wang. 2024. Artificial intelli-
                                                              gence in physical education: comprehensive review
Henry Wang, Sirajus Salekin, Jake Lee, Ross Claytor,          and future teacher training strategies. Frontiers in
  Shinan Zhang, and Michael Chi. 2025b. Agentic gen-          public health, 12:1484848.
  erative ai for media content discovery at the national
  football league.                                          Zefeng Wang, Yueke Hu, Jiaxi Liu, and Lianxin Hu.
                                                              2024c. Impact of chatgpt technology on sports indus-
Jiaan Wang, Zhixu Li, Qiang Yang, Jianfeng Qu, Zhi-           try. Journal of New Media and Economics, 1(4):29–
   gang Chen, Qingsheng Liu, and Guoping Hu. 2021.            37.
   Sportssum2. 0: Generating high-quality sports news
   from live text commentary. In Proceedings of the         Zhe Wang, Petar Veličković, Daniel Hennes, Nenad
   30th ACM International Conference on Information           Tomašev, Laurel Prince, Michael Kaisers, Yoram
   & Knowledge Management, pages 3463–3467.                   Bachrach, Romuald Elie, Li Kevin Wenliang, Fed-
                                                              erico Piccinini, and 1 others. 2024d. Tacticai: an ai
Jiaan Wang, Zhixu Li, Tingyi Zhang, Duo Zheng, Jian-          assistant for football tactics. Nature communications,
   feng Qu, An Liu, Lei Zhao, and Zhigang Chen. 2022.         15(1):1906.
   Knowledge enhanced sports game summarization.            Zihan Wang and Naoki Yoshinaga. 2024. Commentary
   In Proceedings of the Fifteenth ACM International          generation from data records of multiplayer strategy
   Conference on Web Search and Data Mining, pages            esports game. In Proceedings of the 2024 Conference
   1045–1053.                                                 of the North American Chapter of the Association for
                                                              Computational Linguistics: Human Language Tech-
Peng Wang, Shuai Bai, Sinan Tan, Shijie Wang, Zhi-            nologies (Volume 4: Student Research Workshop),
  hao Fan, Jinze Bai, Keqin Chen, Xuejing Liu, Jialin         pages 263–271.
  Wang, Wenbin Ge, and 1 others. 2024a. Qwen2-
  vl: Enhancing vision-language model’s perception          Jad Washif, Jeffrey Pagaduan, Carl James, Ismail Der-
  of the world at any resolution. arXiv preprint              gaa, and Christopher Beaven. 2024. Artificial in-
  arXiv:2409.12191.                                           telligence in sport: Exploring the potential of using

  chatgpt in resistance training prescription. Biology         for multimodal large language models. In The Thir-
  of sport, 41(2):209–220.                                     teenth International Conference on Learning Repre-
                                                               sentations.
Indika Wickramasinghe. 2025. Assessing the accuracy
   of large language models in extracting latest cricket     Jingfei Xia, Mingchen Zhuge, Tiantian Geng, Shun Fan,
   information. Scientific Journal of Sport and Perfor-         Yuantai Wei, Zhenyu He, and Feng Zheng. 2023.
   mance, 4(2):268–284.                                         Skating-mixer: Long-term sport audio-visual mod-
                                                                eling with mlps. In Proceedings of the AAAI Con-
Sam Wiseman, Stuart M Shieber, and Alexander M                  ference on Artificial Intelligence, volume 37, pages
  Rush. 2017. Challenges in data-to-document gen-               2901–2909.
  eration. In Proceedings of the 2017 Conference on
  Empirical Methods in Natural Language Processing,          Liuyue Xie, George Z Wei, Avik Kuthiala, Ce Zheng,
  pages 2253–2263.                                             Ananya Bal, Mosam Dabhi, Liting Wen, Taru
                                                               Rustagi, Ethan Lai, Sushil Khyalia, and 1 others.
Claes Wohlin. 2014. Guidelines for snowballing in sys-         2025. Maverix: Multimodal audio-visual evaluation
  tematic literature studies and a replication in software     reasoning index. arXiv preprint arXiv:2503.21699.
  engineering. In Proceedings of the 18th international
  conference on evaluation and assessment in software        Qingjun Xing, Xuyang Xing, Ping Guo, Zhenhui Tang,
  engineering, pages 1–10.                                     and Yanfei Shen. 2025. Llm-fms: A fine-grained
                                                               dataset for functional movement screen action quality
Zeyu Xi, Ge Shi, Xuefen Li, Junchi Yan, Zun Li, Lifang         assessment. PloS one, 20(3):e0313707.
  Wu, Zilin Liu, and Liang Wang. 2025a. A simple
  yet effective knowledge guided method for entity-          Chengming Xu, Yanwei Fu, Bing Zhang, Zitian Chen,
  aware video captioning on a basketball benchmark.            Yu-Gang Jiang, and Xiangyang Xue. 2019. Learning
  Neurocomputing, 619:129177.                                  to score figure skating sport videos. IEEE transac-
                                                               tions on circuits and systems for video technology,
Zeyu Xi, Haoying Sun, Yaofei Wu, Junchi Yan, Hao-              30(12):4578–4590.
  ran Zhang, Lifang Wu, Liang Wang, and Changwen
  Chen. 2025b. Player-centric multimodal prompt gen-         Jinglin Xu, Yongming Rao, Xumin Yu, Guangyi Chen,
  eration for large language model based identity-aware         Jie Zhou, and Jiwen Lu. 2022. Finediving: A fine-
  basketball video captioning. In Proceedings of the            grained dataset for procedure-aware action quality
  IEEE/CVF International Conference on Computer                 assessment. In Proceedings of the IEEE/CVF con-
  Vision, pages 24330–24339.                                    ference on computer vision and pattern recognition,
                                                                pages 2949–2958.
Haotian Xia, Haonan Ge, Junbo Zou, Hyun Woo Choi,
                                                             Ruyi Xu, Guangxuan Xiao, Yukang Chen, Liuning He,
  Xuebin Zhang, Danny Suradja, Botao Rui, Ethan
                                                               Kelly Peng, Yao Lu, and Song Han. 2026. Stream-
  Tran, Wendy Jin, Zhen Ye, Xiyang Lin, Christopher
                                                               ingVLM: Real-time understanding for infinite video
  Lai, Shengjie Zhang, Junwen Miao, Shichao Chen,
                                                               streams. In The Fourteenth International Conference
  Rhys Tracy, Vicente Ordonez, Weining Shen, and
                                                               on Learning Representations.
  Hanjie Chen. 2026. Sportr: A benchmark for multi-
  modal large language model reasoning in sports. In         Xiaohan Xu, Ming Li, Chongyang Tao, Tao Shen,
  The Fourteenth International Conference on Learn-            Reynold Cheng, Jinyang Li, Can Xu, Dacheng Tao,
  ing Representations.                                         and Tianyi Zhou. 2024a. A survey on knowledge
                                                               distillation of large language models. arXiv preprint
Haotian Xia, Zhengbang Yang, Yuqing Wang, Rhys                 arXiv:2402.13116.
  Tracy, Yun Zhao, Dongdong Huang, Zezhi Chen, Yan
  Zhu, Yuan-Fang Wang, and Weining Shen. 2024a.              Yang Xu, Qiankun Liu, Jiaxue Pang, Chunlu Zeng, Xi-
  Sportqa: A benchmark for sports understanding in             aoqing Ma, Pengyao Li, Li Ma, Juju Huang, and Hui
  large language models. In Proceedings of the 2024            Xie. 2024b. Assessment of personalized exercise pre-
  Conference of the North American Chapter of the              scriptions issued by chatgpt 4.0 and intelligent health
  Association for Computational Linguistics: Human             promotion systems for patients with hypertension co-
  Language Technologies (Volume 1: Long Papers),               morbidities based on the transtheoretical model: A
  pages 5061–5081.                                             comparative analysis. Journal of Multidisciplinary
                                                               Healthcare, pages 5063–5078.
Haotian Xia, Zhengbang Yang, Yun Zhao, Yuqing
  Wang, Jingxi Li, Rhys Tracy, Zhuangdi Zhu, Yuan-           Linting Xue, Noah Constant, Adam Roberts, Mihir Kale,
  fang Wang, Hanjie Chen, and Weining Shen. 2024b.             Rami Al-Rfou, Aditya Siddhant, Aditya Barua, and
  Language and multimodal models in sports: a sur-             Colin Raffel. 2021. mt5: A massively multilingual
  vey of datasets and applications. arXiv preprint             pre-trained text-to-text transformer. In Proceedings
  arXiv:2406.12252.                                            of the 2021 Conference of the North American Chap-
                                                               ter of the Association for Computational Linguistics:
Haotian Xia, Zhengbang Yang, Junbo Zou, Rhys Tracy,            Human Language Technologies, pages 483–498.
  Yuqing Wang, Chi Lu, Christopher Lai, Yanjun He,
  Xun Shao, Zhuoqing Xie, and 1 others. 2025. Sportu:        ShuHang Xun, Sicheng Tao, Jungang Li, Yibo Shi,
  A comprehensive sports understanding benchmark               Zhixin Lin, Zhanhui Zhu, Yibo Yan, Hanqian Li,

  LingHao Zhang, Shikang Wang, and 1 others. 2025.          Tianyu Yu, Yuan Yao, Haoye Zhang, Taiwen He, Yifeng
  Rtv-bench: Benchmarking mllm continuous percep-              Han, Ganqu Cui, Jinyi Hu, Zhiyuan Liu, Hai-Tao
  tion, understanding and reasoning through real-time          Zheng, Maosong Sun, and 1 others. 2024. Rlhf-v:
  video. In The Thirty-ninth Annual Conference on              Towards trustworthy mllms via behavior alignment
  Neural Information Processing Systems Datasets and           from fine-grained correctional human feedback. In
  Benchmarks Track.                                            Proceedings of the IEEE/CVF Conference on Com-
                                                               puter Vision and Pattern Recognition, pages 13807–
Songyuan Yang, Weijiang Yu, Wenjing Yang, Xinwang             13816.
  Liu, Huibin Tan, Long Lan, and Nong Xiao. 2025a.
  Wildvideo: Benchmarking lmms for understanding            Huaying Yuan, Zheng Liu, Yueze Wang, Junjie Zhou,
  video-language interaction. IEEE Transactions on            Zhengyang Liang, Bo Zhao, Zhao Cao, Ji-Rong Wen,
  Pattern Analysis and Machine Intelligence.                  Zhicheng Dou, and 1 others. 2025. Momentseeker:
                                                              A task-oriented benchmark for long-video moment
Zhoufaran Yang, Yan Shu, Zhifei Yang, Yan Zhang,              retrieval. In The Thirty-ninth Annual Conference on
  Yu Li, Keyang Lu, Gangyan Zeng, Shaohui Liu,                Neural Information Processing Systems Datasets and
  Yu Zhou, and Nicu Sebe. 2025b. Vidtext: Towards             Benchmarks Track.
  comprehensive evaluation for video text understand-
  ing. arXiv preprint arXiv:2505.22810.                     Gabriel Van Zandycke. 2024. Deepsport dataset. http
                                                              s://www.kaggle.com/datasets/gabrielvanza
Wei-Hsin Yeh, Pei Hsin Lin, Yu-An Su, Wen Hsiang              ndycke/deepsport-dataset. Accessed: October
 Cheng, and Lun-Wei Ku. 2023. Maaig: Motion anal-             5, 2025.
 ysis and instruction generation. In Proceedings of the
 5th ACM International Conference on Multimedia in          Benhui Zhang, Junyu Gao, and Yuan Yuan. 2024a. A
 Asia Workshops, pages 1–5.                                   descriptive basketball highlight dataset for automatic
                                                              commentary generation. In Proceedings of the 32nd
Wei-Hsin Yeh, Yu-An Su, Chih-Ning Chen, Yi-Hsueh              ACM international conference on multimedia, pages
 Lin, Calvin Ku, Wenhsin Chiu, Min-Chun Hu, and               10316–10325.
 Lun-Wei Ku. 2025. Coachme: Decoding sport ele-
 ments with a reference-based coaching instruction          Hang Zhang, Xin Li, and Lidong Bing. 2023. Video-
 generation model. In Proceedings of the 63rd An-             llama: An instruction-tuned audio-visual language
 nual Meeting of the Association for Computational            model for video understanding. In Proceedings of
 Linguistics (Volume 1: Long Papers), pages 29126–            the 2023 Conference on Empirical Methods in Nat-
 29151.                                                       ural Language Processing: System Demonstrations,
                                                              pages 543–553.
Caner Yenisoy and Cemal Ersin Silik. 2025. Investi-
  gating esports tourism research using artificial intel-   Haotian Zhang, Cristobal Sciutto, Maneesh Agrawala,
  ligence applications: Chatgpt versus zekai. Tourism         and Kayvon Fatahalian. 2021. Vid2player: Control-
  and Recreation, 7(1):54–68.                                 lable video sprites that behave and appear like profes-
                                                              sional tennis players. ACM Transactions on Graphics
Han Yi, Yulu Pan, Feihong He, Xinyu Liu, Benjamin             (TOG), 40(3):1–16.
  Zhang, Oluwatumininu Oguntola, and Gedas Berta-
                                                            Jiawen Zhang, Dongliang Han, Shuai Han, Heng Li,
  sius. 2025. Exact: A video-language benchmark for
                                                               Wing-Kai Lam, and Mingyu Zhang. 2025a. Chat-
  expert action analysis. In The Thirty-ninth Annual
                                                               match: Exploring the potential of hybrid vision–
  Conference on Neural Information Processing Sys-
                                                               language deep learning approach for the intelligent
  tems Datasets and Benchmarks Track.
                                                               analysis and inference of racket sports. Computer
Ling You, Wenxuan Huang, Xinni Xie, Xiangyi Wei,               Speech & Language, 89:101694.
  Bangyan Li, Shaohui Lin, Yang Li, and Changbo             Kexin Zhang, Yulin Qin, and Baosheng Qin. 2025b.
  Wang. 2025. Timesoccer: An end-to-end multimodal            Rag-llm based evaluation pathway and technological
  large language model for soccer commentary genera-          exploration for the scientific validity of mass fitness.
  tion. In Proceedings of the 33rd ACM International          In Of Papers Presented at 2025 6th Asia Sport Sci-
  Conference on Multimedia, pages 3418–3427.                  ence Conference (ASSC).
Jiashuo Yu, Yue Wu, Meng Chu, Zhifei Ren, Zizheng           Sheng Zhang, Xin Zhang, Hui Wang, Lixiang Guo, and
   Huang, Pei Chu, Ruijie Zhang, Yinan He, Qirui              Shanshan Liu. 2018. Multi-scale attentive interac-
   Li, Songze Li, and 1 others. 2025. Vrbench: A              tion networks for chinese medical question answer
   benchmark for multi-step reasoning in long narra-          selection. IEEE Access, 6:74061–74071.
   tive videos. In Proceedings of the IEEE/CVF In-
   ternational Conference on Computer Vision, pages         Yi-Fan Zhang and Xin-Qiao Liu. 2024. Using chatgpt
   21655–21666.                                               to promote college students’ participation in physi-
                                                              cal activities and its effect on mental health. World
Keunwoo Peter Yu and Joyce Chai. 2025. Temporally-            Journal of Psychiatry, 14(2):330.
  grounded language generation: A benchmark for
  real-time vision-language models. arXiv preprint          YiFan Zhang, Shanglin Lei, Runqi Qiao, Zhuoma
  arXiv:2505.11326.                                           GongQue, Xiaoshuai Song, Guanting Dong, Qiuna

  Tan, Zhe Wei, Peiqing Yang, Ye Tian, and 1 others.          Heqing Zou, Tianze Luo, Guiyang Xie, Fengmao Lv,
  2024b. Multi-dimensional insights: Benchmarking               Guangcong Wang, Junyang Chen, Zhuochen Wang,
  real-world personalization in large multimodal mod-           Hansheng Zhang, Huaijian Zhang, and 1 others. 2024.
  els. arXiv preprint arXiv:2412.12606.                         From seconds to hours: Reviewing multimodal large
                                                                language models on comprehensive long video un-
Yuanhan Zhang, Jinming Wu, Wei Li, Bo Li, Zejun                 derstanding. arXiv preprint arXiv:2409.18938.
  Ma, Ziwei Liu, and Chunyuan Li. 2025c. Llava-
  video: Video instruction tuning with synthetic data.        Paola Zuccolotto. 2025. 11 th mathsport international
  Transactions on Machine Learning Research.                    conference 4-6 june 2025.
Jiawei Zhao, Zhenyu Zhang, Beidi Chen, Zhangyang
   Wang, Anima Anandkumar, and Yuandong Tian.
   2024. Galore: Memory-efficient llm training by
   gradient low-rank projection. In International Con-
   ference on Machine Learning, pages 61121–61143.
   PMLR.
Zhonghan Zhao, Wenhao Chai, Shengyu Hao, Wenhao
  Hu, Guanhong Wang, Shidong Cao, Mingli Song,
  Jenq-Neng Hwang, and Gaoang Wang. 2025. A sur-
  vey of deep learning in sports applications: Percep-
  tion, comprehension, and decision. IEEE Transac-
  tions on Visualization and Computer Graphics.
Diwei Zhou, Justin WL Keogh, Yingliang Ma, Ray-
  mond KY Tong, Abdul R Khan, and Nicholas R
  Jennings. 2025a. Artificial intelligence in sport: A
  narrative review of applications, challenges and fu-
  ture trends. Journal of Sports Sciences, pages 1–16.
Junjie Zhou, Yan Shu, Bo Zhao, Boya Wu, Zhengyang
  Liang, Shitao Xiao, Minghao Qin, Xi Yang, Yong-
  ping Xiong, Bo Zhang, and 1 others. 2025b. Mlvu:
  Benchmarking multi-task long video understanding.
  In Proceedings of the Computer Vision and Pattern
  Recognition Conference, pages 13691–13701.
Kanglei Zhou, Ruizhi Cai, Liyuan Wang, Hubert PH
  Shum, and Xiaohui Liang. 2024. A comprehensive
  survey of action quality assessment: Method and
  benchmark. arXiv preprint arXiv:2412.11149.
Zitang Zhou, Ke Mei, Yu Lu, Tianyi Wang, and Fengyun
   Rao. 2025c. Harmonyset: A comprehensive dataset
   for understanding video-music semantic alignment
   and temporal synchronization. In Proceedings of the
   Computer Vision and Pattern Recognition Confer-
   ence, pages 3152–3162.
Weimo Zhu, Wenguang Geng, Lingling Huang, Xiong
 Qin, Zezhao Chen, and Hai Yan. 2024a. Who could
 and should give exercise prescription: Physicians,
 exercise and health scientists, fitness trainers, or chat-
 gpt? Journal of Sport and Health Science, 13(3):368–
 372.
Xinli Zhu, Zhiqiang Gao, and Xu An Wang. 2025. Full-
  parameter fine-tuning method of llms for sports injury
  prevention and treatment. International Journal of
  Mobile Computing and Multimedia Communications
  (IJMCMC), 16(1):1–14.
Xunyu Zhu, Jian Li, Yong Liu, Can Ma, and Weiping
  Wang. 2024b. A survey on model compression for
  large language models. Transactions of the Associa-
  tion for Computational Linguistics, 12:1556–1577.

         140                                                  133        specific studies.
         120
         100                                                             A.2   Iterative Snowballing Procedure
                                                     78
Papers




          80
          60                                                             Starting from these seed papers, we performed iter-
          40                                                             ative forward and backward snowballing to expand
                                              25
          20
                  1      1      3                                        our corpus. To manage the scale of the literature
           0
                 2020   2021   2022          2023   2024     2025        and ensure precision, we applied a specific Boolean
                                      Year                 (Jan. Jul.)
                                                                         query as a filtering mechanism during the forward
Figure 4: Papers on large models in sports over the years                pass.
(data for 2025 is up to July).                                           Backward Snowballing. We scrutinized the refer-
A          Methodology for Literature Selection                          ence lists of the included papers to uncover relevant
                                                                         prior studies and foundational works.
In this section, we detail the systematic methodol-                      Forward Snowballing. We leveraged Google
ogy employed for literature identification, screen-                      Scholar’s “Cited by” feature to access the cita-
ing, and selection. To capture the fragmented                            tion list of each paper. To efficiently filter out
and rapidly evolving landscape of large mod-                             out-of-domain works from the large volume of cita-
els in sports, we adopted a systematic snow-                             tions, we enabled the “Search within citing articles”
balling methodology (Wohlin, 2014), adhering                             option and applied the following Boolean search
to the reporting standards of the Preferred Re-                          string:
porting Items for Systematic Reviews and Meta-
Analysis (PRISMA) statement (Page et al., 2021).                           "Sports" AND ("Large Language Model" OR "LLM"
This dual-direction strategy (leveraging both ref-                         OR "GPT" OR "BERT" OR "T5")
erence lists and citation networks) is particularly
                                                                             This step allowed us to strictly identify studies
effective for interdisciplinary fields such as large
                                                                         that integrate large models within sports contexts,
models in sports, ensuring high relevance by trac-
                                                                         capturing the latest research developments up to
ing semantic connections rather than relying solely
                                                                         July 2025.
on keyword indexing.
                                                                         Iteration & Saturation. Newly identified papers
A.1            Construction of the Start Set                             that met the inclusion criteria were added to the set
                                                                         and treated as new seeds. This cycle was repeated
The effectiveness of snowballing relies heavily on                       until theoretical saturation was reached (i.e., the
the quality of the initial start set. Instead of a broad,                filtered search yielded no new relevant papers).
potentially noisy keyword search, we established
our foundation by identifying 3 highly relevant and                      A.3   Inclusion and Exclusion Criteria
comprehensive survey papers based on domain ex-                          To isolate relevant studies from the retrieved pool,
pertise (Xia et al., 2024b; Zhou et al., 2025a; Zhao                     we applied the following rigorous filters across four
et al., 2025). These papers serve as our "seeds" for                     dimensions:
initiating the iterative snowballing process. These                      Research Topic. We included studies that tar-
papers were chosen for their:                                            get tasks within the sports domain or involve
Comprehensiveness. Collectively, they cover the                          sports data analysis, provided that they utilize large
entire spectrum from traditional deep learning to                        models (e.g., LLMs, MLLMs) as a core method-
modern large models.                                                     ological component. To maintain the survey’s spe-
Recency. All selected seeds were published in                            cific focus on the era of large models, we excluded
2024–2025, ensuring the survey is anchored in the                        studies that rely solely on traditional deep learn-
most current research landscape.                                         ing architectures (e.g., CNNs, LSTMs) without the
Academic Standing. The set combines rigor-                               integration of large models.
ous articles from premier journals with pioneering                       Publication Type. To ensure technical depth, sci-
preprints that address the rapid evolution of large                      entific rigor, and mitigate the risk of low-quality
models before formal publication cycles.                                 evidence, we restricted our selection to full-length
Connectivity. They serve as central hubs in the                          academic contributions. Included works comprise
citation network, linking to a wide range of task-                       peer-reviewed conference and journal papers, as

well as cutting-edge preprints that represent the        Masagca, 2025; Lederman et al., 2025), including
latest advancements in the field. We excluded non-       weight management (Saraç et al., 2025), resistance
technical documents such as editorials, posters, ex-     and jump training (Washif et al., 2024; Havers et al.,
tended abstracts, opinion pieces, and short papers       2025; Pajo et al., 2025), upper body and core train-
that lacked sufficient implementation details or ex-     ing (CANUZAKOV et al., 2025; Erol and Arıkan,
perimental validation.                                   2024), and nutritional strategies for ultra-endurance
Time Window. We defined a specific temporal              sports (Puce et al., 2024; Solomon and Laye, 2025).
scope to align with the emergence and proliferation      LLMs can also help trainers develop fitness pro-
of large models. The search and inclusion window         grams for specific patient populations, including
was strictly defined from January 1, 2020, to July       obese people (Li et al., 2025c; Philuek et al., 2025),
31, 2025. Although the final search and screen-          those with chronic diseases (Xu et al., 2024b; Onan
ing process was executed on October 4, 2025, we          et al., 2025; Akrimi et al., 2025), and those with
enforced this cutoff date to ensure a consistent time-   epilepsy (Rocha-Silva et al., 2024, 2025). In terms
frame for data analysis.                                 of methods, some studies employ digital twins with
Language. To ensure accessibility and consistent         multimodal outputs (Vahdati et al., 2025), behav-
analysis, we included only articles written in En-       ioral science theories (Hegde et al., 2024; Jörke
glish. Studies published in other languages were         et al., 2025; Dindorf et al., 2025), and RAG tech-
excluded.                                                nology (Zhang et al., 2025b; Ko et al., 2025); in
                                                         terms of effectiveness, some emphasize the im-
A.4    Selection Results                                 portance of personalization and contextual under-
Throughout the iterative forward and backward            standing (Dergaa et al., 2024; Zhu et al., 2024a;
snowballing process, we examined a cumulative            Han, 2025), focus on acceptance, trust, and qual-
total of approximately 2,200 candidate records. Af-      ity (Düking et al., 2024; Wachholz et al., 2025),
ter rigorously applying the inclusion and exclusion      and foster user self-reflection (Li et al., 2025f). In
criteria to these candidates, a final set of 241 core    addition, some studies have designed AI coaches
academic papers was selected for this survey. The        tailored to the specific requirements of individual
rapid growth trend and temporal distribution of          sports, such as boxing (Bullard et al., 2025) and
these included works are illustrated in Figure 4.        table tennis (Ma et al., 2025a,b). Within these
                                                         sport-specific domains, two prominent tasks have
B     More Details on Large Model                        emerged to provide professional-grade feedback.
      Applications in Sports                             One is expert commentary generation, which uti-
                                                         lizes MLLMs to provide evaluative insights and
This section serves as a comprehensive supplement        skill-level-aware feedback for basketball (Seino
to Section 2, offering a detailed literature review      et al., 2025) and soccer (Ashutosh et al., 2025)
of specific studies and methodologies. Given that        based on video demonstrations. The other is mo-
task definitions, analyses of large model–related        tion instruction generation, where frameworks like
technologies, and common evaluation metrics have         MAAIG (Yeh et al., 2023) and the reference-based
been elaborated in the main text, this section will      CoachMe (Yeh et al., 2025) automatically derive
focus on systematically listing the specific con-        technical corrective guidance from 3D skeletal data
tributions and relevant content of each research         to assist athletes in figure skating and boxing.
work. The organization follows the taxonomy illus-       Sports Injury and Rehabilitation. Diagnos-
trated in Figure 2, detailing applications across the    ing and treating sports injuries necessitates ex-
6 stakeholder groups and 19 specific tasks.              tensive interdisciplinary knowledge, and LLMs
                                                         have demonstrated a broad understanding of this
B.1    Applications for Athletes and Trainers            domain (Hasnain et al., 2023; Lotfi and Madani,
Exercise and Training Plans. Recent AI coaches           2024), encompassing orthopedics (Fayed et al.,
powered by LLMs have significantly streamlined           2023) and sports rehabilitation (McBee et al., 2023,
the generation of effective training plans. Many         2024). Specifically, these models assist in provid-
works have used LLMs to generate exercise pre-           ing preventive advice (Zhu et al., 2025), identify-
scriptions for various health conditions and fit-        ing and labeling medical information (Brogly et al.,
ness goals (Cavazzotto et al., 2024; Cosentino           2025), and supporting diagnostic imaging (Lotfi
et al., 2024; Puce et al., 2025; Papini et al., 2025b;   and Madani, 2024) and data processing (Musat

et al., 2024). Furthermore, they play a crucial role      and program scores, providing critical support for
in clinical decision-making (Saglam et al., 2025),        both athlete training and referee judging (Wang
surgical treatment planning (Cheng et al., 2023),         et al., 2025a).
and enabling patient outcome prediction (Ahsan,           Sports Tactics and Strategies. Early work in
2023) and medical oversight.                              this field was largely text-centric, converting struc-
Sports Psychology and Behavior. LLMs have                 tured data into natural language for tactical mod-
demonstrated initial potential in this field, capable     eling, such as fine-tuning LLMs on event se-
of answering sports-related questions (Vandelan-          quences (Caron and Müller, 2023), transform-
otte et al., 2023), assessing cognitive abilities (Zuc-   ing cycling commentary into graph representa-
colotto, 2025), and summarizing psychological the-        tions (Janssens et al., 2024), or parsing play-by-
ories (Oliver and Guiller, 2025). A significant line      play logs into spatial spray charts (Michielssen
of research integrates these models with wearable         et al., 2024). Subsequent studies have examined the
technology for real-time monitoring and behavioral        analytical reasoning of LLMs, including comput-
modeling (Ferrara, 2024; Imran et al., 2024; Ji et al.,   ing team scores from play-by-play data (Hu et al.,
2024; Merrill et al., 2026). Furthermore, LLMs pro-       2024c) and aggregating narratives for score infer-
vide assistance in specialized areas such as manag-       ence (Hu et al., 2024d). More recent approaches
ing exercise addiction (Szabo, 2023) and facilitate       integrate diverse structural and spatial informa-
behavioral interventions by enhancing motivation          tion for richer tactical reasoning, utilizing sketch-
for sports participation (Song et al., 2025a) and         based LLM agents for interactive tactic design (Liu
delivering sleep education (Masur et al., 2025).          et al., 2024c), graph LLMs for zero-shot generaliza-
                                                          tion (Lingrui et al., 2025), and multi-agent systems
B.2   Applications for Coaches and Educators              that combine video detection with statistical infer-
Action Spotting and Recognition. In this task,            ence (Zhang et al., 2025a).
the majority of approaches employ MLLMs to                Game and Player Performance Prediction. Early
facilitate direct action spotting and recognition.        research for this task predominantly utilized BERT-
Specific methodologies include keyframe sam-              based models (Devlin et al., 2019) to predict spe-
pling (Kodathala et al., 2025), contrastive pre-          cific player actions or traits, such as forecast-
training (Shin et al., 2025), and domain adapta-          ing badminton strokes from skeleton poses (Ibh
tion (Jiang et al., 2025b), primarily focusing on soc-    et al., 2024) and analyzing NBA players’ perfor-
cer. Applications extend to other sports, with stud-      mance deviations based on pre-game interview
ies fine-tuning MLLMs for rally-sequence recog-           transcripts (Oved et al., 2020). More recent ad-
nition in tennis (Teo, 2025), utilizing high-frame-       vancements leverage LLMs to synthesize diverse
rate modeling for gymnastics and diving (Li et al.,       data sources for broader game outcome predic-
2025e), and performing scene-level classification         tions. Specific applications include predicting bas-
in rugby (Nonaka et al., 2024). Beyond visual-            ketball results via in-context learning on social me-
centric approaches, textual signals such as com-          dia data (Sprint, 2024), explaining handball match
mentary have also been leveraged for spotting             outcomes through feature attribution summariza-
tasks (Chakraborty et al., 2025). Additionally,           tion (Felice, 2024), and fusing features from multi-
benchmarks like ActionAtlas (Salehi et al., 2024)         modal pre-match reports to enhance cricket score
and F³Set (Liu et al., 2025) provide platforms for        predictions (Bhatnagar and Bhatnagar, 2025).
evaluating fine-grained recognition capabilities.         Sports Education. In this domain, LLMs are ex-
Sports Action Quality Assessment. Recent en-              tensively applied to assist educators with lesson
deavors in this domain focus on fine-tuning large         planning (Genç, 2023; Wang and Wang, 2024), de-
multimodal models to facilitate personalized fit-         signing interactive activities (Cui et al., 2025), pro-
ness evaluation (Dibenedetto et al., 2025). Re-           viding formative feedback (Keiper et al., 2023),
searchers have also proposed unified agent frame-         and automating assignment creation (Kauppinen,
works tailored for open-set and user-specific assess-     2024). Research also emphasizes curricular sup-
ments (Tang et al., 2025b), and established fine-         port through automated visualization, synthetic
grained datasets incorporating LLM-based evalu-           dataset creation (Fazackerley et al., 2025), and
ations for functional movement screening (Xing            sensing-driven feedback mechanisms (Gao et al.,
et al., 2025). In specific sports such as figure skat-    2025b). Furthermore, student-centered applica-
ing, MLLMs have been used to quantify technical           tions focus on personalized exercise planning and

mental health support (Zhang and Liu, 2024), while     play prompting to enhance event classification ac-
other studies investigate the inclusion, trust, and    curacy (Sattar et al., 2023; Kang et al., 2025). Other
acceptance of tools like ChatGPT in educational        works use MLLMs for summary and caption gener-
practice (Chang et al., 2025).                         ation to support social media highlights (Midoglu
                                                       et al., 2024), or for personalized highlight genera-
B.3   Applications for Referees                        tion via simulated watch histories and preference
Sports Refereeing. In this task, large models are      descriptions (Lee et al., 2025).
leveraged to enhance fairness and transparency         Sports News Generation. Early work primarily
in decision-making. A prominent example is X-          focused on summarizing unstructured text com-
VARS (Held et al., 2024), which introduces an          mentary, utilizing LLMs to select and rewrite key
explainable Video Assistant Referee system. By         segments (Wang et al., 2021, 2022) or to extract
fine-tuning MLLMs on expert-annotated foul data,       salient events (Sarkar et al., 2024). Recent ad-
this system provides textual rationales alongside      vancements have extended these capabilities to pro-
decisions, thereby demonstrating clear benefits in     cess structured data, employing chain-of-thought
improving decision accuracy, consistency, and trust    prompting to interpret statistical tables (Chiang
among referees (Held et al., 2025).                    et al., 2025) or leveraging CSV inputs to generate
                                                       comprehensive game reports (Chiang et al., 2024).
B.4   Applications for Fans and Social Media           Beyond summarization, Cheng et al. (2024a) pro-
Sports Commentary Generation. Recent stud-             pose an insight-driven approach where high-level
ies leverage LLMs to automatically produce com-        user queries guide LLMs to construct narrative
mentary, offering fans an enhanced viewing expe-       episodes enriched with data visualizations.
rience. Most approaches adopt an agentic frame-        Sports Narratives and Storytelling. Recent re-
work, where LLMs are prompted with extracted           search in this field focuses on generating factually
match information such as detected key events          consistent highlight narrations through advanced
(Pavlovich et al., 2023; Andrews et al., 2024b,a;      prompt engineering techniques (Sarfati et al., 2023).
Sameer et al., 2025), player and ball tracking         Significant advancements have also been made in
data (Andrews et al., 2024b,a; Vijayakumar et al.,     leveraging multimodal embedded visualizations
2025), player background information (Mori et al.,     and personalized narratives to facilitate tactical un-
2025; Xi et al., 2025b), audio signals (Gautam         derstanding for general audiences (Lee et al., 2024;
et al., 2022), and external knowledge (Li et al.,      Lin et al., 2025). Furthermore, other works adapt
2025d). Beyond agentic frameworks, recent work         narrative generation pipelines to platform-specific
explores end-to-end training to improve quality, ei-   contexts, enabling the production of personalized
ther by fine-tuning MLLMs (Wang and Yoshinaga,         reports and posts designed for large-scale fan inter-
2024; Cook and Karakuş, 2024; Baughman et al.,        action (Sarkhoosh et al., 2024a; Baughman et al.,
2024; Jiang et al., 2025b) or designing novel ar-      2024).
chitectures for better temporal alignment (Zhang       Public Opinion Analysis in Sports. In this
et al., 2024a; Rao et al., 2024; You et al., 2025).    field, LLMs have been applied to identify key
Additionally, efforts target complementary direc-      discussion themes within large-scale social me-
tions like constructing benchmarks (Chen et al.,       dia datasets (Qian et al., 2025b). Significant
2025b; Ge et al., 2024), enabling real-time stream-    progress has been made in performing fine-
ing (Chen et al., 2025b; Ding et al., 2025; Yu         grained sentiment and stance detection via aspect-
and Chai, 2025), supporting multilingual commen-       based analysis (Qian et al., 2025a) and utilizing
tary (Sameer et al., 2025), generating personalized    few-shot prompting to analyze controversial top-
narratives (Andrews et al., 2024a), and advancing      ics (Rauchegger et al., 2024). Additionally, re-
commercial applications (Baughman et al., 2024).       searchers employ social science frameworks com-
Sports Highlight Generation. Most research in          bined with LLMs to examine user acceptance and
this domain employs MLLMs to facilitate high-          perceptions of emerging AI tools within the sports
light generation via key event detection, incorpo-     community (Argan and Dinç, 2025).
rating techniques such as action spotting (Banu        Sports Models and Systems. LLMs have been
et al., 2025) and multimodal fusion with textual       extensively applied to build sports chatbots for in-
encoding (Davids et al., 2025). Some approaches        teractive dialogue (Priya et al., 2024) or co-viewing
explicitly leverage commentary transcripts or role-    experiences (Kim et al., 2025), often incorporat-

ing dialogue state tracking for sports-specific con-    LLMs to analyze complex player datasets (Raskar
texts (Song et al., 2025b). General sports mod-         et al., 2025) and convert unstructured scouting re-
els, particularly for soccer, are developed using       ports into searchable, structured knowledge for-
diverse techniques including fine-tuning (Unlu,         mats. Furthermore, some work combines large
2023; Gautam et al., 2025; Rao et al., 2025b),          models with RAG strategies to optimize the inte-
knowledge graph integration (Chen et al., 2025a),       gration of diverse information sources (Martire and
and multi-agent LLM architectures (Rao et al.,          Ragazzi, 2025).
2025a). In the area of search and retrieval, inter-     Sports Tourism. Large models are increasingly
active agents combine LLMs with offline query           leveraged in this domain to enhance intelligence
understanding and online decision-making (Karat         and personalization, offering solutions for vir-
et al., 2025). Furthermore, RAG systems are uti-        tual guides, information assistants, and commu-
lized to query sports knowledge from natural lan-       nity building (Memon et al., 2025). Research
guage sources (Schilling et al., 2024; Strand et al.,   also highlights the role of these models in im-
2024a,b; Sepasdar et al., 2024a,b; Wang et al.,         proving operational efficiency and fan engagement
2025b). Extended applications also include online       during major events. Notably, LLMs also show
information retrieval for cricket (Wickramasinghe,      strong potential in the specialized sector of esports
2025) and fine-grained video retrieval for sports       tourism (Yenisoy and Silik, 2025).
such as gymnastics and diving (Gupta et al., 2025).
                                                        C     More Details on Datasets for Large
B.5   Applications for Researchers                            Models in Sports
Sports Academic Writing. In fields such as sports
science and medicine, LLMs like ChatGPT are             In this section, we further provide a comprehensive
increasingly utilized to generate outlines, draft ab-   introduction to the datasets for large models in
stracts, and provide grammar and style sugges-          sports, as an extension of the main discussion in
tions (Latzel and Glauner, 2024; Hakam et al.,          Section 3.
2024). However, the literature emphasizes the need
                                                        C.1    Task-Specific Datasets
for caution due to inherent risks in content accu-
racy (Dergaa et al., 2023), the reliability of gener-   This subsection echoes Section 3.1 of the paper and
ated references (Anderson et al., 2023), calculation    provides a further overview of these task-specific
precision (Methnani et al., 2023), and originality.     datasets. Table 3 and Table 4 present the datasets
                                                        related to specific tasks for 5 sports stakeholder
B.6   Applications for the Sports Industry              groups: athletes and trainers, coaches and educa-
Sports Management. Large models are increas-            tors, referees, fans and social media, and the sports
ingly applied to streamline diverse functions within    industry. The information covers dataset names, in-
sports organizations. In financial management, re-      volved sports types, data modalities, methods used
search demonstrates their ability to conduct inter-     in the papers, corresponding large models, best
views, extract key themes, and develop tailored         achieved performance results with their respective
organizational strategies (Haghparast et al., 2024).    evaluation metrics, and the availability of open-
For database management, LLMs are used to struc-        source links, which can be directly accessed by
ture and analyze complex club data to enhance           clicking in the table.
operational efficiency (Merilehto, 2024). In fa-        These datasets are unevenly distributed across
cility management, these models support human-          tasks. From the perspective of target users, datasets
computer dialogue to facilitate site selection and      for coaches and fans are relatively abundant, while
knowledge acquisition (Salimi Beni et al., 2025).       those for referees, researchers, and the sports in-
Furthermore, they are employed to simulate future       dustry are relatively scarce. In terms of task types,
industry scenarios and provide robust support for       early tasks in traditional computer vision and nat-
data-driven strategic decisions (Haghparast et al.,     ural language processing, such as action spotting
2025).                                                  and recognition and sports commentary generation,
Sports Talent Scouting. Large models enhance            have received more research attention and have
this domain by introducing more objective and data-     richer datasets, whereas tasks like public opinion
driven methodologies for athlete evaluation (Ma-        analysis in sports and sports talent scouting lack
teus et al., 2024). Recent research has deployed        open-source data, reflecting an imbalance in schol-

arly focus across different tasks.                      introduced the first large-scale sports question-
These datasets are unevenly distributed across          answering dataset with rich contextual information
sports. Popular sports such as soccer, basketball,      and diverse questions for model training and eval-
and badminton receive more attention and have           uation. The sports understanding subtask in BIG-
richer datasets, whereas niche sports like track and    bench (Srivastava et al., 2023) includes 986 binary-
field, aquatics, and even esports are severely un-      choice questions, primarily testing models’ general
derrepresented. Nevertheless, these underexplored       understanding of sports activities. SportQA (Xia
areas hold research value and warrant further ex-       et al., 2024a) comprises over 70,000 multiple-
pansion and investigation.                              choice questions across three difficulty levels,
These datasets are unevenly distributed across          enabling a comprehensive evaluation of LLMs’
modalities. Video and text are the most common          performance in sports understanding. SPORTU-
modalities in sports datasets, while audio, sensor      text (Xia et al., 2025) and FSBench-Text (Gao
data (e.g., IMU), and skeletal data are relatively      et al., 2025a) assess models’ understanding of rules,
scarce. This reflects the current research focus on     events, and scenarios in 5 major sports and figure
video in the sports domain and also highlights the      skating, respectively.
untapped potential of other modalities.                    For MLLMs, Sports-QA (Li et al., 2026a) is
These datasets are generally used with pre-             the first dataset specifically designed for sports
existing models rather than being used to train         video question answering, advancing the evaluation
or fine-tune models. Most researchers tend to rely      of multimodal models in sports video understand-
on the inherent capabilities of large models, which     ing. SPORTU-video (Xia et al., 2025) covers 7
explains the widespread use of powerful closed-         sports and provides systematic video understanding
source models such as GPT-4 (Achiam et al., 2023).      tasks across three difficulty levels, while Sports-3K-
This trend reflects both the scarcity of sports data    QA (Chen et al., 2025b) includes a broader range
and the significant value of constructing dedicated     of 49 different sports. FSAnno (Gao et al., 2025a)
sports datasets and models, emphasizing the need        constructs a large-scale, multi-task, multimodal fig-
for more attention to the field of large models in      ure skating dataset, while FSBench-Motion (Gao
sports.                                                 et al., 2025a) extends it by adding motion data and
                                                        QA pairs, supporting tasks ranging from single-
C.2     Sports Understanding Datasets                   action analysis to full-performance commentary.
This subsection echoes Section 3.1 and provides a       FineBadminton (He et al., 2025b) is a large-scale
more detailed overview of datasets related to sports    badminton video dataset with fine-grained annota-
understanding tasks for large models. We cover          tions, on which FBBench (He et al., 2025b) evalu-
datasets specifically designed for sports under-        ates models’ fine-grained sports video understand-
standing with large models (§C.2.1), general video      ing. Gym-QA and Diving-QA (Chen et al., 2025a),
understanding datasets that include sports con-         built upon FineGym (Shao et al., 2020) and Fine-
tent (§C.2.2), and other general-purpose datasets       Diving (Xu et al., 2022), respectively, offer new
containing sports-related data (§C.2.3). Table 5        benchmarks for sports video question answering in
presents a comprehensive summary of the first two       gymnastics and diving.
categories of datasets from multiple perspectives,
                                                        C.2.2   General Video Understanding Datasets
including dataset names, covered sports types, data
                                                                Featuring Sports
sources, annotation methods, benchmark availabil-
ity, input modalities, the number and average dura-     In addition to datasets specifically designed for
tion of videos, the number of QA pairs, and open-       sports understanding, many general video under-
source links, which are directly accessible by click-   standing datasets also include sports content, in
ing.                                                    which sports constitute an important component.
                                                           In addition to large-scale, multi-task, and com-
C.2.1    Specialized Sports Understanding               prehensive video understanding datasets (Fu et al.,
         Datasets                                       2025; He et al., 2025a; Yang et al., 2025a), some
Recently, numerous datasets have been developed         focus on specific capabilities. For example, In-
to evaluate and enhance the general sports under-       ternVid (Wang et al., 2024b), FIOVA (Hu et al.,
standing capabilities of large models.                  2024a), and VidText (Yang et al., 2025b) are pri-
   For LLMs, QASports (Jardim et al., 2023)             marily used for video description or subtitle gener-

ation, while Ego-Exo4D (Grauman et al., 2024)
and EgoExoBench (He et al., 2025c) focus on
video understanding from different viewpoints.
LVBench (Wang et al., 2025c), MLVU (Zhou
et al., 2025b), Neptune (Nagrani et al., 2024),
LongVILA_sft (Chen et al., 2025c), and VR-
Bench (Yu et al., 2025) are dedicated to long video
understanding, while E.T. Bench (Liu et al., 2024b),
MotionBench (Hong et al., 2025), and ExAct (Yi
et al., 2025) are used for fine-grained action, skill,
or motion understanding. TUNA (Kong et al.,
2025a) and VideoA11y-40K (Li et al., 2025b) em-
phasize temporal information and dynamic video
understanding, while VideoVista (Li et al., 2024b),
V-STaR (Cheng et al., 2025), MINERVA (Nagrani
et al., 2025), VRBench (Yu et al., 2025), and
CausalStep (Li et al., 2026b) target video reason-
ing tasks such as temporal-spatial, multi-step, and
causal reasoning.
   Furthermore, video-SALMONN-2 (Tang et al.,
2024, 2025a), WorldSense (Hong et al., 2026), Har-
monySet (Zhou et al., 2025c), and MAVERIX (Xie
et al., 2025) focus on joint understanding of au-
dio and video, demonstrating multimodal capabili-
ties; while OVO-Bench (Niu et al., 2025) and RTV-
Bench (Xun et al., 2025) examine the real-time pro-
cessing capabilities of models. In terms of model
capability evaluation, Trust-videoLLMs (Wang
et al., 2026) is used to evaluate the credibility of
video understanding, while SIV-Bench (Kong et al.,
2025b) studies the understanding of social interac-
tion behaviors in videos.
C.2.3    Other General Datasets Featuring
         Sports
Moreover, some other types of general datasets
also contain sports content. To evaluate the image
understanding capabilities of large models, MDI-
Benchmark (Zhang et al., 2024b) collected 514
real images and 1,298 question-answer pairs to
test basic perception and complex reasoning, and
designed sports-related questions for different age
groups. MIP-GAF (Madan et al., 2025) constructed
a large dataset to examine the understanding of key
figures in images, which also includes sports scenes.
Furthermore, to assess the ability of large models as
multimodal search engines, MMSearch (Jiang et al.,
2025a) collected 300 unimodal and multimodal
samples, and MomentSeeker (Yuan et al., 2025)
constructed a dataset consisting of 268 long videos
with an average length of over 1,200 seconds, all
of which focus on sports scenes.

 Task           Dataset               Sports      Modal                Method                  Related Large Model             Performance             Link

                                                                 Athletes and Trainers

     YourSkatingCoach (2024c) Figure Skating  V, T                 MAAIG (2023)                      T5 (2020)               22.08 (METEOR)             ✗
           PACE (2022)           Fitness        T                Hegde et al. (2024)               LaMDA (2022)          3.78 ± 1.00 / 5.00 (Likert)    ✓
       NSCA-CSCS (2025)          Fitness        T                  PH-LLM (2024)               Gemini Ultra 1.0 (2023)          88.00 (Acc)             ✗
          T3Set (2025a)        Table Tennis V, M, T              SenseCoach (2025a)             Llama 3.3-70B (2024)         51.64 (P@6-S1L)            ✓
            SCD (2025)            Soccer        T                    Han (2025)                     BERT (2019)             85.64 (BERTScore)           ✗
 PLA
      Custom Dataset (2025b)   Table Tennis V, I, S, T            Ma et al. (2025b)                 GPT-4 (2023)                67.40 (Acc)             ✓
        Ego-Exo4D (2024)       SC, BK, CL     V, T                ExpertAF (2025)                Llama 3-8B (2024)           49.60 (METEOR)             ✓
        Ego-Exo4D (2024)        Basketball    V, T                Seino et al. (2025)              GPT-4o (2024)             25.60 (METEOR)             ✗
             FS (2025)        Figure Skating                                                                                 26.5 (BERTScore)
                                              S, T                 CoachMe (2025)                    T5 (2020)                                          ✓
             BX (2025)           Boxing                                                                                      36.9 (BERTScore)
           cMedQA2 (2018)                -           T            Zhu et al. (2025)             Qwen2-0.5B (2024)            30.56 (BLEU-4)             ✗
 INJ     Custom Dataset (2025)           -           T           Saglam et al. (2025)              GPT-4 (2023)            47.80 (Cronbach’s α)         ✗
         Custom Dataset (2025)           -           T           Brogly et al. (2025)            phi-3-mini (2024)         34.13 (Spearman’s ρ)         ✗
         Custom Dataset (2026)        Fitness       T               PHIA (2026)                Gemini 1.0 Ultra (2023)          84.20 (Acc)             ✓
 PSY       Capture24 (2021)           Fitness       M              HARGPT (2024)                   GPT-4 (2023)                  79.50 (F1)             ✓
          In-the-Wild (2024)          Fitness      M, T             LLaSA (2024)                 Vicuna-7B (2023)               79.95 (Acc)             ✓

                                                                Coaches and Educators

        Custom Dataset (2024)         Rugby      I, T            Nonaka et al. (2024)            LLaVA-7B (2023)         63.10 ± 2.20 (F1)              ✗
        ActionAtlas v1.0 (2024)      56 Sports    V              Salehi et al. (2024)              GPT-4o (2024)        42.95 ± 2.91 (Acc)              ✓
         NSVA Subset (2025)           BK, AF    V, T               SV3.3B (2025)                Llama 3.2-3B (2024)   85.60 ± 5.20 (BERT F1)            ✓
          FineTennis (2025)           Tennis      V                  Teo (2025)              Video-LLaMA2-7B (2024b)     76.00 (Edit Score)             ✓
         SoccerNet-v2 (2021)          Soccer      V                                                                       75.70 (t-AmAP)
                                                                 Soccer-CLIP (2025)               ViT-B/32 (2021)                                       ✗
ACT         Tennis7 (2021)            Tennis      V                                                                         93.80 (Acc)
             F³Set (2025)           TN, BM, TT  V, T                F³ED (2025)                    GPT-4 (2023)            75.20 (F1elm )               ✓
         Video-MME (2025)          SC,BK,GY,DV  V, T                F-16 (2025e)                LLaVA-OV (2025a)            65.00 (Acc)                 ✓
         SoccerNet-v2 (2021)          Soccer      T            Chakraborty et al. (2025)        Llama 3.1-8B (2024)         64.50 (mAP)                 ✗
         SoccerNet-v2 (2021)          Soccer    V, T             Jiang et al. (2025b)        LLaVA-NeXT-Video (2024a)       63.50 (Acc)                 ✗
           UCI-HAR (2013)             Fitness     M               Gao et al. (2025b)               GPT-4 (2023)             92.30 (Acc)                 ✗
           SoccerNet (2018)           Soccer   V, A, T            Banu et al. (2025)           Video-LLaMA (2023)            87.00 (F1)                 ✗
              Fis-V (2019)                                                                                                 84.00 (Spearman’s ρ)
             FS1000 (2023)         Figure Skating V, A, T        Wang et al. (2025a)             InternVL2 (2024d)         90.00 (Spearman’s ρ)         ✓
             FineFS (2023)                                                                                                 76.00 (Spearman’s ρ)
AQA
          Fitness-AQA (2022)          Fitness      V, T        Dibenedetto et al. (2025)      LLaVA-Video-7B (2025c)           22.82 (mAP)              ✓
              FMS (2025b)             Fitness      V, T         FitnessAgent (2025b)             ChatGLM4 (2024)               39.34 (Acc)              ✗
           LLM-FMS (2025)             Fitness      V, T           Xing et al. (2025)                    -                      91.00 (Acc)
         Custom Dataset (2023)        Soccer        T            TacticalGPT (2023)            GPT-NeoX-20B (2022)              50.00 (Acc)             ✗
         STATS SportVU 2025         Basketball     I, T          Smartboard (2024c)               GPT-4V (2024)                      -                  ✗
         Custom Dataset (2021)       Baseball       T          Michielssen et al. (2024)            Curie (2020)                97.00 (Acc)             ✓
         SportsMetrics (2024c)       BK, AF         T            Hu et al. (2024b,c)              Gemini-Pro 2023            32.30 (∆GScore)            ✓
 TAC
         Custom Dataset (2024)       Cycling        T           Janssens et al. (2024)             GPT-4o (2024)                     -                  ✗
        Custom Dataset (2024d)      Basketball      T            SportsGen (2024d)                 GPT-4o (2024)              98.41 (DnC-10)            ✓
        Custom Dataset (2025a)      Badminton      V, T          ChatMatch (2025a)             GPT-3.5-turbo (2022)             98.84 (Acc)             ✗
        Basketball-Instants 2024    Basketball     I, T          TacticExpert (2025)           Vicuna-7B-v1.5 (2023)         83.33 (Macro F1)           ✗
         Custom Dataset (2020)      Basketball       T            Oved et al. (2020)                BERT (2019)                 58.50 (Acc)             ✗
           ShuttleSet (2023)                                                                                                    54.30 (Acc)
                                    Badminton      V, T         RallyTemPose (2024)                 BERT (2019)                                         ✓
         BadmintonDB (2022)                                                                                                     62.80 (Acc)
PRD
         Custom Dataset (2024)      Basketball      T               Sprint (2024)              GPT-3.5-turbo (2022)             64.90 (Acc)             ✓
           SportDevs (2025)         Handball        T               Felice (2024)               Mistral-7B (2023)              5.20 (RMSE)              ✗
         Custom Dataset (2025)       Cricket       V, T     Bhatnagar and Bhatnagar (2025)    GPT-4o mini (2024), etc.           86.30 (F1)             ✓

                                                                        Referees

 REF    SoccerNet-XFoul (2024)        Soccer       V, T         X-VARS (2024; 2025)            Video-ChatGPT (2024)         3.80 / 5.00 (Likert)        ✓


Table 3: Summary of task-specific sports datasets related to large models, including athletes and trainers, coaches
and educators, and referees. Task: PLA: exercise and training plans, INJ: sports injury and rehabilitation, PSY:
sports psychology and behavior, ACT: action spotting and recognition, AQA: sports action quality assessment, TAC:
sports tactics and strategies, PRD: game and player performance prediction, REF: sports refereeing. Sports: SC:
soccer, BK: basketball, CL: sports climbing, AF: American football, TN: tennis, BM: badminton, TT: table tennis,
GY: gymnastics, DV: diving. Modal: V: video, I: image, A: audio, S: skeleton data, M: IMU data, T: text.

 Task             Dataset                    Sports        Modal              Method                Related Large Model         Performance          Link

                                                             Fans and Social Media

          Custom Dataset (2022)              Soccer       V, A, T   Gautam et al. (2022)                 GPT-3 (2020)        0.31 (ROUGE-L)           ✓
        SN-Caption-test-align (2024)         Soccer        V, T      MatchVoice (2024)                  Llama 3 (2024)          42.00 (CIDEr)         ✓
              LoL19 (2024)                   Esports         T    Wang and Yoshinaga (2024)          Llama 2 13B (2023b)    -4.61 (BARTScore)         ✓
          Custom Dataset (2024b)             Soccer        V, T    AiCommentator (2024b)             GPT-3.5-turbo (2022)     0.56 (Cohen’s d)        ✗
          CommentarySet (2024)         TF,SC,BK,GY,TT,TN V, T          Ge et al. (2024)            InternVL-Chat-2 (2024d)     5.44 (SCORES)          ✗
        Custom Dataset (2015; 2023)          Soccer          T    LLM-Commentator (2024)              LLaMA 7B (2023a)            92.00 (F1)          ✓
                                              Golf                                                    Llama 2 7B (2023b)     99.12 (ROUGE-L)
          Custom Dataset (2024)              Tennis        V, T    Baughman et al. (2024)            Sandstone 3B (2020)     86.80 (ROUGE-L)          ✗
                                        American Football                                             Llama 2 7B (2023b)     86.80 (ROUGE-L)
       BH-Commentary (2024a)                Basketball     V, T      Zhang et al. (2024a)                BERT (2019)            12.19 (CIDEr)         ✓
       SoccerNet-Caption (2023)              Soccer        V, T      TimeSoccer (2025)                Llama 2 7B (2023b)         8.30 (CIDEr)         ✓
CMT
         SoccerNet-V2 (2021)                                                                                                2.59 / 5.00 (Likert)
                                             Soccer         V, T         Jiang et al. (2025b)      Claude 3.5 Sonnet (2025)                           ✗
           WyScout (2024)                                                                                                   2.96 / 5.00 (Likert)
             LFCBI (2025)                    Soccer         V, T          Mori et al. (2025)            GPT-4o (2024)            15.50 (MSE)          ✓
    SoccerTrack-Commentary (2025)            Soccer        V, I, T    Vijayakumar et al. (2025)         GPT-3 (2020)            33.84 (CIDEr)         ✗
      LiveSports-3K-CC (2025b)              49 Sports      V, A, T        LiveCC (2025b)            Qwen2-VL-7B (2024a)       40.08 (Win Rate)        ✓
         SoccerNet-v2 (2021)                 Soccer        V, A, T    SoccerComment (2025d)         Vicuna-7B-v1.5 (2023)       36.58 (CIDEr)         ✗
         NBA-Identity (2025b)                                                                                                  105.30 (CIDEr)
                                           Basketball       V, T        LLM-IAVC (2025b)             Llama 3.2-3B (2024)                              ✓
        VC-NBA-2022 (2025a)                                                                                                    150.70 (CIDEr)
        Custom Dataset (2025)                Cricket        V, T        Sameer et al. (2025)       GPT-4o mini (2024), etc.   83.00 (BERT F1)         ✗
       SoccerNet-Caption (2023)              Soccer         V, T        StreamMind (2025)         Video-LLaMA2-7B (2024b) 82.04 (ROUGE-L)             ✓
           SoccerNet (2018)                  Soccer         V, T         VLM-TSI (2025)           VideoLLM-Online (2024b)      39.10 (TRACE)          ✓
            CricPulse (2023)                Cricket         V, T         Sattar et al. (2023)           BERT (2019)               97.00 (F1)          ✗
          Custom Dataset (2024)              Soccer         V, A         SmartCrop (2024)               GPT-4 (2023)                   -              ✗
          Custom Dataset (2025)             Baseball         T           DIAMOND (2025)              Mistral-Large (2024)         76.50 (F1)          ✗
HLG
           HIPPO-Video (2025)                  -            V, T          HiPHer (2025)                 GPT-4 (2023)             76.60 (mAP)          ✓
          Custom Dataset (2025)             Cricket                                                                               0.93 (HD)
                                                           V, A, T    SportSummarizer (2025)          DistilBERT (2019)                               ✗
            SoccerNet (2018)                 Soccer                                                                               0.92 (HD)
           SportsSum2.0 (2021)               Soccer                                                                           47.78 (ROUGE-L)
                                                             T           Wang et al. (2021)          RoBERTa (2019), etc.                             ✓
            SportsSum (2020)                 Soccer                                                                           47.49 (ROUGE-L)
           K-SportsSum (2022)                Soccer                                                                           47.17 (ROUGE-L)
                                                             T              KES (2022)                   mT5 (2021)                                   ✓
            SportsSum (2020)                 Soccer                                                                           47.79 (ROUGE-L)
             NBA API (2022)                Basketball        T             SNIL (2024a)               GPT-3.5 (2022)              63.00 (Acc)         ✓
 NSG
             ShuttleSet (2023)             Badminton         T            BADGE (2024)                 GPT-4 (2023)           8.63 / 10.00 (LLM)      ✓
          Custom Dataset (2024)             Cricket          T           Sarkar et al. (2024)       Google Gemini (2023)      9.20 / 10.00 (ACS)      ✗
             RotoWire (2017)               Basketball                                                                            54.92 (CS F1)
               MLB (2019)                   Baseball         T         Tree-of-Report (2025)         GPT-4o mini (2024)          62.99 (CS F1)        ✗
            ShuttleSet+ (2025)             Badminton                                                                             93.94 (CS F1)
           Custom Dataset (2023)            Soccer           T          Sarfati et al. (2023)         T5-large (2020)         49.04 (ROUGE-L)         ✗
             SportsVU (2024)               Basketball       V, T          Sportify (2024)                    -                   72.22 (Acc)          ✓
NAR
         SoccerSum (2024a; 2024b)           Soccer          V, A        SoccerSum (2024a)            GPT-4 Turbo (2023)               -               ✓
           Custom Dataset (2025)           Basketball        V          SportsBuddy (2025)             GPT-4o (2024)             90.80 (Acc)          ✗
          Custom Dataset (2024)              Soccer          T        Rauchegger et al. (2024)        GPT-4-turbo (2023)          70.30 (F1)          ✗
 OPI
          Custom Dataset (2025a)             Soccer          T            ABSA (2025a)                 RoBERTa (2019)             80.00 (F1)          ✓
          Custom Dataset (2024)             Soccer            T      Schilling et al. (2024)           GPT-3.5 (2022)          71.40 (Acc)            ✗
             SoccerNet (2018)               Soccer         V, A, I SoccerRAG (2024a; 2024b)           GPT-4 (2023), etc.       80.00 (Acc)            ✓
          Custom Dataset (2025)             Soccer            T        Karat et al. (2025)             GPT-4o (2024)        88.25 (Precision)         ✗
          Custom Dataset (2025)             Cricket           T     Wickramasinghe (2025)              Copilot (2021)         100.00 (Acc)            ✗
             TF-CoVR (2025)                 GY, DV          V, T     TF-CoVR-Base (2025)                BLIP (2022)         23.02 (mAP@10)            ✓
              KICK (2025b)                  Soccer            T        Song et al. (2025b)             GPT-4o (2024)          15.86 (JGA)             ✓
         SoccerNet-XFoul (2024)                                                                                            6.81 / 10.00 (LLM)
                                             Soccer         V, T         SoccerChat (2025)          Qwen2-VL-7B (2024a)                               ✓
           SoccerNet-v2 (2021)                                                                                             6.42 / 10.00 (LLM)
MOD        SoccerBench (2025a)               Soccer        V, A, T      SoccerAgent (2025a)          DeepSeek-v3 (2024a)       60.90 (Acc)            ✓
           SoccerNet-v2 (2021)                                                                                                 80.10 (Acc)
        SN-Caption-test-align (2024)         Soccer         V, T        MatchVision (2025b)           Llama 3-8B (2024)      44.18 (CIDEr)            ✓
              MVFoul (2023)                                                                                                    44.00 (Acc)
           SoccerNet-V2 (2021)                                                                                                 83.76 (Acc)
                                             Soccer         V, T         Jiang et al. (2025b)     LLaVA-NeXT-Video (2024a)                            ✗
             WyScout (2024)                                                                                                    81.83 (Acc)
             Gym-QA (2025a)                Gymnastics       V, T
                                                                                                                                 57.00 (Acc)
            Diving-QA (2025a)                Diving         V, T         FineQuest (2025a)        Video-LLaVA (2024a), etc.                           ✗
             SPORTU (2025)                  7 Sports        V, T                                                                 73.20 (Acc)

                                                                 The Sports Industry

MAN       Custom Dataset (2024)                 -            T            Merilehto (2024)           Claude 3 Opus (2024)        90.28 (Acc)          ✗
          Custom Dataset (2025)              Soccer          T       Martire and Ragazzi (2025)         GPT-4o (2024)         3.80 / 5.00 (Likert)    ✗
 TSC
          Custom Dataset (2025)              Soccer         I, T         Footyintel (2025)                   -                          -             ✗


Table 4: Summary of task-specific sports datasets related to large models, including fans and social media, and the
sports industry. Task: CMT: sports commentary generation, HLG: sports highlight generation, NSG: sports news
generation, NAR: sports narratives and storytelling, OPI: public opinion analysis in sports, MOD: sports models
and systems, MAN: sports management, TSC: sports talent scouting. Sports: TF: track and field, SC: soccer, BK:
basketball, TN: tennis, TT: table tennis, GY: gymnastics, DV: diving. Modal: V: video, I: image, A: audio, T: text.

Dataset                            Sports                     Source            Annotation Benchmark Modal # Video Avg. Length    # QA    Link

                                                     Specialized Sports Understanding Datasets

QASports (2023)                   SC, BK, AF                  Fandom              auto           ✗      T      -        -        ∼1500K    ✓
BIG-bench-SU (2023)           SC, BK, AF, BB, IH             program             crowd           ✓      T      -        -           986    ✓
SportQA-Level-1 (2024a)                -                 existing (dataset)      manual          ✓      T      -        -         21385
SportQA-Level-2 (2024a)            35 Sports                Wikipedia            expert          ✓      T      -        -         45685    ✓
SportQA-Level-3 (2024a)     SC, BK, TN, AF, TT, VB           expertise           expert          ✓      T      -        -          3522
SPORTU-text (2025)           SC, BK, TN, AF, VB               existing           expert          ✓      T      -        -           900
                                                                                                                                           ✓
SPORTU-video (2025)        SC,BK,BM,TN,BB,VB,IH            competition           expert          ✓    V, T   1701       -         12048
Sports-3K-QA (2025b)               49 Sports                 YouTube             manual          ✓    V, T    412       -          1174    ✓
FSAnno (2025a)                                                                                   ✗   V, A, T 783                     -
FSBench-Text (2025a)                 FS                    competition            expert         ✓      T      -      ∼3.5m         500    ✗
FSBench-Motion (2025a)                                                                           ✓    V, T    783                  3500
FineBadminton (2025b)                                                                            ✗    V, T   3215     12.4s          -
                                     BM                      YouTube             manual                                                    ✓
FBBench (2025b)                                                                                  ✓    V, T   2563       -         2563
Gym-QA (2025a)                      GY                       existing            manual          ✓    V, T   6031       -         27469    ✗
Diving-QA (2025a)                   DV                       existing            manual          ✓    V, T   ∼100       -         1055     ✗
Sports-QA (2026a)              SC, BK, GY, VB                existing            manual          ✓    V, T   5967     20.9s       94073    ✓

                                                      General Video Understanding Datasets

InternVid (2024b)                     -                      YouTube              auto           ✗   V, A, T 7.1M     6.4m        N/A      ✓
Ego-Exo4D (2024)                 SC, BK, CL                     field            expert          ✗    V, A    5035    2.6m        N/A      ✓
E.T. Bench (2024b)           SC, BK, TN, CR, etc.             existing           manual          ✓    V, T    7002    129s        7289     ✓
VideoVista (2024b)                 SC, etc.                   existing            auto           ✓   V, A, T 894      131s       24906     ✓
FIOVA (2024a)                      BB, etc.                       -              manual          ✓      V     3002    33.6s       N/A      ✓
Neptune (2024)                     BK, etc.                   existing           manual          ✓   V, A, T 2405     2.5m        3268     ✓
video-SALMONN2 (2025a)             BB, etc.                       -              manual          ✓   V, A, T 483        51s       N/A      ✓
LVBench (2025c)                    BK, etc.                  YouTube             manual          ✓    V, T     103    4101s       1549     ✓
MMWorld (2025a)                SC, BK, GY, VB                 existing           manual          ✓   V, A, T 1910    ∼105s        6627     ✓
LongVILA_sft (2025c)                  -                       existing           manual          ✗    V, T   15292       -       15292     ✓
MLVU (2025b)                 SC, BK, BM, TT, VB                   -              manual          ✓    V, T    3102     930s       3102     ✓
Video-MME (2025)                 SC, BK, etc.                YouTube             manual          ✓   V, A, T 900     1017.9s      2700     ✓
MotionBench (2025)                 BB, etc.             existing, syn., web      manual          ✓    V, T    5385    <10s        8052     ✓
OVO-Bench (2025)                      -                 existing, YouTube        manual          ✓    V, T     644   428.89s      2814     ✓
VISTA-400K (2025)                     -                       existing           manual          ✗    V, T 403994     48.6s      ∼381K     ✓
HRVideoBench (2025)                   -                        online            manual          ✓    V, T     200     5.4s        200     ✓
HarmonySet-train (2025c)                                                                         ✗           44470               44470
                                      -                      YouTube             manual              V, A, T          31.5s                ✓
HarmonySet-MC (2025c)                                                                            ✓            3858                3858
VideoA11y-40K (2025b)                 -                         online            auto           ✗    V, A 40000         -        N/A      ✓
TUNA (2025a)                     SC, BK, etc.                  existing          manual          ✓    V, T   1000      14.5s      2000     ✓
V-STaR (2025)                         -                  existing, YouTube       manual          ✓    V, T   2094    110.23s        -      ✓
MINERVA (2025)                   BK, TN, etc.                 YouTube            manual          ✓    V, T     223     12m        1515     ✓
MAVERIX (2025)                   SC, BK, etc.                  existing          manual          ✓   V, A, T 700       5.7m       2556     ✗
RTV-Bench (2025)                 SC, BK, etc.             existing, online       manual          ✓    V, T    552     18.2m       4631     ✓
VidText (2025b)              SC, BK, BM, TT, SW          existing, YouTube       manual          ✓   V, A, T 939     108.2s       2857     ✓
SIV-Bench (2025b)                  SC, etc.              YouTube, TikTok         manual          ✓   V, A, T 2792     32.49s      8728     ✓
ExAct (2025)                     SC, BK, CL                    existing          expert          ✓    V, T    3521     105s       3521     ✓
VRBench (2025)                 SC, BK, VB, etc.               YouTube            manual          ✓   V, A, T 960       1.6h       8243     ✓
EgoExoBench (2025c)                BK, etc.                    existing          manual          ✓    V, T      -        -        7350     ✓
WildVideo (2025a)                     -                        existing          manual          ✓    V, T   1318     ∼30s       17625     ✗
WorldSense (2026)                     -                        existing          manual          ✓   V, A, T 1662     141.1s      3172     ✓
Trust-videoLLMs (2026)                -               existing, syn., YouTube    manual          ✓   V, A, T 6955        -          -      ✓
CausalStep (2026b)                    -                        existing          manual          ✓    V, T    100     430.5s      1852     ✗


Table 5: Summary of large-model-related datasets specifically for sports understanding and general video under-
standing with sports content. Sports: SC: soccer, BK: basketball, BM: badminton, TN: tennis, GY: gymnastics, FS:
figure skating, AF: American football, BB: baseball, CR: cricket, TT: table tennis, VB: volleyball, DV: diving, IH:
ice hockey, CL: sports climbing, SW: swimming. Source: syn.: synthesis. Modal: V: video, A: audio, T: text.

  Abbr.       Sports                      Abbr.        Tasks
  AF          American Football           ACT          Action Spotting and Recognition
  BB          Baseball                    AQA          Sports Action Quality Assessment
  BK          Basketball                  CMT          Sports Commentary Generation
  BM          Badminton                   EDU          Sports Education
  BX          Boxing                      HLG          Sports Highlight Generation
  CL          Sports Climbing             INJ          Sports Injury and Rehabilitation
  CR          Cricket                     MAN          Sports Management
  CY          Cycling                     MOD          Sports Models and Systems
  DV          Diving                      NAR          Sports Narratives and Storytelling
  FS          Figure Skating              NSG          Sports News Generation
  GY          Gymnastics                  OPI          Public Opinion Analysis in Sports
  HB          Handball                    PLA          Exercise and Training Plans
  IH          Ice Hockey                  PRD          Game and Player Performance Prediction
  RG          Rugby                       PSY          Sports Psychology and Behavior
  SC          Soccer                      REF          Sports Refereeing
  TF          Track and Field             TAC          Sports Tactics and Strategies
  TN          Tennis                      TOU          Sports Tourism
  TT          Table Tennis                TSC          Sports Talent Scouting
  VB          Volleyball                  WRI          Sports Academic Writing

Table 6: Abbreviations for sports and tasks mentioned in this paper (sorted alphabetically by abbreviation).
