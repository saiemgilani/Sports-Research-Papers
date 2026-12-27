<!-- source: library/preprints/arXiv/2026/2026 - DShuttleNet A Badminton Doubles Dataset for Evaluating Team Coordination - Jhang et al.pdf -->
<!-- item: https://arxiv.org/abs/2610.14016 -->
<!-- authors: Guan-Yi Jhang, Chiencheng Chiang, Wei-Kai Chen, Hui-Ching Yu, Hsu-Chao Lai, Hwai-Jung Hsu, Wang Chih-Chuan, Jhy-Cheng Huang, Jiun-Long Huang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# DShuttleNet: A Badminton Doubles Dataset for Evaluating Team Coordination

                                                DShuttleNet: A Badminton Doubles Dataset for
                                                       Evaluating Team Coordination


                                                         Guan-Yi Jhang                                       Chiencheng Chiang
                                             National Yang Ming Chiao Tung University             National Yang Ming Chiao Tung University
                                                  jhangguanyi.c@nycu.edu.tw                          chienchiang.cs14@nycu.edu.tw
arXiv:2610.14016v1 [cs.LG] 29 Sep 2026




                                                          Wei-Kai Chen                                         Hui-Ching Yu
                                             National Yang Ming Chiao Tung University             National Yang Ming Chiao Tung University
                                                      hyes96361@gmail.com                          lillian.hc.yu.cs11@nycu.edu.tw

                                                               Hsu-Chao Lai                                 Hwai-Jung Hsu
                                                           Chang Gung University                          Feng Chia University
                                                          hsuchaolai@cgu.edu.tw                         hjhsu@mail.fcu.edu.tw

                                                        Wang Chih-Chuan                                      Jhy-Cheng Huang
                                             National Yang Ming Chiao Tung University             National Yang Ming Chiao Tung University
                                                       wangcc@nycu.edu.tw                                  jchuang@nycu.edu.tw

                                                                                   Jiun-Long Huang
                                                                        National Yang Ming Chiao Tung University
                                                                                 jlhuang@nycu.edu.tw



                                                                                          Abstract
                                                     Most existing sports datasets are individual-centric or ball-centric, focusing on indi-
                                                     vidual player actions while ignoring interactions among teammates. In badminton
                                                     doubles, tactical success is governed by rapid team formation and coordination,
                                                     yet standard resources for modeling these player interactions are scarce. To bridge
                                                     this gap, we present DShuttleNet, a comprehensive dataset for badminton dou-
                                                     bles curated from elite BWF World Tour tournaments. Beyond trajectory data,
                                                     DShuttleNet uniquely incorporates expert-labeled "Loss Reasons," transforming
                                                     the dataset into a diagnostic tool for causal tactical evaluation. We formally de-
                                                     fine two geometry-driven representations, Teammate-Relative Angle (TRA) and
                                                     Vertical Shot Angle (VSA), to characterize coordination and shot aggressiveness.
                                                     To quantify interpersonal synergy, we introduce novel metrics, Court Coverage
                                                     Efficacy Index (CCEI) and Threat Load Asymmetry Index (TLAI), which evaluate
                                                     the often-overlooked non-hitting partner’s role and defensive coordination. Experi-
                                                     mental results demonstrate that conventional models suffer from underfitting when
                                                     failing to incorporate these coordination-centric features, highlighting the critical
                                                     importance and potential impact of releasing DShuttleNet. Dataset is available at:
                                                     https://doi.org/10.34740/kaggle/dsv/16097938.


                                         1    Introduction
                                         In the field of team sports science, the interaction between players is the fundamental core of team
                                         performance, yet it remains one of the most elusive phenomena to define and quantify [20]. Most

                                         Preprint.

                 Table 1: Comparative analysis of existing sports datasets and ours.
                                      Data              Multi- Shot Player Formation Point Loss
    Dataset (Year Venue)                       Level
                                      Scale             Players Type Positions Aware  Reason
    DeepSportradar (2022 ACMMM) 1.6M Event                ✓     ×       ✓          ×           ×
    SoccerNet-v2 (2021 CVPR)   110,458 Action             ✓     ✓       ✓          ×           ×
    THETIS (2013 CVPR)          8,374 Action              ×     ✓       ✓          ×           ×
    TTNet (2020 CVPR)           4,271 Event               ×     ×       ✓          ×           ×
    ShuttleSet (2023 KDD)       43,156 Stroke             ×     ✓       ✓          ×           ✓
    DShuttleNet (ours)                54,141 Stroke       ✓     ✓       ✓          ✓           ✓


analytical methods focus on isolated trajectories [16], failing to capture underlying coordination as
measurable data. This ball-centric bias persists even in state-of-the-art datasets like HockeyAI [11] and
Club-Football [8], which prioritize on-ball actions (e.g., puck-carrying or kicking) while overlooking
critical off-ball spatial adjustments. This neglect of non-ball-carrying coordination is particularly
limiting in badminton doubles [4]. Unlike singles where individual execution remains foundational,
doubles complexity is driven by reciprocal compensation [21]: a collaborative mechanism where
players dynamically adjust positioning to cover spatial vulnerabilities. This persistent gap in sports
data motivates us to redefine player dynamics through a formation-aware perspective, where a player’s
movement is explicitly quantified in relation to their teammate.
Despite significant progress in individual sports analysis [16, 24, 23, 2] and badminton singles
[31, 15, 29], two primary challenges of modeling doubles remain: (1) the annotation of high-
quality four-player spatial positions and (2) the lack of standardized and objective metrics to
define and quantify team coordination. As quantified in Table 1, existing sports datasets exhibit
critical gaps across three dimensions: annotation precision, multi-agent dynamics, and tactical depth.
While large-scale repositories like SoccerNet-v2 [2] provide extensive event-level labels, they lack
the stroke-level spatial context necessary for granular tactical analysis. Conversely, specialized
racket sports datasets such as THETIS [9], TTNet [25], and ShuttleSet [29] focus strictly on singles,
omitting the multi-player tracking required for doubles coordination. Crucially, formation-aware
features, which are essential for capturing tactical synergy, are entirely absent from all existing public
resources.
To bridge these gaps, we propose a new comprehensive dataset, namely DShuttleNet, to provide the
first stroke-level doubles dataset with synchronized spatial positions for all four players, uniquely
integrating formation-aware representations and diagnostic point-loss reasons. This framework shifts
the analytical focus from isolated trajectories to collaborative formations, enabling a reproducible
diagnosis of team coordination. Our key contributions are summarized as follows:

       • Constructing a High-Quality, Expert-Annotated Dataset for Causal Evaluation: We
         present the first public stroke-level badminton doubles dataset, comprising 58 matches, 4,483
         rallies, and 54,141 shots from top-tier international tournaments between 2022 and 2025.
         Unlike existing datasets that focus on individual trajectories, DShuttleNet provides synchro-
         nized spatial positions for all four players and uniquely incorporates expert-annotated "Loss
         Reasons" categorized into six mutually exclusive types. This structural depth enables the
         dataset to serve as a diagnostic tool for causal tactical evaluation rather than a purely descrip-
         tive movement log. Dataset is available at: https://doi.org/10.34740/kaggle/dsv/16097938.
       • Defining Geometry-driven and Formation-aware Representations: We formally define
         two geometric metrics: Teammate-Relative Angle (TRA) and Vertical Shot Angle (VSA)
         to characterize team coordination and shot aggressiveness in the context of doubles. By
         integrating both angular features, we establish a data-driven framework that provides a deep
         understanding between team formations and tactical dynamics, effectively eliminating the
         ambiguity inherent in traditional experience-based interpretations.
       • Proposing a Quantitative Metric for Teammate Coordination: To address the challenge
         of quantifying interpersonal synergy, we introduce two novel metrics. On the offensive side,
         we propose Court Coverage Efficacy Index (CCEI), which measures the success rate of the
         non-hitting partner in executing the reciprocal compensation, which is often overlooked
         in existing studies. On the defensive side, motivated by the Voronoi diagram framework


                                                    2

      Figure 1: Expert-driven annotation pipeline.                    Figure 2: Uniform grid.


                                       Table 2: Dataset statistics.
                  Category     Matches     Rally   Shot Number        Avg. Rally Length
                  Men             24       1,841        15,344               8.33
                  Women           24       1,843        31,737              17.22
                  Mixed           10        799          7,060               8.84
                  Total           58       4,483        54,141              12.08



         [1], we introduce Threat Load Asymmetry Index (TLAI), which quantifies lateral spatial
         coordination by modeling defensive responsibility zones, allowing for the identification of
         severe spatial ruptures that compromise team integrity.

       • Empirical Validation of Tactical Performance: Through extensive analyses and experi-
         ments, we demonstrate the efficacy of the proposed features and metrics. We further reveal
         that existing methods may suffer from underfitting when failing to incorporate these underly-
         ing coordination-centric features, thereby justifying their critical importance. Consequently,
         we identify new research directions facilitated by the coordination-centric features provided
         in DShuttleNet.


2     DShuttleNet: Tactical Coordination Dataset for Badminton Doubles
2.1   Expert-Driven Annotated Process and Diagnostic Feature Extraction
Table 2 presents the basic statistics of DShuttleNet, consisting of elite doubles matches spanning 2022
to 2025. While the overall average rally length is 12.08, both shot counts and rally lengths exhibit a
distinct contrast between men’s and women’s doubles. Given that doubles competition emphasizes
tactical coordination over individual shot variety, DShuttleNet groups 18 shot types found in singles
dataset [29] into 9 primary types: Drop, Push, Smash, Drive, Lift, Net Shot, Clear, Long Serve, and
Short Serve. Their definitions and statistical details are provided in Table 5 and Table 6 in Appendix.
Figure 1 illustrates our annotation pipeline. To guarantee professional-grade accuracy, we first follow
existing protocols for video preprocessing [13, 29], utilizing the shot-by-shot (S 2 ) labeling tool
[14] to extract stroke-level data. The court is mapped to a spatial reference frame from (0, 0) at the
top-left to (61, 134) at the bottom-right. A uniform grid is applied to capture doubles-specific spatial
dynamics, as illustrated in Figure 2. The annotation process is then conducted by domain experts
(national- and varsity-level doubles athletes and coaches), ensuring that every stroke is synchronized
with: (1) Spatial Context: Frame-accurate (x, y) coordinates for all four players and the shuttlecock.
(2) Tactical Metadata: Beyond player identities and shot types, we introduce Point Loss Reasons
as a novel diagnostic feature, as shown in Table 3. Specifically, experts evaluate the outcome of each
rally, categorizing the precise reason for point loss into mutually exclusive classes and identifying
the specific player primarily responsible for the error. This unique addition enables the modeling
of unforced errors and forced tactical breakdowns, providing a deeper layer of analysis not found
in previous datasets. To ensure dataset reliability, domain experts randomly sampled and reviewed
annotated rallies to verify the accuracy of spatial trajectories, scoring logic, and stroke-level records.
Technical details are provided in Appendix D.


                                                    3

                    Table 3: Categorization and definitions of point loss reasons.
      Point Loss Reason             Definition
      Grounded within Boundaries       The shuttlecock lands within the valid court boundaries with-
                                       out the defending team making racket contact.
      Judgment Error                   The defending player intentionally leaves the shuttlecock,
                                       misjudging it as out, but the landing coordinates fall within
                                       the boundaries.
      Net Fault                        The shuttlecock is struck by a player, but its trajectory ter-
                                       minates by hitting the net mesh, failing to cross over to the
                                       opponent’s side.
      Failed Return                    The player attempts a stroke, but the shuttlecock lands on
                                       their own side of the court without reaching the net.
      Out of Bounds                    The shuttlecock crosses the net, but its terminal landing point
                                       falls outside the legal court boundaries.
      Faults                           Other actions resulting in an immediate point loss according
                                       to BWF regulations (e.g., service faults, racket touching the
                                       net, or shuttlecock hitting a player’s body).

(0, 134)                   (61, 134)




                       1




                   2




 (0, 0)                     (61, 0)

          (a) TRA example.                  (b) Smash position                      (c) Lift position
Figure 3: Visualization of TRA and player distributions in smash and lift scenarios. (a) an angle-based
feature for teammate positioning. (b) and (c) show the tactical formation selections: the attacking side
adopts a front-back formation during a smash, while the defensive side uses a side-by-side formation
after a lift to maximize court coverage.


2.2        Geometry-driven Features
2.2.1 Teammate-relative Angle
To better understand team coordination, we introduce a novel geometric measurement, Teammate-
Relative Angle (TRA), θ ∈ [0◦ , 90◦ ], defined as the minimum angle between the line connecting
two teammates and the line parallel to the net, as shown in Figure 3a. Lower angles (θ2 ) indicate a
side-by-side defensive formation and higher angles (θ1 ) represent a front-back offensive alignment.
While θ can be derived from raw (x, y) trajectories, we explicitly model it to prevent tactical
underrepresentation. Most existing trajectory models are designed for smooth movement data (see
[16]), which is significantly different from doubles where players perform frequent sharp shuttle-runs.
By providing θ as a primary feature, we ensure the model captures critical collaborative dynamics
and formation transitions that are often lost in smoothed spatial position sequences.


                                                    4

Figure 4 illustrates the distribution of shot types with respect to given angular distributions. Offensive
(i.e., Drop, Push, Smash) and defensive (i.e., Drive, Lift, Net Shot, Clear) shots exhibit a distinct trend:
offensive shots predominantly occur at higher angles, reflecting an offensive formation, whereas
defensive shots concentrate at lower angles. Consequently, this confirms a clear tactical separation
based on teammates’ angular values.




      Figure 4: Distribution of shot types.                Figure 5: Distribution of VSA-based shot
                                                           types.



2.2.2 Vertical Shuttle Trajectory and Tactical Intent
To quantify the tactical intent behind each stroke, DShuttleNet introduces Vertical Shot Angle
(VSA) as a core categorical feature. Unlike existing ball-centric datasets that primarily record shuttle
landing locations (x, y), our dataset captures the verticality of each trajectory to distinguish between
Downward, Flat, and Upward shots. This physical dimension serves as a critical bridge between raw
movement and high-level tactical transitions.
As demonstrated in Figure 4, VSA exhibits a decisive correlation with team formations. Offensive
downward shots (red) such as smashes and steep drops are concentrated in high-angle intervals (54◦ -
90◦ ). These shots represent an aggressive intent to terminate the rally, which typically triggers a
front-and-back attacking formation. Conversely, defensive upward shots (blue bar), including lifts
and clears, cluster in the lower angle ranges (0◦ –18◦ ). These trajectories represent a "reset" intent,
forcing the team to adopt a side-by-side defensive formation to maximize court coverage.
The scientific value of providing VSA in DShuttleNet lies in its ability to eliminate the ambiguity of
traditional shot labels. By explicitly encoding the vertical intent, we enable models to understand
the causal flow of a rally: how a downward trajectory forces an immediate formation shift. This
multi-dimensional representation allows for a fine-grained analysis of team coordination.


2.3    Spatial Dimension Analysis
To demonstrate the unique analytical potential of this dataset, we integrate the spatial dimension with
player-centric features through uniform grid subdivision. Figure 6 showcases the synergy between
team formation and shot selection at different locations. By leveraging the TRA, a clear tactical
divide is quantified. Defensive shots (blue) are predominantly mapped to low-angle configurations
within the Midcourt, while offensive shots (red) are concentrated at higher-angle formations in the
Backcourt. This mapping confirms that our dataset effectively encodes the relationship between
dynamic team positioning and game state.
Furthermore, Figure 7 uncovers tactical decisions with VSA under different locations and TRA.
While upward shots (blue) predictably align with defensive patterns in the Midcourt, the inclusion of
these intent-based angles allows for the identification of a critical transitional phase involving the
struggle for attack initiative. Specifically, flat shots (green) reveal a tactical intent that is spatially
similar to upward shots but functionally distinct in terms of rally control. Furthermore, the strong
clustering of downward shots (red) at high teammate-relative angles in the Backcourt underscores the
dataset’s precision in representing aggressive scoring behaviors. These multi-dimensional features
collectively provide a more granular representation of badminton tactics than previously available in
existing datasets.


                                                     5

Figure 6: Distribution of shot types and                                               Figure 7: Distribution of VSA-based
spatial dimension.                                                                     shot types and spatial dimension.

 (0, 134)                                (61, 134)   (0, 134)                      (61, 134)       (0, 134)                  (61, 134)




                                Return                           Hitter                                        Hitter




                Failure


                      Success                                                 D2                                        D2
                                                                                                              D1

                                                                D1

             Hitter
    (0, 0)                                (61, 0)     (0, 0)                        (61, 0)         (0, 0)                    (61, 0)

                  (a) CCEI                               (b) Unbalanced TLAI                             (c) Balanced TLAI
Figure 8: Schematic representation of spatial metrics for double-match analysis. (a) Court Coverage
Efficacy Index (CCEI) illustrating the strategic intercept zone for balanced defensive coverage. (b)
Threat Load Asymmetry Index (TLAI) with proportionate coverage. (c) Unbalanced TLAI where a
minor shift by D1 significantly displaces the defensive boundary.

3        Team Coordination-based Evaluation Metrics
While existing badminton analytics [22, 29, 18] have extensively explored trajectory error, shot type
classification, and hitter prediction, these metrics remain individual-centric and fail to account for
the non-hitting partner’s tactical role. This paper identifies this limitation and introduces two novel
metrics designed to quantify the effectiveness of teammate synchronization with respect to offensive
and defensive scenarios: Court Coverage Efficacy Index (CCEI) and the Threat Load Asymmetry
Index (TLAI). These metrics shift the evaluation from individual-centric actions to the collaborative
dynamics essential for doubles performance.

3.1          Court Coverage Efficacy Index (CCEI)
An effective attack relies not only on the hitter’s aggressive strokes but also on the non-hitting partner’s
proactive spatial awareness, which is recognized as reciprocal compensation [21]. Specifically, the
partner must dynamically occupy the central defensive zone to mitigate spatial vulnerabilities created
during the attack. Such center-focused coordinated positioning is crucial for maximizing the team’s


                                                                          6

control area and minimizing opponents’ scoring opportunities [3]. As shown in Figure 8a, the
strategic intercept zone is vital for controlling opponent returns. An out-of-position partner (Failure)
may struggle to cover a distant return, leaving the other side of the court vulnerable. Conversely, a
partner anchored within the zone (Success) maintains a balanced coverage. From the central pivot
point, they can reach potential returns efficiently.
Consequently, to evaluate the non-hitting partner’s proactive spatial readiness, we design CCEI,
quantifying whether the team successfully covers a mid-court optimal pivot point C as follows:
                                                                   
                                   1, if min d(PA , C), d(PB , C) ≤ R
                       CCEI =
                                   0, otherwise
where PA , PB denote the teammates and d(·, C) represents the Euclidean distance from either player
to the pivot point. C is spatially defined at coordinates (30.5, 34.5), where is the central hub near
the front service line (the T-junction). Geometrically, positioning at C minimizes the maximum
interception distance to potential counter-attack trajectories, such as net returns, blocks, and cross-
court drives. The reciprocal compensation is deemed successful (CCEI = 1) if at least one player is
positioned within a radial threshold R.

3.2   Threat Load Asymmetry Index (TLAI)
For the pair on the receiving end, the critical challenge is how teammates effectively balance and
partition the court to prioritize defense against lethal threats. Since the reaction window narrows
significantly near the opponent’s hitting point, we refine the Voronoi-based responsibility zones [7]
by incorporating exponential velocity decay [1]. This produces a kinematically-weighted area that
emphasizes urgent frontcourt burdens while discounting low-risk backcourt regions where increased
flight time allows for easier recovery. Specifically, the court is first discretized into grids, where
each grid g assigned to the nearest defender to form their respective responsibility zones, V1 and
V2 . To prioritize the lethal zones where reaction time is minimal, we weight each grid based on the
shuttlecock’s exponential velocity decay [1]:
                                            d(S,g)           X
                                W (g) = 2− 3.35 , T Li =          W (g)
                                                              g∈Vi

where W (g) represents the dynamic threat at grid g relative to the attack origin S and T Li is
the cumulative threat load for defender i. In an ideal defensive formation, this burden should be
distributed equitably between the two partners to avoid defensive collapse under high-pressure attacks.
We thereby propose a novel metric, TLAI, to evaluate the imbalance of this burden as follows:
                                                   |T L1 − T L2 |
                                        T LAI =
                                                    T L1 + T L2
The index ranges from 0 to 1. A higher value indicates a significant difference in the threat-sharing,
leading to an asymmetric loading where one defender is disproportionately pressured, as shown
in Figure 8b. In contrast, Figure 8c demonstrates a more synchronized coordination example that
effectively balances the defensive burden, resulting in a lower TLAI value. Consequently, TLAI serves
as a quantitative metric for assessing the balance and coordination effectiveness at the receiving end.
Please refer to Appendix B.6 for more details.

3.3   Effectiveness Assessment of CCEI and TLAI
To establish a causal link between spatial configuration and tactical outcomes, we apply a strict
temporal boundary. A spatial configuration at stroke N is classified as a “failure” if it directly results
in a point loss or a forced error within the two subsequent strokes (i.e., N + 1 or N + 2). This
microscopic temporal bounding isolates the immediate consequences of spatial imbalances from
the noise of extended rallies. Both coordination metrics (CCEI and TLAI) are evaluated under this
unified protocol to determine their impact on short-term rally survival.
Court Coverage Efficacy Index. To evaluate preventive coordination under offensive formation,
we track the hitter team’s exact tactical state at stroke N + 2. Depending on rally continuity and
the subsequent formation, the outcome is categorized into three mutually exclusive states: retaining
the offensive formation (Keep Attack), being forced into a defensive formation (To Defense), or
conceding the point (Point Lost). Figure 9 illustrates the impact of mid-court coverage under strict


                                                    7

                                                                               . H H S  $ W W D F N          7 R  ' H I H Q V H                    3 R L Q W  / R V W                                                                                     . H H S  $ W W D F N          7 R  ' H I H Q V H                    3 R L Q W  / R V W
                                                                         7 R W D O  1                                            7 R W D O  1                                                                                               7 R W D O  1                                            7 R W D O  1                                                                                               
                                                                           1      
                                              1      
                                                                                             1      
                                              1      
                                                                                                                $ Y J        

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    




                                                                                                                                                                                                                                                                                                                                                             , P P H G L D W H  ' H I H Q V H  ) D L O X U H  5 D W H    

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 Q      

                                                                                                                                         1       
                                                                                                                                                         1       
                                                                                         
                                                                             1       
                                                                                                                                                           1       

 7 U D Q V L W L R Q  3 U R E D E L O L W \    





                                                                                                                                                                               7 U D Q V L W L R Q  3 U R E D E L O L W \    

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                Q      

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           Q      
      
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                Q       
               Q      

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                           1       
                                                                                                                                                           1       
                                                                                            Q       
                                  Q       

                                                                             1       
                                                                                                                                                           1       
                                                                                                                                                       
                                                                                                                                                                                                                                                                                                                                                                                                                                                         Q       

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
                                                                                                                                                                                                                                                                                                                                                                                                                                                                        Q       

                                                                                                                                                                                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                        
                                                                 1 R  & R Y H U D J H  & & ( ,      
                    : L W K  & R Y H U D J H  & & ( ,      
                                                                    1 R  & R Y H U D J H  & & ( ,      
                    : L W K  & R Y H U D J H  & & ( ,      





                                                                                                                                                                                                                                                                                                                                                                                                                                              

                                                                                                                                                                                                                                                                                                                                                                                                                                                             

                                                                                                                                                                                                                                                                                                                                                                                                                                                                              

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                                                                                                                                                         

                                                                                                                                                                                                                                                                                                                                                                                                                                                        

                                                                                                                                                                                                                                                                                                                                                                                                                                                                         

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                                                                                                                                                                                                                           7 / $ ,          % D O D Q F H          , P E D O D Q F H 




Figure 9: CCEI transition proba- Figure 10: CCEI transition prob- Figure 11: TLAI vs defensive
bilities at R = 9 (0.9 m).       abilities at R = 15(1.5 m).      failure rate.


conditions (R = 0.9 m). While successful coverage (CCEI = 1) yields a 66.8% attack continuation
rate, failed coverage (CCEI = 0) not only reduces this rate to 53.9% but also forces a transition to
defense in 42.5% of cases (up from 30.6%).
Furthermore, the radius R acts as a sensitivity threshold. As illustrated in Figure 10, a larger radius
(e.g., R = 1.5 m) establishes a looser positional constraint. Failing to achieve compensation under
lenient conditions indicates a larger degree of positional deviation, leading to a more pronounced
tactical disadvantage: the attack continuation rate drops to 34.4%, while the transition to defense rises
to 60.9%. This comparison demonstrates that a strict R evaluates general coordination proficiency,
whereas a looser R isolates critical positional breakdowns.
Threat Load Asymmetry Index. To evaluate spatial coordination under defensive formation, we
analyze the relationship between the TLAI and the immediate defense failure rate against high-threat
attacks (i.e., smashes and drops). A quadratic logistic regression model revealed a significant non-
linear relationship (quadratic term: coef = 0.0322, p = 0.008; linear term: p = 0.866), indicating
that the risk of point loss accelerates as spatial imbalance worsens.
As illustrated in Figure 11, a critical threshold emerges at TLAI ≈ 0.2 (a 6:4 spatial load distribution).
Below this threshold, the failure rate remains stable between 10.5% and 12.9%. However, once the
imbalance exceeds 0.2, the failure rate escalates sharply, peaking at 22.5% in extreme scenarios
(TLAI= 0.4). These findings demonstrate that while elite defenders can tolerate minor spatial
inequalities, exceeding this threshold severely compresses the disadvantaged player’s reaction time,
sharply increasing the probability of conceding a direct kill or forced error.

4                                                               New Research Directions with DShuttleNet
The proposed DShuttleNet supports several downstream tasks that capture the unique tactical dynam-
ics of professional badminton doubles. Unlike singles, doubles relies heavily on rapid rotation and
spatial coordination between partners. By leveraging our novel geometric features (TRA, VSA) and
evaluation metrics (CCEI, TLAI), we identify four primary research directions enabled by this data:
Coordination-aware Behavior Prediction. While trajectory and shot-type prediction have been
explored in previous studies [22, 23], these models often suffer from tactical unawareness by failing
to account for teammate interactions. Our empirical analysis in Table 4 reveals that ignoring the
TRA leads to oversmoothed trajectory predictions, which fail to capture the rapid rotations and
sharp directional shifts inherent in professional doubles. This lack of coordination-awareness results
in a significant Formation MSE of 10–15 degrees. Similarly, without incorporating the VSA,
shot-type prediction accuracy achieves only at 46-50%, as the model cannot distinguish between
aggressive downward attacks and defensive lifts. These results suggest that current benchmarks are
representationally inadequate, highlighting the necessity of integrating geometric features to achieve
high-fidelity tactical modeling. Please refer to Appendix E for experimental setup details.
Action-Value Estimation (AVE). Moving beyond individual performance, this task focuses on the
systemic impact of each stroke on team coordination. Although AVE is widely utilized for player
assessment [33, 19, 28], existing frameworks fail to account for the interpersonal dynamics inherent in
multi-player settings. By utilizing the TRA, AVE can determine whether a specific stroke successfully
facilitates an offensive transition (front-back formation) or forces the team into a vulnerable defensive
state. Crucially, from the perspective of the non-hitting partner, the inclusion of CCEI facilitates an


                                                                                                                                                                                                                                                                                           8

             Table 4: Experimental results on trajectory and shot type prediction.
                    Trajectory     Angle               Shot Type Prediction
          Model
                       FDE         MSE        F1-score Accuracy Cross Entropy
          MoCVAE           0.9716       15.0876      0.2584       0.4657           1.9732
          TSCVAE           0.5240       10.2222      0.2951       0.5041           1.9357


evaluation of off-ball contributions, a dimension frequently overlooked in existing sports analytics.
This enables a synergy-centric valuation framework, where a shot’s merit is adjudicated not only by
its immediate outcome but by its capacity to optimize the partner’s subsequent spatial options and the
team’s overall win probability.
Defensive Coverage and Failure Analysis. A hallmark of elite doubles is the contribution of the
non-hitting partners, as their positioning directly determines the team’s defensive resilience. This task
incorporates CCEI and TLAI into a learning-based framework designed to quantify the integrity of
defensive structures. By utilizing dynamic heatmaps and threat contour lines to visualize the spatial
distribution of court pressure, it is expected to pinpoint ’miscommunication zones’ where neither
partner effectively covers the incoming threat. This approach shifts the analytical focus toward the
proactive movement of the non-hitting partner, identifying whether they effectively pivot to close
gaps or if an imbalance in defensive load, indicated by high TLAI, leads to a tactical breakdown.
Ultimately, this provides a data-driven methodology for partner-specific performance profiling that
accounts for the essential coordination in doubles.
Match Intensity and Fatigue Modeling. Physical degradation throughout a match exerts a profound
impact on the final outcome, yet its influence on team-level coordination is often difficult to quantify.
Our dataset and proposed metrics enable a systematic framework to analyze how this fatigue leads to
the degradation of team synergy. Researchers can leverage our data to track how exhaustion manifests
as a decline in CCEI or an escalation in the TLAI, both of which correlate significantly with an
increased probability of losing points in later stages of a match. Furthermore, we observe that fatigue
reduces the volatility of the TRA, indicating that players become relatively static and lose the capacity
for rapid offensive-defensive transitions. By identifying these fatigue-induced error patterns, such as
delayed rotations or uneven load distribution, professional coaches can gain data-driven insights to
optimize stamina management and maintain tactical discipline during late-match scenarios.

5     Related Work
5.1   Feature Representation for Interaction Modeling
Traditional sports analysis research has focused on the actions of individual players. However, Wu et
al. [32] have proven that modeling the interactions between players is crucial for understanding high-
level strategies. In terms of spatial representation, early research relied on absolute trajectories. Hauri
et al. [10] utilized Long Short-Term Memory (LSTM) to process continuous coordinate sequences in
basketball. To incorporate tactical semantics, Xia et al. [35] adopted a discrete approach by dividing
the court into zones to describe the positioning of the players and annotating specific event attributes
(e.g, blocker ball touches) in volleyball. Furthermore, to capture complex environmental cues, Huang
et al. [12] introduced Spatial-Temporal Context to assist in online action detection. Addressing
the complex relationships between players, graph-based modeling approaches [34] treat players as
nodes to capture dynamic dependencies on the court. However, existing representations seldom
clearly encode the relationship between players, which hinders the modeling of cooperation and role
distribution on the court. This gap makes it difficult to understand high-level tactical coordination.

5.2   Prediction in Racket Sports
Research in racket sports has evolved to address game-specific characteristics. In table tennis,
where high velocity and complex spin challenge vision systems, Wang et al. [26] integrated 3D
coordinates with a physics-driven module for accurate trajectory prediction. In tennis, early Hawk-
Eye trajectory models [31] have advanced to 3D reconstruction from monocular videos [6] and
tactical quantification [17]. For single badminton, previous work has focused on predicting player
movement [15, 27] and shuttlecock landing points [15, 27], and has even extended to addressing the


                                                    9

explainability of AI predictions [30]. Recent work has also introduced dense shot captioning for
understanding full-match badminton video [5], while our focus is on teammate spatial coordination.
In recent badminton doubles research, existing approaches have focused on predicting trajectories
based on 2D coordinates [23, 22], with some studies further adding body features for positioning
advice [4]. However, existing doubles models remain largely individual-centric and lack explicit
indicators for measuring teammate cooperation, making it difficult to capture the spatial relationships
and collaborative interactions between players.

6   Conclusion and Limitation
We present DShuttleNet, the first expert-annotated dataset for causal evaluation in badminton doubles.
By defining geometry-driven features (TRA, VSA) and novel coordination metrics (CCEI, TLAI),
we shift the focus from individual trajectories to interpersonal synergy. Our analysis justifies these
coordination-centric representations as essential for preventing model underfitting and capturing elite
tactical dynamics. Despite the high quality of the data set produced by our annotation approach, it
also has a few limitations. First, manual labeling is still necessary to guaranty annotation quality, and
the loss reason also requires human judgment. Second, all videos are from BWF Super Series matches
featuring elite players, so the captured tactical patterns may not fully generalize to recreational or
amateur players.




                                                   10

References
 [1] E. Collet. Shuttlecock velocity decay after smash and slice shots in badminton. Physica Scripta,
     101(12):125007, mar 2026. doi: 10.1088/1402-4896/ae5361. URL https://doi.org/10.
     1088/1402-4896/ae5361.

 [2] A. Deliege, A. Cioppa, S. Giancola, M. J. Seikavandi, J. V. Dueholm, K. Nasrollahi, B. Ghanem,
     T. B. Moeslund, and M. Van Droogenbroeck. Soccernet-v2: A dataset and benchmarks for
     holistic understanding of broadcast soccer videos. In Proceedings of the IEEE/CVF conference
     on computer vision and pattern recognition, pages 4508–4519, 2021.

 [3] N. Ding, K. Takeda, W. Jin, Y. Bei, and K. Fujii. Estimation of control area in badminton doubles
     with pose information from top and back view drone videos. Multimedia Tools and Applications,
     83(8):24777–24793, Aug. 2023. ISSN 1573-7721. doi: 10.1007/s11042-023-16362-1. URL
     http://dx.doi.org/10.1007/s11042-023-16362-1.

 [4] N. Ding, K. Takeda, W. Jin, Y. Bei, and K. Fujii. Estimation of control area in badminton
     doubles with pose information from top and back view drone videos. Multimedia Tools and
     Applications, 83(8):24777–24793, 2024.

 [5] N. Ding, K. Fujii, and T. Tamaki. Bfmd: A full-match badminton dense dataset for dense shot
     captioning, 2026. URL https://arxiv.org/abs/2603.25533.

 [6] M. H. Ertner, S. S. Konglevoll, M. Ibh, and S. Graßhof. Synthnet: Leveraging synthetic data for
     3d trajectory estimation from monocular video. In Proceedings of the 7th ACM International
     Workshop on Multimedia Content Analysis in Sports, pages 51–58, 2024.

 [7] S. Fonseca, J. Milho, B. Travassos, and D. Araújo. Spatial dynamics of team sports exposed by
     voronoi diagrams. Human Movement Science, 31(6):1652–1659, 2012. ISSN 0167-9457. doi:
     https://doi.org/10.1016/j.humov.2012.04.006. URL https://www.sciencedirect.com/
     science/article/pii/S0167945712000668.

 [8] A. Gabor. Club football match data 2000–2025. https://github.com/xgabora/
     Club-Football-Match-Data-2000-2025, 2025. Accessed: 2025.

 [9] S. Gourgari, G. Goudelis, K. Karpouzis, and S. Kollias. Thetis: Three dimensional tennis shots
     a human action dataset. In Proceedings of the IEEE conference on computer vision and pattern
     recognition workshops, pages 676–681, 2013.

[10] S. Hauri, N. Djuric, V. Radosavljevic, and S. Vucetic. Multi-modal trajectory prediction of nba
     players. In 2021 IEEE Winter Conference on Applications of Computer Vision (WACV), pages
     1639–1648, 2021. doi: 10.1109/WACV48630.2021.00168.

[11] M. Houshmand Sarkhoosh, S. Gautam, C. Midoglu, S. S. Sabet, T. Kupka, and P. Halvorsen.
     HockeyAI: A Multi-Class Ice Hockey Dataset for Object Detection. In Proceedings of the 16th
     ACM Multimedia Systems Conference, New York, NY, USA, 2025. Association for Computing
     Machinery. ISBN 9798400714672. doi: 10.1145/3712676.3718335. URL https://doi.org/
     10.1145/3712676.3718335.

[12] J. Huang, N. Li, T. Li, S. Liu, and G. Li. Spatial–temporal context-aware online action detection
     and prediction. IEEE Transactions on Circuits and Systems for Video Technology, 30(8):
     2650–2662, 2020. doi: 10.1109/TCSVT.2019.2923712.

[13] Y.-H. Huang, Y.-C. Huang, H. S. Lee, T.-U. İk, and C.-C. Wang. S 2-labeling: Shot-by-shot
     microscopic badminton singles tactical dataset. In 2022 23rd Asia-Pacific Network Operations
     and Management Symposium (APNOMS), pages 1–6. IEEE, 2022.

[14] Y.-H. Huang, Y.-C. Huang, H. S. Lee, T.-U. İk, and C.-C. Wang. S2-labeling: Shot-by-shot
     microscopic badminton singles tactical dataset. In 2022 23rd Asia-Pacific Network Operations
     and Management Symposium (APNOMS), pages 1–6, 2022. doi: 10.23919/APNOMS56106.
     2022.9919982.


                                                 11

[15] G.-Y. Jhang, J.-C. Lien, H.-C. Lai, and J.-L. Huang. Spait: A novel movement forecasting
     model with shot-based position-adaptive inference transformer in badminton. Journal of Big
     Data, 13(73), 2026. doi: 10.1186/s40537-026-01407-7. URL https://doi.org/10.1186/
     s40537-026-01407-7.
[16] G. Y. Jhang, J.-C. Lien, H.-C. Yu, H.-C. Lai, and J.-L. Huang. Trident: Cross-domain trajectory
     spatio-temporal representation via distance-preserving triplet learning. In Proceedings of the
     International Conference on Learning Representations, 2026. URL https://openreview.
     net/forum?id=gOk3o4lMRD.
[17] M. Li, Y. Li, S. Wang, B. Li, Y. Zhang, and B. Tan. Tennis match trend prediction model based
     on bi-lstm model. In 2025 International Conference on Electrical Drives, Power Electronics &
     Engineering (EDPEE), pages 489–495. IEEE, 2025.
[18] Y.-H. Lien, C.-T. Lian, and Y.-S. Wang. Shuttleflow: learning the distribution of subsequent
     badminton shots using normalizing flows. Machine Learning, 114(2):39, 2025.
[19] G. Liu, Y. Luo, O. Schulte, and P. Poupart. Uncertainty-aware reinforcement learn-
     ing for risk-sensitive player evaluation in sports game. In S. Koyejo, S. Mohamed,
     A. Agarwal, D. Belgrave, K. Cho, and A. Oh, editors, Advances in Neural Infor-
     mation Processing Systems 35: Annual Conference on Neural Information Process-
     ing Systems 2022, NeurIPS 2022, New Orleans, LA, USA, November 28 - Decem-
     ber 9, 2022, 2022. URL http://papers.nips.cc/paper_files/paper/2022/hash/
     7f6e51d8298aa01b084b700ab91aff94-Abstract-Conference.html.
[20] R. Marcelino, J. Sampaio, G. Amichay, B. Gonçalves, I. D. Couzin, and M. Nagy. Collective
     movement analysis reveals coordination tactics of team players in football matches. Chaos,
     Solitons & Fractals, 138:109831, 2020.
[21] R. Santos and P. Passos. A multi-level interdependent hierarchy of interpersonal synergies in
     team sports: Theoretical considerations. Frontiers in Psychology, Volume 12 - 2021, 2021.
     ISSN 1664-1078. doi: 10.3389/fpsyg.2021.746372. URL https://www.frontiersin.org/
     journals/psychology/articles/10.3389/fpsyg.2021.746372.
[22] P.-C. Sung, H.-C. Lai, G.-Y. Jhang, T.-U. İk, C.-C. Wang, and J.-L. Huang. Mocvae: movement
     prediction by a conditional variational autoencoder for doubles badminton. In 2024 IEEE
     International Conference on Big Data and Smart Computing (BigComp), pages 40–47. IEEE,
     2024.
[23] P.-C. Sung, H.-C. Lai, Y.-C. Chang, J.-C. Huang, and J.-L. Huang. Player movement predictions
     using team and opponent dynamics for doubles badminton. In Pacific-Asia Conference on
     Knowledge Discovery and Data Mining, pages 132–144. Springer, 2025.
[24] G. Van Zandycke, V. Somers, M. Istasse, C. D. Don, and D. Zambrano. Deepsportradar-v1:
     Computer vision dataset for sports understanding with high quality annotations. In Proceedings
     of the 5th International ACM Workshop on Multimedia Content Analysis in Sports, pages 1–8,
     2022.
[25] R. Voeikov, N. Falaleev, and R. Baikulov. Ttnet: Real-time temporal and spatial video analysis
     of table tennis. In Proceedings of the IEEE/CVF conference on computer vision and pattern
     recognition workshops, pages 884–885, 2020.
[26] J. Wang, Z. Jin, X. Xiong, X. Hu, and X. Hu. A novel ndlv-xlstm model for trajectory prediction
     in table tennis. In Proceedings of the 2nd International Conference on Intelligent Computing
     and Data Analysis, pages 907–911, 2025.
[27] K.-D. Wang, W.-Y. Wang, P.-C. Hsieh, and W.-C. Peng. Offline imitation of badminton player
     behavior via experiential contexts and brownian motion. In Joint European Conference on
     Machine Learning and Knowledge Discovery in Databases, pages 348–364. Springer, 2024.
[28] W. Wang, T. Chan, W. Peng, H. Yang, C. Wang, and Y. Fan. How is the stroke? inferring shot
     influence in badminton matches via long short-term dependencies. ACM Trans. Intell. Syst.
     Technol., 14(1):7:1–7:22, 2023. doi: 10.1145/3551391. URL https://doi.org/10.1145/
     3551391.


                                                12

[29] W.-Y. Wang, Y.-C. Huang, T.-U. Ik, and W.-C. Peng. Shuttleset: A human-annotated stroke-
     level singles dataset for badminton tactical analysis. In Proceedings of the 29th ACM SIGKDD
     Conference on Knowledge Discovery and Data Mining, pages 5126–5136, 2023.
[30] W.-Y. Wang, W.-C. Peng, and W. Wang. Shuttleshap: A turn-based feature attribution approach
     for analyzing forecasting models in badminton. In Pacific-Asia Conference on Knowledge
     Discovery and Data Mining, pages 444–456. Springer, 2025.
[31] X. Wei, P. Lucey, S. Morgan, and S. Sridharan. Predicting shot locations in tennis using
     spatiotemporal data. In 2013 International Conference on Digital Image Computing: Techniques
     and Applications (DICTA), pages 1–8. IEEE, 2013.
[32] T. Wu, R. He, G. Wu, and L. Wang. Sportshhi: A dataset for human-human interaction detection
     in sports videos. In 2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition
     (CVPR), pages 18537–18546, 2024. doi: 10.1109/CVPR52733.2024.01754.
[33] A. Xarles, S. Escalera, T. B. Moeslund, and A. Clapés.   Action valuation in
     sports: A survey.     In IEEE/CVF Conference on Computer Vision and Pattern
     Recognition Workshops, CVPR Workshops 2025, Nashville, TN, USA, June 11-
     15, 2025, pages 6132–6142. Computer Vision Foundation / IEEE, 2025.     URL
     https://openaccess.thecvf.com/content/CVPR2025W/CVSPORTS/html/Xarles_
     Action_Valuation_in_Sports_A_Survey_CVPRW_2025_paper.html.
[34] P. Xenopoulos and C. Silva. Graph neural networks to predict sports outcomes. In 2021 IEEE
     International Conference on Big Data (Big Data), pages 1757–1763, 2021. doi: 10.1109/
     BigData52589.2021.9671833.
[35] H. Xia, R. Tracy, Y. Zhao, E. Fraisse, Y.-F. Wang, and L. Petzold. VREN: Volleyball Rally
     Dataset with Expression Notation Language . In 2022 IEEE International Conference on
     Knowledge Graph (ICKG), pages 337–346, Los Alamitos, CA, USA, Dec. 2022. IEEE Computer
     Society. doi: 10.1109/ICKG55886.2022.00050. URL https://doi.ieeecomputersociety.
     org/10.1109/ICKG55886.2022.00050.




                                               13

Appendix

A     Dataset Details

                                              Tournament
                        (e.g., Tournament ID, Event Name, Year, Level, Location)



                                                 Match
                 (e.g., Match ID, Round, Duration, Set Count, Winner Team, Loser Team)



                                                    Set
                                  (e.g., Set ID, Set Score, Set Winner)



                                                   Rally
          (e.g., Rally ID, Current Score, Score team, Serve Player, Loss Reason, Fault Player)



                                                  Stroke
                         (e.g., Stroke ID, Players’ Position, Hitter, Stroke Char-
                         acteristics, Relative Angle, Formation, CCEI , TLAI)

Figure 12: Hierarchical data structure of the proposed badminton dataset. The architecture mirrors
the top-down progression of a real-world tournament. A Tournament contains multiple Matches,
which are divided into Sets. Each set is broken down into individual Rallies. At the microscopic
level, each rally consists of sequential Strokes (individual hits). For each record, this dataset contains
every detailed information ranging from tournament contexts down to stroke-level spatial metrics.


                              Table 5: Shot type details in the dataset.
         Shot type           Men           Women               Mixed                 Total
         Drop            534 (3.48%)   2632 (8.29%)  232 (3.29%)                  3398 (6.28%)
         Push           1550 (10.10%) 1929 (6.08%)   626 (8.87%)                  4105 (7.58%)
         Smash          2297 (14.97%) 6165 (19.43%) 901 (12.76%)                 9363 (17.29%)
         Drive          2950 (19.23%) 3803 (11.98%) 1141 (16.16%)                7894 (14.58%)
         Lift           2171 (14.15%) 7984 (25.16%) 919 (13.02%)                11074 (20.45%)
         Net shot       3836 (25.00%) 5111 (16.10%) 2319 (32.85%)               11266 (20.81%)
         Clear           163 (1.06%)   2257 (7.11%)  122 (1.73%)                  2542 (4.70%)
         Long serve      237 (1.54%)    222 (0.70%)  136 (1.93%)                   595 (1.10%)
         Short serve    1601 (10.43%) 1620 (5.10%)   662 (9.38%)                  3883 (7.17%)
         Total              15344              31737               7060              54141



B     Additional Analysis

B.1   Spatial Distributions across Diverse Shot Types
To further investigate the relationship between tactical intent and court coverage, Figure 13 presents
the position distribution heatmaps across the remaining shot types. Observing the spatial patterns,
these shot types can be categorized into groups with similar collaborative formations. For instance,
the distributions for "Drop" and "Clear" exhibit a offensive positioning seen in the "Smash". "Drive"


                                                    14

exhibits a similar defensive pattern to the "Lift", while "Push" and "Net Shot" form another distinct
spatial cluster.
Furthermore, to provide a clearer visualization of these team dynamics, the positional data of both
offensive and defensive formations is transformed into an angle-based representation, as illustrated in
Figure 14. This angular highlights the tactical phases: shots such as the "Smash", "Drop", and "Clear"
are executed at high angles, characterizing a offensive formation. In the second category, defensive
shots like the "Lift" and "Drive" are clustered closely around the zero-degree angle, indicating a
defensive formation. Finally, instances where both teams simultaneously occupy high angles represent
transitional phases where formations are actively shifting.

B.2   Model Prediction with Angle




                    Figure 15: Smash prediction with the angle (threshold=0.8).


B.3   Heatmap
To visualize the spatial distribution of high-probability smashes, Figure 16 presents a heatmap
generated by weighting the hitter’s location with the predicted probability. The heatmap reveals two
distinct dark red zones in the left and right sectors of the backcourt, indicating that high-probability
smash opportunities are heavily concentrated in these areas. In contrast to the midcourt, the smash
distribution prefers the backcourt, a finding that is consistent with the angular analysis discussed
previously.




                       Figure 16: Heatmap with the hitter’s smash probability.


B.4   High Probability and Low Probability Position

In addition to the hitter’s location heatmap, a spatial distribution plot analyzing teammate positioning
relative to smash probability is introduced.
To enhance visualization, probabilities exceeding 0.8 are represented by red lines, while probabilities
below 0.005 are depicted by blue lines.
As illustrated in Figure 17a and 17b , a distinct pattern emerges: the blue lines correspond to a
side-by-side formation, whereas the red lines represent an offensive formation. This observation


                                                  15

(a) Drop position                   (b) Clear position                     (c) Drive position




                (d) Push position                        (e) Net Shot position
    Figure 13: Position distribution heatmaps for the remaining five shot types.




                                           16

      (a) Smash                                 (b) Drop                               (c) Clear




      (d) Drive               (e) Lift                      (f) Push                  (g) Net Shot
                           Figure 14: Angle heatmaps for all shot types.

aligns with previous findings, where the blue zones are concentrated near the mid-court, and the red
zones are predominantly located in the backcourt.




                    (a) High probability for-              (b) Low probability for-
                    mation                                 mation
                         Figure 17: Comparison of teammate formations.




                                                  17

                   Table 6: Categorization and definitions of shot types.
Shot Type     Definition
Drop          Hitting a lofted rear-court shuttle from above the head by altering the angle of
              contact between the racket and the shuttle. This changes the speed and trajectory,
              making the shuttle eventually drop near the net in a skillful stroke.
              Note: When the hitting speed is stronger, the shuttle drops further from the net
              but faster. When the hitting speed is weaker, the drop point is closer to the net
              (tight to the net) but slower.
Push          A skillful technique of hitting a high shuttle located above the net with a fast
              stroke, pushing or killing the shuttle toward the opponent’s court, causing it to
              drop rapidly downward.
              Note: A stroke method that aims to be quick and oppress the opponent.
Smash         Hitting a lofted shuttle from above the head by utilizing the racket’s repulsion
              and bodily coordination (power transferred from the waist, back, and arm to the
              wrist). It is an extremely fast attacking technique hit from top to bottom into the
              opponent’s court with strong and powerful speed.
              Note: The main purpose is to destroy the opponent’s defense and strive to score.
Drive         A technique of hitting a mid-to-rear court shuttle at approximately waist-to-
              shoulder height back and forth with a flat trajectory and a relatively fast rhythm.
              Note: A key hitting technique to suppress the opponent and transition from
              defense to offense with quick returns.
Lift          A technique of hitting a front-court shuttle that is below net height, lifting it high
              and far forward from bottom to top, reaching the opponent’s rear baseline.
              Note: By lifting the shuttle high and far, you can buy yourself more and longer
              time and space to retreat and defend.
Net Shot      A delicate technique of hitting a shuttle that is slightly below net height by
              relaxing the wrist to gently return the opponent’s shot. By slicing the racket face
              across the shuttlecock’s skirt, the shuttle crosses close to the net tape.
              Note: The control of wrist movement and the angle of contact between the racket
              face and the shuttle at the moment of impact can produce a variety of different
              net shots to avoid direct attacks from the opponent.
Clear         A technique of swinging the racket to return a lofted shuttle from your rear court
              over the opponent’s head to the rear baseline.
              Note: It is a skillful application of arm strength, wrist strength, stamina, and the
              correct contact point to buy time and seek attacking
Long Serve    Refers to a serve executed with a forehand or backhand motion, without violating
              the serving height limit (115 cm) and other service faults, hitting the shuttle over
              the receiver to land in the valid receiving area at the opponent’s rear baseline.
              Note: The longer the serve distance and the closer it is to the baseline of the
              valid receiving area, the more it can control the opponent’s attacks and ambushes,
              making it advantageous for defense.
Short Serve   Refers to a serve executed with a forehand or backhand motion, without violating
              the serving height limit (115 cm) and other service faults, hitting the shuttle close
              to the net to drop quickly into the valid receiving area near the receiver’s short
              service line.
              Note: It can control the receiver’s attacks and strive for the initiative on the next
              shot.




                                               18

                                     Figure 18: Matches analysis.



B.5   Compare Ground Truth vs Each Prediction
To visualize the results, the predictions are split by angular intervals. Figure 19 presents a comparison
among the ground truth, the angle-based model, which is PADiff, and MoCVAE, which serves as
the doubles-specific baseline in this study. In the figure, the darkest bars represent the ground truth.
The medium-shaded bars correspond to the prediction of the angle-based model, using a probability
threshold of 0.8. The lightest bars indicate the predictions from MoCVAE, where a shot is classified
as a smash if it yields the highest probability among all shot types. In each interval, the predicted
distribution of the angle-based model aligns with the ground truth. This consistency not only validates
the model’s accuracy but also shows the importance of angular features in predicting the smash shot
type.




                                Figure 19: Ground truth v.s. prediction.




                          Table 7: Comparison of smash or non-smash.
                                     Smash               Non-smash
                       Angle
                               GT PAD MoC GT PAD MoC
                       0-18°       41     33       49     1071    1079     1063
                       18-36°      38     43       62      485     480      461
                       36-54°      88     83      129     284      289     243
                       54-72°     283    274      405     418     427      296
                       72-90°     266    283      359     466     449      373


                                                  19

            Figure 20: Pipeline of stroke-level annotation and tactical feature extraction.


B.6   Spatial Discretization and Aerodynamic Weighting for TLAI
Court Discretization and Voronoi Partitioning: To compute the TLAI, we discretize the defensive
half-court into a 61 × 67 grid, with each cell g representing a 10 cm × 10 cm area. Using the 2D
tracking coordinates, each cell is assigned to the nearest player based on Euclidean distance. This
nearest-neighbor assignment approximates the Voronoi responsibility zones (V1 and V2 ) applied in
the threat load summation.
Physical Interpretation of the Aerodynamic Constant: Regarding the dynamic threat weight
function W (g), the exponential decay models the non-linear aerodynamic deceleration of shuttlecocks
[1]. The constant 3.35 acts as a kinematic half-distance decay factor. Physically, this indicates that
the threat level, associated with residual velocity and reduced defender reaction time, decreases
by half for every 3.35 meters the shuttlecock travels from the attack origin (S). Consequently, this
formulation assigns higher defensive weights to regions closer to the attack origin, reflecting the
uneven spatial pressure experienced by the defending team.

C     Detailed Match Statistics
Please refer to Table 8 and Table 9 for the comprehensive information of each match.

D     Annotation Process
The annotation process adapts the protocols established in ShuttleSet [29], utilizing the shot-by-shot
(S 2 ) labeling tool [14] to extract stroke-level data. The pipeline comprises three main stages, followed
by quality control and tactical feature extraction.

Stage 1: Match Video Preparation We sourced fixed-camera match videos capturing the four
court corners from the public BWF website. To standardize the annotation, all videos were resampled
to 30 fps at a resolution of 1280 × 720 (720p). Match-level metadata was recorded following the
ShuttleSet schema, with additional registration for the identities of the four competing players.

Stage 2: Match Video Preprocessing To streamline the pipeline, full-match videos underwent a
segmentation phase. Annotators recorded the start (serve) and end (dead bird) timestamps alongside
the outcome of each rally. Based on these precise timestamps, the S 2 tool extracted individual
rally clips. Filtering out inactive periods between rallies effectively reduces downstream annotation
complexity.

Stage 3: Shot-by-shot Labeling Domain experts annotated the preprocessed clips chronologically
using a single-pass workflow. The S 2 interface ensures spatial accuracy by allowing annotators to
map positions via direct video clicks, generating real-time markers for visual confirmation. For
each shot, annotators logged the hitter, timestamp, tactical shot type, stroke characteristics (e.g.,
forehand/backhand and hitting height), and the (x, y) coordinates of all four players and the shuttle.
Iteratively treating the current shot’s return time as the start of the next stroke, this continuous cycle
captures the dynamic spatial configurations and tactical interactions within a rally.


                                                   20

                                                           Table 8: Detailed information of each labeled match (Part I).
     Tournament                            Round       Year Set Duration (m) Winner                                       Loser
     GWANGJU YONEX Korea Masters 2022 Finals            2022   2    37      Kim Gi Jung & Kim Sa Rang                        Liu Yu Chen & Ou Xuan Yi
     GWANGJU YONEX Korea Masters 2022 Finals            2022   2    63      Kim So Yeong & Kong Hee Yong                     Baek Ha Na & Lee Yu Lim
     DAIHATSU Indonesia Masters 2022     Finals         2022   2    42      Fajar Alfian & Muhammad Rian Ardianto            Liang Wei Keng & Wang Chang
     DAIHATSU Indonesia Masters 2022     Semi-finals 2022      2    33      Liang Wei Keng & Wang Chang                      Kevin Sanjaya Sukamuljo & Marcus Fernaldi Gideon
     DAIHATSU Indonesia Masters 2022     Finals         2022   2    38      Zheng Si Wei & Huang Ya Qiong                    Thom Gicquel & Delphine Delrue
     Asia Championships 2023             Round-of-32 2023      2    37      Fukushima Yuki & Hirota Sayaka                   Lee Chia Hsin & Teng Chun Hsun
     Asia Championships 2023             Round-of-32 2023      3    51      Goh Soon Huat & Lai Shevon Jemie                 Ye Hong Wei & Lee Chia Hsin
     YONEX All England Open 2023         Semi-finals 2023      2    46      Baek Ha Na & Lee So Hee                          Treesa Jolly & Gayatri Gopichand
     YONEX All England Open 2023         Quarter-finals 2023   3    93      Baek Ha Na & Lee So Hee                          Apriyani Rahayu & Siti Fadia Silva Ramadhanti
     YONEX All England Open 2023         Quarter-finals 2023   3    93      Kim So Yeong & Kong Hee Yong                     Chen Qing Chen & Jia Yi Fan
     YONEX German 2023                   Semi-finals 2023      2     52     Matsuyama Nami & Shida Chiharu                   Pearly Tan & Thinaah Muralitharan
     YONEX German 2023                   Finals         2023   2     72     Baek Ha Na & Lee So Hee                          Matsuyama Nami & Shida Chiharu
     PERODUA Malaysia Masters 2023       Finals         2023   3    101     Baek Ha Na & Lee So Hee                          Pearly Tan & Thinaah Muralitharan
     PERODUA Malaysia Masters 2023       Quarter-finals 2023   3    125     Pearly Tan & Thinaah Muralitharan                Fukushima Yuki & Hirota Sayaka
     PERODUA Malaysia Masters 2023       Semi-finals 2023      2    105     Pearly Tan & Thinaah Muralitharan                Jeong Na Eun & Kim Hye Jeong
     Thailand Open 2023                  Semi-finals 2023      2     43     Kim So Yeong & Kong Hee Yong                     Jongkolphan Kititharakul & Rawinda Prajongjai
     Thailand Open 2023                  Finals         2023   2    38      Kim So Yeong & Kong Hee Yong                     Benyapa Aimsaard & Nuntakarn Aimsaard
     Thailand Open 2023                  Semi-finals 2023      2     34     Benyapa Aimsaard & Nuntakarn Aimsaard            Baek Ha Na & Lee So Hee
     VICTOR China Open 2023              Semi-finals 2023      3     77     Liang Wei Keng & Wang Chang                      Takuro Hoki & Yugo Kobayashi




21
     VICTOR China Open 2023              Quarter-finals 2023   2    48      Liang Wei Keng & Wang Chang                      Liu Yu Chen & Ou Xuan Yi
     VICTOR China Open 2023              Finals         2023   2     26     Liang Wei Keng & Wang Chang                      Aaron Chia & Soh Wooi Yik
     KAPAL API GROUP Indonesia Open 2023 Finals         2023   2    61      Satwiksairaj Rankireddy & Chirag Shetty          Aaron Chia & Soh Wooi Yik
     KAPAL API GROUP Indonesia Open 2023 Semi-finals 2023      3    80      Aaron Chia & Soh Wooi Yik                        Pramudya Kusumawardana & Yeremia Erich Yoche Yacob Rambitan
     KAPAL API GROUP Indonesia Open 2023 Semi-finals 2023      3    52      Satwiksairaj Rankireddy & Chirag Shetty          Kang Min Hyuk & Seo Seung Jae
     KAPAL API GROUP Indonesia Open 2023 Semi-finals 2023      3    89      Fukushima Yuki & Hirota Sayaka                   Matsumoto Mayu & Nagahara Wakana
     KAPAL API GROUP Indonesia Open 2023 Semi-finals 2023      2    60      Baek Ha Na & Lee So Hee                          Jeong Na Eun & Kim Hye Jeong
     KAPAL API GROUP Indonesia Open 2023 Finals         2023   2    64      Baek Ha Na & Lee So Hee                          Fukushima Yuki & Hirota Sayaka
     DAIHATSU Japan Open 2023            Quarter-finals 2023   3    80      Lee Yang & Wang Chi Lin                          Satwiksairaj Rankireddy & Chirag Shetty
     KAPAL API GROUP Indonesia Open 2023 Round-of-32 2023      3    76      Koga Akira & Saito Taichi                        Lee Yang & Wang Chi Lin
     PETRONAS Malaysia Open 2024         Semi-finals 2024      2     58     Liu Sheng Shu & Tan Ning                         Iwanaga Rin & Nakanishi Kie
     YONEX French Open 2024              Semi-finals 2024      2     65     Chen Qing Chen & Jia Yi Fan                      Matsumoto Mayu & Nagahara Wakana
     YONEX French Open 2024              Finals         2024   3    107     Chen Qing Chen & Jia Yi Fan                      Matsuyama Nami & Shida Chiharu
     YONEX French Open 2024              Round-of-32 2024      3    53      Liang Wei Keng & Wang Chang                      Lee Yang & Wang Chi Lin
     YONEX SUNRISE India Open 2024       Semi-finals 2024      3     84     Dechapol Puavaranukroh & Sapsiree Taerattanachai Ye Hong Wei & Lee Chia Hsin
     YONEX Swiss Open 2024               Semi-finals 2024      2     48     Chen Tang Jie & Toh Ee Wei                       Ye Hong Wei & Lee Chia Hsin
     YONEX All England Open 2024         Round-of-32 2024      2    38      Ye Hong Wei & Lee Chia Hsin                      Seo Seung Jae & Chae Yu Jung
     YONEX All England Open 2024         Quarter-finals 2024   2    61      Fajar Alfian & Muhammad Rian Ardianto            Lee Yang & Wang Chi Lin
     VICTOR Denmark Open 2023            Quarter-finals 2023   3    71      Mathias Christiansen & Alexandra Bøje            Ye Hong Wei & Lee Chia Hsin
     YONEX All England Open 2024         Semi-finals 2024      2    47      Aaron Chia & Soh Wooi Yik                        Lee Jhe Huei & Yang Po Hsuan
     YONEX All England Open 2024         Semi-finals 2024      3    95      Baek Ha Na & Lee So Hee                          Kim So Yeong & Kong Hee Yong

                                                       Table 9: Detailed information of each labeled match (Part II).

     Tournament                         Round        Year Set Duration (m) Winner                                        Loser
     Paris Olympic 2024                Group-Stage 2024      2    36      Tang Chun Man & Tse Ying Suet                  Ye Hong Wei & Lee Chia Hsin
     Paris Olympic 2024                Group-Stage 2024      2    33      Lee Yang & Wang Chi Lin                        Hoki Takuro & Kobayashi Yugo
     Paris Olympic 2024                Group-Stage 2024      2    46      Satwiksairaj Rankireddy & Chirag Shetty        Lucas Corvee & Ronan Labar
     Paris Olympic 2024                Group-Stage 2024      2    43      Astrup Kim & Rasmussen Anders Skaarup          Chiu Vinson & Yuan Joshua
     Paris Olympic 2024                Group-Stage 2024      2    47      Liang Wei Keng & Wang Chang                    Aaron Chia & Soh Wooi Yik
     Paris Olympic 2024                Group-Stage 2024      2    39      Satwiksairaj Rankireddy & Chirag Shetty        Fajar Alfian & Muhammad Rian Ardianto
     Paris Olympic 2024                Quarter-finals 2024   2    51      Liang Wei Keng & Wang Chang                    Fajar Alfian & Muhammad Rian Ardianto
     Paris Olympic 2024                Quarter-finals 2024   2    51      Liang Wei Keng & Wang Chang                    Fajar Alfian & Muhammad Rian Ardianto
     Paris Olympic Games               Group-Stage 2024      2    38      Satwiksairaj Rankireddy & Chirag Shetty        Fajar Alfian & Muhammad Rian Ardianto
     Paris Olympic Games               Quarter-finals 2024   2    50      Liang Wei Keng & Wang Chang                    Fajar Alfian & Muhammad Rian Ardianto




22
     DAIHATSU Japan Open 2024          Finals         2024   2    64      Liu Sheng Shu & Tan Ning                       Baek Ha Na & Lee So Hee
     DAIHATSU Japan Open 2024          Semi-finals 2024      2    59      Baek Ha Na & Lee So Hee                        Iwanaga Rin & Nakanishi Kie
     BWF World Tour Finals 2024        Semi-finals 2024      2    68      Matsuyama Nami & Shida Chiharu                 Jia Yi Fan & Chen Qing Chen
     BWF World Tour Finals 2024        Semi-finals 2024      2    39      Zheng Si Wei & Huang Ya Qiong                  Jiang Zhen Bang & Wei Ya Xin
     YONEX All England Open 2025       Semi-finals 2025      2    46      Matsuyama Nami & Shida Chiharu                 Liu Sheng Shu & Tan Ning
     YONEX All England Open 2025       Finals         2025   2    42      Kim Won Ho & Seo Seung Jae                     Leo Rolly Carnando & Bagas Maulana
     PETRONAS Malaysia Open 2025       Semi-finals 2025      2    61      Fukushima Yuki & Matsumoto Mayu                Li Yi Jing & Luo Xu Min
     KFF Singapore Badminton Open 2025 Semi-finals 2025      2    42      Kim Won Ho & Seo Seung Jae                     Astrup Kim & Rasmussen Anders Skaarup
     KFF Singapore Badminton Open 2025 Finals         2025   2    34      Dechapol Puavaranukroh & Supissara Paewsampran Tang Chun Man & Tse Ying Suet
     VICTOR China Open 2025            Finals         2025   2    35      Fajar Alfian & Muhammad Shohibul Fikri         Aaron Chia & Soh Wooi Yik
     VICTOR China Open 2025            Semi-finals 2025      2    37      Fajar Alfian & Muhammad Shohibul Fikri         Liang Wei Keng & Wang Chang
     KAPAL API Indonesia Open 2025     Finals         2025   2    48      Thom Gicquel & Delphine Delrue                 Dechapol Puavaranukroh & Supissara Paewsampran

Quality Control To ensure dataset reliability, domain experts randomly sampled and reviewed
annotated rallies to verify the accuracy of spatial trajectories, scoring logic, and stroke-level records.

E    Experimental Setup for Baseline Models
Player Behavior Prediction task is formulated to forecast three primary outputs: future trajectory,
angular configuration, and shot type probabilities. The prediction task is defined as forecasting future
tactical behaviors based on historical context. Specifically, given a sequence of the preceding n − 1
shots, the objective is to predict the n-th shot attributes: trajectory, angle, and shot type probabilities.
The model performance is evaluated using task-specific metrics. For trajectory prediction, Final
Displacement Error (FDE) measures the Euclidean distance between the predicted player position
and the ground truth at the final timestep. Angular prediction is quantified via Mean Squared Error
(MSE) to assess orientation deviation. Finally, shot type probability prediction is assessed using
Accuracy and F1-score.
For alignment with the task definition, the raw dataset of 54,141 stroke-level records is transformed
into 17,440 rally samples using a sliding window approach, with a training-to-testing ratio of 4:1. To
establish baseline performance for DShuttleNet, two representative models are evaluated: MoCVAE
[22], and TSCVAE [23].
All experiments were conducted on a machine equipped with an AMD64 Family 25 Model 97
Stepping 2 Authentic AMD 6-Core CPU, an NVIDIA RTX 3060 12GB GPU, and 32GB of RAM.
Given that current baseline models do not explicitly incorporate team dynamics, it is essential to
demonstrate the tactical significance of collaborative relationships in doubles badminton. To provide
empirical evidence, the spatial distributions of player positions corresponding to distinct tactical
intents are analyzed. Specifically, the "Smash" represents an offensive formation, and the "Lift"
representing a defensive formation.
As illustrated in Figure 3b, the heatmaps visualize the court coverage of the hitter (indicated in red)
and the opposing team (indicated in blue), with color intensity reflecting the frequency of occurrences
at specific locations. These visualizations clearly demonstrate that team positioning patterns are
highly correlated with the executed shot types, revealing distinct offensive and defensive collaborative
formations. This observation reinforces the necessity of integrating multi-player spatial dynamics to
better capture tactical intent. Further detailed visualizations and comprehensive analyses are provided
in the Appendix B.1.

F    Societal Implications of DShuttleNet
DShuttleNet introduces the first stroke-level doubles dataset with synchronized four-player coordi-
nates and expert-annotated loss reasons , enabling research directions that were previously infeasible,
such as formation-aware behavior prediction, off-ball contribution quantification, and data-driven
fatigue analysis. These capabilities have the potential to benefit multiple stakeholders: professional
coaches and analysts can leverage CCEI and TLAI to systematically identify defensive vulnerabilities
and optimize stamina management strategies; and athletes may benefit indirectly through more objec-
tive, data-driven performance feedback that complements traditional coaching intuition. However,
responsible use of the dataset requires awareness of two key contextual limitations.

Scope of Diagnostic Metrics. The coordination metrics, CCEI and TLAI, and the expert-annotated
loss reasons are designed as diagnostic instruments for causal tactical evaluation . These metrics
quantify spatial configurations and defensive burden distribution , but cannot capture unobservable
factors such as psychological pressure, deliberate tactical sacrifices, or real-time decision uncertainty
inherent in competitive matches. Practitioners are therefore cautioned against applying these metrics
as absolute scoring rubrics in automated refereeing systems, player performance penalization, or
contract evaluation contexts. We recommend that any deployment of these metrics beyond research
settings be accompanied by domain expert oversight and contextual interpretation.

Applicability to Non-Elite Populations. DShuttleNet is curated entirely from elite BWF World
Tour tournaments, meaning the tactical dynamics encoded in the dataset reflect peak professional


                                                    23

athletic capabilities. Without further validation on non-elite populations, directly applying these
elite-derived models to amateur, youth, or collegiate-level players may not yield reliable tactical
conclusions, as the underlying physical and tactical assumptions may not transfer across different
competition levels. Empirical validation on non-elite populations is recommended before drawing
cross-level tactical conclusions.




                                                24
