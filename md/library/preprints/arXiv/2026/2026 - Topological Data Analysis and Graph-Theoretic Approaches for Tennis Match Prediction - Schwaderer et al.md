<!-- source: library/preprints/arXiv/2026/2026 - Topological Data Analysis and Graph-Theoretic Approaches for Tennis Match Prediction - Schwaderer et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.23509 -->
<!-- authors: Jake Schwaderer, Alexander Bastien, Omid Khormali, Alejandro Navarrete, Mia Pesavento, Angelika Elderbrook -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Topological Data Analysis and Graph-Theoretic Approaches for Tennis Match Prediction

                                                  Topological Data Analysis and Graph-Theoretic
                                                     Approaches for Tennis Match Prediction
                                          Jake Schwaderer, Alexander Bastien, Omid Khormali ∗, Alejandro Navarrete,
                                                             Mia Pesavento, Angelika Elderbrook
                                                                               Department of Mathematics
                                                                                 University of Evansville
                                                                              Evansville, Indiana 47722, USA.
                                                      js1104@evansville.edu, ab995@evansville.edu, ok16@evansville.edu,
                                                       an226@evansville.edu, mp367@evansville.edu, ae205@evansville.edu
arXiv:2607.23509v1 [cs.LG] 26 Jul 2026




                                                                                           Abstract
                                                     We present two approaches for predicting tennis match outcomes using topologi-
                                                 cal data analysis and graph theory on ATP singles matches from 2000–2025. The first
                                                 method applies lower-star filtration to player competitive networks, extracting topolog-
                                                 ical features through persistent homology using four summary methods (VAB, HNAV,
                                                 HWNAV, OW-HNPV) combined with Modified Band Depth analysis. Algorithmic op-
                                                 timizations including ego graph approximations and triangle elimination enable anal-
                                                 ysis of about 66k matches. Our Random Forest model achieves 66.2% accuracy (AUC
                                                 = 0.719) using topological, graph-theoretic, and ranking features. Feature importance
                                                 analysis reveals that rankings contribute 36.3%, centralities 25.5%, and TDA features
                                                 24.0%, with topological features providing complementary signal. When rankings are
                                                 unavailable, the topology-only model maintains 63.56% accuracy, demonstrating that
                                                 network-derived features alone capture meaningful competitive structure. The second
                                                 method uses a modified Katz similarity index with temporal edge weighting, achieving
                                                 62.48% accuracy on held-out test data. This work represents the first application of
                                                 lower-star filtration to tennis prediction, provides systematic comparison of four topo-
                                                 logical summary methods in sports analytics, and demonstrates that TDA can achieve
                                                 above-chance prediction using network topology alone while providing additional value
                                                 when combined with traditional features.

                                         Keywords: topological data analysis, persistent homology, lower-star filtration, tennis pre-
                                         diction, Katz similarity index, sports analytics.

                                         2020 Mathematics Subject Classification: 55N31, 62H30, 05C82, 68T05.
                                           ∗
                                               Corresponding author: ok16@evansville.edu


                                                                                              1

1     Introduction
Sport data analysis is crucial for teams and competitive organizations because it provides
valuable insight to enhance player and team performance. By examining large sets of per-
formance data, teams will be able to identify strengths, weaknesses, and other useful pat-
terns that may not be clear during a game or practice. Using sport data analysis, coaches
can make real time-decisions, strategic planning, and create long-term team building and
improvements. Beyond refining performance, sport data analysis also plays a key role in
marketing and merchandise as it creates a more personalized and engaging experience for
fans to follow along with. By comparing the data between teams and players, fans can pick
a favorite support and route to feel like they are part of the game itself.

Machine learning is now at the forefront of advancing sport data analysis by being able to
handle larger datasets, accurately predict outcomes, and compose better models for coaches
and players to use. These models can now process variables such as previous matchup and
player tendencies, long with real time data from the game. All of these added advantages
result in more detailed predictions and reports. As machine learning and AI continues to
evolve and improve, it becomes essential for understand complex patterns that were previ-
ously thought impossible to capture [19].

In this paper, we focus on tennis data analysis by applying topological data analysis, graph
theory, and machine learning methods to predict match outcomes between two players based
on their historical performance and competitive network structure.

1.1    Summary of Study for Previous Tennis Data Analysis
A 2005 study by Newton and Keller [17] explored how probability theory can predict a
player’s chances of winning a game, set, or match. The study assumed that points are
independent and identically distributed, and derived formulas based on a player’s probability
of winning a point on serve. Using data from the 2002 U.S. Open and Wimbledon, the
predicted outcomes showed strong agreement with actual match results. The paper also
proved that under their model, the probability of winning a set or match is independent of
which player serves first.
In 2017 study, Jacob Gollub wrote “Producing Win Probabilities for Professional Tennis
Matches from Any Score” [9] which explored how mathematical models can predict the
chances of player winning a match at any period of play. The study used a hierarchical
Markov model to combined pre-match expectations with real time time factors, such as cur-
rent score and serve performance. This resulted in the system continuously updated the
chance of each player winning. This approach demonstrated how statistical patterns in scor-
ing and serve strength can be used to accurately predict outcomes before a match is finished.

Another study in 2025 by Boyuan Li, Zihui Deng, and Gaurav Gupta, ”Predicting tennis
match outcomes mid-game using machine learning on psychological and physical data”[16]

                                             2

explored how machine learning can predict the outcome of live tennis matches by analyzing
psychological and physical data. The study used real-time factors such as player movements,
body language and other psychological responses to record perforce trends and momentum
shifts. By combining all of these factors, the model was able to predict the outcome of the
live tennis match before it ended, demonstrating how ones physical condition and mental
state and influence a competitive performance.



1.2    Topological Data Analysis and Persistence Diagram Summaries
Topological Data Analysis (TDA) is the analysis of how data is organized beyond simple
pairwise relationships. The method was pioneered in the early 2000s through research by
Herbert Edelsbrunner, David Letscher, and Afra Zomorodian [8] before becoming more pop-
ularized in 2009 through Gunnar Carlsson’s paper “Topology and Data” [3].

Persistent homology, the core tool in TDA, tracks topological features across multiple scales
of data by computing Betti numbers, topological invariants that count connected compo-
nents (β0 ), loops or cycles (β1 ), and voids (β2 ) at each filtration level [7]. These features are
encoded in persistence diagrams, which represent the birth and death times of topological
features as the filtration parameter varies. However, persistence diagrams are not directly
compatible with standard machine learning algorithms, motivating the development of vec-
torized summaries.

Several methods have been proposed to convert persistence diagrams into fixed-dimensional
vectors suitable for statistical analysis. Persistence landscapes [2] represent diagrams as
sequences of piecewise-linear functions, while persistence images [1] create smoothed 2D
representations in birth-persistence coordinates. For graph-structured data, the Vector of
Averaged Bettis (VAB) [12] provides a particularly efficient approach by discretizing and
averaging the Betti function over scale intervals, yielding interpretable vectors that capture
the cumulative presence of topological features.

Recently, Khormali [13] introduced the Overlap-Weighted Hierarchical Normalized Persis-
tence Velocity (OW-HNPV), a velocity-based alternative that measures the rate at which
topological features appear and disappear rather than their cumulative presence. Unlike
VAB and other static summaries, OW-HNPV weights features by their actual overlap with
hierarchical scale intervals, automatically downweighting short-lived noise while capturing
temporal dynamics. This velocity-based perspective has proven particularly effective for
anomaly detection in time-varying networks [13], making it well-suited for analyzing the
dynamic structure of competitive sports networks.

Our paper represents one of the first applications of TDA to tennis match prediction, com-
bining multiple topological summary methods (VAB, HNAV, HWNAV, OW-HNPV) with
Modified Band Depth (MBD) analysis to extract predictive features from player competitive

                                                 3

networks.


2     Method
We present two complementary approaches for tennis match prediction: a lower-star filtra-
tion method based on topological data analysis, and a graph-theoretic approach using a
modified Katz similarity index.

The data we are using is sourced from a user on the website Kaggle.com that includes all the
match data from singles ATP level tournaments since the year 2000. It includes the names
of the players, who won the set, the tournament date and name, the score of the sets, among
other things. The dataset we have was last updated right after the 2025 US Open, however
more updated data is available, and the dataset is under the public domain.
Player rankings were obtained from the official ATP ranking system contemporaneous with
each match. ATP rankings are computed weekly using a rolling 52-week points system based
on tournament performance. The ranking difference feature ∆rank = rank(p1 ) − rank(p2 )
uses rankings as of the match date, ensuring no temporal data leakage in historical analysis.
ATP rankings use an inverse scale where lower numerical values indicate stronger players
(rank 1 = world’s best player). For deployment on future matches, current rankings must
be obtained from the ATP official rankings database and updated weekly.

2.1    Lower-Star Filtration
Lower-star filtration is a fundamental method in topological data analysis for constructing
nested sequences of simplicial complexes from graph-structured data [7]. Given a graph
G = (V, E) with a real-valued function g : V → R defined on its vertices, the lower-star fil-
tration builds a sequence of sublevel sets by progressively including simplices (vertices, edges,
triangles, etc.) based on the maximum function value among their constituent vertices [7, 3].

Formally, we first enhance the graph G to include higher-dimensional simplices formed by
cliques in the graph (e.g., triangles from 3-cliques, tetrahedra from 4-cliques). The function
g is extended to all simplices by defining g(σ) = maxv∈σ g(v), where σ represents a simplex
and v ranges over its vertices. The sublevel set at filtration value t is then defined as:

                                     Kt = {σ : g(σ) ≤ t}.                                    (1)

As t increases from minv∈V g(v) to maxv∈V g(v), this creates a nested sequence of simplicial
complexes Kt1 ⊆ Kt2 ⊆ · · · ⊆ Ktm , called a filtration. Persistent homology [6, 8, 20] tracks
topological features (connected components, loops, voids) as they appear and disappear
across this filtration, encoding this information in a persistence diagram that summarizes
the multiscale topological structure of the data.



                                               4

In our application to tennis match prediction, the function g(v) represents a temporally-
weighted measure of player strength (defined in Section 2.1.1), and the resulting persistence
diagrams capture the hierarchical competitive structure within induced subgraphs of player
matchups. The lower-star filtration is particularly well-suited for this application because it
naturally incorporates the vertex-level information (player strength) while revealing higher-
order topological patterns in the competitive network [12].

2.1.1   The g(v) Function
Before we can compute lower-star filtration, we need to assign a value to every node, edge,
and triangle in the graph. For the edges and triangles, we simply take the largest value from
the nodes that comprise them.
For the g function value of a node, we decided to base it off the overall win rate of a player.
However, that caused many issues, namely players from the oldest years in the dataset could
be predicted above those from the most recent year. As we are trying to predict a match
as if it will happen right now, we decided to add a weight to the g function based off what
we deemed as the most successful year for a given player. However, that still left the issue
of players from the most recent year who won two or three sets, and only lost once as they
played in in tournament. To balance that out we added in that players shares of overall wins
so those who only played a few sets would not be overestimated. With that we can finally
calculate the g function.

Given that vp is the total number of wins from a player, mp is the total number of matches
played by a player, and m is the total number of matches in the dataset; We can define the
g function as:
                                               vp2
                                       g(v) =      w
                                              mp m
w, or the weight, is given by the following equations given that 0 ≤ Y ≤ 25, vpY is the
number of wins in a given year for a player, and that mpY is the number of matches played
by a player in a given year:

                              1 + e−3.25                      vpY mpY
                        w=       0.5∗(18.5−y)
                                              , y = Y of max(         )
                             1+e                               vp mp

Finally, we divide every g function value by the largest value so we can have every value be
within the interval g(v) = [0, 1] to complete the filtration and subsequent analysis.

2.1.2   Topological Feature Extraction and Modified Band Depth
For each match between players p1 and p2 , we construct an induced subgraph H by extracting
the ego graphs (local neighborhoods) around both players and taking their union. Starting
with radius r = 2, we incrementally increase r until the induced subgraph contains at least
75 nodes, ensuring sufficient topological structure for analysis. We then compute lower-star


                                              5

filtration on H using the g(v) values, yielding persistence diagrams for dimensions k ∈ {0, 1}.

To convert these persistence diagrams into predictive features, we compute four different
topological summaries: Vector of Averaged Bettis (VAB) [12], Hierarchical Normalized Av-
eraged Velocity (HNAV), Hierarchical Weighted Normalized Averaged Velocity (HWNAV),
and Overlap-Weighted Hierarchical Normalized Persistence Velocity (OW-HNPV) [13]. Each
method produces a fixed-dimensional vector representation of the persistence diagram, dis-
cretized into 999 time steps with ∆t = 0.001.

We additionally compute Modified Band Depth (MBD) scores to quantify how typical each
match’s topological signature is relative to a reference distribution. For each match, we
construct nine reference graphs: six ego graphs centered on each player at radii r ∈ {2, 3, 4},
and three induced subgraphs from randomly selected player pairs (held constant across all
predictions). The MBD score for the target graph Xm is computed as:
                                                            999
                                      1      X       1 X
                       MBD(Xm ) =     9
                                                           1Bij (s) (Xm (s)),              (2)
                                      2     1≤i<j≤9
                                                    999 s=1

where Bij (s) = [min(Xi (s), Xj (s)), max(Xi (s), Xj (s))] defines the band at position s, and
1Bij (s) (Xm (s)) is the indicator function. This produces MBD scores for both β0 and β1 di-
mensions.

These topological features are combined with graph-theoretic features (Z-scores of node
count, edge count, Randić index, and geometric-arithmetic index) to form the complete
feature vector for classification.

2.2    Katz Similarity Index
We also explored the use of a modified version of the Katz similarity index in the prediction of
the outcomes of tennis matches. This index comes from the following intuitive assumptions:
  1. If player X has defeated player Y in the past, then player X is more likely to defeat
     player Y again.

  2. If player X has defeated player Y and player Y has defeated player Z, we reasonably
     assume player X is more likely to defeat player Z
These are the fundamental ideas behind our use of the Katz similarity index as a predictive
measure for tennis matches.
Suppose that we have a graph with adjacency matrix A, and i and j are two vertices of the
graph. Then the Katz similarity index Skatz (i, j) is defined by
                                                   ∞
                                                   X
                                  Skatz (i, j) =         β k Ak [i, j]
                                                   k=1


                                                   6

where β serves as an an exponential dampener. Note that Ak [i, j] counts the number of
paths from vertex i to vertex j. Then the Katz similarity index (which from now on, we
shall refer to as simply the Katz index), measures the number of paths between two vertices.
If β < 1, then this index gives greater weight to shorter paths and less weight to longer ones.
In order to modify this index for use in predicting tennis matches, we make a few changes.
First, in order to give direction to our predictions, we wish to modify this index for digraphs.
We would also like to add weights to edges to indicate both the number of wins as well as
how relevant those wins are. In particular, we would like for more recent victories to matter
more. It turns out that simply by replacing the adjacency matrix used in the formula for
the Katz index by the adjacency matrix of a weighted digraph, we obtain exactly what we
desire—an index that compiles information about the directed paths from i to j by weighting
shorter paths more and giving more weight to more recent matches. We denote this modified
                                         →
                                         −
Katz index on weighted digraphs by S (i, j). We can think of this index as the advantage
that player i has over player j. By comparing the advantages of two players, we obtain a
Katz score
                                                  →
                                                  −         →
                                                            −
                               KatzScore(i, j) = S (i, j) − S (j, i).
Then if KatzScore(i, j) > 0, player i has the advantage, and if KatzScore(i, j) < 0 then
player j has the advantage.

2.2.1     Making the Graph
In order to use the KatzScore, we first have to create a graph on which we can use the score.
There are many possible ways to make such a graph, but we make ours as follows in order
to simplify computations. Note that we use sets in our dataset rather than matches since it
gives us more granular data

   • We first create a node for each player in the dataset.

   • If player X has ever defeated player Y in a set, we add an edge from player X to player
     Y.

   • If we have an edge from player X to player Y, then we set its weight to be
                                         X          1
                                             1 + e1.5(c−year)
        where the sum is taken over all sets in which player X defeated player Y, c is the
        current year, and year is the year that the set was played.


This completes the construction of our graph.




                                               7

2.2.2    Making the Model
The first step to making the model was to finalize our modified Katz index. In particular,
we had to find a cutoff for the summation (that is, a maximum path length to consider) as
well as a value for β. Through comparing the predictive power of the index on samples for
numerous combinations of these parameters, we determined that a cutoff of 4 and β = 0.3
work well for predicting the outcomes of matches.
Once we had these parameters set, we were able to set about making our predictive model.
Since we are seeking to predict the outcome of a match using a continuous value, the KatzS-
core, we used a logistic fit for our predictive model.
In order to obtain the model we used 5-fold cross validation on a sample of size 10000
(with 9023 usable points) to determine the parameters of a logistic fit curve. This sample
was drawn from matches played between 2000 and 2022 inclusive. We excluded data from
2023-present to use to test the model. From our cross validation, we obtained the following
model
                                                            1
                    P(Player 1 wins) =          −(−0.004794+(0.429513·KatzScore))
                                          1+e
where KatzScore is the KatzScore between Player 1 and Player 2. This model returns
the probability that Player 1 wins. Note that if the KatzScore is 0, the model returns a
probability of 0.4988 which is very close to the desired value of 0.5.


3       Experimental results
We evaluated our methods on ATP singles match data as described at the beginning of
Section 2. This section presents results for both the lower-star filtration approach and the
Katz similarity index method.

3.1     Lower-Star Filtration
We begin by describing our initial implementation with limited data, followed by the opti-
mizations that enabled large-scale analysis and comprehensive results.

3.1.1    Initial Implementation
In our initial implementation, we faced computational constraints that limited our analysis
to a small subset of the available data. We randomly sampled approximately 2% of matches
from the complete dataset, yielding 1,200 matches for model development. This subset was
divided into training (70%, n = 840) and testing (30%, n = 360) sets. We also evaluated the
model on an external validation set from the 2025 Vanda Pharmaceutical Hellenic Champi-
onship tournament.




                                             8

We trained three classification algorithms on the topological and graph-theoretic features
extracted from the induced subgraphs. The performance of each model is summarized in
Table 1.

Table 1: Performance comparison of classification models on initial dataset (1,200 matches).

                     Model               Accuracy       Threshold (α)
                     Logistic Regression  58.82%            0.27
                     Random Forest        60.78%            0.27
                     XGBoost              61.27%            0.27

XGBoost emerged as the best-performing model with an accuracy of 61.27%. Notably, us-
ing cross-validation, optimal performance was achieved at a decision threshold of α = 0.27
rather than the standard α = 0.5, where any predicted probability p > 0.27 indicates that
the player with the higher g(v) value is predicted to win. This lower threshold addresses the
class imbalance introduced by our directional encoding based on g(v) values. Compared to
an XGBoost model using the default threshold of α = 0.5 (which achieved 55% accuracy),
the optimized threshold provided an improvement of approximately 6.27 percentage points.

To assess generalization beyond our training data, we applied the trained XGBoost model to
predict all matches from the 2025 Vanda Pharmaceutical Hellenic Championship. Of the 39
total matches in the tournament, 35 could be predicted (4 matches were excluded because
one or both players lacked sufficient historical data in our dataset). The model achieved an
accuracy of 57.14% (20 correct predictions out of 35) on this external validation set.

While this accuracy is above random chance (50%), the performance decrease from 61.27%
(test set) to 57.14% (external tournament) suggests some overfitting or dataset-specific pat-
terns. Additionally, the small sample size (35 matches) provides limited statistical power
for robust evaluation. These initial results highlighted the need for larger training datasets
to improve generalization and statistical reliability, as well as computational optimizations
to enable analysis of the complete match dataset. The following subsection describes the
algorithmic optimizations that enabled us to overcome these constraints and analyze sub-
stantially larger datasets.

3.1.2   Optimization Strategy, Feature Analysis and Model Comparison
Computational Challenges and Optimizations The initial implementation described
in Section 3.1.1 faced severe computational bottlenecks. The g-function computation used
numpy array searches with np.where(), resulting in O(n2 ) complexity for player lookups
across the dataset. Finding the competitive neighborhood around two players relied on enu-
merating all simple paths using nx.all simple paths(), which has exponential complexity
O(exp(cutoff)). Additionally, each induced subgraph required triangle enumeration for 2-
simplices, adding O(k 3 ) complexity where k is the number of nodes in the subgraph. At this


                                              9

rate, processing the complete dataset of 65,834 matches would require prohibitively long
computation time on our available hardware.

To enable large-scale analysis, we implemented three key optimizations that collectively re-
duced per-match computation time. First, we replaced numpy array operations with Python
dictionaries for player statistics accumulation, reducing player lookup complexity from O(n)
to O(1). Second, we replaced the exponential path enumeration algorithm with an ego graph
intersection method. For two players p1 and p2 , we extract the r-neighborhood (ego graph)
around each player, compute the union of these neighborhoods, and create the induced
subgraph from the combined vertex set

                            H = G[V (ego(p1 , r)) ∪ V (ego(p2 , r))]

This reduces complexity from O(exp(cutoff)) to O(|V |r ). Third, we removed 2-simplex (tri-
angle) computation from the filtration process, computing only β0 (connected components)
and β1 (loops) instead of all Betti numbers. For tennis prediction, β0 and β1 capture the
most relevant topological features while avoiding the computational expense of triangle enu-
meration.

Finally, we implemented a two-tier caching system to avoid redundant computation. The
first tier stores player-level persistence diagrams (player cache all.pkl), while the second
tier stores centrality measures (centralities cache.pkl). Since many players appear in
multiple matches, caching their ego graph computations and centrality values provides sub-
stantial time savings throughout the processing pipeline.

The optimization computations were performed on a laptop equipped with an Intel Core
Ultra 9 285H processor (2.90 GHz) and 64 GB RAM. The total execution time was approx-
imately 242 hours, with an average processing time of 13.18 seconds per match.

Large-Scale Dataset and Feature Engineering With optimized algorithms, we pro-
cessed a larger dataset of 65,834 matches for comprehensive analysis. For each match be-
tween players p1 and p2 , we computed 46 features across six categories. The base graph
features include the number of nodes and
                                       P edges in the       induced subgraph, along with two
topological indices: the Randić index (u,v)∈E √        1
                                                                  and the geometric-arithmetic
                                                    deg(u)·deg(v)
                 √
       P        2 deg(u)·deg(v)
index (u,v)∈E deg(u)+deg(v) . The g-function difference is defined as ∆g = g(p1 ) − g(p2 ),
where g(v) is the normalized player value from Section 2.1.1. The ranking difference is
∆rank = rank(p1 ) − rank(p2 ). The centrality differences include degree, closeness, between-
ness, and PageRank differences between the two players.

For TDA features, we computed two types of representations for each of four summary
methods (VAB, HNAV, HWNAV, OW-HNPV) across two homological dimensions (β0 , β1 ).
The Modified Band Depth (MBD) features measure the statistical depth of each match’s

                                              10

topological signature relative to a reference distribution. The direct statistics features include
the mean, maximum, and standard deviation of each topological summary function. During
feature analysis, we discovered that all 16 features related to β1 (1-dimensional homology
representing loops/cycles) exhibited zero variance across the entire dataset. This occurred
because the triangle elimination in our optimization step prevents the formation of persistent
cycles in the induced subgraphs. Consequently, these β1 -related features were excluded from
modeling, resulting in a final feature set of 26 variables.

Model Performance and Comparison We evaluated three classification algorithms on
the 26-feature set using a 70/30 train-test split with stratified sampling to preserve class
balance. The results are shown in Table 2 and Figure 1.

Table 2: Performance comparison of classification models on large-scale dataset (65,885
matches).

                Model               Acc.                                                                                AUC                               Prec.                   Rec.                                   F1
                Logistic Regression 0.652                                                                               0.691                             0.652                   0.652                                 0.652
                Random Forest       0.662                                                                               0.719                             0.664                   0.657                                 0.660
                XGBoost             0.661                                                                               0.718                             0.665                   0.650                                 0.658


                                                                                   5 2 &  & X U Y H V   / R Z H U  6 W D U  ) L O W U D W L R Q  $ S S U R D F K
                                                             




                                                             
                    7 U X H  3 R V L W L Y H  5 D W H




                                                             




                                                             




                                                             
                                                                                                                                                             5 D Q G R P  ) R U H V W   $ 8 &          

                                                                                                                                                             ; * % R R V W   $ 8 &          

                                                                                                                                                             / R J L V W L F  5 H J U H V V L R Q   $ 8 &          

                                                                                                                                                             5 D Q G R P  & O D V V L I L H U   $ 8 &          

                                                             
                                                                                                                                                                                                                     
                                                                                                              ) D O V H  3 R V L W L Y H  5 D W H

Figure 1: ROC curves comparing Random Forest, XGBoost, and Logistic Regression models
for the lower-star filtration approach. The Random Forest model achieves the strongest
overall discriminative performance.




                                                                                                                      11

The Random Forest model (with 500 estimators, maximum depth of 10, and random state
42) achieved the best overall performance with 66.2% accuracy and AUC of 0.719. This
represents a substantial improvement of 4.9 percentage points over our initial implementation
on a smaller dataset of 1,200 matches (61.3% accuracy). The improved performance is
attributed to both the significantly larger training dataset (65,885 unique matches) and
optimized feature engineering pipeline that eliminated duplicate entries and zero-variance
features.

Feature Importance Analysis Feature importance analysis from the Random Forest
model revealed the relative contribution of different feature categories to the model’s decision-
making process. As shown in Figure 2, the ranking features (rank difference and g-function
difference) collectively account for 36.3% of predictive power, confirming that official ATP
rankings effectively capture player strength. Graph centrality features collectively contribute
25.5% of importance, indicating that a player’s position within the competitive network
strongly influences match outcomes. Combined TDA features (MBD + direct statistics)
contribute 24.0% total importance, with direct statistics (17.0% total) substantially outper-
forming MBD depth scores (7.0%), indicating that simple summary statistics (mean, max,
std) of topological functions are more predictive than depth-based representations for this
application. Among the TDA methods, VAB contributed the highest importance (7.3%
total), followed by HWNAV (5.9%), HNAV (6.0%), and OW-HNPV (4.9%).


                                                   7 R W D O  ) H D W X U H  , P S R U W D Q F H  E \  & D W H J R U \                                                                                                $ Y H U D J H  ) H D W X U H  , P S R U W D Q F H  E \  & D W H J R U \

       5 D Q N L Q J V                                                                                                                                            5 D Q N L Q J V                                                                                                                                                      Q    




    & H Q W U D O L W L H V                                                                                                                                    & H Q W U D O L W L H V                                                                                 Q    




  7 ' $   ' L U H F W 
                                                                                                                                    7 ' $   ' L U H F W 
                   Q     




              * U D S K                                                                                                                                                   * U D S K                         Q    




   7 ' $   0 % ' 
                                                                                                                                           7 ' $   0 % ' 
                           Q    




      J  I X Q F W L R Q                                                                                                                                         J  I X Q F W L R Q                                                                  Q    



                                                                                                                                                                                                                                                         
                                                                        7 R W D O  , P S R U W D Q F H                                                                                                                                  $ Y H U D J H  , P S R U W D Q F H  S H U  ) H D W X U H


Figure 2: Aggregate and average feature importance by category for the Random Forest
model. Topological (TDA) features contribute a substantial portion of total importance but
exhibit overlap with traditional graph-based and ranking features.




To assess dependence on external data, we evaluated model performance excluding the rank-
ing feature. The topology-only configuration achieves 63.56% accuracy (AUC = 0.691), a


                                                                                                                                                             12

2.52 percentage point decrease from the full model. When rankings are removed, centrality
importance increases from 25.5% to 45.5% and g-function contribution rises from 6.7% to
13.4%, indicating these features partially substitute for ranking information. This demon-
strates that topological and graph-theoretic features alone achieve above-chance prediction
without external data, while rankings provide complementary signal that improves perfor-
mance when available.

TDA Method Comparison To systematically evaluate different TDA summarization
approaches, we conducted two controlled experiments. First, we compared MBD depth
scores with direct statistics of TDA summaries. The results in Table 3 show that direct
statistics slightly outperform MBD depth scores, while the combined approach offers no
additional benefit, suggesting redundancy between the two representations.

                  Table 3: Comparison of TDA representation methods.

             Configuration                 # Features      Accuracy     AUC
             Baseline (no TDA)                 10            0.660      0.718
             MBD Depth Only                    14            0.662      0.718
             Direct Statistics Only            22           0.662       0.719
             MBD + Direct (Combined)           26            0.662      0.719

Second, we compared four TDA summary methods,VAB (Vector of Averaged Bettis), HNAV
(Hierarchical Normalized Averaged Velocity), HWNAV (Hierarchical Weighted Normalized
Averaged Velocity), and OW-HNPV (Our Weighted Hierarchical Normalized Persistence
Velocity), using direct statistics representations. Figure 3 shows that all four TDA methods
achieved comparable performance, with OW-HNPV, HWNAV, and HNAV tied at the highest
standalone accuracy (66.18%), though VAB contributed the most feature importance in the
combined model (7.3%).




                                            13

                                                                 7 ' $  0 H W K R G  & R P S D U L V R Q  8 V L Q J  ' L U H F W  6 W D W L V W L F V
                                     


                                     

                                                                                                                                                         
                                               

                                     
               $ F F X U D F \


                                     


                                     


                                     


                                     


                                     
                                              % D V H O L Q H                 9 $ %                        + 1 $ 9                     + : 1 $ 9                2 :  + 1 3 9
                                              Q R  7 ' $ 
                ' L U H F W 
                ' L U H F W 
                 ' L U H F W 
            ' L U H F W 



Figure 3: Comparison of predictive accuracy for different TDA summary methods using
direct statistics. All TDA-augmented models match or slightly outperform the baseline
model, with the OW-HNPV summary achieving the highest accuracy.




3.2      Katz Index
We now present results for our graph-theoretic approach based on the Katz similarity index.

3.2.1     Training Results
We trained our model using 5-fold cross-validation on the data from 2000 to 2022 leaving out
the data from 2023 to 2025 for testing. On the training data, we had the following results.

        Table 4: Summary statistics of model performance across all evaluated matches.

                      Metric                                                                                                                              Value
                    Sample Size                                                                                                                            9,023
                  Mean Accuracy                                                                                                                           0.6461
            Accuracy Standard Deviation                                                                                                                   0.0131
                    Mean AUC                                                                                                                              0.6911
             AUC Standard Deviation                                                                                                                       0.0159
                  Mean Log Loss                                                                                                                           0.6494




                                                                                                    14

3.2.2    Testing Results
We tested our model on all sets played between 2023 and 2025 inclusive. We break down
our results by year and also provide overall results.

                     Table 5: Year-wise model performance comparison.

    Metric               2023                2024               2025               Overall
 Population Size          6,863               6,911             5,488              19,262
   Accuracy              0.6193              0.6324             0.6221             0.6248
     AUC                 0.6601              0.6767             0.6604             0.6659
    Log Loss             0.6553              0.6538             0.6561             0.6550

We observe that the model performs pretty consistently over the years with very similar
results in 2023, 2024, and 2025. And these results are very close to the results from the
training data as well. This suggests that the model has consistent predictive capability and
is able to consistently predict the outcomes of unknown matches better than random chance.

Now, the reader might have considered that between two players there may not exist a path
in the digraph that we had created for our Katz Index-based approach. This is indeed true.
When this is the case, the KatzScore of those two players is zero. In order to examine
whether the model fared any better when we excluded such sets in our testing, we excluded
these sets and tested the model again. There is virtually no change. We omit the testing
results for this because all metrics are within one ten-thousandth of the metrics listed in the
table above.


4       Conclusion
We presented two novel approaches for predicting tennis match outcomes using topological
data analysis and graph-theoretic methods. Our lower-star filtration approach with Random
Forest achieved 66.2% accuracy, while the modified Katz similarity index achieved 62.48%,
both substantially outperforming random prediction. This work makes several contributions:
(1) first application of lower-star filtration to tennis prediction, (2) systematic comparison of
four TDA summary methods in sports analytics, and (3) algorithmic optimizations enabling
large-scale TDA computation.

Our results provide an important methodological insight. While TDA successfully extracts
topological features from competitive networks (contributing 24% model importance), these
features are largely redundant with simpler graph-theoretic measures and official rankings.
This suggests that for tennis prediction specifically, the sophisticated ATP ranking system
and basic centrality measures already capture most network structure. The modest perfor-
mance gain (0.2% accuracy improvement over baseline) indicates that TDA’s value may lie
more in interpretability and theoretical understanding than predictive improvement for this

                                               15

application. This finding has broader implications for sports analytics: when domain-specific
ranking systems are highly developed (as in tennis with ATP rankings), topological methods
may offer diminishing returns for pure prediction tasks, though they remain valuable for
understanding competitive structure.

Limitations The lower-star filtration approach has several inherent limitations. First, it
cannot generate predictions for players with insufficient historical match data. New players
entering professional competition or players returning from extended absences cannot be an-
alyzed until they accumulate sufficient match history in our dataset. Second, the temporal
weighting scheme may systematically bias predictions toward younger players by empha-
sizing peak performance years, potentially undervaluing long-term consistency in veteran
players. Third, all loop-based topological features (β1 ) exhibited zero variance under our
optimized construction due to the absence of triangles in the filtration, leaving unresolved
whether higher-order cyclical structures provide predictive value at larger scales or in global
network analysis.

The model’s reliance on ATP rankings, while providing meaningful predictive value (36.3%
combined importance for ranking-based features), introduces operational complexity for real-
world deployment. ATP rankings are updated weekly, requiring either model retraining or
feature recalculation before each prediction to maintain accuracy. In production environ-
ments, this necessitates automated data pipelines to fetch current rankings, update features,
and regenerate predictions on a regular schedule. While such automation is feasible using
ATP’s publicly available ranking data, it introduces dependencies on external data sources
and update schedules. Our analysis demonstrates that the model maintains reasonable per-
formance (63.56% accuracy) using only network-derived features when rankings are unavail-
able, providing a degraded but functional fallback mode. However, the 2.52 percentage point
accuracy improvement from rankings justifies the additional implementation complexity for
applications where maximum predictive accuracy is required.

The Katz similarity approach faces complementary limitations. Data sparsity in the com-
petitive network poses challenges, as disconnected player pairs yield zero similarity scores
that provide no informative signal. This issue is particularly pronounced in smaller tour-
naments and early-career matches where players have fewer historical interactions. Addi-
tionally, while computing match-specific Katz scores by removing future matches from the
graph would provide greater temporal precision, this is computationally expensive; our use
of historical snapshots (including only matches before the prediction date) mitigates this
cost but sacrifices some temporal granularity. Finally, both methods capture only network
structure and player strength, omitting contextual factors such as playing surface, tourna-
ment importance, weather conditions, recent form, and psychological dynamics that may
influence match outcomes.




                                              16

Future Directions Future work should address these limitations through several avenues.
For players with limited match history, transfer learning or similarity-based approaches could
leverage information from comparable players based on physical attributes, playing style, or
junior tournament records. Alternative temporal weighting schemes that account for oppo-
nent strength and career trajectories could reduce bias against veteran players. Incorporat-
ing surface-specific features and tournament context could improve prediction accuracy, as
could explicit modeling of head-to-head records and recent form. Analyzing the complete
66,000 match dataset with triangle computation enabled would resolve whether β1 and β2
features provide additional predictive value beyond connectivity structures. Finally, deep
learning approaches, particularly graph neural networks, could potentially capture complex
nonlinear interactions between topological, graph-theoretic, and contextual features, though
careful optimization would be necessary to balance model complexity against computational
efficiency and interpretability.


Acknowledgments
This research was conducted as part of Topics in Graph Machine Learning (STAT 391) at the
University of Evansville during Fall 2025. The work represents a collaborative effort between
the instructor and students in the course. We thank Lily Dwyer for her comments during
class discussions. Claude (Anthropic) was used to assist with debugging Python code during
the optimization phase of the lower-star filtration implementation and to polish portions of
the manuscript. All research design, methodological development, experimental work, data
analysis, and intellectual content are the original contributions of the course participants.


References
 [1] H. Adams, T. Emerson, M. Kirby, R. Neville, C. Peterson, P. Shipman, S. Chepush-
     tanova, E. Hanson, F. Motta and L. Ziegelmeier, Persistence images: A stable vec-
     tor representation of persistent homology, The Journal of Machine Learning Research,
     vol. 18, Paper No. 8, 35 pp., 2017.

 [2] P. Bubenik, Statistical topological data analysis using persistence landscapes, The Jour-
     nal of Machine Learning Research, vol. 16, pp. 77–102, 2015.

 [3] G. Carlsson, Topology and data, Bulletin of the American Mathematical Society, vol. 46,
     pp. 255–308, 2009.

 [4] F. Chazal and B. Michel, An introduction to topological data analysis: Fundamental
     and practical aspects for data scientists, Frontiers in Artificial Intelligence, vol. 4, 2021.

 [5] Y.-M. Chung and A. Lawson, Persistence curves: A canonical framework for summa-
     rizing persistence diagrams, Advances in Computational Mathematics, vol. 48, Paper
     No. 6, 42 pp., 2022.

                                                17

 [6] H. Edelsbrunner and J. Harer, Persistent homology – a survey, in Surveys on Discrete
     and Computational Geometry: Twenty Years Later, Vol. 453, American Mathematical
     Society, Providence, RI, 2008, pp. 257–282.

 [7] H. Edelsbrunner and J. L. Harer, Computational Topology: An Introduction, American
     Mathematical Society, Providence, RI, 2010.

 [8] H. Edelsbrunner, D. Letscher and A. Zomorodian, Topological persistence and simpli-
     fication, Discrete & Computational Geometry, vol. 28, no. 4, pp. 511–533, 2002.

 [9] J. Gollub, Producing Win Probabilities for Professional Tennis Matches from any Score,
     Bachelor’s thesis, Harvard College, 2017.

[10] W. L. Hamilton, Graph Representation Learning, Springer, 1st edition, 2020.

[11] Y. Hiraoka, T. Nakamura, A. Hirata, E. Escolar, K. Matsue and Y. Nishiura, Hierar-
     chical structures of amorphous solids characterized by persistent homology, Proceedings
     of the National Academy of Sciences, vol. 113, no. 26, pp. 7035–7040, 2016.

[12] U. Islambekov, H. Pathirana, O. Khormali, C. Akçora, and E. Smirnova, A topologi-
     cal approach for capturing high-order interactions in graph data with applications to
     anomaly detection in time-varying cryptocurrency transaction graphs, Foundations of
     Data Science, 6 (2024), no. 4, 492–513.

[13] O. Khormali, Hierarchical Persistence Velocity for Network Anomaly Detection: Theory
     and Applications to Cryptocurrency Markets, arXiv preprint arXiv:2512.14615, 2025.

[14] D. Kriz, A. Fasy, J. Kim, W. Mio and C. McCormick, Analyzing molecular struc-
     tures using persistent homology, Journal of Computational Chemistry, vol. 39, no. 22,
     pp. 1141–1151, 2018.

[15] K.-Y. Lam, B. Wang and E. Miller, Topological data analysis of road network traffic
     states, Transportation Research Record, vol. 2672, no. 45, pp. 20–31, 2018.

[16] B. Li, Z. Deng, G. Gupta, J. Li, and Y. Miao, Predicting tennis match outcomes mid-
     game using machine learning on psychological and physical data, Journal of Big Data,
     vol. 12, article 159, 2025.

[17] P.K. Newton and J.B. Keller, Probability of Winning at Tennis I. Theory and Data,
     Studies in Applied Mathematics, vol.114, pp.241–269, 2005.

[18] M. Nicolau, A. J. Levine and G. Carlsson, Topology based data analysis identifies a
     subgroup of breast cancers with a unique mutational profile and excellent survival,
     Proceedings of the National Academy of Sciences, vol. 108, no. 17, pp. 7265–7270, 2011.




                                            18

[19] Texas A&M University, Department of Kinesiology & Sport Management, Data Analyt-
     ics in Sport Management: Applications, Careers & Impact, Texas A&M University, n.d.
     Available at: https://knsm.tamu.edu/role-of-data-in-sport-management/ (Ac-
     cessed November 24, 2025).

[20] A. Zomorodian and G. Carlsson, Computing persistent homology, Discrete & Compu-
     tational Geometry, vol. 33, no. 2, pp. 249–274, 2005.




                                          19


