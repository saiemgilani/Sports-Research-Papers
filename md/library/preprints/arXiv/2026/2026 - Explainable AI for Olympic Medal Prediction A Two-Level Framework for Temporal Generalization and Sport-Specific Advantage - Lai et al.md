<!-- source: library/preprints/arXiv/2026/2026 - Explainable AI for Olympic Medal Prediction A Two-Level Framework for Temporal Generalization and Sport-Specific Advantage - Lai et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.37081 -->
<!-- authors: Yawen Lai, Jing Wei, Yong Zhou -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-11-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Explainable AI for Olympic Medal Prediction: A Two-Level Framework for Temporal Generalization and Sport-Specific Advantage

                                         Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


                                             Explainable AI for Olympic Medal Prediction:
                                                A Two-Level Framework for Temporal
                                              Generalization and Sport-Specific Advantage

                                         Yawen Lai[0009−0006−3014−4859] , Jing Wei⋆[0000−0002−6683−8522] , and Yong Zhou

                                         School of Statistics, Chengdu University of Information Technology, Chengdu 610103,
arXiv:2611.37081v1 [cs.LG] 27 Nov 2026




                                                                                 China
                                                                        weijing@cuit.edu.cn



                                                 Abstract. Olympic medal prediction requires not only accurate fore-
                                                 casting but also an understanding of how national capacity is trans-
                                                 lated into sport-specific success. We propose a temporally validated and
                                                 explainable two-level framework linking national medal capacity with
                                                 sport-specific advantage. Module A models national medal attainment
                                                 and conditional medal accumulation, while Module B extends the anal-
                                                 ysis to NOC–Games–Sport outcomes using sport-specific participation,
                                                 resource allocation, and competitive history. Models are selected under
                                                 expanding-window validation and evaluated on the withheld Paris 2024
                                                 Games. The national classifier achieves AP=0.9464, and the complete
                                                 two-stage system attains an end-to-end RMSE of 2.659 medals, reduc-
                                                 ing RMSE by 18.3% relative to previous-Games persistence. At the sport
                                                 level, AP improves from 0.5172 to 0.7809 relative to previous-Games per-
                                                 sistence. SHAP analysis shows that delegation characteristics are partic-
                                                 ularly informative for medal attainment, historical competitive capac-
                                                 ity for medal accumulation, and sport-specific allocation and history for
                                                 sport-level success. Nonlinear responses further reveal multi-level capac-
                                                 ity thresholds in GDP, delegation size, and sport-specific participation.
                                                 k-means country profiling combined with profile-centered SHAP analysis
                                                 shows that higher- and intermediate-capacity profiles exhibit distinct rel-
                                                 ative advantages across sports. The framework provides an interpretable
                                                 basis for benchmarking national sporting capacity and understanding
                                                 how resources are converted into competitive advantage.

                                                 Keywords: Olympic Medal Prediction · Explainable Artificial Intelli-
                                                 gence · Sports Analytics · Temporal Validation · SHAP


                                         1     Introduction
                                         Accurate Olympic medal forecasting is a long-standing problem in sports ana-
                                         lytics, with practical relevance to competitive benchmarking, athlete develop-
                                         ment, and strategic resource allocation [1,17]. The task is challenging because
                                         medal outcomes are highly uneven across countries, while participating nations
                                         ⋆
                                             Corresponding author.


                                                                                     1
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


differ substantially in economic capacity, population, delegation size, sporting
traditions, and accumulated competitive experience. Moreover, Olympic perfor-
mance is inherently sport-dependent: similar national resources may translate
into markedly different outcomes across events, and the same country can ex-
hibit strong advantages in some sports but limited competitiveness in others.
These characteristics make Olympic forecasting a heterogeneous and nonlinear
prediction problem rather than a simple mapping from macroeconomic resources
to medal totals [1,13].
    Econometric and forecasting studies have related Olympic success to GDP,
population, host effects, public spending, and prior performance [1,13,7,17]. More
recent work has introduced machine-learning approaches to capture nonlinear
relationships and complex interactions in Olympic data [18]. However, predic-
tive flexibility alone does not guarantee reliable or informative analysis. First,
Olympic forecasting is intrinsically temporal, yet random or contemporaneous
data splits may overestimate generalization to future Games. Second, strong
persistence in national performance makes it difficult to distinguish genuinely
informative predictors from repeated historical success or country-specific iden-
tity effects. Third, most existing studies operate at the aggregate national level,
providing limited insight into why a country succeeds in one sport but not an-
other. At the same time, increasingly complex models raise an interpretability
problem. Explainable AI methods such as LIME [15] and SHAP [9] provide
principled tools for interpreting model predictions, but their use in Olympic an-
alytics has rarely been integrated with temporally rigorous and sport-specific
forecasting.
   Our work. We formulate Olympic performance as a two-level learning prob-
lem that connects national medal capacity with sport-specific competitive ad-
vantage. At the NOC–Games level, Module A models whether a country wins a
medal and, conditional on success, how many medals it wins, using socioeconomic
conditions, Games context, delegation structure, and historical performance. At
the NOC–Games–Sport level, Module B extends the same national context
with sport-specific participation, athlete allocation, and competitive history to
model medal success within individual sports. To make these predictions inter-
pretable, we incorporate SHAP-based explainability [9] to quantify how national-
and sport-level factors contribute to model outputs. The framework is evaluated
chronologically so that future Games are predicted exclusively from information
available in previous editions.
    Empirically, the two levels reveal different but complementary structures of
Olympic performance. National medal success is associated not only with so-
cioeconomic capacity, but more strongly with delegation characteristics and ac-
cumulated competitive experience, whereas sport-level success depends substan-
tially on how athletes, event opportunities, and prior expertise are distributed
across individual sports. The resulting analysis therefore moves beyond aggregate
medal forecasting toward explaining how broad national capacity is converted
into sport-specific competitive advantage.


                                        2
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


   Our contributions are threefold: (i ) a two-level formulation linking national
medal capacity to sport-specific competitive advantage; (ii ) a temporally rig-
orous evaluation protocol for future-Games prediction beyond persistence and
country-identity effects; and (iii ) an explainable AI framework that reveals how
national resources and sport-specific allocation jointly translate into Olympic
success.


2     Data and Methodology

2.1   Data Sources

We integrate historical Summer Olympic athlete–event records, official medal-
table outcomes, host and sport-program information, and annual socioeco-
nomic indicators from the World Bank World Development Indicators (WDI)
database [20]. The source data span 17 Summer Olympic Games from 1960
to 2024; 1960 serves as the left boundary for constructing lagged historical
features, and the primary modeling sample begins in 1964. Historical NOC
labels and sport names are harmonized across editions, and official medal-table
records define national medal totals, avoiding duplicate counting of team-event
medals from athlete-level records. For Games year t, socioeconomic predictors
use only information available before competition, taking the latest WDI ob-
servation at or before t − 1 within a three-year look-back window. The primary
prediction horizon is immediately before each Games, after delegation entries
and the Olympic programme are known but before competition outcomes are
observed. The data are organized at two complementary resolutions. Module A
contains 2,584 NOC–Games observations from 219 NOCs and models whether
an NOC wins at least one medal and, conditional on success, its total medal
count. Module B contains 21,068 NOC–Games–Sport observations across 41
harmonized sport families and models whether an NOC wins at least one medal
in a given sport. Paris 2024 is retained as an out-of-time test set, comprising
204 observations in Module A and 1,876 in Module B.


2.2   Feature Construction

Features are organized into conceptually distinct blocks (Table 1). Module A
uses 14 primary predictors covering socioeconomic context, Games conditions,
delegation capacity, and historical national performance. Delegation size is trans-
formed using log(1 + x) to reduce right skew. Delegation breadth is measured by
Shannon entropy,
                                      X
                          Hc,t = −            pc,t,s log pc,t,s ,              (1)
                                     s∈Sc,t

    where pc,t,s is the share of athletes from NOC c at Games t allocated to sport
s. Historical predictors are strictly lagged: MED_L1 denotes the previous-Games


                                          3
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).

Table 1. Predictor blocks used in the two analytical modules. Compact abbreviations
are used in subsequent figures.

   Block           Representative        A    B     Analytical role / construction
                   variables
   Socioeconomic lnGDP, lnPOP, URB, ✓         ✓  National economic scale, population,
   context       GDPg                            urbanization, and annual GDP growth;
                                                 GDP and population are
                                                 log-transformed.
   Games           HOST, EVT           ✓   ✓     Host indicator and total events
   context                                       available in the Games.
   Delegation      lnDEL, FEM, RET,    ✓ partial Current delegation size and
   capacity        PMD, SENT                     composition; SENT is the entropy of
                                                 athlete allocation across sports.
   National        MED_L1, PG, PMR ✓       ✓     Previous-Games medal count, number
   history                                       of prior Games, and fraction of prior
                                                 Games with at least one medal.
   Sport           SAC, SAS, SEE, SFS, –   ✓     Sport-level athlete count/share, event
   allocation      SRET, SPMD                    entries, female share, returning-athlete
                                                 share, and prior-medalist share.
   Sport history   SHM_L1, SHPG,       –   ✓     Previous-Games medal status and prior
                   SHMR                          participation/medal rates for the same
                                                 NOC–sport pair.
   Sport           SGE, SNC, SPT       –   ✓     Events available in the sport, number
   opportunity /                                 of participating NOCs, and harmonized
   identity                                      sport identity.




medal count, while PG and PMR summarize prior participation and medal-
winning frequency. Pairwise Spearman correlations show expected dependence
among delegation and historical variables; the largest absolute correlation is 0.87
between MED_L1 and PMR. Because no pair exceeds 0.90 and the variables
represent distinct analytical constructs, they are retained rather than removed
mechanically.
    Module B retains a compact national-context subset and augments it with
sport-specific allocation, participation, composition, history, and competitive-
context variables. Sport identity is treated as an unordered categorical variable
and one-hot encoded within each temporal training fold. Current-Games medal
outcomes, medal colors, post-competition variables, and NOC identity are ex-
cluded from the primary predictors. Numerical imputation and, where required,
feature scaling are fitted within each training fold, preventing future-Games in-
formation from entering model development.

2.3   Modeling Framework
Two-level prediction. We formulate Olympic performance as two linked predic-
tion tasks. At the national level, Module A separates medal attainment from
medal accumulation, following the general logic of two-part models for outcomes
with a substantial probability mass at zero [12]. For NOC c at Games t,
                                             any           
                     pc,t = fθ (xc,t ) = P Yc,t  = 1 | xc,t ,
                                           medal     any           
                   mc,t = gψ (xc,t ) ≈ E Yc,t     | Yc,t   = 1, xc,t ,      (2)
                  medal
                Yc,t
                b         = I(pc,t ≥ τA ) max(0, mc,t ),

                                             4
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


Algorithm 1 Temporal two-level learning and interpretation pipeline
Require: National panel DA , sport panel DB , candidate model sets, development
    Games T
Ensure: 2024 national and sport-level predictions with post-hoc explanations
 1: for each validation Games t ∈ T do
 2:     Fit preprocessing using observations strictly before t
 3:     Fit Module-A Stage 1 classifiers on training NOC–Games
 4:     Fit Stage 2 regressors on medal-positive training observations
 5:     Fit Module-B classifiers on training NOC–Games–Sport observations
 6:     Evaluate classification by AP and Stage 2 regression by RMSE
 7: end for
 8: Select the best model family for each task by mean temporal performance
 9: Lock τA and the Module-B threshold using development predictions
10: Refit selected models using all observations available through 2020
11: Predict withheld Paris 2024 with Eqs. (2)–(3)
12: Fit performance-matched tree reference models for SHAP analysis
13: Compute global and signed feature attributions
14: Estimate nonlinear SHAP responses and zero-crossing thresholds
15: Cluster 2024 NOCs into capacity profiles and compute profile-centered sport con-
    trasts


   where xc,t is the national predictor vector. Stage 1 predicts medal attainment,
while Stage 2 is fitted only on medal-positive training observations to estimate
conditional medal totals. The threshold τA is fixed from development predictions.
   Module B extends the analysis to the NOC–Games–Sport level:
                                               sport             
                   qc,t,s = hω (zc,t,s ) = P Yc,t,s  = 1 | zc,t,s ,             (3)
   where zc,t,s combines national context with sport-specific allocation, partici-
pation, history, and competitive opportunity. Thus, Module A estimates national
medal capacity, whereas Module B characterizes how that capacity is expressed
across sports.

Model selection and temporal learning. Stage 1 and Module B compare nine clas-
sifiers: LR, RF [2], SVM [5], KNN, BPNN, DT, XGBoost [3], CatBoost [14], and
Gaussian NB. Stage 2 compares linear regression, Ridge, RF, SVR, KNN, BPNN,
DT, XGBoost, and CatBoost. Models are selected solely by expanding-window
development performance. Algorithm 1 summarizes the complete pipeline.

Explainable AI and nonlinear responses. SHAP characterizes additive feature
contributions to model outputs [9,8]. For an observation x,
                                              M
                                              X
                              f (x) = ϕ0 +          ϕj (x),                     (4)
                                              j=1

   where ϕ0 is the expected output and ϕj is the contribution of feature j.
Mean absolute SHAP summarizes global relevance, while signed values preserve
contribution direction.


                                          5
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


    Because the selected predictors are not necessarily tree-based, TreeSHAP [10]
is applied to independently fitted tree models with closely matched temporal per-
formance. LOWESS [4] summarizes nonlinear SHAP responses; a zero crossing
is treated as a model-implied effect threshold, indicating a sign change in average
contribution relative to the model baseline. These thresholds describe predic-
tive, not causal, effects. SHAP magnitudes are interpreted within each module
because Modules A and B use different reference models and output spaces.

Country profiles and relative sport advantage. To examine cross-sport hetero-
geneity, the 2024 NOCs are grouped into four descriptive profiles using k-means
on standardized national resource, delegation, and historical characteristics [11].
Profiles are used only for post-hoc interpretation. For profile p and sport s, the
country-context SHAP contribution is centered by the profile’s participation-
weighted cross-sport baseline:
                                               P       country
                                 country       r np,r Φp,r
                      CAp,s = Φp,s         −       P             ,             (5)
                                                   r np,r
            country
   where Φp,s     is the mean summed country-context contribution and np,s is
the corresponding cell size. Positive values indicate a more favorable contribution
than the same profile’s cross-sport baseline.


2.4   Evaluation Protocol

We use expanding-window validation to reproduce future-Games forecasting us-
ing only historically available information [19]. The development validation edi-
tions are 2008, 2012, 2016, and 2020, while Paris 2024 is withheld from model
selection, preprocessing, and threshold tuning.
    Average precision (AP) is the primary classification metric under class imbal-
ance [6,16], with ROC-AUC, F1, MCC, accuracy, balanced accuracy, and Brier
score reported as complementary diagnostics. Stage 2 is evaluated by RMSE and
MAE, with R2 reported secondarily. Classification thresholds maximize MCC
on pooled development predictions and remain fixed for 2024. Robustness is as-
sessed against previous-Games persistence, feature-block ablation, and an NOC-
identity sensitivity test; NOC identity is excluded from the primary predictive
and explainable models.


3     Results and Discussion

3.1   Predictive Performance

Temporal Model Selection. Table 2 reports model performance over the four
expanding-window validation folds. The preferred learner varies across the three
prediction tasks. For national medal attainment, LR achieves the highest mean
AP (0.9569 ± 0.0083), narrowly outperforming RF, CatBoost, and XGBoost. For


                                           6
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).

Table 2. Temporal development performance over four expanding-window folds.
Higher AP is better; lower RMSE is better. Bold values indicate the selected model for
each task.

             Classification: AP (mean±SD)               Module A Stage 2
           Model    Module A       Module B       Regressor RMSE (mean±SD)
           LR      0.957±0.008      0.755±0.032   XGB          4.898±0.751
           RF       0.955±0.006     0.776±0.020   CB            5.438±0.683
           SVM      0.949±0.008     0.755±0.032   RF            5.550±1.126
           KNN      0.941±0.009     0.743±0.012   BPNN          5.702±1.705
           BPNN     0.951±0.010    0.783±0.030    Ridge         5.779±1.508
           DT       0.879±0.039     0.667±0.033   Linear        5.780±1.506
           XGB      0.952±0.007     0.772±0.019   DT            6.032±1.278
           CB       0.954±0.007     0.778±0.022   KNN           6.397±1.779
           NB       0.939±0.021     0.611±0.027   SVR           8.741±2.061


             Table 3. Performance on the withheld Paris 2024 Games.

         Task                    Model / output     AP     ROC-AUC      F1    MCC
         A: medal attainment     LR               0.946       0.949   0.874   0.781
         B: sport medal status   BPNN             0.781       0.904   0.694   0.601
         Count evaluation                         RMSE        MAE         R2
         A: true winners         XGBoost          3.894       2.487      0.961
         A: end-to-end           Continuous       2.659       1.248      0.965




medal accumulation among medal-winning NOCs, XGBoost obtains the lowest
development RMSE (4.898±0.751 medals). At the finer NOC–sport level, BPNN
achieves the highest mean AP (0.7825 ± 0.0297).
    The contrast is informative. Under the same temporal protocol, national
medal attainment is best captured by a comparatively simple decision surface,
whereas nonlinear learners are selected for conditional medal counts and sport-
level success. Model complexity is therefore task-dependent rather than uni-
formly beneficial.

External Validation and Error Analysis. The model ranking transfers well
to the untouched Paris 2024 Games (Table 3). Module A LR achieves AP=0.9464
and ROC-AUC=0.9487 on 204 NOCs, compared with a development AP of
0.9569. Module B shows similarly limited temporal degradation: BPNN reaches
AP=0.7809 and ROC-AUC=0.9036 on 1,876 NOC–sport observations, almost
identical to its development AP of 0.7825. The close development–test agreement
supports temporal stability of the selected models into the 2024 cycle (Fig. 1).
     For medal counts, XGBoost attains RMSE=3.894 and MAE=2.487 among
the 90 true medal-winning NOCs. When combined with the locked Stage 1 deci-
sion rule, the complete two-stage system reaches an end-to-end RMSE of 2.659,
MAE of 1.248, and R2 = 0.9653 across all NOCs. The classification gate iden-
tifies 76 of the 90 medal-winning NOCs, with eight false positives and 14 false
negatives.
     The actual–predicted comparison further exposes where the remaining er-
rors occur. The model predicts 110.1 medals for the USA compared with 126


                                              7
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).

                                                                                                              0 R G X O H  $    ( [ W H U Q D O       3 H U I R U P D Q F H

                                                                        D   5 2 &  F X U Y H                                                                                                                                                    E   3 U H F L V L R Q  U H F D O O  F X U Y H
                                                                                                                                                                                            



                                                                                                                                                                                            
   7 U X H  3 R V L W L Y H  5 D W H




                                                                                                                                                                                            




                                                                                                                                                                        3 U H F L V L R Q
                                                                                                                                 0 R G H O   $ 8 &                                                          0 R G H O   $ 3 
                                                                                                                                 / 5                                                              / 5        
                                                                                                                                    5 )                                                                 5 )        
                                                                                                                                    6 9 0                                                               6 9 0        
                                                                                                                                    . 1 1                                                               . 1 1        
                                                                                                                                    % 3 1 1                                                             % 3 1 1        
                                                                                                                                 ' 7                                                              ' 7        
                                                                                                                                    ; * %                                                               ; * %        
                                                                                                                                    & %                                                                 & %        
                                                                                                                                    1 %                                                                 1 %        
                                                                                                                                    5 D Q G R P                                                                 % D V H O L Q H        
                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                   
                                                                     ) D O V H  3 R V L W L Y H  5 D W H                                                                                                                                                             5 H F D O O

                                                                                                              0 R G X O H  %    ( [ W H U Q D O       3 H U I R U P D Q F H

                                                                        D   5 2 &  F X U Y H                                                                                                                                                    E   3 U H F L V L R Q  U H F D O O  F X U Y H
                                                                                                                                                                                            



                                                                                                                                                                                            
   7 U X H  3 R V L W L Y H  5 D W H




                                                                                                                                                                                            
                                                                                                                                                                        3 U H F L V L R Q




                                                                                                                                 0 R G H O   $ 8 &                                                          0 R G H O   $ 3 
                                                                                                                                 / 5                                                              / 5        
                                                                                                                                    5 )                                                                 5 )        
                                                                                                                                    6 9 0                                                               6 9 0        
                                                                                                                                    . 1 1                                                               . 1 1        
                                                                                                                                    % 3 1 1                                                             % 3 1 1        
                                                                                                                                 ' 7                                                              ' 7        
                                                                                                                                    ; * %                                                               ; * %        
                                                                                                                                    & %                                                                 & %        
                                                                                                                                    1 %                                                                 1 %        
                                                                                                                                    5 D Q G R P                                                                 % D V H O L Q H        
                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                   
                                                                     ) D O V H  3 R V L W L Y H  5 D W H                                                                                                                                                             5 H F D O O


Fig. 1. External Paris-2024 discrimination for Module A (top) and Module B (bottom).
All AP and ROC-AUC values are computed from the original prediction scores.


observed, 80.0 versus 91 for China, 51.1 versus 64 for France, and 17.8 versus 32
for South Korea. The continuous predictions sum to 996.7 medals compared with
1,038 observed, indicating mild aggregate underprediction that is concentrated
mainly among high-medal NOCs and breakthrough medal winners. Thus, high
overall R2 does not imply uniform accuracy across the outcome distribution.

3.2                                                   National Medal Capacity
Medal Attainment and Accumulation. Feature-block ablations reveal that
entering the medal-winning set and accumulating medals are related but not
identical prediction problems (Table 4). For Stage 1, removing delegation infor-
mation reduces AP from 0.9569 to 0.9413, a larger deterioration than removing
national history (0.9495). By contrast, in Stage 2, removing historical perfor-
mance raises RMSE from 4.898 to 6.739, compared with 5.656 after removing
delegation variables.
    This difference suggests a meaningful separation between medal attainment
and medal accumulation. Current delegation composition provides a strong signal


                                                                                                                                                                       8
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).

Table 4. Feature-block ablations over the temporal development folds. Higher AP and
lower RMSE indicate better performance.

           A Stage 1 (AP)            A Stage 2 (RMSE)            Module B (AP)
     Specification      Score Specification        Score Specification            Score
     Full               0.9569   Full              4.898   Full                   0.7825
     No delegation      0.9413   No delegation     5.656   No sport allocation    0.7195
     No history         0.9495   No history        6.739   No sport history       0.7730
     Macro/Games only   0.8382   Macro/Games only 14.211   Country context only   0.4851
                                                           Sport-specific only    0.7798




of whether an NOC possesses sufficient competitive breadth to cross the medal-
entry boundary, whereas accumulated Olympic experience becomes increasingly
important once medal-winning capacity has already been established.
    A macro/Games-only model remains informative but performs substantially
worse: AP falls to 0.8382 for attainment and RMSE rises to 14.211 for medal
accumulation. This should not be interpreted as evidence that socioeconomic
conditions are unimportant. Rather, macroeconomic conditions provide a broad
background capacity signal whose predictive value is sharpened by delegation
formation and accumulated sporting experience.


Feature Attribution and Nonlinear Responses. The SHAP analysis sharp-
ens this interpretation from feature blocks to individual effects. Delegation size
(lnDEL) produces the largest mean absolute SHAP value (0.137), followed by
previous-Games medals (MED_L1, 0.078), historical medal-Games rate (PMR,
0.076), prior-medalist share (PMD, 0.054), and sport entropy (SENT, 0.054).
GDP remains the leading purely economic variable (0.030). Hence, economic
scale is not the strongest immediate predictor, but it remains a systematic com-
ponent of the national capacity structure.
    Importantly, global importance alone obscures the direction and shape of
these effects. In Fig. 2, the sign of a SHAP value indicates whether a feature
raises or suppresses the model output relative to its baseline. We therefore in-
terpret the zero crossing of each smoothed response as a model-implied effect
threshold. For delegation size, the threshold occurs at lnDEL = 3.10, equivalent
to approximately 21 athletes. Delegations below this level exert a predominantly
negative predictive effect on medal probability; once the threshold is crossed,
the contribution becomes positive and rises rapidly before flattening for larger
delegations. The shape therefore combines a threshold effect with diminishing
marginal predictive gains.
    GDP exhibits a similarly informative but smoother nonlinear structure. Its
SHAP response crosses zero at lnGDP = 23.49, corresponding to approximately
US$15.9 billion. Below this level, GDP contributes negatively to the national
medal prediction relative to the model baseline; above it, the contribution be-
comes positive. The effect grows most rapidly across the middle of the GDP
distribution and subsequently approaches a plateau at high income scales. Thus,
the model does not imply that economic resources are irrelevant or that their


                                              9
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


                                             (b1)
     (a)




                                             (b2)




                                             (b3)




Fig. 2. Feature attribution and nonlinear responses in Module A. Panel (a) shows the
SHAP summary and mean absolute importance. Panels (b1)–(b3) show the nonlinear
responses of delegation size, GDP, and previous-Games medals, respectively.



contribution grows linearly without bound. Instead, GDP displays both an effect
threshold and a saturation pattern: sufficient economic scale appears to provide
an enabling condition for competitive success, after which additional economic
size yields progressively smaller changes in predicted medal probability.
    Previous-Games medals (MED_L1) display a distinct step-like response.
Its SHAP contribution rises sharply from the low-medal range and quickly
reaches a relatively stable positive plateau. This indicates that recent medal
experience captures a strong persistence effect: once a country has established
medal-winning capability, additional previous-Games medals generate only lim-
ited marginal increases in predicted medal probability.
   Taken together, these results distinguish resource availability from resource
conversion and accumulated competitive experience. GDP defines part of the
socioeconomic foundation, whereas delegation size, prior medal experience, and
sport breadth more directly describe how that foundation is converted into
Olympic competitiveness. This extends the conventional resource-based expla-
nation of Olympic success by showing that the predictive effects are strongly
nonlinear and operate through different stages of competitive capacity [1,17].


                                        10
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


3.3   Sport-Specific Advantage
Sport-Level Predictive Drivers. Moving from the national to the NOC–
sport level changes both the relative importance and the functional form of the
predictive factors. The sport-specific-only specification reaches AP=0.7798, close
to the full model (0.7825), whereas country context alone falls to 0.4851. Re-
moving sport allocation produces the largest deterioration (AP=0.7195). These
results show that national capacity alone cannot determine where medals are
won; the conversion of national resources into medals is primarily resolved at
the sport level.
    The conceptual SHAP ranking reinforces this result. Sport athlete count
(SAC) has the largest mean absolute contribution (0.853), followed by sport
event entries (SEE, 0.482), same-sport historical medal rate (SHMR, 0.401),
overall delegation size (0.291), national historical medal rate (0.254), and
previous-Games same-sport medal status (0.239). Sport identity itself also car-
ries substantial information (0.227). Hence, sport allocation, sport history, and
the type of sport jointly determine how broad national capacity is expressed at
the competitive level. These SHAP magnitudes are interpreted within Module
B and are not numerically comparable with Module A.
    More importantly, the dependence responses in Fig. 3 reveal that these effects
are not uniformly linear. SAC crosses the zero-SHAP line at approximately 6.57
athletes: sport delegations below roughly seven athletes tend to exert a negative
effect on the model output, whereas larger allocations contribute positively. The
curve subsequently flattens, again revealing diminishing predictive returns to
scale. SHMR crosses from negative to positive at approximately 0.239, indicating
that a sufficiently established same-sport medal history changes the direction of
its contribution. At the national level within Module B, lnDEL crosses zero
at 4.70, equivalent to an overall delegation of approximately 109 athletes, after
which national delegation capacity provides a positive contribution to sport-level
success.
    Other features display equally important nonlinearities. Event entries rise
rapidly from negative to positive contributions before approaching saturation,
while prior-medalist share increases strongly at low-to-moderate levels and
then levels off. By contrast, several responses are non-monotonic: the effects
of returning-athlete share and sport-event availability can strengthen over
one part of the feature range and weaken over another. GDP also retains a
nonlinear positive region at the sport level, but with smaller magnitude than
direct sport-allocation variables. These patterns explain why simple linear
resource-performance relationships are insufficient: the sign and magnitude of
a factor’s contribution depend on where a country or sport lies within the
observed feature range.

Country Profiles and Comparative Advantage. The feature-level results
describe average behavior across NOCs, but the same national resources need
not generate the same effect in every sport. We therefore examine heterogeneity
across national capacity profiles and sport contexts. The 2024 NOCs form four


                                       11
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


                                                                                                                                                                                                        Module B SHAP Dependence (CB)
                                                                                                                                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               + L J K
                                                                                                                                                                                                                                                                                                                                                                                                                           
                                       




                                                                                                                                                                                                                                                                        6 + $ 3  6 + 0 5 




                                                                                                                                                                                                                                                                                                                                                                                                       6 + $ 3  O Q ' ( / 
           6 + $ 3  6 $ & 




                                                                                                                                6 + $ 3  6 ( ( 
                                                                                                                                                                                                                                                                                                                                                                                                                           
                                       
                                                                                                                                                                                                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                                                        
                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                                                                    
                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                    
                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                    6 $ &                                                                                                                          6 ( (                                                                                                                                   6 + 0 5                                                                                                                                    O Q ' ( /



                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                      




                                                                                                                                      6 + $ 3  6 + 0 B /  
                                                                                                                                                                                                                                                                                                                                                                                                                                   




                                                                                                                                                                                                                                                                              6 + $ 3  6 3 0 ' 




                                                                                                                                                                                                                                                                                                                                                                                                       6 + $ 3  6 5 ( 7 
                                                                                                                                                                     
           6 + $ 3  3 0 5 




                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                                                                                                                                        

                                                                                                                                                                                                                                                                                                                                                                                                                       




                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          1 R U P D O L ] H G  I H D W X U H  Y D O X H
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
                                                                                    3 0 5                                                                                                                      6 + 0 B /                                                                                                                                   6 3 0 '                                                                                                                                   6 5 ( 7


                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                     




                                                                                                                                                                                                                                                                              6 + $ 3  6 * ( 
           6 + $ 3  6 $ 6 




                                                                                                                                      6 + $ 3  ( 9 7 




                                                                                                                                                                                                                                                                                                                                                                                                       6 + $ 3  3 * 
                                                                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                
                                                                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                                                                                                                                                             
                                                                                    6 $ 6                                                                                                                          ( 9 7                                                                                                                                     6 * (                                                                                                                                      3 *


                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                                                                                                                                             
                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                         
                                                                                                                                      6 + $ 3  0 ( ' B /  
           6 + $ 3  O Q * ' 3 




                                                                                                                                                                                                                                                                                                                                                                                                       6 + $ 3  6 + 3 * 
                                                                                                                                                                  
                                                                                                                                                                                                                                                                              6 + $ 3  8 5 % 


                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                                                                                                                           
                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               / R Z
                                                                                                                                                                                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                        
                                       
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
                                                                                O Q * ' 3                                                                                                                       0 ( ' B /                                                                                                                                   8 5 %                                                                                                                                    6 + 3 *




Fig. 3. Nonlinear SHAP dependence patterns in Module B. Positive and negative values
indicate upward and downward effects on the model output relative to its baseline.
Several variables exhibit threshold, saturation, or non-monotonic effects, demonstrating
that sport-specific competitive advantage cannot be reduced to linear resource scaling.
EVT is constant across the Paris 2024 observations (329 events), whereas SHM_L1 is
binary; LOWESS curves are therefore omitted for both variables.



descriptive profiles containing 51, 77, 65, and 11 countries. The profiles span a
broad capacity gradient, with Profile 1 at the lower-capacity end and Profile 4 at
the higher-capacity end, while Profiles 2–3 represent intermediate but distinct
configurations. Rather than comparing raw SHAP levels—which would largely
reproduce overall differences in national capacity—we center country-context
SHAP within each profile.
     The resulting heatmap in Fig. 4 reveals clear profile–sport heterogeneity.
Among cells with at least ten observations, Profile 4 shows its strongest positive
relative effects in cycling (0.299), swimming (0.269), athletics (0.228), and box-
ing (0.172). Profile 3 instead displays positive comparative effects in triathlon
(0.165), tennis (0.123), weightlifting (0.109), and equestrianism (0.082). Profile 2
is relatively advantaged in shooting (0.215) and taekwondo (0.075), whereas Pro-
file 1 shows no positive centered effect among sports meeting the same sample-
size criterion.
     These differences are important because the centered score controls for each
profile’s own overall capacity level. A strong national resource base therefore does
not translate into a uniform positive effect across the Olympic program. Instead,
the contribution of national context is conditional on the sport in which that


                                                                                                                                                                                                                                                                                              12
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).

                 & R X Q W U \  3 U R I L O H  î  6 S R U W  & R P S D U D W L Y H  $ G Y D Q W D J H   3 U R I L O H  & H Q W H U H G 

 Prf 1
                                                                                                                                                       




                                                                                                                                                            F R X Q W U \  F R Q W H [ W  6 + $ 3
                                                                                                                                                       
 Prf 2


                                                                                                                                                       
                                                                                                                                                       
 Prf 3




                                                                                                                                                       
  Prf 4




                                                                                                                                                        




       E O H  R
        & D  Q Q L V
       6 Z  H W L F V


         6 K  G R




               6 D  J

        : U  J




            ) H  U \
         P Q  J


         V W U  Q
          7 U L  V P
                              O R Q
                                 L V
         H N  J
             & \  J
                                Q J




               % R  J


             5 R  J




         L J K  J




      % D  V W L F V
            $ U F  J
   7 D  R Q G
                         [ L Q


                       Z L Q




     * \  Q F L Q


     X H  W R
     7 D  V W O L Q
                           W L Q
                       F O L Q


                         L O L Q




    : H  Q R H L Q

                             L Q




                         Q Q
                        K H
                      - X
                      P L




                           L
                 D W K
                  W O L I W




 ( T  L Q
                L D Q
                 R R




               7 H




                7 H
                  D
                     O




               P
             L P




                Z
           $ W K




                H




            G
Fig. 4. Country-profile × sport comparative advantage in Paris 2024. Values are profile-
centered country-context SHAP contributions. Positive values indicate sports receiving
a more favorable national-context effect than the profile’s own cross-sport baseline,
while negative values indicate a less favorable relative effect.



capacity is deployed. In this sense, relative advantage reflects the combination of
general national capacity and sport-specific competitive structures rather than
economic strength alone.
    This profile–sport heterogeneity also provides the applied interpretation of
Module B. Countries with similar overall capacity may occupy different sport-
specific opportunity spaces, implying that benchmarking based solely on GDP,
population, or total medals obscures meaningful specialization. The centered
SHAP framework makes these differences explicit and provides a data-driven
basis for comparing where a national competitive profile is relatively more or
less favorable.



3.4       Robustness Analysis


The main findings remain stable across three complementary robustness checks.
First, the proposed framework consistently outperforms previous-Games per-
sistence: national medal-status AP increases from 0.7662 to 0.9464, end-to-end
medal-count RMSE decreases from 3.256 to 2.659 (18.3%), and sport-level AP
rises from 0.5172 to 0.7809. Second, adding explicit NOC identity changes the
2024 AP only marginally (0.9464 to 0.9475), indicating that the national rank-
ing is driven primarily by measured structural, delegation, and historical fea-
tures rather than country labels. Third, the tree-based reference models used for
SHAP interpretation remain closely matched to the primary predictive models,
with development AP gaps of only 0.0022 for Module A and 0.0041 for Module
B. These results indicate that the predictive gains and corresponding interpre-
tation are not artifacts of historical carry-over, country-identity memorization,
or substantially weaker explanation models.


                                                                                        13
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


4   Conclusion

We propose a temporally validated and explainable two-level framework linking
national Olympic medal capacity with sport-specific competitive advantage. On
the withheld Paris 2024 test set, the national classifier achieves AP=0.9464 and
the complete two-stage model reaches an end-to-end RMSE of 2.659 medals,
reducing RMSE by 18.3% relative to previous-Games persistence; at the sport
level, AP rises from 0.5172 to 0.7809. The two analytical levels reveal a consis-
tent conversion structure: delegation characteristics are particularly informative
for medal attainment, accumulated competitive history for medal accumulation,
and sport-specific allocation and history for where medals are won. SHAP depen-
dence further identifies nonlinear capacity transitions, with GDP and delegation
size changing from negative to positive contributions at approximately US$15.9
billion and 21 athletes, respectively, and sport athlete count at roughly seven
athletes. Country profiling shows that similar broad capacity does not translate
uniformly across sports, revealing distinct profile-specific relative advantages.
Overall, Olympic competitiveness depends not only on national resources, but
on how those resources and accumulated expertise are converted into delegation
capacity and sport-specific specialization. This provides an interpretable basis
for benchmarking and resource-allocation analysis in elite sport.
    The analysis is observational, so SHAP effects and model-implied thresholds
should not be interpreted as causal intervention effects. Future work will incor-
porate richer institutional and athlete-level information and test the stability of
these thresholds and profile–sport patterns across subsequent Olympic cycles.


Acknowledgements

This work was supported by the Key Laboratory of Social Computing and Intel-
ligent Governance in Western Sichuan Plateau at Sichuan Minzu College (Grant
No. CXGY202608), through the project “Research on the Measurement and En-
hancement Strategies of the Resilience of the Agro-pastoral Industry Chain and
Supply Chain in the Western Sichuan Plateau under Extreme Climate Distur-
bances”, and the Scientific Research Start-up Project for Introduced Talents of
Chengdu University of Information Technology, “Research on the Benefit-Sharing
and Compensation Mechanism for Coordinated Development of the Chengdu–
Chongqing Economic Circle” (Grant No. KYTZ202298).


References

 1. Bernard, A.B., Busse, M.R.: Who wins the Olympic Games: economic resources
    and medal totals. Rev. Econ. Stat. 86(1), 413–417 (2004). https://doi.org/10.
    1162/003465304774201824
 2. Breiman, L.: Random forests. Mach. Learn. 45, 5–32 (2001). https://doi.org/
    10.1023/A:1010933404324


                                        14
Author-prepared version accepted at ICONIP 2026 (Springer CCIS).


 3. Chen, T., Guestrin, C.: XGBoost: a scalable tree boosting system. In: Proc. 22nd
    ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining, pp. 785–794.
    ACM (2016). https://doi.org/10.1145/2939672.2939785
 4. Cleveland, W.S.: Robust locally weighted regression and smoothing scatterplots. J.
    Am. Stat. Assoc. 74(368), 829–836 (1979). https://doi.org/10.1080/01621459.
    1979.10481038
 5. Cortes, C., Vapnik, V.: Support-vector networks. Mach. Learn. 20, 273–297 (1995).
 6. Davis, J., Goadrich, M.: The relationship between precision–recall and ROC curves.
    In: Proc. 23rd Int. Conf. Machine Learning (ICML), pp. 233–240. ACM (2006).
 7. Forrest, D., Sanz, I., Tena, J.D.: Forecasting national team medal totals at the
    Summer Olympic Games. Int. J. Forecast. 26(3), 576–588 (2010). https://doi.
    org/10.1016/j.ijforecast.2009.12.007
 8. Lai, Y., Wan, G., Qin, X.: Decoding China’s new-type industrialization: insights
    from an XGBoost-SHAP analysis. J. Clean. Prod. 478, 143927 (2024). https:
    //doi.org/10.1016/j.jclepro.2024.143927
 9. Lundberg, S.M., Lee, S.-I.: A unified approach to interpreting model predictions.
    In: Advances in Neural Information Processing Systems 30, pp. 4765–4774 (2017).
10. Lundberg, S.M., Erion, G., Chen, H., et al.: From local explanations to global
    understanding with explainable AI for trees. Nat. Mach. Intell. 2(1), 56–67 (2020).
11. MacQueen, J.: Some methods for classification and analysis of multivariate observa-
    tions. In: Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics
    and Probability, vol. 1, pp. 281–297. University of California Press, Berkeley (1967).
12. Mullahy, J.: Specification and testing of some modified count data models.
    J. Econom. 33(3), 341–365 (1986). https://doi.org/10.1016/0304-4076(86)
    90002-3
13. Nevill, A.M., Balmer, N.J., Winter, E.M.: Congratulations to team GB, but why
    should we be so surprised? Olympic medal count can be predicted using logit
    regression models that include “home advantage”. Br. J. Sports Med. 46(14), 958–
    959 (2012). https://doi.org/10.1136/bjsports-2012-091719
14. Prokhorenkova, L., Gusev, G., Vorobev, A., Dorogush, A.V., Gulin, A.: CatBoost:
    unbiased boosting with categorical features. In: Advances in Neural Information
    Processing Systems 31, pp. 6638–6648 (2018).
15. Ribeiro, M.T., Singh, S., Guestrin, C.: “Why Should I Trust You?”: Explaining the
    predictions of any classifier. In: Proc. 22nd ACM SIGKDD Int. Conf. Knowledge
    Discovery and Data Mining, pp. 1135–1144. ACM (2016). https://doi.org/10.
    1145/2939672.2939778
16. Saito, T., Rehmsmeier, M.: The precision–recall plot is more informative than the
    ROC plot when evaluating binary classifiers on imbalanced datasets. PLoS ONE
    10(3), e0118432 (2015). https://doi.org/10.1371/journal.pone.0118432
17. Scelles, N., Andreff, W., Bonnal, L., Andreff, M., Favard, P.: Forecasting national
    medal totals at the Summer Olympic Games reconsidered. Soc. Sci. Q. 101(2),
    697–711 (2020). https://doi.org/10.1111/ssqu.12782
18. Schlembach, C., Schmidt, S.L., Schreyer, D., Wunderlich, L.: Forecasting the
    Olympic medal distribution – a socioeconomic machine learning model. Tech-
    nol. Forecast. Soc. Change 175, 121314 (2022). https://doi.org/10.1016/j.
    techfore.2021.121314
19. Tashman, L.J.: Out-of-sample tests of forecasting accuracy: an analysis and review.
    Int. J. Forecast. 16(4), 437–450 (2000).
20. World Bank: World Development Indicators (WDI). World Bank DataBank (2026).
    https://databank.worldbank.org/source/world-development-indicators.
    Last accessed 16 Sep 2026.


                                           15
