<!-- source: library/preprints/arXiv/2026/2026 - Multimodal Injury Risk and Performance Prediction in Tennis Using Weighted Ensemble Learning - Qu et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.21530 -->
<!-- authors: Weihao Qu, Dongyang Wang, Ling Zheng, Francisco E. Alvarez, Shobharani Polasa, Jiacun Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Multimodal Injury Risk and Performance Prediction in Tennis Using Weighted Ensemble Learning

                                          Multimodal Injury Risk and Performance Prediction
                                            in Tennis Using Weighted Ensemble Learning
                                                                              PART: Estimating Near-Term Athlete Readiness in Tennis

                                                  Weihao Qu, Dongyang Wang, Ling Zheng, Francisco E. Alvarez, Shobharani Polasa, and Jiacun Wang
                                                                                 Department of Computer Science and Software Engineering
                                                                                  Monmouth University, West Long Branch, NJ 07764, USA
                                                                             {wqu, s1382037, lzheng, s1365567, s1365603, jwang}@monmouth.edu
arXiv:2608.21530v1 [cs.LG] 21 Aug 2026




                                            Machine learning has had a significant positive impact on                       minimizing the risk of injury requires a comprehensive under-
                                         the sports industry, with one of its most promising applications                   standing of the many factors that impact an athlete’s well-
                                         being the prediction of athlete performance and injury risk.                       being, including physiological, psychological, training, and
                                         Recent advances have employed state-of-the-art models to                           lifestyle factors [1]. A popular approach to studying how these
                                         improve prediction accuracy, yet progress remains limited by                       factors affect athletes’ physical health and injury risk involves
                                         data availability and the reliance on subjective observations or                   applying machine learning to predict performance outcomes
                                         expert assessments. To address these limitations, researchers in                   and potential injuries [2]. Research in sports such as basketball,
                                         sports such as soccer, basketball, and wrestling have begun in-                    soccer, wrestling, and tennis has actively explored predictive
                                         tegrating heterogeneous data sources, such as wearable device                      modeling for performance and injury risk, identifying workout
                                         readings, with traditional subjective assessments. However,                        schedules, player characteristics, injury history, and workload
                                         similar multimodal approaches remain underexplored in tennis.                      as critical determinants [3]–[8].
                                            In this work, we propose a multimodal weighted ensemble                            Among these sports, tennis presents unique challenges and
                                         learning framework, Predictive Athlete Readiness for Tennis                        opportunities: (1) Tennis holds a prestigious place globally,
                                         (PART), to monitor athlete wellness and estimate near-term                         with widespread popularity and a diverse fan base. (2) Tennis
                                         injury risk in tennis players. PART processes a wide range                         is complex, requiring a blend of athleticism, strategic thinking,
                                         of inputs, including physiological metrics, training and match                     and mental resilience, which makes performance and injury
                                         data, sleep information from wearable devices, self-reported                       prediction especially challenging. (3) Overuse and repetitive
                                         questionnaires, vertical jump assessments, and motion analysis                     motion injuries are common among both professionals and
                                         from match-play videos. From these modalities, specialized                         recreational players [9], [10], highlighting the need for robust
                                         machine learning and deep learning models independently                            prediction tools that can mitigate risk and enhance perfor-
                                         extract four athlete-specific characteristics: overall wellness,                   mance.
                                         injury risk, physical capability, and playing style.                                  Current machine-learning-based approaches in tennis pri-
                                            To overcome the complexity of combining these diverse                           marily rely on official match statistics, subjective observations,
                                         modalities, PART employs a supervised weighted ensemble                            and expert assessments. This leads to a common challenge in
                                         integration strategy, assigning adaptive weights to each predic-                   existing research in sports performance and injury prediction:
                                         tive model based on its reliability. Evaluation on multimodal                      many models rely heavily on subjective observations and
                                         data collected from nine collegiate tennis players demonstrates                    expert assessments [11]–[13], limiting their ability to capture
                                         that PART achieves strong performance in monitoring athlete                        the complex interplay of various factors. To overcome these
                                         wellness and estimating near-term injury susceptibility. Beyond                    limitations, recent work has turned to richer data sources.
                                         collegiate athletes, the framework also shows promise for                          Wearable devices can objectively track physiological signals,
                                         recreational tennis players, offering personalized insights to                     workload, and recovery status [14]–[16]. Athlete self-report
                                         mitigate injury risk and optimize performance.                                     measures (ASRM) provide valuable subjective insights into
                                                                                                                            mental and physical wellness [17]. Video analysis, leveraging
                                                                    I. I NTRODUCTION
                                                                                                                            advances in computer vision, can reveal biomechanical patterns
                                            In professional sports, optimizing athletic performance while                   and technical playing styles across training and competi-
                                                                                                                            tion [18]. These multimodal data streams collectively offer a
                                           © 2026 IEEE. Personal use of this material is permitted. Permission from
                                         IEEE must be obtained for all other uses, in any current or future media,
                                                                                                                            more holistic picture of athlete health and readiness.
                                         including reprinting/republishing this material for advertising or promotional        However, the integration of multimodal data also introduces
                                         purposes, creating new collective works, for resale or redistribution to servers   significant complexity. Each data source captures distinct but
                                         or lists, or reuse of any copyrighted component of this work in other works.
                                         Accepted author manuscript. Published in IEEE Systems, Man, & Cybernetics          complementary aspects of player status, and naı̈vely combining
                                         Magazine (Early Access), 2026. DOI: 10.1109/MSMC.2026.3685426.                     them can dilute signal quality or overweight less reliable

modalities. This challenge motivates the use of weighted              Model relies on an XGBoost Regressor to evaluate the athlete’s
ensemble learning, which provides a principled framework for          general well-being by integrating multiple data features. (4)
fusing heterogeneous models [19], [20].By assigning modality-         A playing style model to predict the athlete’s style based on
specific weights that reflect predictive reliability and contextual   match play videos. We unveil more details in Section IV.
importance, weighted ensembles can balance contributions                 In the Integeration stage, our supervised weighted ensemble
from diverse data sources, reduce noise, and capture the              integration model fully utilizes previous results of these four
nuanced interplay of factors influencing injury and perfor-           models in separating stage, to calculate an Athlete Readiness
mance [21]                                                            Score (ARS). ARS defined in PART is a composite score rang-
   To this end, we propose a multimodal weighted ensemble             ing from 0 to 100, where higher scores indicate better overall
learning framework, Predictive Athlete Readiness framework            readiness for performance. It provides a holistic assessment of
for Tennis (PART) for assessing both performance and injury           an athlete’s condition, balancing physical capability, wellness,
risk in tennis players. PART processes multimodal data from           and injury risk.
collegiate athletes, including wearable-derived physiological
                                                                             III. DATA C OLLECTION AND P REPROCESSING
and workload measures, self-reported survey responses, and
automated video-based motion analysis. Our framework em-              A. Participants
ploys a two-stage design: in the Separating stage, special-             Data were collected from nine collegiate tennis players
ized machine learning models (XGBoost regressors/classifiers,         (Male: 5, Female: 4; Age: 20.3 ± 1.5 years; Height: 175.2
MLP, LSTM, and computer vision models) independently                  ± 8.7 cm; Weight: 68.9 ± 9.2 kg) over a period of 16 weeks.
predict modality-specific outcomes such as wellness, repetition       All participants were informed about the study procedures and
fatigue, physical capability, and technical playing style. In the     provided written consent.
Integration stage, these outputs are combined using supervised        B. Data Collection
weighted ensemble learning to generate a comprehensive Ath-
lete Readiness Score (ARS). Case studies demonstrate that                Data were gathered from four distinct sources. Figure 2(a)
PART effectively monitors athlete condition and provides in-          shows the daily online questionnaire tracking self reports
terpretable insights, identifying athletes at elevated injury risk    of all participants. We collected responses to 10 questions
and guiding actionable interventions such as load management          addressing training load, physical discomfort and pain, mental
and targeted recovery strategies. By leveraging multimodal            stress, nutrition, and hydration. Additionally, the questionnaire
data and weighted ensemble learning, our framework offers a           allowed participants to specify areas of discomfort. Figure 3(a)
robust tool for both professional and recreational tennis players     records the reported injury locations of the participants during
seeking to optimize performance while reducing injury risk.           their training and matches, which is the main source of injury-
                                                                      area prediction in our framework.
                      II. M ETHODOLOGY                                   We use WHOOP devices to record objective sleep data,
                                                                      continuous physiological data, and detailed workout data en-
A. System Architecture
                                                                      compassing training sessions and matches for our participants.
   The overall architecture of PART is illustrated in Figure 1,       WHOOP devices are widely used in professional tennis [22].
consisting of (1) the data input layer, (2) pre-processing            Sample data on participants’ sleep, recovery, and heart rate
modules, (3) the separating stage with four models learning           tracked by WHOOP devices are shown in Figure 3(b).
the physical capability, injury risk, overall wellness and playing       We collected vertical jump data from our participants
style of the tennis athletes, and (4) the integration stage with an   through standardized weekly or bi-weekly Sparta testing orga-
integration model to generate the outputs. This modular design        nized at Monmouth University. In Figure 2(b), one collegiate
allows for flexibility and scalability in processing diverse data     tennis player from the Monmouth University tennis team is
types and integrating new models.                                     recording the date and jump height in inches. We present
   The data collection of the input of PART stems from four           sample jump data in Figure 3(c).
primary sources: WHOOP wearable devices providing sleep                  The match play videos of our participants were collected by
and workout data, self-reported data from questionnaires, and         the Monmouth University tennis team during the spring 2024
vertical jump data from profession physicians and videos              season; a snapshot of one match is shown in Figure 2(c).
of match play. The first three are textual-type data with a
rigorous preprocessing phase, including data cleaning and             C. Feature Engineering
feature engineering, we elaborate the details in Section III.           We cleaned the data from questionnaires, WHOOP devices,
   The Seperating stage consists of four specialized predictive       and Sparta testing by standardizing missing values, converting
models: (1) A Physical Capability Prediction Model utilizes           data types, imputing missing values. The cleaned textual data
MLP and LSTM architectures to forecast an athlete’s physical          contains 85 attributes and 82804 entries. Our feature engineer-
readiness based on temporal sequences of data; (2) An Injury          ing select the following key physiological metrics among the
Risk Classification Model employs an XGBoost Classifier to            85 attributes:
assess the probability of injury, leveraging both physiological         • Heart Rate Variability (HRV): Measures the variation
and self-reported data; (3) An Overall Wellness Prediction                 in time between heartbeats, showing stress and recovery.

                                               Fig. 1: System architecture of PART.


  •   Resting Heart Rate (RHR): A lower resting heart rate             TABLE I: Regression Performance (Overall Wellness)
      suggests better fitness and recovery.                         Model                            MAE             R2 Score
   • Sleep Efficiency: The percentage of time spent asleep          Baseline Linear Regression  16.81 ± 12.48      −0.81 ± 2.50
                                                                    Linear Regression           21.62 ± 19.54      −2.89 ± 3.62
      while in bed, indicating recovery quality.                    Polynomial Regression      316.91 ± 454.91   −1688.51 ± 2009.61
   • Activity Strain: A measure of the intensity of physical        Lasso Regression             10.72 ± 2.78       0.38 ± 0.23
      activity performed by the athlete.                            Gradient Boosting            9.76 ± 1.00        0.43 ± 0.10
                                                                    XGBoost                      8.04 ± 1.87        0.65 ± 0.12
   To address skewed distributions and satisfy linear regression    95% CI shown as mean ± margin of error.
assumptions, we applied Logarithmic Transformations to vari-
ables such as “Heart Rate Variability (ms)” to help normalize
the data distribution. To enable the model to capture non-linear      The performance metrics of these models are summarized
relationships between predictors and the target variable, we       in Table I, which reports the Mean Absolute Error (MAE),
generated Polynomial Features. This technique expands the          and the coefficient of determination (R2 Score). The XGBoost
feature space, allowing for more complex relationships to be       Regressor outperformed all linear regression models, achieving
modeled.                                                           an R2 score of 0.65. Based on the results, the three most
      IV. S EPARATING S TAGE : M ODEL D EVELOPMENT                 important features are player-normalized Heart Rate Variability
                                                                   (HRV) (0.496), sleep performance (0.160), and raw HRV
   In the Separating stage, we developed different models for
                                                                   (0.132). Figure 4(a) illustrates the relationship between actual
textual-type data and video-type data to learn the wellness,
                                                                   and predicted recovery scores using the XGBoost Regression
injury risk, injury area, physical capability and playing style
                                                                   model. This demonstrated that XGBoost is highly effective at
of the tennis athletes. The performance of these models was
                                                                   capturing complex non-linear interactions within physiological
evaluated using appropriate metrics for each task.
                                                                   and performance data. Our framework uses XGBoost regres-
A. Overall Wellness Prediction (Regression Models)                 sion model for the overall wellness of target athletes.
   The goal of Overall Wellness Prediction is to estimate the
                                                                   B. Injury Risk Classification (Classification Models)
Recovery Score, which ranges from 0 to 100 and reflects an
athlete’s recovery from physical exertion. For this purpose,         The goal of Injury Risk Classification is to predict whether
regression models including Linear Regression (with various        an athlete is at High Risk or Low Risk of injury within a
enhancements such as feature transformation and interaction        specific time frame. Injury risk is defined as a binary label (1/0)
terms), Polynomial Regression, Lasso Regression, and XG-           based on the daily questionnaire.The classification was based
Boost Regressor are trained using input variables such as          on physiological metrics such as Activity Strain, HRV, and
heart rate, strain, and sleep metrics. Models are validated        Resting Heart Rate, as well as self-reported survey responses.
using 3-fold group cross-validation (6:3 player split) with 95%      We implemented Logistic Regression, XGBoost Classifier,
confidence intervals from 100 bootstrap iterations to ensure       Decision Tree Classifier, and Random Forest Classifier. These
robust performance estimates.                                      models were tasked with predicting the likelihood of an athlete

                         (a) Questionnaire                                                 (a) Questionnaire Result




                          (b) Sparta jump




                                                                                          (b) WHOOP sample data
                       (c) Match play video
Fig. 2: Examples of author-controlled inputs: (a) questionnaire;
(b) vertical jump test; and (c) match-play video. WHOOP
participant data are shown in Figure 3(b).


sustaining an injury based on the collected data. Table II
summarizes their performance.
     TABLE II: Classification Performance (Injury Risk)
 Model                 AUC-ROC        Accuracy     F1 Score (Injury)                        (c) Sample Jump data
 Logistic Regression   0.61 ± 0.01   0.48 ± 0.09       0.40 ± 0.01
 XGBoost               0.64 ± 0.01   0.74 ± 0.01       0.43 ± 0.01     Fig. 3: Collected Data Sample: (a) The result of questionnaire
 Decision Tree         0.65 ± 0.01   0.74 ± 0.01       0.43 ± 0.02     on reported injury locations from participants (b) Sample of
 Random Forest         0.64 ± 0.01   0.74 ± 0.01       0.43 ± 0.01
 95% confidence intervals shown as mean ± margin of error.             the sleep, heart rate, recovery score tracked by WHOOP device
                                                                       (c) The Vertical jump data sample from Sparta testing.
   The XGBoost, Decision Tree, and Random Forest classifiers
have similar results in terms of area under the curve (AUC)-
receiver operating characteristic (ROC) and F1 score, show-            sampling for training and testing. Figure 4(b) presents the
ing their abilities to distinguish between athletes at risk of         confusion matrix for the XGBoost Classifier, highlighting its
injury and those who are not. The comparative high accuracy            performance in identifying non-injury cases and its limitations
across these three models, coupled with low F1 Scores for              in correctly predicting injury occurrences. The three most
injury class, indicates challenges in predicting the minority          important features for injury risk prediction are HRV (0.334),
class due to dataset imbalance, with injury cases representing         Resting Heart Rate(RHR) (0.184), and Recovery Score (0.112).
approximately 24% of the total observations. To address class             In addition to overall injury risk, we developed separate
imbalance, we employed techniques such as adjusting class              XGBoost models for upper-body and lower-body injury pre-
weights in the XGBoost Classifier and ensuring stratified              dictions. These models demonstrated improved specificity, al-

                                                                   automated video analysis system to track and analyze match
                                                                   play. One way to quantify rally dynamics in tennis is via
                                                                   Average Shots per Point (ASP), i.e. the mean number of strokes
                                                                   (including the serve and return) exchanged until the point ends.
                                                                   In tennis performance analysis area, ASP can serve as a useful
                                                                   metric for comparing match style, player consistency, surface
                                                                   effects, and strategy [23]. Based on the ASP metric, players
                                                                   are classified into four distinct categories:
(a) XGBoost Regression: Actual (b) Confusion Matrix for XGBoost       • Highly Aggressive (ASP ≤ 5): Players who consistently
vs. Predicted Recovery Scores  Classifier                               end points quickly through powerful shots
                                                                      • Aggressive (5 < ASP ≤ 8): Players who maintain an
Fig. 4: Regression and classifier results. (a) XGBoost regres-
                                                                        attacking style while showing more rally tolerance
sion: actual versus predicted recovery scores. The R2 value
                                                                      • Neutral (8 < ASP ≤ 12): Players who balance aggressive
shown reflects a representative test fold; the cross-validated
                                                                        and defensive play
mean is 0.65 ± 0.12 (Table I). (b) The confusion matrix for
                                                                      • Defensive (ASP > 12): Players who primarily rely on
the XGBoost classifier.
                                                                        consistency and extended rallies
                                                                   E. Discussion
lowing for targeted preventive measures based on the athlete’s
specific injury risk profile. A comparison of upper-body and             a) Model Choice: In the separating stage, different mod-
lower-body injuries reveals that the model achieves an AUC-        els are selected based on the specific factors being analyzed.
ROC of 0.712 for upper-body injuries and 0.703 for lower-          XGBoost Regressor is employed for its ability to handle non-
body injuries.                                                     linear relationships in physiological data and its computational
                                                                   efficiency, making it suitable for real-time predictions. XG-
C. Physical Capability Prediction                                  Boost Classifier is chosen for injury risk classification due
   The athlete’s physical capability was quantified using the      to its strong performance on imbalanced datasets. To analyze
Performance Capability Score (PCS), which was derived as           physical capability, LSTM and MLP models are utilized for
a weighted combination of multiple readiness indicators. The       their ability to process temporal sequences of training data
PCS integrates Reactive Strength (RS) and Vertical Jump Per-       effectively.
formance Score (VJPscore) from jump data, Sleep Efficiency               b) Correlation Between Physical Capability and Injury
(SE), Heart Rate Variability (HRVscore), and Sleep Score (SS)      Probability: Lower Heart Rate Variability (HRV) indicated
from the WHOOP device, as well as a Quality Score (QS)             higher stress levels and inadequate recovery. Elevated Resting
obtained from athlete questionnaires.                              Heart Rate (RHR) signaled fatigue or overtraining. Higher
   We developed models using both Multi-Layer Perceptron           activity strain correlated with greater physical stress.
(MLP) and Long Short-Term Memory (LSTM) architectures                 These correlations underscore the importance of monitoring
to predict the athlete’s physical capability score based on a      physiological indicators to proactively identify athletes at risk
7-day sequence of physiological and activity metrics. We im-       of injury. By integrating these metrics into our predictive mod-
plemented several overfitting mitigation strategies: (1) Dropout   els, coaches and trainers can implement targeted interventions
after each LSTM layer, (2) Early stopping with patience, (3)       to mitigate injury risks.
7-day sequence length balancing temporal context with model           V. I NTEGRATION S TAGE : M ODEL I NTEGRATION AND
complexity, and (4) 3-fold Group cross-validation with player-                      O UTPUT G ENERATION
based splits.
   The LSTM substantially outperformed the MLP, with an            A. ARS Labelling
RMSE of 0.749 compared to 2.506 for the MLP, and an R²                To enable supervised learning to determine the optimal
of 0.993 versus 0.922, demonstrating the LSTM’s superior           weights in ARS, we first established meaningful labels for the
ability to exploit temporal dependencies in the 7-day input        ARS based on expert evaluations. Coaches and sports scientists
window. The strong test set performance (R² = 0.993, MAE =         assessed each athlete’s overall readiness using a comprehensive
0.248) confirms that the implemented regularization strategies     scale from 0 to 100. This assessment considered various fac-
effectively prevented overfitting. On the held-out test set,       tors, including physical performance metrics, recovery status,
predicted physical capability scores spanned approximately         training load, and subjective wellness reports.
60–78%, providing a nuanced view of athlete readiness across
different days and conditions.                                     B. Weight Determination via Supervised Learning
                                                                     We wanted the model to learn the optimal weights
D. Playing Style Analysis                                          w1 , w2 , w3 in the Athlete Readiness Score (ARS), correspond-
  To enhance our understanding of individual playing patterns      ing to the Overall Wellness Score (OWS), Injury Risk (IR),
and their impact on athlete wellness, we implemented an            and Physical Capability Score (PCS), respectively. A linear

  TABLE III: Sample Training Dataset (One Week Period)                 As shown in Table III, player P7 stood out with a final ARS
  Player    Overall       Injury      Physical    Style   Final     score of 93.25, reflecting excellent wellness, minimal injury
    ID     Well (OWS)    Risk (IR)   Cap (PCS)     Wt     ARS       risk, and strong physical capacity. In contrast, four players
    P1          82         0.25         75         1.2    64.54
    P2          78         0.30         72         1.4    52.50
                                                                    (P2, P4, P6 and P8) scored below 60, a level that generally
    P3          85         0.15         82         1.0    83.95     indicates accumulated fatigue and the need for additional rest
    P4          75         0.30         65         1.6    43.75     or recovery before resuming full training loads. In particular,
    P5          88         0.15         80         1.2    70.25     P8, with the lowest score of 37.50, fell into a dangerous
    P6          70         0.35         60         1.4    46.43
    P7          95         0.05         90         1.0    93.25     range, suggesting the highest injury risk compared to the other
    P8          65         0.40         55         1.6    37.50     athletes and requiring immediate measures such as medical
    P9          82         0.22         72         1.2    64.42     evaluation and enforced recovery.

                                                                                VI. E VALUATION VIA C ASE S TUDIES
weighting scheme was adopted for its simplicity, transparency,
                                                                       To illustrate our ARS system’s monitoring capabilities in
and interpretability, while still capturing modality importance.
                                                                    real scenarios, we present two case studies that demonstrate
   These weights were determined through supervised learning
                                                                    its ability to capture both acute injuries and cumulative fa-
using historical data from September to December 2023. This
                                                                    tigue. It is important to note that the current results reflect
approach ensures the weights reflect actual relationships be-
                                                                    monitoring and near-term risk estimation rather than validated
tween metrics and athlete performance. Weekly data collection
                                                                    prospective injury forecasting. Given the practical challenges
involved: WHOOP physiological metrics, Vertical jump test
                                                                    of longitudinal athlete tracking and the pilot nature of this
results, Daily wellness questionnaires, Coach evaluations, and
                                                                    study with a limited cohort of nine players, these illustrative
Match performance data.
                                                                    case studies provide qualitative evidence of the framework’s
   The training process yielded final weight values of w1 =
                                                                    monitoring capabilities and demonstrate feasibility for future
0.35, w2 = 0.30, and w3 = 0.35, which were used in the
                                                                    large-scale validation.
initial ARS calculation.
                                                                    A. Case Study 1: Non-Fatigue Injury Analysis
C. Incorporating Video Analysis Results
                                                                       Figure 5 presents an interesting case that demonstrates both
   The playing style from the video-type data serves as an
                                                                    limitation and strength of our framework. The data captures
important weighting factor in our ARS calculations, with
                                                                    an ankle sprain injury event and its aftermath in April 2024.
higher weights assigned to recovery metrics for defensive
players who typically experience greater physical demands
during matches.
   The ASP metric is integrated into our framework according
to Section IV-D. The player’s style classification derived from
video analysis determines the corresponding weighting factor
wstyle . Specifically, wstyle is set to 1.0 for highly aggressive
players, 1.2 for aggressive players, 1.4 for neutral players, and
1.6 for defensive players. The final ARS is then adjusted by
dividing the initial ARS by the wstyle .
   This adjustment ensures that our wellness predictions ac-
count for the varying physical demands associated with differ-
ent playing styles, providing more accurate and personalized
assessments of athlete readiness and injury risk.
                                                                    Fig. 5: ARS tracking during and after ankle sprain (April
D. ARS Computation                                                  2024). The plot shows a increasing trend in ARS score during
   Table III shows the training dataset used for supervised         recovery period.
learning. The supervised learning implementation used scikit-
learn’s LinearRegression model.                                        This case highlights an important distinction in sports in-
   To interpret the ARS scores within our framework, we             juries: while some injuries are driven by fatigue and can be
apply the following thresholds: players with scores above 80        anticipated through physiological and performance metrics,
are considered to be in good condition with a low risk of           others, such as ankle sprains, often result from acute me-
injury; scores between 60 and 80 indicate a standard physical       chanical incidents rather than accumulated stress. The ankle
condition; and scores below 60 suggest suboptimal condition         sprain sustained on April 11, 2024, falls into the latter category,
and a high risk of injury. In such cases, players are advised       representing an injury type that is inherently difficult to predict
to undergo further evaluation, reduce training loads, or adjust     since it arises from sudden biomechanical events rather than a
match schedules.                                                    gradual decline in ARS score.

   The ARS score on April 11 was approximately 60, placing           nine collegiate tennis players over one semester using online
the athlete within the standard condition range. Following the       questionnaires, wearable devices, professional testing proto-
injury, the score rose steadily and eventually reached 95, which     cols, and video recordings; consequently, the generalizability
falls within the good condition threshold and reflects optimal       of the current results should be interpreted within this scope.
readiness. This upward trend was driven by reduced physical             We note several limitations of the current work. The playing-
strain, improved wellness from sufficient rest, and declined         style weighting factors are heuristic values informed by domain
injury risk.                                                         expertise rather than learned from data and should be treated
   Overall, while not all injuries can be predicted through          as preliminary. The limited cohort size (nine players) restricts
fatigue and performance metrics, the post-injury period high-        statistical power and the ability to capture the full diversity
lights the effectiveness of the PART system in capturing re-         of injury patterns. Future validation with larger and more
covery dynamics and providing a clear signal of the athlete’s        diverse populations is necessary to confirm the robustness of
return to stable condition.                                          the framework.
                                                                        Future work will focus on implementing the framework as
B. Case Study 2: Cumulative Match Load                               an intelligent tennis coach software, providing personalized
  Figure 6 illustrates the ARS response to a period of intense       advice using large language models and promoting it to tennis
competition in February 2024, featuring three consecutive            players at all levels.
matches against different institutions.
                                                                                         ACKNOWLEDGMENT
                                                                        This work involved human subjects in its research. Approval
                                                                     of all ethical and experimental procedures and protocols was
                                                                     granted by the Monmouth University Institutional Review
                                                                     Board under Application No. FA2584, with an exemption
                                                                     determination from federal regulations. All participants were
                                                                     informed about the study procedures and provided written
                                                                     informed consent.

                                                                                        VIII. A BOUT AUTHORS
                                                                        Weihao Qu (wqu@monmouth.edu) is an assistant professor
Fig. 6: ARS tracking during match series (February 2024).            of computer science at Monmouth University, West Long
The plot shows a gradual decrease in ARS following three             Branch, NJ 07764, USA. His research interests include formal
consecutive matches (indicated by university logos), reflecting      verification and artificial intelligence education.
accumulated fatigue.                                                    Dongyang Wang (s1382037@monmouth.edu) is pursuing a
                                                                     master’s degree in computer science at Monmouth University,
   The three consecutive matches led to a marked decline in          West Long Branch, NJ 07764, USA. His research interests
ARS, effectively capturing the cumulative fatigue effect of re-      include artificial intelligence and data science applications in
peated high-intensity competition. The player’s score dropped        healthcare and finance.
from about 70 before the series to roughly 40 afterward,                Ling Zheng (lzheng@monmouth.edu) is an associate pro-
shifting from the standard condition range into the high-risk        fessor of computer science at Monmouth University, West
zone. This case demonstrates that ARS is not only an indicator       Long Branch, NJ 07764, USA. Her research interests include
of potential injury risk but also a reflection of overall physical   biomedical informatics.
condition and athlete wellness, providing valuable guidance for         Francisco E. Alvarez (s1365567@monmouth.edu) earned
both coaches and players during intensive competitions.              a master’s degree in software engineering from Monmouth
                                                                     University in 2024, West Long Branch, NJ 07764, USA.
                     VII. C ONCLUSIONS                                  Shobharani Polasa (s1365603@monmouth.edu) earned a
   In this study, a two-stage multimodal prediction framework,       master’s degree in data science from Monmouth University in
PART, is designed to monitor athlete wellness and estimate           2024, West Long Branch, NJ 07764, USA.
near-term injury risk for tennis athletes through the Athlete           Jiacun Wang (jwang@monmouth.edu) is a professor of
Readiness Score (ARS). In the integration stage, the ARS             computer science at Monmouth University, West Long Branch,
is derived using supervised learning based on four mean-             NJ 07764, USA. His research interests include machine learn-
ingful factors obtained by applying various machine learning         ing, formal methods, and discrete event systems. He is the
techniques to multimodal data during the separating stage.           founding editor in chief of the International Journal of AI
Our defined ARS within PART effectively captures the overall         and Green Manufacturing and an associate editor of IEEE
condition of tennis athletes, as well as injury-prone body areas.    Transactions on Systems, Man, and Cybernetics: Systems,
The effectiveness of the framework is demonstrated through           IEEE/CAA Journal of Automatica Sinica, and IEEE Systems,
two case studies. As a pilot study, data were collected from         Man, & Cybernetics Magazine.

                               R EFERENCES                                              from wearable data using deep learning,” JMIR mHealth and
                                                                                        uHealth, vol. 4, no. 4, p. e125, Nov. 2016. [Online]. Available:
 [1] Adil, Muhammad and Song, Houbing and Khan, Muhammad                                http://dx.doi.org/10.2196/mhealth.6562
     Khurram and Mastorakis, Spyridon and Farouk, Ahmed and Jin,                   [16] S. Yu and X. Peng, “Wearable sensor-based exercise monitoring system
     Zhanpeng, “Metaverse in health care: Security challenges and                       for higher education students using a multi-attribute fuzzy evaluation
     pathways for future research,” IEEE Systems, Man, and Cybernetics                  model,” IEEE Access, vol. 12, p. 177412–177426, 2024. [Online].
     Magazine, vol. 11, no. 1, pp. 95–106, Jan. 2025. [Online]. Available:              Available: http://dx.doi.org/10.1109/access.2024.3494885
     https://ieeexplore.ieee.org/abstract/document/10836862                        [17] A. E. Saw, L. C. Main, S. Robertson, and P. B. Gastin, “Athlete
 [2] A. Rossi, L. Pappalardo, P. Cintia, F. M. Iaia, J. Fernàndez, and                 self-report measure use and associated psychological alterations,”
     E. Medina, “Effective injury forecasting in soccer with GPS training               Sports, vol. 5, no. 3, p. 54, Jul. 2017. [Online]. Available:
     data and machine learning,” PLOS ONE, vol. 13, no. 7, p. e0201264,                 https://www.mdpi.com/2075-4663/5/3/54
     2018. [Online]. Available: https://journals.plos.org/plosone/article?id=      [18] C. Y. Huang and L.-C. Hsieh, “Enhancing tennis serve performance
     10.1371/journal.pone.0201264                                                       through AI video analysis: Acceleration and accuracy optimization,” Apr.
 [3] N. L. Myers, K. V. Aguilar, G. Mexicano, J. L. Farnsworth, D. V.                   2025. [Online]. Available: http://dx.doi.org/10.20944/preprints202504.
     Knudson, and W. B. Kibler, “The acute: chronic workload ratio is                   1276.v1
     associated with injury in junior tennis players,” 2020.                       [19] Kordestani, Mojtaba and Rezamand, Milad and Orchard, Marcos
 [4] V. Moreno-Pérez, J. Prieto, J. Del Coso, J. E. Lidó-Micó, M. Fragoso,           E. and Saif, Mehrdad, “Condition-based maintenance scheduling
     F. J. Penalva, M. Reid, and B. M. Pluim, “Association of acute                     using probability distribution function and agglomerative hierarchical
     and chronic workloads with injury risk in high-performance junior                  clustering approaches: AI-driven predictive maintenance mapping,”
     tennis players,” European Journal of Sport Science, vol. 21, no. 8, p.             IEEE Systems, Man, and Cybernetics Magazine, vol. 11, no. 3, Jul.
     1215–1223, Sep. 2020. [Online]. Available: http://dx.doi.org/10.1080/              2025. [Online]. Available: https://ieeexplore.ieee.org/abstract/document/
     17461391.2020.1819435                                                              11077802
 [5] Z. Liu, K. Jiang, and J. S. Dong, “Sports injury prediction in professional   [20] Xiao, Lin and Luo, Jiajie and Li, Jichun and Jia, Lei and Li, Jiguang,
     tennis,” in 2023 IEEE 28th Pacific Rim International Symposium on                  “Fixed-time consensus for multiagent systems under switching topology:
     Dependable Computing (PRDC). IEEE, Oct. 2023, p. 304–308.                          A distributed zeroing neural network-based method,” IEEE Systems,
     [Online]. Available: http://dx.doi.org/10.1109/prdc59308.2023.00048                Man, and Cybernetics Magazine, vol. 10, no. 3, pp. 44–55, Jul. 2024.
 [6] F. E. Alvarez, S. Polasa, W. Qu, J. Wang, and L. Zheng, “Multimodal                [Online]. Available: https://ieeexplore.ieee.org/document/10592085
     injury risk prediction in tennis,” in 2025 IEEE 5th International             [21] Sun, Jiaxiang and Zhao, Rong and Lin, Lehao and Chi, Yuanfang
     Conference on Human-Machine Systems (ICHMS). IEEE, May 2025,                       and Leung, Victor C. M. and Cai, Wei, “Blockchain-based AI-
     p. 28–34. [Online]. Available: http://dx.doi.org/10.1109/ichms65439.               generated content (AIGC) zero-knowledge dataset regulation system:
     2025.11154160                                                                      Introducing a novel system,” IEEE Systems, Man, and Cybernetics
 [7] X. Guo, P. Liu, and T. Li, “Sports injury prediction and prevention:               Magazine, vol. 11, no. 3, Jul. 2025. [Online]. Available: https:
     Analysis methods based on big data and artificial intelligence,” in 2024           //ieeexplore.ieee.org/document/11077808
     5th International Conference on Big Data & Artificial Intelligence &          [22] M. Gupta, “Inside Aryna Sabalenka’s US Open preparation
     Software Engineering (ICBASE). IEEE, Sep. 2024, p. 60–63. [Online].                with         WHOOP,”             https://www.si.com/onsi/serve/interviews/
     Available: http://dx.doi.org/10.1109/icbase63199.2024.10762288                     inside-aryna-sabalenka-us-open-preparation-with-whoop,               2025,
 [8] A.-W. de Leeuw, R. van Baar, A. Knobbe, and S. van der                             accessed: 2025-10-19.
     Zwaard, “Modeling match performance in elite volleyball players:              [23] I. Prieto-Lage, A. Paramés-González, D. Torres-Santos, J. C. Argibay-
     Importance of jump load and strength training characteristics,”                    González, X. Reguera-López-de-la Osa, and A. Gutiérrez-Santiago,
     Sensors, vol. 22, no. 20, p. 7996, Oct. 2022. [Online]. Available:                 “Match analysis and probability of winning a point in elite men’s
     https://www.mdpi.com/1424-8220/22/20/7996                                          singles tennis,” PLOS ONE, vol. 18, no. 9, p. e0286076, Sep. 2023.
 [9] G. D. Abrams, P. A. Renstrom, and M. R. Safran, “Epidemiology of                   [Online]. Available: http://dx.doi.org/10.1371/journal.pone.0286076
     musculoskeletal injury in the tennis player,” British Journal of Sports
     Medicine, vol. 46, no. 7, p. 492–498, May 2012. [Online]. Available:
     http://dx.doi.org/10.1136/bjsports-2012-091164
[10] P. Kaiser, K. Stock, S. Benedikt, T. Ellenbecker, T. Kastenberger,
     G. Schmidle, and R. Arora, “Acute tennis injuries in the recreational
     tennis player,” Orthopaedic Journal of Sports Medicine, vol. 9, no. 1, Jan.
     2021. [Online]. Available: http://dx.doi.org/10.1177/2325967120973672
[11] Y. Huang, S. Huang, Y. Wang, Y. Li, Y. Gui, and C. Huang,
     “A novel lower extremity non-contact injury risk prediction model
     based on multimodal fusion and interpretable machine learning,”
     Frontiers in Physiology, vol. 13, Sep. 2022. [Online]. Available:
     http://dx.doi.org/10.3389/fphys.2022.937546
[12] Fan, Xueqin and Hu, Cheng and Ma, Lanlan and Jiang, Haijun, “Fixed-
     time distributed output optimization for heterogeneous linear multiagent
     systems: Introducing distributed piecewise protocols,” IEEE Systems,
     Man, and Cybernetics Magazine, vol. 12, no. 1, pp. 53–64, Jan. 2026.
     [Online]. Available: https://ieeexplore.ieee.org/document/11355896
[13] Zhang, Zhenhua and Yuan, Fei and Peng, Shiguo and Huang,
     Yourui and Wu, Xiaotai, “Sampled-data consensus of multiagent
     systems under distributed event-triggered impulsive control with an
     innovative optimization strategy: Reasonable sampling and control
     instants are selected,” IEEE Systems, Man, and Cybernetics Magazine,
     vol. 11, no. 4, pp. 39–55, Oct. 2025. [Online]. Available: https:
     //ieeexplore.ieee.org/document/11204791
[14] W. Qu, F. Lin, and W. Xu, “A real-time low-complexity fall detection
     system on the smartphone,” in 2016 IEEE First International Conference
     on Connected Health: Applications, Systems and Engineering
     Technologies (CHASE). IEEE, Jun. 2016, p. 354–356. [Online].
     Available: http://dx.doi.org/10.1109/chase.2016.73
[15] A. Sathyanarayana, S. Joty, L. Fernandez-Luque, F. Ofli, J. Srivastava,
     A. Elmagarmid, T. Arora, and S. Taheri, “Sleep quality prediction
